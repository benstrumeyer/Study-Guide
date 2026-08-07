# L05 — Circuit Breakers: Fail Fast, Let It Heal

## Intuition

A household circuit breaker doesn't try to figure out whether the surge on the line is a one-off blip or a genuine short. It doesn't retry the circuit three times with a little backoff to "give it another chance." It trips, cuts power to that branch instantly, and forces a human to go flip it back on once the problem is actually fixed. The dumbness is the point: a fuse that tried to be clever about which surges are "probably fine" would burn the house down on the one surge that wasn't.

Software circuit breakers borrow exactly that logic. When a dependency starts failing hard, the worst thing you can do is keep sending it traffic — every call you send is a call it now has to accept a connection for, spin up a thread or worker for, maybe partially process, and then fail. You're not helping it recover; you're actively spending its remaining capacity on doomed work, and you're spending your own capacity (threads, connections, latency budget) waiting on calls that were never going to succeed. A circuit breaker is the piece of infrastructure that notices "this dependency is sick" and stops sending it traffic immediately — not after one more retry, not after the current request finishes, immediately — so the dependency gets breathing room to recover and your own service gets to fail fast instead of hanging.

This is the natural next step after [[./L04-retries-backoff-jitter.md|L04 Retries with Backoff and Jitter]], and it's worth being precise about how they differ, because they look similar (“handle the failure gracefully”) but they answer opposite questions:

- **Retries** answer: "Is this specific failure transient? Is it worth trying again?" They operate *within* a single logical call, assume the dependency is basically healthy, and add a little extra traffic to smooth over blips.
- **Circuit breakers** answer: "Is this dependency, as a whole, healthy enough to keep calling right now?" They operate *across* calls, assume the dependency might be systemically broken, and *remove* traffic to stop making things worse.

A retry policy without a circuit breaker in front of a truly dead dependency is actively harmful: every caller now sends 1 request + up to N retries, each waiting out a full timeout, multiplying both the load on the dead dependency and the latency inflicted on every caller. The breaker is what tells the retry logic "don't bother — I already know this is broken," and returns an error (or a fallback) in microseconds instead of in `N × timeout` seconds.

## What's actually happening

A circuit breaker is a small state machine that sits in front of every outbound call to a dependency and decides, on each call, whether to let it through, block it, or cautiously test it. It has three states.

**Closed** — the normal state. Calls pass through to the real dependency. The breaker watches the outcome of each call (success, failure, or "too slow") and keeps a rolling count. As long as the failure rate stays below the trip threshold, nothing changes — the breaker is invisible.

**Open** — the tripped state. The moment the failure rate crosses the threshold, the breaker flips open. From that instant, calls do **not** reach the dependency at all — they fail immediately (or route to a fallback), typically in under a millisecond, with no network round-trip and no timeout wait. The breaker stays open for a fixed cooldown window, during which the dependency receives zero traffic from this caller and gets uninterrupted room to recover (restart, autoscale, finish its GC pause, come back from a failover, whatever it needed).

**Half-open** — the probing state. When the cooldown expires, the breaker doesn't just snap back to closed and unleash the full backed-up traffic — that would recreate the exact overload event that tripped it. Instead it allows a small, deliberately limited number of "probe" requests through. If those probes succeed, the breaker concludes the dependency has recovered and closes. If any probe fails, the breaker concludes the dependency is still sick, reopens, and starts the cooldown timer over.

```
                    failure/slow-call rate
                    crosses trip threshold
                    (over rolling window,
                     min. call volume met)
        ┌──────────────────────────────────────┐
        │                                       ▼
   ┌───────────┐                          ┌───────────┐
   │  CLOSED   │                          │   OPEN    │
   │  calls    │                          │  calls    │
   │  flow;    │                          │  fail     │
   │  breaker  │                          │  instantly│
   │  watches  │                          │  (no I/O) │
   └───────────┘                          └───────────┘
        ▲                                       │
        │                                       │ cooldown
        │ N of M probes                         │ timer
        │ succeed                               │ expires
        │                                       ▼
        │                              ┌────────────────┐
        └───────────────────────────── │   HALF-OPEN     │
              any probe fails,         │  small serialized│
              back to OPEN,            │  probe burst     │
              cooldown restarts        └────────────────┘
```

