# L06 — Bulkheads: Containing the Blast Radius

## Intuition

The word "bulkhead" is not a metaphor borrowed for engineering — it's a metaphor engineering borrowed back. A ship's hull is divided into watertight compartments by literal bulkheads, so that a hole below the waterline in compartment three floods compartment three and stops there. The rest of the ship keeps its buoyancy. The design assumption isn't "the hull will never be breached" — L01 already killed that assumption — it's "when it is breached, the damage has a wall around it."

The RMS Titanic is the case study everyone half-remembers, and the half people forget is the important half. Titanic *had* bulkheads — sixteen watertight compartments, and she was designed to float with any two, or even four adjacent, fully flooded. What she didn't have was bulkheads that went high enough. They stopped several decks below the top of the hull, so once enough compartments flooded that the bow sank low enough, water simply poured over the top of one bulkhead into the next compartment, like water overflowing one ice cube tray into the next. The compartments were isolated from side-to-side flooding but not from top-down overflow. One failure, given enough time and pressure, propagated through every "isolated" compartment anyway.

That is exactly the failure mode this lesson is about, just replace water with load. A service can have what looks like resource isolation — separate connection pools, separate thread pools, separate queues, all neatly named per dependency — and still go down as a unit because the isolation didn't go "high enough": the pools are separate on paper but a slow dependency's calls queue up, spill over a shared timeout budget, saturate a shared upstream connection limit, or exhaust the same underlying CPU/memory the "isolated" partitions were secretly sharing all along. A bulkhead that doesn't actually stop the overflow isn't a bulkhead — it's a compartment with a label on it.

The goal of this lesson is the same goal the Titanic's designers had and only half achieved: draw partition walls around every shared resource pool so that one dependency's failure can drain *its own* pool empty and nothing else's. Not "reduce the chance of failure" — L01 through L05 already cover detection, timeouts, retries, and circuit breaking for that. This lesson is specifically about the blast radius *once something is already failing*: who else gets pulled down with it, and why.

## What's actually happening

Start with the mechanism that makes bulkheads necessary in the first place: **shared fate**. Any time two or more callers — usually calls to different downstream dependencies — draw from the same finite resource pool (a thread pool, a database connection pool, an HTTP client's connection pool per process, a queue consumer's concurrency limit), they are coupled to each other's failure whether anyone designed it that way or not. If dependency A is healthy and fast, and dependency B starts hanging — not failing outright, just hanging, which is the worst case because nothing frees the resource until a timeout fires — then every call to B sits in the shared pool holding a slot. Enough hung calls to B and the pool has no slots left for A, even though A never did anything wrong. From the outside, the service now looks entirely down. This is the shape of the single most common self-inflicted outage in service-oriented systems, and it has a name in the Netflix engineering literature that's worth knowing: a slow, non-critical dependency (their famous example was a video-encoding metadata call) exhausted a thread pool shared with the request path for the whole API gateway, and a call nobody even needed synchronously took the entire homepage down.

