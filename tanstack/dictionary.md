# TanStack — Query, Router, Table & the Headless Stack: Dictionary

> Exhaustive, alphabetically sorted glossary of every term of art across the TanStack ecosystem. One bolded term per entry, 1–3 sentences, with a brief example where it helps ground the concept. Verified against TanStack v5 (Query), v1 (Router), v8 (Table), v3 (Virtual), and TanStack Start as of mid-2026. Always cross-check the official docs for exact option names, defaults, and breaking changes.

---

## A

**accessorFn**
A column definition option in TanStack Table that supplies a function `(row) => value` to derive a cell's value from a row object. Use it when the display value requires transformation or when the key is not a simple string property. Example: `accessorFn: (row) => row.firstName + ' ' + row.lastName`.

**accessorKey**
A column definition option in TanStack Table that names a direct key on the row data object to read the cell value from. It is the simpler alternative to `accessorFn` for flat data. Example: `accessorKey: 'email'` reads `row.email`.

**active query**
A query that currently has at least one mounted observer (i.e., a component using `useQuery` is rendered). Active queries are eligible for background refetches triggered by window focus, network reconnect, or interval.

---

## B

**background refetch**
A fetch that runs while the cache already holds (possibly stale) data. TanStack Query serves the cached value immediately to the UI, triggers the fetch in the background, and updates the UI when fresh data arrives — delivering the stale-while-revalidate pattern without a loading spinner.

**built-in row models**
Pre-packaged row-transformation pipelines in TanStack Table (e.g., `getCoreRowModel`, `getSortedRowModel`, `getFilteredRowModel`, `getPaginationRowModel`, `getGroupedRowModel`, `getExpandedRowModel`). You compose only the models you need; unused models add zero overhead.

---

## C

**cacheTime** *(legacy name — renamed `gcTime` in v5)*
The v4 and earlier name for the option that controls how long an inactive query's data stays in memory before garbage collection. In TanStack Query v5 this was formally renamed to `gcTime`; the old name is no longer accepted. See **gcTime**.

**cancelQueries**
A `QueryClient` method — `queryClient.cancelQueries(filters?)` — that calls `AbortController.abort()` on any in-flight fetches matching the filter. Primarily used before an optimistic update so that a concurrent server response cannot overwrite your optimistic state.

**client state**
UI state that lives entirely in the browser and has no server-side source of truth: form drafts, modal open/close flags, selected tabs, etc. TanStack Query deliberately does not manage client state; use React's `useState`/`useReducer` or a client-state library (Zustand, Jotai, Redux) for this.

**code-based routing**
The alternative to file-based routing in TanStack Router: you define your route tree explicitly in TypeScript using `createRootRoute`, `createRoute`, and `createRouter`. Gives full programmatic control at the cost of more boilerplate.

**column def** *(column definition)*
The configuration object that describes a single column in TanStack Table. Contains at minimum an `id` (or `accessorKey` / `accessorFn`) plus optional `header`, `cell`, `footer`, `enableSorting`, `enableFiltering`, etc. Passed as an array to `useReactTable`.

**column visibility**
A TanStack Table feature allowing individual columns to be shown or hidden at runtime via `table.getColumn(id)?.toggleVisibility()` and the `columnVisibility` state key. The table instance exposes `getVisibleLeafColumns()` that respects this state.

---

## D

**data transformations**
The practice of reshaping server data inside `select` (a `useQuery` option) rather than in the component. Example: `select: (data) => data.items.map(normalize)`. The transformed result is what the component receives, while the raw server response is what is cached and compared for structural sharing.

**deferred hydration**
A TanStack Start / TanStack Router pattern where slower data is streamed to the client after the initial HTML flush. Wrap deferred data in `defer()` on the server; on the client, use `Await` (or `React.use`) inside a `Suspense` boundary to consume the promise as it resolves.