### Why this actually contains cascading failure

The mechanism that makes cascading failure spread is resource exhaustion under retry-without-breaker. Imagine `checkout-service` calls `inventory-service`, which has died. Each checkout request grabs a thread from checkout's HTTP thread pool, calls inventory, waits out a 2s timeout, retries twice more (2s + 2s), and finally fails — 6 seconds per request, holding a thread the whole time. If checkout gets even moderate traffic, its entire thread pool fills up with threads stuck waiting on a dependency that was never going to answer. Once the pool is exhausted, checkout can't serve *any* request — not just the ones that touch inventory. Checkout is now down too, and whatever calls checkout starts backing up the same way. One dead dependency has cascaded into an outage of everything upstream of it.

Put a number on it: checkout-service has a 50-thread pool and receives 25 checkout requests/second. With no breaker, each request occupies a thread for the full 6-second retry-and-fail cycle, so at steady state the pool needs `25 req/s × 6s = 150` threads in flight just to keep up — three times what it has. The pool exhausts in **2 seconds** (`50 threads ÷ 25 req/s`). From that point on, every new request — including ones that have nothing to do with inventory — queues behind a full pool and starts timing out too. A circuit breaker that trips within that first 2-second window (which is exactly what a small, fast sliding window like 20 calls at 25 req/s — well under a second — is designed to do) turns "pool exhausted in 2 seconds, checkout fully down" into "breaker opens in under a second, checkout keeps serving everything that doesn't need inventory."

A circuit breaker cuts this chain at the first hop. Once it trips, checkout's calls to inventory return in microseconds instead of consuming a thread for 6 seconds. Checkout's thread pool stays healthy, checkout keeps serving the parts of its own logic that don't need inventory (or serves a fallback), and the outage stays contained to "inventory-dependent features are degraded" instead of becoming "checkout is entirely down." This containment property is the whole reason breakers exist — they're a firewall against failure propagation, not just a client-side optimization.

### Count-based vs. time-based windows

The rolling window that the trip condition is measured over can be built two ways, and the choice matters more than it looks:

- **Count-based** ("last N calls"): simple, and its reaction time automatically scales with traffic — busy periods get fast detection, quiet periods take longer to accumulate enough samples. The risk is the opposite of the low-traffic problem: at very low traffic, "last 20 calls" might span several minutes, so a genuine outage that started 3 minutes ago hasn't tripped the breaker yet purely because too few calls have happened.
- **Time-based** ("last N seconds"): reaction time is bounded by wall-clock time regardless of traffic, which is usually what you actually want for detecting outages promptly — but at very low traffic the sample size in that window can be tiny, so it needs its own minimum-call-volume floor even more than the count-based version does.

For a dependency with steady, predictable traffic (like `checkout-service` → `inventory-service` in the artifact below, at a fairly constant ~5 req/s), count-based is simpler and sufficient. For a dependency with bursty or highly variable traffic (a batch job that calls a service only during nightly runs, or a public API with huge daytime/nighttime swings), time-based avoids the failure mode where a real outage during a quiet period sits undetected for an unacceptably long time.

### What counts as "sick"

Not every non-2xx response should count toward tripping the breaker. A dependency returning `400 Bad Request` because a caller sent malformed input isn't unhealthy — it's working correctly and telling you your request was wrong. If you count those as failures, a bug in one client that spams malformed requests will trip the breaker for every other healthy caller, taking down a perfectly fine dependency. The breaker should count things that indicate the *dependency itself* is in trouble: connection refused/reset, timeouts, `5xx` responses, and (importantly) calls that succeed but are abnormally slow — slowness is often the leading indicator of trouble, arriving well before outright errors.

### Threshold tuning is two separate dials

People tend to think of "tuning the circuit breaker" as one number, but it's really two independent decisions with opposite failure modes if you get them wrong:

| Dial | Too sensitive | Too lax |
|---|---|---|
| **Trip condition** (when to open) | Trips on normal noise/blips → healthy dependency gets cut off unnecessarily, degraded mode fires constantly | Never trips on real outages → no containment, cascading failure proceeds unchecked |
| **Cooldown / half-open probe rate** (when and how to test recovery) | Reopens/probes too aggressively → "flapping," probes keep getting crushed by a still-recovering dependency, adds overhead without benefit | Cooldown far outlives actual recovery time → callers stuck in degraded/fallback mode long after the dependency is fine |

Both dials need to be justified against the *specific* dependency's real failure and recovery behavior, not set to a library's default and forgotten. That's what the artifact below does for one concrete dependency.

### Where a breaker sits relative to timeouts and retries

These three mechanisms are often reached for together, but each answers a different question and operates at a different scope:

| Mechanism | Scope | Question it answers | Failure mode if missing |
|---|---|---|---|
| Timeout | One call | "How long am I willing to wait for *this* request?" | Calls hang indefinitely, holding resources forever |
| Retry with backoff | One logical operation, a few attempts | "Is this failure transient enough to be worth trying again?" | Genuinely transient blips surface as hard errors to the caller |
| Circuit breaker | All calls to a dependency, over time | "Is this dependency healthy enough to keep calling at all?" | Every caller keeps paying full timeout+retry cost against a dependency that's already known to be down |

They stack: a timeout bounds one attempt, a retry policy governs a few attempts of one operation, and a breaker sits above both, deciding whether to let *any* attempt through in the first place. Skipping the breaker doesn't make the other two useless — it just means they keep paying their full cost on every call, long after the outcome is already known.

## The workflow

1. **Identify the dependency and its real failure signature.** Is it a flaky third-party API, an internal service that occasionally OOMs, a database that fails over? What does "sick" actually look like for *this* dependency — connection refused, timeouts, 5xx storms, or just a latency cliff? How long does it typically take to recover once it starts failing?
2. **Decide what counts as a tripping failure.** Enumerate the exception types / status codes that indicate dependency-side trouble (timeouts, connect errors, 5xx, abnormal latency) and explicitly exclude client-side errors (4xx, validation failures) that don't indicate the dependency is unwell.
3. **Choose the rolling window and minimum call volume.** The window should be large enough to smooth over single-request noise but small enough to react quickly. The minimum-volume floor stops the breaker from tripping on "2 failures out of 2 calls" during low-traffic periods.
4. **Set the trip threshold** (failure rate % and/or slow-call rate %) well above the dependency's normal baseline error rate, so it only fires on genuine abnormality.
5. **Set the cooldown duration** from the dependency's *known* recovery characteristics — pod reschedule time, failover time, rate-limit window, deploy duration — not a guess.
6. **Set the half-open probe count and concurrency.** Keep it small and, ideally, serialized, so a recovering dependency isn't immediately re-hit with a concurrent burst equivalent to normal traffic.
7. **Decide the fallback for the open state** — what does the caller actually do while the breaker is open? Return an error up the stack? Serve cached/stale data? Skip an optional feature? This is a fail-safe-vs-fail-open decision in its own right — see [[./L08-fail-safe-vs-fail-open.md|L08]].
8. **Instrument every state transition.** Emit a metric/gauge for current state per dependency, log every closed→open, open→half-open, half-open→closed/open transition, and alert on "open" and especially on repeated flapping (many transitions in a short window), which usually means the thresholds are wrong, not that the dependency is fine.
9. **Actually test it.** Kill the dependency in a controlled way (chaos test, game day — see [[./L09-proving-resilience-chaos-game-days.md|L09]]) and confirm the breaker trips, the caller degrades the way you designed, and it recovers cleanly when the dependency comes back. A breaker whose first real trip happens during a live incident is a breaker nobody has actually verified.

## Produce the artifact

**Dependency:** `checkout-service` → `inventory-service` (internal HTTP call to check/reserve stock before confirming an order).

