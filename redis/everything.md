Redis. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/high-level-lesson.md)
5. [What Redis Is And The Key Value Core](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/lessons/L01-what-redis-is-and-the-key-value-core.md)
6. [The Core Data Structures](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/lessons/L02-the-core-data-structures.md)
7. [Keys Ttl And Expiration](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/lessons/L03-keys-ttl-and-expiration.md)
8. [Caching Patterns And Stampede Control](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/lessons/L04-caching-patterns-and-stampede-control.md)
9. [Memory Management And Eviction](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/lessons/L05-memory-management-and-eviction.md)
10. [Persistence Rdb And Aof](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/lessons/L06-persistence-rdb-and-aof.md)
11. [Atomicity Transactions And Lua](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/lessons/L07-atomicity-transactions-and-lua.md)
12. [Messaging Pubsub And Streams](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/lessons/L08-messaging-pubsub-and-streams.md)
13. [Replication Clustering And Scaling](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/lessons/L09-replication-clustering-and-scaling.md)
14. [Consistency Tradeoffs And System Design](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/lessons/L10-consistency-tradeoffs-and-system-design.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/redis/dictionary.md)


Part 1. Index.

Redis, In Memory Data Store.
From "I used GET/SET" to "I design Redis backed systems and know the failure modes."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what redis is and the key value core
L02: the core data structures
L03: keys ttl and expiration
L04: caching patterns and stampede control
L05: memory management and eviction
L06: persistence rdb and aof
L07: atomicity transactions and lua
L08: messaging pubsub and streams
L09: replication clustering and scaling
L10: consistency tradeoffs and system design


Part 2. Rubric.

Redis, In Memory Data Store: Self Assessment Rubric.

Redis rewards honest placement. The levels below map to genuine capability, not familiarity with vocabulary. Read each description and ask: "Can I actually do this, or do I just recognize the words?" Pick the highest level where you can answer yes without hesitation. Anything above that level is your study target.

One honest warning: Redis is deceptively approachable at the surface and genuinely tricky at depth. Most engineers overrate themselves by two to three levels because the commands are easy to memorize but the failure modes take real experience to internalize. Be skeptical of your own score until you have been burned by a cache stampede, a lost write on failover, or a KEYS call locking up production.
Accuracy note: Command names and behavioral descriptions below reflect stable, widely documented Redis behavior. Exact version numbers, memory limits, cluster node counts, and pricing change across releases, treat any specific figures as illustrative and verify against current official docs before relying on them.


Part 3. Concepts.

Redis, In Memory Data Store: The CONCEPTS Ladder.

Redis is a single threaded, in memory data structure server built around the idea that the fastest possible data access is no disk at all. It started as a simple key value store and grew into a surprisingly broad platform, caching layer, message broker, session store, leaderboard engine, and more, all from one design decision: keep everything in RAM and expose it through a clean, composable command set. This ladder takes you from first principles to the subtle consistency tradeoffs that govern whether Redis belongs in a given architecture.

Rung 1, Beginner What Redis Actually Is: The Key Value Core.

Cluster: Redis as an in memory, single threaded key value server; the request/response model over a persistent connection; keys as a flat global namespace; strings as the foundational value type; basic commands (SET, GET, DEL, EXISTS, INCR, APPEND); the redis cli REPL; why "in memory" is the whole point (latency vs. durability).

Lesson handle: Stand up a local Redis instance, connect with, and build a working page view counter using INCR with a naming convention like. Explain in plain English why this beats hitting a SQL database for every request, not because SQL is slow in general, but because a round trip to an in memory process with no query planner, no locking, and no disk path is structurally faster for this access pattern.

Rung 2, Beginner The Core Data Structures: Hashes, Lists, Sets, Sorted Sets.

Cluster: Hashes (field/value maps ideal for objects), lists (ordered sequences with push/pop from both ends), sets (unique members with membership testing and set algebra), sorted sets (members ranked by a floating point score); choosing the right structure for the shape of the data; per structure command families (HSET/HGETALL, LPUSH/RPOP/LRANGE, SADD/SISMEMBER/SINTER, ZADD/ZRANGE/ZRANK); the core idea that the data structure encodes the access pattern, not just the data.

Lesson handle: Model a simple app three ways, a user profile as a hash, a recent activity feed as a list, and a leaderboard as a sorted set. Write a short justification for each choice, specifically naming what you would lose if you used a plain string or a different structure instead. The point is to internalize that picking the wrong structure isn't just aesthetically wrong; it forces you into multiple round trips or client side logic that Redis could have handled natively.

Rung 3, Novice Keys, TTL, and Expiration.

Cluster: Key lifecycle and naming conventions (colon delimited namespaces are a common idiom); setting time to live with EXPIRE, the EX/PX/EXAT options on SET, PERSIST to remove an expiry, and TTL/PTTL to inspect it; how expiration actually happens, lazy expiration on access plus a background sampling sweep, not a precise wall clock timer; SCAN with a cursor for safe keyspace iteration vs. the danger of KEYS blocking the server in production; keyspace notifications as an awareness item for event driven patterns.

Lesson handle: Build a session token store where each session key auto expires after a configured inactivity window, and refresh the TTL on every access using EXPIRE or GETEX. Then use SCAN to audit live sessions without blocking the server, and write down why KEYS is dangerous in production even though it works fine in a toy environment. The distinction is throughput: Redis is single threaded and KEYS blocks every other command for its full duration.

Rung 4, Novice Caching Patterns and Stampede Control.

Cluster: Cache aside (lazy loading, read from cache, miss falls through to the store, result written back) vs. read through and write through (cache sits inline) vs. write behind (async flush); cache invalidation strategies and why they are genuinely hard to get right; TTL as a coarse invalidation crutch and its staleness tradeoff; the thundering herd / cache stampede problem when a hot key expires and many concurrent requests all miss simultaneously; mitigations including per key locking, request coalescing, early/probabilistic recomputation, and jittered TTLs; negative caching to prevent repeated expensive misses on keys that don't exist.

Lesson handle: Implement cache aside in front of a deliberately slow data source (simulate with a sleep). Then deliberately trigger a stampede by expiring a hot key under concurrent load and measure how many backend calls fire. Add a mitigation, a short distributed lock or a jittered TTL, and measure again. The goal is to see the stampede in numbers, not just in theory, and to understand that TTL alone does not prevent it.

Rung 5, Intermediate Memory Management and Eviction Policies.

Cluster: How Redis tracks and reports memory (INFO memory output: used memory, used memory rss, mem fragmentation ratio); maxmemory and what happens when you hit it; the eviction policy families, noeviction (error on writes), allkeys lru/lfu/random (evict any key), volatile lru/lfu/random/ttl (evict only keys with a TTL set), and how approximate LRU/LFU sampling works rather than maintaining a true LRU list; the OBJECT ENCODING command and the idea that small structures get compact internal representations (ziplist, listpack, intset) that Redis upgrades automatically as data grows; the fundamental distinction between a cache (evict freely to make room) and a primary data store (never silently drop data) and why the policy choice encodes architectural intent.

Lesson handle: Configure maxmemory on a test instance with an allkeys lru policy, push it past the limit with a write loop, and observe evictions reported in INFO stats. Then switch to noeviction, repeat, and watch writes fail instead. Write a paragraph on why these opposite behaviors are both correct, just for opposite use cases, and which policy you would choose for a session cache vs. a canonical user profile store.

Rung 6, Intermediate Persistence: RDB Snapshots and AOF Logs.

Cluster: Why an in memory store needs durability options at all; RDB point in time snapshots (fork + copy on write produces a compact binary file; fast to restore but any writes since the last snapshot are lost on crash); AOF append only command logging with three fsync policies, always (safest, slowest), everysec (one second of potential loss, common default), no (OS decides, fastest but uncontrolled), and AOF rewrite/compaction to keep the log from growing unboundedly; using both RDB and AOF together for the best of both; restart/restore semantics and which file takes precedence; the honest framing that Redis durability is real but weaker than the write ahead log of a traditional RDBMS.

Lesson handle: Run an instance with RDB only (disable AOF), write data, kill it mid flight with, and measure what was lost. Then enable AOF with everysec, repeat the experiment, and quantify the worst case data loss window in terms of time rather than commands. Document the throughput cost of always vs. everysec on a write heavy workload. The goal is to make "durability tradeoff" concrete rather than abstract.

Rung 7, Advanced Atomicity: Transactions, Pipelining, and Lua Scripting.

Cluster: Single threaded command execution as the source of per command atomicity, no two commands interleave; pipelining to batch multiple commands in one network round trip (throughput gain, not an atomicity guarantee); MULTI/EXEC transactions, commands are queued and executed as a block, but there is no rollback on logic errors (only syntax errors abort the queue); optimistic locking with WATCH to detect concurrent modification before EXEC fires; Lua scripts via EVAL/EVALSHA and named Functions for atomic read modify write sequences across multiple keys; when a script is the right tool vs. a transaction; keeping scripts short because they block the event loop for their full duration.

Lesson handle: Implement "reserve one inventory unit if available" two ways: first as a WATCH/MULTI/EXEC retry loop, then as a Lua script. Run both under contention from multiple concurrent clients and compare retry rates, latency, and correctness. Then make a written argument for which you would ship in production and why, there is a defensible answer for each approach depending on contention level and acceptable complexity.

Rung 8, Advanced Messaging: Pub/Sub and Streams.

Cluster: Pub/Sub fire and forget messaging, no persistence, no delivery guarantee, subscribers must be connected at the moment of publish; its narrow valid use cases (live dashboards, broadcast signals) vs. the many cases where it silently loses messages; Redis Streams as a persistent append only log with monotonic IDs, range queries, and consumer groups (XADD, XREAD, XREADGROUP, XACK, XCLAIM); at least once delivery semantics, the pending entries list (PEL) tracking unacknowledged messages, acknowledgement with XACK, and reclaiming stalled messages from a crashed consumer with XCLAIM or XAUTOCLAIM; capped/trimmed streams with MAXLEN to bound memory; where Redis Streams stops and a dedicated broker like Kafka or RabbitMQ begins (ordering guarantees across partitions, replay depth, ecosystem tooling).

Lesson handle: Build a work queue with a Stream and a consumer group. Have one consumer crash mid processing without acknowledging, then use XPENDING and XCLAIM to observe the message stuck in the PEL and reclaim it to another consumer. Run the exact same scenario with Pub/Sub and observe that the message vanishes silently. The contrast makes the PEL's value visceral rather than theoretical.

Rung 9, Expert Scaling Out: Replication, Sentinel, and Cluster.

Cluster: Primary/replica asynchronous replication and its use for read scaling and warm standby; failover and high availability with Redis Sentinel, a separate process that monitors primaries, detects failures, reaches quorum among Sentinel nodes, and promotes a replica; horizontal scaling with Redis Cluster, data split across hash slots (16,384 total), each key hashed to a slot, each node responsible for a slice; hash tags (curly brace syntax) to co locate related keys on the same slot for multi key operations; MOVED and ASK redirects and why cluster aware clients handle them transparently; resharding and live slot migration; failure modes of a distributed Redis setup (split brain during partition, replica lag on failover, write loss in the failover window); HyperLogLog as a memory efficient probabilistic cardinality structure worth knowing at this level.

Lesson handle: Stand up at least a primary/replica pair, write some data, then manually trigger a failover (or configure Sentinel to do it). Observe which writes, if any, were lost in the promotion window, and explain why asynchronous replication makes that loss possible. Then reason on paper about how Redis Cluster's hash slots would distribute a real keyspace from a known app, identify which existing multi key commands would break across slots, and propose how to restructure keys using hash tags to fix the worst cases.

Rung 10, Master Consistency Tradeoffs and Architecting Redis Backed Systems.

Cluster: Redis's consistency model end to end: asynchronous replication means a write acknowledged by the primary can be lost if that primary fails before replicating; Redis is not a linearizable system of record by default and should not be treated as one for financial ledgers, uniqueness constraints, or audit logs where every write must survive; the WAIT command as a partial mitigation (block until N replicas confirm) and its limits under partition; distributed locking with Redis, the single instance approach is straightforward but loses safety on failover, and quorum based approaches (redlock style) are more robust but have well documented critics worth reading; idempotency on the client side and reconciliation against a durable store as the real safety net, not Redis itself; capacity planning anchors (keyspace size, peak ops/sec, memory headroom, eviction rate); observability signals (latency percentiles from LATENCY HISTORY, eviction counts, hit rate from INFO stats, slow log); composing everything into a defensible architecture decision: when Redis is the right tool and the explicit conditions under which you would route around it. Verify current Redis documentation for version specific limits and configuration defaults before making production decisions.

Lesson handle: Write a one page design review for a Redis backed rate limiter or distributed lock. The review must name: the exact consistency guarantee Redis provides under a failover scenario for this use case; at least two concrete failure modes (with plausible triggers, not just "network partition"); the mitigation for each (idempotency key, fencing token, reconciliation job, or similar); and the explicit condition, stated as a business requirement, under which you would not use Redis for this component and would reach for a strongly consistent store instead. A good design review is one where a skeptical senior engineer cannot find an unacknowledged risk.


Part 4. High Level Lesson.

Redis: The In Memory Data Store, End to End.

Redis is a single threaded, in memory data structure server built on one design decision: keep everything in RAM and expose it through a clean, composable command set. That decision explains almost everything else, the speed, the simplicity of atomicity, the durability tradeoffs, and the failure modes you have to design around. Redis started as a key value store and grew into a genuine platform: cache, session store, message broker, leaderboard engine, distributed lock building block, and (at scale) a sharded cluster.

By the end of this lesson you will be able to: use Redis's core data types correctly for the access pattern you actually need; manage key lifecycle and avoid the classic KEYS in production disaster; build a cache that survives real traffic (including the thundering herd problem); reason about memory limits and eviction as an architectural declaration, not a tuning knob; make an informed durability tradeoff between RDB and AOF; compose multi step operations atomically with transactions and Lua; choose correctly between Pub/Sub and Streams for messaging; scale out with replication, Sentinel, and Cluster while understanding exactly what breaks; and, at the top, write a design review that states plainly what Redis guarantees under failure and when you should refuse to use it.

The ten levels build directly on each other: 1, 2 give you the storage vocabulary; 3, 4 add time and caching discipline; 5, 6 confront the two hard physical limits (memory, durability); 7, 8 add correctness tools for concurrency and messaging; 9, 10 zoom out to distributed operation and the honest architectural verdict.

How to use this lesson. Read it top to bottom once for the full arc, then treat it as a reference you can quiz yourself against out loud, each level ends with a "Prove it" hands on task you can actually narrate and reason through without a keyboard. Ask me to drill any level, quiz you Socratically, or go deeper into any pitfall.

The 10 Level Map.

Level 1, What Redis Actually Is: The Key Value Core.

Capability: Explain what makes Redis different from a disk backed database, open, and execute SET, GET, DEL, EXISTS, INCR, and APPEND. Understand that keys form a single flat namespace, values are typed, and the latency advantage comes directly from RAM, with the caveat that data is gone on crash unless persistence is configured.

Cluster of concepts: Redis as an in memory, single threaded key value server; the request/response model over a persistent connection; keys as a flat global namespace; strings as the foundational value type; basic commands; the redis cli REPL; why "in memory" is the whole point.

Teaching.

Think of Redis as a cloakroom attendant who keeps every coat on a shelf directly in arm's reach rather than in a back room or a filing cabinet. You hand over a "coat" (a value) with a label you invent (a key); the attendant finds and returns it in microseconds because there is no searching, no query planning, no disk seek. That is the entire architecture: Redis opens a TCP port (default 6379), clients speak a simple text wire protocol (RESP), and commands run against an in memory store.

Why in memory means fast, concretely. A modern SSD delivers random reads in tens to hundreds of microseconds; a spinning disk is worse by orders of magnitude; main memory delivers data in tens of nanoseconds. That is three to four orders of magnitude faster than disk at the extremes. Practically, a single Redis instance can serve hundreds of thousands of simple GETs per second without strain, while an equivalent disk backed random read workload would saturate I/O long before that. The cost is symmetric: RAM is expensive per gigabyte and volatile, the dataset vanishes on crash or restart unless you explicitly configure persistence (Level 6). Redis is not a replacement for your primary database; it is a fast layer in front of it.

The key namespace is flat. Every key is a binary safe string; there is no schema, no table, and no nesting. All keys share one namespace inside an instance (numbered logical databases 0, 15 exist via SELECT, but they're a soft convenience, not real isolation, and Redis Cluster doesn't support multiple databases at all). The colon delimited naming convention  is purely social, Redis never parses it. You adopt it for human and tooling readability, not because Redis gives it meaning; you cannot, for instance.

The string is the foundational type. Despite the name, a Redis "string" is an arbitrary blob of bytes, text, JSON, a serialized protobuf, or a raw integer. Redis is clever about representation: if a value looks like an integer, it's stored as an actual integer internally, which is exactly what makes INCR possible as a single atomic operation rather than a client side GET becomes parse becomes add becomes SET cycle (which would race under concurrency).

Single threaded execution is a feature, not a bottleneck. Commands run one at a time, serially, with no locks and no interleaving. is always safe under concurrent load for exactly this reason, you don't need a transaction just to increment a counter. Because each operation typically completes in microseconds, one thread comfortably handles very high throughput. The tradeoff, which recurs at every later level, is that one slow command (a full keyspace scan, a heavy Lua script) blocks every other client for its entire duration.

The request/response ("ping pong") model. By default each command is one network round trip: send, wait, reply, send next. This costs real latency at scale, which sets up pipelining in Level 7.

Prove it.

Stand up a local Redis, connect with, and build a working page view counter using INCR with a naming convention like. Explain in plain English why this structurally beats a SQL round trip for this access pattern, not because SQL is slow in general, but because an in memory process with no query planner and no locking is faster for this specific shape of work. Verify: check TYPE and on your counter key (it should show int), and articulate what happens to the counter if you restart Redis without persistence configured.

Level 2, The Core Data Structures: Hashes, Lists, Sets, Sorted Sets.

Capability: Choose the right core structure for a given data shape, Hash for a record with named fields, List for a feed/queue, Set for uniqueness and set algebra, Sorted Set for ranking, and write the corresponding command families fluently.

Cluster of concepts: Hashes (field/value maps), Lists (ordered push/pop from both ends), Sets (unique members, set algebra), Sorted Sets (members ranked by score); per structure command families; the principle that the data structure encodes the access pattern, not just the data shape.

Teaching.

Redis ships five value types beyond the plain string (this level covers four; Streams comes in Level 8). Each is not just a container, it is a set of operations Redis executes atomically in optimized server side code. Picking the wrong one doesn't just waste memory; it forces application side work Redis could have done in one command.

Hashes map string fields to string values under one key, a record, a JSON object, a row. The core commands are HSET/HGET/HMGET/HGETALL/HDEL/HINCRBY. The decisive advantage over storing a serialized JSON string: you can read or write a single field without touching the rest, is one round trip, versus GET deserialize modify reserialize SET for a plain string. HGET/HSET on a single field are O(1); HGETALL is O(n) in field count, fine for small objects. Internally, small hashes use a compact listpack encoding and are promoted to a full hash table once thresholds (/) are crossed, this matters for memory estimates, and once promoted, a structure does not downgrade even if you delete fields back below the threshold.

Lists are doubly linked lists of strings, ordered by insertion, the right station for queues, stacks, and "most recent N" feeds. LPUSH/RPUSH/LPOP/RPOP are O(1) because they only touch an end; LRANGE is O(s+n); LINDEX on an arbitrary middle index is O(n) because it must traverse. The classic capped feed idiom is LPUSH followed by on every write, keeping a feed permanently bounded at 100 entries. BLPOP/BRPOP give you blocking pop for simple producer/consumer patterns.

Sets are unordered collections of unique strings with O(1) membership testing (SISMEMBER) and set algebra (SINTER/SUNION/SDIFF). Redis enforces uniqueness for you, no application side dedup needed. Set algebra costs O(n no m) across set sizes, so prefer SINTERCARD with a LIMIT or SINTERSTORE for very large intersections. Like hashes, small sets use listpack encoding before promoting to a hash table.

Sorted sets (zsets) are the structure that makes new users say "oh, that's clever": a set of unique members, each carrying a floating point score, kept continuously sorted by score. ZADD/ZSCORE/ZRANK/ZRANGE/ZINCRBY are the core commands; ZADD, ZRANK, ZSCORE run in O(log n) and range queries in O(log n + k), Redis maintains the sort order for you rather than requiring an application side sort on every read. Internally this is a skip list plus a hash table: the hash table gives O(1) score lookup by member name, the skip list gives O(log n) ordered traversal. This is the natural structure for leaderboards, rate limiting windows (member = user, score = timestamp), priority queues, and time series indexes. Note: adding a member that already exists updates its score rather than creating a duplicate entry, if you need multiple events of the same "type," embed a unique suffix in the member string.

The decision procedure: name your access patterns before your data shape ("give me the top 10," "check if this user already did X," "get the last 50 events"), then match: named field record with per field updates becomes Hash; ordered sequence, push/pop ends becomes List; unique membership, set algebra becomes Set; ranking, range by score becomes Sorted Set; single scalar or blob becomes String. If you can't write the target command naturally in pseudocode before opening your editor, you likely have the wrong structure. Common anti patterns: storing a leaderboard in a Hash and sorting client side (O(n) per read, defeats the purpose); using a List with LINSERT to maintain sort order (O(n) per insert, use a Sorted Set, O(log n)); calling SMEMBERS/HGETALL on huge structures in production (blocks the single thread), use SSCAN/HSCAN/ZSCAN to page through instead.

Prove it.

Model a small app three ways: a user profile as a Hash, a recent activity feed as a List, a leaderboard as a Sorted Set. For each, write one sentence naming what you would lose if you used a plain string or the wrong structure instead, specifically the extra round trips or client side logic Redis would otherwise have handled natively.

Level 3, Keys, TTL, and Expiration.

Capability: Set a TTL at write time or after the fact, check remaining time, remove expiry, understand that expiration is lazy plus probabilistic rather than a precise timer, and use SCAN instead of KEYS for safe production iteration.

Cluster of concepts: Key lifecycle and naming conventions; TTL mechanics (EXPIRE, EX/PX/EXAT on SET, PERSIST, TTL/PTTL); how expiration actually fires (lazy on access plus background sampling, not a wall clock timer); SCAN with a cursor vs the danger of KEYS; keyspace notifications as an awareness item.

Teaching.

Setting and reading TTLs. You can attach an expiry at write time ( for 1800 seconds, or PX for milliseconds, EXAT/PXAT for absolute Unix timestamps), or after the fact with. reports remaining seconds, with two special values you must not conflate: means the key exists with no expiry set, means the key does not exist at all. Treating both as "not found" is a real bug, an admin session deliberately made permanent with PERSIST would be misreported as missing. PERSIST strips a TTL, making a key immortal again. Calling EXPIRE again on read implements sliding expiration, the session expires after a window of inactivity rather than a fixed time from creation.

How expiration actually fires, the part most people get wrong. Redis does not run a timer per key (that would be expensive at scale). It uses two complementary mechanisms. Lazy expiration: on any access (GET, HGET, EXISTS, anything), Redis checks whether the key's TTL has elapsed; if so, it deletes it right then and returns as if it never existed. Active expiration: a background job periodically samples a small random subset of keys with TTLs, deletes the expired ones, and, if the expired fraction in the sample is high, runs again immediately; otherwise it sleeps. The practical consequence: an expired key that nobody ever reads can sit in memory, consuming RAM, for an indeterminate time until either something touches it or the background sweep catches it. DBSIZE counts these lingering dead keys too, so it is not a reliable "live key" count. Do not write logic that assumes a key vanishes at the exact TTL instant.

KEYS vs SCAN. returns every matching key, but it is an O(N) full keyspace scan that runs to completion before Redis processes anything else, because Redis is single threaded. On a keyspace of millions of keys this can block the server for seconds, timing out every other client mid scan. This is not hypothetical; it's a real, common production outage. is the safe replacement: it returns a batch plus a cursor, and you repeat the call with the new cursor until it returns. COUNT is a hint about internal work per call, not a guarantee of result count. Because SCAN iterates a live, changing dictionary rather than a snapshot, it guarantees full coverage but can occasionally return a key more than once, dedupe before any write side operation driven by a scan. HSCAN/SSCAN/ZSCAN extend the same pattern to hash fields, set members, and sorted set members.

Keyspace notifications let a subscriber react to key expiry (and other key events) via Pub/Sub, enabled with. The subtlety: these fire on lazy expiration at access, not at the literal TTL deadline, so a notification's timing follows the same "not exactly on time" rule as expiration itself. Full treatment belongs with Pub/Sub (Level 8).

Naming conventions matter for multi service safety: without a consistent prefix scheme, two services can silently collide on the same key name and overwrite each other's data.

Prove it.

Build a session token store where each session key auto expires after a configured inactivity window, refreshing the TTL on every access via EXPIRE (or the newer atomic GETEX, which closes the tiny GET then EXPIRE race window). Use SCAN to audit live sessions without blocking the server, and write down precisely why KEYS is dangerous in production even though it "works fine" in a toy environment, the answer is about single threaded blocking duration under real key counts, not about correctness.

Level 4, Caching Patterns and Stampede Control.

Capability: Implement cache aside fluently, explain write through and write behind as alternatives, recognize cache invalidation as genuinely hard, and defend against the thundering herd/cache stampede failure mode with at least one concrete mitigation. Handle negative caching.

Cluster of concepts: Cache aside (lazy loading) vs read through vs write through vs write behind; cache invalidation strategies and why they're hard; TTL as a coarse invalidation crutch; the thundering herd/cache stampede problem; mitigations (per key locking, request coalescing, probabilistic early recomputation, jittered TTLs); negative caching.

Teaching.

Four caching strategies, differing in who owns synchronization. Cache aside (lazy loading) is the default: the application checks the cache, on a miss reads the database and writes the result into the cache with a TTL, and on writes it deletes (not updates) the cache key, deleting avoids a race where two concurrent writers interleave and leave a stale value pinned in place; the next reader simply repopulates from fresh database state. Read through shifts population responsibility into the cache layer itself, so application code is simpler but the cache needs to know how to talk to your database (common in managed caching products, less typical talking directly to Redis). Write through writes to cache and database synchronously on every write, never stale, but pays write latency twice and caches data that may never be read. Write behind writes to the cache only and flushes to the database asynchronously later, fast, but data is lost if Redis dies before the flush; this literally trades durability for throughput.

Cache invalidation is genuinely hard, not a cliché ("there are only two hard things in computer science: cache invalidation and naming things"). The core problem is keeping two independently failing systems consistent: you update the database, then try to delete the Redis key, and the delete can fail (network blip, Redis restart) leaving the cache stale for up to the TTL window. Three real strategies, each a different tradeoff: TTL as a safety net (even if explicit invalidation fails, staleness is bounded, the question is whether that bound is acceptable for this data); event driven invalidation (publish a change event, a consumer invalidates asynchronously, decouples the write path but adds latency and a new failure mode if the consumer falls behind); version tagging/cache busting ( becomes on update, elegant and race free, but requires TTL discipline on old versions). There is no perfect strategy; the job is choosing the tradeoff your application can tolerate. TTL alone is a crutch, not a mechanism, for correctness critical data (account balances, order status), explicit invalidation on write is required, with TTL only as backstop.

