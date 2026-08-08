# Distributed Tracing Across Services
> **Follow the request, not the rumor**: trace context propagation turns "the system is slow" into "this specific span on this service is the bottleneck."

**Tier:** Intermediate  ·  **Lesson handle:** Trace one real cross-service request end to end: produce the trace waterfall, identify which span owns the latency, and write a short root-cause note linking the slow span to its service entity and the relevant log line.

---

## Intuition

Imagine a package moving through a courier network. It starts at a sender in Seattle, gets handed to a regional hub in Denver, routed to a local depot in Austin, and finally delivered to the recipient. If the package is late, you do not blame "the courier network." You look at the tracking record and see: Denver hub held it for six hours. That is the bottleneck. The tracking number ties every handoff together into one coherent story.

Distributed tracing is exactly this — but for an HTTP request traveling through your microservices. The **trace ID** is the tracking number. Each service along the route creates a **span** — a timed record of its own work. The spans know their parent (the upstream call that spawned them). When all the spans are assembled in order, you get a **waterfall**: a timeline showing which service did what, in what order, for how long.

Without tracing, you are doing courier support by asking each depot "was the package here?" and trying to mentally reconstruct the timeline. With tracing, you pull the tracking record and read it.

The key enabling technology is **trace context propagation**: when service A calls service B, it injects a few standard HTTP headers into the outbound request. Service B reads those headers, creates its own span as a child of A's span, and passes them onward. Every hop in the chain carries the same trace ID. The observability platform collects all the spans and re-assembles them into the waterfall.

---

## What's Actually Happening

### The trace data model

A **trace** is a collection of **spans** that share a `trace.id`. Every span records:

| Attribute | What it holds |
|---|---|
| `trace.id` | The globally unique identifier for this end-to-end request (128-bit hex string) |
| `id` | This span's own unique identifier |
| `parent.id` | The `id` of the span that called this one (absent on the root span) |
| `name` | A human-readable operation name (e.g., `"WebTransaction/Flask/checkout"`) |
| `duration.ms` | How long this span took |
| `timestamp` | When this span started |
| `entity.name` / `entity.guid` | Which New Relic entity (service) produced this span |
| `error` | Boolean; true if this span ended with an exception or error status |
| Custom attributes | Anything your code adds: `user.id`, `db.statement`, `http.status_code`, etc. |

Spans are stored as `Span` event records in NRDB — the same database you queried with NRQL in lesson 4. You can query them directly:

```sql
SELECT name, duration.ms, parent.id, entity.name
FROM Span
WHERE trace.id = 'abc123...'
ORDER BY timestamp ASC
```

### Trace context propagation: W3C tracecontext

The mechanism that ties spans together across process boundaries is a pair of HTTP headers defined by the W3C Trace Context specification:

**`traceparent`** — carries the trace ID and the current span's ID in a compact, fixed-length format:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
              ^  ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^ ^^
              |  trace-id (128-bit hex)            parent-span-id   flags
              version
```

**`tracestate`** — carries vendor-specific data alongside the standard fields. New Relic uses this to pass additional context (entity GUID, account ID, trust key) that lets the platform stitch spans from different accounts or different vendors into one trace.

When a New Relic APM agent (Java, Node, Python, Ruby, Go, .NET, PHP) instruments an outbound HTTP call, it automatically injects both headers. When the downstream service's agent receives the request, it reads the headers, extracts the `trace.id` and `parent-span-id`, and creates its own span as a child. No code changes required in your application — the agents handle it.

When you use OpenTelemetry instead of a New Relic agent, the OTel SDK handles the same W3C headers via its propagator API. Both paths produce the same span structure in NRDB, and the New Relic UI renders them identically. This is what "OTLP as a first-class ingestion path" means in practice.

```mermaid
sequenceDiagram
    participant Client
    participant Gateway as api-gateway<br/>(agent A)
    participant Order as order-service<br/>(agent B)
    participant DB as MySQL

    Client->>Gateway: POST /checkout
    Note over Gateway: root span created<br/>trace.id = 4bf9...4736
    Gateway->>Order: POST /orders<br/>traceparent header 00-4bf9...4736-00f0...02b7-01
    Note over Order: child span created<br/>parent.id = 00f0...02b7
    Order->>DB: SELECT * FROM orders
    DB-->>Order: rows (4501 ms)
    Order-->>Gateway: 200 OK
    Gateway-->>Client: 200 OK
