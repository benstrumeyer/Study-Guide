# The CDN and Caching Model
> **Cache headers are a diagnostic surface, not a black box**: learn to read them and you can predict — and control — exactly what Vercel serves from where.

**Tier:** Intermediate  ·  **Lesson handle:** Read the cache-status response headers on your own routes, deliberately produce a HIT and a MISS, and explain in one paragraph what gets cached where and why a given route did or didn't cache.

---

## Intuition

Imagine a library system with thousands of branches worldwide. When you request a book, the branch nearest you checks its own shelf first. If the book is there (HIT), you get it in seconds. If not (MISS), the branch calls the central archive, gets a copy, keeps one for its shelf, and hands one to you. Next person who asks at that branch gets an instant answer. Rarley-requested books eventually get pulled from branch shelves to free space, so the next person triggers a MISS again — but the central archive always has the master copy.

Vercel's CDN works precisely like this. The "branches" are Points of Presence (PoPs) and regional edges distributed across more than 100 locations worldwide. The "central archive" is the origin — either Vercel's durable storage (for static assets and ISR content) or your Function compute region. The "book catalog entry" is the `Cache-Control` (and its variants) header your response carries, which tells every layer in the chain how long to keep its copy and when to phone home.

The key insight: **caching is a layered, header-driven system**. The headers your code emits are not suggestions; they are the contract that governs whether 1 person or 1,000,000 people hit your origin.

---

## What's actually happening

### The request path

Every inbound request to a Vercel deployment travels this path:

```
User browser
    ↓
Vercel PoP (nearest edge node — route lookup, TLS termination)
    ↓
Vercel Regional Edge Cache (per-region cache store)
    ↓  [on MISS only]
Origin (Vercel Function compute region or durable static storage)
```

There are effectively two meaningful cache layers on Vercel's side:

1. **Regional Edge Cache** — a per-region in-memory/SSD store. Responses cached here are served with single-digit millisecond latency to users in that region. This cache is volatile: low-traffic assets can be evicted before they expire. It is populated on the first MISS from that region and reused for all subsequent requests in that region until eviction or expiry.

2. **Durable Origin Storage** — where static build output and ISR-generated pages live. This is not "the CDN"; it's Vercel's own storage tier that sits behind the regional edge cache. A cache MISS at the regional layer routes to this tier (for static/ISR content) or to a running Function (for dynamic routes).

**Static assets** (anything emitted as a file during the build — JS bundles, images in `public/`, CSS) live permanently in durable storage. They are served from the regional edge cache after first access, and because they have content-hash filenames (e.g., `_next/static/chunks/abc123.js`), they can be cached essentially forever.

**Function responses** live nowhere by default. Every request triggers compute unless you explicitly tell the CDN to cache the response via a `Cache-Control` header. When a function sets appropriate headers, the response is stored in the regional edge cache for subsequent requests in the same region.

### Cache-Control and the three-header system

Vercel recognizes three response headers that control caching, each with a different scope:

| Header | Who obeys it |
|---|---|
| `Cache-Control` | Both the CDN and the browser |
| `CDN-Cache-Control` | Any intermediary CDN (RFC 9213) — Vercel consumes this |
| `Vercel-CDN-Cache-Control` | Vercel's CDN only; ignored by browsers and other proxies |

**Specificity wins.** If `Vercel-CDN-Cache-Control` is present, Vercel ignores `CDN-Cache-Control` and `Cache-Control` for its own caching decision. If `CDN-Cache-Control` is present but `Vercel-CDN-Cache-Control` is not, Vercel uses `CDN-Cache-Control`. If neither is present, Vercel falls back to `Cache-Control`, specifically the `s-maxage` directive (which targets shared/proxy caches rather than browsers).

This layering lets you write headers like:

```
Cache-Control: public, max-age=0, must-revalidate
CDN-Cache-Control: public, max-age=60
Vercel-CDN-Cache-Control: public, max-age=3600, stale-while-revalidate=86400
```

Reading this: the browser is told not to cache at all (always revalidate), any intermediary CDN caches for 60 seconds, and Vercel specifically caches for an hour with a 24-hour stale-while-revalidate window. This pattern is extremely common for pages that change infrequently but must never serve stale content to individual users directly.

**Important behavior:** Vercel strips `s-maxage` and `stale-while-revalidate` from `Cache-Control` before forwarding the response to the browser. This is intentional — those directives are meant for shared caches, not browsers. If you rely solely on `Cache-Control: public, s-maxage=3600`, browsers will receive a header without `s-maxage`, which in practice means the browser treats the response as not cacheable by a shared cache. The Vercel CDN will still have cached it.

### Key directives

