# ISR, Revalidation, and Streaming

> **Dynamic content at cached speeds**: serve a cached page instantly, regenerate it in the background, invalidate it surgically by tag, and stream the expensive parts so the browser never stares at a blank screen.

**Tier:** Intermediate  ·  **Lesson handle:** Ship a page using ISR with both a revalidation interval and on-demand tag-based invalidation, demonstrate stale-while-revalidate behavior, and stream a partial response — explaining how each mechanism interacts with the CDN cache layers from rung 5.

---

## Intuition

Picture a busy bakery with a display case.

Every morning the baker fills the case with fresh loaves. A customer walks in at 9:05 AM, grabs a loaf immediately — no waiting. At 10 AM the timer on the case expires. The next customer who walks in still gets a loaf from the case (it is not empty; that would be cruel), but while they are paying, the baker is already pulling a fresh batch from the oven. By the time the fourth customer arrives, the fresh batch is in the case. No customer ever waited for bread to bake.

That is Incremental Static Regeneration. The display case is the CDN cache. The loaf is a rendered HTML response. The timer is your `revalidate` interval. The baker in the background is a single serverless function invocation regenerating the page.

Now add one more feature: a QR code on each loaf that links to its supplier. When the supplier recalls a batch — a product is discontinued — the bakery can pull every loaf carrying that supplier's QR code from the case immediately, regardless of when the timer was set to expire. That is on-demand tag-based invalidation: `revalidateTag('supplier-abc')`.

Streaming is a third, orthogonal idea. Imagine the bakery also sells made-to-order sandwiches. The bread is ready immediately from the case, so the counterperson hands it across right away. The avocado is still being sliced. You receive your sandwich plate in two stages: bread first, toppings a few seconds later. You are eating sooner than if you had waited for everything to be assembled. The plate arrival time (time to first byte) is decoupled from assembly completion time (time to full render). Nothing about the avocado changed — it still takes the same time to slice — but your perceived wait is shorter.

These three ideas compose: a page can be ISR-cached, stream its shell immediately, and be invalidated on-demand when data changes.

---

## What's Actually Happening

### The two-layer ISR cache

When Vercel serves an ISR response it uses two distinct storage layers, and understanding the distinction is essential for reasoning about freshness and cost.

**Ephemeral CDN cache (edge).** This is the Vercel CDN described in rung 5. It is distributed across dozens of global Points of Presence (PoPs). When a cached ISR response exists at the PoP closest to the user, it is served directly from there with sub-millisecond overhead. This cache is ephemeral: Vercel makes no durability guarantee. A PoP can evict an entry at any time due to capacity pressure. If a PoP misses, it does not immediately invoke your function — it first consults durable storage.

**Durable ISR storage (single region).** This is a persistent object store that lives in the same region as your configured serverless function. Its retention window is generous — check current Vercel docs for the exact figure, but at the time of writing it is 31 days or until revalidation occurs, whichever comes first. This store is the source of truth for the ISR cache. When a CDN edge PoP misses, Vercel reads from the durable store and repopulates the edge cache. This is called **cache shielding**: your origin function is only invoked if the page is genuinely absent from both layers (first-ever render, revalidation triggered, or entry expired from durable storage).

**Per-deployment scoping.** The ISR cache is scoped to the deployment that generated it. A new deploy does not inherit ISR cache entries from the previous deploy. This is a direct consequence of the immutability model from rung 2: each deployment is a self-contained artifact. When you promote a new deployment to production, ISR pages are cold in cache and will warm lazily on first request. Existing visitors pinned to the previous deployment (via Skew Protection) continue to see that deployment's cache.

**Region alignment.** The durable store's region is pinned at build time based on your project's default function region. If you configure multiple regions, Vercel selects one durable store location for cost optimization. Every edge PoP in every region reads from this single durable store on a miss, then caches the result locally. This means a cache miss in Tokyo may briefly incur latency from a cross-region durable-store read before the Tokyo edge entry is populated. For most traffic shapes this matters only on the first request to a cold path; subsequent requests within the edge TTL are served locally.

### Time-based revalidation: stale-while-revalidate

When you declare a revalidation interval on a route — say 60 seconds — Next.js emits `Cache-Control` headers that encode the stale-while-revalidate contract:

```
s-maxage=60, stale-while-revalidate=<expire - revalidate>
```

