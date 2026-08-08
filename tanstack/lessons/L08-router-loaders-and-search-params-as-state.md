# Router Loaders and Search Params as Application State
> **The URL is your source of truth**: wire the router's loader to the Query cache and let validated search params own every filter, sort, and page — making every view instantly shareable, bookmarkable, and SSR-safe.

**Tier:** Advanced  ·  **Lesson handle:** Drive a table's filter + sort + page state entirely through validated search params, backed by a route loader that calls `ensureQueryData` so navigation is instant and no data is fetched twice.

---

## Intuition

Imagine two developers build the same product-listing page. The first developer reaches for `useState`:

```
const [page, setPage] = useState(1)
const [filter, setFilter] = useState('')
const [sort, setSort] = useState('name')
```

The second developer opens their browser and types a URL:

```
/products?page=2&filter=widget&sort=price_asc
```

Both pages look identical on screen. But now a customer emails support: "I found a great deal but can't get back to it." The first developer's customer is out of luck — the URL never changed. The second developer's customer just pastes the link.

This is the core intuition behind treating search params as application state. The URL is a piece of shared, persistent, shareable memory that the browser manages for you. Every filter the user sets, every column they sort by, every page they navigate to — if it lives in the URL, a user can refresh without losing it, bookmark it, share it with a colleague, and have it work identically on their machine.

TanStack Router takes this further: it validates and types those search params so the rest of your code never has to defensively parse strings again. Your component calls `Route.useSearch()` and gets back a fully-typed object, no `parseInt`, no `|| 'default'`, no `undefined` surprises.

The second half of this lesson is about what happens when a user navigates to that URL. Ideally, data starts loading the moment user intent is detected — a hover over a link, not a click. TanStack Router's **loaders** run at route-match time, before the component even renders. When you wire a loader to TanStack Query via `ensureQueryData`, you get:

- Data preloaded on hover/focus (intent-based prefetching)
- Instant navigation if the cache is warm (no spinner for data already fetched)
- SSR-safe hydration because the Query cache and the router's loader lifecycle align

Think of the loader as a **concierge** that runs ahead of you down a hotel corridor, unlocking the door before you arrive. If the door was already unlocked (cache hit), they do nothing and you walk straight in. If it wasn't (cache miss), they fetch the key and have it ready. You, the component, never wait at a locked door.

---

## What's actually happening

### Loaders run at the router level, not the component level

When a user navigates to `/products?page=2&filter=widget`, TanStack Router resolves the route tree, identifies every matching route, and runs their `loader` functions in parallel before committing to the render. This is fundamentally different from `useEffect`-based fetching or even `useSuspenseQuery` called inside a component, because:

1. The loader fires as soon as the URL matches — no need to download and execute the component bundle first.
2. Multiple loaders for nested routes run **in parallel** by default, eliminating request waterfalls.
3. If you enable `defaultPreload: 'intent'` on the router, loaders fire on link hover/focus, so by the time the user clicks, the data is often already in the cache.

### `ensureQueryData` is the bridge

`queryClient.ensureQueryData(queryOptions)` is the key API that fuses the router's loading lifecycle with TanStack Query's cache. Its behavior:

- If fresh data for that query key is already in the cache → **returns immediately with cached data, no network request**.
- If the cache is empty or stale → **fetches, populates the cache, then returns**.

This means the loader is idempotent with respect to the cache. You can call it on every navigation and it only does real work when it needs to. It is strictly superior to `prefetchQuery` when you need the loader to actually await the result (for SSR or for the router to know when data is ready).

```ts
// Inside a route's loader:
loader: async ({ context: { queryClient }, deps }) => {
  await queryClient.ensureQueryData(productsQueryOptions(deps))
  // The cache is now guaranteed to have this data.
  // The component's useSuspenseQuery will hit the cache instantly.
}
```

The component then reads from the same cache:

```ts
// Inside the component:
const { data } = useSuspenseQuery(productsQueryOptions(currentSearch))
```

Because the loader already ensured the data is there, `useSuspenseQuery` resolves synchronously (from the cache) — no Suspense boundary is ever triggered on a warm cache.

