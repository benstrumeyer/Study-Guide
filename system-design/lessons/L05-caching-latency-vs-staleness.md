# Lesson 5 — Caching: Buying Latency With Staleness

> **The core trade**: Put a small, fast copy of your hottest data in front of the slow store so most reads never touch the database — but name exactly what staleness you accepted to get there.

**Tier:** Intermediate  ·  **Lesson handle:** A cache plan for the URL shortener's read path: the chosen pattern justified from the read/write mix, what you cache and deliberately don't, a TTL and eviction policy, the invalidation story, and a one-sentence tradeoff naming the accepted staleness.

---

## Intuition

Picture a kitchen with a basement pantry that holds everything and a small spice rack next to the stove. The pantry is the source of truth, but jogging downstairs for cumin mid-recipe takes ten seconds instead of one — so the twelve spices you use daily live on the counter.

The counter copy can go stale: refill the jar with a different brand and forget to relabel it, and the counter lies. The counter can also run out of space — thirty jars and it's clutter. And if five cooks all find the cumin jar empty at the same moment, they all sprint to the pantry at once and stampede the stairwell.

That is caching in a paragraph. Pantry = database. Counter = cache. Daily spices = hot keys. Wrong label = TTL or invalidation failure. Clutter = eviction. Stairwell pile-up = cache stampede. Every concept in this lesson lives in that kitchen.

---

## What's actually happening

### Why a cache exists — the hot-key skew

If every row were read with equal frequency, a cache wouldn't help much — you'd need nearly the whole dataset in memory to see any benefit. Real traffic doesn't behave that way. It follows roughly a power law: a tiny fraction of keys — the hot keys — absorb the vast majority of reads. In a URL shortener, today's ten viral links account for half the redirect traffic. In a social network, a handful of celebrity profiles are fetched millions of times per hour while most profiles are barely touched.

This skew is what makes caching powerful. If five percent of your keys take eighty percent of your traffic, caching that five percent absorbs eighty percent of your database reads. You don't need infinite memory — just enough for the hot fraction of the working set, which is by definition small.

The latency numbers explain the payoff. An in-process cache hit takes microseconds. A networked in-memory store like Redis takes roughly a single-digit-millisecond round trip. A database read from a warm buffer pool might take five to twenty milliseconds; a cold read that hits disk can take tens to hundreds. The cache wins by keeping the answer somewhere physically closer and faster — RAM instead of disk, often on the same machine or rack.

The flip side: memory is expensive and finite. You must pick what deserves a spot on the counter.

---

### The placement patterns and their personalities

Four main patterns put a cache in front of a store. They differ in who reads/writes the cache and what they promise about consistency.

**Cache-aside (also called lazy loading)** is the default — reach for it unless you have a specific reason not to. The application is in charge. On a read: check the cache; on a hit, return immediately; on a miss, read the database, store the result under that key with a TTL, and return it. On a write: update the database, then invalidate (or optionally update) the cache entry.

```mermaid
sequenceDiagram
    participant App
    participant Cache
    participant DB
    Note over App,DB: Read (cache-aside)
    App->>Cache: GET key
    alt hit
        Cache-->>App: value
    else miss
        Cache-->>App: (not found)
        App->>DB: SELECT key
        DB-->>App: value
        App->>Cache: SET key (with TTL)
    end
    Note over App,DB: Write (cache-aside)
    App->>DB: UPDATE key
    App->>Cache: DELETE key
```

**The cache-aside contract: the app owns both the miss-fill on reads and the delete on writes — forget either half and you get staleness.**

Cache-aside is pragmatic and explicit: you only cache what actually gets read, so cold data never occupies memory. The downside is that the first request after a miss (or after a deploy that wiped the cache) pays full database cost — and many simultaneous first-reads can overwhelm the database. That's the stampede problem, covered below.

**Read-through** moves cache population from the application into the cache layer itself (a smart client or caching proxy). On a miss, the cache layer fetches from the database on the app's behalf, stores it, and returns it. Application code is simpler — it only ever talks to the cache for reads — but you need a library or proxy that supports it, and you lose some visibility at the cache boundary.

**Write-through** pairs naturally with read-through. Every write goes to the cache layer, which synchronously writes the database before acknowledging. The cache is always fresh for recently written keys; the cost is that every write pays double and write latency rises. It makes sense when reads on recently-written keys are frequent and even brief staleness is unacceptable.

