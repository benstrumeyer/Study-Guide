# The Three Pillars

> **Three questions, three shapes of data**: metrics ask *is something wrong*, traces ask *where*, logs ask *what exactly* — and you need all three to diagnose a real incident without guessing.

**Tier:** Beginner  ·  **Lesson handle:** A one-page three-pillars decision card for a real service: for three concrete failure scenarios, write which pillar you'd consult first/second/third and one sentence on what each would tell you.

---

## Intuition

Picture a hospital's emergency department at two in the morning.

Above the nursing station hangs a wall of monitors — one per bed. Each screen shows the same five numbers cycling in real time: heart rate, blood pressure, oxygen saturation, respiratory rate, temperature. The nurses are not reading those screens the way you read a book. They are watching for the alarm. The moment a number strays outside its range, a color changes and a sound fires. That alarm is the beginning of a question, not the answer to one. It says: *something is wrong with bed fourteen*. It does not say what or why.

That wall of monitors is **metrics**. Pre-aggregated numbers, cheap to compute and store, sampled on a clock, designed entirely for the question: is something wrong, and roughly how bad is it? You can glance across a hundred beds in two seconds. You can set thresholds. You can trend them over days. But if bed fourteen's oxygen saturation drops to 84%, the monitor does not tell you whether the patient pulled out the sensor, whether a pulmonary embolism is forming, or whether someone gave a contraindicated drug forty minutes ago. The number is a signal flare, not a diagnosis.

So the attending physician does something different. She pulls up the patient journey log — not a single number but a timeline of every department the patient moved through since admission. Triage at 22:10. Imaging at 22:45. The radiologist's reading came back at 23:12. Transport to ward at 23:40. A medication was administered at 01:15. The oxygen started dropping at 01:50. Now the physician can see the *path*. She can see that the drop happened thirty-five minutes after the medication, and that the medication came from pharmacy after a handoff between two nurses. The path shows her *where in the sequence* something went wrong. It does not yet tell her what the error was.

That patient journey log is **traces**. A record of one unit of work — one patient encounter — moving through every service and operation it touched, with a timestamp at each hop. Not an aggregate. Not a number. A specific path for a specific instance.

Finally, the physician opens the physical chart on the bedside table. There she finds the nurse's notes: "Patient reported dizziness at 01:20. Administered 10mg X as ordered. Patient allergic to X — allergy flagged in EHR but not surfaced at administration screen. O2 began declining at 01:47." The chart has the *exact* detail: the allergy, the failure mode in the software interface, the precise sequence of cause and effect. No aggregation. No sampling. The raw event as it happened, in full prose, with specifics.

That chart is **logs**. Timestamped discrete event records, carrying the specific detail that metrics and traces summarize away.

You need all three. The monitor told you *something is wrong*. The journey log told you *where in the sequence to look*. The chart told you *exactly what happened and why*. Strip out any one of them and you are guessing at the other two.

This is the architecture of observability. OpenTelemetry exists precisely to make sure these three shapes of data are produced together, share a common language, and can be walked across in a single investigation — rather than living in three unrelated tools that have never heard of each other.

---

## What's Actually Happening

### Metrics: the cheap continuous signal

A metric is a number that was computed before you asked for it. That is the key insight. When your application serves a request, it does not write a log line and wait for you to count them later. Instead, an in-memory counter increments. A histogram bucket records the latency. Every few seconds — or when scraped — those pre-aggregated values are shipped to a time-series database. By the time you open a dashboard, the math is already done.

This pre-aggregation is what makes metrics cheap. A service handling ten thousand requests per second does not need to store ten thousand data points per second. It stores a handful of numbers: total requests, total errors, and a distribution of latencies — perhaps a few hundred bytes per scrape interval. Query that metric over the last hour and the database returns a vector of numbers across time, each one already summarized, each one queryable in milliseconds.

