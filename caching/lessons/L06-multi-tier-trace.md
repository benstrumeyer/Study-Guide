# L06 — The Multi-Tier Cache Chain

> **Every non-trivial system is not one cache but four**: browser, CDN/edge, application cache, and database buffer pool — and the architect's job is to push the hit as far forward as correctness allows.

**Tier:** Intermediate  ·  **Lesson handle:** A four-tier request-path diagram annotated with each tier's scope, latency, and TTL, plus a classified allow-list of which response classes are shared-cacheable vs. private/never-shared-cached.

---

## Intuition

Picture an international airport. You land, and you need to get to the departure gate for your connecting flight. Between you and that gate are four checkpoints: the gate itself, the terminal security zone, the customs hall, and — at the outer edge — passport control at the border.

Every checkpoint has authority over a different population. The gate agent knows you specifically: your seat, your boarding pass, your meal preference. Terminal security sees everyone in your terminal. Customs sees everyone arriving from your flight. Border control sees every person entering the country.

Here is the key insight: **you want clearance as close to your gate as possible.** If the gate agent can wave you through, you never touch the other three queues. If customs can clear you, you skip border control but still walk through the terminal. Every checkpoint you skip is time saved, queue avoided, and pressure removed from the checkpoints behind you.

A cache chain works exactly the same way. The browser cache is your gate agent — it knows you personally, holds your session, and can answer without a single byte crossing the network. The CDN is customs — it knows the population of your region, can serve shared content without touching your data center, but must never touch anything that belongs to a specific person. Redis is the centralized arrivals hall — all your application servers share it, but it is still in your data center, not in a user's browser. The database buffer pool is border control — it can save you a disk read, but you had to make a network round trip to even get there.

Every tier exists because the tier in front of it sometimes can't answer. A miss at the browser means a network hop to the CDN. A miss at the CDN means a hop to your origin servers. A miss in Redis means a database query. A miss in the database buffer pool means a disk read. Each hop multiplies latency and load, and those costs compound across every user making every request.

The question is never "should I cache?" It is always "**which tier should own this response, and what does a miss cost if I get the classification wrong?**"

---

## What's actually happening

### The four tiers, in order from user to origin

#### Tier 1: The browser cache

The browser cache is **per-user and zero-network**. When a response is stored here, the next request for the same URL never leaves the browser process. Latency is measured in microseconds because the cache is read from disk or memory on the user's own machine. There is no round trip, no TCP handshake, no TLS negotiation.

The browser respects HTTP caching headers (`Cache-Control`, `ETag`, `Last-Modified`) to decide whether a cached copy is still fresh. When the copy is fresh, it is served immediately. When it is stale, the browser makes a conditional request with `If-None-Match` or `If-Modified-Since`; the server replies either with `304 Not Modified` (serve your stale copy, it is still good) or a full `200` with new content.

Scope: **exactly one user, on exactly one device.** Nothing stored in a browser cache is ever visible to another user. This is the only tier where it is safe — and correct — to store authenticated, personalized, per-user data. A user's shopping cart page, their account settings, their private inbox — all fine in the browser cache under a `Cache-Control: private` directive.

Typical TTL range: seconds to hours for dynamic content; minutes to days for semi-static assets; essentially forever (via content-hashed filenames with `max-age` in the millions of seconds) for truly immutable assets.

#### Tier 2: The CDN / edge cache

A CDN (content delivery network) interposes hundreds or thousands of servers — called edge nodes — geographically close to users around the world. When a user's browser misses its own cache and makes a network request, that request typically hits an edge node rather than traveling all the way to your data center.

The CDN caches responses at the edge node level. Every user in the same region who requests the same URL hits the same cached response. This is the defining difference from the browser cache: **the CDN is a shared tier.** One cached copy serves millions of users.

This shared nature is both the CDN's superpower and its greatest danger. Because one copy serves everyone, you get extraordinary leverage: a CDN can absorb massive read traffic for a popular static asset without a single request reaching your origin. But because one copy serves everyone, a personalized or authenticated response stored at the CDN would serve that private data to a different user who happens to request the same URL. That is not a bug. That is a data breach.