```

*The `traceparent` header is the only thing that ties the child span in order-service back to the root span in api-gateway.*

### Head-based vs. tail-based sampling

Not every span from every request reaches NRDB. There are two sampling strategies:

**Standard distributed tracing (head-based sampling):** The agent decides at the start of each transaction whether to record the full trace. It targets a percentage of transactions based on throughput — dynamically adjusted so that more spans are captured during quiet periods and fewer during traffic spikes. The result is a representative sample, but interesting traces (the ones with errors or unusual latency) have no higher chance of being kept than ordinary ones.

**Infinite Tracing (tail-based sampling):** Spans are streamed in real time to a New Relic-managed edge service called the **trace observer**. The trace observer sees the complete trace before deciding what to keep, so it can prioritize traces with errors, long durations, and unusual patterns. You send it 100% of your spans; it keeps the ones that matter. This is covered in depth in lesson 10; for now, understand that it exists and that standard tracing is the default you start with.

### How the waterfall is constructed

The UI assembles the waterfall from the parent-child relationships in span data:

1. Find the root span (the one with no `parent.id`).
2. Recursively attach child spans by matching `parent.id` to `id`.
3. Lay them out on a time axis, indented by depth.
4. Color-code spans by service entity.

The result is a nested Gantt chart. The total width of the root span is the end-to-end latency. Long bars deep in the hierarchy are where time is actually being spent. Gaps between sibling spans that should be sequential may indicate network overhead or scheduling delay.

### Anomaly detection on spans

New Relic compares each span's duration against spans with the same name from the same service over approximately the last six hours. A span is flagged as **anomalous** when it is more than two standard deviations slower than its peers and its duration is more than 10% of the total trace duration. The UI highlights these spans so you do not have to visually scan the waterfall looking for the outlier.

### Logs-in-context bridge

When logs-in-context is enabled (it is on by default in modern APM agent versions), the agent enriches each log line with `trace.id` and `span.id` attributes at write time. In the trace waterfall, you can click a span and jump directly to the log lines that were emitted during that span's execution — same `trace.id`, same `span.id`. This is the click-through path from "the span is slow" to "here is what the code was doing."

---

## The Workflow (copy this)

This procedure assumes you have at least two instrumented services that call each other — the APM setup from lesson 2 — and that you have generated some live traffic.

### Step 1: Open the Distributed Tracing list view

In the New Relic UI, navigate to **APM & Services** and select the entry-point service (the one that receives traffic first — your API gateway or front-end service).

In the left sidebar, click **Distributed tracing**. You will see a list of recent traces, sorted by start time. Each row shows:
- Trace duration (total end-to-end latency)
- Number of services (entities) in the trace
- Number of spans
- Whether errors were detected
- Root span name

### Step 2: Find a trace worth investigating

Sort by **duration** (descending) to surface the slowest traces, or filter by **errors** to find any trace that ended in an error. Pick one that crosses multiple services — the service count column should be greater than one.

Click the row to open the trace detail view.

### Step 3: Read the waterfall

The trace detail page has two main sections:

**Top section — trace summary:** Shows the services involved (colored entity pills), total duration, span count, and whether the trace has errors or anomalous spans. There are filter checkboxes to show only error spans or only anomalous spans.

**Bottom section — waterfall:** Each row is a span. Rows are indented to show the call hierarchy. The horizontal bar represents the span's start time and duration relative to the trace's total duration.

Scan the waterfall for:
- The longest horizontal bars (these own the most wall-clock time)
- Spans highlighted in yellow or orange (anomalous — slower than normal for this operation)
- Spans highlighted in red (errors)
- Wide gaps between a parent span's start and its first child span (potential network/queue overhead)

### Step 4: Click a span and read its details

Click the longest or most suspicious span. A detail pane slides out on the right with:

- **Service entity name** — which service produced this span
- **Span name** — the operation (e.g., `"Datastore/statement/MySQL/orders/select"`)
- **Duration** — how long it took
- **Timestamp** — when it started
- **Error details** — stack trace if the span has an error
- **Span attributes** — all key-value pairs attached to this span, including any custom ones your code added (database query text, user ID, etc.)
- **Performance distribution histogram** — comparing this span to its historical peers

Note down: the service entity name, the span name, and the duration.

### Step 5: Navigate to the entity

In the span detail pane, click the entity name link. This takes you to the APM summary page for the service that produced the slow span. From there you can see:
- Whether this service's average response time is elevated
- Throughput changes
- Error rate
- Deployment markers that might correlate with the slowdown

This bridges from a single slow trace to the pattern: is this span always slow, or was this an outlier?

### Step 6: Jump to the correlated log line

Return to the trace waterfall. With the slow span selected, look for the **Logs** tab in the span detail pane (it appears when logs-in-context is configured). Click it to see log lines emitted during that span's execution. These log lines carry the same `trace.id` and `span.id`, so the query is exact — not a fuzzy time-range search.

Look for log lines that explain the delay: a slow query log, a lock wait warning, a retry loop message, or an external API timeout.

### Step 7: Write the root-cause note

With the evidence in hand, write a short, structured note. The template:

```
Trace ID:      <trace.id>
Total latency: <N> ms (vs. typical <M> ms)
Slow span:     <span.name> on <entity.name>
Span duration: <X> ms (anomalous: >2 SD above baseline)
Evidence:      Log line at <timestamp> — "<quoted log message>"
Hypothesis:    <one sentence: what is causing the slowness>
Next action:   <what to look at next>
```

This note is your deliverable. It transforms "the system is slow" into a falsifiable hypothesis tied to a specific span on a specific service with a specific log line as evidence.

---

## Produce the Artifact

Below is a filled-in root-cause note template. Your job is to replace every `<placeholder>` with real values from your own trace investigation.

```
=== TRACE ROOT-CAUSE NOTE ===