The cost model is favorable, and that is why metrics are what you alert on and dashboard. When an SLO fires at 2 a.m., it is because a metric crossed a threshold. When an on-call engineer opens their laptop, the first screen they see is a metric dashboard. Metrics answer: *is something wrong?* and *how wrong, at what scale?*

Common metric shapes in production systems:

- **Counters** — a number that only goes up. Requests served, errors thrown, bytes written. You usually look at the rate of change (requests per second, errors per minute).
- **Gauges** — a number that can go up or down. Queue depth, memory in use, open connections. The current value is what matters.
- **Histograms and summaries** — distributions of values, typically latency. These let you compute percentiles: the p50 (median), p95, p99. A p99 latency of 800ms means one in a hundred requests takes at least 800 milliseconds.

Metrics are cheap to store and fast to query — but they are lossy by design. The aggregation that makes them cheap is the same thing that strips away the individual detail. A metric that says "error rate jumped from 0.1% to 3.4% at 14:03" is extremely useful as a starting point. It is entirely useless for telling you *which* requests failed, *which* downstream service caused it, or *what* the error message was.

### Traces: the path of one request

A trace is the record of one specific request's journey through your system. It is structured as a tree of **spans**, where each span is one named, timed unit of work. The outermost span covers the entire lifecycle of the request. Child spans cover each sub-operation: a database query, an outbound HTTP call, a message queue publish, a cache lookup.

Every span in a trace shares the same **trace_id**, a random identifier generated when the first span opens. This shared ID is what stitches spans together into a tree. Each span also carries a **parent_span_id** pointing to the span that called it, so the tree structure can be reconstructed.

What does a trace tell you that a metric cannot?

It tells you the *specific path* of a *specific instance*. When the metric says error rate jumped at 14:03, a trace of one of those failing requests shows you that the failure happened in the `payments-service.charge()` span, which was called by `checkout-api.submit()`, which was called by the user's browser. The trace shows you the latency at every hop. You can see that `checkout-api.submit()` took 1,240ms total, but `payments-service.charge()` took 1,195ms of that — the database query inside it was responsible for 1,180ms of the span's duration.

This is the question traces answer: *where is the problem in the request path?*

Traces are also the signal you use for cross-service understanding. Metrics are typically per-service. A metric tells you that `payments-service` had elevated error rates. A trace shows you that `checkout-api` was the caller, that it was retrying three times before giving up, and that the retry storm itself was worsening the problem. Metrics see the symptom per service. Traces see the causal chain across services.

One important nuance: traces are almost always **sampled** in production. Storing every span for every request at high volume is prohibitively expensive. You keep a fraction — sometimes one in a hundred, sometimes all errors plus a sample of successes. This is a deliberate tradeoff that will come back in rung 8, on sampling and cardinality. The consequence to know now: if you sample, you might not have a trace for the exact request you care about. You will have a representative one — close enough to diagnose most problems, but occasionally the specific needle in the haystack.

### Logs: the exact record

A log is a timestamped record of a discrete event. It is the oldest form of telemetry and the one most developers reach for first, because it is the most legible. You add a `console.log` or `logger.info` call when something happens, and a line appears somewhere that you can read.

What makes logs powerful is specificity. A span tells you that a database query took 480ms and failed. A log tells you *why* — the actual SQL statement, the database error message, the row it was trying to update, the constraint that was violated. A metric tells you that authentication failures jumped. A log tells you that user `u_9821` submitted a JWT with an expired `exp` field, and that the expiry was `2026-06-14T23:59:59Z`, three seconds before the server's clock said `2026-06-15T00:00:02Z` — a clock skew issue between the client and the issuer.

That level of detail is irreplaceable. You cannot put it in a metric (far too high-cardinality). You can partially capture it in a trace (span attributes carry some of it), but the full error message, the raw payload, the human-written decision note — those belong in logs.

**Structured vs. free-text logs** are a distinction that matters enormously in practice. A free-text log line like:

```
2026-06-15 14:03:41 ERROR failed to charge card for user 9821: card declined (code 51)
```

