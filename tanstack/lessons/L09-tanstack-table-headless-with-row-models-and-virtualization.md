# TanStack Table: Headless Row Models and Virtualization
> **Own the markup, lease the logic**: compose a data grid feature-by-feature by opting into row models, then keep 50 000 rows smooth with TanStack Virtual.

**Tier:** Advanced  ·  **Lesson handle:** Build a data grid with sortable, filterable, paginated columns wired to URL state from rung 8, then switch it to manual server-side mode and virtualize a 50k-row variant with TanStack Virtual.

---

## Intuition

Picture the difference between buying a kitchen appliance and hiring a sous-chef.

A kitchen appliance (a traditional table component like AG Grid Community or a simple `<DataTable>`) ships with a fixed chassis. The knobs are where the manufacturer put them. You can change the colour of the knobs, maybe swap a blade, but the housing is not yours. When the appliance does not do quite what you need, you fight it.

TanStack Table is the sous-chef. They handle the knife work — sorting, filtering, pagination, grouping, column pinning, row selection — but you decide what the kitchen looks like. You own every `<tr>`, every `<th>`, every `<td>`. The sous-chef hands you a tray of prepared ingredients in exactly the right order; you plate them however you like.

The sous-chef analogy extends further: you can tell them to ignore certain prep steps. "Don't pre-sort the vegetables — the restaurant is supplying them pre-sorted from the farm." That's the `manual*` flags for server-side mode. The table instance stops doing client-side work for those features and instead calls your state handlers so you can fire a server request.

TanStack Virtual then layers on top as a separate sous-chef for rendering. Its one job: when you have ten thousand rows on the tray, only bring the ones that fit on the counter (the viewport) into the kitchen at any moment.

---

## What's actually happening

### The table instance

`useReactTable` returns a **table instance** — a stable object that holds all derived state and all the row/column/header accessors you need to render. You configure it once with `useReactTable({ data, columns, ...features })` and then pull everything out of the instance to build your markup.

```ts
const table = useReactTable({
  data,
  columns,
  state: { sorting, columnFilters, pagination },
  onSortingChange: setSorting,
  onColumnFiltersChange: setColumnFilters,
  onPaginationChange: setPagination,
  getCoreRowModel: getCoreRowModel(),
  getSortedRowModel: getSortedRowModel(),
  getFilteredRowModel: getFilteredRowModel(),
  getPaginationRowModel: getPaginationRowModel(),
})
```

Nothing renders from this call. It returns data structures. Your JSX loops over `table.getHeaderGroups()`, `table.getRowModel().rows`, etc.

### Column definitions

Column definitions are plain objects (or the result of the `columnHelper` factory). The two accessor forms are:

- `accessorKey: 'firstName'` — reads `row.firstName` from your data object.
- `accessorFn: (row) => row.address.city` — arbitrary derivation for nested or computed values.

Both accept `header` (string or render function) and `cell` (render function). You can also add `enableSorting`, `enableColumnFilter`, `size`, and more per column.

```ts
import { createColumnHelper } from '@tanstack/react-table'

type Employee = { id: number; name: string; department: string; salary: number }
const helper = createColumnHelper<Employee>()

const columns = [
  helper.accessor('id', { header: 'ID', enableSorting: false }),
  helper.accessor('name', { header: 'Name' }),
  helper.accessor('department', { header: 'Dept' }),
  helper.accessor('salary', {
    header: 'Salary',
    cell: (info) => `$${info.getValue().toLocaleString()}`,
  }),
]
```

### The row-model pipeline

Row models are opt-in processing stages. You opt in by importing a factory and calling it inside `useReactTable`. The pipeline runs left to right:

```
getCoreRowModel → getFilteredRowModel → getSortedRowModel → getPaginationRowModel
```

Each stage produces a new array of rows. Calling `table.getRowModel()` returns the **last** stage that was registered. If you registered `getPaginationRowModel`, you get back only the rows for the current page, already filtered and sorted. If you only registered `getCoreRowModel`, you get back all rows, unprocessed.

