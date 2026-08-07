# Redis: The In-Memory Data Store, End to End

Redis is a single-threaded, in-memory data structure server built on one design decision: keep everything in RAM and expose it through a clean, composable command set. That decision explains almost everything else — the speed, the simplicity of atomicity, the durability tradeoffs, and the failure modes you have to design around. Redis started as a key-value store and grew into a genuine platform: cache, session store, message broker, leaderboard engine, distributed-lock building block, and (at scale) a sharded cluster.

By the end of this lesson you will be able to: use Redis's core data types correctly for the access pattern you actually need; manage key lifecycle and avoid the classic KEYS-in-production disaster; build a cache that survives real traffic (including the thundering-herd problem); reason about memory limits and eviction as an architectural declaration, not a tuning knob; make an informed durability tradeoff between RDB and AOF; compose multi-step operations atomically with transactions and Lua; choose correctly between Pub/Sub and Streams for messaging; scale out with replication, Sentinel, and Cluster while understanding exactly what breaks; and — at the top — write a design review that states plainly what Redis guarantees under failure and when you should refuse to use it.

The ten levels build directly on each other: 1–2 give you the storage vocabulary; 3–4 add time and caching discipline; 5–6 confront the two hard physical limits (memory, durability); 7–8 add correctness tools for concurrency and messaging; 9–10 zoom out to distributed operation and the honest architectural verdict.

**How to use this lesson.** Read it top to bottom once for the full arc, then treat it as a reference you can quiz yourself against out loud — each level ends with a "Prove it" hands-on task you can actually narrate and reason through without a keyboard. Ask me to drill any level, quiz you Socratically, or go deeper into any pitfall.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why in-memory means fast; use SET/GET/DEL/EXISTS/INCR/APPEND in redis-cli |
| 2 | Beginner | Choose the right core structure (hash/list/set/sorted set) for a data shape |
| 3 | Novice | Manage key lifecycle deliberately: TTL, expiration mechanics, SCAN vs KEYS |
| 4 | Novice | Design caching patterns and defend against cache stampede |
| 5 | Intermediate | Govern memory with maxmemory and a deliberate eviction policy |
| 6 | Intermediate | Make an informed RDB vs AOF durability tradeoff |
| 7 | Advanced | Write correct concurrent logic: pipelining, MULTI/EXEC, WATCH, Lua |
| 8 | Advanced | Architect messaging correctly: Pub/Sub vs Streams with consumer groups |
| 9 | Expert | Design and operate distributed Redis: replication, Sentinel, Cluster |
| 10 | Master | Reason end-to-end about consistency and write a defensible architecture decision |

---

## Level 1 — What Redis Actually Is: The Key-Value Core

**Capability:** Explain what makes Redis different from a disk-backed database, open `redis-cli`, and execute `SET`, `GET`, `DEL`, `EXISTS`, `INCR`, and `APPEND`. Understand that keys form a single flat namespace, values are typed, and the latency advantage comes directly from RAM — with the caveat that data is gone on crash unless persistence is configured.

**Cluster of concepts:** Redis as an in-memory, single-threaded key-value server; the request/response model over a persistent connection; keys as a flat global namespace; strings as the foundational value type; basic commands; the redis-cli REPL; why "in-memory" is the whole point.

### Teaching

Think of Redis as a cloakroom attendant who keeps every coat on a shelf directly in arm's reach rather than in a back room or a filing cabinet. You hand over a "coat" (a value) with a label you invent (a key); the attendant finds and returns it in microseconds because there is no searching, no query planning, no disk seek. That is the entire architecture: Redis opens a TCP port (default 6379), clients speak a simple text wire protocol (RESP), and commands run against an in-memory store.

**Why in-memory means fast, concretely.** A modern SSD delivers random reads in tens to hundreds of microseconds; a spinning disk is worse by orders of magnitude; main memory delivers data in tens of nanoseconds. That is three to four orders of magnitude faster than disk at the extremes. Practically, a single Redis instance can serve hundreds of thousands of simple GETs per second without strain, while an equivalent disk-backed random-read workload would saturate I/O long before that. The cost is symmetric: RAM is expensive per gigabyte and volatile — the dataset vanishes on crash or restart unless you explicitly configure persistence (Level 6). Redis is not a replacement for your primary database; it is a fast layer in front of it.

**The key namespace is flat.** Every key is a binary-safe string; there is no schema, no table, and no nesting. All keys share one namespace inside an instance (numbered logical databases 0–15 exist via `SELECT`, but they're a soft convenience, not real isolation — and Redis Cluster doesn't support multiple databases at all). The colon-delimited naming convention (`user:1042:email`, `views:page:home`) is purely social — Redis never parses it. You adopt it for human and tooling readability, not because Redis gives it meaning; you cannot, for instance, `GET views:page:*`.

**The string is the foundational type.** Despite the name, a Redis "string" is an arbitrary blob of bytes — text, JSON, a serialized protobuf, or a raw integer. Redis is clever about representation: if a value looks like an integer, it's stored as an actual integer internally, which is exactly what makes `INCR` possible as a single atomic operation rather than a client-side GET→parse→add→SET cycle (which would race under concurrency).

**Single-threaded execution is a feature, not a bottleneck.** Commands run one at a time, serially, with no locks and no interleaving. `INCR views:page:home` is always safe under concurrent load for exactly this reason — you don't need a transaction just to increment a counter. Because each operation typically completes in microseconds, one thread comfortably handles very high throughput. The tradeoff, which recurs at every later level, is that one slow command (a full keyspace scan, a heavy Lua script) blocks every other client for its entire duration.

**The request/response ("ping-pong") model.** By default each command is one network round trip: send, wait, reply, send next. This costs real latency at scale, which sets up pipelining in Level 7.

### Prove it

Stand up a local Redis, connect with `redis-cli`, and build a working page-view counter using `INCR` with a naming convention like `views:page:home`. Explain in plain English why this structurally beats a SQL round-trip for this access pattern — not because SQL is slow in general, but because an in-memory process with no query planner and no locking is faster for this specific shape of work. Verify: check `TYPE` and `OBJECT ENCODING` on your counter key (it should show `int`), and articulate what happens to the counter if you restart Redis without persistence configured.

---

## Level 2 — The Core Data Structures: Hashes, Lists, Sets, Sorted Sets

**Capability:** Choose the right core structure for a given data shape — Hash for a record with named fields, List for a feed/queue, Set for uniqueness and set algebra, Sorted Set for ranking — and write the corresponding command families fluently.

**Cluster of concepts:** Hashes (field/value maps), Lists (ordered push/pop from both ends), Sets (unique members, set algebra), Sorted Sets (members ranked by score); per-structure command families; the principle that the data structure encodes the access pattern, not just the data shape.

### Teaching

Redis ships five value types beyond the plain string (this level covers four; Streams comes in Level 8). Each is not just a container — it is a set of operations Redis executes atomically in optimized server-side code. Picking the wrong one doesn't just waste memory; it forces application-side work Redis could have done in one command.

**Hashes** map string fields to string values under one key — a record, a JSON object, a row. The core commands are `HSET`/`HGET`/`HMGET`/`HGETALL`/`HDEL`/`HINCRBY`. The decisive advantage over storing a serialized JSON string: you can read or write a **single field** without touching the rest — `HSET user:1001 plan enterprise` is one round trip, versus GET-deserialize-modify-reserialize-SET for a plain string. `HGET`/`HSET` on a single field are O(1); `HGETALL` is O(n) in field count — fine for small objects. Internally, small hashes use a compact **listpack** encoding and are promoted to a full **hash table** once thresholds (`hash-max-listpack-entries`/`-value`) are crossed — this matters for memory estimates, and once promoted, a structure does not downgrade even if you delete fields back below the threshold.

