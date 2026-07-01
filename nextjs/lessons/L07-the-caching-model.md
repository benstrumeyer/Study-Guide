# The Layered Caching Model
> **The layer that separates users from understanders**: Every response passes through four distinct caches — know which one served it and you can fix any stale-data bug in minutes.

**Tier:** Advanced  ·  **Lesson handle:** Diagram every cache a single request passes through, then build a cached data layer with `"use cache"` + `cacheTag` and verify a hit-vs-miss by observing timing.

---

## Intuition

Imagine you ordered a sandwich from a restaurant downtown. Before it reaches you, it travels through a chain of hands: the chef makes it fresh, a runner puts it in a warming tray at the counter, a delivery car picks it up and puts it in a heated bag, and finally your building's lobby attendant holds it for you. If the sandwich is wrong, you need to know *which hand* made the mistake — the chef, the counter, the car, or the lobby — because the fix is completely different at each stage.

Next.js caching works the same way. A response passes through four distinct layers before it reaches the browser. When data is stale, the question is never "is caching broken?" — it's "which layer is serving the stale copy, and why hasn't it been invalidated yet?" Answer that precisely and the fix is obvious. Answer it vaguely and you'll spend hours toggling `no-store` on random fetches hoping something changes.

The four layers, in order from innermost (closest to your code) to outermost (closest to the user):

1. **Request Memoization** — per-render deduplication, lives in process memory, gone after the render
2. **Data Cache** — persistent server-side cache of fetch results and `"use cache"` returns, survives across requests and deployments
3. **Full Route Cache** — cached HTML + RSC payload for a complete route, built at deploy time or on first request
4. **Router Cache** — client-side in-memory cache of prefetched route payloads, lives in the browser tab

These layers are nested. A request hits the outermost layer first (Router Cache, if this is a client navigation) and works inward until it finds a live entry. On a hard refresh from a browser, it skips the Router Cache entirely and hits the Full Route Cache. If that misses, it renders fresh and pulls from the Data Cache. If that misses, it fetches from your database or API.

Every "why is my data stale?" question is just asking: which layer has the stale entry, and what does it take to evict it?

---

## What's actually happening

### Layer 1: Request Memoization

Request Memoization is implemented by React itself (via `React.cache`), not Next.js. Within a single render tree, if two components call the same data-fetching function with the same arguments, React runs it once and returns the same promise to both. The second call is served from an in-process Map that exists only for the duration of that render.

**Scope:** one server render  
**Storage:** process memory (Map)  
**Lifetime:** discarded after the render completes  
**You control it:** you don't, mostly — it's automatic for deduplicated fetch calls and for functions wrapped in `React.cache()`

This layer exists purely to prevent redundant work in a single pass. It does not survive to the next request. It has nothing to do with the stale-data problems you hit in production.

### Layer 2: The Data Cache

