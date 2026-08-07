# Interactive Columns and Inline Editing
> The grid stops being a read-only report and becomes a workspace: columns move, cells edit, and every one of those interactions has to survive a viewport that only renders what's visible.

**Tier:** 8/10 - Interactive Columns and Inline Editing | **Lesson handle:** `interactive-columns-inline-editing`

## Intuition

Think about the last time you used a spreadsheet versus the last time you used a read-only report. The spreadsheet felt alive — you dragged a column wider because a value was truncated, you pinned the name column so it stayed put while you scrolled sideways through quarters, you double-clicked a cell and typed a new number. The report just sat there. Your job in this lesson is to make a virtualized grid feel like the spreadsheet without losing the thing that made virtualization work in the first place: only rendering what's on screen.

That tension is the whole lesson. Every feature here — resize, reorder, pin, sticky headers, inline editing — is easy to build in isolation and easy to get wrong in combination with windowing (Lesson 4). A column that's pinned needs to stay pinned across virtualized row renders. An editable cell needs to know its row might not be mounted a second from now. A keyboard-navigable grid needs "next cell" to mean something when 99,970 of the rows aren't in the DOM.

The mental model: **column configuration is state, not layout.** Width, order, pinned-or-not, and visibility are no longer things CSS decides once — they're state you track, persist, and feed into both the header and the virtualizer on every render. And **inline editing is a state machine per cell**, not a stray `onBlur` handler — because the moment you allow a save to fail, "did this save" needs an honest answer.

## What's actually happening

### Column state is a first-class model, separate from column definitions

Recall from Lesson 2 that column *definitions* describe what a column is (a `key`, a header label, a formatter, an accessor). That doesn't change here. What's new is column *state*: the mutable, per-user, per-session (or per-saved-view, see Lesson 6) record of how those definitions are currently arranged.

```
columnDef   = { key, header, accessor, formatter, sortable, editable }   // static, code-owned
columnState = { key, width, order, pinned, visible }                     // dynamic, user-owned
```

Keep these separate. The definition is shipped in your bundle. The state is data — it can live in component state, in the URL, in a saved view, in a user-preferences row in your database. Merging them (e.g., baking a live `width` into the same object the developer wrote `formatter` into) makes persistence and reset-to-default painful, because you can't tell what's "config" and what's "user override" anymore.

Rendering a header cell becomes: look up the definition by key, look up the current state by key, render using both. Reordering means changing an `order` array of keys, not moving objects around in the definitions array.

### Resize: track width, don't let the browser own it

Native HTML tables can autosize columns to content, but the moment you virtualize rows (Lesson 4), autosizing breaks — the browser can't measure content that isn't rendered. So column widths in a serious data grid are **explicit pixel (or fr-unit) values you own in state**, applied via inline style or CSS custom properties, not left to table layout algorithms.

The drag interaction itself is the easy part: pointer-down on a resize handle captures the starting width and pointer X, pointer-move computes a delta and updates state (usually clamped to a min width so a column can't be dragged to zero and become unreachable), pointer-up commits. The part people get wrong is *where* that width state lives relative to the virtualized rows: if every row independently reads column width from context on every render, a resize drag can cause thousands of row re-renders per pixel of movement, which is the same jank problem Lesson 4 spent an entire lesson solving. The fix is the same discipline as always — resize state changes should invalidate only what must repaint (usually: use CSS variables scoped to the grid container so browser style recalculation handles width propagation without React/Vue/etc. re-rendering every row's JS).

### Reorder: an index array, and a drop-target calculation

Column reordering is drag-and-drop on header cells. The state change is simple — you're reordering an array of column keys. The part that trips people up is that **the visual drag preview and the eventual row layout must read from the same order array**, or you get the classic bug where headers show the new order but data columns don't move until a re-render fixes it. Resolve reordering by writing the new order to state on drop (not continuously during drag), and derive both the header row and every data row's column layout from that one array.

### Pin/freeze: two overlapping scroll containers, not a CSS trick alone