The thundering herd / cache stampede. When a hot key expires, every concurrent request for it misses simultaneously and every one queries the database at once, a spike proportional to your traffic, not your engineering. This is normal behavior for a popular key under load, not a pathological edge case; the more effective your cache normally is, the more abrupt the miss spike. Four mitigations you should know:
Per key locking (mutex). On a miss, atomically acquire a short lived lock  before querying the database; only the lock holder repopulates, everyone else waits and retries (ideally re checking the cache first, "double check locking", since someone may have warmed it while they waited). The lock's expiry is critical: without it, a crashed lock holder deadlocks the cache forever.
Jittered TTLs. Add a random offset to each TTL  so bulk populated keys don't all expire in the same instant. This solves synchronized stampedes across many keys, not a stampede on a single very hot key, both problems matter and need separate answers.
Probabilistic early recomputation (XFetch). Rather than waiting for expiry, recompute the value probabilistically as expiry approaches, weighted by how long the computation historically takes, the score function is, where delta is the last recompute duration. A busy key essentially never has all readers see it expire simultaneously; one request quietly shoulders the refresh before the old value is truly gone.
Request coalescing (singleflight). At the application layer, collapse multiple concurrent identical requests into one upstream call and share the result with all waiters, this is an application architecture pattern (Go's singleflight), not a Redis feature, but it collapses the fan out before it ever reaches Redis.

Negative caching protects against the miss case nobody thinks about: requests for keys that never existed. Cache the "not found" fact itself with a short TTL (a sentinel value like ), so repeated lookups of a nonexistent ID don't each hit the database, without this, an attacker or a bug generating many bogus IDs is effectively a denial of service on your backend.

Prove it.

Implement cache aside in front of a deliberately slow data source (simulate with a sleep). Deliberately trigger a stampede by expiring a hot key under concurrent load and count how many backend calls fire, you should see calls roughly equal to concurrent request count. Add a per key lock or jittered TTL, measure again, and confirm the mitigated version drops to (ideally) exactly one backend call regardless of concurrency. The point is to see the stampede in numbers, not just believe it in theory.

Level 5, Memory Management and Eviction Policies.

Capability: Read and distinguish used memory from used memory rss; configure maxmemory and choose an eviction policy deliberately, understanding that the choice is a correctness declaration, not a performance dial.

Cluster of concepts: How Redis tracks and reports memory; maxmemory and what happens at the limit; the eight policy eviction matrix (noeviction, crossed with lru/lfu/random/ttl); approximate LRU/LFU sampling; internal compact encodings (listpack/intset) and their promotion thresholds; the cache vs primary store distinction the policy encodes.

Teaching.

Reading memory. gives you layered numbers: used memory (bytes the Redis allocator has assigned to your data and structures), used memory rss (actual physical memory the OS has given the process), and mem fragmentation ratio (rss/used, well above 1.0, commonly cited around 1.5+, means the OS is holding much more physical RAM than your data logically needs, typically from heavy write then delete cycles; below 1.0 means Redis is spilling into swap, which is a red flag). Use RSS, not used memory, for capacity planning, it's the conservative, real number.

The maxmemory boundary is soft, not a hard cliff. When maxmemory is set and a write pushes usage at or above the limit, Redis first runs the eviction cycle to try to free space, then retries the write; only if it genuinely cannot free enough does it return an error. If maxmemory is unset (0), Redis grows unbounded until the OS OOM killer intervenes and takes the whole dataset with it, always set maxmemory explicitly in production, with headroom for the OS.

The eviction policy matrix has two independent axes. Eligibility: (any key is a candidate), (only keys with a TTL are candidates, keys without one are protected), noeviction (nothing is ever evicted; writes error instead). Selection within the eligible pool: lru (evict least recently accessed), lfu (evict least frequently accessed), random, ttl (evict soonest to expire, only meaningful for ). A well known trap: choosing a policy on a dataset where TTLs are inconsistently applied means the eligible pool can be empty, and Redis silently behaves exactly like noeviction, returning OOM errors, even though you configured an eviction policy.

Approximate, not exact, LRU/LFU. True LRU would require tracking exact access time for every key and maintaining a sorted structure over the whole keyspace, too expensive at scale. Redis instead samples a small random pool (, default 5) and evicts the least recently used among just that sample. A sample of 5 is surprisingly effective in practice; raising it to 10 gets closer to true LRU at more CPU cost per eviction, and gains beyond 10 are marginal. LFU works differently: each key carries an approximate 8 bit logarithmic access frequency counter that also decays over time, so a key hammered a million times last month but untouched since doesn't permanently block eviction of keys that are hot right now. Rule of thumb: LRU suits temporal access patterns (recent = relevant); LFU suits a persistently hot minority of keys regardless of recency (a catalog homepage, a popular profile).

Compact internal encodings. Small hashes, sets, sorted sets, and short lists use a compact listpack (formerly ziplist) encoding, a flat byte array rather than a full hash table or skip list, cutting per element memory overhead by an order of magnitude. reveals the current representation (listpack, hashtable, skiplist, embstr, raw, int). Crossing configured thresholds (, etc.) triggers an upgrade to the full encoding, and critically, the structure does not downgrade even if you delete elements back below the threshold. A seemingly innocuous schema change (one more field per object) can silently double your memory footprint overnight by pushing every instance across the threshold.

The intent declaration principle, this is the core insight of the level. Every policy choice states an architectural fact about the data: noeviction says "this is a primary store; never silently lose a write; error immediately so we can alert and scale." / says "this is a pure cache; everything is reconstructable; evicting anything under pressure is fine." says "this instance mixes cache data (TTL'd) with permanent data (no TTL); protect the permanent stuff." Many distributions default to noeviction, which is the safest default (never silently loses data) but means a cache that fills up starts returning errors to clients, often a worse outcome in practice than quietly evicting some old entries. Mixing a cache workload and a primary store workload on the same instance under one policy is a common, dangerous mistake: on a mixed instance can evict a canonical user profile simply because it happened to be least recently touched.

Prove it.

Configure maxmemory on a test instance with, push it past the limit with a write loop, and observe evicted keys climbing in. Then switch to noeviction, repeat, and watch writes fail with an explicit OOM error instead of silent eviction. Write a paragraph on why these opposite behaviors are both correct for their respective use cases, a session cache should evict freely; a canonical payment pending store should error loudly rather than lose a record.

Level 6, Persistence: RDB Snapshots and AOF Logs.

Capability: Explain RDB snapshots (fork + copy on write, compact, lossy since the last snapshot) and AOF logging (per write append, configurable fsync, periodic rewrite); run both together and understand restart precedence; honestly frame Redis durability as real but weaker than a WAL backed relational database.

Cluster of concepts: Why an in memory store needs durability options; RDB point in time snapshots; AOF append only logging with three fsync policies (always/everysec/no) and rewrite/compaction; using both together; restart/restore semantics; the honest comparison to traditional RDBMS durability.

Teaching.

The sharpest framing: RDB is a photograph, periodically, someone photographs every shelf; if the room burns down, you restore from the last photo, and everything after the shutter click is gone. AOF is a running journal, every mutating command is written to the end of a logbook; restoring means replaying every page from the start, which can be nearly current but is verbose and slower to replay. Neither is a WAL backed relational database: PostgreSQL flushes its write ahead log before acknowledging a commit; Redis, in its default and most common configurations, acknowledges the write to the client before fsync completes. That gap between acknowledgement and guaranteed durability is exactly the window a crash can exploit, and its width is a direct function of which persistence mode you chose.

RDB mechanics. BGSAVE forks a child process that is an exact memory copy of the parent; the child writes the snapshot while the parent keeps serving. Copy on write makes this safe: the OS marks pages as shared between parent and child, and only copies a page when the parent writes to it, so the child's view stays frozen at fork time. This has two real costs: memory spikes (in the worst case, a very write heavy workload during snapshotting can nearly double the physical memory footprint, and if the OS runs low the OOM killer can take the whole process, losing everything), and fork latency (the fork call itself costs time proportional to virtual memory size, visible as latest fork usec in, and on large instances can pause the parent for tens to hundreds of milliseconds). save directives in config ( etc.) stack as OR conditions, Redis saves whenever any threshold fires; on a write heavy system, the shortest window rule usually governs, and your data loss window is bounded by the interval to the next triggered snapshot. SAVE (no BG ) is synchronous and blocking, never use it in production; only BGSAVE or the automatic save directives.

AOF mechanics. Every write command is appended in RESP text format; restart replays the file from the start. The governing knob is appendfsync: always fsyncs after every command (near zero loss, but throughput collapses, a spinning disk might manage only a few hundred fsyncs/sec, so a 10,000 req/s workload can fall to hundreds of req/s); everysec fsyncs once per second in the background (worst case 1 second of writes lost, the pragmatic default for the large majority of use cases: caches, sessions, leaderboards, rate limiters); no lets the OS decide when to flush (fastest, but can lose whatever sits in the OS page cache, often tens of seconds). AOF grows unboundedly unless rewritten, AOF rewrite/compaction (BGREWRITEAOF, or automatic via /) forks a child that walks the in memory dataset and writes a minimal equivalent log, replacing the old file atomically once done. This carries the same fork/CoW cost as RDB, and Redis will queue rather than run a simultaneous RDB save and AOF rewrite, but you still need headroom for whichever one runs.

Using both. On restart, if AOF is enabled and its file exists, Redis loads from AOF (it's more current); RDB serves as a compact backup if the AOF is corrupted. This RDB+AOF combination, commonly save directives plus with, is the standard production shape: bounded loss window ( 1 second), a compact recovery/backup artifact, and reasonably fast restarts if the AOF is kept lean via rewrite. The hybrid format embeds an RDB snapshot at the head of the AOF followed by only the incremental log since the last rewrite, speeding both rewrite and replay.

The honest limit. Even is not equivalent to a synchronous WAL backed RDBMS commit in every respect, and it costs enormously in throughput to approach that guarantee. The practical takeaway carried forward to Level 10: Redis durability is real and configurable, but it is not the right place to store data you cannot afford to lose even one second of, without a reconciliation layer elsewhere.

Prove it.

Run an instance with RDB only (disable AOF), write data, kill it with mid flight, and measure exactly what was lost relative to the last snapshot. Then enable AOF with everysec, repeat, and quantify the worst case loss window in time rather than command count. Benchmark always vs everysec throughput on a write heavy loop to make the tradeoff concrete rather than abstract.

Level 7, Atomicity: Transactions, Pipelining, and Lua Scripting.

Capability: Use single threaded execution as a building block for per command atomicity; use pipelining for throughput (not correctness); use MULTI/EXEC and WATCH correctly, knowing their limits; reach for Lua/Functions for true atomic multi key read modify write; keep scripts fast because they block the whole server.

Cluster of concepts: Single threaded execution as the source of per command atomicity; pipelining as a throughput tool, not an atomicity guarantee; MULTI/EXEC (queued, no rollback on logic errors, only on syntax errors); WATCH for optimistic locking; Lua via EVAL/EVALSHA and Functions for atomic multi key logic; the tradeoff of keeping scripts short.

Teaching.

Because Redis runs one command at a time with no interleaving, GET and INCR are each atomic by construction, nobody can observe them half done. But GET followed by SET is two separate events in the loop, and any other client's command can land between them. Every tool in this level is a different answer to that gap, and confusing them, especially mistaking pipelining for atomicity, is one of the most common production Redis bugs.

Pipelining is purely a transport optimization. It batches multiple commands into one network write and reads all responses back together, saving repeated round trip latency (which matters a lot across a data center or cloud region, less on loopback). The commands still execute one at a time on the server, interleaved with anyone else's commands that arrive in the same window, pipelining shrinks the race window, it does not close it. Use it for batches of independent commands; never rely on it to enforce ordering between logically related commands.

MULTI/EXEC is a real transaction block, with two sharp limits. MULTI opens a block; every subsequent command is queued (server replies QUEUED), not executed; EXEC runs the whole queue atomically, no other client's commands can land in the middle. But: it does not roll back on runtime errors. If a DECR in the block succeeds and a subsequent LPUSH fails (wrong type), the DECR is already committed, only queue time syntax errors abort the whole block; runtime errors just fail that one command while the rest proceed. And it cannot branch on a result it hasn't seen, all commands are queued blind, so "if DECR goes negative, skip the LPUSH" is not expressible with MULTI/EXEC alone.

WATCH turns MULTI/EXEC into a check and set (CAS) pattern. marks a key for optimistic locking; if it changes before your EXEC, the whole transaction aborts and EXEC returns nil, telling you to retry the loop from WATCH. This assumes conflicts are rare and detects/retries when they aren't. Under low contention it's cheap and clean; under high contention (many clients fighting over one hot inventory item), you get a retry storm, everyone aborts, everyone retries immediately, contention feeds itself. DISCARD cancels an open transaction and clears any watches; always call it (or UNWATCH) on abort paths, since a stale watch on a pooled connection silently corrupts the next user of that connection. Also note: WATCH is connection scoped, the sequence WATCH becomes GET becomes MULTI/EXEC must run on the same connection, not different ones handed out by a pool.

Lua scripting is the tool for true atomic multi key logic with branching. EVAL runs a Lua script inside Redis; while it executes, the event loop processes nothing else, so the script sees a fully consistent snapshot and its writes are immediately visible afterward. Unlike MULTI/EXEC, a script can read a value and branch on it  before deciding what to write, genuine conditional atomicity across multiple keys. The unavoidable cost: a script that takes 10ms delays every other client by 10ms, this is a global pause, not a lock, so scripts must be fast (single digit milliseconds as a rule of thumb) and must never loop over unbounded data. compiles a script once, returning a SHA1 digest; EVALSHA then runs it by digest, avoiding repeated parse/compile cost, but Redis clears the script cache on restart or, so production code must catch the NOSCRIPT error and fall back to EVAL (which also reloads the cache). Under the WATCH/MULTI/EXEC approach, high contention on a hot key produces a thundering retry storm; under Lua, the first caller simply wins and everyone else gets an immediate, correct answer with zero retries, this is the concrete argument for choosing Lua under real contention.

KEYS vs ARGV matters beyond style. Always put key names in and everything else in, even outside cluster mode, in Redis Cluster, the KEYS list determines which hash slot the script must run on, and all KEYS must map to the same slot (use hash tags to force co location, previewed here and detailed in Level 9). Putting actual key names in ARGV breaks cluster routing. Redis Functions are the modern, named/library organized successor to raw EVAL, same Lua execution model underneath, cleaner operational story for deployment and persistence of the script itself.

Prove it.

Implement "reserve one inventory unit if available" two ways: first as a WATCH/MULTI/EXEC retry loop, then as a Lua script. Run both under contention from multiple concurrent clients and compare retry rates and correctness. Make a written argument for which you'd ship in production and why, there's a defensible answer for each, depending on contention level and how much complexity you're willing to carry.

Level 8, Messaging: Pub/Sub and Streams.

Capability: Know Pub/Sub's hard constraints (no persistence, no delivery guarantee, subscriber must be connected at publish time) and choose it only where message loss is genuinely tolerable. Use Streams with consumer groups for at least once delivery, handle the pending entries list, and know where Streams stop and a dedicated broker begins.

Cluster of concepts: Pub/Sub fire and forget messaging and its narrow valid use cases; Redis Streams as a persistent append only log with monotonic IDs, range queries, and consumer groups; at least once delivery, the PEL, XACK, XCLAIM/XAUTOCLAIM; capped/trimmed streams with MAXLEN; where Streams stop and Kafka/RabbitMQ begin.

Teaching.

The sharpest framing: Pub/Sub is a PA system; the receptionist announces something over the microphone and anyone currently listening hears it, step out for coffee and you missed it forever, with no record it ever happened. Streams are a message book on the front desk: every entry gets a timestamp and a sequence number, any department can read from wherever it left off, and if someone marks an entry "handled" and then quits before actually handling it, a supervisor can see the orphaned entry and reassign it.

Pub/Sub mechanics and its ceiling. looks up every socket currently subscribed via SUBSCRIBE/PSUBSCRIBE and writes to each synchronously, in one pass, there is no queue, no buffer, no log anywhere. If a write to a subscriber's socket fails (slow, disconnected, crashed), Redis does not retry; the message existed only in the instant of publication. Pub/Sub is a broadcast primitive, not a message queue. It is appropriate exactly where the value of a message degrades to zero almost immediately and a missed delivery to a crashed receiver is meaningless because there's nothing to recover: live dashboard refreshes, chat broadcasts where an offline user simply missed it, cache invalidation signals (worst case is a stale read, not a lost job), or "reload your config" hints where every receiver is expected to be alive. A Pub/Sub connection is also stateful, once subscribed, it can only issue subscribe/unsubscribe/ping commands, which is why most client libraries dedicate a separate connection to it.

Streams fix everything Pub/Sub deliberately left out. A Stream lives at a key like any other structure; it's an append only log where each entry gets a monotonically increasing ID (, or to auto generate) plus field value payload. durably appends (subject to Level 6 persistence settings), it survives restarts, can be read repeatedly by any number of consumers, and sits until explicitly trimmed. XREAD reads from a given ID forward and can block for new entries, which is already an improvement over Pub/Sub since a reconnecting consumer can resume from a known position, but it still doesn't handle load sharing across workers or a worker that died mid job.

Consumer groups turn a Stream into a real work queue. creates a named group starting from the latest entry. Workers read with, where means "give me entries nobody in this group has seen yet." Every delivered entry is recorded in the group's Pending Entries List (PEL), per consumer, which entries were delivered but not yet acknowledged. removes an entry from the PEL once processing succeeds. If a worker crashes after delivery but before acknowledging, the entry simply stays in the PEL, it is not lost and not automatically redelivered; it waits. inspects the PEL: entry IDs, owning consumer, idle time, and delivery count (a count above 1 signals a previous claim/retry). transfers a stalled entry to a new consumer, but only if it has been idle at least the given milliseconds, this minimum idle guard prevents a merely slow but alive worker from having its in flight work stolen. XAUTOCLAIM does the XPENDING then XCLAIM sweep in one command, ideal for a periodic supervisor loop. This is precisely at least once delivery: a message is guaranteed delivered one or more times, never zero, and the "or more" case (redelivery after a crash) means consumers must be idempotent, safe to process the same entry twice.

The poison pill problem. Without a guard, a message that reliably crashes every worker that touches it (a malformed payload, a permanently down dependency) gets reclaimed and redelivered forever, killing one worker after another. You must check delivery count yourself and route anything above a retry threshold to a dead letter stream, then XACK it out of the main PEL.

Trimming. Streams grow forever unless capped: MAXLEN on XADD (or standalone XTRIM) bounds entry count, with enabling cheap approximate trimming versus exact. MINID trims by timestamp floor instead. The trap: trimming past entries still sitting unacknowledged in some consumer group's PEL leaves zombie PEL references pointing at IDs that no longer exist, XCLAIM on a vanished ID is a silent no op and the work is simply gone. Trim only past the minimum acknowledged offset across all consumer groups.

Where Streams end and a dedicated broker begins. Streams are genuinely sufficient for moderate throughput, single datacenter work queues where you want durability without standing up another service. They are not a Kafka/Pulsar replacement when you need cross datacenter replication, very high throughput with back pressure guarantees, retention measured in days or weeks, exactly once semantics with transactional producers, or rich consumer group semantics across hundreds of consumers. Decide honestly up front, retrofitting a broker later is expensive.

Prove it.

Build a work queue with a Stream and a consumer group. Have one consumer crash mid processing without acknowledging, then use XPENDING and XCLAIM to observe the message stuck in the PEL and reclaim it to another consumer. Run the identical scenario with Pub/Sub instead and watch the message vanish silently with zero trace. The contrast between "stuck and recoverable" and "gone without a record" is the whole lesson made visceral.

Level 9, Scaling Out: Replication, Sentinel, and Cluster.

Capability: Configure primary/replica replication and understand its asynchronous nature; stand up Sentinel for automatic failover and know the failure window; understand Redis Cluster's hash slot sharding, hash tags, MOVED/ASK redirects, and resharding; know HyperLogLog for memory bounded cardinality estimation.

Cluster of concepts: Primary/replica async replication for read scaling and warm standby; Sentinel driven failover (monitoring, quorum, promotion); Redis Cluster hash slots (16,384 total), hash tags, MOVED/ASK redirects, resharding; failure modes (split brain, replica lag, write loss in the failover window); HyperLogLog.

Teaching.

The governing analogy: one head chef (primary) owns every ticket; sous chefs (replicas) shadow every move but the head chef is always a few seconds ahead of what they've heard, that lag is asynchronous replication, the central tension of this level. When the kitchen outgrows one room, you split the menu across three kitchens (Cluster), but an order touching two kitchens at once can't execute atomically across them, which is the second central tension.

Replication mechanics. triggers a two phase handshake: FULLRESYNC (the primary forks, writes an RDB snapshot in the background, streams it to the replica, buffering new writes in a replication backlog ring buffer meanwhile) followed by PSYNC (once loaded, the replica reports its offset and receives a continuous command stream going forward; a brief disconnect can resume from the backlog rather than triggering another full resync, as long as the gap didn't exceed the backlog window). Replication is asynchronous by default: the primary acknowledges a write to the client before any replica confirms receipt. blocks until N replicas have caught up to the current offset, but this is a synchronization fence, not a commit guarantee, because a replica can still fail after acknowledging. Replicas can serve reads directly for workloads that tolerate staleness (caches, analytics, leaderboard views), but never for anything needing read your own writes consistency, since the write went to the primary and the replica may not have applied it yet. Observable lag: compare master repl offset on the primary against slave repl offset on the replica via.

Sentinel automates failover. A trio (odd number, three is canonical) of separate Sentinel processes ping the primary on an interval; if one stops getting responses it marks the primary subjectively down (SDOWN); once a quorum of Sentinels independently agree, it becomes objectively down (ODOWN), triggering failover. A leader Sentinel picks the replica with the smallest lag, sends it to promote it, reconfigures the remaining replicas, and publishes the new address on a Sentinel Pub/Sub channel for Sentinel aware clients to pick up. The failover window, from primary going silent to a new primary accepting writes, is typically tens of seconds under default configuration, and during it no writes succeed at all; any writes the dead primary had accepted but not yet replicated to the chosen replica are permanently lost. This is the concrete mechanism behind the abstract "asynchronous replication can lose writes" warning that recurs through the whole curriculum. Split brain: if a partition isolates the primary from Sentinels but it can still serve some clients, it keeps accepting writes that will be discarded when the partition heals and it's demoted; / mitigate by refusing writes on the primary if too few replicas are caught up, trading availability for safety.

Redis Cluster shards the keyspace natively. The keyspace is divided into 16,384 hash slots; every key maps to exactly one via, and each primary node owns a subset ( tells you which). When a client hits the wrong node it gets a redirect (permanent, the client should update its cached slot map); during live slot migration it instead gets ASK (temporary, the client must send ASKING to the target before retrying). The hard wall: any command touching keys in different slots is refused outright, MSET, SUNIONSTORE, Lua scripts, and MULTI/EXEC transactions are all constrained to a single slot, because there's no cross node atomic coordination in Cluster mode. Hash tags are the escape hatch: a substring in a key forces slot computation to use only the braced portion, so and land on the same slot deliberately. Use them surgically, a global tag like on every key defeats sharding entirely by cramming everything onto one node. Resharding moves slots (and their keys) live between nodes via MIGRATE, with ASK redirects keeping clients functional mid migration. If an entire primary fails with no surviving replica for its slot range, that slot range goes dark, the directive (default yes) means the whole cluster then refuses commands unless you've deliberately set it to no and accepted a partial availability tradeoff. Every production shard needs at least one replica; skipping this to save cost is a real, common mistake.

HyperLogLog (HLL) is worth knowing at this scale: a probabilistic structure estimating set cardinality in a small, fixed memory footprint (well under the size a real Set would need) with a small, bounded error, PFADD/PFCOUNT/PFMERGE. It answers "how many distinct items" cheaply but cannot answer "is X in here", that's a fundamentally different question requiring a real Set or a Bloom filter. In a Cluster, per shard HLLs can be merged with PFMERGE (server side if hash tagged onto the same slot, or client side for periodic rollups).

Prove it.

Stand up at least a primary/replica pair, write data, then manually trigger failover (or configure Sentinel to do it) and observe which writes, if any, were lost in the promotion window; explain why asynchronous replication makes that loss structurally possible. Separately, reason on paper about how Cluster's hash slots would distribute a real keyspace from a known app, identify which existing multi key commands would break across slots, and propose hash tag restructuring for the worst cases.

Level 10, Consistency Tradeoffs and Architecting Redis Backed Systems.

Capability: Reason end to end about Redis's consistency model; explain that an acknowledged write can be lost on failover; engage honestly with distributed locking's known failure modes; treat idempotency and reconciliation as the real safety net; capacity plan and observe with the right signals; walk into a system design conversation and state clearly when Redis is the right tool and when it is not.

Cluster of concepts: The end to end consistency model (asynchronous replication means an acknowledged write can be lost); Redis is not linearizable by default and should not anchor financial ledgers, uniqueness constraints, or audit logs; WAIT as partial mitigation with real limits; distributed locking (single instance vs Redlock style quorum, and its published critiques); idempotency and reconciliation as the actual safety net; capacity planning anchors; observability signals; composing a defensible architecture decision.

Teaching.

The governing image: a whiteboard everyone in the room can read and write to instantly, precisely because it lives in the room rather than a vault, and after a fire drill, the last thirty seconds of notes are gone because someone was still writing when the alarm went off. That is Redis under failover, exactly. The primary said "done" before the replica confirmed receipt. If the primary dies right then and the replica gets promoted, the write is simply gone, no error was ever returned, and your application believes it succeeded. This is not a bug; it is a deliberate design choice trading durability guarantees for availability and throughput, and the mismatch between "I stored it, it's safe" (developer expectation) and "I stored it in RAM and will try to propagate it" (actual promise) is the root of nearly every dangerous Redis architecture decision.

Linearizability is not the default, and here's precisely why. A linearizable system guarantees every operation appears to take effect atomically at one point in time, with every subsequent read anywhere seeing it. Redis fails this on three counts: replication is asynchronous, so a post write read from a replica can be stale; failover can roll back an already acknowledged write; and Cluster refuses atomic operations across slot boundaries. If your use case needs true linearizability, a bank balance, a truly never repeating unique ID, a one time coupon claim, Redis alone, without a reconciliation layer, is not sufficient.

WAIT is risk reduction, not a guarantee. blocks until N replicas acknowledge prior writes, it looks like a durability knob, but it is a best effort synchronization point, not a transactional commit. It doesn't prevent split brain, doesn't make replication synchronous at the protocol level, and if the primary crashes between the write landing and WAIT returning, the guarantee simply evaporates. Treat it as reducing the probability of loss, never as eliminating it.

Distributed locking, argued honestly. The naive single instance lock  has two distinct, real failure modes. The fencing problem: a client acquires a lock with a 5 second TTL, then a GC pause stalls it for 6 seconds, the lock expires, another client acquires it, and the first client resumes unaware it no longer holds the lock, now racing the second holder. This is a fundamental leased lock problem, not specific to Redis. The failover problem: a client acquires the lock on the primary; the primary crashes before replicating that acquisition; the promoted replica has no record of the lock; a second client acquires the "same" lock. Redlock (proposed by the Redis author) tries to fix the failover problem by requiring a majority quorum across N independent Redis instances. Critics, most notably Martin Kleppmann, argue Redlock still doesn't solve the fencing problem, because there's no monotonically increasing token a downstream system can use to reject a stale holder's late writes. The practical verdict: for locks guarding correctness critical, non idempotent operations against external systems, Redis alone is not sufficient, a fencing token from a genuinely strongly consistent store (ZooKeeper, etcd, a database sequence) is the principled answer. Redis based locks remain appropriate for soft mutual exclusion: avoiding redundant work, throttling background jobs, coordinating non critical sections where occasional duplicate execution is tolerable.

What Redis is genuinely excellent at: single instance atomicity. Because it's single threaded, a Lua script or a MULTI/EXEC block executes without interleaving, INCR, GETSET are all atomic by construction, and this is the real foundation of correct rate limiters, dedup windows, and leaderboards. The limit is that none of this survives instance failure without the replication and persistence caveats from Levels 6 and 9.

Real safety nets live outside Redis. Idempotency keys in the durable system of record (even if Redis loses the write, a uniqueness constraint in the database catches a retried duplicate). Reconciliation jobs (a periodic sweep comparing Redis state to the database, bounding, not eliminating, the inconsistency window). Fencing tokens (for locking, the protected resource itself rejects stale token writes). Idempotent consumers (for Streams/Pub/Sub, reprocessing a message must be safe). Redis is the fast lane; correctness lives in the slow lane behind it.

Capacity planning has three axes. Memory: your data plus per key overhead plus per client output buffers; watch used memory and, more conservatively, used memory rss, and treat a mem fragmentation ratio above roughly 1.5 as a real capacity problem, not noise. CPU: single threaded command execution means saturation shows up as rising latency, not a throughput cliff, watch and remember one slow Lua script or a large O(N) command stalls every other client for its duration. Network: at high throughput the bottleneck is often the NIC or connection overhead, pipelining amortizes round trips, connection pooling avoids a thundering herd of new connections.

The three numbers an architect must always be able to answer. Hit rate, a drop is the first sign of a TTL, keyspace size, or cold start problem. Eviction rate (evicted keys), expected and fine on a cache, a misconfiguration alarm on anything meant to be a primary store. Replication lag (master repl offset minus slave repl offset), your direct proxy for the failover data loss window; if it's consistently nonzero and growing, something (a slow replica, a partition, a primary outpacing its replica) is actively wrong right now.

The design review procedure this level trains you to run: (1) name the exact consistency requirement as "this system is broken if "; (2) trace the failure path, what happens if the primary dies right after an acknowledged write, does the replica have it, what does your app do when it doesn't; (3) name a mitigation for each failure found (idempotency key, reconciliation job, fencing token, idempotent consumer); (4) state the residual risk explicitly and honestly, in business terms; (5) state the conditions under which you would not use Redis for this role at all, this is the discipline that separates an architect from someone defaulting to the tool they already know.

Prove it.

Write a one page design review for a Redis backed rate limiter or distributed lock. It must name: the exact consistency guarantee Redis provides under a failover scenario for this specific use case; at least two concrete failure modes with plausible triggers (not just "network partition"); the mitigation for each (idempotency key, fencing token, reconciliation job, or similar); and the explicit business stated condition under which you would refuse to use Redis for this component and reach for a strongly consistent store instead. A good design review is one where a skeptical senior engineer cannot find an unacknowledged risk.

Glossary.

Append Only File (AOF), Durability mechanism logging every write command to disk as it executes, replayable to reconstruct state after restart. Trades disk I/O for finer grained durability than RDB; can run alongside it.

At Least Once Delivery, A message is delivered one or more times, never zero. Redis Streams with consumer groups provide this; consumers must be idempotent.

Atomicity, An operation or group of operations fully completes or has no visible effect. Individual Redis commands are atomic by design; groups need MULTI/EXEC or Lua.

bgsave, Triggers a background RDB snapshot via fork + copy on write; the parent keeps serving while the child writes.

Bitmap, A String backed type for compact bit level boolean tracking (SETBIT/GETBIT/BITCOUNT).

Blocking Command, A variant (e.g., BLPOP) that waits for data or a timeout rather than returning immediately.

Cache Aside (Lazy Loading), Application checks cache first; on miss, reads the store and populates the cache. Only requested data ever gets cached.

Cache Hit Rate, Fraction of lookups served from cache rather than the backing store; the primary health signal for a cache.

Cache Invalidation, Removing or updating a cache entry when underlying data changes. Genuinely hard because two independently failing systems must stay consistent.

Cache Stampede, See Thundering Herd.

Consumer Group, A Streams construct letting multiple consumers share message processing; each message goes to exactly one consumer in the group, tracked via the PEL.

Copy on Write (CoW), OS technique during fork where pages are shared until either process writes to one, at which point it's copied. Enables non blocking snapshots at the cost of potential memory spikes.

Database (Redis DB), A numbered soft namespace (0, 15) within one instance; shares memory and process; not supported in Cluster mode.

Distributed Lock, Mutual exclusion across processes/hosts via Redis, typically; more robust forms use Redlock, still subject to the fencing critique.

Durability, The guarantee that committed data survives crashes; Redis spans a spectrum from none (pure memory) through RDB and AOF to combinations of both.

Eviction Policy, The rule  governing which keys Redis deletes under memory pressure: LRU/LFU/random variants, or noeviction.

EVALSHA, Executes a previously ed Lua script by SHA1 hash, avoiding re parse cost.

EXPIRE, Sets a key's TTL in seconds on an existing key.

Failover, Promoting a replica to primary when the current primary becomes unavailable; automated by Sentinel or Cluster.

Fencing Token, A monotonically increasing number that lets a protected resource reject stale operations from an expired lock holder.

fsync, System call flushing OS write buffers to durable storage; AOF's appendfsync controls how often this fires.

Geo (Geospatial Index), Sorted set backed structure for lon/lat proximity queries (GEOADD/GEODIST/GEOSEARCH).

Hash, Field/value map under one key; efficient for record shaped data with per field updates.

Hash Slot, Redis Cluster's partitioning unit; 16,384 total, assigned via.

Hash Tag, substring in a key forcing slot computation to use only that portion, co locating related keys.

HyperLogLog, Probabilistic cardinality estimator using fixed small memory regardless of set size; PFADD/PFCOUNT/PFMERGE.

Idempotency, An operation produces the same result whether applied once or many times; the core defense against at least once redelivery and retry uncertainty.

In Memory, Redis's entire working dataset lives in RAM; persistence writes to disk for durability, but every operation is served from memory.

INCR, Atomically increments an integer valued key by 1, creating it at 0 first if absent.

Key, A binary safe string naming a value; all keys share one flat namespace.

Key Expiration, Automatic removal once TTL reaches zero, via lazy (on access) plus active (background sampling) mechanisms.

Key Value Store, A model where every datum is addressed by a unique key with no imposed schema; Redis extends this with multiple typed value structures.

KEYS, Returns all keys matching a pattern; blocks the whole server for its duration, dangerous in production; use SCAN.

Lazy Expiration, TTL is checked only on access; if expired, deleted then and there.

LFU (Least Frequently Used), Eviction selection tracking approximate access frequency with time decay.

Linearizability, Every operation appears to take effect atomically at one point in time with a single global ordering; Redis provides this per command on one node but not across replication or Cluster by default.

List, Doubly linked list of strings; O(1) push/pop from either end.

LRU (Least Recently Used), Eviction selection removing the least recently accessed key, approximated via random sampling.

Lua Scripting, Server side scripts run atomically via EVAL; the whole script executes without interruption in the single thread.

maxmemory, Configuration directive capping Redis's data memory; triggers eviction (or errors under noeviction) when reached.

Memory Fragmentation, Wasted RAM from allocator gaps; reported as mem fragmentation ratio (used memory rss/used memory).

MOVED Redirection, Cluster error telling a client a key's slot is owned by a different node; smart clients follow and cache the redirect.

MULTI/EXEC, Transaction primitives: commands queue after MULTI, execute atomically as a block on EXEC; no rollback on runtime errors.

Negative Caching, Caching a "not found" result with a short TTL to prevent repeated backend lookups for nonexistent keys.

noeviction, Policy returning an error on writes at the memory limit rather than evicting anything; correct for data that must never silently disappear.

Optimistic Locking, Proceed without a lock, check for conflict at commit time via WATCH, retry on abort.

Pending Entries List (PEL), Per group, per consumer record of Streams messages delivered but not yet acknowledged; the mechanism enabling at least once delivery.

Pipelining, Batching multiple commands into one network round trip; a throughput optimization, not an atomicity guarantee.

Pub/Sub, Fire and forget channel messaging; no persistence, no delivery guarantee, subscribers must be connected at publish time.

RDB Snapshot, Point in time binary dump of the dataset via fork + copy on write; compact and fast to restore, lossy since the last snapshot.

redis cli, The official interactive command line client.

Redis Cluster, Native horizontal scaling via 16,384 hash slots distributed across primary nodes, each optionally replicated.

Redlock, Majority quorum distributed locking algorithm across independent Redis instances; addresses the failover problem but not, per its critics, the fencing problem.

Replica Lag, Delay between a write applying on the primary and appearing on a replica; inherent to asynchronous replication.

Replication, Primary streams its command log to replicas, asynchronously by default; high throughput, not strong consistency.

Resharding, Moving hash slots (and their keys) between Cluster nodes, live, via MIGRATE; clients see ASK redirects during the move.

SCAN, Cursor based, non blocking iteration over the keyspace; the safe replacement for KEYS, with full coverage but possible duplicates semantics.

Sentinel, Separate monitoring process(es) that detect primary failure, reach quorum, and orchestrate automatic promotion.

Set, Unordered unique string collection; O(1) membership testing and set algebra.

Single Threaded, All command execution happens on one thread, eliminating races and making individual commands atomic without locks.

Sorted Set, Unique members each carrying a float score, kept continuously sorted; O(log n) rank/range operations via a skip list plus hash table.

Split Brain, A partition causes two nodes to each believe they're the authoritative primary, producing divergent writes hard to reconcile.

Streams, Append only log data type with monotonic entry IDs, consumer groups, range queries, and trimming; the durable alternative to Pub/Sub.

String, The foundational binary safe byte blob type; the substrate Bitmaps and HyperLogLog are built on.

Thundering Herd (Cache Stampede), A popular key's expiry causes many concurrent requests to miss and recompute simultaneously, spiking backend load.

TTL (Time To Live), Remaining lifetime of a key before automatic expiration; = no expiry set, = key does not exist.

UNLINK, Asynchronous DEL variant that reclaims memory in a background thread, useful for very large keys.

volatile eviction policies, Restrict eviction candidates to keys with a TTL set, leaving permanent keys untouched.

WAIT Command, Blocks until N replicas acknowledge prior writes, or times out; a best effort synchronization fence, not a transactional guarantee.

WATCH, Marks keys for optimistic locking; if any change before EXEC, the transaction aborts and must be retried.

Write Through, Every write updates cache and database synchronously; always consistent, higher write latency.

XACK, Acknowledges a Streams message within a consumer group, removing it from the PEL.

XADD, Appends a new entry to a Stream, optionally capped via MAXLEN.

XCLAIM, Transfers ownership of a stalled pending message to another consumer, subject to a minimum idle time.

ZADD, Adds or updates sorted set members with scores; supports NX/XX/GT/LT/CH/INCR modifiers.


Part 5. What Redis Is And The Key Value Core.

What Redis Actually Is: The Key Value Core.
RAM is the database: Redis keeps your data in memory and answers commands over a socket, that one fact explains almost everything about it.

Tier: Beginner Lesson handle: Stand up a local Redis, connect with redis cli, and build a working page view counter using INCR plus a naming convention like.

Intuition.

Picture a cloakroom attendant at a very busy coat check.

You walk up, hand over your coat, and say "call it." The attendant tucks it on a shelf right in front of them, not in a back room, not in a filing cabinet, not on a server three floors down, just there, arm's reach away. When you come back and say "give me," the attendant turns around, grabs it in under a second, and hands it back. No looking through folders. No spinning a disk. No translating your request into a query that gets parsed, planned, and executed by a cost optimizer. Just: find the label, return the thing.

That is Redis.

The "coats" are your values, text, numbers, lists, whatever. The "labels" are your keys, plain strings you invent. The entire world of Redis starts with that one concept: a key maps to a value, the server lives in RAM, and consequently the server is extremely fast.

Now stretch the analogy a bit. This particular attendant only ever works one coat at a time. There is no second window, no parallel processing. Every request goes through the same pair of hands, one at a time, in the order received. Sounds like a bottleneck, but because every operation happens in memory and typically finishes in microseconds, one pair of hands is sufficient for hundreds of thousands of requests per second. Single threaded operation turns out to be a feature: it eliminates an entire class of race conditions that haunt multi threaded databases.

Finally, the cloakroom has no safe deposit box overnight. If the building loses power, the coats are gone. Redis stores data in RAM, and RAM does not survive a power cut. There are ways to tell Redis to write to disk periodically, we will cover those in lesson 6, but the default position is: "I am fast because I live in memory, and if the power goes out, you lose recent writes." Understanding that tradeoff up front is the whole point of this lesson.

What's actually happening.

The architecture in one paragraph.

When you start a Redis server, it opens a TCP port (by default port 6379) and begins waiting for connections. Clients connect, send text commands in a simple wire protocol called RESP (Redis Serialization Protocol), and the server reads those commands, executes them against an in memory data store, and sends back a response, then immediately waits for the next command on that same connection. The event loop driving all of this is single threaded for command execution (some I/O and background work do use threads, but your commands run serially). Because the data lives in RAM, the time from "command arrives" to "response sent" is typically well under a millisecond on local hardware, and often in the single digit microseconds range on a loopback socket.

The key namespace.

Every piece of data in Redis has a key. Keys are binary safe strings, they can contain anything, including spaces and null bytes, but in practice everyone uses printable ASCII and adopts a naming convention using colons as separators. There are no tables, no schemas, no databases in the relational sense. All keys from all your application subsystems share one flat namespace inside a single Redis instance (Redis does offer numbered logical databases 0, 15, but this is more of a namespacing convenience than true isolation, avoid leaning on it in production).

The colon convention is purely social. Redis does not parse it or give it meaning. You choose it because it makes keys readable and keeps different features from colliding. A key named email for a user could mean anything; a key named is unambiguous.

The string type.

Every lesson in this series builds on one foundational type: the string. In Redis, "string" is a misnomer, it really means "blob of bytes up to a maximum size." You can store plain text, JSON, a serialized protobuf, or a raw integer and Redis will not complain. The value is opaque bytes as far as the storage engine is concerned.

What makes strings interesting is that Redis is clever about what it stores internally. If the value looks like an integer, Redis stores it as an actual integer rather than a character sequence. This is what makes INCR possible: Redis can atomically add one to an integer valued key without you having to GET the value, parse it in your application, increment it, and SET it back (which would create a race condition if two clients do it simultaneously).

The request/response model.

Redis uses a simple synchronous request/response loop by default. You send a command; you wait for the reply; you send the next command. This is sometimes called the "ping pong" model. Each round trip costs network latency, typically a fraction of a millisecond on a local network, but it adds up if you send thousands of individual commands. (Lesson 7 covers pipelining, which batches commands to amortize that cost. For now, just know the default is one command one reply.)

Why in memory means fast.

A modern SSD delivers data in the range of tens to hundreds of microseconds per random read. A rotational disk is worse by orders of magnitude. Main memory delivers data in tens of nanoseconds. Redis sits at the memory end of that spectrum. This is not a subtle difference, it is three to four orders of magnitude faster than disk at the extremes. For read heavy workloads, the practical consequence is that a single Redis instance can serve hundreds of thousands of simple GET operations per second without breaking a sweat, while a disk backed database doing the equivalent random reads would saturate its I/O long before that.

The cost is equally stark: RAM is expensive per gigabyte compared to disk, and it is volatile, data disappears on power loss or process restart unless you explicitly configure persistence. Redis is not a replacement for your primary database. It is a layer that sits in front of it, answering the most frequent questions from memory so the database does not have to.

Single threaded command execution.

One of the most disorienting facts about Redis for people coming from relational databases is that it processes commands on a single thread. There is no locking, no row level concurrency, no MVCC. Commands execute serially, atomically, one after another. This means that is always safe, no two clients can interleave their reads and writes of that counter because only one command runs at a time. For the purposes of this lesson, the key insight is: operations on a single key are automatically atomic because everything is single threaded. You do not need a transaction just to increment a counter.

The workflow (copy this).

Step 1: Install Redis locally.

On macOS with Homebrew:

On Ubuntu/Debian:

On Windows:
Redis does not have an official Windows build. The easiest options are:
Use WSL2 (Windows Subsystem for Linux) and install via apt inside it.
Run via Docker:

Verify it is running:

Expected output: PONG

If you see PONG, Redis is running and accepting connections.

Step 2: Open the redis cli REPL.

You will see a prompt like. This is the Redis command line interface. It connects to your local Redis on port 6379 and lets you type commands interactively. Think of it as the Redis equivalent of a SQL shell.

Step 3: Learn the five basic string commands.

Type each of these at the prompt and observe the response.

SET, store a value under a key:

GET, retrieve the value for a key:

DEL, delete a key:

The means one key was deleted. DEL returns the count of keys actually removed.

EXISTS, check whether a key exists:

Returns 1 if the key exists, 0 if it does not. Note that after DEL, it is gone.

INCR, atomically increment an integer valued key by 1:

INCR creates the key with value 0 if it does not exist, then increments it. So you do not even need the SET, you can just INCR a key that has never been set and it starts at 1.

APPEND, append a string to the existing value:

APPEND returns the new length of the string. If the key does not exist, APPEND creates it with the given value.

Step 4: Explore the key namespace.

Notice that Redis does not know or care that these three keys are "related." To Redis, and are three completely independent keys that happen to share a naming prefix. The colon structure is entirely a convention you impose.

Step 5: Build the page view counter.

Now put it together into something real. Imagine you have a website with two pages: a home page and an about page. You want to count how many times each has been viewed.

That is a production grade page view counter. Each time your web server handles a request for the home page, it calls. Each time it serves the about page, it calls. The keys are named by convention so that every engineer on your team can infer their purpose. The operation is atomic, even if a hundred requests arrive simultaneously, each INCR executes one at a time and the count is always accurate.

Compare this to the SQL equivalent. Naively, you might have a page views table with a count column, and your application would:
Open a connection (or grab one from a pool).
Send.
Wait for the disk backed query to execute.
Parse the result.
Compute in application code.
Send, now you need to lock the row to avoid a race condition.
Wait again.
Close or return the connection.

With Redis. One round trip. Sub millisecond. Atomic. No race conditions. No locks you have to manage. The server does the arithmetic.

Step 6: Check a few utility commands.

TYPE tells you what Redis data type a key holds. reveals the internal representation, because the value is an integer, Redis stores it as int rather than a raw byte string, which is what makes INCR efficient.

DBSIZE tells you how many keys exist in the current logical database. Useful for sanity checks in development.

Produce the artifact.

Here is the skeleton of a minimal Node.js page view counter. Fill in the connection details for your environment and run it.

Expected output (assuming this is the first run after a fresh Redis start):

If you run it a second time without restarting Redis, the counts will continue from where they left off, which is exactly the behavior you want in production.

Extend the artifact: Add a second page (about), record five views for it, then print a summary of all page views. You will notice you need to know the key names ahead of time to retrieve them, there is no built in "list all counters" that is efficient at scale. We will address that in lesson 3 when we cover SCAN.

Pitfalls.

Pitfall 1: Using KEYS in production.

At some point you will want to see "all the keys." Redis has a command for this. Run it in development and it works great. Run it in production against a Redis instance with millions of keys and you will block every other client for potentially seconds while Redis iterates the entire keyspace.

KEYS is a O(N) scan of the whole keyspace, and because Redis is single threaded, nothing else can run while it executes.

The fix: Use SCAN instead, which iterates in small batches without blocking. We cover SCAN in lesson 3. For now, avoid outside of local development.

Pitfall 2: Treating Redis as a durable primary store.

"I stored it in Redis" does not mean "it is safely persisted." By default, if your Redis process restarts, any keys written since the last snapshot or AOF flush are gone. Developers sometimes discover this the hard way after a deployment restart clears their "database."

The fix: Know what you are using Redis for. If the data is a cache, losing it on restart is acceptable, your application falls back to the source of truth. If the data must survive restarts (session tokens, counters you cannot reconstruct), configure persistence explicitly. Lesson 6 covers how.

Pitfall 3: INCRing a non integer key.

If a key's value is not an integer (or is empty), INCR fails.

The fix: Use INCR only on keys that either do not exist yet (Redis will initialize to 0) or whose values are integer strings. If you are mixing use cases on a key, sometimes a counter, sometimes a string, step back and use separate keys.

Pitfall 4: Assuming colons have special meaning.

The naming convention is just a string. Redis does not parse it, does not create hierarchies from it, and does not let you do to retrieve all page views. The colons are cosmetic.

The fix: Embrace the convention for readability, but remember that retrieving all keys matching a pattern requires SCAN (lesson 3) or a separate index, for example, a Set that tracks known page names. Plan your access patterns before you design your key schema.

Pitfall 5: Opening a new connection per command.

In the Node.js example above, we create one client and reuse it for all three INCR calls. A common mistake in web frameworks is to create a new Redis connection for every HTTP request. Connections are not free, the TCP handshake plus the auth round trip add latency, and Redis has a connection limit.

The fix: Create a single Redis client (or a small connection pool) at application startup and share it across requests. Almost every Redis client library has a pooling mechanism or recommends a singleton pattern.

Pitfall 6: Ignoring the memory cost of many small keys.

Every key in Redis has overhead beyond the value itself, the key string, internal metadata, and the hash table entry. If you store millions of tiny values as individual keys, the per key overhead can dominate your memory footprint.

The fix: For high cardinality data (e.g., a value per user), consider the Hash type (lesson 2) which packs many field value pairs into a single key more efficiently. For now, just be aware that "more keys" does not mean "proportional more memory for values", there is overhead on each side.

Terms used.

Key, A binary safe string that names a piece of data in Redis. All keys share one flat namespace. The colon separated naming convention  is a community standard, not a Redis feature.

Value, The data stored at a key. For the string type, this is an arbitrary blob of bytes up to a generous size limit. Check current documentation for exact limits.

String type, Redis's foundational and most versatile data type. Despite the name, it stores arbitrary bytes. Redis internally represents integer valued strings as actual integers to enable atomic arithmetic.

RESP (Redis Serialization Protocol), The text based wire protocol Redis uses for all client server communication. You rarely interact with it directly; client libraries handle serialization for you.

redis cli, The official command line client that ships with Redis. Opens an interactive REPL against a running Redis server.

INCR, An atomic command that increments the integer value of a key by 1, creating the key at 0 before incrementing if it does not exist. Returns the new value.

APPEND, Appends a string to an existing key's value (or creates the key). Returns the new string length.

DEL, Deletes one or more keys. Returns the count of keys actually removed.

EXISTS, Returns 1 if the key exists, 0 if it does not. Can accept multiple keys and returns the count of existing ones.

DBSIZE, Returns the number of keys in the currently selected logical database.

TYPE, Returns the Redis data type of a value stored at a key: string, list, set, zset, hash, or stream.

Single threaded execution, Redis processes one command at a time on a single thread. This makes individual commands atomic and eliminates most concurrency bugs, at the cost of one long command blocking all others.

Volatile memory / RAM, The medium where Redis stores all data. Extremely fast (nanosecond access) but lost on power cycle or process restart without persistence configuration.

Persistence, The mechanism by which Redis optionally writes data to disk so it survives restarts. Covered in lesson 6.

Flat namespace, Redis has no tables, schemas, or hierarchical structure for keys. Every key exists at the same level. Organization is entirely a matter of naming convention.

Logical database, Redis supports numbered "databases" (0 through 15 by default) within a single instance, selectable with the SELECT command. They share the same process and memory, avoid using them as a substitute for true isolation.

Going deeper.

You now have the foundation: Redis is an in memory key value server, keys are a flat namespace of strings, the string type is the simplest and most atomic building block, and speed comes directly from RAM at the cost of durability.

The natural next question is: what do you do when a plain string is not the right shape for your data? Tracking a page view count with a single integer key is clean. Storing a user's profile, name, email, signup date, plan, as individual string keys works but feels awkward. Modeling a leaderboard with scores as string keys and sorting them in application code is slow and error prone.

Lesson 2 answers exactly this: it introduces the four remaining core data structures, Hashes, Lists, Sets, and Sorted Sets, and teaches you to match the shape of your data to the structure that makes the access pattern trivially cheap. Where this lesson showed you the fast lane for a single atomic value, lesson 2 shows you the fast lanes for collections.

Before moving on, make sure you can answer these without looking:
Why does INCR avoid the race condition that creates?
If you restart your Redis server right now, will your counter survive? Why or why not?
What does the colon in mean to Redis?
Why is dangerous in production?

If any of those trip you up, reread the relevant section before proceeding. The answers are load bearing for everything that follows.


Part 6. The Core Data Structures.

The Core Data Structures: Hashes, Lists, Sets, Sorted Sets.
Structure is strategy: the data structure you choose encodes the access pattern you intend to support.

Tier: Beginner Lesson handle: Model a simple app three ways, a user profile as a hash, a recent activity feed as a list, and a leaderboard as a sorted set, and write a short note justifying each structure choice over the others.

Intuition.

In the previous lesson you saw Redis as a giant key value store where every value is a string. That framing is accurate, but it sells Redis short the same way calling a Swiss Army knife "a blade" sells it short. The blade is there, but so is the can opener, the saw, and the screwdriver, and each tool is shaped for a different job.

Redis ships with five core value types beyond the plain string: hashes, lists, sets, sorted sets, and (arriving later in the ecosystem) streams. This lesson covers the first four. Each one is not just a different container, it is a different set of operations that Redis executes atomically, at the server, in highly optimized C code. Choosing the wrong structure does not just waste memory: it forces you to pull data into application memory and do work there that Redis could have done in a single command.

Here is the analogy that carries this lesson: imagine a restaurant kitchen. Every station, grill, prep, expo, has its own tools arranged for the kind of work done there. You could technically grill a steak on the prep counter, but it would be awkward and slow. Choosing a Redis data structure is choosing which station to stand at. The station comes with the right tools already in reach.

Let us walk through the four structures one by one, then model a small application to see the choice making in action.

What's Actually Happening.

Hashes, Field/Value Maps for Objects.

A hash in Redis is a map of string fields to string values stored under a single key. Think of it as a single row in a database table, or a JSON object, or a Python dictionary, one key holds many named sub fields.

The critical thing hashes buy you: you can read or update individual fields without touching the rest of the object. Compare this to storing the same data as a serialized JSON string (a plain Redis string). To update Alice's plan in the JSON approach, you must GET the entire blob, deserialize it in your application, change one field, reserialize it, and SET the whole thing back. With a hash, you issue one command. One round trip. One field touched on the server. No deserialization.

Core commands:

Complexity to remember: HGET and HSET for a single field are O(1). HGETALL is O(n) where n is the number of fields, fine for small objects, something to consider if you have hashes with thousands of fields.

Redis implements hashes as a compact listpack (previously called ziplist) when the number of fields and the size of values are small, and upgrades to a full hash table when those thresholds are exceeded. This matters in practice: small hashes are extremely memory efficient; once they graduate to hash tables they take more space. The thresholds are configurable (check and in your config), but the defaults are sensible for typical user profile objects.

Lists, Ordered, Push/Pop from Both Ends.

A list in Redis is a linked list of strings, ordered by insertion. You can push and pop from either end efficiently. This makes it a natural fit for:
Queues (push to one end, pop from the other, FIFO)
Stacks (push and pop from the same end, LIFO)
Recent N feeds (push new items to the head; trim the tail)
Task queues (producer pushes, consumer pops)

The key insight is the word ordered. Items in a list remember the order they were inserted in. If you need "give me the last 20 activity events for this user, newest first," a list is your station.

Core commands:

Complexity to remember: LPUSH, RPUSH, LPOP, RPOP are all O(1), they touch only the head or tail. LRANGE is O(s + n) where s is the start offset and n is the number of elements returned. LINDEX by arbitrary index is O(n), it has to traverse the linked list from whichever end is closer.

This is why you should always design list access patterns to work from the ends or in a short range from the head. Reaching into the middle of a long list is possible but slow.

The trim idiom for capped feeds:

You run both commands every time you add an event. The list never grows beyond 100 entries. This is one of the most common Redis patterns in production.

Sets, Unique Members, Membership Tests, Set Algebra.

A set in Redis is an unordered collection of unique strings. The word "unique" is load bearing: Redis silently ignores duplicate additions. You never need application side deduplication, the data structure enforces it.

Sets are the station for:
Tracking who has seen an article (add user IDs; check membership)
Storing tags on a post
Finding mutual friends (intersection of two sets)
Finding all users who are in either group A or group B (union)
Finding users in group A but not group B (difference)

Core commands:

Complexity: SADD, SREM, SISMEMBER are O(1). SMEMBERS is O(n). Set algebra (SINTER, SUNION, SDIFF) is O(n no m) where n is the smallest set and m is the number of elements in the remaining sets, they can be expensive on large sets, so prefer SINTERCARD with a LIMIT or SINTERSTORE for very large intersections.

Like hashes, Redis uses a compact listpack encoding for small sets and a hash table for larger ones. The threshold is configurable via and (again, verify exact config key names in your version's docs).

Sorted Sets, Members Ranked by Score.

The sorted set is often the first thing that makes new Redis users say "oh, that's clever." It is a set (unique members), but every member carries a floating point score, and the set is kept sorted by score at all times. You get uniqueness plus ordering without any application side sort.

This makes sorted sets the natural station for:
Leaderboards (member = username, score = points)
Rate limiting (member = user ID, score = timestamp of last request)
Priority queues (member = task ID, score = priority value)
Time series indexes (member = event ID, score = Unix timestamp)
Autocomplete (members = terms, scores = 0, with lexicographic range queries)

Core commands:

Note: ZRANGE gained a major expansion in Redis 6.2, it can now handle all the cases that previously required ZRANGEBYSCORE, ZRANGEBYLEX, ZREVRANGE, etc. If you are on an older version you will see those separate commands. Check your version's documentation.

Complexity: ZADD, ZRANK, ZSCORE are O(log n). Range queries are O(log n + k) where k is the number of elements returned. This is the O(log n) operation the curriculum description refers to, sorted sets do the ranking work in logarithmic time, not linear time, which matters at scale.

Internally, Redis implements sorted sets as a skip list combined with a hash table. The hash table gives O(1) score lookup for a known member; the skip list gives O(log n) ordered traversal and range queries. For small sorted sets, Redis uses a listpack encoding and only promotes to skip list + hash table once the structure grows past configured thresholds (, verify in your docs).

The Workflow (Copy This).

This is the decision flow to run every time you reach for Redis to store something:

Step 1. Name the access patterns, not the data shape.
Before thinking about what your data looks like, think about how you will read and write it. List every query: "give me field X," "rank this user," "find the last 50 events," "check if this user already did this." These patterns drive the structure choice.

Step 2. Match patterns to structures.

Step 3. Identify the dominant operation and check its complexity.
Look up the primary command for your access pattern. Is it O(1), O(log n), or O(n)? For read heavy hot paths, O(1) and O(log n) are your friends. O(n) is fine for small structures but dangerous as they grow.

Step 4. Write the key name and command pair before writing code.
Force yourself to express the access pattern as a Redis command in pseudocode before opening your editor:

If you cannot write the command naturally, you may have the wrong structure.

Step 5. Build the three model exercise below.
Ground the theory in a concrete app. Do not skip this.

Produce the Artifact.

Model a tiny social game app. It has three data needs: user profiles, activity feeds, and a leaderboard. Build all three, then write one sentence justifying each structure choice.

Part A, User Profile as a Hash.

Justification note to write: "A hash models the user profile because the data is a named field record and access patterns require updating individual fields (plan change, point increment) without reading or rewriting the whole object."

Why not a string? Storing the profile as serialized JSON means every field update requires a full GET deserialize modify reserialize SET cycle. Six round trips collapse to one, and HINCRBY replaces a read modify write with a single atomic increment.

Why not a sorted set? A sorted set requires a score; user profiles do not have a natural ranking dimension at rest. The structure adds complexity without benefit.

Part B, Recent Activity Feed as a List.

Justification note to write: "A list models the activity feed because the dominant access pattern is 'give me the most recent N events in the order they occurred,' which maps directly to LPUSH (newest to head) and LRANGE from index 0, with LTRIM maintaining a fixed cap."

Why not a set? Sets are unordered, you cannot retrieve events in insertion order. "The last 20 events" is meaningless in a set.

Why not a sorted set? You could use timestamps as scores, but if the only queries are "get the last N" and "trim to N," the list is simpler and insertion is O(1) versus O(log n). Reach for sorted sets when you need range by score queries, not just recency.

Part C, Leaderboard as a Sorted Set.

Justification note to write: "A sorted set models the leaderboard because the core queries, rank a specific player, list the top N, find players in a score range, are all native sorted set operations running in O(log n) or O(log n + k), with Redis maintaining the sort order continuously rather than requiring an application side sort on every read."

Why not a list? A list has no concept of score. Inserting a new player in sorted order requires finding the insertion point: O(n). Re ranking after a score update is O(n). The list becomes a performance liability the moment scores change.

Why not a hash? A hash can store scores as fields, but then "top 10 players" requires fetching all scores with HGETALL and sorting in application code. With 1 million players that is a catastrophic amount of data to pull across the wire for a leaderboard refresh.

Part D, Bonus: Sets for Unique Tracking.

Complete the picture with one set example:

Justification note: "A set models readership because the core invariant is uniqueness (a user cannot 'read' an article twice) and the core query is membership testing (O(1)) and set algebra (intersection, union), both of which sets handle natively and which would require expensive DISTINCT queries or application side deduplication with any other structure."

Pitfalls.

Pitfall 1: Storing an object as a serialized string when a hash would do.

Mistake:

Every field update requires a full read modify write cycle. Under concurrent traffic, two writers can clobber each other's updates (last write wins, silently losing one update).

Fix: Use HSET / HGET / HINCRBY for records with named fields. The hash operations are atomic; no race condition is possible on individual field updates.

Exception: Serialized strings are fine for truly atomic blobs, configuration payloads, cached API responses, where you always write and read the whole thing together.

Pitfall 2: Using SMEMBERS or HGETALL on large structures in production.

Mistake:

This returns every element in a single blocking response. During that time, Redis's single threaded event loop is occupied serving your command. Every other client waits.

Fix: Use SSCAN to iterate in pages, or redesign so you never need all members at once. returns a cursor and a batch of elements; call it repeatedly until the cursor returns 0. The same pattern applies: HSCAN for hashes, ZSCAN for sorted sets.

Pitfall 3: Using a list for a leaderboard.

Mistake: Storing scores in a list and sorting in application code on every leaderboard request.

Fix: Use a sorted set. ZINCRBY updates a score atomically, and the sort order is maintained by Redis continuously. ZREVRANGE with WITHSCORES returns the top N in one command, already sorted, with no application side work.

Pitfall 4: Using a hash for things that need ranking.

Mistake:

This works until you have thousands of players. Then every leaderboard read pulls a large hash into memory, sorts it, and takes only the top N. Network and CPU both suffer.

Fix: Use a sorted set. The data structure does the sort for you, and is a single O(log n + 10) operation.

Pitfall 5: Forgetting that sorted set members must be unique.

Mistake: Trying to log multiple events with the same identifier as sorted set members.

A sorted set updates the score of an existing member rather than adding a duplicate. If you need multiple events of the same type, include a unique suffix (event ID, UUID, or counter) in the member string.

Fix:

Pitfall 6: Ignoring list vs. sorted set complexity for insertion.

Mistake: Using a list to maintain a sorted feed by inserting into the correct position:

LINSERT is O(n), it scans the list to find the pivot element. On a long list this is a performance disaster.

Fix: Any time "insert in sorted position" is a requirement, use a sorted set. Sorted insertion is ZADD, which is O(log n).

Terms Used.

Hash, A Redis value type that stores a map of string fields to string values under a single key. Supports field level reads and writes without touching the full object.

List, A Redis value type that is a doubly linked list of strings, ordered by insertion. Supports efficient push and pop from either end and range reads.

Set, A Redis value type that is an unordered collection of unique strings. Supports O(1) membership testing and set algebra (intersection, union, difference).

Sorted Set (also called zset), A Redis value type where each member is associated with a floating point score; members are kept ordered by score at all times. Supports range queries by rank or score in O(log n).

LPUSH / RPUSH, Commands to push values to the left (head) or right (tail) of a list.

LPOP / RPOP, Commands to pop (remove and return) values from the left or right of a list.

LRANGE, Command to read a slice of a list by index range, returning elements in list order.

LTRIM, Command to trim a list in place, keeping only elements within a specified index range.

HSET / HGET / HGETALL, Commands to set one or more hash fields, read a single field, or read all fields and values respectively.

HINCRBY, Atomically increments a hash field's numeric value by a given integer.

SADD / SREM / SISMEMBER, Commands to add members to a set, remove members, and test membership.

SINTER / SUNION / SDIFF, Set algebra commands: intersection (members in all sets), union (members in any set), difference (members in the first set not in others).

ZADD, Command to add or update sorted set members with their scores.

ZRANK / ZREVRANK, Commands to get a member's rank ordered from lowest or highest score respectively (0 indexed).

ZRANGE / ZREVRANGE / ZRANGEBYSCORE, Commands to retrieve sorted set members by rank range or score range.

ZINCRBY, Atomically increments a sorted set member's score.

Skip list, The internal data structure Redis uses for sorted sets, enabling O(log n) ordered traversal and range operations.

Listpack (formerly ziplist), A compact, memory efficient encoding Redis uses for small hashes, lists, sets, and sorted sets before promoting them to their full data structures when they exceed size thresholds.

SCAN / SSCAN / HSCAN / ZSCAN, Cursor based iteration commands that page through a key space or collection without blocking the server, as a safe alternative to KEYS, SMEMBERS, HGETALL, and SMEMBERS on large structures.

O(1) / O(log n) / O(n), Big O complexity notation for time cost as the data size grows. O(1) is constant time; O(log n) grows very slowly (doubling the data adds one step); O(n) grows linearly (doubling the data doubles the work).

Going Deeper.

Practice with a real Redis instance. The concepts in this lesson only click when you have typed the commands and seen the outputs. Run Redis locally via Docker  or use the official Redis Playground at try.redis.io to experiment without any setup.

Read the Redis documentation command reference for each structure. Each command page lists the time complexity, the return value shape, edge cases (what happens when the key does not exist? what if you call LPOP on an empty list?), and any version specific behavior. These details matter in production.

Explore HyperLogLog if approximate set cardinality at massive scale interests you. Redis's PFADD / PFCOUNT gives you a count of unique elements in a very large set using a fraction of the memory a real set would need, at the cost of a small approximation error. It appears again in Lesson 9 (Scaling Out).

Explore the Streams type (not covered here) if you need a durable, ordered, consumer group aware log rather than a capped list. Streams are introduced in Lesson 8 (Messaging).

Next rung, Lesson 3: Keys, TTL, and Expiration. Now that you know how to store data in the right structure, the next question is: how long should it live? Redis treats expiration as a first class feature, and understanding how Redis reclaims expired keys (lazily, probabilistically) changes how you reason about memory and data freshness. You will also learn why is a production hazard and how SCAN replaces it safely.


Part 7. Keys Ttl And Expiration.

Keys, TTL, and Expiration.
Keys are ephemeral by design: Redis treats time to live as a first class feature, not an afterthought, and understanding how expiration actually fires changes how you build.

Tier: Novice Lesson handle: Build a session token store where each session auto expires after inactivity, refresh the TTL on each access, and write down why you must use SCAN rather than KEYS to audit live sessions.

Intuition.

Imagine a coat check at a busy restaurant. You hand over your coat, get a numbered ticket, and the attendant tells you: "This ticket expires in two hours. Come back before then, and we'll reset the clock. Come back after, and your coat is gone."

That is exactly what Redis does with keys and TTL.

The coat check ticket is your key name. The coat is the value. The two hour window is the TTL. And "reset the clock when you show up", that is the sliding expiration pattern you will build in this lesson for session tokens.

Now extend the analogy to understand the audit problem. Suppose you are the coat check manager and you want a list of every active ticket in the building. You could stop everyone at the door, freeze the operation, and manually count every hook. That is what KEYS does, it halts everything else while it scans the entire keyspace. In a restaurant with ten coats, that is fine. In a restaurant with ten million coats and guests arriving every millisecond, you just caused a ten second blackout.

SCAN is the alternative: you send a staff member through the racks incrementally, a section at a time, while the restaurant keeps running. Each pass might miss a coat that just arrived or include one that just left, but nothing stops. You complete the audit without bringing the house down.

What's actually happening.

The key namespace.

Every Redis key is a byte string. That's it, no nested folders, no schemas, no implicit grouping. Every key lives in one flat namespace. If your database has ten services writing to it, all their keys coexist in the same space unless you deliberately isolate them (via separate databases numbered 0, 15, or via a naming convention, or via Redis Cluster partitioning, which is covered in L09).

The conventional solution to namespace collisions is a colon delimited naming scheme:

So a session token for user 4291 might be:

A rate limit counter for the same user might be:

This convention is just a convention, Redis treats the colons as ordinary characters. But redis cli, RedisInsight, and most monitoring tools use them to render a tree view, so it is worth following.

Setting a TTL.

Redis gives you several ways to attach an expiration to a key.

At creation time, the SET command accepts optional expiry arguments:

EX is seconds. PX is milliseconds. EXAT is a Unix timestamp in seconds. PXAT is a Unix timestamp in milliseconds. These options were added incrementally over Redis versions; if you are on a version old enough to lack them, the equivalent is a separate EXPIRE call immediately after SET. Verify current docs for your version.

On an existing key:

This sets a 30 minute TTL on an already existing key. If the key does not exist, EXPIRE returns 0 and does nothing.

Inspect the remaining TTL:

This returns the remaining seconds. If the key has no expiry, it returns. If the key does not exist (or has already expired), it returns. That vs distinction matters: means "I exist but I live forever", not "I don't exist."

Remove an expiry without deleting the key:

This makes the key immortal again. You will not need this often, but it matters when you want to promote a cached value to a permanent record.

Refresh the TTL on access (sliding expiration):

Same command. Call it every time you read the session and the 30 minute clock resets from now. This is the core of "expire after inactivity" rather than "expire after creation."

How expiration actually fires.

This is where most developers have the wrong mental model.

Redis does not run a wall clock timer for every key. That would require a timer object per key, expensive at scale. Instead, it uses two complementary mechanisms:

1. Lazy expiration (on access)

When you read a key, via GET, HGET, EXISTS, anything, Redis checks whether the key has a TTL and whether that TTL has elapsed. If the key is expired, Redis deletes it right then and returns a nil/not found response, as if it never existed. No background process required; the read itself triggers the cleanup.

The implication: an expired key is not guaranteed to be gone until something touches it. If you with a 30 minute TTL and then nobody ever reads it, it will sit in memory, using RAM, potentially for hours, depending on the second mechanism.

2. Active expiration (background sampling)

To prevent expired but never touched keys from accumulating indefinitely, Redis runs a periodic background job. At each cycle, it samples a small random subset of keys that have TTLs, checks which have expired, and deletes them. If the fraction of expired keys in the sample exceeds a threshold, it runs another cycle immediately. If not, it sleeps until the next scheduled cycle.

This sampling approach is deliberately approximate. It keeps CPU overhead bounded, but it means:
Keys may linger after their TTL has technically passed.
The longer a TTL has been exceeded, the more likely the background job has caught it, but there is no hard guarantee.
Under heavy load or a huge keyspace, background expiration can fall behind.

What this means in practice:
Do not write code that relies on "the key will be gone exactly at T+1800 seconds." It may be gone sooner (if accessed), or later (if the background job has not swept through yet).
Memory usage can exceed what the sum of live keys would suggest, because dead but not yet reaped keys still occupy RAM.
DBSIZE counts all keys including expired but not yet reaped ones, so it is not a reliable count of truly live keys.

KEYS vs SCAN.

returns every key in the database matching a glob pattern:

This sounds useful. In development, it is. In production, it is a loaded gun pointed at your uptime.

Redis is single threaded in its command processing. KEYS runs to completion before Redis handles any other command. On a database with millions of keys, this blocks for seconds, during which every client waits, timeouts fire, queues back up, and your on call engineer gets a page.

SCAN is the safe replacement. It works via a cursor:

The response is a two element array: the next cursor, and a batch of matching keys. You repeat with the returned cursor until the cursor comes back as, signaling a complete pass.

COUNT is a hint, it tells Redis roughly how many internal dictionary slots to inspect per call, not how many results to return. You might get fewer or more than COUNT results per call. Do not rely on the count being exact.

Important: SCAN does not snapshot the keyspace. It iterates a live, changing dictionary. This means:
Keys added after you start may or may not appear in the results.
Keys deleted while you iterate may or may not appear.
A key may appear more than once if the dictionary was rehashed mid iteration (though in practice this is rare and Redis guarantees full coverage).

For auditing ("find all active sessions") this is fine. For operations that must touch each key exactly once atomically, SCAN is not the right tool, but those use cases are better served by explicit data structures (a Redis Set tracking active session IDs, for instance).

Keyspace notifications.

Redis can publish events to Pub/Sub channels when keys expire, are set, or are deleted. This feature, keyspace notifications, lets a subscriber react to expiry in near real time without polling.

You enable it via in redis.conf or via. Specific event types can be subscribed to, including K (keyspace events), E (keyevent events), and x (expired events specifically).

This lesson covers the concept so you know it exists. A full treatment belongs alongside Pub/Sub in L08. The key awareness point: keyspace notifications fire after lazy expiration, not at the TTL deadline, so the notification arrives when the key is accessed and found expired, not at the moment the TTL ticks to zero.

The workflow (copy this).

This is a step by step session token store. Follow along in redis cli or any Redis client.

Step 1, Write a session token with a TTL

The key expires in 1800 seconds (30 minutes) from this moment.

Step 2, Verify the TTL was set

You should see something close to. Run it a few seconds later and watch the number decrease.

Step 3, Read the session (simulating a request hitting your server)

This is purely a read. The TTL is not reset. If 29 minutes have elapsed, the key will expire one minute from now regardless of this read.

Step 4, Refresh the TTL on access (sliding expiration)

Now the 30 minute clock resets. Do this immediately after a successful GET in your application code. The pattern in pseudocode:

In L07 you will learn to make the GET + EXPIRE atomic using a Lua script or GETEX (a newer command that combines both). For now, the two step version is sufficient to understand the concept.

Step 5, Inspect what happens at TTL=0

Wait 6 seconds, then:

This confirms lazy expiration: the GET triggered the cleanup and returned nil.

Step 6, Remove an expiry with PERSIST

Now the admin session survives indefinitely until explicitly deleted.

Step 7, Audit live sessions with SCAN

Capture the cursor from the response. Keep iterating:

Until the returned cursor is. Collect all returned keys, this is your full (approximate, non blocking) list of active sessions.

Step 8, Confirm why KEYS is dangerous

In a dev environment with only a handful of keys, try:

It returns immediately and looks harmless. Now mentally project this to a keyspace with five million keys and a spike of ten thousand requests per second. KEYS runs for seconds; every one of those ten thousand clients is blocked. This is not hypothetical, it is a common source of production outages. The fix is always SCAN.

Produce the artifact.

Below is a session store module skeleton. Fill in the marked sections using the commands from the workflow above. Implement this in whichever language you are comfortable with, the pseudocode maps directly to any Redis client library.

Write up task: After you have the code working, write three sentences answering: Why does get session call EXPIRE after GET instead of just relying on the original TTL? What would break if you forgot the EXPIRE call? And why does list active sessions use a loop with a cursor check instead of a single command?

Pitfalls.

Pitfall 1, Using KEYS in production.

Mistake: works in development. A junior engineer copies the pattern into a nightly audit script. It runs against production. The database has two million keys. Redis freezes for four seconds. Every API call times out. Alerts fire.

Fix: Never use KEYS in production code. The only legitimate use is interactive debugging in a dev environment with a small dataset. Replace every production occurrence with a SCAN cursor loop. If you want a fast listing, maintain an explicit Redis Set  and read from that instead of scanning the keyspace.

Pitfall 2, Reading TTL and interpreting 1 as "not found".

Mistake:

This treats a key with no expiry  the same as a key that does not exist. An admin session made permanent via PERSIST would be incorrectly reported as missing.

Fix: Check the specific value:

Pitfall 3, Race condition between GET and EXPIRE.

Mistake: In get session, you GET the value, confirm it is not None, and then call EXPIRE. Between those two commands, another thread could delete the key. Your EXPIRE then runs against a non existent key and silently does nothing. The next access finds the key missing.

This is low probability in practice, but it is real. More importantly, it can cause a subtle double request: the key expires naturally, two concurrent requests both see it as expired, both try to re create it, this is the stampede problem you will study in L04.

Fix: In Redis versions that support it, use GETEX which atomically retrieves and sets the TTL in one command:

For older versions, a Lua script can achieve the same atomicity. Both approaches are covered in L07. For now, be aware the two step GET + EXPIRE has a tiny window of inconsistency.

Pitfall 4, Assuming an expired key is immediately gone from memory.

Mistake: You set a TTL of 5 minutes on ten million keys. After 6 minutes, you assume memory is reclaimed and provision accordingly.

Fix: Memory reclamation is lazy and probabilistic. Keys past their TTL still consume RAM until accessed or swept by background expiration. If you have a large fleet of short lived keys that nobody reads after expiry, background expiration will eventually clean them up, but not instantly. Factor in this lag when sizing memory. The eviction policies in L05 give you another lever for managing memory under pressure.

Pitfall 5, Forgetting that SCAN can return duplicates.

Mistake: You use SCAN to find all active sessions and run a billing operation on each. Because SCAN returned twice (rare but possible during a dictionary resize), you bill the user twice.

Fix: SCAN guarantees full coverage but not uniqueness. Always deduplicate the results before performing write operations:

Or better: use a Redis Set to track active sessions explicitly. Then membership is inherently deduplicated and you read it with SMEMBERS (or SSCAN for large sets) rather than scanning the keyspace.

Pitfall 6, Key naming collisions across services.

Mistake: Your auth service uses the key for the session. Your profile service uses for the profile document. They share a Redis instance. One service overwrites the other's data silently.

Fix: Always include the service name or domain in the key prefix: and. Alternatively, use separate Redis logical databases, though this comes with its own tradeoffs around connection pooling. The safest approach in a multi service environment is a strong naming convention enforced at the client library level.

Terms used.

Key namespace, The flat, global space of all key names in a Redis database. There is no nesting; all keys coexist at the same level regardless of their names.

TTL (Time To Live), The duration in seconds (or milliseconds) until a key is considered expired. Set via EX, PX, EXPIRE, PEXPIRE, EXAT, or PEXAT.

EXPIRE, The command that sets a key's TTL in seconds. Returns if the key exists and the expiry was set, if the key does not exist.

PERSIST, The command that removes a key's TTL, making it live indefinitely. Returns if the expiry was removed, if the key had no expiry or does not exist.

TTL command, Returns the remaining TTL in seconds. Returns if the key has no expiry, if the key does not exist.

Lazy expiration, The mechanism by which Redis deletes an expired key at the moment it is accessed, rather than on a timer. Means expired keys may linger in memory until touched.

Active expiration, The background sampling process Redis runs periodically to proactively delete expired keys that have not been accessed. Approximate and bounded in CPU use.

Sliding expiration, A pattern where the TTL is reset to its full value on every successful read, so the key expires after a period of inactivity rather than after a fixed time from creation.

KEYS, A command that returns all keys matching a glob pattern. Blocks the entire server for the duration of the scan. Safe only in dev environments with small datasets.

SCAN, An incremental, cursor based iterator over the keyspace. Non blocking; safe for production. Guarantees full coverage but allows duplicates and does not snapshot the keyspace.

Cursor, The opaque integer SCAN returns with each batch of results. Pass it into the next SCAN call to continue the iteration. A returned cursor of signals the iteration is complete.

GETEX, A newer Redis command that atomically retrieves a key's value and sets its TTL in a single operation, closing the GET + EXPIRE race condition window.

Keyspace notifications, An opt in feature that publishes events to Pub/Sub channels when keys expire, are modified, or are deleted. Fires on access (lazy expiration), not at the TTL deadline.

Colon delimited naming, The conventional key naming pattern  that groups related keys under a shared prefix, enabling SCAN filtering and readable tooling tree views.

Going deeper.

Practice first: Extend the session store. Add a bump if exists function that only refreshes the TTL if the key exists, and returns False if the session has already expired. Then add a list expiring soon function that scans all session keys, checks TTL on each, and returns those with fewer than 60 seconds remaining. Notice how many Redis round trips this requires, that observation sets up L04's caching patterns discussion.

Understand the expiration internals more deeply: The Redis source code for expiration lives in expire.c. The sampling algorithm and the thresholds for how aggressively the background job runs are documented in the official Redis documentation under "Expires." Reading it demystifies exactly when the background job runs more aggressively, knowing the threshold helps you reason about worst case memory behavior.

Next rung, L04, Caching Patterns and Stampede Control: Now that you know a Redis key can expire and that expiry is not instantaneous, the natural question is: what happens to your application in the milliseconds between when a key expires and when the new value is written? If ten thousand requests arrive in that window, all of them hit your database simultaneously. That is a cache stampede, and it is the first hard problem of production caching. L04 shows you how to build defenses, probabilistic early recomputation, locks, and background refresh, so that TTL, the feature you just learned, does not become the thing that takes your system down under load.


Part 8. Caching Patterns And Stampede Control.

Caching Patterns and Stampede Control.
The cache is not magic: every read through and write strategy is a deliberate contract with your database, and a hot expiring key without a plan is a self inflicted outage.

Tier: Novice Lesson handle: Implement cache aside in front of a slow data source, then deliberately trigger a stampede on a hot key expiring and add a mitigation (a short lock or jittered TTL), measure the difference in backend load.

Intuition.

Imagine your local library has one copy of a wildly popular novel. Normally the librarian fetches books from a massive off site warehouse that takes 30 seconds to deliver. The library's front shelf is a cache: if the book is there, you grab it in seconds. If it is not there (a "miss"), somebody has to go to the warehouse.

Now imagine 500 students all line up the moment the shelf copy expires at midnight. Every single one of them triggers a warehouse request at the same instant. The warehouse buckles. That is a cache stampede.

Redis as a cache is that front shelf. Your database is the warehouse. Most of the time, Redis makes reads feel instant. But the moment a popular key expires and you have no plan for that moment, every concurrent reader sprints to the database simultaneously, producing a spike of backend load that is proportional to your traffic, not your careful engineering.

This lesson is about that contract: how reads and writes flow through the cache, how you know when cached data is out of date, and what you do to stop the stampede when the shelf goes empty.

What's Actually Happening.

The four caching strategies.

There is not one way to cache. There are four common patterns, each with a different answer to the question: "who is responsible for keeping the cache in sync with the database?"
Cache aside (lazy loading).

Cache aside is the most common pattern and the one you should reach for by default. The application owns all the logic.

The critical insight in the write path: you almost always delete the key rather than updating it. Updating sounds more efficient, but it introduces a race: two concurrent writers can interleave such that the older value wins. Deleting forces the next read to re populate from the freshest database state.

The staleness window is bounded by your TTL. Between a database write and the next cache miss (or key expiry), readers may see old data. That is acceptable for most use cases.
Read through.

A read through cache sits in front of the database and handles population automatically. The application always reads from the cache; the cache layer itself calls the database on a miss and stores the result transparently.

The difference from cache aside is ownership: in read through, the cache (or a cache client library) is responsible for population. The application code is simpler, it just calls, but the cache layer needs to know how to talk to your database. This is common in managed solutions (e.g., AWS ElastiCache with write through support) but less typical when you're talking directly to Redis.
Write through.

On every write, the application updates both the cache and the database synchronously before returning to the caller. The cache is never stale because it is always updated alongside the source of truth.

The tradeoff: higher write latency (you're doing two writes), and you pay to cache data that may never be read. Write through is appropriate when read after write consistency is critical and cache misses are expensive.
Write behind (write back).

The application writes to the cache only. The cache layer asynchronously flushes to the database later. Writes are fast; reads always hit cache. The danger: if Redis goes down before the flush, you lose data. This pattern trades durability for write throughput, and demands careful thought about what you can afford to lose.

Cache invalidation: why it's genuinely hard.

Phil Karlton's observation, "there are only two hard things in computer science: cache invalidation and naming things", is not a joke. It is a warning.

The problem is consistency across two systems that can fail independently.

Consider:
You update a user's profile in the database.
You attempt to delete the Redis key.
Redis is momentarily unreachable. The delete fails.
Now the database has new data; Redis has stale data.
The TTL is 10 minutes. Readers get the wrong profile for up to 10 minutes.

This is not an edge case. Networks partition. Redis restarts. Deploys happen. Any invalidation strategy must answer: what happens when the invalidation step fails?

Strategy A: TTL as the safety net. Always set a TTL. Even if your explicit invalidation logic fails, the stale key will eventually expire. The question is: what staleness window is acceptable? For a product listing on an e commerce site, 60 seconds of staleness is usually fine. For an account balance, it is not.

Strategy B: Event driven invalidation. Rather than invalidating synchronously in the write path, publish a "data changed" event to a queue. A consumer invalidates cache keys asynchronously. This decouples the write path from cache invalidation but adds latency and infrastructure. It also shifts the failure mode: if the consumer is behind, staleness grows.

Strategy C: Version tagging / cache busting. Include a version number in the key. When you update user 42, you don't invalidate, you just start writing to. Old keys eventually expire. This is elegant and race free, but it means you can never reuse old versions, and key proliferation requires careful TTL discipline.

The honest truth: there is no perfect invalidation strategy. Every approach trades correctness, availability, latency, and complexity. The job is to choose the tradeoff that matches what your application can tolerate.

TTL as an invalidation crutch.

TTL is seductive because it is simple. Set an expiry, and the cache self heals. No invalidation logic required.

The problem: TTL only invalidation means your cache is never consistent with the database, it is always eventually consistent, bounded by the TTL window. For reads that happen one second before expiry, the data might be almost as old as the TTL itself.

Use TTL as a backstop, not as your primary invalidation mechanism. Where you can, do explicit invalidation on write. Where you cannot (because you don't control the write path, or because events are unpredictable), use a TTL short enough that staleness is acceptable.

The thundering herd / cache stampede.

When a hot key expires, every concurrent request for that key finds a miss at the same instant. Every one of them then queries the database. If you have 1,000 requests per second hitting that key, you generate 1,000 simultaneous database queries in the milliseconds after expiry. Your database, which was handling 1 query per second for that row (because 999 were served from cache), is now asked to handle a spike orders of magnitude higher.

This is not a pathological edge case. It is the normal behavior of a popular cache key under load. The more effective your cache is at absorbing traffic, the more abrupt the spike when it misses.

Four mitigations exist. You should know all of them and choose based on your context.

Mitigation 1: Per key locking (mutex).

When a miss occurs, before querying the database, acquire a short lived Redis lock for that specific key. Only the request that acquires the lock queries the database and repopulates the cache. All other concurrent requests wait or return a stale value.

The lock key uses which is atomic: set only if not exists, with an expiry. The expiry is critical, if the lock holder crashes, the lock must self expire or you deadlock.

The tradeoff: requests that don't win the lock must wait. For very high concurrency and slow database queries, this wait can cascade. A common refinement is to return a stale value if one exists (a "stale while revalidate" approach) rather than waiting.

Only the lock holder queries the database; everyone else waits and retries against the now warm cache.

Mitigation 2: Jittered TTLs.

The simplest mitigation: don't let all related keys expire at the same time. Add a random offset to each TTL.

If you bulk populate a cache (e.g., pre warming after a deploy), without jitter every key expires simultaneously and you get a synchronized stampede. Jitter spreads expiries across time, smoothing the load curve.

Jitter does not prevent stampedes on a single hot key, it prevents synchronized stampedes across many keys. Both problems matter.

Mitigation 3: Probabilistic early recomputation (XFetch).

This is the most elegant mitigation and worth understanding even if you don't implement it immediately.

The idea: don't wait for the key to expire. Start recomputing it probabilistically as the expiry approaches, weighted by how long the computation takes. Slow computations should be triggered earlier.

The XFetch algorithm computes a score for each read:

Where delta is the time the last recomputation took, and beta controls aggressiveness (1.0 is a standard default). When this score exceeds the key's expiry time, the current request triggers a recompute, even though the key is still technically valid. One request shoulders the recompute cost; the key is refreshed before it ever actually expires.

The practical upshot: under the XFetch scheme, a key serving high traffic essentially never expires in a way that all readers see simultaneously. The recompute happens while the old value is still being served.

This is more complex to implement but produces the smoothest behavior of any mitigation strategy.

Mitigation 4: Request coalescing (deduplication).

At the application layer (often in a service mesh or a shared in process cache), multiple concurrent requests for the same key can be collapsed into one. The first request goes to the database; subsequent requests wait for that result rather than issuing their own queries.

This is less about Redis and more about application architecture, a singleflight pattern (the name used in Go's standard library). It is extremely effective because it collapses the fan out before it ever reaches Redis or the database.

Negative caching.

A miss does not just happen for keys that have expired. It happens for keys that never existed. If an attacker (or a bug) generates requests for thousands of non existent user IDs, each one misses the cache and hits the database.

Negative caching: cache the fact that a key does not exist.

Use a short TTL for negative entries, 30 seconds to a few minutes. You do not want to cache "does not exist" for too long, because the data might legitimately be created soon.

Without negative caching, a miss storm on non existent keys is effectively a denial of service attack on your database, even if the requests are legitimate.

The Workflow (Copy This).

This is a complete implementation workflow. Follow each step in order.

Step 0: Define your cache key scheme.

Before writing any code, write down your key naming convention.

Keys are a shared namespace. Inconsistent naming causes bugs that are hard to trace. Decide on the convention now.

Step 1: Implement cache aside for a single entity.

Step 2: Verify it works, and measure the miss cost.

You should see something like:

The 500x difference in latency is why caching exists.

Step 3: Deliberately trigger a stampede.

You will see all 50 threads hitting the database simultaneously. This is the stampede.

Step 4: Add a per key lock mitigation.

Step 5: Add jitter to prevent synchronized mass expiry.

Step 6: Add negative caching.

Step 7: Measure with vs. without mitigation.

Run two benchmarks, 50 concurrent threads hitting an expired key, once with naive cache aside and once with the lock. Count DB calls. You should see the locked version producing exactly 1 DB call regardless of concurrency.

Produce the Artifact.

Below is a complete, runnable module you can copy into a cache demo.py file. Fill in fetch from db and write to db with your actual data source calls.

Expected output (approximate):

The naive version makes 40 DB calls. The protected version makes 1. The extra 40ms in the protected version is the wait time for non lock holders to retry and find the warm cache.

Pitfalls.

Pitfall 1: Updating the cache on write instead of deleting.

Mistake:

Why it breaks: Two concurrent writes (A and B) can interleave such that B's DB write finishes last but A's cache write lands last, leaving the cache pointing to A's stale value.

Fix: Delete the key on write. Let the next reader repopulate from the database.

Pitfall 2: Forgetting the lock expiry.

Mistake:

Why it breaks: If the lock holder crashes before deleting the lock, the key persists forever. No other thread can ever repopulate the cache. This is a deadlock.

Fix: Always set an expiry on the lock key. Choose a duration slightly longer than your worst case DB query time.

Pitfall 3: No double check after acquiring the lock.

Mistake:

Why it breaks: Another process may have already populated the cache between your miss and your lock acquisition. You query the DB unnecessarily.

Fix: Re check the cache after acquiring the lock.

Pitfall 4: Cache stampede from synchronized bulk loading.

Mistake: Pre warming 10,000 cache keys with the same TTL.

Why it breaks: In 5 minutes, all 10,000 keys expire simultaneously. Traffic that was entirely cache served suddenly becomes 10,000 concurrent DB queries.

Fix: Always add jitter to bulk loaded keys.

Pitfall 5: Missing negative caching on enumerable miss patterns.

Mistake: An endpoint that queries and the user does not exist. Each request misses the cache and hits the DB.

Why it breaks: If an attacker or a bug generates many non existent IDs, each one lands a DB query. The cache protects you on hits, it does nothing on misses without negative caching.

Fix: Cache the "not found" result with a short TTL.

Pitfall 6: Using a TTL as your only invalidation strategy for correctness critical data.

Mistake: Setting a 10 minute TTL on an account balance or order status and considering it "done."

Why it breaks: A user can update their order status and see the old one for up to 10 minutes. For most data this is acceptable; for correctness critical data it is a bug.

Fix: Use explicit invalidation on write. TTL is the backstop, not the mechanism.

Pitfall 7: Forgetting that is atomic but GET + SET is not.

Mistake:

Why it breaks: Another thread can acquire the lock between your GET and your SET. Two threads both see the key absent and both set it.

Fix: Always use the NX flag, it makes the check and set atomic.

Terms Used.

Cache aside (lazy loading): A caching pattern in which the application code is responsible for checking the cache on read and populating it on miss. The cache is only loaded when data is actually requested.

Read through: A pattern in which a cache layer sits between the application and the database and handles miss population automatically. The application only interacts with the cache interface.

Write through: On every write, the application updates both the cache and the database synchronously. Keeps the cache always consistent with the database at the cost of higher write latency.

Write behind (write back): The application writes to the cache only. The cache layer asynchronously flushes to the database later. Fast writes; risk of data loss on cache failure.

Cache invalidation: The act of removing or updating a cache entry when the underlying data changes. The fundamental hard problem: ensuring the cache does not serve stale data.

Staleness window: The period of time during which cached data may differ from the current database state. Bounded by TTL in TTL only invalidation; bounded by replication lag in event driven invalidation.

Cache stampede (thundering herd): When a popular key expires and many concurrent requests find a miss simultaneously, each triggering a backend query, causing a spike in database load proportional to traffic.

Per key lock: A Redis key used as a mutex to ensure only one request repopulates a cache entry at a time. Implemented with for atomic acquire with expiry.

Jittered TTL: A cache expiry time with a random offset added to prevent synchronized expiry of many related keys.

Probabilistic early recomputation (XFetch): A strategy that begins recomputing a cache value before it expires, weighted by computation cost, eliminating the miss entirely under continuous traffic.

Request coalescing (singleflight): An application layer pattern that collapses multiple concurrent identical requests into a single upstream call. The result is shared with all waiters.

Negative caching: Caching the fact that a key does not exist in the source of truth, to prevent repeated misses from hitting the database for non existent entities.

Sentinel value: A special marker stored in the cache (e.g., ) to indicate a deliberately cached negative result, distinguishable from an absent key.

Double check locking: After acquiring a lock, re checking the cache before querying the database, to avoid redundant queries when another process already warmed the key.

Going Deeper.

Cache invalidation patterns to study:
Cache aside vs. read through: the practical difference in framework design (Spring Cache, Rails caching middleware, AWS ElastiCache).
The XFetch algorithm paper (Vattani et al., "Optimal Probabilistic Cache Stampede Prevention"), a short, readable academic paper with a clean derivation of the score function.
Singleflight in Go's package, the canonical implementation of request coalescing.
The "stale while revalidate" HTTP cache directive, and how to implement the same semantics in Redis.

What to measure in your own systems:
Cache hit rate, if it is below 90% for a hot path cache, investigate key design or TTL settings.
DB query rate before and after adding caching, the delta is your cache's value.
Spike shape during cache miss events, this reveals whether stampede mitigation is working.

Bridge to L05, Memory Management and Eviction Policies:

Everything in this lesson assumed Redis had room to hold your cached keys. But Redis lives entirely in RAM, and RAM is finite. What happens when your cache fills up? Redis does not silently fail, it enforces an eviction policy that you configure, and that policy is a declaration of intent: which keys are expendable, and which must survive memory pressure? L05 opens the box on the eviction policy matrix and the reality of LRU/LFU approximation, so that "the cache is full" becomes a managed condition rather than a surprise.


Part 9. Memory Management And Eviction.

Memory Management and Eviction Policies.
The cost of speed: Redis lives entirely in RAM, and that finite resource forces you to declare, in configuration, exactly what Redis should do when it runs out, and that declaration is an architectural commitment, not a tuning knob.

Tier: Intermediate Lesson handle: Configure maxmemory with an eviction policy on a test instance, push it past the limit, and observe eviction in action, then write a paragraph on why a cache and a primary store demand opposite policy choices.

Intuition.

Imagine a whiteboard on the wall of your team's office. It's big, but it has a hard edge. When the whiteboard fills up, you have a choice: stop writing (and tell the next person "no room, sorry"), or erase something old to make space. Which thing you erase, and whether you're even allowed to erase anything, depends entirely on what the whiteboard is for.

If the whiteboard holds your team's ephemeral brainstorm notes, erasing the oldest scrawl is fine. Nobody cares. But if it holds the canonical list of every customer who has ever paid you, erasing anything without backing it up first is a disaster. The whiteboard doesn't know the difference. You have to tell it.

Redis is that whiteboard. It holds your data in RAM, fast, finite, and precious. When you set maxmemory, you draw the edge of the whiteboard. When you set, you answer the question: when we hit that edge, are we allowed to erase things, and if so, which ones?

The eviction policy is not a performance setting. It is a correctness setting. It encodes whether Redis is playing the role of a disposable cache or a durable source of truth, and picking the wrong one can silently destroy data or silently bring your application to its knees, both without a stack trace.

What's Actually Happening.

How Redis tracks memory.

Redis reports memory through the command. The numbers it gives you are layered, and each layer tells you something different:

The gap between used memory and used memory rss is fragmentation. When you delete a lot of keys, Redis frees them internally but the OS may not take those pages back immediately. A mem fragmentation ratio well above 1.0 (say, above 1.5) means the process is physically occupying much more RAM than your data actually needs, a common side effect of heavy write then delete workloads. Values below 1.0 mean Redis is using virtual memory beyond physical RAM, which is almost always a sign of trouble.

also shows maxmemory (what you configured) and maxmemory human (same, human readable). If maxmemory is 0, there is no limit, Redis will happily grow until the OS kills it with OOM.

The maxmemory limit and when it fires.

When maxmemory is set to a positive value, Redis checks memory usage before every write command. If the check shows usage at or above the limit, Redis does not immediately reject the command, it first runs the eviction cycle. The eviction cycle attempts to free enough memory to satisfy the write, then retries. If it cannot free enough (because the policy forbids eviction, or because there is genuinely nothing evictable), it returns an error to the client.

This means the limit is not a hard cliff with a clean error. It is a soft boundary that Redis tries to manage gracefully, with the policy determining how aggressive that management is.

The eviction policy matrix.

Redis provides eight eviction policies, organized along two axes: which keys are eligible and how a victim is chosen.

Eligibility axis, any key in the database is a candidate, regardless of whether it has a TTL., only keys that have an expiration set (TTL 0) are candidates. Keys without a TTL are never touched.
noeviction, no key is ever evicted. Redis returns an error on writes when the limit is hit.

Selection axis (within the eligible pool):
lru, evict the key that was least recently accessed (read or written).
lfu, evict the key that was least frequently accessed over time.
random, evict a random key from the eligible pool.
ttl, evict the key with the soonest expiration time (only meaningful for ).

Combining both axes gives you the full matrix:

policies have a subtle trap: if no keys have a TTL, Redis has nothing to evict, and it behaves exactly like noeviction, returning errors on writes, even though you chose an eviction policy. This surprises engineers who set a policy on a dataset where TTLs are inconsistently applied.

Approximate LRU and LFU: the sampling reality.

True LRU requires tracking the exact access time of every key and maintaining a sorted structure over the entire keyspace. At millions of keys, that bookkeeping cost is substantial. Redis uses approximate LRU: when an eviction is needed, it randomly samples a small pool of keys (configurable via, default 5), picks the least recently used among that sample, and evicts it.

A sample of 5 is surprisingly effective in practice. The probability that all 5 samples are "recent" keys when there are many stale ones is low. Raising to 10 makes the approximation closer to true LRU at the cost of more CPU per eviction. The Redis documentation has benchmarks showing the quality of approximation at different sample sizes, worth reading if you are tuning a latency sensitive system.

LFU works differently. It does not track exact access counts, instead, each key stores an approximate frequency counter in a compact 8 bit logarithmic representation. The counter increases on access (with decreasing probability as it grows, so it doesn't just max out) and decays over time based on a configured decay period. This decay is important: without it, a key that was accessed a million times last month but never touched since would permanently block eviction of keys accessed constantly today. LFU with decay is effectively "frequency of access recently," which is usually what you want.

The practical difference between LRU and LFU:
LRU is good when access patterns are roughly temporal, recent things are relevant, old things are not.
LFU is better when some keys are always hot regardless of when they were last touched, your product catalog home page, your most popular user profiles. LFU recognizes "this key is accessed thousands of times per hour" and protects it, even if it wasn't touched in the last few seconds.

Internal encodings: the compact representation bonus.

Redis uses different internal memory layouts depending on the size and content of a structure. Small hashes, small sets, small sorted sets, and short lists are stored in a compact "listpack" (or "ziplist" in older versions) encoding rather than the full hash table or skip list. This can cut memory usage by an order of magnitude for small structures.

You can inspect the encoding of any key with:

Common outputs:
listpack / ziplist, compact sequential encoding, used when element count and element size are below configured thresholds.
hashtable, a proper hash table, used once the structure grows past the threshold.
skiplist, used for sorted sets that have grown large.
embstr, a short string value embedded directly in the Redis object header.
raw, a full dynamic string.
int, a string value that is actually an integer, stored as the integer directly.

The thresholds that control when Redis upgrades from compact to full encoding are configurable, and so on. Keeping these thresholds generous (but not unbounded) lets you store millions of small hashes in a fraction of the RAM a naive implementation would require. Once a structure crosses the threshold, it upgrades to the full encoding and does not downgrade even if you remove elements back below the limit.

The "intent declaration" principle.

Every eviction policy choice encodes an intent about what role Redis is playing:
noeviction + careful maxmemory sizing says: "This is a primary data store. We will never silently lose a write. If we run out of room, we want an error immediately so we can alert and scale, not quiet data loss."
or says: "This is a cache. All data is reconstructable from the source of record. Evicting anything when memory is tight is acceptable, the cache will repopulate on the next miss."
or says: "This instance holds a mix of cached data (with TTLs) and permanent data (without TTLs). Evict only the cached stuff; never touch the permanent keys."
says: "When under pressure, help things that are almost expired over the finish line, evict the soonest to expire keys first. Useful when you want TTL expiration to be aggressive under load."

The common mistake is inheriting a default policy without thinking about it. Many Redis distributions default to noeviction. This is the safest default, it never loses data silently, but it means your cache will start returning errors to clients once it fills up, which is often worse than evicting some old cache entries.

The Workflow (copy this).

This procedure sets up a memory capped Redis instance, fills it past capacity, and lets you watch eviction happen. You need a local Redis installation or Docker.

1. Start a memory limited Redis instance

Using Docker (recommended for a clean experiment):

The disables persistence so memory behavior is clean. is small enough to fill quickly.

2. Open a redis cli session and confirm the config

Inside redis cli:

3. Inspect the baseline memory report

Note used memory human, used memory rss human, and mem fragmentation ratio. With an empty instance they will be small.

4. Load data past the limit

Exit redis cli and run this from the shell, it writes 100,000 keys of roughly 100 bytes each (about 10 MB of data):

If you don't have Python handy, use a simple shell loop (slower):

5. Check memory again and look for eviction stats

In, look for:

This is the cumulative count of keys Redis has evicted. If it is nonzero, eviction has fired. The used memory human should be hovering near your maxmemory limit rather than growing indefinitely.

6. Check what's left

The total key count will be less than what you wrote, because eviction has pruned it.

7. Now switch to noeviction and observe the error

If memory is at the limit, you will see:

This is what noeviction looks like in practice. It is an explicit error, not a silent drop. That is the correct behavior for a primary store.

8. Inspect an encoding

Add enough fields to cross the listpack threshold and watch it upgrade:

Produce the Artifact.

After running the experiment above, write a short paragraph (150, 250 words) answering this prompt:
"You are the engineer reviewing the Redis configuration for two services: (1) a session token cache that can lose data on memory pressure without user impact beyond a re login, and (2) a payment pending store that tracks which transactions are awaiting confirmation and whose loss would cause double charges or dropped payments. What eviction policy do you set for each, and why? What does each choice commit you to operationally?"

Your paragraph should reference:
The specific policy name for each service
The semantic meaning of that choice (what you are declaring about the data)
The operational consequence (what happens at the limit, and what you need to do about it)

Example skeleton (fill in your reasoning):

This is the artifact. Write it yourself. The act of completing it forces the key insight of this lesson: the policy is not a performance dial, it is a correctness commitment.

Pitfalls.
Leaving maxmemory unset in production.

Mistake: Running Redis without a maxmemory limit. Redis will grow to consume all available RAM, trigger the OS OOM killer, and the process dies, taking all in memory data with it.

Fix: Always set maxmemory to a value that leaves headroom for the OS and other processes. A common rule of thumb is to not exceed 75, 80% of total system RAM, and to monitor used memory rss (not just used memory) because fragmentation can push RSS higher than you expect.
Choosing volatile on a dataset without TTLs.

Mistake: Setting thinking Redis will evict stale data, but forgetting that most (or all) of the keys have no TTL set. The eligible pool is empty, so Redis falls back to noeviction behavior and starts returning OOM errors, despite you having chosen an eviction policy.

Fix: Either use if you want any key eviction, or ensure that all cache tier keys are written with a TTL so they are eligible under policies.
Mixing cache and primary store in one Redis instance with one policy.

Mistake: Running session cache keys and canonical user profile keys in the same Redis database, then setting. Under memory pressure, Redis might evict a canonical user profile, data you thought was permanent, because it happened to be the least recently accessed.

Fix: Separate concerns into separate Redis instances (or at minimum separate databases, though policies apply per instance, not per database). Or use and ensure only cache tier keys carry TTLs.
Ignoring mem fragmentation ratio.

Mistake: Seeing used memory well below maxmemory and assuming you have headroom, while used memory rss is actually near or above it, meaning the OS is already under memory pressure from the Redis process.

Fix: Monitor mem fragmentation ratio in your metrics pipeline. A ratio consistently above 1.5 may warrant restarting Redis (which causes defragmentation on reload), or enabling the active defragmentation feature ( in config) if your Redis version supports it. Always use RSS as the more conservative memory figure for capacity planning.
Treating eviction count as a performance metric, not a data loss signal.

Mistake: Dashboarding evicted keys as a throughput metric and not alerting on it for a service that uses Redis as a primary store.

Fix: For caches, is normal. For primary stores with noeviction, evicted keys should always be zero, if it is not, your policy is misconfigured. Alert on any nonzero eviction for primary store Redis instances.
Over tuning maxmemory samples without profiling.

Mistake: Raising to a high value (e.g., 20, 30) across all instances to get "closer to true LRU" without measuring the CPU cost of eviction cycles.

Fix: Benchmark first. The default of 5 samples is well chosen for most workloads. Raising to 10 is a reasonable first step if you see poor eviction quality. Beyond 10, the marginal improvement in LRU accuracy is small, and you are burning CPU on every eviction cycle.
Crossing the listpack threshold accidentally.

Mistake: Storing small hashes as user objects and keeping memory low with listpack encoding, then adding one more field per object (perhaps a new feature flag) that pushes every hash above the element threshold, triggering mass upgrade to hashtable and doubling memory overnight.

Fix: Understand your encoding thresholds  and verify that your typical object sizes stay comfortably below them. If a new field would push objects across the threshold, consider whether it belongs in Redis at all, or whether the threshold should be raised in concert with a memory capacity review.

Terms Used.

maxmemory
A Redis configuration directive that sets the upper bound on memory Redis will use for data. When set to 0, no limit is enforced. When set to a positive byte count, Redis enforces this limit by running eviction before writes.

The configuration directive that determines Redis's behavior when maxmemory is reached. It selects both the eligible pool (allkeys, volatile, or none) and the victim selection strategy (lru, lfu, random, ttl).

noeviction
An eviction policy under which Redis never silently removes a key. Instead, write commands return an OOM error when the memory limit is reached. The correct choice for any Redis instance that holds data that cannot be silently lost.

/
Eviction policies that consider every key a candidate for eviction, using least recently used or least frequently used selection respectively. Appropriate for pure cache workloads where all data is reconstructable.

/ / /
Eviction policies restricted to keys that have an expiration set. Keys without a TTL are protected from eviction under these policies. Appropriate for mixed instances that hold both ephemeral cache data and permanent data.

Approximate LRU
Redis's implementation of LRU eviction, which samples a configurable number of random keys  and evicts the least recently used among that sample, rather than maintaining a full sorted access history. Efficient and effective in practice.

LFU (Least Frequently Used)
An eviction strategy that tracks how often a key is accessed over time, using an approximate logarithmic counter with time based decay. Protects persistently hot keys that LRU would evict after a brief quiet period.

Configures how quickly LFU access frequency counters decay toward zero over time. Prevents old, once popular keys from permanently occupying the "high frequency" bucket when they are no longer active.

used memory
The byte count of memory allocated by the Redis allocator for your data and internal structures. Does not include OS level fragmentation overhead.

used memory rss
The byte count of physical memory the OS has assigned to the Redis process (Resident Set Size). This is the number that matters for OS level capacity planning.

mem fragmentation ratio
The ratio of used memory rss to used memory. A ratio well above 1.0 indicates fragmentation (the process occupies more physical memory than the data needs). A ratio below 1.0 indicates Redis is using swap.

evicted keys
A cumulative counter reported in showing how many keys Redis has evicted since startup. Nonzero for caches under pressure; should be zero for primary stores.

listpack (ziplist)
A compact sequential memory encoding used by Redis for small hashes, small sets, small sorted sets, and short lists. Stores data in a flat byte array rather than a hash table or linked list, dramatically reducing per element overhead. Redis upgrades a structure from listpack to a full encoding when it exceeds configured size or element count thresholds.

A Redis command that returns the internal memory encoding of a key's value. Useful for verifying that small structures are using compact encodings and for diagnosing unexpected memory growth.

Active defragmentation (activedefrag)
A Redis feature (when enabled) that incrementally defragments memory in the background, moving data to reduce the gap between used memory and used memory rss. Trades CPU cycles for lower fragmentation.

Going Deeper.

Benchmark your eviction policy. Load a representative dataset into a staging Redis instance, cap it at a realistic maxmemory, and drive traffic through it. Watch evicted keys and cache hit rates (if you are tracking them in your application) to see whether LRU or LFU better matches your access pattern. LFU almost always wins on workloads with a hot minority of keys; LRU is simpler and fine when access is broadly temporal.

Explore the memory overhead of encoding thresholds. Use and on representative objects before and after threshold adjustments. returns the byte cost of a single key including its metadata, and it is the most direct tool for measuring the memory impact of encoding decisions.

Read the Redis source comments on approximate LRU. The implementation is in evict.c and is remarkably readable. Understanding how the pool based approximation works builds genuine intuition for why the default sample size is good enough.

Study, the command that returns the LFU access frequency counter for a key. Watching it change as you access keys repeatedly and then stop is the clearest possible demonstration of logarithmic increment with time decay.

Set up memory alerting. Before moving on, wire used memory rss and evicted keys into your monitoring system (Prometheus redis exporter is the standard path). The next lesson on persistence is only useful if you know when you are about to lose data, and the moment used memory approaches maxmemory is exactly when you need to know.

Bridge to L06, Persistence: Eviction is about what Redis drops from RAM under pressure. Persistence is about what survives at all when the process exits or the machine reboots. The two concerns are orthogonal but interact: an instance under heavy memory pressure may be snapshotting or appending to a log at the same moment it is evicting keys, understanding both mechanisms lets you reason about what state is truly durable versus what is merely in RAM.


Part 10. Persistence Rdb And Aof.

Persistence: RDB Snapshots and AOF Logs.
Durability on a RAM budget: Redis can survive a crash, but the guarantees are bounded, and you must choose them deliberately.

Tier: Intermediate Lesson handle: Run an instance with RDB only, kill it mid flight and observe the data loss window, then switch on AOF with everysec and repeat, quantify the difference in worst case data loss and document the throughput cost.

Intuition.

Redis lives in RAM. RAM forgets everything the moment power disappears. That statement sounds fatal for any serious workload, but Redis has shipped persistence mechanisms for years, and most production deployments use at least one of them. The question is not whether Redis can persist but how much loss you are willing to tolerate and at what throughput cost.

Here is the sharpest analogy for the two mechanisms:

RDB (Redis Database file) is like a photograph. Every so often, someone walks into the room and takes a photograph of every object on every shelf. The photo is compact and self contained. If the room burns down, you restore from the last photo. Everything that changed after the shutter clicked is gone. The older the photo, the more you lose.

AOF (Append Only File) is like a running journal. Every command that mutates state gets written to the end of a logbook. If the room burns down, you restore by replaying every page from the beginning. The journal can be almost perfectly current, the last entry might be one second old, or even less, but it is verbose and slow to replay on a large dataset.

Neither mechanism is a WAL backed relational database. PostgreSQL flushes a write ahead log to disk before telling the client the transaction committed; the client knows the data is durable before the acknowledgement arrives. Redis, in its default and most common configurations, acknowledges writes to the client before fsync completes. The gap between acknowledgement and guaranteed durability is the window in which a crash causes data loss. How wide that window is depends entirely on which persistence mode you configured.

Understanding persistence in Redis is really about understanding that gap and making an explicit, informed choice about its size.

What's Actually Happening.

RDB: Fork, Snapshot, Done.

When Redis produces an RDB file it uses a Unix fork call to create a child process that is an exact copy of the parent's memory. The child writes the snapshot to disk while the parent continues serving clients. This sounds like a miracle, the parent never pauses, but the miracle has a cost.

Copy on write (CoW) is what makes fork safe. The OS marks every memory page as shared between parent and child. When the parent writes to a page (which it does constantly, because clients keep sending commands), the OS copies that page before the parent modifies it, so the child's view of memory stays frozen at the moment of the fork. The child sees a consistent snapshot. The parent sees the real data.

The CoW cost shows up in two ways:
Memory spikes. In the worst case, every page written during the snapshot, the working set doubles. On a 10 GB dataset with a write heavy workload, you can briefly need 20 GB of physical memory. If the OS runs out of memory, the OOM killer visits Redis. You can lose the entire dataset.
Latency spikes on the fork itself. The fork call itself takes time proportional to the process's virtual memory size because the kernel must copy the page table. On a heavily loaded, memory rich instance this can pause the parent for tens to hundreds of milliseconds. This is the fork latency you see in under latest fork usec.

RDB files are triggered in three ways:
BGSAVE, you send this command manually; Redis forks and writes in the background.
SAVE, synchronous, blocking; never use in production.
save config directives, automatic background saves triggered when a threshold of writes accumulates within a time window.

The save directives in redis.conf look like:

Multiple lines stack as OR conditions: Redis saves when any threshold is satisfied. In practice, a write heavy production system will typically trigger on the sixty second rule. The data loss window is therefore up to sixty seconds of mutations, every write between the last snapshot and the crash disappears.

To disable RDB entirely, comment out all save lines or add.

The RDB file is a compact binary format. It stores the key value pairs directly, not the commands that produced them. On restart, Redis loads the file into memory in one pass. Restoring even a multi gigabyte RDB is typically faster than replaying a comparable AOF log.

AOF: The Append Only Log.

AOF records every write command as it arrives in RESP (Redis Serialization Protocol) text format and appends it to a file. On restart, Redis replays the file from the beginning to reconstruct state.

The critical configuration knob is appendfsync, which controls when the OS is asked to flush the write buffer to the physical disk:

always is almost never the right choice. The throughput collapse is dramatic: a spinning disk might handle a few hundred fsync calls per second; a 10,000 req/s Redis instance running will fall to hundreds of req/s.

everysec is the pragmatic default for most teams. A background thread calls fsync once per second. In the one second window between fsyncs, the data sits in the OS page cache. A crash during that window loses at most one second of writes. For the vast majority of use cases, caches, session stores, leaderboards, rate limiters, this is an acceptable tradeoff.

no essentially delegates durability to the OS. This is appropriate only when you are using AOF primarily to speed up restart (replaying an in sync log is faster than cold loading from an RDB under some workloads) and you accept OS level flush intervals for your durability guarantee.

AOF Rewrite (Compaction).

AOF files grow without bound. A key that was SET a million times has a million lines in the log, but only the last SET matters for reconstruction. AOF rewrite (compaction) addresses this: Redis forks a child process that walks the current dataset in memory and writes a minimal, equivalent log. The parent continues appending to a rewrite buffer during this process; when the child finishes, the parent atomically replaces the old AOF with the new compact one and appends the buffered commands.

Rewrite is triggered by:
BGREWRITEAOF command (manual)
Automatic trigger when the AOF file grows beyond and has grown by more than since the last rewrite.

Rewrite carries the same fork + CoW cost as RDB. On a large, write heavy instance you can have both an RDB background save and an AOF rewrite in flight simultaneously, two forked children, potentially doubling memory twice over. Redis will refuse to run both simultaneously (it queues the second one), but you still need to plan memory headroom for the one that runs.

Using Both Together.

Redis can run RDB and AOF simultaneously. When both are enabled and Redis restarts, it uses the AOF file (because AOF is more current). RDB serves as a warm backup: if the AOF file is corrupted, you can fall back to the RDB. This combination is the most common production configuration:

This gives you:
Up to one second of data loss (governed by AOF everysec)
A compact binary recovery file (RDB) that can be copied off box for point in time backups
Reasonably fast restart (AOF replay is bounded by rewrite keeping the file trim)

Restart and Restore Semantics.

When Redis starts:
If AOF is enabled and the AOF file exists, Redis loads from AOF (replaying every command).
If AOF is disabled but an RDB file exists, Redis loads from RDB.
If neither exists, Redis starts with an empty dataset.

AOF wins over RDB whenever both are present, because it is always the more current record.

AOF replay is sequential and single threaded. A large, unrewritten AOF can take minutes to replay. This is why matters for production: a well tuned instance keeps the AOF lean enough that restarts are fast.

If the AOF file is partially written at the end (the write was interrupted mid command by a crash), Redis detects the truncation. With (the default in recent Redis versions), the AOF file begins with an embedded RDB snapshot followed by only the incremental command log since the last rewrite, this makes both the rewrite and the replay faster.

The Workflow (Copy This).

This procedure walks you through observing data loss with RDB only, then measuring the improvement from AOF.

Phase 1: RDB Only Baseline.

Step 1, Start Redis with RDB only config.

Create a working directory and a minimal config:

Step 2, Populate data and record a baseline.

Step 3, Write more data, then crash before the next snapshot.

Step 4, Restart and measure the loss.

Every key written after the last BGSAVE is gone. In this test the loss window was however many seconds elapsed between the forced BGSAVE and the kill. In production with automatic and no manual BGSAVE, the maximum loss is 60 seconds of writes.

Step 5, Stop and clean up.

Phase 2: AOF with everysec.

Step 6, Start Redis with AOF enabled.

Step 7, Repeat the same write pattern.

Step 8, Restart and measure.

With everysec, you lose at most one second of writes, roughly the commands that arrived in the OS write buffer when the crash happened. In a tight loop writing 10,000 keys sequentially, you might lose the last hundred to a few hundred keys at worst.

Step 9, Measure throughput cost.

You will see a noticeable throughput increase with no, the OS is never asked to flush. The everysec overhead varies by hardware, but expect anywhere from a few percent to 20 30% reduction compared to no on IO bound systems. On NVMe storage the gap narrows considerably.

Step 10, Enable both RDB and AOF and observe coexistence.

The output tells you:
rdb last bgsave status, whether the last snapshot succeeded
aof enabled, 1 if AOF is on
aof current size, bytes in the current AOF file
aof rewrite in progress, 1 during a background rewrite
aof last rewrite duration sec, how long the last rewrite took

Produce the Artifact.

Below is a commented redis.conf snippet for a production instance that needs durability without the cost of always:

Your task: Fill in the blanks for your specific context:
What is the maximum data loss your use case tolerates? Map it to an appendfsync policy.
What is your available memory headroom? Is it at least 50% of your working set for CoW safety during BGSAVE?
Where does the RDB file go for off instance backup? Add a cron to copy it to S3 or equivalent.
What alert will fire if rdb last bgsave status becomes err or aof last bgrewrite status becomes err? Add it to your monitoring.

Pitfalls.
Assuming "appendonly yes" means no data loss.

still loses up to one second. can lose 30+ seconds (whatever the OS page cache holds). Only approaches zero loss, and it trades throughput for that guarantee. Be explicit with your team about which policy is running.

Fix: Document your appendfsync setting next to the data loss SLA for every Redis instance. Review it when the use case changes.
Running out of memory during BGSAVE or AOF rewrite.

The CoW mechanism means memory consumption can spike toward double the working set when a write heavy workload runs during a background save. On a system with no headroom, the OOM killer may terminate Redis.

Fix: Provision at least 1.5x your peak working set as physical RAM. Monitor mem allocator active and used memory rss under. Set maxmemory below physical RAM so you retain OS overhead. Never run an eviction policy of noeviction on an instance where CoW spikes can push you over physical RAM.
Ignoring the fork latency spike.

The fork call pauses Redis proportionally to virtual memory size. On a large instance (many gigabytes) this can be hundreds of milliseconds, long enough to trigger client timeouts.

Fix: Monitor latest fork usec via. If it climbs into the tens of milliseconds, investigate whether you can reduce the working set, move to a replica for BGSAVE, or use Redis's replica based persistence pattern (below).
Using SAVE instead of BGSAVE in production.

SAVE is synchronous. It blocks the main thread and refuses all client commands until the snapshot completes. For any non trivial dataset this is a multi second or even multi minute outage.

Fix: Never call SAVE in production scripts. Always use BGSAVE. Tooling that calls SAVE (older versions of some backup scripts) should be updated.
Letting the AOF grow without rewrite.

An unrewritten AOF that has accumulated weeks of mutations will replay slowly on restart, potentially for many minutes on a large dataset. This extends your recovery time objective (RTO) severely.

Fix: Ensure and are configured. Check aof current size regularly. If it is large relative to used memory, trigger a manual BGREWRITEAOF.
Treating an AOF truncation error as data corruption and deleting the file.

After a crash, Redis may refuse to start because the AOF file ends with a partial write. The default behavior with is to accept the truncated file (discarding the partial command at the end). With, Redis refuses to start and asks you to intervene manually.

Fix: Keep for most workloads. If you need strict integrity, set it to no and add runbook steps for the recovery tool.
Offloading persistence to a replica without understanding the failure modes.

A common pattern is to disable persistence on the primary (for maximum throughput) and enable it on a replica. This is valid, but if the primary crashes and the replica has not replicated all writes yet, those writes are lost. If Sentinel promotes the replica, you may also get a split brain period where clients still write to the old primary.

Fix: Understand your replication lag (master repl offset vs slave repl offset in ). Use this pattern only when you accept the replication lag loss window, and ensure Sentinel is configured to demote the crashed primary from DNS before clients reconnect.
Confusing "Redis persisted it" with "Redis durably committed it".

After, Redis replies. At that moment, the command may be in the AOF write buffer in OS memory, not yet fsynced. A power outage at that instant loses the write even though Redis returned success.

Fix: This is not a bug; it is the design. Match your appendfsync policy to your durability requirement. If a specific operation absolutely cannot be lost, use or accept a stronger tool (a relational database with synchronous WAL flush).

Terms Used.

RDB (Redis Database file)
A compact binary snapshot of the entire dataset at a point in time. Produced by a forked child process. Fast to restore; lossy between snapshots.

AOF (Append Only File)
A sequential log of every write command in RESP text format. Replayed on restart to reconstruct state. More current than RDB; slower to restore on large datasets without rewrite.

BGSAVE
The command that triggers a background RDB snapshot by forking a child process. The parent continues serving clients while the child writes.

fork
A Unix system call that creates an exact copy of the calling process. Redis uses it to produce a consistent in memory snapshot without blocking clients.

Copy on write (CoW)
The OS mechanism that allows the parent and child processes to share memory pages after a fork until either one modifies a page, at which point the OS makes a private copy. Enables non blocking snapshots but causes memory spikes under write pressure.

appendfsync
The redis.conf setting that controls how often Redis calls fsync on the AOF write buffer. Values: always, everysec, no.

fsync
A system call that flushes OS page cache writes to durable storage. The cost of fsync dominates the throughput penalty of.

AOF rewrite (BGREWRITEAOF)
A background compaction of the AOF file. Redis forks a child that walks the current dataset and writes a minimal equivalent log, then atomically replaces the old AOF.

aof use rdb preamble
A config flag that stores the AOF in a hybrid format: an embedded RDB snapshot at the head, followed by only the incremental command log since the last rewrite. Speeds up both rewrite and replay.

LASTSAVE
A Redis command that returns the Unix timestamp of the last successful RDB save. Useful for computing the current data loss window.

OOM killer
The Linux out of memory killer, which terminates processes when physical memory is exhausted. A primary danger during BGSAVE CoW spikes on under provisioned instances.

RTO (Recovery Time Objective)
The maximum acceptable time to restore service after a failure. AOF replay time and RDB load time directly affect RTO.

RPO (Recovery Point Objective)
The maximum acceptable age of recovered data after a failure, i.e., how much data loss is tolerable. appendfsync policy is the primary RPO control in Redis.

Going Deeper.

What to study next:
Replica based persistence: Run persistence on a replica rather than the primary to eliminate the fork latency tax from the write critical path. Read the Redis replication documentation to understand WAIT and the replication offset, which let you reason precisely about how stale the replica can be.
and: Command line tools bundled with Redis for inspecting and repairing damaged persistence files. Know these exist before you need them in an incident.
Backup cadence vs. eviction interaction: Lessons 3 and 5 established that keys expire and are evicted. An RDB snapshot taken after aggressive eviction may not contain all the data you think it does. Audit your eviction policy alongside your backup cadence.
Cloud managed Redis and persistence: Services like ElastiCache, Redis Cloud, and Upstash handle persistence differently (some require specific tiers for AOF, some disable it entirely on certain instance types). Verify persistence behavior explicitly in managed environments; do not assume it mirrors a self hosted configuration.

Bridge to Lesson 7, Atomicity: Transactions, Pipelining, and Lua Scripting:

You now understand that Redis serializes all commands through a single thread and that persistence is a background concern separate from command execution. Lesson 7 builds on the single threaded model to explain what "atomic" actually means when you need to compose multiple commands into one indivisible unit, and why pipelining, and Lua scripts are three very different answers to that problem.


Part 11. Atomicity Transactions And Lua.

Atomicity: Transactions, Pipelining, and Lua Scripting.
Composing operations correctly: Redis is single threaded, so per command atomicity is free, but multi step correctness requires understanding three very different tools.

Tier: Advanced Lesson handle: Implement an atomic "reserve one inventory unit if available" operation both as a WATCH/MULTI/EXEC retry loop and as a Lua script, then argue which you'd ship and why under contention.

Intuition.

Picture a coat check room with exactly one attendant. Because there is only one person behind the counter, no two guests can be served simultaneously, each transaction happens one at a time, in strict order. That is Redis. Every command you send is processed completely before the next one begins. No two commands ever interleave. This is where Redis gets its per command atomicity for free: the single threaded model is the guarantee.

Now imagine you need to do two things in sequence: check whether a coat hook is free, then hang a coat on it. If you are the only guest, no problem, you check, you hang, done. But if fifty guests all rush the counter at the same moment, the attendant still serves them one at a time, but your "check" and your "hang" are two separate visits to the counter. Another guest's coat could go on that hook between your two trips.

This is the multi step problem Redis presents to every application that needs to read, decide, and then write based on the result. The single threaded model guarantees each individual command is safe, but it says nothing about what happens between commands.

Redis gives you three tools to address this:
Pipelining, Bundle multiple commands into a single network trip. Faster, but the server still executes them one by one and other clients can slip commands in between yours.
MULTI/EXEC transactions, Queue a batch of commands and execute them as an uninterruptible block. No other client's commands can land in the middle. But if your logic is wrong, Redis will not roll back.
Lua scripting (EVAL/EVALSHA), Run arbitrary code inside the server itself. The entire script executes atomically. This is the closest Redis gets to a stored procedure.

Each tool solves a different problem. Confusing them, especially mistaking pipelining for atomicity, is one of the most common production bugs in Redis backed systems.

What's Actually Happening.

The single threaded event loop.

Redis processes commands on a single OS thread running an event loop. When a command arrives, it runs to completion before the loop picks up the next one. This means:
is atomic. Nobody can observe it half done.
is atomic. Read increment write is one indivisible operation.
followed by is not atomic. They are two separate events in the loop, and other clients execute between them.

The event loop is also why long running operations are dangerous: anything that takes 50 ms blocks every other client for 50 ms. This will matter a great deal when we get to Lua.

Pipelining: a transport optimization, not atomicity.

When your application sends commands to Redis, each round trip carries latency. On a local network that might be sub millisecond; across a data center or a cloud region it can be several milliseconds per command. If you issue 100 commands one at a time, you pay that round trip cost 100 times.

Pipelining batches multiple commands into a single write to the socket and reads all the responses back together. From the network's perspective, it is one round trip. From the server's perspective, the commands still arrive in order and execute one at a time, interleaved with any other client's commands that happen to arrive in the same window.

Pipelining does not prevent this. It only reduces the time between Client A's commands, making the window smaller. On a busy server it is still possible, and in a correctness critical path "smaller window" is not the same as "no window."

Use pipelining when: you have a batch of independent writes or reads that do not depend on each other's results and you want to reduce round trip overhead. Do not use it to enforce ordering guarantees between logically related commands.

MULTI/EXEC: the transaction block.

MULTI opens a transaction. Every subsequent command is queued, not executed, the server responds with QUEUED for each one. EXEC flushes the queue and executes all commands atomically: no other client's commands can land between them.

The responses come back as an array, one entry per queued command.

Two important things MULTI/EXEC does not do:

1. It does not roll back on runtime errors. If DECR succeeds but LPUSH fails (for example, because the key holds the wrong type), the DECR is already committed. The transaction is not unwound. Redis will tell you each command's result in the response array, but it is your responsibility to detect and handle failures.

2. It cannot make decisions inside the block. You cannot say "if the result of DECR is negative, do not execute LPUSH." The commands are queued before any of them run. You have no way to branch based on a result you have not seen yet.

This is the fundamental limitation: MULTI/EXEC is good for "execute this fixed set of commands without interruption," but it cannot implement conditional logic.

WATCH: optimistic locking for the check then act pattern.

WATCH is the mechanism that makes conditional multi step operations possible with MULTI/EXEC. It implements optimistic locking: you tell Redis to watch one or more keys, and if any watched key is modified before you call EXEC, the entire transaction is aborted, EXEC returns nil instead of a result array.

The pattern:

Your application checks whether EXEC returned nil. If it did, someone else modified the key between your GET and your EXEC, and you retry the whole loop from the WATCH.

This is a check and set (CAS) pattern, and the semantics are optimistic: you assume the key probably will not be modified during your brief window, you proceed, and you only detect and retry on conflict. Under low contention this works well. Under high contention, many clients simultaneously trying to reserve the same inventory item, you get a retry storm: all clients see each other's writes, abort their transactions, and immediately try again.

DISCARD cancels a transaction in progress and clears any WATCHed keys. Always call DISCARD on your error paths if you opened a MULTI block.

Client B's write between A's GET and EXEC voids A's transaction, EXEC returns nil instead of running the queued commands.

Lua scripting: true atomic multi key logic.

EVAL runs a Lua script inside Redis. While the script is executing, the event loop does not process any other commands. The script sees a consistent snapshot of the data and its writes are immediately visible to the next command after EVAL returns.

The script takes two key arguments  and one additional argument. The separation between KEYS and ARGV is not just convention, in cluster mode, Redis uses the KEYS list to determine which slot the command belongs to, and all KEYS must map to the same slot (more on this in L09).

What you get with Lua that you cannot get with MULTI/EXEC:
Conditional logic: you can read a value and branch on it.
Computed writes: you can do arithmetic on values and write the result.
True atomicity across multiple keys: the entire script runs without interruption.

The tradeoff: scripts block every other client for their entire duration. A script that takes 10 ms delays every other command by 10 ms. This is not a distributed lock, it is a global pause. Lua scripts in Redis must be fast. If your script does significant computation or iterates over large data structures, you are creating latency spikes for everyone sharing that Redis instance.

EVALSHA: caching compiled scripts.

Every time you call EVAL, Redis has to parse and compile the Lua source. For scripts called thousands of times per second, this overhead adds up.

compiles a script once and returns its SHA1 digest. EVALSHA then executes it by digest:

In practice, your application should attempt EVALSHA first, catch the NOSCRIPT error (which means the script is not cached, usually after a Redis restart or flush), and fall back to EVAL. Many Redis client libraries handle this automatically.

Redis Functions (the modern alternative).

Redis introduced a Functions API as a more structured replacement for raw EVAL. Functions are named, belong to libraries, and survive. For new code on a recent Redis version, Functions are worth evaluating. The underlying execution model is the same, Lua, single threaded, blocking, but the operational story (deployment, replication, persistence of the script itself) is cleaner. This lesson focuses on EVAL/EVALSHA because you will encounter it in existing systems; check the current Redis documentation for the Functions API.

The Workflow (copy this).

This workflow builds the inventory reservation operation twice.

Step 1: Set up the test state.

Step 2: Implement with WATCH/MULTI/EXEC.

Write this as application code (shown in pseudocode; translate to your language):

Test it from redis cli:

Then verify:

Simulate a conflict: open two redis cli sessions. In session A, run WATCH and GET. Before running MULTI/EXEC in A, modify the key from session B with. Now run MULTI/EXEC in A, EXEC will return nil.

Step 3: Implement with Lua.

Load and call it:

Or load first, then call by SHA:

Verify:

Step 4: Stress test both approaches mentally.

Run ten concurrent reservations against a stock of 1. With WATCH/MULTI/EXEC, nine of the ten will conflict and retry. With Lua, the first script to execute wins, the rest return 0 immediately, no retry, no thundering herd.

Produce the Artifact.

Below is the skeleton to fill in for your own language. Replace the TODO comments.

Fill in TODO sections for your language of choice, and swap in realistic item and order identifiers from your actual domain.

Pitfalls.

Pitfall 1: Treating pipelining as a transaction.

Mistake: Batching a read and a conditional write in a pipeline and assuming they execute together.

Fix: Pipelining is a network optimization. Use MULTI/EXEC or Lua for atomicity. If you need the result of the GET to decide whether to DECR, you cannot use a pipeline for both.

Pitfall 2: Assuming MULTI/EXEC rolls back on error.

Mistake: Catching an EXEC failure and assuming the partially executed transaction was undone.

Fix: Understand that MULTI/EXEC has no rollback. Syntax errors (commands misspelled before EXEC) cause the whole transaction to be discarded. Runtime errors (wrong type, etc.) cause only that command to fail; the others run. Design your command sequences so partial execution is safe, or use Lua where you can handle errors yourself.

Pitfall 3: WATCH/MULTI/EXEC retry storms under high contention.

Mistake: Using WATCH based optimistic locking for a key that many clients contest simultaneously.

Under high contention, most clients will have their transactions aborted. Each retry re reads the key and tries again, creating a feedback loop where contention causes retries which cause more contention. This is a thundering herd in slow motion.

Fix: For correctness critical operations on hot keys (flash sales, limited inventory), prefer a Lua script. The script executes without the possibility of a conflict abort, the first caller wins, the rest immediately learn the result. No retries needed.

Pitfall 4: Writing long or slow Lua scripts.

Mistake: Doing expensive computation inside a Lua script, iterating over thousands of keys, making many redis.call invocations in a loop, or doing heavy string processing.

Fix: Keep scripts short and bounded. If you need to process a large set, do it in application code with SCAN and pipeline individual writes. If a script must iterate, ensure the data size is hard capped. As a rule of thumb, a Lua script should complete in single digit milliseconds at most.

Pitfall 5: Forgetting UNWATCH after a read only decision.

Mistake: Calling WATCH, reading the key, deciding not to proceed, but forgetting to call UNWATCH. The watch stays active on the connection until EXEC or DISCARD is called, or the connection is closed. If your connection is pooled and reused, the next user of that connection inherits a stale watch.

Fix: Always call UNWATCH (or DISCARD if inside a MULTI block) when aborting early. Many Redis client libraries expose a pipeline context manager that handles this automatically, use it.

Pitfall 6: Using WATCH across separate connections in a pool.

Mistake: Calling WATCH on one connection from the pool, then performing the subsequent GET and MULTI/EXEC on a different pooled connection.

WATCH is connection scoped. The watch state lives on the socket. If your connection pool hands you a different connection between WATCH and EXEC, the WATCH did nothing.

Fix: Pin the entire WATCH becomes GET becomes MULTI/EXEC sequence to a single connection. Most client libraries offer a pipeline or watch context that does this; use that rather than calling commands on the pool directly.

Pitfall 7: EVALSHA without a NOSCRIPT fallback.

Mistake: Caching the SHA at application startup and calling EVALSHA forever, never handling NOSCRIPT.

Redis clears its script cache on restart and when is called. If you only ever call EVALSHA, you will get NOSCRIPT errors after any of these events and your application will break.

Fix: Catch NOSCRIPT errors, fall back to EVAL (which also reloads the script into cache), and update your stored SHA. The code skeleton above shows this pattern.

Pitfall 8: Mixing KEYS and ARGV incorrectly in cluster mode.

Mistake: Putting key names in ARGV, or putting non key arguments in KEYS.

In cluster mode, Redis uses the KEYS list to determine which slot the script must run on. If your actual keys are in ARGV, Redis cannot validate slot locality and may route the command to the wrong node, causing errors.

Fix: Always put key names in KEYS and everything else in ARGV, even in standalone mode. This makes your scripts cluster safe from the start. All KEYS must map to the same hash slot; use hash tags (e.g., and ) to force co location when needed.

Terms Used.

Pipelining
Batching multiple Redis commands into a single network write to reduce round trip overhead. A transport optimization only; does not provide atomicity between commands.

MULTI / EXEC
The Redis transaction primitives. MULTI opens a transaction block; subsequent commands are queued with QUEUED responses. EXEC executes all queued commands as an uninterruptible block. No rollback on runtime errors.

DISCARD
Cancels an open MULTI block and clears all watched keys on the connection. The safe exit path when aborting a transaction.

WATCH
Optimistic locking primitive. Tells Redis to monitor one or more keys; if any watched key is modified before EXEC, the transaction is aborted and EXEC returns nil.

Check and set (CAS)
A concurrency pattern: read a value, compute a new value, write it back only if the original has not changed. WATCH enables CAS on Redis keys.

WatchError (client side)
The exception most Redis client libraries raise when EXEC returns nil due to a WATCH conflict. The signal to retry the loop.

Optimistic locking
A concurrency strategy that assumes conflicts are rare, proceeds without holding a lock, and detects and retries on conflict. Contrasted with pessimistic locking (hold a lock before reading).

EVAL
Execute a Lua script inside the Redis server. Takes the script source, the number of key arguments, the key arguments (KEYS), and any additional arguments (ARGV). The script runs atomically.

EVALSHA
Execute a previously loaded Lua script by its SHA1 digest, avoiding repeated parse and compile overhead.

SCRIPT LOAD
Compile a Lua script and cache it in Redis's script cache, returning the SHA1 digest for use with EVALSHA.

NOSCRIPT
The error Redis returns from EVALSHA when the requested script is not in the cache. Triggers the EVAL fallback.

redis.call vs redis.pcall
Inside a Lua script, raises a Lua error on Redis command failure (propagating it as a script error). returns the error as a Lua table, letting you handle it inside the script.

Redis Functions
A newer Redis feature providing named, library organized Lua entry points that persist across restarts. The operational successor to raw EVAL/EVALSHA for new deployments.

Hash tag
A substring of a Redis key enclosed in (e.g., ). Redis Cluster uses only the hash tagged portion to compute the key's slot, enabling multiple keys to be forced to the same slot.

Single threaded event loop
Redis's core execution model: one thread processes commands sequentially. Provides per command atomicity for free but means any blocking operation (slow script, KEYS, etc.) delays all clients.

Going Deeper.

Understand the limits of what you built. The Lua script above is correct for a single Redis instance. On a Redis Cluster, the DECR key and the LPUSH key must live in the same hash slot, which requires deliberate key naming (hash tags). On failover, a script that has been ACKed but whose writes have not yet replicated to the new primary can be lost, the same persistence tradeoff from L06 applies here.

Study next:
The Redis Lua scripting reference in the official documentation, especially the difference between redis.call and redis.pcall, the error handling semantics, and the debugging tools.
Redis Functions (the / FCALL API) for structured script management.
The command, understanding how Redis stores your keys internally helps you predict where Lua scripts will be fast versus where they will be doing expensive encoding conversions.

Bridge to L08: Now that you can compose operations correctly on a single node, the next rung asks what happens when Redis needs to move data between producers and consumers across time, messaging. L08 covers Pub/Sub (fire and forget) and Streams (durable, at least once delivery with consumer groups), and the central question of when Redis Streams is genuinely enough versus when the workload actually wants a dedicated broker.


Part 12. Messaging Pubsub And Streams.

Messaging: Pub/Sub and Streams.
Two primitives, wildly different guarantees: Redis gives you a fire and forget broadcast channel and a durable, replayable log, knowing which one to reach for is an architect level decision.

Tier: Advanced Lesson handle: Build a work queue with a Redis Stream and a consumer group where one worker crashes mid job, demonstrate the message landing in the pending list and being reclaimed via XCLAIM, then contrast with how the same crash silently loses the message under Pub/Sub.

Intuition.

Picture two ways a receptionist can handle incoming calls.

Pub/Sub is the PA system. The receptionist picks up the microphone and announces "package at the front desk." Anyone listening in the building hears it. If you stepped out for coffee, you missed it, the announcement doesn't repeat, it isn't recorded, and nobody knows whether anyone heard. The moment the words leave the microphone, they are gone forever.

Streams is the message book on the front desk, the kind that assigns each entry a timestamp and a sequential number. When a package arrives, the receptionist writes it down. Every courier, every delivery department, every audit trail can later read from that book at its own pace. If a department was at lunch, they come back and read where they left off. If a department marks an entry "handled" and then the person who handled it quits, a supervisor can see which entries were picked up but never checked off, and reassign them. The book grows until someone decides to tear out old pages.

Redis Pub/Sub is the PA system. Redis Streams is the message book. They look superficially similar, both move data from a producer to consumers, but the operational consequences of choosing the wrong one are severe. Under Pub/Sub, a crashed worker means a silently dropped message. Under Streams, a crashed worker means a message sitting in a pending list, waiting to be reclaimed.

What's actually happening.

Pub/Sub: the fire and forget channel.

Redis Pub/Sub is built on three commands: PUBLISH, SUBSCRIBE, and PSUBSCRIBE (pattern subscribe).

When a client calls, Redis registers that connection as a listener on the orders channel. Internally, Redis maintains a map of channel names to connected client sockets. When another client calls, Redis looks up every socket subscribed to orders and writes the message to each one, synchronously, in a single pass. There is no queue, no buffer, no log. If the write to a socket fails (the subscriber is slow, disconnected, or crashed), Redis does not retry. The message was delivered to the sockets that were open at the instant of the PUBLISH. Everyone else gets nothing.

This has a critical implication: Pub/Sub is not a message queue. It is a broadcast primitive. The message exists only in the instant of publication. Redis does not store it anywhere. A subscriber that connects one millisecond after the PUBLISH sees no trace of it.

Pattern subscriptions  work identically, but Redis matches the channel name against a glob pattern before deciding which clients to notify. The cost is a linear scan of all registered patterns, so wildcard heavy deployments with thousands of channels can introduce latency.

Pub/Sub connections are stateful and blocking from the client's perspective: once a connection is in subscribe mode, it can only issue SUBSCRIBE, UNSUBSCRIBE, PSUBSCRIBE, PUNSUBSCRIBE, and PING. Any other command is rejected. Most client libraries give you a dedicated connection or thread for subscriptions as a result.

When Pub/Sub is appropriate:
Live dashboards and leaderboard refreshes where a missed update is immediately superseded by the next one.
Chat room broadcasts where a user who was offline at the time simply missed the message (and you're okay with that).
Cache invalidation signals where the worst case of a missed signal is a slightly stale read, not a lost job.
Internal coordination signals (e.g., "configuration changed, reload your local copy") where every receiver is expected to be alive and the signal is just a hint.

The common thread: the value of the message degrades to zero almost immediately, and delivery to a crashed receiver is meaningless because there is nothing to recover.

Streams: the append only log.

Redis Streams, introduced after Pub/Sub had been in production for years, were designed to fix everything Pub/Sub deliberately left out.

A Stream is a data structure that lives at a key, like a List or Sorted Set. It is an append only log of entries. Each entry has:
An ID, formatted as. For example. You can also pass and Redis will generate the ID for you. IDs are monotonically increasing, which means the Stream is inherently ordered by arrival time.
A set of field value pairs, the payload, structured like a Hash.

That entry is now durably part of the Stream (subject to persistence settings from L06). It survives restarts. It can be read by any number of consumers. It can be read again. It will sit there until explicitly trimmed.

XREAD is the basic read: give me entries from a stream starting after some ID.

Pass $ as the ID to get only new entries arriving after the read, effectively a blocking Pub/Sub replacement, but with the ability to reconnect and resume from a known position.

This is already a major improvement over Pub/Sub: a consumer that crashes and restarts can replay from its last known ID. But it still doesn't handle the case of two workers sharing the load, or of a worker that pulled a message and then died before finishing it.

Consumer groups: the at least once work queue.

Consumer groups are the mechanism that turns a Stream into a proper work queue with delivery tracking.

This says: create a group named workers on the jobs stream, starting from the latest entry (new jobs only). MKSTREAM creates the stream if it doesn't exist yet.

Now workers read via XREADGROUP instead of XREAD:

The is a special ID meaning "give me entries that no one in this group has been delivered yet." Redis marks each delivered entry as pending in the group's Pending Entries List (PEL). The PEL is the key data structure here: it records, per consumer, which entries have been delivered but not yet acknowledged.

When the worker finishes the job:

This removes the entry from the PEL. From the group's perspective, the job is done.

If the worker crashes after receiving the entry but before sending XACK, the entry stays in the PEL forever (or until someone reclaims it). It is not lost. It is not redelivered automatically. It waits.

An entry sits in exactly one state at a time, the PEL is what makes "delivered but not yet done" a first class, queryable state instead of a silent gap.

XPENDING lets you inspect the damage:

This returns up to 10 pending entries in the group, their IDs, the consumer they were delivered to, how long ago they were delivered (in milliseconds), and how many times they have been delivered. That last number is the delivery count, it increments each time the entry is claimed. A delivery count above 1 is your signal that something went wrong on a previous attempt.

XCLAIM reclaims a stalled entry:

"Transfer ownership of entry to consumer bob, but only if it has been pending for at least 60,000 milliseconds (60 seconds)." The 60 second minimum idle time prevents two workers from claiming the same entry simultaneously due to a race: if alice is merely slow, not dead, you don't want bob to steal her work mid execution.

There is also XAUTOCLAIM (added later), which does the XPENDING + XCLAIM loop in a single command, scan the PEL for entries idle longer than N milliseconds and hand them to a new consumer. Useful for a supervisor goroutine that sweeps for stale work periodically.

Capped streams and trimming.

Streams grow forever unless you cap them. Two mechanisms:

MAXLEN on XADD:

The means "approximately 100,000 entries", Redis trims lazily in whole radix tree nodes rather than precisely, which is much cheaper and usually fine. Use for exact trimming (more expensive).

XTRIM explicitly:

You can also trim by minimum ID (i.e., keep everything after a certain timestamp):

A common pattern is to trim based on a minimum ID derived from "the oldest message I know any consumer group has processed," ensuring you don't trim entries that are still in someone's PEL.

The delivery count and the poison pill problem.

Every time an entry is claimed (by XCLAIM or XAUTOCLAIM), its delivery count increments. A well behaved consumer checks this on receipt:

Without this guard, a message that consistently crashes workers, a malformed payload, a dependency that is permanently down, will be reclaimed and redelivered forever, killing one worker after another. Redis does not do this check for you. You must build it.

The workflow (copy this).

This walkthrough demonstrates the full crash and reclaim cycle. Use in two terminal windows plus a third for the "supervisor" that detects the stall.

Step 1, Create the stream and consumer group

Step 2, Publish a job

Note the ID Redis assigned.

Step 3, Worker alice claims the job

In a second terminal (representing alice's process):

Alice has the job. Now simulate alice crashing: close that terminal without sending XACK.

Step 4, Inspect the pending list

Back in your first terminal, after some time has passed (or immediately):

The message is pending. Alice has had it for 45 seconds and counting. Nobody else in the group has been told about it.

Step 5, Bob reclaims it (supervisor or another worker)

The 30000 means: only claim this if it has been idle at least 30 seconds. XCLAIM returns the entry so bob can act on it immediately.

Step 6, Bob processes it and acknowledges

The PEL entry is gone. From the group's perspective, the job is complete.

Step 7, Confirm the PEL is clean

Now contrast with Pub/Sub:

Step 8, Pub/Sub demonstration of message loss

Terminal A subscribes:

Terminal B publishes:

Now kill terminal A. Publish again:

No trace. No pending list. No reclaim. Gone.

Produce the artifact.

Below is a minimal Python sketch of a consumer with crash recovery. Fill in the process job function with your actual work:

Key points in this sketch:
The consumer calls reclaim stalled at the top of every loop iteration. In a real deployment you might do this less frequently (every N seconds) to avoid thundering herd reclaims when a group restarts.
handle entry reads the delivery count and routes to a dead letter stream after too many retries.
A crash anywhere inside process job leaves the PEL entry intact. The next call to xautoclaim will pick it up.

Pitfalls.

Pitfall 1, Using Pub/Sub for work queues

The most common mistake: starting with Pub/Sub because the API is simpler, discovering that messages vanish whenever a worker restarts or lags, and then scrambling to add compensating logic. Pub/Sub has no solution for this. Rewrite to Streams.

Fix: If the message must be processed exactly (or at least) once, and the consumer might crash, use Streams with a consumer group. Pub/Sub is for notifications where loss is tolerable.

Pitfall 2, Never calling XACK

If your consumers never acknowledge entries, the PEL grows without bound. Eventually XPENDING returns huge ranges, XCLAIM sweeps are slow, and the Stream cannot be safely trimmed (because acknowledged position tracks group lag, not stream length).

Fix: Always XACK after successful processing. On failure, let the entry stay in the PEL, but also build a reclaim loop with a dead letter outlet so PEL length stays bounded.

Pitfall 3, Trimming the stream while entries are still pending

If you aggressively trim old entries from the stream, and those entries are still in the PEL (because a consumer crashed before ACKing), the entries become zombie PEL references, they point to IDs that no longer exist in the stream. XCLAIM on a non existent ID is a no op. The work is lost.

Fix: Before trimming, either confirm that all consumer groups have acknowledged past the trim point, or use MINID trimming tied to the minimum acknowledged offset across all groups. Many teams keep a trim offset variable and update it only after querying XPENDING to confirm the PEL is empty up to that point.

Pitfall 4, Setting CLAIM IDLE MS too low

If your idle threshold is 5 seconds but processing a job legitimately takes 10 seconds, a healthy worker's in progress jobs get stolen by a supervisor. The worker finishes and tries to XACK an entry it no longer owns, which is a no op. The stolen job then gets processed again by the claimant, producing duplicate side effects.

Fix: Set CLAIM IDLE MS to at least 2, 3x your P99 processing time. Consider heartbeating long running jobs by touching a key with a TTL so the supervisor knows the worker is alive.

Pitfall 5, One consumer group name shared across unrelated services

Consumer groups are namespaced within a stream, but group membership has no access control. If two separate services accidentally use the same group name on the same stream, they compete for entries, each service sees only a fraction of the messages, with no error.

Fix: Use explicit, service scoped group names. and are independent. Each gets its own full copy of every future entry.

Pitfall 6, Blocking XREAD without a timeout in production

blocks forever. If the Redis connection silently drops (TCP keepalive miss, load balancer timeout), your consumer hangs indefinitely without receiving new messages or errors, depending on client library behavior.

Fix: Use a finite block time (e.g., ) and loop. Check the return value for nil (timeout, no messages) versus an actual response. This also gives you a heartbeat window to run housekeeping like reclaim stalled.

Pitfall 7, Treating Redis Streams as a replacement for Kafka

Redis Streams are excellent for moderate throughput, single datacenter work queues where you want persistence without running another service. They are not a replacement for Kafka or Pulsar when you need: cross datacenter replication, very high throughput with back pressure guarantees, long term message retention measured in days or weeks, exactly once semantics with transactional producers, or rich consumer group semantics across hundreds of consumers.

Fix: Audit your requirements honestly before committing. Redis Streams are genuinely enough for a very large class of problems. When they are not, acknowledge it early, retrofitting Kafka later is expensive.

Terms used.

Pub/Sub
A publish subscribe messaging pattern where a publisher sends messages to a named channel and all currently connected subscribers receive them. Redis Pub/Sub has no persistence, no delivery guarantee, and no concept of a queue.

PUBLISH / SUBSCRIBE / PSUBSCRIBE
The three Pub/Sub commands. PUBLISH sends to a channel; SUBSCRIBE registers interest in a named channel; PSUBSCRIBE registers interest in channels matching a glob pattern.

Stream
A Redis data structure that is an append only log of entries, each identified by a monotonically increasing ID and carrying a set of field value pairs. Streams persist across restarts (subject to persistence configuration) and support range queries, consumer groups, and trimming.

Entry ID
A Stream entry identifier in the form. IDs are always increasing. Passing to XADD lets Redis generate the ID.

XADD
The command to append an entry to a Stream.

XREAD
Read entries from one or more Streams, starting from a given ID. Can block waiting for new entries.

Consumer group
A named group of consumers sharing read progress on a Stream. Each entry delivered to a group is delivered to exactly one consumer in the group at a time, enabling parallel processing without duplication.

XGROUP CREATE
Creates a consumer group on a Stream, establishing a starting position.

XREADGROUP
Like XREAD, but routes entries to a specific consumer within a group and records them as pending until acknowledged.

Pending Entries List (PEL)
The per group, per consumer record of entries that have been delivered but not yet acknowledged. This is the data structure that makes at least once delivery possible, a crashed consumer's entries remain in the PEL until reclaimed.

XACK
Acknowledges that a consumer has successfully processed an entry, removing it from the PEL.

XPENDING
Inspects the PEL for a consumer group, showing pending entry IDs, owning consumer, idle time, and delivery count.

Delivery count
The number of times an entry has been delivered (initially 1, increments on each XCLAIM). A delivery count above your retry threshold is the signal to dead letter the entry.

XCLAIM
Transfers ownership of a pending entry from one consumer to another, subject to a minimum idle time. Used to reclaim work from crashed consumers.

XAUTOCLAIM
Sweeps the PEL in a single command, claiming all entries idle longer than a threshold and returning them for processing. A convenience wrapper around the XPENDING + XCLAIM pattern.

MAXLEN / MINID
Trim parameters for Streams. MAXLEN caps the number of entries; MINID removes entries older than a given ID. The modifier enables approximate trimming for better performance.

Dead letter stream
A secondary Stream used to hold entries that have exceeded their retry limit, allowing operators to inspect or replay them manually without blocking the main queue.

At least once delivery
A delivery guarantee where a message will be delivered one or more times, never zero. The "or more" happens when a consumer crashes after receiving but before acknowledging. Idempotent consumers handle this correctly.

Going deeper.

Idempotency in consumers. At least once delivery means your process job function must be safe to call twice with the same payload. Common techniques: check a "processed" flag in a database keyed on the entry ID before doing work; use upsert semantics on the downstream write; or store processed IDs in a Redis Set with a TTL covering your maximum retry window.

XINFO for operational visibility. shows the lag (entries in the stream not yet delivered to the group) and the last acknowledged entry per group. shows each consumer's pending count and idle time. Both are essential for dashboards and alerting.

Comparing Redis Streams to Kafka at a system level. Kafka's log based architecture offers multi datacenter replication via MirrorMaker, configurable retention in days or terabytes, and exactly once semantics via transactional producers. Redis Streams offer lower operational overhead (no ZooKeeper, no broker fleet), sub millisecond append latency on a single node, and native integration with the rest of your Redis data. The decision is largely: do you need the Kafka guarantees badly enough to justify the Kafka operational surface?

Rung 9 preview. Everything in this lesson assumed a single Redis node. The next rung asks: what happens to your consumer group when that node goes down? Replication, Sentinel, and Cluster each change the failure semantics in ways that ripple back into the messaging guarantees you just built. Specifically, asynchronous replication means a replica that becomes primary after a failover may be missing the last few milliseconds of Stream entries, the ones that were in the PEL on the crashed primary. At least once becomes maybe zero in that window. Rung 9 makes this concrete.


Part 13. Replication Clustering And Scaling.

Scaling Out: Replication, Sentinel, and Cluster.
One box is a single point of failure: distribute Redis across machines to survive hardware death, spread read load, and shard data that outgrows a single node's RAM.

Tier: Expert Lesson handle: Stand up a small replicated setup, trigger a failover (manually or via Sentinel) and observe the promotion and any lost writes, then reason about how Redis Cluster's hash slots would shard a real keyspace and which of your multi key operations would break.

Intuition.

Picture a restaurant kitchen. One head chef (the primary) owns every ticket and calls every dish. Two sous chefs (replicas) shadow every move, they hear every order called out and mirror the prep, but they don't take orders from the dining room directly. If the head chef collapses, a sous chef can step up. Diners who only want to read the menu (read queries) can talk to a sous chef directly. But here is the catch: the sous chefs are always a few seconds behind. The head chef called "fire the risotto" but the word hadn't reached them yet when you walked in and asked what's being cooked. That lag, asynchronous replication, is the central tension of this lesson.

Now imagine the restaurant grows so large that one kitchen physically cannot hold all the food. You open three kitchens across the city (Redis Cluster), and you divide the menu into sections: kitchen A owns appetizers, kitchen B owns entrees, kitchen C owns desserts. A waiter taking an order knows exactly which kitchen to shout to. But a customer who orders a starter and a dessert in a single breath creates a problem: the order touches two kitchens at once, and neither kitchen can execute it atomically.

Those two analogies, async lag and cross shard atomicity, are everything this lesson is about.

What's actually happening.

Primary/Replica replication.

When you configure a Redis instance as a replica of a primary with, a two phase handshake begins:
Full sync (FULLRESYNC): The replica connects. The primary forks itself, writes an RDB snapshot in the background, and streams that snapshot to the replica. While the snapshot is being generated and sent, the primary buffers new write commands in a backlog ring buffer (the ).
Partial sync (PSYNC): Once the snapshot is loaded, the replica sends back its replication offset. From this point forward, the primary sends a continuous stream of write commands. If the replica disconnects briefly and reconnects, it can catch up from the backlog rather than triggering another full sync, as long as its offset is still within the backlog window.

Replication is asynchronous. The primary does not wait for replicas to acknowledge a write before confirming it to the client. The command lets you block until at least N replicas have caught up to the current offset, but this is advisory, it's a synchronization fence, not a hard commit guarantee, because a replica could still fail after acknowledging.

Read scaling: Replicas can serve read commands directly. Clients configure a list of replica addresses and send GET, LRANGE, SMEMBERS, and similar commands there. This works well for use cases that tolerate stale reads (caches, analytics, leaderboard views). It works poorly for anything that needs read your own writes consistency, because the write went to the primary and the replica might not have applied it yet.

Replication lag is observable: on any replica shows master last io seconds ago and slave repl offset versus the primary's master repl offset. The delta in offsets, divided by write throughput, gives you an approximate lag in seconds. Under heavy write load this can grow to seconds or more.

Sentinel: monitoring, quorum, and failover.

A single primary plus replicas is not self healing. If the primary dies, a human (or a script) must manually promote a replica. Sentinel automates this.

Sentinel is a separate process (you run it with ). You run an odd number of Sentinel instances, three is the canonical minimum, typically on separate machines from the Redis data nodes themselves.

Each Sentinel:
Sends PING to the primary every interval.
If it stops responding, that Sentinel marks the primary subjectively down (SDOWN).
Sentinels gossip with each other. If a quorum (configurable, typically majority) of Sentinels agree the primary is unreachable, it becomes objectively down (ODOWN).
One Sentinel is elected leader among those that agree. The leader chooses the replica with the smallest replication lag (lowest offset delta) and sends it, promoting it to primary.
The leader reconfigures remaining replicas to follow the new primary.
The leader publishes the new primary address on Sentinel's Pub/Sub channel. Client libraries that are Sentinel aware subscribe to this channel and transparently reconnect.

Failover window: From the moment the primary goes silent to the moment a new primary is accepting writes is typically tens of seconds with default configuration. During that window, no writes succeed, the old primary is dead and the new one is not yet promoted. Any writes the old primary had received but not yet replicated to the chosen replica are permanently lost. This is the data loss window L06 and L08 hinted at.

Sentinels gossip to reach quorum on the primary's failure before one of them elects and promotes a replacement.

Split brain: If a network partition isolates the primary from Sentinels but it can still reach some clients, it continues accepting writes for itself. Those writes will be lost when the partition heals and it is demoted. The and directives on the primary mitigate this: if fewer than N replicas are caught up within the lag threshold, the primary stops accepting writes. This trades availability for safety.

Redis Cluster: hash slots and sharding.

When your dataset outgrows a single node's RAM, you need horizontal partitioning. Redis Cluster provides this natively without a proxy layer.

Hash slots: The keyspace is divided into 16,384 slots (numbered 0, 16383). Every key maps to a slot via. Every master node in the cluster owns a contiguous or non contiguous subset of those slots. A three primary cluster might divide slots roughly as: node A owns 0, 5460, node B owns 5461, 10922, node C owns 10923, 16383.

To know which slot a key maps to you can run. This is useful when designing your keyspace.

MOVED and ASK redirections: When a client sends a command to the wrong node for a given key, the node does not forward the command, it returns a error. A cluster aware client library caches a local slot map and redirects automatically. On a first connection or after resharding, the map may be stale, so redirections are expected and normal. During slot migration, the source node may return instead of MOVED, the distinction is that ASK is temporary (migration in progress) while MOVED is permanent. The client must send ASKING to the target node before replaying the command, telling the target to accept commands for a slot it does not yet officially own.

Multi key constraints: Here is the hard wall. Redis Cluster will refuse any command that touches keys in different slots. fails if key1 and key2 hash to different slots. fails if set1 and set2 are in different slots. Lua scripts and transactions (MULTI/EXEC) are also constrained to a single slot. This is not a bug, it's a deliberate consequence of the sharding model; there's no way to atomically coordinate across two independent nodes without distributed transactions, and Redis Cluster does not implement those.

Hash tags: The escape hatch is hash tags. If a key contains, only the part inside the braces is used for slot calculation. So and both hash to the same slot (the slot of ), regardless of the surrounding text. This lets you co locate related keys on the same node intentionally. Use hash tags surgically, overuse (hashing everything to ) defeats sharding by cramming all keys onto one slot.

Cluster topology: Every primary node in a cluster can (and in production should) have one or more replicas. Replica promotion within the cluster is automatic: replicas run an internal election when they detect their primary is gone. Cluster has its own internal quorum mechanism using a gossip protocol, nodes exchange PING/PONG messages and mark each other as failed when enough nodes agree they are unreachable. If an entire primary fails with no surviving replicas for its slot range, the cluster marks that slot range as unavailable and stops serving those keys entirely. This is called a cluster down state for the affected slots.

Resharding: Moving slots between nodes is live and non blocking. The command migrates keys from source to target one slot at a time using MIGRATE. During migration of a slot, the ASK redirection protocol keeps clients functional. Resharding is how you add capacity, spin up a new node pair (primary + replica), then migrate some slot ranges to it.

HyperLogLog: approximate cardinality at scale.

At the scale where Redis Cluster makes sense, you often also need to count distinct items cheaply, unique visitors per page, distinct IPs hitting an endpoint, unique search queries today. Storing every distinct value in a Set and calling SCARD works at small scale but breaks down when the set contains millions of items.

HyperLogLog (HLL) is a probabilistic data structure that estimates the cardinality of a set using a fixed, small amount of memory (under 12 KB per key, regardless of how many distinct items you've added). The trade off is accuracy: it introduces a small, bounded standard error (verify the current documented error rate in Redis docs rather than relying on this text). For "how many unique users visited today," a small error is almost always acceptable. For "did this specific user visit today," HLL is the wrong tool, use a Bloom filter or a real Set.

The commands are minimal, add one or more elements (returns 1 if the internal representation changed, 0 if not, but this is approximate)., return the estimated cardinality. When multiple keys are given, it returns the estimated cardinality of their union., merge multiple HLLs into one.

HLL fits naturally into distributed Redis because you can maintain per shard HLLs (one HLL per cluster node for a given metric) and merge them with PFMERGE into a single estimate. Each shard's HLL fits in under 12 KB; merging is cheap. This is far more memory efficient than trying to union Sets across shards.

In a Cluster context: hash your HLL keys with a hash tag if you need to PFMERGE server side, so all the source keys land on the same slot. If you only need cross shard merges periodically (e.g., nightly rollups), you can do it client side by reading each HLL and merging in application code.

The workflow (copy this).

Part 1, Replicated primary/replica setup.

Step 1: Start two Redis instances on different ports.

Step 2: Confirm replication is live.

Step 3: Write to the primary, read from the replica.

Step 4: Observe replication lag under artificial write pressure.

Step 5: Manual failover, promote the replica.

Step 6: Check for lost writes.

Step 7: Reattach the old primary as a replica of the new one.

Part 2, Sentinel failover (conceptual walkthrough).

A full Sentinel lab requires three machines or three ports on a single machine (one for the primary, one for the replica, three for Sentinels). The config is worth reading through even if you run it on a single machine.

sentinel.conf (minimal, one of three):

says: watch a primary named mymaster at 127.0.0.1:6379, and require a quorum of 2 Sentinels to declare it ODOWN.

Start three Sentinels:

Check Sentinel state:

Trigger failover:

After 5 seconds (configured ), Sentinel promotes the replica and reconfigures itself. The command will now return the new primary's address.

Part 3, Hash slot reasoning (no cluster required).

Even without running a full cluster, reason through your keyspace:

Step 1: Calculate slots for your keys.

Step 2: Identify which multi key operations you currently use.

List every place in your application that calls: MSET, MGET, SUNION, SINTER, ZUNIONSTORE, RENAME, Lua scripts touching multiple keys, or MULTI/EXEC blocks with keys that might hash differently.

Step 3: Apply hash tags to co locate where needed.

Step 4: Accept that some cross entity operations must move to the application.

Part 4, HyperLogLog for approximate cardinality.

Produce the artifact.

Fill in the following template for your own system. The goal is a replication/cluster design document that you could hand to another engineer.

Pitfalls.
Treating async replication as synchronous.

Mistake: Writing to the primary and immediately reading from a replica, expecting the read to reflect the write.

Fix: Read from the primary when you need read your own writes consistency. Route reads to replicas only for use cases that tolerate stale data. If you need a synchronization fence before reading from a replica, use (wait for at least 1 replica to acknowledge, with a 100ms timeout), but understand this is best effort, not a guarantee.
Configuring Sentinel with an even quorum or fewer than three Sentinels.

Mistake: Running two Sentinels. If the machine running one Sentinel goes down alongside the primary, you only have one Sentinel left, below quorum. No failover occurs. You're worse off than a manual setup.

Fix: Always run an odd number of Sentinels (three is the standard). Set quorum to rounded down, so 2 for three Sentinels, 3 for five. Never run Sentinels on the same machine as the Redis data nodes they monitor; a dead machine takes both with it.
Multi key operations across slots in Redis Cluster.

Mistake: Taking existing code that uses MGET, MSET, SUNIONSTORE, or Lua scripts and pointing it at a cluster without auditing the key access patterns.

Fix: Audit every multi key operation before migrating to cluster. Apply hash tags to co locate keys that must be accessed together. Move operations that inherently span entities (like set unions across different user IDs) to the application layer.
Overusing hash tags and defeating sharding.

Mistake: Using a single generic hash tag for all keys, such as. Every key hashes to the same slot. You have a cluster but all traffic goes to one node.

Fix: Hash tags should be the smallest unit that needs co location. For user data, is appropriate, it puts all of one user's data together. Avoid global tags. Periodically run and inspect slot distribution; highly uneven distribution is a sign of overused tags.
Forgetting that PFADD is approximate, using HLL for membership tests.

Mistake: Using HLL to answer "has user 1001 visited today?", i.e., a membership query. HLL cannot answer this. It only answers "how many distinct items have been added?" You cannot enumerate the items it has seen.

Fix: For membership queries, use a Set (exact) or a Bloom filter (approximate, membership only). Use HLL only for cardinality estimates where a small error rate is acceptable and you never need to ask "is X in here?"
Missing the failover window in monitoring and alerting.

Mistake: Assuming Redis is "always available" behind Sentinel and not alerting on write errors during the failover window.

Fix: Application code that writes to Redis must handle connection errors and READONLY errors (a replica that receives a write before Sentinel updates the client's primary address returns READONLY). Implement retries with backoff. Alert on sustained write failure rates. The failover window is measurable, instrument it.
Not pre provisioning replicas for every cluster shard.

Mistake: Running a Redis Cluster where some primary shards have no replicas to save on instance costs. When that shard's primary dies, the slot range goes unavailable and the cluster stops serving keys in those slots.

Fix: Every primary shard in a production cluster should have at least one replica. Budget for this from the start. The cluster's directive (default: yes) means if any slot has no responsible node, the whole cluster refuses commands. You can set this to no to degrade gracefully, but that is a deliberate availability trade off with data integrity implications.

Terms used.

Primary (master): The Redis node that accepts writes and replicates to replicas.

Replica (slave): A read only node that mirrors the primary's dataset via replication. Can serve reads directly.

Async replication: The primary confirms a write to the client before replicas acknowledge it. Replicas catch up as fast as the network allows.

Replication offset: A monotonically increasing byte count representing how much of the replication stream each node has consumed. Comparing primary and replica offsets reveals lag.

Replication backlog: A ring buffer on the primary that stores recent commands. Allows a reconnecting replica to catch up without a full sync, as long as it hasn't fallen too far behind.

FULLRESYNC: A full synchronization where the primary sends an RDB snapshot to the replica from scratch. Triggered on initial connection or when the replica has fallen too far behind to use the backlog.

PSYNC: Partial synchronization, the replica resumes from its last known offset using the backlog. Much cheaper than FULLRESYNC.

WAIT: A command that blocks the client until N replicas have acknowledged all prior writes up to the current offset, or a timeout expires.

Sentinel: A separate Redis process that monitors a primary/replica topology and automatically promotes a replica when the primary fails.

SDOWN (Subjectively Down): A single Sentinel's opinion that the primary is unreachable.

ODOWN (Objectively Down): A quorum of Sentinels agrees the primary is unreachable. Triggers failover.

Quorum: The minimum number of Sentinels that must agree before declaring a primary ODOWN and electing a failover leader.

Failover window: The time between the primary becoming unreachable and a new primary being ready for writes. Writes are unavailable during this window.

Split brain: A network partition where the old primary continues to accept writes on one side while Sentinels promote a new primary on the other. Writes to the old primary are lost when the partition heals.

min replicas to write: A primary configuration directive that stops accepting writes if fewer than N replicas are in sync within the lag threshold. Prevents split brain data divergence.

Redis Cluster: Redis's native horizontal sharding mode. Divides the keyspace into 16,384 hash slots distributed across multiple primary nodes.

Hash slot: A number from 0 to 16383. Every key maps to exactly one slot via CRC16(key) mod 16384.

MOVED: A cluster error response indicating that the key belongs to a different node. The client should update its slot map and retry against the returned address.

ASK: A cluster error response during slot migration indicating the key is temporarily on the target node. The client must send ASKING before retrying.

Hash tag: The substring in a key name. Only the braced portion is used for slot calculation, allowing related keys to be co located on the same slot.

Resharding: Moving slots (and their keys) from one cluster node to another. Done live using MIGRATE; ASK redirections keep clients functional during migration.

cluster require full coverage: A cluster directive. When yes (default), the cluster refuses all commands if any slot has no responsible node. When no, only keys in the unavailable slot range are refused.

HyperLogLog (HLL): A probabilistic data structure that estimates set cardinality using a small, fixed amount of memory. Commands: PFADD, PFCOUNT, PFMERGE.

PFADD: Adds elements to a HyperLogLog. Returns 1 if the internal approximation changed.

PFCOUNT: Returns the estimated cardinality of the HLL (or the union of multiple HLLs).

PFMERGE: Merges multiple HLLs into a single destination HLL representing their union.

Cardinality: The number of distinct elements in a set.

Cluster gossip: The protocol by which cluster nodes exchange health information via PING/PONG messages. Used to detect node failures and trigger replica promotion within the cluster.

Going deeper.

This lesson covered the mechanics of scaling Redis outward, async replication, Sentinel driven failover, and hash slot sharding. Each of these introduces a new category of failure that the single node model does not have: replication lag, failover windows, split brain, and cross slot atomicity violations.

The natural next question is: given all of these distributed failure modes, what can you actually guarantee, and when should you not use Redis at all? L10 (the master rung) synthesizes every prior lesson into honest reasoning about Redis's consistency model, the real guarantees under failover, and how to write a design review that states clearly what Redis is and is not providing. It confronts naive distributed locking, the WAIT is not synchronous problem, and the conditions for choosing, or rejecting, Redis as a component.

Further reading:
Redis official docs: Replication, Sentinel, Cluster, read the "known limitations" sections carefully; they are not marketing copy.
The Redis Cluster specification (redis.io/docs/reference/cluster spec) for hash slot internals and the MOVED/ASK protocol state machine.
The HyperLogLog algorithm paper by Flajolet et al. for the probabilistic foundations, understanding why the error bound is what it is removes the magic.
Antirez's blog posts on Redis Sentinel design decisions, especially on quorum and split brain, they explain the tradeoffs more honestly than most documentation.
Martin Kleppmann's "Designing Data Intensive Applications," chapters on replication and distributed transactions, Redis's model becomes much clearer when compared to systems with stronger guarantees.


Part 14. Consistency Tradeoffs And System Design.

Consistency Tradeoffs and Architecting Redis Backed Systems.
The architect rung: Redis is fast and expressive, but asynchronous replication means it is not a linearizable system of record, knowing exactly what that costs you is the difference between a good design and a silent disaster.

Tier: Master Lesson handle: Write a one page design review for a proposed Redis backed system (e.g., a rate limiter or a distributed lock) that names the exact consistency guarantee under failover, the failure modes, the mitigation (idempotency/reconciliation/fencing), and the explicit conditions under which you would NOT use Redis for it.

Intuition.

Imagine a whiteboard in a busy office. Everyone on the team can read and write to it instantly, no trips to the filing room, no waiting. It is fast precisely because it lives in the room with you, not in a vault somewhere. Now imagine the building has a fire drill. When everyone comes back, there is a new whiteboard, but the last thirty seconds of notes are gone because someone was still writing when the alarm went off.

That is Redis under failover in a sentence.

Redis is architected for speed. It keeps data in RAM, it processes commands on a single thread so there are no lock contortions, and it replicates to replicas asynchronously, meaning the primary sends a write to its replicas in the background, after acknowledging the write to your application. The moment you accept that picture, the rest of the lesson falls into place. The primary said "done" before the replica confirmed receipt. If the primary dies right then and the replica is promoted, the write is gone. No error was returned. Your application thinks it succeeded.

This is not a bug. It is an explicit design choice that prioritizes availability and throughput over the kind of durability guarantees a relational database provides. The mismatch between what developers expect ("I stored it, it's safe") and what Redis actually promises ("I stored it in RAM and will try to propagate it") is the root of nearly every dangerous Redis architecture decision.

At the master rung you stop asking "how do I use Redis" and start asking "what does Redis actually promise, and is that promise good enough for this use case?" Sometimes the answer is yes. Sometimes it is a firm no, and knowing when to say no is the senior skill.

What's Actually Happening.

The Replication Model and Its Gap.

When you write to a Redis primary, the command is executed immediately in memory and acknowledged to the client. The replication stream, a persistent connection carrying a log of commands, carries that write to each connected replica. The replica applies it asynchronously. The gap between "primary acknowledged" and "replica applied" is called replication lag. Under normal conditions on a local network it is measured in low milliseconds. Under load, a slow network, or a replica catching up after reconnecting, it can stretch to seconds or more.

When a primary fails and Sentinel or Cluster promotes a replica, any writes that were in the lag window are permanently lost. They do not reappear when the old primary comes back, in fact, if the old primary rejoins the cluster, it is demoted and its diverged log is discarded.

This means Redis replication is eventually consistent in the same sense the term is used in distributed systems: replicas will eventually converge to the primary's state, but there is no guarantee that any given write survives a failover.

Linearizability Is Not the Default.

A linearizable system guarantees that every operation appears to take effect atomically at a single point in time, and that point is between the operation's start and end. Once a write returns success, every subsequent read anywhere in the system sees that write. Redis is not linearizable by default because:
Replication is asynchronous, so a read from a replica after a successful primary write may return stale data.
Failover can roll back an acknowledged write.
Redis Cluster partitions its keyspace across nodes, and multi key operations that cross slots are rejected, you cannot do an atomic read modify write across slot boundaries.

If your use case requires linearizability, say, incrementing a bank account balance, issuing a unique ID that must truly never repeat, or deciding whether a user has already claimed a one time coupon, then Redis alone, without a reconciliation layer on top, is not sufficient.

The WAIT Command and Its Ceiling.

Redis provides the WAIT command. It blocks the client until at least numreplicas replicas have acknowledged all prior write commands from that connection, or until the timeout elapses. This looks like a durability knob: if returns, at least one replica has the write.

The ceiling: WAIT is a best effort synchronization point, not a transactional commit. It does not prevent split brain scenarios. It does not make replication synchronous at the protocol level. If the primary crashes between the write being applied and WAIT returning, or if Sentinel fails over before WAIT completes, the guarantee evaporates. WAIT reduces the probability of data loss; it does not eliminate it. Treat it as a risk reduction tool, not a correctness guarantee.

Distributed Locking: the Controversy in Full.

Distributed locks on Redis are one of the most debated patterns in backend engineering, and for good reason. The simple version, is often used naively. Here is what can go wrong:

The fencing problem. A client acquires a lock with a TTL of five seconds. It starts doing work. Garbage collection pauses the process for six seconds. The lock expires. Another client acquires the same lock. The first client resumes, does not check whether it still holds the lock, and proceeds to write. Two clients believe they hold the lock simultaneously. This is not a Redis failure, it is a fundamental challenge of leased locks in distributed systems regardless of the backend.

The failover problem. A client acquires the lock on the primary. Before replication, the primary crashes. The replica is promoted. It does not have the lock key. Another client acquires the same lock. Now two clients hold the lock.

The Redlock algorithm, proposed by the Redis author, attempts to address the failover problem by acquiring a lock on a majority of N independent Redis instances (no shared replication). If the majority acquire succeeds with enough time remaining, the lock is considered held. Critics, most vocally Martin Kleppmann, argue that even Redlock is unsafe because it does not solve the fencing problem: a client can still act after its lock has logically expired if the process is paused, and there is no monotonically increasing fencing token that downstream systems can use to reject stale writes.

The practical takeaway: for locks that guard correctness critical, non idempotent operations involving external systems, Redis alone is not sufficient. A fencing token from a strongly consistent store (ZooKeeper, etcd, a database sequence) is the principled answer. Redis based locks are appropriate for soft mutual exclusion, avoiding redundant work, throttling background jobs, coordinating non critical sections, where occasional duplicate execution is tolerable.

Atomicity Within a Single Instance.

Where Redis excels is single instance atomicity. Because it is single threaded, a Lua script executes from start to finish without interleaving. A transaction executes its queued commands atomically (though without rollback on error within the block, as covered in L7)., INCR, GETSET, all of these are atomic by construction.

Single instance atomicity is a real and powerful guarantee. It is the foundation of correct rate limiters, deduplication windows, and leaderboards. The limit is that it does not survive instance failure without the persistence and replication caveats discussed in L5, L6, and L9.

Capacity Planning Fundamentals.

A system that works at one thousand requests per second may catastrophically fail at ten thousand. Redis capacity planning has three axes:

Memory. Redis memory usage is the sum of your data, plus per key overhead (metadata, encoding overhead, hash table pointers), plus the per client output buffer for each connected client. Monitor used memory and used memory rss. The gap between them (fragmentation) matters: a high mem fragmentation ratio (above roughly 1.5) means the OS allocator has fragmented physical pages and you are paying memory you cannot use. Set maxmemory with an appropriate eviction policy (L5) so Redis degrades gracefully rather than crashing the host.

CPU. Redis is single threaded for command execution. CPU saturation shows up as latency increase rather than throughput crash. The metric to watch is latency from and. A slow Lua script or a large command like LRANGE on a massive list will stall every other client for its duration. In newer Redis versions, some background operations (I/O, key expiration) can be offloaded to threads, but the command loop is still serial.

Network. At high throughput, the bottleneck is often the NIC or the connection overhead. Pipelining (L7) amortizes round trip cost. Connection pooling prevents the thundering herd of connection establishment. Monitor instantaneous ops per sec and total commands processed.

Observability: The Three Numbers You Must Know.

At any given moment an architect should be able to answer three questions about their Redis deployment:
Hit rate. A dropping hit rate on a cache is the first warning of a problem, it may mean your TTLs are too short, your keyspace grew beyond maxmemory, or a population of new keys is cold.
Eviction rate. evicted keys in. If you are evicting keys on a store where you cannot afford to lose data, your capacity plan is wrong. If you are evicting on a cache, that is expected behavior, but a sudden spike may indicate a usage change.
Replication lag. master repl offset minus slave repl offset. This is in bytes, not seconds, but it is your proxy for the failover data loss window. If lag is consistently nonzero and growing, something is wrong: a slow replica, a network partition, or the primary is writing faster than the replica can apply.

The Workflow (Copy This).

This is the architectural evaluation procedure. Run through it before committing to Redis for any new stateful role.

Step 1: Name the consistency requirement.
Write one sentence that completes: "This system is broken if." Fill in a concrete failure. "This system is broken if the same coupon code can be redeemed twice." "This system is broken if a rate limit allows a burst 10% above the limit under failover." "This system is broken if a background job runs twice occasionally." The severity of the answer determines the rest.

Step 2: Trace the failure path.
Ask: what happens to this state if the primary dies right after an acknowledged write? Draw the sequence:
Write acknowledged by primary.
Primary crashes before replication.
Replica promoted.
Replica does not have the write.
Your application reads, what does it see? What does it do with that?

If the answer to "what does it do with that?" is "issues a duplicate charge" or "allows an invalid action," Redis as the sole source of truth is the wrong choice.

Step 3: Identify the mitigation.
For every failure you found in Step 2, name the mitigation:
Idempotency key in the database of record. Even if Redis loses the write, the authoritative store has a uniqueness constraint. Redis is a fast lane; correctness lives in the slow lane.
Reconciliation job. A periodic sweep compares Redis state to the database and corrects divergence. This bounds the inconsistency window but does not eliminate it.
Fencing token. For locking scenarios, the resource being protected checks an ever increasing token before applying the write. A stale lock holder's token is rejected.
Idempotent consumers. For Streams and Pub/Sub (L8), design consumers so re processing a message produces the same outcome.

Step 4: State the residual risk explicitly.
After your mitigations, what can still go wrong and how likely is it? "Under a primary failure, at most N seconds of rate limit state may be lost, which could allow a brief burst above the limit. This is acceptable for the use case." Or: "This is not acceptable, escalate to a stronger consistency store."

Step 5: State the conditions under which you would NOT use Redis.
This is the discipline that separates an architect from a developer who defaults to the technology they know. Write down: "We would not use Redis for this role if: conditions." See the Produce the Artifact section for a worked example.

Step 6: Define your observability baseline.
Before you ship, specify: what hit rate triggers an alert? What eviction rate is acceptable? What replication lag SLA do you set? What is the on call runbook for each alarm?

Produce the Artifact.

Below is a one page design review template, filled in for a concrete example: a distributed rate limiter. This is the artifact you write at the end of this lesson. After reading it, write your own for a different system (a distributed lock gating a payment operation, an inventory reservation, or a session store).

Design Review: Redis Backed Rate Limiter.

System: API gateway rate limiter, 1000 req/min per user, enforced at edge nodes.

Redis role: Store per user request counts with a sliding or fixed window. Each edge node increments a key on each request and checks the count against the limit.

Consistency guarantee under normal operation

Within a single Redis instance, INCR is atomic. A Lua script that implements the sliding window, increment, expire, check, executes without interleaving. Under normal operation the rate limiter is correct: no two concurrent requests can race past the limit on a single instance.

Consistency guarantee under failover

Redis replication is asynchronous. On primary failure, writes in the replication lag window are lost. After failover:
Counts reset to the last replicated snapshot.
Users who had already consumed quota in the lost window appear to have fresh quota.
This means a brief burst above the stated limit is possible immediately after failover.

The window of risk is bounded by the replication lag at the moment of failure, typically low milliseconds on a healthy cluster, potentially seconds under load. before returning a rate limit decision reduces this window but does not eliminate it.

Failure modes

Mitigations
Accept the brief burst. For most APIs, allowing a 1, 2 second burst above the limit on failover is acceptable. Document this as the SLA: "Rate limiting is accurate to within one replication lag window on failover events." Do not over engineer a soft limit.
Fail closed on Redis unavailability. If Redis is unreachable, return 429. This is safer than fail open (unlimited traffic). Expose a configuration flag to switch to fail open for internal tooling where downtime is worse than overuse.
Set on the rate limit instance. If the rate limit store fills up, you want an error you can alert on, not silent key eviction that resets counters.
Use a dedicated Redis instance or logical database for rate limiting, isolated from cache workloads that have a legitimate eviction policy.
Instrument keyspace misses on rate limit keys. A miss means the key expired normally (expected) or was evicted (not expected). Alert on evictions.

Observability SLAs
Replication lag alert: 100ms sustained for 30 seconds.
P99 command latency alert: 5ms.
Evicted keys alert: any nonzero value on the rate limit instance.
Hit rate: not applicable (rate limit keys intentionally expire; misses are expected).

Conditions under which we would NOT use Redis for this role
If the rate limit is a hard financial or legal control (e.g., metered billing where overages above the limit result in incorrect invoices): Redis's failover window makes it unacceptable as the sole enforcer. The authoritative count must live in a strongly consistent store (PostgreSQL with a row lock, or a counter in a CP system). Redis can serve as a fast pre check to reduce database load, but the database is the source of truth.
If the cluster has no replication at all (single standalone node): a node restart wipes all counts. Acceptable only for development or non critical internal tooling.
If the business requires zero false negatives (no user is ever allowed above the limit, even transiently): the asynchronous replication model disqualifies Redis. Move to a synchronous CP store or accept the tradeoff consciously.

Write your own design review now. Choose one of these systems:
A distributed lock controlling access to a payment processor (one charge per order)
An inventory reservation system (decrement stock, never go negative)
A session token store for authentication

For each, complete all sections: normal operation guarantee, failover guarantee, failure mode table, mitigations, observability SLAs, and the explicit rejection conditions.

Pitfalls.

Pitfall 1: Treating an acknowledged write as durable.
The fix: Never use Redis as the sole record of a write that cannot be lost. If you write to Redis and then return success to the user without writing to a durable store, you have made Redis your database. Add a synchronous write to a durable store, or accept that the data has a loss window.

Pitfall 2: Using in production to inspect state.
The fix: KEYS blocks the server for O(N) time across the full keyspace. Use SCAN with a cursor and a MATCH pattern. This was covered in L3, but it is worth repeating here because it appears in debugging and monitoring scripts that developers run "just once" in production.

Pitfall 3: Assuming Redlock is safe for correctness critical locks.
The fix: For any lock guarding a non idempotent operation on an external resource (database write, payment charge, file creation), use a fencing token from a strongly consistent store. Redis based locks are appropriate for soft coordination only. Read the Kleppmann critique of Redlock before committing to it in a high stakes context.

Pitfall 4: Running cache and durable state on the same instance with an eviction policy.
The fix: Cache data should live on a Redis instance with an appropriate eviction policy (allkeys lru, allkeys lfu). Durable state, rate limit counters, session tokens, locks, should live on a separate instance with noeviction, so that memory pressure on the cache never silently deletes your application state.

Pitfall 5: Setting TTLs without modeling what a miss means.
The fix: Every TTL is an implicit assertion: "If this key is missing, behavior X is acceptable." Before setting a TTL, finish that sentence. If the answer is "the user gets an error" or "the counter resets to zero and the user can bypass the limit," you either need a longer TTL, persistence, or a different data store.

Pitfall 6: Not planning for Lua script latency.
The fix: A Lua script that calls external resources, loops over thousands of keys, or performs expensive computation blocks the entire Redis server for its duration. Profile scripts before deploying. Set a soft limit on script execution time. Prefer short, targeted scripts over omnibus logic.

Pitfall 7: Using Cluster for multi key atomic operations without hash tags.
The fix: Redis Cluster assigns each key to a hash slot, and multi key operations (MGET, MSET, transactions, Lua scripts) must have all keys in the same slot. Use hash tags, a substring in curly braces in the key name, to force co location: and will always share a slot. Without this, multi key operations return CROSSSLOT errors in production.

Pitfall 8: Conflating Pub/Sub fire and forget with a durable queue.
The fix: If a subscriber is disconnected when a Pub/Sub message is published, the message is lost. Use Redis Streams with consumer groups (L8) if your use case requires at least once delivery. Use a dedicated message broker if you need complex routing, replay, or strong ordering guarantees across a cluster.

Pitfall 9: No runbook for "Redis is down."
The fix: Before you ship Redis into the critical path, write and test the degraded mode behavior. Does your application fail open or fail closed? Does it queue writes and replay them? Does it fall back to the database? "We'll figure it out when it happens" is not an architecture.

Pitfall 10: Ignoring memory fragmentation.
The fix: A high mem fragmentation ratio (check ) means the OS allocator has fragmented physical pages and your effective memory capacity is lower than maxmemory. Defragmentation can be enabled in newer Redis versions. Monitor this metric and include it in capacity planning; a sudden fragmentation spike often precedes OOM conditions.

Terms Used.

Replication lag, The delay between a write being applied on the primary and the same write being applied on a replica. Measured in bytes of replication offset or estimated milliseconds; determines the data loss window on failover.

Linearizability, A correctness property where every operation appears to take effect atomically at a single moment in time between its invocation and response. Redis does not provide linearizability across replication by default.

WAIT, A Redis command that blocks the client until a specified number of replicas have acknowledged all prior writes from that connection, or until a timeout. A best effort synchronization tool, not a transactional commit.

Fencing token, A monotonically increasing number associated with a lock acquisition, passed to the protected resource. The resource rejects writes from lock holders presenting a token lower than the highest seen, preventing stale lock holders from corrupting state.

Redlock, A distributed locking algorithm that acquires a lock on a majority of N independent Redis instances to tolerate single node failure. Subject to the fencing problem; appropriate only for soft coordination where occasional duplicate execution is tolerable.

Split brain, A scenario where two nodes simultaneously believe they are the authoritative primary, leading to conflicting writes and diverged state.

Fail open / fail closed, Fail open means granting access when the enforcing system is unavailable; fail closed means denying access. Rate limiters should generally fail closed. Authentication systems almost always should.

Hash tag, A substring enclosed in in a Redis key name. Redis Cluster uses only the hash tag portion to compute the hash slot, allowing multiple keys to be co located on the same node and eligible for multi key atomic operations.

mem fragmentation ratio, The ratio of used memory rss (memory held by the OS for Redis) to used memory (memory Redis believes it is using). A high ratio indicates fragmentation; effective capacity is lower than configured maxmemory.

Idempotency, A property of an operation such that applying it multiple times produces the same result as applying it once. Idempotent operations are safe to retry after a failure without fear of duplicate effects; they are the primary defense against the "was the write applied?" uncertainty that distributed systems introduce.

Reconciliation, A process (often a periodic background job) that compares two stores or states and corrects divergences. The fallback correctness mechanism when real time consistency is not achievable.

Eviction, The removal of a key by Redis when maxmemory is reached, according to the configured eviction policy. Different from key expiration (TTL driven). Eviction is silent by default and must be monitored via evicted keys.

noeviction, An eviction policy that returns an error on write commands when maxmemory is reached, rather than silently removing keys. Appropriate for stores where data loss via eviction is unacceptable.

Going Deeper.

This lesson synthesized the full Redis curriculum. If you want to push further:

Understand the CP/AP tradeoff formally. Read the original CAP theorem paper by Eric Brewer and the follow up by Gilbert and Lynch, then read Kyle Kingsbury's "Call Me Maybe" series on Redis, it documents real world consistency failures under partition. This grounds everything in this lesson in empirical evidence.

Read the Kleppmann vs. Antirez debate on Redlock. Martin Kleppmann's "How to do distributed locking" and Salvatore Sanfilippo's response are both available online. Reading both sides gives you the vocabulary and the arguments to make an informed call in a design review.

Study etcd and ZooKeeper. These are CP stores that provide linearizable writes, watch notifications, and leader election with fencing tokens. Knowing what they offer and at what latency cost clarifies exactly when to reach for them instead of Redis.

Operate Redis in staging under failure injection. Use tools like to introduce network delay, kill primaries intentionally, and observe failover behavior. Reading about replication lag is one thing; watching your application drop writes in a controlled environment builds the instinct that makes you a better architect.

Design your own hybrid architecture. The pattern that works in practice: Redis as a fast lane for reads and soft controls (cache, rate limiting, session), a relational database as the system of record for correctness critical state, and a reconciliation or dual write layer that keeps them aligned. Designing and stress testing this boundary is the graduate level exercise that no lesson can replace, it requires your specific use case, your failure budget, and your team's operational maturity.
This is the final rung of the Redis curriculum. The mental model to carry forward: Redis is one of the most useful tools in the stack, and it will silently betray you the moment you ask it to be something it is not. The architect's job is to know the exact boundary, state it clearly in design documents, and build the mitigations that live outside that boundary. Every tradeoff documented here is a tradeoff you can own, the ones that hurt are the ones no one wrote down.


Part 15. Debug.

Redis: Debugging at Staff Level.
How an in memory, single threaded, asynchronously replicated store actually fails, and the ordered moves that corner each failure instead of chasing symptoms.

Most Redis "bugs" are not bugs in Redis. They are collisions between four of its defining properties and an application that quietly assumed those properties away: it is single threaded (one slow command stalls everyone), it lives in RAM (memory is a hard ceiling, not a soft one), it forgets on purpose (TTLs and eviction silently remove data), and it replicates asynchronously (an acknowledged write can still vanish on failover). A staff engineer debugging Redis is usually finding the place where the code trusted a guarantee Redis never made. This page is the playbook for doing that fast. It assumes the tools page for the instruments and the concepts ladder for the vocabulary.

How this layer fails.

The characteristic failure modes of Redis are specific, and naming them is half the diagnosis:
Head of line blocking from one expensive command. Because there is a single thread, an unbounded HGETALL, SMEMBERS, KEYS, or a heavy Lua script does not merely make itself slow, it freezes every other client behind it. Latency spikes system wide while the CPU is busy on one caller's O(N) request. This is the single most common "Redis is slow" root cause.
Memory ceiling behavior change. When the dataset reaches maxmemory, Redis's behavior changes discontinuously according to the eviction policy: it starts discarding keys (/) or rejecting writes (noeviction). Neither is a crash, so it is easy to miss, the app just starts getting misses or write errors that weren't there yesterday.
Silent data disappearance. A key that "should be there" isn't, because a TTL expired, an eviction policy dropped it under memory pressure, or a failover promoted a replica that never received the write. All three look identical from the application (GET returns nil) and none of them raise an error. Distinguishing which disappearance you're looking at is the whole game.
Persistence stalls masquerading as latency bugs. A BGSAVE fork or an AOF rewrite on a large dataset copies memory pages under copy on write; on a big instance this fork and the subsequent write pressure stall the event loop periodically. The symptom is rhythmic latency spikes that SLOWLOG can't explain because no command was slow.
Replication lag and failover write loss. Replicas apply the primary's stream asynchronously. A lagging replica serves stale reads; a failover during that window promotes a replica missing the primary's most recent writes, and those writes are simply gone. The application saw a successful SET and is now staring at data that doesn't exist.
Stampede / thundering herd. A hot key expires and hundreds of concurrent requests all miss at once, all fall through to the backend, and all try to recompute and rewrite it simultaneously, converting a cache into a load amplifier at exactly the worst moment.
Client side and connection failures dressed as server problems. Connection pool exhaustion, a slow consumer with a ballooning output buffer, a client library inserting surprise round trips, or timeouts set below the real p99, all present as "Redis is broken" when Redis is fine.
Cross slot and encoding surprises in Cluster. A multi key command that worked on a single instance fails once the keys hash to different slots; or a value silently falls out of its compact internal encoding as it grows, and memory jumps for no visible reason.

The triage sequence, the first fifteen minutes.

The order below is not arbitrary. It runs from the cheapest, most likely, most catastrophic if true checks toward the subtle ones, so you rule out the things that are both common and system wide before you go spelunking.
INFO first, read the vital signs before forming a theory. In under a minute you are checking: is used memory near maxmemory and is evicted keys climbing (memory ceiling behavior)? Did the last BGSAVE/AOF write succeed (rdb last bgsave status, aof last write status)? On a replica, is master link status up and master last io seconds ago small (replication healthy)? What is the hit rate and ops/sec? This first look eliminates or confirms the whole system causes, memory pressure, failed persistence, broken replication, that would otherwise waste an hour of command level hunting. You check it first because if it's the answer, nothing downstream matters., is one command shape eating the single thread? If step 1 was clean, the next most common cause is head of line blocking. Read SLOWLOG not for the single slowest entry but for the repeating command shape, and look at its arguments, a slow is a data model problem (an unbounded hash), not a Redis problem. This is second because it's the most likely command level cause and the fix is concrete.
/, if latency is bad but SLOWLOG is clean. A clean SLOWLOG under bad latency is itself a strong signal: the stall is out of band. LATENCY will time stamp fork events, expiry cycles, and AOF activity and often name the cause. This is third because it catches exactly the residue the first two steps leave behind.
Measure round trip from the app host. Only now, having cleared server internal causes, do you test the path between application and Redis. If server side latency is clean but round trip is bad, the fault is the network, the connection pool, or the client, a completely different investigation. Doing this earlier tempts you to blame the wire for a problem inside the server.

The discipline is: whole system health becomes single thread contention becomes out of band stalls becomes the network. Each step is cheap and each rules out a category, so by minute fifteen you've localized to a layer rather than a guess.

Localizing the fault, cutting the search space in half.

Redis debugging has a handful of clean bisections that turn a vague symptom into a bounded one:
Server or client? Latency from two vantage points. Compare run on the Redis host against the same run from the app host. If the local number is fine and the remote number is bad, everything between the two, network, pool, client library, is suspect and Redis itself is exonerated. This single comparison eliminates half the possible causes in one move.
Data or timeline? SLOWLOG vs. LATENCY. SLOWLOG sees only time spent inside a command; LATENCY sees stalls the event loop suffered regardless of any command. If the offender shows in SLOWLOG, it's a command/data shape problem you fix in the app. If latency is bad but SLOWLOG is empty, it's an out of band event (fork, expiry, AOF, swap) you fix in configuration or provisioning. Which log lights up bisects the entire problem space.
Which disappearance? Reproduce the missing key deliberately. When a key is unexpectedly gone, you have three suspects, TTL, eviction, failover. Check TTL on a sibling key that should still exist (is expiry firing too aggressively?); check evicted keys in INFO and whether you're at maxmemory (eviction?); check replication and whether a failover happened in the window (lost write?). Each has a distinct fingerprint, and confirming one rules out the other two.
Primary or replica? Read the same key from both. For "stale data" complaints, GET the key on the primary and on the replica the client actually reads from. If they differ, you've localized to replication lag, and master last io seconds ago quantifies it. If they agree, the staleness is in the application's own caching, not Redis.
Bisect the keyspace by prefix. For "memory is growing" or "something is wrong with a feature's data," a census with splits the keyspace by feature and points at the growing prefix, turning "Redis is full" into "the prefix stopped being trimmed."
Bisect a Lua/transaction problem by shrinking it. A script or block behaving wrongly gets cut in half: run the first few commands, inspect state, run the rest. Because per command execution is atomic and ordered, you can reason precisely about the intermediate state at any cut point.

The hard bugs.

1. The stampede (thundering herd). A hot key expires; a burst of concurrent requests all miss, all recompute, all hammer the backend and each other. The nightmare property is that it is load triggered, it only appears at the traffic level where the herd is big enough, so it never shows in testing and always shows on your biggest day. A staff engineer corners it by first proving it: watch keyspace misses and backend call count spike in lockstep the instant a hot key's TTL fires. Then the fix is structural, not incidental, request coalescing / a short per key recompute lock so exactly one caller rebuilds, jittered TTLs so a cohort of keys created together doesn't expire in the same instant, and probabilistic early recomputation so the value is refreshed before it expires. TTL alone never prevents this; that's the trap. See the stampede lesson.

2. The failover write loss window. A client SETs a value, gets an OK, the primary dies before replicating it, a replica is promoted, and the write is gone, with no error anywhere. This is a true heisenbug of distributed Redis: it only manifests in the narrow window between an un replicated write and a failover, so it's rare, non reproducible on demand, and devastating when the data was a payment or a uniqueness claim. You corner it not by "fixing Redis", asynchronous replication makes the loss possible by design, but by refusing to make Redis the system of record for anything that can't tolerate it: idempotency keys and fencing tokens so a replayed or lost operation is safe, reconciliation against a durable store as the real backstop, and WAIT to reduce (not eliminate) the window where the guarantee matters. The staff move is recognizing the class of data that must never live only in Redis. See the consistency lesson and consensus & replication.

3. The periodic fork stall. Every N minutes, latency spikes across all clients for a few hundred milliseconds, then recovers. SLOWLOG is clean because no command was slow. This is the persistence fork: BGSAVE or AOF rewrite copies pages under copy on write, and on a large instance the fork itself plus the ensuing memory pressure stalls the event loop. It's a prod only bug because it scales with dataset size and write rate, invisible on a small test set. You corner it by correlating spike timestamps against the persistence schedule; when they line up with fork events, you've found it. The remedies are operational (persist on a replica rather than the serving primary, tune the save policy, provision for the fork's memory overhead), not a code fix.

4. The synchronized expiry avalanche. Millions of keys created in the same burst (a bulk import, a cache warm) with the same TTL all expire in the same instant, and the background expiry cycle plus the sudden flood of misses spikes both CPU and backend load simultaneously. It's insidious because the cause happened hours earlier at write time, not when the pain appears. You corner it by spotting the pattern, a latency/miss spike at a fixed interval after a known bulk write, and prevent it by jittering TTLs at creation so the expiry is spread across a window instead of a spike.

5. The encoding cliff and the slow growing giant key. A hash, set, or sorted set sits happily in its compact internal encoding until it crosses the size threshold, "upgrades" to the general representation, and memory (and per operation cost) jumps. Meanwhile a list or stream that a producer forgot to cap grows without bound until a formerly instant LRANGE/HGETALL becomes a thread freezing O(N) monster. Both are slow motion bugs, nothing is wrong until, one day, it is. You corner them with to confirm a structure fell out of its compact form and to surface the giant, then trace back to the code path that stopped bounding growth (a missing MAXLEN on a stream, an LTRIM that never runs, a set that only ever gets SADD).

False trails.

These are the symptoms that reliably send people to the wrong cause:
"Redis is slow" becomes people scale Redis up. Almost always it is one O(N) command head of line blocking the single thread, or an out of band fork stall. Adding RAM or CPU doesn't help a single thread stuck on one caller's HGETALL. SLOWLOG/LATENCY find the real cause; provisioning masks it at best.
"The key vanished" becomes people suspect a bug in their write path. The write was fine; a TTL expired it, eviction dropped it under memory pressure, or a failover lost it. Chasing the writer wastes hours, check expiry, eviction, and failover first.
High latency becomes people blame the network. Sometimes true, but if Redis's own shows internal stalls, the network is innocent. Measure both vantage points before touching the network.
Low hit rate becomes people raise TTLs. If eviction is dropping hot keys under memory pressure, longer TTLs make it worse by keeping more data resident. The real fix is more memory headroom or a better eviction policy, check evicted keys before touching TTLs.
"Pub/Sub is dropping messages" becomes people debug Redis. Pub/Sub is fire and forget by design: a subscriber not connected at publish time never receives the message, and there is no bug to find. The real answer is that Pub/Sub was the wrong tool and the use case needed Streams. See the messaging lesson and message queues.
A multi key command "broke after we scaled" becomes people suspect corruption. In Cluster, keys on different hash slots can't participate in one multi key command; the fix is hash tags to co locate them, not a data integrity investigation.
mem fragmentation ratio looks high becomes people think there's a leak. High RSS relative to logical memory is fragmentation, a different problem from data growth, with different remedies. Reading the wrong number sends the fix in the wrong direction.

When to stop debugging.

A staff engineer knows that root cause is a luxury the customer isn't paying for during an outage. The judgment is: stabilize first when the system is actively hurting, root cause after, and never lose the evidence in between.

Stop root causing and mitigate now when: the instance is at or over maxmemory and writes are failing or hot data is being evicted; latency is degrading every client and you have a rollback or a traffic shed available; a failover has left you unsure whether data is consistent; or a stampede is amplifying load in real time. In each case the mitigation is faster and safer than the diagnosis, raise the ceiling or shed load or roll back the deploy that changed key behavior, and the fault will still be there to study once customers stop feeling it.

But mitigate without destroying the evidence, because in memory state is uniquely perishable, a restart erases the very keyspace, counters, and buffered logs you'd need to understand what happened. So before you restart or fail over: capture INFO (all sections), pull SLOWLOG and (both are in memory ring buffers that a restart wipes and traffic overwrites), snapshot the relevant metrics window, and if the mystery is in the data, take an RDB snapshot before changing anything so the smoking gun is preserved on disk. Prefer mitigations that keep evidence: shedding traffic or failing reads over to a replica preserves the sick primary's state for autopsy, whereas a hard restart destroys it.

The line to hold: reach for a permanent config or code change only after the fire is out. Changing the eviction policy, the persistence schedule, or a key's TTL in the middle of an incident, under pressure, without knowing the cause, is how a one hour outage becomes a three hour one. Stabilize, preserve, then diagnose. See SRE reliability engineering for the incident discipline this sits inside.

See also.
Tools, the instrument panel
Concepts ladder
Caching patterns & stampede control (L04)
Consistency tradeoffs & system design (L10)
Sibling guides: Caching Message queues SRE reliability engineering


Part 16. Tools.

Redis: Tools.
The staff engineer's instrument panel for an in memory, single threaded data store, what each tool actually tells you, when to reach for it, and what it can never see.

Redis makes debugging deceptively easy and dangerously easy at the same time. Easy because the server is single threaded and introspective, it will happily tell you what it is doing, how much memory it holds, and which command just blocked it. Dangerous because some of the most obvious tools (KEYS, MONITOR, a naive ) will themselves stall the very server you are trying to diagnose. A staff engineer's edge here is knowing which instrument is safe to reach for under production load, and which one turns an investigation into a second incident.

This page assumes the vocabulary from the concepts ladder, single threaded execution, the keyspace, eviction, persistence, replication. If a term here is unfamiliar, that ladder is the route up.

The toolbox at a glance.

Core tools, deeply., the universal probe.

What it is. The reference client: an interactive REPL and a one shot command runner against any reachable instance.

How a staff engineer actually uses it. Not as a place to type. The tutorial usage is the least of it. The real value is in the diagnostic flags that turn into a purpose built instrument without writing any code. You run from the same host as the application to measure what the app actually experiences, then from a bastion to isolate whether latency is network or server. You pipe output into shell filters to answer "how many keys match and are any of them missing a TTL." You reach for when memory is high but you don't yet know which structure is the culprit. And you use one shot mode inside CI and health checks so a red instance fails a deploy rather than a customer.

One power move. gives you a live, non blocking count of a key family on a production server, the question KEYS answers but must never be used to answer. Combine with a small script that pipes each key to and you get a per family memory census without ever blocking the event loop.

Its blind spot. It shows you one instance's answer to one question at one moment. It cannot tell you about the aggregate over time, about a replica that disagrees with its primary, or about a stall that already ended. For "what happened five minutes ago" you need SLOWLOG, LATENCY history, or your external metrics, the CLI only ever speaks in the present tense.

INFO, the vital signs.

What it is. A single command that dumps grouped server state: server, clients, memory, persistence, stats, replication, keyspace, and more. You can request one section at a time.

How a staff engineer actually uses it. As the first command on any unfamiliar or unhealthy instance, before forming a hypothesis. You are reading a small number of load bearing lines and ignoring the rest: used memory vs. used memory rss and mem fragmentation ratio (is RAM being wasted to fragmentation?); evicted keys and keyspace hits/keyspace misses (is this behaving like a cache or thrashing like an overfull one?); rdb last bgsave status and aof last write status (did the last persistence attempt actually succeed?); connected clients and blocked clients; master link status and master last io seconds ago on a replica (is replication actually flowing?); instantaneous ops per sec as a live pulse. The skill is pattern matching a handful of numbers into a shape, "cache under memory pressure," "replica falling behind," "persistence silently failing", in under a minute.

One power move. Track keyspace hits / (keyspace hits + keyspace misses) as your true cache hit rate and alert on it. A sudden hit rate collapse is often the earliest and clearest signal of a stampede, a bad deploy that changed key names, or an eviction policy quietly dropping hot data, visible here long before latency graphs move.

Its blind spot. INFO is a snapshot of counters, most of them monotonic since start or since last reset. It tells you the state and the totals, not the distribution or the timeline. A perfect looking INFO can hide a 200ms stall that happened between two polls. Pair it with LATENCY and SLOWLOG for the time dimension.

SLOWLOG, the latency confessional.

What it is. An in memory ring buffer of commands whose execution time exceeded a configurable threshold, with the timestamp, duration, arguments, and client for each.

How a staff engineer actually uses it. SLOWLOG is where you catch the single expensive command that a fast average is hiding. Because Redis is single threaded, one command, an HGETALL on a hash that grew to a million fields, a SMEMBERS on a huge set, a, an unbounded ZRANGEBYSCORE, doesn't just make that request slow, it makes every other client wait behind it. You set the threshold low enough to catch these but high enough not to log everything, then read the log looking not for the slowest single entry but for the repeating one: the command shape that shows up over and over is the systemic problem. Crucially, the duration recorded is pure command execution, it excludes network and the time the request spent queued, so a command in SLOWLOG is genuinely doing expensive work on the CPU, not just slow to arrive.

One power move. When a p99 spike is reported, and immediately look at the arguments, not just the command name. being slow is not a Redis problem, it is a data modeling problem: someone let a single hash grow unbounded. SLOWLOG turns "Redis is slow" into "this specific key outgrew its access pattern," which is a fix you can actually ship.

Its blind spot. It only captures time inside command execution. A stall caused by something outside the command path, a fork for BGSAVE, a big AOF rewrite, swap, a slow client draining a huge output buffer, will hurt every client's latency yet leave SLOWLOG nearly empty. When latency is bad but SLOWLOG is clean, the cause is almost always one of those out of band events, and LATENCY is your next stop.

LATENCY (history / doctor / reset), the event loop stall detector.

What it is. Redis's built in latency monitoring: it samples spikes on the event loop, tags them by likely cause (fork, expire cycle, command, AOF, and so on), and renders a human readable analysis with suggestions.

How a staff engineer actually uses it. This is the tool for the class of problem SLOWLOG can't see, the periodic, correlated stall where "everything got slow for 300ms and then recovered." You enable latency monitoring with a threshold, let it run across the window when spikes happen, then read the history to see what Redis itself blames. When the spikes line up with fork events, you now suspect persistence (a big RDB snapshot or AOF rewrite on a large dataset copying pages under copy on write); when they line up with expire cycles, you suspect a wave of TTLs firing at once. is genuinely useful as a second opinion because it encodes the maintainers' knowledge of what typically causes each spike type.

One power move. Correlate LATENCY spike timestamps against your persistence schedule and your TTL expiry pattern. A huge fraction of "mysterious periodic Redis latency" resolves to either fork time on snapshots or a synchronized expiry stampede from setting the same TTL on millions of keys created in the same burst, both of which LATENCY will time stamp for you and neither of which SLOWLOG will show.

Its blind spot. It measures stalls the Redis process observed on its own event loop. It cannot see latency that lives in the network, the client library, connection pool contention, or DNS. If from the app host is bad but Redis's own LATENCY history is clean, the problem is between the app and Redis, not inside Redis.

MEMORY (usage / doctor / stats), the RAM accountant.

What it is. A family for memory introspection: estimates the bytes a specific key consumes including overhead, breaks down allocation by category, and flags likely problems.

How a staff engineer actually uses it. When memory is climbing toward maxmemory, the question is never "how much RAM are we using" (INFO answered that) but "what is using it and can I trim it." You sample with or to find the fat keys, then the suspects to confirm. The staff insight is that Redis overhead is per key: a million tiny keys can cost more in bookkeeping than a few large values, and will often point at exactly that. You also watch mem fragmentation ratio, a ratio well above 1 means the OS has handed Redis far more RSS than it is logically using, which is a fragmentation problem with different remedies than "too much data."

One power move. Before an anticipated memory crunch, run a driven census per key prefix to build a memory budget by feature. When pressure hits, you already know which prefix to shorten TTLs on or evict, instead of discovering your data model live during an OOM.

Its blind spot. is an estimate, and on large aggregate types it samples rather than walking every element, so it can undercount a pathological structure. And no memory tool explains why a key got big, that a producer stopped trimming a stream, or a set is accumulating members that are never removed. Memory tools find the fat key; only the code and the access pattern explain how it got fat.

MONITOR, the firehose (handle with care).

What it is. A debugging stream that echoes every command the server processes, in real time, to your client.

How a staff engineer actually uses it. Sparingly, and almost never on a busy production primary. Its legitimate use is on a staging instance or a quiet replica when you need ground truth about exactly what a client library is sending, the serialization, the argument order, the surprise SELECT or AUTH or extra round trip your ORM inserts. When a client "isn't doing what the code says," MONITOR settles the argument in seconds.

One power move. Point an application integration test at a dedicated Redis, run one user flow, and capture the MONITOR stream: it becomes a precise, reviewable record of every command that flow generates, perfect for catching an N+1 pattern where the app fires a hundred GETs it could have batched with one MGET or a pipeline.

Its blind spot, and its danger. MONITOR imposes real overhead: the server must format and ship every command to your connection, which on a high throughput instance can measurably slow the whole server and flood your terminal into uselessness. It is an observation that changes the system. On a hot production box it can itself become the incident. Treat it as a scalpel for quiet instances, never as a monitoring strategy.

SCAN family, the safe keyspace walk.

What it is. Cursor based iterators (SCAN over the keyspace, HSCAN/SSCAN/ZSCAN over big aggregate values) that return a slice of results plus a cursor to resume, so you never hold the server for the full traversal.

How a staff engineer actually uses it. As the categorical replacement for KEYS and for any operation that would otherwise touch a whole large collection at once. Because the single thread is sacred, walking a million key namespace or a million field hash must be chunked, and SCAN's cursor is how you do it without a multi hundred millisecond stall that freezes every other client. You accept SCAN's contract in return: it guarantees keys present for the whole scan are returned and won't return a key twice within one full pass, but a live keyspace means you may miss keys created mid scan or see churn, which is the correct tradeoff for a system that must stay responsive.

One power move. Any maintenance job, mass expiring stale keys, migrating a naming scheme, auditing for keys missing a TTL, should be SCAN driven with a bounded COUNT hint and a small sleep between batches, so cleanup never competes with production traffic for the event loop. This is the difference between a background chore and a self inflicted outage.

Its blind spot. SCAN gives you keys, not a consistent snapshot. You cannot reason about the keyspace as it existed at one instant, and you cannot trust a count derived from SCAN to be exact on a mutating server. For "how many keys total" trust; use SCAN for "which keys, roughly, matching this shape."

Choosing under pressure.

The instinct to reach for the interesting tool is the enemy under load. Match the tool to the symptom:
"Redis is slow / latency is up." Start with INFO (is memory near maxmemory, are evictions climbing, is a replica lagging, did persistence just fire?). Then, is one command shape eating the thread? If SLOWLOG is clean, go to /, the cause is out of band (fork, expiry wave, AOF). Only after that do you measure round trip with to rule in/out the network. The order matters: it moves from cheapest and most likely (a fat command, memory pressure) to subtler out of band stalls, and finally to the network, so you don't blame the wire for a HGETALL.
"Memory is climbing / we're about to OOM." for the shape (real growth vs. fragmentation, check mem fragmentation ratio). Then / to find the fat keys, to confirm, for a second opinion. Decide: trim TTLs, evict a prefix, or fix the producer that stopped trimming. Reaching for eviction policy changes first is a mistake, understand what is growing before you change how Redis discards.
"The cache isn't helping / backend load spiked." Compute hit rate from (keyspace hits vs. keyspace misses). A collapsed hit rate points at a stampede on an expired hot key, a deploy that renamed keys, or eviction dropping hot data, three very different fixes. This is your fastest route from a backend symptom to a Redis root cause. See the caching guide for the mitigation patterns.
"A client is misbehaving / connections are exhausted." to see who is connected, what each is running, and, critically, output buffer sizes. A single slow consumer with a ballooning output buffer (common with Pub/Sub or a huge reply) can pin memory and latency. On a quiet instance, MONITOR for one flow to see the exact command stream. Never MONITOR the hot primary to chase this.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation. Everything below is configured before you need it, so the data already exists when the pager goes off.
Turn on SLOWLOG with a deliberate threshold, and export it. A SLOWLOG you read for the first time during an incident only holds the last few entries in its ring buffer, often already overwritten by the flood. Scrape it into your metrics/log pipeline continuously so you have history, and set the threshold low enough to catch genuine offenders without logging every command.
Enable latency monitoring in the baseline config. LATENCY only records spikes above its threshold while monitoring is on. Enable it as standard config on every instance so the fork stalls and expiry waves are already time stamped when you go looking, instead of you enabling it and then waiting for the problem to recur.
Alert on the derived signals, not just the raw ones. Cache hit rate (from keyspace hits/keyspace misses), eviction rate (evicted keys delta), replica lag (master last io seconds ago), memory headroom against maxmemory, and persistence success (rdb last bgsave status, aof last write status). These are the numbers that turn silent degradation into a page. A failing background save that nobody alerts on is a data loss incident waiting for the next restart. Pipe latency percentiles and these counters into your platform, see SRE reliability engineering for how these become SLOs.
Standardize a key naming convention and enforce TTL discipline. Colon delimited namespaces  are what make audits, per prefix memory censuses, and targeted eviction possible at all. A keyspace without a convention is a keyspace you cannot instrument. Equally, an audit job that flags keys missing a TTL catches the unbounded growth bug before it becomes an OOM.
Keep a quiet instance you can safely MONITOR. Because the most powerful command level tool is too dangerous for the hot primary, having a replica or staging instance that mirrors real client behavior means you can use MONITOR and heavy sampling freely when you need ground truth.
Know your persistence and fork cost in advance. Measure how long a BGSAVE fork stalls the event loop on your actual dataset size before production, so that when LATENCY blames fork during an incident you already know whether that is normal for your data volume or a regression. This ties directly into the persistence lesson.

See also.
Debugging at staff level, the playbook that uses these instruments
Concepts ladder, the route up, rung by rung
Caching patterns lesson, hit rate, stampedes, and what the tools reveal
Memory & eviction lesson, reading and MEMORY output in context
Caching (guide) SRE reliability engineering Debugging (guide)


Part 17. Dictionary.

Redis, In Memory Data Store: Dictionary.

An exhaustive, alphabetically sorted glossary of Redis terms of art. Each entry is written for clarity; where exact limits or version specifics matter, consult the current official Redis documentation rather than relying on any number cited here.

A.

Append Only File (AOF)
A durability mechanism where Redis logs every write command to a file on disk as it executes, so the log can be replayed to reconstruct the dataset after a restart. AOF trades slightly more disk I/O for finer grained durability than RDB snapshots, and the two modes can be used together. See also: fsync, RDB snapshot.

At Least Once Delivery
A messaging guarantee where a message is delivered one or more times, never zero, but may be delivered more than once if the consumer crashes before acknowledging. Redis Streams with consumer groups provides at least once delivery; consumers must be designed to handle duplicate messages idempotently. See also: consumer group, XACK, idempotency.

Atomicity
The property that an operation or group of operations either fully completes or has no effect, there is no partial state visible to other clients. In Redis, individual commands are atomic by design; groups of commands can be made atomic via MULTI/EXEC transactions or Lua scripts. See also: MULTI/EXEC, Lua scripting, single threaded.

B.

bgsave
The Redis command that triggers a background RDB snapshot asynchronously. Redis forks a child process, which writes the entire dataset to disk using copy on write memory semantics while the parent continues serving requests. See also: RDB snapshot, copy on write, durability.

Bitmap
A Redis data type (built on top of the String type) that lets you set, clear, and count individual bits within a byte string. Useful for compact boolean tracking, e.g., "did user 4,000 log in today?", where each user is represented by one bit position. Commands include SETBIT, GETBIT, and BITCOUNT.

Blocking Command
A command variant that causes the client connection to wait until data becomes available or a timeout expires, rather than returning immediately. BLPOP and BRPOP are blocking versions of LPOP/RPOP used to implement reliable queues without busy polling.

C.

Cache Aside (Lazy Loading)
A caching pattern where the application checks the cache first; on a cache miss it reads from the primary data store, then writes the result into the cache for future requests. The cache only contains data that has actually been requested, so it stays lean, but the first request for any item always incurs the full data store round trip. See also: write through, cache invalidation, cache stampede.

Cache Hit Rate
The fraction of cache lookups that are served directly from the cache rather than falling through to the underlying data store. A high hit rate (close to 100%) means the cache is doing its job; a low hit rate may indicate a working set that is too large for the allocated memory or a poor key design. Monitoring this metric is essential for validating cache effectiveness.

Cache Invalidation
The process of removing or updating a cached entry when the underlying data changes so that stale values are not served. Cache invalidation is notoriously difficult to get right and is one of the two "hard problems" in computer science (the other being naming things). Common strategies include TTL based expiry, explicit DEL/UNLINK, and event driven purge.

Cache Stampede
See thundering herd.

Consumer Group
A Redis Streams concept that lets multiple consumers share the work of processing messages from a single stream. Each message is delivered to exactly one consumer within the group, and consumers must acknowledge messages explicitly with XACK. Consumer groups enable fan out, load balancing, and at least once delivery semantics. See also: Streams, XADD, XACK, XCLAIM, pending entries list.

Copy on Write (COW)
An operating system technique used by Redis during bgsave and AOF rewriting. When the parent process forks, both parent and child initially share the same physical memory pages. A page is only copied when either process writes to it, so memory usage only increases for "hot" pages modified during the snapshot. See also: bgsave, RDB snapshot.

D.

Database (Redis DB)
A numbered namespace within a single Redis instance (0, 15 by default) that isolates keys from other numbered databases. Switching is done with. Note: databases are a soft isolation, they share the same memory and process, and Redis Cluster does not support multiple databases, so database 0 is the conventional choice for cluster aware designs.

Distributed Lock
A mutual exclusion mechanism implemented across multiple independent processes or hosts using Redis, ensuring only one holder can perform a critical section at a time. The simplest form uses to atomically acquire a lock. More robust multi node locking uses the Redlock algorithm. See also: Redlock, fencing token, linearizability.

Durability
The guarantee that committed data survives crashes. Redis offers a spectrum: pure in memory (no durability), periodic RDB snapshots (risk losing recent writes), AOF with configurable fsync (from near zero data loss to full persistence), and combinations of both. The right choice depends on the acceptable data loss window. See also: RDB snapshot, AOF, fsync.

E.

Eviction Policy
The rule Redis uses to decide which keys to delete when maxmemory is reached and new data must be stored. Options include LRU variants, LFU variants, random selection, and noeviction. The policy is set via in the config. See also: maxmemory, LRU, LFU, noeviction.

EVALSHA
A Redis command that executes a previously loaded Lua script by its SHA1 hash rather than re sending the full script text. The script must first be loaded with, after which runs it atomically. This reduces network overhead for frequently called scripts. See also: Lua scripting, atomicity.

EXPIRE
A Redis command that sets a time to live (in seconds) on an existing key. After the TTL elapses, Redis treats the key as if it does not exist and will eventually reclaim its memory. Use PEXPIRE for millisecond precision. See also: TTL, key expiration, lazy expiration.

F.

Failover
The process of promoting a replica to become the new primary when the current primary becomes unavailable. In Redis Sentinel, failover is orchestrated automatically after a quorum of Sentinels agree the primary is truly down. In Redis Cluster, replica promotion is handled by the cluster itself. See also: Sentinel, Redis Cluster, replication, replica lag.

Fencing Token
A monotonically increasing number (e.g., a lock version or Raft term) included with requests that a protected resource can use to reject stale operations from a lock holder whose lease has expired. Fencing tokens make distributed locks safe even when a slow process resumes after its lock expires, preventing two processes from simultaneously believing they hold the lock. See also: distributed lock, Redlock, linearizability.

fsync
A system call that flushes the OS's write buffer to durable storage. Redis AOF supports three appendfsync modes: always (fsync after every write, safest, slowest), everysec (fsync once per second, good balance), and no (let the OS decide, fastest, least safe). See also: AOF, durability.

G.

Geo (Geospatial Index)
A Redis data structure built on sorted sets that stores longitude/latitude pairs encoded as 52 bit geohash integers. Commands like GEOADD, GEODIST, GEOPOS, and GEORADIUS (or the newer GEOSEARCH) enable proximity queries without a dedicated spatial database.

H.

Hash
A Redis data type that maps string field names to string values within a single key, analogous to a dictionary or object. Hashes are efficient for storing records with many fields (e.g., a user profile) because Redis can store small hashes in a compact encoding internally. Key commands: HSET, HGET, HMGET, HGETALL, HDEL. See also: key value store.

Hash Slot
The unit of data partitioning in Redis Cluster. There are 16,384 hash slots, and every key is assigned to exactly one slot by computing. Each cluster node owns a contiguous subset of slots. See also: Redis Cluster, hash tag, MOVED redirection, resharding.

Hash Tag
A substring enclosed in curly braces within a Redis key (e.g., ) that forces the cluster to use only the bracketed portion when computing the hash slot. Two keys with the same hash tag land on the same slot, and therefore the same node, enabling multi key commands and transactions across those keys. See also: hash slot, Redis Cluster.

HyperLogLog
A probabilistic data structure that estimates the cardinality (count of unique elements) of a set using a fixed, small amount of memory regardless of set size, with a small, bounded error rate. Redis implements it as a special string value accessed via PFADD (add element) and PFCOUNT (estimate unique count). Exact counts are not guaranteed; consult Redis docs for current error rate specifications.

I.

Idempotency
The property of an operation that produces the same result whether it is applied once or many times. In Redis Streams and message driven systems, consumer logic should be designed to be idempotent so that at least once redelivery does not cause duplicate side effects. See also: at least once delivery, consumer group.

In Memory
Redis stores its entire working dataset in RAM, which is why reads and writes are extremely fast (sub millisecond). Persistence (RDB/AOF) writes data to disk for durability, but every operation is served from memory. The implication is that the dataset size is bounded by available RAM. See also: maxmemory, durability.

INCR
An atomic command that increments the integer value of a string key by 1. If the key does not exist, it is created with value 0 before incrementing. Related commands: INCRBY, INCRBYFLOAT, DECR, DECRBY. Because Redis is single threaded, INCR is a safe counter without additional locking.

K.

Key
A string that uniquely identifies a value (or data structure) within a Redis database. Keys are binary safe, meaning they can contain any sequence of bytes including null bytes, and they can be up to 512 MB in size (though very long keys are discouraged for performance reasons). A common convention is colon delimited namespacing. See also: key value store, TTL.

Key Expiration
The mechanism by which Redis automatically removes a key once its TTL reaches zero. Redis uses two complementary approaches: lazy expiration (check on access) and active expiration (a background sweep samples random keys with TTLs). See also: TTL, EXPIRE, lazy expiration.

Key Value Store
A data model where every piece of data is stored as a value addressed by a unique key, with no schema imposed on the values. Redis extends the basic key value model by supporting multiple value types (strings, hashes, lists, sets, sorted sets, etc.) rather than treating all values as opaque blobs.

KEYS
A Redis command that returns all keys matching a glob style pattern. Because it blocks the entire server while scanning, KEYS is dangerous in production on large datasets, use SCAN instead for iterative, non blocking key discovery. See also: SCAN.

L.

Lazy Expiration
One of the two expiration strategies Redis uses: a key's TTL is only checked when that key is accessed. If the key is expired at access time, Redis deletes it then and returns a "not found" response. This avoids continuous sweeping but means expired keys can linger in memory until they are next touched. See also: key expiration, TTL, EXPIRE.

LFU (Least Frequently Used)
An eviction policy variant that tracks how often each key is accessed and evicts the key with the lowest access frequency when memory pressure occurs. Redis uses an approximation rather than exact counts for efficiency. Two sub policies: (any key) and (only keys with a TTL). See also: eviction policy, LRU, maxmemory.

Linearizability
A consistency guarantee meaning that every operation appears to take effect instantaneously at some single point in time between its invocation and completion, and results are consistent with a single global ordering. Single node Redis is linearizable for individual commands; distributed locking systems (like Redlock) only approximate it under certain failure models. See also: distributed lock, Redlock, fencing token.

List
A Redis data type implementing a doubly linked list of strings. Elements can be pushed or popped from either end efficiently, making lists suitable for stacks, queues, and activity feeds. Key commands: LPUSH, RPUSH, LPOP, RPOP, LRANGE, LLEN. See also: blocking command.

LRU (Least Recently Used)
An eviction policy that removes the key that was accessed least recently when memory is full. Redis implements an approximated LRU (sampling a configurable number of keys rather than maintaining a full LRU list) for efficiency. Sub policies: (evict any key) and (evict only keys with a TTL set). See also: eviction policy, LFU, maxmemory.

Lua Scripting
Redis allows server side scripts written in Lua to be executed atomically with the EVAL command. Because the entire script runs without interruption in Redis's single thread, it can perform read modify write sequences safely. Scripts are cached by SHA1 hash for reuse via EVALSHA. See also: EVALSHA, atomicity, single threaded.

M.

maxmemory
A Redis configuration directive that caps the amount of RAM Redis will use for data. When the limit is reached, Redis applies the configured eviction policy to make room or returns errors (if noeviction). Setting maxmemory is essential when using Redis as a cache so the process doesn't consume all system RAM. See also: eviction policy, LRU, LFU, noeviction.

Memory Fragmentation
Wasted RAM that arises because the memory allocator cannot pack all live allocations contiguously, gaps left by freed objects are not yet reused. Redis reports the fragmentation ratio in. High fragmentation means Redis's RSS (resident set size) is significantly larger than the logical data size; Redis can defragment memory online when built with the jemalloc allocator.

MOVED Redirection
An error response Redis Cluster returns when a client sends a command for a key whose hash slot is owned by a different node. Smart clients follow the redirect automatically and update their slot map; dumb clients must handle the redirect manually. See also: Redis Cluster, hash slot, resharding.

MULTI/EXEC
A pair of commands that bracket a Redis transaction. Commands issued after MULTI are queued rather than executed immediately; EXEC runs all queued commands atomically in order. If WATCH is used and a watched key changes before EXEC, the transaction is aborted and EXEC returns a null reply. See also: WATCH, optimistic locking, atomicity.

N.

Negative Caching
Caching a "not found" or empty response so that repeated lookups for a missing resource do not repeatedly hit the backing data store. For example, if a user ID does not exist in the database, storing a sentinel empty value in Redis with a short TTL prevents a flood of DB queries for that ID. See also: cache aside, TTL.

noeviction
An eviction policy setting that tells Redis to return an error when it reaches the maxmemory limit rather than evicting any keys. This is appropriate when you must never silently lose data, the application must handle the out of memory error explicitly. See also: eviction policy, maxmemory.

O.

Optimistic Locking
A concurrency control strategy where a transaction proceeds without acquiring locks but checks at commit time whether any watched data changed; if it did, the transaction is retried. Redis implements optimistic locking with WATCH: if a watched key is modified between WATCH and EXEC, the transaction aborts. See also: WATCH, MULTI/EXEC.

P.

Pending Entries List (PEL)
In Redis Streams consumer groups, the PEL is the set of messages that have been delivered to a consumer but not yet acknowledged with XACK. The PEL is how Redis tracks which messages need redelivery if a consumer crashes. The XPENDING command inspects it. See also: consumer group, XACK, XCLAIM, at least once delivery.

Pipelining
A technique where a client sends multiple commands to Redis in one network round trip without waiting for individual responses, then reads all responses at once. Pipelining dramatically reduces latency for bulk operations because network round trip time is paid once instead of once per command. It is distinct from transactions, pipelining is a client side optimization and does not guarantee atomicity. See also: MULTI/EXEC.

Pub/Sub
A messaging pattern where publishers send messages to named channels and subscribers receive all messages published to channels they have subscribed to. Redis Pub/Sub is fire and forget: messages are not persisted, so subscribers must be connected at publish time or they miss the message. For durable messaging, use Redis Streams instead. Key commands: PUBLISH, SUBSCRIBE, UNSUBSCRIBE, PSUBSCRIBE.

R.

RDB Snapshot
A point in time binary dump of the entire Redis dataset written to a file. Redis can create snapshots periodically (via save config directives) or on demand via BGSAVE. RDB files are compact and fast to restore but represent data as of the last snapshot, writes since then are lost on a crash. See also: bgsave, copy on write, AOF, durability.

redis cli
The official command line interface client bundled with Redis. It connects to a Redis server and lets you issue commands interactively or in batch mode, run scripts, monitor live traffic (MONITOR), and inspect server stats (INFO). Example.

Redis Cluster
The built in horizontal scaling and high availability solution in Redis, which shards data across multiple primary nodes using hash slots. Each primary can have one or more replicas. The cluster can continue operating as long as a quorum of primaries (and sufficient replicas to cover slots) are available. See also: hash slot, hash tag, MOVED redirection, resharding, split brain, WAIT command.

Redlock
A distributed locking algorithm proposed by the Redis author that acquires locks on a majority quorum of independent Redis nodes to provide stronger safety guarantees than a single node lock. A lock is considered acquired only if the client successfully locks more than half the nodes within a valid time window. Redlock is controversial, some distributed systems researchers argue it cannot guarantee safety without fencing tokens under certain failure scenarios. Verify current community consensus before using it in critical applications. See also: distributed lock, fencing token, linearizability.

Replica Lag
The delay between a write being applied on the primary and that write appearing on a replica. Replica lag is inherent in asynchronous replication; during high write periods or slow network links it can grow, meaning reads from replicas may return stale data. The WAIT command can force acknowledgment from replicas before returning. See also: replication, WAIT command, Sentinel.

Replication
The mechanism by which a Redis primary streams its command log to one or more replicas, which apply the same commands to maintain a copy of the dataset. Replication is asynchronous by default, providing high throughput but not strong consistency. Replicas can serve read traffic or act as standbys for failover. See also: replica lag, Sentinel, Redis Cluster, WAIT command.

Resharding
The process of moving hash slots (and the keys they contain) from one Redis Cluster node to another, typically to rebalance load or to add/remove nodes. Redis Cluster supports live resharding without downtime using the MIGRATE command under the hood. Clients experience MOVED redirects while the reshard is in progress. See also: Redis Cluster, hash slot, MOVED redirection.

S.

SCAN
An iterative, cursor based command for scanning all keys in a Redis database. Unlike KEYS, SCAN returns a small batch per call and does not block the server, making it safe for production use. The cursor returned by each call must be passed to the next call until it returns 0, signaling completion. Related: HSCAN, SSCAN, ZSCAN for hashes, sets, and sorted sets. See also: KEYS.

Sentinel
A separate Redis process (typically run as a trio or larger odd numbered group) that monitors primary and replica nodes, detects failures, orchestrates automatic failover, and serves as an authoritative source of the current primary address for clients. Sentinel provides high availability for standalone Redis setups without the full complexity of Redis Cluster. See also: failover, replication, replica lag.

Set
A Redis data type storing an unordered collection of unique strings. Sets support O(1) membership testing and efficient set algebra operations (union, intersection, difference) across multiple sets. Key commands: SADD, SREM, SISMEMBER, SMEMBERS, SUNION, SINTER, SDIFF.

Single Threaded
Redis processes all client commands on a single main thread, which means commands are executed one at a time with no concurrent command execution. This design eliminates data races and makes individual commands atomic without locks. Network I/O can use additional threads in modern Redis versions, but the command execution path remains single threaded. See also: atomicity, Lua scripting.

Sorted Set
A Redis data type where each member is a unique string associated with a floating point score. Members are kept sorted by score (ascending) at all times, enabling efficient range queries by rank or score. Sorted sets are commonly used for leaderboards, time series indices, and priority queues. Key commands: ZADD, ZRANGE, ZRANK, ZREM, ZSCORE, ZRANGEBYSCORE. See also: ZADD.

Split Brain
A failure scenario in a distributed system where a network partition causes two or more nodes to each believe they are the authoritative primary, leading to divergent writes that are difficult to reconcile. Redis Sentinel uses a quorum mechanism to prevent split brain during failover; Redis Cluster requires a majority of primaries to be reachable before accepting writes. See also: Sentinel, Redis Cluster, failover.

Streams
A Redis data type modeled after an append only log, where entries are added with XADD and each entry receives a unique auto generated ID (timestamp + sequence). Streams support consumer groups for parallel processing, range queries, and backtracking, making them suitable for event sourcing, message queues, and activity feeds. See also: XADD, XACK, XCLAIM, consumer group, pending entries list.

String
The most fundamental Redis data type, a binary safe sequence of bytes associated with a key. Despite the name, strings can store text, integers, serialized JSON, binary blobs, and more (up to 512 MB). The INCR/DECR family works when the string value is an integer. Strings are the building block that HyperLogLog and Bitmaps are implemented on top of. See also: INCR, Bitmap, HyperLogLog.

T.

Thundering Herd (Cache Stampede)
A situation where a popular cached item expires and many concurrent requests simultaneously miss the cache, all racing to recompute or refetch the value from the backing store at once. This can overwhelm the data store. Mitigations include probabilistic early recomputation, mutex/lock based single filler patterns, and short lived placeholder values. See also: cache aside, negative caching.

TTL (Time To Live)
The remaining lifetime of a key before Redis automatically expires it, expressed in seconds (or milliseconds with PTTL). Check a key's TTL with (returns 1 if no expiry, 2 if key does not exist). Setting TTLs is fundamental for cache use cases to prevent unbounded memory growth. See also: EXPIRE, key expiration, lazy expiration.

U.

UNLINK
An asynchronous alternative to DEL that unlinks the key from the keyspace immediately (making it invisible to clients) but reclaims memory in a background thread. Useful for deleting very large keys (e.g., a set with millions of members) without blocking the event loop. See also: single threaded.

V.

volatile eviction policies
A family of eviction policies that restrict eviction candidates to only keys that have a TTL set, leaving non expiring keys untouched. Includes, and (evicts the key with the shortest remaining TTL). Contrasts with policies that consider every key. See also: eviction policy, LRU, LFU, maxmemory.

W.

WAIT Command
A Redis command that blocks until a specified number of replicas have acknowledged all previous write commands, or until a timeout expires. Used to get stronger durability or consistency guarantees from replication when needed. Returns the number of replicas that acknowledged in time. See also: replication, replica lag, Redis Cluster.

WATCH
A Redis command used before MULTI to mark one or more keys for optimistic locking. If any watched key is modified between WATCH and EXEC, the EXEC is aborted (returns nil). The client should retry the whole transaction. WATCH is automatically cleared after EXEC or DISCARD. See also: MULTI/EXEC, optimistic locking.

Write Through
A caching pattern where every write goes to both the cache and the backing data store synchronously. This keeps the cache always consistent with the database but adds write latency. Often paired with cache aside reads. Contrast with cache aside (which only populates the cache on reads). See also: cache aside, cache invalidation.

X.

XACK
A Redis Streams command that acknowledges one or more messages within a consumer group, removing them from the pending entries list. Unacknowledged messages remain in the PEL and can be reclaimed with XCLAIM after a timeout. See also: Streams, consumer group, pending entries list, XCLAIM.

XADD
A Redis Streams command that appends a new entry to a stream. The id is usually to auto generate a timestamp sequence ID. MAXLEN optionally caps stream length to prevent unbounded growth. See also: Streams, consumer group.

XCLAIM
A Redis Streams command that transfers ownership of a pending message from one consumer to another, used for redelivery when a consumer crashes or stalls. After claiming, the new consumer processes and acknowledges the message. See also: pending entries list, XACK, at least once delivery.

Z.

ZADD
The primary command for adding or updating members in a sorted set. If the member already exists, its score is updated and it is repositioned. The optional flags control whether to add only (NX), update only (XX), only update if new score is greater/less (GT/LT), and whether to increment the existing score (INCR). See also: sorted set.
