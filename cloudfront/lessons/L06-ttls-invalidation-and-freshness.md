# TTLs, Invalidation, and Freshness
> **Design for cache-friendliness first**: understand how CloudFront decides how long to cache, then make invalidation an exception rather than a workflow.

**Tier:** Intermediate  ·  **Lesson handle:** Set up content-hashed asset filenames so deploys never need invalidation, then separately issue a wildcard invalidation on a stale path and confirm the next request is a Miss — and write down why the fingerprinting approach is cheaper and faster than invalidating on every deploy.

---

## Intuition

Imagine you run a newspaper stand at a busy train station. You stock a fresh batch of papers each morning. Most travelers grab one from the rack without you having to do anything — that's cache serving. But here's the tension: when is the paper "stale"? When should you throw out the old stack and put out new ones?

CloudFront faces the same question thousands of times per second. Its answer depends on two things: what *you* told it in the distribution settings (Min/Default/Max TTL), and what the *origin* told it via the `Cache-Control` response header. These two voices negotiate, and understanding who wins in each situation is the central skill of this lesson.

Now extend the analogy. You publish a special edition mid-morning. You have two ways to deal with the old papers on the rack:

1. **Recall all the papers** and swap in new ones. That's *invalidation* — expensive in labor, especially if you have hundreds of racks across hundreds of stations.
2. **Give the new edition a different name** — "Morning Special v2". Travelers who want it ask for it by name, and the old "Morning Edition" keeps serving from the rack to anyone who still wants it. That's *cache-busting via versioned filenames* — zero labor, zero confusion, instant availability.

The second approach is almost always better. This lesson explains why, and how to build it.

---

## What's Actually Happening

### The three TTL knobs

Every cache behavior in CloudFront carries three TTL values, set either on the cache behavior directly (legacy mode) or via a Cache Policy (the current recommended approach):

**Minimum TTL**
The floor. No matter what the origin says, CloudFront will cache the object for *at least* this many seconds. If your origin sends `Cache-Control: no-cache` but Minimum TTL is 60, CloudFront still caches for 60 seconds. This is a strong override — use it with care.

**Default TTL**
The fallback. When the origin sends *no* `Cache-Control` or `Expires` header, CloudFront caches for exactly this many seconds (subject to the Min/Max floor and ceiling). It fills the silence.

**Maximum TTL**
The ceiling. When the origin sends a `Cache-Control` header with a large `max-age`, CloudFront caps the actual TTL at Maximum TTL. If your origin says "cache for a year" but Maximum TTL is one day, CloudFront only caches for one day.

### The precedence rule, stated precisely

Given an origin response carrying `Cache-Control: max-age=X` (or `s-maxage=X`):

```
effective_ttl = clamp(X, Min TTL, Max TTL)
```

If the origin sends *no* caching header:

```
effective_ttl = clamp(Default TTL, Min TTL, Max TTL)
```

In plain English:
- Min TTL floors it.
- Max TTL caps it.
- Default TTL fills in when origin is silent.
- `s-maxage` takes precedence over `max-age` for shared caches like CloudFront. If both are present, CloudFront reads `s-maxage`; the browser reads `max-age`. This lets you set different cache lifetimes at the edge versus in the browser.

### Default values to know (always verify in current docs)

The AWS-managed `CachingOptimized` cache policy ships with a Default TTL of 86,400 seconds (24 hours) and a Maximum TTL of 31,536,000 seconds (one year). Minimum TTL is 1 second. These are sensible starting points for static assets but almost certainly wrong for dynamic content. Check the current AWS documentation for any policy you use, as these values can change.

### How `s-maxage` gives you two different cache lifetimes

The `s-maxage` directive in `Cache-Control` is specifically for *shared* caches — CDNs, proxies. Browsers ignore it and use `max-age` instead. This means you can write:

```
Cache-Control: max-age=0, s-maxage=86400
```

…and get a response that browsers never cache (always go to the edge) but CloudFront caches for 24 hours. This is the right pattern for HTML pages: the browser always checks CloudFront for freshness, but CloudFront rarely needs to go all the way back to the origin.

### The two freshness strategies

**Strategy A: Invalidation on deploy**
Upload new files, run an invalidation, wait for propagation (~5–10 seconds for most paths, but not guaranteed), done. Works. But it runs a race condition: in the window between your deploy and your invalidation completing, some edge locations may still serve the old content. And if you deploy frequently, invalidation costs accumulate quickly.

