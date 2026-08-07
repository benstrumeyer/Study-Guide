# Tables and Data Grids — The Enterprise Workhorse UI

## Concepts Ladder

Almost every internal tool, admin panel, and B2B product is, underneath, a table — and the naive version dies the moment real data arrives: 100,000 rows freeze the browser, a shared "sorted and filtered" view can't be linked, "select all" quietly means "select the 50 rows you happened to scroll past," and the whole thing is unusable by keyboard. This ladder builds a data grid the way the enterprise actually needs it: rendering 100k rows without jank *and* without loading 100k rows, keeping server-driven sort/filter/paging in sync with the URL, getting selection and bulk actions right across pages the client never fetched, and making the result accessible, editable, and maintainable. Each rung adds one load-bearing capability and assumes only the ones below it.

---

## Rung 1 — [Beginner] Table Anatomy

**Cluster: What a table is for, and its semantic skeleton**

Before any framework, a table is a way to show records that share the same fields so a human can scan down a column and across a row. This rung teaches the judgment call first — when tabular data truly belongs in a table versus a list, a set of cards, or a chart — because a table forced onto non-tabular data is the most common early mistake. Then it builds the correct semantic skeleton: `table`, `thead`, `tbody`, `tr`, `th` with a `scope`, `td`, and `caption`. Semantic markup is not pedantry; it is what gives you keyboard order, screen-reader row/column association, and sane copy-paste for free, long before you write a line of JavaScript.

The vocabulary matters here: a *row* is one record, a *column* is one field across all records, a *cell* is their intersection, and a *header* labels a column or row. "Table" and "grid" are used loosely in the wild, but you should reserve "grid" for the interactive, keyboard-navigable, edit-and-select widget you'll build later, and "table" for the presentational display of rows.

**Handle:** Build a correct, semantic, static HTML table for a real dataset, and write one paragraph defending why a table — not cards or a list — is the right container for it.

---

## Rung 2 — [Beginner] Data In, Grid Out

**Cluster: Column definitions and rendering from data**

A real grid is never hand-written row by row; it renders from an array of row objects plus a *separate* list of column definitions. This rung installs that separation as the central abstraction. A column definition is a small config object: a header label, an accessor that says which field the column reads, a cell renderer that decides how the value is displayed, plus alignment and width. Decoupling the columns (how to display) from the rows (what the data is) is what lets one grid component serve every screen in the app.

Two beginner traps live here. The first is formatting for display while corrupting the source — you format a date or currency *at render time*, never by mutating the underlying value, so sorting and editing still see the real data. The second is keys: each row needs a stable identity (a real id), because using the array index as the key silently breaks selection, editing, and animations the instant rows reorder or filter.

**Handle:** Render a grid from a data array driven entirely by a column-definition array, with at least three differently-formatted cell types (e.g. date, currency, boolean) and stable row keys — swapping in a new dataset with the same shape should require zero markup changes.

---

## Rung 3 — [Novice] Client-Side Sort, Filter, Paginate

**Cluster: Derived views over an in-memory dataset**

When the whole dataset comfortably fits in the browser, sort, filter, and pagination are just pure transforms from source data plus a query to a visible slice. This rung teaches them as *derived state*: you never mutate the source array, you compute the view from it. Sorting needs type-aware comparators — numbers numerically, strings by locale, dates chronologically, and nulls parked consistently at one end. Filtering is a set of composable predicates ANDed together. Client pagination is just slicing the sorted, filtered result.

The discipline is memoization: the sort/filter pipeline should recompute only when its inputs change, not on every render, or a few thousand rows will make typing in a filter box feel like wading through mud. And the honest lesson of this rung is its own ceiling — this approach is clean and correct up to a few thousand rows, and then it stops scaling. Knowing exactly why, and what symptoms announce the wall, is what sets up every rung above.

**Handle:** Implement client-side multi-column sort, multi-field filtering, and pagination as a memoized derived pipeline over an in-memory dataset, then load it with progressively larger data until you can describe the point where it degrades and why.

---

## Rung 4 — [Novice] The DOM Ceiling and Windowing

**Cluster: Virtualization — rendering only what's visible**

Put 100,000 `tr` elements in the DOM and the browser buckles: layout and reflow costs scale with node count, memory balloons, and every scroll repaints a mountain of off-screen elements. The fix is windowing (a.k.a. virtualization): the DOM only ever holds the handful of rows actually on screen, plus a small overscan buffer above and below to hide scroll latency. This rung builds the mechanism — a scroll container, a spacer sized to `rowCount × rowHeight` so the scrollbar is honest, and an absolutely-positioned or transform-offset window of real rows whose contents swap as you scroll.

