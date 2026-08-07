# Cold-start safety & tag-based invalidation

> Two problems every production cache must solve: filling safely when every key is cold (cold-start), and clearing precisely when data changes (tag-based invalidation). Solve them wrong and you either hammer your database with a stampede or serve stale data indefinitely.

## Intuition

**Cold-start** — imagine a library that opens its doors after a renovation. Every patron rushes to the same shelf at once. If all 200 of them run to the storeroom to fetch the book simultaneously, the storeroom collapses. Instead, one person goes to the storeroom, the rest wait, and everyone shares the same copy when it arrives.

**Negative caching** — a patron asks for a book that doesn't exist. Without a note, every future patron who asks will also make the pointless trip to the storeroom. With a note ("this book doesn't exist"), future patrons get an immediate "no" at the shelf.

**Tag-based invalidation** — suppose 40 shelves contain copies of *anything* relating to an author. When that author updates their bio, you don't want to hunt through 40 shelves manually. Instead, every copy was labelled at shelving time ("this relates to author:hemingway"). Purge the label → every copy disappears atomically.

## What's actually happening

### Cold-start safety

When a cache key expires or has never been set, many concurrent requests will all get a miss at the same instant — the **thundering herd** (or cache stampede). They race to the origin together, multiplying origin load by the number of concurrent callers, which can cascade to an outage.

The classic fix is a **fill lock**: before fetching the origin, acquire a short-lived mutex on the cache key (Redis `SET key 1 NX EX 5` — set if not exists, expire in 5 seconds). Only the winner goes to the origin. Losers either wait and retry or get a "filling" response to hold off momentarily. When the winner finishes it stores the result and releases the lock.

**Negative caching** is the companion pattern: if the origin returns nothing, store a sentinel value (`__NULL__`) with a TTL. Future misses for that key cost a single Redis round-trip rather than a full origin call. Without it, a bot hammering a non-existent endpoint can create a continuous origin storm.

### Tag-based invalidation at scale

Simple key-by-key invalidation ("when product p1 changes, delete key `product:p1`") falls apart the moment one entity is represented across *multiple* keys — a detail page, a category listing, a search result, a recommendation box. You can't enumerate all of them at write time without coupling every write path to every read path.

**Tag-based purge** decouples this. At **write time** (when a key is cached), you annotate it with semantic tags: `product`, `category:electronics`. You maintain a **tag index** — a Redis Set for each tag, containing every cache key that carries that tag.

At **invalidation time** (when data changes), you:
1. Look up the tag's Set: `SMEMBERS tag:product`
2. Delete all member keys in one pipeline
3. Delete the tag's Set itself

Every consumer of that data — no matter how many distinct cache keys they produced — is purged with O(members) Redis ops, without the write path knowing about any of them. The dependency graph is maintained by the cache layer, not by business logic.

### Bounded fill

The fill lock TTL (5 seconds here) bounds the maximum time a lock can be held. If the fill process dies mid-flight, the lock auto-expires and the next request can retry. This is **bounded fill**: the cold window is finite by construction.

## Walkthrough

A Fastify backend (`server.ts`) and a React client (`Demo.tsx`) put all three patterns live against a real Redis instance.

**Origin.** A small in-process `Map` simulates a slow database with a 120ms artificial latency. Five products (`p1`–`p5`) exist; `p99` does not.

**Cache keys.** All keys are namespaced `caching.L08:product:<id>` so they don't collide with other PoCs. Tag index sets live at `caching.L08:tag:<tagName>`.

**GET /product/:id — the full cold-fill path:**
1. `GET product:<id>` from Redis. If present: parse and return immediately with `cached:true`.
2. If the value is the `__NULL__` sentinel: return 404 with `cached:true, negative:true` — no origin call.
3. On miss: attempt `SET lock:<id> 1 NX EX 5`. If lock already held by another request: return 202 "fill in progress, retry shortly" — demonstrates the contention case.
4. Winner fetches the origin (120ms delay). If null: store `__NULL__` and return 404. If found: pipeline-write the cached value *and* register it under both `tag:product` and `tag:category:<category>`, then release the lock.

**POST /product/:id — update and tag-purge:**
1. Validate the body with Zod.
2. Apply the change to the origin `Map`.
3. For each tag the updated product carries, `SMEMBERS` the tag's index and `DEL` all member keys plus the tag's own index Set in a pipeline.
4. Returns `{ updated, purgedKeys, tagsInvalidated }` — the client shows exactly what was cleared.

**GET /cache/inspect** — returns the raw cache state (keys, values, TTLs) and the tag index, polled every 2 seconds by the demo so you can watch TTLs tick down live.

**POST /cache/flush** — pattern-deletes all `caching.L08:*` keys for repeat experiments.

**What to try:**
- Click "GET /product/p1" twice: first response is `miss` (~120ms), second is `hit` (near-0ms).
- Click "Warm all (p1–p5)": all five products fill. Watch the cache inspector populate.
- Set a new price and click "Update & tag-purge": the purge row in the log shows every key cleared. GET the same product again — it's a cold miss, filling fresh from the (now-updated) origin.
- Select `p99` and GET it twice: first miss populates the negative sentinel, second is a `negative hit` — origin never called again.

## Tools

- **ioredis** — the Node Redis client; use it for all Redis commands including `SET ... NX EX` (atomic fill lock), `SETEX` (TTL-bounded cache set), `SADD`/`SMEMBERS` (tag index), and `pipeline()` (batch writes with a single round-trip).
- **Fastify** — HTTP server; use it to define all routes with typed params and body; its plugin model isolates the Redis client lifecycle cleanly.
- **Zod** — validates update bodies before they touch the origin; catches bad inputs at the edge before any cache or DB mutation.
- **Redis `SET key val NX EX <n>`** — the atomic lock primitive; `NX` means "only set if absent", `EX` sets expiry; use this whenever you need a distributed mutex without a library.
- **Redis `SMEMBERS` + `DEL`** — the two commands at the heart of tag-based purge; use `pipeline()` to batch the deletes so the invalidation is a single round-trip.
- **Redis CLI (`redis-cli`)** — inspect live state: `KEYS caching.L08:*`, `TTL <key>`, `SMEMBERS caching.L08:tag:product`; fastest way to verify that invalidation actually cleared the right keys.
- **Chrome DevTools → Network panel** — compare response times: cold fill vs cache hit; the latency column makes the difference obvious without instrumentation.
- **curl / HTTPie** — fire repeated GETs and a POST update from the terminal to verify the fill-lock and tag-purge outside the UI, e.g. `curl -X POST localhost:3001/api/pocs/caching.L08/product/p1 -d '{"price":199}' -H 'content-type: application/json'`.
- **Docker Compose `--profile cache`** — starts the Redis container the PoC depends on; the server degrades to 503 with a startup hint if the profile isn't running.
