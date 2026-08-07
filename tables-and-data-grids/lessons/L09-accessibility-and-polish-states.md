
# Accessibility and the Polish States
> A grid that only works for a mouse, on a fast network, with data that always loads, is a demo — not a product.

**Tier:** 9/10 - Accessibility and the Polish States | **Lesson handle:** `accessibility-and-polish-states`

## Intuition

Every rung before this one made the grid do more: virtualize, talk to a server, sync to the URL, select across pages, edit inline. This rung doesn't add a capability. It asks who can use the capabilities you already built, and what the grid looks like when the world doesn't cooperate.

Two people who never show up in a happy-path demo will show up in production on day one: someone who navigates with a keyboard because a mouse doesn't work for them, or because they're power-using your grid and a mouse is slower; and someone whose network hiccups, whose search returns nothing, whose export times out. If your grid only has one path — mouse, sighted, fast network, non-empty results — it has zero paths for a meaningful fraction of real usage. This lesson is about building the other paths, not as an afterthought bolted on before a compliance audit, but as load-bearing states the grid is always in.

The two halves of this lesson — keyboard/screen-reader access and the empty/loading/error/export matrix — look unrelated but share a root cause: both are about the grid communicating state honestly to someone who isn't watching a fully-rendered screen with a mouse in hand. A screen reader user needs the grid to *say* what's selected, sorted, and how many rows exist, because they can't just glance at it. A user on a slow connection needs the grid to *say* it's loading rather than silently look empty. Same problem, two audiences: don't let the UI's state live only in pixels.

## What's actually happening

### Native table vs ARIA grid — pick based on interaction model, not habit

You have two legitimate ways to make a table accessible, and picking the wrong one for your interaction model creates more bugs than it fixes.

**Native `<table>` with real `<th>`/`<scope>`/`<caption>`** (rung 1) gives you screen-reader table navigation for free — arrow-key-per-cell announcement of row/column headers, "row 4 of 20," `Ctrl+Alt+Arrow` table browsing in NVDA/JAWS — with zero JavaScript. Native semantics have been implemented and tested across screen readers for decades; you don't own that code, so you don't own its bugs. If your grid's interaction model is "read data, click a row, sort a column," native table markup covers the vast majority of what users need, virtualization complications aside (more below).

**ARIA grid (`role="grid"`, `role="row"`, `role="gridcell"`, `role="columnheader"`)** exists for a different interaction model: a spreadsheet-like widget where arrow keys move a focus cursor cell-by-cell, `Enter` opens a cell for editing, `Tab` leaves the grid entirely rather than moving to the next cell. This is the model rung 8's inline editing needs — you can't inline-edit a table where every cell is independently tab-stoppable, because tabbing through a wide grid to reach column J is unusable. ARIA grid trades away free native table navigation for a widget you fully own: you must implement roving tabindex, arrow-key handling, and cell-level `aria-selected` yourself, and you must get all of it right, because a half-implemented ARIA grid is worse than a plain table — it advertises interactivity the screen reader will announce ("grid, 3 columns") without actually delivering it.

The decision rule: if the grid is read-mostly (view, sort, filter, click-to-open-detail), use a native table. If the grid supports cell-level keyboard editing or cell-level selection, use ARIA grid — and budget real implementation time for roving tabindex and arrow navigation, it is not a drop-in.

```mermaid
flowchart TD
    A["Does a user ever need to focus\nan individual CELL (not a row)\nto edit or select it?"] -->|No — row-level actions only| B["Native table\nthead / tbody / th scope / caption"]
    A -->|Yes — inline editing or\ncell-level selection| C["ARIA grid\nrole=grid/row/gridcell + roving tabindex"]
    C --> D["You own: arrow-key navigation,\nroving tabindex, aria-selected per cell"]
    B --> E["Browser + screen reader own:\ntable navigation, header announcement"]
```
**Take the free semantics until cell-level interaction forces you to build your own — ARIA grid is a bigger commitment than the role attribute suggests.**

