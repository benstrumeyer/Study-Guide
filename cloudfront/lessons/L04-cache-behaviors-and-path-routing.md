# Cache Behaviors and Path Routing

> **One distribution, many rules**: A CloudFront distribution is not a single policy — it is an ordered list of cache behaviors, each matching a path pattern and carrying its own full configuration.

**Tier:** Novice  ·  **Lesson handle:** Add a second origin and a second cache behavior so `/api/*` routes to a dynamic origin (uncached or short-TTL) while everything else serves cached static assets from S3 — verify each path lands on the intended origin.

---

## Intuition

Picture a large hotel with a single front door. When a guest walks in and says where they want to go, the concierge checks a rulebook from top to bottom. The first rule that matches the guest's destination decides which hallway they get sent down — and each hallway has its own rules: restricted entry for some, open for others, valet parking for a few.

CloudFront works exactly the same way. The "front door" is your distribution's domain (`d1234abcd.cloudfront.net` or your custom domain). The "rulebook" is the ordered list of **cache behaviors**. Every inbound request is matched against path patterns in that list, from top to bottom. The first pattern that matches wins, and that behavior's full configuration — which origin to contact, which HTTP methods to allow, how long to cache, what protocol to enforce — governs that request completely.

The default cache behavior is always at the bottom of the list, with the catch-all pattern `*`. It is the last resort. Every request that does not match any of the named behaviors above it falls through to the default.

This architecture solves a problem that trips up every new CloudFront user: you have a single distribution serving a React SPA, some images, and a REST API. Your static assets should be cached aggressively. Your API should never be cached — or cached for only a few seconds. Your images should be served with compression. These requirements conflict with each other, and a single flat configuration cannot satisfy all of them simultaneously.

Cache behaviors are the answer. You give each class of traffic its own slice of configuration, and CloudFront routes traffic to the right slice before anything else happens.

---

## What's actually happening

### The behavior list and its anatomy

Every CloudFront distribution contains exactly one **default cache behavior** plus zero or more **additional cache behaviors**. The default behavior's path pattern is hardcoded to `*` and cannot be changed; it exists to catch everything that did not match anything more specific. Additional behaviors take any path pattern you define: `/api/*`, `/images/*.jpg`, `/static/*`, and so on.

When a request arrives at an edge location, CloudFront evaluates the additional behaviors in the order they appear in the console (or in the `DistributionConfig.CacheBehaviors` list in the API). The moment a pattern matches, evaluation stops and that behavior governs the request. If nothing matches, the default behavior applies. The default behavior is never evaluated mid-list — it is always last.

```mermaid
flowchart TD
    Start["Request: /api/users"] --> P1{"Matches /images/*?"}
    P1 -- Yes --> B1["Route to S3 images origin"]
    P1 -- No --> P2{"Matches /api/*?"}
    P2 -- Yes --> B2["Route to API origin, CachingDisabled"]
    P2 -- No --> P3["No additional pattern matched"]
    P3 --> B3["Falls through to default behavior *, S3 static origin"]
```
*First match wins: CloudFront checks additional behaviors top-to-bottom and stops the instant one matches, only reaching the default `*` behavior when nothing else fit.*

Check current AWS documentation for the exact quota on behaviors per distribution; the limit is in the tens and can be raised by a service quota increase request.

### What a single behavior configures

Each behavior is a self-contained configuration unit. Its key fields:

