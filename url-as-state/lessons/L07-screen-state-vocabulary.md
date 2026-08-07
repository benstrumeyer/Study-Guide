# The Full Vocabulary of Screen State in the URL
> Give every surface an address — tabs, sort, pagination, selection, drawers, wizard steps, and modals — deciding push-vs-replace and merging slices without clobbering.

**Tier:** 7/10 - The Full Vocabulary of Screen State in the URL | **Lesson handle:** `screen-state-vocabulary`

## Intuition

By now you can put *one* piece of state in the URL — a search filter, a sort key — and keep it synced without an infinite loop. Real screens don't have one piece of state. A single admin table might have a tab, a sort column, a sort direction, a page number, a page size, a row selection, and a drawer open on top of it — all live at once, all changing independently, all needing to survive a refresh.

The jump from lesson 6 to lesson 7 is the jump from "I can sync one param" to "I can run a whole URL as a small state machine with several independent registers." The skill here isn't new mechanics — it's a *vocabulary*: a repertoire of patterns for the state shapes that show up over and over (tabs, sort, pagination, selection, drawers, wizards, modals), plus the judgment to know when two writes to the URL should merge peacefully and when one should stomp the other.

Think of the URL's query string as a shared filing cabinet with labeled drawers. Every feature on the screen gets its own drawer (`tab`, `sort`, `page`, `selected`, `panel`). The discipline is: when you update your drawer, you must not empty out anyone else's. That single rule — *update your slice, preserve the rest* — is the thread that runs through this entire lesson.

## What's actually happening

Every "smart" UI control that has more than one possible value is, structurally, a piece of state. The question this lesson answers for each common control type is: *what key, what value shape, and what history behavior?*

**Tabs.** A tab is a mutually exclusive choice among a small fixed set. It belongs in the query (or path, if tabs are prominent enough to be their own page) as a short enum string: `?tab=activity`. Switching tabs is a common enough back-button target that most apps want it in history — clicking Back after tabbing from "Activity" to "Settings" should go back to "Activity." That means `pushState`.

**Sort.** Sort is a column plus a direction: `?sort=price&dir=desc`, or a single compact token like `?sort=-price` (leading `-` means descending — a convention borrowed from many REST APIs). Re-sorting the same table over and over is *not* something users want to walk back through one click at a time — nobody says "hit Back three times to get from sorted-by-name back to sorted-by-date." So sort changes are usually `replaceState`, folded into whatever the *current* history entry represents, unless the sort change is the meaningful navigation event (rare).

**Pagination.** A page number is the clearest-cut case for `replaceState` in normal browsing, but there's a wrinkle: users genuinely do want Back to walk them back a page when they've drilled into page 4 by clicking "Next" repeatedly. The convention that resolves this: clicking a page number or Next/Prev pushes (`?page=4`), because "go back a page" is a real, expected Back-button action — but *programmatic* resets (e.g., changing a filter resets you to page 1) should replace, not push, so you don't leave a trail of "same filter, different accidental page" entries.

**Selection.** Selected row IDs are a *set*, and sets are the first place this lesson's vocabulary gets genuinely harder than lesson 5's scalars. Encode as a delimited list: `?selected=12,45,201`. Selection changes constantly (click, shift-click, select-all) and almost never deserves its own Back-button entry — always `replaceState`. Long selections can blow your URL-length budget (covered properly in lesson 10) — a common mitigation is capping what's mirrored to the URL, or not putting bulk-selection in the URL at all if it's a transient, non-shareable action rather than a "view" someone would want to bookmark. Ask the paste test from lesson 1: would anyone paste a link to "these 40 rows selected"? Usually no — selection for a bulk-delete action isn't a *view*, it's an *intent*, and intents don't need to survive a refresh the way views do.

**Drawers and side panels.** A drawer is usually "is it open" plus "which entity is it showing": `?panel=user-482`. Presence of the key means open; absence means closed — don't add a redundant `?panel_open=true&panel=user-482`. Opening a drawer from a list is a strong Back-button candidate (push), because it's a real navigation the user consciously took, and Back should close it.

