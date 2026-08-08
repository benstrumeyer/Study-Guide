# Caching Semantics — Freshness, Validation, and the CDN

> **The fastest request is the one never sent**: HTTP caching is simultaneously the top performance lever on the web and the top source of "why is the user still seeing the old version?" bugs — mastering both halves of it is what separates engineers who ship clean deploys from those who spend Fridays telling users to hard-refresh.

**Tier:** Advanced  ·  **Lesson handle:** An asset's mapped journey through browser, proxy, and CDN caches with the deciding header named at each hop, plus a content-hash cache-busting strategy written out for a clean deploy.

---

## Intuition

Picture your kitchen. You open the fridge and grab orange juice — no trip needed, instant, zero cost. That fridge is your browser cache: private, fast, stored right where you are. But the fridge can only hold so much, and its contents expire. When the carton runs out, you walk to the corner store two blocks away. The corner store is a CDN edge node: it stocks the most popular things, it's close enough that the trip is short, and it serves hundreds of households from the same shelf. If the corner store is also out of stock, the delivery truck has to drive all the way back to the central warehouse — the origin server — load up a new shipment, and bring it back. That round trip is long, expensive, and ideally rare.

That hierarchy — fridge, corner store, warehouse — maps almost exactly onto how HTTP caching works. Browser cache first. CDN edge second. Origin last. Every layer has the same job: answer requests from its own stock if it can, and only escalate upward when it can't. The entire discipline of caching semantics is about making that hierarchy work correctly: making sure each layer knows when its stock is still good (freshness), knows how to double-check without fetching the whole thing again (validation), and knows when to throw out old stock and make room for new (invalidation).

Here is the thing that makes caching tricky: each layer runs on its own clock. The browser's copy of your CSS file might expire at one time, the CDN edge's copy at another, and the proxy at a corporate office at a third. That independent scheduling is why some users see stale content after a deploy while others see the new version — they happen to be hitting layers at different points in their expiry cycles. Understanding exactly how those clocks are set, how they can be overridden, and how to design your URLs so stale clocks become irrelevant is the whole lesson.

---

## What's actually happening

### The two halves of HTTP caching

HTTP caching has two distinct mechanisms that work in sequence. The first is **freshness**: a cache decides, using timing information embedded in the response headers, whether its stored copy is still good enough to use without asking the origin at all. If freshness says yes, the copy ships to the client immediately — no network call to the origin, no round trip, just a direct read from local storage. The second is **validation**: when freshness expires, the cache asks the origin "has this changed?" using a conditional request that includes a fingerprint of the version it already has. The origin either confirms "nope, still the same" (with a tiny 304 Not Modified response) or sends a fresh copy. Freshness skips the network. Validation skips the body. Both are wins over a full unconditional fetch; they're just wins of different magnitudes.

```mermaid
flowchart TD
    A["Cache receives request for URL"] --> B{"Cached response exists?"}
    B -- No --> C["Forward to origin, store response"]
    B -- Yes --> D{"Still within max-age?"}
    D -- Yes --> E["Serve from cache, no network call"]
    D -- No --> F{"Cache-Control: no-cache?"}
    F -- Yes --> G["Send conditional request<br/>If-None-Match or If-Modified-Since"]
    G --> H{"Origin returns 304?"}
    H -- Yes --> I["Serve cached body, update freshness"]
    H -- No --> J["Store new response, serve it"]
    F -- No --> G
```
*Freshness answers "can I skip the network entirely"; validation is the fallback that still saves the body transfer.*

### Freshness: the Cache-Control header

`Cache-Control` is the primary mechanism for controlling freshness, and it works through a set of named directives that can appear on both responses (from the server) and requests (from the client). You will encounter these on responses most often.

**`max-age=N`** tells every cache that this response is fresh for N seconds from the moment it was generated. A response with `Cache-Control: max-age=3600` can be served from cache for one hour without contacting the origin. The clock starts when the response leaves the origin, not when it arrives at the cache — the `Age` header, which intermediate caches add, tells you how many seconds of that lifetime have already been consumed in transit. If a response has `max-age=3600` and `Age: 600`, the cache has 3,000 seconds left before it needs to revalidate.

