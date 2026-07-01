# Load Balancers, Proxies, and CDNs — Scaling and Serving at the Edge
> **The production middlemen**: Every request to a real service passes through layers of infrastructure that intercept, inspect, and forward it — understanding where those interceptions happen is the key to debugging, performance, and correctness.

**Tier:** Advanced  ·  **Lesson handle:** Diagram a request through a reverse proxy, an L7 load balancer, and a CDN edge to an origin, labeling where TLS terminates, where the cache decision happens, and which header drives it; then explain how you'd debug 'one server is returning errors but only sometimes' behind a load balancer.

---

## Intuition

Imagine a popular restaurant that seats five hundred people a night. Out front, there's a host stand. When you walk in, you don't pick your own table — the host greets you, checks availability, and seats you where the kitchen can handle your order efficiently. If one section of the kitchen is backed up, the host steers you elsewhere. The host also remembers regulars and routes them to their preferred server. When the restaurant gets famous enough to open multiple locations, there's a city-wide reservation system that directs you to whichever location has capacity, and that location might have its own host stand doing fine-grained routing.

That host stand is a **reverse proxy**. The city-wide reservation system is a **CDN** or global load balancer. The individual host stand inside each location is an **L7 load balancer**. And you, the diner, never touch the kitchen directly — you interact only with intermediaries who control access, manage load, and cache common answers ("we're out of the salmon").

This is the entire lesson in miniature. Production traffic never flows naively from client to server. It passes through a stack of interception points, each adding a capability: caching, encryption termination, routing, health checking, rate limiting, authentication. Understanding that stack — who intercepts where, what decisions they make, and which metadata they use — is what separates engineers who can debug production problems from engineers who just restart pods and hope.

---

## What's Actually Happening

### Forward Proxies vs. Reverse Proxies

These two terms confuse people because they sound symmetric. They're not.

A **forward proxy** sits between a client and the internet, acting on behalf of the client. The client knows about the proxy and is configured to use it. The proxy fetches resources on the client's behalf. Corporate HTTP proxies that enforce content filtering are forward proxies. SOCKS proxies used to route traffic through a VPN endpoint are forward proxies. The defining feature: the client is aware of the intermediary, and the destination server sees the proxy's IP, not the client's.

A **reverse proxy** sits between the internet and one or more backend servers, acting on behalf of the servers. The client has no idea it exists. From the client's perspective, it's talking to `api.example.com`. In reality, it's talking to a proxy that sits in front of ten backend servers. The defining feature: the server side owns and operates it, the client doesn't know about it, and the proxy forwards requests inward to real origin servers.

Load balancers, CDNs, API gateways, and WAFs are all flavors of reverse proxy. They intercept incoming traffic before it reaches your application.

### Layer 4 vs. Layer 7 Load Balancing

Recall the OSI layers from L01. Transport-layer (L4) and application-layer (L7) are the two meaningful boundaries for load balancing:

**L4 load balancing** works at the TCP/UDP level. The balancer sees IP addresses and ports. It picks a backend and forwards the raw TCP stream there. It cannot see HTTP headers, URL paths, cookies, or request bodies — those are inside the TCP payload, which L4 doesn't parse. L4 is extremely fast and has very low overhead because it doesn't need to buffer and parse application data. It's appropriate when you just need to distribute raw connections across a pool of identical servers.

**L7 load balancing** works at the HTTP/application level. The balancer fully terminates the incoming TCP connection, reads the HTTP request, parses headers and URLs, and then opens a new TCP connection (or reuses one from a connection pool) to the chosen backend. Because it can read the full request, it can make routing decisions based on:

- URL path prefix (`/api/` goes to API servers, `/static/` goes to asset servers)
- HTTP method
- Host header (virtual hosting: `admin.example.com` vs. `app.example.com`)
- Cookie values (stick a session to a specific backend)
- Request body content type
- Custom headers injected by earlier proxies

