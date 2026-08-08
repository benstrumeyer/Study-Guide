# Static, Dynamic, and Revalidated Rendering
> **Control when your pages render**: Choose build-time, request-time, or time-based revalidation for every route — deliberately, not by accident.

**Tier:** Intermediate  ·  **Lesson handle:** Take one route and render it three ways — prerendered at build, revalidated on an interval, and fully dynamic per request — proving each by inspecting build output and response headers. Write a one-paragraph decision guide for which mode a given page should use.

---

## Intuition

Imagine a newspaper. Some sections are printed once and never change — the crossword puzzle is identical in every copy that rolls off the press. Other sections are printed fresh every hour — the stock ticker in a financial edition. And some pages are personalised per reader — the subscriber's name on the mailing label, or a paywalled article that checks your account before rendering.

Next.js gives you all three modes for every route, and the right mental model is to think of **when HTML is produced**, not where:

| Mode | When HTML is produced | Analogy |
|---|---|---|
| **Static (SSG)** | Once, at `next build` | Crossword: printed once, served forever |
| **Revalidated (ISR)** | At build, then refreshed on a timer | Financial edition: re-printed every N minutes |
| **Dynamic (SSR)** | On every incoming request | Personalised mailing label: generated per reader |

The big insight is that these are not global settings for your whole app — they are **per-route decisions**. A marketing homepage can be fully static while the dashboard next to it is fully dynamic, and the product catalogue uses ISR. You control this with a handful of explicit exports at the top of any `page.tsx` or `layout.tsx`.

---

## What's actually happening

### The rendering spectrum

When you run `next build`, Next.js analyses each route. By default (with `dynamic = 'auto'`), it tries to pre-render as much as possible. The moment it detects a **dynamic signal** in a route, it switches that route to per-request rendering.

**Dynamic signals in Next.js 15 App Router:**
- Calling `cookies()` or `headers()` (from `next/headers`)
- Reading `searchParams` in a page component (the prop, not the URL)
- A `fetch()` call with `{ cache: 'no-store' }` or an explicit `revalidate: 0`
- The route segment export `export const dynamic = 'force-dynamic'`

Any one of these is enough to make the entire route render on every request.

### The Next.js 15 caching shift

This is the single biggest gotcha to internalise: **Next.js 15 changed the default fetch behaviour**. In Next.js 13 and 14, `fetch()` was cached aggressively by default — every request was memoised and stored in the Data Cache. In Next.js 15, **`fetch()` calls are not cached by default**. A bare `fetch('https://api.example.com/data')` will execute fresh on every render.

However — and this is subtle — an uncached fetch does *not* by itself make your route dynamic (render per request). The route can still be pre-rendered at build time; it just means the fetched data won't be stored in any persistent cache layer. To get ISR behaviour, you must explicitly opt in via `revalidate`.

### Route segment config knobs

These are module-level exports you place in a `page.tsx`, `layout.tsx`, or `route.ts` file. Next.js reads them at build time and at runtime.

```ts
// The two most important knobs:
export const dynamic = 'auto' | 'force-dynamic' | 'error' | 'force-static'
export const revalidate = false | 0 | <number in seconds>
```

**`dynamic`:**
- `'auto'` — default; Next.js decides based on what the route uses
- `'force-static'` — always pre-render, even if the route uses `cookies()` (those calls return empty values)
- `'force-dynamic'` — always render per request, equivalent to `revalidate: 0`
- `'error'` — pre-render statically; throw a build error if the route uses any dynamic API (useful as a guard)

**`revalidate`:**
- `false` — cache forever (static, never revalidate)
- `0` — never cache (fully dynamic, same as `force-dynamic`)
- `60` — ISR: serve the cached version, but regenerate in the background if more than 60 seconds have passed since last generation

### generateStaticParams: static pages with dynamic segments

Dynamic routes like `app/products/[slug]/page.tsx` would otherwise be unknown at build time. `generateStaticParams` tells Next.js which parameter values to pre-render:

```ts
export async function generateStaticParams() {
  const products = await db.products.findMany({ select: { slug: true } })
  return products.map((p) => ({ slug: p.slug }))
}
```

Next.js will call this function at build time, pre-render one HTML file per returned slug, and serve them all statically. By default, any slug *not* in the list will be rendered dynamically on first request and then cached. If you add `export const dynamicParams = false`, any unknown slug will 404 instead.

### What the build output tells you

After `next build`, the CLI prints a route map. The symbols matter:

```
Route (app)                   Size     First Load JS
┌ ○ /                         1.2 kB        85 kB
├ ƒ /dashboard                2.1 kB        87 kB
├ ○ /products/[slug]          1.8 kB        86 kB
│   ├ /products/shoes
│   └ /products/hats
└ ◐ /blog/[slug]              1.5 kB        86 kB

○  (Static)   prerendered as static content
ƒ  (Dynamic)  server-rendered on demand
◐  (Partial)  uses Partial Pre-Rendering (PPR)
```

`○` is your goal for anything that doesn't need freshness or personalisation. `ƒ` is the right choice for auth-gated or real-time routes. If you see `ƒ` and expected `○`, something in that route is emitting a dynamic signal — often an accidental `cookies()` call somewhere in a shared layout.

### Response headers as proof

On Vercel (and most ISR-compatible hosting), you can curl a page and read the `x-nextjs-cache` response header:

- `HIT` — served from the edge cache; no server work done
- `MISS` — first request; generated now and cached for next time
- `STALE` — served the stale cached version while a background regeneration runs (the ISR "stale-while-revalidate" pattern)
- `REVALIDATED` — the page was just regenerated and this response is fresh

For self-hosted deployments, the header may not be present; instead look at `cache-control` or your own server logs. Always check the official docs for your specific hosting platform, as header names and semantics can vary.

---

## The workflow (copy this)

Work through these steps on a single route — for example, `app/posts/[slug]/page.tsx` in a small blog.

**1. Start with a blank route and observe the default**

```bash
# Create the route
mkdir -p app/posts/\[slug\]
touch app/posts/\[slug\]/page.tsx
```

```tsx
// app/posts/[slug]/page.tsx
export default async function PostPage({ params }: { params: { slug: string } }) {
  const post = await fetch(`https://jsonplaceholder.typicode.com/posts/1`).then(r => r.json())
  return <article><h1>{post.title}</h1><p>{post.body}</p></article>
}
```

Run `next build`. You will see `ƒ` next to `/posts/[slug]` because Next.js 15 treats un-configured dynamic routes as dynamic by default when the segment is unknown.

**2. Make it fully static with generateStaticParams**

```tsx
// app/posts/[slug]/page.tsx
export async function generateStaticParams() {
  // Fetch the known slugs at build time
  const posts = await fetch('https://jsonplaceholder.typicode.com/posts')
    .then(r => r.json())
  return posts.slice(0, 5).map((p: { id: number }) => ({ slug: String(p.id) }))
}

export default async function PostPage({ params }: { params: { slug: string } }) {
  const post = await fetch(
    `https://jsonplaceholder.typicode.com/posts/${params.slug}`
  ).then(r => r.json())
  return <article><h1>{post.title}</h1><p>{post.body}</p></article>
}
```

Run `next build` again. You will now see `○` with the slugs listed beneath the route. These pages are HTML files on disk. No server runs when they are served.

**Verify:** Check `.next/server/app/posts/` — you should see `1.html`, `2.html`, etc.

**3. Add ISR: serve static, refresh on a timer**

```tsx
// app/posts/[slug]/page.tsx

// Revalidate the cached page every 60 seconds
export const revalidate = 60

export async function generateStaticParams() {
  const posts = await fetch('https://jsonplaceholder.typicode.com/posts')
    .then(r => r.json())
  return posts.slice(0, 5).map((p: { id: number }) => ({ slug: String(p.id) }))
}

