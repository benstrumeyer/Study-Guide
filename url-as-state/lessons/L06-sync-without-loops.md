# Syncing URL and Component State Without Loops
> Crown the URL as the single source of truth, and guard every write-back so state and URL stop chasing each other.

**Tier:** 6/10 - Syncing URL and Component State Without Loops | **Lesson handle:** `sync-without-loops`

## Intuition

You've got a filter panel. Click a checkbox, it updates `useState`. A `useEffect` watches that state and pushes it into the URL. Another `useEffect` watches the URL (or `popstate`) and updates the state when the user hits back. Looks symmetric. Looks safe.

Then one day the filter panel starts double-firing analytics events, or the back button requires two clicks to undo one change, or a debug session reveals the URL updating three times for a single click. Nobody changed the "logic" — the logic was never wrong in isolation. The problem is that you built two sources of truth and wired them to update each other, and now you're debugging a distributed system with a network delay of zero, which is somehow worse than a network delay of 200ms because you can't even blame latency.

The fix isn't a clever effect. It's a demotion. Component state stops being a peer of the URL and becomes a *derivation* of it. There's one owner. Everything else reads.

## What's actually happening

Two-way sync between the URL and component state is a bidirectional binding, and bidirectional bindings between two places that can each independently trigger writes are a classic source of feedback loops — the same shape as two spreadsheet cells each defined in terms of the other, or two thermostats each trying to correct for the other's last correction.

Concretely, the loop shape most people build by accident looks like this:

```js
const [sort, setSort] = useState(getSortFromURL());

// "keep state and URL in sync" -- effect #1
useEffect(() => {
  const params = new URLSearchParams(location.search);
  params.set('sort', sort);
  history.pushState(null, '', `?${params}`);
}, [sort]);

// "respond to back/forward" -- effect #2
useEffect(() => {
  function onPopState() {
    setSort(getSortFromURL());
  }
  window.addEventListener('popstate', onPopState);
  return () => window.removeEventListener('popstate', onPopState);
}, []);
```

Walk through what happens when the user clicks back:

1. Browser fires `popstate`. URL is already changed by the browser — this part is instant and free.
2. Effect #2 runs, calls `setSort(newValue)`.
3. React re-renders with the new `sort`.
4. Effect #1 sees `sort` changed, and — because it doesn't know *why* it changed — pushes a **new** history entry with that same value.
5. Now the history stack has a duplicate entry. The user's next "back" click does nothing visible, because it's un-doing the duplicate, not the real navigation.

Nobody wrote a bug. Each effect is individually correct. The loop exists because both effects react to a *symptom* (state changed / URL changed) instead of asking *who caused this* and *what kind of change it was*. That's the whole disease, and every fix in this lesson is a variation on giving the system a way to answer those two questions.

There's a second, quieter version of the same problem that doesn't even involve `pushState` duplication: **input lag from over-eager writes**. If every keystroke in a search box triggers an immediate URL write, and the URL write immediately re-renders the component from the URL (because you correctly made the URL the source of truth), you can get render churn or cursor-jumping in the input on every character. That's not a logic loop, but it's the same root cause — write-back happening more often and more synchronously than the UI can tolerate — and it's fixed with the same tool: a guard on the write.

```mermaid
sequenceDiagram
    participant U as User
    participant S as Component State
    participant Fx as write-back effect
    participant H as History API / URL

    U->>S: types in filter input
    S->>Fx: state changed
    Fx->>H: pushState(new URL)
    Note over H: browser fires popstate<br/>ONLY on back/forward,<br/>never on pushState itself
    U->>H: clicks Back button
    H->>Fx: popstate event
    Fx->>S: setState(from URL)
    Note over Fx,H: BUG: if this setState also<br/>triggers the write-back effect,<br/>it re-pushes and duplicates history
```
**Takeaway: `pushState` doesn't fire `popstate` — only user-driven back/forward does — so a write-back effect that can't tell "I caused this" from "the user caused this" will re-announce state the URL already has.**

> **Common misconception:** "`useEffect` dependency arrays prevent infinite loops." They prevent *identical* re-triggers (React bails out on `Object.is` equality), but they do nothing to stop A→B→A cycles where each hop produces a *new* value. `sort` becoming `"price"` then a fresh string `"price"` from a different code path still passes the equality check as "changed" the first time and can still ping-pong if both directions are wired as effects. Dependency arrays are not loop detection; they're re-render optimization.

