# Cache-Aside: The Fast Copy
> Check the cache first, fall through to the source of truth on a miss, and write what you found back into the cache before you hand it to the caller — a pattern that trades staleness risk for latency and load relief, and that quietly breaks things when you deploy it without a plan for invalidation.

**Tier:** 5/10 - The Fast Copy | **Lesson handle:** `cache-aside`

## Intuition

You keep a photocopy of a document you look up often, on the desk next to you, instead of walking to the file room every time. When someone asks for it, you check the desk first. There, hand it over — fast. Not there, walk to the file room, get the original, hand it over, *and* leave a photocopy on the desk for next time. The file room (the database) still owns the real document. Your desk copy (the cache) is disposable, always reproducible, and might be a little out of date if someone updated the file room copy after you made your photocopy.

That's the entire pattern. Everything else in this lesson is what happens when that simple idea meets concurrency, failure, and money.

Cache-aside is sometimes called "lazy loading" because the cache only ever gets populated in response to a real request — nobody pre-warms it with guesses. This is the opposite instinct from a naive cache that tries to keep everything mirrored up front. Cache-aside says: don't cache anything until someone actually asks for it, then remember it just long enough to matter.

## What's actually happening

The application code — not the cache, not the database — owns the logic. That's the "aside" in cache-aside: the cache sits *beside* the data store, not in front of it as a transparent layer. Three moves, always in the same order:

1. **Read path.** On a request, check the cache by key. If present (a *hit*), return it immediately — the database is never touched.
2. **Miss path.** If absent (a *miss*), read from the source of truth (database, external API, expensive computation), then write that value into the cache with a time-to-live (TTL), then return it to the caller.
3. **Write path.** On a write to the source of truth, the application either invalidates (deletes) the corresponding cache entry or updates it directly. It does *not* rely on the cache to somehow know the data changed — the cache has no idea where its data came from.

The mechanism that makes this safe over time is the TTL. Every cached entry expires. That expiry is your safety net for every invalidation path you forgot to write — worst case, the cache serves stale data for at most one TTL window. This is why cache-aside is describable as trading **consistency for latency**: you are explicitly choosing to sometimes serve data that's a few seconds or minutes old, in exchange for not hitting the database on every request.

