---
title: "AWS CloudFront — CDN: Concepts Ladder"
tags: [aws, cloudfront, cdn, study-guide, concepts]
---

# AWS CloudFront — CDN: Concepts Ladder

CloudFront is AWS's content delivery network (CDN). It sits between your users and your origin servers, caching content at hundreds of **edge locations** worldwide so that the majority of requests never reach your origin at all. The payoff is lower latency for users, reduced origin load, and a natural choke-point for security controls. This ladder walks the full stack — from spinning up your first distribution to designing multi-origin, edge-compute architectures with mature observability.

---

## Rung 1 — [Beginner] What a CDN Is and the Distribution

**Cluster:** Edge locations, points of presence (POPs) and the global edge network; what "caching at the edge" actually buys you (latency, origin offload); the CloudFront distribution as the top-level resource; the assigned `*.cloudfront.net` domain; the mental model of viewer → edge → origin.

A CloudFront **distribution** is the resource you create and configure — it is the CDN's logical unit. When you create one, AWS assigns a `*.cloudfront.net` domain that automatically routes viewers to the nearest **edge location** (a POP), where CloudFront attempts to serve the response from cache before reaching back to your origin. The two immediate gains are reduced round-trip time for the viewer and dramatically fewer requests forwarded to your origin. The `X-Cache` response header (`Hit from cloudfront` / `Miss from cloudfront`) is your real-time proof.

**Handle:** Create a distribution in front of a public origin (an S3 static site or any HTTP server), hit the `*.cloudfront.net` URL from two geographies, and observe the `X-Cache` header flip from `Miss from cloudfront` to `Hit from cloudfront` on the second request.

---

## Rung 2 — [Beginner] Origins and Securing S3 with OAC

**Cluster:** Origin types (S3 bucket origin vs S3 website endpoint vs custom/HTTP origin vs ALB); the origin as the source of truth; locking the origin so it is reachable only through CloudFront; Origin Access Control (OAC, the current mechanism) vs legacy Origin Access Identity (OAI); the bucket policy that grants CloudFront read access.

Every distribution points at one or more **origins** — the authoritative source for content. For S3 bucket origins (not the website endpoint variant), **Origin Access Control (OAC)** is the current AWS-recommended mechanism to lock the bucket down: you block all public S3 access, then attach a bucket policy granting the CloudFront service principal (`cloudfront.amazonaws.com`) `s3:GetObject` on that bucket, scoped to your specific distribution ARN. OAC supersedes the legacy **Origin Access Identity (OAI)** because it supports all regions (including post-2022 opt-in regions), SSE-KMS encrypted objects, and uses short-lived IAM credentials that rotate automatically. Note: OAC requires S3 Object Ownership to be set to **Bucket owner enforced** (the default for new buckets).

**Handle:** Convert the Rung 1 public bucket to a private bucket fronted by OAC — block all public access, attach the generated bucket policy, and confirm the `*.cloudfront.net` URL still serves content while the direct S3 URL now returns 403.

---

## Rung 3 — [Novice] The Request Flow and Reading X-Cache

**Cluster:** The four-phase request lifecycle: viewer request → origin request → origin response → viewer response; regional edge caches sitting between edge locations and the origin; cache hit vs cache miss vs cache fill; the `X-Cache` and `Age` response headers; how a miss at an edge can still be a hit at the regional edge cache.

CloudFront's request lifecycle has four named phases that matter because edge functions can run at each one (covered later). Between the outermost edge locations and your origin sits a tier of **regional edge caches** — larger, fewer nodes that back-stop multiple edge locations. A cold miss at the viewer's nearest edge may resolve from the regional cache without touching your origin at all. The `X-Cache: Miss from cloudfront` header tells you the edge served nothing from its local cache; `Hit from cloudfront` means it did. The `Age` header counts seconds since the cached copy was fetched — watching it increment across repeated requests confirms you are seeing a cached response, not fresh origin fetches.