This is why the import list in your table file is a direct map of which features you are paying for. No import, no work, no bundle cost.

```mermaid
flowchart TD
  A[Raw data + columns] --> B["getCoreRowModel (mandatory)"]
  B --> C{"getFilteredRowModel registered?"}
  C -->|yes| D[Apply column filters]
  C -->|no| E{"getSortedRowModel registered?"}
  D --> E
  E -->|yes| F[Apply sorting]
  E -->|no| G{"getPaginationRowModel registered?"}
  F --> G
  G -->|yes| H[Slice to current page]
  G -->|no| I[table.getRowModel returns these rows]
  H --> I
```

*Every stage is opt-in; the pipeline always runs core → filter → sort → paginate in that order, skipping any stage you never registered.*

### Controlled state and `onXxxChange`

TanStack Table follows the same controlled/uncontrolled pattern as React inputs. If you pass `state.sorting`, the table uses it. If you also pass `onSortingChange`, the table calls it when the user clicks a column header. You close the loop by wiring the handler to a `useState` (client-side) or a URL search param setter (as you built in rung 8).

```ts
const [sorting, setSorting] = useState<SortingState>([])
// wire: onSortingChange: setSorting
```

For URL state from rung 8, `setSorting` becomes a function that serializes the new state into a search param and calls `navigate`.

### `manual*` flags for server-side mode

When the server owns sorting/filtering/pagination, you pass:

```ts
manualSorting: true,
manualFiltering: true,
manualPagination: true,
pageCount: totalPagesFromServer,   // required when manualPagination is true
```

With these flags set, the table skips running the corresponding row models on your client data. Instead, `onSortingChange` / `onColumnFiltersChange` / `onPaginationChange` fire as usual — but the expectation is that you use those new state values to re-fetch from the server and pass the pre-sorted, pre-filtered results back as `data`. The table trusts that `data` is already correct and just renders it.

### `flexRender`

`flexRender(component, props)` is a tiny utility that handles the two forms a header/cell definition can take: a plain string, or a React component/function. Without it you would need to branch yourself. With it, both work:

```tsx
// header is 'Name' (string) or ({ column }) => <span>Name</span> (component)
flexRender(header.column.columnDef.header, header.getContext())
```

### TanStack Virtual — `useVirtualizer`

`@tanstack/react-virtual` is a completely separate package from `@tanstack/react-table`. It knows nothing about table concepts; it only knows about a scrollable container and a list of items with sizes.

```ts
import { useVirtualizer } from '@tanstack/react-virtual'

const rowVirtualizer = useVirtualizer({
  count: rows.length,           // total number of items
  getScrollElement: () => parentRef.current,  // the scrollable DOM node
  estimateSize: () => 48,       // initial estimate per item (px)
  overscan: 5,                  // extra items above/below viewport
})
```

Key derived values:

- `rowVirtualizer.getTotalSize()` — the total pixel height of all items combined. Set this as the height of your inner container so the scrollbar is the right size.
- `rowVirtualizer.getVirtualItems()` — only the items currently visible (plus overscan). Each has `index`, `start` (px offset from top), and `size`.

For fixed-height rows, `estimateSize` is all you need. For dynamic row heights, pass `measureElement` — the virtualizer calls it after mounting each item to measure the real DOM height and correct its layout.

---

## The workflow (copy this)

**Goal:** a sortable, filterable, paginated employee table wired to URL search params, with a second mode that virtualizes 50 000 rows.

```
1. Install packages          → verify imports resolve
2. Define column defs        → verify TypeScript infers row type
3. Wire controlled state     → verify URL changes on sort/filter
4. Build the markup          → verify table renders with real data
5. Add pagination controls   → verify page navigation works
6. Switch to manual* mode    → verify server requests fire on state change
7. Add useVirtualizer        → verify only ~20 rows are in the DOM at once
```

### Step 1 — Install

```bash
npm install @tanstack/react-table @tanstack/react-virtual
```

### Step 2 — Column definitions