### Roving tabindex — why it exists

If every focusable cell in a grid has `tabindex="0"`, a keyboard user tabbing into a 50-column, 100-row grid needs thousands of `Tab` presses to get out the other side. Roving tabindex fixes this: exactly one cell in the whole grid has `tabindex="0"` at any time (the "active" cell); every other cell has `tabindex="-1"` (focusable via JS, not via Tab). Arrow keys move the active cell by updating which element has `tabindex="0"` and calling `.focus()` on it. Tab and Shift+Tab move focus *into* and *out of* the grid as a single stop, exactly like tabbing past a native `<select>`.

This is the same pattern used by any composite widget — menus, toolbars, tab lists — and it's worth recognizing as a pattern rather than a grid-specific trick: one tab stop for the whole widget, arrow keys navigate within it.

```mermaid
stateDiagram-v2
    [*] --> Untabbed
    Untabbed --> CellFocused: Tab into grid (lands on last-active or first cell)
    CellFocused --> CellFocused: Arrow keys move tabindex=0\nto adjacent cell
    CellFocused --> Editing: Enter (ARIA grid only)
    Editing --> CellFocused: Escape / commit
    CellFocused --> Untabbed: Tab / Shift+Tab (leaves grid entirely)
```
**One tab stop in, one tab stop out — arrows do all the moving in between.**

### Virtualization's collision with accessibility

Rung 4 established that windowing only renders visible rows plus overscan. That's a direct conflict with two things screen readers rely on: native table row-count announcement (a table with 40 DOM rows out of 100,000 logical rows announces "row 40 of 40," which is a lie), and `Ctrl+Home`/`Ctrl+End` table-wide navigation (there's nothing to navigate to off-screen — it isn't rendered).

There is no clean fix, only honest mitigations:
- Set `aria-rowcount` and `aria-rowindex` explicitly on the container/rows to the *logical* count and position, not the DOM count — this tells assistive tech the true scale even though most of the rows aren't in the DOM.
- Announce position changes ("row 4,021 of 100,000") via a live region when the user jumps via search/filter/goto, since the natural table-traversal cues are gone.
- Accept that free-form `Ctrl+End`-to-bottom browsing genuinely degrades in a virtualized grid, for sighted and screen-reader users alike — this is a real, disclosed tradeoff of windowing, not a bug you can code your way out of. If a user's core need is linear document-style browsing of everything, they need a different feature (export, or a paginated non-virtualized fallback) — not a fix to virtualization.

> **Common misconception:** "We added ARIA grid roles, so the grid is now accessible." Roles alone announce structure; they don't create keyboard behavior. A `<div role="gridcell">` with no `tabindex` handling and no arrow-key listener is a screen reader announcing "gridcell" over something a keyboard user cannot reach at all — objectively worse than a plain, unstyled `<table>`. ARIA is a promise about behavior, not a substitute for it.

### `aria-sort` and honest counts

`aria-sort="ascending"|"descending"|"none"` goes on the `<th>` of the currently-sorted column, told to screen readers as "Name, column header, sorted ascending, button." It is not decorative — it is the only way a screen reader user learns the sort state that a sighted user reads off a visual arrow icon. Set it on exactly one header at a time (or omit for multi-sort, announcing the primary sort key at minimum); don't leave a stale `aria-sort` on a column that's no longer driving the order.

"Honest counts" is the same idea applied to result totals. Rung 5 introduced server-driven pagination, which means the client frequently doesn't know the true row count — cursor pagination in particular may only know "there is a next page," not "there are 84,213 rows total." Do not fabricate a number to fill the UI. Options in order of preference: show the real count when the server provides it cheaply; show "1,000+" style truncated counts when the server gives you a capped count; show "many" or omit the count entirely rather than compute or guess one. A wrong count is worse than no count, for both a sighted user making a filtering decision and a screen reader user who has no other way to gauge scale.

### The state matrix

A grid is never just "showing data." At any moment it's in exactly one of a small number of states, and each one needs a deliberate UI, not a fallthrough.

