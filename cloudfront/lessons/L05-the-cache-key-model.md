# The Cache Key Model
> **Cache key = cache universe**: every element you add to the key multiplies the number of distinct cached copies — and divides your hit rate.

**Tier:** Intermediate  ·  **Lesson handle:** Deliberately tank a cache hit rate by adding a high-cardinality query string to the cache key, observe the all-Miss behavior, then strip it back out and prove the hit rate recovers — articulating in writing why each included element multiplies cache entries.

---

## Intuition

Picture a library with one copy of every book. When someone asks for *Moby Dick*, the librarian checks the shelf, finds it, and hands it over without going back to the publisher. That is a cache hit.

Now imagine the library decides to stock a *separate* copy for every combination of: the reader's name, the time of day, and which reading chair they prefer. Suddenly "Moby Dick" is not one entry — it is millions. Every new patron triggers a trip to the publisher because the exact combination has never been stocked before. The library is full of books nobody will ever re-read. That is cache fragmentation, and it is exactly what happens when you include high-cardinality values in a CloudFront cache key.

The cache key is the lookup address for a cached object. Two requests that produce the same cache key get the same cached response. Two requests that differ in even one key component are treated as requests for entirely different objects, each requiring its own copy. This is the single most important concept in CloudFront performance: **the set of elements in your cache key determines how finely the cache is sliced**.

A URL like `https://cdn.example.com/product.json` looks like one thing to a human. To CloudFront, it might represent:

- 1 cached object (if the key is just the path)
- Dozens of cached objects (if you include a `locale` query string that has 30 values)
- Effectively infinite cached objects (if you include a `sessionId` query string that is unique per visitor)

Every one of those cases is "correct" from a correctness standpoint — each origin response really is different given those inputs. But from a *performance* standpoint, the third case turns your CDN into an expensive reverse proxy that caches nothing useful.

---

## What's actually happening

### The cache key defined

CloudFront's cache key is the compound identifier it uses to look up whether a cached object exists for a given request. By default, the cache key contains only two things:

1. The **hostname** of the distribution (e.g., `d1abc123.cloudfront.net` or your CNAME)
2. The **URL path** (e.g., `/product.json`)

That is it. Query strings, cookies, and request headers are ignored by default. This is intentionally conservative: the default maximizes cache reuse at the cost of ignoring any request variation that might affect the response.

You extend the cache key through a **cache policy** attached to a cache behavior. A cache policy lets you add three categories of request attributes to the key:

- **Query strings** — individual parameters from the URL (`?color=red&size=L`)
- **HTTP headers** — specific request headers (`Accept-Language`, `CloudFront-Viewer-Country`, etc.)
- **Cookies** — named cookies from the `Cookie` header

For each category you choose a behavior:

| Behavior | Meaning |
|---|---|
| `none` | Never include this category in the cache key |
| `whitelist` | Include only the named items you list |
| `allExcept` | Include everything except the named items you list |
| `all` | Include the entire category in the cache key |

These are the real API strings used by the CloudFront API and CloudFormation. Check current AWS docs for the exact field names if you are writing IaC.

A cache policy whitelisting just the `color` query string, and nothing else, looks like this:

```json
{
  "QueryStringsConfig": {
    "QueryStringBehavior": "whitelist",
    "QueryStrings": {
      "Quantity": 1,
      "Items": ["color"]
    }
  },
  "HeadersConfig": { "HeaderBehavior": "none" },
  "CookiesConfig": { "CookieBehavior": "none" }
}
```

### Cache key vs. what reaches the origin

Here is the distinction that trips people up: **what is in the cache key is not the same thing as what CloudFront forwards to the origin**.

- The **cache policy** controls the cache key — and anything in the cache key is *automatically* also forwarded to the origin.
- The **origin request policy** controls what additional data is sent to the origin *beyond* what is in the cache key.

This separation, introduced in 2020, is the key architectural insight. Before it existed, every piece of data you forwarded to the origin also entered the cache key, making it impossible to pass session data to an origin without fragmenting the cache. Now you can:

