# L02 — Percentiles, Tails, and SLIs Under Load

One-line: Averages hide the pain; learn to read p50/p95/p99/p99.9 and define the actual SLI/SLO a load test is gating.

## Intuition

Imagine ten checkout requests. Nine finish in 100ms. One finishes in 5,000ms because it landed on a connection that had to wait for a database lock. The average is 590ms — a number that describes a request that never happened. Every single user experienced either "fast" or "brutal," and the average sits in the empty space between them.

Now scale that up. At 1,000 requests per second, "1% of requests are slow" isn't a rounding error — it's 10 slow requests every second, 36,000 an hour, landing on real customers. If your checkout flow makes three sequential backend calls, the probability that *at least one* of those three calls hits the slow 1% is not 1%. It's roughly 1 − (0.99)³ ≈ 3%. Fan out to ten calls (a dashboard, a search results page, a microservice mesh) and it's 1 − (0.99)¹⁰ ≈ 10%. The tail doesn't stay in the tail — it multiplies across every request that depends on multiple backend calls, and it's *this* compounding effect that turns "our p99 is fine" into "10% of user sessions feel broken."

This is why load testing reports that lead with "average response time: 220ms" are close to useless for a pass/fail decision. The question a load test exists to answer (L01) isn't "how fast is the system usually," it's "how many people, and how badly, does the system fail during the load we're testing." Percentiles are how you turn a scatter of ten thousand latency samples into a number you can defend, gate a release on, and page someone about at 3am.

## What's actually happening

**A percentile is a position in a sorted list.** Take every latency measurement from your load test run, sort them ascending, and p95 is the value at the 95th-percentile position — meaning 95% of requests were faster than or equal to that value, and 5% were slower. p50 (the median) is the halfway point. p99.9 is the value where only 1 in 1,000 requests was slower.

Averages and percentiles answer different questions:

| Stat | Question it answers | Who it represents |
|---|---|---|
| Mean (average) | What's the typical *sum-weighted* experience? | No single real user — distorted by outliers, blind to distribution shape |
| p50 (median) | What does the *typical* request feel like? | The middle user, immune to outlier skew |
| p95 | What does a *bad-but-common* request feel like? | 1 in 20 users, every load test cycle |
| p99 | What does a *rare-but-real* request feel like? | 1 in 100 users — at 10K req/s, that's 100 people/second |
| p99.9 | What does the *edge of the system's capability* look like? | 1 in 1,000 — often correlates with GC pauses, lock contention, cold caches, retries |
| max | What's the single worst thing that happened? | Usually one weird sample — a deploy, a cron job collision, a network blip. Diagnostic, not a gate. |

Why the mean lies specifically: latency distributions are almost never symmetric bell curves. They're right-skewed — a long tail stretching toward slow, with most mass bunched near the fast end (think a wait time distribution, not a height distribution). A handful of very slow outliers can drag the mean up by 3-5x while barely nudging the median. That's the opposite of what you want from a summary statistic: the mean is *most* sensitive to the exact measurements you care least about individually and care most about in aggregate — but it doesn't tell you how many there were or how bad each one was, it just blends them into mush.

**Why p99, not p100 (max)?** Because max is a single sample and is dominated by noise you can't act on — one request that happened to coincide with a JVM garbage collection pause, a network retry, or a load generator hiccup. It has no statistical stability: run the same test twice and max will differ wildly, while p99 will be reasonably consistent. p99.9 and beyond start showing you real system behavior (lock contention, connection pool exhaustion) but need a large enough sample size to be meaningful — see the sample-size floor below.

**Why the specific percentile you pick has to match the SLO's purpose.** A percentile chosen without reference to the business question is decoration. Three real patterns:

- **User-facing interactive latency (e.g., page load, API response for a UI):** p95 or p99. You're bounding "how bad does it get for a meaningful chunk of your traffic," and at typical web scale, p99 already represents thousands of real sessions per day.
- **A step inside a longer critical chain (e.g., one microservice call among 8 in a checkout path):** you need to reason about compounding tail probability (the fan-out math above). A single service's p99 might be fine, but if 8 services are each at p99 = "1 in 100 slow," the chain's failure probability is far higher than any one service's number suggests. This is why some orgs hold internal/backend services to a tighter p99.9 or even p99.99 bar than the user-facing edge.
- **Batch/async work (e.g., background job processing, ETL):** the SLI is often *not* latency percentile at all — it's throughput (jobs/sec) or completion-within-window (e.g., "99% of jobs finish within 10 minutes of enqueue"), because no single human is watching a spinner.