```mermaid
sequenceDiagram
  participant User
  participant Router as TanStack Router
  participant Loader
  participant Cache as Query Cache
  participant Server

  User->>Router: navigate to /products?page=2
  Router->>Loader: run loader with deps
  Loader->>Cache: ensureQueryData(queryOptions)
  alt cache fresh
    Cache-->>Loader: cached data, no request
  else cache empty or stale
    Cache->>Server: fetch
    Server-->>Cache: response, cache populated
    Cache-->>Loader: data
  end
  Loader-->>Router: loader resolved
  Router->>User: render route, component reads cache
```

*`ensureQueryData` makes the loader idempotent with respect to the cache — a warm cache means the round trip to the server never happens.*

### `validateSearch` and the Zod adapter

TanStack Router's route definition accepts a `validateSearch` option. When provided, the router parses the raw query string and runs it through your validator before making it available anywhere (loaders, components, links). Invalid or missing params are either rejected or coerced to defaults.

The recommended approach uses `@tanstack/zod-adapter`:

```ts
import { zodValidator, fallback } from '@tanstack/zod-adapter'
import { z } from 'zod'

const searchSchema = z.object({
  page:   fallback(z.number().int().positive(), 1).default(1),
  filter: fallback(z.string(), '').default(''),
  sort:   fallback(z.enum(['name', 'price_asc', 'price_desc']), 'name').default('name'),
})
```

`zodValidator(searchSchema)` adapts this schema into the shape TanStack Router expects internally, and crucially it **threads Zod's inferred input and output types** into the route's type system. This means:

- `Route.useSearch()` returns `{ page: number, filter: string, sort: 'name' | 'price_asc' | 'price_desc' }` — no casting.
- `<Link to="/products" search={{ page: 2 }}>` is type-checked at compile time.
- `navigate({ search: prev => ({ ...prev, page: prev.page + 1 }) })` is type-safe.

The `fallback` wrapper from `@tanstack/zod-adapter` is critical: if someone navigates to `/products?page=banana`, instead of throwing a validation error, it replaces the bad value with the fallback (`1`) silently. This makes your app resilient to hand-edited URLs, outdated bookmarks, and shared links from older app versions.

### Structural sharing

Every time the URL changes, the router re-parses the search string. Without structural sharing, every parse produces a new object reference even if the values are identical — this would cause every component reading search params to re-render on every navigation, even unrelated ones. TanStack Router applies **structural sharing**: if the parsed value is deeply equal to the previous value, the same object reference is returned. This means `useSearch()` only triggers re-renders when search params actually change in value, not just in reference.

### The loader receives `deps` (the validated search params)

A loader can declare which parts of the route state it depends on via the `loaderDeps` option. These deps are passed into `loader` as a stable argument. This is what allows you to use search params inside a loader:

```ts
loaderDeps: ({ search }) => ({
  page: search.page,
  filter: search.filter,
  sort: search.sort,
}),
loader: async ({ context: { queryClient }, deps }) => {
  await queryClient.ensureQueryData(productsQueryOptions(deps))
},
```

Without `loaderDeps`, the loader only re-runs on path param changes. With `loaderDeps`, it re-runs whenever the selected search params change — triggering a new `ensureQueryData` call (which only fetches if needed).

### Type-safe writes back to the URL

Reading search params is only half the story. When the user changes a filter or clicks a pagination control, you write back to the URL. TanStack Router provides two ergonomic tools:

**`useNavigate`** for imperative writes:
```ts
const navigate = useNavigate({ from: Route.fullPath })
navigate({ search: prev => ({ ...prev, filter: newValue, page: 1 }) })
```

**`<Link search={...}>`** for declarative writes:
```tsx
<Link to="." search={prev => ({ ...prev, page: prev.page + 1 })}>
  Next page
</Link>
```

Both accept a **search update function** that receives the current typed search state and returns the new one — you never manually construct the full query string.

---

## The workflow (copy this)

