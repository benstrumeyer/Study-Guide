# L08 — Cold-Start Safety & Tag-Based Invalidation

> **Two problems every production cache must solve**: filling safely when every key is cold, and clearing precisely when data changes — and most systems only get one of them right.

**Tier:** Advanced  ·  **Lesson handle:** A cache demonstrating cold-start safety (coalesced cold fills plus negative caching of a known-missing key with its own short TTL) and tag-based invalidation (entries tagged at write, then one tagged write evicting all dependents), with a note on tag-index memory cost vs a wildcard purge.

---

## Intuition

Picture a public library that closed for a full renovation. Every shelf was cleared, every book moved to temporary storage. On reopening day, the first hundred patrons all walk in and immediately head to the same popular shelf — "New Releases." The books aren't there yet. In the old system, each patron would go ask a librarian, who would go to the storage warehouse, find the book, bring it back, and hand it over. A hundred patrons means a hundred warehouse trips for the same shelf. The warehouse team is crushed. This is your cache after a deploy, a flush, or a restart: every key is cold, and every request stampedes the origin at once.

The smart reopening plan sends one person to the warehouse for each shelf. Everyone else who wanted the same shelf gets a ticket and waits in a small queue. When that one person returns, the whole queue gets served at once. One warehouse trip, a hundred satisfied patrons. This is request coalescing applied to a cold start.

Now here is a subtler problem. One patron asks for a book that genuinely does not exist — say, a sequel that was announced but never published. The librarian checks the warehouse. Not there. Returns with nothing. An hour later, another patron asks for the same book. Another warehouse trip. Nothing again. By end of day, a dozen patrons have sent the librarian on fruitless trips to confirm the same absence. The fix is a small slip of paper in the card catalogue: "Book X — confirmed does not exist as of 2 PM today." Future requests read the slip and save the trip. If the book ever does arrive, the slip gets replaced. This is negative caching: remembering that something is absent so you do not prove that absence over and over again.

These two mechanisms — coalescing cold fills and negative caching — work together to keep your system upright when the cache is empty. But once the cache fills, a second class of problem appears: how do you clear it precisely when data changes? If a user updates their profile, you may have a dozen cached pages, fragments, and API responses that all embed that profile. Deleting by individual key is fragile — you have to remember every key. Deleting by wildcard or prefix is blunt — you might sweep away unrelated entries and create a second cold start. What you want is a surgical instrument: tag each entry with logical labels at write time, then pull a single lever that evicts every entry carrying a given tag. This is tag-based invalidation, and the price you pay for that precision is a secondary index you must maintain.

---

## What's actually happening

### The cold-start problem in detail

A cold start is any moment when your cache contains no useful data. The three common causes are:

**Fresh deploy.** You restart your application fleet. New processes start with empty in-process caches. If you are using Redis, a deploy might not flush it — but if you deployed with a schema change that makes old cached data structurally invalid, you probably did flush it, or you should have. Either way, the first requests after the restart hit a cache that cannot help them.

**Deliberate flush.** A bug caused bad data to be cached. You ran `FLUSHDB` or issued a mass-delete. The cache is now correct but empty. Every request that was previously served from cache now hits the origin.

**First-ever startup.** You are launching a new service or a new environment. No warm data exists anywhere. The origin takes the full load immediately.

In all three cases the problem is the same: the request rate the origin was designed to handle assumes the cache is absorbing most of the traffic. When the cache absorbs nothing, the origin gets hit at full rate, often all at once, often for the same popular keys. If the origin was sized for a ten-percent miss rate, it suddenly receives ten times the load it was designed for. Systems that seemed comfortably provisioned collapse within seconds of a cache flush.

### Coalescing as the first line of defense

You already met request coalescing in Rung 5. Here it is doing a slightly different job. In Rung 5, coalescing addressed the stampede when a single hot key expired during steady-state operation. In a cold start, the problem is structural: nearly every key is cold simultaneously, and the fleet (potentially dozens of application servers) is all missing independently.