| State | What the user sees | Design failure that ships without it |
|---|---|---|
| **Loading (initial)** | Skeleton rows or spinner, matching the eventual layout | Blank white screen — reads as broken, not "in progress" |
| **Loading (refetch)** | Existing rows stay visible, dimmed or with a subtle indicator | Full-content flash to a spinner and back — table appears to "reset" on every filter keystroke |
| **Empty (no data ever)** | Explanatory message + a next action ("Add your first record") | Same empty table chrome with no rows — indistinguishable from "still loading" or "broken" |
| **Empty (filtered to zero)** | "No results match your filters" + a way to clear them | Same generic empty state as "no data ever" — user doesn't know if the filter or the dataset is at fault |
| **Error** | What failed + a retry action; existing data stays if this was a refetch | Silent failure, stale spinner forever, or a full-page crash that loses filter/sort state |
| **Export in progress** | Explicit progress or async job status, not a blocked UI | UI locks/freezes for a large export with no feedback, or the tab is closed mid-export with no way to know if it worked |
| **Export complete/failed** | Download link or explicit failure with reason | File silently fails to download and the user has no idea whether to retry |

The two empty states deserve emphasis because they're the pair most commonly collapsed into one generic "No data" message, and collapsing them actively misleads the user: "no data ever" wants a create/import action, "filtered to zero" wants a clear-filters action, and offering the wrong one wastes the user's next click.

Export deserves its own note because it's the state most often designed as an afterthought bolted onto a finished grid. A 100,000-row export is not "run the same client render with no virtualization" — that reintroduces the rung-4 DOM ceiling in the worst possible spot (a background tab someone alt-tabbed away from). It has to be a server-side job: kick it off, return a job ID, poll or push a completion notification, and hand back a file link. The grid's job is to represent that job's state honestly — queued, running, done, failed — the same discipline as any other async state, not a special case.

```mermaid
sequenceDiagram
    participant U as User
    participant G as Grid UI
    participant S as Server

    U->>G: Click "Export all (100k rows)"
    G->>S: POST /export {filters, sort}
    S-->>G: 202 Accepted, jobId
    G->>U: Show "Export queued…" (UI stays usable)
    loop poll or push
        G->>S: GET /export/{jobId}
        S-->>G: status: running
    end
    S-->>G: status: done, downloadUrl
    G->>U: Show "Export ready" + download link
    Note over G,U: If status: failed, show reason + retry —<br/>never leave the last-known state stale
```
**Export is a background job with visible state, not a synchronous action the UI blocks on.**

## The workflow (copy this)