is readable but hard to aggregate. To find all card-declined errors across a million log lines, you write a regex and hope the format is consistent. A **structured log** emits the same event as key-value pairs:

```json
{
  "timestamp": "2026-06-15T14:03:41Z",
  "level": "error",
  "event": "charge.failed",
  "user_id": "u_9821",
  "decline_code": "51",
  "decline_reason": "insufficient_funds",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7"
}
```

Now you can query: `decline_code = "51" AND timestamp > 14:00`. You can count by `decline_reason`. You can join to the trace by `trace_id`. Structured logs are the difference between a searchable database of events and a text file you grep.

The fatal weakness of logs alone is volume and lack of path. A high-traffic service might emit hundreds of millions of log lines per day. Without a trace to tell you which request to look at, finding the relevant lines is like trying to find a specific conversation in a stadium by reading every word spoken by every person. Logs answer *what exactly happened* — but only after something else has told you *where to look*.

### Why they are complementary, not redundant

Here is the worked example that makes the three-pillar model concrete.

Your checkout service is having an incident. The alerting fires at 14:03. An on-call engineer gets paged.

**Step 1 — Metrics.** The engineer opens the dashboard. The error rate for `checkout-api` jumped from 0.3% to 4.1% at 14:03. Request volume is normal. Latency p99 jumped from 180ms to 1,340ms. The engineer now knows: *something is wrong, it affects about 4% of checkout requests, it started at 14:03, and it is slow*. Scope is clear. Severity is clear. They have no idea why.

**Step 2 — Traces.** The engineer pivots to the trace explorer, filters for `checkout-api` errors after 14:03, and opens one. The waterfall shows: `checkout-api.submit()` opened at time 0, called `inventory-service.reserve()` which returned in 12ms fine, then called `payments-service.charge()`. The `payments-service.charge()` span opened and then... took 1,182ms and ended with status `error`. The span has an attribute: `rpc.grpc.status_code = 14` (UNAVAILABLE). The engineer now knows: *the failure is in the payments call. Payments is timing out or returning UNAVAILABLE.* They do not yet know why payments is failing.

**Step 3 — Logs.** The engineer pivots to the log viewer, filters on `trace_id = 4bf92f3577b34da6a3ce929d0e0e4736` and `service = payments-service`. The logs appear: a connection pool log showing all 20 connections exhausted, followed by a timeout error, followed by a note that the payment processor's API endpoint began returning HTTP 503 at 14:02:57. One log line says: `upstream_provider: stripe, status: 503, message: "Rate limit exceeded, retry after 60s"`. 

The story is now complete. Stripe started rate-limiting at 14:02:57. The payments service exhausted its connection pool waiting on Stripe. Checkout requests that hit the payments call got a gRPC UNAVAILABLE response. The metrics saw the symptom. The trace located the cause to the payments call. The logs explained Stripe's rate limit.

Each signal contributed something the others could not. The metric could not say *which* downstream call failed. The trace could not say *why* Stripe was returning 503. The logs would have taken hours to find without the trace to narrow the `trace_id`. Together, they resolved the incident in minutes.

```mermaid
sequenceDiagram
    participant Eng as On-call Engineer
    participant M as Metrics Dashboard
    participant T as Trace Explorer
    participant L as Log Viewer

    Eng->>M: Check checkout-api error rate at 14:03
    M-->>Eng: Error rate 0.3% to 4.1%, p99 180ms to 1340ms
    Eng->>T: Filter checkout-api errors after 14:03
    T-->>Eng: payments-service.charge() span, 1182ms, status UNAVAILABLE
    Eng->>L: Query trace_id, service = payments-service
    L-->>Eng: Connection pool exhausted, Stripe 503 rate-limit
```
*Each pillar narrows the search before the next one is consulted — metrics scope it, traces locate it, logs explain it.*

### Each pillar's fatal weakness in isolation

