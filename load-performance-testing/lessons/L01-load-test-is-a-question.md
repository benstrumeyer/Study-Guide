# L01 — A Load Test Is a Question, Not a Vibe

## Intuition

Most load testing dies one of two deaths. Either nobody runs it, because "we'll get to it," or someone runs it and it produces a graph that nobody trusts, because nobody agreed in advance what the graph was supposed to prove. The second death is worse, because it looks like rigor. A team spins up k6, points 500 virtual users at staging for ten minutes, gets a screenshot with a green checkmark, and ships. Three weeks later the checkout service falls over during a flash sale, and the postmortem includes the sentence "we load tested this."

They did run a tool. They did not run a test. A test has a hypothesis, a method chosen to falsify that hypothesis, and a result that can actually fail. What they ran was a vibe check — apply pressure, see if anything visibly catches fire, call it done. Vibe checks catch total collapse. They do not catch the gap between "handles 500 concurrent hammer-requests for ten minutes" and "handles Black Friday's actual arrival pattern of bursty, mixed-endpoint, human-paced traffic for six hours."

The fix is a discipline borrowed straight from the scientific method, and it costs almost nothing: before you touch the tool, write down the claim you're testing, in a sentence that could turn out to be false. "The checkout API sustains 300 req/s at p99 < 400ms with zero 5xx errors." That sentence is a hypothesis. It has a pass condition and a fail condition. Everything downstream — which tool, what traffic shape, how long, what you measure — falls out of that one sentence. Skip the sentence and you don't have a load test; you have activity that resembles one.

This lesson is about building the reflex to ask "what question am I answering, and which of the four canonical test types answers it" before opening a laptop.

## What's actually happening

**A load test is a falsifiable question.** Software engineering borrowed "unit test" and "integration test" as words, but performance testing borrowed the actual epistemics of a scientific experiment. A hypothesis names a system, a workload, and a threshold: "System X, under workload Y, will keep metric Z on the right side of threshold T." If you can't state that sentence, you don't know what you're testing, and — critically — you don't know when to stop. Teams that skip this step run tests forever, staring at dashboards, waiting for a feeling of confidence that never arrives, because there's no defined finish line.

The corollary: if your hypothesis can't fail, it isn't one. "Let's see how the system performs under load" is not falsifiable — any result satisfies it. "The system will hold p95 latency under 250ms at 1,000 req/s" can fail, cleanly, in front of everyone. That's the bar.

**The taxonomy answers different questions, not the same question harder.** This is the part junior-to-mid engineers get backwards most often: they think stress testing is "load testing but bigger," and soak testing is "load testing but longer." Wrong axis. Each test type interrogates a different failure mode, and running the wrong one gives you a confident, irrelevant answer.

| Test type | The question it answers | What it varies | What it catches |
|---|---|---|---|
| **Load test** | Can the system handle *expected* production traffic within SLA? | Sustained load near/at expected peak, realistic duration (15–60 min) | SLA violations at known, planned scale |
| **Stress test** | Where does the system break, and how does it fail? | Load ramped up past expected peak until something gives | The bottleneck resource, the failure mode, whether degradation is graceful or a cliff |
| **Soak test** (endurance) | Does the system degrade over time even under *normal* load? | Load held constant at/near expected peak, duration extended to hours | Memory leaks, connection pool exhaustion, disk fill, log rotation failures, slow clock/counter drift |
| **Spike test** | Can the system survive and recover from a sudden, extreme burst? | Load jumps abruptly from baseline to many multiples, then drops | Autoscaling lag, thundering herd, cold-cache stampede, queue backlog drain time |

Four different instruments, four different diseases they're built to detect. A load test run for six hours doesn't become a soak test just because it's long — soak tests specifically hunt for *time-dependent* degradation (a leak that adds 2MB/hour is invisible in 20 minutes and catastrophic in 20 hours). A stress test run at exactly expected peak doesn't become a load test — stress tests specifically want to go *past* the SLA-relevant range to find the knee (see L05). Confusing these is the single most common reason a "clean" load test result gets contradicted by a real incident: the team asked the wrong question and got a correct-but-useless answer.