Create `columns.ts`. Use `createColumnHelper<YourType>()` for full type safety. Define `accessorKey` for flat fields, `accessorFn` for nested/computed ones. Add a `cell` renderer for any formatted column (currency, date, badge).

### Step 3 — Controlled state from URL (rung 8 integration)

Pull sorting, column filters, and pagination out of search params via your TanStack Router `useSearch` hook. Write setters that call `navigate({ search: (prev) => ({ ...prev, sort: newSorting }) })`. Pass these to `onSortingChange` / `onColumnFiltersChange` / `onPaginationChange`.

### Step 4 — Call `useReactTable` and build markup

Register exactly the row models you need. Loop `table.getHeaderGroups()` for `<thead>`, `table.getRowModel().rows` for `<tbody>`. Use `flexRender` everywhere a column def can be either a string or a component.

### Step 5 — Pagination controls

Expose `table.getCanPreviousPage()`, `table.previousPage()`, `table.nextPage()`, `table.getCanNextPage()`, `table.getPageCount()`, `table.getState().pagination.pageIndex`.

### Step 6 — Flip to server-side mode

Add `manualSorting`, `manualFiltering`, `manualPagination: true` and `pageCount`. In your TanStack Query `useQuery`, include `sorting`, `columnFilters`, and `pagination` from URL state in the query key. The URL change triggers a re-fetch automatically.

### Step 7 — Virtualize

Wrap the `<tbody>` content. Give the scroll container a fixed height and `overflow-y: auto`. Inside, render one absolutely positioned container at `getTotalSize()` height. Map over `getVirtualItems()`, absolutely positioning each row at `virtualRow.start`.

---

## Produce the artifact

Below is a complete, working skeleton. Fill in the blanks marked `// TODO`.

### `columns.ts`

```ts
import { createColumnHelper } from '@tanstack/react-table'

export type Employee = {
  id: number
  name: string
  department: string
  salary: number
  hiredAt: string
}

const helper = createColumnHelper<Employee>()

export const columns = [
  helper.accessor('id', {
    header: 'ID',
    enableSorting: false,
    enableColumnFilter: false,
    size: 60,
  }),
  helper.accessor('name', {
    header: 'Name',
  }),
  helper.accessor('department', {
    header: 'Department',
  }),
  helper.accessor('salary', {
    header: 'Salary',
    cell: (info) => `$${info.getValue().toLocaleString()}`,
  }),
  helper.accessor('hiredAt', {
    header: 'Hired',
    cell: (info) => new Date(info.getValue()).toLocaleDateString(),
    enableColumnFilter: false,
  }),
]
```

### `EmployeeTable.tsx` — client-side mode