The CDN respects `Cache-Control: public` to decide what is shareable and `Cache-Control: private` (or `no-store`) to decide what must not be cached at this tier. The `s-maxage` directive is specifically designed for shared caches: it sets the TTL for CDN storage independently of the `max-age` that governs the browser cache.

Typical TTL range: minutes to days for shared content; zero for private content (`Cache-Control: private, no-store`).

Latency benefit over origin: from the edge to the user is typically low tens of milliseconds (depending on geography). A CDN hit avoids the much longer path to your data center.

#### Tier 3: The application cache (Redis or equivalent)

When the CDN misses, the request lands at your application servers. These servers are your compute — they run your code, evaluate your business logic, and sit in front of your database. Multiple application servers form a fleet, and they all share the same application cache, typically Redis running as a separate service.

Redis is an **out-of-process, fleet-wide cache.** Unlike an in-process cache that is per-server and lost on restart, Redis lives independently of any single application server. Every server in your fleet reads from and writes to the same Redis instance (or cluster), so a cache population from one server is immediately available to all others.

This tier is where most backend engineers think of "the cache." You issue a Redis GET, miss, query the database, populate with SET and a TTL, and return the result. The next request — from any server in the fleet — hits Redis instead of the database.

Scope: **fleet-wide, not per-user.** Redis is a shared resource across your entire application. This means it can store per-user data (keyed by user ID) safely — because the key includes the user identifier, different users get different keys — but it cannot be treated as a shared CDN-style resource that serves one value to all users.

Typical TTL range: seconds to minutes for volatile data; hours for stable aggregates; no TTL (explicit invalidation) for data you own the write path for.

Latency: a Redis hit in the same data center is typically sub-millisecond — much faster than a database query, even a fast indexed one, because there is no query parsing, no disk I/O, and no lock contention.

#### Tier 4: The database buffer pool (and query cache)

The database itself is not just raw disk. Every major relational database (Postgres, MySQL, SQL Server) maintains a **buffer pool**: a region of memory that holds recently-read pages of data. When your application queries the database, the database first checks whether the relevant data pages are already in memory. If they are, the query completes without touching disk. If they are not, the database fetches the pages from disk into the buffer pool and returns the result.

This means **the database is itself a cache** — a cache of disk pages in RAM. A heavily-used database with a well-sized buffer pool can achieve very high page-hit rates, serving most queries entirely from memory. You do not configure this cache directly; you size it (by allocating enough RAM for the buffer pool) and let the database's own LRU-like eviction policy manage it.

Some databases also have a separate **query cache** — a cache of query results keyed by the exact SQL text and parameters. Query caches have a mixed reputation: they can be effective for read-heavy workloads with repetitive queries, but they introduce overhead on every write (any write to a table invalidates all cached queries touching that table) and can become a bottleneck at high write rates. Many production systems run with the query cache disabled.

Scope: **per-database-instance.** The buffer pool is not shared across different database servers. If you run read replicas, each replica has its own buffer pool.

Latency: even a database query that hits the buffer pool entirely is slower than Redis — the query still has to travel over the network from application server to database server, be parsed, planned, and executed. A query that goes to disk can be orders of magnitude slower still.

---

### The miss cascade: what happens when each tier fails

This is the most important mental model for multi-tier caching: **a miss does not stop at the tier where it occurs.** It falls through to the next tier, which either serves from its cache or falls through again.

```
User request
    |
    v
[Browser cache] ---- HIT: return in microseconds, zero network
    | MISS
    v
[CDN / edge]    ---- HIT: return in low-double-digit milliseconds
    | MISS
    v
[Application]
    |
    v
[Redis]         ---- HIT: return in ~1ms, no DB query
    | MISS
    v
[Database]
    |
    v
[Buffer pool]   ---- HIT: query from memory, no disk I/O
    | MISS
    v
[Disk]          ---- slowest possible path; ~10ms+ for an I/O operation
```