The coalescing pattern is the same: when a key is missing, one request takes the lock and goes to the origin; all other requests for the same key wait and receive the result when the lock-holder returns. The implementation detail that matters at cold start is that you must apply this consistently across your entire fleet. In-process coalescing only prevents multiple in-flight requests within a single process. If you have twenty application servers, each one will still send one request per cold key, giving you twenty origin calls where one would do. Effective cold-start coalescing usually lives in a shared layer — Redis itself, or a dedicated request-coalescing proxy — so the "only one in-flight request per key" invariant spans the fleet.

### Negative caching: remember the absence

Missing data requests are a classic stampede vector that teams routinely forget to protect. Consider a REST endpoint that looks up a user by ID. Most user IDs in your system exist. But your system probably also receives requests for IDs that do not exist — crawlers, stale links, speculative requests, or attackers enumerating IDs. For those IDs, every request goes all the way to the database, confirms the row is absent, and returns a 404 or null. The cache sees a miss and does nothing, because there is no data to store. The next request does the same thing.

Negative caching breaks this cycle by explicitly storing the absence. When a lookup returns nothing, you write a sentinel value — a special marker that means "this key was looked up and the answer was nothing" — and you give it a TTL. Future requests for the same key hit the cache, read the sentinel, and know immediately to return empty without touching the origin. The origin call is eliminated.

The TTL for a negative cache entry requires separate thought from the TTL for a positive entry. A positive entry goes stale when the data changes. A negative entry goes stale when the thing that was absent comes into existence. If you cache a negative result for twenty-four hours and a new user registers with that ID ten minutes later, every request for that user for the next twenty-three hours and fifty minutes will incorrectly receive a "not found" response. So negative TTLs are almost always shorter than positive ones — minutes rather than hours, seconds rather than minutes in high-churn scenarios. The exact value depends on how quickly absent things can appear: in a user registration flow, a newly registered user might need to be visible within thirty seconds; in a product catalogue, a newly added SKU might have a few minutes of tolerance.

A common subtlety: negative caching works best when you have a reasonably bounded key space. If an attacker is enumerating random 128-bit IDs, every request is a distinct key that was never cached before, and you gain nothing. In that situation, rate limiting and input validation are the right defenses; negative caching is not.

### Warm-up and pre-fill as a complement

Coalescing and negative caching are reactive: they protect the origin once requests arrive. Pre-fill (also called warm-up) is proactive: before you open the cache to real traffic, you prime it with likely-to-be-requested data.

A typical warm-up script runs as part of your deploy process, after the new cache is available but before the load balancer routes traffic to the new fleet. It fetches the top-N most popular keys by reading from analytics or a frequency log, calls the origin, and writes the results into the cache. By the time real users hit the system, the hottest entries are already warm.

The danger is that your warm-up script itself becomes a stampede against the origin. If you write a loop that fires a thousand parallel requests at the origin to pre-fill a thousand keys, you may replicate the very problem you were trying to prevent. The fix is to throttle the warm-up: a controlled rate of fill requests with a small concurrency limit. You accept that the warm-up takes a few minutes rather than a few seconds, in exchange for not overwhelming the origin.

Pre-fill is not always necessary or practical. If your key space is very large (billions of user-specific entries), pre-filling is impossible — you can only fill the warm-up on request. If your TTLs are short (seconds), the pre-filled values will expire quickly and the benefit is limited. Pre-fill is most valuable for a relatively small set of globally popular, long-lived entries: the homepage content, the top product listings, the configuration data that every request needs.

### Precise invalidation: why blunt tools fall short

When data changes, you need the cache to reflect that change before TTL expiry. The blunt approaches:

**Single-key delete** is exact but narrow. You know exactly which key to delete, so you delete it. This works perfectly when there is a one-to-one relationship between a piece of data and a single cache key. It breaks down when one piece of data contributes to many cache keys. A user's display name might appear in their profile page, in every comment they have posted, in a "top contributors" list, in search results, in activity feeds, and in notification emails. If you store all of these as separate cache keys (which you should, to allow fine-grained expiry), you would need to know and delete all of them individually every time the user changes their name. Maintaining that list is fragile; you will inevitably miss one.

**Wildcard or prefix purge** broadens the scope: delete every key that starts with `user:42:` or matches `*product:99*`. This is easy to implement and catches keys you forgot about. The cost is over-eviction: you may be clearing entries that did not actually depend on the changed data, triggering unnecessary origin calls for those keys. If your key naming is not perfectly scoped — if you have a key like `homepage:featured` that happens to embed user 42's data alongside data from many other users — a prefix purge on `user:42:` will not catch it. And a broader wildcard that catches it will also catch many things that had nothing to do with user 42.