- Keep the cache key narrow (just the path, maybe one query string)
- Forward rich request context to the origin (headers, cookies, many query strings) via the origin request policy

The origin gets all the data it needs. The cache key stays tight. Hit rate stays high. This is covered in depth in rung 7; for now, just internalize the boundary: **cache policy = cache key; origin request policy = extra forwarding**.

### How cardinality shatters the cache

Cardinality is the number of distinct values a key component can take. Low-cardinality components are safe to include; high-cardinality components are dangerous.

**Example: a `theme` query string**

`/page.html?theme=dark` vs. `/page.html?theme=light`

There are two themes. Including `theme` in the cache key creates two cache entries. Both will be populated quickly, both will be reused constantly. Including `theme` is the right call here.

**Example: a `version` query string used for cache-busting**

`/app.js?v=1.0.0` vs. `/app.js?v=1.0.1`

There are a handful of deployed versions at any one time. Low cardinality. Fine to include.

**Example: a `sessionId` query string**

`/api/feed?sessionId=8f3a...` — unique per browser session, millions of distinct values.

Including `sessionId` in the cache key means every single session generates a cache Miss, fetches from origin, stores a cached object that will never be reused, and then the object ages out before the next request with that session ID arrives. You have built the world's most expensive passthrough. Hit rate approaches zero.

**Example: a timestamp or nonce**

`/data.json?t=1718278412953` — millisecond Unix timestamp. Infinite distinct values. Every single request is a Miss. You have completely bypassed the CDN.

The math is simple: if the cache key can take N distinct values, you need N requests before any of them can be served from cache. For a static asset with 2 themes, N=2 and warm-up is instant. For a feed parameterized by session ID with 1 million active sessions, N=1,000,000 and the cache will never warm.

### Normalization

CloudFront applies normalization to cache key components before computing the lookup. This matters in a few practical ways:

**Query string ordering**: CloudFront sorts query string parameters alphabetically before computing the cache key (when query strings are included in the key). So `?b=2&a=1` and `?a=1&b=2` produce the same cache key. This is the right behavior — you want these to be cache hits against each other — but be aware that your origin will still see the parameters in whatever order they arrive unless you normalize on the origin side too.

**Case sensitivity in query strings**: Parameter *names* and *values* are case-sensitive by default. `?Color=red` and `?color=red` are different cache key entries. If your origin treats these the same way, you are splitting what should be a single cache entry into two. Normalize at the application layer or use a CloudFront Function (rung 8) to canonicalize casing before the cache key is computed.

**Headers and cookies**: These are not normalized by CloudFront beyond selection. A `User-Agent` header has essentially infinite cardinality — never include it in the cache key unless you have a very specific reason and have enumerated the distinct values you care about.

---

## The workflow (copy this)

This exercise takes a working distribution serving a static file from rung 1 or rung 4 and deliberately breaks its hit rate, then fixes it. You will see the Miss/Hit behavior flip in real time using the `X-Cache` header.

**Prerequisites**: a CloudFront distribution in front of any origin (S3 or custom), with at least one cache behavior that currently produces `X-Cache: Hit from cloudfront` on repeated requests.

---

**Step 1 — Establish a baseline hit**

```
curl -si "https://<your-dist>.cloudfront.net/static/hello.txt" \
  | grep -E "x-cache|age"
```

Repeat the request twice. The second response should show `X-Cache: Hit from cloudfront` and a non-zero `Age`. Record the Age value. This confirms the object is cached.

---

**Step 2 — Create a high-cardinality cache policy**

In the CloudFront console:

1. Go to **Policies** → **Cache policies** → **Create cache policy**.
2. Name it `HighCardinalityDemo`.
3. Under **Cache key settings**, set **Query strings** to **All**.
4. Leave headers and cookies at `None`.
5. Set TTL values: Minimum 0, Default 86400, Maximum 31536000.
6. Click **Create**.

