# L06 — Pagination, Infinite Queries, and Prefetching

> **No more spinners on every page turn**: keep previous results visible while the next set loads, append data forever with a single hook, and warm the cache before users even click.

**Tier:** Intermediate · **Lesson handle:** Ship an infinite-scroll feed with `useInfiniteQuery` plus an intersection observer trigger, and add hover-prefetch on list rows so the detail view opens with data already cached.

---

## Intuition

Imagine a library with thousands of books. You never pull every book off the shelf at once — you pick up a shelf section at a time. When you finish one section you slide over to the next.

There are two distinct experiences in this metaphor, and TanStack Query handles both with separate tools:

**Page-by-page navigation** (a numbered paginator, "1 of 47") is like walking to aisle 12, grabbing the books there, finishing, then walking to aisle 13. Each aisle is a discrete, addressable unit. You rarely go backward, you always know which aisle you're in, and you don't need every prior aisle's contents in memory to read the current one.

**Infinite scroll / "load more"** (a feed, a social timeline, a search results stream) is like pulling a long scroll of parchment. You never put any of it back — you keep the beginning visible while the end keeps unreeling. All prior pages must remain in view simultaneously; you're accumulating, not replacing.

The third concept in this lesson — **prefetching** — applies to both patterns. It means warming the cache on *intent*, before the user's click lands. Think of a librarian who watches your eyes track toward aisle 13 and quietly starts wheeling the cart over before you even stand up. When you arrive, the books are already there.

These three ideas compose into a rule: **never show a blank screen when you already know what the user will ask for next.**

---

## What's actually happening

### Paginated queries and `placeholderData`

A paginated query is just a normal `useQuery` whose `queryKey` includes the current page number (or cursor). Switching pages changes the key, which normally causes the component to dip into `pending` state while the new page fetches — producing a flash of empty content or a spinner that replaces perfectly good data.

`placeholderData` prevents this. When you provide the function `(previousData) => previousData` (or import `keepPreviousData` from `@tanstack/react-query` and pass it directly), TanStack Query does the following when the key changes:

1. It begins the fetch for the new key.
2. While the fetch is in flight, it serves the **previous key's cached data** as if it were the current result, but marks `isPlaceholderData: true`.
3. The moment the new page arrives, it atomically swaps the data and sets `isPlaceholderData: false`.

The component stays in `status: 'success'` the entire time. There is no flash. The user sees the old page numbers in place while the new page loads invisibly behind the scenes.

**Important v5 note:** In TanStack Query v4 there was a dedicated `keepPreviousData: true` option. That option was removed in v5. The replacement is `placeholderData: keepPreviousData` (importing `keepPreviousData` from the package), or equivalently the inline function `(prev) => prev`. The companion flag `isPreviousData` was similarly renamed to `isPlaceholderData`.

### `useInfiniteQuery` — the accumulation machine

`useInfiniteQuery` is purpose-built for the "keep everything visible, append more" pattern. Instead of replacing the cached result on each fetch, it **appends** each new page to an internal array. The result shape is:

```
data.pages        // PageParam[]  — every page's API response, in order
data.pageParams   // unknown[]    — every page cursor/number used, in order
```

The hook manages three key concerns:

**`initialPageParam`** (required in v5): The value passed as `pageParam` to `queryFn` when fetching the very first page. Before v5, this was implicit (usually `undefined`). Now it must be explicit so TanStack knows exactly what to pass without guessing.

**`getNextPageParam(lastPage, allPages, lastPageParam, allPageParams)`**: A function you write that looks at the most recent page's response and returns the cursor or page number for the *next* page. If there is no next page, return `undefined` or `null`. TanStack exposes the return value as `hasNextPage` (truthy/falsy) and as the `pageParam` passed to `queryFn` on the next fetch.

**`fetchNextPage()`**: The imperative trigger that kicks off the next fetch. You call this when the user clicks "Load More" or when an intersection observer fires. While the fetch is in flight, `isFetchingNextPage` is `true` — use this to render a loading indicator at the *bottom* of the list, not a full-screen spinner.

Because all pages accumulate in `data.pages`, you need to flatten them before rendering:

```ts
const items = data.pages.flatMap((page) => page.items)
```

### Prefetching — warming the cache on intent

