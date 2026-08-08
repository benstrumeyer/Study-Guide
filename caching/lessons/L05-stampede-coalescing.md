# L05 — Cache Stampede & Request Coalescing

> **When a hot key expires, every in-flight request races to repopulate it — hammering the origin N times. Coalescing collapses that herd into one call, and that makes it an availability feature, not just a performance trick.**

**Tier:** Intermediate  ·  **Lesson handle:** A concurrency test that fires many simultaneous requests at a freshly-expired key against a counting origin — demonstrating the stampede (origin called N times) then the coalesced version (origin called once), with a note on which complementary mitigation fits the key's hotness profile.

---

## Intuition

Picture the best espresso bar in town. The machine has a quirk: after every shot it needs ten seconds to reheat before it can pull the next one. During the morning rush a hundred customers are in line. The barista steps away for a moment, the machine cools down, and every customer simultaneously reaches for the portafilter themselves. A hundred people grab for the same handle, they block each other, the grinder jams, the machine tips over, and nobody gets coffee.

That is a cache stampede.

Now run the same scenario with a smarter queue. The moment the first customer notices the machine needs reheating, they take the handle and start the warm-up cycle. Every other customer who arrives during those ten seconds simply waits in line. When the shot is ready, the barista pours it into a hundred cups simultaneously. The machine ran exactly once. Everyone gets coffee. The machine is still standing.

That is request coalescing.

The analogy is almost embarrassingly literal. The espresso machine is your origin — a database query, an external API call, an expensive computation. The warm-up period is the TTL window during which the cache entry was valid. The moment the machine cools is the moment the TTL expires. The hundred customers are concurrent HTTP requests hitting your service at exactly the wrong instant. Grabbing the portafilter is each request independently attempting to repopulate the cache. The smarter queue — one request does the work, the rest await the result — is single-flight coalescing.

What makes this analogy load-bearing rather than decorative is the **asymmetry of the moment**. When a key is cold and traffic is low, each request simply misses, hits the origin, and repopulates — no drama. The problem only surfaces when a key is hot (many requests per second) and its TTL expires. That is precisely the worst possible time to hammer the origin: it is already under load from traffic it cannot now shed onto a cache.

There is a second asymmetry worth naming. The more valuable a cached item is — the more you need the cache to protect you — the more requests are racing to repopulate it when it expires. The hottest keys are the ones most likely to stampede. Caching's greatest protection collapses exactly where it is needed most.

---

## What's actually happening

### The mechanics of a stampede

Suppose your cache holds the homepage featured-products list under the key `featured:products:homepage`. A hundred requests arrive per second. The key has a TTL of sixty seconds. Sixty seconds pass and the key expires. In the next few milliseconds — before any single request has had time to query the origin and write the result back — forty requests arrive simultaneously.

Every one of those forty requests:

1. Calls `GET featured:products:homepage` on the cache.
2. Receives a miss (the key is gone).
3. Independently concludes it must repopulate.
4. Fires a query against the origin database.

The origin, which was already handling its steady-state load, now receives forty copies of the same expensive query in the same instant. If that query takes 200 ms to execute, those forty copies pile up simultaneously. The database thread pool saturates. Latency climbs. Other queries — for different features of your application — start timing out. Your service degrades broadly, not just for the homepage. If your origin is already near capacity, this event does not slow you down — it takes you down.

The stampede is a **feedback loop**: as origin latency grows, more requests arrive before repopulation completes, increasing the number of concurrent origin calls, which increases latency further. It can turn a brief TTL expiry into a multi-minute outage.

### Why "thundering herd" is the same thing

You may hear both "cache stampede" and "thundering herd" in the same conversation. They describe the same phenomenon from different perspectives. "Thundering herd" emphasizes the process-level view: many workers (threads, goroutines, server instances) simultaneously wake up and race to do the same work. "Cache stampede" emphasizes the cache-layer view: many requests simultaneously pass through a gap in the cache and hit the origin. In a distributed caching system behind a horizontally-scaled application tier they are identical — each application server independently issues the repopulation query because none of them know the others are doing the same thing.

The key structural observation is that **the cache and the application servers share no coordination mechanism by default**. Each server only knows what is in the cache (hit or miss). They have no visibility into whether another server is already performing a repopulation. This is the gap that coalescing fills.

### Request coalescing / single-flight: the shape of the fix

Coalescing adds a coordination layer inside the application tier. The pattern has a few names — single-flight, request deduplication, in-flight merging — but the logic is always the same:

1. A request misses the cache and needs to fetch from the origin.
2. Before issuing the origin call, the request checks a small in-memory registry: "Is anyone else already fetching this key?"
3. If **no**: the request registers itself as the owner of this in-flight fetch and proceeds.
4. If **yes**: the request subscribes to the in-flight fetch. It waits. It does not touch the origin.
5. When the owning fetch completes, it writes the result to cache and broadcasts it to all subscribers.
6. All subscribers return the result to their callers without ever touching the origin.

The origin is called exactly once per key per expiry event, regardless of how much concurrent traffic was hitting the key at expiration time.

```mermaid
sequenceDiagram
    participant R1 as Request 1
    participant R2 as Request 2
    participant Reg as In-flight Registry
    participant O as Origin

    R1->>Reg: check key, not in-flight, register as owner
    R1->>O: fetch value
    R2->>Reg: check key, in-flight, subscribe
    O-->>R1: value returned
    R1->>Reg: clear in-flight entry
    R1-->>R2: deliver value to subscriber
```

*Only the owning request touches the origin; every subscriber shares its result.*

### The registry is local to a process — distributed coalescing requires more

An important constraint: the in-flight registry described above lives in the memory of a single application process. On a server with four goroutines the coalescing is perfect — all four share the registry. On a fleet of fifty application servers each running independently, each server has its own registry. If the key expires and all fifty servers receive a request in the same millisecond, you still get fifty origin calls — one per server rather than one per request, which is a massive improvement (fifty instead of forty thousand), but not the theoretical minimum of one.

Reducing to truly one origin call requires distributed coordination: a distributed lock, a pub/sub mechanism where one server claims ownership and others subscribe, or a read-through proxy (such as a caching layer that itself handles coalescing). Whether you need distributed coalescing depends on your fleet size and origin cost. For most applications, per-process coalescing drops the origin call count by two to three orders of magnitude and is sufficient. For genuinely global hot keys on large fleets, the next tools are the complementary mitigations described below.

### Coalescing is an availability feature, not just performance

This point is worth dwelling on because it changes how you prioritize the work.

Performance features are about making a good experience faster. You add them when you have headroom. Availability features are about keeping the system running under stress. You add them before you need them, because you can't add them during an incident.

Uncoalesced stampedes under high traffic can take an origin down. A taken-down origin means all requests fail, not just the slow ones. Coalescing prevents that failure mode. It is therefore in the same category as circuit breakers, rate limiting, and bulkheads — it is a resilience primitive.

The practical implication: implement coalescing for any key that meets two conditions simultaneously:
- It is hot (many requests per second).
- Its origin fetch is expensive (slow query, external API with limited throughput, large computation).

If a key is lukewarm and the origin is fast, a stampede is annoying but recoverable. If a key is hot and the origin is fragile, a stampede is an outage waiting for its scheduled expiry.

### Complementary mitigations

Coalescing solves the problem after expiry. Several other techniques prevent the problem from arising, or reduce its severity when coalescing is impractical.

**Jittered TTLs — avoid synchronized expiry**

If you cache the same class of object with the same TTL, all those objects expire at the same time. If they were all inserted during a traffic spike (say, after a deploy that cleared the cache), they all expire sixty seconds later in a synchronized mass-expiry event. Instead of one key's stampede, you have a thousand keys' stampedes simultaneously.

The fix is to add random jitter to your TTLs. Instead of setting every product-page key to `TTL = 3600`, set it to `TTL = 3600 + random(-300, 300)`. The expiry times spread out across a ten-minute window. No mass synchronized expiry. The origin sees a smooth, manageable drip of repopulation queries rather than a spike.

Jitter is cheap to implement and should be your default for any class of keys with uniform TTLs. It does not eliminate individual key stampedes, but it prevents mass-expiry events that amplify them.

**Probabilistic early recomputation — refresh before empty**

Also called "PER" (probabilistic early recomputation) or "XFetch" in the literature, this technique recomputes a cache entry before it expires, using probability that increases as the TTL approaches zero. The intuition: as a key gets stale, randomly trigger background refreshes with increasing likelihood. By the time the key would actually expire, it has almost certainly already been refreshed.

The formula involves the remaining TTL and the time the last recomputation took (the "delta"). When the remaining TTL divided by some factor is less than a random draw, the current request triggers a background refresh and still serves the slightly-stale value. Other requests see the stale value and do not trigger a refresh. One request eventually triggers the refresh just before expiry. The cache never actually goes empty.

This is particularly elegant because it eliminates the expiry event entirely for keys with steady traffic. The tradeoff is brief additional staleness (serving a value that is slightly older than necessary while the background refresh runs). For most use cases this is acceptable — you were already accepting staleness by using a cache.

