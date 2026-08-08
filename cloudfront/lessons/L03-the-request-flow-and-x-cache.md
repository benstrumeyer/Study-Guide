# The Request Flow and Reading X-Cache
> **Diagnostic foundation**: Read two headers — X-Cache and Age — to know exactly where CloudFront served a response from and how long ago it was cached.

**Tier:** Novice  ·  **Lesson handle:** Trace a single object through the flow: force a cold cache, capture the first (`Miss from cloudfront`) and second (`Hit from cloudfront`) responses, then document where in the flow the object was served from and how `Age` increments between requests.

---

## Intuition

Picture a chain of grocery stores. Your neighborhood has a small corner store that only stocks the most popular items. Behind it, serving several neighborhoods, sits a mid-size regional warehouse that stocks a much wider range. And behind that, far away, is the main supplier's distribution center — the source of truth.

When you walk into the corner store and ask for something it stocks, you get it instantly. If the corner store is out of stock, it calls the regional warehouse. If the warehouse also doesn't have it, the warehouse calls the distribution center. In every case, what comes back from the distribution center gets cached at both the warehouse and your corner store, so the next person who asks gets it locally.

CloudFront works exactly like this chain:

- **Edge location (POP)** — the corner store. Close to you, small cache, fastest possible response.
- **Regional edge cache (REC)** — the mid-size warehouse. Fewer of them globally, much larger cache, still faster than the origin.
- **Origin** — the distribution center. Your S3 bucket, ALB, or custom server. This is where truth lives.

When a viewer requests an object that is new or expired from every level, it travels all the way to the origin. That round-trip is a **cache miss**. When a viewer requests the same object shortly after, the edge location serves it without leaving its own memory. That is a **cache hit**. The `X-Cache` header tells you which of these happened, and `Age` tells you how fresh the cached copy is.

---

## What's Actually Happening

### The two-tier cache hierarchy

CloudFront deploys two distinct layers between viewers and your origin.

**Edge POPs** are the outermost layer. There are more of them — spread across hundreds of cities worldwide — but their caches are smaller, so less popular content falls out of them more quickly. Every viewer request lands here first.

**Regional edge caches (RECs)** sit one tier inward. There are fewer of them — roughly a dozen globally at the time of writing, check current docs for the exact count — but each has a substantially larger cache. They act as a backstop: when the edge POP doesn't have an object, it checks the nearest REC before going all the way to the origin. This dramatically reduces origin traffic for content that is moderately popular or has been recently evicted from a POP.

What this means in practice: a miss at the edge POP is not necessarily a miss at the whole CloudFront network. The object may already be cached at the REC from another region's POPs serving the same content. In that case, CloudFront still returns `Miss from cloudfront` in the `X-Cache` header (because the edge POP's cache was not hot), but the response time will be noticeably faster than a true origin fetch. The `X-Cache` header describes the edge POP's perspective, not the REC's.

### Origin Shield (optional third tier)

For completeness: AWS offers **Origin Shield**, an optional additional caching layer that sits in front of your origin and behind the RECs. It concentrates all cache-miss traffic from every REC into a single point before hitting your origin, further reducing origin load. You configure it per-origin and pay separately for it. Origin Shield is not the same as a REC — it is opt-in, you choose which AWS region hosts it, and its primary purpose is origin protection, not latency reduction. Rung 2 set up your origin as private; Origin Shield is the next step in hardening that origin against traffic spikes. Check current docs for pricing and supported regions.

Origin Shield is a field on the origin's own config, not a separate resource:

```json
{
  "Id": "s3-static-origin",
  "DomainName": "my-assets.s3.us-east-1.amazonaws.com",
  "OriginShield": {
    "Enabled": true,
    "OriginShieldRegion": "us-east-1"
  }
}
```

### The four lifecycle phases

Every object that flows through CloudFront passes through four distinct phases. Later rungs (edge compute, headers policies) hook into these phases, so internalizing them now saves confusion later.

```
Viewer ──► [1] Viewer Request ──► Edge POP Cache Check
                                        │
                              Hit: skip to [4]
                                        │
                              Miss: ──► [2] Origin Request ──► Origin
                                                                    │
                                             [3] Origin Response ◄──┘
                                                        │
                              ◄─── [4] Viewer Response ◄┘
```

