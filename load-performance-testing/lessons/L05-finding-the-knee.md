# L05 — Finding the Knee: Ramped Stress Testing

## Intuition

Push a system's load up smoothly — 50 req/s, then 100, then 150 — and for a while, throughput tracks load almost 1:1 and latency barely moves. Then, at some point, throughput stops climbing even though you're offering more load, and latency starts climbing instead. Keep pushing further and error rates appear, then the whole thing falls over. That bend in the curve — not the eventual collapse — is the number you actually came for.

Most people who run a "stress test" mean one of two very different things. Some mean "find out when it crashes," and they get a crash, a war story, and no usable number. Others mean "find the knee," and they get a capacity figure they can put in a runbook, a scaling threshold, and an autoscaling trigger. This lesson is about the second thing. The knee is the load level where the system transitions from "linear and healthy" to "degrading" — and everything past that point is a different regime with different rules (see [[./L07-backpressure-bends-not-breaks.md]] for what "different rules" should look like if the system is built well).

The crash is tempting to chase because it's dramatic and unambiguous — you don't need a chart to know a system is down. But "it died at 1,650 req/s" is a number you can't act on: you can't set an alert threshold at it (you'd already be in an outage), you can't size a fleet against it (you'd be running at 100% of failure capacity), and it doesn't tell you which of the five things that broke on the way down broke *first*. The knee, by contrast, is exactly the number capacity planning, autoscaling thresholds, and SLO error budgets need — the last point where the system was still itself.

The mental model: think of a highway on-ramp merging into traffic. At low volume, every car merges instantly — travel time is flat, capacity is being added for free. As volume rises, gaps get harder to find — travel time creeps up, but throughput (cars/minute passing a fixed point) still rises, just more slowly. Then you hit the point where merging cars start blocking the ramp itself — travel time spikes, and throughput on the highway actually *drops* even though more cars are trying to get on. That drop-in-throughput-plus-latency-spike point is the knee. Past it, adding more traffic doesn't get you more work done — it gets you more queueing, more contention, more failure. A ramped stress test is how you find that point deliberately, on a system, before your real traffic finds it for you at 2am.

## What's actually happening

A distributed system (or even a single service with a thread pool and a database connection pool) behaves like a queueing system, and queueing systems have a predictable, well-studied shape. As arrival rate (offered load) rises toward the system's maximum service rate, queue length and wait time don't rise linearly — they rise slowly at first, then diverge asymptotically as utilization approaches 100%. This is Little's Law territory: `L = λW` (average number in system = arrival rate × average time in system). At low utilization, W (latency) is close to pure service time. As utilization climbs, queueing delay dominates W, and it grows without bound as utilization approaches 1.

The knee is where this queueing-delay term stops being negligible and starts being the dominant term in your response time. Below the knee, the system is "supply-constrained-friendly" — it has slack. Above the knee, the system is saturated — every unit of additional load either queues (latency climbs) or gets rejected (errors climb), and past a certain point throughput itself can start falling because the system is spending more of its capacity managing the queue/contention than doing actual work (this is sometimes called *congestion collapse* — think TCP retransmit storms, or a connection pool where every request is timing out and retrying, doubling the offered load without doubling the useful work).

**Why the curve bends where it does, concretely.** Model a single bottleneck resource as an M/M/1 queue: arrival rate λ, service rate μ, utilization ρ = λ/μ. Average wait time in the system is `W = 1/(μ - λ) = (1/μ) / (1 - ρ)`. Plug in numbers for a resource with service rate μ = 1,200 req/s (this is exactly the connection-pool example in this lesson's artifact):

| Utilization (ρ) | Offered load (req/s) | Wait time multiplier (1/(1-ρ)) |
|---|---|---|
| 50% | 600 | 2x base service time |
| 75% | 900 | 4x |
| 87.5% | 1,050 | 8x |
| 93.75% | 1,125 | 16x |
| 97% | 1,164 | ~33x |

Notice the shape: from 50% to 75% utilization, wait time only doubled. From 87.5% to 93.75% — a *smaller* absolute increase in load — wait time doubled again. This is why the knee always looks sudden even though nothing sudden happened underneath: `1/(1-ρ)` is a hyperbola, flat for most of its domain and vertical near ρ=1. A ramped test with evenly-spaced RPS steps will always show tightly-packed, boring-looking latency numbers for the first 60-70% of the ramp and then a handful of steps where latency visibly explodes — that compression near the top is exactly why geometric/log-spaced steps near the expected ceiling (mentioned in the workflow below) resolve the knee better than pure linear steps.

Critically: the knee is a property of one **bottleneck resource**, not the system as a whole. In almost every real system, capacity is gated by exactly one thing at a time — a CPU-bound thread pool, a database connection pool, a lock, a downstream API's rate limit, an L2 cache's hit ratio collapsing under working-set pressure, disk IOPS, network bandwidth, or memory triggering GC pauses. Find the knee, then find *which resource* was pinned at that load level, and you've found the thing that has to change before this service can serve more traffic. This is why a stress test isn't complete when you have a number — it's complete when you have a number *and a culprit*.

A few resources worth knowing the fingerprints of:

| Bottleneck | Symptom at the knee | How you confirm it |
|---|---|---|
| CPU saturation | Latency rises smoothly, no errors yet, throughput plateaus | `top`/CPU metrics pinned near 100% on the service host |
| Thread pool / worker pool exhaustion | Latency has a step-function jump, queue depth metric spikes | Pool's active-thread and queue-depth gauges saturate exactly at the knee |
| DB connection pool exhaustion | p99 explodes while p50 stays flat, then timeouts appear | Pool "waiting for connection" metric or `pg_stat_activity` count hits max |
| Downstream dependency rate limit | Hard error-rate cliff at a specific RPS, not gradual | Downstream returns 429s; your RPS to it caps exactly at their limit |
| GC pause / memory pressure | Latency has periodic spikes (sawtooth), not a smooth curve | GC pause metrics correlate with the p99 spikes; heap usage is climbing |
| Lock contention | Throughput plateaus early even with CPU/memory to spare | Thread dump shows many threads blocked on the same lock/mutex |
| Disk IOPS / network bandwidth | Latency rises with no CPU/memory signal | Cloud provider's IOPS or bandwidth metric is pinned at the provisioned ceiling |

That table is the difference between "we found the knee at 1,400 req/s" (a fact) and "we found the knee at 1,400 req/s, caused by the checkout service's DB connection pool of 20 saturating" (an action item with an owner and a fix).

## The workflow

**1. State the capacity question before touching a tool.** Following the discipline from [[./L01-load-test-is-a-question.md]], write the falsifiable claim first: "The checkout API on the current production topology (3× c5.xlarge, RDS db.r5.large, connection pool 20/instance) can sustain at least 1,200 req/s at p99 < 400ms with error rate < 0.1%." A ramped stress test either confirms this or tells you the actual number and why it fell short.

**2. Design the ramp profile, not just a target.** A ramp profile has four knobs:

- **Step size** — how much load increases per step. Too coarse (0 → 2,000 in one jump) and you blow past the knee without seeing the shape of the curve. Too fine (10 req/s increments) and the test takes forever and drowns you in noise. A reasonable default: 8-12 steps spanning from ~20% of expected normal load to 3-4x expected peak, roughly logarithmic near the top since that's where the interesting behavior compresses.
- **Step duration (hold time)** — how long you sit at each load level before stepping up. This must be long enough for the system to reach steady state — for queues to stabilize, for connection pools to fill, for caches to warm at that traffic level, for autoscalers (if enabled) to react or *not* react (decide deliberately whether autoscaling is on during this test — see the pitfalls section). A common floor is 3-5 minutes per step; shorter and you're measuring transient ramp-up noise, not steady-state behavior at that load.
- **Ramp shape** — linear steps (RPS increasing by a fixed amount each step) versus geometric steps (RPS multiplying by a fixed factor). Linear is easier to read on a chart; geometric gets you fine resolution near the knee without needing 40 steps to cover 20x range.
- **Stop condition** — decide *before running* what ends the test: error rate crosses a hard ceiling (e.g., >5% for two consecutive steps), p99 crosses an absolute ceiling (e.g., >5s), or you hit a pre-agreed maximum RPS regardless of system health. Without a pre-agreed stop condition, "find the knee" quietly turns into "find the crash," which is a different, riskier test (see [[./L08-running-tests-without-an-incident.md]] for blast-radius controls).

A worked ramp profile for the checkout example above (expected peak ~800 req/s):

```
Step  RPS    Hold time   
1     150    4 min
2     300    4 min
3     450    4 min
4     600    4 min
5     750    4 min
6     900    5 min   <- expected peak, watch closely from here
7     1050   5 min
8     1200   5 min   <- target capacity claim
9     1400   5 min
10    1650   5 min
Stop condition: error_rate > 5% for 2 consecutive steps, OR p99 > 5000ms, OR RPS reaches 2000
```

**3. Pick a generator that can actually sustain the top of the ramp without becoming the bottleneck itself.** This is where [[./L03-scripting-k6-gatling-locust.md]] and the coordinated-omission concern from earlier lessons matter directly: if your load generator is closed-loop (waits for a response before sending the next request), it will silently throttle itself as the system under test slows down, understating how bad the knee actually is. For a stress test specifically, prefer an open-model / constant-arrival-rate executor (k6's `ramping-arrival-rate`, Gatling's `constantUsersPerSec`/`rampUsersPerSec` with `throttle`, or Locust's constant user-count scaled up per stage with care) so that offered load keeps climbing exactly on the plan even while the system degrades — that's the whole point, you need to see what happens when supply falls behind demand.

A k6 `ramping-arrival-rate` scenario encoding the ramp profile from step 2 looks like this:

```javascript
export const options = {
  scenarios: {
    checkout_ramp: {
      executor: 'ramping-arrival-rate',
      startRate: 150,
      timeUnit: '1s',
      preAllocatedVUs: 400,   // headroom so VU pool isn't the bottleneck
      maxVUs: 800,
      stages: [
        { target: 150,  duration: '4m' },
        { target: 300,  duration: '4m' },
        { target: 450,  duration: '4m' },
        { target: 600,  duration: '4m' },
        { target: 750,  duration: '4m' },
        { target: 900,  duration: '5m' },
        { target: 1050, duration: '5m' },
        { target: 1200, duration: '5m' },
        { target: 1400, duration: '5m' },
        { target: 1650, duration: '5m' },
      ],
    },
  },
  thresholds: {
    // does NOT stop the test early by default — used to flag pass/fail after
    http_req_failed: ['rate<0.05'],
    http_req_duration: ['p(99)<5000'],
  },
};
```

Two details matter here beyond the obvious ramp shape. First, `preAllocatedVUs`/`maxVUs` must have real headroom above what's needed at the top RPS step, or the *load generator's* own VU pool becomes a second, confounding bottleneck — you'd be measuring k6's limits, not the checkout service's. Second, `thresholds` in k6 report pass/fail but don't automatically abort the run; if the plan's stop condition needs to actually halt execution early (recommended for safety, see [[./L08-running-tests-without-an-incident.md]]), pair this with `abortOnFail` or an external watcher polling the same metrics.

**4. Instrument three signals in lockstep, at every step:** throughput (successful requests/sec), latency (p50 *and* p99 — the knee often shows in the tail long before the median moves, per [[./L02-percentiles-tails-and-slis.md]]), and error rate. Record all three per step, not just at the end. The shape across steps is the artifact — a single end-of-test number tells you nothing about *where* things bent.

**5. Watch resource telemetry on the system under test in parallel**, not just client-side load-generator output. CPU, memory, GC pauses, thread/connection pool utilization, disk IOPS, downstream dependency latency and error rate. This is non-negotiable — it's the only way step 6 (below) is possible. Dashboards should be open and screen-recorded or snapshotted at each step, not reconstructed afterward from memory.

**6. Identify the knee.** Walk the recorded steps and find where throughput growth-per-step drops sharply (ideally throughput vs. offered-load stops being ~linear) *and* p99 latency starts a visible upward inflection. These two things should happen at roughly the same step — if they don't (e.g., latency inflects but throughput keeps climbing for two more steps), that's worth noting explicitly, because it usually means the client-side timeout/retry behavior is masking the real saturation point.

**7. Identify the bottleneck resource** at the knee step using the resource telemetry from step 5 and the fingerprint table above. Cross-reference: what was pinned at or near 100% of its configured ceiling exactly when throughput flattened?

**8. Write it up as a capacity number with a caveat, not a verdict.** "1,400 req/s on this topology, gated by the checkout-service DB connection pool (20 connections/instance × 3 instances)" is a usable, falsifiable, re-testable statement. "The system can handle about 1,400 rps" without the bottleneck is a number that will mislead the next person who changes the connection pool size and assumes the ceiling moved with it.

## Produce the artifact

Fill this out for one critical path (checkout, in the worked example). This is the deliverable for this lesson — a real stress-test plan *and* results, not a template left blank.

```markdown
# Stress Test: Checkout API — Ramped Load

## Capacity claim under test
The checkout API (3x c5.xlarge app servers, RDS db.r5.large,
connection pool = 20/instance, autoscaling DISABLED for this test)
can sustain >= 1,200 req/s at p99 < 400ms and error rate < 0.1%.

## Ramp profile
Generator: k6, ramping-arrival-rate executor, open model.
Traffic shape: recorded production mix from L04 (70% GET /cart,
20% POST /checkout, 10% GET /order-status), think time 1-3s.

| Step | RPS  | Hold  | Throughput (req/s) | p50 (ms) | p99 (ms) | Error % |
|------|------|-------|---------------------|----------|----------|---------|
| 1    | 150  | 4 min | 150                 | 42       | 88       | 0.0     |
| 2    | 300  | 4 min | 300                 | 45       | 95       | 0.0     |
| 3    | 450  | 4 min | 449                 | 48       | 110      | 0.0     |
| 4    | 600  | 4 min | 599                 | 51       | 140      | 0.0     |
| 5    | 750  | 4 min | 748                 | 58       | 210      | 0.0     |
| 6    | 900  | 5 min | 897                 | 71       | 340      | 0.02    |
| 7    | 1050 | 5 min | 1041                | 94       | 610      | 0.1     |
| 8    | 1200 | 5 min | 1180                | 138      | 1250     | 0.6     |
| 9    | 1400 | 5 min | 1240                | 210      | 2900     | 3.1     |
| 10   | 1650 | 5 min | 1190                | 340      | 4800     | 9.4     |

Stop condition triggered at step 10 (error rate > 5% for the
step; also p99 approaching the 5000ms ceiling). Test halted here.

## The knee
Between step 7 (1050 RPS) and step 8 (1200 RPS): throughput growth
per step drops from ~+140 req/s/step (steps 1-6 average) to +39,
then to +60 (step 9, essentially flat past this point), while p99
starts compounding (340ms -> 610ms -> 1250ms -> 2900ms). Calling
the knee at ~1,050-1,100 req/s: the last step where throughput
still tracked offered load within 5% and p99 stayed under 700ms.

Capacity claim (>= 1,200 req/s at p99 < 400ms) is FALSE. Actual
safe operating ceiling is ~1,050 req/s at p99 ~340-610ms.

## Bottleneck resource
DB connection pool on checkout-service. `pg_stat_activity` showed
active connections pinned at 20/20 per instance (60/60 cluster-wide)
starting at step 7, exactly where p99 begins compounding. App
server CPU never exceeded 58% across all steps; app server memory
and GC pause metrics were flat throughout. Downstream payment-
gateway p99 stayed under 80ms for the whole test (not the cause).
Confirmed via thread dump at step 8: 40+ request-handling threads
blocked in `HikariPool.getConnection()`.

## Recommendation
Raise checkout-service connection pool from 20 to 40/instance
and re-run this exact profile to confirm the knee moves; if DB
CPU/IOPS become the new bottleneck at a similar RPS, the fix is
schema/query-level (see backend-performance and query-optimization
guides), not just pool sizing.
```

## Pitfalls

- **Stopping at the crash and calling it capacity.** The crash tells you the failure mode, not the safe operating point. If your report says "the system died at 1,650 req/s" and nothing else, you've produced a war story, not a capacity number. The number that matters is the knee (~1,050 here), not the collapse (1,650). Distinguishing capacity-vs-crash is the whole point of this lesson.
- **Steps too short to reach steady state.** If you ramp to a new RPS and measure immediately, you're capturing transient behavior — connection pools still filling, caches still cold at that traffic level — not the steady-state number. Undersized hold times produce an artificially smooth curve that hides the knee.
- **Leaving autoscaling on without deciding to.** If infra autoscales mid-test, you're no longer measuring "capacity of the current topology" — you're measuring "capacity of the autoscaler's reaction time," which is a legitimate but *different* test. Decide explicitly and record which one you ran.
- **Closed-loop generator masking the knee.** If your load tool waits for a response before issuing the next request, it silently reduces offered load exactly when the system slows down — the curve looks artificially well-behaved because the generator never actually reaches the RPS you asked for. Use an open/arrival-rate model for stress tests specifically.
- **Confusing the generator's limits with the system's.** If your load-generation host runs out of file descriptors, ephemeral ports, or CPU before the system under test does, you'll find "the knee of your load tool," not the knee of the service. Always check load-generator-side resource metrics as a sanity check before trusting a plateau.
- **Only measuring one bottleneck resource and stopping.** Fixing the first bottleneck (connection pool, above) just moves the knee to whatever's next (DB IOPS, a downstream rate limit). A single stress test finds one knee; a system's true ceiling is found by iterating — fix, re-run, find the next bottleneck — until the knee lands at or above the actual target.
- **Unrealistic traffic mix inflating or deflating the number.** A knee found with a flat GET-only hammer will be meaningless if production's real mix is write-heavy. Reuse the traffic shape work from [[./L04-traffic-shape-flat-hammer-lies.md]] rather than inventing a new mix for this test.
- **Running the ramp on a topology nobody will actually ship.** A knee measured against a laptop-sized staging environment, or against production sized differently than intended, produces a number that's precise and wrong. State the exact topology (instance types, pool sizes, replica counts) in the write-up, because the knee is a property of *that* topology, not of the code.
- **Treating client-side retries as free capacity.** If the client (or a client SDK, or a service mesh sidecar) automatically retries failed/slow requests, retries inflate offered load on the system under test without showing up as "more RPS" in your load-generator's request count — you can be well past the knee while your own dashboards still look calm, because every retry is invisible extra work the backend is doing. Disable client-side retries for the duration of the stress test, or explicitly account for retry multiplier in your throughput math.
- **Only running the ramp once.** A single pass gives you a knee estimate with no error bars — caches were in whatever state they happened to be in, background jobs may or may not have been running, a neighboring tenant on shared infra may have been busy. Treat the first ramp as a hypothesis and re-run at least once before writing the number into a runbook or SLO.

## Terms used

- **Knee** — the load level where the throughput-vs-offered-load curve stops being roughly linear and latency begins compounding; the transition from healthy to saturated.
- **Saturation** — the state where a resource is at or near its maximum service rate and additional load produces queueing/errors instead of proportional additional throughput.
- **Bottleneck resource** — the single specific resource (CPU, connection pool, lock, IOPS, downstream rate limit, etc.) whose exhaustion causes the knee; systems are gated by one bottleneck at a time.
- **Ramp profile** — the plan for a stress test's load increase: step size, hold time per step, ramp shape (linear/geometric), and stop condition.
- **Open-model / arrival-rate load generation** — a generator that issues requests at a fixed rate regardless of response latency, as opposed to closed-loop generation that waits for each response before sending the next request.
- **Congestion collapse** — a state past the knee where throughput actively *falls* as offered load rises, because the system spends increasing capacity on retries/queue management instead of useful work.
- **Steady state** — the point within a load step where transient effects (cold caches, filling connection pools, ramp-up noise) have settled and the measured behavior reflects sustained operation at that load level.
- **Capacity vs. crash** — the distinction between the safe operating ceiling (the knee) and the point of total failure (much higher, and not a useful planning number on its own).
- **Utilization (ρ)** — the fraction of a resource's maximum service rate currently being consumed (ρ = λ/μ); the queueing-delay term that drives the knee is a function of ρ, not of raw request count.
- **Hold time** — the duration a ramp holds steady at a given load step, chosen to be long enough for the system to reach steady state at that level before stepping up further.
- **Retry multiplier** — the effective amplification of offered load caused by automatic client/mesh retries on failed or slow requests, invisible in load-generator RPS counts but very real to the backend.

## Going deeper

- Little's Law (`L = λW`) and basic queueing theory (M/M/1, M/M/c) explain *why* the knee shape is universal — worth understanding the math once so the curve stops looking mysterious.
- [[../database-internals/_index.md]] and [[../query-optimization/_index.md]] — when the bottleneck resource turns out to be the database (as in the worked example), these guides cover what to actually do about it beyond "raise the pool size."
- [[../distributed-systems/_index.md]] — for multi-hop paths, the knee of the *whole* path can be gated by a bottleneck in a service you don't own; understanding fan-out and dependency chains helps you find it faster.
- [[../sre-reliability-engineering/_index.md]] and [[../slos-and-alerting/_index.md]] — a discovered knee should feed directly into capacity alerting thresholds (alert well before the knee, not at it) and into the SLO error budget conversation.
- [[../concurrency/_index.md]] — thread pools, locks, and connection pools are concurrency-control mechanisms first; understanding how they queue and block explains *why* they produce the step-function latency signatures in the bottleneck fingerprint table above.
- [[../kubernetes/_index.md]] — if the service under test runs on k8s, HPA/VPA behavior, pod resource requests/limits, and node-level bin-packing all shape where the knee lands and whether autoscaling can move it in real time.
- Next: [[./L06-soak-and-spike.md]] covers what a ramped stress test *can't* show you — slow leaks that only appear after hours of sustained load, and instantaneous shocks that test recovery speed rather than steady-state capacity. [[./L07-backpressure-bends-not-breaks.md]] covers how to prove, once you know where the knee is, that the system degrades gracefully past it instead of collapsing.
