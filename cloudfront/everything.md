Cloudfront. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/high-level-lesson.md)
5. [What A Cdn Is And The Distribution](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/lessons/L01-what-a-cdn-is-and-the-distribution.md)
6. [Origins And Securing S3 With Oac](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/lessons/L02-origins-and-securing-s3-with-oac.md)
7. [The Request Flow And X Cache](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/lessons/L03-the-request-flow-and-x-cache.md)
8. [Cache Behaviors And Path Routing](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/lessons/L04-cache-behaviors-and-path-routing.md)
9. [The Cache Key Model](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/lessons/L05-the-cache-key-model.md)
10. [Ttls Invalidation And Freshness](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/lessons/L06-ttls-invalidation-and-freshness.md)
11. [Policies Cache Origin Request Response Headers](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/lessons/L07-policies-cache-origin-request-response-headers.md)
12. [Edge Compute Functions And Lambda Edge](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/lessons/L08-edge-compute-functions-and-lambda-edge.md)
13. [Private Content Https And Compression](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/lessons/L09-private-content-https-and-compression.md)
14. [Observability Cost And Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/lessons/L10-observability-cost-and-architecture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/cloudfront/dictionary.md)


Part 1. Index.

AWS CloudFront, CDN.
From "I put a CDN in front of S3" to "I design caching/distribution and debug cache behavior."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what a cdn is and the distribution
L02: origins and securing s3 with oac
L03: the request flow and x cache
L04: cache behaviors and path routing
L05: the cache key model
L06: ttls invalidation and freshness
L07: policies cache origin request response headers
L08: edge compute functions and lambda edge
L09: private content https and compression
L10: observability cost and architecture


Part 2. Rubric.

AWS CloudFront, CDN: Self Assessment Rubric.

CloudFront is one of those services where surface knowledge ("it caches things at the edge") diverges sharply from operational knowledge ("why is my cache hit rate 3% and what do I do about it?"). This rubric is designed to surface that gap honestly. Rate yourself on where your consistent, reliable understanding stops, not where you've once read a thing or seen it in passing.
Factual note: Precise limits (memory, execution time, free tier thresholds, exact pricing figures) change. Numbers here are qualitative or directionally accurate as of mid 2026. Always verify specifics against the current CloudFront docs before building.


Part 3. Concepts.

AWS CloudFront, CDN: Concepts Ladder.

CloudFront is AWS's content delivery network (CDN). It sits between your users and your origin servers, caching content at hundreds of edge locations worldwide so that the majority of requests never reach your origin at all. The payoff is lower latency for users, reduced origin load, and a natural choke point for security controls. This ladder walks the full stack, from spinning up your first distribution to designing multi origin, edge compute architectures with mature observability.

Rung 1, Beginner What a CDN Is and the Distribution.

Cluster: Edge locations, points of presence (POPs) and the global edge network; what "caching at the edge" actually buys you (latency, origin offload); the CloudFront distribution as the top level resource; the assigned domain; the mental model of viewer becomes edge becomes origin.

A CloudFront distribution is the resource you create and configure, it is the CDN's logical unit. When you create one, AWS assigns a domain that automatically routes viewers to the nearest edge location (a POP), where CloudFront attempts to serve the response from cache before reaching back to your origin. The two immediate gains are reduced round trip time for the viewer and dramatically fewer requests forwarded to your origin. The response header ( / ) is your real time proof.

Handle: Create a distribution in front of a public origin (an S3 static site or any HTTP server), hit the URL from two geographies, and observe the header flip from to on the second request.

Rung 2, Beginner Origins and Securing S3 with OAC.

Cluster: Origin types (S3 bucket origin vs S3 website endpoint vs custom/HTTP origin vs ALB); the origin as the source of truth; locking the origin so it is reachable only through CloudFront; Origin Access Control (OAC, the current mechanism) vs legacy Origin Access Identity (OAI); the bucket policy that grants CloudFront read access.

Every distribution points at one or more origins, the authoritative source for content. For S3 bucket origins (not the website endpoint variant), Origin Access Control (OAC) is the current AWS recommended mechanism to lock the bucket down: you block all public S3 access, then attach a bucket policy granting the CloudFront service principal (cloudfront.amazonaws.com) on that bucket, scoped to your specific distribution ARN. OAC supersedes the legacy Origin Access Identity (OAI) because it supports all regions (including post 2022 opt in regions), SSE KMS encrypted objects, and uses short lived IAM credentials that rotate automatically. Note: OAC requires S3 Object Ownership to be set to Bucket owner enforced (the default for new buckets).

Handle: Convert the Rung 1 public bucket to a private bucket fronted by OAC, block all public access, attach the generated bucket policy, and confirm the URL still serves content while the direct S3 URL now returns 403.

Rung 3, Novice The Request Flow and Reading X Cache.

Cluster: The four phase request lifecycle: viewer request becomes origin request becomes origin response becomes viewer response; regional edge caches sitting between edge locations and the origin; cache hit vs cache miss vs cache fill; the and Age response headers; how a miss at an edge can still be a hit at the regional edge cache.

CloudFront's request lifecycle has four named phases that matter because edge functions can run at each one (covered later). Between the outermost edge locations and your origin sits a tier of regional edge caches, larger, fewer nodes that back stop multiple edge locations. A cold miss at the viewer's nearest edge may resolve from the regional cache without touching your origin at all. The header tells you the edge served nothing from its local cache; means it did. The Age header counts seconds since the cached copy was fetched, watching it increment across repeated requests confirms you are seeing a cached response, not fresh origin fetches.

Handle: Trace a single object through the flow: force a cold cache, capture the first  and second  responses, then document where in the flow the object was served from and how Age increments between requests.

Rung 4, Novice Cache Behaviors and Path Routing.

Cluster: The default cache behavior vs additional behaviors; path pattern matching (e.g., ) and precedence ordering; routing different paths to different origins; per behavior settings (allowed HTTP methods, viewer protocol policy, caching vs pass through); how one distribution fans out to multiple origins via behaviors.

A single distribution can fan out to multiple origins through cache behaviors, ordered rules that match incoming path patterns and apply per path configuration. CloudFront evaluates behaviors top down and routes the request according to the first match; the default behavior  always sits last as the catch all. Each behavior independently controls which origin it routes to, which HTTP methods are allowed, whether to redirect HTTP to HTTPS, and its caching configuration. This means can hit a dynamic origin with caching effectively disabled while and serve aggressively cached static assets from S3, all under one hostname.

Handle: Add a second origin and a second cache behavior so routes to a dynamic origin (uncached or short TTL) while everything else serves cached static assets from S3, verify each path lands on the intended origin.

Rung 5, Intermediate The Cache Key Model.

Cluster: What the cache key is and why it determines hit rate; the components that can be included in the key (path, plus selected headers, cookies, and query strings); how including a high cardinality element (e.g., a unique cookie or unbounded query string) shatters the cache; the difference between what is in the cache key vs what is merely forwarded to the origin; normalization concerns.

CloudFront's cache key is the fingerprint it uses to look up a cached response. By default the key is just the URL path, giving you maximum reuse. Every additional element you include in the key, a header, a cookie, a query string parameter, multiplies the number of distinct cache entries. Including a high cardinality element like a session cookie or a parameter means every user (or every second) produces a unique cache key, yielding a 0% hit rate. The key also differs from forwarded values: you can forward a header to the origin for its logic without including it in the cache key, which is the foundation of the policy architecture covered in Rung 7. Always normalize query strings (lowercase, canonical order) before including them in the key.

Handle: Deliberately tank a cache hit rate by adding a high cardinality query string to the cache key, observe the all Miss behavior, then strip it back out and prove the hit rate recovers, articulating in writing why each included element multiplies cache entries.

Rung 6, Intermediate TTLs, Invalidation, and Freshness.

Cluster: Min/Default/Max TTL and how they interact with origin and; the precedence rule (Min TTL floors it, Max TTL caps it, Default TTL fills in when origin is silent); cache busting via versioned/fingerprinted filenames as the preferred freshness strategy; invalidations (single paths vs wildcard) and their cost/free tier mechanics; why invalidation is the escape hatch, not the workflow.

CloudFront respects origin headers but applies its own three value TTL override system: Min TTL sets a floor (the edge will cache for at least this long regardless of origin headers), Max TTL sets a ceiling (the edge will cap caching even if the origin says cache longer), and Default TTL fills in when the origin sends no caching directive at all. The current preferred freshness strategy for static assets is content addressed filenames (hash in the filename, e.g., main.a3f2b1.js), these can have a very long Max TTL and never need invalidation because changing content produces a new filename. Invalidations (which flush specific paths or wildcards from the cache) are the escape hatch: as of current pricing the first 1,000 invalidation paths per month are free, and a wildcard path like counts as one path. Beyond the free tier, check current AWS pricing. Leaning on invalidations as a deploy strategy is slower and more fragile than fingerprinting.

Handle: Set up content hashed asset filenames so deploys never need invalidation, then separately issue a wildcard invalidation on a stale path and confirm the next request is a Miss, and write down why the fingerprinting approach is cheaper and faster than invalidating on every deploy.

Rung 7, Advanced Cache, Origin Request, and Response Headers Policies.

Cluster: The modern policy trio: cache policy (defines the cache key + min/default/max TTL), origin request policy (what gets forwarded to the origin without polluting the cache key), and response headers policy (inject CORS, security headers, custom headers at the edge); AWS managed policies (e.g., CachingOptimized, AllViewer, ) vs custom policies; the key insight that "forward to origin" and "include in cache key" are now decoupled.

The legacy forwarded values model conflated cache key inclusion with origin forwarding, adding a header to the key was the only way to pass it to the origin. The modern policy trio decouples these concerns. The cache policy owns the cache key definition and TTL ranges. The origin request policy specifies what additional headers, cookies, and query strings reach the origin, completely independently of the cache key. The response headers policy runs at the edge on egress: it injects CORS headers, security headers (, etc.) and custom headers without origin involvement. AWS ships a library of managed policies (CachingOptimized for maximum S3 hit rate, AllViewer to pass all viewer headers, for S3 cross origin reads) so you often need custom policies only at the margins.

Handle: Migrate a distribution off the legacy forwarded values model to attach a custom cache policy, an origin request policy that forwards an Authorization header WITHOUT keying on it, and a response headers policy that adds security headers, verifying headers reach the origin while hit rate stays high.

Rung 8, Advanced Edge Compute: CloudFront Functions and Lambda@Edge.

Cluster: The two edge compute options and how to choose, CloudFront Functions (JavaScript only, viewer request/response triggers only, sub millisecond, sharply constrained: no network calls, no filesystem access, no request body access, tight memory and package size limits) vs Lambda@Edge (Node.js or Python, all four trigger points including origin request/response, can make network calls and read request bodies, higher latency and cost per invocation); the four trigger points and which runs at viewer vs origin; common patterns (URL rewrites, redirects, header normalization, A/B routing, auth at the edge).

CloudFront Functions run natively at every edge location in the CloudFront network, viewer request and viewer response triggers only. They are lightweight JavaScript (not full Node.js) with sharp constraints: no outbound network access, no filesystem, no access to the request body, and strict limits on package size and memory. In exchange they execute in under a millisecond and scale to tens of millions of requests per second at a fraction of Lambda@Edge cost. Lambda@Edge functions are full Lambda functions (Node.js or Python) deployed to and automatically replicated globally. They support all four trigger points including origin request and origin response, can make network calls, read request bodies (up to 40 KB at viewer request, up to 1 MB at origin request), and run arbitrary logic, but add meaningful latency and cost. You cannot combine CloudFront Functions and Lambda@Edge on the same viewer phase trigger; all other combinations across triggers are allowed. Common CloudFront Function patterns: URL rewrites, canonical redirects, header normalization, simple auth token inspection. Common Lambda@Edge patterns: fetching from a database or external API, JWT verification requiring a network call, origin selection logic, request body inspection.

Handle: Ship a CloudFront Function on the viewer request to perform a URL rewrite or add a normalized header, then implement an origin request Lambda@Edge that does something a CloudFront Function cannot (e.g., a network call or request body inspection), and justify the placement of each in writing.

Rung 9, Expert Private Content, HTTPS, and Compression.

Cluster: Restricting content with signed URLs (single object or narrow access) vs signed cookies (multiple objects / whole paths) and the trusted key groups that validate them; combining edge level signing with OAC locked origins; HTTPS at the edge, ACM certificates (must be provisioned in for CloudFront regardless of distribution origin region), SNI vs dedicated IP, viewer protocol policy vs origin protocol policy, minimum TLS version; automatic compression (Gzip/Brotli) and the / interplay with the cache key.

Signed URLs gate access to individual objects; signed cookies gate access to a path pattern or a whole distribution, making them the right tool for authenticated media streams or subscriber content sections. Both mechanisms are validated at the edge by trusted key groups, CloudFront native key pair containers you manage via the CloudFront API (the current recommended approach, superseding the legacy CloudFront key pair on the root AWS account). As of April 2026, CloudFront supports SHA 256 signing in addition to the older RSA SHA1, with no additional cost and a stronger security posture. OAC and signed cookies are complementary: OAC locks the S3 origin to CloudFront; signed cookies gate which viewers CloudFront will serve. For HTTPS, ACM certificates used with CloudFront must be provisioned in regardless of any other region in your architecture, this is a hard requirement. SNI (the default) is free; dedicated IP costs significantly more (check current pricing). Compression: CloudFront can automatically compress with Gzip or Brotli when the behavior is enabled and the viewer sends a matching header; the value becomes part of the cache key so compressed and uncompressed variants are cached separately.

Handle: Serve a gated asset behind CloudFront signed cookies validated by a trusted key group, attach a custom domain ACM certificate (provisioned in ) with a sane minimum TLS version, and enable Brotli/Gzip compression, verifying that only signed viewers get 200s, the certificate serves your domain, and compressed responses are cached correctly.

Rung 10, Master Observability, Cost, and Whole System Architecture.

Cluster: Observability, standard access logs (delivered to S3), real time logs (Kinesis Data Streams), CloudWatch metrics (cache hit rate, error rates, origin latency) and using them to diagnose low hit rates and origin overload; cost drivers (data transfer out by region/tier, number of requests, invalidations, edge function invocations) and the qualitative levers that move the bill; architectural decisions, multi origin with origin groups for failover, behavior layering at scale, when to push logic to the edge vs keep it at the origin, designing the cache key for maximum hit rate; a debugging methodology that ties, Age, logs, and metrics into a coherent diagnostic sequence.

A production CloudFront distribution requires three observability layers working together: CloudWatch metrics for real time dashboards (the CacheHitRate, OriginLatency, and TotalErrorRate metrics are the key indicators); standard logs (sampled access logs delivered to S3, suitable for long term analysis and cost attribution); and real time logs (near zero latency delivery to Kinesis, used for live debugging). The primary cost drivers are data transfer out (priced by region and volume tier, check current AWS CloudFront pricing for the rate card), HTTP/HTTPS request counts, invalidation paths beyond the free monthly allotment, and edge function invocations. The most powerful cost lever is cache hit rate: every percentage point improvement directly reduces origin egress, origin compute costs, and CloudFront origin request charges. Architecturally, origin groups provide active passive failover between two origins with configurable failover status codes; behavior layering lets you apply different caching, security, and compute policies to different traffic segments without separate distributions. The debugging sequence for a sudden hit rate drop: inspect on live requests becomes check Age to confirm caching is happening becomes examine the cache policy for recently added high cardinality key components becomes review real time logs for cache key diversity becomes correlate with CloudWatch CacheHitRate metric timeline to pinpoint when the change took effect. As of April 2026, CloudFront also supports cache tag based invalidation, where a single invalidation request flushes all objects sharing a tag, each cache tag counts as one invalidation path for billing purposes.

Handle: Produce an architecture + runbook for a real distribution: a diagram of behaviors/origins/policies/edge functions, an annotated cache hit rate dashboard, a documented procedure for diagnosing a sudden hit rate drop, and a qualitative cost driver analysis with the top three levers to pull.


Part 4. High Level Lesson.

AWS CloudFront, CDN: The Complete Mini Course.

CloudFront is AWS's content delivery network (CDN): a global layer of caches that sits between your viewers and your origin servers. It exists to buy you two things, lower latency (viewers get responses from a nearby cache instead of a distant server) and origin offload (your real server sees a fraction of the traffic). Everything else in CloudFront, TTLs, cache keys, edge compute, signed access, observability, is an elaboration on that one idea.

By the end of this lesson you will be able to: stand up a distribution in front of a locked down S3 origin; read the diagnostic headers that tell you what CloudFront just did; route different URL paths to different backends with different caching rules; reason precisely about what makes two requests share a cached response versus not; control freshness and deployment without ever needing an emergency cache flush; use the modern three policy architecture to decouple "what's cached" from "what the origin sees"; choose correctly between two very different edge compute tools; gate private content behind cryptographically signed access; and finally, operate a production distribution, diagnosing hit rate collapses, controlling cost, and defending architecture decisions.

How to use this lesson: it's built as ten levels, each harder than the last and each building on the vocabulary of the ones before. Read it top to bottom the first time. After that, use it as a reference, jump to the level that matches whatever you're debugging, and use the glossary at the end for quick term lookups. Ask me to quiz you, argue with any decision here, or go deeper on any single mechanism, that's what the rest of this chat is for.

The 10 Level Map.

Level 1, What a CDN Is and the Distribution.

Capability: You can explain what a CDN buys you and draw the mental model: viewer becomes edge location becomes origin.

Concepts in this level's cluster: edge locations and points of presence (POPs); the global edge network; what caching at the edge buys you (latency + origin offload); the CloudFront distribution as the top level resource; the assigned domain; the viewer becomes edge becomes origin mental model.

Teaching.

Picture a library with a single branch in Oregon. A reader in London wants a book; the librarian ships a copy across the Atlantic, slow. A reader in Tokyo wants the same book, another long trip. Now imagine 750+ local branches worldwide, each pre positioned with popular titles. London pulls from a London shelf; Oregon is contacted only when a local branch doesn't have the book yet. That's a CDN, and each local branch is an edge location (also called a point of presence, or POP). Your real server or S3 bucket is the origin, the authoritative source of truth. The viewer is whoever's asking: a browser, an app, curl.

The distribution is CloudFront's top level resource, the thing you actually create and configure. It specifies which origin(s) back it, the caching rules, and it gets assigned a stable domain like d1abc2defghi34.cloudfront.net. Anycast DNS automatically routes each viewer to the edge location that can serve them fastest; the viewer never knows or cares which physical location answered.

The first time anyone anywhere asks for an object, the nearest edge doesn't have it, a cache miss, so the edge asks the origin, gets the response, stores a copy, and serves it. The next viewer routed to that same edge asking for the same object gets the stored copy in milliseconds, a cache hit. The origin is never touched again for that object (until the copy expires). This buys you two concrete things: dramatically lower latency for the viewer, and origin offload, if 10,000 people in London want the same image, your origin sees exactly one request, not 10,000.

Your real time proof that this is happening is the response header CloudFront stamps on every response: means the edge had nothing cached and went to the origin; means it served straight from its local cache. You'll also see an Age header on hits, seconds since the object was fetched and stored, which climbs in real time and confirms you're looking at a cached response, not a fresh fetch. Caches are strictly per edge location: a hit in your test from Virginia tells you nothing about whether Sydney's edge has ever seen the request. Edges warm up lazily, one region's real traffic at a time, CloudFront does not pre warm every edge for every URL.

Prove it: Create a distribution in front of a public origin (an S3 static site or any HTTP server), hit the URL from two geographies, and observe the header flip from to on the second request.

Level 2, Origins and Securing S3 with OAC.

Capability: You can name the origin types and lock an S3 bucket down so it's reachable only through CloudFront.

Concepts in this level's cluster: origin types (S3 bucket/REST origin vs. S3 website endpoint vs. custom/HTTP origin vs. ALB); the origin as source of truth; locking the origin behind CloudFront; Origin Access Control (OAC, current) vs. legacy Origin Access Identity (OAI); the bucket policy grant that makes OAC work.

Teaching.

In Level 1 your origin was public, which means anyone who discovers the direct S3 URL bypasses CloudFront entirely: no caching, no future security headers, no signed URL gate, no WAF. The CDN becomes optional rather than mandatory. Think of it as a warehouse with a loading dock (CloudFront) and an unlocked side door (the public S3 URL): customers use the dock, but anyone with a map can walk in the side door.

There are four origin shapes to know. The S3 bucket / REST API endpoint (bucket.s3.region.amazonaws.com) is the default, supports HTTPS, and is the only S3 variant that supports OAC. The S3 static website endpoint  gives you automatic index document and error page resolution that the REST endpoint lacks, but the tradeoff is severe: it does not support HTTPS and does not support OAC, only obscurity protects it. The custom/HTTP origin is anything else speaking HTTP(S): an ALB, EC2, on prem server, third party API, locked down by different means (IP allowlisting, custom headers, WAF), not covered by OAC. A few other AWS services (Lambda Function URLs, MediaStore, MediaPackage) also support OAC using the same mechanism.

Origin Access Control (OAC) is the current, AWS recommended mechanism to lock an S3 REST endpoint origin down so only CloudFront can read it. Mechanically: when OAC is enabled, CloudFront signs every request it makes to S3 using AWS Signature Version 4 (SigV4), using its own service credentials (the cloudfront.amazonaws.com service principal), not your IAM user. You then write a bucket policy granting that service principal, scoped with an condition equal to your specific distribution's ARN. Without that condition, any CloudFront distribution in any AWS account could read your bucket, the condition is what pins the grant to only yours. Any request lacking a valid CloudFront signature, a browser hitting the bucket directly, a curl call, has no matching allow statement and gets 403.

OAC supersedes the legacy Origin Access Identity (OAI), a virtual IAM like principal from the old model. OAI is still functional on existing distributions but is deprecated for new work because it lacks SigV4 support, doesn't work in AWS regions launched after roughly late 2022, doesn't support SSE KMS encrypted buckets, and can't be used with Lambda Function URLs/MediaStore/MediaPackage. Note: OAC requires the bucket's S3 Object Ownership set to Bucket owner enforced (the default for new buckets).

The final belt and suspenders step is S3's Block Public Access setting, four sub controls that, when all enabled, prevent any policy or ACL from granting public access even if one accidentally exists. Since OAC grants access to a service principal (not ), it keeps working fine with Block Public Access fully on.

Prove it: Convert a public bucket to a private bucket fronted by OAC, block all public access, attach the generated bucket policy, and confirm the URL still serves content while the direct S3 URL now returns 403.

Level 3, The Request Flow and Reading X Cache.

Capability: You can trace the full four phase request lifecycle and diagnose behavior from and Age.

Concepts in this level's cluster: the four phase lifecycle (viewer request becomes origin request becomes origin response becomes viewer response); regional edge caches (RECs) between edge locations and origin; cache hit vs. miss vs. fill; and Age headers in depth; a miss at the edge that's still a hit at the REC.

Teaching.

Extend the library analogy: behind your neighborhood corner store (the edge location/POP) sits a mid size regional edge cache (REC) serving several neighborhoods with a much bigger stock, and behind that is the origin, the distribution center, the source of truth. Roughly 15 RECs exist globally versus 750+ edge POPs. When the corner store doesn't have something, it checks the regional warehouse before calling the distribution center. This matters concretely: a at your local edge does not necessarily mean your origin was hit, it may have resolved at the REC, which is invisible in the header but shows up as noticeably lower latency than a true cross continent origin fetch. If you need to tell REC hits from true origin fetches, you need real time logs (Level 10), not the response header alone.

There's an optional third tier: Origin Shield, an opt in, separately priced caching layer you place in a chosen region between all RECs and your origin. It concentrates miss traffic from every REC into one point, hardening the origin against traffic spikes, it's about origin protection, not viewer latency.

Every request passes through four named phases, and this is the map every later mechanism (policies, edge compute) hooks into:
Viewer Request, the edge receives the request and evaluates the cache key to check for a valid cached copy. Always executes.
Origin Request, only on a miss. CloudFront prepares and sends a request upstream; this can differ from the viewer's original request (headers stripped/added, query strings normalized).
Origin Response, only on a miss. CloudFront inspects the origin's caching directives, decides what/how long to cache, and can modify the response before caching it, which means changes here affect every future viewer who gets a hit, not just this one.
Viewer Response, always executes. The final response, including and Age, goes back to the viewer.