The Data Cache is a persistent, server-side key-value store that outlives individual renders and even deployments (on Vercel, it's backed by a distributed CDN-edge store; self-hosted, it defaults to the filesystem in `.next/cache`).

In the original Next.js 13/14 model, every `fetch()` call inside a Server Component was automatically cached in the Data Cache unless you opted out with `{ cache: 'no-store' }`. This caused enormous confusion — developers were shocked to find that data fetched at deploy time was still being served months later.

**The modern model (Next.js 15+ with `cacheComponents: true`)** flips this default. Under the new model:

- Fetches and data functions are **not cached by default**
- You opt in explicitly with the `"use cache"` directive
- The `cacheLife()` function sets *how long* an entry lives
- The `cacheTag()` function labels an entry for *on-demand invalidation*

This is the most important mental shift in modern Next.js caching: **opt-in, not opt-out**.

**Enabling the new model** in `next.config.ts`:

```ts
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  cacheComponents: true,   // enables "use cache" directive + Cache Components model
}

export default nextConfig
```

> Note: In Next.js 15 this lived under `experimental: { dynamicIO: true }`. In Next.js 16.1+, `cacheComponents` graduated to a top-level config key. Check the current docs for the exact flag name for your version.

### Layer 3: The Full Route Cache

When Next.js renders a route statically (either at build time via `generateStaticParams`, or on first request for an ISR route), it saves the complete output — the HTML and the RSC (React Server Component) wire format — to the Full Route Cache. Subsequent requests for that route get the cached output without triggering a re-render.

**Scope:** the entire rendered output of one URL  
**Storage:** server filesystem or CDN edge  
**Lifetime:** until the Data Cache entries it depends on are revalidated, or until a manual `revalidatePath()` call

The Full Route Cache is invalidated *downstream* from the Data Cache: when a Data Cache entry expires or is purged, the Full Route Cache entries that depend on it are also invalidated. You don't usually touch the Full Route Cache directly — you touch the Data Cache and the route cache follows.

**A route opts out of the Full Route Cache automatically when:**
- It reads dynamic data (cookies, headers, search params, `Date.now()`) without a `"use cache"` wrapper
- It uses `dynamicIO: true` / `cacheComponents: true` and has un-cached dynamic calls

### Layer 4: The Router Cache (Client-Side)

The Router Cache lives in the browser. When a user navigates between routes, Next.js prefetches RSC payloads for links in the viewport and stores them in a client-side in-memory cache. Soft navigations (clicking a `<Link>`) are served from this cache without a network round-trip.

**Scope:** one browser tab session  
**Storage:** JavaScript heap in the browser  
**Lifetime:** varies by route type — static routes are cached longer than dynamic ones; the cache is always cleared on a full page reload

This layer is what makes Next.js apps feel instant for navigation. It's also the source of a specific class of confusion: you mutate data via a Server Action, the server is fresh, but clicking Back shows the old page because the Router Cache still has the old RSC payload.

**Fix:** Server Actions automatically invalidate the Router Cache for the current route. Calling `router.refresh()` in client code will also force a re-fetch. Or, tag your cached data and call `revalidateTag()` inside the Server Action — this propagates all the way from the Data Cache outward to the Router Cache.

---

## The Request Journey (Annotated Diagram)

Here is what happens when a user navigates to `/products/42` — tracing a cache hit vs. miss at each layer:

```
Browser: user clicks <Link href="/products/42">
         │
         ▼
[Layer 4: Router Cache]
   Hit?  ──YES──▶  Render immediately from cached RSC payload. Done.
   Miss? ──▼
         │
         Network request to Next.js server
         │
         ▼
[Layer 3: Full Route Cache]
   Hit?  ──YES──▶  Return cached HTML + RSC payload. Browser renders. Done.
   Miss? ──▼
         │
         Trigger a server render of /products/42
         │
         ▼
[Layer 2: Data Cache]  (called inside the Server Component render)
   Hit?  ──YES──▶  Return cached data to render. Render completes.
                    Store HTML in Full Route Cache. Respond.
   Miss? ──▼
         │
         Actual fetch to your DB / external API
         │
         ▼
[Layer 1: Request Memoization]
   (If two components in this render tree fetch the same thing,
    only one real fetch happens. Result shared from in-process Map.)
         │
         ▼
   Data arrives. Stored in Data Cache (if "use cache" is applied).
   Render completes. HTML stored in Full Route Cache.
   Response sent to browser. Browser stores RSC payload in Router Cache.
```

The critical insight: **invalidation flows outward**. When a Data Cache entry is invalidated, the Full Route Cache that depends on it is also invalidated. When the Full Route Cache is rebuilt, the browser's Router Cache for that route becomes stale and is evicted on next navigation.

---

## The Workflow (copy this)

This is the procedure for building a cached data layer from scratch using the modern `"use cache"` model.

**1. Enable the Cache Components model**

```ts
// next.config.ts
const nextConfig = {
  cacheComponents: true,
}
export default nextConfig
```

**2. Write your data function with `"use cache"`**

```ts
// lib/data/products.ts
import { unstable_cacheLife as cacheLife, unstable_cacheTag as cacheTag } from 'next/cache'

export async function getProduct(id: string) {
  'use cache'
  cacheLife('hours')        // serve from cache for ~1 hour; revalidate in background
  cacheTag(`product-${id}`) // label this entry for on-demand invalidation
  cacheTag('products')      // also label with a broader tag for bulk invalidation

  const res = await fetch(`https://api.example.com/products/${id}`)
  if (!res.ok) throw new Error('fetch failed')
  return res.json()
}
```

> The `unstable_` prefix on the imports will drop once the API stabilizes. Check the current docs for the exact import path for your Next.js version.

**3. Call it from a Server Component — no changes needed**

```tsx
// app/products/[id]/page.tsx
import { getProduct } from '@/lib/data/products'

export default async function ProductPage({ params }: { params: { id: string } }) {
  const product = await getProduct(params.id)   // hits the Data Cache; network only on miss
  return <h1>{product.name}</h1>
}
```

**4. Invalidate on mutation**

```ts
// app/actions/updateProduct.ts
'use server'
import { revalidateTag } from 'next/cache'

