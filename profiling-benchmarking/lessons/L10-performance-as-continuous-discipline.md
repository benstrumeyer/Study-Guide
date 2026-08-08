# Lesson 10 — Performance as a Continuous, Instrumented Discipline

> **The bottleneck always moves**: assembling baseline, SLO-tied budgets, CI regression gates, production continuous profiling, and capacity load tests into one standing loop turns performance from a crisis response into a property the system simply has.

**Tier:** Master  ·  **Lesson handle:** A one-page performance-practice charter naming your baseline location, SLO-tied budgets, CI regression check, production-profiling approach, and load-test gate — written so a newcomer can follow the full loop without asking anyone.

---

## Intuition

Picture two people and their relationship with physical fitness.

The first person ignores their body for eleven months. Then, the week before their annual checkup, they crash-diet, stop drinking, jog every morning, and sleep eight hours a night. They walk into the clinic looking pretty good. The doctor checks the numbers. Everything is fine. They walk out relieved and immediately go back to ignoring their body for another eleven months.

The second person does something different. They own a scale they trust — they calibrated it once, and they step on it every morning under the same conditions (same time, same clothing, after coffee, before breakfast). That scale is their **baseline**: a measurement they can compare against themselves across time, uncolored by random noise. They have a target weight range tied to actual health outcomes their doctor explained — not an arbitrary number, but a threshold that means something for their blood pressure and joint stress. That target is their **SLO-tied budget**. When the scale reads outside the range for three mornings in a row, a pattern emerges: something changed, and they catch it before it compounds. That is their **regression gate**. They wear a fitness tracker all day, not just at the gym — it measures their heart rate during a stressful afternoon meeting, their sleep quality on a bad night, their step count on a lazy Sunday. That is **continuous profiling on real conditions**, not a synthetic treadmill test at a controlled pace. And three or four times a year — before a hiking trip, before ski season — they do a deliberately hard workout that pushes to their actual limit, so they know where the ceiling is before they need to depend on it. That is a **capacity load test**.

The first person's checkup numbers might be better or worse than the second person's. What the second person has that the first definitively does not is *knowledge*. They know their trend. They know their budget. They know their limit. They know the difference between a blip and a drift. They could explain their fitness to a stranger in five minutes using facts, not feelings.

Most software teams have the first relationship with performance. They ignore it, a crisis arrives — a latency spike, a capacity incident, an engineer complaining the build got slow — and they scramble. They profile heroically, find a hot path, ship a fix, declare victory, and return to ignoring it. Six months later the bottleneck has moved, and they repeat the cycle.

This lesson is about building the second relationship. Not a one-off optimization, not a sprint dedicated to performance, but a **standing loop** — a set of instruments, thresholds, and habits that run continuously so that performance becomes a property the system has, the way type safety or test coverage is a property a codebase has: something you can measure, something you can lose, and something you notice losing before it hurts users.

---

## What's actually happening

### Baseline — recorded, version-controlled measurements so "is this slower?" has a factual answer

The most common failure mode in performance work is the absence of a baseline. A developer asks "is this query slow?" and the answer is "it feels slow," or "it's slower than it used to be," or "it's fine on my machine." None of those are answers. They are hypotheses. A hypothesis requires a measurement to test.

A baseline is a recorded set of measurements for a specific operation, under specific conditions, at a specific point in time, stored somewhere findable. It is version-controlled the same way code is version-controlled, because performance is a property of a specific version of a system. When you upgrade a dependency, the baseline for that version of the dependency is no longer the baseline for the new version — that is a new measurement, which may be better or worse.

What belongs in a baseline? At minimum: the operation being measured (a specific API endpoint, a specific query, a specific build step), the p50 and p95 latency or throughput, the measurement date and the commit SHA, the hardware or environment class on which the measurement was taken, and any relevant environmental conditions (warm cache vs. cold cache, dataset size, connection pool settings). The more precisely you record conditions, the more useful the baseline is — a measurement you can't reproduce is a measurement you can't trust.