The gap between these two tools is the motivation for tag-based invalidation.

### Tag-based invalidation: surgical precision

The core idea is a secondary index. When you write a cache entry, you also record which logical entities that entry depends on. These labels are called tags. A cache entry for a product detail page might carry tags `product:99`, `category:footwear`, and `vendor:23`. A cache entry for a user profile page might carry `user:42`.

When an entity changes, you issue an invalidation by tag rather than by key. "Invalidate everything tagged `product:99`." The cache layer looks up the tag index — a set of cache keys associated with that tag — and deletes every key in that set. The call site (your application code that handles the write) only needs to know the logical entity that changed. It does not need to know the full enumeration of cache keys that embed that entity. That knowledge lives in the tag index.

The mechanism is straightforward in principle:

- **At write time**: write the cache entry with its value and TTL as usual, then also record the mapping from each of the entry's tags to the entry's key. In Redis, the tag index is typically a Set per tag: `SADD tag:product:99 "page:product:99:detail" "page:product:99:related" "search:results:footwear:page3"`.

- **At invalidation time**: look up the Set for the changed tag, get back the list of dependent keys, delete all of them (and delete the Set itself so the index is clean).

The result is that a single write — `product 99 has been updated` — invalidates every cache entry that embeds product 99's data, regardless of how those entries are named, regardless of whether they are product pages, search results, recommendation widgets, or bundle pages that happen to include product 99.

### The cost: the tag index is not free

Tag-based invalidation is a real trade-off, not a free upgrade over prefix purges. The secondary index consumes memory. Every tag-to-key mapping you maintain is an additional data structure in your cache. If you have a million cached entries and each carries an average of three tags, you have three million tag-index entries in addition to the million cached values. In Redis, where Sets have per-entry overhead, this can meaningfully inflate your memory footprint.

The index also requires maintenance. When a cache entry expires naturally (TTL runs out), its keys are removed from the cache — but the tag index still contains those keys. The Set for `tag:product:99` may accumulate stale key references over time. If you never clean them up, the index grows without bound. There are a few approaches:

**Lazy cleanup**: when you do a tag purge, attempt to delete the listed keys; any that are already expired will simply return a no-op. Then delete the Set. This works if you invalidate tags regularly. If a tag is only invalidated rarely, the Set may grow very large before it is cleaned.

**TTL on tag index entries**: give each tag Set its own TTL, set slightly longer than the longest TTL of any entry that might be tagged with it. This bounds the growth but requires careful calibration — if the tag Set expires before all the entries it tracks, you lose invalidation coverage.

**Explicit cleanup at entry expiry**: some cache frameworks allow expiry callbacks; you can hook into these to remove the key from all its tag Sets when it expires. This is the cleanest approach but requires framework support.

The memory overhead is a concrete reason to prefer wildcard/prefix purges when they are precise enough. If your key naming is disciplined — `product:99:*` really does capture exactly the right entries and nothing else — a prefix purge is cheaper and simpler. Tag-based invalidation earns its overhead when key naming cannot capture the dependency graph, which is common in systems where cache keys are content-addressed (hashes) or where one logical entity appears in many different kinds of pages.

### When precision is worth the indexing overhead

Use tag-based invalidation when:

- A single piece of data appears in many differently-named cache entries and you want a single invalidation call to cover all of them.
- Your cache keys are content-addressed or hash-based and do not embed the entity identity in a predictable prefix.
- Over-eviction from prefix purges causes noticeable performance degradation (the evicted entries trigger expensive origin calls, and the eviction scope is substantially broader than necessary).
- You have a business correctness requirement: stale data after a write is not acceptable, and TTL-only expiry is too slow.

Use prefix purges (or TTL-only expiry) when:

- Your key namespace is well-scoped and a prefix cleanly isolates the affected entries.
- The memory overhead of a tag index would be disproportionate to the benefit.
- The data changes infrequently, so TTL expiry handles most freshness needs anyway.
- Your cache layer does not give you a clean way to maintain a secondary index (some managed services make arbitrary Set operations difficult).

