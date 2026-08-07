# Redis cache for DB queries

> Put a fast, in-memory store between your app and your database so repeated reads cost microseconds instead of milliseconds — but understand that the cache can serve data that's no longer current.

## Intuition

Imagine a barista who writes your regular order on a sticky note taped to the counter. Next time you walk in, they read the note and start making it before you've even finished saying "the usual." If you change your order, the note is wrong until someone peels it off and writes a new one — that's the window of staleness.

Redis is the sticky note. Postgres is the barista's full recipe book. The TTL is how long the note stays up before it curls off and gets thrown away.

## What's actually happening

A **cache-aside** (or *lazy loading*) pattern with TTL-based expiry:

1. **MISS** — the requested key is absent from Redis. The app fetches the row from Postgres, stores the result in Redis under a namespaced key (`caching-l02:product:<id>`) with `SET key value EX <ttl>`, then returns it to the caller.

2. **HIT** — the key is present. Redis returns the stored JSON in a single network round-trip (~1 ms), bypassing Postgres entirely.

3. **TTL expiry** — Redis automatically deletes the key after `ttl` seconds. The *next* request gets a MISS and re-fetches from Postgres. This is the cheapest form of invalidation: you trade freshness for simplicity.

4. **Staleness window** — if someone writes a new price to Postgres *without* touching Redis, the cache continues serving the old price for up to `ttl` seconds. The data is *stale but not wrong* from Redis's perspective — it's returning exactly what it was asked to store.

5. **Manual invalidation** — calling `DEL key` (the "Evict cache key" button) collapses the staleness window immediately: the next read goes to Postgres and re-warms the cache with fresh data. This is the write-invalidation strategy, the canonical fix for the staleness problem.

The key/namespace convention matters in production: `caching-l02:product:3` makes the owning service, concept, and entity obvious in `redis-cli KEYS *` output, and lets you bulk-evict by scanning a prefix.

## Walkthrough

A Fastify server (`server.ts`) connects to both Redis (ioredis) and Postgres (node-postgres). Both connections are attempted at startup; if either is unreachable the relevant route returns `503` with a `docker compose` hint — the rest of the app still works.

**Schema bootstrap.** On the first `/product` request the server creates `caching_l02_products` (if missing) and inserts 20 seed rows named Product A–T with random prices. This keeps the PoC self-contained — no migration file needed.

**`GET /product?id=<1..20>&ttl=<1..120>`**

1. Checks Redis for `caching-l02:product:<id>`.
2. **HIT** → returns the cached JSON plus `ttlRemaining` from `REDIS TTL`.
3. **MISS** → waits 50 ms (simulating realistic DB latency), queries Postgres, `SET … EX <ttl>`, returns the row.

The `elapsedMs` field tells the story at a glance: MISS ≈ 55 ms, HIT ≈ 2 ms.

**`POST /update?id=<n>&price=<p>`**

Writes the new price directly to Postgres and **intentionally leaves Redis alone**. The response includes `cacheStillSet: true` and a `hint` naming how many seconds of staleness remain. This is the deliberate bad path — the one you run to feel the problem before learning the fix.

**`DELETE /evict?id=<n>`**

Calls `DEL caching-l02:product:<n>`. The next `/product` fetch is a MISS, Postgres returns the updated price, and Redis re-warms with fresh data. This is the write-invalidation fix.

**Demo UI flow for the staleness experiment:**
1. Set TTL to 15 seconds. Fetch product 1 → MISS, cached.
2. Fetch again → HIT, sub-5 ms.
3. Change price to $99 → Update price (no cache bust).
4. Fetch again → HIT still returns the *old* price. That's staleness.
5. Hit Evict cache key → next fetch is MISS, returns $99.

The sidebar tracks hit/miss counts and average latency per source, making the speedup concrete.

## Tools

- **Fastify** — the HTTP server; `registerRoutes` receives a `FastifyInstance` and mounts all four routes under the PoC prefix.
- **ioredis** — the Redis client; use `get`, `set … EX <ttl>`, `ttl`, `del`. The `lazyConnect: true` + `connectTimeout: 2000` options prevent the server from blocking at startup when Redis is down.
- **node-postgres (`pg`)** — `Pool` manages a small connection pool to Postgres; use it for the `SELECT` and `UPDATE` queries. `connectionTimeoutMillis: 2000` prevents a hung startup.
- **Zod** — validates and coerces the query-string numbers (`id`, `ttl`) at the edge so the handler body never sees raw strings.
- **`redis-cli`** — the best way to inspect cache state directly: `GET caching-l02:product:3` to see the stored value, `TTL caching-l02:product:3` to see seconds remaining, `KEYS caching-l02:*` to list all PoC keys.
- **`redis-cli MONITOR`** — streams every command Redis receives in real time; open it in a terminal while clicking the demo buttons to watch GET/SET/DEL calls arrive.
- **psql** — `SELECT id, name, price FROM caching_l02_products ORDER BY id;` to confirm the DB row has the updated price while the cache still serves the old one — makes the staleness concrete.
- **Chrome DevTools → Network** — inspect the `elapsedMs` in the JSON responses; a HIT and MISS for the same product make the latency gap immediately visible.
- **curl / HTTPie** — useful for scripting the staleness experiment without the UI: `curl "localhost:3001/api/pocs/caching.L02/product?id=1&ttl=5"` twice to observe HIT/MISS.
