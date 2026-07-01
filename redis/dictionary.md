---
title: "Redis — In-Memory Data Store: Dictionary"
tags: [redis, dictionary, glossary, study-guide]
---

# Redis — In-Memory Data Store: Dictionary

An exhaustive, alphabetically sorted glossary of Redis terms of art. Each entry is written for clarity; where exact limits or version specifics matter, consult the current official Redis documentation rather than relying on any number cited here.

---

## A

**Append-Only File (AOF)**
A durability mechanism where Redis logs every write command to a file on disk as it executes, so the log can be replayed to reconstruct the dataset after a restart. AOF trades slightly more disk I/O for finer-grained durability than RDB snapshots, and the two modes can be used together. See also: *fsync*, *RDB snapshot*.

**At-Least-Once Delivery**
A messaging guarantee where a message is delivered one or more times — never zero — but may be delivered more than once if the consumer crashes before acknowledging. Redis Streams with consumer groups provides at-least-once delivery; consumers must be designed to handle duplicate messages idempotently. See also: *consumer group*, *XACK*, *idempotency*.

**Atomicity**
The property that an operation or group of operations either fully completes or has no effect — there is no partial state visible to other clients. In Redis, individual commands are atomic by design; groups of commands can be made atomic via `MULTI`/`EXEC` transactions or Lua scripts. See also: *MULTI/EXEC*, *Lua scripting*, *single-threaded*.

---

## B

**bgsave**
The Redis command that triggers a background RDB snapshot asynchronously. Redis forks a child process, which writes the entire dataset to disk using copy-on-write memory semantics while the parent continues serving requests. See also: *RDB snapshot*, *copy-on-write*, *durability*.

**Bitmap**
A Redis data type (built on top of the String type) that lets you set, clear, and count individual bits within a byte string. Useful for compact boolean tracking — e.g., "did user 4,000 log in today?" — where each user is represented by one bit position. Commands include `SETBIT`, `GETBIT`, and `BITCOUNT`.

**Blocking Command**
A command variant that causes the client connection to wait until data becomes available or a timeout expires, rather than returning immediately. `BLPOP` and `BRPOP` are blocking versions of `LPOP`/`RPOP` used to implement reliable queues without busy-polling.

---

## C

**Cache-Aside (Lazy Loading)**
A caching pattern where the application checks the cache first; on a cache miss it reads from the primary data store, then writes the result into the cache for future requests. The cache only contains data that has actually been requested, so it stays lean, but the first request for any item always incurs the full data-store round-trip. See also: *write-through*, *cache invalidation*, *cache stampede*.

**Cache Hit Rate**
The fraction of cache lookups that are served directly from the cache rather than falling through to the underlying data store. A high hit rate (close to 100%) means the cache is doing its job; a low hit rate may indicate a working set that is too large for the allocated memory or a poor key design. Monitoring this metric is essential for validating cache effectiveness.

**Cache Invalidation**
The process of removing or updating a cached entry when the underlying data changes so that stale values are not served. Cache invalidation is notoriously difficult to get right and is one of the two "hard problems" in computer science (the other being naming things). Common strategies include TTL-based expiry, explicit `DEL`/`UNLINK`, and event-driven purge.

**Cache Stampede**
See *thundering herd*.

**Consumer Group**
A Redis Streams concept that lets multiple consumers share the work of processing messages from a single stream. Each message is delivered to exactly one consumer within the group, and consumers must acknowledge messages explicitly with `XACK`. Consumer groups enable fan-out, load balancing, and at-least-once delivery semantics. See also: *Streams*, *XADD*, *XACK*, *XCLAIM*, *pending entries list*.

**Copy-on-Write (COW)**
An operating-system technique used by Redis during `bgsave` and AOF rewriting. When the parent process forks, both parent and child initially share the same physical memory pages. A page is only copied when either process writes to it, so memory usage only increases for "hot" pages modified during the snapshot. See also: *bgsave*, *RDB snapshot*.

---

## D

**Database (Redis DB)**
A numbered namespace within a single Redis instance (0–15 by default) that isolates keys from other numbered databases. Switching is done with `SELECT <index>`. Note: databases are a soft isolation — they share the same memory and process, and Redis Cluster does not support multiple databases, so database 0 is the conventional choice for cluster-aware designs.

