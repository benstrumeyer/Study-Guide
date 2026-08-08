# L07 — Backpressure: Proving the System Bends Instead of Breaks

## Intuition

L05 found the knee: the load level where one resource runs out and latency stops being flat. This lesson picks up exactly there and asks a different question. Not "where does it break" but "what does it actually DO once it's past breaking." A highway on-ramp meter doesn't stop cars from wanting to merge — it doses them onto the highway so the highway itself never locks up. A club with a line and a bouncer doesn't try to fit everyone inside — it makes people wait outside, which is a worse experience for them but keeps the people already inside safe and the room usable. A dam has a spillway for exactly the water it can't hold, precisely so the whole structure doesn't fail. Backpressure is the engineering discipline of building the on-ramp meter, the bouncer, and the spillway into a software system — and this lesson is about proving, under test, that yours actually work, instead of assuming they do because you wrote a `try/catch` somewhere near the load-bearing code.

Here's the trap: everyone believes their system degrades gracefully. Nobody design-reviews a system and says "yes, past capacity we intend to fall over completely." Every architecture diagram has a little circuit-breaker icon and a note that says "retries with backoff." And yet cascading failures keep happening — because the interaction between queues, timeouts, retries, and thread pools is emergent, not something you can read off a diagram. A retry policy that looks perfectly reasonable in isolation can turn a single slow dependency into a fleet-wide outage once you multiply it by real concurrency, real fan-out, and real recovery dynamics. The only way to know what your system does past the knee is to push it there on purpose and watch, with instruments running, before an actual incident does the experiment for you at 3 AM with a customer on the phone.

The four things a system can do when one dependency saturates: shed the excess (cheap, fast, honest failure), queue it within a hard bound (absorb a burst, at the cost of latency), circuit-break (stop calling the sick dependency and fail fast or fall back), or collapse (unbounded queue growth, thread pool exhaustion, memory pressure, and a slow-motion cascade into every service that depends on it). The first three are "bending." The fourth is "breaking." This lesson is about building the report that tells you, with evidence, which one you actually get — and it directly extends the failure taxonomy from L06 (which covered *time* and *shock* as dimensions) into a third dimension: *sustained saturation of one specific resource*, observed for shape, not just survival.

## What's actually happening

Underneath every "backpressure" claim is a queue, explicit or implicit — a TCP accept queue, a thread pool's work queue, a database connection pool's waiters, a message broker's partition, an in-process channel. Every queue has a depth, and the depth is either bounded or it isn't. That single fact — bounded or unbounded — is the entire ballgame. An unbounded queue in front of a slower-than-arrival-rate consumer doesn't fail loudly; it fails by growing. Latency climbs smoothly, memory climbs smoothly, and by the time anyone notices, the queue is holding tens of thousands of requests that are already past their caller's timeout — meaning you're doing work for callers who have already given up and retried, which only adds more load. This is the **queue death spiral**: arrival rate > service rate, queue grows, wait time grows, callers time out and retry, retries add to arrival rate, queue grows faster. It is a positive feedback loop, and it is the single most common shape behind "the site is down" postmortems that started as "one dependency got slow."

The mechanisms that turn an unbounded queue into a bounded one — the actual load-bearing code you're testing — fall into four families:

**Admission control / load shedding.** Reject work before it enters the system, based on a cheap, fast check: current queue depth, current concurrency, a token bucket, a priority classification (shed low-priority traffic like background jobs before shedding checkout requests). The signature of correct shedding is a fast, cheap `429`/`503` — rejection has to be cheaper than the work it's rejecting, or shedding itself becomes the bottleneck.

**Bounded queues with an explicit rejection policy.** Java's `ThreadPoolExecutor` takes a `RejectedExecutionHandler` for exactly this reason — the queue fills, and then you get to decide what happens next (`AbortPolicy` throws, `CallerRunsPolicy` pushes back onto the caller, which is backpressure in its purest form). Go channels and Rust/Tokio `mpsc` channels are bounded by default when you pick a capacity; a `try_send` that returns `Full` instead of blocking forever is the same idea. Node.js streams expose this via `highWaterMark` and `.pause()`/`.resume()` — the consumer signals the producer to slow down instead of buffering infinitely.