L7 is more powerful but carries overhead: the proxy must parse every request, buffer it (potentially to disk for large uploads), and maintain two TCP connections per request (client-to-proxy and proxy-to-backend). For most web services, this overhead is negligible compared to the routing flexibility gained.

### Load Distribution Strategies

Once a load balancer has picked "which pool of backends do I send this to," it must pick "which specific backend instance." Common strategies:

**Round-robin** cycles through backends in order. Simple, predictable, and works well when requests are homogeneous in cost. Poor fit if some requests are ten times slower than others — a backend can accumulate a backlog even while round-robin keeps adding to it.

**Least connections** tracks how many active connections each backend currently holds and routes new connections to the backend with the fewest. This is the right default for most workloads because it naturally routes away from slow or busy backends without any configuration.

**Weighted round-robin / weighted least-connections** assigns a numeric weight to each backend, useful when backends have different capacity (e.g., different instance sizes). A backend with weight 3 gets three times the traffic of one with weight 1.

**IP hash / consistent hash** hashes the client IP (or some other key, like a session ID) and uses the hash to deterministically pick a backend. The same client always lands on the same backend. This is a form of **sticky sessions** without requiring cookies. The weakness: if a backend dies, all clients whose hash mapped to it re-hash to a new backend, blowing away any state. Consistent hashing algorithms (like Rendezvous hashing or Ketama) minimize the disruption by only redistributing the departing backend's traffic, not the whole ring.

**Random with two choices (the "power of two" algorithm)** picks two backends at random and routes to whichever has fewer connections. Empirically nearly as good as least-connections but without requiring a global counter, making it more scalable in distributed load balancer deployments.

### Health Checks

A load balancer is only useful if it avoids sending traffic to broken backends. Health checks are the mechanism.

**Passive health checks** infer health from real traffic: if a backend returns a 5xx or times out, increment an error counter; if the counter crosses a threshold, remove the backend from rotation. Passive checks add no extra load but react slowly — you need several real failures before the backend is pulled.

**Active health checks** are synthetic probes the load balancer sends on a schedule: every few seconds, make an HTTP GET to `/health` on each backend and check for a 200 response. If a backend fails N consecutive probes, remove it. If it passes M consecutive probes, add it back. Active checks react faster but require a meaningful health endpoint — one that exercises the database connection, the cache connection, and any critical dependency, not just "is the process running."

A good health endpoint returns JSON with component statuses so the load balancer (and your monitoring) can see *what* is unhealthy, not just that the backend is unhealthy.

### Connection Draining

When you want to remove a backend from rotation — to deploy a new version, resize an instance, or decommission a host — you don't want to abruptly drop in-flight requests. **Connection draining** (sometimes called "deregistration delay") works like this:

1. Stop sending new connections to the target backend.
2. Allow existing connections to finish naturally, up to a configurable timeout (often 30–300 seconds).
3. After the drain period, forcibly close any remaining connections.
4. Remove the backend.

Without connection draining, a rolling deploy causes visible errors: requests in the middle of a database write hit a server that's being killed and get a TCP RST. With draining, those requests complete while new requests are already going to updated backends.

### Sticky Sessions

Some applications store session state in server memory rather than an external store like Redis. A user's shopping cart, for example, might live in a Python dict attached to the user's session object. If the next request goes to a different backend, the cart is gone.

**Sticky sessions** (also called session affinity) solve this by ensuring a given client always routes to the same backend. The load balancer typically implements this with a cookie: on the first request, it sets a cookie containing an encoded backend identifier. On subsequent requests, it reads the cookie and routes accordingly.

The weakness is failure resilience: if the sticky backend dies, the session state is lost regardless, and the user must start over. The correct fix is to externalize session state — push it into a Redis cluster or a database so any backend can serve it. Sticky sessions are a workaround for applications that haven't made that architectural move.

### TLS Termination

TLS (covered in depth in L05) adds significant complexity to the load balancing picture because the encrypted channel must be terminated somewhere before the balancer can inspect HTTP content.