Where `expire` defaults to a very large number (effectively one year) unless you override it. This tells caches:

- Treat the response as fresh for 60 seconds. Serve it without asking anyone.
- After 60 seconds, the response is stale. But do not block the next request. Serve the stale response immediately, and in the background regenerate.
- After `expire`, the response is too old to serve stale. Force a synchronous regeneration.

The background regeneration is a single invocation of your server function. Vercel implements **request collapsing**: if 500 users hit a stale path simultaneously, only one regeneration function runs. The other 499 receive the stale cached response while that one function completes. When it finishes, the new response is written to durable storage, the edge PoP cache is updated, and all subsequent requests see the fresh version.

```mermaid
sequenceDiagram
    participant U1 as User 1
    participant U2 as User 2
    participant E as Edge PoP
    participant S as Durable ISR Store
    participant F as Origin Function
    U1->>E: GET /articles/123
    E->>S: read cached entry
    S-->>E: entry past revalidate window
    E-->>U1: stale response
    U2->>E: GET /articles/123
    E-->>U2: stale response
    E->>F: single regeneration call
    F-->>E: fresh HTML
    E->>S: write fresh entry
```
*Request collapsing: many concurrent stale hits, one regeneration, everyone else served the stale copy.*

**Important nuance for Vercel specifically:** stale-while-revalidate at the pure CDN level is not what drives ISR regeneration on Vercel. The platform intercepts ISR logic at the edge routing layer, reads the cache entry's age and revalidation timestamp, and triggers background regeneration through its own mechanism. The `s-maxage` and `stale-while-revalidate` headers are what Vercel propagates to *other* intermediaries (browsers, upstream proxies) — but Vercel's own edge logic handles the regeneration orchestration internally.

### On-demand revalidation: revalidateTag and revalidatePath

Time-based revalidation is appropriate when "eventually consistent within N seconds" is acceptable. But many scenarios demand immediate invalidation: a CMS editor publishes a new article, a price changes in a product database, a moderation team removes a comment. For these cases you need on-demand revalidation.

**`revalidatePath(path)`** marks a specific URL path as invalid. The next request to that path triggers synchronous or background regeneration depending on your setup.

**`revalidateTag(tag)`** marks every cache entry that carries a given tag as invalid. This is the more powerful primitive because a single tag can span many pages. If you tag every fetch that reads from `products`, calling `revalidateTag('products')` invalidates every page that rendered with product data, regardless of how many URLs that is.

Tags are attached at the data-fetching level:

```typescript
// Inside a Server Component or server-side function
const data = await fetch('https://api.example.com/products', {
  next: { tags: ['products', 'products-category-shoes'] }
});
```

In Next.js 15+ you can also attach tags using the newer `cacheTag` function inside `use cache` scopes (see the newer APIs section below). The invalidation call then lives in a Route Handler or Server Action:

```typescript
// app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache';
import { NextRequest } from 'next/server';

export async function POST(request: NextRequest) {
  const secret = request.headers.get('x-revalidation-secret');
  if (secret !== process.env.REVALIDATION_SECRET) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }

  const { tag } = await request.json();
  revalidateTag(tag);
  return Response.json({ revalidated: true, tag });
}
```

Your CMS webhook calls this endpoint with the tag name when content changes. The invalidation takes effect on the next request to any path that used that tag.

**What revalidateTag actually does at the storage level.** It writes an invalidation record to the durable ISR store. When the edge receives the next request for a path affected by that tag, it checks the invalidation log, sees the entry is stale, and triggers regeneration. The edge CDN cache entry is also purged. This is why on-demand revalidation works even before the `s-maxage` window expires: the invalidation happens at Vercel's own layer, not at the HTTP cache header level.

### The newer Next.js caching API: `use cache`, `cacheTag`, `cacheLife`

Next.js 15 introduced and Next.js 16 stabilized a revised caching API that replaces the older `export const revalidate` route-segment config and `unstable_cache`. The key primitives:

**`use cache` directive.** Applied to an async function or component, it opts that function's return value into the cache. Functions marked `use cache` behave like memoized server operations: the same inputs produce the same cached output until invalidated.

