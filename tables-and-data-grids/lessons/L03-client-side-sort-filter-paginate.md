# Client-Side Sort, Filter, Paginate
> Sort, filter, and paginate an in-memory dataset as memoized derived state - and know exactly where "in-memory" stops working.

**Tier:** 3/10 - Client-Side Sort, Filter, Paginate | **Lesson handle:** `client-side-sort-filter-paginate`

## Intuition

You already have a grid rendering from an array (Lesson 2). Now someone wants to click a column header and sort by it, type into a search box and filter, and see 25 rows at a time instead of 400. All the data is already sitting in memory in the browser tab - nothing needs to go back to the server for any of this.

Think of the array you're rendering from as a river, and sort/filter/paginate as three gates the river passes through in order: filter narrows the flow, sort orders what's left, paginate slices out one window of it. The gates never touch the original riverbed - the source array stays exactly as it arrived. Every time an input changes (a header click, a keystroke, a page-number click), the river re-runs through all three gates and a new slice comes out the other end. That recomputation is cheap - a few thousand rows can be filtered and sorted from scratch on every keystroke and still feel instant - which is exactly why nobody bothers with incremental update tricks at this scale. The discipline in this lesson is entirely about *where* that recomputation lives and how you avoid quietly corrupting the source data while doing it.

## What's actually happening

Three ideas carry this whole lesson, and each one is a common bug waiting to happen if skipped.

**1. Sort, filter, and paginate are pure derivations, not stored state.**

The temptation is to sort the array "in place" when the user clicks a header, or to filter by mutating the array you already have, or to keep a second array called `visibleRows` that you manually update. All three are mistakes. The only things that should live in state are the *inputs* to the derivation: which column is sorted and in which direction, what the current filter text/values are, and which page you're on. The actual rows-to-render are computed fresh from `sourceData + sortState + filterState + pageState` every time any of those inputs changes. This is the same "display formatting never mutates source data" principle from Lesson 2, extended from formatting a single cell to reshaping the whole rowset.

Why this matters concretely: if you sort in place, the "original" order is gone forever, so clicking a different sort column now sorts an already-sorted array (fine for the sort itself, since a stable sort recovers this - but you've now lost the ability to reset to "insertion order" as an option, and any code that assumed the array's iteration order matched fetch order silently breaks). If you filter by removing rows from the working array, clearing the filter has no data to restore from unless you kept a separate untouched copy - and now you're manually managing two arrays that can drift out of sync. Keeping the source immutable and re-deriving every time removes an entire category of "why did my data change" bugs.

**2. Memoize the derivation, don't recompute on every render for free.**

"Recomputed on every input change" does not mean "recomputed on every component render." In a UI framework, a component can re-render for reasons that have nothing to do with your table data - a parent re-rendered, an unrelated piece of state changed, a context value updated. If your sort/filter/paginate pipeline runs as a plain function call in the render body, it reruns on *every* one of those renders, including the ones where none of `sourceData`, `sortState`, `filterState`, or `pageState` changed. At a few hundred rows this is invisible. At a few thousand rows with a filter that does substring matching across several columns, it becomes a visible stutter on totally unrelated state changes - typing in a sibling text box, a WebSocket ping updating a "last synced" timestamp elsewhere on the page.

The fix is memoization: cache the derived result and only recompute when one of the actual inputs changed. In React this is `useMemo` keyed on `[sourceData, sortColumn, sortDirection, filterValues, page, pageSize]`. In other frameworks it's whatever their equivalent is (computed properties in Vue, selectors in Redux/Reselect, signals with dependency tracking in Solid/Angular). The mechanism differs, the shape of the fix does not: derived data should recompute exactly when its inputs change, and never more.

**3. Type-aware comparators - the part that quietly produces wrong answers.**

`array.sort()` in JavaScript defaults to converting everything to a string and comparing lexicographically. That's wrong for numbers (`"10" < "9"` as strings), catastrophic for dates (string-sorting ISO dates by coincidence works, but `Date` objects or non-ISO formats don't), silently wrong for currency-as-string (`"$9.00" < "$10.00"` fails the same way numbers do), and locale-sensitive for text (`"Zebra" < "apple"` under default comparison because uppercase sorts before lowercase in ASCII - not what a user expects from "sort alphabetically").