**Distributed Lock**
A mutual-exclusion mechanism implemented across multiple independent processes or hosts using Redis, ensuring only one holder can perform a critical section at a time. The simplest form uses `SET key value NX PX <timeout>` to atomically acquire a lock. More robust multi-node locking uses the *Redlock* algorithm. See also: *Redlock*, *fencing token*, *linearizability*.

**Durability**
The guarantee that committed data survives crashes. Redis offers a spectrum: pure in-memory (no durability), periodic RDB snapshots (risk losing recent writes), AOF with configurable fsync (from near-zero data loss to full persistence), and combinations of both. The right choice depends on the acceptable data-loss window. See also: *RDB snapshot*, *AOF*, *fsync*.

---

## E

**Eviction Policy**
The rule Redis uses to decide which keys to delete when `maxmemory` is reached and new data must be stored. Options include LRU variants, LFU variants, random selection, and `noeviction`. The policy is set via `maxmemory-policy` in the config. See also: *maxmemory*, *LRU*, *LFU*, *noeviction*.

**EVALSHA**
A Redis command that executes a previously loaded Lua script by its SHA1 hash rather than re-sending the full script text. The script must first be loaded with `SCRIPT LOAD`, after which `EVALSHA <sha> numkeys key [key…] arg [arg…]` runs it atomically. This reduces network overhead for frequently called scripts. See also: *Lua scripting*, *atomicity*.

**EXPIRE**
A Redis command that sets a time-to-live (in seconds) on an existing key: `EXPIRE key seconds`. After the TTL elapses, Redis treats the key as if it does not exist and will eventually reclaim its memory. Use `PEXPIRE` for millisecond precision. See also: *TTL*, *key expiration*, *lazy expiration*.

---

## F

**Failover**
The process of promoting a replica to become the new primary when the current primary becomes unavailable. In Redis Sentinel, failover is orchestrated automatically after a quorum of Sentinels agree the primary is truly down. In Redis Cluster, replica promotion is handled by the cluster itself. See also: *Sentinel*, *Redis Cluster*, *replication*, *replica lag*.

**Fencing Token**
A monotonically increasing number (e.g., a lock version or Raft term) included with requests that a protected resource can use to reject stale operations from a lock holder whose lease has expired. Fencing tokens make distributed locks safe even when a slow process resumes after its lock expires, preventing two processes from simultaneously believing they hold the lock. See also: *distributed lock*, *Redlock*, *linearizability*.

**fsync**
A system call that flushes the OS's write buffer to durable storage. Redis AOF supports three `appendfsync` modes: `always` (fsync after every write — safest, slowest), `everysec` (fsync once per second — good balance), and `no` (let the OS decide — fastest, least safe). See also: *AOF*, *durability*.

---

## G

**Geo (Geospatial Index)**
A Redis data structure built on sorted sets that stores longitude/latitude pairs encoded as 52-bit geohash integers. Commands like `GEOADD`, `GEODIST`, `GEOPOS`, and `GEORADIUS` (or the newer `GEOSEARCH`) enable proximity queries without a dedicated spatial database.

---

## H

**Hash**
A Redis data type that maps string field names to string values within a single key — analogous to a dictionary or object. Hashes are efficient for storing records with many fields (e.g., a user profile) because Redis can store small hashes in a compact encoding internally. Key commands: `HSET`, `HGET`, `HMGET`, `HGETALL`, `HDEL`. See also: *key-value store*.

**Hash Slot**
The unit of data partitioning in Redis Cluster. There are 16,384 hash slots, and every key is assigned to exactly one slot by computing `CRC16(key) mod 16384`. Each cluster node owns a contiguous subset of slots. See also: *Redis Cluster*, *hash tag*, *MOVED redirection*, *resharding*.

**Hash Tag**
A substring enclosed in curly braces within a Redis key (e.g., `user:{42}:profile`) that forces the cluster to use only the bracketed portion when computing the hash slot. Two keys with the same hash tag land on the same slot — and therefore the same node — enabling multi-key commands and transactions across those keys. See also: *hash slot*, *Redis Cluster*.

**HyperLogLog**
A probabilistic data structure that estimates the cardinality (count of unique elements) of a set using a fixed, small amount of memory regardless of set size, with a small, bounded error rate. Redis implements it as a special string value accessed via `PFADD` (add element) and `PFCOUNT` (estimate unique count). Exact counts are not guaranteed; consult Redis docs for current error-rate specifications.