Baselines degrade in two ways. First, they become stale as the system changes. A six-month-old baseline may be measuring behavior that no longer exists. Baselines need to be refreshed after significant changes and on some regular cadence regardless. Second, baselines are falsified by environmental drift: if the machine that produced your baseline has been reconfigured, its successor measurements aren't comparable. This is why "same hardware class" matters — not the same physical machine necessarily, but the same CPU model, memory configuration, and OS version.

The practical discipline: baselines live in a file in the repository, updated by a script that re-runs the benchmark suite, committed with the SHA it was measured on. New team members can find it. PRs that change performance-sensitive code update it. The question "what was this before?" always has a written answer.

### Budgets tied to user-facing SLOs — thresholds that mean something, not arbitrary numbers

A performance budget is a threshold: "this operation must complete in under X milliseconds." But a budget that isn't tied to anything meaningful is just a number someone wrote down and forgot. The question every budget must answer is: *why does this number matter?*

The answer comes from a Service Level Objective — an SLO. An SLO is a commitment about user-facing behavior: "95% of checkout requests complete in under 800ms." That commitment exists because product, engineering, and (sometimes) legal have agreed that if you miss it, users suffer: abandonment rates rise, revenue falls, or a contract is violated. The SLO is the external fact. The budget is the engineering translation: "to meet the 800ms SLO at p95, the database query in the critical path must complete in under 150ms, the downstream API call must complete in under 250ms, and the serialization must complete in under 50ms." You budget the components to guarantee the whole.

Budgets derived from SLOs have a property that arbitrary numbers lack: they are defensible. When an engineer asks "why do we have to keep this under 150ms?", you can trace the answer to a user-facing commitment. When a PM asks whether the team should prioritize performance work, you can show which SLOs are at risk and by how much. When a new feature adds latency, you can compute whether the resulting whole still satisfies the SLO or not — and that question has a deterministic answer instead of a committee opinion.

Budgets also need slack. If your SLO is 800ms and your budget for all components sums to exactly 800ms, you have no room for network jitter, GC pauses, or the natural run-to-run variance that every real system has. Real budgets build in a margin — commonly 20–30% — so that the system meets its SLO comfortably rather than barely, and so that small variations don't trigger false alarms.

### Regression detection in CI — catch drift at the source

Rung 7 taught the mechanics of a regression gate: measure in CI, compare against a stored baseline, fail (or alert) if the threshold is exceeded. At the Master level the concern is not the mechanics but the discipline of keeping the gate standing.

CI regression gates have a half-life. They degrade because: baselines go stale and gates stop firing even when they should; thresholds were set too loosely to catch real regressions; runner hardware changes and measurements shift without corresponding code changes; benchmarks measure the wrong thing and are ignored when they fire; or the team learns to dismiss alerts that fire too often. Each of these is a maintenance cost, and maintenance costs accumulate silently.

The standing discipline is to treat the regression gate as a first-class component. It has an owner. It is reviewed when it fires — not dismissed, reviewed. Its baselines are updated on a schedule. Its thresholds are recalibrated when the SLO changes. If it fires too often and the fires are false, you tighten the measurement methodology (more runs, same hardware, better variance control), not the threshold. The gate is infrastructure, and you maintain it the way you maintain the build system.

One practical principle: separate "block" from "alert." Not every regression warrants blocking a merge. A 3% slowdown in a non-critical path is interesting but not a fire. A 40% slowdown in a p99-critical query is a block. Calibrate gate severity to budget importance: block only on SLO-relevant paths, alert on everything else.

### Continuous profiling in production — the most honest profile you can take

Every profiling technique discussed in earlier rungs shares a limitation: they measure a controlled environment. You craft a benchmark, or you attach a profiler to a staging server, or you replay a captured workload — and in each case, you are measuring a simulation. Simulations are useful. They are not the truth.

