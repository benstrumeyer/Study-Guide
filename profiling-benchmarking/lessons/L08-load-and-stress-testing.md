# L08 — Load and Stress Testing: Finding the Knee

> **The bridge breaks at rush hour, not in the parking lot**: Real capacity is found by simulating real traffic — mix, arrival shape, and sustained duration — then pushing past it to find exactly where the system starts to groan.

**Tier:** Advanced  ·  **Lesson handle:** A load-test plan specifying traffic shape (mix, arrival, think time, payloads) and naming load/stress/soak/spike, plus a results write-up identifying the throughput knee and how coordinated omission was avoided.

---

## Intuition

Picture a suspension bridge. An engineer who wants to know its true capacity doesn't park a single maximum-weight truck in the center and call it a day. That tells you almost nothing about how the bridge behaves in real life. Real life is rush hour: a thousand cars and a hundred trucks arriving in waves that peak at 8 a.m., thin out by 10, swell again at 5 p.m. There are gaps between arrivals. The vehicles come in a mix — commuter cars, delivery vans, the occasional tractor-trailer. They do not all travel at exactly the same speed or stop simultaneously in the middle of the bridge.

To actually understand the bridge, the engineer runs a series of distinct experiments:

- **Load test**: Simulate Monday-morning rush hour at its historical worst. Does the bridge stay within its rated sway limit? Do deck vibrations stay acceptable? This answers the question: "Can we handle our expected peak without violating our promises?"
- **Stress test**: Keep increasing traffic past rush hour until the first failure mode appears — cables strain, expansion joints max out, a deck bolt works loose. Now you know *where* and *how* the bridge fails, not just whether it might.
- **Soak test**: Run Friday rush hour continuously for 72 hours. Steel fatigues differently under sustained cyclic load than under one brief peak. Micro-cracks appear, expansion joints wear. The failure that shows up on day two wouldn't have appeared in any one-hour test.
- **Spike test**: A parade route is changed at the last minute. Five thousand extra pedestrians flood onto the bridge in ninety seconds. Does the bridge survive the sudden surge, and does it recover to normal behavior once the crowd disperses?

Now replace "bridge" with your web service, "trucks" with expensive database writes, and "commuter cars" with cheap read requests. Every lesson in this analogy maps directly onto real systems:

- A **flat hammer** — sending one type of request at a constant rate — is the equivalent of parking a single truck. It gives you a confidently precise answer to the wrong question.
- Ignoring **think time** — the gap between a user finishing one action and starting the next — is like assuming every car on the bridge is bumper-to-bumper and never braking.
- The **throughput knee** is the point where adding more vehicles no longer moves traffic faster; it just backs cars up onto the highway and the bridge starts vibrating dangerously.
- **Coordinated omission** is what happens when your traffic counter stops counting during the jam. The report says average transit time was four minutes, which is technically true — for the vehicles that made it through before the jam. The ones stuck for forty minutes were never counted, because the counter was also stuck.

Keep the bridge in mind as you read the rest of this lesson. Every abstract concept has a physical counterpart in that image.

---

## What's actually happening

### Traffic shape — why a flat hammer gives you the wrong answer

When you send a constant stream of identical requests to your service, you are testing something real — but it is not your actual system under actual load. Production traffic has shape.

**Arrival patterns are bursty and diurnal.** A consumer app gets almost no traffic at 3 a.m. and a huge spike when a newsletter goes out. An API for a financial service sees intense bursts at market open and close. An e-commerce site hits its ceiling in the thirty minutes after a flash sale email. A flat constant rate smooths all of this out and lets the system pipeline requests in a way that real bursty arrivals do not. Buffers that overflow when three thousand requests arrive in five seconds look fine when those same three thousand requests arrive evenly over an hour.

**Request mix matters enormously.** Your service almost certainly has more than one type of request. Some are cheap: a cache hit on a tiny JSON payload. Some are expensive: a full-text search query that touches hundreds of thousands of rows, or an image resize that hammers the CPU. If your production traffic is 80% cheap reads and 20% expensive writes, a load test that is 100% expensive writes will exhaust your system at one-fifth the real capacity. A load test that is 100% cheap reads will make your system look capable of handling far more than it actually can. The only way to get a number you can trust is to build a request mix that matches production reality — not just in type distribution, but in the proportion of each endpoint, the size of payloads, and the distribution of user behaviors within each type.