The two approaches are not mutually exclusive. A pragmatic system might use tag-based invalidation for a small number of high-value, high-complexity entity types (product catalogue, user profiles) and rely on prefix purges or TTL for everything else.

---

## The workflow (copy this)

1. **Identify your cold-start vectors.** List the events that could leave your cache empty: fresh deploy, deliberate flush, first-time startup, region failover. For each, estimate the number of keys that would be cold simultaneously and the origin's capacity to absorb cold-miss traffic.

2. **Add fleet-level coalescing on cold paths.** For keys that will be requested by many clients simultaneously when cold, route the fill through a shared coalescing layer (Redis lock, distributed mutex, or a request-coalescing proxy). Verify that the coalescing spans the full fleet, not just within a single process.

3. **Identify your missing-data paths.** Audit every lookup that can legitimately return nothing: user not found, product not found, permission denied, ID does not exist. For each, decide whether the absence is stable enough to cache and for how long.

4. **Add negative caching with a separate short TTL.** Write a sentinel value (a distinct marker, not null or empty string — those can be ambiguous) on every negative result. Set a TTL that is short enough that newly-created items appear within an acceptable window. Document the TTL separately from your positive-entry TTL so future engineers know to tune them independently.

5. **Decide whether pre-fill is appropriate.** If you have a small set of globally popular, long-lived keys, add a warm-up step to your deploy process. Throttle it to avoid self-stampeding.

6. **Enumerate your invalidation requirements.** For each entity type that can change, list every cache entry format that embeds it. If the list is long and the keys are not cleanly prefixed by entity, tag-based invalidation is warranted.

7. **Add tag annotation at every cache write.** Modify your cache-write code paths to also record tag-to-key mappings in the tag index. Do this for every write path, not just the ones you remember today — missing a single write path means some entries will not be tagged and will survive invalidations.

8. **Add tag-eviction on every relevant write.** In the code paths that modify an entity, trigger tag invalidation for all tags associated with that entity. Keep the invalidation call in the same transaction scope as the database write where possible, or immediately after.

9. **Add tag index maintenance.** Decide on your cleanup strategy (lazy, TTL, expiry callback) and implement it. Monitor the size of your tag Sets to detect unbounded growth.

10. **Measure.** After a controlled cold-start test (flush the cache in a staging environment with production-like traffic), observe: did the origin stay within capacity? What was the hit rate in the first sixty seconds? After tag invalidations, do affected pages reflect fresh data within your correctness SLA?

---

## Produce the artifact

```
COLD-START + TAG INVALIDATION DESIGN SHEET
==========================================

Service / cache layer: ___________________________
Cache backend: ___________________________________

-- COLD-START SAFETY --

Cold-start vectors:
  [ ] Fresh deploy (app-level cache reset)
  [ ] Deliberate cache flush
  [ ] First-time startup / new environment
  [ ] Failover to empty regional cache
  [ ] Other: ______________________

Coalescing strategy:
  Scope:  [ ] In-process only   [ ] Fleet-wide (shared)
  Mechanism: ______________________________
  Keys protected by coalescing: ___________

Negative caching:
  Paths that can return nothing:
    - ____________________ negative TTL: _____
    - ____________________ negative TTL: _____
    - ____________________ negative TTL: _____
  Sentinel value used (must be distinct from null/empty): _______
  Positive TTL for comparison: ________________

Pre-fill / warm-up:
  [ ] Not needed (key space too large or TTLs too short)
  [ ] Yes — top-N keys: ____________________
  Warm-up rate limit: _______ req/sec
  Triggered by: [ ] Deploy hook  [ ] Manual  [ ] Cron

-- TAG-BASED INVALIDATION --

Entity types using tag invalidation:
  Entity          | Tags assigned              | Cache key patterns tagged
  --------------- | -------------------------- | -------------------------
  ______________  | __________________________ | ________________________
  ______________  | __________________________ | ________________________
  ______________  | __________________________ | ________________________

Tag index storage:
  Location: _______________________ (e.g., Redis Sets)
  Key pattern for tag Sets: tag:<entity-type>:<id>
  Estimated entries per tag Set: _______
  Estimated total tag index memory: _______

Tag index maintenance strategy:
  [ ] Lazy cleanup at invalidation time (delete Set after purge)
  [ ] TTL on tag Sets (TTL value: ______)
  [ ] Expiry callback hooks
  [ ] Scheduled cleanup job

Invalidation triggers:
  Entity update path    | Tag(s) invalidated
  ____________________  | ____________________
  ____________________  | ____________________
  ____________________  | ____________________

Decision: tag-based vs prefix purge:
  Using tags because: _______________________________
  (OR) Using prefix purge because key naming is sufficient: ____

-- MEMORY COST NOTE --

Estimated number of cached entries: __________
Average tags per entry: __________
Estimated tag index entries: __________  (= entries × avg tags)
Estimated tag index memory overhead: __________
Acceptable? [ ] Yes  [ ] No — revisit strategy

-- VALIDATION --

Cold-start test: flush cache in staging → apply production traffic →
  Origin stayed within capacity?          [ ] Yes  [ ] No
  Hit rate at 60 seconds post-flush: ______
  Hit rate at 5 minutes post-flush: ______

Tag invalidation test: update entity → verify all tagged keys reflect
  fresh data within SLA?                  [ ] Yes  [ ] No
  Any untagged entries found?             [ ] Yes  [ ] No → fix write paths
```