**Throughput, latency, and error rate are three separate needles, and you need all three.** A system can look "fine" on any one of them while failing badly on another:

- **Throughput** (req/s, or business-relevant units like orders/min) tells you volume handled. A system pushing 2,000 req/s looks impressive until you learn 40% of those are failing fast with 500s — high throughput, useless throughput.
- **Latency** (usually reported as percentiles, not averages — see L02) tells you how long each unit of work takes. A system can sustain throughput while p99 latency creeps from 100ms to 4 seconds; throughput alone won't show you that, because failed-slow requests still count if they eventually return 200.
- **Error rate** tells you correctness under pressure. A system can hold flat latency and flat throughput while quietly shedding 5% of requests as 503s — a capacity-planning team eyeballing only the latency graph would miss it entirely.

The three only tell the truth together. A results dashboard that reports one of these and calls it "the load test results" is reporting a third of the story. Your hypothesis sentence should name a threshold for at least latency and error rate, and usually throughput too — "sustains 300 req/s, p99 < 400ms, error rate < 0.1%" is a real target; "handles the load" is not.

**Why a flat hammer lies.** The most common technical mistake in this whole discipline: generating load as N virtual users each firing requests back-to-back as fast as possible, no pauses, uniform endpoint mix, uniform payload size. This is a "flat hammer" — constant, uniform, closed-loop pressure. It is trivial to configure (most tools default to it) and it produces numbers that feel authoritative. It is also almost never how real traffic looks, for three separate reasons that compound:

1. **No think time.** Real users pause between requests — reading a page, filling a form, deciding. A flat hammer with 500 VUs and zero think time can generate the *effective* request rate of 50,000 real users, because real users spend most of their session idle. Your test now measures a workload that will never occur, and the number it produces (say, "handles 500 concurrent users") is not comparable to "500 concurrent users" in a product-analytics dashboard, which counts idle sessions too.
2. **No traffic shape.** Real traffic isn't 100% GET /product/:id. It's a mix — browse, search, add-to-cart, checkout, with different weights, different payload sizes, different cache-hit rates. A flat hammer against one endpoint tells you about that endpoint's isolated ceiling, not the system's behavior when the database connection pool is being fought over by five endpoints simultaneously, which is what actually happens at 2pm on a Tuesday.
3. **Closed-loop coordinated omission.** This is the sharpest lie, covered in depth in L04, but the shape of it: in a closed-loop generator, each virtual user waits for response N before sending request N+1. If the system stalls for 5 seconds, a closed-loop generator simply sends fewer requests during the stall — it never records "a request that would have been sent during the stall and would have waited 5 seconds." The exact measurements that would show the worst latency are the ones silently never taken. Your p99 comes back looking great, because the tool structurally can't ask about the moment things were bad.

A flat hammer isn't wrong to run — it has a real, narrow use (finding a single endpoint's raw ceiling, or a quick smoke check). It's wrong to run *instead of* a shaped test and then present the result as "the load test." The lie isn't in the tool; it's in mistaking a synthetic, closed-loop, uniform stress pattern for a stand-in for production reality.

## The workflow

1. **Name the system under test precisely.** Not "the backend" — "the `/checkout` and `/payment` endpoints behind the API gateway, including the Postgres connection pool and the Stripe webhook callback path." Vague scope produces vague hypotheses.

2. **Write the hypothesis sentence before opening any tool.** Format: "[System] under [workload description] will keep [metric] [comparator] [threshold], with [secondary metric] [comparator] [threshold]." Example: "The order-service API sustains 250 req/s of realistic checkout-mix traffic for 30 minutes with p99 latency under 500ms and error rate under 0.5%."

3. **Pick the test type that matches the real-world trigger.** Ask: is this a pre-release gate against a known target (→ load test)? Is this "we genuinely don't know our ceiling" (→ stress test)? Is this "something feels like it degrades over hours" (→ soak test)? Is this "a specific date/event will cause a sudden jump" (→ spike test)? Don't default to load test out of habit — the trigger tells you the type.