**Lists** are doubly linked lists of strings, ordered by insertion — the right station for queues, stacks, and "most recent N" feeds. `LPUSH`/`RPUSH`/`LPOP`/`RPOP` are O(1) because they only touch an end; `LRANGE` is O(s+n); `LINDEX` on an arbitrary middle index is O(n) because it must traverse. The classic capped-feed idiom is `LPUSH` followed by `LTRIM key 0 99` on every write, keeping a feed permanently bounded at 100 entries. `BLPOP`/`BRPOP` give you blocking pop for simple producer/consumer patterns.

**Sets** are unordered collections of unique strings with O(1) membership testing (`SISMEMBER`) and set algebra (`SINTER`/`SUNION`/`SDIFF`). Redis enforces uniqueness for you — no application-side dedup needed. Set algebra costs O(n×m) across set sizes, so prefer `SINTERCARD` with a LIMIT or `SINTERSTORE` for very large intersections. Like hashes, small sets use listpack encoding before promoting to a hash table.

**Sorted sets** (zsets) are the structure that makes new users say "oh, that's clever": a set of unique members, each carrying a floating-point score, kept continuously sorted by score. `ZADD`/`ZSCORE`/`ZRANK`/`ZRANGE`/`ZINCRBY` are the core commands; `ZADD`, `ZRANK`, `ZSCORE` run in O(log n) and range queries in O(log n + k) — Redis maintains the sort order for you rather than requiring an application-side sort on every read. Internally this is a **skip list** plus a hash table: the hash table gives O(1) score lookup by member name, the skip list gives O(log n) ordered traversal. This is the natural structure for leaderboards, rate-limiting windows (member = user, score = timestamp), priority queues, and time-series indexes. Note: adding a member that already exists updates its score rather than creating a duplicate entry — if you need multiple events of the same "type," embed a unique suffix in the member string.

**The decision procedure:** name your access patterns before your data shape ("give me the top 10," "check if this user already did X," "get the last 50 events"), then match: named-field record with per-field updates → Hash; ordered sequence, push/pop ends → List; unique membership, set algebra → Set; ranking, range-by-score → Sorted Set; single scalar or blob → String. If you can't write the target command naturally in pseudocode before opening your editor, you likely have the wrong structure. Common anti-patterns: storing a leaderboard in a Hash and sorting client-side (O(n) per read, defeats the purpose); using a List with `LINSERT` to maintain sort order (O(n) per insert — use a Sorted Set, O(log n)); calling `SMEMBERS`/`HGETALL` on huge structures in production (blocks the single thread) — use `SSCAN`/`HSCAN`/`ZSCAN` to page through instead.

### Prove it

Model a small app three ways: a user profile as a Hash, a recent-activity feed as a List, a leaderboard as a Sorted Set. For each, write one sentence naming what you would lose if you used a plain string or the wrong structure instead — specifically the extra round trips or client-side logic Redis would otherwise have handled natively.

---

## Level 3 — Keys, TTL, and Expiration

**Capability:** Set a TTL at write time or after the fact, check remaining time, remove expiry, understand that expiration is lazy-plus-probabilistic rather than a precise timer, and use `SCAN` instead of `KEYS` for safe production iteration.

**Cluster of concepts:** Key lifecycle and naming conventions; TTL mechanics (`EXPIRE`, `EX`/`PX`/`EXAT` on SET, `PERSIST`, `TTL`/`PTTL`); how expiration actually fires (lazy on access plus background sampling, not a wall-clock timer); `SCAN` with a cursor vs the danger of `KEYS`; keyspace notifications as an awareness item.

### Teaching

**Setting and reading TTLs.** You can attach an expiry at write time (`SET key value EX 1800` for 1800 seconds, or `PX` for milliseconds, `EXAT`/`PXAT` for absolute Unix timestamps), or after the fact with `EXPIRE key seconds`. `TTL key` reports remaining seconds, with two special values you must not conflate: `-1` means the key exists with **no** expiry set, `-2` means the key does not exist at all. Treating both as "not found" is a real bug — an admin session deliberately made permanent with `PERSIST` would be misreported as missing. `PERSIST` strips a TTL, making a key immortal again. Calling `EXPIRE` again on read implements **sliding expiration** — the session expires after a window of inactivity rather than a fixed time from creation.

**How expiration actually fires — the part most people get wrong.** Redis does not run a timer per key (that would be expensive at scale). It uses two complementary mechanisms. **Lazy expiration**: on any access (GET, HGET, EXISTS, anything), Redis checks whether the key's TTL has elapsed; if so, it deletes it right then and returns as if it never existed. **Active expiration**: a background job periodically samples a small random subset of keys with TTLs, deletes the expired ones, and — if the expired fraction in the sample is high — runs again immediately; otherwise it sleeps. The practical consequence: an expired key that nobody ever reads can sit in memory, consuming RAM, for an indeterminate time until either something touches it or the background sweep catches it. `DBSIZE` counts these lingering dead keys too, so it is not a reliable "live key" count. Do not write logic that assumes a key vanishes at the exact TTL instant.

**KEYS vs SCAN.** `KEYS pattern` returns every matching key — but it is an O(N) full-keyspace scan that runs to completion before Redis processes anything else, because Redis is single-threaded. On a keyspace of millions of keys this can block the server for seconds, timing out every other client mid-scan. This is not hypothetical; it's a real, common production outage. `SCAN cursor MATCH pattern COUNT hint` is the safe replacement: it returns a batch plus a cursor, and you repeat the call with the new cursor until it returns `0`. `COUNT` is a hint about internal work per call, not a guarantee of result count. Because `SCAN` iterates a live, changing dictionary rather than a snapshot, it guarantees full coverage but can occasionally return a key more than once — dedupe before any write-side operation driven by a scan. `HSCAN`/`SSCAN`/`ZSCAN` extend the same pattern to hash fields, set members, and sorted-set members.

**Keyspace notifications** let a subscriber react to key expiry (and other key events) via Pub/Sub, enabled with `notify-keyspace-events`. The subtlety: these fire on lazy-expiration-at-access, not at the literal TTL deadline — so a notification's timing follows the same "not exactly on time" rule as expiration itself. Full treatment belongs with Pub/Sub (Level 8).

**Naming conventions** matter for multi-service safety: without a consistent prefix scheme (`service:entity:id`), two services can silently collide on the same key name and overwrite each other's data.

### Prove it

Build a session-token store where each session key auto-expires after a configured inactivity window, refreshing the TTL on every access via `EXPIRE` (or the newer atomic `GETEX`, which closes the tiny GET-then-EXPIRE race window). Use `SCAN` to audit live sessions without blocking the server, and write down precisely why `KEYS` is dangerous in production even though it "works fine" in a toy environment — the answer is about single-threaded blocking duration under real key counts, not about correctness.

---

## Level 4 — Caching Patterns and Stampede Control

**Capability:** Implement cache-aside fluently, explain write-through and write-behind as alternatives, recognize cache invalidation as genuinely hard, and defend against the thundering-herd/cache-stampede failure mode with at least one concrete mitigation. Handle negative caching.

**Cluster of concepts:** Cache-aside (lazy loading) vs read-through vs write-through vs write-behind; cache invalidation strategies and why they're hard; TTL as a coarse invalidation crutch; the thundering-herd/cache-stampede problem; mitigations (per-key locking, request coalescing, probabilistic early recomputation, jittered TTLs); negative caching.

### Teaching