---

## I

**Idempotency**
The property of an operation that produces the same result whether it is applied once or many times. In Redis Streams and message-driven systems, consumer logic should be designed to be idempotent so that at-least-once redelivery does not cause duplicate side effects. See also: *at-least-once delivery*, *consumer group*.

**In-Memory**
Redis stores its entire working dataset in RAM, which is why reads and writes are extremely fast (sub-millisecond). Persistence (RDB/AOF) writes data to disk for durability, but every operation is served from memory. The implication is that the dataset size is bounded by available RAM. See also: *maxmemory*, *durability*.

**INCR**
An atomic command that increments the integer value of a string key by 1: `INCR key`. If the key does not exist, it is created with value 0 before incrementing. Related commands: `INCRBY`, `INCRBYFLOAT`, `DECR`, `DECRBY`. Because Redis is single-threaded, `INCR` is a safe counter without additional locking.

---

## K

**Key**
A string that uniquely identifies a value (or data structure) within a Redis database. Keys are binary-safe, meaning they can contain any sequence of bytes including null bytes, and they can be up to 512 MB in size (though very long keys are discouraged for performance reasons). A common convention is colon-delimited namespacing: `user:42:email`. See also: *key-value store*, *TTL*.

**Key Expiration**
The mechanism by which Redis automatically removes a key once its TTL reaches zero. Redis uses two complementary approaches: *lazy expiration* (check on access) and active expiration (a background sweep samples random keys with TTLs). See also: *TTL*, *EXPIRE*, *lazy expiration*.

**Key-Value Store**
A data model where every piece of data is stored as a value addressed by a unique key, with no schema imposed on the values. Redis extends the basic key-value model by supporting multiple value types (strings, hashes, lists, sets, sorted sets, etc.) rather than treating all values as opaque blobs.

**KEYS**
A Redis command that returns all keys matching a glob-style pattern: `KEYS pattern`. Because it blocks the entire server while scanning, `KEYS` is dangerous in production on large datasets — use `SCAN` instead for iterative, non-blocking key discovery. See also: *SCAN*.

---

## L

**Lazy Expiration**
One of the two expiration strategies Redis uses: a key's TTL is only checked when that key is accessed. If the key is expired at access time, Redis deletes it then and returns a "not found" response. This avoids continuous sweeping but means expired keys can linger in memory until they are next touched. See also: *key expiration*, *TTL*, *EXPIRE*.

**LFU (Least Frequently Used)**
An eviction policy variant that tracks how often each key is accessed and evicts the key with the lowest access frequency when memory pressure occurs. Redis uses an approximation rather than exact counts for efficiency. Two sub-policies: `allkeys-lfu` (any key) and `volatile-lfu` (only keys with a TTL). See also: *eviction policy*, *LRU*, *maxmemory*.

**Linearizability**
A consistency guarantee meaning that every operation appears to take effect instantaneously at some single point in time between its invocation and completion, and results are consistent with a single global ordering. Single-node Redis is linearizable for individual commands; distributed locking systems (like Redlock) only approximate it under certain failure models. See also: *distributed lock*, *Redlock*, *fencing token*.

**List**
A Redis data type implementing a doubly linked list of strings. Elements can be pushed or popped from either end efficiently, making lists suitable for stacks, queues, and activity feeds. Key commands: `LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LRANGE`, `LLEN`. See also: *blocking command*.

**LRU (Least Recently Used)**
An eviction policy that removes the key that was accessed least recently when memory is full. Redis implements an approximated LRU (sampling a configurable number of keys rather than maintaining a full LRU list) for efficiency. Sub-policies: `allkeys-lru` (evict any key) and `volatile-lru` (evict only keys with a TTL set). See also: *eviction policy*, *LFU*, *maxmemory*.

**Lua Scripting**
Redis allows server-side scripts written in Lua to be executed atomically with the `EVAL` command. Because the entire script runs without interruption in Redis's single thread, it can perform read-modify-write sequences safely. Scripts are cached by SHA1 hash for reuse via `EVALSHA`. See also: *EVALSHA*, *atomicity*, *single-threaded*.

---

## M

