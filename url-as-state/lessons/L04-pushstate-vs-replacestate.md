# pushState vs. replaceState and the Back Button
> The History API lets you change the URL without a page reload — but every call adds or overwrites a stop on the back-button timeline, and picking the wrong one breaks navigation in ways your users will feel before you notice.

**Tier:** 4/10 - pushState vs. replaceState and the Back Button | **Lesson handle:** `pushstate-vs-replacestate`

## Intuition

Think of the browser's history as a stack of postcards, one per place you've been. Every postcard has a return address (a URL) and a little snapshot of what the page looked like (state you attach to it). The back button flips to the postcard underneath the current one.

`history.pushState()` mails a new postcard and puts it on top of the stack — the old one is still there, waiting for back. `history.replaceState()` takes the postcard currently on top and re-writes the address on it — nothing new gets added, and the one underneath doesn't move.

Both do the exact same physical action from the browser's point of view: they change the address bar's URL and update `history.state`, without firing a network request or reloading the page. The only difference is stack depth. That's it. That's the whole API surface you need to get right — the hard part is the judgment call of *when* a change deserves its own postcard versus when it's just correcting the one you're already holding.

The lesson before this one showed you how to *read* the URL (`window.location`, `URLSearchParams`) and how to change it the wrong way — by setting `location.href` or `location.search`, which triggers a full page reload. This lesson is about changing it the *right* way, and then making the back button tell a story that matches what the user actually did.

## What's actually happening

When you call `history.pushState(state, unused, url)`, three things happen synchronously, with no navigation and no `popstate` event fired for this call:

1. The browser pushes a new entry onto the joint session history stack, at the current position, discarding any "forward" entries that existed past it (exactly like navigating to a new page after going back).
2. `document.location` (and the address bar) updates to `url`.
3. `history.state` is set to whatever you passed as `state` — an arbitrary structured-cloneable value that travels with that history entry.

`history.replaceState(state, unused, url)` does the same three things, except step 1 overwrites the *current* entry instead of adding a new one. Stack depth is unchanged.

Neither call causes:
- A network request
- A page reload
- A `popstate` event

That last point trips people up constantly. `popstate` fires when the browser moves between existing history entries — user clicks back/forward, or code calls `history.back()` / `.forward()` / `.go()`. It does **not** fire when you call `pushState` or `replaceState` yourself, because nothing "moved" — you just wrote a new label on the stack. This means: if you want your UI to react to a URL change, you must handle two separate triggers — your own code path right after `pushState`/`replaceState` (since no event tells you it happened), and a `popstate` listener for when the user navigates via browser controls.

```mermaid
sequenceDiagram
    participant User
    participant App as App Code
    participant Hist as History API (browser)
    participant Bar as Address Bar / URL

    User->>App: clicks "Tab: Reviews"
    App->>Hist: pushState(state, "", "?tab=reviews")
    Hist->>Bar: URL updated, no reload
    Hist-->>App: (no popstate fired — you called this)
    App->>App: render Reviews tab directly

    User->>User: clicks browser Back button
    Hist->>App: popstate event (state = previous entry's state)
    App->>App: read event.state, render matching tab
```
**Takeaway: pushState/replaceState change the URL silently; popstate only fires for browser-driven navigation, so your app must handle both directions itself.**

### The stack, visualized

Picture a user on a product list who filters, then opens item detail, then corrects a typo in the filter:

```mermaid
stateDiagram-v2
    [*] --> ListDefault: initial load\n/products
    ListDefault --> ListFiltered: pushState\n/products?q=lamp
    ListFiltered --> ItemDetail: pushState\n/products/42
    ItemDetail --> ItemDetailFixed: replaceState\n/products/42#reviews
    ItemDetailFixed --> ListFiltered: back button (popstate)
    ListFiltered --> ListDefault: back button (popstate)
```
**Takeaway: pushState grows the stack (new "back" stop); replaceState edits the current stop in place, leaving the stack the same depth.**

Notice `ItemDetail -> ItemDetailFixed` used `replaceState`. Jumping to the `#reviews` anchor on the same item isn't a new "place" the user navigated to in any meaningful sense — it's a refinement of where they already are. If that had been `pushState`, hitting back once would just re-land on `/products/42` with no visible change (same component, same data, only the scroll anchor differs) — a "dead" back press that makes the user hit back again, confused.

