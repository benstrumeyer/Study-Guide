---
title: "Caching & Invalidation — Speed Without Lying: Concepts Ladder"
tags: [caching, invalidation, redis, cdn, performance, study-guide, concepts]
---

# Caching & Invalidation — Speed Without Lying: Concepts Ladder

Caching is the single highest-leverage performance technique in software, and also the single most reliable source of "it works on my machine but production is serving yesterday's data." This ladder treats caching as an architectural discipline rather than a bag of tricks. It climbs from the simplest possible cache — a function that remembers its own answer — up through Redis, the write strategies, HTTP cache headers, the thundering herd, the multi-tier chain, consistency under load, precise invalidation, edge topology, and finally coherence across regions that cannot talk to each other. The through-line is one trade-off, stated a dozen ways: a cache is a deliberate decision to serve a possibly-wrong copy because it is much faster than the right one. Every rung is about getting more precise about *how* wrong, *where*, and *for how long*.

---

## Rung 1 — [Beginner] Memoization & the timing instinct

**Cluster:** the one-sentence definition of a cache (a faster copy of something slower, checked first); memoization as the minimal cache; storing results in a `Map` keyed by arguments; the vocabulary of **hit**, **miss**, and **eviction**; measuring the speedup; the first glimpse of why staleness is the hard part.

A cache is a faster copy of something slower, and the whole game is *check the copy before doing the slow thing*. Memoization is the smallest possible instance: a function records what it returned for a given input and, next time that input shows up, hands back the stored answer instead of recomputing. The store is usually a `Map`; finding an entry is a **hit**, not finding one is a **miss**, and removing one to reclaim space is an **eviction**. This is not a toy — the exact same shape (fast copy, slow origin, lookup-first) scales unchanged from a sticky note on a counter to a CDN edge node holding a gigabyte of video. The instinct to build first is *timing*: prove the win is real by measuring the cold call against the warm call. The instinct to build second is suspicion: the moment the slow thing's answer can change, your stored copy can start lying, and that crack is the entire rest of the ladder.

The beginner's job is to internalize that a cache introduces a second source of truth, and two sources of truth can disagree. Memoization within a single function call is safe precisely because the inputs fully determine the output and nothing else can change it. The interesting, dangerous caches are the ones where the origin can change underneath the copy — and recognizing that distinction is the difference between "caching is easy" and "caching is one of the two hard problems."

**Handle:** A hand-written memoize wrapper around a deliberately slow function, with a timing harness that prints the cold-call duration, the warm-call duration, and the speedup factor — plus a one-line note on the exact condition under which the cached value would become wrong.

---

## Rung 2 — [Beginner] Redis in front of a database

**Cluster:** moving the cache out of process into Redis (or any external key/value store); why out-of-process beats an in-process `Map` (survives restarts, shared across instances, bounded with eviction policies); the basic read path (check cache → miss → query DB → write back with a TTL → return); the TTL as a bet; the freshness-vs-speed trade-off in one sentence.

An in-process `Map` cache dies with the process and isn't shared between server instances, so for anything beyond a single long-lived process you reach for an external store — canonically **Redis**, an in-memory key/value store. The read path is the pattern you will write a thousand times: ask Redis for the key; on a hit, return it in microseconds; on a miss, query the slow database, write the result back into Redis with a **TTL** (time-to-live), and return it. The TTL is the central act of judgment. It is a bet that says "this value won't change for the next N seconds, and I accept serving a wrong answer for up to N seconds if it does." A longer TTL buys more speed and fewer database hits at the cost of more staleness; a shorter TTL is fresher but works the origin harder. That single dial — the freshness-vs-speed trade-off — is the heartbeat of every later rung.

Redis earns its place for reasons beyond persistence: it enforces a memory bound with configurable **eviction policies** (such as least-recently-used), it can be shared by every app instance so they all benefit from one warm copy, and it offers atomic operations that later rungs lean on for locks and counters. But it also adds a network hop and a new failure mode — what happens when Redis is down? — that an in-process map never had. The trade is almost always worth it, and naming the trade out loud is the skill.

