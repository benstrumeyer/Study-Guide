# Tables & Data Grids — The Complete Mini-Course

> **How to use this file:** This is one standalone lesson covering the entire ten-rung ladder — table anatomy through build-vs-adopt architecture. It's written to be read aloud and discussed, so each part explains the *mechanism* in full sentences before naming the technique, gives one worked example, and ends with a few questions you should be able to answer out loud without looking back. Treat it as a conversation partner: after each part, try explaining the idea back in your own words before moving on.

## Why this ladder exists

Almost every internal tool, admin panel, and B2B product is, underneath, a table. The naive version works fine in a demo and then dies the moment real data and real users arrive: 100,000 rows freeze the browser tab, a "sorted and filtered" view can't be linked to a coworker, "select all" quietly means "select the 50 rows I happened to scroll past," and the whole thing is unusable without a mouse. This course builds a data grid the way the enterprise actually needs it — rendering 100,000 rows without jank *and* without loading 100,000 rows over the wire, keeping server-driven sort/filter/paging in sync with shareable state, getting selection and bulk actions right across pages the client never fetched, and making the result editable, accessible, and maintainable by more than one team.

Ten rungs, each adding exactly one load-bearing capability on top of the ones below it. By the end you'll be able to defend, from evidence, whether to build a grid, adopt one, or buy one.

---

## Part 1 — Table Anatomy

**Handle:** `table-anatomy` — build a correct, semantic, static HTML table for a real dataset, and defend in one paragraph why a table (not cards, not a list) is the right container for it.

### The mechanism

Before any framework, JavaScript, or interactivity, a table is a specific claim about your data: these records share the same fields, and a human needs to scan down a column to compare one field across many records, or across a row to see everything about one record. That's the test. If your data doesn't have that shape — if each item has wildly different fields, or there's really only one dominant piece of information per item, or the relationship between items matters more than any shared field — a table is the wrong container even if you technically could force the data into rows and columns. A list of blog posts with a title and a date each is arguably a table, but a "table" of blog posts where each has a hero image, a three-paragraph excerpt, and a call-to-action button is a card grid wearing a table's clothes, and forcing it into `<table>` markup will fight you the whole way. The judgment call — table vs. cards vs. list vs. chart — is the actual first skill here, and it's worth making explicitly before touching markup, because the most common early mistake is skipping this question and reaching for `<table>` (or a grid library) reflexively.

Once you've decided a table is correct, the semantic skeleton is not optional ceremony — it's what gives you keyboard order, screen-reader row/column association, and sane copy-paste behavior for free, before you write a line of JavaScript. The pieces:

- `<table>` — the whole thing, and it should almost always carry a `<caption>` as its first child, a plain-language description of what the table shows ("Open support tickets, sorted by priority"). Screen readers announce the caption before reading table contents, and sighted users benefit from it too if you don't hide it.
- `<thead>` and `<tbody>` — structurally separate the header row(s) from the data rows. This isn't just visual (letting you sticky the header later); it tells assistive technology and the browser's own table-parsing logic which row is metadata and which rows are records.
- `<tr>` — one row, one record (or one header row).
- `<th scope="col">` for a column header, `<th scope="row">` for a row header if a row has one (rare in data grids, common in comparison tables). The `scope` attribute is what lets a screen reader say "Status: Open" instead of just "Open" when you tab into a cell — it's the header-to-cell association mechanism, and without it, screen reader users get a wall of undifferentiated values.
- `<td>` — a data cell, always inside `<tbody>`, associated with its column's `<th>` implicitly by position (or explicitly via `headers`/`id` for complex multi-level headers).

The vocabulary matters because "table" and "grid" get used interchangeably in casual conversation but you should keep them distinct in your own head for the rest of this course: a *table* is the presentational display of rows — static, or close to it. A *grid* is the interactive, keyboard-navigable, sortable, selectable, sometimes-editable widget you'll build across the rest of this ladder. Every grid is built on top of table semantics (or an ARIA equivalent, which Part 9 covers), but not every table needs to become a grid — a lot of data is genuinely fine as a static, semantic table with no JavaScript at all.

### Worked example

You're building an admin page listing 40 API keys, each with a name, a masked key value, a creation date, and a revoke button. Table or cards? Every record shares exactly the same four fields, users will want to scan down the "created" column to find the oldest key, and there's no reason to give each key a large visual footprint — a table wins cleanly. The skeleton:

```html
<table>
  <caption>API keys for this project</caption>
  <thead>
    <tr>
      <th scope="col">Name</th>
      <th scope="col">Key</th>
      <th scope="col">Created</th>
      <th scope="col"><span class="sr-only">Actions</span></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Production</td>
      <td>sk_live_••••4f2a</td>
      <td>2026-01-14</td>
      <td><button>Revoke</button></td>
    </tr>
    <!-- ...39 more rows... -->
  </tbody>
</table>
```

Notice the fourth column header has no visible text — it's an actions column, so a visually-hidden label (`Actions`) is enough for screen readers without cluttering the header row visually. That's a small anatomy decision that pays off immediately.

### Self-quiz

1. A support dashboard shows 20 tickets, each with a title, a two-sentence description, a priority badge, and an assignee avatar. Is this a table or a card layout, and what's the deciding factor?
2. What's the practical, screen-reader-visible consequence of using `<th scope="col">` versus a plain `<td>` for your header row?
3. Why does this course reserve the word "grid" for something more than a static `<table>`?

---

## Part 2 — Data In, Grid Out

**Handle:** `data-in-grid-out` — render a grid from a data array driven entirely by a column-definition array, with at least three differently-formatted cell types and stable row keys.

### The mechanism

A real grid is never hand-written row by row in markup. It's produced by two independent inputs kept deliberately separate: an array of row objects — the data, exactly as it exists in your domain — and an array of column definitions — the display logic. This separation is the single most important abstraction in the entire ladder, because everything from rung 3 onward (sorting, filtering, virtualization, editing) is defined *in terms of* columns and rows as distinct concepts, not baked into markup.

A column definition is a small configuration object, not a component. At minimum it carries: a header label (what to print in `<th>`), an accessor (which field on the row object this column reads — often just a key name, sometimes a function for computed values), a cell renderer (a function that takes the accessed value, or the whole row, and returns what to display), and layout hints like alignment and width. The row array, meanwhile, stays untouched — it's your actual data, the same shape whether it came from an API, a CSV import, or a database query.

The grid component's entire job becomes: for each row, for each column, call the column's accessor to get the raw value, call the column's cell renderer to get the display value, and place it in a cell. Swap in a completely different dataset with a different shape, write a new column-definition array for it, and the same grid component renders it with zero markup changes. That's the payoff — one grid component serving every screen in the app, because the columns did the work of adapting to the data's specific shape.

