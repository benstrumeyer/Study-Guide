---
title: "TanStack — Query, Router, Table & the Headless Stack: CONCEPTS Ladder"
tags: [tanstack, react, query, router, table, study-guide, concepts]
---

# TanStack — Query, Router, Table & the Headless Stack: CONCEPTS Ladder

TanStack is a collection of headless, framework-agnostic libraries that each own a distinct slice of the frontend problem space. "Headless" means they handle logic, state, and data flow without imposing any markup or visual opinion — you own the render layer. The stack covers server-state caching (Query), type-safe navigation (Router), powerful data-grid primitives (Table), list/grid windowing (Virtual), and form management (Form), with TanStack Start emerging as a full-stack meta-framework wrapping Router and Query together. This ladder climbs from first principles to production architecture, one concept cluster at a time.

---

## Rung 1 — [Beginner] Why TanStack Exists & the Headless Mental Model

**Cluster:** Server state vs. client state; why a fetch-cache layer beats useEffect + useState; what "headless" means; the TanStack family and which problem each library owns; framework-agnostic cores with thin React adapters.

Most React apps start by fetching data inside `useEffect` and storing it in `useState`. This pattern works but leaves you hand-rolling loading flags, error states, deduplication, background refresh, and cache invalidation — problems every app needs and that `useEffect` solves poorly. TanStack Query separates *server state* (remote data you don't own, that can go stale) from *client state* (UI state you fully control), and handles the former with a dedicated fetch-and-cache layer. "Headless" means each TanStack library ships pure logic — hooks, instances, and utilities — and lets you supply the JSX; this makes the libraries usable across React, Vue, Solid, Angular, and Svelte via thin adapters without rewriting core logic.

**Handle:** Write a one-page "when do I reach for which TanStack library" decision note (Query for async data, Router for navigation, Table for grids, Virtual for long lists, Form for form state), then refactor a single `useEffect` data-fetch into a `useQuery` call that exposes `isPending`, `isError`, and `data`.

---

## Rung 2 — [Beginner] First Queries: The Cache and Query Keys

**Cluster:** `useQuery` anatomy (`queryKey`, `queryFn`, returned `status`/`data`/`error`); `QueryClient` and `QueryClientProvider`; the cache as a key→entry map; array query keys as cache addresses; key hierarchy and serialization; `isPending`/`isError`/`isSuccess`; the Devtools panel.

In v5 `useQuery` takes a single options object: `{ queryKey, queryFn, ...options }`. The `queryKey` is an array that acts as the cache address — `['todos']` and `['todos', 42]` are distinct entries, and the key is serialized deterministically so order inside objects within the key matters. The `QueryClient` holds the in-memory cache and is provided to the component tree via `QueryClientProvider`. The returned object gives you `data`, `error`, and a status discriminant (`isPending`, `isError`, `isSuccess`) that you can switch on for clean conditional rendering. The `@tanstack/react-query-devtools` panel lets you inspect every cache entry, its status, last-updated time, and observer count in real time.

**Handle:** Stand up a `QueryClient` and `QueryClientProvider`, build a list + detail screen where the detail query key includes the selected id (`['todos', id]`), and use the Devtools panel to watch entries appear as active, become inactive on unmount, and eventually be garbage-collected.

---

## Rung 3 — [Novice] Freshness: staleTime vs. gcTime and Refetch Triggers

**Cluster:** The fresh→stale lifecycle; `staleTime` as the "don't refetch yet" window; `gcTime` as how long inactive data lingers before garbage collection; `refetchOnWindowFocus` / `refetchOnMount` / `refetchOnReconnect`; `placeholderData` and `keepPreviousData` behavior; stale-while-revalidate; sensible defaults.

Every cache entry moves through a lifecycle: it starts fresh, transitions to stale after `staleTime` elapses (default `0` — immediately stale), and is eventually garbage-collected after `gcTime` once all observers unmount (default 5 minutes — verify in current docs). A stale entry is still returned immediately (stale-while-revalidate), but a background refetch is triggered on window focus, mount, or reconnect unless you disable those flags. `placeholderData` lets you show previous or synthetic data while a new fetch runs, eliminating layout flashes between paginated pages; setting it to `keepPreviousData` (or the `keepPreviousData` helper in v5) preserves the last successful result while the next page loads.

**Handle:** Tune `staleTime` and `gcTime` on two queries to produce two deliberate behaviors — one that never refetches on window focus and one that always does — and narrate why each refetch fired or didn't using the Devtools network timeline.

---

## Rung 4 — [Novice] Mutations, Invalidation, and Targeted Cache Updates

**Cluster:** `useMutation` lifecycle (`mutate`, `onSuccess`/`onError`/`onSettled`); `invalidateQueries` with partial/hierarchical key matching; `setQueryData` for surgical writes; query filters (`exact`, `predicate`); the read-vs-write distinction; when to invalidate vs. directly patch the cache.

`useMutation` wraps write operations (POST / PUT / DELETE). Its options object accepts `mutationFn` and callbacks: `onSuccess` fires after a successful server response, `onError` after a failure, and `onSettled` always — making it the right place for cleanup. The simplest post-mutation strategy is `queryClient.invalidateQueries({ queryKey: ['todos'] })`, which marks all matching entries stale and triggers a background refetch for any active observer. Partial key matching means `['todos']` invalidates `['todos']`, `['todos', 1]`, `['todos', 'active']`, etc. For latency-sensitive flows you can skip the refetch and call `queryClient.setQueryData` to patch the cache directly — faster but risky if the server shape diverges from your patch.

**Handle:** Implement create / update / delete mutations that invalidate the right cache slice by partial key match; then convert one to a direct `setQueryData` patch and document the tradeoff in a code comment.

---

## Rung 5 — [Intermediate] Optimistic Updates and Rollback

**Cluster:** Two optimistic strategies — UI-from-mutation-variables (no rollback needed) vs. cache manipulation via `onMutate`; `cancelQueries` to stop in-flight refetches; snapshotting previous cache state; rolling back in `onError` using the returned context; reconciling in `onSettled`; perceived-latency UX and race conditions.

Optimistic updates make writes feel instant. Strategy one is the simplest: derive the UI change directly from the mutation's `variables` while the request is in flight — no cache manipulation, no rollback needed if you re-fetch on settle. Strategy two mutates the cache immediately in `onMutate`: call `cancelQueries` to prevent concurrent refetches from overwriting your optimistic value, snapshot the current cache entry, apply the optimistic patch with `setQueryData`, and return the snapshot as context. In `onError`, restore the snapshot from context. In `onSettled`, invalidate so the server's truth eventually wins. The `cancelQueries` + snapshot pattern eliminates the race condition where a stale background refetch lands after your optimistic write and reverts it.

**Handle:** Build an optimistic toggle two ways — once with the variables approach and once with the `onMutate` / `onError` / `onSettled` snapshot-and-rollback pattern — and force a server error to prove the rollback restores correct state.

---

## Rung 6 — [Intermediate] Pagination, Infinite Queries, and Prefetching

**Cluster:** Paginated queries with stable keys and `placeholderData` to avoid layout flashes; `useInfiniteQuery` with `getNextPageParam` / `pages` / `pageParams`; flattening pages for render; `queryClient.prefetchQuery` and `usePrefetchQuery` to warm the cache on intent (hover / viewport entry); avoiding request waterfalls.

Paginated queries use a page number or cursor as part of the query key (`['todos', { page: 2 }]`) and pass `placeholderData: keepPreviousData` so the previous page stays visible while the next loads. `useInfiniteQuery` extends this: `queryFn` receives a `pageParam`, and `getNextPageParam` extracts the next cursor from the last page's response. The result contains a `pages` array (all fetched pages) and `pageParams`; you flatten `pages` to a single list for rendering. Prefetching warms the cache before the user navigates: `queryClient.prefetchQuery` fires imperatively (e.g., on row hover), and `usePrefetchQuery` fires declaratively inside a component (e.g., near the viewport). Both populate the cache so the subsequent `useQuery` call returns instantly with no loading state.

**Handle:** Ship an infinite-scroll feed with `useInfiniteQuery` and an `IntersectionObserver` trigger, and add hover-prefetch on list rows so the detail route opens with data already cached.

---

## Rung 7 — [Intermediate] Suspense and the TanStack Router Foundation

**Cluster:** `useSuspenseQuery` (data is never `undefined` at the type level) with `<Suspense>` + error boundaries; `usePrefetchQuery` before a suspense boundary; file-based vs. code-based routing; the type-safe route tree and generated `routeTree.gen.ts`; typed params and `<Link>`; nested layouts and outlets.

`useSuspenseQuery` is the Suspense-integrated variant of `useQuery`: it throws a Promise while loading (caught by the nearest `<Suspense>` boundary) and throws an error on failure (caught by the nearest error boundary), meaning the returned `data` is always defined — no `undefined` checks needed. TanStack Router reached stable v1 and supports both code-based and file-based routing; the file-based approach generates a `routeTree.gen.ts` that gives you end-to-end TypeScript types on `<Link to="...">`, `useParams()`, and `useSearch()`. Routes compose via nested layouts with `<Outlet />`, and each segment can independently manage its own data and error boundary, enabling fine-grained loading skeletons without waterfall fetches.

**Handle:** Set up TanStack Router with file-based routing and nested layouts, render a route's data through `useSuspenseQuery` wrapped in `<Suspense>` and an error boundary, and add a sibling `usePrefetchQuery` to prevent a fetch waterfall on navigation.

---

## Rung 8 — [Advanced] Router Loaders and Search Params as Application State

**Cluster:** Route loaders that hoist async work, run in parallel, and preload on intent; integrating loaders with Query via `ensureQueryData` / `ensureInfiniteQueryData` so loaders only fetch what isn't cached; `validateSearch` with a schema (e.g., Zod) for typed, validated URL state; structural sharing and type-safe search writes; URL as source of truth for filters / sort / pagination.

TanStack Router's `loader` function runs before a route renders — you call `queryClient.ensureQueryData(queryOptions)` inside it, which resolves instantly if the cache already has fresh data and only fires a network request when it doesn't. Multiple loaders at different route segments run in parallel, eliminating the sequential waterfall inherent in component-level fetching. `validateSearch` accepts a schema (Zod is the common choice) that parses and validates the URL search string at the type level, making filter/sort/pagination state live in the URL with full TypeScript inference. Type-safe `<Link search={...}>` and `useSearch()` ensure URL state writes are checked at compile time, and structural sharing prevents unnecessary re-renders when search params serialize to the same value.

**Handle:** Drive a table's filter + sort + page state entirely through validated search params, back the route with a loader that calls `ensureQueryData` so navigation is instant and SSR-safe, and verify there is no double-fetch between the loader and the component's `useQuery`.

---

## Rung 9 — [Advanced] TanStack Table: Headless Row Models and Virtualization

**Cluster:** The headless table instance via `useReactTable`; column defs (`accessorKey` / `accessorFn`, `header`, `cell`); the row-model pipeline (`getCoreRowModel` + opt-in `getSortedRowModel` / `getFilteredRowModel` / `getPaginationRowModel`); controlled state with `onSortingChange` / `onColumnFiltersChange`; `manualSorting` / `manualFiltering` / `manualPagination` flags for server-side operations; `flexRender`; TanStack Virtual for windowing large row sets.

TanStack Table v8 is entirely headless: `useReactTable` returns a table instance but renders nothing — you map over `table.getHeaderGroups()` and `table.getRowModel().rows` to produce whatever markup you want, calling `flexRender(cell.column.columnDef.cell, cell.getContext())` to invoke the cell renderer. Row models are processed in a fixed pipeline order (core → filter → group → sort → expand → paginate), and you opt into each stage by passing the corresponding `get*RowModel` function. Controlled state (`sorting`, `columnFilters`, `pagination`) is lifted out via `state` + `on*Change` callbacks so your URL or store owns the truth. Flip on `manualSorting: true` (and siblings) and send sort/filter/page params to the server instead — the table just renders what you give it. For 50k+ rows, combine TanStack Table with `useVirtualizer` from `@tanstack/react-virtual`: `getTotalSize()` gives the scroll container its full height and `getVirtualItems()` gives the slice of rows to actually render.

**Handle:** Build a sortable, filterable, paginated data grid wired to URL state from rung 8; then switch it to manual server-side mode; then virtualize a 50k-row variant with `useVirtualizer`, confirming smooth scroll with no off-screen DOM nodes.

---

## Rung 10 — [Master] Architecting the Composed TanStack App

**Cluster:** Query-key factories and a typed `queryOptions` catalog; cache organization and invalidation contracts across features; SSR / streaming with `dehydrate` / `HydrationBoundary`; TanStack Start composition (server functions, loaders on server + client, `ensureQueryData`) — verify current API status in docs as Start reached RC in April 2026; choosing fetch-on-render vs. render-as-you-fetch vs. loader-prefetch; the headless philosophy as a system-design principle; testing, error / retry / offline strategy, and bundle / perf budgets.

At scale, ad-hoc query keys and mutation side effects become a maintenance burden. A query-key factory centralizes key construction as plain functions (`todoKeys.detail(id)` → `['todos', 'detail', id]`), and pairing each factory with a `queryOptions(...)` call (a v5 helper that bundles `queryKey` + `queryFn` + defaults) lets loaders and components reference identical options objects — eliminating key drift and enabling type inference end-to-end. An invalidation map documents which mutations invalidate which key families, making cache contracts explicit and reviewable. For SSR, call `dehydrate(queryClient)` on the server to serialize the cache, pass the frozen state to the client, and wrap the component tree in `<HydrationBoundary state={dehydratedState}>` to merge it into the client `QueryClient` without re-fetching. TanStack Start (RC as of April 2026 — check current docs for stable status) builds on this by running Router loaders on the server, streaming dehydrated cache state, and hydrating on the client with zero duplicate requests. The headless philosophy carries into testing: mock at the `queryFn` level, not at the component level, so the same unit tests pass regardless of which UI framework is in use.

**Handle:** Author an architecture decision record covering: a query-key factory + `queryOptions` module for one feature domain, an invalidation map per mutation, a documented loader-vs-`useQuery` data-loading policy, and a server-rendering / hydration plan — then defend each tradeoff against the alternatives.