```typescript
// app/components/ProductList.tsx
async function getProducts() {
  'use cache';
  cacheTag('products');
  cacheLife('hours');  // built-in profile: revalidate every hour

  const res = await fetch('https://api.example.com/products');
  return res.json();
}
```

**`cacheTag(tag)`** attaches tags to the current cache entry from within a `use cache` scope. These tags are then targetable by `revalidateTag`.

**`cacheLife(profile | config)`** sets the cache lifetime profile. Built-in profiles include `'seconds'`, `'minutes'`, `'hours'`, `'days'`, `'weeks'`. You can also pass a custom object with `stale`, `revalidate`, and `expire` fields for precise control:

```typescript
cacheLife({ stale: 30, revalidate: 60, expire: 86400 });
// stale: serve cached for 30s without checking
// revalidate: trigger background regeneration after 60s
// expire: force-expire after 24h regardless
```

**`updateTag` vs `revalidateTag`.** A newer `updateTag` function appeared in recent Next.js versions. The distinction: `revalidateTag` uses stale-while-revalidate semantics — the current visitor still gets the stale response, and the next render happens in the background. `updateTag` uses read-your-writes semantics — it expires the entry immediately and the next request will synchronously wait for a fresh render. Use `revalidateTag` when you want minimal latency impact on current visitors; use `updateTag` when you need the very next request to be guaranteed fresh (at the cost of that request's latency).

In Next.js 16 with Cache Components / PPR stable, `use cache` is the idiomatic path. The older `export const revalidate` pattern continues to work but is legacy. Verify the current state of these APIs in the Next.js docs before reaching for `unstable_cache`, which is being retired.

### Streaming: decoupling TTFB from total render time

Streaming is a separate dimension from caching, but it interacts importantly with ISR.

Without streaming, a server-rendered page is a waterfall: fetch all data, render everything, send the complete HTML. The browser receives nothing until the last data fetch resolves. If you have three independent data sources and the slowest takes 800ms, your TTFB is 800ms regardless of how fast the others were.

With streaming (React Suspense + RSC streaming in Next.js), the server sends HTML in chunks:

1. The static shell — layout, navigation, above-the-fold structure — is sent immediately. The browser can parse and paint it. TTFB reflects this first chunk, not the slowest data source.
2. Each `<Suspense>` boundary wraps a slow component. As each component's data resolves on the server, its rendered HTML is flushed into the stream and the browser swaps the fallback for the real content.

The total render time is the same (or slightly better due to parallelism), but the perceived latency — the time until the user sees something meaningful — is dramatically reduced. Vercel cites figures like TTFB improving from 350-550ms to 40-90ms with a properly structured PPR page, because the static shell is served from the edge cache instantly while dynamic holes stream in.

**How streaming interacts with caching.** A fully static page can be cached at the CDN as a complete response. A streaming page is more nuanced:

- The static shell (synchronous parts of the page) can be cached. In Partial Prerendering (PPR), the static shell is literally pre-rendered at build time and served from the CDN edge cache.
- Suspense boundaries that contain dynamic data are NOT cached at the CDN level — they are live compute executed on each request. The stream delivers the cached shell first, then hydrates the dynamic holes via server-rendered HTML chunks.
- `use cache` inside a Suspense boundary caches that boundary's rendered output in the ISR data cache, so repeated requests can serve the boundary's content from cache rather than re-executing the data fetch.

This is why PPR and `use cache` compose powerfully: the CDN handles the shell, and the ISR data cache handles the Suspense boundaries, with regeneration happening in the background per tag or per interval.

**RSC payload vs. HTML streaming.** When Next.js renders RSC (React Server Components), it produces two things in parallel: an HTML stream (for initial paint and SEO) and an RSC payload (a compact JSON-like format the React runtime uses to hydrate the client). Both are streamed. CDN-level caching of RSC payloads is possible but tricky because they contain component-level data. In practice, the CDN caches at the HTTP response level; internal RSC format details are opaque to the cache layer.

---

## The Workflow (Copy This)

This is the procedure to ship a page with all three capabilities: time-based ISR, on-demand tag invalidation, and streaming.

**Prerequisites:** Next.js 15+ (App Router), Vercel project with a deployment. Use `use cache` + `cacheTag` / `cacheLife` if on Next.js 16; use `fetch` with `next: { tags, revalidate }` if on Next.js 15 for compatibility.

### 1. Identify the freshness requirement

Before writing code, answer two questions:

- How stale is tolerable in the normal case? (Time-based revalidation interval)
- What events require immediate invalidation? (On-demand tags)

Example: a news article page. Normal: acceptable to be 5 minutes stale (moderate traffic). Events: editorial publish/update action triggers immediate invalidation via `revalidateTag('article-<id>')`.

### 2. Identify streaming boundaries

Look at the page and split components into two groups:

- **Static / cacheable shell:** layout, navigation, hero image, article body (once fetched). These should be in the synchronous render path or wrapped in a `use cache` function.
- **Dynamic / per-user content:** comment counts, user-specific recommendations, live view counters. These go inside `<Suspense>` with a fallback. They will stream in after the shell.

### 3. Build the data layer

```typescript
// lib/article.ts
import { unstable_cacheTag as cacheTag, unstable_cacheLife as cacheLife } from 'next/cache';
// Note: In Next.js 15, these may be prefixed with unstable_. 
// In Next.js 16, use 'cacheTag' and 'cacheLife' directly from 'next/cache'.
// Always check current docs for the exact import path.

export async function getArticle(id: string) {
  'use cache';
  cacheTag(`article-${id}`, 'articles');
  cacheLife({ stale: 60, revalidate: 300, expire: 86400 });
  // stale: serve cached without checking for 1 min
  // revalidate: trigger background regeneration after 5 min
  // expire: force-expire after 24h

  const res = await fetch(`https://cms.example.com/articles/${id}`);
  if (!res.ok) throw new Error('Failed to fetch article');
  return res.json();
}