**`no-cache`** is the directive most commonly misread by developers. It does **not** mean "do not cache." It means "store this, but revalidate before serving it." A cache hit with `no-cache` behaves like freshness has already expired the moment the response arrives: every subsequent request must check with the origin via a conditional request before serving from cache. If the origin confirms nothing has changed (304), the cached copy gets served. The win is that the body transfer is skipped on unchanged resources; the cost is that the round trip to origin always happens.

**`no-store`** means "never store this anywhere." No browser cache, no proxy, no CDN. Use this for responses that contain genuinely private, one-time data: banking transaction pages, two-factor authentication challenges, anything you would not want sitting on a shared machine's disk. It is a stronger directive than `no-cache` and should not be used casually, because it forces every single request to go all the way to origin.

**`private`** means only the end-user's browser cache is allowed to store this response. Shared caches — CDN edge nodes, proxy servers, anything in between the user and the origin — must not store it. This is the right directive for responses that are personalized to a logged-in user: your account dashboard, a page with your name on it, anything whose content differs per user. A CDN that ignored `private` and cached a personalized response could serve user A's account page to user B, which is a serious data leak.

**`public`** is the complement: this response may be stored by shared caches even if it would normally be uncacheable (for instance, if the request carried an `Authorization` header). You typically do not need to set `public` explicitly unless you are working around a situation where a shared cache is refusing to store something you want it to store.

**`immutable`** is a powerful directive that tells the browser "the content at this URL will never change for the duration of max-age; do not bother revalidating even if the user hits the reload button." Without `immutable`, a browser reload triggers a revalidation conditional request even if the response is still fresh. With `immutable`, it skips even that. This directive only makes sense paired with content-hashed URLs (see the invalidation section below), because if the content can change, you definitely want revalidation available as a backstop.

A typical modern setup for a static JavaScript bundle looks like this:

```
Cache-Control: public, max-age=31536000, immutable
```

One year, shareable by CDNs, no revalidation on reload. This is correct only when the filename changes whenever the content changes.

### The Expires header: legacy freshness

Before `Cache-Control` existed, HTTP used an `Expires` header containing an absolute date: `Expires: Wed, 01 Jan 2025 00:00:00 GMT`. Caches would compare that date against the current clock and declare the response fresh or stale accordingly. The problem is that clock skew between the origin server and the cache could cause subtle bugs — if the cache's clock is a few minutes ahead of the server's, it might declare something stale prematurely, or vice versa.

`Cache-Control: max-age` replaced this with a relative duration, removing the clock-skew problem entirely. When both `Cache-Control` and `Expires` are present in the same response, `Cache-Control` wins. You will encounter `Expires` on older systems and legacy CDN configs; it is safe to ignore it as long as you are reading `Cache-Control`.

### Validation: conditional requests and the 304

When freshness expires, a cache that still has the stored response does not have to throw it away and start from scratch. Instead, it sends a **conditional request** — a normal HTTP request with an extra header that says "I have a version; here is its fingerprint; tell me if yours is different."

There are two fingerprint mechanisms:

**ETag / If-None-Match**: The server generates an opaque token — a string that uniquely identifies the current version of the resource. Common implementations use a hash of the content, a version number, or a combination. The server sends this token in the `ETag` response header. When the cache later revalidates, it sends `If-None-Match: "<token>"` in the request. The origin compares the token against the current version of the resource. If they match, the content has not changed, and the origin responds with `304 Not Modified` — a response with headers only, no body. If they do not match, the origin returns `200 OK` with the new content and a new `ETag`.

**Last-Modified / If-Modified-Since**: The server records the last time the resource changed and sends it as `Last-Modified: <date>`. The cache sends `If-Modified-Since: <date>` on the next conditional request. Same outcome: `304` if unchanged, `200` with new body if changed.

ETags are generally preferred because they do not depend on clock synchronization and can capture changes that do not produce a new modification timestamp (for example, a file that is written back with identical content but a new mtime).

The `304 Not Modified` response is worth dwelling on for a moment. It saves the body transfer — which is the expensive part for large assets — but it does not save the round trip. The network request still goes to origin, the origin still processes it, the response still travels back. For a 50-byte CSS file, the difference between a 304 and a 200 is negligible. For a 500 KB image or a 2 MB JavaScript bundle, the 304 saves a lot. But for the absolute best case — the cached copy served directly from the browser with no network call at all — freshness must hold. Validation is the fallback when freshness runs out, not a replacement for good freshness design.

