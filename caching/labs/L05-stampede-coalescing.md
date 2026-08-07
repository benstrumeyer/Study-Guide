# Cache stampede & coalescing

> When a hot cache key expires, every in-flight request races to repopulate it — hammering the origin N times at once. Coalescing turns that thundering herd into a single origin call, with everyone else waiting for the same in-flight Promise.

## Intuition

Picture a coffee shop where the espresso machine has a 10-second warm-up. A hundred customers walk in at the same moment. Without a queue: everyone barges straight to the machine and fights over it — a hundred hands on one handle, all doing the same pointless warm-up simultaneously. With a queue: the first person starts the machine, the other 99 wait behind them, and when it's ready they all get their coffee from that one run.

Your cache is the espresso machine. The warm-up is the expensive origin fetch. The cache stampede is all 100 customers grabbing the handle. Coalescing is the queue: one request does the work, the others piggyback.

## What's actually happening

A **cache stampede** (also called a *thundering herd*) is a race condition. A popular cache key expires (TTL lapses or is evicted). At the instant of expiry, many concurrent requests all read the cache, all see a miss, and all proceed to the origin to repopulate it. Instead of one origin call, you get N — often overwhelming the origin exactly when it's already under load.

Three main mitigations exist:

1. **Mutex / lock** — the first misser acquires a lock and fetches; subsequent missers wait or return stale. Works, but adds lock management complexity and a stale-serve window.
2. **Request coalescing** — the first misser starts a Promise; subsequent missers attach to the same Promise. Zero extra latency for the "winner", minimal overhead for waiters. Works within a single process (or single node with a shared lock in Redis).
3. **Probabilistic early expiration (PER)** — each cache read has a small chance of early re-fetch proportional to how close the TTL is to zero, spreading load smoothly instead of spiking at expiry. Good for stateless caches that can't coordinate.

This PoC demonstrates **request coalescing** because it's the most teachable: the mechanism is a single `Map<key, Promise>` and the difference is immediately visible in origin-call counts.

## Walkthrough

A Fastify backend (`server.ts`) holds two routes and a small Redis TTL cache (2 s so you can watch it expire in real time).

**`GET /fetch?mode=stampede|coalesce`** — simulates one request. In **stampede** mode: read Redis → if miss, go straight to origin. In **coalesce** mode: read Redis → if miss, check `inflight` Map for an existing Promise → if one exists, `await` it (piggyback); otherwise start a new one, store it in `inflight`, and when it resolves write to Redis and delete from `inflight`. The TTL is 2 seconds so you can reload the demo tab and watch a fresh stampede.

**`POST /burst`** — the demo's main button. It: (1) expires the cache key with `DEL`, (2) fires `n` concurrent in-process requests with the same cache-miss/origin logic, (3) returns an aggregate: `{ originHits, summary: { origin, coalesced, cache } }`. With `mode=stampede` and `n=10`, you'll see `originHits: 10`. With `mode=coalesce`, you'll see `originHits: 1` — the other 9 are tagged `coalesced`.

**`fetchFromOrigin()`** — a 200 ms artificial delay with an incrementing `originCallCount`. The number ticks up each genuine origin call; watching it with coalescing shows it grows by 1 per burst regardless of `n`.

**Client (Demo.tsx).** Two "Burst" buttons — one per mode. Each fires `POST /burst` and streams the result into a side-by-side panel showing origin hits and a source breakdown. A bar chart at the bottom plots origin hits over the last 8 bursts: stampede bars go full height (n), coalesce bars sit at 1. The contrast is the whole lesson.

Edge cases in the coalescing implementation to notice:
- The `inflight` entry is deleted *after* the Redis write completes, so a third concurrent misser either sees the in-flight Promise or (if it arrives after resolution) a warm cache — no window where it starts a fresh fetch.
- If Redis is down the server returns 503 with a helpful hint; the UI renders a service-down banner instead of a broken experience.
- The `inflight` Map is in-process: in a multi-replica deployment you'd need a Redis lock (`SET key NX PX <ttl>`) instead, but the conceptual contract is identical.

## Tools

- **Fastify** — the HTTP server; provides the `/fetch`, `/burst`, `/reset`, and `/status` routes; the schema-first design keeps the server.ts concise.
- **ioredis** — the Redis client; used here for `GET`, `SET EX`, and `DEL`; also the store you'd use for a distributed mutex (SET key NX PX) in a multi-replica deployment.
- **Redis (Docker)** — the TTL cache layer; its 2 s expiry is what triggers the stampede; `redis-cli monitor` will show you exactly which commands hit the server and how many during each burst.
- **`Map<string, Promise>`** — the in-process coalescing store; the entire mechanism is ~10 lines; no external dependency needed within one process.
- **Chrome DevTools → Network** — watch the `/burst` request's response body to see `originHits` jump from N to 1 as you switch modes; timing shows the parallel burst completing in ~200 ms either way.
- **`redis-cli monitor`** — stream every Redis command in real time; in stampede mode you'll see N `GET` misses then N `SET`s; in coalesce mode you'll see N `GET` misses but only 1 `SET`.
- **curl** — quickly fire bursts from the terminal: `curl -s -XPOST localhost:3001/api/pocs/caching.L05/burst -H 'content-type: application/json' -d '{"mode":"coalesce","n":20}'` — readable JSON response shows the summary instantly.
- **Zod (implicit via Fastify body parsing)** — body shapes are kept simple here; the `mode` and `n` fields are validated inline; swap to explicit Zod schemas as the API grows.
