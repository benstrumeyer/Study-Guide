# Lesson 5 — Caching: Buying Latency With Staleness

> **The core trade**: Put a small, fast copy of your hottest data in front of the slow store so most reads never touch the database — but name exactly what staleness you accepted to get there.

**Tier:** Intermediate  ·  **Lesson handle:** A cache plan for the URL shortener's read path: the chosen pattern justified from the read/write mix, what you cache and deliberately don't, a TTL and eviction policy, the invalidation story, and a one-sentence tradeoff naming the accepted staleness.

---

## Intuition

Picture a kitchen with two storage options: a basement pantry that holds everything, and a small countertop spice rack right next to the stove. The pantry is the source of truth — every spice you own lives there, organized perfectly. But every time you reach for cumin while cooking, you don't want to jog downstairs, find it on a shelf, and jog back. That round trip takes ten seconds instead of one. So you keep the twelve spices you use every single day on the counter. Reaching for them takes one second flat.

The counter copy can go stale. You refill the cumin jar from the bag in the pantry, but if you forget to update it when you buy a different brand, the label on the counter says "cumin" but the jar now holds something else. The counter can also run out of space — twelve spices fit comfortably, but if you start keeping thirty things on the counter, it becomes a cluttered mess and you can't find anything. And if five people are cooking the same dish simultaneously, they might all notice the cumin jar is empty at exactly the same moment and all sprint to the pantry at once, creating a stampede in the stairwell.

That is caching in a single paragraph. The pantry is your database. The counter is your cache. The spices you use every day are your hot keys. The stale label is a TTL or invalidation failure. The clutter problem is eviction. The stampede is — well — a cache stampede. Every concept in this lesson lives inside that kitchen analogy. Keep it in mind.

---

## What's actually happening

### Why a cache exists — the hot-key skew

If every row in your database were read with equal frequency, a cache wouldn't help much. You'd need to keep almost the entire dataset in memory to get any benefit at all. But that is not how real systems behave.

Real traffic follows a distribution that looks roughly like a power law. A tiny fraction of the keys — the hot keys — absorb the vast majority of the reads. In a URL shortener, the ten links that went viral today will between them account for half your total redirect traffic. In a social network, a handful of celebrities' profiles will be fetched millions of times per hour while most user profiles are barely touched. In an e-commerce site, a dozen featured products will be in every other session while thousands of product pages are visited once a month.

This skew is what makes caching so powerful. If five percent of your keys take eighty percent of your traffic, you only need to cache that five percent to absorb eighty percent of your database reads. You do not need infinite memory. You need a cache that is large enough to hold the hot fraction of your working set — and the hot fraction is, by definition, small.

The numbers matter here. A typical in-process cache hit takes microseconds. A networked in-memory store like Redis takes roughly a single-digit millisecond round trip. A database read from a warm buffer pool might take five to twenty milliseconds. A cold database read that triggers disk I/O might take tens to hundreds of milliseconds. The cache delivers that latency reduction by keeping the answer in a place that is physically closer and faster to read — RAM instead of disk, and often on the same machine or the same datacenter rack instead of across the network to a database cluster.

The flip side is that memory is expensive and finite. You cannot cache everything. You must pick what deserves a spot on the counter.

---

### The placement patterns and their personalities

There are four main patterns for putting a cache in front of a store. They differ in who is responsible for reading from and writing to the cache, and in what promises they make about consistency.

**Cache-aside (also called lazy loading)** is the default pattern and the one you should reach for unless you have a specific reason to choose something else. The application code is in charge. On a read: check the cache first. If the key is there (a cache hit), return it immediately and skip the database entirely. If it is not there (a cache miss), read from the database, store the result in the cache under that key with a TTL, and return it to the caller. On a write: update the database, then invalidate — or optionally update — the cache entry for that key.

The personality of cache-aside is pragmatic and explicit. You only cache what actually gets read. Cold data never takes up memory. The downside is that the first request after a cache miss (or after a deployment that wiped the cache) pays the full database cost, and if the database is under heavy load, many simultaneous first-reads can overwhelm it — this is the stampede problem, discussed below.