**dehydrate**
A TanStack Query function — `dehydrate(queryClient)` — that serializes the in-memory query cache into a plain JSON-safe object. Used on the server to capture prefetched data so it can be sent to the browser as part of the HTML payload or page props.

**dependent query** *(serial query)*
A `useQuery` call whose `enabled` option is set to a boolean derived from the result of another query, so it only fires after the first query succeeds. Example: `enabled: !!userId` ensures the user-detail query waits for `userId` to be available.

**Devtools**
Optional browser overlay (`@tanstack/react-query-devtools`, `@tanstack/router-devtools`) that visualizes the query cache, query states, route tree, and matched params in real time during development. Import and mount conditionally; it tree-shakes out of production builds automatically when you guard it with an env check.

---

## E

**enabled**
A `useQuery` option (boolean or function returning boolean) that, when `false`, prevents the query from running. The query remains in an `idle` / `pending` status rather than fetching. Use for dependent queries, feature flags, or opt-in fetching.

**ensureQueryData**
A `QueryClient` method — `queryClient.ensureQueryData(options)` — that returns cached data immediately if it exists and is not stale, otherwise fetches and awaits fresh data. Unlike `prefetchQuery`, it returns a promise that resolves to the data, making it suitable for route loaders that must block navigation until data is ready.

**error boundary**
A React component class (or library wrapper) that catches render-time errors thrown by its descendant tree and renders a fallback UI. TanStack Query's `useSuspenseQuery` throws errors to the nearest error boundary, giving you a single, declarative place to handle fetch failures.

**error state**
The state a query enters when its `queryFn` throws or rejects. The error is stored on `query.state.error` and exposed as `{ isError: true, error }` to consumers. TanStack Query retries failed queries (default: 3 times with exponential back-off) before settling into the error state.

---

## F

**file-based routing**
A TanStack Router convention where each file under a designated routes directory (e.g., `src/routes/`) automatically becomes a route. The router CLI or Vite plugin scans the directory, generates a typed `routeTree.gen.ts` file, and wires everything together — similar to Next.js App Router or Remix, but framework-agnostic and fully type-safe.

**filter function**
In TanStack Table, a function that determines whether a row matches a filter criterion. Built-ins include `includesString`, `equalsString`, `inNumberRange`, etc. You can supply custom filter functions via `filterFns` on the table options and reference them by name in a column def.

**flexRender**
A TanStack Table utility — `flexRender(component, context)` — that renders a column def's `header`, `cell`, or `footer` property regardless of whether it is a plain string, a React element, or a component function. Calling `cell.column.columnDef.cell` directly would not handle the component case; `flexRender` normalizes all three.

**fresh**
The state of cached query data that has not yet exceeded its `staleTime`. Fresh data is served directly from the cache without triggering a background refetch, even when a new subscriber mounts or the window regains focus.

---

## G

**gcTime** *(garbage collection time)*
A `useQuery` / global option (default: 5 minutes) specifying how long an **inactive** query's cached data is kept in memory after all observers unmount. Once the timer fires, the entry is removed from the cache entirely. Previously called `cacheTime` in v4. Best practice: keep `gcTime` >= `staleTime`.

**getCoreRowModel**
The mandatory row model factory for TanStack Table. It processes the raw data array into the table's internal row structure. Every `useReactTable` call must include `getCoreRowModel: getCoreRowModel()`. All other row models (sorting, filtering, etc.) are layered on top of it.

**getFilteredRowModel**
A TanStack Table row model factory that applies column and global filter state to produce a filtered subset of rows. Add it to `useReactTable` and set `state.columnFilters` or `state.globalFilter` to activate filtering.

**getGroupedRowModel**
A TanStack Table row model factory that groups rows by the columns whose `getGroupedRowModel` grouping is enabled. Produces a nested row structure with aggregate cells.

**getNextPageParam**
A required `useInfiniteQuery` option — a function `(lastPage, allPages, lastPageParam, allPageParams) => nextPageParam | undefined` — that tells the hook how to derive the cursor or page number for the next fetch. Return `undefined` to signal that there are no more pages.