Setting query strings to **All** means every distinct combination of query string parameters becomes its own cache entry.

---

**Step 3 — Attach the policy to your behavior**

1. Open your distribution → **Behaviors** → edit the behavior serving `hello.txt`.
2. Under **Cache policy**, switch from the current policy to `HighCardinalityDemo`.
3. Save and wait for the distribution to deploy (status returns to **Deployed**).

---

**Step 4 — Tank the hit rate**

Now request the same object with a unique query string each time. A timestamp or random number works:

```bash
for i in $(seq 1 5); do
  curl -si "https://<your-dist>.cloudfront.net/static/hello.txt?nonce=$(date +%s%N)" \
    | grep -E "x-cache|age"
  sleep 1
done
```

Every response will show `X-Cache: Miss from cloudfront`. Each request has a unique `nonce` value, so each one is a different cache key entry. CloudFront fetches from origin every time. Your hit rate is zero.

---

**Step 5 — Confirm with a repeated identical URL**

Send the *same* URL (with the same nonce) twice:

```bash
URL="https://<your-dist>.cloudfront.net/static/hello.txt?nonce=12345"
curl -si "$URL" | grep x-cache   # Miss
curl -si "$URL" | grep x-cache   # Hit
```

The second identical request is a Hit. This confirms the cache key is working — it just has so many distinct entries that reuse only occurs when a URL is repeated exactly.

---

**Step 6 — Fix it: strip query strings from the cache key**

Create a new policy (or use AWS Managed Policy `CachingOptimized`):

1. **Policies** → **Cache policies** → **Create cache policy**.
2. Name it `NarrowKey`.
3. **Query strings**: `None`.
4. Same TTL settings as before.
5. Attach this policy to your behavior and redeploy.

---

**Step 7 — Prove the hit rate recovers**

After deployment, run the same nonce loop:

```bash
for i in $(seq 1 5); do
  curl -si "https://<your-dist>.cloudfront.net/static/hello.txt?nonce=$(date +%s%N)" \
    | grep -E "x-cache|age"
  sleep 1
done
```

The first request is a Miss (cold cache). Every subsequent request — regardless of the `nonce` value — is a Hit. CloudFront ignores the query string entirely because it is not in the cache key. Five requests, four hits.

---

**Step 8 — Write the explanation**

Before moving on, write two or three sentences for each of the following, in your own words:

- Why did adding `?nonce=<random>` produce a Miss every time?
- Why did the second request with the *same* nonce produce a Hit?
- Why does removing query strings from the cache key let requests with *different* nonces share a cache entry?
- What would break if the origin actually needed the query string to generate a different response?

This written articulation is the real deliverable of this rung. The configuration steps are mechanical; the reasoning is the skill.

---

## Produce the artifact

After completing the workflow, produce a **cache key audit table** for a hypothetical distribution. Fill in every column. This is the format you will use in real architecture reviews.

```
Distribution: example.com CDN

| Behavior Path | Origin        | Cache Key Elements                       | Cardinality Risk | Verdict     |
|---------------|---------------|------------------------------------------|-----------------|-------------|
| /static/*     | S3 assets     | path only                                | None            | Optimal     |
| /api/products | API Gateway   | path + ?category (whitelist)             | Low (~50 cats)  | Acceptable  |
| /api/user/*   | Lambda        | path + Cookie: sessionId                 | Extreme         | Fix this    |
| /images/*     | S3 images     | path + Accept header                     | Medium (3-4)    | Review      |
| /search       | API Gateway   | path + all query strings                 | Extreme         | Fix this    |
```

For each row marked "Fix this", write the corrected configuration:

- What should be in the cache key?
- What should move to the origin request policy instead?
- What is the expected qualitative impact on hit rate?

Use your actual distribution's behaviors if you have access. Otherwise, invent a realistic e-commerce or media distribution and populate the table.

---

## Pitfalls

### Pitfall 1 — Including `all` query strings "just to be safe"