**Write-behind (also called write-back)** is the most aggressive: the write is acknowledged as soon as the cache is updated, and the cache layer flushes to the database asynchronously, often batching. Write latency and database write load drop dramatically. The cost is serious: if the cache node crashes before flushing, writes are lost. You traded durability for throughput. Appropriate where losing a few seconds of data is tolerable — analytics counters, gaming leaderboards, view counts — and completely inappropriate for anything financial or safety-critical.

| Pattern | Who reads from DB | Who writes to DB | Freshness | Write cost | Risk |
|---|---|---|---|---|---|
| Cache-aside | App (on miss) | App (directly) | Eventual; TTL-controlled | Normal | Miss storms |
| Read-through | Cache layer (on miss) | App (directly) | Eventual; TTL-controlled | Normal | Miss storms |
| Write-through | Cache layer (on miss) | Cache layer (sync) | High; refreshed on write | Double | Write latency |
| Write-behind | Cache layer (on miss) | Cache layer (async) | High in cache; DB lags | Reduced | Data loss on crash |

For the URL shortener — each short code written once, then read potentially millions of times — cache-aside is the natural fit. Writes are rare, so write-through overhead buys nothing, and because mappings are immutable, a cached value is never wrong.

---

### What to cache and what not to cache

Three questions drive the decision:

**Is this key read frequently?** Hot keys are the primary candidates. A key read once a week wastes memory and adds complexity for no benefit.

**Is the value expensive to compute or retrieve?** A slow join, a third-party network call, or an aggregation over millions of rows earns its cache slot far more than a cheap point read.

**Is the read-to-write ratio high?** A key written every five seconds and read once a minute gains nothing: invalidation or TTL churn evicts it before anyone reads it, so the hit rate stays near zero.

```mermaid
flowchart TD
    A[Candidate data] --> B{Read frequently?}
    B -- no --> X[Don't cache]
    B -- yes --> C{High read:write ratio?}
    C -- no --> X
    C -- yes --> D{Staleness tolerable<br/>for this product use?}
    D -- no --> X2[Don't cache — or display-only,<br/>very short TTL, never for write decisions]
    D -- yes --> E[Cache it — pick TTL,<br/>granularity, invalidation]
```

**All three gates must pass — frequency, read-skew, and product-level staleness tolerance — before anything earns a cache slot.**

Good candidates: the short-code → long-URL mapping (written once, read millions of times, tiny value); a social profile (changes rarely, read thousands of times a day); product catalog and category pages. Bad candidates: account balances (write-frequent and correctness-critical — staleness is unacceptable); shopping carts (write-heavy, user-specific, no hot-key skew to exploit); audit logs and event streams (never read back through the cache path); anything that changes faster than your TTL.

There is a subtler anti-pattern: caching at the wrong granularity. A full rendered HTML page is very coarse — one write to any field on that page invalidates the whole entry. Individual records are fine-grained — each write invalidates exactly one entry. Choosing the granularity is part of the design.

---

### The hardest problem: invalidation

Phil Karlton's famous quip — that there are only two hard things in computer science, cache invalidation and naming things — survives because it is true. Invalidation sits at the intersection of concurrency, consistency, and operational complexity.

**TTL (time to live)** is the simplest strategy: every entry carries an expiry, after which it is evicted or overwritten on the next read. No coordination between writer and cache is needed. The price is staleness for up to the TTL: with a sixty-second TTL, users may see data sixty seconds out of date. For a URL shortener where links rarely change, an hour is fine; for a bank balance, any TTL is too long. TTL alone is sufficient when the staleness window is acceptable to the product.

**Explicit invalidation on write** is the precise approach: every write also deletes or updates the affected cache entries. In cache-aside, the standard idiom is to *delete* on write rather than update, so the next read repopulates fresh from the database. Deleting avoids a race: if you update the cache with new value V while another thread that read V−1 is about to write it back, you can end up with a stale entry that no TTL will rescue promptly.

> **Common misconception:** "On a write, update the cache with the new value — it's fresher than deleting." Updating opens the race above; a concurrent reader can clobber your update with the old value. Delete-on-write forces the next reader to fetch the authoritative value. Delete, don't update, unless you've specifically engineered around the race.

