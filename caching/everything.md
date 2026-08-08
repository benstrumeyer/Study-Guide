Caching. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/high-level-lesson.md)
5. [Memoize Timing](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/lessons/L01-memoize-timing.md)
6. [Memoize Timing](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/labs/L01-memoize-timing.md)
7. [Redis Db Cache](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/lessons/L02-redis-db-cache.md)
8. [Redis Db Cache](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/labs/L02-redis-db-cache.md)
9. [Cache Aside Strategies](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/lessons/L03-cache-aside-strategies.md)
10. [Cache Aside Strategies](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/labs/L03-cache-aside-strategies.md)
11. [Cache Control Swr](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/lessons/L04-cache-control-swr.md)
12. [Cache Control Swr](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/labs/L04-cache-control-swr.md)
13. [Stampede Coalescing](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/lessons/L05-stampede-coalescing.md)
14. [Stampede Coalescing](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/labs/L05-stampede-coalescing.md)
15. [Multi Tier Trace](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/lessons/L06-multi-tier-trace.md)
16. [Multi Tier Trace](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/labs/L06-multi-tier-trace.md)
17. [Read Your Writes](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/lessons/L07-read-your-writes.md)
18. [Read Your Writes](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/labs/L07-read-your-writes.md)
19. [Cold Start Tag Purge](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/lessons/L08-cold-start-tag-purge.md)
20. [Cold Start Tag Purge](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/labs/L08-cold-start-tag-purge.md)
21. [Edge Cache Topology](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/lessons/L09-edge-cache-topology.md)
22. [Edge Cache Topology](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/labs/L09-edge-cache-topology.md)
23. [Multi Region Coherence](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/lessons/L10-multi-region-coherence.md)
24. [Multi Region Coherence](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/labs/L10-multi-region-coherence.md)
25. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/debug.md)
26. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/tools.md)
27. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/caching/dictionary.md)


Part 1. Index.

Caching & Invalidation, Speed Without Lying.
A cache is a deliberate decision to be a precisely bounded amount of wrong in exchange for being a great deal faster, mastery is choosing exactly how wrong, where, for whom, and for how long.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: memoize & timing
L02: redis cache for db queries
L03: cache aside & write strategies
L04: cache control & stale while revalidate
L05: cache stampede & coalescing
L06: multi tier caching
L07: read your writes consistency
L08: cold start safety & tag based invalidation
L09: edge cache topology
L10: multi region cache coherence


Part 2. Rubric.

Caching & Invalidation, Speed Without Lying: Self Assessment Rubric.

Caching is the discipline where the easy 80% (a Map, a TTL, a Redis GET) and the hard 20% (invalidation, stampedes, coherence across regions) live in completely different worlds. Phil Karlton's old line, "there are only two hard things in computer science: cache invalidation and naming things", is a rubric in itself. Rate yourself on where your consistent, reliable understanding stops, not where you've read a blog post once. The honest cut off is usually one rung below where it feels comfortable: most engineers can add a cache long before they can reason about what it will serve wrong, when, and to whom.
Factual note: This guide stays qualitative about anything that drifts, Redis command behavior, CDN provider limits, exact pricing, header semantics. Verify specifics against current vendor docs (Redis, your CDN, the HTTP caching RFCs) before you ship.


Part 3. Concepts.

Caching & Invalidation, Speed Without Lying: Concepts Ladder.

Caching is the single highest leverage performance technique in software, and also the single most reliable source of "it works on my machine but production is serving yesterday's data." This ladder treats caching as an architectural discipline rather than a bag of tricks. It climbs from the simplest possible cache, a function that remembers its own answer, up through Redis, the write strategies, HTTP cache headers, the thundering herd, the multi tier chain, consistency under load, precise invalidation, edge topology, and finally coherence across regions that cannot talk to each other. The through line is one trade off, stated a dozen ways: a cache is a deliberate decision to serve a possibly wrong copy because it is much faster than the right one. Every rung is about getting more precise about how wrong, where, and for how long.

Rung 1, Beginner Memoization & the timing instinct.

Cluster: the one sentence definition of a cache (a faster copy of something slower, checked first); memoization as the minimal cache; storing results in a Map keyed by arguments; the vocabulary of hit, miss, and eviction; measuring the speedup; the first glimpse of why staleness is the hard part.

A cache is a faster copy of something slower, and the whole game is check the copy before doing the slow thing. Memoization is the smallest possible instance: a function records what it returned for a given input and, next time that input shows up, hands back the stored answer instead of recomputing. The store is usually a Map; finding an entry is a hit, not finding one is a miss, and removing one to reclaim space is an eviction. This is not a toy, the exact same shape (fast copy, slow origin, lookup first) scales unchanged from a sticky note on a counter to a CDN edge node holding a gigabyte of video. The instinct to build first is timing: prove the win is real by measuring the cold call against the warm call. The instinct to build second is suspicion: the moment the slow thing's answer can change, your stored copy can start lying, and that crack is the entire rest of the ladder.

The beginner's job is to internalize that a cache introduces a second source of truth, and two sources of truth can disagree. Memoization within a single function call is safe precisely because the inputs fully determine the output and nothing else can change it. The interesting, dangerous caches are the ones where the origin can change underneath the copy, and recognizing that distinction is the difference between "caching is easy" and "caching is one of the two hard problems."

Handle: A hand written memoize wrapper around a deliberately slow function, with a timing harness that prints the cold call duration, the warm call duration, and the speedup factor, plus a one line note on the exact condition under which the cached value would become wrong.

Rung 2, Beginner Redis in front of a database.

Cluster: moving the cache out of process into Redis (or any external key/value store); why out of process beats an in process Map (survives restarts, shared across instances, bounded with eviction policies); the basic read path (check cache becomes miss becomes query DB becomes write back with a TTL becomes return); the TTL as a bet; the freshness vs speed trade off in one sentence.

An in process Map cache dies with the process and isn't shared between server instances, so for anything beyond a single long lived process you reach for an external store, canonically Redis, an in memory key/value store. The read path is the pattern you will write a thousand times: ask Redis for the key; on a hit, return it in microseconds; on a miss, query the slow database, write the result back into Redis with a TTL (time to live), and return it. The TTL is the central act of judgment. It is a bet that says "this value won't change for the next N seconds, and I accept serving a wrong answer for up to N seconds if it does." A longer TTL buys more speed and fewer database hits at the cost of more staleness; a shorter TTL is fresher but works the origin harder. That single dial, the freshness vs speed trade off, is the heartbeat of every later rung.

Redis earns its place for reasons beyond persistence: it enforces a memory bound with configurable eviction policies (such as least recently used), it can be shared by every app instance so they all benefit from one warm copy, and it offers atomic operations that later rungs lean on for locks and counters. But it also adds a network hop and a new failure mode, what happens when Redis is down?, that an in process map never had. The trade is almost always worth it, and naming the trade out loud is the skill.

Handle: A working read path where the app checks Redis, falls back to a real (or simulated slow) database on miss, writes the result back with an explicit TTL, and a short writeup naming the chosen TTL and exactly what staleness window it accepts.

Rung 3, Novice Cache aside vs the write strategies.

Cluster: cache aside (read through population by the app) vs read through (the cache library fetches) vs write through (cache + DB written together synchronously) vs write behind/write back (async flush to DB); the durability and correctness trade offs of each; the cache aside write rule (invalidate or update on write); why "write DB then update cache" can race into staleness.

A cache is only useful if it says the right thing, and the write strategy is how you keep it honest. Cache aside is the default: the application owns the logic, read the cache, on miss read the database and populate the cache, and on a write, update the database and then invalidate or update the cached entry. Read through moves the miss and populate logic into the cache layer itself so the app just asks the cache and the cache fetches from the origin when needed. On the write side, write through writes to the cache and the database together, synchronously, keeping them consistent at the cost of write latency, while write behind (write back) acknowledges the write after hitting only the cache and flushes to the database asynchronously, fast, but a crash before the flush loses data. Choosing among these is choosing where you want your risk: latency, durability, or consistency.

The subtle, interview favorite hazard lives in the cache aside write path. The naive "update the database, then write the new value into the cache" can interleave with a concurrent read that loaded the old value and writes it back after your update, leaving the cache stale indefinitely. The robust default is to invalidate (delete) the entry on write rather than update it, so the next read repopulates from the source of truth. Knowing why deletion is safer than update here is the mark of someone who has actually been burned by it.

Handle: A small demonstration implementing cache aside reads plus both an "update on write" and an "invalidate on write" path, with a written explanation of the race that makes invalidate on write the safer default and a one paragraph comparison of write through vs write behind durability.

Rung 4, Novice Cache Control, TTL design, and stale while revalidate.

Cluster: HTTP caching headers ( with, private vs public); browser cache vs shared/CDN cache; stale while revalidate (serve old instantly, refresh in background); time based vs event based invalidation; designing a TTL deliberately rather than guessing.

Caching on the web is governed by HTTP response headers, and is the steering wheel. tells any cache how long a response is fresh; overrides that specifically for shared caches like a CDN; private restricts a response to a single user's browser; public permits shared caching; means "you may store it but must revalidate before use"; and means "do not keep this at all." Layered on top is stale while revalidate, which lets a cache serve a slightly expired copy instantly while it fetches a fresh one in the background, so the user never pays the revalidation latency and the next user gets the updated copy. This is the web's elegant answer to the freshness vs speed trade off: it decouples "the user waits" from "the data refreshes."

Underneath the headers is a strategic choice about how an entry leaves the cache. Time based invalidation lets the TTL expire on its own, simple, but it means you knowingly serve stale data until the clock runs out. Event based invalidation evicts the entry the instant a write happens, so the cache is wrong for milliseconds instead of minutes, more correct, but it requires wiring your writes to your cache. Mature TTL design treats the number as a deliberate decision per data class: near zero for volatile, user visible state; long (or effectively infinite, via content hashed filenames) for immutable assets. The anti pattern is one global magic TTL applied to everything.

Handle: A response (or simulated response) annotated with a deliberately chosen policy and a stale while revalidate window, plus a short table mapping three different data classes to their TTL and to whether they use time based or event based invalidation, with the reasoning for each.

Rung 5, Intermediate Stampede, thundering herd, and request coalescing.

Cluster: what happens when a hot key expires under concurrency (every request misses at once and stampedes the origin, the thundering herd); request coalescing / single flight (one request does the work, the rest await the same in flight result); complementary mitigations (early/probabilistic recomputation, jittered TTLs, recompute locks); coalescing as an availability feature.

A cache hides the origin's cost only as long as it has the answer. The instant a hot key expires while many requests are in flight, every one of those requests misses simultaneously and races to repopulate it, and they all hammer the origin at once. This is the cache stampede, or thundering herd: the very moment your cache fails to protect you is the moment of peak load, which is exactly when the origin can least afford it. The primary fix is request coalescing (also called single flight): the first request to miss begins the expensive recomputation while every other concurrent request for the same key waits on that same in flight result and shares it, collapsing N origin calls into one. This is not merely a performance optimization, it is an availability safeguard, because an uncoalesced stampede can take the origin down entirely.

Coalescing pairs with several complementary defenses. Jittered TTLs add a small random offset to each entry's expiry so that a batch of keys populated together don't all expire on the same tick and stampede in unison. Early or probabilistic recomputation refreshes a hot value slightly before it expires, so the cache is never actually empty during high load. A short recompute lock or "being rebuilt" marker lets one worker claim the rebuild while others serve the slightly stale value or wait briefly. Picking among these is a function of how hot the key is, how expensive the origin call is, and whether serving briefly stale data is acceptable.

Handle: A concurrency test that fires many simultaneous requests at a freshly expired key against a counting origin, demonstrating the stampede (origin called N times) and then the coalesced version (origin called once), with a note on which complementary mitigation you'd add for a genuinely hot key.

Rung 6, Intermediate The multi tier cache chain.

Cluster: the full chain (browser cache becomes CDN/edge becomes application cache/Redis becomes database buffer/query cache); each tier's scope, latency, and authority; how a miss cascades outward toward the origin; pushing the hit as far forward as correctness allows; what must never be cached in a shared tier (per user secrets, auth tokens, session specific data in a public cache).

No real system has a cache; it has a chain of them, and a request passes through the chain in order, served by the first tier that has a fresh answer. Closest to the user is the browser cache (zero network, owned by one user). Next is the CDN or edge cache (shared across many users in a region). Then the application cache, typically Redis, shared across your server instances. Finally the database's own buffer pool / query cache sits in front of disk. Each tier has a different scope (one user vs one region vs the whole fleet), a different latency (nanoseconds to milliseconds to a network round trip), and a different authority. A miss at any tier cascades outward toward the origin, getting more expensive at each hop. The architect's job is to push the hit as far forward, as close to the user, as correctness permits, because every tier skipped is latency and origin load avoided.

This is also where the discipline acquires a hard safety rule: what must never be cached in a shared tier. A response containing a user's personal data, an auth token, or session specific content must be marked private (or simply never cached in CDN/Redis), because a shared cache keyed only by URL will happily serve one user's data to the next user who requests the same path. The most dangerous caching bugs are not stale data; they are cross user data leaks from caching a personalized response in a shared layer. Knowing which tier may hold which class of response is the safety half of multi tier design.

Handle: A diagram of a real request's path through all four tiers annotated with each tier's scope, latency, and TTL, plus an explicit list of which response classes are allowed at each tier, and at least one response correctly marked "shared cacheable" and one correctly marked "private, never shared cached."

Rung 7, Advanced Read your writes and consistency under caching.

Cluster: how a cache in front of a read replica breaks read your writes consistency (user saves, then reads stale); the strong vs eventual consistency spectrum; fixes, route post write reads to the primary or bypass the cache for a window, or invalidate/write through synchronously so the user's own next read is correct; the user perceived bug even when the system is "working as designed."

The most insidious caching bug is the one where everything is technically working. A user saves a change, then immediately reloads, and sees the old value. Their write went to the primary; their read landed on a not yet synced replica or hit a cache entry that hadn't been invalidated yet. This is a read your writes violation: a user cannot see their own mutation. It feels like data loss to the user even though the write is safely persisted and the replica will catch up in a moment. This sits on the consistency spectrum between strong consistency (every read reflects the latest write, always) and eventual consistency (reads converge to the latest write, eventually), and a cache layered in front of an eventually consistent replica widens the stale window further.

There are two principled fixes, and an advanced engineer can implement both. The first is session pinning: for a short window after a user writes, route that user's reads to the primary (or bypass the cache entirely) so they always see their own change, while everyone else still enjoys the cheap cached/replica reads. The second is synchronous invalidation or write through: the write path itself evicts or updates the relevant cache entries before acknowledging, so the user's very next read repopulates from fresh data. The trade off is scope and cost, pinning protects one user cheaply; synchronous invalidation protects everyone but couples the write path to cache topology. Choosing correctly requires knowing whose consistency you owe and for how long.

Handle: A reproduction of a read your writes violation (a cache or replica serving the pre write value to the writer) followed by a working fix using either post write primary routing or synchronous invalidation, with a written placement of the scenario on the strong vs eventual spectrum.

Rung 8, Advanced Cold start safety and tag based invalidation.

Cluster: filling safely when every key is cold (coalescing + negative caching + optional warm up/pre fill); negative caching (remember that a thing doesn't exist so misses don't stampede); tag based invalidation (associate entries with tags like so one write evicts all dependents precisely); the indexing cost of tags vs blunt prefix/wildcard purges; separate negative cache TTLs.

Two production problems define this rung. The first is cold start: when a cache is freshly empty, after a deploy, a flush, or a Redis restart, every key misses at once and the whole fleet stampedes the origin simultaneously. The defenses combine coalescing (so concurrent misses on the same key collapse to one origin call), negative caching (remembering that a requested thing does not exist, so repeated lookups for missing data don't each make a pointless, expensive origin trip), and optional warm up / pre fill that populates known hot keys before traffic arrives. Negative caching deserves its own thought: missing data lookups are a classic stampede vector, without a "this doesn't exist" note, every request for a nonexistent key is a guaranteed miss straight through to the origin. Its TTL is usually set separately and shorter than positive entries, because the absent thing might appear.

The second problem is precise invalidation. The blunt tools, delete one known key, or wildcard purge a prefix, are either too narrow (you miss dependent entries) or too broad (you flush far more than changed). Tag based invalidation solves this by associating each cache entry with one or more tags (, ) at write time; then a single write that affects user 42 can evict every entry tagged in one operation, no matter how the keys were named. The cost is the secondary index that maps tags to keys, which you must maintain and which consumes memory, a real trade off against the simplicity of prefix purges. Knowing when the precision is worth the indexing overhead is the judgment this rung builds.

Handle: A cache that demonstrates cold start safety (coalesced cold fills plus negative caching of a known missing key with its own short TTL) and tag based invalidation (entries tagged at write, then a single tagged write evicting all dependents), with a note on the tag index memory cost versus a wildcard purge.

Rung 9, Expert Edge cache topology and cross layer purge.

Cluster: designing a multi layer edge topology (edge nodes becomes shared origin shield becomes origin) and which layer owns which response class; per layer TTLs; selective invalidation across the chain (edge only purge leaving the shield warm vs full purge to origin) and its cost/latency consequences; cache key design at the edge (what fragments the key, what to normalize); serving personalized vs shared content from one topology without cross user leaks.

At the edge, caching stops being one box and becomes a topology you design. A mature CDN architecture has at least three layers: many edge nodes close to users (fast, local, frequently restocked, but each holds only its own region's hot set), a smaller shared origin shield tier that back stops many edge nodes (so an edge miss is often served by the shield without ever touching the origin), and the origin itself (authoritative, expensive, slow to reach). The expert decides which class of response each layer owns, what TTL each layer carries, and, critically, how a purge propagates. An edge only purge flushes the carts while leaving the shield warm, so the next miss refills quickly from the shield; a full purge evacuates the entire chain down to the origin, guaranteeing freshness but forcing every subsequent request to pay the full origin cost until the chain rewarms. The latency and load consequences of that choice are exactly the kind of trade off principal engineers are paid to make.

Two harder concerns ride along. First, cache key design: anything you fold into the key (a header, a cookie, an unnormalized query string) multiplies the number of distinct entries and can shatter hit rate, so you normalize aggressively (canonical ordering, lowercasing, dropping irrelevant params) and include only what genuinely distinguishes the response. Second, personalization without leakage: serving both shared and per user content from the same topology requires that personalized responses either carry a key component that isolates them per user or are kept out of the shared layers entirely, because a shared edge keyed only by URL is one misconfiguration away from serving one subscriber's content to another. Designing the key and the layer ownership rules so the topology is fast and incapable of leaking is the expert deliverable.

Handle: An edge topology design document for a real or hypothetical service: a layered diagram (edge becomes shield becomes origin) with each layer's owned response classes and TTLs, a defined cache key (with normalization rules and a note on what's deliberately excluded), and a written purge playbook distinguishing edge only from full chain invalidation with their cost implications.

Rung 10, Master Multi region coherence and the limits of caching.

Cluster: caches across regions that can't coordinate on every read; coherence strategies, Last Write Wins (versioned, simple, can silently drop a concurrent write) vs a CRDT (e.g., a G Counter) that always converges without conflict vs invalidation via replication gossip; CAP shaped trade offs and the divergence window during replication lag; deciding when a value must not be cached across regions at all; holding the whole discipline as one model.

At the largest scale, your cache lives in multiple regions that cannot talk to each other on every read, the round trip would erase the latency win that justified caching in the first place. So the regions diverge: each serves and accepts writes locally, and a background replication gossip process reconciles them periodically. The master's job is to choose a coherence strategy with full awareness of its failure mode. Last Write Wins (LWW) attaches a version or timestamp to each value and keeps the highest, simple and fast, but two concurrent writes at the same version, made before gossip reconciles them, mean one write is silently dropped. A conflict free replicated data type (CRDT) such as a G Counter sidesteps conflict entirely by giving each region its own slot and defining the value as a merge (e.g., the sum) of all slots, there is no shared cell to race over, so the replicas always converge without manual conflict resolution, at the cost of a more complex data model. A third path is invalidation by gossip: regions broadcast "evict key K" events and accept a divergence window equal to the gossip lag.

These are CAP shaped trade offs: during the replication lag window you are choosing between availability (serve the local, possibly divergent value) and consistency (block or route to a primary region). And the master's most important skill is knowing the boundary of the discipline: some values, a bank balance, a final inventory count, anything where a silently dropped or divergent write is unacceptable, simply should not be cached across regions at all, and belong to a strongly consistent store instead. At this rung the entire ladder collapses into one model: naming, invalidation, write strategy, freshness headers, stampede control, layering, consistency, edge topology, and cross region coherence are all the same trade off seen from different distances, a deliberate decision to be a precisely bounded amount of wrong in exchange for being a great deal faster. Mastery is choosing exactly how wrong, where, for whom, and for how long, and being able to teach that choice in plain language.

Handle: A two region coherence demonstration implementing both Last Write Wins (showing a conflict where one write is dropped) and a CRDT G Counter (showing convergence with no conflict), plus a written decision rule naming at least one value class that should never be cross region cached and why, framed in CAP terms.


Part 4. High Level Lesson.

Caching & Invalidation, Speed Without Lying.

Caching is the highest leverage performance technique in software, and also the most reliable source of "it works on my machine but production is serving yesterday's data." The whole discipline rests on one sentence, said a dozen ways at increasing scale: a cache is a deliberate decision to serve a possibly wrong copy because it's much faster than the right one. Phil Karlton's old joke, "there are only two hard things in computer science: cache invalidation and naming things", is basically the syllabus.

By the end of this lesson you'll be able to: build a memoized cache and measure its win; stand up Redis correctly in front of a database; choose among the four write strategies and know why "invalidate" beats "update"; read and write HTTP headers deliberately; prevent a cache stampede with request coalescing; reason about the full browser becomes CDN becomes Redis becomes DB tier chain; fix the "I can't see my own save" bug; keep a cache safe when it's totally empty; design tag based invalidation; architect a CDN edge topology; and reason about caches that live in different countries and can't talk to each other on every read.

How to use this lesson: it climbs ten rungs, each building on the last. Read straight through the first time. After that, treat each level as a lookup, ask me to go deeper on any concept, quiz you, or work through the "Prove it" exercise for any rung out loud.

The 10 Level Map.

Level 1, Memoization & the Timing Instinct.

Capability: Explain caching in one sentence, hand write a memoized function, and prove the speedup with real numbers.

Cluster: the one sentence definition of a cache; memoization as the minimal cache; storing results in a Map keyed by arguments; hit / miss / eviction; measuring the speedup; the first glimpse of staleness.

Teaching

A cache is a faster copy of something slower, checked first. Memoization is the smallest possible instance of this: a function remembers what it returned for a given input, and the next time that input shows up, it hands back the stored answer instead of redoing the work. The store is usually a Map. Finding an entry is a hit; not finding one is a miss; removing one to reclaim space is an eviction. The thing the cache sits in front of, the database query, the heavy computation, the API call, is the origin. A cache miss always touches the origin, computes the real answer, and (in a basic memoize) writes it back before returning.

This shape is scale invariant. A sticky note on a kitchen wall has a store, an origin (the chef's memory), a key (the question asked), a value, and a staleness condition (the recipe changes). A Map in Node has the same five parts. So does Redis in front of Postgres, and so does a CDN edge node in front of an app server. Learn this shape once at Rung 1 and you're most of the way to understanding the whole ladder, the rest is how each layer controls staleness and what breaks at scale.

Memoization is safe precisely when the function is pure: same input always yields the same output, with no dependence on the clock, randomness, global state, or I/O. can be cached forever because arithmetic can't change. is dangerous to memoize with no expiry, because the underlying database row can change out from under the cached copy, that's staleness: the condition where the cached value no longer matches what the origin would return today. Staleness isn't a bug to eliminate; it's an inherent property of every cache that fronts a mutable origin. The entire discipline of caching is choosing, deliberately, how much staleness you're willing to accept, for which data, and for how long, this is the freshness vs speed trade off, and it recurs at every rung above this one.

The professional habit to build alongside memoization is timing discipline: never assume a cache is a net win, measure it. Time the cold call (guaranteed miss, pays full origin cost) against the warm call (guaranteed hit, pays only the lookup cost) and compute a real speedup ratio. A cache with a 500x speedup but a 0.5% hit rate in production has bought you almost nothing; you have to multiply speedup by realistic hit rate to know if it was worth the complexity and staleness risk.

Common pitfalls at this level: memoizing an impure function (a call frozen forever in the cache); letting the Map grow without bound because it has no eviction policy (an eviction policy, commonly LRU, least recently used, decides what to remove when a bounded cache is full); keying by object identity instead of value equality, which silently gives you a 100% miss rate; returning a mutable reference from the cache that the caller then mutates, corrupting all future hits; and shipping a cache without ever writing down what makes it stale, so a future data bug looks like a mystery instead of an expected trade off.

Prove it: A hand written memoize wrapper around a deliberately slow function, with a timing harness that prints cold call duration, warm call duration, and speedup factor, plus a one line comment naming the exact condition under which the cached value would become wrong.

Level 2, Redis in Front of a Database.

Capability: Stand up an out of process cache and implement the canonical check becomes miss becomes fetch becomes write back read path with an explicit, justified TTL.

Cluster: moving the cache out of process into Redis; why out of process beats an in process Map (survives restarts, shared across instances, bounded with eviction policies); the basic read path; the TTL as a bet; the freshness vs speed trade off in one sentence.

Teaching

An in process Map dies the moment its process restarts, and it isn't shared across the multiple instances a real app runs behind a load balancer, instance A's warm cache does nothing for instance B's traffic. Redis is the canonical answer: an out of process, in memory key/value store that survives your app's restarts and is shared by every instance that connects to it. It earns its keep beyond persistence, too: configurable eviction policies enforce a memory bound, and atomic operations (which later rungs lean on for locks and counters) let you do things a bare dictionary can't.

The read path you'll write a thousand times: ask Redis for the key (GET); on a hit, return in microseconds; on a miss, query the slow database, write the result back into Redis with a TTL, and return it.

The TTL is not a technical detail, it's an act of judgment. Writing is a concrete claim: "I believe this data won't change for the next 60 seconds, and I accept serving a wrong answer for up to 60 seconds if it does." A longer TTL buys more speed and less origin load at the cost of more staleness; a shorter TTL is fresher but taxes the origin harder. This is the freshness vs speed trade off, restated with a number attached, and every data class deserves its own deliberate answer rather than one magic global constant. Static reference data can tolerate hours; user profile data, minutes; anything transactional (inventory, balances) probably shouldn't use a plain TTL at all.

Redis introduces a genuinely new failure mode that an in process Map never had: the network hop can fail, and Redis itself can go down. The correct default is to fail open, catch the Redis error, treat it as a miss, fall back to the database, and let the app degrade to "slower" rather than "broken." Failing closed (surfacing the error) is almost never right for a read path.

Pitfalls: forgetting the TTL entirely (the key lives forever and grows Redis's memory unboundedly); accidentally caching an error object or an empty "not found" result without a deliberate negative caching decision (covered properly at Rung 8); inconsistent serialization between the writer and reader of a key; no fallback when Redis itself errors; one global TTL applied to everything regardless of how fast the underlying data actually changes; and treating the key naming scheme as an informal convention rather than a versioned contract, renaming it silently orphans old keys and soft flushes your cache.

Prove it: A working read path where the app checks Redis, falls back to a real (or simulated slow) database on miss, writes the result back with an explicit TTL, and a short writeup naming the chosen TTL and exactly what staleness window it accepts.

Level 3, Cache Aside vs. the Write Strategies.

Capability: Name and implement the four canonical caching patterns, and explain precisely why "invalidate on write" beats "update on write."

Cluster: cache aside vs. read through vs. write through vs. write behind/write back; the durability and correctness trade offs of each; the cache aside write rule (invalidate or update on write); why "write DB then update cache" can race into staleness.

Teaching

A cache is only useful if it says the right thing, and the write strategy is how you keep it honest. In cache aside (the default, most common pattern), the application owns everything: check the cache, on miss read the DB and populate the cache, and on write, update the DB and then either update or invalidate the cached entry. Read through moves the miss and populate logic into the cache layer itself, so the app always just asks the cache. On the write side, write through writes to cache and database together, synchronously, consistent, but every write now pays two round trips. Write behind (write back) acknowledges the write after only the cache is updated and flushes to the database asynchronously, very fast writes, but a crash before the flush loses that write permanently. Choosing among these four is choosing which risk you're willing to hold: latency, durability, or consistency. There's no universally correct choice, a weekly changing product page wants cache aside with a long TTL; an account balance wants write through or careful cache aside invalidation; a tolerant real time leaderboard might accept write behind's risk for its speed.

The interview favorite hazard lives in cache aside's write path. Intuition says: after writing the DB, just overwrite the cache with the new value (update on write), why take an extra miss? The answer is a genuine race condition. Picture two overlapping operations: Thread W writes the new value to the DB. Concurrently, Thread R (which had already missed the expired cache entry) reads the old value from the DB, perhaps from a lagging replica, perhaps just because its read started before W's commit was visible. Then W writes the new value to the cache (now correct), but then R writes the old value to the cache, clobbering W's update. The cache is now stale and stays that way until the full TTL expires, which could be hours.

Invalidate on write, delete the cache entry on write instead of overwriting it, collapses this failure window from "the entire TTL" to "milliseconds until the next read." If R's stale write does sneak in after the delete, the very next read is a guaranteed miss, refetches from the database, and self corrects. Deletion is "idempotent in the right direction": there's always a next read to fix it. An update, once clobbered, has nothing left to self correct it. This is why invalidate on write is the safe default. A directly related pitfall: every delete of a database record must also delete its cache entry, forgetting this ("the delete on delete problem") leaves a deleted user's stale profile visible indefinitely.

Pitfalls: shipping update on write and getting burned by the race above; writing to the cache before confirming the database write succeeded (always write DB first, the cache is a derivative copy, never the source of truth); forgetting to invalidate on delete; write behind losing acknowledged writes on a crash with no write ahead log to recover them; assuming write through is "free" consistency when it's actually paid for in write latency; and forgetting that cache aside's lazy population means every fresh cache (after a restart) starts completely cold, a preview of Rung 8's cold start problem.

Prove it: A demonstration implementing cache aside reads plus both an update on write and an invalidate on write path, with a written explanation of the race that makes invalidate on write the safer default, and a paragraph comparing write through vs. write behind durability.

Level 4, Cache Control, TTL Design & Stale While Revalidate.

Capability: Read and write HTTP caching headers deliberately, and choose time based vs. event based invalidation per data class rather than by default.

Cluster: directives (, private vs public); browser cache vs. shared/CDN cache; stale while revalidate; time based vs. event based invalidation; designing a TTL deliberately.

Teaching

is the steering wheel for every cache in the HTTP chain, browsers and shared caches (CDNs, reverse proxies) alike, though they obey different subsets of it. tells any cache the response is fresh for N seconds. overrides specifically for shared caches, browsers ignore it, letting you set a short browser TTL and a longer CDN TTL on the same response. private tells shared caches never to store this response at all (the browser still may); public explicitly grants shared caches permission to store it. is the most misread directive in HTTP: it does not mean "don't cache", it means "store it, but revalidate with the origin before serving it again," saving bandwidth via conditional requests and a. is the real "don't cache", nothing is retained anywhere, appropriate for genuinely sensitive responses like tokens.

Stale while revalidate decouples the user's wait from the data refresh: means "serve fresh for 60 seconds; for 30 seconds after that, serve the stale copy instantly while refreshing in the background; after 90 seconds, revalidate before serving." The user who lands right at expiry absorbs the trigger for the refresh but never waits for it, the next user gets the fresh copy. This is the web's elegant, general answer to freshness vs speed: it doesn't lower staleness, it just makes the cost of staleness invisible to any single user.

Underneath the headers is a strategic fork: time based invalidation (let the TTL expire, simple, but knowingly stale for up to the full TTL window) vs. event based invalidation (evict the entry the instant a write happens, the cache is wrong for milliseconds instead of minutes, but requires wiring every write path to a purge call). Match the mechanism to the data: immutable or slowly changing content is fine with time based expiry (and truly immutable assets, JS bundles, images, can use a content hashed filename, e.g. app.a3f9c1.js, cached with of a year; "invalidation" here is just URL rotation, since the old filename is simply never asked for again). User driven content that the user expects to see immediately (their own new blog post) needs event based invalidation. The anti pattern that kills teams is one global magic TTL applied to everything, static and volatile alike.

Pitfalls: marking a personalized response public and leaking one user's data to the next (see Rung 6 for the full danger); confusing with; the global TTL anti pattern; forgetting to set so the CDN silently falls back to the (often too short) browser; declaring "event based invalidation" in a design doc but never actually wiring the purge call into the write path; and setting so long that it becomes invisible, permanent staleness rather than a brief background refresh grace window.

Prove it: A response annotated with a deliberately chosen policy and stale while revalidate window, plus a short table mapping three data classes to their TTL and to whether they use time based or event based invalidation, with reasoning for each.

Level 5, Stampede, Thundering Herd & Request Coalescing.

Capability: Explain and reproduce a cache stampede, then implement request coalescing to collapse it, and know it as an availability primitive.

Cluster: what happens when a hot key expires under concurrency; request coalescing / single flight; complementary mitigations (jittered TTLs, probabilistic early recomputation, recompute locks); coalescing as an availability feature.

Teaching

A cache only protects the origin as long as it has the answer. The instant a hot key (one receiving a disproportionate share of traffic) expires while many requests are in flight, every one of them misses simultaneously and independently concludes it must repopulate, all racing to hit the origin at once. This is a cache stampede, also called a thundering herd: the exact moment your cache fails to protect you is the moment of peak load, which is precisely when the origin can least afford it. It's a feedback loop, too, as origin latency grows under the pile up, more requests arrive before repopulation finishes, worsening the pile up further. An uncoalesced stampede on a hot key with a fragile origin can turn a TTL expiry into a multi minute outage.

The fix is request coalescing (single flight): the first request to miss registers itself as the owner of an in flight fetch; every other concurrent request for the same key checks the registry, finds the in flight fetch, and subscribes to its result instead of hitting the origin itself. N concurrent misses collapse into exactly one origin call. Because an uncoalesced stampede can take a fragile origin down entirely, coalescing belongs in the same category as circuit breakers and rate limiting, it's an availability feature, not merely a performance optimization, and should be implemented before you need it, not during an incident.

A key structural limit: the in flight registry is normally local to one process. Across a fleet of fifty independently running app servers, per process coalescing still reduces the origin's load from (requests no servers) down to (servers), a massive win, but not the theoretical minimum of one call. Getting to true fleet wide single flight requires a shared coordination mechanism (a distributed lock, pub/sub ownership claim). Whether you need that depends on fleet size and origin fragility.

Coalescing solves the problem after expiry; three complementary techniques prevent or soften it. Jittered TTLs add a small random offset to each key's expiry so a batch of keys populated together (e.g., right after a deploy) don't all expire on the same tick and stampede in unison, turning one synchronized spike into a smooth drip. Probabilistic early recomputation refreshes a hot value slightly before it expires, with a probability that increases as the remaining TTL shrinks, by the time the key would have actually expired, it's almost certainly already been quietly refreshed, so the expiry event never even happens for steady traffic keys. A recompute lock (a short lived "being rebuilt" marker key) is a simpler, less robust fallback for environments without true single flight, other requesters see the lock and wait or serve stale, but it has its own race on lock acquisition and a gap if the lock holder crashes mid rebuild. Which combination you deploy is a function of key hotness, origin cost, and tolerance for brief staleness, for a very hot key on a fragile origin, use all three plus coalescing.

Pitfalls: a global (not per key) lock turning your fix into a new single origin call at a time bottleneck; forgetting jitter and getting synchronized mass expiry after every deploy; holding an in flight result in the registry past the point the fetch completed, silently serving increasingly stale data; a recompute lock holder crashing mid fetch, leaving a gap until the lock's own TTL expires; and assuming per process coalescing alone solves it on a large fleet when the origin is still receiving one call per server.

Prove it: A concurrency test that fires many simultaneous requests at a freshly expired key against a counting origin, demonstrating the stampede (origin called N times) and then the coalesced version (origin called once), with a note on which complementary mitigation you'd add for a genuinely hot key.

Level 6, The Multi Tier Cache Chain.

Capability: Trace a request through the full browser becomes CDN becomes Redis becomes DB buffer chain, reason about each tier's scope and authority, and know exactly what must never be cached at a shared tier.

Cluster: the full chain and each tier's scope/latency/authority; how a miss cascades outward toward the origin; pushing the hit as far forward as correctness allows; what must never be cached in a shared tier.

Teaching

No real system has a cache; it has a chain. A request is served by the first tier with a fresh answer, and a miss at any tier cascades outward toward the origin, getting more expensive at each hop. Tier 1, the browser cache, is per user and zero network, it's the only tier where storing authenticated, personalized data is safe, because nothing there is ever visible to a second user. Tier 2, the CDN/edge cache, is shared across everyone hitting the same regional edge node, huge leverage for identical content, but a genuine danger for anything personal. Tier 3, the application cache (Redis), is shared fleet wide across all your app server instances, safe for per user data as long as the key includes the user ID, because different users then land on different keys. Tier 4, the database buffer pool (and optionally a query cache), is the database's own in memory cache of recently read disk pages, managed entirely by the database engine, scoped to one DB instance.

The architect's job is captured in one sentence: push the hit as far forward, as close to the user, as correctness permits, because every tier skipped is latency and origin load avoided. That "as correctness permits" qualifier is where the discipline's hardest safety rule lives: what must never be cached in a shared tier. A response containing a user's personal data, auth token, or session specific content must never enter the CDN or Redis under a key that doesn't isolate it per user, because a shared cache keyed only by URL will happily serve one user's dashboard to the next user who requests the same path. This is a cross user leak, and it's categorically worse than ordinary staleness: staleness is a correctness bug, a leak is a security and privacy incident. It can happen with every other component working exactly as designed, the database is secure, Redis is secure, the app code is correct, and a single wrong header still leaks private data.

is sometimes reached for as a fix but is not a real substitute, high cardinality cookie values just fragment the cache into near zero hit rate without reliably guaranteeing isolation. The correct fix is architectural: default to for anything touching authenticated state, and split a page into a cacheable public shell plus a separately fetched personalized fragment rather than trying to make one mixed response safe for shared caching.

A second recurring trap is treating multi tier TTLs as independent when they're really additive in the worst case: if Redis refreshes in 2 minutes but the CDN's TTL is 60 minutes, the user visible staleness window is up to 60 minutes, not 10, invalidation must cascade forward through every tier that might hold a stale copy, not just the one nearest the origin.

Pitfalls: caching a logged in response at the CDN because the header was public or missing entirely; assuming an invalidation at one tier propagates to the tiers in front of it (it doesn't, you must purge each one explicitly); forgetting the browser cache and the DB buffer pool exist at all when reasoning about "why is this still stale" or "why is this fast even without Redis"; removing Redis because the buffer pool seems to be covering for it, until load increases and it can't; and reaching for as a security boundary when it isn't one.

Prove it: A diagram of a real request's path through all four tiers annotated with each tier's scope, latency, and TTL, plus an explicit list of which response classes are allowed at each tier, with at least one response correctly marked "shared cacheable" and one correctly marked "private, never shared cached."

Level 7, Read Your Writes & Consistency Under Caching.

Capability: Reproduce and fix the "I saved it and it's gone" bug, and place any caching decision precisely on the strong vs eventual consistency spectrum.

Cluster: how a cache in front of a read replica breaks read your writes consistency; the strong vs. eventual consistency spectrum; fixes (post write primary routing, synchronous invalidation/write through); the user perceived bug even when the system is "working as designed."

Teaching

The most insidious caching bug is the one where every component is doing exactly what it was built to do. A user saves a change, immediately reloads, and sees the old value. Their write reached the primary database safely, it's not lost, but their read landed on a not yet synced replica, or on a cache entry that hasn't been invalidated yet. This is a read your writes violation: a guarantee that a client always sees its own most recent write, even if reads and writes hit different servers. It sits partway along the consistency spectrum, between strong consistency (every read reflects the latest write, for everyone, always, expensive) and eventual consistency (reads converge to the latest write eventually, no bound given, cheap and the natural home for cached, replicated data). Read your writes is a deliberately weaker, cheaper promise than strong consistency: you only owe the writer immediacy, not every other reader.

A cache layered in front of an eventually consistent replica compounds the staleness window rather than just inheriting it: the user facing staleness becomes. If replication lag is 50ms but the Redis TTL is 5 minutes, the user can see their pre write value for the full 5 minutes even though the replica itself caught up in under a tenth of a second, the cache turned a negligible lag into a real, user visible bug.

Two principled fixes exist, protecting different populations at different costs. Session pinning (post write primary routing): after a write, route that user's reads to the primary, or bypass the cache, for a short bounded window (sized to your worst case replication lag plus a safety margin), while every other user still gets cheap cached/replica reads. It's cheap because writes are rare relative to reads, but it only protects the writer, and it requires storing a short lived per user token and having your read routing layer honor it. Synchronous invalidation (or write through): as part of the write path itself, before acknowledging, evict (or update) the relevant cache entries, so anyone's next read, not just the writer's, repopulates fresh. This protects everyone, but couples the write path to the cache's key topology: the write handler must know every cache key its change affects, which becomes a fan out problem once one write touches many denormalized representations. Invalidation is simpler and safer than write through here, because deleting a key is always safe, whereas keeping the cache write and the DB write atomically in sync is its own hazard.

Which to choose is a function of who you owe the consistency to. Session pinning alone is fine for a user profile field only the writer needs to see fresh instantly. A permissions change, where a different user's behavior depends on freshness, needs synchronous invalidation regardless of who wrote it. A mature system often runs both: invalidate on write for broad freshness, and pin the writer's session as a belt and suspenders fallback for the narrow window between invalidation and repopulation.

Pitfalls: pinning a session forever "to be safe," which routes an ever growing set of users permanently to the primary and defeats the cache entirely; invalidating the wrong (differently namespaced or hashed) key so the stale entry survives untouched; assuming replica lag is always negligible, then getting burned during a failover or write burst when it spikes to seconds; fixing only the writer's view via pinning while a different user (e.g., a colleague whose permissions the writer just changed) still sees stale, security relevant data; wall clock skew between application servers silently shrinking or invalidating the pinning window; and running cache invalidation as a background job instead of synchronously in the write path, so it can be delayed or dropped under queue backlog.

Prove it: A reproduction of a read your writes violation (a cache or replica serving the pre write value to the writer), followed by a working fix using either post write primary routing or synchronous invalidation, with a written placement of the scenario on the strong vs eventual spectrum.

Level 8, Cold Start Safety & Tag Based Invalidation.

Capability: Keep a cache safe the moment it's completely empty, and invalidate precisely by logical entity rather than by guessing at key names.

Cluster: filling safely when every key is cold (coalescing + negative caching + optional warm up); negative caching; tag based invalidation; the indexing cost of tags vs. blunt prefix/wildcard purges; separate negative cache TTLs.

Teaching

Two distinct production problems define this rung. First, cold start: the moment your cache is freshly empty, after a deploy, a deliberate flush, or a first ever launch, every key misses simultaneously, and the whole fleet stampedes the origin at once, exactly the way Rung 5's hot key stampede did, except now it's every key instead of one. The defenses combine: request coalescing (so concurrent misses per key collapse to one origin call, crucially, this needs to be fleet wide, since per process coalescing alone still lets each of N servers issue one call), negative caching, and optional warm up/pre fill.

Negative caching deserves its own thought because it's a classic, easily forgotten stampede vector: a lookup for something that genuinely doesn't exist (a deleted user ID, a not yet created product) produces a cache miss every single time, with nothing to store, so every request for that absent key makes a fruitless trip to the origin forever. The fix is to explicitly cache the absence itself, a distinct sentinel value meaning "this was looked up and confirmed missing", with its own negative TTL, set separately and usually shorter than positive TTLs, because things that don't exist yet are more likely to newly appear than existing things are to change. (Negative caching stops helping if the missing keys are unbounded and unique per request, e.g., an attacker enumerating random IDs, where rate limiting is the real fix instead.)

Warm up/pre fill is the proactive complement: before opening a freshly deployed cache to real traffic, prime it with known hot keys read from a popularity log. Done carelessly (unthrottled parallel fills), the warm up script itself becomes a self inflicted stampede, throttle it to a controlled rate and accept it taking longer.

The second problem is precise invalidation. Single key delete is exact but falls apart the moment one changed entity (a user's display name) is embedded in many differently named cache entries (their profile page, their comments, a leaderboard, search results), you'd have to remember and delete every one, and you will eventually miss one. A wildcard/prefix purge (delete everything matching ) is broader and catches things you forgot, but it's blunt: it can miss entries that don't happen to share that prefix, and it over evicts entries that share the prefix but didn't actually depend on what changed.

Tag based invalidation closes this gap with a secondary index. At write time, every cache entry is annotated with one or more logical tags  representing the real world entities it depends on, regardless of how the entry itself is named. A tag index (typically a Redis Set per tag, mapping tag becomes member keys) records this. When an entity changes, you invalidate by tag: look up the tag's Set, delete every key in it, delete the Set. One call, from the perspective of the write handler, correctly evicts every dependent representation, no matter how many different kinds of pages embedded that entity.

This precision isn't free. The tag index is real, additional memory, a million cached entries at three tags average means three million tag index entries beyond the million actual values, and it needs maintenance, because naturally expired cache entries leave orphaned references in the tag Sets that must be cleaned up (lazily on purge, via a TTL on the tag Set itself, or via expiry callbacks). Tag based invalidation earns this overhead when a single entity's data is scattered across many differently named or content addressed keys; a well scoped, disciplined key naming convention often makes a plain prefix purge cheaper and sufficient instead.

Pitfalls: setting the negative TTL too long, so newly created entities appear "not found" for minutes after they actually exist; letting the tag index grow unbounded with no cleanup strategy; a write path (a background job, a bulk admin tool) that skips tagging entirely, silently leaving some representations un invalidatable; an unthrottled warm up script that stampedes the very origin it was meant to protect; treating a wildcard purge as operationally free when, over a large keyspace, it's effectively a cold start for that namespace; and relying on in process only coalescing in a multi server fleet, where the origin still receives one call per server instead of one total.

Prove it: A cache that demonstrates cold start safety (coalesced cold fills plus negative caching of a known missing key with its own short TTL) and tag based invalidation (entries tagged at write, then a single tagged write evicting all dependents), with a note on the tag index memory cost versus a wildcard purge.

Level 9, Edge Cache Topology & Cross Layer Purge.

Capability: Design a full CDN topology (edge becomes shield becomes origin), assign response ownership per layer, define a normalized cache key, and write a purge playbook.

Cluster: designing a multi layer edge topology and which layer owns which response class; per layer TTLs; selective invalidation across the chain (edge only vs. full purge) and its cost/latency consequences; cache key design (what fragments the key, what to normalize); serving personalized vs. shared content without cross user leaks.

Teaching

At the edge, caching stops being one box and becomes a topology you design deliberately. A mature CDN has three tiers. Edge nodes are numerous, geographically distributed, low latency, and each holds only its own region's hot set. The origin shield, often just one or two nodes per region, sits between edge and origin and collapses many edge nodes' misses into a much smaller stream; if 80 edge nodes miss on the same key simultaneously, the shield still lets at most one or two requests actually reach the origin, because the shield itself stays warm from aggregating misses across all its backing edges. The origin is authoritative, most expensive, and has no visibility into anything happening above it.

Ownership per layer is a real design decision, not a default to accept blindly. Fully public, long lived content (content hashed static assets) belongs at all three layers with long or effectively infinite TTLs. Semi dynamic public content (homepage HTML, public API responses) belongs at edge and shield with calibrated, shorter TTLs, edge TTL is typically shorter than shield TTL, because staleness at the edge is directly user visible while the shield, one fast hop from origin, can afford to be a bit further behind. Personalized content must either stay out of shared layers entirely, or be split into a cached public shell plus a separately fetched personal fragment stitched in at the edge, never served whole from a shared key.

Purge is a spectrum, not a single operation. An edge only purge clears edge nodes but leaves the shield warm; the next edge miss is refilled almost instantly from the shield, and origin load stays near zero. This is correct exactly when the shield's own copy is still valid, if the shield is also wrong, an edge only purge accomplishes nothing, because it just re fills the edge with the same stale content a moment later (the classic "forgetting the shield exists" diagnostic trap). A full purge clears every tier down to the origin, necessary when the change originated at the source of truth and every cached representation is now stale, but the cost is real: the shield itself goes cold, so every subsequent miss across the whole edge network pours onto the origin until the shield rewarms, which can trigger the same thundering herd dynamics from Rung 5, now at planetary scale. A staggered, region by region purge trades a longer global propagation window for a smaller origin load spike.

Cache key design decides what counts as "the same request." Everything that actually changes the response must be in the key; everything that doesn't must be normalized away. Un normalized query strings (marketing UTM parameters, differently ordered params) fragment one logical page into hundreds of cache entries and tank hit rate for no correctness benefit, normalization (sorting params alphabetically, lowercasing, stripping an explicit exclusion list of irrelevant params) fixes this. The inverse danger is high cardinality in the key: including a user ID, session token, or other near unique value drives hit rate toward zero, effectively turning the cache into an expensive pass through, and the opposite failure, stripping a parameter that does affect the response (like currency), serves one user's response to another: a correctness bug and potentially a leak.

Personalization without leakage has three legitimate patterns: keep personalized content out of shared caches entirely (simplest, but every personalized request pays origin cost); cache the public shell and inject a small personal fragment separately (best hit rate, small origin cost); or gate the cache key with an edge function that verifies authentication and decides the key or bypass at the edge (most powerful, largest security surface). The universal guardrail, at any tier: if you're unsure whether a response might contain user specific content, do not put it in a shared cache, the asymmetry of consequences is extreme, since a hit rate regression is recoverable and a cross user leak may not be.

Pitfalls: a high cardinality key component silently tanking hit rate; defaulting to full chain purges for routine content updates when edge only would do, paging the on call team after every deploy; personalized content accidentally riding on a shared cache key, surfacing intermittently and only under load; forgetting the shield is a separately addressable tier and re purging the edge repeatedly with no effect; un normalized query strings fragmenting a nearly static page into hundreds of entries; and mentally modeling the topology as two layers (edge becomes origin) during an incident when it's actually three, so a "full purge" never actually reaches the true origin.

Prove it: An edge topology design document, a layered diagram (edge becomes shield becomes origin) with each layer's owned response classes and TTLs, a defined cache key with normalization rules and a note on what's deliberately excluded, and a written purge playbook distinguishing edge only from full chain invalidation with their cost implications.

Level 10, Multi Region Coherence & the Limits of Caching.

Capability: Architect caches across regions that can't coordinate per read, choose a coherence strategy with eyes open, and know exactly which values must never be cached across regions at all.

Cluster: caches across regions that can't coordinate on every read; coherence strategies (Last Write Wins vs. a CRDT vs. invalidation via replication gossip); CAP shaped trade offs and the divergence window during replication lag; deciding when a value must not be cached across regions; holding the whole discipline as one model.

Teaching

At the largest scale, your cache lives in multiple regions, and requiring them to coordinate on every read would erase the entire latency win that justified caching in the first place, the speed of light round trip alone (Virginia to Singapore is roughly 170ms) is not a configuration problem, it's physics. So regions diverge: each serves and accepts writes locally, and a background replication gossip process (a class of protocols where writes fan out peer to peer rather than through a central broadcaster) periodically reconciles them. The master's job is choosing a coherence strategy with full awareness of its failure mode.

Last Write Wins (LWW) attaches a version or timestamp to every write and, on merge, keeps the higher one, simple, fast, works on any data type. Its failure mode is concrete and dangerous: two concurrent writes made before gossip has reconciled them, at the same or a clock skewed timestamp, mean one write is silently dropped, no error, no exception, just a quietly wrong value. For a view count or a UI preference this is harmless. For an inventory count or a bank balance, where two independent decrements both derive from the same base value, LWW keeps only one decrement and discards the other, funds or stock are created from nothing. Clock skew between regions makes this worse: a causally later write can lose to an earlier one purely because one server's clock ran fast; logical clocks (Lamport or hybrid logical clocks) reduce but don't eliminate this.

A CRDT (Conflict free Replicated Data Type) sidesteps conflict by construction rather than resolving it after the fact. The simplest example, a G Counter (grow only counter), gives each region its own private slot instead of one shared cell, region A increments only, region B only, the value is the sum of all slots, and merging is just an element wise max. Because no region ever writes another's slot, there's never a race to lose, and the merge is guaranteed to converge to the same result regardless of merge order, this is convergence without coordination. The cost is that your data model changes shape (an integer becomes a map of region becomes count) and the approach only really works for additive, grow only, or last value wins semantics, a constraint like "never go below zero" can't be expressed as a CRDT, because enforcing it requires an atomic check and write that CRDTs, by design, defer past merge time.

A third path, invalidation by gossip, broadcasts "evict key K" events rather than trying to reconcile values at all; every region that receives the event deletes the key locally, and the next read anywhere refetches from the authoritative origin. The divergence window here is bounded by gossip latency, and it's a good fit for read heavy, infrequently changing, tolerably stale data (product descriptions, feature flags), and a bad fit for high write rate data, since every write becomes a broadcast and cache hit rates collapse.

These are CAP shaped trade offs: the CAP theorem says a distributed system gets at most two of Consistency, Availability, and Partition tolerance, and since regions genuinely cannot always communicate, partition tolerance is not optional, the real, everyday choice is between serving the local, possibly divergent value (availability) or blocking / routing to a primary region (consistency), during every replication lag window. Most caching systems default to availability, because low latency local reads were the entire point.

The master's most important judgment is knowing the boundary of the discipline: some values must never be cached across regions at all, because the cost of a silently dropped or divergently served write is unacceptable and no CRDT can rescue the underlying constraint. This includes monotonically constrained aggregates (balances, inventory, rate limits, anything that must not go below zero or exceed a bound), transactionally coupled values (an order and its inventory decrement, which must succeed or fail together), and security/authorization decisions (session revocation, permission grants, where a stale "still valid" answer during the gossip window is a real vulnerability). Framed in CAP terms: these values require Consistency over Availability, must be routed to a single authoritative strongly consistent store, and the latency cost of that routing is the price of correctness, reducing the TTL does not make them safe to cache cross region, because the problem isn't duration, it's that two regions can serve the same pre write value to two concurrent writers and both incorrectly approve an operation that should have been serialized.

At this rung the whole ladder collapses into one model. Every level asked the same three questions at increasing distance: how stale can this answer be, and for how long? What mechanism closes the staleness window? And which values are too dangerous to serve stale at this distance? The distance grew from one function call (Rung 1) to two continents (Rung 10), the coordination cost grew with it, and the set of values safe to cache shrank correspondingly. Mastery is choosing exactly how wrong, where, for whom, and for how long, and being able to teach that choice in plain language.

Pitfalls: using LWW for an additive counter and silently losing concurrent increments; trusting wall clock timestamps for ordering across regions with clock skew, so a causally later write loses; assuming gossip convergence is fast without ever measuring it under real load or degraded network conditions; believing a short TTL makes a strongly consistent value (a balance) safe to cache cross region, it doesn't, because the invariant violation isn't about duration; over engineering a full CRDT for a value only one region ever actually writes to, when a single region authority would be simpler and equally correct; and using the phrase "eventually consistent" as a substitute for actually quantifying the convergence time and the partition behavior.

Prove it: A two region coherence demonstration implementing both Last Write Wins (showing a conflict where one write is dropped) and a CRDT G Counter (showing convergence with no conflict), plus a written decision rule naming at least one value class that should never be cross region cached and why, framed in CAP terms.

Glossary.
Availability: A system's ability to keep responding, even with possibly stale data, during partial failures or network partitions.
Application cache: A cache living inside the application process (or, more commonly in production, an out of process shared store like Redis), the fleet wide tier in the multi tier chain.
Browser cache: Per user, per device HTTP cache controlled by headers. Zero network cost on a hit.
Cache: A faster copy of data held closer to the consumer than its original source, to reduce the cost of repeated access.
Cache aside: The application owns all cache interaction, reads populate on miss, writes invalidate or update.
Cache coherence: The property that distributed caches agree on a key's value; usually bounded staleness rather than perfect agreement.
Cache Control: The HTTP header carrying caching directives (, private, etc.).
Cache hit / miss: Found with a valid value vs. not found (or expired); a miss falls through toward the origin.
Cache key: The identifier used to look up an entry; in HTTP, typically URL plus selected headers/params.
Cache stampede / thundering herd: Many concurrent requests missing the same expired key at once and flooding the origin.
CAP theorem: A distributed system gets at most two of Consistency, Availability, Partition tolerance; partitions are unavoidable, so the real choice is C vs. A.
CDN: A distributed network of edge servers caching content close to users.
Cold start: The state where a cache has no valid entries and every request misses simultaneously.
Consistency spectrum: Strong becomes read your writes becomes monotonic reads becomes eventual; graduated guarantees you can choose the minimum you actually need.
Content hashed filename: A filename embedding a hash of its own content, enabling effectively infinite; invalidation happens via URL rotation.
Convergence: All replicas reaching the same state given enough time and no new writes.
CRDT: A data structure whose merge is guaranteed to converge without conflict, regardless of merge order (e.g., G Counter).
Cross user leak: A shared cache serving one user's private data to a different user, a security incident, not just a staleness bug.
Database buffer pool: The DB engine's own RAM cache of disk pages.
Durability: The guarantee that an acknowledged write survives a crash. Write behind trades durability for write speed.
Edge node / edge cache: A single CDN server near users; the outermost, most numerous tier.
Edge only purge: Clearing edge nodes but leaving the shield warm, fast, cheap, correct only if the shield's copy is still valid.
Eviction / eviction policy: Removing an entry to free space; the rule (e.g., LRU) that decides which.
Event based invalidation: Evicting a key the instant the underlying data changes, rather than waiting on a TTL.
Freshness vs speed trade off: The core tension, longer TTL/cache lifetime means faster and cheaper, but more possible staleness.
Full purge: Clearing every tier down to the origin; correct but expensive, since the shield goes cold too.
G Counter: The simplest CRDT, a per region slot, value = sum of slots, merge = element wise max.
High cardinality: A key space with very many distinct values (e.g., per user), which fragments hit rate.
Hit rate: Fraction of lookups served from cache; the primary cache effectiveness metric.
Hot key: A cache key receiving disproportionate traffic, and thus the highest stampede risk.
Invalidate on write: Deleting (not updating) the cache entry on write, the safer cache aside default.
Jitter: Random offset added to TTLs to prevent synchronized mass expiry.
Last Write Wins (LWW): Keep the highest timestamped write on conflict; simple but can silently drop concurrent writes.
LRU: Evict the least recently used entry when a bounded cache is full.
max age / s maxage: HTTP directives for browser cache and shared cache freshness windows respectively.
Memoization: Caching a function's return value keyed by its arguments.
Multi region / multi tier caching: Caches spread across geographic regions / stacked as browser becomes CDN becomes app cache becomes DB buffer.
Negative caching / negative TTL: Caching the fact that a lookup found nothing, with its own (usually shorter) TTL.
no cache / no store: "Store but revalidate before serving" vs. "never store at all."
Normalization: Canonicalizing a request (sorted params, stripped irrelevant ones) before computing its cache key.
Origin: The authoritative, slower source a cache sits in front of.
Origin shield: A mid tier cache between edge nodes and origin that collapses many edge misses into few origin calls.
Out of process / in process cache: Shared network service (Redis) vs. local process memory (a Map), survives restarts and shares state vs. not.
Partition tolerance: Continuing to operate despite network partitions between nodes, effectively mandatory in distributed systems.
Personalization: Per user response content; must never enter a shared cache under a shared key.
Private / public: directives forbidding vs. explicitly permitting shared cache storage.
Probabilistic early recomputation: Refreshing a hot value before expiry with rising probability as TTL nears zero, avoiding the expiry event entirely.
Read through: The cache itself fetches from the origin on miss, transparent to the caller.
Read your writes: A guarantee that a client always sees its own most recent write, even via replicas/caches.
Recompute lock: A short lived "being rebuilt" marker; a simpler, less robust alternative to single flight.
Redis: The canonical out of process, in memory key/value cache store.
Replica / replication lag / replication gossip: A DB copy that trails the primary; the delay before it catches up; the peer to peer protocol that propagates writes across regions.
Request coalescing / single flight: Collapsing concurrent misses on the same key into one origin call.
Session pinning: Routing a writer's reads to the primary (or bypassing cache) for a short window after their write.
Source of truth: The authoritative store a cache is a copy of; disagreements are always resolved in its favor.
Stale while revalidate: Serve a stale response instantly while refreshing in the background.
Staleness: A cached value no longer matching the origin's current answer, inherent to caching, not a bug.
Synchronous invalidation: Evicting affected cache keys as part of the write path itself, before acknowledging.
Tag based invalidation / tag index: Tagging cache entries with logical entity labels at write time so one write can evict all dependents via a secondary tag becomes keys index.
TTL: The duration an entry is considered valid before expiry.
Update on write: Overwriting the cache entry with the new value on write; faster but racy, see invalidate on write.
Wildcard / prefix purge: Bulk deleting all keys matching a pattern; simpler than tags but either too narrow or too broad.
Write through: Writing cache and DB together, synchronously; consistent but slower writes.
Write behind / write back: Acknowledging on cache write, flushing to DB asynchronously; fast but can lose acknowledged writes on crash.


Part 5. Memoize Timing.

L01, Memoization & the Timing Instinct.
A cache is a faster copy of something slower: check the copy first, fall back to the original only on a miss, and measure the win as a real number before you trust it.

Tier: Beginner Lesson handle: A hand written memoize wrapper around a deliberately slow function, a timing harness that prints cold call time, warm call time, and speedup factor, plus a one line comment naming exactly when the cached value would become wrong.

Intuition.

Picture a head chef running a busy kitchen. Every ten minutes a line cook shouts the same question across the pass: "Chef, how long does the duck breast need to rest?" The chef could stop what she's doing, mentally reconstruct the entire recipe, and answer fresh every time. Or, and this is what she actually does, she grabs a yellow sticky note, writes duck breast: 8 minutes, and slaps it on the side of the expediting station. Next time someone asks, she glances left, reads the note, and answers in under a second. The duck breast didn't get faster. The recipe didn't change. The sticky note is simply a faster copy of a slower source.

That sticky note is a cache. The expediting station's wall is the store, in our code, a Map. The moment the chef reads the note without opening a cookbook, that is a cache hit. The first time she had to think hard and then write the note down, that was a cache miss followed by a write back. If she peels the note off because the recipe changed, that is eviction, deliberately discarding the copy so the next miss forces a fresh answer.

Now notice something: if the duck breast recipe genuinely never changes, the sticky note is perfect forever. But if someone updates the recipe, maybe the new sous chef switches to a hotter pan and now it needs only six minutes, the note becomes a lie. The chef is confidently giving wrong instructions. The copy is stale. This is the first crack in every caching system you will ever build, and it appears right here at the simplest possible level: memoizing a single function.

The beautiful thing is that this same shape, sticky note, wall, hit, miss, eviction, staleness, scales from a Map in one JavaScript file all the way to a CDN edge node serving millions of requests per second. The vocabulary does not change. The trade offs do not change. The danger does not change. Only the latency numbers and the blast radius get larger. Start here, understand it completely, and the rest of the ladder is recognizing the same pattern at each new scale.

What's actually happening.

What memoization is.

Memoization is the practice of making a function remember its own results. The first time you call, it does the real work and produces an answer. Memoization says: store that answer somewhere, keyed by the argument. The second time you call, skip the real work entirely, just return the stored answer.

The word comes from Latin memorandum (a thing to be remembered). It is not the same as "memorization", you are not memorizing the function, you are giving it a memory. Programmers sometimes conflate the two words; do not let that confuse you.

The store is almost always a key/value structure. In JavaScript, a plain Map is idiomatic because it handles non string keys correctly and has predictable performance. In Python, a dict is the natural choice. The key is whatever makes the inputs unique enough to distinguish one result from another. For a single argument numeric function, the number itself is a fine key. For multi argument functions, you need to think more carefully, more on this in the Pitfalls section.

Hit, miss, and eviction defined precisely.

These three words appear in every caching conversation for the rest of your career. Define them once, define them tightly.

A cache hit is: the key was present in the store, so we returned the stored value without touching the origin. The origin, the slow thing, was never called. In code this is an that returns early.

A cache miss is: the key was absent from the store, so we fell through to the origin, paid the full cost, got the real answer, stored it, and returned it. A miss always touches the origin. A miss also always populates the store (in a basic memoize, some caches choose not to, but set that aside for now).

Eviction is: deliberately or automatically removing an entry from the store. Deliberate eviction is when you say "the recipe changed, peel off the sticky note." Automatic eviction happens when the store has a limited size and needs to make room for a new entry, it applies an eviction policy (most commonly LRU, least recently used: throw out the entry you accessed longest ago). A basic Map based memoize has no eviction policy, which is a real problem we will discuss in the Pitfalls section.

The origin.

Origin is the thing the cache is in front of. For a memoized function, the origin is the function body itself, the CPU cycles, the database query, the network call, whatever makes it expensive. For an HTTP cache, the origin is the server. For Redis in front of a database, the origin is the database. The term is consistent across every layer of the caching stack. Always know what your origin is, because a cache miss means paying the origin's full cost.

Why memoization within one call site is safe, sometimes.

The reason a basic memoize can work correctly is that some functions are pure: given the same inputs, they always return the same output, and they have no side effects. If will return today, tomorrow, next year, and in any universe where arithmetic works, then caching that result is not just safe, it is obviously correct. The copy cannot lie because the original cannot change.

This is the key question to ask before memoizing anything: Is the output fully determined by the inputs, and will that relationship hold for as long as the cached value might be used? If yes, memoize freely. If no, you are not caching; you are scheduling a future lie.

When the origin can change underneath you, staleness.

Now consider a different function. You call it with, it hits the database and returns. You store that in your Map. Tomorrow Maria updates her display name to "Maria V." Your function is called again with. You get a cache hit. You return. You have just lied.

This is staleness: the cached value no longer matches what the origin would return. The copy disagrees with the source of truth. Staleness is not a failure mode to avoid, it is a fundamental property of every cache everywhere. You cannot have a cache that is both always fast and always perfectly fresh. The entire discipline of caching is about choosing where on that spectrum to sit, for which data, and then making that choice explicit and deliberate.

At Rung 1 you do not need to solve staleness. You need to see it clearly and name it. When you write your memoize wrapper, you will add exactly one comment: "This value becomes wrong when the thing it represents changes." That comment is the beginning of cache design.

The same shape at every scale.

This is worth spending a moment on because it is one of those structural insights that makes the whole caching ladder feel unified rather than like ten separate topics.

A sticky note on a kitchen wall has a store (the note), an origin (the chef's memory and cookbook), a key (the question asked), a value (the answer), and a staleness condition (the recipe changes).

A Map in a Node.js process has a store (the Map), an origin (the slow function), a key (the function arguments), a value (the return value), and a staleness condition (the underlying data changes).

A Redis cluster in front of a PostgreSQL database has a store (Redis), an origin (PostgreSQL), a key (usually a namespaced string like ), a value (the serialized result), and a staleness condition (a database row changes).

A CDN edge node in front of an application server has a store (the edge's disk or memory), an origin (the app server), a key (the URL plus any relevant headers), a value (the HTTP response), and a staleness condition (the content on the server changes).

Same shape. Same vocabulary. Different numbers. When you understand Rung 1 to the bone, you are already 60% of the way to understanding the entire ladder, because you already know the shape. The remaining 40% is learning how each layer controls staleness, how layers compose, and what failure modes emerge at scale.

Timing: prove the win as a number.

One of the most common mistakes in caching is adding a cache, feeling good about it, and shipping without measuring anything. "It must be faster" is not engineering, it is wishful thinking. Sometimes the cache is slower than you expected. Sometimes the hit rate is terrible and the miss overhead negates the gain. Sometimes the function was never the bottleneck and caching it bought nothing at all.

The discipline of timing instinct means you always produce a cold call number and a warm call number, and you compute a speedup factor, a real ratio, not a vibe. If the speedup factor is 500x, great, ship it. If it is 1.3x, ask why before committing to the complexity. If it is 0.9x, your cache is slower than not caching; that needs an explanation.

For a memoized function, cold call means the very first invocation with a given argument, the map is empty, there is a guaranteed miss, and you pay the full origin cost. Warm call means any subsequent invocation with the same argument, there is a guaranteed hit, and you pay only the map lookup cost. The ratio between those two durations is your speedup factor.

In JavaScript, gives sub millisecond timing. For a function that takes tens or hundreds of milliseconds, wrapping it in a simple before/after is sufficient. For functions that take microseconds, you need to call them in a loop and average, because the timer resolution is not fine enough for a single measurement. Know which situation you are in.

The workflow (copy this).

Follow these steps in order. Do not skip the timing step.
Write the slow function. Make it genuinely slow, a sleep equivalent or a heavy computation. If you are prototyping, a (two hundred milliseconds) is fine. The key property: same input always produces same output. Call it slowFn. Verify it works by calling it directly once.
Write a memoize wrapper. The wrapper takes any function as its argument and returns a new function that has a Map attached. When the returned function is called, it checks the map for the key before calling the original. On a miss it calls the original, stores the result, and returns it. On a hit it returns the stored result immediately. No framework, no library, write it by hand so you understand every line.
Wrap your slow function. From this point on, use the wrapped version.
Build a timing harness. Before the cold call, record. Call memoSlowFn with a specific argument. Record. The cold call duration is. Immediately repeat the same call with the same argument, record t2 before and t3 after. The warm call duration is. Compute speedup as.
Print the results. Log cold time, warm time, and speedup factor. Read the numbers. If anything looks wrong, warm call takes as long as cold, speedup is less than 2x, stop and debug before moving on.
Add the staleness comment. Above or inside your memoize call site, add a comment. This comment forces you to think about the assumption you are making. It will feel awkward on a toy example. That awkwardness is the point.
Inspect the Map. After both calls, log memoSlowFn.cache.size (if you exposed the map on the wrapper). Confirm it is 1. This is the entire cache: one entry, one key, one value.

Produce the artifact.

Copy this into a file called and fill in the marked sections.

The staleness note (fill in the blank in the comment) is the minimum required artifact. A complete answer names a concrete real world condition, not just "data changes." For the toy slowFn above, an honest note might be: "Stale when: never, squaring is a mathematical identity; there is no origin that can change. Safe to cache indefinitely." For a real function querying a database: "Stale when: the row for key N is updated or deleted in the users table."

Pitfalls.

Pitfall 1: Caching an impure function

The tell: your memoized function returns results that seem plausible but occasionally wrong, a timestamp that never advances, a random number that always repeats, a counter that stops incrementing.

Fix: Before memoizing any function, ask one question out loud: "Does this function depend on anything other than its arguments?" If yes, system clock, random seed, global state, I/O, a database, it is not pure, and memoization will produce stale results from the first warm call onward. Either remove the impurity (pass the timestamp as an argument), or accept that your cache needs an expiry mechanism (covered at Rung 2 and beyond with TTL). A memoize wrapper with no TTL is only correct for pure functions.

Pitfall 2: Unbounded Map growth, no eviction

The tell: your process memory climbs indefinitely. You memoize a function called with thousands of distinct arguments over the lifetime of a server process, and the Map grows to hold all of them. Eventually you hit an out of memory error or the garbage collector starts thrashing.

Fix: A plain Map has no eviction policy. It never forgets anything. For a function with a small, bounded input space (five possible user IDs, twelve possible locale codes) this is fine. For a function called with unbounded inputs (arbitrary URLs, arbitrary user supplied strings), you must either add a size cap with an eviction policy (LRU is the standard choice, see Rung 2 for the Redis analogue) or accept that the Map is a session scoped cache that gets discarded when the process ends. Name the bound explicitly in a comment. If you cannot name it, you do not have a plan.

Pitfall 3: Keying by object identity instead of object value

The tell: every call is a miss even though you are passing "the same" arguments. Cache size grows one entry per call. You see a speedup of exactly 1x, caching bought nothing.

Fix: In JavaScript, === is false, two object literals with identical contents are distinct references. If you use an object as a Map key directly, you will get a different key slot for every call even if the objects are deeply equal. The approach in the artifact handles this for plain objects and arrays, but it has its own edge cases (key ordering, undefined values, circular references). For production code, choose a stable serialization strategy appropriate to your argument type. For primitives, numbers, strings, booleans, direct keying is fine.

Pitfall 4: Mutating the cached return value

The tell: after a warm hit, the result looks different from the cold result, fields have been added or removed, arrays have been shuffled. Bugs are intermittent and depend on call order.

Fix: When you return a value from the cache, you are returning a reference to the same object that is stored in the Map. If the caller mutates it, pushes to an array, writes a property, they are mutating the cached entry itself. Every subsequent call will see the mutated version. Fix this by either returning a deep copy from the cache ( in modern JavaScript) or by making the return value immutable (Object.freeze). For primitive return values, numbers, strings, this is a non issue, which is one reason toy examples always return numbers. Be conscious of the difference when you move to real data.

Pitfall 5: Assuming the win without measuring

The tell: you add memoization, say "that should be faster," and ship. Later you discover the function was called with 10,000 distinct arguments, producing a hit rate near zero, while the JSON.stringify key building overhead added measurable cost to every miss. Or you discover the function took 0.3 ms to begin with and the cache saved 0.1 ms, invisible in any real workload.

Fix: Run the timing harness from this lesson's workflow every time you add a cache. Record the cold time, warm time, speedup factor, and realistic hit rate. A speedup of 200x means nothing if your hit rate is 0.5%. The actual throughput improvement is roughly, and that number needs to be large enough to justify the complexity and the staleness risk you are accepting. Measure first. Ship second.

Pitfall 6: Forgetting that the cache is not the source of truth

The tell: a bug report says "the data is wrong" and it takes you two hours to realize the database was updated but the cache was never cleared. The symptom looks like a data bug but it is actually a staleness bug.

Fix: When you add any cache, document, in the code, not just in your head, what the source of truth is and under what conditions the cached value diverges from it. This is the staleness comment from Step 6 of the workflow. It is not optional. A cache without a staleness contract is a landmine with a timer you cannot see.

Terms used.
Cache: A faster copy of something slower, held closer to the consumer. The defining property is that the cache is not the source of truth, it is a copy, and copies can become wrong.
Memoization: A specific caching technique where a function stores its return values, keyed by its input arguments, so repeated calls with the same arguments skip the function body entirely.
Cache hit: An access where the requested key was found in the store, so the origin was not contacted. The caller received a stored value.
Cache miss: An access where the requested key was absent from the store, so the origin was contacted, the result was computed and stored, and then returned.
Eviction: The removal of one or more entries from a cache store. Eviction can be explicit (you delete a key) or automatic (the store is full and applies an eviction policy to make room).
Eviction policy: The rule used to decide which entry to remove when automatic eviction is needed. LRU (least recently used) is the most common: discard the entry that was accessed longest ago.
Origin: The authoritative, slower source that the cache sits in front of. A cache miss always contacts the origin. The origin is the source of truth; the cache is a copy.
Source of truth: The system that holds the definitive, always correct version of a value. Every cache implicitly has a source of truth it is a copy of.
Staleness: The condition where a cached value no longer matches what the origin would return today. Staleness is not a bug, it is an inherent property of any cache. Managing it is the central challenge of cache design.
Freshness vs speed trade off: The unavoidable tension: the longer you keep a cached value, the faster and cheaper your system becomes, but the more out of date that value may be. Every caching decision places you somewhere on this spectrum, explicitly or not.
In process cache: A cache that lives inside the same process as the code using it, a Map, a dict, a local variable. Access is extremely fast (nanoseconds) but the cache is not shared across processes or machines, and it disappears when the process exits.

Going deeper.

Read: The Wikipedia article on memoization is short and accurate. Read the section on "Functional memoization" to see how the concept generalizes to higher order functions. Then read about LRU cache implementation, the classic version uses a doubly linked list behind a hash map, to understand how eviction policies work mechanically.

Practice: Extend your memoize wrapper with a maxSize argument. When the Map reaches maxSize entries, evict the least recently used entry before adding a new one. To track recency, maintain a separate array or doubly linked list of keys in access order. This is the core of every bounded in process cache. Verify with a test that the Map never exceeds maxSize entries. Time the overhead the LRU bookkeeping adds to each hit and miss, you will find it is still far smaller than the origin cost for anything genuinely expensive.

Practice: Change slowFn to call and return the current timestamp. Observe that memoization breaks: every warm call returns the timestamp from the cold call, which is wrong. This is the impure function pitfall made visible. Then ask: "What would I need to add to fix this?" The answer, an expiry time per entry, checked on each hit, is exactly what a TTL does. You have just discovered why TTLs exist.

Bridge to Rung 2: Everything so far lives in one process, in memory, in a Map. The moment you run two Node.js processes (two servers behind a load balancer, for example), you have two separate Maps, two separate caches, and no coordination between them. A write that invalidates a cache entry in process A does nothing to process B's Map. To share a cache across processes and machines, you need a separate, centralized cache store, and that is exactly what Redis is. Rung 2 takes the same hit/miss/write back pattern you built here and shows you how to do it with Redis, which also introduces TTL as the basic mechanism for expressing staleness tolerance. The mental model is identical. The infrastructure is just bigger.


Part 6. Memoize Timing.

Memoize & timing.
A cache is a faster copy of something slower, memoization is the simplest possible cache: remember what the function returned last time so you never compute it twice.

Intuition.

Picture a chef who is asked the same prep question over and over: "How many grams of butter in one stick?" They calculate it once, write the answer on a sticky note, and every time someone asks again they just glance at the note, no calculation, instant answer.

That sticky note is the cache. The note pad is the Map. Looking up the note is a cache hit. Calculating for the first time (before the note exists) is a cache miss. The only downside: if the answer changes (a new butter brand ships), the old note is wrong, that's the start of cache invalidation, the topic that makes caching hard.

This same pattern scales from a sticky note all the way to a CDN edge node holding a gigabyte of video: fast copy, slow origin, lookup first.

What's actually happening.

Memoization wraps a pure function, one that always returns the same output for the same input, in a closure that holds a lookup table (a Map in JavaScript). Before calling the real function it checks the map:
Hit, the key is in the map; return the stored value immediately. Time cost: O(1) map lookup, typically sub millisecond.
Miss, the key is absent; call the real function, store the result, return it. Time cost: whatever the real function costs.

The Map is captured in the closure, it lives as long as the wrapper function lives. That's the in process cache: it lives inside the same JavaScript process, in the same memory, and is gone when the process restarts.

Why caching matters in general

Every system has a speed hierarchy: CPU register becomes L1/L2/L3 cache becomes RAM becomes disk becomes network. Each step is roughly 10, 1000 no slower than the last. Caching means promoting data from a slower tier to a faster one. Memoization does this at the application layer (RAM). Redis does it between your app process and your database. A CDN does it between the user's browser and your origin server.

What a CDN is

A Content Delivery Network is a geographically distributed set of servers (called edge nodes or PoPs) that cache your static and semi static responses close to users. When a user in Tokyo requests your image, they hit a Tokyo edge node instead of your US East origin, a 5 ms round trip instead of 180 ms. If the edge node has the file cached, it returns it immediately. If not (a miss), it fetches from origin, caches it, and serves it, just like memoize but for HTTP responses.

Walkthrough.

The PoC has two ways to drive the demo: a manual call and a preset sequence.

Manual call
Pick an input n using the quick select buttons or the slider. Fibonacci(n) is the "slow function", it burns 200 ms of CPU on purpose so the speedup is viscerally obvious.
Click Call fib(n). The first call is a MISS, the entry is absent from the Map, so slowFibonacci runs and the result is stored. You see 200 ms in the timing badge.
Click the same input again. This time it is a HIT, is true, the stored value is returned immediately, and the timing drops below 1 ms.
Click Reset cache to destroy the Map and start over. All previously cached inputs become misses again.

Preset sequence

Click Run preset to execute the sequence automatically. The first four calls are misses ( 200 ms each). The next four are repeats, all hits, all sub millisecond. The call log and the stats bar update live so you can see the hit rate climb.

The stats bar always shows total calls, hits, and misses. Hit rate = hits / total. A well tuned cache aims for a high hit rate; a low hit rate means either the working set is too large, the TTL is too short, or the cache isn't being shared (e.g., multiple processes each with their own cold Map).

Edge cases to explore
Every distinct input is a separate cache entry. fib(5) and fib(6) never share a hit.
There is no TTL here, cached results live forever in this demo. In production you'd add expiry to prevent serving stale data.
The cache is not bounded, if you called every value from 1 to 10,000, the Map would grow to 10,000 entries. Production memos add LRU eviction.

Tools.
Map, JavaScript's built in hash map; O(1) get/set for primitive keys. Use it as the backing store for any in process cache., high resolution wall clock timer (sub millisecond on modern browsers). Use it to measure how long a computation actually takes, not just estimate.
React useRef, stores the memoized function across re renders without triggering re renders itself. The right hook when you need mutable, render stable state.
Chrome DevTools becomes Performance panel, record a trace to see exactly where CPU time goes; use it to confirm a memoized function's execution time collapses to near zero on hits.
Chrome DevTools becomes Memory panel (Heap snapshot), visualize how large a Map has grown; use it when you suspect an unbounded cache is leaking memory.
lodash.memoize / memoizee, production ready memoize with LRU eviction and TTL options; reach for these instead of a hand rolled Map when you need bounded caching.
Redis, the standard external cache for multi process / multi server scenarios; same hit/miss logic but shared across every instance of your service.
CDN (Cloudflare, Fastly, CloudFront), HTTP layer cache at the edge; same idea as memoize but keyed on URL + request headers, with headers as the TTL knob.


Part 7. Redis Db Cache.

Lesson 2, Redis in Front of a Database.
A fast in memory store between your app and your database makes repeated reads cost microseconds instead of milliseconds, but it can serve data that's no longer current, and you have to own that bet.

Tier: Beginner Lesson handle: A working read path where the app checks Redis, falls back to a real or simulated slow database on miss, writes the result back with an explicit TTL, and a short writeup naming the chosen TTL and the staleness window it accepts.

Intuition.

Picture a coffee shop with a regular who comes in every morning and orders the same thing: a large oat milk latte, extra shot, no sugar. The first time, the barista has to ask, write it down, and make it from scratch. But after that, the barista sticks a sticky note on the counter: "Alex, large oat milk latte, extra shot." Next morning Alex walks in, the barista glances at the note and starts pouring before Alex even opens their mouth. The whole interaction takes five seconds instead of two minutes.

That sticky note is Redis.

Now notice a few things. The sticky note can go stale. If Alex switches to almond milk next week and the note still says oat milk, the barista will make the wrong drink. The note is only useful because it is faster to read than to ask. And the note takes up physical space on the counter, you can only have so many before the counter is cluttered and you have to throw some away.

There is one more detail: the note has an expiry. The barista decided that any note older than two weeks gets thrown away, because people's orders tend to change within that window and you'd rather ask again than serve something wrong. That expiry is a TTL, a time to live. When you choose a TTL of, say, sixty seconds, you are making a specific bet: "this data probably won't change within sixty seconds, and if it does, serving a sixty second old version of it is acceptable." If that bet is wrong, someone gets oat milk when they wanted almond milk. You have to decide how much you care.

That is the entire mental model for Rung 2. Everything else is mechanics.

What's actually happening.

What Redis is.

Redis is an in memory data store. It holds data in RAM rather than on disk, which is why reads and writes are so fast, RAM access is orders of magnitude faster than even a fast SSD, and orders of magnitude faster still than a round trip to a database over a network. Redis is a separate process, usually a separate server or container, that your application connects to over TCP. It speaks a simple text based protocol. You store values under string keys. You can store strings, numbers, lists, hashes, sets, and a handful of other types, but for basic database caching the most common pattern is to store the serialized result of a database query under a string key.

A minimal interaction looks like this:

SET stores a value. attaches a TTL of sixty seconds, after sixty seconds Redis will automatically delete the key. GET retrieves the value, or returns nil if the key doesn't exist or has expired.

Why an out of process store beats an in process Map.

Rung 1 introduced memoization: keeping a dictionary in memory inside your running process. That works for a single process, but it breaks down in almost every production scenario.

Survival across restarts. When your application process crashes or deploys, its in process memory evaporates. Every cache entry you built up over the past hour is gone. Redis is a separate process; your app restarts and Redis still has all its keys.

Shared across instances. Modern applications run as multiple instances behind a load balancer, perhaps four identical app servers handling traffic. Each one has its own in process memory. If instance A caches user 42's profile, and the next request for user 42 goes to instance B, instance B gets a miss and hits the database anyway. You get no leverage from the cache you built. Redis is centralized: all four instances read from and write to the same store, so one miss followed by a write benefits all subsequent requests from all instances.

Bounded memory with eviction. A process local dictionary will grow without limit until you run out of memory and the process dies or the OS starts swapping. Redis is configured with a maximum memory limit, and when it reaches that limit, it applies an eviction policy to decide which keys to remove. We will come back to eviction policies shortly.

Atomic operations. Redis executes individual commands atomically. This matters more in later rungs (preventing cache stampedes, maintaining counters), but it is worth knowing from the start: operations like INCR or SETNX ("set if not exists") cannot be half executed. In process dictionaries have no such guarantee without explicit locking.

The canonical read path.

The pattern you will implement most of the time is called cache aside (Rung 3 will go much deeper here, but you need the skeleton now). The application is responsible for talking to both Redis and the database, and it follows this sequence:

This is sometimes called "check, miss, fetch, write back." The diagram in words:

Every step matters. The key computation must be deterministic, the same logical request must produce the same key every time. The serialization format (JSON, MessagePack, binary) must be consistent; if you write JSON and read expecting MessagePack, you get garbage. The TTL must be explicit; never omit it.

TTL as a bet.

When you write, you are making a specific, nameable claim: "I believe this data will not change within the next sixty seconds, or if it does change, serving a sixty second stale version of it is acceptable to users and to the business."

That is not a casual default. It is a decision with consequences. Sixty seconds of staleness on a user's display name is probably fine, nobody changes their name frequently, and even if they do, waiting a minute for the UI to catch up is harmless. Sixty seconds of staleness on a product's inventory count is a real problem if you're selling the last unit and a competing order could arrive within that window.

Different data classes call for different TTLs:
Static reference data (country codes, config values that change only on deploys): TTLs in the range of hours or even the length of a deployment cycle.
User profile data (name, avatar, preferences): TTLs in the range of minutes.
Session adjacent data (shopping cart, pending actions): very short TTLs, or event based invalidation (Rung 4).
Inventory, balances, anything that changes transactionally: probably should not be cached with a plain TTL at all, or should use a TTL measured in single digit seconds with a fallback to always reading from the database on writes.

The discipline is: write down the TTL you chose and the staleness window you are accepting. Do not leave it as a magic number in code. Put it in a comment, a constant with a descriptive name, or a configuration key. "TTL USER PROFILE SECONDS = 120 users update profiles infrequently; 2 minute staleness is acceptable" is a decision artifact. A bare in the middle of a function is a trap for the next developer.

The freshness vs speed trade off in one sentence.

Longer TTL means faster average response and more risk of serving stale data; shorter TTL means fresher data and more load on the database.

This is not a bug in the design. It is the fundamental tradeoff of every caching system. You are exchanging accuracy for speed. Sometimes the exchange rate is excellent, the data changes so rarely that even a one hour TTL is almost always fresh. Sometimes the exchange rate is terrible, the data changes every few seconds and any TTL at all causes visible inconsistency. Knowing where your data falls on that spectrum is the skill.

Eviction policies.

Redis is bounded. You configure a maximum memory size (maxmemory), and when Redis reaches it, it has to remove something to make room for new writes. The rule it follows is the eviction policy.

The most common policy in caching scenarios is LRU, least recently used: when memory is full, evict the key that was accessed least recently. The intuition is that a key nobody has asked for in a long time is probably not worth keeping around compared to one that was just accessed.

Other policies exist, LFU (least frequently used, which differentiates between a key accessed twice last week and one accessed two thousand times last week), TTL based eviction (remove keys closest to expiry first), and random eviction. The right choice depends on your access pattern. For a general read through database cache with heterogeneous TTLs, or are reasonable starting points.

The important thing to internalize now is that a cache is bounded by design. It is not a persistent store. It will lose data under memory pressure, and that is fine, the database is the source of truth, and a cache miss is never a data loss event, only a slower response.

The new failure mode: Redis being unavailable.

An in process dictionary cannot go down independently of your application. Redis can. The network between your app and Redis can partition. Redis can run out of memory and start refusing writes. Redis can be restarted for maintenance.

This means every Redis call in your read path is a potential failure point that did not exist when you were querying the database directly. You must decide what to do when Redis throws an error or times out:

Option A, fail open (fallback to database): Catch the Redis error, log it, and proceed as if the key was a miss. The database query runs, the result is returned, and the write back to Redis may or may not succeed (you can attempt it and swallow errors). The application degrades gracefully; users see slower responses but not errors.

Option B, fail closed (surface the error): Treat a Redis failure as an application error. This is almost never the right choice for a read path, because Redis being down should not make your application completely non functional when the database is still available.

For most applications, fail open is correct. The cost is additional database load during a Redis outage, which is why you want to monitor Redis availability and alert quickly. The benefit is that your application keeps serving requests.

The workflow (copy this).

This is the sequence you follow every time you add Redis caching to a database query.

Step 1, Stand up Redis.
Run Redis locally for development. The simplest path is a Docker container:

Confirm it is reachable. In production you would use a managed Redis service. The connection string is typically for local development.

Step 2, Choose your key scheme.
Decide how to name keys. A good key scheme encodes the entity type and the identifying parameters:

Use a colon separated hierarchy. Keep keys short but unambiguous. Document the scheme somewhere central, key collisions and key decoding bugs are surprisingly common when multiple developers are inventing key patterns independently.

Step 3, Write the read path.
Implement the check miss fetch writeback sequence. In pseudocode:

Step 4, Choose an explicit TTL and name it.
Define a named constant for every TTL you introduce. Group related constants together. Document the staleness window each one accepts:

Step 5, Handle Redis failures.
Wrap Redis calls to fail open:

Step 6, Write the staleness window document.
Before you ship, write down what you decided and why. This is the second half of your lesson artifact. See the next section for the template.

Step 7, Test a hit and a miss.
Verify the happy path manually or with an integration test:
First request: key absent, database queried, key written to Redis.
Second request: key present, database not queried, cached value returned.
After TTL expires: key absent again, flow repeats.

Produce the artifact.

Your lesson handle is two things: the working read path code, and a short written document. Below are templates for both.

Read path (copy and adapt).

Staleness window writeup (fill this in for every TTL you introduce).

Pitfalls.

Pitfall 1: No TTL on the key

The tell: You call without EX (or PX, EXAT). The key persists in Redis indefinitely. If the underlying database record changes, the cache will serve the stale version forever. Memory also grows without bound because nothing is ever automatically removed.

Fix: Every SET that caches a database value must have an explicit TTL. Make it a lint rule or a wrapper function that requires a TTL argument and refuses to compile or run without one.

Pitfall 2: Caching errors or empty results accidentally

The tell: Your database query throws an exception, or returns an empty result for a legitimate "not found" case. Without a guard, your code serializes the error object or an empty value and stores it in Redis. Every subsequent request for the next N seconds gets the cached error or empty result, the database never gets a chance to return the real data.

Fix: Inspect the database result before writing to Redis. Only cache a successful, non empty response (unless you are deliberately implementing negative caching, see Rung 8). A minimal guard:

Pitfall 3: Inconsistent serialization

The tell: One part of your code serializes values with json.dumps and another reads them expecting a different format (a Python object, a binary blob, a different JSON schema). The deserialization step raises an exception or silently returns wrong data.

Fix: Pick one serialization format and enforce it with a thin wrapper. The wrapper for writing and the wrapper for reading must be paired. If you change the schema of what you cache (adding or removing fields), either bump the key version  or flush the affected keys during the deploy.

Pitfall 4: No fallback when Redis is unavailable

The tell: A Redis connection error propagates up and returns a 500 to the user, even though the database is fine and could have served the request.

Fix: Wrap Redis calls in try/except and treat errors as a miss (fail open). Log and alert on Redis errors, elevated error rates mean your database is absorbing traffic it should not be, but never let Redis unavailability take down the application.

Pitfall 5: One global TTL for all data

The tell: Every entity your application caches uses the same TTL constant, copied from the first place someone wrote it. Product catalog pages, user sessions, configuration flags, and search results all expire at the same interval despite having wildly different change frequencies and staleness tolerances.

Fix: Define a TTL constant per data class and document the staleness window alongside each. Review the TTLs as part of any change that affects how frequently data is updated. The TTL Decision Record template above is the lightweight form of this discipline.

Pitfall 6: Forgetting that the key scheme is a contract

The tell: You rename the key pattern (e.g., from to ) in a new deploy. The old keys in Redis are never read (they are orphaned under the old names) and eventually expire. In the meantime, every request misses the cache and hits the database, a soft cache flush you did not intend. Or worse, two different code paths use different key patterns for the same data and never share a warm cache.

Fix: Treat the key scheme as a versioned contract. Document it centrally. If you change it intentionally (e.g., to invalidate a whole class of cached data after a schema migration), do so deliberately and document the flush.

Terms used.
Redis: An in memory data store that holds data in RAM and is accessed over a network. Keys expire automatically based on a configured TTL. Used as a cache, message broker, and lightweight datastore.
Key/value store: A storage model where each piece of data is identified by a unique string key and retrieved by that key. No query language, you either know the key or you don't. Redis is a key/value store (with some more complex data structures on top).
TTL (time to live): A duration attached to a cache key. After the TTL elapses, the key is automatically deleted. Measured in seconds or milliseconds. Setting a TTL is how you bound staleness.
Cache hit: A cache lookup that finds a valid (non expired) value for the requested key. The database is not queried. Fast path.
Cache miss: A cache lookup that finds no value (key absent or expired). The application must fall back to the source of truth. Slower path.
Source of truth: The authoritative store for a piece of data, typically the primary database. When a cache and the database disagree, the database is right. The cache is always a copy.
Read path: The sequence of operations an application performs to satisfy a read request: check cache becomes hit or miss becomes if miss, query database becomes write back to cache becomes return result.
Write back (populate): The step where, after a cache miss and a successful database query, the application stores the result in the cache so future requests can hit. Sometimes called "populate on miss."
Out of process cache: A cache that runs as a separate process (e.g., Redis), accessible over a network. Survives application restarts and is shared across multiple application instances. Contrast with in process cache.
In process cache: A cache held in the memory of the application process itself (e.g., a dictionary or memoization map). Fast, but lost on restart and not shared across instances.
Eviction: The removal of a cache entry to free memory, triggered by the cache reaching its memory limit. Distinct from TTL expiry, eviction can remove a key that has not yet expired.
Eviction policy: The rule a cache uses to decide which key to evict when memory is full. Common policies: LRU (least recently used), LFU (least frequently used), random.
LRU (least recently used): An eviction policy that removes the key that was accessed least recently when memory runs out. Based on the heuristic that recently accessed data is more likely to be accessed again soon.
Staleness: The condition of a cached value that no longer matches the current value in the source of truth. All TTL based caches are stale for some window between an update and the next expiry.
Freshness vs speed trade off: The fundamental tension in TTL based caching: longer TTLs mean faster average responses (more hits, fewer database queries) at the cost of potentially serving older data; shorter TTLs mean fresher data at the cost of more misses and database load.
Cache aside: The pattern where the application is responsible for reading from and writing to both the cache and the database. The cache is "to the side", the application checks it first and populates it on miss. The pattern implemented in this lesson.
Serialization: Converting a data structure (a Python dict, a Java object) into a format suitable for storage as a string or byte array in Redis. Common formats: JSON, MessagePack. Deserialization is the reverse step.

Going deeper.

Read: The concept of cache aside you practiced here is one of four main caching strategies. The other three, read through, write through, and write behind, shift responsibility for cache database synchronization away from the application. Rung 3 covers all four and explains why, in the cache aside pattern, invalidating a key on write is usually safer than updating it.

Practice: Extend your read path with a write path. When is called, update the database, then what? Try updating the cache too and observe the race condition that emerges when two writes overlap. Then try deleting the key instead. Notice which behavior is more predictable.

Bridge to Rung 3: The moment you start writing data you will feel the tension that pure TTL based caching leaves unresolved: a user updates their profile, and for up to two minutes every other request serves the old version. Rung 3 introduces the write strategies that address this, and explains why "delete the key on write" is almost always the right first move in a cache aside system.


Part 8. Redis Db Cache.

Redis cache for DB queries.
Put a fast, in memory store between your app and your database so repeated reads cost microseconds instead of milliseconds, but understand that the cache can serve data that's no longer current.

Intuition.

Imagine a barista who writes your regular order on a sticky note taped to the counter. Next time you walk in, they read the note and start making it before you've even finished saying "the usual." If you change your order, the note is wrong until someone peels it off and writes a new one, that's the window of staleness.

Redis is the sticky note. Postgres is the barista's full recipe book. The TTL is how long the note stays up before it curls off and gets thrown away.

What's actually happening.

A cache aside (or lazy loading) pattern with TTL based expiry:
MISS, the requested key is absent from Redis. The app fetches the row from Postgres, stores the result in Redis under a namespaced key  with, then returns it to the caller.
HIT, the key is present. Redis returns the stored JSON in a single network round trip ( 1 ms), bypassing Postgres entirely.
TTL expiry, Redis automatically deletes the key after ttl seconds. The next request gets a MISS and re fetches from Postgres. This is the cheapest form of invalidation: you trade freshness for simplicity.
Staleness window, if someone writes a new price to Postgres without touching Redis, the cache continues serving the old price for up to ttl seconds. The data is stale but not wrong from Redis's perspective, it's returning exactly what it was asked to store.
Manual invalidation, calling (the "Evict cache key" button) collapses the staleness window immediately: the next read goes to Postgres and re warms the cache with fresh data. This is the write invalidation strategy, the canonical fix for the staleness problem.

The key/namespace convention matters in production: makes the owning service, concept, and entity obvious in output, and lets you bulk evict by scanning a prefix.

Walkthrough.

A Fastify server (server.ts) connects to both Redis (ioredis) and Postgres (node postgres). Both connections are attempted at startup; if either is unreachable the relevant route returns with a hint, the rest of the app still works.

Schema bootstrap. On the first request the server creates caching l02 products (if missing) and inserts 20 seed rows named Product A, T with random prices. This keeps the PoC self contained, no migration file needed.

Checks Redis for.
HIT becomes returns the cached JSON plus ttlRemaining from.
MISS becomes waits 50 ms (simulating realistic DB latency), queries Postgres, returns the row.

The elapsedMs field tells the story at a glance: MISS ≈ 55 ms, HIT ≈ 2 ms.

Writes the new price directly to Postgres and intentionally leaves Redis alone. The response includes and a hint naming how many seconds of staleness remain. This is the deliberate bad path, the one you run to feel the problem before learning the fix.

Calls. The next fetch is a MISS, Postgres returns the updated price, and Redis re warms with fresh data. This is the write invalidation fix.

Demo UI flow for the staleness experiment:
Set TTL to 15 seconds. Fetch product 1 becomes MISS, cached.
Fetch again becomes HIT, sub 5 ms.
Change price to $99 becomes Update price (no cache bust).
Fetch again becomes HIT still returns the old price. That's staleness.
Hit Evict cache key becomes next fetch is MISS, returns $99.

The sidebar tracks hit/miss counts and average latency per source, making the speedup concrete.

Tools.
Fastify, the HTTP server; registerRoutes receives a FastifyInstance and mounts all four routes under the PoC prefix.
ioredis, the Redis client; use get, ttl, del. The + options prevent the server from blocking at startup when Redis is down.
node postgres (pg), Pool manages a small connection pool to Postgres; use it for the SELECT and UPDATE queries. prevents a hung startup.
Zod, validates and coerces the query string numbers (id, ttl) at the edge so the handler body never sees raw strings., the best way to inspect cache state directly: to see the stored value, to see seconds remaining, to list all PoC keys., streams every command Redis receives in real time; open it in a terminal while clicking the demo buttons to watch GET/SET/DEL calls arrive.
psql, to confirm the DB row has the updated price while the cache still serves the old one, makes the staleness concrete.
Chrome DevTools becomes Network, inspect the elapsedMs in the JSON responses; a HIT and MISS for the same product make the latency gap immediately visible.
curl / HTTPie, useful for scripting the staleness experiment without the UI: twice to observe HIT/MISS.


Part 9. Cache Aside Strategies.

Rung 3, Cache aside & Write Strategies.
A cache is only useful if it says the right thing: the write strategy is the promise you make about when it stops lying.

Tier: Novice Lesson handle: A demonstration implementing cache aside reads plus both update on write and invalidate on write paths, with a written explanation of the race that makes invalidate on write safer, and a paragraph comparing write through vs write behind durability.

Intuition.

Imagine a small detective agency. The lead detective keeps a whiteboard beside her desk. Every time she needs to know a suspect's last known address, she glances at the whiteboard first. If the address is up there, she reads it and keeps working, no interruption. If it isn't, she opens the filing cabinet, digs out the physical folder, finds the address, writes it on the whiteboard so next time is faster, and continues.

That whiteboard is your cache. The filing cabinet is your database.

Now the interesting question: what happens when a suspect moves? Somebody goes to the filing cabinet and updates the paper record. But nobody told the detective. The whiteboard still shows the old address. Every inquiry that hits the whiteboard gets wrong information, possibly for days.

The write strategy is the policy that answers: "when the filing cabinet changes, what do we do to the whiteboard?" There are four main policies, and they differ in who does the updating, how synchronous the work is, and which failure mode you're accepting. Choosing among them is not about finding the "correct" answer, it's about deciding consciously which risk you're willing to live with.

What's actually happening.

The read path (a quick recap).

Before the write strategies make sense, let's lock in the read path they all share or modify.

The simplest picture: the application asks for a value. It checks the cache. If the value is there (a cache hit), it returns immediately. If the value is absent (a cache miss), it fetches from the database, optionally stores the result in the cache for next time, and returns the value. The TTL attached to the cached entry determines how long the copy is trusted before it is either expired or re fetched.

Everything else in this lesson is about what happens when a write arrives, a create, update, or delete against the underlying data.

Pattern 1: Cache aside (lazy population).

Cache aside is the most common pattern in the wild and the one most developers land on by default. Its defining characteristic is that the application code is in charge of everything: reading from the cache on hit, fetching from the database on miss and populating the cache, and managing invalidation or update when data changes.

The cache is literally set "to the side", it is not in the mandatory read path. The app can choose to go straight to the database any time it wants. The cache only participates because the code explicitly asks it to.

Read path:
Check cache for the key.
On hit: return the cached value.
On miss: fetch from the database.
Write the fetched value into the cache with a TTL.
Return the value.

Write path (two options, we'll dissect both below):
Option A (update on write): write to the database, then overwrite the cache entry with the new value.
Option B (invalidate on write): write to the database, then delete the cache entry.

Cache aside is popular because it is flexible and debuggable. The application knows exactly what is cached and why. If the cache goes down entirely, the application degrades gracefully, every request simply goes to the database. There is no mandatory coupling. The cost is that the application code becomes responsible for cache correctness, which is where most caching bugs originate.

One nuance: because population happens lazily (on the first miss after data arrives), a brand new deployment starts with a completely cold cache. The first wave of traffic hammers the database before the cache warms up. This is called a cold start and will be covered thoroughly at Rung 8. For now, just be aware it exists.

Pattern 2: Read through.

Read through moves the responsibility for cache population out of the application and into a cache layer that sits between the application and the database. The application always asks the cache. When the cache has the data, it returns it. When the cache does not have the data, instead of telling the application "I don't have it, go fetch," the cache layer fetches the data itself, stores it, and returns it.

From the application's perspective, the cache is the source of truth. The application never directly queries the database for reads. It just asks the cache and always gets an answer.

This simplifies application code considerably, no explicit cache miss handling scattered across every repository method. The complexity moves into the cache abstraction layer, which can be a library, a proxy, or a managed service.

The trade off is that you lose some transparency. Debugging a miss is harder when the fetch logic lives in infrastructure you may not control. And the cold start problem is identical to cache aside, the first request for any key still has to go to the database.

Read through pairs naturally with write through (next).

Pattern 3: Write through.

In write through, every write goes to the cache and the database together, synchronously. The application writes to the cache layer. The cache layer writes to the database. Only when both writes have succeeded does the application get a success response.

The result is that the cache is always in sync with the database. A cache hit is guaranteed to reflect the current database state (modulo any TTLs, which in write through setups are often very long or effectively infinite because the cache is kept fresh by writes, not by expiry).

The obvious advantage is consistency. You never serve stale data because the cache was always updated atomically with the underlying store.

The obvious cost is write latency. Every write now pays for two round trips, one to the cache, one to the database, sequentially, both of which must succeed. For write heavy workloads this is expensive. For read heavy workloads with occasional writes, it is often a fine trade.

There is also a subtler cost: the cache can fill up with infrequently read data. If a value is written a thousand times but only ever read once, you paid cache space and double write overhead for very little benefit. Write through is not "free consistency", it is consistency paid for in write latency and cache capacity.

Pattern 4: Write behind (write back).

Write behind inverts the write through safety model. The application writes to the cache and immediately gets a success response. The write to the database happens asynchronously, after the fact, possibly batched with other pending writes, possibly delayed by seconds or minutes.

This is how many database buffer pools actually work internally, and it is sometimes called "write back" in that context. The cache absorbs the write pressure; the database receives a smoothed, batched stream of updates.

The performance characteristics are excellent. Write latency is low because you're only paying for a cache write. Read after write within the same session looks great because the cache already has the new value. Burst write loads are absorbed.

The durability characteristics are frightening if you haven't thought them through. If the cache node crashes before flushing its pending writes to the database, those writes are gone. The data existed in RAM, was acknowledged to the client, and then vanished. How much data you can lose depends on the flush interval and your failure model. For some data classes, analytics counts, ad impression tallies, that loss is tolerable. For financial transactions, user profile changes, or anything the user believes was "saved," it is catastrophic.

Write behind is a deliberate acceptance of durability risk in exchange for write speed. It should be chosen explicitly, not fallen into.

The trade off framing: where do you put the risk?.

Every caching pattern is just a different answer to "which failure mode are you betting against?"

None of these is universally correct. A product page that changes weekly? Cache aside with a long TTL is fine. A user's account balance? Either write through (tolerate slower writes) or cache aside with careful invalidation. A real time leaderboard that can tolerate slight inaccuracy? Write behind batching might be exactly right. The job is to match the pattern to the data's tolerance for risk.

The cache aside write race: why update on write is dangerous.

Here is where many developers get burned. Cache aside gives you two options when a write arrives:

Option A, Update on write: Write the new value to the database, then write the new value to the cache.

Option B, Invalidate on write: Write the new value to the database, then delete the cache entry.

Intuition suggests Option A is better, after the write, the cache has the fresh value immediately, and the next read gets a hit. Option B forces the next read to be a miss that re fetches from the database. Why take a miss when you could just set the right value?

The answer is a concurrency race condition. Walk through it carefully.

Suppose two operations overlap in time:
Thread W is a write. It is about to update the record for user 42.
Thread R is a read. It found that user 42's cache entry had just expired (or was deleted), so it is fetching from the database and is about to write back to the cache.

Here is how the interleaving can go wrong with update on write:

Step 1: Thread W writes the new value to the database.
Step 2: Thread R reads the database, but reads the old value (perhaps from a replica that hasn't caught up, or simply because the read started before the write committed).
Step 3: Thread W writes the new value to the cache. Cache now has the correct value.
Step 4: Thread R writes the old value to the cache, overwriting Thread W's correct update. Cache now has the stale value and will continue serving it until the TTL expires, which might be hours.

This isn't a theoretical edge case. Under moderate concurrency on any reasonably busy service, this race happens. The lower your TTL, the more often it happens. The longer your TTL, the longer you serve stale data when it does happen.

Update on write: the reader's stale write lands after the writer's correct one and sticks until expiry.

Now trace the same scenario with invalidate on write:

Steps 1 4 can still happen in the same order. But when step 3 deletes the cache entry, the old value that Thread R wrote in step 4 is immediately gone (or it was written into a slot Thread W already deleted and may not be served). The next read, Thread R2 at step 5, gets a miss, fetches from the database, gets the new value, and populates the cache correctly.

The invalidate on write approach does not eliminate all races, if Thread R writes the old value after Thread W deletes, Thread R's stale value is briefly in the cache. But the window is tiny: Thread W's delete happens after its database write, so Thread R's old value lives in the cache only until the next read request fires. That next request will get a miss, hit the database, and write the correct fresh value. The worst case is serving stale for a very brief interval rather than for the entire TTL duration.

More precisely: delete is idempotent in the right direction. If you delete after write, even if a stale value sneaks back in, another delete or the next read clears it quickly. If you update after write and a stale value sneaks in after your update, there is nothing left to self correct the cache, it just sits there stale until the TTL fires.

This is why invalidate on write is the safe default for cache aside. You trade the optimization (warm cache after write) for correctness (stale value can't persist past the next read).

The delete on delete problem.

One pitfall that follows directly from invalidate on write: when you delete a record from the database, you must also delete it from the cache. This sounds obvious but is frequently forgotten.

A user deletes their account. The database row is removed. The cache entry sits there for another four hours serving a profile that no longer exists. Any code path that checks the cache first, which is all of them, will happily return data for a user who has been deleted.

Every write operation, create, update, delete, needs to be represented in your invalidation strategy.

The workflow (copy this).

This workflow builds cache aside incrementally so you can see and reason about each step before adding the next.

Step 1, Implement the read path.

Write a function that checks the cache first, falls back to the database on miss, and populates the cache before returning.

Verify: call get user twice with the same ID. The second call should be served from the cache (no DB query fired).

Step 2, Add update on write (and observe the race).

At this point, write a brief explanation of when this can serve stale data. (Use the race walkthrough from "What's actually happening" as your reference.) That explanation is part of the lesson artifact.

Step 3, Replace update on write with invalidate on write.

Verify: after calling update user, the next get user for the same ID should be a miss, it goes to the database and returns the fresh record.

Step 4, Handle deletes.

Verify: after delete user, get user for that ID should return None, not a stale cached profile.

Step 5, Write the durability comparison paragraph.

Look at write through vs write behind side by side:
Write through: you have written both the cache and the database before you return success to the caller. If the process crashes at any point, the database has the write. Durability is strong because the database, your actual source of truth, was updated synchronously.
Write behind: you have written only the cache before you return success. The database will receive the write eventually, but "eventually" is contingent on the process staying alive long enough to flush. A crash between the client ack and the flush loses the write permanently. You have told the user their data was saved when it wasn't, yet.

Draft a paragraph in plain English articulating this trade off for your specific data class. That paragraph is part of the artifact.

Produce the artifact.

Your completed artifact has three parts in one document:

Pitfalls.

Pitfall 1: The update on write race
The tell: after a high traffic period, some users report seeing data that looks like an earlier version of a record, a profile photo that was changed, an address that was updated, despite the change being confirmed. The stale value persists for minutes to hours.
Fix: replace all calls in write paths with. Accept the next request miss as the cost of correctness.

Pitfall 2: Double write inconsistency
The tell: you write to the cache and the database in the same transaction like block, but the database write fails after the cache has already been updated. The cache now has data that was never actually persisted.
Fix: always write to the database first. Only touch the cache (whether to set or to delete) after the database write has succeeded. The cache is a derivative copy; the database is the source of truth.

Pitfall 3: Forgetting to invalidate on delete
The tell: a user reports that deleted content, a post, a comment, a profile, is still visible to other users or in their own dashboard after deletion. The database row is gone; the cache entry is not.
Fix: every code path that deletes a database record must also delete the corresponding cache key (or keys, consider every key that might contain a representation of that record: individual key, list keys, aggregate keys).

Pitfall 4: Write behind data loss on crash
The tell: after a cache node failure or a restart, a small percentage of the most recent writes are missing. Users report that changes they made and confirmed are gone.
Fix: either use write through for this data class (accept the write latency cost), or implement a durable write ahead log before the async flush so that pending writes survive a crash and can be replayed. Write behind is only safe with explicit crash recovery infrastructure.

Pitfall 5: Treating write through as latency free
The tell: a team adopts write through for consistency and immediately sees P99 write latencies spike. They assumed "the cache is faster so double writes can't be slower."
Fix: profile your actual write path. Write through is two synchronous network round trips, to the cache and to the database, before the response is sent. For write heavy workloads or high percentile latency budgets, this is significant. Accept the trade off consciously or consider whether invalidate on write with cache aside is a better fit.

Pitfall 6: Not accounting for the cold start window
The tell: after a deployment or cache restart, the database CPU spikes for several minutes as every cache aside read misses and falls through. In severe cases this causes cascading failures.
Fix: this is a preview of Rung 8's topic. For now, know that cache aside's lazy population means every cache restart leaves you temporarily without a cache. Design your database to tolerate this traffic, or pre warm the cache before cutting over traffic.

Terms used.
Cache aside: A caching pattern where the application code is responsible for checking the cache, populating it on miss, and invalidating or updating it on write. The cache is "to the side" of the main read/write path, not in it.
Read through: A caching pattern where the cache layer itself fetches from the database on a miss, so the application always reads from the cache and never directly from the database for read operations.
Write through: A caching pattern where every write goes to both the cache and the database synchronously before the write is acknowledged as successful. Guarantees the cache is always consistent with the database.
Write behind / write back: A caching pattern where writes are acknowledged after updating the cache only; the database is updated asynchronously. Offers lower write latency at the cost of durability, a crash before the flush loses acknowledged writes.
Invalidation: The act of removing a cache entry so that the next read is forced to fetch fresh data from the source of truth. Distinct from updating, invalidation removes, update overwrites.
Invalidate on write: A write strategy for cache aside where the write path deletes the cache entry rather than updating it with the new value. Safer than update on write because it avoids the concurrency race where a stale value overwrites a fresh one.
Update on write: A write strategy for cache aside where the write path updates the cache entry with the new value immediately after writing to the database. Faster warm cache after writes, but vulnerable to a concurrency race that can leave stale values persisting until TTL expiry.
Durability: The guarantee that an acknowledged write will survive a system failure. A write is durable if it reaches persistent storage (typically disk, in a database) before being confirmed to the caller.
Source of truth: The system that holds the authoritative version of a piece of data. In a cache plus database architecture, the database is the source of truth. The cache is a derivative copy that must stay consistent with it.
Cache miss: A read operation that finds no valid entry in the cache for the requested key, requiring a fetch from the underlying data source.
Cache hit: A read operation that finds a valid, unexpired entry in the cache for the requested key, returning it without querying the underlying data source.
TTL (time to live): The duration for which a cache entry is considered valid. After the TTL elapses, the entry is expired and the next read will be a miss.
Consistency: In caching contexts, the property that the cache and the database hold the same value for a given record. A cache is "consistent" when it never serves a value that contradicts the current database state.
Read path: The sequence of operations a system takes to fulfill a read request, check cache, on miss fetch from DB, optionally populate cache.
Write back (populate): The step in a cache miss read path where the freshly fetched data is stored in the cache before being returned to the caller, so future reads can be served from the cache.

Going deeper.

Read: At this rung you can implement all four patterns and reason about the write race. The next question is: once you choose invalidate on write and TTL based expiry, how do you decide how long the TTL should be? And what happens when you have both a browser cache and a Redis cache in the same request path, do the TTLs coordinate?

Practice: Take a real endpoint in a project you own and trace every write path to that entity. For each write, ask: "Is there a cache entry for this? What happens to it?" Audit whether each write path correctly invalidates all affected keys, including list keys, aggregate keys, and any other representation of the underlying record.

Experiment with the race: Add a deliberate artificial delay (a ) between the database write and the cache operation in your update on write implementation. Run a concurrent read that also introduces a small delay between its DB fetch and its cache write. Verify that you can reproduce the stale value scenario in a test, then confirm that invalidate on write eliminates it.

Bridge to Rung 4: You have been making decisions about TTLs ("5 minute window," "long TTL for write through") without a framework for choosing the right value. Rung 4 moves this question into HTTP: how do browsers and CDNs interpret headers, and how does let you serve stale content while a fresh fetch runs in the background? The instincts you built here, staleness windows, event based vs time based invalidation, will map directly onto HTTP caching directives.


Part 10. Cache Aside Strategies.

Cache aside & write strategies.
A cache is only useful if it says the right thing, the write strategy is how you keep it honest.

Intuition.

Think of a whiteboard next to a filing cabinet. The filing cabinet is your database: authoritative, durable, slow. The whiteboard is your cache: fast, cheap, but it gets out of date.

When someone asks you a question you've answered before, you read the whiteboard (cache hit). When they ask something new, you open the cabinet, read the answer, and write it on the whiteboard for next time, that's cache aside.

The tricky part is writing. You have three options:
Cache aside write: update the cabinet, erase the whiteboard entry. Next reader re copies it.
Write through: update the cabinet and the whiteboard at the same time. Always in sync, always a write to both.
Write back: update the whiteboard first, plan to update the cabinet later. Super fast, but if the office burns down before you copy it over, you lose the change.

What's actually happening.

The read path (always cache aside).

Cache aside reads follow this contract: check the cache first; on a miss, load from the DB, write the result into the cache with a TTL, return it. Every subsequent read within the TTL is served from cache without touching the DB.

This is sometimes called lazy population because the cache fills itself on demand rather than being pre loaded. It naturally handles sparse access patterns, only keys that are actually read ever take up cache space.

Key namespacing keeps your cache entries organized. A prefix like lets you:
delete all entries for one PoC without touching others
scan/list by prefix in Redis
reason about ownership at a glance

The write strategies compared.

Cache aside write: write the DB, then delete (DEL) the cache key. The next reader gets a miss and re populates. Simple and safe, the worst case is one extra DB read. This is what most applications default to.

Write through: write the DB and the cache in the same request. Reads are always fast after a write. The cost is that every write touches both systems, if most written keys are never re read, you've done extra work for nothing. Good for workloads where you write and then immediately read the same key.

Write back (write behind): write the cache only, mark the key as dirty, flush dirty keys to the DB asynchronously on a timer. Writes are as fast as a Redis SET. The risk: if Redis restarts before the flush, those writes are gone. Used in write burst scenarios (sessions, counters, carts) where the slight inconsistency window is acceptable.

TTL and eviction.

Every cache entry gets a TTL. When it expires, Redis evicts the key automatically, and the next read will miss and re populate from the DB. TTL is a background invalidation strategy, simple, but coarse: the cache may serve stale data until the TTL fires.

Walkthrough.

A Fastify server (server.ts) talks to Redis via ioredis and an in process Map that plays the role of a database.

Reads: checks Redis for. On a hit, returns. On a miss, reads from the DB map, writes the value to Redis with (30 second TTL), returns. If Redis is unreachable, it falls back to the DB and returns so the UI can show the degraded state.

Writes: accepts. Each branch implements one of the three strategies: then, DB first, cache invalidated.: then, both written synchronously.: only; key added to dirtyKeys; a setInterval flushes dirty keys to the DB every 5 seconds. Longer TTL so the entry doesn't expire before it's flushed.

Manual flush: drains dirtyKeys immediately, reading each value back out of Redis and writing it to the DB. The demo UI shows a "Flush write back" button when dirty keys exist.

Evict: calls to manually remove one cache entry. Use this to force the next read to be a miss, great for testing the miss becomes populate path.

State snapshot: scans Redis for all keys matching the namespace prefix, reads their values and TTLs, and returns them alongside the full DB map and the dirty key set. The UI polls this every 3 seconds so both panels stay live.

Graceful degradation: every Redis operation is in a try/catch. If Redis is down, reads serve from the DB, writes fall back to DB only (cache aside semantics), and the UI shows a banner with the docker compose command to start the cache.

The key insight to observe in the demo: after a write through, the immediately following read is a cache hit. After a cache aside write, the immediately following read is a miss (cache was invalidated), watch the log row change from to. After a write back, the DB state panel still shows the old value until the flush fires or you click "Flush write back".

Tools.
ioredis, the Redis client for Node. Use for fast failure detection in local dev; it prevents the client from queuing commands indefinitely when Redis is down.
Fastify, the HTTP server; each strategy is its own branch inside the handler. Fastify's plugin isolation means the cache connection is scoped to the PoC's routes.
Zod, validates at the route boundary, including the z.enum check that ensures only the three valid strategy strings are accepted.
Redis CLI, lists all entries; shows seconds remaining. Run these while using the demo to confirm what the server is actually doing.
Redis CLI, MONITOR, streams every Redis command in real time. Open a second terminal and run while clicking the demo buttons; you'll see the exact GET, SET, and DEL calls for each strategy.
Chrome DevTools becomes Network, inspect responses to see the raw DB and cache snapshots; confirm that write back entries appear in dirtyKeys before the flush., returns the remaining seconds for a key; the UI shows this per entry in the cache panel so you can watch TTL tick down.
Docker Compose cache profile, starts the Redis container the server expects. The REDIS HOST / REDIS PORT env vars let you point at any Redis instance.


Part 11. Cache Control Swr.

Lesson 4, Cache Control, TTL Design & Stale While Revalidate.
Serve old content instantly, refresh silently, and evict the moment data changes, not the moment someone notices.

Tier: Novice Lesson handle: A response annotated with a deliberately chosen Cache Control policy and a stale while revalidate window, plus a table mapping three data classes to their TTL and to time based vs event based invalidation, with reasoning.

Intuition.

Picture a coffee shop with a menu board mounted above the counter. Laminated. Screwed into the wall. Customers walk in, glance up, and order immediately, there is no waiting, because the board was already there. In the kitchen, the manager is printing a revised menu on the laser printer. When it comes out, a staff member unclips the old one and clips up the new one. For roughly ninety seconds during that print job, every customer in the shop is ordering from a board that is technically out of date. Some prices might have changed a cent. The new seasonal drink isn't listed. And nobody, not the baristas, not the customers, cares, because the gap between "what the board says" and "what is actually true" is ninety seconds and a few pennies.

That is stale while revalidate. The board is the cached response. The printer running in the back is the background refresh. The customer standing at the counter is the HTTP request that would have waited thirty seconds if you had insisted on printing a fresh menu before anyone could see it.

Now imagine a different scenario. The espresso supplier calls in the middle of the afternoon: "We're out of oat milk, pulled from the menu immediately." The manager doesn't wait for the print cycle. She walks out, takes down the board, and writes "NO OAT MILK" in marker before hanging it back up. She doesn't trust the time based cycle. The data changed and she knows it, so she invalidates immediately. That is event based invalidation: something happened in the world that makes the cached fact wrong, so you evict it right now.

These two postures, "let the clock run out" and "evict the moment the data changes", aren't competing philosophies. They're tools for different data. Most of this lesson is about learning which one to reach for, and how to express both choices through the header.

What's Actually Happening.

Cache Control: the header that carries the instructions.

Every HTTP response can carry a header. It is a comma separated list of directives that tell every cache in the chain, the browser, any CDN, any reverse proxy, exactly how to store and serve the response. The directives are not hints. They are instructions that any conforming cache implementation is expected to follow.

The critical thing to understand is that there is not one cache in the chain, there are several. A browser cache lives on the user's machine and stores responses per origin, per user. A shared cache (a CDN edge node, a caching reverse proxy like Vanguard or nginx with caching enabled) sits between many users and the origin. These two classes of caches obey different subsets of directives. That distinction is load bearing. If you miss it, you will either leak personalized data into a shared cache or waste bandwidth by preventing CDN caching when you didn't mean to.

The directives, one by one.

instructs any cache, browser or shared, to consider the response fresh for N seconds from the moment it was received. After N seconds the cached copy is stale. A stale copy may still be served (depending on other directives), but the cache knows it needs to revalidate before the next use, unless something else overrides that judgment. is the workhorse directive. Most of your decisions will start here.

does the same thing as, but it applies only to shared caches. Browser caches ignore it. This lets you set a very short browser TTL (so users aren't stuck on old data on their own machines) while simultaneously setting a longer shared cache TTL (so the CDN can absorb the load). If both and are present, shared caches use; browsers use. They do not average them or pick the larger. The more specific directive wins for each audience.

is one of the most misread directives in HTTP. It does not mean "do not cache." It means "you may store this, but you must revalidate with the origin before serving it to anyone." A cache obeying will store the response, but the next time a request arrives it will fire a conditional request to the origin, typically an with the stored ETag or an, and only serve the stored copy if the origin replies 304 Not Modified. The gain is that when nothing has changed, the full response body does not travel across the wire. The cost is that every request still incurs a round trip to the origin. Use when data changes unpredictably and you cannot afford to serve stale copies, but you still want the bandwidth savings of conditional requests.

is the real "do not cache." It instructs every cache to not store anything about the response, not the headers, not the body. Nothing. A cache obeying is not allowed to use a stored copy even if it has one from a previous exchange. This is appropriate for responses that are genuinely sensitive: OAuth tokens, banking confirmations, anything where even a brief re serve from a local store would be a security risk. The cost is that every request is a full origin round trip with no reuse of any prior response.

private tells shared caches to not store this response at all. The browser may cache it, but CDNs and reverse proxies must not. Use this for responses that are user specific: a dashboard showing your own account balance, a settings page keyed to your session. Without private, a CDN that caches the first user's personalized dashboard could serve it to every subsequent user, a cross user leak that can be both a privacy violation and a correctness bug.

public is the inverse. It explicitly grants shared caches permission to store and serve the response, even in cases where they might otherwise be cautious, for example, when the request included an Authorization header, which makes some caches conservative by default. Most publicly cacheable resources don't need to state public explicitly, because any response lacking private and lacking authentication sensitivity is already implicitly shareable. But stating it explicitly is good practice when you want to be unambiguous, particularly when working with CDN configurations that vary in their default assumptions.

Browser cache vs shared cache: the mental model.

Think of the browser cache as a personal notebook. It belongs to one user, lives on their device, and can safely store responses that are specific to them. Think of a CDN edge node as a whiteboard in a shared conference room. Anything written there is readable by whoever walks in next. This is the sharpest intuition test for private vs public: "If the next random person to walk in saw this response, would that be fine?" If yes, it can be public. If no, it must be private.

The directives that only apply to shared caches, being the main one, exist precisely because the two caches have different purposes and different risk profiles. A personal notebook can afford to hold something slightly stale, because only you are reading it. The shared whiteboard needs tighter control, because it serves many people and a mistake is multiplied across all of them.

Stale while revalidate: decoupling the user's wait from the data refresh.

Once you understand, the natural next question is: what happens when the clock runs out? Classically, the answer was: the cache must revalidate before it serves the response again. That means the user who arrives at T+max age+1 waits for a round trip to the origin before they see anything. If the origin is across the Atlantic, that wait is real.

is an extension that breaks this synchrony. It says: "After the response goes stale, you may continue to serve the stale copy for up to N additional seconds, but you must kick off a background revalidation immediately." The user gets an answer now, not after a round trip. The revalidation runs concurrently, in the background, and the next user gets a fresh copy. The user who landed at exactly the wrong moment (just as the TTL expired) absorbs the cost of triggering the refresh, but they do not wait for it.

A typical pairing looks like this:

What this says: for the first 60 seconds, serve from cache with no questions asked. Between 60 and 90 seconds, serve the stale copy immediately but refresh in the background. After 90 seconds, the cache must revalidate before serving.

The window you choose for reflects your tolerance for staleness. For a news homepage, 30 extra seconds of stale content while the CDN refreshes in the background is almost certainly fine, the alternative (every user waits for a round trip when the TTL expires) is worse. For a stock quote widget, 30 extra seconds might be unacceptable. For a health check status page, it might be fine. There is no universal answer; the right window depends on what the data represents and how much the user would care if it lagged.

Time based invalidation vs event based invalidation.

This is the most important conceptual fork in caching strategy, and most teams default to time based invalidation without consciously choosing it.

Time based invalidation means you set a TTL and trust the clock. The cached copy is served until the timer runs out, then discarded (or revalidated). You are explicitly accepting that, at worst, the data will be stale for up to TTL seconds. The appeal is simplicity, you set it once and forget it. The cost is that you might serve stale data for the full TTL window even when the underlying data changed one second after caching.

Event based invalidation means you evict the cached entry the moment the underlying data changes. A write happens in the database, simultaneously, a purge request fires to the CDN, an eviction fires in Redis, and the next request fetches fresh. Done correctly, the window of staleness is measured in milliseconds, not minutes. The cost is complexity: you must wire up every write path to trigger the eviction. If you forget one write path, you have a silent staleness bug.

The choice is not about which is "better." It is about matching the mechanism to the data class:
Slowly changing or immutable data: time based is fine. A static about page that changes when the marketing team remembers to update it? Give it a of an hour. If it's stale for 59 minutes, nobody will notice or care.
User driven content that changes on explicit action: event based. A user publishes a blog post. They expect to see it immediately. A 5 minute TTL is not acceptable, they will refresh, see stale content, and file a bug. Evict on write.
High frequency volatile state: often not worth caching via HTTP headers at all, or cache for only a few seconds. Real time data (current bid price, live score) either needs a near zero TTL or a WebSocket, not a CDN.

The anti pattern that kills teams: picking one global TTL for all responses (often 5 minutes or 1 hour) because it was the first value someone typed and it went into a shared constant. Static assets get stale. Dynamic user data gets cached too aggressively. Neither is right.

Content hashed filenames: the permanent cache for immutable assets.

JavaScript bundles, CSS files, and images don't need to expire. Once exists, it will never change, because if the content changes, the filename changes. The hash is derived from the content. A different file is a different URL.

This lets you serve these assets with:

is one year, effectively forever. immutable is a hint (not universally honored) that tells the browser not to bother with conditional revalidation even when the user presses refresh, because this URL will never serve different content.

The "invalidation" for these assets is not eviction, it is URL rotation. When the build produces app.b9d1e4.js (different hash, different content), the HTML references the new URL, and the old cached file becomes unreferenced garbage that silently expires.

This is the cleanest form of cache invalidation: the cache never needs to be told the old thing is wrong, because no one asks for it anymore.

The Workflow (copy this).

Use this four step workflow every time you make a caching decision for a new endpoint or asset type.

Step 1, Classify the data.
Ask: How often does this data change? Who does it belong to? If it's wrong, how bad is that? Sketch an answer to each question before touching any code. The categories to aim for are roughly: immutable assets (content hashed filenames), slowly changing shared content (marketing pages, product catalog), user specific data (dashboards, account pages), and volatile or real time data (live scores, inventory counts).

Step 2, Choose the Cache Control directives.
Based on your classification:
Immutable asset becomes
Slowly changing shared content becomes
User specific becomes
Real time or sensitive becomes or

If there is a CDN in the chain, always ask: "Have I set separately from?" Forgetting means the CDN uses, which is often much shorter than you want for CDN caching.

Step 3, Decide: time based or event based invalidation?
If staleness up to TTL is tolerable, time based is sufficient, set the TTL and move on. If the user expects to see their own writes immediately (or within seconds), wire up event based invalidation: the write path must send a purge/evict call to the CDN or cache layer. Write this down explicitly, "this endpoint uses event based invalidation; purge is triggered by X write operation", because undocumented invalidation logic is the first thing that gets broken by a refactor.

Step 4, Write the table.
Before you finalize, fill out a small table (see artifact below) for each data class you're caching. The act of writing it down forces you to articulate the reasoning, which surfaces gaps, like realizing you haven't thought about what happens when a user edits their profile and the CDN still has their old avatar cached.

Produce the Artifact.

Annotated response headers.

Annotation:
public, safe for the CDN to cache; this is a product listing page, not user specific data., browsers hold a fresh copy for 30 seconds before considering revalidation. Short enough that a user who refreshes after a price update will see the new price within half a minute., the CDN holds a fresh copy for 5 minutes. This absorbs the bulk of read traffic at the edge. The CDN TTL is longer than the browser TTL because the CDN has a purge API that event based invalidation will call when a price changes; the browser does not., after 5 minutes (CDN fresh window), the CDN may serve the stale copy for up to 60 more seconds while revalidating in the background. The user who arrives at the 5 minute mark does not wait.
ETag, enables conditional requests during revalidation; if content hasn't changed, origin returns 304 and the CDN refreshes its TTL without transferring the body.

TTL and invalidation table (three data classes).

Pitfalls.

Pitfall 1: Caching a personalized response as public.
The tell: a user logs in and sees another user's account name, avatar, or data, or a team notices in CDN analytics that they're serving personalized HTML from cache with a very high hit rate. This happens when a response is public but the actual content is user specific, often because the header was set on a base route that was later made conditional on authentication without updating the caching policy.
Fix: Audit every response that contains user identifying information. Any response whose body differs per user must be private. If you are unsure, default to private and relax to public deliberately after confirming the response is identical for all users.

Pitfall 2: Using when you meant (or vice versa).
The tell: sensitive data (tokens, medical records) is being stored by intermediate caches even though you intended it not to be, because you set, which still stores. Alternatively, performance is terrible because you set on a resource that could have benefited from conditional requests.
Fix: Remember the rule: = "store but always check before serving." = "do not store anything, ever." For sensitive data where the response itself must not be retained, use. For data that changes unpredictably but where you want the bandwidth saving of 304 responses, use.

Pitfall 3: One global TTL for all responses.
The tell: someone finds a constant in the codebase that is applied to every cached response regardless of type. Static assets get a 5 minute TTL instead of a year (causing unnecessary revalidation traffic). Volatile user data gets a 5 minute TTL instead of near zero (causing stale data bugs that are hard to reproduce because they're time dependent).
Fix: Classify your data classes as a first step, and set TTLs per class. At minimum, distinguish: immutable assets, shared content, user specific content, and real time/volatile data. Each class should have its own TTL and its own invalidation strategy.

Pitfall 4: Forgetting for the CDN.
The tell: your CDN is caching everything for 30 seconds even though your traffic patterns would benefit from 5 minute edge caching, because was set for browser freshness and no was specified. The CDN falls back to.
Fix: Whenever a CDN is in the architecture, set explicitly alongside. Decide what the right TTL is for the CDN (usually longer than the browser TTL, because you have a purge API) and state it. Do not let the CDN silently inherit the browser TTL.

Pitfall 5: Declaring event based invalidation but never wiring it up.
The tell: a caching strategy document says "purge on write" but the write path in the application has no purge call. Every write goes to the database and stops. The CDN continues serving the cached version until the TTL expires. The data class was supposed to be event invalidated, but in practice it's time invalidated with a very long TTL and no safety net.
Fix: Treat the purge call as a required part of the write operation, not an optional optimization. Add a test or an alert that fires if a write operation returns successfully but no purge call was made. At minimum, document the purge dependency next to the write code so the next engineer knows it must not be removed.

Pitfall 6: Setting so long it becomes invisible staleness.
The tell: users are consistently seeing data that is several minutes old, and the team can't figure out why, the TTL looks short, but the window is an hour, so the cache is always serving stale content from that window rather than revalidating. The effective freshness of the response, from the user's perspective, is, not just.
Fix: Think of as a grace window for background refresh, not as a way to silently extend the TTL. The window should be measured in seconds to tens of seconds for content that users expect to be reasonably fresh, long enough to absorb a background refresh round trip, not so long it masks an invalidation problem.

Terms Used.
Cache Control, An HTTP response header containing a comma separated list of directives that instruct browser and shared caches how to store, serve, and expire the response.
max age, A directive specifying, in seconds, how long any cache (browser or shared) should treat the response as fresh. After this window, the response is considered stale.
s maxage, A directive that overrides specifically for shared caches (CDNs, reverse proxies). Browser caches ignore it. Used when you want a longer CDN TTL than browser TTL.
no cache, A directive meaning "you may store this response, but you must revalidate with the origin before serving it." Does not prevent storage; prevents serving without checking.
no store, A directive meaning "do not store anything about this response." The strongest privacy/security directive; every request must go to the origin with no reuse.
private, A directive telling shared caches (CDNs, proxies) they must not store this response. The browser may cache it. Used for user specific content.
public, A directive explicitly granting shared caches permission to store the response. Useful when the request carries an Authorization header that might otherwise make shared caches conservative.
Browser cache, A per user, per origin cache maintained by the web browser on the user's device. Obeys directives including and private, but not.
Shared cache, A cache shared across multiple users, typically a CDN edge node or a caching reverse proxy. Obeys in preference to. Must not store responses marked private.
CDN (Content Delivery Network), A geographically distributed network of servers that cache and serve content close to users, reducing latency and origin load. Acts as a shared cache.
Stale while revalidate, A extension directive  that permits a cache to serve a stale response immediately while simultaneously triggering a background revalidation. Decouples user perceived latency from data freshness.
TTL (time to live), The duration for which a cached entry is considered fresh. Set via, or backend cache store expiry values.
Time based invalidation, A caching strategy in which entries expire automatically when their TTL elapses. Simple to implement; accepts staleness up to the TTL window.
Event based invalidation, A caching strategy in which a cached entry is evicted immediately when the underlying data changes, triggered by the write path. Minimizes staleness; requires wiring every write to a purge/evict call.
Content hashed filename, A filename that includes a hash derived from the file's content (e.g., app.a3f8c2.js). Because the URL changes whenever the content changes, these assets can be cached forever; invalidation is achieved by URL rotation rather than eviction.
Staleness, The condition of a cached entry whose TTL has expired, meaning its content may no longer match the origin's current state.
Origin, The authoritative source of truth for a resource, typically your application server or database, to which caches fall back on a miss or revalidation.
Invalidation, The act of marking or removing a cached entry so that subsequent requests must fetch a fresh copy from the origin.
ETag, An opaque identifier assigned by the origin to a specific version of a resource, used in conditional requests  to enable 304 Not Modified responses during revalidation.
Vary, An HTTP response header that tells caches which request headers must match for a cached response to be reused. means the cache stores separate copies for compressed and uncompressed requests.

Going Deeper.

Read: The HTTP/1.1 caching specification (RFC 9111) is the authoritative source for directive semantics. MDN's Cache Control reference is a practical summary. Both are worth reading back to back with this lesson.

Practice: Take three real endpoints in a project you're working on, one static asset, one API response for shared data, one API response for user specific data, and write out the header you would set for each, plus the invalidation strategy. Then check what the actual response headers say today. The gap between what you would choose and what exists is your first action item.

Bridge to Rung 5, the stampede problem: You have now designed a TTL. You have chosen for your product listing endpoint. Imagine that endpoint is hot, it is serving ten thousand requests per minute. At exactly T=300 seconds, the TTL expires for every one of those concurrent users at nearly the same moment. All ten thousand requests see a cache miss simultaneously and all of them race toward the origin. The origin, which was handling zero direct requests a moment ago, is suddenly handling ten thousand. This is the cache stampede (also called the thundering herd problem), and it is the subject of Rung 5. The fix, request coalescing, is what elevates caching from a performance trick to an availability feature. Understanding it requires everything you've learned here: what a TTL means, what a cache miss is, and how shared caches differ from browser caches. Rung 5 takes all of that and asks: what happens under load when the key goes cold?


Part 12. Cache Control Swr.

Cache Control & stale while revalidate.
Serve old content instantly, refresh it silently, and evict it the moment the data changes, not the moment someone notices it's wrong.

Intuition.

Imagine a coffee shop's menu board. When prices change, the manager doesn't shut the shop and make every customer wait while the new board is printed. Instead, she keeps the old board visible (stale but useful), sends someone to the back room to print the new one, and swaps it in when it's ready. That's: serve what you have, update in the background.

Now imagine she also has a printed copy of the old price list in her pocket. When a supplier calls to say "prices just changed," she rips up the pocket copy immediately, she doesn't wait for it to get old on its own. That's event based invalidation: explicit eviction triggered by a write, not by the passage of time.

What's actually happening.

Cache Control is an HTTP response header that tells every cache in the chain (browser, CDN edge, proxy, service worker) exactly how long to treat a response as usable. The key directives here, the response is fresh for N seconds from the moment it was generated. Any cache may serve it without touching the origin., after expires, the response enters a stale window lasting M more seconds. During this window a cache may serve the stale copy immediately and simultaneously kick off a background fetch to refresh. The user pays zero wait time; the refresh happens in parallel.
Once both windows expire the entry is dead and the next request must block on the origin.

ETags are fingerprints of a resource body. The server sends with the response; the browser sends on the next conditional request. If the content hasn't changed, the server replies (no body), bandwidth saved, freshness confirmed.

Deliberate invalidation means not waiting for TTLs. When data changes you actively evict the cache entry. Strategies:
TTL, passive; stale data survives until the clock runs out.
Event based, a write to the source of truth fires a DEL (or a purge API call to the CDN). Guarantees freshness immediately after a mutation.
Versioned keys, embed a version token in the key. A new version = a new key = automatic invalidation without touching old entries.

Walkthrough.

A Fastify server (server.ts) backed by Redis demonstrates all three invalidation modes against a single JSON resource.

The resource is a random integer computed by computeResource, which sleeps 150 ms to simulate real origin work (a DB query, an upstream API call). The server stores it in Redis under alongside a generatedAt timestamp.

is the heart of the PoC. It:
Reads both the cached value and generatedAt from Redis.
Computes.
Dispatches to one of three zones:
becomes fresh: return cached immediately, set.
becomes stale: return cached immediately (no user visible latency), call setImmediate to recompute in the background and write the result back to Redis, set.
becomes expired: block on computeResource, cache the result, return.

Every response carries so any CDN or browser in the chain would behave identically.

does a DEL on both Redis keys, event based eviction. The next GET will be a hard miss regardless of age.

lets the UI poll the current age and zone without consuming the resource.

is the same as, used by the demo UI to clear state for fresh experiments.

The demo has two modes:
Manual fetch, click once per second and watch the zone badge move from fresh becomes becomes recomputed as time passes. The response log shows the header value and the age of the entry at the moment you fetched.
Auto fetch every 2 s, the loop runs automatically. You'll see a run of HITs, then the zone shift to STALE (responses still instant, but a background revalidation fires), then eventually a MISS when the entry fully expires.

The cache age timeline in the sidebar visualizes the two zones as colored bars with a cursor showing where the current entry sits. Hitting Invalidate snaps the cursor back to the left by evicting the key.

Edge cases:
If Redis is unreachable (profile not running), every route returns with a hint and the header degrades to. The demo shows a red "Redis unavailable" state rather than crashing.
If setImmediate background revalidation throws (e.g. Redis disconnects mid refresh), the error is swallowed. The stale value stays in place; the next request in the SWR window will re attempt.
Two concurrent requests hitting the SWR zone will both return the stale value and both fire setImmediate. The second background write simply overwrites the first, no corruption, just a redundant recompute. Production systems add a Redis lock or to coalesce.

Tools.
Fastify, HTTP server; handles. Use it to set and custom headers per response.
ioredis, Redis client; stores the cached value and generatedAt timestamp. Use GET/SET/DEL to implement the TTL + SWR logic manually, gives you precise control over zone boundaries without relying on Redis TTL.
Redis GET / SET / DEL, the three primitives for read, write, and event based eviction. Use + to inspect the store directly from your terminal.
setImmediate, schedules background revalidation after the response is sent, keeping response latency zero for stale entries. In a production server you'd use a job queue (BullMQ) instead so the work survives a crash.
Chrome DevTools becomes Network panel, inspect the, and headers on each response. Sort by time to see freshness degrade across successive fetches.
curl, fire requests from the terminal and watch headers directly. The flag returns headers only; run it repeatedly to watch cycle through HIT becomes STALE becomes MISS.
redis cli, inspect and mutate the Redis state outside the app. shows the cached JSON; simulates manual eviction. streams every command in real time, see the SET from background revalidation land seconds after the stale response was served.
Docker Compose, starts the Redis container the server connects to. Run from the repo root before starting the dev server.


Part 13. Stampede Coalescing.

L05, Cache Stampede & Request Coalescing.
When a hot key expires, every in flight request races to repopulate it, hammering the origin N times. Coalescing collapses that herd into one call, and that makes it an availability feature, not just a performance trick.

Tier: Intermediate Lesson handle: A concurrency test that fires many simultaneous requests at a freshly expired key against a counting origin, demonstrating the stampede (origin called N times) then the coalesced version (origin called once), with a note on which complementary mitigation fits the key's hotness profile.

Intuition.

Picture the best espresso bar in town. The machine has a quirk: after every shot it needs ten seconds to reheat before it can pull the next one. During the morning rush a hundred customers are in line. The barista steps away for a moment, the machine cools down, and every customer simultaneously reaches for the portafilter themselves. A hundred people grab for the same handle, they block each other, the grinder jams, the machine tips over, and nobody gets coffee.

That is a cache stampede.

Now run the same scenario with a smarter queue. The moment the first customer notices the machine needs reheating, they take the handle and start the warm up cycle. Every other customer who arrives during those ten seconds simply waits in line. When the shot is ready, the barista pours it into a hundred cups simultaneously. The machine ran exactly once. Everyone gets coffee. The machine is still standing.

That is request coalescing.

The analogy is almost embarrassingly literal. The espresso machine is your origin, a database query, an external API call, an expensive computation. The warm up period is the TTL window during which the cache entry was valid. The moment the machine cools is the moment the TTL expires. The hundred customers are concurrent HTTP requests hitting your service at exactly the wrong instant. Grabbing the portafilter is each request independently attempting to repopulate the cache. The smarter queue, one request does the work, the rest await the result, is single flight coalescing.

What makes this analogy load bearing rather than decorative is the asymmetry of the moment. When a key is cold and traffic is low, each request simply misses, hits the origin, and repopulates, no drama. The problem only surfaces when a key is hot (many requests per second) and its TTL expires. That is precisely the worst possible time to hammer the origin: it is already under load from traffic it cannot now shed onto a cache.

There is a second asymmetry worth naming. The more valuable a cached item is, the more you need the cache to protect you, the more requests are racing to repopulate it when it expires. The hottest keys are the ones most likely to stampede. Caching's greatest protection collapses exactly where it is needed most.

What's actually happening.

The mechanics of a stampede.

Suppose your cache holds the homepage featured products list under the key. A hundred requests arrive per second. The key has a TTL of sixty seconds. Sixty seconds pass and the key expires. In the next few milliseconds, before any single request has had time to query the origin and write the result back, forty requests arrive simultaneously.

Every one of those forty requests:
Calls on the cache.
Receives a miss (the key is gone).
Independently concludes it must repopulate.
Fires a query against the origin database.

The origin, which was already handling its steady state load, now receives forty copies of the same expensive query in the same instant. If that query takes 200 ms to execute, those forty copies pile up simultaneously. The database thread pool saturates. Latency climbs. Other queries, for different features of your application, start timing out. Your service degrades broadly, not just for the homepage. If your origin is already near capacity, this event does not slow you down, it takes you down.

The stampede is a feedback loop: as origin latency grows, more requests arrive before repopulation completes, increasing the number of concurrent origin calls, which increases latency further. It can turn a brief TTL expiry into a multi minute outage.

Why "thundering herd" is the same thing.

You may hear both "cache stampede" and "thundering herd" in the same conversation. They describe the same phenomenon from different perspectives. "Thundering herd" emphasizes the process level view: many workers (threads, goroutines, server instances) simultaneously wake up and race to do the same work. "Cache stampede" emphasizes the cache layer view: many requests simultaneously pass through a gap in the cache and hit the origin. In a distributed caching system behind a horizontally scaled application tier they are identical, each application server independently issues the repopulation query because none of them know the others are doing the same thing.

The key structural observation is that the cache and the application servers share no coordination mechanism by default. Each server only knows what is in the cache (hit or miss). They have no visibility into whether another server is already performing a repopulation. This is the gap that coalescing fills.

Request coalescing / single flight: the shape of the fix.

Coalescing adds a coordination layer inside the application tier. The pattern has a few names, single flight, request deduplication, in flight merging, but the logic is always the same:
A request misses the cache and needs to fetch from the origin.
Before issuing the origin call, the request checks a small in memory registry: "Is anyone else already fetching this key?"
If no: the request registers itself as the owner of this in flight fetch and proceeds.
If yes: the request subscribes to the in flight fetch. It waits. It does not touch the origin.
When the owning fetch completes, it writes the result to cache and broadcasts it to all subscribers.
All subscribers return the result to their callers without ever touching the origin.

The origin is called exactly once per key per expiry event, regardless of how much concurrent traffic was hitting the key at expiration time.

Only the owning request touches the origin; every subscriber shares its result.

The registry is local to a process, distributed coalescing requires more.

An important constraint: the in flight registry described above lives in the memory of a single application process. On a server with four goroutines the coalescing is perfect, all four share the registry. On a fleet of fifty application servers each running independently, each server has its own registry. If the key expires and all fifty servers receive a request in the same millisecond, you still get fifty origin calls, one per server rather than one per request, which is a massive improvement (fifty instead of forty thousand), but not the theoretical minimum of one.

Reducing to truly one origin call requires distributed coordination: a distributed lock, a pub/sub mechanism where one server claims ownership and others subscribe, or a read through proxy (such as a caching layer that itself handles coalescing). Whether you need distributed coalescing depends on your fleet size and origin cost. For most applications, per process coalescing drops the origin call count by two to three orders of magnitude and is sufficient. For genuinely global hot keys on large fleets, the next tools are the complementary mitigations described below.

Coalescing is an availability feature, not just performance.

This point is worth dwelling on because it changes how you prioritize the work.

Performance features are about making a good experience faster. You add them when you have headroom. Availability features are about keeping the system running under stress. You add them before you need them, because you can't add them during an incident.

Uncoalesced stampedes under high traffic can take an origin down. A taken down origin means all requests fail, not just the slow ones. Coalescing prevents that failure mode. It is therefore in the same category as circuit breakers, rate limiting, and bulkheads, it is a resilience primitive.

The practical implication: implement coalescing for any key that meets two conditions simultaneously:
It is hot (many requests per second).
Its origin fetch is expensive (slow query, external API with limited throughput, large computation).

If a key is lukewarm and the origin is fast, a stampede is annoying but recoverable. If a key is hot and the origin is fragile, a stampede is an outage waiting for its scheduled expiry.

Complementary mitigations.

Coalescing solves the problem after expiry. Several other techniques prevent the problem from arising, or reduce its severity when coalescing is impractical.

Jittered TTLs, avoid synchronized expiry

If you cache the same class of object with the same TTL, all those objects expire at the same time. If they were all inserted during a traffic spike (say, after a deploy that cleared the cache), they all expire sixty seconds later in a synchronized mass expiry event. Instead of one key's stampede, you have a thousand keys' stampedes simultaneously.

The fix is to add random jitter to your TTLs. Instead of setting every product page key to, set it to. The expiry times spread out across a ten minute window. No mass synchronized expiry. The origin sees a smooth, manageable drip of repopulation queries rather than a spike.

Jitter is cheap to implement and should be your default for any class of keys with uniform TTLs. It does not eliminate individual key stampedes, but it prevents mass expiry events that amplify them.

Probabilistic early recomputation, refresh before empty

Also called "PER" (probabilistic early recomputation) or "XFetch" in the literature, this technique recomputes a cache entry before it expires, using probability that increases as the TTL approaches zero. The intuition: as a key gets stale, randomly trigger background refreshes with increasing likelihood. By the time the key would actually expire, it has almost certainly already been refreshed.

The formula involves the remaining TTL and the time the last recomputation took (the "delta"). When the remaining TTL divided by some factor is less than a random draw, the current request triggers a background refresh and still serves the slightly stale value. Other requests see the stale value and do not trigger a refresh. One request eventually triggers the refresh just before expiry. The cache never actually goes empty.

This is particularly elegant because it eliminates the expiry event entirely for keys with steady traffic. The tradeoff is brief additional staleness (serving a value that is slightly older than necessary while the background refresh runs). For most use cases this is acceptable, you were already accepting staleness by using a cache.

Recompute lock / being rebuilt marker

A simpler variant of coalescing for environments where in process single flight is difficult: when a miss occurs, the first request immediately sets a short lived lock key in the cache (e.g., with a TTL of five seconds). Subsequent requests that see this lock key know that repopulation is in progress. They can either wait and retry, or serve a stale version of the key if one exists (the "serve stale on miss" pattern).

This is not as clean as true single flight, it has a race condition on the lock acquisition itself, and if the lock holder crashes mid recompute the lock eventually expires but there is a gap, but it is a useful fallback when your cache client does not support in flight deduplication.

Choosing your mitigation: a function of key hotness and origin cost.

Think of these four tools, coalescing, jitter, early recomputation, recompute lock, as a kit, not alternatives. The choice of which to deploy for a given key depends on three variables:

For a key that is extremely hot and whose origin is fragile, use all of them: jitter to prevent mass expiry, coalescing to collapse per key stampedes, and early recomputation to prevent the expiry event from occurring at all on keys with steady traffic. Recompute locks are a fallback for environments where proper single flight is not available.

The workflow (copy this).

This workflow takes you from "I don't know if I have a stampede problem" to "I have verified and fixed it."

Step 1, Identify your hot keys.
Look at your cache metrics and find the keys with the highest request rates. These are the keys that will stampede. If you have no metrics, instrument your cache client to count per key hits and misses for thirty minutes during peak traffic. Sort by miss rate request rate, that product is your stampede risk score.

Step 2, Instrument your origin with a call counter.
Before writing any coalescing code, instrument the origin function (the DB query or external API call) with a simple counter. This lets you observe the stampede directly and verify the fix. The counter should be accessible from your test.

Step 3, Write the concurrency test (no coalescing).
Write a test that:
Primes the cache with the hot key.
Immediately expires or deletes the key.
Fires N goroutines/threads/async tasks simultaneously, each requesting the key.
Collects the origin call count.
Asserts the count equals N (stampede confirmed).

Run this test. Watch the origin counter. You should see N origin calls. This is your baseline.

Step 4, Wrap the fetch with single flight.
Modify your cache fetch function to use a single flight or request deduplication primitive. In Go this is. In Node.js it is a pattern where you store an in progress Promise in a Map and return it to subsequent callers. In Python it is an asyncio.Lock or a future stored in a dict. The shape is always the same: check if the key is in flight, if yes subscribe, if no register and fetch.

Step 5, Re run the concurrency test (with coalescing).
Run the same N concurrent request test. The origin counter should now read 1. The N requests should all return the correct value. Verify that the returned value is identical across all callers.

Step 6, Add jitter to the TTL write.
Find the place in your code where you write the cache entry and set its TTL. Add random jitter of plus or minus ten to fifteen percent of the base TTL. Verify that under repeated test runs the expiry times are not synchronized.

Step 7, Decide if early recomputation is warranted.
For your hottest keys with steady traffic, consider adding probabilistic early recomputation. The threshold: if the key's traffic is high enough that a single expiry event would still produce dozens of coalesced calls (because each server in your fleet coalesces independently), early recomputation prevents the event entirely.

Step 8, Document the mitigation choice per key class.
Add a comment in the cache layer code, or a section in your runbook, that records, for each key class: its hotness profile, its TTL and jitter range, whether coalescing is active, and whether early recomputation is in use. This matters when the next engineer changes the TTL without understanding why it was jittered.

Produce the artifact.

The artifact is a concurrency test demonstrating the stampede and the fix, plus a mitigation note. The pseudocode below is language agnostic, translate it to your stack.

The mitigation note at the bottom is as important as the test. It creates a decision record that survives the original engineer leaving the team.

Pitfalls.

Pitfall 1: The per key lock becomes a bottleneck itself
The tell: you add a single flight registry keyed on the cache key, but every request, hit or miss, acquires a lock to check the registry. Under high hit rates, lock contention on the registry becomes your new bottleneck. You've shifted the problem from origin overload to lock contention.

Fix: structure the registry so that hit path requests (those that get a cache hit before ever checking the registry) never touch the registry at all. The check and register step should only happen after a confirmed cache miss. The lock only needs to protect the "am I the owner?" check, not the cache read itself.

Pitfall 2: Coalescing across different keys by mistake
The tell: you implement single flight with a global lock rather than a per key lock. Every miss serializes behind the same mutex. Requests for different keys block each other. Throughput collapses to one origin call at a time, system wide.

Fix: the single flight registry must be keyed by cache key (or by the logical unit of work). Each distinct key has its own in flight slot. Different keys should not interfere with each other.

Pitfall 3: Synchronized TTLs causing mass expiry
The tell: you deploy with a clean cache (after a restart or a full flush). All keys are populated during the same traffic spike. All keys have the same TTL. Sixty seconds later, every key expires simultaneously. You observe a brief but severe origin spike at seconds on every deploy.

Fix: add jitter to every TTL write. Even small jitter, ±10%, spreads expiry times across a window that the origin can handle. Make jitter the default in your cache write utility function so it is automatic.

Pitfall 4: Holding the in flight result too long and serving stale
The tell: your single flight implementation caches the in flight Promise/Future itself rather than the result. If the fetch is slow and more requests arrive while it is running, they correctly share the in flight future. But if the fetch completes and the result is written to the cache, subsequent requests still read the in flight future from the registry rather than the now fresh cache entry. The registry is never cleared. Requests start serving increasingly stale data from the old in flight result.

Fix: the single flight registry entry must be cleared immediately after the fetch completes and the result is written to cache. Subsequent misses after the registry is cleared will either hit the newly populated cache entry or register a new in flight fetch.

Pitfall 5: The lock holder crashes mid recompute
The tell: you are using a recompute lock (a short lived marker key in the cache) rather than true single flight. One request sets the lock and starts the origin fetch. It crashes (process OOM, timeout, pod restart). The lock key expires after its TTL. During the gap between crash and lock expiry, every new request sees the lock and waits or serves stale. After the lock expires, a new stampede occurs, but now potentially with a cold origin that was never repopulated.

Fix: keep the recompute lock TTL short (just longer than the expected origin fetch). Accept that if the lock holder crashes there will be a brief window of retries after the lock expires, that is acceptable. The bigger fix is to use true in process single flight where possible, since it survives lock holder crashes naturally (the in flight registry is process local and cleared on crash/restart).

Pitfall 6: Ignoring distributed fleet amplification
The tell: you add single flight coalescing and your origin call count drops dramatically in tests. You assume the problem is solved. In production with fifty application servers, each server still issues one origin call per expiry event, so the origin now receives fifty calls instead of one. For a fragile origin this is still dangerous.

Fix: either add distributed coalescing (a distributed lock or pub/sub ownership claim), move to probabilistic early recomputation to eliminate the expiry event on steady traffic keys, or right size the origin to handle one call per server in the fleet (which is often feasible once per server coalescing is in place).

Terms used.
Cache stampede: The event where many concurrent requests all experience a cache miss on the same key at the same time and independently attempt to repopulate it, flooding the origin with duplicate requests.
Thundering herd: The same phenomenon described at the process/thread level, many workers simultaneously wake and race to perform the same work. In the context of distributed caching, synonymous with cache stampede.
Request coalescing: A pattern where multiple concurrent requests for the same missing cache key are collapsed into a single origin call. The first requester does the work; the rest subscribe and receive the result when it arrives.
Single flight: An implementation of request coalescing. A registry tracks in flight fetches by key. A new miss checks the registry; if an in flight fetch exists for the key, the new request subscribes to it rather than issuing a new origin call.
Jitter: Random variation added to TTL values. Prevents synchronized expiry of keys that were populated at the same time. Converts a mass expiry spike into a smooth drip of individual expirations.
Probabilistic early recomputation: A technique where a cached value is refreshed before it expires, with probability that increases as the TTL approaches zero. Eliminates expiry events entirely for keys with steady traffic.
Recompute lock: A short lived marker key written to the cache when a repopulation is in progress. Signals other requesters that work is underway, allowing them to wait or serve stale rather than issuing duplicate origin calls. Less robust than single flight but simpler to implement.
Hot key: A cache key that receives very high request volume. Hot keys have the highest stampede risk because many requests are waiting to miss at expiry time.
Origin: The authoritative source of data, a database, an external API, or a computation, that the cache sits in front of. The resource the cache is protecting from direct load.
TTL (time to live): The duration for which a cache entry is considered valid. When a TTL expires, the entry is evicted and the next request will miss and repopulate.
Cache miss: A cache lookup that finds no valid entry for the requested key. On a miss, the caller must fetch from the origin.
Staleness: The condition of a cached value that is older than the TTL would allow, or that no longer matches the current state of the origin. In the context of early recomputation, accepting brief staleness is the tradeoff for avoiding expiry events.

Going deeper.

Read:
The concept of "XFetch" / probabilistic early recomputation is described in the academic literature on cache stampede prevention, search for "optimal probabilistic cache stampede prevention" for the formal treatment. The intuition is simple even if the derivation involves calculus.
The Go singleflight package documentation is a concise and correct reference implementation of the single flight pattern.

Practice:
Take any application with a Redis cache and add a call counter to the most expensive origin fetch. Run a load test that expires the key under concurrent traffic. Observe the counter. Then wrap the fetch in single flight and repeat. The before/after counter is the artifact.
Audit your existing TTL writes. Find every place that sets a fixed TTL for a high traffic key and add jitter. This takes thirty minutes and prevents the most common form of the problem.

Bridge to Rung 6, The multi tier cache chain:
Rung 5 treated the cache as a single layer between your application and your origin. But caches rarely stand alone. In production, a request typically passes through a browser cache, then a CDN edge node, then an application tier cache (Redis or in process), before reaching the database. Each layer has its own TTL, its own eviction policy, and its own exposure to stampedes.

Rung 6 maps this full chain and teaches you how to push the hit as far forward as correctness allows, because a hit at the CDN edge costs a fraction of a hit at Redis, and a hit at Redis costs a fraction of a hit at the database. The coalescing and jitter techniques from this lesson apply at every tier. But the multi tier world introduces a new class of problem: secrets and per user data must never be shared across users by a shared cache layer. Understanding when to declare a response private versus public, and what happens when you get that wrong, is the next rung on the ladder.


Part 14. Stampede Coalescing.

Cache stampede & coalescing.
When a hot cache key expires, every in flight request races to repopulate it, hammering the origin N times at once. Coalescing turns that thundering herd into a single origin call, with everyone else waiting for the same in flight Promise.

Intuition.

Picture a coffee shop where the espresso machine has a 10 second warm up. A hundred customers walk in at the same moment. Without a queue: everyone barges straight to the machine and fights over it, a hundred hands on one handle, all doing the same pointless warm up simultaneously. With a queue: the first person starts the machine, the other 99 wait behind them, and when it's ready they all get their coffee from that one run.

Your cache is the espresso machine. The warm up is the expensive origin fetch. The cache stampede is all 100 customers grabbing the handle. Coalescing is the queue: one request does the work, the others piggyback.

What's actually happening.

A cache stampede (also called a thundering herd) is a race condition. A popular cache key expires (TTL lapses or is evicted). At the instant of expiry, many concurrent requests all read the cache, all see a miss, and all proceed to the origin to repopulate it. Instead of one origin call, you get N, often overwhelming the origin exactly when it's already under load.

Three main mitigations exist:
Mutex / lock, the first misser acquires a lock and fetches; subsequent missers wait or return stale. Works, but adds lock management complexity and a stale serve window.
Request coalescing, the first misser starts a Promise; subsequent missers attach to the same Promise. Zero extra latency for the "winner", minimal overhead for waiters. Works within a single process (or single node with a shared lock in Redis).
Probabilistic early expiration (PER), each cache read has a small chance of early re fetch proportional to how close the TTL is to zero, spreading load smoothly instead of spiking at expiry. Good for stateless caches that can't coordinate.

This PoC demonstrates request coalescing because it's the most teachable: the mechanism is a single and the difference is immediately visible in origin call counts.

Walkthrough.

A Fastify backend (server.ts) holds two routes and a small Redis TTL cache (2 s so you can watch it expire in real time)., simulates one request. In stampede mode: read Redis becomes if miss, go straight to origin. In coalesce mode: read Redis becomes if miss, check inflight Map for an existing Promise becomes if one exists, await it (piggyback); otherwise start a new one, store it in inflight, and when it resolves write to Redis and delete from inflight. The TTL is 2 seconds so you can reload the demo tab and watch a fresh stampede., the demo's main button. It: (1) expires the cache key with DEL, (2) fires n concurrent in process requests with the same cache miss/origin logic, (3) returns an aggregate. With and, you'll see. With, you'll see, the other 9 are tagged coalesced.

fetchFromOrigin, a 200 ms artificial delay with an incrementing originCallCount. The number ticks up each genuine origin call; watching it with coalescing shows it grows by 1 per burst regardless of n.

Client (Demo.tsx). Two "Burst" buttons, one per mode. Each fires and streams the result into a side by side panel showing origin hits and a source breakdown. A bar chart at the bottom plots origin hits over the last 8 bursts: stampede bars go full height (n), coalesce bars sit at 1. The contrast is the whole lesson.

Edge cases in the coalescing implementation to notice:
The inflight entry is deleted after the Redis write completes, so a third concurrent misser either sees the in flight Promise or (if it arrives after resolution) a warm cache, no window where it starts a fresh fetch.
If Redis is down the server returns 503 with a helpful hint; the UI renders a service down banner instead of a broken experience.
The inflight Map is in process: in a multi replica deployment you'd need a Redis lock  instead, but the conceptual contract is identical.

Tools.
Fastify, the HTTP server; provides the, and routes; the schema first design keeps the server.ts concise.
ioredis, the Redis client; used here for GET, and DEL; also the store you'd use for a distributed mutex (SET key NX PX) in a multi replica deployment.
Redis (Docker), the TTL cache layer; its 2 s expiry is what triggers the stampede; will show you exactly which commands hit the server and how many during each burst., the in process coalescing store; the entire mechanism is 10 lines; no external dependency needed within one process.
Chrome DevTools becomes Network, watch the request's response body to see originHits jump from N to 1 as you switch modes; timing shows the parallel burst completing in 200 ms either way., stream every Redis command in real time; in stampede mode you'll see N GET misses then N SETs; in coalesce mode you'll see N GET misses but only 1 SET.
curl, quickly fire bursts from the terminal, readable JSON response shows the summary instantly.
Zod (implicit via Fastify body parsing), body shapes are kept simple here; the mode and n fields are validated inline; swap to explicit Zod schemas as the API grows.


Part 15. Multi Tier Trace.

L06, The Multi Tier Cache Chain.
Every non trivial system is not one cache but four: browser, CDN/edge, application cache, and database buffer pool, and the architect's job is to push the hit as far forward as correctness allows.

Tier: Intermediate Lesson handle: A four tier request path diagram annotated with each tier's scope, latency, and TTL, plus a classified allow list of which response classes are shared cacheable vs. private/never shared cached.

Intuition.

Picture an international airport. You land, and you need to get to the departure gate for your connecting flight. Between you and that gate are four checkpoints: the gate itself, the terminal security zone, the customs hall, and, at the outer edge, passport control at the border.

Every checkpoint has authority over a different population. The gate agent knows you specifically: your seat, your boarding pass, your meal preference. Terminal security sees everyone in your terminal. Customs sees everyone arriving from your flight. Border control sees every person entering the country.

Here is the key insight: you want clearance as close to your gate as possible. If the gate agent can wave you through, you never touch the other three queues. If customs can clear you, you skip border control but still walk through the terminal. Every checkpoint you skip is time saved, queue avoided, and pressure removed from the checkpoints behind you.

A cache chain works exactly the same way. The browser cache is your gate agent, it knows you personally, holds your session, and can answer without a single byte crossing the network. The CDN is customs, it knows the population of your region, can serve shared content without touching your data center, but must never touch anything that belongs to a specific person. Redis is the centralized arrivals hall, all your application servers share it, but it is still in your data center, not in a user's browser. The database buffer pool is border control, it can save you a disk read, but you had to make a network round trip to even get there.

Every tier exists because the tier in front of it sometimes can't answer. A miss at the browser means a network hop to the CDN. A miss at the CDN means a hop to your origin servers. A miss in Redis means a database query. A miss in the database buffer pool means a disk read. Each hop multiplies latency and load, and those costs compound across every user making every request.

The question is never "should I cache?" It is always "which tier should own this response, and what does a miss cost if I get the classification wrong?"

What's actually happening.

The four tiers, in order from user to origin.

Tier 1: The browser cache.

The browser cache is per user and zero network. When a response is stored here, the next request for the same URL never leaves the browser process. Latency is measured in microseconds because the cache is read from disk or memory on the user's own machine. There is no round trip, no TCP handshake, no TLS negotiation.

The browser respects HTTP caching headers (, ETag, ) to decide whether a cached copy is still fresh. When the copy is fresh, it is served immediately. When it is stale, the browser makes a conditional request with or; the server replies either with (serve your stale copy, it is still good) or a full with new content.

Scope: exactly one user, on exactly one device. Nothing stored in a browser cache is ever visible to another user. This is the only tier where it is safe, and correct, to store authenticated, personalized, per user data. A user's shopping cart page, their account settings, their private inbox, all fine in the browser cache under a directive.

Typical TTL range: seconds to hours for dynamic content; minutes to days for semi static assets; essentially forever (via content hashed filenames with in the millions of seconds) for truly immutable assets.

Tier 2: The CDN / edge cache.

A CDN (content delivery network) interposes hundreds or thousands of servers, called edge nodes, geographically close to users around the world. When a user's browser misses its own cache and makes a network request, that request typically hits an edge node rather than traveling all the way to your data center.

The CDN caches responses at the edge node level. Every user in the same region who requests the same URL hits the same cached response. This is the defining difference from the browser cache: the CDN is a shared tier. One cached copy serves millions of users.

This shared nature is both the CDN's superpower and its greatest danger. Because one copy serves everyone, you get extraordinary leverage: a CDN can absorb massive read traffic for a popular static asset without a single request reaching your origin. But because one copy serves everyone, a personalized or authenticated response stored at the CDN would serve that private data to a different user who happens to request the same URL. That is not a bug. That is a data breach.

The CDN respects to decide what is shareable and (or ) to decide what must not be cached at this tier. The directive is specifically designed for shared caches: it sets the TTL for CDN storage independently of the that governs the browser cache.

Typical TTL range: minutes to days for shared content; zero for private content.

Latency benefit over origin: from the edge to the user is typically low tens of milliseconds (depending on geography). A CDN hit avoids the much longer path to your data center.

Tier 3: The application cache (Redis or equivalent).

When the CDN misses, the request lands at your application servers. These servers are your compute, they run your code, evaluate your business logic, and sit in front of your database. Multiple application servers form a fleet, and they all share the same application cache, typically Redis running as a separate service.

Redis is an out of process, fleet wide cache. Unlike an in process cache that is per server and lost on restart, Redis lives independently of any single application server. Every server in your fleet reads from and writes to the same Redis instance (or cluster), so a cache population from one server is immediately available to all others.

This tier is where most backend engineers think of "the cache." You issue a Redis GET, miss, query the database, populate with SET and a TTL, and return the result. The next request, from any server in the fleet, hits Redis instead of the database.

Scope: fleet wide, not per user. Redis is a shared resource across your entire application. This means it can store per user data (keyed by user ID) safely, because the key includes the user identifier, different users get different keys, but it cannot be treated as a shared CDN style resource that serves one value to all users.

Typical TTL range: seconds to minutes for volatile data; hours for stable aggregates; no TTL (explicit invalidation) for data you own the write path for.

Latency: a Redis hit in the same data center is typically sub millisecond, much faster than a database query, even a fast indexed one, because there is no query parsing, no disk I/O, and no lock contention.

Tier 4: The database buffer pool (and query cache).

The database itself is not just raw disk. Every major relational database (Postgres, MySQL, SQL Server) maintains a buffer pool: a region of memory that holds recently read pages of data. When your application queries the database, the database first checks whether the relevant data pages are already in memory. If they are, the query completes without touching disk. If they are not, the database fetches the pages from disk into the buffer pool and returns the result.

This means the database is itself a cache, a cache of disk pages in RAM. A heavily used database with a well sized buffer pool can achieve very high page hit rates, serving most queries entirely from memory. You do not configure this cache directly; you size it (by allocating enough RAM for the buffer pool) and let the database's own LRU like eviction policy manage it.

Some databases also have a separate query cache, a cache of query results keyed by the exact SQL text and parameters. Query caches have a mixed reputation: they can be effective for read heavy workloads with repetitive queries, but they introduce overhead on every write (any write to a table invalidates all cached queries touching that table) and can become a bottleneck at high write rates. Many production systems run with the query cache disabled.

Scope: per database instance. The buffer pool is not shared across different database servers. If you run read replicas, each replica has its own buffer pool.

Latency: even a database query that hits the buffer pool entirely is slower than Redis, the query still has to travel over the network from application server to database server, be parsed, planned, and executed. A query that goes to disk can be orders of magnitude slower still.

The miss cascade: what happens when each tier fails.

This is the most important mental model for multi tier caching: a miss does not stop at the tier where it occurs. It falls through to the next tier, which either serves from its cache or falls through again.

Each step in the cascade is more expensive than the last, not just in raw latency but in origin load. A browser cache hit consumes zero server resources. A CDN hit consumes zero application server CPU and zero database load. A Redis hit avoids a database round trip. Only a full miss at every tier touches the disk, and at scale, that is the difference between a system that handles its traffic gracefully and one that buckles under load.

The architect's first principle: push the hit forward.

Given the cascade, the objective function is simple: push the cache hit as far forward as correctness allows.

"As far forward as correctness allows" is the important qualifier. You cannot push a personalized response into the CDN just to get a hit at tier 2 instead of tier 3, that would serve someone else's data to the wrong user. You can only promote a response to a shared tier if every user who could receive it is entitled to exactly that content.

This means classifying every response you serve:

Shared cacheable responses can live at the CDN. They are the same for every user who requests them. Examples:
A product listing page with no logged in state (no "Welcome, Ben" header, no user specific pricing).
A static JavaScript bundle.
A publicly readable blog post.
An API response returning public data, such as a list of all countries, or current exchange rates for a public widget.

Private responses must never enter a shared tier. They contain data that belongs to a specific user and must be keyed to that user alone. Examples:
A user's account page with their name, email, and billing status.
An API response that returns the authenticated user's order history.
Any response derived from session state, authentication tokens, or per user feature flags.
A page with a personalized "recommended for you" section even if the rest of the page is public.

The header is the contract that enforces this classification at the CDN tier. tells CDNs "you may cache this for an hour." tells CDNs "do not store this under any circumstances."

Where each tier fits on the scope latency TTL spectrum.

The hardest rule: never share cache per user data at a shared tier.

This deserves its own section because the failure mode is uniquely bad. Staleness is a correctness bug, a user sees yesterday's price instead of today's. A cross user leak is a security and privacy incident, user A sees user B's order history, account details, or private messages.

The mechanism of a cross user leak via caching is straightforward:
User A logs in. Their browser requests. The application server generates a personalized response that includes User A's name, balance, and recent activity.
A misconfigured header (or a missing directive, or an accidentally set public flag) allows the CDN to store this response.
User B, who happens to request from the same CDN edge node, receives User A's cached response.

This failure can happen without any breach of the authentication system. The database is secure. Redis is secure. The application code is correct. A single wrong cache header is sufficient to leak private data to a different authenticated user.

The fix is defensive classification:
Default to for any response that touches authenticated state.
Explicitly promote to public only for responses you have verified contain zero user specific data.
Use or as a backstop on shared tiers, this tells the CDN to include the cookie or authorization header in the cache key, so different users never get the same cache entry. (Though note: this destroys the sharing benefit, so the better fix is to split public and private content rather than relying on Vary alone.)

The workflow (copy this).

Use this workflow whenever you are reasoning about caching for a new endpoint or troubleshooting a caching related performance or correctness issue.

Step 1, Name the response
Write down the URL or endpoint in question. Note what it returns and whether the content is the same for every user or differs by authenticated identity.

Step 2, Classify it
Answer: "Is this response the same for every user who can legally receive it?"
Yes becomes candidate for shared caching (CDN tier allowed).
No becomes private; may only live in browser cache (keyed to this user's session) or application cache (keyed to the user's ID in Redis).

Step 3, Trace the request path through all four tiers
For each tier, ask:
Does a cached copy exist here? (Is there anything in the cache?)
Is it fresh? (Is the TTL still valid, or is the content still current?)
If yes to both: hit. Stop here. Record the hit tier, scope, and latency.
If no: miss. Move to the next tier.

Write down the full path for both the hit case and the full miss case.

Step 4, Annotate each tier with scope, latency, and TTL
For each tier in the path, note:
Scope: who shares this cached copy?
Latency: roughly how fast is a hit at this tier?
TTL: how long does a copy live here, and why did you choose that duration?

Step 5, Identify the furthest forward safe tier
Given your classification from Step 2, what is the earliest tier where this response can safely live?
Shared cacheable content: aim for the CDN tier. Verify the headers on the response actually permit CDN caching.
Private content: can the browser cache it? (Yes, with.) Can Redis cache it with a user scoped key? (Yes.) Can the CDN cache it? (No.)

Step 6, Check your TTLs for cascade consistency
If the CDN caches a response for 10 minutes and Redis caches the underlying data for 2 minutes, the CDN tier will serve stale data for up to 8 minutes after Redis has refreshed. Decide whether that is acceptable or whether you need the CDN TTL to be shorter than (or equal to) the origin TTL.

Step 7, Check your invalidation coverage
When the underlying data changes, which tiers need to be invalidated?
If you invalidate Redis but not the CDN, the CDN will continue serving the old version.
If you invalidate the CDN but not the browser caches, users with a live browser cached copy are unaffected until their TTL expires.
Write down the full invalidation chain for any event that changes this data.

Produce the artifact.

Your artifact for this lesson is a four tier trace diagram for a real or realistic endpoint from a system you work on or are studying. Fill in the template below.

Worked example, a typical e commerce scenario:

Pitfalls.

Pitfall 1: Caching a logged in response at the CDN
The tell: Your CDN's cache hit rate is suspiciously high on pages that "should be" user specific, OR users complain they see another person's name or account data. You discover the response has (or no at all, which some CDNs treat as cacheable by default).
Fix: Audit every response that touches authenticated state. Default to for all auth gated endpoints. Promote to public only after an explicit review. Never rely on "surely nobody would cache this", make the header unambiguous.

Pitfall 2: Double counting TTLs across tiers
The tell: You set a 10 minute TTL in Redis and a 60 minute TTL at the CDN. After a price change, Redis reflects the new price almost immediately, but users see the old price for up to an hour. You assumed that updating Redis would propagate forward.
Fix: Think of multi tier TTLs as additive in the worst case. If the CDN can serve a stale response for 60 minutes after Redis updates, the user visible staleness window is up to 60 minutes, not 10. Either make the CDN TTL shorter than the Redis TTL, or implement CDN cache purging on data change so the CDN entry is explicitly invalidated rather than just aged out.

Pitfall 3: Assuming Redis is the only cache
The tell: You've carefully tuned Redis TTLs and invalidation logic, but the system still occasionally serves stale data or exhibits unexpectedly low latency on warm queries. You forgot the browser cache (responses that are still fresh in the user's browser will never hit Redis) and the DB buffer pool (your "slow" DB queries are actually fast because the pages are hot in memory, masking the need for Redis in the first place).
Fix: Trace the actual request path end to end, not just the Redis to DB segment. Use your browser's DevTools Network tab to see which responses are being served from browser cache. Use or equivalent in your database to see whether queries are hitting disk or memory.

Pitfall 4: Forgetting the database buffer pool exists
The tell: You remove Redis from the stack as an "unnecessary complexity," and performance stays acceptable, until load increases and it collapses. The buffer pool was masking the need for Redis, but it cannot absorb the write amplification of thousands of concurrent application server connections, each issuing the same query.
Fix: The buffer pool is not a substitute for an application cache. It saves disk I/O within the database, but every Redis miss still generates a network round trip from app server to database, a query parse, a lock acquisition, and a result serialization. Redis moves that work entirely outside the DB. Keep both.

Pitfall 5: Invalidating one tier but not the ones in front of it
The tell: You trigger a cache invalidation in Redis when a product price changes. The database now returns the new price. But users still see the old price for minutes. The CDN is still serving a stale cached response that was populated before your invalidation.
Fix: Invalidation must cascade forward, not just touch the tier closest to the origin. Whenever you write new data, invalidate or purge every tier that may hold a cached representation: CDN purge API call, Redis DEL or key expiry, and optionally a short browser cache TTL so browsers do not hold stale copies beyond a brief window. The order matters: invalidate the outermost tier first so no new edge cached responses are written while you're clearing the inner tiers.

Pitfall 6: Using as a security substitute
The tell: You have a CDN cached endpoint and you add because you realize some users are logged in when they hit it. You assume this is safe. But high cardinality variation on Cookie values means every unique cookie generates a distinct cache entry, effectively destroying CDN cacheability, without actually guaranteeing that two different users with different auth cookies cannot get cached responses intended for each other (depending on CDN implementation and cache key handling).
Fix: is not a security boundary. If a response contains per user data, the correct answer is, do not cache it at the CDN at all. Restructure your pages to separate the public shell (CDN cacheable) from the personalized fragment (fetched separately per user) rather than trying to make one mixed response safe for shared caching.

Terms used.
Multi tier caching: The architecture in which a request passes through a sequence of independent caches (browser, CDN, application cache, database buffer pool), each with different scope and latency, before reaching the origin.
Browser cache: A per user, per device cache maintained by the web browser. Zero network for cache hits. Governed by HTTP headers. Scope: exactly one user.
CDN (content delivery network): A distributed network of edge servers geographically close to users that cache responses from your origin. Scope: all users who route through the same edge node. A shared tier.
Edge cache: The cache layer within a CDN. Each edge node maintains its own cache. A CDN hit means the edge node served the response without reaching your origin servers.
Application cache: A cache shared across your entire application fleet, typically implemented with Redis or a similar key/value store. All application servers read from and write to the same cache. Scope: fleet wide.
Database buffer pool: A region of RAM inside the database process that holds recently read data pages from disk. Effectively a disk access cache managed by the database itself. Scope: one database instance.
Query cache: A separate database level cache that stores the results of entire queries keyed by SQL text. Less commonly used than the buffer pool; often disabled in write heavy workloads.
Scope: The population of users or servers that share a single cached copy. Browser: one user. CDN: one region's users. Redis: entire fleet. DB buffer: one DB instance.
Shared cache: Any cache whose entries are visible to more than one user. CDN edge caches and Redis are shared caches. Browser caches are not.
Private (Cache Control directive): Instructs shared caches (CDN, proxies) that a response must not be stored by them. The response may only be cached in the browser (one user's private cache).
Public (Cache Control directive): Explicitly permits shared caches to store the response. Required for CDN caching to be intentional rather than accidental.
Cross user leak: A security and privacy incident in which a cached copy of one user's private response is served to a different user. The canonical worst case caching failure.
Origin: The authoritative source of data, typically your application servers and database. A request reaches the origin only after missing every cache tier.
TTL (time to live): The duration for which a cached copy is considered fresh. After expiry, the cache must revalidate or re fetch.
Cache hit: A request that is served from a cache without reaching the next tier or the origin.
Cache miss: A request for which no fresh cached copy exists, requiring a fallback to the next tier.
s maxage: A directive that sets the TTL specifically for shared caches (CDN, proxies), independently of which governs browser caches.
Invalidation: The act of explicitly marking a cached entry as stale or removing it, rather than waiting for its TTL to expire.
Miss cascade: The phenomenon in which a cache miss at one tier triggers a lookup at the next tier, and so on, until the origin is reached or a hit is found.

Going deeper.

Read:
The HTTP/1.1 caching specification (RFC 9111) is the authoritative reference for semantics, Vary, and conditional requests. Even a skim of the relevant sections builds a clearer mental model than most tutorials.
Your CDN provider's documentation on cache key configuration, purge APIs, and the distinction between edge TTL and browser TTL. Different CDNs use different conventions (, etc.) that override or supplement.

Practice:
Pick a production or staging endpoint you work with. Use your browser's DevTools Network panel to identify which tier served the response (look for Age, or similar headers). Trace the full request path and annotate each tier's hit/miss status.
Deliberately misconfigure a test endpoint with and verify in your CDN dashboard that personalized content would be cached. Then correct it. Seeing the failure mode in a safe environment cements the intuition.
Instrument your application to log the Redis cache hit rate per endpoint. Find the five endpoints with the lowest hit rate and reason about whether they are missing because of TTL design, key cardinality, or write invalidation gaps.

Bridge to Rung 7, Read your writes:
You now understand that a multi tier cache chain introduces multiple independent staleness windows, each governed by a different TTL and invalidation mechanism. Rung 7 explores a specific and particularly frustrating failure mode that emerges directly from this architecture: a user's own write becomes invisible to them.

When a user updates their profile and then immediately navigates to view it, the updated data exists in the database, has been invalidated in Redis, and yet the user sees their old profile. Why? Because their request hit a replica database (which hasn't yet replicated the write), or because a cache at some tier still holds the pre write version, or because post write routing sent them to a different application server that hadn't yet seen the invalidation signal.

This is the read your writes consistency problem. It is not an edge case, it is the default failure mode of any system that combines caches with replication. Rung 7 maps this problem onto the consistency spectrum, introduces the tools for fixing it (post write primary routing, synchronous invalidation, sticky sessions), and teaches you how to choose the right fix based on how much of the caching benefit you are willing to sacrifice for stronger consistency guarantees.


Part 16. Multi Tier Trace.

Multi tier caching.
Every non trivial system has more than one cache, and they each play a different role. Understanding which tier wins, and what happens when each one misses, is what separates a system that scales from one that silently underperforms.

Intuition.

Picture four security checkpoints at an airport, ordered from your gate to the outside world. Each checkpoint can say "you're fine, go through", but only the last one (border control) does the actual verification work. You want to be cleared as close to your gate as possible.

The tiers are:
Browser cache, your gate. Response is already on your machine. Zero latency, zero network.
CDN / edge, a checkpoint in the same city. A few milliseconds. Your request never crosses an ocean.
App cache (Redis), a checkpoint in the same data center. 1, 5 ms. Your request never touched a disk.
Database, border control. Does the real work, costs 50, 200 ms per round trip.

Every tier that succeeds saves everything behind it from doing any work.

What's actually happening.

When a request arrives, each tier is checked in order. If a tier has a valid, unexpired copy of the data (a hit), it returns immediately and stops the chain. If not (a miss), the request falls through to the next tier.

Browser cache is controlled by the response header. The browser stores the response body and serves it directly from memory on repeat requests, no TCP connection, no DNS lookup, zero bytes over the wire. means "serve this for 30 seconds without asking."

CDN (shared proxy cache) is controlled by. is specifically for shared caches (CDNs, reverse proxies), is for private caches (browsers). A CDN node at the edge caches the response from your origin and serves it to every user nearby. Once your origin has answered one CDN node, thousands of users can be served from that node with 1 ms latency. tells the CDN to serve a stale copy while fetching a fresh one in the background, near zero perceived latency even on TTL expiry.

App cache (Redis) sits between your application server and the database. On a miss, the app queries the DB, stores the result in Redis with, and returns it. On the next request, succeeds in 1 ms and the DB is never touched. This is cache aside (a.k.a. lazy loading): the app checks the cache first, and populates it on a miss. TTL expiry is the natural invalidation path; explicit is deliberate invalidation.

Database is the source of truth. All tiers are read through projections of it. A DB miss means 50, 200 ms of I/O and compute. The entire tier stack exists to avoid this path for traffic that can tolerate bounded staleness.

The key tradeoff at every tier is TTL vs consistency. A long TTL means fewer DB hits but more staleness, a write to the DB won't be seen by cached clients until their TTL expires. Shorter TTL means fresher data but more origin load. The right TTL depends on how stale data is acceptable for your use case.

Walkthrough.

A Fastify server (server.ts) owns the CDN and app tiers. The browser tier is simulated in the React client (Demo.tsx). The "database" is a, just enough latency to feel real.

Server, route

Accepts id, appTtl, cdnTtl, and bypassApp query params. Logic:
If bypassApp is false, check Redis.
On app hit: return immediately with and the TTL remaining.
On app miss: call (120 ms delay), store in Redis with, return with.
Always set, this is the CDN and browser tier instruction baked right into the HTTP response.
The response header lets any intermediate proxy (or DevTools) know which tier served the origin's copy.

Server, route

calls. This is deliberate invalidation: you call it right after a write so the next fetch gets fresh data instead of serving the old cached copy. The client also clears the browser tier entry for completeness.

Server, route

Returns all live Redis keys with their TTLs. The right side panel polls this every 2 seconds so you can watch TTL counts down in real time.

Client, browser tier simulation

browserCache is a module level variable. Before every fetch, checks if there is a non expired entry. If yes, the whole server request is skipped and the tier waterfall shows "Browser HIT, 0 ms." After every successful server fetch, browserCacheStore saves the result keyed on id with an expiry of browserTtl seconds. This mirrors exactly what a real browser HTTP cache does, just implemented in JavaScript instead of the browser's network stack.

The tier waterfall UI

Shows four rows: Browser becomes CDN becomes App becomes DB. Rows before the resolved tier show "MISS", the resolved tier shows "HIT yes ", rows after are greyed out (never reached). Watch it shift left as the system warms up (first request resolves at DB; second at Browser) and shift right as TTLs expire.

Try these sequences:
Fetch "alpha" twice quickly, second resolves at Browser (0 ms).
Wait for browserTtl to expire, fetch again, resolves at App or CDN.
Click "Evict from all tiers", next fetch must go to DB (120 ms).
Check "Bypass app tier" and fetch, forces DB every time regardless of Redis state. Watch latency jump.
Set App TTL to 5s, wait, watch it resolve at DB again, that's TTL based expiry in action.

Tools.
ioredis, the Redis client for Node.js; use GET/ for cache aside, DEL for eviction, to enumerate live entries. In production, swap KEYS for SCAN to avoid blocking the event loop.
Fastify, the HTTP server; sets headers via, which CDNs and browsers act on automatically.
Zod, validates and coerces query params (appTtl, cdnTtl) with so string query params become typed integers without manual conversion.
header, the CDN and browser tier contract. = browser TTL; = CDN TTL; = serve stale while refreshing. Read RFC 7234 if you need the full grammar.
Chrome DevTools becomes Network tab, inspect the and response headers. The "from disk cache" / "from memory cache" labels on repeated requests are the browser tier showing you it worked.
(or ), lists all cached entries; shows TTL remaining; evicts manually. Fastest way to inspect the app tier without the UI.
curl, to see the raw response headers including and printed in the output.
Cloudflare / CloudFront analytics, in production, the "Cache Hit Rate" dashboard metric tells you what fraction of requests your CDN absorbed. Aim for 95% on static or slow changing content.


Part 17. Read Your Writes.

L07, Read Your Writes & Consistency Under Caching.
Your own save should never vanish from your own screen: a cache sitting in front of a replica can return the pre write value to the very user who just wrote it, and no data was lost, no bug was introduced, yet the experience is completely broken.

Tier: Advanced Lesson handle: A reproduction of a read your writes violation (cache or replica serving the pre write value to the writer), a working fix using either post write primary routing or synchronous invalidation, and a written placement on the strong vs eventual consistency spectrum.

Intuition.

Imagine you spend twenty minutes writing a long comment on a shared document, hit Save, and then immediately scroll back to the top to re read it. The comment is gone. You scroll down. Still gone. You refresh. There it is.

What just happened? Your save went to the primary database, which accepted it, confirmed it, and began replicating it to the read replicas. The round trip back to you said "saved." But the moment you scrolled back up, your read request hit a CDN edge or an application layer Redis cache or a read replica, and that copy had not yet received the write. You got handed the old version of the document. Your own words, erased from your own view, for a few hundred milliseconds or a few seconds or, in a poorly designed system, several minutes.

This is the read your writes violation. The data is safe. The replication will converge. No information was destroyed. And yet you, sitting at your keyboard, experienced your write disappearing. That experience corrodes trust in a product faster than almost any other failure, because it mimics the most frightening thing a user can imagine: the system silently losing their work.

The analogy that makes this visceral: you edit a Google Doc on your laptop, close the lid, open the doc on your phone thirty seconds later, and see yesterday's version. The laptop write reached Google's primary store. Your phone opened a CDN served snapshot that hadn't been refreshed yet. From the doc's perspective, everything is fine. From your phone's perspective, your changes never happened. The laptop and the phone are reading from different points on the replication timeline.

This lesson is about understanding exactly why that gap exists, what it costs you, and how to close it surgically, without throwing away the cache that was giving you cheap, fast reads for everyone else.

What's Actually Happening.

The consistency spectrum.

"Consistency" in distributed systems is not a binary. It sits on a spectrum, and different points on that spectrum make different promises to the caller.

At the strong consistency end, every read reflects the most recent acknowledged write, always, for every caller, everywhere in the cluster. Achieving this requires that every read consult the authoritative source (or that writes block until all readers are synchronized), which is expensive and slow. A single node relational database with no read replicas and no cache lives at this end: you write to it, you read from it, and the two operations see the same row.

At the eventual consistency end, a write is accepted and will propagate to all replicas and caches, but there is a window, potentially seconds, potentially longer, during which different readers see different values. The system promises convergence, not immediacy. Most large scale read replicas, CDN caches, and Redis instances sitting in front of a primary database sit somewhere toward this end.

In between there are named points: read your writes consistency (a weaker guarantee than strong, but stronger than pure eventual) promises only that a given user always sees their own writes, not that they see every other user's writes immediately. Monotonic read consistency promises that if you saw value V, you will never subsequently see a value older than V. Causal consistency promises that operations with a happens before relationship appear in that order. These graduated guarantees let you pick the minimum strength you actually need, and pay for it rather than defaulting to the expensive full strong option.

Why a cache over a replica widens the staleness window.

Without caching, replica lag is the only source of read your writes violations: you write to the primary, and before the write propagates to the replica, you read from the replica and see the old value. In many systems replica lag is tens of milliseconds, uncomfortable but usually brief.

Add a cache in front of the replica (or in front of the primary, but keyed on the replica's data) and you have compounded the problem. Now the staleness window is not just "how long before the replica catches up", it is "how long before the replica catches up AND the cache entry expires or is explicitly invalidated." If your Redis TTL is five minutes and replication lag is fifty milliseconds, a user can see their pre write value for the full five minutes, even though the replica itself converged fifty milliseconds after the write.

The cache amplified the replica lag into a user facing staleness window that is orders of magnitude longer.

Here is the exact sequence of events that produces a violation:

The replica was fine after one millisecond. The cache held the lie for five minutes.

Why it feels like a bug even when it is "working as designed".

When engineers first encounter a read your writes violation in production, the common instinct is to blame the replication: "the replica is lagging." But if you add a cache without updating its invalidation logic, the replica can be perfectly in sync and the violation persists because the cache entry is still live.

This is the insidious part. Every component is doing exactly what it was designed to do:
The primary database accepted the write and replicated it correctly.
The replica applied the replication event at normal speed.
The cache is serving a value that was valid when it was written, under its normal TTL, saving origin load for the thousands of other users reading the same record.

No component has a bug. The system level contract, however, was never defined or enforced. Nobody decided what consistency guarantee the read path should make to the writer.

The two main fix strategies.

There are two fundamentally different approaches to fixing a read your writes violation under caching. They sit at different points on the effort vs correctness axis and protect different populations.

Fix 1, Session pinning (post write primary routing).

After a user writes, for a bounded window, route that user's reads directly to the primary (or bypass the cache layer entirely). Everyone else continues to get cheap cached reads. The writer gets strong consistency; the crowd gets eventual consistency.

This is sometimes called a sticky read or a write token. The implementation typically looks like this:
When a write completes, set a short lived flag in the user's session or in a per user metadata store: "this user wrote at timestamp T; route their reads to primary until T + N seconds."
On every read request, check that flag. If set and within the window, bypass the cache and query the primary directly.
After the window expires, the user's reads return to the normal cache first path.

The window should be at least as long as your worst case replication lag plus some safety margin. For most well tuned replica configurations this is a few seconds; in a cross region setup it might be tens of seconds.

Session pinning is cheap when writes are infrequent relative to reads (which is almost always true). A user saves a document every few minutes; they read dozens of times per minute. The pinning window affects perhaps one or two reads per save event.

The cost is architectural complexity: you need a place to store the per user write token (the user's session is natural if you have one; a per user Redis key with a short TTL also works), and your read routing layer needs to consult it. In a microservices architecture this may mean passing the token downstream as a header and having each service that touches the cache honor it.

Fix 2, Synchronous invalidation (or write through).

Rather than changing where the writer's reads go, change what happens during the write: before (or as part of) acknowledging the write, evict or update the relevant cache entries. When the writer's next read comes in, the cache is empty (or fresh), so it misses through to the replica or primary and fetches the new value.

Synchronous invalidation means the write handler calls before returning 200 to the client. The next read is a cache miss, hits the data store, and repopulates with the current value.

Write through means the write handler both writes to the primary and writes the new value into the cache atomically (or as close to atomically as your system allows). The next read hits the cache and finds the fresh value directly.

Synchronous invalidation is simpler and safer than write through. Write through requires that the cache entry and the database row stay in sync even if the write partially fails, which introduces its own consistency hazards. Invalidation avoids that: you are not trying to put a value in the cache, only to remove a stale one. A miss is always safe; a stale hit is the thing you are trying to prevent.

The cost of synchronous invalidation: you have coupled your write path to your cache topology. The service handling the write must know which cache keys are affected by which writes. For simple, narrow writes ("update record R" evicts "record:R") this is easy. For wide, denormalized writes ("update user profile" that affects cache keys in the user service, the feed service, the notification service, and the search index) this becomes a fan out problem that compounds with each service boundary.

This is not a reason to avoid synchronous invalidation, it is a reason to design your cache key schema carefully and document it. The discipline of writing down "a write to table X evicts keys in pattern Y" is the same discipline that makes a caching layer maintainable.

Which fix to choose.

The two strategies are not mutually exclusive. They protect different populations and have different coupling costs.

For most user facing write flows, session pinning is the right default: it is cheap, it is targeted, and it does not require the write path to know about cache topology. For records that other users also need to see fresh (a leaderboard update, a status change, a shared document's latest version), synchronous invalidation or write through is also necessary, the consistency guarantee is owed to more than just the writer.

A mature caching strategy often uses both: invalidate on write (for wide freshness) and pin the writer's session as a belt and suspenders fallback for the window between invalidation and re population.

Placing these fixes on the consistency spectrum.

It helps to be explicit about what guarantee you are actually providing after each fix.

No fix: eventual consistency. Reads converge to the written value after TTL expiry. The writer may see their pre write value for the full TTL window.

Session pinning only: read your writes consistency for the writer. Other users still get eventual consistency. The writer's session sees the new value immediately; everyone else sees it after TTL expiry or invalidation.

Synchronous invalidation only: approaching strong consistency for the writer's own key. The cache is evicted before the write is acknowledged, so the next read (by anyone) repopulates fresh from the data store. This is not full strong consistency, there is still a narrow window between the eviction and the re population where two concurrent readers could race, but it is practically indistinguishable from strong for most workloads.

Synchronous invalidation + session pinning: belt and suspenders. Writer gets read your writes via both pinning and fresh cache; other readers get near strong for the affected key.

Write through: the cache is the source of truth for the next read window. Approaches strong consistency but introduces its own consistency hazards if the write or the cache write fails halfway.

None of these approaches gives you true global strong consistency across all keys for all readers. For that, you would need to remove the cache from the read path entirely, which defeats the purpose. The discipline of Rung 7 is being precise about which users you owe which consistency guarantee, and implementing the minimum mechanism to fulfill that promise.

Replication lag is not zero, and clocks are not synchronized.

Two dangerous assumptions hide in systems that never had to confront read your writes violations at scale.

Assumption 1: replica lag is negligible. In a single datacenter setup with a healthy replica, lag is typically milliseconds. But under write bursts, under replica catch up after a failover, or across datacenters, lag can stretch to seconds or longer. A session pinning window of "two seconds" that was designed for a local replica may be dangerously short for a cross region replica. Measure p99 replication lag under load, not just the average.

Assumption 2: the writer's clock matches the replica's applied through timestamp. If your session pinning uses wall clock time ("route to primary until now + 5 seconds"), you are relying on the clocks of the application server and the replica being synchronized. In distributed systems they may drift. Using a logical timestamp (a monotonically increasing sequence number from the primary, attached to the write acknowledgment, compared against the replica's applied through sequence number) is more reliable than wall clock duration, but also more complex to implement.

For most application layer session pinning, wall clock with a generous safety margin is fine. For systems where correctness matters more than simplicity (financial records, medical data, audit logs), invest in logical timestamps.

The Workflow (copy this).

Use this workflow to reproduce a read your writes violation in a controlled environment, choose and apply a fix, verify the writer now sees their own write, and document your placement on the consistency spectrum.

Step 1: Reproduce the violation.
Set up a minimal environment where a write goes to a primary data store and reads are served from a cache with a non trivial TTL. Confirm the cache is populated with the pre write value. Submit a write. Immediately read the same key from the cache. Observe the pre write value being returned. Record the exact sequence of events (what was written, when, what was read, when).

Step 2: Characterize the staleness window.
Measure: how long does the violation persist? This is. For a fresh cache entry on a fast replica, this is approximately the TTL. Document this number. It is the user facing cost of the current design.

Step 3: Decide which consistency guarantee you owe.
Answer these questions in writing:
Who needs to see this write immediately, only the writer, or all users?
How long is an acceptable staleness window for non writers?
Is this a user trust critical field (the user just saved their own data) or a derived/aggregated field?

Step 4: Choose your fix strategy.
If only the writer needs immediate freshness: implement session pinning.
If all readers need freshness after a write: implement synchronous invalidation.
If both: implement both.

Step 5: Implement session pinning (if chosen).
On write acknowledgment, record a "wrote at" marker in the user's session (or a per user short TTL Redis key). On every read for that user within the pinning window, bypass the cache and read from the primary. Expire the marker after.

Step 6: Implement synchronous invalidation (if chosen).
In the write handler, after the primary write succeeds and before returning to the caller, call. Document which cache keys are invalidated by which write operations. Test that the eviction call is in the write transaction's success path, not a background job.

Step 7: Verify the fix.
Repeat Step 1. The writer should now see their new value on the very next read. If using session pinning, confirm that other users (with no write token) still get the cache served value until TTL expiry or invalidation.

Step 8: Write your spectrum placement.
In your architecture notes, record: "After this write, the writer sees their value with read your writes / near strong consistency. Other users see the updated value within N seconds / on next cache miss / immediately after invalidation. This is acceptable because rationale."

Produce the Artifact.

Your artifact for this lesson is a three part document. It does not need to be code, it can be prose, pseudocode, or a combination. The goal is to show the violation and the fix clearly enough that another engineer could reproduce both.

Pitfalls.

Pitfall 1: Pinning the session forever.
The tell: session pinning logic that sets a "route to primary" flag but never clears it, because "we want to be safe." Every user who ever writes gets permanently routed to the primary. Cache hit rate collapses. The primary takes on all read load. You have defeated the entire purpose of the cache.
Fix: pin for a bounded, measured window, specifically. Measure actual replica lag under load (not just average lag, but p99 under write burst). Set the window to that. Expire the flag. Monitor it.

Pitfall 2: Invalidating the wrong key, so the stale entry survives.
The tell: you add cache invalidation to the write handler, re test the violation, and the user still sees their pre write value. You check Redis and the stale entry is still there. The invalidation was calling but the cache key was actually namespaced as or hashed differently.
Fix: write a test that confirms the specific key being invalidated in the write handler is exactly the key being read in the read handler. Print both keys. They must be identical strings. Key generation should live in a single shared function, not be re derived independently in each code path.

Pitfall 3: Assuming replica lag is negligible.
The tell: you set a pinning window of 500ms "because the replica is always fast," and then users start reporting read your writes violations in production after a replica failover, or during a write burst, when lag spikes to several seconds.
Fix: measure p99 replication lag under your worst expected write load, not just in a quiet environment. Make the pinning window configurable and set it conservatively. Add a monitoring alert if replication lag exceeds your window, because at that point your read your writes guarantee is silently broken.

Pitfall 4: Fixing the writer's view but not other users who also need freshness.
The tell: you implement session pinning and close the bug ticket. Three weeks later a new incident arrives: a user changes their account permissions from "admin" to "viewer," but their colleague (a different user, no write token) still sees the admin badge for five minutes because the cache entry for "user permissions" has a five minute TTL and was never invalidated.
Fix: distinguish between consistency guarantees owed to the writer and to all readers. Permissions, account status, security relevant fields, these often require synchronous invalidation for all readers, not just pinning for the writer. Session pinning is not a complete answer for data that affects other users' behavior.

Pitfall 5: Clock skew breaking the session pinning window.
The tell: you implement "route to primary for 5 seconds after write," using wall clock time on the application server. In a distributed deployment, application servers have slightly different system clocks. The server that handled the write timestamps the token at T; the server that handles the next read sees the token and computes "T + 5s" using its own clock, which is 3 seconds ahead. The window appears to have already expired. The reader gets the cached stale value.
Fix: use a consistent time source (NTP synchronized clocks are usually sufficient for windows of several seconds; for tighter windows, use a monotonic sequence number from the write acknowledgment). If the system is single region with a single app server cluster, clock skew is rarely a problem. If it is multi region or multi datacenter, budget for it.

Pitfall 6: Invalidating in a background job, not in the write path.
The tell: the write handler enqueues a "invalidate cache for record R" job and returns 200. The job runs asynchronously, typically within a second, fast enough that it looks fine in testing, but under queue backlog or worker failure, the job can be delayed minutes or fail silently.
Fix: synchronous invalidation must be synchronous. The cache.delete call must be in the write path, before the 200 is returned. If the cache delete fails, decide whether that should fail the write or log and continue (for most use cases, log and continue is fine, a stale cache is bad but not catastrophic, but make that decision explicitly, not accidentally).

Terms Used.
Read your writes consistency: A consistency guarantee stating that after a user performs a write, all subsequent reads by that same user will reflect that write. Does not guarantee that other users see the write immediately.
Consistency spectrum: The range from strong consistency (every read reflects the latest write, globally) to eventual consistency (reads will converge to the latest write, but may temporarily return older values). Named intermediate points include read your writes, monotonic reads, and causal consistency.
Strong consistency: A guarantee that any read, by any user, immediately reflects the most recent acknowledged write. Requires all reads to consult the authoritative source or for writes to block until all copies are synchronized.
Eventual consistency: A guarantee that all replicas and caches will converge to the same value given sufficient time and the absence of new writes, but no bound is placed on when that convergence happens.
Replica: A copy of a database that receives changes asynchronously from the primary. Read replicas offload read traffic from the primary but may be behind by some amount of replication lag.
Replication lag: The time delay between a write being acknowledged on the primary and that write being applied on a replica. Under normal conditions this is milliseconds; under load or across regions it can be seconds.
Session pinning: A strategy where, after a user writes, that user's subsequent reads are routed directly to the primary (or bypass the cache) for a bounded window, ensuring read your writes consistency for the writer without changing the read path for other users.
Synchronous invalidation: A strategy where the write handler evicts the relevant cache entries before acknowledging the write to the caller. The next read for any user on those keys will be a cache miss, hitting the data store fresh.
Write through: A cache population strategy where a write operation simultaneously updates both the primary data store and the cache, so the cache always holds the current value. More complex than invalidation; introduces risks if the two writes are not atomic.
Staleness: The condition of a cache entry holding a value that no longer matches the current value in the source of truth. A stale entry is not incorrect at the time it was cached, it has since been invalidated by a write.
Read path: The sequence of components consulted when handling a read request, typically: cache check becomes on miss, data store read becomes cache populate becomes return value.
Write path: The sequence of operations executed when handling a write request, typically: validate becomes write to primary becomes (optionally) invalidate cache becomes acknowledge.
Origin: The authoritative data store that the cache is in front of, typically a primary database or a service that owns the data.
Cache miss: A cache lookup that finds no entry (or an expired entry) for the requested key, requiring the system to fetch the value from the origin.
TTL (time to live): The duration for which a cache entry is considered valid. After expiry, the next read is a cache miss and the entry is repopulated fresh.
Invalidation: The act of removing or marking as invalid a cache entry, so that the next read for that key will fetch a fresh value from the origin rather than returning the stale cached value.
Consistency: In the context of caching and distributed systems, the degree to which all readers of a piece of data see the same, current value. A highly consistent system offers fewer opportunities for readers to see stale data.

Going Deeper.

Read:
The original description of read your writes consistency and the other session guarantees appears in Bayou era distributed systems literature. "Dynamo: Amazon's Highly Available Key Value Store" (SOSP 2007) gives a production account of the tradeoff between availability and consistency that underlies these decisions, worth reading even though the system is specific, because the framing is general.
Pat Helland's "Immutability Changes Everything" discusses why event based invalidation (which appears in Rung 8) is a more natural fit for eventual consistency systems than TTL based expiry.

Practice:
Build the reproduction described in the artifact section against a local Postgres instance with a standby replica and a Redis cache. Measure the actual staleness window. Then implement session pinning (a short TTL Redis key per user, consulted at read time) and verify the window closes for the writer.
Try implementing synchronous invalidation for the same key. Now remove the session pinning. Does the writer still see their write immediately? Why or why not? (Hint: there is a window between eviction and re population.)
Intentionally break the invalidation by using a different key name in the write handler versus the read handler. Observe that the stale entry survives. Fix it.

Bridge to Rung 8, Cold start safety and tag based invalidation:
Rung 7 addressed what happens when a hot, populated cache returns the wrong value to the writer. Rung 8 addresses the complementary problem: what happens when the cache is completely empty, after a deployment, a flush, or a cache cluster failure, and every key is cold simultaneously. The stampede problem from Rung 5 returns, but now it is not one expired key, it is every key at once. Rung 8 also introduces tag based invalidation: rather than enumerating specific cache keys in the write handler (which breaks down when a single write affects dozens of keys across services), you tag cache entries at write time and evict entire tag groups with a single operation. These two problems, cold start safety and precise fan out invalidation, are the advanced invalidation problems that follow naturally from the correctness work in Rung 7.


Part 18. Read Your Writes.

Read your writes consistency.
After you save something, you should always see your own change, but a cache sitting in front of a replica can hand you back the old version, erasing your write from your perspective.

Intuition.

Imagine editing a Google Doc on your laptop, then immediately opening it on your phone and seeing yesterday's version. You know you hit Save. What happened? Your write went to Google's primary data center. Your phone read from a nearby replica that hadn't synced yet. The replica is "eventual", it will catch up, but in that half second window you got a lie.

That's a read your writes violation: a user can't see their own mutation because their subsequent read landed on a stale copy. It feels like a bug even when everything is technically working.

What's actually happening.

Modern systems scale reads by adding replicas. A primary accepts all writes. One or more replicas stream those writes asynchronously, with a small lag (anywhere from a few milliseconds to a few seconds under load). A cache in front of the replica makes this worse: the cache key is stale, and every read hits the cache before anyone notices the replica hasn't caught up.

The core asymmetry:

Read your writes is one of four consistency levels you can choose:
Eventual: writes eventually appear everywhere, no timing guarantee.
Read your writes (session consistency): you always see your own writes; other users' writes may still lag.
Monotonic reads: you never see a version older than one you've already seen.
Strong: every read reflects every prior write, regardless of who wrote it.

The standard fix for read your writes is session pinning: when you write, record the fact in a session token. While the token is live, route that session's reads to the primary. Once enough time has passed (replica catch up window), reads revert to the replica and the token expires.

Alternative fixes: use a DB replication lag metric and stall the read until the replica is current (PostgreSQL's pg last wal receive lsn); or, on supported databases, use a read after write LSN: pass the write's log sequence number to the replica and have the replica wait until it has applied it before serving the read.

Walkthrough.

The server (server.ts) simulates a primary (Postgres) + a replica modelled by a Redis cache with a configurable TTL, the TTL is the replication lag. When Docker services are down, both fall back to in memory maps so the demo still runs.

The violation path:
Client writes to. Server writes to primary and deletes the cache key.
Client immediately reads. Server checks the cache, it's a miss (we just deleted it), so it re fetches from primary, but stores the result with TTL = replicaLagMs. Reads now hit the cached stale snapshot for the duration of that TTL.
If the client fires the read while the old key is still in cache (write didn't delete it in time, or a concurrent reader refreshed it), they see even though the write created. That's the violation.

In practice the violation is more pronounced when many clients share the cache: one client's stale read repopulates the cache key with old data, meaning the next read by the writer also sees the stale version.

The fix path ( + ):
Client writes with. After the DB write, the server calls, recording in a Map.
Client reads with. Server calls: if the pin is active, it bypasses the replica/cache entirely and goes straight to readPrimary. The profile is always at the latest version.
After 3 seconds the pin expires automatically. Future reads revert to the replica, by that point the replica has almost certainly applied the write.

The lag slider lets you exaggerate the window (try 2000ms) to make the violation obvious without race conditions. Set it high, click "Write becomes Read (broken)", and watch the log show returning a lower version number immediately after a write.

The event log color codes each entry:
Violet = write operation.
Sky/amber = read from replica or cache, amber means stale is possible.
Emerald = read from primary, always fresh.
pinned badge = the session pin was active for this read.

Tools.
Fastify, HTTP server; each route (, ) is a thin handler that delegates to readPrimary / readReplica / writeProfile.
ioredis, Redis client used as the replica proxy; GET / / DEL are the three operations that model cache freshness.
pg (node postgres), Postgres client for the primary; Pool.query with an upsert keeps the demo stateless across resets.
Zod, validates request bodies and query strings; the type narrowing means handlers never touch unvalidated input.
Redis CLI, inspect live cache state: tells you exactly how many milliseconds of staleness remain; shows the cached JSON blob.
psql, query the primary directly: confirms the authoritative version while the replica is still stale.
Chrome DevTools becomes Network, compare the source field in responses before and after the pin expires; you can watch the transition from back to in real time.
curl / HTTPie, reproduce the violation in one terminal: write with, then immediately; the version field tells you whether you saw your own write.


Part 19. Cold Start Tag Purge.

L08, Cold Start Safety & Tag Based Invalidation.
Two problems every production cache must solve: filling safely when every key is cold, and clearing precisely when data changes, and most systems only get one of them right.

Tier: Advanced Lesson handle: A cache demonstrating cold start safety (coalesced cold fills plus negative caching of a known missing key with its own short TTL) and tag based invalidation (entries tagged at write, then one tagged write evicting all dependents), with a note on tag index memory cost vs a wildcard purge.

Intuition.

Picture a public library that closed for a full renovation. Every shelf was cleared, every book moved to temporary storage. On reopening day, the first hundred patrons all walk in and immediately head to the same popular shelf, "New Releases." The books aren't there yet. In the old system, each patron would go ask a librarian, who would go to the storage warehouse, find the book, bring it back, and hand it over. A hundred patrons means a hundred warehouse trips for the same shelf. The warehouse team is crushed. This is your cache after a deploy, a flush, or a restart: every key is cold, and every request stampedes the origin at once.

The smart reopening plan sends one person to the warehouse for each shelf. Everyone else who wanted the same shelf gets a ticket and waits in a small queue. When that one person returns, the whole queue gets served at once. One warehouse trip, a hundred satisfied patrons. This is request coalescing applied to a cold start.

Now here is a subtler problem. One patron asks for a book that genuinely does not exist, say, a sequel that was announced but never published. The librarian checks the warehouse. Not there. Returns with nothing. An hour later, another patron asks for the same book. Another warehouse trip. Nothing again. By end of day, a dozen patrons have sent the librarian on fruitless trips to confirm the same absence. The fix is a small slip of paper in the card catalogue: "Book X, confirmed does not exist as of 2 PM today." Future requests read the slip and save the trip. If the book ever does arrive, the slip gets replaced. This is negative caching: remembering that something is absent so you do not prove that absence over and over again.

These two mechanisms, coalescing cold fills and negative caching, work together to keep your system upright when the cache is empty. But once the cache fills, a second class of problem appears: how do you clear it precisely when data changes? If a user updates their profile, you may have a dozen cached pages, fragments, and API responses that all embed that profile. Deleting by individual key is fragile, you have to remember every key. Deleting by wildcard or prefix is blunt, you might sweep away unrelated entries and create a second cold start. What you want is a surgical instrument: tag each entry with logical labels at write time, then pull a single lever that evicts every entry carrying a given tag. This is tag based invalidation, and the price you pay for that precision is a secondary index you must maintain.

What's actually happening.

The cold start problem in detail.

A cold start is any moment when your cache contains no useful data. The three common causes are:

Fresh deploy. You restart your application fleet. New processes start with empty in process caches. If you are using Redis, a deploy might not flush it, but if you deployed with a schema change that makes old cached data structurally invalid, you probably did flush it, or you should have. Either way, the first requests after the restart hit a cache that cannot help them.

Deliberate flush. A bug caused bad data to be cached. You ran FLUSHDB or issued a mass delete. The cache is now correct but empty. Every request that was previously served from cache now hits the origin.

First ever startup. You are launching a new service or a new environment. No warm data exists anywhere. The origin takes the full load immediately.

In all three cases the problem is the same: the request rate the origin was designed to handle assumes the cache is absorbing most of the traffic. When the cache absorbs nothing, the origin gets hit at full rate, often all at once, often for the same popular keys. If the origin was sized for a ten percent miss rate, it suddenly receives ten times the load it was designed for. Systems that seemed comfortably provisioned collapse within seconds of a cache flush.

Coalescing as the first line of defense.

You already met request coalescing in Rung 5. Here it is doing a slightly different job. In Rung 5, coalescing addressed the stampede when a single hot key expired during steady state operation. In a cold start, the problem is structural: nearly every key is cold simultaneously, and the fleet (potentially dozens of application servers) is all missing independently.

The coalescing pattern is the same: when a key is missing, one request takes the lock and goes to the origin; all other requests for the same key wait and receive the result when the lock holder returns. The implementation detail that matters at cold start is that you must apply this consistently across your entire fleet. In process coalescing only prevents multiple in flight requests within a single process. If you have twenty application servers, each one will still send one request per cold key, giving you twenty origin calls where one would do. Effective cold start coalescing usually lives in a shared layer, Redis itself, or a dedicated request coalescing proxy, so the "only one in flight request per key" invariant spans the fleet.

Negative caching: remember the absence.

Missing data requests are a classic stampede vector that teams routinely forget to protect. Consider a REST endpoint that looks up a user by ID. Most user IDs in your system exist. But your system probably also receives requests for IDs that do not exist, crawlers, stale links, speculative requests, or attackers enumerating IDs. For those IDs, every request goes all the way to the database, confirms the row is absent, and returns a 404 or null. The cache sees a miss and does nothing, because there is no data to store. The next request does the same thing.

Negative caching breaks this cycle by explicitly storing the absence. When a lookup returns nothing, you write a sentinel value, a special marker that means "this key was looked up and the answer was nothing", and you give it a TTL. Future requests for the same key hit the cache, read the sentinel, and know immediately to return empty without touching the origin. The origin call is eliminated.

The TTL for a negative cache entry requires separate thought from the TTL for a positive entry. A positive entry goes stale when the data changes. A negative entry goes stale when the thing that was absent comes into existence. If you cache a negative result for twenty four hours and a new user registers with that ID ten minutes later, every request for that user for the next twenty three hours and fifty minutes will incorrectly receive a "not found" response. So negative TTLs are almost always shorter than positive ones, minutes rather than hours, seconds rather than minutes in high churn scenarios. The exact value depends on how quickly absent things can appear: in a user registration flow, a newly registered user might need to be visible within thirty seconds; in a product catalogue, a newly added SKU might have a few minutes of tolerance.

A common subtlety: negative caching works best when you have a reasonably bounded key space. If an attacker is enumerating random 128 bit IDs, every request is a distinct key that was never cached before, and you gain nothing. In that situation, rate limiting and input validation are the right defenses; negative caching is not.

Warm up and pre fill as a complement.

Coalescing and negative caching are reactive: they protect the origin once requests arrive. Pre fill (also called warm up) is proactive: before you open the cache to real traffic, you prime it with likely to be requested data.

A typical warm up script runs as part of your deploy process, after the new cache is available but before the load balancer routes traffic to the new fleet. It fetches the top N most popular keys by reading from analytics or a frequency log, calls the origin, and writes the results into the cache. By the time real users hit the system, the hottest entries are already warm.

The danger is that your warm up script itself becomes a stampede against the origin. If you write a loop that fires a thousand parallel requests at the origin to pre fill a thousand keys, you may replicate the very problem you were trying to prevent. The fix is to throttle the warm up: a controlled rate of fill requests with a small concurrency limit. You accept that the warm up takes a few minutes rather than a few seconds, in exchange for not overwhelming the origin.

Pre fill is not always necessary or practical. If your key space is very large (billions of user specific entries), pre filling is impossible, you can only fill the warm up on request. If your TTLs are short (seconds), the pre filled values will expire quickly and the benefit is limited. Pre fill is most valuable for a relatively small set of globally popular, long lived entries: the homepage content, the top product listings, the configuration data that every request needs.

Precise invalidation: why blunt tools fall short.

When data changes, you need the cache to reflect that change before TTL expiry. The blunt approaches:

Single key delete is exact but narrow. You know exactly which key to delete, so you delete it. This works perfectly when there is a one to one relationship between a piece of data and a single cache key. It breaks down when one piece of data contributes to many cache keys. A user's display name might appear in their profile page, in every comment they have posted, in a "top contributors" list, in search results, in activity feeds, and in notification emails. If you store all of these as separate cache keys (which you should, to allow fine grained expiry), you would need to know and delete all of them individually every time the user changes their name. Maintaining that list is fragile; you will inevitably miss one.

Wildcard or prefix purge broadens the scope: delete every key that starts with or matches. This is easy to implement and catches keys you forgot about. The cost is over eviction: you may be clearing entries that did not actually depend on the changed data, triggering unnecessary origin calls for those keys. If your key naming is not perfectly scoped, if you have a key like that happens to embed user 42's data alongside data from many other users, a prefix purge on will not catch it. And a broader wildcard that catches it will also catch many things that had nothing to do with user 42.

The gap between these two tools is the motivation for tag based invalidation.

Tag based invalidation: surgical precision.

The core idea is a secondary index. When you write a cache entry, you also record which logical entities that entry depends on. These labels are called tags. A cache entry for a product detail page might carry tags, and. A cache entry for a user profile page might carry.

When an entity changes, you issue an invalidation by tag rather than by key. "Invalidate everything tagged." The cache layer looks up the tag index, a set of cache keys associated with that tag, and deletes every key in that set. The call site (your application code that handles the write) only needs to know the logical entity that changed. It does not need to know the full enumeration of cache keys that embed that entity. That knowledge lives in the tag index.

The mechanism is straightforward in principle:
At write time: write the cache entry with its value and TTL as usual, then also record the mapping from each of the entry's tags to the entry's key. In Redis, the tag index is typically a Set per tag.
At invalidation time: look up the Set for the changed tag, get back the list of dependent keys, delete all of them (and delete the Set itself so the index is clean).

The result is that a single write, invalidates every cache entry that embeds product 99's data, regardless of how those entries are named, regardless of whether they are product pages, search results, recommendation widgets, or bundle pages that happen to include product 99.

The cost: the tag index is not free.

Tag based invalidation is a real trade off, not a free upgrade over prefix purges. The secondary index consumes memory. Every tag to key mapping you maintain is an additional data structure in your cache. If you have a million cached entries and each carries an average of three tags, you have three million tag index entries in addition to the million cached values. In Redis, where Sets have per entry overhead, this can meaningfully inflate your memory footprint.

The index also requires maintenance. When a cache entry expires naturally (TTL runs out), its keys are removed from the cache, but the tag index still contains those keys. The Set for may accumulate stale key references over time. If you never clean them up, the index grows without bound. There are a few approaches:

Lazy cleanup: when you do a tag purge, attempt to delete the listed keys; any that are already expired will simply return a no op. Then delete the Set. This works if you invalidate tags regularly. If a tag is only invalidated rarely, the Set may grow very large before it is cleaned.

TTL on tag index entries: give each tag Set its own TTL, set slightly longer than the longest TTL of any entry that might be tagged with it. This bounds the growth but requires careful calibration, if the tag Set expires before all the entries it tracks, you lose invalidation coverage.

Explicit cleanup at entry expiry: some cache frameworks allow expiry callbacks; you can hook into these to remove the key from all its tag Sets when it expires. This is the cleanest approach but requires framework support.

The memory overhead is a concrete reason to prefer wildcard/prefix purges when they are precise enough. If your key naming is disciplined, really does capture exactly the right entries and nothing else, a prefix purge is cheaper and simpler. Tag based invalidation earns its overhead when key naming cannot capture the dependency graph, which is common in systems where cache keys are content addressed (hashes) or where one logical entity appears in many different kinds of pages.

When precision is worth the indexing overhead.

Use tag based invalidation when:
A single piece of data appears in many differently named cache entries and you want a single invalidation call to cover all of them.
Your cache keys are content addressed or hash based and do not embed the entity identity in a predictable prefix.
Over eviction from prefix purges causes noticeable performance degradation (the evicted entries trigger expensive origin calls, and the eviction scope is substantially broader than necessary).
You have a business correctness requirement: stale data after a write is not acceptable, and TTL only expiry is too slow.

Use prefix purges (or TTL only expiry) when:
Your key namespace is well scoped and a prefix cleanly isolates the affected entries.
The memory overhead of a tag index would be disproportionate to the benefit.
The data changes infrequently, so TTL expiry handles most freshness needs anyway.
Your cache layer does not give you a clean way to maintain a secondary index (some managed services make arbitrary Set operations difficult).

The two approaches are not mutually exclusive. A pragmatic system might use tag based invalidation for a small number of high value, high complexity entity types (product catalogue, user profiles) and rely on prefix purges or TTL for everything else.

The workflow (copy this).
Identify your cold start vectors. List the events that could leave your cache empty: fresh deploy, deliberate flush, first time startup, region failover. For each, estimate the number of keys that would be cold simultaneously and the origin's capacity to absorb cold miss traffic.
Add fleet level coalescing on cold paths. For keys that will be requested by many clients simultaneously when cold, route the fill through a shared coalescing layer (Redis lock, distributed mutex, or a request coalescing proxy). Verify that the coalescing spans the full fleet, not just within a single process.
Identify your missing data paths. Audit every lookup that can legitimately return nothing: user not found, product not found, permission denied, ID does not exist. For each, decide whether the absence is stable enough to cache and for how long.
Add negative caching with a separate short TTL. Write a sentinel value (a distinct marker, not null or empty string, those can be ambiguous) on every negative result. Set a TTL that is short enough that newly created items appear within an acceptable window. Document the TTL separately from your positive entry TTL so future engineers know to tune them independently.
Decide whether pre fill is appropriate. If you have a small set of globally popular, long lived keys, add a warm up step to your deploy process. Throttle it to avoid self stampeding.
Enumerate your invalidation requirements. For each entity type that can change, list every cache entry format that embeds it. If the list is long and the keys are not cleanly prefixed by entity, tag based invalidation is warranted.
Add tag annotation at every cache write. Modify your cache write code paths to also record tag to key mappings in the tag index. Do this for every write path, not just the ones you remember today, missing a single write path means some entries will not be tagged and will survive invalidations.
Add tag eviction on every relevant write. In the code paths that modify an entity, trigger tag invalidation for all tags associated with that entity. Keep the invalidation call in the same transaction scope as the database write where possible, or immediately after.
Add tag index maintenance. Decide on your cleanup strategy (lazy, TTL, expiry callback) and implement it. Monitor the size of your tag Sets to detect unbounded growth.
Measure. After a controlled cold start test (flush the cache in a staging environment with production like traffic), observe: did the origin stay within capacity? What was the hit rate in the first sixty seconds? After tag invalidations, do affected pages reflect fresh data within your correctness SLA?

Produce the artifact.

Pitfalls.

Pitfall 1: Negative TTL set too long
The tell: users who just registered, created a product, or took any action that creates a new entity get "not found" errors for minutes or hours after the creation succeeds. The entity exists in the database but the negative cache entry has not yet expired.
Fix: set negative TTLs separately and deliberately shorter than positive TTLs. Review them every time you tighten a latency SLA for freshness. In high churn systems (frequent creates), consider negative TTLs in the single digit seconds range.

Pitfall 2: Tag index growing unbounded
The tell: Redis memory usage climbs steadily over days without a corresponding climb in the number of live cache entries. Inspection shows tag Sets with thousands of keys, most of which are already expired.
Fix: implement a cleanup strategy before you ship. Lazy cleanup (delete the Set after every tag purge) works if tag purges happen regularly. TTLs on tag Sets work for bounded entity lifetimes. Without cleanup, a long running system will accumulate stale index entries indefinitely.

Pitfall 3: A write path that skips tagging
The tell: after a tag invalidation, some pages correctly show fresh data and others still show stale data. The stale pages were written through a different code path (a background job, a bulk update, an admin tool) that was not updated when you added tagging.
Fix: centralize cache writes through a single abstraction (a cache service class, a repository layer) that always applies tagging. If you have scattered direct cache writes across the codebase, each one is a potential gap. Audit every write path before shipping tag invalidation. The test: after any entity update, confirm that every known entry type that embeds that entity is fresh.

Pitfall 4: Warm up that itself stampedes the origin
The tell: your deploy process kicks off a warm up script, and immediately after the deploy begins, origin error rates spike and latency climbs before real users have even arrived. The warm up was the cause.
Fix: throttle the warm up. Use a rate limiter, a concurrency cap, or a staged fill that ramps up gradually. The warm up should look like light background traffic to the origin, not a burst.

Pitfall 5: Treating wildcard purge as operationally free
The tell: an operator issues a wildcard purge to fix a cache consistency problem, expecting it to be a quick and cheap operation. Instead, cache hit rate drops to near zero for several minutes, origin is overwhelmed, and users experience timeouts. Everyone is surprised.
Fix: treat a wildcard purge the same way you would treat a cache flush: as a planned operation with a warm up phase prepared, executed during a low traffic window when possible, with origin autoscaling pre warmed. A wildcard purge over a large keyspace is effectively a cold start for that namespace. Plan for it accordingly.

Pitfall 6: In process coalescing only, in a multi process fleet
The tell: after a cache flush, origin error rates spike proportionally to the number of application server instances. With ten servers, you get ten times the cold miss origin calls you expected. With fifty, fifty times.
Fix: coalescing must be fleet wide for cold start protection to hold. Move the coalescing lock into a shared layer (the cache backend itself, or a distributed locking mechanism). Verify the behavior by testing with a multi instance staging environment, not just locally.

Terms used.
Cold start: the condition where a cache contains no useful data, causing all requests to miss and hit the origin. Occurs after a flush, restart, or first ever launch.
Negative caching: the practice of storing a sentinel value for a lookup that returned nothing, so that future requests for the same absent key are served from cache rather than hitting the origin again.
Negative TTL: the time to live applied specifically to a negative cache entry. Set separately from the positive TTL and usually shorter, because absent things may come into existence sooner than present things change.
Warm up / pre fill: proactively populating a cache with likely to be requested data before live traffic arrives, typically as part of a deploy process. Prevents the first wave of real requests from all missing simultaneously.
Request coalescing: collapsing multiple simultaneous requests for the same cold key into a single origin call, serving all waiting requesters from the single response. Prevents the thundering herd at cold start and on hot key expiry.
Tag based invalidation: a cache invalidation strategy where entries are annotated with logical tags at write time, and invalidation is issued by tag rather than by key. All entries sharing a tag are evicted by a single invalidation call.
Tag index: the secondary data structure (typically a Set per tag) that maps each tag to the set of cache keys that carry it. Required for tag based invalidation; consumes memory and requires maintenance.
Wildcard / prefix purge: deleting all cache keys that match a pattern (e.g., all keys beginning with ). Simpler than tag based invalidation but either too narrow (misses keys not following the naming convention) or too broad (evicts unrelated entries).
Origin: the authoritative, slower data source that the cache sits in front of, typically a database, an external API, or a compute heavy process. The thing you are protecting from excess load.
Eviction: removing one or more entries from a cache, either because they expired (TTL based), because the cache is full (policy based, e.g., LRU), or because they were explicitly invalidated.
Hit rate: the fraction of cache lookups that return a cached value rather than going to the origin. A core health metric; a sudden drop signals a cold start or over aggressive invalidation.
Stampede / thundering herd: the surge of simultaneous origin requests that occurs when many clients all miss the same key at the same time. The defining danger of a cold start.
Single flight / recompute lock: a mechanism that ensures only one in flight origin request exists per cache key at any moment; all other requesters wait for the result of that single request.

Going deeper.

Read:
Review Rung 5 (stampede and coalescing) to anchor the cold start coalescing mechanics in the broader context of hot key protection during steady state operation.
Review Rung 7 (read your writes and consistency) to understand how synchronous invalidation at write time interacts with the tag eviction model, they are complementary.
Study how Redis Sets behave under high cardinality tag membership, particularly the memory model for small versus large Sets, to develop an accurate intuition for tag index costs.

Practice:
Implement a minimal tag invalidation system in a test environment: a Redis backed cache where every write also records tag to key mappings in Sets, and every entity update calls a purge by tag function that reads the Set, bulk deletes the keys, and then deletes the Set.
Run a controlled cold start test: fill a staging cache with representative data, flush it, replay a production like traffic recording, and measure origin request rate and hit rate over the first five minutes. Verify that coalescing reduces the origin spike to a manageable level.
Deliberately introduce a missing write path (skip tagging on one code route) and write a test that detects stale data surviving an invalidation. This makes the fragility of scattered cache writes viscerally clear.

Bridge to Rung 9, Edge cache topology and cross layer purge:
Everything in this lesson assumed a single cache layer: one Redis cluster, one application level cache. In Rung 9, you will extend these ideas into a multi layer stack: browser cache becomes CDN edge nodes becomes origin shield becomes origin. Tag based invalidation becomes substantially harder because edge nodes are geographically distributed, may number in the hundreds, and do not share a single tag index. A purge issued at one edge node does not automatically propagate to others. You will need to think about per layer TTLs, edge only versus full purge, the latency and cost of issuing purge requests to every edge node, and how to handle the window between when a purge is issued and when it has propagated everywhere. The cold start and negative caching patterns generalize, but the invalidation architecture must be redesigned for a topology where the "cache layer" is not a single data structure but a planet spanning mesh.


Part 20. Cold Start Tag Purge.

Cold start safety & tag based invalidation.
Two problems every production cache must solve: filling safely when every key is cold (cold start), and clearing precisely when data changes (tag based invalidation). Solve them wrong and you either hammer your database with a stampede or serve stale data indefinitely.

Intuition.

Cold start, imagine a library that opens its doors after a renovation. Every patron rushes to the same shelf at once. If all 200 of them run to the storeroom to fetch the book simultaneously, the storeroom collapses. Instead, one person goes to the storeroom, the rest wait, and everyone shares the same copy when it arrives.

Negative caching, a patron asks for a book that doesn't exist. Without a note, every future patron who asks will also make the pointless trip to the storeroom. With a note ("this book doesn't exist"), future patrons get an immediate "no" at the shelf.

Tag based invalidation, suppose 40 shelves contain copies of anything relating to an author. When that author updates their bio, you don't want to hunt through 40 shelves manually. Instead, every copy was labelled at shelving time ("this relates to author:hemingway"). Purge the label becomes every copy disappears atomically.

What's actually happening.

Cold start safety.

When a cache key expires or has never been set, many concurrent requests will all get a miss at the same instant, the thundering herd (or cache stampede). They race to the origin together, multiplying origin load by the number of concurrent callers, which can cascade to an outage.

The classic fix is a fill lock: before fetching the origin, acquire a short lived mutex on the cache key (Redis, set if not exists, expire in 5 seconds). Only the winner goes to the origin. Losers either wait and retry or get a "filling" response to hold off momentarily. When the winner finishes it stores the result and releases the lock.

Negative caching is the companion pattern: if the origin returns nothing, store a sentinel value ( NULL ) with a TTL. Future misses for that key cost a single Redis round trip rather than a full origin call. Without it, a bot hammering a non existent endpoint can create a continuous origin storm.

Tag based invalidation at scale.

Simple key by key invalidation ("when product p1 changes, delete key ") falls apart the moment one entity is represented across multiple keys, a detail page, a category listing, a search result, a recommendation box. You can't enumerate all of them at write time without coupling every write path to every read path.

Tag based purge decouples this. At write time (when a key is cached), you annotate it with semantic tags: product. You maintain a tag index, a Redis Set for each tag, containing every cache key that carries that tag.

At invalidation time (when data changes), you:
Look up the tag's Set:
Delete all member keys in one pipeline
Delete the tag's Set itself

Every consumer of that data, no matter how many distinct cache keys they produced, is purged with O(members) Redis ops, without the write path knowing about any of them. The dependency graph is maintained by the cache layer, not by business logic.

Bounded fill.

The fill lock TTL (5 seconds here) bounds the maximum time a lock can be held. If the fill process dies mid flight, the lock auto expires and the next request can retry. This is bounded fill: the cold window is finite by construction.

Walkthrough.

A Fastify backend (server.ts) and a React client (Demo.tsx) put all three patterns live against a real Redis instance.

Origin. A small in process Map simulates a slow database with a 120ms artificial latency. Five products (p1, p5) exist; p99 does not.

Cache keys. All keys are namespaced so they don't collide with other PoCs. Tag index sets live at.

GET /product/:id, the full cold fill path:
from Redis. If present: parse and return immediately with.
If the value is the NULL sentinel: return 404 with, no origin call.
On miss: attempt. If lock already held by another request: return 202 "fill in progress, retry shortly", demonstrates the contention case.
Winner fetches the origin (120ms delay). If null: store NULL and return 404. If found: pipeline write the cached value and register it under both and, then release the lock.

POST /product/:id, update and tag purge:
Validate the body with Zod.
Apply the change to the origin Map.
For each tag the updated product carries, SMEMBERS the tag's index and DEL all member keys plus the tag's own index Set in a pipeline.
Returns, the client shows exactly what was cleared.

GET /cache/inspect, returns the raw cache state (keys, values, TTLs) and the tag index, polled every 2 seconds by the demo so you can watch TTLs tick down live.

POST /cache/flush, pattern deletes all keys for repeat experiments.

What to try:
Click "GET /product/p1" twice: first response is miss ( 120ms), second is hit (near 0ms).
Click "Warm all (p1, p5)": all five products fill. Watch the cache inspector populate.
Set a new price and click "Update & tag purge": the purge row in the log shows every key cleared. GET the same product again, it's a cold miss, filling fresh from the (now updated) origin.
Select p99 and GET it twice: first miss populates the negative sentinel, second is a, origin never called again.

Tools.
ioredis, the Node Redis client; use it for all Redis commands including (atomic fill lock), SETEX (TTL bounded cache set), SADD/SMEMBERS (tag index), and pipeline (batch writes with a single round trip).
Fastify, HTTP server; use it to define all routes with typed params and body; its plugin model isolates the Redis client lifecycle cleanly.
Zod, validates update bodies before they touch the origin; catches bad inputs at the edge before any cache or DB mutation.
Redis, the atomic lock primitive; NX means "only set if absent", EX sets expiry; use this whenever you need a distributed mutex without a library.
Redis SMEMBERS + DEL, the two commands at the heart of tag based purge; use pipeline to batch the deletes so the invalidation is a single round trip.
Redis CLI, inspect live state; fastest way to verify that invalidation actually cleared the right keys.
Chrome DevTools becomes Network panel, compare response times: cold fill vs cache hit; the latency column makes the difference obvious without instrumentation.
curl / HTTPie, fire repeated GETs and a POST update from the terminal to verify the fill lock and tag purge outside the UI, e.g.
Docker Compose, starts the Redis container the PoC depends on; the server degrades to 503 with a startup hint if the profile isn't running.


Part 21. Edge Cache Topology.

L09, Edge Cache Topology & Cross Layer Purge.
Caching is a chain of layers, not a single toggle: designing the chain, who owns which response, how TTLs nest, and how a purge signal propagates, is principal level infrastructure work that touches latency, cost, correctness, and security all at once.

Tier: Expert Lesson handle: An edge topology design doc: a layered diagram (edge becomes shield becomes origin) with each layer's owned response classes and TTLs, a defined cache key with normalization rules and a note on what's deliberately excluded, and a purge playbook distinguishing edge only from full chain invalidation with cost implications.

Intuition.

Picture a large hospital with one central warehouse and dozens of patient wards.

The central warehouse is your origin server. It holds every SKU in authoritative quantity. It's expensive to run, far from every ward, and its staff are specialists, you don't send a nurse down there every time a patient needs a bandage.

Each floor has a floor supply room, stocked from the warehouse, shared by all the wards on that floor. A floor supply room can serve most requests without a warehouse trip. There's one per floor, not one per ward, so it stays well stocked relative to its size. This is your origin shield: a shared, mid tier cache that sits between the outer edge and the origin, backing many edge nodes at once.

Each nurse station cart is an edge node, a cache server in a specific city or region. Nurses grab supplies from the cart constantly. The cart gets restocked from the floor supply room, not directly from the warehouse. When the cart runs dry it doesn't trigger a warehouse run; it triggers a floor room run. The warehouse only gets involved if the floor room is also dry.

Now imagine there's a product recall. The hospital's safety officer sends a bulletin: "All unused units of this IV bag must be disposed of immediately." There are two operational options:
Evacuate just the ward carts. Floor supply rooms still have stock. As soon as the carts are empty, nurses start pulling from the floor room, which fills carts at near instant speed. The warehouse is never touched. If the recalled item turns out to only matter at the patient contact point, this is sufficient and far cheaper.
Evacuate everything, carts, floor rooms, the warehouse's outbound staging area. Every ward is now starved. The first nurse to request the item walks down to the warehouse herself. Every subsequent nurse either queues behind her or makes the same trip. Origin load spikes, latency spikes, and the hospital runs on reduced capacity until the floor rooms and carts refill.

This is the exact tradeoff at the heart of cross layer cache purge. Neither choice is universally correct; the right one depends on how wrong it is for a downstream node to serve the old copy while the upstream is being refilled.

What's actually happening.

The three layer topology.

A mature edge caching architecture has three distinct tiers, each with a different role, cost profile, and geographic spread.

Edge nodes are the outermost layer. They're geographically distributed, typically dozens to hundreds of Points of Presence (PoPs) around the world. An edge node in Frankfurt serves European users; one in São Paulo serves South American users. Each node holds a subset of the hot content for its region. Because edge nodes are numerous and independent, their combined storage footprint is large, but any single node's hot set is relatively small. Edge nodes are optimized for low latency delivery to end users. A cache miss at an edge node does not go directly to your origin, it goes to the origin shield.

The origin shield (sometimes called a "shield PoP" or "mid tier cache") is a small number of nodes, often just one or two per major region, that sit between the edge tier and your origin. The shield's job is to collapse the miss traffic from many edge nodes into a much smaller stream that reaches the origin. If you have 80 edge nodes globally and they all miss on the same key at the same time, without a shield all 80 requests hit your origin simultaneously. With a shield, those 80 requests hit the shield; the shield makes at most one or two requests to the origin. The shield stays warmer than any individual edge node because it aggregates misses from all its backing edge nodes, so its effective hit rate is high even when edge hit rates are moderate.

The origin is your application server or object store, the authoritative source of truth. It is the most expensive tier to hit per request. It has no knowledge of what's happening in the cache layers above it; it just responds to the requests it receives.

This topology is not merely additive performance, it is an architectural decision about where truth lives and how load is absorbed. An edge node failing or going cold should not be an origin event. The shield absorbs it. An entire region losing its edge PoPs should not crater your origin. The shield absorbs that too.

Which layer owns which response class.

Not all content belongs in all layers. Deciding ownership is a design decision, not a CDN default to accept blindly.

Fully public, long lived content, static assets with content hashed filenames, images, downloadable artifacts, belongs in all three layers with long TTLs. These can live at the edge for hours or days without any correctness risk. A content hashed filename is a natural cache key with infinite TTL; the filename changes when the content changes, so staleness is impossible by construction.

Semi dynamic public content, homepage HTML, API responses for public data feeds, product listing pages, should live at the shield and probably at the edge, but with shorter TTLs calibrated to how often the underlying data changes and how stale you're willing to tolerate. Edge TTLs here might be thirty seconds to a few minutes; shield TTLs might be several minutes to an hour, since the shield is refilling from the origin directly and can tolerate a bit more round trip.

Private or personalized content, logged in user dashboards, authenticated API responses, anything shaped by user identity or session state, must be treated carefully. If it enters a shared edge cache on a key that doesn't isolate it per user, a different user can receive it. This is a cross user leak and it is a security incident. Personalized content either stays out of shared caches entirely (use ), lives only in a user specific key (which defeats most of the hit rate benefit), or is assembled at the edge via partial personalization patterns where the personalized fragment comes from origin uncached and is stitched onto a cached shell.

Non cacheable content, payment flows, write endpoints, real time feeds, does not belong in any cache. Make this explicit in your TTL and ownership design rather than relying on the CDN's default behavior.

Per layer TTL design.

Each layer has its own TTL, and they should be different by design.

The TTL at the edge is typically shorter than the TTL at the shield. The reasoning: the edge TTL controls how stale edge served content can become before the edge reaches up to refill. The shield TTL controls how stale the shield's copy can become before it reaches down to origin to refill. Because the shield is one hop from origin and has a direct, low latency connection, a shield TTL that's somewhat longer than the edge TTL does not add meaningful risk, the shield can revalidate quickly. The edge, on the other hand, serves end users directly, so staleness there has user visible impact.

A common pattern: edge TTL of sixty seconds, shield TTL of five minutes, origin generates the response on demand. In this regime, an edge miss hits the shield, which responds if it has a fresh copy (most of the time), and the origin sees traffic primarily when the shield's copy has also expired. A purge of the shield copy triggers origin traffic proportional to how many edge nodes subsequently miss and ask the shield.

Stale while revalidate (from Rung 4) applies at every layer independently. An edge node with a stale while revalidate window can serve the stale copy to the end user while it asynchronously fetches from the shield. This decouples user latency from shield revalidation latency entirely.

Cross layer purge: edge only vs full chain.

Purge is not a single operation. It is a spectrum of operations with very different cost and correctness profiles.

Edge only purge removes the cached copy from edge nodes, all of them, or a subset, but leaves the shield warm. The consequence: the next request to each edge node for that key goes to the shield, which responds from its own cached copy (if it has one and it's within the shield TTL). The origin sees essentially zero additional load. This operation is fast to propagate, edge nodes are the outermost layer, so the signal doesn't have to travel far, and cheap to recover from, because the shield immediately backs the edge.

Edge only purge is correct when the shield's copy is also stale or wrong, in which case edge only purge produces a brief period where the shield's copy gets served to users who were being served the edge copy a moment ago. If the shield's copy is just as wrong as the edge's copy, an edge only purge achieves nothing. You must understand which layer is the source of the wrong content.

Full chain purge removes the copy from both edge nodes and the shield (and possibly signals the origin to invalidate any buffer layer caching at that level too). The consequence: the next request to any edge node misses, goes to the shield, misses there too, goes to origin, and origin pays the full cost of regenerating the response. If the edge has 80 nodes globally and all of them miss simultaneously, the shield sees 80 requests; if the shield also misses, origin sees the full collapsed stream (one or a few requests from the shield per miss, not 80 raw requests, because the shield still coalesces). But the shield itself is cold, so it can't serve anyone until origin responds.

Full chain purge is necessary when the content change originated deep, at the database or object store, and every cached representation of it is now stale. Examples: a product recall that makes the product description wrong at every layer, a security patch that changes the content of an auth library served from CDN, a privacy incident requiring removal of a user's data from every cached copy.

The cost of full chain purge is not just latency. It is the work your origin must do to regenerate responses for all the cache misses that pour in while the shield rewarms. If your origin is autoscaled, this triggers a scale up event. If it's fixed size, this can produce a cascading origin overload, the same thundering herd problem from Rung 5, but now the "herd" is the entire CDN refilling from cold. A staggered purge strategy, purging regions sequentially rather than all at once, can spread origin load at the cost of a longer global propagation window.

Cache key design.

The cache key is the string the cache system uses to decide whether two incoming requests are "the same request" and can share a response. Everything that affects the response should be in the key. Everything that does not affect the response must be excluded from the key, including it creates phantom variations that shatter hit rate without any correctness benefit.

A naive cache key is just the URL. This breaks down quickly:
A request to and are the same response, but if utm source and utm campaign are in the key, they're two cache entries. Marketing teams routinely append dozens of tracking parameters; without normalization, every campaign link produces a distinct cache entry.
A request with and one without may produce different wire bytes. If encoding is in the key, the same logical response lives in two slots.
A request to and are identical, but if query string parameter order varies, they become two keys.

Cache key normalization is the practice of transforming every incoming request to a canonical key before the cache lookup. The canonical form should:
Lowercase the scheme and host (case insensitive by spec).
Sort query parameters alphabetically.
Strip query parameters that have no bearing on the response (tracking parameters, analytics tags, referrer tokens). Maintain an explicit exclusion list; err toward stripping rather than including.
Normalize the path (resolve, trailing slashes consistently).
Include only the headers that actually influence the response, typically none beyond what's already in the URL for public content.

The CDN or reverse proxy can usually apply this normalization at the edge, before the key is computed, so the normalization logic doesn't have to live in your application code. But you have to configure it explicitly; the default behavior of most CDNs is to use the full raw URL as the key, tracking parameters and all.

High cardinality in the cache key is the most common performance killer in edge cache configurations. A key component with millions of possible values, a user ID, a session token, a product variant combination, produces a key space so large that almost no two requests share a key. Hit rate approaches zero. The cache becomes a very expensive pass through. Identifying and removing high cardinality components from the key is often the single largest hit rate improvement available to a team that has been running CDN with default settings.

The inverse failure: stripping too many components from the key. If you strip a query parameter that actually affects the response, vs, for example, then the cache will serve one user the other user's response. This is both incorrect and potentially a cross user data leak.

Personalization without leakage.

Personalization and shared edge caches are fundamentally in tension. A shared cache key, by definition, means any user with the same key gets the same response. If the response is personalized to a specific user, the key must be unique per user, but then hit rate is zero and the shared cache is useless for that content. If the key is not unique per user and the response is personalized, a different user will receive someone else's personalized content. That is a security and privacy incident.

The resolution is not to cache personalized content in shared layers. There are three legitimate patterns:

Pattern A, Keep personalized content out of shared caches. Use on personalized responses. The CDN passes them through. Only the user's browser cache (which is inherently per user) sees them. This is correct and simple. The tradeoff is that every personalized request reaches the origin.

Pattern B, Cache the shell, inject the personal fragment. The outer page structure, navigation, header, footer, product listings, is public content cached normally at the edge. A small personal fragment (username, cart count, account specific promotions) is fetched as a separate authenticated request that bypasses the shared cache and is injected client side or at the edge via an edge side include or edge function. The shell request gets full CDN hit rates; the personal fragment pays origin cost but is small.

Pattern C, Edge function gating. An edge function (code running at the edge node) inspects the request, verifies the authentication token, and decides what cache key to use or whether to bypass the cache entirely. This keeps the cache key decision logic close to the cache, but it requires the edge platform to support running arbitrary code and to handle token verification at the edge. The security surface is larger; the payoff is that you can serve tailored responses from cache without shipping personalized data to the wrong user, if implemented correctly.

The universal guard rail: if you are uncertain whether a response contains any user identifying or user specific content, do not put it in a shared cache. The asymmetry of consequences is extreme, a performance regression from over privatizing is recoverable; a cross user data leak may not be.

The "forgetting the shield" failure mode.

A subtle operational trap: when you're reasoning about cache freshness and purge operations, it's easy to mentally model the system as "edge becomes origin" and forget the shield entirely. You purge the edge, observe that the shield refills the edge with old content, and conclude that purge didn't work. You purge again. The shield continues to refill from its warm copy. You escalate.

What actually happened: your purge correctly cleared the edge. The shield, which was not purged, immediately refilled the edge from its own warm copy. From the edge's perspective, nothing changed, it got fresh (to it) content from the shield. From the user's perspective, the old content is still being served.

The fix is straightforward once you know the shield exists: any purge strategy must explicitly account for whether the shield needs to be invalidated. This means knowing your CDN's architecture, specifically whether it uses an intermediate shield tier and how to target it in a purge API call. CDN vendors expose this differently; some require separate purge calls per tier, some have a "full purge" flag, some expose the shield as a separately addressable layer. Know which one you're using before you write the purge playbook.

The workflow (copy this).

Goal: produce an edge topology design doc that your team can use as a decision record for cache configuration and as a runbook for purge operations.

Step 1, Map the layers.
Draw or describe the physical topology. For your CDN or reverse proxy configuration: how many edge PoPs are there? Is there an origin shield tier? Is it automatically enabled or must you opt in? Where is origin (single region, multi region)? Produce a diagram or structured description: edge nodes becomes shield becomes origin, with approximate node counts.

Step 2, Assign response classes to layers.
For each category of content your service produces, decide: which layers own it, and is it public (shared cache permitted) or private (shared cache forbidden)? Document your decision for: static assets, semi dynamic public pages, API responses, authenticated responses, non cacheable endpoints.

Step 3, Set per layer TTLs.
For each cacheable response class, specify: edge TTL, shield TTL (if separately configurable), and origin's own max age header. Write the rationale, what data change frequency and staleness tolerance justified each number? Note whether stale while revalidate is active and with what window.

Step 4, Design and document the cache key.
Start with the raw URL. List every query parameter your service uses. For each one, answer: does this parameter change the response? If yes, keep it in the key. If no, strip it. Document the exclusion list. Define normalization rules: sort order for query params, trailing slash handling, case normalization. Document any headers or cookies that are folded into the key. Flag any component that is high cardinality and explain why it must be excluded or handled separately. Verify that nothing user identifying is in the key for any shared cache response class.

Step 5, Write the purge playbook.
For each response class, define the purge runbook entry: what event triggers a purge, is it edge only or full chain, what is the CDN API call or CLI command, what is the expected propagation time, and what is the expected origin load spike (if full chain). Include a staggered purge option for full chain operations affecting high traffic responses.

Step 6, Review for cross user leak risk.
Walk through every shared cache response class and ask: could this response ever contain user specific content? Is there any code path where a feature flag, A/B test assignment, or account specific pricing could bleed into what's supposed to be a shared cached response? If yes, fix it before shipping.

Produce the artifact.

Many edge PoPs Shield (1, 2 nodes per region) Origin

Pitfalls.

Pitfall 1: High cardinality key component tanking hit rate
The tell: CDN hit rate is surprisingly low despite heavy traffic. On inspection, the key varies by a query parameter that has thousands or millions of possible values, a search term, a session ID, a timestamp.
Fix: audit the key for every component with high cardinality. For each one, ask whether it actually changes the response. If not, strip it with a normalization rule. This single change frequently moves hit rate from single digits to 80% or higher.

Pitfall 2: Full purging when edge only would do
The tell: a routine content update triggers a full chain purge. Origin load spikes after every deploy. The on call team starts getting paged for "origin overload" every time marketing updates the homepage.
Fix: categorize your purge operations. If the shield copy is fresh and correct, an edge only purge is sufficient. Reserve full chain purge for cases where the origin's authoritative state has changed and every layer's copy is stale. Train the team to default to edge only and escalate to full chain only when the shield is implicated.

Pitfall 3: Personalized content on a shared cache key
The tell: users occasionally see each other's names, cart contents, or account specific information on pages that "should be public." The bug is intermittent and hard to reproduce locally. It only surfaces under load when the cache is warm.
Fix: immediately set on any response that contains user specific data. Do not attempt to fix it by being careful, "careful" isn't a cache policy. Then audit your cache key design to verify no shared cache response can ever include user specific data.

Pitfall 4: Forgetting the shield exists when diagnosing stale content
The tell: you issue a purge, wait, and the edge is still serving old content. You issue another purge. Same result. You escalate to the CDN vendor. Eventually someone notices the shield TTL is four hours and the shield was never purged.
Fix: when purge doesn't work as expected, the first diagnostic question is: did this purge target the shield tier? Verify your CDN topology, check whether the shield is enabled (some CDNs enable it silently), and confirm that your purge API call reaches the shield. Add "confirm shield was included" as a step in your purge runbook.

Pitfall 5: Un normalized query strings fragmenting the cache
The tell: the same logical page exists under hundreds of cache entries because different clients append query parameters in different orders, or because tracking parameters vary per visit. Cache storage is bloated, eviction is high, and hit rate is lower than expected despite the content being mostly static.
Fix: implement query parameter normalization at the CDN level. Sort parameters, lowercase keys, and maintain an explicit exclusion list for parameters that have no effect on the response. Apply this normalization before the cache key computation, not after.

Pitfall 6: Misconfiguring the shield as origin in your mental model
The tell: during incident response, the team reasons about purge propagation as if it were a two layer system (edge becomes origin). They purge what they think is origin but is actually the shield. Origin is never invalidated. The incident drags on.
Fix: make the three layer model explicit in your runbook and your incident response templates. The shield is a distinct addressable tier with its own TTL, its own purge target, and its own rewarm behavior. Draw the diagram; paste it in your runbook.

Terms used.
Edge node: A cache server in a specific geographic location, the outermost tier of a CDN topology. Serves end users directly with the lowest possible latency.
Origin shield: A mid tier cache layer between edge nodes and origin. One or a few nodes that aggregate cache misses from many edge nodes, dramatically reducing the number of requests that reach origin. Also called a "shield PoP" or "mid tier node."
Origin: The authoritative application server or object store. The source of truth for content. The most expensive tier to reach per request.
Cache key: The string a cache uses to determine whether two requests are equivalent and can share a cached response. Every component of the key must affect the response; components that don't affect the response should be excluded.
Normalization: The process of transforming the raw request into a canonical form before computing the cache key. Includes sorting query parameters, lowercasing, and stripping irrelevant parameters. Prevents phantom cache fragmentation.
High cardinality: A key component with a very large number of possible values (user ID, session token, search term). High cardinality components in the cache key drive hit rate toward zero; they should be excluded from shared cache keys.
Hit rate: The fraction of cache lookups that find a valid cached entry. Higher is better. Low hit rates mean more origin traffic, higher latency, and higher cost.
Edge only purge: A purge operation that removes cached copies from edge nodes without touching the origin shield. Fast, cheap, and immediately backstopped by the shield. Correct when the shield's copy is still valid.
Full purge: A purge operation that removes cached copies from all tiers, edge nodes, shield, and possibly the origin's own buffer layer. Expensive: the next wave of requests will all miss to origin. Necessary when every cached representation is stale.
Personalization: The practice of shaping a response to a specific user's identity, preferences, or account state. Personalized responses must not enter shared cache layers without user isolating key components; doing so creates cross user leaks.
Cross user leak: A cache misconfiguration where one user receives a cached response intended for a different user. A security and privacy incident. Caused by personalized content being served from a shared cache key.
CDN: Content Delivery Network. A distributed network of servers (edge nodes) that cache and deliver content from locations geographically close to users, reducing latency and origin load.
TTL (time to live): The duration a cached entry is considered fresh. After TTL expires, the cache must revalidate with the upstream tier before serving again.
Stale while revalidate: A cache directive that permits serving a stale cached response to the user while asynchronously revalidating with the upstream tier. Decouples user latency from revalidation latency.
Scope: In caching, whether a cache is shared (serves multiple users) or private (serves only the originating user). Shared caches must never contain user specific data unless the key isolates per user.
Freshness: Whether a cached entry is within its TTL and can be served without revalidation.
Staleness: The state of a cached entry that is past its TTL or known to be out of date relative to the authoritative source.
Eviction: Removal of a cache entry, either because its TTL expired, the cache is full and applying an eviction policy, or an explicit purge was issued.

Going deeper.

Read:
Your CDN vendor's documentation on shield topology and how to enable or configure it. Many CDNs disable shield by default or require explicit opt in per distribution/origin.
Your CDN vendor's purge API reference, specifically whether there is a distinction between purging edge nodes only and purging all tiers, and what headers you can use to verify that a purge has propagated.
The HTTP specification for directives (RFC 9111), especially the distinction between private and public and the semantics of vs.

Practice:
Take an existing service and audit its cache key design. List every query parameter, mark each as "affects response" or "does not affect response," and identify any high cardinality components.
Run a synthetic load test against a CDN fronted staging endpoint with UTM parameters appended and without. Observe the difference in hit rate. Then configure parameter stripping and observe the improvement.
Deliberately misconfigure a shared cache response to include a user specific value, observe the cross user leak in a test environment, then fix it and verify the fix.

Bridge to Rung 10, Multi region coherence and the limits of caching:
Rung 9 treats "origin" as a single authoritative source. The cross layer purge story assumes there is one place that knows the truth and that purge signals can eventually reach every cache tier from that place. Rung 10 removes that assumption. In a multi region deployment, there are multiple origins, one per region, and they may not agree. A write in US EAST has not yet propagated to EU WEST. A cache in EU WEST is serving stale content not because of a TTL expiration, but because the origin it backs is itself stale relative to a write that happened on a different continent. Purge can't fix this, because there's nothing to purge, the EU WEST origin's copy isn't "wrong" yet, just behind. The question Rung 10 asks is: when caches sit in front of replicas that can't coordinate per read, what consistency model is achievable? When does last write wins suffice, when do you need CRDTs, and which values must never be cross region cached at all because no eventual consistency model is safe enough?


Part 22. Edge Cache Topology.

Edge cache topology.
Caching is not one layer, it is a chain of layers, each with a different scope, cost, and authority. Designing that chain, deciding which layer owns which responses, and controlling invalidation across the whole stack is a principal level architecture decision.

Intuition.

Picture a hospital with three levels of supply storage. The nurse's station keeps a small cart of common supplies (the edge cache, fast, local, frequently restocked). The floor supply room holds a broader inventory (the origin shield, shared across many nurse stations, replenished less often). The central warehouse is the ground truth (the origin, expensive to reach, slow, but always correct).

When a nurse needs gauze, she checks her cart first (milliseconds). Cart empty? She walks to the floor room (a few seconds). Floor room empty? She calls the warehouse (minutes). Crucially, restocking the cart from the floor room does not require a warehouse trip. And if gauze is recalled, you can evacuate just the carts (edge only purge, shield still warm) or the entire chain (full purge down to origin).

That is exactly what a three tier cache topology does for HTTP responses.

What's actually happening.

Tiers, TTLs, and authority

A production edge cache stack typically looks like:

Each hop answers with what it has; on a miss it delegates to the next layer.
Edge (CDN point of presence, or an in process L1 cache): shortest TTL, highest hit rate for hot resources, geographically closest to the user. Tolerated staleness: seconds.
Origin shield (a single CDN region nominated as "shield", or an in process L2 cache): protects the origin from a thundering herd. When a CDN has hundreds of PoPs and a key expires, without a shield every PoP stampedes the origin simultaneously. With a shield, only the shield hits the origin; every PoP then refills from the shield. Tolerated staleness: tens of seconds to minutes.
Origin: the canonical data source. Only the shield (or the first edge after a full purge) ever reaches here.

Why the shield matters so much

A popular API serving 500 CDN edge nodes, with a 10 second TTL and a 100 ms origin response time, would receive purely from cache refresh stampedes, with no user traffic at all. An origin shield collapses that to. This is the principal level insight: the shield's job is to be the only thing that talks to the origin.

Purge authority

Invalidation must be scoped correctly:
Edge only purge: a CDN API call that removes a key from all PoPs but leaves the shield warm. The next edge miss refills from the shield, fast, no origin call. Use this when you want to push a minor content update but origin load is not a concern.
Full purge (edge + shield): forces the next request all the way to origin. Use this for correctness critical invalidation (e.g., a security patch, a price update that must propagate immediately).
Tag based purge (not shown here, but see L08): keys share a surrogate tag; a single purge API call invalidates everything bearing that tag. This is how CDNs like Fastly and Cloudflare handle "invalidate all pages that include product number 123."

SLA driven tiering decisions

Not every resource belongs in every tier. A principal makes explicit decisions:

Putting a personalized response in a shared CDN cache is a data leak incident, not a performance win. SLA driven tiering means documenting which cache tier is allowed to hold each resource class, enforced by Cache Control headers and gateway policy.

Walkthrough.

This PoC simulates the three tier topology in a single Fastify process backed by Redis. Two Redis namespaces stand in for edge  and shield. The "origin" is a deliberate 120 ms sleep, long enough to feel real, short enough not to be annoying.

Server (server.ts)

implements the full read path:
Check edge. Hit becomes return immediately, log tier edge.
Check shield. Hit becomes fill edge from shield data, return, log tier shield.
Origin miss becomes originFetch (120 ms sleep + deterministic value), then write through to both shield (TTL 30s) and edge (TTL 10s) in parallel.

deletes both keys simultaneously. deletes only the edge key; the shield key remains, so the next request returns a shield hit and refills the edge, no origin call. This is the architectural punchline: targeted purge authority means you can push a freshness update to edge without taxing origin.

scans all live keys and returns their TTLs, this is what the UI's "live topology" panel reads.

Demo (Demo.tsx)

Three resource names (alpha, beta, gamma) let you see multiple independent keys in the topology simultaneously. The request log records every fetch with the tier it came from and actual roundtrip latency, so you can directly compare: origin call ( 120 ms, red), shield hit ( 5, 20 ms, amber), edge hit ( 5 ms, green). The TTL bars in the topology panel drain in real time, if you watch long enough you'll see an edge key expire and the next fetch fall through to shield.

The key interaction to try:
Fetch alpha three times fast, first is origin (120 ms), subsequent are edge ( 5 ms).
Click "Purge edge only" becomes next fetch is a shield hit ( 10 ms), no origin call.
Click "Full purge" becomes next fetch hits origin again (120 ms).
While alpha is cached, fetch beta, a separate, independent cache entry fills and ages on its own schedule.

The sequence diagram in the Diagram tab traces all three paths end to end.

If Redis is not running, every route returns a 503 with the exact command to start the cache profile.

Tools.
Redis, the backing store for both cache tiers. Each tier is a separate key namespace with its own TTL, managed via SETEX (set with expiry). Use or to inspect tier state directly from the terminal.
ioredis, the Node.js Redis driver. Used here for get, setex, del, ttl, and keys. lets the server start even if Redis is not yet ready; errors are caught and surfaced as 503s.
Fastify, registers the cache proxy routes. Typed generic params  keep route handlers type safe without extra middleware.
redis cli, the fastest way to verify cache state. Faster than the UI for raw debugging.
curl / HTTPie, test purge authority from the terminal without the UI: then immediately to verify the shield hit latency.
Chrome DevTools becomes Network panel, inspect the and response headers on each fetch. In a real CDN these headers tell you whether the edge PoP or shield answered.
Chrome DevTools becomes Performance, if you wire up real CDN edge caching (Cloudflare, Fastly, AWS CloudFront), the waterfall's TTFB column shows the tier difference: an edge hit may be 5 ms; an origin call is hundreds of milliseconds.
docker compose cache profile, starts Redis on port 6379. Run from the repo root. The server degrades gracefully with a 503 + hint if the profile is not running.


Part 23. Multi Region Coherence.

L10, Multi Region Coherence & the Limits of Caching.
The final frontier of caching: two caches in different cities must agree on the same value, but they cannot talk to each other on every read, so you choose a reconciliation strategy, accept a divergence window, and know exactly which values are too dangerous to cache across regions at all.

Tier: Master Lesson handle: A two region coherence demonstration implementing both Last Write Wins (showing a conflict where one write is dropped) and a CRDT G Counter (showing convergence with no conflict), plus a written decision rule naming at least one value class that should never be cross region cached and why, framed in CAP terms.

Intuition.

Picture two large whiteboards hanging in two different buildings on opposite ends of a city. A courier on a bicycle shuttles between them, copying whatever was newly written on one whiteboard onto the other. While the courier is in transit, which takes a few minutes each way, both whiteboards can be written on independently. A professor in Building A erases "stock: 5" and writes "stock: 4." Simultaneously, a professor in Building B erases "stock: 5" and writes "stock: 3." When the courier finally arrives at each building and attempts to merge, the whiteboards disagree. There is no obvious "right" answer. Someone has to decide whose write wins, or the data has to be modeled so that no conflict is ever possible.

That is the multi region cache coherence problem in its purest form. The buildings are data centers in different cities. The whiteboard is a cache node, a Redis cluster, a CDN edge node, an in memory store. The courier is the replication gossip channel. The professors writing simultaneously are end user requests hitting the nearest region while the gossip channel is still in flight.

Every rung on this ladder has been about the same fundamental trade off, freshness versus speed, but expressed at increasingly wider distances. Rung 2 was in process vs. out of process inside a single server room. Rung 6 was browser versus CDN versus Redis versus DB inside a single deployment. Rung 9 was multiple edge nodes and an origin shield. Here, at the top rung, the distance is intercontinental. The speed of light round trip from Virginia to Singapore is roughly 170 ms at best. That latency is not a configuration problem, it is physics. You cannot coordinate on every read without paying that cost, and paying that cost erases the entire reason you had a cache in that region to begin with.

So you stop coordinating per read. You accept that the caches can diverge. And you choose the mechanism by which they eventually agree.

What's actually happening.

Why regions cannot coordinate per read.

When a user in Tokyo hits a cache node in the Tokyo region, the cache's entire purpose is to answer in single digit milliseconds without crossing the Pacific. The moment you require the Tokyo node to phone a Virginia authority before answering, you have re introduced the latency you were hiding. The hit rate approaches zero in practical terms, every read is effectively a miss that goes to Virginia anyway.

This is why the multi region problem has a different shape than the single datacenter problems you solved on earlier rungs. Within one datacenter, a Redis cluster might have replication lag measured in single digit milliseconds. The read your writes fix on Rung 7 (post write primary routing) is cheap because "primary" is 2 ms away. Across regions, the primary might be 150 ms away. You cannot route every read to it. You are forced into local first reads, which means you are forced to live with divergence for a window.

That window is bounded by gossip latency. Understanding what your gossip mechanism is and how long it takes is the first piece of information you need before designing a cross region caching scheme.

Replication gossip.

Gossip is not a precise protocol, it is a class of protocols. The common shape is: a node receives a write, marks it with metadata (a timestamp, a version vector, a logical clock), and fans it out to one or more peers. Those peers fan it out further. Eventually every region has seen the write. The time it takes for every region to see every write is the gossip convergence time. During that window, different regions may serve different answers to the same key.

Most production systems do not run custom gossip. They rely on the replication mechanisms of the store they use: Redis replication streams, Cassandra's anti entropy gossip, DynamoDB's internal replication, a change data capture stream via Kafka or Kinesis that feeds each region. The shape is the same regardless of the plumbing, a write at one point propagates outward, and there is a lag window during which a reader elsewhere might not have seen it yet.

The three strategies for reconciling divergent caches during and after this lag window are: Last Write Wins, CRDTs, and invalidation by gossip. They are not mutually exclusive, real systems often use all three on different key classes.

Last Write Wins (LWW).

Last Write Wins is the simplest reconciliation strategy. Every write is annotated with a version marker, typically a wall clock timestamp or a monotonically increasing logical clock. When two copies of a key disagree, the one with the higher version wins. The loser's value is discarded.

LWW is fast. The merge function is, a single comparison. It requires no knowledge of what the value represents semantically. It works on any data type.

Its weakness is exactly what the whiteboard analogy illustrated: two writes that happen simultaneously (or near simultaneously, before gossip has carried either to the other region) can both have the same logical timestamp, or one can have a timestamp that is technically later purely due to clock drift between the two machines. In those cases, one of the writes is silently dropped. There is no error. No exception is raised. The cache just quietly serves a value that reflects only one of the two writes. For a cache holding a view count, a draft document title, or a session preference, this is often acceptable, the "wrong" value is temporary and will be overwritten next time the user interacts. For a cache holding a bank balance or a final inventory count, silent write loss is a catastrophe.

The deeper problem with LWW is clock skew. Servers in different regions do not have perfectly synchronized clocks. Network Time Protocol keeps them close, but not perfectly aligned. A write at region A with a wall clock timestamp of T+1 might lose to a stale write at region B with a timestamp of T+2, simply because region B's clock is running slightly ahead. You can reduce this risk with logical clocks (Lamport timestamps, hybrid logical clocks) that encode causality rather than wall time, but the fundamental conflict and discard behavior remains.

Implementing LWW: forcing a visible conflict.

The canonical way to demonstrate LWW's behavior is to simulate two concurrent writes, before gossip has propagated either, and then run the merge and observe the dropped write.

The comment in the code says it all. The final value happened to be numerically correct in one scenario, but the correctness was coincidental. The decrement from region A was structurally lost. The inventory is lying.

CRDT G Counter: convergence without conflict.

A CRDT (Conflict free Replicated Data Type) is a data structure whose merge operation is mathematically guaranteed to converge to the same result regardless of the order in which replicas are merged. The key insight is that you stop sharing a single cell and instead give each region its own private slot in the data structure.

The simplest CRDT is the G Counter (Grow only Counter). Instead of storing, you store. To read the current total, you sum all slots. To increment, you add only to your own region's slot, you never touch another region's slot. To merge two replicas, you take the element wise maximum across all slots.

Because each region writes only to its own slot, there is never a write conflict. Two regions can both increment simultaneously, and the merge will correctly capture both increments. The structure always converges.

The G Counter never loses an increment. No matter what order gossip arrives in, no matter how many times you re merge, the result is always the correct total. This is convergence without coordination.

The cost of this approach is that your data model changes shape. A simple integer becomes a map from region names to integers. Every reader has to sum the map to get the value. Every writer has to know which region it belongs to. If you want to support decrements, you need a PN Counter (two G Counters, one for increments and one for decrements, subtract at read time).

If you want sets or maps or ordered sequences with CRDT semantics, the data structures grow in complexity. CRDTs work beautifully for additive, grow only, or last value wins semantics. They become complicated or impossible for operations with semantic dependencies (for example: "decrement only if the value is greater than zero" cannot be modeled as a CRDT because the condition check and the write must be atomic).

Invalidation by gossip: the third path.

The third strategy is the simplest operationally but offers the weakest guarantees. Instead of trying to reconcile divergent values through LWW or CRDTs, you broadcast an eviction event. When region A processes a write, it emits an event onto a gossip channel. Every region that receives this event deletes the key from its local cache. The next read in any region after eviction will miss, go to the origin store, and repopulate the cache from the authoritative value.

The divergence window here equals the gossip latency. From the moment the event is emitted to the moment every region has processed it, a stale value may be served. Once all regions have processed the eviction, the cache is consistent again (or rather, the caches are empty for that key, and consistency is achieved by all regions reading from the same authoritative origin on the next access).

Invalidation by gossip is ideal for data that is read heavy, changes infrequently, and where a brief divergence window is tolerable. Product descriptions, feature flags, configuration blobs, and public content fall into this category. It is not appropriate for high write rate data (every write triggers a gossip broadcast, cache hits collapse to near zero) or for data where even a brief divergence window causes user visible harm.

The CAP lens.

CAP theorem states that a distributed system can guarantee at most two of three properties simultaneously: Consistency (every read sees the most recent write or an error), Availability (every request receives a non error response), and Partition Tolerance (the system continues operating when network partitions occur between nodes). Network partitions between regions are not hypothetical, they are a normal operating condition for any system that spans multiple datacenters. You are always operating in the CA vs. CP corner of the triangle; partition tolerance is not optional.

Given that, the real choice is: during a replication lag window (which is the practical manifestation of a partition in multi region caching), do you serve the local, possibly divergent value (choosing Availability), or do you block and route to the authoritative region (choosing Consistency at the cost of latency and availability)?

Most caching systems default to availability during divergence. The whole point is low latency local reads. You serve the stale value, accept the divergence window, and trust that gossip will reconcile eventually. This is the Eventual Consistency model.

Some data, however, cannot be served under eventual consistency. A bank balance is a classic example. If Tokyo shows the balance as 500 and Virginia shows it as 300, and a withdrawal of 400 is accepted in Tokyo, you have a serious problem. The user has withdrawn more money than they had according to the authoritative store. You cannot recover from this with an eventual consistency merge, there is no CRDT for "balance that must never go negative." For these values, you do not cache cross region. You route every read to the authoritative region and absorb the latency, or you use a globally synchronous data store that pays the coordination cost on your behalf.

The boundary: what must never be cross region cached.

There is a class of values where the cost of serving a divergent answer is higher than the cost of the latency of routing to the authoritative source. Identifying this class is the most important architectural judgment in a multi region caching design. The characteristics of values that must not be cross region cached are:

Monotonically constrained aggregates. Anything that must never go below zero or must stay within a bound, inventory counts, account balances, rate limit counters, seat reservations. Every decrement must be serialized against a single authoritative value. LWW drops decrements silently; G Counters cannot model constraints without coordination.

Transactionally coupled values. Values that must change atomically with other values. An order record and its associated inventory decrement must succeed or fail together. If you cache them separately across regions, you can serve a committed order alongside an un decremented inventory count, and the inconsistency propagates into downstream systems.

Security and authorization decisions. Whether a session token is valid, whether a user has been revoked, whether a permission has been granted or removed. If the revocation lives in a Virginia authoritative store but the Tokyo cache hasn't received the gossip yet, the revoked user continues to access the system from Tokyo for the duration of the lag window. Depending on the threat model, this window may be acceptable (a user preference change) or completely unacceptable (a terminated employee's access token).

Idempotency keys and deduplication records. If you are using a cache to prevent duplicate payment processing, the deduplication record must be visible globally and immediately. A gossip lag window means two regions can both process the same payment concurrently before either has seen the other's deduplication entry.

Framing this in CAP terms: these values require Consistency over Availability. The system must block or route to primary rather than serve a locally available but potentially divergent answer. They do not belong in a cross region cache at all, they belong in a globally consistent store (a single region primary with strongly consistent reads, a consensus based distributed system, or a globally synchronous database).

The whole ladder as one model.

Every rung of this ladder has been the same trade off at a different scale:
Rung 1: Memoization. Freshness vs. speed inside a single function call. The "region" is a local variable.
Rung 2: Redis in front of a database. The region is a server process vs. a database process in the same rack.
Rung 3: Write strategies. The region is the cache layer vs. the database, and you choose how and when they sync.
Rung 4: TTL design and HTTP caching. The region is the browser's local store vs. the server.
Rung 5: Stampede and coalescing. The region is the set of concurrent requests racing to the same origin.
Rung 6: Multi tier chain. The region is browser becomes CDN becomes Redis becomes DB, each further from the user and closer to truth.
Rung 7: Read your writes. The region is the primary vs. the replica, and the freshness window is replication lag.
Rung 8: Cold start and tag based invalidation. The region is a fully warmed cache vs. a cold one, and you fill safely and evict precisely.
Rung 9: Edge topology. The region is a global CDN edge network with per layer TTLs and purge coordination.
Rung 10: Multi region coherence. The region is two or more datacenters that cannot coordinate per read.

At every rung, the question was: how stale can this answer be, and what is the mechanism by which it eventually becomes true? The distance grew, the lag window grew, the coordination cost grew, and the set of values you could safely cache shrank. At rung 10, you have reached the outer boundary. Some values cannot be cached across regions at any TTL. Knowing which ones they are, and why, is the mark of a master.

The workflow (copy this).

Follow these steps to produce the lesson handle artifact.

Step 1: Set up the LWW simulation

Create a Python file (or language of your choice). Implement the three functions from the LWW section above: lww write, lww merge, and a function that prints the result. Configure a scenario where two regions independently write to the same key at nearly the same logical timestamp. Run it and capture the output.

Step 2: Force a visible conflict in LWW

Modify the scenario so that both writes are semantically meaningful decrements from the same base value. For example: inventory is 10, region A decrements by 1 (writes 9, ts=100), region B decrements by 3 (writes 7, ts=101). Merge and observe: the result is 7, not 6. Region A's decrement was dropped. Print a comment in the code that explains why the result is wrong.

Step 3: Add clock skew to LWW

Introduce a scenario where region A has a slightly ahead clock. Region A's write (ts=102) for the value "A was here" arrives after region B's write (ts=101) for "B was here," but region A's clock ran fast. With LWW, region A's value wins even if the write logically happened first. Confirm this in the output.

Step 4: Implement the G Counter

In the same file, implement the three G Counter functions: g counter increment, g counter merge, g counter value. Simulate two regions both incrementing their own slots simultaneously (no gossip between them). Merge in both directions, A merges B's state, and B merges A's state, and print both results. Confirm they are identical (convergence).

Step 5: Demonstrate idempotency of G Counter merge

Re merge the already merged state with one of the original states. Confirm the result does not change. This proves the CRDT merge is idempotent (safe to apply multiple times, as gossip may deliver duplicates).

Step 6: Write the cross region decision rule

In a separate markdown or comment block, write the decision rule. The rule must:
Name at least two value classes that must never be cross region cached
Explain why each class fails under LWW and why a CRDT cannot fully rescue it
State the CAP framing: these values require Consistency over Availability and must be served from an authoritative strongly consistent store
Name the acceptable divergence window (if any) for at least one value class that is safe to cross region cache

Step 7: Review the artifact for completeness

Read back your decision rule and ask: could a new engineer on the team determine from this rule alone whether any specific value they are considering caching should or should not go into the cross region cache? If the answer is no, add the missing specificity.

Produce the artifact.

The artifact is a two part document: the code demonstration and the written decision rule. The template below shows the shape; fill in the actual outputs from your simulation.

Pitfalls.

Pitfall 1: Using LWW for an additive counter

The tell: you store a page view count or an inventory decrement as a plain integer with a timestamp, replicate it across regions, and merge with LWW. Under concurrent increments from two regions, the merged value reflects only the increment from the winning region. Counts are silently lost.

Fix: use a G Counter for anything that is incremented from multiple regions simultaneously. The slot per region model captures every increment without coordination.

Pitfall 2: Trusting wall clock timestamps for LWW ordering

The tell: two servers in different regions have slightly different wall clocks. A write that is causally later (it happened after the other, in human time) has a lower timestamp because the writer's clock was running slightly behind. LWW picks the wrong winner. You see this in symptoms like "my update got overwritten even though I saved it last."

Fix: use hybrid logical clocks (HLC) or vector clocks for causal ordering rather than raw wall clock timestamps. HLC encodes both physical time and logical event ordering, making it robust to modest clock skew.

Pitfall 3: Assuming gossip is instant or reliable without verification

The tell: you design for a gossip convergence time of "a few seconds" based on a gut feeling or a best case benchmark, then discover in an incident that gossip lag spikes to 45 seconds under high write throughput or network degradation. Your divergence window was much larger than your product and business stakeholders understood.

Fix: measure gossip convergence time under realistic load and under degraded network conditions. Set explicit SLOs on divergence window. Alert when measured lag exceeds the SLO. Design the product to tolerate the worst case divergence window, not the average case.

Pitfall 4: Caching strongly consistent values across regions because "the TTL is short"

The tell: your bank balance is cached in the regional Redis with a TTL of 5 seconds because "five seconds of staleness is fine." Under concurrent withdrawal requests hitting two different regions, both regions serve the same pre withdrawal balance. Both withdrawals are approved. The account is overdrawn.

Fix: strongly consistent values do not become safe to cross region cache by reducing the TTL. The invariant violation is not about how long the value lives in the cache, it is about whether two regions can serve the same value to two concurrent writers and both approve operations that should have been serialized. The correct fix is to not cache these values cross region at all.

Pitfall 5: Over engineering CRDTs for problems that a single region authority solves more simply

The tell: your team implements a full PN Counter CRDT with a vector clock and causal history, deploys it across three regions, and spends two weeks debugging edge cases in the merge function, for a counter that only one region ever writes to. Or for a problem where the write rate is so low that routing every write to a single primary would add 80 ms of latency to two writes per minute.

Fix: CRDTs are the right tool when multiple regions genuinely write concurrently to the same logical value and LWW's conflict dropping is unacceptable. If only one region writes, LWW with a primary region authority is simpler and equally correct. Measure the actual multi writer concurrency before choosing a CRDT.

Pitfall 6: Conflating the gossip lag window with eventual consistency as a permanent state

The tell: you tell your team "this cache is eventually consistent" and leave it there, without specifying what "eventually" means in milliseconds, what the P99 convergence time is, or what happens if gossip is interrupted entirely (a partition). The term becomes a license to not think clearly about the divergence window.

Fix: always quantify "eventual." State the expected convergence time under normal conditions and the behavior under a gossip partition. Define whether you serve stale data indefinitely during a partition (availability favoring) or stop serving the key after a timeout and fall through to the origin (consistency favoring). The CAP trade off must be explicit and documented, not implicit in the phrase "eventually consistent."

Terms used.
Multi region: a deployment architecture where services and data stores run in multiple geographically distributed datacenters, routing users to the nearest region for low latency.
Cache coherence: the property that all caches in a distributed system eventually agree on the same value for a given key. Coherence does not require all caches to agree at every moment; it requires that they converge after a bounded divergence window.
Replication gossip: a class of protocols by which a write made at one node propagates to other nodes through a fan out mechanism, without requiring a central coordinator. Each node periodically shares its state with peers; the state spreads like a rumor.
Divergence: the state in which two or more cache replicas hold different values for the same key. Divergence is normal and expected during the gossip lag window; the goal of coherence is to bound the window and provide a merge strategy.
Last Write Wins (LWW): a conflict resolution strategy in which every write is annotated with a version marker (timestamp or logical clock), and on merge the entry with the highest version is kept and the other is discarded. Simple and fast; silently drops concurrent conflicting writes.
CRDT (Conflict free Replicated Data Type): a family of data structures whose merge operation is commutative, associative, and idempotent, guaranteeing that all replicas converge to the same state regardless of merge order or duplicate deliveries. Eliminates conflicts by construction rather than by discarding one side.
G Counter (Grow only Counter): the simplest CRDT. A map from region identifiers to non negative integers. Each region increments only its own slot. The value is the sum of all slots. Merge is element wise maximum. Guarantees all increments are captured without coordination.
Convergence: the property that all replicas of a CRDT will eventually reach the same state given the same set of operations, regardless of the order in which they were applied. Convergence is the core guarantee that makes CRDTs safe for multi region use.
CAP theorem: the observation that a distributed system cannot simultaneously guarantee all three of: Consistency (every read reflects the most recent write), Availability (every request gets a non error response), and Partition Tolerance (the system operates despite network partitions). Since partitions are unavoidable in multi region systems, the real choice is between Consistency and Availability during a partition.
Availability: in the CAP sense, the guarantee that the system returns a response (possibly stale) for every request, even if the response is not the most recent value. Multi region caches that serve local data during gossip lag are choosing availability.
Consistency: in the CAP sense, the guarantee that every read reflects the most recent write (or returns an error rather than stale data). Strongly consistent stores achieve this through coordination, consensus protocols, single region primaries, or synchronous replication, at the cost of latency or availability.
Partition tolerance: the ability of a distributed system to continue operating when network messages between nodes are delayed or dropped for an arbitrary period. Assumed always required in multi region deployments.
Divergence window: the interval of time between a write being committed at one region and that write being visible at all other regions. During this window, different regions may serve different values for the same key.
Origin: in the context of a cache chain, the authoritative data store from which all caches are ultimately populated. In multi region systems, the origin is often a single primary region or a globally consistent database.
Eventual consistency: a consistency model in which all replicas will converge to the same value given sufficient time and no new writes. Does not bound how long "eventually" takes; requires external specification of the expected convergence window.
Strong consistency: a consistency model in which every read reflects the most recent write. Requires coordination between the writer and the reader before the read is served.
Replication lag: the time between a write being committed at a primary and the write being visible at a replica. In multi region systems, replication lag is bounded below by the speed of light round trip between regions.

Going deeper.

Read:
The original Dynamo paper (DeCandia et al., 2007) describes the LWW and vector clock reconciliation strategies that underpin many multi region data stores. It is the canonical text for availability favoring distributed system design.
"Designing Data Intensive Applications" by Martin Kleppmann (Chapter 5, Replication; Chapter 9, Consistency and Consensus) gives a rigorous and readable treatment of the consistency spectrum, LWW hazards, and CRDTs.
The CRDTs technical report by Shapiro et al. (2011) formalizes the mathematical properties (commutativity, associativity, idempotence) that make CRDTs work. Dense but authoritative.

Practice:
Implement a PN Counter (two G Counters, one for increments and one for decrements). Try to enforce a "must not go below zero" constraint. Observe where the constraint breaks down under concurrent operations.
Simulate a gossip partition: two regions cannot communicate for 30 seconds, both receive writes, then reconnect. Implement both LWW and G Counter merge and compare the post partition state. What did each strategy lose or preserve?
Identify three caches in a system you work on or know well. For each one, write down: the gossip or replication mechanism, the expected convergence time, the worst case divergence window, and whether the value belongs to the "must not be cross region cached" class.

Bridge back through the ladder, the capstone synthesis:

You have now seen the freshness vs speed trade off at every distance:

At every rung, you were answering the same three questions:
How stale can this answer be, and for how long?
What event or mechanism closes the staleness window?
Which values are too dangerous to serve stale at this distance?

The answer to question 3 got narrower at each rung. By rung 10, you know that the set of values safe to cache cross region is genuinely smaller than the set of values safe to cache within a region, and that the boundary is not arbitrary but follows directly from the CAP constraints on coordination across geographic distances.

That is the complete model. Every caching decision you will ever make is a point on this ladder: a distance, a divergence mechanism, a reconciliation strategy, and a value class that defines whether the trade off is acceptable. The master practitioner moves through these three questions quickly and instinctively, and knows when to stop caching and start coordinating.


Part 24. Multi Region Coherence.

Multi region cache coherence.
Two geographically separated caches must agree on the same value, but they can't talk to each other on every read. This PoC shows two strategies: Last Write Wins (versioned, may conflict) and a CRDT G Counter (never conflicts, always converges).

Intuition.

Picture two whiteboards in different buildings. Two people can each write a number on their local whiteboard at any time. A courier runs between the buildings every few minutes and updates the "behind" board to match the "ahead" one. This is replication gossip.

The trouble: while the courier is in transit, both boards can be written, they diverge. When the courier arrives, which number wins? Two answers:
Last Write Wins (LWW): whoever wrote the higher version number wins. Fast, simple, but two writes at exactly the same version without the courier present create a conflict you have to resolve manually.
CRDT G Counter: instead of one shared slot, each building owns its own slot. The total is the sum of both slots. You never race over the same slot, so there is nothing to conflict. This is what a Conflict free Replicated Data Type (CRDT) gives you.

What's actually happening.

Replication and the CAP tradeoff. A distributed system can be Consistent (every reader sees the latest write), Available (every request gets a response), and Partition tolerant (survives network splits). The CAP theorem says pick two. Multi region caches typically choose AP: they stay available during a partition and accept eventual consistency, regions converge after the fact rather than blocking writes until all regions agree.

Last Write Wins. Each region stores. When region A writes, it increments its local version clock. When the gossip loop fires, it reads both regions, picks the one with the higher version, and writes it everywhere. If both regions had the same version but different values, that's a conflict, LWW arbitrarily picks one (here: region A) and discards the other. Data loss is possible if two concurrent writes at the same clock tick hit different regions before gossip runs.

CRDT G Counter. Each region owns exactly one slot in a shared Redis hash. Region A only ever increments; region B only ever increments. The merged total is always, in practice, just the current slot values since each region is the sole owner of its slot. There is no gossip required, no conflict possible, and the total monotonically increases: a property known as strong eventual consistency (SEC). The G Counter is the simplest CRDT; the same idea extends to PN Counters (positive/negative), OR Sets, and LWW Element Sets for richer data types.

Vector clocks vs scalar versions. This PoC uses a single integer version clock per region, a simplification of vector clocks (one counter per region in a vector). Scalar clocks work for single writer per region; vector clocks are needed when multiple writers can touch the same region and you want to distinguish causally related writes from concurrent writes precisely.

Walkthrough.

Two Redis namespaces, and a hash with fields a and b, simulate two geographically separate regions backed by the same local Redis instance (in production these would be separate Redis clusters in different datacenters).

Server (server.ts). Six routes, returns both regions' LWW records, the computed merged view (winner + conflict flag), the G Counter slots and total, and the last 30 events from a log ring buffer stored in Redis., writes to one region, incrementing that region's version clock., manually triggers the gossip logic: reads both regions, picks the higher version, writes the winner to both. Also detects and flags a conflict (equal version, different values)., calls HINCRBY on the caller's slot in the G Counter hash. No synchronization needed., clears all keys and re seeds the demo.
Background setInterval every 2 s, runs the same gossip sync logic automatically so you can see convergence happen without clicking.

If Redis is unreachable the server returns 503 with a hint to spin up the Docker profile.

Client (Demo.tsx). Polls every 1.5 s. Two panels side by side:
LWW panel, shows each region's value and version. A green "Converged" badge shows the merged value; a red "Conflict" badge appears if both regions are at the same version with different values. Write different values to A and B (e.g., 150 and 999), then watch the gossip loop converge them automatically, or click "Sync now."
G Counter panel, shows each slot and the running total. Increment A and B independently; the total always adds up correctly. No sync needed, no conflict ever shown.
Event log, shows every write, sync, and increment with a timestamp, colored by type, so you can trace exactly what happened and when.

Key interaction to try: Write 150 to region A and 999 to region B within 2 seconds (before gossip fires). Both panels will briefly diverge. The LWW merged view will show a conflict if the versions matched, or will resolve automatically in the next gossip tick. The G Counter panel will show the increments independently and sum them with no drama.

Tools.
Fastify, HTTP server; registers all six routes under the prefix. Use it to inspect request/response shapes via Fastify's built in Pino logger.
ioredis, the Redis client; GET, SET, HSET, HINCRBY, LPUSH, LTRIM are the primitives at work here. Use in a terminal to watch every command in real time.
Zod, validates POST body shapes at the edge; a malformed write returns a 400 with the exact failing field.
redis cli, to inspect G Counter slots; to read a raw LWW record as JSON; to dump the full event log., streams every Redis command as it happens; indispensable for watching the gossip loop fire and verifying that HINCRBY only ever touches one slot.
Chrome DevTools becomes Network, set a filter on and watch the 1.5 s poll requests; inspect the state response to see the live convergence in raw JSON before the UI renders it.
Chrome DevTools becomes Application becomes Local Storage, not used here, but the mental model of "each tab is a 'region'" with BroadcastChannel for gossip is a useful analogy for understanding multi region caches at the browser tier.
curl / HTTPie, fire to both regions back to back to create a deliberate divergence, then poll to watch the version and conflict fields update.
Docker Compose, spins up the Redis container this PoC requires; without it every route returns 503.


Part 25. Debug.

Caching & Invalidation: Debugging at Staff Level.
A cache bug rarely announces itself as a bug, it announces itself as "the data is wrong," "the site is slow," or "that user saw something they shouldn't have," and your first job is to recognize that a cache is even in the story. Debugging this layer is the discipline of proving where the second source of truth started disagreeing with the first.

Most bugs throw. Cache bugs serve, confidently, quickly, and wrongly. There is no stack trace for "this entry is thirty seconds stale," no exception for "this personalized page got cached in a shared layer." The failure is a correct looking answer that happens to be from the wrong moment or the wrong tier. So debugging caches is less about reading crashes and more about establishing which copy answered and whether it was allowed to. This playbook is how a staff engineer does that under pressure.

How this layer fails.

The failures cluster into a small number of characteristic shapes. Learning to name the shape from the symptom is half the battle:
Staleness (the entry is old). The origin changed; the cached copy didn't get the memo. The user sees yesterday's price, the old title, the deleted comment. This is the default cache failure and the one everyone expects, which is exactly why the other shapes fool people.
Read your writes violation (the entry is old for the one person who can't tolerate it). A user saves, reloads, and sees the pre save value because their read hit a cache entry or a replica that hadn't caught up. The system is "working as designed" and the user is certain the save failed. Technically staleness, but psychologically a different, more urgent bug.
Cross user leak (the entry is someone else's). A personalized response, one user's account page, cart, or token, got stored in a shared tier keyed only by URL, and the next user requesting that path is served the first user's data. This is not a performance bug; it's a security incident wearing a caching costume, and it is the single most dangerous thing this layer does.
Stampede / thundering herd (the cache stopped protecting the origin). A hot key expired under concurrency, every in flight request missed at once, and they all hammered the origin simultaneously, often cascading into an origin outage precisely at peak load. Presents as a latency spike and origin saturation, not as "wrong data."
Eviction storm (the working set stopped fitting). Memory hit the ceiling, the eviction policy started throwing out entries as fast as they're created, and the hit ratio collapsed. You're now paying origin cost for values you computed one second ago and immediately discarded.
Invalidation gap (the delete didn't reach everywhere). The write invalidated one tier but not another, the app cache cleared but the CDN edge didn't, or the edge cleared but a warm origin shield refilled it with the old copy. Staleness that survives a purge you know you issued.
Key fragmentation (the hit ratio silently rotted). Something got folded into the cache key that shouldn't be, a timestamp, a request ID, an un normalized query param, an unexpected Vary, multiplying entries and shattering the hit ratio without any error anywhere.
Clock driven weirdness (freshness math on a wrong clock). A skewed clock makes TTLs expire early, live too long, or makes cross region Last Write Wins silently drop the newer write. Freshness behaves impossibly because the substrate lied about now.

The triage sequence.

The first fifteen minutes have an order, and the order exists because each step either localizes the fault or rules out a whole class cheaply before you spend expensive attention:
Classify the symptom into wrong data vs slow vs leaked, first, before touching anything. These three point at disjoint failure sets. Wrong data becomes staleness / invalidation / read your writes. Slow becomes stampede / eviction / miss cascade. Leaked becomes the security shape, which changes everything about how you proceed (see "When to stop"). Misclassifying here sends you debugging the wrong layer for an hour, so you spend thirty seconds getting it right.
Establish whether a cache is even in the path, and which one. Read the response headers off the wire and find which tier served it (the Age header, the vendor cache status header, whether you're being handed a or not). Bypass the cache once, fetch straight from the origin, and see if the symptom vanishes. If bypassing the cache fixes it, you've confirmed the cache is the culprit and localized the layer. If it doesn't, the cache is innocent and you've saved yourself from debugging it.
Check what changed recently. Cache behavior is stable until something perturbs it: a deploy that altered a cache key or TTL, a config change to an eviction policy, a traffic surge, a Redis restart that emptied the keyspace. Overlay the symptom's start time against deploy markers. The vast majority of cache incidents begin at a deploy, and finding that correlation often is the diagnosis.
Read the vital signs in the right order for the symptom class. For slow: hit ratio and origin request rate overlaid (collapsed ratio = eviction or fragmentation; spiked origin with intact ratio = stampede). For wrong data: whether the write path fires an invalidation at all. For leaked: the private/public marking and the cache key at the shared tier. You look at the gauge the symptom class points to, not every gauge.

The logic of the order: you classify (cheap, decisive) becomes confirm the cache is guilty and which one (cheap, eliminates innocent layers) becomes find the perturbation (usually the answer) becomes then read the detailed instruments (expensive attention, now aimed).

Localizing the fault.

The whole search space is the chain, browser becomes CDN edge becomes origin shield becomes app cache / Redis becomes database replica becomes primary. Debugging efficiently means cutting that chain in half, not walking it end to end:
Bypass bisection. The fastest cut. Request the same resource with caching progressively disabled from the outside in: as a cache busting URL (defeats the edge), then directly against the origin (defeats the CDN entirely), then with the app cache disabled for that request if you have a flag for it. The layer at which the symptom disappears is the layer holding the bad copy. One or two requests can eliminate half the chain.
Vantage bisection. Fetch the same URL from different observers, an authenticated vs anonymous user, two different regions, origin direct vs through the CDN, and diff the responses and headers. Where the answers diverge is where the offending tier lives. A leak shows up here instantly: the same URL returning different users' data depending on who asks means a shared tier is keyed wrong.
Key bisection for fragmentation. When the hit ratio rotted, the question is "what's in the key that shouldn't be?" Enumerate the actual distinct keys being written for one logical resource (via keyspace scanning or by logging the computed key). If you expected one key and find thousands, something request specific leaked into it, bisect by stripping key components until the cardinality collapses back to what you expected.
Time bisection for staleness. Read the Age header or the entry's remaining TTL. If Age is well under, the entry is fresh and your bug is not staleness, it's an invalidation gap (the entry should have been deleted on a write and wasn't). If Age is near, it's ordinary TTL staleness. That one number splits "the TTL is too long" from "the invalidation never fired," which are completely different fixes.

The meta principle: every bisection here exploits the fact that the chain is ordered and observable at each hop. You never have to reason about the whole chain at once; you only have to find the one hop where the answer changes.

The hard bugs.

These are the ones that eat days. Each has a signature and a way a staff engineer corners it.
The cache aside update race. Two requests interleave: a reader loads the old value from the DB, then a writer updates the DB and refreshes the cache, then the slow reader finally writes its stale value into the cache, leaving it wrong indefinitely, long after every write has settled. The signature is staleness that survives correct writes and never self heals until the TTL expires. You corner it by reproducing under MONITOR and reading the command sequence: the tell is a cache write with no corresponding fresh read behind it, ordered after the real update. The fix is the invalidate on write discipline (delete, don't update), which removes the racy write entirely, but you have to see the race to trust that fix.
The read your writes ghost. Reproduces only for the user who just wrote, only for a few seconds, only sometimes, because it depends on which replica or cache entry their read happened to land on. Classic heisenbug: it vanishes when you slow down to inspect it, because the replica catches up in the pause. You corner it not by catching it live but by reasoning about the topology: a write to primary plus a read that can hit a lagging replica or an un invalidated cache entry is sufficient to produce it, deterministically, in your head. Then you reproduce it on purpose by forcing the read to the replica immediately after the write. The fix is session pinning or synchronous invalidation.
The correlated expiry stampede. A thousand keys were populated together (a deploy warm up, a bulk import) and all carry the same TTL, so they all expire on the same tick and stampede in unison, an outage that recurs on a clock like interval and is invisible between occurrences. Single key concurrency tests never catch it because the pathology is across keys. You corner it by looking at origin load periodicity: a spike every N minutes, N matching a TTL, is the fingerprint. The fix is jittered TTLs so the herd disperses across time.
The invalidation gap phantom. You issue a purge, it reports success, and the content is still stale, because a warm origin shield refilled the edges from its own un purged copy, or one tier's purge silently no op'd. The signature is "I definitely invalidated this and it's still wrong," which makes engineers doubt their own eyes. You corner it with vantage bisection across layers: fetch from the edge, then force fetch from behind the shield, then origin direct, and find the layer still holding the corpse. The durable fix is often to sidestep purge entirely with content hashed/versioned URLs, new content, new name, nothing to invalidate.
The clock skew coherence bug. Two regions running Last Write Wins, one with a drifting clock, and the "older" timestamp is actually the newer write, so reconciliation silently drops real data, non deterministically, in a way no application log will ever show as an error. This is the nightmare because the fault is outside your code entirely. You corner it by refusing to trust the timestamps: check NTP sync on the nodes first, and when you find skew, you've found a whole class of "impossible" divergences at once. The design level fix is to stop relying on wall clock ordering, use a CRDT or a strongly consistent store for the values that can't tolerate a dropped write.

False trails.

Some symptoms in this domain reliably point the confident debugger at the wrong cause. Knowing them in advance saves the wasted hour:
"The database is slow, so it's a database problem." Often the DB is slow because the cache stopped absorbing reads, a collapsed hit ratio or a stampede is driving origin load the DB was never provisioned for. The DB is the victim, not the culprit. Check the hit ratio before you tune a single query.
"Latency is fine on average, so caching is healthy." Averages are where cache tail latency goes to hide. A stampede or a miss cascade lives entirely in p99; the mean stays flat while a slice of users suffers badly. Trust percentiles and traces, never the average.
"I lowered the TTL and it's still stale." If the entry is stale before its TTL should expire, or stays stale after you shortened it, the problem was never the TTL, it's an invalidation gap or a clock issue. Endlessly shrinking the TTL is the reflexive wrong move; it masks the symptom slightly while never touching the cause, and eventually it just recreates a stampede.
"Clearing the cache fixed it, so the cache was the bug." A flush fixes any stale data symptom temporarily regardless of root cause, including bugs where the real fault is a write path that fails to invalidate. "It came back after a while" means you treated the symptom; the invalidation logic is still broken and will re stale on the next write.
"It only happens in production, so it's an environment problem." Cache bugs are disproportionately prod only by nature, staging has one instance (no cross instance staleness), low concurrency (no stampede), a warm small keyspace (no eviction), and one region (no coherence). The prod only ness isn't a red herring pointing away from caching; it's a confirmation that you're looking at a concurrency, scale, or topology dependent cache failure that staging structurally cannot reproduce.

When to stop debugging.

Root causing is a luxury that customer impact can revoke. The staff level judgment is knowing the moment to stop understanding and start stabilizing, and doing it without destroying the evidence you'll need later.

Mitigate first the instant it's a leak. A cross user data leak is not a bug you get to calmly root cause with users exposed. The moment triage classifies the symptom as "one user seeing another's data," you stop investigating and stop the exposure, pull the offending response out of the shared cache, flip the endpoint to / bypass, or disable the shared tier for that path. Understanding how the personalized response got shared can wait; every second it's live is another disclosure. This is the one failure where mitigation unambiguously precedes diagnosis.

Rollback first when a deploy is the perturbation. If triage step 3 pins the symptom's start to a specific release and users are actively harmed, roll back and investigate the reverted diff at leisure. You do not owe production a live root cause. A cache key or TTL change is trivially reverted and the pressure evaporates the moment traffic returns to the known good behavior.

Stabilize a stampede before you explain it. An origin buckling under a herd needs the pressure relieved now, serve stale while you fix, add the coalescing guard, or shed load, before you sit down to understand which key expired and why. A saturated origin can take everything down while you're still reading traces.

Preserve evidence while you mitigate, this is the part amateurs skip. Before you flush the cache (which destroys the stale entry that is your evidence), capture it: dump the offending key's value and TTL, save the response headers, screenshot the dashboard at the moment of failure, note the exact timestamps. A flush that fixes the symptom also erases the proof of what went wrong, and you'll be reconstructing it from nothing at the postmortem. The discipline is: capture, then mitigate, then root cause, snapshot the crime scene, stop the bleeding, and only then investigate with the evidence safely in hand. A cleared cache is a cleared witness.

The through line of stopping well: mitigation and diagnosis are separate jobs, and conflating them gets people hurt. You stabilize to end the impact, you preserve to enable the postmortem, and you root cause on your own schedule once no user is paying for your curiosity.

See also.
Tools, the instruments this playbook reaches for
Concepts ladder, the ten rungs whose failures these are
Dictionary, every term used here, defined
L03: cache aside & write strategies
L05: cache stampede & coalescing
L07: read your writes consistency
Sibling guides: Incident response Distributed systems Debugging


Part 26. Tools.

Caching & Invalidation: Tools.
The cache is a second source of truth you cannot see with the naked eye, these are the instruments that let you watch it agree, disagree, and lie, so you can prove what it is doing instead of guessing.

The hard truth of caching is that the layer works silently when it works and silently when it fails. A stale entry does not throw. A cross user leak does not log an error. A stampede looks, from inside one request, like an ordinary slow call. So the entire discipline of operating caches comes down to making the invisible visible: turning hit ratios, TTLs, key cardinality, purge propagation, and staleness windows into numbers you can read on a dashboard before an incident, not reconstruct from a customer complaint after one. This page is the instrument panel, what each gauge measures, how a staff engineer actually reads it, and the blind spot every gauge has.

The toolbox at a glance.

Core tools, deeply.

Hit ratio metrics, the vital sign.

What it is. Every serious cache exposes a running count of hits and misses. Redis reports keyspace hits and keyspace misses under; CDNs report a hit ratio (and often a breakdown of hit / miss / stale / revalidated) in their analytics. The ratio of hits to total lookups is the single number that says whether the cache is doing its job.

How a staff engineer uses it. Not as a vanity metric to celebrate a high number, but as a derivative. The absolute hit ratio matters less than its rate of change. A hit ratio that quietly slid from 94% to 71% over a deploy is the fingerprint of a cache key change that fragmented your entries, a TTL someone shortened, or an eviction policy now churning under memory pressure. You watch the slope, alert on the drop, and correlate it against deploy markers. You also read hit ratio per key class, never just globally, a fleet wide 90% can hide a critical endpoint sitting at 20% because someone folded a per request timestamp into its key.

Power move. Put the origin's request rate on the same chart as the cache hit ratio, inverted. When they move together, hit ratio down, origin load up, in the same instant, you have proof the cache stopped absorbing traffic and the exact timestamp it happened. That single overlay collapses hours of speculation into one glance.

Blind spot. Hit ratio cannot tell you whether the hits were correct. A cache serving stale or leaked data has a beautiful hit ratio, arguably a better one, because it never bothers the origin to check. High hit ratio is consistent with catastrophic staleness. This gauge measures whether the cache answered, never whether it told the truth.

Response header inspection, the freshness microscope.

What it is. For HTTP caching, the response headers are the contract: (with, private, public), the Age header showing how long a shared cache has held the copy, ETag/ for revalidation, Vary declaring what fragments the key, and vendor style headers naming which layer served the response. on a URL, or the Network panel in browser DevTools, shows you all of it.

How a staff engineer uses it. When one URL is stale for one user, you stop theorizing and read the actual headers off the wire. You compare what the origin sent against what the caches did: an Age climbing toward tells you the copy is genuinely old; a missing from a personalized response is a leak waiting to happen; a you didn't expect explains a shattered hit ratio. The move is to fetch the same URL from multiple vantage points, origin directly, through the CDN, as an authenticated vs anonymous user, and diff the headers.

Power move. Request the same resource twice back to back through the shared cache and watch the Age header. If it resets to near zero on the second call, you caught a revalidation or a miss; if it climbs monotonically, you're being served one aging copy, and now you know the freshness window with a stopwatch instead of a guess.

Blind spot. Headers describe intent and one hop's behavior, not the whole chain's state. A correct on the origin response tells you nothing about a misconfigured CDN rule that overrides it, or an intermediate proxy caching against instructions. Headers tell you what should happen; they cannot confirm what every layer in the path actually did.

and SLOWLOG, the wiretap and the confession log.

What it is. MONITOR streams every command the Redis server receives in real time. SLOWLOG records commands that exceeded a latency threshold. Together they answer "what is the application actually asking Redis to do?", which is frequently not what the code appears to do.

How a staff engineer uses it. MONITOR is how you catch the caching layer red handed: the GET that never has a matching SET (population is broken), the write path that updates the DB but never invalidates the key (the source of your stale reads), the same key fetched forty times in one request (a missing in process memo). You run it briefly against a staging Redis while reproducing a bug, read the command stream like a transcript, and see the lie in the sequence. SLOWLOG is for the other failure: a or a giant SMEMBERS blocking the single threaded server and stalling every other request.

Power move. Reproduce the exact user action once while MONITOR runs, then read the command sequence as a story. The bug in cache aside code is almost always visible as a missing or misordered command, a delete that never fires, an update that races a read, and seeing the raw sequence makes the race concrete in a way that reading the source never does.

Blind spot. MONITOR is a genuine performance tax, it forces the server to fan out every command to your stream, so it lies about the very latency you might be measuring and must never be left running against a busy production instance. It also shows you commands, not why the app sent them; it catches the symptom in the wire, not the branch in the code.

Redis INFO and keyspace analysis, the memory X ray.

What it is. INFO dumps the server's internal state: memory used vs the configured max, eviction counts, connected clients, keyspace sizes per database, and the hit/miss counters. The helpers and sample the keyspace to find the entries eating memory or taking the most traffic, and SCAN walks keys incrementally without the blocking hazard of KEYS.

How a staff engineer uses it. When the miss ratio jumps for no code reason, this is where you look: you're almost certainly hitting the memory ceiling and the eviction policy is now throwing out entries faster than they earn their keep. INFO shows the eviction counter climbing and memory pinned at the max. finds the one accidentally unbounded collection that's crowding everything else out. The staff instinct is that a sudden miss ratio change is usually an eviction story, not a traffic story.

Power move. Track the eviction counter as a rate, not a total, and alert on it crossing zero. Any sustained eviction under an allkeys policy means your working set no longer fits, you are now paying origin cost for entries you just computed and immediately discarded, the worst of both worlds, and you want to know the hour it started, not discover it in a capacity review.

Blind spot. SCAN and the sampling helpers give you a point in time, probabilistic picture. samples; it can miss a key that's hot in bursts. And none of it reasons about correctness or TTL design, it tells you what's in memory and what's being evicted, never whether those TTLs were the right bet.

CDN analytics and the purge API, the edge's black box recorder.

What it is. The CDN's own dashboard reports hit/miss/stale ratios per region and per cache rule, and its purge mechanism (plus purge logs, where available) is how you invalidate content across the edge. The edge is the one tier you cannot SSH into, so its analytics are your only window.

How a staff engineer uses it. After a deploy, the question is never "did I purge?" but "did the purge reach every layer?" A CDN with an origin shield tier can leave the shield warm after an edge only purge, so edges refill from a stale shield and users still see old content while your purge reported success. You read the edge analytics per region to confirm freshness propagated, and you treat a purge as an operation with latency and a failure mode, not an instantaneous fact. For content that must be right, you prefer versioned/content hashed URLs so there is nothing to purge, the new asset simply has a new name.

Power move. Bake a build identifier or version stamp into cacheable responses (a header or a hashed filename) so that after a deploy you can tell, from the response alone, whether you're being served the new build or an old cached one, turning "is the purge done?" from a nervous wait into a single observable check.

Blind spot. You are reading the vendor's aggregate, sampled view, usually with reporting lag. It cannot show you one specific user's edge node in real time, and it rarely proves a negative, that no stale copy survives anywhere in a global fleet. The edge's honesty ends where its dashboard's granularity does.

Distributed tracing across tiers, the miss cascade map.

What it is. Tracing attaches a span to each hop of a request, so a single slow request becomes a timeline: browser becomes CDN becomes app cache becomes Redis becomes database. Each cache lookup can be its own span annotated with hit or miss.

How a staff engineer uses it. The multi tier chain's characteristic pain is the tail: p50 is fine, p99 is terrible, and the average hides it. Tracing lets you pull the slow traces specifically and see the cascade, which tier missed, how far outward the miss travelled toward the origin, and where the milliseconds actually went. You instrument each tier's lookup as a span with a hit/miss tag before you need it, so that when the tail lights up you're reading a map instead of drawing one.

Power move. Tag each cache span with hit/miss and the key class, then filter your slow traces by "app cache miss." The shared shape of the expensive requests jumps out immediately, usually one endpoint, one key pattern, one tier, and you've localized a fleet wide latency problem to a single cache in minutes.

Blind spot. Tracing is typically sampled, so a rare stampede or a once an hour cold fill can slip between sampled traces entirely. And a span tells you a tier missed; it does not tell you why the entry wasn't there, evicted, expired, never populated, or purged all look identical from the span alone.

The load/concurrency harness, the stampede simulator.

What it is. A test rig that fires many simultaneous requests at a single freshly expired key against a counting origin, an origin that increments a counter each time it's actually called. It's the only tool that makes a stampede reproducible on demand instead of waiting for one in production.

How a staff engineer uses it. You use it to prove coalescing works before you ship it, not to admire throughput. The test asserts a hard invariant: N concurrent requests to one expired key must result in exactly one origin call, not N. Without the counting origin you'd never notice that your "single flight" collapses correctly on the happy path but re stampedes the instant the recompute throws. This harness is how single flight, jittered TTLs, and early recomputation stop being claims and become verified behavior.

Power move. Make the counting origin slow on purpose and assert on the count, not the latency. Coalescing bugs hide in the window between the first miss and the first populate; a slow origin widens that window until the bug is deterministic instead of a one in a thousand race you can never reproduce.

Blind spot. A harness models the stampede you thought of. It won't surface the cross key correlated expiry (a thousand keys populated together all expiring on the same tick) unless you specifically build that scenario, and it runs in a clean environment free of the eviction pressure and network jitter that shape a real production herd.

Clock/NTP verification, the freshness foundation.

What it is. Every TTL decision is arithmetic on wall clock time, so the machines must agree on the time. Checking NTP synchronization status confirms the clocks that decide "is this entry still fresh?" are actually aligned.

How a staff engineer uses it. This is the tool you reach for when freshness behaves impossibly, entries expiring seconds after they're written, or living well past their TTL, or cross region coherence producing orderings that make no sense. Before spelunking the cache logic, you rule out the substrate: a node with a skewed clock computes against a wrong now, and every freshness decision it makes is quietly corrupted. It's a five minute check that saves a day of chasing a bug that was never in your code.

Power move. When two regions disagree about which write is newer under a Last Write Wins scheme, check the clock skew first. LWW is only as trustworthy as the timestamps it compares; a few seconds of drift silently drops the "older" write that was actually newer, and no amount of staring at the merge logic will reveal a fault that lives in the clock.

Blind spot. NTP confirms the clocks are close; it cannot make them identical, and it cannot rescue a design that assumed perfectly ordered global time. It tells you the substrate is sane, not that your coherence strategy tolerates the drift that remains.

Choosing under pressure.

When the pager goes off, the tool you reach for first is dictated by the shape of the symptom, not by preference:
"Users report stale data / just saved changes vanish." Header inspection first, read, Age, and which layer served it off the wire for the exact URL and user. This is usually a read your writes violation or a missing invalidation, and the headers localize it to a tier before you touch any code. Then check whether the write path fires an invalidation at all (MONITOR in staging).
"Latency spiked / the origin is on fire." Hit ratio and origin request rate on one overlaid chart, first move. Either the hit ratio collapsed (a key fragmentation or eviction story, go to INFO and keyspace analysis next) or a hot key expired and stampeded (go to the concurrency harness to confirm coalescing regressed). The overlay tells you which of the two in one glance.
"One user is seeing another user's data." Stop and treat it as a leak, not a caching quirk, header inspection for a private/public mistake and a Vary/cache key review at the shared tier. This is the one failure where you mitigate first (see the debugging playbook) and investigate second, because every second it continues is another exposure.
"Freshness is behaving impossibly, expiring early or never." Clock/NTP check before anything else, because a skewed clock corrupts every TTL decision downstream and mimics a dozen other bugs. Rule out the substrate, then look at TTL design.

Setup that pays rent.

The staff move is that the incident is not the time to add instrumentation, by then the evidence you needed has already streamed past. You configure these before you need them, so a 2 a.m. investigation is a matter of reading gauges rather than installing them:
Hit ratio and origin request rate on a shared dashboard, per key class, with deploy markers. Global aggregates hide the one endpoint that's broken. Per class visibility and deploy annotations are what let you say "it started with the 14:03 release" instead of "sometime this week."
A per tier hit/miss span tag in your tracing, wired at every cache lookup. Adding it during a tail latency incident means you have no historical traces to compare against. Wire it once and every future investigation starts with a map.
Eviction rate and memory headroom alerts on Redis. Sustained eviction is the silent hit ratio killer. An alert on eviction rate crossing zero warns you while there's still headroom to act, instead of after the miss storm has already hammered the origin.
A version/build stamp baked into cacheable responses. This is the cheapest possible way to answer "is this the new content or a stale copy?" after every deploy, trivially added in advance, impossible to retrofit onto content already sitting in a global edge cache.
A standing load/concurrency harness in CI for your hottest keys. Coalescing and jittered TTL protections rot silently; a refactor removes the single flight guard and nothing fails until the next traffic spike. A harness that asserts "one origin call for N concurrent misses" catches the regression at merge time, not in production.
NTP monitoring on every node that computes freshness. A clock alert is a one line configuration that turns a class of impossible seeming, day consuming bugs into an obvious, self announcing one.

The pattern across all six: the difference between a staff engineer and a strong mid level one during a cache incident is rarely raw debugging speed. It is that the staff engineer instrumented the system months earlier, so the incident is a reading exercise, not an archaeology one.

See also.
Concepts ladder, the ten rungs these tools serve
Debugging at staff level, the playbook that puts these instruments to work
Dictionary, every term used here, defined
L05: cache stampede & coalescing
L06: multi tier caching
Sibling guides: Redis Backend performance SRE & reliability


Part 27. Dictionary.

Caching & Invalidation, Speed Without Lying, Dictionary.

Every term used across all ten lessons of this guide, defined in plain English and listed roughly alphabetically.
Availability: The property of a system that continues to respond to requests even during partial failures. Caching can improve availability by serving stale data when the origin is temporarily unreachable, trading correctness for liveness.
Application cache: A cache that lives inside the application process itself, typically a hash map or in memory data structure. Fast because there is no network hop, but private to one process instance and lost on restart.
Browser cache: Storage built into the web browser that saves HTTP responses (HTML, CSS, JS, images) so they can be reused without a network request. Controlled primarily by headers sent by the server.
Cache: A faster copy of data stored closer to the consumer than the original source. Its sole purpose is to reduce the cost, time, compute, or money, of repeated access to slower storage.
Cache aside (lazy loading): A pattern where the application code is responsible for all cache interactions. On a read, the app checks the cache; on a miss it reads the origin and writes the result into the cache itself. The cache is populated only as data is actually requested.
Cache coherence: The property that all caches in a distributed system agree on the same value for a given key at the same time. Full coherence is expensive or impossible across regions; most systems accept bounded staleness instead.
Cache Control: An HTTP response (and request) header that instructs browsers and intermediate caches how to store and serve a response. Composed of directives such as, private, and.
Cache hit: The event where a requested key is found in the cache with a valid, unexpired value. The caller gets the fast copy without reaching the origin.
Cache key: The identifier used to look up a cached entry. In HTTP caching the key is typically the request URL plus selected headers (e.g., ). In application caches it is whatever string you construct to represent a unique query.
Cache miss: The event where a requested key is not found in the cache, either it was never stored, it has expired, or it was evicted. The caller must fall through to the origin to get the value.
Cache stampede: See Thundering herd. A stampede specifically refers to the burst of origin requests caused by a single popular key expiring under concurrent load.
CAP theorem: A theoretical result stating that a distributed system can guarantee at most two of three properties simultaneously: Consistency, Availability, and Partition tolerance. Under a network partition, a system must choose between serving possibly stale data (availability) or refusing to respond (consistency).
CDN (Content Delivery Network): A geographically distributed network of servers, called edge nodes or points of presence, that cache and serve content close to end users. CDNs reduce latency and origin load for static and cacheable dynamic content.
Cold start: The state when a cache has no valid entries, typically after a deployment, a full purge, or a restart. Every request is a miss, sending a surge of traffic to the origin.
Consistency: In the context of caching, the degree to which a cached value reflects the current state of the source of truth. Strong consistency means the cache never serves an outdated value; eventual consistency means it will converge to the correct value after some bounded delay.
Consistency spectrum: A continuum from strong consistency (reads always reflect the latest write) through read your writes and monotonic reads down to eventual consistency (stale reads allowed, convergence guaranteed later). Caching decisions should be made with an explicit position on this spectrum in mind.
Content hashed filename: A technique where the filename of a static asset (e.g., app.a3f9c1.js) includes a hash of its contents. Because the URL changes whenever the content changes, the asset can be cached forever with a very long; invalidation is implicit through URL change rather than cache purge.
Convergence: The eventual state where all replicas or caches arrive at the same value after all updates have propagated. A system is convergent if, given no new writes, all nodes will eventually agree.
CRDT (Conflict free Replicated Data Type): A data structure designed so that concurrent updates from multiple nodes can always be merged without conflict, producing a deterministic result regardless of order. CRDTs achieve convergence without coordination, at the cost of restricting what operations are expressible.
Cross user leak: A cache bug where one user's private or personalized data is served to a different user. Typically caused by caching a response that varies per user under a shared cache key. Prevented by marking responses private and ensuring user specific data is never stored in a shared cache.
Database buffer pool: The in memory cache maintained by a relational database engine that holds recently accessed data pages. Queries served from the buffer pool avoid disk I/O and are substantially faster; this cache is managed entirely by the database, not by application code.
Divergence: The state where two caches or replicas hold different values for the same key. Some divergence is normal and expected in eventually consistent systems; the question is how wide the window is and whether it is bounded.
Durability: The guarantee that a committed write will survive failures such as crashes or power loss. Write behind caching improves write throughput by acknowledging writes before they reach durable storage, which trades durability for speed.
Edge cache: A cache located at a CDN edge node, geographically close to the end user. It is the first layer of a multi tier cache chain and has the lowest latency for cache hits.
Edge node: A single server or cluster within a CDN's network, located in a specific geographic region. Edge nodes serve cached content to nearby users and forward misses to an origin shield or directly to the origin.
Edge only purge: A cache invalidation that removes a key from all edge nodes but leaves it intact in the origin shield and any deeper caches. Faster and cheaper than a full purge; appropriate when only the outermost layer needs refreshing.
Event based invalidation: A strategy where the cache is invalidated in response to a specific domain event, a database write, a webhook, a message queue event, rather than waiting for a TTL to expire. More precise than time based invalidation but requires the event source to be wired to the cache layer.
Eviction: The removal of an entry from the cache to free space for new entries. Eviction is distinct from expiration: an entry may be evicted before its TTL expires if the cache is full.
Eviction policy: The algorithm a cache uses to decide which entries to remove when it is full. Common policies include LRU (least recently used), LFU (least frequently used), and random eviction.
Eventual consistency: A consistency model in which a cache or replica is allowed to serve stale data, with the guarantee that it will eventually reflect all committed writes given sufficient time and no new updates.
Freshness vs speed trade off: The core tension of caching: a longer TTL means faster responses and less origin load, but users may see older data; a shorter TTL means fresher data but more cache misses. Every cache decision is a deliberate position on this trade off.
Full purge: A cache invalidation that removes a key from every layer of the cache hierarchy, edge nodes, origin shield, and any intermediate caches. Ensures global consistency but is slower and more expensive than edge only purge.
G Counter: A specific CRDT that models a counter that can only be incremented. Each node maintains its own count; the global value is the sum of all node counts. G Counters converge automatically because merging is a simple max per node operation.
High cardinality: The property of a cache key space that has many distinct values, for example, one key per user ID, or per product ID, per time bucket. High cardinality means the cache stores many distinct entries and individual entries are accessed less frequently, reducing hit rate for any given key.
Hit rate: The fraction of cache lookups that result in a cache hit, expressed as a percentage. A higher hit rate means more requests are served from the fast copy and fewer reach the origin. Hit rate is the primary metric for cache effectiveness.
Hot key: A cache key that receives a disproportionately large share of requests, for example, the entry for a trending product or a viral post. Hot keys are especially vulnerable to stampede on expiration and can overwhelm a single cache node.
In process cache: A cache that runs in the same process as the application, holding data in local memory. Zero network latency but invisible to other processes and lost on restart. Also called an application cache or local cache.
Invalidate on write: A write strategy where the corresponding cache entry is deleted (rather than updated) whenever the underlying data changes. The cache is repopulated lazily on the next read. Simpler and safer than update on write because it avoids race conditions between the write and the cache update.
Invalidation: The act of marking or removing a cache entry as no longer valid. Invalidation is how caching systems stop lying, it is the mechanism that eventually reconciles the cache with the source of truth.
Jitter: A small random offset added to TTL values to prevent many keys from expiring at exactly the same moment. Without jitter, synchronized expiration can cause correlated stampedes; jitter spreads the expiration load over time.
Key/value store: A data store whose entire interface is and. Redis is the most widely used networked key/value store for caching; in process dictionaries are key/value stores as well.
Last Write Wins (LWW): A conflict resolution strategy where the most recent write, determined by a timestamp or logical clock, is treated as the authoritative value. Simple to implement but can silently discard writes if clocks are skewed or writes arrive out of order.
LRU (Least Recently Used): An eviction policy that removes the entry that has gone the longest without being accessed. Based on the assumption that recently used data is more likely to be needed again soon.
max age: A directive specifying how many seconds a response may be stored and reused by a browser or private cache before it is considered stale. For example, allows reuse for one hour.
Memoization: The simplest form of caching: store the return value of a function call keyed by its inputs, and return the stored value on subsequent identical calls without re executing the function. Memoization lives in process memory and is naturally scoped to a single function.
Multi region: A deployment topology where an application runs in multiple geographic data centers simultaneously. Multi region caching is the hardest tier because caches in different regions cannot coordinate per read without incurring cross region latency.
Multi tier caching: An architecture that stacks multiple cache layers between the user and the origin, for example: browser cache becomes CDN edge becomes origin shield becomes Redis becomes database buffer pool. Each tier serves the request if it has a valid copy, pushing cache hits as far forward (close to the user) as possible.
Negative caching: Caching the fact that a lookup returned no result, storing a "not found" entry to prevent repeated expensive queries for data that does not exist. Without it, a missing key causes a cache miss on every request and the origin is queried repeatedly for nothing.
Negative TTL: The TTL assigned to a negative cache entry. Usually shorter than positive TTLs because the absence of data is more likely to change (data gets created) than its presence.
no cache: A directive meaning the response may be stored, but must be revalidated with the origin server before it is served again. Despite the name it does not prevent caching; it mandates freshness checks.
no store: A directive meaning the response must not be stored in any cache at all, not in a browser cache, not in a CDN. Used for sensitive data such as bank account pages or authentication tokens.
Normalization (cache key normalization): The process of canonicalizing a request before computing its cache key, for example, sorting query parameters, stripping irrelevant headers, lowercasing the URL. Without normalization, semantically identical requests generate different keys, fragmenting the cache and reducing hit rate.
Origin: The authoritative backend service or database that holds the source of truth. When a cache misses, the request falls through to the origin to fetch the real value.
Origin shield: An intermediate caching layer positioned between CDN edge nodes and the origin server. Edge misses are forwarded to the shield rather than directly to the origin; if the shield has the response, the origin is spared. Also called a mid tier cache or reverse proxy cache.
Out of process cache: A cache that runs as a separate process or network service, shared by multiple application instances. Redis is the canonical example. Slower than in process due to network I/O, but shared and durable across restarts.
Partition tolerance: In the CAP theorem, the ability of a system to continue operating correctly even when network partitions prevent some nodes from communicating. Almost all distributed systems must tolerate partitions, so the real choice is between consistency and availability during a partition.
Personalization: Serving different content to different users based on their identity, preferences, or session state. Personalized responses must never be stored in a shared cache (CDN or reverse proxy) because doing so risks a cross user leak. Achieved at the edge by combining a shared cached shell with user specific data fetched separately.
Probabilistic early recomputation (PER): A technique for preventing stampedes where each cache read, as the entry approaches expiration, probabilistically triggers a background refresh before the TTL actually expires. The probability of triggering a refresh increases as the TTL decreases, spreading recomputation over time without a hard expiry cliff.
private: A directive indicating the response is specific to a single user and must not be stored in a shared cache such as a CDN or reverse proxy. Browsers may still cache it locally.
public: A directive indicating the response may be stored by any cache, browsers, CDNs, and reverse proxies alike. Required for a response to be stored by shared caches even if it was served over an authenticated connection.
Query cache: A cache that stores the results of database queries, keyed by the query string and parameters. Reduces database load for repeated identical queries but is tricky to invalidate correctly when underlying data changes.
Read path: The sequence of components a read request travels through, from the application, through each cache tier, to the origin, and back. Optimizing the read path means maximizing cache hits at the earliest (cheapest) tier.
Read through: A caching pattern where the cache itself is responsible for loading from the origin on a miss. The application always reads from the cache; on a miss the cache fetches and stores the value transparently before returning it. Simpler application code but requires a smart cache layer.
Read your writes: A consistency guarantee that a client will always see its own most recent write, even if reads and writes hit different servers. Caches that sit in front of read replicas can violate this guarantee unless the application routes post write reads to the primary or synchronously invalidates the relevant cache entries.
Recompute lock: A distributed lock (or local mutex) used to ensure that only one request recomputes a cache value after a miss while all other requests for the same key wait. Prevents stampede by serializing origin calls for a hot key.
Redis: A widely used open source in memory data store that functions as a networked key/value cache and data structure server. Supports TTL based expiration, atomic operations, pub/sub, and a variety of data structures, making it a standard building block for out of process caches.
Replica: A copy of a database that replicates writes from the primary. Replicas are often used to scale reads, but they lag behind the primary by some amount (replication lag), meaning reads from a replica can return stale data.
Replication gossip: A protocol where nodes periodically exchange state with a subset of peers rather than broadcasting to all nodes at once. Used in distributed caches and databases to propagate updates across a cluster without a central coordinator. Eventual consistency is a natural consequence of gossip based replication.
Replication lag: The delay between when a write is committed on the primary and when it is visible on a replica. In systems with caching in front of replicas, replication lag compounds cache staleness.
Request coalescing (request collapsing): A technique where multiple concurrent cache misses for the same key are collapsed into a single upstream request. All waiting requests receive the same response once the origin replies, rather than each firing an independent origin call. Directly addresses the thundering herd problem.
Scope: The boundary within which a cache is shared. A browser cache is scoped to one user's browser; an in process cache is scoped to one server process; Redis is scoped to all processes that share the Redis instance; a CDN is scoped to all users in a geographic region.
Session pinning: A technique where requests from a given user are routed to the same backend server (or read from the primary) for a short window after a write. Ensures read your writes without requiring synchronous cache invalidation.
Single flight: An implementation of request coalescing that deduplicates in flight requests for the same key within a single process. When multiple goroutines (or threads) simultaneously miss on the same key, only one executes the origin fetch; the rest wait for and share its result.
s maxage: A directive that overrides specifically for shared caches (CDNs and reverse proxies). Browsers respect while CDNs respect, allowing different TTLs for private and shared caching of the same response.
Source of truth: The authoritative store where data ultimately lives and is definitively correct, usually a primary database. Caches derive their values from the source of truth; the source of truth is what the cache must never contradict for longer than the system's acceptable staleness window.
Staleness: The condition of a cache entry that no longer matches the current value in the source of truth. All caches that use TTLs are staleness bounded rather than stale free; the design question is how much staleness is acceptable for a given data class.
stale while revalidate: A directive (and a general caching pattern) that allows a cache to serve an expired entry immediately while simultaneously fetching a fresh copy in the background. Users never wait for revalidation; they see the stale response on this request and the fresh response on the next.
Strong consistency: The guarantee that every read reflects the most recent committed write. Achieving strong consistency across a cache and its origin requires synchronous invalidation or read through with no TTL, both of which reduce the performance benefit of caching.
Synchronous invalidation: Invalidating cache entries as part of the same transaction or request that performs the write, before the write response is returned. Ensures read your writes but adds latency to writes and requires careful error handling if the cache invalidation itself fails.
Tag based invalidation: A strategy where cache entries are labeled with one or more logical tags (e.g., ). When data changes, all entries bearing the relevant tag are invalidated together in a single operation, regardless of their individual keys. Precise and scalable for complex dependency graphs.
Tag index: A data structure (typically a set per tag stored in Redis or a similar store) that maps a tag to the collection of cache keys bearing that tag. Required to implement tag based invalidation: when a tag is invalidated, the index is consulted to find every affected key.
Thundering herd: A failure pattern in which a large number of requests simultaneously reach the origin because a popular cache key expired. The flood of origin requests can overwhelm the database or backend, potentially cascading into broader failures. Also called a cache stampede.
Time based invalidation: A strategy where cache entries expire automatically after a fixed TTL. Requires no explicit invalidation logic, but staleness is guaranteed up to the full TTL window even when the underlying data changes immediately after a write.
TTL (time to live): The duration for which a cache entry is considered valid. After the TTL elapses the entry is expired; the next read will be a miss. TTL is the primary tool for bounding staleness in time based invalidation.
Update on write: A write strategy where the cache entry is immediately updated to the new value whenever the underlying data changes, rather than being deleted. Keeps the cache populated and avoids a miss on the next read, but introduces a race condition: a concurrent read then write can overwrite the fresh value with a stale one.
Warm up / pre fill: The process of proactively loading anticipated cache entries before they are requested, the opposite of lazy loading. Used to avoid cold start miss storms after deployments or purges by seeding the cache before live traffic arrives.
Wildcard / prefix purge: A bulk invalidation that removes all cache entries whose keys match a given pattern or share a common prefix (e.g., all keys beginning with ). More targeted than a full cache flush but broader than single key invalidation.
Write behind / write back: A write strategy where the application writes to the cache immediately and the cache asynchronously persists the write to the origin in the background. Provides the lowest write latency but risks data loss if the cache fails before the async write completes.
Write through: A write strategy where every write goes simultaneously to both the cache and the origin before the write is acknowledged to the caller. Keeps the cache consistent with the origin at the cost of higher write latency.