**Metrics alone** leave you diagnosing by instinct. You see that something is wrong and roughly where the symptom appears, but you have no causal path and no specific detail. You end up adding more metrics hoping to triangulate the root cause — a slow game when something is on fire. Metrics cannot say *why*.

**Logs alone** are a vast undifferentiated sea. Without a trace to give you a `trace_id` to filter on, you are searching across millions of lines from dozens of services for events that are related but have no common identifier. You might find the symptom quickly in one service's logs, but tracing the causality across service boundaries requires reading and mentally stitching together separate log streams. Logs also do not naturally show you the *path* — which service called which other service in what order. They lose the cross-service causal chain.

**Traces alone** give you paths but often not the *why*. Span attributes capture some structured data, but they are not the place for full error messages, raw request payloads, or lengthy decision notes. Traces are also sampled, so the specific request you care most about might not be there. And traces say almost nothing about the resource health of the system — whether a machine is running low on memory, whether a connection pool is near capacity, whether a queue is backing up. Those are metric concerns.

### OTel's contribution: one data model, three first-class signals

Before OpenTelemetry, a common production stack looked like this: Prometheus for metrics, Jaeger or Zipkin for traces, and Elasticsearch plus some custom log shipper for logs. Each tool had its own SDK, its own wire format, its own concept of a service name, its own idea of what a timestamp looks like. Correlating across them required building glue — custom log formatters that injected trace IDs, custom label conventions that matched between metrics and tracing dashboards, manual documentation of which service name in Prometheus corresponded to which service name in Jaeger.

OpenTelemetry changes this by making all three signals first-class under a single data model. Every signal — whether a metric, a trace, or a log — carries a **Resource**, which is the set of attributes describing the entity that produced it: `service.name`, `service.version`, `deployment.environment`, and so on. The same `service.name` attribute appears on every metric, every span, and every log record from a given service. This shared identity is what makes cross-signal pivots possible.

OTel also defines a shared concept of **context**: the in-process carrier of the active trace. When a log record is emitted inside an active span, the OTel logging bridge can automatically stamp `trace_id` and `span_id` onto the log. This is not something you wire up manually. It happens because all three signals share the same context model. The trace that's active when the error is logged is the same trace that appears in the span, which is the same trace that your metric exemplars can point to. One incident, three signals, one thread of identity.

This is the practical gift OTel gives you: a single investigation instead of three parallel ones.

### The skill: knowing which pillar to reach for first

A developer who has spent most of their career writing backend code will, by reflex, grep the logs. It is the natural thing to do — logs are close to the code, readable in a terminal, immediately specific. The problem is that at scale, "grep the logs" is a strategy that works until it doesn't. When you have fifty microservices each emitting millions of lines a day, log-grepping without a trace ID is an archaeological dig.

A practitioner thinks in pillars. When an alert fires, the first question is: *what kind of question do I need to answer right now?* Is the scope unclear — do I need to know whether this is affecting a lot of requests or a few, whether it's fast or slow? Go to metrics. Is the scope known but the location unclear — I know checkout is broken, but I don't know which service in the chain is responsible? Go to traces. Is the location known and I need the specific detail of what went wrong — the exact error message, the exact input that caused the failure? Go to logs.

That instinct — reaching for the right instrument for the question you're holding — is what separates someone who resolves incidents quickly from someone who drowns in noise.

---

## The Workflow (copy this)

Use this workflow to build the lesson artifact for any service you work on.

**1. Name your service.**
Write down the name of one service you know well — something you have worked on or operate. It does not need to be complex. A checkout API, an authentication service, a data pipeline worker, a background job runner.

**2. Enumerate three concrete failure scenarios.**
These should be realistic failures that could actually happen. Not generic ("it could be slow") but specific ("the database connection pool fills up and queries queue behind it", "a third-party payment API starts returning 429s", "a malformed JWT reaches the auth middleware"). Write them down as one-sentence descriptions.