The most honest profile is the one taken on production, against real traffic, with real data, in real concurrency, with real cross-service latencies, and real cache fill rates. A production workload regularly contains patterns that a synthetic reproduction does not: the long-tail user who sends a malformed payload that hits an O(n²) path, the Monday morning traffic surge that changes cache hit rates, the stale background job that wakes up every hour and competes for the same connection pool as the user-facing hot path.

Continuous profiling is the practice of running a low-overhead sampling profiler against production continuously, aggregating stack-sample data over time, and making that data queryable. Because sampling profilers have low overhead (typically a few percent CPU), they can run persistently without materially affecting the system they observe. The data they collect answers questions that benchmarks cannot: "what is the actual hot path in my service right now, under real load, for real users?"

Continuous profiling changes the character of performance investigation. Instead of "let me reproduce the problem in a test environment," the question becomes "let me look at what was happening on the production fleet at the time the latency spike occurred." The profile is already there. The data was already being collected. You are not trying to reproduce a state you no longer have access to — you are inspecting a record that was kept automatically.

This is the production observability dimension of performance. It fits into the broader observability picture alongside distributed tracing and metrics: tracing tells you how a request moved through the system and where time was spent at the service level; continuous profiling tells you what the CPU was doing inside a service at the function level.

A practical note: continuous profiling requires infrastructure to collect, store, and query profile data at scale. This is not something you bolt on in an afternoon. The discipline at the Master level is recognizing it as required infrastructure — the same category as logging and metrics — and treating it accordingly in system design and operational budgets.

### Load tests that gate capacity decisions before launches, not autopsies after

Rung 8 covered the mechanics: traffic shape, request mix, the throughput knee, coordinated omission. The Master-level concern is positioning load tests correctly in the delivery lifecycle.

Most teams run load tests in one of two failure modes. The first is never: they launch, something fails at scale, and the load test is run afterward as a post-mortem exercise ("we should have done this before"). The second is once: they run a load test before a launch, it passes, they ship, and they never run it again as the system evolves. Both modes treat load testing as an event rather than a practice.

The standing discipline is to run capacity load tests before each significant launch or significant change to traffic patterns, and to rerun them on a scheduled cadence (quarterly, or after major architectural changes) regardless of planned launches. The output of a load test is not a pass/fail verdict in isolation — it is a capacity characterization: "this service saturates at approximately X requests per second under this traffic shape, after which latency climbs above SLO thresholds." That characterization is version-specific. It changes when the code changes, when the infrastructure changes, and when the traffic shape changes.

Capacity load tests also feed provisioning decisions. When you know the saturation point of a service, you can provision headroom deliberately: deploy with enough capacity to handle expected peak plus a safety margin, rather than discovering the margin during a production incident. The load test is the instrument that converts "we think we can handle it" into "we measured the ceiling and have headroom above it."

### The full loop, held in one head

Everything in this guide — and in every performance guide that follows this one — resolves to the same loop, executed continuously:

1. **Measure first.** Before touching code, establish what you actually have. (Rung 1.)
2. **Profile to attribute.** When a measurement is bad, use a profiler to find where time goes. (Rungs 3–4.)
3. **Benchmark to isolate.** Once you have a hypothesis, isolate the candidate and measure it repeatably. (Rungs 5–6.)
4. **Defend against the runtime's lies.** Warm up, consume results, report variance, compare distributions. (Rungs 5–6.)
5. **Establish the noise floor.** Know what variation is measurement noise before declaring a win or a regression. (Rung 6.)
6. **Set a budget.** Convert a measurement into a threshold tied to an SLO. (Rung 7.)
7. **Detect regressions.** Wire the budget into CI so drift is caught at the source. (Rung 7.)
8. **Load-test for capacity.** Know the throughput ceiling before the launch, not after. (Rung 8.)
9. **Let Amdahl pick the target.** Before spending effort on an optimization, compute the speedup ceiling. Only attack phases whose ceiling justifies the work. (Rung 9.)
10. **Repeat.** Because the bottleneck always moves.