**Known real failure behavior**, established from on-call history and metrics, not guessed:
- Normal steady-state: p99 latency ~80ms, error rate < 0.5%.
- inventory-service runs on Kubernetes; when a pod dies (OOM, node eviction), the scheduler reliably reschedules and the new pod is passing readiness checks again within **15–20 seconds**.
- inventory-service occasionally has GC-pause-driven latency spikes lasting several seconds under load, well before it starts outright erroring.
- checkout-service holds a connection pool of 50 threads per instance for this call; that pool is shared with nothing else load-bearing, but exhausting it means checkout can't process *any* order, not just ones needing inventory.
- Average traffic from one checkout-service instance to inventory-service: ~5 req/s.

**Configuration** (Resilience4j-style; the shape generalizes to any breaker library):

```yaml
circuitBreaker:
  inventory-service:
    # --- trip condition ---
    failureRateThreshold: 50            # % of calls that must fail to trip
    slowCallRateThreshold: 50           # % of calls that must be "slow" to trip
    slowCallDurationThreshold: 300ms    # ~3.75x normal p99 (80ms) — catches
                                         # GC-pause degradation before it
                                         # becomes outright timeouts
    slidingWindowType: COUNT_BASED
    slidingWindowSize: 20               # last 20 calls
    minimumNumberOfCalls: 10            # don't trust the rate below this volume

    # --- cooldown / recovery ---
    waitDurationInOpenState: 20s        # matches observed pod-reschedule
                                         # time (15-20s)
    automaticTransitionFromOpenToHalfOpenEnabled: true

    # --- half-open probing ---
    permittedNumberOfCallsInHalfOpenState: 3
    # probes are issued serially, one in flight at a time, not as a burst

    # --- what counts as "sick" ---
    recordExceptions:
      - java.net.ConnectException
      - java.util.concurrent.TimeoutException
      - HttpServerErrorException          # 5xx
    ignoreExceptions:
      - HttpClientErrorException          # 4xx — bad input, not dependency illness
      - ValidationException
```

**Why each number is what it is, tied to the real behavior above:**

| Setting | Value | Justification |
|---|---|---|
| `failureRateThreshold` | 50% | Baseline error rate is <0.5%; 50% is unambiguously abnormal, won't false-trip on normal jitter, but doesn't require near-total outage to fire either |
| `slidingWindowSize` / `minimumNumberOfCalls` | 20 / 10 | At ~5 req/s per instance, 20 calls ≈ 4 seconds of traffic — fast enough to detect real trouble in seconds, not minutes; the 10-call floor prevents "1 of 2 failed" from tripping the breaker during low-traffic overnight windows |
| `slowCallDurationThreshold` | 300ms | Set from the known GC-pause failure mode: latency degrades *before* errors start, so trip on slowness too, catching trouble earlier and shedding load before the connection pool starts filling with stuck threads |
| `waitDurationInOpenState` | 20s | Matches the measured 15–20s pod-reschedule time. Shorter would probe a pod that's provably still not back; much longer would keep checkout degraded well after inventory has actually recovered |
| `permittedNumberOfCallsInHalfOpenState` | 3, serialized | Enough signal to trust a recovery without resubjecting a just-recovered pod to a concurrent burst — sending all 50 queued threads' worth of backed-up traffic the instant the breaker opens would just re-trip it |
| `ignoreExceptions` (4xx) | excluded from trip count | A bug in an upstream caller spamming malformed requests must not be able to take down a healthy inventory-service for every other caller |

**Fallback while open:** checkout-service serves the last known cached inventory count for the item (refreshed every 30s independent of this call path) with an internal `stale: true` flag, and allows the order to proceed provisionally; a background reconciliation job resolves any oversell once inventory-service is back. This is a deliberate fail-open choice for this specific dependency (stock count staleness is a tolerable, reversible business risk) — contrast with a payment-authorization dependency, where the equivalent decision should almost always be fail-safe (deny) instead. See [[./L08-fail-safe-vs-fail-open.md|L08]] for how to make that call on purpose rather than by default.

**State-transition diagram for this specific breaker:**