**Strategy B: Versioned/fingerprinted filenames**
Your build tooling produces filenames with a content hash embedded: `app.3f8a2c.js` instead of `app.js`. When the content changes, the hash changes, and the filename changes. The old filename is still valid (and still cached), but you've updated your HTML to point at the new one. Old content becomes unreachable naturally; it just ages out of the cache on its own TTL. No invalidation needed.

The HTML file itself — the one that references the hashed assets — gets served with a short TTL (or `no-cache`) so browsers and CloudFront always check for the latest version. The assets it references can have TTLs measured in years, because the filename itself is the cache key and it changes when the content changes.

### Invalidations: mechanics and cost model

When you do need to invalidate, CloudFront supports two path formats:

- **Single-path invalidation**: `/images/logo.jpg` — invalidates exactly that one object across all edge locations.
- **Wildcard invalidation**: `/images/*` — invalidates every object whose path starts with `/images/`. The `*` wildcard can only appear at the end of a path.

**The critical billing rule**: a wildcard path counts as *one* invalidation path, even if it causes CloudFront to evict thousands of files. A path like `/*` is therefore a single path that nukes your entire distribution's cache — one path charged, all objects evicted.

**The free allowance**: as of the time of this writing, AWS provides 1,000 free invalidation paths per month per account (aggregated across all distributions). Beyond that, each additional path incurs a per-path charge. Check the [current CloudFront pricing page](https://aws.amazon.com/cloudfront/pricing/) for the exact per-path cost, as pricing changes. The key insight: a team that invalidates hundreds of specific paths per deploy will exhaust the free allowance quickly. A team that uses versioned filenames may never pay an invalidation charge.

**Propagation is not instant**: after you submit an invalidation request, CloudFront must propagate it to all edge locations globally. This typically completes within seconds to a few minutes, but it is *not* atomic. During propagation, different edge locations may be serving different versions of the content. This is another argument for versioned filenames: there is no in-flight ambiguity because old filenames remain valid until they expire naturally.

A single-path invalidation from a deploy script is one CLI call:

```bash
aws cloudfront create-invalidation \
  --distribution-id E1ABCDEFGHIJKL \
  --paths "/images/*"
```

---

## The Workflow (copy this)

This workflow has two independent tracks. Complete both to satisfy the lesson handle.

### Track 1: Set up content-hashed filenames

**Step 1 — Confirm your build tooling produces hashed output.**

For Webpack/Vite/Next.js, the default production build already does this:

```
# Vite output example
dist/
  assets/
    index-BaD4f2eQ.js
    index-C8gH9mKP.css
  index.html
```

The hash in the filename (`BaD4f2eQ`) is derived from the file's content. If you change one character in `index.js`, the next build produces a different hash and therefore a different filename.

**Step 2 — Set a long TTL for hashed assets, a short TTL for HTML.**

In your CloudFront distribution, create two cache behaviors:

| Priority | Path Pattern | Cache Policy | Effective TTL |
|----------|--------------|--------------|---------------|
| 1 (higher) | `/assets/*` | Custom: Min=0, Default=31536000, Max=31536000 | 1 year |
| 2 (default) | `*` (default) | Custom: Min=0, Default=0, Max=60 | Origin-controlled, max 60 s |

For the hashed assets behavior, also configure your origin to send:

```
Cache-Control: public, max-age=31536000, immutable
```

The `immutable` directive is a signal to browsers and some CDNs that this file will never change at this URL — no need to revalidate. CloudFront itself doesn't currently act differently on `immutable`, but browsers that support it skip their stale-while-revalidate check, which reduces origin load further.

For your HTML files, serve them with:

```
Cache-Control: no-cache
```

…which (combined with a Minimum TTL of 0) means CloudFront will revalidate with the origin on each request. Since HTML files are small and requests to the origin are fast when CloudFront is geographically close, this is acceptable.

**Step 3 — Deploy and verify.**

Upload a new build. Your hashed asset filenames will have changed. Hit the site. The HTML fetches new filenames; the browser requests those new filenames; CloudFront sees a cache Miss (they've never been requested before) and fetches from origin. On the second request to the same asset, you should see `X-Cache: Hit from cloudfront`.

The old asset filenames are still cached — anyone who had the old HTML cached will still be served the old assets from the CloudFront cache until their browser TTL expires. This is graceful degradation, not a bug.

**Step 4 — Write down your observation.**

After the deploy, confirm that:
- Old asset path: still a `Hit from cloudfront` (old file is still cached)
- New asset path (first request): `Miss from cloudfront`
- New asset path (second request): `Hit from cloudfront`
- HTML path: `Miss from cloudfront` or `RefreshHit from cloudfront` (origin was checked)

No invalidation was issued. No cache was flushed. The deploy was instantaneous from the CDN's perspective.

---

### Track 2: Issue a wildcard invalidation and observe a Miss

This track simulates the scenario where you *do* need to force-evict cached content — for example, a hotfix to a non-versioned file.

**Step 1 — Set up a non-versioned test file.**

Upload a file to your S3 origin with a static name (no hash): `public/data/config.json`. Serve it through CloudFront. Confirm a Hit on the second request.

**Step 2 — Update the file without changing the filename.**

Overwrite `config.json` in S3 with new content. If you request it through CloudFront right now, you'll still get the old cached version — CloudFront doesn't know S3 changed.

**Step 3 — Issue a wildcard invalidation via the AWS Console.**

In the CloudFront console, navigate to your distribution > Invalidations > Create invalidation.

In the "Object paths" field, enter:
```
/public/data/*
```

Submit. AWS will show the invalidation request with status `In Progress`, then `Completed`.

**Step 4 — Observe the Miss.**

Before the invalidation completes, hit the path. You may still get a Hit (the eviction hasn't propagated to that edge location yet). After `Completed` status, hit it again. You should see:

```
X-Cache: Miss from cloudfront
```

On the following request:
```
X-Cache: Hit from cloudfront
```

The new content is now live at the edge.

**Step 5 — Check your invalidation path count.**

In the console, Invalidations tab, you'll see that `1 path` was charged against your monthly allowance — even though `/*` under `/public/data/` covers many possible files. That's the wildcard billing rule.

---

## Produce the Artifact

### Part A: Cache-policy cheat sheet

Fill this in for your distribution and keep it as a reference:

```
Distribution: ________________________

Cache Behavior: /assets/* (hashed static)
  Min TTL:     0
  Default TTL: 31536000   (1 year)
  Max TTL:     31536000   (1 year)
  Origin Cache-Control header: Cache-Control: public, max-age=31536000, immutable
  Expected effective TTL:      1 year
  X-Cache on second request:   Hit from cloudfront

Cache Behavior: * (HTML, default)
  Min TTL:     0
  Default TTL: 0
  Max TTL:     60
  Origin Cache-Control header: Cache-Control: no-cache
  Expected effective TTL:      0 (revalidates on every request)
  X-Cache on second request:   Miss from cloudfront (or RefreshHit)

Invalidation issued: /public/data/*
  Paths charged:  1
  Time to complete: _____ seconds
  First request after completion: Miss from cloudfront
```

### Part B: Written comparison

In 3–5 sentences, answer: Why is the fingerprinted filename approach cheaper and faster than issuing an invalidation on every deploy?

A strong answer will mention:
- The zero-propagation-delay advantage (new filenames are immediately a Miss — no wait, no race condition)
- The zero invalidation cost (no paths consumed)
- The graceful handling of in-flight users (old filenames still serve correctly until browser cache expires)
- The simplicity: your deploy pipeline needs no AWS API call, no IAM permission for `cloudfront:CreateInvalidation`

---

## Pitfalls

**Pitfall 1: Setting Minimum TTL > 0 and wondering why `no-cache` is ignored.**

If you set Minimum TTL to 60 on a cache behavior and your origin sends `Cache-Control: no-cache`, CloudFront will still cache for 60 seconds. The Minimum TTL floor is absolute. Fix: set Minimum TTL to 0 for any behavior where you want the origin's caching directives to be respected fully.

**Pitfall 2: Forgetting that Default TTL fires when the origin sends *no* header.**

Many origins — especially default S3 configurations, or Lambda functions that don't explicitly set headers — send no `Cache-Control` at all. CloudFront then falls back to Default TTL, which might be 86,400 seconds. Your dynamic API responses end up cached for a day. Fix: always explicitly set `Cache-Control` on your origin responses. Never rely on the absence of a header meaning "don't cache."

**Pitfall 3: Issuing per-file invalidations instead of wildcard invalidations.**

If your deploy pipeline invalidates 200 specific files, each file is one path. You burn through your monthly free allowance in 5 deploys. Fix: restructure to use a wildcard invalidation (`/assets/*`) or, better, switch to hashed filenames so invalidation is unnecessary.

**Pitfall 4: Assuming invalidation is instant.**

Invalidation propagates asynchronously. There is a window — typically seconds to a few minutes — where different edge locations serve different content. If your deployment is time-sensitive (a security patch, a breaking change), you cannot assume all users see the new content the moment `Completed` shows in the console. Fix: either tolerate the window (most deploys can), or use versioned filenames so there is no stale-content window at all.

**Pitfall 5: Wildcard only works at the end of the path.**

`/images/*/thumb.jpg` is not a valid CloudFront invalidation path. The `*` must be the last character (or the only character). Fix: restructure your path hierarchy so that all files you want to invalidate together share a common prefix (`/images/thumbs/*`).

**Pitfall 6: Conflating browser cache and CloudFront cache.**

`max-age` controls the browser. `s-maxage` controls CloudFront (and other shared caches). If you invalidate CloudFront but the browser has a 24-hour `max-age` cached copy, the user still sees old content until their browser TTL expires. Fix: serve HTML with `Cache-Control: no-cache` so browsers always check CloudFront for the latest, then let CloudFront's own TTL (or revalidation) control the edge-to-origin freshness.

**Pitfall 7: Paying for invalidations on a CI/CD pipeline without realizing it.**

A pipeline that runs `aws cloudfront create-invalidation --paths "/*"` on every merge to main costs one path per deploy — cheap. A pipeline that lists all changed files and invalidates each one costs `N` paths per deploy — expensive at scale. Fix: audit your pipeline. Use `/*` or a well-chosen wildcard, or switch to hashed filenames.

---

## Terms Used

**TTL (Time to Live)**
How many seconds CloudFront keeps an object in cache before it considers it stale and checks the origin again (or evicts it).

**Minimum TTL**
The floor on a cache behavior's TTL. CloudFront will cache for at least this long, regardless of origin headers.

**Default TTL**
The TTL CloudFront uses when the origin sends no `Cache-Control` or `Expires` header.

**Maximum TTL**
The ceiling on a cache behavior's TTL. CloudFront will not cache longer than this, regardless of origin headers.

**`Cache-Control: max-age`**
An HTTP response header directive telling browsers (and CDNs) how long, in seconds, to cache the response.

**`Cache-Control: s-maxage`**
Like `max-age` but addressed only to *shared* caches (CDNs, proxies). Browsers ignore it. CloudFront prefers `s-maxage` over `max-age` when both are present.

**`Cache-Control: immutable`**
A hint that the response body will never change at this URL. Browsers that support it skip revalidation during the `max-age` window. CloudFront does not currently change behavior based on `immutable`, but it is a useful browser optimization.

**Content hash / fingerprinted filename**
A filename that embeds a hash of the file's content: `app.3f8a2c.js`. When content changes, the hash and filename change, which effectively cache-busts the old URL without any explicit invalidation.

**Invalidation**
A CloudFront API operation that marks cached copies of a path as stale, forcing edge locations to fetch a fresh copy from the origin on the next request. Takes seconds to minutes to propagate globally.

**Invalidation path**
The string you submit in an invalidation request. Can be a single file (`/images/logo.jpg`) or a wildcard (`/images/*`). Each path counts as one unit against your monthly free allowance, regardless of how many files a wildcard covers.

**Free invalidation allowance**
AWS provides a fixed number of free invalidation paths per month across all distributions in an account. Paths beyond the allowance are charged individually. Check current AWS pricing for exact numbers.

**RefreshHit**
An `X-Cache` value indicating CloudFront sent a conditional request to the origin (with `If-Modified-Since` or `If-None-Match`), the origin responded `304 Not Modified`, and CloudFront served the cached copy with a refreshed TTL.

**Propagation window**
The time between an invalidation being submitted and it reaching all edge locations globally. Not instantaneous; typically seconds to a few minutes.

---

## Going Deeper

**What to study next:**

- **Cache Policies in depth**: This lesson set TTLs on cache behaviors using direct values. Rung 7 replaces that model with the three-policy architecture (Cache Policy, Origin Request Policy, Response Headers Policy), which separates the cache key from what the origin receives and from what the viewer sees. Understanding why that separation matters — and why it was invented — is the central skill of rung 7.

- **Content hashing in build tools**: Read how Vite's `build.rollupOptions.output.assetFileNames` and Webpack's `[contenthash]` placeholder work. Understanding that the hash is derived from the final bundled content (not just source files) matters when you have shared dependencies that change the hash of many files at once.

- **CloudFront real-time logs and cache hit rate reporting**: Before you can tune TTLs for a real production workload, you need to be able to measure the cache hit rate. Rung 10 covers the observability layer, but it is worth previewing `CloudFront-Cache-Statistics` metrics in CloudWatch now to see what your current hit rate looks like.

**Bridge to Rung 7:**

You now know *how long* CloudFront caches and *when* to bust that cache. Rung 7 asks a harder question: *what exactly is the cache key?* The cache key determines how many distinct cached copies exist for a given URL path — include a session cookie and you may have millions of copies that never hit each other. The three-policy architecture is the mechanism CloudFront gives you to control the key with surgical precision, and it is what separates a CDN configuration that happens to work from one that is deliberately designed.