**Bulkhead** (the pattern, not just the ship metaphor) is the fix: give every dependency — or every class of dependency with similar risk/criticality — its own resource pool, sized for what it needs, so that pool's exhaustion is a local event. If B hangs, B's pool fills up and new calls to B start getting rejected immediately (fail-fast, per L01's taxonomy) instead of queueing. A's pool is untouched. A keeps serving.

There are two mechanically different ways to implement this, and picking the wrong one for the wrong situation is a common mistake:

**Thread-pool isolation.** Each dependency gets its own dedicated thread pool (or, in async runtimes, its own bounded executor/worker pool). Calls to that dependency execute on threads that can only ever be consumed by that dependency. This gives you a hard ceiling on concurrency *and* true isolation even if the call blocks the thread completely (e.g., a blocking JDBC driver call) — no other partition's requests can ever be scheduled onto a saturated thread. The cost is real: context-switch overhead, and you're now managing N thread pools instead of one, each of which needs its own sizing decision.

**Semaphore isolation.** Instead of a separate thread pool, a counting semaphore caps how many concurrent calls to a given dependency are allowed to be in flight *on the caller's existing threads*. When the semaphore is exhausted, the next call is rejected immediately rather than queued. This is much cheaper — no extra threads, no context-switch tax — but it only protects against concurrency exhaustion, not against a genuinely blocking call tying up a shared thread for its full duration. If your call path is fully async/non-blocking (calls yield the thread while waiting), semaphore isolation is usually enough and is the better default. If calls are synchronous/blocking, thread-pool isolation is the only version that actually contains the blast radius, because a blocked thread is a blocked thread regardless of what semaphore permit it's holding.

It's worth being explicit about how this relates to the mechanism from the previous lesson, because they're often confused: a **circuit breaker** (L05) decides *whether to call a dependency at all*, based on its recent failure rate over time — it's a policy about the dependency's health. A bulkhead decides *how many concurrent calls to that dependency are allowed to exist right now*, regardless of whether the breaker thinks the dependency is healthy. They are complementary, not redundant, and the strongest configuration scopes a circuit breaker to each bulkhead partition individually: the breaker for the payment-service partition trips independently of the breaker for the inventory-service partition, because they're different partitions with different failure behavior. A bulkhead without a breaker behind it just means every partition slot gets consumed by a call that's doomed to time out anyway — contained, but still wasteful and still slow for the caller. A breaker without a bulkhead means one dependency's failure can still exhaust a resource pool shared with others before the breaker has accumulated enough failures to trip.

The last piece worth naming precisely: **blast radius** isn't only a thread-pool-and-HTTP-client concept. Shared fate shows up at every layer a system has finite shared resources — a database connection pool shared by both the checkout write path and a reporting query; a single Redis instance backing both a hot cache path and a low-priority feature-flag lookup; a Kubernetes node's CPU/memory shared by pods with wildly different resource profiles co-scheduled together; even a message-queue consumer group's concurrency limit shared across message types with different processing costs. "Bulkheads" as a pattern generalizes to all of these — the instinct is the same: find every shared pool, ask who draws from it, and ask what happens to the innocent drawers when one dependency misbehaves.

## The workflow

**Step 1 — Inventory every shared resource pool.** List every finite pool in the service: the web/app-server thread pool, the outbound HTTP client's connection pool (often one per host, sometimes one global pool for the whole client library), the database connection pool(s), any thread-pool executors used for async/background calls, queue-consumer concurrency limits, even the container's CPU/memory limits if multiple workloads are co-scheduled on the same node. Don't skip the boring ones — the shared HTTP client library's default connection pool is the single most common accidental shared-fate source, because it's invisible unless someone goes looking.

**Step 2 — Map every dependency to the pool(s) it draws from.** For each pool from Step 1, list every distinct downstream dependency or call type that uses it. This is usually where the problem becomes visible on paper for the first time — teams are often surprised to see four or five dependencies with completely different latency and criticality profiles all drawing from one shared HTTP client pool.

**Step 3 — Flag the shared-fate risk on each pool.** For each pool with more than one dependency, ask: if the slowest/least reliable dependency in this pool hung indefinitely, would the others in the same pool be starved? If yes, and if any of the others are on a critical path, that pool is a shared-fate risk worth fixing now, not eventually.

**Step 4 — Choose the isolation mechanism per partition.** Blocking/synchronous calls → thread-pool isolation. Non-blocking/async calls → semaphore isolation is usually sufficient and cheaper. For database access, isolation usually means separate connection pools (or separate PgBouncer pools / read replicas) rather than threads.

**Step 5 — Size each partition using the traffic it actually needs to carry, not a round number.** Little's Law gives a defensible starting point: the number of concurrent calls in flight, on average, equals the arrival rate times the average time each call spends in the system (`L = λ × W`). Use your p99 latency (not average — you're sizing for the pool to survive its slow tail, not its typical case) and the peak request rate for that specific dependency, then add a safety margin for burstiness. This ties directly back to L02: the "time in system" you plug in should be the timeout budget you already allocated to that hop, because a pool sized around a timeout that's actually enforced won't be an under-estimate the moment that dependency gets slow.

**Step 6 — Pair every partition with its own circuit breaker and its own timeout.** Sizing a pool controls concurrency; it doesn't stop a doomed call from occupying a slot until its timeout fires. A breaker scoped to the same partition stops new calls from even being attempted once the dependency is confirmed sick, which is what actually keeps the partition's slots free for calls likely to succeed.

**Step 7 — Verify by injecting a hang into one partition, not just by reading the config.** Deliberately make one dependency hang (a local proxy that never responds, a chaos-testing tool, a feature-flagged artificial delay) and confirm, live, that calls to every *other* partition keep succeeding with normal latency while the hung partition saturates and starts rejecting. If any other partition's latency or error rate moves during that test, the isolation isn't real yet — go find where it leaks.

## Produce the artifact

