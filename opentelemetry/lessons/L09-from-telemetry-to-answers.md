# L09 — From Telemetry to Answers

> **The whole ladder pays off here**: turning raw signal into decisions under pressure — SLIs, SLOs, burn-rate alerting, RED and USE, and the cross-signal investigation that moves from alert to root cause in minutes.

**Tier:** Expert  ·  **Lesson handle:** An SLI/SLO spec with fast-burn and slow-burn alert definitions, a RED/USE signal classification, and a written cross-signal investigation walkthrough for a real service.

---

## Intuition

A homicide detective doesn't walk into a city and start collecting facts. She doesn't knock on every door, photograph every car, transcribe every security camera in a ten-block radius, and then hope that the answer falls out of the pile. That's not how it works. She starts from the question she'll eventually have to answer under oath — *who killed this person, when, with what, and why* — and she works backward. Every piece of evidence she gathers exists to answer one of those questions or to close off a line of inquiry. Evidence that doesn't answer anything gets noted and set aside. Evidence that contradicts her working theory gets examined most carefully of all. She is instrument-forward and question-backward: the instrument (the investigation) serves the question, not the other way around.

Most telemetry practice runs in the opposite direction. Teams instrument what's easy to instrument — the libraries that auto-instrument, the things the platform emits by default, whatever the previous engineer wired up — and then they build dashboards from what's available, and they alert on thresholds that seemed reasonable at the time. The result is a city full of facts and no answer. When the pager goes off at 2 a.m., the engineer opens fifteen dashboards and tries to triangulate meaning from a field of noise. The CPU graph spiked. The latency histogram shifted. Something is happening — but *what*, and *does it matter to the user*?

Expert-level observability is the detective's inversion. You start from the questions you will need to answer under pressure: "Is this service failing users right now, and how badly? Which operation is slow? What happened to this specific request?" Every span you add, every metric you define, every log field you stamp — it earns its place by answering one of those questions. Telemetry that can't be connected to a question is decoration. And decoration, at scale, is a tax.

This lesson is about closing the loop. Everything from rungs 1 through 8 was setup. Propagation kept the trace whole. Instrumentation put meaningful attributes on spans. Structured logging stamped trace IDs onto every log record. Tail sampling kept the errors you'd need. This rung is where you use all of it: define what "the service working" means with precise mathematics, alert only when it matters, and walk from an alert to a trace to a correlated log entry — the full investigation — in minutes, not hours.

---

## What's actually happening

### The expert inversion: instrument backward from questions

The instinct at every rung below this one is additive. You learn about spans — you add spans. You learn about structured logging — you add fields. This is fine in early stages. But at expert level, the discipline reverses. The question becomes: *what will I need to know under pressure, and is the telemetry I'm emitting sufficient to answer it?*

In practice this means sitting down before you instrument and writing out the questions in plain English:

- Is the service serving users successfully right now?
- If not, is it affecting all users or a subset?
- Which operation in the request path is responsible for the elevated latency?
- What was the exact error the downstream call returned, and what input triggered it?
- Was this an isolated failure or a pattern that started N minutes ago?

Every signal you add should map to at least one of these. If it doesn't, you have a strong case to not add it, or to prune it once you find it sitting in a dashboard nobody opens.

This isn't minimalism for its own sake. Telemetry has real cost: ingestion, storage, query time, and — most insidiously — the cognitive overhead of filtering signal from noise when you're already stressed at 2 a.m. Every unnecessary metric is a series that might be cardinality-exploded by a future label, every unnecessary span is latency and payload on your hot path, every unnecessary log field is noise in the grep. The discipline of asking "what question does this answer?" is also the discipline of keeping your cost and complexity manageable.

### SLIs: a precise signal of user experience

A Service Level Indicator is the formalization of "is the service working?" into something you can measure unambiguously. The canonical form is a ratio:

```
SLI = (count of good events) / (count of valid events)
```

"Good" and "valid" are the two definitions you must write down. "Valid" is the denominator: which events count as attempts. "Good" is the numerator: which of those attempts succeeded by the user's definition.

For a request-serving service this is often:

- **Valid events:** all HTTP requests to the service that are not health-check probes, not requests from internal load-balancer monitors, and not intentionally synthetic traffic.
- **Good events:** valid requests that returned a non-5xx status code within the agreed latency threshold.

Notice the latency threshold in the "good" definition. A request that eventually returns 200 after 45 seconds has not served the user well. If your SLI doesn't include latency in the numerator definition, you can have a 100% success-rate SLI while your users are staring at a spinner. The numerator definition is where you encode actual user experience, not just "the server didn't crash."

Different services have different natural SLI shapes:

- **Availability SLI:** good = request returned non-error; valid = all requests. Simplest to implement; misses slow but nominally successful requests.
- **Latency SLI:** good = request completed within threshold T; valid = all requests. Encodes the performance dimension. You often define multiple latency SLIs at different percentile thresholds.
- **Quality SLI:** good = request returned a complete, correct response; valid = all requests. Harder to measure but relevant when partial responses exist (e.g., a search that returns results but with one index shard offline).
- **Freshness SLI:** good = data was updated within N seconds of its source; valid = all reads. Relevant for pipelines and caches where stale data is the failure mode.

The numerator and denominator both come from metrics. Usually you're counting events by attribute values — a counter keyed on `http.response.status_code` gives you the error slice, a histogram keyed on duration gives you the latency-under-threshold slice. This is why semantic conventions matter: if every service names status codes differently, your SLI calculation breaks the moment you try to standardize it across a fleet.

### SLOs: turning the SLI into a target

An SLO is a target value for an SLI over a rolling window:

```
SLO: availability SLI >= 99.9% over any rolling 30-day window
```

The window matters as much as the number. A 30-day rolling window means every minute of every day is live in your budget calculation. Yesterday's incident still costs you today. This is intentional: it creates sustained pressure to prevent recurring problems, not just to resolve acute ones.

The 99.9% choice encodes a business decision. It says: we expect to fail one request in a thousand, and we've agreed with our users (or our product team, or ourselves) that this is acceptable. The number isn't arbitrary — it comes from asking: what failure rate starts to affect user perception? What failure rate leads to customer churn, contractual penalties, or legal exposure? What failure rate is our architecture realistically capable of delivering?

Choosing an SLO that's too tight is as harmful as one that's too loose. An SLO of 99.99% for a service running on a single availability zone is a lie — the infrastructure cannot deliver it, which means the error budget will always be depleted, which means the team will always be in incident mode, which means the budget becomes meaningless noise. SLOs that nobody believes stop being used.

### Error budgets: the allowed amount of failure

The SLO implies an error budget: the complement of the target over the window.

For a 99.9% SLO over 30 days:

```
Error budget = 30 days × 24 hours × 60 minutes × (1 - 0.999)
             = 43,200 minutes × 0.001
             ≈ 43.2 minutes of total failure-equivalent allowed
```

This is a cumulative budget, not a per-incident budget. You can spend it in one 43-minute outage, or spread it as a 0.1% error rate across the whole month. The budget is a resource. Teams use it consciously: if the budget is full, you can deploy risky changes because you have room to absorb failures. If the budget is nearly empty, you slow down, freeze changes, or activate incident protocols. This is the SLO's second purpose beyond alerting — it's a negotiation lever between reliability and feature velocity.

### Burn rate: how fast you're spending the budget

Burn rate is the ratio of current error rate to the error rate that would exactly exhaust your budget by the end of the window. A burn rate of 1 means you're depleting the budget at exactly the pace that spends it evenly. A burn rate of 10 means you're spending it ten times faster — you'd exhaust a 30-day budget in 3 days.

```
burn rate = (current error rate) / (1 - SLO target)
```

If your SLO is 99.9% (0.1% allowed errors) and you're currently seeing 1% errors:

```
burn rate = 0.01 / 0.001 = 10
```

Burn rate is the bridge between the SLI measurement and the alerting threshold. You don't alert on raw error rate because raw error rate jitter is normal and meaningless. You alert on burn rate because burn rate tells you something about budget consumption — about whether the user experience is degrading at a rate that matters.

### Fast-burn and slow-burn alerting

The two-tier alert structure maps to two distinct failure patterns:

**Fast burn** is an acute problem. Something went very wrong and you're burning your monthly budget in hours. A fast-burn alert should wake someone up. The typical threshold is a burn rate that would exhaust the budget in roughly one hour — which for a 30-day budget means a burn rate around 14x (because 30 days / 1 hour ≈ 720, and you want a safety factor). You evaluate this over a short window — typically 5 minutes or 1 hour — to catch real failures quickly.

**Slow burn** is a sustained bleed. The service is degraded below its SLO, but slowly enough that it won't exhaust the budget for days or weeks. Nobody needs to be paged out of bed, but someone needs to notice, open a ticket, and fix it before it compounds. The typical threshold is a burn rate that would exhaust the budget in roughly 3 days, evaluated over a longer window (6 hours or more) to avoid reacting to transient noise.

The reason for two thresholds at two windows is a specificity tradeoff. A short window catches problems fast but is noisy — transient spikes in error rate will trigger it even if the budget impact is negligible. A long window is accurate about sustained problems but slow to catch acute ones. You need both. The fast-burn alert catches the outage; the slow-burn alert catches the quiet degradation that never crests a single threshold but steadily drains your ability to absorb real incidents.

Crucially, neither alert pages on a cause. Neither says "CPU over 80%" or "queue depth above 1000." Both say the same thing: "the user experience is degrading at a rate that consumes your budget." That framing changes how the on-call engineer interprets the alert. It's not "go look at CPU" — it's "users are having a bad experience, go find out why." The investigation starts fresh, from the user's perspective, not from a predetermined symptom. This is what separates symptom-based alerting from cause-based alerting, and it's the most important mindset shift in reliability engineering.

### RED and USE: what to measure in the first place

Before you can define SLIs, you need to know what to measure. Two complementary frameworks cover almost every service:

**RED (Rate, Errors, Duration)** is for request-driven services — anything that receives requests and returns responses. HTTP services, gRPC services, GraphQL APIs, database query handlers. The three measurements are:

- **Rate:** how many requests per second is this service handling? Rate is the throughput signal. Drops in rate can indicate upstream problems (nobody is calling you because the caller is down) or that requests are queuing and not completing.
- **Errors:** what fraction of requests is returning an error? This becomes the error numerator in your availability SLI.
- **Duration:** how long do requests take? This becomes your latency SLI. Duration is almost always measured as a histogram to preserve percentile information — you want to know the 50th, 95th, and 99th percentile latencies, not just the mean.

RED is deliberately narrow. You don't need to measure CPU, memory, or disk for a request-driven service — those are internal implementation details. If the service is handling requests successfully within its latency SLO, it doesn't matter if CPU is at 95% (it's coping) or 5% (it's idle). The user experience is what matters, and RED captures it directly.

**USE (Utilization, Saturation, Errors)** is for resources: queues, thread pools, database connection pools, CPU, memory, disk, network interfaces. Resources are not request-driven — they don't receive requests, they are consumed by requests. The three measurements are:

- **Utilization:** what fraction of the resource's capacity is being consumed right now? A connection pool at 30% utilization is healthy. A connection pool at 95% utilization is a risk.
- **Saturation:** is work piling up because the resource is full? A queue with non-zero depth when the consumer is active signals saturation. A thread pool where requests are waiting for an available thread is saturated. Saturation is the leading indicator of impending failure — it often appears before errors do.
- **Errors:** are there errors in consuming or allocating the resource? Failed connection attempts, disk write errors, OOM kill signals.

The distinction between RED and USE matters for instrumentation decisions. You apply RED to the services that serve your users (the request-driven components). You apply USE to the infrastructure those services depend on (the connections, queues, and compute they consume). Together they give you a complete picture: RED tells you whether the user experience is acceptable, USE tells you which resource constraint is the reason it isn't.

Most services need both: RED on their own request handling, and USE on the resources they depend on (their own outbound connection pools, their message queue depths, their thread pool). Knowing that your service's latency SLI is degrading (RED: Duration) and simultaneously that your downstream connection pool is at 98% utilization (USE: Utilization) is already most of a root cause.

### The cross-signal investigation: the payoff