export async function getArticleComments(id: string) {
  // Not cached — always live, will stream in via Suspense
  const res = await fetch(`https://cms.example.com/articles/${id}/comments`, {
    cache: 'no-store'
  });
  return res.json();
}
```

### 4. Build the page

```typescript
// app/articles/[id]/page.tsx
import { Suspense } from 'react';
import { getArticle } from '@/lib/article';
import { CommentsSection } from './CommentsSection';

export default async function ArticlePage({ params }: { params: { id: string } }) {
  // This awaits synchronously — article data is cached via use cache
  // so it's typically served instantly from the ISR data cache
  const article = await getArticle(params.id);

  return (
    <main>
      <h1>{article.title}</h1>
      <p className="byline">By {article.author} · {article.publishedAt}</p>
      <article>{article.body}</article>

      {/* Streaming boundary — renders fallback immediately,
          streams the real content when the fetch resolves */}
      <Suspense fallback={<p>Loading comments...</p>}>
        <CommentsSection articleId={params.id} />
      </Suspense>
    </main>
  );
}
```

```typescript
// app/articles/[id]/CommentsSection.tsx
import { getArticleComments } from '@/lib/article';

export async function CommentsSection({ articleId }: { articleId: string }) {
  // This fetch is NOT cached — runs live on every request
  const comments = await getArticleComments(articleId);

  return (
    <section>
      <h2>Comments ({comments.length})</h2>
      {comments.map((c: any) => (
        <div key={c.id}>
          <strong>{c.author}</strong>
          <p>{c.body}</p>
        </div>
      ))}
    </section>
  );
}
```

### 5. Build the revalidation endpoint

```typescript
// app/api/revalidate/route.ts
import { revalidateTag } from 'next/cache';
import { NextRequest } from 'next/server';

export async function POST(request: NextRequest) {
  // Guard the endpoint
  const secret = request.headers.get('x-revalidation-secret');
  if (secret !== process.env.REVALIDATION_SECRET) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }

  const body = await request.json();
  const { tag } = body;

  if (!tag || typeof tag !== 'string') {
    return Response.json({ error: 'Missing tag' }, { status: 400 });
  }

  revalidateTag(tag);
  return Response.json({ revalidated: true, tag, timestamp: Date.now() });
}
```

Set `REVALIDATION_SECRET` in your Vercel environment variables (Settings → Environment Variables). Configure your CMS webhook to POST to `https://your-project.vercel.app/api/revalidate` with the header `x-revalidation-secret: <your-secret>` and body `{ "tag": "article-123" }` on publish.

### 6. Add generateStaticParams for known paths

For a content site, pre-render your most important paths at build time so the cache is warm from the first visitor:

