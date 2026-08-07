# AWS CloudFront — CDN: The Complete Mini-Course

CloudFront is AWS's content delivery network (CDN): a global layer of caches that sits between your viewers and your origin servers. It exists to buy you two things — lower latency (viewers get responses from a nearby cache instead of a distant server) and origin offload (your real server sees a fraction of the traffic). Everything else in CloudFront — TTLs, cache keys, edge compute, signed access, observability — is an elaboration on that one idea.

By the end of this lesson you will be able to: stand up a distribution in front of a locked-down S3 origin; read the diagnostic headers that tell you what CloudFront just did; route different URL paths to different backends with different caching rules; reason precisely about what makes two requests share a cached response versus not; control freshness and deployment without ever needing an emergency cache flush; use the modern three-policy architecture to decouple "what's cached" from "what the origin sees"; choose correctly between two very different edge-compute tools; gate private content behind cryptographically signed access; and finally, operate a production distribution — diagnosing hit-rate collapses, controlling cost, and defending architecture decisions.

**How to use this lesson**: it's built as ten levels, each harder than the last and each building on the vocabulary of the ones before. Read it top to bottom the first time. After that, use it as a reference — jump to the level that matches whatever you're debugging, and use the glossary at the end for quick term lookups. Ask me to quiz you, argue with any decision here, or go deeper on any single mechanism — that's what the rest of this chat is for.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain what a CDN buys you; know the viewer → edge → origin flow; read `X-Cache` |
| 2 | Beginner | Name origin types; lock an S3 origin down with Origin Access Control (OAC) |
| 3 | Novice | Trace the four-phase request lifecycle; understand regional edge caches; read `Age` |
| 4 | Novice | Configure ordered cache behaviors that route different paths to different origins |
| 5 | Intermediate | Reason precisely about the cache key and why cardinality destroys hit rate |
| 6 | Intermediate | Control TTLs and freshness; prefer fingerprinted filenames over invalidation |
| 7 | Advanced | Use the modern policy trio — cache policy, origin request policy, response headers policy |
| 8 | Advanced | Choose between CloudFront Functions and Lambda@Edge; use the four trigger points |
| 9 | Expert | Gate private content with signed URLs/cookies; configure HTTPS and compression correctly |
| 10 | Master | Instrument, diagnose, and cost-optimize a whole production distribution |

---

## Level 1 — What a CDN Is and the Distribution

**Capability:** You can explain what a CDN buys you and draw the mental model: viewer → edge location → origin.

**Concepts in this level's cluster:** edge locations and points of presence (POPs); the global edge network; what caching at the edge buys you (latency + origin offload); the CloudFront distribution as the top-level resource; the assigned `*.cloudfront.net` domain; the viewer → edge → origin mental model.

### Teaching

Picture a library with a single branch in Oregon. A reader in London wants a book; the librarian ships a copy across the Atlantic — slow. A reader in Tokyo wants the same book — another long trip. Now imagine 750+ local branches worldwide, each pre-positioned with popular titles. London pulls from a London shelf; Oregon is contacted only when a local branch doesn't have the book yet. That's a CDN, and each local branch is an **edge location** (also called a **point of presence**, or POP). Your real server or S3 bucket is the **origin** — the authoritative source of truth. The **viewer** is whoever's asking: a browser, an app, curl.

The **distribution** is CloudFront's top-level resource — the thing you actually create and configure. It specifies which origin(s) back it, the caching rules, and it gets assigned a stable domain like `d1abc2defghi34.cloudfront.net`. Anycast DNS automatically routes each viewer to the edge location that can serve them fastest; the viewer never knows or cares which physical location answered.

The first time anyone anywhere asks for an object, the nearest edge doesn't have it — a **cache miss** — so the edge asks the origin, gets the response, stores a copy, and serves it. The next viewer routed to that same edge asking for the same object gets the stored copy in milliseconds — a **cache hit**. The origin is never touched again for that object (until the copy expires). This buys you two concrete things: dramatically lower latency for the viewer, and origin offload — if 10,000 people in London want the same image, your origin sees exactly one request, not 10,000.

Your real-time proof that this is happening is the `X-Cache` response header CloudFront stamps on every response: `Miss from cloudfront` means the edge had nothing cached and went to the origin; `Hit from cloudfront` means it served straight from its local cache. You'll also see an `Age` header on hits — seconds since the object was fetched and stored — which climbs in real time and confirms you're looking at a cached response, not a fresh fetch. Caches are strictly per-edge-location: a hit in your test from Virginia tells you nothing about whether Sydney's edge has ever seen the request. Edges warm up lazily, one region's real traffic at a time — CloudFront does not pre-warm every edge for every URL.

**Prove it:** Create a distribution in front of a public origin (an S3 static site or any HTTP server), hit the `*.cloudfront.net` URL from two geographies, and observe the `X-Cache` header flip from `Miss from cloudfront` to `Hit from cloudfront` on the second request.

---

## Level 2 — Origins and Securing S3 with OAC

**Capability:** You can name the origin types and lock an S3 bucket down so it's reachable only through CloudFront.

**Concepts in this level's cluster:** origin types (S3 bucket/REST origin vs. S3 website endpoint vs. custom/HTTP origin vs. ALB); the origin as source of truth; locking the origin behind CloudFront; Origin Access Control (OAC, current) vs. legacy Origin Access Identity (OAI); the bucket policy grant that makes OAC work.

### Teaching

In Level 1 your origin was public — which means anyone who discovers the direct S3 URL bypasses CloudFront entirely: no caching, no future security headers, no signed-URL gate, no WAF. The CDN becomes optional rather than mandatory. Think of it as a warehouse with a loading dock (CloudFront) and an unlocked side door (the public S3 URL): customers use the dock, but anyone with a map can walk in the side door.