export default async function PostPage({ params }: { params: { slug: string } }) {
  const post = await fetch(
    `https://jsonplaceholder.typicode.com/posts/${params.slug}`
  ).then(r => r.json())
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
      <small>Rendered at: {new Date().toISOString()}</small>
    </article>
  )
}
```

Now run `next build && next start`. Visit `/posts/1` twice within 60 seconds — the timestamp stays the same. Wait 60+ seconds and refresh — still the same (stale is served). Refresh once more — now the timestamp has updated (the revalidation ran in the background on your previous request).

**Verify with curl (on Vercel):**
```bash
curl -I https://your-app.vercel.app/posts/1 | grep x-nextjs-cache
# First request:  x-nextjs-cache: MISS
# Subsequent:     x-nextjs-cache: HIT
# After 60s:      x-nextjs-cache: STALE  (then REVALIDATED on next hit)
```

**4. Make it fully dynamic per request**

```tsx
// app/posts/[slug]/page.tsx

export const dynamic = 'force-dynamic'

export default async function PostPage({ params }: { params: { slug: string } }) {
  const post = await fetch(
    `https://jsonplaceholder.typicode.com/posts/${params.slug}`,
    { cache: 'no-store' }   // Belt and suspenders: explicit no-store
  ).then(r => r.json())

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.body}</p>
      <small>Rendered at: {new Date().toISOString()}</small>
    </article>
  )
}
```

Run `next build`. The route is now `ƒ`. Every request runs the component on the server, calls the API, and sends fresh HTML. The timestamp changes on every refresh.

**Verify:** The `x-nextjs-cache` header will not appear (or will be `MISS` always), and `cache-control` will typically be `no-store` or `private`.

---

## Produce the artifact

Below is the three-mode template you should copy into your project, replace the data-fetching URL, and then prove each mode works as shown above. Keep all three versions in separate git branches so you can diff them.

```tsx
// ============================================================
// MODE 1: Fully Static (SSG)
// Route: app/posts/[slug]/page.tsx
// ============================================================
import { notFound } from 'next/navigation'

export async function generateStaticParams() {
  const res = await fetch('https://api.example.com/posts')
  if (!res.ok) return []
  const posts: Array<{ slug: string }> = await res.json()
  return posts.map((p) => ({ slug: p.slug }))
}

// Uncomment to 404 any slug not returned above:
// export const dynamicParams = false

export default async function PostPage({ params }: { params: { slug: string } }) {
  const res = await fetch(`https://api.example.com/posts/${params.slug}`)
  if (!res.ok) notFound()
  const post = await res.json()
  return <article><h1>{post.title}</h1><p>{post.body}</p></article>
}
```

```tsx
// ============================================================
// MODE 2: ISR — static shell, revalidated every N seconds
// Route: app/posts/[slug]/page.tsx
// ============================================================
import { notFound } from 'next/navigation'

export const revalidate = 300 // 5 minutes — tune to your freshness needs

export async function generateStaticParams() {
  const res = await fetch('https://api.example.com/posts')
  if (!res.ok) return []
  const posts: Array<{ slug: string }> = await res.json()
  return posts.map((p) => ({ slug: p.slug }))
}

export default async function PostPage({ params }: { params: { slug: string } }) {
  const res = await fetch(`https://api.example.com/posts/${params.slug}`)
  if (!res.ok) notFound()
  const post = await res.json()
  return <article><h1>{post.title}</h1><p>{post.body}</p></article>
}
```

```tsx
// ============================================================
// MODE 3: Fully Dynamic (SSR) — rendered per request
// Route: app/posts/[slug]/page.tsx
// ============================================================
import { cookies } from 'next/headers'
import { notFound } from 'next/navigation'

export const dynamic = 'force-dynamic'

