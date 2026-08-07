# L06 — Soak and Spike: Time and Shock as Dimensions

## Intuition

A ramped stress test (L05) is a strength test: how much weight can this system hold before a rep fails. It answers that question in twenty or thirty minutes. But two failure classes never show up in a twenty-minute test, because they aren't about how much load — they're about how *long* and how *suddenly*.

Soak testing is the marathon question. A system that handles 500 RPS beautifully for twenty minutes can still be quietly leaking eight megabytes of heap per minute, growing its connection pool by one stale entry every few thousand requests, or letting a metrics library accumulate label cardinality until Prometheus scraping itself becomes the bottleneck. None of that shows up in a stress test's hour-long window. It shows up at hour six, or hour eighteen, as a slow bleed that ends in an OOM kill at 3 a.m. — usually a day after the last person who touched that code went on vacation.

Spike testing is the sucker-punch question. A system with plenty of steady-state capacity can still fall over when traffic jumps 10x in ten seconds, not because it lacks capacity in the aggregate, but because *acquiring* that capacity takes time — a new pod needs to pull an image, boot a JVM, warm a connection pool, and pass a health check before it can take traffic, and your autoscaler's own decision loop adds a cooldown on top of that. The gap between "traffic arrived" and "capacity arrived" is where spike tests live. And recovery matters as much as survival: a system that survives the spike but comes out the other side with a permanently tripped circuit breaker, a half-sized connection pool, or a cache that never got repopulated has a data-shaped injury that a simple "did it 500 out" check will never catch.

Ramped stress finds the knee — the one resource that runs out first under sustained increasing load. Soak and spike are a different axis entirely: they ask "what happens along the *time* dimension at a load below the knee" and "what happens in the *first few seconds* of a shock, and the recovery after." Skip them and you've only proven the system doesn't fall over fast. You haven't proven it won't fall over slow, or that it can take a punch.

## What's actually happening

### Soak: what accumulates

A soak test holds moderate, realistic load (usually 60-80% of the capacity found in your L05 ramp test — comfortably below the knee, because you're not testing saturation, you're testing time) for a long duration: hours, sometimes days. What you're hunting for is anything that is monotonic — it only goes one direction — under sustained traffic:

- **Heap growth that doesn't get reclaimed.** Not "GC ran and heap went down" — that's normal sawtooth. What you want is the *floor* of the sawtooth rising over time. That floor rising means live objects are accumulating: a cache with no eviction policy, a listener registered per-request and never deregistered, a `ThreadLocal` that never gets cleared, request-scoped objects captured in a long-lived closure.
- **File descriptor / socket leaks.** A connection that's opened but not closed on an error path. Works fine under low volume because the OS has thousands of fds to spare; at hour ten under sustained load you hit `ulimit` and every new connection attempt starts failing with `EMFILE`.
- **Connection pool starvation.** A pooled resource (DB connection, HTTP client to a downstream, Redis connection) that isn't returned to the pool on certain exception paths. The pool's `active` count creeps toward `max` and never comes back down, until every checkout blocks and then times out.
- **Unbounded in-memory structures.** Metrics registries with per-request labels (user ID as a Prometheus label is the classic mistake — cardinality explosion), in-process request/response logging buffers, idempotency-key caches with no TTL.
- **Log and disk growth.** Verbose logging plus no rotation, or rotation configured for a shorter interval than your soak duration, fills the disk and the write path stalls or the process crashes on `ENOSPC` — a resource exhaustion that has nothing to do with your app logic and everything to do with ops hygiene, which is exactly the kind of thing a 20-minute test will never surface.
- **Certificate, token, or session expiry mid-test.** If your soak runs longer than an OAuth token's TTL or a client cert's validity window, you'll see a cliff at that exact timestamp that has nothing to do with load and everything to do with a refresh path nobody exercised.