**3. For each scenario, assign pillar order.**
Decide: which pillar would you consult *first*, *second*, and *third*? Not which one has the answer — which one would you look at first to orient yourself, second to locate the problem, and third to understand the specific cause? Write the order: M→T→L, T→L→M, L→M→T, etc.

**4. Write one sentence per pillar per scenario.**
For each pillar in each scenario, complete: "This would tell me ___." Be specific. Not "it would show me the error" but "it would show me whether the failure rate is isolated to requests hitting the US-EAST pods or global."

**5. Check your work against the diagnostic questions.**
- Metrics: answers "is something wrong and at what scale?"
- Traces: answers "where in the request path did it go wrong?"
- Logs: answers "what exactly happened at that moment?"

If your sentences for each pillar don't map cleanly to one of these questions, revise.

**6. Note any gap where a pillar would fail you.**
For each scenario, note whether one of the three pillars would be insufficient on its own — and why. This surfaces where your observability coverage is thin.

---

## Produce the Artifact

Your deliverable is a one-page decision card. Use this template:

```
THREE-PILLARS DECISION CARD
Service: [Your service name]
Date: [Today's date]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SCENARIO 1: [One-sentence failure description]

  1st — [METRICS / TRACES / LOGS]
        → [One sentence: what this would tell you]

  2nd — [METRICS / TRACES / LOGS]
        → [One sentence: what this would tell you]

  3rd — [METRICS / TRACES / LOGS]
        → [One sentence: what this would tell you]

  Gap: [One sentence: where any pillar falls short]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SCENARIO 2: [One-sentence failure description]

  1st — [METRICS / TRACES / LOGS]
        → [One sentence: what this would tell you]

  2nd — [METRICS / TRACES / LOGS]
        → [One sentence: what this would tell you]

  3rd — [METRICS / TRACES / LOGS]
        → [One sentence: what this would tell you]

  Gap: [One sentence: where any pillar falls short]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SCENARIO 3: [One-sentence failure description]

  1st — [METRICS / TRACES / LOGS]
        → [One sentence: what this would tell you]

  2nd — [METRICS / TRACES / LOGS]
        → [One sentence: what this would tell you]

  3rd — [METRICS / TRACES / LOGS]
        → [One sentence: what this would tell you]

  Gap: [One sentence: where any pillar falls short]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PILLAR QUICK-REFERENCE
  Metrics  → IS something wrong? At what scale?
  Traces   → WHERE in the request path?
  Logs     → WHAT exactly happened?
```

A worked example for a checkout service:

```
THREE-PILLARS DECISION CARD
Service: checkout-api
Date: 2026-06-15

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SCENARIO 1: Payment processor begins rate-limiting our requests.

  1st — METRICS
        → Would show me that checkout error rate jumped and latency p99
          spiked, confirming this is real and affecting a measurable
          fraction of traffic.

  2nd — TRACES
        → Would show me that the slow/failed spans are all inside the
          payments-service.charge() call, ruling out inventory and auth.

  3rd — LOGS
        → Would show me the exact HTTP 429 response body from the
          processor, including the Retry-After header and the rate-limit
          tier we hit.

  Gap: If we sample traces at 1%, we might not have a trace for the
       exact request we want to inspect — we'd be looking at a
       representative failure, not the first one.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SCENARIO 2: Database connection pool exhausted under load.

  1st — METRICS
        → Would show me a spike in request latency and possibly a
          gauge metric for pool connections in use, confirming resource
          pressure.

  2nd — LOGS
        → Would show me the pool-exhausted warning events and queue
          depth from the connection pool library — the specific
          resource detail traces don't carry.

  3rd — TRACES
        → Would show me which endpoints are generating the most
          database calls, pointing to the hotspot driving pool
          exhaustion.

  Gap: Metrics alone would show latency rising but not distinguish
       pool exhaustion from a slow query — the log is essential here.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

SCENARIO 3: Malformed JWT reaching auth middleware for one user.

  1st — LOGS
        → Would show me the exact JWT validation failure: which claim
          failed, what the invalid value was, which user ID was in the
          token.

  2nd — TRACES
        → Would confirm the failure is isolated to the auth span and
          not cascading into downstream services.

  3rd — METRICS
        → Would confirm this is a low-volume anomaly (one user) rather
          than a fleet-wide auth outage, helping triage severity.

  Gap: Metrics would almost certainly show no anomaly at all at
       single-user volume — they'd be useless for detection here;
       this incident starts with a user complaint, not an alert.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PILLAR QUICK-REFERENCE
  Metrics  → IS something wrong? At what scale?
  Traces   → WHERE in the request path?
  Logs     → WHAT exactly happened?
```