There are four origin shapes to know. The **S3 bucket / REST API endpoint** (`bucket.s3.region.amazonaws.com`) is the default, supports HTTPS, and is the only S3 variant that supports OAC. The **S3 static website endpoint** (`bucket.s3-website-region.amazonaws.com`) gives you automatic index-document and error-page resolution that the REST endpoint lacks, but the tradeoff is severe: it does **not** support HTTPS and does **not** support OAC — only obscurity protects it. The **custom/HTTP origin** is anything else speaking HTTP(S): an ALB, EC2, on-prem server, third-party API — locked down by different means (IP allowlisting, custom headers, WAF), not covered by OAC. A few other AWS services (Lambda Function URLs, MediaStore, MediaPackage) also support OAC using the same mechanism.

**Origin Access Control (OAC)** is the current, AWS-recommended mechanism to lock an S3 REST-endpoint origin down so only CloudFront can read it. Mechanically: when OAC is enabled, CloudFront signs every request it makes to S3 using AWS Signature Version 4 (SigV4), using its own service credentials (the `cloudfront.amazonaws.com` service principal) — not your IAM user. You then write a bucket policy granting that service principal `s3:GetObject`, scoped with an `AWS:SourceArn` condition equal to your specific distribution's ARN. Without that condition, *any* CloudFront distribution in *any* AWS account could read your bucket — the condition is what pins the grant to only yours. Any request lacking a valid CloudFront signature — a browser hitting the bucket directly, a curl call — has no matching allow statement and gets 403.

OAC supersedes the legacy **Origin Access Identity (OAI)**, a virtual IAM-like principal from the old model. OAI is still functional on existing distributions but is deprecated for new work because it lacks SigV4 support, doesn't work in AWS regions launched after roughly late 2022, doesn't support SSE-KMS encrypted buckets, and can't be used with Lambda Function URLs/MediaStore/MediaPackage. Note: OAC requires the bucket's S3 Object Ownership set to **Bucket owner enforced** (the default for new buckets).

The final belt-and-suspenders step is S3's **Block Public Access** setting — four sub-controls that, when all enabled, prevent *any* policy or ACL from granting public access even if one accidentally exists. Since OAC grants access to a service principal (not `*`), it keeps working fine with Block Public Access fully on.

**Prove it:** Convert a public bucket to a private bucket fronted by OAC — block all public access, attach the generated bucket policy, and confirm the `*.cloudfront.net` URL still serves content while the direct S3 URL now returns 403.

---

## Level 3 — The Request Flow and Reading X-Cache

**Capability:** You can trace the full four-phase request lifecycle and diagnose behavior from `X-Cache` and `Age`.

**Concepts in this level's cluster:** the four-phase lifecycle (viewer request → origin request → origin response → viewer response); regional edge caches (RECs) between edge locations and origin; cache hit vs. miss vs. fill; `X-Cache` and `Age` headers in depth; a miss at the edge that's still a hit at the REC.

### Teaching

Extend the library analogy: behind your neighborhood corner store (the **edge location/POP**) sits a mid-size **regional edge cache (REC)** serving several neighborhoods with a much bigger stock, and behind that is the origin — the distribution center, the source of truth. Roughly 15 RECs exist globally versus 750+ edge POPs. When the corner store doesn't have something, it checks the regional warehouse before calling the distribution center. This matters concretely: a `Miss from cloudfront` at your local edge does **not** necessarily mean your origin was hit — it may have resolved at the REC, which is invisible in the `X-Cache` header but shows up as noticeably lower latency than a true cross-continent origin fetch. If you need to tell REC hits from true origin fetches, you need real-time logs (Level 10), not the response header alone.

There's an optional third tier: **Origin Shield**, an opt-in, separately-priced caching layer you place in a chosen region between all RECs and your origin. It concentrates miss traffic from every REC into one point, hardening the origin against traffic spikes — it's about origin protection, not viewer latency.

Every request passes through four named phases, and this is the map every later mechanism (policies, edge compute) hooks into:

1. **Viewer Request** — the edge receives the request and evaluates the cache key to check for a valid cached copy. Always executes.
2. **Origin Request** — only on a miss. CloudFront prepares and sends a request upstream; this can differ from the viewer's original request (headers stripped/added, query strings normalized).
3. **Origin Response** — only on a miss. CloudFront inspects the origin's caching directives, decides what/how long to cache, and can modify the response before caching it — which means changes here affect every future viewer who gets a hit, not just this one.
4. **Viewer Response** — always executes. The final response, including `X-Cache` and `Age`, goes back to the viewer.