`queryClient.prefetchQuery({ queryKey, queryFn })` fires a fetch and writes the result into the cache exactly as if `useQuery` had done it. If the data is already fresh, it does nothing — it never double-fetches. If data exists but is stale, it refetches silently.

When a component later mounts and calls `useQuery` with the same key, it finds data already in the cache and renders immediately, with no loading state at all.

**`usePrefetchQuery`** is the hook-based variant: it accepts the same options and fires the prefetch during render, before a Suspense boundary. It returns nothing — it is a side-effect hook only. Use it in a parent component to warm the cache for a child that will render after a Suspense fallback.

**Hover prefetch** is the practical pattern for list rows: attach an `onMouseEnter` handler to each row that calls `queryClient.prefetchQuery` for that row's detail query. By the time the user's click resolves, the detail data is already cached. The detail page opens with data present.

**Viewport prefetch** (next-page prefetch): when the user scrolls near the bottom of an infinite list, you can fire `queryClient.prefetchQuery` for page N+1 even before `fetchNextPage` would normally trigger. The next page arrives in the cache before the intersection observer fires, so appending is instant.

### The request waterfall problem

Without prefetching, a typical list → detail flow has a waterfall:

```
user clicks row
  → component mounts
  → useQuery fires
  → network round-trip
  → data arrives
  → component renders content
```

The gap between "component mounts" and "data arrives" is the spinner the user sees. Hover-prefetch collapses that gap: by the time the click event fires and React re-renders, the data is already in cache. The waterfall becomes:

```
user hovers row
  → prefetch fires (background)
user clicks row
  → component mounts
  → useQuery finds cache hit → instant render
```

---

## The workflow (copy this)

### Part A — Paginated query with no layout flash

1. **Add a page state variable** in the parent component: `const [page, setPage] = useState(1)`.

2. **Include the page in the query key**: `queryKey: ['products', { page }]`. Changing `page` changes the key.

3. **Pass `placeholderData`**:
   ```ts
   import { keepPreviousData } from '@tanstack/react-query'
   
   const { data, isPlaceholderData } = useQuery({
     queryKey: ['products', { page }],
     queryFn: () => fetchProducts(page),
     placeholderData: keepPreviousData,
   })
   ```

4. **Disable the "next" button while placeholder data is showing** to prevent double-advancing:
   ```tsx
   <button
     onClick={() => setPage(p => p + 1)}
     disabled={isPlaceholderData || !data?.hasNextPage}
   >
     Next
   </button>
   ```

5. **Prefetch the next page on mount** (optional but high-value):
   ```ts
   const queryClient = useQueryClient()
   useEffect(() => {
     if (!isPlaceholderData && data?.hasNextPage) {
       queryClient.prefetchQuery({
         queryKey: ['products', { page: page + 1 }],
         queryFn: () => fetchProducts(page + 1),
       })
     }
   }, [page, isPlaceholderData, data])
   ```

### Part B — Infinite scroll feed

1. **Replace `useQuery` with `useInfiniteQuery`**, providing `initialPageParam` and `getNextPageParam`:
   ```ts
   const {
     data,
     fetchNextPage,
     hasNextPage,
     isFetchingNextPage,
     status,
   } = useInfiniteQuery({
     queryKey: ['feed'],
     queryFn: ({ pageParam }) => fetchFeedPage(pageParam),
     initialPageParam: 0,
     getNextPageParam: (lastPage, allPages, lastPageParam) => {
       return lastPage.nextCursor ?? undefined
     },
   })
   ```

2. **Flatten the pages** for rendering:
   ```ts
   const items = data?.pages.flatMap((page) => page.items) ?? []
   ```

3. **Wire an intersection observer** to a sentinel element at the bottom of the list:
   ```tsx
   const sentinelRef = useRef<HTMLDivElement>(null)
   
   useEffect(() => {
     const observer = new IntersectionObserver(
       (entries) => {
         if (entries[0].isIntersecting && hasNextPage && !isFetchingNextPage) {
           fetchNextPage()
         }
       },
       { rootMargin: '200px' }
     )
     if (sentinelRef.current) observer.observe(sentinelRef.current)
     return () => observer.disconnect()
   }, [hasNextPage, isFetchingNextPage, fetchNextPage])
   ```