**getPaginationRowModel**
A TanStack Table row model factory that slices rows to a single page based on `state.pagination` (`pageIndex` and `pageSize`). Use this for **client-side** pagination; for server-side pagination, omit this model and handle page slicing on the server.

**getPreviousPageParam**
The mirror of `getNextPageParam` for bidirectional infinite lists. Returns the param needed to fetch the page *before* the first loaded page, enabling prepend-style feeds.

**getSortedRowModel**
A TanStack Table row model factory that sorts rows based on `state.sorting` (an array of `{ id, desc }` objects). Supports multi-column sort automatically.

**global filter**
A TanStack Table feature that applies a single filter value across all columns simultaneously. Set via `state.globalFilter` and processed by `getFilteredRowModel`. Useful for search-box-style filtering.

---

## H

**headless**
An architectural pattern where a library provides all logic, state, and accessibility wiring but zero pre-built markup or styles. TanStack Table, TanStack Virtual, and TanStack Router are all headless — you own 100% of the HTML and CSS, while the library manages the hard parts (sorting logic, virtualization math, type-safe navigation).

**HydrationBoundary**
A TanStack Query component — `<HydrationBoundary state={dehydratedState}>` — that accepts a `dehydrate()`-produced object and injects the serialized queries into the client-side `QueryClient`. Can be nested anywhere in the React tree; multiple boundaries are supported.

---

## I

**inactive query**
A query that has no mounted observers (all components that called `useQuery` for this key have unmounted). Inactive queries stay in the cache until their `gcTime` expires, then are garbage collected.

**infinite query**
See **useInfiniteQuery**.

**invalidateQueries**
A `QueryClient` method — `queryClient.invalidateQueries(filters?)` — that marks matching cached queries as stale and, if they have active observers, immediately triggers a background refetch. The most common post-mutation side-effect: `onSuccess: () => queryClient.invalidateQueries({ queryKey: ['todos'] })`.

---

## K

**keepPreviousData** *(deprecated in v5 — replaced by `placeholderData: keepPreviousData`)*
In TanStack Query v4 a boolean option that preserved the last successful data while a new query key was loading (useful for paginated UIs). In v5 this was removed as a standalone option; instead pass the exported `keepPreviousData` function as the value of `placeholderData`.

---

## L

**Link**
A TanStack Router component — `<Link to="/posts/$id" params={{ id: '42' }}>` — that renders a type-safe anchor element. TypeScript will error if `to`, `params`, or `search` do not match a known route's shape, catching navigation bugs at compile time.

**loader** *(route loader)*
A function attached to a TanStack Router route via the `loader` property that runs before the route component renders. It receives route context, params, and search params, and can prefetch queries, fetch data directly, or redirect. Data returned by a loader is accessible via `useLoaderData()`.

**loaderDeps**
A TanStack Router route option — `loaderDeps: ({ search }) => ({ page: search.page })` — that declares which search params (or other derived values) the loader depends on. When the returned object changes between navigations, the router re-runs the loader even if the URL path is unchanged.

---

## M

**manual pagination**
A TanStack Table mode where your code supplies the already-paginated rows (fetched from the server) and controls `pageCount` explicitly. Set `manualPagination: true` and provide `pageCount` or `rowCount` to the table options; do **not** include `getPaginationRowModel`.

**manual sorting**
A TanStack Table mode (`manualSorting: true`) where sorting happens server-side. The table tracks `state.sorting` and exposes it so you can pass it to your API call, but does not reorder rows itself.

**mutation**
A write operation (POST, PUT, PATCH, DELETE) managed by TanStack Query's `useMutation`. Mutations are fire-and-forget by default; unlike queries they do not run automatically on mount, have no cache key, and do not retry unless you configure them to.

---

## N

**network mode**
A TanStack Query setting (`networkMode`) controlling how queries and mutations behave when the browser is offline. Options: `'online'` (default — pauses until online), `'always'` (always fires regardless of connectivity), `'offlineFirst'` (fires immediately, useful for offline-first apps or non-browser environments).