## The workflow (copy this)

A decision procedure for every place in your code where you're about to change the URL in response to some state change:

1. **Ask: did the user just make a choice they'd expect "back" to undo?** Selecting a tab, applying a filter, submitting a search, opening a modal, navigating to a new record — these are choices. Use `pushState`.
2. **Ask: is this a correction, a default being filled in, or a sync of state that already existed?** Normalizing `?sort=` to `?sort=price_asc` on load, replacing an invalid page number with a clamped valid one, updating `?page=` as the user *types* into a debounced search box (each keystroke isn't a distinct "place"), or the very first URL write on mount to attach state to the entry you landed on — these are corrections. Use `replaceState`.
3. **Write a single helper, don't call the raw API everywhere.** Centralize so you don't scatter the push/replace judgment call across the codebase:

```js
function setUrlState(params, { push = true } = {}) {
  const url = new URL(window.location.href);
  url.search = new URLSearchParams(params).toString();
  const method = push ? 'pushState' : 'replaceState';
  history[method](Object.fromEntries(params instanceof URLSearchParams ? params : new URLSearchParams(params)), '', url);
}
```

4. **Always attach `state`, not just the URL string.** On `popstate`, `event.state` is your fast path to re-render — you don't have to re-parse `location.search` (though you still can, and should, as a fallback for entries created before your listener existed, e.g. the very first page load).
5. **Register exactly one `popstate` listener**, near the top of your app, that re-derives the full view from `location` (or from `event.state` if present) — the same derivation function your initial render uses. This guarantees push/replace-driven navigation and back/forward-driven navigation converge on identical UI.
6. **Debounce writes tied to fast-changing input**, and make every write in that debounce window a `replaceState` except (optionally) the final settled one — otherwise typing "lamp" into a search box could push five history entries, and back would replay "lam", "la", "l" one keystroke at a time.

```mermaid
flowchart TD
    A["State change happens\n(user action or effect)"] --> B{Is this a distinct\nplace the user chose,\nthat back should undo?}
    B -->|Yes: new tab, new record,\nsearch submitted, modal opened| C["pushState"]
    B -->|No: default fill-in, clamp,\nintra-keystroke debounce tick,\nfirst-mount sync| D["replaceState"]
    C --> E["Fire your own re-render\n(no popstate for self-driven changes)"]
    D --> E
    F["Browser back/forward"] --> G["popstate fires"]
    G --> H["Re-derive view from\nevent.state or location"]
```
**Takeaway: the only question that matters is "would the user expect back to undo this?" — yes means push, no means replace.**

## Produce the artifact

Build a small two-tab list/detail view where tab switches push, and a debounced search box replaces on every keystroke but pushes on submit. This is deliberately minimal — the pattern generalizes to filters, pagination, modals, and wizard steps later in the ladder.

```html
<!doctype html>
<div id="app"></div>
<script>
const app = document.getElementById('app');

function render() {
  const params = new URLSearchParams(location.search);
  const tab = params.get('tab') || 'list';
  const q = params.get('q') || '';
  app.innerHTML = `
    <button data-tab="list">List</button>
    <button data-tab="detail">Detail</button>
    <input id="search" value="${q}" placeholder="search (live, replaceState)">
    <p>Tab: <b>${tab}</b> | Query: <b>${q || '(none)'}</b></p>
  `;
  app.querySelectorAll('[data-tab]').forEach(btn => {
    btn.onclick = () => setUrl({ tab: btn.dataset.tab, q }, { push: true });
  });
  const input = app.querySelector('#search');
  let debounceTimer;
  input.oninput = (e) => {
    clearTimeout(debounceTimer);
    const value = e.target.value;
    // every keystroke replaces — it's not a distinct "place"
    debounceTimer = setTimeout(() => setUrl({ tab, q: value }, { push: false }), 300);
  };
  input.onkeydown = (e) => {
    if (e.key === 'Enter') {
      clearTimeout(debounceTimer);
      // a submitted search IS a distinct place — push
      setUrl({ tab, q: e.target.value }, { push: true });
    }
  };
}

function setUrl(next, { push }) {
  const url = new URL(location.href);
  url.search = new URLSearchParams(next).toString();
  const method = push ? 'pushState' : 'replaceState';
  history[method](next, '', url);
  render();
}

window.addEventListener('popstate', render);
render();
</script>
```

Verify it: open it, click "Detail" (URL and stack grow), type "lamp" slowly into search without hitting Enter (URL updates each pause, but back should return you to the pre-detail list in exactly one press, not one press per keystroke), then type a query and press Enter (URL updates and a real stack entry is added — now back once undoes just the search, landing on the unsearched Detail tab). If back ever requires more than one press to undo the thing you just did, or if back ever does nothing visible, you've mis-classified a push as a replace or vice versa.

> **Common misconception:** "I should use `pushState` for everything so nothing gets lost, and `replaceState` only for edge cases." This inverts the right default. Over-pushing is the more common real-world bug — it makes the back button feel broken, because users have to click it many times to escape a screen, hitting "dead" entries that look identical to the one before. When in doubt, replace; only push when you can articulate *what specific thing* going back would visibly undo.

## Pitfalls

- **Pushing on every keystroke of a live filter or search box.** Each `pushState` is a real stack entry. Typing "lamp" one push per letter means five back-presses to undo one search. Debounce, and replace on every intermediate tick.
- **Forgetting the initial `replaceState` on mount.** If your app boots with some default state (e.g., `tab=list` implied but not in the URL) and only pushes on subsequent changes, the very first history entry has no state attached and no explicit URL — landing back on it after some pushes gives you a blank slate your `popstate` handler has to guess at. Replace once on mount to make the entry you landed on canonical and carry `state`.
- **Assuming `popstate` fires for your own `pushState`/`replaceState` calls.** It never does. If your re-render logic only lives inside a `popstate` listener, self-driven navigation (clicking a tab) will change the URL but never update the screen. Call your render function directly after every push/replace, and keep it identical to what `popstate` calls.
- **Relying only on `event.state` and never falling back to parsing `location`.** `event.state` is `null` for history entries created before your listener existed (e.g., the entry from the original page load, or any entry from before a client-side router even mounted). Always have a path that derives view state from `location.search`/`pathname` alone.
- **Passing large or non-cloneable values as `state`.** The state object is structured-cloned by the browser and persisted; huge objects (large arrays, DOM nodes, functions) will throw or bloat memory. Keep `state` to the same small, serializable shape you'd put in the URL — it's a cache, not a database.
- **Using `pushState` for a modal open/close pair without a corresponding "close" transition.** If opening a modal pushes an entry, closing it via an X button (not via back) should typically call `history.back()` (or `replaceState` back to the pre-modal URL) rather than `pushState` again forward — otherwise clicking X and then hitting back re-opens the modal you just closed, one extra confusing step. (This is a stub of the fuller tab/modal/wizard treatment in Rung 7 — the point here is just: know which direction "closing" moves the stack.)
- **Calling `pushState` with a URL on a different origin.** Throws a `SecurityError`. The History API can only rewrite the path/query/hash of the current origin — it is not a cross-site redirect mechanism.

## Terms used

- **History API** — the browser API (`window.history`) for reading and manipulating the joint session history stack, including `pushState`, `replaceState`, `back`, `forward`, `go`, and the `state` property.
- **Session history stack** — the ordered list of entries (one per navigation) that the back/forward buttons move through, scoped to the current tab.
- **`popstate` event** — fired on `window` when the active history entry changes due to browser-driven navigation (back, forward, `history.go()`); never fired by your own `pushState`/`replaceState` calls.
- **`history.state`** — an arbitrary structured-cloneable value attached to the current history entry, readable via `history.state` or `event.state` inside a `popstate` handler.
- **Structured clone** — the algorithm the browser uses to deep-copy the `state` argument; it supports most JS value types but not functions, DOM nodes, or certain exotic objects.
- **Debounce** — delaying an action until a burst of triggering events (like keystrokes) has paused for a set interval, so you act once per "settled" input rather than once per event.

## Going deeper

- MDN's [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API) reference is the canonical source for the exact signatures and edge-case behavior of `pushState`/`replaceState`, including the URL-must-be-same-origin restriction.
- MDN's [`popstate` event](https://developer.mozilla.org/en-US/docs/Web/API/Window/popstate_event) page is explicit that `pushState()`/`replaceState()` do not trigger `popstate`, which is the single most-missed fact covered in this lesson.
- If you're using a client-side router (React Router, Vue Router, etc.) rather than the raw API, look up how its `navigate`/`push`/`replace` calls map onto `pushState`/`replaceState` under the hood — the judgment call in this lesson (push vs. replace) still applies, just through the router's API surface instead of the raw one.
- The next rung in this ladder, "Serialization: Query Params vs. Path Segments," assumes you already have push/replace instincts and moves on to *what shape* the URL itself should take.

## Check yourself

1. What are the three things that happen when you call `pushState`, and which of those three also happens with `replaceState`?
2. Why doesn't `popstate` fire when your own code calls `pushState`? What does that force you to do in your app's architecture?
3. A user types a five-letter search term into a debounced live-filter box and never presses Enter. How many history entries should that ideally add, and why?
4. You open a modal with `pushState`. The user clicks the modal's "X" close button. What should that button do to the history stack, and what goes wrong if it does the wrong thing?
5. Why should the very first URL write on app mount typically be a `replaceState`, not a `pushState`?

<details><summary>Answers</summary>

1. The browser (a) pushes/overwrites an entry on the session history stack, (b) updates the address bar/`document.location` to the given URL, and (c) sets `history.state` to the given value. `replaceState` does (b) and (c) identically — it just overwrites the current stack entry in (a) instead of adding a new one.
2. Because nothing "navigated" from the browser's perspective — you directly edited the current or a new entry, you didn't move between existing ones. This forces you to call your render/update logic explicitly right after every `pushState`/`replaceState`, in addition to having a `popstate` listener for browser-driven navigation, and to keep both paths deriving from the same source (URL/state) so they can never disagree.
3. Ideally zero, or at most one (if you choose to push the final settled value). Every intermediate keystroke tick should use `replaceState` so it doesn't create a separate "place" — otherwise the user would need one back-press per keystroke to escape the search.
4. It should move the stack backward — either call `history.back()` (if the modal was pushed and there's a real prior entry to return to) or `replaceState` back to the pre-modal URL. If it instead calls `pushState` again (forward) or does nothing to history, the address bar and the back button now disagree with what the user sees, and pressing back after closing can re-open the modal.
5. Because the entry the app lands on already exists (it's the page load itself) — you're not creating a new "place," you're attaching canonical URL and state to the place you're already in. Using `pushState` here would add a phantom duplicate entry, so one back-press from the user's very first action would silently land them back on an identical-looking initial screen instead of leaving the app.

</details>

## TL;DR

- `pushState`/`replaceState` change the URL and `history.state` without a network request, reload, or `popstate` event.
- `pushState` adds a new stack entry (a new "place" back can undo); `replaceState` overwrites the current one (no change in stack depth).
- Rule of thumb: if the user would expect the back button to undo this specific change, push; if it's a default, correction, or intra-gesture sync, replace.
- `popstate` only fires for browser-driven navigation (back/forward/`go`) — never for your own `pushState`/`replaceState` calls, so you must trigger your own re-render after those.
- Keep exactly one `popstate` listener that re-derives view state from `location` (or `event.state`), using the same derivation your initial render uses.
- Debounced live inputs (search-as-you-type) should `replaceState` on every intermediate tick and, at most, `pushState` once on the settled/submitted value.
- Always do one `replaceState` on mount to attach canonical URL/state to the entry you land on — don't leave it push-less and stateless.
- Store only small, structured-cloneable data in `state` — treat it as a cache of what the URL implies, not a data store.
- `pushState`/`replaceState` throw on cross-origin URLs — they can only rewrite the current origin's path/query/hash.
- Over-pushing (one entry per keystroke, per debounce tick, per redundant sync) is the most common real bug — it makes back feel broken long before under-pushing does.
