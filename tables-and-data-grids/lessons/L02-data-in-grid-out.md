# Data In, Grid Out
> A grid is a pure function: `render(data, columns) -> rows on screen`. Nothing else should be able to change what the data means.

**Tier:** 2/10 - Data In, Grid Out | **Lesson handle:** `data-in-grid-out`

## Intuition

You already know the semantic skeleton — `table`, `thead`, `tbody`, `th scope`. Now put something real inside it: an array of objects from an API, rendered as rows, with columns that know how to label themselves and format their own cells.

The temptation at this stage is to write a table that's really a spreadsheet transcription: loop over the array, loop over `Object.keys(row)`, print whatever's there. That works for a demo and fails the moment a real API hands you a `createdAt` timestamp in UTC epoch milliseconds, a `priceCents` integer, or a `status` enum a designer wants shown as a colored pill. You end up formatting inline, in the JSX, mixed with the data itself — and six months later nobody can find the one place that decides how a date looks, because there are forty places.

The fix is a small but permanent architectural decision: **separate the data from the description of how to display it.** The data array stays exactly what the server or store gave you. A second, independent structure — the column definitions — describes each column: what to read, what to call it, how to format it, maybe how to sort or align it. The render function just walks columns × rows and asks each column, "given this row, what do you show?" The column never touches the row object; it only reads from it and returns a string or a React node.

This is the same idea as separating a template from its data in any templating system, just applied to grids. Once you have it, everything later in this ladder — sorting, filtering, virtualization, server-driven paging, inline editing — hangs off the same two structures without a rewrite.

## What's actually happening

Two structures, two jobs:

**Rows** — an array of plain data objects. This is your source of truth. It is never mutated for display purposes. If the API says `{ id: 42, priceCents: 129900, createdAt: 1752447600000 }`, that's what stays in the array, untouched, forever (or until the real underlying data changes, e.g. after a save).

**Columns** — an array of column definitions, each one a small object describing a single vertical slice of the grid:

- an **accessor** — how to pull the raw value out of a row (`row => row.priceCents`, or just the key `"priceCents"`)
- a **header** — the human label (`"Price"`)
- a **formatter** (sometimes called `render` or `cell`) — a pure function that takes the raw value (and often the whole row) and returns what to display (`cents => "$" + (cents / 100).toFixed(2)`)
- optionally: alignment, width, a stable **id** for the column itself

The render loop is then genuinely mechanical:

```
for each row:
  for each column:
    raw = column.accessor(row)
    display = column.formatter ? column.formatter(raw, row) : raw
    <td>{display}</td>
```

Nothing in that loop knows what a "price" or a "date" is. All the domain knowledge lives in the column definitions, which is exactly where you want it — inspectable, testable in isolation, and reusable if a second grid needs the same column.

The other half of "grid out" is **row identity**. React (and every virtualization/diffing library downstream in this ladder) needs a stable, unique `key` per row that does not change across re-renders, sorts, or filters. The row's index in the array is *not* that key — if the array gets sorted or filtered, index 3 might now hold a different row, and React will happily reuse the DOM node for the wrong data (stale focus state, wrong checkbox checked, form inputs bleeding between rows). The key has to come from the data itself: a database id, a UUID, something that identifies *this row's identity*, not its current position.

```mermaid
flowchart TD
    A["Rows: raw data array<br/>(never mutated for display)"] --> C{"Render loop"}
    B["Columns: accessor + header + formatter<br/>(the display contract)"] --> C
    C --> D["Cell = formatter(accessor(row), row)"]
    D --> E["DOM row, keyed by row.id<br/>— not by array index"]
```
**Takeaway: rows carry truth, columns carry presentation, and the row's own id — never its position — is what React uses to track it.**

Why "never mutated for display" matters concretely: if you format `priceCents` into `"$1,299.00"` and store that string back onto the row object, you've destroyed the number. Now sorting by price has to re-parse a currency string (locale-dependent, fragile), filtering "price > 1000" is a string comparison bug waiting to happen, and if the row gets edited and re-saved, you might round-trip the formatted string back to the server. Formatting is a read-time transformation, computed fresh every render, discarded after paint. It is not persisted, not cached onto the row, not mutated in place.

> **Common misconception:** "I'll just add a `displayPrice` field onto each row object once, so I don't reformat it every render." This looks like a reasonable memoization instinct, but it conflates two different objects with different lifecycles. The row is your model; the formatted string is a view artifact. The moment you write `row.displayPrice = ...`, you've made the row mutable and display-dependent — locale changes, a "compact vs. expanded" toggle, or a second grid showing the same rows with different formatting all become impossible without either duplicating rows or fighting your own cache. If formatting is genuinely expensive, memoize the *formatter's output* keyed by the raw value and locale — don't write it onto the row.