Notice what the pattern does *not* solve. It does not solve high-write-volume hot keys (see the resilience-failure-handling lesson on backpressure for that shape of problem). It does not solve cross-service data consistency (that's CQRS/saga territory, rung 9). It solves exactly one thing: expensive, repeatable reads getting a fast path.

### The three failure modes baked into the shape

Because the cache and the source of truth are two separate stores updated by two separate operations, there are three race conditions worth naming precisely, because they show up in interviews and in 2am pages alike.

- **Cache stampede (a.k.a. thundering herd):** A popular key expires. A hundred concurrent requests all miss at once, all go to the database simultaneously, and the sudden load spike can take the database down — the exact thing the cache existed to prevent. Mitigated with request coalescing (one thread fetches, others wait) or jittered TTLs so keys don't all expire in the same instant.
- **Stale read after concurrent write:** Request A misses, starts reading from the database. Before A finishes, Request B writes a new value and invalidates the cache. A's stale read then completes and writes the *old* value back into the cache, overwriting nothing (the cache was just invalidated) — leaving stale data cached until the next TTL expiry or write. This is a genuine, hard-to-eliminate race in cache-aside; the practical mitigations are short TTLs, versioned/timestamped cache entries, or accepting the bounded staleness window.
- **Cold cache after restart/deploy:** A freshly deployed cache node (or a cache that was flushed) starts with nothing in it. Every request is a miss until it warms up, meaning a deploy can produce a temporary database load spike that looks like an incident. This is why some teams pre-warm caches for known-hot keys before cutting traffic over, even though cache-aside itself is lazy by design.

## The workflow (copy this)

```mermaid
flowchart TD
    A[Request for key K] --> B{K in cache?}
    B -- Hit --> C[Return cached value]
    B -- Miss --> D[Read K from database]
    D --> E[Write K into cache with TTL]
    E --> F[Return value to caller]
    G[Write to K in database] --> H[Invalidate or update K in cache]
```
**Reads try the cache first and populate it on miss; writes go to the database and then evict the cache — two separate paths, one shared key.**

Apply it in this order when you're adding a cache-aside layer to an existing read path:

1. Identify a genuinely hot, genuinely expensive read — not everything deserves a cache.
2. Pick a key scheme that uniquely identifies the cached value (include any parameters the query depends on, e.g. `user:42:profile`, not just `user:42`).
3. Pick a TTL that reflects how stale the data is allowed to get — this is a business decision, not a technical one, and it should be justified to whoever owns that data's freshness requirement.
4. Wire the miss path: read-through to source, write-back to cache, then return.
5. Wire the write path: on every write/update/delete of that data, invalidate (don't try to cleverly update) the cache entry. Invalidation is simpler to reason about and get right than in-place updates.
6. Decide your stampede mitigation up front if the key is hot enough that simultaneous misses are plausible.
7. Instrument hit rate. If it's low, the cache isn't earning its complexity — reconsider or fix the key scheme/TTL.

## Produce the artifact

Write a one-page cache-aside decision record for a real (or realistic) endpoint in a system you know. Fill in:

- **Endpoint / query being cached**, and the measured or estimated cost of the uncached path (latency, DB load, $ per call to a third-party API).
- **Cache key format**, explicit enough that two engineers would derive the identical key independently.
- **TTL and its justification** — tie it to a real staleness tolerance ("stock counts can be 30s stale because checkout re-validates," not "30s felt right").
- **Invalidation trigger(s)** — which write paths must remember to invalidate this key, and what happens if one of them forgets (this is the part people skip — name it explicitly).
- **Stampede risk** — is this key hot enough that simultaneous misses are plausible? If yes, name the mitigation (coalescing, jitter, or "accepted, low traffic").
- **One paragraph arguing whether caching is the right call at all**, using the Pitfalls section below as your checklist.

This artifact is the thing you'd actually want to find attached to a PR that adds a cache — it forces the invalidation and staleness questions to be answered before the code ships, not discovered in an incident review.

## Pitfalls

- **Caching data that changes as often as it's read.** If the write rate rivals the read rate, the cache is invalidated almost as often as it would've been queried — you've added a moving part with no payoff. Cache-aside earns its keep on read-heavy, write-light data.
- **No invalidation plan, TTL as the only defense.** "It'll expire eventually" is a valid strategy only if you've deliberately chosen it and sized the TTL to the actual staleness tolerance. Treating TTL as an excuse to skip writing invalidation logic is how a checkout flow shows a product as "in stock" for five minutes after it sold out.
- **Caching for correctness-sensitive data.** Account balances, permission checks, inventory counts at checkout — anywhere a stale read causes a wrong decision (not just a slightly outdated display), cache-aside is often the wrong tool, or needs a much shorter TTL / explicit re-validation than you'd default to.
- **Keys that collide or under-specify.** Forgetting to include a query parameter, tenant ID, or locale in the key means two different requests silently share one cached answer. This is a correctness bug that looks like flaky caching.
- **Treating the cache as durable.** Cache-aside caches are disposable by design — the source of truth can always regenerate them. If a team starts writing data *only* to the cache (no DB write), that's not cache-aside anymore; it's an ad hoc, non-durable datastore wearing a cache's name.
- **Adding a cache before measuring.** The most common overkill case: caching a read that's already fast and already low-volume. This adds an invalidation surface, a stampede risk, and a staleness question for zero measured benefit. Profile first.
- **Ignoring the stampede case on a genuinely hot key.** Fine for low-traffic keys; a production incident for a homepage-level key. If a key is hot enough to need caching, it's hot enough to think about what happens when it expires under load.

> **Common misconception:** "The cache and the database are always in sync because I invalidate on every write." Invalidation removes stale entries going forward, but it does not close the race between a concurrent read-miss and a write (see "stale read after concurrent write" above). Cache-aside gives you *eventual*, bounded-by-TTL consistency between cache and source of truth — not strict consistency. If your system needs strict consistency, cache-aside is the wrong pattern for that data.

## Terms used

- **Source of truth:** The authoritative store (usually a database) that the cache is a disposable copy of.
- **Hit / miss:** A cache lookup that finds (hit) or doesn't find (miss) the requested key.
- **TTL (time-to-live):** The duration a cached entry is considered valid before it's treated as expired and re-fetched on next access.
- **Read-through / write-back (as used here):** The miss-path behavior of reading from source then writing the result into the cache — note some literature uses "read-through" for a different, cache-owned variant; this lesson uses it descriptively, not as that formal pattern name.
- **Stampede / thundering herd:** Many concurrent requests missing the same expired key at once and overwhelming the source of truth simultaneously.
- **Request coalescing:** A stampede mitigation where the first miss triggers the fetch and concurrent requests for the same key wait on that one in-flight fetch instead of each starting their own.
- **Invalidation:** Removing or marking-stale a cache entry, typically triggered by a write to the corresponding source-of-truth data.
- **Eviction:** Removal of a cache entry by the cache itself (TTL expiry, or memory-pressure policies like LRU), as opposed to invalidation, which is application-triggered.

## Going deeper

- Microsoft's Azure Architecture Center "Cache-Aside pattern" is the canonical write-up this lesson tracks closely — worth reading directly for its sequence diagrams and Azure-specific implementation notes.
- AWS's caching guidance under the "ElastiCache" and Well-Architected Performance Efficiency pillar documentation covers the same lazy-loading pattern under AWS's own terminology, plus write-through as the contrasting alternative (write-through updates the cache synchronously on every write, trading write latency for zero-race-window reads — worth comparing against cache-aside's async, invalidate-and-let-it-repopulate approach).
- Cross-link: **caching** (this workspace/adjacent guide) goes deeper on eviction policies (LRU, LFU), cache topologies (local vs. distributed vs. CDN), and write-through/write-behind as siblings to cache-aside.
- Cross-link: **resilience-failure-handling** covers what happens when the cache *itself* becomes unavailable — should a cache outage fail the request or fall back to the database unprotected? That's a bulkhead/circuit-breaker question layered on top of cache-aside, not part of cache-aside itself.
- Cross-link: **event-driven-architecture** is relevant if you outgrow TTL-based invalidation and move to event-driven cache invalidation (a write publishes an event, subscribers invalidate their local caches) — common in distributed systems with many cache-holding services.

## Check yourself

1. In your own words, what are the three steps of the cache-aside miss path, in order?
2. Why is a cache-aside cache considered "disposable," and what breaks if a team starts treating it as durable?
3. Describe the stale-read race condition that can happen between a concurrent write-and-invalidate and a slow read-and-populate. What are two mitigations?
4. Name two concrete signals that a read path is a bad candidate for cache-aside.
5. What's the difference between eviction and invalidation?

<details>
<summary>Answers</summary>

1. Check the cache (miss), read from the source of truth, write the result into the cache with a TTL, return it to the caller.
2. It's disposable because the source of truth can always regenerate it — if it's lost, evicted, or wrong, nothing is permanently lost. It breaks if data is written *only* to the cache with no corresponding durable write, because then losing the cache means losing the data.
3. Request A starts a slow read from the database (after missing cache). Request B writes new data and invalidates the cache. A's stale read finishes and writes the old value into the now-empty cache slot, leaving stale data cached until the next TTL expiry. Mitigations: short TTLs to bound the staleness window, or versioned/timestamped cache writes that refuse to overwrite a newer invalidation.
4. High write-to-read ratio (cache is invalidated almost as often as it'd be read), and correctness-sensitive data where a stale read causes a wrong decision, not just a stale display (e.g., account balance, checkout inventory).
5. Eviction is the cache removing an entry on its own (TTL expiry or memory pressure like LRU); invalidation is the application explicitly telling the cache an entry is stale, typically triggered by a write to the source of truth.

</details>

## TL;DR

Cache-aside is application code checking a cache before a database, populating the cache on miss, and invalidating it on write — a lazy, disposable speed layer that trades strict consistency for latency and reduced load, bounded by a TTL you choose deliberately. It shines on hot, expensive, read-heavy data and actively hurts you on write-heavy or correctness-sensitive data, where the stampede and stale-read races it introduces cost more than the latency it saves.
