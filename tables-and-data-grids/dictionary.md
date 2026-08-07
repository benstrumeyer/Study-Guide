# Tables & Data Grids — Dictionary

**accessor** — A function or key path that pulls a cell's raw value out of a row object for a given column, independent of how that value is displayed. Separating the accessor from the renderer lets you sort/filter on the raw value while showing something else.

**aria-activedescendant** — An ARIA attribute on a container (the grid) that names the ID of the currently "focused" child cell without actually moving DOM focus there. Used with roving tabindex-style patterns to let screen readers announce the active cell while keyboard focus stays on the grid wrapper.

**ARIA grid role** — The `role="grid"` (or `treegrid`) pattern that tells assistive tech a table-like structure supports 2D keyboard navigation and interaction, not just static reading. It requires matching `row`, `gridcell`/`columnheader` roles and correct focus management to actually behave like a grid for screen reader users.

**aria-rowcount** — An ARIA attribute declaring the total number of rows in a dataset, including ones not currently rendered (e.g., in a virtualized or paginated grid). Lets assistive tech announce "row 12 of 100,000" even though only a handful of rows exist in the DOM.

**aria-sort** — An ARIA attribute on a column header indicating its current sort direction (`ascending`, `descending`, or `none`), so screen reader users get the same sort-state cue that sighted users get from a visual arrow icon.

**blast radius** — The scope of what a bulk action or optimistic update can affect if it goes wrong — how many rows, records, or downstream systems are touched by a single click. A core risk question for select-all-across-pages and bulk actions: "if this fails halfway, what's damaged?"

**bulk action** — An operation (delete, tag, export, status change) applied to a set of selected rows in one request rather than one at a time. Requires deciding how selection is represented on the wire (see selection as a query) and how partial failure is handled.

**bundle size** — The amount of JavaScript a table/grid library adds to your shipped bundle. A recurring tradeoff axis in build-vs-adopt: full-featured grids can add hundreds of KB, while headless libraries add much less because you supply the UI.

**build-vs-adopt** — The decision of whether to hand-build table/grid behavior (virtualization, sorting, selection, etc.) or adopt an existing library (headless or full-featured). Driven by how much of the behavior matrix you actually need versus the cost of a dependency.

**caption** — The `<caption>` HTML element that gives a table an accessible, visible or programmatic name/description, read by screen readers before the table content. Distinct from a heading above the table — a caption is semantically bound to that specific `<table>`.

**cell keyboard navigation** — Arrow-key (and often Tab/Enter/Escape) movement between cells within a grid, mimicking spreadsheet behavior. Requires the grid to manage which cell has logical focus, since native HTML tables don't support this out of the box.

**cell renderer** — A function or component that decides how a column's value is drawn in a specific cell — plain text, a badge, a button, an editable input, etc. Separate from the accessor, which only fetches the raw value.

**client-side pagination** — Splitting an already-fully-loaded dataset into pages entirely in the browser, with no additional network requests per page. Only viable once the full dataset is small enough to load and hold in memory; the moment row counts get large, this gives way to server-driven pagination or virtualization.

**column definition** — A configuration object per column describing its key/accessor, header label, renderer, width, sortability, and other behavior. The declarative backbone most table implementations (headless or full-featured) are built around.

**column pinning** — Locking specific columns (usually leading or trailing, e.g. an ID or actions column) so they stay visible while other columns scroll horizontally. Generalization of frozen columns to "any column, either edge."

**column reordering** — Letting users drag column headers to change display order, independent of the underlying data or column-definition order. Requires persisting the chosen order as UI/user state.

**column resizing** — Letting users drag a column's edge to change its width, typically persisted as UI state (and sometimes synced to the URL or a saved view).

**cursor pagination** — A pagination scheme where the server returns an opaque cursor (token) pointing to "the next page starts after this," instead of a numeric offset. More resilient than offset pagination to rows being inserted/deleted between requests, and typically implemented as a form of keyset pagination.