4. **Render the sentinel and loading indicator** after the list:
   ```tsx
   <ul>
     {items.map(item => <FeedRow key={item.id} item={item} onMouseEnter={...} />)}
   </ul>
   <div ref={sentinelRef} />
   {isFetchingNextPage && <Spinner />}
   ```

### Part C — Hover prefetch on list rows

1. **Get the queryClient** in the list component:
   ```ts
   const queryClient = useQueryClient()
   ```

2. **Define a prefetch handler** per row:
   ```ts
   const prefetchDetail = (id: string) => {
     queryClient.prefetchQuery({
       queryKey: ['post', id],
       queryFn: () => fetchPost(id),
       staleTime: 30_000, // don't refetch if already cached and fresh
     })
   }
   ```

3. **Attach to `onMouseEnter`**:
   ```tsx
   <FeedRow
     key={item.id}
     item={item}
     onMouseEnter={() => prefetchDetail(item.id)}
   />
   ```

4. **In the detail component**, use a normal `useQuery` with the same key — it will find the cache warm and render immediately.

---

## Produce the artifact

Here is a complete, self-contained infinite feed component with hover-prefetch. Fill in your own `fetchFeedPage` and `fetchPost` functions.

```tsx
// FeedPage.tsx
import {
  useInfiniteQuery,
  useQueryClient,
  keepPreviousData,
} from '@tanstack/react-query'
import { useEffect, useRef } from 'react'
import { Link } from '@tanstack/react-router' // or your own router

interface FeedItem {
  id: string
  title: string
  body: string
}

interface FeedPage {
  items: FeedItem[]
  nextCursor: string | null
}

async function fetchFeedPage(cursor: string | null): Promise<FeedPage> {
  const params = cursor ? `?cursor=${cursor}` : ''
  const res = await fetch(`/api/feed${params}`)
  if (!res.ok) throw new Error('Failed to fetch feed')
  return res.json()
}

async function fetchPost(id: string) {
  const res = await fetch(`/api/posts/${id}`)
  if (!res.ok) throw new Error('Failed to fetch post')
  return res.json()
}

export function FeedPage() {
  const queryClient = useQueryClient()
  const sentinelRef = useRef<HTMLDivElement>(null)

  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
    status,
    error,
  } = useInfiniteQuery({
    queryKey: ['feed'],
    queryFn: ({ pageParam }) => fetchFeedPage(pageParam),
    initialPageParam: null as string | null,
    getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined,
  })

  // Intersection observer: trigger next page 200px before sentinel is reached
  useEffect(() => {
    const el = sentinelRef.current
    if (!el) return
    const observer = new IntersectionObserver(
      ([entry]) => {
        if (entry.isIntersecting && hasNextPage && !isFetchingNextPage) {
          fetchNextPage()
        }
      },
      { rootMargin: '200px' }
    )
    observer.observe(el)
    return () => observer.disconnect()
  }, [hasNextPage, isFetchingNextPage, fetchNextPage])

  // Hover prefetch: warm detail cache before the user clicks
  const prefetchPost = (id: string) => {
    queryClient.prefetchQuery({
      queryKey: ['post', id],
      queryFn: () => fetchPost(id),
      staleTime: 30_000,
    })
  }

  if (status === 'pending') return <p>Loading feed…</p>
  if (status === 'error') return <p>Error: {(error as Error).message}</p>

  const items = data.pages.flatMap((page) => page.items)

  return (
    <div>
      <ul style={{ listStyle: 'none', padding: 0 }}>
        {items.map((item) => (
          <li
            key={item.id}
            onMouseEnter={() => prefetchPost(item.id)}
            style={{ borderBottom: '1px solid #eee', padding: '1rem 0' }}
          >
            <Link to="/posts/$postId" params={{ postId: item.id }}>
              <h2>{item.title}</h2>
              <p>{item.body.slice(0, 120)}…</p>
            </Link>
          </li>
        ))}
      </ul>

      {/* Sentinel: observed by IntersectionObserver */}
      <div ref={sentinelRef} style={{ height: 1 }} />

      {isFetchingNextPage && <p style={{ textAlign: 'center' }}>Loading more…</p>}
      {!hasNextPage && items.length > 0 && (
        <p style={{ textAlign: 'center', color: '#999' }}>You've reached the end.</p>
      )}
    </div>
  )
}
```

