# Architecting the Composed TanStack App
> **The stack is an architecture**: query-key factories, invalidation contracts, deliberate data-loading policies, and a coherent SSR story make the headless stack a system, not a pile of hooks.

**Tier:** Master  ·  **Lesson handle:** Author an architecture decision record for a real app — a query-key factory + queryOptions module, an invalidation map per mutation, a router-loader/Query data-loading policy, and a server-rendering/hydration plan — then defend each tradeoff.

---

## Intuition

Think of a large city's water system. Water enters at a treatment plant (the server), travels through a hierarchy of mains and branches to individual taps (components), and gets re-routed any time a main breaks or a neighborhood expands. Nobody runs a new pipe every time they want a drink. The city has a *plan*: where water comes from, how it moves, when it gets refreshed, and what happens when a section goes offline.

Most applications start with kitchen-sink data fetching: a `useEffect` here, a `fetch` there, a Context passed down three layers. The moment you reach for TanStack Query, Router, and Table simultaneously, you have enough power to replicate the city's water-main chaos at a higher level of abstraction — hundreds of query keys with no naming convention, invalidation calls scattered across feature folders, loaders that re-fetch what the cache already has, and a server-rendering story assembled from blog posts read on different days.

The goal of this lesson is to give you the *plan*. Not a framework on top of a framework, but a set of deliberate, documented decisions that fit on a single page of an architecture decision record (ADR): how queries are named, how mutations tell the cache what changed, how the router and the cache divide the job of loading data, and how the server hands a pre-filled cache to the client without waterfalls or double fetches.

By the end you will be able to draw those four decisions on a whiteboard and defend every tradeoff to a senior engineer who has never heard of TanStack.

---

## What's actually happening

### 1. The queryOptions catalog — one source of truth for the cache

In TanStack Query v5, `queryOptions()` is a helper that bundles `queryKey`, `queryFn`, and any default options (`staleTime`, `gcTime`, `retry`, `select`) into a single typed object:

```ts
import { queryOptions } from '@tanstack/react-query'

const todosOptions = queryOptions({
  queryKey: ['todos', 'list'],
  queryFn: () => fetchTodos(),
  staleTime: 30_000,
})
```

That object can be passed directly to `useQuery`, `useSuspenseQuery`, `queryClient.prefetchQuery`, `queryClient.ensureQueryData`, `queryClient.getQueryData`, and `queryClient.setQueryData`. Because the type of the data is inferred from `queryFn` and propagated through every call site, you get end-to-end TypeScript inference with no manual generics.

The architectural move is to collect all of these definitions into a single module — a **queryOptions catalog** — rather than co-locating them with components. When every feature imports from `src/queries/`, the keys are never duplicated and the types never drift.

A catalog file for a tasks feature looks like this:

```ts
// src/queries/tasks.ts
import { queryOptions, infiniteQueryOptions } from '@tanstack/react-query'
import { tasksApi } from '@/api/tasks'

const keys = {
  all:    ()                  => ['tasks']              as const,
  lists:  ()                  => [...keys.all(), 'list']   as const,
  list:   (filters: Filters)  => [...keys.lists(), filters] as const,
  detail: (id: string)        => [...keys.all(), 'detail', id] as const,
}

export const taskQueries = {
  list: (filters: Filters) =>
    queryOptions({
      queryKey: keys.list(filters),
      queryFn:  () => tasksApi.list(filters),
      staleTime: 60_000,
    }),

  detail: (id: string) =>
    queryOptions({
      queryKey: keys.detail(id),
      queryFn:  () => tasksApi.getById(id),
      staleTime: 30_000,
    }),
}
```

The private `keys` object establishes the hierarchy. The public `taskQueries` object exposes typed option bundles. Consumers never write a raw key string.

### 2. Invalidation contracts — explicit, not emergent

When a mutation succeeds, something in the cache is stale. The naive approach is to invalidate everything: `queryClient.invalidateQueries({ queryKey: ['tasks'] })`. That works but it becomes a maintenance trap because no one knows which mutations cause which invalidations without reading each `onSuccess` handler.