**Circuit breakers.** A state machine — closed (calling normally), open (failing fast without calling), half-open (a trickle of test calls to see if the dependency recovered). The point of a breaker isn't to fix the slow dependency; it's to stop your own service from spending its own threads and connections waiting on a dependency that's already sick, which is what turns *their* outage into *yours*.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure rate or slow-call<br/>rate crosses threshold
    Open --> HalfOpen: waitDurationInOpenState elapses
    HalfOpen --> Closed: trial calls succeed
    HalfOpen --> Open: trial calls fail
```

*Closed calls normally, trips to Open on sustained failure or slowness, and Half-Open probes before trusting the dependency again.*

**Retry budgets, not naive retries.** A retry policy with no budget is a load amplifier disguised as resilience: three services each retrying three times on a five-hop call chain turns one request into up to 3^5 downstream calls at the moment the system is least able to absorb them. This is the mechanism behind most **retry storms**. A retry *budget* caps total retry volume as a percentage of total traffic (e.g., "retries may not exceed 10% of primary request volume") so retries can't outrun the system they're supposed to be protecting.

None of these four mechanisms is universally "correct" — the right one depends on what the dependency does and what the caller can tolerate:

| Dependency shape | Preferred mechanism | Why |
|---|---|---|
| Fast, cheap, idempotent read (cache, read replica) | Load shedding | Rejecting is nearly free; no reason to queue work you can just refuse and let the client retry elsewhere. |
| Bursty but self-limiting (a write that will clear in seconds — e.g. a brief GC pause downstream) | Bounded queue | A short, bounded buffer absorbs the burst without dropping legitimate work; the bound caps worst-case latency. |
| Dependency that fails outright or goes fully unresponsive (DNS failure, connection refused, hard timeout) | Circuit breaker | Retrying or queuing against something that isn't coming back just burns your own threads; fail fast and fall back. |
| Fan-out call in a deep chain (five hops, each with its own timeout/retry) | Retry budget + shedding at the edge | Prevents multiplicative amplification; shedding belongs at the entry point, not buried three hops deep where it can't see the whole picture. |
| Non-idempotent write (charge a card, send an email) | Circuit breaker, never blind retry | A naive retry on a non-idempotent call risks double-execution; fail fast and let the caller decide, or use an idempotency key if retrying is required. |

Two named failure modes worth knowing by name because they show up in real postmortems constantly:

- **Thundering herd on recovery.** The dependency comes back healthy, and every client that was queued, retrying, or waiting in a half-open breaker slams it simultaneously — the recovery event itself re-triggers the outage. Jittered backoff and staggered half-open probing exist specifically to prevent this.
- **Metastable failure.** The system gets stuck in a degraded state that persists *after* the original trigger is gone — e.g., a connection pool that never refills because every connection attempt still times out due to queued work ahead of it, or a cache that stays cold because the stampede of misses that emptied it is still hammering the origin. The defining feature of a metastable failure is that removing the root cause doesn't fix it; you need an active intervention (restart, manual drain, feature flag) to break the loop.

## The workflow

Backpressure testing is a surgical strike, not a broad shock — that's what separates it from the spike testing in L06. Spike tests ask "what happens to the whole system under a sudden shock." Backpressure testing asks "what happens, specifically and only, when THIS ONE dependency is pinned past saturation for a sustained period." Isolate the variable.

1. **Declare the intended failure mode before you touch anything.** Write it down as a testable claim, the same falsifiability discipline from L01. Example: *"When the payments DB connection pool is exhausted, the checkout API sheds new checkout requests with `503` + `Retry-After` within 50ms, while the read-only order-status endpoint (different pool) keeps serving normally."* If you can't write this sentence, you don't have a backpressure design — you have a hope. Pin the declared intent to the actual config you believe implements it, so the test is checking a specific claim, not a vague impression:

   ```yaml
   # resilience4j circuit breaker config for the payments-db client —
   # this is the thing the test is actually verifying
   resilience4j.circuitbreaker:
     instances:
       paymentsDb:
         slidingWindowType: COUNT_BASED
         slidingWindowSize: 20
         failureRateThreshold: 50        # trips on error rate...
         slowCallRateThreshold: 50       # ...or on slow-call rate (latency-aware)
         slowCallDurationThreshold: 2s
         waitDurationInOpenState: 15s
         permittedNumberOfCallsInHalfOpenState: 3
   ```

2. **Pick the one dependency to saturate.** Common targets: a database connection pool, a downstream API, a message queue consumer, a cache. Don't saturate two things at once on your first pass — you won't be able to attribute the observed behavior to either one.

3. **Instrument before you start.** You need, at minimum: queue/pool depth over time, circuit breaker state transitions, rejection/shed counts, thread pool active vs. queued, upstream error rate and status code distribution, retry counts, and end-to-end latency for both the affected path and an *unaffected* path (to check blast radius containment).

4. **Saturate the target directly, not the whole system.** Two approaches:
   - **Fault injection at the dependency** — throttle bandwidth or inject latency with something like Toxiproxy, so the dependency itself is the bottleneck regardless of how much load you generate:
     ```
     toxiproxy-cli toxic add payments_db \
       --type latency --attribute latency=5000 --attribute jitter=200 \
       --toxicity 1.0
     ```
   - **Drive real load at the dependent path** with your load tool from L03, sized specifically to exceed the known capacity of that one resource (e.g., if the DB pool is sized for 20 concurrent connections, run 60 concurrent VUs against the checkout endpoint only):
     ```js
     // k6 — pin concurrency against exactly the path that owns the target pool
     export const options = {
       scenarios: {
         saturate_checkout: {
           executor: 'constant-vus',
           vus: 60,
           duration: '5m',
           exec: 'checkout',
         },
       },
     };
     export function checkout() {
       const res = http.post(`${BASE_URL}/checkout`, payload);
       check(res, {
         'sheds cleanly (503) or succeeds': (r) => r.status === 200 || r.status === 503,
         'no 500s': (r) => r.status !== 500,
       });
     }
     ```

5. **Hold at saturation, don't just spike it.** A single burst can look like graceful shedding by accident. Hold the pressure for minutes, not seconds — long enough for a queue that's growing slowly to reveal itself, and long enough for a circuit breaker's failure-rate window to actually trip.

6. **Watch for propagation, not just survival.** The core question isn't "did the checkout endpoint stay up" — it's "did the failure stay contained to checkout, or did it leak into the connection pool, thread pool, or event loop that order-status also depends on." A shared thread pool or shared connection pool is the most common way one dependency's saturation becomes the whole service's outage.

7. **Release the pressure and watch recovery.** Stop the fault injection / load, then keep observing. Does the queue drain and the breaker close cleanly, or is the system now metastable — breaker stuck open, pool still starved, a thundering herd of queued retries re-triggering the failure the moment it looks recovered?

8. **Score actual behavior against the declared intent from step 1.** Pass/fail, with evidence, not a vibe.

## Produce the artifact

The deliverable is a **backpressure verification report** — a short, evidence-backed document, one per dependency tested, that a reviewer can read in five minutes and trust without re-running the test themselves.

```markdown
# Backpressure Verification Report — Payments DB Connection Pool