- **`max-age=N`** — Cache for N seconds. In `Cache-Control`, this targets the browser. In `Vercel-CDN-Cache-Control`, it targets Vercel's CDN.
- **`s-maxage=N`** — Cache for N seconds in shared (proxy) caches. When used in plain `Cache-Control`, Vercel honors this for its CDN layer.
- **`stale-while-revalidate=N`** — Serve the stale cached response for up to N seconds while fetching a fresh copy from origin in the background. This is the foundation of ISR-style behavior.
- **`stale-if-error=N`** — If the origin returns an error, serve the stale cached response for up to N seconds instead of propagating the error. Vercel supports this directive.
- **`no-store`** — Do not cache anywhere. Not in the CDN, not in the browser.
- **`no-cache`** — Always revalidate before serving (but can still store the response). Useful when freshness matters but bandwidth efficiency doesn't.
- **`private`** — Do not cache in shared caches (including Vercel's CDN). Browser may cache.

### Caching criteria

For a response to be cached by Vercel's CDN at all, it must meet all of these conditions (verify current list in Vercel docs, as this evolves):

- Request method is `GET` or `HEAD`
- Request does not include an `Authorization` header
- Request does not include a `Range` header
- Response status is one of: `200`, `301`, `302`, `307`, `308`, `404`, `410`
- Response body is not larger than 10 MB
- Response headers include a positive cache duration directive

If any condition fails, the response goes uncached regardless of headers. This is why authenticated API routes are never cached: the `Authorization` header in the request disqualifies them.

### The `x-vercel-cache` response header

Every response from Vercel's CDN carries an `x-vercel-cache` header. This is your primary diagnostic tool. Its possible values:

| Value | Meaning |
|---|---|
| `HIT` | Served from the regional edge cache. Origin was not contacted. |
| `MISS` | Not in the regional cache. Origin was contacted; response is now cached (if eligible). |
| `STALE` | A cached copy existed but was expired. The stale response was served immediately while a background request refreshed the cache. (stale-while-revalidate behavior) |
| `BYPASS` | Caching was intentionally skipped — e.g., cookies present, `no-cache` directive, or other bypass condition. |
| `PRERENDER` | The response came from Vercel's durable prerender storage (ISR or static generation), not from the in-flight regional edge cache. |
| `REVALIDATED` | The cached entry was invalidated (e.g., via on-demand revalidation) and a fresh response was fetched and cached. |

You will see `MISS` on the first request to any region. Subsequent requests from the same region will show `HIT` if the response was cached and hasn't expired. Move to a different region (use a VPN or ask a colleague in another country to request the same URL) and you'll see a fresh `MISS` — each region maintains its own cache independently.

### Static assets vs. functions: the default difference

**Static assets** are automatically cached after first access. Vercel sets a default `Cache-Control: public, max-age=0, must-revalidate` on most static output. This looks like "don't cache" but is actually a CDN-cache-forever pattern: `max-age=0` prevents browser caching (so users always get fresh content), while Vercel's CDN caches aggressively because the file content is immutable (content-hashed filenames). The CDN knows it can serve the same file forever because the filename itself changes when the content changes.

**Functions** are not cached by default. A function response with no cache headers will always show `MISS` and always invoke compute. To cache a function response:

```typescript
// app/api/data/route.ts (Next.js App Router example)
export async function GET() {
  const data = await fetchExpensiveData();
  return Response.json(data, {
    headers: {
      'Cache-Control': 'public, s-maxage=60, stale-while-revalidate=300',
    },
  });
}
```

This caches the response in Vercel's CDN for 60 seconds, then serves stale for up to 5 more minutes while revalidating in the background.

### Fast Origin Transfer

When a MISS occurs and the CDN must contact origin, the data travels over Vercel's internal backbone network rather than the public internet. Vercel calls this **Fast Origin Transfer**. It's faster and more reliable than a cold public-internet hop, and it appears as a separate line item in CDN pricing. The implication: a cache MISS is more expensive than a HIT not just in latency but in cost. Maximizing HIT rates is both a performance and an economic concern, covered in depth in L10.

---

## The workflow (copy this)

**Goal:** Produce a deliberate HIT and a deliberate MISS, read the headers, and understand why each happened.

1. **Deploy a project with at least one API route.** If you don't have one, add a simple route that returns JSON and sets a cache header:

   ```typescript
   // app/api/cached/route.ts
   export async function GET() {
     return Response.json({ ts: Date.now() }, {
       headers: {
         'Cache-Control': 'public, s-maxage=30, stale-while-revalidate=60',
       },
     });
   }
   ```

2. **Make the first request and capture headers.** Use curl with `-I` (headers only) or `-v` (verbose):

   ```bash
   curl -sI https://your-deployment.vercel.app/api/cached
   ```

   Look for `x-vercel-cache: MISS` in the output. Also note the `cache-control` header that comes back — remember Vercel strips `s-maxage` before forwarding, so the browser-facing header will differ from what you set.

3. **Make a second request immediately:**

   ```bash
   curl -sI https://your-deployment.vercel.app/api/cached
   ```

   You should now see `x-vercel-cache: HIT`. The `ts` value in the body will be the same as the first request — proof that origin was not re-invoked.

4. **Inspect a static asset.** Find a hashed JS or CSS file in your deployment (look at the HTML source for a path like `/_next/static/chunks/...`):

   ```bash
   curl -sI https://your-deployment.vercel.app/_next/static/chunks/main-abc123.js
   ```

   Note `x-vercel-cache: HIT` (after first access) and the `cache-control` value — likely `public, max-age=31536000, immutable` for hashed static assets in Next.js builds.

5. **Produce a BYPASS.** Make a request with an `Authorization` header:

   ```bash
   curl -sI -H "Authorization: Bearer fake" https://your-deployment.vercel.app/api/cached
   ```

   You should see `x-vercel-cache: BYPASS` — the presence of the Authorization header disqualifies the request from caching entirely, regardless of what Cache-Control says.

6. **Wait for expiry and observe STALE.** If you set `s-maxage=30` with `stale-while-revalidate=60`, wait 31+ seconds after your HIT, then make another request. You may catch `x-vercel-cache: STALE` — the CDN served your expired cached response while simultaneously fetching a fresh one from origin in the background.

7. **Check a different CDN region.** Use a VPN to a different country, or use a tool like `curl` via a remote server in another region. Your first request will show `MISS` — each regional cache is independent.

---

## Produce the artifact

Write a one-paragraph cache diagnosis for one of your routes. The paragraph should answer:

- What is the route? (path and type — static asset, SSR function, API route)
- What `x-vercel-cache` value did you observe on first request? On second?
- What `Cache-Control` header (or variant) governs caching for this route — and who set it (you explicitly, or Vercel automatically)?
- At which layer is the response cached? (regional edge cache, durable storage, or neither)
- Why does this route cache (or not cache)? Name the specific header directive or missing condition that explains the behavior.

Example paragraph (fill in with your actual data):

> My `/api/weather` route returns JSON from a third-party API. On first request I saw `x-vercel-cache: MISS` — the function ran and Vercel fetched a fresh response. I set `Cache-Control: public, s-maxage=300, stale-while-revalidate=600` in my handler, so on second request I saw `x-vercel-cache: HIT` with the same body — the regional edge cache stored the response for 5 minutes. The response is cached in the regional edge cache only (not durable storage, which is for ISR/prerender content). It cached because: the request was a GET with no Authorization header, the status was 200, and the `s-maxage=300` directive gave the CDN a positive TTL to store against.

---

## Pitfalls

**Pitfall 1: Setting `Cache-Control` without understanding who reads what directive.**

`Cache-Control: max-age=3600` on a function response tells the browser to cache for an hour — but does nothing to Vercel's CDN, which looks for `s-maxage` (for shared caches) in plain `Cache-Control`. Your CDN will show perpetual MISSes while browsers cache aggressively.

Fix: Use `s-maxage` when you want CDN caching, or use `Vercel-CDN-Cache-Control` to address Vercel specifically.

---

**Pitfall 2: Expecting the same cache behavior in all regions simultaneously.**

A colleague in Tokyo sees a MISS while you in London see a HIT. This is expected — regional caches are independent. Do not assume a HIT anywhere means everyone gets a HIT.

Fix: Understand that the first request per region always MISSes. For truly global cache warming, some teams use synthetic monitoring that pings every major region after a deploy.

---

**Pitfall 3: Caching responses that contain user-specific data.**

If a function returns personalized content and you add `Cache-Control: public, s-maxage=60`, Vercel will cache the first user's response and serve it to every subsequent user for 60 seconds. This is a data leak.

Fix: Use `Cache-Control: private, no-store` for any response containing user-specific data. Or use `Vary` headers carefully (e.g., `Vary: Cookie`) — though Vercel's behavior with `Vary` can be nuanced; prefer `private` for simplicity.

---

**Pitfall 4: Confusing `no-cache` with `no-store`.**

`no-cache` means "you may store this but always revalidate before serving it." `no-store` means "don't store it at all." A common mistake is using `no-cache` intending to prevent all caching — it doesn't. The CDN stores the response and makes a conditional request (with `If-None-Match` or `If-Modified-Since`) on every subsequent access. This still hits origin every time but uses a 304 fast path.

Fix: If you genuinely want no caching anywhere, use `no-store`. If you want storage but freshness guaranteed, use `no-cache`.

---

**Pitfall 5: Forgetting that the Authorization header always causes BYPASS.**

A common pattern: add an API key header to a request expecting it to still be cached. The presence of `Authorization` in the request unconditionally bypasses the cache.

Fix: For semi-public endpoints that need lightweight auth, consider moving credentials to query parameters or a custom header (not `Authorization`) that your function validates manually — this allows caching while still providing access control. Evaluate the security tradeoff carefully.

---

**Pitfall 6: Assuming `x-vercel-cache: MISS` means caching is broken.**

A MISS is the correct and expected response on first request to a region. It only indicates a problem if you see MISS on every request even after the first, which would mean your response isn't meeting the caching criteria.

Fix: Check all caching criteria — method, status code, body size, Authorization header, and a positive TTL directive. Use `curl -sI` to inspect exact response headers and identify the missing condition.

---

**Pitfall 7: Cache poisoning via unkeyed inputs.**

If your function returns different content based on a query parameter, cookie, or header, but you cache the response publicly, the first variant gets cached and served to everyone. Example: a route that reads `?lang=en` and returns localized content — if the CDN caches the first response, all subsequent users get English regardless of their `?lang` parameter.

Fix: Either make the response identical regardless of variant (move personalization to the client), or add appropriate `Vary` headers, or use separate routes per variant, or don't cache the response at all. Vercel recommends understanding the request key — what inputs affect the response — and ensuring all of them are reflected in the cache key.

---

## Terms used

**PoP (Point of Presence)** — A physical network location where Vercel terminates TLS and performs initial request routing. There are 100+ PoPs globally.

**Regional Edge Cache** — Vercel's per-region cache store that holds responses eligible for caching. Independent per region; a HIT in one region tells you nothing about cache state in another.

**Durable Origin Storage** — Vercel's persistent storage tier where static build output and ISR-generated pages are stored. Distinct from the edge cache; survives cache eviction.

**Fast Origin Transfer** — Vercel's internal network path used when the CDN contacts origin (durable storage or a Function compute region) on a cache MISS. Faster and more reliable than a public internet hop; a separate cost line item.

**`Cache-Control`** — Standard HTTP response header controlling caching behavior for both browsers and shared caches (CDNs). Vercel reads `s-maxage` from this header for its CDN layer.

**`CDN-Cache-Control`** — A targeted cache-control header (RFC 9213) that proxies and CDNs obey, but browsers ignore. Vercel uses this when present, superseding `s-maxage` from plain `Cache-Control`.

**`Vercel-CDN-Cache-Control`** — Vercel-specific header that controls only Vercel's CDN. Takes highest precedence; ignored by all other systems.

**`s-maxage`** — Cache-Control directive targeting shared/proxy caches (not browsers). The primary directive Vercel looks for in plain `Cache-Control` to decide whether to cache a function response.

**`stale-while-revalidate`** — Directive permitting the CDN to serve an expired cached response while simultaneously refreshing from origin in the background. Allows freshness without latency penalty.

**`stale-if-error`** — Directive permitting the CDN to serve a stale cached response when origin returns an error, up to a specified number of seconds.

**`x-vercel-cache`** — Response header Vercel adds to every CDN response indicating the cache outcome: `HIT`, `MISS`, `STALE`, `BYPASS`, `PRERENDER`, or `REVALIDATED`.

**HIT** — The response was served from the regional edge cache; origin was not contacted.

**MISS** — The response was not in the regional edge cache; origin was contacted. The response is now cached (if eligible).

**STALE** — The cached response had expired but was served immediately while a background revalidation ran. Produced by `stale-while-revalidate`.

**BYPASS** — Caching was skipped. Common causes: `Authorization` header in request, `Range` header, or a `no-store`/`no-cache` directive.

**PRERENDER** — The response came from Vercel's durable prerender/ISR storage rather than the in-flight regional edge cache.

**Cache TTL (Time To Live)** — How long a cached response is considered fresh before expiry or revalidation is triggered.

**Cache Key** — The set of inputs that identify a unique cached entry. By default: method + URL. Adding `Vary` headers expands the key to include request headers.

---

## Going deeper

This lesson gave you the vocabulary and the diagnostic tool (`x-vercel-cache`) for understanding Vercel's caching system in isolation. The natural next step is to see caching compose with rendering strategy — specifically Incremental Static Regeneration (ISR) and streaming, which are both built directly on top of the `stale-while-revalidate` model you just learned.

**L06 — ISR, Revalidation, and Streaming** picks up exactly here: ISR is `stale-while-revalidate` applied to page-level rendering, and streaming is a mechanism for decoupling time-to-first-byte from total render time when a cached response cannot fully satisfy a request. Everything in L06 will make more sense now that you can read the headers and predict which cache layer a given response hits.

Before moving on, confirm you can do the following without looking up: given a function response with `Cache-Control: public, s-maxage=60, stale-while-revalidate=300`, describe what `x-vercel-cache` value you'd expect on the 1st, 2nd, and 61st request to that route from the same region, and explain what happens at the origin for each.