**TLS termination at the edge** is the most common configuration. The load balancer or reverse proxy holds the TLS certificate and terminates the encrypted connection. Traffic from the balancer to the backends travels over the internal network, optionally in plaintext (acceptable on a private network with proper network-level security) or re-encrypted with a separate internal TLS connection.

Benefits:
- The balancer can read HTTP headers and make L7 routing decisions.
- Backends don't need TLS certificates; certificate management is centralized.
- TLS offload reduces CPU load on backends (though modern CPUs make this less compelling than it once was).

**TLS passthrough** leaves the TLS connection intact all the way to the backend. The load balancer works at L4 (it can see the TCP SNI extension to pick a backend, but nothing more). The backend terminates TLS. This is appropriate when you need end-to-end encryption guarantees — for example, when regulatory requirements prohibit decryption at any intermediate node — or when you're load balancing non-HTTP protocols.

**End-to-end TLS** re-encrypts traffic from the edge to the backend: the balancer terminates the client's TLS, reads the HTTP request, then opens a new TLS connection to the backend. You get L7 routing capability *and* encryption on the internal leg. The cost is managing internal certificates and configuring trust between the balancer and backends.

### The Request Journey: A Full Diagram

Here is the path of a typical HTTPS request to a production web service:

```
Client (browser)
    |
    | (1) DNS resolves api.example.com to CDN edge IP
    | (2) TCP + TLS handshake to CDN edge
    |
CDN Edge Node  <-- TLS terminates here (client cert)
    |
    | Cache check: does this response exist for this cache key?
    |   HIT -> return cached response, done
    |   MISS -> continue
    |
    | (3) TCP + TLS handshake to origin shield or load balancer
    |     (CDN uses its own cert pool for this leg)
    |
[Optional] Origin Shield (mid-tier CDN cache)
    |
    | Cache check: same key, different tier
    |   HIT -> return to edge, edge caches, returns to client
    |   MISS -> continue
    |
Load Balancer (L7)  <-- may also terminate TLS on this leg
    |
    | Reads: Host, X-Forwarded-For, Cookie, URL path
    | Health check table: which backends are alive?
    | Distribution strategy: picks backend-3
    |
    | (4) TCP connection to backend-3
    |     (from balancer's connection pool, possibly keep-alive)
    |
Backend Server (backend-3)
    |
    | Executes application logic
    | Returns HTTP response
    |
    [Response flows back up through the same stack]
```

Key labeling:
- **TLS terminates** at the CDN edge (client-facing) and optionally again at the load balancer (CDN-to-origin leg).
- **Cache decision** happens at the CDN edge (and at the origin shield if one is in use).
- **The header that drives the cache key** is almost always the URL (`Host` + `path` + querystring), with `Vary` headers controlling whether `Accept-Encoding`, `Accept-Language`, or `Cookie` are folded in.
- **The header that drives L7 routing** is typically the URL path or a custom header like `X-Service-Version`.

### CDNs: Geographically Distributed Reverse-Proxy Caches

A CDN (Content Delivery Network) is a global network of reverse-proxy cache nodes — called **edge nodes** or **Points of Presence (PoPs)** — that sit geographically close to end users. The core value proposition is physics: if a user in Tokyo hits a CDN edge node in Tokyo rather than your origin server in Virginia, the round-trip latency drops from ~170ms to ~5ms.

CDNs serve two distinct workloads:

**Static asset delivery**: Images, JavaScript, CSS, fonts. These are large, infrequently changing, and identical for all users. Cache hit rates approach 100% after warm-up. This is the original CDN use case.

**Dynamic content acceleration**: API responses, personalized pages, real-time data. These are small, change frequently, and vary per user. They often can't be cached at all, but CDNs still help by maintaining persistent TCP connections to your origin and routing requests over the CDN's optimized backbone network rather than the public internet.

#### Cache Keys