**maxmemory**
A Redis configuration directive that caps the amount of RAM Redis will use for data. When the limit is reached, Redis applies the configured eviction policy to make room or returns errors (if `noeviction`). Setting `maxmemory` is essential when using Redis as a cache so the process doesn't consume all system RAM. See also: *eviction policy*, *LRU*, *LFU*, *noeviction*.

**Memory Fragmentation**
Wasted RAM that arises because the memory allocator cannot pack all live allocations contiguously — gaps left by freed objects are not yet reused. Redis reports the fragmentation ratio in `INFO memory`. High fragmentation means Redis's RSS (resident set size) is significantly larger than the logical data size; Redis can defragment memory online when built with the `jemalloc` allocator.

**MOVED Redirection**
An error response Redis Cluster returns when a client sends a command for a key whose hash slot is owned by a different node: `MOVED <slot> <ip>:<port>`. Smart clients follow the redirect automatically and update their slot map; dumb clients must handle the redirect manually. See also: *Redis Cluster*, *hash slot*, *resharding*.

**MULTI/EXEC**
A pair of commands that bracket a Redis transaction. Commands issued after `MULTI` are queued rather than executed immediately; `EXEC` runs all queued commands atomically in order. If `WATCH` is used and a watched key changes before `EXEC`, the transaction is aborted and `EXEC` returns a null reply. See also: *WATCH*, *optimistic locking*, *atomicity*.

---

## N

**Negative Caching**
Caching a "not found" or empty response so that repeated lookups for a missing resource do not repeatedly hit the backing data store. For example, if a user ID does not exist in the database, storing a sentinel empty value in Redis with a short TTL prevents a flood of DB queries for that ID. See also: *cache-aside*, *TTL*.

**noeviction**
An eviction policy setting that tells Redis to return an error when it reaches the `maxmemory` limit rather than evicting any keys. This is appropriate when you must never silently lose data — the application must handle the out-of-memory error explicitly. See also: *eviction policy*, *maxmemory*.

---

## O

**Optimistic Locking**
A concurrency control strategy where a transaction proceeds without acquiring locks but checks at commit time whether any watched data changed; if it did, the transaction is retried. Redis implements optimistic locking with `WATCH`: if a watched key is modified between `WATCH` and `EXEC`, the transaction aborts. See also: *WATCH*, *MULTI/EXEC*.

---

## P

**Pending Entries List (PEL)**
In Redis Streams consumer groups, the PEL is the set of messages that have been delivered to a consumer but not yet acknowledged with `XACK`. The PEL is how Redis tracks which messages need redelivery if a consumer crashes. The `XPENDING` command inspects it. See also: *consumer group*, *XACK*, *XCLAIM*, *at-least-once delivery*.

**Pipelining**
A technique where a client sends multiple commands to Redis in one network round-trip without waiting for individual responses, then reads all responses at once. Pipelining dramatically reduces latency for bulk operations because network round-trip time is paid once instead of once per command. It is distinct from transactions — pipelining is a client-side optimization and does not guarantee atomicity. See also: *MULTI/EXEC*.

**Pub/Sub**
A messaging pattern where publishers send messages to named channels and subscribers receive all messages published to channels they have subscribed to. Redis Pub/Sub is fire-and-forget: messages are not persisted, so subscribers must be connected at publish time or they miss the message. For durable messaging, use Redis Streams instead. Key commands: `PUBLISH`, `SUBSCRIBE`, `UNSUBSCRIBE`, `PSUBSCRIBE`.

---

## R

**RDB Snapshot**
A point-in-time binary dump of the entire Redis dataset written to a `.rdb` file. Redis can create snapshots periodically (via `save` config directives) or on-demand via `BGSAVE`. RDB files are compact and fast to restore but represent data as of the last snapshot — writes since then are lost on a crash. See also: *bgsave*, *copy-on-write*, *AOF*, *durability*.

**redis-cli**
The official command-line interface client bundled with Redis. It connects to a Redis server and lets you issue commands interactively or in batch mode, run scripts, monitor live traffic (`MONITOR`), and inspect server stats (`INFO`). Example: `redis-cli -h 127.0.0.1 -p 6379 SET foo bar`.

**Redis Cluster**
The built-in horizontal scaling and high-availability solution in Redis, which shards data across multiple primary nodes using hash slots. Each primary can have one or more replicas. The cluster can continue operating as long as a quorum of primaries (and sufficient replicas to cover slots) are available. See also: *hash slot*, *hash tag*, *MOVED redirection*, *resharding*, *split-brain*, *WAIT command*.

