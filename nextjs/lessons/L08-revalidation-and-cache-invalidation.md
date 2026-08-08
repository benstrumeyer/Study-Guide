# L08 — Revalidation and Invalidation Strategy
> **Closing the write→read loop**: Design a tag taxonomy and wire mutations to invalidations so data is both fast and never silently stale.

**Tier:** Expert  ·  **Lesson handle:** Extend the rung-7 cached layer so a Server Action mutation invalidates exactly the right tags and the UI reflects the change on next read, plus a webhook that revalidates on external data change. Design and document the tag taxonomy and justify each invalidation scope.

---

## Intuition

Imagine you run a public library. Every bookshelf has a label — "Mystery," "Biography," "New Arrivals." When a shipment of new mysteries arrives, a staff member walks straight to the Mystery shelf, pulls the old card catalogue entry, and replaces it. They do not re-catalogue the entire library. They also do not wait until next Tuesday's scheduled inventory; the shelf is wrong *right now*, so they fix it *right now*.

That is on-demand cache invalidation in one paragraph.

The alternative — time-based revalidation — is closer to "we re-inventory every shelf every Sunday at midnight, no matter what." Fine for data that naturally drifts (yesterday's weather, monthly traffic stats), but terrible for anything a user just changed. If a customer edits their profile and still sees the old name ten minutes later, the cache won the battle and lost the user.

The hard part is neither the API nor the concept. The hard part is **labelling the shelves correctly in the first place**. A cache entry with no tag, or a tag that is too broad, or a tag that is duplicated inconsistently, is worse than no cache at all — you either can't invalidate it, or you invalidate too much and cause a stampede. Designing the tag taxonomy is the expert-level skill this lesson teaches.

---

## What's actually happening

### The two revalidation modes, contrasted

Next.js gives you two knobs:

**Time-based revalidation** is set at the cache entry itself, inside a `'use cache'` scope, using `cacheLife()`. You specify three timing windows:

- `stale` — how long a client (browser, CDN edge) may serve this response without checking the origin at all.
- `revalidate` — after this window, the server will trigger a background refresh on the next request (stale-while-revalidate semantics: the old response still goes out while the fresh one bakes).
- `expire` — hard ceiling. After this duration the entry is evicted entirely; the next request blocks until fresh data is available.

Example profile:

```ts
// app/data/products.ts
import { unstable_cacheLife as cacheLife } from 'next/cache'

async function getProducts() {
  'use cache'
  cacheLife({ stale: 30, revalidate: 60, expire: 3600 })
  return db.product.findMany()
}
```

The names `stale`, `revalidate`, and `expire` must satisfy `stale ≤ revalidate ≤ expire`; Next.js validates this and throws at build time if violated. You can also define named profiles in `next.config.ts` under the `cacheLife` key and reference them by string (`cacheLife('products')`). Check the current docs for built-in profile names like `'seconds'`, `'minutes'`, `'hours'`, `'days'`, `'weeks'`, and `'max'` — these give you sensible defaults without inline numbers everywhere.

**On-demand (tag-based) invalidation** works on a completely different axis. A cache entry is tagged with one or more strings at write time via `cacheTag()`. When a mutation happens, you call `revalidateTag(tag)` or `updateTag(tag)`, and every cache entry that carries that tag is invalidated — across all pages, across all users.

```ts
// app/data/products.ts
import {
  unstable_cacheLife as cacheLife,
  unstable_cacheTag as cacheTag,
} from 'next/cache'

async function getProduct(id: string) {
  'use cache'
  cacheLife('hours')
  cacheTag('products', `product:${id}`)
  return db.product.findUnique({ where: { id } })
}
```

Two tags are applied here: a broad collection tag (`products`) and a narrow entity tag (`product:${id}`). This gives you two invalidation granularities without extra work.

### revalidateTag vs updateTag

This is a subtle but important distinction introduced in Next.js 15/16:

- `revalidateTag(tag)` uses **stale-while-revalidate** semantics. The stale entry is served immediately while the next request triggers a background refresh. The data eventually becomes fresh; there is a window where stale content is visible.
- `updateTag(tag)` **immediately expires** the entry. The next request blocks for fresh data. This is the right choice when a user performed the mutation themselves and needs to see their change reflected right away (read-your-own-writes). It is only available inside Server Actions, not Route Handlers or middleware.

Think of it this way: `revalidateTag` is "please refresh this shelf when you get a chance," while `updateTag` is "this shelf is wrong right now, lock it and restock before letting anyone see it."

```mermaid
sequenceDiagram
    participant User
    participant Action as Server Action
    participant Cache as Data Cache
    participant Webhook
    participant Handler as Route Handler

    User->>Action: submit edit to own data
    Action->>Cache: updateTag(tag)
    Cache-->>Action: entry expired immediately
    Action-->>User: next read blocks, then shows fresh data

    Webhook->>Handler: POST event, external change
    Handler->>Cache: revalidateTag(tag)
    Cache-->>Handler: entry marked stale, not purged
    Handler-->>Webhook: 200 OK
    Note over Cache: next request serves stale, refreshes in background
```
*Same cache, two different urgencies — read-your-own-writes needs the blocking version, a webhook does not.*

### revalidatePath — the blunt instrument

`revalidatePath(path, type?)` invalidates by URL rather than by tag. It is useful for a quick "reload this page," but it is less precise than tag-based invalidation:

- `revalidatePath('/blog/hello')` (no type) — invalidates that exact URL's leaf page tag.
- `revalidatePath('/blog/[slug]', 'page')` — invalidates all matching page segments but not nested pages below them.
- `revalidatePath('/blog/[slug]', 'layout')` — invalidates the layout and every page and nested layout beneath it.

The key limitation: `revalidatePath` does not directly reach into the Data Cache the way tags do. It marks the Router Cache entry stale, which causes the affected segments to re-render on next visit, which then causes data fetches to run — so the Data Cache gets refreshed indirectly. This means `revalidatePath` is appropriate for "I don't know what data changed on this page" situations but should not be your primary weapon. Prefer `revalidateTag` for surgical invalidation.

### draftMode for previews

`draftMode()` is a special escape hatch for content editors. When enabled (via a secure Route Handler that sets a signed HttpOnly cookie), all subsequent requests from that browser session bypass the cache entirely — even `'use cache'` scopes — and render dynamically. This lets a CMS editor preview unpublished content without it ever leaking into the public cached responses.

Key limitation to know: inside a `'use cache'` scope, you can read `draftMode().isEnabled` (because Next.js uses it to skip the cache entry), but you cannot call `cookies()`, `headers()`, or `draftMode().enable()` / `.disable()` — those are dynamic APIs that break the cache entry contract. Read them outside the cache boundary and pass values in as arguments.

```ts
// app/page.tsx
import { draftMode } from 'next/headers'
import { getPost } from '@/data/posts'

export default async function BlogPage({ params }: { params: { slug: string } }) {
  const { isEnabled } = await draftMode()
  // Pass isEnabled as an argument into the cached function,
  // so the cache key differs for draft vs. published requests
  const post = await getPost(params.slug, isEnabled)
  return <article>{post.body}</article>
}
```

```ts
// app/data/posts.ts
import { unstable_cacheTag as cacheTag, unstable_cacheLife as cacheLife } from 'next/cache'

export async function getPost(slug: string, isDraft: boolean) {
  'use cache'
  cacheLife('hours')
  cacheTag(`post:${slug}`)
  if (isDraft) {
    // return unpublished draft — cached separately keyed by isDraft=true
    return cms.getPostDraft(slug)
  }
  return cms.getPostPublished(slug)
}
```

---

## The workflow (copy this)

This is the canonical sequence for adding invalidation to a mutation. Follow every step in order.

**1. Identify the data the mutation touches.**
Write it down plainly: "Updating a product price touches `product:{id}` and the `products` collection listing."

**2. Ensure cacheTag is applied to all relevant fetches.**
Every `'use cache'` function that reads this data must call `cacheTag()` with the right tags before returning. Do this now, before you write the invalidation call — you can't retag entries that are already in the cache.

**3. Choose the granularity.**
For each tag you plan to invalidate, ask: "Could I invalidate a narrower tag instead?" Work from narrow to broad. Only escalate to a broader tag if you genuinely cannot express the change more precisely.

**4. Choose revalidateTag vs updateTag.**
If the mutation was triggered by the same user who will read the result, use `updateTag`. If the mutation was triggered externally (webhook, admin panel, cron job), use `revalidateTag`.

**5. Place the invalidation call after the write, inside the same Server Action.**

```ts
'use server'
import { revalidateTag, updateTag } from 'next/cache'
import { db } from '@/lib/db'
import { auth } from '@/lib/auth'

export async function updateProductPrice(id: string, newPrice: number) {
  // 1. Auth and validate (Server Actions are untrusted entry points)
  const session = await auth()
  if (!session?.user?.isAdmin) throw new Error('Unauthorized')
  if (typeof newPrice !== 'number' || newPrice < 0) throw new Error('Invalid price')

  // 2. Write
  await db.product.update({ where: { id }, data: { price: newPrice } })

  // 3. Invalidate: narrow entity tag first
  updateTag(`product:${id}`)       // user sees their change immediately
  revalidateTag('products:listing') // listing page refreshes in background
}
```

**6. Handle the webhook case in a Route Handler.**
Webhooks arrive from external systems, not user sessions. Use `revalidateTag` (not `updateTag`).

```ts
// app/api/webhooks/cms/route.ts
import { revalidateTag } from 'next/cache'
import { NextRequest, NextResponse } from 'next/server'

export async function POST(request: NextRequest) {
  // 1. Verify the webhook signature
  const signature = request.headers.get('x-cms-signature')
  const body = await request.text()
  if (!isValidSignature(body, signature, process.env.CMS_WEBHOOK_SECRET!)) {
    return NextResponse.json({ error: 'Invalid signature' }, { status: 401 })
  }

  // 2. Parse the event
  const event = JSON.parse(body) as { type: string; slug: string }

  // 3. Invalidate based on event type
  if (event.type === 'post.published' || event.type === 'post.updated') {
    revalidateTag(`post:${event.slug}`)
    revalidateTag('posts:listing')
  }
  if (event.type === 'post.deleted') {
    revalidateTag(`post:${event.slug}`)
    revalidateTag('posts:listing')
  }

  return NextResponse.json({ revalidated: true })
}
```

**7. Verify the loop end-to-end.**
Use `curl -X POST` to trigger the webhook in development, or perform the mutation in the UI, then check that the next page load returns fresh data. Add `console.log` around your `cacheTag` calls temporarily if you need to confirm which entries are being tagged.

---

## Produce the artifact

### Tag taxonomy document

Before writing a line of cache code, write this document for your project. Keep it in the repo (a markdown file or a `cache-tags.ts` constants file both work).

```ts
// lib/cache-tags.ts
// Source of truth for all cache tags in the application.
// Import these constants everywhere instead of using raw strings.

// ─── Collection tags ──────────────────────────────────────────────────────────
// Invalidate when ANY item in the collection changes.
// Used by listing pages and aggregate queries.
export const TAG_PRODUCTS_LISTING = 'products:listing'
export const TAG_POSTS_LISTING    = 'posts:listing'
export const TAG_USERS_LISTING    = 'users:listing'

// ─── Entity tags ─────────────────────────────────────────────────────────────
// Invalidate when one specific entity changes.
// Narrower than collection tags; prefer these when you know the ID.
export const tagProduct = (id: string) => `product:${id}`
export const tagPost    = (slug: string) => `post:${slug}`
export const tagUser    = (id: string) => `user:${id}`

// ─── Cross-cutting tags ───────────────────────────────────────────────────────
// Span multiple entity types. Use sparingly.
// Example: 'site:nav' covers navigation menus that aggregate products + pages.
export const TAG_SITE_NAV     = 'site:nav'
export const TAG_SITE_FOOTER  = 'site:footer'
```

### Annotated data layer

```ts
// app/data/products.ts
import { unstable_cacheLife as cacheLife, unstable_cacheTag as cacheTag } from 'next/cache'
import { TAG_PRODUCTS_LISTING, tagProduct } from '@/lib/cache-tags'
import { db } from '@/lib/db'

// Fetches the full product listing.
// Tagged with the collection tag only — no entity tags needed
// because this query doesn't fetch a single product.
export async function getProducts() {
  'use cache'
  cacheLife('hours')
  cacheTag(TAG_PRODUCTS_LISTING)
  return db.product.findMany({ orderBy: { name: 'asc' } })
}

// Fetches one product by ID.
// Tagged with both: entity tag for surgical invalidation,
// collection tag in case a listing page also caches this call.
export async function getProduct(id: string) {
  'use cache'
  cacheLife('hours')
  cacheTag(TAG_PRODUCTS_LISTING, tagProduct(id))
  return db.product.findUnique({ where: { id } })
}
```

### Server Action with correct invalidation

```ts
// app/actions/products.ts
'use server'
import { updateTag, revalidateTag } from 'next/cache'
import { TAG_PRODUCTS_LISTING, tagProduct } from '@/lib/cache-tags'
import { db } from '@/lib/db'
import { auth } from '@/lib/auth'

// Called by the product edit form (user-triggered mutation).
// updateTag on the entity: user sees change immediately.
// revalidateTag on collection: listing page refreshes in background.
export async function updateProduct(id: string, data: { name?: string; price?: number }) {
  const session = await auth()
  if (!session?.user?.isAdmin) throw new Error('Unauthorized')

  await db.product.update({ where: { id }, data })

  // Narrow first, then broad
  updateTag(tagProduct(id))
  revalidateTag(TAG_PRODUCTS_LISTING)
}

// Called by admin bulk-price tool (does not need read-your-own-writes).
// revalidateTag is fine; no specific user is waiting on the result.
export async function bulkUpdatePrices(updates: { id: string; price: number }[]) {
  const session = await auth()
  if (!session?.user?.isAdmin) throw new Error('Unauthorized')

  await db.$transaction(
    updates.map(({ id, price }) => db.product.update({ where: { id }, data: { price } }))
  )

  // Every entity was touched; invalidate the whole collection
  revalidateTag(TAG_PRODUCTS_LISTING)
  // Also invalidate each entity (price display on product detail pages)
  for (const { id } of updates) {
    revalidateTag(tagProduct(id))
  }
}
```

### CMS webhook Route Handler

```ts
// app/api/webhooks/cms/route.ts
import { revalidateTag } from 'next/cache'
import { NextRequest, NextResponse } from 'next/server'
import { TAG_POSTS_LISTING, tagPost } from '@/lib/cache-tags'
import { verifySignature } from '@/lib/webhook-auth'

export async function POST(request: NextRequest) {
  const rawBody = await request.text()
  const sig = request.headers.get('x-webhook-signature') ?? ''

  if (!verifySignature(rawBody, sig, process.env.CMS_WEBHOOK_SECRET!)) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }

  const { event, slug } = JSON.parse(rawBody) as { event: string; slug: string }

  switch (event) {
    case 'post.published':
    case 'post.updated':
    case 'post.unpublished':
    case 'post.deleted':
      revalidateTag(tagPost(slug))
      revalidateTag(TAG_POSTS_LISTING)
      break
    default:
      // Unknown events: log and ignore — don't throw
      console.warn('Unknown CMS event:', event)
  }

  return NextResponse.json({ ok: true })
}
```

### Draft mode Route Handlers

```ts
// app/api/draft/enable/route.ts
import { draftMode } from 'next/headers'
import { redirect } from 'next/navigation'
import { NextRequest } from 'next/server'

export async function GET(request: NextRequest) {
  const { searchParams } = request.nextUrl
  const secret = searchParams.get('secret')
  const slug   = searchParams.get('slug') ?? '/'

  // Validate against a shared secret stored in env
  if (secret !== process.env.DRAFT_SECRET) {
    return new Response('Invalid token', { status: 401 })
  }

  const draft = await draftMode()
  draft.enable()
  redirect(`/blog/${slug}`)
}

// app/api/draft/disable/route.ts
import { draftMode } from 'next/headers'
import { redirect } from 'next/navigation'

export async function GET() {
  const draft = await draftMode()
  draft.disable()
  redirect('/')
}
```

---

## Pitfalls

### 1. Tags applied only to some callers of the same data

**Symptom:** You call `revalidateTag('product:abc')`, but some pages still show stale data.

**Cause:** You tagged the data in `getProduct()` but the listing page calls `getProducts()` which was not tagged with `product:abc` — so it's a separate cache entry with no matching tag.

**Fix:** Apply entity tags broadly. If any cache entry includes data about product `abc`, it should carry `product:${id}`. The collection function can carry both the collection tag and entity tags if it fetches individual records. Alternatively, rely on the collection tag (`products:listing`) for the listing and accept that listing invalidation is slightly broader.

### 2. Using revalidateTag when you needed updateTag

**Symptom:** User edits their profile, clicks Save, is redirected to the profile page, and still sees the old name. Refreshing again fixes it.

**Cause:** `revalidateTag` serves the stale entry on the redirect and refreshes in the background. The user's read-your-own-write lands in the still-stale window.

**Fix:** Use `updateTag` in the Server Action for user-facing mutations where immediate consistency is required. Reserve `revalidateTag` for background/external mutations.

### 3. Over-broad invalidation causing cache stampedes

**Symptom:** After a mutation, your server spikes in CPU and database load for a few seconds. The mutation touched one product but you called `revalidateTag('products')` which is applied to the listings page, every product detail page, search results, and the homepage hero.

**Cause:** One tag is shared by too many cache entries. All of them expire at once; the next N concurrent requests all miss the cache simultaneously and all hit the database.

**Fix:** Use narrow entity tags and broad collection tags as separate labels. Only invalidate the collection tag when the listing genuinely changed (new item added, item deleted, sort order changed). If only one product's price changed, only invalidate `product:${id}`.

For very high-traffic listing pages, consider a staggered cache profile: set `stale` high enough that most users get instant responses even if the background refresh hasn't completed yet. The stampede problem is worst when `stale: 0` and `revalidate` is also 0 — every request blocks.

### 4. Forgetting to verify webhook signatures

**Symptom:** An attacker POSTs to `/api/webhooks/cms` and triggers unlimited revalidations, causing your cache to be constantly empty and your database to be hammered.

**Cause:** No signature check on the webhook Route Handler.

**Fix:** Always verify the signature before calling any `revalidateTag`. The verification code should run before you parse the body in any meaningful way.

### 5. Calling updateTag inside a Route Handler

**Symptom:** Runtime error: "`updateTag` is not available in this context."

**Cause:** `updateTag` is only available inside Server Actions. Route Handlers must use `revalidateTag`.

**Fix:** Use `revalidateTag` in Route Handlers. Accept that webhook-triggered invalidations won't have read-your-own-writes semantics — they don't need it because no specific user is waiting on the result.

### 6. Tags with dynamic IDs not matching at invalidation time

**Symptom:** You call `revalidateTag('product:' + productId)` in an action but the cache was tagged with `cacheTag(\`product:${product.id}\`)` — and you passed a numeric ID that was coerced to a number somewhere in the pipeline.

**Cause:** Tag strings must match exactly. `'product:42'` and `'product:042'` are different tags.

**Fix:** Centralize tag construction in a single file (`lib/cache-tags.ts`). All callers import the same `tagProduct(id: string)` function. This eliminates class-of-bug entirely.

### 7. Tagging after the response is already cached

**Symptom:** `cacheTag()` calls seem to be ignored; tags appear in the code but invalidation doesn't work.

**Cause:** `cacheTag()` must be called inside the `'use cache'` scope, and before the data is returned. It cannot be applied retroactively to entries already in the cache. If you add tags to an existing function and deploy, old cache entries (created before the tag was added) won't have the tag until they naturally expire.

**Fix:** After adding tags to a cached function, either wait for the natural `expire` window, or force a one-time revalidation of all affected entries (you can temporarily widen the invalidation scope for the first deploy). For new projects, add tags from day one.

### 8. draftMode not bypassing 'use cache' as expected

**Symptom:** Editors see cached (published) content even with draft mode enabled.

**Cause:** The `'use cache'` scope checks `draftMode().isEnabled` internally and should skip the cached entry, but this behavior depends on the function receiving `isEnabled` as part of its cache key arguments, or on the internal Next.js integration. Passing `isEnabled` explicitly into the cached function as an argument is the safer pattern — it ensures draft and non-draft calls have different cache keys.

**Fix:** Read `draftMode().isEnabled` in the Server Component (outside any cache scope) and pass it as an argument into the cached data function. This guarantees draft requests never reuse a non-draft cache entry.

---

## Terms used

**`cacheLife(profile)`**
A function called inside a `'use cache'` scope to set the time-based cache policy for that entry. Accepts a named profile string or an object with `stale`, `revalidate`, and `expire` keys (all in seconds). Validates that `stale ≤ revalidate ≤ expire`.

**`cacheTag(...tags)`**
A function called inside a `'use cache'` scope to associate one or more string labels with that cache entry. These labels are used by `revalidateTag` and `updateTag` to identify which entries to invalidate.

**`revalidateTag(tag)`**
Marks all cache entries carrying the given tag as stale. The next request to each entry triggers a background refresh (stale-while-revalidate). Available in Server Actions and Route Handlers.

**`updateTag(tag)`**
Immediately expires all cache entries carrying the given tag. The next request blocks until fresh data is fetched. Provides read-your-own-writes semantics. Only available in Server Actions.

**`revalidatePath(path, type?)`**
Marks the Router Cache entry for a given URL path as stale, causing the page to re-render on next visit. Less precise than tag-based invalidation because it works at the route level, not the data level. The `type` parameter (`'page'` or `'layout'`) controls how broadly nested segments are affected.

**stale-while-revalidate**
A caching strategy where a stale (expired) response is served immediately while a fresh version is fetched in the background. The next-next request receives the fresh version. Favors low latency over strict freshness.

**read-your-own-writes**
A consistency guarantee: after a user performs a write, their next read reflects that write. Requires `updateTag` (immediate expiration) rather than `revalidateTag` (background refresh).

**cache stampede**
A thundering-herd event where many concurrent requests all miss the cache simultaneously (because an entry expired), causing all of them to hit the origin/database at once. Avoided by using `stale` windows (clients serve old content while background refreshes happen) and by keeping invalidation scope narrow.

**tag taxonomy**
A deliberate naming convention for cache tags across an application. Defines which tags exist, what scope each covers, and which mutations invalidate which tags. The single most important design decision in a Next.js caching strategy.

**draft mode**
A Next.js feature that temporarily bypasses all caching for a specific browser session (identified by a signed HttpOnly cookie). Used to let CMS editors preview unpublished content without it appearing in public cached responses.

**`expire`**
The hard TTL on a cache entry. After this duration, the entry is evicted entirely and the next request blocks for fresh data, rather than serving stale content during a background refresh. Use for data that must never be more than N seconds old.

**entity tag**
A cache tag scoped to a single instance of a resource, e.g. `product:${id}`. Narrower than a collection tag; invalidating it affects only cache entries that reference that specific record.

**collection tag**
A cache tag scoped to a group of resources, e.g. `products:listing`. Broader than an entity tag; invalidating it affects all cache entries that list or aggregate items from that collection.

---

## Going deeper

### What to study next

**Vercel Data Cache internals (check current Vercel docs):** Understand how Vercel's edge infrastructure stores and routes Data Cache entries. The `stale` window maps to CDN TTLs, and `revalidate` maps to background revalidation requests routed to your origin. Knowing this helps you reason about geographic consistency — a cache entry revalidated in one edge region is not immediately available in another.

**Cache key construction:** Next.js constructs cache keys from the function's closure, arguments, and the URL context at call time. Understanding precisely what goes into a cache key prevents subtle bugs where two logically-identical calls produce separate cache entries (or worse, share one when they shouldn't).

**ISR vs on-demand:** Time-based revalidation (`cacheLife`) and on-demand invalidation (`revalidateTag`) are not mutually exclusive. A production strategy often combines them: long `expire` windows so entries are never permanently stale even if a webhook fails, with on-demand invalidation for immediate correctness on known mutations. The `expire` window is your safety net for invalidation failures.

**Testing invalidation:** Invalidation logic is notoriously hard to test in unit tests because it involves side effects on a shared cache. Consider integration tests that spin up a real Next.js dev server, perform a mutation, and assert the next HTTP response is fresh. The `next build && next start` pipeline in CI, combined with a mock CMS webhook, is a viable pattern.

### Bridge to L09

Now that you can make cached data both fast and correct, Lesson 9 turns to the *performance* side of the coin: Partial Prerendering (PPR), asset optimization, and bundle analysis. Where L07 and L08 taught you to reason about *correctness* of cached responses, L09 teaches you to measure *speed* — how to use the server/client boundary and the caching model as deliberate performance tools, and how to read the metrics that prove causation rather than just correlation.