**Handle:** Trace a single object through the flow: force a cold cache, capture the first (`Miss from cloudfront`) and second (`Hit from cloudfront`) responses, then document where in the flow the object was served from and how `Age` increments between requests.

---

## Rung 4 — [Novice] Cache Behaviors and Path Routing

**Cluster:** The default cache behavior vs additional behaviors; path-pattern matching (e.g., `/api/*`, `/images/*`) and precedence ordering; routing different paths to different origins; per-behavior settings (allowed HTTP methods, viewer protocol policy, caching vs pass-through); how one distribution fans out to multiple origins via behaviors.

A single distribution can fan out to multiple origins through **cache behaviors** — ordered rules that match incoming path patterns and apply per-path configuration. CloudFront evaluates behaviors top-down and routes the request according to the first match; the **default behavior** (`*`) always sits last as the catch-all. Each behavior independently controls which origin it routes to, which HTTP methods are allowed, whether to redirect HTTP to HTTPS, and its caching configuration. This means `/api/*` can hit a dynamic origin with caching effectively disabled while `/images/*` and `/*` serve aggressively cached static assets from S3 — all under one hostname.

**Handle:** Add a second origin and a second cache behavior so `/api/*` routes to a dynamic origin (uncached or short-TTL) while everything else serves cached static assets from S3 — verify each path lands on the intended origin.

---

## Rung 5 — [Intermediate] The Cache Key Model

**Cluster:** What the cache key is and why it determines hit rate; the components that can be included in the key (path, plus selected headers, cookies, and query strings); how including a high-cardinality element (e.g., a unique cookie or unbounded query string) shatters the cache; the difference between what is in the cache key vs what is merely forwarded to the origin; normalization concerns.

CloudFront's **cache key** is the fingerprint it uses to look up a cached response. By default the key is just the URL path, giving you maximum reuse. Every additional element you include in the key — a header, a cookie, a query-string parameter — **multiplies** the number of distinct cache entries. Including a high-cardinality element like a session cookie or a `?t=<timestamp>` parameter means every user (or every second) produces a unique cache key, yielding a 0% hit rate. The key also differs from **forwarded values**: you can forward a header to the origin for its logic without including it in the cache key, which is the foundation of the policy architecture covered in Rung 7. Always normalize query strings (lowercase, canonical order) before including them in the key.

**Handle:** Deliberately tank a cache hit rate by adding a high-cardinality query string to the cache key, observe the all-Miss behavior, then strip it back out and prove the hit rate recovers — articulating in writing why each included element multiplies cache entries.

---

## Rung 6 — [Intermediate] TTLs, Invalidation, and Freshness

**Cluster:** Min/Default/Max TTL and how they interact with origin `Cache-Control: max-age` and `s-maxage`; the precedence rule (Min TTL floors it, Max TTL caps it, Default TTL fills in when origin is silent); cache-busting via versioned/fingerprinted filenames as the preferred freshness strategy; invalidations (single paths vs wildcard) and their cost/free-tier mechanics; why invalidation is the escape hatch, not the workflow.

CloudFront respects origin `Cache-Control` headers but applies its own three-value TTL override system: **Min TTL** sets a floor (the edge will cache for at least this long regardless of origin headers), **Max TTL** sets a ceiling (the edge will cap caching even if the origin says cache longer), and **Default TTL** fills in when the origin sends no caching directive at all. The current preferred freshness strategy for static assets is **content-addressed filenames** (hash in the filename, e.g., `main.a3f2b1.js`) — these can have a very long Max TTL and never need invalidation because changing content produces a new filename. **Invalidations** (which flush specific paths or wildcards from the cache) are the escape hatch: as of current pricing the first 1,000 invalidation paths per month are free, and a wildcard path like `/*` counts as one path. Beyond the free tier, check current AWS pricing. Leaning on invalidations as a deploy strategy is slower and more fragile than fingerprinting.

**Handle:** Set up content-hashed asset filenames so deploys never need invalidation, then separately issue a wildcard invalidation on a stale path and confirm the next request is a Miss — and write down why the fingerprinting approach is cheaper and faster than invalidating on every deploy.