And the companion detail page that benefits from the warm cache:

```tsx
// PostDetailPage.tsx
import { useQuery } from '@tanstack/react-query'
import { useParams } from '@tanstack/react-router'

async function fetchPost(id: string) {
  const res = await fetch(`/api/posts/${id}`)
  if (!res.ok) throw new Error('Failed to fetch post')
  return res.json()
}

export function PostDetailPage() {
  const { postId } = useParams({ from: '/posts/$postId' })

  const { data, status } = useQuery({
    queryKey: ['post', postId],
    queryFn: () => fetchPost(postId),
    staleTime: 30_000,
  })

  // If the user hovered the row before clicking, this renders immediately.
  // The staleTime here must match (or exceed) the staleTime in prefetchPost
  // so that the cached result isn't immediately refetched on mount.

  if (status === 'pending') return <p>Loading post…</p>
  if (status === 'error') return <p>Error loading post.</p>

  return (
    <article>
      <h1>{data.title}</h1>
      <p>{data.body}</p>
    </article>
  )
}
```

### Paginated query variant (numbered pages)

```tsx
// ProductList.tsx — numbered pagination with no layout flash
import { useQuery, useQueryClient, keepPreviousData } from '@tanstack/react-query'
import { useState, useEffect } from 'react'

async function fetchProducts(page: number) {
  const res = await fetch(`/api/products?page=${page}&limit=20`)
  if (!res.ok) throw new Error('Network error')
  return res.json() as Promise<{ items: Product[]; totalPages: number }>
}

export function ProductList() {
  const [page, setPage] = useState(1)
  const queryClient = useQueryClient()

  const { data, isPlaceholderData, status } = useQuery({
    queryKey: ['products', { page }],
    queryFn: () => fetchProducts(page),
    placeholderData: keepPreviousData,
    staleTime: 60_000,
  })

  // Eagerly prefetch the next page as soon as the current one lands
  useEffect(() => {
    if (!isPlaceholderData && data && page < data.totalPages) {
      queryClient.prefetchQuery({
        queryKey: ['products', { page: page + 1 }],
        queryFn: () => fetchProducts(page + 1),
        staleTime: 60_000,
      })
    }
  }, [page, isPlaceholderData, data, queryClient])

  if (status === 'pending') return <p>Loading…</p>
  if (status === 'error') return <p>Error loading products.</p>

  return (
    <div>
      <ul>
        {data.items.map((p) => (
          <li key={p.id}>{p.name}</li>
        ))}
      </ul>
      <div style={{ display: 'flex', gap: '1rem', marginTop: '1rem' }}>
        <button onClick={() => setPage(p => Math.max(1, p - 1))} disabled={page === 1}>
          Previous
        </button>
        <span>Page {page} of {data.totalPages}</span>
        <button
          onClick={() => setPage(p => p + 1)}
          disabled={isPlaceholderData || page >= data.totalPages}
        >
          Next
        </button>
      </div>
    </div>
  )
}
```

---

## Pitfalls

### Pitfall 1 — Forgetting `initialPageParam` in v5

**Symptom:** TypeScript error or runtime warning saying `initialPageParam` is required; first page fetches with `undefined` as `pageParam`.

**Fix:** Always provide `initialPageParam` explicitly. If your API is cursor-based and uses `null` for "start from the beginning", write `initialPageParam: null`. If it's page-number-based, write `initialPageParam: 1`.

```ts
// Wrong (v4 style):
useInfiniteQuery({ queryKey: ['feed'], queryFn: ({ pageParam = 0 }) => ... })

// Right (v5):
useInfiniteQuery({
  queryKey: ['feed'],
  queryFn: ({ pageParam }) => fetchPage(pageParam),
  initialPageParam: 0,
  getNextPageParam: (lastPage) => lastPage.nextOffset ?? undefined,
})
```

### Pitfall 2 — Returning `null` instead of `undefined` from `getNextPageParam`

**Symptom:** `hasNextPage` is always `true` even after the last page. The "Load More" button never disappears.