**Redlock**
A distributed locking algorithm proposed by the Redis author that acquires locks on a majority quorum of independent Redis nodes to provide stronger safety guarantees than a single-node lock. A lock is considered acquired only if the client successfully locks more than half the nodes within a valid time window. Redlock is controversial — some distributed systems researchers argue it cannot guarantee safety without fencing tokens under certain failure scenarios. Verify current community consensus before using it in critical applications. See also: *distributed lock*, *fencing token*, *linearizability*.

**Replica Lag**
The delay between a write being applied on the primary and that write appearing on a replica. Replica lag is inherent in asynchronous replication; during high-write periods or slow network links it can grow, meaning reads from replicas may return stale data. The `WAIT` command can force acknowledgment from replicas before returning. See also: *replication*, *WAIT command*, *Sentinel*.

**Replication**
The mechanism by which a Redis primary streams its command log to one or more replicas, which apply the same commands to maintain a copy of the dataset. Replication is asynchronous by default, providing high throughput but not strong consistency. Replicas can serve read traffic or act as standbys for failover. See also: *replica lag*, *Sentinel*, *Redis Cluster*, *WAIT command*.

**Resharding**
The process of moving hash slots (and the keys they contain) from one Redis Cluster node to another, typically to rebalance load or to add/remove nodes. Redis Cluster supports live resharding without downtime using the `MIGRATE` command under the hood. Clients experience `MOVED` redirects while the reshard is in progress. See also: *Redis Cluster*, *hash slot*, *MOVED redirection*.

---

## S

**SCAN**
An iterative, cursor-based command for scanning all keys in a Redis database: `SCAN cursor [MATCH pattern] [COUNT hint] [TYPE type]`. Unlike `KEYS`, `SCAN` returns a small batch per call and does not block the server, making it safe for production use. The cursor returned by each call must be passed to the next call until it returns 0, signaling completion. Related: `HSCAN`, `SSCAN`, `ZSCAN` for hashes, sets, and sorted sets. See also: *KEYS*.

**Sentinel**
A separate Redis process (typically run as a trio or larger odd-numbered group) that monitors primary and replica nodes, detects failures, orchestrates automatic failover, and serves as an authoritative source of the current primary address for clients. Sentinel provides high availability for standalone Redis setups without the full complexity of Redis Cluster. See also: *failover*, *replication*, *replica lag*.

**Set**
A Redis data type storing an unordered collection of unique strings. Sets support O(1) membership testing and efficient set-algebra operations (union, intersection, difference) across multiple sets. Key commands: `SADD`, `SREM`, `SISMEMBER`, `SMEMBERS`, `SUNION`, `SINTER`, `SDIFF`.

**Single-Threaded**
Redis processes all client commands on a single main thread, which means commands are executed one at a time with no concurrent command execution. This design eliminates data races and makes individual commands atomic without locks. Network I/O can use additional threads in modern Redis versions, but the command execution path remains single-threaded. See also: *atomicity*, *Lua scripting*.

**Sorted Set**
A Redis data type where each member is a unique string associated with a floating-point score. Members are kept sorted by score (ascending) at all times, enabling efficient range queries by rank or score. Sorted sets are commonly used for leaderboards, time-series indices, and priority queues. Key commands: `ZADD`, `ZRANGE`, `ZRANK`, `ZREM`, `ZSCORE`, `ZRANGEBYSCORE`. See also: *ZADD*.

**Split-Brain**
A failure scenario in a distributed system where a network partition causes two or more nodes to each believe they are the authoritative primary, leading to divergent writes that are difficult to reconcile. Redis Sentinel uses a quorum mechanism to prevent split-brain during failover; Redis Cluster requires a majority of primaries to be reachable before accepting writes. See also: *Sentinel*, *Redis Cluster*, *failover*.

**Streams**
A Redis data type modeled after an append-only log, where entries are added with `XADD` and each entry receives a unique auto-generated ID (timestamp + sequence). Streams support consumer groups for parallel processing, range queries, and backtracking — making them suitable for event sourcing, message queues, and activity feeds. See also: *XADD*, *XACK*, *XCLAIM*, *consumer group*, *pending entries list*.