**Think time is the gap that matters.** Real users do not fire requests as fast as the network will carry them. A user clicks a button, reads the result for eight seconds, then clicks again. In a closed-loop load generator — where the tool waits for a response before sending the next request — think time is the simulated pause between those clicks. Without think time, a closed-loop tool sending a hundred concurrent virtual users generates one hundred in-flight requests at all times, which mimics the behavior of a hundred automated bots, not a hundred humans. If you remove think time entirely, you will find the server's concurrency ceiling much sooner than real users ever would, and you will never discover the class of failure that only emerges when requests build up gradually over minutes.

**Realistic payloads include edge cases.** The 95th-percentile request body is larger than the median. If your median POST body is two kilobytes but the 95th percentile is fifty kilobytes, a load test using only two-kilobyte bodies underestimates serialization time, network buffering, and input validation work. At least sample from a realistic distribution; at best, replay recorded production request logs.

### The family — four tests, four questions

These four test types are sometimes used interchangeably in conversation, but they answer genuinely different questions and require different setups.

**Load testing** asks: "Does the system meet its SLOs under the traffic levels we expect?" It is a pass/fail gate against a target. You model your expected peak — with proper traffic shape, mix, think time, and payloads — and you confirm that p99 latency stays below your SLO threshold and the error rate stays at zero. Load testing should be part of your regular CI/release cycle. It tells you nothing about where the ceiling is, only whether you are safely below it.

**Stress testing** asks: "Where does the system fail, and how?" You ramp load beyond what you expect in production, methodically, until something breaks. The output is not pass/fail — it is a description: "At 2x expected traffic, the connection pool is exhausted and the database starts queuing requests. At 3x, the queue length causes timeout errors. At 4x, the process OOMs and crashes." Stress testing gives you a map of failure modes so that when the unexpected traffic surge happens in production, you already know what will break first and in what order.

**Soak testing** (sometimes called endurance testing) asks: "Does the system degrade over time under sustained load?" Many failure modes are invisible in short tests. A memory leak that adds one megabyte per minute is imperceptible in a five-minute run and catastrophic after three hours. Connection pools that are not properly returned to idle grow slowly until connections are exhausted. File descriptor leaks, fragmentation in allocators, growing caches that are never evicted, log files that fill a disk — these are soak failures. A soak test runs at or near expected load for hours or days and watches whether throughput, latency, and resource consumption stay flat or drift. The test infrastructure cost is real, but so is the production failure you are preventing.

**Spike testing** asks: "Can the system survive a sudden, large surge, and does it recover?" Spike tests are distinct from stress tests because the rate of change is the point — going from baseline to 5x traffic in thirty seconds stresses auto-scaling lag, connection burst limits, and rate-limiting thresholds in ways that a gradual ramp never does. The follow-on question is equally important: once the spike recedes, does the system return to its pre-spike behavior, or is it permanently degraded? A service that handles a spike but then runs hot for the next four hours because of a poorly-reset thread pool is a spike-recovery failure.

### The knee of the throughput curve

If you plot throughput (requests per second that complete successfully) on the y-axis against offered load (requests per second you are sending) on the x-axis, you get a characteristic shape.

At low offered load, throughput equals offered load — every request gets processed roughly as fast as it arrives. The line is linear. As you add more load, the service starts queueing. Throughput continues to rise, but the slope begins to flatten. At some point, throughput stops increasing meaningfully even as offered load keeps climbing. This is the **throughput knee** — the saturation point, the true capacity of the system.

Past the knee, the behavior worsens quickly. More load adds only latency: requests sit in queues longer before being processed. Eventually, latency exceeds timeout thresholds and errors appear. Throughput may actually *decrease* past some extreme as the system spends more time managing contention than doing real work. This collapse region looks dramatic on a graph and is absolutely something you want to discover in a test rather than in production.

The practical importance of the knee: it is the number you quote as system capacity. "We can handle five thousand requests per second" means "five thousand is the throughput at the knee, beyond which latency degrades past our SLO." It does not mean "we can handle five thousand plus one." There is almost always a safety margin question: if you operate at 80% of the knee, you have a meaningful buffer for unexpected spikes before SLOs are violated.

Finding the knee requires a ramped test, not a single-load-level test. You start at a low offered load, establish that behavior is stable, then step up load in increments — each step long enough for the system to reach a new steady state — and record throughput and latency at each step. The knee is where the throughput curve bends and where p99 latency begins to climb steeply.

### Coordinated omission — the bug in your load tool

This is the single most important concept in this lesson because it is invisible, it makes bad results look good, and it is endemic in naive load-testing implementations.