export async function updateProduct(id: string, data: FormData) {
  // ... write to DB ...
  revalidateTag(`product-${id}`)   // invalidates only this product's cache entry
  // or: revalidateTag('products') to bust the whole products list
}
```

**5. Verify hit vs. miss**

Add a timestamp to your data function to make cache hits observable:

```ts
export async function getProduct(id: string) {
  'use cache'
  cacheLife('hours')
  cacheTag(`product-${id}`)

  console.log(`[CACHE MISS] fetching product ${id} at`, new Date().toISOString())
  const res = await fetch(`https://api.example.com/products/${id}`)
  return res.json()
}
```

On the first request you'll see the log line in your terminal. On subsequent requests within the cache lifetime, you'll see nothing — the function body never runs. After you call `revalidateTag(`product-${id}`)`, the next request will log again.

---

## Produce the Artifact

Build this cached data layer in a fresh Next.js 15+ app. Start from a project with `cacheComponents: true` set.

**File: `lib/data/posts.ts`**

```ts
import {
  unstable_cacheLife as cacheLife,
  unstable_cacheTag as cacheTag,
} from 'next/cache'

// Simulated DB — replace with real fetch/query
const DB: Record<string, { title: string; body: string; updatedAt: number }> = {
  '1': { title: 'Hello World', body: 'First post.', updatedAt: Date.now() },
  '2': { title: 'Caching Deep Dive', body: 'Layer by layer.', updatedAt: Date.now() },
}

export async function getPost(id: string) {
  'use cache'
  cacheLife('minutes')     // stale after a few minutes; revalidates in background
  cacheTag(`post-${id}`)
  cacheTag('posts')

  console.log(`[DATA CACHE MISS] getPost(${id}) at`, new Date().toISOString())

  // Artificial delay to make cache hits obvious
  await new Promise((r) => setTimeout(r, 300))

  const post = DB[id]
  if (!post) return null
  return { ...post, id }
}

export async function listPosts() {
  'use cache'
  cacheLife('minutes')
  cacheTag('posts')

  console.log(`[DATA CACHE MISS] listPosts() at`, new Date().toISOString())
  await new Promise((r) => setTimeout(r, 200))
  return Object.entries(DB).map(([id, p]) => ({ id, title: p.title }))
}
```

**File: `app/posts/page.tsx`**

```tsx
import { listPosts } from '@/lib/data/posts'
import Link from 'next/link'

export default async function PostsPage() {
  const posts = await listPosts()
  return (
    <ul>
      {posts.map((p) => (
        <li key={p.id}>
          <Link href={`/posts/${p.id}`}>{p.title}</Link>
        </li>
      ))}
    </ul>
  )
}
```

**File: `app/posts/[id]/page.tsx`**

```tsx
import { getPost } from '@/lib/data/posts'
import { notFound } from 'next/navigation'

export default async function PostPage({ params }: { params: { id: string } }) {
  const post = await getPost(params.id)
  if (!post) notFound()
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
    </article>
  )
}
```

**File: `app/actions/invalidate.ts`**

```ts
'use server'
import { revalidateTag } from 'next/cache'

export async function invalidatePost(id: string) {
  revalidateTag(`post-${id}`)
}

export async function invalidateAllPosts() {
  revalidateTag('posts')
}
```

**What to observe:**

1. Visit `/posts/1` — note the 300ms delay and the `[DATA CACHE MISS]` log.
2. Refresh the page — no log, instant response. The Data Cache served the result.
3. Call `invalidatePost('1')` via a form or test script.
4. Visit `/posts/1` again — the log reappears and the 300ms is back. Cache miss confirmed.
5. Try visiting `/posts/1` and `/posts/2` in the same render pass — only one `listPosts()` log line, because request memoization deduplicates the call within a single render.

---

## Pitfalls

### Pitfall 1: Expecting the old `fetch` caching behavior in Next.js 15+

**Symptom:** You removed `{ cache: 'no-store' }` from a fetch and expected it to cache, but nothing changed. Or vice versa — you expected data to be fresh and it was stuck.

**Fix:** The `fetch` caching semantics changed across major versions. In the `cacheComponents: true` model, `fetch` calls are **not automatically cached**. Wrap the function with `"use cache"` to opt in explicitly. Don't rely on the old `next: { revalidate: 60 }` option on `fetch` — use `cacheLife()` inside a `"use cache"` scope instead.

---

### Pitfall 2: Putting `"use cache"` on a component that reads user-specific data

**Symptom:** User A's data appears for User B after a cache hit.

**Fix:** `"use cache"` caches by the *inputs* to the function (its arguments and closed-over values become the cache key). If you call `getUser(userId)`, different `userId` values produce different cache entries — that's fine. The danger is when user-specific data is read *inside* the cached function from ambient context (cookies, headers) rather than from arguments. The cache key won't capture that ambient context, and you'll get cross-user leakage.

Rule: anything that varies per user must be an **explicit argument** to the cached function, not read from context inside it.

```ts
// WRONG — reads auth context inside the cache boundary
export async function getUserDashboard() {
  'use cache'
  const session = await getSession()  // ← invisible to the cache key
  return fetchDashboardData(session.userId)
}