**debounce** — Delaying an action (like firing a filter/search request) until a burst of rapid input (typing) has paused for a set interval, so you don't fire a request per keystroke. A standard mitigation for expensive server-driven filter/search requests.

**deep linking** — Encoding enough state (page, sort, filters, selection) in the URL that a specific view of the table can be reached directly by navigating to that URL, bookmarked, or shared. Depends on URL query state.

**derived state** — Values computed from other state (e.g., a filtered/sorted row list computed from raw rows + filter + sort config) rather than stored independently. Storing derived state directly risks it going stale/out of sync with its sources; recomputing it (often memoized) is usually safer.

**dirty state** — A flag or diff indicating a row or cell has been edited but not yet saved, distinguishing "changed locally" from "confirmed saved to server." Drives UI cues (unsaved indicators) and what an optimistic update needs to roll back if the save fails.

**display formatting** — Transforming a raw accessor value into a human-readable string for rendering (currency formatting, date formatting, truncation) without changing the underlying data used for sorting/filtering/editing.

**edit mode** — The state a cell or row enters when the user begins editing it, typically swapping a static renderer for an input control. Distinct from dirty state, which tracks whether the edited value differs from the saved one.

**empty state** — The UI shown when a table legitimately has zero rows to display (a new account, an empty category) as opposed to still loading or having filtered everything out. Should read differently from a filtered-empty state so users know whether to wait, adjust filters, or that there's genuinely nothing here.

**error state** — The UI shown when a request to fetch or mutate table data fails, distinct from an empty or loading state. Should give the user a way to retry or otherwise recover, not just a dead end.

**filter predicate** — A function or condition that decides whether a given row matches the active filter criteria, used either client-side (filtering an in-memory array) or as the logic mirrored server-side in a request contract.

**filtered-empty state** — The specific empty state that occurs when filters/search have excluded every row from an otherwise non-empty dataset. Should be distinguished from a true empty state, usually with a way to clear filters.

**find-in-page breakage** — The problem where a browser's native Ctrl+F / Cmd+F search can't find text in rows that virtualization has removed from the DOM, because those rows simply don't exist as elements yet. A known, generally accepted tradeoff of virtualization rather than something most implementations fully solve.

**fixed vs variable row height** — Whether every row in a table renders at the same pixel height (fixed) or rows can differ in height based on content (variable). Fixed-height rows make virtualization math trivial (position = index × height); variable-height rows require row height measurement and more complex offset tracking.

**frozen columns** — Columns fixed in place (typically the leftmost) so they remain visible while the rest of the table scrolls horizontally, commonly used to keep an identifying column (name, ID) always in view. A common special case of column pinning.

**full-featured data grid** — A comprehensive, pre-built grid component (e.g. AG Grid, MUI X Data Grid) that ships virtualization, sorting, filtering, selection, editing, and UI out of the box, in exchange for a larger bundle, licensing considerations, and less control over markup/behavior than a headless library.

**header renderer** — A function or component controlling how a column's header cell is drawn — label text, sort indicator, filter control, resize handle — separate from how its body cells render.

**include/exclude set** — A way of representing selection state as either "these specific row IDs are selected" (include set) or "all rows are selected except these IDs" (exclude set). Necessary for select-all-across-pages, where you can't literally enumerate every ID of a dataset that isn't fully loaded.

**inline editing** — Editing a cell's or row's value directly within the table UI, without navigating to a separate form/page. Involves edit mode, dirty state, and typically an optimistic update on save.

**jank** — Visible stuttering or dropped frames during scrolling or interaction, caused by the browser doing too much work (layout, paint, JS) per frame. The core symptom virtualization exists to prevent when rendering large row counts.

**keyset pagination** — A pagination technique where "the next page" is defined by a WHERE clause on the last-seen row's sort key(s) (e.g. `WHERE created_at < :last_seen`) rather than a numeric offset. The typical underlying implementation of cursor pagination; avoids the performance cliff of large OFFSET values and is stable under concurrent inserts/deletes.