---

## Rung 7 — [Advanced] Cache, Origin Request, and Response Headers Policies

**Cluster:** The modern policy trio: cache policy (defines the cache key + min/default/max TTL), origin request policy (what gets forwarded to the origin without polluting the cache key), and response headers policy (inject CORS, security headers, custom headers at the edge); AWS managed policies (e.g., `CachingOptimized`, `AllViewer`, `CORS-S3Origin`) vs custom policies; the key insight that "forward to origin" and "include in cache key" are now decoupled.

The legacy **forwarded-values** model conflated cache key inclusion with origin forwarding — adding a header to the key was the only way to pass it to the origin. The modern **policy trio** decouples these concerns. The **cache policy** owns the cache key definition and TTL ranges. The **origin request policy** specifies what additional headers, cookies, and query strings reach the origin — completely independently of the cache key. The **response headers policy** runs at the edge on egress: it injects CORS headers, security headers (`Strict-Transport-Security`, `X-Frame-Options`, `Content-Security-Policy`, etc.) and custom headers without origin involvement. AWS ships a library of managed policies (`CachingOptimized` for maximum S3 hit rate, `AllViewer` to pass all viewer headers, `CORS-S3Origin` for S3 cross-origin reads) so you often need custom policies only at the margins.

**Handle:** Migrate a distribution off the legacy forwarded-values model to attach a custom cache policy, an origin request policy that forwards an `Authorization` header WITHOUT keying on it, and a response headers policy that adds security headers — verifying headers reach the origin while hit rate stays high.

---

## Rung 8 — [Advanced] Edge Compute: CloudFront Functions and Lambda@Edge

**Cluster:** The two edge-compute options and how to choose — CloudFront Functions (JavaScript only, viewer request/response triggers only, sub-millisecond, sharply constrained: no network calls, no filesystem access, no request body access, tight memory and package-size limits) vs Lambda@Edge (Node.js or Python, all four trigger points including origin request/response, can make network calls and read request bodies, higher latency and cost per invocation); the four trigger points and which runs at viewer vs origin; common patterns (URL rewrites, redirects, header normalization, A/B routing, auth at the edge).

**CloudFront Functions** run natively at every edge location in the CloudFront network — viewer request and viewer response triggers only. They are lightweight JavaScript (not full Node.js) with sharp constraints: no outbound network access, no filesystem, no access to the request body, and strict limits on package size and memory. In exchange they execute in under a millisecond and scale to tens of millions of requests per second at a fraction of Lambda@Edge cost. **Lambda@Edge** functions are full Lambda functions (Node.js or Python) deployed to `us-east-1` and automatically replicated globally. They support all four trigger points including origin request and origin response, can make network calls, read request bodies (up to 40 KB at viewer request, up to 1 MB at origin request), and run arbitrary logic — but add meaningful latency and cost. You cannot combine CloudFront Functions and Lambda@Edge on the same viewer-phase trigger; all other combinations across triggers are allowed. Common CloudFront Function patterns: URL rewrites, canonical redirects, header normalization, simple auth token inspection. Common Lambda@Edge patterns: fetching from a database or external API, JWT verification requiring a network call, origin selection logic, request body inspection.

**Handle:** Ship a CloudFront Function on the viewer request to perform a URL rewrite or add a normalized header, then implement an origin-request Lambda@Edge that does something a CloudFront Function cannot (e.g., a network call or request-body inspection) — and justify the placement of each in writing.

---

## Rung 9 — [Expert] Private Content, HTTPS, and Compression

**Cluster:** Restricting content with signed URLs (single object or narrow access) vs signed cookies (multiple objects / whole paths) and the trusted key groups that validate them; combining edge-level signing with OAC-locked origins; HTTPS at the edge — ACM certificates (must be provisioned in `us-east-1` for CloudFront regardless of distribution origin region), SNI vs dedicated IP, viewer protocol policy vs origin protocol policy, minimum TLS version; automatic compression (Gzip/Brotli) and the `Content-Encoding` / `Accept-Encoding` interplay with the cache key.