**Handle:** A working read path where the app checks Redis, falls back to a real (or simulated-slow) database on miss, writes the result back with an explicit TTL, and a short writeup naming the chosen TTL and exactly what staleness window it accepts.

---

## Rung 3 — [Novice] Cache-aside vs the write strategies

**Cluster:** cache-aside (read-through population by the app) vs read-through (the cache library fetches) vs write-through (cache + DB written together synchronously) vs write-behind/write-back (async flush to DB); the durability and correctness trade-offs of each; the cache-aside write rule (invalidate or update on write); why "write DB then update cache" can race into staleness.

A cache is only useful if it says the right thing, and the **write strategy** is how you keep it honest. **Cache-aside** is the default: the application owns the logic — read the cache, on miss read the database and populate the cache, and on a write, update the database and then *invalidate or update* the cached entry. **Read-through** moves the miss-and-populate logic into the cache layer itself so the app just asks the cache and the cache fetches from the origin when needed. On the write side, **write-through** writes to the cache and the database together, synchronously, keeping them consistent at the cost of write latency, while **write-behind** (write-back) acknowledges the write after hitting only the cache and flushes to the database asynchronously — fast, but a crash before the flush loses data. Choosing among these is choosing where you want your risk: latency, durability, or consistency.

The subtle, interview-favorite hazard lives in the cache-aside write path. The naive "update the database, then write the new value into the cache" can interleave with a concurrent read that loaded the *old* value and writes it back *after* your update — leaving the cache stale indefinitely. The robust default is to **invalidate** (delete) the entry on write rather than update it, so the next read repopulates from the source of truth. Knowing why deletion is safer than update here is the mark of someone who has actually been burned by it.

**Handle:** A small demonstration implementing cache-aside reads plus both an "update-on-write" and an "invalidate-on-write" path, with a written explanation of the race that makes invalidate-on-write the safer default and a one-paragraph comparison of write-through vs write-behind durability.

---

## Rung 4 — [Novice] Cache-Control, TTL design, and stale-while-revalidate

**Cluster:** HTTP caching headers (`Cache-Control` with `max-age`, `s-maxage`, `no-store`, `no-cache`, `private` vs `public`); browser cache vs shared/CDN cache; stale-while-revalidate (serve old instantly, refresh in background); time-based vs event-based invalidation; designing a TTL deliberately rather than guessing.

Caching on the web is governed by HTTP response headers, and `Cache-Control` is the steering wheel. `max-age` tells any cache how long a response is fresh; `s-maxage` overrides that specifically for *shared* caches like a CDN; `private` restricts a response to a single user's browser; `public` permits shared caching; `no-cache` means "you may store it but must revalidate before use"; and `no-store` means "do not keep this at all." Layered on top is **stale-while-revalidate**, which lets a cache serve a slightly-expired copy *instantly* while it fetches a fresh one in the background — so the user never pays the revalidation latency and the next user gets the updated copy. This is the web's elegant answer to the freshness-vs-speed trade-off: it decouples "the user waits" from "the data refreshes."

Underneath the headers is a strategic choice about *how* an entry leaves the cache. **Time-based invalidation** lets the TTL expire on its own — simple, but it means you knowingly serve stale data until the clock runs out. **Event-based invalidation** evicts the entry the instant a write happens, so the cache is wrong for milliseconds instead of minutes — more correct, but it requires wiring your writes to your cache. Mature TTL design treats the number as a deliberate decision per data class: near-zero for volatile, user-visible state; long (or effectively infinite, via content-hashed filenames) for immutable assets. The anti-pattern is one global magic TTL applied to everything.

**Handle:** A response (or simulated response) annotated with a deliberately chosen `Cache-Control` policy and a stale-while-revalidate window, plus a short table mapping three different data classes to their TTL and to whether they use time-based or event-based invalidation, with the reasoning for each.

---

## Rung 5 — [Intermediate] Stampede, thundering herd, and request coalescing

