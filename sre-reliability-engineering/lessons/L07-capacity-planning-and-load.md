# Capacity Planning & Load

> Reliability isn't just about the code being correct — it's about having enough room to absorb the load before it arrives. Capacity planning is how you get ahead of demand instead of being surprised by it; load testing is how you find your limits on your terms, in daylight, instead of discovering them at 2am when real users do.

**Tier:** Scale
**Lesson handle:** capacity-planning-and-load

## Intuition

Most outages you'll cause as a founding engineer won't be a logic bug. They'll be a system that worked fine at 50 requests per second falling over at 500 — a connection pool that ran dry, a database that started swapping, a queue that backed up faster than it drained. The code was "correct." There just wasn't enough room.

The mental model is **headroom**: the gap between what your system is using right now and what it *can* use before it degrades. A server at 30% CPU has lots of headroom. A server at 92% CPU has almost none — and the dangerous part is that the last 8% doesn't behave like the first 8%. Systems near their limit stop responding linearly. A 10% bump in traffic that used to add 10ms of latency suddenly adds 800ms, because you've crossed a threshold where requests start queuing behind each other.

Capacity planning is the discipline of answering three questions before they become emergencies:

1. **How much load can I take right now?** (current capacity)
2. **How much load is coming?** (forecast: organic growth + known spikes)
3. **What's the gap, and how do I close it before it closes on me?** (provisioning)

The through-line for this whole guide applies sharply here: reliability is *engineered, measured, and budgeted*. Capacity is the most literally-measured part of it. You don't guess whether you have headroom — you load-test until you know, and you watch saturation so you see the wall coming.

## What's actually happening

### Saturation is the signal that matters

Of the four "golden signals" (latency, traffic, errors, saturation), saturation is the one this lesson lives in. **Saturation is how full your most constrained resource is** — the resource that runs out first. For one service that's CPU. For another it's memory, or database connections, or disk IOPS, or network bandwidth, or a thread pool. The trap is watching the wrong one: your CPU graph looks calm at 40% while your database connection pool is pinned at 100% and every request is blocking waiting for a connection.

So step one of capacity planning is always: **find the bottleneck resource.** Every system has exactly one resource that gives out first under increasing load. Until you know which one it is for your critical path, you're flying blind.

### The knee

Plot latency on the Y axis and offered load (requests/sec) on the X axis. For a long stretch the line is nearly flat — latency barely moves as you add traffic. Then it bends sharply upward. That bend is **the knee**, and it's the most important number you don't currently know about your system.

```
latency
  |                              .
  |                            .
  |                          .
  |                       .
  |   ___________ ____ .   <- the knee
  |__/______________________________  load (req/s)
```

Before the knee, the system has headroom and behaves predictably. At the knee, a queue somewhere starts growing faster than it drains, and small load increases produce large latency increases — the response is nonlinear. **Your usable capacity is the load at the knee, not the load at which the system finally crashes.** Planning to run anywhere near or past the knee is planning to be paged. You want to provision so that your peak expected traffic sits comfortably to the *left* of the knee, with headroom to spare for spikes you didn't predict.

### Forecasting demand

Demand has two components, and you forecast them differently:

- **Organic growth** — the steady trend. More users sign up, existing users do more. This is gradual and you extrapolate it from your own traffic history. If traffic grew 8% month-over-month for the last six months, your default assumption is it keeps doing roughly that. The point of tracking it is that "gradual" still compounds — at 8%/month you roughly double in nine months, and the box that's at 50% today is at the knee by then.
- **Known spikes** — discrete, dated events you can see coming. A marketing campaign, a product launch, a press hit, a seasonal peak (the e-commerce Black Friday is the canonical one), a partner integration going live. These don't show up in your trend line because they haven't happened yet — you know about them from the calendar, not the metrics. The whole value of capacity planning is that these are *predictable in advance*, so being caught flat by your own launch is an unforced error.

The output of forecasting is a number: "we expect to peak at roughly X requests/sec on date Y." You compare that against your measured capacity (the knee) and you either have headroom or you have a provisioning task.

### Provisioning ahead of demand