When a CDN edge receives a request, it computes a **cache key** to determine whether it has a stored response. The simplest cache key is the URL: `https://example.com/images/hero.jpg`. If the edge has a stored response for that exact URL, it's a cache hit.

But URLs alone are insufficient. Consider:
- A user sending `Accept-Encoding: gzip` should get a compressed response.
- A user sending `Accept-Encoding: br` might get a Brotli response.
- These are different bytes, even though the URL is the same.

The HTTP `Vary` response header tells caches which request headers to fold into the cache key. If your server responds with `Vary: Accept-Encoding`, the CDN caches the gzip and Brotli versions separately. If your server responds with `Vary: Cookie`, the CDN caches a separate response per cookie value — which effectively disables caching for authenticated users (every user has a different cookie).

A common CDN pitfall: accidentally setting `Vary: Cookie` or `Vary: Authorization` on static assets. This defeats the CDN entirely for logged-in users and causes your origin to receive every single request.

#### Cache Control Headers

The origin server (or your CDN configuration) controls cache behavior through response headers:

- `Cache-Control: public, max-age=31536000` — Cache this for one year, anyone can store it. Used for fingerprinted assets (filenames that include a content hash).
- `Cache-Control: private, no-store` — Do not cache at all. Used for user-specific sensitive data.
- `Cache-Control: public, max-age=60, s-maxage=3600` — Browsers cache for 60 seconds; shared caches (CDNs) cache for one hour.
- `Cache-Control: public, max-age=0, must-revalidate` — Always revalidate before serving. Used when you want CDN caching but need the option to instantly invalidate.
- `Surrogate-Control` / `CDN-Cache-Control` — CDN-specific headers (not standard HTTP) that some CDNs honor to allow separate cache policies for the CDN vs. browsers.

`s-maxage` is the key lever for CDN behavior: it sets the CDN's TTL independently of `max-age`, which controls browser caching.

#### Cache Hits, Misses, and Stale Responses

The CDN adds a response header — typically `X-Cache` — that tells you what happened:

- `X-Cache: HIT` — The edge served from its cache. Fast, no origin cost.
- `X-Cache: MISS` — The edge had nothing; it fetched from origin and cached the response.
- `X-Cache: PASS` (or `BYPASS`) — The request bypassed the cache entirely (uncacheable response, explicit bypass rule).
- `X-Cache: REVALIDATED` — The edge had a stale entry and sent a conditional request (`If-None-Match` or `If-Modified-Since`) to the origin; origin confirmed it was still fresh.

After a `MISS`, the next request for the same resource from the same edge node will be a `HIT`. But if the user's next request hits a different edge node, that node also misses and fetches from origin — edge nodes don't share caches with each other by default.

#### Origin Shielding

**Origin shielding** (sometimes called a "shield PoP" or "mid-tier cache") adds a second cache layer between edge nodes and the origin. All cache misses from all edge nodes are funneled to a single shield node, which either serves from its own cache or fetches from origin.

Without origin shielding: if your CDN has 200 edge nodes and you have a popular new piece of content, all 200 nodes will simultaneously miss and hammer your origin with 200 fetches — a **thundering herd**.

With origin shielding: 200 edge nodes miss and all query the single shield node. The shield node misses once, fetches from origin once, caches the response, and serves the 200 edge nodes from its cache. Origin sees exactly one request instead of 200.

Origin shielding is essential for high-traffic services. The cost is an extra hop (a few milliseconds of latency) on cache misses, which is almost always worth it.

#### Cache Invalidation

Setting a long TTL is great for cache efficiency but problematic when content changes. You have several options:

**Wait for TTL expiry** — Simple, requires no action, but users see stale content until expiry. Acceptable for content that changes on a known schedule.

**Purge by URL** — Send a purge request to the CDN API specifying exact URLs to evict immediately. Fast and precise. Requires knowing which URLs to purge, which is easy for individual assets but hard if your content is spread across thousands of URLs.