**Phase 1 — Viewer Request.** The edge POP receives the HTTP request from the viewer. CloudFront evaluates the cache key (URL, any configured query strings, headers, cookies — more on this in rung 5) to look up whether a valid cached copy exists. If the cache key matches a fresh object, execution jumps straight to Phase 4. If not, the edge POP proceeds to Phase 2.

**Phase 2 — Origin Request.** The edge POP (or REC acting on its behalf) prepares and sends a request to your origin. This phase only executes on cache misses. The request CloudFront sends to the origin can differ from the viewer's request — it can strip headers, normalize query strings, or add headers — controlled by the origin request policy you configure. This is the phase where Lambda@Edge can rewrite the request, add auth headers, or choose a different origin altogether.

**Phase 3 — Origin Response.** The origin returns a response. CloudFront inspects the response's caching directives (`Cache-Control`, `Expires`) to decide whether and for how long to cache the object. It stores a cacheable object at the REC and at the edge POP. This is also where Lambda@Edge can modify the response before it is cached — changing a header here affects every viewer who gets a cache hit, not just the viewer who triggered the miss.

**Phase 4 — Viewer Response.** CloudFront returns the response to the viewer. This phase always executes. The response includes `X-Cache` and `Age` headers that tell you what happened in the phases above.

### What X-Cache actually means

`X-Cache` is a non-standard header CloudFront adds to every response it sends to the viewer. Its value is always from the edge POP's perspective.

| Value | Meaning |
|---|---|
| `Hit from cloudfront` | The edge POP's cache had a valid, fresh copy. Phases 2 and 3 did not execute. |
| `Miss from cloudfront` | The edge POP's cache had no valid copy. Phases 2 and 3 executed (possibly hitting the REC instead of the origin, but still a miss at the POP). |
| `RefreshHit from cloudfront` | The edge POP found the object in cache but it was stale (TTL expired). CloudFront sent a conditional request (with `If-None-Match` or `If-Modified-Since`) to the origin, the origin returned 304 Not Modified, and CloudFront served the stale copy while refreshing its internal state. The viewer still gets the cached content. |
| `Error from cloudfront` | CloudFront could not fulfill the request — origin error, timeout, or CloudFront-level error. |

You will see other values in CloudFront's standard access logs (fields like `x-edge-result-type` can include `LimitExceeded`, `CapacityExceeded`, `LambdaGeneratedResponse`) but `X-Cache` in the response header is the value you read in real time from a browser or `curl`.

### The Age header

`Age` is a standard HTTP header (RFC 7234) that tells you, in seconds, how long the cached object has been sitting in the cache since it was fetched from the origin. CloudFront populates it on cache hits.

- `Age: 0` on a hit means the object was just fetched and cached moments ago (often seen on the very first hit after a miss).
- `Age: 3847` means the object has been in cache for about 64 minutes.
- No `Age` header (or `Age: 0`) on a miss is expected — the response is fresh from the origin.

`Age` lets you calculate remaining freshness: if the object's `Cache-Control: max-age=86400` and `Age` is `3847`, the object will stay fresh for another `82553` seconds before CloudFront must revalidate or re-fetch.

### Why miss latency varies

Not all misses are equal. The response time you observe on an `X-Cache: Miss from cloudfront` can range from tens of milliseconds (REC hit — object was cached at the regional tier) to hundreds of milliseconds (full origin fetch from the other side of the world). The header does not distinguish these cases. If you need that precision, look at CloudFront's real-time logs, which include `x-edge-result-type` and the time-to-first-byte fields. For everyday debugging, the X-Cache + Age combination is usually enough.

---

## The Workflow (copy this)

This procedure assumes you have a CloudFront distribution serving at least one cacheable file, set up in rung 1 or 2. Use any static file — an image or a CSS file with a meaningful `Cache-Control` header works best. If your origin sends `Cache-Control: no-store` or `no-cache`, the results will not demonstrate caching; configure the origin to send `Cache-Control: max-age=300` or use CloudFront's default cache behavior TTL (check current docs for defaults).