The architectural move is to make invalidation explicit and co-located with the mutation definition, forming a **contract**: "this mutation, when it succeeds, invalidates exactly these cache regions."

```ts
// src/mutations/tasks.ts
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { taskQueries } from '@/queries/tasks'
import { tasksApi } from '@/api/tasks'

export function useCreateTask() {
  const qc = useQueryClient()

  return useMutation({
    mutationFn: tasksApi.create,
    onSuccess: (newTask) => {
      // Contract: creating a task invalidates the list views
      // and seeds the detail cache to avoid an immediate refetch.
      qc.invalidateQueries({ queryKey: taskQueries.list({ status: 'all' }).queryKey.slice(0, 2) })
      qc.setQueryData(taskQueries.detail(newTask.id).queryKey, newTask)
    },
  })
}
```

The key insight: prefix matching means `['tasks', 'list']` invalidates every list variant (every filter combination) without touching the detail cache. Knowing that is not enough — you have to write it down as a comment or in a decision log so the next developer does not break it.

A concise **invalidation map** in your ADR documents this:

| Mutation          | Invalidates                          | Seeds                    |
|-------------------|--------------------------------------|--------------------------|
| createTask        | `['tasks', 'list']` (all lists)      | `taskQueries.detail(id)` |
| updateTask(id)    | `['tasks', 'detail', id]`            | —                        |
| deleteTask(id)    | `['tasks', 'list']`, `['tasks', 'detail', id]` | —          |
| reorderTasks      | `['tasks', 'list']` (all lists)      | —                        |

This table is the contract. It belongs in `src/mutations/tasks.ts` as a JSDoc comment or in your ADR — not reconstructed by reading code.

### 3. Data-loading policy — the router and the cache have different jobs

By lesson 8 you learned that router loaders and Query's `useQuery` both fetch data. The architectural question is: who fetches what, and when?

The two extremes:

- **Fetch-on-render**: components call `useQuery` directly. Data is fetched only when the component mounts. Fast to write, but creates a waterfall: the parent renders, the child mounts, then the child fetches.
- **Loader-prefetch**: the router loader fetches everything a route needs before the component tree renders. No waterfall, but the loader must know about every query a subtree might need.

TanStack Router and Query together support a middle path called **render-as-you-fetch**, enabled by `ensureQueryData`:

```ts
// src/routes/tasks/$taskId.tsx  (TanStack Router)
import { createFileRoute } from '@tanstack/react-router'
import { taskQueries } from '@/queries/tasks'

export const Route = createFileRoute('/tasks/$taskId')({
  loader: ({ context: { queryClient }, params: { taskId } }) =>
    queryClient.ensureQueryData(taskQueries.detail(taskId)),

  component: TaskDetail,
})
```

`ensureQueryData` checks the cache first. If the data is fresh, it returns immediately — no network call. If the data is missing or stale, it fetches and populates the cache before the component renders. This is the critical difference from `prefetchQuery`: `ensureQueryData` respects `staleTime` (returns cached data if it is still fresh) while `prefetchQuery` by default ignores stale data and always refetches. If you want to always force-populate the cache in a loader regardless of freshness, pass `staleTime: 0` or `staleTime: Infinity` explicitly.

The **loading policy** ADR decision is: 

> *For every navigable route, the loader ensures critical above-the-fold data via `ensureQueryData`. Components may call `useQuery` for subordinate data (pagination, secondary panels) that need not block the route transition.*

This policy eliminates the waterfall for primary data while keeping component-level fetching available for secondary data that would complicate the loader.

### 4. SSR and hydration — one cache, two runtimes

In a server-rendered application (Next.js App Router or TanStack Start), the server executes queries, fills a `QueryClient`, and serializes its state into HTML. The client deserializes that state and resumes from it without re-fetching.

The mechanism is `dehydrate` (server) and `HydrationBoundary` (client):