### Stacked cache layers

A real request travels through multiple independent cache layers, each of which can hit, miss, or revalidate separately:

**Browser cache** (private cache): Stored on the user's local disk. Only that user's browser reads it. Controlled by `private` vs `public`, but defaults to caching most responses. This is the fastest possible cache hit because it involves no network at all — it is literally reading from disk.

**Proxy / gateway caches** (shared caches): These sit between the user and the CDN or origin, often at a corporate network perimeter or as a deliberate caching layer in an architecture. They serve multiple users from the same cached copy. A response cached here saves traffic for every user behind the proxy. Proxy caches respect `Cache-Control: private` by not storing such responses.

**CDN edge caches** (shared caches): These are geographically distributed nodes — data centers spread around the world — that cache responses close to users. When a user in Sydney requests an asset cached at a CDN edge node in Sydney, the response travels milliseconds instead of the hundreds of milliseconds it would take to reach an origin in Virginia. CDN caches are the most impactful shared cache for most production web applications. CDNs use `Cache-Control: public` and `max-age` (or their own config overrides) to decide how long to hold a response.

When a request arrives, the browser checks its own cache first. On a miss, the request goes outward — through any proxy, then to the nearest CDN edge. If the CDN edge has a valid cached copy (a cache hit), it returns it immediately. If not (a cache miss), the CDN forwards the request to the origin (or to the next tier of CDN caching, if there is one), fetches the response, stores it, and returns it to the browser. The origin only sees requests that no cache layer could satisfy.

The practical implication: after a fresh deploy, the first user to request a given URL at a given CDN edge location will trigger a cache miss and pull from origin. Every subsequent user hitting the same edge location will get a cache hit until that copy expires. This is why some users see new content immediately after a deploy while others are still seeing the old version — they are hitting different edge nodes, each with its own freshness clock.

### The Age header

When a CDN or proxy serves a response from its cache, it adds (or updates) an `Age` response header indicating how many seconds the response has been sitting in that cache. A response that left the origin with `max-age=3600` and `Age: 1800` has 1,800 seconds of freshness remaining. The browser uses this to adjust its own freshness calculation: it does not start its own max-age clock from zero; it accounts for the age already consumed.

### Cache keys and the Vary header

A cache does not just store one response per URL. It stores one response per **cache key**, and the cache key is composed of the URL plus any additional dimensions specified by the `Vary` response header.

`Vary` tells caches: "my response content depends on the value of these request headers; please store and retrieve responses separately for each distinct value." The most common example is `Vary: Accept-Encoding`. A server might return a gzip-compressed response to a client that sends `Accept-Encoding: gzip` and an uncompressed response to a client that does not. Without `Vary: Accept-Encoding`, a cache might serve the gzip-compressed response to a client that cannot decompress it. With `Vary: Accept-Encoding`, the cache maintains separate entries for gzip-capable and non-gzip-capable clients.

Other common uses include `Vary: Accept-Language` for multi-language responses and `Vary: Cookie` for responses that differ per session (though caching `Vary: Cookie` responses on a shared cache is almost always wrong — use `Cache-Control: private` instead).

The danger with `Vary` is over-specification. `Vary: User-Agent` sounds reasonable — mobile users might get a different layout — but `User-Agent` strings have hundreds of distinct values in the wild. A cache maintaining a separate entry for every User-Agent variation effectively cannot cache anything; every request is a miss. This destroys CDN hit rate catastrophically. The modern solution is to normalize at the edge (serve the same bytes and use JavaScript for layout differences) or to use separate URLs for genuinely different resources.

### Why users get stale assets

Stale assets happen when a layer's freshness clock has not expired yet at the time of a deploy. Imagine you deploy new JavaScript at 2 PM and your `max-age` is 3600 seconds. Any user whose browser cached the old file at 1:30 PM will keep seeing the old version until 2:30 PM — a full thirty minutes after the deploy. Any CDN edge node that cached the file at 1:45 PM will serve the old version to all its users until 2:45 PM.

