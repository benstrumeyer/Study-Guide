---
tags: [aws, cloudfront, cdn, networking, dictionary]
---

# AWS CloudFront — CDN: Dictionary

Exhaustive, alphabetically sorted glossary of CloudFront terms of art. Definitions are grounded in the official AWS Developer Guide; for precise numeric limits and pricing always cross-check the [CloudFront quotas page](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/cloudfront-limits.html) and the [pricing page](https://aws.amazon.com/cloudfront/pricing/), as these change over time.

---

## A

**Accept-Encoding**
The HTTP request header that tells a server (or CDN) which compression formats the client supports (e.g., `gzip`, `br`). CloudFront uses this header, together with the cache policy's compression settings, to decide whether to serve a compressed variant; if you enable automatic compression, CloudFront normalises this header so that only `gzip` and `br` values affect the cache key.

**ACM certificate (AWS Certificate Manager certificate)**
A TLS/SSL certificate provisioned or imported via AWS Certificate Manager and associated with a CloudFront distribution. For CloudFront, certificates must be issued in the **us-east-1** region regardless of where your origin lives; CloudFront then distributes the cert to all edge locations automatically.

**Age header**
An HTTP response header added by CloudFront that reports how many seconds the cached object has been sitting in a cache. A value of `0` means the response was freshly fetched from the origin; a growing `Age` value confirms the object is being served from cache. Browsers and downstream proxies use it alongside `Cache-Control: max-age` to determine remaining freshness.

**Alternate domain name**
See *Custom domain (CNAME)*.

**Automatic compression**
A CloudFront feature that compresses objects before delivering them to viewers, without requiring the origin to pre-compress files. When enabled, CloudFront compresses using Gzip or Brotli (preferring Brotli when the viewer supports it) for applicable content types; the compressed object is cached separately from the uncompressed version.

---

## B

**Behaviours (cache behaviours)**
See *Cache behavior*.

**Brotli**
A modern, open-source lossless compression algorithm (Content-Encoding: `br`) that typically achieves 15–25% better compression than Gzip for text assets. CloudFront serves Brotli-compressed responses when the viewer sends `Accept-Encoding: br` and automatic compression is enabled. Brotli support was added to CloudFront after Gzip and requires no configuration beyond enabling compression.

**Bucket policy**
An S3 resource-based JSON policy that controls which principals can call `s3:GetObject` (and other actions) on a bucket or prefix. When you use Origin Access Control (OAC), CloudFront's service principal (`cloudfront.amazonaws.com`) must be granted `s3:GetObject` in the bucket policy for the specific distribution ARN; this replaces the legacy OAI-based bucket policy model.

---

## C

**Cache behavior**
A rule within a CloudFront distribution that maps a URL *path pattern* to a specific origin and a set of processing options (cache policy, origin request policy, viewer/origin protocol policies, edge functions, etc.). Every distribution has exactly one *default cache behavior*; additional cache behaviors are evaluated in order before falling through to the default.

**Cache busting**
A deployment strategy that forces CloudFront (and browsers) to fetch a new copy of a file by changing the file's URL whenever its content changes. The most reliable form is *fingerprinted filenames*. Alternatively, operators submit a *cache invalidation*, but that has cost and latency implications.

**Cache fill**
The process by which CloudFront fetches an object from the origin (or from a regional edge cache) after a *cache miss* and stores it at the edge location so that subsequent requests can be served as *cache hits*. During a cache fill, CloudFront may collapse multiple simultaneous requests for the same object into a single origin fetch (*request collapsing*).

**Cache hit**
A request that CloudFront can satisfy entirely from its cache without contacting the origin. CloudFront returns the cached response and sets the `X-Cache: Hit from cloudfront` response header. A high cache-hit rate reduces origin load and latency.

**Cache hit rate**
The percentage of viewer requests served from cache (cache hits) versus all requests. Reported in CloudFront metrics in CloudWatch. Improving it is a primary operational goal; common levers are increasing TTLs, normalising query strings/headers/cookies in the cache key, and using origin shield.

**Cache key**
The unique identifier CloudFront computes for each cacheable object. By default it includes only the URL path; a *cache policy* can add query string parameters, specific headers, and cookies. A leaner cache key (fewer dimensions) yields a higher cache hit rate; a fatter cache key yields more cache variants but better personalisation.

**Cache miss**
A request for which CloudFront has no valid cached copy. CloudFront forwards the request upstream (to a regional edge cache or directly to the origin), receives the response, caches it (if cacheable), and returns it to the viewer. CloudFront sets `X-Cache: Miss from cloudfront`.

**Cache policy**
A named, reusable CloudFront configuration object that controls three things: (1) which request attributes (query strings, headers, cookies) are included in the cache key; (2) the default, minimum, and maximum TTL values; and (3) whether CloudFront normalises `Accept-Encoding` for compression. Cache policies replace the legacy *forwarded values* model. AWS provides several *managed cache policies* (e.g., `CachingOptimized`, `CachingDisabled`).

**Cache-Control**
A standard HTTP header used by both origins and CloudFront to express caching directives. Key directives include `max-age` (freshness for browsers), `s-maxage` (freshness for shared caches like CloudFront), `no-cache` (must revalidate before serving), and `no-store` (do not cache). CloudFront respects these directives within the bounds set by the cache policy's min/max TTL.

**CloudFront Functions**
A lightweight JavaScript (ECMAScript 5.1+) serverless compute environment that runs at every CloudFront edge location. Functions execute in sub-millisecond time and can be triggered only at the *viewer request* and *viewer response* events. They are ideal for simple transformations: URL rewrites, header manipulation, cache key normalisation, simple auth token validation. They have tighter resource limits than Lambda@Edge and cannot make outbound network calls. Check current docs for exact memory and execution-time quotas.

**Cookie forwarding**
A legacy configuration (predating cache policies) that instructs CloudFront whether to forward cookies to the origin: none, all, or a whitelist. Forwarded cookies are also optionally included in the cache key. The modern replacement is a *cache policy* (for cache key) plus an *origin request policy* (for forwarding to origin).

**Custom domain (CNAME)**
A user-owned domain name (e.g., `cdn.example.com`) configured as an *alternate domain name* on a CloudFront distribution. Requires a matching *ACM certificate* (or imported cert) and a DNS CNAME record pointing to the distribution's `*.cloudfront.net` hostname. Sometimes called an "alternate domain" in the console.

**Custom origin**
Any HTTP/HTTPS endpoint that is not an Amazon S3 bucket, including EC2 instances, Elastic Load Balancers, API Gateway, on-premises servers, or any public HTTP server. CloudFront communicates with custom origins using the *origin protocol policy* and optionally validates the origin's TLS certificate.

---

## D

**Data transfer out**
The billable CloudFront cost dimension for bytes delivered from edge locations to viewers (internet egress). Data transfer *from origins to CloudFront edge locations* is also billed but at a lower rate; data transfer *within AWS* between an origin and CloudFront is free when the origin is in the same region. Check the current pricing page for per-region rates.

**Default cache behavior**
The catch-all cache behavior that matches any request path not matched by a more specific *path pattern* in another cache behavior. Every distribution must have exactly one; it is typically used for your main application and configured with broadly applicable settings.

**Default TTL**
The number of seconds CloudFront caches an object when the origin response includes neither a `Cache-Control` header nor an `Expires` header. Configured in the cache policy. If the origin *does* send caching headers, those values take effect (subject to minimum and maximum TTL). The AWS default is 86,400 seconds (1 day) but can be set to 0.

**Distribution**
The top-level CloudFront resource that represents a deployment of the CDN. A distribution specifies one or more origins, cache behaviors, an optional custom domain, a TLS certificate, geo-restrictions, logging settings, and more. Each distribution is assigned a unique `*.cloudfront.net` domain. There are two historical distribution types (web and RTMP); RTMP was deprecated and the web type is now simply called "distribution."

---

## E

**Edge location**
A physical data center in CloudFront's global network where content is cached and served to viewers. Edge locations are the outermost tier—closest to end users—in CloudFront's three-tier cache hierarchy (edge location → regional edge cache → origin). AWS does not publish a live count, but there are hundreds of edge locations across dozens of countries; check the [AWS global infrastructure page](https://aws.amazon.com/cloudfront/features/) for the current list.

---

## F

**Fingerprinted filename**
A *cache-busting* technique where a hash or version string is embedded in the file name at build time (e.g., `app.a3f92c.js`). Because the URL changes with every content change, CloudFront (and browsers) treat it as a brand-new object, eliminating the need for invalidations. This is the preferred approach for static assets in modern web tooling.

**Forwarded values (legacy)**
The pre-cache-policy mechanism for telling CloudFront which query strings, cookies, and headers to forward to the origin and include in the cache key. AWS recommends migrating to *cache policies* and *origin request policies* instead; the two systems cannot be mixed on the same cache behavior.

---

## G

**Geo-restriction**
A CloudFront feature (also called *geographic restrictions* or *geo-blocking*) that allows you to whitelist or blacklist specific countries, preventing CloudFront from serving content to viewers in those locations. CloudFront uses IP-to-country geolocation and returns an HTTP 403 to blocked viewers.

**Gzip**
A widely supported lossless compression algorithm (Content-Encoding: `gzip`) that CloudFront applies automatically to compressible content types when *automatic compression* is enabled. Gzip has been supported by CloudFront longer than Brotli and is supported by essentially all HTTP clients.

---

## H

**Header forwarding**
The practice of passing specific HTTP request headers from the viewer to the origin. With a *cache policy*, headers can be included in the cache key; with an *origin request policy*, headers are forwarded without necessarily affecting the cache key. Forwarding many headers increases cache fragmentation and reduces the hit rate.

---

## I

**Invalidation**
An API call that tells CloudFront to remove one or more cached objects from all edge locations before their TTL expires. Invalidations propagate globally and typically complete within a few minutes. AWS charges for invalidations beyond a free monthly tier (check current docs for limits). Use invalidation sparingly; prefer *cache busting* via fingerprinted filenames for routine deployments.

---

## L

**Lambda@Edge**
AWS Lambda functions that run at CloudFront edge locations (specifically at *regional edge cache* nodes, not at every edge location). Triggered by all four CloudFront events: viewer request, viewer response, origin request, and origin response. Lambda@Edge supports Node.js and Python, can make network calls, access the filesystem, and handle larger payloads than CloudFront Functions—but has higher latency overhead and more complex deployment (functions must be deployed in us-east-1 and replicated by AWS). Check current docs for memory and execution-time limits per event type.

---

## M

**Managed cache policy**
An AWS-maintained cache policy that covers common use cases without requiring custom configuration. Examples include `CachingOptimized` (long TTL, no query strings or cookies in cache key—ideal for S3 static assets) and `CachingDisabled` (TTL of 0, for dynamic content that should never be cached). AWS updates these policies over time; you cannot edit them, but you can reference them by ID.

**Managed origin request policy**
An AWS-maintained origin request policy for common forwarding patterns. For example, `AllViewer` forwards all viewer headers, cookies, and query strings; `CORS-S3Origin` adds the `Origin` header needed for CORS with S3. Like managed cache policies, these are referenced by ID.

**Managed response headers policy**
An AWS-maintained response headers policy that adds standard security headers (e.g., `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`) to viewer responses. The `SecurityHeadersPolicy` is the most commonly used. These can be applied to any cache behavior without custom configuration.

**Maximum TTL**
The upper bound on how long CloudFront caches an object, even if the origin sends a longer `Cache-Control: max-age` or `s-maxage`. Configured in the cache policy. Prevents stale content from persisting at the edge longer than your SLA allows.

**Minimum TTL**
The lower bound on caching time. If an origin sends `Cache-Control: no-cache` or `max-age=0`, CloudFront still caches the object for at least the minimum TTL. Setting this above 0 prevents the origin from forcing CloudFront to revalidate every request. Normally left at 0 for dynamic content.

---

## O

**Origin**
The authoritative source of content for a CloudFront distribution. Common origin types are Amazon S3 buckets and *custom origins* (HTTP/S endpoints). Each distribution can have multiple origins; a *cache behavior* maps a path pattern to exactly one origin (or *origin group*).

**Origin Access Control (OAC)**
The current recommended mechanism for restricting direct public access to an S3 origin so that only CloudFront can fetch content. OAC uses AWS SigV4 request signing and IAM-based authorization, supports all S3 regions (including future ones), supports SSE-KMS–encrypted buckets, and supports all HTTP methods including POST. It supersedes the legacy *Origin Access Identity (OAI)*. You grant CloudFront access via the *bucket policy*.

**Origin Access Identity (OAI)**
A legacy CloudFront special IAM principal used to restrict S3 bucket access to CloudFront. OAI is still functional but AWS recommends migrating to *OAC*. OAI does not support SSE-KMS, does not support some AWS regions launched after December 2022, and does not support granular IAM conditions.

**Origin failover**
The automatic behavior of an *origin group* where CloudFront retries the request against a secondary origin when the primary returns a configured HTTP error status code (e.g., 500, 502, 503, 504). Enables active-passive high availability without manual intervention.

**Origin group**
A CloudFront configuration object containing a primary origin and one secondary origin, plus a list of HTTP status codes that trigger failover. A cache behavior can point to an origin group instead of a single origin.

**Origin protocol policy**
The setting that controls which protocol (HTTP, HTTPS, or match viewer) CloudFront uses when communicating with a *custom origin*. Separate from the *viewer protocol policy*, which controls the viewer-to-edge protocol.

**Origin request**
The second of the four CloudFront event types. Fired only when there is a cache miss and CloudFront is about to forward the request to the origin. An *origin request policy* or a Lambda@Edge / CloudFront Functions association at this event can modify the request before it reaches the origin. Notably, the viewer's IP and certain viewer-specific headers are not automatically included unless explicitly forwarded.

**Origin request policy**
A named configuration object that controls which request attributes (headers, cookies, query strings) CloudFront *forwards to the origin* without necessarily including them in the *cache key*. This separation allows personalisation data (e.g., `Accept-Language`, `Authorization`) to reach the origin without fragmenting the cache.

**Origin response**
The third CloudFront event type. Fired after CloudFront receives the origin's response but before it is stored in the cache. Lambda@Edge functions at this event can modify response headers or body before caching, for example to add `Cache-Control` headers that the origin omitted.

**Origin Shield**
An optional additional caching layer between CloudFront regional edge caches and the origin. Acts as a centralised cache to increase cache hit rates and reduce the number of origin fetches. Particularly useful for origins that are expensive to hit or have rate limits. Origin Shield is an additional-cost feature; check current pricing.

---

## P

**Path pattern**
A glob-like string (e.g., `/images/*`, `/api/*`, `*.jpg`) used to match viewer request URLs to a specific *cache behavior*. CloudFront evaluates path patterns in order, stopping at the first match; the *default cache behavior* (`*`) always matches last.

**Point of presence (POP)**
AWS's marketing term for a physical site in the CloudFront network. Some AWS documentation uses POP and *edge location* interchangeably; in the detailed architecture, a POP may contain both edge caches (serving viewers) and the network infrastructure connecting to *regional edge caches*.

**Price class**
A distribution setting that lets you limit which edge locations CloudFront uses, trading global reach for reduced cost. For example, `Price Class 100` uses only North America and Europe; `Price Class All` uses all available POPs. Viewers outside the selected regions are served from the nearest included edge location.

---

## Q

**Query string forwarding**
Configuring CloudFront to pass URL query string parameters (e.g., `?size=large&color=red`) to the origin. In a *cache policy*, specified query strings are also included in the *cache key*, producing separate cache entries per parameter combination. In an *origin request policy*, query strings reach the origin without affecting the cache key.

---

## R

**Real-time logs**
A CloudFront logging feature that delivers request log records to an Amazon Kinesis Data Stream within seconds of the request. You choose a sampling rate (1–100%), the fields to include, and the stream. Real-time logs enable operational dashboards, fraud detection, and live analytics. Contrast with *standard logs*, which are batched and delivered to S3 with a delay of several minutes.

**Regional edge cache**
A mid-tier cache layer between CloudFront *edge locations* and the origin. Regional edge caches are larger than edge locations and serve as a shared cache for a geographic region. When an edge location has a cache miss, it checks the regional edge cache before going to the origin. This reduces origin load and improves cache hit rates for less-frequently accessed content. Lambda@Edge functions run here, not at the outermost edge locations.

**Request collapsing**
An implicit CloudFront behaviour where multiple simultaneous cache-miss requests for the same object are collapsed into a single upstream fetch. Only one origin request is issued; the response is then fanned out to all waiting viewers. Reduces origin thundering-herd on popular content.

**Response headers policy**
A named configuration object that specifies HTTP response headers CloudFront adds or removes before sending the response to the viewer. Use cases include adding security headers (HSTS, CSP, X-Frame-Options), CORS headers, or custom headers. AWS provides *managed response headers policies* for common security postures.

---

## S

**S3 origin**
An Amazon S3 bucket used as a CloudFront origin. Can be configured as a *website endpoint* (HTTP only, supports index documents and redirects) or a *REST API endpoint* (HTTPS, required for OAC/OAI). For private content, use *OAC* and a *bucket policy* that grants access only to CloudFront.

**Signed cookie**
A mechanism for restricting access to multiple CloudFront URLs using a set of `CloudFront-*` cookies (Policy, Signature, Key-Pair-Id) rather than embedding credentials in each URL. Ideal for authenticated areas of a site where the URL structure shouldn't change. Supports both canned and custom policies.

**Signed URL**
A time-limited, cryptographically signed URL that grants access to a single CloudFront-protected object. The signature is computed using the private key of a *trusted key group* (recommended) or a legacy CloudFront key pair. Useful for file downloads, media streaming, or any scenario requiring per-resource access control. Supports *canned policy* (simple expiry) and *custom policy* (IP restriction, not-before date, path wildcards).

**SNI (Server Name Indication)**
A TLS extension that allows multiple HTTPS domains to share a single IP address by including the requested hostname in the TLS handshake. CloudFront uses SNI by default (at no extra cost); a dedicated IP option is also available for legacy clients that don't support SNI, at additional cost. Check current pricing for dedicated IP SSL.

**s-maxage**
A `Cache-Control` directive that sets the freshness lifetime specifically for *shared caches* (like CloudFront), overriding `max-age` for CDN purposes while allowing `max-age` to remain shorter for browsers. Example: `Cache-Control: max-age=60, s-maxage=86400` means browsers cache for 1 minute but CloudFront caches for 1 day.

**Standard logs (access logs)**
CloudFront's traditional logging mode, which delivers tab-delimited log files to an S3 bucket. Log records are batched and typically delivered within several minutes of the requests. Fields include timestamp, edge location, bytes sent, request URI, status code, referrer, user agent, query string, X-Forwarded-For, and more. Also called "access logs" or "standard logging v2" in recent documentation. Contrast with *real-time logs*.

---

## T

**TTL (Time to Live)**
The duration for which CloudFront considers a cached object fresh and serves it without contacting the origin. TTL is derived from origin `Cache-Control`/`Expires` headers, subject to the cache policy's *minimum TTL*, *maximum TTL*, and *default TTL* boundaries. After TTL expiry, CloudFront revalidates with the origin (using `If-Modified-Since` / `If-None-Match` conditional requests) before re-caching.

**Trusted key group**
The recommended CloudFront signer configuration for *signed URLs* and *signed cookies*. A key group contains one or more public keys you upload to CloudFront; you sign URLs/cookies with the corresponding private key (which never leaves your control). Key groups replace the older CloudFront key pair model, which required root AWS account credentials.

---

## V

**Viewer**
Any HTTP client—browser, mobile app, IoT device, curl—that sends requests to a CloudFront distribution. CloudFront's four event types (viewer request, origin request, origin response, viewer response) are named from the viewer's perspective.

**Viewer protocol policy**
The setting that controls which protocols viewers may use to access a cache behavior: `HTTP and HTTPS`, `Redirect HTTP to HTTPS`, or `HTTPS Only`. Setting this to `Redirect HTTP to HTTPS` or `HTTPS Only` is a security best practice. Separate from the *origin protocol policy* that controls CloudFront-to-origin communication.

**Viewer request**
The first of the four CloudFront event types. Fired on every viewer request, before CloudFront checks its cache. Edge functions (CloudFront Functions or Lambda@Edge) at this event can inspect or modify the request—normalize URLs, check authentication tokens, set cache-key headers—before the cache lookup occurs.

**Viewer response**
The last of the four CloudFront event types. Fired after CloudFront has the response ready to send (from cache or from origin), before it is delivered to the viewer. Edge functions here can add, modify, or remove response headers. Note: viewer response Lambda@Edge functions run on every request and cannot modify the response body (only headers).

**VPC origin**
A CloudFront feature (introduced 2024) that allows distributions to forward requests to origins inside a private Amazon VPC—such as an internal ALB or EC2 instance—without those resources being publicly accessible on the internet. Eliminates the need for public-facing load balancers for CloudFront-fronted private services.

---

## W

**WAF (Web Application Firewall) integration**
CloudFront can be associated with AWS WAF Web ACLs to inspect and filter viewer requests at the edge before they reach the origin. WAF rules can block SQL injection, XSS, rate-limit IPs, enforce geo-restrictions beyond CloudFront's built-in geo-blocking, and more. WAF is priced separately from CloudFront.

**Wildcard invalidation**
A cache invalidation request that uses a `*` wildcard to invalidate multiple paths at once (e.g., `/images/*` invalidates all objects under `/images/`). A single invalidation request can include multiple paths and wildcards. AWS charges per invalidation request path (with a monthly free tier); wildcards count as one path regardless of how many objects they match. Check current docs for exact free-tier and per-path pricing.

---

## X

**X-Cache header**
A response header added by CloudFront to every response, indicating how the request was served. Common values:
- `Hit from cloudfront` — served from the CloudFront edge cache.
- `Miss from cloudfront` — not in cache; fetched from origin or regional edge cache.
- `RefreshHit from cloudfront` — was in cache but TTL had expired; CloudFront revalidated with origin and the object was unchanged (304).
- `Error from cloudfront` — origin returned an error.

This header is a primary diagnostic tool for cache behaviour and is visible in browser developer tools.

---

*Last updated: June 2026. Always verify limits, pricing, and feature availability against the current [Amazon CloudFront Developer Guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html).*