**Server (Next.js App Router pattern):**
```tsx
// app/tasks/page.tsx
import { dehydrate, HydrationBoundary, QueryClient } from '@tanstack/react-query'
import { taskQueries } from '@/queries/tasks'
import TaskList from './TaskList'

export default async function TasksPage() {
  const queryClient = new QueryClient()
  await queryClient.prefetchQuery(taskQueries.list({ status: 'open' }))

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <TaskList />
    </HydrationBoundary>
  )
}
```

**Client component:**
```tsx
// app/tasks/TaskList.tsx
'use client'
import { useSuspenseQuery } from '@tanstack/react-query'
import { taskQueries } from '@/queries/tasks'

export default function TaskList() {
  const { data } = useSuspenseQuery(taskQueries.list({ status: 'open' }))
  // data is immediately available — no loading state, no second fetch
  return <ul>{data.map(t => <li key={t.id}>{t.title}</li>)}</ul>
}
```

`HydrationBoundary` merges the server-filled cache into the client's `QueryClient` by update timestamp — if the client already has newer data (from a previous navigation), it wins.

**TanStack Start pattern:**

TanStack Start adds server functions and isomorphic loaders that run on the server for the initial page load and on the client for subsequent navigations. The recommended pattern there is to use the router's `context` to pass a shared `QueryClient` to every loader, call `queryClient.ensureQueryData(...)` in loaders, and let the Start framework handle dehydration/hydration automatically via the `@tanstack/react-router` integration with `@tanstack/react-query`. Check the current TanStack Start docs for the exact `routerWithQueryClient` setup and any streaming-specific flags, as this integration was still maturing as of mid-2026.

**Streaming:** If you return a promise from a loader without `await`-ing it, TanStack Start will stream that data to the client after the initial HTML flush. This keeps time-to-first-byte fast for above-the-fold content while lower-priority data streams in. Queries participating in streaming via `useSuspenseQuery` will show their Suspense fallbacks until the streamed data arrives.

### 5. The headless philosophy as a system principle

Every lesson in this series has used the word "headless" to mean "behavior without markup." At the architecture level, headless means something broader: **TanStack ships contracts, not implementations**. The cache contract says: give me a key and a function, and I will manage lifetime. The router contract says: give me a path and a loader, and I will manage navigation. The table contract says: give me data and row models, and I will manage sorting, filtering, pagination.

This is a system-design principle, not a styling preference. It means:

1. You own the shape of your data layer (queryOptions catalog).
2. You own the invalidation rules (mutation files + ADR table).
3. You own the data-loading policy (loader vs. component vs. stream).
4. TanStack enforces the mechanics so you cannot accidentally forget to refetch or double-fetch.

The composed TanStack app is an architecture because *every one of these choices is made once, documented, and enforced through code structure* — not rediscovered per feature.

---

## The workflow (copy this)

Use this sequence when bootstrapping a new app or auditing an existing one.

**Step 1 — Create the queryOptions catalog.**
Make `src/queries/` a first-class module. One file per domain (`tasks.ts`, `users.ts`, `projects.ts`). Each file exports a `*Queries` object whose methods return `queryOptions(...)` bundles. Put the private key factory inside the same file; do not export the keys themselves.

**Step 2 — Write the invalidation map before writing mutations.**
Before coding `useCreateTask`, write the table:

```
createTask  → invalidates ['tasks','list']  → seeds detail(id)
updateTask  → invalidates ['tasks','detail', id]
deleteTask  → invalidates ['tasks','list'], ['tasks','detail', id]
```

Then implement each mutation so its `onSuccess` matches the table. Review the table in code review as carefully as you review the mutation logic.

**Step 3 — Define the loading policy.**
Decide per route: does this route's loader call `ensureQueryData` for critical data? Which queries are deferred to components? Write this in a comment at the top of each route file:

```ts
// Loading policy: loader ensures taskDetail (blocks transition).
// Comments (secondary panel) fetched on render via useQuery.
```

**Step 4 — Wire SSR/hydration once, reuse everywhere.**
In Next.js: create a `makeQueryClient()` utility that configures defaults. In each async Server Component, call `prefetchQuery` with the same options object your client component will use (because it comes from `taskQueries`, they are identical). Wrap with `HydrationBoundary`. In TanStack Start: set up `routerWithQueryClient` once in your router definition; loaders receive the client through context.