```tsx
import React, { useState, useRef } from 'react'
import {
  useReactTable,
  getCoreRowModel,
  getSortedRowModel,
  getFilteredRowModel,
  getPaginationRowModel,
  flexRender,
  type SortingState,
  type ColumnFiltersState,
  type PaginationState,
} from '@tanstack/react-table'
import { columns, type Employee } from './columns'

interface Props {
  data: Employee[]
}

export function EmployeeTable({ data }: Props) {
  const [sorting, setSorting] = useState<SortingState>([])
  const [columnFilters, setColumnFilters] = useState<ColumnFiltersState>([])
  const [pagination, setPagination] = useState<PaginationState>({
    pageIndex: 0,
    pageSize: 20,
  })

  const table = useReactTable({
    data,
    columns,
    state: { sorting, columnFilters, pagination },
    onSortingChange: setSorting,
    onColumnFiltersChange: setColumnFilters,
    onPaginationChange: setPagination,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
    getFilteredRowModel: getFilteredRowModel(),
    getPaginationRowModel: getPaginationRowModel(),
  })

  return (
    <div>
      {/* Filter inputs — one per filterable column */}
      <div style={{ display: 'flex', gap: 8, marginBottom: 8 }}>
        {table.getLeafColumns()
          .filter((col) => col.getCanFilter())
          .map((col) => (
            <input
              key={col.id}
              placeholder={`Filter ${col.id}…`}
              value={(col.getFilterValue() as string) ?? ''}
              onChange={(e) => col.setFilterValue(e.target.value)}
            />
          ))}
      </div>

      <table style={{ width: '100%', borderCollapse: 'collapse' }}>
        <thead>
          {table.getHeaderGroups().map((headerGroup) => (
            <tr key={headerGroup.id}>
              {headerGroup.headers.map((header) => (
                <th
                  key={header.id}
                  style={{ width: header.getSize(), cursor: header.column.getCanSort() ? 'pointer' : 'default' }}
                  onClick={header.column.getToggleSortingHandler()}
                >
                  {flexRender(header.column.columnDef.header, header.getContext())}
                  {header.column.getIsSorted() === 'asc' ? ' ▲'
                    : header.column.getIsSorted() === 'desc' ? ' ▼'
                    : null}
                </th>
              ))}
            </tr>
          ))}
        </thead>
        <tbody>
          {table.getRowModel().rows.map((row) => (
            <tr key={row.id}>
              {row.getVisibleCells().map((cell) => (
                <td key={cell.id}>
                  {flexRender(cell.column.columnDef.cell, cell.getContext())}
                </td>
              ))}
            </tr>
          ))}
        </tbody>
      </table>

      {/* Pagination controls */}
      <div style={{ display: 'flex', gap: 8, marginTop: 8 }}>
        <button onClick={() => table.previousPage()} disabled={!table.getCanPreviousPage()}>
          Prev
        </button>
        <span>
          Page {table.getState().pagination.pageIndex + 1} of {table.getPageCount()}
        </span>
        <button onClick={() => table.nextPage()} disabled={!table.getCanNextPage()}>
          Next
        </button>
        <select
          value={table.getState().pagination.pageSize}
          onChange={(e) => table.setPageSize(Number(e.target.value))}
        >
          {[10, 20, 50, 100].map((n) => (
            <option key={n} value={n}>{n} / page</option>
          ))}
        </select>
      </div>
    </div>
  )
}
```

### `EmployeeTableServer.tsx` — server-side mode with URL state

```tsx
import React from 'react'
import { useSearch, useNavigate } from '@tanstack/react-router'
import { useQuery } from '@tanstack/react-query'
import {
  useReactTable,
  getCoreRowModel,
  flexRender,
  type SortingState,
  type ColumnFiltersState,
  type PaginationState,
} from '@tanstack/react-table'
import { columns } from './columns'

async function fetchEmployees(opts: {
  sorting: SortingState
  columnFilters: ColumnFiltersState
  pagination: PaginationState
}) {
  // TODO: serialize opts into query string and fetch from your API
  const res = await fetch(`/api/employees?${new URLSearchParams({
    page: String(opts.pagination.pageIndex),
    pageSize: String(opts.pagination.pageSize),
    sort: JSON.stringify(opts.sorting),
    filters: JSON.stringify(opts.columnFilters),
  })}`)
  return res.json() as Promise<{ rows: any[]; pageCount: number }>
}

export function EmployeeTableServer() {
  // URL state from rung 8 — TODO: define your route's validateSearch schema
  const search = useSearch({ from: '/employees' })
  const navigate = useNavigate({ from: '/employees' })

  const sorting: SortingState = search.sort ?? []
  const columnFilters: ColumnFiltersState = search.filters ?? []
  const pagination: PaginationState = {
    pageIndex: search.page ?? 0,
    pageSize: search.pageSize ?? 20,
  }

  const { data } = useQuery({
    queryKey: ['employees', sorting, columnFilters, pagination],
    queryFn: () => fetchEmployees({ sorting, columnFilters, pagination }),
    placeholderData: (prev) => prev,   // keep previous page visible while loading
  })

  const table = useReactTable({
    data: data?.rows ?? [],
    columns,
    // --- server owns sorting/filtering/pagination ---
    manualSorting: true,
    manualFiltering: true,
    manualPagination: true,
    pageCount: data?.pageCount ?? -1,
    // ------------------------------------------------
    state: { sorting, columnFilters, pagination },
    onSortingChange: (updater) => {
      const next = typeof updater === 'function' ? updater(sorting) : updater
      navigate({ search: (prev: any) => ({ ...prev, sort: next, page: 0 }) })
    },
    onColumnFiltersChange: (updater) => {
      const next = typeof updater === 'function' ? updater(columnFilters) : updater
      navigate({ search: (prev: any) => ({ ...prev, filters: next, page: 0 }) })
    },
    onPaginationChange: (updater) => {
      const next = typeof updater === 'function' ? updater(pagination) : updater
      navigate({ search: (prev: any) => ({ ...prev, page: next.pageIndex, pageSize: next.pageSize }) })
    },
    getCoreRowModel: getCoreRowModel(),
    // No getSortedRowModel / getFilteredRowModel / getPaginationRowModel here —
    // the server already applied those.
  })

  return (
    <table>
      <thead>
        {table.getHeaderGroups().map((hg) => (
          <tr key={hg.id}>
            {hg.headers.map((h) => (
              <th key={h.id} onClick={h.column.getToggleSortingHandler()}>
                {flexRender(h.column.columnDef.header, h.getContext())}
                {h.column.getIsSorted() === 'asc' ? ' ▲' : h.column.getIsSorted() === 'desc' ? ' ▼' : null}
              </th>
            ))}
          </tr>
        ))}
      </thead>
      <tbody>
        {table.getRowModel().rows.map((row) => (
          <tr key={row.id}>
            {row.getVisibleCells().map((cell) => (
              <td key={cell.id}>{flexRender(cell.column.columnDef.cell, cell.getContext())}</td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  )
}
```

