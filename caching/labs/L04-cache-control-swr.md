# Cache-Control & stale-while-revalidate

> Serve old content instantly, refresh it silently — and evict it the moment the data changes, not the moment someone notices it's wrong.

## Intuition

Imagine a coffee shop's menu board. When prices change, the manager doesn't shut the shop and make every customer wait while the new board is printed. Instead, she keeps the old board visible (stale but useful), sends someone to the back room to print the new one, and swaps it in when it's ready. That's `stale-while-revalidate`: serve what you have, update in the background.

Now imagine she also has a printed copy of the old price list in her pocket. When a supplier calls to say "prices just changed," she rips up the pocket copy immediately — she doesn't wait for it to get old on its own. That's event-based invalidation: explicit eviction triggered by a write, not by the passage of time.

## What's actually happening

**Cache-Control** is an HTTP response header that tells every cache in the chain (browser, CDN edge, proxy, service worker) exactly how long to treat a response as usable. The key directives here:

- `max-age=N` — the response is **fresh** for N seconds from the moment it was generated. Any cache may serve it without touching the origin.
- `stale-while-revalidate=M` — after `max-age` expires, the response enters a **stale** window lasting M more seconds. During this window a cache *may* serve the stale copy immediately and simultaneously kick off a background fetch to refresh. The user pays zero wait time; the refresh happens in parallel.
- Once both windows expire the entry is **dead** and the next request must block on the origin.

**ETags** are fingerprints of a resource body. The server sends `ETag: "abc123"` with the response; the browser sends `If-None-Match: "abc123"` on the next conditional request. If the content hasn't changed, the server replies `304 Not Modified` (no body) — bandwidth saved, freshness confirmed.

**Deliberate invalidation** means not waiting for TTLs. When data changes you actively evict the cache entry. Strategies:
- **TTL** — passive; stale data survives until the clock runs out.
- **Event-based** — a write to the source of truth fires a `DEL` (or a purge API call to the CDN). Guarantees freshness immediately after a mutation.
- **Versioned keys** — embed a version token in the key (`user:42:v7`). A new version = a new key = automatic invalidation without touching old entries.

## Walkthrough

A Fastify server (`server.ts`) backed by Redis demonstrates all three invalidation modes against a single JSON resource.

**The resource** is a random integer computed by `computeResource()`, which sleeps ~150 ms to simulate real origin work (a DB query, an upstream API call). The server stores it in Redis under `caching:l04:resource` alongside a `generatedAt` timestamp.

**`GET /resource`** is the heart of the PoC. It:
1. Reads both the cached value and `generatedAt` from Redis.
2. Computes `age = now − generatedAt`.
3. Dispatches to one of three zones:
   - `age ≤ max-age (5 s)` → **fresh**: return cached immediately, set `X-Cache: HIT`.
   - `max-age < age ≤ max-age + swr (20 s)` → **stale**: return cached immediately (no user-visible latency), call `setImmediate` to recompute in the background and write the result back to Redis, set `X-Cache: STALE`.
   - `age > 20 s` → **expired**: block on `computeResource()`, cache the result, return `X-Cache: MISS`.

   Every response carries `Cache-Control: public, max-age=5, stale-while-revalidate=15` so any CDN or browser in the chain would behave identically.

**`POST /invalidate`** does a `DEL` on both Redis keys — event-based eviction. The next `GET` will be a hard miss regardless of age.

**`GET /status`** lets the UI poll the current age and zone without consuming the resource.

**`POST /reset`** is the same as `/invalidate` — used by the demo UI to clear state for fresh experiments.

**The demo** has two modes:
- **Manual fetch** — click once per second and watch the zone badge move from `fresh` → `stale-revalidating` → `recomputed` as time passes. The response log shows the `X-Cache` header value and the age of the entry at the moment you fetched.
- **Auto-fetch every 2 s** — the loop runs automatically. You'll see a run of HITs, then the zone shift to STALE (responses still instant, but a background revalidation fires), then eventually a MISS when the entry fully expires.

The **cache age timeline** in the sidebar visualizes the two zones as colored bars with a cursor showing where the current entry sits. Hitting **Invalidate** snaps the cursor back to the left by evicting the key.

**Edge cases:**
- If Redis is unreachable (profile not running), every route returns `503` with a hint and the header degrades to `Cache-Control: no-store`. The demo shows a red "Redis unavailable" state rather than crashing.
- If `setImmediate` background revalidation throws (e.g. Redis disconnects mid-refresh), the error is swallowed. The stale value stays in place; the next request in the SWR window will re-attempt.
- Two concurrent requests hitting the SWR zone will both return the stale value and both fire `setImmediate`. The second background write simply overwrites the first — no corruption, just a redundant recompute. Production systems add a Redis lock or `SET NX` to coalesce.

## Tools

- **Fastify** — HTTP server; handles `GET /resource`, `POST /invalidate`, `GET /status`, `POST /reset`. Use it to set `Cache-Control` and custom `X-Cache-*` headers per response.
- **ioredis** — Redis client; stores the cached value and `generatedAt` timestamp. Use `GET`/`SET`/`DEL` to implement the TTL + SWR logic manually — gives you precise control over zone boundaries without relying on Redis TTL.
- **Redis `GET` / `SET` / `DEL`** — the three primitives for read, write, and event-based eviction. Use `redis-cli KEYS 'caching:l04:*'` + `redis-cli GET caching:l04:resource` to inspect the store directly from your terminal.
- **`setImmediate`** — schedules background revalidation after the response is sent, keeping response latency zero for stale entries. In a production server you'd use a job queue (BullMQ) instead so the work survives a crash.
- **Chrome DevTools → Network panel** — inspect the `Cache-Control`, `X-Cache`, `X-Cache-Age`, and `X-Cache-Status` headers on each response. Sort by time to see freshness degrade across successive fetches.
- **curl** — fire requests from the terminal and watch headers directly: `curl -I http://localhost:3000/api/pocs/caching.L04/resource`. The `-I` flag returns headers only; run it repeatedly to watch `X-Cache` cycle through HIT → STALE → MISS.
- **redis-cli** — inspect and mutate the Redis state outside the app. `redis-cli GET caching:l04:resource` shows the cached JSON; `redis-cli DEL caching:l04:resource caching:l04:generatedAt` simulates manual eviction. `redis-cli MONITOR` streams every command in real time — see the `SET` from background revalidation land seconds after the stale response was served.
- **Docker Compose `--profile cache`** — starts the Redis container the server connects to. Run `docker compose --profile cache up -d` from the repo root before starting the dev server.