**Cluster:** what happens when a hot key expires under concurrency (every request misses at once and stampedes the origin — the thundering herd); request coalescing / single-flight (one request does the work, the rest await the same in-flight result); complementary mitigations (early/probabilistic recomputation, jittered TTLs, recompute locks); coalescing as an availability feature.

A cache hides the origin's cost only as long as it has the answer. The instant a *hot* key expires while many requests are in flight, every one of those requests misses simultaneously and races to repopulate it — and they all hammer the origin at once. This is the **cache stampede**, or **thundering herd**: the very moment your cache fails to protect you is the moment of peak load, which is exactly when the origin can least afford it. The primary fix is **request coalescing** (also called single-flight): the first request to miss begins the expensive recomputation while every other concurrent request for the same key *waits on that same in-flight result* and shares it, collapsing N origin calls into one. This is not merely a performance optimization — it is an availability safeguard, because an uncoalesced stampede can take the origin down entirely.

Coalescing pairs with several complementary defenses. **Jittered TTLs** add a small random offset to each entry's expiry so that a batch of keys populated together don't all expire on the same tick and stampede in unison. **Early or probabilistic recomputation** refreshes a hot value slightly *before* it expires, so the cache is never actually empty during high load. A short **recompute lock** or "being-rebuilt" marker lets one worker claim the rebuild while others serve the slightly-stale value or wait briefly. Picking among these is a function of how hot the key is, how expensive the origin call is, and whether serving briefly-stale data is acceptable.

**Handle:** A concurrency test that fires many simultaneous requests at a freshly-expired key against a counting origin, demonstrating the stampede (origin called N times) and then the coalesced version (origin called once), with a note on which complementary mitigation you'd add for a genuinely hot key.

---

## Rung 6 — [Intermediate] The multi-tier cache chain

**Cluster:** the full chain (browser cache → CDN/edge → application cache/Redis → database buffer/query cache); each tier's scope, latency, and authority; how a miss cascades outward toward the origin; pushing the hit as far forward as correctness allows; what must never be cached in a shared tier (per-user secrets, auth tokens, session-specific data in a `public` cache).

No real system has *a* cache; it has a *chain* of them, and a request passes through the chain in order, served by the first tier that has a fresh answer. Closest to the user is the **browser cache** (zero network, owned by one user). Next is the **CDN or edge cache** (shared across many users in a region). Then the **application cache** — typically Redis — shared across your server instances. Finally the database's own **buffer pool / query cache** sits in front of disk. Each tier has a different scope (one user vs one region vs the whole fleet), a different latency (nanoseconds to milliseconds to a network round-trip), and a different authority. A miss at any tier cascades *outward* toward the origin, getting more expensive at each hop. The architect's job is to push the hit as far forward — as close to the user — as correctness permits, because every tier skipped is latency and origin load avoided.

This is also where the discipline acquires a hard safety rule: **what must never be cached in a shared tier.** A response containing a user's personal data, an auth token, or session-specific content must be marked `private` (or simply never cached in CDN/Redis) — because a shared cache keyed only by URL will happily serve one user's data to the next user who requests the same path. The most dangerous caching bugs are not stale data; they are *cross-user data leaks* from caching a personalized response in a shared layer. Knowing which tier may hold which class of response is the safety half of multi-tier design.

**Handle:** A diagram of a real request's path through all four tiers annotated with each tier's scope, latency, and TTL, plus an explicit list of which response classes are allowed at each tier — and at least one response correctly marked "shared-cacheable" and one correctly marked "private, never shared-cached."

---

## Rung 7 — [Advanced] Read-your-writes and consistency under caching

**Cluster:** how a cache in front of a read replica breaks read-your-writes consistency (user saves, then reads stale); the strong vs eventual consistency spectrum; fixes — route post-write reads to the primary or bypass the cache for a window, or invalidate/write-through synchronously so the user's own next read is correct; the user-perceived bug even when the system is "working as designed."