The loop is not a checklist you complete once. It is a standing practice. The baseline is always up to date. The budgets are always SLO-derived. The CI gate is always running. The production profiler is always collecting. The load test was run before this launch and will be run before the next one. No one is holding this together in their memory — it is documented, automated, and owned.

```mermaid
flowchart TD
    A[Baseline stays current] --> B[Budgets tied to SLOs]
    B --> C[CI regression gate on every merge]
    C --> D[Continuous profiling on production]
    D --> E[Scheduled capacity load tests]
    E --> F{"Anomaly or fix shipped?"}
    F -- "Yes" --> G[Re-profile and refresh baseline]
    G --> A
    F -- "No" --> A
```

*The standing loop has no exit — a shipped fix or a fired alert just feeds back into a refreshed baseline.*

### How this guide is the method other performance guides plug into

This guide does not cover backend-specific optimization techniques, browser rendering performance, database query optimization, memory allocation patterns, or network performance. Other guides do. What this guide provides is the **meta-method**: the instruments, the vocabulary, and the loop that every domain-specific performance guide assumes.

When a backend performance guide tells you to "benchmark before and after your change," the technique for doing that honestly is Rungs 5–6. When a query optimization guide tells you to "compare query plans," the method for establishing whether the new plan is actually faster in production is Rungs 3–4 and continuous profiling. When an SRE runbook tells you to "check the flame graph during an incident," the skill to read it is Rung 4. This guide is the foundation that makes domain-specific guidance actionable instead of vague.

---

## The workflow (copy this)

Follow these steps to stand up a continuous performance practice for a real system. You do not need to do them all at once — start with step 1 and step 2, treat the rest as a roadmap.

**Step 1: Record and version a baseline.**

Identify the three to five operations that matter most for user-facing SLOs. For each one, write a script that measures that operation under realistic conditions and records: operation name, p50 latency, p95 latency, throughput (if relevant), measurement date, commit SHA, and hardware class. Commit the script and the output file to the repository. Name the output file something findable (`perf-baseline.json`, `benchmarks/baseline.txt`). This file is the factual answer to "was this slower before?"

**Step 2: Set SLO-tied budgets.**

For each operation you baselined, work backward from the relevant user-facing SLO. What is the whole-request budget? What fraction of that budget does this operation consume? Set a threshold at that fraction, with 20–30% slack. Document the SLO it derives from, so future engineers understand why the number exists. Write these budgets in the same file as the baseline, or in a companion file.

**Step 3: Wire CI regression gates.**

Add a CI job (or a step in an existing job) that reruns the benchmark suite on every pull request, compares results against the baseline, and fails (or alerts) when a budget is exceeded. Configure it with: same hardware class as the baseline run, enough repeated runs to account for variance, a comparison method that respects the noise floor (a threshold of two or three times the standard deviation rather than a hard absolute number). Calibrate which failures block and which alert. Document the gate for new contributors.

**Step 4: Enable production continuous profiling.**

Decide on a continuous profiling approach appropriate for your stack (the specific tools depend on your language and infrastructure — this is a category of tooling, not a single product). The requirements are: low overhead (a few percent CPU or less), persistent collection, queryable by time range and service, and ideally by endpoint or route. Integrate the profiler as always-on infrastructure, not an opt-in investigation tool. Verify the data is queryable before you need it in an incident.

**Step 5: Schedule capacity load tests before launches.**

Before each significant launch or major traffic-pattern change, run a capacity load test in a staging environment that mirrors production at representative scale. The test should model realistic traffic shape and request mix, use open-loop load generation (to avoid coordinated omission), and run long enough to reach steady state. Record the saturation point (the throughput at which latency exceeds the SLO). Document it as the capacity characterization for this version of the service. Use it to set provisioning targets with headroom.

**Step 6: Run the loop continuously.**

After the initial setup, the loop is: merge a change → CI gate checks regression → production profiler captures real behavior → scheduled load test characterizes capacity → anomalies trigger re-profiling and potential budget revision → accepted improvements trigger a baseline refresh. No one manually initiates the loop for routine changes — it runs automatically. You touch it when something fires, when an SLO changes, or when a new operation becomes performance-relevant.