// RIGHT — takes userId as an explicit argument; cache key includes it
export async function getUserDashboard(userId: string) {
  'use cache'
  cacheTag(`dashboard-${userId}`)
  return fetchDashboardData(userId)
}
```

For truly private, per-user data that should never be shared across users, use `"use cache private"` (a variant of the directive that scopes the cache entry to the current user session). Check current docs for availability.

---

### Pitfall 3: Forgetting to `revalidateTag` after a mutation — and wondering why the Router Cache still shows old data

**Symptom:** You updated a record in a Server Action. The database is correct. But the page still shows the old data after navigating back to it.

**What's happening:** The mutation updated the DB, but the Data Cache entry still has the old value. The Full Route Cache still has the old HTML. The Router Cache in the browser still has the old RSC payload. Nothing told any of those layers to invalidate.

**Fix:** Always call `revalidateTag()` inside your Server Action for every cache tag that covers the data you mutated. Be precise — tag individual records (`product-${id}`) and collections (`products`) separately so you can invalidate at the right granularity.

```ts
'use server'
import { revalidateTag } from 'next/cache'

export async function updateProduct(id: string, formData: FormData) {
  await db.product.update({ where: { id }, data: { name: formData.get('name') } })
  revalidateTag(`product-${id}`)  // bust the single-product cache
  revalidateTag('products')       // bust any list that includes this product
}
```

---

### Pitfall 4: Treating the Router Cache as if it's controllable from the server

**Symptom:** You invalidated the Data Cache. The server renders fresh data. But a user who has the tab open sees old data for another 30 seconds.

**What's happening:** The Router Cache in the browser has its own TTL for prefetched routes. It's a client-side cache; the server cannot directly evict it.

**Fix:** Server Actions automatically invalidate the Router Cache for the routes they touch. If you need the user to see fresh data immediately after a mutation, make sure the mutation goes through a Server Action (not a raw API call) and that the action calls `revalidateTag()` or `revalidatePath()`. You can also call `router.refresh()` on the client after the action resolves, which forces the browser to re-fetch the current route's RSC payload.

---

### Pitfall 5: Nesting `"use cache"` boundaries incorrectly

**Symptom:** A component marked `"use cache"` calls another function also marked `"use cache"`. The inner cache entry never seems to update independently.

**What's happening:** `"use cache"` boundaries can be nested, but the outer cache captures the *serialized output* of the inner one. If the inner function's cache is invalidated and recomputed, the outer function's cached output still contains the old inner result until the outer cache is also invalidated.

**Fix:** Design your cache tag taxonomy so that invalidating a parent tag also invalidates all child entries. Or, keep the `"use cache"` boundary at the leaf (data-fetching) level only, and let the composing components remain dynamic. Don't cache the composition, cache the atoms.

---

### Pitfall 6: `cacheLife` profile names without verifying the current defaults

**Symptom:** You used `cacheLife('hours')` and assumed it means "exactly one hour," then built expiry logic around that assumption.

**Fix:** The built-in profiles (`'seconds'`, `'minutes'`, `'hours'`, `'days'`, `'weeks'`, `'max'`) are named approximations, not exact durations. The actual `stale`, `revalidate`, and `expire` values they map to can change between Next.js versions. For production, define your own named profiles in `next.config.ts` with explicit second values, so your cache lifetimes are not version-dependent:

```ts
// next.config.ts
const nextConfig = {
  cacheComponents: true,
  experimental: {
    cacheLife: {
      'product-detail': {
        stale: 300,        // serve stale for 5 minutes
        revalidate: 900,   // trigger background revalidation at 15 minutes
        expire: 3600,      // hard expire at 1 hour
      },
      'homepage-feed': {
        stale: 60,
        revalidate: 300,
        expire: 600,
      },
    },
  },
}
```

Then use `cacheLife('product-detail')` in your data functions. The exact config key location may change — verify against the current docs.

---

## Scenario: Reasoning Through a Stale Value

Here's a concrete scenario to practice the mental model. Work through it yourself before reading the answer.

**Setup:**
- `/products/42` is a statically rendered page
- `getProduct('42')` is marked `"use cache"` with `cacheLife('hours')` and `cacheTag('product-42')`
- An admin updated the product name in the DB 2 minutes ago
- A user visits `/products/42` and sees the old name

**Walk each layer:**

| Layer | State | Reason |
|---|---|---|
| Router Cache | Miss (first visit) | User hasn't visited this URL in this tab session |
| Full Route Cache | Hit | Route was statically rendered at build time and hasn't been invalidated |
| Data Cache | Hit (stale) | `cacheLife('hours')` hasn't expired; no `revalidateTag` was called on mutation |
| Request Memoization | N/A | No re-render happened; Full Route Cache served the response |

**Why the user sees old data:** The Full Route Cache served the entire response from before the admin update. Neither the Data Cache nor the Full Route Cache was invalidated after the DB write.

**The fix:** The admin's update action should call `revalidateTag('product-42')`. That evicts the Data Cache entry. The Full Route Cache is then also invalidated. The next visitor triggers a fresh render, which fetches from the DB, populates the Data Cache with the new value, and stores the new HTML in the Full Route Cache.

---

## Terms Used

**Request Memoization**
Per-render deduplication of identical function calls. Implemented via `React.cache()`. Scoped to one server render; discarded after it completes. Not configurable.

**Data Cache**
Persistent server-side key-value store for fetch results and `"use cache"` return values. Survives across requests and deployments. The main cache you interact with via `cacheLife`, `cacheTag`, and `revalidateTag`.

**Full Route Cache**
Server-side store of the complete rendered output (HTML + RSC payload) for a route. Derived from the Data Cache. Invalidated automatically when its Data Cache dependencies are invalidated.

**Router Cache**
Client-side in-memory store of prefetched RSC payloads. Lives in the browser tab. Evicted on full page reload or Server Action mutation.

**`"use cache"` directive**
A React/Next.js directive placed at the top of a file or function to mark it as cacheable. The function's return value is stored in the Data Cache, keyed by the function's arguments.

**`cacheLife(profile)`**
Called inside a `"use cache"` scope to set the cache lifetime. Accepts a named profile string (`'minutes'`, `'hours'`, etc.) or a custom profile defined in `next.config.ts`. Controls `stale`, `revalidate`, and `expire` durations.

**`cacheTag(tag)`**
Called inside a `"use cache"` scope to label a cache entry with a string tag. Multiple tags can be applied. Used to target `revalidateTag()` for on-demand invalidation.

**`revalidateTag(tag)`**
Called in a Server Action or Route Handler to invalidate all Data Cache entries bearing a given tag. Cascades: also invalidates Full Route Cache entries that depend on those Data Cache entries, and Router Cache entries for the affected routes.

**`revalidatePath(path)`**
Like `revalidateTag` but scoped to a specific URL path instead of a tag. A blunter instrument — use tags for precision.

**Cache Components model (`cacheComponents: true`)**
The modern Next.js caching architecture (introduced in v15, graduated in v16) in which caching is opt-in via `"use cache"` rather than opt-out via `{ cache: 'no-store' }`. Supersedes the older per-fetch cache options pattern.

**stale / revalidate / expire**
The three time dimensions in a `cacheLife` profile. `stale` = serve from cache without revalidation; `revalidate` = serve stale while triggering background regeneration; `expire` = hard remove the entry. All in seconds.

---

## Going Deeper

You now have a precise map of the four cache layers and the tools to control the Data Cache. The next rung asks: given that you *can* cache anything and invalidate it on demand, how do you *design* the tag taxonomy and the invalidation wiring so that nothing is ever silently stale?

**Study next:**
- The Next.js caching guide and the `cacheTag` / `cacheLife` API references on nextjs.org — pin these; they update frequently
- How `generateStaticParams` interacts with the Full Route Cache at build time
- The `"use cache private"` directive for per-user caching boundaries
- How CDN edge caches (Vercel Edge Network, Cloudflare) sit *outside* these four layers and require their own invalidation

**Bridge to L08 — Revalidation and Invalidation Strategy:**
Knowing the layers is necessary but not sufficient. Rung 8 takes the tools you learned here — `cacheTag`, `revalidateTag`, and `cacheLife` — and teaches you to design a tag taxonomy that scales: how to name tags, how to model the relationships between entities and their cached representations, and how to wire mutations so that every write produces exactly the right set of invalidations — not too few (stale data) and not too many (performance-killing cache churn).