1. **Install the Zod adapter** (if not already present):
   ```bash
   npm install @tanstack/zod-adapter zod
   ```

2. **Define a `queryOptions` factory** for the data your route needs. Exporting it lets the route loader and the component share the exact same cache key:
   ```ts
   // src/queries/products.ts
   import { queryOptions } from '@tanstack/react-query'
   
   export type ProductSearch = { page: number; filter: string; sort: string }
   
   export const productsQueryOptions = (search: ProductSearch) =>
     queryOptions({
       queryKey: ['products', search],
       queryFn: () => fetchProducts(search),
       staleTime: 30_000,
     })
   ```

3. **Define your search schema** with `fallback` defaults so bad/missing params never crash the app:
   ```ts
   // src/routes/products.tsx
   import { zodValidator, fallback } from '@tanstack/zod-adapter'
   import { z } from 'zod'
   
   const searchSchema = z.object({
     page:   fallback(z.number().int().positive(), 1).default(1),
     filter: fallback(z.string(), '').default(''),
     sort:   fallback(z.enum(['name', 'price_asc', 'price_desc']), 'name').default('name'),
   })
   ```

4. **Wire `validateSearch`, `loaderDeps`, and `loader`** in your route definition:
   ```ts
   export const Route = createFileRoute('/products/')({
     validateSearch: zodValidator(searchSchema),
   
     loaderDeps: ({ search }) => ({
       page: search.page,
       filter: search.filter,
       sort: search.sort,
     }),
   
     loader: async ({ context: { queryClient }, deps }) => {
       // Only fetches if cache is empty/stale. Instant on warm cache.
       await queryClient.ensureQueryData(productsQueryOptions(deps))
     },
   })
   ```

5. **Set up `createRootRouteWithContext`** to inject the `queryClient` into every loader (one-time setup):
   ```ts
   // src/routes/__root.tsx
   import { createRootRouteWithContext } from '@tanstack/react-router'
   import { QueryClient } from '@tanstack/react-query'
   
   interface RouterContext {
     queryClient: QueryClient
   }
   
   export const Route = createRootRouteWithContext<RouterContext>()({
     component: RootComponent,
   })
   ```
   ```ts
   // src/router.ts
   const queryClient = new QueryClient()
   const router = createRouter({
     routeTree,
     context: { queryClient },
     defaultPreload: 'intent',          // prefetch on hover
     defaultPreloadStaleTime: 0,        // always use loader's staleTime
   })
   ```

6. **Read search params in the component** with `Route.useSearch()`, then call `useSuspenseQuery` with the same options:
   ```tsx
   export function ProductsPage() {
     const search = Route.useSearch()
     const { data } = useSuspenseQuery(productsQueryOptions(search))
     // data is guaranteed present — the loader ensured it
     // ...
   }
   ```

7. **Write filter/sort/page changes back to the URL** using `useNavigate` or `<Link>`:
   ```tsx
   const navigate = useNavigate({ from: Route.fullPath })
   
   function onFilterChange(value: string) {
     navigate({ search: prev => ({ ...prev, filter: value, page: 1 }) })
   }
   ```

8. **Enable intent prefetching** on the router (done in step 5 with `defaultPreload: 'intent'`). Now hovering any `<Link to="/products" search={...}>` fires the loader before the click.

9. **Verify** in TanStack Query Devtools: navigate between pages — you should see cache hits on the second visit to the same `[page, filter, sort]` combination, with no network request fired.

---

## Produce the artifact

Below is the complete skeleton. Fill in `fetchProducts`, your column definitions, and any additional table state (column visibility, etc.) as needed.