---

## Pitfalls

**Pitfall 1: Defaulting to logs for everything.**
The tell: your first move in every incident is to open the log viewer and start grepping, regardless of whether you have a trace ID or any idea which service to look in. You spend twenty minutes searching before you find the relevant events.
Fix: Train the reflex. When an alert fires, open the metrics dashboard first — thirty seconds there will scope the problem (which service, what rate, since when) and give you a starting point for the trace query. Logs are the *third* destination, not the first.

**Pitfall 2: Putting high-cardinality identifiers into metrics.**
The tell: someone adds a metric label for `user_id`, `order_id`, `request_id`, or a raw URL path. The time-series count explodes to hundreds of thousands of series, queries slow to a crawl, and the metrics backend bills triple what it used to.
Fix: High-cardinality identifiers belong in traces (as span attributes) and logs (as structured fields). Metrics labels should have bounded cardinality — a handful of known values like `status_code_class` (`2xx`, `4xx`, `5xx`) rather than every raw status code, let alone every user ID. This is explored deeply at rung 8, but the intuition belongs here: the wrong thing in the wrong pillar is expensive.

**Pitfall 3: Treating the three pillars as interchangeable.**
The tell: someone argues that you don't need traces because "you can reconstruct the request path from the logs if you add a request ID to every log line." Technically true; practically a multi-hour archaeology project for every incident.
Fix: Each pillar is optimized for a different shape of question. Traces give you the causal tree structure across service boundaries efficiently, in a queryable, visualized form that logs cannot replicate without enormous investment. The redundancy is not waste — it is appropriate specialization.

**Pitfall 4: Alerting on traces.**
The tell: someone configures an alert that fires when a trace shows a span with status `error`. The alerting system samples traces at 1% and the alert misses 99% of errors. Or the alert fires on every sampled error span, generating thousands of low-value notifications.
Fix: Alert on metrics. Metrics are pre-aggregated, complete (not sampled), and designed for threshold evaluation. Use a metric counter of error events (not sampled trace spans) as the alerting signal. Traces are for investigation after the alert fires.

**Pitfall 5: Dashboards of metrics with no path to "why."**
The tell: your team has an elaborate dashboard with dozens of metric panels. When something turns red, everyone stares at it hoping another panel will explain it. Nobody knows how to get from a metric anomaly to a trace to a correlated log.
Fix: Build the cross-signal investigation workflow before you need it. Know how to: take a metric anomaly (service + time range), open the trace explorer filtered to that service and time range, find a representative failed or slow trace, pivot to correlated logs via `trace_id`. Practice this on a non-incident day so it is muscle memory when it matters.

**Pitfall 6: Ignoring logs because "we have traces."**
The tell: a team invests in distributed tracing and then stops improving their logging, on the theory that spans and attributes capture everything they need. Then a subtle bug surfaces that only shows up in the full error message or in a decision log emitted inside a conditional branch.
Fix: Traces and logs are complementary, not competitive. Invest in structured logging alongside tracing. The goal is span attributes for the key queryable fields (status codes, IDs, error kinds) and correlated structured logs for the full event detail (messages, payloads, stack traces). Both, together.

---

## Terms Used

- **Telemetry** — the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.