**SLI vs. SLO — get the vocabulary exact, because it's what your artifact will use:**

- **SLI (Service Level Indicator)** — the *thing you measure*. Example: "p95 latency of `POST /checkout`, measured at the load balancer, over a 5-minute rolling window."
- **SLO (Service Level Objective)** — the *target you set for that indicator*. Example: "p95 latency of `POST /checkout` ≤ 400ms."
- **SLA (Service Level Agreement)** — the *external, often contractual, consequence* if the SLO is breached (credits, penalties). Not every SLO has an SLA; most internal load-test gates don't need one.

A load test's pass/fail gate is an SLO check on SLIs collected during that specific run — nothing more mystical than that. If your load test report doesn't name the SLI, the percentile, and the numeric target, it isn't a test result, it's a chart.

**Error rate is a first-class signal, not an asterisk on latency.** A system under load can fail in two orthogonal ways, and conflating them hides the more dangerous one:

- **Slow but correct** — requests complete, just later than you'd like. Annoying, measurable in the percentile table above.
- **Fast because it's failing** — a request that gets rejected instantly (HTTP 503, connection refused, circuit breaker open) *lowers* your latency percentiles because failed requests often return fast. A system that starts shedding load aggressively can show an *improving* p99 while its success rate collapses. This is the single most common way a load test report misleads: "great news, p99 dropped!" — because half the requests started failing instantly and never got measured as "slow," they got measured as errors and often excluded from the latency pool entirely.

This is why every SLI table needs a paired error-rate ceiling, not just a latency target, and why the two need to be evaluated together: "p99 ≤ 800ms **AND** error rate ≤ 0.1%" — a run that blows either one fails, independently.

**What counts as an "error" needs a real definition**, not just 5xx status codes:

| Failure mode | Counts as error? | Why |
|---|---|---|
| HTTP 5xx | Yes | Server explicitly failed |
| HTTP 4xx (client's fault, e.g. bad auth) | Usually excluded | Not a server capacity signal — but watch for a spike, it can mean session/token expiry under load |
| Connection refused / timeout at the client | Yes | The server didn't even get to say no — often the worst kind, and easy to undercount (see coordinated omission, L06/L07 territory) |
| Slow success (2xx but past a "too slow to be useful" ceiling) | Often yes, as a "functional failure" | A checkout that takes 45 seconds and returns 200 didn't fail HTTP, but it failed the user. Some teams define a **"tolerable" threshold** separate from the target — e.g., success requires < 2s, degraded-but-alive is 2-10s, anything over 10s counts as a failure regardless of status code. |
| Partial/degraded response (e.g., search returned 0 results due to a timed-out shard) | Often missed entirely | Requires app-level instrumentation, not just HTTP status — worth calling out explicitly in your SLI definition |

Get this definition wrong and your error-rate ceiling is measuring the wrong thing, which quietly breaks the whole gate.

**Sample size and percentile stability.** A percentile computed from too few samples is noise wearing a lab coat. Rule of thumb: you need roughly `1 / (1 - percentile)` samples for a percentile to even be *representable* at all, and 10-20x that for it to be *stable* run over run:

| Target percentile | Minimum samples to represent one point | Practically stable at |
|---|---|---|
| p50 | 2 | hundreds |
| p95 | 20 | ~2,000+ |
| p99 | 100 | ~10,000+ |
| p99.9 | 1,000 | ~100,000+ |

If your load test only sends 500 requests total, reporting a p99.9 is fabricating precision — you have half a sample at that position. This is a common review-time gotcha: someone runs a 2-minute smoke test, screenshots a p99.9 line from the tool's dashboard, and pastes it into a ticket as if it means something. Check the sample count behind any percentile before trusting it.

**Don't confuse a latency percentile with an uptime "nines" number.** "Three nines" (99.9% availability) and "p99.9 latency" sound like the same idea and are not. Availability is measured over *time* — the fraction of a measurement window (usually minutes or a month) during which the service was serving successfully at all. A latency percentile is measured over *requests* — the fraction of individual requests, within a window the service was up the whole time, that were faster than a threshold. A service can hold 99.99% uptime for a quarter and still have a terrible p99 latency the entire time it was "up." They're complementary SLIs, not substitutes, and a load test report that conflates them (e.g., "we're targeting three nines" as if that's a latency bar) is describing the wrong thing.

**How the tooling actually computes this matters too.** Naive percentile calculation (sort-and-index) is fine for a single-process test with a few thousand samples in memory. At scale — millions of samples across distributed load generators — tools use streaming approximations (t-digest, HDRHistogram) that trade small, bounded error for the ability to merge data across many workers without keeping every raw sample. This is generally fine for p95/p99, but be aware that different tools' p99.9+ can disagree by a meaningful margin depending on histogram bucket resolution — don't compare p99.9 numbers across different tools without checking their percentile algorithm.

**A percentile is only meaningful paired with the load level it was measured at.** Latency percentiles are not a fixed property of an endpoint — they shift, often sharply, as concurrent load increases, because queueing delay grows nonlinearly as a resource approaches saturation. The same `/api/checkout` endpoint might look like this across a ramp:

| Load level | p50 | p95 | p99 |
|---|---|---|---|
| 100 req/s | 95ms | 180ms | 260ms |
| 300 req/s | 110ms | 240ms | 410ms |
| 500 req/s | 180ms | 650ms | 1,050ms |
| 700 req/s | 310ms | 1,900ms | 4,800ms |

Notice p50 barely moves through 500 req/s while p99 nearly quadruples — the tail is always the first thing to feel a system approaching its knee (L05), long before the median notices anything. This has a direct consequence for your SLI table: "p99 ≤ 1,200ms" is meaningless without also stating *at what load* that target applies. An SLO written as "p99 ≤ 1,200ms at 500 req/s sustained" is a real, falsifiable gate. An SLO written as just "p99 ≤ 1,200ms" invites someone to quietly pass it by running the test at 100 req/s instead of production-representative load.

**The SLI table becomes literal code, not just a spreadsheet row.** Whatever tool executes the test (L03 covers k6/Gatling/Locust specifics) needs the same numbers as a machine-checkable assertion, or the "gate" is just a human eyeballing a chart. In k6, the checkout row above becomes:

```js
export const options = {
  scenarios: {
    checkout_steady_state: {
      executor: 'constant-arrival-rate',
      rate: 500,
      timeUnit: '1s',
      duration: '20m',
      preAllocatedVUs: 200,
    },
  },
  thresholds: {
    'http_req_duration{name:checkout}': ['p(99)<1200'],
    'http_req_failed{name:checkout}': ['rate<0.005'],
  },
};
```

k6 exits non-zero if either threshold breaches — which is what turns this lesson's artifact into an actual CI gate (L09) instead of a number someone reads after the fact.

Different endpoint shapes need genuinely different SLI shapes, not just different numbers plugged into the same template:

| Endpoint shape | Example | Right SLI shape | Typical percentile |
|---|---|---|---|
| User-facing interactive | Checkout submit, search results page | Response-latency percentile | p95 or p99 |
| Internal RPC inside a chain | Auth-token validation called by six other services | Response-latency percentile, held tighter | p99 or p99.9 |
| Batch / async job | Nightly reconciliation, email digest sender | Completion-within-window or throughput | N/A — window- or rate-based, not a latency percentile |
| Streaming / long-lived connection | WebSocket order-book feed, SSE notification stream | Message-delivery latency percentile + connection-drop rate | p99 message latency, paired with a drop-rate ceiling |

Using the wrong shape is a quieter failure than using the wrong number — a green latency-percentile check on a batch job that measures "time to enqueue" instead of "time to actually finish" will pass every run while the real deadline (the 6am report) gets missed.

## The workflow

1. **Pick the one endpoint or flow that matters most** — the thing that, if slow, loses the company money or trust (checkout, login, the core search query — not an internal health-check endpoint). If you're testing multiple endpoints, each gets its own SLI row; don't average across endpoints.
2. **Decide where you're measuring from.** Load-generator-observed latency (round trip including your network to the target) is different from server-side latency (in from the load balancer's access logs) is different from real-user latency (RUM, includes DNS/TLS/client rendering). State which one your SLI uses — this single decision resolves most "why don't our numbers match" arguments.
3. **Choose the percentile that matches the SLO's purpose**, using the reasoning above: user-facing edge → p95/p99; a link in a longer chain → tighter, because it compounds; async/batch → completion-within-window or throughput instead of a percentile at all.
4. **Set the numeric target from evidence, not vibes.** Sources, in order of trust: (a) existing production telemetry for this endpoint today — what does p95 actually look like right now under real traffic; (b) a documented business requirement (checkout must complete before a payment gateway's own timeout); (c) competitive/UX research (Google's classic "100ms feels instant, 1s feels connected, 10s loses the user" bands). Never invent a round number ("let's say 500ms") without tying it to one of these.
5. **Pin the target to a specific load level**, not just a number in isolation — "p99 ≤ 1,200ms" is a different, weaker claim than "p99 ≤ 1,200ms at 500 req/s sustained." State the load level your test drives to, and make sure it's production-representative (tie back to L01's falsifiable claim and L04's traffic-shape realism), or the gate can be trivially passed by under-loading the test.
6. **Define the error-rate ceiling alongside it**, including what counts as an error per the table above. Zero is not a real target for a system under stress — pick a ceiling that reflects actual tolerance (0.1%, 1%) and justify it against downstream impact (e.g., "checkout errors cost ~$40 in abandoned cart per failure, we tolerate 0.5% before it materially affects revenue").
7. **Write the one-sentence justification** for why *that* percentile is the gate, not the mean. This sentence is the artifact's whole point — it's what you'd say defending the choice in a review.
8. **Encode the SLI as an executable threshold** in whatever tool runs the test (see the k6 snippet above) so the gate is machine-checked, not eyeballed from a dashboard after the fact.
9. **Run the load test against an isolated steady-state window**, excluding ramp-up, and capture the sample count for that window — sanity-check it against the stability table before trusting the tail percentiles.
10. **Evaluate both conditions together** — latency percentile AND error rate — as a single pass/fail. A run that meets latency but blows the error ceiling still fails.

## Produce the artifact

The artifact: an SLI table for one real endpoint — metric, percentile, numeric target, error-rate ceiling, and a one-sentence justification for the percentile choice.

Worked example — `POST /api/checkout` for an e-commerce API, tested via k6 against a staging environment sized to match production:

**SLI Table — Checkout Submission (`POST /api/checkout`)**

| Field | Value |
|---|---|
| Metric | End-to-end response latency, measured at the load-generator (client-observed, includes staging network hop) |
| Percentile | p99 |
| Numeric target | ≤ 1,200ms |
| Error-rate ceiling | ≤ 0.5% (5xx, connection failures, and any 2xx response taking > 8s counted as failures) |
| Sample size for this run | 42,300 requests over 20-minute steady-state window at target load (500 req/s) |
| Justification | Checkout is the single highest-value endpoint in the product — every failed or unbearably slow request is an abandoned cart with real revenue attached, and it is also the *last* of three sequential calls in the purchase flow (cart-validate → payment-authorize → checkout-commit), so its own tail compounds with the other two; gating on the mean would hide the ~1% of sessions that stall on payment-gateway retries, which is exactly the population that generates support tickets and chargebacks. |

Supporting breakdown (include this under the table — it's what makes the single p99 target defensible rather than a number pulled from the air):

```
Checkout latency distribution @ 500 req/s steady state (n=42,300):
  p50:    180ms
  p90:    410ms
  p95:    650ms
  p99:  1,050ms   <- SLO target: 1,200ms — PASS, 150ms headroom
  p99.9: 3,400ms  <- diagnostic only, not gated; correlates with payment-gateway retry path
  max:   9,800ms  <- single sample, one request hit a cold Lambda payment-verification path

Error rate: 0.31% (131 / 42,300)
  - 5xx from checkout-commit:      0.12%  (54 requests — DB connection pool saturation above 480 req/s)
  - client timeout (>10s, no response): 0.09%  (38 requests)
  - 2xx but >8s (functional failure):    0.10%  (39 requests)
  SLO ceiling: 0.5% — PASS, 0.19% headroom

Verdict: PASS on both gates. Note the p99.9 tail (3.4s) and the DB pool
saturation signal above 480 req/s — worth a knee-finding stress test (L05)
before assuming there's real headroom above 500 req/s.
```

Note what this artifact deliberately does *not* include: the mean. It's not banned from a dashboard, but it has no business sitting in the pass/fail row.

A second, shorter example for a different endpoint shape — the internal RPC pattern from the table above — shows how the same house format flexes without changing structure:

**SLI Table — Auth Token Validation (`internal gRPC: AuthService.Validate`)**

| Field | Value |
|---|---|
| Metric | Server-side response latency (measured in-process via gRPC interceptor, excludes network hop to callers) |
| Percentile | p99.9 |
| Numeric target | ≤ 15ms, at 4,000 req/s sustained |
| Error-rate ceiling | ≤ 0.05% (gRPC status != OK, or latency > 200ms treated as functional failure) |
| Justification | This service is called by six other services on every authenticated request, so its own tail compounds into every one of their SLOs; holding it to p99.9 rather than p99 is deliberate — at 4,000 req/s a p99.9 target still represents 4 requests/second, and letting that population run at "merely p99-acceptable" latency would make it the single largest contributor to tail latency for every downstream caller. |

## Pitfalls

- **Reporting the mean as "the" latency number.** The single most common mistake in load test reports, and the reason this lesson exists. If a report has one latency number and it's not labeled with a percentile, assume it's the mean and assume it's hiding something.
- **Percentile of averages instead of averaging percentiles correctly.** If load generators run distributed across multiple workers, don't average each worker's p99 together to get a "global p99" — that's mathematically wrong (percentiles don't average like means do). Merge the raw histograms/samples first, then compute the percentile once over the combined dataset. Most modern tools (k6, Gatling) handle this correctly if you aggregate results centrally; hand-rolled scripts that average per-worker percentiles are a common source of quietly wrong numbers.
- **Chasing p99.9 with too small a sample.** Covered above — check sample count against the stability table before trusting anything past p99.
- **Ignoring error rate while celebrating a latency win.** The "fast because it's failing" trap — a circuit breaker or load-shedding mechanism that starts rejecting requests instantly can make your p99 chart look *better* mid-test while your success rate is cratering. Always read latency and error-rate charts side by side, same time axis.
- **Picking a percentile that doesn't match what breaks the business.** Gating a batch ETL job on p99 *latency* when the real risk is "did all 10,000 jobs finish before the 6am report deadline" — that's a throughput/completion-window SLI, not a latency percentile, and testing the wrong shape gives you a green check that doesn't protect anything.
- **Setting the numeric target without evidence.** A round number picked in a meeting ("let's say under a second") that doesn't reference current production behavior or a real business constraint will either be trivially easy to pass (useless gate) or arbitrarily strict (blocks releases for no real reason). Anchor it to data.
- **Forgetting to state where latency is measured from.** Client-observed vs. server-observed vs. real-user-monitoring can differ by 200-500ms just from network and TLS overhead. A target that doesn't name its measurement point invites an argument later about whether a run actually passed.
- **Treating max as a gate.** One noisy sample (cron job, GC pause, load-generator hiccup) shouldn't fail a whole run. Track it, don't gate on it — it's useful for spotting a specific bad actor (see the cold-Lambda example above), not for pass/fail.
- **Coordinated omission distorting the whole percentile table.** If your load generator is closed-loop (waits for a response before sending the next request), a stalled server silently causes the generator to send *fewer* requests during the stall — which means the slowest period is under-sampled exactly when it matters most, and your percentiles look better than reality. This gets its own full treatment later in the guide; for now, know that a percentile table is only as honest as the request-generation model behind it.
- **Stating a percentile target without the load level it applies at.** "p99 ≤ 1,200ms" alone can be satisfied by running the test at a trivially low request rate. Always pair the number with the sustained load level it was measured at — see the load-level table above showing how sharply p99 moves between 100 and 700 req/s on the same endpoint.
- **Blending the ramp-up phase into the steady-state percentile.** Including the first minute of a test — while connection pools are still filling, caches are cold, and JIT/warm-up effects are in play — in the same percentile calculation as the steady-state window inflates the tail with an artifact of startup, not actual capacity. Isolate a steady-state window and compute percentiles only over that slice.
- **Conflating latency percentiles with uptime "nines."** "99.9% availability" and "p99.9 latency" measure different things over different windows (time-up vs. request-speed) — see above. Writing an SLO that mixes the two vocabularies produces a target nobody can actually verify against test output.

## Terms used

- **Percentile** — the value below which a given percentage of measurements fall, e.g., p95 is the value 95% of samples are at or below.
- **Tail latency** — the slow end of the distribution (p95 and beyond); "the tail" as shorthand for "the requests that were bad."
- **SLI (Service Level Indicator)** — the specific, measured metric (e.g., p99 latency of a named endpoint, from a named measurement point).
- **SLO (Service Level Objective)** — the numeric target set for an SLI (e.g., p99 ≤ 1,200ms).
- **SLA (Service Level Agreement)** — a contractual/external commitment built on top of an SLO, usually with financial consequences for breach.
- **Error rate** — proportion of requests classified as failed, per an explicit definition (status code, timeout, or functional failure threshold).
- **Functional failure** — a request that returned a technically successful status code but was too slow or wrong to count as a real success for the user.
- **Sample size / N** — the number of measurements a percentile is computed from; too small an N makes high percentiles statistically meaningless.
- **t-digest / HDRHistogram** — streaming approximate-percentile data structures used by load-testing tools to merge latency samples across distributed workers without storing every raw value.
- **Right-skewed distribution** — a distribution with most mass near the fast end and a long stretched tail toward slow values; the shape that makes means misleading for latency data.
- **Coordinated omission** — a measurement artifact where a closed-loop load generator under-samples exactly the period when the system under test is stalled, because it waits for each response before issuing the next request.
- **Load shedding** — a system deliberately rejecting or fast-failing requests to protect itself under overload; can make latency percentiles look artificially good while error rate spikes.
- **Steady-state window** — the portion of a load test run, after ramp-up, where load has stabilized and the system's behavior reflects sustained capacity rather than startup transients; percentiles should be computed only over this window.
- **Ramp-up period** — the initial phase of a load test where request rate is climbing toward target and the system is still warming caches, filling connection pools, and JIT-compiling hot paths; excluded from steady-state percentile calculations.
- **Queueing delay** — the portion of latency spent waiting for a resource (thread, connection, lock) to become available rather than doing work; the primary reason tail percentiles grow nonlinearly as load approaches saturation.

## Going deeper

- **[[../slos-and-alerting/_index.md]]** — this lesson borrows SLI/SLO vocabulary directly from production reliability practice; that guide covers how the same percentile-based SLOs get turned into alerting policies and error budgets once a service is live, not just under a load test.
- **[[../sre-reliability-engineering/_index.md]]** — the broader discipline this lesson's SLI/SLO framing comes from; useful for how organizations set SLO targets as a cross-team negotiation, not a single engineer's guess.
- **[[../profiling-benchmarking/_index.md]]** — once a load test's percentile table flags a problem (e.g., that 3.4s p99.9 tail above), profiling is how you find *which line of code or which lock* is responsible; load testing tells you something is wrong and how often, profiling tells you where.
- **[[../distributed-systems/_index.md]]** — the fan-out math in this lesson (why a chain of N calls each at p99 compounds) is a direct consequence of distributed request patterns; that guide covers the architectural side of managing tail latency across service boundaries (hedged requests, timeouts, retry budgets).
- **[[../opentelemetry/_index.md]]** — the practical "where do these percentile numbers actually come from in production" answer; distributed tracing is how you find out *which downstream call* is causing a specific request's tail latency, complementing the load test's aggregate view.
- Next in this guide: **[[./L03-scripting-k6-gatling-locust.md]]** turns this lesson's SLI definition into an actual assertion inside a k6/Gatling/Locust script — the percentile target you just wrote becomes a `check()` or threshold that fails the test run automatically.
- Later in this guide: **[[./L07-backpressure-bends-not-breaks.md]]** and **[[./L09-continuous-performance-testing.md]]** both depend on having a real SLI table like this one — backpressure testing proves the system stays inside these numbers as load increases past the knee, and continuous performance testing is what keeps this table from silently going stale as the codebase changes underneath it.
