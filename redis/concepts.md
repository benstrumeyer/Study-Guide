---
tags: [redis, study-guide, concepts]
---

# Redis — In-Memory Data Store: The CONCEPTS Ladder

Redis is a single-threaded, in-memory data structure server built around the idea that the fastest possible data access is no disk at all. It started as a simple key-value store and grew into a surprisingly broad platform — caching layer, message broker, session store, leaderboard engine, and more — all from one design decision: keep everything in RAM and expose it through a clean, composable command set. This ladder takes you from first principles to the subtle consistency tradeoffs that govern whether Redis belongs in a given architecture.

---

## Rung 1 — [Beginner] What Redis Actually Is: The Key-Value Core

**Cluster:** Redis as an in-memory, single-threaded key-value server; the request/response model over a persistent connection; keys as a flat global namespace; strings as the foundational value type; basic commands (SET, GET, DEL, EXISTS, INCR, APPEND); the redis-cli REPL; why "in-memory" is the whole point (latency vs. durability).

**Lesson handle:** Stand up a local Redis instance, connect with `redis-cli`, and build a working page-view counter using `INCR` with a naming convention like `views:page:home`. Explain in plain English why this beats hitting a SQL database for every request — not because SQL is slow in general, but because a round-trip to an in-memory process with no query planner, no locking, and no disk path is structurally faster for this access pattern.

---

## Rung 2 — [Beginner] The Core Data Structures: Hashes, Lists, Sets, Sorted Sets

**Cluster:** Hashes (field/value maps ideal for objects), lists (ordered sequences with push/pop from both ends), sets (unique members with membership testing and set algebra), sorted sets (members ranked by a floating-point score); choosing the right structure for the shape of the data; per-structure command families (HSET/HGETALL, LPUSH/RPOP/LRANGE, SADD/SISMEMBER/SINTER, ZADD/ZRANGE/ZRANK); the core idea that the data structure encodes the access pattern, not just the data.

**Lesson handle:** Model a simple app three ways — a user profile as a hash, a recent-activity feed as a list, and a leaderboard as a sorted set. Write a short justification for each choice, specifically naming what you would lose if you used a plain string or a different structure instead. The point is to internalize that picking the wrong structure isn't just aesthetically wrong; it forces you into multiple round-trips or client-side logic that Redis could have handled natively.

---

## Rung 3 — [Novice] Keys, TTL, and Expiration

**Cluster:** Key lifecycle and naming conventions (colon-delimited namespaces are a common idiom); setting time-to-live with EXPIRE, the EX/PX/EXAT options on SET, PERSIST to remove an expiry, and TTL/PTTL to inspect it; how expiration actually happens — lazy expiration on access plus a background sampling sweep, not a precise wall-clock timer; SCAN with a cursor for safe keyspace iteration vs. the danger of KEYS blocking the server in production; keyspace notifications as an awareness item for event-driven patterns.

**Lesson handle:** Build a session-token store where each session key auto-expires after a configured inactivity window, and refresh the TTL on every access using EXPIRE or GETEX. Then use SCAN to audit live sessions without blocking the server, and write down why KEYS is dangerous in production even though it works fine in a toy environment. The distinction is throughput: Redis is single-threaded and KEYS blocks every other command for its full duration.

---

## Rung 4 — [Novice] Caching Patterns and Stampede Control

**Cluster:** Cache-aside (lazy loading — read from cache, miss falls through to the store, result written back) vs. read-through and write-through (cache sits inline) vs. write-behind (async flush); cache invalidation strategies and why they are genuinely hard to get right; TTL as a coarse invalidation crutch and its staleness tradeoff; the thundering-herd / cache-stampede problem when a hot key expires and many concurrent requests all miss simultaneously; mitigations including per-key locking, request coalescing, early/probabilistic recomputation, and jittered TTLs; negative caching to prevent repeated expensive misses on keys that don't exist.

**Lesson handle:** Implement cache-aside in front of a deliberately slow data source (simulate with a sleep). Then deliberately trigger a stampede by expiring a hot key under concurrent load and measure how many backend calls fire. Add a mitigation — a short distributed lock or a jittered TTL — and measure again. The goal is to see the stampede in numbers, not just in theory, and to understand that TTL alone does not prevent it.

---

## Rung 5 — [Intermediate] Memory Management and Eviction Policies

**Cluster:** How Redis tracks and reports memory (INFO memory output: used_memory, used_memory_rss, mem_fragmentation_ratio); maxmemory and what happens when you hit it; the eviction policy families — noeviction (error on writes), allkeys-lru/lfu/random (evict any key), volatile-lru/lfu/random/ttl (evict only keys with a TTL set) — and how approximate LRU/LFU sampling works rather than maintaining a true LRU list; the OBJECT ENCODING command and the idea that small structures get compact internal representations (ziplist, listpack, intset) that Redis upgrades automatically as data grows; the fundamental distinction between a cache (evict freely to make room) and a primary data store (never silently drop data) and why the policy choice encodes architectural intent.

**Lesson handle:** Configure maxmemory on a test instance with an allkeys-lru policy, push it past the limit with a write loop, and observe evictions reported in INFO stats. Then switch to noeviction, repeat, and watch writes fail instead. Write a paragraph on why these opposite behaviors are both correct — just for opposite use cases — and which policy you would choose for a session cache vs. a canonical user-profile store.

---

## Rung 6 — [Intermediate] Persistence: RDB Snapshots and AOF Logs

**Cluster:** Why an in-memory store needs durability options at all; RDB point-in-time snapshots (fork + copy-on-write produces a compact binary file; fast to restore but any writes since the last snapshot are lost on crash); AOF append-only command logging with three fsync policies — always (safest, slowest), everysec (one second of potential loss, common default), no (OS decides, fastest but uncontrolled) — and AOF rewrite/compaction to keep the log from growing unboundedly; using both RDB and AOF together for the best of both; restart/restore semantics and which file takes precedence; the honest framing that Redis durability is real but weaker than the write-ahead log of a traditional RDBMS.