"Frozen columns" (pinned left/right so they stay visible while scrolling horizontally) is the column-axis analog of a sticky header. In principle `position: sticky` can pin a column the same way it pins a header row. In practice, once you're virtualizing rows for performance, you typically render the pinned and scrollable regions as **separate synchronized panes**: a left pinned pane, a center scrollable pane, and optionally a right pinned pane, each rendering the *same* virtualized row window but a different slice of columns, with vertical scroll position kept in sync across all three (one drives, the others follow via a synced `scrollTop`, or a shared virtualizer that all three panes read from).

Why not pure CSS `position: sticky` for columns too? It can work for a *modest* number of pinned columns with a plain table, but it stacks badly with row virtualization frameworks that use absolute positioning for row placement (common technique, see Lesson 4) — sticky needs an ancestor scroll container it can stick within, and virtualized rows are often positioned absolutely inside a tall spacer div, which changes the containing-block math. Most production-grade grids resolve this with the multi-pane approach rather than fighting sticky positioning through a virtualizer.

Sticky headers (pinning the header row while rows scroll vertically) are the more tractable version of this problem: one axis, and the header row is not virtualized (there's only one of it), so `position: sticky; top: 0` inside the scroll container usually just works — the header only complicates things when you also need it to stay aligned with pinned *columns*, at which point the header itself needs the same pane-splitting.

```mermaid
graph TD
    A[Grid container: one scroll region] --> B[Left pinned pane]
    A --> C[Center scrollable pane]
    A --> D[Right pinned pane]
    B --> E["Renders columns 1-2, current row window"]
    C --> F["Renders columns 3-40, current row window, virtualized"]
    D --> G["Renders column 41, current row window"]
    H[Shared vertical scroll position] --> B
    H --> C
    H --> D
```
**Pinned columns aren't a CSS trick layered on the grid — they're separate panes sharing one row-virtualization window and one scroll position.**

### Sticky headers need `aria-sort` wired to the same state you already track

You built sort state in Lesson 3 and pushed it server-side in Lesson 5. The header UI work here is just exposing that state visually and to assistive tech: an arrow glyph reflecting current sort direction, and `aria-sort="ascending" | "descending" | "none"` on the `<th>`. This is cheap to add now and expensive to retrofit later once markup has calcified, so do it as part of the header component, not as a follow-up accessibility pass. (Lesson 9 covers the rest of the accessibility surface — this is the one piece that belongs here because it's part of the same header component you're already touching for pinning and sticky behavior.)

### Inline editing: a per-cell state machine

The naive version of inline editing is "click a cell, swap in an `<input>`, save `onBlur`." This works in a demo and falls apart under real conditions: what if the save fails? What if the user tabs to the next cell before the save resolves? What if the value is invalid? What if two saves for the same row race?

Model each editable cell as a small state machine:

```mermaid
stateDiagram-v2
    [*] --> Viewing
    Viewing --> Editing: click / Enter
    Editing --> Validating: keystroke
    Validating --> Editing: invalid, show inline error
    Validating --> Saving: valid + commit (blur/Enter/Tab)
    Editing --> Viewing: Escape, discard
    Saving --> Viewing: success
    Saving --> Error: request fails
    Error --> Editing: rolled back, value restored, error shown
```
**A cell is never just "text or input" — it's one of five explicit states, and Saving always has two possible exits.**

Key decisions this diagram forces you to make explicitly, rather than by accident:

- **Validation is client-side and synchronous where possible**, checked on every keystroke or on commit, so the user isn't waiting on a round trip to learn a value is malformed. Server-side validation still runs on save (never trust the client alone), but the fast path should catch obvious errors (empty required field, wrong type, out of range) before a request is even sent.
- **Dirty state is tracked per cell (and rolled up per row)**, independent of save state, so you can show "unsaved changes" indicators, warn on navigation away, or support a batch "save all" pattern if your grid allows editing several cells before committing.
- **Optimistic update, with a rollback path that actually works.** The standard pattern: on commit, immediately update the displayed value (optimistic), fire the save request, and if it fails, restore the previous value and surface an error — usually inline on the cell, not just a toast, because a toast that scrolls out of view leaves the user with no idea *which* of the 40 visible cells silently reverted. This means you must hold onto the pre-edit value until the save resolves, not discard it the moment you optimistically render the new one.
- **Race protection.** If a user can move to another cell (or another row) before a save resolves — which they can, that's the entire point of inline editing being fast — a slow response for an earlier edit must not clobber a newer edit to the same cell that already landed. The same staleness-guard pattern from Lesson 5 (tag each request, ignore responses that aren't for the latest request) applies here per-cell, not just per-page-of-data.