```tsx
// src/routes/products/index.tsx
import { createFileRoute, useNavigate, Link } from '@tanstack/react-router'
import { useSuspenseQuery } from '@tanstack/react-query'
import { zodValidator, fallback } from '@tanstack/zod-adapter'
import { z } from 'zod'
import { productsQueryOptions } from '../../queries/products'

// ─── Search schema ──────────────────────────────────────────────────────────
const searchSchema = z.object({
  page:   fallback(z.number().int().positive(), 1).default(1),
  filter: fallback(z.string(), '').default(''),
  sort:   fallback(
    z.enum(['name', 'price_asc', 'price_desc']),
    'name'
  ).default('name'),
})

// ─── Route definition ────────────────────────────────────────────────────────
export const Route = createFileRoute('/products/')({
  validateSearch: zodValidator(searchSchema),

  loaderDeps: ({ search }) => ({
    page:   search.page,
    filter: search.filter,
    sort:   search.sort,
  }),

  loader: async ({ context: { queryClient }, deps }) => {
    // Warm the cache. No-op if data is already fresh.
    await queryClient.ensureQueryData(productsQueryOptions(deps))
  },
})

// ─── Component ───────────────────────────────────────────────────────────────
export function ProductsPage() {
  const search   = Route.useSearch()
  const navigate = useNavigate({ from: Route.fullPath })
  const { data } = useSuspenseQuery(productsQueryOptions(search))

  function setFilter(value: string) {
    navigate({ search: prev => ({ ...prev, filter: value, page: 1 }) })
  }

  function setSort(value: typeof search.sort) {
    navigate({ search: prev => ({ ...prev, sort: value, page: 1 }) })
  }

  return (
    <div>
      {/* Filter input — writes directly to URL */}
      <input
        value={search.filter}
        onChange={e => setFilter(e.target.value)}
        placeholder="Filter products..."
      />

      {/* Sort selector */}
      <select
        value={search.sort}
        onChange={e => setSort(e.target.value as typeof search.sort)}
      >
        <option value="name">Name</option>
        <option value="price_asc">Price ↑</option>
        <option value="price_desc">Price ↓</option>
      </select>

      {/* Table body */}
      <table>
        <tbody>
          {data.products.map(p => (
            <tr key={p.id}>
              <td>{p.name}</td>
              <td>{p.price}</td>
            </tr>
          ))}
        </tbody>
      </table>

      {/* Pagination — type-safe Link writes to URL */}
      <Link
        to="."
        search={prev => ({ ...prev, page: Math.max(1, prev.page - 1) })}
        disabled={search.page <= 1}
      >
        Previous
      </Link>
      <span>Page {search.page}</span>
      <Link
        to="."
        search={prev => ({ ...prev, page: prev.page + 1 })}
        disabled={!data.hasNextPage}
      >
        Next
      </Link>
    </div>
  )
}
```

```ts
// src/queries/products.ts
import { queryOptions } from '@tanstack/react-query'

export type ProductSearch = { page: number; filter: string; sort: string }

async function fetchProducts(search: ProductSearch) {
  const params = new URLSearchParams({
    page:   String(search.page),
    filter: search.filter,
    sort:   search.sort,
  })
  const res = await fetch(`/api/products?${params}`)
  if (!res.ok) throw new Error('Failed to fetch products')
  return res.json() as Promise<{ products: Product[]; hasNextPage: boolean }>
}

export const productsQueryOptions = (search: ProductSearch) =>
  queryOptions({
    queryKey:  ['products', search],
    queryFn:   () => fetchProducts(search),
    staleTime: 30_000,
  })
```

```ts
// src/routes/__root.tsx  (root route, one-time setup)
import { createRootRouteWithContext, Outlet } from '@tanstack/react-router'
import { QueryClient } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import { TanStackRouterDevtools } from '@tanstack/router-devtools'

interface RouterContext {
  queryClient: QueryClient
}

export const Route = createRootRouteWithContext<RouterContext>()({
  component: () => (
    <>
      <Outlet />
      <ReactQueryDevtools />
      <TanStackRouterDevtools />
    </>
  ),
})
```

```ts
// src/router.ts
import { createRouter } from '@tanstack/react-router'
import { QueryClient } from '@tanstack/react-query'
import { routeTree } from './routeTree.gen'

export const queryClient = new QueryClient()

export const router = createRouter({
  routeTree,
  context: { queryClient },
  defaultPreload:          'intent',  // fire loaders on link hover
  defaultPreloadStaleTime: 0,         // always respect the query's own staleTime
})
```