Each step in the cascade is more expensive than the last, not just in raw latency but in **origin load.** A browser cache hit consumes zero server resources. A CDN hit consumes zero application server CPU and zero database load. A Redis hit avoids a database round trip. Only a full miss at every tier touches the disk — and at scale, that is the difference between a system that handles its traffic gracefully and one that buckles under load.

---

### The architect's first principle: push the hit forward

Given the cascade, the objective function is simple: **push the cache hit as far forward as correctness allows.**

"As far forward as correctness allows" is the important qualifier. You cannot push a personalized response into the CDN just to get a hit at tier 2 instead of tier 3 — that would serve someone else's data to the wrong user. You can only promote a response to a shared tier if every user who could receive it is entitled to exactly that content.

This means classifying every response you serve:

**Shared-cacheable responses** can live at the CDN. They are the same for every user who requests them. Examples:
- A product listing page with no logged-in state (no "Welcome, Ben" header, no user-specific pricing).
- A static JavaScript bundle.
- A publicly-readable blog post.
- An API response returning public data, such as a list of all countries, or current exchange rates for a public widget.

**Private responses** must never enter a shared tier. They contain data that belongs to a specific user and must be keyed to that user alone. Examples:
- A user's account page with their name, email, and billing status.
- An API response that returns the authenticated user's order history.
- Any response derived from session state, authentication tokens, or per-user feature flags.
- A page with a personalized "recommended for you" section even if the rest of the page is public.

The `Cache-Control` header is the contract that enforces this classification at the CDN tier. `Cache-Control: public, s-maxage=3600` tells CDNs "you may cache this for an hour." `Cache-Control: private, no-store` tells CDNs "do not store this under any circumstances."

---

### Where each tier fits on the scope-latency-TTL spectrum

| Tier | Scope | Round-trip latency (hit) | Typical TTL range | Who controls it |
|---|---|---|---|---|
| Browser cache | One user, one device | ~0 (local disk/memory) | Seconds to years | HTTP headers you set |
| CDN / edge | One region, all users | Low tens of ms | Minutes to days | HTTP `s-maxage` you set |
| Redis (application cache) | Entire fleet | Sub-millisecond | Seconds to hours | Your application code |
| DB buffer pool | One DB instance | Low milliseconds | Implicit / LRU | Database internals |

---

### The hardest rule: never share-cache per-user data at a shared tier

This deserves its own section because the failure mode is uniquely bad. Staleness is a correctness bug — a user sees yesterday's price instead of today's. A cross-user leak is a **security and privacy incident** — user A sees user B's order history, account details, or private messages.

The mechanism of a cross-user leak via caching is straightforward:

1. User A logs in. Their browser requests `/dashboard`. The application server generates a personalized response that includes User A's name, balance, and recent activity.
2. A misconfigured `Cache-Control` header (or a missing `Vary: Cookie` directive, or an accidentally set `public` flag) allows the CDN to store this response.
3. User B, who happens to request `/dashboard` from the same CDN edge node, receives User A's cached response.

This failure can happen without any breach of the authentication system. The database is secure. Redis is secure. The application code is correct. A single wrong cache header is sufficient to leak private data to a different authenticated user.

The fix is defensive classification:
- Default to `private, no-store` for any response that touches authenticated state.
- Explicitly promote to `public` only for responses you have verified contain zero user-specific data.
- Use `Vary: Cookie` or `Vary: Authorization` as a backstop on shared tiers — this tells the CDN to include the cookie or authorization header in the cache key, so different users never get the same cache entry. (Though note: this destroys the sharing benefit, so the better fix is to split public and private content rather than relying on `Vary` alone.)

---

## The workflow (copy this)

Use this workflow whenever you are reasoning about caching for a new endpoint or troubleshooting a caching-related performance or correctness issue.

**Step 1 — Name the response**
Write down the URL or endpoint in question. Note what it returns and whether the content is the same for every user or differs by authenticated identity.

**Step 2 — Classify it**
Answer: "Is this response the same for every user who can legally receive it?"
- Yes → candidate for shared caching (CDN tier allowed).
- No → private; may only live in browser cache (keyed to this user's session) or application cache (keyed to the user's ID in Redis).