Fixed row height makes the scroll math trivial; variable or content-measured height is the hard mode, requiring measurement and estimation. Crucially, virtualization *lies* to the browser — rows that aren't rendered don't exist — so native find-in-page can't find them, Tab can't reach them, and `colspan`, sticky headers, and grouped rows all need special care. Knowing what windowing breaks is as important as knowing that it works, because those breakages are exactly what you'll pay down in later rungs (accessibility, sticky headers).

**Handle:** Virtualize a 100k-row grid so it scrolls at 60fps with a bounded number of DOM rows, then enumerate three things virtualization broke (e.g. find-in-page, focus, sticky headers) and how you'd address each.

---

## Rung 5 — [Intermediate] Server-Driven Data

**Cluster: Pushing sort, filter, and paging to the server**

Virtualization solves rendering, not loading — you still cannot ship 100k rows over the wire. The enterprise answer is to make the server do the sorting, filtering, and paging, and send the client only the page it's showing: render 100k rows' worth of *views* while loading a few dozen rows at a time. This rung designs the request contract — page or cursor, page size, a sort spec, and a filter spec — and makes the deliberate choice between offset pagination (simple, but slow on deep pages and wrong under live inserts) and cursor/keyset pagination (stable and fast, but no random page jumps and awkward total counts).

The real difficulty is asynchrony. Filter input must be debounced so every keystroke isn't a query. Responses arrive out of order, so a slow earlier request must never overwrite a fast later one — you cancel or version requests and ignore stale results. You decide how to handle total count when the server can't cheaply provide it. And when a single server page is still large, you compose server paging *with* the row virtualization from rung 4, so the two techniques stack instead of competing.

**Handle:** Wire a grid to a paginated server endpoint with server-side sort and filter, debounced input, and stale-response protection, and write a short note choosing offset vs cursor pagination for a stated scenario and defending it.

---

## Rung 6 — [Intermediate] State That Survives

**Cluster: URL sync, persistence, and saved views**

Once the server drives the data, the table's *state* — which sort, which filters, which search, which page and page size, which column config — becomes the thing that matters, and by default it evaporates on reload and can't be shared. This rung makes that state durable. You treat it as one source of truth and serialize the shareable part into the URL query string, so a filtered, sorted view is a link a coworker can open, the back button restores the previous view, and reload lands you exactly where you were. Doing this well means typed serialization, omitting defaults to keep URLs clean, and debouncing so rapid changes don't spam history.

On top of URL state you build saved/named views ("My open tickets," "High-value accounts") and a server-state cache with stale-while-revalidate, so revisiting a view paints instantly from cache and refreshes in the background. The clarifying model of this rung is the three distinct layers of state: ephemeral UI state (a hover, an open menu), URL state (the shareable query), and cached server state (the fetched rows) — conflating them is the source of most table-state bugs.

**Handle:** Make full table state — sort, filters, search, page, page size — round-trip through the URL so a view survives reload and back/forward and is shareable by link, then add at least one saved named view on top.

---

## Rung 7 — [Advanced] Selection and Bulk Actions Across Pages

**Cluster: Selection as a query, and bulk actions with partial failure**

Selection looks trivial until the data is server-paged. The user filters to 40,000 matching rows, clicks "select all," and triggers a bulk action — but the client has only ever loaded 50 of those rows. Modeling selection as a list of selected IDs is therefore a trap; the correct model is *selection as a query*: the current filter, plus an include set and an exclude set for individual overrides. This rung teaches the crucial distinction between "select all on this page" (a concrete, known list) and "select all matching the filter" (a description the server must resolve), and how to keep an accurate selected-count and a clear picture of the action's blast radius in front of the user.

Executing the bulk action is its own problem. It runs server-side against the selection query, it can partially fail — 39,900 rows updated, 100 rejected — and the UI must surface that honestly rather than claiming total success. You reflect results optimistically where safe, then reconcile with server truth, and you make destructive bulk actions confirm against the *real* count, not the number of rows currently on screen.

**Handle:** Implement selection that supports "select all N matching the current filter" across unloaded server pages, modeled as filter + include/exclude sets, and wire a bulk action that reports partial success/failure against the true selected count.

---

## Rung 8 — [Advanced] Interactive Columns and Inline Editing

**Cluster: Resize, reorder, pin/freeze, sticky headers, and editing in place**

This rung makes the grid feel like a tool rather than a report. On the column axis: resize, reorder, show/hide, and pin/freeze columns, with that per-user configuration persisted so it survives across sessions. Frozen (pinned) columns and sticky headers are deceptively hard because they must stay glued during horizontal and vertical scroll *and* coexist with the virtualization from rung 4 — the frozen column can't be a row that windowing has unmounted. Getting the layering, scroll sync, and shadows right is most of the work.