---

## Pitfalls

### 1. Forgetting `loaderDeps` — loader never re-runs on search param changes

**Symptom:** Changing the filter or page in the URL does nothing; the loader only ran once on first visit.

**Why:** Without `loaderDeps`, TanStack Router treats the loader as depending only on path params. It won't re-run just because search params changed.

**Fix:** Declare every search param that should trigger a loader re-run inside `loaderDeps`:
```ts
loaderDeps: ({ search }) => ({
  page: search.page,
  filter: search.filter,
  sort: search.sort,
}),
```

---

### 2. Using `prefetchQuery` instead of `ensureQueryData` in the loader

**Symptom:** On SSR, the component suspends even though the loader ran. Or the loader "completes" before data is actually available.

**Why:** `prefetchQuery` fires a fetch but does not return a promise that resolves to the data — it resolves to `undefined`. If you `await` it, you just waited for the *dispatch* of the fetch, not its completion. `ensureQueryData` returns a promise that resolves to the actual data.

**Fix:** Use `ensureQueryData` in loaders where you need the data to be guaranteed present before the route renders:
```ts
// Wrong
await queryClient.prefetchQuery(productsQueryOptions(deps))

// Correct
await queryClient.ensureQueryData(productsQueryOptions(deps))
```

---

### 3. Mismatch between loader query key and component query key

**Symptom:** The loader warms the cache but the component still shows a loading spinner (it fetches again).

**Why:** The `queryOptions` factory was called with different arguments in the loader vs. the component, producing different query keys.

**Fix:** Export a single `productsQueryOptions` factory and call it from both places with the same input. Because the loader receives `deps` (which come from `loaderDeps`, which come from `validateSearch`), and the component calls `Route.useSearch()`, they naturally receive the same typed object — as long as you use the same factory function.

---

### 4. Omitting `fallback` in the Zod schema

**Symptom:** The app crashes (or redirects unexpectedly) when a user visits a URL with an unknown or missing search param value.

**Why:** Zod's `.default()` only applies when a key is absent. If a key is present but invalid (e.g., `?page=banana`), `z.number()` throws a parse error, which TanStack Router surfaces as a navigation failure.

**Fix:** Wrap each field with `fallback(schema, defaultValue)` from `@tanstack/zod-adapter`. This replaces both absent and invalid values with the fallback, making the schema resilient to bad inputs:
```ts
page: fallback(z.number().int().positive(), 1).default(1),
```

---

### 5. Resetting the page on every filter/sort change (or forgetting to)

**Symptom A:** User filters by "widget" on page 5 → they see page 5 of widget results, which is often empty.

**Symptom B:** User is on page 3, changes sort → they correctly land on page 1 but the URL briefly flashes the old page.

**Fix:** Any time a filter or sort changes, reset `page` to `1` in the same navigation call:
```ts
navigate({ search: prev => ({ ...prev, filter: value, page: 1 }) })
```

---

### 6. Accessing `context.queryClient` but the router wasn't given context

**Symptom:** `TypeError: context.queryClient.ensureQueryData is not a function` (or `context` is undefined).

**Why:** The router's `context` option was not set when calling `createRouter`, or the root route doesn't use `createRootRouteWithContext`.

**Fix:** Ensure the chain is complete:
1. `createRootRouteWithContext<{ queryClient: QueryClient }>()({...})` in the root route.
2. `createRouter({ ..., context: { queryClient } })` when creating the router.
3. Access via `context.queryClient` (not `useQueryClient()`) inside `loader` functions — hooks are not available there.

---

### 7. Using `defaultPreloadStaleTime` without understanding its interaction with `staleTime`

**Symptom:** Prefetching on hover always triggers a network request, defeating its purpose.

**Why:** `defaultPreloadStaleTime` on the router defaults to `0` in some versions, meaning preloaded data is considered stale immediately. If set higher than the query's own `staleTime`, it can suppress refetches you actually want.