This is **resource-drift-over-time** as a category, and **leak detection** is the specific, sharpest sub-case: drift that is monotonic and will eventually crash the process (OOM, fd exhaustion, disk full) versus drift that just makes things worse without necessarily killing anything (p99 creeping up because GC pause time is growing, cache hit rate declining because working-set size crept past cache capacity, log write latency growing because the log volume is quietly larger than it was at minute one). Both matter; only the first one guarantees a pager goes off eventually.

### Spike: what breaks in the first few seconds, and what "recovered" actually means

A spike test does the opposite of a ramp: instead of climbing slowly to find the breaking point, it jumps — baseline to N times baseline in single-digit seconds — and holds briefly, because that's what a real spike looks like: a marketing push, a cron job firing for ten thousand tenants at once, a cache eviction storm, a retry storm from an upstream client, a DDoS-shaped burst that isn't actually an attack, just Tuesday.

What actually happens in those first seconds:

- **Thread pools and connection pools saturate instantly**, because they were sized for steady-state, not for a step function. Requests start queueing; if the queue is bounded, requests start getting rejected; if it's unbounded, latency climbs without limit and you've turned a capacity problem into a memory problem.
- **Autoscalers are not instant.** A Kubernetes HPA polls metrics on an interval (default 15s), needs a stabilization window before scaling up (usually short, tens of seconds) but a *longer* one before scaling down (default 5 minutes, specifically to prevent flapping) — and then the new pod still has to be scheduled, pull its image if it isn't cached, start the runtime, and pass its readiness probe before the load balancer will send it traffic. On a JVM service with a real bootstrap (dependency injection, JIT warm-up, connection pool priming) that whole chain can be 60-180 seconds. Ten seconds of spike, one hundred and twenty seconds of "help is on the way" — that gap is where the outage lives.
- **Cold-start penalty compounds the lag.** Even once new capacity is up, a freshly started instance is slower per-request than a warm one: JIT hasn't optimized hot paths yet, connection pools to the database and downstreams are empty and paying handshake/TLS cost on the first N requests, local caches are empty so every request is a cache miss that falls through to a already-struggling backend. The new pod that was supposed to relieve pressure adds load to the database for its first thirty seconds of life instead.
- **Retries turn a spike into a thundering herd.** Clients (or your own service mesh's retry policy) see elevated latency, time out, and retry — multiplying the effective request rate right when capacity is most stressed. This is the single most common way a survivable spike becomes an outage.
- **Health checks can evict exactly the capacity you need.** An instance under transient load that fails a liveness or readiness check gets pulled from rotation right as the spike hits, concentrating load further onto the remaining instances — a self-reinforcing failure that a stress test's slow ramp never triggers because nothing changes fast enough to false-positive a health check.

**Spike-recovery-verification** is the discipline of not stopping your measurement when the spike ends. "It didn't fall over" is a low bar. The real questions: how long until the first error appeared (**time-to-first-error** — did you even get a grace period, or did it break immediately), and once the spike traffic recedes, how long until error rate, latency, and resource usage actually return to their pre-spike baseline (**time-to-baseline-restored**) — not "stopped erroring," *restored*. A system that keeps p99 elevated for ten minutes after a sixty-second spike because caches never repopulated, or that comes out with a circuit breaker stuck open requiring a manual reset, has not recovered. It has a scar.

## The workflow

1. **Set the soak load level from your L05 knee.** Pick roughly 60-80% of the capacity where the knee appeared — you are testing time-based degradation, not re-finding saturation. Running a soak *at* the knee just gives you a slow-motion stress test; running it comfortably below it isolates drift as the variable.

2. **Pick a soak duration that exceeds every known cycle boundary in the system.** Log rotation interval, cache TTL, connection pool max-lifetime/recycle setting, JVM GC full-collection interval, cert/token expiry, and any nightly batch job or scheduled restart. If deployments auto-restart pods nightly and your soak only runs for four hours, you will never see a leak that takes eighteen hours to matter — because in production it never gets the chance to matter either, until the one night the restart is delayed. Common durations: 4-8h for a first pass, 24h to cross a full business cycle, 48-72h if you suspect a very slow leak or are validating before a holiday freeze when nobody will be around to restart anything.

3. **Instrument below the HTTP layer, not just at it.** Your load tool gives you throughput, latency, and error rate. That's necessary but not sufficient for a soak — you need process- and infra-level series sampled at a fixed interval (Prometheus/OpenTelemetry scrape, e.g. every 15-60s): heap used vs. committed, GC pause time and frequency, open file descriptor count, thread count, connection pool active/idle/pending, and disk usage. Without these, a soak test just tells you *that* something degraded, not *what* — and the whole point is finding the leaking resource before it finds you in production.

4. **Run the soak at steady, realistic traffic shape** (reuse the mix/think-time/arrival-pattern work from L04 — a flat synthetic hammer for six hours tells you about your load generator's stamina, not your system's). Snapshot metrics at fixed intervals through the run so you can build a drift table afterward, not just eyeball a dashboard and declare it fine.

5. **Separately, define the spike shape.** Baseline (normal or near-zero traffic) held briefly, then a near-vertical ramp — seconds, not minutes — to N times baseline, held at peak for a realistic dwell time (real spikes rarely sit flat for long: 30s-2min is typical), then ramp or drop back to baseline. The ramp-up duration is the whole point: if you ramp over 5 minutes "to be safe," you've built another stress test, not a spike test.

6. **Instrument the spike run for timestamps, not just aggregates.** You need per-second (or finer) error rate and latency so you can compute time-to-first-error precisely, plus pod/instance count and CPU over time so you can see the autoscaler's actual reaction lag against the wall clock.

7. **Run the spike two or three times in the same session**, not once. A single spike tells you whether the system survives a shock. Repeated spikes tell you whether it actually *recovers* between them or accumulates damage — leaked connections from the first spike that reduce headroom for the second, a circuit breaker that trips on spike two because it never fully reset after spike one, an autoscaler that scaled up for spike one and hasn't scaled back down yet (masking spike two's true cold-start behavior) or that scaled back down too aggressively and gets caught flat-footed.

