# Caching & Invalidation — Speed Without Lying

Caching is the highest-leverage performance technique in software, and also the most reliable source of "it works on my machine but production is serving yesterday's data." The whole discipline rests on one sentence, said a dozen ways at increasing scale: **a cache is a deliberate decision to serve a possibly-wrong copy because it's much faster than the right one.** Phil Karlton's old joke — "there are only two hard things in computer science: cache invalidation and naming things" — is basically the syllabus.

By the end of this lesson you'll be able to: build a memoized cache and measure its win; stand up Redis correctly in front of a database; choose among the four write strategies and know why "invalidate" beats "update"; read and write HTTP `Cache-Control` headers deliberately; prevent a cache stampede with request coalescing; reason about the full browser→CDN→Redis→DB tier chain; fix the "I can't see my own save" bug; keep a cache safe when it's totally empty; design tag-based invalidation; architect a CDN edge topology; and reason about caches that live in different countries and can't talk to each other on every read.

**How to use this lesson:** it climbs ten rungs, each building on the last. Read straight through the first time. After that, treat each level as a lookup — ask me to go deeper on any concept, quiz you, or work through the "Prove it" exercise for any rung out loud.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Memoization & the timing instinct |
| 2 | Beginner | Redis in front of a database |
| 3 | Novice | Cache-aside vs. the write strategies |
| 4 | Novice | Cache-Control, TTL design, stale-while-revalidate |
| 5 | Intermediate | Stampede, thundering herd, request coalescing |
| 6 | Intermediate | The multi-tier cache chain |
| 7 | Advanced | Read-your-writes and consistency under caching |
| 8 | Advanced | Cold-start safety and tag-based invalidation |
| 9 | Expert | Edge-cache topology and cross-layer purge |
| 10 | Master | Multi-region coherence and the limits of caching |

---

## Level 1 — Memoization & the Timing Instinct

**Capability:** Explain caching in one sentence, hand-write a memoized function, and prove the speedup with real numbers.

**Cluster:** the one-sentence definition of a cache; memoization as the minimal cache; storing results in a `Map` keyed by arguments; hit / miss / eviction; measuring the speedup; the first glimpse of staleness.

**Teaching**

A cache is a faster copy of something slower, checked first. Memoization is the smallest possible instance of this: a function remembers what it returned for a given input, and the next time that input shows up, it hands back the stored answer instead of redoing the work. The store is usually a `Map`. Finding an entry is a **hit**; not finding one is a **miss**; removing one to reclaim space is an **eviction**. The thing the cache sits in front of — the database query, the heavy computation, the API call — is the **origin**. A cache miss always touches the origin, computes the real answer, and (in a basic memoize) writes it back before returning.