### `EmployeeTableVirtual.tsx` — virtualized 50k-row variant

```tsx
import React, { useRef } from 'react'
import {
  useReactTable,
  getCoreRowModel,
  getSortedRowModel,
  flexRender,
  type SortingState,
} from '@tanstack/react-table'
import { useVirtualizer } from '@tanstack/react-virtual'
import { columns, type Employee } from './columns'

interface Props {
  data: Employee[]          // 50 000 rows passed in
  sorting: SortingState
  onSortingChange: (s: SortingState) => void
}

export function EmployeeTableVirtual({ data, sorting, onSortingChange }: Props) {
  const table = useReactTable({
    data,
    columns,
    state: { sorting },
    onSortingChange,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
    // No pagination — we virtualize all rows instead
  })

  const rows = table.getRowModel().rows

  // The scrollable container
  const parentRef = useRef<HTMLDivElement>(null)

  const rowVirtualizer = useVirtualizer({
    count: rows.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 48,    // px per row — must match your CSS row height
    overscan: 8,
  })

  const virtualItems = rowVirtualizer.getVirtualItems()
  const totalHeight = rowVirtualizer.getTotalSize()

  return (
    <div>
      {/* Sortable headers — outside the scroll container so they stay visible */}
      <table style={{ width: '100%', borderCollapse: 'collapse' }}>
        <thead>
          {table.getHeaderGroups().map((hg) => (
            <tr key={hg.id}>
              {hg.headers.map((h) => (
                <th
                  key={h.id}
                  style={{ cursor: h.column.getCanSort() ? 'pointer' : 'default', width: h.getSize() }}
                  onClick={h.column.getToggleSortingHandler()}
                >
                  {flexRender(h.column.columnDef.header, h.getContext())}
                  {h.column.getIsSorted() === 'asc' ? ' ▲' : h.column.getIsSorted() === 'desc' ? ' ▼' : null}
                </th>
              ))}
            </tr>
          ))}
        </thead>
      </table>

      {/* Scrollable body */}
      <div
        ref={parentRef}
        style={{ height: 600, overflowY: 'auto' }}
      >
        {/* Full-height inner div — gives the scrollbar the right total size */}
        <div style={{ height: totalHeight, position: 'relative' }}>
          <table style={{ width: '100%', borderCollapse: 'collapse', position: 'absolute', top: 0 }}>
            <tbody>
              {virtualItems.map((virtualRow) => {
                const row = rows[virtualRow.index]
                return (
                  <tr
                    key={row.id}
                    style={{
                      position: 'absolute',
                      top: virtualRow.start,
                      height: virtualRow.size,
                      width: '100%',
                      display: 'flex',
                    }}
                  >
                    {row.getVisibleCells().map((cell) => (
                      <td key={cell.id} style={{ flex: 1 }}>
                        {flexRender(cell.column.columnDef.cell, cell.getContext())}
                      </td>
                    ))}
                  </tr>
                )
              })}
            </tbody>
          </table>
        </div>
      </div>

      <p style={{ fontSize: 12, color: '#888' }}>
        Showing {virtualItems.length} of {rows.length} rows in the DOM
      </p>
    </div>
  )
}
```