**Step 3 — Trace the request path through all four tiers**
For each tier, ask:
- Does a cached copy exist here? (Is there anything in the cache?)
- Is it fresh? (Is the TTL still valid, or is the content still current?)
- If yes to both: hit. Stop here. Record the hit tier, scope, and latency.
- If no: miss. Move to the next tier.

Write down the full path for both the hit case and the full-miss case.

**Step 4 — Annotate each tier with scope, latency, and TTL**
For each tier in the path, note:
- Scope: who shares this cached copy?
- Latency: roughly how fast is a hit at this tier?
- TTL: how long does a copy live here, and why did you choose that duration?

**Step 5 — Identify the furthest-forward safe tier**
Given your classification from Step 2, what is the earliest tier where this response can safely live?
- Shared-cacheable content: aim for the CDN tier. Verify the `Cache-Control` headers on the response actually permit CDN caching.
- Private content: can the browser cache it? (Yes, with `Cache-Control: private`.) Can Redis cache it with a user-scoped key? (Yes.) Can the CDN cache it? (No.)

**Step 6 — Check your TTLs for cascade consistency**
If the CDN caches a response for 10 minutes and Redis caches the underlying data for 2 minutes, the CDN tier will serve stale data for up to 8 minutes after Redis has refreshed. Decide whether that is acceptable or whether you need the CDN TTL to be shorter than (or equal to) the origin TTL.

**Step 7 — Check your invalidation coverage**
When the underlying data changes, which tiers need to be invalidated?
- If you invalidate Redis but not the CDN, the CDN will continue serving the old version.
- If you invalidate the CDN but not the browser caches, users with a live browser-cached copy are unaffected until their TTL expires.
- Write down the full invalidation chain for any event that changes this data.

---

## Produce the artifact

Your artifact for this lesson is a four-tier trace diagram for a real or realistic endpoint from a system you work on or are studying. Fill in the template below.

```
FOUR-TIER CACHE TRACE
=====================
Endpoint: GET /[path]
Description: [What this returns in one sentence]
Classification: [ ] Shared-cacheable  [ ] Private

─────────────────────────────────────────────────────────────────
TIER 1: Browser Cache
─────────────────────────────────────────────────────────────────
Scope:   One user, one browser instance
Latency: ~0ms (local)
TTL:     [value and justification, e.g., "300s — stale dashboard data 
          is acceptable for up to 5 min per product decision"]
Header:  Cache-Control: [your directive here]
Allowed: [ ] Yes — response is private, belongs to this user
         [ ] No — response is shared-cacheable (browser can still cache it
             but under public rules)
Notes:   [anything notable about this tier for this endpoint]

─────────────────────────────────────────────────────────────────
TIER 2: CDN / Edge
─────────────────────────────────────────────────────────────────
Scope:   All users in a region sharing one edge node
Latency: ~10–50ms round-trip to edge (depends on geography)
TTL:     [value or "NOT CACHED AT THIS TIER"]
Header:  Cache-Control: [s-maxage=N or private/no-store]
Allowed: [ ] Yes — response is identical for all users (public content)
         [ ] No — response contains per-user data; CDN caching PROHIBITED
Cross-user leak risk if wrong: [describe what would leak]
Notes:   [e.g., "must set Surrogate-Control or s-maxage; default CDN 
          behavior may cache even without explicit public"]

─────────────────────────────────────────────────────────────────
TIER 3: Application Cache (Redis)
─────────────────────────────────────────────────────────────────
Scope:   Entire application fleet (all app servers share one Redis)
Latency: ~0.5–2ms (local network, in-datacenter)
TTL:     [value and justification]
Key:     [e.g., "product:{id}:listing" or "user:{user_id}:dashboard"]
Allowed: [ ] Yes — always allowed; key scoping controls privacy
         [ ] Not applicable (e.g., response generated entirely from 
             browser-local or CDN-served data)
Notes:   [e.g., "user-scoped key; different users get different Redis 
          entries; no cross-user exposure"]

─────────────────────────────────────────────────────────────────
TIER 4: Database Buffer Pool
─────────────────────────────────────────────────────────────────
Scope:   One database instance (not shared across replicas)
Latency: ~1–10ms for buffer-pool hit; ~10–100ms+ for disk read
Effective: [Implicit — managed by DB internals, not your code]
Notes:   [e.g., "hot product rows likely in buffer pool; cold long-tail 
          products may hit disk — reason to keep Redis TTL warm for 
          popular items"]

─────────────────────────────────────────────────────────────────
FULL MISS PATH COST ESTIMATE
─────────────────────────────────────────────────────────────────
Browser miss → CDN miss → Redis miss → DB disk read
Estimated latency:  [~Xms total, rough order-of-magnitude]
Origin load impact: [describe what hits the DB under full-miss load]

─────────────────────────────────────────────────────────────────
RESPONSE CLASS ALLOW-LIST (fill both rows)
─────────────────────────────────────────────────────────────────
| Endpoint / Response          | CDN-cacheable? | Reason                        |
|------------------------------|----------------|-------------------------------|
| [Your shared-cacheable one]  | YES            | [e.g., "same for all users,   |
|                              |                |  no auth state"]              |
| [Your private one]           | NO             | [e.g., "contains user's name  |
|                              |                |  and account balance; leak    |
|                              |                |  risk if CDN caches it"]      |
```