- **Signal** — OTel's term for a category of telemetry (logs, metrics, traces) treated as first-class under a shared data model.

- **Three pillars** — the three shapes of telemetry: metrics (is something wrong?), traces (where?), and logs (what exactly?).

- **Metric** — a cheap, pre-aggregated number tracked over time (count, rate, latency percentile, queue depth); what you alert on and dashboard.

- **Trace** — the record of a single request's journey across every service and operation it touched, represented as a tree of spans.

- **Log** — a timestamped record of a discrete event (error, decision, payload), carrying the specific detail metrics and traces summarize away.

- **Span** — the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.

- **trace_id** — the identifier shared by every span in one trace, the key that links them into a tree and joins correlated logs.

- **parent_span_id** — the field on a span pointing to the span that called it, establishing the parent-child trace tree.

- **Span attributes** — key-value pairs on a span describing the work (e.g., `http.route`, `db.statement`, `http.response.status_code`).

- **Span status** — a span's outcome marker: ok, error, or unset.

- **Structured logging** — emitting logs as key-value/JSON records with variable data in fields rather than interpolated into a message string, so they are queryable.

- **Free-text log** — a human-readable prose log line that is greppable but not reliably facetable, aggregatable, or joinable.

- **Trace–log correlation** — stamping `trace_id` and `span_id` onto every log record so you can pivot from a span to its exact logs and back.

- **Observability** — the property of being able to ask new, unanticipated questions about a system purely from the data it already emits, without shipping new code to investigate.

- **OpenTelemetry (OTel)** — the open, vendor-neutral standard, data model, and toolkit for producing telemetry, decoupling generation from the backend destination.

- **Resource** — the set of attributes describing the entity that produced telemetry (`service.name`, environment, version, host), tagged onto every signal.

- **service.name** — the standard resource attribute naming the service that emitted a signal; foundational to fleet-wide correlation.

- **Context** — the in-process carrier of the currently active span and its trace/span IDs, so new spans attach to the right parent.

- **Sampling** — keeping only a subset of traces to control telemetry volume and cost.

- **Cardinality** — the number of unique combinations of a metric's attribute values; each combination is a separate stored time series.

- **Cardinality bomb** — a metric label that is unbounded or per-request (user ID, UUID, raw URL) and explodes the series count, cost, and query time.

- **Cross-signal investigation** — the workflow of moving from a metric/SLO alert to a trace to correlated logs to reach root cause.

- **Logs bridge** — OTel's approach of routing an existing logging framework's output through the OTel pipeline so app logs flow with the other signals and carry trace context.

---

## Going Deeper

**Read:**
The official OpenTelemetry documentation has a conceptual section on signals that gives the authoritative description of metrics, traces, and logs as OTel defines them — worth reading as a complement to this lesson to see the data model terms used precisely.

**Practice:**
Take the decision card you just produced and walk through one of your scenarios in a real (or staging) environment. Pick a failure mode you can simulate — even something as simple as making a downstream HTTP dependency return 500s — and actually open your metrics dashboard, trace explorer, and log viewer in sequence. The pillar order that felt obvious on paper often surprises you when you're looking at real data.

**Reflect:**
Look at your current observability setup and ask: do the three signals share a `service.name`? Can I take a `trace_id` from a trace and filter my log viewer with it and get results? If the answer to either question is no, you have a correlation gap — and that gap is what makes incident investigation slow.

**Bridge to Rung 3:**
In this lesson, traces appeared as a concept — a tree of spans following a request. In the next lesson, you go inside the tree. What exactly is a span? What is its structure — its kind, its status, its attributes, its relationship to semantic conventions? Rung 3 is about the data model of traces in detail: the vocabulary that makes a span emitted by a Java service readable and comparable to a span emitted by a Go service, without any shared code between them. That portability is not accidental — it is the product of semantic conventions, and understanding them is what separates someone who can *read* a trace from someone who can *design* one.
