# Redis as a Cache (GET/SET/TTL)

> Redis sits in front of your database as a lightning-fast short-term memory: the first call pays the slow DB cost, every subsequent call gets the same answer back in milliseconds — until the TTL expires and the cycle starts again.

## Intuition

Think of a reference librarian who memorizes answers. The first time you ask "What's the capital of France?", they walk to the shelves, find the atlas, and read you "Paris." Then they write it on a sticky note on their desk. The next ten people who ask get "Paris" instantly — the librarian never touches the shelves again. But the sticky note has an expiry date: after a set time it falls off, and the next person triggers another trip to the shelves. That sticky note is your Redis `GET/SET/TTL`.

## What's actually happening

**Redis is a key/value store that lives entirely in RAM.** A `GET` on a key that exists returns its value in under a millisecond. A `SET key value EX N` stores the value and schedules Redis itself to delete the key after `N` seconds — you never have to clean it up manually. When the key is gone (expired or manually evicted), the next `GET` returns `nil` and your application knows to go back to the real data source.

The three operations you reach for constantly:

| Command | What it does |
|---|---|
| `GET key` | Return the stored string, or `nil` if missing/expired |
| `SET key value EX 10` | Store value; Redis deletes the key automatically after 10 s |
| `DEL key` | Remove the key immediately (manual eviction) |
| `TTL key` | How many seconds remain before the key expires |

Why RAM? Disk I/O is measured in milliseconds; RAM access in nanoseconds. A relational DB query that does even a simple index scan is 100–800 ms in a loaded system. Redis answers in 0.1–2 ms. That gap is where caching lives.

**Cache hit vs miss.** A *miss* means the key was absent — the app fell through to the slow source, computed the result, and wrote it to Redis. A *hit* means the key was present — the app returned the cached value immediately, never touching the slow source. The ratio of hits to total requests is your *hit rate*; a high hit rate means the cache is doing its job.

**TTL (Time To Live).** Without TTL, stale data lives forever. With TTL, Redis enforces a freshness contract: the worst-case staleness is exactly the TTL. You tune TTL based on how often the underlying data changes and how much staleness your users can tolerate.

## Walkthrough

A Fastify backend (`server.ts`) and a React client (`Demo.tsx`) together make the hit/miss cycle visible in real time.

**Connecting to Redis.** `server.ts` creates an `ioredis` client with `lazyConnect: true` so the server starts without crashing even if Redis isn't running. It listens for `ready` (sets `redisOk = true`) and `error` (sets `redisOk = false`). Every route checks `redisOk` before touching Redis; if Redis is down it returns a 503 with a plain-English hint to run the docker profile — the same degrade-gracefully pattern you'd use in production.

**`GET /compute?key=<k>&ttl=<seconds>`.** This is the main route:
1. Build the cache key: `nosql-l02:<queryKey>` (the namespace prefix avoids collisions with other apps sharing the same Redis instance).
2. `redis.get(cacheKey)` — if the result is not `null`, return it immediately as a `HIT` with `elapsedMs` and the remaining TTL from `redis.ttl()`.
3. On a `nil` (miss): wait 800 ms (`setTimeout`) to simulate an expensive DB call, compute a deterministic hash of the key, write it with `redis.set(cacheKey, value, 'EX', ttlSec)`, and return a `MISS` response.

**`DELETE /evict?key=<k>`.** Calls `redis.del(cacheKey)`. This is how you simulate TTL expiry on demand — or how you'd implement explicit cache invalidation when the underlying data changes.

**`GET /status`.** Returns `{ redisOk }` so the client can show the "Redis is not reachable" banner before the first real request.

**Client.** The React demo has two controls — cache key text and TTL number — and two buttons:
- **Fetch value** calls `/compute` and appends the result to the log. Watch `source` flip `MISS → HIT → HIT → … → MISS` as the TTL expires.
- **Evict key** calls `/evict` and inserts a marker in the log. The very next "Fetch value" will be a MISS.

A `setInterval` in the client ticks every second and decrements `ttlRemaining` on every log entry in local state, so you can watch the countdown live without re-fetching from the server.

The sidebar panel tracks average MISS timing vs average HIT timing and shows the speedup multiplier. A typical run shows ~800 ms for MISSes and ~2 ms for HITs — roughly a **400× speedup** — which is the whole point.

**Edge cases the PoC exercises:**
- Parallel requests during a miss (both go to the slow path here — fixing that is the *cache stampede* problem, L05).
- TTL = 1 s: watch the key expire in real time.
- Manual eviction mid-TTL: forces an out-of-band MISS.
- Redis unavailable: the server returns 503 and the client shows the docker hint banner — no crash, no unhandled rejection.

## Tools

- **Redis** — the in-memory key/value store; use it wherever you need sub-millisecond reads and can tolerate data that is seconds (or minutes) stale.
- **ioredis** — the Node.js Redis client; use `new Redis({ lazyConnect: true })` + `connect()` in a try/catch for graceful startup; use `.get()`, `.set()`, `.del()`, `.ttl()` for the four operations shown here.
- **Fastify** — the HTTP layer; handles the `/compute`, `/evict`, and `/status` routes with typed querystring generics.
- **`redis-cli`** — the Redis command-line shell; run `redis-cli monitor` to watch every `GET`/`SET`/`DEL` the server issues in real time. Run `redis-cli TTL nosql-l02:myValue` to inspect remaining TTL directly. Invaluable for debugging cache behavior.
- **`redis-cli KEYS nosql-l02:*`** — list all live cache keys in the namespace; useful to verify eviction actually happened.
- **Chrome DevTools → Network** — inspect the response JSON for `source`, `elapsedMs`, and `ttlRemaining`; compare two consecutive requests to the same key to see the timing gap.
- **Chrome DevTools → Console** — log `performance.now()` around a `fetch()` call to measure round-trip latency from the browser's perspective.
- **curl / HTTPie** — fire requests from the terminal: `curl "localhost:3000/api/pocs/nosql-stores.L02/compute?key=test&ttl=5"` twice in quick succession to see HIT/MISS without the UI.
- **Docker Compose `--profile cache`** — spins up the Redis container the server connects to; the canonical way to get Redis running locally in this repo.