```
                 ┌───────────────────────────────────────────────┐
                 │   failure-rate ≥ 50% OR slow-call-rate ≥ 50%   │
                 │   (last 20 calls, ≥10 sampled)                 │
                 ▼                                                │
  ┌───────────────────┐                                ┌───────────────────┐
  │      CLOSED        │                                │        OPEN        │
  │  calls hit real     │                                │  calls fail        │
  │  inventory-service; │                                │  instantly with    │
  │  breaker samples     │                                │  stale-cache       │
  │  last 20 outcomes   │                                │  fallback          │
  └───────────────────┘                                └───────────────────┘
            ▲                                                    │
            │  3rd probe succeeds                                │ 20s cooldown
            │  (all 3 probes pass)                                │ elapses
            │                                                    ▼
            │                                        ┌─────────────────────┐
            └──────────────────────────────────────  │      HALF-OPEN       │
                any probe fails →                     │  3 probes, serial,   │
                back to OPEN,                          │  1-in-flight at a    │
                20s cooldown restarts                  │  time                │
                                                        └─────────────────────┘
```

## Pitfalls

- **No minimum call volume.** Tripping on "consecutive failures" alone (e.g., "3 in a row") with no floor on sample size means a breaker can trip from 2 failed calls out of 2 total during a quiet 3am window — a false alarm that degrades service for no reason.
- **Cooldown too short → flapping.** If `waitDurationInOpenState` is shorter than the dependency's actual recovery time, every half-open probe gets crushed by a dependency that isn't back yet, the breaker reopens, tries again, fails again — burning cycles and adding latency variance without ever containing anything, because the dependency never gets the full recovery window it needed.
- **Cooldown too long → stale degradation.** The inverse mistake: the dependency recovers in 20 seconds but the breaker waits 5 minutes to probe again, so callers sit in fallback mode (stale data, denied requests, whatever the degraded path is) far longer than necessary, quietly costing the business.
- **Counting 4xx as trip triggers.** A client bug that sends malformed requests looks, to a rate counter, identical to a dependency having an outage. If those errors count toward the trip threshold, one bad deploy on the *caller* side can take down a perfectly healthy dependency for every other caller.
- **Unbounded half-open concurrency — the thundering-herd re-trip.** If every queued/waiting caller is allowed through the instant the breaker transitions to half-open, you recreate the exact overload event that tripped the breaker in the first place, except now on a dependency with even less headroom because it's mid-recovery. Half-open must admit a small, serialized trickle, not the backlog.
- **One breaker for a host that serves multiple, differently-behaved endpoints.** If `/search` and `/checkout` live on the same service but have unrelated failure characteristics, sharing a single breaker means a `/search` outage trips traffic to the healthy `/checkout` endpoint too. Scope breakers per logical operation, not per hostname, when the operations don't fail together.
- **No fallback decision.** "Fail fast" without a plan for what happens next just turns a slow, confusing failure into a fast, confusing one. The open state needs an explicit answer to "then what" — see [[./L08-fail-safe-vs-fail-open.md|L08]].
- **Per-instance breaker state in a multi-instance fleet.** If each of 10 checkout-service pods keeps its own independent breaker state, one pod can trip while the other nine keep hammering a dependency that's already struggling, diluting the containment effect right when it matters most. For high-fanout callers, consider shared/distributed breaker state (e.g., Redis-backed counters) — or explicitly accept the imprecision if the dependency's real failures are host-wide anyway and the fleet will converge on "open" within one window regardless.
- **Never actually triggering it before production does.** A breaker configured from guesses and never chaos-tested is a breaker whose first real test happens during a live incident, with no evidence the thresholds are even in the right order of magnitude. Pair every breaker with the practice in [[./L09-proving-resilience-chaos-game-days.md|L09]].
- **Silent state transitions.** If opening the breaker doesn't emit a metric or log line, the team finds out about the degradation from a spike in support tickets instead of a page — the exact opposite of "fail fast," because *humans* found out slow even though the *system* failed fast.
- **A naive on/off breaker with no half-open state.** Some hand-rolled implementations only have two states: trip open, and require a manual reset (a human flips it back, or it auto-closes on a fixed timer with zero probing and dumps full traffic back at once). The first variant turns every trip into a paging incident even when the dependency would have self-healed; the second recreates the thundering-herd problem the half-open state exists specifically to avoid. Half-open with a small serialized probe count isn't an optional refinement — it's the mechanism that makes recovery both automatic and safe.
- **Trip threshold copied from a different dependency.** A threshold tuned for a flaky third-party API with a 5% normal error rate, pasted onto an internal service with a 0.1% normal error rate, will either never trip on the internal service's real outages (threshold too high relative to its baseline) or trip constantly on the third-party API's normal noise (threshold too low relative to its baseline). Thresholds are a property of the specific dependency's specific behavior, not a reusable constant.