**Step 5 — Validate with the Devtools before shipping.**
Open TanStack Query Devtools after a page load and check:
- Are queries pre-populated (no loading spinner on first render)?
- Do mutations produce exactly the invalidations you documented?
- Are there unexpected extra fetches (a sign of a key mismatch between server prefetch and client query)?

**Step 6 — Set bundle and performance budgets.**
`@tanstack/react-query` and `@tanstack/react-router` are each in the tens of kilobytes gzipped (check current bundle sizes on Bundlephobia). Table adds separately. Code-split route bundles so only the route's component and its queryOptions slice load on demand. Use `React.lazy` or the router's built-in `lazyRouteComponent` to keep per-route bundles small.

---

## Produce the artifact

Author an Architecture Decision Record for a task-management application. Fill in every section.

```markdown
# ADR-001: TanStack Data Architecture

## Status
Accepted

## Context
We are building a task-management SPA with server-side rendering via Next.js App
Router. The team has agreed on TanStack Query v5 + TanStack Router v1. We need
explicit rules for cache organization, mutation side-effects, data loading, and
SSR hydration to prevent ad-hoc divergence across features.

## Decision 1: Query-Key Factory + queryOptions Catalog

All cache keys and query option bundles live in `src/queries/<domain>.ts`.
Components and loaders import from this module; they never write raw key arrays.

### Rationale
- Single source of truth eliminates key duplication and typos.
- queryOptions() propagates the queryFn return type to every call site (useQuery,
  prefetchQuery, setQueryData) without manual generics.
- New team members discover all queries by reading one directory.

### Structure
src/
  queries/
    tasks.ts      ← taskQueries.list(filters), taskQueries.detail(id)
    users.ts      ← userQueries.me(), userQueries.detail(id)
    projects.ts   ← projectQueries.list(), projectQueries.detail(id)

### Key hierarchy (tasks domain)
['tasks']                           ← root (rarely targeted)
['tasks', 'list']                   ← all list variants
['tasks', 'list', { status }]       ← specific filtered list
['tasks', 'detail', id]             ← individual record

## Decision 2: Invalidation Contracts

Every mutation file exports a JSDoc table of its invalidation contract.
No invalidation logic lives in component files.

### Invalidation map (tasks domain)
| Mutation       | Invalidates                                  | Seeds                     |
|----------------|----------------------------------------------|---------------------------|
| createTask     | ['tasks', 'list'] (all list variants)        | taskQueries.detail(id)    |
| updateTask(id) | ['tasks', 'detail', id]                      | —                         |
| deleteTask(id) | ['tasks', 'list'], ['tasks', 'detail', id]   | —                         |
| reorderTasks   | ['tasks', 'list'] (all list variants)        | —                         |

### Rationale
- Explicit contracts survive refactors; emergent invalidation does not.
- Seeding the detail cache on create avoids a redundant GET after POST.
- Prefix matching on ['tasks','list'] invalidates every filter combo with one call.

## Decision 3: Data-Loading Policy

Route loaders use ensureQueryData for above-the-fold data.
Components use useQuery (or useSuspenseQuery inside Suspense) for secondary data.

### Per-route annotation (required)
Each route file begins with:
  // Loading policy: loader ensures <query name>. Secondary data fetched on render.

### Rationale
- ensureQueryData respects staleTime: no refetch if the cache is fresh (common on
  back-navigation). prefetchQuery always refetches; use only when you want forced
  freshness in the loader.
- Secondary-data queries (comments, activity log) do not block the route transition,
  improving perceived performance.
- Separating concerns keeps loaders thin and components self-sufficient.

## Decision 4: SSR / Hydration Plan

Server Components prefetch using the same queryOptions objects as client components.
dehydrate() serializes the populated cache. HydrationBoundary rehydrates on the client.

### Server pattern (Next.js App Router)
```tsx
const queryClient = new QueryClient()
await queryClient.prefetchQuery(taskQueries.list({ status: 'open' }))
return (
  <HydrationBoundary state={dehydrate(queryClient)}>
    <TaskList />
  </HydrationBoundary>
)
```

### Client pattern
```tsx
// Same queryOptions key → no second fetch on mount
const { data } = useSuspenseQuery(taskQueries.list({ status: 'open' }))
```

### Rationale
- Sharing queryOptions between server and client guarantees the key the server
  prefetches is the key the client reads — no accidental key mismatch.
- HydrationBoundary merges by update timestamp, so a stale server prefetch never
  clobbers fresher client-side data from a previous navigation.
- Per-page QueryClient instances (not a singleton) prevent cache leakage between
  concurrent SSR requests.

## Consequences
- Positive: cache behavior is auditable. Any developer can read src/queries/ and
  src/mutations/ to understand the full data contract.
- Positive: TypeScript catches key mismatches and data-shape drift at compile time.
- Negative: more upfront structure than scattering useQuery calls in components.
  Justified once a domain has more than two or three queries.
- Risk: invalidation map can drift from implementation. Mitigate with an
  integration test that asserts cache state after each mutation (see Testing section).
```