**Step 7: Re-baseline after each accepted change.**

When an optimization is shipped and verified, update the baseline to reflect the new performance level. This is not optional — a stale baseline means the regression gate has the wrong reference point, and will either miss real regressions or fire falsely. Updating the baseline is part of the definition of done for a performance change.

---

## Produce the artifact

The lesson handle is a **performance-practice charter** — a single page (or file) that documents all five standing pieces of the loop for a specific system, written so a newcomer can understand and follow it without asking anyone. Copy the template below and fill it in.

```markdown
# Performance Practice Charter — [System Name]

_Last updated: [YYYY-MM-DD] | Owner: [Team or Person]_

---

## 1. Baseline

**Location:** [path in repo, e.g., `benchmarks/baseline.json`]
**Operations measured:**
- [Operation 1] — p50: [X]ms, p95: [X]ms, measured on [hardware class] at [commit SHA]
- [Operation 2] — p50: [X]ms, p95: [X]ms, measured on [hardware class] at [commit SHA]
- [Operation 3] — throughput: [X] req/s at p95 < [X]ms, measured on [hardware class] at [commit SHA]

**Refresh cadence:** [e.g., after any change to a critical-path operation; quarterly regardless]
**How to re-run:** `[command or script path]`

---

## 2. SLO-Tied Budgets

| Operation | SLO it derives from | Budget (p95) | Slack |
|---|---|---|---|
| [Operation 1] | [e.g., "checkout p95 < 800ms"] | [X]ms | [20%] |
| [Operation 2] | [e.g., "search p95 < 500ms"] | [X]ms | [20%] |
| [Operation 3] | [e.g., "ingestion throughput > 1000 req/s"] | [X] req/s | [30%] |

**Full SLO document:** [link]

---

## 3. CI Regression Gate

**CI job:** [job name or link to CI config file]
**What it measures:** [list of operations]
**Baseline reference:** [same file as section 1, or separate]
**Comparison method:** [e.g., "fail if p95 exceeds baseline + 2 standard deviations OR exceeds budget"]
**Block vs. alert policy:**
- Blocks merge: [list of operations/budgets]
- Alerts only: [list of operations/budgets]
**Hardware class:** [e.g., "2-core Linux runner, no other workloads"]
**Runs per measurement:** [e.g., 10 iterations, discard top and bottom, compare median]

---

## 4. Production Continuous Profiling

**Profiler / tooling category:** [e.g., "always-on sampling profiler integrated with our APM platform"]
**Collection overhead:** [e.g., "< 2% CPU, verified in load test"]
**How to query:** [e.g., "APM UI > Profiling tab > filter by service and time range"]
**What we look at during incidents:** [e.g., "flame graph for the relevant service in the 5-minute window around the spike"]
**Retention:** [e.g., "30 days rolling"]

---

## 5. Capacity Load Test Gate

**When it runs:** [e.g., "before each launch; quarterly for standing services"]
**Environment:** [e.g., "staging, provisioned to match production at 50% scale"]
**Traffic model:** [e.g., "realistic request mix derived from production logs; open-loop; ramp to saturation"]
**Current saturation point:** [e.g., "~2,400 req/s before p95 checkout latency exceeds 800ms"]
**Provisioning target:** [e.g., "deploy at capacity to handle 1.5x expected peak"]
**Last run:** [YYYY-MM-DD at commit SHA]
**Results location:** [path or link]

---

## The Loop

1. Change merged → CI gate checks regression against baseline.
2. Production profiler collects real behavior continuously.
3. Scheduled load test (or pre-launch gate) characterizes capacity.
4. Anomalies (gate fires, latency alert, capacity concern) trigger:
   a. Profiling to attribute the cost.
   b. Benchmarking to isolate the candidate.
   c. Amdahl ceiling check before writing optimization code.
   d. Fix shipped → baseline refreshed → gate re-calibrated if needed.
5. SLO changes → budgets updated → baselines and gates updated.
6. Repeat.

**The loop never ends because the bottleneck always moves.**
```