**nested layouts**
A TanStack Router pattern where parent routes render an `<Outlet />` and child routes fill it. This enables shared headers, sidebars, or data providers scoped to a section of the app without remounting on route changes within that section.

**notifyOnChangeProps**
A `useQuery` option that restricts which properties of the query result trigger a re-render. Example: `notifyOnChangeProps: ['data', 'error']` means the component only re-renders when `data` or `error` change, not when `isFetching` toggles. Useful for performance-sensitive lists.

---

## O

**observer**
An internal TanStack Query object that connects a `useQuery` call to its underlying cache entry. Each component instance creates its own observer. Multiple observers for the same `queryKey` share one cache entry and one in-flight fetch (request deduplication).

**onError**
A `useMutation` callback invoked when the mutation's `mutationFn` throws. Receives `(error, variables, context)`. In `useQuery`, `onError` was removed in v5 — use the `error` return value or an `onError` on `QueryCache`/`MutationCache` for global handling.

**onMutate**
A `useMutation` callback that fires **before** the `mutationFn` executes. Used to perform optimistic updates: manually set query cache data to the expected result and return a rollback snapshot. Receives `variables` and returns a `context` object passed to `onError` / `onSettled`.

**onSettled**
A `useMutation` (or `useMutationState`) callback that fires after the mutation completes, regardless of success or failure. Receives `(data | undefined, error | null, variables, context)`. A reliable place to call `invalidateQueries` so cache is always refreshed.

**onSuccess** *(deprecated pattern in v5)*
Previously a `useQuery` / `useMutation` callback option. In v5, `onSuccess` was removed from `useQuery`; side effects should be handled in `useEffect` or in `QueryCache`/`MutationCache` global callbacks. It remains available on `useMutation`.

**optimistic update**
A UX pattern where the UI immediately reflects the expected result of a mutation before the server confirms it. Implemented by calling `queryClient.setQueryData` inside `onMutate`, then rolling back inside `onError` if the mutation fails.

**Outlet**
A TanStack Router component that marks where a parent route should render its active child route's component. Essential for nested layouts.

---

## P

**pageParam**
The value (cursor, page number, offset, etc.) passed to the `queryFn` of an `useInfiniteQuery` call to fetch a specific page. The initial value is set via `initialPageParam`; subsequent values come from `getNextPageParam` / `getPreviousPageParam`.

**pending state**
In TanStack Query v5 the term replacing the v4 `loading` status. A query is in the `pending` state when it has no cached data yet and no fetch has completed. The `isPending` flag is `true` during this period.

**placeholderData**
A `useQuery` option that supplies data to display while the real query is fetching, without that data being stored in the cache. Can be a static value or a function `(previousData, previousQuery) => value`. The v5 replacement for `keepPreviousData` passes the exported helper: `placeholderData: keepPreviousData`.

**prefetchQuery**
A `QueryClient` method — `queryClient.prefetchQuery(options)` — that fetches and caches a query without creating an observer. Returns `Promise<void>` (not the data). Use it in route loaders or event handlers (e.g., on hover) to warm the cache so `useQuery` resolves instantly when the component mounts.

**params** *(path params)*
Dynamic segments of a URL path declared with a `$` prefix in TanStack Router file/code-based routes (e.g., `$postId`). TanStack Router infers their TypeScript type from the route definition; accessing `params.postId` in a loader or component is fully type-safe.

---

## Q

**query**
In TanStack Query, any asynchronous data-fetching operation identified by a `queryKey` and executed by a `queryFn`. Queries are declarative: you describe what data you need and the library manages caching, deduplication, background refreshes, and lifecycle.

**query cache**
The central in-memory store inside a `QueryClient` that holds all cached query data, status, and metadata. Entries are keyed by serialized `queryKey` arrays. The cache is observable; `QueryCache` exposes a `subscribe` method for global event listening.

