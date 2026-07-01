# Edge-cache topology

> Caching is not one layer — it is a chain of layers, each with a different scope, cost, and authority. Designing that chain, deciding which layer owns which responses, and controlling invalidation across the whole stack is a principal-level architecture decision.

## Intuition

Picture a hospital with three levels of supply storage. The nurse's station keeps a small cart of common supplies (the edge cache — fast, local, frequently restocked). The floor supply room holds a broader inventory (the origin shield — shared across many nurse stations, replenished less often). The central warehouse is the ground truth (the origin — expensive to reach, slow, but always correct).

When a nurse needs gauze, she checks her cart first (milliseconds). Cart empty? She walks to the floor room (a few seconds). Floor room empty? She calls the warehouse (minutes). Crucially, restocking the cart from the floor room does **not** require a warehouse trip. And if gauze is recalled, you can evacuate just the carts (edge-only purge, shield still warm) or the entire chain (full purge down to origin).

That is exactly what a three-tier cache topology does for HTTP responses.

## What's actually happening

**Tiers, TTLs, and authority**

A production edge-cache stack typically looks like:

```
Client → CDN edge PoP → CDN origin shield → Application server → Database
```

Each hop answers with what it has; on a miss it delegates to the next layer.

- **Edge** (CDN point-of-presence, or an in-process L1 cache): shortest TTL, highest hit rate for hot resources, geographically closest to the user. Tolerated staleness: seconds.
- **Origin shield** (a single CDN region nominated as "shield", or an in-process L2 cache): protects the origin from a thundering herd. When a CDN has hundreds of PoPs and a key expires, without a shield every PoP stampedes the origin simultaneously. With a shield, only the shield hits the origin; every PoP then refills from the shield. Tolerated staleness: tens of seconds to minutes.
- **Origin**: the canonical data source. Only the shield (or the first edge after a full purge) ever reaches here.

**Why the shield matters so much**

A popular API serving 500 CDN edge nodes, with a 10-second TTL and a 100 ms origin response time, would receive `500 requests/10 s = 50 req/s` purely from cache-refresh stampedes — with no user traffic at all. An origin shield collapses that to `1 request/30 s`. This is the principal-level insight: the shield's job is to be the only thing that talks to the origin.

**Purge authority**

Invalidation must be scoped correctly:
- **Edge-only purge**: a CDN API call that removes a key from all PoPs but leaves the shield warm. The next edge miss refills from the shield — fast, no origin call. Use this when you want to push a minor content update but origin load is not a concern.
- **Full purge** (edge + shield): forces the next request all the way to origin. Use this for correctness-critical invalidation (e.g., a security patch, a price update that must propagate immediately).
- **Tag-based purge** (not shown here, but see L08): keys share a surrogate tag; a single purge API call invalidates everything bearing that tag. This is how CDNs like Fastly and Cloudflare handle "invalidate all pages that include product #123."

**SLA-driven tiering decisions**

Not every resource belongs in every tier. A principal makes explicit decisions:

| Resource type | Edge TTL | Shield TTL | Notes |
|---|---|---|---|
| Static assets (JS, CSS, images) | 1 year | 1 year | Content-addressed filename; purge is instant via deploy |
| Public API responses | 10–60 s | 5–30 min | SWR headers; purge on write |
| Personalized responses | 0 (bypass) | 0 | Cache-Control: private |
| Auth tokens / session data | Never | Never | Must not be cached at shared layers |

Putting a personalized response in a shared CDN cache is a data-leak incident, not a performance win. SLA-driven tiering means documenting which cache tier is *allowed* to hold each resource class, enforced by Cache-Control headers and gateway policy.

## Walkthrough

This PoC simulates the three-tier topology in a single Fastify process backed by Redis. Two Redis namespaces stand in for edge (`poc:caching.L09:edge:<id>`) and shield (`poc:caching.L09:shield:<id>`). The "origin" is a deliberate 120 ms sleep — long enough to feel real, short enough not to be annoying.

**Server (`server.ts`)**

`GET /resource/:id` implements the full read path:
1. Check edge (`redis.get(edgeKey(id))`). Hit → return immediately, log tier `edge`.
2. Check shield. Hit → fill edge from shield data, return, log tier `shield`.
3. Origin miss → `originFetch()` (120 ms sleep + deterministic value), then write-through to both shield (TTL 30s) and edge (TTL 10s) in parallel.

`POST /purge/:id` deletes both keys simultaneously. `POST /purge-edge/:id` deletes only the edge key; the shield key remains, so the next request returns a shield hit and refills the edge — **no origin call**. This is the architectural punchline: targeted purge authority means you can push a freshness update to edge without taxing origin.

`GET /topology` scans all live keys and returns their TTLs — this is what the UI's "live topology" panel reads.

**Demo (`Demo.tsx`)**

Three resource names (`alpha`, `beta`, `gamma`) let you see multiple independent keys in the topology simultaneously. The request log records every fetch with the tier it came from and actual roundtrip latency, so you can directly compare: origin call (~120 ms, red), shield hit (~5–20 ms, amber), edge hit (<5 ms, green). The TTL bars in the topology panel drain in real time — if you watch long enough you'll see an edge key expire and the next fetch fall through to shield.

The key interaction to try:
1. Fetch `alpha` three times fast — first is origin (120 ms), subsequent are edge (< 5 ms).
2. Click "Purge edge only" → next fetch is a shield hit (~10 ms) — no origin call.
3. Click "Full purge" → next fetch hits origin again (120 ms).
4. While `alpha` is cached, fetch `beta` — a separate, independent cache entry fills and ages on its own schedule.

The sequence diagram in the Diagram tab traces all three paths end-to-end.

If Redis is not running, every route returns a 503 with the exact `docker compose` command to start the `cache` profile.

## Tools

- **Redis** — the backing store for both cache tiers. Each tier is a separate key namespace with its own TTL, managed via `SETEX` (set with expiry). Use `redis-cli TTL <key>` or `redis-cli KEYS poc:caching.L09:*` to inspect tier state directly from the terminal.
- **ioredis** — the Node.js Redis driver. Used here for `get`, `setex`, `del`, `ttl`, and `keys`. `lazyConnect: true` lets the server start even if Redis is not yet ready; errors are caught and surfaced as 503s.
- **Fastify** — registers the cache-proxy routes. Typed generic params (`app.get<{ Params: { id: string } }>`) keep route handlers type-safe without extra middleware.
- **redis-cli** — the fastest way to verify cache state: `redis-cli KEYS 'poc:caching.L09:*'`, `redis-cli TTL poc:caching.L09:edge:alpha`, `redis-cli DEL poc:caching.L09:edge:alpha`. Faster than the UI for raw debugging.
- **curl / HTTPie** — test purge authority from the terminal without the UI: `curl -X POST localhost:3001/api/pocs/caching.L09/purge-edge/alpha` then immediately `curl localhost:3001/api/pocs/caching.L09/resource/alpha` to verify the shield-hit latency.
- **Chrome DevTools → Network panel** — inspect the `X-Cache` and `X-Cache-Tier` response headers on each fetch. In a real CDN these headers tell you whether the edge PoP or shield answered.
- **Chrome DevTools → Performance** — if you wire up real CDN edge caching (Cloudflare, Fastly, AWS CloudFront), the waterfall's TTFB column shows the tier difference: an edge hit may be < 5 ms; an origin call is hundreds of milliseconds.
- **docker compose `cache` profile** — starts Redis on port 6379. Run `docker compose --profile cache up -d` from the repo root. The server degrades gracefully with a 503 + hint if the profile is not running.