---

## Pitfalls

**Pitfall 1: Treating performance as a crisis activity.**
The tell: the team's performance vocabulary is "incident," "spike," "customer complaint," and "emergency optimization sprint." No one has run a benchmark outside of a crisis. No baseline exists. No gate exists.
Fix: start with a baseline and one regression gate, even a coarse one. The discipline is established by the existence of a standing measurement, not by its precision. A rough gate that is always running beats a perfect gate that was built once and forgotten.

**Pitfall 2: Budgets not tied to anything users feel.**
The tell: the budget is "under 200ms" and nobody can answer why 200ms. When asked what happens if it's 250ms, the answer is "that's over budget," not "that's above the SLO threshold that causes abandonment."
Fix: trace every budget to a user-facing SLO. If you can't do that for a given threshold, you don't actually have a budget — you have a number. Numbers without derivation get ignored; budgets with derivation get defended.

**Pitfall 3: Profiling only synthetic reproductions.**
The tell: every performance investigation starts with "let me reproduce this in staging." The production system's behavior during the incident is unreachable after the fact. The reproduction never quite matches — the cache is warm, the data is different, the concurrency pattern is wrong — and the "fix" addresses the reproduction but not the production pathology.
Fix: continuous profiling on production is not a luxury. It is the instrument that closes this gap. The profile that matters is the one that was running when the problem happened. If you don't have it, you are investigating a shadow.

**Pitfall 4: A baseline that lives in someone's memory.**
The tell: when asked "what was the p95 latency before this change?", the answer involves asking a specific senior engineer who "knows the system." That engineer leaves, retires, or simply forgets, and the baseline disappears with them.
Fix: the baseline must be a file in version control, produced by a script that anyone can run, updated by a process that does not depend on a specific person. Institutional memory is not a measurement.

**Pitfall 5: Load tests as post-launch autopsies.**
The tell: "we should have load-tested before we launched, but we ran out of time." This is said after every incident involving capacity. The load test is always the thing that gets cut when the deadline moves.
Fix: make the load test a gate, not a task. A gate that has not been passed means the launch has not been approved. This is a process decision more than a technical one — it requires organizational agreement that capacity characterization is a required artifact, not an optional nice-to-have.

**Pitfall 6: Declaring the work done when the bottleneck has merely moved.**
The tell: a major optimization lands, everyone celebrates the latency improvement, and the team mentally marks "performance" as complete. Six months later a new bottleneck has emerged and no one noticed because the standing loop was disbanded after the win.
Fix: re-baseline, re-run the gate, confirm the new hot path. In almost every real system, addressing one bottleneck reveals the next one. The loop is the job. There is no done.

**Pitfall 7: Collecting instruments but never closing the loop.**
The tell: the team has a CI benchmark job, a profiler in staging, and a load test script, but they live in separate places, owned by different people, with no defined cadence for reviewing results or connecting observations to action. Each instrument collects data. No one synthesizes it.
Fix: write the charter. The charter's job is exactly to name who owns each piece, how often it runs, what the outputs mean, and how they connect. Instruments without a loop produce data without insight.

---

## Terms used