**Read-through** moves the cache-population responsibility from the application into the cache layer itself (a smart cache client or a caching proxy). When the application asks for a key and the cache misses, the cache layer fetches the value from the database on the application's behalf, stores it, and returns it. The application code is simpler — it always talks to the cache and never directly to the database for reads. Read-through is conceptually tidier but requires a cache library or proxy that supports it, and you lose some visibility into what is happening at the cache boundary.

**Write-through** pairs naturally with read-through. On every write, the application writes to the cache first (or through the cache layer), and the cache layer synchronously writes to the database before acknowledging the write. Every write is durably committed to the database and simultaneously refreshes the cache entry. The advantage: the cache is always fresh for the keys you have written recently. The cost: every write now pays double — a cache write plus a database write — and your write latency goes up accordingly. Write-through makes the most sense when reads are very frequent on recently-written keys and you cannot tolerate even the brief staleness of a cache-aside miss.

**Write-behind (also called write-back)** is the most aggressive pattern. On a write, the application acknowledges the operation as soon as the cache is updated, and the cache layer flushes the write to the database asynchronously, in the background, potentially batching many writes together. Write-behind can dramatically reduce write latency and database write load because the database sees far fewer, larger writes. The cost is serious: if the cache node crashes before flushing, writes are lost. You have traded durability for throughput. Write-behind is appropriate for use cases where losing a few seconds of data is tolerable — think real-time analytics counters, gaming leaderboards, view counts on videos — and completely inappropriate for anything with financial or safety implications.

A table to make the personalities concrete:

| Pattern | Who reads from DB | Who writes to DB | Freshness | Write cost | Risk |
|---|---|---|---|---|---|
| Cache-aside | App (on miss) | App (directly) | Eventual; TTL-controlled | Normal | Miss storms |
| Read-through | Cache layer (on miss) | App (directly) | Eventual; TTL-controlled | Normal | Miss storms |
| Write-through | Cache layer (on miss) | Cache layer (sync) | High; refreshed on write | Double | Write latency |
| Write-behind | Cache layer (on miss) | Cache layer (async) | High in cache; DB lags | Reduced | Data loss on crash |

For the URL shortener — which has a heavily read-skewed access pattern, where each short code is written once and then read potentially millions of times — cache-aside is the natural fit. Writes are rare. There is no reason to pay the write overhead of write-through. The slight staleness between a write and a cache population is acceptable because URL mappings are immutable: once a short code points to a destination, it never changes.

---

### What to cache and what not to cache

Not everything belongs on the counter. The decision of what to cache should be driven by three questions:

**Is this key read frequently?** Hot keys are the primary candidates. If a key is read once a week, caching it wastes memory and adds complexity for no benefit.

**Is the value expensive to compute or retrieve?** Some values are cheap to recompute from scratch. Others require a slow database join, a network call to a third-party service, or a complex aggregation over millions of rows. The expensive ones earn their place in cache more than cheap ones.

**Is the read-to-write ratio high?** A key that is written to every five seconds and read once a minute does not benefit from caching: the invalidation or TTL churn will keep evicting it before anyone reads the stale version, so the hit rate will be close to zero.

Good cache candidates in a URL shortener: the mapping from short code to long URL (written once, read potentially millions of times, trivially small value). Good cache candidates in a social network: a user's profile (changes infrequently, read thousands of times per day). Good cache candidates in e-commerce: product catalog pages, featured items, category listings.

Bad cache candidates: user account balances (writes are frequent and correctness is critical — staleness is unacceptable). Bad cache candidates: shopping cart contents (write-heavy, user-specific, and small in total volume — there is no hot-key skew to exploit). Bad cache candidates: audit logs and event streams (write-only or write-heavy, never read back from the cache path). Bad cache candidates: any data that changes faster than your TTL, because you will get a cache full of entries that are almost always stale.

There is a subtler anti-pattern: caching at the wrong granularity. Caching a full rendered HTML page is very coarse-grained — one write to any field of any record on that page invalidates the whole cached page. Caching individual records is fine-grained — each write invalidates exactly one entry. Choosing the right granularity is part of the design.

---

### The hardest problem: invalidation