Once you know the gap, you close it *before* the demand lands — adding capacity, removing the bottleneck, or both. The reason to do it ahead is twofold: capacity changes aren't instant (new infrastructure needs to be stood up, tested, and warmed), and scaling under live load is exactly when things break. You want the headroom in place and verified before the campaign email goes out, not scrambling while it's going out.

### Autoscaling — useful, but not magic

Autoscaling adds and removes instances automatically based on a metric (usually CPU or request rate). It's genuinely valuable for handling daily traffic cycles and modest bursts without manual intervention. But treating it as a substitute for capacity planning gets people burned, for four concrete reasons:

- **Cold starts.** New instances aren't instantly useful — they boot, warm caches, establish connections, JIT-compile. If a spike arrives faster than instances can become ready, you serve errors during the gap. Autoscaling reacts; it doesn't predict.
- **Downstream bottlenecks.** Scaling your stateless web tier from 5 to 50 instances does nothing if all 50 hammer the same single database. You've just moved the bottleneck — and possibly made it worse, because now 50 instances are fighting over the same connection pool. **Autoscaling only helps when the bottleneck is the thing that scales.**
- **Hard floors.** Some resources don't autoscale, or scale slowly — a primary database, a third-party API with a rate limit, a license-capped service. Your real ceiling is the least-scalable thing in the request path.
- **Cost.** Autoscaling can scale your bill as fast as it scales your capacity. A retry storm or a runaway query can drive scale-up that costs real money before anyone notices. Set max bounds, and alert on them.

The honest summary: autoscaling buys you elasticity for traffic you can absorb. It does not excuse you from knowing your bottleneck and load-testing your critical path.

## The workflow (copy this)

This is the loop, scaled to a founding-engineer reality — not a hyperscaler capacity org.

1. **Pick the critical path.** Not the whole system — the one user-facing flow that matters most (login, checkout, the core API call). Capacity-plan that first. → *verify:* you can name the path in one sentence.
2. **Name the likely bottleneck.** For that path, which resource gives out first — DB connections, CPU, memory, an external API quota? Form a hypothesis before testing; the test confirms or refutes it. → *verify:* you've written down "I think X runs out first because Y."
3. **Measure current capacity (load test).** Drive synthetic traffic at the path, ramping up, and watch for the knee. → *verify:* you have a number for req/sec at the knee, and you know which resource saturated.
4. **Forecast demand.** Organic trend + any known spike on the calendar. → *verify:* "expected peak ~X req/s by date Y."
5. **Compute headroom.** Capacity-at-knee minus forecast-peak. Positive with margin = fine. Thin or negative = provisioning task. → *verify:* the subtraction is written down.
6. **Provision / fix ahead of the date.** Add capacity, raise the bottleneck's ceiling, or both — then re-test to confirm the knee actually moved. → *verify:* a second load test shows a higher knee.
7. **Watch saturation continuously.** Put the bottleneck resource on a dashboard and alert before it's full, not when it's full. → *verify:* there's an alert that fires with lead time.

### Load testing, specifically

Load testing is **deliberately driving synthetic traffic at your system to find its limits before users do.** The four flavors answer different questions:

- **Load test** — sustained traffic at expected peak. *"Can we handle the load we predict?"* This is your bread and butter.
- **Stress test** — ramp past expected peak until something breaks. *"Where's the knee, and how does it fail?"* This is how you find the breaking point and check that it degrades gracefully rather than collapsing.
- **Soak test** — moderate load held for hours. *"Does anything leak or drift over time?"* Catches memory leaks, connection leaks, log-disk fill, slow resource exhaustion that a 5-minute test never surfaces.
- **Spike test** — sudden sharp jump in traffic. *"What happens when the campaign hits all at once?"* Directly tests the cold-start and autoscaling-lag failure modes above.

**What to measure during the test:** latency percentiles (p50/p95/p99 — the tail is where pain lives, not the average), error rate, throughput (req/s actually served, which stops climbing at the knee even as you offer more), and the **saturation of your hypothesized bottleneck** so you can confirm what actually ran out. Watching only latency tells you *that* it got slow; watching saturation tells you *why*.