**Worked example — a typical e-commerce scenario:**

```
FOUR-TIER CACHE TRACE — WORKED EXAMPLE
=======================================

--- Endpoint A: GET /products/42 (public product detail page, no auth) ---
Classification: Shared-cacheable

Tier 1 Browser:  Cache-Control: public, max-age=300
                 TTL: 5 min. A brief stale window is acceptable; price 
                 changes propagate in minutes, not hours.
Tier 2 CDN:      Cache-Control: public, s-maxage=600
                 TTL: 10 min at edge. Product data changes infrequently; 
                 CDN absorbs the bulk of traffic. CDN-cacheable: YES.
Tier 3 Redis:    Key: product:42:detail  TTL: 3600s (1 hour)
                 Origin calls to DB happen at most once per hour per product 
                 per region.
Tier 4 DB pool:  Product rows for popular items are almost certainly 
                 hot in the buffer pool. Long-tail items may hit disk.

--- Endpoint B: GET /account/orders (authenticated user's order list) ---
Classification: Private

Tier 1 Browser:  Cache-Control: private, max-age=60
                 Browser may cache for 1 min for back-navigation UX. 
                 Private: no other user can ever see this copy.
Tier 2 CDN:      Cache-Control: private, no-store
                 CDN-cacheable: NO. If cached here and User B requests 
                 the same URL, they receive User A's order list.
                 Cross-user leak risk: order IDs, amounts, shipping address.
Tier 3 Redis:    Key: user:8821:orders  TTL: 120s
                 User-scoped key — no cross-user exposure. Fine to cache.
Tier 4 DB pool:  Order rows per user vary in temperature. New orders are 
                 hot; old order history may be cold.

RESPONSE CLASS ALLOW-LIST
| Endpoint                  | CDN-cacheable? | Reason                            |
|---------------------------|----------------|-----------------------------------|
| GET /products/42          | YES            | Public data; same for all users   |
| GET /account/orders       | NO             | Per-user; leaks orders if shared  |
```

---

## Pitfalls

**Pitfall 1: Caching a logged-in response at the CDN**
The tell: Your CDN's cache hit rate is suspiciously high on pages that "should be" user-specific, OR users complain they see another person's name or account data. You discover the response has `Cache-Control: public` (or no `Cache-Control` at all, which some CDNs treat as cacheable by default).
Fix: Audit every response that touches authenticated state. Default to `Cache-Control: private, no-store` for all auth-gated endpoints. Promote to `public` only after an explicit review. Never rely on "surely nobody would cache this" — make the header unambiguous.