`X-Cache` values, precisely: `Hit from cloudfront` (edge had a fresh copy, phases 2–3 skipped); `Miss from cloudfront` (edge had nothing, phases 2–3 ran, possibly resolved at REC); `RefreshHit from cloudfront` (edge had a *stale* copy, sent a conditional request with `If-None-Match`/`If-Modified-Since`, origin replied 304 Not Modified, so the stored body was served with a refreshed TTL — this is not an error, it's a cheaper-than-full-fetch revalidation); `Error from cloudfront` (origin/CloudFront error).

`Age` is a standard header (seconds since the object was fetched from origin) — `Age: 0` on a fresh hit, growing on repeats. Critically, `Date` reflects when the origin originally generated the response and does **not** update on hits — only `Age` tells you freshness in real time. A common trap: forcing a fresh cache key with a query-string cache-buster only works as a diagnostic if that query string isn't itself part of the cache key (see Level 5) — otherwise every request looks unique and you'll never see a hit.

**Prove it:** Trace a single object through the flow: force a cold cache, capture the first (`Miss from cloudfront`) and second (`Hit from cloudfront`) responses, then document where in the flow the object was served from and how `Age` increments between requests.

---

## Level 4 — Cache Behaviors and Path Routing

**Capability:** You can configure ordered cache behaviors so one distribution fans out to multiple origins by path.

**Concepts in this level's cluster:** default cache behavior vs. additional behaviors; path-pattern matching and precedence ordering; routing different paths to different origins; per-behavior settings (allowed methods, viewer protocol policy, caching vs. pass-through); one distribution fanning out to multiple origins.

### Teaching

Picture a hotel concierge with a rulebook, checked top to bottom for every guest; the first matching rule wins and sends the guest down a specific hallway with its own rules. That's a **cache behavior**: an ordered rule matching a URL path pattern (like `/api/*` or `/images/*`) that governs everything about how that traffic is handled — which origin it hits, which HTTP methods are allowed, what protocol is enforced, how (or whether) it's cached. Every distribution has exactly one mandatory **default cache behavior**, hardcoded to the catch-all pattern `*`, which always sits last and handles anything nothing else matched.

CloudFront evaluates additional behaviors in the order you defined them — **not** automatically most-specific-first. This is your responsibility: if you put `*` above `/api/*`, the API pattern is never reached because everything already matched the catch-all. Pattern syntax uses only `*` (matches any characters, including `/`) and `?` (matches exactly one character); no regex. A pattern like `/api/*` matches `/api/users` and `/api/v2/orders`, and — importantly — a loosely written pattern like `/api*` (no trailing slash) would also wrongly catch `/api-docs/`. Precision in patterns matters.

Each behavior independently controls: which origin (or **origin group**, covered later) it routes to; the **viewer protocol policy** (Allow All / Redirect HTTP to HTTPS / HTTPS Only); **allowed HTTP methods** (three tiers: `GET,HEAD`; `GET,HEAD,OPTIONS`; or the full CRUD set including `PUT,POST,PATCH,DELETE` — needed for write-capable APIs, since a behavior left at the default `GET,HEAD` will reject POSTs at the edge before they ever reach the origin); **cached HTTP methods** (a subset of allowed methods CloudFront will actually store — GET/HEAD are always eligible, mutating verbs never are); the cache policy (Level 5); the origin request policy (Level 7); the response headers policy (Level 7); TTL settings; automatic compression; and edge-function associations (Level 8).

This is how one hostname serves both a React SPA's static assets (aggressively cached from S3) and a live API (`CachingDisabled`, full HTTP methods, routed to an ALB) — without separate domains. A subtlety worth internalizing: the origin's "origin path" prefix (prepended at the origin side) and the behavior's "path pattern" (matched on the viewer-facing URL) are two different knobs that interact — a behavior path of `/api/*` with an origin path of `/api` means a request for `/api/users` arrives at the origin as `/api/api/users`, not `/users`. The default behavior deserves real thought since it's usually your highest-traffic path (all static assets, `robots.txt`, favicon, anything you forgot to add a rule for) — give it the right origin, a sensible cache policy, compression enabled, and `Redirect HTTP to HTTPS`.

**Prove it:** Add a second origin and a second cache behavior so `/api/*` routes to a dynamic origin (uncached or short-TTL) while everything else serves cached static assets from S3 — verify each path lands on the intended origin.

---

## Level 5 — The Cache Key Model

**Capability:** You can explain exactly what a cache key is and why high-cardinality elements destroy hit rate.

**Concepts in this level's cluster:** what the cache key is and why it determines hit rate; the components that can join the key (path plus selected headers, cookies, query strings); how high-cardinality elements shatter the cache; the boundary between "in the cache key" and "merely forwarded to origin"; normalization.

### Teaching

The **cache key** is CloudFront's lookup fingerprint for a stored response. By default it contains only two things: the distribution's hostname and the URL path — nothing else. Two requests producing the same key get the same cached response; two requests differing in even one key component are treated as entirely separate objects, each needing its own cached copy.

This is the single most important CloudFront performance concept, so hold the library analogy from earlier at a new angle: imagine that same library decided to stock a separate copy of *Moby Dick* for every combination of reader's name, time of day, and preferred chair. Now "Moby Dick" isn't one entry — it's millions, virtually none of which get reused, and every new patron triggers a fresh trip to the publisher. That's **cache fragmentation**, and it's exactly what happens when you add a high-**cardinality** attribute (cardinality = the number of distinct values something can take) to the cache key. A `theme=dark/light` query string has cardinality 2 — safe, both values populate fast and reuse constantly. A `sessionId` or a millisecond timestamp has effectively infinite cardinality — every single request becomes a unique key, meaning every request is a Miss, meaning you've built the world's most expensive pass-through. The math: if the key can take N distinct values, you need N requests before *any* can be a hit.

You extend the default key via a **cache policy**, which lets you add three categories — query strings, headers, cookies — each configured as `none` (never include), `whitelist` (only named items), `allExcept` (everything except named items), or `all` (entire category). "Set it to `all` just to be safe" is the classic trap: `all` captures every tracking parameter, UTM tag, and A/B token as its own cache dimension, silently collapsing hit rate. The fix is auditing which query strings genuinely change the origin's response and whitelisting only those.

The architectural insight that resolves the apparent tension between "the origin needs this data" and "the cache key must stay narrow": **what's in the cache key is not the same as what's forwarded to the origin.** Anything in the cache key is automatically forwarded (the origin must be able to see what it's being asked to differentiate on), but the **origin request policy** (Level 7) can forward *additional* data — headers, cookies, query strings — to the origin without ever touching the cache key. This lets an `Authorization` header reach your API for its own auth logic while never fragmenting the cache. Before 2020 this separation didn't exist — the legacy **forwarded-values** model conflated forwarding with keying, so passing session data to an origin necessarily meant a per-session cache key (i.e., no caching).

Normalization matters at the margins: CloudFront sorts included query-string parameters alphabetically before computing the key, so `?b=2&a=1` and `?a=1&b=2` correctly collide into one entry — but be aware your origin still sees whatever order actually arrived unless you normalize there too. Query-string *names and values* remain case-sensitive (`?Color=red` ≠ `?color=red`), which can accidentally split what should be one entry. Headers and cookies are never normalized beyond whether you included them — raw `User-Agent` has near-infinite cardinality and should never go in the key directly; use CloudFront's own low-cardinality signals like `CloudFront-Is-Mobile-Viewer` (boolean) instead.

**Prove it:** Deliberately tank a cache hit rate by adding a high-cardinality query string to the cache key, observe the all-Miss behavior, then strip it back out and prove the hit rate recovers — articulating in writing why each included element multiplies cache entries.

---

## Level 6 — TTLs, Invalidation, and Freshness

**Capability:** You can reason through the TTL precedence rule and prefer fingerprinting over invalidation-as-workflow.

**Concepts in this level's cluster:** Min/Default/Max TTL and their interaction with origin `Cache-Control: max-age`/`s-maxage`; the precedence rule; cache-busting via fingerprinted filenames as the preferred strategy; invalidations (single-path vs. wildcard) and their cost/free-tier mechanics; invalidation as escape hatch, not workflow.

### Teaching

Two voices negotiate how long CloudFront caches an object: what *you* configured on the distribution (three TTL knobs) and what the *origin* said via `Cache-Control`. **Minimum TTL** is a floor — CloudFront caches for at least this long no matter what the origin says, even overriding an explicit `no-cache`. **Maximum TTL** is a ceiling — CloudFront won't cache longer than this even if the origin asks for a year. **Default TTL** fills in only when the origin sends *no* caching header at all. Stated precisely: given an origin `max-age=X` (or `s-maxage=X`), `effective_ttl = clamp(X, Min, Max)`; with no header at all, `effective_ttl = clamp(Default, Min, Max)`. The AWS-managed `CachingOptimized` policy ships (subject to change — verify current docs) with Default TTL 86,400s (1 day), Max TTL 31,536,000s (1 year), Min TTL 1s — sensible for static assets, almost certainly wrong for dynamic content.

`s-maxage` specifically targets *shared* caches like CloudFront and takes precedence over `max-age` there; browsers ignore `s-maxage` and use `max-age`. This lets you write `Cache-Control: max-age=0, s-maxage=86400` — browsers always re-check with CloudFront, but CloudFront itself caches a day, meaning most of that "always re-check" traffic never leaves the edge. This is the right pattern for HTML shells that reference hashed assets.

That leads to the central freshness decision: **invalidation on deploy** versus **fingerprinted filenames**. Invalidation — telling CloudFront to flush specific paths from every edge — works, but it's a race: propagation typically takes seconds to a few minutes but is not atomic, so different edges may briefly serve different content, and if you deploy often, invalidation costs accumulate. The superior strategy is **content-hashed filenames** (`app.a3f92c.js` — hash derived from content). When content changes, the filename changes; the old filename remains valid and cached (serving in-flight users gracefully) while the new filename is a guaranteed-fresh Miss the instant it's referenced. Because the filename itself is the differentiator, hashed assets can carry Max TTLs of a year with zero invalidation ever needed. The HTML that references those hashed assets gets a short TTL (or `no-cache`) so it's always re-checked, cheaply, at the edge.

When invalidation genuinely is needed (an emergency: a bad file, a security-sensitive asset), know the mechanics: single-path (`/images/logo.jpg`) or wildcard (`/images/*`, wildcard only valid at the end of a path). The critical billing rule — a wildcard counts as **one** path no matter how many files it evicts, so `/*` nukes an entire distribution's cache for the cost of one path. AWS provides a free monthly allowance of 1,000 invalidation paths per account (check current pricing for exact figures and any changes); teams invalidating hundreds of specific file paths per deploy exhaust that fast, while teams using fingerprinting may never pay an invalidation charge. Treat invalidation as an escape hatch, not a deployment workflow.

**Prove it:** Set up content-hashed asset filenames so deploys never need invalidation, then separately issue a wildcard invalidation on a stale path and confirm the next request is a Miss — and write down why fingerprinting is cheaper and faster than invalidating on every deploy.

---

## Level 7 — Cache, Origin Request, and Response Headers Policies

**Capability:** You work fluently with the modern policy trio and can migrate off the legacy forwarded-values model.

**Concepts in this level's cluster:** the policy trio (cache policy = cache key + TTLs; origin request policy = what's forwarded without polluting the key; response headers policy = inject CORS/security/custom headers at the edge); AWS managed policies vs. custom; the decoupling of "forward to origin" from "include in cache key."

### Teaching

Picture a hotel concierge relaying guest questions to departments. In the old system, the concierge filed a copy of every note under a label that included the room number and loyalty tier — so two guests in different rooms asking the identical question about pool hours got two separate, un-reused files. The **legacy forwarded-values model** worked exactly this way: anything forwarded to the origin was automatically also part of the cache key, so forwarding `Authorization` meant keying on it — and keying on a per-user token means essentially zero caching for any authenticated endpoint.

The modern **three-policy architecture** untangles this into independently reusable, named objects attached per cache behavior:

**Cache policy** owns two things: the cache key's dimensions (which headers/cookies/query strings differentiate stored responses — via `HeadersConfig`, `CookiesConfig`, `QueryStringsConfig`, each `none`/`whitelist`/`allExcept`/`all`) and the TTL bounds (Min/Default/Max, from Level 6). Anything listed here is automatically forwarded to the origin too — but nothing here should be broader than what the origin actually needs to differentiate response content.

**Origin request policy** declares *additional* headers/cookies/query strings to forward to the origin **beyond** what's in the cache key — without those additions ever affecting the key. This is where `Authorization`, `User-Agent`, or device-type headers go when the origin needs them operationally but they shouldn't fragment the cache. One sharp nuance: `Authorization` specifically cannot be explicitly whitelisted by name in a *custom* origin request policy (AWS blocks this due to its sensitivity) — to forward it you must use the managed `AllViewer` or `AllViewerExceptHostHeader` policy (which forwards all viewer headers including `Authorization`), paired with a cache policy that does *not* key on it. If a response is genuinely per-user, the right move is `CachingDisabled` on that behavior, not trying to cache it anyway.

**Response headers policy** runs on the way back to the viewer — after CloudFront has a response, whether from cache or fresh from origin — and can add, override, or remove headers: CORS headers, and six categories of security header (HSTS/`Strict-Transport-Security`, `Content-Security-Policy`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `X-XSS-Protection`). It has zero effect on the cache key or on what the origin sees — it's a pure edge-egress transformation. Each security-header sub-config carries an `Override` flag: `true` means CloudFront's value wins even if the origin already sent one (which can *loosen* security unintentionally if the origin's own header was stricter), `false` means CloudFront only fills in if the origin was silent.

AWS ships managed policies covering the common cases so custom policies are needed mainly at the margins: cache policies like `CachingOptimized` (max hit rate, nothing extra in the key — ideal for S3 static assets) and `CachingDisabled` (all TTLs zero); origin request policies like `AllViewer` and `AllViewerExceptHostHeader` (the latter is the standard pick when forwarding broadly to an ALB/API-Gateway origin so CloudFront sends the *origin's* hostname, not your CloudFront domain, avoiding SNI/virtual-hosting mismatches) and `CORS-S3Origin`; response headers policies like `SecurityHeadersPolicy`. A live pitfall worth knowing: broad policies like `AllViewer` forward every viewer header including ones you didn't intend, which can increase origin load — prefer a narrow custom policy once you know exactly what's needed.

**Prove it:** Migrate a distribution off the legacy forwarded-values model to attach a custom cache policy, an origin request policy that forwards an `Authorization` header WITHOUT keying on it, and a response headers policy that adds security headers — verifying headers reach the origin while hit rate stays high.

---

## Level 8 — Edge Compute: CloudFront Functions and Lambda@Edge

**Capability:** You can choose confidently between the two edge-compute options and place logic at the correct trigger point.

**Concepts in this level's cluster:** CloudFront Functions (JS-only, viewer-request/response only, sub-millisecond, no network/filesystem/body access, tight size limits) vs. Lambda@Edge (Node.js/Python, all four triggers, network calls, request-body access, higher latency/cost); the four trigger points and which runs where; common patterns for each.

### Teaching

Picture a highway toll booth: thousands of cars a minute, each interaction lasting about a second, the agent can only glance at the plate and wave you through — no time for a phone call or a trunk search. That's **CloudFront Functions**: it runs natively inside every edge location, at the **viewer-request** and **viewer-response** triggers only — meaning on *every single request*, hits included. In exchange for running at every request at global scale, it's sharply constrained: JavaScript only (the `cloudfront-js-2.0` runtime — ES5.1-plus, not full Node.js), no outbound network calls, no filesystem, no access to the request body, a roughly 10 KB compiled package limit, ~2 MB memory, and sub-millisecond execution. The 10 KB ceiling is a design signal, not a packaging challenge — if your logic needs a lookup table or real computation, that's a sign you need the other tool, not a smaller function. One authoring trap specific to `cloudfront-js-2.0`: query strings and headers are structured objects (`{ paramName: { value: '...' } }`), not raw strings — treating them as literal strings is the most common CloudFront Functions bug.

Now picture a weigh station a few miles down the road: only flagged trucks stop there, but the inspector has a real office — a phone, a computer, time to call the DMV. That's **Lambda@Edge**: a genuine Lambda function (Node.js or Python), deployed and versioned in **us-east-1** specifically (a hard requirement — creating it elsewhere and trying to attach it produces an opaque error) and then replicated by CloudFront to regional edge caches. It supports **all four** trigger points, including origin-request and origin-response — which fire *only on a cache miss*, not on every request. This asymmetry is deliberate and mirrors the traffic asymmetry: viewer triggers see every request so they're kept lightweight; origin triggers only see misses, so AWS can afford to give them real resources (up to ~3 GB memory, 30s timeout, 50 MB package, versus 128 MB/5s/1 MB at viewer triggers — verify exact current figures). Lambda@Edge can make network calls, read request bodies (size-limited by trigger), use npm packages, and hold module-level state across warm invocations (useful for a short-lived in-memory cache of an external lookup, but never assume consistency across regions/containers). It must reference a **published version ARN** — `$LATEST` is rejected — so every update means publish-and-repoint.

The four trigger points, restated precisely: **Viewer Request** (every request, before cache check), **Origin Request** (misses only, before forwarding to origin), **Origin Response** (misses only, after receiving from origin, before caching), **Viewer Response** (every request, before returning to viewer). You cannot combine CloudFront Functions and Lambda@Edge on the *same* viewer-phase trigger, but all other combinations across triggers are fine.

The decision rule collapses to: does it need to run on hits *and* misses (i.e., a viewer trigger)? If yes and it needs network/body/real compute, that's Lambda@Edge at a viewer trigger (rare, and costly since it then fires on every single request including hits); if no, CloudFront Function. If it only needs to run on misses (origin trigger), and needs network/body/complex logic, Lambda@Edge is the only option — CloudFront Functions cannot attach to origin triggers at all. Common CloudFront Function patterns: URL rewrites (SPA routing), canonical redirects, header normalization, simple token inspection using an embedded key, A/B routing via cookie read. Common Lambda@Edge patterns: fetching config/feature-flags from an external API, JWT verification requiring a live JWKS fetch, dynamic origin selection per tenant, request-body inspection, response-body rewriting.

A costly and common mistake: putting a network-calling Lambda@Edge function on viewer-request. Because that trigger fires on *every* request including hits, the expensive call happens far more often than intended — reserve network calls for origin-request/response, where cache misses naturally throttle the volume, or use module-level caching to amortize cost across warm invocations. Also remember: any custom header your edge function adds must be explicitly present in the relevant origin request policy (Level 7) or CloudFront strips it before the origin ever sees it.

**Prove it:** Ship a CloudFront Function on the viewer request to perform a URL rewrite or add a normalized header, then implement an origin-request Lambda@Edge that does something a CloudFront Function cannot (e.g., a network call or request-body inspection) — and justify the placement of each in writing.

---

## Level 9 — Private Content, HTTPS, and Compression

**Capability:** You can design and implement private content end-to-end, correct HTTPS, and edge compression.

**Concepts in this level's cluster:** signed URLs (single object) vs. signed cookies (multiple objects/whole paths) and trusted key groups; combining edge signing with OAC; HTTPS at the edge (ACM certs must live in us-east-1, SNI vs. dedicated IP, viewer/origin protocol policy, minimum TLS version); automatic compression and its cache-key interplay via `Accept-Encoding`.

### Teaching

Picture a private cinema: the lobby is open to everyone, but the screening-room door only opens if a bouncer checks a wrist stamp applied by the box office's official ink roller — and the bouncer keeps a reference pattern locked in a safe to catch forgeries. CloudFront is the bouncer; your app server is the box office; a **trusted key group** is the safe; the stamp is a set of cookies or a signed query string.

**Signed URLs** protect one object — the signature lives in the query string (`?Policy=...&Signature=...&Key-Pair-Id=...`). Fine for single downloads, but a page loading dozens of images or video segments would need a signed URL per file. **Signed cookies** protect an entire path pattern in one shot: your app sets three `Set-Cookie` headers (`CloudFront-Policy`, `CloudFront-Signature`, `CloudFront-Key-Pair-Id` for the flexible **custom policy** variant; `CloudFront-Expires` replaces `CloudFront-Policy` for the simpler, less-flexible **canned policy**), and the browser auto-attaches them to every subsequent request under that path. Use signed cookies for gated courses, video libraries, multi-file sessions; signed URLs for one-off, share-by-link downloads.

**Trusted key groups** are the current mechanism, replacing the legacy CloudFront key pair tied to the AWS root account (a real operational/security risk). You generate a key pair yourself (RSA 2048 or ECDSA P-256 — ECDSA gives smaller, faster signatures where supported), upload only the **public** key to CloudFront (IAM-permissioned, no root needed), bundle it into a key group, and reference that key group on the behavior's "Restrict viewer access" setting. Your app signs with the **private** key, kept in Secrets Manager or SSM SecureString — never in version control. Key rotation is additive-then-subtractive: add the new key to the group, deploy new signing code, verify, *then* remove the old key — removing it first creates a window where valid-looking signed cookies are suddenly rejected. Signatures use a CloudFront-specific base64 variant: after standard base64 encoding, substitute `+`→`-`, `/`→`~`, `=`→`_` — missing any one substitution silently produces an invalid signature. This all stacks cleanly on OAC (Level 2): direct S3 access still 403s, unsigned CloudFront access 403s, only correctly signed requests reach 200 — CloudFront validates the signature before ever touching the origin.

For HTTPS: **ACM certificates used with CloudFront must be requested/imported in `us-east-1` (N. Virginia)** — regardless of where your origin or users actually are. This is the single most common HTTPS setup mistake; a cert requested in any other region simply won't appear in CloudFront's certificate dropdown. DNS validation (a CNAME record) is far simpler and faster than email validation. **SNI (Server Name Indication)** is free and the default — the client states the hostname during the TLS handshake so CloudFront knows which cert to present before the connection completes. **Dedicated IP** costs materially more and is needed only for genuinely legacy clients without SNI support — essentially never needed for new work. The **minimum TLS version / security policy** setting bundles a floor TLS version with an allowed cipher list; `TLSv1.2_2021` (or stricter) is the current recommended baseline — check current docs, as AWS periodically adds newer policies. Keep **viewer protocol policy** (HTTP/HTTPS handling between viewer and edge: `redirect-to-https` is friendliest, `https-only` is strictest) conceptually separate from **origin protocol policy** (protocol between CloudFront and the origin) — for an OAC-locked S3 origin this is always HTTPS by construction; for custom origins set both explicitly.

**Compression**: CloudFront can auto-compress with Gzip or Brotli (Brotli typically compresses ~20-24% better for text but costs slightly more client-side CPU to decompress; enable both so capable viewers get Brotli and everyone else falls back to Gzip). The key mechanical subtlety: when compression is enabled in the cache policy (`EnableAcceptEncodingGzip`/`EnableAcceptEncodingBrotli`), CloudFront does **not** pass the viewer's raw `Accept-Encoding` header into the cache key — it normalizes it down to a small canonical set (`br,gzip` / `gzip` / `br` / empty), so many slightly-different `Accept-Encoding` header values from different browsers still collapse into one cached compressed copy. If your origin already pre-compresses (sends `Content-Encoding: gzip`), CloudFront caches that body as-is and does not double-compress; don't manually forward `Accept-Encoding` via an origin request policy alongside cache-policy compression — CloudFront manages that header automatically and doing both is redundant at best, confusing at worst. Binary formats (JPEG, MP4, already-compressed archives) are skipped for compression because there's nothing to gain and CPU would be wasted.

**Prove it:** Serve a gated asset behind CloudFront signed cookies validated by a trusted key group, attach a custom-domain ACM certificate (provisioned in `us-east-1`) with a sane minimum TLS version, and enable Brotli/Gzip compression — verifying that only signed viewers get 200s, the certificate serves your domain, and compressed responses are cached correctly.

---

## Level 10 — Observability, Cost, and Whole-System Architecture

**Capability:** You can run a full diagnosis of a misbehaving distribution, reason about cost levers, and defend architecture decisions at scale.

**Concepts in this level's cluster:** observability layers (standard logs, real-time logs, CloudWatch metrics) and using them to diagnose low hit rate/origin overload; cost drivers (data transfer, requests, invalidations, edge-function invocations) and qualitative levers; architectural decisions (origin groups/failover, behavior layering, edge-vs-origin logic placement, cache-key design at scale); a coherent debugging methodology tying `X-Cache`, `Age`, logs, and metrics together.

### Teaching

Think of yourself as the operations lead for a newspaper site whose CDN is the delivery fleet. When it's working, nobody thinks about it. When something breaks — origin melts under a breaking story, a bad cache-control header ships — you need three things fast: what's the fleet doing right now, why is it misbehaving, and what's it costing.

**Two logging pipelines, two jobs.** **Standard logs (v2)** batch-deliver complete request records (dozens of fields — edge location, cache result, TLS details, and more) to S3/CloudWatch Logs/Firehose, typically several minutes delayed. Free to enable; you pay only for the destination. Right tool for forensic analysis, billing reconciliation, long-term trend queries via Athena. **Real-time logs** stream a sampled (1-100%) subset of fields to a Kinesis Data Stream within seconds — the right tool for live dashboards and active-incident debugging. Billed per million lines plus Kinesis costs; sample low (5-10%) in steady state, crank it up during an incident. Running both simultaneously is normal in production.

**CloudWatch metrics: baseline vs. advanced.** Every distribution emits free baseline metrics automatically (`Requests`, `BytesDownloaded/Uploaded`, `TotalErrorRate`, `4xxErrorRate`/`5xxErrorRate`) — but these don't distinguish hits from misses. You must explicitly enable **advanced metrics** per distribution (small fixed monthly cost per metric) to get the ones that actually matter operationally: `CacheHitRate` (the single most important CDN health signal), `OriginLatency` (isolates origin-side slowness from edge-side), and per-status breakdowns (`401/403/404ErrorRate`, `502/503/504ErrorRate` — a 403 spike often means a broken signed-URL or OAC policy; 504s mean origin timeouts, 502s mean origin crashes). One trap that catches everyone at least once: **CloudFront's CloudWatch metrics all land in `us-east-1`**, regardless of where your traffic actually originates, because CloudFront is a global service. Look anywhere else and you'll find nothing.

**Standard logs carry a field, `x-edge-result-type`, that is the authoritative source of truth** for what happened per request — `Hit`, `RefreshHit`, `Miss`, `LimitExceeded`, `CapacityExceeded`, `Error`, `Redirect`. A healthy distribution shows `Hit` as the overwhelming majority; if `Miss` dominates, that's where diagnosis starts.

**The debugging runbook for a sudden hit-rate drop** — internalize this sequence: (1) confirm the drop is real and scoped — is it all behaviors or one, and did request volume also spike (new traffic pattern) or stay flat (config regression)? (2) Query `x-edge-result-type` distribution over the recent window in Athena — a `Miss` jump means the cache is being bypassed; an `Error` jump means correlate with `5xxErrorRate`, origin is failing. (3) Find the worst-offending URIs by miss percentage. (4) Inspect the cache key configuration on the implicated behavior — did a cache policy get broadened, is it forwarding-not-keying correctly? (5) Curl the origin directly and check `Cache-Control` — `no-cache`/`no-store`/`private`/`max-age=0` mean the origin just started declaring itself uncacheable, and CloudFront can't override that unless Minimum TTL is set above zero (Level 6's precedence rule again). (6) Check for a cache-key explosion — query for the count of distinct cache keys hitting one path; thousands for a single logical resource means fragmentation (Level 5). (7) Correlate with recent deploys — a Cache-Control regression, a new edge function, a behavior reorder, or a newly-added query string are the four most common root causes. (8) Validate the fix and watch `CacheHitRate` recover — note that existing cached objects under the *old* key format don't get evicted automatically; they simply age out or need an invalidation if you need immediate correctness.

**Origin groups** pair a primary origin with a secondary and a list of trigger status codes (500/502/503/504) — CloudFront retries the failed request against the secondary automatically, within the same viewer request, no DNS change needed. This is request-scoped failover, complementary to (not a replacement for) Route 53 health-check DNS failover — use both: Route 53 makes the regional verdict, origin groups catch in-flight requests during the transition. Distinguish origin groups (same content, redundant sources) from multiple behaviors (different content/origins by path).

**Cost has five dials**, roughly in order of typical dominance: (1) **data transfer out** — priced per GB, varying sharply by destination region (South America/Australia cost meaningfully more per GB than US/Europe); the highest-leverage single lever here is cache hit rate itself, since every recovered percentage point directly cuts origin egress and, as a bonus not even on the CloudFront bill, origin compute cost too. (2) **HTTP/HTTPS request counts** — can rival egress for API-heavy or short-segment video workloads; the lever is aggressive caching. (3) **Invalidation paths** beyond the free monthly allowance — the lever is fingerprinted filenames (Level 6). (4) **Edge function invocations** — CloudFront Functions are far cheaper per call than Lambda@Edge; the lever is scoping functions to only the behaviors that need them, preferring Functions over Lambda@Edge wherever capability allows, and moving Lambda@Edge logic from viewer triggers to origin triggers whenever it only needs to run on misses. (5) **Real-time log lines** — the lever is sampling rate. A secondary lever worth knowing: **Price Class** restricts which edge-location regions serve your distribution (`PriceClass_100` = US/Canada/Europe only, cheapest; `PriceClass_All` includes the pricier South America/Australia regions) — if a small fraction of traffic drives a disproportionate share of egress cost, restricting price class trades a little latency for real savings.

A handful of pitfalls that recur constantly in real operations: treating the aggregate `CacheHitRate` as meaningful on its own (a 70% blended rate could mean one behavior at 97% and another correctly at 0% — always drill into per-URI logs before acting); leaving `ErrorCachingMinTTL` at its default (300s) on dynamic behaviors, which turns a 30-second origin blip into a 5-minute outage by serving the cached error to everyone; invalidating `/*` on every deploy "just in case" (fingerprinting eliminates the need entirely); running Lambda@Edge on viewer-request for high-traffic behaviors (fires on every request including hits — expensive and usually avoidable); and skipping Origin Shield on a globally-distributed origin, where independent misses at many different edge locations can hit the origin far more often than the aggregate miss rate implies.

**Prove it:** Produce an architecture + runbook for a real distribution: a diagram of behaviors/origins/policies/edge functions, an annotated cache-hit-rate dashboard, a documented procedure for diagnosing a sudden hit-rate drop, and a qualitative cost-driver analysis with the top three levers to pull.

---

## Glossary

**Accept-Encoding** — request header naming supported compression formats; CloudFront normalizes it into a small canonical set for the cache key when compression is enabled.

**ACM certificate** — a TLS cert from AWS Certificate Manager; for CloudFront it must be issued in `us-east-1` regardless of origin region.

**Age header** — response header: seconds since the object was fetched into the serving cache. Grows on hits; near-zero on a fresh fetch.

**Automatic compression** — CloudFront compressing responses (Gzip/Brotli) at the edge before delivery, without requiring the origin to pre-compress.

**Bucket policy** — S3 resource policy; for OAC, grants `cloudfront.amazonaws.com` `s3:GetObject` scoped to a specific distribution ARN.

**Cache behavior** — an ordered rule mapping a URL path pattern to a full configuration: origin, protocol policy, methods, cache/origin-request/response-headers policies, TTLs, edge functions.

**Cache busting** — forcing a fresh fetch by changing the URL (fingerprinting) or explicitly evicting (invalidation).

**Cache fill** — CloudFront fetching from origin/REC after a miss and storing the result at the edge.

**Cache fragmentation** — many distinct, rarely-reused cache entries for what's logically one resource, caused by high-cardinality cache-key components.

**Cache hit / miss** — served entirely from edge cache (`X-Cache: Hit`) vs. required an upstream fetch (`X-Cache: Miss`).

**Cache hit rate** — percentage of requests served from cache; the primary CDN health metric.

**Cache key** — the identifier (hostname + path, plus any configured headers/cookies/query strings) CloudFront uses to look up a cached response.

**Cache policy** — named object defining cache-key dimensions and TTL bounds; replaces legacy forwarded values.

**Cache-Control** — origin/CloudFront header expressing caching directives: `max-age`, `s-maxage` (shared-cache specific), `no-cache`, `no-store`.

**Cardinality** — number of distinct values an attribute can take; the enemy of hit rate when high and included in the cache key.

**CDN** — a geographically distributed cache network reducing viewer latency and origin load.

**CloudFront Functions** — sub-millisecond JavaScript compute at every edge, viewer triggers only, no network/filesystem/body access.

**Custom origin** — any non-S3 HTTP(S) origin: ALB, EC2, on-prem, third-party API.

**Data transfer out** — the dominant CloudFront cost line: bytes delivered to viewers, priced by destination region/volume.

**Default cache behavior** — the mandatory `*` catch-all, always evaluated last.

**Distribution** — the top-level CloudFront resource; specifies origins, behaviors, domain, certs, logging.

**Edge location / POP** — a physical CloudFront cache site close to viewers; ~750+ globally.

**ErrorCachingMinTTL** — how long CloudFront caches error (4xx/5xx) responses from origin; default can turn a brief origin blip into a longer outage if set high.

**Fingerprinted filename** — a content-hash-embedded filename (`app.a3f92c.js`); the preferred cache-busting strategy over invalidation.

**Forwarded values (legacy)** — the pre-policy model that conflated cache-key inclusion with origin forwarding.

**Invalidation** — API call flushing cached paths (single or wildcard) before their TTL expires; wildcards count as one billed path regardless of files evicted.

**Lambda@Edge** — full Lambda functions (Node.js/Python) deployed in us-east-1, replicated to RECs, supporting all four triggers, network calls, and body access.

**Managed policy** — an AWS-maintained cache/origin-request/response-headers policy (e.g., `CachingOptimized`, `AllViewer`, `SecurityHeadersPolicy`).

**Minimum/Default/Maximum TTL** — the floor/fallback/ceiling CloudFront applies when reconciling with origin cache headers.

**Origin** — the authoritative content source: S3, custom HTTP, ALB, etc.

**Origin Access Control (OAC)** — current mechanism locking an S3 origin to CloudFront-only access via SigV4 signing and a scoped bucket policy.

**Origin Access Identity (OAI)** — legacy predecessor to OAC; still functional but deprecated for new use.

**Origin group** — primary + secondary origin pairing with automatic request-scoped failover on configured status codes.

**Origin request policy** — named object controlling additional forwarding to origin beyond the cache key, without affecting the key.

**Origin Shield** — optional extra caching tier between RECs and origin, concentrating miss traffic to protect the origin.

**Path pattern** — glob-style string (`*`, `?` only) matching viewer paths to a cache behavior.

**Price class** — distribution setting restricting which edge-location regions serve traffic, trading reach for cost.

**Real-time logs** — near-instant sampled log delivery to Kinesis, for live debugging.

**Regional edge cache (REC)** — mid-tier cache between edge locations and origin; ~15 globally, larger than edge POPs.

**Response headers policy** — named object injecting/overriding/removing outbound headers (CORS, security headers) at the edge, no effect on cache key or origin.

**Signed cookie** — three cookies (`CloudFront-Policy`/`CloudFront-Expires`, `CloudFront-Signature`, `CloudFront-Key-Pair-Id`) gating access to a path pattern.

**Signed URL** — a single-object access grant embedded in the query string.

**SNI** — free TLS extension letting one IP serve multiple domains' certs; the CloudFront default.

**Standard logs (v2)** — complete, batch-delivered access logs to S3/CloudWatch/Firehose, several minutes delayed.

**s-maxage** — Cache-Control directive targeting shared caches specifically, overriding `max-age` for CDNs while browsers use `max-age`.

**Trusted key group** — CloudFront-native container of public signing keys, replacing legacy root-account key pairs, used to validate signed URLs/cookies.

**TTL** — how long CloudFront treats a cached object as fresh before revalidating or refetching.

**Viewer / viewer request / viewer response** — the requesting client, and the two trigger phases (of four) that fire on every request including cache hits.

**Origin request / origin response** — the two trigger phases that fire only on cache misses.

**X-Cache header** — CloudFront's per-response diagnostic: `Hit from cloudfront`, `Miss from cloudfront`, `RefreshHit from cloudfront`, `Error from cloudfront`.

**x-edge-result-type** — the standard-log field equivalent of `X-Cache`, used for aggregate log analysis (Hit/Miss/RefreshHit/Error/LimitExceeded/CapacityExceeded/Redirect).