**Fix:** Set `defaultPreloadStaleTime: 0` on the router and let each `queryOptions` factory declare its own `staleTime`. The router defers to the query's staleness judgment:
```ts
const router = createRouter({
  // ...
  defaultPreload: 'intent',
  defaultPreloadStaleTime: 0,  // let each query's staleTime govern
})
```

---

## Terms used

**`validateSearch`**
A route option that intercepts the raw URL search string and runs it through a validator before exposing it anywhere. Returns a typed, validated object. Invalid inputs can be rejected or coerced to defaults depending on your schema.

**`zodValidator`**
An adapter function from `@tanstack/zod-adapter` that wraps a Zod schema into the shape TanStack Router's `validateSearch` expects, threading Zod's input and output types into the route's type system.

**`fallback(schema, default)`**
A utility from `@tanstack/zod-adapter` that makes a schema resilient: if validation fails (the value is absent or invalid), it substitutes the given default instead of throwing. Combine with `.default(value)` to handle both absent and invalid cases.

**`loaderDeps`**
A route option declaring which parts of the route's state (path params, search params, context) the loader depends on. The router re-runs the loader when these deps change. The extracted deps are passed to `loader` as a stable `deps` argument.

**`loader`**
An async function attached to a route that runs before the route's component renders. Receives path params, search deps, and the router context. Used to ensure data is in the cache before render.

**`ensureQueryData`**
A `QueryClient` method that returns cached data if fresh, or fetches and caches it if not. Unlike `prefetchQuery`, it resolves to the actual data, making it suitable for `await`ing in loaders.

**`createRootRouteWithContext`**
A factory that creates the root route with a typed context shape. Anything placed in the router's `context` option becomes available in every route's `loader` and `beforeLoad` function.

**Structural sharing**
The router's optimization that re-uses previous object references for search params that haven't changed in value, preventing spurious re-renders in components that read from `useSearch()`.

**Intent-based prefetching (`defaultPreload: 'intent'`)**
A router setting that fires route loaders when the user hovers or focuses a link, rather than waiting for a click. Combined with `ensureQueryData`, this means navigations are typically instant because the cache is warm by click time.

**`Route.useSearch()`**
A hook generated from the route definition that returns the current route's validated, typed search params. Equivalent to `useSearch({ from: Route.id })` but with zero boilerplate.

**`useNavigate`**
A hook for imperative navigation. The `search` option accepts either a new search object or an updater function `prev => next`, enabling surgical, type-safe writes to individual search params without clobbering others.

---

## Going deeper

This lesson treated the route loader as a data-priming tool and the URL as a state container. The next rung operates at the table layer: **L09 — TanStack Table: Headless Row Models and Virtualization** shows you how to hand the validated search params you're now managing into TanStack Table's `state` and `onStateChange` props, choosing between client-side row models (all data in memory, Table handles sorting/filtering) and server-side row models (you own the fetch, Table owns the UI). Once you know how to compose a table feature-by-feature — sorting, filtering, pagination, selection, column sizing — and how to virtualize rows for datasets too large to render all at once, you'll have the full data-table stack: typed URL state → loader → cache → table model → virtualized rows.

**What to study next:**
- [`@tanstack/router` — Search Params guide](https://tanstack.com/router/latest/docs/guide/search-params): read the section on search middleware (`retainSearchParams`, `stripSearchParams`) for preserving global params across route changes.
- [`@tanstack/router` — External Data Loading guide](https://tanstack.com/router/latest/docs/guide/external-data-loading): covers SSR with `dehydrate`/`hydrate` for passing the warm Query cache from server to client.
- [`@tanstack/router` — Data Loading guide](https://tanstack.com/router/latest/docs/guide/data-loading): covers `pendingComponent`, `errorComponent`, and `notFoundComponent` for handling loader states declaratively.
- TkDodo's blog post [Context Inheritance in TanStack Router](https://tkdodo.eu/blog/context-inheritance-in-tan-stack-router): explains how to compose and narrow context across nested routes.
- [`@tanstack/zod-adapter` source](https://github.com/TanStack/router/tree/main/packages/zod-adapter): minimal source worth reading to understand how `fallback` works under the hood.