Phil Karlton's famous quip — that there are only two hard things in computer science, cache invalidation and naming things — survives because it is true. Invalidation is genuinely hard because it sits at the intersection of concurrency, consistency, and operational complexity.

There are three main invalidation strategies, each with its own personality.

**TTL (time to live)** is the simplest: every cache entry has an expiry time. After the TTL elapses, the entry is considered stale and will be evicted or overwritten on the next read. TTL is easy to implement and requires no coordination between the writer and the cache. The downside is that you accept staleness for up to the length of the TTL. If your TTL is sixty seconds, a user might see data that is up to sixty seconds out of date. For a URL shortener where links rarely or never change, a TTL of an hour is fine. For a bank balance, any TTL is too long. TTL alone is sufficient when the staleness window is acceptable to the product.

**Explicit invalidation on write** is the precise approach: whenever a write happens, the writer also deletes or updates the affected cache entries. In cache-aside, the standard idiom is to delete the cache entry on write (rather than update it), so the next read will repopulate it fresh from the database. Deleting on write is safer than updating on write because it avoids a race condition: if you update the cache with new value V at the same moment another thread is reading value V-minus-one and about to overwrite the cache with the old value, you can end up with a stale entry that has no TTL to rescue you. Deleting forces the next reader to go to the database and get the authoritative value.

The challenge with explicit invalidation at scale is that the writer must know which cache keys to invalidate, and in a complex system, a single write might affect multiple denormalized cache entries. A profile update might invalidate the profile cache entry, every cached search result that included that profile, and every cached feed item that displayed it. Keeping this fan-out under control is one of the central complexity costs of caching.

**The cache stampede** (also called dog-pile effect or thundering herd) is the failure mode where a popular cache entry expires and dozens or hundreds of simultaneous requests all miss the cache at the same moment, all race to the database to recompute the value, and all try to write it back to the cache simultaneously. The database goes from zero load (cache absorbing everything) to massive load (everyone hitting it at once) in an instant.

There are a few mitigations. The simplest is to set TTLs with a small random jitter: instead of every entry expiring after exactly 3600 seconds, expire them between 3540 and 3660 seconds. This spreads expirations out so they don't all happen at the same moment. A more robust approach is probabilistic early reactivation: when a request finds a cache entry that is close to its expiration, it probabilistically decides to refresh it early (with some small probability), so the cache is refreshed in the background before it actually expires. The most robust approach for very hot keys is a lock on cache population: the first request to miss the cache acquires a distributed lock, populates the cache, and releases the lock, while all other simultaneous misses wait briefly and then read the freshly populated entry. This adds complexity but prevents the stampede entirely.

---

### Eviction policies

Memory is finite. When the cache is full and a new entry needs to be added, the cache must evict something. The eviction policy determines which entry gets removed.

**LRU (Least Recently Used)** evicts the entry that was read or written least recently. The intuition is that if you haven't touched something in a long time, you probably won't touch it soon, so it is the safest thing to discard. LRU works well for the typical hot-key distribution where a small number of popular keys are read repeatedly and a long tail of cold keys sits mostly idle. LRU will naturally keep the hot keys in memory and evict the cold ones.