**1. Identify a test URL.**

Pick a specific file URL through your distribution, for example:

```
https://d1234abcdefgh.cloudfront.net/assets/logo.png
```

**2. Force a cold cache with a cache buster.**

Appending a unique query string ensures you are hitting a cache key CloudFront has never seen, guaranteeing a miss. (This only works if your cache policy does not forward query strings — if it does, use a different object name instead.)

```bash
CACHE_BUSTER=$(date +%s)
curl -s -o /dev/null -D - \
  "https://d1234abcdefgh.cloudfront.net/assets/logo.png?cb=${CACHE_BUSTER}" \
  | grep -i "x-cache\|age\|cache-control\|date"
```

**3. Record the first response headers.**

You should see something like:

```
x-cache: Miss from cloudfront
cache-control: max-age=300
date: Fri, 13 Jun 2026 14:22:01 GMT
```

No `Age` header (or `Age: 0`). The request went to your origin. Phases 1, 2, 3, and 4 all executed.

**4. Request the same URL immediately a second time (same query string).**

```bash
curl -s -o /dev/null -D - \
  "https://d1234abcdefgh.cloudfront.net/assets/logo.png?cb=${CACHE_BUSTER}" \
  | grep -i "x-cache\|age\|cache-control\|date"
```

**5. Record the second response headers.**

You should see:

```
x-cache: Hit from cloudfront
cache-control: max-age=300
age: 2
date: Fri, 13 Jun 2026 14:22:01 GMT
```

`X-Cache` is now `Hit from cloudfront`. `Age: 2` means the cached copy is 2 seconds old. Notice `date` is unchanged — it reflects when CloudFront fetched the response from your origin, not when it served it to you.

**6. Wait and request again to watch Age increment.**

```bash
sleep 30
curl -s -o /dev/null -D - \
  "https://d1234abcdefgh.cloudfront.net/assets/logo.png?cb=${CACHE_BUSTER}" \
  | grep -i "x-cache\|age"
```

Expected:

```
x-cache: Hit from cloudfront
age: 32
```

`Age` has incremented by roughly 30 seconds. The object is still fresh (max-age=300, age=32, 268 seconds remain).

**7. Wait past the TTL and watch for a RefreshHit or new Miss.**

If your TTL is short enough (e.g., `Cache-Control: max-age=10`), wait past it and request again. You will see either `Miss from cloudfront` (CloudFront re-fetched from origin) or `RefreshHit from cloudfront` (origin returned 304, CloudFront refreshed in place). Which one you get depends on whether the edge POP evicted the stale object before you requested it.

**8. Document your findings in the artifact below.**

---

## Produce the Artifact

Fill in this observation table after running the workflow. Keep a copy — you will reference it in later rungs when debugging cache hit rate and TTL issues.

```markdown
## CloudFront Request Flow Observation — [your distribution ID]

**Test URL:** https://____________.cloudfront.net/____________

**Object cache-control header:** Cache-Control: max-age=____

---

### Request 1 (cold — cache buster: ?cb=____________)

| Header       | Value                          |
|--------------|-------------------------------|
| X-Cache      | Miss from cloudfront           |
| Age          | (none)                         |
| Date         | ____________________________  |
| Cache-Control| ____________________________  |
| Response time (curl total time) | ______ ms |

**Which phases executed:** 1, 2, 3, 4
**Where the response came from:** Origin (or REC — note if response time was unexpectedly fast)

---

### Request 2 (same URL, immediate repeat)

| Header       | Value                          |
|--------------|-------------------------------|
| X-Cache      | Hit from cloudfront            |
| Age          | ______                         |
| Date         | (same as Request 1)            |
| Response time (curl total time) | ______ ms |

**Which phases executed:** 1, 4 only
**Where the response came from:** Edge POP cache

---

### Request 3 (same URL, after ~30 seconds)

| Header       | Value                          |
|--------------|-------------------------------|
| X-Cache      | Hit from cloudfront            |
| Age          | ______  (~30 + Request 2 Age)  |
| Response time (curl total time) | ______ ms |

**Age delta from Request 2:** ______ seconds
**Observation:** Age increments at approximately 1 second per real second. If Age increments faster, multiple edge servers may be serving different stale copies.

---

### Request 4 (same URL, after TTL expires — optional)

| Header       | Value                          |
|--------------|-------------------------------|
| X-Cache      | Miss from cloudfront  OR  RefreshHit from cloudfront |
| Age          | ______                         |

**If Miss:** CloudFront evicted the stale object; phases 2 and 3 re-executed.
**If RefreshHit:** CloudFront found the stale object, revalidated (304), refreshed TTL.

---

### Latency comparison

| Request | X-Cache         | Approx. Response Time |
|---------|-----------------|-----------------------|
| 1       | Miss            | ______ ms             |
| 2       | Hit             | ______ ms             |
| 3       | Hit             | ______ ms             |

**Speed difference (Miss vs Hit):** ______ ms
**Interpretation:** This delta approximates the round-trip cost of a cache miss for your origin's region. If the difference is small (< 30 ms), your origin may be very close to the edge POP, or the REC absorbed the miss.
```

