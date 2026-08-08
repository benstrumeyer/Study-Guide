---
title: "New Relic — Observability Platform: CONCEPTS Ladder"
tags: [new-relic, observability, APM, NRQL, MELT, distributed-tracing, study-guide]
---

# New Relic — Observability Platform: CONCEPTS Ladder

New Relic is a cloud-based observability platform that collects telemetry from your applications, infrastructure, browsers, and pipelines, stores it in a purpose-built database called NRDB, and lets you query, visualize, and alert on all of it through a single UI and query language. It is not just a metrics dashboard bolted onto a log viewer — it is designed around the idea that production systems are only understandable when signals from every layer can be correlated in a shared data model. This ladder climbs from first principles of observability all the way to designing a cost-governed, sampling-aware observability architecture for a fleet of services.

---

## 1. [Beginner] What Observability Is and Where New Relic Fits

**Cluster:** Monitoring vs. observability; the platform shape (agents collect, NRDB stores, UI queries); accounts, the data-ingest + per-user consumption model at a high level; what an agent actually does; the difference between a dashboard and an alert.

Old-school monitoring tells you whether a pre-defined metric crossed a threshold; observability lets you ask arbitrary questions about system state from the outside, using the data your system emits. New Relic's architecture has three moving parts: **collection** (language agents, the infrastructure agent, browser scripts, OTLP receivers, or custom APIs that pull telemetry from your systems), **NRDB** (New Relic Database, a columnar time-series store that accepts all telemetry types), and the **UI / API layer** (where you write NRQL queries, build dashboards, and define alerts). Accounts are the top-level billing and access boundary; within an account all telemetry lives in NRDB and is queryable together. Pricing is consumption-based: you pay for the gigabytes of data you ingest each month plus per-seat charges for full-platform users (check current docs for exact tiers — figures change). A **dashboard** is a collection of charts that answer standing questions at a glance; an **alert** actively watches a NRQL signal and notifies you when it crosses a threshold. You cannot usefully alert on what you haven't instrumented, which is why instrumentation always comes first.

**Handle:** Write a one-page plain-English map of New Relic: name the three moving parts (collection → NRDB → UI), explain in your own words why observability differs from old-school metric dashboards, and list which of your systems you'd instrument first and why.

---

## 2. [Beginner] Your First APM Agent and the Entity Model

**Cluster:** Installing a language APM agent; auto-instrumentation of web frameworks and DB/HTTP calls; the entity concept (services, hosts, applications) and entity explorer; golden signals (latency, throughput, error rate) and Apdex; transactions and transaction traces; the summary page. OpenTelemetry/OTLP as the modern alternative path to a proprietary agent.

A New Relic APM agent is a library you add to your application that hooks into your web framework, database drivers, and HTTP clients at startup, recording every request as a **transaction** and every nested operation as a timed segment. Once data is flowing, your service appears as an **entity** in New Relic — a named, monitored thing with a stable GUID that links it to related data across the platform. The **entity explorer** is the hub for navigating all your entities. The **summary page** for a service shows the three golden signals — **latency** (response time percentiles), **throughput** (requests per minute), and **error rate** — plus **Apdex**, a user-satisfaction score derived from how many requests fell within your target response time. Slow requests are captured as **transaction traces**, waterfall views of every segment in a single request. OpenTelemetry (via OTLP) is the vendor-neutral alternative: send OTLP data to New Relic's OTLP endpoint and your service appears as an APM entity with the same golden-signals UI — no proprietary agent required.

**Handle:** Instrument one real service (agent or OTLP), get it appearing as an entity, and produce an annotated screenshot tour explaining its golden signals, Apdex score, and slowest transaction in plain language a non-engineer could follow.

---

## 3. [Novice] The Data Model: MELT, Attributes, and NRDB

**Cluster:** The four telemetry types — Metrics, Events, Logs, Traces (MELT) — and how each is stored as records with attributes (key-value pairs) in NRDB. Event types/data partitions vs. the dimensional Metric type; spans as trace records; why everything reduces to "rows with attributes you can query." Default vs. custom attributes; where agent data actually lands.