export default async function PostPage({ params }: { params: { slug: string } }) {
  const cookieStore = cookies()
  const token = cookieStore.get('auth-token')?.value

  const res = await fetch(`https://api.example.com/posts/${params.slug}`, {
    cache: 'no-store',
    headers: { Authorization: `Bearer ${token ?? ''}` },
  })
  if (!res.ok) notFound()
  const post = await res.json()
  return <article><h1>{post.title}</h1><p>{post.body}</p></article>
}
```

**Decision guide (one paragraph):**

> Choose **static** when the content does not change between deployments — marketing pages, blog posts that are edited via CMS and re-deployed, documentation. Choose **ISR** when the content changes on a known schedule or can tolerate a bounded staleness window — a product catalogue updated nightly, a leaderboard that refreshes every few minutes. ISR gives you static-level performance (edge-cached HTML, no per-request server work) while guaranteeing eventual freshness without a full rebuild. Choose **dynamic** when the response must reflect information that is unique to this specific request — the authenticated user's data, personalised recommendations, real-time inventory, or anything that reads `cookies()` or `headers()`. If you are unsure, start with ISR at a short interval (30–60 seconds) and tighten to dynamic only if you prove that staleness causes real user-visible bugs.

```mermaid
flowchart TD
    A["Does the route read cookies(), headers(), or searchParams?"] -->|Yes| D["Dynamic (SSR)<br/>force-dynamic"]
    A -->|No| B{"Can staleness be tolerated for a bounded window?"}
    B -->|No, must match the source exactly| C["Static (SSG)<br/>no revalidate"]
    B -->|Yes, a bounded window is fine| E["ISR<br/>revalidate: N seconds"]