---

## Pitfalls

**Pitfall 1: Your origin is sending uncacheable headers.**

If you always see `Miss from cloudfront` no matter how many times you request the same URL, the most common cause is that your origin is sending `Cache-Control: no-store`, `no-cache`, or `private`. CloudFront will not cache responses with those directives unless you override TTLs explicitly in the cache behavior. Fix: verify what your origin actually sends — `curl -I https://your-origin-domain/path` — and either adjust the origin or configure a minimum TTL in your CloudFront cache policy.

**Pitfall 2: Using a new query string on every request.**

If you forget to reuse the same cache buster value across requests, every request looks like a new cache key and you will always see misses. Fix: store the cache buster in a variable and reuse it, as shown in the workflow above.

**Pitfall 3: Your cache policy is forwarding all query strings.**

If your distribution's cache policy includes all query strings in the cache key, then `?cb=1718287321` and `?cb=1718287322` are two different cache keys. You will never see a hit this way. Fix: use a file you can rename (`logo-v2.png`) or temporarily configure a cache policy that strips query strings for this test.

**Pitfall 4: Confusing the Date header with the Age header.**

`Date` reflects when the response was generated at the origin. `Age` reflects how long it has been in CloudFront's cache. On a cache hit, `Date` does not change — the same origin-generated timestamp is replayed. This surprises people who expect `Date` to reflect "now." Fix: read `Age` for freshness, not `Date`.

**Pitfall 5: Expecting X-Cache to reveal REC vs. edge POP hits.**

`X-Cache: Miss from cloudfront` does not tell you whether the miss was served by the REC (fast) or the origin (slower). Both produce the same header value. If you need to distinguish them, compare response times qualitatively: a REC hit is typically tens of milliseconds; a cross-region origin fetch is typically hundreds. For precise data, enable real-time logs and inspect `x-edge-result-type`.

**Pitfall 6: Testing from a single geographic location and concluding globally.**

CloudFront's edge POPs are distinct caches. A warm cache in one city does not mean the cache is warm in another. If you hit your distribution from a new geographic location (or via a VPN in a different region), you will see a miss even for an object that has been hot for hours elsewhere. Fix: understand that hit rates are global averages, not per-viewer. The Age header helps — if Age is large on your first request from a new location, the REC had a hot copy.

**Pitfall 7: Treating RefreshHit as a problem.**

`RefreshHit from cloudfront` is often confused with a miss or an error. It is neither. It means CloudFront served cached content and confirmed with the origin that the content is still valid. Response times for a RefreshHit are slower than a clean hit (because of the revalidation round-trip) but faster than a full miss (because no body is transferred from origin). If you see RefreshHit frequently, it means your TTLs are low relative to your traffic pattern — which may be intentional or may be an opportunity to increase TTLs.

---

## Terms Used

**Edge location (POP — Point of Presence)**
A CloudFront server deployed in a specific city, close to viewers. The first cache tier a viewer's request hits. Smaller cache, more numerous globally.

**Regional edge cache (REC)**
A CloudFront caching layer deployed in a smaller number of locations, sitting between edge POPs and your origin. Larger cache than a POP. Absorbs misses from multiple POPs before they reach the origin.