Trace ID:      4bf92f3577b34da6a3ce929d0e0e4736
Observed:      2026-06-13 14:22:07 UTC
Total latency: 4,812 ms   (p50 baseline: 280 ms — this is a ~17x outlier)

SLOW SPAN
  Name:     Datastore/statement/MySQL/orders/select
  Entity:   order-service (guid: abc123...)
  Duration: 4,501 ms
  Anomaly:  Yes — flagged as >2 SD above 6-hour baseline for this operation

EVIDENCE
  Log line (same trace.id + span.id):
    2026-06-13T14:22:07.841Z [WARN] order-service - slow query detected:
    SELECT * FROM orders WHERE customer_id = 8821 took 4498ms
    (lock wait timeout: innodb_lock_wait_timeout=50)

ROOT-CAUSE HYPOTHESIS
  A lock contention event in the orders MySQL table caused this SELECT to
  wait nearly 4.5 seconds for a row lock held by a concurrent UPDATE
  transaction. The issue is isolated to order-service; the upstream API
  gateway span (45 ms) and downstream notification-service span (12 ms)
  are within normal bounds.

NEXT ACTION
  - Check order-service DB connection pool for concurrent writes to same rows
  - Review recent deployment: migration ran at 14:15 UTC, may have introduced
    a long-running transaction holding locks
  - Set alert on Datastore/statement/MySQL/orders/* duration > 500 ms
```

Work through your own trace and produce a note with this level of specificity. Vague notes ("the database was slow") do not count — the span name, entity name, and a log line are required.

---

## Pitfalls

### Pitfall 1: Broken traces — spans appear in the wrong service or not at all

**Symptom:** The waterfall shows fewer services than you expect, or a span from service B appears as the root instead of a child of service A.

**Cause:** Trace context headers were not propagated. Common reasons:
- The HTTP client library used for the service-to-service call is not auto-instrumented by the agent. For example, using a low-level socket library instead of a standard HTTP client.
- An API gateway or load balancer is stripping custom headers. Some gateways strip headers they do not recognize, including `tracestate`.
- The downstream service is not instrumented at all, so the headers arrive but no span is created.

**Fix:** Verify that both services are running a current version of their APM agent (or an OTel SDK with the W3C propagator configured). Check gateway configuration for header passthrough. Use the **Missing trace data** page in New Relic (navigate to Distributed Tracing, then look for the troubleshooting link) for agent-level diagnostics.

### Pitfall 2: Blaming the wrong service because you read wall-clock time wrong

**Symptom:** You see that service C's span is 3 seconds long and conclude "service C is slow," but service C was mostly waiting for service D to respond.

**Cause:** A parent span's wall-clock duration includes all the time its children took. The parent's own work (its "self time") is the total duration minus the duration of its children. The waterfall visualizes this correctly — the parent bar spans the full range, children are nested inside it — but it is easy to mis-read.

**Fix:** Look at the span with the longest bar that has no slow children. That is where self-time is being spent. New Relic's span detail shows the span's own duration vs. its children's contribution. If a 3-second parent has a 2.9-second child, the parent's own work was only 100 ms; blame the child.

### Pitfall 3: Sampling means the bad trace may not be in NRDB

**Symptom:** A user reports a 10-second request. You search for that time period and find no matching trace, or only normal-duration traces.

**Cause:** Standard (head-based) sampling may have discarded that trace. The sampling decision is made at the start of the request, before the agent knows it will be slow.

**Fix:** For services where you need to capture every slow or erroneous trace, either:
- Enable Infinite Tracing (tail-based), which evaluates the full trace before deciding to keep it.
- Lower the sampling percentage so more traces are captured (trades cost for fidelity).
- Use the `newrelic_record_custom_event` API (or OTel span attribute) to mark high-value transactions so they are always kept — some agents support a "force trace" flag.

Check current New Relic docs for the sampling configuration options specific to your agent language.

### Pitfall 4: Logs-in-context not wiring up

**Symptom:** You click the Logs tab on a span and see no results, even though you know logs exist.

**Cause:** Either logs-in-context is not enabled for that agent, or the log forwarder is not sending logs to New Relic (only writing them to local files), or the log framework is not one the agent auto-instruments.

**Fix:** Check the agent version — modern versions (released roughly 2022 onward) enable log enrichment and forwarding by default. Confirm in the agent configuration that `application_logging.enabled = true` and `application_logging.forwarding.enabled = true`. If you are using OTel, ensure your log exporter sends to the New Relic OTLP endpoint and that `trace_id` / `span_id` fields are being populated in the log records. See the APM logs-in-context documentation for your language for the exact config keys.

### Pitfall 5: Mistaking a slow external call for a service you own

**Symptom:** You see a slow span named `"External/api.stripe.com/POST"` and start investigating your own code.

**Cause:** New Relic agents auto-instrument outbound HTTP calls to external URLs, creating "External" spans. These appear in the waterfall as children but represent third-party services you cannot instrument.

**Fix:** The External span's duration is the round-trip time to the external API, including their processing time. Your investigation pivots: check the external API's status page, look at whether this latency is new or consistent, and consider whether you need a timeout, circuit breaker, or cached response for this dependency. The span attribute `http.statusCode` will tell you whether the external API returned an error or merely took a long time.

### Pitfall 6: Trace duration limit with standard tracing

Standard distributed tracing has a limit on how long a trace can span in time before spans stop being associated. Traces that represent very long-running asynchronous workflows (batch jobs, multi-step sagas) may appear truncated. For these use cases, Infinite Tracing raises this limit significantly. Check the current New Relic documentation for the exact duration thresholds — they have changed over time and may change again.

---

## Terms Used

**Trace** — The complete record of a single end-to-end request, comprising all the spans that share a `trace.id`.

**Span** — A single timed operation within a trace. A span has a start time, a duration, a name, a `trace.id`, its own `id`, and optionally a `parent.id`. Stored as a `Span` event in NRDB.

**Root span** — The first span in a trace; has no `parent.id`. Represents the operation that initiated the entire request (e.g., the entry-point HTTP handler).

**Parent span / child span** — A parent span starts a downstream call; the child span represents the work done in response to that call. The child's `parent.id` equals the parent's `id`.

**Trace context propagation** — The mechanism by which trace identity is carried across process boundaries, typically via HTTP headers.

**W3C Trace Context** — An IETF/W3C standard (RFC) defining the `traceparent` and `tracestate` headers for interoperable trace propagation. Supported by New Relic APM agents and OpenTelemetry SDKs.

**`traceparent` header** — Carries the trace ID, the parent span ID, and trace flags in a fixed, vendor-neutral format.

**`tracestate` header** — Carries vendor-specific context alongside `traceparent`. New Relic uses it to encode entity GUIDs and account context.

**Waterfall view** — The Gantt-style timeline in the trace detail UI that shows all spans ordered by start time, indented by parent-child depth, with horizontal bars proportional to duration.

**Anomalous span** — A span that New Relic flags as significantly slower than its historical peers (more than two standard deviations above average for spans with the same name from the same service over the past ~six hours, and more than 10% of the trace's total duration).

**Head-based sampling** — A sampling strategy where the decision to record a trace is made at the start (head) of the request, before the agent knows how the trace will turn out. New Relic's standard distributed tracing uses this.

**Tail-based sampling** — A sampling strategy where the decision is made after the complete trace arrives, allowing intelligent selection of slow or erroneous traces. New Relic's Infinite Tracing uses this.

**Infinite Tracing** — New Relic's tail-based sampling product. Spans stream to a cloud-based trace observer, which applies tail sampling and forwards kept spans to NRDB.

**Trace observer** — The edge service that receives spans for Infinite Tracing, assembles complete traces, and applies tail-based sampling decisions.

**Logs-in-context** — A feature where the APM agent enriches log lines with `trace.id` and `span.id` attributes, enabling click-through navigation from a span to its correlated log lines.

**Self time** — The portion of a span's duration attributable to the span's own work, excluding the time taken by its child spans.

**External span** — A span created by the agent to represent an outbound HTTP call to a URL that is not instrumented with a New Relic or OTel agent. Named with the pattern `External/<hostname>/<method>`.

**Entity** — In New Relic's data model, any monitored thing with a unique `entity.guid` — a service, a host, a browser app, etc. Each span's `entity.name` and `entity.guid` attributes link it to the entity that produced it.

**OTLP** — OpenTelemetry Protocol. The wire format used by OTel SDKs to export spans (and metrics, and logs) to a backend. New Relic accepts OTLP directly, so OTel-instrumented services and New Relic-agent-instrumented services can appear in the same trace.

---

## Going Deeper

**Query spans directly in NRQL.** Open the query builder and run:

```sql
SELECT name, duration.ms, parent.id, entity.name
FROM Span
WHERE trace.id = 'your-trace-id-here'
ORDER BY timestamp ASC
LIMIT 100
```

This is the raw data the waterfall is drawn from. Understanding it helps you build custom dashboards and alerts on span-level data — for example, alerting when the p95 duration of a specific database span crosses a threshold.

**Understand span attribute decoration.** Your services can add custom attributes to spans using the New Relic agent API or OTel's `span.setAttribute()`. Common additions: `user.id`, `order.id`, `db.statement` (truncated query text), `http.route`. These become searchable in the distributed tracing list view (use the "Find traces where" filter) and queryable in NRQL. A span with `order.id = "ORD-9821"` lets you pull up the exact trace for a customer complaint without knowing the trace ID in advance.

**Explore the distributed tracing list filters.** The list view supports filtering by: entity name, root span name, duration range, error status, and any span attribute value. Practice using these filters on your own data — the goal is to be able to answer "show me all traces in the last hour where the checkout service was involved and the total duration exceeded 2 seconds" in under a minute.

**Read the W3C Trace Context specification** (w3c.github.io/trace-context) — not for memorization, but to understand what is in the headers and why. When something breaks at a service boundary (a proxy, an API gateway, a message queue), the spec is the ground truth for what the headers should look like and what "valid" means.

**Bridge to lesson 6:** Now that you can locate the slow span and the service that owns it, the next step is reading the log lines that were executing inside that span. Lesson 6 covers how logs-in-context is configured end-to-end — from agent configuration through log forwarding — so that the Logs tab on a span always has data, and so that a single incident investigation flows continuously from chart to trace to span to log without leaving the platform or switching to a separate logging system.
