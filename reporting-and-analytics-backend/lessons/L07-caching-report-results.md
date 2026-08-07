# Caching report results
> Compute the dashboard once, hand the same answer to everyone who asks for it — and don't let a thousand simultaneous cache misses stampede the database that just went cold.

**Tier:** 7/10 - Caching report results | **Lesson handle:** `caching-report-results`

## Intuition

Picture the CEO dashboard at 9:01am. Forty people open it in the same three minutes because the all-hands starts at 9:05. Every one of those forty page loads asks the same question: "what was revenue by region for the last 30 days?" If your rollup table (Tier 5) makes that query cheap — say it drops from a 40-second scan to an 80-millisecond read — you might think you're done. You're not. Forty concurrent 80-millisecond reads is still forty round trips, forty lock acquisitions, forty times the query planner does its work. Multiply by every widget on the dashboard and every dashboard in the company, and "cheap" queries add back up to real load.

The fix is the oldest trick in computing: don't do the same work twice. The first person to ask for "revenue by region, last 30 days" pays the cost of assembling that report. Everyone else who asks the identical question in the next few minutes gets the assembled answer handed back from memory. This is caching report results — not caching individual rows, not caching database connections, but caching the finished, assembled report: the JSON blob or rendered table that the dashboard actually displays.

It sounds like a rollup table wearing a different hat, and the two are cousins, but they solve different problems and fail in different ways. A rollup is a standing structure that someone (a cron job, a stream processor) keeps fresh on a schedule, whether or not anyone is looking at it. A cache is opportunistic — it only exists because someone asked, and it expires because nobody promised to keep it updated. Confusing the two is the most common mistake in this lesson, and it's worth sitting with before you touch any code.

## What's actually happening

**The key is the question, not the data.** A report cache entry is addressed by everything that makes one request's answer different from another's: the report type, the filter parameters (region, product line, customer segment), and — critically — the time bucket. "Revenue by region, last 30 days, as of the 9am refresh" is a different cache key than "as of the 10am refresh," even though the underlying SQL is identical. Get the key wrong — omit a parameter, or fail to bucket time — and you either serve stale answers to people who wanted fresh ones, or you never get a cache hit because every request looks unique.

A practical key scheme looks like:

```
report:revenue_by_region:v3:range=30d:region=all:bucket=2026-07-14T09:00
```

Notice three things baked in on purpose:
- **A version tag (`v3`)** so that when you change the report's calculation logic, old cached entries simply become unaddressable rather than getting served with new code and old semantics.
- **A time bucket, not a raw timestamp.** Rounding "now" down to the nearest refresh interval (every 5 minutes, every hour — whatever your freshness SLA is) means many requests inside that window collapse onto the same key, which is the entire point of caching. A raw timestamp would give every request its own key and a permanent 0% hit rate.
- **Every filter parameter that changes the answer**, in a canonical order, so `region=west&range=30d` and `range=30d&region=west` hash to the same key instead of silently doubling your cache.

**TTL is a freshness promise, not a performance knob.** You set a TTL (time-to-live) based on how stale an answer is allowed to be for this specific report, not based on how fast you want responses. A finance close report that only needs to be right as of last night's batch can have a TTL of hours. An operational dashboard someone is staring at during an incident might need a TTL of 30 seconds. The mistake is picking one global TTL for "reports" as a category — different reports have different staleness tolerance, and that tolerance is a product decision, not an infrastructure default.

**The stampede problem.** TTLs create a specific failure mode: the instant an entry expires, the next request misses the cache and goes to the database to rebuild it. If that report happens to be expensive and popular, dozens of requests can arrive in the gap between "cache entry expired" and "cache entry rebuilt," and every single one of them independently decides to recompute the same expensive query. This is a cache stampede (also called dogpiling or the thundering herd problem), and it can turn a cache — a thing meant to protect your database — into a synchronized hammer blow the moment it expires.

Three standard defenses, roughly in order of how much infrastructure they need:

1. **Locking / single-flight.** The first request to miss acquires a lock (or claims a "recomputing" marker) and does the work; everyone else who misses in that window waits for the lock holder's result instead of recomputing independently. Simple to reason about, adds latency for waiters, and needs a timeout so a crashed recomputation doesn't wedge the lock forever.
2. **Early / probabilistic refresh.** Instead of a hard expiry, entries carry a "soft" expiry earlier than the "hard" one. Once past the soft expiry, a request has a small, increasing probability of triggering a background refresh while still serving the (slightly) stale cached value to the requester. This spreads recomputation out over time instead of concentrating it at one instant, and nobody waits.
3. **Stale-while-revalidate.** Serve the expired value immediately, but kick off a refresh in the background (or hand it to the next request in line) so the *next* reader gets a fresh copy. Readers almost never see the raw expensive-query latency; the tradeoff is that someone, briefly, gets an answer that's a bit past its TTL.

All three share the same idea: separate "is this available to serve" from "is this the freshest possible answer," and never let more than one process rebuild the same expensive thing at the same time.

> **Common misconception:** "We have a rollup table, so we don't need a cache" — or its mirror image, "we have a cache, so we don't need a rollup table." A rollup keeps a summary fresh continuously regardless of demand; a cache stores an assembled answer only after demand exists, and lets it go stale between requests. A busy report often wants both: the rollup makes each individual query cheap (milliseconds instead of tens of seconds), and the cache means concurrent viewers share one of those cheap queries instead of each paying for their own.

Here's how a request actually flows through a report cache with stampede protection:

```mermaid
sequenceDiagram
    participant U1 as Viewer 1
    participant U2 as Viewer 2 (concurrent)
    participant C as Cache
    participant L as Lock
    participant D as Rollup table / DB

    U1->>C: GET report:revenue_by_region:...:bucket=09:00
    C-->>U1: MISS (expired or absent)
    U1->>L: acquire lock for this key
    L-->>U1: lock granted
    U2->>C: GET same key
    C-->>U2: MISS
    U2->>L: try acquire lock
    L-->>U2: lock held, wait
    U1->>D: run report query
    D-->>U1: assembled result
    U1->>C: SET result, TTL
    U1->>L: release lock
    L-->>U2: notify / unblock
    U2->>C: GET same key
    C-->>U2: HIT (serves U1's freshly cached result)
```

**Takeaway: the second viewer never touches the database — they wait a beat and get the first viewer's answer.**

## The workflow (copy this)

1. **Identify the report's natural freshness requirement.** Ask the report owner: "if this number is 2 minutes stale, does anyone notice or care?" That answer becomes your TTL and your time-bucket width. Don't guess — a too-short TTL buys you nothing (constant misses), a too-long one serves stale numbers during a live incident review.
2. **Design the cache key.** Include: report identifier, a version tag for the calculation logic, every filter/parameter in canonical (sorted) order, and the time bucket (not a raw timestamp). Write down the key format before writing code — it's the part people get subtly wrong.
3. **Decide what layer caches it.** Options, cheapest-to-build first: an in-process memory cache (fine for a single app server, useless behind a load balancer with multiple instances unless you accept per-instance misses); a shared cache like Redis or Memcached (the standard choice — one cache, all app instances hit it); an HTTP/CDN cache in front of a read-only reporting API (good when the report is truly public-read and cacheable at the edge). Most report-caching setups land on a shared in-memory store.
4. **Pick a stampede defense proportional to the report's cost and popularity.** A cheap query that's rarely concurrent doesn't need locking — let it recompute a few times, it's fine. An expensive query that forty people hit at 9:01am needs single-flight locking or stale-while-revalidate at minimum.
5. **Serve from cache first, always.** The request handler checks the cache before touching the rollup table or replica. On a hit, return immediately. On a miss, follow your chosen stampede defense, then populate the cache before returning.
6. **Invalidate on the events that actually change the answer**, in addition to letting TTL expire it naturally. If the rollup refresh (Tier 6) just landed new data for this bucket, you can proactively evict or overwrite the corresponding cache entries rather than waiting for a stale TTL to lapse — this is what lets you set a longer TTL as a safety net while still being fresh in the common case.
7. **Instrument hit rate and stampede incidents.** A report cache with a 40% hit rate on a popular dashboard is a sign your key is too specific (check for accidental per-user or per-session components) or your TTL is too short. Near-zero misses turning into a burst is the stampede signal — watch for it.