- **Baseline** — a recorded set of performance measurements for a specific operation under specific conditions at a specific point in time, stored in version control, used as the reference against which future measurements are compared.
- **SLO (service level objective)** — a commitment about user-facing behavior expressed as a measurable threshold: what fraction of requests must complete within what latency, or at what availability. The external fact that performance budgets derive from.
- **Performance budget** — an engineering threshold on a specific operation or component derived from a user-facing SLO, with slack built in to absorb normal variance. The internal translation of the SLO into component-level constraints.
- **Continuous profiling** — the practice of running a low-overhead sampling profiler against a production system persistently, aggregating and storing stack-sample data over time so that the actual hot path under real traffic is queryable after the fact.
- **Continuous benchmarking** — the practice of running benchmark suites automatically on every code change (typically in CI), comparing results against a stored baseline, and blocking or alerting when a performance budget is exceeded.
- **Regression gate** — a CI check that compares a new measurement against a baseline and a budget threshold, and either blocks a merge or raises an alert when the threshold is exceeded. A standing enforcement mechanism for performance budgets.
- **Capacity** — the maximum throughput a system can sustain while keeping user-facing latency within SLO bounds. Found by driving load to saturation in a load test.
- **The optimization loop** — the full cycle of measuring, attributing cost via profiling, isolating via benchmarking, defending against measurement error, setting a budget, detecting regressions, load-testing for capacity, and applying Amdahl's law to choose targets; executed continuously rather than in crisis-driven bursts.
- **Observability (qualitative)** — the property of a system that makes its internal state inferable from its external outputs — logs, metrics, traces, and profiles — so that questions about behavior can be answered from data rather than from guesses. Performance instrumentation is a component of observability.
- **Throughput knee / saturation** — the point on a throughput-vs-latency curve where latency begins to rise sharply; the practical upper limit of sustainable throughput before the system degrades.
- **Coordinated omission** — a measurement artifact in closed-loop load generators where slow responses cause the tool to send fewer requests, hiding queuing latency and making the system appear more capable than it is under open-world traffic.
- **Amdahl's law** — the principle that the speedup from optimizing a phase is bounded by that phase's fraction of total time; used to compute the ceiling before investing effort in an optimization candidate.
- **Regression** — a measurable worsening of a performance metric relative to a baseline, caused by a code or configuration change.
- **Noise floor** — the run-to-run variation inherent in a measurement environment, independent of code changes; the threshold below which a difference cannot be attributed to a change rather than to noise.
- **Latency** — the elapsed time from the start to the end of a single operation, typically reported as a distribution (p50, p95, p99) rather than a mean.
- **Throughput** — the number of operations completed per unit time; the rate measure, as opposed to latency, which is the duration measure.
- **Triage** — the process of deciding which performance problem to address first, based on Amdahl ceilings, user impact, and engineering cost; the final filtering step before writing optimization code.

---

## Going deeper

**Read:**
- *SLOs and alerting* — the practice of defining, measuring, and alerting on SLOs is the foundation for deriving meaningful budgets. Understanding error budgets and burn rate alerts turns SLOs from aspirations into operational instruments.
- *OpenTelemetry* — the standard instrumentation layer for distributed systems that ties traces, metrics, and logs together; the observability substrate that continuous profiling and SLO measurement sit on top of.
- *Backend performance guide* — applies the method from this guide to specific server-side optimization domains: runtime profiling, allocation reduction, connection pooling, caching strategy. This guide is the method; that guide is the domain.
- *Browser performance guide* — applies the method to client-side rendering: Core Web Vitals as SLOs, devtools profiling as the flame-graph tool, Lighthouse as a CI regression check. The instruments differ; the loop is identical.
- *Query optimization guide* — applies the method to database queries: EXPLAIN plans as a profiling output, index selection as the optimization domain, query execution time as the budget dimension. Again, the method is this guide's.

**Practice:**
- Write the performance-practice charter for a real service you own or contribute to. Start with just sections 1 and 2 — a baseline file and a budget table. The act of filling in the template will surface every gap: missing measurements, budgets with no SLO derivation, baselines that live in someone's head.
- Find one operation in your system that has no baseline. Run it ten times, compute the p50 and p95, record the result with the commit SHA and today's date. You now have a baseline. It took fifteen minutes. Do this for the next most important operation tomorrow.

**Bridge to the full loop:**
Every rung in this guide was a single instrument: a ruler, a stopwatch, a stethoscope, a stress test. This rung is the medical practice that deploys all of them in the right order, at the right time, with the results recorded and compared over years. You cannot optimize what you have not measured. You cannot trust a measurement you have not defended against the runtime's lies, the noise floor, and coordinated omission. And you cannot retire from the loop, because fixing the bottleneck only moves it. The loop is not the beginning of the work or the end of the work. The loop is the work.