Two traps live at this rung, and they're both about violating the separation you just built:

**Formatting that mutates.** It's tempting, when you need to show a date as "Jan 14, 2026" or a number as "$4,200.00," to just reformat the value once and store the formatted string back onto the row. Don't. Format *at render time*, inside the cell renderer, every time, from the real underlying value. If you mutate the source data into a display string, sorting breaks (you're now string-sorting "$4,200.00" and "$450.00" and getting the wrong order), filtering breaks (a numeric range filter can't parse a currency-formatted string reliably), and editing breaks (you'd be writing the formatted string back as if it were the real value). The rule: the row object holds the *true* value; the column definition holds the function that turns true values into display strings, on demand, non-destructively.

**Unstable keys.** Every row needs a stable identity — a real ID field from your data — used as its rendering key. It's tempting to use the row's array index instead, especially when you don't have an obvious ID handy, but index-as-key silently breaks the instant rows reorder, get filtered, or get inserted/removed, because the framework's reconciliation logic (React's, Vue's, whichever you're using) uses the key to decide "is this the same row that was here before, or a new one?" If the key is just "position 4," then after a sort, "position 4" now refers to a *different record*, and the framework will happily let editing state, selection state, or focus leak onto the wrong row's DOM node. This bug is invisible in a demo with static, unsorted data and appears the moment you add sorting — which is the very next rung — so fix it now.

### Worked example

Rows: `[{ id: "u_1", name: "Dana Reyes", signupDate: "2025-11-02", isActive: true }, ...]`. Columns:

```js
const columns = [
  { header: "Name", accessor: r => r.name, cell: v => v },
  { header: "Signed up", accessor: r => r.signupDate,
    cell: v => new Date(v).toLocaleDateString("en-US", { month: "short", day: "numeric", year: "numeric" }) },
  { header: "Status", accessor: r => r.isActive,
    cell: v => v ? "🟢 Active" : "⚪ Inactive" },
];
```

The row's `signupDate` stays an ISO string forever — sortable, filterable, unambiguous — and only the cell renderer ever turns it into "Nov 2, 2025." The row key for each `<tr>` is `r.id` ("u_1"), never the loop index. Swap this dataset for a completely different one — orders instead of users — and only the `columns` array changes; the grid component itself is untouched.

### Self-quiz

1. Why does formatting a currency value inside the cell renderer (instead of mutating the row) matter for a feature you haven't built yet?
2. A junior engineer uses the array index as the row key "because there's no id field in the data." What's the actual fix, and why is index-as-key specifically dangerous once sorting exists?
3. What two things does a column definition need, at minimum, beyond a header label?

---

## Part 3 — Client-Side Sort, Filter, Paginate

**Handle:** `client-side-sort-filter-paginate` — implement multi-column sort, multi-field filtering, and pagination as a memoized derived pipeline over an in-memory dataset, and be able to describe where and why it stops scaling.

### The mechanism

When the entire dataset comfortably fits in browser memory — a few thousand rows or fewer — sort, filter, and pagination are just pure transforms: source array plus a query object in, a visible slice out. The critical discipline is treating this as *derived state*, never mutation. You never sort the original array in place, never splice rows out of it to "filter." Instead you compute, on every relevant change: `sorted = sortRows(sourceRows, sortSpec)`, then `filtered = filterRows(sorted, filterSpec)`, then `page = filtered.slice(pageIndex * pageSize, (pageIndex + 1) * pageSize)`. The source array is sacred and untouched; everything downstream is a fresh computation from it.

Sorting needs to be **type-aware**, not string-aware by default. JavaScript's default array sort coerces everything to strings, which means numeric column "9, 10, 11, 2" sorts as "10, 11, 2, 9" — wrong. Your comparator has to branch on the column's declared type: numbers compare numerically, strings compare with locale-aware comparison (so accented characters and case sort the way a human expects, not by raw character code), dates compare chronologically (usually by converting to timestamps first), and — a detail that trips people up constantly — null or missing values need a *consistent, deliberate* place, either always first or always last, rather than falling wherever a naive comparator happens to put them.

Filtering is a set of composable predicates, one per active filter, ANDed together: a row survives only if it passes every active predicate. Keeping predicates as small independent functions (rather than one giant conditional) is what lets you add or remove filters without touching the ones already there.

Pagination, at this rung, is trivial once sort and filter are done — it's just `.slice()` on the already-sorted-and-filtered result. The complexity people expect here doesn't exist yet; it shows up later, at rung 5, once the server owns the data.

The discipline that makes this pleasant to use rather than janky is **memoization**: the sort → filter → paginate pipeline should only recompute when its actual inputs (the source array, the sort spec, the filter spec, the page) change — not on every component re-render for unrelated reasons. Skip this and typing a single character into a filter box on a few-thousand-row table can feel like wading through mud, because you're re-sorting and re-filtering the whole dataset on every keystroke and on every re-render caused by anything else in the component tree.

And the honest, load-bearing lesson of this rung is naming its own ceiling. This approach — full dataset in memory, pure derived transforms — is clean, simple, and completely correct up to roughly a few thousand rows (the exact number depends on row complexity: a few thousand rows of plain text cells is very different from a few thousand rows of rich components). Past that point, three things degrade in this order: first, sort/filter recompute time on each keystroke becomes perceptible even with memoization (because the operation itself, not just the re-triggering of it, gets expensive); second, just holding and transferring the full dataset becomes a memory and network-payload problem, independent of any UI jank; third, rendering that many rows into the DOM at once is its own separate ceiling — which is exactly what the next rung is about. Knowing which of these three symptoms you're hitting, and that they're three different problems, not one, is what makes the next four rungs make sense instead of feeling like arbitrary added complexity.

### Worked example

A 2,800-row employee directory, filtered by department and search text, sorted by hire date:

```js
const visibleRows = useMemo(() => {
  let rows = sortRows(allRows, sortSpec);   // type-aware: dates compare as timestamps
  rows = rows.filter(r =>
    (!filters.department || r.department === filters.department) &&
    (!filters.search || r.name.toLowerCase().includes(filters.search.toLowerCase()))
  );
  return rows;
}, [allRows, sortSpec, filters]);

const pageRows = useMemo(
  () => visibleRows.slice(page * pageSize, (page + 1) * pageSize),
  [visibleRows, page, pageSize]
);
```

`allRows` never changes shape. Typing in the search box updates `filters.search`, which invalidates only the `visibleRows` memo (recomputing sort+filter over 2,800 rows — fast), which cascades to `pageRows`. Nothing here would survive contact with 200,000 rows: `sortRows` alone would become the bottleneck long before you got to rendering.

### Self-quiz

1. Why does the default JavaScript sort produce "10, 11, 2, 9" for a column of numbers, and what's the fix?
2. Name the three distinct symptoms that show up, in order, as row count grows past this rung's comfort zone — and which later rung fixes each one.
3. What's the actual harm of mutating the source array during a sort, even if the sort itself is "correct"?

---

## Part 4 — The DOM Ceiling and Windowing

**Handle:** `dom-ceiling-and-windowing` — virtualize a 100k-row grid so it scrolls smoothly with a bounded number of DOM rows, and enumerate what virtualization breaks.

### The mechanism

Put 100,000 `<tr>` elements in the DOM and the browser buckles — but the reason is specific and worth understanding precisely, because it tells you exactly what the fix has to do. A table row isn't one object; it's a subtree. Eight columns means roughly a `<tr>` with eight `<td>` children, each possibly wrapping a formatted value or a small component. Multiply by 100,000 rows and you're looking at somewhere around a million real DOM nodes — each one an object the browser allocates, computes a style for, positions during layout, and paints. The costs stack in layers: raw memory for every node's bookkeeping; layout (reflow) cost, which for tables is especially expensive because column widths can depend on content across many rows unless you've opted into `table-layout: fixed`; paint and composite cost, since even off-screen rows can be walked during certain updates; framework overhead, because React/Vue/etc. keep their own shadow representation to diff efficiently, and that bookkeeping scales with node count too; and event-handling cost if any per-row interactivity (hover, inline-edit focus, drag handles) wires up its own listeners instead of using delegation.

Here's the key reframe: none of this cost comes from the *data* being large. A 100,000-row array sitting in memory is a few megabytes — trivial. The cost is entirely in the *DOM representation* of that data. Data size and DOM size are independent quantities, and windowing (also called virtualization) is the technique that keeps them independent on purpose.

The mechanism, concretely: you build a tall, mostly-empty scroll container sized as if all 100,000 rows existed — a spacer reporting `rowCount × rowHeight` as its height, so the native scrollbar behaves honestly, proportioned correctly, even though almost nothing inside it is real. You listen to scroll position (throttled to animation frames). You map the current `scrollTop` to a row index range — with fixed row height this is pure arithmetic, `startIndex = Math.floor(scrollTop / rowHeight)`, an O(1) formula. You render only that range plus a small overscan buffer above and below (extra rows rendered just outside the visible viewport so fast scrolling doesn't flash blank space before new rows paint in). And critically, you don't create new DOM nodes for every scroll tick — you recycle a small fixed pool of row elements, swapping their content and their absolute position (`transform: translateY(...)`) as different data indices scroll into range.

Fixed-height rows make this cheap and should be your default whenever rows genuinely are uniform, which is most grid use cases. Variable-height rows (wrapped text, expandable detail rows, embedded images) are the hard mode: you can't know a row's offset without knowing the real heights of every row before it, so you measure rows as they render, cache the measurements, use an *estimate* for anything not yet measured, and correct the spacer size as real measurements arrive — which is a known source of visible jump or scroll-position drift on first render if your estimate is far off. This isn't a bug to eliminate so much as a rough edge to minimize by tuning the estimate close to the real average.

What virtualization *breaks* is as important to internalize as how it works, because these are the exact things later rungs (accessibility, sticky headers) have to pay down. Windowing makes the DOM a lossy, moving-window view of the data — every browser or assistive-tech feature that assumed a complete, stable DOM has to be re-examined:

- **Browser find-in-page (Ctrl+F)** only matches text nodes that currently exist. A row scrolled 80,000 rows away has no DOM presence, so Ctrl+F reports "not found" even though the data is genuinely there. There's no free fix — some teams build a separate search index, others accept and document the limitation.
- **Deep links / anchors to a specific row** don't work without extra plumbing, because `#row-4821` targets a node that doesn't exist until you've scrolled there — you need to intercept navigation, compute the target offset, and imperatively scroll before the anchor can "land."
- **Screen reader and keyboard navigation** get materially harder, because assistive tech expects to walk a complete tree; this gets its own full treatment at rung 9, but the root cause is planted here.
- **`position: sticky` and other native layout features** can behave unexpectedly, because the scroll container's *real* content is a thin slice, not the full logical content — sticky headers usually need explicit library handling rather than plain CSS.
- **CSS positional selectors lie.** `tr:nth-child(5)` means "the 5th currently-mounted DOM row," which changes as you scroll — not "the 5th row of data." Anything keyed to DOM position instead of a stable `data-index` attribute will misbehave.
- **Printing and full "select-all + copy"** only capture what's in the DOM at that instant, so a virtualized table needs a separate, non-windowed export path — which connects directly to the export feature at rung 9.

None of this is a reason to avoid windowing — at 100,000 rows there's no real alternative — but it reframes "we're virtualizing this table" as a decision with a checklist of downstream features to verify, not a drop-in performance toggle you flip and forget.

### Worked example

A log viewer needs to show 500,000 fixed-height rows (32px each). The spacer element is set to `500000 × 32 = 16,000,000px` tall (browsers handle this fine as a reported scroll height). At any moment, the viewport shows roughly 25 rows; overscan of 10 above and below means 45 real `<tr>` elements exist in the DOM at once, regardless of whether the dataset is 500,000 rows or 5 million — the DOM node count is decoupled from data size, which is the entire point. Scrolling to the very bottom via the End key jumps `scrollTop` to its maximum instantly; the offset math (`startIndex = Math.floor(scrollTop / 32)`) has to correctly resolve to row 499,999 without an off-by-one error, which is the classic boundary bug to test explicitly.

### Self-quiz

1. Why is a 100,000-row array in memory "trivial" while 100,000 rendered `<tr>` elements are not — what's the actual cost that scales?
2. What's the formula relationship between virtualization and pagination — are they the same lever? (Careful — this is a common misconception.)
3. Name two specific things that break under virtualization and briefly say why each one breaks.

---

## Part 5 — Server-Driven Data

**Handle:** `server-driven-data` — wire a grid to a paginated server endpoint with server-side sort/filter, debounced input, and stale-response protection; defend an offset-vs-cursor pagination choice for a stated scenario.

### The mechanism

Windowing (rung 4) solved rendering — it did nothing about loading. You still cannot ship 100,000 rows' worth of JSON over the network just to display 25 of them at a time. The enterprise answer is to move sort, filter, and pagination logic to the server and send the client only the page it's currently showing. The target framed precisely: render 100,000 rows' worth of *view* while loading a few dozen actual rows at a time. Rungs 4 and 5 solve genuinely different bottlenecks — DOM node count versus network/memory payload — and you need both, stacked, for real scale: the server sends one page at a time, and the client windows that page's rows (and, as more pages load, windows across all of them) so DOM count never grows either.

The first design decision is the **request contract** — what does the client ask the server for, in a stable, predictable shape? At minimum: a page descriptor (offset or cursor — see below), a page size, a sort spec (which column, which direction — servers generally only support sorting on indexed or otherwise cheap-to-sort columns, which is worth confirming early), and a filter spec (field-level predicates the server can translate into a `WHERE` clause or equivalent).

The **offset vs. cursor** choice is the deliberate tradeoff at the center of this rung:

- **Offset pagination** (`page=4&pageSize=50`, or `LIMIT 50 OFFSET 200`) is simple to reason about and lets you jump to an arbitrary page number directly — "go to page 40." Its weaknesses are real: on deep pages, the database still has to scan and discard everything before the offset, which gets slow as offset grows; and it's *wrong* under live inserts/deletes — if rows are being added while a user pages through, the same row can appear twice across two page loads, or a row can be skipped entirely, because "offset 200" refers to a different set of rows depending on exactly when the query runs.
- **Cursor (keyset) pagination** (`?after=w_00231`) asks for "rows after this specific row," using an indexed, sortable field (often the sort column plus the ID as a tiebreaker) as the cursor. It's stable under concurrent writes — a row inserted anywhere doesn't shift what "after w_00231" means — and it's fast at any depth because the database can seek directly to the cursor position instead of scanning past everything before it. The costs: no random page jumps (you can only walk forward/backward from where you are), and getting a cheap, accurate "total row count" becomes awkward, because computing an exact count often requires the same expensive full scan you were trying to avoid.

Choose offset when users genuinely need "jump to page 40" and the dataset is either fairly static or shallow enough that deep-offset cost doesn't matter. Choose cursor when the dataset is large, changes while being browsed, or is scrolled through sequentially (infinite-scroll-style UIs are a natural fit for cursor pagination, since nobody's asking to jump to an arbitrary offset anyway).

The harder, more common failure mode at this rung isn't the pagination style — it's **asynchrony**. Two problems specifically:

**Debouncing.** A filter text input firing a server request on every keystroke will queue up a request per character, most of which become instantly irrelevant as the user keeps typing. Debounce filter input (wait for a short pause in typing, e.g. 200–300ms, before firing the request) so a fast typist triggers one request, not fifteen.

**Stale-response protection.** Requests can complete out of order. A user types "a," fires a request; types "ab," fires a second request; the first request (matching only "a," a broader and slower query) happens to resolve *after* the second, narrower one. If you naively render whatever response arrives last, you'll show stale results from the "a" query overwriting the correct "ab" results — a bug that's invisible in local dev (fast, uniform latency) and infuriating in production (variable network latency). The fix is to tag each outgoing request with a version or sequence number (or use `AbortController` to actually cancel superseded requests) and only ever apply a response if it corresponds to the *current* request, discarding anything that arrives for a request that's since been superseded.

Total row count deserves an explicit decision too: if the server can supply an exact count cheaply (small tables, or a maintained counter), show it plainly ("1,204 results"). If an exact count is expensive under cursor pagination, decide deliberately between an approximate count ("~1,200 results"), a capped count ("1,000+ results"), or no count at all with just "load more" — and be honest about which one you picked rather than presenting an approximate number as if it were exact.

### Worked example

A filter box driving a cursor-paginated `/tickets` endpoint:

```js
const [seq, setSeq] = useState(0);
const debouncedSearch = useDebounce(searchInput, 250);

useEffect(() => {
  const requestSeq = ++seqRef.current;
  fetch(`/tickets?after=${cursor}&search=${debouncedSearch}&sort=priority:desc`)
    .then(r => r.json())
    .then(data => {
      if (requestSeq === seqRef.current) setRows(data.rows); // else: stale, discard
    });
}, [debouncedSearch, cursor]);
```

Typing "urgent" fires one request 250ms after the last keystroke, not six. If a slower, earlier request for "urg" somehow resolves after the "urgent" request, `requestSeq === seqRef.current` is false for it, and its stale result is silently dropped instead of flashing onto the screen.

### Self-quiz

1. Why does offset pagination risk showing the same row twice, or skipping a row, when rows are being inserted concurrently — walk through the mechanism.
2. What's the actual difference between debouncing and stale-response protection — why do you need both, not just one?
3. You're building a sequential infinite-scroll feed of live-updating events. Offset or cursor pagination, and why?

---

## Part 6 — State That Survives

**Handle:** `url-sync-and-saved-views` — make full table state (sort, filters, search, page, page size) round-trip through the URL so a view survives reload and back/forward and is shareable by link; add at least one saved named view.

### The mechanism

Once the server drives the data (rung 5), the table's *state* — which sort, which filters, which search text, which page and page size, which columns are visible — becomes the thing that actually defines "what the user is looking at." By default this state lives only in component memory: it evaporates on reload, can't be shared with a coworker via link, and doesn't restore when the user hits the back button. This rung fixes that by treating table state as a single source of truth and serializing the *shareable* portion into the URL's query string.

Concretely: sort spec, active filters, search text, current page, and page size all become URL query parameters (`?sort=priority:desc&status=open&q=urgent&page=3`). Every state change updates the URL (typically via `history.replaceState` for high-frequency changes like typing, and `pushState` for discrete navigational changes like changing pages, so the back button steps through meaningful view changes rather than every keystroke). On load, the component reads its initial state *from* the URL rather than from a hardcoded default. The payoff compounds: a filtered, sorted view becomes a link a coworker can open and see exactly what you see; the back button restores the previous view instead of dumping the user back to an unfiltered table; and a reload lands the user exactly where they were instead of resetting everything.

Doing this well takes a bit of discipline beyond "just stringify the state object": you need typed serialization (a page number in the URL is a string; parse and validate it back into a number, and handle malformed or out-of-range values gracefully rather than crashing); you should omit defaults from the URL to keep it clean (a page size at its default value doesn't need `&pageSize=25` cluttering every link — only the parts that differ from default belong in the URL); and you should debounce the URL-writing the same way you debounce the network request, so rapid typing doesn't spam the browser's history stack with one entry per keystroke.

On top of URL state you build two further layers, both optional but high-value once URL sync exists:

**Saved / named views.** "My open tickets," "High-value accounts this quarter" — a saved view is just a stored snapshot of the URL-serializable state, given a name, retrievable later. Because you already did the work of making state URL-serializable, a saved view is nearly free to implement: store the query string (or the parsed state object) under a name, and "load a saved view" is just "apply this stored state as if it came from the URL."

**Server-state cache with stale-while-revalidate.** The *fetched rows* are a separate concern from the *state that describes what was fetched* — this distinction is the conceptual core of this rung, so it's worth being precise about it. There are three genuinely different layers of state in a table, and conflating them is the source of most table-state bugs:

1. **Ephemeral UI state** — a hover, an open dropdown menu, whether a tooltip is showing. Lives in component state, never persisted anywhere, gone on unmount.
2. **URL state** — the shareable query: sort, filter, search, page. Lives in the URL, restorable, linkable.
3. **Cached server state** — the actual rows fetched for the current URL state. Lives in a cache (in-memory, or a library like a query cache), keyed by the URL state that produced it.

A stale-while-revalidate cache means: when the user navigates to a URL state you've already fetched before (via back button, or returning to a saved view), you paint instantly from the cached rows — no loading spinner, no blank flash — while firing a background refetch to catch any changes since the cache was populated, then quietly swapping in fresh data if it differs. This is what makes revisiting views feel instant rather than making the user wait through a loading state every single time.

### Worked example

State shape and URL:

```
State: { sort: { field: "priority", dir: "desc" }, filters: { status: "open" }, search: "", page: 3, pageSize: 25 }
URL:   ?sort=priority:desc&status=open&page=3
```

`search` and `pageSize` are omitted because they're at their defaults — the URL stays clean. A saved view named "My open tickets" stores exactly this query string. When the user opens it a week later, the grid reads the URL, sees a cached entry for this exact combination of sort/filter/page from an earlier session (if the cache persisted, e.g. in `sessionStorage`) or — more commonly — has no cache yet, shows a loading skeleton once, fetches, and caches. The *next* time they revisit it within the session, cached rows paint immediately while a revalidation fetch runs quietly in the background.

### Self-quiz

1. Name the three distinct layers of table state and give one concrete example of each. What goes wrong if you store ephemeral UI state in the URL, or store filter state only in a cache?
2. Why should `pageSize` be omitted from the URL when it's at its default value, rather than always being explicit?
3. What does "stale-while-revalidate" actually buy the user, compared to always showing a loading spinner on every navigation?

---

## Part 7 — Selection and Bulk Actions Across Pages

**Handle:** `selection-and-bulk-actions` — implement selection that supports "select all N matching the current filter" across unloaded server pages, modeled as filter plus include/exclude sets, and wire a bulk action that reports true partial success/failure.

### The mechanism

Selection looks trivial until the data is server-paged, and then it becomes one of the more subtle correctness problems in this whole ladder. Picture a grid filtered to 40,000 matching rows (server-driven, per rung 5). The user clicks "select all," sees a confirmation, and clicks "Delete." What data structure just represented "all 40,000 rows"? The grid never loaded them — it loaded one page of 50. If selection is modeled as a plain `Set<rowId>`, the client would need 40,000 actual IDs in memory before the delete button could even be clicked, which means fetching all 40,000 rows' worth of IDs just to know what to delete — which defeats the entire purpose of server-driven pagination. And more subtly: a `Set` can only contain IDs it has *seen*. Rows on pages the client never fetched literally cannot be added to it. So "select all" implemented over a bare `Set` can only ever mean "select every row I've happened to scroll past so far" — a bug quietly wearing a feature's UI.

The fix is a mental model shift, and it's the entire lesson: **selection is not a set of rows, it's a query plus exceptions.** "All rows matching this filter, except the 3 I've since unchecked." Once you take that model seriously, the bulk-action endpoint shape, the partial-failure UI, and the confirmation copy all fall out of it rather than needing to be separately invented.

Concretely, represent selection as:

```
selection = {
  mode: "include" | "exclude",
  filter: <the current query's filter/sort snapshot>,
  ids: Set<rowId>   // exceptions to the mode
}
```

Two modes cover every real case. **Include mode** is the default: `ids` is a small, explicit set of individually-checked rows, and selection equals exactly those IDs — this is what you'd have built anyway for a plain checkbox column, just formally labeled. **Exclude mode** activates only when the user explicitly clicks "select all N matching the current filter" — selection then means "every row matching `filter`, except whatever's in `ids`." Unchecking a single row while in exclude mode adds it to the exception set; re-checking it removes it. This is the identical trick behind "select all conversations in this label, except these 3 I unstarred" in a mail client — it lets the client represent an effectively unbounded selection with a small, bounded data structure, and the client never needs the full ID list.

The server-side half matters just as much: the bulk-action request sends the *selection descriptor* (mode, filter snapshot, exception IDs) — never an assembled row-ID array. The server re-runs the same filter query it already uses for pagination, applies the action to every matching row minus the exceptions, and — this is a subtler correctness win, not just an efficiency one — because the server re-derives "what matches" *at execution time* rather than trusting a client-gathered list from moments earlier, the action always operates on the live, current state of the data. If new rows arrived matching the filter between "click select all" and "click delete," they get included too, which is the only sane definition of "all 40,000 rows" when the underlying dataset isn't frozen.

Once selection can span thousands of rows, the bulk action itself stops being a single atomic client-side operation you can optimistically apply and roll back all-or-nothing (the optimistic-save pattern from rung 8 doesn't scale to this). Real bulk operations against real systems partially fail — permission checks reject some rows, foreign-key constraints block others, a downstream service times out midway through a batch of 40,000. Treat any bulk action with an unbounded or large row count as an asynchronous **job**: the server accepts the request immediately (`202 Accepted` plus a job ID) rather than blocking on the full operation (a synchronous request over 40,000 rows will hit a gateway timeout on real infrastructure), the client polls or subscribes for progress, and the job finishes with real succeeded/failed counts — not a boolean "it worked."

Design the completion state around three honest outcomes, not two: full success ("40,000 deleted"), full failure ("0 of 40,000 deleted, here's why"), and partial failure ("39,997 deleted, 3 failed — view details"). Partial failure is the case teams skip because it's annoying to design for, and it's exactly the case that erodes trust fastest: a user who bulk-archives 500 tickets and is told "Done" when 4 silently didn't move will eventually discover those 4 stragglers and stop trusting the bulk button, full stop. At minimum, surface the failed count and give a concrete path to see which rows failed and why.

A few coherence rules keep selection sane as the rest of the table's state changes around it: a **filter change** while something is selected in exclude mode is ambiguous (does the exception set even apply to the new filter's row universe?) — the safe default is to clear selection and tell the user why, rather than silently reinterpreting a stale exclude set against a query it was never computed for. A **sort change** doesn't affect selection at all, since selection is defined by filter, not by order. **Pagination never affects selection** in either mode — that's the entire point of the model. And selection is deliberately *not* part of the shareable URL state from rung 6 — it's transient, per-session UI state, not a "view" someone else should land on by opening a link.

### Worked example

Selection descriptor and request for "delete all spam":

```json
{
  "selection": {
    "mode": "exclude",
    "filter": { "status": "spam", "search": "" },
    "excludeIds": ["w_042", "w_119"]
  }
}
```

Header checkbox UI states: unchecked (nothing selected) → checked (this page's 50 rows fully selected — but not necessarily "all") → a banner appears: *"All 50 on this page selected. Select all 40,000 matching rows?"* Clicking that banner link is the explicit action that flips `mode` to `"exclude"`, snapshots the current filter, and clears `ids`. The server processes the delete as a job; the client polls `/jobs/{id}` until it reports `{ status: "done", succeeded: 39997, failed: 3, failures: [...] }`, and the UI shows exactly that, with a link to inspect the 3 failures.

### Self-quiz

1. Why can't a plain `Set<rowId>` represent "select all 40,000 rows matching this filter" in a server-driven grid — walk through what breaks?
2. What should happen to an in-progress exclude-mode selection if the user changes the filter mid-selection, and why is that the safe default rather than trying to carry it forward?
3. A bulk delete of 500 rows reports "Done," but 3 rows were actually blocked by a permission check. What's wrong with that, and what should the UI say instead?

---

## Part 8 — Interactive Columns and Inline Editing

**Handle:** `interactive-columns-inline-editing` — ship a grid with resizable, reorderable, and at least one frozen column (config persisted), plus inline cell editing with validation, dirty-state, optimistic save-and-rollback, and keyboard cell navigation.

### The mechanism

This rung is where the grid stops feeling like a report and starts feeling like a tool — a spreadsheet-adjacent thing users manipulate directly rather than just read. It splits into two axes: what you do to *columns*, and what you do to *cells*.

**Column axis.** Resize (drag a column's edge to widen/narrow it), reorder (drag a column header to change its position), show/hide (a column picker), and pin/freeze (lock a column so it stays visible during horizontal scroll — typically an ID or name column on the left). All four of these are per-user preferences, not app state, and they need to *persist* — a user who spends five minutes arranging columns exactly how they want them should not have to redo it on every visit; store the config (column order, widths, visibility, pinned set) keyed to the user, and rehydrate it on load.

Frozen columns and sticky headers are deceptively hard, and the difficulty is specifically their intersection with virtualization from rung 4. A frozen column has to stay visually glued in place during *both* horizontal scroll (it doesn't move left/right with the rest of the columns) and vertical scroll (it moves up/down with its row, in sync with everything else) — and it has to coexist with a scroll container where most rows aren't actually mounted in the DOM at any given moment. The frozen column's cell for row 40,000 can't be a DOM node that windowing has decided not to render; it has to be swapped in and out in lockstep with the rest of that row's virtualized lifecycle, not treated as a separately-managed, always-present element. Getting the z-index layering (frozen column above the scrolling body, header above both), the scroll synchronization (horizontal scroll of the body must not move the frozen column; vertical scroll must move both together), and the visual affordance (usually a subtle box-shadow on the frozen column's trailing edge, to signal "there's more scrollable content past here") right is most of the actual implementation work — the "pin a column" feature itself is conceptually simple; the coexistence with virtualization is what takes the time.

**Cell axis: inline editing.** This turns the grid into something genuinely spreadsheet-like, and it needs several explicit design decisions rather than an ad-hoc "click to edit" hack:

- **Edit modes.** View mode vs. edit mode per cell (or per row, if you're editing whole records at once) needs a clear, deliberate trigger (double-click, Enter key, a pencil icon) and a clear exit (Enter to commit, Escape to cancel, clicking away — decide and be consistent).
- **Per-cell validation.** As the user types, the cell needs to validate against whatever rule applies to that field (a number range, a required string, a date format) and show the failure inline, blocking commit until it's resolved or explicitly reverted.
- **Dirty-state tracking.** An edited-but-not-yet-saved cell needs to be visually distinguishable from a saved one — a colored border, a small dot — so the user always knows what's pending versus what's already persisted. This matters even more once multiple cells across multiple rows can be dirty simultaneously (batch-edit workflows).
- **Optimistic save with rollback.** On commit, update the UI immediately (don't make the user wait for a round trip to see their edit reflected), fire the save request in the background, and if the server rejects it, roll the cell back to its prior value and surface why — a toast, an inline error marker on that specific cell. The user should never be left staring at a value that silently didn't actually save.
- **Keyboard cell navigation.** Arrow keys move the "active cell" pointer between cells; Tab/Shift+Tab move similarly (often wrapping to the next/previous row); Enter commits an edit and typically moves down one row (spreadsheet convention); Escape cancels an in-progress edit without committing. This is table-stakes for anyone doing rapid data entry — mouse-only editing of a 500-row table is a real productivity complaint, not a nice-to-have.

The deep question underneath all of this — worth sitting with rather than rushing past — is *where edited state actually lives* and how it reconciles with two other things: the cached server rows from rung 6 (an edit is a local override of a cached value until the save round-trips and the cache updates for real), and, in any multi-user context, edits other people might be making concurrently to the same row (a merge or last-write-wins strategy has to be chosen deliberately, not fallen into by accident).

### Worked example

A budget line-items grid: the "Amount" column is inline-editable, numeric, required, must be positive. User double-clicks a cell showing "$1,200.00," it switches to an edit mode showing "1200" in a number input, they type "1450," press Enter. The UI immediately shows "$1,450.00" with a small dirty-state dot (optimistic), the row's active-cell pointer moves down to the next row's Amount cell (spreadsheet convention), and a `PATCH` request fires in the background. If the server rejects it — say, a business rule requires manager approval above $1,000 and this user lacks that role — the cell rolls back to "$1,200.00," the dirty dot disappears, and an inline error reads "Requires manager approval." The user never had to guess whether their edit stuck.

### Self-quiz

1. Why is a frozen/pinned column materially harder to implement correctly in a virtualized grid than in a fully-rendered one — what specifically has to stay in sync?
2. Walk through what "optimistic save with rollback" actually means for a single edited cell, end to end, including the failure path.
3. Name the two things edited-but-unsaved cell state has to reconcile with, and why "just store it locally forever" isn't sufficient for either.

---

## Part 9 — Accessibility and the Polish States

**Handle:** `accessibility-and-polish-states` — make a virtualized grid fully keyboard-navigable and screen-reader-correct, and implement the distinct empty, filtered-empty, loading, error, and end-of-data states plus a working export.

### The mechanism

A grid that only works with a mouse, and only shows the happy path, is unfinished — not "missing a nice-to-have," genuinely unfinished, because a meaningful fraction of real users and a meaningful fraction of real usage sessions hit the non-happy-path states constantly (every single search starts in a loading state; every unindexed search eventually returns zero results). This rung covers two halves: making the grid accessible from first principles, and making the state matrix honest.

**The semantics choice.** You choose deliberately between native `<table>` semantics (from Part 1 — best when the grid is mostly presentational, sortable perhaps, but not a cell-by-cell editable, arrow-key-navigable widget) and the ARIA `grid` role (`role="grid"`, `role="row"`, `role="gridcell"` or `role="columnheader"`) — needed once you've built the spreadsheet-like editable, keyboard-navigable widget from Part 8. The ARIA grid role exists specifically because native table semantics don't have a built-in concept of "one focusable, navigable cell at a time" the way a spreadsheet needs; ARIA grid gives you that vocabulary, at the cost of you now being responsible for implementing all the keyboard behavior that role implies, since ARIA roles are a promise to assistive technology about behavior, not an implementation of that behavior.

**Roving tabindex** is the mechanism that makes single-cell keyboard navigation work correctly: instead of every cell being independently tab-focusable (which would force a screen reader user to Tab through hundreds of cells to cross a row), exactly *one* cell in the whole grid has `tabindex="0"` at any moment — the "active" cell — and every other cell has `tabindex="-1"` (focusable programmatically, but skipped by Tab). Arrow keys move the active-cell pointer, updating which cell has `tabindex="0"` and calling `.focus()` on it. This means a single Tab keypress moves focus *into or out of* the whole grid, and arrow keys handle all movement *within* it — exactly matching how a sighted keyboard user expects a grid to behave, and exactly what a screen reader needs to correctly announce "you're now in cell B4" rather than "you tabbed 40 times."

**`aria-sort`** on a column header (`ascending`, `descending`, or `none`) announces sort state to assistive technology the same way a visual sort-arrow icon announces it sighted-ly — set it, keep it in sync with the actual sort spec, and don't rely on the visual icon alone to carry that information.

**Honest counts under virtualization** matter because a screen reader building its notion of "the table" from the DOM will, without help, only ever see the ~30 rows currently mounted — it has no way to know there are 100,000 logical rows unless you tell it explicitly, via `aria-rowcount` and `aria-rowindex` (and the column equivalents) set to the *logical* total and the *logical* position, not the DOM-mounted count and position. This is the direct payoff of the "windowing breaks accessibility" warning flagged back in Part 4 — here's the explicit fix: windowing must never be allowed to lie to the accessibility tree, even though it deliberately lies to the rendered DOM.

**The state matrix** is the other half of "finished," and it's larger than most teams initially budget for:

| State | What it needs |
|---|---|
| First load | A skeleton (shimmer placeholder rows), not a blank screen or a spinner-only view |
| True empty | "No data exists yet" — genuinely zero records, before any filter is applied; usually pairs with a call-to-action ("Create your first ticket") |
| Filtered-to-empty | "Your filter matched nothing" — a *different* message from true empty, because the fix is different: this state needs a "clear filters" affordance, not "no data," or the user is stuck staring at an unexplained blank table |
| Loading (subsequent) | A distinct-from-first-load indicator when paging/sorting/filtering an already-populated grid, so the user isn't confused into thinking their data vanished |
| Partial / degraded | Some rows loaded, a later page's fetch failed — surface which part failed without discarding the part that succeeded |
| Error | A real error state with a retry affordance, not a silently-empty table that looks identical to the true-empty state |
| End-of-data | For infinite-scroll or cursor pagination, a clear signal that there are no more rows to load, distinct from "still loading, wait" |

Conflating any two of these — especially true-empty and filtered-empty, or error and true-empty — is the single most common polish gap, because they're easy to distinguish in code (you have the filter state and the error object right there) but teams often route them through one shared "nothing to show" component that can't tell them apart.

**Export** belongs here because it's the same "windowing lies to the DOM, so features assuming a full DOM break" problem from Part 4, applied to a concrete feature: for a small, fully client-side dataset, CSV/Excel export can run entirely in the browser (serialize the in-memory array, trigger a download). Once the export would need rows beyond what the client holds — the entire point of server-driven data from rung 5 — export has to become a server-side job: request an export of "everything matching this filter" (the same selection-descriptor idea from Part 7, reused), the server generates the file, and the client gets a download link or a job-completion notification, not a blocking wait.

A genuine strategy for small screens deserves a mention too: a table that just shrinks its columns on mobile is usually unusable — horizontal scrolling a data table on a phone is a poor experience. Real strategies include collapsing to a card-per-row layout below a breakpoint (each "row" becomes a small card showing its most important 2–3 fields, with a tap-through to the rest), hiding lower-priority columns responsively, or accepting that this particular grid is a desktop-only tool and saying so explicitly rather than shipping a technically-responsive-but-actually-broken experience.

### Worked example

A user searches a 40,000-row ticket table for "zzznonexistent." The `filtered-empty` state renders (not the true-empty state, which would incorrectly suggest the whole table is empty): "No tickets match 'zzznonexistent'. Clear search." Meanwhile, a screen reader user tabbing into the grid hears "Grid, 40,000 rows, 0 visible" — because `aria-rowcount` is wired to the *filtered* logical count (0, in this case), not the physical DOM row count, which correctly reports zero regardless of how many rows are mounted elsewhere in unrelated grid instances on the page.

### Self-quiz

1. Why does a screen reader need `aria-rowcount`/`aria-rowindex` set explicitly, rather than being able to infer the total row count from the DOM, in a virtualized grid?
2. What's the practical difference in required UI response between "true empty" and "filtered-to-empty," and why does conflating them hurt the user?
3. Why does client-side CSV export stop being viable once you've adopted server-driven pagination — what has to change about how export works?

---

## Part 10 — Build-vs-Adopt and Architecting the Grid

**Handle:** `build-vs-adopt-architecture` — write and defend a build-vs-adopt decision for a real product, scored on extensibility, accessibility, bundle size, licensing, and total cost of ownership; sketch the reusable grid contract an org should standardize on.

### The mechanism

At the top of the ladder you stop building one grid and start deciding how an entire organization should get grids at all — every team, every screen, for years. This is a different kind of decision than anything in rungs 1–9: those were "how do I build this correctly," this one is "should I build this at all, and if several teams need it, how do we avoid each of them rebuilding rungs 1–9 independently and inconsistently."

The core call is three-way, and each option has a real, honest cost profile — there's no free option here, only different places the cost lands:

**Headless library** (TanStack Table is the canonical current example — verify current docs rather than trusting memory, since this space moves). You own all markup and styling; the library owns state logic — sort/filter/pagination/selection state machines, but zero rendered output. This gives you maximum design flexibility (your grid looks exactly like your design system, not like a library's default theme fighting your CSS) at the cost of you implementing virtualization, accessibility, and the visual layer yourself, on top of the library's state logic.

**Full-featured commercial grid** (AG Grid, MUI Data Grid Pro, and similar). Batteries included — virtualization, sorting, filtering, editing, accessibility, export, often column pinning, sometimes even pivot tables, all working out of the box. The cost is real and multi-part: a licensing fee (often per-developer or per-deployment, and it compounds over years), meaningful bundle weight (these libraries are large, and that's a real page-load cost across every screen that uses them), and an extensibility ceiling — when your design or interaction needs diverge from what the library anticipated, you're fighting the library's assumptions rather than writing your own logic, and that friction tends to grow, not shrink, as your product matures and its needs get more specific.

**Hand-rolled.** Maximum control, and correspondingly maximum ongoing maintenance burden — you own every bug, every accessibility gap, every browser quirk, forever, with no upstream fixing it for you. This is the right call far less often than engineers instinctively reach for it; virtualization and ARIA-grid keyboard behavior in particular are exactly the kind of "solved but fiddly" problems (echoing the explicit warning from Part 4) where reinventing them from scratch burns significant time to arrive at something an existing library already does correctly.

Make the call on evidence, scored explicitly across five axes, not on novelty or on which option is most fun to build: **extensibility** (how far can this bend before you're fighting it), **accessibility maturity** (does it already implement roving tabindex, `aria-sort`, honest virtualized row counts correctly, or do you inherit that work), **bundle size** (real, measured, per-screen cost), **licensing** (cost now and its trajectory as your team/usage scales), and **total cost of ownership** measured in years, not the first sprint — a hand-rolled grid that took two weeks to build and needs a day of maintenance every month for the next three years has a very different TCO than its two-week build cost alone suggests.

Once the build-vs-adopt call is made, the higher-order task is architecting the **reusable grid contract** — a single internal abstraction so every team building a new screen inherits virtualization, server-driven state, URL sync, selection-as-query, inline editing, and accessibility *for free*, instead of every team re-solving rungs 1–9 independently and shipping ten inconsistent, half-accessible tables across the product. This contract is where every decision from the rungs below composes into one coherent system: the column-definition shape from Part 2, the request contract from Part 5, the URL-state shape from Part 6, the selection descriptor from Part 7, the state matrix from Part 9 — all become the fixed, shared surface every team's grid instance configures rather than reimplements. You set explicit **performance budgets** that must hold at 100,000 rows (first paint time, scroll frame rate, memory ceiling) and treat any new grid instance that violates them as a bug in that instance, not an acceptable variance.

The hardest judgment at this rung, and the one people skip because rungs 1–9 have primed everyone to think "the answer is a better grid," is naming the cases where **the right answer is not a grid at all**: a search-and-detail flow (a search box plus a focused single-record view, when users are looking for *one* specific thing, not scanning many), a chart (when the point is a trend or distribution, not individual records), or a report (a fixed, curated summary, when users don't need to sort/filter/select at all). Recognizing "we don't need rungs 4 through 9 here, we need a search box" is itself a skill this whole ladder builds toward, not a failure to apply it. Finally, set explicit **triggers that would make you revisit** the whole build-vs-adopt decision later — a licensing cost that's grown past a threshold, an accessibility requirement the chosen library can't meet, a performance budget a new use case blows past — so the decision is a living one with named conditions for reopening it, not a one-time choice nobody's allowed to question again.

### Worked example

A mid-size SaaS company has six product teams, each of whom has independently built a data table in the last two years — three different sort implementations, one with no keyboard access at all, one that jank's past 2,000 rows, licensing fees paid twice for two different commercial grids by two different teams who didn't know about each other. The evidence-based call: adopt a single headless library org-wide (extensibility wins because the six teams' visual designs already diverge meaningfully and a full commercial grid's theming would fight all of them; TCO wins because a single shared internal wrapper amortizes the accessibility and virtualization work once instead of six times; licensing cost drops to zero). The org then builds one internal `<DataGrid>` component wrapping that headless library, implementing the column-definition contract, URL-sync, selection-as-query, and the state matrix once, and mandates every new table go through it — with a written performance budget (60fps scroll at 100k rows, sub-200ms first meaningful paint) that any team's specific grid instance must meet before shipping.

### Self-quiz

1. Name the five axes you should score a build-vs-adopt decision on, and briefly say what each one actually measures.
2. Why does "extensibility ceiling" tend to get worse over time for a full-featured commercial grid, rather than staying constant?
3. Give one concrete example of a use case where the right answer is explicitly "not a grid," and say what you'd build instead.

---

## Closing synthesis

Walk back down the ladder and notice how tightly each rung depends on the ones below it, because that dependency chain is the real structure to remember, more than any individual technique: table anatomy (1) gives you the semantic base every later accessibility feature builds on. Column/row separation (2) is the abstraction that lets sort (3), windowing (4), server-driving (5), URL-sync (6), selection (7), editing (8), and accessibility (9) all be defined in terms of "columns" and "rows" as stable concepts rather than markup. Windowing (4) and server-driving (5) solve two genuinely different bottlenecks — DOM count and network/memory payload — and you need both stacked to actually hit 100,000 rows, not either alone. URL-sync (6) turns ephemeral in-memory state into something durable and shareable, which selection (7) deliberately opts *out* of, because selection is session-scoped by design. Editing and column interactivity (8) is where virtualization's "the DOM lies" problem resurfaces concretely — a frozen column can't be a row windowing forgot to mount. Accessibility (9) is where every previous rung's shortcuts get paid back explicitly: windowing must not lie to the accessibility tree even though it deliberately lies to the rendered DOM. And build-vs-adopt (10) is the rung where you stop asking "how do I build this correctly" and start asking "should this be built at all, by us, right now" — the meta-skill that makes the other nine rungs worth having internalized, because you can't make that call credibly without having actually understood what each rung costs to get right.