Everything New Relic stores is a row in NRDB with a timestamp and a set of **attributes** (key-value pairs). The four telemetry types — **Metrics**, **Events**, **Logs**, **Traces** — differ in their semantic shape and storage, not in the underlying idea. **Events** are discrete records that land in named **event types** (e.g., `Transaction`, `SystemSample`, `NrAiIncident`); you query them with `FROM <EventType>`. **Metrics** use the dimensional `Metric` event type and are stored as gauge, count, summary, or distribution; querying them requires `FROM Metric` with specialized functions. **Logs** land in the `Log` event type with a `message` attribute plus any parsed fields. **Trace spans** land in `Span` records with parent/child relationships and trace/span ID attributes. Agents populate dozens of **default attributes** (host name, app name, HTTP method, status code) automatically; you add **custom attributes** to carry domain context (user tier, feature flag, tenant ID). Understanding which event type a data source writes to is the prerequisite for every NRQL query you will ever write.

**Handle:** Produce a reference table mapping each of your instrumented data sources to its MELT type and the NRDB event or metric name it writes to, plus the five attributes you'll most often filter on — verified by finding each in the data explorer.

A `Transaction` event row, stripped to its essentials, looks like this — a timestamp plus flat key-value attributes, nothing more exotic:

```json
{
  "eventType": "Transaction",
  "timestamp": 1749825600123,
  "appName": "checkout-service",
  "name": "WebTransaction/Uri/api/checkout",
  "duration": 0.842,
  "httpResponseCode": "200",
  "error": false,
  "entityGuid": "MzYxMDzY2fEFQTXxBUFBMSUNBVElPTnw0NTY3"
}
```

*A single NRDB row: same shape regardless of whether it started life as a metric, an event, a log, or a span.*

---

## 4. [Novice] NRQL: Querying the Whole Platform

**Cluster:** NRQL structure (`SELECT … FROM <eventType> WHERE … SINCE …`); aggregation functions (`count`, `average`, `percentile`, `rate`, `uniqueCount`); `FACET` to group; `TIMESERIES` to plot over time; `SINCE`/`UNTIL` time windows; querying the `Metric` type vs. event types (`FROM Metric` with timeslice functions). Reading the query result as the same shape that powers charts and alerts.

NRQL (New Relic Query Language) is a SQL-flavored language for reading data out of NRDB. Every query starts with `SELECT <aggregation> FROM <eventType> WHERE <filters> SINCE <time>`. Core aggregations: `count(*)` counts rows, `average(duration)` averages a numeric attribute, `percentile(duration, 95)` gives the p95, `rate(count(*), 1 minute)` normalizes to a per-minute rate, `uniqueCount(userId)` counts distinct values. Add `FACET host` to split results by a dimension; add `TIMESERIES` to plot the aggregation over time as a line chart rather than a single number. `SINCE 1 day ago` and `UNTIL 1 hour ago` control the time window. Querying the `Metric` type is slightly different: `FROM Metric SELECT average(http.server.duration) WHERE …` — NRDB automatically resolves the right rollup for the window size. Every chart you see in New Relic's UI is a stored NRQL query; every alert condition is also a NRQL query with a threshold applied, so mastering NRQL is the master key to the whole platform.

**Handle:** Write five NRQL queries against your own data that answer concrete questions (e.g., "p95 latency by endpoint over 24h," "error count faceted by host"), each using a different function or clause, and explain what each row of output means.

---

## 5. [Intermediate] Distributed Tracing Across Services

**Cluster:** Spans, traces, parent/child relationships, and trace context propagation (W3C tracecontext); how a single request becomes a trace spanning multiple entities; the trace waterfall UI; correlating a slow trace back to a span, an entity, and a log; span attributes; how APM agents and OTLP both emit spans into the same trace view.

A **trace** is the record of a single request's journey across every service it touched. It is a tree of **spans**: each span has a `traceId` (shared across the whole tree), a `spanId` (its own identifier), and a `parentId` (pointing to the span that called it). When a New Relic APM agent or OTLP-instrumented service makes an outbound HTTP call, it injects **W3C tracecontext** headers (`traceparent` / `tracestate`) so the downstream service can continue the same trace — this is **context propagation**. The resulting **trace waterfall** in the New Relic UI shows every span from every service laid out chronologically; a wide bar that starts late is where the latency lives. Spans carry attributes (HTTP method, DB query, error message) so you can pivot from a span to its entity (which service owns it) and from there to correlated logs sharing the same `trace.id`. Both proprietary APM agents and OTLP pipelines produce spans that land in the same `Span` event type in NRDB and appear together in the same trace waterfall.

**Handle:** Trace one real cross-service request end to end: produce the trace waterfall, identify which span owns the latency, and write a short root-cause note linking the slow span to its service entity and the relevant log line.

