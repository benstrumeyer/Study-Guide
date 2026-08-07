# Multi-tier caching

> Every non-trivial system has more than one cache — and they each play a different role. Understanding which tier wins, and what happens when each one misses, is what separates a system that scales from one that silently underperforms.

## Intuition

Picture four security checkpoints at an airport, ordered from your gate to the outside world. Each checkpoint can say "you're fine, go through" — but only the last one (border control) does the actual verification work. You want to be cleared as close to your gate as possible.

The tiers are:
- **Browser cache** — your gate. Response is already on your machine. Zero latency, zero network.
- **CDN / edge** — a checkpoint in the same city. A few milliseconds. Your request never crosses an ocean.
- **App cache (Redis)** — a checkpoint in the same data-center. ~1–5 ms. Your request never touched a disk.
- **Database** — border control. Does the real work, costs 50–200 ms per round-trip.

Every tier that succeeds saves everything behind it from doing any work.

## What's actually happening

When a request arrives, each tier is checked in order. If a tier has a valid, unexpired copy of the data (a **hit**), it returns immediately and stops the chain. If not (a **miss**), the request falls through to the next tier.

**Browser cache** is controlled by the `Cache-Control: max-age` response header. The browser stores the response body and serves it directly from memory on repeat requests — no TCP connection, no DNS lookup, zero bytes over the wire. `max-age=30` means "serve this for 30 seconds without asking."

**CDN (shared proxy cache)** is controlled by `Cache-Control: s-maxage`. `s-maxage` is specifically for shared caches (CDNs, reverse proxies) — `max-age` is for private caches (browsers). A CDN node at the edge caches the response from your origin and serves it to every user nearby. Once your origin has answered one CDN node, thousands of users can be served from that node with ~1 ms latency. `stale-while-revalidate` tells the CDN to serve a stale copy while fetching a fresh one in the background — near-zero perceived latency even on TTL expiry.

**App cache (Redis)** sits between your application server and the database. On a miss, the app queries the DB, stores the result in Redis with `SET key value EX <ttl>`, and returns it. On the next request, `GET key` succeeds in ~1 ms and the DB is never touched. This is **cache-aside** (a.k.a. lazy loading): the app checks the cache first, and populates it on a miss. TTL expiry is the natural invalidation path; explicit `DEL key` is deliberate invalidation.

**Database** is the source of truth. All tiers are read-through projections of it. A DB miss means ~50–200 ms of I/O and compute. The entire tier stack exists to avoid this path for traffic that can tolerate bounded staleness.

The key tradeoff at every tier is **TTL vs consistency**. A long TTL means fewer DB hits but more staleness — a write to the DB won't be seen by cached clients until their TTL expires. Shorter TTL means fresher data but more origin load. The right TTL depends on how stale data is acceptable for your use case.

## Walkthrough

A Fastify server (`server.ts`) owns the CDN and app tiers. The browser tier is simulated in the React client (`Demo.tsx`). The "database" is a `setTimeout(120ms)` — just enough latency to feel real.

**Server — `/fetch` route**

Accepts `id`, `appTtl`, `cdnTtl`, and `bypassApp` query params. Logic:
1. If `bypassApp` is false, check Redis (`GET caching-l06:resource:<id>`).
2. On app **hit**: return immediately with `tier: "app"` and the TTL remaining.
3. On app **miss**: call `fetchFromDb(id)` (120 ms delay), store in Redis with `SET … EX <appTtl>`, return with `tier: "db"`.
4. Always set `Cache-Control: public, max-age=<browserTtl>, s-maxage=<cdnTtl>, stale-while-revalidate=10` — this is the CDN and browser tier instruction baked right into the HTTP response.
5. The `X-Cache-Tier` response header lets any intermediate proxy (or DevTools) know which tier served the origin's copy.

**Server — `/evict` route**

`DELETE /evict?id=<id>` calls `redis.del(key)`. This is deliberate invalidation: you call it right after a write so the next fetch gets fresh data instead of serving the old cached copy. The client also clears the browser-tier entry for completeness.

**Server — `/keys` route**

Returns all live Redis keys with their TTLs. The right-side panel polls this every 2 seconds so you can watch TTL counts down in real time.

**Client — browser tier simulation**

`browserCache` is a `Map<id, {data, expiresAt}>` module-level variable. Before every fetch, `browserCacheLookup(id)` checks if there is a non-expired entry. If yes, the whole server request is skipped and the tier waterfall shows "Browser HIT, 0 ms." After every successful server fetch, `browserCacheStore` saves the result keyed on `id` with an expiry of `browserTtl` seconds. This mirrors exactly what a real browser HTTP cache does — just implemented in JavaScript instead of the browser's network stack.

**The tier waterfall UI**

Shows four rows: Browser → CDN → App → DB. Rows before the resolved tier show "MISS", the resolved tier shows "HIT ✓", rows after are greyed out (never reached). Watch it shift left as the system warms up (first request resolves at DB; second at Browser) and shift right as TTLs expire.

**Try these sequences:**
1. Fetch "alpha" twice quickly — second resolves at Browser (0 ms).
2. Wait for `browserTtl` to expire, fetch again — resolves at App or CDN.
3. Click "Evict from all tiers" — next fetch must go to DB (120 ms).
4. Check "Bypass app tier" and fetch — forces DB every time regardless of Redis state. Watch latency jump.
5. Set App TTL to 5s, wait, watch it resolve at DB again — that's TTL-based expiry in action.

## Tools

- **ioredis** — the Redis client for Node.js; use `GET`/`SET … EX` for cache-aside, `DEL` for eviction, `KEYS pattern` to enumerate live entries. In production, swap `KEYS` for `SCAN` to avoid blocking the event loop.
- **Fastify** — the HTTP server; sets `Cache-Control` headers via `reply.header()`, which CDNs and browsers act on automatically.
- **Zod** — validates and coerces query params (`appTtl`, `cdnTtl`) with `z.coerce.number()` so string query params become typed integers without manual conversion.
- **`Cache-Control` header** — the CDN and browser tier contract. `max-age` = browser TTL; `s-maxage` = CDN TTL; `stale-while-revalidate` = serve stale while refreshing. Read RFC 7234 if you need the full grammar.
- **Chrome DevTools → Network tab** — inspect the `Cache-Control` and `X-Cache-Tier` response headers. The "from disk cache" / "from memory cache" labels on repeated requests are the browser tier showing you it worked.
- **`redis-cli` (or `redis-cli -h localhost`)** — `KEYS caching-l06:*` lists all cached entries; `TTL caching-l06:resource:alpha` shows TTL remaining; `DEL <key>` evicts manually. Fastest way to inspect the app tier without the UI.
- **curl** — `curl -v http://localhost:3000/api/pocs/caching.L06/fetch?id=alpha` to see the raw response headers including `Cache-Control` and `X-Cache-Tier` printed in the output.
- **Cloudflare / CloudFront analytics** — in production, the "Cache Hit Rate" dashboard metric tells you what fraction of requests your CDN absorbed. Aim for > 95% on static or slow-changing content.