This is what the whole ladder built toward. An alert fires. You are on call. Here is the investigation, step by step, and here is why each step works because of the earlier rungs.

```mermaid
flowchart TD
    Alert["Fast-burn alert fires:<br/>budget burning 15x normal"] --> Metrics["Scope by http.route in metrics dashboard"]
    Metrics --> Q1{"Errors concentrated<br/>in one endpoint?"}
    Q1 -->|Yes| Traces["Filter traces on that route,<br/>status = error"]
    Q1 -->|No| Broad["Investigate as a fleet-wide issue,<br/>not a single-endpoint one"]
    Traces --> Wide["Find the wide bar in the waterfall<br/>(the latency owner)"]
    Wide --> Logs["Copy trace_id, query correlated logs"]
    Logs --> Hypothesis["Root-cause hypothesis"]
```
*Each arrow is a pivot enabled by a lower rung done correctly: propagation kept the trace whole, instrumentation gave the span meaningful attributes, correlation stamped the logs.*

**Step 1 — The alert fires.** Your fast-burn alert triggers. It says: "availability SLI is burning at 15x normal rate, evaluated over the last 5 minutes." You know immediately what this means: roughly 15% of requests are failing, and if this continues, your entire monthly error budget will be gone in about two days. This is a real user impact, worth investigation now.

**Step 2 — Pivot to the metrics dashboard.** Your SLO dashboard shows the error budget burn rate and the raw availability SLI trending down. You look at the error rate broken down by endpoint — you have this because your instrumentation follows semantic conventions and uses `http.route` as a metric attribute. One endpoint is generating the bulk of the errors: `/api/recommendations`. The other endpoints are clean.

This scoping is only possible because your metrics have the right attributes. If every endpoint's errors were rolled into a single counter, you'd know something was broken but not where to look. The attribute is doing the work.

**Step 3 — Pivot to traces.** You open your trace backend and filter for traces on the `/api/recommendations` route with `span.status = error` in the last 5 minutes. You find dozens. You open one. The trace waterfall shows the request hitting your API gateway (10ms), routing to the recommendations service (8ms), which calls the user-profile service (7ms) and then the recommendations-engine service — where the span width blows out to 4,800ms before returning an error.

The span on the recommendations-engine call has `span.status = error` and an attribute `rpc.grpc.status_code` showing a timeout code. The wide bar in the waterfall and the status code together tell you: the recommendations-engine is timing out. This is the slow span.

This step worked because propagation (rung 4) kept the trace whole across three services. If the recommendations service had started a new trace instead of continuing the parent trace from the API gateway, you'd see three disconnected traces and no tree. The timeout would be invisible as a single event.

**Step 4 — Pivot to logs.** The recommendations-engine span has a `trace_id`. You copy it. You go to your log backend and filter for `trace_id = <value>`. You see the logs from the recommendations-engine for exactly this request. There's an error log: `downstream timeout calling product-catalog service after 4500ms; query: category=electronics, user_segment=new_users`. There's a stack trace. There's the exact exception type.

You now know: the recommendations-engine is timing out waiting for the product-catalog service. The query is scoped to a specific user segment. This is specific enough to act on.

This step worked because structured logging (rung 6) stamped `trace_id` onto every log record. If logs were free text without correlation IDs, you'd be grep-ing through hundreds of log lines from the recommendations-engine trying to find the one that belongs to your specific request.

**Step 5 — Form a hypothesis.** The product-catalog service is slow or down for queries in the electronics category for new-user segments. You check the product-catalog service's own RED metrics — and you see that its latency has been elevated for about 15 minutes, coinciding with when the burn rate started climbing. You also check USE metrics on the product-catalog service's database connection pool — it's at 97% utilization, with a non-zero queue depth. The saturation indicator was there before the latency spike fully materialized.

**Root cause:** the product-catalog database connection pool is exhausted, likely due to a slow query introduced in a recent deploy. The saturation signal was the leading indicator. The slow recommendations-engine calls were the downstream effect. The SLO burn was the user-visible symptom.

Total time from alert to root cause hypothesis: under 10 minutes, touching three signals in sequence, each pivot enabled by a lower rung being implemented correctly.