---

## 6. [Intermediate] Log Management and Logs-in-Context

**Cluster:** Forwarding logs (agent log forwarding, infrastructure agent, OTLP, or APIs); parsing and attributes; querying logs with NRQL; logs-in-context — linking logs to traces/spans and entities via shared identifiers (`trace.id`, `span.id`, `entity.guid`); pivoting from a chart or trace straight to the relevant logs; obfuscation/parsing rules.

New Relic APM agents can forward logs directly from your application process — the agent decorates every log line with `trace.id`, `span.id`, `entity.guid`, and `entity.name` before shipping, creating the **logs-in-context** linkage that lets you jump from a trace span to the exact log lines emitted during that span's execution. You can also forward logs via the infrastructure agent, OTLP, third-party log shippers (Fluent Bit, Logstash), or the Log API. All logs land in the `Log` event type in NRDB and are queryable with NRQL: `FROM Log SELECT * WHERE trace.id = '…' SINCE 1 hour ago`. **Parsing rules** extract attributes from unstructured log messages (e.g., parse an HTTP status code out of an NGINX access log line) so they become filterable dimensions. **Obfuscation rules** hash or mask sensitive fields before data is stored — New Relic applies some automatic scrubbing (credit card number patterns), but you must define custom rules for any domain-specific PII. The practical payoff is a debugging workflow that starts at a latency chart, pivots to the slow trace, and lands on the exact log line explaining why — without switching tools.

**Handle:** Forward logs from one service, confirm they're correlated (open a trace and jump to its logs, or filter logs by `trace.id`), and write a debugging walkthrough that starts at a latency spike and ends at the exact log line explaining it.

---

## 7. [Advanced] Dashboards That Answer Real Questions

**Cluster:** Composing dashboards from NRQL-backed widgets; choosing chart types for the question; template variables/filters for reusable dashboards; billboard/threshold widgets vs. time series; designing a dashboard around a question rather than a pile of metrics; sharing and as-code dashboard definitions.

Every widget on a New Relic dashboard is a NRQL query rendered as a chart type chosen for the question: a **time series** chart shows how a signal evolves; a **billboard** shows a single current value with optional color-coded thresholds (green/yellow/red); a **pie or bar chart** works for proportional breakdowns; a **table** exposes raw rows. The discipline is to design each dashboard around a **single stakeholder question** — "is the checkout flow healthy right now?" — and ensure every widget answers a sub-question of that, not just "here are some numbers." **Template variables** make dashboards reusable: a variable bound to `FACET environment` or a specific attribute lets the viewer filter the whole dashboard without rebuilding queries. Dashboards can be shared via permalink or exported as JSON (the "as-code" path), enabling version control and programmatic creation via the NerdGraph API. A dashboard nobody trusts because it's full of unexplained widgets is worse than no dashboard at all — label every widget with a plain-English title that is the question it answers.

**Handle:** Build one dashboard that answers a specific stakeholder question using at least one faceted time series, one threshold billboard widget, and a template variable — then write the one-sentence question each widget answers.

---

## 8. [Advanced] Frontend (RUM) and Infrastructure Monitoring

**Cluster:** Browser/RUM monitoring — Core Web Vitals (LCP, INP, CLS), page views, JS errors, session traces, and session replay; the infrastructure agent for hosts/containers; Kubernetes monitoring (including the OTel path); cloud integrations (AWS/Azure/GCP); stitching frontend → backend → host into one full-stack view via entities and tracing.

New Relic Browser monitoring injects a JavaScript agent into your pages that reports **Real User Monitoring (RUM)** data: page load timing, **Core Web Vitals** (Largest Contentful Paint, Interaction to Next Paint, Cumulative Layout Shift), JavaScript errors, Ajax call timing, and session traces that replay the user's sequence of interactions. **Session Replay** records a DOM reconstruction of user sessions and links it to the Core Web Vitals data for visual root-cause analysis. On the infrastructure side, the **infrastructure agent** runs on hosts and reports CPU, memory, disk, network, and process metrics, plus inventory data; it can also forward logs. Kubernetes monitoring extends this to pods and clusters, with a dedicated integration (and an OTel-based path using the New Relic OTel collector) for container-level metrics, logs, and events. Cloud provider integrations (AWS CloudWatch, Azure Monitor, GCP) pull managed-service metrics via polling or streaming. The payoff of all three layers together is a **full-stack correlation**: a real user experiencing a slow LCP can be traced through the browser agent → APM trace → the host or pod where the service ran — all linked by the entity model and shared `trace.id`.