> **Common misconception:** "Optimistic update" means you update the UI and don't worry about failure. It actually means the *opposite* — you're taking on more bookkeeping (holding the previous value, tracking in-flight state, wiring a rollback path) in exchange for a UI that feels instant. If you're not prepared to handle the failure case, you don't have optimistic updates, you have a UI that lies when the network hiccups.

### Keyboard cell navigation through a virtualized viewport

A spreadsheet-like grid needs arrow keys to move focus cell-to-cell, Tab/Shift+Tab to move across then wrap to the next row, Enter to commit an edit and move down, Escape to cancel. The standard technique for keyboard navigation in a grid of many focusable elements is **roving tabindex**: only one cell in the whole grid has `tabindex="0"` at a time (the "active" cell), every other focusable cell has `tabindex="-1"`, and arrow-key handlers move the active-cell pointer and call `.focus()` on the new target. This keeps the grid a single Tab stop from the outside world instead of forcing users to Tab through hundreds of cells to get past it — real content for Lesson 9, but the reason it's mentioned here is that roving tabindex and virtualization interact.

The interaction: if the active cell scrolls out of the virtualized window, its DOM node gets unmounted. Arrow-key navigation has to be resilient to "the cell I want to move focus to isn't rendered yet" — the usual fix is to update navigation state (row index, column index) first, ask the virtualizer to scroll that row into view if it's outside the current window, wait for it to mount, *then* call `.focus()` on it, rather than assuming the target DOM node already exists. This is the same "index math, not DOM math" discipline from Lesson 4 applied to focus management instead of scroll position.

## The workflow (copy this)

1. **Split column definitions from column state.** Definitions are static and code-owned; state (`width`, `order`, `pinned`, `visible`) is dynamic and lives wherever your persisted-state layer already lives (component state now, URL/saved-view later per Lesson 6).
2. **Resize:** pointer handlers update a width map in state on drag; apply widths via CSS custom properties scoped to the grid so row re-renders aren't triggered per pixel of drag movement.
3. **Reorder:** drag-and-drop on header cells mutates a single `order: string[]` array on drop; both header and row rendering derive column layout from that one array — never let them diverge.
4. **Pin:** for anything beyond a couple of pinned columns under virtualization, split into synchronized panes (left-pinned / scrollable / right-pinned) sharing one vertical scroll position and one row-virtualization window, rather than relying on `position: sticky` fighting an absolutely-positioned virtualizer.
5. **Sticky header:** `position: sticky; top: 0` on the header row inside the scroll container (the header itself is not virtualized, so this is the easy axis); wire `aria-sort` and a visual sort indicator to the sort state you already have from Lesson 3/5.
6. **Inline editing:** implement the cell as an explicit state machine (Viewing → Editing → Validating → Saving → Viewing/Error), not an input swapped in on click with a bare `onBlur` save.
7. **Optimistic save:** hold the pre-edit value, update the display immediately on commit, fire the request, roll back to the held value and show an inline error on failure. Tag requests so a late response can't clobber a newer edit to the same cell.
8. **Keyboard navigation:** implement roving tabindex (one active cell at `tabindex="0"`, rest at `-1`); on arrow-key movement, update navigation state first, ask the virtualizer to bring the target row into view if needed, then focus once it's mounted.

## Produce the artifact