This is not a bug in the browser or the CDN; it is the exact behavior `max-age=3600` asked for. The problem is using long max-age on a URL that can carry different content over time. The right solution is not short max-age (which forces constant revalidation and wastes the performance win) but rather ensuring that when the content changes, the URL changes too.

### Content-hashed filenames: the professional pattern

The pattern that solves stale assets permanently is this: **include a hash of the file's content in the filename, then set a long max-age**.

Instead of `/assets/main.js`, you deploy `/assets/main.abc123.js` where `abc123` is a fingerprint derived from the file's bytes. When you change the file's content, the fingerprint changes, and the URL changes to `/assets/main.def456.js`. Your HTML (or build manifest) references the new URL.

What this achieves:

- The old URL (`main.abc123.js`) never changes content. Every cache that holds it is correct forever. `Cache-Control: public, max-age=31536000, immutable` is perfectly safe.
- The new content lives at a brand-new URL that no cache has ever seen. There is no stale copy to worry about because there was never a copy at all.
- You do not need to purge or invalidate the old URL because it simply goes irrelevant — users' browsers will follow the new `<script src>` URL and miss the cache (good miss), fetching fresh content from the CDN or origin. The old cached file will eventually be evicted by the browser's LRU policy without ever causing a problem.

This pattern is called **invalidation by replacement**: instead of trying to revoke old cache entries (which is hard, slow, and unreliable across distributed CDN nodes), you replace the URLs. Modern build tools — Webpack, Vite, Rollup, and their derivatives — do this automatically. When you run a production build, your output files get content hashes in their names and your HTML templates get updated to reference the new filenames.

The HTML file itself (the entry point, usually `index.html`) cannot be content-hashed in the same way — you cannot put a hash in the URL of the page users navigate to, because the browser needs to request it by the same URL every time. HTML should use `Cache-Control: no-cache` (revalidate every time, but use ETag to avoid re-downloading unchanged content) or a very short `max-age` (a few minutes at most). This way, users always get a fresh enough HTML file that references the correct hashed asset URLs, while the assets themselves are aggressively cached.

### Explicit purge and invalidation as a fallback

Most CDNs expose an API or dashboard for explicitly purging cached entries — telling every edge node to delete its copy of a given URL immediately. This is useful as an emergency backstop: if you accidentally served a response with an incorrect `max-age` that is now causing problems, a purge can clear it without waiting for the cache to expire naturally.

Purging is not a reliable primary invalidation strategy, however. Reasons: purge APIs have eventual-consistency guarantees (it takes time for the purge to propagate to all edge nodes, and during that window some users will still get the stale copy), purging at scale is operationally complex, and it does nothing for the browser private caches that are entirely outside the CDN's reach. If a user's browser cached something with `max-age=31536000`, no CDN purge will affect it — the browser will keep serving the old version until the browser's own cache expires or the user clears it manually.

Use purge for emergencies. Use content-hash URLs for systematic correctness.

---

## The workflow (copy this)

**Goal: understand what a given asset's cache behavior is, and design a correct strategy for it.**

1. **Open the browser's network panel.** Reload the page with the cache panel open (not a hard reload — a regular navigation). Look at the "Size" column. Entries that say "memory cache" or "disk cache" were served from the browser's private cache without any network request. Entries with a real byte count went to the network.

2. **Inspect the response headers for a cached asset.** Click on the request. In the "Headers" tab, look at the response headers: `Cache-Control`, `ETag`, `Last-Modified`, `Age`, `Expires`. These tell you exactly what caching policy the origin declared.