---

## Pitfalls

**Pitfall 1: Negative TTL set too long**
The tell: users who just registered, created a product, or took any action that creates a new entity get "not found" errors for minutes or hours after the creation succeeds. The entity exists in the database but the negative cache entry has not yet expired.
Fix: set negative TTLs separately and deliberately shorter than positive TTLs. Review them every time you tighten a latency SLA for freshness. In high-churn systems (frequent creates), consider negative TTLs in the single-digit-seconds range.

**Pitfall 2: Tag index growing unbounded**
The tell: Redis memory usage climbs steadily over days without a corresponding climb in the number of live cache entries. Inspection shows tag Sets with thousands of keys, most of which are already expired.
Fix: implement a cleanup strategy before you ship. Lazy cleanup (delete the Set after every tag purge) works if tag purges happen regularly. TTLs on tag Sets work for bounded entity lifetimes. Without cleanup, a long-running system will accumulate stale index entries indefinitely.

**Pitfall 3: A write path that skips tagging**
The tell: after a tag invalidation, some pages correctly show fresh data and others still show stale data. The stale pages were written through a different code path (a background job, a bulk update, an admin tool) that was not updated when you added tagging.
Fix: centralize cache writes through a single abstraction (a cache service class, a repository layer) that always applies tagging. If you have scattered direct cache writes across the codebase, each one is a potential gap. Audit every write path before shipping tag invalidation. The test: after any entity update, confirm that every known entry type that embeds that entity is fresh.

**Pitfall 4: Warm-up that itself stampedes the origin**
The tell: your deploy process kicks off a warm-up script, and immediately after the deploy begins, origin error rates spike and latency climbs before real users have even arrived. The warm-up was the cause.
Fix: throttle the warm-up. Use a rate limiter, a concurrency cap, or a staged fill that ramps up gradually. The warm-up should look like light background traffic to the origin, not a burst.

**Pitfall 5: Treating wildcard purge as operationally free**
The tell: an operator issues a wildcard purge to fix a cache consistency problem, expecting it to be a quick and cheap operation. Instead, cache hit rate drops to near zero for several minutes, origin is overwhelmed, and users experience timeouts. Everyone is surprised.
Fix: treat a wildcard purge the same way you would treat a cache flush: as a planned operation with a warm-up phase prepared, executed during a low-traffic window when possible, with origin autoscaling pre-warmed. A wildcard purge over a large keyspace is effectively a cold start for that namespace. Plan for it accordingly.

**Pitfall 6: In-process coalescing only, in a multi-process fleet**
The tell: after a cache flush, origin error rates spike proportionally to the number of application server instances. With ten servers, you get ten times the cold-miss origin calls you expected. With fifty, fifty times.
Fix: coalescing must be fleet-wide for cold-start protection to hold. Move the coalescing lock into a shared layer (the cache backend itself, or a distributed locking mechanism). Verify the behavior by testing with a multi-instance staging environment, not just locally.