**Pitfall 2: Double-counting TTLs across tiers**
The tell: You set a 10-minute TTL in Redis and a 60-minute TTL at the CDN. After a price change, Redis reflects the new price almost immediately, but users see the old price for up to an hour. You assumed that updating Redis would propagate forward.
Fix: Think of multi-tier TTLs as **additive** in the worst case. If the CDN can serve a stale response for 60 minutes after Redis updates, the user-visible staleness window is up to 60 minutes, not 10. Either make the CDN TTL shorter than the Redis TTL, or implement CDN cache purging on data change so the CDN entry is explicitly invalidated rather than just aged out.

**Pitfall 3: Assuming Redis is the only cache**
The tell: You've carefully tuned Redis TTLs and invalidation logic, but the system still occasionally serves stale data or exhibits unexpectedly low latency on warm queries. You forgot the browser cache (responses that are still fresh in the user's browser will never hit Redis) and the DB buffer pool (your "slow" DB queries are actually fast because the pages are hot in memory, masking the need for Redis in the first place).
Fix: Trace the actual request path end-to-end, not just the Redis-to-DB segment. Use your browser's DevTools Network tab to see which responses are being served from browser cache. Use `EXPLAIN ANALYZE` or equivalent in your database to see whether queries are hitting disk or memory.

**Pitfall 4: Forgetting the database buffer pool exists**
The tell: You remove Redis from the stack as an "unnecessary complexity," and performance stays acceptable — until load increases and it collapses. The buffer pool was masking the need for Redis, but it cannot absorb the write amplification of thousands of concurrent application server connections, each issuing the same query.
Fix: The buffer pool is not a substitute for an application cache. It saves disk I/O within the database, but every Redis miss still generates a network round-trip from app server to database, a query parse, a lock acquisition, and a result serialization. Redis moves that work entirely outside the DB. Keep both.

**Pitfall 5: Invalidating one tier but not the ones in front of it**
The tell: You trigger a cache invalidation in Redis when a product price changes. The database now returns the new price. But users still see the old price for minutes. The CDN is still serving a stale cached response that was populated before your invalidation.
Fix: Invalidation must cascade forward, not just touch the tier closest to the origin. Whenever you write new data, invalidate or purge every tier that may hold a cached representation: CDN purge API call, Redis DEL or key expiry, and optionally a short browser cache TTL so browsers do not hold stale copies beyond a brief window. The order matters: invalidate the outermost tier first so no new edge-cached responses are written while you're clearing the inner tiers.

**Pitfall 6: Using `Vary: Cookie` as a security substitute**
The tell: You have a CDN-cached endpoint and you add `Vary: Cookie` because you realize some users are logged in when they hit it. You assume this is safe. But high-cardinality variation on Cookie values means every unique cookie generates a distinct cache entry — effectively destroying CDN cacheability — without actually guaranteeing that two different users with different auth cookies cannot get cached responses intended for each other (depending on CDN implementation and cache key handling).
Fix: `Vary: Cookie` is not a security boundary. If a response contains per-user data, the correct answer is `Cache-Control: private, no-store` — do not cache it at the CDN at all. Restructure your pages to separate the public shell (CDN-cacheable) from the personalized fragment (fetched separately per user) rather than trying to make one mixed response safe for shared caching.

---

## Terms used

- **Multi-tier caching**: The architecture in which a request passes through a sequence of independent caches (browser, CDN, application cache, database buffer pool), each with different scope and latency, before reaching the origin.

- **Browser cache**: A per-user, per-device cache maintained by the web browser. Zero-network for cache hits. Governed by HTTP `Cache-Control` headers. Scope: exactly one user.

- **CDN (content delivery network)**: A distributed network of edge servers geographically close to users that cache responses from your origin. Scope: all users who route through the same edge node. A shared tier.

- **Edge cache**: The cache layer within a CDN. Each edge node maintains its own cache. A CDN hit means the edge node served the response without reaching your origin servers.

- **Application cache**: A cache shared across your entire application fleet, typically implemented with Redis or a similar key/value store. All application servers read from and write to the same cache. Scope: fleet-wide.