---

## Pitfalls

### 1. Forgetting to import a row model and wondering why sorting does nothing

**Mistake:** You set `onSortingChange` and see sorting state update in React DevTools, but the rows never reorder.

**Fix:** Make sure `getSortedRowModel: getSortedRowModel()` is in your `useReactTable` config. The table only sorts if the row model is registered. Sorting state changing without the row model is silent — no error, no warning.

---

### 2. Using `manual*` flags with client-side row models

**Mistake:** You pass `manualSorting: true` but also include `getSortedRowModel`. The table skips its client sort, but the model is still imported. Confusing and wasteful.

**Fix:** When you go manual, remove the corresponding row model import. In server-side mode you need only `getCoreRowModel`. The others add bundle weight and will never be called.

---

### 3. Forgetting `pageCount` in manual pagination mode

**Mistake:** `manualPagination: true` is set, but `pageCount` is omitted. `table.getPageCount()` returns `-1` and your pagination controls show "Page 1 of -1".

**Fix:** Always pass `pageCount: data?.pageCount ?? -1` (the `-1` sentinel tells TanStack Table the count is unknown, which you should handle in your UI, e.g., hiding the "last page" control). Once the server responds with a real count, update it.

---

### 4. Virtualizer scroll container has no fixed height

**Mistake:** You set the `parentRef` on a `<div>` with no explicit height. The div expands to match its content, so it never actually scrolls — the whole page scrolls instead.

**Fix:** Always give the scroll container a fixed height (or a `max-height` with `overflow-y: auto`). `height: 600px` is fine to start. The inner `div` at `getTotalSize()` height creates the scroll range.

---

### 5. Mismatching `estimateSize` and actual CSS row height

**Mistake:** You pass `estimateSize: () => 35` but your CSS gives rows `padding: 12px`, making actual rows 48px tall. Items pile up or leave gaps.

**Fix:** For fixed-height rows, match `estimateSize` exactly to your rendered row height. For rows that genuinely vary, use `measureElement` so the virtualizer measures real DOM heights after mount and corrects its layout. Note that dynamic measurement has a brief layout flash on first render — it's a trade-off against the complexity of knowing heights in advance.

---

### 6. Sorting a virtualized table resorts all 50k rows, then virtualizer re-measures

**Mistake:** After sorting, all 50k rows are in a new order, the virtualizer remounts visible items, and you see a flicker or stale positions.

**Fix:** This is expected and unavoidable for client-side sort of large datasets. The solution is to switch to server-side sort (`manualSorting: true`) for datasets that large — request pre-sorted data from the server and only virtualize the result. Client-side sort + virtualization is fine for datasets up to a few thousand rows; beyond that, server-side mode is the right architecture.

---

### 7. Calling `flexRender` without `getContext()`

**Mistake:** `flexRender(cell.column.columnDef.cell, { getValue: cell.getValue })` — you hand-construct the context and miss fields.

**Fix:** Always use `cell.getContext()` and `header.getContext()`. These return a typed, complete context object that includes `table`, `column`, `row`, `cell`, `getValue`, `renderValue`, and more. Constructing it manually means missing some and getting runtime errors when a cell renderer tries to access `row.original`.

---

### 8. Putting `<thead>` inside the virtual scroll container

**Mistake:** The entire `<table>` including headers is inside the scrollable `<div>`, so headers scroll away when the user scrolls down.