The challenge at scale is fan-out: the writer must know every cache key a write affects. A profile update might invalidate the profile entry, every cached search result containing it, and every cached feed item displaying it. Keeping that fan-out under control is one of the central complexity costs of caching.

**The cache stampede** (also called dog-pile effect or thundering herd) is the failure mode where a popular entry expires and dozens or hundreds of simultaneous requests all miss at once, all race to the database to recompute the value, and all write it back simultaneously. The database goes from near-zero load to massive load in an instant.

Mitigations, in order of robustness: **TTL jitter** — expire entries between, say, 3540 and 3660 seconds instead of exactly 3600, so mass expiries don't align. **Probabilistic early refresh** — a request that finds an entry near expiry refreshes it early with small probability, so the cache is renewed before it actually expires. **A lock on population** — the first miss acquires a distributed lock, repopulates, and releases; other concurrent misses wait briefly and read the fresh entry. Most complex, but eliminates the stampede for very hot keys.

---

### Eviction policies

When the cache is full, something must go. The eviction policy decides what.

**LRU (Least Recently Used)** evicts the entry touched least recently — if you haven't used it in a while, you probably won't soon. LRU fits the typical hot-key distribution: popular keys stay resident, the cold long tail gets evicted.

**LFU (Least Frequently Used)** evicts the entry with the fewest total accesses. It rewards consistently popular keys — a key read a million times but quiet for five minutes probably deserves its slot more than one read twice five minutes ago. Costs: tracking counts adds overhead, and LFU adapts slowly when traffic shifts (a formerly hot key keeps its high count and lingers).

**FIFO (First In, First Out)** evicts the oldest entry by insertion time. Simple, but ignores access patterns; rarely right for production.

**Random eviction** picks a victim at random. Surprisingly competitive with LRU in many workloads: under hot-key skew, a random victim is statistically likely to be cold. Simpler than LRU, no bookkeeping.

For a URL shortener's read cache, LRU is the sensible default: today's viral codes stay near the front of the LRU order; codes untouched for days drift back and get evicted first.

---

### The spine: staleness is the price of the ticket

Every caching decision is a purchase: you buy latency and throughput by surrendering freshness. The question is never "should I use a cache?" but "how stale can I afford to be, and is the price right for this data?"

For a URL shortener, mappings are immutable in most designs — staleness is essentially free, because the database copy never changes. A TTL of a day or a week would go unnoticed.

For an account balance, one second of staleness is dangerous: a user sees sufficient funds, clicks purchase — but another device already spent the money. The right answer is not to cache balances at all, or to cache them only for display with a very short TTL and never use the cached value for write decisions.

The fundamental principle: how stale is tolerable depends on the product, not the technology. The cache doesn't decide; the product requirements decide. Your job is to make that decision explicit so anyone reading the design can audit the tradeoff.

> **Common misconception:** "A cache makes the system faster, so adding one is always a safe improvement." A cache adds a second copy of truth that can disagree with the first. If you can't state the staleness window and the invalidation contract, you haven't added speed — you've added an unversioned consistency bug waiting for traffic.

---

## The workflow (copy this)

Use this six-step sequence every time you add a cache to a design.

**Step 1: Confirm read-heaviness and hot-key skew.**
Verify the read:write ratio makes caching worthwhile — 95% reads is an excellent candidate; 50/50 is marginal. Then look for skew: if a small fraction of keys takes a large fraction of traffic, a small cache absorbs most reads. If traffic is flat across keys, hit rate will be low and the complexity may not pay.

**Step 2: Pick the pattern from the read/write mix.**
Read-heavy, write-infrequent (URL shortener, profiles, catalog): cache-aside. Read-heavy where freshness on recently-written records matters: write-through. Write-heavy needing burst absorption: write-behind (accepting the durability risk). Read-through is a cache-aside variant that simplifies app code if your library supports it.

**Step 3: Choose what to cache.**
Make a short explicit list: "We cache X, Y, Z. We deliberately do not cache A, B, C" — with a reason for each. Hot, expensive, read-heavy data goes in. Write-heavy, consistency-critical, rarely-read data stays out.

**Step 4: Set the TTL and eviction policy.**
Long TTL (hours to days) for immutable or rarely-changing data; short TTL (seconds to minutes) for frequently-changing data — and question whether caching that is worthwhile at all. Choose LRU unless you have a specific reason otherwise. Size the cache from the hot working set: distinct hot keys × value size.