8. **Correlate both results against the actual infra configuration**, not just the app: GC flags and heap size, HPA target metric/cooldown/min-max replica bounds, connection pool size and idle-timeout, cache TTLs, circuit breaker thresholds and reset windows. The soak and spike tests are diagnostic; the fix almost always lives in a config value or a resource-release code path, not in "add more replicas."

## Produce the artifact

Worked example: **`orders-api`**, a JVM service on Kubernetes behind an HPA (target 65% CPU, min 3 / max 20 replicas, 15s metric interval, 5-minute scale-down stabilization window), fronting a Postgres connection pool (HikariCP, max 20) and a Redis cache (TTL 10 min).

**Soak script (k6), 12-hour hold at 65% of the L05 knee (knee was 900 RPS, so target 585 RPS sustained):**

```javascript
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  scenarios: {
    soak: {
      executor: 'ramping-arrival-rate',
      startRate: 0,
      timeUnit: '1s',
      preAllocatedVUs: 400,
      maxVUs: 800,
      stages: [
        { target: 585, duration: '5m' },   // ramp to soak level
        { target: 585, duration: '12h' },  // hold
        { target: 0,   duration: '5m' },   // ramp down
      ],
    },
  },
  thresholds: {
    http_req_failed: ['rate<0.01'],
    http_req_duration: ['p(99)<800'],
  },
};

export default function () {
  const res = http.get('https://orders-api.internal/v1/orders?status=open');
  check(res, { 'status 200': (r) => r.status === 200 });
}
```

Metrics were scraped every 60s for the process-level series alongside k6's own output.

**Soak drift table — `orders-api`, 585 RPS sustained:**