3. **Read the Cache-Control directives.** Check for `max-age` (how long it's fresh), `no-cache` (revalidate every time), `no-store` (never cache), `private` (browser only), `public` (CDN-safe), `immutable` (skip revalidation). Map each directive to the behavior it produces.

4. **Check the Age header.** If present, this tells you how old the cached copy is. `Age: 0` means it just came from origin. `Age: 3590` on a `max-age=3600` response means you have 10 seconds of freshness left.

5. **Trigger a revalidation.** If you want to see the conditional request in action, note the ETag or Last-Modified value, then let the cache expire (or use `no-cache` in the request to force revalidation). Watch the request go out with `If-None-Match` or `If-Modified-Since`. Observe whether you get a 200 or a 304.

6. **Check the X-Cache header (CDN-specific).** Most CDNs add a header like `X-Cache: HIT` or `X-Cache: MISS` (naming varies by CDN vendor). This tells you whether the CDN edge served the response from its cache or had to go to origin.

7. **Audit your asset filenames.** Are your JS and CSS files content-hashed (do they have a hash in the filename)? If not, determine what `max-age` they carry and whether that creates a stale-asset window after deploys.

8. **Audit your HTML entry point.** What Cache-Control does your HTML carry? If it has a long max-age, users may not pick up new hashed asset URLs after a deploy. HTML should be `no-cache` or a very short max-age.

9. **Map the journey.** For each asset type on the page (HTML, CSS, JS, fonts, images, API responses), identify which cache layers will store it, what the freshness duration is, and what the invalidation strategy is.

10. **Document the strategy.** Write it out as the artifact below.

---

## Produce the artifact

Copy this template and fill it in for an application's assets. One row per asset type (or per individual significant asset):

```
## Cache Journey Map — [Application Name]
Date: [today]

### Asset: [e.g., /index.html — HTML entry point]
- URL pattern: [static path / content-hashed path]
- Cache-Control: [full directive string, e.g., "no-cache"]
- ETag present: [yes / no]
- Layers that store it: [browser only / browser + CDN / all layers]
- Freshness window: [N seconds / revalidates every request]
- Invalidation strategy: [content-hash URL change / CDN purge / expires naturally]
- Risk of stale content: [low / medium / high — explain why]
- Notes: [e.g., "no-cache ensures HTML always revalidates; ETag saves body download when unchanged"]

### Asset: [e.g., /assets/main.abc123.js — hashed JS bundle]
- URL pattern: content-hashed
- Cache-Control: public, max-age=31536000, immutable
- ETag present: yes (redundant with immutable, but harmless)
- Layers that store it: browser + proxy + CDN
- Freshness window: 1 year
- Invalidation strategy: new content → new filename → new URL; old URL goes irrelevant
- Risk of stale content: none (URL changes with content)
- Notes: "immutable prevents reload revalidation; safe because URL is tied to content"

### Asset: [e.g., /api/user/profile — authenticated JSON response]
- URL pattern: static path, personalized content
- Cache-Control: private, no-cache
- ETag present: yes
- Layers that store it: browser private cache only
- Freshness window: revalidates every request
- Invalidation strategy: ETag-based; 304 saves body on unchanged data
- Risk of stale content: low (no-cache forces revalidation)
- Notes: "private prevents CDN from caching user-specific data"

---
## Cache-Busting Strategy for Deploys

Build tool: [Webpack / Vite / other]
Content-hash format: [e.g., [name].[contenthash:8].[ext]]
HTML cache policy: [e.g., no-cache on CDN; 60-second max-age on browser]
Static asset policy: [e.g., max-age=31536000, immutable on CDN and browser]
CDN purge on deploy: [yes / no — describe trigger]
Deploy sequence: [e.g., "1. Build generates new hashed filenames. 2. Assets uploaded to CDN. 3. HTML deployed last so it always references existing (old or new) assets."]
```

---

## Pitfalls

**Pitfall 1: Caching HTML with the same long max-age as hashed assets**

The tell: After a deploy, users who visit the site see the new features, but users who already have the page open and navigate back to the home URL still load the old JavaScript bundles — even though those old bundles are technically still cached correctly.

Fix: HTML entry points must never carry `max-age` longer than a few minutes, and ideally carry `no-cache` (revalidate every request). HTML is the file that contains the `<script src="main.abc123.js">` reference. If the HTML is cached with a long max-age, users will keep fetching the old hashed JS URL even after the deploy points at a new one. The assets themselves deserve long max-age because their URLs change when their content does; the HTML does not deserve long max-age because it is the pointer that needs to be current.

---

**Pitfall 2: Relying on manual CDN purges as the primary invalidation mechanism**

The tell: Your deploy process includes a step like "go to the CDN dashboard and manually clear the cache for /assets/main.js." Engineers complain about the five-minute delay after deploys before caches are clean. Occasionally a user reports seeing old content even after the purge supposedly went through.

Fix: CDN purges propagate asynchronously across edge nodes and have no impact on browser private caches. Use content-hashed URLs so invalidation is automatic and instantaneous for new content. Reserve purge as an emergency tool for situations where you have to fix a misconfigured cache policy — not as routine deploy infrastructure.

---

**Pitfall 3: Forgetting Vary: Accept-Encoding and serving compressed bytes to a client that cannot decompress them**

The tell: Some users report garbled or broken page content. Curl without the `Accept-Encoding` header returns compressed garbage. The CDN is storing only one version of a compressed response.

Fix: Any server that varies its response body based on request headers must set `Vary` to list those headers. If you serve gzip to clients that accept it and plaintext to clients that do not, you must send `Vary: Accept-Encoding` so caches store them separately. Modern CDNs often handle this automatically or normalize encoding at the edge — check your CDN's documentation for its specific behavior.

---

**Pitfall 4: Using Cache-Control: private on a response that should be cacheable by CDN**

The tell: Your CDN hit rate is near zero for what should be public static assets. Every request goes to origin. The CDN billing dashboard shows enormous origin traffic.

Fix: Review every `Cache-Control` response header. `private` explicitly prohibits shared caches from storing the response. If a response is genuinely public — the same bytes for all users — it should say `public` (or at minimum omit `private`). Check whether your framework is defaulting to `private` as a conservative default and override it for assets that are safe to share.

---

**Pitfall 5: Assuming no-cache means the response will not be stored**

The tell: An engineer adds `Cache-Control: no-cache` to a sensitive endpoint intending that no cache should store it. They are surprised to see the browser's DevTools show the response with an ETag and a 304 on the next request, confirming the browser did store it.

Fix: `no-cache` means "store but revalidate before serving." The browser will store the response and use it — it will just phone home every time before doing so. If you truly want no storage at all, use `no-store`. For sensitive but not secret data, `no-cache` is often the right tradeoff because the conditional request is cheap and the body-transfer savings on a 304 are real. For genuinely sensitive data (tokens, one-time codes), use `no-store`.

---

**Pitfall 6: Long max-age on an un-hashed URL traps users on stale code**

The tell: You deploy a bug fix but some users — especially users who visited the site recently — continue to experience the bug for hours or days. Hard-refresh fixes it. The filename of the affected asset has not changed between the old and new version.

Fix: Long max-age is only safe when the URL changes with the content. If you set `max-age=86400` on `/assets/app.js` (no hash in the filename), any user whose browser cached it will get the old version for up to 24 hours regardless of what you deploy. Either switch to content-hashed URLs, or reduce max-age to a duration you can tolerate as a stale window (accepting the performance tradeoff), or use `no-cache` (accepting that every load revalidates). The content-hash approach is almost always the right answer for versioned build artifacts.

---

## Terms used

- **cache**: A storage layer that holds copies of responses so they can be served without re-fetching from the source on subsequent requests.

- **browser cache**: The private cache maintained by the user's browser on their local disk. Only accessible to that user's browser. The fastest possible cache hit because no network is involved.

- **proxy cache**: A shared cache that sits between users and the origin, typically at a corporate network boundary or as a deliberate caching tier. Serves multiple users from a single cached copy.

- **shared cache**: Any cache that stores responses for use by more than one user. CDN edge nodes and proxy caches are both shared caches. `Cache-Control: private` prevents storage in shared caches.

- **CDN (Content Delivery Network)**: A network of geographically distributed servers (edge nodes) that cache content close to users to reduce latency and origin load.

- **edge**: A CDN node geographically close to end users. Requests that hit the edge avoid the latency of traveling all the way to the origin server.

- **origin**: The authoritative server that generates responses. Every cache miss eventually reaches the origin.

- **Cache-Control**: An HTTP header (on both requests and responses) that carries directives controlling how caches should handle a response. The primary caching policy mechanism in modern HTTP.

- **max-age**: A `Cache-Control` directive specifying, in seconds, how long a response is fresh from the moment it was generated by the origin.

- **no-cache**: A `Cache-Control` directive meaning "store this response, but revalidate with the origin before serving it." Does not mean "do not cache."

- **no-store**: A `Cache-Control` directive meaning "do not store this response in any cache, ever." Used for genuinely sensitive responses.

- **private**: A `Cache-Control` directive meaning only the end-user's browser cache may store this response. Shared caches (CDN, proxy) must not.

- **public**: A `Cache-Control` directive explicitly permitting storage in shared caches. Useful when a response might otherwise not be cached by shared caches (e.g., when an Authorization header is present).

- **immutable**: A `Cache-Control` directive telling browsers not to revalidate during the freshness window even if the user triggers a reload. Only correct for content-hashed URLs.

- **Expires**: A legacy HTTP response header containing an absolute date after which the response is considered stale. Superseded by `Cache-Control: max-age`. When both are present, `Cache-Control` wins.

- **freshness**: Whether a cached response is still within its declared freshness lifetime and may be served without revalidating with the origin.

- **validation**: The process of checking with the origin whether a stored (but stale) cached response is still current, using a conditional request and the response's fingerprint.

- **conditional request**: An HTTP request that includes a fingerprint of a previously cached response (`If-None-Match` or `If-Modified-Since`), asking the server to return a new body only if the resource has changed.

- **ETag**: An opaque token in the `ETag` response header that the server uses to identify a specific version of a resource. Sent by the cache in `If-None-Match` during revalidation.

- **If-None-Match**: A request header containing a previously received ETag value, asking the server to return the resource only if its current ETag does not match.

- **Last-Modified**: A response header containing the date the resource was last changed, used for time-based validation.

- **If-Modified-Since**: A request header containing a previously received `Last-Modified` date, asking the server to return the resource only if it has changed since that date.

- **304 Not Modified**: An HTTP status code indicating that the resource has not changed since the cached version; the response includes headers only, with no body. Saves the body transfer but not the round trip.

- **cache key**: The identity under which a response is stored in a cache. Typically the full URL, extended by any dimensions listed in the `Vary` header.

- **Vary**: A response header listing request headers whose values should be part of the cache key. Responses with different values of the named headers are stored and retrieved separately.

- **Age header**: A response header added by caches indicating how many seconds the response has been stored in the cache. Allows downstream caches to calculate remaining freshness.

- **cache hit**: A request that is satisfied by a cached copy, without going to the next layer or origin.

- **cache miss**: A request that cannot be satisfied by a cached copy and must be forwarded to the next layer or origin.

- **revalidation**: A conditional request made when a cached copy's freshness has expired, asking the origin to confirm whether the copy is still current.

- **invalidation**: The process of removing or marking as stale a cached entry. Can happen via expiry, explicit purge, or URL change (content-hash).

- **cache busting**: Any technique that forces caches to fetch fresh content rather than serving a stale copy. Content-hashing filenames is the most reliable form.

- **content hash**: A short string derived from the bytes of a file, included in the filename or URL, that changes whenever the content changes. The foundation of the invalidation-by-replacement pattern.

---

## Going deeper

**Read:**
- The HTTP caching specification (RFC 9111) is readable and precise — look at the sections on freshness calculation and the conditional request model. It is shorter than you expect and removes ambiguity about edge cases like the interaction between `Age`, `max-age`, and `Date`.
- Your CDN provider's documentation on cache behavior, especially how they handle `Vary`, what `X-Cache` header values mean, and what their purge API guarantees about propagation time.

**Practice:**
- Pick a production site you work on. Use the browser network panel to map every resource type to its `Cache-Control` response. Build the cache journey map artifact for real. Identify any assets using long max-age without content-hashed URLs.
- Use `curl -I` (headers only) to inspect cache headers without the browser's aggressive caching behavior. Try `curl -I -H "If-None-Match: <etag>"` manually and observe the 304 response.
- Set up a local nginx or CDN trial and experiment with the Vary header. Add `Vary: Accept-Encoding`, compress responses, and verify that the cache stores separate entries.

**Bridge to Rung 8:**
Rung 7 answered the question of whether a request goes to the network at all, and if so, whether it carries a body. Rung 8 asks: once you have decided a request must go over the wire, how fast can it travel? HTTP/1.1, HTTP/2, and HTTP/3 over QUIC each answer that question differently — multiplexing streams, eliminating head-of-line blocking at different layers, and migrating connections across network changes. The caching layer and the wire protocol layer are independent levers: you can have aggressive caching with a slow wire protocol, or great multiplexing with terrible cache hit rates. Mastery is knowing how to tune both, and which one is your bottleneck on any given page.