### Why it only works if the lower rungs were done right

The cross-signal investigation is not magic. Each step has a dependency:

- Traces stayed whole because **context propagation** (rung 4) was correctly implemented at every service boundary. One broken propagation point would have severed the trace tree at the recommendations-engine, hiding the downstream timeout.
- The trace waterfall showed the slow span because **instrumentation** (rung 5) created meaningful spans with the right kinds — client spans on outbound calls, server spans on inbound — with semantic-convention attributes like `rpc.grpc.status_code` that told you what kind of failure it was.
- The log pivot worked because **structured logging and correlation** (rung 6) stamped `trace_id` on every log record and kept the exception detail in a structured field, not buried in a free-text message.
- The error traces were present in the backend because **tail sampling** (rung 8) was configured to keep error traces, not sample them away. If you were head-sampling at 1% without a tail-sampling rule for errors, there's a 99% chance that specific failing trace was dropped.

The whole chain is a sequence. Each rung's discipline is a load-bearing pillar for the investigation capability at this rung.

### Judging telemetry's worth

The final discipline of this rung is pruning. Once you've run a few cross-signal investigations, you start to know which signals you actually reach for and which you ignore. Metrics whose dashboards nobody opens in six months. Spans on internal bookkeeping code that never appear in a trace waterfall investigation. Log fields from an old debug session that never made it into a query.

These are costs without questions. The discipline is to name them and remove them, or at minimum to document why they exist. A useful forcing question: *can I name a specific on-call investigation scenario where I would need this signal?* If the answer is no, the signal has no justified place in your instrumentation budget.

This is not a one-time audit. It's an ongoing practice: new features add new signals, old features get deprecated, and telemetry should evolve with the service. The goal is a corpus of signals where every piece has a question it answers, and the answers are the ones you need when it matters most.

---

## The workflow (copy this)

1. **Write down the questions first.** Before touching instrumentation, write out the five questions you will need to answer when this service is having a bad day. Be specific. "Is something wrong" is not a question; "which endpoint has elevated error rate, and is it affecting all users or a segment?" is.

2. **Define valid events.** Specify precisely which events count as attempts at service delivery. Exclude health checks, internal synthetic probes, and deliberately retried requests if they would double-count. Write this definition in prose, then implement it as a metric filter or label.

3. **Define good events.** Specify what "success" means from the user's perspective. For availability, this is non-error responses. For latency, this is responses under a threshold. Include both dimensions if your service has meaningful latency requirements, not just availability.

4. **Set the SLO and derive the error budget.** Choose a target percentage and a window. Calculate the total error budget the target allows. Write this down where the team can see it. Confirm with product and engineering leadership that the number reflects actual user requirements, not a guess.

5. **Specify fast-burn alert.** Choose a burn rate multiplier (e.g., 14x) that would exhaust the budget in roughly one hour. Choose a short evaluation window (5–60 minutes). Write the alert condition. Write the runbook step: "this alert means users are experiencing failures now; begin investigation immediately."

6. **Specify slow-burn alert.** Choose a burn rate multiplier that would exhaust the budget in roughly three days. Choose a longer evaluation window (several hours) to filter noise. Write the alert condition. Write the ticket trigger: "this alert means sustained degradation; investigate within one business day."

7. **Classify key signals under RED and USE.** For your own service's request handling: define Rate, Error, and Duration metrics. For each resource your service depends on (connection pools, queues, caches): define Utilization, Saturation, and Error metrics. Annotate each with the question it answers.

8. **Run a dry-run investigation.** Take a real or synthetic trace from the past week where something interesting happened. Practice the pivot sequence: alert → metric scoping → trace → correlated log. Time yourself. Identify the missing links — a missing attribute, a missing correlation stamp, a trace that was sampled away.

9. **Prune what has no question.** After the dry run, list every metric, span type, and log field your service emits. For each, write the question it answers. Anything without a question is a candidate for removal in the next sprint.

---

## Produce the artifact

The artifact for this lesson is a written SLI/SLO spec, burn-rate alert definitions, RED/USE signal classification, and a cross-signal investigation walkthrough. Here is a filled example template:

```markdown
# Observability Spec — Recommendations Service

## SLI Definition

**SLI name:** Availability

**Valid events:** All HTTP requests received by the recommendations service
that are not from the internal health-check path (/healthz, /readyz)
and not from the load-balancer synthetic monitor user-agent.

**Good events:** Valid requests that returned HTTP 2xx or 3xx within 500ms.

**Measurement:** counter(http_requests_total{status!~"5.."}) 
                 / counter(http_requests_total)
  Both counters scoped to valid events via label filter.

Note: A request returning 200 after 500ms is NOT a good event.
Latency is part of the success definition.

---

## SLO

**Target:** 99.5% over a rolling 30-day window.

**Rationale:** Internal service used by the mobile app; 99.9% is unachievable
on current infrastructure; 99.5% was agreed with product as acceptable 
given recommendation failures degrade but do not block the user journey.

**Error budget:**
  30 days × 24 h × 60 min = 43,200 total minutes
  0.5% allowed errors → 43,200 × 0.005 = 216 minutes of equivalent failure

---

## Burn-Rate Alerts

### Fast-burn (page immediately)

**Condition:** burn_rate over 5-minute window >= 14.4
  (14.4x burn exhausts budget in ~2 hours)

**Additional confirmation window:** also evaluated over 1-hour window >= 6x
  (reduces false positive from single transient spike)

**Page:** yes — PagerDuty P1 to on-call engineer
**Runbook:** users are failing now; begin cross-signal investigation;
  scope to endpoint, pivot to traces, pivot to logs

### Slow-burn (ticket)

**Condition:** burn_rate over 6-hour window >= 3x
  (3x burn exhausts budget in ~10 days)

**Page:** no — create Linear ticket P3, notify team channel
**Runbook:** sustained degradation; investigate within 24 hours;
  check for recent deploy, upstream service changes, resource saturation

---

## RED / USE Classification

### RED — Recommendations Service (request-driven)

| Signal    | Metric                            | Question it answers                              |
|-----------|-----------------------------------|--------------------------------------------------|
| Rate      | http_requests_total (per second)  | Is call volume normal? Drops signal upstream issues. |
| Errors    | http_requests_total{status=~"5.."} | Which endpoints are failing? Is it a subset?   |
| Duration  | http_request_duration_seconds     | Is latency elevated at p95/p99?                  |

### USE — Downstream Connection Pool (resource)

| Signal       | Metric                                  | Question it answers                            |
|--------------|-----------------------------------------|------------------------------------------------|
| Utilization  | db_pool_connections_active / pool_size  | Is the pool under pressure?                    |
| Saturation   | db_pool_wait_queue_depth                | Are requests queueing for a connection?        |
| Errors       | db_pool_connection_errors_total         | Are connection attempts failing?               |

---

## Cross-Signal Investigation Walkthrough

**Trigger:** Fast-burn alert fires at 14:32. Burn rate = 17x over last 5 minutes.

**Step 1 — Metric scoping (14:33):**
  SLO dashboard shows error rate at ~1.7% (vs 0.5% target).
  Break down by http.route: /api/recommendations is 100% of errors.
  Other endpoints clean.

**Step 2 — Trace pivot (14:34):**
  Filter traces: service=recommendations, http.route=/api/recommendations,
  span.status=error, last 10 minutes.
  Open first trace. Waterfall shows:
    - api-gateway server span: 12ms
    - recommendations-service server span: 4,820ms (error)
      - user-profile client span: 9ms (ok)
      - recommendations-engine client span: 4,790ms (error)
        status: DEADLINE_EXCEEDED

  The wide bar lives in the recommendations-engine call.
  Attribute rpc.grpc.status_code = DEADLINE_EXCEEDED confirms timeout.

**Step 3 — Log pivot (14:35):**
  Copy trace_id from the recommendations-engine span.
  Query log backend: trace_id = "4bf92f3577b34da6a3ce929d0e0e4736"
  Find in recommendations-engine logs:
    level=error
    trace_id=4bf92f3577b34da6a3ce929d0e0e4736
    span_id=00f067aa0ba902b7
    message="downstream timeout"
    downstream_service="product-catalog"
    elapsed_ms=4500
    query_category="electronics"
    user_segment="new_users"
    exception="io.grpc.StatusRuntimeException: DEADLINE_EXCEEDED"

**Step 4 — Hypothesis (14:36):**
  Product-catalog is slow for electronics/new_users queries.
  Check product-catalog USE metrics:
    db_pool_connections_active / pool_size = 0.97 (utilization near max)
    db_pool_wait_queue_depth = 14 (saturated)
    Elevated since 14:18 — matches when slow errors started.

**Root cause hypothesis:**
  Product-catalog database connection pool exhausted, likely from a slow
  query. Recommendations for new_users in electronics category time out
  waiting for product-catalog to respond. Pool saturation was the leading
  indicator; first visible in USE metrics at 14:18, before SLO alert at 14:32.

**Time from alert to hypothesis: 4 minutes.**
**Action:** page product-catalog on-call; roll back deploy from 14:10.
```