```typescript
// app/articles/[id]/page.tsx (add this export)
export async function generateStaticParams() {
  // Fetch the list of all article IDs from your CMS at build time
  const res = await fetch('https://cms.example.com/articles?fields=id');
  const articles = await res.json();
  return articles.map((a: { id: string }) => ({ id: a.id }));
}
```

Paths not in this list will still work — they are rendered on first request and then cached. The static params list just ensures the CDN is warm immediately after deploy.

### 7. Verify the behavior in the Vercel dashboard

After deploying:

1. Navigate to the article page. Note the response time (cold ISR read from durable store — may be 200-400ms or more on first hit).
2. Reload immediately. Note the response time (should be dramatically faster — served from edge cache).
3. Wait for your revalidation interval to elapse. Reload. You should receive the cached stale page immediately; the background regeneration fires asynchronously. A subsequent reload shows the fresh content.
4. POST to your revalidation endpoint with a tag. Reload the article page immediately — it should trigger synchronous or background regeneration (depending on your setup) and serve fresh content on the next request.
5. Open Vercel dashboard → Functions to see the ISR regeneration invocations. Each background revalidation appears as a function invocation.

---

## Produce the Artifact

Assemble this skeleton into a working page. Fill every `// TODO` before deploying.

```
your-project/
├── lib/
│   └── article.ts          # getArticle() with use cache, cacheTag, cacheLife
├── app/
│   └── articles/
│       └── [id]/
│           ├── page.tsx    # ArticlePage — synchronous shell + Suspense boundary
│           └── CommentsSection.tsx  # async component, no cache, streams in
└── app/
    └── api/
        └── revalidate/
            └── route.ts    # POST handler calling revalidateTag
```

**Skeleton checklist:**

- [ ] `getArticle` uses `use cache` with `cacheTag` and `cacheLife`
- [ ] `CommentsSection` fetches with `cache: 'no-store'` or equivalent
- [ ] `ArticlePage` renders article synchronously, wraps `CommentsSection` in `<Suspense>`
- [ ] Route handler validates secret before calling `revalidateTag`
- [ ] `REVALIDATION_SECRET` set in Vercel environment variables
- [ ] `generateStaticParams` pre-renders the top N articles at build time
- [ ] CMS webhook configured to POST tag on publish

**Manual verification script** (run from your terminal after deploying):

```bash
# Warm the page
curl -s -o /dev/null -w "TTFB: %{time_starttransfer}s\n" \
  https://your-project.vercel.app/articles/123

# Trigger on-demand revalidation
curl -s -X POST \
  -H "x-revalidation-secret: your-secret" \
  -H "Content-Type: application/json" \
  -d '{"tag": "article-123"}' \
  https://your-project.vercel.app/api/revalidate

# Fetch immediately after — should be stale or regenerating
curl -s -o /dev/null -w "TTFB after revalidation: %{time_starttransfer}s\n" \
  https://your-project.vercel.app/articles/123
```

---

## Pitfalls

### 1. Thinking revalidation is instantaneous everywhere

**Mistake:** calling `revalidateTag` and expecting the next request 10ms later to be fresh everywhere.

**Reality:** `revalidateTag` invalidates the Vercel ISR durable store immediately. The edge CDN cache entry for each PoP must be flushed too — Vercel handles this, but propagation to every PoP is not instantaneous. In practice, the first request to a given PoP after revalidation may serve a slightly stale version while that PoP's cache is purged. For most applications this is acceptable. If you need read-your-writes semantics (guaranteed fresh on the next request), use `updateTag` instead of `revalidateTag`.

### 2. Expecting `revalidateTag` to work on a third-party CDN in front of Vercel

**Mistake:** putting Cloudflare or another CDN in front of your Vercel deployment, then wondering why on-demand revalidation does not clear the cache.

**Reality:** `revalidateTag` invalidates Vercel's internal ISR cache. If a third-party CDN is caching the same URLs, it knows nothing about Vercel's invalidation. You must also purge that CDN's cache via its own API. This is a common source of "I invalidated but still see stale content" incidents. Either use Vercel's CDN only, or build a dual-invalidation mechanism.

### 3. Stale ISR cache surviving a deploy

**Mistake:** deploying a breaking change and expecting all pages to immediately show the new version.