**Purge by tag / surrogate key** — Some CDNs allow you to associate arbitrary tags with cached responses (via a response header like `Surrogate-Key: product-123 category-shoes`). You can then purge all responses tagged `product-123` with a single API call. This is the most powerful invalidation mechanism for complex content graphs.

**Cache-busting via URL fingerprinting** — Instead of invalidating, change the URL when content changes. A JavaScript file becomes `app.a3f9c21.js` where the hash is derived from the file content. Old URL stays cached (harmless), new URL starts fresh. This is the gold standard for static assets — you get infinite TTLs with instant invalidation by simply changing the file name.

**Versioned path segments** — `/v2/api/data` vs `/v1/api/data`. A cruder form of the same idea.

The classic caching tension: long TTLs mean fast responses and low origin load, but they mean stale content reaches users longer. Short TTLs mean fresher content but more origin hits and higher latency variance. The resolution is to separate *cacheable* assets (use long TTLs + fingerprinting) from *uncacheable* personalized/dynamic content (bypass the cache entirely or set TTL to seconds).

---

## The Workflow (Copy This)

### Diagramming a Request Path

**Step 1: Identify all interception points.**
List every piece of infrastructure between the client and your origin server. Common candidates: CDN, WAF, global load balancer (BGP anycast), regional load balancer, API gateway, service mesh sidecar, application load balancer, backend instance. Not every service has all of these — identify what yours has.

**Step 2: Label TLS termination points.**
For each hop, ask: does this component terminate TLS, or does it pass the encrypted stream through? Mark the termination points. There may be more than one (client→CDN terminates, CDN→origin re-terminates).

**Step 3: Label the cache decision point.**
Which component(s) make cache decisions? Usually the CDN edge, potentially the origin shield. Mark the component and the header that determines cacheable vs. uncacheable (`Cache-Control`, `Surrogate-Control`). Mark the header that determines the cache key (URL + any `Vary` headers).

**Step 4: Label the routing decision point.**
Which component picks the specific backend? Usually the L7 load balancer. Mark the header it uses (`Host`, path prefix, custom header). Note the distribution strategy.

**Step 5: Label what each component adds to the request.**
Reverse proxies typically inject headers before forwarding:
- `X-Forwarded-For: <client-IP>` — original client IP, since the backend sees the proxy's IP.
- `X-Forwarded-Proto: https` — original protocol, since the backend may receive HTTP on the internal leg.
- `X-Real-IP` — a single client IP, sometimes used instead of the list in X-Forwarded-For.
- `X-Request-ID` — a unique request identifier for distributed tracing.

**Step 6: Annotate your diagram with the response path.**
Responses flow back through the same stack in reverse. At each hop, note what might be cached, added, or stripped from the response headers.

---

## Produce the Artifact

### Artifact 1: Annotated Request Path Diagram

Fill in your service's specifics:

```
CLIENT (browser / mobile)
  IP: <client IP>
  |
  | DNS resolves: <your-domain> → <CDN anycast IP>
  | TLS handshake (cert: <your-domain>, issued by: <CA>)
  | Protocol: HTTP/2 (or HTTP/3 if QUIC is enabled)
  ↓
CDN EDGE NODE  [TLS TERMINATES HERE — client cert]
  PoP: <city, e.g. "Frankfurt">
  Cache key: Host + path + querystring
  Vary headers: Accept-Encoding (add Cookie here only if needed)
  Cache-Control from origin: public, s-maxage=<TTL>
  → HIT: return cached response ───────────────────→ client
  → MISS: continue downstream
  |
  | Protocol: HTTP/1.1 or HTTP/2 (CDN→origin leg)
  | TLS: re-encrypted (cert: <origin cert>) [SECOND TLS TERMINATION]
  ↓
ORIGIN SHIELD  [optional mid-tier cache]
  → HIT: cache response for requesting edge, return
  → MISS: continue downstream
  |
  ↓
L7 LOAD BALANCER
  Routing decision header: Host + path prefix
  Health check: GET /health every <N>s, threshold <M> failures
  Distribution strategy: least-connections (or round-robin)
  Injects: X-Forwarded-For, X-Forwarded-Proto, X-Request-ID
  Sticky sessions: <none / cookie SERVERID>
  Picks: backend-<N>
  |
  | Connection from LB pool (keep-alive TCP)
  | Protocol: HTTP/1.1 (or HTTP/2 if backends support it)
  ↓
BACKEND INSTANCE (backend-<N>)
  Sees: X-Forwarded-For (original client IP)
  Sees: X-Forwarded-Proto: https
  Executes: application logic
  Returns: HTTP 200 + Cache-Control: public, s-maxage=<TTL>
  |
  [Response travels back up through the same stack]
  [CDN edge stores response, returns to client]
```