**licensing** — The legal terms under which a table/grid library can be used — free/MIT, freemium with paid tiers for certain features, or fully commercial per-seat pricing. A concrete build-vs-adopt and total-cost-of-ownership factor, since some full-featured grids gate features like Excel export or row grouping behind a paid license.

**memoization** — Caching the result of an expensive computation (like a filtered/sorted row list, or a rendered row) so it's only recomputed when its inputs actually change, instead of on every render. Used heavily to keep derived state and row rendering cheap in large tables.

**multi-column sort** — Sorting rows by more than one column at once, with a defined priority (e.g. sort by status, then by date within each status). Requires the sort configuration to be an ordered list of {column, direction} pairs rather than a single value.

**offset pagination** — A pagination scheme where the client requests a page by numeric offset and limit (e.g. "rows 200-220"), the simplest scheme to implement but prone to skipped/duplicated rows if data changes between requests and to slow queries at very large offsets. Contrasted with cursor/keyset pagination.

**optimistic update** — Updating the UI to reflect an edit or action immediately, before the server confirms it, on the assumption it will usually succeed. Requires a rollback plan for when it doesn't.

**overscan** — Rendering a small number of extra rows just outside the visible viewport in a virtualized list, so that fast scrolling doesn't reveal blank gaps before new rows can render. A tunable buffer that trades a bit of extra rendering work for smoother scroll perception.

**page size** — The number of rows requested/shown per page, a parameter in the request contract for server-driven pagination. Affects both perceived performance and how "total count" reads to the user.

**partial failure** — The outcome where a bulk action succeeds for some rows and fails for others in the same request, requiring the UI to report exactly which rows failed and why rather than a single success/fail verdict.

**race condition** — A bug where the timing of overlapping async operations (e.g. two in-flight filter requests) determines the outcome unpredictably, such as an older, slower request's response overwriting a newer one's. The reason request cancellation and stale response handling matter for interactive server-driven UIs.

**reflow** — The browser recalculating layout (element positions/sizes) after a DOM or style change. Expensive at scale; a major reason virtualization tries to minimize DOM node churn during scrolling, since inserting/removing many rows can trigger repeated reflows.

**request cancellation** — Aborting an in-flight network request (e.g. via `AbortController`) when it's superseded by a newer one, such as the user typing another filter character before the previous request returned. A primary defense against race conditions and stale responses.

**row height measurement** — Determining the actual rendered height of each row when heights vary (variable row height), typically by rendering rows offscreen or measuring after mount, so a virtualized list can compute accurate scroll offsets and positions.

**row key** — A stable, unique identifier for each row (usually an ID field) used to track identity across re-renders, sorts, filters, and selection — critical for correct React/Vue-style keyed rendering, virtualization, and for making the include/exclude set meaningful.

**row selection** — Tracking which row(s) a user has checked/highlighted, as distinct from which rows are currently loaded or visible. The foundation bulk actions and selection as a query are built on.

**roving tabindex** — A keyboard-navigation pattern where only one interactive element in a group has `tabindex="0"` at a time (the "current" one), and all others have `tabindex="-1"`, so Tab moves focus into/out of the group in one step while arrow keys move the roving focus within it. The standard technique underlying cell keyboard navigation.

**saved views** — A named, persisted snapshot of table configuration — filters, sort, visible columns, page — that a user can save and return to later, going beyond ephemeral URL query state into stored preferences.

**scope attribute** — The `scope="col"` or `scope="row"` HTML attribute on a `<th>` that tells assistive tech whether that header describes a column or a row, enabling correct cell-to-header association for screen readers.

**scroll container** — The DOM element whose overflow is scrollable and which owns the scroll position a virtualized list listens to, in order to calculate which rows are currently in view.

**selection as a query** — Representing "what's selected" not as a literal list of row IDs but as the filter/sort criteria that produced them plus an include/exclude set of exceptions — necessary once selection can span more rows than are ever loaded into the client (see select-all-across-pages).