## Intended failure mode (declared before test)
When the payments DB connection pool (max 20) is exhausted, the checkout
API must shed new requests with 503 + Retry-After within 50ms p99, while
/order-status (separate read-replica pool) continues serving normally.

## Method
- Fault injection: Toxiproxy latency toxic, 5000ms ± 200ms jitter,
  100% toxicity, on payments_db connection.
- Load: k6 constant-vus=60 against /checkout for 5 minutes
  (pool capacity = 20, so load is 3x saturation).
- Baseline traffic: 10 rps against /order-status throughout, unaffected path.

## Observed behavior
- t+0s–8s: pool exhausts, checkout p99 climbs from 40ms → 4.9s (queueing
  on pool acquisition, NOT shedding — intent violation #1).
- t+8s: admission-control middleware trips (queue depth > 25), begins
  returning 503 for new requests. Shed rate stabilizes at ~66% of
  incoming checkout traffic for remainder of hold.
- Checkout 503 p99 latency during shed phase: 32ms (meets <50ms intent).
- /order-status p99 throughout: 41ms → 46ms, no degradation. Blast
  radius contained — pools are correctly isolated (intent met).
- Circuit breaker on payments_db never tripped (threshold 50% error
  rate over 10s window; DB itself never returned errors, only latency —
  breaker as configured cannot detect this failure mode).
- Recovery (fault removed at t+300s): pool drains cleanly in 6s, shed
  rate returns to 0% by t+308s. No thundering herd observed (client
  retries used jittered backoff). No metastable state.

## Evidence
- Grafana panel: pool_active_connections, pool_wait_queue_depth (screenshot, log ts 14:02–14:10)
- Grafana panel: checkout_status_code_rate{status=~"200|503|500"} (screenshot)
- No 500s observed at any point (0 count, log-verified).

## Verdict: FAIL (partial)
- PASS: shedding activates, sheds cheaply, blast radius contained, clean recovery.
- FAIL: first 8 seconds queue instead of shed — violates the "within 50ms" intent.
  Root cause: admission control checks queue depth, not pool-acquisition wait time;
  a fast-failing dependency (immediate DB error) would trip it instantly, but a
  *slow* dependency queues for 8s before the depth threshold is crossed.
- FAIL: circuit breaker is blind to high-latency-but-no-errors failure — needs a
  latency-based trip condition, not just an error-rate one.

## Follow-up
- Lower admission-control trigger to pool-acquisition wait time > 100ms, not just queue depth.
- Add latency-percentile trip condition to circuit breaker config.
- Re-test after fix, same method, before closing.
```

Notice the report's spine: declared intent → method → what actually happened, with timestamps and evidence → verdict against the *original* claim, not a retroactively lowered bar. A report that only says "the system handled it fine" without the declared intent up front isn't a verification artifact — it's a press release.

## Pitfalls

| Pitfall | Why it bites |
|---|---|
| Testing on a topology that doesn't match prod (single instance, no sidecar, no shared connection pool contention) | Backpressure behavior is often an emergent property of the *fleet* — a single pod's pool exhaustion behaves nothing like 40 pods all exhausting the same downstream dependency simultaneously. |
| Retries with no budget | Turns "graceful" per-service degradation into a fleet-wide amplification event; the retry policy that looks safe in one service's unit tests is the thing that DDoSes your own backend during an incident. |
| Load shedding sheds the wrong requests | If health-check traffic gets shed along with user traffic, the load balancer marks the node unhealthy and pulls it from rotation — now you've turned graceful degradation into a self-inflicted outage via a completely different mechanism. Shedding needs a priority classification, not a blanket policy. |
| Circuit breaker tuned against synthetic error rates, not real traffic mix | A breaker tripped at "50% error rate over 10s" is blind to the high-latency-no-errors case shown in the artifact above — the dependency never errors, it just gets slow, and slow-with-no-errors can still exhaust every calling thread. |
| "Graceful" degradation that's silently wrong | Serving stale cache data, a cached price, or a default recommendation without signaling *that it's degraded* is a correctness failure wearing a resilience costume. A visible 503 is honest. A silent wrong answer is worse than an outage, because nobody knows to distrust it. |
| Only testing the failure half, not the recovery half | The thundering herd and metastable failure modes only show up on the way *back up* — a report that stops at "it shed load correctly" and never watches recovery has verified half the claim. |
| Treating one dependency's test as proof the whole system is resilient | Backpressure has to be verified per dependency. A service can shed beautifully when its DB is saturated and collapse completely when its cache is saturated, because the code paths and pool configurations are different. Don't generalize from one green report. |
| Confusing "it survived" with "it met the declared intent" | A system that degrades to 30-second latencies instead of shedding technically "survived" the test — but if the intent declared 503s within 50ms, that's a fail, not a pass with an asterisk. |
| Confusing this with a unit test of the breaker/queue logic | A unit test proves the `RejectedExecutionHandler` fires when you call it directly. It says nothing about whether real concurrent load actually reaches that code path before something else (a timeout, an OOM, an upstream load balancer health check) fails first. Backpressure verification is an integration-level, load-driven claim — code coverage of the resilience logic is necessary but not sufficient. |
| Bulkheads shared where they should be isolated | Thread pools, connection pools, or async executors shared across unrelated request types mean saturating one (a slow reporting export) can starve an unrelated one (checkout) even though each individually looks well-protected. If the report doesn't check for shared resources upstream of the tested dependency, "contained blast radius" is an unverified assumption. |

## Terms used

- **Backpressure** — a mechanism by which a system signals or forces a producer to slow down or be rejected when a downstream consumer can't keep up, preventing unbounded queue growth.
- **Load shedding** — deliberately rejecting a portion of incoming work, cheaply and fast, once capacity is exceeded, rather than accepting and failing to serve it.
- **Admission control** — the gatekeeping logic that decides, before work enters the system, whether to accept or shed it (queue depth, concurrency limit, token bucket, priority class).
- **Bounded queue** — a queue with a fixed maximum depth and an explicit policy for what happens when it's full (reject, block caller, drop oldest).
- **Circuit breaker** — a state machine (closed / open / half-open) that stops calling a failing or slow dependency once a trip condition is met, failing fast or falling back instead.
- **Retry budget** — a cap on total retry volume (often as a percentage of primary traffic) that prevents retries from amplifying load during a degraded period.
- **Retry storm** — a positive feedback loop where retries from multiple layers or services multiply request volume at the exact moment the system is least able to absorb it.
- **Thundering herd** — many clients (queued requests, half-open breaker probes, waiting retries) hitting a resource simultaneously the instant it looks available, often re-triggering the failure it just recovered from.
- **Metastable failure** — a degraded state that persists after the original trigger is removed, requiring active intervention (not just time) to resolve.
- **Queue death spiral** — arrival rate exceeds service rate, queue grows, wait time grows past caller timeouts, timed-out callers retry, retries add to arrival rate, repeat.
- **Blast radius** — the scope of what actually gets affected when one dependency fails; a well-isolated system contains it to callers of that dependency, not the whole service.
- **Fault injection** — deliberately introducing latency, errors, or resource exhaustion into a dependency (e.g., via Toxiproxy, a service mesh fault filter, or a feature flag) to observe system behavior under controlled failure.
- **Bulkhead** — isolating resources (thread pools, connection pools) per dependency or request class so that one saturated dependency can't starve the resources another dependency needs, named for the compartmentalized hull of a ship.
- **Connection pool exhaustion** — the specific, extremely common saturation case where all connections in a fixed-size pool are checked out and callers queue (or fail) waiting for one to free up.

## Going deeper

- Sibling lessons: this test is meaningless without knowing where the knee is first — see [L05 — Finding the Knee: Ramped Stress Testing](./L05-finding-the-knee.md). It's the third dimension alongside sustained drift and sudden shock — see [L06 — Soak and Spike: Time and Shock as Dimensions](./L06-soak-and-spike.md). The traffic you use to apply pressure still needs to be realistic — see [L04 — Traffic Shape: Why the Flat Hammer Lies](./L04-traffic-shape-flat-hammer-lies.md). Doing this safely in a shared or production environment is covered next in [L08 — Running Load Tests Without Causing an Incident](./L08-running-tests-without-an-incident.md). Once you have a verified backpressure design, protect it from regressing — see [L09 — Continuous Performance Testing: Budgets as a CI Gate](./L09-continuous-performance-testing.md).
- Existing corpus: the queueing and consumer-lag mechanics behind bounded queues are covered in depth in [message-queues](../../message-queues/_index.md). Circuit breakers, retry budgets, and cascading-failure patterns belong to the broader reliability discipline in [sre-reliability-engineering](../../sre-reliability-engineering/_index.md), and the alert thresholds that should fire when a breaker trips or shedding activates live in [slos-and-alerting](../../slos-and-alerting/_index.md). The connection-pool and thread-pool internals that actually saturate are [backend-performance](../../backend-performance/_index.md) territory. If your dependency graph spans services, the cascading and isolation patterns generalize per [distributed-systems](../../distributed-systems/_index.md). For applying this same technique to a live incident on purpose in a controlled way, see the game-day practices referenced from [incident-response](../../incident-response/_index.md). Fault-injection tooling for containerized dependencies often lives at the [kubernetes](../../kubernetes/_index.md) layer (network policies, chaos tooling). And the thread-pool/connection-pool/async runtime mechanics that make a "bend" possible in the first place are [concurrency](../../concurrency/_index.md) fundamentals worth knowing cold before you trust any breaker or bulkhead config in production.