The fix is architectural, not clever: pick one owner, and make the other side reactive-only.

```mermaid
stateDiagram-v2
    [*] --> URLIsTruth
    URLIsTruth --> Rendering: read URL params on every render
    Rendering --> URLIsTruth: idle, waiting for input

    Rendering --> WriteRequested: user interacts (click, type, drag)
    WriteRequested --> Guard: is this a REAL change vs current URL?
    Guard --> URLIsTruth: no-op, discard
    Guard --> URLUpdated: yes, pushState/replaceState
    URLUpdated --> Rendering: re-render derives new state from URL

    Rendering --> URLUpdated: browser back/forward (popstate)
```
**Takeaway: state is never set directly — it's always re-derived by rendering from the current URL, so there is exactly one write path and one read path, not two of each.**

The pattern that gets you here has a name worth knowing even outside URL work: **single source of truth with derived state**. The URL holds the canonical value. Component state, if it exists at all, is either (a) deleted entirely in favor of reading `URLSearchParams` on every render, or (b) kept as a *local, uncommitted draft* — like text mid-typing before you debounce-commit it — that's explicitly not the same thing as the committed value.

## The workflow (copy this)

1. **Decide: does this state need a `useState` at all?** If you can read straight from `URLSearchParams` (or your router's params) on every render, do that. No state, no sync, no loop — you cannot desync from a thing you never copied. This eliminates the loop bug categorically for any state where a slight render cost is acceptable (search params are cheap to parse).

2. **If you do need local state (e.g., a debounced text input), make the URL → state direction a one-way derivation, not an effect that fires both ways.** Read the initial value from the URL. Only write state locally as the user types. Never have a `useEffect` that listens for URL changes and calls `setState` for the *same* piece of state you're about to write back — that's the loop.

3. **Route all writes to the URL through one function, and make it idempotent.** Before calling `pushState`/`replaceState`/router-navigate, compare the new value to the *current* URL value. If they're equal, skip the write. This single check kills the vast majority of real-world loops — most loop bugs are "effect re-fires with a value that's already there."

```js
function setSortInURL(newSort, { push = false } = {}) {
  const params = new URLSearchParams(location.search);
  if (params.get('sort') === newSort) return; // guard: no-op if unchanged
  params.set('sort', newSort);
  const url = `${location.pathname}?${params}`;
  if (push) history.pushState(null, '', url);
  else history.replaceState(null, '', url);
}
```

4. **Distinguish "user caused this" from "browser caused this."** `popstate` fires only for back/forward navigation and history traversal (including programmatic `history.back()`), never as a result of your own `pushState`/`replaceState` calls. So a `popstate` handler that reads the URL and calls `setState` is safe *as long as `setState` doesn't itself trigger a URL write*. Keep the popstate handler pure: URL → state, full stop. Never URL → state → URL.

5. **Debounce or throttle the write-back for high-frequency inputs** (typing, dragging a slider, scrolling), and use `replaceState` for those intermediate writes so you don't spam the history stack with one entry per keystroke. Commit a `pushState` only at a meaningful boundary (on blur, on debounce settle, on "Enter").

```js
const debouncedSync = useMemo(
  () => debounce((q) => setSortInURL(q, { push: false }), 300),
  []
);

function onChange(e) {
  setDraft(e.target.value);      // local state, instant, for the input's own value
  debouncedSync(e.target.value); // URL write, delayed, replace not push
}
```

6. **Verify by testing the loop conditions directly, not just the happy path.** Click back twice fast. Type quickly then hit back mid-debounce. Open two tabs on the same URL and change one — confirm the other doesn't need to change (it shouldn't; tabs don't share JS state, only reloading picks up the URL). If you have React StrictMode's double-invoke of effects in dev, confirm your guard survives that too — StrictMode is specifically designed to surface effects that aren't idempotent.

## Produce the artifact

Take a component you have (or write a small one) with a filter or sort control synced to the URL, and produce two things:

**A. A one-paragraph "ownership statement"** for the state, answering: *What is the single source of truth? What triggers a write to it? What triggers a read from it? Is any write-back guarded, and against what?* If you can't answer all four cleanly, you likely have a loop waiting to happen. Example:

> Ownership: the `?sort=` query param is the source of truth for the results table's sort order. Writes happen only from the column-header click handler, guarded so a click on the already-active sort column with the same direction is a no-op. Reads happen every render via `useSearchParams()` — there is no local `sort` state. `popstate` requires no special handling because there is no state to resync; the next render just re-reads the URL.

**B. A guarded sync function**, written out fully (not pseudocode), for your real state shape — booleans, arrays, or nested filters — including the equality check that prevents redundant writes. If your state is nested (e.g., a filter object with 4 keys), your equality check needs to compare per-key, not `JSON.stringify` the whole object against the raw query string (they'll never match, since one's an object and the other's a string — decide the comparison shape deliberately).

## Pitfalls

- **Writing state back to the URL inside the `popstate` handler.** This is the loop from the intuition section. If your `popstate` handler ever calls the same function your state-change effect calls, you will eventually create a duplicate-history bug, even if it doesn't reproduce every time.
- **Comparing the wrong things for the equality guard.** `params.get('sort') === newSort` is a string comparison; if `newSort` is `undefined` and the param is genuinely absent, `params.get()` returns `null`, not `undefined` — `null === undefined` is `false`, so your guard silently fails to catch the "already unset" case and writes anyway.
- **Using `pushState` for every keystroke.** Even with a correct guard against no-op writes, distinct-but-rapid values (each keystroke is a *different* string) all pass the guard and each gets its own history entry. Debounce and use `replaceState` for the in-between states.
- **Assuming `useEffect` cleanup solves the loop.** Cleanup functions prevent stale closures and duplicate listeners; they don't prevent two effects from mutually triggering each other. That's a data-flow problem, not a lifecycle problem.
- **Two separate `useEffect`s each owning half the sync**, e.g., one for reading, one for writing, both depending on the same state variable. Even with guards, split logic like this is hard to reason about because you can't see the whole cycle in one place. Prefer one function that's explicitly called from event handlers over effects that watch for "the state changed" as a proxy for "the user did something."
- **Forgetting that router libraries (React Router, Next.js `useSearchParams`, TanStack Router) often already give you URL state as derived, re-render-driven state** — meaning you may not need `useState` or `useEffect` at all for the URL-owned pieces. Reaching for manual `window.location` + `useEffect` sync is usually a sign you're fighting your router instead of using it.

## Terms used

- **Single source of truth** — exactly one place holds the canonical value; every other representation is derived (computed on read) from it, never independently stored and kept "in sync."
- **Derived state** — a value computed from another value on every render, rather than stored and updated separately. The opposite of "copied and synced."
- **`popstate` event** — fires on `window` when the user (or a script) navigates via back/forward or `history.back()/forward()/go()`. It does *not* fire when your own code calls `pushState`/`replaceState`.
- **Idempotent write** — calling the write function twice with the same input produces the same result as calling it once, with no extra side effect (like a duplicate history entry) on the second call.
- **Debounce** — delay executing a function until a burst of calls has paused for a set interval; used here to avoid writing to the URL on every keystroke.
- **Guard clause** — an early check-and-return that prevents an operation (here, a URL write) from executing when its precondition (the value actually changed) isn't met.
- **Feedback loop (in UI state)** — a cycle where A's change triggers B's change which triggers A's change again, potentially forever or until some incidental inequality breaks it.

## Going deeper

- MDN's `popstate` event reference is worth reading end to end once — the exact firing conditions (and the common misconception that `pushState` triggers it) are precisely documented there and are easy to misremember.
- If you're on React, look at how your router's own `useSearchParams`/`useSearchParam` hook is implemented internally (React Router and Next.js both ship one) — you'll typically find it's just reading from a context that's updated on navigation, with no local `useState` mirroring the URL. That's the pattern this lesson is asking you to replicate by hand when you don't have a router doing it for you.
- The general pattern here — "don't let two computed things update each other, pick one as canonical" — shows up constantly outside URLs too: form field vs. validation state, Redux store vs. local component cache, server state vs. client cache (this is most of what React Query / SWR exist to solve safely). Recognizing the shape early saves you from re-deriving this lesson under a different name.

## Check yourself

1. Why doesn't calling `history.pushState()` yourself trigger a `popstate` event, and why does that matter for avoiding loops?
2. You have a filter checkbox synced to `?active=true`. A teammate adds a `useEffect` that calls `setSortInURL` whenever local `activeState` changes, *and* a `popstate` handler that calls `setActiveState` whenever the URL changes. Where's the loop, and what's the one-line question you'd ask to find it?
3. Why is `replaceState` generally preferred over `pushState` for intermediate states during debounced typing, and what would go wrong with the back button if you used `pushState` for every keystroke instead?
4. Your equality guard is `params.get('page') === String(newPage)`. What edge case around `null` vs. `undefined` vs. `"0"` could make this guard pass when it should have blocked the write, or vice versa?
5. What's the simplest way to eliminate the URL-sync loop bug entirely for a piece of state that doesn't need debouncing?

<details><summary>Answers</summary>

1. `pushState`/`replaceState` are direct, synchronous browser-history mutations initiated by your script — the browser only fires `popstate` in response to *user or programmatic navigation* through existing history entries (back/forward/`history.go()`), because that's the case where the browser needs to *tell* your app "the address changed out from under you." Since your own calls already know they changed the URL, firing an event to notify yourself would be redundant — and its absence is exactly what lets you write a `popstate` handler that's safe to call `setState` from without re-triggering a write-back.
2. The loop is: user checks the box → `activeState` changes → effect calls `setSortInURL` → URL changes via `pushState`/`replaceState` → ...but if that write is a `pushState`, the *next* back-button press will fire `popstate` → handler calls `setActiveState` → activeState changed → the write-back effect fires again for the "new" value it just read, even though nothing conceptually changed. The one-line question: "Does my URL-write function get called from *both* a state-change effect and (indirectly) a popstate-triggered state update?" If yes, you have two write paths into one function, and one of them needs to be removed or the write needs a same-value guard.
3. `replaceState` overwrites the current history entry instead of adding a new one, so a burst of keystrokes collapses into however many *committed* (debounce-settled) values you produce, not one entry per character. If you used `pushState` per keystroke, typing a 5-character word would push 5 history entries, so pressing "back" once would only undo the last character, not take the user back to wherever they were before they started typing — the back button would feel broken.
4. `params.get('page')` returns `null` when the param is absent, not `undefined` and not `"0"`. If `newPage` defaults to `undefined` when unset, `params.get('page') === String(newPage)` becomes `null === "undefined"`, which is `false` — so the guard thinks the value changed (from "absent" to the string `"undefined"`) and writes, even though semantically nothing changed. Conversely if page 1 is your implicit default and you sometimes store `page=1` explicitly and sometimes omit it, `null !== "1"` will also force spurious writes. The fix is to normalize both sides (e.g., treat missing param and default value as the same canonical form) before comparing.
5. Don't create local state for it at all — read the value directly from `URLSearchParams` (or your router's params hook) on every render. With no copy to keep in sync, there's no possible desync and no loop to guard against.

</details>

## TL;DR

- Two-way sync between URL and component state creates feedback loops because each side reacts to *symptoms* ("value changed") without knowing *who* changed it.
- The fix is architectural: make the URL the single source of truth, and treat component state as either eliminated (read `URLSearchParams` on every render) or a strictly one-directional derivation.
- `pushState`/`replaceState` never trigger `popstate` — only user/programmatic back-forward navigation does — so a pure `popstate → setState` handler is safe as long as `setState` doesn't itself write back to the URL.
- Guard every write-back with an equality check against the current URL value; most real loops are just "re-writing a value that's already there."
- Debounce high-frequency writes (typing, dragging) and use `replaceState` for the intermediate states; commit a `pushState` only at a meaningful boundary.
- Never split read and write into two independent effects both watching "the state changed" — route writes through one explicit, guarded function called from event handlers.
- Test the loop directly: rapid back-clicks, type-then-back mid-debounce, and (in React) StrictMode's double-invoked effects.
- If your router already exposes URL state as derived params (React Router, Next.js, TanStack Router), you often don't need manual `useEffect` sync at all — reaching for `window.location` + effects is frequently a sign you're fighting the router.
