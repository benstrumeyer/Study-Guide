---
title: New Relic Observability Platform — Dictionary
tags: [new-relic, observability, glossary, reference]
---

# New Relic Observability Platform — Dictionary

Exhaustive, alphabetically sorted glossary of New Relic terms of art. Each entry is a plain-language definition of 1–3 sentences with a brief example where it clarifies the concept. Precise numeric limits and pricing figures are not hardcoded here — check [docs.newrelic.com](https://docs.newrelic.com) for current values, as they change with product releases.

---

## A

**Agent (APM agent)**
A language-specific library you install inside your application process that automatically collects telemetry (metrics, traces, logs) and ships it to New Relic. Agents exist for Java, .NET, Node.js, Python, Ruby, PHP, Go, and others. The agent wraps framework internals so that web transactions, database calls, and external HTTP requests are instrumented without manual code changes.

**Alert condition**
The rule that defines when New Relic should open an incident. A condition specifies a NRQL query, an evaluation window, and one or more thresholds (static or baseline); when the query result crosses the threshold for long enough, an incident is created. Conditions live inside alert policies and can target any NRDB data type.

**Alert policy**
A named container that groups one or more alert conditions and controls how incidents within it are aggregated into issues. The policy's issue-creation preference (one issue per policy, per condition, or per entity) determines how noisy or consolidated your notification stream is.

**Anomaly detection**
A threshold mode in which New Relic trains a seasonal model on historical data for a signal and raises an incident when live values deviate significantly from the predicted band. The model adapts over time and supports automatic or custom seasonality settings, reducing false positives caused by predictable traffic patterns (e.g., nightly traffic dips).

**Apdex (Application Performance Index)**
An open industry standard that converts raw response-time samples into a satisfaction score between 0 (worst) and 1 (best). You set a target response time T; requests faster than T count as Satisfied, requests between T and 4T count as Tolerating, and anything slower counts as Frustrated. The formula is `(Satisfied + 0.5 × Tolerating) / Total`. New Relic displays Apdex on the APM summary page by default.

**APM (Application Performance Monitoring)**
The New Relic product area that monitors the internals of running application services — transactions, errors, database calls, external calls, and JVM/CLR metrics — via a language-level agent. APM surfaces the golden signals for each service and links to distributed traces, logs, and infrastructure data from a unified service entity.

**Attribute**
A key-value pair attached to any piece of telemetry (event, span, log, or metric data point) that provides dimensional context. Examples: `http.method = "GET"`, `db.statement = "SELECT ..."`, `host.name = "web-01"`. Attributes are queryable in NRQL and drive FACET clauses.

**Auto-instrumentation**
The ability of a New Relic agent or an OpenTelemetry SDK to instrument framework and library calls automatically at startup, without requiring manual `startSpan`/`endSpan` calls in application code. Java and .NET agents achieve this via bytecode manipulation; Node.js and Python agents patch module exports at require/import time.

---

## B

**Baseline alert**
An alert condition that uses an anomaly-detection model as its threshold rather than a fixed number. Instead of "alert when error rate > 5 %", a baseline alert says "alert when error rate is more than N standard deviations above the predicted value." This adapts automatically to seasonal and growth trends.

**Billboard widget**
A dashboard widget that displays a single aggregated NRQL value (e.g., current error rate) in large text, optionally with traffic-light coloring based on warning and critical thresholds. Useful for at-a-glance status boards.

**Burn rate**
In service-level management, the speed at which an error budget is being consumed relative to the rate that would exactly exhaust it by the end of the SLO window. A burn rate of 1.0 means you are consuming the budget at exactly the sustainable pace; a burn rate of 10 means you will exhaust it in 1/10th of the remaining window and should page someone.

---

## C

**Cardinality**
The number of unique attribute-value combinations observed for a given dimensional metric within a measurement period (typically one day). High cardinality — for example, a metric tagged with a unique `request_id` — can strain query performance and hit per-account cardinality limits. New Relic enforces cardinality caps per metric name and per account; you can inspect cardinality with `FROM Metric SELECT cardinality(metric.name) SINCE today RAW`.

**CLS (Cumulative Layout Shift)**
One of Google's Core Web Vitals. Measures the total unexpected visual shift of page elements during the lifespan of a page load. A low CLS (ideally < 0.1) indicates a visually stable experience; high CLS is often caused by images or ads without reserved dimensions.

**Cloud integrations**
Polling-based or push-based connectors that pull inventory and metric data from cloud provider APIs (AWS CloudWatch, Azure Monitor, GCP Cloud Monitoring) into NRDB without requiring an agent on each cloud resource. Examples: AWS Lambda integration, Azure App Service integration, GCP Kubernetes Engine integration. Data arrives as infrastructure entities in the entity explorer.

**Consumption-based pricing**
New Relic's primary billing model, which charges for two dimensions: data ingested (GB/month) and user seats by type (Full Platform, Core, or Basic). There are no per-host or per-APM-agent fees. A free tier includes a monthly GB allowance and one free Full Platform user; check current pricing at newrelic.com/pricing.

**Core Web Vitals (CWV)**
Three Google-defined browser performance metrics that New Relic's Browser agent collects via the Real User Monitoring pipeline: LCP (largest contentful paint), INP (interaction to next paint, which replaced FID), and CLS (cumulative layout shift). New Relic surfaces CWV on the Browser summary page and links them to session replays for visual diagnosis.

---

## D

**Dashboard**
A collection of widgets (charts, billboards, tables, markdowns) that visualize NRQL query results, arranged in a grid layout. Dashboards can be private, account-scoped, or shared via public links. Template variables allow a single dashboard to filter across services, environments, or time ranges dynamically.

**Dashboard widget**
A single chart panel within a dashboard. Widget types include line, area, bar, pie, table, billboard, heatmap, histogram, and JSON. Each widget is backed by one or more NRQL queries.

**Data explorer**
The New Relic UI surface (under "Query your data" or the metrics/events explorer) that lets you browse event types, metric names, and their available attributes without writing NRQL from scratch. You select an event type, a function, and optional facets from dropdowns, and the explorer generates and runs the query.

**Data ingest (GB)**
The primary billing unit in New Relic's consumption model: the compressed, normalized volume of telemetry written to NRDB per calendar month. Ingest includes all MELT data types. You can inspect current ingest by account and source in the Data Management Hub.

**Data Management Hub**
The New Relic UI section (under Administration) where you can view ingestion volume by data source, set ingest budgets, configure drop rules (or Pipeline Control rules), and manage data partitions. It is the primary cost-control interface.

**Data Plus**
An optional higher-tier data storage add-on (priced per GB above the standard rate) that unlocks extended retention for most data types, higher query concurrency and longer query timeouts, FedRAMP and HIPAA compliance eligibility, log obfuscation, and streaming/historical data export capabilities. Check docs.newrelic.com for current GB pricing and exact retention periods.

**Data retention**
How long telemetry is stored in NRDB before being purged. Retention periods differ by data type and plan tier: standard plans offer shorter retention for metrics and events, while Data Plus extends retention significantly. Extended retention is also purchasable as an add-on for specific data types.

**Dimensional metric**
A metric data point stored in the `Metric` event type with arbitrary key-value attribute pairs (dimensions) that allow slicing and dicing at query time. Contrast with APM "metric timeslice" data, which is pre-aggregated and less flexible. Dimensional metrics come from the Metric API, OTel, cloud integrations, and the infrastructure agent.

**Distributed tracing**
The practice of tracking a request's path across multiple services by propagating a shared trace context (trace ID + span ID) through every hop. New Relic's distributed tracing UI stitches spans from all participating services into a single waterfall view so you can see where latency accumulates and where errors originate across service boundaries.

**Drop rules**
Configuration that tells New Relic's ingest pipeline to discard matching data before it is written to NRDB, reducing cost and noise. You can drop entire events/logs, drop specific attributes from matching records, or (with Pipeline Control, the newer replacement) apply gateway-level filtering before data leaves your network. As of mid-2025, NRQL drop rules in the Logs UI are being replaced by Pipeline Control rules and are expected to reach end of life in mid-2026 — confirm the current migration timeline in the docs.

---

## E

**Entity**
Any monitored thing New Relic knows about — a service, host, container, browser app, mobile app, Lambda function, dashboard, workload, etc. Entities have a globally unique GUID, carry tags, report golden signals, and participate in the entity relationship graph. The entity model is the conceptual backbone of the New Relic platform.

**Entity explorer**
The New Relic UI page (also called the "Explorer" or accessed via the left nav "All entities") that lists every entity visible to your account, filterable by type, tag, health status, and alert state. It is the starting point for navigating from a platform-wide view down to a single service or host.

**Entity relationship**
A directed edge in New Relic's entity graph, describing how two entities are connected (e.g., a service calls another service, a pod runs on a node, an app is deployed on a host). Relationships power service maps and workload dependency views, and are now directly queryable via NRQL against NRDB.

**Error budget**
The fraction of requests (or time) within an SLO window that is permitted to fail while still meeting the SLO. If your SLO is 99.9% availability over 30 days, your error budget is 0.1% of total requests (or ~43 minutes of downtime). When the budget is exhausted, reliability work takes precedence over new feature development.

**Error rate**
The percentage (or raw count) of requests or transactions that result in an error within a given time window. In APM, New Relic tracks HTTP 4xx/5xx status codes and unhandled exceptions as errors. Alert conditions on error rate are one of the most common reliability signals.

**Event**
A discrete, timestamped, schema-less record written to NRDB. Events have a required `eventType` field and any number of attribute key-value pairs. APM transactions, page views, alert incidents, and custom business events are all stored as events. Events are the most flexible MELT data type and the most common target of NRQL queries.

**Event type**
The name of the table-like collection within NRDB where a set of events is stored — analogous to a SQL table name. Examples: `Transaction`, `PageView`, `SystemSample`, `Log`, `NrAiIncident`. You reference event types in NRQL with `FROM EventType SELECT ...`.

---

## F

**FACET**
A NRQL clause that groups query results by one or more attribute values, equivalent to SQL's `GROUP BY`. Example: `SELECT count(*) FROM Transaction FACET appName` returns a row per application. `FACET` can accept multiple attributes (`FACET host, statusCode`) and is the primary way to break metrics down by dimension in dashboards.

**Full Platform user**
A New Relic user seat type with access to all platform capabilities including APM, dashboards, alerts, and query tools. Contrasted with Core users (limited to certain observability features) and Basic users (free, read-only access to dashboards). Billing for Full Platform users is per seat per month; check current pricing at newrelic.com/pricing.

---

## G

**Golden signals**
The four metrics Google's SRE book identifies as sufficient to monitor any service: latency (how long requests take), traffic (how much demand the system is handling), errors (the rate of failing requests), and saturation (how "full" the service is). New Relic's APM summary page surfaces these four signals by default for every instrumented service.

---

## H

**Head-based sampling**
A distributed tracing sampling strategy in which the decision to record a trace is made at the very start of a request (the "head"), before any downstream spans are collected. The decision propagates with the trace context so all services either record or drop their spans consistently. Head-based sampling is simple and low-overhead but cannot bias toward interesting traces (errors, slow outliers) because the outcome is unknown at decision time.

---

## I

**INP (Interaction to Next Paint)**
One of Google's Core Web Vitals (replaced FID in 2024). Measures the latency from a user's interaction (click, tap, keyboard input) to the next visual frame the browser paints in response. A low INP (ideally < 200 ms) indicates a responsive UI.

**Infinite Tracing**
New Relic's tail-based sampling solution for distributed tracing. You send 100% of spans to a New Relic-hosted trace observer endpoint (AWS-based); the observer buffers and analyzes complete traces, then retains the most relevant ones (errors, outliers, a representative sample of normal traces) and discards the rest. Infinite Tracing removes the need to pre-configure sampling rates and is especially useful for high-volume, microservices-heavy environments.

**Infrastructure agent**
A lightweight daemon installed on hosts (Linux, Windows, macOS) that collects CPU, memory, disk, network, and process metrics; discovers running services; and forwards logs. It is the foundation of New Relic's infrastructure monitoring and reports data as `SystemSample`, `ProcessSample`, `NetworkSample`, and related event types.

---

## K

**Kubernetes monitoring**
New Relic's set of integrations for Kubernetes clusters, deployed via the `nri-bundle` Helm chart. Components include the `nrk8s-kubelet` DaemonSet (per-node metrics), `nrk8s-ksm` (kube-state-metrics scraping), `nrk8s-controlplane` (control-plane metrics), the Prometheus agent, and a Logs plugin. The integration creates entities for clusters, namespaces, nodes, pods, containers, and deployments, all navigable in the entity explorer.

---

## L

**Latency**
The time elapsed between a request being received and the response being sent, typically measured in milliseconds. In New Relic APM, latency is surfaced as percentiles (p50, p95, p99) on the transaction overview page. High tail latency (p99) often indicates intermittent resource contention or slow database queries.

**LCP (Largest Contentful Paint)**
One of Google's Core Web Vitals. Measures the time from page navigation start until the largest visible content element (image or text block) is rendered. A good LCP is under 2.5 seconds. New Relic's Browser agent reports LCP per page view and aggregates it in the Core Web Vitals dashboard.

**Log forwarding**
The process of routing log streams from agents, sidecar containers, or third-party forwarders (Fluentd, Fluent Bit, Logstash, the infrastructure agent's log forwarder, AWS FireLens, etc.) to New Relic's Log API for ingest and storage in NRDB. New Relic supports many forwarder plugins and integrations out of the box.

**Logs-in-context**
A feature that automatically decorates application logs with trace metadata (trace ID, span ID, entity GUID) emitted by the APM agent, then correlates those logs with the corresponding APM transaction and distributed trace in the UI. When you click into a slow transaction trace, related log lines appear inline without a separate log search.

**Loss of signal**
An alert condition setting that fires an incident (or closes existing incidents) when no data has arrived for a signal within a configurable time window. Useful for detecting when an agent stops reporting, a service goes completely dark, or a critical cron job fails to emit its heartbeat metric.

---

## M

**MELT**
The four primary telemetry data types in modern observability, and in New Relic specifically: **M**etrics, **E**vents, **L**ogs, and **T**races. Each has a distinct shape and query path in NRDB, but all four are queryable via NRQL and can be correlated through shared entity GUIDs and trace/span IDs.

---

## N

**NerdGraph**
New Relic's GraphQL API for programmatic access to platform data and configuration — creating alert conditions, configuring Infinite Tracing, managing workloads, running NRQL queries, and more. NerdGraph is the primary API surface for automation and is accessible at `api.newrelic.com/graphql`.

**NRDB (New Relic Database)**
The proprietary, horizontally scalable time-series and event store that powers the entire New Relic platform. NRDB ingests hundreds of billions of data points per day across all customer accounts, stores all MELT telemetry, and serves sub-second query results via NRQL. It is purpose-built for high-cardinality, high-throughput observability workloads.

**NRQL (New Relic Query Language)**
New Relic's SQL-like query language for interrogating NRDB. Pronounced "nerkel." Core syntax: `SELECT function(attribute) FROM EventType WHERE filters FACET dimensions SINCE time UNTIL time TIMESERIES`. NRQL is the engine behind every chart, alert condition, and dashboard widget in the platform.

---

## O

**Observability**
The property of a system that allows its internal state to be inferred from its external outputs (telemetry). A system is "observable" when engineers can ask arbitrary new questions about its behavior without deploying new instrumentation. New Relic's platform is designed to make complex distributed systems observable through unified MELT data, rich querying, and cross-signal correlation.

**OpenTelemetry (OTel)**
A vendor-neutral CNCF open standard providing APIs, SDKs, and tooling for generating and collecting telemetry (traces, metrics, logs). New Relic is a major OTel contributor and accepts OTel data via the OTLP protocol at its native ingest endpoint. OTel data from any language or framework is normalized into the New Relic entity model and surfaces in APM, distributed tracing, and dashboards.

**OTLP (OpenTelemetry Protocol)**
The wire protocol defined by the OpenTelemetry project for transmitting telemetry between SDK, collector, and backend. OTLP supports gRPC and HTTP/protobuf transports. New Relic's OTLP endpoint (`otlp.nr-data.net`) accepts traces, metrics, and logs over OTLP/HTTP (recommended) or OTLP/gRPC, authenticated via a New Relic license key in the `api-key` header.

---

## P

**Parsing rules**
Configuration that tells New Relic's log ingest pipeline how to extract structured attributes from unstructured log message strings. Rules can use Grok patterns (built-in or custom) or JSON parsing. For example, a Grok rule can parse `"2024-01-01 ERROR user=alice msg=timeout"` into attributes `level="ERROR"`, `user="alice"`, `msg="timeout"` so they become NRQL-queryable dimensions.

**Percentile**
A NRQL aggregate function (`percentile(attribute, 50, 95, 99)`) that returns the value below which N% of samples fall. Percentiles (especially p95 and p99) are the standard way to measure tail latency without the distortion caused by averaging across wildly different response times.

**Pipeline Control**
New Relic's newer data-management layer (introduced to replace NRQL drop rules in the Logs UI) that allows data filtering, transformation, and routing at both a cloud gateway level and within New Relic's ingest pipeline. Pipeline gateway rules execute before data leaves your network; pipeline cloud rules execute during ingest. See the Data Management Hub for configuration.

---

## R

**Real User Monitoring (RUM)**
The practice of instrumenting actual end-user browsers or mobile apps to collect performance data from real sessions, as opposed to synthetic probes. New Relic's Browser agent (a JavaScript snippet) and Mobile agent implement RUM, reporting page load times, Core Web Vitals, JavaScript errors, AJAX call timing, and session replay data.

---

## S

**Service level (SLI / SLO)**
A **Service Level Indicator (SLI)** is the specific metric you use to measure reliability (e.g., "the ratio of successful requests to total requests"). A **Service Level Objective (SLO)** is the target value for that indicator over a rolling time window (e.g., "99.9% of requests succeed over a 28-day window"). New Relic's Service Level Management UI lets you define SLIs on any NRDB event, attach them to entities, track error budget burn rate, and alert when burn rate is too high.

**Session replay**
A Browser monitoring feature that captures a pixel-accurate, privacy-masked re-rendering of a user's browser session, including DOM mutations, mouse movements, clicks, and scroll events. Engineers can watch session replays linked directly from Core Web Vitals or JavaScript error records to understand exactly what a real user experienced.

**SINCE / UNTIL**
NRQL time-range clauses that define the start and end of the query window. `SINCE 1 hour ago` means "from 1 hour ago to now." `SINCE '2024-01-01' UNTIL '2024-01-31'` queries a fixed calendar range. Time math operators (`ago`, `day ago`, `week ago`) and absolute timestamps are both supported.

**Span**
A single named, timed operation within a distributed trace — for example, one HTTP call, one database query, or one function execution. Spans carry a trace ID (shared across all spans in a request), a span ID (unique to this operation), a parent span ID (linking to the caller), a start time, duration, status, and attributes. Spans are stored in NRDB and queried via the `Span` event type.

**Static threshold**
An alert condition threshold expressed as a fixed numeric value (e.g., "alert when error rate exceeds 5% for at least 5 minutes"). Contrasted with baseline/anomaly thresholds, which are dynamic. Static thresholds are simple and predictable but require manual tuning as system behavior changes.

---

## T

**Tail-based sampling**
A distributed tracing sampling strategy where the decision to keep or discard a trace is deferred until the complete trace (all spans) has been collected, enabling intelligent selection of interesting traces — errors, slow outliers, traces from specific users — rather than random sampling. New Relic implements tail-based sampling via Infinite Tracing and its trace observer. The OTel Collector's tail sampling processor can also be used before data reaches New Relic.

**Telemetry**
The automated collection and transmission of observability data — metrics, events, logs, and traces — from running systems to a central platform. In New Relic, telemetry is emitted by agents, OTel SDKs, cloud integrations, and custom API calls, then stored in NRDB.

**Template variable**
A dashboard-level filter that lets users select a value (e.g., a specific environment, service name, or region) from a dropdown, which then substitutes into the NRQL queries of all linked widgets on the dashboard. Template variables avoid the need to create separate dashboards per environment.

**Throughput**
The volume of work a service is processing per unit time, typically measured in requests per minute (rpm) or transactions per minute (tpm). Throughput is one of the four golden signals and is displayed prominently on the APM summary page. A sudden drop in throughput (with no corresponding traffic reduction) often signals a failure.

**TIMESERIES**
A NRQL clause that splits query results into equal time buckets and returns a data series suitable for a line chart. Example: `SELECT count(*) FROM Transaction TIMESERIES 1 minute SINCE 1 hour ago` returns 60 data points, one per minute. You can specify bucket size explicitly or let New Relic auto-select based on the query window.

**Trace**
The complete record of a single request's journey through a distributed system, composed of one or more spans linked by a shared trace ID. A trace has a root span (the entry point) and a tree of child spans. In New Relic, traces are stored as individual `Span` records in NRDB and visualized as a waterfall or flame graph in the Distributed Tracing UI.

**Trace context propagation (W3C TraceContext)**
The mechanism by which trace metadata (trace ID, parent span ID, sampling flags) is passed from one service to the next, typically via HTTP headers (`traceparent`, `tracestate`) defined in the W3C TraceContext specification. New Relic agents and OTel SDKs both support W3C TraceContext as the default propagation format, enabling cross-vendor trace correlation.

**Trace observer**
The AWS-hosted, always-on OTLP endpoint that powers Infinite Tracing. Each New Relic account that enables Infinite Tracing provisions a trace observer in a chosen AWS region. Agents or OTel Collectors send 100% of spans to the trace observer, which performs tail-based sampling and forwards retained spans to NRDB for storage and UI rendering.

**Trace waterfall**
The visual representation of a distributed trace as a hierarchical list of spans, each drawn as a horizontal bar proportional to its duration. The waterfall makes it easy to see which service or operation accounts for the most elapsed time in a request, and to spot gaps indicating uninstrumented hops.

**Transaction**
In New Relic APM, a single unit of work initiated by an inbound HTTP request, background job, or message consumer, tracked from entry to response. APM agents automatically create a `Transaction` event for each, recording duration, error status, database time, external call time, and custom attributes. Transactions are the primary unit of APM analysis.

**Transaction trace**
A detailed recording of a single slow or error-prone transaction, capturing the call stack, SQL queries (with query plans in some agents), external calls, and timing for every segment. APM agents capture transaction traces for the slowest requests above a configurable threshold and for all requests that throw unhandled exceptions.

---

## U

**uniqueCount**
A NRQL aggregate function that returns an approximate count of distinct values for an attribute using HyperLogLog, which is memory-efficient for high-cardinality attributes. Example: `SELECT uniqueCount(userId) FROM PageView SINCE 1 day ago` counts unique visitors. The result is an estimate, not exact, for very large datasets.

---

## W

**W3C TraceContext**
See *Trace context propagation (W3C TraceContext)*.

**Workflow (notification destination)**
The New Relic mechanism for routing issues (groups of related alert incidents) to external notification channels. A workflow defines: which issues to act on (filter criteria), what additional data to enrich the notification with, and where to send it (Slack, PagerDuty, ServiceNow, Jira, email, webhook, etc.). Destinations are configured separately and reused across workflows. Workflows replaced the older "notification channels" model.

**Workload**
A user-defined group of entities that represent a business service, team boundary, or deployment unit — for example, all services, hosts, and databases that make up a checkout flow. Workloads aggregate the health and alert status of member entities into a single view, and SLOs can be attached to workloads for cross-entity reliability tracking.

---

*Last updated: June 2026. Always verify pricing, retention limits, and feature availability at [docs.newrelic.com](https://docs.newrelic.com) — New Relic updates these frequently.*