This shape is scale-invariant. A sticky note on a kitchen wall has a store, an origin (the chef's memory), a key (the question asked), a value, and a staleness condition (the recipe changes). A `Map` in Node has the same five parts. So does Redis in front of Postgres, and so does a CDN edge node in front of an app server. Learn this shape once at Rung 1 and you're most of the way to understanding the whole ladder — the rest is how each layer controls staleness and what breaks at scale.

Memoization is *safe* precisely when the function is pure: same input always yields the same output, with no dependence on the clock, randomness, global state, or I/O. `computePrimeFactors(840)` can be cached forever because arithmetic can't change. `getUserDisplayName(userId)` is dangerous to memoize with no expiry, because the underlying database row *can* change out from under the cached copy — that's **staleness**: the condition where the cached value no longer matches what the origin would return today. Staleness isn't a bug to eliminate; it's an inherent property of every cache that fronts a mutable origin. The entire discipline of caching is choosing, deliberately, how much staleness you're willing to accept, for which data, and for how long — this is the **freshness-vs-speed trade-off**, and it recurs at every rung above this one.

The professional habit to build alongside memoization is *timing discipline*: never assume a cache is a net win — measure it. Time the cold call (guaranteed miss, pays full origin cost) against the warm call (guaranteed hit, pays only the lookup cost) and compute a real speedup ratio. A cache with a 500x speedup but a 0.5% hit rate in production has bought you almost nothing; you have to multiply speedup by realistic hit rate to know if it was worth the complexity and staleness risk.

Common pitfalls at this level: memoizing an impure function (a `Date.now()` call frozen forever in the cache); letting the Map grow without bound because it has no eviction policy (an **eviction policy** — commonly **LRU**, least-recently-used — decides what to remove when a bounded cache is full); keying by object identity instead of value equality, which silently gives you a 100% miss rate; returning a mutable reference from the cache that the caller then mutates, corrupting all future hits; and shipping a cache without ever writing down what makes it stale, so a future data bug looks like a mystery instead of an expected trade-off.

**Prove it:** A hand-written `memoize` wrapper around a deliberately slow function, with a timing harness that prints cold-call duration, warm-call duration, and speedup factor — plus a one-line comment naming the exact condition under which the cached value would become wrong.

---

## Level 2 — Redis in Front of a Database

**Capability:** Stand up an out-of-process cache and implement the canonical check→miss→fetch→write-back read path with an explicit, justified TTL.

**Cluster:** moving the cache out-of-process into Redis; why out-of-process beats an in-process Map (survives restarts, shared across instances, bounded with eviction policies); the basic read path; the TTL as a bet; the freshness-vs-speed trade-off in one sentence.

**Teaching**

An in-process `Map` dies the moment its process restarts, and it isn't shared across the multiple instances a real app runs behind a load balancer — instance A's warm cache does nothing for instance B's traffic. **Redis** is the canonical answer: an out-of-process, in-memory **key/value store** that survives your app's restarts and is shared by every instance that connects to it. It earns its keep beyond persistence, too: configurable **eviction policies** enforce a memory bound, and atomic operations (which later rungs lean on for locks and counters) let you do things a bare dictionary can't.

The **read path** you'll write a thousand times: ask Redis for the key (`GET`); on a hit, return in microseconds; on a miss, query the slow database, write the result back into Redis with a **TTL** (`SET ... EX N`), and return it.

The TTL is not a technical detail — it's an act of judgment. Writing `EX 60` is a concrete claim: "I believe this data won't change for the next 60 seconds, and I accept serving a wrong answer for up to 60 seconds if it does." A longer TTL buys more speed and less origin load at the cost of more staleness; a shorter TTL is fresher but taxes the origin harder. This is the freshness-vs-speed trade-off, restated with a number attached, and every data class deserves its own deliberate answer rather than one magic global constant. Static reference data can tolerate hours; user profile data, minutes; anything transactional (inventory, balances) probably shouldn't use a plain TTL at all.

Redis introduces a genuinely new failure mode that an in-process Map never had: the network hop can fail, and Redis itself can go down. The correct default is to **fail open** — catch the Redis error, treat it as a miss, fall back to the database, and let the app degrade to "slower" rather than "broken." Failing closed (surfacing the error) is almost never right for a read path.

Pitfalls: forgetting the TTL entirely (the key lives forever and grows Redis's memory unboundedly); accidentally caching an error object or an empty "not found" result without a deliberate negative-caching decision (covered properly at Rung 8); inconsistent serialization between the writer and reader of a key; no fallback when Redis itself errors; one global TTL applied to everything regardless of how fast the underlying data actually changes; and treating the key naming scheme as an informal convention rather than a versioned contract — renaming it silently orphans old keys and soft-flushes your cache.

**Prove it:** A working read path where the app checks Redis, falls back to a real (or simulated-slow) database on miss, writes the result back with an explicit TTL, and a short writeup naming the chosen TTL and exactly what staleness window it accepts.

---

## Level 3 — Cache-Aside vs. the Write Strategies

**Capability:** Name and implement the four canonical caching patterns, and explain precisely why "invalidate on write" beats "update on write."

**Cluster:** cache-aside vs. read-through vs. write-through vs. write-behind/write-back; the durability and correctness trade-offs of each; the cache-aside write rule (invalidate or update on write); why "write DB then update cache" can race into staleness.

**Teaching**

A cache is only useful if it says the right thing, and the **write strategy** is how you keep it honest. In **cache-aside** (the default, most common pattern), the application owns everything: check the cache, on miss read the DB and populate the cache, and on write, update the DB and then either update or invalidate the cached entry. **Read-through** moves the miss-and-populate logic into the cache layer itself, so the app always just asks the cache. On the write side, **write-through** writes to cache and database together, synchronously — consistent, but every write now pays two round trips. **Write-behind** (write-back) acknowledges the write after only the cache is updated and flushes to the database asynchronously — very fast writes, but a crash before the flush *loses that write permanently*. Choosing among these four is choosing which risk you're willing to hold: latency, durability, or consistency. There's no universally correct choice — a weekly-changing product page wants cache-aside with a long TTL; an account balance wants write-through or careful cache-aside invalidation; a tolerant real-time leaderboard might accept write-behind's risk for its speed.

The interview-favorite hazard lives in cache-aside's write path. Intuition says: after writing the DB, just overwrite the cache with the new value (**update-on-write**) — why take an extra miss? The answer is a genuine race condition. Picture two overlapping operations: Thread W writes the new value to the DB. Concurrently, Thread R (which had already missed the expired cache entry) reads the *old* value from the DB — perhaps from a lagging replica, perhaps just because its read started before W's commit was visible. Then W writes the new value to the cache (now correct) — but *then* R writes the old value to the cache, clobbering W's update. The cache is now stale and stays that way until the full TTL expires, which could be hours.

**Invalidate-on-write** — delete the cache entry on write instead of overwriting it — collapses this failure window from "the entire TTL" to "milliseconds until the next read." If R's stale write does sneak in after the delete, the very next read is a guaranteed miss, refetches from the database, and self-corrects. Deletion is "idempotent in the right direction": there's always a next read to fix it. An update, once clobbered, has nothing left to self-correct it. This is why invalidate-on-write is the safe default. A directly related pitfall: every delete of a database record must also delete its cache entry — forgetting this ("the delete-on-delete problem") leaves a deleted user's stale profile visible indefinitely.

Pitfalls: shipping update-on-write and getting burned by the race above; writing to the cache *before* confirming the database write succeeded (always write DB first — the cache is a derivative copy, never the source of truth); forgetting to invalidate on delete; write-behind losing acknowledged writes on a crash with no write-ahead log to recover them; assuming write-through is "free" consistency when it's actually paid for in write latency; and forgetting that cache-aside's lazy population means every fresh cache (after a restart) starts completely cold — a preview of Rung 8's cold-start problem.

**Prove it:** A demonstration implementing cache-aside reads plus both an update-on-write and an invalidate-on-write path, with a written explanation of the race that makes invalidate-on-write the safer default, and a paragraph comparing write-through vs. write-behind durability.

---

## Level 4 — Cache-Control, TTL Design & Stale-While-Revalidate

**Capability:** Read and write HTTP caching headers deliberately, and choose time-based vs. event-based invalidation per data class rather than by default.

**Cluster:** `Cache-Control` directives (`max-age`, `s-maxage`, `no-store`, `no-cache`, `private` vs `public`); browser cache vs. shared/CDN cache; stale-while-revalidate; time-based vs. event-based invalidation; designing a TTL deliberately.

**Teaching**

`Cache-Control` is the steering wheel for every cache in the HTTP chain — browsers and shared caches (CDNs, reverse proxies) alike, though they obey different subsets of it. `max-age=N` tells *any* cache the response is fresh for N seconds. `s-maxage=N` overrides `max-age` specifically for **shared caches** — browsers ignore it — letting you set a short browser TTL and a longer CDN TTL on the same response. `private` tells shared caches never to store this response at all (the browser still may); `public` explicitly grants shared caches permission to store it. `no-cache` is the most misread directive in HTTP: it does **not** mean "don't cache" — it means "store it, but revalidate with the origin before serving it again," saving bandwidth via conditional requests and a `304 Not Modified`. `no-store` is the real "don't cache" — nothing is retained anywhere, appropriate for genuinely sensitive responses like tokens.

**Stale-while-revalidate** decouples the user's wait from the data refresh: `Cache-Control: max-age=60, stale-while-revalidate=30` means "serve fresh for 60 seconds; for 30 seconds after that, serve the stale copy *instantly* while refreshing in the background; after 90 seconds, revalidate before serving." The user who lands right at expiry absorbs the trigger for the refresh but never waits for it — the next user gets the fresh copy. This is the web's elegant, general answer to freshness-vs-speed: it doesn't lower staleness, it just makes the cost of staleness invisible to any single user.

Underneath the headers is a strategic fork: **time-based invalidation** (let the TTL expire — simple, but knowingly stale for up to the full TTL window) vs. **event-based invalidation** (evict the entry the instant a write happens — the cache is wrong for milliseconds instead of minutes, but requires wiring every write path to a purge call). Match the mechanism to the data: immutable or slowly-changing content is fine with time-based expiry (and truly immutable assets — JS bundles, images — can use a **content-hashed filename**, e.g. `app.a3f9c1.js`, cached with `max-age` of a year; "invalidation" here is just URL rotation, since the old filename is simply never asked for again). User-driven content that the user expects to see immediately (their own new blog post) needs event-based invalidation. The anti-pattern that kills teams is one global magic TTL applied to everything, static and volatile alike.

Pitfalls: marking a personalized response `public` and leaking one user's data to the next (see Rung 6 for the full danger); confusing `no-cache` with `no-store`; the global-TTL anti-pattern; forgetting to set `s-maxage` so the CDN silently falls back to the (often too-short) browser `max-age`; declaring "event-based invalidation" in a design doc but never actually wiring the purge call into the write path; and setting `stale-while-revalidate` so long that it becomes invisible, permanent staleness rather than a brief background-refresh grace window.

**Prove it:** A response annotated with a deliberately chosen `Cache-Control` policy and stale-while-revalidate window, plus a short table mapping three data classes to their TTL and to whether they use time-based or event-based invalidation, with reasoning for each.

---

## Level 5 — Stampede, Thundering Herd & Request Coalescing

**Capability:** Explain and reproduce a cache stampede, then implement request coalescing to collapse it, and know it as an availability primitive.

**Cluster:** what happens when a hot key expires under concurrency; request coalescing / single-flight; complementary mitigations (jittered TTLs, probabilistic early recomputation, recompute locks); coalescing as an availability feature.

**Teaching**

A cache only protects the origin as long as it has the answer. The instant a **hot key** (one receiving a disproportionate share of traffic) expires while many requests are in flight, *every one of them* misses simultaneously and independently concludes it must repopulate — all racing to hit the origin at once. This is a **cache stampede**, also called a **thundering herd**: the exact moment your cache fails to protect you is the moment of peak load, which is precisely when the origin can least afford it. It's a feedback loop, too — as origin latency grows under the pile-up, more requests arrive before repopulation finishes, worsening the pile-up further. An uncoalesced stampede on a hot key with a fragile origin can turn a TTL expiry into a multi-minute outage.

The fix is **request coalescing** (single-flight): the first request to miss registers itself as the owner of an in-flight fetch; every other concurrent request for the *same key* checks the registry, finds the in-flight fetch, and subscribes to its result instead of hitting the origin itself. N concurrent misses collapse into exactly one origin call. Because an uncoalesced stampede can take a fragile origin down entirely, coalescing belongs in the same category as circuit breakers and rate limiting — it's an **availability feature**, not merely a performance optimization, and should be implemented before you need it, not during an incident.

A key structural limit: the in-flight registry is normally local to one process. Across a fleet of fifty independently-running app servers, per-process coalescing still reduces the origin's load from (requests × servers) down to (servers) — a massive win, but not the theoretical minimum of one call. Getting to true fleet-wide single-flight requires a shared coordination mechanism (a distributed lock, pub/sub ownership claim). Whether you need that depends on fleet size and origin fragility.

Coalescing solves the problem *after* expiry; three complementary techniques prevent or soften it. **Jittered TTLs** add a small random offset to each key's expiry so a batch of keys populated together (e.g., right after a deploy) don't all expire on the same tick and stampede in unison — turning one synchronized spike into a smooth drip. **Probabilistic early recomputation** refreshes a hot value slightly *before* it expires, with a probability that increases as the remaining TTL shrinks — by the time the key would have actually expired, it's almost certainly already been quietly refreshed, so the expiry event never even happens for steady-traffic keys. A **recompute lock** (a short-lived "being rebuilt" marker key) is a simpler, less robust fallback for environments without true single-flight — other requesters see the lock and wait or serve stale, but it has its own race on lock acquisition and a gap if the lock-holder crashes mid-rebuild. Which combination you deploy is a function of key hotness, origin cost, and tolerance for brief staleness — for a very hot key on a fragile origin, use all three plus coalescing.

Pitfalls: a global (not per-key) lock turning your fix into a new single-origin-call-at-a-time bottleneck; forgetting jitter and getting synchronized mass-expiry after every deploy; holding an in-flight result in the registry past the point the fetch completed, silently serving increasingly stale data; a recompute-lock holder crashing mid-fetch, leaving a gap until the lock's own TTL expires; and assuming per-process coalescing alone solves it on a large fleet when the origin is still receiving one call per server.

**Prove it:** A concurrency test that fires many simultaneous requests at a freshly-expired key against a counting origin, demonstrating the stampede (origin called N times) and then the coalesced version (origin called once), with a note on which complementary mitigation you'd add for a genuinely hot key.

---

## Level 6 — The Multi-Tier Cache Chain

**Capability:** Trace a request through the full browser→CDN→Redis→DB-buffer chain, reason about each tier's scope and authority, and know exactly what must never be cached at a shared tier.

**Cluster:** the full chain and each tier's scope/latency/authority; how a miss cascades outward toward the origin; pushing the hit as far forward as correctness allows; what must never be cached in a shared tier.

**Teaching**

No real system has *a* cache; it has a *chain*. A request is served by the first tier with a fresh answer, and a miss at any tier cascades **outward toward the origin**, getting more expensive at each hop. Tier 1, the **browser cache**, is per-user and zero-network — it's the only tier where storing authenticated, personalized data is safe, because nothing there is ever visible to a second user. Tier 2, the **CDN/edge cache**, is shared across everyone hitting the same regional edge node — huge leverage for identical content, but a genuine danger for anything personal. Tier 3, the **application cache** (Redis), is shared fleet-wide across all your app server instances — safe for per-user data as long as the *key* includes the user ID, because different users then land on different keys. Tier 4, the **database buffer pool** (and optionally a query cache), is the database's own in-memory cache of recently-read disk pages, managed entirely by the database engine, scoped to one DB instance.

The architect's job is captured in one sentence: **push the hit as far forward — as close to the user — as correctness permits**, because every tier skipped is latency and origin load avoided. That "as correctness permits" qualifier is where the discipline's hardest safety rule lives: **what must never be cached in a shared tier**. A response containing a user's personal data, auth token, or session-specific content must never enter the CDN or Redis under a key that doesn't isolate it per user — because a shared cache keyed only by URL will happily serve one user's dashboard to the next user who requests the same path. This is a **cross-user leak**, and it's categorically worse than ordinary staleness: staleness is a correctness bug, a leak is a security and privacy incident. It can happen with every other component working exactly as designed — the database is secure, Redis is secure, the app code is correct, and a single wrong `Cache-Control` header still leaks private data.

`Vary: Cookie` is sometimes reached for as a fix but is not a real substitute — high-cardinality cookie values just fragment the cache into near-zero hit rate without reliably guaranteeing isolation. The correct fix is architectural: default to `private, no-store` for anything touching authenticated state, and split a page into a cacheable public shell plus a separately-fetched personalized fragment rather than trying to make one mixed response safe for shared caching.

A second recurring trap is treating multi-tier TTLs as independent when they're really additive in the worst case: if Redis refreshes in 2 minutes but the CDN's TTL is 60 minutes, the user-visible staleness window is up to 60 minutes, not 10 — invalidation must cascade *forward* through every tier that might hold a stale copy, not just the one nearest the origin.

Pitfalls: caching a logged-in response at the CDN because the header was `public` or missing entirely; assuming an invalidation at one tier propagates to the tiers in front of it (it doesn't — you must purge each one explicitly); forgetting the browser cache and the DB buffer pool exist at all when reasoning about "why is this still stale" or "why is this fast even without Redis"; removing Redis because the buffer pool seems to be covering for it, until load increases and it can't; and reaching for `Vary: Cookie` as a security boundary when it isn't one.

**Prove it:** A diagram of a real request's path through all four tiers annotated with each tier's scope, latency, and TTL, plus an explicit list of which response classes are allowed at each tier — with at least one response correctly marked "shared-cacheable" and one correctly marked "private, never shared-cached."

---

## Level 7 — Read-Your-Writes & Consistency Under Caching

**Capability:** Reproduce and fix the "I saved it and it's gone" bug, and place any caching decision precisely on the strong-vs-eventual consistency spectrum.

**Cluster:** how a cache in front of a read replica breaks read-your-writes consistency; the strong vs. eventual consistency spectrum; fixes (post-write primary routing, synchronous invalidation/write-through); the user-perceived bug even when the system is "working as designed."

**Teaching**

The most insidious caching bug is the one where every component is doing exactly what it was built to do. A user saves a change, immediately reloads, and sees the *old* value. Their write reached the primary database safely — it's not lost — but their read landed on a not-yet-synced replica, or on a cache entry that hasn't been invalidated yet. This is a **read-your-writes** violation: a guarantee that a client always sees its own most recent write, even if reads and writes hit different servers. It sits partway along the **consistency spectrum**, between **strong consistency** (every read reflects the latest write, for everyone, always — expensive) and **eventual consistency** (reads converge to the latest write eventually, no bound given — cheap and the natural home for cached, replicated data). Read-your-writes is a deliberately weaker, cheaper promise than strong consistency: you only owe *the writer* immediacy, not every other reader.

A cache layered in front of an eventually-consistent replica *compounds* the staleness window rather than just inheriting it: the user-facing staleness becomes `max(replication_lag, TTL_remaining)`. If replication lag is 50ms but the Redis TTL is 5 minutes, the user can see their pre-write value for the full 5 minutes even though the replica itself caught up in under a tenth of a second — the cache turned a negligible lag into a real, user-visible bug.

Two principled fixes exist, protecting different populations at different costs. **Session pinning** (post-write primary routing): after a write, route *that user's* reads to the primary — or bypass the cache — for a short bounded window (sized to your worst-case replication lag plus a safety margin), while every other user still gets cheap cached/replica reads. It's cheap because writes are rare relative to reads, but it only protects the writer, and it requires storing a short-lived per-user token and having your read routing layer honor it. **Synchronous invalidation** (or write-through): as part of the write path itself, before acknowledging, evict (or update) the relevant cache entries — so *anyone's* next read, not just the writer's, repopulates fresh. This protects everyone, but couples the write path to the cache's key topology: the write handler must know every cache key its change affects, which becomes a fan-out problem once one write touches many denormalized representations. Invalidation is simpler and safer than write-through here, because deleting a key is always safe, whereas keeping the cache write and the DB write atomically in sync is its own hazard.

Which to choose is a function of *who* you owe the consistency to. Session pinning alone is fine for a user profile field only the writer needs to see fresh instantly. A permissions change, where a *different* user's behavior depends on freshness, needs synchronous invalidation regardless of who wrote it. A mature system often runs both: invalidate on write for broad freshness, and pin the writer's session as a belt-and-suspenders fallback for the narrow window between invalidation and repopulation.

Pitfalls: pinning a session forever "to be safe," which routes an ever-growing set of users permanently to the primary and defeats the cache entirely; invalidating the wrong (differently-namespaced or hashed) key so the stale entry survives untouched; assuming replica lag is always negligible, then getting burned during a failover or write burst when it spikes to seconds; fixing only the writer's view via pinning while a *different* user (e.g., a colleague whose permissions the writer just changed) still sees stale, security-relevant data; wall-clock skew between application servers silently shrinking or invalidating the pinning window; and running cache invalidation as a background job instead of synchronously in the write path, so it can be delayed or dropped under queue backlog.

**Prove it:** A reproduction of a read-your-writes violation (a cache or replica serving the pre-write value to the writer), followed by a working fix using either post-write primary routing or synchronous invalidation, with a written placement of the scenario on the strong-vs-eventual spectrum.

---

## Level 8 — Cold-Start Safety & Tag-Based Invalidation

**Capability:** Keep a cache safe the moment it's completely empty, and invalidate precisely by logical entity rather than by guessing at key names.

**Cluster:** filling safely when every key is cold (coalescing + negative caching + optional warm-up); negative caching; tag-based invalidation; the indexing cost of tags vs. blunt prefix/wildcard purges; separate negative-cache TTLs.

**Teaching**

Two distinct production problems define this rung. First, **cold-start**: the moment your cache is freshly empty — after a deploy, a deliberate flush, or a first-ever launch — *every* key misses simultaneously, and the whole fleet stampedes the origin at once, exactly the way Rung 5's hot-key stampede did, except now it's every key instead of one. The defenses combine: request coalescing (so concurrent misses per key collapse to one origin call — crucially, this needs to be *fleet-wide*, since per-process coalescing alone still lets each of N servers issue one call), **negative caching**, and optional **warm-up/pre-fill**.

Negative caching deserves its own thought because it's a classic, easily-forgotten stampede vector: a lookup for something that genuinely doesn't exist (a deleted user ID, a not-yet-created product) produces a cache miss every single time, with nothing to store, so every request for that absent key makes a fruitless trip to the origin forever. The fix is to explicitly cache the *absence* itself — a distinct sentinel value meaning "this was looked up and confirmed missing" — with its own **negative TTL**, set separately and usually *shorter* than positive TTLs, because things that don't exist yet are more likely to newly appear than existing things are to change. (Negative caching stops helping if the missing keys are unbounded and unique per request — e.g., an attacker enumerating random IDs — where rate limiting is the real fix instead.)

**Warm-up/pre-fill** is the proactive complement: before opening a freshly-deployed cache to real traffic, prime it with known-hot keys read from a popularity log. Done carelessly (unthrottled parallel fills), the warm-up script itself becomes a self-inflicted stampede — throttle it to a controlled rate and accept it taking longer.

The second problem is **precise invalidation**. Single-key delete is exact but falls apart the moment one changed entity (a user's display name) is embedded in many differently-named cache entries (their profile page, their comments, a leaderboard, search results) — you'd have to remember and delete every one, and you will eventually miss one. A **wildcard/prefix purge** (delete everything matching `user:42:*`) is broader and catches things you forgot, but it's blunt: it can miss entries that don't happen to share that prefix, and it over-evicts entries that share the prefix but didn't actually depend on what changed.

**Tag-based invalidation** closes this gap with a secondary index. At write time, every cache entry is annotated with one or more logical **tags** (`user:42`, `product:99`) representing the real-world entities it depends on — regardless of how the entry itself is named. A **tag index** (typically a Redis Set per tag, mapping tag → member keys) records this. When an entity changes, you invalidate by tag: look up the tag's Set, delete every key in it, delete the Set. One call, from the perspective of the write handler, correctly evicts every dependent representation, no matter how many different kinds of pages embedded that entity.

This precision isn't free. The tag index is real, additional memory — a million cached entries at three tags average means three million tag-index entries beyond the million actual values — and it needs maintenance, because naturally-expired cache entries leave orphaned references in the tag Sets that must be cleaned up (lazily on purge, via a TTL on the tag Set itself, or via expiry callbacks). Tag-based invalidation earns this overhead when a single entity's data is scattered across many differently-named or content-addressed keys; a well-scoped, disciplined key-naming convention often makes a plain prefix purge cheaper and sufficient instead.

Pitfalls: setting the negative TTL too long, so newly-created entities appear "not found" for minutes after they actually exist; letting the tag index grow unbounded with no cleanup strategy; a write path (a background job, a bulk admin tool) that skips tagging entirely, silently leaving some representations un-invalidatable; an unthrottled warm-up script that stampedes the very origin it was meant to protect; treating a wildcard purge as operationally free when, over a large keyspace, it's effectively a cold start for that namespace; and relying on in-process-only coalescing in a multi-server fleet, where the origin still receives one call per server instead of one total.

**Prove it:** A cache that demonstrates cold-start safety (coalesced cold fills plus negative caching of a known-missing key with its own short TTL) and tag-based invalidation (entries tagged at write, then a single tagged write evicting all dependents), with a note on the tag-index memory cost versus a wildcard purge.

---

## Level 9 — Edge-Cache Topology & Cross-Layer Purge

**Capability:** Design a full CDN topology (edge → shield → origin), assign response ownership per layer, define a normalized cache key, and write a purge playbook.

**Cluster:** designing a multi-layer edge topology and which layer owns which response class; per-layer TTLs; selective invalidation across the chain (edge-only vs. full purge) and its cost/latency consequences; cache-key design (what fragments the key, what to normalize); serving personalized vs. shared content without cross-user leaks.

**Teaching**

At the edge, caching stops being one box and becomes a **topology** you design deliberately. A mature CDN has three tiers. **Edge nodes** are numerous, geographically distributed, low-latency, and each holds only its own region's hot set. The **origin shield** — often just one or two nodes per region — sits between edge and origin and collapses many edge nodes' misses into a much smaller stream; if 80 edge nodes miss on the same key simultaneously, the shield still lets at most one or two requests actually reach the origin, because the shield itself stays warm from aggregating misses across all its backing edges. The **origin** is authoritative, most expensive, and has no visibility into anything happening above it.

Ownership per layer is a real design decision, not a default to accept blindly. Fully public, long-lived content (content-hashed static assets) belongs at all three layers with long or effectively infinite TTLs. Semi-dynamic public content (homepage HTML, public API responses) belongs at edge and shield with calibrated, shorter TTLs — edge TTL is typically shorter than shield TTL, because staleness at the edge is directly user-visible while the shield, one fast hop from origin, can afford to be a bit further behind. Personalized content must either stay out of shared layers entirely (`Cache-Control: private`), or be split into a cached public shell plus a separately-fetched personal fragment stitched in at the edge — never served whole from a shared key.

**Purge is a spectrum, not a single operation.** An **edge-only purge** clears edge nodes but leaves the shield warm; the next edge miss is refilled almost instantly from the shield, and origin load stays near zero. This is correct exactly when the shield's own copy is still valid — if the shield is also wrong, an edge-only purge accomplishes nothing, because it just re-fills the edge with the same stale content a moment later (the classic "forgetting the shield exists" diagnostic trap). A **full purge** clears every tier down to the origin — necessary when the change originated at the source of truth and every cached representation is now stale — but the cost is real: the shield itself goes cold, so every subsequent miss across the whole edge network pours onto the origin until the shield rewarms, which can trigger the same thundering-herd dynamics from Rung 5, now at planetary scale. A staggered, region-by-region purge trades a longer global propagation window for a smaller origin load spike.

**Cache-key design** decides what counts as "the same request." Everything that actually changes the response must be in the key; everything that doesn't must be normalized away. Un-normalized query strings (marketing UTM parameters, differently-ordered params) fragment one logical page into hundreds of cache entries and tank hit rate for no correctness benefit — **normalization** (sorting params alphabetically, lowercasing, stripping an explicit exclusion list of irrelevant params) fixes this. The inverse danger is **high cardinality** in the key: including a user ID, session token, or other near-unique value drives hit rate toward zero, effectively turning the cache into an expensive pass-through — and the opposite failure, stripping a parameter that *does* affect the response (like `currency`), serves one user's response to another: a correctness bug and potentially a leak.

Personalization without leakage has three legitimate patterns: keep personalized content out of shared caches entirely (simplest, but every personalized request pays origin cost); cache the public shell and inject a small personal fragment separately (best hit rate, small origin cost); or gate the cache key with an edge function that verifies authentication and decides the key or bypass at the edge (most powerful, largest security surface). The universal guardrail, at any tier: if you're unsure whether a response might contain user-specific content, do not put it in a shared cache — the asymmetry of consequences is extreme, since a hit-rate regression is recoverable and a cross-user leak may not be.

Pitfalls: a high-cardinality key component silently tanking hit rate; defaulting to full-chain purges for routine content updates when edge-only would do, paging the on-call team after every deploy; personalized content accidentally riding on a shared cache key, surfacing intermittently and only under load; forgetting the shield is a separately-addressable tier and re-purging the edge repeatedly with no effect; un-normalized query strings fragmenting a nearly-static page into hundreds of entries; and mentally modeling the topology as two layers (edge → origin) during an incident when it's actually three, so a "full purge" never actually reaches the true origin.

**Prove it:** An edge-topology design document — a layered diagram (edge → shield → origin) with each layer's owned response classes and TTLs, a defined cache-key with normalization rules and a note on what's deliberately excluded, and a written purge playbook distinguishing edge-only from full-chain invalidation with their cost implications.

---

## Level 10 — Multi-Region Coherence & the Limits of Caching

**Capability:** Architect caches across regions that can't coordinate per-read, choose a coherence strategy with eyes open, and know exactly which values must never be cached across regions at all.

**Cluster:** caches across regions that can't coordinate on every read; coherence strategies (Last-Write-Wins vs. a CRDT vs. invalidation-via-replication-gossip); CAP-shaped trade-offs and the divergence window during replication lag; deciding when a value must not be cached across regions; holding the whole discipline as one model.

**Teaching**

At the largest scale, your cache lives in multiple regions, and requiring them to coordinate on every read would erase the entire latency win that justified caching in the first place — the speed-of-light round trip alone (Virginia to Singapore is roughly 170ms) is not a configuration problem, it's physics. So regions diverge: each serves and accepts writes locally, and a background **replication gossip** process (a class of protocols where writes fan out peer-to-peer rather than through a central broadcaster) periodically reconciles them. The master's job is choosing a coherence strategy with full awareness of its failure mode.

**Last-Write-Wins (LWW)** attaches a version or timestamp to every write and, on merge, keeps the higher one — simple, fast, works on any data type. Its failure mode is concrete and dangerous: two concurrent writes made before gossip has reconciled them, at the same or a clock-skewed timestamp, mean one write is **silently dropped** — no error, no exception, just a quietly wrong value. For a view count or a UI preference this is harmless. For an inventory count or a bank balance, where two independent decrements both derive from the same base value, LWW keeps only one decrement and discards the other — funds or stock are created from nothing. Clock skew between regions makes this worse: a causally-later write can lose to an earlier one purely because one server's clock ran fast; logical clocks (Lamport or hybrid logical clocks) reduce but don't eliminate this.

A **CRDT** (Conflict-free Replicated Data Type) sidesteps conflict by construction rather than resolving it after the fact. The simplest example, a **G-Counter** (grow-only counter), gives each region its own private slot instead of one shared cell — region A increments only `slot[A]`, region B only `slot[B]`, the value is the sum of all slots, and merging is just an element-wise max. Because no region ever writes another's slot, there's never a race to lose, and the merge is guaranteed to converge to the same result regardless of merge order — this is **convergence** without coordination. The cost is that your data model changes shape (an integer becomes a map of region→count) and the approach only really works for additive, grow-only, or last-value-wins semantics — a constraint like "never go below zero" can't be expressed as a CRDT, because enforcing it requires an atomic check-and-write that CRDTs, by design, defer past merge time.

A third path, **invalidation-by-gossip**, broadcasts "evict key K" events rather than trying to reconcile values at all; every region that receives the event deletes the key locally, and the next read anywhere refetches from the authoritative origin. The divergence window here is bounded by gossip latency, and it's a good fit for read-heavy, infrequently-changing, tolerably-stale data (product descriptions, feature flags) — and a bad fit for high-write-rate data, since every write becomes a broadcast and cache hit rates collapse.

These are **CAP-shaped trade-offs**: the CAP theorem says a distributed system gets at most two of Consistency, Availability, and Partition tolerance, and since regions genuinely cannot always communicate, partition tolerance is not optional — the real, everyday choice is between serving the local, possibly-divergent value (**availability**) or blocking / routing to a primary region (**consistency**), during every replication-lag window. Most caching systems default to availability, because low-latency local reads were the entire point.

The master's most important judgment is knowing the boundary of the discipline: some values must **never be cached across regions at all**, because the cost of a silently-dropped or divergently-served write is unacceptable and no CRDT can rescue the underlying constraint. This includes monotonically-constrained aggregates (balances, inventory, rate limits — anything that must not go below zero or exceed a bound), transactionally-coupled values (an order and its inventory decrement, which must succeed or fail together), and security/authorization decisions (session revocation, permission grants, where a stale "still valid" answer during the gossip window is a real vulnerability). Framed in CAP terms: these values require Consistency over Availability, must be routed to a single authoritative strongly-consistent store, and the latency cost of that routing is the price of correctness — reducing the TTL does not make them safe to cache cross-region, because the problem isn't duration, it's that two regions can serve the same pre-write value to two concurrent writers and both incorrectly approve an operation that should have been serialized.

At this rung the whole ladder collapses into one model. Every level asked the same three questions at increasing distance: how stale can this answer be, and for how long? What mechanism closes the staleness window? And which values are too dangerous to serve stale at this distance? The distance grew from one function call (Rung 1) to two continents (Rung 10), the coordination cost grew with it, and the set of values safe to cache shrank correspondingly. Mastery is choosing exactly how wrong, where, for whom, and for how long — and being able to teach that choice in plain language.

Pitfalls: using LWW for an additive counter and silently losing concurrent increments; trusting wall-clock timestamps for ordering across regions with clock skew, so a causally-later write loses; assuming gossip convergence is fast without ever measuring it under real load or degraded network conditions; believing a short TTL makes a strongly-consistent value (a balance) safe to cache cross-region — it doesn't, because the invariant violation isn't about duration; over-engineering a full CRDT for a value only one region ever actually writes to, when a single-region authority would be simpler and equally correct; and using the phrase "eventually consistent" as a substitute for actually quantifying the convergence time and the partition behavior.

**Prove it:** A two-region coherence demonstration implementing both Last-Write-Wins (showing a conflict where one write is dropped) and a CRDT G-Counter (showing convergence with no conflict), plus a written decision rule naming at least one value class that should never be cross-region cached and why, framed in CAP terms.

---

## Glossary

- **Availability**: A system's ability to keep responding, even with possibly-stale data, during partial failures or network partitions.
- **Application cache**: A cache living inside the application process (or, more commonly in production, an out-of-process shared store like Redis) — the fleet-wide tier in the multi-tier chain.
- **Browser cache**: Per-user, per-device HTTP cache controlled by `Cache-Control` headers. Zero network cost on a hit.
- **Cache**: A faster copy of data held closer to the consumer than its original source, to reduce the cost of repeated access.
- **Cache-aside**: The application owns all cache interaction — reads populate on miss, writes invalidate or update.
- **Cache coherence**: The property that distributed caches agree on a key's value; usually bounded staleness rather than perfect agreement.
- **Cache-Control**: The HTTP header carrying caching directives (`max-age`, `no-cache`, `private`, `stale-while-revalidate`, etc.).
- **Cache hit / miss**: Found-with-a-valid-value vs. not-found (or expired); a miss falls through toward the origin.
- **Cache key**: The identifier used to look up an entry; in HTTP, typically URL plus selected headers/params.
- **Cache stampede / thundering herd**: Many concurrent requests missing the same expired key at once and flooding the origin.
- **CAP theorem**: A distributed system gets at most two of Consistency, Availability, Partition tolerance; partitions are unavoidable, so the real choice is C vs. A.
- **CDN**: A distributed network of edge servers caching content close to users.
- **Cold-start**: The state where a cache has no valid entries and every request misses simultaneously.
- **Consistency spectrum**: Strong → read-your-writes → monotonic reads → eventual; graduated guarantees you can choose the minimum you actually need.
- **Content-hashed filename**: A filename embedding a hash of its own content, enabling effectively-infinite `max-age`; invalidation happens via URL rotation.
- **Convergence**: All replicas reaching the same state given enough time and no new writes.
- **CRDT**: A data structure whose merge is guaranteed to converge without conflict, regardless of merge order (e.g., G-Counter).
- **Cross-user leak**: A shared cache serving one user's private data to a different user — a security incident, not just a staleness bug.
- **Database buffer pool**: The DB engine's own RAM cache of disk pages.
- **Durability**: The guarantee that an acknowledged write survives a crash. Write-behind trades durability for write speed.
- **Edge node / edge cache**: A single CDN server near users; the outermost, most-numerous tier.
- **Edge-only purge**: Clearing edge nodes but leaving the shield warm — fast, cheap, correct only if the shield's copy is still valid.
- **Eviction / eviction policy**: Removing an entry to free space; the rule (e.g., LRU) that decides which.
- **Event-based invalidation**: Evicting a key the instant the underlying data changes, rather than waiting on a TTL.
- **Freshness-vs-speed trade-off**: The core tension — longer TTL/cache lifetime means faster and cheaper, but more possible staleness.
- **Full purge**: Clearing every tier down to the origin; correct but expensive, since the shield goes cold too.
- **G-Counter**: The simplest CRDT — a per-region slot, value = sum of slots, merge = element-wise max.
- **High cardinality**: A key space with very many distinct values (e.g., per-user), which fragments hit rate.
- **Hit rate**: Fraction of lookups served from cache; the primary cache-effectiveness metric.
- **Hot key**: A cache key receiving disproportionate traffic, and thus the highest stampede risk.
- **Invalidate-on-write**: Deleting (not updating) the cache entry on write — the safer cache-aside default.
- **Jitter**: Random offset added to TTLs to prevent synchronized mass expiry.
- **Last-Write-Wins (LWW)**: Keep the highest-timestamped write on conflict; simple but can silently drop concurrent writes.
- **LRU**: Evict the least-recently-used entry when a bounded cache is full.
- **max-age / s-maxage**: HTTP directives for browser-cache and shared-cache freshness windows respectively.
- **Memoization**: Caching a function's return value keyed by its arguments.
- **Multi-region / multi-tier caching**: Caches spread across geographic regions / stacked as browser→CDN→app-cache→DB-buffer.
- **Negative caching / negative TTL**: Caching the fact that a lookup found nothing, with its own (usually shorter) TTL.
- **no-cache / no-store**: "Store but revalidate before serving" vs. "never store at all."
- **Normalization**: Canonicalizing a request (sorted params, stripped irrelevant ones) before computing its cache key.
- **Origin**: The authoritative, slower source a cache sits in front of.
- **Origin shield**: A mid-tier cache between edge nodes and origin that collapses many edge misses into few origin calls.
- **Out-of-process / in-process cache**: Shared network service (Redis) vs. local process memory (a Map) — survives restarts and shares state vs. not.
- **Partition tolerance**: Continuing to operate despite network partitions between nodes — effectively mandatory in distributed systems.
- **Personalization**: Per-user response content; must never enter a shared cache under a shared key.
- **Private / public**: `Cache-Control` directives forbidding vs. explicitly permitting shared-cache storage.
- **Probabilistic early recomputation**: Refreshing a hot value before expiry with rising probability as TTL nears zero, avoiding the expiry event entirely.
- **Read-through**: The cache itself fetches from the origin on miss, transparent to the caller.
- **Read-your-writes**: A guarantee that a client always sees its own most recent write, even via replicas/caches.
- **Recompute lock**: A short-lived "being rebuilt" marker; a simpler, less robust alternative to single-flight.
- **Redis**: The canonical out-of-process, in-memory key/value cache store.
- **Replica / replication lag / replication gossip**: A DB copy that trails the primary; the delay before it catches up; the peer-to-peer protocol that propagates writes across regions.
- **Request coalescing / single-flight**: Collapsing concurrent misses on the same key into one origin call.
- **Session pinning**: Routing a writer's reads to the primary (or bypassing cache) for a short window after their write.
- **Source of truth**: The authoritative store a cache is a copy of; disagreements are always resolved in its favor.
- **Stale-while-revalidate**: Serve a stale response instantly while refreshing in the background.
- **Staleness**: A cached value no longer matching the origin's current answer — inherent to caching, not a bug.
- **Synchronous invalidation**: Evicting affected cache keys as part of the write path itself, before acknowledging.
- **Tag-based invalidation / tag index**: Tagging cache entries with logical entity labels at write time so one write can evict all dependents via a secondary tag→keys index.
- **TTL**: The duration an entry is considered valid before expiry.
- **Update-on-write**: Overwriting the cache entry with the new value on write; faster but racy — see invalidate-on-write.
- **Wildcard / prefix purge**: Bulk-deleting all keys matching a pattern; simpler than tags but either too narrow or too broad.
- **Write-through**: Writing cache and DB together, synchronously; consistent but slower writes.
- **Write-behind / write-back**: Acknowledging on cache write, flushing to DB asynchronously; fast but can lose acknowledged writes on crash.