**Reality:** each deployment has its own ISR cache, so newly generated pages under the new deployment will be correct. But if you rely on the new deploy to "fix" ISR cache entries from the previous deployment that existing users are being served (e.g., via Skew Protection or a slow CDN flush), those entries are scoped to the previous deployment. The fix: if you need a clean slate, trigger a revalidation sweep after deploy, or set a short revalidation interval so staleness is bounded.

### 4. Caching things that should not be cached

**Mistake:** marking a function `use cache` that reads from a user session, request header, or other per-request context.

**Reality:** `use cache` serializes the inputs as the cache key and serves the same output to all callers with matching inputs. If the function reads `headers()`, `cookies()`, or any per-request context without threading it through the function arguments, you will either see errors (Next.js detects dynamic reads inside cache functions and throws) or, worse, serve one user's data to another. Dynamic reads must live outside the `use cache` boundary, in the uncached caller.

### 5. Suspense boundaries in the wrong place

**Mistake:** wrapping the entire page in a single `<Suspense>` with the slowest component inside.

**Reality:** a single top-level Suspense means the user sees the fallback until everything resolves. You lose the streaming benefit. The right pattern is granular boundaries: each independently slow component gets its own `<Suspense>`. The rest of the page renders and streams immediately, and each slow section resolves and streams in independently.

### 6. Over-granular cache tags leading to invalidation amnesia

**Mistake:** using very specific tags like `article-123-paragraph-4` because "more specific is better."

**Reality:** if you ever update the data model or add a new page that depends on article 123, you must remember to invalidate every tag that page uses. Too many tags means too much coordination. The recommended pattern is hierarchical: tag by resource type (`articles`) and by specific entity (`article-123`). Invalidate the specific tag when one article changes; invalidate the type tag (sparingly) when schema-level changes happen.

### 7. Not accounting for cold ISR on new deploys

**Mistake:** deploying and then load-testing immediately, seeing high latency, concluding ISR is slow.

**Reality:** after a new deploy, the ISR cache for the new deployment is empty. Every first request to every path hits the durable store (if it has a previous entry) or invokes your function cold. Performance normalizes as the edge cache warms. Account for a warm-up period in your deployment runbook. For critical pages, use `generateStaticParams` to pre-render them at build time so the cache is warm from minute zero.

### 8. Forgetting that streaming requires no `Content-Length` header

**Mistake:** adding middleware or a proxy that buffers the full response before forwarding (to calculate `Content-Length`), eliminating the streaming benefit.

**Reality:** streaming depends on chunked transfer encoding, which is incompatible with a pre-computed `Content-Length`. Any layer in the network path that buffers the full response before forwarding it effectively disables streaming for the user, even if Next.js streamed correctly. This is a common problem with reverse proxies and some WAF configurations.

---

## Terms Used

**ISR (Incremental Static Regeneration).** A rendering strategy that pre-generates static HTML for a route and serves it from cache, while regenerating updated HTML in the background after a configurable revalidation interval.

**stale-while-revalidate.** An HTTP caching directive (and a broader pattern) where a cache serves a stale response immediately to the current request while asynchronously fetching a fresh copy for subsequent requests.

**revalidation interval.** The age at which a cached ISR entry is considered stale enough to trigger background regeneration. Configured via `cacheLife`, the `revalidate` property on a `fetch` call, or the `export const revalidate` route segment config (legacy).

**Time-based revalidation.** Triggering ISR regeneration automatically after a fixed time interval. Every path with a matching revalidation interval will regenerate on its next request after the interval elapses.

**On-demand revalidation.** Triggering ISR regeneration explicitly by calling `revalidateTag` or `revalidatePath`, typically from a webhook handler or Server Action. Regeneration occurs on the next request after the invalidation call.

**`revalidateTag(tag)`.** A Next.js function that marks all cached entries tagged with the given string as stale. The stale entries are served to the current in-flight requests; fresh entries are generated in the background (stale-while-revalidate semantics).

**`updateTag(tag)`.** A Next.js function similar to `revalidateTag` but with read-your-writes semantics: the tagged entries are expired synchronously, so the next request will wait for a fresh render rather than receiving the stale copy.

**`revalidatePath(path)`.** A Next.js function that marks a specific URL path's cache entries as stale, triggering regeneration on the next request.