Here is the scenario. Your load generator is sending requests in a closed loop: send a request, wait for the response, record the latency, send the next request. At low load, responses come back in 20 milliseconds. The generator is firing requests quickly, all is well, and the latency histogram is tightly clustered around 20 ms.

Now the system under test has a garbage collection pause. For 200 milliseconds, it handles no requests. During those 200 milliseconds, your closed-loop load generator is *blocked waiting for its current in-flight request*. It is not sending new requests. When the GC pause ends, the current request completes — it reports a 200-millisecond latency — and the generator immediately sends the next request, which completes in the usual 20 milliseconds.

What did the generator record? One slow request (200 ms) and many fast ones (20 ms). The p99 looks fine because the other ninety-nine requests all completed in 20 ms. But here is the problem: during those 200 milliseconds of GC pause, a real production system would have received dozens or hundreds of incoming requests that would have *queued up*. Those requests would have experienced latencies of 200 ms, 210 ms, 220 ms, and so on as they worked through the queue. The closed-loop generator never generated those requests and never measured those latencies. It *coordinated* with the system's slowness by stopping during the slowdown, and it thereby *omitted* precisely the measurements that would have revealed the problem.

The name "coordinated omission" was coined by Gil Tene, who explained it with a vivid analogy: imagine you are a journalist timing ferry departures. The ferry is supposed to leave every 10 minutes. If the ferry is delayed by 100 minutes, and you are on the delayed ferry, you arrive 100 minutes late. But if you only measure "how long after I boarded did I arrive," you get a measurement near 10 minutes — because once you finally boarded, the trip took the usual time. You omitted all the waiting time because you weren't measuring until you got on.

**Defenses against coordinated omission:**

The primary defense is **open-loop sending**. Instead of waiting for a response before sending the next request, you send requests on a schedule — a fixed rate driven by a clock, regardless of whether previous requests have returned. If you are targeting 100 requests per second, you send a request every 10 milliseconds whether or not the previous one has come back. Outstanding requests accumulate, queue depth is real, and you measure the actual end-to-end latency including time spent waiting in line. This is how real production traffic arrives at your server: the internet does not pause its requests while your server is slow.

```javascript
export const options = {
  scenarios: {
    checkout_traffic: {
      executor: 'constant-arrival-rate',
      rate: 100,              // 100 requests/sec, sent on schedule
      timeUnit: '1s',
      duration: '10m',
      preAllocatedVUs: 200,   // enough VUs to keep up during a stall
    },
  },
};
```

*An open-loop load profile: requests fire on a fixed schedule regardless of whether prior responses have returned.*

Some load testing tools offer **coordinated omission correction** in their reporting, where they retroactively fill in the "missing" latency measurements by reasoning about what requests would have been in-flight during a stall. This is better than nothing but is an approximation; open-loop sending is more honest because it actually generates the load rather than inferring it.

A second defense is **awareness**: know whether your tool uses open-loop or closed-loop sending. Most naive hand-rolled load tests and many older tools are closed-loop. A tool that advertises coordinated omission protection is telling you it uses open-loop sending or omission correction. If the documentation does not address this at all, assume the worst.

### Measure the system, not your generator

A load generator is itself software running on hardware. It has resource limits. If you are pushing your system to its capacity and the generator is running at 95% CPU, you are not measuring the system under test — you are measuring the system under the load your generator could barely muster. The real capacity may be significantly higher.

Generator capacity checks should be routine:
- Monitor the generator's CPU, memory, and network utilization during the test.
- If the generator's resources are saturated, the throughput ceiling you found belongs to the generator.
- Distribute load generation across multiple machines when a single generator is not enough.
- Keep the generator and the system under test on separate machines, ideally with ample network headroom between them, so neither's limitations bleed into the other.

A corollary: the network between the generator and the system matters. If you are saturating a gigabit link between them, you are measuring a network boundary, not the service. Use realistic network topology, or at minimum verify that the link is not the constraint.

---

## The workflow (copy this)

**Step 1: Model real traffic shape from production data.**

Before you write any test configuration, pull data from your production system. What does request distribution look like across endpoints? What are the p50 and p99 payload sizes for each endpoint type? What does the diurnal curve look like — what is the shape of traffic over a 24-hour period, and what is the ratio of peak to trough? What is the average think time — the time between requests — for a session-based user? If you do not have production data (a new service), use the closest comparable data you have and be explicit about your assumptions.