```mermaid
flowchart TD
    A["What triggered this test request?"] --> B{"Pre-release gate against<br/>a known target?"}
    B -->|Yes| C["Load test"]
    B -->|No| D{"Ceiling genuinely unknown?"}
    D -->|Yes| E["Stress test"]
    D -->|No| F{"Vague sense of<br/>slowness over hours?"}
    F -->|Yes| G["Soak test"]
    F -->|No| H{"Sudden, predictable<br/>traffic burst?"}
    H -->|Yes| I["Spike test"]
```

*The trigger, not tool familiarity, picks the test type.*

4. **Define the traffic shape before the tool config.** What's the endpoint mix (weighted by real analytics if you have them)? What's realistic think time between actions? What's the payload/data distribution (don't hit the same cached product ID a million times if real traffic hits 40,000 distinct SKUs)? This step happens on paper or in a spreadsheet, not in k6 syntax, so it survives a tool swap.

5. **Choose the tool for the job, not out of habit** (full treatment in L03) — but at minimum confirm it supports open-model / arrival-rate load generation if you need to avoid coordinated omission (L04), and that it can express your traffic mix without contortions.

6. **Run it, but define stop conditions in advance.** What ends the test? Hypothesis threshold breached (fail, stop, investigate)? Fixed duration reached (pass)? A safety abort condition (e.g., error rate > 20%, kill it — L08)? Write these down before pressing start, not while staring at a live dashboard rationalizing "just five more minutes."

7. **Compare result to hypothesis, not to vibes.** The output is a pass/fail against the sentence from step 2, plus the supporting data (throughput/latency/error-rate curves) that explains *why*. "It felt fine" is not a result. "p99 was 620ms against a 500ms threshold — fail, driven by DB connection pool saturation at 220 req/s" is a result.

## Produce the artifact

Build a one-page **test-type decision card** — something a teammate can glance at when they say "we should load test this" and actually pick the right instrument. Four real scenarios, each mapped to a test type and a one-sentence question.

---

### Load / Stress / Soak / Spike — Decision Card

| # | Scenario | Test type | The question this test answers |
|---|---|---|---|
| 1 | A new checkout flow is going out next Tuesday. Product wants a go/no-go before the release. | **Load test** | "Does the checkout flow hold p99 < 500ms and error rate < 0.5% at our known expected peak of 300 req/s, sustained for a realistic 30-minute window?" |
| 2 | Nobody actually knows how much traffic the search service can take before it falls over — there's no number in any doc. | **Stress test** | "As we ramp traffic past today's peak, at what request rate does the search service's latency or error rate break SLA, which resource saturates first, and does it degrade gracefully or fall off a cliff?" |
| 3 | On-call has a hunch that the recommendation service gets slower "later in the day" — nothing acute, just a vague drift, never reproduced in a 10-minute smoke test. | **Soak test** | "Held at a normal, expected load for 8+ hours, does any latency, memory, connection-pool, or error-rate metric drift upward over time instead of staying flat?" |
| 4 | Marketing is launching a timed email blast to 2M subscribers at 9:00am sharp — everyone clicks in the same 90 seconds. | **Spike test** | "When traffic jumps from baseline to 40x within seconds, does the system autoscale and recover within our target window, or does it queue-backlog, thundering-herd the cache, or fall over entirely — and how long does recovery actually take once the spike subsides?" |

**Rule of thumb for picking the row:** ask *what triggered this test request* — a calendar date and known target (load), an unknown ceiling (stress), a vague "it feels slow eventually" (soak), or a sudden predictable burst (spike). The trigger, not the tool you're most comfortable in, picks the test type.

---

Save this as a literal one-pager (print-fit, no scrolling) pinned wherever your team files performance-test requests — a wiki page, a PR template, a Slack canvas. The goal is that the *next* person who says "let's load test it" reads four rows and one sentence, and picks correctly before opening a terminal.