## Produce the artifact

Sketch your own report cache key scheme and TTL table for one dashboard you actually know. Fill in this table (or your own version of it) as the artifact for this lesson:

| Report | Cache key components | Time bucket width | TTL | Stampede defense | Invalidated by |
|---|---|---|---|---|---|
| Revenue by region | report id, version, region filter, date range, bucket | 5 min | 10 min (soft), 30 min (hard) | single-flight lock | rollup refresh job completion |
| Live ops incident count | report id, version, service filter, bucket | 30 sec | 60 sec | none (cheap query) | — |
| Monthly finance close | report id, version, month, entity | 1 day | 24 hr | early refresh (probabilistic) | manual close event |

Writing this out for real reports in your system, not hypothetical ones, is the actual exercise — it forces you to name the freshness requirement out loud instead of leaving it as an unstated assumption baked into whatever TTL someone typed in six months ago.

## Pitfalls

- **Caching per-user when the report is actually shared.** If your cache key accidentally includes a session ID, user ID, or auth token where it doesn't belong, every viewer gets their own cache entry for an identical report — you've built infrastructure that looks like a cache but behaves like a per-request computation with extra steps.
- **No version tag on the key.** You ship a bug fix to the revenue calculation, deploy, and for the next TTL window everyone sees the old, wrong number because the cache didn't know the logic changed underneath it. A version component in the key makes deploys automatically invalidate stale semantics.
- **Treating TTL as a global constant.** "All reports cache for 5 minutes" is a decision nobody made on purpose; it's what happens when you copy-paste the first cache call you wrote. Different reports have different staleness tolerance — encode that explicitly.
- **No stampede protection on an expensive, popular report.** This is the failure that recreates the exact problem caching was meant to solve: the moment the cache expires, every concurrent viewer independently re-runs the expensive query, and you get a load spike synchronized to your TTL instead of spread out.
- **Confusing cache invalidation with rollup refresh.** These are two different systems that need to talk to each other. If your rollup refreshes every 15 minutes but your cache TTL is 5 minutes, you're serving the same rollup snapshot three times over with unnecessary recomputation of the *assembly* step (joins, formatting, aggregation across rollup rows) even though the underlying data hasn't moved. Align them, or explicitly invalidate the cache when the rollup lands new data.
- **Caching errors or partial results.** If the report query times out or throws, don't cache the failure (or worse, a partial/empty result) with the same TTL as a success — a transient blip can otherwise get "cached" as the answer for the next several minutes, which is worse than no cache at all.
- **Forgetting that a cache is not a source of truth.** If the cache layer is flushed, restarted, or evicts under memory pressure, the system must still work — just slower, as every request falls through to the rollup/database. If your reports break outright when the cache is empty, you've built a dependency, not an optimization.

## Terms used

- **Cache key** — the identifier used to store and look up a cached value; for report caching, a composite of report type, parameters, and time bucket.
- **TTL (time-to-live)** — the duration a cached entry is considered valid before it expires and must be recomputed.
- **Cache stampede (dogpiling, thundering herd)** — many concurrent requests independently recomputing the same expensive result at the moment a shared cache entry expires.
- **Single-flight / locking** — ensuring only one in-flight computation exists per cache key at a time; concurrent requesters wait for that one computation instead of duplicating it.
- **Stale-while-revalidate** — serving an expired cached value immediately while refreshing it in the background, so requesters rarely wait on the expensive recomputation.
- **Soft expiry vs. hard expiry** — a soft expiry marks an entry as eligible for probabilistic background refresh while still servable; a hard expiry is the point past which the entry must not be served at all.
- **Time bucket** — rounding a timestamp down to a fixed interval (e.g., nearest 5 minutes) so that many requests within that interval share one cache key instead of each minting a unique one.
- **Cache invalidation** — proactively removing or overwriting a cache entry in response to an event (e.g., a rollup refresh), rather than waiting for TTL expiry.