---

## Pitfalls

**Pitfall 1: Alerting on causes instead of symptoms.**
The tell: your alerts say "CPU over 80%," "memory over 90%," "queue depth above 500." You get paged on CPU spikes that have zero effect on user experience. You miss real incidents because the resource metric happened to stay below threshold.
Fix: move alert thresholds to SLO burn rate. Cause metrics (CPU, queue depth) are for investigation dashboards, not alert conditions. The question "is the user experience failing, and how fast?" is always the right alert.

**Pitfall 2: SLIs that don't reflect user experience.**
The tell: your SLI measures "request returned non-error" but your service's actual user promise includes latency. A 200-response after 30 seconds registers as a success in your SLI. Your SLO looks green while users are frustrated.
Fix: include latency in the good-event definition. A good event is a non-error response within an agreed latency threshold. Define the threshold from actual user experience data, not an arbitrary number.

**Pitfall 3: No defined "valid events," so the denominator is wrong.**
The tell: your SLI includes health-check probes, synthetic monitors, and load-balancer pings in the denominator. These are always successful, which inflates your SLI and makes the error budget look larger than it is. When a real incident happens, the error rate is diluted by thousands of successful health checks.
Fix: filter the denominator explicitly. Valid events are user-initiated requests for the service's purpose. Document the filter criteria and implement them as metric label selectors or recording rules.

**Pitfall 4: Paging on every blip — alert fatigue.**
The tell: your fast-burn alert fires several times a week on transient spikes that resolve on their own within minutes. Engineers start ignoring the alert, silencing it, or preemptively resolving it without investigation.
Fix: use two evaluation windows for the fast-burn alert (a short window to detect and a longer window to confirm) so a single transient spike doesn't alone trigger the page. If fatigue persists, check whether your SLO target is too tight for your infrastructure's realistic baseline.

**Pitfall 5: Collecting telemetry nobody queries.**
The tell: your service emits 200 metric series but your SLO dashboard uses 12 of them. You have spans on every internal helper function. Your logs have 40 fields but you only filter on 4.
Fix: run the quarterly audit. For each signal, name the question it answers. Signals without questions are candidates for removal. The cognitive cost and literal dollar cost of unused telemetry is real.

**Pitfall 6: Vanity dashboards disconnected from the investigation path.**
The tell: you have a beautiful dashboard with 30 panels organized by infrastructure domain (database, cache, queue, network). When an alert fires, nobody uses the dashboard because it's organized around infrastructure, not around the investigation workflow.
Fix: organize investigation dashboards around the signal pivot sequence: SLO burn rate at the top, RED breakdown by endpoint in the middle, USE metrics for key dependencies at the bottom. The dashboard should be the visual form of the investigation workflow, not a catalog of available metrics.

---

## Terms used

