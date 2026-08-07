# Cache-aside & write strategies

> A cache is only useful if it says the right thing — the write strategy is how you keep it honest.

## Intuition

Think of a whiteboard next to a filing cabinet. The filing cabinet is your database: authoritative, durable, slow. The whiteboard is your cache: fast, cheap, but it gets out of date.

When someone asks you a question you've answered before, you read the whiteboard (cache hit). When they ask something new, you open the cabinet, read the answer, and write it on the whiteboard for next time — that's **cache-aside**.

The tricky part is *writing*. You have three options:

- **Cache-aside write**: update the cabinet, erase the whiteboard entry. Next reader re-copies it.
- **Write-through**: update the cabinet *and* the whiteboard at the same time. Always in sync, always a write to both.
- **Write-back**: update the whiteboard first, plan to update the cabinet later. Super fast, but if the office burns down before you copy it over, you lose the change.

## What's actually happening

### The read path (always cache-aside)

Cache-aside reads follow this contract: check the cache first; on a miss, load from the DB, write the result into the cache with a TTL, return it. Every subsequent read within the TTL is served from cache without touching the DB.

This is sometimes called *lazy population* because the cache fills itself on demand rather than being pre-loaded. It naturally handles sparse access patterns — only keys that are actually read ever take up cache space.

**Key namespacing** keeps your cache entries organized. A prefix like `poc:caching.L03:record:alpha` lets you:
- delete all entries for one PoC without touching others
- scan/list by prefix in Redis (`KEYS poc:caching.L03:*`)
- reason about ownership at a glance

### The write strategies compared

| | cache-aside | write-through | write-back |
|---|---|---|---|
| DB written on write? | immediately | immediately | deferred |
| Cache written on write? | no (invalidated) | yes | yes |
| Reads after write | may miss cache once | always hit | always hit |
| Risk | brief extra DB load | write latency × 2 | data loss on crash |
| Best for | read-heavy, write-rare | consistency-critical | write-heavy bursts |

**Cache-aside write**: write the DB, then delete (`DEL`) the cache key. The next reader gets a miss and re-populates. Simple and safe — the worst case is one extra DB read. This is what most applications default to.

**Write-through**: write the DB and the cache in the same request. Reads are always fast after a write. The cost is that *every* write touches both systems — if most written keys are never re-read, you've done extra work for nothing. Good for workloads where you write and then immediately read the same key.

**Write-back (write-behind)**: write the cache only, mark the key as dirty, flush dirty keys to the DB asynchronously on a timer. Writes are as fast as a Redis `SET`. The risk: if Redis restarts before the flush, those writes are gone. Used in write-burst scenarios (sessions, counters, carts) where the slight inconsistency window is acceptable.

### TTL and eviction

Every cache entry gets a TTL. When it expires, Redis evicts the key automatically, and the next read will miss and re-populate from the DB. TTL is a *background invalidation* strategy — simple, but coarse: the cache may serve stale data until the TTL fires.

## Walkthrough

A Fastify server (`server.ts`) talks to Redis via ioredis and an in-process `Map` that plays the role of a database.

**Reads — `GET /record/:key`**: checks Redis for `poc:caching.L03:record:<key>`. On a hit, returns `{ source: 'cache', cacheHit: true }`. On a miss, reads from the DB map, writes the value to Redis with `EX 30` (30-second TTL), returns `{ source: 'db', cacheHit: false }`. If Redis is unreachable, it falls back to the DB and returns `source: 'db-fallback'` so the UI can show the degraded state.

**Writes — `POST /write`**: accepts `{ key, value, strategy }`. Each branch implements one of the three strategies:
- `cache-aside`: `db.set(key, value)` then `r.del(cacheKey)` — DB first, cache invalidated.
- `write-through`: `db.set(key, value)` then `r.set(cacheKey, value, 'EX', TTL)` — both written synchronously.
- `write-back`: `r.set(cacheKey, value, 'EX', TTL * 10)` only; key added to `dirtyKeys`; a `setInterval` flushes dirty keys to the DB every 5 seconds. Longer TTL so the entry doesn't expire before it's flushed.

**Manual flush — `POST /flush`**: drains `dirtyKeys` immediately, reading each value back out of Redis and writing it to the DB. The demo UI shows a "Flush write-back" button when dirty keys exist.

**Evict — `POST /evict/:key`**: calls `r.del(cacheKey)` to manually remove one cache entry. Use this to force the next read to be a miss — great for testing the miss → populate path.

**State snapshot — `GET /state`**: scans Redis for all keys matching the namespace prefix, reads their values and TTLs, and returns them alongside the full DB map and the dirty-key set. The UI polls this every 3 seconds so both panels stay live.

**Graceful degradation**: every Redis operation is in a try/catch. If Redis is down, reads serve from the DB, writes fall back to DB-only (cache-aside semantics), and the UI shows a banner with the docker compose command to start the cache.

**The key insight to observe in the demo**: after a write-through, the immediately following read is a cache hit. After a cache-aside write, the immediately following read is a miss (cache was invalidated) — watch the log row change from `cache hit ✓` to `miss → db`. After a write-back, the DB state panel still shows the old value until the flush fires or you click "Flush write-back".

## Tools

- **ioredis** — the Redis client for Node. Use `new Redis({ lazyConnect: true, enableOfflineQueue: false })` for fast failure detection in local dev; it prevents the client from queuing commands indefinitely when Redis is down.
- **Fastify** — the HTTP server; each strategy is its own branch inside the `/write` handler. Fastify's plugin isolation means the cache connection is scoped to the PoC's routes.
- **Zod** — validates `{ key, value, strategy }` at the route boundary, including the `z.enum` check that ensures only the three valid strategy strings are accepted.
- **Redis CLI** — `redis-cli KEYS 'poc:caching.L03:*'` lists all entries; `TTL poc:caching.L03:record:alpha` shows seconds remaining. Run these while using the demo to confirm what the server is actually doing.
- **Redis CLI — `MONITOR`** — streams every Redis command in real time. Open a second terminal and run `redis-cli MONITOR` while clicking the demo buttons; you'll see the exact `GET`, `SET`, and `DEL` calls for each strategy.
- **Chrome DevTools → Network** — inspect `/state` responses to see the raw DB and cache snapshots; confirm that write-back entries appear in `dirtyKeys` before the flush.
- **`r.ttl(key)`** — returns the remaining seconds for a key; the UI shows this per-entry in the cache panel so you can watch TTL tick down.
- **Docker Compose cache profile** — `docker compose --profile cache up -d` starts the Redis container the server expects. The `REDIS_HOST` / `REDIS_PORT` env vars let you point at any Redis instance.