Below: a resource-pool isolation map and redesign for `checkout-api`, a service that calls four downstream dependencies to complete a checkout. At peak, `checkout-api` handles 100 requests/second.

**Current state — one shared pool, four dependencies.**

| Dependency | Called on every checkout? | p99 latency | Known failure behavior | Draws from |
|---|---|---|---|---|
| `payment-service` | Yes (required) | 250ms | Occasionally hangs 20-30s during processor incidents (doesn't fail fast — just stops responding) | Shared HTTP client thread pool, size 50 |
| `inventory-service` | Yes (required) | 40ms | Rarely fails; fails fast when it does (connection refused) | Same shared pool, size 50 |
| `shipping-rates-service` | Yes (required) | 150ms | Occasionally slow (2-3s) under its own load spikes | Same shared pool, size 50 |
| `recommendations-service` | Yes, but optional (checkout succeeds without it) | 800ms | Frequently slow; known flaky dependency, lowest priority of the four | Same shared pool, size 50 |

The shared-fate risk here is concrete and has already happened in production incidents at services shaped like this: when `payment-service` hangs during a processor-side incident, its calls sit in the shared pool for the full 30 seconds before timing out. At 100 req/s with `payment-service` called on every checkout, the shared pool of 50 threads saturates with hung payment calls in under a second. `inventory-service` and `shipping-rates-service` — both fast, both healthy, both required — start getting rejected too, because there are no free threads left in the *shared* pool to run them on. Checkout goes down entirely, caused by a dependency (payment) that was struggling, but the blast radius includes two dependencies (inventory, shipping) that never had a problem. The optional `recommendations-service`, meanwhile, has been silently eating pool capacity on every request even though checkout doesn't need it to succeed at all — it has exactly the same blast radius as `payment-service` despite being the least important call in the list.

**Redesigned isolation plan — one bulkhead per dependency, sized with Little's Law.**

Using `L = λ × W` with each dependency's own timeout budget as `W` and its own call rate as `λ`, plus roughly 1.5x headroom for burstiness:

| Dependency | λ (req/s) | Timeout budget (W) | L = λ×W | Sized pool | Isolation mechanism | On exhaustion |
|---|---|---|---|---|---|---|
| `payment-service` | 100 | 3s (hard timeout, down from unbounded) | 300 | Capped at 40 (breaker trips well before this fills) | Thread-pool isolation (blocking client) | Reject new calls; breaker opens after 5 failures/10s |
| `inventory-service` | 100 | 0.5s | 50 | 15 | Thread-pool isolation | Reject; breaker opens after 5 failures/10s |
| `shipping-rates-service` | 100 | 1s | 100 | 20 | Thread-pool isolation | Reject; breaker opens after 5 failures/10s |
| `recommendations-service` | 100 | 1s | 100 | 10 (deliberately undersized) | Semaphore isolation, **zero queue depth** | Skip recommendations immediately, fail-open — checkout proceeds without them |

Note the total isolated capacity (40+15+20+10 = 85) is actually *more* threads than the single shared pool of 50 it replaces. This is the honest tradeoff of bulkheads worth saying out loud: a shared pool can multiplex idle slack from a quiet dependency into a busy one's spike; isolated pools can't borrow from each other by design — that's the whole point — so isolation usually costs you some amount of total provisioned capacity in exchange for containment. That cost is worth paying for `payment-service`, `inventory-service`, and `shipping-rates-service`. It's why `recommendations-service` gets a *small*, non-queueing pool instead of a generously sized one: it's isolated not to keep it running under load, but specifically so it can be allowed to fail immediately and cheaply without taking anything else with it.

**Configuration (Resilience4j, a common JVM implementation of this pattern — the same shape applies to any bulkhead library):**

```yaml
resilience4j.thread-pool-bulkhead:
  instances:
    payment-service:
      core-thread-pool-size: 20
      max-thread-pool-size: 40
      queue-capacity: 5          # small queue only, not unbounded
      keep-alive-duration: 20ms
    inventory-service:
      core-thread-pool-size: 8
      max-thread-pool-size: 15
      queue-capacity: 5
    shipping-rates-service:
      core-thread-pool-size: 10
      max-thread-pool-size: 20
      queue-capacity: 5

resilience4j.bulkhead:            # semaphore-style bulkhead for the async/optional call
  instances:
    recommendations-service:
      max-concurrent-calls: 10
      max-wait-duration: 0ms      # do not queue — reject immediately if the 10 are full

resilience4j.circuitbreaker:      # one breaker per bulkhead partition, per L05
  instances:
    payment-service:
      sliding-window-size: 20
      failure-rate-threshold: 25
      wait-duration-in-open-state: 15s
    inventory-service:
      sliding-window-size: 20
      failure-rate-threshold: 50
      wait-duration-in-open-state: 5s
    shipping-rates-service:
      sliding-window-size: 20
      failure-rate-threshold: 50
      wait-duration-in-open-state: 5s
    recommendations-service:
      sliding-window-size: 20
      failure-rate-threshold: 50
      wait-duration-in-open-state: 10s
```

If the stack isn't on the JVM, the equivalent for a fully async runtime is simpler and usually just semaphore isolation everywhere — for example, in Node.js, wrapping each downstream client with its own `p-limit(N)` concurrency gate instead of sharing one global `http.Agent` connection pool across all four dependencies; in Python's `asyncio`, one `asyncio.Semaphore(N)` per dependency instead of one shared client session's connector limit. The mechanism differs by runtime; the partitioning decision — one bounded concurrency gate per dependency, sized from that dependency's own load and timeout — is the same regardless of language.

**The written blast-radius statement (the artifact's second half — the part that actually gets read during an incident).**

> Before this change, `recommendations-service` — an optional, non-critical feature — had the same blast radius as `payment-service`, `inventory-service`, and `shipping-rates-service` combined: because all four shared one thread pool, a hang in the least important dependency could take down checkout entirely, exactly the same way a hang in the most important one could. That was the worst shared-fate risk in this service.
>
> After this change: if `recommendations-service` hangs or errors, its own 10-slot semaphore fills, new calls to it are rejected immediately with zero queueing, and checkout proceeds without recommendations shown. No other partition is affected — `payment-service`, `inventory-service`, and `shipping-rates-service` each have dedicated thread pools and independent circuit breakers, so a hang in any one of them can degrade only that one dependency's calls, not the other three, and cannot exhaust `recommendations-service`'s pool either. The most a single dependency's total failure can now do is fail *that dependency's own calls* — checkout as a whole degrades gracefully (missing shipping rates or inventory confirmation triggers its own documented fallback, per L08) instead of going down as a unit.

## Pitfalls

| Failure mode | What it looks like | Why it happens |
|---|---|---|
| **The Monolithic Thread Pool** | One shared thread/connection pool serves every downstream call in the service; a slow or hanging call to any single dependency — often a minor, non-critical one — exhausts it and takes the entire service down | The default configuration of most HTTP clients and app-server frameworks is one shared pool, and nobody revisits it until a genuinely minor dependency causes a major outage |
| **Sized From Vibes, Not Little's Law** | Pool sizes are round numbers someone picked once ("let's say 20") with no relationship to actual request rate or latency | Sizing math feels like overkill until the first time a pool is either chronically starved (too small, throttling healthy traffic) or so oversized it never signals trouble until total exhaustion |
| **Isolating Threads but Not Connections** | Each dependency gets its own thread pool, but all four thread pools share one underlying database connection pool or one shared `http.Agent`, so the "isolation" evaporates at the next layer down | The team stopped mapping shared resources after the first, most visible pool (usually threads) and didn't repeat Step 1 for connection-level pools underneath |
| **Unbounded Queueing on a Low-Priority Partition** | The optional/non-critical dependency's bulkhead has a large or unbounded queue "so we don't drop requests," so calls back up and hold callers for the full queue wait instead of failing fast | Queueing feels safer than rejecting, but for anything non-critical it just delays the failure instead of preventing the pileup — the isolation exists on paper but the caller still blocks |
| **No Circuit Breaker Behind the Bulkhead** | The pool is correctly sized and isolated, but with no breaker, every slot keeps getting filled by calls that are individually doomed to time out, one after another, forever, as long as the dependency stays sick | Bulkheads and breakers are treated as alternatives instead of a pair; the bulkhead contains the blast radius but doesn't stop the partition from being perpetually saturated with slow failures |
| **One Bulkhead Per Service Instead of Per Call** | A single `payment-service` partition covers three sub-calls (authorize, capture, refund) with very different latency profiles; a slow refund flow starves fast authorize calls inside the same partition | The partition boundary was drawn at service granularity instead of call-pattern granularity, recreating shared fate one level down from where it was "fixed" |
| **Shared Fate One Layer Below the Abstraction** | Every partition looks isolated in application code, but all partitions run on pods co-scheduled on the same Kubernetes node, or all hit the same single downstream Redis instance, so overload still cascades below the layer the team is watching | Bulkheading was applied only at the layer the team could see easily (thread pools in their own code) without tracing shared infrastructure further down the stack |
| **Static Sizing That Never Gets Revisited** | Pool sizes set correctly at launch become the bottleneck eighteen months later after traffic tripled, and nobody notices until rejection rates climb | No owner or trigger exists for revisiting pool sizing as traffic changes — it was a one-time exercise, not a monitored, periodically-revisited number |
| **Isolating Everything Equally** | Every dependency, including trivial low-volume internal calls, gets its own dedicated thread pool, breaker, and dashboard, burning engineering time that never gets spent hardening the one partition that actually carries risk | No risk-based judgment was applied to Step 3 — isolation effort was spread evenly instead of concentrated on the shared-fate risks that would actually hurt if they fired |

## Terms used

- **bulkhead** — Giving each dependency (or class of dependency) its own resource pool — thread pool, connection pool, or concurrency semaphore — so one dependency's exhaustion of its pool can't consume the capacity another dependency needs.
- **shared fate** — The coupling that exists whenever two or more unrelated callers draw from the same finite resource pool: a failure or slowdown in one can degrade or starve the others even though they have nothing to do with each other.
- **resource pool isolation** — The general practice this lesson teaches: partitioning shared pools (threads, connections, queue concurrency, and the infrastructure underneath them) along dependency or risk boundaries, implemented via either thread-pool isolation (separate dedicated threads, required for blocking calls) or semaphore isolation (a concurrency cap on shared threads, cheaper and sufficient for non-blocking calls).
- **blast radius** — How much of the system is affected when one dependency, pool, or mechanism fails; the entire point of bulkheading is shrinking this from "the whole service" to "just this one partition."
- **Little's Law (`L = λ × W`)** — The formula used in Step 5 to size a pool from real numbers instead of guesswork: the concurrency a pool needs to carry (`L`) equals the call rate (`λ`) times the time each call spends in the system (`W`) — using the p99 timeout budget for `W`, not the average, so the pool survives the dependency's slow tail, not just its typical case.
- **circuit breaker** (from L05) — The complementary mechanism scoped to each bulkhead partition: where the bulkhead caps *how many* concurrent calls to a dependency are allowed, the breaker decides *whether to attempt a call at all* based on that dependency's recent failure rate, keeping doomed calls from filling the partition's slots in the first place.
- **fail-open** (previewed here, developed in L08) — The deliberate choice, used above for `recommendations-service`, to let checkout proceed without a non-critical dependency rather than block on it — the bulkhead's exhaustion behavior (reject immediately, zero queue) is what makes that fail-open choice actually cheap to exercise.

## Going deeper

- **Sibling lessons**: [L02 — Timeouts and Deadline Propagation](./L02-timeouts-deadline-propagation.md) for where the `W` in this lesson's Little's Law sizing comes from — a pool sized without a real timeout budget behind it is sized on a guess. [L05 — Circuit Breakers](./L05-circuit-breakers-fail-fast.md) for the mechanism that should sit behind every bulkhead partition in this lesson so slots aren't perpetually filled by doomed calls. [L07 — Backpressure and Load Shedding](./L07-backpressure-load-shedding.md) for the same "protect yourself, not just react to a dependency" instinct applied to your *own* service's incoming load rather than outgoing calls to dependencies. [L08 — Fail Safe vs Fail Open](./L08-fail-safe-vs-fail-open.md) for turning the `recommendations-service` exhaustion behavior in this lesson's artifact into a deliberate, written policy rather than an implicit choice. [L10 — The Architect](./L10-architect-resilience-standard.md) for making bulkhead sizing and partitioning a paved-road default instead of a per-team judgment call, and for the "isolating everything equally" pitfall's fix at organizational scale.
- **Corpus guides**: `../concurrency/_index.md` for the thread-pool and semaphore mechanics underneath both isolation strategies in this lesson. `../backend-architecture-patterns/_index.md` and `../microservices/_index.md` for how service boundaries multiply the number of shared-pool decisions an architecture accumulates as it grows. `../backend-performance/_index.md` for capacity planning and Little's Law applied more broadly than just pool sizing. `../distributed-systems/_index.md` for cascading failure as a systemic property, of which shared-fate resource exhaustion is one specific mechanism. `../system-design/_index.md` for reasoning about resource isolation at the whole-architecture level, including the infrastructure-layer shared fate (nodes, downstream caches) called out in the pitfalls table above.