**select-all-across-pages** — A "select all" action that logically selects every row matching the current filters across the entire dataset, not just the rows on the currently loaded page. Cannot be implemented as a literal ID list when the full dataset isn't loaded; requires selection as a query.

**semantic table markup** — Using the actual HTML table elements (`<table>`, `<thead>`, `<tbody>`, `<tr>`, `<th>`, `<td>`) rather than generic `<div>`s styled to look like a table, so browsers and assistive tech get the built-in structural and accessibility semantics for free. Tension exists with virtualization and complex grids, which often can't use real table markup and must reconstruct the semantics via ARIA grid role instead.

**server-driven data** — A table whose rows, sorting, filtering, and pagination are computed by the server (typically the database) and fetched on demand, rather than loaded once and manipulated entirely client-side. Necessary once a dataset is too large to ship to the client wholesale.

**server-side export** — Generating an export file (CSV, Excel) on the server from the full dataset matching current filters, rather than exporting only the rows currently loaded in the browser. Necessary once the dataset is larger than what's been fetched client-side.

**server-state cache** — A client-side cache (e.g. React Query, SWR) of data that actually lives on the server, with its own invalidation/refetch rules — distinguished from plain UI state because the client's copy can go stale independent of user action. See UI vs URL vs server state.

**skeleton state** — A loading placeholder that mimics the shape of the table (gray bars where rows/cells will appear) shown while data is being fetched, reducing perceived load time compared to a blank screen or spinner.

**stale response** — A network response that arrives after a more recent request for the same data has already been made, and so no longer reflects the current desired state (e.g. a filter response for a query the user has since changed). Must be detected and discarded to avoid a race condition.

**stale-while-revalidate** — A caching strategy that shows previously cached (possibly outdated) data immediately while a fresh request is made in the background to update it, trading brief staleness for a faster perceived response.

**sticky header** — A table header that remains pinned to the top of the scroll container as the body scrolls beneath it, keeping column labels visible for long lists.

**total count problem** — The difficulty of showing an accurate "X of Y total rows" or last-page number when the full dataset is too large to count cheaply on every request, especially with cursor/keyset pagination, which doesn't naturally produce a total. Often solved with an approximate count, a cached count, or omitting the total entirely.

**total cost of ownership** — The full cost of a table/grid solution over its lifetime — license fees, engineering time to integrate and customize, bundle size impact, and the ongoing maintenance burden of a hand-built solution — used to weigh build-vs-adopt beyond just upfront development time.

**transform offset** — Using a CSS `transform: translateY(...)` (rather than `top`/margin) to position virtualized rows at their correct scroll offset, because transforms are compositor-only and don't trigger reflow, making them cheaper to animate/update per frame.

**type-aware comparator** — A sort comparison function that compares values according to their actual type (numeric, date, string, boolean) rather than naive string comparison, so that e.g. numbers sort 2 before 10 instead of alphabetically.

**UI vs URL vs server state** — The three-way distinction between state that's purely local/ephemeral (UI state, e.g. a hover), state that should be shareable/bookmarkable (URL query state, e.g. current page/filter), and state that's authoritative on the server and merely cached client-side (server-state cache). Mixing these up is a common source of sync bugs in data-grid apps.

**URL query state** — Table configuration (page, sort, filters) mirrored into the URL's query string, so the current view is reflected in and restorable from the address bar. Enables deep linking and browser back/forward navigation through table state.

**virtualization** — Rendering only the DOM elements for rows currently visible (plus overscan) instead of the entire dataset, dramatically reducing the number of live DOM nodes and keeping large lists scrollable without jank. Often used interchangeably with windowing, though virtualization is the broader term.

**windowing** — The specific technique of maintaining a "window" of rendered items that slides as the user scrolls, recycling or replacing DOM nodes outside the window. The mechanism most virtualization libraries use.