**`use cache` directive.** A Next.js 15/16 function-level directive that opts an async function or component's return value into the cache layer. Replaces `unstable_cache` and the legacy `export const revalidate` route segment config.

**`cacheTag(...tags)`.** A Next.js function used inside a `use cache` scope to attach string tags to the current cache entry for later invalidation.

**`cacheLife(profile | config)`.** A Next.js function used inside a `use cache` scope to set the cache lifetime profile (`stale`, `revalidate`, `expire`).

**Durable ISR storage.** A persistent, single-region object store maintained by Vercel that holds ISR cache entries for a configured retention period. The authoritative source when the edge CDN cache misses.

**Ephemeral CDN cache.** The per-PoP edge cache on Vercel's CDN. Fast, globally distributed, but with no durability guarantee. On a miss, falls back to durable storage before invoking the origin function.

**Per-deployment cache scoping.** The property that each Vercel deployment has its own ISR cache namespace. A new deploy starts with an empty cache; entries do not migrate from the previous deployment.

**Cache shielding.** Vercel's behavior of consulting the durable ISR store on a CDN miss before invoking the origin function. Protects the origin from thundering-herd traffic on cache miss.

**Request collapsing.** Vercel's behavior of consolidating multiple simultaneous requests to a stale or uncached path into a single origin function invocation, serving the stale or loading response to all concurrent requestors while the single invocation completes.

**Streaming (chunked SSR / RSC streaming).** A rendering mode where the server sends HTML (and RSC payload) in chunks as it becomes available, rather than waiting for all data to resolve before sending anything. Implemented via React Suspense and HTTP chunked transfer encoding.

**Suspense boundary.** A React component (`<Suspense fallback={...}>`) that declares a point where rendering can be deferred. The fallback is shown while the boundary's content loads; when resolved, the content streams in.

**Partial Prerendering (PPR).** A Next.js 16 (stable) rendering strategy that pre-renders a page's static shell at build time and serves it from the CDN edge, while dynamic `<Suspense>` boundaries stream in live content after the shell arrives.

**TTFB (Time to First Byte).** The time from the browser sending a request to receiving the first byte of the response. Streaming reduces TTFB by sending the shell before all data is ready; ISR reduces TTFB by serving cached pages.

**RSC payload.** The React Server Components wire format — a compact JSON-like representation of the component tree that the React client runtime uses to hydrate the page without re-fetching data.

**`generateStaticParams`.** A Next.js App Router export that returns a list of parameter combinations to pre-render at build time, warming the ISR cache before the first user request.

---

## Going Deeper

**Study the CDN headers directly.** After deploying, run `curl -I https://your-project.vercel.app/articles/123` and read the `Cache-Control`, `x-vercel-cache`, and `age` headers in the response. `x-vercel-cache: HIT` means the edge PoP served the cached copy. `x-vercel-cache: STALE` means you received stale content while a background revalidation was triggered. `x-vercel-cache: MISS` means neither edge nor durable store had it — your function ran synchronously. This is the fastest diagnostic loop for ISR behavior.

**Read the Vercel ISR docs on limits and pricing.** The [ISR Limits and Pricing page](https://vercel.com/docs/incremental-static-regeneration/limits-and-pricing) documents how ISR reads, writes, and revalidations are counted and billed. The interaction between ISR storage cost and the number of unique paths you cache is the dominant cost driver on high-path-count content sites — which sets up the cost model discussion in rung 10.

**Study Partial Prerendering in depth.** PPR is the synthesis of everything in this rung: a static shell served from the CDN edge at zero compute cost, combined with streaming dynamic content and fine-grained ISR data caches. The [Next.js PPR docs](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents) explain the `cacheComponents` config (Next.js 16 stable) and how to migrate from `experimental.ppr`.

**Bridge to rung 7 — Environments, Configuration, and Secrets.** Everything you configured in this lesson — `REVALIDATION_SECRET`, the `cacheLife` profile, the function region — is per-environment configuration. The next rung examines the Vercel configuration model precisely: which values are frozen at build time (and thus baked into the ISR cache artifact), which are read at runtime, and how that distinction interacts with the immutability model. If you call `process.env.CMS_API_URL` inside a `use cache` function, the value used in the cached entry may be the one from the build environment — not the one you set later in the Vercel dashboard. That is the class of incident rung 7 is designed to prevent.