**Step 5: Define invalidation on writes.**
Write down, explicitly, what happens to the cache on each write. TTL-only: state the maximum staleness window and confirm the product tolerates it. Explicit invalidation: name every cache key deleted or updated per write type, and couple the invalidation to the database write path — not optional, not an afterthought.

**Step 6: State the staleness you accept.**
One sentence naming the trade: "We accept up to sixty seconds of staleness on URL mappings in exchange for near-zero database read load on hot links." This forces the decision into the open for future readers.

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
The tell: invalidation logic runs more often than the cache is read; hit rate near zero for the entries you thought were worth caching.
Fix: Estimate the read:write ratio per key type before caching. If writes outpace reads, don't cache it.

**Pitfall 2: Ignoring invalidation until users complain.**
The tell: users report old data — a deleted photo still showing, yesterday's price after a promotion ended. Invalidation was an afterthought or absent.
Fix: Design invalidation with the cache, not after it. Write the invalidation contract in step 5 before code. Test it: write a value, update the backing store, verify the next read returns the new value.

**Pitfall 3: No eviction policy, or a cache that grows without bound.**
The tell: cache-node memory climbs for days until the process crashes or the OS swaps and performance collapses.
Fix: Always configure a memory limit and eviction policy. In Redis, `maxmemory` and `maxmemory-policy`; in-process libraries accept a max entry count or byte size at construction. Size from the hot working set, set the limit slightly above, let LRU do the rest.

**Pitfall 4: Cache stampede on popular key expiry.**
The tell: periodic sharp bursts of DB load that correlate with the TTL of your hottest entries, then settle.
Fix: TTL jitter to spread expirations. For your single most trafficked key (viral URL, pinned tweet, featured product), consider a background refresh job that repopulates before expiry so that key is never cold.

**Pitfall 5: Treating the cache as a source of truth.**
The tell: reads have no database fallback, so a cache flush (deploy, memory pressure, maintenance) produces empty results or errors.
Fix: The cache is a best-effort read accelerator; the database is the source of truth. Every cache read needs a miss path to the database. A system that breaks when the cache is empty turns every eviction into an incident.

**Pitfall 6: Wrong granularity of caching.**
The tell: a single field update invalidates a large cached object that is expensively recomputed — or entries are so fine-grained that their count explodes and memory savings vanish.
Fix: Cache at the granularity of a natural read unit — a profile page, a product listing, a short-code mapping — not individual database fields, and not entire multi-record pages unless those pages rarely change.

---

## Terms used

- **Cache**: A small, fast storage layer holding copies of frequently accessed data so reads can be served without hitting the slower primary store.

- **Cache hit**: A read that finds its key already in the cache; no database trip needed.

- **Cache miss**: A read that does not find its key in the cache; the application falls back to the database and usually stores the result for next time.

- **Cache-aside**: A pattern in which the application checks the cache on reads, populates it on misses, and invalidates entries on writes. Also called lazy loading.

- **Read-through**: A pattern in which the cache layer itself fetches from the database on a miss; the application only ever talks to the cache.

- **Write-through**: A pattern in which every write goes through the cache layer, which synchronously writes both cache and database before acknowledging. Fresh cache, higher write latency.

- **Write-behind**: A pattern in which writes are acknowledged once the cache is updated and flushed to the database asynchronously. Lower write latency and DB load, at the risk of data loss if the cache crashes before flushing.

- **TTL (time to live)**: The duration after which a cache entry is considered stale; the next read after expiry is a miss.

- **Eviction**: Removing an entry to make room when the cache hits its memory or entry-count limit.

- **LRU (Least Recently Used)**: An eviction policy removing the least recently accessed entry; keeps hot keys resident, evicts cold ones.

- **Invalidation**: Removing or updating a cache entry when the underlying data changes, so future reads don't return stale values.

- **Staleness**: A cache entry holding a value that no longer matches the authoritative database value. Bounded by the TTL in a TTL-only scheme, or by the correctness of explicit invalidation.

- **Cache stampede**: Many simultaneous requests missing an expired popular entry at once and overwhelming the database with concurrent reads. Also called dog-pile effect or thundering herd.

- **Hot key**: A key receiving a disproportionately large share of traffic; the top few hot keys often account for the majority of reads in a skewed workload.

---

## Going deeper