**Fix:** Return `undefined` (not `null`) when there are no more pages. TanStack Query uses `!== undefined` to determine `hasNextPage`. Returning `null` counts as a defined page param value.

```ts
// Wrong:
getNextPageParam: (lastPage) => lastPage.nextCursor || null

// Right:
getNextPageParam: (lastPage) => lastPage.nextCursor ?? undefined
```

### Pitfall 3 — Rendering the list inside `data.pages` directly without flattening

**Symptom:** You see an array of page-shaped objects rendered, or you accidentally render `data.pages[0]` only.

**Fix:** Always flatten before rendering. `data.pages` is an array of API responses — one per page fetched. You need all items across all pages:

```ts
// Wrong:
{data.pages.map(page => <Item key={page.id} ... />)}

// Right:
{data.pages.flatMap(page => page.items).map(item => <Item key={item.id} ... />)}
```

### Pitfall 4 — `staleTime` mismatch between prefetch and consumer

**Symptom:** You prefetch on hover, the user clicks, and the detail page still shows a spinner — because the data was immediately treated as stale and a background refetch was triggered. Worse, if there's no cached data at render time at all, the component enters pending state.

**The deeper issue:** If `staleTime` in the detail page's `useQuery` is 0 (the default) but the prefetch was fired more than 0 ms ago (even 50 ms ago from the hover), the cache entry is already stale when `useQuery` mounts. TanStack will serve the cached data (so no spinner) but immediately fire a background refetch. This is usually acceptable. The real problem is if you set a *shorter* `staleTime` in the prefetch call than in the consumer — always match or exceed the consumer's `staleTime` in the prefetch.

```ts
// In the list (prefetch site):
queryClient.prefetchQuery({
  queryKey: ['post', id],
  queryFn: () => fetchPost(id),
  staleTime: 30_000,   // must be >= the consumer's staleTime
})

// In the detail page (consumer):
useQuery({
  queryKey: ['post', id],
  queryFn: () => fetchPost(id),
  staleTime: 30_000,   // matches — no immediate refetch on mount
})
```

### Pitfall 5 — Not disabling the "Next" button while `isPlaceholderData` is true

**Symptom:** The user clicks "Next" rapidly, the page counter races ahead, and multiple in-flight requests pile up — the response that arrives last "wins" and shows the wrong page.

**Fix:** Disable the button whenever `isPlaceholderData` is `true`. The user can't advance to page 4 while page 3 is still loading.

```tsx
<button
  onClick={() => setPage(p => p + 1)}
  disabled={isPlaceholderData || page >= data.totalPages}
>
  Next
</button>
```

### Pitfall 6 — Triggering `fetchNextPage` in the intersection observer without checking `isFetchingNextPage`

**Symptom:** Rapid re-fires of `fetchNextPage` while a request is already in flight, causing duplicate pages to appear or redundant network calls.

**Fix:** Always guard with both `hasNextPage` and `!isFetchingNextPage`:

```ts
if (entry.isIntersecting && hasNextPage && !isFetchingNextPage) {
  fetchNextPage()
}
```

### Pitfall 7 — Forgetting to include `fetchNextPage` in the `useEffect` dependency array

**Symptom:** ESLint's exhaustive-deps rule warns; or stale closure issues cause the observer to call an outdated version of `fetchNextPage`.

**Fix:** Include `fetchNextPage` in the dependency array. TanStack Query guarantees it has a stable reference, so adding it to the array costs nothing.

### Pitfall 8 — Prefetching in `onMouseEnter` without a stale check causes redundant requests

**Symptom:** Every hover fires a network request, even for items the user just viewed.

**Fix:** `prefetchQuery` already checks freshness: if the data exists and is within `staleTime`, it does nothing. The stale check is built in — just make sure you pass a meaningful `staleTime` and not the default of 0.

---

## Terms used

**`useInfiniteQuery`** — TanStack Query hook for "append forever" data patterns. Accumulates pages in `data.pages` instead of replacing them. Requires `initialPageParam` and `getNextPageParam` in v5.

**`initialPageParam`** — The value passed as `pageParam` to `queryFn` for the very first fetch in an infinite query. Required and explicit in v5 (was implicit/defaulted in v4).