**Handle:** Instrument the browser side of one app and one host or cluster it runs on, then produce a full-stack narrative: a real-user Core Web Vitals problem traced down through the backend service to the infrastructure resource behind it.

---

## 9. [Expert] Alerts, Service Levels, and Error Budgets

**Cluster:** NRQL alert conditions; static vs. baseline vs. anomaly thresholds; signal handling with `FACET` (many signals per condition), gaps/loss-of-signal, evaluation windows and aggregation; policies, workflows, and notification destinations; reducing noise; Service Levels (SLI/SLO) defined from NRQL, error budgets, and burn-rate thinking.

Every New Relic alert condition is a NRQL query that runs on a schedule; when the result crosses a threshold, an **incident** opens. **Static** thresholds fire when a value exceeds a fixed number. **Baseline** (anomaly) thresholds use historical data to compute a dynamic expected range — the condition fires when the signal deviates beyond a configurable number of standard deviations, making it useful for signals with natural seasonality. Adding `FACET host` to an alert condition creates one signal per host from a single condition, reducing maintenance overhead. **Loss-of-signal** settings let you decide whether a gap in data (a service going dark) should open an incident or be treated as expected. Conditions roll up into **policies**, which route to **workflows** that fan out to notification **destinations** (Slack, PagerDuty, OpsGenie, email). **Service Levels** in New Relic let you define an SLI as a NRQL ratio query (good events ÷ valid events), set an SLO target and time window, and track the resulting **error budget** in real time. The platform surfaces **burn-rate alerts** — fast-burn (you'll exhaust the budget in hours) and slow-burn (a quieter but sustained bleed) — so you page on meaningful budget consumption, not raw metric fluctuation. The goal is alerts humans trust: narrow conditions, justified thresholds, environment filters, and a clear escalation path.

**Handle:** Define one SLO (with its SLI as a NRQL query) for a real service, then create a multi-signal alert condition that pages on meaningful budget burn — and write a short justification for the threshold/window choices and how you kept it from being noisy.

---

## 10. [Master] Sampling, Cardinality, Cost, and Observability Architecture

**Cluster:** Head-based vs. tail-based sampling and Infinite Tracing; controlling ingest with drop/parsing rules and attribute pruning; high-cardinality attributes and their effect on metric cost and query performance; the consumption model (ingest GB + per-user, Data Plus retention tiers — check current docs for exact figures); data governance, what to keep vs. sample vs. drop; designing a platform-wide observability strategy that stays affordable and answerable at scale.

By default New Relic APM agents use **head-based sampling** — the decision to keep or drop a trace is made at the start of the request, before you know whether it will be slow or error-prone. **Infinite Tracing** is New Relic's tail-based complement: you stream 100% of spans to a New Relic-managed **trace observer** (an AWS-hosted edge service), which buffers the full trace and applies tail-based sampling — keeping slow, erroring, and anomalous traces and dropping routine ones — before forwarding the keepers to NRDB. Infinite Tracing earns its cost only when you have high-volume, mostly-healthy traffic where head-based sampling would regularly discard the interesting traces. **High-cardinality attributes** (user IDs, request UUIDs) stored as dimensional metric labels multiply the number of unique time series and can drive up metric cardinality costs; New Relic enforces a per-account cardinality budget (check current docs for limits — they have changed and are configurable with add-ons). **Drop rules** (via NerdGraph or Pipeline Control cloud rules) let you discard entire event types, specific attribute values, or unwanted records before they count against your ingest quota — a critical cost-control lever. The **Data Plus** tier adds extended retention, higher query performance, FedRAMP/HIPAA compliance, and enhanced export capabilities over the standard tier (verify current feature list and pricing in the docs — this area changes). A mature observability architecture treats instrumentation, sampling, and retention as explicit engineering decisions: what you instrument (and with what fidelity), how aggressively you sample routine traces, which high-cardinality attributes you prune before ingest, and how long different signal types need to be retained.

**Handle:** Write an observability architecture decision record for a multi-service system: what you instrument, sampling strategy (and where tail-based Infinite Tracing earns its cost), which high-cardinality attributes you keep vs. drop, retention tiers, and an ingest-cost estimate — with explicit "verify against current pricing docs" callouts for every number.

---