| Metric | Hour 1 | Hour 6 | Hour 12 | Delta (H1→H12) |
|---|---|---|---|---|
| Throughput (RPS, achieved) | 584.7 | 584.9 | 583.1 | −0.3% (stable — good) |
| p50 latency | 41 ms | 44 ms | 52 ms | +27% |
| p99 latency | 210 ms | 260 ms | 640 ms | +205% |
| Error rate | 0.02% | 0.03% | 0.31% | +0.29 pts |
| Heap floor (post-GC) | 890 MB | 1.24 GB | 1.98 GB | +122% — **not reclaiming** |
| GC pause p99 | 38 ms | 61 ms | 140 ms | +268% |
| Hikari active connections | 6 avg | 9 avg | 19 avg (near max 20) | pool exhausting |
| Open file descriptors | 340 | 512 | 1,180 | monotonic climb |
| Disk usage (app log volume) | 1.1 GB | 6.8 GB | 13.9 GB | on pace to fill volume by ~hour 20 |

Reading this table: throughput held flat, which is exactly why a shorter test would have called this a pass. The heap floor rising and the connection pool creeping toward its max are the leak signature — in this case traced to an exception-handling branch in the order-status lookup that skipped `connection.close()` on a specific downstream timeout, which only fires under sustained load against a slightly-lagging read replica. The fd count and disk growth are secondary symptoms of the same code path (each leaked connection also leaked its debug-log file handle). The p99 blowout at hour 12 is the leak becoming user-visible: GC working harder against a shrinking free heap, plus request threads blocking on a starved connection pool.

**Spike script (k6), 50 → 800 VUs in 10s, hold 60s, three spikes at 0m / 20m / 40m:**

```javascript
import http from 'k6/http';

export const options = {
  scenarios: {
    spike: {
      executor: 'ramping-vus',
      startVUs: 50,
      stages: [
        { target: 50,  duration: '5m' },   // baseline
        { target: 800, duration: '10s' },  // spike 1
        { target: 800, duration: '60s' },  // hold peak
        { target: 50,  duration: '10s' },  // drop
        { target: 50,  duration: '10m' },  // recovery window
        { target: 800, duration: '10s' },  // spike 2
        { target: 800, duration: '60s' },
        { target: 50,  duration: '10s' },
        { target: 50,  duration: '10m' },
        { target: 800, duration: '10s' },  // spike 3
        { target: 800, duration: '60s' },
        { target: 50,  duration: '10s' },
      ],
    },
  },
};

export default function () {
  http.get('https://orders-api.internal/v1/orders?status=open');
}
```

**Spike recovery timeline — spike 1 of 3:**

| Elapsed from spike start | Error rate | p99 latency | Pods (HPA) | Notes |
|---|---|---|---|---|
| t+0s | 0.0% | 220 ms | 3 | pre-spike baseline |
| t+4s | 0.4% | 890 ms | 3 | connection pool queueing begins |
| **t+7s** | **1.8%** | 2.1 s | 3 | **time-to-first-error: 7s** — pool exhausted, requests timing out |
| t+15s | 6.2% | 4.4 s | 3 | HPA has scraped one over-threshold cycle, scale-up decision made |
| t+35s | 4.9% | 3.8 s | 5 (scaling) | new pods scheduled, still cold |
| t+60s (peak ends) | 3.1% | 2.9 s | 7 | new pods taking traffic but cold-start slow |
| t+90s | 0.9% | 1.1 s | 9 | cold-start penalty fading |
| t+150s | 0.1% | 310 ms | 9 | near baseline |
| **t+185s** | **0.0%** | **225 ms** | 9 (not yet scaled down) | **time-to-baseline-restored: ~3m5s** |

Headline numbers for spike 1: **time-to-first-error = 7 seconds**, **time-to-baseline-restored = 3 minutes 5 seconds** against a 60-second spike — a roughly 3:1 recovery-to-spike ratio, driven almost entirely by the 15-second HPA scrape interval plus cold-start warm-up, not by lack of raw capacity. Spikes 2 and 3 showed time-to-first-error slipping to 4s and 3s (the pool was already closer to its ceiling from incomplete recovery) — the multi-spike pattern is what surfaced that the connection pool's idle-timeout wasn't releasing fast enough between bursts, a finding a single-spike test would have missed entirely.