```
*The three rendering modes are really one decision, asked in order: freshness requirement first, tolerance for staleness second.*

---

## Pitfalls

### 1. Accidentally opting a layout into dynamic rendering

**Mistake:** Calling `cookies()` or `headers()` inside a `layout.tsx` that wraps many routes. Because a layout's rendering mode propagates, every child route becomes dynamic even if the pages themselves have no dynamic signals.

**Fix:** Move dynamic API calls as deep as possible — into the specific page or a leaf component that actually needs them. Keep layouts as close to static as you can.

---

### 2. Assuming uncached fetch = dynamic route

**Mistake:** Writing a bare `fetch('...')` in a page and expecting it to re-run on every request.

**Fix:** An uncached fetch in Next.js 15 does not make your route dynamic by itself — it just means the fetch won't be stored in the Data Cache. To guarantee per-request rendering, use `export const dynamic = 'force-dynamic'` or read a dynamic API like `cookies()`. If you want ISR-style freshness without per-request rendering, add `export const revalidate = N`.

---

### 3. Forgetting generateStaticParams for dynamic segments

**Mistake:** Creating `app/products/[slug]/page.tsx` and expecting it to be static at build time. Without `generateStaticParams`, Next.js does not know what slugs exist.

**Fix:** Always pair dynamic route segments with `generateStaticParams` if you want build-time generation. If you want unknown slugs to be rendered dynamically on first access (and then ISR-cached), omit `generateStaticParams` and set `revalidate` — but understand that first-visitor latency will be higher.

---

### 4. Using `revalidate` and `force-dynamic` together

**Mistake:** Exporting both `export const revalidate = 60` and `export const dynamic = 'force-dynamic'` expecting one to win cleanly.

**Fix:** `force-dynamic` overrides `revalidate`. The route will render per-request with no caching. If you want ISR, remove `force-dynamic`. If you genuinely want some fetches cached and some not, use `fetch`-level cache options (`{ next: { revalidate: 60 } }`) rather than the route-level knob.

---

### 5. Relying on `export const revalidate` for data that must be user-specific

**Mistake:** Building a "my orders" page with `revalidate = 60`, thinking users will see their own orders refreshed every minute.

**Fix:** ISR generates *one* HTML file per URL. If the URL is `/orders` (without a user-specific segment), every user gets the same cached HTML. User-specific data requires either dynamic rendering or a static shell with client-side data fetching. Never use ISR for personalised content.

---

### 6. Not verifying build output after changes

**Mistake:** Adding a `cookies()` call, assuming the route is still static, and shipping to production where the page suddenly renders slowly.

**Fix:** Run `next build` locally and check the route map (the `○` / `ƒ` legend) before every deploy. This takes seconds and catches rendering mode regressions immediately.

---

### 7. dynamicIO / use cache (Next.js 15+ experimental)

In Next.js 15, Vercel introduced an experimental `dynamicIO` flag alongside a `use cache` directive that offers more granular, component-level caching — going beyond the route-level `revalidate` knob. In Next.js 16, this was further unified into `cacheComponents`. These features are evolving rapidly. The `revalidate` and `dynamic` segment config exports documented in this lesson remain stable and are the correct defaults for production apps today. Check the [official Next.js docs](https://nextjs.org/docs) for the current status of experimental cache features before adopting them.

---

## Terms used

**SSG (Static Site Generation)**
HTML is produced once at `next build` and stored on disk (or a CDN). No server runs at request time. Also called "pre-rendering."

**ISR (Incremental Static Regeneration)**
A hybrid mode: pages are pre-rendered at build (or on first request), then re-generated in the background after a configured time interval. Subsequent requests within the interval are served the stale cached version while regeneration happens ("stale-while-revalidate").

**SSR (Server-Side Rendering)**
HTML is produced on the server for each incoming request. Required for personalised or real-time content.

**Route Segment Config**
Module-level `export const` declarations (`dynamic`, `revalidate`, `dynamicParams`, `fetchCache`, `runtime`, `preferredRegion`) that override Next.js's automatic rendering-mode detection for a given layout, page, or route handler.

**`dynamic` (route segment export)**
Controls whether Next.js is allowed to pre-render a route. Values: `'auto'` (decide automatically), `'force-static'` (always static), `'force-dynamic'` (always per-request), `'error'` (static or build error).

**`revalidate` (route segment export)**
Seconds after which Next.js should consider a cached page stale and trigger a background regeneration. `false` = cache forever; `0` = never cache (dynamic).

**`generateStaticParams`**
An async function exported from a dynamic-segment page that returns the array of param objects to pre-render at build time. Replaces `getStaticPaths` from the Pages Router.

**`dynamicParams`**
A route segment export (`true` or `false`) that controls whether slugs *not* returned by `generateStaticParams` are rendered on-demand (`true`, the default) or return a 404 (`false`).

**Dynamic signal**
Any API or pattern that forces per-request rendering: `cookies()`, `headers()`, `searchParams` prop, or a `no-store` / `revalidate: 0` fetch.

**Data Cache**
Next.js's persistent server-side cache for fetch responses. Separate from the Route Cache (edge CDN cache) and the in-memory request deduplication cache. In Next.js 15, fetch results are not stored here by default — you must opt in with `{ next: { revalidate: N } }`.

**`x-nextjs-cache` header**
A response header (present on Vercel and some other platforms) whose value — `HIT`, `MISS`, `STALE`, or `REVALIDATED` — reveals which layer served the response and whether ISR triggered a regeneration.

**Build output legend**
The route map printed by `next build`. `○` = static pre-rendered; `ƒ` = dynamic/server-rendered on demand; `◐` = Partial Pre-Rendering (PPR, covered in L09).

---

## Going deeper

**L03 recap:** In the previous lesson you learned how to fetch data server-side and stream slow UI with Suspense. That lesson established *how* to fetch; this lesson established *when* the fetching runs (build vs. interval vs. request).

**What to study next:**

1. **The Next.js docs on Route Segment Config** — read the full table of values: [nextjs.org/docs/app/api-reference/file-conventions/route-segment-config](https://nextjs.org/docs/app/api-reference/file-conventions/route-segment-config). The `runtime` and `fetchCache` options are worth knowing.

2. **`generateStaticParams` in depth** — especially the interaction with `dynamicParams` and how to handle fallback loading states when unknown slugs are rendered on first request.

3. **Vercel's `x-nextjs-cache` docs** — understand the full set of header values and what each implies about infrastructure behaviour.

**Bridge to L05 — Mutations with Server Actions:**
You now know how to control *when* a page renders and serves data. The next rung flips the direction: instead of reading data, you will write it. Server Actions are the App Router's answer to form submissions and mutations — and, critically, they are untrusted entry points that require auth and validation just like any API endpoint, regardless of how convenient they feel to write.