**Lesson handle:** Run an instance with RDB only (disable AOF), write data, kill it mid-flight with `kill -9`, and measure what was lost. Then enable AOF with `everysec`, repeat the experiment, and quantify the worst-case data-loss window in terms of time rather than commands. Document the throughput cost of `always` vs. `everysec` on a write-heavy workload. The goal is to make "durability tradeoff" concrete rather than abstract.

---

## Rung 7 — [Advanced] Atomicity: Transactions, Pipelining, and Lua Scripting

**Cluster:** Single-threaded command execution as the source of per-command atomicity — no two commands interleave; pipelining to batch multiple commands in one network round-trip (throughput gain, not an atomicity guarantee); MULTI/EXEC transactions — commands are queued and executed as a block, but there is no rollback on logic errors (only syntax errors abort the queue); optimistic locking with WATCH to detect concurrent modification before EXEC fires; Lua scripts via EVAL/EVALSHA and named Functions for atomic read-modify-write sequences across multiple keys; when a script is the right tool vs. a transaction; keeping scripts short because they block the event loop for their full duration.

**Lesson handle:** Implement "reserve one inventory unit if available" two ways: first as a WATCH/MULTI/EXEC retry loop, then as a Lua script. Run both under contention from multiple concurrent clients and compare retry rates, latency, and correctness. Then make a written argument for which you would ship in production and why — there is a defensible answer for each approach depending on contention level and acceptable complexity.

---

## Rung 8 — [Advanced] Messaging: Pub/Sub and Streams

**Cluster:** Pub/Sub fire-and-forget messaging — no persistence, no delivery guarantee, subscribers must be connected at the moment of publish; its narrow valid use cases (live dashboards, broadcast signals) vs. the many cases where it silently loses messages; Redis Streams as a persistent append-only log with monotonic IDs, range queries, and consumer groups (XADD, XREAD, XREADGROUP, XACK, XCLAIM); at-least-once delivery semantics, the pending-entries list (PEL) tracking unacknowledged messages, acknowledgement with XACK, and reclaiming stalled messages from a crashed consumer with XCLAIM or XAUTOCLAIM; capped/trimmed streams with MAXLEN to bound memory; where Redis Streams stops and a dedicated broker like Kafka or RabbitMQ begins (ordering guarantees across partitions, replay depth, ecosystem tooling).

**Lesson handle:** Build a work queue with a Stream and a consumer group. Have one consumer crash mid-processing without acknowledging, then use XPENDING and XCLAIM to observe the message stuck in the PEL and reclaim it to another consumer. Run the exact same scenario with Pub/Sub and observe that the message vanishes silently. The contrast makes the PEL's value visceral rather than theoretical.

---

## Rung 9 — [Expert] Scaling Out: Replication, Sentinel, and Cluster

**Cluster:** Primary/replica asynchronous replication and its use for read scaling and warm standby; failover and high availability with Redis Sentinel — a separate process that monitors primaries, detects failures, reaches quorum among Sentinel nodes, and promotes a replica; horizontal scaling with Redis Cluster — data split across hash slots (16,384 total), each key hashed to a slot, each node responsible for a slice; hash tags (curly-brace syntax) to co-locate related keys on the same slot for multi-key operations; MOVED and ASK redirects and why cluster-aware clients handle them transparently; resharding and live slot migration; failure modes of a distributed Redis setup (split-brain during partition, replica lag on failover, write loss in the failover window); HyperLogLog as a memory-efficient probabilistic cardinality structure worth knowing at this level.

**Lesson handle:** Stand up at least a primary/replica pair, write some data, then manually trigger a failover (or configure Sentinel to do it). Observe which writes — if any — were lost in the promotion window, and explain why asynchronous replication makes that loss possible. Then reason on paper about how Redis Cluster's hash slots would distribute a real keyspace from a known app, identify which existing multi-key commands would break across slots, and propose how to restructure keys using hash tags to fix the worst cases.

---

## Rung 10 — [Master] Consistency Tradeoffs and Architecting Redis-Backed Systems

**Cluster:** Redis's consistency model end-to-end: asynchronous replication means a write acknowledged by the primary can be lost if that primary fails before replicating; Redis is not a linearizable system of record by default and should not be treated as one for financial ledgers, uniqueness constraints, or audit logs where every write must survive; the WAIT command as a partial mitigation (block until N replicas confirm) and its limits under partition; distributed locking with Redis — the single-instance approach is straightforward but loses safety on failover, and quorum-based approaches (redlock-style) are more robust but have well-documented critics worth reading; idempotency on the client side and reconciliation against a durable store as the real safety net, not Redis itself; capacity planning anchors (keyspace size, peak ops/sec, memory headroom, eviction rate); observability signals (latency percentiles from LATENCY HISTORY, eviction counts, hit rate from INFO stats, slow log); composing everything into a defensible architecture decision: when Redis is the right tool and the explicit conditions under which you would route around it. Verify current Redis documentation for version-specific limits and configuration defaults before making production decisions.

**Lesson handle:** Write a one-page design review for a Redis-backed rate limiter or distributed lock. The review must name: the exact consistency guarantee Redis provides under a failover scenario for this use case; at least two concrete failure modes (with plausible triggers, not just "network partition"); the mitigation for each (idempotency key, fencing token, reconciliation job, or similar); and the explicit condition — stated as a business requirement — under which you would not use Redis for this component and would reach for a strongly consistent store instead. A good design review is one where a skeptical senior engineer cannot find an unacknowledged risk.