The most insidious caching bug is the one where everything is technically working. A user saves a change, then immediately reloads — and sees the *old* value. Their write went to the primary; their read landed on a not-yet-synced replica or hit a cache entry that hadn't been invalidated yet. This is a **read-your-writes** violation: a user cannot see their own mutation. It feels like data loss to the user even though the write is safely persisted and the replica will catch up in a moment. This sits on the **consistency spectrum** between strong consistency (every read reflects the latest write, always) and eventual consistency (reads converge to the latest write, eventually) — and a cache layered in front of an eventually-consistent replica widens the stale window further.

There are two principled fixes, and an advanced engineer can implement both. The first is **session pinning**: for a short window after a user writes, route *that user's* reads to the primary (or bypass the cache entirely) so they always see their own change, while everyone else still enjoys the cheap cached/replica reads. The second is **synchronous invalidation or write-through**: the write path itself evicts or updates the relevant cache entries before acknowledging, so the user's very next read repopulates from fresh data. The trade-off is scope and cost — pinning protects one user cheaply; synchronous invalidation protects everyone but couples the write path to cache topology. Choosing correctly requires knowing *whose* consistency you owe and *for how long*.

**Handle:** A reproduction of a read-your-writes violation (a cache or replica serving the pre-write value to the writer) followed by a working fix using either post-write primary routing or synchronous invalidation, with a written placement of the scenario on the strong-vs-eventual spectrum.

---

## Rung 8 — [Advanced] Cold-start safety and tag-based invalidation

**Cluster:** filling safely when every key is cold (coalescing + negative caching + optional warm-up/pre-fill); negative caching (remember that a thing doesn't exist so misses don't stampede); tag-based invalidation (associate entries with tags like `user:42` so one write evicts all dependents precisely); the indexing cost of tags vs blunt prefix/wildcard purges; separate negative-cache TTLs.