## Terms used

- **Circuit breaker** — a stateful guard in front of a dependency call that tracks recent outcomes and decides whether to allow, block, or cautiously test traffic to that dependency.
- **Closed** — the normal operating state; calls pass through and are observed.
- **Open** — the tripped state; calls fail immediately without reaching the dependency, for the duration of the cooldown.
- **Half-open** — the probing state entered after cooldown; a small, limited number of calls are let through to test whether the dependency has recovered.
- **Trip threshold** — the failure-rate (and/or slow-call-rate) percentage that, once crossed within the sliding window, flips the breaker from closed to open.
- **Sliding window** — the fixed-size recent sample of calls (count-based or time-based) the breaker uses to compute its current failure rate; smooths out single-call noise.
- **Minimum call volume** — the floor on how many calls must be sampled before the breaker trusts the computed failure rate; prevents false trips at low traffic.
- **Cooldown / wait duration in open state** — how long the breaker stays open before allowing any probe traffic through; should be set from the dependency's actual observed recovery time.
- **Half-open probe** — one of the small number of test calls allowed through once cooldown expires, used to decide whether to close (recovered) or reopen (still sick).
- **Fail-fast** — returning a failure/fallback in microseconds instead of after a network round-trip and timeout; the direct benefit of an open breaker.
- **Cascading failure containment** — stopping a downstream outage from propagating upstream by preventing resource exhaustion (threads, connections) in callers that would otherwise be caused by piling up blocked calls to a dead dependency.
- **Flapping** — a breaker oscillating open → half-open → open repeatedly because cooldown or probe settings don't match the dependency's real recovery timeline.

## Going deeper

- [[./L01-assume-failure-mindset.md|L01 Everything Fails]] is the mindset that makes reaching for a breaker instinctive instead of an afterthought.
- [[./L02-timeouts-deadline-propagation.md|L02 Timeouts and Deadline Propagation]] — timeouts bound a single call; breakers change behavior for every subsequent call. You need both: timeouts to detect trouble, breakers to act on the pattern.
- [[./L04-retries-backoff-jitter.md|L04 Retries with Backoff and Jitter]] — retries and breakers must be designed together; a retry policy with no breaker in front of it multiplies load against a dependency that's already down.
- [[./L06-bulkheads-blast-radius.md|L06 Bulkheads]] — breakers protect *this* dependency's callers from *that* dependency's failure; bulkheads protect *other* dependencies' calls from sharing the same exhausted resource pool in the first place. They compose: a bulkhead limits the blast radius of the wait, a breaker cuts the wait off entirely.
- [[./L08-fail-safe-vs-fail-open.md|L08 Fail Safe vs Fail Open]] — the breaker's open state always needs a fallback decision; this lesson is where you decide, on purpose, what that fallback does.
- [[./L09-proving-resilience-chaos-game-days.md|L09 Proving Resilience]] — the only way to know your thresholds are right is to actually trip the breaker on purpose and watch it.
- [[./L10-architect-resilience-standard.md|L10 The Architect]] — where "one team hand-tunes a breaker" becomes "circuit breakers are a paved-road default with a design-review gate."
- Corpus: [[../distributed-systems/_index.md|distributed-systems]] for the broader failure-propagation model this defends against; [[../microservices/_index.md|microservices]] for why inter-service call graphs make this necessary in the first place; [[../sre-reliability-engineering/_index.md|sre-reliability-engineering]] and [[../slos-and-alerting/_index.md|slos-and-alerting]] for how breaker state transitions should feed your alerting; [[../incident-response/_index.md|incident-response]] for what "the breaker is open" should mean during an active incident; [[../backend-architecture-patterns/_index.md|backend-architecture-patterns]] for where breakers fit among other resilience patterns at the architecture level.
