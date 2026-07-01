# Memory Management and Eviction Policies
> **The cost of speed**: Redis lives entirely in RAM, and that finite resource forces you to declare, in configuration, exactly what Redis should do when it runs out — and that declaration is an architectural commitment, not a tuning knob.

**Tier:** Intermediate  ·  **Lesson handle:** Configure maxmemory with an eviction policy on a test instance, push it past the limit, and observe eviction in action — then write a paragraph on why a cache and a primary store demand opposite policy choices.

---

## Intuition

Imagine a whiteboard on the wall of your team's office. It's big, but it has a hard edge. When the whiteboard fills up, you have a choice: stop writing (and tell the next person "no room, sorry"), or erase something old to make space. Which thing you erase — and whether you're even allowed to erase anything — depends entirely on what the whiteboard is *for*.

If the whiteboard holds your team's ephemeral brainstorm notes, erasing the oldest scrawl is fine. Nobody cares. But if it holds the canonical list of every customer who has ever paid you, erasing *anything* without backing it up first is a disaster. The whiteboard doesn't know the difference. You have to tell it.

Redis is that whiteboard. It holds your data in RAM — fast, finite, and precious. When you set `maxmemory`, you draw the edge of the whiteboard. When you set `maxmemory-policy`, you answer the question: *when we hit that edge, are we allowed to erase things, and if so, which ones?*

The eviction policy is not a performance setting. It is a correctness setting. It encodes whether Redis is playing the role of a disposable cache or a durable source of truth, and picking the wrong one can silently destroy data or silently bring your application to its knees — both without a stack trace.

---

## What's Actually Happening

### How Redis tracks memory

Redis reports memory through the `INFO memory` command. The numbers it gives you are layered, and each layer tells you something different:

```
used_memory              — bytes allocated by the Redis allocator for your data
used_memory_rss          — bytes the OS has actually given to the Redis process (Resident Set Size)
mem_fragmentation_ratio  — used_memory_rss / used_memory
used_memory_peak         — the highest used_memory has ever been
used_memory_dataset      — memory used purely by your keys and values (subtracts overhead)
```

The gap between `used_memory` and `used_memory_rss` is fragmentation. When you delete a lot of keys, Redis frees them internally but the OS may not take those pages back immediately. A `mem_fragmentation_ratio` well above 1.0 (say, above 1.5) means the process is physically occupying much more RAM than your data actually needs — a common side effect of heavy write-then-delete workloads. Values below 1.0 mean Redis is using virtual memory beyond physical RAM, which is almost always a sign of trouble.

`INFO memory` also shows `maxmemory` (what you configured) and `maxmemory_human` (same, human-readable). If `maxmemory` is 0, there is no limit — Redis will happily grow until the OS kills it with OOM.

### The maxmemory limit and when it fires

When `maxmemory` is set to a positive value, Redis checks memory usage before every write command. If the check shows usage at or above the limit, Redis does not immediately reject the command — it first runs the eviction cycle. The eviction cycle attempts to free enough memory to satisfy the write, then retries. If it cannot free enough (because the policy forbids eviction, or because there is genuinely nothing evictable), it returns an error to the client.

This means the limit is not a hard cliff with a clean error. It is a soft boundary that Redis tries to manage gracefully, with the policy determining how aggressive that management is.

### The eviction policy matrix

Redis provides eight eviction policies, organized along two axes: *which keys are eligible* and *how a victim is chosen*.

**Eligibility axis:**

- `allkeys-*` — any key in the database is a candidate, regardless of whether it has a TTL.
- `volatile-*` — only keys that have an expiration set (TTL > 0) are candidates. Keys without a TTL are never touched.
- `noeviction` — no key is ever evicted. Redis returns an error on writes when the limit is hit.

**Selection axis (within the eligible pool):**

- `lru` — evict the key that was least recently *accessed* (read or written).
- `lfu` — evict the key that was least *frequently* accessed over time.
- `random` — evict a random key from the eligible pool.
- `ttl` — evict the key with the soonest expiration time (only meaningful for `volatile-ttl`).

Combining both axes gives you the full matrix:

| Policy | Eligible pool | Selection |
|---|---|---|
| `noeviction` | none | — |
| `allkeys-lru` | all keys | least recently used |
| `allkeys-lfu` | all keys | least frequently used |
| `allkeys-random` | all keys | random |
| `volatile-lru` | keys with TTL | least recently used |
| `volatile-lfu` | keys with TTL | least frequently used |
| `volatile-random` | keys with TTL | random |
| `volatile-ttl` | keys with TTL | soonest to expire |