Against the falsifiable claim from L01 ("orders-api survives a 16x traffic spike with under 10s to first error and full recovery within 2x the spike duration"), this run **fails the recovery half** — 3:05 recovery against a 60s spike blows past the 2x (120s) bar, even though time-to-first-error passed. That's the actionable, specific output a soak/spike pair is supposed to produce.

## Pitfalls

| Failure mode | What it looks like | Why it's missed |
|---|---|---|
| **Leak masked by scheduled restart** | Nightly pod restarts or deploys reset the leak before it manifests; soak looks clean | Test duration shorter than the restart interval — extend soak past the longest real-world uptime window, not just past the restart cadence |
| **Fake spike (slow ramp)** | "Spike" test ramps over 2-5 minutes, giving the autoscaler and connection pools time to react gradually | Defeats the purpose — a spike is defined by the ramp being faster than the system's reaction time; if your ramp is slower than HPA's scrape interval, you're stress-testing, not spike-testing |
| **Warm-cache bias** | Spike test run immediately after a soak or another spike; caches and connection pools are already warm, hiding true cold-start cost | Run at least one spike from a genuinely cold state (fresh deploy or scaled-to-min) to measure the real worst case |
| **Single-spike blindness** | Only one spike per run; recovery looks fine because there's nothing to compare it against | Run 2-3 spikes with realistic recovery gaps between them — cumulative damage (leaked connections, partially-reset breakers) only shows up on the second or third hit |
| **Staging autoscaler doesn't match prod** | HPA thresholds, cooldowns, or min/max replicas differ between the test environment and production | Spike recovery numbers are meaningless if the scaling config under test isn't the scaling config that ships — diff the HPA/ASG manifests before trusting the result |
| **Coarse metric sampling** | Prometheus scraping every 5 minutes, spike resolves in 90 seconds — the whole event is invisible between two samples | Sample process/infra metrics at 15-60s during soak, and at 1-5s resolution (or use the load tool's own request-level timestamps) during spike, specifically because the spike is short |
| **Ignoring ramp-down** | Only validating the scale-up side; nobody checks whether the system scales back down cleanly or gets stuck over-provisioned (cost) or under-provisioned after an overly aggressive scale-down | Watch the full cycle — a system that "recovers" by never scaling back down isn't proven safe, it's proven expensive |
| **Logging becomes the bottleneck under spike** | Verbose per-request logging that's fine at baseline saturates the logging pipeline (disk I/O or a log-shipping agent) under 10x burst traffic, and *that* becomes the observed latency source | The team chases the wrong bottleneck for a day before realizing the app was fine and the log sidecar wasn't — sample log write latency as its own series during both soak and spike |
| **Clock skew across nodes in a distributed soak** | Drift-table timestamps don't line up across instances behind a load balancer, so correlation between "heap climbing on pod A" and "p99 climbing overall" is wrong | Use NTP-synced infra and a shared trace/metrics backend (OpenTelemetry) with consistent timestamps rather than stitching together per-instance logs by hand |

## Terms used

- **Soak test** — sustained moderate load held for hours to days, designed to surface time-based degradation rather than capacity limits.
- **Spike test** — a near-instantaneous jump from baseline to a multiple of baseline traffic, held briefly, to test shock absorption and recovery rather than sustained capacity.
- **Resource drift** — any metric (latency, memory, cache hit rate, GC pause time) that degrades over time under constant load, whether or not it's headed toward a crash.
- **Memory/resource leak** — the specific, monotonic sub-case of drift where a resource (heap, file descriptors, pool connections) is never released and will eventually exhaust, guaranteeing a crash given enough time.
- **GC pause** — the time a garbage-collected runtime (JVM, Go, etc.) stops or slows application threads to reclaim memory; pause frequency and duration both tend to grow as available heap shrinks under a leak.
- **Cold start** — the performance penalty a freshly started process pays before it reaches steady-state speed: JIT warm-up, empty connection pools, empty local caches, first-request TLS/DNS costs.
- **Autoscaler cooldown / stabilization window** — the deliberate delay an autoscaler (e.g., Kubernetes HPA) imposes before scaling down, to prevent flapping; it does not delay scale-up the same way, but scrape interval and scheduling still add real lag before new capacity is *usable*.
- **Thundering herd** — a self-reinforcing overload where clients or retry policies react to elevated latency by retrying, multiplying the effective request rate at the worst possible moment.
- **Connection pool exhaustion** — every connection slot in a bounded pool is checked out (or leaked) and new requests block or time out waiting for one to free up.
- **HPA (Horizontal Pod Autoscaler)** — the Kubernetes controller that adds or removes pod replicas based on observed metrics against a target threshold.
- **Circuit breaker** — a component that stops sending requests to a failing downstream after a threshold of errors, to protect both sides; its reset behavior (half-open probing, manual vs. automatic reset) directly affects spike-recovery time.
- **Time-to-first-error** — elapsed time from the start of a load shock to the first observed failed request; a low-level survival signal.
- **Time-to-baseline-restored** — elapsed time from the start (or end) of a load shock until error rate, latency, and resource metrics return to their pre-shock levels; the real measure of recovery, not just survival.
- **Warm cache / cold cache** — whether a cache layer already holds the working set (fast) or starts empty and must be populated by a wave of misses (slow, and load-amplifying on whatever's behind the cache).
- **File descriptor exhaustion** — hitting the OS-level limit on open file/socket handles (`ulimit -n`), typically the visible symptom of an underlying connection or file-handle leak.

## Going deeper

Within this guide: soak load level is derived directly from the knee found in **[L05 — Finding the Knee](./L05-finding-the-knee.md)**; the traffic-shape discipline from **[L04 — Traffic Shape](./L04-traffic-shape-flat-hammer-lies.md)** should govern the soak's steady-state mix so drift isn't an artifact of unrealistic request patterns; the percentile discipline from **[L02 — Percentiles, Tails, and SLIs](./L02-percentiles-tails-and-slis.md)** is what makes the drift table's p99 column meaningful rather than noise. What *should* happen during the spike's overload window — shedding load gracefully instead of queueing until collapse — is the subject of **[L07 — Backpressure](./L07-backpressure-bends-not-breaks.md)**; read it next; it's the natural fix for a spike test that fails. Running multi-hour soaks and shock spikes against shared or production-adjacent environments without causing a real incident is covered in **[L08 — Running Load Tests Without Causing an Incident](./L08-running-tests-without-an-incident.md)**. Whether any of this can be compressed into a CI-sized check (short synthetic soak proxies, spike-shape smoke tests) rather than a one-off exercise is **[L09 — Continuous Performance Testing](./L09-continuous-performance-testing.md)**. And rolling soak/spike findings into org-wide capacity planning and standard tooling is **[L10 — Capacity Forecasting and the Org-Wide Program](./L10-capacity-forecasting-and-org-program.md)**.

Outside this guide: **sre-reliability-engineering** and **slos-and-alerting** for how time-to-baseline-restored maps onto error budgets and burn-rate alerts in production, not just in a test. **kubernetes** for the full mechanics of HPA scrape intervals, stabilization windows, readiness/liveness probes, and pod scheduling latency that this lesson only sketches. **database-internals** for connection pooling internals and how leaked connections manifest server-side (idle-in-transaction sessions, replication lag under a leaked-connection storm). **concurrency** for thread pool sizing, queueing theory, and why bounded vs. unbounded queues change whether a spike fails fast or fails slow. **opentelemetry** for instrumenting the process-level series (heap, GC, fd count, pool state) that the drift table depends on — you cannot produce this artifact from HTTP metrics alone. **incident-response** for the parallel structure between a spike-test recovery timeline and a real production postmortem timeline — they're the same shape, one rehearsed and one not.