- **Database buffer pool**: A region of RAM inside the database process that holds recently-read data pages from disk. Effectively a disk-access cache managed by the database itself. Scope: one database instance.

- **Query cache**: A separate database-level cache that stores the results of entire queries keyed by SQL text. Less commonly used than the buffer pool; often disabled in write-heavy workloads.

- **Scope**: The population of users or servers that share a single cached copy. Browser: one user. CDN: one region's users. Redis: entire fleet. DB buffer: one DB instance.

- **Shared cache**: Any cache whose entries are visible to more than one user. CDN edge caches and Redis are shared caches. Browser caches are not.

- **Private (Cache-Control directive)**: Instructs shared caches (CDN, proxies) that a response must not be stored by them. The response may only be cached in the browser (one user's private cache).

- **Public (Cache-Control directive)**: Explicitly permits shared caches to store the response. Required for CDN caching to be intentional rather than accidental.

- **Cross-user leak**: A security and privacy incident in which a cached copy of one user's private response is served to a different user. The canonical worst-case caching failure.

- **Origin**: The authoritative source of data — typically your application servers and database. A request reaches the origin only after missing every cache tier.

- **TTL (time-to-live)**: The duration for which a cached copy is considered fresh. After expiry, the cache must revalidate or re-fetch.

- **Cache hit**: A request that is served from a cache without reaching the next tier or the origin.

- **Cache miss**: A request for which no fresh cached copy exists, requiring a fallback to the next tier.

- **s-maxage**: A `Cache-Control` directive that sets the TTL specifically for shared caches (CDN, proxies), independently of `max-age` which governs browser caches.

- **Invalidation**: The act of explicitly marking a cached entry as stale or removing it, rather than waiting for its TTL to expire.

- **Miss cascade**: The phenomenon in which a cache miss at one tier triggers a lookup at the next tier, and so on, until the origin is reached or a hit is found.

---

## Going deeper

**Read:**
- The HTTP/1.1 caching specification (RFC 9111) is the authoritative reference for `Cache-Control` semantics, `Vary`, and conditional requests. Even a skim of the relevant sections builds a clearer mental model than most tutorials.
- Your CDN provider's documentation on cache key configuration, purge APIs, and the distinction between edge TTL and browser TTL. Different CDNs use different conventions (`Surrogate-Control`, `CDN-Cache-Control`, etc.) that override or supplement `Cache-Control`.

**Practice:**
- Pick a production or staging endpoint you work with. Use your browser's DevTools Network panel to identify which tier served the response (look for `Age`, `X-Cache`, `CF-Cache-Status`, or similar headers). Trace the full request path and annotate each tier's hit/miss status.
- Deliberately misconfigure a test endpoint with `Cache-Control: public` and verify in your CDN dashboard that personalized content would be cached. Then correct it. Seeing the failure mode in a safe environment cements the intuition.
- Instrument your application to log the Redis cache hit rate per endpoint. Find the five endpoints with the lowest hit rate and reason about whether they are missing because of TTL design, key cardinality, or write-invalidation gaps.

**Bridge to Rung 7 — Read-your-writes:**
You now understand that a multi-tier cache chain introduces multiple independent staleness windows, each governed by a different TTL and invalidation mechanism. Rung 7 explores a specific and particularly frustrating failure mode that emerges directly from this architecture: **a user's own write becomes invisible to them.**

When a user updates their profile and then immediately navigates to view it, the updated data exists in the database, has been invalidated in Redis, and yet the user sees their old profile. Why? Because their request hit a replica database (which hasn't yet replicated the write), or because a cache at some tier still holds the pre-write version, or because post-write routing sent them to a different application server that hadn't yet seen the invalidation signal.

This is the read-your-writes consistency problem. It is not an edge case — it is the default failure mode of any system that combines caches with replication. Rung 7 maps this problem onto the consistency spectrum, introduces the tools for fixing it (post-write primary routing, synchronous invalidation, sticky sessions), and teaches you how to choose the right fix based on how much of the caching benefit you are willing to sacrifice for stronger consistency guarantees.