`volatile-*` policies have a subtle trap: if no keys have a TTL, Redis has nothing to evict, and it behaves exactly like `noeviction` — returning errors on writes — even though you chose an eviction policy. This surprises engineers who set a `volatile-*` policy on a dataset where TTLs are inconsistently applied.

### Approximate LRU and LFU: the sampling reality

True LRU requires tracking the exact access time of every key and maintaining a sorted structure over the entire keyspace. At millions of keys, that bookkeeping cost is substantial. Redis uses *approximate* LRU: when an eviction is needed, it randomly samples a small pool of keys (configurable via `maxmemory-samples`, default 5), picks the least-recently-used among that sample, and evicts it.

A sample of 5 is surprisingly effective in practice. The probability that all 5 samples are "recent" keys when there are many stale ones is low. Raising `maxmemory-samples` to 10 makes the approximation closer to true LRU at the cost of more CPU per eviction. The Redis documentation has benchmarks showing the quality of approximation at different sample sizes — worth reading if you are tuning a latency-sensitive system.

LFU works differently. It does not track exact access counts — instead, each key stores an approximate frequency counter in a compact 8-bit logarithmic representation. The counter increases on access (with decreasing probability as it grows, so it doesn't just max out) and *decays over time* based on a configured decay period (`lfu-decay-time`). This decay is important: without it, a key that was accessed a million times last month but never touched since would permanently block eviction of keys accessed constantly today. LFU with decay is effectively "frequency of access recently," which is usually what you want.

The practical difference between LRU and LFU:

- **LRU** is good when access patterns are roughly temporal — recent things are relevant, old things are not.
- **LFU** is better when some keys are always hot regardless of when they were last touched — your product catalog home page, your most popular user profiles. LFU recognizes "this key is accessed thousands of times per hour" and protects it, even if it wasn't touched in the last few seconds.

### Internal encodings: the compact representation bonus

Redis uses different internal memory layouts depending on the size and content of a structure. Small hashes, small sets, small sorted sets, and short lists are stored in a compact "listpack" (or "ziplist" in older versions) encoding rather than the full hash table or skip list. This can cut memory usage by an order of magnitude for small structures.

You can inspect the encoding of any key with:

```
OBJECT ENCODING <key>
```

Common outputs:
- `listpack` / `ziplist` — compact sequential encoding, used when element count and element size are below configured thresholds.
- `hashtable` — a proper hash table, used once the structure grows past the threshold.
- `skiplist` — used for sorted sets that have grown large.
- `embstr` — a short string value embedded directly in the Redis object header.
- `raw` — a full dynamic string.
- `int` — a string value that is actually an integer, stored as the integer directly.

The thresholds that control when Redis upgrades from compact to full encoding are configurable: `hash-max-listpack-entries`, `hash-max-listpack-value`, `zset-max-listpack-entries`, and so on. Keeping these thresholds generous (but not unbounded) lets you store millions of small hashes in a fraction of the RAM a naive implementation would require. Once a structure crosses the threshold, it upgrades to the full encoding and *does not downgrade* even if you remove elements back below the limit.

### The "intent declaration" principle

Every eviction policy choice encodes an intent about what role Redis is playing:

- **`noeviction` + careful maxmemory sizing** says: "This is a primary data store. We will never silently lose a write. If we run out of room, we want an error immediately so we can alert and scale, not quiet data loss."

- **`allkeys-lru` or `allkeys-lfu`** says: "This is a cache. All data is reconstructable from the source of record. Evicting anything when memory is tight is acceptable — the cache will repopulate on the next miss."

- **`volatile-lru` or `volatile-lfu`** says: "This instance holds a mix of cached data (with TTLs) and permanent data (without TTLs). Evict only the cached stuff; never touch the permanent keys."

- **`volatile-ttl`** says: "When under pressure, help things that are almost expired over the finish line — evict the soonest-to-expire keys first. Useful when you want TTL expiration to be aggressive under load."

The common mistake is inheriting a default policy without thinking about it. Many Redis distributions default to `noeviction`. This is the safest default — it never loses data silently — but it means your cache will start returning `OOM command not allowed` errors to clients once it fills up, which is often worse than evicting some old cache entries.

---

## The Workflow (copy this)

This procedure sets up a memory-capped Redis instance, fills it past capacity, and lets you watch eviction happen. You need a local Redis installation or Docker.

**1. Start a memory-limited Redis instance**

Using Docker (recommended for a clean experiment):

```bash
docker run --name redis-evict -d \
  -p 6379:6379 \
  redis redis-server \
  --maxmemory 10mb \
  --maxmemory-policy allkeys-lru \
  --save ""
```

The `--save ""` disables persistence so memory behavior is clean. `10mb` is small enough to fill quickly.

**2. Open a redis-cli session and confirm the config**

```bash
docker exec -it redis-evict redis-cli
```

Inside redis-cli:

```
127.0.0.1:6379> CONFIG GET maxmemory
1) "maxmemory"
2) "10485760"

127.0.0.1:6379> CONFIG GET maxmemory-policy
1) "maxmemory-policy"
2) "allkeys-lru"
```

**3. Inspect the baseline memory report**

```
127.0.0.1:6379> INFO memory
```

Note `used_memory_human`, `used_memory_rss_human`, and `mem_fragmentation_ratio`. With an empty instance they will be small.

**4. Load data past the limit**

Exit redis-cli and run this from the shell — it writes 100,000 keys of roughly 100 bytes each (about 10 MB of data):

```bash
docker exec -it redis-evict redis-cli --pipe <<'EOF'
$(python3 -c "
for i in range(100000):
    key = f'key:{i}'
    val = 'x' * 100
    print(f'SET {key} {val}')
")
EOF
```

If you don't have Python handy, use a simple shell loop (slower):

```bash
for i in $(seq 1 50000); do
  docker exec redis-evict redis-cli SET "key:$i" "$(head -c 100 /dev/urandom | base64 | head -c 100)" > /dev/null
done
```

**5. Check memory again and look for eviction stats**

```
127.0.0.1:6379> INFO memory
127.0.0.1:6379> INFO stats
```

In `INFO stats`, look for:

```
evicted_keys: 12453
```

This is the cumulative count of keys Redis has evicted. If it is nonzero, eviction has fired. The `used_memory_human` should be hovering near your `maxmemory` limit rather than growing indefinitely.

**6. Check what's left**

```
127.0.0.1:6379> DBSIZE
```

The total key count will be less than what you wrote, because eviction has pruned it.

**7. Now switch to noeviction and observe the error**

```
127.0.0.1:6379> CONFIG SET maxmemory-policy noeviction
127.0.0.1:6379> SET newkey "this will fail if we are at the limit"
```

If memory is at the limit, you will see:

```
(error) OOM command not allowed when used memory > 'maxmemory'.
```

This is what `noeviction` looks like in practice. It is an explicit error, not a silent drop. That is the correct behavior for a primary store.

**8. Inspect an encoding**

```
127.0.0.1:6379> SET counter 42
127.0.0.1:6379> OBJECT ENCODING counter
"int"

127.0.0.1:6379> SET name "alice"
127.0.0.1:6379> OBJECT ENCODING name
"embstr"

127.0.0.1:6379> HSET user:1 name alice age 30 city london
127.0.0.1:6379> OBJECT ENCODING user:1
"listpack"
```

Add enough fields to cross the listpack threshold and watch it upgrade:

```
127.0.0.1:6379> CONFIG SET hash-max-listpack-entries 3
127.0.0.1:6379> HSET user:1 extra1 a extra2 b
127.0.0.1:6379> OBJECT ENCODING user:1
"hashtable"
```

---

## Produce the Artifact

After running the experiment above, write a short paragraph (150–250 words) answering this prompt:

> *"You are the engineer reviewing the Redis configuration for two services: (1) a session-token cache that can lose data on memory pressure without user impact beyond a re-login, and (2) a payment-pending store that tracks which transactions are awaiting confirmation and whose loss would cause double-charges or dropped payments. What eviction policy do you set for each, and why? What does each choice commit you to operationally?"*

Your paragraph should reference:
- The specific policy name for each service
- The semantic meaning of that choice (what you are declaring about the data)
- The operational consequence (what happens at the limit, and what you need to do about it)

**Example skeleton (fill in your reasoning):**

```
For the session-token cache, I would set maxmemory-policy to [___] because [___].
When the limit is hit, Redis will [___], which is acceptable because [___].
Operationally, this means [___].

For the payment-pending store, I would set maxmemory-policy to [___] because [___].
When the limit is hit, Redis will [___], which forces us to [___].
Operationally, this means we must [___] before this instance reaches capacity.
```

This is the artifact. Write it yourself. The act of completing it forces the key insight of this lesson: the policy is not a performance dial, it is a correctness commitment.

---

## Pitfalls

### 1. Leaving maxmemory unset in production

**Mistake:** Running Redis without a `maxmemory` limit. Redis will grow to consume all available RAM, trigger the OS OOM killer, and the process dies — taking all in-memory data with it.

**Fix:** Always set `maxmemory` to a value that leaves headroom for the OS and other processes. A common rule of thumb is to not exceed 75–80% of total system RAM, and to monitor `used_memory_rss` (not just `used_memory`) because fragmentation can push RSS higher than you expect.

### 2. Choosing volatile-* on a dataset without TTLs

**Mistake:** Setting `volatile-lru` thinking Redis will evict stale data, but forgetting that most (or all) of the keys have no TTL set. The eligible pool is empty, so Redis falls back to `noeviction` behavior and starts returning OOM errors — despite you having chosen an eviction policy.

**Fix:** Either use `allkeys-lru` if you want any-key eviction, or ensure that all cache-tier keys are written with a TTL so they are eligible under `volatile-*` policies.

### 3. Mixing cache and primary store in one Redis instance with one policy

**Mistake:** Running session cache keys and canonical user-profile keys in the same Redis database, then setting `allkeys-lru`. Under memory pressure, Redis might evict a canonical user profile — data you thought was permanent — because it happened to be the least recently accessed.

**Fix:** Separate concerns into separate Redis instances (or at minimum separate databases, though policies apply per-instance, not per-database). Or use `volatile-*` and ensure only cache-tier keys carry TTLs.

### 4. Ignoring mem_fragmentation_ratio

**Mistake:** Seeing `used_memory` well below `maxmemory` and assuming you have headroom, while `used_memory_rss` is actually near or above it — meaning the OS is already under memory pressure from the Redis process.

**Fix:** Monitor `mem_fragmentation_ratio` in your metrics pipeline. A ratio consistently above 1.5 may warrant restarting Redis (which causes defragmentation on reload), or enabling the active defragmentation feature (`activedefrag yes` in config) if your Redis version supports it. Always use RSS as the more conservative memory figure for capacity planning.

### 5. Treating eviction count as a performance metric, not a data-loss signal

**Mistake:** Dashboarding `evicted_keys` as a throughput metric and not alerting on it for a service that uses Redis as a primary store.

**Fix:** For caches, `evicted_keys > 0` is normal. For primary stores with `noeviction`, `evicted_keys` should always be zero — if it is not, your policy is misconfigured. Alert on any nonzero eviction for primary-store Redis instances.

### 6. Over-tuning maxmemory-samples without profiling

**Mistake:** Raising `maxmemory-samples` to a high value (e.g., 20–30) across all instances to get "closer to true LRU" without measuring the CPU cost of eviction cycles.

**Fix:** Benchmark first. The default of 5 samples is well-chosen for most workloads. Raising to 10 is a reasonable first step if you see poor eviction quality. Beyond 10, the marginal improvement in LRU accuracy is small, and you are burning CPU on every eviction cycle.

### 7. Crossing the listpack threshold accidentally

**Mistake:** Storing small hashes as user objects and keeping memory low with listpack encoding — then adding one more field per object (perhaps a new feature flag) that pushes every hash above the element threshold, triggering mass upgrade to hashtable and doubling memory overnight.

**Fix:** Understand your encoding thresholds (`hash-max-listpack-entries`, `hash-max-listpack-value`) and verify that your typical object sizes stay comfortably below them. If a new field would push objects across the threshold, consider whether it belongs in Redis at all, or whether the threshold should be raised in concert with a memory capacity review.

---

## Terms Used

**`maxmemory`**
A Redis configuration directive that sets the upper bound on memory Redis will use for data. When set to 0, no limit is enforced. When set to a positive byte count, Redis enforces this limit by running eviction before writes.

**`maxmemory-policy`**
The configuration directive that determines Redis's behavior when `maxmemory` is reached. It selects both the eligible pool (allkeys, volatile, or none) and the victim-selection strategy (lru, lfu, random, ttl).

**`noeviction`**
An eviction policy under which Redis never silently removes a key. Instead, write commands return an OOM error when the memory limit is reached. The correct choice for any Redis instance that holds data that cannot be silently lost.

**`allkeys-lru` / `allkeys-lfu`**
Eviction policies that consider every key a candidate for eviction, using least-recently-used or least-frequently-used selection respectively. Appropriate for pure cache workloads where all data is reconstructable.

**`volatile-lru` / `volatile-lfu` / `volatile-random` / `volatile-ttl`**
Eviction policies restricted to keys that have an expiration set. Keys without a TTL are protected from eviction under these policies. Appropriate for mixed instances that hold both ephemeral cache data and permanent data.

**Approximate LRU**
Redis's implementation of LRU eviction, which samples a configurable number of random keys (`maxmemory-samples`) and evicts the least-recently-used among that sample, rather than maintaining a full sorted access history. Efficient and effective in practice.

**LFU (Least Frequently Used)**
An eviction strategy that tracks how often a key is accessed over time, using an approximate logarithmic counter with time-based decay. Protects persistently hot keys that LRU would evict after a brief quiet period.

**`lfu-decay-time`**
Configures how quickly LFU access-frequency counters decay toward zero over time. Prevents old, once-popular keys from permanently occupying the "high frequency" bucket when they are no longer active.

**`used_memory`**
The byte count of memory allocated by the Redis allocator for your data and internal structures. Does not include OS-level fragmentation overhead.

**`used_memory_rss`**
The byte count of physical memory the OS has assigned to the Redis process (Resident Set Size). This is the number that matters for OS-level capacity planning.

**`mem_fragmentation_ratio`**
The ratio of `used_memory_rss` to `used_memory`. A ratio well above 1.0 indicates fragmentation (the process occupies more physical memory than the data needs). A ratio below 1.0 indicates Redis is using swap.

**`evicted_keys`**
A cumulative counter reported in `INFO stats` showing how many keys Redis has evicted since startup. Nonzero for caches under pressure; should be zero for primary stores.

**listpack (ziplist)**
A compact sequential memory encoding used by Redis for small hashes, small sets, small sorted sets, and short lists. Stores data in a flat byte array rather than a hash table or linked list, dramatically reducing per-element overhead. Redis upgrades a structure from listpack to a full encoding when it exceeds configured size or element-count thresholds.

**`OBJECT ENCODING <key>`**
A Redis command that returns the internal memory encoding of a key's value. Useful for verifying that small structures are using compact encodings and for diagnosing unexpected memory growth.

**Active defragmentation (`activedefrag`)**
A Redis feature (when enabled) that incrementally defragments memory in the background, moving data to reduce the gap between `used_memory` and `used_memory_rss`. Trades CPU cycles for lower fragmentation.

---

## Going Deeper

**Benchmark your eviction policy.** Load a representative dataset into a staging Redis instance, cap it at a realistic `maxmemory`, and drive traffic through it. Watch `evicted_keys` and cache hit rates (if you are tracking them in your application) to see whether LRU or LFU better matches your access pattern. LFU almost always wins on workloads with a hot minority of keys; LRU is simpler and fine when access is broadly temporal.

**Explore the memory overhead of encoding thresholds.** Use `OBJECT ENCODING` and `MEMORY USAGE <key>` on representative objects before and after threshold adjustments. `MEMORY USAGE` returns the byte cost of a single key including its metadata, and it is the most direct tool for measuring the memory impact of encoding decisions.

**Read the Redis source comments on approximate LRU.** The implementation is in `evict.c` and is remarkably readable. Understanding how the pool-based approximation works builds genuine intuition for why the default sample size is good enough.

**Study `OBJECT FREQ`** — the command that returns the LFU access frequency counter for a key. Watching it change as you access keys repeatedly and then stop is the clearest possible demonstration of logarithmic increment with time decay.

**Set up memory alerting.** Before moving on, wire `used_memory_rss` and `evicted_keys` into your monitoring system (Prometheus redis_exporter is the standard path). The next lesson on persistence is only useful if you know when you are about to lose data — and the moment `used_memory` approaches `maxmemory` is exactly when you need to know.

**Bridge to L06 — Persistence:** Eviction is about what Redis drops from RAM under pressure. Persistence is about what survives at all when the process exits or the machine reboots. The two concerns are orthogonal but interact: an instance under heavy memory pressure may be snapshotting or appending to a log at the same moment it is evicting keys — understanding both mechanisms lets you reason about what state is truly durable versus what is merely in RAM.