Two production problems define this rung. The first is **cold-start**: when a cache is freshly empty — after a deploy, a flush, or a Redis restart — *every* key misses at once and the whole fleet stampedes the origin simultaneously. The defenses combine coalescing (so concurrent misses on the same key collapse to one origin call), **negative caching** (remembering that a requested thing *does not exist*, so repeated lookups for missing data don't each make a pointless, expensive origin trip), and optional **warm-up / pre-fill** that populates known-hot keys before traffic arrives. Negative caching deserves its own thought: missing-data lookups are a classic stampede vector — without a "this doesn't exist" note, every request for a nonexistent key is a guaranteed miss straight through to the origin. Its TTL is usually set *separately* and shorter than positive entries, because the absent thing might appear.

The second problem is **precise invalidation**. The blunt tools — delete one known key, or wildcard-purge a prefix — are either too narrow (you miss dependent entries) or too broad (you flush far more than changed). **Tag-based invalidation** solves this by associating each cache entry with one or more tags (`user:42`, `product:99`, `org:7`) at write time; then a single write that affects user 42 can evict *every* entry tagged `user:42` in one operation, no matter how the keys were named. The cost is the secondary index that maps tags to keys, which you must maintain and which consumes memory — a real trade-off against the simplicity of prefix purges. Knowing when the precision is worth the indexing overhead is the judgment this rung builds.

**Handle:** A cache that demonstrates cold-start safety (coalesced cold fills plus negative caching of a known-missing key with its own short TTL) and tag-based invalidation (entries tagged at write, then a single tagged write evicting all dependents), with a note on the tag-index memory cost versus a wildcard purge.

---

## Rung 9 — [Expert] Edge-cache topology and cross-layer purge

**Cluster:** designing a multi-layer edge topology (edge nodes → shared origin shield → origin) and which layer owns which response class; per-layer TTLs; selective invalidation across the chain (edge-only purge leaving the shield warm vs full purge to origin) and its cost/latency consequences; cache-key design at the edge (what fragments the key, what to normalize); serving personalized vs shared content from one topology without cross-user leaks.

At the edge, caching stops being one box and becomes a *topology* you design. A mature CDN architecture has at least three layers: many **edge nodes** close to users (fast, local, frequently restocked, but each holds only its own region's hot set), a smaller shared **origin shield** tier that back-stops many edge nodes (so an edge miss is often served by the shield without ever touching the origin), and the **origin** itself (authoritative, expensive, slow to reach). The expert decides which class of response each layer owns, what TTL each layer carries, and — critically — how a purge propagates. An **edge-only purge** flushes the carts while leaving the shield warm, so the next miss refills quickly from the shield; a **full purge** evacuates the entire chain down to the origin, guaranteeing freshness but forcing every subsequent request to pay the full origin cost until the chain rewarms. The latency and load consequences of that choice are exactly the kind of trade-off principal engineers are paid to make.

Two harder concerns ride along. First, **cache-key design**: anything you fold into the key (a header, a cookie, an unnormalized query string) multiplies the number of distinct entries and can shatter hit rate, so you normalize aggressively (canonical ordering, lowercasing, dropping irrelevant params) and include only what genuinely distinguishes the response. Second, **personalization without leakage**: serving both shared and per-user content from the same topology requires that personalized responses either carry a key component that isolates them per user or are kept out of the shared layers entirely — because a shared edge keyed only by URL is one misconfiguration away from serving one subscriber's content to another. Designing the key and the layer-ownership rules so the topology is fast *and* incapable of leaking is the expert deliverable.

**Handle:** An edge-topology design document for a real or hypothetical service: a layered diagram (edge → shield → origin) with each layer's owned response classes and TTLs, a defined cache-key (with normalization rules and a note on what's deliberately excluded), and a written purge playbook distinguishing edge-only from full-chain invalidation with their cost implications.

---

## Rung 10 — [Master] Multi-region coherence and the limits of caching

**Cluster:** caches across regions that can't coordinate on every read; coherence strategies — Last-Write-Wins (versioned, simple, can silently drop a concurrent write) vs a CRDT (e.g., a G-Counter) that always converges without conflict vs invalidation-via-replication-gossip; CAP-shaped trade-offs and the divergence window during replication lag; deciding when a value must not be cached across regions at all; holding the whole discipline as one model.

At the largest scale, your cache lives in multiple regions that *cannot* talk to each other on every read — the round trip would erase the latency win that justified caching in the first place. So the regions diverge: each serves and accepts writes locally, and a background **replication gossip** process reconciles them periodically. The master's job is to choose a **coherence strategy** with full awareness of its failure mode. **Last-Write-Wins (LWW)** attaches a version or timestamp to each value and keeps the highest — simple and fast, but two concurrent writes at the same version, made before gossip reconciles them, mean one write is silently dropped. A **conflict-free replicated data type (CRDT)** such as a **G-Counter** sidesteps conflict entirely by giving each region its own slot and defining the value as a merge (e.g., the sum) of all slots — there is no shared cell to race over, so the replicas always converge without manual conflict resolution, at the cost of a more complex data model. A third path is invalidation-by-gossip: regions broadcast "evict key K" events and accept a divergence window equal to the gossip lag.

These are CAP-shaped trade-offs: during the replication-lag window you are choosing between availability (serve the local, possibly-divergent value) and consistency (block or route to a primary region). And the master's most important skill is knowing the boundary of the discipline: some values — a bank balance, a final inventory count, anything where a silently-dropped or divergent write is unacceptable — simply *should not be cached across regions at all*, and belong to a strongly-consistent store instead. At this rung the entire ladder collapses into one model: naming, invalidation, write strategy, freshness headers, stampede control, layering, consistency, edge topology, and cross-region coherence are all the same trade-off seen from different distances — a deliberate decision to be a precisely-bounded amount of wrong in exchange for being a great deal faster. Mastery is choosing exactly how wrong, where, for whom, and for how long — and being able to teach that choice in plain language.

**Handle:** A two-region coherence demonstration implementing both Last-Write-Wins (showing a conflict where one write is dropped) and a CRDT G-Counter (showing convergence with no conflict), plus a written decision rule naming at least one value class that should never be cross-region cached and why, framed in CAP terms.