---

## Pitfalls

**Pitfall 1 — Per-request QueryClient leaking between SSR requests.**  
If you create a single `QueryClient` singleton on the server and reuse it across requests, one user's data bleeds into another's response. Always instantiate a new `QueryClient` per request inside the Server Component or loader. Use a factory function like `makeQueryClient()` that applies your global defaults.

**Pitfall 2 — Key mismatch between server prefetch and client query.**  
The server prefetches with key `['tasks', 'list', { status: 'open' }]` but the client component calls `useQuery` with key `['tasks', 'list', { status: 'open', page: 1 }]`. The client finds nothing in the cache and fetches again. Fix: both sides must use the identical `queryOptions(...)` call from the catalog. The catalog is the single source of truth precisely to prevent this.

**Pitfall 3 — Using `prefetchQuery` in loaders when you want cache-first behavior.**  
`prefetchQuery` refetches even if the cache is fresh. On back-navigation, every route transition triggers a network call. Use `ensureQueryData` in loaders unless you explicitly need forced freshness (e.g., a dashboard route that must always show live data).

**Pitfall 4 — Broad invalidation causing UI flicker.**  
Invalidating `['tasks']` (the root) on every mutation refetches detail views the user never changed. Use the narrowest key prefix that is correct. If you updated one task, invalidate `['tasks', 'detail', id]` — not the list, unless the list displays computed values that depend on that task.

**Pitfall 5 — Optimistic updates + invalidation race.**  
If you apply an optimistic update to the cache and then immediately invalidate on `onSuccess`, the refetch can overwrite the optimistic state before the server response arrives. Pattern: apply the optimistic value in `onMutate`, cancel in-flight queries, roll back in `onError`, and in `onSuccess` let `invalidateQueries` trigger a background refetch that eventually overwrites the optimistic value with ground truth. (This was covered in depth in lesson 5.)

**Pitfall 6 — Forgetting `shouldDehydrateQuery` for private data.**  
`dehydrate()` serializes the entire cache to HTML by default. If the cache contains a query with sensitive user data that should not be embedded in a page served to a CDN, pass `shouldDehydrateQuery` to filter it:

```ts
dehydrate(queryClient, {
  shouldDehydrateQuery: (query) =>
    !query.queryKey.includes('privateUserProfile'),
})
```

**Pitfall 7 — Letting invalidation contracts drift from the invalidation map.**  
A developer adds a `bulkDeleteTasks` mutation and forgets to update the ADR table. Six months later, a bug report: the list does not refresh after bulk delete. Fix: treat the invalidation map as a code artifact, not documentation. Add an integration test that calls `bulkDeleteTasks`, then asserts that the list query's `dataUpdatedAt` advanced (i.e., it was refetched).

**Pitfall 8 — Not code-splitting the queryOptions catalog.**  
If you import the entire `src/queries/` barrel from every route, every route bundle includes every query definition. Split the catalog by domain and import only what each route needs.

---

## Terms used