Build on your Lesson 5 server-driven grid (or a fresh virtualized grid if you're jumping in here). Produce a small working grid — plain HTML/CSS/JS or your framework of choice — with:

- At least 4 columns, one of them editable (a text or number field).
- Column resize via a drag handle on the header border, with width state visibly persisting across a re-render (e.g., trigger a sort and confirm the column doesn't snap back to a default width).
- Column reorder via drag-and-drop of at least two header cells, confirming the data columns follow.
- One pinned column (left) that stays visible while the rest scrolls horizontally — this only matters if you have enough columns to force horizontal scroll, so add columns until you do.
- A sticky header that stays visible while rows scroll vertically.
- Inline editing on one column implemented as the explicit state machine above: click to edit, Enter/blur to commit, Escape to cancel, a simulated save (e.g., `Promise` with `setTimeout` and a coin-flip failure) that on failure rolls the cell back to its previous value and shows an inline error — do this deliberately, force the failure path with a hardcoded reject at least once, and confirm the rollback actually restores the old value rather than leaving the cell blank or stuck in "Saving."
- Basic arrow-key navigation between cells using roving tabindex.

Write down, in a short README or comment block: which of these features you implemented with a library primitive versus by hand, and where the pinned-column or roving-tabindex logic surprised you. That note is your evidence for Lesson 10's build-vs-adopt decision.

## Pitfalls

- **Baking live width into the same object as the column definition.** Now you can't tell shipped config from user override, and "reset to default" has nothing to reset to.
- **Re-rendering every row on every pixel of a resize drag.** If width lookup happens inside each row's render function reading from a fast-changing state value, you've reintroduced the jank Lesson 4 eliminated. Scope width changes to CSS so the browser, not your framework, handles the repaint.
- **Reordering by mutating the definitions array instead of an order array.** This tangles "what a column is" with "where it currently sits," and makes syncing header and row layout error-prone.
- **Relying on `position: sticky` for pinned columns inside a row-virtualizer that positions rows absolutely.** It can look right in a quick test and then silently break the moment a parent adds `overflow: hidden` or `transform` somewhere in the ancestor chain (both create new containing blocks / stacking contexts that break sticky). Prefer synchronized panes for anything beyond a light one-column pin.
- **`onBlur`-only save with no explicit state.** You can't answer "did this save?" for a specific cell after the fact, you have no rollback value to restore on failure, and a fast typist can trigger overlapping saves for the same cell with no ordering guarantee.
- **Optimistic update with no held rollback value.** If you don't keep the pre-edit value around until the save actually resolves, failure has nothing to restore to — you either leave the wrong (optimistic) value in place or blank the cell.
- **No request tagging on save.** Two edits to the same cell in quick succession, where the first (slow) response arrives after the second (fast) one, can silently overwrite a newer, already-saved value with a stale one.
- **Roving tabindex that assumes the DOM node it wants to focus already exists.** Arrow-key navigation past the visible window needs to trigger a scroll-into-view and wait for the row to mount before calling `.focus()`.
- **Treating inline editing as "add an input" without validation.** Silent bad data (an empty required field saved as empty string, a negative number where only positive makes sense) is worse than a blocked save, because it looks successful.

## Terms used

- **Column state vs. column definition** — definition is the static, code-owned description of a column (key, header, formatter); state is the dynamic, user-owned record of its current width/order/pinned/visible status.
- **Pinned/frozen column** — a column that stays fixed in place (usually left or right) while the rest of the grid scrolls horizontally.
- **Synchronized panes** — the technique of splitting a grid into separate scroll regions (pinned-left, scrollable-center, pinned-right) that share one vertical scroll position and one row-virtualization window.
- **Roving tabindex** — an accessibility pattern where only one element in a composite widget has `tabindex="0"` at a time, and arrow keys move that designation, keeping the whole widget a single Tab stop.
- **Optimistic update** — updating the UI immediately on a user action, before the server confirms, with an explicit rollback path if the server rejects it.
- **Dirty state** — a flag (per cell or per row) indicating a value has been changed locally but not yet confirmed saved.
- **Request tagging / staleness guard** — attaching an identifier or timestamp to an outgoing request so a response can be checked against "is this still the latest request for this target" before being applied, preventing a slow, stale response from overwriting a newer state.
- **`aria-sort`** — the ARIA attribute on a `<th>` communicating current sort direction (`ascending`, `descending`, `none`) to assistive technology.

## Going deeper

- Compare how a headless grid library (a library that gives you state/logic primitives with no rendered markup or styling) handles column pinning versus a full-featured grid component — the headless approach usually exposes exactly the pane-splitting logic described above as a hook, while a full-featured component hides it behind a `pinned: 'left'` prop. Neither is wrong; it's the build-vs-adopt tradeoff Lesson 10 will formalize.
- Look at how spreadsheet applications (which predate web grids entirely) handle "cell reference stays valid while column order changes" — it's a useful mental model for why column *state* (order) must be decoupled from column *identity* (key) in your own data model.
- If you want to push inline editing further: try multi-cell paste (pasting a block of clipboard data across several cells and rows at once) as a stretch exercise — it forces you to batch multiple state-machine transitions and multiple save requests coherently, which is a good stress test of whatever per-cell model you built here.

## Check yourself

<details><summary>Answers</summary>

1. **Why should column width/order/pinned state live separately from column definitions, rather than merged into one object?**
   Definitions are static and code-owned (what a column *is*); state is dynamic and user-owned (how it's *currently arranged*). Merging them makes it impossible to distinguish shipped config from user overrides, breaks "reset to default," and complicates persistence — you'd be persisting formatter functions alongside widths.

2. **Why does `position: sticky` often fail for pinned columns once row virtualization is involved, even though it works fine for a sticky header row?**
   Row virtualizers commonly position rows absolutely inside a spacer element to fake full-list height while rendering few DOM nodes; that absolute positioning (and any ancestor `overflow`/`transform`) can create containing blocks or stacking contexts that break sticky's positioning math along the column axis. The header row is a single, non-virtualized element, so it doesn't hit this problem — pinned columns, which must stay pinned across every virtualized row, do.

3. **What are the five states in the inline-editing cell state machine, and what are the two possible exits from "Saving"?**
   Viewing, Editing, Validating, Saving, Error (with Viewing also reachable directly from Editing via cancel). Saving exits either to Viewing (success) or Error (failure, triggering rollback).

4. **What does "optimistic update" actually require you to build, beyond just updating the UI immediately?**
   You must hold the pre-edit value until the save resolves, track in-flight save state, and wire an explicit rollback path (restore the held value, surface an error) for the failure case — otherwise you have a UI that lies when a save fails.

5. **Why can roving tabindex arrow-key navigation not simply call `.focus()` on the next cell in a virtualized grid?**
   The target cell's DOM node may not be mounted if it's currently outside the virtualized window. Navigation must update the logical position first, trigger the virtualizer to scroll the target row into view, wait for it to mount, and only then call `.focus()`.

</details>

## TL;DR

- Treat column width/order/pinned/visible as **state**, separate from the static column **definitions** — this is what makes persistence, reset, and saved views (Lesson 6) possible.
- Resize via a pixel-width map applied through CSS custom properties, not per-row JS re-renders, or drag becomes janky at scale.
- Reorder by mutating a single `order: string[]` array that both header and rows read from — never let them diverge.
- Pinned columns under virtualization usually need synchronized panes (pinned-left / scrollable / pinned-right sharing one scroll position), not `position: sticky` alone, because virtualizers position rows absolutely.
- Sticky headers are the easier axis (`position: sticky; top: 0`, header isn't virtualized) — wire `aria-sort` into it while you're there.
- Inline editing is a state machine (Viewing → Editing → Validating → Saving → Viewing/Error), not an input with a bare `onBlur` save.
- Optimistic updates require holding the pre-edit value and building a real rollback path — the UI updating instantly is the easy 10%.
- Tag save requests so a slow, stale response can't overwrite a newer edit to the same cell.
- Keyboard navigation uses roving tabindex (one `tabindex="0"` cell, rest `-1`), and must scroll a target row into the virtualized window *before* focusing it.