### Artifact 2: Debugging "One Server Is Returning Errors Sometimes"

This is one of the most common production debugging scenarios behind a load balancer. The symptom: intermittent errors, but only some requests fail, and you can't reproduce it on demand.

**Hypothesis**: One backend instance is broken; others are fine. The load balancer keeps sending some requests to the broken instance.

**Step 1: Confirm the load balancer is in the picture.**
Check that the service is behind a load balancer with multiple backends. If it's a single instance, the problem is simpler. Look at your infrastructure configuration or service definition.

**Step 2: Get the backend instance identity into the response.**
Configure backends to add a custom header identifying themselves:
```
X-Backend-Instance: backend-3
X-Backend-Version: v2.4.1-abc123
```
Most frameworks can inject this from an environment variable set at deploy time. Without this, you're flying blind.

**Step 3: Make multiple requests and look for the bad header value.**
```bash
for i in $(seq 1 20); do
  curl -s -o /dev/null -w "%{http_code} $(curl -s -D - https://api.example.com/endpoint | grep -i x-backend-instance)\n" https://api.example.com/endpoint
done
```
Or simpler — use a tool that retains response headers and lets you see which requests returned errors. If you see `X-Backend-Instance: backend-3` on all the 500s and backend-1, 2, 4, 5 on all the 200s, you've localized the problem.

**Step 4: Check the load balancer's health check status.**
If the backend is sick, why hasn't the health check pulled it from rotation? Possible answers:
- The health check endpoint (`/health`) is returning 200 even though the application is broken. The health check doesn't exercise the broken code path.
- The health check threshold isn't met yet (e.g., requires 3 consecutive failures, but the backend is partially broken — succeeds 80% of the time).
- There is no health check configured, or it was misconfigured.
- The broken behavior is intermittent (flapping), so the backend passes health checks between real failures.

**Step 5: SSH or exec into the specific bad instance and reproduce directly.**
Bypass the load balancer entirely. If you can hit the backend instance directly (via its internal IP and port), curl it directly and see if you can reproduce the error. This confirms the problem is backend-specific, not in the load balancer or network path.

**Step 6: Investigate the divergence between instances.**
Why is this instance different? Common culprits:
- **Failed deploy**: A rolling deploy stopped midway; this instance has old code.
- **State corruption**: Local cache, in-memory state, or a file on disk got corrupted.
- **Resource exhaustion**: This instance ran out of file descriptors, memory, or database connections; others haven't yet.
- **Different configuration**: Environment variable or config file differs from its siblings.
- **External dependency**: This instance can't reach a downstream service (database replica, third-party API) that its siblings can.

Compare configuration, resource metrics, and logs between the bad instance and a healthy peer.

**Step 7: Take the bad instance out of rotation manually.**
Most load balancers have an admin API or console to deregister a specific backend immediately without waiting for health check thresholds. Do this before investigating further — stop the bleeding first, then diagnose.

**Step 8: Review health check coverage.**
After resolution, audit whether your health check would have caught this faster. Consider making the health check exercise a real read from the database and a real write (to a test key) to catch connection pool exhaustion and similar slow degradation.