On the cell axis: inline editing turns the grid into something spreadsheet-like. You design explicit edit modes (view vs edit, single-cell vs row edit), per-cell validation, dirty-state tracking so unsaved edits are visible, optimistic save with rollback when the server rejects, and keyboard navigation between cells (arrows, Tab, Enter to commit, Escape to cancel). The deep question underneath is *where edited state lives* and how it reconciles with the cached server rows and with edits other users may be making at the same time.

**Handle:** Ship a grid with resizable, reorderable, and at least one frozen column (config persisted), plus inline cell editing with validation, dirty-state, optimistic save-and-rollback, and keyboard cell navigation.

---

## Rung 9 — [Expert] Accessibility and the Polish States

**Cluster: Keyboard and screen-reader access, plus the full state matrix**

A grid that only works with a mouse and only shows the happy path is unfinished. This rung makes it accessible from first principles: you choose deliberately between native `table` semantics (best when the grid is mostly presentational) and the ARIA `grid` role (needed for a spreadsheet-like editable, navigable widget), and you implement the keyboard model with roving tabindex or `aria-activedescendant` so exactly one cell is the tab stop and arrows move focus. You announce sort direction with `aria-sort`, expose row and column counts so screen readers can report "row 40,000 of 100,000" even though virtualization has only mounted 30 rows, and you make sure windowing never lies to the accessibility tree.

The other half is the state matrix that distinguishes a toy from a product: a first-load skeleton, a true empty state, a filtered-to-empty state (which needs a "clear filters" affordance, not "no data"), partial and error states, and end-of-data. Export belongs here too — CSV/Excel for small sets in the browser, but server-side generation once the export exceeds what the client should hold — as does a genuine strategy for tables on small screens, where a naive grid is unusable.

**Handle:** Make a virtualized grid fully keyboard-navigable and screen-reader-correct (roving focus, `aria-sort`, honest row/column counts), and implement the distinct empty, filtered-empty, loading, error, and end-of-data states plus a working export.

---

## Rung 10 — [Master] Build-vs-Adopt and Architecting the Grid

**Cluster: The library decision and the org-level grid system**

At the top you stop building one grid and start deciding how an organization should get grids at all. The core call is build-vs-adopt: a headless library like TanStack Table (you own the markup and styling, it owns the logic), a full-featured commercial grid like AG Grid or MUI Data Grid (batteries included, but licensing, bundle weight, and an extensibility ceiling), or hand-rolled (maximum control, maximum maintenance). You make that call on evidence — accessibility maturity, extensibility ceiling, bundle size, license cost, and total cost of ownership over years — not on novelty, and you can defend it to skeptics.

Then you architect the reusable grid abstraction: a single internal contract so every team gets virtualization, server-driven state, URL sync, selection, editing, and accessibility for free instead of re-solving them per screen and shipping ten inconsistent, half-accessible tables. You set performance budgets that must hold at 100k rows, compose every decision from the rungs below into one coherent system whose parts reinforce each other, and — the hardest judgment — you name the cases where the right answer is *not a grid*: a search-and-detail flow, a chart, or a report. You also set the triggers that would make you revisit the whole design.

**Handle:** Write and defend a build-vs-adopt decision for a real product (headless vs full grid vs hand-rolled, scored on extensibility, a11y, bundle, licensing, and TCO), and sketch the reusable grid contract you'd give an org so every screen inherits virtualization, server-state, selection, and accessibility.

---

## The Ladder at a Glance

1. **[Table Anatomy](./lessons/L01-table-anatomy.md)** — when data belongs in a table, and its semantic skeleton.
2. **[Data In, Grid Out](./lessons/L02-data-in-grid-out.md)** — render from a data array driven by column definitions.
3. **[Client-Side Sort, Filter, Paginate](./lessons/L03-client-side-sort-filter-paginate.md)** — derived views over an in-memory dataset, and their ceiling.
4. **[The DOM Ceiling and Windowing](./lessons/L04-windowing-virtualization.md)** — virtualize so only visible rows are in the DOM.
5. **[Server-Driven Data](./lessons/L05-server-driven-data.md)** — push sort/filter/paging to the server; render 100k without loading 100k.
6. **[State That Survives](./lessons/L06-url-sync-and-saved-views.md)** — sync table state to the URL; saved views and server-state cache.
7. **[Selection and Bulk Actions Across Pages](./lessons/L07-selection-and-bulk-actions.md)** — selection as a query; bulk actions with partial failure.
8. **[Interactive Columns and Inline Editing](./lessons/L08-interactive-columns-inline-editing.md)** — resize/reorder/pin, sticky headers, edit in place.
9. **[Accessibility and the Polish States](./lessons/L09-accessibility-and-polish-states.md)** — keyboard and screen-reader access; empty/loading/error/export.
10. **[Build-vs-Adopt and Architecting the Grid](./lessons/L10-build-vs-adopt-architecture.md)** — headless vs full vs hand-rolled; the org-level grid contract.