**Recompute lock / being-rebuilt marker**

A simpler variant of coalescing for environments where in-process single-flight is difficult: when a miss occurs, the first request immediately sets a short-lived lock key in the cache (e.g., `featured:products:homepage:lock` with a TTL of five seconds). Subsequent requests that see this lock key know that repopulation is in progress. They can either wait and retry, or serve a stale version of the key if one exists (the "serve-stale-on-miss" pattern).

This is not as clean as true single-flight — it has a race condition on the lock acquisition itself, and if the lock-holder crashes mid-recompute the lock eventually expires but there is a gap — but it is a useful fallback when your cache client does not support in-flight deduplication.

### Choosing your mitigation: a function of key hotness and origin cost

Think of these four tools — coalescing, jitter, early recomputation, recompute lock — as a kit, not alternatives. The choice of which to deploy for a given key depends on three variables:

| Variable | Low | High |
|---|---|---|
| Key hotness (requests/s hitting this key) | Jitter alone may suffice | Coalescing is important |
| Origin cost (query latency / fragility) | Stampede is recoverable | Stampede is an outage |
| Tolerance for brief staleness | Use early recomputation freely | Early recomputation must be tuned |

For a key that is extremely hot and whose origin is fragile, use all of them: jitter to prevent mass-expiry, coalescing to collapse per-key stampedes, and early recomputation to prevent the expiry event from occurring at all on keys with steady traffic. Recompute locks are a fallback for environments where proper single-flight is not available.

---

## The workflow (copy this)

This workflow takes you from "I don't know if I have a stampede problem" to "I have verified and fixed it."

**Step 1 — Identify your hot keys.**
Look at your cache metrics and find the keys with the highest request rates. These are the keys that will stampede. If you have no metrics, instrument your cache client to count per-key hits and misses for thirty minutes during peak traffic. Sort by miss rate * request rate — that product is your stampede risk score.

**Step 2 — Instrument your origin with a call counter.**
Before writing any coalescing code, instrument the origin function (the DB query or external API call) with a simple counter. This lets you observe the stampede directly and verify the fix. The counter should be accessible from your test.

**Step 3 — Write the concurrency test (no coalescing).**
Write a test that:
1. Primes the cache with the hot key.
2. Immediately expires or deletes the key.
3. Fires N goroutines/threads/async tasks simultaneously, each requesting the key.
4. Collects the origin call count.
5. Asserts the count equals N (stampede confirmed).

Run this test. Watch the origin counter. You should see N origin calls. This is your baseline.

**Step 4 — Wrap the fetch with single-flight.**
Modify your cache fetch function to use a single-flight or request-deduplication primitive. In Go this is `golang.org/x/sync/singleflight`. In Node.js it is a pattern where you store an in-progress Promise in a Map and return it to subsequent callers. In Python it is an asyncio.Lock or a future stored in a dict. The shape is always the same: check if the key is in-flight, if yes subscribe, if no register and fetch.

**Step 5 — Re-run the concurrency test (with coalescing).**
Run the same N-concurrent-request test. The origin counter should now read 1. The N requests should all return the correct value. Verify that the returned value is identical across all callers.

**Step 6 — Add jitter to the TTL write.**
Find the place in your code where you write the cache entry and set its TTL. Add random jitter of plus or minus ten to fifteen percent of the base TTL. Verify that under repeated test runs the expiry times are not synchronized.

**Step 7 — Decide if early recomputation is warranted.**
For your hottest keys with steady traffic, consider adding probabilistic early recomputation. The threshold: if the key's traffic is high enough that a single expiry event would still produce dozens of coalesced calls (because each server in your fleet coalesces independently), early recomputation prevents the event entirely.

**Step 8 — Document the mitigation choice per key class.**
Add a comment in the cache-layer code — or a section in your runbook — that records, for each key class: its hotness profile, its TTL and jitter range, whether coalescing is active, and whether early recomputation is in use. This matters when the next engineer changes the TTL without understanding why it was jittered.

---

## Produce the artifact

The artifact is a concurrency test demonstrating the stampede and the fix, plus a mitigation note. The pseudocode below is language-agnostic — translate it to your stack.