---

## Pitfalls

**Pitfall: Setting `Vary: Cookie` on static assets.**
If your server returns `Vary: Cookie` on CSS or JavaScript files (often inherited from a catch-all middleware), the CDN creates a separate cache entry per cookie value. Every unique user gets their own cache entry. Cache hit rate collapses to near zero, and your origin gets hammered. Fix: strip `Vary: Cookie` from static asset responses, or configure the CDN to ignore it for specific URL patterns.

**Pitfall: Forgetting `X-Forwarded-For` means nothing without trust.**
Your backend can read `X-Forwarded-For` to get the client's IP for rate limiting, logging, or geo-blocking. But this header is trivially faked by clients — they can send `X-Forwarded-For: 1.2.3.4` themselves. Only trust `X-Forwarded-For` values injected by your own trusted proxies. Configure your application to read only the *last* IP added by your own load balancer, not any client-supplied prefix. Many frameworks have a "trusted proxies" configuration for exactly this reason.

**Pitfall: TLS certificate not covering internal hostnames.**
When you configure end-to-end TLS (edge to backend), the backend needs a certificate for its internal hostname (e.g., `backend-3.internal.example.com`). Engineers often forget this and configure the load balancer to skip certificate verification on the internal leg, which defeats the purpose of end-to-end TLS. Use an internal CA or a wildcard/SAN cert that covers your internal hostname pattern.

**Pitfall: Sticky sessions masking a scaling problem.**
Sticky sessions can create "hot" backends — a small number of highly active users get pinned to the same backend, overloading it while other backends are idle. The right fix is to externalize session state so any backend can serve any user. If you're using sticky sessions, monitor backend load distribution; if it's lopsided, investigate why.

**Pitfall: Health checks that don't represent real health.**
A health endpoint that returns 200 based on `return "ok"` — without checking the database, cache, or any critical dependency — will pass while the application is completely broken. Health checks that check dependencies can also fail too aggressively: if the health check endpoint checks a flaky third-party API, it will pull your backend from rotation due to an external problem you can't control. The sweet spot: check internal dependencies you own (database, local cache), but don't check external services you don't control.

**Pitfall: Cache invalidation that only hits one CDN region.**
When you purge a URL via the CDN API, the purge must propagate to all edge nodes globally. Most CDN APIs initiate a global purge, but propagation takes seconds to minutes. If you check `X-Cache` immediately after a purge, some edge nodes may still have the old content. Worse, some CDN configurations let you purge a specific edge node — engineers sometimes do this by accident when debugging and then wonder why other regions still have stale content.

**Pitfall: Connection draining timeout too short during deploys.**
If your application handles long-lived requests (file uploads, streaming responses, webhook processing) and your connection drain timeout is 30 seconds, requests that take 45 seconds will be cut off mid-flight during every deploy. Increase the drain timeout to comfortably exceed your 99th-percentile request duration. The cost is slightly slower rolling deploys; the benefit is zero dropped requests.

**Pitfall: Thundering herd on CDN cache population.**
When a CDN edge node gets a cache miss for a popular URL, it should send *one* upstream request and coalesce all the concurrent client requests waiting on the same key. This is called **request coalescing** or **request collapsing**. Most CDNs do this by default, but some configurations or older CDNs don't. If coalescing is disabled, a sudden spike of traffic to an uncached URL hits your origin with a flood of simultaneous requests. Verify your CDN enables request coalescing and configure **stale-while-revalidate** to serve the old cached version while a single background fetch updates it.

---

## Terms Used

**Reverse proxy** — An intermediary that sits in front of backend servers, accepting client connections on their behalf. The client has no knowledge of the proxy. All load balancers, CDNs, and API gateways are reverse proxies.

**Forward proxy** — An intermediary that acts on behalf of clients, fetching resources from external servers. The client is aware of and configured to use the proxy.

**L4 load balancing** — Load balancing at the TCP/UDP transport layer. Cannot inspect application-layer content; routes based on IP address, port, and connection state only.