**`getNextPageParam(lastPage, allPages, lastPageParam, allPageParams)`** — A function you provide that derives the next page's cursor or number from the most recent API response. Return `undefined` to signal "no more pages" and set `hasNextPage` to `false`.

**`fetchNextPage()`** — The imperative method returned by `useInfiniteQuery` that triggers fetching the next page. Should only be called when `hasNextPage` is `true` and `isFetchingNextPage` is `false`.

**`isFetchingNextPage`** — A boolean indicating that `fetchNextPage` has been called and the fetch is in flight. Distinct from `isFetching` (which is true for any fetch, including the initial one).

**`hasNextPage`** — A boolean derived from whether `getNextPageParam` returned a defined value for the most recent page. `true` means there is more data to load.

**`data.pages`** — An array of API responses, one entry per page fetched so far. Must be flattened (via `flatMap`) before rendering individual items.

**`data.pageParams`** — An array of the cursor/page-number values used to fetch each entry in `data.pages`. Useful for debugging; also passed to `getPreviousPageParam` for bidirectional infinite queries.

**`placeholderData`** — An option on `useQuery` (and `useInfiniteQuery`) that provides substitute data to display while a new fetch is in flight. When set to `keepPreviousData` (or `(prev) => prev`), it shows the previous key's cached result instead of going pending.

**`keepPreviousData`** — A helper function exported from `@tanstack/react-query` v5. Pass it as `placeholderData: keepPreviousData` to replicate v4's `keepPreviousData: true` behavior. Equivalent to writing `(previousData) => previousData` inline.

**`isPlaceholderData`** — A boolean flag (renamed from v4's `isPreviousData`) indicating that the currently returned data is placeholder (i.e., from a different query key), not the result of the current key's fetch. Use it to disable "advance" controls.

**`queryClient.prefetchQuery({ queryKey, queryFn, staleTime })`** — An imperative cache-warming call on the `QueryClient`. Fires a fetch and writes the result into the cache. If the cache already holds fresh data for the key, it's a no-op.

**`usePrefetchQuery`** — A hook that fires `prefetchQuery` during render, before a Suspense boundary. Returns nothing; used purely for its side effect of warming the cache.

**Intersection Observer** — A native browser API (`IntersectionObserver`) that fires a callback when a target element enters or leaves the viewport. Used as the trigger for `fetchNextPage` in infinite-scroll implementations.

**Sentinel element** — A zero-height or invisible `<div>` placed at the bottom of a scrollable list. The Intersection Observer watches this element to know when the user has scrolled to the end.

**Request waterfall** — A sequential dependency chain of network requests where each request cannot start until the previous one completes. Eliminated by prefetching on user intent, so the second request finishes before the first interaction completes.

---

## Going deeper

**What to study next:**

- **TanStack Query Devtools**: Open the Devtools panel while running the infinite feed. You'll see one query key (`['feed']`) whose data grows as pages accumulate — a vivid picture of how the accumulation model differs from paginated queries that write new keys.

- **Bidirectional infinite queries**: `useInfiniteQuery` also accepts `getPreviousPageParam` and a `fetchPreviousPage()` method, enabling chat-history-style UIs that load older messages by scrolling up.

- **`usePrefetchQuery` with Suspense**: When combined with the Suspense-mode hooks introduced in the next lesson, `usePrefetchQuery` lets you guarantee data is present before a Suspense boundary even mounts — eliminating the fallback flash entirely.

- **`prefetchInfiniteQuery`**: The `queryClient` also exposes `prefetchInfiniteQuery` for warming the cache with the first page of an infinite query before the user navigates to a feed. Useful in router loaders.

- **Virtual lists**: When `data.pages.flatMap(...)` grows to thousands of items, rendering them all into the DOM creates layout and paint bottlenecks. TanStack Virtual (a separate package in the TanStack family) virtualizes the rendered rows to a fixed window, keeping scroll performance smooth regardless of total item count. This is covered in depth in L09.

**Bridge to L07:** The next lesson introduces Suspense mode and TanStack Router's foundational concepts. You'll replace the imperative `if (status === 'pending') return <Spinner />` guards with declarative Suspense boundaries — and you'll see how the type-safe route tree makes params like `postId` checkable at compile time, eliminating an entire class of runtime errors in the detail page you just built.