- **SLI (Service Level Indicator):** a precise signal of service health, usually the ratio of good events to valid events — the mathematical definition of "is it working?"
- **SLO (Service Level Objective):** the target value for an SLI over a window (e.g., 99.5% over 30 days); the threshold below which the service is failing its users by agreement.
- **Error budget:** the allowed amount of failure implied by an SLO — the complement of the target over the window, expressed as time or event count; a resource that can be spent consciously.
- **Burn rate:** the ratio of current error rate to the error rate that would exactly exhaust the budget over the window; greater than 1 means you're ahead of budget consumption pace.
- **Fast-burn / slow-burn alert:** two alerting tiers — fast-burn pages on rapid budget consumption (an acute incident), slow-burn tickets on sustained quiet degradation; both alert on symptoms, not causes.
- **RED method:** Rate, Errors, Duration — the three measurements for request-driven services that directly capture user experience.
- **USE method:** Utilization, Saturation, Errors — the three measurements for resources (pools, queues, CPU) that capture infrastructure health.
- **Cross-signal investigation:** the workflow of pivoting from a metric/SLO alert to traces of affected requests to correlated logs at the failing span, reaching root cause in minutes.
- **Trace waterfall:** the UI rendering of a trace as nested time bars; the wide bar identifies where latency lives.
- **Cardinality:** the number of unique combinations of a metric's attribute values; high-cardinality attributes on metrics explode series count and cost, but belong on spans and logs.
- **Semantic conventions:** OTel's standardized attribute names (e.g., `http.route`, `rpc.grpc.status_code`) that make telemetry consistent across services and queryable at fleet scale.
- **trace_id:** the identifier shared by all spans in one trace; the key that enables the pivot from a span to its correlated logs.
- **Tail sampling:** buffering a complete trace and keeping it based on outcome (error, slow) rather than sampling at the head; ensures error traces are available for investigation.
- **Structured logging:** emitting logs as key-value records so fields like `trace_id`, `downstream_service`, and `elapsed_ms` are queryable rather than buried in free text.
- **Span attributes:** key-value pairs on a span (e.g., `http.route`, `rpc.grpc.status_code`) that make the span's content readable and filterable without opening the logs.
- **Context propagation:** serializing the active trace across service boundaries via W3C `traceparent`/`tracestate` headers so a distributed request remains one connected trace.
- **Telemetry:** the umbrella term for the data a system emits about its own behavior — logs, metrics, and traces — treated here as evidence to be gathered in service of specific questions.
- **Observability:** the property of being able to ask new questions about a system from the data it already emits; at expert level, the discipline of instrumenting to answer those questions before they're asked under pressure.

---

## Going deeper

**Read:**
- The Google SRE Book chapters on SLOs, error budgets, and eliminating toil are the foundational text for the alerting philosophy in this lesson. The chapters are available free at sre.google/sre-book. They go deeper on error budget policy, toil measurement, and the organizational dynamics of SLO-based reliability.
- Brendan Gregg's USE method documentation (brendangregg.com) covers the resource framing in depth, with worked examples across every major resource type (CPU, memory, network, disk, queues). His systems performance work is the practical grounding for the USE half of this lesson.
- The Google SRE Workbook chapters on alerting on SLOs and on SLO implementation are the best practical treatment of multi-window burn-rate alert design.

**Practice:**
- Take a service you currently own. Write its SLI/SLO spec from scratch using the artifact template. If you discover you can't define "valid events" precisely, that's a gap in your instrumentation to fix.
- Run the investigation drill. Find a real trace from the past week where latency was elevated. Practice the pivot sequence cold — metric scope, trace open, log pivot via trace_id. Document any missing links you hit.
- Run the telemetry audit. List every metric your service emits. For each, write one sentence: "This metric answers the question: ___." Any blank is a removal candidate.

**Bridge to rung 10:** Everything in this lesson applies to one service. You can define its SLI, set its SLO, write its burn-rate alerts, classify its signals, and run its investigations fluently. The challenge at rung 10 is doing this consistently and affordably across a fleet of dozens or hundreds of services — without each team reinventing the SLI definition, without cardinality exploding the metric store, without the Collector topology buckling under the signal volume. Rung 10 is the architecture and governance layer: the shared semantic-convention contract so every team's `http.route` attribute means the same thing; the Collector topology that enforces cardinality budgets before they hit the backend; the sampling policy that keeps error traces without keeping everything; the cost model that tells you what it costs to answer the questions you've chosen to answer. The discipline you built in this lesson is the foundation. The fleet is the multiplier.