**LFU (Least Frequently Used)** evicts the entry that has been accessed the fewest total times. LFU rewards consistently popular keys and is better than LRU in some workloads — a key that was read a million times but not in the last five minutes should probably stay in cache longer than a key that was read twice five minutes ago. The downside is that LFU requires tracking access counts, which adds overhead, and it can be slow to adapt when traffic patterns shift (a previously hot key that suddenly goes cold will have a very high count and won't be evicted for a long time).

**FIFO (First In, First Out)** evicts the oldest entry by insertion time. Simple to implement, but ignores access patterns entirely. Rarely the right choice for a production cache.

**Random eviction** picks a random entry to evict. Surprisingly, random eviction performs comparably to LRU in many workloads because the hot-key skew means that randomly chosen victims are statistically more likely to be cold than hot. It is simpler than LRU and avoids the bookkeeping overhead.

For a URL shortener's read cache, LRU is the sensible default. The hottest short codes — those that went viral today — will be read constantly and will always stay near the front of the LRU order. Old codes that haven't been accessed in days will drift to the back and be evicted first, freeing memory for the new hot keys.

---

### The spine: staleness is the price of the ticket

Every caching decision is ultimately a purchase. You are buying latency and throughput by surrendering freshness. The question is never "should I use a cache?" but "how stale can I afford to be, and does the purchase price make sense for this data?"

For a URL shortener, the URL-to-destination mapping is immutable in most designs: once you create a short link, the destination is fixed. Staleness is essentially free — a cached mapping is as good as the database's copy because the database's copy never changes. You could set a TTL of a day, a week, or even longer, and users would never notice.

For an account balance, even one second of staleness is dangerous. A user checks their balance, sees enough funds, clicks purchase, and the purchase goes through — but in that one second, another device also spent money and the balance was already insufficient. Caching balances is a path to financial inconsistency. The right answer is to not cache balances at all, or to cache them only for display purposes with a very short TTL and never use the cached value for write decisions.

This is the fundamental principle: how stale is tolerable depends entirely on the product, not on the technology. The cache doesn't decide. The product requirements decide. Your job as the designer is to make that decision explicit and document it so that anyone reading your design can audit the tradeoff.

---

## The workflow (copy this)

Use this six-step sequence every time you add a cache to a design.

**Step 1: Confirm read-heaviness and hot-key skew.**
Before touching anything, verify that your read:write ratio is high enough to make caching worthwhile. A system that is 95% reads and 5% writes is an excellent cache candidate. A system that is 50/50 is a marginal candidate and you should think carefully. Also look for hot-key skew: are a small fraction of keys taking a large fraction of traffic? If traffic is flat across all keys, your cache hit rate will be low and the complexity cost may not be worth it.

**Step 2: Pick the pattern from the read/write mix.**
For a read-heavy, write-infrequent system (URL shortener, social profiles, product catalog): cache-aside. For a read-heavy system where freshness on recently-written records is important: write-through. For a write-heavy system where you need to absorb burst writes: write-behind (and accept the durability risk). Read-through is a variant of cache-aside that can simplify application code if your caching library supports it well.

**Step 3: Choose what to cache.**
Make a short explicit list: "We cache X, Y, and Z. We deliberately do not cache A, B, and C." State the reason for each inclusion and exclusion. Hot, expensive, read-heavy data goes in. Write-heavy, consistency-critical, rarely-read data stays out.

**Step 4: Set the TTL and eviction policy.**
Pick a TTL that is long enough to absorb traffic but short enough that staleness is acceptable. For immutable or rarely-changing data, the TTL can be very long (hours to days). For frequently-changing data, the TTL must be short (seconds to minutes), and you should question whether caching is worthwhile at all. Choose LRU eviction unless you have a specific reason to use something else. Size the cache based on your hot working set: estimate how many distinct hot keys exist, how large each cached value is, and multiply.

**Step 5: Define invalidation on writes.**
Write down, explicitly, what happens to the cache when a write occurs. If you are using TTL alone: state the maximum staleness window and confirm that the product can tolerate it. If you are using explicit invalidation: name every cache key that must be deleted or updated on each type of write. Make sure the code path that writes to the database also invalidates the cache — these operations should be coupled, not optional.

**Step 6: State the staleness you accept.**
Write one sentence that names the tradeoff. "We accept up to sixty seconds of staleness on URL mappings in exchange for near-zero database read load on hot links." This sentence forces you to make the decision explicit, and it gives future readers a clear understanding of the design choice.

---

## Produce the artifact

Copy this fenced block and fill it in for your design.

```
CACHE PLAN — [System Name]
==========================

READ/WRITE PROFILE
  Read:write ratio:        [e.g. 98:2]
  Hot-key skew:            [e.g. top 1% of short codes take ~80% of redirect traffic]
  Justification for cache: [e.g. extreme read skew; hot codes absorb nearly all traffic]

PATTERN
  Chosen pattern:          [cache-aside | read-through | write-through | write-behind]
  Reason:                  [e.g. writes are rare and always produce a new immutable mapping;
                            no need for write-through overhead]

WHAT WE CACHE
  Cached:
    - short_code → long_url   [immutable once written; read millions of times per viral link]
  Deliberately NOT cached:
    - [e.g. account balances — correctness critical, cannot tolerate staleness]
    - [e.g. write-heavy analytics counters — invalidation churn would exceed hit rate]

TTL AND EVICTION
  TTL:                     [e.g. 1 hour; acceptable because mappings are immutable]
  TTL jitter:              [e.g. ±5 minutes to prevent stampede on mass expiry]
  Eviction policy:         [e.g. LRU]
  Cache size target:       [e.g. ~10 MB for the hot working set of ~100k codes at ~100 bytes each]

INVALIDATION
  On write (new short code created):
    [e.g. no action needed — new codes aren't in the cache yet; will be populated on first read]
  On write (destination updated, if supported):
    [e.g. delete cache entry for that short_code immediately on update]
  Stampede mitigation:
    [e.g. TTL jitter; optionally a short lock on first population for the top 0.01% hottest codes]

STALENESS ACCEPTED
  [e.g. "We accept up to 1 hour of staleness on URL mappings in exchange for absorbing ~95%
  of redirect reads in cache and keeping database load near-zero for viral links.
  Immutability of mappings makes this a one-way door: a cached value is always correct."]
```

---

## Pitfalls

**Pitfall 1: Caching write-heavy data.**
The tell: your invalidation logic runs more often than your cache is actually read. You are expending effort to keep a cache entry fresh, but nobody reads it before the next write arrives. Metrics will show a hit rate near zero for the entries you thought were worth caching.
Fix: Before caching anything, estimate the read:write ratio for that specific key type. If writes outpace reads, don't cache it. Move on.

**Pitfall 2: Ignoring invalidation until users complain.**
The tell: users are reporting that they see old data — a profile still shows a deleted photo, a price still shows yesterday's number after a promotion ended. This almost always means invalidation logic was added as an afterthought or not added at all.
Fix: Invalidation must be designed at the same time as the cache, not afterward. Write down the invalidation contract in step 5 before you write any code. Test it: write a value, update the backing store, and verify that the next read returns the new value, not the old one.

**Pitfall 3: No eviction policy, or a cache that grows without bound.**
The tell: memory usage on the cache node climbs steadily over days. Either the process eventually crashes, or the operating system starts swapping, and performance collapses.
Fix: Always configure a maximum memory limit and an eviction policy. In Redis, `maxmemory` and `maxmemory-policy` are the relevant settings. In an in-process cache, most libraries accept a maximum entry count or maximum byte size at construction. Size the cache based on your hot working set estimate, set the limit slightly above that, and let LRU evict cold entries naturally.

**Pitfall 4: Cache stampede on popular key expiry.**
The tell: your monitoring shows periodic spikes in database query latency — everything is smooth, then suddenly there is a sharp burst of DB load, then it settles back down. The spikes correlate with the TTL of your hottest cache entries.
Fix: Add TTL jitter to spread expirations. For your single most trafficked key (a viral URL, a pinned tweet, a featured product), consider a background refresh job that repopulates the cache proactively before the TTL expires, so the cache is never cold for that key.

**Pitfall 5: Treating the cache as a source of truth.**
The tell: the application reads from the cache without a fallback to the database, and when the cache is flushed (deployment, memory pressure, planned maintenance), the application returns empty results or errors rather than falling back to the slower but authoritative store.
Fix: The cache is always a best-effort read acceleration layer. The database is the source of truth. Every cache read must have a fallback path: on a miss, go to the database. Never design a system that is broken when the cache is empty — that makes cache evictions a production incident.

**Pitfall 6: Wrong granularity of caching.**
The tell: a single field update on a record causes a large cached object to be invalidated and expensively recomputed on the next read. Alternatively, you are caching at such fine granularity that the number of cache entries is enormous and memory savings are minimal.
Fix: Think about what the downstream consumer actually reads in one request. Cache at the granularity of a natural read unit — a profile page, a product listing, a short code mapping — not at the granularity of individual database fields, and not at the granularity of entire multi-record pages unless those pages rarely change.

---

## Terms used

- **Cache**: A small, fast storage layer that holds copies of frequently accessed data so that reads can be served without going to the slower primary store.

- **Cache hit**: A read request that finds the key it needs already present in the cache. No trip to the database is required.

- **Cache miss**: A read request that does not find the key in the cache. The application must fall back to the database, return the result to the caller, and usually store it in the cache for next time.

- **Cache-aside**: A caching pattern in which the application code is responsible for checking the cache on reads, populating it on misses, and invalidating entries on writes. Also called lazy loading.

- **Read-through**: A caching pattern in which the cache layer itself is responsible for fetching from the database on a miss and returning the result. The application code only ever talks to the cache.

- **Write-through**: A caching pattern in which every write goes through the cache layer, which synchronously writes to both the cache and the database before acknowledging the write. Keeps the cache fresh at the cost of higher write latency.

- **Write-behind**: A caching pattern in which writes are acknowledged as soon as the cache is updated, and the cache layer flushes writes to the database asynchronously in the background. Reduces write latency and database write load at the risk of data loss if the cache crashes before flushing.

- **TTL (time to live)**: The duration after which a cache entry is considered stale and should be evicted or refreshed. After the TTL elapses, the next read will be a cache miss.

- **Eviction**: The process of removing an entry from the cache to make room for a new one, when the cache has reached its memory or entry-count limit.

- **LRU (Least Recently Used)**: An eviction policy that removes the entry that was accessed (read or written) least recently. Keeps frequently-accessed hot keys in memory and evicts cold ones.

- **Invalidation**: The act of removing or updating a cache entry when the underlying data changes, so that future reads do not return stale values.

- **Staleness**: The condition of a cache entry holding a value that no longer matches the authoritative value in the database. Staleness is bounded by the TTL in a TTL-only scheme, or by the correctness of explicit invalidation logic.

- **Cache stampede**: The failure mode where a popular cache entry expires and many simultaneous requests all miss the cache at the same moment, all race to the database, and overwhelm it with concurrent reads. Also called dog-pile effect or thundering herd.

- **Hot key**: A cache key (or database key) that receives a disproportionately large share of total traffic. The top few hot keys often account for the majority of total reads in a skewed workload.

---

## Going deeper

**Read:**
- Study the Redis documentation on eviction policies (`maxmemory-policy` options) to understand the practical tradeoffs between LRU, LFU, and random eviction at the implementation level.
- Look up "cache invalidation patterns" in the context of distributed systems — the Facebook Memcached paper ("Scaling Memcache at Facebook") is a landmark description of how invalidation complexity grows when you have hundreds of cache servers and many database replicas.
- Read about probabilistic cache expiry (also called XFetch) as a concrete algorithmic approach to preventing stampedes without locks.

**Practice:**
- Take the URL shortener from Lesson 4. Add an explicit cache plan: write out the six-step workflow for it. Vary the assumptions — what changes in your plan if short codes are mutable (a premium feature lets users retarget their link)? Now invalidation matters and your earlier "immutable = no invalidation needed" reasoning breaks down.
- Design a cache plan for a social network's user profile page. The profile changes a few times per week at most, but is read thousands of times per day per active user. What pattern do you choose? What is your TTL? What do you invalidate on a profile update?
- Think through a cache plan for a flash-sale e-commerce site. Prices and inventory change rapidly during a sale, but product descriptions change rarely. Which fields do you cache? With what TTL? What happens if your cache serves a price of $50 but the database already has $40 because a flash discount just activated?

**Bridge to Rung 6:**
Caching gives you enormous read throughput from a single database, but it does not solve the problem of what happens when that database goes down. Your cache is a read accelerator; the database is still the single node that accepts writes and holds authoritative state. One hardware failure, one maintenance window, one botched deployment — and your entire write path goes dark. The answer is replication: give the database one or more followers that hold a copy of the data, so reads can continue from a follower even when the leader is unavailable, and a follower can be promoted to leader when the original leader fails. Rung 6 adds replicas to the architecture, forces you to think about replication lag (which creates its own form of staleness, distinct from cache staleness), and makes you place your system on the strong-to-eventual consistency spectrum. Everything you learned about staleness in this lesson will carry forward — a replica experiencing replication lag is, in a precise sense, a cache with an unpredictable TTL.