**Wizard steps.** A wizard is an ordered sequence, so `?step=3` or a path segment `/onboarding/payment` (path reads better here since steps are usually named, not just numbered, and the step *is* effectively a distinct page). Moving forward through a wizard is exactly the pushState case lesson 4 described: back should undo forward progress. Moving backward *within* the wizard (clicking the wizard's own "Previous" button) is subtler — if you push on every forward step, clicking the in-app "Previous" button and then the browser Back button both need to feel consistent, which usually means the in-app Previous button should also just call `history.back()`, or should push a *new* replacing entry for that step rather than accumulating both a forward and a backward stack.

**Modals.** A modal is structurally identical to a drawer (open/closed + optional identity) but the history-entry decision differs by intent. A modal you *navigated to* (clicking a product opens a "quick view" modal that has its own shareable URL) should push. A modal that's a *transient interruption* — a confirmation dialog, a toast-like alert, a "are you sure" — should not be in the URL at all. Modals are the single most common place teams over-apply this lesson: not every piece of visibility state deserves a URL key. If closing it with Back would surprise a user who didn't think they were "navigating," it doesn't belong in history.

The second half of what's "actually happening" is the **merge problem**. Once a screen has five independent state slices living in one query string, every write to the URL must be read-modify-write, not overwrite. `router.push({ query: { sort: 'price' } })` in most frameworks *replaces the entire query object* unless you spread the existing one in. The bug this produces is brutally common: user is on page 3, filtered, sorted — changes tab, and page/sort/filter all silently vanish because the tab-switch handler only knew about `tab`.

```mermaid
flowchart TD
    A[User changes ONE slice: tab, sort, page, selection, panel...] --> B{Read current URLSearchParams}
    B --> C[Clone params]
    C --> D[Set/delete only this slice's key]
    D --> E{Does this change imply resetting another slice?}
    E -->|Yes, e.g. filter change resets page| F[Also reset that key, e.g. delete 'page']
    E -->|No| G[Leave every other key untouched]
    F --> H{push or replace?}
    G --> H
    H -->|Real navigation user would Back through| I[history.pushState]
    H -->|High-frequency / same logical view| J[history.replaceState]
```
**Every URL write is read-existing-params, mutate only your slice, decide push vs. replace per the nature of that specific change — never a blind overwrite.**

> **Common misconception:** "If I always merge params instead of overwriting, I never need to explicitly clear anything." False — the opposite failure is just as real. If changing the filter doesn't explicitly delete `page`, you get `?filter=active&page=7` when the filtered set only has 2 pages, silently showing an empty result. Merging preserves *unrelated* slices; it does not exempt you from deliberately resetting *dependent* ones.

## The workflow (copy this)

1. **Inventory every stateful control on the screen.** List each one: tabs, sort, page, page size, selection, drawer, modal, wizard step, filters (already covered in earlier lessons — just include them in the inventory). For each, note its current implementation (component state, context, Redux, whatever) — this is what you're about to migrate to URL-backed.

2. **Assign each slice a key and a value shape.** Prefer short, stable, greppable keys (`tab`, `sort`, `page`, `selected`, `panel`, `step`) over verbose ones. Pick the narrowest encoding that round-trips cleanly: enum string for tabs, `col` + `-`-prefixed direction for sort, integer for page, comma-joined IDs for selection, entity-id string for drawer/modal, integer or slug for wizard step.

3. **Classify each slice's history behavior — push or replace — using this decision table, not vibes:**

| Slice | Typical behavior | Why |
|---|---|---|
| Tab switch | push | Discrete navigation event; Back to prior tab is expected |
| Sort column/direction | replace | High-frequency re-sort; nobody wants to Back through sort history |
| Page number (via Next/Prev/page-click) | push | Back-a-page is a real, expected action |
| Page number (via programmatic reset) | replace | Not a user-intended navigation, just a side effect |
| Row selection | replace (or URL-excluded) | High-frequency, rarely a "view" worth bookmarking |
| Drawer/panel open (from a list click) | push | Conscious navigation; Back should close it |
| Modal — has its own shareable content | push | It's really a page in disguise |
| Modal — confirmation/alert/transient | not in URL | Back closing it would be surprising, not helpful |
| Wizard step (forward) | push | Mirrors lesson 4's "undo forward progress" case |
| Wizard step (backward, in-app Previous) | `history.back()` or replace | Avoid stacking duplicate forward+backward entries |

4. **Write one merge-safe update function, not one per slice.** Every control's onChange should funnel through a single helper that reads current `URLSearchParams`, clones them, mutates only its own key(s), applies any *dependent resets* (step 5), and then calls push or replace per the table above.

5. **Enumerate cross-slice resets explicitly.** Ask, for each slice: "if this changes, does any other slice become invalid?" Filter change → reset page. Tab change → maybe reset selection (a selection made on Tab A's rows is meaningless on Tab B). Write these down as an explicit list; don't rely on remembering them ad hoc six months from now.

6. **Verify with the multi-slice paste test.** Get the screen into a state where every slice is non-default simultaneously (tab 2, sorted by price descending, page 3, drawer open on row 88). Copy the URL, open it in a new tab. Every slice should restore. Then, from that state, change *one* slice and confirm the other four are still present in the resulting URL.

7. **Verify Back/Forward feels intentional, not chaotic.** Perform a sequence of pushes and replaces (switch tab, sort, switch tab again, open drawer) and walk the Back button through the whole sequence. Every stop should feel like "yes, I remember choosing that" — not a flood of near-duplicate sort-tweak entries.

## Produce the artifact

Take a real (or realistic) multi-control screen — a dashboard table with tabs, sort, pagination, selection, and a detail drawer is the canonical shape — and produce:

1. **A state inventory table**: slice name, URL key, value encoding, push-or-replace, and any dependent resets it triggers. This is the table from step 3 above, but filled in with your screen's actual slices instead of the generic examples.
2. **One merge-safe URL-update function** (pseudocode or real code in your framework) that every control calls, taking a partial update object and internally handling the read-modify-write-merge plus push/replace decision.
3. **A cold-load reconstruction note**: given a URL with all five slices set, what does the component tree need to do on mount to reach that exact visual state? (You'll build this out fully in lesson 8 — here, just sketch it.)

If you don't have a real project handy, use this scenario: an admin "Orders" table with tabs (`open`/`archived`), sortable columns, 25-per-page pagination, multi-row selection for bulk actions, and a slide-out drawer showing order detail. Build the inventory table and the merge function for it.

## Pitfalls

- **The overwrite bug.** Calling `setSearchParams({ sort: 'price' })` (or your router's equivalent) with an object literal that only contains the changed key, on a router that treats the query object as authoritative rather than as a patch. Result: every other slice vanishes on the first interaction with any single control. Always spread/merge the *current* params first.
- **Push-happy history.** Treating every single-character keystroke or every sort click as push-worthy litters history with dozens of near-identical entries, making Back feel broken ("I have to click it eleven times to get anywhere"). When in doubt, default to replace and only promote to push for changes a user would consciously think of as "I went somewhere."
- **Forgetting dependent resets.** Filtering to a subset that has 2 pages while `page=9` is still in the URL from before is a silent empty-state bug, not a crash — which makes it easy to ship unnoticed. Explicitly enumerate cross-slice dependencies (step 5) rather than discovering them from bug reports.
- **Putting transient UI noise in the URL.** Hover states, a "just saved!" toast, an in-progress unsaved form draft — none of these pass the paste test (lesson 1). Adding them just adds churn and noisy history entries for zero shareability benefit. Not everything visible on screen is "screen state" in the URL sense.
- **Encoding selection as the full row objects instead of IDs.** Selection should be a set of identifiers, not a serialized blob of the selected rows' data — the data is re-derivable from the ID plus the already-loaded table; storing it twice is both a length risk (lesson 10) and a staleness risk if the underlying data changes.
- **Wizard back-button double-stacking.** If both the in-app "Previous" button *and* the forward "Next" button call `pushState`, going Next → Next → Previous → Next produces a history stack with a dangling, confusing branch. Decide once whether the wizard's own Previous button should call `history.back()` (walks the real stack) or push a fresh entry (creates a new stack past whatever you'd already gone Back through) — don't let it be accidental.

## Terms used

- **Slice** — one independently-varying piece of screen state (tab, sort, page, etc.), each with its own URL key, as distinct from the URL as a whole.
- **Merge-safe update** — a URL write that reads the existing `URLSearchParams`, changes only the keys it owns, and leaves all other keys untouched.
- **Dependent reset** — a slice that must be cleared or defaulted when a *different* slice changes, because the old value would otherwise be invalid or misleading in the new context (e.g., page number after a filter change).
- **History entry granularity** — the judgment call of which state transitions are "big enough" to warrant their own Back-button stop (push) versus which should silently update the current stop (replace) — first introduced in lesson 4, refined here per-control-type.
- **Presence-as-boolean encoding** — using a key's mere presence in the query string to mean "true"/"open," and its absence to mean "false"/"closed," instead of a separate `key=true/false` pair (used for drawers, modals, panels).

## Going deeper

- Revisit lesson 4's pushState/replaceState mechanics — this lesson is that lesson applied per-control-type, not new History API surface.
- Revisit lesson 5's serialization patterns for arrays and booleans — selection sets and drawer-open flags reuse exactly those encodings.
- Look at how a real complex product you use daily (an email client's inbox, a spreadsheet-like admin table, a shopping site's PLP with filters+sort+pagination) encodes its own query string. Open dev tools, watch the URL change as you interact, and reverse-engineer their push/replace choices — you'll find real products get some of these wrong (sort thrashing history, or selection not surviving refresh) which is itself instructive about what happens when the vocabulary in this lesson isn't applied deliberately.
- Lesson 8 picks up immediately where this one's "cold-load reconstruction note" leaves off: turning a URL with five populated slices into five correctly-initialized pieces of UI on first paint.

## Check yourself

1. A table has a sort column and a page number. A user is on page 4, sorted by name. They click a different column to sort by price. What should happen to the `page` param, and why?
2. Why does row selection usually get `replaceState` (or get excluded from the URL entirely) rather than `pushState`, even though it's clearly "state"?
3. What's wrong with `router.push({ query: { tab: 'settings' } })` on a screen that also has `sort`, `page`, and `panel` params currently set?
4. Give one example of a modal that *should* be in the URL and one that should *not* — and name the test that distinguishes them.
5. A wizard pushes a new history entry on every "Next" click. The wizard's own "Previous" button also pushes a new entry. What UX problem does this create?

<details><summary>Answers</summary>

1. It should reset to `page=1` (or be removed, if 1 is the default) — a dependent reset. The old page number belongs to the old sort order and is likely to land on an empty or wildly different page in the new order.
2. Because selection changes at high frequency (every click) and rarely represents a "view" someone would want to bookmark or walk back through one click at a time — it's closer to an in-progress intent than a navigable state. Apply the paste test: would anyone share a link to "these particular 12 rows selected"? Usually not.
3. It overwrites the entire query object with just `{ tab: 'settings' }`, silently discarding `sort`, `page`, and `panel`. The fix is to read the current `URLSearchParams`, merge in the new `tab` value, and push/replace the merged result.
4. Should be in URL: a "quick view" product modal opened by clicking an item — it has real shareable content and a Back that closes it feels like real navigation. Should not be in URL: a "are you sure you want to delete this?" confirmation dialog — Back closing it would be surprising since the user never felt like they "went" anywhere. The test: would a user expect the Back button to affect this, and would anyone want to share a link that lands on it open?
5. It creates lopsided or duplicated history entries — going Next, Next, Previous, Next can leave a stack with a stray branch, so browser Back doesn't retrace the path the user actually experienced. The in-app Previous button should generally call `history.back()` rather than push its own new entry.

</details>

## TL;DR

- Every stateful control on a screen (tab, sort, page, selection, drawer, modal, wizard step) is a "slice" — give each its own URL key and value encoding.
- Tabs, drawers-from-clicks, modals-with-content, and wizard-forward-steps are typically `pushState` — they're real Back-button-worthy navigations.
- Sort, high-frequency pagination side-effects, and selection are typically `replaceState` — or excluded from the URL entirely if they fail the paste test.
- Never overwrite the whole query string on one slice's change — read, clone, mutate only your key, merge back.
- Explicitly enumerate *dependent resets* (e.g., filter change → reset page) — the silent-empty-state bug is the most common failure mode in this lesson.
- Encode selection as IDs, not full row data.
- Confirmation dialogs and transient toasts don't belong in the URL — not everything visible is "screen state" in the URL sense.
- Decide deliberately whether a wizard's own Previous button calls `history.back()` or pushes a fresh entry — don't let it default into a broken stack.
- Verify with the multi-slice paste test: set every slice non-default, copy the URL, reload in a new tab, confirm full restoration.