The fix is to attach a comparator to each column definition, not to the sort mechanism. Recall from Lesson 2 that columns are defined separately from data, with an `accessor` and a `formatter`. Add a `sortFn` (or reuse a `type` field to select one from a small type-to-comparator map: `string`, `number`, `date`, `currency`, `boolean`). The comparator operates on the *raw* value from the accessor, never the formatted display string - sorting "$9,400.00" and "$10,200.00" as strings is wrong for the same reason sorting `"9"` and `"10"` as strings is wrong. This is the same raw-vs-formatted split from Lesson 2, now feeding into sort instead of just display.

```mermaid
flowchart TD
    A[Source array - never mutated] --> B{Filter}
    B -->|predicate per column, raw values| C{Sort}
    C -->|type-aware comparator, raw values| D{Paginate}
    D -->|slice for current page| E[Rows to render]
    F[sortState: column + direction] --> C
    G[filterState: text / values] --> B
    H[pageState: page + pageSize] --> D
```
**The source array never changes shape; sort/filter/page state changes, and the pipeline re-derives the visible slice from scratch each time.**

> **Common misconception:** "Filtering removes rows, so the row count shrinks, so pagination should be based on the filtered count." This part people usually get right. The part they get wrong is forgetting to *reset the current page* when the filter changes. If you're on page 5 of a filtered set and the user narrows the filter further so only 2 pages remain, and you don't reset `page` to 1, the user sees an empty grid with no rows and (if you're not careful) no obvious "why" - the filter matched, but page 5 doesn't exist anymore. Always reset `page` to `1` (or clamp it to the new max) whenever `filterState` or page size changes - sort doesn't need this, since sort doesn't change the count.

**4. The order matters: filter, then sort, then paginate.**

This sounds obvious once said but is worth stating because getting it backwards produces a real bug: if you paginate before filtering, you're filtering only the 25 rows already on the current page, not the full dataset, and the user's search box appears to "not find" a row that's actually on a different page. Filter narrows the working set, sort orders what survived the filter, paginate slices a window out of the sorted-and-filtered result. Always in that order.

## The workflow (copy this)

1. **State: only the inputs, never the output.** In component state (or a small reducer), keep `sortColumn`, `sortDirection`, `filterValues` (an object keyed by column, or a single global search string, or both), `page`, and `pageSize`. Do not keep `visibleRows` or `filteredData` in state - those are derived, not stored.

2. **Give every sortable column a type-aware comparator.** Extend the Lesson 2 column definition with a `type` (or explicit `sortFn`):
   ```
   { key: 'signupDate', header: 'Signed Up', accessor: r => r.signupDate, type: 'date' }
   { key: 'mrr',        header: 'MRR',        accessor: r => r.mrr,        type: 'currency' }
   ```
   Maintain one small comparator per type (number, string/locale-aware, date, boolean, currency-as-number) and look it up by `type`. Every comparator takes two *raw* values and handles `null`/`undefined` deliberately (decide once: nulls sort first or last, and be consistent across every column - don't let it fall out of whatever `undefined < 5` happens to evaluate to).

3. **Write the derivation as one pure function**, independent of your UI framework: `deriveRows(sourceData, filterValues, sortColumn, sortDirection, page, pageSize) -> { rows, totalFilteredCount }`. Keeping it pure and framework-agnostic makes it trivially unit-testable and reusable if you ever swap frameworks or reuse the logic in a Node script.

   Internally: `filter` first (using each column's raw accessor, not the formatted string - filtering `"$9,400"` by substring `"940"` gives an unintuitive result versus filtering the raw number or a normalized string), then `sort` using the looked-up comparator, then `slice(page * pageSize, page * pageSize + pageSize)`.

4. **Memoize the call.** Wire `deriveRows` into your framework's memoization primitive, keyed on every input it reads. Verify by adding a `console.count` (or equivalent) inside `deriveRows` temporarily and confirming it does *not* increment when you change unrelated state elsewhere in the app.

5. **Reset `page` to `1`** whenever `filterValues` or `pageSize` changes. Do not reset it when `sortColumn`/`sortDirection` changes (the row the user was looking at moves, but the *count* of rows and thus number of pages is unaffected, so staying on the same page number is defensible - some products still choose to reset here for simplicity, which is a legitimate product call, just be deliberate about it).

6. **Render total counts honestly.** Show "Showing 26-50 of 1,842" using the *filtered* count, not the source array's length. This is a small thing that gets skipped constantly and immediately erodes trust when a user filters to 12 matching rows and the footer still claims 1,842.

7. **Know the ceiling and say it out loud in the code.** Client-side sort/filter/paginate is appropriate while the *entire dataset* the user might filter across is already in memory and re-sorting it is imperceptibly fast - in practice this covers a "few thousand rows" ballpark, not a precise number, and depends on row complexity and device. Put a comment or a guard at the point where data is fetched: something like "this pattern assumes the full dataset fits in memory comfortably; past a few thousand rows, move sort/filter/paginate server-side (Lesson 5)." That comment is cheap insurance against someone reusing this component against a 200k-row endpoint eighteen months from now.

## Produce the artifact

Build on the Lesson 2 grid (data array + column definitions). Add:

- A `sortState` and a header click handler that toggles `{ column, direction }` through ascending -> descending -> none (or ascending -> descending, your call, but be consistent), with a visible sort indicator (arrow or similar) on the active column.
- A `filterValues` state and at least one filter input - a single global search box that checks a few string columns is enough to demonstrate the pattern; a per-column filter row is a good stretch goal.
- A `pageState` (`page`, `pageSize`) with Previous/Next controls and a page-size selector, plus the "Showing X-Y of Z" label using the filtered count.
- The `deriveRows` pure function, separated from your rendering component, with at least a couple of comparator types (string and number at minimum; add date if your dataset has one).
- The memoization wired up, with a temporary counter proving it isn't over-firing.

Verify: sort a numeric column and confirm `9` sorts before `10` (proves you're not string-sorting). Filter down to a small subset while sitting on page 3, and confirm you land on a valid page instead of an empty grid. Clear the filter and confirm the original row order/count is fully restored (proves the source array was never mutated).

## Pitfalls

- **Mutating with `array.sort()` on the source array.** `Array.prototype.sort()` sorts in place and returns the same reference - if you call it directly on `sourceData` you've now permanently reordered your source of truth. Always sort a copy: `[...sourceData].sort(...)` or `sourceData.slice().sort(...)`.
- **String-sorting numbers, dates, or currency.** Covered above, but it's the single most common bug in hand-rolled tables. If a sort "mostly works but looks weird past 9 or past 99," this is almost certainly why.
- **Filtering/sorting on the formatted display string instead of the raw value.** Formatted currency, padded IDs, and localized dates all sort or filter incorrectly compared to their raw values. Always derive from the accessor's raw value; only use the formatter for what's painted on screen.
- **Forgetting to reset the page on filter change**, leaving users staring at a blank grid that looks broken but isn't.
- **Recomputing without memoization** and only noticing the jank once the dataset or the filter complexity grows - profile this early, not after a user complains.
- **Case-sensitive default string sorting** (`"Zebra"` before `"apple"`) shipped as "sort A-Z" - use a locale-aware/case-insensitive comparator (e.g., compare lowercased strings, or use `localeCompare`) for anything user-facing.
- **Not handling `null`/`undefined` consistently** across comparators - decide once whether missing values sort first or last, and apply it everywhere, or sorting will feel randomly broken column to column.
- **Confusing this lesson's ceiling with a hard number.** There is no universal row count where client-side sorting "breaks" - it depends on row width, comparator cost, and device. The right instinct is not "count the rows and compare to a magic number," it's "does sorting/filtering still feel instant on the least powerful device you support"; when it doesn't, that's your signal to move server-side, not any specific count.

## Terms used

- **Derived state** - a value computed from other state rather than stored directly; recomputed (or memoized) rather than mutated.
- **Memoization** - caching the result of a computation so it's only redone when its actual inputs change, not on every unrelated re-render.
- **Comparator** - a function `(a, b) -> negative | zero | positive` that defines sort order between two values; passed to `Array.prototype.sort()`.
- **Type-aware sorting** - selecting the comparator based on the column's data type (string, number, date, boolean, currency) instead of relying on JavaScript's default string-based comparison.
- **Stable sort** - a sort where elements that compare equal keep their relative order from before the sort; modern JS engines guarantee `Array.prototype.sort()` is stable.
- **Predicate** - a function returning `true`/`false` used to decide whether a row survives a filter.
- **Pagination (offset-based, client-side)** - slicing an already-in-memory array by `page` and `pageSize`; distinct from server-side offset/cursor pagination in Lesson 5, which slices a query rather than an array.

## Going deeper

- MDN's `Array.prototype.sort()` reference is worth reading once end to end - the default string-coercion behavior and the stability guarantee are both explicitly documented there and worth confirming for whatever JS engine/version you target.
- `Intl.Collator` (and `String.prototype.localeCompare`) is the standard, locale-correct way to compare strings for user-facing sort - reach for it instead of hand-rolling case-insensitive comparisons once you need this to work correctly across locales.
- If your framework has a memoized-selector library (Reselect for Redux, computed refs in Vue, signals in Solid/Angular), read its docs on cache-key/dependency semantics - the failure mode of "memoized but still recomputing every time" is almost always a dependency array that's a new object/array reference on every render rather than a genuinely unchanged value.
- Lesson 4 picks up exactly where this lesson's "ceiling" comment leaves off: why rendering (not deriving) is what actually breaks first, and how windowing fixes the rendering side while this lesson's derivation logic stays valid.

## Check yourself

1. Why should `sortColumn`/`sortDirection`/`filterValues`/`page` live in state, but the actual visible rows should not?
2. A user reports that sorting a "Revenue" column puts $9,000 after $10,000 but before $2,000. What's the most likely root cause, and what's the fix?
3. Why must filtering happen before pagination in the pipeline, not after?
4. What bug appears if you forget to reset `page` to `1` when the filter changes, and why does it look like a "no results" state even when matches exist?
5. Name two concrete signs (one behavioral, one architectural) that a table has outgrown client-side sort/filter/paginate and needs to move server-side.

<details><summary>Answers</summary>

1. The inputs (sort column/direction, filter values, page) are the minimal, non-derivable facts about what the user asked for - they can't be recomputed from anything else, so they must be stored. The visible rows are a pure function of the source data plus those inputs; storing them separately creates a second source of truth that can drift out of sync with the inputs (e.g., you change the filter but forget to recompute rows, or you mutate the row array directly and now sort state and actual order disagree).
2. Revenue is almost certainly being sorted as a string (default `Array.prototype.sort()` behavior), so `"$10,000"` sorts before `"$9,000"` and `"$2,000"` lexicographically. Fix: attach a `type: 'currency'`/`type: 'number'` comparator to that column that compares the raw numeric value, not the formatted display string.
3. If you paginate first, you're only filtering the rows already sliced onto the current page - the full dataset's matches on other pages are invisible, so the filter appears to miss results that actually exist elsewhere in the source array. Filtering must narrow the full dataset before pagination slices a window out of it.
4. If the user is on page 5 and the filter narrows the result set to 2 pages, page 5 no longer exists - `slice()` on a too-short array returns an empty result, so the grid renders with zero rows even though the filter matched plenty of data. It looks identical to a genuine "no results" empty state, which is exactly why it's confusing - the fix is to clamp/reset `page` whenever the filtered count changes.
5. Behavioral: sorting or filtering starts to visibly lag or stutter on typical/lower-end hardware, even after memoization is confirmed working. Architectural: the full dataset can no longer be fetched and held in memory up front at all (it's too large, or it's inherently unbounded/growing), which means there's no "source array" to derive from client-side in the first place - the server has to do the narrowing.

</details>

## TL;DR

- Sort/filter/paginate are **pure derivations** from state, not stored state themselves - keep only the inputs (`sortState`, `filterValues`, `page`, `pageSize`) in state.
- Never mutate the source array; always derive a fresh (or memoized) copy.
- **Memoize** the derivation so it only recomputes when its actual inputs change, not on every unrelated re-render.
- Pipeline order is fixed: **filter -> sort -> paginate**. Reversing filter and paginate hides real matches.
- Use **type-aware comparators** keyed off each column's declared type, operating on raw values - never sort/filter the formatted display string.
- **Reset the page** to 1 (or clamp it) whenever the filter or page size changes, or users land on a phantom empty page.
- Show counts (`Showing X-Y of Z`) based on the **filtered** total, not the source array length.
- This pattern's ceiling is a feel, not a number: client-side sort/filter/paginate is fine while it stays instant on your least powerful supported device - once it doesn't, or the full dataset can't live in memory at all, move to server-driven data (Lesson 5).