**What happens**: Engineers sometimes set query strings to `All` because they are not sure which ones the origin needs. This feels safe. It is not. It guarantees that any query string variation — tracking parameters, analytics UTM tags, A/B test tokens, browser cache-busters — creates a separate cache entry. UTM parameters alone (`utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, `utm_term`) can produce dozens of distinct cache keys per URL. Combined with session-specific values, the hit rate collapses.

**The fix**: Audit which query strings actually affect the origin response. Put only those in the cache key (`whitelist`). Strip tracking and analytics parameters entirely — they should not be in the cache key, and usually do not need to reach the origin either. A CloudFront Function at the viewer request trigger can strip known passthrough-only parameters before the cache key is computed (covered in rung 8).

---

### Pitfall 2 — Forwarding headers that vary per request

**What happens**: `User-Agent` is the classic example. It looks useful — maybe the origin serves different HTML for mobile vs. desktop. But `User-Agent` has thousands of distinct values. Including the raw header in the cache key creates a nearly unique entry per browser version per device. Hit rate approaches zero.

**The fix**: Use `CloudFront-Is-Mobile-Viewer`, `CloudFront-Is-Tablet-Viewer`, and `CloudFront-Is-Desktop-Viewer` — headers that CloudFront adds automatically with boolean (`true`/`false`) values. These have cardinality 2 or 3. Include one of these in the cache key instead of `User-Agent`. The origin gets a low-cardinality signal; the cache has a manageable number of entries.

---

### Pitfall 3 — Confusing "in the cache key" with "forwarded to the origin"

**What happens**: Engineers discover they need to pass an `Authorization` header to the origin, add it to the cache policy, and accidentally include it in the cache key. Every distinct `Authorization` value becomes a separate cache entry — and since authorization tokens are often per-user or per-session, they have extreme cardinality. Additionally, caching responses keyed on auth tokens creates security risks (one user's cached response potentially served to another if tokens collide, however unlikely).

**The fix**: Authorization values almost never belong in the cache key. They belong in the origin request policy. The origin still receives the header; it just does not participate in cache lookup. If the response genuinely differs per user (a personalized dashboard), that content should not be cached at the CDN layer at all — use `CachingDisabled` for those behaviors and let origin handle it.

---

### Pitfall 4 — Query string ordering inconsistency from clients

**What happens**: CloudFront normalizes query string order alphabetically. Your origin might not. If a client sends `?b=2&a=1` and another sends `?a=1&b=2`, CloudFront treats them as the same cache entry (good). But if your origin has a bug that produces different responses depending on parameter order, you now have a cache poisoning risk: whichever order arrived first gets cached and served to everyone.

**The fix**: Normalize query string handling on the origin. Do not rely on parameter order for business logic. This is good practice independent of CloudFront.

---

### Pitfall 5 — Forgetting that the `Host` header is always in the key

**What happens**: The `Host` header (i.e., the distribution domain) is always part of the cache key. This means objects cached for `d1abc.cloudfront.net` and `cdn.example.com` (even if pointing to the same distribution) are separate cache entries. This usually does not matter because you use one CNAME, but it can surprise you during migration if you switch from the default distribution domain to a custom domain.

**The fix**: Migrate your CNAME before expecting warm-cache traffic. Alternatively, understand that the cache will be cold for a period after the domain switch.

---

### Pitfall 6 — Expecting the cache to be warm immediately after policy changes

**What happens**: You change the cache policy (add or remove a key component). The cache does not invalidate. But the existing cached objects were stored under the *old* key format, and new requests use the *new* key format. They simply miss and repopulate. For a brief period you may see lower hit rates even with a correct narrow key, because the cache is rebuilding under the new key structure.

**The fix**: This is expected behavior. Plan for a warm-up period after cache policy changes. If you need immediate correct behavior, issue an invalidation after the policy change deploys.

---

## Terms used

**Cache key**
The compound identifier CloudFront uses to look up a cached object. Two requests with the same cache key return the same cached response. Two requests with different cache keys are treated as separate objects. Composed of the distribution hostname, URL path, and any additional headers, cookies, or query strings you configure in a cache policy.

**Cache policy**
A named, reusable CloudFront configuration object that controls two things: (1) the TTL settings for cached objects, and (2) which request attributes (query strings, headers, cookies) are included in the cache key. Attached per cache behavior.

**Origin request policy**
A named, reusable CloudFront configuration object that controls which additional request attributes are forwarded to the origin *beyond* what is in the cache key. Attributes in the cache policy are automatically forwarded; the origin request policy adds to that set without affecting the cache key.

**Cardinality**
The number of distinct values a given attribute can take. Low cardinality (2–100 values) is generally safe to include in a cache key. High cardinality (thousands to infinite values) fragments the cache and destroys hit rate.

**Cache fragmentation**
The state in which a cache holds many distinct entries for what is logically the same resource, because the cache key includes high-cardinality components. Each entry is rarely or never reused, making the cache effectively useless for those requests.

**Hit rate (cache hit ratio)**
The fraction of requests served from the CloudFront cache without contacting the origin. A higher hit rate means lower origin load, lower latency for viewers, and lower origin-facing data transfer costs.

**`X-Cache` header**
A response header CloudFront adds to every response indicating where the response came from: `Hit from cloudfront` (served from edge cache), `Miss from cloudfront` (fetched from origin), or `RefreshHit from cloudfront` (object was stale, CloudFront revalidated with origin and the origin confirmed the cached copy was still valid).

**Query string behavior**
The setting within a cache policy that controls how query strings participate in the cache key. Options: `none` (ignore all), `whitelist` (include only listed parameters), `allExcept` (include all except listed), `all` (include entire query string).

**Normalization**
The process of canonicalizing a cache key component before lookup. CloudFront sorts query string parameters alphabetically, which ensures that `?a=1&b=2` and `?b=2&a=1` resolve to the same cache entry. CloudFront does not normalize header or cookie values.

**Managed cache policy**
AWS-provided cache policies with pre-configured settings for common use cases. Key policies: `CachingOptimized` (query strings/cookies/headers all None — maximum cache efficiency for static content), `CachingDisabled` (effectively disables caching; used for dynamic content), `UseOriginCacheControlHeaders` (TTL driven entirely by origin Cache-Control directives). Check current AWS docs for the full list and exact configurations.

**`CloudFront-Is-Mobile-Viewer`**
A CloudFront-added request header with a boolean value (`true`/`false`) indicating whether the viewer device appears to be mobile. A low-cardinality alternative to including the raw `User-Agent` header in the cache key when serving device-specific content.

---

## Going deeper

This rung established the *structure* of the cache key and why cardinality is the enemy of hit rate. The natural next question is: once you understand that some data must stay out of the cache key, how do you still get that data to your origin? That is the three-policy architecture — cache policy, origin request policy, and response headers policy — covered in rung 7.

Before that, rung 6 covers the *temporal* dimension: how long CloudFront holds a cache entry once it exists, how origin `Cache-Control` headers interact with distribution TTL settings, and why the right freshness strategy (versioned filenames) makes invalidation mostly unnecessary.

**Bridge to rung 6**: You now know that the cache key controls *which* requests share a cached response. Rung 6 explains *how long* that shared response stays valid before CloudFront must check the origin again — and how to design your origin's response headers so that the answer is almost always "a very long time."

**Deeper study**:
- AWS docs: [Control the cache key with a policy](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/controlling-the-cache-key.html)
- AWS docs: [Understand cache policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cache-key-understand-cache-policy.html)
- AWS docs: [Understand how origin request policies and cache policies work together](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/understanding-how-origin-request-policies-and-cache-policies-work-together.html)
- AWS docs: [Use managed cache policies](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/using-managed-cache-policies.html)
- For the full query string behavior API reference, see the [CachePolicyQueryStringsConfig API docs](https://docs.aws.amazon.com/cloudfront/latest/APIReference/API_CachePolicyQueryStringsConfig.html)
