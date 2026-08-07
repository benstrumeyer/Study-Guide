# Tables & Data Grids

> The enterprise workhorse UI.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Table Anatomy](./lessons/L01-table-anatomy.md) | When data belongs in a table versus cards or a list, and the correct semantic HTML skeleton (table, thead, tbody, th/scope, caption). |
| 2 | [Data In, Grid Out](./lessons/L02-data-in-grid-out.md) | Render a grid from a data array driven by separate column definitions, with display formatting that never mutates source data and stable row keys. |
| 3 | [Client-Side Sort, Filter, Paginate](./lessons/L03-client-side-sort-filter-paginate.md) | Sort, filter, and paginate an in-memory dataset as memoized derived state with type-aware comparators, and know the few-thousand-row ceiling. |
| 4 | [The DOM Ceiling and Windowing](./lessons/L04-windowing-virtualization.md) | Why 100k DOM rows jank, and how windowing renders only visible rows plus overscan, including what virtualization breaks. |
| 5 | [Server-Driven Data](./lessons/L05-server-driven-data.md) | Push sort/filter/pagination to the server with a request contract, offset-vs-cursor choice, debouncing, and stale-response protection to render 100k rows without loading them. |
| 6 | [State That Survives](./lessons/L06-url-sync-and-saved-views.md) | Treat table state as one source of truth, sync the shareable part to the URL for linkable views, and layer saved views plus a stale-while-revalidate server-state cache. |
| 7 | [Selection and Bulk Actions Across Pages](./lessons/L07-selection-and-bulk-actions.md) | Model selection as a query (filter plus include/exclude sets) so select-all works across unloaded pages, and run bulk actions that handle partial failure honestly. |
| 8 | [Interactive Columns and Inline Editing](./lessons/L08-interactive-columns-inline-editing.md) | Resize, reorder, pin/freeze columns and sticky headers alongside virtualization, plus inline editing with validation, dirty-state, optimistic save-and-rollback, and keyboard cell navigation. |
| 9 | [Accessibility and the Polish States](./lessons/L09-accessibility-and-polish-states.md) | Keyboard and screen-reader access (native table vs ARIA grid, roving tabindex, aria-sort, honest counts) and the full state matrix of empty/loading/error/export. |
| 10 | [Build-vs-Adopt and Architecting the Grid](./lessons/L10-build-vs-adopt-architecture.md) | Choose headless vs full-featured vs hand-rolled on evidence (extensibility, a11y, bundle, licensing, TCO), and design a reusable org-level grid contract. |