```
# ---------------------------------------------------------------
# Concurrency test: cache stampede vs. coalescing
# ---------------------------------------------------------------

ORIGIN_CALL_COUNT = 0

function origin_fetch(key):
    ORIGIN_CALL_COUNT += 1          # atomic increment
    sleep(50ms)                     # simulate origin latency
    return "value-for-" + key

function cache_get_naive(key):
    result = cache.get(key)
    if result is MISS:
        result = origin_fetch(key)
        cache.set(key, result, TTL=1s)
    return result

function cache_get_coalesced(key):
    result = cache.get(key)
    if result is MISS:
        result = single_flight.do(key, lambda: origin_fetch(key))
        cache.set(key, result, TTL=1s + jitter(-100ms, 100ms))
    return result

# ---------------------------------------------------------------
# TEST A: Stampede (naive)
# ---------------------------------------------------------------
cache.set("hot_key", "initial_value", TTL=1ms)
sleep(5ms)                          # let the key expire
ORIGIN_CALL_COUNT = 0

fire_concurrently(N=50, fn=lambda: cache_get_naive("hot_key"))

assert ORIGIN_CALL_COUNT == 50      # stampede confirmed
print("Naive: origin called", ORIGIN_CALL_COUNT, "times")

# ---------------------------------------------------------------
# TEST B: Coalesced (single-flight)
# ---------------------------------------------------------------
cache.set("hot_key", "initial_value", TTL=1ms)
sleep(5ms)                          # let the key expire
ORIGIN_CALL_COUNT = 0

fire_concurrently(N=50, fn=lambda: cache_get_coalesced("hot_key"))

assert ORIGIN_CALL_COUNT == 1       # coalesced: origin called once
print("Coalesced: origin called", ORIGIN_CALL_COUNT, "times")
# All 50 callers should have received the same value.

# ---------------------------------------------------------------
# Mitigation note (fill in for your key class)
# ---------------------------------------------------------------
#
# Key class: <e.g., "featured:products:homepage">
# Hotness: <requests/s at peak>
# Origin cost: <query latency, DB thread impact>
# TTL: <base TTL> ± <jitter range>
# Coalescing: in-process single-flight [YES / NO]
# Early recomputation: [YES / NO — if yes, describe threshold]
# Recompute lock fallback: [YES / NO — if yes, lock TTL]
# Notes: <any constraints, e.g., distributed fleet size>
```

The mitigation note at the bottom is as important as the test. It creates a decision record that survives the original engineer leaving the team.

---

## Pitfalls

**Pitfall 1: The per-key lock becomes a bottleneck itself**
The tell: you add a single-flight registry keyed on the cache key, but every request — hit or miss — acquires a lock to check the registry. Under high hit rates, lock contention on the registry becomes your new bottleneck. You've shifted the problem from origin overload to lock contention.

Fix: structure the registry so that hit-path requests (those that get a cache hit before ever checking the registry) never touch the registry at all. The check-and-register step should only happen after a confirmed cache miss. The lock only needs to protect the "am I the owner?" check, not the cache read itself.

---

**Pitfall 2: Coalescing across different keys by mistake**
The tell: you implement single-flight with a global lock rather than a per-key lock. Every miss serializes behind the same mutex. Requests for different keys block each other. Throughput collapses to one origin call at a time, system-wide.

Fix: the single-flight registry must be keyed by cache key (or by the logical unit of work). Each distinct key has its own in-flight slot. Different keys should not interfere with each other.

---

**Pitfall 3: Synchronized TTLs causing mass expiry**
The tell: you deploy with a clean cache (after a restart or a full flush). All keys are populated during the same traffic spike. All keys have the same TTL. Sixty seconds later, every key expires simultaneously. You observe a brief but severe origin spike at `T + TTL` seconds on every deploy.

Fix: add jitter to every TTL write. Even small jitter — ±10% — spreads expiry times across a window that the origin can handle. Make jitter the default in your cache-write utility function so it is automatic.

---

**Pitfall 4: Holding the in-flight result too long and serving stale**
The tell: your single-flight implementation caches the in-flight Promise/Future itself rather than the result. If the fetch is slow and more requests arrive while it is running, they correctly share the in-flight future. But if the fetch completes and the result is written to the cache, subsequent requests still read the in-flight future from the registry rather than the now-fresh cache entry. The registry is never cleared. Requests start serving increasingly stale data from the old in-flight result.

Fix: the single-flight registry entry must be cleared immediately after the fetch completes and the result is written to cache. Subsequent misses after the registry is cleared will either hit the newly populated cache entry or register a new in-flight fetch.

---

**Pitfall 5: The lock-holder crashes mid-recompute**
The tell: you are using a recompute lock (a short-lived marker key in the cache) rather than true single-flight. One request sets the lock and starts the origin fetch. It crashes (process OOM, timeout, pod restart). The lock key expires after its TTL. During the gap between crash and lock expiry, every new request sees the lock and waits or serves stale. After the lock expires, a new stampede occurs — but now potentially with a cold origin that was never repopulated.