Tooling is generic and interchangeable — there's a whole category of load generators (k6, Locust, Gatling, JMeter, Vegeta, and cloud-hosted equivalents). Pick one that speaks your protocol and that you can script the critical path in. The tool matters far less than testing the *right path* with *realistic* traffic shape (real auth, real payload sizes, realistic think-time between requests — a tight loop of identical cached requests will lie to you and report capacity you don't have).

A ramping load test against the checkout path, in k6:

```javascript
import http from 'k6/http';

export const options = {
  stages: [
    { duration: '2m', target: 100 },  // ramp to expected peak
    { duration: '5m', target: 100 },  // hold, watch for the knee
    { duration: '2m', target: 0 },    // ramp down
  ],
};

export default function () {
  http.get('https://staging.example.com/api/checkout', {
    headers: { Authorization: `Bearer ${__ENV.TEST_TOKEN}` },
  });
}
```

One safety note: load-test against a staging/pre-prod environment that mirrors production, or against production only with deliberate care and a kill switch. A stress test *is* a self-inflicted incident; run it on purpose, not by accident.

## Produce the artifact

Pick **one** system you own or are building. Produce a short capacity note — half a page is plenty:

1. **The critical path** — one sentence naming the single user-facing flow that matters most.
2. **The likely first bottleneck** — name the one resource you believe gives out first under load, and one sentence on why (e.g., "Postgres connection pool — every request holds a connection for the duration, and the pool is capped at 100").
3. **A load test design for that path** — which test type(s) you'd run, how you'd ramp, what realistic traffic looks like (auth, payload, think-time), the four metrics you'd watch (latency percentiles, error rate, throughput, bottleneck saturation), and the one number you're trying to learn: the load at the knee.

That's it. The exercise isn't to run the test today — it's to prove you can locate your own bottleneck and design a test that would find the knee. That skill is the founding-engineer version of capacity planning.

## Pitfalls

- **Watching the wrong saturation metric.** CPU looks calm while connections/memory/IOPS is the thing actually pinned. Always tie saturation to the *measured* bottleneck, not the convenient one.
- **Confusing breaking point with capacity.** Your usable capacity is the knee, not the crash. Planning to the crash means living past the knee, which means living in pages.
- **Averages hiding the tail.** A healthy p50 with a p99 of 4 seconds means a real slice of users are suffering. Capacity decisions live in the tail.
- **Treating autoscaling as a plan.** It reacts, it doesn't predict, and it only helps the resource that scales. Cold starts and downstream limits eat you alive on spikes.
- **Unrealistic load tests.** Tight loops of identical cached requests report fantasy capacity. No auth, uniform tiny payloads, zero think-time — none of that is your real traffic.
- **Forecasting only organic growth.** The launch/campaign/seasonal spike is the one that takes you down precisely because it's not in your trend line. It's on the calendar — use it.
- **Forgetting saturation burns the error budget.** This is the tie-back: when you cross the knee, latency and errors spike, and that consumed reliability comes straight out of your [error budget](./L02-slis-slos-error-budgets.md). Saturation isn't a separate concern from your SLOs — it's one of the fastest ways to burn them. Capacity planning *is* error-budget protection.

## Terms used

See the [dictionary](../dictionary.md) for: headroom, saturation, the knee, golden signals, load/stress/soak/spike test, latency percentiles (p50/p95/p99), throughput, autoscaling, cold start, organic growth, provisioning, error budget.

## Going deeper

- The mechanics of *why* a path saturates — slow queries, N+1s, connection-pool sizing, caching, where the milliseconds actually go — are a deep-dive of their own. See the [Backend Performance](../../backend-performance/_index.md) sibling guide; capacity planning tells you you're out of room, performance work tells you how to get more of it without buying it.
- Saturation as an alerting signal — alerting *before* the resource is full, with enough lead time to act — is covered in [SLOs & Alerting](../../slos-and-alerting/_index.md).
- The infrastructure layer where autoscaling, pod resource limits, and horizontal scaling actually get configured lives in the [Kubernetes](../../kubernetes/_index.md) sibling guide.
- Next rung: once you've planned for the load you expect, [Designing for Failure](./L08-designing-for-failure.md) covers what happens when something downstream gives out anyway — because capacity planning assumes the dependencies stay up, and they won't.