**Read:**
- Study the Redis documentation on eviction policies (`maxmemory-policy` options) to understand the practical tradeoffs between LRU, LFU, and random eviction at the implementation level.
- Look up "cache invalidation patterns" in the context of distributed systems — the Facebook Memcached paper ("Scaling Memcache at Facebook") is a landmark description of how invalidation complexity grows when you have hundreds of cache servers and many database replicas.
- Read about probabilistic cache expiry (also called XFetch) as a concrete algorithmic approach to preventing stampedes without locks.

**Practice:**
- Take the URL shortener from Lesson 4. Add an explicit cache plan: write out the six-step workflow for it. Vary the assumptions — what changes if short codes are mutable (a premium feature lets users retarget their link)? Now invalidation matters and the "immutable = no invalidation needed" reasoning breaks down.
- Design a cache plan for a social network's user profile page. The profile changes a few times per week at most but is read thousands of times per day per active user. Pattern? TTL? What do you invalidate on a profile update?
- Think through a cache plan for a flash-sale e-commerce site. Prices and inventory change rapidly during a sale; product descriptions change rarely. Which fields do you cache, with what TTL? What happens if the cache serves $50 but the database already says $40 because a flash discount just activated?

**Bridge to Rung 6:**
Caching gives you enormous read throughput from a single database, but it doesn't solve what happens when that database goes down. The cache is a read accelerator; the database is still the single node accepting writes and holding authoritative state — one hardware failure or botched deployment and the write path goes dark. The answer is replication: followers that hold a copy of the data, so reads continue from a follower when the leader is down and a follower can be promoted when the leader fails. Rung 6 adds replicas, forces you to reason about replication lag (its own form of staleness, distinct from cache staleness), and places your system on the strong-to-eventual consistency spectrum. Everything you learned about staleness carries forward — a replica experiencing replication lag is, in a precise sense, a cache with an unpredictable TTL.

---

## Check yourself

1. Why does hot-key skew make caching effective even with a cache far smaller than the dataset?
2. In cache-aside, why is delete-on-write safer than update-on-write?
3. A teammate proposes caching shopping cart contents "because carts are read on every page." What two questions expose why this is a bad candidate?
4. What is a cache stampede, and what are three mitigations in order of increasing robustness?
5. Write the one-sentence staleness tradeoff for the URL shortener's cache plan.

<details><summary>Answers</summary>

1. Traffic follows roughly a power law: a small fraction of keys absorbs most reads. Caching just that hot fraction (e.g. 5% of keys taking 80% of traffic) absorbs most database reads, so the cache only needs to hold the hot working set.
2. Update-on-write races with concurrent readers: a reader holding the old value can write it back after your update, leaving a stale entry with no TTL rescue coming soon. Delete forces the next reader to fetch the authoritative value from the database.
3. "Is the read-to-write ratio high?" (carts are write-heavy, so invalidation churn kills the hit rate) and "is there hot-key skew?" (carts are per-user with no shared hot keys, so there is no skew to exploit).
4. A popular entry expires and many simultaneous requests all miss at once, racing to the database and overwhelming it. Mitigations: TTL jitter (spread expirations), probabilistic early refresh (renew before expiry), and a lock on population (only the first miss recomputes; the rest wait).
5. Something like: "We accept up to 1 hour of staleness on URL mappings in exchange for absorbing ~95% of redirect reads in cache — and since mappings are immutable, a cached value is always correct."

</details>

---

## TL;DR

- Caching buys latency and throughput by accepting staleness — always name the staleness you accepted.
- It works because of hot-key skew: a small fraction of keys takes most traffic, so a small cache absorbs most reads.
- Patterns: **cache-aside** (default; app fills on miss, deletes on write), **read-through** (cache layer fills), **write-through** (sync double-write, fresh but slower writes), **write-behind** (async flush, fast but can lose data on crash).
- Cache only what passes three gates: read frequently, high read:write ratio, staleness tolerable for the product.
- Invalidation: TTL when the staleness window is acceptable; delete-on-write (not update) for precision; jitter/early-refresh/population-lock against stampedes.
- Eviction: LRU is the sensible default; configure a memory limit or the cache grows until something breaks.
- The cache is never the source of truth — every read needs a database fallback on miss.
- URL shortener answer: cache-aside, LRU, long TTL with jitter, no invalidation needed because mappings are immutable.