**Fix:** Split the table into two: a static `<table>` containing only `<thead>` above the scroll container, and a second `<table>` (or equivalent structure) inside the scroll container for `<tbody>`. You must manually match column widths — use `header.getSize()` / `column.getSize()` with `table.setColumnSizing` to keep them aligned. Alternatively, use CSS `position: sticky; top: 0` on `<thead>` if you can tolerate the stacking-context constraints that brings.

---

## Terms used

**table instance** — the object returned by `useReactTable`. Holds all derived state and exposes methods for rendering headers, rows, and controls.

**column definition (columnDef)** — a plain object that describes one column: how to read its value (`accessorKey` / `accessorFn`), how to render its header and cells, and which features are enabled.

**`accessorKey`** — a `keyof TData` string that tells the column how to read values from each row object.

**`accessorFn`** — a function `(row: TData) => TValue` for derived or nested values that cannot be expressed as a simple key path.

**`createColumnHelper`** — a generic factory that lets TypeScript infer your row type for all columns in one call, eliminating repetitive type annotations.

**row model** — a processing stage that transforms the full array of rows. Each model (core, filtered, sorted, paginated) is opt-in and runs in a fixed pipeline order.

**`getCoreRowModel`** — the mandatory base model; returns all rows in their original order with no processing.

**`getSortedRowModel`** — opt-in model that sorts rows according to `state.sorting`.

**`getFilteredRowModel`** — opt-in model that filters rows according to `state.columnFilters`.

**`getPaginationRowModel`** — opt-in model that slices rows to the current page according to `state.pagination`.

**`flexRender`** — a utility that accepts either a string or a React component/function and renders it safely, used for column headers and cells.

**`SortingState`** — `Array<{ id: string; desc: boolean }>`. Each entry names a column and its direction.

**`ColumnFiltersState`** — `Array<{ id: string; value: unknown }>`. Each entry names a column and its current filter value.

**`PaginationState`** — `{ pageIndex: number; pageSize: number }`.

**`manual*` flags** — `manualSorting`, `manualFiltering`, `manualPagination`. When true, the table skips running the corresponding row model and trusts that the incoming `data` prop is already processed.

**`pageCount`** — required when `manualPagination: true`. The total number of pages the server reports.

**`useVirtualizer`** — the core hook from `@tanstack/react-virtual`. Accepts a count, a scroll element getter, and an `estimateSize` function. Returns a virtualizer object.

**`getTotalSize()`** — virtualizer method that returns the total pixel height of all items. Used to size the inner scroll container so the scrollbar is accurate.

**`getVirtualItems()`** — virtualizer method that returns only the items currently in (or near) the viewport. Each item has `index`, `start` (px from top), and `size`.

**`estimateSize`** — a function `(index: number) => number` that returns the expected pixel height of each item. For fixed-height rows, return a constant. For variable heights, this is an initial estimate; `measureElement` corrects it.

**`overscan`** — the number of extra items rendered above and below the visible area, acting as a buffer against fast scrolling.

**`measureElement`** — an optional virtualizer option that receives a DOM element and returns its measured height. Enables accurate layout for variable-height rows.

---

## Going deeper

**TanStack Table guides to read next:** the official Grouping, Expanding, and Column Pinning guides — each adds one more opt-in row model or column model and follows the same pattern you've now internalized.

**TanStack Virtual examples to study:** the `dynamic` example in the official docs demonstrates `measureElement` with a `ref` callback on each row. The `virtual-infinite` example combines `useInfiniteQuery` with `useVirtualizer` — a natural synthesis of rungs 6, 8, and 9.

**Bridge to rung 10:** You now own three composable systems — Query, Router, and Table — each wired to the same URL state and the same cache. Rung 10 zooms out to ask: how do you architect these together as a coherent system? That means a single typed source of query definitions, explicit invalidation contracts, a deliberate loading strategy that spans router loaders and the Query cache, and a coherent SSR hydration story. The headless, composed stack is not a pile of hooks — it is a designed architecture, and rung 10 shows you how to see it as one.