## The workflow (copy this)

1. **Get your data array.** Don't touch it. If it needs cleaning (e.g. coercing a string number to a real number, because sorting will need real numbers later), do that once at the boundary where data enters your app — not inside the render loop, and not by mutating the array you were handed. Produce a new array if transformation is needed.
2. **Define your columns as data, not JSX.** Each column is an object: `{ id, header, accessor, formatter? }`. Keep this array outside the component render (module scope, or `useMemo` if it depends on props) so it isn't recreated every render for no reason.
3. **Pick the row key first, before writing any render code.** Ask: "what field uniquely and stably identifies a row, independent of its position or its current field values?" Usually an id from the backend. If the data genuinely has no id (rare — flag it as a data-modeling gap upstream rather than papering over it with index), use a stable composite of fields that will not change, never the array index.
4. **Write the render as two nested loops, columns inside rows** (or rows inside columns if you're doing virtualized columns later — for now, rows outside is simplest and matches reading order). The row's `key` prop is the id from step 3. Each cell calls the column's formatter; nothing else formats.
5. **Verify formatting is pure and non-mutating**: run the same row through the same formatter twice, confirm the row object is `===` identical before and after (no fields added, no fields changed). This is the property test that matters most here — not because you need a testing framework at this rung, but because it's the discipline check.
6. **Confirm keys are stable under reorder.** Manually shuffle the array (or apply a `.sort()` on a copy) and re-render; the same logical row should keep its DOM identity. If you're using React DevTools, you can literally watch component instances persist across the reorder instead of remounting.

## Produce the artifact

Build a small, real grid — not a toy with three fake columns. Use a dataset with at least one numeric field, one date/timestamp field, and one enum/status field, so you're forced to write three different formatters. A product list or an order list works well:

```
type Row = {
  id: string;              // stable identity — never derived from position
  name: string;
  priceCents: number;      // raw number, not a formatted string
  createdAt: number;       // epoch ms, not a display string
  status: "active" | "archived" | "pending";
};
```

Column definitions, kept separate from any component:

```js
const columns = [
  {
    id: "name",
    header: "Name",
    accessor: (row) => row.name,
  },
  {
    id: "price",
    header: "Price",
    accessor: (row) => row.priceCents,
    formatter: (cents) => `$${(cents / 100).toFixed(2)}`,
  },
  {
    id: "createdAt",
    header: "Created",
    accessor: (row) => row.createdAt,
    formatter: (ms) => new Date(ms).toLocaleDateString(),
  },
  {
    id: "status",
    header: "Status",
    accessor: (row) => row.status,
    formatter: (status) => status[0].toUpperCase() + status.slice(1),
  },
];
```

Render function, mechanical and column-agnostic:

```jsx
function Grid({ rows, columns }) {
  return (
    <table>
      <caption>Orders</caption>
      <thead>
        <tr>
          {columns.map((col) => (
            <th key={col.id} scope="col">{col.header}</th>
          ))}
        </tr>
      </thead>
      <tbody>
        {rows.map((row) => (
          <tr key={row.id}>
            {columns.map((col) => {
              const raw = col.accessor(row);
              const display = col.formatter ? col.formatter(raw, row) : raw;
              return <td key={col.id}>{display}</td>;
            })}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

Notice what's *not* in this component: no `if (col.id === "price")` branching, no date-formatting logic, no knowledge of what a "status" is. Add a fifth column tomorrow and this component doesn't change at all — only the `columns` array grows. That's the artifact: prove to yourself that adding or reordering a column is a one-line change to a data array, never a change to render logic.

As a stretch check, try rendering the *same* `rows` array through a *second*, differently-configured `columns` array (say, a compact view with only name and price). If that's a five-minute exercise, you've built the separation correctly.

## Pitfalls

- **Formatting inline in JSX.** `<td>${(row.priceCents / 100).toFixed(2)}</td>` scattered across the render method means every place that shows a price can drift out of sync (one shows cents rounded, another doesn't), and there's no single place to fix a currency bug.
- **Mutating rows to cache a formatted value.** Covered above — it silently converts your model into a view model and breaks sorting/filtering/round-tripping later in the ladder.
- **Using array index as the React key.** Fine for a static list that never reorders or filters, actively wrong for a grid, which by rung 3 will sort and filter constantly. Index-as-key bugs are notorious because they don't crash — they just quietly attach the wrong row's state (a focused input, an expanded row, a checkbox) to the wrong data after a reorder.
- **Formatters that aren't pure.** A formatter that reads `Date.now()`, or mutates a module-level counter, or depends on render order, will produce inconsistent output between renders and make memoization (coming later) impossible to reason about.
- **Conflating accessor and formatter.** If the accessor does the formatting (`row => "$" + row.priceCents / 100`), you've lost the raw value for anything downstream that needs it as a number — a sort comparator, a filter predicate, an export to CSV. Keep "get the value" and "make it presentable" as two separate steps even when it feels like overkill for a two-column demo; the separation pays for itself at rung 3.
- **Recreating the columns array every render with new formatter closures.** Not incorrect, but wasteful and it defeats `React.memo` on cells. Define columns outside the component, or `useMemo` them if they depend on props (e.g. a locale prop).
- **Skipping `scope="col"` and `caption` because "this lesson is about data now, not semantics."** The semantic skeleton from rung 1 doesn't get to lapse just because you're focused on the data layer — a screen reader user needs both at once, always.

## Terms used

- **Row** — one record of the underlying data array; the unit of truth, keyed by a stable identity field.
- **Column definition** — a description of one vertical slice of the grid: id, header label, accessor, optional formatter. Data, not markup.
- **Accessor** — a pure function (or key) that reads the raw value for a column out of a row, without transforming it for display.
- **Formatter** (also called `render` or `cell` in many grid libraries) — a pure function that turns a raw value into a displayable string or node. Runs at render time, produces nothing persisted.
- **Row key / row identity** — the stable, unique value (usually a database id) used to key each row's DOM/component instance, so it survives sorting, filtering, and reordering without losing state.
- **Derived / view state** — anything computed from the source data for display purposes, which must never be written back onto the source data.

## Going deeper

- Most production grid libraries (TanStack Table, AG Grid, MUI DataGrid) formalize exactly this split as their core API — a `columns` config plus a `data` array — because it's the only architecture that scales to sorting, virtualization, and editing without a rewrite at every rung. Skimming any of their "column definitions" docs pages will show you the same three ideas (accessor, header, cell renderer) with different names.
- The general principle here — "never derive display state by mutating the model" — is the same discipline behind `useMemo`-based selectors in Redux/Zustand-style state management, and behind the classic MVC advice to keep the view a pure function of the model. If that phrase is new to you, it's worth internalizing outside the context of tables too.
- Worth sitting with: why does a formatter sometimes need the *whole row*, not just the raw value (e.g. formatting a "days remaining" column needs both `dueDate` and today's date, or a currency column needs both `amount` and a `currencyCode` field on the same row)? That's why the formatter signature above takes `(raw, row)` — the raw value covers the common case, the full row covers the cross-field case.

## Check yourself

<details><summary>Answers</summary>

1. **Why can't you use a row's array index as its React key in a grid?**
   Because the index reflects position, not identity. Once the array is sorted, filtered, or reordered, the same index points at a different row, and React reuses the existing DOM/component state (focus, checked state, expanded state) for what is now a different logical row.

2. **What's wrong with writing `row.displayPrice = formatPrice(row.priceCents)` once and reusing it?**
   It mutates the source-of-truth row with a view artifact, coupling the model to one particular display format (locale, currency, compact vs. expanded) and making the raw numeric value unavailable to sorting, filtering, or export logic that needs the number, not the string.

3. **What are the two separate jobs a column definition has to do, and why keep them as two separate functions instead of one?**
   The accessor reads the raw value from a row; the formatter turns that raw value into a display string/node. Keeping them separate preserves access to the untransformed value for anything downstream (sort comparators, filter predicates, CSV export) that needs the real number/date/enum, not its rendered form.

4. **A formatter needs to show "3 days left" from a `dueDate` field. What does its signature need to look like, and why?**
   It needs `(raw, row) => ...` — or more precisely, access to today's date as well as `dueDate` — because "days remaining" isn't derivable from `dueDate` alone; it's a relationship between the row's field and something outside the row (the current date), which is exactly why formatters take the row, not just the raw value, when a column needs cross-field or external context.

5. **If you added a "compact view" toggle that hides two columns, what should change in the code, and what shouldn't?**
   Only the `columns` array passed to the render function should change (fewer entries). The render loop itself, the row data, and the other columns' definitions should be completely untouched — that's the test of whether the separation is real.

</details>

## TL;DR

- A grid is `render(rows, columns)`: rows are the source of truth, columns are the display contract. Keep them as two separate structures.
- Column definition = accessor (get raw value) + header (label) + formatter (raw → display). Never merge accessor and formatter into one step.
- Formatters are pure and run at render time. Never write a formatted value back onto the row — that turns your model into a stale view cache.
- Row identity for keys must come from the data (an id), never from array position — position changes under sort/filter/reorder, identity doesn't.
- Define `columns` outside the render path (module scope or memoized) so formatter closures aren't recreated every render.
- Adding, removing, or reordering a column should be a one-line edit to the `columns` array — if it requires touching the render loop, the separation isn't real yet.
- This split is what every later rung (sort, filter, virtualization, server-driven data, inline editing) builds on without a rewrite.