---

## Terms used

- **Cold-start**: the condition where a cache contains no useful data, causing all requests to miss and hit the origin. Occurs after a flush, restart, or first-ever launch.

- **Negative caching**: the practice of storing a sentinel value for a lookup that returned nothing, so that future requests for the same absent key are served from cache rather than hitting the origin again.

- **Negative TTL**: the time-to-live applied specifically to a negative cache entry. Set separately from the positive TTL and usually shorter, because absent things may come into existence sooner than present things change.

- **Warm-up / pre-fill**: proactively populating a cache with likely-to-be-requested data before live traffic arrives, typically as part of a deploy process. Prevents the first wave of real requests from all missing simultaneously.

- **Request coalescing**: collapsing multiple simultaneous requests for the same cold key into a single origin call, serving all waiting requesters from the single response. Prevents the thundering herd at cold start and on hot-key expiry.

- **Tag-based invalidation**: a cache invalidation strategy where entries are annotated with logical tags at write time, and invalidation is issued by tag rather than by key. All entries sharing a tag are evicted by a single invalidation call.

- **Tag index**: the secondary data structure (typically a Set per tag) that maps each tag to the set of cache keys that carry it. Required for tag-based invalidation; consumes memory and requires maintenance.

- **Wildcard / prefix purge**: deleting all cache keys that match a pattern (e.g., all keys beginning with `product:99:`). Simpler than tag-based invalidation but either too narrow (misses keys not following the naming convention) or too broad (evicts unrelated entries).

- **Origin**: the authoritative, slower data source that the cache sits in front of — typically a database, an external API, or a compute-heavy process. The thing you are protecting from excess load.

- **Eviction**: removing one or more entries from a cache, either because they expired (TTL-based), because the cache is full (policy-based, e.g., LRU), or because they were explicitly invalidated.

- **Hit rate**: the fraction of cache lookups that return a cached value rather than going to the origin. A core health metric; a sudden drop signals a cold start or over-aggressive invalidation.

- **Stampede / thundering herd**: the surge of simultaneous origin requests that occurs when many clients all miss the same key at the same time. The defining danger of a cold start.

- **Single-flight / recompute lock**: a mechanism that ensures only one in-flight origin request exists per cache key at any moment; all other requesters wait for the result of that single request.

---

## Going deeper

**Read:**
- Review Rung 5 (stampede and coalescing) to anchor the cold-start coalescing mechanics in the broader context of hot-key protection during steady-state operation.
- Review Rung 7 (read-your-writes and consistency) to understand how synchronous invalidation at write time interacts with the tag-eviction model — they are complementary.
- Study how Redis Sets behave under high cardinality tag membership, particularly the memory model for small versus large Sets, to develop an accurate intuition for tag index costs.

**Practice:**
- Implement a minimal tag invalidation system in a test environment: a Redis-backed cache where every write also records tag-to-key mappings in Sets, and every entity update calls a `purge_by_tag` function that reads the Set, bulk-deletes the keys, and then deletes the Set.
- Run a controlled cold-start test: fill a staging cache with representative data, flush it, replay a production-like traffic recording, and measure origin request rate and hit rate over the first five minutes. Verify that coalescing reduces the origin spike to a manageable level.
- Deliberately introduce a missing write path (skip tagging on one code route) and write a test that detects stale data surviving an invalidation. This makes the fragility of scattered cache writes viscerally clear.

**Bridge to Rung 9 — Edge-cache topology and cross-layer purge:**
Everything in this lesson assumed a single cache layer: one Redis cluster, one application-level cache. In Rung 9, you will extend these ideas into a multi-layer stack: browser cache → CDN edge nodes → origin shield → origin. Tag-based invalidation becomes substantially harder because edge nodes are geographically distributed, may number in the hundreds, and do not share a single tag index. A purge issued at one edge node does not automatically propagate to others. You will need to think about per-layer TTLs, edge-only versus full purge, the latency and cost of issuing purge requests to every edge node, and how to handle the window between when a purge is issued and when it has propagated everywhere. The cold-start and negative caching patterns generalize, but the invalidation architecture must be redesigned for a topology where the "cache layer" is not a single data structure but a planet-spanning mesh.