**queryOptions catalog**  
A module (one file per domain) that exports typed `queryOptions(...)` bundles keyed by domain and operation. Acts as the single source of truth for cache keys, query functions, and query defaults.

**query-key factory**  
A private object inside each catalog file whose methods return const-typed key arrays in a deliberate hierarchy. Keys are never written as raw strings outside this factory.

**invalidation contract**  
An explicit, documented mapping from mutation to the set of cache regions it invalidates (and optionally seeds). Lives co-located with mutation definitions, not scattered in components.

**invalidation map**  
The tabular form of invalidation contracts: mutation name → keys invalidated → keys seeded. Suitable for inclusion in an ADR or as a JSDoc block.

**ensureQueryData**  
A `QueryClient` method that returns cached data immediately if fresh (respects `staleTime`) or fetches and populates the cache if stale/absent. Preferred over `prefetchQuery` in loaders that should be cache-first on back-navigation.

**prefetchQuery**  
A `QueryClient` method that fetches and populates the cache unconditionally (subject to staleTime at the call site if you pass it explicitly). Does not throw on error; swallows failures silently.

**dehydrate**  
A function that serializes the current state of a `QueryClient`'s cache into a plain object (the "dehydrated state") suitable for embedding in HTML or passing as JSON.

**HydrationBoundary**  
A React component (renamed from `Hydrate` in v5) that accepts a dehydrated state and merges it into the `QueryClient` provided by the nearest `QueryClientProvider`. Merges by update timestamp — newer data wins.

**per-request QueryClient**  
A `QueryClient` instance created fresh for every SSR request, never shared across concurrent server requests. Required to prevent cache leakage between users.

**render-as-you-fetch**  
A data-loading pattern in which data fetching is initiated before the component tree renders (in a loader or route transition) so that the component renders with data already in the cache. Eliminates the fetch-on-render waterfall.

**streaming SSR**  
A server-rendering technique that sends HTML to the client incrementally. In TanStack Start, returning an unawaited promise from a loader starts a query on the server and streams the result to the client, allowing above-the-fold content to arrive before lower-priority data.

**loading policy**  
A per-route decision documenting which queries the loader ensures (blocking), which are deferred to components, and whether streaming is used. Written as a comment at the top of each route file.

**ADR (Architecture Decision Record)**  
A short document capturing a significant architectural choice, its context, rationale, and consequences. Used here to make data-layer decisions explicit and reviewable.

**shouldDehydrateQuery**  
An option passed to `dehydrate()` allowing you to filter which queries are serialized into the HTML. Used to exclude sensitive or user-private data from server-rendered output.

---

## Going deeper

**What to study next:**

- **TanStack Start server functions**: read the official TanStack Start docs for the current API around `createServerFn`, isomorphic loaders, and the `routerWithQueryClient` integration — the exact wiring was still being finalized as of mid-2026 and the docs are the canonical source.
- **Testing the cache**: use `@testing-library/react` with a real `QueryClient` (not mocked) to assert cache state after mutations. The [TanStack Query testing guide](https://tanstack.com/query/latest/docs/framework/react/guides/testing) shows the wrapper pattern. Testing invalidation contracts this way catches drift between the ADR table and the implementation.
- **Error, retry, and offline strategy**: `QueryClient` global defaults (`retry`, `retryDelay`, `networkMode`) set your application's resilience posture once. `networkMode: 'offlineFirst'` keeps queries in a paused state when offline rather than immediately failing — relevant for PWAs.
- **Bundle budgets**: run `@next/bundle-analyzer` or Vite's `rollup-plugin-visualizer` after each major feature. Each route's chunk should include only its own queryOptions slice; barrel imports from `src/queries/index.ts` are the most common cause of chunk bloat.

**Bridge to the complete picture:**  
You have now traveled the full arc of the TanStack stack — from "why does server state need its own library" in lesson 1 to "how do you make the whole system coherent" here. The headless philosophy means every piece — Query's cache, Router's URL, Table's row models — enforces its own contract and stays out of your way otherwise. An architecture built on that foundation is auditable, testable, and safe to grow, because the rules are written down and the tools enforce the mechanics. The only thing left is to build something real.