**L7 load balancing** — Load balancing at the HTTP application layer. Terminates incoming TCP connections, reads HTTP headers and URLs, makes routing decisions based on application-level content.

**Round-robin** — A distribution strategy that cycles through backends in a fixed order.

**Least connections** — A distribution strategy that routes new connections to the backend with the fewest active connections.

**Sticky sessions (session affinity)** — A load balancing feature that routes a given client's requests consistently to the same backend, typically via a cookie.

**Health check** — A probe (active or passive) used by a load balancer to determine whether a backend is capable of serving traffic.

**Connection draining** — A graceful shutdown mechanism that stops new connections to a backend while allowing in-flight requests to complete before removal.

**TLS termination** — The point in the request path where an encrypted TLS connection is decrypted and the plaintext content becomes accessible.

**CDN (Content Delivery Network)** — A geographically distributed network of reverse-proxy cache nodes that serve content from locations near end users.

**Edge node / PoP (Point of Presence)** — A single CDN cache server in a specific geographic location.

**Cache key** — The identifier used to look up a cached response, typically constructed from the URL plus any headers specified in the `Vary` response header.

**Cache hit** — A cache lookup that finds a valid stored response. The cache serves the response without contacting the origin.

**Cache miss** — A cache lookup that finds no valid stored response. The cache fetches from origin, stores the response, and then serves it.

**Origin shielding (shield PoP)** — A mid-tier CDN cache layer between edge nodes and the origin, preventing thundering-herd cache misses from overwhelming the origin server.

**Cache invalidation** — The act of marking cached responses as stale before their TTL expires, forcing the cache to fetch fresh content from origin.

**Surrogate key (cache tag)** — A CDN-specific mechanism to associate arbitrary tags with cached responses, enabling group invalidation with a single API call.

**`Vary` header** — An HTTP response header that tells caches which request headers to include in the cache key, allowing different cached representations of the same URL.

**`s-maxage`** — A `Cache-Control` directive that sets the TTL for shared caches (CDNs, proxies) independently of `max-age`, which governs browser caches.

**`X-Forwarded-For`** — An HTTP request header, added by proxies, containing the IP addresses of clients and proxies in the forwarding chain.

**Request coalescing (request collapsing)** — A CDN behavior that deduplates simultaneous cache misses for the same cache key into a single upstream fetch.

**Thundering herd** — A failure pattern where a large number of concurrent cache misses all hit an origin simultaneously, overwhelming it.

**Weighted distribution** — A load balancing strategy that assigns relative capacity weights to backends, routing proportionally more traffic to higher-weighted backends.

**URL fingerprinting** — Embedding a content hash in asset filenames or URLs so that changed content gets a new URL and old content can be cached indefinitely.

---

## Going Deeper

The concepts in this lesson have two natural next directions.

**Connection management and protocol efficiency.** L6 covered how HTTP/2 and HTTP/3 changed multiplexing. Load balancers interact deeply with those protocols — an L7 load balancer that uses HTTP/1.1 on the backend leg loses HTTP/2's multiplexing benefits and reintroduces head-of-line blocking at the backend connection level. Understanding how connection pools at the load balancer interact with protocol version choices is a real production concern.

**Performance reasoning.** The rung immediately following this one (L09) focuses on latency vs. bandwidth — and the CDN architecture covered here is one of the most important real-world examples of latency optimization. A CDN doesn't increase bandwidth; it reduces round-trip count and distance. When you study L09, you'll have a concrete mental model for *why* CDN edge caching helps (fewer round trips, shorter physical path) and *when* it doesn't (uncacheable content, so the same round trips still happen, just with an extra hop).

The next rung — **Latency vs. Bandwidth: Reasoning About Network Performance** — gives you the mathematical vocabulary to quantify what the CDN bought you: how much does halving the RTT actually speed up a page load, and when does buying more bandwidth not help at all?