**query filters**
An object accepted by many `QueryClient` methods (`invalidateQueries`, `refetchQueries`, `cancelQueries`, `removeQueries`, `resetQueries`) to narrow which cache entries are targeted. Filter properties include `queryKey` (partial prefix match), `type` (`'active'|'inactive'|'all'`), `stale`, and `predicate`.

**query key** *(queryKey)*
A serializable array that uniquely identifies a cached query. Follows the same rules as React's `useEffect` dependency array: the library deep-compares them. Convention is `[entity, identifier, params]`, e.g., `['user', userId, { includeDeleted: false }]`. The key drives cache lookups, invalidation, and subscriptions.

**query key factory**
A pattern (not a built-in API) where you centralize all query key arrays for a feature in a single object to avoid magic strings and ensure consistency. Example:
```ts
export const userKeys = {
  all: () => ['users'] as const,
  detail: (id: string) => ['users', id] as const,
};
```

**queryClient** *(QueryClient)*
The top-level class in TanStack Query — `new QueryClient(options?)` — that owns the query cache, default options, and all imperative methods (`fetchQuery`, `prefetchQuery`, `setQueryData`, `invalidateQueries`, etc.). One instance per application; share it via `QueryClientProvider`.

**QueryClientProvider**
A React context provider — `<QueryClientProvider client={queryClient}>` — that makes a `QueryClient` instance available to every `useQuery` / `useMutation` call in its subtree.

**queryFn**
The async function — `queryFn: async ({ queryKey, signal, pageParam, meta }) => data` — that performs the actual data fetch. It must return a promise that resolves to the data or rejects with an error. The `signal` argument is an `AbortSignal` you should pass to `fetch` or Axios to support cancellation.

**queryOptions**
A helper function — `queryOptions({ queryKey, queryFn, ...options })` — that returns a strongly-typed options object reusable across `useQuery`, `useSuspenseQuery`, `prefetchQuery`, `ensureQueryData`, and `setQueryData`. It is the recommended way to share query configuration without duplication.

---

## R

**refetchInterval**
A `useQuery` option (number in ms or function returning ms | false) that makes TanStack Query poll the server at a fixed interval. The interval pauses when the tab is hidden (configurable via `refetchIntervalInBackground`).

**refetchOnMount**
A `useQuery` option controlling whether the query refetches when a component mounts. Options: `true` (always, if stale), `false` (never), `'always'` (unconditionally). Defaults to `true`.

**refetchOnReconnect**
A `useQuery` option (default: `true`) that triggers a background refetch when the browser regains network connectivity, if the data is stale.

**refetchOnWindowFocus**
A `useQuery` option (default: `true`) that triggers a background refetch whenever the browser tab or window regains focus, if the data is stale. A common tuning point for apps where data does not change frequently.

**request deduplication**
TanStack Query's built-in behavior of firing only one network request when multiple components simultaneously mount with the same `queryKey`. All observers share a single in-flight promise and receive the result together.

**retry**
The number of times TanStack Query automatically re-attempts a failed `queryFn` before marking the query as errored. Defaults to 3 for queries, 0 for mutations. Also accepts a function `(failureCount, error) => boolean`.

**rollback**
The act of reverting an optimistic update after a mutation error. In the `onError` callback of `useMutation`, use the `context` returned by `onMutate` to call `queryClient.setQueryData(key, context.snapshot)` and restore the previous cache state.

**route tree**
The hierarchical data structure TanStack Router builds (or generates from files) that describes every route, its parent, its loader, its component, and its type signatures. The router uses it to match URLs, collect inherited context, and power TypeScript inference across the entire navigation surface.

**router context**
Data passed to `createRouter({ context: ... })` and available inside loaders and components via `useRouterContext()`. A common pattern is to pass the `QueryClient` as router context so loaders can call `queryClient.ensureQueryData` without importing it directly.

---

## S