**Path pattern** — the glob-style string that routes traffic here. Supported wildcards: `*` matches any number of characters including `/`; `?` matches any single character. Pattern `/api/*` matches `/api/users`, `/api/orders/123`, and `/api/`. Pattern `/images/*.jpg` matches `/images/hero.jpg` but not `/images/thumb/small.jpg` (the `*` does not cross directory boundaries in the `?` sense — but in practice CloudFront's `*` does match slashes, so `/images/*` matches nested paths too). The safest rule: **more specific patterns must be listed above more general ones.**

**Origin or origin group** — which upstream server CloudFront contacts for a cache miss. Each behavior routes to exactly one origin (or one origin group for failover, covered in later rungs). This is how you split `/api/*` to an ALB and `*` to S3 within a single distribution.

**Viewer protocol policy** — three options: `Allow All` (HTTP and HTTPS both accepted), `Redirect HTTP to HTTPS` (most common production setting), or `HTTPS Only` (strict; HTTP requests get a 403).

**Allowed HTTP methods** — which verbs CloudFront forwards to the origin. Three preset groups: `GET, HEAD` (read-only, caching works normally); `GET, HEAD, OPTIONS` (adds preflight support); `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` (full CRUD, required for API endpoints). Choosing the full set does not automatically disable caching — that is controlled by TTL settings and cache policies.

**Cached HTTP methods** — a subset of allowed methods that CloudFront will actually cache. `GET` and `HEAD` are always eligible for caching. `OPTIONS` responses can optionally be cached. `POST`, `PUT`, `DELETE`, and `PATCH` are never cached regardless of this setting.

**Cache policy** — controls the cache key: which query strings, headers, and cookies are included. Rung 5 covers this in depth. For now, know that `CachingDisabled` (an AWS-managed policy) sets all TTLs to zero and is the right choice for an uncached API behavior.

**Origin request policy** — controls what CloudFront forwards to the origin beyond what is in the cache key. Rung 7 covers this.

**Response headers policy** — controls headers added to viewer responses (CORS, security headers, etc.).

**TTL settings** — minimum, default, and maximum TTL in seconds. These interact with `Cache-Control` headers from the origin. Setting all three to zero effectively disables caching for that behavior without having to use a named policy. More on this in Rung 6.

**Compress objects automatically** — when enabled, CloudFront compresses responses for viewers that send `Accept-Encoding: gzip` or `Accept-Encoding: br`. Enable this on every behavior unless the origin already compresses or the content is not compressible (audio, video, pre-compressed archives).

**Function associations** — Lambda@Edge or CloudFront Functions attached at viewer-request, origin-request, origin-response, or viewer-response. Rung 8 covers edge compute.

**Field-level encryption** — for encrypting specific POST fields at the edge. Rarely needed for typical distributions.

**Smooth Streaming** — for Microsoft Smooth Streaming media format. Niche; ignore unless you are building a media delivery system.

### Path pattern matching rules in detail

CloudFront evaluates patterns in the order you defined them — not from most-specific to least-specific automatically. **Order is your responsibility.** If you list `*` above `/api/*`, every request matches `*` first and `/api/*` is never reached.

Pattern syntax rules:
- A leading `/` is optional; CloudFront treats `/images/*` and `images/*` identically.
- `*` matches zero or more characters, including `/`.
- `?` matches exactly one character, not including `/`.
- Patterns are case-sensitive on path, but CloudFront normalizes the request path before matching.
- You cannot use regular expressions — only the `*` and `?` wildcards.

Common patterns and what they match:

| Pattern | Matches | Does not match |
|---|---|---|
| `/api/*` | `/api/users`, `/api/v2/orders` | `/apiv2/users` |
| `/images/*.jpg` | `/images/hero.jpg` | `/images/gallery/thumb.jpg` (the `?` would block it, but `*` in CF matches slashes, so this *does* match — test your patterns) |
| `*.css` | `/styles/app.css`, `/vendor/reset.css` | `/styles/app.js` |
| `/static/*` | `/static/bundle.js`, `/static/fonts/bold.woff2` | `/api/static/data` |
| `*` | Everything | Nothing — it catches everything |

When multiple behaviors could match a path, CloudFront picks whichever appears first in the list. The console shows behaviors in evaluation order; what you see is what runs.

### Multiple origins in one distribution

A distribution can have many origins. You add each upstream server (S3 bucket, ALB, API Gateway endpoint, custom HTTP server) as a named origin, then reference that origin by name inside each behavior. A typical two-origin setup:

- **Origin A**: `my-assets.s3.amazonaws.com` — S3 bucket, locked down with OAC (Rung 2).
- **Origin B**: `api.example.com` — ALB or API Gateway serving dynamic content.

The default behavior points at Origin A. An additional behavior for `/api/*` points at Origin B. From the viewer's perspective, there is only one hostname. CloudFront is doing the routing internally.

This pattern — one domain, multiple upstreams, path-based routing — is one of the most important CloudFront use cases. It lets you put a CDN in front of a full-stack application without requiring separate domains for static vs dynamic traffic.

### Why the default behavior matters

The default behavior is not just a fallback — it is often the most-used path in your distribution (if your static assets outnumber your API calls). Give it careful thought:

- Point it at the correct origin (usually your S3 static hosting bucket).
- Set an appropriate caching policy (long TTL for versioned assets).
- Enable compression.
- Use `Redirect HTTP to HTTPS`.
- Allow only `GET, HEAD` or `GET, HEAD, OPTIONS` unless you have a specific reason to allow mutations.

A poorly configured default behavior will silently serve every unmatched request — including `/robots.txt`, `/favicon.ico`, error pages, and any path you forgot to add a behavior for — from whatever origin it points at.

---

## The workflow (copy this)

This procedure adds a second origin (an API backend) and a second cache behavior (`/api/*`) to an existing distribution that already serves static assets from S3 via the default behavior. You will verify each path lands on the correct origin.

### Prerequisites

- A working distribution from Rungs 1–3 with an S3 origin as the default.
- An API endpoint to use as the second origin. For this walkthrough, use a public echo service (`httpbin.org`) or your own ALB. Any HTTP endpoint that returns a response works for verification purposes.

---

### Step 1 — Add the second origin

1. Open the AWS Console → **CloudFront** → your distribution → **Origins** tab.
2. Click **Create origin**.
3. **Origin domain**: enter your API origin domain (e.g., `httpbin.org` or `api.example.com`). Do not include the scheme or path.
4. **Protocol**: choose `HTTPS only` if your origin supports it; `Match viewer` otherwise. For a public echo service, `HTTPS only` works.
5. **Origin path** (optional): if all your API traffic should be prefixed at the origin (e.g., requests to `/api/status` should hit `/status` at the origin), enter a path prefix like `/api` here. Leave blank if the origin expects to receive the full path as-is.
6. **Name**: give it a memorable name, e.g., `api-origin`.
7. **Connection attempts**, **Connection timeout**, **Response timeout**: leave at defaults for now.
8. **Additional settings**: if your origin requires custom headers (e.g., an `x-api-key`), add them here. They will be sent on every origin request from this behavior.
9. Click **Save changes**.

Your distribution now has two origins: the S3 origin (default) and `api-origin`.

---

### Step 2 — Add the cache behavior for `/api/*`

1. Go to the **Behaviors** tab of your distribution.
2. Click **Create behavior**.
3. **Path pattern**: type `/api/*`.
4. **Origin and origin groups**: select `api-origin`.
5. **Viewer protocol policy**: select `Redirect HTTP to HTTPS`.
6. **Allowed HTTP methods**: select `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE`. API endpoints typically need the full set.
7. **Cache key and origin requests**: choose `Cache policy and origin request policy`.
   - **Cache policy**: select `CachingDisabled` (AWS-managed policy). This sets all TTLs to zero so no API response is cached.
   - **Origin request policy**: select `AllViewerExceptHostHeader` or `AllViewer` depending on whether your origin needs the original `Host` header. For a separate API domain, `AllViewerExceptHostHeader` is usually correct so CloudFront sends its own `Host` matching the origin domain.
8. **Response headers policy**: optionally attach a CORS policy if your API returns CORS headers (or leave blank for now).
9. **Compress objects automatically**: leave **enabled** (most JSON APIs compress well).
10. Click **Save changes**.

---

### Step 3 — Verify behavior order

1. On the **Behaviors** tab, confirm the list shows your `/api/*` behavior above the default `*` behavior.
2. If it is not listed first, use the **Order** column (or drag handles, depending on console version) to move it above the default. In the CloudFront API, order is determined by position in the `CacheBehaviors` list, not by alphabetical sort.

The console always shows the default behavior at the bottom, separated from the additional behaviors. Additional behaviors are evaluated top-to-bottom; the default is always last.

---

### Step 4 — Wait for the distribution to deploy

After saving a new behavior, CloudFront propagates the change to all edge locations. Watch the **Status** field on the distribution list page; it will show `Deploying` and then return to `Enabled`. This typically takes a few minutes. Do not test until status is `Enabled`.

---

### Step 5 — Verify static asset routing

```bash
# Replace d1234abcd.cloudfront.net with your distribution domain
curl -I https://d1234abcd.cloudfront.net/index.html
```

Expect:
- `X-Cache: Hit from cloudfront` (or `Miss from cloudfront` on the first request; subsequent requests should hit).
- No `X-Api-*` headers from your API origin.
- `Server` or `Via` headers consistent with your S3 origin response.

---

### Step 6 — Verify API routing

```bash
curl -I https://d1234abcd.cloudfront.net/api/get
```

If using `httpbin.org` as the origin, this will proxy to `httpbin.org/api/get` (or `httpbin.org/get` if you set an origin path of `/api`). Adjust the path to match an actual endpoint on your origin.

Expect:
- `X-Cache: Miss from cloudfront` on every request (because you set `CachingDisabled`).
- Response headers consistent with your API origin.
- `Age: 0` (or absent) — confirming no caching occurred.

---

### Step 7 — Confirm path isolation

Test a path that should NOT match `/api/*`:

```bash
curl -I https://d1234abcd.cloudfront.net/api-docs/index.html
```

The path `/api-docs/index.html` does not start with `/api/` — it starts with `/api-docs/`. CloudFront will match it against the default behavior and route it to your S3 origin. This is correct; it confirms the pattern `/api/*` is not being over-applied. Verify by checking the `X-Cache` header: it should show hit/miss behavior consistent with S3 caching, not the `Miss` every time you saw for `/api/*`.

---

## Produce the artifact

Below is the target behavior configuration expressed as CloudFormation YAML. This is not the only way to configure behaviors — the console is fine for hands-on learning — but writing it out makes the structure visible and creates a reproducible artifact.

```yaml
# CloudFormation snippet — DistributionConfig fragment only
# Assumes you already have:
#   S3OriginId: "s3-static-origin"
#   ApiOriginId: "api-origin"

DistributionConfig:
  Origins:
    - Id: s3-static-origin
      DomainName: my-assets.s3.amazonaws.com
      S3OriginConfig: {}          # OAC handles auth; leave this empty
      OriginAccessControlId: !Ref MyOAC

    - Id: api-origin
      DomainName: api.example.com
      CustomOriginConfig:
        HTTPSPort: 443
        OriginProtocolPolicy: https-only
        OriginSSLProtocols:
          - TLSv1.2

  # Additional cache behaviors — evaluated top-to-bottom.
  # Default behavior is defined separately below.
  CacheBehaviors:
    - PathPattern: "/api/*"
      TargetOriginId: api-origin
      ViewerProtocolPolicy: redirect-to-https
      AllowedMethods:
        - GET
        - HEAD
        - OPTIONS
        - PUT
        - POST
        - PATCH
        - DELETE
      CachedMethods:
        - GET
        - HEAD
      CachePolicyId: 4135ea2d-6df8-44a3-9df3-4b5a84be39ad  # CachingDisabled (managed)
      OriginRequestPolicyId: b689b0a8-53d0-40ab-baf2-68738e2966ac  # AllViewerExceptHostHeader (managed)
      Compress: true

  DefaultCacheBehavior:
    TargetOriginId: s3-static-origin
    ViewerProtocolPolicy: redirect-to-https
    AllowedMethods:
      - GET
      - HEAD
    CachedMethods:
      - GET
      - HEAD
    CachePolicyId: 658327ea-f89d-4fab-a63d-7e88639e58f6  # CachingOptimized (managed)
    Compress: true
```

> The managed policy IDs listed above are real values from the AWS documentation as of writing, but you should verify them against current AWS docs before using them in production — managed policy IDs are stable but worth confirming.

Fill in this artifact by:

1. Replacing `my-assets.s3.amazonaws.com` with your bucket's regional domain.
2. Replacing `api.example.com` with your API endpoint.
3. Replacing `!Ref MyOAC` with the OAC resource reference from Rung 2.
4. Verifying managed policy IDs in the CloudFront console under **Policies**.

---

## Pitfalls

### 1. Behaviors listed in the wrong order

**Symptom**: API requests are being cached, or static asset requests are hitting the API origin.

**Cause**: The catch-all `*` behavior (or a too-broad pattern) is listed above your specific patterns. CloudFront stops at the first match.

**Fix**: In the console, drag more-specific behaviors above broader ones. In CloudFormation/Terraform, order entries in `CacheBehaviors` from most- to least-specific, with the default behavior separate.

---

### 2. Pattern is not specific enough

**Symptom**: `/api-v2/users` is routing to the API origin when it should go to S3.

**Cause**: The pattern `/api*` (without a slash and `*` anchored) matches anything starting with `/api`, including `/api-v2/`, `/apigateway/`, etc.

**Fix**: Use `/api/*` (with a trailing slash before `*`) to match only paths where the second segment starts after `/api/`. Alternatively, use separate patterns per prefix. Test patterns carefully — CloudFront pattern matching differs subtly from shell globbing.

---

### 3. Using `CachingDisabled` but still seeing cached responses

**Symptom**: API responses show `X-Cache: Hit from cloudfront` even though you applied `CachingDisabled`.

**Cause**: The behavior was saved but the distribution had not finished deploying when you tested, and you were hitting an edge location that still had the old configuration. Alternatively, your origin is returning `Cache-Control: max-age=3600` and you did not override it with `CachingDisabled`.

**Fix**: Wait for the distribution status to return to `Enabled`, then re-test. If the problem persists, confirm that the behavior is using the `CachingDisabled` managed policy and not a custom policy with nonzero TTLs.

---

### 4. Wrong `AllowedMethods` for a POST API

**Symptom**: POST requests to `/api/*` return a 403 or are being dropped.

**Cause**: The behavior was left with the default `GET, HEAD` allowed methods, which causes CloudFront to reject POST requests at the edge before they reach the origin.

**Fix**: Set `AllowedMethods` to `GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE` for any behavior that serves a write-capable API.

---

### 5. `Host` header mismatch at the origin

**Symptom**: The API origin returns 4xx or SNI errors; the origin's access logs show a `Host` header of your CloudFront domain instead of the API domain.

**Cause**: The origin request policy is forwarding the viewer's `Host` header (your CloudFront domain) to the origin, but the origin expects its own hostname for TLS SNI or virtual hosting.

**Fix**: Use `AllViewerExceptHostHeader` as the origin request policy. This forwards all viewer headers except `Host`, so CloudFront sends the origin's own domain as the `Host` header on the upstream request.

---

### 6. Forgetting the origin path vs the behavior path

**Symptom**: Requests to `/api/users` reach the origin as `/api/users` when you wanted them to arrive as `/users`.

**Cause**: The "origin path" field on the origin and the "path pattern" on the behavior serve different purposes and interact. The behavior's path pattern matches the viewer-facing URL. The origin path is a prefix prepended at the origin side. If your origin path is `/api`, then a viewer request to `/api/users` arrives at the origin as `/api/api/users` — the full viewer path appended to the origin path.

**Fix**: If you want to strip the `/api` prefix before forwarding to the origin, set the origin path to empty and configure path rewriting at the origin or use a CloudFront Function (Rung 8). If you want to add a prefix, use the origin path field. Never expect the behavior's path pattern to strip the prefix automatically — it does not.

---

### 7. Deploying a change and testing too early

**Symptom**: Tests give inconsistent results — some edge locations have the new behavior, others have the old one.

**Cause**: CloudFront propagates configuration changes to all edge locations globally, which takes a few minutes. Different requests may hit different edge locations that are at different points in the rollout.

**Fix**: Wait until the distribution status shows `Enabled` before running verification tests. For time-sensitive troubleshooting, add a `--resolve` flag to force `curl` to hit a specific edge IP, but this is advanced diagnostics; for learning, just wait.

---

## Terms used

**Cache behavior** — A configuration unit within a CloudFront distribution that maps a path pattern to a full set of settings: origin, viewer protocol policy, allowed methods, cache policy, TTLs, and more. Every request is matched to exactly one behavior.

**Default cache behavior** — The mandatory catch-all behavior present in every distribution. Its path pattern is `*` and cannot be changed. It handles every request that does not match any additional behavior, and it is always evaluated last.

**Additional cache behavior** — Any non-default behavior you create, identified by a path pattern other than `*`. Evaluated in the order listed, from top to bottom.

**Path pattern** — A glob-style string used to match the viewer request path. Supports `*` (any characters, including `/`) and `?` (any single character). CloudFront stops at the first matching pattern.

**Viewer protocol policy** — The setting that controls what protocols viewers may use to connect to CloudFront. Options: Allow All, Redirect HTTP to HTTPS, HTTPS Only.

**Allowed HTTP methods** — The verbs CloudFront will accept at the edge for a given behavior. Requests using a disallowed method are rejected before reaching the origin.

**Cached HTTP methods** — The subset of allowed methods whose responses CloudFront stores in its cache. GET and HEAD are always eligible; POST and mutation verbs are never cached.

**CachingDisabled** — An AWS-managed cache policy that sets minimum, default, and maximum TTL all to zero, effectively turning caching off for that behavior. Appropriate for API endpoints that must not be cached.

**Origin path** — An optional path prefix appended to the origin domain when CloudFront constructs the upstream request URL. Not to be confused with the behavior's path pattern.

**Origin request policy** — A policy attached to a behavior that controls which headers, query strings, and cookies CloudFront forwards to the origin (beyond what is in the cache key). Covered in depth in Rung 7.

**AllViewerExceptHostHeader** — An AWS-managed origin request policy that forwards all viewer headers to the origin except the `Host` header, allowing CloudFront to send the origin's own hostname for correct SNI and virtual hosting resolution.

---

## Going deeper

You now know how to route traffic to different origins by path pattern and how to apply different configurations per route — this is the structural backbone that all later rungs build on.

**Next immediate study**: Rung 5, "The Cache Key Model." Now that you have routing in place, the critical question becomes: for a given behavior that does cache, what makes two requests count as the same cache entry versus different ones? A URL like `/products?sort=price&color=blue&session=abc123` contains three query parameters — including one that is unique per user and will shred your hit rate to nothing. Rung 5 shows you how to reason about, measure, and control what goes into the cache key, which is the single most important performance lever in CloudFront.