**Signed URLs** gate access to individual objects; **signed cookies** gate access to a path pattern or a whole distribution, making them the right tool for authenticated media streams or subscriber content sections. Both mechanisms are validated at the edge by **trusted key groups** — CloudFront-native key-pair containers you manage via the CloudFront API (the current recommended approach, superseding the legacy CloudFront key pair on the root AWS account). As of April 2026, CloudFront supports SHA-256 signing in addition to the older RSA-SHA1, with no additional cost and a stronger security posture. OAC and signed cookies are complementary: OAC locks the S3 origin to CloudFront; signed cookies gate which viewers CloudFront will serve. For HTTPS, ACM certificates used with CloudFront must be provisioned in **`us-east-1`** regardless of any other region in your architecture — this is a hard requirement. SNI (the default) is free; dedicated IP costs significantly more (check current pricing). Compression: CloudFront can automatically compress with Gzip or Brotli when the behavior is enabled and the viewer sends a matching `Accept-Encoding` header; the `Accept-Encoding` value becomes part of the cache key so compressed and uncompressed variants are cached separately.

**Handle:** Serve a gated asset behind CloudFront signed cookies validated by a trusted key group, attach a custom-domain ACM certificate (provisioned in `us-east-1`) with a sane minimum TLS version, and enable Brotli/Gzip compression — verifying that only signed viewers get 200s, the certificate serves your domain, and compressed responses are cached correctly.

---

## Rung 10 — [Master] Observability, Cost, and Whole-System Architecture

**Cluster:** Observability — standard access logs (delivered to S3), real-time logs (Kinesis Data Streams), CloudWatch metrics (cache hit rate, error rates, origin latency) and using them to diagnose low hit rates and origin overload; cost drivers (data transfer out by region/tier, number of requests, invalidations, edge-function invocations) and the qualitative levers that move the bill; architectural decisions — multi-origin with origin groups for failover, behavior layering at scale, when to push logic to the edge vs keep it at the origin, designing the cache key for maximum hit rate; a debugging methodology that ties `X-Cache`, `Age`, logs, and metrics into a coherent diagnostic sequence.

A production CloudFront distribution requires three observability layers working together: **CloudWatch metrics** for real-time dashboards (the `CacheHitRate`, `OriginLatency`, `5xxErrorRate`, and `TotalErrorRate` metrics are the key indicators); **standard logs** (sampled access logs delivered to S3, suitable for long-term analysis and cost attribution); and **real-time logs** (near-zero-latency delivery to Kinesis, used for live debugging). The primary cost drivers are data transfer out (priced by region and volume tier — check current AWS CloudFront pricing for the rate card), HTTP/HTTPS request counts, invalidation paths beyond the free monthly allotment, and edge-function invocations. The most powerful cost lever is **cache hit rate**: every percentage point improvement directly reduces origin egress, origin compute costs, and CloudFront origin-request charges. Architecturally, **origin groups** provide active-passive failover between two origins with configurable failover status codes; **behavior layering** lets you apply different caching, security, and compute policies to different traffic segments without separate distributions. The debugging sequence for a sudden hit-rate drop: inspect `X-Cache` on live requests → check `Age` to confirm caching is happening → examine the cache policy for recently added high-cardinality key components → review real-time logs for cache-key diversity → correlate with CloudWatch `CacheHitRate` metric timeline to pinpoint when the change took effect. As of April 2026, CloudFront also supports **cache-tag-based invalidation**, where a single invalidation request flushes all objects sharing a tag — each cache tag counts as one invalidation path for billing purposes.

**Handle:** Produce an architecture + runbook for a real distribution: a diagram of behaviors/origins/policies/edge functions, an annotated cache-hit-rate dashboard, a documented procedure for diagnosing a sudden hit-rate drop, and a qualitative cost-driver analysis with the top three levers to pull.