**search params as state**
TanStack Router's philosophy that URL search parameters (`?page=2&sort=asc`) are first-class application state, not raw strings. You declare their shape with `validateSearch` (often a Zod schema), get full TypeScript types on read, and navigate with `<Link search={{ page: 3 }}>` instead of string manipulation.

**select**
A `useQuery` option — `select: (data) => transformed` — that transforms or subscribes to a subset of the cached data. The raw server response remains in the cache; only the transformed result is returned to the component. Also participates in structural sharing, so referential equality is maintained when the selected slice has not changed.

**server functions** *(TanStack Start)*
Exported async functions defined in TanStack Start route files and decorated with `createServerFn()`. They execute on the server but are callable from the client like regular functions. The framework handles serialization, HTTP transport, and TypeScript types end-to-end.

**server state**
Data that lives on a server and is fetched asynchronously: REST responses, GraphQL results, database records, etc. It has unique challenges — it can go stale, multiple clients can modify it, and it must be synchronized. TanStack Query is purpose-built for server state management.

**SSR streaming**
A rendering strategy where the server sends the initial HTML shell immediately and pushes additional HTML chunks to the browser as Suspense boundaries resolve. TanStack Start (via React's `renderToReadableStream`) and TanStack Query's `dehydrate` / `HydrationBoundary` work together to stream both markup and query data incrementally.

**stale**
The state of cached query data that has exceeded its `staleTime`. Stale data is still served immediately to subscribers but triggers a background refetch. The transition from fresh to stale does **not** remove data from the cache or cause a loading spinner.

**staleTime**
A `useQuery` / global option (default: `0` — immediately stale) specifying in milliseconds how long successfully fetched data is considered fresh. While fresh, TanStack Query will not refetch even when a new component mounts or the window refocuses. Setting this to `Infinity` effectively disables automatic background refetching.

**stale-while-revalidate**
The HTTP cache-control concept that TanStack Query operationalizes: serve stale (cached) data immediately to the user while fetching fresh data in the background. The UX benefit is zero loading spinners on repeat visits; the trade-off is temporarily displaying outdated data.

**structural sharing**
TanStack Query's optimization that deep-compares the new server response with the previous cached value and reuses identical object references for unchanged subtrees. This means React's `Object.is` check on `useQuery`'s `data` only triggers re-renders for parts of the data that actually changed.

**Suspense boundary**
A React `<Suspense fallback={...}>` wrapper that shows a fallback UI while its children's promises (thrown by `useSuspenseQuery` or lazy imports) are pending. TanStack Query's Suspense-aware hooks integrate cleanly with React's concurrent rendering model.

---

## T

**TanStack Form**
A headless form state management library (part of the TanStack family) not covered in depth here but worth noting: it handles field-level validation, async validation, array fields, and nested objects with full TypeScript inference.

**TanStack Query** *(formerly React Query)*
An async state management library that handles fetching, caching, synchronizing, and updating server state. Framework adapters exist for React, Vue, Solid, Svelte, and Angular. The core is framework-agnostic.

**TanStack Router**
A type-safe, framework-aware client-side router for React (and Solid) that provides file-based or code-based routing, typed params and search params, route loaders, and first-class integration with TanStack Query.

**TanStack Start**
A full-stack React framework built on TanStack Router and Vinxi. Provides server functions, SSR, streaming, and API routes while staying headless on the UI layer. Roughly analogous to Next.js or Remix but tightly coupled to TanStack Router's type-safe model.

**TanStack Table** *(formerly React Table)*
A headless table/datagrid library for React, Vue, Solid, Svelte, and Qwik. Manages sorting, filtering, pagination, grouping, column visibility, and row selection state; you provide the markup.

**TanStack Virtual** *(formerly React Virtual)*
A headless virtualization library that efficiently renders only the rows (or columns, or grid cells) currently visible in a scrollable container. Uses `useVirtualizer` / `useWindowVirtualizer`; you lay out the elements.

**type-safe params**
TanStack Router's guarantee that route `params` and `search` objects are fully typed: TypeScript knows the exact shape of every parameter at compile time based on the route definition, making incorrect param names or missing required values a compile error.

---

## U

**useInfiniteQuery**
A TanStack Query hook for paginated or cursor-based lists. Returns `{ data: { pages, pageParams }, fetchNextPage, hasNextPage, isFetchingNextPage, ... }`. Requires `initialPageParam` and `getNextPageParam`; optionally `getPreviousPageParam` for bidirectional lists.

**useMutation**
A TanStack Query hook for write operations. Returns `{ mutate, mutateAsync, isPending, isError, data, error, reset, ... }`. Accepts `mutationFn`, `onMutate`, `onSuccess`, `onError`, `onSettled`. Does not cache results by key.

**usePrefetchQuery**
A TanStack Query hook that fires a prefetch when a component renders — without suspending or returning data to the component itself. Designed to warm the cache for a sibling or child component that will call `useQuery` with the same key. Example: call it in a list item to prefetch the detail before the user navigates.

**useQuery**
The primary TanStack Query hook. Accepts `{ queryKey, queryFn, ...options }` and returns `{ data, status, isPending, isLoading, isFetching, isError, error, refetch, ... }`. Automatically fetches on mount, deduplicates concurrent calls, and re-renders subscribers when cache state changes.

**useReactTable**
The TanStack Table hook — `useReactTable<TData>(options)` — that wires column defs, data, row models, and state together, returning a `table` instance. The `table` object exposes `getHeaderGroups()`, `getRowModel()`, `getState()`, and all other table APIs.

**useRouterState**
A TanStack Router hook that subscribes to the current router state: `{ location, matches, status, ... }`. Use it to read the active route, pending navigations, or resolved loader data from anywhere in the tree.

**useSuspenseQuery**
A variant of `useQuery` that integrates with React Suspense. Instead of returning `{ isPending: true }`, it suspends the component (throws a promise) until data is ready, guaranteeing that `data` is always defined when the component renders. Errors propagate to the nearest error boundary.

**useVirtualizer**
The primary TanStack Virtual hook for container-scoped virtualization. Accepts `{ count, getScrollElement, estimateSize, overscan, ... }` and returns a virtualizer instance with `getVirtualItems()` and `getTotalSize()`. You size a container div to `getTotalSize()` and absolutely position only the items from `getVirtualItems()`.

**useWindowVirtualizer**
A TanStack Virtual variant that uses the browser `window` as the scroll container rather than a specific DOM element. Useful for full-page lists.

---

## V

**validateSearch**
A TanStack Router route option that parses and validates raw URL search params before they reach loaders or components. Accepts a function or a Zod schema (via `zodSearchValidator`). If validation fails, the router can redirect or throw. This is what makes search params fully typed — downstream code sees the validated, typed object rather than raw strings.

**virtual item**
One entry in the `getVirtualItems()` array returned by a TanStack Virtual virtualizer. Contains `{ index, start, size, key }` — use `start` for the CSS `transform: translateY(start + 'px')` and `index` to look up your data array.

**virtualization**
The technique of rendering only the DOM nodes currently visible in a scrollable viewport (plus a small overscan buffer), replacing off-screen items with empty space. TanStack Virtual handles the math; you handle the markup. Essential for lists with thousands of rows.

---

## W

**waterfall** *(request waterfall)*
A performance anti-pattern where data fetches happen sequentially because each fetch is triggered by the render of a component that waited for the previous fetch. TanStack Router's loaders and TanStack Query's `prefetchQuery` / `usePrefetchQuery` are the primary tools for parallelizing fetches and eliminating waterfalls.

---

## Z

**zombie query**
An informal term for a query observer that outlives the data it was subscribed to — e.g., a stale closure that still holds a reference to old query data. TanStack Query v5's structural sharing and observer model mitigates most zombie scenarios, but it is still a concern in complex subscription patterns.