Fix: keep the recompute lock TTL short (just longer than the expected origin fetch). Accept that if the lock holder crashes there will be a brief window of retries after the lock expires — that is acceptable. The bigger fix is to use true in-process single-flight where possible, since it survives lock-holder crashes naturally (the in-flight registry is process-local and cleared on crash/restart).

---

**Pitfall 6: Ignoring distributed fleet amplification**
The tell: you add single-flight coalescing and your origin call count drops dramatically in tests. You assume the problem is solved. In production with fifty application servers, each server still issues one origin call per expiry event — so the origin now receives fifty calls instead of one. For a fragile origin this is still dangerous.

Fix: either add distributed coalescing (a distributed lock or pub/sub ownership claim), move to probabilistic early recomputation to eliminate the expiry event on steady-traffic keys, or right-size the origin to handle one call per server in the fleet (which is often feasible once per-server coalescing is in place).

---

## Terms used

- **Cache stampede**: The event where many concurrent requests all experience a cache miss on the same key at the same time and independently attempt to repopulate it, flooding the origin with duplicate requests.

- **Thundering herd**: The same phenomenon described at the process/thread level — many workers simultaneously wake and race to perform the same work. In the context of distributed caching, synonymous with cache stampede.

- **Request coalescing**: A pattern where multiple concurrent requests for the same missing cache key are collapsed into a single origin call. The first requester does the work; the rest subscribe and receive the result when it arrives.

- **Single-flight**: An implementation of request coalescing. A registry tracks in-flight fetches by key. A new miss checks the registry; if an in-flight fetch exists for the key, the new request subscribes to it rather than issuing a new origin call.

- **Jitter**: Random variation added to TTL values. Prevents synchronized expiry of keys that were populated at the same time. Converts a mass-expiry spike into a smooth drip of individual expirations.

- **Probabilistic early recomputation**: A technique where a cached value is refreshed before it expires, with probability that increases as the TTL approaches zero. Eliminates expiry events entirely for keys with steady traffic.

- **Recompute lock**: A short-lived marker key written to the cache when a repopulation is in progress. Signals other requesters that work is underway, allowing them to wait or serve stale rather than issuing duplicate origin calls. Less robust than single-flight but simpler to implement.

- **Hot key**: A cache key that receives very high request volume. Hot keys have the highest stampede risk because many requests are waiting to miss at expiry time.

- **Origin**: The authoritative source of data — a database, an external API, or a computation — that the cache sits in front of. The resource the cache is protecting from direct load.

- **TTL (time-to-live)**: The duration for which a cache entry is considered valid. When a TTL expires, the entry is evicted and the next request will miss and repopulate.

- **Cache miss**: A cache lookup that finds no valid entry for the requested key. On a miss, the caller must fetch from the origin.

- **Staleness**: The condition of a cached value that is older than the TTL would allow, or that no longer matches the current state of the origin. In the context of early recomputation, accepting brief staleness is the tradeoff for avoiding expiry events.

---

## Going deeper

**Read:**
- The concept of "XFetch" / probabilistic early recomputation is described in the academic literature on cache stampede prevention — search for "optimal probabilistic cache stampede prevention" for the formal treatment. The intuition is simple even if the derivation involves calculus.
- The Go `singleflight` package documentation is a concise and correct reference implementation of the single-flight pattern.

**Practice:**
- Take any application with a Redis cache and add a call counter to the most expensive origin fetch. Run a load test that expires the key under concurrent traffic. Observe the counter. Then wrap the fetch in single-flight and repeat. The before/after counter is the artifact.
- Audit your existing TTL writes. Find every place that sets a fixed TTL for a high-traffic key and add jitter. This takes thirty minutes and prevents the most common form of the problem.

**Bridge to Rung 6 — The multi-tier cache chain:**
Rung 5 treated the cache as a single layer between your application and your origin. But caches rarely stand alone. In production, a request typically passes through a browser cache, then a CDN edge node, then an application-tier cache (Redis or in-process), before reaching the database. Each layer has its own TTL, its own eviction policy, and its own exposure to stampedes.

Rung 6 maps this full chain and teaches you how to push the hit as far forward as correctness allows — because a hit at the CDN edge costs a fraction of a hit at Redis, and a hit at Redis costs a fraction of a hit at the database. The coalescing and jitter techniques from this lesson apply at every tier. But the multi-tier world introduces a new class of problem: secrets and per-user data must never be shared across users by a shared cache layer. Understanding when to declare a response `private` versus `public` — and what happens when you get that wrong — is the next rung on the ladder.