Translate that data into a concrete specification: "The mix is 70% GET /items, 20% POST /orders, 10% GET /users. Payload sizes sample from a measured distribution with these percentile values. Think time is drawn from a distribution with mean 6 seconds and standard deviation 2 seconds. Arrival follows a Poisson process at the target rate." Write this down before you write any test code.

**Step 2: Choose which test answers your current question.**

Explicitly name the test type you are running and the question it answers. "This is a load test. The question is: does the system maintain p99 latency below 200 ms and error rate below 0.1% at our expected peak of 800 requests per second with the traffic mix above?" Or: "This is a stress test. The question is: what is the throughput knee and what is the first failure mode?" Or: "This is a soak test. The question is: is there evidence of resource leakage over a 12-hour run at 600 requests per second?" Mixing test types within a single run muddies the results.

**Step 3: Verify the generator is not the bottleneck.**

Before running the full test, run a short warm-up ramp and monitor generator resource utilization. CPU below 60%, network link below 50% utilized, no memory pressure — these are safe margins. If the generator is straining, either reduce the target load, add more generator instances, or profile and optimize the generator's request-generation logic before proceeding.

**Step 4: Ramp load to find the knee (for stress tests).**

Start at a low percentage of expected peak — perhaps 25%. Run for long enough to reach a steady state (the exact duration depends on your system's response time; as a rough guide, at least ten times the p99 latency you expect, and at least 60 seconds minimum). Record throughput and latency percentiles. Step up by 25% increments. At each step, record whether throughput is still increasing proportionally, whether p99 latency is still stable, and whether error rates have changed. The knee appears when throughput growth flattens and p99 begins to climb. The collapse point appears when errors rise sharply.

**Step 5: Guard against coordinated omission.**

Verify that your tool uses open-loop sending or enables omission correction. If you must use a closed-loop tool and cannot change it, at minimum: recognize that your latency percentiles are optimistic under stall conditions, report this as a limitation explicitly, and increase virtual user count and reduce think time to approximate more concurrent pressure (a poor substitute, but at least honest).

**Step 6: Read latency percentiles at each load level — not averages.**

The average (mean) is nearly useless for capacity planning because it hides the tail. Report p50, p95, p99, and if your SLO requires it, p99.9. A system where the p50 is 10 ms and the p99 is 4 seconds is a broken system regardless of what the average shows. Plot how each percentile evolves as load increases — p50 may be stable well past the knee while p99 is already deteriorating. This shapes your capacity decision: "We must stay below 600 rps because at 700 the p99 exceeds our 500 ms SLO, even though the p50 is still 18 ms."

---

## Produce the artifact

This is the load-test plan template. Fill it out before writing any test code. The results write-up section is completed after the test run.

```
================================================================
LOAD-TEST PLAN
================================================================

OBJECTIVE
----------
Test type     : [ ] Load  [ ] Stress  [ ] Soak  [ ] Spike
Question      : (single sentence — what does this test answer?)
Success criterion : (measurable — e.g., "p99 < 200 ms, error rate < 0.1%
                    at 800 rps sustained for 10 minutes")

TRAFFIC SHAPE
--------------
Request mix   :
  - GET /endpoint-a   : ___% of requests
  - POST /endpoint-b  : ___% of requests
  - (add rows as needed)

Arrival pattern : [ ] Constant rate  [ ] Poisson  [ ] Replay of prod log
Target rate     : ___ requests/second (peak)

Think time      : mean ___ s, std dev ___ s
                  [ ] Applied per virtual user  [ ] Open-loop (no think time, schedule-driven)

Payload sizes   :
  - endpoint-a : p50 ___ bytes, p99 ___ bytes
  - endpoint-b : p50 ___ bytes, p99 ___ bytes

Test duration   : ___ minutes  (soak: ___ hours)

RAMP PROFILE (for stress tests)
---------------------------------
Start load    : ___% of target
Step size     : ___% of target per step
Step duration : ___ minutes (allow steady-state)
Max load      : ___% of target (or until failure)

GENERATOR CAPACITY CHECK
--------------------------
Generator host(s)     : ___
Pre-run CPU budget    : generator CPU must stay < ___% during test
Pre-run net budget    : generator NIC must stay < ___% of link capacity
Action if exceeded    : add generator node / reduce step size

COORDINATED OMISSION DEFENSE
------------------------------
Tool used             : ___
Sending mode          : [ ] Open-loop (schedule-driven)  [ ] Closed-loop + omission correction
                        [ ] Closed-loop (limitation noted in results)
Known limitation      : (if closed-loop: state that p99 is optimistic under stall)

METRICS TO COLLECT
--------------------
System under test     : p50 / p95 / p99 / p99.9 latency at each load step
                        throughput (rps), error rate, queue depth (if visible)
Generator             : CPU%, memory, NIC utilization at each step
Infrastructure        : DB connection pool usage, CPU, memory of dependent services

================================================================
RESULTS WRITE-UP
================================================================

DATE / VERSION UNDER TEST : ___

THROUGHPUT KNEE
----------------
Knee observed at  : ___ rps (throughput plateaued / p99 began steep climb)
First failure mode : (describe what broke first and at what load level)
Collapse onset    : ___ rps (errors exceeded ___ %)

LATENCY AT KEY LOAD LEVELS
----------------------------
Load level    | p50   | p95   | p99   | p99.9 | Error rate
              |       |       |       |       |
(fill rows)

SLO VERDICT (load test only)
------------------------------
At expected peak (___ rps):
  p99 latency : ___ ms  [ ] PASS (< ___ ms)  [ ] FAIL
  Error rate  : ___  %  [ ] PASS (< ___ %)   [ ] FAIL

COORDINATED OMISSION NOTES
----------------------------
(confirm open-loop sending was active, or note limitation if closed-loop)

SOAK DRIFT (soak test only)
-----------------------------
Throughput at hour 1 : ___ rps   Throughput at hour N : ___ rps
p99 at hour 1        : ___ ms    p99 at hour N        : ___ ms
Resource drift (if any) : (describe any memory/FD/connection-pool growth)

SPIKE RECOVERY (spike test only)
----------------------------------
Time from spike-start to first error : ___
Time from spike-end to baseline restored : ___
Any persistent degradation : [ ] Yes (describe)  [ ] No

FINDINGS AND NEXT STEPS
------------------------
(2-5 bullets: what the test revealed, what to investigate, what changed)
================================================================
```

---

## Pitfalls

**Pitfall 1: The flat hammer — one endpoint, one rate, constant forever.**

The tell: The test configuration has a single endpoint, a single fixed rate, and no think time. The results show clean linear throughput up to a high ceiling, which is suspiciously good.

Fix: Build a request mix from production data. Add think time. Vary payload sizes. Test with Poisson arrival rather than constant-rate. The number that comes out will be lower — and it will be real.

**Pitfall 2: Trusting percentiles corrupted by coordinated omission.**

The tell: The p99 looks great and the p50 looks great, but production users are regularly reporting timeouts. The load tool is closed-loop with no omission correction. The load test ran at exactly the target rate with no overload steps.

Fix: Switch to open-loop sending, or at minimum enable omission correction if the tool supports it. Re-run the test. When the tool no longer pauses during system stalls, the p99 will reveal the latency spikes your users were experiencing. This is not the tool getting worse — it is the tool becoming honest.

**Pitfall 3: The generator is the bottleneck.**

The tell: Throughput plateaus at a suspiciously round number. The generator's CPU is pinned at 98% during the test. Adding more virtual users does not change throughput.

Fix: Monitor generator resources during every test run. If the generator is saturated, the throughput ceiling is the generator's ceiling, not the system's. Add generator capacity before concluding anything about the system. The knee you found belongs to your laptop, not your service.

**Pitfall 4: Ignoring think time (for closed-loop tests).**

The tell: Virtual user count is, say, 50, but the tool is sending 2000 requests per second because think time is zero and responses come back in 25 ms. At this rate, 50 users sounds like a low-concurrency test but is actually an extreme-stress test.

Fix: Think time must match production reality. For human-facing interfaces, this is typically several seconds per user interaction. If you want to target a specific requests-per-second rate with realistic think time, calculate the required virtual user count accordingly: `virtual users = target_rps × (mean_response_time + mean_think_time)`.

**Pitfall 5: Running only short tests and concluding no soak failures exist.**

The tell: The CI test runs for five minutes at expected peak, everything looks fine, and the team declares the service production-ready for 24/7 operation. Three days later, a gradual memory leak causes an OOM crash.

Fix: Short load tests cannot detect time-dependent failures. Any service that will run continuously under non-trivial load needs at least one soak test — ideally in staging, ideally for several hours minimum, watching resource utilization trend over time. If you see a metric that is supposed to be stable (heap memory, file descriptor count, connection pool size) trending steadily upward, that is a soak failure even if latency is still fine.

**Pitfall 6: Operating past the knee and calling it capacity.**

The tell: The stress test found the knee at 1000 rps. The team decides the service capacity is "at least 1000 rps" and provisions accordingly, targeting 950 rps in production. Under normal load, everything is fine. During the first real traffic spike, the system collapses immediately because there is zero headroom.

Fix: Capacity is the throughput at the knee minus a meaningful safety margin — typically 20-40%, depending on how predictable your traffic spikes are. "Our capacity is 1000 rps and we operate at 700 rps" is a healthy posture. "We operate at 98% of the knee" is an on-call incident waiting to happen.

---

## Terms used

- **Load testing**: A test that verifies the system meets its SLOs under the traffic levels expected in normal production use. A pass/fail gate, not a ceiling-finding exercise.

- **Stress testing**: A test that intentionally exceeds expected load to find where and how the system fails. Output is a description of failure modes and the load levels at which they occur.

- **Soak testing**: A test run at or near expected load for an extended period (hours to days) to detect failure modes that only emerge over time — leaks, fragmentation, drift.

- **Spike testing**: A test that subjects the system to a sudden, large surge in load, then measures whether the system survives and whether it recovers to normal behavior afterward.

- **Traffic shape**: The combination of request mix, arrival pattern, think time, payload size distribution, and temporal variation that characterizes real production load.

- **Request mix**: The proportional distribution of different request types in a load test. Should match the endpoint distribution observed in production.

- **Think time**: The simulated pause between one virtual user's request completing and the next request beginning. Represents the time a real user spends reading, navigating, or deciding before clicking.

- **Throughput knee / saturation**: The point on the throughput-vs-offered-load curve where throughput stops increasing meaningfully. This is the true capacity ceiling; past it, additional load adds only latency and errors.

- **Coordinated omission**: A measurement artifact in closed-loop load generators where the generator stops sending requests during a system stall, thereby omitting exactly the latency measurements that would reveal the stall. Results in optimistic (falsely low) latency percentiles.

- **Open-loop vs closed-loop load**: Open-loop sending fires requests on a time schedule regardless of whether previous responses have returned, matching how real traffic arrives. Closed-loop sending waits for each response before sending the next, coupling send rate to response time and enabling coordinated omission.

- **Percentile**: A value below which a given percentage of observations fall. p99 latency means 99% of requests completed faster than this value; the remaining 1% took longer. Percentiles reveal tail behavior that averages hide.

- **SLO (service level objective)**: A measurable target for system behavior — for example, "p99 latency must be below 200 ms and error rate must be below 0.1%." Load tests verify compliance with SLOs at expected traffic levels.

---

## Going deeper

**Read:**

- Gil Tene's writings and talks on coordinated omission give the deepest explanation of the problem. His tool HdrHistogram was designed specifically to record high-dynamic-range latency data that survives omission correction. The conceptual explanation, not any specific version or API, is what matters here.
- Little's Law ($N = \lambda W$) is the queueing theory result underlying the relationship between concurrency, throughput, and latency. Understanding it helps you calculate correct virtual user counts and reason about queue depth at saturation.
- The Universal Scalability Law (Neil Gunther) extends Amdahl's law to explain why throughput can actually *decrease* at very high concurrency — due to coherency overhead — producing the collapse region past the knee.

**Practice:**

- Run a load test against a local service (even a trivial one) using both closed-loop and open-loop sending. Induce a deliberate stall (a sleep in the handler, triggered probabilistically). Compare the p99 distributions. The difference is coordinated omission made visible.
- Take any recent production system's access log and compute the actual request mix, payload size distribution, and inter-arrival times. Turn these numbers into a concrete traffic shape spec. Notice how different the mix is from any synthetic default.
- Build a throughput-vs-load curve by running a stress test with manual load steps. Plot it. Find the knee. Describe the first failure mode in one sentence.

**Bridge to Rung 9 — Amdahl's Law:**

Once you can find the knee and characterize the system's behavior under load, you face a decision: which bottleneck is worth fixing? Stress tests reveal *what* breaks and in what order, but they do not tell you how much end-to-end improvement you will get by fixing any particular component. If the database connection pool is the first thing that saturates, fixing it will shift the bottleneck elsewhere — but by how much? What is the maximum speedup available from eliminating that bottleneck entirely?

That is the question Rung 9 answers with Amdahl's Law. A phase's share of total time caps the speedup you can win from optimizing it. Before spending weeks on a database connection pooling rewrite, compute the ceiling: if eliminating this bottleneck entirely moved the knee from 1000 rps to 1200 rps, is that 20% gain worth the effort? Amdahl's Law forces that calculation before you commit to the work. Rung 8 gives you the measurements. Rung 9 gives you the decision framework.
