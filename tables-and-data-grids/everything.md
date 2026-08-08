Tables And Data Grids. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/high-level-lesson.md)
5. [Table Anatomy](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/lessons/L01-table-anatomy.md)
6. [Data In Grid Out](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/lessons/L02-data-in-grid-out.md)
7. [Client Side Sort Filter Paginate](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/lessons/L03-client-side-sort-filter-paginate.md)
8. [Windowing Virtualization](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/lessons/L04-windowing-virtualization.md)
9. [Server Driven Data](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/lessons/L05-server-driven-data.md)
10. [Url Sync And Saved Views](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/lessons/L06-url-sync-and-saved-views.md)
11. [Selection And Bulk Actions](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/lessons/L07-selection-and-bulk-actions.md)
12. [Interactive Columns Inline Editing](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/lessons/L08-interactive-columns-inline-editing.md)
13. [Accessibility And Polish States](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/lessons/L09-accessibility-and-polish-states.md)
14. [Build Vs Adopt Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/lessons/L10-build-vs-adopt-architecture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/tables-and-data-grids/dictionary.md)


Part 1. Index.

Tables & Data Grids.
The enterprise workhorse UI.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Tables and Data Grids, The Enterprise Workhorse UI.

Self Assessment Rubric (1, 10).

How to rate yourself honestly: Pick the highest level where you can perform the described behavior on demand, under real constraints, without prompting or looking it up. Not "I've heard of this", "I do this naturally."


Part 3. Concepts.

Tables and Data Grids, The Enterprise Workhorse UI.

Concepts Ladder.

Almost every internal tool, admin panel, and B2B product is, underneath, a table, and the naive version dies the moment real data arrives: 100,000 rows freeze the browser, a shared "sorted and filtered" view can't be linked, "select all" quietly means "select the 50 rows you happened to scroll past," and the whole thing is unusable by keyboard. This ladder builds a data grid the way the enterprise actually needs it: rendering 100k rows without jank and without loading 100k rows, keeping server driven sort/filter/paging in sync with the URL, getting selection and bulk actions right across pages the client never fetched, and making the result accessible, editable, and maintainable. Each rung adds one load bearing capability and assumes only the ones below it.

Rung 1, Beginner Table Anatomy.

Cluster: What a table is for, and its semantic skeleton

Before any framework, a table is a way to show records that share the same fields so a human can scan down a column and across a row. This rung teaches the judgment call first, when tabular data truly belongs in a table versus a list, a set of cards, or a chart, because a table forced onto non tabular data is the most common early mistake. Then it builds the correct semantic skeleton: table, thead, tbody, tr, th with a scope, td, and caption. Semantic markup is not pedantry; it is what gives you keyboard order, screen reader row/column association, and sane copy paste for free, long before you write a line of JavaScript.

The vocabulary matters here: a row is one record, a column is one field across all records, a cell is their intersection, and a header labels a column or row. "Table" and "grid" are used loosely in the wild, but you should reserve "grid" for the interactive, keyboard navigable, edit and select widget you'll build later, and "table" for the presentational display of rows.

Handle: Build a correct, semantic, static HTML table for a real dataset, and write one paragraph defending why a table, not cards or a list, is the right container for it.

Rung 2, Beginner Data In, Grid Out.

Cluster: Column definitions and rendering from data

A real grid is never hand written row by row; it renders from an array of row objects plus a separate list of column definitions. This rung installs that separation as the central abstraction. A column definition is a small config object: a header label, an accessor that says which field the column reads, a cell renderer that decides how the value is displayed, plus alignment and width. Decoupling the columns (how to display) from the rows (what the data is) is what lets one grid component serve every screen in the app.

Two beginner traps live here. The first is formatting for display while corrupting the source, you format a date or currency at render time, never by mutating the underlying value, so sorting and editing still see the real data. The second is keys: each row needs a stable identity (a real id), because using the array index as the key silently breaks selection, editing, and animations the instant rows reorder or filter.

Handle: Render a grid from a data array driven entirely by a column definition array, with at least three differently formatted cell types (e.g. date, currency, boolean) and stable row keys, swapping in a new dataset with the same shape should require zero markup changes.

Rung 3, Novice Client Side Sort, Filter, Paginate.

Cluster: Derived views over an in memory dataset

When the whole dataset comfortably fits in the browser, sort, filter, and pagination are just pure transforms from source data plus a query to a visible slice. This rung teaches them as derived state: you never mutate the source array, you compute the view from it. Sorting needs type aware comparators, numbers numerically, strings by locale, dates chronologically, and nulls parked consistently at one end. Filtering is a set of composable predicates ANDed together. Client pagination is just slicing the sorted, filtered result.

The discipline is memoization: the sort/filter pipeline should recompute only when its inputs change, not on every render, or a few thousand rows will make typing in a filter box feel like wading through mud. And the honest lesson of this rung is its own ceiling, this approach is clean and correct up to a few thousand rows, and then it stops scaling. Knowing exactly why, and what symptoms announce the wall, is what sets up every rung above.

Handle: Implement client side multi column sort, multi field filtering, and pagination as a memoized derived pipeline over an in memory dataset, then load it with progressively larger data until you can describe the point where it degrades and why.

Rung 4, Novice The DOM Ceiling and Windowing.

Cluster: Virtualization, rendering only what's visible

Put 100,000 tr elements in the DOM and the browser buckles: layout and reflow costs scale with node count, memory balloons, and every scroll repaints a mountain of off screen elements. The fix is windowing (a.k.a. virtualization): the DOM only ever holds the handful of rows actually on screen, plus a small overscan buffer above and below to hide scroll latency. This rung builds the mechanism, a scroll container, a spacer sized to so the scrollbar is honest, and an absolutely positioned or transform offset window of real rows whose contents swap as you scroll.

Fixed row height makes the scroll math trivial; variable or content measured height is the hard mode, requiring measurement and estimation. Crucially, virtualization lies to the browser, rows that aren't rendered don't exist, so native find in page can't find them, Tab can't reach them, and colspan, sticky headers, and grouped rows all need special care. Knowing what windowing breaks is as important as knowing that it works, because those breakages are exactly what you'll pay down in later rungs (accessibility, sticky headers).

Handle: Virtualize a 100k row grid so it scrolls at 60fps with a bounded number of DOM rows, then enumerate three things virtualization broke (e.g. find in page, focus, sticky headers) and how you'd address each.

Rung 5, Intermediate Server Driven Data.

Cluster: Pushing sort, filter, and paging to the server

Virtualization solves rendering, not loading, you still cannot ship 100k rows over the wire. The enterprise answer is to make the server do the sorting, filtering, and paging, and send the client only the page it's showing: render 100k rows' worth of views while loading a few dozen rows at a time. This rung designs the request contract, page or cursor, page size, a sort spec, and a filter spec, and makes the deliberate choice between offset pagination (simple, but slow on deep pages and wrong under live inserts) and cursor/keyset pagination (stable and fast, but no random page jumps and awkward total counts).

The real difficulty is asynchrony. Filter input must be debounced so every keystroke isn't a query. Responses arrive out of order, so a slow earlier request must never overwrite a fast later one, you cancel or version requests and ignore stale results. You decide how to handle total count when the server can't cheaply provide it. And when a single server page is still large, you compose server paging with the row virtualization from rung 4, so the two techniques stack instead of competing.

Handle: Wire a grid to a paginated server endpoint with server side sort and filter, debounced input, and stale response protection, and write a short note choosing offset vs cursor pagination for a stated scenario and defending it.

Rung 6, Intermediate State That Survives.

Cluster: URL sync, persistence, and saved views

Once the server drives the data, the table's state, which sort, which filters, which search, which page and page size, which column config, becomes the thing that matters, and by default it evaporates on reload and can't be shared. This rung makes that state durable. You treat it as one source of truth and serialize the shareable part into the URL query string, so a filtered, sorted view is a link a coworker can open, the back button restores the previous view, and reload lands you exactly where you were. Doing this well means typed serialization, omitting defaults to keep URLs clean, and debouncing so rapid changes don't spam history.

On top of URL state you build saved/named views ("My open tickets," "High value accounts") and a server state cache with stale while revalidate, so revisiting a view paints instantly from cache and refreshes in the background. The clarifying model of this rung is the three distinct layers of state: ephemeral UI state (a hover, an open menu), URL state (the shareable query), and cached server state (the fetched rows), conflating them is the source of most table state bugs.

Handle: Make full table state, sort, filters, search, page, page size, round trip through the URL so a view survives reload and back/forward and is shareable by link, then add at least one saved named view on top.

Rung 7, Advanced Selection and Bulk Actions Across Pages.

Cluster: Selection as a query, and bulk actions with partial failure

Selection looks trivial until the data is server paged. The user filters to 40,000 matching rows, clicks "select all," and triggers a bulk action, but the client has only ever loaded 50 of those rows. Modeling selection as a list of selected IDs is therefore a trap; the correct model is selection as a query: the current filter, plus an include set and an exclude set for individual overrides. This rung teaches the crucial distinction between "select all on this page" (a concrete, known list) and "select all matching the filter" (a description the server must resolve), and how to keep an accurate selected count and a clear picture of the action's blast radius in front of the user.

Executing the bulk action is its own problem. It runs server side against the selection query, it can partially fail, 39,900 rows updated, 100 rejected, and the UI must surface that honestly rather than claiming total success. You reflect results optimistically where safe, then reconcile with server truth, and you make destructive bulk actions confirm against the real count, not the number of rows currently on screen.

Handle: Implement selection that supports "select all N matching the current filter" across unloaded server pages, modeled as filter + include/exclude sets, and wire a bulk action that reports partial success/failure against the true selected count.

Rung 8, Advanced Interactive Columns and Inline Editing.

Cluster: Resize, reorder, pin/freeze, sticky headers, and editing in place

This rung makes the grid feel like a tool rather than a report. On the column axis: resize, reorder, show/hide, and pin/freeze columns, with that per user configuration persisted so it survives across sessions. Frozen (pinned) columns and sticky headers are deceptively hard because they must stay glued during horizontal and vertical scroll and coexist with the virtualization from rung 4, the frozen column can't be a row that windowing has unmounted. Getting the layering, scroll sync, and shadows right is most of the work.

On the cell axis: inline editing turns the grid into something spreadsheet like. You design explicit edit modes (view vs edit, single cell vs row edit), per cell validation, dirty state tracking so unsaved edits are visible, optimistic save with rollback when the server rejects, and keyboard navigation between cells (arrows, Tab, Enter to commit, Escape to cancel). The deep question underneath is where edited state lives and how it reconciles with the cached server rows and with edits other users may be making at the same time.

Handle: Ship a grid with resizable, reorderable, and at least one frozen column (config persisted), plus inline cell editing with validation, dirty state, optimistic save and rollback, and keyboard cell navigation.

Rung 9, Expert Accessibility and the Polish States.

Cluster: Keyboard and screen reader access, plus the full state matrix

A grid that only works with a mouse and only shows the happy path is unfinished. This rung makes it accessible from first principles: you choose deliberately between native table semantics (best when the grid is mostly presentational) and the ARIA grid role (needed for a spreadsheet like editable, navigable widget), and you implement the keyboard model with roving tabindex or so exactly one cell is the tab stop and arrows move focus. You announce sort direction with, expose row and column counts so screen readers can report "row 40,000 of 100,000" even though virtualization has only mounted 30 rows, and you make sure windowing never lies to the accessibility tree.

The other half is the state matrix that distinguishes a toy from a product: a first load skeleton, a true empty state, a filtered to empty state (which needs a "clear filters" affordance, not "no data"), partial and error states, and end of data. Export belongs here too, CSV/Excel for small sets in the browser, but server side generation once the export exceeds what the client should hold, as does a genuine strategy for tables on small screens, where a naive grid is unusable.

Handle: Make a virtualized grid fully keyboard navigable and screen reader correct (roving focus, honest row/column counts), and implement the distinct empty, filtered empty, loading, error, and end of data states plus a working export.

Rung 10, Master Build vs Adopt and Architecting the Grid.

Cluster: The library decision and the org level grid system

At the top you stop building one grid and start deciding how an organization should get grids at all. The core call is build vs adopt: a headless library like TanStack Table (you own the markup and styling, it owns the logic), a full featured commercial grid like AG Grid or MUI Data Grid (batteries included, but licensing, bundle weight, and an extensibility ceiling), or hand rolled (maximum control, maximum maintenance). You make that call on evidence, accessibility maturity, extensibility ceiling, bundle size, license cost, and total cost of ownership over years, not on novelty, and you can defend it to skeptics.

Then you architect the reusable grid abstraction: a single internal contract so every team gets virtualization, server driven state, URL sync, selection, editing, and accessibility for free instead of re solving them per screen and shipping ten inconsistent, half accessible tables. You set performance budgets that must hold at 100k rows, compose every decision from the rungs below into one coherent system whose parts reinforce each other, and, the hardest judgment, you name the cases where the right answer is not a grid: a search and detail flow, a chart, or a report. You also set the triggers that would make you revisit the whole design.

Handle: Write and defend a build vs adopt decision for a real product (headless vs full grid vs hand rolled, scored on extensibility, a11y, bundle, licensing, and TCO), and sketch the reusable grid contract you'd give an org so every screen inherits virtualization, server state, selection, and accessibility.

The Ladder at a Glance.
Table Anatomy, when data belongs in a table, and its semantic skeleton.
Data In, Grid Out, render from a data array driven by column definitions.
Client Side Sort, Filter, Paginate, derived views over an in memory dataset, and their ceiling.
The DOM Ceiling and Windowing, virtualize so only visible rows are in the DOM.
Server Driven Data, push sort/filter/paging to the server; render 100k without loading 100k.
State That Survives, sync table state to the URL; saved views and server state cache.
Selection and Bulk Actions Across Pages, selection as a query; bulk actions with partial failure.
Interactive Columns and Inline Editing, resize/reorder/pin, sticky headers, edit in place.
Accessibility and the Polish States, keyboard and screen reader access; empty/loading/error/export.
Build vs Adopt and Architecting the Grid, headless vs full vs hand rolled; the org level grid contract.


Part 4. High Level Lesson.

Tables & Data Grids, The Complete Mini Course.
How to use this file: This is one standalone lesson covering the entire ten rung ladder, table anatomy through build vs adopt architecture. It's written to be read aloud and discussed, so each part explains the mechanism in full sentences before naming the technique, gives one worked example, and ends with a few questions you should be able to answer out loud without looking back. Treat it as a conversation partner: after each part, try explaining the idea back in your own words before moving on.

Why this ladder exists.

Almost every internal tool, admin panel, and B2B product is, underneath, a table. The naive version works fine in a demo and then dies the moment real data and real users arrive: 100,000 rows freeze the browser tab, a "sorted and filtered" view can't be linked to a coworker, "select all" quietly means "select the 50 rows I happened to scroll past," and the whole thing is unusable without a mouse. This course builds a data grid the way the enterprise actually needs it, rendering 100,000 rows without jank and without loading 100,000 rows over the wire, keeping server driven sort/filter/paging in sync with shareable state, getting selection and bulk actions right across pages the client never fetched, and making the result editable, accessible, and maintainable by more than one team.

Ten rungs, each adding exactly one load bearing capability on top of the ones below it. By the end you'll be able to defend, from evidence, whether to build a grid, adopt one, or buy one.

Part 1, Table Anatomy.

Handle, build a correct, semantic, static HTML table for a real dataset, and defend in one paragraph why a table (not cards, not a list) is the right container for it.

The mechanism.

Before any framework, JavaScript, or interactivity, a table is a specific claim about your data: these records share the same fields, and a human needs to scan down a column to compare one field across many records, or across a row to see everything about one record. That's the test. If your data doesn't have that shape, if each item has wildly different fields, or there's really only one dominant piece of information per item, or the relationship between items matters more than any shared field, a table is the wrong container even if you technically could force the data into rows and columns. A list of blog posts with a title and a date each is arguably a table, but a "table" of blog posts where each has a hero image, a three paragraph excerpt, and a call to action button is a card grid wearing a table's clothes, and forcing it into markup will fight you the whole way. The judgment call, table vs. cards vs. list vs. chart, is the actual first skill here, and it's worth making explicitly before touching markup, because the most common early mistake is skipping this question and reaching for (or a grid library) reflexively.

Once you've decided a table is correct, the semantic skeleton is not optional ceremony, it's what gives you keyboard order, screen reader row/column association, and sane copy paste behavior for free, before you write a line of JavaScript. The pieces, the whole thing, and it should almost always carry a as its first child, a plain language description of what the table shows ("Open support tickets, sorted by priority"). Screen readers announce the caption before reading table contents, and sighted users benefit from it too if you don't hide it.
and, structurally separate the header row(s) from the data rows. This isn't just visual (letting you sticky the header later); it tells assistive technology and the browser's own table parsing logic which row is metadata and which rows are records., one row, one record (or one header row).
for a column header, for a row header if a row has one (rare in data grids, common in comparison tables). The scope attribute is what lets a screen reader say "Status: Open" instead of just "Open" when you tab into a cell, it's the header to cell association mechanism, and without it, screen reader users get a wall of undifferentiated values., a data cell, always inside, associated with its column's implicitly by position (or explicitly via headers/id for complex multi level headers).

The vocabulary matters because "table" and "grid" get used interchangeably in casual conversation but you should keep them distinct in your own head for the rest of this course: a table is the presentational display of rows, static, or close to it. A grid is the interactive, keyboard navigable, sortable, selectable, sometimes editable widget you'll build across the rest of this ladder. Every grid is built on top of table semantics (or an ARIA equivalent, which Part 9 covers), but not every table needs to become a grid, a lot of data is genuinely fine as a static, semantic table with no JavaScript at all.

Worked example.

You're building an admin page listing 40 API keys, each with a name, a masked key value, a creation date, and a revoke button. Table or cards? Every record shares exactly the same four fields, users will want to scan down the "created" column to find the oldest key, and there's no reason to give each key a large visual footprint, a table wins cleanly. The skeleton:

Notice the fourth column header has no visible text, it's an actions column, so a visually hidden label (Actions) is enough for screen readers without cluttering the header row visually. That's a small anatomy decision that pays off immediately.

Self quiz.
A support dashboard shows 20 tickets, each with a title, a two sentence description, a priority badge, and an assignee avatar. Is this a table or a card layout, and what's the deciding factor?
What's the practical, screen reader visible consequence of using versus a plain for your header row?
Why does this course reserve the word "grid" for something more than a static?

Part 2, Data In, Grid Out.

Handle, render a grid from a data array driven entirely by a column definition array, with at least three differently formatted cell types and stable row keys.

The mechanism.

A real grid is never hand written row by row in markup. It's produced by two independent inputs kept deliberately separate: an array of row objects, the data, exactly as it exists in your domain, and an array of column definitions, the display logic. This separation is the single most important abstraction in the entire ladder, because everything from rung 3 onward (sorting, filtering, virtualization, editing) is defined in terms of columns and rows as distinct concepts, not baked into markup.

A column definition is a small configuration object, not a component. At minimum it carries: a header label (what to print in ), an accessor (which field on the row object this column reads, often just a key name, sometimes a function for computed values), a cell renderer (a function that takes the accessed value, or the whole row, and returns what to display), and layout hints like alignment and width. The row array, meanwhile, stays untouched, it's your actual data, the same shape whether it came from an API, a CSV import, or a database query.

The grid component's entire job becomes: for each row, for each column, call the column's accessor to get the raw value, call the column's cell renderer to get the display value, and place it in a cell. Swap in a completely different dataset with a different shape, write a new column definition array for it, and the same grid component renders it with zero markup changes. That's the payoff, one grid component serving every screen in the app, because the columns did the work of adapting to the data's specific shape.

Two traps live at this rung, and they're both about violating the separation you just built:

Formatting that mutates. It's tempting, when you need to show a date as "Jan 14, 2026" or a number as "$4,200.00," to just reformat the value once and store the formatted string back onto the row. Don't. Format at render time, inside the cell renderer, every time, from the real underlying value. If you mutate the source data into a display string, sorting breaks (you're now string sorting "$4,200.00" and "$450.00" and getting the wrong order), filtering breaks (a numeric range filter can't parse a currency formatted string reliably), and editing breaks (you'd be writing the formatted string back as if it were the real value). The rule: the row object holds the true value; the column definition holds the function that turns true values into display strings, on demand, non destructively.

Unstable keys. Every row needs a stable identity, a real ID field from your data, used as its rendering key. It's tempting to use the row's array index instead, especially when you don't have an obvious ID handy, but index as key silently breaks the instant rows reorder, get filtered, or get inserted/removed, because the framework's reconciliation logic (React's, Vue's, whichever you're using) uses the key to decide "is this the same row that was here before, or a new one?" If the key is just "position 4," then after a sort, "position 4" now refers to a different record, and the framework will happily let editing state, selection state, or focus leak onto the wrong row's DOM node. This bug is invisible in a demo with static, unsorted data and appears the moment you add sorting, which is the very next rung, so fix it now.

Worked example.

Rows. Columns:

The row's signupDate stays an ISO string forever, sortable, filterable, unambiguous, and only the cell renderer ever turns it into "Nov 2, 2025." The row key for each is r.id ("u 1"), never the loop index. Swap this dataset for a completely different one, orders instead of users, and only the columns array changes; the grid component itself is untouched.

Self quiz.
Why does formatting a currency value inside the cell renderer (instead of mutating the row) matter for a feature you haven't built yet?
A junior engineer uses the array index as the row key "because there's no id field in the data." What's the actual fix, and why is index as key specifically dangerous once sorting exists?
What two things does a column definition need, at minimum, beyond a header label?

Part 3, Client Side Sort, Filter, Paginate.

Handle, implement multi column sort, multi field filtering, and pagination as a memoized derived pipeline over an in memory dataset, and be able to describe where and why it stops scaling.

The mechanism.

When the entire dataset comfortably fits in browser memory, a few thousand rows or fewer, sort, filter, and pagination are just pure transforms: source array plus a query object in, a visible slice out. The critical discipline is treating this as derived state, never mutation. You never sort the original array in place, never splice rows out of it to "filter." Instead you compute, on every relevant change, then, then. The source array is sacred and untouched; everything downstream is a fresh computation from it.

Sorting needs to be type aware, not string aware by default. JavaScript's default array sort coerces everything to strings, which means numeric column "9, 10, 11, 2" sorts as "10, 11, 2, 9", wrong. Your comparator has to branch on the column's declared type: numbers compare numerically, strings compare with locale aware comparison (so accented characters and case sort the way a human expects, not by raw character code), dates compare chronologically (usually by converting to timestamps first), and, a detail that trips people up constantly, null or missing values need a consistent, deliberate place, either always first or always last, rather than falling wherever a naive comparator happens to put them.

Filtering is a set of composable predicates, one per active filter, ANDed together: a row survives only if it passes every active predicate. Keeping predicates as small independent functions (rather than one giant conditional) is what lets you add or remove filters without touching the ones already there.

Pagination, at this rung, is trivial once sort and filter are done, it's just on the already sorted and filtered result. The complexity people expect here doesn't exist yet; it shows up later, at rung 5, once the server owns the data.

The discipline that makes this pleasant to use rather than janky is memoization: the sort becomes filter becomes paginate pipeline should only recompute when its actual inputs (the source array, the sort spec, the filter spec, the page) change, not on every component re render for unrelated reasons. Skip this and typing a single character into a filter box on a few thousand row table can feel like wading through mud, because you're re sorting and re filtering the whole dataset on every keystroke and on every re render caused by anything else in the component tree.

And the honest, load bearing lesson of this rung is naming its own ceiling. This approach, full dataset in memory, pure derived transforms, is clean, simple, and completely correct up to roughly a few thousand rows (the exact number depends on row complexity: a few thousand rows of plain text cells is very different from a few thousand rows of rich components). Past that point, three things degrade in this order: first, sort/filter recompute time on each keystroke becomes perceptible even with memoization (because the operation itself, not just the re triggering of it, gets expensive); second, just holding and transferring the full dataset becomes a memory and network payload problem, independent of any UI jank; third, rendering that many rows into the DOM at once is its own separate ceiling, which is exactly what the next rung is about. Knowing which of these three symptoms you're hitting, and that they're three different problems, not one, is what makes the next four rungs make sense instead of feeling like arbitrary added complexity.

Worked example.

A 2,800 row employee directory, filtered by department and search text, sorted by hire date:

allRows never changes shape. Typing in the search box updates filters.search, which invalidates only the visibleRows memo (recomputing sort+filter over 2,800 rows, fast), which cascades to pageRows. Nothing here would survive contact with 200,000 rows: sortRows alone would become the bottleneck long before you got to rendering.

Self quiz.
Why does the default JavaScript sort produce "10, 11, 2, 9" for a column of numbers, and what's the fix?
Name the three distinct symptoms that show up, in order, as row count grows past this rung's comfort zone, and which later rung fixes each one.
What's the actual harm of mutating the source array during a sort, even if the sort itself is "correct"?

Part 4, The DOM Ceiling and Windowing.

Handle, virtualize a 100k row grid so it scrolls smoothly with a bounded number of DOM rows, and enumerate what virtualization breaks.

The mechanism.

Put 100,000 elements in the DOM and the browser buckles, but the reason is specific and worth understanding precisely, because it tells you exactly what the fix has to do. A table row isn't one object; it's a subtree. Eight columns means roughly a with eight children, each possibly wrapping a formatted value or a small component. Multiply by 100,000 rows and you're looking at somewhere around a million real DOM nodes, each one an object the browser allocates, computes a style for, positions during layout, and paints. The costs stack in layers: raw memory for every node's bookkeeping; layout (reflow) cost, which for tables is especially expensive because column widths can depend on content across many rows unless you've opted into; paint and composite cost, since even off screen rows can be walked during certain updates; framework overhead, because React/Vue/etc. keep their own shadow representation to diff efficiently, and that bookkeeping scales with node count too; and event handling cost if any per row interactivity (hover, inline edit focus, drag handles) wires up its own listeners instead of using delegation.

Here's the key reframe: none of this cost comes from the data being large. A 100,000 row array sitting in memory is a few megabytes, trivial. The cost is entirely in the DOM representation of that data. Data size and DOM size are independent quantities, and windowing (also called virtualization) is the technique that keeps them independent on purpose.

The mechanism, concretely: you build a tall, mostly empty scroll container sized as if all 100,000 rows existed, a spacer reporting as its height, so the native scrollbar behaves honestly, proportioned correctly, even though almost nothing inside it is real. You listen to scroll position (throttled to animation frames). You map the current scrollTop to a row index range, with fixed row height this is pure arithmetic, an O(1) formula. You render only that range plus a small overscan buffer above and below (extra rows rendered just outside the visible viewport so fast scrolling doesn't flash blank space before new rows paint in). And critically, you don't create new DOM nodes for every scroll tick, you recycle a small fixed pool of row elements, swapping their content and their absolute position  as different data indices scroll into range.

Fixed height rows make this cheap and should be your default whenever rows genuinely are uniform, which is most grid use cases. Variable height rows (wrapped text, expandable detail rows, embedded images) are the hard mode: you can't know a row's offset without knowing the real heights of every row before it, so you measure rows as they render, cache the measurements, use an estimate for anything not yet measured, and correct the spacer size as real measurements arrive, which is a known source of visible jump or scroll position drift on first render if your estimate is far off. This isn't a bug to eliminate so much as a rough edge to minimize by tuning the estimate close to the real average.

What virtualization breaks is as important to internalize as how it works, because these are the exact things later rungs (accessibility, sticky headers) have to pay down. Windowing makes the DOM a lossy, moving window view of the data, every browser or assistive tech feature that assumed a complete, stable DOM has to be re examined:
Browser find in page (Ctrl+F) only matches text nodes that currently exist. A row scrolled 80,000 rows away has no DOM presence, so Ctrl+F reports "not found" even though the data is genuinely there. There's no free fix, some teams build a separate search index, others accept and document the limitation.
Deep links / anchors to a specific row don't work without extra plumbing, because targets a node that doesn't exist until you've scrolled there, you need to intercept navigation, compute the target offset, and imperatively scroll before the anchor can "land."
Screen reader and keyboard navigation get materially harder, because assistive tech expects to walk a complete tree; this gets its own full treatment at rung 9, but the root cause is planted here.
and other native layout features can behave unexpectedly, because the scroll container's real content is a thin slice, not the full logical content, sticky headers usually need explicit library handling rather than plain CSS.
CSS positional selectors lie. means "the 5th currently mounted DOM row," which changes as you scroll, not "the 5th row of data." Anything keyed to DOM position instead of a stable attribute will misbehave.
Printing and full "select all + copy" only capture what's in the DOM at that instant, so a virtualized table needs a separate, non windowed export path, which connects directly to the export feature at rung 9.

None of this is a reason to avoid windowing, at 100,000 rows there's no real alternative, but it reframes "we're virtualizing this table" as a decision with a checklist of downstream features to verify, not a drop in performance toggle you flip and forget.

Worked example.

A log viewer needs to show 500,000 fixed height rows (32px each). The spacer element is set to tall (browsers handle this fine as a reported scroll height). At any moment, the viewport shows roughly 25 rows; overscan of 10 above and below means 45 real elements exist in the DOM at once, regardless of whether the dataset is 500,000 rows or 5 million, the DOM node count is decoupled from data size, which is the entire point. Scrolling to the very bottom via the End key jumps scrollTop to its maximum instantly; the offset math  has to correctly resolve to row 499,999 without an off by one error, which is the classic boundary bug to test explicitly.

Self quiz.
Why is a 100,000 row array in memory "trivial" while 100,000 rendered elements are not, what's the actual cost that scales?
What's the formula relationship between virtualization and pagination, are they the same lever? (Careful, this is a common misconception.)
Name two specific things that break under virtualization and briefly say why each one breaks.

Part 5, Server Driven Data.

Handle, wire a grid to a paginated server endpoint with server side sort/filter, debounced input, and stale response protection; defend an offset vs cursor pagination choice for a stated scenario.

The mechanism.

Windowing (rung 4) solved rendering, it did nothing about loading. You still cannot ship 100,000 rows' worth of JSON over the network just to display 25 of them at a time. The enterprise answer is to move sort, filter, and pagination logic to the server and send the client only the page it's currently showing. The target framed precisely: render 100,000 rows' worth of view while loading a few dozen actual rows at a time. Rungs 4 and 5 solve genuinely different bottlenecks, DOM node count versus network/memory payload, and you need both, stacked, for real scale: the server sends one page at a time, and the client windows that page's rows (and, as more pages load, windows across all of them) so DOM count never grows either.

The first design decision is the request contract, what does the client ask the server for, in a stable, predictable shape? At minimum: a page descriptor (offset or cursor, see below), a page size, a sort spec (which column, which direction, servers generally only support sorting on indexed or otherwise cheap to sort columns, which is worth confirming early), and a filter spec (field level predicates the server can translate into a WHERE clause or equivalent).

The offset vs. cursor choice is the deliberate tradeoff at the center of this rung:
Offset pagination (, or ) is simple to reason about and lets you jump to an arbitrary page number directly, "go to page 40." Its weaknesses are real: on deep pages, the database still has to scan and discard everything before the offset, which gets slow as offset grows; and it's wrong under live inserts/deletes, if rows are being added while a user pages through, the same row can appear twice across two page loads, or a row can be skipped entirely, because "offset 200" refers to a different set of rows depending on exactly when the query runs.
Cursor (keyset) pagination  asks for "rows after this specific row," using an indexed, sortable field (often the sort column plus the ID as a tiebreaker) as the cursor. It's stable under concurrent writes, a row inserted anywhere doesn't shift what "after w 00231" means, and it's fast at any depth because the database can seek directly to the cursor position instead of scanning past everything before it. The costs: no random page jumps (you can only walk forward/backward from where you are), and getting a cheap, accurate "total row count" becomes awkward, because computing an exact count often requires the same expensive full scan you were trying to avoid.

Choose offset when users genuinely need "jump to page 40" and the dataset is either fairly static or shallow enough that deep offset cost doesn't matter. Choose cursor when the dataset is large, changes while being browsed, or is scrolled through sequentially (infinite scroll style UIs are a natural fit for cursor pagination, since nobody's asking to jump to an arbitrary offset anyway).

The harder, more common failure mode at this rung isn't the pagination style, it's asynchrony. Two problems specifically:

Debouncing. A filter text input firing a server request on every keystroke will queue up a request per character, most of which become instantly irrelevant as the user keeps typing. Debounce filter input (wait for a short pause in typing, e.g. 200, 300ms, before firing the request) so a fast typist triggers one request, not fifteen.

Stale response protection. Requests can complete out of order. A user types "a," fires a request; types "ab," fires a second request; the first request (matching only "a," a broader and slower query) happens to resolve after the second, narrower one. If you naively render whatever response arrives last, you'll show stale results from the "a" query overwriting the correct "ab" results, a bug that's invisible in local dev (fast, uniform latency) and infuriating in production (variable network latency). The fix is to tag each outgoing request with a version or sequence number (or use AbortController to actually cancel superseded requests) and only ever apply a response if it corresponds to the current request, discarding anything that arrives for a request that's since been superseded.

Total row count deserves an explicit decision too: if the server can supply an exact count cheaply (small tables, or a maintained counter), show it plainly ("1,204 results"). If an exact count is expensive under cursor pagination, decide deliberately between an approximate count (" 1,200 results"), a capped count ("1,000+ results"), or no count at all with just "load more", and be honest about which one you picked rather than presenting an approximate number as if it were exact.

Worked example.

A filter box driving a cursor paginated endpoint:

Typing "urgent" fires one request 250ms after the last keystroke, not six. If a slower, earlier request for "urg" somehow resolves after the "urgent" request, is false for it, and its stale result is silently dropped instead of flashing onto the screen.

Self quiz.
Why does offset pagination risk showing the same row twice, or skipping a row, when rows are being inserted concurrently, walk through the mechanism.
What's the actual difference between debouncing and stale response protection, why do you need both, not just one?
You're building a sequential infinite scroll feed of live updating events. Offset or cursor pagination, and why?

Part 6, State That Survives.

Handle, make full table state (sort, filters, search, page, page size) round trip through the URL so a view survives reload and back/forward and is shareable by link; add at least one saved named view.

The mechanism.

Once the server drives the data (rung 5), the table's state, which sort, which filters, which search text, which page and page size, which columns are visible, becomes the thing that actually defines "what the user is looking at." By default this state lives only in component memory: it evaporates on reload, can't be shared with a coworker via link, and doesn't restore when the user hits the back button. This rung fixes that by treating table state as a single source of truth and serializing the shareable portion into the URL's query string.

Concretely: sort spec, active filters, search text, current page, and page size all become URL query parameters. Every state change updates the URL (typically via history.replaceState for high frequency changes like typing, and pushState for discrete navigational changes like changing pages, so the back button steps through meaningful view changes rather than every keystroke). On load, the component reads its initial state from the URL rather than from a hardcoded default. The payoff compounds: a filtered, sorted view becomes a link a coworker can open and see exactly what you see; the back button restores the previous view instead of dumping the user back to an unfiltered table; and a reload lands the user exactly where they were instead of resetting everything.

Doing this well takes a bit of discipline beyond "just stringify the state object": you need typed serialization (a page number in the URL is a string; parse and validate it back into a number, and handle malformed or out of range values gracefully rather than crashing); you should omit defaults from the URL to keep it clean (a page size at its default value doesn't need cluttering every link, only the parts that differ from default belong in the URL); and you should debounce the URL writing the same way you debounce the network request, so rapid typing doesn't spam the browser's history stack with one entry per keystroke.

On top of URL state you build two further layers, both optional but high value once URL sync exists:

Saved / named views. "My open tickets," "High value accounts this quarter", a saved view is just a stored snapshot of the URL serializable state, given a name, retrievable later. Because you already did the work of making state URL serializable, a saved view is nearly free to implement: store the query string (or the parsed state object) under a name, and "load a saved view" is just "apply this stored state as if it came from the URL."

Server state cache with stale while revalidate. The fetched rows are a separate concern from the state that describes what was fetched, this distinction is the conceptual core of this rung, so it's worth being precise about it. There are three genuinely different layers of state in a table, and conflating them is the source of most table state bugs:
Ephemeral UI state, a hover, an open dropdown menu, whether a tooltip is showing. Lives in component state, never persisted anywhere, gone on unmount.
URL state, the shareable query: sort, filter, search, page. Lives in the URL, restorable, linkable.
Cached server state, the actual rows fetched for the current URL state. Lives in a cache (in memory, or a library like a query cache), keyed by the URL state that produced it.

A stale while revalidate cache means: when the user navigates to a URL state you've already fetched before (via back button, or returning to a saved view), you paint instantly from the cached rows, no loading spinner, no blank flash, while firing a background refetch to catch any changes since the cache was populated, then quietly swapping in fresh data if it differs. This is what makes revisiting views feel instant rather than making the user wait through a loading state every single time.

Worked example.

State shape and URL:

search and pageSize are omitted because they're at their defaults, the URL stays clean. A saved view named "My open tickets" stores exactly this query string. When the user opens it a week later, the grid reads the URL, sees a cached entry for this exact combination of sort/filter/page from an earlier session (if the cache persisted, e.g. in sessionStorage) or, more commonly, has no cache yet, shows a loading skeleton once, fetches, and caches. The next time they revisit it within the session, cached rows paint immediately while a revalidation fetch runs quietly in the background.

Self quiz.
Name the three distinct layers of table state and give one concrete example of each. What goes wrong if you store ephemeral UI state in the URL, or store filter state only in a cache?
Why should pageSize be omitted from the URL when it's at its default value, rather than always being explicit?
What does "stale while revalidate" actually buy the user, compared to always showing a loading spinner on every navigation?

Part 7, Selection and Bulk Actions Across Pages.

Handle, implement selection that supports "select all N matching the current filter" across unloaded server pages, modeled as filter plus include/exclude sets, and wire a bulk action that reports true partial success/failure.

The mechanism.

Selection looks trivial until the data is server paged, and then it becomes one of the more subtle correctness problems in this whole ladder. Picture a grid filtered to 40,000 matching rows (server driven, per rung 5). The user clicks "select all," sees a confirmation, and clicks "Delete." What data structure just represented "all 40,000 rows"? The grid never loaded them, it loaded one page of 50. If selection is modeled as a plain, the client would need 40,000 actual IDs in memory before the delete button could even be clicked, which means fetching all 40,000 rows' worth of IDs just to know what to delete, which defeats the entire purpose of server driven pagination. And more subtly: a Set can only contain IDs it has seen. Rows on pages the client never fetched literally cannot be added to it. So "select all" implemented over a bare Set can only ever mean "select every row I've happened to scroll past so far", a bug quietly wearing a feature's UI.

The fix is a mental model shift, and it's the entire lesson: selection is not a set of rows, it's a query plus exceptions. "All rows matching this filter, except the 3 I've since unchecked." Once you take that model seriously, the bulk action endpoint shape, the partial failure UI, and the confirmation copy all fall out of it rather than needing to be separately invented.

Concretely, represent selection as:

Two modes cover every real case. Include mode is the default: ids is a small, explicit set of individually checked rows, and selection equals exactly those IDs, this is what you'd have built anyway for a plain checkbox column, just formally labeled. Exclude mode activates only when the user explicitly clicks "select all N matching the current filter", selection then means "every row matching filter, except whatever's in ids." Unchecking a single row while in exclude mode adds it to the exception set; re checking it removes it. This is the identical trick behind "select all conversations in this label, except these 3 I unstarred" in a mail client, it lets the client represent an effectively unbounded selection with a small, bounded data structure, and the client never needs the full ID list.

The server side half matters just as much: the bulk action request sends the selection descriptor (mode, filter snapshot, exception IDs), never an assembled row ID array. The server re runs the same filter query it already uses for pagination, applies the action to every matching row minus the exceptions, and, this is a subtler correctness win, not just an efficiency one, because the server re derives "what matches" at execution time rather than trusting a client gathered list from moments earlier, the action always operates on the live, current state of the data. If new rows arrived matching the filter between "click select all" and "click delete," they get included too, which is the only sane definition of "all 40,000 rows" when the underlying dataset isn't frozen.

Once selection can span thousands of rows, the bulk action itself stops being a single atomic client side operation you can optimistically apply and roll back all or nothing (the optimistic save pattern from rung 8 doesn't scale to this). Real bulk operations against real systems partially fail, permission checks reject some rows, foreign key constraints block others, a downstream service times out midway through a batch of 40,000. Treat any bulk action with an unbounded or large row count as an asynchronous job: the server accepts the request immediately ( plus a job ID) rather than blocking on the full operation (a synchronous request over 40,000 rows will hit a gateway timeout on real infrastructure), the client polls or subscribes for progress, and the job finishes with real succeeded/failed counts, not a boolean "it worked."

Design the completion state around three honest outcomes, not two: full success ("40,000 deleted"), full failure ("0 of 40,000 deleted, here's why"), and partial failure ("39,997 deleted, 3 failed, view details"). Partial failure is the case teams skip because it's annoying to design for, and it's exactly the case that erodes trust fastest: a user who bulk archives 500 tickets and is told "Done" when 4 silently didn't move will eventually discover those 4 stragglers and stop trusting the bulk button, full stop. At minimum, surface the failed count and give a concrete path to see which rows failed and why.

A few coherence rules keep selection sane as the rest of the table's state changes around it: a filter change while something is selected in exclude mode is ambiguous (does the exception set even apply to the new filter's row universe?), the safe default is to clear selection and tell the user why, rather than silently reinterpreting a stale exclude set against a query it was never computed for. A sort change doesn't affect selection at all, since selection is defined by filter, not by order. Pagination never affects selection in either mode, that's the entire point of the model. And selection is deliberately not part of the shareable URL state from rung 6, it's transient, per session UI state, not a "view" someone else should land on by opening a link.

Worked example.

Selection descriptor and request for "delete all spam":

Header checkbox UI states: unchecked (nothing selected) becomes checked (this page's 50 rows fully selected, but not necessarily "all") becomes a banner appears: "All 50 on this page selected. Select all 40,000 matching rows?" Clicking that banner link is the explicit action that flips mode to, snapshots the current filter, and clears ids. The server processes the delete as a job; the client polls until it reports, and the UI shows exactly that, with a link to inspect the 3 failures.

Self quiz.
Why can't a plain represent "select all 40,000 rows matching this filter" in a server driven grid, walk through what breaks?
What should happen to an in progress exclude mode selection if the user changes the filter mid selection, and why is that the safe default rather than trying to carry it forward?
A bulk delete of 500 rows reports "Done," but 3 rows were actually blocked by a permission check. What's wrong with that, and what should the UI say instead?

Part 8, Interactive Columns and Inline Editing.

Handle, ship a grid with resizable, reorderable, and at least one frozen column (config persisted), plus inline cell editing with validation, dirty state, optimistic save and rollback, and keyboard cell navigation.

The mechanism.

This rung is where the grid stops feeling like a report and starts feeling like a tool, a spreadsheet adjacent thing users manipulate directly rather than just read. It splits into two axes: what you do to columns, and what you do to cells.

Column axis. Resize (drag a column's edge to widen/narrow it), reorder (drag a column header to change its position), show/hide (a column picker), and pin/freeze (lock a column so it stays visible during horizontal scroll, typically an ID or name column on the left). All four of these are per user preferences, not app state, and they need to persist, a user who spends five minutes arranging columns exactly how they want them should not have to redo it on every visit; store the config (column order, widths, visibility, pinned set) keyed to the user, and rehydrate it on load.

Frozen columns and sticky headers are deceptively hard, and the difficulty is specifically their intersection with virtualization from rung 4. A frozen column has to stay visually glued in place during both horizontal scroll (it doesn't move left/right with the rest of the columns) and vertical scroll (it moves up/down with its row, in sync with everything else), and it has to coexist with a scroll container where most rows aren't actually mounted in the DOM at any given moment. The frozen column's cell for row 40,000 can't be a DOM node that windowing has decided not to render; it has to be swapped in and out in lockstep with the rest of that row's virtualized lifecycle, not treated as a separately managed, always present element. Getting the z index layering (frozen column above the scrolling body, header above both), the scroll synchronization (horizontal scroll of the body must not move the frozen column; vertical scroll must move both together), and the visual affordance (usually a subtle box shadow on the frozen column's trailing edge, to signal "there's more scrollable content past here") right is most of the actual implementation work, the "pin a column" feature itself is conceptually simple; the coexistence with virtualization is what takes the time.

Cell axis: inline editing. This turns the grid into something genuinely spreadsheet like, and it needs several explicit design decisions rather than an ad hoc "click to edit" hack:
Edit modes. View mode vs. edit mode per cell (or per row, if you're editing whole records at once) needs a clear, deliberate trigger (double click, Enter key, a pencil icon) and a clear exit (Enter to commit, Escape to cancel, clicking away, decide and be consistent).
Per cell validation. As the user types, the cell needs to validate against whatever rule applies to that field (a number range, a required string, a date format) and show the failure inline, blocking commit until it's resolved or explicitly reverted.
Dirty state tracking. An edited but not yet saved cell needs to be visually distinguishable from a saved one, a colored border, a small dot, so the user always knows what's pending versus what's already persisted. This matters even more once multiple cells across multiple rows can be dirty simultaneously (batch edit workflows).
Optimistic save with rollback. On commit, update the UI immediately (don't make the user wait for a round trip to see their edit reflected), fire the save request in the background, and if the server rejects it, roll the cell back to its prior value and surface why, a toast, an inline error marker on that specific cell. The user should never be left staring at a value that silently didn't actually save.
Keyboard cell navigation. Arrow keys move the "active cell" pointer between cells; Tab/Shift+Tab move similarly (often wrapping to the next/previous row); Enter commits an edit and typically moves down one row (spreadsheet convention); Escape cancels an in progress edit without committing. This is table stakes for anyone doing rapid data entry, mouse only editing of a 500 row table is a real productivity complaint, not a nice to have.

The deep question underneath all of this, worth sitting with rather than rushing past, is where edited state actually lives and how it reconciles with two other things: the cached server rows from rung 6 (an edit is a local override of a cached value until the save round trips and the cache updates for real), and, in any multi user context, edits other people might be making concurrently to the same row (a merge or last write wins strategy has to be chosen deliberately, not fallen into by accident).

Worked example.

A budget line items grid: the "Amount" column is inline editable, numeric, required, must be positive. User double clicks a cell showing "$1,200.00," it switches to an edit mode showing "1200" in a number input, they type "1450," press Enter. The UI immediately shows "$1,450.00" with a small dirty state dot (optimistic), the row's active cell pointer moves down to the next row's Amount cell (spreadsheet convention), and a PATCH request fires in the background. If the server rejects it, say, a business rule requires manager approval above $1,000 and this user lacks that role, the cell rolls back to "$1,200.00," the dirty dot disappears, and an inline error reads "Requires manager approval." The user never had to guess whether their edit stuck.

Self quiz.
Why is a frozen/pinned column materially harder to implement correctly in a virtualized grid than in a fully rendered one, what specifically has to stay in sync?
Walk through what "optimistic save with rollback" actually means for a single edited cell, end to end, including the failure path.
Name the two things edited but unsaved cell state has to reconcile with, and why "just store it locally forever" isn't sufficient for either.

Part 9, Accessibility and the Polish States.

Handle, make a virtualized grid fully keyboard navigable and screen reader correct, and implement the distinct empty, filtered empty, loading, error, and end of data states plus a working export.

The mechanism.

A grid that only works with a mouse, and only shows the happy path, is unfinished, not "missing a nice to have," genuinely unfinished, because a meaningful fraction of real users and a meaningful fraction of real usage sessions hit the non happy path states constantly (every single search starts in a loading state; every unindexed search eventually returns zero results). This rung covers two halves: making the grid accessible from first principles, and making the state matrix honest.

The semantics choice. You choose deliberately between native semantics (from Part 1, best when the grid is mostly presentational, sortable perhaps, but not a cell by cell editable, arrow key navigable widget) and the ARIA grid role (, or ), needed once you've built the spreadsheet like editable, keyboard navigable widget from Part 8. The ARIA grid role exists specifically because native table semantics don't have a built in concept of "one focusable, navigable cell at a time" the way a spreadsheet needs; ARIA grid gives you that vocabulary, at the cost of you now being responsible for implementing all the keyboard behavior that role implies, since ARIA roles are a promise to assistive technology about behavior, not an implementation of that behavior.

Roving tabindex is the mechanism that makes single cell keyboard navigation work correctly: instead of every cell being independently tab focusable (which would force a screen reader user to Tab through hundreds of cells to cross a row), exactly one cell in the whole grid has at any moment, the "active" cell, and every other cell has (focusable programmatically, but skipped by Tab). Arrow keys move the active cell pointer, updating which cell has and calling on it. This means a single Tab keypress moves focus into or out of the whole grid, and arrow keys handle all movement within it, exactly matching how a sighted keyboard user expects a grid to behave, and exactly what a screen reader needs to correctly announce "you're now in cell B4" rather than "you tabbed 40 times."

on a column header (ascending, descending, or none) announces sort state to assistive technology the same way a visual sort arrow icon announces it sighted ly, set it, keep it in sync with the actual sort spec, and don't rely on the visual icon alone to carry that information.

Honest counts under virtualization matter because a screen reader building its notion of "the table" from the DOM will, without help, only ever see the 30 rows currently mounted, it has no way to know there are 100,000 logical rows unless you tell it explicitly, via and (and the column equivalents) set to the logical total and the logical position, not the DOM mounted count and position. This is the direct payoff of the "windowing breaks accessibility" warning flagged back in Part 4, here's the explicit fix: windowing must never be allowed to lie to the accessibility tree, even though it deliberately lies to the rendered DOM.

The state matrix is the other half of "finished," and it's larger than most teams initially budget for:

Conflating any two of these, especially true empty and filtered empty, or error and true empty, is the single most common polish gap, because they're easy to distinguish in code (you have the filter state and the error object right there) but teams often route them through one shared "nothing to show" component that can't tell them apart.

Export belongs here because it's the same "windowing lies to the DOM, so features assuming a full DOM break" problem from Part 4, applied to a concrete feature: for a small, fully client side dataset, CSV/Excel export can run entirely in the browser (serialize the in memory array, trigger a download). Once the export would need rows beyond what the client holds, the entire point of server driven data from rung 5, export has to become a server side job: request an export of "everything matching this filter" (the same selection descriptor idea from Part 7, reused), the server generates the file, and the client gets a download link or a job completion notification, not a blocking wait.

A genuine strategy for small screens deserves a mention too: a table that just shrinks its columns on mobile is usually unusable, horizontal scrolling a data table on a phone is a poor experience. Real strategies include collapsing to a card per row layout below a breakpoint (each "row" becomes a small card showing its most important 2, 3 fields, with a tap through to the rest), hiding lower priority columns responsively, or accepting that this particular grid is a desktop only tool and saying so explicitly rather than shipping a technically responsive but actually broken experience.

Worked example.

A user searches a 40,000 row ticket table for "zzznonexistent." The state renders (not the true empty state, which would incorrectly suggest the whole table is empty): "No tickets match 'zzznonexistent'. Clear search." Meanwhile, a screen reader user tabbing into the grid hears "Grid, 40,000 rows, 0 visible", because is wired to the filtered logical count (0, in this case), not the physical DOM row count, which correctly reports zero regardless of how many rows are mounted elsewhere in unrelated grid instances on the page.

Self quiz.
Why does a screen reader need / set explicitly, rather than being able to infer the total row count from the DOM, in a virtualized grid?
What's the practical difference in required UI response between "true empty" and "filtered to empty," and why does conflating them hurt the user?
Why does client side CSV export stop being viable once you've adopted server driven pagination, what has to change about how export works?

Part 10, Build vs Adopt and Architecting the Grid.

Handle, write and defend a build vs adopt decision for a real product, scored on extensibility, accessibility, bundle size, licensing, and total cost of ownership; sketch the reusable grid contract an org should standardize on.

The mechanism.

At the top of the ladder you stop building one grid and start deciding how an entire organization should get grids at all, every team, every screen, for years. This is a different kind of decision than anything in rungs 1, 9: those were "how do I build this correctly," this one is "should I build this at all, and if several teams need it, how do we avoid each of them rebuilding rungs 1, 9 independently and inconsistently."

The core call is three way, and each option has a real, honest cost profile, there's no free option here, only different places the cost lands:

Headless library (TanStack Table is the canonical current example, verify current docs rather than trusting memory, since this space moves). You own all markup and styling; the library owns state logic, sort/filter/pagination/selection state machines, but zero rendered output. This gives you maximum design flexibility (your grid looks exactly like your design system, not like a library's default theme fighting your CSS) at the cost of you implementing virtualization, accessibility, and the visual layer yourself, on top of the library's state logic.

Full featured commercial grid (AG Grid, MUI Data Grid Pro, and similar). Batteries included, virtualization, sorting, filtering, editing, accessibility, export, often column pinning, sometimes even pivot tables, all working out of the box. The cost is real and multi part: a licensing fee (often per developer or per deployment, and it compounds over years), meaningful bundle weight (these libraries are large, and that's a real page load cost across every screen that uses them), and an extensibility ceiling, when your design or interaction needs diverge from what the library anticipated, you're fighting the library's assumptions rather than writing your own logic, and that friction tends to grow, not shrink, as your product matures and its needs get more specific.

Hand rolled. Maximum control, and correspondingly maximum ongoing maintenance burden, you own every bug, every accessibility gap, every browser quirk, forever, with no upstream fixing it for you. This is the right call far less often than engineers instinctively reach for it; virtualization and ARIA grid keyboard behavior in particular are exactly the kind of "solved but fiddly" problems (echoing the explicit warning from Part 4) where reinventing them from scratch burns significant time to arrive at something an existing library already does correctly.

Make the call on evidence, scored explicitly across five axes, not on novelty or on which option is most fun to build: extensibility (how far can this bend before you're fighting it), accessibility maturity (does it already implement roving tabindex, honest virtualized row counts correctly, or do you inherit that work), bundle size (real, measured, per screen cost), licensing (cost now and its trajectory as your team/usage scales), and total cost of ownership measured in years, not the first sprint, a hand rolled grid that took two weeks to build and needs a day of maintenance every month for the next three years has a very different TCO than its two week build cost alone suggests.

Once the build vs adopt call is made, the higher order task is architecting the reusable grid contract, a single internal abstraction so every team building a new screen inherits virtualization, server driven state, URL sync, selection as query, inline editing, and accessibility for free, instead of every team re solving rungs 1, 9 independently and shipping ten inconsistent, half accessible tables across the product. This contract is where every decision from the rungs below composes into one coherent system: the column definition shape from Part 2, the request contract from Part 5, the URL state shape from Part 6, the selection descriptor from Part 7, the state matrix from Part 9, all become the fixed, shared surface every team's grid instance configures rather than reimplements. You set explicit performance budgets that must hold at 100,000 rows (first paint time, scroll frame rate, memory ceiling) and treat any new grid instance that violates them as a bug in that instance, not an acceptable variance.

The hardest judgment at this rung, and the one people skip because rungs 1, 9 have primed everyone to think "the answer is a better grid," is naming the cases where the right answer is not a grid at all: a search and detail flow (a search box plus a focused single record view, when users are looking for one specific thing, not scanning many), a chart (when the point is a trend or distribution, not individual records), or a report (a fixed, curated summary, when users don't need to sort/filter/select at all). Recognizing "we don't need rungs 4 through 9 here, we need a search box" is itself a skill this whole ladder builds toward, not a failure to apply it. Finally, set explicit triggers that would make you revisit the whole build vs adopt decision later, a licensing cost that's grown past a threshold, an accessibility requirement the chosen library can't meet, a performance budget a new use case blows past, so the decision is a living one with named conditions for reopening it, not a one time choice nobody's allowed to question again.

Worked example.

A mid size SaaS company has six product teams, each of whom has independently built a data table in the last two years, three different sort implementations, one with no keyboard access at all, one that jank's past 2,000 rows, licensing fees paid twice for two different commercial grids by two different teams who didn't know about each other. The evidence based call: adopt a single headless library org wide (extensibility wins because the six teams' visual designs already diverge meaningfully and a full commercial grid's theming would fight all of them; TCO wins because a single shared internal wrapper amortizes the accessibility and virtualization work once instead of six times; licensing cost drops to zero). The org then builds one internal component wrapping that headless library, implementing the column definition contract, URL sync, selection as query, and the state matrix once, and mandates every new table go through it, with a written performance budget (60fps scroll at 100k rows, sub 200ms first meaningful paint) that any team's specific grid instance must meet before shipping.

Self quiz.
Name the five axes you should score a build vs adopt decision on, and briefly say what each one actually measures.
Why does "extensibility ceiling" tend to get worse over time for a full featured commercial grid, rather than staying constant?
Give one concrete example of a use case where the right answer is explicitly "not a grid," and say what you'd build instead.

Closing synthesis.

Walk back down the ladder and notice how tightly each rung depends on the ones below it, because that dependency chain is the real structure to remember, more than any individual technique: table anatomy (1) gives you the semantic base every later accessibility feature builds on. Column/row separation (2) is the abstraction that lets sort (3), windowing (4), server driving (5), URL sync (6), selection (7), editing (8), and accessibility (9) all be defined in terms of "columns" and "rows" as stable concepts rather than markup. Windowing (4) and server driving (5) solve two genuinely different bottlenecks, DOM count and network/memory payload, and you need both stacked to actually hit 100,000 rows, not either alone. URL sync (6) turns ephemeral in memory state into something durable and shareable, which selection (7) deliberately opts out of, because selection is session scoped by design. Editing and column interactivity (8) is where virtualization's "the DOM lies" problem resurfaces concretely, a frozen column can't be a row windowing forgot to mount. Accessibility (9) is where every previous rung's shortcuts get paid back explicitly: windowing must not lie to the accessibility tree even though it deliberately lies to the rendered DOM. And build vs adopt (10) is the rung where you stop asking "how do I build this correctly" and start asking "should this be built at all, by us, right now", the meta skill that makes the other nine rungs worth having internalized, because you can't make that call credibly without having actually understood what each rung costs to get right.


Part 5. Table Anatomy.

Table Anatomy.
Tables are for comparing values across a shared set of attributes, not a layout tool, and not always the answer.

Tier: 1/10 Table Anatomy Lesson handle:

Intuition.

Picture a spreadsheet. Now picture a stack of index cards, one per person. If you want to know "what's Maria's salary," the index card is fine, flip to Maria, read the salary line. But if you want to know "who has the highest salary," the index card stack is miserable. You have to flip through all of them, holding numbers in your head. The spreadsheet answers that question at a glance: scan down the salary column.

That's the whole reason tables exist as a UI pattern. A table is a comparison instrument. It puts the same attribute for many things in a single visual line (a column) so your eye can scan, sort, and compare without re parsing each item from scratch. A list of cards is an instrument for something else: browsing distinct, mostly self contained things where each item's internal layout matters more than cross item comparison.

Before you write a single tag, the real design decision already happened: is the user's task "compare these across a dimension" or "look at each of these on its own"? Get that wrong and no amount of clever React fixes it, you'll have built a fast, accessible, beautifully virtualized table for a task that needed cards, or a lovingly designed card grid that makes users squint across five open cards to figure out who costs the most.

What's actually happening.

A table is a two dimensional grid: rows are entities, columns are attributes, and the intersection (a cell) is one value of one attribute for one entity. That two dimensionality is the entire value proposition. It lets a user do two different scans without re rendering anything:
Row scan, "tell me everything about this one entity" (read across).
Column scan, "tell me this one attribute for every entity" (read down).

Cards and lists collapse that second axis. A card is really a tiny table with one row, great for row scanning, useless for column scanning. When someone says a table "feels overwhelming," it's often actually working as designed for a task the user wasn't trying to do (they wanted one item, not a comparison), and the fix is a view, not a font size.

This is a threshold call, not a strict rule. A comparison table with 3 4 attributes and 5 rows might read better as cards on mobile, because the columns don't have room to breathe and row scanning ends up being the actual use case at that width. A "list" of 50 items with 6 shared attributes per item is begging to be a table, no matter how the mockup drew it. Use this decision rule:

The decision hinges on whether the user's task is cross item comparison of shared attributes, not on data volume alone.

Once you land on "table," the second decision is the skeleton, the semantic HTML that makes it a real table and not a grid pretending. This matters for three concrete reasons, in order of how often people forget them:
Screen readers navigate tables specially. A real gives assistive tech a table navigation mode, announcing "row 3 of 40, column Salary" as the user moves, which a stack of styled s never gets for free, no matter how visually identical it looks.
Browsers and tools understand natively. Print layout, "reader mode," copy paste into a spreadsheet, find in page, all of it assumes table semantics.
The skeleton documents the data model. thead/tbody separates "this row defines the columns" from "this row is data," which matters the instant you add sorting, sticky headers, or footers with aggregates.

The skeleton, piece by piece:

Every piece exists to answer one question for someone who can't see the grid visually: what am I looking at, and where in it am I?

Walk through what each piece actually buys you:
is the table's name, read out before anything else by a screen reader, and it's the single most skipped element in hand rolled tables. Without it, a screen reader user hits a table with 40 rows and no idea what it's a table of. costs one line and answers the first question every user, sighted or not, silently asks.
/ / aren't styling hooks, they're a structural claim: "these rows are column labels, these rows are data, these rows are summary." Browsers use this for things like keeping the header visible when printing a long table across pages, and it's the anchor point for CSS header patterns later in this guide.
vs is the header/data distinction. A is a header cell for some other cells; a holds a value. Using for what's visually a bold header row looks right and is semantically empty, nothing associates that bold text with the cells below it.
/ is the piece almost everyone skips, and it's the one that actually does the association work. on a says "I am the header for every cell below me in this column." says "I am the header for every cell to my right in this row." Without scope, a screen reader announcing a data cell deep in a wide table has no reliable way to say "Salary: $95,000", it can only say "$95,000," and the user has lost the column.
Common misconception: "I don't need scope or because the table looks fine and sighted users can see the header row is bold." Visual proximity is not a DOM relationship. A screen reader doesn't see boldness or position, it only has the tree you gave it. scope and are how you tell it what your eyes are inferring for free.

The workflow (copy this).
Name the task, not the data shape. Ask "what comparison is the user making?" If you can't state a comparison ("compare price across products," "compare status across tickets"), you may not need a table at all.
List the attributes that are always present. If every row has the same shape (name, status, date, amount), that's a table signal. If items have wildly different shapes (a mixed activity feed of comments, uploads, and status changes), that's a list/card signal.
Sketch the header row first, not the data. Write out your column headers before you touch a single data row. If you can't name a column in three words or fewer, the attribute might not belong in the grid, it might belong in a detail view.
Write the skeleton with real semantics, in this order: becomes becomes becomes.
Decide if you need a row header. Most tables only need (headers across the top). You need too when the leftmost column functions as the row's identity, e.g., a name or ID column that every other cell in that row is "about."
Add only if you have a real aggregate row (totals, averages), don't add it just to hold pagination controls; pagination isn't table data.
Sanity check with a screen reader or the accessibility tree, not just eyeballing the HTML. Confirm each data cell announces its column header.

Produce the artifact.

Take a small, realistic dataset, a list of open invoices, and produce the correct skeleton. This is deliberately unstyled; anatomy first, CSS later in the guide.

Notice: Invoice is the row header  because every other cell in that row is "about" that invoice number, it's the row's identity, not just another attribute. If instead the leftmost column were something incidental like a checkbox or an icon, you would not make it the row header; you'd pick whichever column actually identifies the row (here, the invoice number) and give that, even if it isn't the first.

Also notice what's absent: no grid, no ARIA roles bolted on to fake table semantics, no CSS classes doing the job the HTML elements already do. This is as far as "table anatomy" needs to go, column widths, sorting, sticky headers, and virtualization are all later rungs built on top of this skeleton, not replacements for it.

Pitfalls.
Reaching for a table by default because "it's data." Not all data is comparison shaped. A single user's profile (name, email, bio, avatar) is data but not a table, there's nothing to compare it against. That's a detail view or a definition list.
Reaching for cards by default because "tables feel dense/boring." Density is a styling problem, not an architecture problem. If the task is comparison, a beautifully designed card grid still forces the user to hold five open cards in their head to answer "which is cheapest", a table with breathing room solves it in one glance.
where a belongs. Any cell whose job is to label other cells, a header row, a leftmost identity column, should be, not styled.
Omitting scope. without scope is ambiguous in complex tables (anything with row headers or multi level headers), screen readers can usually infer simple cases, but don't rely on inference when one attribute fixes it outright.
Skipping and relying on a heading above the table instead. An sitting near a table is not programmatically connected to it. is the semantic, guaranteed associated version; use a visible heading in addition if you want extra styling control, but don't use it instead of caption.
Using for pure layout (the pre CSS Grid habit of table based page layout). This lesson's is for tabular data only, reintroducing layout tables reintroduces the exact screen reader confusion scope and exist to prevent, because now real navigation cues are attached to meaningless structure.
Building the header before confirming the comparison. If you can't fill in "the user is comparing across," stop and go back to step 1 of the workflow, you may be about to build the wrong shape entirely.

Terms used.
Row, one entity's full record; reading across a row answers "tell me about this one thing."
Column, one attribute, repeated per row; reading down a column answers "tell me this one thing about everything."
Cell, the value at one row/column intersection; a (header cell) or (data cell)., the table's accessible name/description, announced first by assistive tech.
/ /, structural grouping for header rows, data rows, and summary rows respectively.
scope attribute, on a, declares whether it heads a column  or a row, letting assistive tech associate data cells with their header.
Row header, a that identifies the row itself (an ID, name, or key), as opposed to a holding an ordinary attribute value.

Going deeper.
MDN's, and scope reference pages are the canonical source for edge cases like multi level headers (colspan/rowspan combined with scope or the headers/id attribute pattern for irregular tables), worth a read once you hit a table whose headers don't line up in a simple grid.
The W3C WAI "Tables Tutorial" walks through progressively harder table shapes (simple, irregular, multi level) with the exact markup for each, useful once your table needs grouped column headers (e.g., "Q1" spanning three sub columns).
Later rungs in this guide (, ) build directly on this skeleton, sortable headers get on the same, sticky headers pin the same, and virtualization has to work around preserving this structure, not discard it.

Check yourself.

Answers
What question should you ask before deciding "table" vs. "cards," and why does data volume alone not settle it?
Ask what comparison the user is making, are they comparing the same attribute across many items, or looking at one item at a time? Volume alone doesn't settle it because a small, attribute consistent dataset can still be a comparison task (table shaped), and a large set of rich, differently shaped items can still be a browse task (card shaped).
Why does a screen reader need / even though the header row is visually obvious (bold, top of the table)?
Because a screen reader doesn't perceive visual styling or position, it only has the DOM relationships you declare. scope is the explicit statement that a given is the header for a set of cells; without it, a data cell announces just its value with no column/row context.
What's wrong with using a heading  placed above a table instead of a?
A heading isn't programmatically associated with the table, assistive tech doesn't reliably connect it as the table's name. is inside the table element itself and is announced as the table's accessible name; a nearby heading is optional extra styling, not a substitute.
Given a table of employees with columns Name, Department, Start Date, Salary, which column, if any, should be a row header, and why?
Name, because every other cell in that row (Department, Start Date, Salary) is "about" that employee, Name is the row's identity. It gets; the rest stay.
When would you deliberately choose cards over a table even though the data is comparison shaped?
When the item count is small and each item is content heavy (rich text, images, multiple sub sections) such that column width would starve the content, e.g., comparing 4 pricing plans with long feature lists reads better as cards than as a cramped table.

TL;DR.
A table's job is cross item comparison of shared attributes ("column scan"); cards/lists are for browsing self contained items one at a time ("row scan"). Pick based on the task, not the data volume.
Threshold judgment call: few + content rich items can still favor cards even when comparison shaped; many + attribute consistent items favor tables even at small counts.
Semantic skeleton: becomes becomes (header row(s)) becomes (data rows) becomes optional (aggregates only, not controls).
labels other cells; holds a value. Don't style a to look like a header, use.
on column headers, on the cell that identifies the row (often not the visually first column), this is what lets assistive tech announce "Salary: $95,000" instead of just "$95,000."
is the table's accessible name, read first by screen readers, a nearby does not substitute for it.
Get the semantics right here before adding sorting, sticky headers, or virtualization, those are layered on top of this skeleton in later lessons, not replacements for it.


Part 6. Data In Grid Out.

Data In, Grid Out.
A grid is a pure function. Nothing else should be able to change what the data means.

Tier: 2/10 Data In, Grid Out Lesson handle:

Intuition.

You already know the semantic skeleton, table, thead, tbody. Now put something real inside it: an array of objects from an API, rendered as rows, with columns that know how to label themselves and format their own cells.

The temptation at this stage is to write a table that's really a spreadsheet transcription: loop over the array, loop over, print whatever's there. That works for a demo and fails the moment a real API hands you a createdAt timestamp in UTC epoch milliseconds, a priceCents integer, or a status enum a designer wants shown as a colored pill. You end up formatting inline, in the JSX, mixed with the data itself, and six months later nobody can find the one place that decides how a date looks, because there are forty places.

The fix is a small but permanent architectural decision: separate the data from the description of how to display it. The data array stays exactly what the server or store gave you. A second, independent structure, the column definitions, describes each column: what to read, what to call it, how to format it, maybe how to sort or align it. The render function just walks columns no rows and asks each column, "given this row, what do you show?" The column never touches the row object; it only reads from it and returns a string or a React node.

This is the same idea as separating a template from its data in any templating system, just applied to grids. Once you have it, everything later in this ladder, sorting, filtering, virtualization, server driven paging, inline editing, hangs off the same two structures without a rewrite.

What's actually happening.

Two structures, two jobs:

Rows, an array of plain data objects. This is your source of truth. It is never mutated for display purposes. If the API says, that's what stays in the array, untouched, forever (or until the real underlying data changes, e.g. after a save).

Columns, an array of column definitions, each one a small object describing a single vertical slice of the grid:
an accessor, how to pull the raw value out of a row (, or just the key )
a header, the human label
a formatter (sometimes called render or cell), a pure function that takes the raw value (and often the whole row) and returns what to display
optionally: alignment, width, a stable id for the column itself

The render loop is then genuinely mechanical:

Nothing in that loop knows what a "price" or a "date" is. All the domain knowledge lives in the column definitions, which is exactly where you want it, inspectable, testable in isolation, and reusable if a second grid needs the same column.

The other half of "grid out" is row identity. React (and every virtualization/diffing library downstream in this ladder) needs a stable, unique key per row that does not change across re renders, sorts, or filters. The row's index in the array is not that key, if the array gets sorted or filtered, index 3 might now hold a different row, and React will happily reuse the DOM node for the wrong data (stale focus state, wrong checkbox checked, form inputs bleeding between rows). The key has to come from the data itself: a database id, a UUID, something that identifies this row's identity, not its current position.

Takeaway: rows carry truth, columns carry presentation, and the row's own id, never its position, is what React uses to track it.

Why "never mutated for display" matters concretely: if you format priceCents into and store that string back onto the row object, you've destroyed the number. Now sorting by price has to re parse a currency string (locale dependent, fragile), filtering "price 1000" is a string comparison bug waiting to happen, and if the row gets edited and re saved, you might round trip the formatted string back to the server. Formatting is a read time transformation, computed fresh every render, discarded after paint. It is not persisted, not cached onto the row, not mutated in place.
Common misconception: "I'll just add a displayPrice field onto each row object once, so I don't reformat it every render." This looks like a reasonable memoization instinct, but it conflates two different objects with different lifecycles. The row is your model; the formatted string is a view artifact. The moment you write, you've made the row mutable and display dependent, locale changes, a "compact vs. expanded" toggle, or a second grid showing the same rows with different formatting all become impossible without either duplicating rows or fighting your own cache. If formatting is genuinely expensive, memoize the formatter's output keyed by the raw value and locale, don't write it onto the row.

The workflow (copy this).
Get your data array. Don't touch it. If it needs cleaning (e.g. coercing a string number to a real number, because sorting will need real numbers later), do that once at the boundary where data enters your app, not inside the render loop, and not by mutating the array you were handed. Produce a new array if transformation is needed.
Define your columns as data, not JSX. Each column is an object. Keep this array outside the component render (module scope, or useMemo if it depends on props) so it isn't recreated every render for no reason.
Pick the row key first, before writing any render code. Ask: "what field uniquely and stably identifies a row, independent of its position or its current field values?" Usually an id from the backend. If the data genuinely has no id (rare, flag it as a data modeling gap upstream rather than papering over it with index), use a stable composite of fields that will not change, never the array index.
Write the render as two nested loops, columns inside rows (or rows inside columns if you're doing virtualized columns later, for now, rows outside is simplest and matches reading order). The row's key prop is the id from step 3. Each cell calls the column's formatter; nothing else formats.
Verify formatting is pure and non mutating: run the same row through the same formatter twice, confirm the row object is identical before and after (no fields added, no fields changed). This is the property test that matters most here, not because you need a testing framework at this rung, but because it's the discipline check.
Confirm keys are stable under reorder. Manually shuffle the array (or apply a on a copy) and re render; the same logical row should keep its DOM identity. If you're using React DevTools, you can literally watch component instances persist across the reorder instead of remounting.

Produce the artifact.

Build a small, real grid, not a toy with three fake columns. Use a dataset with at least one numeric field, one date/timestamp field, and one enum/status field, so you're forced to write three different formatters. A product list or an order list works well:

Column definitions, kept separate from any component:

Render function, mechanical and column agnostic:

Notice what's not in this component: no branching, no date formatting logic, no knowledge of what a "status" is. Add a fifth column tomorrow and this component doesn't change at all, only the columns array grows. That's the artifact: prove to yourself that adding or reordering a column is a one line change to a data array, never a change to render logic.

As a stretch check, try rendering the same rows array through a second, differently configured columns array (say, a compact view with only name and price). If that's a five minute exercise, you've built the separation correctly.

Pitfalls.
Formatting inline in JSX. scattered across the render method means every place that shows a price can drift out of sync (one shows cents rounded, another doesn't), and there's no single place to fix a currency bug.
Mutating rows to cache a formatted value. Covered above, it silently converts your model into a view model and breaks sorting/filtering/round tripping later in the ladder.
Using array index as the React key. Fine for a static list that never reorders or filters, actively wrong for a grid, which by rung 3 will sort and filter constantly. Index as key bugs are notorious because they don't crash, they just quietly attach the wrong row's state (a focused input, an expanded row, a checkbox) to the wrong data after a reorder.
Formatters that aren't pure. A formatter that reads, or mutates a module level counter, or depends on render order, will produce inconsistent output between renders and make memoization (coming later) impossible to reason about.
Conflating accessor and formatter. If the accessor does the formatting, you've lost the raw value for anything downstream that needs it as a number, a sort comparator, a filter predicate, an export to CSV. Keep "get the value" and "make it presentable" as two separate steps even when it feels like overkill for a two column demo; the separation pays for itself at rung 3.
Recreating the columns array every render with new formatter closures. Not incorrect, but wasteful and it defeats React.memo on cells. Define columns outside the component, or useMemo them if they depend on props (e.g. a locale prop).
Skipping and caption because "this lesson is about data now, not semantics." The semantic skeleton from rung 1 doesn't get to lapse just because you're focused on the data layer, a screen reader user needs both at once, always.

Terms used.
Row, one record of the underlying data array; the unit of truth, keyed by a stable identity field.
Column definition, a description of one vertical slice of the grid: id, header label, accessor, optional formatter. Data, not markup.
Accessor, a pure function (or key) that reads the raw value for a column out of a row, without transforming it for display.
Formatter (also called render or cell in many grid libraries), a pure function that turns a raw value into a displayable string or node. Runs at render time, produces nothing persisted.
Row key / row identity, the stable, unique value (usually a database id) used to key each row's DOM/component instance, so it survives sorting, filtering, and reordering without losing state.
Derived / view state, anything computed from the source data for display purposes, which must never be written back onto the source data.

Going deeper.
Most production grid libraries (TanStack Table, AG Grid, MUI DataGrid) formalize exactly this split as their core API, a columns config plus a data array, because it's the only architecture that scales to sorting, virtualization, and editing without a rewrite at every rung. Skimming any of their "column definitions" docs pages will show you the same three ideas (accessor, header, cell renderer) with different names.
The general principle here, "never derive display state by mutating the model", is the same discipline behind useMemo based selectors in Redux/Zustand style state management, and behind the classic MVC advice to keep the view a pure function of the model. If that phrase is new to you, it's worth internalizing outside the context of tables too.
Worth sitting with: why does a formatter sometimes need the whole row, not just the raw value (e.g. formatting a "days remaining" column needs both dueDate and today's date, or a currency column needs both amount and a currencyCode field on the same row)? That's why the formatter signature above takes, the raw value covers the common case, the full row covers the cross field case.

Check yourself.

Answers
Why can't you use a row's array index as its React key in a grid?
Because the index reflects position, not identity. Once the array is sorted, filtered, or reordered, the same index points at a different row, and React reuses the existing DOM/component state (focus, checked state, expanded state) for what is now a different logical row.
What's wrong with writing once and reusing it?
It mutates the source of truth row with a view artifact, coupling the model to one particular display format (locale, currency, compact vs. expanded) and making the raw numeric value unavailable to sorting, filtering, or export logic that needs the number, not the string.
What are the two separate jobs a column definition has to do, and why keep them as two separate functions instead of one?
The accessor reads the raw value from a row; the formatter turns that raw value into a display string/node. Keeping them separate preserves access to the untransformed value for anything downstream (sort comparators, filter predicates, CSV export) that needs the real number/date/enum, not its rendered form.
A formatter needs to show "3 days left" from a dueDate field. What does its signature need to look like, and why?
It needs, or more precisely, access to today's date as well as dueDate, because "days remaining" isn't derivable from dueDate alone; it's a relationship between the row's field and something outside the row (the current date), which is exactly why formatters take the row, not just the raw value, when a column needs cross field or external context.
If you added a "compact view" toggle that hides two columns, what should change in the code, and what shouldn't?
Only the columns array passed to the render function should change (fewer entries). The render loop itself, the row data, and the other columns' definitions should be completely untouched, that's the test of whether the separation is real.

TL;DR.
A grid is: rows are the source of truth, columns are the display contract. Keep them as two separate structures.
Column definition = accessor (get raw value) + header (label) + formatter (raw becomes display). Never merge accessor and formatter into one step.
Formatters are pure and run at render time. Never write a formatted value back onto the row, that turns your model into a stale view cache.
Row identity for keys must come from the data (an id), never from array position, position changes under sort/filter/reorder, identity doesn't.
Define columns outside the render path (module scope or memoized) so formatter closures aren't recreated every render.
Adding, removing, or reordering a column should be a one line edit to the columns array, if it requires touching the render loop, the separation isn't real yet.
This split is what every later rung (sort, filter, virtualization, server driven data, inline editing) builds on without a rewrite.


Part 7. Client Side Sort Filter Paginate.

Client Side Sort, Filter, Paginate.
Sort, filter, and paginate an in memory dataset as memoized derived state and know exactly where "in memory" stops working.

Tier: 3/10 Client Side Sort, Filter, Paginate Lesson handle:

Intuition.

You already have a grid rendering from an array (Lesson 2). Now someone wants to click a column header and sort by it, type into a search box and filter, and see 25 rows at a time instead of 400. All the data is already sitting in memory in the browser tab nothing needs to go back to the server for any of this.

Think of the array you're rendering from as a river, and sort/filter/paginate as three gates the river passes through in order: filter narrows the flow, sort orders what's left, paginate slices out one window of it. The gates never touch the original riverbed the source array stays exactly as it arrived. Every time an input changes (a header click, a keystroke, a page number click), the river re runs through all three gates and a new slice comes out the other end. That recomputation is cheap a few thousand rows can be filtered and sorted from scratch on every keystroke and still feel instant which is exactly why nobody bothers with incremental update tricks at this scale. The discipline in this lesson is entirely about where that recomputation lives and how you avoid quietly corrupting the source data while doing it.

What's actually happening.

Three ideas carry this whole lesson, and each one is a common bug waiting to happen if skipped.

1. Sort, filter, and paginate are pure derivations, not stored state.

The temptation is to sort the array "in place" when the user clicks a header, or to filter by mutating the array you already have, or to keep a second array called visibleRows that you manually update. All three are mistakes. The only things that should live in state are the inputs to the derivation: which column is sorted and in which direction, what the current filter text/values are, and which page you're on. The actual rows to render are computed fresh from every time any of those inputs changes. This is the same "display formatting never mutates source data" principle from Lesson 2, extended from formatting a single cell to reshaping the whole rowset.

Why this matters concretely: if you sort in place, the "original" order is gone forever, so clicking a different sort column now sorts an already sorted array (fine for the sort itself, since a stable sort recovers this but you've now lost the ability to reset to "insertion order" as an option, and any code that assumed the array's iteration order matched fetch order silently breaks). If you filter by removing rows from the working array, clearing the filter has no data to restore from unless you kept a separate untouched copy and now you're manually managing two arrays that can drift out of sync. Keeping the source immutable and re deriving every time removes an entire category of "why did my data change" bugs.

2. Memoize the derivation, don't recompute on every render for free.

"Recomputed on every input change" does not mean "recomputed on every component render." In a UI framework, a component can re render for reasons that have nothing to do with your table data a parent re rendered, an unrelated piece of state changed, a context value updated. If your sort/filter/paginate pipeline runs as a plain function call in the render body, it reruns on every one of those renders, including the ones where none of sourceData, sortState, filterState, or pageState changed. At a few hundred rows this is invisible. At a few thousand rows with a filter that does substring matching across several columns, it becomes a visible stutter on totally unrelated state changes typing in a sibling text box, a WebSocket ping updating a "last synced" timestamp elsewhere on the page.

The fix is memoization: cache the derived result and only recompute when one of the actual inputs changed. In React this is useMemo keyed on. In other frameworks it's whatever their equivalent is (computed properties in Vue, selectors in Redux/Reselect, signals with dependency tracking in Solid/Angular). The mechanism differs, the shape of the fix does not: derived data should recompute exactly when its inputs change, and never more.

3. Type aware comparators the part that quietly produces wrong answers.

in JavaScript defaults to converting everything to a string and comparing lexicographically. That's wrong for numbers ( as strings), catastrophic for dates (string sorting ISO dates by coincidence works, but Date objects or non ISO formats don't), silently wrong for currency as string ( fails the same way numbers do), and locale sensitive for text ( under default comparison because uppercase sorts before lowercase in ASCII not what a user expects from "sort alphabetically").

The fix is to attach a comparator to each column definition, not to the sort mechanism. Recall from Lesson 2 that columns are defined separately from data, with an accessor and a formatter. Add a sortFn (or reuse a type field to select one from a small type to comparator map: string, number, date, currency, boolean). The comparator operates on the raw value from the accessor, never the formatted display string sorting "$9,400.00" and "$10,200.00" as strings is wrong for the same reason sorting and as strings is wrong. This is the same raw vs formatted split from Lesson 2, now feeding into sort instead of just display.

The source array never changes shape; sort/filter/page state changes, and the pipeline re derives the visible slice from scratch each time.
Common misconception: "Filtering removes rows, so the row count shrinks, so pagination should be based on the filtered count." This part people usually get right. The part they get wrong is forgetting to reset the current page when the filter changes. If you're on page 5 of a filtered set and the user narrows the filter further so only 2 pages remain, and you don't reset page to 1, the user sees an empty grid with no rows and (if you're not careful) no obvious "why" the filter matched, but page 5 doesn't exist anymore. Always reset page to (or clamp it to the new max) whenever filterState or page size changes sort doesn't need this, since sort doesn't change the count.

4. The order matters: filter, then sort, then paginate.

This sounds obvious once said but is worth stating because getting it backwards produces a real bug: if you paginate before filtering, you're filtering only the 25 rows already on the current page, not the full dataset, and the user's search box appears to "not find" a row that's actually on a different page. Filter narrows the working set, sort orders what survived the filter, paginate slices a window out of the sorted and filtered result. Always in that order.

The workflow (copy this).
State: only the inputs, never the output. In component state (or a small reducer), keep sortColumn, sortDirection, filterValues (an object keyed by column, or a single global search string, or both), page, and pageSize. Do not keep visibleRows or filteredData in state those are derived, not stored.
Give every sortable column a type aware comparator. Extend the Lesson 2 column definition with a type (or explicit sortFn):

Maintain one small comparator per type (number, string/locale aware, date, boolean, currency as number) and look it up by type. Every comparator takes two raw values and handles null/undefined deliberately (decide once: nulls sort first or last, and be consistent across every column don't let it fall out of whatever happens to evaluate to).
Write the derivation as one pure function, independent of your UI framework. Keeping it pure and framework agnostic makes it trivially unit testable and reusable if you ever swap frameworks or reuse the logic in a Node script.

Internally: filter first (using each column's raw accessor, not the formatted string filtering by substring gives an unintuitive result versus filtering the raw number or a normalized string), then sort using the looked up comparator, then.
Memoize the call. Wire deriveRows into your framework's memoization primitive, keyed on every input it reads. Verify by adding a console.count (or equivalent) inside deriveRows temporarily and confirming it does not increment when you change unrelated state elsewhere in the app.
Reset page to whenever filterValues or pageSize changes. Do not reset it when sortColumn/sortDirection changes (the row the user was looking at moves, but the count of rows and thus number of pages is unaffected, so staying on the same page number is defensible some products still choose to reset here for simplicity, which is a legitimate product call, just be deliberate about it).
Render total counts honestly. Show "Showing 26 50 of 1,842" using the filtered count, not the source array's length. This is a small thing that gets skipped constantly and immediately erodes trust when a user filters to 12 matching rows and the footer still claims 1,842.
Know the ceiling and say it out loud in the code. Client side sort/filter/paginate is appropriate while the entire dataset the user might filter across is already in memory and re sorting it is imperceptibly fast in practice this covers a "few thousand rows" ballpark, not a precise number, and depends on row complexity and device. Put a comment or a guard at the point where data is fetched: something like "this pattern assumes the full dataset fits in memory comfortably; past a few thousand rows, move sort/filter/paginate server side (Lesson 5)." That comment is cheap insurance against someone reusing this component against a 200k row endpoint eighteen months from now.

Produce the artifact.

Build on the Lesson 2 grid (data array + column definitions). Add:
A sortState and a header click handler that toggles through ascending descending none (or ascending descending, your call, but be consistent), with a visible sort indicator (arrow or similar) on the active column.
A filterValues state and at least one filter input a single global search box that checks a few string columns is enough to demonstrate the pattern; a per column filter row is a good stretch goal.
A pageState (page, pageSize) with Previous/Next controls and a page size selector, plus the "Showing X Y of Z" label using the filtered count.
The deriveRows pure function, separated from your rendering component, with at least a couple of comparator types (string and number at minimum; add date if your dataset has one).
The memoization wired up, with a temporary counter proving it isn't over firing.

Verify: sort a numeric column and confirm sorts before (proves you're not string sorting). Filter down to a small subset while sitting on page 3, and confirm you land on a valid page instead of an empty grid. Clear the filter and confirm the original row order/count is fully restored (proves the source array was never mutated).

Pitfalls.
Mutating with on the source array. sorts in place and returns the same reference if you call it directly on sourceData you've now permanently reordered your source of truth. Always sort a copy: or.
String sorting numbers, dates, or currency. Covered above, but it's the single most common bug in hand rolled tables. If a sort "mostly works but looks weird past 9 or past 99," this is almost certainly why.
Filtering/sorting on the formatted display string instead of the raw value. Formatted currency, padded IDs, and localized dates all sort or filter incorrectly compared to their raw values. Always derive from the accessor's raw value; only use the formatter for what's painted on screen.
Forgetting to reset the page on filter change, leaving users staring at a blank grid that looks broken but isn't.
Recomputing without memoization and only noticing the jank once the dataset or the filter complexity grows profile this early, not after a user complains.
Case sensitive default string sorting ( before ) shipped as "sort A Z" use a locale aware/case insensitive comparator (e.g., compare lowercased strings, or use localeCompare) for anything user facing.
Not handling null/undefined consistently across comparators decide once whether missing values sort first or last, and apply it everywhere, or sorting will feel randomly broken column to column.
Confusing this lesson's ceiling with a hard number. There is no universal row count where client side sorting "breaks" it depends on row width, comparator cost, and device. The right instinct is not "count the rows and compare to a magic number," it's "does sorting/filtering still feel instant on the least powerful device you support"; when it doesn't, that's your signal to move server side, not any specific count.

Terms used.
Derived state a value computed from other state rather than stored directly; recomputed (or memoized) rather than mutated.
Memoization caching the result of a computation so it's only redone when its actual inputs change, not on every unrelated re render.
Comparator a function that defines sort order between two values; passed to.
Type aware sorting selecting the comparator based on the column's data type (string, number, date, boolean, currency) instead of relying on JavaScript's default string based comparison.
Stable sort a sort where elements that compare equal keep their relative order from before the sort; modern JS engines guarantee is stable.
Predicate a function returning true/false used to decide whether a row survives a filter.
Pagination (offset based, client side) slicing an already in memory array by page and pageSize; distinct from server side offset/cursor pagination in Lesson 5, which slices a query rather than an array.

Going deeper.
MDN's reference is worth reading once end to end the default string coercion behavior and the stability guarantee are both explicitly documented there and worth confirming for whatever JS engine/version you target.
Intl.Collator (and String.prototype.localeCompare) is the standard, locale correct way to compare strings for user facing sort reach for it instead of hand rolling case insensitive comparisons once you need this to work correctly across locales.
If your framework has a memoized selector library (Reselect for Redux, computed refs in Vue, signals in Solid/Angular), read its docs on cache key/dependency semantics the failure mode of "memoized but still recomputing every time" is almost always a dependency array that's a new object/array reference on every render rather than a genuinely unchanged value.
Lesson 4 picks up exactly where this lesson's "ceiling" comment leaves off: why rendering (not deriving) is what actually breaks first, and how windowing fixes the rendering side while this lesson's derivation logic stays valid.

Check yourself.
Why should sortColumn/sortDirection/filterValues/page live in state, but the actual visible rows should not?
A user reports that sorting a "Revenue" column puts $9,000 after $10,000 but before $2,000. What's the most likely root cause, and what's the fix?
Why must filtering happen before pagination in the pipeline, not after?
What bug appears if you forget to reset page to when the filter changes, and why does it look like a "no results" state even when matches exist?
Name two concrete signs (one behavioral, one architectural) that a table has outgrown client side sort/filter/paginate and needs to move server side.

Answers
The inputs (sort column/direction, filter values, page) are the minimal, non derivable facts about what the user asked for they can't be recomputed from anything else, so they must be stored. The visible rows are a pure function of the source data plus those inputs; storing them separately creates a second source of truth that can drift out of sync with the inputs (e.g., you change the filter but forget to recompute rows, or you mutate the row array directly and now sort state and actual order disagree).
Revenue is almost certainly being sorted as a string (default behavior), so sorts before and lexicographically. Fix: attach a / comparator to that column that compares the raw numeric value, not the formatted display string.
If you paginate first, you're only filtering the rows already sliced onto the current page the full dataset's matches on other pages are invisible, so the filter appears to miss results that actually exist elsewhere in the source array. Filtering must narrow the full dataset before pagination slices a window out of it.
If the user is on page 5 and the filter narrows the result set to 2 pages, page 5 no longer exists slice on a too short array returns an empty result, so the grid renders with zero rows even though the filter matched plenty of data. It looks identical to a genuine "no results" empty state, which is exactly why it's confusing the fix is to clamp/reset page whenever the filtered count changes.
Behavioral: sorting or filtering starts to visibly lag or stutter on typical/lower end hardware, even after memoization is confirmed working. Architectural: the full dataset can no longer be fetched and held in memory up front at all (it's too large, or it's inherently unbounded/growing), which means there's no "source array" to derive from client side in the first place the server has to do the narrowing.

TL;DR.
Sort/filter/paginate are pure derivations from state, not stored state themselves keep only the inputs (sortState, filterValues, page, pageSize) in state.
Never mutate the source array; always derive a fresh (or memoized) copy.
Memoize the derivation so it only recomputes when its actual inputs change, not on every unrelated re render.
Pipeline order is fixed: filter sort paginate. Reversing filter and paginate hides real matches.
Use type aware comparators keyed off each column's declared type, operating on raw values never sort/filter the formatted display string.
Reset the page to 1 (or clamp it) whenever the filter or page size changes, or users land on a phantom empty page.
Show counts  based on the filtered total, not the source array length.
This pattern's ceiling is a feel, not a number: client side sort/filter/paginate is fine while it stays instant on your least powerful supported device once it doesn't, or the full dataset can't live in memory at all, move to server driven data (Lesson 5).


Part 8. Windowing Virtualization.

The DOM Ceiling and Windowing.
The browser doesn't run out of data, it runs out of DOM, render only the rows the user can see, plus a small buffer, and swap them as the user scrolls.

Tier: 4/10 The DOM Ceiling and Windowing Lesson handle:

Intuition.

Picture a security guard watching a hundred numbered doors through a peephole that only shows five doors at once. The guard doesn't need keys to all hundred doors simultaneously, just the five currently in the peephole, refreshed as they slide the peephole left or right. Windowing (also called virtualization) applies the same trick to a table: instead of building a DOM node for every row in a 100,000 row dataset, it builds DOM nodes only for the handful of rows visible in the scrollport, and recycles those same nodes as the user scrolls, swapping in new content and repositioning them.

The previous lesson in this ladder established the ceiling: somewhere in the low thousands of rows, the DOM stops being free. This lesson is about the mechanism that lets you blow past that ceiling, not by making the browser faster, but by making it do less work. You're not rendering 100,000 rows. You're rendering 30, over and over, very quickly, in a way that convincingly simulates rendering 100,000.

What's actually happening.

Why the DOM has a ceiling at all.

A row isn't a single object, it's a subtree. A row with eight columns might be a containing eight elements, each containing a text node or a small component (a formatted currency string, a status badge, a checkbox). Multiply by 100,000 rows and you have on the order of a million DOM nodes, each one a real object the browser must allocate, lay out, paint, and keep in memory.

The costs compound in layers:
Memory. Every DOM node carries overhead, style resolution data, layout boxes, event listener records, the JS wrapper object your framework created to manage it. A million nodes is a real memory bill before you've displayed a single pixel of new information.
Layout (reflow). The browser has to compute the position and size of every element relative to its neighbors. Table layout is particularly expensive because column widths can depend on the content of cells across many rows (this is why exists, it opts out of that cross row dependency). Any change that invalidates layout, resizing a column, a row's content changing height, can force recalculation across the whole structure.
Paint and composite. Even rows that are scrolled off screen still exist in the render tree and can still be walked during paint or composite steps depending on what triggered the update.
Framework overhead. React, Vue, and friends keep their own shadow representation of the DOM (a virtual DOM, a reactive dependency graph) so they can diff and patch efficiently. That bookkeeping also scales with node count, 100,000 rows means 100,000 sets of framework side records, not just DOM nodes.
Event handling. A single delegated click listener is cheap. But if each row wires up its own hover state, its own inline edit focus handler, its own drag handle, that's 100,000 listeners the browser is tracking.

None of these costs is caused by the data being large. A 100,000 row array in memory is trivial, a few megabytes at most. The cost is caused by the DOM representation of that data being large. That distinction is the whole lesson: data size and DOM size are independent, and windowing is the technique that keeps them independent.

The core idea: decouple scroll position from rendered content.

A normal scrollable list works because the browser is scrolling content that's actually there, you built 100,000 rows, and the browser just moves the visible window over them via. Windowing fakes this. It builds a tall, mostly empty container sized as if all the rows existed, but only populates the slice currently in view.

Concretely:
Compute total content size. If each row is a fixed height (say 40px) and there are 100,000 rows, the full scrollable content would be 4,000,000px tall. You don't render that, you set a spacer element (or the scroll container itself) to report that height, usually via a CSS property or a sizing div, so the browser's native scrollbar behaves as if the content is really there.
Listen to scroll position. On every scroll event (throttled to animation frames), read the current scrollTop.
Map scroll position to a row range. With fixed row height, this is arithmetic. With variable row heights it requires a maintained offset cache (more on this below).
Render only that range, plus overscan. Overscan is a small number of extra rows rendered just outside the visible viewport (above and below) so that fast scrolling or keyboard navigation doesn't show a blank flash before new rows paint in.
Position the rendered rows absolutely. Since you're only rendering rows 240 270 out of 100,000, you can't rely on normal document flow to place them at the right vertical offset, row 240 needs to visually sit where row 240 would sit if all 240 rows before it were rendered. So each rendered row gets an explicit or top offset computed from its index and row height.
Recycle, don't rebuild. The efficient implementations don't create new DOM nodes for every scroll tick, they reuse a fixed pool of row elements (enough to cover the viewport plus overscan) and just update their content and position as different data indices scroll into range. This is why the pattern is sometimes called "windowing" (a fixed size window slides over the data) as distinct from naive re rendering.

This is why virtualized lists always live inside a single scroll container that the library controls, the "spacer div is tall, real rows are absolutely positioned inside it" trick depends on the library owning that container's scroll events and sizing math.

Fixed height vs variable height rows.

Fixed height windowing is the easy, cheap case: row index times row height gives you an O(1) formula for where any row sits. This is the version to reach for whenever your rows genuinely are uniform, most data grid use cases are.

Variable height windowing (rows that wrap text, expandable rows, rows with images) is materially harder, because you can't compute a row's offset without knowing the heights of every row before it. Libraries handle this by:
Measuring rows as they're rendered and caching their real heights.
Maintaining a running offset cache (often a sorted array or a specialized data structure) so that "what's the y offset of row N" and "which row is at scrollTop Y" are both fast queries even as measurements arrive incrementally.
Using an estimated height for rows that haven't been measured yet, and correcting the scrollbar/spacer size as real measurements come in, which can cause a visible jump or scroll position drift on first render if the estimate is far off. This is a real, known rough edge, not a solved problem, tune your estimate to be close to the real average row height to minimize it.

Windowing in two dimensions.

Everything above describes vertical (row) windowing. Wide tables with many columns can apply the same idea horizontally, only rendering the columns currently in the horizontal scrollport, which matters for grids with dozens or hundreds of columns. The mechanics are the same (compute visible column range from scrollLeft, position cells with horizontal offsets), but it interacts with sticky/frozen columns in ways covered in a later lesson, for now, know that row windowing and column windowing are separable techniques you can apply independently.

What virtualization breaks.

This is the part that trips people up, because windowing isn't free, it's a trade of one problem (DOM size) for a set of new constraints that ripple through everything downstream in the table's feature set.
Browser find in page (Ctrl+F) stops working for off screen rows. The browser's native text search only sees DOM nodes that exist. A row that hasn't been scrolled into view yet has no text node for Ctrl+F to match, so users searching a virtualized table for a value on row 80,000 will get "not found" even though the data is there. Some teams work around this with a hidden search index or by disabling the expectation entirely; there's no free fix.
Anchor links / deep linking to a specific row don't work without extra plumbing. means nothing if row 4821's DOM node doesn't exist yet. You need to intercept the navigation, compute the scroll offset for that row index, and imperatively scroll the container there before the anchor can "land."
Screen reader and keyboard navigation get harder. Assistive tech that expects to walk a full DOM tree (or a full ARIA tree) to build its notion of "the table" only sees the windowed slice. Roving tabindex and ARIA live region announcements need to be virtualization aware, this is substantial enough to be its own topic later in this ladder, but the seed of the problem is planted here: windowing makes the DOM a lossy, moving window view of the data, and every feature that assumed a complete, stable DOM has to be re checked against that assumption.
and native browser layout features can behave unexpectedly inside a windowed container because the container's real scrollable content is a thin slice, not the full logical content, sticky headers usually need to be handled explicitly by the virtualization library rather than left to plain CSS.
CSS selectors like lie. If you're rendering rows 240, 270 as DOM children 1, 30, no longer means "the 5th row of data", it means "the 5th currently mounted row," which changes as you scroll. Any styling or logic keyed to DOM position instead of a stable attribute will misbehave.
Row measurement and layout thrash if not handled carefully. For variable height windowing, measuring a row's real height requires letting it render, then reading its layout box, that read after write can force a synchronous layout recalculation if you're not batching it, which reintroduces some of the jank you were trying to eliminate.
Printing and "select all + copy" break. Printing a page or Ctrl+A copying text only captures what's in the DOM at that moment, a virtualized table can't be printed or fully copy pasted without a separate, non virtualized export path (this connects directly to the "export" feature covered later in the ladder).

None of these are reasons to avoid windowing, at 100,000 rows you have no real alternative, but they are reasons to treat "we're virtualizing this table" as a decision with a checklist of downstream features to verify, not a drop in performance toggle.

Row count and row height uniformity decide whether you need windowing at all, and which flavor, the downstream breakage checklist applies regardless.
Common misconception: "Virtualization just means pagination but scrolly instead of clicking Next." No, pagination replaces the entire dataset fetched or held (see the next lesson on server driven data); windowing replaces only the DOM representation of a dataset you may already hold fully in memory. You can virtualize a 5,000 row array that's entirely client side with zero network involvement. The two techniques solve different bottlenecks (data transfer/memory vs. DOM node count) and are frequently combined but are not the same lever.

The workflow (copy this).
Confirm you actually need it. Re derive the ceiling from the previous lesson for your actual row shape (column count, cell complexity) rather than assuming a round number, a table of 3,000 rows with heavy per cell components may need windowing sooner than a table of 8,000 rows with plain text cells.
Establish row height. Can rows be a fixed pixel height? Push hard for yes, fixed height windowing is simpler, faster, and has none of the estimate drift rough edges. If rows must vary (wrapped text, expandable detail), plan for a measurement and cache approach and set a realistic default estimate.
Pick fixed height or variable height windowing based on step 2, and reach for an established virtualization library rather than hand rolling the offset math, recycling pool, and overscan tuning, this is a solved but fiddly problem (build vs adopt is its own lesson later in this ladder, but windowing is the canonical example of "don't build this yourself unless you have a very specific reason").
Wire the scroll container correctly. The library needs to own the scrollable element, verify there's exactly one scroll container, that its height is set (windowing needs a bounded viewport to compute what's "visible"), and that the tall spacer/total size element is sized from your real row count and row height(s).
Set overscan deliberately, not by default. Too little overscan shows blank flashes during fast scroll or keyboard paging; too much re introduces DOM bloat. Start small (a handful of rows) and increase only if you observe flashing during real scroll testing, don't guess a large number defensively.
Key rendered rows by stable data identity, not by DOM position. Use the row's real ID or stable index as the recycling key, never rely on or array position within the currently mounted slice, this connects back to the "stable row keys" rule from Lesson 2, and windowing is exactly where violating it causes recycled rows to show stale or mismatched content.
Walk the breakage checklist from "What's actually happening" above against your actual feature set: does this table need Ctrl+F support, deep links to a row, print, full table copy, screen reader row by row navigation? For each "yes," design the explicit workaround now rather than discovering the gap after ship.
Verify with a scroll jank check, not a glance. Scroll fast, scroll with keyboard (Page Down / End), resize the window, and watch for blank flashes, layout shift, or scroll position jumping, these are the observable symptoms of overscan being too small or height estimates being wrong.

Produce the artifact.

Take the column defined grid component from Lesson 2 (or a similar array plus columns setup) and add windowing to it using a real virtualization library appropriate to your stack (for example, a "virtual" or "virtualized list" package in the React ecosystem, or the equivalent for your framework, check current docs for the exact API rather than relying on memory, since these libraries' APIs evolve).

Build it against a generated dataset of at least 50,000 rows, fixed row height, and verify three things explicitly:
Open DevTools' node count / memory panel and confirm the number of (or row equivalent) elements in the DOM stays roughly constant (a small multiple of your overscan setting) regardless of total row count, it should look the same whether the dataset is 50,000 rows or 500,000.
Scroll to the bottom via keyboard (End key) and confirm the correct last row's data renders, this exercises your offset math at the boundary, a common off by one source.
Try Ctrl+F for a value you know exists only in a row far outside the current scroll position, and confirm your assumption about it failing, then write one sentence in a comment or README noting the find in page limitation and what (if anything) you're doing about it. Making this limitation explicit, on purpose, is the actual artifact here, not just the working scroll.

Pitfalls.
Rendering the "full" dataset into a windowed container and expecting the library to hide the extra nodes for you. Windowing libraries render only the slice you tell them to, if you still map over all 100,000 items and pass them all as children, you've built all 100,000 DOM nodes and merely scrolled them inside a fancy container. The library has to be driving which items get rendered.
Forgetting the spacer/total size element, which leads to a scrollbar that's the wrong size (often way too short) because the browser thinks the scrollable content is only as tall as the currently rendered rows.
Non fixed heights fed into a fixed height virtualizer. If row content can wrap (long text, no /truncation) but you've configured fixed height windowing, rows will visually overlap or clip, because the library is placing them at fixed offsets that assume uniform height.
Overscan set to zero "for performance." This looks fine in a slow manual test and then flashes blank white rows the instant a real user scrolls with a mouse wheel or flicks a trackpad, overscan exists specifically to cover the gap between "scroll event fires" and "new rows finish rendering."
Keying recycled rows by array/render position instead of data identity, causing a classic symptom: scroll down, scroll back up, and a row briefly shows the wrong data before the recycle logic catches up, or (worse) an input inside an editable cell retains focus/value across what should be two different rows.
Measuring variable row heights inside the render pass in a way that forces layout thrash, read the measured height after the browser has painted (e.g., via a resize observer or a post render effect), not synchronously mid render, or you'll force the exact reflow cascade windowing was supposed to prevent.
Assuming windowing alone fixes performance for a table that's also slow because of unrelated causes, expensive per cell computation, unmemoized formatting functions re running every render, or a slow comparator, windowing reduces DOM count, it does nothing for the cost per rendered row. If your 30 visible rows are each doing expensive work, windowing won't save you; that's a Lesson 2/3 problem (memoized derived state, pure formatting) resurfacing.
Testing only with mouse wheel scrolling. Keyboard navigation (Page Down, End, Home, arrow keys inside an ARIA grid) can jump the scroll position by large amounts instantly, which is a much harder overscan/render timing case than a smooth wheel scroll, test it explicitly.

Terms used.
Windowing / virtualization, rendering only the DOM nodes for currently visible (plus overscanned) rows, out of a much larger logical dataset, and recycling those nodes as the user scrolls. The two terms are used interchangeably in this space.
Overscan, extra rows rendered just outside the visible viewport, as a buffer against blank flashes during fast scrolling.
Recycling (row pooling), reusing a fixed, small set of DOM row elements across many data indices, rather than creating and destroying DOM nodes on every scroll event.
Spacer element, the element (or scroll container sizing) that reports the total logical height of all rows, so the native scrollbar behaves correctly even though only a slice of rows actually exists in the DOM.
Fixed height vs. variable height windowing, whether every row is a known, constant pixel height (cheap O(1) offset math) or rows vary (requires measurement and an offset cache, with estimate drift as a known rough edge).
Reflow / layout thrash, the browser recalculating element positions and sizes; "thrash" specifically refers to alternating reads and writes of layout dependent properties in a way that forces repeated, avoidable recalculation.
Roving tabindex, a keyboard navigation pattern (covered fully in a later lesson) that becomes materially harder to implement correctly once the DOM only contains a windowed slice of rows.

Going deeper.
Read the documentation for whichever virtualization library your stack's ecosystem favors, specifically the sections on variable size items and overscan tuning, the exact API names and defaults change across versions, so check current docs rather than relying on memory (this is a good candidate for a Context7 style docs lookup at implementation time).
Look at how your chosen library implements horizontal virtualization for wide tables, since it's a natural next step once vertical windowing is solid and becomes directly relevant once you get to sticky/frozen columns later in this ladder.
Investigate whether your browser's built in CSS property is relevant to your case, it's a different, coarser grained tool (skips rendering work for off screen content the browser itself decides is out of view) rather than a replacement for application driven windowing, but it's worth understanding the boundary between the two.

Check yourself.

Answers
Why does a 100,000 row table jank even though the underlying data array is only a few megabytes? Because the cost isn't in holding the data, it's in the DOM representation of that data: layout, paint, memory, and framework bookkeeping all scale with the number of rendered nodes, not the size of the array in memory.
What's the difference between windowing and pagination? Pagination changes how much data is fetched or held at once (a server or state level concern). Windowing changes how much of an already held dataset gets turned into DOM nodes at once. You can windowing a fully client side, fully loaded dataset with no pagination involved at all.
Why is fixed height windowing so much simpler than variable height windowing? With fixed height, any row's vertical offset is a direct multiplication (index times height), an O(1) formula. With variable height, you can't know a row's offset without knowing the real heights of every row before it, which requires measuring rows as they render and maintaining a cache, plus tolerating estimate drift for unmeasured rows.
Name two browser or user facing features that windowing breaks, and why. Any two of: Ctrl+F find in page (only matches DOM text that currently exists, so off screen rows are invisible to it); deep linking/anchors to a specific row (the target row's DOM node doesn't exist until you scroll to it); print/full table copy (only captures what's currently in the DOM); screen reader/keyboard full table navigation (assistive tech sees only the windowed slice, not the logical whole).
Why does keying recycled rows by data identity (not DOM/array position) matter? Because the library reuses a small, fixed pool of DOM row elements across many data indices as the user scrolls. If a row's identity is tied to its position in the currently mounted slice rather than to a stable data ID, recycling can show stale content briefly, or let interactive state (like focus in an editable cell) leak across what should be two unrelated rows.

TL;DR.
The DOM ceiling is a cost of rendered nodes, not a cost of data size, a large in memory array is cheap; a large DOM tree built from it is not.
Windowing renders only the visible rows plus a small overscan buffer, recycling a fixed pool of DOM nodes as the user scrolls, and uses a spacer element to keep the scrollbar honest about total content size.
Fixed height rows give O(1) offset math and should be your default; variable height rows require measuring and caching offsets, with real estimate drift tradeoffs.
Windowing and pagination are different levers, one shrinks the DOM, the other shrinks what's fetched/held, and they're often combined but solve different bottlenecks.
Virtualization breaks browser find in page, anchor deep links, print/full copy, and naive screen reader/keyboard navigation, treat these as a checklist to verify, not an accident to discover later.
Overscan should be set from observed scroll jank testing (mouse and keyboard), not guessed defensively small or large.
Key recycled rows by stable data identity, never by DOM/array position, to avoid stale content flashes and state leakage across rows.
Windowing reduces node count; it does nothing for the cost of expensive work done per rendered row, that's a separate problem from earlier in this ladder.
Reach for an established virtualization library rather than hand rolling offset math and recycling, this is a solved but fiddly problem.


Part 9. Server Driven Data.

Server Driven Data.
Stop loading the dataset to display a page of it, send sort, filter, and pagination to the server, and defend the UI against the answers arriving out of order.

Tier: 5/10 Server Driven Data Lesson handle:

Intuition.

Rung 4 established the ceiling: you cannot put 100k rows in the DOM. But windowing alone doesn't solve the harder problem underneath it, you also cannot put 100k rows in memory on the client just so you can sort and filter them locally. If your table shows 100k orders, "client side sort/filter/paginate" from rung 3 means downloading all 100k orders (and every field of every one) before the user sees a single row, then re running that sort in the browser every time they click a column header. That's not a table anymore, it's a database export with a UI stapled on.

The fix is the same move databases have made forever: push the work to where the data already lives. The server holds the full dataset, an index, and a query planner. The client's job shrinks to one thing, describe what page of what sorted, filtered slice it currently wants, in a compact request, and render whatever comes back. The table becomes a thin remote control for a query, not a local copy of the warehouse.

This sounds simple until you notice what breaks: every sort click, filter keystroke, and page turn is now a network round trip, so you need to decide when to fire the request (debouncing), how to page through data that might be mutating underneath you (offset vs. cursor), and, the part almost every implementation gets wrong on the first try, what happens when request number 2 for "page 3" comes back before request number 1 for "page 2, but then the user typed a filter" finishes. Without discipline there, your grid intermittently flashes stale data over correct data, and nobody can tell you why.

What's actually happening.

Client side table state, sort column, sort direction, active filters, current page, page size, used to be purely a rendering instruction: "given this array I already have, show me this slice of it." Server driven data promotes that same state into a request contract: a shape both client and server agree on, where the client's state literally is the query.

The server takes that contract, translates it into a real query (SQL /WHERE/LIMIT, an Elasticsearch query, whatever), runs it against an index, not a full scan, and returns a page of rows plus enough metadata to know if there's more. Two design decisions in that contract deserve their own weight class:

Offset vs. cursor pagination. Offset pagination  is simple, lets users jump to an arbitrary page number, and is fine for stable, moderately sized result sets. It breaks in two ways at scale: still makes the database walk past 50,000 rows to discard them (slow, and it gets slower the deeper you page), and if rows are inserted or deleted while the user is paging, the offset math shifts under them, they see a duplicate row or skip one entirely. Cursor pagination  fixes both: the database can seek directly to the cursor using the index instead of scanning past discarded rows, and because the cursor is anchored to a real row's value rather than a row count, inserts/deletes elsewhere in the set don't corrupt your position. The cost is you give up "jump to page 40" and "show total page count", cursors are strictly next/previous, not addressable by number, and computing a true total often means a separate (expensive) query you may choose to skip or approximate.

Deciding between them isn't a coin flip.

Most enterprise grids default to offset because it's what people know and the "jump to page 12" affordance feels expected, then quietly hit the deep page slowdown or the duplicate row bug once a table crosses tens of thousands of rows or the underlying data is live. If you don't yet know which one you need, that's a legitimate reason to start with offset and swap later; just don't bake "page number" into the URL contract so deeply that switching means a breaking change (rung 6 covers URL sync).

Debouncing the request. A sort click or page size change should fire immediately, the user took one discrete action and expects one response. A filter text input is different: every keystroke is not a distinct intent, it's a human still typing. Firing a request per keystroke means the server does five times the work for one search, and, worse, those five responses can arrive in any order. The standard fix is debouncing: wait until the user pauses (a few hundred milliseconds of no new keystrokes) before firing the request. This is a UX judgment call, not just a performance one, too long and the grid feels laggy, too short and you're back to a request storm.

Stale response protection. This is the part that actually determines whether server driven data works in production. Debouncing reduces how many requests fire, but it does not guarantee they resolve in the order they were sent, network latency is not FIFO. If the user filters to "status: open" and then, half a second later, changes it to "status: closed" before the first response lands, you now have two in flight requests and no guarantee which fetch resolves first. If the "open" response happens to arrive after the "closed" response, naively doing in a callback will overwrite the correct "closed" results with the stale "open" ones, and the UI shows results for a filter that's no longer even selected, with no error, no warning, nothing to tell you it happened.

The fix is not "requests always resolve in order", it's "the client only renders the response matching its most recent request, and silently drops the rest."

The mechanism is small: tag every outgoing request with a monotonically increasing id (or just the request object itself), track "what's the latest id I sent," and when a response comes back, compare its id to the latest before touching state. If they don't match, the response is stale, discard it, don't render it, don't even show an error. This single check is the difference between a server driven table that feels solid and one that "randomly glitches" in a way that's brutal to reproduce in a bug report, because it only shows up under real network jitter, never in a fast local dev environment where every response lands in order anyway.

AbortController is the sharper tool for the same job: instead of just ignoring the stale response, cancel the in flight request outright when a new one supersedes it. This saves the wasted bandwidth/server work too, not just the wasted render. Either approach (id check or abort) solves the correctness bug; abort additionally solves the efficiency one.

The workflow (copy this).
Design the request contract first, on paper, before any code. Sort as an array (supports multi column sort later without a breaking change), filters as a structured object keyed by field (not a raw SQL string, never let the client send a query fragment), and pagination as either or. Write down the response shape too: rows, plus hasMore/nextCursor or totalCount, plus a request id echo if you're not handling that purely client side.
Pick offset or cursor deliberately, using the table above, write one sentence justifying the choice (dataset size, mutation frequency, whether "jump to page N" is a real requirement) so the next engineer doesn't have to reverse engineer it.
Centralize table state (sort, filters, page) in one place client side, a reducer, a query params object, whatever your stack idiomatically uses. This state is the contract payload; don't let it drift into separate ad hoc variables that get assembled into the request differently in three places.
Wire state changes to request firing with the right cadence per input type. Sort/page changes fire immediately. Text filter changes debounce. Every fired request captures/increments a request id.
On response, check staleness before touching render state., or wire an AbortController per request and let superseded requests cancel themselves, treating an abort as a silent no op, not an error.
Handle the loading state per request, not globally, so the grid shows "loading" reactively to the current request, not to whichever request happens to still be pending.
Verify by simulating real latency, not fast local responses. Throttle the network (browser devtools network throttling, or an artificial setTimeout in a mock) and rapid fire filter changes; confirm the final rendered rows always match the last filter the user set, never an earlier one.

Produce the artifact.

Build a minimal server driven table for a fake "orders" dataset (client side mock is fine, the point is the client side contract and staleness handling, not a real backend):
A mock "server" function that simulates network latency with a randomized delay (e.g. 100, 800ms) so responses can arrive out of order, and returns.
A request contract object type/shape documented at the top of the file.
Client state (sort, filters, cursor) centralized in one reducer or state object.
A text filter input that debounces (roughly 300ms) before firing.
Sort header clicks and "next page" that fire immediately.
A latestRequestId (or AbortController) guard so a slow, superseded response never overwrites newer results, prove it by rapid firing filter changes and confirming the rendered rows always match the last filter typed, even with randomized latency working against you.
A visible per request loading indicator that reflects the current request, not a stuck "loading" from an earlier one that resolved out of band.

Pitfalls.
Building the whole client side sort/filter/paginate pipeline from rung 3, then just swapping the data source to a fetched array. That's not server driven data, that's fetching the whole dataset once and doing everything client side afterward. The point is the server does the sorting/filtering/paging; the client sends parameters and renders what comes back, nothing more.
No staleness protection at all. This is the single most common bug in server driven tables and the hardest to catch in casual testing, because on localhost every response resolves in order. It only surfaces under real world network jitter, often first reported by a user, not by QA.
Debouncing sort and pagination the same way you debounce a text filter. A user clicking a column header expects instant feedback for that specific discrete action; delaying it to match a text input debounce window just makes the grid feel unresponsive for no benefit, debouncing exists to smooth continuous input, not to be applied uniformly.
Letting the client send raw filter logic (a SQL fragment, an arbitrary expression string) instead of structured, validated parameters. Beyond the obvious injection risk, it also means the server can never safely cache, index, or optimize for the shapes of query it receives, and you cannot support cursor pagination against an oracle you don't control.
Computing an exact totalCount on every single request "just in case the UI wants it." If you've chosen cursor pagination specifically to avoid the cost of counting/scanning, don't undo that savings by running a full count query anyway every page load, decide upfront if you need a total at all, and if you do, consider computing it less frequently or approximating it.
Treating an aborted request as an error. If you use AbortController for staleness handling, an aborted fetch will throw, catch that specific case and no op it; don't let it flash an "error loading data" toast for something that isn't an error, it's the mechanism working correctly.
Forgetting the cursor needs a tiebreaker when the sort field isn't unique. Sorting by createdAt alone, where multiple rows share a timestamp, means a naive cursor  can skip or repeat rows at the boundary. Append a unique column (usually id) to both the sort and the cursor comparison.

Terms used.
Request contract, the agreed upon shape of the parameters the client sends (sort, filters, pagination) and the shape of what the server returns; the client's local table state and this contract should be the same object, not two things kept in sync by hand.
Offset pagination, paging by row count; simple and addressable by page number, but slows down on deep pages and is fragile if rows are inserted/deleted mid session.
Cursor pagination, paging by anchoring to a value from the last row seen; scales better and stays stable under concurrent mutation, at the cost of "jump to page N" and cheap total counts.
Debouncing, delaying an action (here, firing a request) until a burst of triggering events (keystrokes) has paused, so one logical intent produces one request instead of one per keystroke.
Stale response, a network response that arrives after a newer request has already superseded it; rendering it would show outdated data as if it were current.
Request id / race guard, a monotonically increasing tag on each outgoing request, compared against the latest sent id when a response arrives, so superseded responses can be identified and dropped.
AbortController, a browser API for cancelling an in flight fetch; used here to actively cancel superseded requests rather than merely ignoring their eventual response.
Index seek, a database operation that jumps directly to a location using an index, in contrast to a scan that walks rows sequentially; cursor pagination is fast because it maps onto a seek, offset pagination at depth maps onto a scan and discard.

Going deeper.
Look up how your specific database (Postgres, MySQL, whatever backs your grid) implements keyset/cursor pagination, the exact SQL pattern  and how it uses composite indexes matters for whether you actually get the seek performance you're expecting.
If your API layer is GraphQL, read about the Relay cursor connection spec (edges, node, pageInfo.hasNextPage, cursor), it's a widely adopted, pre designed version of exactly this request contract, useful as a reference shape even if you're not using GraphQL.
Read up on AbortController and AbortSignal browser APIs directly, most fetch libraries (native fetch, many HTTP clients) support passing a signal, and this is the cleanest way to implement the "cancel superseded request" half of stale response protection.
Rung 6 ("State That Survives") picks up directly where this lesson's request contract leaves off, once sort/filter/page live in one client side state object, syncing it to the URL and layering a stale while revalidate cache on top is a natural next step, not a rebuild.

Check yourself.
Why does 100k row client side sort/filter/paginate fail even after you've solved the DOM row ceiling with windowing?

Windowing solves rendering 100k rows (only visible ones hit the DOM), but the client still has to download and hold all 100k rows in memory to sort/filter them locally, and re sort that whole array in the browser on every interaction. The two problems are independent, windowing fixes the DOM, server driven data fixes the network/memory footprint.
A user is on page 40 of an offset paginated table sorted by "date created," and five new rows get inserted while they're browsing. What goes wrong, and how does cursor pagination avoid it?

The OFFSET math shifts: rows they've already seen get pushed later in the result set, so paging forward can re show a row they already saw or skip one they haven't. Cursor pagination anchors to the actual value of the last row seen (e.g., its createdAt + id), so inserts elsewhere in the set don't change where "next page" starts.
Why is debouncing alone not sufficient to prevent stale data from appearing in the grid?

Debouncing controls how many requests get sent, not the order in which their responses arrive. Even with debouncing, if two requests are in flight, network latency can deliver them out of order, the response to an earlier, now superseded request can still arrive after the response to the latest one, unless there's an explicit staleness guard (request id check or abort) on the client.
What's the mechanism for stale response protection, concretely?

Tag every outgoing request with an increasing id (or hold a reference to it), track the latest id sent. When a response arrives, compare its id against the latest, if it doesn't match, discard the response without rendering it. Alternatively, use AbortController to actively cancel the previous in flight request the moment a new one is fired, and treat the resulting abort as a silent no op rather than an error.
Why shouldn't the client ever send a raw filter expression (like a SQL fragment) to the server?

It's an injection risk, but it also removes the server's ability to reason about, index, cache, or optimize for the query shapes it receives, a structured, validated filter object (field + operator + value) lets the server map filters onto known indexes and safely combine them with cursor pagination; an arbitrary expression is an opaque black box the server can't optimize around.

TL;DR.
Server driven data means the client sends a request contract (sort, filters, pagination) and renders whatever the server returns, it never holds or locally re sorts the full dataset.
Offset pagination (OFFSET/LIMIT) is simple and page addressable but slows down on deep pages and breaks under concurrent inserts/deletes; cursor pagination (anchored to the last row's value) scales and stays stable but gives up "jump to page N" and cheap totals.
Debounce continuous input (text filters); fire immediately on discrete actions (sort clicks, page turns, applied dropdown filters).
The critical, easy to skip piece is stale response protection: tag requests with an id (or use AbortController), and only ever render the response matching the latest request, discard or cancel the rest.
This bug is invisible on a fast local network and only appears under real latency/jitter, test with artificial delay, not just happy path localhost.
Never let the client send raw query logic (SQL fragments); send structured, validated parameters the server can index against.
Cursors need a unique tiebreaker column appended when the sort field itself isn't unique, or you'll skip/repeat rows at page boundaries.
This lesson's centralized request contract state is exactly what rung 6 syncs to the URL and layers a cache on top of next.


Part 10. Url Sync And Saved Views.

State That Survives.
Table state is one object with many writers, the URL, saved views, and the server cache all need to agree on what it means.

Tier: 6/10 State That Survives Lesson handle:

Intuition.

By the time you've got server driven sort, filter, and pagination working (Lesson 5), your table has a real problem hiding in plain sight: where does the current view actually live? Sort column in a useState. Filters in another useState. Page number in a third. Selected rows somewhere else. Each of those is fine in isolation, but the moment a user hits refresh, shares a link, or clicks "back," all of it evaporates. They filtered to "overdue invoices from Q3, sorted by amount," sent the link to a coworker, and the coworker landed on page 1 of everything.

The fix isn't "add more state." It's the opposite: collapse every one of those useState calls into one object that represents "what is this table currently showing." Once there's one canonical shape, you can do three things to it that were impossible before: serialize it into the URL so links are shareable, save named snapshots of it so users can jump back to "my view," and use it as the cache key for a request layer that knows when data is stale versus fresh. All three of those are projections of the same state object, not three separate features.

This lesson is about building that spine: one state shape, one place it's read from, and a small set of rules for who's allowed to write to it and when.

What's actually happening.

The core move: single source of truth.

Before this lesson, a table's state usually looks like scattered siblings:

Each of these can drift independently, each needs its own effect to sync anywhere else, and none of them individually describes "the view." The fix is to merge them into one object:

This isn't just tidiness. It matters because a single object can be serialized as a unit, diffed as a unit, and treated as a cache key as a unit. Five separate useState calls can't be turned into a URL query string or a request key without first being reassembled, and reassembly is exactly where bugs live (a setPage fires before a setFilters update lands, and you request page 3 of a filter set that's about to change).

The state shape should split into two conceptual buckets even though it's one object:
Shareable / URL worthy: sort, filters, page, pageSize, search query, anything that defines what data is showing. If two people load the same URL, they should see the same rows.
Ephemeral / local only: which row is mid edit, whether a dropdown is open, hover state, scroll position. This never belongs in the URL.

A common mistake is putting everything in the URL (now your URL has a hoveredRowId param) or putting nothing in the URL (now nothing is shareable). The rule of thumb: if losing it on refresh would annoy the user, it's shareable. If losing it on refresh is expected, it's ephemeral.

Syncing to the URL.

Once you have one state object, syncing the shareable slice to the URL is a serialization problem, not a state management problem. The state object becomes a URL search params string and back:

Takeaway: the URL and the state object are two encodings of the same thing, updates flow state to URL on user action, and URL to state on navigation.

Two practical decisions fall out of this:
replaceState, not pushState, for most updates. If every keystroke in a filter box pushes a new history entry, "back" becomes useless, the user hits back 40 times to undo one search. Use history.replaceState (or your router's equivalent, e.g. Next.js router.replace) for routine updates like paging or adjusting a filter. Only push a real history entry for a meaningfully different navigation, e.g., landing on the table for the first time, or explicitly loading a saved view.
Debounce the state update, not just the network request. If you're debouncing an API call at 300ms (Lesson 5), sync the URL on the same cadence, not on every keystroke. Otherwise you get 40 replaceState calls for one word typed into a search box, technically harmless, but it churns the browser's URL bar and any code listening to popstate/location changes.

The serialization format matters less than being disciplined about it. A flat, human readable query string  is easier to debug and share than a base64 encoded JSON blob, and it lets power users hand edit URLs. Reserve JSON in a param for state too complex to flatten (e.g., a compound filter tree), and even then, keep it a fallback, not the default.
Common misconception: "I'll just JSON.stringify the whole state object into one URL param." This works today and becomes unreadable tomorrow, nobody can eyeball to guess what a link shows, and any manual link crafting (support docs, bookmarklets) becomes impossible. Flatten what you can into named params; reach for a blob only for state that genuinely resists flattening.

Reading the URL back in.

The other direction, URL to state, has a timing trap. On first mount, you must read the URL before firing the initial data request, not after. If you initialize tableState with hardcoded defaults and then "correct" it from the URL in a useEffect, you'll fire one request with the wrong filters, then immediately fire a second request with the right ones. That's not just wasteful, if the first (wrong) response arrives after the second (correct) one, you're back to the stale response race from Lesson 5.

The fix: derive the initial state directly from the URL synchronously, during first render, not in an effect that runs after mount. Only fall back to hardcoded defaults for parameters absent from the URL.

Browser back/forward is a second read path, distinct from mount. When the user navigates history, you get a popstate event (or your router's location change callback) with a new URL but no new render triggered by your own setTableState call, you have to listen for it explicitly and re derive state from the new URL, same parser as above. If you forget this, back/forward changes the address bar but the table just. doesn't update, which is a uniquely confusing bug to hand off to QA.

Saved views: named snapshots of the same object.

A saved view is nothing more than the shareable slice of tableState, given a name and persisted server side (or locally) instead of just living in the URL. If you built the URL sync layer correctly, "save current view" is almost embarrassingly simple:

Notice page is excluded. A saved view is a definition of a slice of data, "overdue invoices, sorted by amount", not a frozen position within it. If you save page 4 and the underlying data changes such that there are only 2 pages next week, loading the view should land on page 1 of the current results, not a blank page 4. Page number is inherently transient; sort and filter criteria are durable. This is the kind of distinction that's obvious once stated and a recurring bug when skipped.

Loading a saved view is the mirror image of loading from a URL: take the persisted definition, merge it into tableState, reset page to 1, and, critically, push it into the URL too, so the loaded view is itself now shareable and refresh safe. Saved views and URL state aren't two systems; a saved view is just a URL state that got a name and outlived the browser tab.

Takeaway: "saved view," "URL state," and "default view" are the same state shape at different lifecycle points, not different subsystems.

The cache layer: stale while revalidate.

Once tableState is the single, well defined key for "what should the server return," you can layer a cache on top of the request/response pattern from Lesson 5 without much extra machinery. The state object is the cache key (usually a stable serialization of it, like the URL query string itself).

Stale while revalidate (SWR) is the right default policy for a table like this: when tableState changes to something you've seen before (user paged back to page 1, or re applied a filter combo from a minute ago), show the cached result immediately while firing a background request to refresh it. The user sees data instantly instead of a loading spinner, and gets corrected data a moment later if anything changed server side.

Takeaway: SWR trades a small chance of showing a half second stale table for eliminating almost all loading spinners on navigation the user has already done once.

A few rules make this safe rather than misleading:
Cap the cache. Don't cache every tableState a user has ever visited for the session's lifetime, an LRU cache of a few dozen entries covers realistic back and forth navigation (paging, toggling a filter on and off) without becoming a memory leak.
Invalidate on writes. If the user edits a row inline (Lesson 8) or a bulk action changes rows (Lesson 7), the cached entries for views that include those rows are now wrong. The simplest safe policy is blunt: invalidate the entire cache on any mutation. It costs one extra refetch; the alternative (fine grained invalidation) is a correctness minefield not worth entering unless you've measured a real problem.
Show staleness, don't hide it. If you're rendering cached data while revalidating, some visual signal (a subtle top of table progress bar, a dimmed opacity) tells the user "this might be a beat behind" rather than presenting stale data as equally authoritative as fresh data.
This is a nice to have layer, not a requirement. A table with URL sync and saved views but no SWR cache is still a complete, correct feature. Don't build the cache before the two problems it solves (loading spinners on back navigation, redundant refetches of unchanged filters) are actually annoying someone.

Putting the three pieces together.

The reason this is one lesson and not three is that they share a spine:

All three read the same object. None of them owns it, tableState (plus its setter) is the one source of truth; the URL, saved view storage, and cache are all downstream consumers/producers that stay in sync with it, never competing sources of truth themselves.

The workflow (copy this).
Consolidate state. Audit every useState/useReducer driving the table and merge everything that defines "what's showing" into one object. Leave ephemeral UI state (open dropdowns, hovered row) separate.
Write two pure functions: and. Keep them pure and testable, no React, no side effects.
Derive initial state synchronously from the URL at mount time (not in a useEffect that runs after first render), falling back to defaults for missing params.
On every tableState change, call serialize and history.replaceState (debounced to match your existing request debounce from Lesson 5). Reserve pushState for meaningfully distinct navigations.
Listen for popstate (or your router's location change event) and re derive tableState from the new URL on back/forward, this is a separate code path from step 3, not automatically covered by it.
Build "save view": persist the shareable slice minus page, with a user supplied name.
Build "load view": merge the saved slice into tableState, reset page to 1, and push the result into the URL so it's shareable from that point on.
(Optional) Add SWR caching keyed by the serialized state string: check cache on state change, render cached data immediately if present, always fire a background fetch, update cache and re render on response. Cap cache size and invalidate wholesale on any row mutation.
Verify: reload the page mid filter (state should survive), share a URL with a teammate (should show the same rows), hit browser back after three filter changes (should step back correctly), save a view, change the filters, reload the view (should return to the saved slice, on page 1).

Produce the artifact.

Build (or extend an existing table from Lessons 4 5 with) a small table feature that demonstrates the full spine. Minimum artifact:
A tableState object covering sort, one filter, page, and pageSize.
serialize/deserialize functions with a couple of unit tests each (round trip: for a few representative states, plus a test that missing/malformed URL params fall back to defaults instead of throwing).
URL sync wired to replaceState, debounced, plus a popstate listener.
A minimal "saved views" list (can be localStorage backed for the exercise, no real backend needed) with save/load/delete.
Manually verify the reload/share/back forward/saved view scenarios from step 9 above and note the results. SWR caching is a stretch goal, not required for the base artifact.

Pitfalls.
Putting ephemeral UI state in the URL. A or param means sharing a link puts the recipient into a half open edit state that makes no sense on their screen. If it's not meaningful to someone loading the link fresh, it doesn't belong in the URL.
pushState on every keystroke. Destroys the back button as a navigation tool; users hit back once expecting to undo their last action and instead undo nothing (or undo forty single character edits).
Reading the URL only after mount, in an effect. Causes a double fetch (wrong defaults, then corrected), and under Lesson 5's stale response race, the wrong request can occasionally win.
Forgetting the popstate/back forward listener entirely. URL sync that only goes state becomes URL looks complete until someone actually clicks the browser back button and the table doesn't move.
Saving page as part of a saved view. Produces "view points at page 6 of 2" bugs the moment underlying data shrinks. Save the filter/sort definition; let page reset to 1 on load.
Serializing the entire state as opaque JSON in one param "to be safe." Kills shareability by inspection and makes debugging support tickets ("the customer says their filtered view is broken") much harder than reading.
Treating the SWR cache as a correctness layer instead of a UX layer. If mutations don't reliably invalidate it, users see stale rows and lose trust in the table. When in doubt, invalidate the whole cache on any write, it's cheap insurance.
No cache size bound. An SWR cache keyed by every distinct filter combination a user tries during a session, kept forever, is a slow memory leak in single page apps that stay open all day.

Terms used.
Single source of truth, one object that fully describes current table state; everything else (URL, cache keys, saved views) is derived from or written back to it, never an independent copy.
replaceState vs pushState, browser History API methods; replaceState updates the current history entry in place (no new "back" stop), pushState creates a new one.
popstate, the browser event fired when the user navigates via back/forward, letting code detect the URL changed outside of its own pushState/replaceState calls.
Saved view, a named, persisted snapshot of the shareable portion of table state (sort, filters, page size, not page number).
Stale while revalidate (SWR), a caching pattern that serves a cached response immediately while fetching a fresh one in the background, then updates the UI if the fresh data differs.
Cache key, the value used to look up a cached response; here, a stable serialization of tableState (often just the URL query string).
LRU cache, "least recently used", a bounded cache that evicts its oldest unused entries once it hits a size limit, preventing unbounded growth.
Debounce, delaying an action (a request, a URL update) until a burst of triggering events has paused, to avoid firing once per keystroke.

Going deeper.
Read your router's documentation on shallow routing / replaceState equivalents (e.g., Next.js router.replace with in older versions, or the App Router's useSearchParams/usePathname pair), the exact API for "update the URL without a full navigation" varies by framework and changes between versions, so verify against current docs rather than assuming.
Look at how existing data fetching libraries (React Query / TanStack Query, SWR the library) implement cache keys and stale while revalidate, reading their docs on queryKey design is a fast way to see the pattern applied at production scale before you hand roll it.
The URL as state container pattern generalizes past tables: any UI with meaningfully shareable configuration (dashboards, search results, filters on a map) benefits from the same serialize/deserialize spine.

Check yourself.

Questions
Why should page be excluded from a saved view's persisted definition, but included in the URL?
What goes wrong if you read the URL into state inside a useEffect that runs after first render, instead of during initial state derivation?
Why use replaceState instead of pushState for most table state updates, and when is pushState actually the right call?
In a stale while revalidate cache, what's the difference between a cache miss and a cache hit in terms of what the user sees, and what happens in both cases regardless?
Give one concrete example of state that belongs in tableState and one that should stay a separate, ephemeral piece of local state.

Answers
A saved view defines what data to show (filters, sort), a durable definition. Page number is a transient position within results that changes size over time; persisting it risks landing on an empty or wrong page later. The URL, by contrast, reflects the user's current position right now, so including page there is correct and expected.
It causes the initial render to fire a request with default/wrong state, then a second corrected request once the effect runs, wasted work at best, and at worst a stale response race where the first (wrong) response resolves after the second (correct) one and overwrites it.
replaceState avoids polluting browser history with one entry per keystroke/filter tweak, which would make the back button useless. pushState is right for a meaningfully distinct navigation event, e.g., the very first load of the table, or explicitly loading a different saved view, where a user might reasonably want "back" to return them there.
On a cache hit, the user sees cached data instantly with no loading state (possibly a subtle "refreshing" indicator); on a miss, they see a loading state until the first response arrives. In both cases, a background/foreground fetch to the server happens and the cache is updated with the latest response.
Belongs in tableState: the active sort column/direction, or an applied status filter. Stays ephemeral/local: which row's dropdown menu is currently open, or a cell's mid edit text before it's committed.

TL;DR.
Collapse sort/filter/page/pageSize into one tableState object, it's the single source of truth; URL, saved views, and cache are all downstream of it, never independent copies.
Split state into shareable (belongs in the URL) versus ephemeral (stays local), the test is "would losing this on refresh annoy the user?"
Derive initial state synchronously from the URL at mount, not in a post mount effect, to avoid a double fetch and possible stale response race.
Use replaceState (debounced) for routine updates, pushState only for meaningfully distinct navigations, and always listen for popstate to handle back/forward.
A saved view is the shareable slice of state, named and persisted, with page deliberately excluded and reset to 1 on load.
Prefer flat, readable query params over opaque JSON blobs in the URL, shareability by inspection matters.
Stale while revalidate caching, keyed by serialized tableState, kills loading spinners on repeat navigation, cap its size and invalidate wholesale on any row mutation.
SWR caching is an optional UX layer on top of a correct URL sync/saved views spine, not a prerequisite for either.


Part 11. Selection And Bulk Actions.

Selection and Bulk Actions Across Pages.
Selection is not a list of rows, it's a query, or select all silently means "select the 50 I've loaded."

Tier: 7/10 Selection and Bulk Actions Across Pages Lesson handle:

Intuition.

Picture an inbox with 40,000 rows behind a server driven grid (rung 5 built the pipe; rung 6 made the state survive). The user filters to, sees 40,000 results, and clicks the header checkbox. A dialog offers "Select all 40,000 matching rows." They click it, then hit "Delete."

Now ask: what data structure just represented "all 40,000 rows"? The grid never loaded them, it loaded one page of 50. If selection is, the client would have needed 40,000 IDs in memory before the user could even click delete, which means fetching all matching rows just to know their IDs. That defeats the entire point of server driven data.

The fix is a mental model shift: selection is not a set of rows, it is a query plus exceptions. "All rows matching this filter, except the 3 I've since unchecked." That's the whole lesson. Everything else, the bulk action endpoint, the partial failure UI, the confirmation copy, falls out of taking that model seriously.

What's actually happening.

Why breaks.

A plain of selected IDs works perfectly for client side tables (rung 3) because every row is already in memory, you can enumerate them. Once the server owns the dataset (rung 5), the client only ever holds the current page. A Set can only contain IDs it has seen. Rows on unfetched pages literally cannot be added to it. So "select all" over a Set can only ever mean "select all rows I've scrolled past so far", which is a bug wearing a feature's clothes. Users don't distinguish "select all 40,000" from "select all I can see"; they expect the button to mean what it says.

The query based model.

Represent selection as:

Two modes cover every case:
include mode (the default/normal case): ids is a small set of individually checked rows. Selection = exactly those IDs. This is what you already had, a plain set, just labeled.
exclude mode: entered when the user clicks "select all N matching rows." Selection = "every row matching filter, except the IDs in the exclude set." Unchecking a row while in this mode adds it to ids; re checking it removes it.

This is the same trick as "select all emails in this label, except these 3 I unstarred." It lets the client represent an unbounded selection with a bounded, small data structure, you never need the full ID list on the client.

Selection has exactly two shapes, a short include list, or "everything minus a short exclude list", never a full enumeration.

What the server needs.

The bulk action request sends the selection descriptor, not a row list:

The server re runs the filter query server side (it already knows how, it's the same query the grid uses for pagination) and applies the action to every matching row minus the excluded IDs. This also fixes a subtler correctness problem: the set of rows matching a filter can change between when the user clicked "select all" and when the request lands (new rows arrive, others get filtered out by a background process). Re deriving the row set from the filter at execution time means the action always operates on "what matches right now," which is the only sane definition of "all 40,000 rows" when the underlying data is live.
Common misconception: "Select all" should mean "select the rows currently rendered." It doesn't, or shouldn't. If your UI presents a count ("40,000 results") and an "all" checkbox, users expect "all" to mean the count they were just shown, not the 50 rows sitting in the DOM. If you only support page level select all, say so explicitly in the UI ("Select all 50 on this page") rather than implying a broader claim you can't back up.

Bulk actions and honest partial failure.

Once selection can span thousands of rows, the action itself can no longer be a single atomic client side operation, you can't optimistically flip 40,000 rows in the UI and roll back all or nothing (rung 8's optimistic save pattern doesn't scale to this). Real bulk operations against real systems partially fail: permission checks reject some rows, foreign key constraints block others, a downstream service times out midway through.

Treat the bulk action as a job, not a synchronous call, once row counts get large enough that a request could run past a reasonable timeout:

A bulk action reports a job that finishes with real succeeded/failed counts, not a boolean "it worked."

Design the response contract around three honest states, not two:

Partial failure is the case teams skip because it's annoying to design for, and it's the case that erodes trust fastest, a user who bulk archives 500 tickets and is told "Done" when 4 silently didn't move will eventually find those 4 and stop trusting the bulk button entirely. At minimum, surface the failed count and give a path to see which rows failed and why (a downloadable list, or a follow up filtered view like "show failed rows from job number 123").

Selection across state changes.

Selection interacts with everything else the table already tracks (rung 6). A few rules keep it coherent:
Filter changes while something is selected becomes in exclude mode this is ambiguous (does the exclude set apply to the new filter's row set?). The safe default is to clear selection on filter change and tell the user why ("Selection cleared, filter changed"). Don't silently carry a selection query into a filter it wasn't built for.
Sort changes don't affect selection, selection is defined by filter, not order, so sort changes should leave selection intact.
Pagination never affects selection in either mode; that's the entire point of the model.
Selection is not part of the shareable URL state from rung 6. It's transient, per session UI state, not a "view" someone else should land on.

The workflow (copy this).
Model selection as, not a bare.
Row checkbox toggles: in include mode, add/remove from ids. In exclude mode, add/remove from ids (the exception set), same code path, inverted meaning.
Header checkbox states: unchecked (nothing selected), checked (this page fully selected, but not necessarily "all"), indeterminate (some but not all of this page). After selecting all rows currently on page, show a banner: "All 50 on this page selected. Select all 40,000 matching rows?", a real link, not an assumption.
Clicking that link flips mode to, snapshots the current filter, and clears ids.
Compute the displayed selection count from filter (server reported total) and ids.size, adjusted by mode, never by enumerating rows client side.
Bulk action button sends to the server; never sends an ID list assembled from unloaded pages.
Server re executes the filter query at action time, applies/excludes per mode/ids, and processes as a trackable job for anything beyond a small row count.
Client shows job progress, then a final summary with explicit succeeded/failed counts and a way to inspect failures.
Clear selection on: action completion, filter change, or explicit user action, never leave a stale selection silently pointing at rows that no longer match anything.

Produce the artifact.

Design the selection descriptor and the bulk action contract for one grid you're building or have built. Write out:
The TypeScript (or equivalent) type for the selection state, matching the mode/filter/ids shape above.
The exact header checkbox states and the copy for the "select all N matching" banner.
The bulk action request/response shapes, including the job status polling contract and the partial failure payload shape (what does a single failure entry contain, row id, reason?).
One paragraph on what happens to selection when the filter changes mid selection, stated as a rule, not left implicit.

This is a design artifact, not a full implementation, but it should be concrete enough that a teammate could implement the client and server sides from it without further questions.

Pitfalls.
Building first and bolting "select all" on later. The include/exclude duality is much harder to retrofit than to design in from the start, do it now even if you only ship include mode initially.
"Select all" silently capping at the loaded page. If you can't support true cross page selection yet, say "Select all 50 on this page" in the UI. Don't let a button imply a scope it doesn't deliver.
Sending a full ID array to the server for large selections. If your "select all 40,000" implementation fetches all 40,000 IDs client side just to POST them back, you've defeated server driven pagination for the sake of a checkbox. Send the query, not the IDs.
Synchronous bulk endpoints that time out. A bulk delete of 40,000 rows run as one blocking HTTP request will hit a gateway timeout on real infrastructure. Anything unbounded in row count needs a job/async pattern.
Reporting "Done" on partial failure. Rounding 39,997/40,000 up to "Done" is a trust destroying shortcut. Always report the real counts.
Re executing destructive actions is not idempotent by default. If a bulk job is retried (client reconnect, network blip), make sure re running it against already processed rows doesn't double charge, double send, or error the whole batch, design the server action to be safe to re run on the same selection.
Forgetting selection needs a stale filter guard. If the filter changes after a selection was made in exclude mode, the old exclude set was computed against a different row universe. Clear it rather than silently reinterpreting it.
No path to inspect failures. "3 failed" with no way to see which 3 or why forces the user to manually diff 40,000 rows. Always give a filtered view or export of just the failures.

Terms used.
Selection descriptor, the data structure representing what's selected: mode, filter snapshot, and exception IDs, as opposed to an enumerated row list.
Include mode, selection defined as an explicit small set of chosen row IDs.
Exclude mode, selection defined as "everything matching a filter, except these IDs."
Bulk action, an operation (delete, archive, tag, export) applied to every row in a selection, potentially spanning thousands of rows across unloaded pages.
Partial failure, a bulk action outcome where some rows succeeded and some failed, requiring the UI to report both counts honestly rather than collapsing to a single success/fail boolean.
Idempotency, a retried operation produces the same end state as running it once; needed so a resumed/retried bulk job doesn't double apply.
Job/async pattern, server accepts a long running request immediately (e.g. ) and returns a job ID the client polls or subscribes to for progress and final results.

Going deeper.
Compare how large product inboxes phrase the "select all across pages" prompt (Gmail's "Select all conversations that match this search" is the canonical example), the copy choice communicates scope honestly and is worth studying directly in a live product rather than from a description here.
Look at how your job queue or background worker system (if you already have one) reports partial completion, you may be able to reuse its progress/result contract instead of inventing a bespoke one for bulk table actions.
If your bulk actions are destructive (delete, mass reassign), research your system's undo/audit log strategy before shipping cross page select all, the blast radius of a mis scoped filter is much larger than a mis scoped page.

Check yourself.

Answers
Why can't alone represent "select all 40,000 rows matching this filter" in a server driven grid?
Because the client only has IDs for rows it has fetched (one page at a time); a Set can't contain IDs it has never seen, so it can only ever represent "everything loaded so far," not the full server side result set.
What are the two selection modes, and what does each one store?
include mode stores the small set of explicitly checked row IDs, selection equals that set. exclude mode stores a filter snapshot plus a small set of exception IDs, selection equals everything matching the filter, minus the exceptions.
Why should the server re run the filter query at the moment the bulk action executes, rather than trusting a row list gathered earlier?
Because the underlying data can change between selection and execution (rows added/removed/altered), and because sending 40,000 IDs from client to server defeats server driven pagination. Re deriving "what matches now" from the filter keeps the action correct and keeps the payload small.
A bulk delete of 500 rows reports "Done." Three rows were actually left undeleted due to a permission check. What's wrong with that response, and what should it say instead?
Rounding partial failure up to full success hides real state from the user and erodes trust once they discover the leftover rows. It should report "497 deleted, 3 failed" with a way to inspect which 3 failed and why.
The user has 40,000 rows selected in exclude mode. They change the filter. What should happen to the selection, and why?
Selection should clear (with a visible reason), because the exclude set was computed against the old filter's row universe, carrying it into a new filter silently reinterprets it against a set of rows it was never designed for.

TL;DR.
Selection across a server driven grid is a query plus exceptions, not a, a plain set can only ever hold rows the client has already fetched.
Two modes cover everything: include (a short explicit list) and exclude (a filter snapshot plus a short exception list), never a full row ID enumeration.
"Select all N matching" must be an explicit user action distinct from "select this page," with UI copy that states the real scope.
Send the selection descriptor (mode, filter, exception IDs) to the server; let the server re run the filter and derive the actual row set at execution time.
Large bulk actions are jobs, not synchronous calls, accept immediately, process async, report progress.
Report real succeeded/failed counts on completion; never collapse partial failure into a blanket "Done."
Give users a way to inspect and act on failures (view/export/retry), not just a failure count.
Bulk server side actions should be idempotent enough to survive a client retry without double applying.
Clear or explicitly re scope selection on filter change; leave it untouched across sort and pagination changes.
Selection is transient session state, it does not belong in the shareable URL state from the previous rung.


Part 12. Interactive Columns Inline Editing.

Interactive Columns and Inline Editing.
The grid stops being a read only report and becomes a workspace: columns move, cells edit, and every one of those interactions has to survive a viewport that only renders what's visible.

Tier: 8/10 Interactive Columns and Inline Editing Lesson handle:

Intuition.

Think about the last time you used a spreadsheet versus the last time you used a read only report. The spreadsheet felt alive, you dragged a column wider because a value was truncated, you pinned the name column so it stayed put while you scrolled sideways through quarters, you double clicked a cell and typed a new number. The report just sat there. Your job in this lesson is to make a virtualized grid feel like the spreadsheet without losing the thing that made virtualization work in the first place: only rendering what's on screen.

That tension is the whole lesson. Every feature here, resize, reorder, pin, sticky headers, inline editing, is easy to build in isolation and easy to get wrong in combination with windowing (Lesson 4). A column that's pinned needs to stay pinned across virtualized row renders. An editable cell needs to know its row might not be mounted a second from now. A keyboard navigable grid needs "next cell" to mean something when 99,970 of the rows aren't in the DOM.

The mental model: column configuration is state, not layout. Width, order, pinned or not, and visibility are no longer things CSS decides once, they're state you track, persist, and feed into both the header and the virtualizer on every render. And inline editing is a state machine per cell, not a stray onBlur handler, because the moment you allow a save to fail, "did this save" needs an honest answer.

What's actually happening.

Column state is a first class model, separate from column definitions.

Recall from Lesson 2 that column definitions describe what a column is (a key, a header label, a formatter, an accessor). That doesn't change here. What's new is column state: the mutable, per user, per session (or per saved view, see Lesson 6) record of how those definitions are currently arranged.

Keep these separate. The definition is shipped in your bundle. The state is data, it can live in component state, in the URL, in a saved view, in a user preferences row in your database. Merging them (e.g., baking a live width into the same object the developer wrote formatter into) makes persistence and reset to default painful, because you can't tell what's "config" and what's "user override" anymore.

Rendering a header cell becomes: look up the definition by key, look up the current state by key, render using both. Reordering means changing an order array of keys, not moving objects around in the definitions array.

Resize: track width, don't let the browser own it.

Native HTML tables can autosize columns to content, but the moment you virtualize rows (Lesson 4), autosizing breaks, the browser can't measure content that isn't rendered. So column widths in a serious data grid are explicit pixel (or fr unit) values you own in state, applied via inline style or CSS custom properties, not left to table layout algorithms.

The drag interaction itself is the easy part: pointer down on a resize handle captures the starting width and pointer X, pointer move computes a delta and updates state (usually clamped to a min width so a column can't be dragged to zero and become unreachable), pointer up commits. The part people get wrong is where that width state lives relative to the virtualized rows: if every row independently reads column width from context on every render, a resize drag can cause thousands of row re renders per pixel of movement, which is the same jank problem Lesson 4 spent an entire lesson solving. The fix is the same discipline as always, resize state changes should invalidate only what must repaint (usually: use CSS variables scoped to the grid container so browser style recalculation handles width propagation without React/Vue/etc. re rendering every row's JS).

Reorder: an index array, and a drop target calculation.

Column reordering is drag and drop on header cells. The state change is simple, you're reordering an array of column keys. The part that trips people up is that the visual drag preview and the eventual row layout must read from the same order array, or you get the classic bug where headers show the new order but data columns don't move until a re render fixes it. Resolve reordering by writing the new order to state on drop (not continuously during drag), and derive both the header row and every data row's column layout from that one array.

Pin/freeze: two overlapping scroll containers, not a CSS trick alone.

"Frozen columns" (pinned left/right so they stay visible while scrolling horizontally) is the column axis analog of a sticky header. In principle can pin a column the same way it pins a header row. In practice, once you're virtualizing rows for performance, you typically render the pinned and scrollable regions as separate synchronized panes: a left pinned pane, a center scrollable pane, and optionally a right pinned pane, each rendering the same virtualized row window but a different slice of columns, with vertical scroll position kept in sync across all three (one drives, the others follow via a synced scrollTop, or a shared virtualizer that all three panes read from).

Why not pure CSS for columns too? It can work for a modest number of pinned columns with a plain table, but it stacks badly with row virtualization frameworks that use absolute positioning for row placement (common technique, see Lesson 4), sticky needs an ancestor scroll container it can stick within, and virtualized rows are often positioned absolutely inside a tall spacer div, which changes the containing block math. Most production grade grids resolve this with the multi pane approach rather than fighting sticky positioning through a virtualizer.

Sticky headers (pinning the header row while rows scroll vertically) are the more tractable version of this problem: one axis, and the header row is not virtualized (there's only one of it), so inside the scroll container usually just works, the header only complicates things when you also need it to stay aligned with pinned columns, at which point the header itself needs the same pane splitting.

Pinned columns aren't a CSS trick layered on the grid, they're separate panes sharing one row virtualization window and one scroll position.

Sticky headers need wired to the same state you already track.

You built sort state in Lesson 3 and pushed it server side in Lesson 5. The header UI work here is just exposing that state visually and to assistive tech: an arrow glyph reflecting current sort direction, and on the. This is cheap to add now and expensive to retrofit later once markup has calcified, so do it as part of the header component, not as a follow up accessibility pass. (Lesson 9 covers the rest of the accessibility surface, this is the one piece that belongs here because it's part of the same header component you're already touching for pinning and sticky behavior.)

Inline editing: a per cell state machine.

The naive version of inline editing is "click a cell, swap in an, save onBlur." This works in a demo and falls apart under real conditions: what if the save fails? What if the user tabs to the next cell before the save resolves? What if the value is invalid? What if two saves for the same row race?

Model each editable cell as a small state machine:

A cell is never just "text or input", it's one of five explicit states, and Saving always has two possible exits.

Key decisions this diagram forces you to make explicitly, rather than by accident:
Validation is client side and synchronous where possible, checked on every keystroke or on commit, so the user isn't waiting on a round trip to learn a value is malformed. Server side validation still runs on save (never trust the client alone), but the fast path should catch obvious errors (empty required field, wrong type, out of range) before a request is even sent.
Dirty state is tracked per cell (and rolled up per row), independent of save state, so you can show "unsaved changes" indicators, warn on navigation away, or support a batch "save all" pattern if your grid allows editing several cells before committing.
Optimistic update, with a rollback path that actually works. The standard pattern: on commit, immediately update the displayed value (optimistic), fire the save request, and if it fails, restore the previous value and surface an error, usually inline on the cell, not just a toast, because a toast that scrolls out of view leaves the user with no idea which of the 40 visible cells silently reverted. This means you must hold onto the pre edit value until the save resolves, not discard it the moment you optimistically render the new one.
Race protection. If a user can move to another cell (or another row) before a save resolves, which they can, that's the entire point of inline editing being fast, a slow response for an earlier edit must not clobber a newer edit to the same cell that already landed. The same staleness guard pattern from Lesson 5 (tag each request, ignore responses that aren't for the latest request) applies here per cell, not just per page of data.
Common misconception: "Optimistic update" means you update the UI and don't worry about failure. It actually means the opposite, you're taking on more bookkeeping (holding the previous value, tracking in flight state, wiring a rollback path) in exchange for a UI that feels instant. If you're not prepared to handle the failure case, you don't have optimistic updates, you have a UI that lies when the network hiccups.

Keyboard cell navigation through a virtualized viewport.

A spreadsheet like grid needs arrow keys to move focus cell to cell, Tab/Shift+Tab to move across then wrap to the next row, Enter to commit an edit and move down, Escape to cancel. The standard technique for keyboard navigation in a grid of many focusable elements is roving tabindex: only one cell in the whole grid has at a time (the "active" cell), every other focusable cell has, and arrow key handlers move the active cell pointer and call on the new target. This keeps the grid a single Tab stop from the outside world instead of forcing users to Tab through hundreds of cells to get past it, real content for Lesson 9, but the reason it's mentioned here is that roving tabindex and virtualization interact.

The interaction: if the active cell scrolls out of the virtualized window, its DOM node gets unmounted. Arrow key navigation has to be resilient to "the cell I want to move focus to isn't rendered yet", the usual fix is to update navigation state (row index, column index) first, ask the virtualizer to scroll that row into view if it's outside the current window, wait for it to mount, then call on it, rather than assuming the target DOM node already exists. This is the same "index math, not DOM math" discipline from Lesson 4 applied to focus management instead of scroll position.

The workflow (copy this).
Split column definitions from column state. Definitions are static and code owned; state (width, order, pinned, visible) is dynamic and lives wherever your persisted state layer already lives (component state now, URL/saved view later per Lesson 6).
Resize: pointer handlers update a width map in state on drag; apply widths via CSS custom properties scoped to the grid so row re renders aren't triggered per pixel of drag movement.
Reorder: drag and drop on header cells mutates a single array on drop; both header and row rendering derive column layout from that one array, never let them diverge.
Pin: for anything beyond a couple of pinned columns under virtualization, split into synchronized panes (left pinned / scrollable / right pinned) sharing one vertical scroll position and one row virtualization window, rather than relying on fighting an absolutely positioned virtualizer.
Sticky header: on the header row inside the scroll container (the header itself is not virtualized, so this is the easy axis); wire and a visual sort indicator to the sort state you already have from Lesson 3/5.
Inline editing: implement the cell as an explicit state machine (Viewing becomes Editing becomes Validating becomes Saving becomes Viewing/Error), not an input swapped in on click with a bare onBlur save.
Optimistic save: hold the pre edit value, update the display immediately on commit, fire the request, roll back to the held value and show an inline error on failure. Tag requests so a late response can't clobber a newer edit to the same cell.
Keyboard navigation: implement roving tabindex (one active cell at, rest at ); on arrow key movement, update navigation state first, ask the virtualizer to bring the target row into view if needed, then focus once it's mounted.

Produce the artifact.

Build on your Lesson 5 server driven grid (or a fresh virtualized grid if you're jumping in here). Produce a small working grid, plain HTML/CSS/JS or your framework of choice, with:
At least 4 columns, one of them editable (a text or number field).
Column resize via a drag handle on the header border, with width state visibly persisting across a re render (e.g., trigger a sort and confirm the column doesn't snap back to a default width).
Column reorder via drag and drop of at least two header cells, confirming the data columns follow.
One pinned column (left) that stays visible while the rest scrolls horizontally, this only matters if you have enough columns to force horizontal scroll, so add columns until you do.
A sticky header that stays visible while rows scroll vertically.
Inline editing on one column implemented as the explicit state machine above: click to edit, Enter/blur to commit, Escape to cancel, a simulated save (e.g., Promise with setTimeout and a coin flip failure) that on failure rolls the cell back to its previous value and shows an inline error, do this deliberately, force the failure path with a hardcoded reject at least once, and confirm the rollback actually restores the old value rather than leaving the cell blank or stuck in "Saving."
Basic arrow key navigation between cells using roving tabindex.

Write down, in a short README or comment block: which of these features you implemented with a library primitive versus by hand, and where the pinned column or roving tabindex logic surprised you. That note is your evidence for Lesson 10's build vs adopt decision.

Pitfalls.
Baking live width into the same object as the column definition. Now you can't tell shipped config from user override, and "reset to default" has nothing to reset to.
Re rendering every row on every pixel of a resize drag. If width lookup happens inside each row's render function reading from a fast changing state value, you've reintroduced the jank Lesson 4 eliminated. Scope width changes to CSS so the browser, not your framework, handles the repaint.
Reordering by mutating the definitions array instead of an order array. This tangles "what a column is" with "where it currently sits," and makes syncing header and row layout error prone.
Relying on for pinned columns inside a row virtualizer that positions rows absolutely. It can look right in a quick test and then silently break the moment a parent adds or transform somewhere in the ancestor chain (both create new containing blocks / stacking contexts that break sticky). Prefer synchronized panes for anything beyond a light one column pin.
onBlur only save with no explicit state. You can't answer "did this save?" for a specific cell after the fact, you have no rollback value to restore on failure, and a fast typist can trigger overlapping saves for the same cell with no ordering guarantee.
Optimistic update with no held rollback value. If you don't keep the pre edit value around until the save actually resolves, failure has nothing to restore to, you either leave the wrong (optimistic) value in place or blank the cell.
No request tagging on save. Two edits to the same cell in quick succession, where the first (slow) response arrives after the second (fast) one, can silently overwrite a newer, already saved value with a stale one.
Roving tabindex that assumes the DOM node it wants to focus already exists. Arrow key navigation past the visible window needs to trigger a scroll into view and wait for the row to mount before calling.
Treating inline editing as "add an input" without validation. Silent bad data (an empty required field saved as empty string, a negative number where only positive makes sense) is worse than a blocked save, because it looks successful.

Terms used.
Column state vs. column definition, definition is the static, code owned description of a column (key, header, formatter); state is the dynamic, user owned record of its current width/order/pinned/visible status.
Pinned/frozen column, a column that stays fixed in place (usually left or right) while the rest of the grid scrolls horizontally.
Synchronized panes, the technique of splitting a grid into separate scroll regions (pinned left, scrollable center, pinned right) that share one vertical scroll position and one row virtualization window.
Roving tabindex, an accessibility pattern where only one element in a composite widget has at a time, and arrow keys move that designation, keeping the whole widget a single Tab stop.
Optimistic update, updating the UI immediately on a user action, before the server confirms, with an explicit rollback path if the server rejects it.
Dirty state, a flag (per cell or per row) indicating a value has been changed locally but not yet confirmed saved.
Request tagging / staleness guard, attaching an identifier or timestamp to an outgoing request so a response can be checked against "is this still the latest request for this target" before being applied, preventing a slow, stale response from overwriting a newer state., the ARIA attribute on a communicating current sort direction (ascending, descending, none) to assistive technology.

Going deeper.
Compare how a headless grid library (a library that gives you state/logic primitives with no rendered markup or styling) handles column pinning versus a full featured grid component, the headless approach usually exposes exactly the pane splitting logic described above as a hook, while a full featured component hides it behind a prop. Neither is wrong; it's the build vs adopt tradeoff Lesson 10 will formalize.
Look at how spreadsheet applications (which predate web grids entirely) handle "cell reference stays valid while column order changes", it's a useful mental model for why column state (order) must be decoupled from column identity (key) in your own data model.
If you want to push inline editing further: try multi cell paste (pasting a block of clipboard data across several cells and rows at once) as a stretch exercise, it forces you to batch multiple state machine transitions and multiple save requests coherently, which is a good stress test of whatever per cell model you built here.

Check yourself.

Answers
Why should column width/order/pinned state live separately from column definitions, rather than merged into one object?
Definitions are static and code owned (what a column is); state is dynamic and user owned (how it's currently arranged). Merging them makes it impossible to distinguish shipped config from user overrides, breaks "reset to default," and complicates persistence, you'd be persisting formatter functions alongside widths.
Why does often fail for pinned columns once row virtualization is involved, even though it works fine for a sticky header row?
Row virtualizers commonly position rows absolutely inside a spacer element to fake full list height while rendering few DOM nodes; that absolute positioning (and any ancestor overflow/transform) can create containing blocks or stacking contexts that break sticky's positioning math along the column axis. The header row is a single, non virtualized element, so it doesn't hit this problem, pinned columns, which must stay pinned across every virtualized row, do.
What are the five states in the inline editing cell state machine, and what are the two possible exits from "Saving"?
Viewing, Editing, Validating, Saving, Error (with Viewing also reachable directly from Editing via cancel). Saving exits either to Viewing (success) or Error (failure, triggering rollback).
What does "optimistic update" actually require you to build, beyond just updating the UI immediately?
You must hold the pre edit value until the save resolves, track in flight save state, and wire an explicit rollback path (restore the held value, surface an error) for the failure case, otherwise you have a UI that lies when a save fails.
Why can roving tabindex arrow key navigation not simply call on the next cell in a virtualized grid?
The target cell's DOM node may not be mounted if it's currently outside the virtualized window. Navigation must update the logical position first, trigger the virtualizer to scroll the target row into view, wait for it to mount, and only then call.

TL;DR.
Treat column width/order/pinned/visible as state, separate from the static column definitions, this is what makes persistence, reset, and saved views (Lesson 6) possible.
Resize via a pixel width map applied through CSS custom properties, not per row JS re renders, or drag becomes janky at scale.
Reorder by mutating a single array that both header and rows read from, never let them diverge.
Pinned columns under virtualization usually need synchronized panes (pinned left / scrollable / pinned right sharing one scroll position), not alone, because virtualizers position rows absolutely.
Sticky headers are the easier axis (, header isn't virtualized), wire into it while you're there.
Inline editing is a state machine (Viewing becomes Editing becomes Validating becomes Saving becomes Viewing/Error), not an input with a bare onBlur save.
Optimistic updates require holding the pre edit value and building a real rollback path, the UI updating instantly is the easy 10%.
Tag save requests so a slow, stale response can't overwrite a newer edit to the same cell.
Keyboard navigation uses roving tabindex (one cell, rest ), and must scroll a target row into the virtualized window before focusing it.


Part 13. Accessibility And Polish States.

Accessibility and the Polish States.
A grid that only works for a mouse, on a fast network, with data that always loads, is a demo, not a product.

Tier: 9/10 Accessibility and the Polish States Lesson handle:

Intuition.

Every rung before this one made the grid do more: virtualize, talk to a server, sync to the URL, select across pages, edit inline. This rung doesn't add a capability. It asks who can use the capabilities you already built, and what the grid looks like when the world doesn't cooperate.

Two people who never show up in a happy path demo will show up in production on day one: someone who navigates with a keyboard because a mouse doesn't work for them, or because they're power using your grid and a mouse is slower; and someone whose network hiccups, whose search returns nothing, whose export times out. If your grid only has one path, mouse, sighted, fast network, non empty results, it has zero paths for a meaningful fraction of real usage. This lesson is about building the other paths, not as an afterthought bolted on before a compliance audit, but as load bearing states the grid is always in.

The two halves of this lesson, keyboard/screen reader access and the empty/loading/error/export matrix, look unrelated but share a root cause: both are about the grid communicating state honestly to someone who isn't watching a fully rendered screen with a mouse in hand. A screen reader user needs the grid to say what's selected, sorted, and how many rows exist, because they can't just glance at it. A user on a slow connection needs the grid to say it's loading rather than silently look empty. Same problem, two audiences: don't let the UI's state live only in pixels.

What's actually happening.

Native table vs ARIA grid, pick based on interaction model, not habit.

You have two legitimate ways to make a table accessible, and picking the wrong one for your interaction model creates more bugs than it fixes.

Native with real // (rung 1) gives you screen reader table navigation for free, arrow key per cell announcement of row/column headers, "row 4 of 20," table browsing in NVDA/JAWS, with zero JavaScript. Native semantics have been implemented and tested across screen readers for decades; you don't own that code, so you don't own its bugs. If your grid's interaction model is "read data, click a row, sort a column," native table markup covers the vast majority of what users need, virtualization complications aside (more below).

ARIA grid (, ) exists for a different interaction model: a spreadsheet like widget where arrow keys move a focus cursor cell by cell, Enter opens a cell for editing, Tab leaves the grid entirely rather than moving to the next cell. This is the model rung 8's inline editing needs, you can't inline edit a table where every cell is independently tab stoppable, because tabbing through a wide grid to reach column J is unusable. ARIA grid trades away free native table navigation for a widget you fully own: you must implement roving tabindex, arrow key handling, and cell level yourself, and you must get all of it right, because a half implemented ARIA grid is worse than a plain table, it advertises interactivity the screen reader will announce ("grid, 3 columns") without actually delivering it.

The decision rule: if the grid is read mostly (view, sort, filter, click to open detail), use a native table. If the grid supports cell level keyboard editing or cell level selection, use ARIA grid, and budget real implementation time for roving tabindex and arrow navigation, it is not a drop in.

Take the free semantics until cell level interaction forces you to build your own, ARIA grid is a bigger commitment than the role attribute suggests.

Roving tabindex, why it exists.

If every focusable cell in a grid has, a keyboard user tabbing into a 50 column, 100 row grid needs thousands of Tab presses to get out the other side. Roving tabindex fixes this: exactly one cell in the whole grid has at any time (the "active" cell); every other cell has (focusable via JS, not via Tab). Arrow keys move the active cell by updating which element has and calling on it. Tab and Shift+Tab move focus into and out of the grid as a single stop, exactly like tabbing past a native.

This is the same pattern used by any composite widget, menus, toolbars, tab lists, and it's worth recognizing as a pattern rather than a grid specific trick: one tab stop for the whole widget, arrow keys navigate within it.

One tab stop in, one tab stop out, arrows do all the moving in between.

Virtualization's collision with accessibility.

Rung 4 established that windowing only renders visible rows plus overscan. That's a direct conflict with two things screen readers rely on: native table row count announcement (a table with 40 DOM rows out of 100,000 logical rows announces "row 40 of 40," which is a lie), and / table wide navigation (there's nothing to navigate to off screen, it isn't rendered).

There is no clean fix, only honest mitigations:
Set and explicitly on the container/rows to the logical count and position, not the DOM count, this tells assistive tech the true scale even though most of the rows aren't in the DOM.
Announce position changes ("row 4,021 of 100,000") via a live region when the user jumps via search/filter/goto, since the natural table traversal cues are gone.
Accept that free form to bottom browsing genuinely degrades in a virtualized grid, for sighted and screen reader users alike, this is a real, disclosed tradeoff of windowing, not a bug you can code your way out of. If a user's core need is linear document style browsing of everything, they need a different feature (export, or a paginated non virtualized fallback), not a fix to virtualization.
Common misconception: "We added ARIA grid roles, so the grid is now accessible." Roles alone announce structure; they don't create keyboard behavior. A with no tabindex handling and no arrow key listener is a screen reader announcing "gridcell" over something a keyboard user cannot reach at all, objectively worse than a plain, unstyled. ARIA is a promise about behavior, not a substitute for it.

and honest counts.

goes on the of the currently sorted column, told to screen readers as "Name, column header, sorted ascending, button." It is not decorative, it is the only way a screen reader user learns the sort state that a sighted user reads off a visual arrow icon. Set it on exactly one header at a time (or omit for multi sort, announcing the primary sort key at minimum); don't leave a stale on a column that's no longer driving the order.

"Honest counts" is the same idea applied to result totals. Rung 5 introduced server driven pagination, which means the client frequently doesn't know the true row count, cursor pagination in particular may only know "there is a next page," not "there are 84,213 rows total." Do not fabricate a number to fill the UI. Options in order of preference: show the real count when the server provides it cheaply; show "1,000+" style truncated counts when the server gives you a capped count; show "many" or omit the count entirely rather than compute or guess one. A wrong count is worse than no count, for both a sighted user making a filtering decision and a screen reader user who has no other way to gauge scale.

The state matrix.

A grid is never just "showing data." At any moment it's in exactly one of a small number of states, and each one needs a deliberate UI, not a fallthrough.

The two empty states deserve emphasis because they're the pair most commonly collapsed into one generic "No data" message, and collapsing them actively misleads the user: "no data ever" wants a create/import action, "filtered to zero" wants a clear filters action, and offering the wrong one wastes the user's next click.

Export deserves its own note because it's the state most often designed as an afterthought bolted onto a finished grid. A 100,000 row export is not "run the same client render with no virtualization", that reintroduces the rung 4 DOM ceiling in the worst possible spot (a background tab someone alt tabbed away from). It has to be a server side job: kick it off, return a job ID, poll or push a completion notification, and hand back a file link. The grid's job is to represent that job's state honestly, queued, running, done, failed, the same discipline as any other async state, not a special case.

Export is a background job with visible state, not a synchronous action the UI blocks on.

The workflow (copy this).
Decide native table vs ARIA grid first, before writing any interaction code, use the flowchart above. Retrofitting one to the other later means rewriting the entire keyboard handling layer.
If native table: verify on every column header, add to the currently sorted header only, add a describing the grid's purpose, and stop, the browser does the rest.
If ARIA grid: implement roving tabindex before anything else (one cell, everything else, arrow keys move it), this is the foundation everything else (editing, cell selection) sits on.
Wire / to logical (not DOM) values if the grid is virtualized, so assistive tech knows true scale.
Never fabricate a total. Decide up front what the server can cheaply tell you (exact count / capped count / no count) and design the UI copy for that reality.
Enumerate the state matrix explicitly in the component's state type, so "what do we render for state X" is a switch statement with no fallthrough case, not an accumulation of ad hoc conditionals sprinkled through the render.
Make refetch loading distinct from initial loading, never blank the table to a spinner on a state that already has data on screen.
Design export as an async job from the start, job ID, status polling or push, explicit done/failed terminal states, and a UI that stays usable while it runs.
Test with a keyboard only (unplug the mouse, or don't touch it) and with a screen reader (VoiceOver on Mac, NVDA on Windows, both free) before calling any of this done. Reading the ARIA spec is not a substitute for hearing what your grid actually announces.

Produce the artifact.

Take a grid you've already built in this ladder, ideally the rung 8 inline editing grid, since it's the one most likely to be ARIA grid rather than native table, and produce two things:
A state matrix table (like the one above) specific to your grid: list every state it can be in, what renders for each, and what triggers the transition. If you can't name all the transitions, that's a sign some states are currently handled by accident (a stale spinner that happens to get overwritten) rather than by design.
A five minute keyboard and screen reader pass: unplug the mouse, turn on VoiceOver or NVDA, and try to (a) reach the grid, (b) understand its sort state from the announcement alone, (c) navigate to a specific cell/row, (d) trigger whatever action a sighted mouse user would click. Write down every place you reached for the mouse anyway, each one is a gap in your keyboard implementation, not a UI polish nit.

Pitfalls.
Adding ARIA roles without behavior. with no roving tabindex and no arrow key handling actively lies to assistive tech about what the widget can do, worse than no ARIA at all.
Fabricating a total row count because the server driven pagination contract from rung 5 doesn't cheaply provide one. Show what you actually know, or show nothing.
set to the DOM row count in a virtualized grid instead of the logical count, announces "row 40 of 40" on a 100,000 row dataset.
One generic empty state for both "no data exists" and "filters matched nothing", different causes need different next actions.
Blanking the whole table to a loading spinner on every refetch (e.g., every filter keystroke), destroying the user's visual anchor on data that was already correct.
Treating export as a synchronous client side render of every row, reintroduces the exact DOM ceiling problem rung 4 solved, just relocated to an export button.
Stale left on a column after the sort changes elsewhere, or applied to more than the column actually driving primary order.
Testing only with a mouse and only visually, the fastest way to ship all of the above unnoticed.

Terms used.
Native table semantics, accessibility behavior (table navigation, header announcement) the browser and screen reader provide for free from correct / markup, with no ARIA or JS required.
ARIA grid, the // pattern for widgets needing cell level keyboard focus, e.g. spreadsheet style editing; requires you to implement all navigation behavior yourself.
Roving tabindex, keyboard pattern where one element in a composite widget holds at a time (arrow keys move it) so the whole widget is a single Tab stop., attribute on a (ascending/descending/none) telling assistive tech the current sort state of that column.
/, attributes conveying the true logical row count/position in a virtualized grid, independent of how many rows are actually in the DOM.
Live region, an ARIA region (/) that announces dynamic changes (e.g., "row 4,021 of 100,000") to screen readers without requiring focus to move there.
State matrix, the enumerated set of UI states a component can be in (loading, empty, error, ready, etc.) and the explicit render/transition for each, as opposed to ad hoc boolean flag combinations.
Honest count, a displayed total that reflects only what the server actually confirmed, never an estimate presented as exact.

Going deeper.
The W3C ARIA Authoring Practices Guide (APG) grid pattern is the canonical reference for roving tabindex and grid keyboard interaction, worth reading in full before implementing an ARIA grid, since the exact key mapping conventions (what Home/End/PageUp do inside a grid) are easy to get subtly wrong from memory.
Compare how a spreadsheet like tool you use daily (a real spreadsheet app, or your email client's list view) handles focus with the mouse unplugged, most well built list UIs are already roving tabindex widgets, and noticing that pattern in the wild is the fastest way to internalize it.
If your grid is virtualized and you need real to bottom or find in page style browsing for accessibility reasons, look at what a non virtualized fallback view or export to view flow would cost, sometimes the honest answer is "this feature needs a different view, not a fix to the virtualized one."

Check yourself.

Q1. A grid supports sorting and row click to open, but no cell level editing or cell level selection. Native table or ARIA grid, and why?

Native table. There's no need for cell level keyboard focus, so ARIA grid would cost you a full custom keyboard navigation implementation for no behavioral benefit, and you'd give up the free, well tested navigation a native gets from the browser and screen reader.

Q2. Your virtualized grid shows "row 40 of 40" to a screen reader on a dataset with 100,000 rows. What's wrong, and what's the fix?

/ are reflecting the DOM row count (only what's rendered in the window plus overscan) instead of the logical dataset size and the row's true logical position. Set those attributes to the logical values explicitly rather than letting them default to DOM structure.

Q3. Why does a filtered to zero results empty state need to be visually distinct from a never had any data empty state?

They call for different next actions, clear the filters vs. create/import the first record, and a generic "No data" message can't tell the user which one applies, wasting their next click and leaving them unsure whether the dataset or their filter choice is the reason nothing's showing.

Q4. Why is client side rendering of every row a bad way to implement "export 100k rows to CSV"?

It reintroduces the DOM ceiling problem virtualization was built to solve (rung 4), rendering (or even just iterating/serializing) 100k rows synchronously on the client blocks or janks the tab, and if the user navigates away or closes the tab mid export, the work is lost with no way to know it failed. Export should be a server side async job with a job ID and pollable/pushed status, independent of what's currently rendered.

Q5. What's the practical difference in effort between adding to your markup and actually shipping an accessible ARIA grid?

The role attribute alone changes only what's announced, a screen reader will now say "grid" instead of nothing in particular, but delivers zero keyboard behavior on its own. Shipping the real thing requires implementing roving tabindex, arrow key cell navigation, and correct /edit mode handling yourself, since none of that comes from the role. A role with no implemented behavior is worse than plain markup because it promises interactivity a keyboard user then can't actually use.

TL;DR.
Native for read mostly grids (free, well tested navigation); ARIA grid only when you need cell level keyboard focus (editing, cell selection), and budget for building all its behavior yourself.
Roving tabindex: one cell at a time, arrows move it, Tab enters/exits the whole grid as one stop.
Virtualization breaks native row count/traversal cues for screen readers, set / to logical values, not DOM counts, and accept that free form end to end browsing is a genuine, disclosed tradeoff.
on exactly the currently sorted header is the screen reader equivalent of the sighted user's sort arrow icon, don't leave it stale.
Never fabricate a total row count; show what the server actually confirmed, or say "many"/omit it.
Treat grid state as an explicit enum (loading initial, loading refetch, empty no data, empty filtered, error, ready) with a distinct render per state, not ad hoc boolean combinations.
Refetch loading must not blank away data the user already has on screen.
Export is a server side async job with visible queued/running/done/failed status, not a synchronous client render of every row.
Test with the mouse unplugged and a real screen reader before calling any of this done, ARIA roles without verified behavior are worse than no ARIA at all.


Part 14. Build Vs Adopt Architecture.

Build vs Adopt and Architecting the Grid.
The last decision isn't a feature, it's who owns the next two years of grid bugs, and how you keep that decision from becoming permanent by accident.

Tier: 10/10 Build vs Adopt and Architecting the Grid Lesson handle:

Intuition.

Every lesson before this one assumed the grid already exists and asked "how do I make it do X." This lesson asks the question that comes before all of them: whose code renders the rows in the first place?

Think of it like choosing a car for a delivery business. You can buy a stock sedan (full featured library, AG Grid, MUI DataGrid), buy a chassis and engine and bolt on your own body (headless library, TanStack Table, react aria's grid primitives), or weld one from scratch in your garage (hand rolled). All three can drive. The difference shows up at year two, when you need a sixth seat, or the manufacturer discontinues the model, or a mechanic quits and nobody else knows how the custom fuel line works.

The mistake most teams make is answering this question with a vibe ("libraries are bloated, we're good engineers, we'll build it") or with inertia ("we used AG Grid at my last job"). Both skip the actual analysis: what does this grid need to do over its lifetime, what does each path cost across that lifetime, and who is going to still be answering for that cost in two years.

What's actually happening.

There are three architectural postures, and they trade control for velocity in opposite directions.

Full featured (batteries included). A library like AG Grid or a commercial DataGrid ships virtualization, sorting, filtering, column pinning, row grouping, cell editing, export, and accessibility as configuration, not code you write. You get enormous functionality on day one. The cost shows up later: you're bound to the library's opinions about markup, state shape, and extension points. When product asks for a UI pattern the library didn't anticipate, you either fight the library's API surface or you fork/patch it. Licensing matters here too, some full featured grids (notably AG Grid's advanced feature set: row grouping, pivoting, some export modes) are commercial licensed and require a paid tier once you cross from "basic table" into "enterprise" features, so read the license before you architect around a feature you don't have a seat for.

Headless. A library like TanStack Table gives you the logic, sort comparators, filter predicates, pagination state, column visibility, row selection state machines, as framework agnostic hooks, and gives you zero markup. You render every and yourself. This buys back the two things full featured libraries take away: you control the DOM (so your design system's spacing, your accessibility tree, your virtualization library of choice all compose cleanly), and you control which features exist (you're not shipping pivot table code to users who only ever sort a 200 row list). The cost is that you write and own the rendering layer, which is real work, and you're integrating multiple libraries (headless table logic + a virtualizer + your own DOM) rather than getting one cohesive package.

Hand rolled. No library for the table logic either, you write sort/filter/paginate/selection state yourself, on top of possibly a virtualization primitive. This is defensible when your grid's requirements are genuinely narrow (a 40 row settings table doesn't need any of this) or genuinely exotic (no library models your domain's selection semantics). It's rarely defensible for a "real" data grid with 100k rows, bulk actions, and inline editing, you'd be re deriving the content of lessons 3 through 9 of this guide, and every one of those lessons has pitfalls a library maintainer has already hit and fixed for you.

The decision isn't "which is best", it's which fits your actual requirement surface, and that requires making the requirements explicit before you compare options.

Takeaway: the fork isn't "build vs buy," it's "who controls the DOM", and that's decided by whether your design system already has opinions.

Two axes matter more than any feature checklist: extensibility (can you add the weird thing product will ask for in month 14) and who owns the a11y tree (does the library hand you a compliant ARIA grid, or do you inherit its accessibility bugs and can't fix them because the markup isn't yours). Bundle size and TCO are real but secondary, they're easy to measure and easy to overweight; extensibility and a11y ownership are hard to measure and are where teams actually get burned.
Common misconception: "Headless is always the safer/better choice because it's more flexible." Flexibility is a cost, not just a benefit, every degree of freedom you keep is a decision your team has to make and maintain. A full featured grid that matches 90% of your requirements out of the box, with a documented escape hatch for the other 10%, can have lower total cost of ownership than a headless setup where your team hand builds column pinning, sticky headers, and an ARIA grid from scratch and now owns every bug in all three forever.

The evidence you actually need to gather.

Don't evaluate on vibes or a demo page. For each candidate (including "hand roll"), answer these with evidence, not guesses:
Extensibility: Find the library's own issue tracker or docs for the three weirdest things your product might need (cross column drag select, a custom cell renderer with async validation, nested row expansion). Is there a documented extension point, or do people describe forking?
Accessibility: Does it render a native or an ARIA? Is keyboard navigation and built in and correct today, not "on the roadmap" (see Lesson 9 for what "correct" means here)? Test it, don't take the marketing page's word.
Bundle size: What does it actually add to your shipped bundle, gzipped, for the features you'll use? Full featured grids can be large even when tree shaken, because interlocking features are hard to shake.
Licensing: Read the actual license for the tier of features you plan to use, not the tier in the "getting started" demo. Confirm whether your company's revenue or seat count crosses any threshold.
TCO: Sum, honestly: license/seat cost (if any) + engineering time to integrate and theme it + engineering time to build the escape hatch features it doesn't cover + ongoing time to upgrade it across major versions. Compare that total to the hand rolled or headless total, which is dominated by engineering time instead of license cost.

None of these have a universal right answer. A five person startup building an internal admin tool has a different TCO curve than a company selling a grid heavy product where the grid is the product.

The workflow (copy this).
Write down the requirement surface before opening any library's homepage. List every grid behavior this guide covers that your product actually needs: virtualization at what row count, server driven or client side, which bulk actions, inline editing or read only, pinned columns, export formats, which accessibility bar (internal tool vs public product vs regulated industry). A library homepage will convince you that you need everything it offers; a written requirement list won't.
Classify each requirement as "core" or "someday." Core requirements should exist and work well in your candidate today. Someday requirements just need a plausible extension path, don't pay (in license cost or engineering cost) for someday features today.
Shortlist 2 3 candidates spanning the three postures, even if you're fairly sure which one you want, the comparison is what catches you being wrong. Include "headless + our own virtualizer" and "hand roll" as real candidates, not straw men.
Spike, don't read. Build the actual hard part of your grid, usually inline editing with validation, or cross page selection, or sticky header plus frozen column plus virtualization together, in each shortlisted candidate. Marketing pages never mention the interaction that breaks; you find it by building it.
Score against the evidence checklist above (extensibility, a11y, bundle, licensing, TCO) using what the spike showed you, not the docs' claims.
Decide, and write the decision down with the rejected alternatives and why, this is the artifact below. The team that joins in eighteen months needs to know this wasn't an accident.
If you're building or adopting for more than one team, design the contract now (see below), before a second team copies your first grid by copy pasting the component and diverging.

Produce the artifact.

Two deliverables come out of this lesson, and most teams only write the first one, which is why grids re diverge across an org within a year.

1. A build vs adopt decision record. One page: the requirement surface, the shortlist, what the spikes found, the evidence checklist scores, the decision, and the rejected alternatives with reasons. This is what stops the next engineer from re litigating the choice from scratch, and what stops you from forgetting why you didn't just use AG Grid.

2. An org level grid contract, if more than one screen or team will have a data grid. This is the interface every table in your product should implement, independent of what's underneath it. Think of it as the seam between "how our product's tables behave" and "which library happens to render them", the same seam that let you swap a client side sort for server driven sort in Lesson 5 without touching every screen that uses a table.

Takeaway: the contract is what lets different teams pick different underlying libraries (or none) without the product's tables behaving inconsistently.

The contract should specify, at minimum: the column definition shape (Lesson 2), the state shape for sort/filter/pagination and whether it's URL synced (Lesson 6), the selection model as a query rather than an ID list (Lesson 7), a bulk action interface that handles partial failure the same way everywhere, and the accessibility bar every table must clear (Lesson 9). It should not specify the underlying rendering library, that's the point. A team with a 200 row settings table can hand roll behind the contract; a team with a 500k row reporting grid can adopt AG Grid behind the same contract; your design system only needs to style one shape.

This is also where you write down the escape hatch: what happens when a team's requirement genuinely doesn't fit the contract. A contract that can't be extended becomes the next thing to route around.

Pitfalls.
Choosing based on a demo, not a spike. Every grid library's demo page looks great with 50 rows of sample data and no inline editing. Build your actual hardest interaction before deciding.
Ignoring the license until you're deep in integration. Discovering row grouping is a paid feature after you've architected your reporting screen around it is an expensive way to learn to read a license page in month one.
Treating "headless" as automatically synonymous with "more accessible." Headless gives you the opportunity to build a correct ARIA grid or native table, it doesn't build one for you. Teams that pick headless for control and then skip Lesson 9's work end up with a less accessible grid than a full featured library's default.
No decision record, so the choice gets re litigated by every new hire. Or worse: a second team, unaware of the first team's reasoning, adopts a different library for the same job, and now your product has two grid systems with two sets of bugs and two accessibility postures.
A contract so rigid it can't absorb the next real requirement, forcing every team to bypass it, which quietly recreates the "every team does tables differently" problem the contract existed to prevent.
Overweighting bundle size and underweighting extensibility/a11y because bundle size is the easiest number to put in a spreadsheet. The two hard to measure axes are usually where the real two year cost lives.
Re fighting lessons 1 9 from scratch under "hand rolled" without budgeting the time. Hand rolling a real 100k row grid with bulk actions and inline editing is genuinely most of this guide's content, written as code, maintained forever. That's a legitimate choice, but only if it's made with that cost visible, not assumed away.

Terms used.
Full featured library: A grid package that ships rendering, interaction, and behavior as configuration (e.g., AG Grid, MUI X DataGrid), high functionality out of the box, less control over markup and extension.
Headless library: A package that provides only state/logic (sorting, filtering, selection) with no markup, leaving rendering entirely to you (e.g., TanStack Table).
Hand rolled: Writing the grid's state logic and rendering yourself with no table specific library, possibly still using a general virtualization primitive.
Extensibility: How well a library or architecture accommodates a requirement its authors didn't originally anticipate, without forking or fighting the API.
TCO (total cost of ownership): The sum of license/seat cost, integration engineering time, escape hatch engineering time, and ongoing maintenance/upgrade time across the tool's expected lifetime, not just the sticker price or the initial build estimate.
Grid contract: An org level interface (column defs, state shape, selection model, bulk action interface, a11y bar) that every table implementation honors, decoupling "how our tables behave" from "what library renders them."
Escape hatch: A documented, sanctioned way to extend or bypass a contract or library's default behavior for a genuine edge case, as opposed to an ad hoc fork.

Going deeper.
Read the actual license (not just the pricing page) of any commercial grid library before committing a screen's architecture to a feature tier you haven't paid for.
Look at how TanStack Table's own docs frame the headless boundary, it's a useful reference for where "logic" ends and "your rendering" begins, and it's the same seam your org level contract should draw.
Revisit Lesson 9's accessibility section before scoring any candidate's a11y, "has ARIA attributes" and "is actually keyboard navigable and screen reader correct" are different claims, and only testing catches the gap.
If you're designing the org level contract, revisit Lesson 6 (state as one source of truth, URL synced) and Lesson 7 (selection as a query), the contract's shape should mirror those, since they're the parts most likely to need to be consistent across every team's table.

Check yourself.
Why might a full featured library have lower total cost of ownership than a headless setup, even though headless sounds more "efficient"?
Name the two evaluation axes this lesson argues are more important than bundle size, and explain why they're harder to measure.
What's the difference between a build vs adopt decision record and an org level grid contract, why do you need both, and what breaks if you only write the first one?
A teammate says "headless is safer because it's more accessible by default." What's wrong with that claim?
Your reporting team wants row grouping and your settings page team wants a 40 row read only table. Should they use the same underlying grid library? What should they share regardless?

Answers
TCO is license cost + integration engineering + escape hatch engineering + maintenance, summed. A full featured library with low license cost that covers 90% of requirements out of the box can beat a headless setup where the team pays full engineering cost to hand build pinning, sticky headers, and an ARIA grid from scratch, and then owns every bug in all three indefinitely.
Extensibility (can it absorb a requirement its authors didn't anticipate) and who owns the accessibility tree (do you inherit a compliant grid or do you inherit, and have to fix, the library's a11y bugs). Both are hard to measure because you can't see them from a demo; you only find out by spiking the hardest interaction or by testing with a screen reader, versus bundle size which is just a number you can read off a build report.
The decision record captures why you chose what you chose for one grid, so it doesn't get re litigated. The org level contract defines the shape every table across teams must honor regardless of what renders it, so multiple teams don't independently diverge into inconsistent grid systems. Writing only the decision record means the next team building a table has no shared contract to build against and may pick a different library and different behaviors for the same kind of job.
Headless gives you the opportunity to build a correct ARIA grid or use semantic markup, it doesn't do it for you. A team that picks headless for control and skips the accessibility work (Lesson 9) can end up less accessible than a full featured library's accessible by default markup.
Not necessarily the same library, they can implement different underlying tech (e.g., hand rolled for the 40 row table, a full featured or headless grid for the grouping heavy reporting grid) as long as both honor the same org level contract: column definition shape, state shape, selection model, bulk action interface, and accessibility bar. The contract is what they must share; the implementation underneath it doesn't have to match.

TL;DR.
Three postures, full featured, headless, hand rolled, trade control for velocity in opposite directions; there's no universally correct pick, only a correct pick for your requirement surface.
Write your requirement surface (core vs someday) before looking at any library's homepage, or the homepage will convince you that you need everything it sells.
Spike the hardest real interaction (inline editing, cross page selection, sticky+frozen+virtualized together) in each shortlisted candidate, never decide from a demo page.
Score on extensibility and who owns the a11y tree first; bundle size and license cost are real but easier to measure and easier to overweight.
Read the actual license for the feature tier you'll use, not the tier shown in the "getting started" demo.
Hand rolling a real 100k row grid re derives most of Lessons 1 9 as code you maintain forever, a legitimate choice only if that cost is made visible up front.
Produce two artifacts: a decision record (why this library, what was rejected and why) and, if more than one team has tables, an org level grid contract (column defs, state shape, selection as query, bulk action interface, a11y bar) that decouples product table behavior from whichever library renders it.
Headless is not automatically more accessible, it's an opportunity you still have to build out.
A contract needs a documented escape hatch, or teams will route around it and recreate the fragmentation it was meant to prevent.


Part 15. Debug.

Tables and Data Grids: Debugging at Staff Level.
How a data grid actually breaks in production, and the ordered moves a staff engineer makes to corner jank, stale data, phantom selections, and the accessibility tree that quietly lies.

A data grid is a composed system: rendering, async data flow, durable state, a selection model, inline editing, and an accessibility layer all stacked on top of each other, each depending on the ones below. That layering is exactly why grid bugs are hard, a symptom at the top (the wrong rows got deleted) can originate three layers down (the selection model, not the delete). Debugging a grid well means resisting the top layer explanation and walking down the stack in a disciplined order. This playbook is that order, plus the specific traps this domain sets for people who guess.

How this layer fails.

The characteristic failure modes of a data grid are not generic frontend bugs; they're specific to the pressures of scale, asynchrony, and cross page state. Learn the taxonomy so you can pattern match a symptom to a rung.
Rendering scale failures. Jank, freezes, and memory bloat that appear only at high row counts. The root is almost always the DOM ceiling (rung 4): either virtualization was never added, or it's fake (rows hidden with CSS but still mounted, paying full layout cost), or it broke, overscan leaking nodes, rows mounting without unmounting, variable height measurement thrashing.
Re render storms. Typing in a filter box feels like wading through mud even at a few thousand rows. The source is the memoized derived pipeline (rung 3) losing its memoization, a comparator or accessor producing fresh object identities every render, so the whole grid reconciles on every keystroke. This is script bound, not layout bound, and the two are constantly confused.
Async data races. Stale rows under a fresh header. You sort or filter quickly, an earlier request returns after a later one, and the slow earlier result overwrites the fast later one (rung 5). Or debounce is missing and the server is being hammered, or the client shows data for one query while the request encoded another.
State durability failures. A shared or bookmarked view doesn't come back; reload lands somewhere else; the back button does nothing or spams history (rung 6). The root is conflating the three state layers, ephemeral UI state, URL state, and cached server state, or serializing the shareable slice incorrectly.
Phantom selection and blast radius failures. "Select all" selects only the rows the user scrolled past; a bulk action reports success while silently skipping 100 rejected rows; a destructive action confirms against the on screen count instead of the true count (rung 7). The root is modeling selection as a list of loaded IDs instead of as a query (filter + include/exclude).
Edit reconciliation failures. An inline edit appears to save, then reverts; dirty state lingers after a successful save; two users' edits clobber each other (rung 8). The root is confusion about where edited state lives and how it reconciles with cached server rows and concurrent editors.
Accessibility tree desync. The grid works with a mouse and is unusable by keyboard or screen reader; the screen reader announces "row 30 of 30" when there are 100,000; sort direction isn't announced (rung 9). The root is that virtualization lies to the a11y tree exactly as it lies to the DOM, and nobody reconciled it.

The triage sequence, the first fifteen minutes.

Order matters because each step either localizes the fault or rules out a whole layer, cheapest and most common first.
Reproduce at real scale before anything else. Load the seeded 100k row dataset, not the demo's fifty. Half of all grid bugs simply do not exist below the DOM ceiling, and you will waste an hour "reproducing" on data that can't trigger the bug. If it only appears at scale, that itself is your first clue, the failure is scale driven (rungs 4 or 5), not a logic bug you'd see at any size.
Classify the symptom into one of the taxonomy buckets. Is it slow, wrong data, lost state, wrong selection, or inaccessible? This one decision routes you to a completely different instrument and a different rung. Staff engineers spend the first two minutes classifying precisely because the wrong classification sends you debugging the wrong layer.
For "slow": split layout bound from script bound immediately. Record a scroll in the Performance panel with CPU throttling on. Long frames dominated by Layout/Recalculate Style becomes virtualization problem; long frames dominated by Scripting becomes re render problem. This single fork decides everything downstream, and it's a thirty second measurement. Never guess it.
For "wrong data": read the actual wire traffic. Network panel. Look for the missing debounce pile up and the out of order response where an earlier request wins. Confirm the request encodes the sort/filter the UI claims. This catches the async race before you go spelunking in render logic.
For "lost state": diff the URL against the screen. Does the query string encode the on screen view? Reload, fresh tab, back/forward. The mismatch tells you serialization vs hydration.
For "wrong selection": stop looking at the UI and reason about the model. Is selection stored as loaded IDs or as a query? Almost every phantom selection bug is answered by that one question, before any tool.

The through line: classify, then measure, then localize, never patch the top layer symptom first. The delete didn't delete wrong rows; the selection model handed it the wrong query.

Localizing the fault, cutting the search space in half.

A grid has enough moving parts that bisection beats staring. The domain specific cuts:
Bisect by row count. Binary search the dataset size until the bug appears. Does it start at 1k rows (re render/memoization ceiling), or only near 100k (DOM/virtualization ceiling, or a payload/server paging limit)? The threshold is the diagnosis, it names the rung.
Bisect the render pipeline by freezing inputs. Suspect the memoized sort/filter chain? Hard code the filter to a constant and see if the jank vanishes. If it does, the bug is in the derived pipeline recomputing; if it persists, it's downstream in rendering or virtualization. You've halved the stack in one edit.
Bisect client vs server for data bugs. Take the exact serialized request from the Network panel and replay it directly against the endpoint (curl/Postman/an API client). Correct response from the server becomes the bug is in the client's request building or response reconciliation. Wrong response becomes it's server side sort/filter/paging, and you've moved the whole investigation off the frontend.
Bisect virtualization by turning it off. If a bug (a11y counts wrong, sticky header detaching, find in page failing, focus lost) might be a windowing side effect, disable virtualization and render everything (on a small dataset so the browser survives). If the bug disappears, virtualization is implicated, you're paying down exactly the breakages rung 4 warns windowing causes.
Bisect selection by page. For a cross page selection bug, test with select all on a single loaded page (a concrete known list) versus select all matching filter (a query the server resolves). If single page works and match filter doesn't, the bug is in the query model, not the selection UI.
Bisect state layers. For a state bug, change one layer at a time: does an ephemeral change (open a menu) wrongly hit the URL? Does a URL change fail to invalidate the cached server rows? Isolating which of the three layers leaked pins the bug.

The hard bugs.

The nightmares of this domain, the ones that survive a casual look and burn a day.
The out of order response race (a heisenbug). Fast typing in the filter, or rapid sort toggling, and occasionally the grid shows results for a query the user already moved past, because a slow earlier request landed after a fast later one. It's a heisenbug: it vanishes on a fast dev network and reappears in prod. How you corner it: stop trying to catch it live. Throttle the network to a slow profile in DevTools and preserve the log, then hammer the input, now the race is deterministic. The fix is request versioning or cancellation: tag each request, and when a response arrives, drop it unless it matches the latest issued request. Then lock it with an E2E test that artificially delays the first response.
Fake virtualization (the prod only performance cliff). The grid is smooth in every demo and unusable for the one customer with 80k rows. Someone "virtualized" by rendering all rows and hiding the off screen ones with CSS, or the overscan grows unbounded, so layout cost still scales with the full dataset. How you corner it: watch the mounted tr count in Elements while scrolling a huge dataset. If it climbs past a bounded window, the virtualization is a lie. The Performance panel's Layout dominated long frames corroborate it. The measurement is ten seconds; the trap is trusting the demo.
The stable key selection/edit corruption. Selection checkboxes attach to the wrong rows after a sort or filter; an inline edit lands on a different record than the one clicked; row animations glitch on reorder. The cause is using the array index as the row key (rung 2), so identity shifts the instant rows reorder. How you corner it: it reproduces reliably only after a sort/filter/reorder, never on first load, that timing is the fingerprint. Grep for index as key, replace with the real stable id, done. Cheap fix, but invisible until you know the fingerprint.
The phantom select all blast radius. User filters to 40,000 matches, clicks select all, runs a destructive bulk action, and either only the 50 loaded rows are affected (under kill) or the confirmation said "50 rows" while the server acted on 40,000 (over kill). How you corner it: the bug is in the model, not the click. Assert that selection is filter + include/exclude sets, that the count shown is the server resolved true count, and that destructive confirms bind to that true count, never to visibleRows.length. Reproduce with an E2E test that selects all matching across unloaded pages and asserts the action's reported count equals the server truth. This is the bug most worth preventing, because it's the one that deletes real customer data.
Inline edit that reverts (the reconciliation ghost). An edit saves, the cell shows the new value, then a background refetch or a stale while revalidate cache repaint silently reverts it to the old server value. How you corner it: the tell is that the revert is delayed, it follows a refetch, not the save. The bug is that edited state and cached server state are two sources of truth that never reconciled; the optimistic edit isn't merged into (or invalidated against) the cache, so the next cache paint wins. Trace where the edited value lives versus where the displayed value is read from, the fix is making the save reconcile the cache, not just the cell.

False trails.

Symptoms in this domain that reliably send people at the wrong cause:
"Scrolling is janky, so the rows are too heavy." People start optimizing cell renderers when the Performance panel shows the cost is Layout from un virtualized nodes, not scripting in the cells. Measure the fork (layout vs script) before touching cell code, the heavy cell theory is usually wrong.
"Data is stale, so the cache is broken." The instinct is to blame stale while revalidate. Far more often it's the out of order response race (a slow earlier request overwrote a later one), a data flow bug, not a cache bug. Check the Network panel's response ordering before you touch cache invalidation.
"Select all is wrong, so the checkbox logic is buggy." People debug the selection UI when the fault is the model: selection stored as loaded IDs can never represent "all 40k matching." The checkboxes are fine; the abstraction is wrong.
"The screen reader count is wrong, so the ARIA attributes are missing." They add more ARIA when the real issue is that virtualization only mounted 30 rows and the a11y tree faithfully reports what's mounted. The attributes may be present and correct, the counts need to be sourced from the total, not the DOM. It's a virtualization desync bug wearing an accessibility costume.
"It's slow, so we need a faster grid library." The expensive false trail. Swapping libraries is proposed before anyone has profiled; the actual cause is a missing memo or fake virtualization that the new library will reproduce. Diagnose before you re platform.
"It only breaks in prod, so it's an environment/infra problem." Prod only grid bugs are usually scale and latency differences (real data volume, real network), not infra. Reproduce with a seeded large dataset and a throttled network locally before you go blaming the environment.

When to stop debugging.

A staff engineer knows that root causing and stabilizing are different jobs, and that during an active incident the second comes first.

Mitigate first triggers. If the bug is destroying or corrupting data, a bulk action hitting the wrong rows, edits clobbering each other, a delete with the wrong blast radius, stop root causing and cut off the harm now: disable the bulk action, feature flag off inline editing, or roll back the release. A data corruption bug that stays live while you investigate compounds every minute. Likewise, if a performance regression is making the grid unusable for a segment of customers, roll back to the last good build first and diagnose from the safety of a working prod.

Rollback vs forward fix. Roll back when the bug arrived with a recent deploy and the previous version was healthy, reverting is faster and safer than a hot forward fix you haven't had time to reason through. Forward fix only when rollback would lose something essential (a migration, other shipped work) and the fix is small and well understood. When in doubt at scale, roll back; the grid being correct but behind beats fast but wrong.

Preserve evidence while you stabilize. The discipline that separates staff level incident response: before you roll back or flip the flag, capture what you'll need to root cause afterward, because rolling back destroys the reproduction. Save the Performance recording and the Network HAR from the broken state. Screenshot the wrong selected count and the confirmation dialog. Copy the exact URL (its serialized state is the reproduction) and the logged server request/selection query the bad action ran against. Note the row count and dataset that triggered it. Then mitigate. You want to walk into the post incident investigation holding the crime scene, not a memory of it, which is exactly why you logged the request contract and serialized state to the URL before the incident.

Then, and only then, root cause. With prod stable and evidence in hand, reproduce against the seeded large dataset, walk the triage sequence, and fix the layer, not the symptom. Close the loop with a regression test (usually E2E, at real scale) so the same nightmare can't return unseen.

See also.
Tools, the instrument panel this playbook drives.
Concepts ladder, the ten rungs whose failure modes appear here.
Sibling guides: Web Performance URL as State Optimistic UI and Undo Accessibility


Part 16. Tools.

Tables and Data Grids: Tools.
The staff engineer's instrument panel for a data grid, the small set of instruments that turn "the table feels slow" and "select all did the wrong thing" from opinions into measurements.

A data grid fails in a very particular way: it looks fine in the demo with fifty rows and falls over the moment real data, real users, and real network latency arrive. The instruments below exist to catch that gap before your users do. None of them is exotic, they ship in your browser, your test runner, and your framework devtools. What separates a staff engineer is knowing which instrument answers which question, and having them wired up before the incident, not scrambling to add logging while the on call channel fills up.

This domain has three axes that each need their own instrument: rendering (does the DOM stay small and the frame budget intact under 100k rows?), data flow (is the client sending the right server request, and reconciling responses without races?), and correctness of the model (does selection as a query, URL state, and inline edit dirty state actually hold?). A tool that's great on one axis is blind on the others, the Performance panel will never tell you your select all query is wrong, and a network log will never tell you why scroll drops to 12fps.

The toolbox at a glance.

Core tools, deeply.

Chrome DevTools, the Performance panel.

What it is. A flight recorder for a slice of time in the page: it captures the main thread frame by frame and shows you, per frame, how the 16.7ms budget (for 60fps) was spent, scripting, style recalculation, layout (reflow), paint, and compositing.

How a staff engineer actually uses it. Not by staring at the flame chart hoping for insight. You record a specific interaction, grab the scrollbar and drag through a 100k row grid for three seconds, then you look for two things. First, the frame rate track: are frames dropping, and do the long frames cluster during scroll or during data load? Second, you find one long frame and expand it. In a virtualization bug, you'll see enormous Layout and Recalculate Style bars that scale with total row count, the tell that the browser is reflowing nodes that shouldn't exist. In a re render bug, the time is in Scripting (your framework reconciling), and the fix lives in memoization, not the DOM. That fork, layout bound vs script bound, is the single most useful read this tool gives you, because it points at two completely different rungs (windowing vs the memoized derived pipeline).

One power move. Enable CPU throttling (4x or 6x slowdown) before you record. Your dev machine hides jank that a mid range laptop or a warehouse floor tablet will feel hard. Staff engineers profile on a deliberately handicapped machine so the frame budget they're protecting is the user's budget, not their workstation's.

Its blind spot. It measures time, not correctness. A grid can hit a flawless 60fps while showing stale rows, a wrong selected count, or a filtered view the URL can't reproduce. Performance is silent on every bug that isn't slowness.

DevTools Elements, the node count.

What it is. The live DOM tree. The instrument here is embarrassingly simple: count the rows actually mounted.

How a staff engineer actually uses it. After wiring virtualization (rung 4), you scroll to the middle of a 100k row grid and check the count of rendered tr elements. It should be roughly visible rows + overscan, a few dozen, and it should stay flat as you scroll. If it climbs toward 100,000, your "virtualization" is a lie: you may be rendering everything and merely hiding off screen rows with CSS, which pays the full layout cost and defeats the entire point. This is a ten second check that catches a class of bug the Performance panel only hints at.

One power move. Watch the node count while scrolling. In a correct window it holds steady as content swaps; a slow leak upward means rows are being mounted but never unmounted, an overscan or recycling bug that will degrade the longer the user stays on the page.

Its blind spot. A bounded node count proves the DOM is small; it says nothing about whether the right rows are shown, whether their keys are stable, or whether the accessibility tree knows there are 100k rows behind the 30 mounted ones.

React DevTools Profiler (or your framework's equivalent).

What it is. A component level profiler that records which components rendered during an interaction, how long each took, and, crucially, why each rendered (props changed, state changed, parent rendered).

How a staff engineer actually uses it. The classic table pathology is: user types one character in the filter box, and the entire grid, every mounted row, every cell, re renders, because the sort/filter pipeline recomputes and hands down fresh object identities. You record the keystroke, then read the "why did this render" data. If rows re render on a keystroke that shouldn't touch them, your memoization boundary is in the wrong place or your comparator is producing new references every time. This tool turns "typing feels laggy" (rung 3's ceiling symptom) into a precise pointer at the exact component and the exact prop that broke memoization.

One power move. Use it to validate memoization after you add it, not just to find the problem. Record the same keystroke before and after: the "after" trace should show the untouched rows greyed out (did not render). If they still render, your useMemo/memo boundary isn't catching, verify, don't assume.

Its blind spot. It sees your component tree, not the network or the DOM's absolute node count. A grid that re renders efficiently can still be janky because of layout thrash, and can still be wrong because of a bad server request.

DevTools, Network panel.

What it is. The log of every request the grid makes, with timing, order, payload, and response.

How a staff engineer actually uses it. Server driven grids (rung 5) live or die on the request contract and on asynchrony. You watch the Network panel while you type in a filter and while you change sort rapidly. Two failure signatures jump out. First, no debounce: every keystroke fires a request, you'll see a stack of near identical queries, most of them wasted. Second, out of order responses: you change sort A becomes B becomes C fast, and the panel shows request A returning last; if the grid then displays A's rows under sort C's header, you've confirmed the stale response race the lesson warns about. Reading the actual serialized sort/filter spec in the request also catches the quiet bug where the UI shows one thing and sends another.

One power move. Throttle the network to a slow profile and keep "preserve log" on, then hammer the filter. Slow, preserved responses make the out of order race reproducible on demand instead of once in fifty times in prod, you've turned a heisenbug into a stable repro.

Its blind spot. It shows what crossed the wire; it can't tell you whether your reconciliation logic ignored the stale one correctly, or whether the cached server state layer (rung 6) served the right entry. Seeing the requests is necessary but not sufficient, you still confirm the render.

The URL bar and browser history.

What it is. For a grid built to rung 6, the URL query string is the table's shareable state, the least glamorous but most load bearing instrument for state bugs.

How a staff engineer actually uses it. You treat the URL as an assertion. Apply a sort, three filters, page 4, page size 50, then read the query string: is every non default piece there, typed correctly, and are defaults omitted so the URL stays clean? Then run the three part durability check that no other tool performs: (1) reload, does the exact view come back? (2) copy the URL into a fresh tab, does a coworker get the same view? (3) hit back/forward, does history restore prior views without spamming a new entry per keystroke? Each failure points at a distinct layer of the ephemeral/URL/cached state model.

One power move. Diff the URL against the on screen state after every interaction during testing. The moment they disagree, the grid shows a filter the URL doesn't encode, or vice versa, you've found the exact interaction where state and its serialization forked, which is far cheaper than reverse engineering it from a "share didn't work" report.

Its blind spot. The URL only holds the shareable slice. It deliberately says nothing about ephemeral UI state (open menus, hover) or cached server rows, and conflating those three layers is itself the bug, so don't expect the URL to reflect state that was never meant to live there.

Accessibility inspector, axe, and a real screen reader.

What it is. Three complementary lenses: the browser's a11y inspector shows the accessibility tree (roles, names, states); axe (an automated auditor) flags rule violations; and an actual screen reader (VoiceOver, NVDA, JAWS) is the ground truth no automated tool replaces.

How a staff engineer actually uses it. The unique hazard of this domain is that virtualization lies to the accessibility tree exactly as it lies to the DOM, only 30 rows are mounted, so a screen reader can announce "row 30 of 30" when the truth is 100,000. You use the inspector to confirm the grid exposes honest row/column counts despite windowing, that reflects the real sort direction, and that roving focus keeps exactly one cell as the tab stop. Then you actually turn on a screen reader and drive the grid by keyboard, because axe can prove the attributes exist but only a real screen reader proves the experience is coherent.

One power move. Test keyboard navigation and screen reader output at a large row count with virtualization on, not on the fifty row demo. The bug you're hunting, windowing desyncing the a11y tree from reality, only appears when there are far more rows than mounted nodes.

Its blind spot. Automated auditors (axe) check rules, not comprehension: they'll pass a grid that is technically labeled but practically unusable. And none of these tools measures performance or data correctness, an accessible grid can still be slow and still be wrong.

Playwright (or your E2E runner).

What it is. A real browser automation harness that drives the grid the way a user would, click, type, scroll, keyboard, and asserts on what actually renders.

How a staff engineer actually uses it. Grid behavior is too stateful and cross cutting for unit tests alone to protect. You lock the dangerous, easy to regress flows in E2E: select all matching filter then bulk action reports the true count; deep pagination doesn't drop or duplicate rows; inline edit becomes server rejects becomes optimistic value rolls back and dirty state clears; keyboard cell navigation commits on Enter and cancels on Escape. These are the behaviors that quietly break during an unrelated refactor, and a human will never re test all of them by hand.

One power move. Seed a large, deterministic dataset for the E2E run so the test exercises virtualization and server paging under realistic volume, and assert against selected count and server truth rather than against which rows happen to be on screen. A test that only checks visible rows will pass while the cross page selection model is broken, the exact bug you most need caught.

Its blind spot. E2E proves behavior, not performance headroom or accessibility depth, and it's slow and flaky if overused. It tells you that something broke, rarely why, you'll still return to the Performance panel or the Profiler to localize the cause.

Choosing under pressure.

When something's wrong and people are watching, pick the instrument that matches the symptom, not the one you're most comfortable with.
"The grid is slow / janky when I scroll." Performance panel first, with CPU throttling on. Read the long frame: Layout/Style bound becomes virtualization problem (then confirm with the Elements node count); Scripting bound becomes re render problem (then confirm with the framework Profiler). Do not touch code until you know which fork you're on, the two fixes live in different rungs.
"The wrong data / stale data shows after I sort or filter." Network panel first. Check for missing debounce (a pile of requests) and out of order responses (an earlier request returning last and winning). This is almost always the stale response race from rung 5, not a rendering bug.
"My shared/bookmarked view didn't come back." The URL bar first. Compare the query string to the on screen state; run reload / fresh tab / back forward. The fork is between serialization (state isn't going into the URL correctly) and hydration (URL isn't rebuilding state on load).
"Select all did the wrong thing / bulk action hit the wrong rows." Not a rendering tool at all, reason about the model first (selection as filter + include/exclude), then reach for Playwright to reproduce it against the true count across unloaded pages. The Performance panel and DOM inspector are useless here; this is a correctness bug, and only a test that asserts on server truth count will pin it.

Setup that pays rent.

The staff move is that the incident is not the time to start measuring. Instrument the grid before you need it:
Keep a seeded large dataset on tap. A generator that produces 100k+ realistic rows on demand, wired into dev and E2E. Every performance claim you make on the fifty row demo is worthless; the wall only appears at scale, so make scale one command away. This is the single highest leverage thing to set up early.
Bake performance budgets into the pipeline. Decide the numbers that must hold at 100k rows, bounded mounted node count, a frame budget target during scroll, a first paint target, and assert them in CI (Lighthouse for page level, an E2E timing/node count assertion for the grid specifically) so a regression fails a build instead of a user's afternoon. Rung 10 calls these budgets; wire them in before rung 4's work can rot.
Make table state legible by construction. If state is serialized to the URL from day one (rung 6), you get a free reproduction mechanism for every future bug: the reporter pastes the URL and you're looking at their exact view. A grid whose state lives only in memory forces you to reconstruct every bug from a vague description.
Add accessibility checks to CI early, and keep a screen reader installed. Running axe in the E2E suite catches attribute level regressions the moment they land, far cheaper than an accessibility audit finding them a quarter later. And keep a real screen reader one shortcut away, because the virtualization lies to the a11y tree bug is invisible to every automated check.
Log the server request contract. In server driven mode, log the serialized sort/filter/page spec the client sends and the selection query a bulk action resolves against. When "select all deleted too much" arrives, you want the exact query it ran in a log line, not a reconstruction from memory. The bulk action blast radius is precisely the thing you cannot afford to guess about after the fact.

See also.
Concepts ladder, the ten rungs these tools serve.
Debugging at Staff Level, the playbook that turns these instruments into a diagnosis.
Dictionary, precise definitions of windowing, selection as query, and the state layers.
Sibling guides: Web Performance URL as State Accessibility TanStack


Part 17. Dictionary.

Tables & Data Grids, Dictionary.

accessor, A function or key path that pulls a cell's raw value out of a row object for a given column, independent of how that value is displayed. Separating the accessor from the renderer lets you sort/filter on the raw value while showing something else.

aria activedescendant, An ARIA attribute on a container (the grid) that names the ID of the currently "focused" child cell without actually moving DOM focus there. Used with roving tabindex style patterns to let screen readers announce the active cell while keyboard focus stays on the grid wrapper.

ARIA grid role, The (or treegrid) pattern that tells assistive tech a table like structure supports 2D keyboard navigation and interaction, not just static reading. It requires matching row, gridcell/columnheader roles and correct focus management to actually behave like a grid for screen reader users.

aria rowcount, An ARIA attribute declaring the total number of rows in a dataset, including ones not currently rendered (e.g., in a virtualized or paginated grid). Lets assistive tech announce "row 12 of 100,000" even though only a handful of rows exist in the DOM.

aria sort, An ARIA attribute on a column header indicating its current sort direction (ascending, descending, or none), so screen reader users get the same sort state cue that sighted users get from a visual arrow icon.

blast radius, The scope of what a bulk action or optimistic update can affect if it goes wrong, how many rows, records, or downstream systems are touched by a single click. A core risk question for select all across pages and bulk actions: "if this fails halfway, what's damaged?"

bulk action, An operation (delete, tag, export, status change) applied to a set of selected rows in one request rather than one at a time. Requires deciding how selection is represented on the wire (see selection as a query) and how partial failure is handled.

bundle size, The amount of JavaScript a table/grid library adds to your shipped bundle. A recurring tradeoff axis in build vs adopt: full featured grids can add hundreds of KB, while headless libraries add much less because you supply the UI.

build vs adopt, The decision of whether to hand build table/grid behavior (virtualization, sorting, selection, etc.) or adopt an existing library (headless or full featured). Driven by how much of the behavior matrix you actually need versus the cost of a dependency.

caption, The HTML element that gives a table an accessible, visible or programmatic name/description, read by screen readers before the table content. Distinct from a heading above the table, a caption is semantically bound to that specific.

cell keyboard navigation, Arrow key (and often Tab/Enter/Escape) movement between cells within a grid, mimicking spreadsheet behavior. Requires the grid to manage which cell has logical focus, since native HTML tables don't support this out of the box.

cell renderer, A function or component that decides how a column's value is drawn in a specific cell, plain text, a badge, a button, an editable input, etc. Separate from the accessor, which only fetches the raw value.

client side pagination, Splitting an already fully loaded dataset into pages entirely in the browser, with no additional network requests per page. Only viable once the full dataset is small enough to load and hold in memory; the moment row counts get large, this gives way to server driven pagination or virtualization.

column definition, A configuration object per column describing its key/accessor, header label, renderer, width, sortability, and other behavior. The declarative backbone most table implementations (headless or full featured) are built around.

column pinning, Locking specific columns (usually leading or trailing, e.g. an ID or actions column) so they stay visible while other columns scroll horizontally. Generalization of frozen columns to "any column, either edge."

column reordering, Letting users drag column headers to change display order, independent of the underlying data or column definition order. Requires persisting the chosen order as UI/user state.

column resizing, Letting users drag a column's edge to change its width, typically persisted as UI state (and sometimes synced to the URL or a saved view).

cursor pagination, A pagination scheme where the server returns an opaque cursor (token) pointing to "the next page starts after this," instead of a numeric offset. More resilient than offset pagination to rows being inserted/deleted between requests, and typically implemented as a form of keyset pagination.

debounce, Delaying an action (like firing a filter/search request) until a burst of rapid input (typing) has paused for a set interval, so you don't fire a request per keystroke. A standard mitigation for expensive server driven filter/search requests.

deep linking, Encoding enough state (page, sort, filters, selection) in the URL that a specific view of the table can be reached directly by navigating to that URL, bookmarked, or shared. Depends on URL query state.

derived state, Values computed from other state (e.g., a filtered/sorted row list computed from raw rows + filter + sort config) rather than stored independently. Storing derived state directly risks it going stale/out of sync with its sources; recomputing it (often memoized) is usually safer.

dirty state, A flag or diff indicating a row or cell has been edited but not yet saved, distinguishing "changed locally" from "confirmed saved to server." Drives UI cues (unsaved indicators) and what an optimistic update needs to roll back if the save fails.

display formatting, Transforming a raw accessor value into a human readable string for rendering (currency formatting, date formatting, truncation) without changing the underlying data used for sorting/filtering/editing.

edit mode, The state a cell or row enters when the user begins editing it, typically swapping a static renderer for an input control. Distinct from dirty state, which tracks whether the edited value differs from the saved one.

empty state, The UI shown when a table legitimately has zero rows to display (a new account, an empty category) as opposed to still loading or having filtered everything out. Should read differently from a filtered empty state so users know whether to wait, adjust filters, or that there's genuinely nothing here.

error state, The UI shown when a request to fetch or mutate table data fails, distinct from an empty or loading state. Should give the user a way to retry or otherwise recover, not just a dead end.

filter predicate, A function or condition that decides whether a given row matches the active filter criteria, used either client side (filtering an in memory array) or as the logic mirrored server side in a request contract.

filtered empty state, The specific empty state that occurs when filters/search have excluded every row from an otherwise non empty dataset. Should be distinguished from a true empty state, usually with a way to clear filters.

find in page breakage, The problem where a browser's native Ctrl+F / Cmd+F search can't find text in rows that virtualization has removed from the DOM, because those rows simply don't exist as elements yet. A known, generally accepted tradeoff of virtualization rather than something most implementations fully solve.

fixed vs variable row height, Whether every row in a table renders at the same pixel height (fixed) or rows can differ in height based on content (variable). Fixed height rows make virtualization math trivial (position = index no height); variable height rows require row height measurement and more complex offset tracking.

frozen columns, Columns fixed in place (typically the leftmost) so they remain visible while the rest of the table scrolls horizontally, commonly used to keep an identifying column (name, ID) always in view. A common special case of column pinning.

full featured data grid, A comprehensive, pre built grid component (e.g. AG Grid, MUI X Data Grid) that ships virtualization, sorting, filtering, selection, editing, and UI out of the box, in exchange for a larger bundle, licensing considerations, and less control over markup/behavior than a headless library.

header renderer, A function or component controlling how a column's header cell is drawn, label text, sort indicator, filter control, resize handle, separate from how its body cells render.

include/exclude set, A way of representing selection state as either "these specific row IDs are selected" (include set) or "all rows are selected except these IDs" (exclude set). Necessary for select all across pages, where you can't literally enumerate every ID of a dataset that isn't fully loaded.

inline editing, Editing a cell's or row's value directly within the table UI, without navigating to a separate form/page. Involves edit mode, dirty state, and typically an optimistic update on save.

jank, Visible stuttering or dropped frames during scrolling or interaction, caused by the browser doing too much work (layout, paint, JS) per frame. The core symptom virtualization exists to prevent when rendering large row counts.

keyset pagination, A pagination technique where "the next page" is defined by a WHERE clause on the last seen row's sort key(s) (e.g. ) rather than a numeric offset. The typical underlying implementation of cursor pagination; avoids the performance cliff of large OFFSET values and is stable under concurrent inserts/deletes.

licensing, The legal terms under which a table/grid library can be used, free/MIT, freemium with paid tiers for certain features, or fully commercial per seat pricing. A concrete build vs adopt and total cost of ownership factor, since some full featured grids gate features like Excel export or row grouping behind a paid license.

memoization, Caching the result of an expensive computation (like a filtered/sorted row list, or a rendered row) so it's only recomputed when its inputs actually change, instead of on every render. Used heavily to keep derived state and row rendering cheap in large tables.

multi column sort, Sorting rows by more than one column at once, with a defined priority (e.g. sort by status, then by date within each status). Requires the sort configuration to be an ordered list of column, direction pairs rather than a single value.

offset pagination, A pagination scheme where the client requests a page by numeric offset and limit (e.g. "rows 200 220"), the simplest scheme to implement but prone to skipped/duplicated rows if data changes between requests and to slow queries at very large offsets. Contrasted with cursor/keyset pagination.

optimistic update, Updating the UI to reflect an edit or action immediately, before the server confirms it, on the assumption it will usually succeed. Requires a rollback plan for when it doesn't.

overscan, Rendering a small number of extra rows just outside the visible viewport in a virtualized list, so that fast scrolling doesn't reveal blank gaps before new rows can render. A tunable buffer that trades a bit of extra rendering work for smoother scroll perception.

page size, The number of rows requested/shown per page, a parameter in the request contract for server driven pagination. Affects both perceived performance and how "total count" reads to the user.

partial failure, The outcome where a bulk action succeeds for some rows and fails for others in the same request, requiring the UI to report exactly which rows failed and why rather than a single success/fail verdict.

race condition, A bug where the timing of overlapping async operations (e.g. two in flight filter requests) determines the outcome unpredictably, such as an older, slower request's response overwriting a newer one's. The reason request cancellation and stale response handling matter for interactive server driven UIs.

reflow, The browser recalculating layout (element positions/sizes) after a DOM or style change. Expensive at scale; a major reason virtualization tries to minimize DOM node churn during scrolling, since inserting/removing many rows can trigger repeated reflows.

request cancellation, Aborting an in flight network request (e.g. via AbortController) when it's superseded by a newer one, such as the user typing another filter character before the previous request returned. A primary defense against race conditions and stale responses.

row height measurement, Determining the actual rendered height of each row when heights vary (variable row height), typically by rendering rows offscreen or measuring after mount, so a virtualized list can compute accurate scroll offsets and positions.

row key, A stable, unique identifier for each row (usually an ID field) used to track identity across re renders, sorts, filters, and selection, critical for correct React/Vue style keyed rendering, virtualization, and for making the include/exclude set meaningful.

row selection, Tracking which row(s) a user has checked/highlighted, as distinct from which rows are currently loaded or visible. The foundation bulk actions and selection as a query are built on.

roving tabindex, A keyboard navigation pattern where only one interactive element in a group has at a time (the "current" one), and all others have, so Tab moves focus into/out of the group in one step while arrow keys move the roving focus within it. The standard technique underlying cell keyboard navigation.

saved views, A named, persisted snapshot of table configuration, filters, sort, visible columns, page, that a user can save and return to later, going beyond ephemeral URL query state into stored preferences.

scope attribute, The or HTML attribute on a that tells assistive tech whether that header describes a column or a row, enabling correct cell to header association for screen readers.

scroll container, The DOM element whose overflow is scrollable and which owns the scroll position a virtualized list listens to, in order to calculate which rows are currently in view.

selection as a query, Representing "what's selected" not as a literal list of row IDs but as the filter/sort criteria that produced them plus an include/exclude set of exceptions, necessary once selection can span more rows than are ever loaded into the client (see select all across pages).

select all across pages, A "select all" action that logically selects every row matching the current filters across the entire dataset, not just the rows on the currently loaded page. Cannot be implemented as a literal ID list when the full dataset isn't loaded; requires selection as a query.

semantic table markup, Using the actual HTML table elements (, ) rather than generic s styled to look like a table, so browsers and assistive tech get the built in structural and accessibility semantics for free. Tension exists with virtualization and complex grids, which often can't use real table markup and must reconstruct the semantics via ARIA grid role instead.

server driven data, A table whose rows, sorting, filtering, and pagination are computed by the server (typically the database) and fetched on demand, rather than loaded once and manipulated entirely client side. Necessary once a dataset is too large to ship to the client wholesale.

server side export, Generating an export file (CSV, Excel) on the server from the full dataset matching current filters, rather than exporting only the rows currently loaded in the browser. Necessary once the dataset is larger than what's been fetched client side.

server state cache, A client side cache (e.g. React Query, SWR) of data that actually lives on the server, with its own invalidation/refetch rules, distinguished from plain UI state because the client's copy can go stale independent of user action. See UI vs URL vs server state.

skeleton state, A loading placeholder that mimics the shape of the table (gray bars where rows/cells will appear) shown while data is being fetched, reducing perceived load time compared to a blank screen or spinner.

stale response, A network response that arrives after a more recent request for the same data has already been made, and so no longer reflects the current desired state (e.g. a filter response for a query the user has since changed). Must be detected and discarded to avoid a race condition.

stale while revalidate, A caching strategy that shows previously cached (possibly outdated) data immediately while a fresh request is made in the background to update it, trading brief staleness for a faster perceived response.

sticky header, A table header that remains pinned to the top of the scroll container as the body scrolls beneath it, keeping column labels visible for long lists.

total count problem, The difficulty of showing an accurate "X of Y total rows" or last page number when the full dataset is too large to count cheaply on every request, especially with cursor/keyset pagination, which doesn't naturally produce a total. Often solved with an approximate count, a cached count, or omitting the total entirely.

total cost of ownership, The full cost of a table/grid solution over its lifetime, license fees, engineering time to integrate and customize, bundle size impact, and the ongoing maintenance burden of a hand built solution, used to weigh build vs adopt beyond just upfront development time.

transform offset, Using a CSS (rather than top/margin) to position virtualized rows at their correct scroll offset, because transforms are compositor only and don't trigger reflow, making them cheaper to animate/update per frame.

type aware comparator, A sort comparison function that compares values according to their actual type (numeric, date, string, boolean) rather than naive string comparison, so that e.g. numbers sort 2 before 10 instead of alphabetically.

UI vs URL vs server state, The three way distinction between state that's purely local/ephemeral (UI state, e.g. a hover), state that should be shareable/bookmarkable (URL query state, e.g. current page/filter), and state that's authoritative on the server and merely cached client side (server state cache). Mixing these up is a common source of sync bugs in data grid apps.

URL query state, Table configuration (page, sort, filters) mirrored into the URL's query string, so the current view is reflected in and restorable from the address bar. Enables deep linking and browser back/forward navigation through table state.

virtualization, Rendering only the DOM elements for rows currently visible (plus overscan) instead of the entire dataset, dramatically reducing the number of live DOM nodes and keeping large lists scrollable without jank. Often used interchangeably with windowing, though virtualization is the broader term.

windowing, The specific technique of maintaining a "window" of rendered items that slides as the user scrolls, recycling or replacing DOM nodes outside the window. The mechanism most virtualization libraries use.