**Four caching strategies, differing in who owns synchronization.** **Cache-aside (lazy loading)** is the default: the application checks the cache, on a miss reads the database and writes the result into the cache with a TTL, and on writes it **deletes** (not updates) the cache key — deleting avoids a race where two concurrent writers interleave and leave a stale value pinned in place; the next reader simply repopulates from fresh database state. **Read-through** shifts population responsibility into the cache layer itself, so application code is simpler but the cache needs to know how to talk to your database (common in managed caching products, less typical talking directly to Redis). **Write-through** writes to cache and database synchronously on every write — never stale, but pays write latency twice and caches data that may never be read. **Write-behind** writes to the cache only and flushes to the database asynchronously later — fast, but data is lost if Redis dies before the flush; this literally trades durability for throughput.

**Cache invalidation is genuinely hard**, not a cliché ("there are only two hard things in computer science: cache invalidation and naming things"). The core problem is keeping two independently-failing systems consistent: you update the database, then try to delete the Redis key, and the delete can fail (network blip, Redis restart) leaving the cache stale for up to the TTL window. Three real strategies, each a different tradeoff: **TTL as a safety net** (even if explicit invalidation fails, staleness is bounded — the question is whether that bound is acceptable for this data); **event-driven invalidation** (publish a change event, a consumer invalidates asynchronously — decouples the write path but adds latency and a new failure mode if the consumer falls behind); **version tagging/cache busting** (`user:42:v7` → `user:42:v8` on update — elegant and race-free, but requires TTL discipline on old versions). There is no perfect strategy; the job is choosing the tradeoff your application can tolerate. TTL alone is a crutch, not a mechanism — for correctness-critical data (account balances, order status), explicit invalidation on write is required, with TTL only as backstop.

**The thundering herd / cache stampede.** When a hot key expires, every concurrent request for it misses simultaneously and every one queries the database at once — a spike proportional to your traffic, not your engineering. This is normal behavior for a popular key under load, not a pathological edge case; the more effective your cache normally is, the more abrupt the miss spike. Four mitigations you should know:

1. **Per-key locking (mutex).** On a miss, atomically acquire a short-lived lock (`SET lock_key 1 NX EX 5`) before querying the database; only the lock holder repopulates, everyone else waits and retries (ideally re-checking the cache first — "double-check locking" — since someone may have warmed it while they waited). The lock's expiry is critical: without it, a crashed lock-holder deadlocks the cache forever.
2. **Jittered TTLs.** Add a random offset to each TTL (`base_ttl + random(0, jitter)`) so bulk-populated keys don't all expire in the same instant. This solves *synchronized* stampedes across many keys, not a stampede on a single very hot key — both problems matter and need separate answers.
3. **Probabilistic early recomputation (XFetch).** Rather than waiting for expiry, recompute the value probabilistically as expiry approaches, weighted by how long the computation historically takes — the score function is `current_time - (delta * beta * log(random()))`, where `delta` is the last recompute duration. A busy key essentially never has all readers see it expire simultaneously; one request quietly shoulders the refresh before the old value is truly gone.
4. **Request coalescing (singleflight).** At the application layer, collapse multiple concurrent identical requests into one upstream call and share the result with all waiters — this is an application-architecture pattern (Go's `singleflight`), not a Redis feature, but it collapses the fan-out before it ever reaches Redis.

**Negative caching** protects against the miss case nobody thinks about: requests for keys that never existed. Cache the "not found" fact itself with a short TTL (a sentinel value like `"__NULL__"`), so repeated lookups of a nonexistent ID don't each hit the database — without this, an attacker or a bug generating many bogus IDs is effectively a denial-of-service on your backend.

### Prove it

Implement cache-aside in front of a deliberately slow data source (simulate with a sleep). Deliberately trigger a stampede by expiring a hot key under concurrent load and count how many backend calls fire — you should see calls roughly equal to concurrent request count. Add a per-key lock or jittered TTL, measure again, and confirm the mitigated version drops to (ideally) exactly one backend call regardless of concurrency. The point is to see the stampede in numbers, not just believe it in theory.

---

## Level 5 — Memory Management and Eviction Policies

**Capability:** Read `INFO memory` and distinguish `used_memory` from `used_memory_rss`; configure `maxmemory` and choose an eviction policy deliberately, understanding that the choice is a correctness declaration, not a performance dial.

**Cluster of concepts:** How Redis tracks and reports memory; `maxmemory` and what happens at the limit; the eight-policy eviction matrix (`noeviction`, `allkeys-*`, `volatile-*` crossed with lru/lfu/random/ttl); approximate LRU/LFU sampling; internal compact encodings (listpack/intset) and their promotion thresholds; the cache-vs-primary-store distinction the policy encodes.

### Teaching

**Reading memory.** `INFO memory` gives you layered numbers: `used_memory` (bytes the Redis allocator has assigned to your data and structures), `used_memory_rss` (actual physical memory the OS has given the process), and `mem_fragmentation_ratio` (rss/used — well above 1.0, commonly cited around 1.5+, means the OS is holding much more physical RAM than your data logically needs, typically from heavy write-then-delete cycles; below 1.0 means Redis is spilling into swap, which is a red flag). Use RSS, not `used_memory`, for capacity planning — it's the conservative, real number.

**The maxmemory boundary is soft, not a hard cliff.** When `maxmemory` is set and a write pushes usage at or above the limit, Redis first runs the eviction cycle to try to free space, then retries the write; only if it genuinely cannot free enough does it return an error. If `maxmemory` is unset (0), Redis grows unbounded until the OS OOM-killer intervenes and takes the whole dataset with it — always set `maxmemory` explicitly in production, with headroom for the OS.

**The eviction policy matrix has two independent axes.** *Eligibility*: `allkeys-*` (any key is a candidate), `volatile-*` (only keys with a TTL are candidates — keys without one are protected), `noeviction` (nothing is ever evicted; writes error instead). *Selection within the eligible pool*: `lru` (evict least-recently-accessed), `lfu` (evict least-frequently-accessed), `random`, `ttl` (evict soonest-to-expire, only meaningful for `volatile-ttl`). A well-known trap: choosing a `volatile-*` policy on a dataset where TTLs are inconsistently applied means the eligible pool can be empty, and Redis silently behaves exactly like `noeviction` — returning OOM errors — even though you configured an eviction policy.

**Approximate, not exact, LRU/LFU.** True LRU would require tracking exact access time for every key and maintaining a sorted structure over the whole keyspace — too expensive at scale. Redis instead samples a small random pool (`maxmemory-samples`, default 5) and evicts the least-recently-used among just that sample. A sample of 5 is surprisingly effective in practice; raising it to 10 gets closer to true LRU at more CPU cost per eviction, and gains beyond 10 are marginal. LFU works differently: each key carries an approximate 8-bit logarithmic access-frequency counter that also **decays over time** (`lfu-decay-time`), so a key hammered a million times last month but untouched since doesn't permanently block eviction of keys that are hot right now. Rule of thumb: LRU suits temporal access patterns (recent = relevant); LFU suits a persistently-hot minority of keys regardless of recency (a catalog homepage, a popular profile).

**Compact internal encodings.** Small hashes, sets, sorted sets, and short lists use a compact **listpack** (formerly ziplist) encoding — a flat byte array rather than a full hash table or skip list — cutting per-element memory overhead by an order of magnitude. `OBJECT ENCODING <key>` reveals the current representation (`listpack`, `hashtable`, `skiplist`, `embstr`, `raw`, `int`). Crossing configured thresholds (`hash-max-listpack-entries`, etc.) triggers an upgrade to the full encoding — and critically, the structure **does not downgrade** even if you delete elements back below the threshold. A seemingly innocuous schema change (one more field per object) can silently double your memory footprint overnight by pushing every instance across the threshold.

**The intent-declaration principle — this is the core insight of the level.** Every policy choice states an architectural fact about the data: `noeviction` says "this is a primary store; never silently lose a write; error immediately so we can alert and scale." `allkeys-lru`/`allkeys-lfu` says "this is a pure cache; everything is reconstructable; evicting anything under pressure is fine." `volatile-*` says "this instance mixes cache data (TTL'd) with permanent data (no TTL); protect the permanent stuff." Many distributions default to `noeviction`, which is the *safest* default (never silently loses data) but means a cache that fills up starts returning `OOM command not allowed` errors to clients — often a worse outcome in practice than quietly evicting some old entries. Mixing a cache workload and a primary-store workload on the same instance under one policy is a common, dangerous mistake: `allkeys-lru` on a mixed instance can evict a canonical user profile simply because it happened to be least-recently touched.

### Prove it

Configure `maxmemory` on a test instance with `allkeys-lru`, push it past the limit with a write loop, and observe `evicted_keys` climbing in `INFO stats`. Then switch to `noeviction`, repeat, and watch writes fail with an explicit OOM error instead of silent eviction. Write a paragraph on why these opposite behaviors are both correct for their respective use cases — a session cache should evict freely; a canonical payment-pending store should error loudly rather than lose a record.

---

## Level 6 — Persistence: RDB Snapshots and AOF Logs

**Capability:** Explain RDB snapshots (fork + copy-on-write, compact, lossy since the last snapshot) and AOF logging (per-write append, configurable fsync, periodic rewrite); run both together and understand restart precedence; honestly frame Redis durability as real but weaker than a WAL-backed relational database.

**Cluster of concepts:** Why an in-memory store needs durability options; RDB point-in-time snapshots; AOF append-only logging with three fsync policies (`always`/`everysec`/`no`) and rewrite/compaction; using both together; restart/restore semantics; the honest comparison to traditional RDBMS durability.

### Teaching

**The sharpest framing:** RDB is a photograph — periodically, someone photographs every shelf; if the room burns down, you restore from the last photo, and everything after the shutter click is gone. AOF is a running journal — every mutating command is written to the end of a logbook; restoring means replaying every page from the start, which can be nearly current but is verbose and slower to replay. Neither is a WAL-backed relational database: PostgreSQL flushes its write-ahead log *before* acknowledging a commit; Redis, in its default and most common configurations, acknowledges the write to the client *before* fsync completes. That gap between acknowledgement and guaranteed durability is exactly the window a crash can exploit, and its width is a direct function of which persistence mode you chose.

**RDB mechanics.** `BGSAVE` forks a child process that is an exact memory copy of the parent; the child writes the snapshot while the parent keeps serving. **Copy-on-write** makes this safe: the OS marks pages as shared between parent and child, and only copies a page when the parent writes to it — so the child's view stays frozen at fork time. This has two real costs: **memory spikes** (in the worst case, a very write-heavy workload during snapshotting can nearly double the physical memory footprint, and if the OS runs low the OOM killer can take the whole process — losing everything), and **fork latency** (the fork call itself costs time proportional to virtual memory size, visible as `latest_fork_usec` in `INFO stats`, and on large instances can pause the parent for tens to hundreds of milliseconds). `save` directives in config (`save 60 10000` etc.) stack as OR conditions — Redis saves whenever any threshold fires; on a write-heavy system, the shortest-window rule usually governs, and your data-loss window is bounded by the interval to the next triggered snapshot. `SAVE` (no BG-) is synchronous and blocking — never use it in production; only `BGSAVE` or the automatic `save` directives.

**AOF mechanics.** Every write command is appended in RESP text format; restart replays the file from the start. The governing knob is `appendfsync`: `always` fsyncs after every command (near-zero loss, but throughput collapses — a spinning disk might manage only a few hundred fsyncs/sec, so a 10,000 req/s workload can fall to hundreds of req/s); `everysec` fsyncs once per second in the background (worst case ~1 second of writes lost — the pragmatic default for the large majority of use cases: caches, sessions, leaderboards, rate limiters); `no` lets the OS decide when to flush (fastest, but can lose whatever sits in the OS page cache, often tens of seconds). AOF grows unboundedly unless rewritten — **AOF rewrite/compaction** (`BGREWRITEAOF`, or automatic via `auto-aof-rewrite-percentage`/`-min-size`) forks a child that walks the in-memory dataset and writes a minimal equivalent log, replacing the old file atomically once done. This carries the same fork/CoW cost as RDB, and Redis will queue rather than run a simultaneous RDB save and AOF rewrite — but you still need headroom for whichever one runs.

**Using both.** On restart, if AOF is enabled and its file exists, Redis loads from AOF (it's more current); RDB serves as a compact backup if the AOF is corrupted. This RDB+AOF combination — commonly `save` directives plus `appendonly yes` with `appendfsync everysec` — is the standard production shape: bounded loss window (~1 second), a compact recovery/backup artifact, and reasonably fast restarts if the AOF is kept lean via rewrite. The hybrid `aof-use-rdb-preamble yes` format embeds an RDB snapshot at the head of the AOF followed by only the incremental log since the last rewrite, speeding both rewrite and replay.

**The honest limit.** Even `appendfsync always` is not equivalent to a synchronous WAL-backed RDBMS commit in every respect, and it costs enormously in throughput to approach that guarantee. The practical takeaway carried forward to Level 10: Redis durability is real and configurable, but it is not the right place to store data you cannot afford to lose even one second of, without a reconciliation layer elsewhere.

### Prove it

Run an instance with RDB only (disable AOF), write data, kill it with `kill -9` mid-flight, and measure exactly what was lost relative to the last snapshot. Then enable AOF with `everysec`, repeat, and quantify the worst-case loss window in time rather than command count. Benchmark `always` vs `everysec` throughput on a write-heavy loop to make the tradeoff concrete rather than abstract.

---

## Level 7 — Atomicity: Transactions, Pipelining, and Lua Scripting

**Capability:** Use single-threaded execution as a building block for per-command atomicity; use pipelining for throughput (not correctness); use `MULTI`/`EXEC` and `WATCH` correctly, knowing their limits; reach for Lua/Functions for true atomic multi-key read-modify-write; keep scripts fast because they block the whole server.

**Cluster of concepts:** Single-threaded execution as the source of per-command atomicity; pipelining as a throughput tool, not an atomicity guarantee; `MULTI`/`EXEC` (queued, no rollback on logic errors, only on syntax errors); `WATCH` for optimistic locking; Lua via `EVAL`/`EVALSHA` and Functions for atomic multi-key logic; the tradeoff of keeping scripts short.

### Teaching

Because Redis runs one command at a time with no interleaving, `GET` and `INCR` are each atomic by construction — nobody can observe them half-done. But `GET` followed by `SET` is **two separate events** in the loop, and any other client's command can land between them. Every tool in this level is a different answer to that gap, and confusing them — especially mistaking pipelining for atomicity — is one of the most common production Redis bugs.

**Pipelining is purely a transport optimization.** It batches multiple commands into one network write and reads all responses back together, saving repeated round-trip latency (which matters a lot across a data center or cloud region, less on loopback). The commands still execute one at a time on the server, interleaved with anyone else's commands that arrive in the same window — pipelining shrinks the race window, it does not close it. Use it for batches of independent commands; never rely on it to enforce ordering between logically related commands.

**MULTI/EXEC is a real transaction block, with two sharp limits.** `MULTI` opens a block; every subsequent command is queued (server replies `QUEUED`), not executed; `EXEC` runs the whole queue atomically — no other client's commands can land in the middle. But: **it does not roll back on runtime errors.** If a `DECR` in the block succeeds and a subsequent `LPUSH` fails (wrong type), the DECR is already committed — only queue-time *syntax* errors abort the whole block; runtime errors just fail that one command while the rest proceed. And **it cannot branch on a result it hasn't seen** — all commands are queued blind, so "if DECR goes negative, skip the LPUSH" is not expressible with MULTI/EXEC alone.

**WATCH turns MULTI/EXEC into a check-and-set (CAS) pattern.** `WATCH key` marks a key for optimistic locking; if it changes before your `EXEC`, the whole transaction aborts and `EXEC` returns nil, telling you to retry the loop from `WATCH`. This assumes conflicts are rare and detects/retries when they aren't. Under low contention it's cheap and clean; under high contention (many clients fighting over one hot inventory item), you get a retry storm — everyone aborts, everyone retries immediately, contention feeds itself. `DISCARD` cancels an open transaction and clears any watches; always call it (or `UNWATCH`) on abort paths, since a stale watch on a pooled connection silently corrupts the next user of that connection. Also note: `WATCH` is connection-scoped — the sequence WATCH→GET→MULTI/EXEC must run on the *same* connection, not different ones handed out by a pool.

**Lua scripting is the tool for true atomic multi-key logic with branching.** `EVAL` runs a Lua script inside Redis; while it executes, the event loop processes nothing else, so the script sees a fully consistent snapshot and its writes are immediately visible afterward. Unlike MULTI/EXEC, a script *can* read a value and branch on it (`if stock <= 0 then return 0 end`) before deciding what to write — genuine conditional atomicity across multiple keys. The unavoidable cost: a script that takes 10ms delays every other client by 10ms — this is a global pause, not a lock, so scripts must be fast (single-digit milliseconds as a rule of thumb) and must never loop over unbounded data. `SCRIPT LOAD` compiles a script once, returning a SHA1 digest; `EVALSHA` then runs it by digest, avoiding repeated parse/compile cost — but Redis clears the script cache on restart or `SCRIPT FLUSH`, so production code must catch the `NOSCRIPT` error and fall back to `EVAL` (which also reloads the cache). Under the WATCH/MULTI/EXEC approach, high contention on a hot key produces a thundering retry storm; under Lua, the first caller simply wins and everyone else gets an immediate, correct answer with zero retries — this is the concrete argument for choosing Lua under real contention.

**KEYS vs ARGV matters beyond style.** Always put key names in `KEYS[]` and everything else in `ARGV[]`, even outside cluster mode — in Redis Cluster, the KEYS list determines which hash slot the script must run on, and all KEYS must map to the same slot (use hash tags to force co-location, previewed here and detailed in Level 9). Putting actual key names in ARGV breaks cluster routing. **Redis Functions** are the modern, named/library-organized successor to raw EVAL — same Lua execution model underneath, cleaner operational story for deployment and persistence of the script itself.

### Prove it

Implement "reserve one inventory unit if available" two ways: first as a WATCH/MULTI/EXEC retry loop, then as a Lua script. Run both under contention from multiple concurrent clients and compare retry rates and correctness. Make a written argument for which you'd ship in production and why — there's a defensible answer for each, depending on contention level and how much complexity you're willing to carry.

---

## Level 8 — Messaging: Pub/Sub and Streams

**Capability:** Know Pub/Sub's hard constraints (no persistence, no delivery guarantee, subscriber must be connected at publish time) and choose it only where message loss is genuinely tolerable. Use Streams with consumer groups for at-least-once delivery, handle the pending-entries list, and know where Streams stop and a dedicated broker begins.

**Cluster of concepts:** Pub/Sub fire-and-forget messaging and its narrow valid use cases; Redis Streams as a persistent append-only log with monotonic IDs, range queries, and consumer groups; at-least-once delivery, the PEL, `XACK`, `XCLAIM`/`XAUTOCLAIM`; capped/trimmed streams with `MAXLEN`; where Streams stop and Kafka/RabbitMQ begin.

### Teaching

The sharpest framing: **Pub/Sub is a PA system**; the receptionist announces something over the microphone and anyone currently listening hears it — step out for coffee and you missed it forever, with no record it ever happened. **Streams are a message-book on the front desk**: every entry gets a timestamp and a sequence number, any department can read from wherever it left off, and if someone marks an entry "handled" and then quits before actually handling it, a supervisor can see the orphaned entry and reassign it.

**Pub/Sub mechanics and its ceiling.** `PUBLISH channel msg` looks up every socket currently subscribed via `SUBSCRIBE`/`PSUBSCRIBE` and writes to each synchronously, in one pass — there is no queue, no buffer, no log anywhere. If a write to a subscriber's socket fails (slow, disconnected, crashed), Redis does not retry; the message existed only in the instant of publication. **Pub/Sub is a broadcast primitive, not a message queue.** It is appropriate exactly where the value of a message degrades to zero almost immediately and a missed delivery to a crashed receiver is meaningless because there's nothing to recover: live dashboard refreshes, chat broadcasts where an offline user simply missed it, cache-invalidation *signals* (worst case is a stale read, not a lost job), or "reload your config" hints where every receiver is expected to be alive. A Pub/Sub connection is also stateful — once subscribed, it can only issue subscribe/unsubscribe/ping commands, which is why most client libraries dedicate a separate connection to it.

**Streams fix everything Pub/Sub deliberately left out.** A Stream lives at a key like any other structure; it's an append-only log where each entry gets a monotonically increasing ID (`<ms-timestamp>-<sequence>`, or `*` to auto-generate) plus field-value payload. `XADD stream * field value ...` durably appends (subject to Level 6 persistence settings) — it survives restarts, can be read repeatedly by any number of consumers, and sits until explicitly trimmed. `XREAD` reads from a given ID forward and can block for new entries (`XREAD BLOCK 0 STREAMS jobs $`), which is already an improvement over Pub/Sub since a reconnecting consumer can resume from a known position — but it still doesn't handle load-sharing across workers or a worker that died mid-job.

**Consumer groups turn a Stream into a real work queue.** `XGROUP CREATE jobs workers $ MKSTREAM` creates a named group starting from the latest entry. Workers read with `XREADGROUP GROUP workers alice COUNT 5 STREAMS jobs >`, where `>` means "give me entries nobody in this group has seen yet." Every delivered entry is recorded in the group's **Pending Entries List (PEL)** — per consumer, which entries were delivered but not yet acknowledged. `XACK jobs workers <id>` removes an entry from the PEL once processing succeeds. If a worker crashes after delivery but before acknowledging, the entry simply **stays in the PEL** — it is not lost and not automatically redelivered; it waits. `XPENDING jobs workers - + 10` inspects the PEL: entry IDs, owning consumer, idle time, and delivery count (a count above 1 signals a previous claim/retry). `XCLAIM jobs workers bob 60000 <id>` transfers a stalled entry to a new consumer, but only if it has been idle at least the given milliseconds — this minimum-idle guard prevents a merely-slow-but-alive worker from having its in-flight work stolen. `XAUTOCLAIM` does the XPENDING-then-XCLAIM sweep in one command, ideal for a periodic supervisor loop. This is precisely **at-least-once delivery**: a message is guaranteed delivered one or more times, never zero, and the "or more" case (redelivery after a crash) means consumers must be **idempotent** — safe to process the same entry twice.

**The poison-pill problem.** Without a guard, a message that reliably crashes every worker that touches it (a malformed payload, a permanently-down dependency) gets reclaimed and redelivered forever, killing one worker after another. You must check delivery count yourself and route anything above a retry threshold to a dead-letter stream, then `XACK` it out of the main PEL.

**Trimming.** Streams grow forever unless capped: `MAXLEN` on `XADD` (or standalone `XTRIM`) bounds entry count, with `~` enabling cheap approximate trimming versus exact `=`. `MINID` trims by timestamp floor instead. The trap: trimming past entries still sitting unacknowledged in some consumer group's PEL leaves zombie PEL references pointing at IDs that no longer exist — `XCLAIM` on a vanished ID is a silent no-op and the work is simply gone. Trim only past the minimum acknowledged offset across all consumer groups.

**Where Streams end and a dedicated broker begins.** Streams are genuinely sufficient for moderate-throughput, single-datacenter work queues where you want durability without standing up another service. They are not a Kafka/Pulsar replacement when you need cross-datacenter replication, very high throughput with back-pressure guarantees, retention measured in days or weeks, exactly-once semantics with transactional producers, or rich consumer-group semantics across hundreds of consumers. Decide honestly up front — retrofitting a broker later is expensive.

### Prove it

Build a work queue with a Stream and a consumer group. Have one consumer crash mid-processing without acknowledging, then use `XPENDING` and `XCLAIM` to observe the message stuck in the PEL and reclaim it to another consumer. Run the identical scenario with Pub/Sub instead and watch the message vanish silently with zero trace. The contrast between "stuck and recoverable" and "gone without a record" is the whole lesson made visceral.

---

## Level 9 — Scaling Out: Replication, Sentinel, and Cluster

**Capability:** Configure primary/replica replication and understand its asynchronous nature; stand up Sentinel for automatic failover and know the failure window; understand Redis Cluster's hash-slot sharding, hash tags, MOVED/ASK redirects, and resharding; know HyperLogLog for memory-bounded cardinality estimation.

**Cluster of concepts:** Primary/replica async replication for read scaling and warm standby; Sentinel-driven failover (monitoring, quorum, promotion); Redis Cluster hash slots (16,384 total), hash tags, MOVED/ASK redirects, resharding; failure modes (split-brain, replica lag, write loss in the failover window); HyperLogLog.

### Teaching

The governing analogy: one head chef (primary) owns every ticket; sous-chefs (replicas) shadow every move but the head chef is always a few seconds ahead of what they've heard — that lag is asynchronous replication, the central tension of this level. When the kitchen outgrows one room, you split the menu across three kitchens (Cluster) — but an order touching two kitchens at once can't execute atomically across them, which is the second central tension.

**Replication mechanics.** `REPLICAOF <host> <port>` triggers a two-phase handshake: **FULLRESYNC** (the primary forks, writes an RDB snapshot in the background, streams it to the replica, buffering new writes in a replication backlog ring buffer meanwhile) followed by **PSYNC** (once loaded, the replica reports its offset and receives a continuous command stream going forward; a brief disconnect can resume from the backlog rather than triggering another full resync, as long as the gap didn't exceed the backlog window). Replication is **asynchronous by default**: the primary acknowledges a write to the client before any replica confirms receipt. `WAIT numreplicas timeout` blocks until N replicas have caught up to the current offset — but this is a synchronization fence, not a commit guarantee, because a replica can still fail after acknowledging. Replicas can serve reads directly for workloads that tolerate staleness (caches, analytics, leaderboard views) — but never for anything needing read-your-own-writes consistency, since the write went to the primary and the replica may not have applied it yet. Observable lag: compare `master_repl_offset` on the primary against `slave_repl_offset` on the replica via `INFO replication`.

**Sentinel automates failover.** A trio (odd number, three is canonical) of separate Sentinel processes ping the primary on an interval; if one stops getting responses it marks the primary **subjectively down (SDOWN)**; once a **quorum** of Sentinels independently agree, it becomes **objectively down (ODOWN)**, triggering failover. A leader Sentinel picks the replica with the smallest lag, sends it `REPLICAOF NO ONE` to promote it, reconfigures the remaining replicas, and publishes the new address on a Sentinel Pub/Sub channel for Sentinel-aware clients to pick up. The **failover window** — from primary going silent to a new primary accepting writes — is typically tens of seconds under default configuration, and during it **no writes succeed at all**; any writes the dead primary had accepted but not yet replicated to the chosen replica are **permanently lost**. This is the concrete mechanism behind the abstract "asynchronous replication can lose writes" warning that recurs through the whole curriculum. **Split-brain**: if a partition isolates the primary from Sentinels but it can still serve some clients, it keeps accepting writes that will be discarded when the partition heals and it's demoted; `min-replicas-to-write`/`min-replicas-max-lag` mitigate by refusing writes on the primary if too few replicas are caught up — trading availability for safety.

**Redis Cluster shards the keyspace natively.** The keyspace is divided into **16,384 hash slots**; every key maps to exactly one via `CRC16(key) mod 16384`, and each primary node owns a subset (`CLUSTER KEYSLOT mykey` tells you which). When a client hits the wrong node it gets a `MOVED <slot> <host>:<port>` redirect (permanent — the client should update its cached slot map); during live slot migration it instead gets `ASK` (temporary — the client must send `ASKING` to the target before retrying). **The hard wall:** any command touching keys in different slots is refused outright — `MSET`, `SUNIONSTORE`, Lua scripts, and MULTI/EXEC transactions are all constrained to a single slot, because there's no cross-node atomic coordination in Cluster mode. **Hash tags** are the escape hatch: a `{...}` substring in a key forces slot computation to use only the braced portion, so `user:{1001}:profile` and `user:{1001}:settings` land on the same slot deliberately. Use them surgically — a global tag like `{app}` on every key defeats sharding entirely by cramming everything onto one node. **Resharding** moves slots (and their keys) live between nodes via `MIGRATE`, with `ASK` redirects keeping clients functional mid-migration. If an entire primary fails with no surviving replica for its slot range, that slot range goes dark — the `cluster-require-full-coverage` directive (default yes) means the *whole cluster* then refuses commands unless you've deliberately set it to no and accepted a partial-availability tradeoff. Every production shard needs at least one replica; skipping this to save cost is a real, common mistake.

**HyperLogLog (HLL)** is worth knowing at this scale: a probabilistic structure estimating set cardinality in a small, fixed memory footprint (well under the size a real Set would need) with a small, bounded error — `PFADD`/`PFCOUNT`/`PFMERGE`. It answers "how many distinct items" cheaply but cannot answer "is X in here" — that's a fundamentally different question requiring a real Set or a Bloom filter. In a Cluster, per-shard HLLs can be merged with `PFMERGE` (server-side if hash-tagged onto the same slot, or client-side for periodic rollups).

### Prove it

Stand up at least a primary/replica pair, write data, then manually trigger failover (or configure Sentinel to do it) and observe which writes — if any — were lost in the promotion window; explain why asynchronous replication makes that loss structurally possible. Separately, reason on paper about how Cluster's hash slots would distribute a real keyspace from a known app, identify which existing multi-key commands would break across slots, and propose hash-tag restructuring for the worst cases.

---

## Level 10 — Consistency Tradeoffs and Architecting Redis-Backed Systems

**Capability:** Reason end-to-end about Redis's consistency model; explain that an acknowledged write can be lost on failover; engage honestly with distributed locking's known failure modes; treat idempotency and reconciliation as the real safety net; capacity-plan and observe with the right signals; walk into a system-design conversation and state clearly when Redis is the right tool and when it is not.

**Cluster of concepts:** The end-to-end consistency model (asynchronous replication means an acknowledged write can be lost); Redis is not linearizable by default and should not anchor financial ledgers, uniqueness constraints, or audit logs; `WAIT` as partial mitigation with real limits; distributed locking (single-instance vs Redlock-style quorum, and its published critiques); idempotency and reconciliation as the actual safety net; capacity planning anchors; observability signals; composing a defensible architecture decision.

### Teaching

The governing image: a whiteboard everyone in the room can read and write to instantly, precisely because it lives in the room rather than a vault — and after a fire drill, the last thirty seconds of notes are gone because someone was still writing when the alarm went off. That is Redis under failover, exactly. The primary said "done" before the replica confirmed receipt. If the primary dies right then and the replica gets promoted, the write is simply gone — no error was ever returned, and your application believes it succeeded. This is not a bug; it is a deliberate design choice trading durability guarantees for availability and throughput, and the mismatch between "I stored it, it's safe" (developer expectation) and "I stored it in RAM and will try to propagate it" (actual promise) is the root of nearly every dangerous Redis architecture decision.

**Linearizability is not the default, and here's precisely why.** A linearizable system guarantees every operation appears to take effect atomically at one point in time, with every subsequent read anywhere seeing it. Redis fails this on three counts: replication is asynchronous, so a post-write read from a replica can be stale; failover can roll back an already-acknowledged write; and Cluster refuses atomic operations across slot boundaries. If your use case needs true linearizability — a bank balance, a truly-never-repeating unique ID, a one-time coupon claim — Redis alone, without a reconciliation layer, is not sufficient.

**WAIT is risk reduction, not a guarantee.** `WAIT numreplicas timeout` blocks until N replicas acknowledge prior writes — it looks like a durability knob, but it is a best-effort synchronization point, not a transactional commit. It doesn't prevent split-brain, doesn't make replication synchronous at the protocol level, and if the primary crashes between the write landing and WAIT returning, the guarantee simply evaporates. Treat it as reducing the probability of loss, never as eliminating it.

**Distributed locking, argued honestly.** The naive single-instance lock (`SET lock_key client_id NX PX timeout`) has two distinct, real failure modes. **The fencing problem**: a client acquires a lock with a 5-second TTL, then a GC pause stalls it for 6 seconds — the lock expires, another client acquires it, and the first client resumes unaware it no longer holds the lock, now racing the second holder. This is a fundamental leased-lock problem, not specific to Redis. **The failover problem**: a client acquires the lock on the primary; the primary crashes before replicating that acquisition; the promoted replica has no record of the lock; a second client acquires the "same" lock. **Redlock** (proposed by the Redis author) tries to fix the failover problem by requiring a majority quorum across N independent Redis instances. Critics — most notably Martin Kleppmann — argue Redlock still doesn't solve the fencing problem, because there's no monotonically increasing token a downstream system can use to reject a stale holder's late writes. The practical verdict: for locks guarding correctness-critical, non-idempotent operations against external systems, Redis alone is not sufficient — a fencing token from a genuinely strongly-consistent store (ZooKeeper, etcd, a database sequence) is the principled answer. Redis-based locks remain appropriate for *soft* mutual exclusion: avoiding redundant work, throttling background jobs, coordinating non-critical sections where occasional duplicate execution is tolerable.

**What Redis is genuinely excellent at:** single-instance atomicity. Because it's single-threaded, a Lua script or a MULTI/EXEC block executes without interleaving — `SET NX`, `INCR`, `GETSET` are all atomic by construction, and this is the real foundation of correct rate limiters, dedup windows, and leaderboards. The limit is that none of this survives instance failure without the replication and persistence caveats from Levels 6 and 9.

**Real safety nets live outside Redis.** Idempotency keys in the durable system of record (even if Redis loses the write, a uniqueness constraint in the database catches a retried duplicate). Reconciliation jobs (a periodic sweep comparing Redis state to the database, bounding — not eliminating — the inconsistency window). Fencing tokens (for locking, the protected resource itself rejects stale-token writes). Idempotent consumers (for Streams/Pub/Sub, reprocessing a message must be safe). Redis is the fast lane; correctness lives in the slow lane behind it.

**Capacity planning has three axes.** *Memory*: your data plus per-key overhead plus per-client output buffers; watch `used_memory` and, more conservatively, `used_memory_rss`, and treat a `mem_fragmentation_ratio` above roughly 1.5 as a real capacity problem, not noise. *CPU*: single-threaded command execution means saturation shows up as rising latency, not a throughput cliff — watch `LATENCY HISTORY` and remember one slow Lua script or a large O(N) command stalls every other client for its duration. *Network*: at high throughput the bottleneck is often the NIC or connection overhead — pipelining amortizes round trips, connection pooling avoids a thundering herd of new connections.

**The three numbers an architect must always be able to answer.** **Hit rate** (`keyspace_hits / (hits + misses)`) — a drop is the first sign of a TTL, keyspace-size, or cold-start problem. **Eviction rate** (`evicted_keys`) — expected and fine on a cache, a misconfiguration alarm on anything meant to be a primary store. **Replication lag** (`master_repl_offset` minus `slave_repl_offset`) — your direct proxy for the failover data-loss window; if it's consistently nonzero and growing, something (a slow replica, a partition, a primary outpacing its replica) is actively wrong right now.

**The design-review procedure this level trains you to run:** (1) name the exact consistency requirement as "this system is broken if ___"; (2) trace the failure path — what happens if the primary dies right after an acknowledged write, does the replica have it, what does your app do when it doesn't; (3) name a mitigation for each failure found (idempotency key, reconciliation job, fencing token, idempotent consumer); (4) state the residual risk explicitly and honestly, in business terms; (5) state the conditions under which you would *not* use Redis for this role at all — this is the discipline that separates an architect from someone defaulting to the tool they already know.

### Prove it

Write a one-page design review for a Redis-backed rate limiter or distributed lock. It must name: the exact consistency guarantee Redis provides under a failover scenario for this specific use case; at least two concrete failure modes with plausible triggers (not just "network partition"); the mitigation for each (idempotency key, fencing token, reconciliation job, or similar); and the explicit business-stated condition under which you would refuse to use Redis for this component and reach for a strongly consistent store instead. A good design review is one where a skeptical senior engineer cannot find an unacknowledged risk.

---

## Glossary

**Append-Only File (AOF)** — Durability mechanism logging every write command to disk as it executes, replayable to reconstruct state after restart. Trades disk I/O for finer-grained durability than RDB; can run alongside it.

**At-Least-Once Delivery** — A message is delivered one or more times, never zero. Redis Streams with consumer groups provide this; consumers must be idempotent.

**Atomicity** — An operation or group of operations fully completes or has no visible effect. Individual Redis commands are atomic by design; groups need MULTI/EXEC or Lua.

**bgsave** — Triggers a background RDB snapshot via fork + copy-on-write; the parent keeps serving while the child writes.

**Bitmap** — A String-backed type for compact bit-level boolean tracking (`SETBIT`/`GETBIT`/`BITCOUNT`).

**Blocking Command** — A variant (e.g., `BLPOP`) that waits for data or a timeout rather than returning immediately.

**Cache-Aside (Lazy Loading)** — Application checks cache first; on miss, reads the store and populates the cache. Only requested data ever gets cached.

**Cache Hit Rate** — Fraction of lookups served from cache rather than the backing store; the primary health signal for a cache.

**Cache Invalidation** — Removing or updating a cache entry when underlying data changes. Genuinely hard because two independently-failing systems must stay consistent.

**Cache Stampede** — See Thundering Herd.

**Consumer Group** — A Streams construct letting multiple consumers share message processing; each message goes to exactly one consumer in the group, tracked via the PEL.

**Copy-on-Write (CoW)** — OS technique during fork where pages are shared until either process writes to one, at which point it's copied. Enables non-blocking snapshots at the cost of potential memory spikes.

**Database (Redis DB)** — A numbered soft namespace (0–15) within one instance; shares memory and process; not supported in Cluster mode.

**Distributed Lock** — Mutual exclusion across processes/hosts via Redis, typically `SET key val NX PX timeout`; more robust forms use Redlock, still subject to the fencing critique.

**Durability** — The guarantee that committed data survives crashes; Redis spans a spectrum from none (pure memory) through RDB and AOF to combinations of both.

**Eviction Policy** — The rule (`maxmemory-policy`) governing which keys Redis deletes under memory pressure: LRU/LFU/random variants, or `noeviction`.

**EVALSHA** — Executes a previously `SCRIPT LOAD`-ed Lua script by SHA1 hash, avoiding re-parse cost.

**EXPIRE** — Sets a key's TTL in seconds on an existing key.

**Failover** — Promoting a replica to primary when the current primary becomes unavailable; automated by Sentinel or Cluster.

**Fencing Token** — A monotonically increasing number that lets a protected resource reject stale operations from an expired lock holder.

**fsync** — System call flushing OS write buffers to durable storage; AOF's `appendfsync` controls how often this fires.

**Geo (Geospatial Index)** — Sorted-set-backed structure for lon/lat proximity queries (`GEOADD`/`GEODIST`/`GEOSEARCH`).

**Hash** — Field/value map under one key; efficient for record-shaped data with per-field updates.

**Hash Slot** — Redis Cluster's partitioning unit; 16,384 total, assigned via `CRC16(key) mod 16384`.

**Hash Tag** — `{...}` substring in a key forcing slot computation to use only that portion, co-locating related keys.

**HyperLogLog** — Probabilistic cardinality estimator using fixed small memory regardless of set size; `PFADD`/`PFCOUNT`/`PFMERGE`.

**Idempotency** — An operation produces the same result whether applied once or many times; the core defense against at-least-once redelivery and retry uncertainty.

**In-Memory** — Redis's entire working dataset lives in RAM; persistence writes to disk for durability, but every operation is served from memory.

**INCR** — Atomically increments an integer-valued key by 1, creating it at 0 first if absent.

**Key** — A binary-safe string naming a value; all keys share one flat namespace.

**Key Expiration** — Automatic removal once TTL reaches zero, via lazy (on-access) plus active (background sampling) mechanisms.

**Key-Value Store** — A model where every datum is addressed by a unique key with no imposed schema; Redis extends this with multiple typed value structures.

**KEYS** — Returns all keys matching a pattern; blocks the whole server for its duration — dangerous in production; use SCAN.

**Lazy Expiration** — TTL is checked only on access; if expired, deleted then and there.

**LFU (Least Frequently Used)** — Eviction selection tracking approximate access frequency with time decay.

**Linearizability** — Every operation appears to take effect atomically at one point in time with a single global ordering; Redis provides this per-command on one node but not across replication or Cluster by default.

**List** — Doubly linked list of strings; O(1) push/pop from either end.

**LRU (Least Recently Used)** — Eviction selection removing the least-recently-accessed key, approximated via random sampling.

**Lua Scripting** — Server-side scripts run atomically via `EVAL`; the whole script executes without interruption in the single thread.

**maxmemory** — Configuration directive capping Redis's data memory; triggers eviction (or errors under `noeviction`) when reached.

**Memory Fragmentation** — Wasted RAM from allocator gaps; reported as `mem_fragmentation_ratio` (`used_memory_rss`/`used_memory`).

**MOVED Redirection** — Cluster error telling a client a key's slot is owned by a different node; smart clients follow and cache the redirect.

**MULTI/EXEC** — Transaction primitives: commands queue after MULTI, execute atomically as a block on EXEC; no rollback on runtime errors.

**Negative Caching** — Caching a "not found" result with a short TTL to prevent repeated backend lookups for nonexistent keys.

**noeviction** — Policy returning an error on writes at the memory limit rather than evicting anything; correct for data that must never silently disappear.

**Optimistic Locking** — Proceed without a lock, check for conflict at commit time via WATCH, retry on abort.

**Pending Entries List (PEL)** — Per-group, per-consumer record of Streams messages delivered but not yet acknowledged; the mechanism enabling at-least-once delivery.

**Pipelining** — Batching multiple commands into one network round trip; a throughput optimization, not an atomicity guarantee.

**Pub/Sub** — Fire-and-forget channel messaging; no persistence, no delivery guarantee, subscribers must be connected at publish time.

**RDB Snapshot** — Point-in-time binary dump of the dataset via fork + copy-on-write; compact and fast to restore, lossy since the last snapshot.

**redis-cli** — The official interactive command-line client.

**Redis Cluster** — Native horizontal scaling via 16,384 hash slots distributed across primary nodes, each optionally replicated.

**Redlock** — Majority-quorum distributed locking algorithm across independent Redis instances; addresses the failover problem but not, per its critics, the fencing problem.

**Replica Lag** — Delay between a write applying on the primary and appearing on a replica; inherent to asynchronous replication.

**Replication** — Primary streams its command log to replicas, asynchronously by default; high throughput, not strong consistency.

**Resharding** — Moving hash slots (and their keys) between Cluster nodes, live, via MIGRATE; clients see ASK redirects during the move.

**SCAN** — Cursor-based, non-blocking iteration over the keyspace; the safe replacement for KEYS, with full-coverage-but-possible-duplicates semantics.

**Sentinel** — Separate monitoring process(es) that detect primary failure, reach quorum, and orchestrate automatic promotion.

**Set** — Unordered unique-string collection; O(1) membership testing and set algebra.

**Single-Threaded** — All command execution happens on one thread, eliminating races and making individual commands atomic without locks.

**Sorted Set** — Unique members each carrying a float score, kept continuously sorted; O(log n) rank/range operations via a skip list plus hash table.

**Split-Brain** — A partition causes two nodes to each believe they're the authoritative primary, producing divergent writes hard to reconcile.

**Streams** — Append-only log data type with monotonic entry IDs, consumer groups, range queries, and trimming; the durable alternative to Pub/Sub.

**String** — The foundational binary-safe byte-blob type; the substrate Bitmaps and HyperLogLog are built on.

**Thundering Herd (Cache Stampede)** — A popular key's expiry causes many concurrent requests to miss and recompute simultaneously, spiking backend load.

**TTL (Time-To-Live)** — Remaining lifetime of a key before automatic expiration; `-1` = no expiry set, `-2` = key does not exist.

**UNLINK** — Asynchronous DEL variant that reclaims memory in a background thread — useful for very large keys.

**volatile-\* eviction policies** — Restrict eviction candidates to keys with a TTL set, leaving permanent keys untouched.

**WAIT Command** — Blocks until N replicas acknowledge prior writes, or times out; a best-effort synchronization fence, not a transactional guarantee.

**WATCH** — Marks keys for optimistic locking; if any change before EXEC, the transaction aborts and must be retried.

**Write-Through** — Every write updates cache and database synchronously; always consistent, higher write latency.

**XACK** — Acknowledges a Streams message within a consumer group, removing it from the PEL.

**XADD** — Appends a new entry to a Stream, optionally capped via MAXLEN.

**XCLAIM** — Transfers ownership of a stalled pending message to another consumer, subject to a minimum idle time.

**ZADD** — Adds or updates sorted set members with scores; supports NX/XX/GT/LT/CH/INCR modifiers.