**Origin Shield**
An optional additional caching layer that concentrates all CloudFront traffic into a single AWS region before it touches your origin. Opt-in, paid separately. Not the same as a REC.

**Cache miss**
A request where the edge POP had no valid cached copy of the object. Phases 2 and 3 execute. Indicated by `X-Cache: Miss from cloudfront`.

**Cache hit**
A request where the edge POP had a valid, fresh cached copy. Only Phases 1 and 4 execute. Indicated by `X-Cache: Hit from cloudfront`.

**Cache fill**
The act of storing a freshly fetched response (from REC or origin) into the edge POP's cache, so future requests become hits.

**RefreshHit**
A cache hit on a stale object. CloudFront served the cached copy but also sent a conditional request to the origin to revalidate. Indicated by `X-Cache: RefreshHit from cloudfront`.

**X-Cache**
A non-standard response header CloudFront adds to every viewer response. Values: `Hit from cloudfront`, `Miss from cloudfront`, `RefreshHit from cloudfront`, `Error from cloudfront`. Reflects the edge POP's cache state.

**Age**
A standard HTTP response header (RFC 7234). Its value (in seconds) is how long the cached object has been stored at the cache since it was fetched from the origin. Increments in real time. Absent (or zero) on a fresh miss.

**Viewer Request (Phase 1)**
The first lifecycle phase. The edge POP receives the request and evaluates the cache key.

**Origin Request (Phase 2)**
The second lifecycle phase. Executes only on a cache miss. CloudFront prepares and forwards the request to the origin (or REC).

**Origin Response (Phase 3)**
The third lifecycle phase. CloudFront receives the response from the origin, caches it per caching directives, and prepares to send it to the viewer.

**Viewer Response (Phase 4)**
The fourth lifecycle phase. Always executes. CloudFront sends the final response (from cache or from origin) to the viewer, including `X-Cache` and `Age`.

**Cache key**
The unique identifier CloudFront uses to look up cached objects. At minimum, it includes the URL path and host. Can also include query strings, headers, and cookies. Covered in depth in rung 5.

**Conditional request**
An HTTP request that includes `If-None-Match` (based on ETag) or `If-Modified-Since` headers to ask the origin whether the cached copy is still valid. If the origin answers 304 Not Modified, no body is transferred.

**TTL (Time To Live)**
How long CloudFront will serve a cached object before it is considered stale and must be revalidated or re-fetched. Determined by `Cache-Control: max-age`, `s-maxage`, origin response headers, and CloudFront behavior settings. Covered in depth in rung 6.

---

## Going Deeper

### What to study next

**CloudFront access logs and real-time logs.** The `X-Cache` header gives you per-request insight in real time. CloudFront's access logs give you aggregate insight — `x-edge-result-type` across thousands of requests, with timestamps and byte counts. Enable standard logging or real-time logging (delivered to Kinesis Data Streams) and look at the ratio of Hit to Miss entries. This is how you measure cache hit rate in production. Check the current docs for the fields available in each log format.

**The cache-control interaction.** You controlled TTL in this lesson by relying on your origin's `Cache-Control: max-age`. But CloudFront's own settings — minimum TTL, maximum TTL, and default TTL — interact with that header in ways that can override it. Rung 6 covers this fully.

**Origin Shield in context.** If your origin is in a single region and you are serving a global audience, a miss at a European edge POP goes all the way to us-east-1 (or wherever your origin lives). Adding Origin Shield in a region geographically between your viewers and your origin short-circuits that long-haul trip for content that is fresh at the Shield layer. The X-Cache header would still say `Miss from cloudfront` (because the edge POP missed), but the round-trip time would be shorter.

### Bridge to rung 4

You now know the mechanics of how a single request flows through CloudFront's two-tier hierarchy and how to read what happened from the response headers. What you have not yet seen is how a single distribution can route different paths — `/api/*`, `/static/*`, `/images/*` — to completely different origins with completely different caching rules. That is the cache behavior system, and it is what rung 4 is about: turning a distribution from a single pipeline into a set of ordered, path-specific pipelines, each with its own TTL, origin, and cache policy configuration.