**String**
The most fundamental Redis data type — a binary-safe sequence of bytes associated with a key. Despite the name, strings can store text, integers, serialized JSON, binary blobs, and more (up to 512 MB). The `INCR`/`DECR` family works when the string value is an integer. Strings are the building block that HyperLogLog and Bitmaps are implemented on top of. See also: *INCR*, *Bitmap*, *HyperLogLog*.

---

## T

**Thundering Herd (Cache Stampede)**
A situation where a popular cached item expires and many concurrent requests simultaneously miss the cache, all racing to recompute or refetch the value from the backing store at once. This can overwhelm the data store. Mitigations include probabilistic early recomputation, mutex/lock-based single-filler patterns, and short-lived placeholder values. See also: *cache-aside*, *negative caching*.

**TTL (Time-To-Live)**
The remaining lifetime of a key before Redis automatically expires it, expressed in seconds (or milliseconds with `PTTL`). Check a key's TTL with `TTL key` (returns -1 if no expiry, -2 if key does not exist). Setting TTLs is fundamental for cache use cases to prevent unbounded memory growth. See also: *EXPIRE*, *key expiration*, *lazy expiration*.

---

## U

**UNLINK**
An asynchronous alternative to `DEL` that unlinks the key from the keyspace immediately (making it invisible to clients) but reclaims memory in a background thread. Useful for deleting very large keys (e.g., a set with millions of members) without blocking the event loop. See also: *single-threaded*.

---

## V

**volatile-\* eviction policies**
A family of eviction policies that restrict eviction candidates to only keys that have a TTL set, leaving non-expiring keys untouched. Includes `volatile-lru`, `volatile-lfu`, `volatile-random`, and `volatile-ttl` (evicts the key with the shortest remaining TTL). Contrasts with `allkeys-*` policies that consider every key. See also: *eviction policy*, *LRU*, *LFU*, *maxmemory*.

---

## W

**WAIT Command**
A Redis command that blocks until a specified number of replicas have acknowledged all previous write commands, or until a timeout expires: `WAIT numreplicas timeout`. Used to get stronger durability or consistency guarantees from replication when needed. Returns the number of replicas that acknowledged in time. See also: *replication*, *replica lag*, *Redis Cluster*.

**WATCH**
A Redis command used before `MULTI` to mark one or more keys for optimistic locking. If any watched key is modified between `WATCH` and `EXEC`, the `EXEC` is aborted (returns nil). The client should retry the whole transaction. `WATCH` is automatically cleared after `EXEC` or `DISCARD`. See also: *MULTI/EXEC*, *optimistic locking*.

**Write-Through**
A caching pattern where every write goes to both the cache and the backing data store synchronously. This keeps the cache always consistent with the database but adds write latency. Often paired with cache-aside reads. Contrast with *cache-aside* (which only populates the cache on reads). See also: *cache-aside*, *cache invalidation*.

---

## X

**XACK**
A Redis Streams command that acknowledges one or more messages within a consumer group, removing them from the pending entries list: `XACK stream group id [id …]`. Unacknowledged messages remain in the PEL and can be reclaimed with `XCLAIM` after a timeout. See also: *Streams*, *consumer group*, *pending entries list*, *XCLAIM*.

**XADD**
A Redis Streams command that appends a new entry to a stream: `XADD stream [MAXLEN count] id field value [field value …]`. The `id` is usually `*` to auto-generate a timestamp-sequence ID. `MAXLEN` optionally caps stream length to prevent unbounded growth. See also: *Streams*, *consumer group*.

**XCLAIM**
A Redis Streams command that transfers ownership of a pending message from one consumer to another, used for redelivery when a consumer crashes or stalls: `XCLAIM stream group new-consumer min-idle-time id [id …]`. After claiming, the new consumer processes and acknowledges the message. See also: *pending entries list*, *XACK*, *at-least-once delivery*.

---

## Z

**ZADD**
The primary command for adding or updating members in a sorted set: `ZADD key [NX|XX] [GT|LT] [CH] [INCR] score member [score member …]`. If the member already exists, its score is updated and it is repositioned. The optional flags control whether to add-only (`NX`), update-only (`XX`), only update if new score is greater/less (`GT`/`LT`), and whether to increment the existing score (`INCR`). See also: *sorted set*.