1. **Decide native table vs ARIA grid first**, before writing any interaction code — use the flowchart above. Retrofitting one to the other later means rewriting the entire keyboard-handling layer.
2. **If native table:** verify `<th scope="col">` on every column header, add `aria-sort` to the currently sorted header only, add a `<caption>` describing the grid's purpose, and stop — the browser does the rest.
3. **If ARIA grid:** implement roving tabindex before anything else (one `tabindex="0"` cell, everything else `-1`, arrow keys move it) — this is the foundation everything else (editing, cell selection) sits on.
4. **Wire `aria-rowcount`/`aria-rowindex`** to logical (not DOM) values if the grid is virtualized, so assistive tech knows true scale.
5. **Never fabricate a total.** Decide up front what the server can cheaply tell you (exact count / capped count / no count) and design the UI copy for that reality.
6. **Enumerate the state matrix explicitly** in the component's state type — `'loading' | 'empty-no-data' | 'empty-filtered' | 'error' | 'ready'` — so "what do we render for state X" is a switch statement with no fallthrough case, not an accumulation of ad hoc `isLoading && rows.length === 0 && !hasFilters` conditionals sprinkled through the render.
7. **Make refetch-loading distinct from initial-loading** — never blank the table to a spinner on a state that already has data on screen.
8. **Design export as an async job from the start** — job ID, status polling or push, explicit done/failed terminal states, and a UI that stays usable while it runs.
9. **Test with a keyboard only** (unplug the mouse, or don't touch it) and with a screen reader (VoiceOver on Mac, NVDA on Windows — both free) before calling any of this done. Reading the ARIA spec is not a substitute for hearing what your grid actually announces.

## Produce the artifact

Take a grid you've already built in this ladder — ideally the rung-8 inline-editing grid, since it's the one most likely to be ARIA grid rather than native table — and produce two things:

1. **A state-matrix table** (like the one above) specific to your grid: list every state it can be in, what renders for each, and what triggers the transition. If you can't name all the transitions, that's a sign some states are currently handled by accident (a stale spinner that happens to get overwritten) rather than by design.
2. **A five-minute keyboard-and-screen-reader pass**: unplug the mouse, turn on VoiceOver or NVDA, and try to (a) reach the grid, (b) understand its sort state from the announcement alone, (c) navigate to a specific cell/row, (d) trigger whatever action a sighted mouse user would click. Write down every place you reached for the mouse anyway — each one is a gap in your keyboard implementation, not a UI polish nit.

## Pitfalls

- **Adding ARIA roles without behavior.** `role="grid"` with no roving tabindex and no arrow-key handling actively lies to assistive tech about what the widget can do — worse than no ARIA at all.
- **Fabricating a total row count** because the server-driven pagination contract from rung 5 doesn't cheaply provide one. Show what you actually know, or show nothing.
- **`aria-rowcount` set to the DOM row count** in a virtualized grid instead of the logical count — announces "row 40 of 40" on a 100,000-row dataset.
- **One generic empty state** for both "no data exists" and "filters matched nothing" — different causes need different next actions.
- **Blanking the whole table to a loading spinner on every refetch** (e.g., every filter keystroke), destroying the user's visual anchor on data that was already correct.
- **Treating export as a synchronous client-side render of every row** — reintroduces the exact DOM-ceiling problem rung 4 solved, just relocated to an export button.
- **Stale `aria-sort`** left on a column after the sort changes elsewhere, or `aria-sort` applied to more than the column actually driving primary order.
- **Testing only with a mouse and only visually** — the fastest way to ship all of the above unnoticed.

## Terms used

- **Native table semantics** — accessibility behavior (table navigation, header announcement) the browser and screen reader provide for free from correct `<table>`/`<th scope>` markup, with no ARIA or JS required.
- **ARIA grid** — the `role="grid"`/`role="row"`/`role="gridcell"` pattern for widgets needing cell-level keyboard focus, e.g. spreadsheet-style editing; requires you to implement all navigation behavior yourself.
- **Roving tabindex** — keyboard pattern where one element in a composite widget holds `tabindex="0"` at a time (arrow keys move it) so the whole widget is a single Tab stop.
- **`aria-sort`** — attribute on a `<th>` (`ascending`/`descending`/`none`) telling assistive tech the current sort state of that column.
- **`aria-rowcount` / `aria-rowindex`** — attributes conveying the true logical row count/position in a virtualized grid, independent of how many rows are actually in the DOM.
- **Live region** — an ARIA region (`aria-live="polite"`/`"assertive"`) that announces dynamic changes (e.g., "row 4,021 of 100,000") to screen readers without requiring focus to move there.
- **State matrix** — the enumerated set of UI states a component can be in (loading, empty, error, ready, etc.) and the explicit render/transition for each, as opposed to ad hoc boolean-flag combinations.
- **Honest count** — a displayed total that reflects only what the server actually confirmed, never an estimate presented as exact.

## Going deeper

- The [W3C ARIA Authoring Practices Guide (APG) grid pattern](https://www.w3.org/WAI/ARIA/apg/patterns/grid/) is the canonical reference for roving tabindex and grid keyboard interaction — worth reading in full before implementing an ARIA grid, since the exact key-mapping conventions (what Home/End/PageUp do inside a grid) are easy to get subtly wrong from memory.
- Compare how a spreadsheet-like tool you use daily (a real spreadsheet app, or your email client's list view) handles focus with the mouse unplugged — most well-built list UIs are already roving-tabindex widgets, and noticing that pattern in the wild is the fastest way to internalize it.
- If your grid is virtualized and you need real `Ctrl+End`-to-bottom or find-in-page style browsing for accessibility reasons, look at what a non-virtualized fallback view or export-to-view flow would cost — sometimes the honest answer is "this feature needs a different view, not a fix to the virtualized one."

## Check yourself

<details>
<summary>Q1. A grid supports sorting and row-click-to-open, but no cell-level editing or cell-level selection. Native table or ARIA grid — and why?</summary>

Native table. There's no need for cell-level keyboard focus, so ARIA grid would cost you a full custom keyboard-navigation implementation for no behavioral benefit, and you'd give up the free, well-tested navigation a native `<table>` gets from the browser and screen reader.
</details>

<details>
<summary>Q2. Your virtualized grid shows "row 40 of 40" to a screen reader on a dataset with 100,000 rows. What's wrong, and what's the fix?</summary>

`aria-rowcount`/`aria-rowindex` are reflecting the DOM row count (only what's rendered in the window plus overscan) instead of the logical dataset size and the row's true logical position. Set those attributes to the logical values explicitly rather than letting them default to DOM structure.
</details>

<details>
<summary>Q3. Why does a filtered-to-zero-results empty state need to be visually distinct from a never-had-any-data empty state?</summary>

They call for different next actions — clear the filters vs. create/import the first record — and a generic "No data" message can't tell the user which one applies, wasting their next click and leaving them unsure whether the dataset or their filter choice is the reason nothing's showing.
</details>

<details>
<summary>Q4. Why is client-side rendering of every row a bad way to implement "export 100k rows to CSV"?</summary>

It reintroduces the DOM-ceiling problem virtualization was built to solve (rung 4) — rendering (or even just iterating/serializing) 100k rows synchronously on the client blocks or janks the tab, and if the user navigates away or closes the tab mid-export, the work is lost with no way to know it failed. Export should be a server-side async job with a job ID and pollable/pushed status, independent of what's currently rendered.
</details>

<details>
<summary>Q5. What's the practical difference in effort between adding `role="grid"` to your markup and actually shipping an accessible ARIA grid?</summary>

The role attribute alone changes only what's announced — a screen reader will now say "grid" instead of nothing in particular — but delivers zero keyboard behavior on its own. Shipping the real thing requires implementing roving tabindex, arrow-key cell navigation, and correct `aria-selected`/edit-mode handling yourself, since none of that comes from the role. A role with no implemented behavior is worse than plain markup because it promises interactivity a keyboard user then can't actually use.
</details>

## TL;DR

- Native `<table>` for read-mostly grids (free, well-tested navigation); ARIA grid only when you need cell-level keyboard focus (editing, cell selection) — and budget for building all its behavior yourself.
- Roving tabindex: one `tabindex="0"` cell at a time, arrows move it, Tab enters/exits the whole grid as one stop.
- Virtualization breaks native row-count/traversal cues for screen readers — set `aria-rowcount`/`aria-rowindex` to logical values, not DOM counts, and accept that free-form end-to-end browsing is a genuine, disclosed tradeoff.
- `aria-sort` on exactly the currently-sorted header is the screen-reader equivalent of the sighted user's sort-arrow icon — don't leave it stale.
- Never fabricate a total row count; show what the server actually confirmed, or say "many"/omit it.
- Treat grid state as an explicit enum (loading-initial, loading-refetch, empty-no-data, empty-filtered, error, ready) with a distinct render per state — not ad hoc boolean combinations.
- Refetch-loading must not blank away data the user already has on screen.
- Export is a server-side async job with visible queued/running/done/failed status — not a synchronous client render of every row.
- Test with the mouse unplugged and a real screen reader before calling any of this done — ARIA roles without verified behavior are worse than no ARIA at all.