## Pitfalls

- **Running a load test when you meant a stress test.** You confirm the system handles expected peak, ship confidently, and have zero idea where the actual ceiling is — so the first real answer to "how much headroom do we have" arrives during an incident.
- **Calling a 20-minute test a "soak test."** Leaks and connection-pool exhaustion are time-dependent phenomena; a short run at any load level structurally cannot observe them. If duration isn't in hours, it isn't soaking.
- **No hypothesis sentence, so no stop condition.** The team runs the tool, watches a dashboard, and declares success based on a feeling ("looks stable") rather than a threshold. Ask them the pass/fail line after the fact and you get a shrug.
- **Reporting throughput alone as "the results."** A dashboard showing req/s climbing smoothly, with no latency percentiles or error-rate overlay, hides exactly the failure modes (slow degradation, silent error shedding) the test exists to catch.
- **Flat-hammer traffic presented as representative.** Uniform endpoint, zero think time, closed-loop generation — the resulting numbers describe a workload that will never occur in production, then get quoted in a capacity-planning doc as if they described reality.
- **Mixing test types mid-run and drawing conclusions from both halves as one test.** E.g., ramping load past the load-test target "just to see" turns your load test into an unplanned, uncontrolled stress test — fine to do, but say so, and don't report the peak throughput number as your validated load-test result.
- **Treating a passed load test as a permanent fact.** Traffic mix, dependency latencies, and deploy footprint all drift. A load test result has a shelf life (see L09's discussion of regression tracking); "we load tested this in Q1" is not evidence about Q3.

## Terms used

- **Hypothesis (in this context)** — a single falsifiable sentence naming the system, the workload, the metric, and the pass/fail threshold, written before the test runs.
- **Load test** — validates the system meets SLA at *expected* production traffic.
- **Stress test** — deliberately exceeds expected traffic to find the breaking point and observe the failure mode.
- **Soak test (endurance test)** — holds normal-to-peak load for an extended duration (hours+) to surface time-dependent degradation.
- **Spike test** — applies a sudden, sharp jump in load to validate resilience and recovery time, distinct from a gradual ramp.
- **Throughput** — the rate of work the system completes, typically requests/second or a business unit like orders/minute.
- **Latency** — time from request sent to response received; reported as percentiles (p50/p95/p99), not averages (see L02).
- **Error rate** — the proportion of requests that fail (non-2xx, timeout, connection refused) under the applied load.
- **Flat hammer** — a load-generation pattern with no think time, uniform endpoint/payload mix, and closed-loop request pacing; produces synthetic, non-representative traffic.
- **Closed-loop generation** — a load generator that waits for each response before issuing the next request per virtual user; source of coordinated omission (L04).
- **Open-model / arrival-rate generation** — a load generator that issues requests at a fixed schedule regardless of response timing, more representative of independent real users.
- **Traffic shape** — the combination of endpoint mix, arrival pattern, think time, and payload distribution that defines how realistic a test's generated load is.

## Going deeper

- L02 goes deep on why the metrics in this lesson's "throughput vs latency vs error rate" section must be read as percentiles, and how SLIs turn a percentile into a pass/fail gate.
- L03 covers choosing k6, Gatling, or Locust once you know which test type and traffic shape you need to express.
- L04 is the full technical anatomy of coordinated omission and traffic-shape realism — the mechanics behind "why a flat hammer lies," including how to detect it in your own results.
- L05 covers the ramped methodology for actually running a stress test to find the knee referenced in scenario #2 of the decision card.
- L06 covers soak and spike test design in depth — the mechanics behind scenarios #3 and #4.
- Cross-cutting: `../sre-reliability-engineering/_index.md` for how these test results feed error budgets; `../slos-and-alerting/_index.md` for where the thresholds in your hypothesis sentence should come from (your actual SLOs, not a guess); `../testing-strategy/_index.md` for where performance testing sits relative to unit/integration/E2E in an overall test pyramid.