## Going deeper

- Compare this lesson's cache-key discipline to HTTP caching (`Cache-Control`, `ETag`, conditional `GET`) — the same freshness-vs-cost tradeoff shows up at the HTTP layer, and CDNs implement a version of stale-while-revalidate natively.
- Look at how your cache layer (Redis, Memcached, or an in-process LRU) exposes locking primitives — Redis's `SET NX` with an expiry is a common building block for single-flight locks around cache misses.
- Once you have both rollups (Tier 5-6) and caching (this lesson) running, read Tier 9's "when to adopt a warehouse" — one of the signals that this homegrown stack has run out of road is when you find yourself building ever more elaborate cache-invalidation choreography to keep multiple overlapping rollups and caches consistent with each other.
- Cross-link: data-engineering-warehousing's materialization and caching lessons cover the same TTL/staleness tradeoffs at warehouse scale (e.g., BI-tool query result caching), which is where this pattern lands once a warehouse exists.

## Check yourself

1. Why does a time-bucketed cache key ("bucket=09:00") work better than keying on the raw request timestamp?
2. A dashboard has a rollup table refreshed every 15 minutes and a report cache with a 5-minute TTL. What's actually being saved by the cache in the 10 minutes between rollup refreshes, if the rollup hasn't changed?
3. Describe two different ways to prevent a cache stampede, and name one tradeoff each introduces.
4. Why is caching a query error with the same TTL as a successful result dangerous?
5. What's the practical difference between a rollup table and a report cache — write it in one sentence each.

<details>
<summary>Answers</summary>

1. Because it collapses every request that falls within the same interval onto one cache key, so many concurrent (or near-concurrent) requesters share a single cached computation. A raw timestamp gives nearly every request a unique key, so almost nothing ever hits the cache — you'd be computing the report fresh for every single request, defeating the purpose.
2. The cache is saving the cost of *assembling* the report from the rollup — joins, formatting, aggregating across rollup rows, any post-processing — even though the underlying rollup data itself hasn't changed. You're not re-running that assembly work for every viewer in that 5-minute window, just once.
3. (a) Single-flight locking: the first miss acquires a lock and computes; others wait for that result. Tradeoff: waiters incur latency, and a crashed lock holder can wedge everyone without a timeout. (b) Stale-while-revalidate: serve the expired value immediately while refreshing in the background. Tradeoff: some requesters get a slightly stale answer past the nominal TTL in exchange for never blocking.
4. Because a transient failure (timeout, temporary outage) gets "cached" as if it were a valid, permanent answer, and every viewer for the rest of the TTL window sees the failure (or a bogus partial result) instead of the system naturally recovering on the next successful computation. It converts a brief blip into a sustained outage of correct data.
5. A rollup table is a standing, continuously-maintained summary of the data itself, kept fresh on a schedule regardless of demand. A report cache is a temporary, on-demand snapshot of an assembled, ready-to-display answer, kept only because someone recently asked and allowed to go stale between requests.

</details>

## TL;DR

- Cache the *assembled* report result, not individual rows — keyed by report type, all filter parameters (canonical order), a version tag, and a time bucket (never a raw timestamp).
- TTL is a per-report freshness promise set by staleness tolerance, not a uniform performance knob.
- Cache stampedes happen when a popular, expensive report's TTL expires and every concurrent viewer independently recomputes it at once — defend with single-flight locking, probabilistic early refresh, or stale-while-revalidate.
- A rollup keeps data fresh continuously regardless of demand; a cache stores an assembled answer only on demand and lets it go stale — most busy reports want both, working together.
- Never cache errors or partial results with the same TTL as a success.
- Explicitly invalidate on rollup-refresh events where possible, so TTL is a safety net rather than the only freshness mechanism.
- If the cache layer disappears (restart, eviction, flush), the system should degrade to slower-but-correct, not break.
- When cache-and-rollup choreography gets elaborate just to stay consistent with itself, that's an early signal you're approaching the ceiling this lesson's toolkit was built for (see Tier 9).