values, precisely: (edge had a fresh copy, phases 2, 3 skipped); (edge had nothing, phases 2, 3 ran, possibly resolved at REC); (edge had a stale copy, sent a conditional request with /, origin replied 304 Not Modified, so the stored body was served with a refreshed TTL, this is not an error, it's a cheaper than full fetch revalidation); (origin/CloudFront error).

Age is a standard header (seconds since the object was fetched from origin), on a fresh hit, growing on repeats. Critically, Date reflects when the origin originally generated the response and does not update on hits, only Age tells you freshness in real time. A common trap: forcing a fresh cache key with a query string cache buster only works as a diagnostic if that query string isn't itself part of the cache key (see Level 5), otherwise every request looks unique and you'll never see a hit.

Prove it: Trace a single object through the flow: force a cold cache, capture the first  and second  responses, then document where in the flow the object was served from and how Age increments between requests.

Level 4, Cache Behaviors and Path Routing.

Capability: You can configure ordered cache behaviors so one distribution fans out to multiple origins by path.

Concepts in this level's cluster: default cache behavior vs. additional behaviors; path pattern matching and precedence ordering; routing different paths to different origins; per behavior settings (allowed methods, viewer protocol policy, caching vs. pass through); one distribution fanning out to multiple origins.

Teaching.

Picture a hotel concierge with a rulebook, checked top to bottom for every guest; the first matching rule wins and sends the guest down a specific hallway with its own rules. That's a cache behavior: an ordered rule matching a URL path pattern (like or ) that governs everything about how that traffic is handled, which origin it hits, which HTTP methods are allowed, what protocol is enforced, how (or whether) it's cached. Every distribution has exactly one mandatory default cache behavior, hardcoded to the catch all pattern, which always sits last and handles anything nothing else matched.

CloudFront evaluates additional behaviors in the order you defined them, not automatically most specific first. This is your responsibility: if you put above, the API pattern is never reached because everything already matched the catch all. Pattern syntax uses only (matches any characters, including ) and (matches exactly one character); no regex. A pattern like matches and, and, importantly, a loosely written pattern like (no trailing slash) would also wrongly catch. Precision in patterns matters.

Each behavior independently controls: which origin (or origin group, covered later) it routes to; the viewer protocol policy (Allow All / Redirect HTTP to HTTPS / HTTPS Only); allowed HTTP methods (three tiers; or the full CRUD set including, needed for write capable APIs, since a behavior left at the default will reject POSTs at the edge before they ever reach the origin); cached HTTP methods (a subset of allowed methods CloudFront will actually store, GET/HEAD are always eligible, mutating verbs never are); the cache policy (Level 5); the origin request policy (Level 7); the response headers policy (Level 7); TTL settings; automatic compression; and edge function associations (Level 8).

This is how one hostname serves both a React SPA's static assets (aggressively cached from S3) and a live API (CachingDisabled, full HTTP methods, routed to an ALB), without separate domains. A subtlety worth internalizing: the origin's "origin path" prefix (prepended at the origin side) and the behavior's "path pattern" (matched on the viewer facing URL) are two different knobs that interact, a behavior path of with an origin path of means a request for arrives at the origin as, not. The default behavior deserves real thought since it's usually your highest traffic path (all static assets, robots.txt, favicon, anything you forgot to add a rule for), give it the right origin, a sensible cache policy, compression enabled, and.

Prove it: Add a second origin and a second cache behavior so routes to a dynamic origin (uncached or short TTL) while everything else serves cached static assets from S3, verify each path lands on the intended origin.

Level 5, The Cache Key Model.

Capability: You can explain exactly what a cache key is and why high cardinality elements destroy hit rate.

Concepts in this level's cluster: what the cache key is and why it determines hit rate; the components that can join the key (path plus selected headers, cookies, query strings); how high cardinality elements shatter the cache; the boundary between "in the cache key" and "merely forwarded to origin"; normalization.

Teaching.

The cache key is CloudFront's lookup fingerprint for a stored response. By default it contains only two things: the distribution's hostname and the URL path, nothing else. Two requests producing the same key get the same cached response; two requests differing in even one key component are treated as entirely separate objects, each needing its own cached copy.

This is the single most important CloudFront performance concept, so hold the library analogy from earlier at a new angle: imagine that same library decided to stock a separate copy of Moby Dick for every combination of reader's name, time of day, and preferred chair. Now "Moby Dick" isn't one entry, it's millions, virtually none of which get reused, and every new patron triggers a fresh trip to the publisher. That's cache fragmentation, and it's exactly what happens when you add a high cardinality attribute (cardinality = the number of distinct values something can take) to the cache key. A query string has cardinality 2, safe, both values populate fast and reuse constantly. A sessionId or a millisecond timestamp has effectively infinite cardinality, every single request becomes a unique key, meaning every request is a Miss, meaning you've built the world's most expensive pass through. The math: if the key can take N distinct values, you need N requests before any can be a hit.

You extend the default key via a cache policy, which lets you add three categories, query strings, headers, cookies, each configured as none (never include), whitelist (only named items), allExcept (everything except named items), or all (entire category). "Set it to all just to be safe" is the classic trap: all captures every tracking parameter, UTM tag, and A/B token as its own cache dimension, silently collapsing hit rate. The fix is auditing which query strings genuinely change the origin's response and whitelisting only those.

The architectural insight that resolves the apparent tension between "the origin needs this data" and "the cache key must stay narrow": what's in the cache key is not the same as what's forwarded to the origin. Anything in the cache key is automatically forwarded (the origin must be able to see what it's being asked to differentiate on), but the origin request policy (Level 7) can forward additional data, headers, cookies, query strings, to the origin without ever touching the cache key. This lets an Authorization header reach your API for its own auth logic while never fragmenting the cache. Before 2020 this separation didn't exist, the legacy forwarded values model conflated forwarding with keying, so passing session data to an origin necessarily meant a per session cache key (i.e., no caching).

Normalization matters at the margins: CloudFront sorts included query string parameters alphabetically before computing the key, so and correctly collide into one entry, but be aware your origin still sees whatever order actually arrived unless you normalize there too. Query string names and values remain case sensitive ( ≠ ), which can accidentally split what should be one entry. Headers and cookies are never normalized beyond whether you included them, raw has near infinite cardinality and should never go in the key directly; use CloudFront's own low cardinality signals like (boolean) instead.

Prove it: Deliberately tank a cache hit rate by adding a high cardinality query string to the cache key, observe the all Miss behavior, then strip it back out and prove the hit rate recovers, articulating in writing why each included element multiplies cache entries.

Level 6, TTLs, Invalidation, and Freshness.

Capability: You can reason through the TTL precedence rule and prefer fingerprinting over invalidation as workflow.

Concepts in this level's cluster: Min/Default/Max TTL and their interaction with origin /; the precedence rule; cache busting via fingerprinted filenames as the preferred strategy; invalidations (single path vs. wildcard) and their cost/free tier mechanics; invalidation as escape hatch, not workflow.

Teaching.

Two voices negotiate how long CloudFront caches an object: what you configured on the distribution (three TTL knobs) and what the origin said via. Minimum TTL is a floor, CloudFront caches for at least this long no matter what the origin says, even overriding an explicit. Maximum TTL is a ceiling, CloudFront won't cache longer than this even if the origin asks for a year. Default TTL fills in only when the origin sends no caching header at all. Stated precisely: given an origin (or ); with no header at all. The AWS managed CachingOptimized policy ships (subject to change, verify current docs) with Default TTL 86,400s (1 day), Max TTL 31,536,000s (1 year), Min TTL 1s, sensible for static assets, almost certainly wrong for dynamic content.

specifically targets shared caches like CloudFront and takes precedence over there; browsers ignore and use. This lets you write, browsers always re check with CloudFront, but CloudFront itself caches a day, meaning most of that "always re check" traffic never leaves the edge. This is the right pattern for HTML shells that reference hashed assets.

That leads to the central freshness decision: invalidation on deploy versus fingerprinted filenames. Invalidation, telling CloudFront to flush specific paths from every edge, works, but it's a race: propagation typically takes seconds to a few minutes but is not atomic, so different edges may briefly serve different content, and if you deploy often, invalidation costs accumulate. The superior strategy is content hashed filenames (app.a3f92c.js, hash derived from content). When content changes, the filename changes; the old filename remains valid and cached (serving in flight users gracefully) while the new filename is a guaranteed fresh Miss the instant it's referenced. Because the filename itself is the differentiator, hashed assets can carry Max TTLs of a year with zero invalidation ever needed. The HTML that references those hashed assets gets a short TTL (or ) so it's always re checked, cheaply, at the edge.

When invalidation genuinely is needed (an emergency: a bad file, a security sensitive asset), know the mechanics: single path  or wildcard (, wildcard only valid at the end of a path). The critical billing rule, a wildcard counts as one path no matter how many files it evicts, so nukes an entire distribution's cache for the cost of one path. AWS provides a free monthly allowance of 1,000 invalidation paths per account (check current pricing for exact figures and any changes); teams invalidating hundreds of specific file paths per deploy exhaust that fast, while teams using fingerprinting may never pay an invalidation charge. Treat invalidation as an escape hatch, not a deployment workflow.

Prove it: Set up content hashed asset filenames so deploys never need invalidation, then separately issue a wildcard invalidation on a stale path and confirm the next request is a Miss, and write down why fingerprinting is cheaper and faster than invalidating on every deploy.

Level 7, Cache, Origin Request, and Response Headers Policies.

Capability: You work fluently with the modern policy trio and can migrate off the legacy forwarded values model.

Concepts in this level's cluster: the policy trio (cache policy = cache key + TTLs; origin request policy = what's forwarded without polluting the key; response headers policy = inject CORS/security/custom headers at the edge); AWS managed policies vs. custom; the decoupling of "forward to origin" from "include in cache key."

Teaching.

Picture a hotel concierge relaying guest questions to departments. In the old system, the concierge filed a copy of every note under a label that included the room number and loyalty tier, so two guests in different rooms asking the identical question about pool hours got two separate, un reused files. The legacy forwarded values model worked exactly this way: anything forwarded to the origin was automatically also part of the cache key, so forwarding Authorization meant keying on it, and keying on a per user token means essentially zero caching for any authenticated endpoint.

The modern three policy architecture untangles this into independently reusable, named objects attached per cache behavior:

Cache policy owns two things: the cache key's dimensions (which headers/cookies/query strings differentiate stored responses, via HeadersConfig, CookiesConfig, QueryStringsConfig, each none/whitelist/allExcept/all) and the TTL bounds (Min/Default/Max, from Level 6). Anything listed here is automatically forwarded to the origin too, but nothing here should be broader than what the origin actually needs to differentiate response content.

Origin request policy declares additional headers/cookies/query strings to forward to the origin beyond what's in the cache key, without those additions ever affecting the key. This is where Authorization, or device type headers go when the origin needs them operationally but they shouldn't fragment the cache. One sharp nuance: Authorization specifically cannot be explicitly whitelisted by name in a custom origin request policy (AWS blocks this due to its sensitivity), to forward it you must use the managed AllViewer or AllViewerExceptHostHeader policy (which forwards all viewer headers including Authorization), paired with a cache policy that does not key on it. If a response is genuinely per user, the right move is CachingDisabled on that behavior, not trying to cache it anyway.

Response headers policy runs on the way back to the viewer, after CloudFront has a response, whether from cache or fresh from origin, and can add, override, or remove headers: CORS headers, and six categories of security header (HSTS/, ). It has zero effect on the cache key or on what the origin sees, it's a pure edge egress transformation. Each security header sub config carries an Override flag: true means CloudFront's value wins even if the origin already sent one (which can loosen security unintentionally if the origin's own header was stricter), false means CloudFront only fills in if the origin was silent.

AWS ships managed policies covering the common cases so custom policies are needed mainly at the margins: cache policies like CachingOptimized (max hit rate, nothing extra in the key, ideal for S3 static assets) and CachingDisabled (all TTLs zero); origin request policies like AllViewer and AllViewerExceptHostHeader (the latter is the standard pick when forwarding broadly to an ALB/API Gateway origin so CloudFront sends the origin's hostname, not your CloudFront domain, avoiding SNI/virtual hosting mismatches) and; response headers policies like SecurityHeadersPolicy. A live pitfall worth knowing: broad policies like AllViewer forward every viewer header including ones you didn't intend, which can increase origin load, prefer a narrow custom policy once you know exactly what's needed.

Prove it: Migrate a distribution off the legacy forwarded values model to attach a custom cache policy, an origin request policy that forwards an Authorization header WITHOUT keying on it, and a response headers policy that adds security headers, verifying headers reach the origin while hit rate stays high.

Level 8, Edge Compute: CloudFront Functions and Lambda@Edge.

Capability: You can choose confidently between the two edge compute options and place logic at the correct trigger point.

Concepts in this level's cluster: CloudFront Functions (JS only, viewer request/response only, sub millisecond, no network/filesystem/body access, tight size limits) vs. Lambda@Edge (Node.js/Python, all four triggers, network calls, request body access, higher latency/cost); the four trigger points and which runs where; common patterns for each.

Teaching.

Picture a highway toll booth: thousands of cars a minute, each interaction lasting about a second, the agent can only glance at the plate and wave you through, no time for a phone call or a trunk search. That's CloudFront Functions: it runs natively inside every edge location, at the viewer request and viewer response triggers only, meaning on every single request, hits included. In exchange for running at every request at global scale, it's sharply constrained: JavaScript only (the runtime, ES5.1 plus, not full Node.js), no outbound network calls, no filesystem, no access to the request body, a roughly 10 KB compiled package limit, 2 MB memory, and sub millisecond execution. The 10 KB ceiling is a design signal, not a packaging challenge, if your logic needs a lookup table or real computation, that's a sign you need the other tool, not a smaller function. One authoring trap specific to: query strings and headers are structured objects, not raw strings, treating them as literal strings is the most common CloudFront Functions bug.

Now picture a weigh station a few miles down the road: only flagged trucks stop there, but the inspector has a real office, a phone, a computer, time to call the DMV. That's Lambda@Edge: a genuine Lambda function (Node.js or Python), deployed and versioned in us east 1 specifically (a hard requirement, creating it elsewhere and trying to attach it produces an opaque error) and then replicated by CloudFront to regional edge caches. It supports all four trigger points, including origin request and origin response, which fire only on a cache miss, not on every request. This asymmetry is deliberate and mirrors the traffic asymmetry: viewer triggers see every request so they're kept lightweight; origin triggers only see misses, so AWS can afford to give them real resources (up to 3 GB memory, 30s timeout, 50 MB package, versus 128 MB/5s/1 MB at viewer triggers, verify exact current figures). Lambda@Edge can make network calls, read request bodies (size limited by trigger), use npm packages, and hold module level state across warm invocations (useful for a short lived in memory cache of an external lookup, but never assume consistency across regions/containers). It must reference a published version ARN, $LATEST is rejected, so every update means publish and repoint.

The four trigger points, restated precisely: Viewer Request (every request, before cache check), Origin Request (misses only, before forwarding to origin), Origin Response (misses only, after receiving from origin, before caching), Viewer Response (every request, before returning to viewer). You cannot combine CloudFront Functions and Lambda@Edge on the same viewer phase trigger, but all other combinations across triggers are fine.

The decision rule collapses to: does it need to run on hits and misses (i.e., a viewer trigger)? If yes and it needs network/body/real compute, that's Lambda@Edge at a viewer trigger (rare, and costly since it then fires on every single request including hits); if no, CloudFront Function. If it only needs to run on misses (origin trigger), and needs network/body/complex logic, Lambda@Edge is the only option, CloudFront Functions cannot attach to origin triggers at all. Common CloudFront Function patterns: URL rewrites (SPA routing), canonical redirects, header normalization, simple token inspection using an embedded key, A/B routing via cookie read. Common Lambda@Edge patterns: fetching config/feature flags from an external API, JWT verification requiring a live JWKS fetch, dynamic origin selection per tenant, request body inspection, response body rewriting.

A costly and common mistake: putting a network calling Lambda@Edge function on viewer request. Because that trigger fires on every request including hits, the expensive call happens far more often than intended, reserve network calls for origin request/response, where cache misses naturally throttle the volume, or use module level caching to amortize cost across warm invocations. Also remember: any custom header your edge function adds must be explicitly present in the relevant origin request policy (Level 7) or CloudFront strips it before the origin ever sees it.

Prove it: Ship a CloudFront Function on the viewer request to perform a URL rewrite or add a normalized header, then implement an origin request Lambda@Edge that does something a CloudFront Function cannot (e.g., a network call or request body inspection), and justify the placement of each in writing.

Level 9, Private Content, HTTPS, and Compression.

Capability: You can design and implement private content end to end, correct HTTPS, and edge compression.

Concepts in this level's cluster: signed URLs (single object) vs. signed cookies (multiple objects/whole paths) and trusted key groups; combining edge signing with OAC; HTTPS at the edge (ACM certs must live in us east 1, SNI vs. dedicated IP, viewer/origin protocol policy, minimum TLS version); automatic compression and its cache key interplay via.

Teaching.

Picture a private cinema: the lobby is open to everyone, but the screening room door only opens if a bouncer checks a wrist stamp applied by the box office's official ink roller, and the bouncer keeps a reference pattern locked in a safe to catch forgeries. CloudFront is the bouncer; your app server is the box office; a trusted key group is the safe; the stamp is a set of cookies or a signed query string.

Signed URLs protect one object, the signature lives in the query string. Fine for single downloads, but a page loading dozens of images or video segments would need a signed URL per file. Signed cookies protect an entire path pattern in one shot: your app sets three headers (, for the flexible custom policy variant; replaces for the simpler, less flexible canned policy), and the browser auto attaches them to every subsequent request under that path. Use signed cookies for gated courses, video libraries, multi file sessions; signed URLs for one off, share by link downloads.

Trusted key groups are the current mechanism, replacing the legacy CloudFront key pair tied to the AWS root account (a real operational/security risk). You generate a key pair yourself (RSA 2048 or ECDSA P 256, ECDSA gives smaller, faster signatures where supported), upload only the public key to CloudFront (IAM permissioned, no root needed), bundle it into a key group, and reference that key group on the behavior's "Restrict viewer access" setting. Your app signs with the private key, kept in Secrets Manager or SSM SecureString, never in version control. Key rotation is additive then subtractive: add the new key to the group, deploy new signing code, verify, then remove the old key, removing it first creates a window where valid looking signed cookies are suddenly rejected. Signatures use a CloudFront specific base64 variant: after standard base64 encoding, substitute becomes, becomes, becomes, missing any one substitution silently produces an invalid signature. This all stacks cleanly on OAC (Level 2): direct S3 access still 403s, unsigned CloudFront access 403s, only correctly signed requests reach 200, CloudFront validates the signature before ever touching the origin.

For HTTPS: ACM certificates used with CloudFront must be requested/imported in (N. Virginia), regardless of where your origin or users actually are. This is the single most common HTTPS setup mistake; a cert requested in any other region simply won't appear in CloudFront's certificate dropdown. DNS validation (a CNAME record) is far simpler and faster than email validation. SNI (Server Name Indication) is free and the default, the client states the hostname during the TLS handshake so CloudFront knows which cert to present before the connection completes. Dedicated IP costs materially more and is needed only for genuinely legacy clients without SNI support, essentially never needed for new work. The minimum TLS version / security policy setting bundles a floor TLS version with an allowed cipher list; TLSv1.2 2021 (or stricter) is the current recommended baseline, check current docs, as AWS periodically adds newer policies. Keep viewer protocol policy (HTTP/HTTPS handling between viewer and edge: is friendliest, is strictest) conceptually separate from origin protocol policy (protocol between CloudFront and the origin), for an OAC locked S3 origin this is always HTTPS by construction; for custom origins set both explicitly.

Compression: CloudFront can auto compress with Gzip or Brotli (Brotli typically compresses 20 24% better for text but costs slightly more client side CPU to decompress; enable both so capable viewers get Brotli and everyone else falls back to Gzip). The key mechanical subtlety: when compression is enabled in the cache policy (EnableAcceptEncodingGzip/EnableAcceptEncodingBrotli), CloudFront does not pass the viewer's raw header into the cache key, it normalizes it down to a small canonical set ( / gzip / br / empty), so many slightly different header values from different browsers still collapse into one cached compressed copy. If your origin already pre compresses (sends ), CloudFront caches that body as is and does not double compress; don't manually forward via an origin request policy alongside cache policy compression, CloudFront manages that header automatically and doing both is redundant at best, confusing at worst. Binary formats (JPEG, MP4, already compressed archives) are skipped for compression because there's nothing to gain and CPU would be wasted.

Prove it: Serve a gated asset behind CloudFront signed cookies validated by a trusted key group, attach a custom domain ACM certificate (provisioned in ) with a sane minimum TLS version, and enable Brotli/Gzip compression, verifying that only signed viewers get 200s, the certificate serves your domain, and compressed responses are cached correctly.

Level 10, Observability, Cost, and Whole System Architecture.

Capability: You can run a full diagnosis of a misbehaving distribution, reason about cost levers, and defend architecture decisions at scale.

Concepts in this level's cluster: observability layers (standard logs, real time logs, CloudWatch metrics) and using them to diagnose low hit rate/origin overload; cost drivers (data transfer, requests, invalidations, edge function invocations) and qualitative levers; architectural decisions (origin groups/failover, behavior layering, edge vs origin logic placement, cache key design at scale); a coherent debugging methodology tying, Age, logs, and metrics together.

Teaching.

Think of yourself as the operations lead for a newspaper site whose CDN is the delivery fleet. When it's working, nobody thinks about it. When something breaks, origin melts under a breaking story, a bad cache control header ships, you need three things fast: what's the fleet doing right now, why is it misbehaving, and what's it costing.

Two logging pipelines, two jobs. Standard logs (v2) batch deliver complete request records (dozens of fields, edge location, cache result, TLS details, and more) to S3/CloudWatch Logs/Firehose, typically several minutes delayed. Free to enable; you pay only for the destination. Right tool for forensic analysis, billing reconciliation, long term trend queries via Athena. Real time logs stream a sampled (1 100%) subset of fields to a Kinesis Data Stream within seconds, the right tool for live dashboards and active incident debugging. Billed per million lines plus Kinesis costs; sample low (5 10%) in steady state, crank it up during an incident. Running both simultaneously is normal in production.

CloudWatch metrics: baseline vs. advanced. Every distribution emits free baseline metrics automatically (Requests, TotalErrorRate, /), but these don't distinguish hits from misses. You must explicitly enable advanced metrics per distribution (small fixed monthly cost per metric) to get the ones that actually matter operationally: CacheHitRate (the single most important CDN health signal), OriginLatency (isolates origin side slowness from edge side), and per status breakdowns (, a 403 spike often means a broken signed URL or OAC policy; 504s mean origin timeouts, 502s mean origin crashes). One trap that catches everyone at least once: CloudFront's CloudWatch metrics all land in, regardless of where your traffic actually originates, because CloudFront is a global service. Look anywhere else and you'll find nothing.

Standard logs carry a field, that is the authoritative source of truth for what happened per request, Hit, RefreshHit, Miss, LimitExceeded, CapacityExceeded, Error, Redirect. A healthy distribution shows Hit as the overwhelming majority; if Miss dominates, that's where diagnosis starts.

The debugging runbook for a sudden hit rate drop, internalize this sequence: (1) confirm the drop is real and scoped, is it all behaviors or one, and did request volume also spike (new traffic pattern) or stay flat (config regression)? (2) Query distribution over the recent window in Athena, a Miss jump means the cache is being bypassed; an Error jump means correlate with, origin is failing. (3) Find the worst offending URIs by miss percentage. (4) Inspect the cache key configuration on the implicated behavior, did a cache policy get broadened, is it forwarding not keying correctly? (5) Curl the origin directly and check, //private/ mean the origin just started declaring itself uncacheable, and CloudFront can't override that unless Minimum TTL is set above zero (Level 6's precedence rule again). (6) Check for a cache key explosion, query for the count of distinct cache keys hitting one path; thousands for a single logical resource means fragmentation (Level 5). (7) Correlate with recent deploys, a Cache Control regression, a new edge function, a behavior reorder, or a newly added query string are the four most common root causes. (8) Validate the fix and watch CacheHitRate recover, note that existing cached objects under the old key format don't get evicted automatically; they simply age out or need an invalidation if you need immediate correctness.

Origin groups pair a primary origin with a secondary and a list of trigger status codes (500/502/503/504), CloudFront retries the failed request against the secondary automatically, within the same viewer request, no DNS change needed. This is request scoped failover, complementary to (not a replacement for) Route 53 health check DNS failover, use both: Route 53 makes the regional verdict, origin groups catch in flight requests during the transition. Distinguish origin groups (same content, redundant sources) from multiple behaviors (different content/origins by path).

Cost has five dials, roughly in order of typical dominance: (1) data transfer out, priced per GB, varying sharply by destination region (South America/Australia cost meaningfully more per GB than US/Europe); the highest leverage single lever here is cache hit rate itself, since every recovered percentage point directly cuts origin egress and, as a bonus not even on the CloudFront bill, origin compute cost too. (2) HTTP/HTTPS request counts, can rival egress for API heavy or short segment video workloads; the lever is aggressive caching. (3) Invalidation paths beyond the free monthly allowance, the lever is fingerprinted filenames (Level 6). (4) Edge function invocations, CloudFront Functions are far cheaper per call than Lambda@Edge; the lever is scoping functions to only the behaviors that need them, preferring Functions over Lambda@Edge wherever capability allows, and moving Lambda@Edge logic from viewer triggers to origin triggers whenever it only needs to run on misses. (5) Real time log lines, the lever is sampling rate. A secondary lever worth knowing: Price Class restricts which edge location regions serve your distribution (PriceClass 100 = US/Canada/Europe only, cheapest; PriceClass All includes the pricier South America/Australia regions), if a small fraction of traffic drives a disproportionate share of egress cost, restricting price class trades a little latency for real savings.

A handful of pitfalls that recur constantly in real operations: treating the aggregate CacheHitRate as meaningful on its own (a 70% blended rate could mean one behavior at 97% and another correctly at 0%, always drill into per URI logs before acting); leaving ErrorCachingMinTTL at its default (300s) on dynamic behaviors, which turns a 30 second origin blip into a 5 minute outage by serving the cached error to everyone; invalidating on every deploy "just in case" (fingerprinting eliminates the need entirely); running Lambda@Edge on viewer request for high traffic behaviors (fires on every request including hits, expensive and usually avoidable); and skipping Origin Shield on a globally distributed origin, where independent misses at many different edge locations can hit the origin far more often than the aggregate miss rate implies.

Prove it: Produce an architecture + runbook for a real distribution: a diagram of behaviors/origins/policies/edge functions, an annotated cache hit rate dashboard, a documented procedure for diagnosing a sudden hit rate drop, and a qualitative cost driver analysis with the top three levers to pull.

Glossary.

Accept Encoding, request header naming supported compression formats; CloudFront normalizes it into a small canonical set for the cache key when compression is enabled.

ACM certificate, a TLS cert from AWS Certificate Manager; for CloudFront it must be issued in regardless of origin region.

Age header, response header: seconds since the object was fetched into the serving cache. Grows on hits; near zero on a fresh fetch.

Automatic compression, CloudFront compressing responses (Gzip/Brotli) at the edge before delivery, without requiring the origin to pre compress.

Bucket policy, S3 resource policy; for OAC, grants cloudfront.amazonaws.com scoped to a specific distribution ARN.

Cache behavior, an ordered rule mapping a URL path pattern to a full configuration: origin, protocol policy, methods, cache/origin request/response headers policies, TTLs, edge functions.

Cache busting, forcing a fresh fetch by changing the URL (fingerprinting) or explicitly evicting (invalidation).

Cache fill, CloudFront fetching from origin/REC after a miss and storing the result at the edge.

Cache fragmentation, many distinct, rarely reused cache entries for what's logically one resource, caused by high cardinality cache key components.

Cache hit / miss, served entirely from edge cache  vs. required an upstream fetch.

Cache hit rate, percentage of requests served from cache; the primary CDN health metric.

Cache key, the identifier (hostname + path, plus any configured headers/cookies/query strings) CloudFront uses to look up a cached response.

Cache policy, named object defining cache key dimensions and TTL bounds; replaces legacy forwarded values.

Cache Control, origin/CloudFront header expressing caching directives, (shared cache specific).

Cardinality, number of distinct values an attribute can take; the enemy of hit rate when high and included in the cache key.

CDN, a geographically distributed cache network reducing viewer latency and origin load.

CloudFront Functions, sub millisecond JavaScript compute at every edge, viewer triggers only, no network/filesystem/body access.

Custom origin, any non S3 HTTP(S) origin: ALB, EC2, on prem, third party API.

Data transfer out, the dominant CloudFront cost line: bytes delivered to viewers, priced by destination region/volume.

Default cache behavior, the mandatory catch all, always evaluated last.

Distribution, the top level CloudFront resource; specifies origins, behaviors, domain, certs, logging.

Edge location / POP, a physical CloudFront cache site close to viewers; 750+ globally.

ErrorCachingMinTTL, how long CloudFront caches error (4xx/5xx) responses from origin; default can turn a brief origin blip into a longer outage if set high.

Fingerprinted filename, a content hash embedded filename (app.a3f92c.js); the preferred cache busting strategy over invalidation.

Forwarded values (legacy), the pre policy model that conflated cache key inclusion with origin forwarding.

Invalidation, API call flushing cached paths (single or wildcard) before their TTL expires; wildcards count as one billed path regardless of files evicted.

Lambda@Edge, full Lambda functions (Node.js/Python) deployed in us east 1, replicated to RECs, supporting all four triggers, network calls, and body access.

Managed policy, an AWS maintained cache/origin request/response headers policy (e.g., CachingOptimized, AllViewer, SecurityHeadersPolicy).

Minimum/Default/Maximum TTL, the floor/fallback/ceiling CloudFront applies when reconciling with origin cache headers.

Origin, the authoritative content source: S3, custom HTTP, ALB, etc.

Origin Access Control (OAC), current mechanism locking an S3 origin to CloudFront only access via SigV4 signing and a scoped bucket policy.

Origin Access Identity (OAI), legacy predecessor to OAC; still functional but deprecated for new use.

Origin group, primary + secondary origin pairing with automatic request scoped failover on configured status codes.

Origin request policy, named object controlling additional forwarding to origin beyond the cache key, without affecting the key.

Origin Shield, optional extra caching tier between RECs and origin, concentrating miss traffic to protect the origin.

Path pattern, glob style string (, only) matching viewer paths to a cache behavior.

Price class, distribution setting restricting which edge location regions serve traffic, trading reach for cost.

Real time logs, near instant sampled log delivery to Kinesis, for live debugging.

Regional edge cache (REC), mid tier cache between edge locations and origin; 15 globally, larger than edge POPs.

Response headers policy, named object injecting/overriding/removing outbound headers (CORS, security headers) at the edge, no effect on cache key or origin.

Signed cookie, three cookies (/, ) gating access to a path pattern.

Signed URL, a single object access grant embedded in the query string.

SNI, free TLS extension letting one IP serve multiple domains' certs; the CloudFront default.

Standard logs (v2), complete, batch delivered access logs to S3/CloudWatch/Firehose, several minutes delayed.

s maxage, Cache Control directive targeting shared caches specifically, overriding for CDNs while browsers use.

Trusted key group, CloudFront native container of public signing keys, replacing legacy root account key pairs, used to validate signed URLs/cookies.

TTL, how long CloudFront treats a cached object as fresh before revalidating or refetching.

Viewer / viewer request / viewer response, the requesting client, and the two trigger phases (of four) that fire on every request including cache hits.

Origin request / origin response, the two trigger phases that fire only on cache misses.

X Cache header, CloudFront's per response diagnostic.

x edge result type, the standard log field equivalent of, used for aggregate log analysis (Hit/Miss/RefreshHit/Error/LimitExceeded/CapacityExceeded/Redirect).


Part 5. What A Cdn Is And The Distribution.

What a CDN Is and the Distribution.
The edge is just a cache with a global address book: CloudFront sits between your viewers and your origin, serving stored copies from the nearest edge location so neither latency nor your origin bill climbs with audience size.

Tier: Beginner Lesson handle: Create a distribution in front of a public S3 static site, hit the URL, and watch the response header flip from to on the second request.

Intuition.

Imagine you run a library with one branch in Oregon. A reader in London wants a book. The only copy is in Oregon, so the librarian ships it across the Atlantic, slow, expensive. The reader in Tokyo wants the same book, another transatlantic leg. Now imagine you pre position copies of popular books in 400 local branches worldwide. London pulls from a London shelf. Tokyo pulls from a Tokyo shelf. Oregon is only contacted when a local branch doesn't have the book yet.

That is a CDN. AWS CloudFront is that network of local branches. Each branch is called an edge location (or point of presence, POP). Your actual web server or S3 bucket is the origin, the Oregon headquarters that holds the authoritative copy. The viewer is whoever requested content: a browser, a mobile app, a curl command.

The first time a viewer in London requests image.jpg, the nearest edge location doesn't have it yet, a cache miss. It asks the origin, gets the file, stores a copy, and serves it. The second London viewer who asks for image.jpg gets the locally stored copy in milliseconds, a cache hit. The origin was never contacted again.

Two things that mental model buys you immediately:
Latency: A cache hit from a nearby POP is dramatically faster than a round trip to your origin, which might be in a different continent.
Origin offload: If 10,000 London viewers want the same image, the origin only receives the first request; the next 9,999 are served entirely by the edge. Your origin bill and your origin capacity requirements shrink.

Everything else in CloudFront, TTLs, cache behaviors, edge functions, signed URLs, is an elaboration on this one idea.

What's actually happening.

The global edge network.

CloudFront operates over 750 edge locations across more than 100 cities in 50+ countries (check the CloudFront features page for the current count, it grows regularly). Beyond edge locations, there are also regional edge caches (RECs): roughly 15 larger intermediate caches that sit between edge locations and your origin. A request that misses the edge location may still hit the regional edge cache before touching the origin. Rung 3 covers this two tier hierarchy in depth; for now it is enough to know the hierarchy exists.

DNS does the routing. When a viewer resolves your CloudFront domain name, AWS's Anycast based DNS infrastructure returns the IP address of the edge location that can best serve the request, usually the one with the lowest latency to the viewer. The viewer never knows which physical location it reached; it just gets a fast response.

The distribution.

The top level resource in CloudFront is the distribution. A distribution captures:
Which origin (or origins) hold the authoritative content
Rules about what gets cached, for how long, and how the cache key is constructed
The assigned domain name CloudFront generates for you
Optional custom domain names and TLS certificates (covered in a later rung)

When you create a distribution, CloudFront assigns it a domain like d1abc2defghi34.cloudfront.net. This is a stable DNS name, your viewers can use it immediately. Behind that name, every edge location in the world is ready to serve content for your distribution.

The request lifecycle (simplified).

The response headers that come back to the viewer tell you exactly which branch of this tree fired.

The X Cache header.

CloudFront adds an response header to every response. Its value tells you where the content came from:

You will also see an Age header on hits, which reports how many seconds ago the object was fetched and stored. on a hit means the edge just freshly fetched it. means it has been sitting in the edge cache for 847 seconds.

Why the first request is always a Miss.

Edge caches are cold when a distribution is first deployed. They warm up lazily, an edge location only fetches content the first time a viewer in its region asks for it. This is by design: CloudFront doesn't pre warm edges for every possible URL. As traffic grows geographically, more edges fill up. For this lesson, you just need one miss followed by one hit from the same edge, which you can demonstrate with two back to back requests from the same machine.

The workflow (copy this).

This workflow uses the AWS Console and a publicly accessible S3 bucket configured as a static website. If you already have a public HTTP server, you can use it as the origin instead, the distribution setup steps are the same.

Step 1, Create and configure the S3 static website origin.
Open the S3 console.
Create a new bucket. Uncheck "Block all public access" (you need the bucket to be publicly readable for this lesson; rung 2 shows you how to make it private again using OAC).
After the bucket is created, go to Properties becomes scroll to Static website hosting becomes click Edit becomes enable it becomes set index.html as the index document becomes save.
Go to the Objects tab and upload a small HTML file named index.html. Minimal content is fine:
Go to Permissions becomes Bucket policy becomes paste the following, replacing:
From the Properties becomes Static website hosting section, note the Bucket website endpoint, it looks like. Open it in a browser and confirm your page loads. This is your origin URL.
Important: Use the S3 website endpoint (ending in ) as the CloudFront origin, not the S3 REST API endpoint (ending in ). The website endpoint serves index documents and error pages correctly; the REST endpoint behaves differently.

Step 2, Create the CloudFront distribution.
Open the CloudFront console and click Create distribution.
In Origin domain, paste your S3 website endpoint URL (drop the prefix, paste just the hostname, e.g., ).
Under Origin protocol, select HTTP only (S3 website endpoints don't support HTTPS directly).
Under Viewer protocol policy, choose Redirect HTTP to HTTPS, CloudFront can enforce HTTPS between viewers and the edge even if the origin only speaks HTTP.
Under Cache policy, leave the default (CachingOptimized) for now.
In Settings becomes Default root object, type index.html.
Leave everything else at defaults.
Click Create distribution.

CloudFront will show your new distribution with status Deploying. It typically takes a few minutes to propagate the configuration to all edge locations globally. Wait until the status shows Enabled / the Last modified timestamp appears.
Copy the Distribution domain name, it looks like d1abc2defghi34.cloudfront.net. This is your CDN URL.

Step 3, Observe the cache Miss, then the Hit.

Open a terminal and run two consecutive requests, inspecting only the relevant headers:

Replace d1abc2defghi34.cloudfront.net with your actual distribution domain.

Expected output, first request:

Expected output, second request:

The means the edge cached the object 3 seconds ago (when the first request fetched it from the origin). Every subsequent request from any viewer routed to the same edge location will be a hit, with the age counter incrementing, until the TTL expires.

Step 4, Optional: simulate two geographies.

If you have access to a VPS or cloud shell in a different region (AWS CloudShell in another region works well), run the same two request sequence from there. The first request from the new region will be another Miss, that edge location has never seen this content. The second will be a Hit. This demonstrates that caches are per edge: a hit in London tells you nothing about the state of the Tokyo edge.

Produce the artifact.

After completing the workflow, you should be able to produce the following checklist from memory. Fill it in:

If you can fill in every row from memory, especially the vocabulary check, you have the foundation every later rung builds on.

Pitfalls.

Pitfall 1, Using the S3 REST endpoint instead of the website endpoint.

Symptom: CloudFront returns an XML NoSuchKey error or fails to serve index.html when you request the root path.

Cause: The S3 REST endpoint (bucket.s3.amazonaws.com) does not serve index documents. Only the website endpoint does.

Fix: In the CloudFront origin settings, use the website endpoint hostname, not the REST API hostname.

Pitfall 2, The distribution is still "Deploying" when you test.

Symptom: curl times out, or you get a CloudFront error page, or X Cache never appears.

Cause: Configuration changes propagate to all edge locations worldwide, which takes several minutes. Testing before propagation is complete produces unreliable results.

Fix: Wait until the console shows the distribution as Enabled with a Last modified timestamp before testing.

Pitfall 3, Always seeing "Miss from cloudfront".

Symptom: Every request returns, even after dozens of requests.

Common causes:
Your origin is returning a or header. CloudFront respects these headers and will not cache the response.
You are using a cache policy that sets a minimum TTL of 0, and the origin's headers instruct no caching.
Your requests include a header, some browser developer tools inject this when "Disable cache" is checked. Test with curl, not a browser with dev tools open.

Fix: Check what your origin actually returns by fetching it directly with and inspecting the header. For S3 static website content with no explicit metadata set, S3 typically returns no header, which lets CloudFront apply its default TTL. If you do see, update the object's metadata in S3.

Pitfall 4, Expecting the edge to be warm globally after one hit.

Symptom: A viewer in Australia still gets a Miss after you confirmed a Hit from your US machine.

Cause: Edge caches are independent per location. A hit at the US East edge tells you nothing about the AU Southeast edge, it has never seen the request.

Fix: This is expected behavior, not a bug. Caches warm lazily per edge as real traffic arrives. If you need to pre warm content proactively, you would need to generate requests from each target region or use a warming strategy (out of scope for this rung).

Pitfall 5, Confusing the distribution domain with the origin domain.

Symptom: You test the origin URL directly, confirm the file loads, then test the CloudFront URL and see different or stale content, or vice versa.

Cause: The CloudFront domain and the origin domain are completely separate. CloudFront may be caching a previous version of a file while the origin has been updated.

Fix: Always test via the CloudFront domain when debugging CDN behavior. Direct origin access is useful only to confirm the origin is healthy. In production (rung 2), you will lock down the origin so it can only be reached through CloudFront.

Terms used.

CDN (Content Delivery Network)
A geographically distributed network of cache servers designed to serve content to viewers from a location physically close to them, reducing latency and reducing load on the origin.

Edge location (Point of Presence, POP)
A single physical data center in the CloudFront network where content is cached and served to nearby viewers. CloudFront has 750+ globally. DNS routes each viewer to the edge location best positioned to serve them.

Regional edge cache (REC)
A larger intermediate cache tier that sits between edge locations and the origin. Roughly 15 exist globally. Content evicted from a smaller edge location may still be found at the REC before the origin is contacted. Covered in depth in rung 3.

Origin
The authoritative source of content for a CloudFront distribution. This can be an S3 bucket, an S3 static website endpoint, an Application Load Balancer, an API Gateway endpoint, or any publicly reachable HTTP server. CloudFront fetches content from the origin on a cache miss.

Viewer
Any HTTP client that sends requests to the CloudFront distribution domain, browsers, mobile apps, CLI tools, other services.

Distribution
The top level CloudFront resource. It maps a CloudFront assigned domain name to one or more origins, and carries all the configuration for how requests are handled, cached, and routed.

domain
The stable domain name AWS assigns to each distribution (e.g., d1abc2defghi34.cloudfront.net). All edge locations answer for this domain. You can later alias a custom domain to it via Route 53 and a certificate.

Cache miss
A request for which the edge location has no valid cached copy. The request is forwarded upstream (to the REC or origin) to fetch the content.

Cache hit
A request for which the edge location has a valid cached copy. The content is served locally without contacting the origin.

header
A response header that CloudFront appends to every response, indicating where the content was served from, or.

Age header
A standard HTTP response header that reports how many seconds ago the cached response was stored at the serving cache layer. Absent on a miss (or 0); increases with time on subsequent hits.

Cache key
The identifier CloudFront uses to look up whether a cached copy of a response exists. By default it is the full URL path. Rung 5 explains how the cache key model is the single most important performance lever in CloudFront.

Going deeper.

You now know the viewer becomes edge becomes origin flow and can prove caching is happening by reading. The one gap in this picture: in this lesson, both the CloudFront distribution and the S3 bucket are public. Anyone who discovers the origin URL bypasses CloudFront entirely, they get uncached responses, and they can hit your origin directly even if you want to restrict it.

Rung 2, Origins and Securing S3 with OAC closes that gap. You will make the S3 bucket completely private, configure an Origin Access Control (OAC) policy so only CloudFront can read from it, and verify the lockdown by confirming that a direct request to the S3 URL is rejected with while the CloudFront URL still works. This is the first configuration step every production distribution needs.

Sources consulted while writing this lesson:
How CloudFront delivers content, Amazon CloudFront Developer Guide
CloudFront Points of Presence, AWS CloudFront Features
Troubleshoot X Cache: Miss from CloudFront, AWS re:Post
Use CloudFront to serve a static website hosted on Amazon S3, AWS re:Post


Part 6. Origins And Securing S3 With Oac.

Origins and Securing S3 with OAC.
Lock the warehouse door: production origins are private, reachable only through CloudFront, never directly.

Tier: Beginner Lesson handle: Convert the rung 1 public bucket to a private bucket fronted by OAC: block all public access, attach the generated bucket policy, and confirm the.cloudfront.net URL still serves content while the direct S3 URL now returns 403.

Intuition.

In rung 1 you built a CloudFront distribution pointed at a public S3 bucket. That setup works, but it has a critical gap: anyone who discovers your bucket's direct URL, something like, can bypass CloudFront entirely. They skip your caching, your future security headers, your signed URL enforcement, your WAF rules. The CDN becomes a polite suggestion, not a gate.

Think of it like a warehouse with a loading dock (CloudFront) and a side door (S3's public URL). You've trained your customers to use the loading dock, but the side door is still unlocked. Anyone with a map can walk in.

Origin Access Control is the deadbolt on that side door.

Here is the mental model: S3 knows how to check a bucket policy before handing out any object. OAC teaches CloudFront to sign every request it makes to S3, signing it with AWS Signature Version 4 (SigV4), the same cryptographic scheme used everywhere in AWS. You then write a bucket policy that says "only accept requests signed by the CloudFront service on behalf of this specific distribution." S3 checks the signature, sees it came from CloudFront, and serves the object. Any request that arrives without that signature, a browser hitting the bucket URL directly, a curl call, a misconfigured tool, gets a 403 Access Denied. The loading dock is now the only way in, because the side door has been deadbolted from the inside.

That is all OAC is. Everything else in this lesson is the mechanics of setting it up.

What's actually happening.

The four origin types.

Before locking anything down, you need to know what kinds of origins exist, because the lockdown mechanism differs by type, and one common variant does not support OAC at all.

S3 bucket (REST API endpoint)
This is the default when you point CloudFront at an S3 bucket using the console's bucket picker. The origin domain looks like or. CloudFront talks to S3 over the S3 REST API. This is the type that supports OAC. It is what you almost certainly have from rung 1.

S3 static website endpoint
A different mode: you enable S3's "static website hosting" feature, which gives you an endpoint like. This endpoint supports index document and error document routing that the REST API does not natively support (e.g., resolving to without a trailing slash redirect game). The tradeoff is significant: S3 website endpoints do not support OAC. They also do not support HTTPS. If you use one as a CloudFront origin, you must treat it as a custom HTTP origin and you cannot cryptographically lock down the bucket, only obscurity (keeping the URL quiet) is available. For most modern use cases, the REST API endpoint with OAC is the right choice; directory index behavior can be replicated at the edge with a CloudFront Function (covered in rung 8).

Custom origin (HTTP/HTTPS server)
Any HTTP or HTTPS endpoint that is not S3: an Application Load Balancer fronting your backend servers, an EC2 instance, an on premises server, a third party API. CloudFront fetches from these just as a browser would. Lockdown for custom origins is a different topic, typically IP allowlisting, custom headers verified by the origin, or AWS WAF, and is not covered in this rung.

Other AWS service origins
CloudFront has first class support for a handful of other AWS services as origins: Lambda Function URLs, AWS Elemental MediaStore, MediaPackage v2. OAC supports all of these as well, using the same SigV4 mechanism, but with slightly different bucket/resource policy syntax on the origin side. This rung focuses on S3, which is by far the most common case.

OAC vs OAI, why this matters.

You may encounter the term Origin Access Identity (OAI) in older tutorials, existing distributions, or exam prep material. OAI was the previous mechanism for restricting S3 access to CloudFront. It worked by creating a special IAM like principal and granting it access in the bucket policy.

OAI is now legacy. AWS recommends OAC for all new distributions. The reasons are concrete:
OAI does not support AWS Signature Version 4, which is required in some regions and for some S3 operations (notably POST).
OAI does not work in AWS regions that launched after a certain point (roughly late 2022 onward). OAC works in all current and future regions.
OAI does not support SSE KMS (S3 objects encrypted with a KMS key). OAC does, with an additional KMS key policy grant.
OAI cannot be used with Lambda Function URLs, MediaStore, or MediaPackage. OAC can.

If you are inheriting a distribution that uses OAI, plan to migrate it. This rung teaches you OAC, do not set up new distributions with OAI.

How OAC authentication works under the hood.

When OAC is enabled on an origin, CloudFront intercepts the outbound request it is about to make to S3 and signs it using SigV4. The signing uses CloudFront's own AWS credentials (the cloudfront.amazonaws.com service principal), not your IAM user or role. The signature covers the request method, the S3 bucket path, a timestamp, and a hash of the request body.

S3 receives the signed request and evaluates its bucket policy. The policy you attach says:
Principal: cloudfront.amazonaws.com (the CloudFront service, not a specific IAM user)
Condition: must equal the ARN of your specific distribution

The SourceArn condition is important. Without it, any CloudFront distribution in any account could access your bucket, not just yours. The condition pins the grant to your distribution only.

If a request arrives without a valid SigV4 signature from CloudFront, a direct browser request, a curl, anything, it does not have that signature, so S3 evaluates it against the bucket policy, finds no matching allow statement, and returns 403.

The same object requested two ways: through CloudFront it arrives signed and matches the bucket policy; requested directly it carries no signature and S3 rejects it.

The "block all public access" switch.

S3 has a bucket level setting called Block Public Access with four sub controls. When you enable all four, S3 refuses to evaluate any bucket ACL or policy statement that would grant public access, even if such a statement exists in the policy. This is a belt and suspenders safety net on top of the bucket policy.

For a private origin setup you want all four block public access controls enabled. This prevents accidental future policy edits from re opening the bucket publicly. The OAC bucket policy grant still works despite these controls being on because it grants access to a specific AWS service principal, not to the public ( principal).

The workflow (copy this).

This procedure picks up from rung 1. You have an existing distribution pointed at a public S3 bucket. You will make the bucket private, wire OAC, and verify.

Step 1, Open your distribution in the console.
Go to the CloudFront console.
Click your distribution to open it.
Click the Origins tab.
Note the origin domain, it should look like. Confirm it is the REST API endpoint, not a website endpoint. (If it ends in, see the Pitfalls section.)

Step 2, Edit the origin to add OAC.
On the Origins tab, select your origin row and click Edit.
Under Origin access, you will see three options:
Public (current setting from rung 1)
Origin access control settings (recommended)
Legacy access identities (OAI, do not choose this)
Select Origin access control settings (recommended).
Click Create new OAC. A modal appears.
In the modal:
Name: give it a descriptive name, e.g.
Description: optional, but useful.
Signing behavior: leave as Sign requests (recommended). This is the default and is what you want, every request CloudFront makes to S3 will be signed.
Signing protocol: leave as AWS Signature Version 4 (the only option).
Click Create in the modal. The OAC is now created and selected.
Back on the origin edit page, your new OAC should appear in the dropdown.
Click Save changes.

The console will display a yellow banner: "You must update the S3 bucket policy." It will show you a policy snippet, keep this tab open.

Step 3, Copy the bucket policy from the console.

The console generates the correct policy for you. It will look like this (with your real values substituted):

Click Copy policy in the console banner. Do not hand type this, the distribution ID in the SourceArn condition is easy to mistype.

Step 4, Apply the bucket policy in S3.
Open the S3 console in a new tab.
Click your bucket name.
Go to the Permissions tab.
Under Bucket policy, click Edit.
Paste the policy you copied. If the bucket already has a policy, merge carefully, the OAC statement can coexist with other statements, just add it to the Statement array.
Click Save changes.

Step 5, Block all public access.

While you are on the Permissions tab:
Scroll up to Block public access (bucket settings).
Click Edit.
Check all four boxes:
Block all public access
Block public access granted through new ACLs
Block public access to buckets and objects granted through any access control lists
Block new public bucket or access point policies
Block public and cross account access to buckets and objects through any public bucket or access point policies
Click Save changes and type confirm when prompted.

The bucket is now private. Direct public access is blocked at the S3 layer regardless of any policy statement.

Step 6, Verify via the CloudFront URL.
In the CloudFront console, find your distribution's Domain name, something like d1234abcd.cloudfront.net.
Open in a browser.
You should see your content served normally.
Open DevTools becomes Network becomes click the response becomes look for the header. You will see either or (from rung 1, a miss is fine, you are just confirming the distribution still works).

Step 7, Verify the direct S3 URL is now locked.
Construct the direct S3 URL for your object. It looks like:
Open this URL in a browser or run:
You should receive an HTTP 403 Access Denied. In the browser you will see an XML error body from S3 saying.

That 403 is your proof that the deadbolt is set. The warehouse side door is locked.

Step 8, Wait for deployment if needed.

CloudFront changes propagate to edge locations over a few minutes (typically 1, 3 minutes for origin configuration changes, though it can occasionally take longer, check current docs for authoritative propagation time guidance). If the CloudFront URL returns a 403 immediately after saving, wait a minute and try again. Use the distribution's Status column in the console, it changes from "Deploying" to "Enabled" when the change has fully propagated.

Produce the artifact.

After completing the workflow, you should be able to fill in this verification checklist:

The bucket policy itself is the primary artifact. Keep a copy of it in your project, when you create a second distribution or automate bucket creation with IaC later, you will need to know what the policy looks like. Here it is again annotated:

(Remove the comments before saving in S3, JSON does not support comments.)

Pitfalls.

Pitfall 1: The origin domain is a website endpoint, not a REST endpoint.

Symptom: You do not see the "Origin access control settings" option in the console when editing the origin, or OAC is grayed out.

Cause: Your origin domain ends in instead of s3.REGION.amazonaws.com. This is the S3 static website endpoint, which is a custom HTTP origin in CloudFront's model and does not support OAC.

Fix: In the CloudFront origin settings, change the origin domain to the REST API form. You may need to disable S3 static website hosting if you enabled it. Be aware that you will lose automatic index document resolution (e.g., becomes ) that the website endpoint provides, you can replicate this with a CloudFront Function later (rung 8).

Pitfall 2: Saved the policy but forgot to block public access, bucket is still open.

Symptom: Adding the OAC policy did not break direct S3 access. The direct URL still returns your content.

Cause: The bucket still has a public ACL, a statement in the bucket policy, or Block Public Access controls are not all enabled. The OAC policy statement is an allow, not a deny, it does not remove existing public access.

Fix: Go to the Permissions tab. Enable all four Block Public Access controls. Then audit your bucket policy and remove any statement that grants public access (a principal of or ). The OAC statement should be the only allow.

Pitfall 3: Policy applied but the SourceArn condition has a typo.

Symptom: After applying the policy, the CloudFront URL returns 403 (not the S3 direct URL, your distribution itself cannot reach S3).

Cause: The distribution ID in the SourceArn condition does not match. This can happen if you hand typed the policy instead of using the console's copy button.

Fix: Go to the CloudFront console, copy your distribution ID (it starts with E), and compare it character for character against the ARN in your bucket policy. They must match exactly. Use the console's copy policy flow next time.

Pitfall 4: Applied the policy but forgot to save the distribution origin change.

Symptom: You created an OAC and attached it to the origin, but the distribution is still in "Deploying" and the change does not seem to have taken effect, or you navigated away without saving.

Cause: The origin configuration change was not saved before you left the page.

Fix: On the origin edit page, always explicitly click Save changes before navigating away. Verify in the Origins tab that the origin now shows "Origin access control" in the access column, not "Public".

Pitfall 5: Distribution is still Deploying, changes appear to have no effect.

Symptom: You applied all changes but the CloudFront URL still returns 403, or the S3 URL is still accessible.

Cause: CloudFront propagates configuration changes to hundreds of edge locations asynchronously. This typically takes a few minutes but can occasionally take longer.

Fix: Wait. Check the Status column in the CloudFront distributions list. When it reads "Enabled" (not "Deploying"), the change has propagated. Do not re apply changes while the distribution is still deploying, it will just restart the propagation.

Pitfall 6: Missing on the Resource ARN.

Symptom: The bucket policy appears correct but CloudFront gets 403 from S3. Or you get an error when saving the policy: "Action does not apply to resource."

Cause: The Resource ARN is (pointing at the bucket itself) instead of (pointing at objects in the bucket). is an object level action, not a bucket level action.

Fix: Add at the end of the Resource ARN. The bucket ARN alone is correct only for bucket level actions like.

Pitfall 7: Applying OAC to the wrong origin in a multi origin distribution.

Symptom: You have multiple origins configured. One of them is an S3 bucket and another is a custom origin (ALB, etc.). You accidentally set OAC on the wrong origin.

Fix: In the Origins tab, each row shows the origin domain and its access setting. Verify that OAC is on the S3 origin specifically and that the custom origin is set to its own appropriate access method. OAC does not apply to ALB or other custom origins.

Terms used.

Origin
The server or service that CloudFront fetches content from when it does not have a cached copy. The source of truth for all content.

S3 REST API endpoint
The default S3 origin URL format (bucket.s3.region.amazonaws.com). Supports OAC, HTTPS, and all modern features. Distinct from the website endpoint.

S3 static website endpoint
An alternative S3 origin mode  that adds index/error document routing but loses OAC support and HTTPS.

Custom origin
Any HTTP/HTTPS origin that is not S3 with OAC: an ALB, EC2, Lambda function URL (also supports OAC separately), on premises server, or third party service.

Origin Access Control (OAC)
The current AWS recommended mechanism for restricting S3 (and other supported origin types) access to a specific CloudFront distribution. Uses SigV4 request signing and bucket policies.

Origin Access Identity (OAI)
The legacy predecessor to OAC. A virtual IAM principal attached to a distribution. Still functional on existing setups but deprecated; do not use for new configurations.

AWS Signature Version 4 (SigV4)
The cryptographic signing scheme AWS uses to authenticate API requests. OAC causes CloudFront to sign every request to S3 with SigV4 using CloudFront's service credentials.

Service principal
An AWS service identifier used as the Principal in an IAM or resource policy statement. For CloudFront, the service principal is cloudfront.amazonaws.com. Unlike an IAM user or role ARN, no account ID appears in the Principal field, but the condition pins the grant to your specific account and distribution.

AWS:SourceArn condition
An IAM policy condition key that restricts a permission grant to requests originating from a specific AWS resource ARN. In the OAC bucket policy, it restricts to requests forwarded by your specific CloudFront distribution.

Block Public Access
S3's bucket level (and account level) safety mechanism that prevents any policy or ACL from granting public access, even if such a statement is accidentally written. Compatible with OAC grants because those grant access to a service principal, not the public.

403 Access Denied
The HTTP status code S3 returns when a request lacks authorization. After OAC lockdown, direct S3 URL requests receive this response. This is the expected, desired result.

Going deeper.

What to study next:
CloudFront Functions and Lambda@Edge (rung 8): With OAC and a REST API origin, you lose the S3 website endpoint's index document routing. A small CloudFront Function at the viewer request trigger can rewrite to before the request ever reaches the origin, giving you the best of both worlds.
SSE KMS with OAC: If your S3 objects are encrypted with a KMS Customer Managed Key (CMK), CloudFront needs permission to call on that key in addition to the bucket policy. You add a statement to the KMS key policy granting the cloudfront.amazonaws.com service principal the action (with the same condition). Check current AWS docs for the exact key policy syntax, as it has evolved alongside OAC.
Infrastructure as Code: In production, you should never configure OAC by hand. In CloudFormation, OAC is the resource type. In Terraform, it is aws cloudfront origin access control. The bucket policy can then be constructed from the distribution's ARN output, avoiding the copy paste pitfall.
Account level Block Public Access: Beyond bucket level Block Public Access, AWS offers an account level Block Public Access setting that applies to all buckets in the account. If your account has this enabled (it should, for most production accounts), individual bucket settings are irrelevant, public access is blocked everywhere. Check your account settings under S3 becomes Block Public Access (account settings).

Bridge to rung 3:

You now know that all content flows through CloudFront, the deadbolt is set. Rung 3 goes inside that flow: once a viewer request arrives at an edge location, what exactly happens before CloudFront either serves from cache or reaches back to your now private S3 origin? The answer involves a two tier cache hierarchy and four named lifecycle phases, and understanding those phases is what lets you hook into the right place at the right time, for TTL control, header manipulation, and edge compute.


Part 7. The Request Flow And X Cache.

The Request Flow and Reading X Cache.
Diagnostic foundation: Read two headers, X Cache and Age, to know exactly where CloudFront served a response from and how long ago it was cached.

Tier: Novice Lesson handle: Trace a single object through the flow: force a cold cache, capture the first  and second  responses, then document where in the flow the object was served from and how Age increments between requests.

Intuition.

Picture a chain of grocery stores. Your neighborhood has a small corner store that only stocks the most popular items. Behind it, serving several neighborhoods, sits a mid size regional warehouse that stocks a much wider range. And behind that, far away, is the main supplier's distribution center, the source of truth.

When you walk into the corner store and ask for something it stocks, you get it instantly. If the corner store is out of stock, it calls the regional warehouse. If the warehouse also doesn't have it, the warehouse calls the distribution center. In every case, what comes back from the distribution center gets cached at both the warehouse and your corner store, so the next person who asks gets it locally.

CloudFront works exactly like this chain:
Edge location (POP), the corner store. Close to you, small cache, fastest possible response.
Regional edge cache (REC), the mid size warehouse. Fewer of them globally, much larger cache, still faster than the origin.
Origin, the distribution center. Your S3 bucket, ALB, or custom server. This is where truth lives.

When a viewer requests an object that is new or expired from every level, it travels all the way to the origin. That round trip is a cache miss. When a viewer requests the same object shortly after, the edge location serves it without leaving its own memory. That is a cache hit. The header tells you which of these happened, and Age tells you how fresh the cached copy is.

What's Actually Happening.

The two tier cache hierarchy.

CloudFront deploys two distinct layers between viewers and your origin.

Edge POPs are the outermost layer. There are more of them, spread across hundreds of cities worldwide, but their caches are smaller, so less popular content falls out of them more quickly. Every viewer request lands here first.

Regional edge caches (RECs) sit one tier inward. There are fewer of them, roughly a dozen globally at the time of writing, check current docs for the exact count, but each has a substantially larger cache. They act as a backstop: when the edge POP doesn't have an object, it checks the nearest REC before going all the way to the origin. This dramatically reduces origin traffic for content that is moderately popular or has been recently evicted from a POP.

What this means in practice: a miss at the edge POP is not necessarily a miss at the whole CloudFront network. The object may already be cached at the REC from another region's POPs serving the same content. In that case, CloudFront still returns in the header (because the edge POP's cache was not hot), but the response time will be noticeably faster than a true origin fetch. The header describes the edge POP's perspective, not the REC's.

Origin Shield (optional third tier).

For completeness: AWS offers Origin Shield, an optional additional caching layer that sits in front of your origin and behind the RECs. It concentrates all cache miss traffic from every REC into a single point before hitting your origin, further reducing origin load. You configure it per origin and pay separately for it. Origin Shield is not the same as a REC, it is opt in, you choose which AWS region hosts it, and its primary purpose is origin protection, not latency reduction. Rung 2 set up your origin as private; Origin Shield is the next step in hardening that origin against traffic spikes. Check current docs for pricing and supported regions.

Origin Shield is a field on the origin's own config, not a separate resource:

The four lifecycle phases.

Every object that flows through CloudFront passes through four distinct phases. Later rungs (edge compute, headers policies) hook into these phases, so internalizing them now saves confusion later.

Phase 1, Viewer Request. The edge POP receives the HTTP request from the viewer. CloudFront evaluates the cache key (URL, any configured query strings, headers, cookies, more on this in rung 5) to look up whether a valid cached copy exists. If the cache key matches a fresh object, execution jumps straight to Phase 4. If not, the edge POP proceeds to Phase 2.

Phase 2, Origin Request. The edge POP (or REC acting on its behalf) prepares and sends a request to your origin. This phase only executes on cache misses. The request CloudFront sends to the origin can differ from the viewer's request, it can strip headers, normalize query strings, or add headers, controlled by the origin request policy you configure. This is the phase where Lambda@Edge can rewrite the request, add auth headers, or choose a different origin altogether.

Phase 3, Origin Response. The origin returns a response. CloudFront inspects the response's caching directives (, Expires) to decide whether and for how long to cache the object. It stores a cacheable object at the REC and at the edge POP. This is also where Lambda@Edge can modify the response before it is cached, changing a header here affects every viewer who gets a cache hit, not just the viewer who triggered the miss.

Phase 4, Viewer Response. CloudFront returns the response to the viewer. This phase always executes. The response includes and Age headers that tell you what happened in the phases above.

What X Cache actually means.

is a non standard header CloudFront adds to every response it sends to the viewer. Its value is always from the edge POP's perspective.

You will see other values in CloudFront's standard access logs (fields like can include LimitExceeded, CapacityExceeded, LambdaGeneratedResponse) but in the response header is the value you read in real time from a browser or curl.

The Age header.

Age is a standard HTTP header (RFC 7234) that tells you, in seconds, how long the cached object has been sitting in the cache since it was fetched from the origin. CloudFront populates it on cache hits.
on a hit means the object was just fetched and cached moments ago (often seen on the very first hit after a miss).
means the object has been in cache for about 64 minutes.
No Age header (or ) on a miss is expected, the response is fresh from the origin.

Age lets you calculate remaining freshness: if the object's and Age is, the object will stay fresh for another seconds before CloudFront must revalidate or re fetch.

Why miss latency varies.

Not all misses are equal. The response time you observe on an can range from tens of milliseconds (REC hit, object was cached at the regional tier) to hundreds of milliseconds (full origin fetch from the other side of the world). The header does not distinguish these cases. If you need that precision, look at CloudFront's real time logs, which include and the time to first byte fields. For everyday debugging, the X Cache + Age combination is usually enough.

The Workflow (copy this).

This procedure assumes you have a CloudFront distribution serving at least one cacheable file, set up in rung 1 or 2. Use any static file, an image or a CSS file with a meaningful header works best. If your origin sends or, the results will not demonstrate caching; configure the origin to send or use CloudFront's default cache behavior TTL (check current docs for defaults).

1. Identify a test URL.

Pick a specific file URL through your distribution, for example:

2. Force a cold cache with a cache buster.

Appending a unique query string ensures you are hitting a cache key CloudFront has never seen, guaranteeing a miss. (This only works if your cache policy does not forward query strings, if it does, use a different object name instead.)

3. Record the first response headers.

You should see something like:

No Age header (or ). The request went to your origin. Phases 1, 2, 3, and 4 all executed.

4. Request the same URL immediately a second time (same query string).

5. Record the second response headers.

You should see:

is now. means the cached copy is 2 seconds old. Notice date is unchanged, it reflects when CloudFront fetched the response from your origin, not when it served it to you.

6. Wait and request again to watch Age increment.

Expected:

Age has incremented by roughly 30 seconds. The object is still fresh (max age=300, age=32, 268 seconds remain).

7. Wait past the TTL and watch for a RefreshHit or new Miss.

If your TTL is short enough (e.g., ), wait past it and request again. You will see either (CloudFront re fetched from origin) or (origin returned 304, CloudFront refreshed in place). Which one you get depends on whether the edge POP evicted the stale object before you requested it.

8. Document your findings in the artifact below.

Produce the Artifact.

Fill in this observation table after running the workflow. Keep a copy, you will reference it in later rungs when debugging cache hit rate and TTL issues.

Pitfalls.

Pitfall 1: Your origin is sending uncacheable headers.

If you always see no matter how many times you request the same URL, the most common cause is that your origin is sending, or private. CloudFront will not cache responses with those directives unless you override TTLs explicitly in the cache behavior. Fix: verify what your origin actually sends, and either adjust the origin or configure a minimum TTL in your CloudFront cache policy.

Pitfall 2: Using a new query string on every request.

If you forget to reuse the same cache buster value across requests, every request looks like a new cache key and you will always see misses. Fix: store the cache buster in a variable and reuse it, as shown in the workflow above.

Pitfall 3: Your cache policy is forwarding all query strings.

If your distribution's cache policy includes all query strings in the cache key, then and are two different cache keys. You will never see a hit this way. Fix: use a file you can rename  or temporarily configure a cache policy that strips query strings for this test.

Pitfall 4: Confusing the Date header with the Age header.

Date reflects when the response was generated at the origin. Age reflects how long it has been in CloudFront's cache. On a cache hit, Date does not change, the same origin generated timestamp is replayed. This surprises people who expect Date to reflect "now." Fix: read Age for freshness, not Date.

Pitfall 5: Expecting X Cache to reveal REC vs. edge POP hits.

does not tell you whether the miss was served by the REC (fast) or the origin (slower). Both produce the same header value. If you need to distinguish them, compare response times qualitatively: a REC hit is typically tens of milliseconds; a cross region origin fetch is typically hundreds. For precise data, enable real time logs and inspect.

Pitfall 6: Testing from a single geographic location and concluding globally.

CloudFront's edge POPs are distinct caches. A warm cache in one city does not mean the cache is warm in another. If you hit your distribution from a new geographic location (or via a VPN in a different region), you will see a miss even for an object that has been hot for hours elsewhere. Fix: understand that hit rates are global averages, not per viewer. The Age header helps, if Age is large on your first request from a new location, the REC had a hot copy.

Pitfall 7: Treating RefreshHit as a problem.

is often confused with a miss or an error. It is neither. It means CloudFront served cached content and confirmed with the origin that the content is still valid. Response times for a RefreshHit are slower than a clean hit (because of the revalidation round trip) but faster than a full miss (because no body is transferred from origin). If you see RefreshHit frequently, it means your TTLs are low relative to your traffic pattern, which may be intentional or may be an opportunity to increase TTLs.

Terms Used.

Edge location (POP, Point of Presence)
A CloudFront server deployed in a specific city, close to viewers. The first cache tier a viewer's request hits. Smaller cache, more numerous globally.

Regional edge cache (REC)
A CloudFront caching layer deployed in a smaller number of locations, sitting between edge POPs and your origin. Larger cache than a POP. Absorbs misses from multiple POPs before they reach the origin.

Origin Shield
An optional additional caching layer that concentrates all CloudFront traffic into a single AWS region before it touches your origin. Opt in, paid separately. Not the same as a REC.

Cache miss
A request where the edge POP had no valid cached copy of the object. Phases 2 and 3 execute. Indicated by.

Cache hit
A request where the edge POP had a valid, fresh cached copy. Only Phases 1 and 4 execute. Indicated by.

Cache fill
The act of storing a freshly fetched response (from REC or origin) into the edge POP's cache, so future requests become hits.

RefreshHit
A cache hit on a stale object. CloudFront served the cached copy but also sent a conditional request to the origin to revalidate. Indicated by.

X Cache
A non standard response header CloudFront adds to every viewer response. Values. Reflects the edge POP's cache state.

Age
A standard HTTP response header (RFC 7234). Its value (in seconds) is how long the cached object has been stored at the cache since it was fetched from the origin. Increments in real time. Absent (or zero) on a fresh miss.

Viewer Request (Phase 1)
The first lifecycle phase. The edge POP receives the request and evaluates the cache key.

Origin Request (Phase 2)
The second lifecycle phase. Executes only on a cache miss. CloudFront prepares and forwards the request to the origin (or REC).

Origin Response (Phase 3)
The third lifecycle phase. CloudFront receives the response from the origin, caches it per caching directives, and prepares to send it to the viewer.

Viewer Response (Phase 4)
The fourth lifecycle phase. Always executes. CloudFront sends the final response (from cache or from origin) to the viewer, including and Age.

Cache key
The unique identifier CloudFront uses to look up cached objects. At minimum, it includes the URL path and host. Can also include query strings, headers, and cookies. Covered in depth in rung 5.

Conditional request
An HTTP request that includes (based on ETag) or headers to ask the origin whether the cached copy is still valid. If the origin answers 304 Not Modified, no body is transferred.

TTL (Time To Live)
How long CloudFront will serve a cached object before it is considered stale and must be revalidated or re fetched. Determined by, origin response headers, and CloudFront behavior settings. Covered in depth in rung 6.

Going Deeper.

What to study next.

CloudFront access logs and real time logs. The header gives you per request insight in real time. CloudFront's access logs give you aggregate insight, across thousands of requests, with timestamps and byte counts. Enable standard logging or real time logging (delivered to Kinesis Data Streams) and look at the ratio of Hit to Miss entries. This is how you measure cache hit rate in production. Check the current docs for the fields available in each log format.

The cache control interaction. You controlled TTL in this lesson by relying on your origin's. But CloudFront's own settings, minimum TTL, maximum TTL, and default TTL, interact with that header in ways that can override it. Rung 6 covers this fully.

Origin Shield in context. If your origin is in a single region and you are serving a global audience, a miss at a European edge POP goes all the way to us east 1 (or wherever your origin lives). Adding Origin Shield in a region geographically between your viewers and your origin short circuits that long haul trip for content that is fresh at the Shield layer. The X Cache header would still say (because the edge POP missed), but the round trip time would be shorter.

Bridge to rung 4.

You now know the mechanics of how a single request flows through CloudFront's two tier hierarchy and how to read what happened from the response headers. What you have not yet seen is how a single distribution can route different paths, to completely different origins with completely different caching rules. That is the cache behavior system, and it is what rung 4 is about: turning a distribution from a single pipeline into a set of ordered, path specific pipelines, each with its own TTL, origin, and cache policy configuration.


Part 8. Cache Behaviors And Path Routing.

Cache Behaviors and Path Routing.
One distribution, many rules: A CloudFront distribution is not a single policy, it is an ordered list of cache behaviors, each matching a path pattern and carrying its own full configuration.

Tier: Novice Lesson handle: Add a second origin and a second cache behavior so routes to a dynamic origin (uncached or short TTL) while everything else serves cached static assets from S3, verify each path lands on the intended origin.

Intuition.

Picture a large hotel with a single front door. When a guest walks in and says where they want to go, the concierge checks a rulebook from top to bottom. The first rule that matches the guest's destination decides which hallway they get sent down, and each hallway has its own rules: restricted entry for some, open for others, valet parking for a few.

CloudFront works exactly the same way. The "front door" is your distribution's domain (d1234abcd.cloudfront.net or your custom domain). The "rulebook" is the ordered list of cache behaviors. Every inbound request is matched against path patterns in that list, from top to bottom. The first pattern that matches wins, and that behavior's full configuration, which origin to contact, which HTTP methods to allow, how long to cache, what protocol to enforce, governs that request completely.

The default cache behavior is always at the bottom of the list, with the catch all pattern. It is the last resort. Every request that does not match any of the named behaviors above it falls through to the default.

This architecture solves a problem that trips up every new CloudFront user: you have a single distribution serving a React SPA, some images, and a REST API. Your static assets should be cached aggressively. Your API should never be cached, or cached for only a few seconds. Your images should be served with compression. These requirements conflict with each other, and a single flat configuration cannot satisfy all of them simultaneously.

Cache behaviors are the answer. You give each class of traffic its own slice of configuration, and CloudFront routes traffic to the right slice before anything else happens.

What's actually happening.

The behavior list and its anatomy.

Every CloudFront distribution contains exactly one default cache behavior plus zero or more additional cache behaviors. The default behavior's path pattern is hardcoded to and cannot be changed; it exists to catch everything that did not match anything more specific. Additional behaviors take any path pattern you define, and so on.

When a request arrives at an edge location, CloudFront evaluates the additional behaviors in the order they appear in the console (or in the DistributionConfig.CacheBehaviors list in the API). The moment a pattern matches, evaluation stops and that behavior governs the request. If nothing matches, the default behavior applies. The default behavior is never evaluated mid list, it is always last.

First match wins: CloudFront checks additional behaviors top to bottom and stops the instant one matches, only reaching the default behavior when nothing else fit.

Check current AWS documentation for the exact quota on behaviors per distribution; the limit is in the tens and can be raised by a service quota increase request.

What a single behavior configures.

Each behavior is a self contained configuration unit. Its key fields:

Path pattern, the glob style string that routes traffic here. Supported wildcards: matches any number of characters including; matches any single character. Pattern matches, and. Pattern matches but not (the does not cross directory boundaries in the sense, but in practice CloudFront's does match slashes, so matches nested paths too). The safest rule: more specific patterns must be listed above more general ones.

Origin or origin group, which upstream server CloudFront contacts for a cache miss. Each behavior routes to exactly one origin (or one origin group for failover, covered in later rungs). This is how you split to an ALB and to S3 within a single distribution.

Viewer protocol policy, three options: (HTTP and HTTPS both accepted), (most common production setting), or (strict; HTTP requests get a 403).

Allowed HTTP methods, which verbs CloudFront forwards to the origin. Three preset groups: (read only, caching works normally); (adds preflight support); (full CRUD, required for API endpoints). Choosing the full set does not automatically disable caching, that is controlled by TTL settings and cache policies.

Cached HTTP methods, a subset of allowed methods that CloudFront will actually cache. GET and HEAD are always eligible for caching. OPTIONS responses can optionally be cached. POST, PUT, DELETE, and PATCH are never cached regardless of this setting.

Cache policy, controls the cache key: which query strings, headers, and cookies are included. Rung 5 covers this in depth. For now, know that CachingDisabled (an AWS managed policy) sets all TTLs to zero and is the right choice for an uncached API behavior.

Origin request policy, controls what CloudFront forwards to the origin beyond what is in the cache key. Rung 7 covers this.

Response headers policy, controls headers added to viewer responses (CORS, security headers, etc.).

TTL settings, minimum, default, and maximum TTL in seconds. These interact with headers from the origin. Setting all three to zero effectively disables caching for that behavior without having to use a named policy. More on this in Rung 6.

Compress objects automatically, when enabled, CloudFront compresses responses for viewers that send or. Enable this on every behavior unless the origin already compresses or the content is not compressible (audio, video, pre compressed archives).

Function associations, Lambda@Edge or CloudFront Functions attached at viewer request, origin request, origin response, or viewer response. Rung 8 covers edge compute.

Field level encryption, for encrypting specific POST fields at the edge. Rarely needed for typical distributions.

Smooth Streaming, for Microsoft Smooth Streaming media format. Niche; ignore unless you are building a media delivery system.

Path pattern matching rules in detail.

CloudFront evaluates patterns in the order you defined them, not from most specific to least specific automatically. Order is your responsibility. If you list above, every request matches first and is never reached.

Pattern syntax rules:
A leading is optional; CloudFront treats and identically.
matches zero or more characters, including.
matches exactly one character, not including.
Patterns are case sensitive on path, but CloudFront normalizes the request path before matching.
You cannot use regular expressions, only the and wildcards.

Common patterns and what they match:

When multiple behaviors could match a path, CloudFront picks whichever appears first in the list. The console shows behaviors in evaluation order; what you see is what runs.

Multiple origins in one distribution.

A distribution can have many origins. You add each upstream server (S3 bucket, ALB, API Gateway endpoint, custom HTTP server) as a named origin, then reference that origin by name inside each behavior. A typical two origin setup:
Origin A, S3 bucket, locked down with OAC (Rung 2).
Origin B: api.example.com, ALB or API Gateway serving dynamic content.

The default behavior points at Origin A. An additional behavior for points at Origin B. From the viewer's perspective, there is only one hostname. CloudFront is doing the routing internally.

This pattern, one domain, multiple upstreams, path based routing, is one of the most important CloudFront use cases. It lets you put a CDN in front of a full stack application without requiring separate domains for static vs dynamic traffic.

Why the default behavior matters.

The default behavior is not just a fallback, it is often the most used path in your distribution (if your static assets outnumber your API calls). Give it careful thought:
Point it at the correct origin (usually your S3 static hosting bucket).
Set an appropriate caching policy (long TTL for versioned assets).
Enable compression.
Use.
Allow only or unless you have a specific reason to allow mutations.

A poorly configured default behavior will silently serve every unmatched request, including, error pages, and any path you forgot to add a behavior for, from whatever origin it points at.

The workflow (copy this).

This procedure adds a second origin (an API backend) and a second cache behavior  to an existing distribution that already serves static assets from S3 via the default behavior. You will verify each path lands on the correct origin.

Prerequisites.
A working distribution from Rungs 1, 3 with an S3 origin as the default.
An API endpoint to use as the second origin. For this walkthrough, use a public echo service (httpbin.org) or your own ALB. Any HTTP endpoint that returns a response works for verification purposes.

Step 1, Add the second origin.
Open the AWS Console becomes CloudFront becomes your distribution becomes Origins tab.
Click Create origin.
Origin domain: enter your API origin domain (e.g., httpbin.org or api.example.com). Do not include the scheme or path.
Protocol: choose if your origin supports it; otherwise. For a public echo service, works.
Origin path (optional): if all your API traffic should be prefixed at the origin (e.g., requests to should hit at the origin), enter a path prefix like here. Leave blank if the origin expects to receive the full path as is.
Name: give it a memorable name, e.g.
Connection attempts, Connection timeout, Response timeout: leave at defaults for now.
Additional settings: if your origin requires custom headers (e.g., an ), add them here. They will be sent on every origin request from this behavior.
Click Save changes.

Your distribution now has two origins: the S3 origin (default) and.

Step 2, Add the cache behavior for.
Go to the Behaviors tab of your distribution.
Click Create behavior.
Path pattern: type.
Origin and origin groups: select.
Viewer protocol policy: select.
Allowed HTTP methods: select. API endpoints typically need the full set.
Cache key and origin requests: choose.
Cache policy: select CachingDisabled (AWS managed policy). This sets all TTLs to zero so no API response is cached.
Origin request policy: select AllViewerExceptHostHeader or AllViewer depending on whether your origin needs the original Host header. For a separate API domain, AllViewerExceptHostHeader is usually correct so CloudFront sends its own Host matching the origin domain.
Response headers policy: optionally attach a CORS policy if your API returns CORS headers (or leave blank for now).
Compress objects automatically: leave enabled (most JSON APIs compress well).
Click Save changes.

Step 3, Verify behavior order.
On the Behaviors tab, confirm the list shows your behavior above the default behavior.
If it is not listed first, use the Order column (or drag handles, depending on console version) to move it above the default. In the CloudFront API, order is determined by position in the CacheBehaviors list, not by alphabetical sort.

The console always shows the default behavior at the bottom, separated from the additional behaviors. Additional behaviors are evaluated top to bottom; the default is always last.

Step 4, Wait for the distribution to deploy.

After saving a new behavior, CloudFront propagates the change to all edge locations. Watch the Status field on the distribution list page; it will show Deploying and then return to Enabled. This typically takes a few minutes. Do not test until status is Enabled.

Step 5, Verify static asset routing.

Expect:
(or on the first request; subsequent requests should hit).
No headers from your API origin.
Server or Via headers consistent with your S3 origin response.

Step 6, Verify API routing.

If using httpbin.org as the origin, this will proxy to (or if you set an origin path of ). Adjust the path to match an actual endpoint on your origin.

Expect:
on every request (because you set CachingDisabled).
Response headers consistent with your API origin.
(or absent), confirming no caching occurred.

Step 7, Confirm path isolation.

Test a path that should NOT match:

The path does not start with, it starts with. CloudFront will match it against the default behavior and route it to your S3 origin. This is correct; it confirms the pattern is not being over applied. Verify by checking the header: it should show hit/miss behavior consistent with S3 caching, not the Miss every time you saw for.

Produce the artifact.

Below is the target behavior configuration expressed as CloudFormation YAML. This is not the only way to configure behaviors, the console is fine for hands on learning, but writing it out makes the structure visible and creates a reproducible artifact.
The managed policy IDs listed above are real values from the AWS documentation as of writing, but you should verify them against current AWS docs before using them in production, managed policy IDs are stable but worth confirming.

Fill in this artifact by:
Replacing with your bucket's regional domain.
Replacing api.example.com with your API endpoint.
Replacing with the OAC resource reference from Rung 2.
Verifying managed policy IDs in the CloudFront console under Policies.

Pitfalls.
Behaviors listed in the wrong order.

Symptom: API requests are being cached, or static asset requests are hitting the API origin.

Cause: The catch all behavior (or a too broad pattern) is listed above your specific patterns. CloudFront stops at the first match.

Fix: In the console, drag more specific behaviors above broader ones. In CloudFormation/Terraform, order entries in CacheBehaviors from most to least specific, with the default behavior separate.
Pattern is not specific enough.

Symptom: is routing to the API origin when it should go to S3.

Cause: The pattern (without a slash and anchored) matches anything starting with, including, etc.

Fix: Use (with a trailing slash before ) to match only paths where the second segment starts after. Alternatively, use separate patterns per prefix. Test patterns carefully, CloudFront pattern matching differs subtly from shell globbing.
Using CachingDisabled but still seeing cached responses.

Symptom: API responses show even though you applied CachingDisabled.

Cause: The behavior was saved but the distribution had not finished deploying when you tested, and you were hitting an edge location that still had the old configuration. Alternatively, your origin is returning and you did not override it with CachingDisabled.

Fix: Wait for the distribution status to return to Enabled, then re test. If the problem persists, confirm that the behavior is using the CachingDisabled managed policy and not a custom policy with nonzero TTLs.
Wrong AllowedMethods for a POST API.

Symptom: POST requests to return a 403 or are being dropped.

Cause: The behavior was left with the default allowed methods, which causes CloudFront to reject POST requests at the edge before they reach the origin.

Fix: Set AllowedMethods to for any behavior that serves a write capable API.
Host header mismatch at the origin.

Symptom: The API origin returns 4xx or SNI errors; the origin's access logs show a Host header of your CloudFront domain instead of the API domain.

Cause: The origin request policy is forwarding the viewer's Host header (your CloudFront domain) to the origin, but the origin expects its own hostname for TLS SNI or virtual hosting.

Fix: Use AllViewerExceptHostHeader as the origin request policy. This forwards all viewer headers except Host, so CloudFront sends the origin's own domain as the Host header on the upstream request.
Forgetting the origin path vs the behavior path.

Symptom: Requests to reach the origin as when you wanted them to arrive as.

Cause: The "origin path" field on the origin and the "path pattern" on the behavior serve different purposes and interact. The behavior's path pattern matches the viewer facing URL. The origin path is a prefix prepended at the origin side. If your origin path is, then a viewer request to arrives at the origin as, the full viewer path appended to the origin path.

Fix: If you want to strip the prefix before forwarding to the origin, set the origin path to empty and configure path rewriting at the origin or use a CloudFront Function (Rung 8). If you want to add a prefix, use the origin path field. Never expect the behavior's path pattern to strip the prefix automatically, it does not.
Deploying a change and testing too early.

Symptom: Tests give inconsistent results, some edge locations have the new behavior, others have the old one.

Cause: CloudFront propagates configuration changes to all edge locations globally, which takes a few minutes. Different requests may hit different edge locations that are at different points in the rollout.

Fix: Wait until the distribution status shows Enabled before running verification tests. For time sensitive troubleshooting, add a flag to force curl to hit a specific edge IP, but this is advanced diagnostics; for learning, just wait.

Terms used.

Cache behavior, A configuration unit within a CloudFront distribution that maps a path pattern to a full set of settings: origin, viewer protocol policy, allowed methods, cache policy, TTLs, and more. Every request is matched to exactly one behavior.

Default cache behavior, The mandatory catch all behavior present in every distribution. Its path pattern is and cannot be changed. It handles every request that does not match any additional behavior, and it is always evaluated last.

Additional cache behavior, Any non default behavior you create, identified by a path pattern other than. Evaluated in the order listed, from top to bottom.

Path pattern, A glob style string used to match the viewer request path. Supports (any characters, including ) and (any single character). CloudFront stops at the first matching pattern.

Viewer protocol policy, The setting that controls what protocols viewers may use to connect to CloudFront. Options: Allow All, Redirect HTTP to HTTPS, HTTPS Only.

Allowed HTTP methods, The verbs CloudFront will accept at the edge for a given behavior. Requests using a disallowed method are rejected before reaching the origin.

Cached HTTP methods, The subset of allowed methods whose responses CloudFront stores in its cache. GET and HEAD are always eligible; POST and mutation verbs are never cached.

CachingDisabled, An AWS managed cache policy that sets minimum, default, and maximum TTL all to zero, effectively turning caching off for that behavior. Appropriate for API endpoints that must not be cached.

Origin path, An optional path prefix appended to the origin domain when CloudFront constructs the upstream request URL. Not to be confused with the behavior's path pattern.

Origin request policy, A policy attached to a behavior that controls which headers, query strings, and cookies CloudFront forwards to the origin (beyond what is in the cache key). Covered in depth in Rung 7.

AllViewerExceptHostHeader, An AWS managed origin request policy that forwards all viewer headers to the origin except the Host header, allowing CloudFront to send the origin's own hostname for correct SNI and virtual hosting resolution.

Going deeper.

You now know how to route traffic to different origins by path pattern and how to apply different configurations per route, this is the structural backbone that all later rungs build on.

Next immediate study: Rung 5, "The Cache Key Model." Now that you have routing in place, the critical question becomes: for a given behavior that does cache, what makes two requests count as the same cache entry versus different ones? A URL like contains three query parameters, including one that is unique per user and will shred your hit rate to nothing. Rung 5 shows you how to reason about, measure, and control what goes into the cache key, which is the single most important performance lever in CloudFront.


Part 9. The Cache Key Model.

The Cache Key Model.
Cache key = cache universe: every element you add to the key multiplies the number of distinct cached copies, and divides your hit rate.

Tier: Intermediate Lesson handle: Deliberately tank a cache hit rate by adding a high cardinality query string to the cache key, observe the all Miss behavior, then strip it back out and prove the hit rate recovers, articulating in writing why each included element multiplies cache entries.

Intuition.

Picture a library with one copy of every book. When someone asks for Moby Dick, the librarian checks the shelf, finds it, and hands it over without going back to the publisher. That is a cache hit.

Now imagine the library decides to stock a separate copy for every combination of: the reader's name, the time of day, and which reading chair they prefer. Suddenly "Moby Dick" is not one entry, it is millions. Every new patron triggers a trip to the publisher because the exact combination has never been stocked before. The library is full of books nobody will ever re read. That is cache fragmentation, and it is exactly what happens when you include high cardinality values in a CloudFront cache key.

The cache key is the lookup address for a cached object. Two requests that produce the same cache key get the same cached response. Two requests that differ in even one key component are treated as requests for entirely different objects, each requiring its own copy. This is the single most important concept in CloudFront performance: the set of elements in your cache key determines how finely the cache is sliced.

A URL like looks like one thing to a human. To CloudFront, it might represent:
1 cached object (if the key is just the path)
Dozens of cached objects (if you include a locale query string that has 30 values)
Effectively infinite cached objects (if you include a sessionId query string that is unique per visitor)

Every one of those cases is "correct" from a correctness standpoint, each origin response really is different given those inputs. But from a performance standpoint, the third case turns your CDN into an expensive reverse proxy that caches nothing useful.

What's actually happening.

The cache key defined.

CloudFront's cache key is the compound identifier it uses to look up whether a cached object exists for a given request. By default, the cache key contains only two things:
The hostname of the distribution (e.g., d1abc123.cloudfront.net or your CNAME)
The URL path (e.g., )

That is it. Query strings, cookies, and request headers are ignored by default. This is intentionally conservative: the default maximizes cache reuse at the cost of ignoring any request variation that might affect the response.

You extend the cache key through a cache policy attached to a cache behavior. A cache policy lets you add three categories of request attributes to the key:
Query strings, individual parameters from the URL
HTTP headers, specific request headers (, etc.)
Cookies, named cookies from the Cookie header

For each category you choose a behavior:

These are the real API strings used by the CloudFront API and CloudFormation. Check current AWS docs for the exact field names if you are writing IaC.

A cache policy whitelisting just the color query string, and nothing else, looks like this:

Cache key vs. what reaches the origin.

Here is the distinction that trips people up: what is in the cache key is not the same thing as what CloudFront forwards to the origin.
The cache policy controls the cache key, and anything in the cache key is automatically also forwarded to the origin.
The origin request policy controls what additional data is sent to the origin beyond what is in the cache key.

This separation, introduced in 2020, is the key architectural insight. Before it existed, every piece of data you forwarded to the origin also entered the cache key, making it impossible to pass session data to an origin without fragmenting the cache. Now you can:
Keep the cache key narrow (just the path, maybe one query string)
Forward rich request context to the origin (headers, cookies, many query strings) via the origin request policy

The origin gets all the data it needs. The cache key stays tight. Hit rate stays high. This is covered in depth in rung 7; for now, just internalize the boundary: cache policy = cache key; origin request policy = extra forwarding.

How cardinality shatters the cache.

Cardinality is the number of distinct values a key component can take. Low cardinality components are safe to include; high cardinality components are dangerous.

Example: a theme query string

vs.

There are two themes. Including theme in the cache key creates two cache entries. Both will be populated quickly, both will be reused constantly. Including theme is the right call here.

Example: a version query string used for cache busting

vs.

There are a handful of deployed versions at any one time. Low cardinality. Fine to include.

Example: a sessionId query string, unique per browser session, millions of distinct values.

Including sessionId in the cache key means every single session generates a cache Miss, fetches from origin, stores a cached object that will never be reused, and then the object ages out before the next request with that session ID arrives. You have built the world's most expensive passthrough. Hit rate approaches zero.

Example: a timestamp or nonce, millisecond Unix timestamp. Infinite distinct values. Every single request is a Miss. You have completely bypassed the CDN.

The math is simple: if the cache key can take N distinct values, you need N requests before any of them can be served from cache. For a static asset with 2 themes, N=2 and warm up is instant. For a feed parameterized by session ID with 1 million active sessions, N=1,000,000 and the cache will never warm.

Normalization.

CloudFront applies normalization to cache key components before computing the lookup. This matters in a few practical ways:

Query string ordering: CloudFront sorts query string parameters alphabetically before computing the cache key (when query strings are included in the key). So and produce the same cache key. This is the right behavior, you want these to be cache hits against each other, but be aware that your origin will still see the parameters in whatever order they arrive unless you normalize on the origin side too.

Case sensitivity in query strings: Parameter names and values are case sensitive by default. and are different cache key entries. If your origin treats these the same way, you are splitting what should be a single cache entry into two. Normalize at the application layer or use a CloudFront Function (rung 8) to canonicalize casing before the cache key is computed.

Headers and cookies: These are not normalized by CloudFront beyond selection. A header has essentially infinite cardinality, never include it in the cache key unless you have a very specific reason and have enumerated the distinct values you care about.

The workflow (copy this).

This exercise takes a working distribution serving a static file from rung 1 or rung 4 and deliberately breaks its hit rate, then fixes it. You will see the Miss/Hit behavior flip in real time using the header.

Prerequisites: a CloudFront distribution in front of any origin (S3 or custom), with at least one cache behavior that currently produces on repeated requests.

Step 1, Establish a baseline hit

Repeat the request twice. The second response should show and a non zero Age. Record the Age value. This confirms the object is cached.

Step 2, Create a high cardinality cache policy

In the CloudFront console:
Go to Policies becomes Cache policies becomes Create cache policy.
Name it HighCardinalityDemo.
Under Cache key settings, set Query strings to All.
Leave headers and cookies at None.
Set TTL values: Minimum 0, Default 86400, Maximum 31536000.
Click Create.

Setting query strings to All means every distinct combination of query string parameters becomes its own cache entry.

Step 3, Attach the policy to your behavior
Open your distribution becomes Behaviors becomes edit the behavior serving hello.txt.
Under Cache policy, switch from the current policy to HighCardinalityDemo.
Save and wait for the distribution to deploy (status returns to Deployed).

Step 4, Tank the hit rate

Now request the same object with a unique query string each time. A timestamp or random number works:

Every response will show. Each request has a unique nonce value, so each one is a different cache key entry. CloudFront fetches from origin every time. Your hit rate is zero.

Step 5, Confirm with a repeated identical URL

Send the same URL (with the same nonce) twice:

The second identical request is a Hit. This confirms the cache key is working, it just has so many distinct entries that reuse only occurs when a URL is repeated exactly.

Step 6, Fix it: strip query strings from the cache key

Create a new policy (or use AWS Managed Policy CachingOptimized):
Policies becomes Cache policies becomes Create cache policy.
Name it NarrowKey.
Query strings: None.
Same TTL settings as before.
Attach this policy to your behavior and redeploy.

Step 7, Prove the hit rate recovers

After deployment, run the same nonce loop:

The first request is a Miss (cold cache). Every subsequent request, regardless of the nonce value, is a Hit. CloudFront ignores the query string entirely because it is not in the cache key. Five requests, four hits.

Step 8, Write the explanation

Before moving on, write two or three sentences for each of the following, in your own words:
Why did adding produce a Miss every time?
Why did the second request with the same nonce produce a Hit?
Why does removing query strings from the cache key let requests with different nonces share a cache entry?
What would break if the origin actually needed the query string to generate a different response?

This written articulation is the real deliverable of this rung. The configuration steps are mechanical; the reasoning is the skill.

Produce the artifact.

After completing the workflow, produce a cache key audit table for a hypothetical distribution. Fill in every column. This is the format you will use in real architecture reviews.

For each row marked "Fix this", write the corrected configuration:
What should be in the cache key?
What should move to the origin request policy instead?
What is the expected qualitative impact on hit rate?

Use your actual distribution's behaviors if you have access. Otherwise, invent a realistic e commerce or media distribution and populate the table.

Pitfalls.

Pitfall 1, Including all query strings "just to be safe".

What happens: Engineers sometimes set query strings to All because they are not sure which ones the origin needs. This feels safe. It is not. It guarantees that any query string variation, tracking parameters, analytics UTM tags, A/B test tokens, browser cache busters, creates a separate cache entry. UTM parameters alone (utm source, utm medium, utm campaign, utm content, utm term) can produce dozens of distinct cache keys per URL. Combined with session specific values, the hit rate collapses.

The fix: Audit which query strings actually affect the origin response. Put only those in the cache key (whitelist). Strip tracking and analytics parameters entirely, they should not be in the cache key, and usually do not need to reach the origin either. A CloudFront Function at the viewer request trigger can strip known passthrough only parameters before the cache key is computed (covered in rung 8).

Pitfall 2, Forwarding headers that vary per request.

What happens: is the classic example. It looks useful, maybe the origin serves different HTML for mobile vs. desktop. But has thousands of distinct values. Including the raw header in the cache key creates a nearly unique entry per browser version per device. Hit rate approaches zero.

The fix: Use, and, headers that CloudFront adds automatically with boolean (true/false) values. These have cardinality 2 or 3. Include one of these in the cache key instead of. The origin gets a low cardinality signal; the cache has a manageable number of entries.

Pitfall 3, Confusing "in the cache key" with "forwarded to the origin".

What happens: Engineers discover they need to pass an Authorization header to the origin, add it to the cache policy, and accidentally include it in the cache key. Every distinct Authorization value becomes a separate cache entry, and since authorization tokens are often per user or per session, they have extreme cardinality. Additionally, caching responses keyed on auth tokens creates security risks (one user's cached response potentially served to another if tokens collide, however unlikely).

The fix: Authorization values almost never belong in the cache key. They belong in the origin request policy. The origin still receives the header; it just does not participate in cache lookup. If the response genuinely differs per user (a personalized dashboard), that content should not be cached at the CDN layer at all, use CachingDisabled for those behaviors and let origin handle it.

Pitfall 4, Query string ordering inconsistency from clients.

What happens: CloudFront normalizes query string order alphabetically. Your origin might not. If a client sends and another sends, CloudFront treats them as the same cache entry (good). But if your origin has a bug that produces different responses depending on parameter order, you now have a cache poisoning risk: whichever order arrived first gets cached and served to everyone.

The fix: Normalize query string handling on the origin. Do not rely on parameter order for business logic. This is good practice independent of CloudFront.

Pitfall 5, Forgetting that the Host header is always in the key.

What happens: The Host header (i.e., the distribution domain) is always part of the cache key. This means objects cached for d1abc.cloudfront.net and cdn.example.com (even if pointing to the same distribution) are separate cache entries. This usually does not matter because you use one CNAME, but it can surprise you during migration if you switch from the default distribution domain to a custom domain.

The fix: Migrate your CNAME before expecting warm cache traffic. Alternatively, understand that the cache will be cold for a period after the domain switch.

Pitfall 6, Expecting the cache to be warm immediately after policy changes.

What happens: You change the cache policy (add or remove a key component). The cache does not invalidate. But the existing cached objects were stored under the old key format, and new requests use the new key format. They simply miss and repopulate. For a brief period you may see lower hit rates even with a correct narrow key, because the cache is rebuilding under the new key structure.

The fix: This is expected behavior. Plan for a warm up period after cache policy changes. If you need immediate correct behavior, issue an invalidation after the policy change deploys.

Terms used.

Cache key
The compound identifier CloudFront uses to look up a cached object. Two requests with the same cache key return the same cached response. Two requests with different cache keys are treated as separate objects. Composed of the distribution hostname, URL path, and any additional headers, cookies, or query strings you configure in a cache policy.

Cache policy
A named, reusable CloudFront configuration object that controls two things: (1) the TTL settings for cached objects, and (2) which request attributes (query strings, headers, cookies) are included in the cache key. Attached per cache behavior.

Origin request policy
A named, reusable CloudFront configuration object that controls which additional request attributes are forwarded to the origin beyond what is in the cache key. Attributes in the cache policy are automatically forwarded; the origin request policy adds to that set without affecting the cache key.

Cardinality
The number of distinct values a given attribute can take. Low cardinality (2, 100 values) is generally safe to include in a cache key. High cardinality (thousands to infinite values) fragments the cache and destroys hit rate.

Cache fragmentation
The state in which a cache holds many distinct entries for what is logically the same resource, because the cache key includes high cardinality components. Each entry is rarely or never reused, making the cache effectively useless for those requests.

Hit rate (cache hit ratio)
The fraction of requests served from the CloudFront cache without contacting the origin. A higher hit rate means lower origin load, lower latency for viewers, and lower origin facing data transfer costs.

header
A response header CloudFront adds to every response indicating where the response came from: (served from edge cache), (fetched from origin), or (object was stale, CloudFront revalidated with origin and the origin confirmed the cached copy was still valid).

Query string behavior
The setting within a cache policy that controls how query strings participate in the cache key. Options: none (ignore all), whitelist (include only listed parameters), allExcept (include all except listed), all (include entire query string).

Normalization
The process of canonicalizing a cache key component before lookup. CloudFront sorts query string parameters alphabetically, which ensures that and resolve to the same cache entry. CloudFront does not normalize header or cookie values.

Managed cache policy
AWS provided cache policies with pre configured settings for common use cases. Key policies: CachingOptimized (query strings/cookies/headers all None, maximum cache efficiency for static content), CachingDisabled (effectively disables caching; used for dynamic content), UseOriginCacheControlHeaders (TTL driven entirely by origin Cache Control directives). Check current AWS docs for the full list and exact configurations.

A CloudFront added request header with a boolean value (true/false) indicating whether the viewer device appears to be mobile. A low cardinality alternative to including the raw header in the cache key when serving device specific content.

Going deeper.

This rung established the structure of the cache key and why cardinality is the enemy of hit rate. The natural next question is: once you understand that some data must stay out of the cache key, how do you still get that data to your origin? That is the three policy architecture, cache policy, origin request policy, and response headers policy, covered in rung 7.

Before that, rung 6 covers the temporal dimension: how long CloudFront holds a cache entry once it exists, how origin headers interact with distribution TTL settings, and why the right freshness strategy (versioned filenames) makes invalidation mostly unnecessary.

Bridge to rung 6: You now know that the cache key controls which requests share a cached response. Rung 6 explains how long that shared response stays valid before CloudFront must check the origin again, and how to design your origin's response headers so that the answer is almost always "a very long time."

Deeper study:
AWS docs: Control the cache key with a policy
AWS docs: Understand cache policies
AWS docs: Understand how origin request policies and cache policies work together
AWS docs: Use managed cache policies
For the full query string behavior API reference, see the CachePolicyQueryStringsConfig API docs


Part 10. Ttls Invalidation And Freshness.

TTLs, Invalidation, and Freshness.
Design for cache friendliness first: understand how CloudFront decides how long to cache, then make invalidation an exception rather than a workflow.

Tier: Intermediate Lesson handle: Set up content hashed asset filenames so deploys never need invalidation, then separately issue a wildcard invalidation on a stale path and confirm the next request is a Miss, and write down why the fingerprinting approach is cheaper and faster than invalidating on every deploy.

Intuition.

Imagine you run a newspaper stand at a busy train station. You stock a fresh batch of papers each morning. Most travelers grab one from the rack without you having to do anything, that's cache serving. But here's the tension: when is the paper "stale"? When should you throw out the old stack and put out new ones?

CloudFront faces the same question thousands of times per second. Its answer depends on two things: what you told it in the distribution settings (Min/Default/Max TTL), and what the origin told it via the response header. These two voices negotiate, and understanding who wins in each situation is the central skill of this lesson.

Now extend the analogy. You publish a special edition mid morning. You have two ways to deal with the old papers on the rack:
Recall all the papers and swap in new ones. That's invalidation, expensive in labor, especially if you have hundreds of racks across hundreds of stations.
Give the new edition a different name, "Morning Special v2". Travelers who want it ask for it by name, and the old "Morning Edition" keeps serving from the rack to anyone who still wants it. That's cache busting via versioned filenames, zero labor, zero confusion, instant availability.

The second approach is almost always better. This lesson explains why, and how to build it.

What's Actually Happening.

The three TTL knobs.

Every cache behavior in CloudFront carries three TTL values, set either on the cache behavior directly (legacy mode) or via a Cache Policy (the current recommended approach):

Minimum TTL
The floor. No matter what the origin says, CloudFront will cache the object for at least this many seconds. If your origin sends but Minimum TTL is 60, CloudFront still caches for 60 seconds. This is a strong override, use it with care.

Default TTL
The fallback. When the origin sends no or Expires header, CloudFront caches for exactly this many seconds (subject to the Min/Max floor and ceiling). It fills the silence.

Maximum TTL
The ceiling. When the origin sends a header with a large, CloudFront caps the actual TTL at Maximum TTL. If your origin says "cache for a year" but Maximum TTL is one day, CloudFront only caches for one day.

The precedence rule, stated precisely.

Given an origin response carrying (or ):

If the origin sends no caching header:

In plain English:
Min TTL floors it.
Max TTL caps it.
Default TTL fills in when origin is silent.
takes precedence over for shared caches like CloudFront. If both are present, CloudFront reads; the browser reads. This lets you set different cache lifetimes at the edge versus in the browser.

Default values to know (always verify in current docs).

The AWS managed CachingOptimized cache policy ships with a Default TTL of 86,400 seconds (24 hours) and a Maximum TTL of 31,536,000 seconds (one year). Minimum TTL is 1 second. These are sensible starting points for static assets but almost certainly wrong for dynamic content. Check the current AWS documentation for any policy you use, as these values can change.

How gives you two different cache lifetimes.

The directive in is specifically for shared caches, CDNs, proxies. Browsers ignore it and use instead. This means you can write.and get a response that browsers never cache (always go to the edge) but CloudFront caches for 24 hours. This is the right pattern for HTML pages: the browser always checks CloudFront for freshness, but CloudFront rarely needs to go all the way back to the origin.

The two freshness strategies.

Strategy A: Invalidation on deploy
Upload new files, run an invalidation, wait for propagation ( 5, 10 seconds for most paths, but not guaranteed), done. Works. But it runs a race condition: in the window between your deploy and your invalidation completing, some edge locations may still serve the old content. And if you deploy frequently, invalidation costs accumulate quickly.

Strategy B: Versioned/fingerprinted filenames
Your build tooling produces filenames with a content hash embedded: app.3f8a2c.js instead of app.js. When the content changes, the hash changes, and the filename changes. The old filename is still valid (and still cached), but you've updated your HTML to point at the new one. Old content becomes unreachable naturally; it just ages out of the cache on its own TTL. No invalidation needed.

The HTML file itself, the one that references the hashed assets, gets served with a short TTL (or ) so browsers and CloudFront always check for the latest version. The assets it references can have TTLs measured in years, because the filename itself is the cache key and it changes when the content changes.

Invalidations: mechanics and cost model.

When you do need to invalidate, CloudFront supports two path formats:
Single path invalidation, invalidates exactly that one object across all edge locations.
Wildcard invalidation, invalidates every object whose path starts with. The wildcard can only appear at the end of a path.

The critical billing rule: a wildcard path counts as one invalidation path, even if it causes CloudFront to evict thousands of files. A path like is therefore a single path that nukes your entire distribution's cache, one path charged, all objects evicted.

The free allowance: as of the time of this writing, AWS provides 1,000 free invalidation paths per month per account (aggregated across all distributions). Beyond that, each additional path incurs a per path charge. Check the current CloudFront pricing page for the exact per path cost, as pricing changes. The key insight: a team that invalidates hundreds of specific paths per deploy will exhaust the free allowance quickly. A team that uses versioned filenames may never pay an invalidation charge.

Propagation is not instant: after you submit an invalidation request, CloudFront must propagate it to all edge locations globally. This typically completes within seconds to a few minutes, but it is not atomic. During propagation, different edge locations may be serving different versions of the content. This is another argument for versioned filenames: there is no in flight ambiguity because old filenames remain valid until they expire naturally.

A single path invalidation from a deploy script is one CLI call:

The Workflow (copy this).

This workflow has two independent tracks. Complete both to satisfy the lesson handle.

Track 1: Set up content hashed filenames.

Step 1, Confirm your build tooling produces hashed output.

For Webpack/Vite/Next.js, the default production build already does this:

The hash in the filename (BaD4f2eQ) is derived from the file's content. If you change one character in index.js, the next build produces a different hash and therefore a different filename.

Step 2, Set a long TTL for hashed assets, a short TTL for HTML.

In your CloudFront distribution, create two cache behaviors:

For the hashed assets behavior, also configure your origin to send:

The immutable directive is a signal to browsers and some CDNs that this file will never change at this URL, no need to revalidate. CloudFront itself doesn't currently act differently on immutable, but browsers that support it skip their stale while revalidate check, which reduces origin load further.

For your HTML files, serve them with.which (combined with a Minimum TTL of 0) means CloudFront will revalidate with the origin on each request. Since HTML files are small and requests to the origin are fast when CloudFront is geographically close, this is acceptable.

Step 3, Deploy and verify.

Upload a new build. Your hashed asset filenames will have changed. Hit the site. The HTML fetches new filenames; the browser requests those new filenames; CloudFront sees a cache Miss (they've never been requested before) and fetches from origin. On the second request to the same asset, you should see.

The old asset filenames are still cached, anyone who had the old HTML cached will still be served the old assets from the CloudFront cache until their browser TTL expires. This is graceful degradation, not a bug.

Step 4, Write down your observation.

After the deploy, confirm that:
Old asset path: still a (old file is still cached)
New asset path (first request):
New asset path (second request):
HTML path: or (origin was checked)

No invalidation was issued. No cache was flushed. The deploy was instantaneous from the CDN's perspective.

Track 2: Issue a wildcard invalidation and observe a Miss.

This track simulates the scenario where you do need to force evict cached content, for example, a hotfix to a non versioned file.

Step 1, Set up a non versioned test file.

Upload a file to your S3 origin with a static name (no hash). Serve it through CloudFront. Confirm a Hit on the second request.

Step 2, Update the file without changing the filename.

Overwrite config.json in S3 with new content. If you request it through CloudFront right now, you'll still get the old cached version, CloudFront doesn't know S3 changed.

Step 3, Issue a wildcard invalidation via the AWS Console.

In the CloudFront console, navigate to your distribution Invalidations Create invalidation.

In the "Object paths" field, enter:

Submit. AWS will show the invalidation request with status, then Completed.

Step 4, Observe the Miss.

Before the invalidation completes, hit the path. You may still get a Hit (the eviction hasn't propagated to that edge location yet). After Completed status, hit it again. You should see:

On the following request:

The new content is now live at the edge.

Step 5, Check your invalidation path count.

In the console, Invalidations tab, you'll see that was charged against your monthly allowance, even though under covers many possible files. That's the wildcard billing rule.

Produce the Artifact.

Part A: Cache policy cheat sheet.

Fill this in for your distribution and keep it as a reference:

Part B: Written comparison.

In 3, 5 sentences, answer: Why is the fingerprinted filename approach cheaper and faster than issuing an invalidation on every deploy?

A strong answer will mention:
The zero propagation delay advantage (new filenames are immediately a Miss, no wait, no race condition)
The zero invalidation cost (no paths consumed)
The graceful handling of in flight users (old filenames still serve correctly until browser cache expires)
The simplicity: your deploy pipeline needs no AWS API call, no IAM permission for

Pitfalls.

Pitfall 1: Setting Minimum TTL 0 and wondering why is ignored.

If you set Minimum TTL to 60 on a cache behavior and your origin sends, CloudFront will still cache for 60 seconds. The Minimum TTL floor is absolute. Fix: set Minimum TTL to 0 for any behavior where you want the origin's caching directives to be respected fully.

Pitfall 2: Forgetting that Default TTL fires when the origin sends no header.

Many origins, especially default S3 configurations, or Lambda functions that don't explicitly set headers, send no at all. CloudFront then falls back to Default TTL, which might be 86,400 seconds. Your dynamic API responses end up cached for a day. Fix: always explicitly set on your origin responses. Never rely on the absence of a header meaning "don't cache."

Pitfall 3: Issuing per file invalidations instead of wildcard invalidations.

If your deploy pipeline invalidates 200 specific files, each file is one path. You burn through your monthly free allowance in 5 deploys. Fix: restructure to use a wildcard invalidation  or, better, switch to hashed filenames so invalidation is unnecessary.

Pitfall 4: Assuming invalidation is instant.

Invalidation propagates asynchronously. There is a window, typically seconds to a few minutes, where different edge locations serve different content. If your deployment is time sensitive (a security patch, a breaking change), you cannot assume all users see the new content the moment Completed shows in the console. Fix: either tolerate the window (most deploys can), or use versioned filenames so there is no stale content window at all.

Pitfall 5: Wildcard only works at the end of the path.

is not a valid CloudFront invalidation path. The must be the last character (or the only character). Fix: restructure your path hierarchy so that all files you want to invalidate together share a common prefix.

Pitfall 6: Conflating browser cache and CloudFront cache.

controls the browser. controls CloudFront (and other shared caches). If you invalidate CloudFront but the browser has a 24 hour cached copy, the user still sees old content until their browser TTL expires. Fix: serve HTML with so browsers always check CloudFront for the latest, then let CloudFront's own TTL (or revalidation) control the edge to origin freshness.

Pitfall 7: Paying for invalidations on a CI/CD pipeline without realizing it.

A pipeline that runs on every merge to main costs one path per deploy, cheap. A pipeline that lists all changed files and invalidates each one costs N paths per deploy, expensive at scale. Fix: audit your pipeline. Use or a well chosen wildcard, or switch to hashed filenames.

Terms Used.

TTL (Time to Live)
How many seconds CloudFront keeps an object in cache before it considers it stale and checks the origin again (or evicts it).

Minimum TTL
The floor on a cache behavior's TTL. CloudFront will cache for at least this long, regardless of origin headers.

Default TTL
The TTL CloudFront uses when the origin sends no or Expires header.

Maximum TTL
The ceiling on a cache behavior's TTL. CloudFront will not cache longer than this, regardless of origin headers.

An HTTP response header directive telling browsers (and CDNs) how long, in seconds, to cache the response.

Like but addressed only to shared caches (CDNs, proxies). Browsers ignore it. CloudFront prefers over when both are present.

A hint that the response body will never change at this URL. Browsers that support it skip revalidation during the window. CloudFront does not currently change behavior based on immutable, but it is a useful browser optimization.

Content hash / fingerprinted filename
A filename that embeds a hash of the file's content: app.3f8a2c.js. When content changes, the hash and filename change, which effectively cache busts the old URL without any explicit invalidation.

Invalidation
A CloudFront API operation that marks cached copies of a path as stale, forcing edge locations to fetch a fresh copy from the origin on the next request. Takes seconds to minutes to propagate globally.

Invalidation path
The string you submit in an invalidation request. Can be a single file  or a wildcard. Each path counts as one unit against your monthly free allowance, regardless of how many files a wildcard covers.

Free invalidation allowance
AWS provides a fixed number of free invalidation paths per month across all distributions in an account. Paths beyond the allowance are charged individually. Check current AWS pricing for exact numbers.

RefreshHit
An value indicating CloudFront sent a conditional request to the origin (with or ), the origin responded, and CloudFront served the cached copy with a refreshed TTL.

Propagation window
The time between an invalidation being submitted and it reaching all edge locations globally. Not instantaneous; typically seconds to a few minutes.

Going Deeper.

What to study next:
Cache Policies in depth: This lesson set TTLs on cache behaviors using direct values. Rung 7 replaces that model with the three policy architecture (Cache Policy, Origin Request Policy, Response Headers Policy), which separates the cache key from what the origin receives and from what the viewer sees. Understanding why that separation matters, and why it was invented, is the central skill of rung 7.
Content hashing in build tools: Read how Vite's and Webpack's placeholder work. Understanding that the hash is derived from the final bundled content (not just source files) matters when you have shared dependencies that change the hash of many files at once.
CloudFront real time logs and cache hit rate reporting: Before you can tune TTLs for a real production workload, you need to be able to measure the cache hit rate. Rung 10 covers the observability layer, but it is worth previewing metrics in CloudWatch now to see what your current hit rate looks like.

Bridge to Rung 7:

You now know how long CloudFront caches and when to bust that cache. Rung 7 asks a harder question: what exactly is the cache key? The cache key determines how many distinct cached copies exist for a given URL path, include a session cookie and you may have millions of copies that never hit each other. The three policy architecture is the mechanism CloudFront gives you to control the key with surgical precision, and it is what separates a CDN configuration that happens to work from one that is deliberately designed.


Part 11. Policies Cache Origin Request Response Headers.

Cache, Origin Request, and Response Headers Policies.
The policy trio: Decouple what goes in the cache key from what the origin receives, the move that lets you pass request specific data to origins without destroying hit rate.

Tier: Advanced Lesson handle: Migrate a distribution off the legacy forwarded values model to attach a custom cache policy, an origin request policy that forwards an Authorization header without keying on it, and a response headers policy that adds security headers, verifying headers reach the origin while hit rate stays high.

Intuition.

Imagine a busy hotel concierge who takes messages for every guest and relays them to different departments. In the old system, the concierge kept a copy of every note, including your room number, your loyalty card tier, your dietary preferences, and whatever random question you happened to ask, and filed those copies under a combined label. Two guests staying in different rooms but asking identical questions about the pool hours got separate files, because the filing label included the room number. The cabinet filled up fast, and identical answers got duplicated hundreds of times.

The new system separates two concerns that were always logically distinct:
What do we file under? (the cache key), only the pool question itself, stripped of room number and loyalty tier, so two guests asking the same question share one cached answer.
What do we actually tell the kitchen / spa / pool desk? (the origin request), we still relay the room number and loyalty tier to the relevant department so they can give a personalised answer, but that information never pollutes the filing system.
What do we stamp on the reply envelope before handing it back? (response headers), the hotel's legal compliance team adds a required notice to every outgoing envelope regardless of what the department wrote inside.

That is the three policy architecture in one paragraph. The cache policy governs the filing label. The origin request policy governs what the backend hears. The response headers policy governs what the viewer receives in addition to (or instead of) what the backend sent.

Before this architecture existed, CloudFront used a single catch all called forwarded values (also called legacy cache settings) which conflated all three concerns. Anything you forwarded to the origin was automatically part of the cache key. You could not send the Authorization header to your backend without fragmenting your cache along every distinct token, which typically meant a cache hit rate near zero for authenticated endpoints. The policy model ends that trade off.

What's actually happening.

The legacy model and its flaw.

In the legacy model, a cache behavior carried ForwardedValues inline: a list of headers, cookies, and query strings to forward. Every item on that list was also implicitly an axis of the cache key. The API made this impossible to separate: forwarding Authorization meant keying on Authorization, and keying on a per user token means a unique cached object per user per URL, effectively no caching at all.

The three policy model.

CloudFront replaced the inline settings with three independent, reusable, named objects that you attach to a cache behavior:
Cache Policy.

The cache policy defines two things:
The cache key dimensions, which headers, cookies, and query strings CloudFront uses to distinguish cached objects from one another. Everything on this list is automatically forwarded to the origin (CloudFront must forward it because the origin may need it to produce the correct variant). Keep this list as short as the origin actually needs for content differentiation.
TTL bounds, the minimum TTL, default TTL, and maximum TTL that CloudFront applies when reconciling with the origin's header (covered in depth in rung 6). The cache policy TTL is the envelope; the origin's header is the intent.

A cache policy does not let you forward extra information to the origin without also keying on it. If you need to send something without polluting the key, that is the origin request policy's job.

Key structure fields in the policy:
HeadersConfig, none, whitelist (specific headers), or (rarely) all headers
CookiesConfig, none, whitelist, or all
QueryStringsConfig, none, whitelist, or all
TTL settings: MinTTL, DefaultTTL, MaxTTL
Origin Request Policy.

The origin request policy declares additional headers, cookies, and query strings to include in the request CloudFront sends to the origin, beyond what is already in the cache key. Items listed here are forwarded to the origin but are NOT part of the cache key, that is the point. This is where you put:
Authorization, pass the token to your API without fragmenting the cache, let the origin log or personalise, without varying cached content per browser
Device type headers (, etc.)
Any header your origin needs operationally but that does not change the cacheable response

Important nuance about Authorization specifically: Due to its sensitivity, Authorization cannot be explicitly listed by name in the HeadersConfig.Headers list of a custom origin request policy. The routes to forward it are:
Use the managed AllViewer or AllViewerExceptHostHeader origin request policy, which forward all viewer headers (including Authorization) without adding them to the cache key, provided you are using a separate cache policy that does NOT include Authorization in its key dimensions.
Include Authorization in the cache policy's header list instead, which causes CloudFront to both forward it AND key on it. This is appropriate only when every distinct token should get its own cached response (essentially disabling caching for that resource).
For endpoints that must receive Authorization but must not be cached at all, attach CachingDisabled as the cache policy, then you can use AllViewerExceptHostHeader as the origin request policy freely.

The decoupling only works cleanly for headers that are safe to key on OR safe to forward blindly. Authorization sits in an awkward middle: you almost certainly want to forward it (your origin needs to authenticate the request) but not key on it (the response is not truly per user cacheable, or caching is simply disabled). Know your use case before choosing.

The same header takes two different paths: the cache policy decides what identifies a cached copy, the origin request policy decides what the backend hears, and only one of those affects hit rate.
Response Headers Policy.

The response headers policy operates at the other end of the round trip. After CloudFront receives a response from the origin (or serves from cache), it applies this policy to the response before returning it to the viewer. You can:
Add or override specific headers, inject security headers regardless of what the origin sends
Remove headers the origin sent that you do not want viewers to see
Configure CORS headers (, etc.)
Add custom headers with arbitrary name/value pairs

The response headers policy supports six security header categories: StrictTransportSecurity (HSTS), ContentSecurityPolicy, ContentTypeOptions, FrameOptions, ReferrerPolicy, and XSSProtection. These are configured in dedicated sub objects inside the policy, not as raw strings, so CloudFront validates the values.

Crucially, the response headers policy does not affect the cache key or what reaches the origin. It is purely an edge transformation on outbound responses.

AWS managed policies.

AWS ships a set of managed policies for all three types. You cannot edit managed policies, but you can use them as is or copy them as a starting point.

Managed cache policies (selection):

Check the current docs for the full list, as AWS adds new managed cache policies periodically.

Managed origin request policies (selection):

Managed response headers policies (selection):

Check the current docs for exact header values and any new additions.

The workflow (copy this).

This workflow migrates an existing distribution from legacy forwarded values to the three policy model, then verifies that the origin still receives the Authorization header while the cache hit rate does not collapse.

Prerequisites: An existing CloudFront distribution with a cache behavior using "Use legacy cache settings". An origin (S3, ALB, or API Gateway) that reads Authorization from incoming requests.

Step 1, Baseline your current hit rate

Open the CloudFront console. Navigate to Monitoring for your distribution and note the current Cache hit rate percentage. Alternatively, send a burst of identical requests and read the header in responses, means cached, or RefreshHit means it reached the origin. Record the hit rate; you will compare it after migration.

Step 2, Create a custom cache policy

In the CloudFront console, go to Policies becomes Cache becomes Create cache policy.

Give it a descriptive name: or.

For a cacheable endpoint (for example, a product listing that does not vary per user):
Minimum TTL:
Maximum TTL:
Default TTL:
Headers: None (or whitelist if you serve localised content)
Cookies: None
Query strings: Whitelist only the specific strings that change the response (e.g., )

For a truly dynamic endpoint that must never cache:
Use the managed CachingDisabled policy directly, do not create a custom one.

Click Create.

Step 3, Create a custom origin request policy (forwarding Authorization)

Go to Policies becomes Origin request becomes Create origin request policy.

Name it.
Headers: Choose All viewer headers (this is the equivalent of AllViewer and will include Authorization from the viewer request).

Alternatively, if you want a narrower policy: choose Include the following headers and add your custom headers, but remember you cannot add Authorization by name here. To explicitly forward only Authorization without using a broad "all headers" approach, you must either use AllViewerExceptHostHeader or include it in the cache key (cache policy). For this walkthrough, choose All viewer headers except Host.
Cookies: None (unless your origin needs them)
Query strings: None (the cache policy already handles query string forwarding for cached items)

Click Create.

Step 4, Create a response headers policy

Go to Policies becomes Response headers becomes Create response headers policy.

Name it.

Under Security headers, enable:
Strict Transport Security, enable, set to (one year), enable Include subdomains, set Preload per your deployment readiness. Check current docs for preload requirements.
Content Type Options, enable (nosniff)
Frame Options, enable, set to SAMEORIGIN
XSS Protection, enable, set mode to block
Referrer Policy, enable, set to
Content Security Policy, enable only if you have a well defined CSP for your application; a broken CSP will break your app. Leave disabled for now if uncertain.

Under Custom headers, add any application specific headers (for example, ).

Click Create.

Step 5, Attach policies to the cache behavior

In your distribution, go to Behaviors becomes select the behavior to migrate becomes Edit.

Scroll to the Cache and origin request settings section. You will see a toggle: Use a cache policy and origin request policy (the new model) or Use legacy cache settings. Select the new model.
Cache policy: Select your policy (or CachingDisabled for dynamic endpoints)
Origin request policy: Select your policy
Response headers policy: Select your policy

Save the behavior. CloudFront will propagate the change to all edge locations. This typically completes within a few minutes but check the distribution status until it shows Deployed.

Step 6, Verify headers reach the origin

Send a test request with an Authorization header:

On the first request you will get, the request went to the origin. Check your origin's access logs (ALB access logs, API Gateway logs, or your application logs) and confirm that arrived at the origin intact.

Send the same request again immediately. If the endpoint is using CachingDisabled, you will continue to see misses (correct, the origin must always be consulted for authenticated dynamic content). If the endpoint is using your custom cache policy with no Authorization in the key, a second identical request from the same edge location may or may not be a cache hit depending on whether your origin returned (which would prevent caching regardless).

For a fully cacheable endpoint (e.g., a public product listing) the second identical request should return, proving the cache key does not include Authorization even though Authorization was forwarded.

Step 7, Verify response headers

Inspect the response headers:

Look for:

If you see these headers, the response headers policy is being applied at the edge.

Step 8, Compare hit rates

Return to CloudFront Monitoring and compare the cache hit rate to your Step 1 baseline. If your cache policy has a lean key (no Authorization, no noisy cookies), the hit rate should hold steady or improve. If it dropped, something in the cache policy is still unnecessarily broad, inspect which headers/cookies you included.

Produce the artifact.

Below is an AWS CLI skeleton for all three policies. Replace values in with your own. Run these commands in order: cache policy first (its ID is needed for the behavior update), then origin request policy, then response headers policy, then the behavior update.
Console path note: CloudFront Console becomes Distributions becomes your distribution becomes Behaviors tab becomes Edit behavior becomes scroll to "Cache and origin request settings" becomes toggle to "Use a cache policy and origin request policy" becomes use the dropdowns to attach each policy.

Pitfalls.

Pitfall 1: Leaving ForwardedValues and the new policies both present.

The console prevents this, switching to the policy model removes the legacy block. But in the API or CloudFormation/Terraform, you can accidentally leave a partially migrated state where ForwardedValues is still populated. CloudFront will reject the update with a validation error. Fix: remove the ForwardedValues block entirely when you add a CachePolicyId.

Pitfall 2: Assuming "forwarded to origin" means "in the cache key".

In the legacy model this was true. In the new model it is explicitly not. An origin request policy that forwards does NOT cause CloudFront to key the cache per user agent, the cache key comes only from the cache policy. Confusion here leads to over broad cache policies ("I'll just add everything to the key to be safe") which recreates the legacy problem. Fix: keep the cache key minimal; use the origin request policy for operational data.

Pitfall 3: Trying to explicitly list Authorization in a custom origin request policy.

As noted above, this is not permitted by the API and will return a validation error. The fix depends on your requirement:
If the response genuinely varies per token and you want CloudFront to cache per user: add Authorization to the cache policy header list. Understand that your hit rate will be low (one cached object per user per URL).
If the endpoint must never be cached (e.g., an auth gated API): use CachingDisabled + AllViewerExceptHostHeader. CloudFront will forward Authorization and never cache the response.
If the response is shared across users but your origin still needs the token for audit/logging: reconsider your architecture. CloudFront is not a great fit for per request auth forwarding on cached content, use Lambda@Edge or CloudFront Functions to strip/replace auth before caching (covered in rung 8).

Pitfall 4: Response headers policy silently overriding origin headers.

The flag in a security header config means CloudFront's value wins over whatever the origin sent. If your origin already sets but the response headers policy sets SAMEORIGIN with, viewers will see SAMEORIGIN. This can loosen security unintentionally. Fix: audit your origin's outgoing headers first. Set when you only want to add a header if the origin did not send one.

Pitfall 5: Broad origin request policies hurting origin capacity.

Using AllViewer or AllViewerExceptHostHeader is convenient, but it forwards every header the viewer sends, including headers that balloon request size or trigger origin side logic you do not intend. On high traffic distributions this can increase origin load and data transfer costs. Fix: prefer a narrow custom origin request policy that whitelists only the headers your origin actually uses. Audit origin logs after switching.

Pitfall 6: Cache policy query string whitelist out of sync with origin routing.

If your origin routes on but your cache policy only whitelists category and page, CloudFront will strip region from the cache key, meaning all regional variants collapse into one cached copy. The wrong region's content is then served to all users. Fix: whenever the origin uses a query string for content differentiation, that string must be in the cache policy whitelist.

Pitfall 7: Forgetting that managed policy IDs are region independent but version specific.

Managed policies have stable IDs (GUIDs) published in the docs. If you reference a managed policy by ID in Terraform or CloudFormation, pin to the documented ID and verify it against current docs before deploying to a new account or region. AWS rarely changes these IDs but does add new managed policies over time; check current docs for the canonical list.

Terms used.

Cache policy, A named CloudFront resource that defines (a) which dimensions of a viewer request form the cache key and (b) the TTL bounds applied to cached objects. Replaces the inline ForwardedValues field in the legacy model.

Origin request policy, A named CloudFront resource that declares additional headers, cookies, and query strings to include in the request CloudFront sends to the origin, beyond what is already in the cache key. These additions do not affect the cache key.

Response headers policy, A named CloudFront resource applied to outbound responses, injecting or overriding HTTP headers before they reach the viewer. Has no effect on the cache key or origin requests.

Forwarded values (legacy cache settings), The old inline configuration on a cache behavior that conflated forwarding with cache key inclusion. Still functional but considered legacy; AWS recommends migrating to the three policy model.

Cache key, The set of request attributes CloudFront uses to determine whether a cached object can serve an incoming request. Defined entirely by the cache policy.

Cache policy TTL bounds, The minimum, default, and maximum TTL values in a cache policy. These constrain (but do not override) the origin's header, the actual TTL is clamped within MinTTL, MaxTTL, defaulting to DefaultTTL when the origin sends no caching directive.

Override flag, A boolean in each response headers policy security header config that determines whether CloudFront's value replaces the origin's value (true) or only fills in when the origin did not send the header (false).

AllViewerExceptHostHeader, A managed origin request policy that forwards all viewer headers, cookies, and query strings except the Host header (which must be the distribution domain or the origin host, not the viewer's value). The standard choice when you need broad header forwarding without rewriting the Host.

CachingDisabled, A managed cache policy with MinTTL = DefaultTTL = MaxTTL = 0. Effectively turns off caching for that behavior; every request goes to the origin. Check current docs for exact TTL values.

SecurityHeadersPolicy, A managed response headers policy that adds a standard set of browser security headers (HSTS, ) with sensible defaults.

Going deeper.

The three policy architecture solves the "what reaches the origin" problem at the forwarding layer. The next rung introduces a different kind of origin layer power: programmable compute that runs before the cache is consulted or after the origin responds.

What to study next:
Lambda@Edge and CloudFront Functions (rung 8), Once you can declaratively forward headers with policies, you will eventually hit a wall: what if the forwarding logic is conditional, or you need to rewrite the URI, or you need to make a sub request? That is where edge compute enters. Rung 8 maps the request lifecycle from rung 3 onto two compute models, teaches you which trigger points each can attach to, and makes the four lifecycle phases programmable.
AWS documentation: Understanding how origin request policies and cache policies work together, The "how they interact" page in the CloudFront Developer Guide has a precise table of which request fields come from where (viewer request, cache policy, origin request policy, static origin config). Worth reading once in full.
CloudFront cache key and origin request policy API reference, For Terraform and CloudFormation users: understand CachePolicyConfig and OriginRequestPolicyConfig shapes, the ParametersInCacheKeyAndForwardedToOrigin nesting, and how TTL fields map to the console fields.
Your own distribution's cache hit metrics, After completing this lesson's workflow, monitor the hit rate for 24, 48 hours. A policy migration done correctly should maintain or improve the rate. A rate that drops is diagnostic: something in the new cache policy is broader than intended, or the origin started returning for reasons worth investigating.

The bridge sentence: once you can declaratively control what the cache key contains and what the origin hears, the natural next step is to make that logic conditional and dynamic, which is exactly what CloudFront Functions and Lambda@Edge provide.


Part 12. Edge Compute Functions And Lambda Edge.

Edge Compute: CloudFront Functions and Lambda@Edge.
The request flow becomes programmable: Two very different tools, a hard capability split, and the judgment to know which one belongs where.

Tier: Advanced Lesson handle: Ship a CloudFront Function on viewer request (URL rewrite / header normalization), then implement an origin request Lambda@Edge that makes a network call, and articulate why each lives where it does.

Intuition.

Imagine a highway toll booth. Every single car that enters the highway passes through a toll booth, there are thousands of cars a minute, the interaction lasts about one second, and the booth agent can only do one thing: glance at the plate, stamp the ticket, wave you through. There is no time to make a phone call, look something up in a database, or inspect what's in the trunk. Speed is the only thing that matters.

Now imagine a weigh station a few miles down the road. Only trucks that are flagged stop there. The inspector has a real office with a computer, a phone, and time. She can call the DMV, check manifests, walk around the vehicle. It takes a few minutes. That's fine, it doesn't happen to every vehicle, and the extra capability is worth the cost.

CloudFront Functions is the toll booth. It runs on every single viewer request or response at the edge location closest to the viewer. Its job is the lightest possible manipulation, rewrite a URL, add a header, redirect a path, and it must finish in under a millisecond. It has no phone (no network access), no trunk (no request body), and no filing cabinet (no filesystem). It has just enough room to look at the headers and URL and make a decision.

Lambda@Edge is the weigh station. It runs at one of the four trigger points, and for origin facing triggers it only fires on a cache miss, so it is not hammered by every request. It has a real Lambda runtime: you can make HTTP calls to external APIs, read environment configuration, inspect request bodies, write to DynamoDB. It costs more and takes longer, but it can do things the toll booth physically cannot.

The whole skill of edge compute is knowing which tool goes in which lane, and never letting the weigh station sit in the toll booth lane.

What's actually happening.

The four trigger points (revisited from rung 3).

CloudFront's request lifecycle has four hooks where you can intercept and modify traffic:

This table is the most important thing to internalize. Viewer facing triggers run on every request, including cache hits. Origin facing triggers run only on cache misses. That asymmetry is why the capability limits are different: you physically cannot afford heavy compute on every viewer request at global scale.

CloudFront Functions, the toll booth in detail.

CloudFront Functions run inside CloudFront itself, not inside a Lambda execution environment. AWS built a purpose built, ultra lightweight JavaScript runtime that lives directly in the edge PoP.

What it can do:
Read and write request/response headers
Read and rewrite the URL (path and query string)
Return a synthetic response (redirect, 403, etc.) without hitting the cache or origin
Read viewer geo metadata (country, region) injected by CloudFront

What it cannot do:
Make outbound network calls (no fetch, no SDK calls)
Access the request or response body
Access the filesystem
Use Node.js built in modules or any npm packages
Run for more than a sub millisecond wall clock time

Hard limits (verify current numbers in AWS docs, these figures reflect the docs as of mid 2026):
Function code package: 10 KB maximum (compressed)
Memory: 2 MB
Execution time: sub millisecond (AWS targets 1 ms; the quota is expressed as a compute utilization limit, not a wall clock timeout you set)
Triggers: viewer request and viewer response only
Runtime: JavaScript (ES 5.1 strict mode plus a limited ES 6+ subset); no Node.js APIs

The 10 KB package limit is the one engineers most often collide with. A function that tries to embed a lookup table or any real logic quickly exceeds it. The right mental model: a CloudFront Function is a routing decision, not a computation.

Pricing: CloudFront Functions are priced per invocation at a rate significantly lower than Lambda@Edge, check the current CloudFront pricing page for exact figures, but the order of magnitude difference at high request volumes (hundreds of millions per month) is roughly 10 no cheaper than Lambda@Edge for equivalent invocations.

Lambda@Edge, the weigh station in detail.

Lambda@Edge functions are normal AWS Lambda functions, authored in us east 1 (N. Virginia), and replicated by CloudFront to regional edge caches across the world. They run in a real Lambda execution environment, Node.js (currently up to Node 22) or Python (currently up to Python 3.13); check current docs for the latest supported runtimes.

What it can do that CloudFront Functions cannot:
Make outbound network calls (call DynamoDB, a REST API, a signing service, anything)
Access the request body (on origin request and origin response; viewer triggers have a body size limit, check current docs)
Use Node.js built in modules and npm packages (within the deployment package size limit)
Access environment variables
Run for seconds, not microseconds
Generate or modify response bodies

Hard limits by trigger type (verify in current AWS docs, figures reflect mid 2026 documentation):

The asymmetry between viewer and origin triggers is intentional and mirrors the traffic asymmetry: viewer triggers fire on every request, so they're constrained. Origin triggers fire only on cache misses, so AWS can afford to give them full Lambda resources.

Deployment constraint: Lambda@Edge functions must be deployed in us east 1 and associated with a CloudFront distribution. CloudFront then replicates the function to the regional edge caches it needs. You cannot deploy Lambda@Edge to an arbitrary region. This is a common first hour gotcha.

Execution environment persistence: Lambda@Edge reuses execution environments across invocations (the standard Lambda warm start model). You can use the module level initialization zone for one time setup, but you cannot assume the environment persists across all invocations, and you must not store mutable per request state there.

Pricing: Lambda@Edge charges both per invocation and per GB second of compute duration (similar to standard Lambda but at a different rate). Check the current Lambda@Edge pricing page, at very high traffic volumes the cost difference versus CloudFront Functions is substantial, which is one reason to default to CloudFront Functions whenever the capability fits.

The decision rule.

The most common patterns:

The workflow (copy this).

Part A, CloudFront Function: viewer request URL rewrite.

Goal: Any request for rewrites to before the cache key is evaluated, so a single page app serves all blog routes without a redirect round trip.

Step 1, Open the CloudFront console and navigate to Functions.
In the left nav: Functions becomes Create function. Name it. Runtime will be (the current runtime; check the console for the latest available option).

Step 2, Write the function code.
Paste the code shown in the "Produce the artifact" section below into the editor.

Step 3, Save and test.
Use the "Test" tab. Set Event type to. Construct a test event with URI. Verify the output shows URI rewritten to and the query string contains.

Step 4, Publish the function.
Click "Publish function". Functions are not live until published; a draft version exists for testing only.

Step 5, Associate with a distribution.
In the function's "Associated distributions" tab becomes Add association becomes select your distribution becomes Cache behavior: becomes Event type: becomes Save.

Step 6, Verify in the browser.
Request. Check the response, the app should serve the SPA, and the underlying cache key should show the rewritten URL. Inspect to confirm the behavior is active.

Part B, Lambda@Edge: origin request with a network call.

Goal: On every origin request (cache miss), fetch a feature flag value from an external configuration API and inject it as a custom header  so the origin can read it without the viewer ever knowing the call happened.

Step 1, Create the Lambda function in us east 1.
Open the Lambda console, ensure your region selector says. Create function becomes Author from scratch becomes Runtime: Node.js (latest available) becomes Architecture: x86 64 (Lambda@Edge does not support arm64 at time of writing, verify in current docs).

Step 2, Write the handler (see "Produce the artifact").

Step 3, Deploy a version.
Lambda@Edge requires a published version (not $LATEST). Actions becomes Publish new version.

Step 4, Add the CloudFront trigger.
In the function's configuration becomes Triggers becomes Add trigger becomes CloudFront becomes Deploy to Lambda@Edge becomes Select your distribution becomes Cache behavior becomes Event type: Origin Request becomes Confirm. AWS will replicate the function.

Step 5, Verify.
Make a request that will miss the cache (invalidate the path or use a cache busting query string that's included in the cache key). Check origin logs for the header arriving. The header should not be visible in the viewer response unless you explicitly forward it.

Produce the artifact.

CloudFront Function: blog URL rewrite.

Key points:
No require, no fetch, no console.log in production (logs are captured but cost compute time).
The event.request.querystring object in is a structured object, not a raw string. Each key maps to or. Do not treat it as a query string literal, this is the single most common CloudFront Functions authoring mistake.
The function returns the (modified) request object to continue normal processing, or can return a response object to short circuit with a synthetic response.

Lambda@Edge: origin request feature flag injection.

Key points:
The event structure is, not event.request like CloudFront Functions. The cf wrapper is specific to Lambda@Edge.
Headers in Lambda@Edge are arrays of objects (to support multiple values for the same header name). A single value header is still an array of length 1.
The module level cachedFlags variable shows the warm start pattern: the first invocation on a cold container pays the network cost; subsequent invocations in the same container reuse the cached value for up to 30 seconds. This is not reliable across all edge locations simultaneously, each regional container has its own cache.
You must add to your origin request policy (from rung 7) so CloudFront actually forwards it to the origin. Headers added by edge functions that are not in the policy may be stripped.
The function must be published as a versioned ARN and the trigger must reference that ARN, not $LATEST.

Why this placement is correct.

CloudFront Function on viewer request: The URL rewrite must happen before the cache key is evaluated, otherwise, and would be treated as two different cache entries and you'd get a miss on every SPA route. It also must happen on cache hits (so the rewrite applies even when CloudFront is serving from cache and never calls the origin). The operation is pure string manipulation with no network access needed. CloudFront Function is the only tool that hits all three constraints: pre cache key, on every request, no network needed.

Lambda@Edge on origin request: The feature flag fetch requires a live outbound HTTPS call. CloudFront Functions cannot make network calls, full stop. The origin request trigger fires only on cache misses, which is appropriate: flags are fetched fresh when a new response needs to be generated, and the response (including the injected header's effect) is then cached according to normal TTL rules. Putting this on viewer request would fire it on cache hits too, wasting the network round trip on every single viewer request, exactly the wrong behavior for an expensive external call.

Pitfalls.

Pitfall 1: Treating event.request.querystring as a raw string in CloudFront Functions.
The runtime uses a structured querystring object. Writing will break. Use the structured form. Always test with the built in test harness before publishing. The older runtime used raw strings, if you find old examples online they may use the wrong format.

Pitfall 2: Deploying a Lambda@Edge function outside us east 1.
The Lambda console will let you create functions in any region, but CloudFront will only let you associate a function with a distribution if it was created in us east 1 and published as a numbered version. If you try to add a trigger for a function in eu west 1, you'll get an opaque permission error. Always create Lambda@Edge functions in us east 1 from the start.

Pitfall 3: Referencing $LATEST as the Lambda@Edge trigger.
CloudFront requires a published version ARN (e.g., ). Using $LATEST is not supported and will be rejected. Every time you update the function you must publish a new version and update the CloudFront trigger to point to it. This is a deployment workflow change from regular Lambda where $LATEST is often acceptable.

Pitfall 4: Making network calls in a viewer request Lambda@Edge and wondering why costs are high.
Lambda@Edge on viewer request fires on every viewer request, including cache hits. If your function makes a network call, that call happens on every single request your distribution serves, not just on misses. At meaningful traffic volumes this is both expensive and slow. Reserve network calls for origin request or origin response triggers where they only fire on misses, or use the module level caching pattern shown above to amortize the cost across warm invocations.

Pitfall 5: Forgetting to add custom headers to the origin request policy.
A Lambda@Edge origin request function that adds to the request will have that header stripped by CloudFront unless is listed in the origin request policy attached to the cache behavior. The same rule applies to CloudFront Functions. Headers not in the policy never reach the origin. This is covered in rung 7, if you haven't done that rung, the short version is: custom headers forwarded by edge functions must be explicitly allowed in the policy.

Pitfall 6: Exceeding the CloudFront Function 10 KB package limit.
The limit is small enough that embedding a lookup table, a JWT signing key, or any non trivial logic will exceed it quickly. If you find yourself hitting this limit, the right response is usually to move to Lambda@Edge, not to try to squeeze the code down. The 10 KB limit is a design signal, not a packaging challenge.

Pitfall 7: Assuming Lambda@Edge execution environments are consistent across edge locations.
Lambda@Edge replicates your function to multiple regional edge caches. Each regional deployment has its own pool of Lambda execution environments. Module level state (like the cachedFlags variable above) is not shared across regions or even across containers within the same region. Do not use module level state for anything that requires global consistency, use DynamoDB global tables, ElastiCache Global Datastore, or accept eventual consistency.

Pitfall 8: Using Lambda@Edge arm64 architecture.
As of mid 2026, Lambda@Edge supports x86 64 only. If you create a Lambda function with arm64 architecture (Graviton) and try to associate it with a CloudFront trigger, the association will fail. Always check current docs, this is the kind of limit that changes over time.

Terms used.

CloudFront Function, A lightweight, sub millisecond JavaScript function that runs directly inside CloudFront edge locations. Supports viewer request and viewer response triggers only. Cannot make network calls or access request bodies. Priced per invocation at a lower rate than Lambda@Edge.

Lambda@Edge, A standard AWS Lambda function deployed in us east 1 and replicated by CloudFront to regional edge caches. Supports all four trigger points. Can make network calls, access request bodies (with size limits), and use any Lambda supported runtime. Charged per invocation and per GB second of execution.

Viewer trigger, A hook point (viewer request or viewer response) that fires on every viewer interaction with CloudFront, including cache hits. Runs inside the edge PoP closest to the viewer.

Origin trigger, A hook point (origin request or origin response) that fires only on cache misses, when CloudFront needs to contact the origin. Runs at the regional edge cache, not the viewer PoP., The current CloudFront Functions runtime. Uses a structured querystring and headers object model rather than raw strings. Always verify which runtime version is current in the AWS console.

Structured querystring object, The format CloudFront Functions use to represent query parameters: for single value params, or for multi value. Not a raw query string., The path to the CloudFront request object inside a Lambda@Edge handler event. Different from the event.request path used in CloudFront Functions, a common source of copy paste bugs between the two environments.

Published version (Lambda@Edge), A numbered, immutable snapshot of a Lambda function (e.g., version ). Lambda@Edge requires a published version ARN in the CloudFront trigger; $LATEST is not accepted.

Module level cache, Variables initialized outside the Lambda handler function. They persist across warm invocations within the same execution environment but are not shared across containers, regions, or cold starts. Useful for amortizing expensive one time setup (like network fetches or SDK client initialization) across multiple invocations.

Warm start, A Lambda invocation that reuses an existing execution environment, avoiding the initialization overhead of a cold start. Module level code does not re run on warm starts.

Going deeper.

What to study next:
CloudFront Functions runtime reference, Read the structured request/response object documentation in full. The header and querystring models have edge cases (multi value headers, URI encoding) that matter in production. The AWS Developer Guide has a complete event structure reference.
Lambda@Edge advanced patterns, Study the dynamic origin selection pattern (origin request modifies request.origin to route to different backends per tenant) and the response generation pattern (returning a synthetic response from origin request to serve from a data store without an HTTP origin at all).
IAM execution roles for Lambda@Edge, Lambda@Edge functions need a trust policy that allows both lambda.amazonaws.com and edgelambda.amazonaws.com to assume the role. Standard Lambda roles omit the edgelambda principal and the association step fails. Keep a template role ready.
CloudWatch Logs for Lambda@Edge, Logs are written to the CloudWatch log group in the region where the function executed (the regional edge cache region), not us east 1. This surprises nearly everyone the first time they try to debug. You may need to check multiple regional log groups.
Cost modeling, At scale, the viewer request trigger volume is the dominant cost driver. Work through a concrete calculation: if you have 100 million viewer requests per day and are deciding between CloudFront Functions and Lambda@Edge viewer request, what does each cost? Use current pricing pages.

Bridge to rung 9: Rung 9 covers signed URLs, signed cookies, and key groups, the access control layer for private content. CloudFront Functions and Lambda@Edge are relevant there too: a common pattern is to validate a signed token at the edge (in a viewer request function) rather than forwarding the token to the origin. You now have the tools to implement that pattern. Rung 9 will show you what the token itself looks like and how CloudFront's native signing mechanism works alongside (or instead of) custom edge logic.


Part 13. Private Content Https And Compression.

L09, Private Content, HTTPS, and Compression.
Production grade CloudFront: Gate content behind signed cookies, terminate TLS on your own domain, and let the edge compress everything, all three working together.

Tier: Expert Lesson handle: Serve a gated asset behind CloudFront signed cookies validated by a trusted key group, attach a custom domain ACM certificate with a sane minimum TLS version, and enable Brotli/Gzip compression, verifying that only signed viewers get 200s, the cert serves your domain, and compressed responses are cached correctly.

Intuition.

Imagine a private cinema. The lobby is open to anyone, they can see the marquee and buy a ticket. But the screening room door only opens if the bouncer checks a stamp on your wrist. The stamp was applied by the box office using their official ink roller. Anyone who tries to forge the stamp fails, because the bouncer has a reference copy of the pattern locked in a safe.

That is the signed cookie model in one sentence. CloudFront is the screening room bouncer. Your application server is the box office. The key group is the reference copy in the safe. The stamp on the wrist is three cookies, and.

Now extend the analogy: the cinema also runs over a secure, encrypted tunnel (HTTPS), uses your cinema's brand name on the door rather than a generic AWS address (custom domain + ACM certificate), and shrinks all video assets before handing them through the tunnel so it's faster (Brotli/Gzip compression). This lesson wires all three together on one distribution.

What's actually happening.

The two access control models: signed URLs vs. signed cookies.

Signed URLs protect a single object. The signature is embedded in the query string:

Every asset needs its own signed URL. That works for single download scenarios (a report, an invoice) but falls apart the moment a page loads dozens of images or a video player needs a dozen HLS segment files, you'd need a signed URL per file, and every link in the HTML would have to be rewritten.

Signed cookies protect a path or a set of paths in one shot. Your application sets three response headers. The browser then attaches those cookies automatically to every subsequent CloudFront request for matching paths. One handshake, many assets. This is the right model for gated courses, video libraries, or anything with more than one protected file.

When to use which:
One object, short lived link, share by URL needed becomes signed URL
Many objects, session scoped access, page loads dozens of assets becomes signed cookies
Both are needed in the same distribution becomes you can mix them; behaviours are per path pattern

The three cookies in detail.

For a custom policy (the flexible variant; use this by default), CloudFront looks for:

For a canned policy (simpler, URL only), is replaced by (a plain Unix timestamp). Canned policies cannot restrict by IP or path wildcard, so custom policies are almost always the right choice in real production.

Trusted key groups, why they replaced trusted signers.

The legacy model required a CloudFront key pair created under the AWS root account. Root account involvement for routine key rotation is an operational risk and a security best practice violation.

The modern model, trusted key groups, decouples key management from the root account:
You generate a key pair locally (RSA 2048 or ECDSA P 256).
You upload only the public key to CloudFront (IAM permissioned, no root required).
You create a key group that bundles one or more public keys.
You reference the key group on a cache behaviour's "Restrict viewer access" setting.
Your application signs cookies with the private key you keep in a secret store (AWS Secrets Manager or Parameter Store SecureString).

AWS explicitly recommends key groups over the legacy approach. ECDSA P 256 keys are supported and produce significantly smaller signatures and faster generation than RSA 2048, worth using if your signing library supports it. Check current AWS docs for the exact list of supported algorithms, as this can change.

The signing flow end to end.

CloudFront validates the signature against the public key in the key group before ever touching the origin. If the signature is invalid or the policy has expired, CloudFront returns 403, the origin never receives the request.

This stacks on top of OAC (from rung 2): the S3 bucket remains locked, direct S3 access returns 403, unauthenticated CloudFront access returns 403, only signed CloudFront requests return 200.

HTTPS: ACM certificates and the region constraint.

CloudFront is a global service, but ACM (AWS Certificate Manager) is regional. For CloudFront specifically, the certificate must be requested or imported in us east 1 (N. Virginia), regardless of where your origin or your users are. This is the single most common HTTPS setup mistake. If you request your cert in ap southeast 1 and try to attach it to CloudFront, the console won't list it and the API will reject it.

The certificate flow:
Request a public cert in ACM in us east 1.
Validate ownership, DNS validation (add a CNAME to Route 53) is far easier than email validation and is what AWS recommends.
Once issued (usually a few minutes with Route 53), attach it to the CloudFront distribution under "Custom SSL Certificate".
Add the domain as an Alternate Domain Name (CNAME) on the distribution.

SNI vs. dedicated IP:
SNI (Server Name Indication), free, works with all modern browsers and HTTP clients. The client sends the hostname in the TLS handshake so CloudFront knows which certificate to serve before the connection is established. Use SNI.
Dedicated IP, a fixed IP per edge location; costs extra per month (check current AWS pricing for exact figures). Required only for genuinely old clients that don't support SNI (legacy embedded devices, some ancient Android versions). Almost never needed for new projects.

Minimum TLS version:
CloudFront lets you choose a security policy that bundles a minimum TLS version with an allowed cipher suite list. The options at time of writing range from TLS 1.0 (do not use) through TLS 1.3. The current recommended setting for most distributions is TLSv1.2 2021 or TLSv1.2 2019, both drop TLS 1.0/1.1 and allow only strong ciphers. If your audience is entirely modern browsers, you can go further with a TLS 1.3 only policy. Check the current CloudFront documentation for the exact policy names and their cipher lists, as AWS adds new policies over time.

Viewer vs. Origin Protocol Policy:

For an S3 origin with OAC, protocol policy between CloudFront and S3 is always HTTPS, S3 only exposes HTTPS for OAC signed requests. For custom origins (ALB, API Gateway), set both viewer and origin policies to HTTPS only or redirect + HTTPS only.

Compression: Brotli, Gzip, and the cache key.

CloudFront can compress responses at the edge. When enabled, it compresses objects that aren't already compressed, before caching and serving them. There are two important mechanics to understand:

Normalization, not pass through. When compression is enabled in the cache policy (via EnableAcceptEncodingBrotli / EnableAcceptEncodingGzip), CloudFront does not pass the raw header from the viewer to the cache key. Instead it normalises it into a small set of canonical values, gzip, br, or empty. This means that browsers that send and browsers that send just get treated as the same cache bucket, so one compressed copy serves all Brotli capable viewers.

Edge compression vs. origin compression. If your origin sends pre compressed responses (with or ), CloudFront caches that pre compressed body and serves it as is. If your origin sends uncompressed responses and you have edge compression enabled, CloudFront compresses at the edge before caching. Do not enable both: serving an already Gzip encoded body through a second Gzip pass breaks the response.

The Accept Encoding / origin request policy interaction. If compression is enabled in the cache policy, do not also forward in the origin request policy. CloudFront adds the header to origin requests automatically when needed. Forwarding it manually via an origin request policy has no effect and can cause confusion.

What gets compressed: CloudFront compresses text based content, HTML, CSS, JavaScript, JSON, SVG, plain text. Binary formats (JPEG, PNG, WebP, MP4, already compressed archives) are not compressed by the edge because they don't benefit and the CPU cost is wasted. The minimum object size for edge compression is typically a few hundred bytes, very small objects aren't worth compressing. Check current AWS docs for the exact threshold.

Brotli vs. Gzip: Brotli generally achieves better compression ratios than Gzip (AWS has cited around 20 24% smaller for web content), but Brotli decompression is slightly more CPU intensive on the client. All modern browsers support Brotli. Enable both so Brotli capable viewers get the better encoding and legacy viewers fall back to Gzip.

The workflow (copy this).

Phase 1, Generate a key pair and configure signing infrastructure.

Step 1.1, Generate an ECDSA P 256 key pair locally

Keep out of version control. Store it in AWS Secrets Manager or SSM Parameter Store as a SecureString immediately.

Step 1.2, Upload the public key to CloudFront

AWS Console: CloudFront becomes Key management becomes Public keys becomes Create public key.
Name: something memorable (e.g., )
Key: paste the contents of

Copy the Key ID, you'll need it when signing cookies and when creating the key group.

Step 1.3, Create a key group

AWS Console: CloudFront becomes Key management becomes Key groups becomes Create key group.
Name: e.g.,
Public keys: select the key you just created

A key group can hold multiple keys, this enables zero downtime key rotation (add the new key, update signing code, remove the old key).

Step 1.4, Enable "Restrict viewer access" on the protected cache behaviour

In your distribution's cache behaviour for:
Restrict viewer access: Yes
Trusted authorization type: Trusted key groups
Trusted key groups: select

Phase 2, Sign cookies in your application.

Step 2.1, Build the policy document

For a custom policy you can also add DateGreaterThan (not before) and IpAddress conditions. The Resource can be an exact URL or a wildcard path, using a wildcard here is exactly what makes signed cookies powerful: one signature covers the whole path.

Step 2.2, Sign and base64 encode

The signature is computed over the policy JSON (minified, no extra whitespace) using ECDSA P 256 with SHA 256. CloudFront requires a specific base64 variant: becomes, becomes, becomes. This is not standard URL safe base64, apply those three character substitutions explicitly.

Node.js example:

Step 2.3, Set the cookies in your response

Set to match the protected path. Secure is required because the distribution will be HTTPS only. is needed if the cookie is set on a different domain from the one the browser navigates, common if the signing endpoint is on api.example.com and the assets are on cdn.example.com.

Phase 3, ACM certificate and custom domain.

Step 3.1, Request a certificate in us east 1

Switch your console region to US East (N. Virginia) before this step. This is not optional.

ACM becomes Request certificate becomes Public certificate.
Fully qualified domain name: cdn.example.com (your desired CDN hostname)
Validation method: DNS validation
Add the CNAME record to Route 53 (or your DNS provider)

Wait for status to change to "Issued", typically a few minutes with Route 53.

Step 3.2, Attach the certificate to the distribution

Distribution becomes Settings becomes Edit:
Alternate domain names (CNAMEs): add cdn.example.com
Custom SSL certificate: select your newly issued cert (it will appear in the dropdown only after status is "Issued" and you are looking at the distribution from any region, the cert is global once issued)
SSL/TLS certificate: Custom SSL Certificate
Security policy: TLSv1.2 2021 (recommended; check current docs for the latest)
Supported HTTP versions: HTTP/2 and HTTP/3 if available (check current console options)

Step 3.3, Create the DNS alias

In Route 53 (or your DNS provider):
Record type: CNAME (or Alias if using Route 53)
Name: cdn.example.com
Value: your distribution's d1example.cloudfront.net domain

Step 3.4, Set Viewer Protocol Policy

On every cache behaviour:
Viewer Protocol Policy:

This ensures HTTP visitors are redirected rather than refused outright, which is friendlier for first visits.

Phase 4, Enable compression.

Step 4.1, Create or update your cache policy

If you're using the AWS managed CachingOptimized policy, it already has both Gzip and Brotli compression enabled. If you're using a custom cache policy:

Console: CloudFront becomes Policies becomes Cache becomes Create cache policy (or edit existing):
Compress objects automatically: enabled
Accept Encoding: check both Gzip and Brotli

Step 4.2, Attach the cache policy to your static assets behaviour

In the cache behaviour for or:
Cache policy: your compression enabled policy (or CachingOptimized)

Step 4.3, Do not forward Accept Encoding in the origin request policy

If you have a custom origin request policy, verify that is not listed there. CloudFront manages this header automatically when compression is enabled.

Phase 5, Verify.

Verify 1: Signed cookie enforcement

Verify 2: HTTPS and certificate

Or use:

Verify 3: Compression

Verify 4: Direct S3 access still blocked (OAC lockdown from rung 2)

Produce the artifact.

Below is the complete Terraform skeleton for the gated, TLS correct, compressed distribution. Fill in the bracketed placeholders.

Pitfalls.
Certificate in the wrong region.

Symptom: The ACM certificate dropdown in the CloudFront console is empty, or the Terraform aws cloudfront distribution plan errors with "certificate not found."
Fix: The certificate must be in. If you already created it in another region, you cannot move it, request a new one in. In Terraform, use a provider alias with specifically for the aws acm certificate resource.
CloudFront specific base64 encoding for signatures.

Symptom: CloudFront returns 403 for all signed requests even though your logic looks correct.
Fix: CloudFront uses a non standard base64 variant. After standard base64 encoding, replace with, with, and with. Missing any one of these substitutions produces an invalid signature.
Cookie Path doesn't match the protected path pattern.

Symptom: Browser sends the cookies for the root path but not for.
Fix: Set (or the path prefix your distribution behaviour covers) when issuing the cookies. A cookie with works but is overly broad, it sends your signing cookies with every request to the domain, including public paths.
required for cross origin cookie scenarios.

Symptom: Browser sends the signing cookies when the app and CDN are on the same domain, but not when they're on different subdomains or different domains entirely.
Fix: Add and Secure to the headers. requires Secure (HTTPS). If your signing endpoint is on api.example.com and your CDN is on cdn.example.com, the cookies are cross site and won't be sent without this.
Compressing already compressed binary content.

Symptom: Images or videos served through CloudFront are corrupted or return garbled bytes.
Fix: CloudFront skips compression for content types that are already compressed (JPEG, PNG, MP4, etc.), so this usually doesn't happen with the default configuration. But if your origin is sending pre compressed Gzip responses with and you've also enabled CloudFront edge compression, verify that CloudFront isn't double compressing. Check the header on the origin response vs. what CloudFront returns. If the origin pre compresses, you can rely on that and still have edge compression enabled, CloudFront won't re compress objects that already have a header.
Forwarding Accept Encoding in the origin request policy alongside edge compression.

Symptom: Cache hit rate doesn't improve even after enabling compression in the cache policy; some viewers get wrong content encoding.
Fix: Remove from any origin request policy attached to the same cache behaviour. CloudFront's compression normalization handles this header automatically. Including it in an origin request policy is redundant and can produce unexpected behaviour.
Signed cookie expiry timezone confusion.

Symptom: Cookies expire at the wrong time, users are locked out early or late.
Fix: CloudFront's DateLessThan field is a Unix timestamp (seconds since epoch, UTC). Use UTC time math when building the policy. A common mistake is constructing the expiry timestamp in local time and off by the server's UTC offset.
Minimum TLS version too permissive.

Symptom: Security scanners flag your distribution for supporting TLS 1.0 or 1.1.
Fix: Set the security policy to TLSv1.2 2021 or stricter. The default when you first create a distribution may be more permissive than you want. Check current CloudFront documentation for the exact policy name and the cipher suites it permits, AWS updates these periodically.
Key group has no keys after rotation.

Symptom: All signed requests suddenly return 403 after a key rotation.
Fix: Key rotation must be additive then subtractive. First add the new key to the key group. Deploy and verify your signing code works with the new private key. Only then remove the old key from the key group. Removing the old key before deploying new signing code leaves a window where requests are signed with a key CloudFront doesn't trust.
ACM certificate not covering the www subdomain or vice versa.

Symptom: HTTPS works for cdn.example.com but not www.cdn.example.com (or the reverse).
Fix: Request the certificate with a Subject Alternative Name (SAN) covering both, or use a wildcard. Add all hostnames to the distribution's Alternate Domain Names list as well.

Terms used.

Signed URL, A CloudFront URL with an embedded policy and signature in the query string, granting access to a single specific object.

Signed cookie, A set of three cookies (, ) that together grant access to one or more objects matching a path pattern.

Canned policy, The simpler signing policy; specifies only a URL and an expiry time. Uses instead of. Less flexible than a custom policy.

Custom policy, The full signing policy; can restrict by path wildcard, not before time, expiry time, and IP address range. Uses (base64 encoded JSON).

Trusted key group, A CloudFront resource that bundles one or more public keys. When a cache behaviour has a trusted key group, CloudFront validates incoming signed requests against those public keys.

Public key (CloudFront), An RSA 2048 or ECDSA P 256 public key uploaded to CloudFront's key management system, referenced by a key group.

Key rotation, The practice of replacing an old key pair with a new one. In CloudFront, this is done additively: add the new key to the key group, update signing code, then remove the old key.

ACM (AWS Certificate Manager), AWS's managed TLS certificate service. Issues and auto renews public certificates for use with CloudFront and other AWS services. For CloudFront, must be provisioned in.

SNI (Server Name Indication), A TLS extension that allows the client to specify the hostname it's connecting to during the TLS handshake, enabling one IP address to serve certificates for multiple domains. Free on CloudFront; the default choice.

Dedicated IP, A legacy CloudFront option that assigns a dedicated IP per edge location for TLS termination, required only for clients that don't support SNI. Carries an extra cost; check current AWS pricing.

Viewer Protocol Policy, The per behaviour CloudFront setting that controls whether viewers must use HTTPS, are redirected from HTTP, or can use either.

Origin Protocol Policy, The per behaviour CloudFront setting that controls what protocol CloudFront uses to talk to the origin (HTTP only, HTTPS only, or match viewer).

Security policy (TLS), A named CloudFront configuration that sets the minimum TLS protocol version and the permitted cipher suites for viewer facing connections.

Edge compression, CloudFront's ability to compress response bodies at the edge before caching and delivering them, when the origin sends uncompressed content.

Brotli, A lossless compression algorithm with typically better ratios than Gzip for text content. Supported by all modern browsers. CloudFront supports Brotli compression (either from origin or applied at the edge).

Accept Encoding normalization, The process by which CloudFront collapses the viewer's header into a small canonical set of values for the cache key, preventing cache fragmentation from minor variations in the header.

CloudFront specific base64, The character encoding CloudFront requires for signatures: standard base64 with becomes, becomes, becomes.

Going deeper.

This rung closes the gap between "it works" and "it's production safe." To go further:
Key automation: look at managing CloudFront key pairs via AWS Secrets Manager with automatic rotation lambdas, the signing code fetches the private key at runtime, and rotation is transparent.
HSTS and security headers: CloudFront Functions (from rung 8) can inject, and other security headers on every response, hardening your HTTPS setup beyond what the distribution settings alone provide.
Token based access patterns: for short lived, high volume signed URL generation (think: video streaming with per user URL), evaluate signing at the Lambda@Edge level so your origin servers don't bear that CPU load.
Certificate monitoring: ACM auto renews, but distribution level misconfigurations can block renewal. Set a CloudWatch alarm on aws acm certificate days to expiry (available via ACM's own metrics) so expiry is never a surprise.

Bridge to rung 10: You now have a gated, TLS correct, compressed distribution, a complete production artefact. The final rung asks: how do you know it's working well? Rung 10 brings in CloudFront's observability stack, standard metrics, access logs, real time logs, and Cache Statistics, and synthesizes every prior rung into a defensible architecture and a debugging runbook. It's the difference between having built a good distribution and being able to operate, diagnose, and own one.


Part 14. Observability Cost And Architecture.

L10, Observability, Cost, and Whole System Architecture.
Architect's ownership: instrument, diagnose, cost optimize, and defend every design decision in a production CloudFront distribution.

Tier: Master Lesson handle: Produce an architecture diagram + runbook for a real distribution: annotated behaviors/origins/policies/edge functions, a cache hit rate dashboard walkthrough, a step by step diagnosis procedure for a sudden hit rate drop, and a qualitative cost driver analysis with the top three levers to pull.

Intuition.

Imagine you are the operations lead for a newspaper's website. The CDN is your delivery fleet. When everything is working, readers don't think about delivery at all, the page just appears. But the moment something goes wrong, a breaking story hits and origin servers melt, or someone deploys a bad cache control header and every reader gets stale news, you need to know three things immediately:
What is the fleet doing right now? (metrics and real time logs)
Why is it misbehaving? (diagnosis runbook)
What is the fleet costing us, and which lever do I pull first? (cost model)

A CDN engineer who can only configure a distribution is like a pilot who can only take off. Ownership means you can also land the plane in a crosswind, read the instruments, diagnose the wobble, and explain afterward why the fuel burn was higher than planned. That is what this rung is about.

What's actually happening.

The two logging pipelines.

CloudFront exposes two distinct logging systems, each designed for a different job.

Standard logs (v2), sometimes called access logs, record every request after it has been processed. They are delivered in batches to a destination you choose: an S3 bucket, CloudWatch Logs, or Amazon Data Firehose. The delay between a request arriving at the edge and its log record landing in the destination is typically several minutes. Standard logs include dozens of fields covering the request, the response, the edge location that served it, the cache result, TLS details, and more. Enabling standard logging itself is free; you pay only for the destination (S3 storage, CloudWatch ingestion, etc.). Because they are complete, every request, every field, they are the right tool for forensic analysis, billing reconciliation, and long term trend queries.

Real time logs, deliver records to a Kinesis Data Stream within seconds of the request being served. You configure a sampling rate (1, 100 percent of requests) and a subset of fields. CloudFront charges per million log lines delivered (check the current pricing page for the exact rate, as it can change); on top of that you pay for Kinesis shard hours and PUT record fees. Real time logs are the right tool for live dashboards, anomaly detection, and any use case where "several minutes ago" is too stale.

The decision rule is simple: use real time logs when you need to react in seconds (traffic spike, A/B test, active incident); use standard logs for everything else. Running both simultaneously is common in production.

CloudWatch metrics: default versus advanced.

Every CloudFront distribution emits a baseline set of metrics to CloudWatch automatically, in the region (CloudFront is a global service; all its CloudWatch data lands there regardless of where requests originate):
Requests, total request count
BytesDownloaded / BytesUploaded
TotalErrorRate, percentage of all requests that returned 4xx or 5xx
4xxErrorRate / 5xxErrorRate

These are free and always on. They are useful but incomplete: they do not tell you whether those requests hit the cache or fell through to the origin.

Advanced metrics must be explicitly enabled per distribution in the CloudFront console (Monitoring becomes select distribution becomes Enable additional metrics). Once on, they add up to eight more metrics and CloudWatch charges a fixed monthly rate per metric per distribution (check current CloudWatch pricing; the charge is low but non zero). The critical advanced metrics are:

Enable advanced metrics in production. The cost is small; the diagnostic value is large.

The four lifecycle hooks (recap from L3 and L8).

Every request passes through four potential hook points, and at the Master level you must reason about where a problem originates:

A cache hit never touches the bottom half of this diagram. A cache miss traverses the whole chain. Your logs and metrics reflect this: in the log (or in the response header) tells you which branch was taken.

Reading x edge result type in logs.

Standard logs include a field called. Its values are the authoritative source of truth for cache behavior:

A distribution with a healthy hit rate shows Hit as the overwhelming majority. If you see Miss dominating, the diagnosis starts here.

The cache key (recap from L5, now operationalized).

The cache key is the fingerprint CloudFront uses to look up a cached copy. Two requests with identical cache keys share the same cached response. Every element you add to the cache key, a cookie, a query string parameter, a header, creates a new dimension of variation. If you include a session token, every logged in user gets their own cache slot: hit rate approaches zero, and the distribution becomes an expensive proxy.

At the Master level, you choose cache key elements deliberately:
Include only what genuinely changes the response content.
Forward additional data to the origin (via origin request policies) without including it in the cache key.
Normalize query strings and headers before they reach the cache key to prevent spurious misses.

Origin groups and failover.

An origin group pairs a primary origin with one or more secondary (failover) origins and a list of HTTP status codes that trigger failover (e.g., 500, 502, 503, 504). When the primary returns one of those codes, CloudFront retries the request against the secondary automatically, within the same viewer request, with no DNS change required.

Origin failover is request scoped: it reacts to a failed individual request, not to a regional health signal. This makes it complementary to, not a replacement for, Route 53 health check based DNS failover. The recommended pattern is to use both: Route 53 handles the regional verdict (all traffic shifts away from a failed region), and the origin group catches in flight requests during the transition window.

When to use an origin group vs. multiple behaviors:
Origin group = same content, redundant sources (primary + hot spare).
Multiple behaviors = different content types or different origins by path (e.g., becomes ALB, becomes S3).

The shape of an origin group, expressed the way DistributionConfig carries it:

Cost model: the five dials.

CloudFront charges break into five categories. Check the official pricing page for exact current rates; the relative magnitudes below are the stable insight.
Data transfer out to the internet (egress). The dominant cost for most distributions. Priced per GB, varying significantly by destination region, South America and Australia cost materially more per GB than US East. This is the first dial to pull.
HTTP requests. Priced per ten thousand requests, separately for HTTP and HTTPS (HTTPS costs slightly more). For API heavy workloads or HLS video with short segments, request costs can rival egress costs. The lever here is aggressive caching: every cache hit eliminates the origin request charge and reduces the marginal cost.
Invalidation paths. A monthly allowance of 1,000 paths is included free; above that, there is a per path charge (check current docs). A wildcard like counts as one path. The lever: use versioned/fingerprinted filenames so invalidation is rarely needed.
Edge function invocations. CloudFront Functions are priced per invocation (very cheap per call, but every request at a Viewer trigger is an invocation). Lambda@Edge is priced per invocation and per GB second of execution. If a function runs on every request, volume dominates cost. The lever: attach functions only to behaviors that need them, not the default behavior if most traffic doesn't require the logic.
Real time log lines. Per million lines delivered. At high traffic volumes this adds up. The lever: use sampling (e.g., 10% for steady state dashboards) rather than 100% sampling except during incidents.

Origin Shield (an optional additional caching layer) has its own per request charge for cache misses that pass through it, but it reduces origin egress and request costs, often net positive for geographically distributed traffic.

The workflow (copy this).

Phase 1, Instrument the distribution.

Step 1: Enable advanced CloudWatch metrics.
In the CloudFront console, go to Monitoring, select your distribution, and enable additional metrics. Add a CloudWatch alarm on CacheHitRate with threshold below your baseline (establish the baseline first, a healthy static asset CDN might sit at 85, 95%; a mixed API/static CDN might sit at 50, 70% depending on design).

Step 2: Configure standard logging (v2).
In the distribution's General settings, enable standard logging. Choose a destination, an S3 bucket with a prefix like is the most common choice for long term retention and Athena queries. Enable all fields, or at minimum ensure, and are included.

Step 3: Configure real time logging for the default behavior.
Create a Kinesis Data Stream (start with 1, 2 shards). Create a real time log configuration with a 5, 10% sampling rate and attach it to the default cache behavior. Fields to include at minimum: timestamp.

Step 4: Build a CloudWatch dashboard.
In the CloudWatch console, create a dashboard with the following widgets:
Line graph: CacheHitRate (advanced metric, 1 minute period)
Line graph: TotalErrorRate with stacked
Line graph: OriginLatency (p50 and p99)
Number: Requests (sum, 5 minute window)
Number: BytesDownloaded (sum, 5 minute window)

This is your at a glance health panel. Annotate the dashboard with your baseline ranges so on call engineers know what "normal" looks like.

Step 5: Create Athena tables over standard logs.
In Athena, create an external table pointing to your S3 log bucket. The partition scheme should include year/month/day/hour. This enables ad hoc forensic queries without loading data into a database. AWS provides a CloudFormation template and sample DDL, see the current documentation for the exact column list, as it changes with the v2 log format.

Phase 2, Diagnose a sudden hit rate drop.

This is the core runbook. Drill it until it is automatic.

Step 1: Confirm the drop is real and scope it.
Look at CacheHitRate in CloudWatch. Is it dropping for all behaviors or one? Check the breakdown: if the Requests metric is also spiking, a new traffic pattern may be the cause. If requests are flat and hit rate dropped, the caching configuration changed or the origin started sending different cache control headers.

Step 2: Check distribution in logs.
Run an Athena query over the last 30 minutes of standard logs:

If Miss has jumped sharply, the cache is being bypassed. If Error has jumped, the origin is failing (cross reference with ).

Step 3: Find the URIs with the worst miss rates.

This surfaces which paths are the worst offenders. Often a single API endpoint or a new route was added without caching configuration.

Step 4: Inspect the cache key for the misbehaving behavior.
In the CloudFront console, find the cache behavior that matches the path. Check:
Which cache policy is attached? Does it include volatile cookies or query strings?
Which origin request policy? (Forwarding ≠ caching, but confirm the cache policy is not accidentally forwarding everything)
Did a recent deploy change the origin's headers? (Check OriginLatency, if it rose alongside the hit rate drop, the origin is being hit more often, consistent with more misses)

Step 5: Check the origin's headers directly.
Use curl to hit the origin URL directly (bypassing CloudFront) and inspect the response headers:

Look for, private, or a. Any of these will cause CloudFront to treat the response as uncacheable regardless of the distribution's TTL settings, unless the distribution's minimum TTL is set above zero, which overrides a directive. (See L6 for the precedence rules.) If the origin recently started sending, CloudFront cannot override it, and you need to fix the origin.

Step 6: Check for a cache key explosion.
If the path looks correct and headers look fine, the problem may be a new query string parameter or cookie that is now included in the cache key. Query the logs for the number of distinct cache keys for a sample URI:

If this number is large (thousands of distinct query strings for a single path), the cache key is fragmented. The fix is to update the cache policy to exclude the volatile parameters, or normalize them in a CloudFront Function at the Viewer Request trigger.

Step 7: Correlate with recent deployments.
Check your deployment log. A cache control header regression, a new Lambda@Edge function, a behavior reorder, or a new query string added to an API call are the four most common root causes of a sudden hit rate drop.

Step 8: Validate the fix.
After making the change, watch CacheHitRate in CloudWatch on a 1 minute period. It should recover within a few minutes as new requests start hitting the warmed cache. If the fix involved a cache policy change, note that existing cached objects are not immediately evicted, the old behavior persists until those objects' TTLs expire or you issue an invalidation.

Phase 3, Produce the architecture artifact.

See "Produce the artifact" section below.

Produce the artifact.

3a, Distribution architecture diagram (annotate this template).

For each behavior, document the why, not just the configuration value, but the reasoning that chose it. Example annotation for behavior 1:
uses CachingDisabled because API responses are user specific and change per request. However we still route through CloudFront (not directly to ALB) because: (a) we get TLS termination and the ACM certificate, (b) WAF protection, (c) origin failover between two ALBs, and (d) a Lambda@Edge function at Origin Request validates JWTs before the request reaches the origin, a clean zero latency auth gate.

3b, Cache hit rate dashboard: annotated screenshot template.

Build this in CloudWatch Dashboards. Annotate each widget with interpretation notes:

Dashboard interpretation guide:
CacheHitRate drops + OriginLatency rises + rises: classic cache miss cascade. Origin is being hit directly and struggling. Fix: restore hit rate (find the cache key regression) and consider throttling with WAF while diagnosing.
CacheHitRate stable + OriginLatency stable + spikes: errors are coming from the cache (CloudFront returning cached error responses). Check ErrorCachingMinTTL, if it is set too high, a brief origin blip can result in cached 5xx responses being served for minutes.
CacheHitRate drops + OriginLatency stable + stable: pure cache configuration regression. Origin is healthy but the cache is being bypassed. Start the runbook at Step 4.
CacheHitRate drops + Requests spikes: new traffic burst with a cold cache. Normal after a deploy or a traffic event; should self resolve as the cache warms. If it doesn't recover within 10, 15 minutes, the content may be uncacheable.

The interpretation guide above as a decision path: which metric combination points to which root cause.

3c, Cost driver analysis: the top three levers.

Before pulling any lever, establish a cost baseline. In the AWS Cost Explorer, filter by service = CloudFront and break down by usage type. You will see line items like per region, and. Identify which line item dominates, this tells you which lever matters.

Lever 1: Cache hit rate (the highest leverage single dial)

Every percentage point of hit rate you recover eliminates that fraction of origin requests and their associated data transfer. If your distribution serves 10 TB/day and your hit rate is 60%, 4 TB is being fetched from the origin. Raising hit rate to 80% cuts origin fetch to 2 TB, halving the origin data transfer cost and reducing origin request counts by a third. The compounding effect: better hit rate also reduces origin compute cost (EC2, Lambda, RDS reads), which is not even on your CloudFront bill.

The levers within hit rate:
Tighten the cache key (remove volatile parameters the origin ignores)
Set appropriate TTLs (content that doesn't change should have TTLs measured in days or weeks)
Use versioned filenames for static assets (infinite TTL, zero invalidation)
Enable Origin Shield for globally distributed audiences

Lever 2: Price class and regional traffic routing

CloudFront's price class lets you restrict which edge locations serve your distribution. PriceClass 100 covers US, Canada, and Europe, the cheapest regions. PriceClass 200 adds Asia Pacific and Middle East. PriceClass All includes South America and Australia, which have the highest per GB rates.

If your analytics show that South America contributes 3% of your traffic but 15% of your egress cost (because those requests are large), restricting to PriceClass 100 routes those users to the nearest included edge instead (likely US East or Europe), slightly increasing their latency but potentially cutting your bill. For media streaming with large payloads this can be significant. Check the current pricing page for the exact regional rate differentials, they shift occasionally.

Lever 3: Right size edge compute

Lambda@Edge is priced per invocation and per GB second of execution. If you have a Lambda@Edge function attached to the Viewer Request trigger of a high traffic behavior, it runs on every single request, including cache hits. This is expensive. Strategies to reduce edge compute cost:
Move logic that doesn't need origin data to CloudFront Functions (much cheaper per invocation, check current pricing for the differential).
Move Viewer Request functions to Origin Request if the logic only needs to run on cache misses.
Scope functions to specific behaviors rather than the default catch all behavior.
Eliminate functions that duplicate logic already handled by managed policies (e.g., a function that manually adds CORS headers when the CORS managed response policy would suffice).

Pitfalls.

Pitfall 1: Forgetting that CloudWatch CloudFront metrics land in.

CloudFront is a global service, and all CloudWatch metrics for it are published to the region. If you open the CloudWatch console in and search for your distribution's metrics, you will find nothing. Always switch to when looking at CloudFront metrics. This catches engineers out constantly.

Fix: Set a bookmark for CloudWatch in specifically for CloudFront work. In CloudFormation or Terraform, specify as the provider region for any CloudWatch alarms targeting CloudFront metrics.

Pitfall 2: Treating CacheHitRate as a global number.

The CacheHitRate metric is an aggregate across all behaviors. A 70% aggregate hit rate could mean is at 97% and is at 0%, which is correct for the design, or it could mean inexplicably dropped to 40%. The aggregate tells you something changed; the per URI Athena query tells you what.

Fix: Always drill into logs when the aggregate metric moves. Never act on the aggregate alone.

Pitfall 3: Setting ErrorCachingMinTTL too high.

CloudFront caches error responses for a configurable minimum TTL. If your origin returns a 503 during a brief overload event and your ErrorCachingMinTTL is 300 seconds (the default), CloudFront will serve that cached 503 to every user for the next five minutes, even after the origin has recovered. This turns a 30 second origin blip into a 5 minute outage.

Fix: For dynamic content, set ErrorCachingMinTTL to 0 or a small value (5, 10 seconds) on the relevant behaviors. For static assets where a brief error cache is acceptable, leave the default.

Pitfall 4: Invalidating on every deploy.

Some teams add to their CI/CD pipeline as a "just in case" cache flush after every deployment. This works but has two costs: the invalidation itself (counts against the free monthly allowance, then billed per path, check current pricing), and the cache cold start that follows, during which every request is a miss and origin load spikes.

Fix: Use versioned filenames (content hashed assets) for static content, no invalidation needed ever, because old URLs and new URLs coexist safely. Reserve invalidation for true emergencies: a security sensitive file that must be pulled, or a content error that reached production.

Pitfall 5: Running Lambda@Edge at the Viewer Request trigger for high traffic behaviors.

Lambda@Edge at Viewer Request runs on every viewer request, including cache hits. On a distribution serving millions of requests per minute, this adds up to enormous invocation counts. Lambda@Edge is billed at a higher rate than CloudFront Functions, so this is often a significant and avoidable cost.

Fix: Audit which trigger each Lambda@Edge function is attached to. If the function only needs to run when the cache misses (e.g., it fetches data from a service to construct the origin request), move it to Origin Request. If it's doing simple header manipulation that doesn't require the Node.js runtime, rewrite it as a CloudFront Function.

Pitfall 6: Reading and assuming a high hit rate.

A single curl request showing means that one request hit the cache at that edge location. It says nothing about the distribution wide hit rate. The edge location may have warmed the cache for that path, but hundreds of other paths may be missing constantly.

Fix: Use CacheHitRate in CloudWatch and the Athena query breakdown for the authoritative hit rate picture. Use headers only for debugging individual requests.

Pitfall 7: Neglecting to set up Origin Shield for global distributions.

Without Origin Shield, each of CloudFront's edge locations can independently miss the cache and forward a request to the origin. For a distribution with 20+ active edge locations and a long tail URL space, the origin can see many more requests than the aggregate miss rate suggests, because the same URL might miss at edge location A and edge location B independently before either has cached it.

Fix: Enable Origin Shield in the region closest to your origin. Origin Shield adds a centralized caching tier between edge locations and the origin, collapsing redundant misses into a single origin fetch. Check current pricing, Origin Shield has a per request charge for misses that pass through it, but for most global workloads this is net positive.

Terms used.

Standard logs (v2): CloudFront's access log system that records every request in batches delivered to S3, CloudWatch Logs, or Firehose. Free to enable; destinations have their own costs.

Real time logs: CloudFront's streaming log system that delivers sampled request records to Kinesis within seconds. Billed per million log lines plus destination costs.

Advanced metrics: The optional set of additional CloudWatch metrics (CacheHitRate, OriginLatency, per status error rates) that must be explicitly enabled per distribution. Small fixed monthly cost.: Log field and the authoritative record of how CloudFront resolved a request: Hit, Miss, RefreshHit, Error, etc.

CacheHitRate: The CloudWatch metric (and the conceptual measure) of what percentage of cacheable requests were served from the edge cache rather than the origin. The primary health indicator for a CDN.

OriginLatency: CloudWatch advanced metric measuring the time from CloudFront forwarding a request to the origin until receiving the first byte back. Isolates whether latency is origin side or edge side.

Origin group: A CloudFront construct pairing a primary origin with one or more failover origins and a set of HTTP status codes that trigger the switch. Request scoped failover, not DNS failover.

ErrorCachingMinTTL: Per behavior setting controlling how long CloudFront caches error responses (4xx/5xx) from the origin. Default 300 seconds.

Price class: A distribution level setting that restricts which CloudFront edge location regions serve the distribution, allowing a cost/latency tradeoff by excluding the most expensive regions.

Origin Shield: An optional additional caching layer between CloudFront edge locations and the origin, reducing redundant cache misses from different edge locations hitting the origin independently.

Cache key explosion: The condition where too many elements in the cache key create so many distinct cache slots for a single URL that the cache hit rate approaches zero. The central antipattern in cache key design.

RefreshHit: A cache result type where the object was in the cache but stale; CloudFront revalidated with the origin (which returned 304 Not Modified), and served the cached copy. Counts as a hit for cost purposes but required an origin round trip.

Athena table over logs: An AWS Glue/Athena external table pointed at the S3 bucket containing standard CloudFront logs, enabling SQL queries over raw log data without loading it into a database.

Going deeper.

You have completed the full CloudFront curriculum. The synthesis move from here is to apply this system in a real incident. Pick a production distribution (or a staging environment you can deliberately break) and run the full cycle: enable advanced metrics, configure both logging pipelines, create the CloudWatch dashboard, intentionally break the cache (add a volatile cookie to the cache policy), diagnose the drop using the runbook, and restore it. Document the timeline and root cause explanation as you would write an incident post mortem.

From here, the adjacent subjects that deepen this competency are:
AWS WAF + CloudFront integration, rate limiting, geographic restrictions, managed rule groups, and how WAF decisions interact with caching (a WAF block does not cache).
CloudFront continuous deployment (traffic splitting), CloudFront's native mechanism for canary deployments: split a percentage of traffic to a staging distribution configuration without DNS changes.
AWS Shield Advanced, DDoS protection layered on CloudFront, with its own cost model and integrated CloudWatch metrics for attack detection.
Savings Plans and CloudFront Security Savings Bundle, commitment based pricing for distributions with predictable traffic, often yielding meaningful discounts over pay as you go.

The bridge to infrastructure as code: once you can reason about a distribution's architecture and defend every configuration choice, the next skill is encoding that reasoning in CloudFormation or Terraform so the distribution is reproducible, reviewable, and changeable via pull request rather than console clicks. Everything you learned in this curriculum maps directly to CloudFormation resource properties, the concepts transfer; only the syntax changes.


Part 15. Debug.

AWS CloudFront, CDN: Debugging at Staff Level.
Debugging a CDN is debugging a system you cannot step through: the bug lives at an edge location in another country, the state that matters is a cache entry you can't inspect, and half your "bugs" are actually correct behavior applied to a config you misremember. Staff level here means reasoning from a few external signals to a fault you'll never directly observe.

The hard truth of CloudFront debugging is that you are always one layer removed from the thing that's wrong. You can't attach a debugger to an edge location. You can't dump the cache. You infer everything from response headers, log aggregates, and metrics, and the discipline is knowing which inference is sound and which is a trap. This page is the playbook: how this layer fails, the order you look at things, how you cut the search space, the nightmare bugs, the false trails, and when to stop.

How this layer fails.

CloudFront failures cluster into a handful of characteristic shapes. Learn the shapes and half your triage is pattern matching:
Cache key shatter. A high cardinality element, a session cookie, a, an unbounded query string, got included in the cache key, so every request produces a unique entry and hit rate craters toward zero. The commonest and most damaging CloudFront failure, and it's usually self inflicted by a policy change. See L05: the cache key model.
Staleness / freshness inversion. Content changed at the origin but viewers still get the old copy, a that's too permissive, a Max TTL that overrides a shorter origin directive, or a deploy that reused a filename instead of fingerprinting it. See L06: TTLs, invalidation, and freshness.
Behavior mis routing. A path matched the wrong cache behavior because precedence is top down and someone put a broad pattern above a narrow one, so traffic is being cached as if it were static. See L04: cache behaviors and path routing.
Origin lockdown breakage. OAC/OAI misconfiguration, the bucket policy doesn't grant the distribution, Object Ownership isn't "Bucket owner enforced," or a signed URL/OAC interaction denies a request that should succeed. Manifests as 403s that only happen through CloudFront. See L02: origins and securing S3 with OAC.
TLS / certificate / domain failures. ACM cert not in, minimum TLS version mismatch, SNI issue, or an alternate domain name (CNAME) that doesn't match the cert. Looks like a total outage but is a handshake problem. See L09: private content, HTTPS, and compression.
Edge function faults. A CloudFront Function or Lambda@Edge throws, times out, rewrites the request wrong, or reaches for a capability it doesn't have (a network call from a CloudFront Function). The bug appears only once the function is attached. See L08: edge compute.
Compression / Vary confusion. splits the cache into compressed and uncompressed variants; a viewer gets the wrong encoding or an unexpected miss because the variant they need isn't cached yet.
Cost blowups. Not an error, a bill, data transfer out spiked, or invalidations/edge function invocations ran away. Fails silently until finance notices. See L10: observability, cost, and architecture.

The triage sequence.

The first fifteen minutes have an order, and the order exists to cut the search space before you go deep, not to fix anything yet.
and Age on a live request, first, always. It's the cheapest signal and it bisects the whole problem: Hit vs Miss vs RefreshHit tells you instantly whether you're chasing a caching problem, an origin problem, or a routing problem. Age tells you whether caching is even happening. You do this before opening the console because it's five seconds and it aims everything that follows.
CloudWatch for the timeline, second. Now that you know the shape, find out when and how much. Pull the relevant metric (CacheHitRate, OriginLatency) and find the edge, the moment it changed. A snapshot is a symptom; the timeline is a suspect, because it correlates against your deploy log. This is second because it turns "something's wrong" into "something changed at 14:32."
Correlate the edge time against changes, third. Deploys, cache policy edits, edge function attachments, cert rotations. The overwhelming majority of CloudFront incidents are config caused and self inflicted; if the metric cliff lines up with a change, you've likely found the cause before touching the wire again. This is third because it's the highest probability root cause and it's nearly free to check.
Only now go deep, read the config/policy or aggregate the logs, guided by the shape (step 1) and the suspect change (step 3).

The why of this order: each step is cheaper than the next and each one narrows what the next has to search. Header becomes shape. Metrics becomes timeline. Change correlation becomes suspect. You earn the right to expensive log spelunking by first proving you actually need it.

Localizing the fault.

Every good CloudFront bisection cuts the system at a boundary you can observe from outside. Your job is to pick the cut that halves the search space with one observation:
Edge vs origin: hit CloudFront, then hit the origin directly. The most powerful single cut. curl the URL and curl the origin directly (bypassing the CDN). If the origin misbehaves on direct hit, CloudFront is innocent and you've eliminated the entire CDN in one request. If the origin is clean but CloudFront is wrong, the fault is at the edge, a behavior, policy, or function.
Which behavior matched: test the path boundary. Request a URL that clearly falls in one behavior and one that clearly falls in another. If mis routing is the bug, the two responses diverge in a way that names the offending precedence rule. You're bisecting the ordered behavior list.
Which cache key element shattered: strip inputs one at a time. Replay the request removing one header/cookie/query string per attempt. The removal that makes a persistent Miss become a Hit names the poisoned key component. This is binary search over the cache key.
Which POP / geography: vary your vantage point. A bug at one edge location and not another points at replication lag (Lambda@Edge, cert, or config not fully propagated) rather than a logic error. Requesting from two geographies is a cut along the distribution axis.
With vs without the edge function. Detach the function (or route to a behavior without it) and re test. If the bug vanishes, you've cut the fault into the function's code. Attach and diff is the cleanest cut when a function is in play.
Compressed vs uncompressed: toggle. Request with and without /gzip. If only one variant misbehaves, you've localized to the compression/Vary interaction.

The hard bugs.

These are the ones that eat afternoons. Each has a signature and a way to corner it.

1. The intermittent hit/miss that depends on which POP you land on. You see Hit from home and the user swears it's always Miss. This is the CDN heisenbug: cache state is per edge location, so a warm entry in your city says nothing about a cold entry in theirs, and the regional edge cache adds a second layer that makes a "miss" at the edge still a "hit" upstream. How you corner it: stop reasoning from single requests. Move to aggregate hit rate in CloudWatch and real time logs grouped by edge location, the truth is statistical, not anecdotal. Any conclusion drawn from one curl about a global cache is a mistake.

2. The cache key shatter that only a fraction of traffic triggers. Overall hit rate looks fine (say 88%), but a specific segment, logged in users, one campaign's UTM tagged links, gets 0% because their requests carry a high cardinality element the cache key includes. The aggregate hides it. How you corner it: don't trust the aggregate. Group logs by the cache key components and by the suspect segment; the shattered slice is the row whose distinct key count equals its request count. This is why you pre instrument real time logs with the key components, retro fitting is impossible.

3. Stale content that survives your invalidation. You invalidated, you still see the old copy, and you conclude invalidation is broken. It usually isn't, invalidation is asynchronous and propagates across POPs over time, and meanwhile a browser cache or an intermediate cache may be holding the old copy independently. How you corner it: confirm a genuine origin Miss from a clean client (no browser cache, e.g. fresh curl) after allowing propagation time, and check the the origin is actually sending, the recurring root cause is a too permissive origin directive that re stales the content on the very next fetch.

4. The clock/TTL interaction that serves content "too long." Content that should expire keeps serving because Max TTL is capping above the origin's intended, or the origin went silent and Default TTL filled in a longer life than anyone expected. The bug is that CloudFront's three value override system won, not your origin header. How you corner it: read Min/Default/Max TTL and the origin side by side and simulate the precedence by hand, Min floors, Max caps, Default fills the silence. The mismatch between what you think the origin dictates and what CloudFront actually enforces is the bug.

5. The Lambda@Edge replication / region of logs trap. Your function works in the test console and in, but misbehaves for real viewers, and you can't find the logs. Lambda@Edge replicates globally and logs to the region of the edge that ran it, so you're staring at empty logs while the errors pile up in the region nearest your users. New versions also take time to replicate, so you may be testing old code at some POPs. How you corner it: look for logs in the region nearest the affected viewers, not where you deployed, and confirm the version actually propagated before concluding the code is wrong.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The CDN is down" becomes it's DNS or the certificate. A resolution failure or a TLS handshake error (wrong cert region, CNAME/cert mismatch, min TLS too high for the client) presents as a total CDN outage. dig and a raw TLS check clear CloudFront before you spend an hour in the distribution config. See./dns/ index.md and./tcp tls quic/ index.md.
"Invalidation is broken" becomes it's the origin. The invalidation worked; the very next fetch re cached stale content because the origin is still sending a permissive directive. Chasing the invalidation mechanism wastes the afternoon the origin header would have saved.
"Hit rate is fine, so caching is fine" becomes the aggregate is masking a shattered segment. A healthy overall number can hide a 0% hit slice that's driving all your origin load and cost. Never let the aggregate close the investigation.
"The origin is slow" becomes the origin is fine and the cache is missing. Rising OriginLatency is often a symptom of a hit rate collapse (every miss hammers the origin), not a cause. Fix the cache and the latency evaporates; "optimize the origin" is treating the wound, not the injury.
"It's a code bug in my edge function" becomes the function never ran. A silent non trigger (wrong trigger point, wrong behavior, unpropagated version) looks identical to buggy logic from the outside. Confirm invocation before you debug behavior.
"403 means my content is missing" becomes it's the OAC/bucket policy lockdown. A 403 through CloudFront on content that exists is almost always an origin access misconfiguration, not a missing object. The tell: the object is present in S3 but the distribution isn't authorized to read it.
"It works for me" becomes you're a warm POP with a warm browser cache. Your local success is the least informative data point in the entire investigation.

When to stop debugging.

Staff level judgment is knowing that root cause is not the goal during an incident, stability is. You stop root causing and stabilize when:
Users are being harmed and a mitigation exists. If content is wrong or the site is erroring and you have a lever, invalidate the bad path, revert the cache policy to its last known good, detach the misbehaving edge function, roll the distribution config back to the previous version, you pull the lever first and investigate after. A cache policy revert that restores hit rate stops the origin from melting; understanding exactly which key element shattered can wait for the postmortem.
The cost of continued investigation exceeds the cost of the blast radius. Runaway data transfer or invalidation spend, or an origin about to fall over from miss driven load, means you stabilize (raise cache coverage, cut the offending traffic) before you finish the forensics.
You're past your confident search space. If two or three bisections haven't cornered it, rolling back the most recent change is both a mitigation and a diagnostic, if the symptom clears, you've localized the fault to that change without ever fully understanding it live.

Preserve evidence while you stabilize. The trap is that mitigation destroys the crime scene. Before you revert or invalidate: capture the current /Age/full headers from an affected request, note the exact CloudWatch timestamps and metric values, snapshot or export the relevant log window, and record the current config/policy state (versions are your friend, CloudFront config changes are versioned, so note which version you're rolling from). You want a rollback you can reverse and a set of artifacts that let you finish root causing in the calm of a postmortem. The staff move is to stabilize in a way that keeps both the users safe and the evidence intact, mitigate first does not mean investigate never. See./incident response/ index.md.

See also.
Tools, the instrument panel these moves operate
Concepts ladder, the terminology and rung structure behind every failure mode here./caching/ index.md, the caching fundamentals under key shatter and staleness bugs./incident response/ index.md, mitigate first, evidence preserving discipline./dns/ index.md, the "CDN is down" false trail almost always starts here


Part 16. Tools.

AWS CloudFront, CDN: Tools.
The staff engineer's instrument panel for a CDN you cannot see: the edge is a black box in hundreds of cities, so your entire diagnostic surface is a handful of response headers, three log tiers, and a set of policies you must read like source code.

CloudFront is deceptive because the thing you are operating runs at edge locations you will never SSH into. You do not get a process to top, a disk to df, or a heap to profile. What you get instead is a small, precise set of instruments, mostly response headers and log streams, and the discipline to instrument the distribution before the incident, not during it. This page is about knowing which instrument answers which question, and knowing what each one is blind to.

The toolbox at a glance.

Core tools, deeply.

The and Age header pair.

What it is. Two response headers CloudFront stamps on every response. reads or (and variants like RefreshHit, ); Age counts seconds since the cached copy was fetched from origin. Together they are the single most information dense signal in the whole system, see L03: the request flow and reading X Cache.

How a staff engineer actually uses it. Not "is it a hit", that's the tutorial. You read the pair across repeated requests. A Miss followed by a Hit with an Age that climbs monotonically means caching is healthy and you're chasing the wrong thing. A perpetual Miss on an asset that should cache tells you the cache key is exploding or a is leaking from the origin. An Age that resets to near zero on every request while claims Hit is the fingerprint of a shattered key, you're getting a fresh entry each time and one specific viewer happens to repeat. You also read from two different geographies, because a hit at one POP says nothing about another.

One power move. Fire the same URL a few times in a tight loop and watch Age alone. If it monotonically increases, the edge is serving one cached object and your problem is elsewhere. If Age bounces around unpredictably, you are landing on different edge locations or different cache key entries, and that single observation splits your entire search space in two.

Blind spot. These headers describe the viewer facing edge only. They cannot tell you whether a Miss was satisfied by the regional edge cache or went all the way to your origin, both look identical from the outside. When origin load is your concern, is not enough; you need origin side metrics or logs to see what actually reached the source.

and the DevTools Network tab.

What it is. The wire level truth. (or for headers only) shows you exactly what request left and what response came back; the browser Network tab shows the same plus what the browser did with it (cache, CORS, redirects).

How a staff engineer actually uses it. You stop trusting the console's summary and go to the wire. You send requests with and without specific headers ( to prove compression varies the cache; a specific cookie to prove it does or does not shatter the key) and you diff the responses. The move is controlled variation: change exactly one input, watch exactly one output. You also use curl to hit the origin directly (bypassing CloudFront) to prove whether a bug lives at the edge or at the source, if the origin misbehaves on direct hit, CloudFront is innocent.

One power move. Reproduce a reported cache miss by copying the exact headers from the complaining client (DevTools "Copy as cURL") and replaying them. Nine times out of ten a header you didn't know was in the cache key, a Vary triggering, an unexpected cookie, is the culprit, and it shows up instantly when you strip headers one at a time.

Blind spot. curl sees one request from one place at one moment. It cannot tell you frequency, distribution across POPs, or whether the problem is 0.1% or 90% of traffic. It confirms mechanism, never scale.

CloudWatch metrics.

What it is. CloudFront's aggregate telemetry: CacheHitRate, OriginLatency, TotalErrorRate, request and byte counts, see L10: observability, cost, and architecture.

How a staff engineer actually uses it. Metrics answer when and how much, which headers cannot. The first thing you do with a hit rate complaint is pull CacheHitRate on a timeline and find the edge, the moment it stepped down. That timestamp is worth more than any single request, because it correlates against your deploy log: a hit rate cliff at 14:32 that matches a deploy at 14:31 has already told you the root cause is in that changeset. You watch OriginLatency alongside, a hit rate drop and rising origin latency is a feedback spiral (cache misses hammer a slowing origin), a different and more urgent problem than a clean hit rate dip.

One power move. Overlay CacheHitRate with your deploy/config change timeline on the same chart. Config changes to cache policies are the number one cause of silent hit rate regressions, and the visual correlation collapses hours of guessing into one glance.

Blind spot. Metrics are aggregates. They will tell you hit rate fell to 60% but never which path or which cache key element caused it. They point you at the fire; the logs tell you what's burning.

Standard access logs and real time logs.

What it is. Two log tiers with different tradeoffs. Standard logs are sampled and delivered to S3 with delay, rich fields, cheap, built for after the fact analysis and cost attribution. Real time logs stream to Kinesis with near zero latency and configurable sampling and fields, built for live incidents.

How a staff engineer actually uses it. You do not read logs line by line; you aggregate them. The killer query against standard logs is grouping by the parts of the request that form the cache key and counting distinct values, one path with ten thousand distinct query strings is a shattered cache staring back at you. During a live incident you switch to real time logs because sampled standard logs may not have flushed yet, and you cannot debug a fire with a log that arrives an hour late. You choose the fields deliberately: cache result, edge location, the specific header/cookie/query components you suspect.

One power move. Configure real time logs to emit the exact cache key components (the headers, cookies, and query strings your cache policy includes) before you have an incident. When hit rate collapses, you group by those fields and the high cardinality offender is the row with the explosive distinct count, root cause in one query instead of one afternoon.

Blind spot. Standard logs are sampled and delayed, never treat their absence as proof an event didn't happen, and never use them for real time decisions. Real time logs cost per line and can themselves be sampled, so a low sample rate can hide a rare but real pattern.

The distribution config and the policy trio.

What it is. The rules engine: ordered cache behaviors (path pattern becomes origin + settings) and the modern policy trio, cache policy (defines the cache key + Min/Default/Max TTL), origin request policy (what's forwarded to origin without polluting the key), response headers policy (what's injected at egress). See L07: cache, origin request, and response headers policies.

How a staff engineer actually uses it. You read the config the way you read source code during a bug hunt, because it is the program that routed the request. When the wire disagrees with your model, the config is lying to your memory, not to itself. You trace: which behavior's path pattern matched this URL (top down, first match wins, last)? Which cache policy did that behavior attach, and what exactly is in its key? The decisive insight the modern model gives you: "forwarded to origin" and "in the cache key" are decoupled, so a header can reach your origin's logic while staying out of the key, which is exactly how you keep hit rate high while still passing Authorization through.

One power move. When hit rate is low, read the cache policy's key definition out loud and ask of each element, "what is the cardinality of this?" A cookie or query string with per user or per request values is the tell. This is a 60 second read that beats an hour of log spelunking.

Blind spot. The config tells you the intended rules, not what a viewer actually experienced, an edge function attached to a trigger can rewrite the request after your mental model of routing runs. Config review must always be paired with a wire capture.

Invalidations.

What it is. A request to flush specific paths (or a wildcard like ) from every edge cache so the next request refetches from origin, see L06: TTLs, invalidation, and freshness.

How a staff engineer actually uses it. Sparingly, and as an escape hatch, not a workflow. The staff instinct is to reach for content addressed filenames (main.a3f2b1.js) so you almost never invalidate at all. When you do invalidate, you scope it as narrowly as the incident allows and you know it is asynchronous, it takes time to propagate across all POPs, so "I invalidated" is not "it's fixed" until you confirm a Miss on the next request.

One power move. During a bad content incident, invalidate the specific stale path immediately to stop the bleeding, then root cause why stale content shipped, mitigation and investigation in that order.

Blind spot. Invalidation does not tell you why content was stale, and leaning on it hides freshness bugs (a wrong at the origin) that will recur on the next deploy.

Edge function logging (CloudFront Functions & Lambda@Edge).

What it is. The observability surface for code you attached to a trigger. Lambda@Edge writes to CloudWatch Logs (in the region nearest the executing edge, which complicates finding them); CloudFront Functions have a test/compute utilization surface and their own logging. See L08: edge compute.

How a staff engineer actually uses it. The instant a bug appears only after a function was attached, you suspect the function. You confirm it ran (invocation metrics/logs) before you debug what it did, because "silently not triggering" and "triggering and misbehaving" are opposite diagnoses. For Lambda@Edge you remember logs land in the region of the edge that served the request, so you look near the viewer's geography, not where you deployed.

One power move. Before attaching any edge function to production, prove it in isolation on the viewer request trigger with logging on, then diff /Age before and after attachment, the function's effect on cacheability is invisible until you measure it.

Blind spot. CloudFront Functions cannot make network calls or see the request body, so their logs cannot explain a decision that depended on data they never had access to, if the logic needs that, the tool is Lambda@Edge and you're debugging in the wrong place.

Choosing under pressure.
"Cache hit rate dropped." CloudWatch first (find when it dropped and correlate with deploys) becomes then the cache policy config (read the key, hunt high cardinality elements) becomes then logs grouped by cache key components to name the exact offender. Metrics for the timeline, config for the hypothesis, logs for the proof.
"A specific user sees stale / wrong content." + Age on their request first (is it even cached, and how old?) becomes replay their exact request with curl (which header/cookie put them on a bad entry?) becomes invalidate the path only if you must stop the bleeding now.
"5xx errors spiking." CloudWatch to see vs OriginLatency (is the edge failing or is the origin?) becomes curl the origin directly to isolate edge vs origin becomes check origin request policy and edge functions on the origin triggers if the origin looks healthy on direct hit.
"The whole site is unreachable." dig first, confirm DNS resolves to CloudFront at all before you touch anything CDN shaped; a DNS or certificate problem masquerades as a CDN outage constantly. See./dns/ index.md.

Setup that pays rent.

The incident is not the time to add logging. Configure these before you need them, because every one of them is either impossible or too slow to add mid incident:
Real time logs emitting your cache key components. The single highest leverage pre instrumentation. When hit rate collapses, you want to group by the exact headers/cookies/query strings in your key and see the cardinality explosion immediately. You cannot retro fit this onto traffic that already happened.
CloudWatch dashboard with the four vital signs pre built, CacheHitRate, OriginLatency, TotalErrorRate, and additional metrics enabled where they carry cost. During an incident you want to read a dashboard, not build one.
A deploy/config change timeline you can overlay on metrics. Cache policy edits are the top cause of silent hit rate regressions; if you can't line up "hit rate fell" against "someone changed the policy," you're guessing.
Standard logs landing in S3 from day one. They're cheap and they're your only record for cost attribution and week scale analysis. You cannot generate last Tuesday's logs on demand.
Content addressed asset filenames in the build pipeline. This is preventive instrumentation: fingerprinted assets mean you almost never need invalidation, which means one entire class of freshness incident simply stops happening.
Alarms on CacheHitRate dropping and rising. The point of instrumentation is to be told before the user tells you.

See also.
Debugging at Staff Level, the playbook that drives these instruments
Concepts ladder, the terminology and rung structure these tools serve./caching/ index.md, the caching theory underneath the cache key and TTLs./web performance/ index.md, where CDN wins show up in real user latency./incident response/ index.md, mitigate first discipline for the bad days


Part 17. Dictionary.

AWS CloudFront, CDN: Dictionary.

Exhaustive, alphabetically sorted glossary of CloudFront terms of art. Definitions are grounded in the official AWS Developer Guide; for precise numeric limits and pricing always cross check the CloudFront quotas page and the pricing page, as these change over time.

A.

Accept Encoding
The HTTP request header that tells a server (or CDN) which compression formats the client supports (e.g., gzip, br). CloudFront uses this header, together with the cache policy's compression settings, to decide whether to serve a compressed variant; if you enable automatic compression, CloudFront normalises this header so that only gzip and br values affect the cache key.

ACM certificate (AWS Certificate Manager certificate)
A TLS/SSL certificate provisioned or imported via AWS Certificate Manager and associated with a CloudFront distribution. For CloudFront, certificates must be issued in the us east 1 region regardless of where your origin lives; CloudFront then distributes the cert to all edge locations automatically.

Age header
An HTTP response header added by CloudFront that reports how many seconds the cached object has been sitting in a cache. A value of means the response was freshly fetched from the origin; a growing Age value confirms the object is being served from cache. Browsers and downstream proxies use it alongside to determine remaining freshness.

Alternate domain name
See Custom domain (CNAME).

Automatic compression
A CloudFront feature that compresses objects before delivering them to viewers, without requiring the origin to pre compress files. When enabled, CloudFront compresses using Gzip or Brotli (preferring Brotli when the viewer supports it) for applicable content types; the compressed object is cached separately from the uncompressed version.

B.

Behaviours (cache behaviours)
See Cache behavior.

Brotli
A modern, open source lossless compression algorithm (Content Encoding: br) that typically achieves 15, 25% better compression than Gzip for text assets. CloudFront serves Brotli compressed responses when the viewer sends and automatic compression is enabled. Brotli support was added to CloudFront after Gzip and requires no configuration beyond enabling compression.

Bucket policy
An S3 resource based JSON policy that controls which principals can call (and other actions) on a bucket or prefix. When you use Origin Access Control (OAC), CloudFront's service principal (cloudfront.amazonaws.com) must be granted in the bucket policy for the specific distribution ARN; this replaces the legacy OAI based bucket policy model.

C.

Cache behavior
A rule within a CloudFront distribution that maps a URL path pattern to a specific origin and a set of processing options (cache policy, origin request policy, viewer/origin protocol policies, edge functions, etc.). Every distribution has exactly one default cache behavior; additional cache behaviors are evaluated in order before falling through to the default.

Cache busting
A deployment strategy that forces CloudFront (and browsers) to fetch a new copy of a file by changing the file's URL whenever its content changes. The most reliable form is fingerprinted filenames. Alternatively, operators submit a cache invalidation, but that has cost and latency implications.

Cache fill
The process by which CloudFront fetches an object from the origin (or from a regional edge cache) after a cache miss and stores it at the edge location so that subsequent requests can be served as cache hits. During a cache fill, CloudFront may collapse multiple simultaneous requests for the same object into a single origin fetch (request collapsing).

Cache hit
A request that CloudFront can satisfy entirely from its cache without contacting the origin. CloudFront returns the cached response and sets the response header. A high cache hit rate reduces origin load and latency.

Cache hit rate
The percentage of viewer requests served from cache (cache hits) versus all requests. Reported in CloudFront metrics in CloudWatch. Improving it is a primary operational goal; common levers are increasing TTLs, normalising query strings/headers/cookies in the cache key, and using origin shield.

Cache key
The unique identifier CloudFront computes for each cacheable object. By default it includes only the URL path; a cache policy can add query string parameters, specific headers, and cookies. A leaner cache key (fewer dimensions) yields a higher cache hit rate; a fatter cache key yields more cache variants but better personalisation.

Cache miss
A request for which CloudFront has no valid cached copy. CloudFront forwards the request upstream (to a regional edge cache or directly to the origin), receives the response, caches it (if cacheable), and returns it to the viewer. CloudFront sets.

Cache policy
A named, reusable CloudFront configuration object that controls three things: (1) which request attributes (query strings, headers, cookies) are included in the cache key; (2) the default, minimum, and maximum TTL values; and (3) whether CloudFront normalises for compression. Cache policies replace the legacy forwarded values model. AWS provides several managed cache policies (e.g., CachingOptimized, CachingDisabled).

Cache Control
A standard HTTP header used by both origins and CloudFront to express caching directives. Key directives include (freshness for browsers), (freshness for shared caches like CloudFront), (must revalidate before serving), and (do not cache). CloudFront respects these directives within the bounds set by the cache policy's min/max TTL.

CloudFront Functions
A lightweight JavaScript (ECMAScript 5.1+) serverless compute environment that runs at every CloudFront edge location. Functions execute in sub millisecond time and can be triggered only at the viewer request and viewer response events. They are ideal for simple transformations: URL rewrites, header manipulation, cache key normalisation, simple auth token validation. They have tighter resource limits than Lambda@Edge and cannot make outbound network calls. Check current docs for exact memory and execution time quotas.

Cookie forwarding
A legacy configuration (predating cache policies) that instructs CloudFront whether to forward cookies to the origin: none, all, or a whitelist. Forwarded cookies are also optionally included in the cache key. The modern replacement is a cache policy (for cache key) plus an origin request policy (for forwarding to origin).

Custom domain (CNAME)
A user owned domain name (e.g., cdn.example.com) configured as an alternate domain name on a CloudFront distribution. Requires a matching ACM certificate (or imported cert) and a DNS CNAME record pointing to the distribution's hostname. Sometimes called an "alternate domain" in the console.

Custom origin
Any HTTP/HTTPS endpoint that is not an Amazon S3 bucket, including EC2 instances, Elastic Load Balancers, API Gateway, on premises servers, or any public HTTP server. CloudFront communicates with custom origins using the origin protocol policy and optionally validates the origin's TLS certificate.

D.

Data transfer out
The billable CloudFront cost dimension for bytes delivered from edge locations to viewers (internet egress). Data transfer from origins to CloudFront edge locations is also billed but at a lower rate; data transfer within AWS between an origin and CloudFront is free when the origin is in the same region. Check the current pricing page for per region rates.

Default cache behavior
The catch all cache behavior that matches any request path not matched by a more specific path pattern in another cache behavior. Every distribution must have exactly one; it is typically used for your main application and configured with broadly applicable settings.

Default TTL
The number of seconds CloudFront caches an object when the origin response includes neither a header nor an Expires header. Configured in the cache policy. If the origin does send caching headers, those values take effect (subject to minimum and maximum TTL). The AWS default is 86,400 seconds (1 day) but can be set to 0.

Distribution
The top level CloudFront resource that represents a deployment of the CDN. A distribution specifies one or more origins, cache behaviors, an optional custom domain, a TLS certificate, geo restrictions, logging settings, and more. Each distribution is assigned a unique domain. There are two historical distribution types (web and RTMP); RTMP was deprecated and the web type is now simply called "distribution."

E.

Edge location
A physical data center in CloudFront's global network where content is cached and served to viewers. Edge locations are the outermost tier, closest to end users, in CloudFront's three tier cache hierarchy (edge location becomes regional edge cache becomes origin). AWS does not publish a live count, but there are hundreds of edge locations across dozens of countries; check the AWS global infrastructure page for the current list.

F.

Fingerprinted filename
A cache busting technique where a hash or version string is embedded in the file name at build time (e.g., app.a3f92c.js). Because the URL changes with every content change, CloudFront (and browsers) treat it as a brand new object, eliminating the need for invalidations. This is the preferred approach for static assets in modern web tooling.

Forwarded values (legacy)
The pre cache policy mechanism for telling CloudFront which query strings, cookies, and headers to forward to the origin and include in the cache key. AWS recommends migrating to cache policies and origin request policies instead; the two systems cannot be mixed on the same cache behavior.

G.

Geo restriction
A CloudFront feature (also called geographic restrictions or geo blocking) that allows you to whitelist or blacklist specific countries, preventing CloudFront from serving content to viewers in those locations. CloudFront uses IP to country geolocation and returns an HTTP 403 to blocked viewers.

Gzip
A widely supported lossless compression algorithm (Content Encoding: gzip) that CloudFront applies automatically to compressible content types when automatic compression is enabled. Gzip has been supported by CloudFront longer than Brotli and is supported by essentially all HTTP clients.

H.

Header forwarding
The practice of passing specific HTTP request headers from the viewer to the origin. With a cache policy, headers can be included in the cache key; with an origin request policy, headers are forwarded without necessarily affecting the cache key. Forwarding many headers increases cache fragmentation and reduces the hit rate.

I.

Invalidation
An API call that tells CloudFront to remove one or more cached objects from all edge locations before their TTL expires. Invalidations propagate globally and typically complete within a few minutes. AWS charges for invalidations beyond a free monthly tier (check current docs for limits). Use invalidation sparingly; prefer cache busting via fingerprinted filenames for routine deployments.

L.

Lambda@Edge
AWS Lambda functions that run at CloudFront edge locations (specifically at regional edge cache nodes, not at every edge location). Triggered by all four CloudFront events: viewer request, viewer response, origin request, and origin response. Lambda@Edge supports Node.js and Python, can make network calls, access the filesystem, and handle larger payloads than CloudFront Functions, but has higher latency overhead and more complex deployment (functions must be deployed in us east 1 and replicated by AWS). Check current docs for memory and execution time limits per event type.

M.

Managed cache policy
An AWS maintained cache policy that covers common use cases without requiring custom configuration. Examples include CachingOptimized (long TTL, no query strings or cookies in cache key, ideal for S3 static assets) and CachingDisabled (TTL of 0, for dynamic content that should never be cached). AWS updates these policies over time; you cannot edit them, but you can reference them by ID.

Managed origin request policy
An AWS maintained origin request policy for common forwarding patterns. For example, AllViewer forwards all viewer headers, cookies, and query strings; adds the Origin header needed for CORS with S3. Like managed cache policies, these are referenced by ID.

Managed response headers policy
An AWS maintained response headers policy that adds standard security headers (e.g., ) to viewer responses. The SecurityHeadersPolicy is the most commonly used. These can be applied to any cache behavior without custom configuration.

Maximum TTL
The upper bound on how long CloudFront caches an object, even if the origin sends a longer or. Configured in the cache policy. Prevents stale content from persisting at the edge longer than your SLA allows.

Minimum TTL
The lower bound on caching time. If an origin sends or, CloudFront still caches the object for at least the minimum TTL. Setting this above 0 prevents the origin from forcing CloudFront to revalidate every request. Normally left at 0 for dynamic content.

O.

Origin
The authoritative source of content for a CloudFront distribution. Common origin types are Amazon S3 buckets and custom origins (HTTP/S endpoints). Each distribution can have multiple origins; a cache behavior maps a path pattern to exactly one origin (or origin group).

Origin Access Control (OAC)
The current recommended mechanism for restricting direct public access to an S3 origin so that only CloudFront can fetch content. OAC uses AWS SigV4 request signing and IAM based authorization, supports all S3 regions (including future ones), supports SSE KMS, encrypted buckets, and supports all HTTP methods including POST. It supersedes the legacy Origin Access Identity (OAI). You grant CloudFront access via the bucket policy.

Origin Access Identity (OAI)
A legacy CloudFront special IAM principal used to restrict S3 bucket access to CloudFront. OAI is still functional but AWS recommends migrating to OAC. OAI does not support SSE KMS, does not support some AWS regions launched after December 2022, and does not support granular IAM conditions.

Origin failover
The automatic behavior of an origin group where CloudFront retries the request against a secondary origin when the primary returns a configured HTTP error status code (e.g., 500, 502, 503, 504). Enables active passive high availability without manual intervention.

Origin group
A CloudFront configuration object containing a primary origin and one secondary origin, plus a list of HTTP status codes that trigger failover. A cache behavior can point to an origin group instead of a single origin.

Origin protocol policy
The setting that controls which protocol (HTTP, HTTPS, or match viewer) CloudFront uses when communicating with a custom origin. Separate from the viewer protocol policy, which controls the viewer to edge protocol.

Origin request
The second of the four CloudFront event types. Fired only when there is a cache miss and CloudFront is about to forward the request to the origin. An origin request policy or a Lambda@Edge / CloudFront Functions association at this event can modify the request before it reaches the origin. Notably, the viewer's IP and certain viewer specific headers are not automatically included unless explicitly forwarded.

Origin request policy
A named configuration object that controls which request attributes (headers, cookies, query strings) CloudFront forwards to the origin without necessarily including them in the cache key. This separation allows personalisation data (e.g., Authorization) to reach the origin without fragmenting the cache.

Origin response
The third CloudFront event type. Fired after CloudFront receives the origin's response but before it is stored in the cache. Lambda@Edge functions at this event can modify response headers or body before caching, for example to add headers that the origin omitted.

Origin Shield
An optional additional caching layer between CloudFront regional edge caches and the origin. Acts as a centralised cache to increase cache hit rates and reduce the number of origin fetches. Particularly useful for origins that are expensive to hit or have rate limits. Origin Shield is an additional cost feature; check current pricing.

P.

Path pattern
A glob like string (e.g., ) used to match viewer request URLs to a specific cache behavior. CloudFront evaluates path patterns in order, stopping at the first match; the default cache behavior  always matches last.

Point of presence (POP)
AWS's marketing term for a physical site in the CloudFront network. Some AWS documentation uses POP and edge location interchangeably; in the detailed architecture, a POP may contain both edge caches (serving viewers) and the network infrastructure connecting to regional edge caches.

Price class
A distribution setting that lets you limit which edge locations CloudFront uses, trading global reach for reduced cost. For example, uses only North America and Europe; uses all available POPs. Viewers outside the selected regions are served from the nearest included edge location.

Q.

Query string forwarding
Configuring CloudFront to pass URL query string parameters (e.g., ) to the origin. In a cache policy, specified query strings are also included in the cache key, producing separate cache entries per parameter combination. In an origin request policy, query strings reach the origin without affecting the cache key.

R.

Real time logs
A CloudFront logging feature that delivers request log records to an Amazon Kinesis Data Stream within seconds of the request. You choose a sampling rate (1, 100%), the fields to include, and the stream. Real time logs enable operational dashboards, fraud detection, and live analytics. Contrast with standard logs, which are batched and delivered to S3 with a delay of several minutes.

Regional edge cache
A mid tier cache layer between CloudFront edge locations and the origin. Regional edge caches are larger than edge locations and serve as a shared cache for a geographic region. When an edge location has a cache miss, it checks the regional edge cache before going to the origin. This reduces origin load and improves cache hit rates for less frequently accessed content. Lambda@Edge functions run here, not at the outermost edge locations.

Request collapsing
An implicit CloudFront behaviour where multiple simultaneous cache miss requests for the same object are collapsed into a single upstream fetch. Only one origin request is issued; the response is then fanned out to all waiting viewers. Reduces origin thundering herd on popular content.

Response headers policy
A named configuration object that specifies HTTP response headers CloudFront adds or removes before sending the response to the viewer. Use cases include adding security headers (HSTS, CSP, X Frame Options), CORS headers, or custom headers. AWS provides managed response headers policies for common security postures.

S.

S3 origin
An Amazon S3 bucket used as a CloudFront origin. Can be configured as a website endpoint (HTTP only, supports index documents and redirects) or a REST API endpoint (HTTPS, required for OAC/OAI). For private content, use OAC and a bucket policy that grants access only to CloudFront.

Signed cookie
A mechanism for restricting access to multiple CloudFront URLs using a set of cookies (Policy, Signature, Key Pair Id) rather than embedding credentials in each URL. Ideal for authenticated areas of a site where the URL structure shouldn't change. Supports both canned and custom policies.

Signed URL
A time limited, cryptographically signed URL that grants access to a single CloudFront protected object. The signature is computed using the private key of a trusted key group (recommended) or a legacy CloudFront key pair. Useful for file downloads, media streaming, or any scenario requiring per resource access control. Supports canned policy (simple expiry) and custom policy (IP restriction, not before date, path wildcards).

SNI (Server Name Indication)
A TLS extension that allows multiple HTTPS domains to share a single IP address by including the requested hostname in the TLS handshake. CloudFront uses SNI by default (at no extra cost); a dedicated IP option is also available for legacy clients that don't support SNI, at additional cost. Check current pricing for dedicated IP SSL.

s maxage
A directive that sets the freshness lifetime specifically for shared caches (like CloudFront), overriding for CDN purposes while allowing to remain shorter for browsers. Example: means browsers cache for 1 minute but CloudFront caches for 1 day.

Standard logs (access logs)
CloudFront's traditional logging mode, which delivers tab delimited log files to an S3 bucket. Log records are batched and typically delivered within several minutes of the requests. Fields include timestamp, edge location, bytes sent, request URI, status code, referrer, user agent, query string, X Forwarded For, and more. Also called "access logs" or "standard logging v2" in recent documentation. Contrast with real time logs.

T.

TTL (Time to Live)
The duration for which CloudFront considers a cached object fresh and serves it without contacting the origin. TTL is derived from origin /Expires headers, subject to the cache policy's minimum TTL, maximum TTL, and default TTL boundaries. After TTL expiry, CloudFront revalidates with the origin (using / conditional requests) before re caching.

Trusted key group
The recommended CloudFront signer configuration for signed URLs and signed cookies. A key group contains one or more public keys you upload to CloudFront; you sign URLs/cookies with the corresponding private key (which never leaves your control). Key groups replace the older CloudFront key pair model, which required root AWS account credentials.

V.

Viewer
Any HTTP client, browser, mobile app, IoT device, curl, that sends requests to a CloudFront distribution. CloudFront's four event types (viewer request, origin request, origin response, viewer response) are named from the viewer's perspective.

Viewer protocol policy
The setting that controls which protocols viewers may use to access a cache behavior, or. Setting this to or is a security best practice. Separate from the origin protocol policy that controls CloudFront to origin communication.

Viewer request
The first of the four CloudFront event types. Fired on every viewer request, before CloudFront checks its cache. Edge functions (CloudFront Functions or Lambda@Edge) at this event can inspect or modify the request, normalize URLs, check authentication tokens, set cache key headers, before the cache lookup occurs.

Viewer response
The last of the four CloudFront event types. Fired after CloudFront has the response ready to send (from cache or from origin), before it is delivered to the viewer. Edge functions here can add, modify, or remove response headers. Note: viewer response Lambda@Edge functions run on every request and cannot modify the response body (only headers).

VPC origin
A CloudFront feature (introduced 2024) that allows distributions to forward requests to origins inside a private Amazon VPC, such as an internal ALB or EC2 instance, without those resources being publicly accessible on the internet. Eliminates the need for public facing load balancers for CloudFront fronted private services.

W.

WAF (Web Application Firewall) integration
CloudFront can be associated with AWS WAF Web ACLs to inspect and filter viewer requests at the edge before they reach the origin. WAF rules can block SQL injection, XSS, rate limit IPs, enforce geo restrictions beyond CloudFront's built in geo blocking, and more. WAF is priced separately from CloudFront.

Wildcard invalidation
A cache invalidation request that uses a wildcard to invalidate multiple paths at once (e.g., invalidates all objects under ). A single invalidation request can include multiple paths and wildcards. AWS charges per invalidation request path (with a monthly free tier); wildcards count as one path regardless of how many objects they match. Check current docs for exact free tier and per path pricing.

X.

X Cache header
A response header added by CloudFront to every response, indicating how the request was served. Common values, served from the CloudFront edge cache., not in cache; fetched from origin or regional edge cache., was in cache but TTL had expired; CloudFront revalidated with origin and the object was unchanged (304)., origin returned an error.

This header is a primary diagnostic tool for cache behaviour and is visible in browser developer tools.

Last updated: June 2026. Always verify limits, pricing, and feature availability against the current Amazon CloudFront Developer Guide.
