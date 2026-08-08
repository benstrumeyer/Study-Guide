New Relic. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/high-level-lesson.md)
5. [What Observability And Newrelic Are](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/lessons/L01-what-observability-and-newrelic-are.md)
6. [First Apm Agent And The Entity Model](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/lessons/L02-first-apm-agent-and-the-entity-model.md)
7. [The Melt Data Model And Nrdb](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/lessons/L03-the-melt-data-model-and-nrdb.md)
8. [Nrql Querying The Platform](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/lessons/L04-nrql-querying-the-platform.md)
9. [Distributed Tracing Across Services](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/lessons/L05-distributed-tracing-across-services.md)
10. [Logs And Correlation](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/lessons/L06-logs-and-correlation.md)
11. [Dashboards That Answer Questions](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/lessons/L07-dashboards-that-answer-questions.md)
12. [Frontend And Infrastructure Monitoring](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/lessons/L08-frontend-and-infrastructure-monitoring.md)
13. [Alerts Slos And Error Budgets](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/lessons/L09-alerts-slos-and-error-budgets.md)
14. [Sampling Cardinality Cost And Architecture](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/lessons/L10-sampling-cardinality-cost-and-architecture.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/new-relic/dictionary.md)


Part 1. Index.

New Relic, Observability Platform.
From "I installed an agent" to "I design observability and debug production with New Relic."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what observability and newrelic are
L02: first apm agent and the entity model
L03: the melt data model and nrdb
L04: nrql querying the platform
L05: distributed tracing across services
L06: logs and correlation
L07: dashboards that answer questions
L08: frontend and infrastructure monitoring
L09: alerts slos and error budgets
L10: sampling cardinality cost and architecture


Part 2. Rubric.

New Relic, Observability Platform: 1, 10 Self Assessment Rubric.

How to use this rubric.

Read each level description and ask: "Can I do this reliably, without looking it up, and explain why?" If yes, you're at that level. Be honest, most working engineers who use New Relic daily sit between 4 and 6. Levels 8, 10 require deliberate study of platform internals and cost architecture, not just day to day use.

Pricing figures and retention tiers change. Always verify exact numbers at docs.newrelic.com/docs/accounts/accounts billing/new relic one pricing billing/ before budgeting.


Part 3. Concepts.

New Relic, Observability Platform: CONCEPTS Ladder.

New Relic is a cloud based observability platform that collects telemetry from your applications, infrastructure, browsers, and pipelines, stores it in a purpose built database called NRDB, and lets you query, visualize, and alert on all of it through a single UI and query language. It is not just a metrics dashboard bolted onto a log viewer, it is designed around the idea that production systems are only understandable when signals from every layer can be correlated in a shared data model. This ladder climbs from first principles of observability all the way to designing a cost governed, sampling aware observability architecture for a fleet of services.
Beginner What Observability Is and Where New Relic Fits.

Cluster: Monitoring vs. observability; the platform shape (agents collect, NRDB stores, UI queries); accounts, the data ingest + per user consumption model at a high level; what an agent actually does; the difference between a dashboard and an alert.

Old school monitoring tells you whether a pre defined metric crossed a threshold; observability lets you ask arbitrary questions about system state from the outside, using the data your system emits. New Relic's architecture has three moving parts: collection (language agents, the infrastructure agent, browser scripts, OTLP receivers, or custom APIs that pull telemetry from your systems), NRDB (New Relic Database, a columnar time series store that accepts all telemetry types), and the UI / API layer (where you write NRQL queries, build dashboards, and define alerts). Accounts are the top level billing and access boundary; within an account all telemetry lives in NRDB and is queryable together. Pricing is consumption based: you pay for the gigabytes of data you ingest each month plus per seat charges for full platform users (check current docs for exact tiers, figures change). A dashboard is a collection of charts that answer standing questions at a glance; an alert actively watches a NRQL signal and notifies you when it crosses a threshold. You cannot usefully alert on what you haven't instrumented, which is why instrumentation always comes first.

Handle: Write a one page plain English map of New Relic: name the three moving parts (collection becomes NRDB becomes UI), explain in your own words why observability differs from old school metric dashboards, and list which of your systems you'd instrument first and why.
Beginner Your First APM Agent and the Entity Model.

Cluster: Installing a language APM agent; auto instrumentation of web frameworks and DB/HTTP calls; the entity concept (services, hosts, applications) and entity explorer; golden signals (latency, throughput, error rate) and Apdex; transactions and transaction traces; the summary page. OpenTelemetry/OTLP as the modern alternative path to a proprietary agent.

A New Relic APM agent is a library you add to your application that hooks into your web framework, database drivers, and HTTP clients at startup, recording every request as a transaction and every nested operation as a timed segment. Once data is flowing, your service appears as an entity in New Relic, a named, monitored thing with a stable GUID that links it to related data across the platform. The entity explorer is the hub for navigating all your entities. The summary page for a service shows the three golden signals, latency (response time percentiles), throughput (requests per minute), and error rate, plus Apdex, a user satisfaction score derived from how many requests fell within your target response time. Slow requests are captured as transaction traces, waterfall views of every segment in a single request. OpenTelemetry (via OTLP) is the vendor neutral alternative: send OTLP data to New Relic's OTLP endpoint and your service appears as an APM entity with the same golden signals UI, no proprietary agent required.

Handle: Instrument one real service (agent or OTLP), get it appearing as an entity, and produce an annotated screenshot tour explaining its golden signals, Apdex score, and slowest transaction in plain language a non engineer could follow.
Novice The Data Model: MELT, Attributes, and NRDB.

Cluster: The four telemetry types, Metrics, Events, Logs, Traces (MELT), and how each is stored as records with attributes (key value pairs) in NRDB. Event types/data partitions vs. the dimensional Metric type; spans as trace records; why everything reduces to "rows with attributes you can query." Default vs. custom attributes; where agent data actually lands.

Everything New Relic stores is a row in NRDB with a timestamp and a set of attributes (key value pairs). The four telemetry types, Metrics, Events, Logs, Traces, differ in their semantic shape and storage, not in the underlying idea. Events are discrete records that land in named event types (e.g., Transaction, SystemSample, NrAiIncident); you query them with. Metrics use the dimensional Metric event type and are stored as gauge, count, summary, or distribution; querying them requires with specialized functions. Logs land in the Log event type with a message attribute plus any parsed fields. Trace spans land in Span records with parent/child relationships and trace/span ID attributes. Agents populate dozens of default attributes (host name, app name, HTTP method, status code) automatically; you add custom attributes to carry domain context (user tier, feature flag, tenant ID). Understanding which event type a data source writes to is the prerequisite for every NRQL query you will ever write.

Handle: Produce a reference table mapping each of your instrumented data sources to its MELT type and the NRDB event or metric name it writes to, plus the five attributes you'll most often filter on, verified by finding each in the data explorer.

A Transaction event row, stripped to its essentials, looks like this, a timestamp plus flat key value attributes, nothing more exotic:

A single NRDB row: same shape regardless of whether it started life as a metric, an event, a log, or a span.
Novice NRQL: Querying the Whole Platform.

Cluster: NRQL structure; aggregation functions (count, average, percentile, rate, uniqueCount); FACET to group; TIMESERIES to plot over time; SINCE/UNTIL time windows; querying the Metric type vs. event types ( with timeslice functions). Reading the query result as the same shape that powers charts and alerts.

NRQL (New Relic Query Language) is a SQL flavored language for reading data out of NRDB. Every query starts with. Core aggregations: counts rows, averages a numeric attribute, gives the p95, normalizes to a per minute rate, counts distinct values. Add to split results by a dimension; add TIMESERIES to plot the aggregation over time as a line chart rather than a single number. and control the time window. Querying the Metric type is slightly different, NRDB automatically resolves the right rollup for the window size. Every chart you see in New Relic's UI is a stored NRQL query; every alert condition is also a NRQL query with a threshold applied, so mastering NRQL is the master key to the whole platform.

Handle: Write five NRQL queries against your own data that answer concrete questions (e.g., "p95 latency by endpoint over 24h," "error count faceted by host"), each using a different function or clause, and explain what each row of output means.
Intermediate Distributed Tracing Across Services.

Cluster: Spans, traces, parent/child relationships, and trace context propagation (W3C tracecontext); how a single request becomes a trace spanning multiple entities; the trace waterfall UI; correlating a slow trace back to a span, an entity, and a log; span attributes; how APM agents and OTLP both emit spans into the same trace view.

A trace is the record of a single request's journey across every service it touched. It is a tree of spans: each span has a traceId (shared across the whole tree), a spanId (its own identifier), and a parentId (pointing to the span that called it). When a New Relic APM agent or OTLP instrumented service makes an outbound HTTP call, it injects W3C tracecontext headers (traceparent / tracestate) so the downstream service can continue the same trace, this is context propagation. The resulting trace waterfall in the New Relic UI shows every span from every service laid out chronologically; a wide bar that starts late is where the latency lives. Spans carry attributes (HTTP method, DB query, error message) so you can pivot from a span to its entity (which service owns it) and from there to correlated logs sharing the same trace.id. Both proprietary APM agents and OTLP pipelines produce spans that land in the same Span event type in NRDB and appear together in the same trace waterfall.

Handle: Trace one real cross service request end to end: produce the trace waterfall, identify which span owns the latency, and write a short root cause note linking the slow span to its service entity and the relevant log line.
Intermediate Log Management and Logs in Context.

Cluster: Forwarding logs (agent log forwarding, infrastructure agent, OTLP, or APIs); parsing and attributes; querying logs with NRQL; logs in context, linking logs to traces/spans and entities via shared identifiers (trace.id, span.id, entity.guid); pivoting from a chart or trace straight to the relevant logs; obfuscation/parsing rules.

New Relic APM agents can forward logs directly from your application process, the agent decorates every log line with trace.id, span.id, entity.guid, and entity.name before shipping, creating the logs in context linkage that lets you jump from a trace span to the exact log lines emitted during that span's execution. You can also forward logs via the infrastructure agent, OTLP, third party log shippers (Fluent Bit, Logstash), or the Log API. All logs land in the Log event type in NRDB and are queryable with NRQL. Parsing rules extract attributes from unstructured log messages (e.g., parse an HTTP status code out of an NGINX access log line) so they become filterable dimensions. Obfuscation rules hash or mask sensitive fields before data is stored, New Relic applies some automatic scrubbing (credit card number patterns), but you must define custom rules for any domain specific PII. The practical payoff is a debugging workflow that starts at a latency chart, pivots to the slow trace, and lands on the exact log line explaining why, without switching tools.

Handle: Forward logs from one service, confirm they're correlated (open a trace and jump to its logs, or filter logs by trace.id), and write a debugging walkthrough that starts at a latency spike and ends at the exact log line explaining it.
Advanced Dashboards That Answer Real Questions.

Cluster: Composing dashboards from NRQL backed widgets; choosing chart types for the question; template variables/filters for reusable dashboards; billboard/threshold widgets vs. time series; designing a dashboard around a question rather than a pile of metrics; sharing and as code dashboard definitions.

Every widget on a New Relic dashboard is a NRQL query rendered as a chart type chosen for the question: a time series chart shows how a signal evolves; a billboard shows a single current value with optional color coded thresholds (green/yellow/red); a pie or bar chart works for proportional breakdowns; a table exposes raw rows. The discipline is to design each dashboard around a single stakeholder question, "is the checkout flow healthy right now?", and ensure every widget answers a sub question of that, not just "here are some numbers." Template variables make dashboards reusable: a variable bound to or a specific attribute lets the viewer filter the whole dashboard without rebuilding queries. Dashboards can be shared via permalink or exported as JSON (the "as code" path), enabling version control and programmatic creation via the NerdGraph API. A dashboard nobody trusts because it's full of unexplained widgets is worse than no dashboard at all, label every widget with a plain English title that is the question it answers.

Handle: Build one dashboard that answers a specific stakeholder question using at least one faceted time series, one threshold billboard widget, and a template variable, then write the one sentence question each widget answers.
Advanced Frontend (RUM) and Infrastructure Monitoring.

Cluster: Browser/RUM monitoring, Core Web Vitals (LCP, INP, CLS), page views, JS errors, session traces, and session replay; the infrastructure agent for hosts/containers; Kubernetes monitoring (including the OTel path); cloud integrations (AWS/Azure/GCP); stitching frontend becomes backend becomes host into one full stack view via entities and tracing.

New Relic Browser monitoring injects a JavaScript agent into your pages that reports Real User Monitoring (RUM) data: page load timing, Core Web Vitals (Largest Contentful Paint, Interaction to Next Paint, Cumulative Layout Shift), JavaScript errors, Ajax call timing, and session traces that replay the user's sequence of interactions. Session Replay records a DOM reconstruction of user sessions and links it to the Core Web Vitals data for visual root cause analysis. On the infrastructure side, the infrastructure agent runs on hosts and reports CPU, memory, disk, network, and process metrics, plus inventory data; it can also forward logs. Kubernetes monitoring extends this to pods and clusters, with a dedicated integration (and an OTel based path using the New Relic OTel collector) for container level metrics, logs, and events. Cloud provider integrations (AWS CloudWatch, Azure Monitor, GCP) pull managed service metrics via polling or streaming. The payoff of all three layers together is a full stack correlation: a real user experiencing a slow LCP can be traced through the browser agent becomes APM trace becomes the host or pod where the service ran, all linked by the entity model and shared trace.id.

Handle: Instrument the browser side of one app and one host or cluster it runs on, then produce a full stack narrative: a real user Core Web Vitals problem traced down through the backend service to the infrastructure resource behind it.
Expert Alerts, Service Levels, and Error Budgets.

Cluster: NRQL alert conditions; static vs. baseline vs. anomaly thresholds; signal handling with FACET (many signals per condition), gaps/loss of signal, evaluation windows and aggregation; policies, workflows, and notification destinations; reducing noise; Service Levels (SLI/SLO) defined from NRQL, error budgets, and burn rate thinking.

Every New Relic alert condition is a NRQL query that runs on a schedule; when the result crosses a threshold, an incident opens. Static thresholds fire when a value exceeds a fixed number. Baseline (anomaly) thresholds use historical data to compute a dynamic expected range, the condition fires when the signal deviates beyond a configurable number of standard deviations, making it useful for signals with natural seasonality. Adding to an alert condition creates one signal per host from a single condition, reducing maintenance overhead. Loss of signal settings let you decide whether a gap in data (a service going dark) should open an incident or be treated as expected. Conditions roll up into policies, which route to workflows that fan out to notification destinations (Slack, PagerDuty, OpsGenie, email). Service Levels in New Relic let you define an SLI as a NRQL ratio query (good events ÷ valid events), set an SLO target and time window, and track the resulting error budget in real time. The platform surfaces burn rate alerts, fast burn (you'll exhaust the budget in hours) and slow burn (a quieter but sustained bleed), so you page on meaningful budget consumption, not raw metric fluctuation. The goal is alerts humans trust: narrow conditions, justified thresholds, environment filters, and a clear escalation path.

Handle: Define one SLO (with its SLI as a NRQL query) for a real service, then create a multi signal alert condition that pages on meaningful budget burn, and write a short justification for the threshold/window choices and how you kept it from being noisy.
Master Sampling, Cardinality, Cost, and Observability Architecture.

Cluster: Head based vs. tail based sampling and Infinite Tracing; controlling ingest with drop/parsing rules and attribute pruning; high cardinality attributes and their effect on metric cost and query performance; the consumption model (ingest GB + per user, Data Plus retention tiers, check current docs for exact figures); data governance, what to keep vs. sample vs. drop; designing a platform wide observability strategy that stays affordable and answerable at scale.

By default New Relic APM agents use head based sampling, the decision to keep or drop a trace is made at the start of the request, before you know whether it will be slow or error prone. Infinite Tracing is New Relic's tail based complement: you stream 100% of spans to a New Relic managed trace observer (an AWS hosted edge service), which buffers the full trace and applies tail based sampling, keeping slow, erroring, and anomalous traces and dropping routine ones, before forwarding the keepers to NRDB. Infinite Tracing earns its cost only when you have high volume, mostly healthy traffic where head based sampling would regularly discard the interesting traces. High cardinality attributes (user IDs, request UUIDs) stored as dimensional metric labels multiply the number of unique time series and can drive up metric cardinality costs; New Relic enforces a per account cardinality budget (check current docs for limits, they have changed and are configurable with add ons). Drop rules (via NerdGraph or Pipeline Control cloud rules) let you discard entire event types, specific attribute values, or unwanted records before they count against your ingest quota, a critical cost control lever. The Data Plus tier adds extended retention, higher query performance, FedRAMP/HIPAA compliance, and enhanced export capabilities over the standard tier (verify current feature list and pricing in the docs, this area changes). A mature observability architecture treats instrumentation, sampling, and retention as explicit engineering decisions: what you instrument (and with what fidelity), how aggressively you sample routine traces, which high cardinality attributes you prune before ingest, and how long different signal types need to be retained.

Handle: Write an observability architecture decision record for a multi service system: what you instrument, sampling strategy (and where tail based Infinite Tracing earns its cost), which high cardinality attributes you keep vs. drop, retention tiers, and an ingest cost estimate, with explicit "verify against current pricing docs" callouts for every number.


Part 4. High Level Lesson.

New Relic, Observability Platform: The Full Ladder.

New Relic is a cloud based observability platform. Three moving parts, always: collection (language/APM agents, the infrastructure agent, browser/mobile SDKs, OpenTelemetry/OTLP, or cloud integrations pull telemetry out of your systems), NRDB (New Relic Database, a proprietary, columnar, time series store that holds everything, called MELT: Metrics, Events, Logs, Traces), and the UI/query layer (NRQL, New Relic Query Language, powers every chart, dashboard, and alert you will ever see). After level 10 you will be able to instrument a real system, read and write NRQL fluently, follow a request across services via distributed tracing, correlate logs to traces, build dashboards that answer real questions, stitch frontend/backend/infrastructure into one story, define SLOs with burn rate alerting, and design a cost governed observability architecture at scale. The ten levels build cumulatively: each rests on the data model and query fluency built in the levels before it.

How to use this lesson: Read it top to bottom once for the whole arc, then treat each Level section as a reference you return to when you're actually doing that thing. This file is self contained, nothing here requires any other document, designed to be read aloud and discussed conversationally. Ask questions as you go; each level ends with the hands on "Prove it" artifact that would demonstrate real mastery of that rung.

The 10 Level Map.

Level 1, What Observability Is and Where New Relic Fits.

Capability: Explain monitoring vs. observability, describe the platform shape, and know the pricing model at a high level.

Cluster: monitoring vs. observability; platform shape (collection becomes NRDB becomes UI); accounts and the consumption pricing model; what an agent does; dashboard vs. alert.

Teaching

Old school monitoring answers known unknowns: you pick metrics you decided in advance were worth watching, set a threshold, and get paged when it's crossed. It works when you can enumerate your failure modes in advance. Observability is different in kind, not degree: it is the property that lets you answer arbitrary questions about a system's internal state purely from its external outputs, including questions nobody predicted. "Why did checkout latency spike for iOS 18.2 users in Frankfurt between 14:03 and 14:11" is an observability question; nobody wrote an alert for that specific scenario, but the system answers it anyway if it was instrumented richly enough.

New Relic's architecture has exactly three parts, and everything else in the platform (APM, tracing, logs, browser monitoring, infrastructure monitoring) is just a different view onto this same pipeline:
Collection, language/APM agents (Java.NET, Node.js, Python, Ruby, Go, PHP) that wrap your framework and DB/HTTP calls automatically; the infrastructure agent (a host daemon for CPU/memory/disk/network); browser and mobile SDKs; cloud integrations (AWS/Azure/GCP polling or streaming); or OpenTelemetry/OTLP as the vendor neutral path. All of these do the same job: capture raw signal, ship it over the network.
NRDB, New Relic's proprietary, append only, columnar time series/event store. It stores every MELT type in one place using the same underlying shape: a timestamp plus a set of key value attributes. Because everything is structurally the same kind of row, you can correlate across signal types in a single query, e.g., latency (a metric) joined conceptually to an error log containing a specific exception.
UI/API layer, where you write NRQL, build dashboards, and define alerts. Every chart in the UI has a "View query" option showing the raw NRQL that generated it, the UI is a wrapper around the query layer, not a separate system.

NRDB is account scoped: every record belongs to an account ID, and larger orgs group multiple accounts (prod, staging, per team) under a parent account for cross account visibility. This matters early because if you put prod and staging data in the same account, staging noise pollutes prod dashboards and alerts unless you filter on environment in every query.

Billing is consumption based along two axes: data ingest (GB/month, with a free tier and a per GB rate above it, "Data Plus" is a pricier tier with longer retention and higher query limits) and user seats (Full Platform users get everything; Core users get a defined subset cheaper; Basic users are free/read only). Total cost is roughly. This means you have exactly two cost levers: how much you send, and how many people need full access, which is why sampling, cardinality, and drop rules (Level 10) are cost engineering, not just tidiness.

A dashboard is a standing collection of charts that answers a question at a glance. An alert actively watches a signal and notifies you when a threshold is crossed. You cannot usefully alert on what you haven't instrumented, instrumentation always comes first.

Practically: don't instrument everything at once (each agent ships data, data costs money, start with your highest value, most customer facing services); don't treat the out of the box summary page as the finish line (it's a starting point, real observability begins the moment you hit a question it can't answer); an alert firing is not the same thing as having observability, the real payoff is the ability to drill: chart becomes trace becomes span becomes log, an investigation flow the later levels build explicitly.

Prove it: Write a one page plain English map of New Relic, name the three moving parts (collection becomes NRDB becomes UI), explain in your own words why observability differs from old school metric dashboards, and list which of your systems you'd instrument first and why.

Level 2, Your First APM Agent and the Entity Model.

Capability: Install a language APM agent (or wire OTLP), see it auto instrument a service, and read the resulting summary page fluently.

Cluster: installing an agent; auto instrumentation of frameworks/DB/HTTP; the entity concept and entity explorer; golden signals + Apdex; transactions and transaction traces; OTLP as the vendor neutral alternative.

Teaching

A New Relic APM agent is a library added to your app that hooks into your web framework, DB drivers, and HTTP clients at process startup (it must load first, before any other module, so it can wrap them). Every incoming request becomes a transaction, timed end to end; every nested operation inside it (a DB query, an outbound HTTP call) becomes a timed segment. None of this happens on the hot path in a blocking way, the agent flushes batches asynchronously to New Relic's ingest endpoints.

Once telemetry starts flowing, a background process called entity synthesis looks at attributes like appName (proprietary agent) or service.name (OTLP) and mints a service entity: a named, monitored thing with a stable, globally unique GUID. Entities, services, hosts, browser apps, Lambda functions, Kubernetes pods, dashboards, workloads, are the conceptual backbone of the whole platform; the entity explorer ("All Entities") is where you browse them. Entities are synthesized from live telemetry, not permanent database rows, they expire after a period of silence (historically around 8 hours; check current docs), because they're meant to represent living services, not ghosts.

Every service entity's summary page shows the golden signals (a Google SRE concept: latency, throughput, error rate, sometimes with saturation as a fourth, usually visible via infrastructure monitoring) plus Apdex, a 0, 1 user satisfaction score. Apdex formula, where a request is Satisfied if its response time is ≤ a threshold T (default 500 ms), Tolerating if between T and 4T, and Frustrated if slower than 4T or an error. Apdex of 1.0 = everyone happy; near 0 = incident. T is a guess out of the box, tune it after a week of real traffic to roughly your p50, since a wrong T (e.g. 500ms on a legitimately slow batch job) makes Apdex meaningless.

Transaction vs. transaction trace: every request is a transaction (it contributes to the aggregate charts, average latency, throughput, error rate). Only some transactions become a transaction trace, a detailed waterfall recording of one specific slow or error prone request's full segment stack, captured because it crossed a slowness threshold. The Transactions tab sorts by "% of total wall clock time," which is how you find the one endpoint quietly eating 60% of your latency budget while only handling 8% of traffic.

OpenTelemetry/OTLP is the fully equivalent alternative ingestion path: instrument with an OTel SDK, point its OTLP exporter at New Relic's endpoint (, or the EU region variant if your account lives there), and the same entity/golden signals/trace experience is synthesized, no proprietary agent required. New Relic treats "New Relic agent" and "OTel exporting to New Relic" as interchangeable ingestion paths.

Common failure modes: requiring the agent after other modules (partial instrumentation); wrong/missing license key (silent failure, check the agent log); checking the UI before any traffic has hit the service (no transaction yet = no entity); giving staging and prod services the same app name (their data merges into one entity).

Prove it: Instrument one real service (agent or OTLP), get it appearing as an entity, and produce an annotated tour explaining its golden signals, Apdex score, and slowest transaction in plain language a non engineer could follow.

Level 3, The Data Model: MELT, Attributes, and NRDB.

Capability: Name and distinguish all four MELT types, know which event type each data source writes to, and explain why "everything reduces to rows with attributes."

Cluster: Metrics, Events, Logs, Traces and how each is stored; event types/data partitions vs. the dimensional Metric type; spans as trace records; default vs. custom attributes.

Teaching

Every record in NRDB, regardless of type, is a timestamped set of key value attributes. There is no schema enforced at write time; attribute names and types are inferred from what's actually sent ("schema on write"). The four MELT shapes differ in semantics, not in this underlying idea:

Events are discrete, timestamped records of something that happened, one per occurrence, landing in a named event type (New Relic's equivalent of a SQL table): Transaction (one web/background request), TransactionError (one unhandled exception), SystemSample/ProcessSample/NetworkSample/StorageSample (infrastructure agent samples), PageView/BrowserInteraction (browser agent), NrAuditEvent, and any custom event type your app sends via the Event API. Query with.

Metrics are pre aggregated numeric measurements, you lose individual data points but gain cheap long term storage. Three sub types: gauge (point in time snapshot, e.g. CPU%), count (delta per interval, e.g. requests/min), summary (pre computed count+sum+min+max distribution). Crucially, all dimensional metrics, regardless of name, live under one special event type, Metric, distinguished by a metric name argument rather than by a distinct table. This is the single most common newcomer confusion, you don't write, and you can't mix with any other event type in one query. Legacy APM agents also wrote "metric timeslice" data (apm.service.transaction.duration, newrelic.timeslice.value), queryable but less flexible than modern dimensional metrics, which support full FACET/WHERE semantics via arbitrary attribute dimensions.

Logs land in the Log event type with a message attribute plus whatever structured fields were parsed or attached: level, hostname, service.name, and, when logs in context is wired up, trace.id and span.id.

Traces are not one record, a trace is a tree of spans, each stored as a Span event with trace.id (shared across the whole tree), its own id, a parent.id (absent on the root), name, duration.ms, entity.name/entity.guid, and an error boolean.

Agents populate dozens of default attributes automatically (appName, host, duration, httpResponseCode); you add custom attributes via agent APIs (add custom attribute) to carry domain context, subject to per event and account limits.

Cardinality, the number of distinct values an attribute can take, is only an expense problem for metrics, not events. A metric tagged with userId creates one time series per user, exploding cost and hitting per account cardinality budgets; the same attribute on an event is fine, because events are point in time rows, not ongoing series. This single distinction is one of the most practically important things to internalize, and it's the seed of the architecture decisions in Level 10.

The entityGuid attribute is the universal join key: many event types (Transactions, SystemSamples, Spans, logs in context enabled logs) all carry it, and it's how the platform stitches "here's the host CPU underneath this service's throughput chart" without a real database join.

Prove it: Produce a reference table mapping each of your instrumented data sources to its MELT type and the NRDB event/metric name it writes to, plus the five attributes you'll most often filter on, verified by finding each in the data explorer.

Level 4, NRQL: Querying the Whole Platform.

Capability: Write NRQL from scratch, the right aggregation function, FACET, TIMESERIES, SINCE/UNTIL, and reconstruct the query behind any chart or alert.

Cluster: NRQL structure; aggregation functions (count, average, percentile, rate, uniqueCount, filter); FACET; TIMESERIES; time windows; querying Metric vs. event types.

Teaching

Every NRQL query has the skeleton. Only SELECT and FROM are mandatory, but clause order is fixed. You almost never want (millions of rows), you want an aggregation function that collapses rows into the number(s) you actually need.

The core aggregations, total matching rows, the denominator of every rate, arithmetic mean, easily distorted by outliers (one 30 second timeout barely moves the average even though the user who hit it had a terrible time, never use average for a latency SLO, use percentile), the value below which 95% of samples fall, the correct function for tail latency, an approximate distinct value count via HyperLogLog (accurate to within a few percent at large scale, not exact), normalizes a count to a per unit time rate regardless of the query window's actual width; and, an inline conditional applied to one column while other columns stay unfiltered, the canonical way to build an error rate expression.

is NRQL's GROUP BY, one row per distinct value, up to five attributes simultaneously, defaulting to the top 10 groups (add or an explicit number to see more; be cautious with very high limits on high cardinality facets, which slows the query). splits the window into buckets and returns one row per bucket, turning a single aggregate into a trend line; combined with FACET you get a multi line chart, one line per facet value. lets NRQL pick a sensible bucket size.

SINCE/UNTIL set the time window (, or an absolute timestamp); runs the same query twice and returns both windows for comparison. Retention limits how far back you can query, beyond it you get an empty result, not an error.

Querying the Metric type is structurally different: the event type is always Metric, and the metric name is an argument to the aggregation function, e.g. You cannot mix Metric with any other FROM source in one query, build two separate widgets if you need to correlate them.

The output table's shape predicts how it renders: no FACET/no TIMESERIES becomes one row becomes billboard (big number); FACET alone becomes a row per facet value becomes table/bar chart; TIMESERIES alone becomes a row per time bucket becomes line chart; both becomes multi line chart. Alert conditions evaluate the first numeric column of this table, and a faceted alert opens one incident per breaching facet value.

Practical fluency comes from five concrete query shapes: throughput over time (rate + TIMESERIES), p95 latency by endpoint (percentile + FACET), error count by host (count + FACET with ), unique users affected by an error class (uniqueCount + FACET), and error rate as a time series (filter + TIMESERIES). Once you can write these five from memory, you can reconstruct, and modify, the NRQL behind any chart in the UI.

Prove it: Write five NRQL queries against your own data, each using a different function or clause, and explain in plain English what each row of output means.

Level 5, Distributed Tracing Across Services.

Capability: Read a trace waterfall, identify the slowest span, pivot to its owning entity, and pivot again to correlated logs.

Cluster: spans, traces, parent/child relationships; W3C trace context propagation; the waterfall UI; correlating a slow trace to a span, entity, and log; span attributes; APM agents and OTLP emitting into the same trace view.

Teaching

A trace is the complete record of one request's journey across every service it touches, structured as a tree of spans sharing one trace.id. Each span additionally carries its own id, a parent.id (pointing to whichever span called it, absent on the root), a name, duration.ms, entity.name/entity.guid, an error flag, and whatever custom attributes your code adds (db.statement, user.id).

The mechanism that stitches spans across process boundaries is trace context propagation using the W3C TraceContext standard: two HTTP headers. traceparent carries the trace ID and the calling span's ID in a fixed compact format. tracestate carries vendor specific extras, New Relic uses it to pass entity GUID and account context so spans from different accounts or vendors can still be stitched together. When a New Relic APM agent or an OTel SDK makes an outbound HTTP call, it injects both headers automatically; the downstream agent reads them, creates its own span as a child, and passes them onward, no application code changes required either direction. This is why proprietary agent spans and OTLP spans land in the exact same Span event type and render together in one waterfall.

The trace waterfall UI reconstructs the tree from parent.id/id relationships, lays spans on a time axis indented by depth, and color codes by entity. The longest bars own the most wall clock time, but read carefully: a parent span's duration includes all its children's time, so the bottleneck is the deepest span whose own duration isn't mostly consumed by a child (New Relic distinguishes a span's own "self time" from its children's contribution). New Relic also flags anomalous spans automatically, more than 2 standard deviations slower than the same operation's historical peers over roughly the last six hours, and accounting for more than 10% of the trace's total duration, so you don't have to eyeball the whole waterfall for outliers.

The investigation flow: open Distributed Tracing on the entry point service, sort by duration (or filter to errors) to find a trace worth investigating, open the waterfall, click the longest/most suspicious span to see its entity name, span name, duration, error details, and full attribute set. Click the entity name to jump to that service's own summary page (is this service generally healthy, or was this an outlier?). Then, if logs in context is configured (Level 6), click the Logs tab on the span to see the exact log lines emitted during that span's execution, filtered by the same trace.id/span.id, not a fuzzy timestamp search.

Not every span reaches NRDB: head based sampling (the default) decides at the start of a request, before anything is known about its outcome, whether to keep the whole trace, meaning rare slow/erroring traces have no better chance of survival than routine ones. Tail based sampling, via New Relic's Infinite Tracing, defers the decision until the complete trace has arrived at a managed trace observer, so it can deliberately keep error and outlier traces (full depth in Level 10).

Common pitfalls: broken traces (a span missing entirely, or appearing at the wrong depth) usually mean an uninstrumented HTTP client, a gateway stripping unrecognized headers, or a downstream service with no agent; a span named represents a third party call you can't instrument further, your investigation pivots to that vendor's status, not your own code; and standard tracing has a duration cap beyond which very long async workflows may appear truncated (Infinite Tracing raises this).

Prove it: Trace one real cross service request end to end: produce the trace waterfall, identify which span owns the latency, and write a short root cause note linking the slow span to its service entity and the relevant log line.

Level 6, Log Management and Logs in Context.

Capability: Forward logs from a service, confirm trace/entity correlation, and run a debugging walkthrough from a latency chart to the exact explanatory log line.

Cluster: forwarding paths (agent, infra agent, OTLP, APIs); parsing and attributes; querying Log with NRQL; logs in context via shared trace.id/span.id/entity.guid; obfuscation/parsing rules.

Teaching

Logs in context is the mechanism that turns logs from a grep target into a first class investigation signal. It requires three things aligned: log decoration (the APM agent, or the OTel SDK, intercepts your logging framework, Log4j, Winston, structlog, Serilog, and injects trace.id, span.id, entity.guid, entity.name, and hostname into each record before it's written anywhere; for text format loggers this appears as a compact token that New Relic's ingest pipeline parses into top level attributes on arrival); log forwarding (the physical shipping to NRDB, via the APM agent's built in forwarder, which is the zero config default on modern agent versions; the infrastructure agent tailing files on disk; Fluent Bit/Fluentd, common as a Kubernetes DaemonSet; OTLP log export, the natural path if you're already OTel instrumented since the SDK already has trace context in scope; or a direct HTTP POST to the Log API); and correlation in NRDB, which requires no ETL step at all, because logs and spans share the same trace.id field, the Logs tab on a trace detail page is just executing and rendering inline.

Mechanically, the agent detects your logging library at startup and installs an appender that runs synchronously, reading the current transaction's trace.id/span.id from thread local state and copying it onto the outgoing log record, while a separate async buffer drains to New Relic in the background. No application code changes needed.

Querying is direct NRQL against the Log event type. Given a trace.id, you can pull every log line from every participating service for one specific request, in time order. Run it the other direction too, find every trace whose logs mention a specific failure pattern via, then feed one of those trace IDs back into the tracing UI.

Parsing rules extract structured attributes out of unstructured log messages at ingest, using Grok patterns or a built in JSON extractor, scoped by a NRQL WHERE filter (always scope tightly, an overly broad rule can mutate fields meant for a different service). Once parsed, previously opaque fields like order id or duration ms become independently queryable and facetable, turning logs into an ad hoc metrics source. Obfuscation rules mask or hash sensitive fields before storage, distinguish MASK (irreversible, replace with X's, good for credit card numbers) from HASH (reversible with the original, good for user IDs you may still need to correlate on later); target specific attribute names, not broad regex over the whole message, or you risk blinding incident response to genuinely needed fields.

The end to end debugging workflow this all enables: a latency alert fires becomes open the APM summary chart, find the spike becomes click through to the transaction list, sort by duration, open the slowest trace becomes click the slow span, note its span.id becomes click the Logs tab (or run the NRQL filter directly) becomes find the WARN/ERROR line that explains it becomes write the one sentence root cause. This narrative is exactly what belongs in an incident postmortem.

Common pitfalls: duplicate log ingest (both the APM agent's forwarder and an external shipper both tailing the same files, double cost, double noise; pick one path, and use local decorating without forwarding if you want the agent to decorate but a separate shipper to deliver); missing trace.id on logs fired during app startup (expected, no transaction context exists yet) or from async contexts the agent didn't propagate into; verbose DEBUG/TRACE logs forwarded at full volume inflating the bill (configure forwarding to a minimum level separate from local logging level, or use drop rules after the fact, though agent side filtering is cheaper since it never crosses the wire).

Prove it: Forward logs from one service, confirm correlation (open a trace, jump to its logs, or filter by trace.id), and write a debugging walkthrough that starts at a latency spike and ends at the exact log line explaining it.

Level 7, Dashboards That Answer Real Questions.

Capability: Design a dashboard around a stakeholder question, choose the right visualization per sub question, and make it reusable and versionable.

Cluster: composing dashboards from NRQL widgets; chart type per question; template variables/filters; billboard/threshold widgets vs. time series; dashboard as code.

Teaching

Every dashboard widget is a stored NRQL query rendered as a chosen chart type, there is no separate "dashboard data store," it's the same NRDB you query directly, meaning a dashboard can only surface what NRQL can express. The discipline that separates a useful dashboard from a wall of charts nobody looks at is designing around one specific stakeholder question ("is the checkout flow healthy right now?") and making every widget answer a named sub question of that, not just "here are some numbers we had lying around."

Visualization type is a cognitive task decision, not an aesthetic one. Billboard: "what's the current value, and is it healthy?", pairs with up to five threshold bands (Good/Warning/Approaching Critical/Critical/Neutral) that auto color the background, turning a number into a status signal an on call engineer reads in under a second. Line/area: "how has this changed over time?" Bar: categorical comparison right now. Pie: proportional share, only readable with ≤ 6 categories of meaningfully different size. Table: row level drill down for investigation, not for headline status. Heatmap/histogram: distribution shape. Funnel: ordered drop off. Bullet: distance to a target. Markdown: context, ownership, runbook links, narrate sparingly.

Template variables are named placeholders  referenced in a widget's WHERE, FACET, SELECT, FROM, or clauses, critically, not in SINCE, UNTIL, TIMESERIES, LIMIT, AS, or WITH (NRQL simply doesn't support variables there; use the dashboard's built in time picker for time window control instead). Three variable types: Text (free typed, risky since the viewer must know valid values), List (a static comma separated set defined at config time), and Query (populated dynamically by a NRQL query using uniques or keyset, the most powerful, since new services/regions automatically appear as options). An Include variable toggle lets specific widgets opt out of a page wide filter when you want some panels to always show the full picture.

Dashboard as code: every dashboard exports as JSON  and reimports anywhere, making it version controllable. For infrastructure as code shops, the Terraform provider exposes typed newrelic one dashboard resources (with widget billboard, widget line, etc. blocks) or a raw newrelic one dashboard json resource; a CLI utility converts exported JSON to HCL. The NerdGraph GraphQL API exposes full CRUD (dashboardCreate/Update/Delete) for programmatic management at scale.

The design workflow, concretely: write the question sheet before opening the UI (primary question, audience, time horizon, and a bulleted list of secondary questions, each becomes exactly one widget); verify the underlying data exists with a plain count query; build the template variable first (so every subsequent widget can reference it); then build top down by cognitive priority, a billboard headline row (read in 1 second), a trend context middle row (read in 10 seconds), and an investigation starting point bottom row (read only when something's wrong, e.g. a slowest transactions table or errors faceted by region to gauge blast radius). A small Markdown widget naming the owner, the SLO, and a runbook link is the "map legend" that keeps the dashboard trustworthy months later.

Pitfalls: building the dashboard data first ("this query looked interesting, throw it in") instead of question first, if you can't write a one sentence question for a widget, it doesn't belong; billboards left without thresholds (a white number the viewer has to mentally baseline is exactly the cognitive work the billboard should eliminate); a template variable that one widget forgot to reference, silently showing stale data while every sibling widget updates; unowned dashboards accumulating noise as everyone adds "just one more chart"; and faceting a time series on a high cardinality attribute like userId, hundreds of illegible lines and an expensive query (reserve that for a table with FACET + LIMIT instead).

Prove it: Build one dashboard that answers a specific stakeholder question using at least one faceted time series, one threshold billboard widget, and a template variable, then write the one sentence question each widget answers.

Level 8, Frontend (RUM) and Infrastructure Monitoring.

Capability: Instrument the browser side of an app and the host/cluster it runs on, then produce a connected narrative from a real user's problem down to the infrastructure resource behind it.

Cluster: Browser/RUM, Core Web Vitals, page views, JS errors, session traces/replay; the infrastructure agent; Kubernetes monitoring (including OTel path); cloud integrations; stitching frontend becomes backend becomes host into one full stack view.

Teaching

The Browser agent is a small JavaScript snippet (roughly 10, 15 KB gzipped) hooking into the Performance Observer API, the Fetch/XHR lifecycle, and error events, batching telemetry to New Relic on a harvest cycle (first harvest 10s after load, then roughly every 30s). Three install paths: APM auto injection (if the backend already has an APM agent, flip a config switch and it injects the snippet automatically, keeping the version current with no separate deploy), copy/paste (works for any stack, including static sites), or the NPM package for bundling and tree shaking. Agent tiers, chosen in the UI with no code change: Lite (page load timing only), Pro (adds JS errors, AJAX timing, session traces), Pro + Session Replay (adds recorded playback).

Data lands as typed events: PageView (one page load), PageViewTiming (Core Web Vitals as they stream in), BrowserInteraction (a click or SPA route change), AjaxRequest (one XHR/Fetch call), JavaScriptError, PageAction (custom, via newrelic.addPageAction). Core Web Vitals, measured at the 75th percentile of real users to match Google's own methodology: LCP (Largest Contentful Paint, time to render the largest viewport element; good 2.5s), INP (Interaction to Next Paint, click/tap/keypress to next visual update; replaced FID in 2024; good 200ms), CLS (Cumulative Layout Shift, unexpected visual movement score; good 0.1, often caused by images/ads without reserved dimensions). Session traces (Pro+) are a sampled, text based flight data recorder of every network request/JS event/error in one tab session. Session Replay (Pro+Session Replay) is a sampled DOM mutation recording played back like video, privacy masked by default (text inputs masked, configurable block selector for sensitive elements); never disable default masking casually, it's the difference between diagnosing a layout bug and recording a customer's password.

The infrastructure agent is a lightweight host daemon reporting SystemSample (CPU/memory/disk/network), ProcessSample, StorageSample, NetworkSample, plus discovering co located services (MySQL, Redis, Nginx, etc.) via bundled on host integrations that add their own event types. The critical stitch point: when an APM agent and the infrastructure agent share a hostname, New Relic auto correlates them, the APM summary page gains an inline Infrastructure panel, and the host entity gains an Applications tab. (If hostnames disagree, a custom app name vs. a FQDN mismatch, this link silently breaks; verify with against.)

Kubernetes monitoring deploys via the Helm umbrella chart, components for kubelet/node metrics, kube state metrics, control plane metrics, a Fluent Bit logging plugin, and optionally eBPF based Pixie auto instrumentation. is a sane default that trims cardinality and volume by dropping some samples, document what it drops, and turn it off for latency sensitive production clusters that need fine grained process data. An OTel native path also exists: deploy the OTel Collector as a DaemonSet with hostmetrics/kubeletstats/k8scluster/k8sevents receivers, correlated automatically via shared k8s.cluster.name/k8s.namespace.name/k8s.pod.name attributes.

Cloud integrations (AWS/Azure/GCP) are polling based, New Relic calls CloudWatch/Azure Monitor/Cloud Monitoring on your behalf on a schedule (often 5 minutes), covering services you can't agent instrument (S3, RDS, Lambda, Cloud Run). Because polling has latency, don't build a time sensitive alert expecting 1 minute resolution on a cloud integration metric.

Entity stitching is what makes this more than three separate dashboards: a Browser Application entity has a Related Entities panel linking to the APM services it calls (detected via distributed tracing headers on its AJAX calls); each APM entity links to its host or container; the Kubernetes tree shows namespace becomes deployment becomes pod becomes container. Maps (the entity relationship graph UI) renders this fan out visually. The full investigative chain: session trace (browser) becomes distributed trace becomes span attributes becomes host entity, find the worst LCP page, drill into a slow session's trace, find the slow AJAX call, open its APM distributed trace, find the bottleneck span, check whether the linked host was CPU saturated at that moment. That chain, written up as a paragraph, is a complete root cause narrative spanning all three layers.

Pitfalls: injecting the browser snippet late in (misses early resource fetches that determine LCP, place it as the very first thing in ); running APM auto injection and a manual snippet simultaneously (doubles every count); disabling Session Replay's default text masking to "see more" (risks capturing PII); trusting lowDataMode blindly on a cluster that later needs fine grained data it silently dropped.

Prove it: Instrument the browser side of one app and one host or cluster it runs on, then produce a full stack narrative: a real user Core Web Vitals problem traced down through the backend service to the infrastructure resource behind it.

Level 9, Alerts, Service Levels, and Error Budgets.

Capability: Configure NRQL alert conditions deliberately (static vs. baseline, FACET, loss of signal), and define an SLO with burn rate alerting that pages on meaningful budget consumption, not raw noise.

Cluster: NRQL alert conditions; static/baseline/anomaly thresholds; FACET signal handling; gaps/loss of signal; evaluation windows/aggregation; policies/workflows/destinations; SLI/SLO/error budgets/burn rate.

Teaching

An alert condition is a NRQL query New Relic evaluates continuously on a sliding aggregation window (default 1 minute, configurable 30s, 120min, optionally with a sliding "slide by" interval for smoother values); when the result breaches a threshold for a configured duration, an incident opens. Multiple incidents (from the same condition, or correlated ones) group into an issue based on time overlap and entity relationships, the issue is the unit a human acts on. Policies contain conditions and set the incident grouping strategy (one issue per policy / per condition / per condition and signal); workflows filter issues and route them to destinations (Slack, PagerDuty, email, webhook), policies define grouping, workflows define routing, and they're separate layers on purpose.

Three threshold types, chosen deliberately: static (a fixed number, right when the meaningful boundary doesn't depend on baseline, like disk space or a payment endpoint's error count, but wrong if traffic varies 10x by day of week, since a fixed count either misses low traffic incidents or fires constantly at peak, use percentage instead of raw count for rate based signals so 0.5% means the same thing regardless of volume); baseline (New Relic computes a rolling historical expected range and fires on deviation by N standard deviations, right for cyclical signals like throughput or queue depth, but slow to catch a gradual two week degradation since the baseline quietly follows it down); anomaly (baseline plus explicit upper/lower directionality).

FACET on an alert condition tracks one independent signal per unique facet value from a single condition definition, efficient, but dangerous at high cardinality ( could open hundreds of simultaneous incidents; reserve FACET for low cardinality, genuinely independently actionable dimensions like host, environment, service.name).

Signal handling covers two distinct failure modes people miss until an incident teaches them: gap filling (what value to use when a window returns no rows at all, last known value, a static fill like 0, or none) and loss of signal (fires an alert because data stopped arriving, independent of any threshold, critical for catching a service that goes completely dark, since a threshold condition literally has nothing to evaluate against silence; the "false silence" anti pattern, an unconfigured loss of signal gap, is one of the most dangerous blind spots in observability). Watch for loss of signal misapplied to a FACET condition over dynamic membership (autoscaling instances that scale in normally trigger spurious loss of signal incidents), scope it to stable entities instead.

Service Level Management (SLM) builds SLO machinery directly on NRDB. An SLI is a ratio, good events ÷ valid events, defined by two NRQL queries (a denominator query for "all events that count," a numerator query for "events that met your bar"), commonly excluding health check/readiness endpoints from both (otherwise Kubernetes liveness probes inflate your denominator and occasionally fail during restarts, burning budget on non user facing noise). An SLO is a target attainment percentage over a rolling window (7 or 28 days; 28 is the Google SRE book recommended window for mature services). The error budget is the complement: a 99.5% SLO over 28 days permits 0.5% bad events, translatable to roughly 201 minutes of full equivalent outage. Burn rate measures how fast that budget is being consumed relative to the sustainable pace, 1.0 is exactly sustainable, 14.4 would exhaust a 28 day budget in about two days (the Google SRE book's recommended fast burn threshold for a 1 hour detection window). New Relic pre configures fast burn (short window, high multiplier, page immediately), slow burn (longer window, moderate multiplier, ticket, don't page), and error budget remaining alerts from these SRE book defaults; recalibrate the multiplier if you change your SLO window length, since a threshold calculated for 28 days is 4x too permissive on a 7 day window (formula: ).

The design discipline that keeps this from becoming pager fatigue: measure historical attainment before setting a target (an SLO above your actual historical performance guarantees permanent, ignored over budget alerts); enforce a severity contract in workflow routing, not per condition (Critical becomes PagerDuty; Warning becomes Slack; Informational becomes dashboard only); always configure the "issue resolved" notification alongside "issue created" (otherwise engineers keep troubleshooting an incident that already recovered); and use a supporting, non SLO FACET condition (e.g. per host error rate) routed to a lower severity destination to catch a single bad host before it accumulates into budget level damage, without double paging on the same underlying event the SLO alert will also eventually catch.

Prove it: Define one SLO (with its SLI as a NRQL query) for a real service, then create a multi signal alert condition that pages on meaningful budget burn, and write a short justification for the threshold/window choices and how you kept it from being noisy.

Level 10, Sampling, Cardinality, Cost, and Observability Architecture.

Capability: Design a cost conscious, defensible observability architecture for a multi service system: what to instrument fully, how to sample, what to prune, what retention tier to use.

Cluster: head based vs. tail based sampling / Infinite Tracing; drop/parsing rules and attribute pruning; high cardinality attributes and metric cost; the consumption model and Data Plus; data governance, what to keep vs. sample vs. drop.

Teaching

Four levers combine into a coherent observability architecture: sampling (which traces survive at all, and when the keep/discard decision is made), cardinality control (how many unique metric time series you create, and what that costs), drop/transform rules (surgical pipeline filters before data lands and bills you), and retention tiers (how long each data type is kept, and what extending that costs).

Head based sampling, New Relic APM's adaptive default, makes the keep/discard decision at the very first span, before anything is known about the request's outcome, targeting an adaptive number of traces per minute per service (e.g. the Java agent's historical default of 120/minute, check current agent docs). At low traffic this captures nearly everything; at high traffic it's blind to outcome, a rare 0.001% of traffic timeout has the same sampling odds as a routine fast request, and at genuinely high throughput it is almost certainly discarded. Tail based sampling defers the decision until the complete trace (or a timeout) has arrived, so it can deliberately keep every error, every outlier over a latency threshold, and a random sample of the rest. New Relic's managed implementation is Infinite Tracing: you stream 100% of spans to a New Relic hosted, AWS based trace observer, which buffers per trace, applies your rules, and forwards only the keepers to NRDB, you pay for what's retained, not for everything evaluated. It earns its cost specifically for high volume services where head based sampling would routinely discard the interesting 0.1%; for a low traffic service where head based sampling already captures nearly everything, it adds operational complexity without meaningful savings.

Cardinality is the number of unique attribute value combinations for a given metric within a measurement period. A metric tagged with service.name + http.method + http.status code + http.route has a cardinality that's the product across those dimensions; adding user.id (millions of values) explodes it past any practical budget. New Relic enforces per metric and per account cardinality budgets, exceed a per metric budget and rollup aggregation stops for that metric for the rest of the UTC day (raw data still arrives and remains queryable, just without the fast pre aggregated rollups that make dashboards cheap and fast). The fix toolkit: metric aggregate pruning rules (exclude a specific attribute like container.id or request.id from rollup aggregation while retaining it on raw metric data, useful when you want it available for raw per trace debugging but not exploding rollups), or dropping the attribute entirely if it has no query value at all.

Drop rules / Pipeline Control: the legacy mechanism (NRQL drop rules via NerdGraph) applied a WHERE clause to incoming data and discarded matches; as of mid 2025/2026 this is end of life for new customers, replaced by New Relic Control's Pipeline Control, a Gateway (self hosted, OTel Collector based, deployed in your own infrastructure, intercepting telemetry before it leaves your network, the cheapest place to cut volume, since bytes that never cross the wire cost nothing) and a Cloud option (New Relic applies your rules server side at ingest, before NRDB). Rules organize into sample rate, filter, and transform categories, configured via UI or YAML.

Data governance is a discipline, not a one time task: for every attribute, ask who actually queries it (if nobody has faceted or filtered on it in 90 days, it's likely noise); whether its cardinality is helping (http.route, useful for faceting; user.id, toxic on metrics, fine on events/spans/logs where you search rather than aggregate); what the blast radius is if it's lost (regulatory audit trails vs. nice to have); and what retention it actually needs (most operational debugging happens within 24, 48 hours; SLO trending needs weeks; compliance logs may need years, match retention to purpose, since Data Plus's extended retention costs more per GB and should only be paid for data you genuinely query at that age).

The consumption model has two axes, data ingest (GB/month, with a free allowance and a per GB rate above it) and user seats, and Data Plus is the higher tier unlocking extended retention, higher query concurrency/limits, HIPAA/FedRAMP eligibility, and export. All specific figures here are explicitly moving targets, every number in this level should be treated as illustrative and re verified against current pricing and cardinality limit docs before being used in a real budget.

The architectural workflow: map every service's estimated request volume, spans/request, log lines/request, and custom metrics to find your top ingest contributors; choose sampling per service (low traffic becomes head based at high rate is fine; high traffic with rare important errors becomes evaluate Infinite Tracing; high traffic with common, reproducible errors becomes head based plus an explicit "keep all error traces" override may suffice without Infinite Tracing); audit every custom metric attribute into keep rollup / keep raw only / drop buckets and configure pruning or drop rules accordingly; define a retention tier per data type against a documented minimum useful window; build a cost spreadsheet (data type no estimated monthly GB after sampling/drops no tier no estimated cost, every number stamped "verify against current pricing"); and write it all up as an Architecture Decision Record (ADR), context, the decision, alternatives considered, consequences (positive and negative tradeoffs stated explicitly), with a mandatory review cadence (quarterly ingest actuals vs estimate review via the NrConsumption event type, plus a trigger on any new service or major traffic change). The architecture is never "done", it's defensible only as long as someone keeps reviewing it against what actually happened.

Pitfalls at this level are expensive ones: building a cost estimate on stale pricing (always date stamp your numbers and re verify quarterly); assuming head based sampling will show you your errors (at high volume it almost certainly won't, the fix, for any meaningfully trafficked service, is an explicit keep all errors override or Infinite Tracing); tagging a metric with a user or session ID (the single most reliable way to blow a cardinality budget and break rollups account wide for the rest of the day); dropping data without testing the WHERE clause against live data first (drop rules are immediate and permanent, a "noisy health check" filter can also silently eat the one log line that would have explained a crash); and designing only for today's traffic, not for 3x growth six months from now (parameterize your sampling strategy and set an ingest budget alert on NrConsumption so a bill surprise arrives as a warning, not an invoice).

Prove it: Write an observability architecture decision record for a multi service system: what you instrument, sampling strategy (and where tail based Infinite Tracing earns its cost), which high cardinality attributes you keep vs. drop, retention tiers, and an ingest cost estimate, with explicit "verify against current pricing docs" callouts for every number.

Glossary.

Agent (APM agent), A language specific library added to an application process that auto instruments frameworks/DB/HTTP calls and ships telemetry to New Relic.

Alert condition, A NRQL query plus an evaluation window and threshold(s); crossing the threshold opens an incident.

Alert policy, A container grouping alert conditions and defining how their incidents consolidate into issues.

Anomaly detection / Anomaly threshold, A threshold mode using a trained seasonal model on historical data, firing when live values deviate from the predicted band, with optional upper/lower directionality.

Apdex, Industry standard 0, 1 satisfaction score, based on a threshold T (default 500ms).

APM, Application Performance Monitoring; the product area covering language agent instrumented services.

Attribute, A key value pair on any telemetry record; the universal unit NRDB is built from.

Auto instrumentation, An agent's or OTel SDK's ability to wrap framework/library calls automatically without manual code changes.

Baseline alert, An alert condition using a dynamic, historically computed expected range rather than a fixed number.

Billboard, A dashboard widget showing one aggregated value, optionally threshold colored.

Burn rate, Speed of error budget consumption relative to the sustainable pace; 1.0 = sustainable, 14.4 = exhausts a 28 day budget in 2 days.

Cardinality, Number of unique attribute value combinations for a metric; expensive on metrics, fine on events.

CLS (Cumulative Layout Shift), Core Web Vital measuring unexpected visual shift; good 0.1.

Cloud integrations, Polling/push connectors pulling cloud provider metrics (AWS/Azure/GCP) without an agent.

Consumption based pricing, Billing on data ingest (GB/month) + user seats (Full/Core/Basic).

Core Web Vitals, LCP, INP, CLS; Google defined browser performance/ranking metrics.

Dashboard / Dashboard widget, A named collection of NRQL backed chart panels arranged in a grid.

Data explorer, UI surface for browsing event types/metric names/attributes without hand writing NRQL.

Data ingest (GB), Primary billing unit: compressed telemetry volume written to NRDB per month.

Data Management Hub, UI section for viewing ingest volume, setting budgets, and configuring drop/Pipeline Control rules.

Data Plus, Higher tier add on: extended retention, higher query limits, compliance eligibility, export.

Data retention, How long telemetry is stored before purge; varies by data type and tier.

Dimensional metric, A Metric type data point with arbitrary queryable attribute dimensions.

Distributed tracing, Tracking a request across services via propagated trace context, stitched into a waterfall.

Drop rules, Ingest pipeline configuration discarding matching records/attributes before storage (superseded by Pipeline Control for new customers).

Entity / Entity explorer / Entity relationship, Any monitored thing (service, host, browser app, etc.) with a GUID; the explorer lists them all; relationships are the graph edges powering service maps.

Error budget, The permitted fraction of "bad" events under an SLO.

Error rate, Percentage/count of failed requests in a window.

Event / Event type, A discrete timestamped record; the "table name" it lives under in NRDB.

FACET, NRQL's GROUP BY; splits results per distinct attribute value (up to 5 attributes; defaults to top 10).

Full Platform user, The most capable, most expensive New Relic user seat type.

Golden signals, Latency, traffic/throughput, errors, saturation (Google SRE).

Head based sampling, Trace keep/discard decision made at the start of a request, before the outcome is known.

INP (Interaction to Next Paint), Core Web Vital for responsiveness; replaced FID in 2024; good 200ms.

Infinite Tracing, New Relic's managed tail based sampling product using a cloud trace observer.

Infrastructure agent, Host daemon reporting CPU/memory/disk/network/process metrics and forwarding logs.

Kubernetes monitoring, New Relic's cluster integration via the Helm chart (or an OTel native path).

Latency, Time from request received to response sent, usually as p50/p95/p99.

LCP (Largest Contentful Paint), Core Web Vital for loading; good 2.5s.

Log forwarding, Routing log streams to New Relic's Log API from an agent, shipper, or the infra agent.

Logs in context, Decorating logs with trace.id/span.id/entity.guid so the UI can pivot from a trace span straight to its logs.

Loss of signal, An alert setting firing an incident specifically because data stopped arriving.

MELT, Metrics, Events, Logs, Traces, New Relic's four telemetry types, all queryable via NRQL.

NerdGraph, New Relic's GraphQL API for programmatic configuration and data access.

NRDB, New Relic Database; the proprietary time series/event store underlying the whole platform.

NRQL, New Relic Query Language; the SQL like language behind every chart, alert, and dashboard.

Observability, The property of inferring internal system state purely from external outputs, including unpredicted questions.

OpenTelemetry (OTel) / OTLP, CNCF vendor neutral telemetry standard / its wire protocol; a first class New Relic ingestion path.

Parsing rules, Ingest time rules extracting structured attributes from unstructured log messages (Grok/JSON).

Percentile; the value below which N% of samples fall; the right function for tail latency.

Pipeline Control, New Relic's current data filtering/transform layer (Gateway + Cloud), replacing legacy drop rules.

Real User Monitoring (RUM), Instrumenting actual end user browsers/mobile apps (vs. synthetic probes).

Service level (SLI/SLO), SLI: the measured ratio of good to total events; SLO: the target attainment percentage over a window.

Session replay, DOM mutation recording of a real user session, privacy masked by default.

SINCE / UNTIL, NRQL time window clauses.

Span, A single timed operation within a trace; stored as a Span event with trace/parent/span IDs.

Static threshold, A fixed number alert threshold.

Tail based sampling, Trace keep/discard decision deferred until the complete trace is known.

Telemetry, The general term for metrics/events/logs/traces emitted by a system.

Template variable, A dashboard filter placeholder  substituted into widget queries.

Throughput, Requests/transactions processed per unit time.

TIMESERIES, NRQL clause splitting the time window into buckets for trend line output.

Trace / Trace context propagation (W3C TraceContext), The full request record across services / the header based mechanism (traceparent, tracestate) that ties spans together across process boundaries.

Trace observer, The AWS hosted endpoint powering Infinite Tracing; buffers and tail samples spans.

Transaction / Transaction trace, A single measured unit of work / a detailed recording of one specific slow transaction's segment waterfall.

uniqueCount, Approximate (HyperLogLog based) distinct value count.

Workflow (notification destination), Routes issues matching a filter to destinations (Slack, PagerDuty, etc.).

Workload, A user defined group of entities (e.g. everything in a checkout flow) aggregated into one health view.


Part 5. What Observability And Newrelic Are.

What Observability Is and Where New Relic Fits.
The map before the territory: before you click a single button, build the mental model, data flows in, lands in one place, and you ask it questions.

Tier: Beginner Lesson handle: Write a one page plain English map of New Relic: name the three moving parts (collection becomes NRDB becomes UI), explain in your own words why observability differs from old school metric dashboards, and list which of your systems you'd instrument first and why.

Intuition.

Imagine you run a restaurant. You have cameras in the kitchen, a receipt printer at every table, and a manager who walks the floor with a clipboard. Each one produces a different kind of signal, video, paper records, handwritten notes. But if those signals live in three separate places and you can only look at one at a time, you are going to be slow when something goes wrong. "The kitchen camera shows a fire, but the receipts are in the office and the manager's notes are in her pocket."

Old school monitoring is exactly that restaurant: you pick a few things you decided in advance were worth watching (CPU above 90%, response time above 2 s), set an alarm for each one, and wait for the alarm to ring. This works fine for problems you predicted. It falls apart completely for problems you did not predict, and in complex distributed systems, the interesting problems are almost always ones nobody predicted.

Observability is the property of a system that lets you answer arbitrary questions about its internal state purely by examining its outputs. The key word is arbitrary. You do not need to have predicted the question in advance. You instrumented the system richly enough that you can ask "why did checkout latency spike for users on iOS 18.2 in the Frankfurt region between 14:03 and 14:11?" and get an answer, even though nobody wrote an alert for that specific scenario.

New Relic is a cloud platform built to give your systems that property. It does three things:
Collect telemetry from your systems, via agents you install, SDKs you call, or the OpenTelemetry Protocol (OTLP) your existing pipelines already speak.
Store everything in a single, queryable database called NRDB (New Relic Database).
Let you ask questions through a unified UI: charts, dashboards, alerts, and an ad hoc query language called NRQL.

That is the whole platform. Everything else, APM, distributed tracing, log management, browser monitoring, infrastructure monitoring, is a different view into the same three part pipeline.

What's Actually Happening.

Part 1: Collection, Agents, SDKs, and OTLP.

Telemetry does not appear in New Relic by magic. Something running inside or alongside your process has to capture events, serialize them, and ship them over the network. New Relic calls these things agents, but the word is broader than it sounds.

Language agents (also called APM agents) are libraries you add as a dependency to your application. New Relic publishes first party agents for Java.NET, Node.js, Python, Ruby, PHP, and Go. Once installed and configured with your license key, an agent does several things automatically:
Wraps outgoing HTTP calls, database queries, and message queue operations to record how long each one took.
Captures error stack traces whenever an exception goes unhandled.
Samples a fraction of incoming requests as distributed traces.
Periodically flushes batches of metric summaries, event records, and span data to New Relic's ingest endpoints over HTTPS.

Infrastructure agents run as a system daemon (not inside your app process). They collect host level metrics, CPU, memory, disk I/O, network, plus metadata about which processes are running. Kubernetes users get a variant that scrapes pod and node metrics from the cluster.

OpenTelemetry / OTLP is increasingly the path organizations choose when they want to avoid vendor lock in at the instrumentation layer. OpenTelemetry is a CNCF project that defines vendor neutral APIs and SDKs for producing telemetry. New Relic exposes an OTLP endpoint; you configure your OpenTelemetry SDK or Collector to point at it, and the data lands in NRDB exactly as if a New Relic agent had sent it. The platform then synthesizes the same APM experience, golden signals, entity pages, distributed traces, from the OTLP payload. This means "New Relic agent" and "OpenTelemetry pipeline exporting to New Relic" are functionally equivalent ingestion paths for most use cases.

Beyond agents, New Relic also supports:
Integrations for cloud services (AWS CloudWatch metrics, Azure Monitor, GCP) that pull existing metric streams.
Flex, a lightweight YAML based agent extension that can turn any CLI command or HTTP endpoint into a metric source.
Browser and mobile agents, small JavaScript snippets or mobile SDK libraries that collect real user timing, JavaScript errors, and AJAX traces from end user devices.

The common thread: every collection method is doing the same job, capturing raw signal from a system and forwarding it to NRDB. The collection layer is deliberately thin; the value is in the store and the query layer.

Part 2: NRDB, One Store to Query Them All.

NRDB is New Relic's proprietary time series and event database. It is not Elasticsearch, not Prometheus, not ClickHouse, New Relic built it specifically to handle the volume and query patterns of telemetry data at scale.

The thing that makes NRDB unusual is that it stores every signal type, metrics, events, logs, traces (collectively called MELT in New Relic's terminology), in a single, unified store. You do not query "the metrics database" vs "the log database." You query NRDB, and you use the same query language (NRQL) regardless of what type of data you are asking about.

Every record in NRDB is an attributed time series record: a timestamp, a set of key value pairs (attributes), and one or more measured values. A web transaction event might have attributes like appName, httpResponseCode, duration, host, userAgent, and traceId. A log line might have message, level, service.name, span.id. A span from a distributed trace might have trace.id, parent.id, service.name, db.statement, duration. These all look structurally similar because they are: they are all attributed records in NRDB.

This is powerful for one specific reason: you can join across signal types in a single query. You can ask "show me the 99th percentile response time (a metric) for transactions that also produced an error log containing 'NullPointerException'." You could not do that if metrics and logs lived in separate databases with separate query interfaces.

NRDB is account scoped. Every piece of data that lands in New Relic is associated with an account ID. Larger organizations often have multiple accounts (prod, staging, different teams) and can optionally group them under a parent account for cross account querying and billing. This account model matters because NRQL queries, dashboards, and alerts are all account scoped by default.

Part 3: The UI, Asking Questions.

The New Relic UI is a collection of purpose built views that are all, underneath, running NRQL queries against NRDB and rendering the results. This is not a metaphor, you can click "View query" on almost any chart in the UI and see the raw NRQL that generated it.

The major UI surfaces you will encounter:

All Entities, An "entity" in New Relic is any monitored thing: a service, a host, a browser app, a Lambda function, a Kubernetes cluster. The entity list is your map of everything you're watching. Entities have health indicators based on recent telemetry, and clicking one takes you to its summary page.

APM & Services, The primary view for language agent instrumented services. Shows the four golden signals (throughput, error rate, latency, and saturation via Apdex) plus distributed trace summaries and a JVM/runtime tab where applicable.

Dashboards, Collections of charts you compose yourself. Each chart is a NRQL query rendered as a line chart, bar chart, table, billboard, or other visualization. Dashboards are how you build persistent situational awareness for a team.

Alerts & AI, Where you define conditions (NRQL queries with thresholds) that trigger notifications when something goes wrong. Alert policies group conditions; notifications go to channels (PagerDuty, Slack, email, webhooks).

Query Your Data (Data Explorer / NRQL console), The raw query interface. Type NRQL, get results. This is the power tool; everything else is a wrapper around it.

How Billing Works (Conceptually).

New Relic's billing model has two dimensions, and understanding both upfront saves surprises later.

Data ingest: You pay for the volume of telemetry data (in GB) that lands in NRDB each month. As of the time of writing, a meaningful free tier of data ingest is included per month (check current docs for the exact figure, it is on the order of 100 GB/month). Above that free tier, you pay a per GB rate that varies by your plan and retention tier. The "Data Plus" option offers longer retention and higher query limits at a higher per GB rate.

Users: You also pay per user, based on user type. New Relic has three user types:
Full platform users, access every UI capability; the most expensive type.
Core users, access a defined subset of capabilities (logs, infrastructure, some query tools) at a lower price point.
Basic users, free; can use limited features like dashboards shared with them.

Your total bill is roughly. The practical implication: you have two levers to control cost, how much data you send, and how many people need full access. This is why later lessons cover sampling, cardinality, and data filtering, those are cost levers, not just engineering preferences.

Monitoring vs. Observability, The Real Distinction.

This distinction is worth spending a minute on because the industry uses "monitoring" and "observability" interchangeably, and that sloppiness costs people real debugging time.

Monitoring is about known unknowns. You pick metrics that matter, set thresholds, and get paged when a threshold is crossed. It answers "is the thing I defined as a problem happening?" The implicit assumption is that you could enumerate the ways your system could fail. Monitoring works well when that assumption holds, for simple systems with predictable failure modes.

Observability is about unknown unknowns. It starts from the premise that complex distributed systems fail in ways you did not predict and cannot fully enumerate in advance. Instead of asking "did this specific thing break?", observability asks "given only the outputs of this system, can I reconstruct what happened?" The answer is yes, if you collected the right telemetry at sufficient richness (cardinality, resolution, completeness of context).

The practical difference: a monitoring dashboard tells you that latency is high. An observable system, with rich trace data, correlated logs, and dimensional metrics, lets you answer why latency is high, down to the specific service, endpoint, database query, or external dependency that is the bottleneck.

New Relic is a monitoring tool in the sense that it has dashboards and alerts. But it is designed for observability in the sense that NRDB stores high cardinality attributed events that you can query arbitrarily, not just check against predefined thresholds.

The Workflow (Copy This).

This is the mental workflow to run through every time you start using New Relic on a new system. It is not a click by click tutorial (that comes in L02); it is a sequence of decisions.

1. Define what "working" looks like for this system.
Before you instrument anything, articulate the user visible outcome you care about. "The checkout API returns a 200 in under 800 ms for 99% of requests." This will become your SLO in L09; for now it gives you a north star.

2. Identify the ingestion path.
Is this a service written in a language with a New Relic APM agent (Java.NET, Node.js, Python, Ruby, PHP, Go)? becomes Use the language agent.
Is this already instrumented with OpenTelemetry? becomes Configure the OTLP exporter to point at New Relic's endpoint.
Is this a host or container you want infrastructure level visibility on? becomes Install the infrastructure agent.
Is this a cloud service (RDS, S3, Lambda, etc.)? becomes Configure the cloud integration.

3. Install and verify collection.
After instrumenting, check "All Entities" in the UI. If the entity appears within a few minutes, data is flowing. If it does not appear, check the agent logs for connection errors before touching anything else.

4. Read the out of the box summary.
New Relic synthesizes a default APM summary page, throughput, error rate, Apdex, response time percentiles, top transactions, and a list of recent traces. Spend 15 minutes reading this page without clicking anything. Get comfortable with what it shows before you start customizing.

5. Identify the first question you cannot answer from the summary.
This is the move from monitoring to observability. Maybe the summary shows high latency but does not tell you which specific endpoint or downstream dependency is responsible. That is your first NRQL exercise (L04).

6. Write down which systems to instrument next and why.
Prioritize by: customer facing impact (frontend, checkout, auth), blast radius (shared services that many others depend on), and historical incident frequency. Document the rationale, you will revisit it when you revisit sampling decisions in L10.

Produce the Artifact.

Write a one page plain English map of New Relic for your own system. Use the template below and fill in the brackets with your actual context. Aim for 300, 500 words. It does not need to be polished, it needs to be yours.

Pitfalls.

Pitfall 1: Instrumenting everything at once.
It is tempting to install agents on every service immediately, especially when the New Relic UI makes it easy. Resist. Each agent sends data; data costs money. Start with your highest value services, understand what you are getting, then expand. A poorly scoped rollout can produce a large ingest bill before anyone has gotten value from the data.

Fix: Follow the prioritization in the workflow above. Instrument one or two services, verify they appear in the UI, read the summary pages, and confirm the data is useful before expanding.

Pitfall 2: Treating the default APM dashboard as the finish line.
The default summary page is designed to cover the common case. It does not know about your business logic, your SLOs, or the specific failure modes of your system. Teams that stop at the default dashboard are doing monitoring, not observability.

Fix: Treat the default dashboard as a starting point. As soon as you have a question it cannot answer, write a NRQL query to answer it (L04). Build dashboards that answer your questions (L07).

Pitfall 3: Confusing an alert with observability.
An alert fires when a predefined condition is met. It is a useful signal, but it is a coarse one. If your only response to an alert is to look at a dashboard of the same metrics the alert already told you about, you have not gained observability, you have just added a notification layer.

Fix: When an alert fires, practice drilling down: traces becomes spans becomes logs becomes the specific call that was slow. This is the investigation flow that L05 and L06 build out explicitly.

Pitfall 4: Assuming one account is always right.
If you put production and staging data in the same New Relic account, staging noise will pollute your production dashboards and alerts unless you filter on environment attributes in every query. If you put different teams in separate accounts without a parent account, cross team troubleshooting becomes painful.

Fix: Decide your account structure before you instrument more than one environment. A common pattern is: one account per major environment (prod, staging), grouped under a parent account for organization level visibility.

Pitfall 5: Ignoring the data type of what you are sending.
New Relic has distinct data types for metrics, events, logs, and spans. Each one has different cardinality limits, default retention periods, and query behavior. Sending everything as custom events (because events are flexible) when you actually need metrics is a cardinality and cost mistake.

Fix: Learn the MELT model at the conceptual level before you write custom instrumentation (L03 covers this in depth). For now: use the defaults the agent chooses; don't override data types until you understand the trade offs.

Pitfall 6: Skipping the entity model.
New Relic's UI is organized around entities, not raw data tables. If your service does not appear as an entity, most of the pre built UI surfaces (APM pages, service maps, alert conditions) will not work properly.

Fix: After instrumenting, verify that "All Entities" shows your service. If it does not appear within 5 minutes, check agent connectivity (license key, endpoint URL, network egress rules) before proceeding.

Terms Used.

Agent: A library, daemon, or process that collects telemetry from a system and forwards it to New Relic. Can be a New Relic first party agent or an OpenTelemetry pipeline exporting via OTLP.

Apdex: Application Performance Index. A standardized measure of user satisfaction based on response time thresholds: satisfied (T), tolerating (4T), frustrated ( 4T). New Relic uses it as one of the four golden signals on APM summary pages.

APM (Application Performance Monitoring): The New Relic product area that covers language agent instrumented services. The APM summary page shows golden signals, top transactions, error rates, and distributed trace samples.

Attributes: Key value pairs attached to a telemetry record in NRDB. Attributes are what make NRDB queryable in arbitrary ways, you can filter, group, and facet by any attribute on any record.

Entity: Any monitored thing in New Relic, a service, a host, a browser app, a Lambda function, a Kubernetes pod. Entities have health indicators and dedicated UI pages.

MELT: The four signal types New Relic ingests, Metrics, Events, Logs, Traces. All four land in NRDB and are queryable via NRQL.

Monitoring: The practice of watching predefined metrics and firing alerts when thresholds are crossed. Handles known unknowns well; breaks down for unknown unknowns.

NRDB (New Relic Database): New Relic's proprietary time series and event store. All telemetry from all signal types lands here. The query language is NRQL.

NRQL (New Relic Query Language): SQL like language for querying NRDB. Powers every chart, dashboard, and alert in the platform. Covered in depth in L04.

Observability: The property of a system that lets you understand its internal state purely by examining its external outputs (telemetry). The key characteristic: you can answer questions you did not predict in advance.

OTLP (OpenTelemetry Protocol): The wire protocol defined by the OpenTelemetry project for transmitting telemetry data. New Relic exposes OTLP endpoints, making it compatible with any OTel instrumented system.

OpenTelemetry (OTel): A CNCF open source project that defines vendor neutral APIs, SDKs, and conventions for producing telemetry. A first class ingestion path into New Relic alongside native agents.

Telemetry: The collective term for the data a system emits about itself, logs, metrics, traces, events. The raw material of observability.

User types (Full Platform / Core / Basic): New Relic's three user access tiers. Full platform users have access to all capabilities; Core users have access to a subset at a lower cost; Basic users are free with limited access. User count is a billing dimension alongside data ingest.

Going Deeper.

To solidify this lesson:
Read the official New Relic "Intro to New Relic" doc (docs.newrelic.com/docs/new relic solutions/get started/intro new relic/), it is short and matches the mental model here.
Read the NRDB overview doc (docs.newrelic.com/docs/data apis/get started/nrdb horsepower under hood/), 10 minutes, gives you a feel for scale and design decisions.
Skim the current pricing page (newrelic.com/pricing) so you know the actual per GB and per user numbers for your plan. Do not memorize them; just locate them.

What you are not ready for yet:
Writing NRQL queries (L04), you need to see data flowing first.
Understanding the entity relationship model in detail (L02), that requires having an instrumented service to look at.
Alerting design (L09), premature without understanding what good data looks like first.

Bridge to L02:
The next lesson gets data actually flowing. You will pick an instrumentation path (New Relic APM agent or OpenTelemetry), instrument a real service, and read the APM summary page the way New Relic intended: as a set of entities with golden signals, not just a collection of charts. The mental model from this lesson, collection becomes NRDB becomes UI, becomes concrete the moment you see your service appear in "All Entities" for the first time.


Part 6. First Apm Agent And The Entity Model.

Your First APM Agent and the Entity Model.
Get data flowing, then learn to read it: Install an APM agent or wire up an OpenTelemetry pipeline, watch your service appear as an entity, and understand every number on the summary page before touching a single alert.

Tier: Beginner Lesson handle: Instrument one real service (agent or OTLP), get it appearing as an entity, and produce an annotated screenshot tour explaining its golden signals, Apdex score, and slowest transaction, in plain language a non engineer could follow.

Intuition.

Imagine you own a restaurant. You want to know three things at a glance: how fast are orders reaching the table (latency), how many tables are being served right now (throughput), and how many plates are coming back to the kitchen uneaten (errors). You also want a single number that rolls all of this into a grade, a guest satisfaction score, so a manager can look at one dial instead of three.

That is exactly what New Relic's APM summary page shows you for a software service. The "restaurant" is your running application. The "health grade" is a number called Apdex. The kitchen orders are HTTP requests and background jobs. And the chef who keeps a precise log of every slow meal ticket, the one that took 12 minutes when every other meal took 2, is the transaction trace engine.

Before any of that data appears, someone has to install the measurement equipment. In a restaurant you might hire a mystery diner or mount cameras. In software you install an APM agent, a small library that runs inside your application process and streams telemetry to New Relic. As of 2025, 2026, you have two equally supported choices for that equipment:
A New Relic proprietary agent, one package per language (Node.js, Java, Python.NET, Go, Ruby, PHP). Drop it in, supply two config values, restart. Most web frameworks and database drivers are instrumented automatically with zero code changes.
An OpenTelemetry SDK + OTLP exporter, vendor neutral instrumentation that you point at New Relic's OTLP endpoint. New Relic normalises the incoming signals into the same APM experience you'd get from a proprietary agent.

Both paths land your service in the entity model, New Relic's way of saying "a named, trackable thing with a health status." Once you are in the entity model, the whole platform speaks the same language regardless of how the data arrived.

What's Actually Happening.

The agent's job.

When you add a New Relic agent to a Node.js or Python process, the agent monkey patches (wraps) the framework's request handling code at startup. Every incoming HTTP request becomes a transaction, a timed unit of work that the agent tracks from first byte received to last byte sent. Inside that transaction the agent also wraps outbound HTTP calls, database queries, cache operations, and message queue interactions into segments. The complete picture, transaction + its nested segments, is called a transaction trace when it crosses a slowness threshold.

All of this data flows out of your process over a background thread to New Relic's collector, where it lands in NRDB (the time series store you learned about in L01). Nothing the agent measures happens on the hot path; the instrumentation overhead is designed to be small enough that you leave it on in production.

The entity synthesis step.

Raw telemetry, spans, metrics, log lines, is not itself an "entity." New Relic runs a background process called entity synthesis that looks at the attributes on your telemetry. When it sees an attribute like service.name (OTLP) or appName (proprietary agent), it mints a service entity with a unique GUID (globally unique identifier). That entity is what appears in the entity explorer as a row with a name, a health badge, and a set of golden signals.

Entities are not permanent, they are synthesised from live telemetry and expire if no data arrives for a period (check current docs for the exact expiry window; it has historically been around 8 hours of silence). This is intentional: entities track living services, not ghosts.

An entity exists only while telemetry keeps arriving, it is synthesized, not declared.

What an entity knows about itself.

Every service entity carries:
Tags, key value metadata (environment, team, language, account ID, custom tags you add).
Golden signals, the three values that any reasonable on call engineer looks at first:
Response time (latency): the average time from request start to response end, in milliseconds.
Throughput: requests per minute (rpm), how busy the service is.
Error rate: percentage of requests that ended in an error response or an unhandled exception.
Apdex, a satisfaction score from 0 to 1 derived from latency.
Related entities, the services, hosts, and browser applications that New Relic has automatically linked to this entity based on call relationships.

Apdex explained precisely.

Apdex is an industry standard, not a New Relic invention. The formula is:

New Relic classifies each request against a threshold called T (the "tolerable threshold"):

The default T in New Relic is 0.5 seconds (500 ms). So a request that responds in 0.4 s is satisfied; one that responds in 1.8 s is tolerating; one that responds in 4 s or throws an exception is frustrated. You can, and should, tune T per application once you know your actual performance baseline. A score around 0.85, 0.95 is generally considered healthy; check New Relic documentation for current recommended ranges, as guidance updates with platform changes.

An Apdex of 1.0 means every single request was fast. An Apdex of 0.5 means half your users are frustrated. An Apdex near 0 is a production incident.

Transactions vs. transaction traces.

Transaction = a measured unit of work (every request is a transaction; they contribute to aggregate metrics).
Transaction trace = a detailed recording of one specific slow transaction, the stack of segments with individual timings. Not every transaction becomes a trace; the agent captures traces that exceed a threshold (by default the slowest requests, often above 4 no the average response time or above a configured absolute threshold). Traces are sampled so they don't flood your storage budget.

The Transactions page in the APM UI shows the aggregate view, "this endpoint accounts for 34% of your wall clock time." Clicking into a transaction trace shows the individual breakdown: "this specific request spent 820 ms waiting for a PostgreSQL query inside getUserById."

The Workflow (Copy This).

This workflow covers both the proprietary agent path (Node.js shown as the primary example) and the OTLP path. Follow whichever matches your situation; both end at the same place.

Prerequisites.
A New Relic account (free tier is fine for learning, check current docs for free tier data limits).
A running web service you can restart. A simple Express or Flask app is perfect; you do not need production traffic.
Your New Relic license key (also called an ingest key). Find it at: one.newrelic.com becomes your account menu (bottom left) becomes API keys becomes the key of type INGEST LICENSE.

Path A, New Relic Node.js Agent.

Step 1, Install the package

Step 2, Create the configuration file

Copy the template that ships with the package:

Open newrelic.js and set exactly two values:

Alternatively, skip the file entirely and use environment variables, New Relic agents honour these:

Step 3, Require the agent first

The agent must load before any other module so it can wrap frameworks and drivers. Add to your start command:

If you use require style rather than the CLI flag, add this as the very first line of your entry file:

Step 4, Generate traffic

The agent does not report anything until real transactions occur. Hit your endpoints a dozen times:

Step 5, Wait and check

Wait 2, 5 minutes. Go to one.newrelic.com becomes APM & Services. Your service should appear by the name you set in step 2.

Path B, OpenTelemetry / OTLP (language agnostic).

Use this path if you are already using OpenTelemetry instrumentation, if you want vendor portability, or if your language does not have a mature New Relic proprietary agent.

Step 1, Add OTel SDK and auto instrumentation packages

For Node.js as an example:

Step 2, Create a tracing bootstrap file

Step 3, Set the environment variables
Region note: New Relic has data centres in the US and EU. If your account was provisioned in the EU region, the endpoint is. Check your account settings if data does not appear.

Step 4, Start the app with the bootstrap

Step 5, Generate traffic and verify

Same as Path A, Step 4 and Step 5. The entity will appear under APM & Services with the same golden signals summary view.

Reading the Summary Page (both paths).

Once your entity appears, this is the annotated tour:

1. The header bar
Entity name, what you set in app name or OTEL SERVICE NAME. This is your key. Multiple instances of the same service should share the same name so their data aggregates.
Health badge, green/yellow/red, driven by alert conditions on this entity. No alerts configured yet means it shows "not configured." This is normal at this stage.
Environment tag, if you tagged the entity with, it shows here.

2. The Apdex chart (top left)

A time series chart of the Apdex score. The horizontal line is your configured T threshold. Dips below 0.85 are worth investigating. Flat 1.0 can mean either perfect performance or suspiciously low traffic, both are worth knowing.

3. The Web transactions time chart (top centre)

This shows average response time split by segment category: web (controller/handler), database, external calls, etc. The stacking is intentional, it tells you where time is being spent in aggregate. If the "database" band is taller than "web," your bottleneck is queries, not application logic.

4. Throughput chart (top right)

Requests per minute. Combine this with the response time chart: throughput rising while response time also rises often signals resource saturation. Throughput falling while error rate rises often signals an upstream dependency failure (you're returning errors so fast the response time looks good).

5. Error rate chart

Percentage of requests that errored. Clicking into this takes you to the Errors page where errors are grouped by class and message.

6. The Transactions tab

The table of all instrumented transactions sorted by impact (% of total wall clock time by default). This is how you find the one endpoint that is causing 60% of your latency budget even though it handles only 8% of your traffic. Each row shows:
Transaction name (usually format for web apps)
Average response time
Calls per minute
% of time

Click any transaction name to see its transaction traces, individual slow request recordings with the full segment waterfall.

7. A transaction trace (drill down)

When you click into a trace you see a waterfall:

Each bar represents a segment. The length represents time. This is where "the app is slow" becomes "the query is slow and the payment service call is serially awaited."

Produce the Artifact.

Your deliverable for this lesson is an annotated screenshot document, a short written tour of your own service's APM summary page. It does not need to be pretty; it needs to demonstrate that you can read what you are looking at.

Fill in this template after following the workflow above:

Pitfalls.

Pitfall 1: The agent is not the first require

If you load Express, Knex, or any other framework before, the agent cannot wrap those libraries. You will see partial or missing instrumentation, some routes tracked, others not. The agent must be the absolute first module loaded.

Fix: Move to line 1 of your entry file, or use the CLI flag consistently.

Pitfall 2: Wrong or missing license key

The agent starts silently and logs to newrelic agent.log in your working directory. If data does not appear after 5 minutes, check that file. A 403 or 401 error in the log means the key is wrong or missing.

Fix: Verify the key at one.newrelic.com becomes API keys. Make sure there are no extra spaces or newline characters copied into the config.

Pitfall 3: No traffic = no entity

The entity only appears after at least one transaction is recorded. If you start the agent and immediately check the UI, nothing will be there yet.

Fix: Generate real HTTP traffic, wait 2, 5 minutes, then check. If using curl in a loop, make sure the endpoint actually runs application code (health check endpoints that bypass middleware may not create meaningful transactions).

Pitfall 4: Two services with the same name

If you run a staging and a production service with the same app name, their data merges into one entity. This produces confusing metrics, production errors mixed with staging load tests.

Fix: Use distinct names: vs, or use the environment tag to separate them (though at time of writing the entity is still distinguished primarily by name and account, not environment tag alone, check current docs for entity isolation options).

Pitfall 5: Apdex T never tuned

The default T of 0.5 s is a guess. For a batch processing service that legitimately takes 3 seconds, a T of 0.5 s means your Apdex will always be terrible, not because the service is broken, but because the threshold is wrong.

Fix: After one week of normal operation, look at your p50 and p95 response times. Set T to roughly your p50. A 95th percentile response at 4T or below is a reasonable target. You adjust T at: one.newrelic.com becomes APM & Services becomes your app becomes Application settings.

Pitfall 6: OTLP endpoint region mismatch

If your New Relic account is in the EU data centre and you send to the US endpoint, data is rejected silently or with a 403.

Fix: Check your account's region in the account settings UI. EU accounts use.

Pitfall 7: Confusing "transactions" with "traces"

Newcomers often use these words interchangeably. In New Relic's vocabulary they are distinct: every request is a transaction (contributes to aggregate metrics), but only some transactions produce a trace (a detailed segment by segment recording).

Fix: When discussing data in New Relic, use "transaction" when talking about the aggregate view (throughput, average latency, error rate) and "trace" when talking about a specific captured request recording.

Terms Used.

Agent
A language specific library that runs inside your application process, automatically wrapping frameworks and drivers to capture telemetry without code changes. Examples: newrelic npm package, newrelic Python package, New Relic Java agent JAR.

OTLP (OpenTelemetry Protocol)
The wire protocol used to send OpenTelemetry signals (traces, metrics, logs) to a backend. New Relic accepts OTLP natively at a dedicated endpoint, making it an alternative ingestion path to the proprietary agent.

Entity
Any monitored "thing" that New Relic synthesises from telemetry attributes, a service, a host, a browser application, a Lambda function. Each entity has a unique GUID and appears in the entity explorer. Entities are synthesised from live data; they expire when telemetry stops arriving.

Entity GUID
A globally unique identifier assigned to each entity by New Relic's synthesis pipeline. You will see GUIDs when using NerdGraph (New Relic's GraphQL API) to query or link entities programmatically.

Entity Explorer
The UI surface at one.newrelic.com becomes All entities that shows all synthesised entities in your account. You can filter by type, tag, health status, or search by name.

Golden Signals
The three most universally useful indicators of service health: latency (response time), throughput (requests per minute), and error rate. A fourth signal, saturation, is typically visible via infrastructure monitoring rather than APM. Coined by Google SRE.

Apdex
Application Performance Index. An industry standard score (0, 1) representing user satisfaction with response time. Calculated from three zones (satisfied, tolerating, frustrated) relative to a configurable time threshold T. A score of 1.0 means all users were satisfied; lower scores indicate proportional degradation.

T (Apdex Threshold)
The time boundary used in Apdex calculation. Requests faster than T are satisfied; requests between T and 4T are tolerating; requests slower than 4T or that error are frustrated. Default in New Relic is 500 ms.

Transaction
In APM, a single measured unit of work, typically one HTTP request/response cycle or one background job execution. Transactions aggregate into the metrics you see on charts.

Transaction Trace
A detailed recording of one specific slow transaction, showing every timed segment (database queries, external calls, custom segments) in a waterfall view. Captured by the agent when a transaction exceeds a slowness threshold.

Segment
A timed unit of work within a transaction, a database query, an outbound HTTP call, a template render, or any custom instrumented block. Segments are the rows in a transaction trace waterfall.

Auto instrumentation
The agent's ability to wrap popular libraries (Express, Django, JDBC, Redis, etc.) automatically at startup without requiring any changes to application code.

Entity Synthesis
New Relic's background process that inspects attributes on incoming telemetry and mints entity records with GUIDs and tags. This is what turns raw spans and metrics into the named services you see in the UI.

Going Deeper.

Now that you can get data flowing and read the summary page, the natural next question is: what is all this data, structurally? When you see a chart of response time, what kind of record is being queried? When you see a trace, where does it live?

The answer is in the platform's data model, the MELT taxonomy (Metrics, Events, Logs, Traces) and how NRDB stores and indexes them. Understanding this model is what turns you from a dashboard consumer into someone who can write their own queries, build custom charts, and alert on exactly the signal they care about, rather than whatever the pre built pages happen to show.

L03, The Data Model: MELT, Attributes, and NRDB is the conceptual spine of everything else. Once you see that metrics, events, logs, and spans are all attributed records in one store, the rest of the platform becomes one idea applied repeatedly.


Part 7. The Melt Data Model And Nrdb.

The Data Model: MELT, Attributes, and NRDB.
One store, four shapes: every signal your system emits, whether a counter, a page load event, a log line, or a span, lands in NRDB as a row of key value pairs you can query with NRQL.

Tier: Novice Lesson handle: Produce a reference table mapping each of your instrumented data sources to its MELT type and the NRDB event/metric name it writes to, plus the five attributes you'll most often filter on, verified by finding each in the data explorer.

Intuition.

Imagine a single, gigantic spreadsheet in the sky. Every column is an attribute, a key value pair like or. Every row is one telemetry record: one transaction, one log line, one CPU reading, one span. The rows are never stored in separate silos; they all live in the same place. The only thing that differs between a metric and a log entry is which columns that row has filled in.

That spreadsheet is NRDB, the New Relic Database. NRQL is the language you use to ask questions of it. The four shapes those rows come in are Metrics, Events, Logs, and Traces, MELT for short.

This is the most important mental model in the entire platform. Once you internalize that everything is "rows with attributes," you will never again be confused about why dashboards, alerts, and data explorer all look similar, they are all just different ways to write a SELECT against the same store. Every lesson from here forward is one variation on that idea.

What's actually happening.

NRDB: the physical reality.

NRDB is New Relic's proprietary, columnar, time series oriented database. It is append only: records are immutable once written. It partitions data by account, by time, and by event type, the name of the table a row belongs to. When you write in NRQL, Transaction is an event type, the name of the partition you are querying.

NRDB is optimized for:
High cardinality, schema on write data (you can add new attribute names on the fly; no migrations)
Aggregate queries at petabyte scale in under a second
Time bounded scans (every query must specify a time window, even if implicitly)

Data enters NRDB through one of several ingest paths, agents, the Telemetry SDKs, the Metric/Event/Log/Trace APIs, or the OpenTelemetry Protocol (OTLP) endpoint. Once inside, all rows are queryable through the same NRQL interface regardless of which path they arrived on.

The four MELT types in detail.

M, Metrics.

What they are: Pre aggregated numeric measurements over time. Instead of storing every individual measurement, the platform stores a roll up: a count, a sum, a min/max, and sometimes a histogram bucket for a given interval.

Three sub types you need to know:

Where they live in NRDB: The Metric event type. This is different from every other MELT type because Metric is a special first class type with its own query syntax. You query it like this:

Notice you name the metric name (http.server.duration) as an argument to the aggregation function, not as the event type. This is the most common confusion for newcomers.

Dimensional metrics: Modern New Relic metrics carry arbitrary key value attributes, dimensions, so you can FACET on them just like any other data. works. Older "metric timeslice" data (from legacy APM agents) predates this model and is less flexible; you will encounter it in the APM UI but it is being phased toward dimensional metrics.

Why metrics and not raw events? Metrics are cheap to store long term because they are pre aggregated. You lose the individual data points, but you gain the ability to keep the data for months or years at reasonable cost. If you need individual data points, you want Events or Spans.

E, Events.

What they are: Discrete records representing something that happened, a completed HTTP transaction, an error, a deployment, a browser page load. Each event is one row in NRDB with a full set of attributes captured at the moment it occurred.

Key event types you will see immediately:

How events are queried:

Every column name in that query, duration, appName, request.method, is an attribute on the Transaction event type. You can discover all available attributes for any event type in the data dictionary  or by clicking any chart in the UI and selecting "View query."

Default vs. custom attributes: Agents write a fixed set of default attributes automatically (appName, duration, error, host, transactionType, etc.). You can add your own with agent APIs:

Custom attributes appear on the same event row and are immediately queryable. There is a limit on the number of custom attributes per event and on total attribute value size, check the current docs for exact figures, as these limits are updated periodically.

L, Logs.

What they are: Arbitrary text or structured (JSON) records emitted by your application or infrastructure, enriched with metadata and stored in NRDB.

Where they live: The Log event type (sometimes you will also see it referred to as the Log data type in UI labels). Querying looks like this:

Important attributes on Log:

The trace.id and span.id attributes are the magic behind logs in context: when your APM agent injects trace correlation into logs (covered in L06), these attributes are written automatically, and the New Relic UI can jump from a trace's waterfall view directly to the correlated log lines without you doing anything extra.

Logs can be ingested via:
The New Relic infrastructure agent's log forwarding capability
Fluent Bit / Fluentd plugins
The Log API (HTTP)
OpenTelemetry log exporters
Direct APM agent log forwarding (recent agent versions support this natively)

T, Traces.

What they are: Distributed traces are not a single event type; they are composed of individual spans, each of which is a Span event in NRDB. A trace is a tree of spans sharing the same trace.id.

Where spans live: The Span event type.

Key span attributes:

The distributed tracing UI reconstructs the waterfall view by loading all Span records with the same trace.id and building a tree from parent.id relationships. Under the hood it is just a NRQL query. You can replicate the same query yourself in the data explorer.

A raw Span row, the same attributed record shape as every other MELT type, just with tree building fields on it:

One span, one row, parent.id is the only field that turns a flat table into a tree.

Why the Metric type is special.

Most of the MELT types, Events (including Spans and Logs), use the same query syntax. Metrics are different because many distinct metric series all live under the single Metric event type, distinguished by their metric name (e.g., http.server.duration, system.cpu.usage, apm.service.transaction.duration).

This means:

The reason for this design is that dimensional metrics must support arbitrary cardinality label sets across thousands of series without creating thousands of separate event types. One Metric table with a metricName column (plus all the dimension attributes) is far more efficient than one event type per metric.

When you see infrastructure data in NRQL, you may encounter both forms: older infrastructure agents wrote to event types like SystemSample; newer agent versions and OTel pipelines write to with metric names like system.cpu.usage.idle. Both exist in the platform simultaneously during transitions. The data explorer will show you which one your environment uses.

Attributes: the universal thread.

Every record in NRDB, regardless of MELT type, is a set of attributes: typed key value pairs. Attribute types include string, numeric (long or float), and boolean. There is no schema enforcement at write time; the schema is inferred from what was actually written.

Cardinality is the number of distinct values an attribute can have. host might have cardinality 50 (you have 50 hosts). userId might have cardinality 10 million. High cardinality attributes on metrics are expensive because each unique combination of dimension values creates a separate metric series. High cardinality attributes on events are fine because events are point in time records, not ongoing series.

This distinction, cardinality is only a cost problem for metrics, not events, is one of the most practically important things to understand about the data model. It informs architectural decisions in L10.

The entityGuid attribute is worth calling out specifically. Many records, Transactions, SystemSamples, Spans, even Logs when logs in context is configured, carry an entityGuid attribute. This is the globally unique identifier for the entity (service, host, browser app) that produced the record. It is how the platform joins data from different event types: when the APM summary page shows the host CPU underneath the throughput chart, it is effectively doing a join across Transaction and SystemSample.

The workflow (copy this).

This procedure builds your personal MELT reference table by looking up real data in your account. You need a New Relic account with at least one APM agent running (set up in L02).

1. Open the data explorer.
Navigate to Query your data in the left nav, then select Data explorer (the tab that shows event types as a list). Alternatively, go directly to.

2. Find your Transaction events.
In the data explorer, click Events and then type Transaction in the search box. Select it. You should see a count chart. Click Dimensions to see a sample of the attributes on these rows. Note the names, especially appName, duration, error, transactionType, and request.uri. Write them down.

3. Confirm your app name.
Click Filter and add. Confirm the chart shows data. This is your most common filter attribute.

4. Find your Metric data.
Switch to Metrics in the data explorer. Type a metric name prefix relevant to your stack, for a Node.js APM agent, try apm.service; for OpenTelemetry, try http.server. Expand a metric and look at its dimensions (attributes). Note which ones repeat across metrics: entity.name, transactionType, httpResponseCode equivalents.

5. Find your Log data.
If you have log forwarding configured, click Logs in the top nav. Search for a recent error message. Click any row to expand it and see all attributes. Note hostname, level, service.name, and whether trace.id is present (it will be if logs in context is active).

6. Find your Span data.
Go to Distributed tracing in the left nav. Click any trace. In the waterfall view, click any span, then click Attributes in the right panel. You are looking at the raw Span event attributes for that row in NRDB.

7. Verify with raw NRQL.
Open the NRQL console. Run:

Expand the single result row. Every key you see is an attribute you can filter, facet, or aggregate on. Now repeat for.

8. Fill in the reference table (see next section).

Produce the artifact.

Copy this table into your notes or a doc, then fill in the right hand columns based on what you found in the data explorer. The example values shown are for a fictional Node.js e commerce backend; yours will differ.

The lesson handle is complete when: you have filled every row with real values from your account, and you can find each attribute name in the data explorer or data dictionary to confirm it exists on that event type.

Pitfalls.

Pitfall 1: Querying metrics with event syntax.

The fix: whenever you want a metric by name, the event type is always Metric. The metric name is an argument to the aggregation function.

Pitfall 2: Expecting metrics to have individual data points.

If you run you will get aggregate records, not the raw measurements. Dimensional metrics are pre aggregated at the source or at ingest. If you need per request latency values (not averages), query instead, that gives you one row per request.

Pitfall 3: Confusing Span the event type with the APM "Transactions" concept.

Every distributed trace span is a Span event. But a web transaction in APM also produces a Transaction event and potentially a root Span event. They overlap but are not the same row. The Transaction event has APM specific computed attributes (Apdex score, error rate for that single request) that the Span does not. Use Transaction for APM style aggregate analysis; use Span for trace reconstruction and latency decomposition.

Pitfall 4: Adding high cardinality dimensions to metrics.

If you push a custom metric and tag it with userId, you will create one metric series per user. At millions of users this becomes astronomically expensive and may hit cardinality limits. For per user data, use a custom event  instead. Save metric dimensions for low cardinality labels: environment, region, service, status code class (2xx/4xx/5xx, not the exact code), tier.

Pitfall 5: Forgetting that logs are not automatically correlated.

You can search logs fine without logs in context, but the trace.id and span.id attributes will only appear if your APM agent is configured to inject them, or if you are sending structured logs with those fields populated. Without correlation, logs are just a text search tool. With it, they become a first class investigation signal. Configuration is covered in L06.

Pitfall 6: Mixing up the legacy metric timeslice format with dimensional metrics.

Legacy APM agents stored metrics as "timeslice data", a proprietary compressed format exposed in the UI as golden signal charts. These are queryable via but with some restrictions (they use newrelic.timeslice.value internally, with metric names like HttpDispatcher). Modern agents and OTel pipelines produce genuine dimensional metrics with full FACET support. If a FACET clause on a metric returns no data, suspect you are hitting timeslice data. The fix is to upgrade the agent or migrate to OTel.

Pitfall 7: Assuming all event types are listed in the UI.

The data explorer shows the event types that have received data in the selected time window. If a service has been quiet for 24 hours, its event types may not appear in the list even though historical data exists. To query historical data, extend the time window in NRQL explicitly.

Terms used.

NRDB (New Relic Database)
The proprietary append only, columnar database that stores all telemetry ingested by the New Relic platform. Everything you query with NRQL is a query against NRDB.

MELT
Acronym for the four telemetry signal types: Metrics, Events, Logs, Traces. Every signal type is stored in NRDB as attributed records, but each has a distinct structure and query pattern.

Event type
The "table name" in NRDB. Examples: Transaction, Span, Log, SystemSample. In NRQL this appears after FROM. The Metric type is a special event type that holds all dimensional metrics across all metric names.

Attribute
A key value pair attached to a NRDB record. The key is a string (the column name); the value is a string, number, or boolean. Attributes are the things you filter (WHERE), group by (FACET), and aggregate.

Default attribute
An attribute written automatically by an agent or platform component. You get these for free and do not have to configure anything. Examples: appName, hostname, duration, transactionType.

Custom attribute
An attribute you add via the agent API (e.g., addCustomAttribute, recordCustomEvent). Immediately queryable once written. Subject to per event and account level limits.

Dimensional metric
A metric stored in the Metric event type that carries arbitrary key value dimensions (attributes). As opposed to legacy metric timeslice data, dimensional metrics support full FACET, WHERE, and aggregation semantics.

Metric sub types: gauge, count, summary
The three shapes a dimensional metric can take. A gauge is a point in time snapshot (CPU percent right now). A count is a delta (requests since the last flush). A summary is a pre computed distribution (total + count + min + max over an interval).

Cardinality
The number of distinct values an attribute (or combination of attributes) can have. High cardinality is expensive for metrics (each unique combination becomes a separate series) but is fine for event data.

entityGuid
A globally unique identifier for an observed entity (service, host, browser app). Appears across multiple event types and is how the platform joins data from different signals about the same entity.

trace.id
The W3C standard (and New Relic) attribute that groups all spans and correlated log lines belonging to one end to end distributed request.

Logs in context
The feature that injects trace.id and span.id into log records, enabling the UI to correlate log lines directly with trace spans. Covered in depth in L06.

Data dictionary
New Relic's official reference listing all default event types and their default attributes, at. Your first stop when you need to know the exact attribute name for something.

Schema on write
NRDB's approach to data structure: there is no predefined schema. Attribute names and types are inferred from what is actually written. You can add new attributes at any time without a migration.

Going deeper.

Immediate next steps:
Read the data dictionary for the event types you queried in the workflow above., search for Transaction and browse every attribute. This is the most efficient way to discover what is available before you need it.
Query the Metric type directly. Run to see every metric name being ingested into your account. This is the fastest way to discover what your OTel or infrastructure agents are actually sending.
Explore the ingest pipeline docs if you want to understand what happens between your agent emitting data and it appearing in NRDB, the pipeline control docs cover parsing, enrichment, and filtering at ingest.
Try the Events to Metrics service. Once you understand why metrics are cheaper than raw events for long term trends, you may want to create metric roll ups from high volume event streams. This is an intermediate topic but worth knowing exists.

Bridge to L04 (NRQL):

Now that you know every signal is a row of attributes in NRDB, the next question is: how do you ask precise questions of those rows? L04 is entirely about NRQL, the SELECT language that powers every chart, dashboard, and alert in the platform. With the MELT model in your head, NRQL will feel like a natural extension: you already know the nouns, and L04 teaches you all the verbs.

Sources consulted while writing this lesson:
New Relic data types: MELT documentation
Metric data structure
Query the Metric data type
Events reported by APM
Default infrastructure monitoring data
Span attributes in distributed tracing
New Relic attribute dictionary
Use dimensional metrics to query infrastructure


Part 8. Nrql Querying The Platform.

NRQL: Querying the Whole Platform.
The single language underneath everything: NRQL powers every chart, alert, and dashboard in New Relic, learn it once and you can ask any question your data can answer.

Tier: Novice Lesson handle: Write five NRQL queries against your own data that answer concrete questions (e.g., "p95 latency by endpoint over 24h", "error count faceted by host"), each using a different function or clause, and explain what each row of output means.

Intuition.

Imagine you are the world's most patient librarian. Your library is NRDB, the New Relic Database, and every piece of telemetry your system has ever emitted is a book on its shelves: transactions, spans, log lines, infrastructure samples, browser events, everything. The books are organized by type (the event type is the shelf label), and every book has a set of sticky note attributes on its cover: hostname, duration, error, httpResponseCode, and so on.

NRQL is your way of asking the librarian questions. Not "show me the third shelf on the left," but questions like:
"How many books about errors arrived in the last hour, grouped by which application shelved them?"
"What was the average weight of all Transaction books over the past 24 hours, plotted minute by minute?"
"Which 10 endpoints had the heaviest books, the slowest p95 response times, this week?"

The librarian goes off, counts and weighs and groups, and returns a table. That table is the raw output of every NRQL query. When you add it to a dashboard, New Relic renders it as a chart. When you attach it to an alert, New Relic evaluates the number every evaluation window. But the query itself is always just a question that returns a table.

This is the mental model to hold: NRQL is SQL shaped, targets a specific event type, aggregates or filters attributes, and returns a table that the rest of the platform renders in context. The clicking you do in the UI is just a query builder writing NRQL on your behalf. Once you can write the query yourself, the builder becomes optional.

What's actually happening.

The anatomy of a NRQL query.

Every NRQL query has the same skeleton:

SELECT and FROM are mandatory. Everything else is optional, but the order matters, you cannot write WHERE before FROM, for example.

FROM names the table in NRDB. Common built in event types you will query constantly:

You can also query custom event types your application sends via the Event API.

SELECT picks what you want to know. The most important thing to understand is that you almost never want raw rows, you want aggregations. A raw against Transaction over 24 hours might return millions of rows. An aggregation like returns exactly two numbers. Aggregations are what charts and alerts use.

The aggregation functions you will use most., total number of matching events. The denominator of almost every rate calculation., arithmetic mean. Good for typical case latency, but misleading when outliers exist (a single 30 second timeout inflates the average without being visible)., returns the value at the Nth percentile. answers: "95% of requests completed faster than X." This is the right function for latency; use it instead of average whenever tail behavior matters to users., the count of distinct values seen for an attribute. Use it to count unique users, unique hosts, or unique error classes., divides an aggregated count by a time denominator, giving you a per unit time rate. on Transaction gives requests per minute. This is the canonical way to express throughput in NRQL., total of a numeric attribute. More useful for counters (bytes sent, errors emitted) than for latency., the most recent value seen for an attribute in the time window. Good for "what is the current version deployed on each host.", an inline filter applied to a single column while other columns see the full data set. The canonical use is computing an error rate.

FACET: splitting the answer by a dimension.

tells NRQL: "give me one row of results per distinct value of hostname." It turns a single aggregate number into a leaderboard. You can facet by up to five attributes simultaneously, gives you one row per (app, host) pair. By default, NRQL returns the top 10 groups; add (capped at a platform limit, check current docs for the exact ceiling) or a specific number up to that cap to see more.

FACET results are sorted by the first SELECT value descending by default. You can override this with.

TIMESERIES: plotting over time.

Without TIMESERIES, a query covering the last 24 hours collapses all 24 hours into a single row, one number. With TIMESERIES, it splits those 24 hours into buckets and returns one row per bucket. gives 24 rows; gives 288. When you combine FACET and TIMESERIES, you get a multi series chart: one line per facet value, plotted over time. This is how every "lines by host" chart is built.

If you omit the bucket size, NRQL chooses an automatic bucket size based on the time window. This is usually fine for exploratory queries.

SINCE and UNTIL: defining the time window.

is the most common time clause, it sets the query start to one hour before now. You can also write, or an absolute timestamp like. UNTIL sets the end (default: now). Some useful forms, midnight local time to now, a window that ends yesterday, current window vs. the same window last week (returns two rows)

The platform limits how far back you can query based on your data retention settings (check current docs for your plan's retention tiers). Querying beyond your retention window returns an empty result, not an error.

Querying the Metric type.

The Metric event type is different from the others. It stores dimensional metrics, pre aggregated, named measurements with a set of dimension attributes. You query it with a slightly different pattern:

APM also exposes legacy metric timeslice data under names like apm.service.transaction.duration. You can query these with functions like average, sum, or rate directly against the metric name:

The critical rule: you cannot mix Metric queries with event type queries in the same SELECT statement. Each query targets exactly one FROM source. If you want to correlate an APM metric with a Transaction event on a dashboard, you use two separate queries, two tiles side by side.

How the output table maps to charts and alerts.

The output of every NRQL query is a table:
No FACET, no TIMESERIES becomes one row, one or more columns becomes renders as a "billboard" (big number).
FACET, no TIMESERIES becomes N rows (one per facet value), columns are your SELECT expressions becomes renders as a table or bar chart.
TIMESERIES, no FACET becomes one row per time bucket becomes renders as a single line chart.
FACET + TIMESERIES becomes one row per (facet value, time bucket) becomes renders as a multi line chart.

Alert conditions evaluate the first numeric column of the table. If you have a faceted alert, each facet value is evaluated independently, New Relic calls these "faceted alerts" and fires a separate incident per breaching facet value.

The workflow (copy this).
Open the query console. In the New Relic UI, click Query your data in the top navigation (or press the keyboard shortcut if you have one bound). The NRQL console opens with a blank editor and a time picker.
Identify your event type. Ask: what kind of telemetry contains the thing I want to measure? For application latency: Transaction. For errors: TransactionError. For logs: Log. For host CPU: SystemSample. If you are unsure, type and run it, NRDB returns all event types that have reported data in the last week.
Write a baseline count query. Before aggregating anything interesting, confirm data is flowing:

If this returns zero, something is wrong with ingestion. Diagnose that first.
Add your aggregation. Replace with the function that answers your question. Start simple; add complexity one clause at a time.
Add a WHERE filter to scope to the entity you care about:
Add FACET to split by a dimension you care about (endpoint, host, HTTP status code, region).
Add TIMESERIES to turn the aggregate into a trend line. Use to let NRQL choose the bucket size.
Tune SINCE/UNTIL. Start with for exploratory work. Widen to once you know the query is fast.
Read the table before adding it to a dashboard. Understand every column header and every row. If a row surprises you, click into it, the data explorer often lets you drill down.
Save to a dashboard. Click Add to dashboard and choose an existing dashboard or create a new one. The query is stored verbatim; changing the dashboard time picker overrides the SINCE/UNTIL in the query.

Produce the artifact.

Your deliverable for this lesson is five NRQL queries written against your own account data, each targeting a different aggregation function or clause, with a plain English explanation of what each row of output means.

Use the template below. Fill in the bracketed placeholders with values real to your environment.

Query 1, Throughput over time (rate).

Question I'm answering: How many requests per minute is my service handling, and how has that changed over the last 24 hours?

What each row means:
Each row is one time bucket (NRQL chose the bucket size automatically). The single column is the number of Transaction events that arrived in that bucket, divided by the bucket width in minutes. A bucket showing means your service handled 142 requests per minute on average during that interval. A sudden drop to is not a good sign.

Render as: Line chart. One line, one series.

Query 2, p95 latency by endpoint (percentile + FACET).

Question I'm answering: Which API endpoints are slowest at the 95th percentile right now?

What each row means:
Each row is one transaction name (usually the route or controller action, like ). The column tells you the duration threshold below which 95% of all requests to that endpoint completed. A row showing becomes means that 95% of order listing requests finished in under 1.84 seconds, and 5% took longer. The rows are sorted by p95 descending, so the worst offenders appear first.

Render as: Bar chart or table.

Query 3, Error count by host (count + FACET).

Question I'm answering: Are errors distributed evenly across hosts, or is one host responsible for a disproportionate share?

What each row means:
Each row is one hostname. The column is the total number of unhandled exceptions or errors that occurred on that host in the past hour. If shows 980 errors and every other host shows fewer than 50, you have a host specific problem, a bad deployment, a corrupted dependency cache, a full disk triggering cascading failures. ensures you see all hosts, not just the default top 10.

Render as: Bar chart.

Query 4, Unique users affected by errors (uniqueCount).

Question I'm answering: How many distinct users hit an error in the past 24 hours, and how does that break down by error class?

What each row means:
Each row is one error class (e.g., java.sql.SQLTimeoutException, NullPointerException). The column counts how many distinct userId values appear in errors of that class, this is far more meaningful than raw error count because one noisy user causing a retry storm shouldn't look like a mass incident. The column gives context: if is 1 and is 8,000, one user is hammering a broken endpoint. If both are high and close together, the error is widespread.

Render as: Table (two columns tell a richer story than a bar chart here).

Query 5, Error rate as a percentage over time (filter + TIMESERIES).

Question I'm answering: What percentage of my requests are failing, and when did it spike?

What each row means:
Each row is a 5 minute bucket. The single column is the error rate as a percentage: the count of errored transactions divided by total transactions in that bucket, multiplied by 100. A row showing means 2.3% of requests in that 5 minute window ended in an error. A spike from to at 14:35 is a visible incident start time. Plotting this as a time series lets you see exactly when the incident began and ended, which you would miss in a single aggregate number.

Render as: Line chart. Add a reference line or alert threshold at your SLO error budget (e.g., 1%).

Bonus: Querying the Metric type.

If your service emits OpenTelemetry metrics or if you want to query APM derived dimensional metrics, practice this form:

Note that http.server.duration is an OpenTelemetry semantic convention attribute name, not a New Relic specific one. The column headers on your result rows are the http.route value (e.g., ) and the average duration in milliseconds for each route.

Pitfalls.

Pitfall 1: Querying Transaction for error rate but not finding errors

The Transaction event has an error boolean attribute set to true when the APM agent marks the transaction as failed. However, TransactionError is the event that has the error details (stack trace, error class, message). If you write, you get a count, but if you need the error message, you must join conceptually by querying TransactionError separately. The fix: know which event type has the attribute you need before you write the query.

Pitfall 2: Using for latency SLOs

Average latency is easy to game accidentally. A single 30 second timeout in a 1 minute window with 999 fast requests inflates the average to 0.06 seconds, it barely shows up. But users who hit that slow request experienced 30 seconds of pain. Always use or when you care about user experience. Use average only when you are computing a throughput weighted cost (e.g., average CPU time per request for capacity planning).

Pitfall 3: FACET defaulting to top 10

When you write without a LIMIT clause, NRQL returns only the top 10 hostnames by the first SELECT column. If you have 30 hosts and you're looking for the one with the most errors, you might miss it if it's ranked 11th. Add for diagnostic queries or use for a reasonable cap. Be aware that extremely high LIMIT values on high cardinality facets can slow the query.

Pitfall 4: Mixing Metric and event types in one query

You cannot write. Each NRQL query targets exactly one event type. If you want to correlate a Metric query result with a Transaction result, use two separate queries on the same dashboard and align their time windows. This is a platform constraint, not a workaround.

Pitfall 5: TIMESERIES producing one giant bucket

If you write but your SINCE window is only, you get one bucket covering the whole hour, which looks exactly like a non TIMESERIES query. The bucket size must be smaller than the window. A safe default: lets NRQL choose a sensible granularity based on the window width.

Pitfall 6: Forgetting that SINCE overrides the dashboard time picker

When you save a query to a dashboard with an explicit in the query text, the dashboard time picker is ignored for that tile. To make a tile respect the time picker, omit the SINCE/UNTIL clauses entirely, the dashboard picker will then control the window. Only hardcode SINCE/UNTIL when you intentionally want a tile to always show a fixed window (e.g., "errors in the last deployment window").

Pitfall 7: uniqueCount on high cardinality attributes is approximate

uniqueCount uses a HyperLogLog approximation. For very large cardinalities (millions of distinct values), the result is accurate to within a few percent, not exact. For critical billing or user count reporting, be aware of this. Check the current New Relic docs for the current cardinality threshold above which approximation kicks in.

Pitfall 8: rate denominator confusion

does not mean "the count divided by 1." It means "normalize this count to a per minute rate, regardless of the actual time window." If your query window is 1 hour and there were 6,000 transactions, returns 100, 6,000 divided by 60 minutes. If you use on the same data, you get approximately 1.67. Always include the denominator unit so a reader of your query knows what "per what" means.

Terms used.

NRQL (New Relic Query Language), the SQL inspired query language that is the single query layer across all New Relic data types: events, metrics, logs, and spans. Pronounced "nur kel" by most New Relic employees.

Event type, the table name in NRDB. Every telemetry record belongs to exactly one event type (Transaction, Span, Log, Metric, etc.).

Attribute, a key value pair on an event record. The column in the table. duration, hostname, error, httpResponseCode are all attributes.

Aggregation function, a function that collapses many rows into one value: count, average, percentile, uniqueCount, rate, sum, latest, filter.

FACET, the GROUP BY of NRQL. Splits results into one row per distinct value of an attribute. Supports up to five simultaneous attributes. Defaults to returning the top 10 groups.

TIMESERIES, a clause that splits the time window into buckets and returns one row per bucket, enabling trend line charts. Can be combined with FACET for multi series charts.

SINCE / UNTIL, time window clauses that define the start and end of the data to query. Relative  or absolute (ISO timestamp).

rate, an aggregation function that normalizes a count or sum to a per unit time value regardless of the actual query window width.

percentile, an aggregation function that returns the Nth percentile value of a numeric attribute. Takes multiple percentile arguments in a single call.

uniqueCount, an approximation based aggregation that returns the count of distinct values of an attribute. Uses HyperLogLog under the hood.

filter, an inline conditional aggregation that applies an additional WHERE predicate to a single aggregation column while other columns remain unfiltered. The canonical way to compute error rates.

Metric (event type), the special NRDB table for dimensional, pre aggregated metric data. Queried with the same NRQL syntax but with different attribute semantics from raw event types. Cannot be mixed with other event types in a single FROM clause.

LIMIT MAX, a NRQL keyword meaning "return as many rows as the platform allows for this query type." The exact ceiling is documented and may change; check current New Relic docs.

Billboard, a New Relic chart type that renders a single aggregate number (no TIMESERIES, no FACET, or a FACET with a single group) as a large display value. Useful for SLO target cards.

COMPARE WITH, a NRQL clause that runs the same query twice: once for the current window and once for the same width window offset by the specified duration. Returns both results in one table for week over week or day over day comparison.

Going deeper.

Practice variations on each of the five queries:
Change to in Query 2, you get three columns from one call.
Add to Query 5 to see if today's error rate is better or worse than last week.
Try (two attributes) in Query 3 to see whether it's the host or the app deployment that's the real culprit.

Explore the query builder's chart switcher: Run any query, then cycle through chart types (line, area, bar, table, billboard, heatmap). Each type reveals different things from the same table, a heatmap is particularly good for showing percentile distributions.

Read the NRQL reference: The official reference at docs.newrelic.com/docs/nrql/nrql syntax clauses functions lists every function with exact argument signatures. Bookmark it. When you see an unfamiliar function in someone else's query, this is where you look it up.

Bridge to L05, Distributed Tracing: Once you can query individual services, you are ready to follow a single request across service boundaries. Distributed tracing is powered by the Span event type, which you can now query in NRQL, but its real power comes from the waterfall UI that stitches those spans into a causal chain. Lesson 5 teaches you to go from "the system is slow" to "this specific downstream span on this entity is the bottleneck."

Sources consulted while writing this lesson:
NRQL reference New Relic Documentation
Get started with NRQL New Relic Documentation
Query APM metric timeslice data with NRQL New Relic Documentation
Query the Metric data type New Relic Documentation
Use advanced NRQL functions New Relic Documentation
Set a query's time range New Relic Documentation
Rate limits with NRQL New Relic Documentation


Part 9. Distributed Tracing Across Services.

Distributed Tracing Across Services.
Follow the request, not the rumor: trace context propagation turns "the system is slow" into "this specific span on this service is the bottleneck."

Tier: Intermediate Lesson handle: Trace one real cross service request end to end: produce the trace waterfall, identify which span owns the latency, and write a short root cause note linking the slow span to its service entity and the relevant log line.

Intuition.

Imagine a package moving through a courier network. It starts at a sender in Seattle, gets handed to a regional hub in Denver, routed to a local depot in Austin, and finally delivered to the recipient. If the package is late, you do not blame "the courier network." You look at the tracking record and see: Denver hub held it for six hours. That is the bottleneck. The tracking number ties every handoff together into one coherent story.

Distributed tracing is exactly this, but for an HTTP request traveling through your microservices. The trace ID is the tracking number. Each service along the route creates a span, a timed record of its own work. The spans know their parent (the upstream call that spawned them). When all the spans are assembled in order, you get a waterfall: a timeline showing which service did what, in what order, for how long.

Without tracing, you are doing courier support by asking each depot "was the package here?" and trying to mentally reconstruct the timeline. With tracing, you pull the tracking record and read it.

The key enabling technology is trace context propagation: when service A calls service B, it injects a few standard HTTP headers into the outbound request. Service B reads those headers, creates its own span as a child of A's span, and passes them onward. Every hop in the chain carries the same trace ID. The observability platform collects all the spans and re assembles them into the waterfall.

What's Actually Happening.

The trace data model.

A trace is a collection of spans that share a trace.id. Every span records:

Spans are stored as Span event records in NRDB, the same database you queried with NRQL in lesson 4. You can query them directly:

Trace context propagation: W3C tracecontext.

The mechanism that ties spans together across process boundaries is a pair of HTTP headers defined by the W3C Trace Context specification:

traceparent, carries the trace ID and the current span's ID in a compact, fixed length format:

tracestate, carries vendor specific data alongside the standard fields. New Relic uses this to pass additional context (entity GUID, account ID, trust key) that lets the platform stitch spans from different accounts or different vendors into one trace.

When a New Relic APM agent (Java, Node, Python, Ruby, Go.NET, PHP) instruments an outbound HTTP call, it automatically injects both headers. When the downstream service's agent receives the request, it reads the headers, extracts the trace.id and, and creates its own span as a child. No code changes required in your application, the agents handle it.

When you use OpenTelemetry instead of a New Relic agent, the OTel SDK handles the same W3C headers via its propagator API. Both paths produce the same span structure in NRDB, and the New Relic UI renders them identically. This is what "OTLP as a first class ingestion path" means in practice.

The traceparent header is the only thing that ties the child span in order service back to the root span in api gateway.

Head based vs. tail based sampling.

Not every span from every request reaches NRDB. There are two sampling strategies:

Standard distributed tracing (head based sampling): The agent decides at the start of each transaction whether to record the full trace. It targets a percentage of transactions based on throughput, dynamically adjusted so that more spans are captured during quiet periods and fewer during traffic spikes. The result is a representative sample, but interesting traces (the ones with errors or unusual latency) have no higher chance of being kept than ordinary ones.

Infinite Tracing (tail based sampling): Spans are streamed in real time to a New Relic managed edge service called the trace observer. The trace observer sees the complete trace before deciding what to keep, so it can prioritize traces with errors, long durations, and unusual patterns. You send it 100% of your spans; it keeps the ones that matter. This is covered in depth in lesson 10; for now, understand that it exists and that standard tracing is the default you start with.

How the waterfall is constructed.

The UI assembles the waterfall from the parent child relationships in span data:
Find the root span (the one with no parent.id).
Recursively attach child spans by matching parent.id to id.
Lay them out on a time axis, indented by depth.
Color code spans by service entity.

The result is a nested Gantt chart. The total width of the root span is the end to end latency. Long bars deep in the hierarchy are where time is actually being spent. Gaps between sibling spans that should be sequential may indicate network overhead or scheduling delay.

Anomaly detection on spans.

New Relic compares each span's duration against spans with the same name from the same service over approximately the last six hours. A span is flagged as anomalous when it is more than two standard deviations slower than its peers and its duration is more than 10% of the total trace duration. The UI highlights these spans so you do not have to visually scan the waterfall looking for the outlier.

Logs in context bridge.

When logs in context is enabled (it is on by default in modern APM agent versions), the agent enriches each log line with trace.id and span.id attributes at write time. In the trace waterfall, you can click a span and jump directly to the log lines that were emitted during that span's execution, same trace.id, same span.id. This is the click through path from "the span is slow" to "here is what the code was doing."

The Workflow (copy this).

This procedure assumes you have at least two instrumented services that call each other, the APM setup from lesson 2, and that you have generated some live traffic.

Step 1: Open the Distributed Tracing list view.

In the New Relic UI, navigate to APM & Services and select the entry point service (the one that receives traffic first, your API gateway or front end service).

In the left sidebar, click Distributed tracing. You will see a list of recent traces, sorted by start time. Each row shows:
Trace duration (total end to end latency)
Number of services (entities) in the trace
Number of spans
Whether errors were detected
Root span name

Step 2: Find a trace worth investigating.

Sort by duration (descending) to surface the slowest traces, or filter by errors to find any trace that ended in an error. Pick one that crosses multiple services, the service count column should be greater than one.

Click the row to open the trace detail view.

Step 3: Read the waterfall.

The trace detail page has two main sections:

Top section, trace summary: Shows the services involved (colored entity pills), total duration, span count, and whether the trace has errors or anomalous spans. There are filter checkboxes to show only error spans or only anomalous spans.

Bottom section, waterfall: Each row is a span. Rows are indented to show the call hierarchy. The horizontal bar represents the span's start time and duration relative to the trace's total duration.

Scan the waterfall for:
The longest horizontal bars (these own the most wall clock time)
Spans highlighted in yellow or orange (anomalous, slower than normal for this operation)
Spans highlighted in red (errors)
Wide gaps between a parent span's start and its first child span (potential network/queue overhead)

Step 4: Click a span and read its details.

Click the longest or most suspicious span. A detail pane slides out on the right with:
Service entity name, which service produced this span
Span name, the operation (e.g., )
Duration, how long it took
Timestamp, when it started
Error details, stack trace if the span has an error
Span attributes, all key value pairs attached to this span, including any custom ones your code added (database query text, user ID, etc.)
Performance distribution histogram, comparing this span to its historical peers

Note down: the service entity name, the span name, and the duration.

Step 5: Navigate to the entity.

In the span detail pane, click the entity name link. This takes you to the APM summary page for the service that produced the slow span. From there you can see:
Whether this service's average response time is elevated
Throughput changes
Error rate
Deployment markers that might correlate with the slowdown

This bridges from a single slow trace to the pattern: is this span always slow, or was this an outlier?

Step 6: Jump to the correlated log line.

Return to the trace waterfall. With the slow span selected, look for the Logs tab in the span detail pane (it appears when logs in context is configured). Click it to see log lines emitted during that span's execution. These log lines carry the same trace.id and span.id, so the query is exact, not a fuzzy time range search.

Look for log lines that explain the delay: a slow query log, a lock wait warning, a retry loop message, or an external API timeout.

Step 7: Write the root cause note.

With the evidence in hand, write a short, structured note. The template:

This note is your deliverable. It transforms "the system is slow" into a falsifiable hypothesis tied to a specific span on a specific service with a specific log line as evidence.

Produce the Artifact.

Below is a filled in root cause note template. Your job is to replace every with real values from your own trace investigation.

Work through your own trace and produce a note with this level of specificity. Vague notes ("the database was slow") do not count, the span name, entity name, and a log line are required.

Pitfalls.

Pitfall 1: Broken traces, spans appear in the wrong service or not at all.

Symptom: The waterfall shows fewer services than you expect, or a span from service B appears as the root instead of a child of service A.

Cause: Trace context headers were not propagated. Common reasons:
The HTTP client library used for the service to service call is not auto instrumented by the agent. For example, using a low level socket library instead of a standard HTTP client.
An API gateway or load balancer is stripping custom headers. Some gateways strip headers they do not recognize, including tracestate.
The downstream service is not instrumented at all, so the headers arrive but no span is created.

Fix: Verify that both services are running a current version of their APM agent (or an OTel SDK with the W3C propagator configured). Check gateway configuration for header passthrough. Use the Missing trace data page in New Relic (navigate to Distributed Tracing, then look for the troubleshooting link) for agent level diagnostics.

Pitfall 2: Blaming the wrong service because you read wall clock time wrong.

Symptom: You see that service C's span is 3 seconds long and conclude "service C is slow," but service C was mostly waiting for service D to respond.

Cause: A parent span's wall clock duration includes all the time its children took. The parent's own work (its "self time") is the total duration minus the duration of its children. The waterfall visualizes this correctly, the parent bar spans the full range, children are nested inside it, but it is easy to mis read.

Fix: Look at the span with the longest bar that has no slow children. That is where self time is being spent. New Relic's span detail shows the span's own duration vs. its children's contribution. If a 3 second parent has a 2.9 second child, the parent's own work was only 100 ms; blame the child.

Pitfall 3: Sampling means the bad trace may not be in NRDB.

Symptom: A user reports a 10 second request. You search for that time period and find no matching trace, or only normal duration traces.

Cause: Standard (head based) sampling may have discarded that trace. The sampling decision is made at the start of the request, before the agent knows it will be slow.

Fix: For services where you need to capture every slow or erroneous trace, either:
Enable Infinite Tracing (tail based), which evaluates the full trace before deciding to keep it.
Lower the sampling percentage so more traces are captured (trades cost for fidelity).
Use the newrelic record custom event API (or OTel span attribute) to mark high value transactions so they are always kept, some agents support a "force trace" flag.

Check current New Relic docs for the sampling configuration options specific to your agent language.

Pitfall 4: Logs in context not wiring up.

Symptom: You click the Logs tab on a span and see no results, even though you know logs exist.

Cause: Either logs in context is not enabled for that agent, or the log forwarder is not sending logs to New Relic (only writing them to local files), or the log framework is not one the agent auto instruments.

Fix: Check the agent version, modern versions (released roughly 2022 onward) enable log enrichment and forwarding by default. Confirm in the agent configuration that and. If you are using OTel, ensure your log exporter sends to the New Relic OTLP endpoint and that trace id / span id fields are being populated in the log records. See the APM logs in context documentation for your language for the exact config keys.

Pitfall 5: Mistaking a slow external call for a service you own.

Symptom: You see a slow span named and start investigating your own code.

Cause: New Relic agents auto instrument outbound HTTP calls to external URLs, creating "External" spans. These appear in the waterfall as children but represent third party services you cannot instrument.

Fix: The External span's duration is the round trip time to the external API, including their processing time. Your investigation pivots: check the external API's status page, look at whether this latency is new or consistent, and consider whether you need a timeout, circuit breaker, or cached response for this dependency. The span attribute http.statusCode will tell you whether the external API returned an error or merely took a long time.

Pitfall 6: Trace duration limit with standard tracing.

Standard distributed tracing has a limit on how long a trace can span in time before spans stop being associated. Traces that represent very long running asynchronous workflows (batch jobs, multi step sagas) may appear truncated. For these use cases, Infinite Tracing raises this limit significantly. Check the current New Relic documentation for the exact duration thresholds, they have changed over time and may change again.

Terms Used.

Trace, The complete record of a single end to end request, comprising all the spans that share a trace.id.

Span, A single timed operation within a trace. A span has a start time, a duration, a name, a trace.id, its own id, and optionally a parent.id. Stored as a Span event in NRDB.

Root span, The first span in a trace; has no parent.id. Represents the operation that initiated the entire request (e.g., the entry point HTTP handler).

Parent span / child span, A parent span starts a downstream call; the child span represents the work done in response to that call. The child's parent.id equals the parent's id.

Trace context propagation, The mechanism by which trace identity is carried across process boundaries, typically via HTTP headers.

W3C Trace Context, An IETF/W3C standard (RFC) defining the traceparent and tracestate headers for interoperable trace propagation. Supported by New Relic APM agents and OpenTelemetry SDKs.

traceparent header, Carries the trace ID, the parent span ID, and trace flags in a fixed, vendor neutral format.

tracestate header, Carries vendor specific context alongside traceparent. New Relic uses it to encode entity GUIDs and account context.

Waterfall view, The Gantt style timeline in the trace detail UI that shows all spans ordered by start time, indented by parent child depth, with horizontal bars proportional to duration.

Anomalous span, A span that New Relic flags as significantly slower than its historical peers (more than two standard deviations above average for spans with the same name from the same service over the past six hours, and more than 10% of the trace's total duration).

Head based sampling, A sampling strategy where the decision to record a trace is made at the start (head) of the request, before the agent knows how the trace will turn out. New Relic's standard distributed tracing uses this.

Tail based sampling, A sampling strategy where the decision is made after the complete trace arrives, allowing intelligent selection of slow or erroneous traces. New Relic's Infinite Tracing uses this.

Infinite Tracing, New Relic's tail based sampling product. Spans stream to a cloud based trace observer, which applies tail sampling and forwards kept spans to NRDB.

Trace observer, The edge service that receives spans for Infinite Tracing, assembles complete traces, and applies tail based sampling decisions.

Logs in context, A feature where the APM agent enriches log lines with trace.id and span.id attributes, enabling click through navigation from a span to its correlated log lines.

Self time, The portion of a span's duration attributable to the span's own work, excluding the time taken by its child spans.

External span, A span created by the agent to represent an outbound HTTP call to a URL that is not instrumented with a New Relic or OTel agent. Named with the pattern.

Entity, In New Relic's data model, any monitored thing with a unique entity.guid, a service, a host, a browser app, etc. Each span's entity.name and entity.guid attributes link it to the entity that produced it.

OTLP, OpenTelemetry Protocol. The wire format used by OTel SDKs to export spans (and metrics, and logs) to a backend. New Relic accepts OTLP directly, so OTel instrumented services and New Relic agent instrumented services can appear in the same trace.

Going Deeper.

Query spans directly in NRQL. Open the query builder and run:

This is the raw data the waterfall is drawn from. Understanding it helps you build custom dashboards and alerts on span level data, for example, alerting when the p95 duration of a specific database span crosses a threshold.

Understand span attribute decoration. Your services can add custom attributes to spans using the New Relic agent API or OTel's. Common additions: user.id, order.id, db.statement (truncated query text), http.route. These become searchable in the distributed tracing list view (use the "Find traces where" filter) and queryable in NRQL. A span with lets you pull up the exact trace for a customer complaint without knowing the trace ID in advance.

Explore the distributed tracing list filters. The list view supports filtering by: entity name, root span name, duration range, error status, and any span attribute value. Practice using these filters on your own data, the goal is to be able to answer "show me all traces in the last hour where the checkout service was involved and the total duration exceeded 2 seconds" in under a minute.

Read the W3C Trace Context specification (w3c.github.io/trace context), not for memorization, but to understand what is in the headers and why. When something breaks at a service boundary (a proxy, an API gateway, a message queue), the spec is the ground truth for what the headers should look like and what "valid" means.

Bridge to lesson 6: Now that you can locate the slow span and the service that owns it, the next step is reading the log lines that were executing inside that span. Lesson 6 covers how logs in context is configured end to end, from agent configuration through log forwarding, so that the Logs tab on a span always has data, and so that a single incident investigation flows continuously from chart to trace to span to log without leaving the platform or switching to a separate logging system.


Part 10. Logs And Correlation.

Log Management and Logs in Context.
Correlated logs, not collected logs: Wire logs to traces and entities so every incident ends at the exact line that explains it.

Tier: Intermediate Lesson handle: Forward logs from one service, confirm they're correlated (open a trace and jump to its logs, or filter logs by trace.id), and write a debugging walkthrough that starts at a latency spike and ends at the exact log line explaining it.

Intuition.

Picture a busy emergency room. When a patient arrives, the triage nurse stamps their wristband with a unique visit ID. Every doctor, lab technician, and pharmacist who touches that patient writes notes in the same chart, referenced by that ID. At the end of the shift, the attending physician can read the entire story of the visit in chronological order, from intake vitals to the final prescription, without hunting through three separate filing rooms.

Now picture a software system where logs have no wristband. A latency spike fires at 14:23:07. You open your APM chart, see a slow transaction, then switch to your log aggregator, paste in a rough timestamp range, and start grepping. Maybe the relevant log is there. Maybe it's on a different service. Maybe the timestamp is slightly off because the clocks skew by 200ms. You are the doctor hunting through three filing rooms in the dark.

Logs in context is the wristband. Every log line your application emits while handling a request gets stamped with the same trace.id and span.id that New Relic's distributed tracing already assigned to that request. The log line and the trace span are now the same record from two different angles. When you open a slow trace in New Relic, there is a "Logs" tab. You click it. The logs for that exact span are already there.

This lesson is about setting up that stamp, confirming it works, and then practicing the investigation workflow that makes it feel inevitable.

What's Actually Happening.

The three moving parts.

Logs in context requires three things to line up simultaneously:

1. Log decoration, your APM agent (or OpenTelemetry SDK) intercepts your logging framework at the library level and injects metadata fields into each log record before it is written anywhere. The fields are:
trace.id, the same W3C compatible trace ID that appears on every span in the current distributed trace
span.id, the specific span ID for the code currently executing when this log line fires
entity.guid, the New Relic entity identifier for this service (a stable, globally unique string)
entity.name, the human readable service name
hostname, the machine or pod that emitted the log

These are injected as structured fields in JSON logging or, for text format loggers, appended as a compact token called:

New Relic's log ingest pipeline parses this token on arrival and promotes its contents to top level attributes, so the querying experience is identical regardless of whether you used JSON or text format.

Once parsed, that log line is a Log row with the same correlation fields a Span carries, this is the whole trick:

Same trace.id and span.id as the span it explains, the UI join is a plain WHERE clause.

2. Log forwarding, the decorated log records need to physically arrive in NRDB. There are several paths:
APM agent built in forwarder (default on modern agents): The agent itself batches log records and ships them to New Relic's Log API over HTTPS. No third party shipper is needed. This is the zero config path for most teams.
Infrastructure agent log forwarding: The New Relic infrastructure agent  can tail log files on disk. Useful when the application cannot be modified or when the APM agent is not installed.
Fluent Bit / Fluentd plugin: Lightweight file based tail with the New Relic output plugin. Common in Kubernetes where a DaemonSet tails stdout/stderr from every pod.
OTLP (OpenTelemetry Protocol): The OpenTelemetry Collector's otlp exporter can send logs directly to New Relic's OTLP endpoint. This is the recommended path for teams already using OTel SDKs, because the same SDK that instruments traces can also capture log records, and it already has trace.id and span.id in scope.
Log API (direct HTTP): POST newline delimited JSON to with your License Key. Useful for scripts or custom shippers.

3. Correlation in NRDB, once both traces and logs are in NRDB with matching trace.id values, New Relic's UI joins them at query time. No ETL job, no pre join pipeline. The Logs tab on a trace detail page is executing something equivalent to:

and displaying the results inline. Because logs and spans share the same trace.id field, any NRQL query you can write against Span you can mirror against Log.

What the APM agent actually does.

When the agent initializes, it detects which logging library your application imported (Log4j, Logback, Winston, structlog, Serilog, etc.) and installs an appender or handler into that library's handler chain. The appender runs synchronously before each log record is handed off to the configured sink (console, file, etc.). It reads the current transaction context from the agent's thread local state, copies trace.id and span.id into the record, and lets the record continue normally. The forwarding side is a separate async buffer that drains to New Relic's Log API in the background.

This is why you generally do not need to change your application code at all, the agent instruments the logging library the same way it instruments HTTP clients or database calls.

The entity model connection.

entity.guid on a log record is the bridge to the Entity model introduced in L02. When New Relic sees a log with a known entity.guid, it links that log to the entity's summary page. This is why the "Logs" tab appears directly on your service's APM summary, the platform is filtering in the background.

The Workflow (copy this).

This procedure uses a Node.js service as the running example, but the steps translate directly to Java, Python.NET, Ruby, Go, and PHP. The agent specific configuration details differ; the conceptual flow does not.

Step 1, Verify your agent version supports automatic logs in context.

Open APM becomes your service becomes Settings becomes Agent in the New Relic UI, or check your dependency manifest. Automatic log forwarding (decoration + forwarding in one) became the default on:
Node.js agent ≥ 8.11.0
Java agent ≥ 7.6.0
Python agent ≥ 7.12.0.176.NET agent ≥ 9.7.0
Ruby agent ≥ 8.6.0
Go agent ≥ 3.15.0
PHP agent ≥ 10.1.0

If you are below these versions, update the agent. Check the current docs for exact minimum versions, these numbers do shift with patch releases.

Step 2, Check that automatic logging is enabled (it usually already is).

In your APM agent configuration file or environment variables, look for the logging section. For Node.js (newrelic.js):

For Java with Logback, the equivalent properties are and. For all agents, environment variables mirror the config keys with underscores (e.g., ).

If you have, you do not need a separate log shipper. The agent is your shipper. Disable any duplicate shippers to avoid double counting your log ingest (which costs money).

Step 3, Confirm logs are flowing.

Deploy or restart your service with the updated configuration. Generate some traffic (run your integration test suite, or hit the service a few times manually). Then:
Go to Logs in the New Relic left nav.
In the search bar, type: (substitute your service name).
Set the time picker to "Last 30 minutes."
You should see log records. Click one. In the attribute panel on the right, verify that trace.id and span.id are present and non empty.

If trace.id is absent, the log fired outside of a New Relic transaction context (for example, during app startup). Logs emitted during request handling should always carry the trace ID. Logs from initialization code do not, because no transaction exists yet, this is expected.

Step 4, Open a trace and pivot to its logs.
Go to APM becomes your service becomes Distributed tracing.
Find a recent trace, filter by "Errors" or sort by duration to find an interesting one.
Click into the trace waterfall.
In the trace detail panel, click the Logs tab.

You will see every log line emitted by every span in this trace, sorted by timestamp, across all services. If your checkout service called a payment service and both have logs in context enabled, you see both services' logs here, interleaved in the order they happened.

This is the payoff. You have not left the trace view. You have not typed a timestamp into a separate log tool.

Step 5, Filter logs by trace.id in NRQL.

Copy the trace.id value from the trace detail page (it's in the trace header). Then open the NRQL query builder and run:

This returns exactly the logs for one request, in time order, across all participating services. You can extend this pattern to find every trace that produced a particular log pattern:

Then feed one of those trace.id values back into the Distributed Tracing UI to see the full trace for a request that hit that error.

Step 6, Write a parsing rule for structured fields (optional but recommended).

If your logs contain structured data embedded in the message field (common with frameworks that stringify JSON inside a text log line), create a parsing rule to promote those fields to top level attributes:
Go to Logs becomes Manage data becomes Parsing.
Click Create parsing rule.
Name it (e.g., "order service JSON body").
Set the field to parse: message.
Add a NRQL filter to scope it.
Use a Grok pattern or a JSON built in to extract fields. New Relic supports Grok, Logstash style patterns, and a built in JSON extractor.

After parsing, a log line like:

becomes a log record with order id, customer id, amount cents, and duration ms as queryable attributes. You can then run:

This turns your logs into an ad hoc metrics source, a powerful capability that L03 (the MELT data model) foreshadowed.

Produce the Artifact.

Work through this debugging walkthrough on your own service. Write down each step as you go; the act of narrating what you see is the learning.

The scenario.

Your team's latency alert fires at 14:23 UTC. The p95 response time for has jumped from 180ms to 1,400ms. You have five minutes before the on call rotation escalates.

The walkthrough (fill in the blanks with your real findings).

Step A, Find the spike on the chart

Go to APM becomes your service becomes Summary. The throughput and response time chart is front and center. Find the spike at 14:23. Note: (what you see, a step change? a gradual rise? only certain error codes?).

Step B, Pivot to a slow trace

Click the spike region on the chart. New Relic will filter the transaction list to that time window. Sort by duration descending. Click the slowest trace. Note the trace duration: ms. Note the slowest span in the waterfall: (service name + operation name).

Step C, Examine the slow span

Click the slow span in the waterfall. In the attribute panel, find:
db.statement or http.url (what external call was made):
duration.ms:
span.id: (copy this)

Step D, Jump to logs for this trace

Click the Logs tab in the trace detail panel. You see log lines for this trace.

Scan the log lines around the time of the slow span. Look for WARN or ERROR level entries, or any message containing words like "timeout", "retry", "circuit", "fallback". Note what you find.

Step E, Confirm in NRQL

Open the query builder. Run:

Find the log line that corresponds to the slow span (match span.id). The message field of that line is your answer. Fill in.

Step F, State the root cause

Based on what the log line says, write a one sentence root cause.

This is the artifact. A narrative that starts at a chart and ends at a single log line, with every intermediate step documented. Keep it. When you write an incident postmortem, this is the section that gets copied almost verbatim.

Pitfalls.

Pitfall 1: Duplicate log ingest.

Symptom: You see every log line twice in the Logs UI. Your monthly ingest bill is double what you expected.

Cause: The APM agent is forwarding logs AND you also have a Fluent Bit DaemonSet or Fluentd shipper tailing the same log files.

Fix: Pick one forwarding path. If the APM agent is forwarding (the zero config default), disable the external shipper for that service. If you have a centralized shipping infrastructure you want to control, set in the agent config and let your external shipper handle delivery. Use so the agent still decorates logs with trace.id and span.id without forwarding them, then your external shipper ships the decorated logs.

Pitfall 2: trace.id is missing from log records.

Symptom: Logs arrive in New Relic but the trace.id attribute is absent or blank. The Logs tab on a trace is empty.

Cause (a): The log is fired from a thread or async context that the agent did not propagate its context into. In async frameworks (Node.js async/await, Python asyncio, Java virtual threads), the agent must be configured to propagate context through async boundaries, most modern agents do this automatically, but check your agent's async propagation docs.

Cause (b): The log fires before the agent has fully initialized (during application startup). Normal, no fix needed. Startup logs rarely matter for request time debugging.

Cause (c): Distributed tracing is disabled in the agent config. Verify.

Cause (d): You are using a logging library that the agent does not instrument (rare but possible with custom or very new libraries). Switch to a supported library or use manual API calls to inject context.

Pitfall 3: NR LINKING token appears literally in production logs.

Symptom: Your log files on disk (or in stdout) contain ugly strings like appended to every message.

Cause: is set. This mode is designed for cases where a third party shipper reads log files, the token is how New Relic extracts the metadata from plain text files. If you use the agent's built in forwarder, the metadata is injected as proper structured fields and the token never appears in file output.

Fix: If you want clean log files, use the built in forwarder  and set. The NR LINKING token is only useful for the file tail shipper scenario.

Pitfall 4: Parsing rules match too broadly and cause unexpected mutations.

Symptom: A parsing rule intended for one service is also transforming logs from other services, overwriting a field name that means something different in that other service.

Cause: The NRQL WHERE clause on the parsing rule was too general (e.g., just instead of ).

Fix: Always scope parsing rules to a specific entity or log attribute combination. Use the "Test against a sample log" feature in the Parsing UI before saving a rule, it shows you exactly which existing log records match the filter, so you can see if the rule is too broad before it goes live.

Pitfall 5: Log obfuscation and debugging conflict.

Symptom: You need to debug a customer facing issue but the log lines that would explain it have their key fields masked with XXXXXXXX.

Cause: An obfuscation rule (intentionally set up to protect PII) is masking fields that are also needed for debugging.

Fix: Design obfuscation rules to target specific attribute names (e.g., the credit card attribute) rather than broad regex over message. Mask values, not the attribute names. When designing obfuscation rules, distinguish between MASK (irreversible, replaces with X's, good for credit card numbers, SSNs) and HASH (reversible with the original plaintext, good for email addresses or user IDs where you may need to correlate later using the hash). Always have the security and on call teams agree on which fields are truly PII before applying MASK rules that could blind incident response.

Pitfall 6: Log volume causing cost surprise.

Symptom: After enabling log forwarding, your New Relic bill increases more than expected.

Cause: Verbose DEBUG or TRACE level logs that were previously written only to a local file are now being forwarded at full volume.

Fix: Configure the minimum log level forwarded by the agent. In most agents this is separate from the minimum level written locally. A common pattern: write DEBUG locally (for developer use), but only forward INFO and above to New Relic. In Node.js:

For more surgical control, use New Relic's Drop rules (under Logs becomes Manage data becomes Drop filters) to discard specific log patterns after they arrive but before they are stored. Drop rules reduce storage cost but not ingest cost, the data still crosses the wire. Log level filtering at the agent is cheaper.

Terms Used.

Logs in context
The feature that correlates log records with APM traces and entities by injecting shared identifiers (trace.id, span.id, entity.guid) into each log record at emit time. Enables pivoting from a trace span directly to its logs without a separate query.

Log decoration
The act of adding New Relic metadata fields to a log record. Decoration happens in process, at the logging library layer, before the record reaches any sink. Decoration without forwarding produces decorated files that a separate shipper can tail.

Log forwarding
The act of physically shipping log records to New Relic's Log API. Can be performed by the APM agent (built in, zero config), the infrastructure agent (file tail), Fluent Bit/Fluentd, the OTel Collector, or direct HTTP POST.

NR LINKING token
A compact encoded string appended to plain text log lines when local decorating mode is active. Format. New Relic's ingest pipeline parses this token and promotes its fields to top level log attributes. Not visible in the Logs UI after parsing.

trace.id
A 32 character hexadecimal string that identifies one end to end distributed trace. Every span in the trace shares the same trace.id. When a log record carries this field, it can be joined to the corresponding trace in NRDB.

span.id
A 16 character hexadecimal string that identifies one specific span within a trace. Provides finer grained correlation, you can match a log line to the exact operation (a specific database call, a specific HTTP request) that produced it.

entity.guid
A globally unique identifier for an entity in the New Relic entity model. A stable string that persists across deployments. When present on a log record, the Logs UI links that record to the entity's summary page and makes it appear on the entity's Logs tab.

Parsing rule
A server side rule that extracts structured attributes from an existing log field (typically message) using Grok, JSON, or regex patterns. Parsing rules run on ingest and produce new queryable attributes without modifying the raw log.

Obfuscation rule
A server side rule that replaces sensitive values in log attributes before storage. Supports MASK (replace with X's, irreversible) and HASH (replace with SHA 256 hash, reversible with the original value). Configured under Logs becomes Manage data becomes Obfuscation.

Drop rule (Drop filter)
A server side rule that discards log records matching a NRQL filter before they are stored in NRDB. Reduces storage cost. Does not reduce ingest cost (bytes still cross the wire).

Local decorating
An agent mode where log records are decorated with the NR LINKING token and written to the local file/stdout, but not forwarded by the agent. Used when a separate shipper handles delivery.

OTLP log export
Sending log records over the OpenTelemetry Protocol to New Relic's OTLP endpoint. The OTel SDK captures log records with trace context already attached (because the SDK manages both), making this path naturally produce logs in context without additional agent instrumentation.

Going Deeper.

What to study next.

Log parsing depth: The built in Grok patterns cover the most common log formats (Apache, nginx, JSON, syslog). For custom formats, learn the Grok syntax, it is a named capture extension of regex that New Relic (and the Elastic stack) share. The New Relic docs have a Grok pattern library.

Query time parsing: New Relic also offers parsing that runs at query time rather than at ingest. This lets you try out attribute extraction without committing to a permanent rule and without incurring the re parse cost of changing ingest rules. Useful for one off investigations.

Log drop rules vs. sampling: If log volume is a cost problem, understand the difference between dropping records at the New Relic ingest boundary (drop rules) and sampling before they leave your service (agent level sampling or an OTel Collector sampling processor). The latter is cheaper because bytes never cross the wire.

Infrastructure agent log tailing: If you have services without APM agents (scripts, legacy batch jobs, third party software), the infrastructure agent can tail log files from disk. Study the configuration directory and how to add custom attributes (like service.name) to file tailed logs so they still appear on the right entity.

OpenTelemetry log bridge: The OTel specification defines a "log bridge" API that intercepts records from existing logging frameworks (Log4j, SLF4J, Python logging, etc.) and re emits them as OTel log records with trace context attached. If your organization is moving toward OTel, this is the long term path, it keeps logs in context working without depending on a New Relic specific agent.

Bridge to the next rung.

L07 covers Dashboards That Answer Real Questions, turning NRQL fluency into diagnostic tools that humans actually use. The NRQL you have practiced against Log events in this lesson (faceting by customer id, computing from parsed log fields) applies directly: a dashboard is nothing more than saved NRQL queries arranged around a specific question. The skill that makes dashboards useful is deciding what question to start with, which is a design problem, not a technical one.


Part 11. Dashboards That Answer Questions.

Dashboards That Answer Real Questions.
Design before you drag: every widget earns its place by answering one specific question a human actually asks.

Tier: Advanced Lesson handle: Build one dashboard that answers a specific stakeholder question (e.g., "is the checkout flow healthy right now?") using at least one faceted time series, one threshold/billboard widget, and a template variable, then write the one sentence question each widget answers.

Intuition.

Walk into any ops team's war room and you'll find a TV covered in dashboards. Line charts everywhere. Numbers ticking. Colors changing. Nobody is looking at it, because nobody knows what they're supposed to see.

The wall of charts problem is a design problem, not a data problem. The data is there. The queries run. But the dashboard was built the way you'd pack a suitcase in a hurry: "I might need this, throw it in." The result is a flat list of metrics with no organizing thought.

Contrast that with a well designed dashboard and the difference is immediately obvious. There's a headline, one number, green or red, that tells you in a glance whether now is a normal moment or an emergency. Below it, there's a time series that shows how that number has been trending for the last hour. Below that, there's a breakdown by region or service so you know where to look if the headline is red. Every widget is there because it answers one question that a specific person (an on call engineer, a product manager, a VP who comes in during an incident) would actually ask.

Think of the difference between a weather app and a raw meteorology dataset. The raw data has everything: pressure, humidity, dew point, wind at every altitude. The weather app has the one thing you need: "bring an umbrella today." It gets there by knowing the question before it picks the visualization.

That is the skill this lesson builds. You will not learn new NRQL. You will learn to start from a question, "is the checkout flow healthy right now?", and work backward to the minimal set of widgets that answers it without noise.

What's Actually Happening.

Dashboards are named collections of NRQL backed widgets.

Every chart, table, and number on a New Relic dashboard is powered by a NRQL query stored inside a widget definition. When you load a dashboard, the platform fans out all those queries in parallel against NRDB, and the results populate the visualization types you selected. There is no separate "dashboard data store", it is the same NRDB you query in the Query Builder, the same data that drives alerts. Dashboards are a presentation layer, nothing more.

This matters for design: a dashboard has no hidden information. It can only surface what a NRQL query can express. If you cannot write the query, you cannot build the widget. If the data does not exist in NRDB, no visualization will save you.

A single widget, in the exported dashboard JSON, is just a NRQL string plus layout and threshold metadata:

The chart type, the query, and the color thresholds are the entire widget, nothing else is stored.

Pages, widgets, and layout.

A single dashboard can contain multiple pages, tabs across the top. Pages let you organize multiple audiences or topics within one shareable URL. You might have a "Current Health" page, a "Release Health" page, and a "Database" page all in one dashboard, letting an on call engineer navigate without leaving context.

Each page contains widgets arranged on a grid up to 12 columns wide. You can resize and drag widgets freely. The platform stores column, row, width, and height for each widget, and all of this is captured in the dashboard JSON definition, which means it is reproducible.

Visualization types and the question they answer.

Not every question wants a line chart. New Relic provides a range of visualization types. Understanding which type fits which question is half the battle:

The choice is not aesthetic. A billboard with threshold coloring answers "is this healthy?" in under a second; a line chart of the same metric requires the viewer to read axes, form a mental baseline, and decide for themselves. Match the visualization to the cognitive task you are asking the viewer to perform.

Billboard thresholds.

A billboard widget can be configured with up to five threshold bands: Good, Warning, Approaching Critical, Critical, and Neutral. You set numeric boundaries, and the billboard background changes color automatically. This turns a number into a status signal. An on call engineer can look at a red billboard and know immediately that something is wrong, no axis reading required.

As of 2024, New Relic also added threshold marker lines to line charts and tables, letting you draw a horizontal reference line at a target or SLO boundary. This gives time series charts the same "reference point" quality without losing the trend.

Template variables: one dashboard, many contexts.

Template variables are named placeholders in your NRQL queries. They appear as filter controls at the top of a dashboard. The viewer picks a value and every widget that references the variable reruns its query with that value substituted in.

There are three kinds:

Text variable, a free text input. The viewer types anything. Useful for entity names, customer IDs, or other unbound values. Risky because it requires the viewer to know the valid values.

List variable, you define the options as a static comma separated list at configuration time. Useful for small, stable sets like or.

Query variable, the option list is populated by a NRQL query you write, using uniques or keyset. The platform runs that query and uses the results as the picker's options. This is the most powerful form: as new values appear in your data (new regions, new service names, new customers), the picker updates automatically.

Variables can be referenced in the WHERE, FACET, SELECT, FROM, and clauses of widget queries using double brace syntax. They cannot be used in SINCE, UNTIL, TIMESERIES, LIMIT, AS, or WITH.

As of September 2024, New Relic added an Include variable toggle per widget, so you can exclude specific widgets from being affected by a variable even if they live on the same page. This is useful when you have a "global" filter and some widgets that should always show the full picture for context.

Dashboard as code.

Every New Relic dashboard can be exported as JSON from the UI via the menu becomes "Copy JSON to clipboard" or "Manage JSON." That JSON can be imported into any account via the Dashboards list page becomes "Import dashboard." This means dashboards are versionable artifacts.

For infrastructure as code teams, the New Relic Terraform provider exposes two resources:
newrelic one dashboard, a structured HCL resource with typed widget blocks (widget billboard, widget line, widget table, etc.). Each widget has an nrql query block.
newrelic one dashboard json, takes the raw JSON string directly, which you can generate by exporting from the UI and converting.

The provider ships a CLI utility  that converts exported dashboard JSON to HCL automatically. Check current docs for exact CLI version requirements.

The NerdGraph API (New Relic's GraphQL API) also exposes full CRUD for dashboards via the dashboardCreate, dashboardUpdate, and dashboardDelete mutations, so you can build or modify dashboards programmatically from any language.

The Workflow (Copy This).

This workflow builds a "Checkout Flow Health" dashboard from scratch. Adapt the question to your own service.

Step 1, Define the question before opening the UI.

Write this down on paper or in a doc:

Each secondary question becomes one widget. You are done designing the dashboard before you open New Relic.

Step 2, Identify your data.

Go to Query Your Data (the Query Builder) and verify that the data you need exists:

If this returns zero, your agent may not be tagging the right appName. Fix the data before building widgets.

Note the attribute names you will use: appName, httpResponseCode, duration, name (transaction name), request.uri, and any custom attributes your team added.

Step 3, Create the dashboard.

Go to Dashboards in the left nav becomes + Create a dashboard. Give it a clear, specific name: "Checkout Flow Health" rather than "Checkout Dashboard."

Set permissions deliberately:
Private, only you can see it (use during construction)
Public (read only), anyone in the account can view, only you can edit
Public (read write), anyone can edit (use for shared team dashboards with a clear owner)

Start with Private. Switch to the right permission when the dashboard is ready.

Step 4, Add the template variable.

Before building any widgets, add your filter variable. This makes all subsequent widget queries use it automatically.

Go to the dashboard becomes. becomes Edit becomes + Add variable.

Configure a Query variable:
Name: service (this is what you reference in queries as )
Display name: "Service"
Variable type: Query
Query:
Default value:
Multi value: off (for now, single select keeps queries simpler)

Save the variable. You'll reference it in every widget as.

Step 5, Build the billboard widget (current error rate).

Click + Add widget becomes Add a chart.

Enter this query:

Select Billboard as the chart type.

In the widget settings, add thresholds:
Good: 0, 1%
Warning: 1, 3%
Critical: above 3%

Title this widget: "Error Rate (last 5 min)."

Write the one sentence question this widget answers: Is the current error rate within our acceptable threshold?

Place this widget in the top left, it is the headline.

Step 6, Build the error rate time series.

Add another widget. Query:

Select Line chart.

One sentence question: Has the error rate been trending up or down over the last hour, and is it above yesterday's baseline?

The clause adds a dotted "previous period" line automatically, giving context without adding another widget.

Step 7, Build the response time faceted series.

Add another widget. Query:

Select Line chart.

One sentence question: How is response time trending for each response code category, so I can tell if slowness is correlated with errors?

Faceting by httpResponseCode means you get separate lines for 2xx, 4xx, and 5xx responses. Spikes on the 5xx line that don't appear on 2xx tell you the errors are adding latency on failing requests, not a global degradation.

Step 8, Build the slowest endpoints table.

Add another widget. Query:

Select Table.

One sentence question: Which specific transaction names are the slowest right now, so I know where to start investigating?

Tables invite investigation. Place this below the time series, it is the "drill down" layer, not the headline.

Step 9, Build the throughput billboard.

Add another widget. Query:

Select Billboard.

Add thresholds based on your service's normal baseline (you will need to calibrate these from your own data, do not guess). If you see 500 req/min on a healthy morning, set:
Warning below 200 req/min (possible traffic drop or upstream issue)
Warning above 1500 req/min (potential traffic spike)

One sentence question: Is the current request rate within the normal range, or is there a traffic anomaly?

Step 10, Build the errors by region faceted chart.

Add another widget. Query:

Select Line or Area chart.

One sentence question: Are errors localized to one region or affecting all regions equally?

This widget answers the "blast radius" question during an incident. If only is spiking, the problem is likely infrastructure specific. If all regions are spiking equally, look at the application code or a shared dependency.

Adjust the attribute name from aws.region to whatever your team injects (it might be datacenter, region, or a custom attribute).

Step 11, Arrange the layout deliberately.

Arrange the page with cognitive flow in mind:

Top row: instant status (read in 1 second).
Middle rows: trend context (read in 10 seconds).
Bottom row: investigation starting points (read when something is wrong).

Viewers scan top to bottom. An on call engineer should be able to triage severity in the top row and immediately pivot to investigation in the bottom row.

Step 12, Add a Markdown context widget.

Add one small Markdown widget in the top right corner:

One sentence question: Who owns this dashboard, what are we optimizing for, and where do I go next?

This is the "map legend." Without it, a new team member staring at the dashboard during an incident has no context for what "good" looks like or what to do when it's red.

Produce the Artifact.

Here is a skeleton to fill in for your own service. Replace every PLACEHOLDER with real values.

The question sheet (fill this in first).

The dashboard JSON export (save this to version control).

After building the dashboard in the UI, export it:
Open the dashboard.
Click. (top right) becomes Manage JSON.
Copy the full JSON blob.
Save it to your repository as.
Add a comment at the top explaining what question the dashboard answers.

To reimport in another account: Dashboards list becomes Import dashboard becomes paste JSON.

The Terraform equivalent (optional, for IaC shops).

Check the Terraform Registry docs for newrelic one dashboard for the full list of widget block types and their arguments. The CLI tool can convert exported JSON to HCL automatically.

Pitfalls.

Pitfall 1, Starting with the data instead of the question.

The most common mistake: open the query builder, run a query that returns interesting data, add it to the dashboard. Repeat until the dashboard is "full." The result is a collection of metrics with no organizing thought.

Fix: Write the question sheet (Step 1) before touching the UI. If you cannot write a one sentence question for a widget, the widget does not belong in this dashboard. It might belong in an exploration page, or nowhere.

Pitfall 2, Using pie charts for more than six categories.

Pie charts are readable when slices are large and few. When you have 15 regions, 20 endpoints, or any set where several values are close together, the human eye cannot distinguish the slices.

Fix: Use a bar chart for categorical comparison or a table for detailed breakdown. Reserve pie charts for binary or very low cardinality facets (success vs. failure, mobile vs. desktop).

Pitfall 3, Billboards without thresholds.

A billboard that is always white tells the viewer nothing. They have to remember the baseline, compare mentally, and decide whether the number is good. That cognitive work is exactly what the billboard should eliminate.

Fix: Always set thresholds on billboards. If you do not know the right threshold values, look at your historical data with a percentile query to find the normal distribution, set the warning boundary at something like the 90th percentile of normal traffic, and adjust after a week of observation.

Pitfall 4, Template variables that don't propagate to all relevant widgets.

A common trap: you add a variable, but one widget still has the service name hard coded. The variable filter changes every chart except that one, which silently shows the wrong data.

Fix: After adding a variable, go through every widget and check that the variable is referenced in the query. Use the "Include variable" toggle (per widget) intentionally, either a widget uses the variable or it explicitly does not, never accidentally.

Pitfall 5, One dashboard per team member's preference.

When everyone on the team has editor access and adds widgets freely, dashboards accumulate noise. The original design intent erodes. Within a month, the checkout dashboard has a random memory chart someone added during an incident and never removed.

Fix: Assign one owner to each dashboard. Others can clone it and experiment, but changes to the canonical version require the owner's review. Document the owner in the Markdown widget.

Pitfall 6, Forgetting that SINCE/UNTIL cannot use template variables.

You might want viewers to control the time window via a variable. It is a reasonable idea, but NRQL does not support template variables in SINCE or UNTIL clauses. The time picker in the UI is the mechanism for time control, use it instead.

Fix: Instruct viewers to use the dashboard level time picker (top right of the dashboard) to change the global time window. Widget level overrides can be set by clicking the on a specific widget.

Pitfall 7, Too many facets on a time series.

FACET on a high cardinality attribute like userId or traceId on a time series produces hundreds of lines. The chart becomes illegible and the query becomes expensive.

Fix: Facet time series only on low cardinality attributes: region, HTTP method, response code class, service name, environment. For high cardinality breakdowns, use a table widget with FACET and LIMIT.

Pitfall 8, Dashboard pages that nobody navigates to.

Multiple pages sound good in theory. In practice, if the first page does not clearly invite the viewer to look at page two, the additional pages are invisible.

Fix: Either make each page self contained and link to it directly, or keep the dashboard to one page and use accordion style layout (summary at the top, detail at the bottom). If you genuinely need multiple audiences, consider separate dashboards with a shared home page that links to each.

Terms Used.

Billboard, A widget visualization that displays a single aggregate value in large type. Supports threshold coloring (Good / Warning / Approaching Critical / Critical) that changes the widget background color automatically.

Chart type, The visualization format applied to a NRQL query result: line, area, bar, billboard, pie, table, heatmap, histogram, funnel, bullet, scatter, or markdown (text only). The choice should match the cognitive question being answered.

Dashboard, A named collection of NRQL backed widgets arranged in a page grid. Dashboards can have multiple pages, template variables, and permission settings.

Dashboard JSON, The complete serialized definition of a dashboard, exportable from the UI and importable into any account. Enables version control and code review of dashboard changes.

Faceted time series, A time series chart where the FACET clause produces one plotted line per unique value of the faceted attribute. Used to compare how multiple categories behave over time simultaneously.

Include variable toggle, A per widget setting (introduced September 2024) that controls whether a given template variable affects that widget. Allows some widgets on a page to remain "global" while others respond to the variable filter.

List variable, A template variable type where the set of valid options is a static, comma separated list defined at configuration time.

Markdown widget, A widget that renders markdown text rather than a chart. Used for headers, context, runbook links, and ownership labels.

Page, A tab within a dashboard. Each page has its own independent grid layout of widgets.

Query variable, A template variable type where the set of valid options is populated dynamically by a NRQL query, typically using uniques or keyset. Options update automatically as new attribute values appear in NRDB.

Template variable, A named placeholder  in widget NRQL queries, exposed as a filter control at the top of a dashboard. Viewers pick a value and all affected widgets rerun their queries with that value substituted.

Text variable, A template variable type where the viewer types any arbitrary string value.

Threshold, A numeric boundary set on a billboard widget (or as a marker line on a time series) that triggers a color change or reference indicator. Turns a raw number into a status signal.

newrelic one dashboard, The Terraform provider resource for managing a New Relic dashboard as infrastructure as code, using typed HCL widget blocks.

newrelic one dashboard json, The Terraform provider resource that accepts raw JSON dashboard definitions rather than typed HCL widget blocks.

NerdGraph, New Relic's GraphQL API. Exposes dashboardCreate, dashboardUpdate, and dashboardDelete mutations for programmatic dashboard management.

Going Deeper.

Practice variations on the same question:
Take the checkout health dashboard you built and clone it. Modify the template variable to allow multi select (enable the multi value option and update the WHERE clause to use ). Observe how the behavior changes and why IN is required.

Read: Template variables documentation for the full list of clauses that support variables and the toggle behavior.

Read: Chart types documentation for the complete set of visualizations and the NRQL shape each one expects.

Explore: The NerdGraph dashboard API (create and manage dashboards and create and configure widgets) for programmatic dashboard management.

Consider: The community nr labs widget pack from New Relic's labs team, which provides additional custom visualization types beyond the built in set.

Bridge to Lesson 8, Frontend (RUM) and Infrastructure Monitoring:
The checkout health dashboard you built answers "is the backend healthy?" But a user might see a slow checkout even when every backend metric is green, because the bottleneck is in the browser, not the server. Lesson 8 extends the same observability discipline forward (to browser sessions and Core Web Vitals via Real User Monitoring) and backward (to the hosts and pods that run the services), giving you a connected story from the user's experience all the way to the machine.


Part 12. Frontend And Infrastructure Monitoring.

Frontend (RUM) and Infrastructure Monitoring.
The full stack story: Connect a real user's slow page load all the way down to the saturated host behind it.

Tier: Advanced Lesson handle: Instrument the browser side of one app and one host/cluster it runs on, then produce a full stack narrative: a real user Core Web Vitals problem traced down through the backend service to the infrastructure resource behind it.

Intuition.

Imagine you are a doctor and a patient walks in complaining of chest pain. You could measure only their heart rate and call it done, that is backend only APM. But a good doctor also listens to the patient describe what they felt (the user experience), takes an X ray of the chest cavity (the host), and looks at what medications they are on (cloud dependencies). The diagnosis only makes sense with all three layers.

New Relic's frontend (Browser/RUM) monitoring, infrastructure agent, and Kubernetes integration are the three instruments that complete this picture. Each layer is an entity in NRDB, a, a Host, a, a Container. Because they are all entities in the same store, New Relic can stitch them together: a slow LCP on a real user session points to a backend trace (from L05) which points to a host with a saturated CPU (from this lesson).

The payoff is not three dashboards, it is one coherent story you can walk through without switching tools or grepping log files in a separate terminal.

What's Actually Happening.

The Browser Agent.

The browser agent is a JavaScript snippet (roughly 10, 15 KB gzipped, depending on which features you enable) that you inject into every HTML page. Once loaded, it hooks into the browser's Performance Observer API, the Fetch/XHR lifecycle, and the Error event to collect telemetry in the visitor's tab. That telemetry is batched and sent to New Relic's collector endpoints at regular intervals (first harvest roughly 10 seconds after the page load event, then approximately every 30 seconds for ongoing data).

There are three installation paths:
APM auto injection: If you already have a New Relic APM agent on the server that renders your HTML (Java.NET, Ruby, Python, Node, PHP, Go), you can flip a switch in the agent config and the agent injects the browser snippet automatically into every response. The injected snippet is pre configured with your application's license key and app ID. This is the lowest friction path and keeps the snippet version current without any deploy.
Copy/paste snippet: You generate a snippet from the New Relic UI (one per browser app entity), paste it as high in as possible (after any meta charset or X UA Compatible tags, before everything else), and deploy it yourself. This works for any stack, including static sites and CDN served SPAs.
NPM package: lets you import and initialize the agent programmatically. Useful when you need the agent to be part of your JS bundle or want to tree shake features. Configuration values (the init, info, and loader config objects) are copied from the UI the same way as the snippet.

The agent has two tiers of capability controlled by the agent type you select during setup: Lite (page load timing only, minimal data), Pro (JS errors, AJAX timings, session traces), and Pro + Session Replay (everything in Pro plus recorded user sessions). You choose the tier in the UI; there is no code change required to switch.

What the Browser Agent Collects.

All collected data lands in NRDB as typed events. The ones you will query most often:

PageViewTiming is where Core Web Vitals live. The three metrics you care about for Google's ranking signals are:
LCP (Largest Contentful Paint): How long until the largest image or text block in the viewport is rendered. Target: under 2.5 s at the 75th percentile.
INP (Interaction to Next Paint): Responsiveness, the time from user input (click, tap, keypress) until the next paint. Replaced FID as of March 2024. Target: under 200 ms at the 75th percentile.
CLS (Cumulative Layout Shift): Visual stability, the sum of unexpected layout shift scores. Target: under 0.1 at the 75th percentile.

New Relic measures these against the 75th percentile of your users, matching Google's methodology. The Browser Summary page shows a "Core Web Vitals" section with pass/needs improvement/poor ratings using those thresholds.

A single PageViewTiming observation for one page load looks like this:

Each Core Web Vital arrives as its own timing observation on the same page load row, no separate table per metric.

Session Traces (Pro tier and above) record a timeline of every network request, JS event, and error over a single page visit, like a flight data recorder for a tab. They are sampled (not every session is recorded) and capped per time window; check current docs for exact sampling limits.

Session Replay (Pro + Session Replay tier) captures a DOM mutation stream that can be replayed like a video. It is privacy aware by default: text content in input fields is masked, images can be excluded, and you can configure which elements to block. It is also sampled, typically a small percentage of sessions by default, with a configurable higher percentage for sessions that contain errors. As of mid 2025, a single "Access browser local storage" toggle in settings controls whether session traces and session replay data are collected at all; disabling it turns both off centrally.

The Infrastructure Agent.

The New Relic infrastructure agent is a lightweight daemon that runs on the host, a VM, a bare metal server, or a container. It reports to NRDB as SystemSample, ProcessSample, StorageSample, and NetworkSample events, plus the entity record that represents the host itself.

Golden signals for a host entity:
CPU % (cpuPercent in SystemSample)
Memory used % (memoryUsedPercent)
Disk I/O wait (via StorageSample)
Network throughput (via NetworkSample)
Process count and top consumers (via ProcessSample)

The agent also picks up on host integrations: if it detects MySQL, Redis, Nginx, Apache, Cassandra, or dozens of other services running locally, it can scrape their metrics automatically using bundled integration plugins. Each integration adds its own event types (e.g., MysqlSample).

The infrastructure agent's APM connection is the critical stitch point. When both an APM agent and an infrastructure agent run on the same host, New Relic correlates them by hostname. The APM summary page gains an "Infrastructure" panel showing host golden signals. The host entity's UI gains an "Applications" tab listing the APM services running on it. This is the mid stack join.

Kubernetes Monitoring.

Kubernetes introduces a layer of abstraction above the host: pods, deployments, namespaces, nodes. New Relic's Kubernetes integration, deployed via the Helm chart, instruments the cluster at multiple levels:
Control plane metrics: API server, scheduler, controller manager, etcd
Node level metrics: CPU/memory/disk per node (from kubelet and kube state metrics)
Pod and container metrics: Resource requests vs. limits, restarts, status
Workload health: Deployment replica counts, DaemonSet coverage

The chart is an umbrella that pulls in, (Fluent Bit), and optionally (eBPF based auto instrumentation using Pixie). You enable or disable each component via values flags.

New Relic also supports a fully OTel native Kubernetes path: deploy the OpenTelemetry Collector as a DaemonSet with the hostmetrics, kubeletstats, k8scluster, and k8sevents receivers, and send via OTLP to New Relic's endpoint. Telemetry from OTel instrumented pods is then automatically correlated with the cluster data because they share Kubernetes attribute metadata (k8s.cluster.name, k8s.namespace.name, k8s.pod.name). Check current docs for the OTel K8s metrics mapping, as attribute names between the two paths differ slightly.

Cloud Integrations.

AWS, Azure, and GCP integrations are polling based: New Relic calls the cloud provider's metrics APIs (CloudWatch, Azure Monitor, Cloud Monitoring) on your behalf and ingests the results as dimensional metrics. You authorize via IAM role (AWS), service principal (Azure), or service account (GCP). These integrations cover services you cannot put an agent on, S3, RDS, Lambda, ECS Fargate, Azure Functions, Cloud Run, and surface them as entities in the entity explorer alongside your instrumented services.

Entity Stitching: The Full Stack View.

The reason all of this is more than three separate dashboards is the entity model. A entity has a Related Entities panel that links to the entities that respond to its AJAX calls (detected via distributed tracing headers). Each APM service entity links to the Host or Container it runs on. The Kubernetes cluster entity tree shows the namespace becomes deployment becomes pod becomes container hierarchy.

Maps (formerly Service Map) renders these relationships as a graph. Select a browser app node; the map fans out to the APM services it calls; expand an APM node and the infrastructure nodes appear below it. Selecting any node shows its golden signals in a side panel. This graph is the UI form of the question "what does this user facing thing depend on?"

Distributed tracing (L05) adds the temporal layer: a specific slow request in a session trace contains a trace ID, which you can follow into the waterfall view to see exactly which downstream service or database call was slow. The full chain is: session trace (browser) becomes distributed trace becomes span attributes becomes host entity.

The Workflow (copy this).

Work through these steps in order. Steps 1, 3 are browser setup; steps 4, 6 are infrastructure; step 7 is stitching the full stack narrative.

Step 1, Create a Browser Application entity.
In New Relic, go to Add Data becomes Browser monitoring.
Choose your deployment method:
APM agent (if your backend already has an APM agent): select the agent, enable auto injection, redeploy.
Copy/paste: name your app, click through to the generated snippet.
If using copy/paste or NPM, choose your agent type. Start with Pro unless you specifically need Session Replay.
Note your app ID and license key in the generated config, you will need these for the NPM path.

Step 2, Inject the agent.

Copy/paste:

NPM (React example):

Deploy, then load a page in your browser. After about 30, 60 seconds, the Browser Application entity should appear in the entity explorer.

Step 3, Validate browser data and Core Web Vitals.
Navigate to your Browser Application entity.
Check the Summary page: you should see page load time, throughput, JS errors rate, and the Core Web Vitals panel (LCP, INP, CLS with pass/needs improvement/poor ratings).
Go to Page views to see per URL breakdown, which pages are slowest.
Go to JS errors to see the error fingerprinting view grouped by error message and stack frame.
Run a validation NRQL query in the query builder:

If rows come back, the agent is working.

Step 4, Install the infrastructure agent on a host.

Linux (one liner installer):

Windows: download the MSI from the New Relic UI guided install or use the newrelic cli.

Docker/container (sidecar pattern): mount the host's proc/sys filesystems into the agent container:

After installation, the host entity appears under Infrastructure becomes Hosts within a few minutes.

Step 5, Validate host data and the APM link.
Go to Infrastructure becomes Hosts. Find your host by name.
Confirm golden signals are populating: CPU %, Memory %, Disk I/O, Network.
Click the Applications tab on the host entity. If the APM agent is on the same host, your service(s) should appear here.
Go to your APM Service entity and scroll to the Infrastructure panel on the summary page, host CPU and memory charts appear inline.

Spot check with NRQL:

Step 6 (Kubernetes clusters only), Install the Kubernetes integration.

Add the New Relic Helm repo and install nri bundle:

reduces cardinality and data volume by dropping some high frequency samples, a good default. Turn it off only if you need fine grained process level data.

Validate:

Navigate to Infrastructure becomes Kubernetes for the cluster explorer UI: namespace becomes workload becomes pod becomes container drill down with live health indicators.

Step 7, Build the full stack narrative.

This is the payoff step. Pick a real LCP problem or find one by sorting the Page Views page by "Slowest average load time" or "Greatest page load time 75th percentile."

Trace path:
Browser Summary becomes Core Web Vitals: identify which page URL has the worst LCP (above 2.5 s at p75).
Page Views becomes URL: filter to that page, click into a specific slow session from the session list.
Session Trace: find the timeline event where LCP fires and look at what network requests were in flight at that moment. Note any slow AJAX calls (red bars in the trace).
If a slow AJAX call is visible, click it, it shows the backend URL. Open that URL's APM service entity.
APM becomes Distributed Tracing: filter traces for that endpoint around the same timestamp. Find a trace that matches the duration you saw in the session trace. Open the waterfall.
The waterfall shows which span is the bottleneck (database query? downstream service call? serialization?).
Click the host entity linked from the APM service. Check whether CPU or memory was elevated at the time of the request. If the host was at high CPU during that window, you have found the infrastructure root cause.
Compose the narrative in a note or incident ticket:
"At 14:22 UTC, a real user on the /checkout page experienced LCP of 4.8 s (p75 threshold: 2.5 s). The session trace shows a 3.1 s AJAX call to /api/cart/summary. Distributed trace abc123 for that endpoint at 14:22 shows an N+1 SQL query consuming 2.9 s of the span. The host was at 94% CPU during this window, likely amplifying query latency. Fix candidates: optimize the SQL query; add an index; or scale out the service to reduce CPU contention."

Produce the Artifact.

Below is a skeleton dashboard definition (expressed as a set of NRQL queries with widget descriptions) for a "Full Stack Health" page. Create this as a new dashboard in New Relic by pasting each query into the query builder and adding it to a new dashboard, or use the NerdGraph dashboard API.

Row 1, Frontend (top of the funnel)

Row 2, Backend (the service layer)

Row 3, Infrastructure (the bottom of the stack)

Add template variables (, ) using the dashboard's variable editor so the same dashboard works across environments.

Pitfalls.

Pitfall 1, Injecting the snippet at the bottom of

The browser agent must load as early as possible to capture the full page lifecycle, including early resource fetches that determine LCP. Placing it at the end of means early network calls and the LCP candidate are already resolved before the agent is active, your Core Web Vitals data will be incomplete or show artificially good LCP.

Fix: Place the snippet as the first thing in, after only the mandatory meta charset and X UA Compatible tags.

Pitfall 2, Installing both APM auto injection and a manual snippet on the same page

If you enable APM auto injection and also paste the copy/paste snippet into your template, the browser agent loads twice. This causes duplicate telemetry: doubled page views, doubled JS errors, inflated counts in every NRQL query.

Fix: Choose one injection method. If you use APM auto injection, remove any manual snippet. If you use copy/paste or NPM, disable auto injection in the APM agent config.

Pitfall 3, Session Replay masking misconfiguration

Session replay captures the DOM. If you disable masking for text inputs, you risk recording PII (passwords, credit card numbers, search terms containing names). The default masking is conservative, all text input content is masked, but teams often disable masking to "see more" and inadvertently expose user data.

Fix: Leave the default masking enabled. Use the block selector config option to explicitly exclude sensitive elements by CSS selector. Test with a privacy conscious eye before enabling replay on production.

Pitfall 4, Hostname mismatch breaking the APM/Infrastructure link

The infrastructure agent identifies a host by its hostname. The APM agent reports the same hostname. If these disagree (e.g., the APM agent is configured with a custom app name and a different hostname override, or the host reports a FQDN while the APM agent reports a short name), the two entities do not link.

Fix: Confirm that on the host and the host attribute on APM Transaction events match. You can check with:

They should overlap.

Pitfall 5, Kubernetes lowDataMode hiding the data you need

reduces data volume but drops some sample types and raises the collection interval. If you later need fine grained process level data (e.g., which container process is consuming CPU) or sub minute resolution for an incident, the data is not there.

Fix: Use as a starting point but document what it drops. For production clusters running latency sensitive services, consider turning it off and instead using NRQL aggregation and data retention settings (at the account level) to control cost rather than agent side sampling.

Pitfall 6, Confusing Session Traces with Session Replay

These are different features. Session traces are a structured timeline of network requests, JS events, and errors, text based, relatively lightweight, sampled. Session replay is a DOM recording that plays back like a video, heavier, more privacy sensitive, separately sampled. Both are Pro tier or above features, but they have separate sampling controls and different use cases.

Fix: Use session traces first for diagnosing timing and network issues (they are always on for Pro and are lighter). Add session replay only when you need to see what the user saw visually, interaction bugs, confusing UI flows, rage clicks.

Pitfall 7, Cloud integrations with polling gaps

Cloud integrations poll the provider's metrics API (CloudWatch, Azure Monitor, etc.) on a schedule, typically every 5 minutes, though some metrics are only available at coarser granularity. If you build an alert on a cloud metric expecting 1 minute resolution, the alert may not fire promptly because the data simply is not there yet.

Fix: Check the polling interval documented for each cloud integration before building time sensitive alerts on cloud metrics. For latency critical detection, instrument the application layer (APM, infrastructure agent) rather than relying solely on cloud provider metrics.

Terms Used.

RUM (Real User Monitoring): Collecting telemetry from actual user browsers as they interact with your app, as opposed to synthetic monitoring (scripted bots). New Relic Browser is New Relic's RUM product.

Core Web Vitals: A set of three user experience metrics defined by Google: Largest Contentful Paint (loading), Interaction to Next Paint (responsiveness), and Cumulative Layout Shift (visual stability). Google uses them as ranking signals. New Relic measures them at the 75th percentile of real users.

LCP (Largest Contentful Paint): Time from page navigation start until the largest image or text block in the viewport is rendered. Target: under 2.5 s at p75.

INP (Interaction to Next Paint): Time from user input (click, tap, key press) to the next visual update from the browser. Replaced FID as the Core Web Vital for responsiveness in 2024. Target: under 200 ms at p75.

CLS (Cumulative Layout Shift): A score measuring how much page content unexpectedly moves while loading (e.g., a late loading ad pushing a button the user was about to click). Target: under 0.1 at p75.

Session Trace: A structured, text based timeline of all network requests, JS events, interactions, and errors in a single browser tab session. Sampled. Available in the Pro agent tier.

Session Replay: A DOM mutation recording that can be played back visually. Captures what the user saw and did. Privacy masked by default. Available in the Pro + Session Replay tier.

PageViewTiming: The NRDB event type that carries Core Web Vitals and other timing marks emitted by the browser's Performance Observer API.

JavaScriptError: The NRDB event type created when an uncaught JS error occurs in a user's browser.

Infrastructure Agent: A lightweight host daemon that reports CPU, memory, disk, network, and process metrics from a physical or virtual host as NRDB events (SystemSample, ProcessSample, StorageSample, NetworkSample).

SystemSample: The primary event type from the infrastructure agent. Contains host level CPU, memory, and network metrics.

nri bundle: The umbrella Helm chart that installs New Relic's Kubernetes integration components: the infrastructure daemonset, kube state metrics, log forwarding (Fluent Bit), and optionally Pixie.

Pixie: An open source, eBPF based Kubernetes observability tool that New Relic integrates with via the nri bundle. It automatically captures pod level telemetry without requiring per service instrumentation.

On host Integration: A plugin bundled with the infrastructure agent that scrapes metrics from co located services (MySQL, Redis, Nginx, etc.) and reports them as typed NRDB events.

Cloud Integration: A polling based integration where New Relic calls a cloud provider's metrics API (CloudWatch, Azure Monitor, GCP Cloud Monitoring) on your behalf, ingesting the results as dimensional metrics for services you cannot agent instrument (S3, RDS, Lambda, etc.).

APM/Infrastructure Link: The automatic correlation New Relic makes between an APM service entity and the host entity it runs on, based on matching hostnames reported by both agents.

lowDataMode: A Helm values flag for the Kubernetes integration that reduces sample frequency and drops some metric types to lower data ingest volume and cost.

Browser Application entity: The New Relic entity record for a browser monitored web app. Like an APM service entity, it has golden signals, is discoverable in the entity explorer, and appears in service maps.

Going Deeper.

With full stack instrumentation in place, the next frontier is knowing when it matters. Raw charts do not answer "are we meeting our commitments?", that requires defining what good looks like (an SLI), what percentage of the time you need to be good (an SLO), and how much budget you have left before you have burned your error budget.

What to study next:
New Relic Browser docs, Core Web Vitals guide: The official step by step for diagnosing LCP, INP, and CLS regressions. Contains the Level 2 maturity scorecard rules that translate each metric into specific NRQL alert conditions.
Infrastructure on host integrations catalog: Each integration (MySQL, Redis, Kafka, etc.) has a setup guide and a set of curated dashboards in the Instant Observability catalog. These are faster than writing from scratch.
Kubernetes cluster explorer: The cluster navigator UI (Infrastructure becomes Kubernetes) has a filter by namespace, color coded health view, and direct links from pods to logs and traces, worth spending 30 minutes exploring interactively.
New Relic Maps (Advanced Maps): The graph UI that renders entity relationships. Practice reading the fan out from a browser app through its APM dependencies to their infrastructure nodes.

Bridge to L09 (Alerts, Service Levels, and Error Budgets): Now that you can see the user experience (Core Web Vitals), the backend behavior (APM), and the infrastructure state (host/cluster) in one connected view, the next question is: what threshold makes an alert worth waking someone up for, and how do you express "the product is working well enough" in a way that survives a 3 a.m. page? That is what SLOs and error budgets answer.


Part 13. Alerts Slos And Error Budgets.

Alerts, Service Levels, and Error Budgets.
From noise to trust: Move beyond ad hoc thresholds to SLO driven alerting with error budgets that your team will actually act on.

Tier: Expert Lesson handle: Define one SLO (with its SLI as a NRQL query) for a real service, then create a multi signal alert condition that pages on meaningful budget burn, and write a short justification for the threshold/window choices and how you kept it from being noisy.

Intuition.

Imagine you run a bakery. You could hang a smoke detector that screams every time the oven gets hot, but ovens are supposed to get hot, and now your staff ignores the detector. Or you could define what "good" baking looks like (temperature steady, bread rising, no char smell), track that continuously, and only sound an alarm when the day's batch is on track to be inedible before closing time.

That second bakery is running on Service Level Objectives.

The first bakery is how most teams start with alerting. They pick a threshold that feels dangerous ("error rate above 5%"), fire off a PagerDuty call at 2 a.m., the on call engineer logs in and finds it was a ten second blip during a deploy, resolves the alert, and goes back to bed. Three nights later, the same thing happens. Within a month, the on call rotation has learned to silence that alert in their sleep, which means the one time it's real, nobody moves.

The antidote is a deliberate progression:
Define what "good" means for a user, that's your SLI (Service Level Indicator).
Decide how often "good" must be true, that's your SLO (Service Level Objective).
Budget the allowed badness, that's your error budget.
Alert on meaningful consumption of that budget, that's burn rate alerting.
Let everything else, noisy thresholds, deploy spikes, expected patterns, stay quiet.

New Relic's alerting system gives you every primitive needed for this: NRQL alert conditions with static, baseline, and anomaly thresholds; signal handling (gap filling, loss of signal); FACET for multi signal conditions; policies and workflows that route issues to the right place; and a native Service Level Management feature that computes SLIs, error budgets, and burn rates directly from your NRDB data.

What's actually happening.

The alert pipeline, top to bottom.

When you create a NRQL alert condition in New Relic, here is what happens under the hood:

1. Streaming evaluation. New Relic runs your NRQL query continuously against a sliding aggregation window. Every window produces a value. That value is compared to the threshold you set. If it crosses the threshold for a configured duration, an incident opens.

2. Incidents roll up into issues. Multiple incidents, whether from the same condition or correlated ones, are grouped by New Relic into a single issue. Correlation logic considers time overlap, entity relationships, and metadata. The issue is the unit you act on; the incident is the underlying signal.

3. Policies and workflows route issues. A policy is a container for conditions that share an incident grouping strategy. A workflow watches for issues matching a filter and sends them to one or more destinations (Slack, PagerDuty, email, webhooks, etc.). Policies and workflows are separate: a policy defines grouping behavior; a workflow defines routing behavior.

4. Destinations receive the notification. A destination is a configured integration, a specific Slack channel, a PagerDuty service key, a webhook URL. Destinations are reusable across workflows.

Four handoffs between "a number crossed a line" and "a human's phone buzzes", each one is a place noise can be filtered or amplified.

Three threshold types, choose deliberately.

Static threshold.

The simplest: "alert when error rate exceeds 2% for at least 5 minutes." The number is fixed. Use this when the signal has a hard upper bound that is meaningful regardless of baseline, disk space, error rate on a payment endpoint, security event counts.

Risk: If your baseline legitimately varies, traffic is 10x higher on Mondays, a static threshold will either miss real events at low traffic or fire constantly at high traffic.

Baseline threshold (dynamic).

New Relic computes a rolling historical baseline for your signal, then alerts when the signal deviates from that baseline by a configured number of standard deviations (you set the multiplier). The baseline window used for the calculation is roughly the past few hours to days of behavior at that time of day and day of week; the exact lookback is managed internally and adjusts automatically.

Use baseline alerting for signals that have legitimate cyclical patterns, request throughput, cache hit rates, queue depths, where you care about "unusual" rather than "above X."

Risk: Baseline alerts can be slow to fire on gradual degradations. If your service slowly gets worse over two weeks, the baseline slowly follows it. Use error budget burn rates (see below) to catch slow burns.

Anomaly threshold.

Anomaly detection extends baseline alerting with upper/lower bound controls. You can set the condition to fire only on upper deviations (your error rate jumped up), only lower (your throughput dropped), or both. This is the same mechanism as baseline but surfaced in the UI with more direction control. In the NerdGraph API both appear under baseline type with direction parameters.

FACET: one condition, many signals.

When your NRQL query includes a FACET clause, New Relic creates one tracked signal per unique facet value. A single condition like.will open individual incidents per host that violates the threshold. This is enormously more efficient than creating one condition per host manually. However, it has an important implication: at high cardinality, a single condition can open hundreds of incidents simultaneously, which can be worse than the problem you were monitoring.

Rule of thumb: FACET is excellent for service level groupings (, ). Be cautious with high cardinality dimensions like or.

Signal handling: gaps and loss of signal.

Two failure modes trip up almost every team eventually.

Gap filling handles the case where your query returns no rows for a window, maybe the service is idle at 3 a.m. and produces no transactions. Without gap filling, New Relic has no value to evaluate. You can configure it to fill gaps with:
The last known value (good for metrics that don't change when idle)
A static value (e.g., fill with, useful for error counts where no data means no errors)
None (leave the gap, the condition simply doesn't fire while gapped)

Loss of signal is distinct: it fires an alert because data stopped arriving, not because a threshold was breached. This is critical for detecting dead services. If your payment processor stops sending spans entirely, a threshold based alert will never fire (there's nothing to threshold on). A loss of signal action will. You configure a "signal expiration time", how long to wait after the last data point before considering the signal lost, and choose an action: open a new incident, close existing incidents, or both.

The "false silence" anti pattern: services go dark and no alert fires because nobody configured loss of signal. This is among the most dangerous blind spots in observability.

Evaluation windows and aggregation.

Every NRQL condition has an aggregation window (how much time each evaluated bucket spans, default 1 minute, configurable from 30 seconds to 120 minutes) and an optional slide by interval for sliding window aggregation.

Sliding windows overlap the evaluation buckets, producing smoother values. Instead of one discrete minute by minute chart, you get a rolling average across the window. This is particularly valuable for sparse signals or bursty traffic where a standard tumbling window might catch a spike just by being unlucky with timing. When enabled, you set both the window size and the slide by interval, a 5 minute window with a 1 minute slide re evaluates every minute but over the past 5.

Evaluation offset (now deprecated in favor of explicit aggregation methods) controlled how long New Relic waited for late data. The replacement approach uses aggregation method (event flow, event timer, or cadence) to handle late arriving data. For most NRQL alert conditions targeting APM or infrastructure data, the defaults handle this correctly. For custom events or infrequent metrics, choose "event timer" with a generous timer window (check current docs for supported values).

The incident grouping decision.

Inside a policy, you choose how incidents from its conditions group into issues:
One issue per policy, all incidents across all conditions in this policy collapse into a single issue. Useful for a "checkout service health" policy that monitors many signals but represents one service.
One issue per condition, each condition creates its own issue. More granular; better when conditions represent independent concerns.
One issue per condition and signal (with FACET), each facet value gets its own issue. Maximally granular; use when each FACET value genuinely requires independent action.

Getting this wrong is a primary driver of alert fatigue. If you route 40 separate issues to PagerDuty for a single deploy regression, the on call engineer gets 40 pages. Group them into one.

Service Level Management: the right level of abstraction.

New Relic's Service Level Management (SLM) feature builds the SLO machinery directly on top of NRDB. Here is what it actually does:

SLI (Service Level Indicator): A ratio, good events divided by total events over a rolling window. You define "good" with a NRQL WHERE clause. New Relic stores the ratio using the events to metrics pipeline for efficiency and long retention.

SLO: A target attainment percentage over a time window (7 days, 28 days, rolling). "99% of requests should complete successfully within 500ms over any 28 day rolling window."

Error budget: The inverse. A 99% SLO over 28 days means you can have 1% bad events, about 403 minutes of full outage, or proportionally more if the degradation is partial.

Burn rate: How fast you're consuming the error budget right now, relative to the rate that would exhaust it exactly at the end of the SLO window. A burn rate of 1.0 means you're consuming budget at exactly the sustainable pace. A burn rate of 14.4 means you'd exhaust a 28 day budget in 2 days (28 / 14.4 ≈ 2 days). The Google SRE book's recommended "fast burn" threshold is approximately 14.4 no for a 1 hour alert window.

New Relic pre configures three alert types in the SLM UI based on these Google SRE recommendations:
Fast burn alert, burn rate exceeds a high multiple over a short window (e.g., 1 hour). Page immediately.
Slow burn alert, burn rate exceeds a moderate multiple over a longer window (e.g., 6 hours). Ticket urgently.
Error budget remaining, a percentage based threshold that fires when the budget is significantly depleted (e.g., less than 25% remaining at any point in the SLO window).

These are starting points. You should adjust the multipliers based on your SLO window length and your team's incident response capacity. Check current New Relic documentation for the exact default values they apply.

The workflow (copy this).

Phase 1: Define the SLO.

Step 1. Navigate to All Entities or your APM service, then open Service Levels in the left nav (or go directly to one.newrelic.com becomes Service Levels).

Step 2. Click Add a service level. Select your entity (the APM service, browser app, or synthetic monitor you want to cover). New Relic will suggest SLIs based on the entity type, for an APM service you'll typically see options for request success rate and request latency.

Step 3. Review or customize the "good" query. The default for a request success rate SLI looks roughly like:

You write two NRQL queries: one for the denominator (all events that count) and one for the numerator (events that met your definition of good). The SLI attainment is.

Step 4. Set the SLO target (e.g., ) and the SLO period (7 days or 28 days). 28 days is the Google SRE recommendation for mature services; 7 days is more appropriate when you're still calibrating.

Step 5. Save. Wait 10 minutes for the events to metrics pipeline to populate scores. The SLM dashboard will show current attainment, error budget remaining, and burn rate.

Phase 2: Create the alert conditions.

Step 6. In the SLM UI, find the Alert tab for your new SLO. Click Add alert. You'll see the three pre configured burn rate alert types. Select "Fast burn" first.

Step 7. Review the generated condition. It will be a NRQL alert condition querying the SLM generated events to metrics data. Note the burn rate threshold and evaluation window. Adjust if needed for your context (see Pitfalls below).

Step 8. Assign it to a policy. If you don't have one, create one named. Choose the grouping strategy: for SLO burn alerts, "one issue per condition" is usually right, each alert type (fast burn, slow burn) should create its own issue.

Step 9. Repeat for "Slow burn" and optionally "Error budget remaining" alerts.

Phase 3: Wire up the workflow.

Step 10. Navigate to Alerts becomes Workflows. Click Add a workflow.

Step 11. Set the filter to match your policy. You can also filter by priority level (Critical vs. Warning).

Step 12. Add a notification destination. For a high priority SLO burn alert, this is typically PagerDuty (critical) or Slack (warning). Configure the destination under Alerts becomes Destinations first if you haven't.

Step 13. Set the notification triggers: at minimum, "Issue created" and "Issue resolved". Optionally "Issue acknowledged." Do not add every state transition, this is a noise amplifier.

Step 14. Save and test with a synthetic incident or by temporarily lowering the SLO target to force a burn.

Phase 4: Add a supporting NRQL condition (the multi signal condition).

The SLM alerts cover the SLO. You also want a supporting condition that catches pathological individual signals, like a single host flooding errors, before they grow into a budget level problem.

Step 15. Create a new NRQL alert condition manually: Alerts becomes Alert Conditions becomes Create a condition.

Step 16. Write a FACET query:

Step 17. Choose threshold type: static. Set a Warning threshold (e.g., 2% for 3 minutes) and a Critical threshold (e.g., 5% for 2 minutes).

Step 18. Configure signal handling:
Gap filling: Static value (no requests = no errors).
Loss of signal: Expiration time of 10 minutes; action: open new incident.

Step 19. Set the aggregation window to 1 minute with a 3 minute slide by (sliding window). This smooths deploy time spikes.

Step 20. Add this condition to the same policy. Assign it to a separate workflow that routes to Slack (not PagerDuty), it's a supporting signal, not a wake up call.

Phase 5: Write your justification.

Before considering this done, write three sentences:
Why this threshold and window? Example: "We chose a 5% critical threshold with a 3 minute sliding window because our baseline error rate is 0.1, 0.3%, so 5% represents a genuine incident, and the 3 minute slide prevents single request anomalies from waking anyone up."
How did you prevent noise? Example: "We excluded health check URIs from both SLI queries, used gap fill with zero for idle windows, and routed the supporting FACET condition to Slack rather than PagerDuty."
What signals the SLO is untrustworthy? Example: "If the error budget reads 100% remaining for more than 3 days in a row, the 'good events' query is probably too permissive and we should revisit the definition."

Produce the artifact.

Below is a filled in template. Adapt the service name, numbers, and SLO target to your real service. This is the artifact you walk away from this lesson having produced.

sql
FROM Transaction
SELECT count
WHERE appName = 'checkout service'
AND transactionType = 'Web'
AND request.uri NOT LIKE '/health%'
AND request.uri NOT LIKE '/ready%'

sql
FROM Transaction
SELECT count
WHERE appName = 'checkout service'
AND transactionType = 'Web'
AND request.uri NOT LIKE '/health%'
AND request.uri NOT LIKE '/ready%'
AND httpResponseCode 500
AND duration 0.8

Pitfalls.

Pitfall 1: Alerting on the same signal twice, differently.

Symptom: Both a raw error rate threshold condition and a burn rate condition fire on the same event, creating two PagerDuty pages for one incident.
Fix: Use grouping strategy. Put both conditions in the same policy with "one issue per policy" grouping, or route them to different destinations with different severity. The SLO burn alert is the authoritative page; raw threshold alerts are supporting context.

Pitfall 2: Including infrastructure noise in the SLI denominator.

Symptom: Your SLO attainment drops during every deploy because 503s during pod restarts count as failures, burning error budget for a planned operation.
Fix: Exclude known noisy conditions from the "valid events" query. Common exclusions: health check endpoints, requests during rolling restart windows (if you can tag them), synthetic monitors. Alternatively, define your SLO as "production user traffic" and make that explicit in the WHERE clause. Burning budget during planned maintenance is a business choice, be explicit about whether you allow that or prefer to pause SLO tracking.

Pitfall 3: Loss of signal on a FACET condition.

Symptom: You enable loss of signal on a condition that FACETs by host. When a host scales in normally (autoscaling), every deprovisioned host fires a loss of signal incident.
Fix: Either disable loss of signal on FACET conditions with dynamic membership, or scope the FACET to stable entities (services, environments) that don't come and go. Put loss of signal monitoring on a separate, non faceted condition that monitors the aggregate signal.

Pitfall 4: Setting the SLO target too high before you have baseline data.

Symptom: You set 99.9% because it "sounds right," but your service historically runs at 99.7%. You're permanently over budget from day one, burning budget continuously, and every alert fires.
Fix: Measure first, then target. Run your SLI query against 30, 90 days of historical data before setting the target. A good starting SLO is at or just below your historical p50 attainment, then ratchet up as you improve the service. An SLO you can't meet trains your team to ignore it.

Pitfall 5: Not excluding health and readiness endpoints.

Symptom: Kubernetes liveness probes hit every few seconds. They're included in your SLI denominator and numerator. They inflate your "good event" count and occasionally fail during restarts, burning budget for a non user facing event.
Fix: Explicit in both denominator and numerator queries. Do this before you set your SLO target.

Pitfall 6: Using a static threshold where a baseline would serve better.

Symptom: Your checkout service handles 100 RPS on weekdays and 20 RPS on Sunday mornings. You set a static threshold of 50 errors/minute. It never fires on Sunday (20 no any rate 50) but fires every busy Friday afternoon (100 no 0.5 = 50, which is only a 0.5% error rate).
Fix: For rate based signals, use percentage rather than count., now 0.5% is 0.5% regardless of traffic volume. Reserve baseline thresholds for signals where even the percentage is expected to vary cyclically.

Pitfall 7: Every workflow routes to PagerDuty.

Symptom: On call rotation receives 200 pages per week, most of which are resolved automatically or require no action within minutes of firing.
Fix: Establish a severity contract. Critical (page, SLO fast burn, loss of signal, security events) becomes PagerDuty. Warning (SLO slow burn, per host anomalies, synthetic degradations) becomes Slack. Informational (deploy events, capacity headroom) becomes dashboard only or a low priority Slack channel. Enforce this in workflow filters, not in individual condition settings, it's easier to reason about and audit.

Pitfall 8: Forgetting the "resolved" notification.

Symptom: Engineers receive a page at 2 a.m. and start investigating. The issue resolves at 2:17 a.m. Nobody gets notified. Engineer continues troubleshooting until 4 a.m.
Fix: Always configure "Issue resolved" as a notification trigger in your workflow, in addition to "Issue created." This is an opt in in New Relic workflows, not a default.

Pitfall 9: Burn rate threshold not calibrated to your SLO window.

Symptom: You have a 7 day SLO window but kept the default fast burn threshold that was calculated for a 28 day window. You now require a 4 no higher burn rate before alerting, which means your budget can be fully exhausted before you're paged.
Fix: Recalculate burn rate thresholds when you change your SLO window. The general formula for a fast burn threshold (for a 1 hour alert window) is:

For a 99.5% SLO over 7 days, if you're willing to tolerate consuming 5% of the budget in the first 1 hour window before alerting:

Compare with 28 day equivalent. Very different. New Relic's pre configured values assume 28 days. Check current documentation for the exact defaults applied.

Terms used.

Aggregation window, The time bucket duration over which NRQL aggregates data before the result is evaluated against a threshold. Default 1 minute; configurable from 30 seconds to 120 minutes.

Anomaly threshold, An alert condition threshold type that fires when a signal deviates from its dynamically computed baseline by a configured number of standard deviations, with optional upper/lower directionality.

Baseline threshold, A threshold type where New Relic computes an expected value range from historical data (at matching time of day and day of week) and alerts on deviations. The ancestor of anomaly detection in New Relic; the two are now largely unified.

Burn rate, The rate at which the error budget is being consumed relative to the sustainable pace. A burn rate of 1.0 is exactly sustainable; 14.4 would exhaust a 28 day budget in approximately 2 days.

Destination, A configured integration endpoint (Slack channel, PagerDuty service, webhook) that receives notifications from workflows. Reusable across multiple workflows.

Error budget, The complement of the SLO target over its window. A 99.5% SLO means 0.5% of events may be "bad", that 0.5% is the budget. Budget is consumed by bad events and replenished as the window rolls.

FACET (in alerts), A NRQL clause that causes one alert condition to track multiple independent signals, one per unique value of the faceted dimension. Each faceted signal can open its own incident.

Gap filling, Configuration on a NRQL alert condition that determines how to handle time windows in which no data points are received: fill with the last known value, a static value, or leave empty.

Incident, The atomic unit of alert state in New Relic. An incident opens when a condition's threshold is breached and closes when the signal recovers (or is manually closed). One condition can have multiple simultaneous open incidents if it FACETs.

Issue, A grouping of one or more incidents, produced by the correlation and grouping logic inside a policy. The issue is what a workflow routes to a destination.

Loss of signal, A condition behavior that fires an alert specifically because data stopped arriving, rather than because a threshold was breached. Essential for detecting silently dead services.

Policy, A container for alert conditions that defines the incident grouping strategy: how multiple incidents from the same policy get consolidated into issues.

SLI (Service Level Indicator), A ratio of good events to total valid events, expressed as a percentage. Defined by two NRQL queries: one for the denominator, one for the numerator.

SLM (Service Level Management), New Relic's built in feature for defining, tracking, and alerting on SLIs, SLOs, error budgets, and burn rates, with an events to metrics pipeline backing the score computation.

SLO (Service Level Objective), A target attainment percentage for an SLI over a rolling time window. The contract between your team and your users (or your team and itself).

Sliding window aggregation, An aggregation mode where evaluation windows overlap (controlled by a slide by interval), producing smoother signal values by averaging over a longer period than the evaluation frequency.

Static threshold, The simplest alert condition type: alert when the signal is above (or below) a fixed number for a given duration. Best for hard bounded metrics where the meaningful value doesn't vary with baseline.

Workflow, The routing layer in New Relic alerting. A workflow watches for issues matching a filter and sends them to destinations. Separate from the policy layer (which handles grouping).

Going deeper.

You've now got the full alert to SLO to budget stack. A few directions to push further:

Tighten the SLI definition over time. Your first SLI is almost certainly too broad. Over the next few months, watch what events fail: timeouts vs. 500s vs. bad payloads. Consider splitting into multiple SLIs per endpoint class (payment vs. catalog vs. auth) so you can track reliability at the service boundary that matters most to each user journey.

Multi window burn rate alerting. The Google SRE book recommends pairing a fast burn alert (short window, high multiplier) with a slow burn alert (long window, moderate multiplier) to catch both acute incidents and slow degradations. New Relic's SLM pre configures this, but read the underlying burn rate formula so you can defend or tune the thresholds during postmortems.

Muting rules for planned maintenance. New Relic supports complex muting rules that suppress notifications based on entity attributes, time windows, or NRQL conditions. Before your next planned maintenance window, write a muting rule that targets your SLO conditions, this prevents burning error budget on scheduled downtime and keeps the budget meaningful.

NerdGraph automation. Every alert condition, policy, workflow, and SLI you created in the UI is reproducible via NerdGraph (New Relic's GraphQL API) or Terraform (newrelic provider). At the scale of dozens of services, the UI doesn't scale. Review the NerdGraph NRQL alert conditions tutorial and the Terraform registry entry to start codifying your alerting as infrastructure.

A minimal NerdGraph mutation for the per host static condition from the workflow above:

Alert quality audit. Periodically query NrAiIncident and NrAiIssue events in NRDB to measure your own alerting health: mean time to resolve, false positive rate (incidents that close without human action within N minutes), and alert volume per on call shift. This data lives in New Relic; use it.

Bridge to Lesson 10. The final rung of this curriculum examines sampling, cardinality, and cost. Everything you just built, SLI queries, FACET conditions, burn rate metrics, has a cost in data ingest and query compute. Rung 10 asks: how do you design the observability architecture so you can afford to have this level of fidelity? The answer involves tail sampling, cardinality budgets, and retention tiers, the decisions that separate an org that outgrows its observability bill from one that scales with confidence.

Sources consulted for factual verification: New Relic Alert Conditions docs, Create NRQL Alert Conditions, Anomaly Detection, Streaming Alerts Key Terms, Loss of Signal and Gap Filling, Service Level Management intro, Create SLIs and SLOs, Alerts on Service Levels, Workflows, Muting Rules, Sliding Window Aggregation. Exact default values and limits change; verify against current documentation before implementing.


Part 14. Sampling Cardinality Cost And Architecture.

Sampling, Cardinality, Cost, and Observability Architecture.
Design before you deploy: an architect's guide to keeping observability affordable, answerable, and defensible at scale.

Tier: Master Lesson handle: Write an observability architecture decision record (ADR) for a multi service system, what you instrument, your sampling strategy, which high cardinality attributes you keep vs. drop, retention tiers, and an ingest cost estimate, with explicit "verify against current pricing docs" callouts throughout.

Intuition.

Imagine you are building a city water system. You could pipe every drop of rain that falls on the catchment area straight into the reservoir, but the reservoir would overflow, the pipes would burst under pressure, and the bill for pumping would bankrupt the municipality. Instead, engineers build an intake with grilles (coarse filtering), a settling tank (drop noisy sediment early), a treatment plant (transform and enrich what remains), and tiered storage: a high access fast tank for today's demand, a slower cheaper tank for the weekly reserve, and an archive aquifer for long term records.

New Relic observability at scale works the same way. Your telemetry pipeline is the water system. Raw spans, logs, metrics, and events are the rainfall. You cannot afford to keep all of it at full fidelity forever, and you do not need to, you need the right drops, at the right granularity, for the right duration.

The four levers are:
Sampling, which traces you keep at all, and when you decide (at the head, before you know the outcome, or at the tail, after you can see the full picture).
Cardinality control, how many unique time series your metrics create, and the cost that creates in both query performance and billing.
Drop and transform rules, surgical pipeline filters that remove or reshape data before it lands in NRDB and bills you.
Retention tiers, how long each data type lives, and what you pay to extend it.

A senior architect's job is to combine these four levers into a coherent observability strategy: cheap enough to sustain, rich enough to answer every question you care about, and documented well enough that the next engineer does not accidentally undo it.

What's actually happening.

The consumption model.

New Relic's pricing has two axes: data ingested (measured in GB per month) and users (full platform vs. basic). Every account gets a free monthly ingest allowance; beyond that you pay per GB. Data Plus is a higher tier that offers extended retention, higher query limits, HIPAA/FedRAMP eligibility, and streaming export, at a higher per GB rate.
Verify against current docs: pricing figures shift. Before committing to a budget, check newrelic.com/pricing and the New Relic pricing billing docs for current per GB rates, free tier amounts, and Data Plus add on cost. As of mid 2026 third party sources report roughly $0.40/GB (original data) and $0.60/GB (Data Plus) above the free allowance, treat these as illustrative, not contractual.

Retention defaults differ by data type and plan. Logs have shorter default retention on original data than on Data Plus; metrics and events have their own defaults. Data Plus historically offered roughly 90 days of extended retention for most types beyond the defaults, plus up to 120 days for logs, but verify current retention schedules in the docs before designing around specific numbers.

Head based vs. tail based sampling.

Head based sampling is a coin flip at the moment the first span is created. The agent decides, before it knows whether the request will succeed, time out, or error, to keep or discard this trace. The decision propagates via the traceparent header: if the root service says "keep," every downstream service also keeps its spans for that trace. New Relic APM agents use adaptive head based sampling by default, targeting a configurable number of traces per minute per service (the Java agent defaults to 120 traces/minute; other agents have their own defaults, check agent specific docs). At low traffic this captures nearly everything. At high traffic you keep a statistically representative sample of the shape of your traffic, but individual rare events, a single slow outlier in a sea of fast requests, may be discarded.

This is the fundamental problem with head based sampling: it is blind to outcome. A 30 second database timeout that affects 0.001% of traffic has the same probability of being sampled as a fast, healthy request. At high throughput, slow outliers are almost certainly discarded.

Tail based sampling flips the timing. You buffer span data until the trace is complete (or a timeout elapses), then make the keep/discard decision with full knowledge of the outcome. Want to keep every trace with an error, every trace over 2 seconds, and a 1% random sample of everything else? That is a tail based policy. The catch: you need somewhere to buffer incomplete traces while you wait. That buffer is stateful infrastructure, either inside your own collector (the OpenTelemetry Collector's tailsampling processor) or in New Relic's managed cloud.

Infinite Tracing is New Relic's managed tail based sampling service. You configure your agents or OTLP pipelines to send 100% of span data to a trace observer, an AWS hosted endpoint that buffers spans per trace and applies your sampling policies after the trace closes. You define rules: keep all traces with errors, keep all traces above a latency threshold, keep a random percentage of the remainder. The trace observer then forwards only retained traces to NRDB. You pay for what lands in NRDB, not for what the observer evaluated and discarded.

The cost math matters: Infinite Tracing shifts your spend from "pay for everything you send" to "pay only for what you decide to keep." For a service generating millions of spans per minute, the ingest reduction can far exceed the overhead of routing through the trace observer. For a small service where head based sampling already captures all meaningful traces, Infinite Tracing may add operational complexity without meaningful saving.

Cardinality and its effects.

A metric time series is the combination of a metric name and a unique set of attribute key value pairs. Every new combination of values creates a new series. If you tag a metric http.server.duration with service.name, http.method, http.status code, and http.route, the cardinality is the product of unique values across all those dimensions. Add a user.id attribute, potentially millions of unique values, and the cardinality explodes past any practical limit.

New Relic enforces per account and per metric cardinality budgets. When you exceed the per metric budget, New Relic stops creating rollup aggregates for that metric for the rest of the UTC day, though raw data continues to arrive and can still be queried via high cardinality NRQL queries. When you exceed the account wide budget, aggregate rollups stop across the board. Rollups are what power fast, cheap NRQL queries; losing them turns every chart into a slow, expensive raw scan.
Verify against current docs: cardinality limits vary by edition and can be increased with add ons. The cardinality management docs show current default and maximum budgets per account and per metric. Do not design attribute schemas without reading them.

The management tools are:
Metric aggregate pruning rules: tell New Relic to exclude specific attributes from rollup aggregation while keeping them on raw metric data. Ideal for attributes like container.id or request.id, you want them on raw spans for debugging, but you do not want them cardinality exploding your rollups.
Drop attributes at ingest: remove the attribute from all stored records entirely, reducing both cardinality and raw ingest volume.
Pipeline Control rules: filter or transform telemetry before it reaches NRDB (see below).

Drop rules and Pipeline Control.

Until mid 2025, New Relic's primary ingest side filter was the NRQL drop rule, configured via NerdGraph. Drop rules applied a NRQL WHERE clause to incoming data and discarded matching records (or attributes within records) before storage. They are simple, powerful, and widely used, but as of mid 2026 they are end of life for new customers, replaced by Pipeline Control cloud rules.

New Relic Control (introduced April 2025) is a broader control plane that includes:
Pipeline Control Gateway: an agent you deploy in your own infrastructure (typically Kubernetes), based on OpenTelemetry Collector internals. It intercepts telemetry before it leaves your network, applies filter/sample/transform rules, and forwards only retained data to New Relic. This reduces both ingest cost and network egress.
Pipeline Control Cloud: the managed equivalent, New Relic applies your rules server side, after data arrives at their ingestion edge but before it hits NRDB.

Gateway rules are organized into three categories: sample rate (probabilistic keep/discard), filter (condition based drop of entire records or attributes), and transform (rename, redact, add, or remove fields). You define them via a UI or YAML; no custom code required.

A filter rule dropping load balancer health check logs before they leave your network looks roughly like:

The rule never touches New Relic's ingest bill, the bytes are discarded before they leave the gateway.

The architectural implication: for any organization with meaningful ingest, Pipeline Control Gateway is worth evaluating. Agent side filtering is the cheapest place to cut volume, data that never leaves your network costs nothing.

The data governance mindset.

Every attribute you collect is a decision with a price. The governance questions are:
Who actually queries this attribute? If nobody writes a NRQL WHERE or FACET on it within 90 days, it is almost certainly noise. Audit your saved queries and dashboards.
Is this attribute high cardinality, and does the cardinality help? http.route (dozens of unique values) is useful for faceting. user.id (millions of unique values) is useful for single trace debugging but toxic for rollups.
What is the blast radius if we lose this data? Some attributes are regulatory requirements (audit logs for PCI/HIPAA). Some are nice to have. Build a tiered list.
What is the minimum retention this data needs? Most operational debugging is done within 24, 48 hours. SLO trending needs weeks. Compliance audit trails may need years. Match retention to purpose.

The workflow (copy this).

This is the end to end process for designing observability architecture for a multi service system.

Step 1: Map your services and data volumes
List every service that will emit telemetry. For each, estimate:
Requests/minute at peak
Average spans per request (including downstream calls)
Average log lines per request
Custom metrics emitted
Do rough math: gives you raw monthly span volume before any sampling. Do the same for logs and metrics.
Identify your top 3 ingest contributors. This is where your optimization energy should go first.

Step 2: Choose your sampling strategy per service

For each service, answer: "Can head based sampling preserve the traces I need to debug?"
Low traffic services (under 1,000 req/min per instance): head based sampling at a high rate (e.g., 100%) is typically fine. You will see nearly everything.
High traffic services with rare, important errors: head based sampling will miss errors. Evaluate Infinite Tracing.
High traffic services where errors are common and easy to reproduce: head based sampling plus error sampling rules (keep all error traces, sample the rest at 1%) may be sufficient without Infinite Tracing.
Services where latency outliers drive SLO burns: Infinite Tracing with a latency threshold rule is the right call.

Traffic volume alone doesn't decide the strategy, it's volume combined with how much an undetected outlier would cost you.
Verify against current docs: Infinite Tracing availability and pricing details, check Introduction to Infinite Tracing for current region availability and configuration requirements.

Step 3: Audit your attribute schemas
For every custom metric, list all attributes. Mark each as: low cardinality, useful for faceting (e.g., env, region, http.method): high cardinality, useful only for per trace debugging (e.g., container.id, request.id)
drop: no known query use case
Configure metric aggregate pruning rules for attributes.
Configure drop rules (Pipeline Control cloud rules or gateway rules) for drop attributes.

Step 4: Define retention tiers

Match each data type to a retention requirement:

Configure extended retention for data types where your requirement exceeds the default. Remember that extended retention costs more, only extend what you actually query at that age.

Step 5: Estimate ingest cost

Build a spreadsheet with columns:
Data type (spans, logs, metrics, events)
Estimated monthly GB (from Step 1, after sampling and drop rules)
Retention tier (original vs. Data Plus)
Estimated monthly cost
Verify against current pricing docs: use newrelic.com/pricing for current per GB rates and free tier allowance before finalizing this estimate. Pricing changes; a spreadsheet built on stale numbers is not a budget.

Step 6: Write the ADR

Document your decisions in an Architecture Decision Record (see the "Produce the artifact" section below). File it in your team's decision log. Revisit it quarterly.

Step 7: Instrument, then validate ingest

After deploying your configuration:
Query NrConsumption or the Data Management Hub in New Relic to see actual ingest by data type, sub account, and integration.
Compare actual to estimate. Identify surprises.
Adjust drop rules and sampling rates based on real numbers, not projections.

Produce the artifact.

Below is an ADR template for a fictional three service e commerce system (API gateway, order service, inventory service). Fill in the bracketed sections with your real values.

Pitfalls.

Pitfall 1: Building the cost estimate on stale pricing numbers

Per GB rates, free tier allowances, and Data Plus pricing all change. An estimate built from a blog post from a year ago may be off by 30, 50%. Always pull numbers from newrelic.com/pricing at the time you are committing to a budget. Mark every number in the ADR with a "verified on date " note.

Fix: Put a "pricing verified on date " line in your ADR. Set a calendar reminder to re verify quarterly.

Pitfall 2: Head based sampling and thinking you will see errors

The most common observability architecture mistake: deploying head based sampling on a high traffic service, then discovering during an incident that the one trace showing the bug was discarded. Error traces at 0.1% of traffic are almost guaranteed to be dropped by default head based sampling at high volume.

Fix: For any service handling more than a few thousand requests per minute where errors are rare, evaluate Infinite Tracing with an explicit "keep all error traces" rule. If Infinite Tracing is not appropriate, at minimum configure the agent to keep all error flagged spans, check your agent's documentation for the sampling target and error override configuration.

Pitfall 3: Adding a user ID or session ID to a metric

This is the single most reliable way to blow your cardinality budget. You have a metric checkout.duration. You tag it with user.id. You have 2 million users. You now have 2 million unique time series for one metric. Rollups stop. Every chart on your checkout dashboard breaks for the rest of the UTC day.

Fix: Never put unique per request or unique per user identifiers on metrics. They belong on spans (where they help you find a specific trace) and on logs (where you search by them). Use metric aggregate pruning for attributes that are high cardinality but legitimately useful in raw context.

Pitfall 4: Dropping data without testing the downstream impact

A drop rule that removes "noisy health check logs" may also accidentally remove a health check that fires before a service crash, the one log line you actually needed. Drop rules are permanent and immediate; once a record is dropped, it is gone.

Fix: Before enabling a drop rule in production, test the NRQL WHERE clause against live data: run it as a SELECT COUNT query and inspect a sample of matching records. Confirm you understand what you are dropping. For Pipeline Control gateway rules, test in a staging environment first.

Pitfall 5: Designing for current traffic, not for growth

You instrument 10 services and your ingest is well within free tier. Then you add 30 more services, traffic doubles, and your ingest bill surprises finance. The architecture that worked at small scale was never designed to scale.

Fix: Build your sampling strategy to be parameterized, not hard coded. Document the thresholds at which you would reconsider Infinite Tracing for a service. Build an ingest budget alert in New Relic (alert on NrConsumption approaching a threshold) so you have warning before you get a surprise bill, not after.

Pitfall 6: Confusing NRQL drop rules (legacy) with Pipeline Control rules (current)

As of mid 2026, NRQL drop rules are end of life for new customers, replaced by Pipeline Control cloud rules. Documentation examples you find online may show NerdGraph mutations for NRQL drop rules that no longer apply to new accounts.

Fix: If you are a new customer (post May 2025), use Pipeline Control cloud rules. If you are an existing customer with legacy NRQL drop rules, plan migration to Pipeline Control before the June 2026 end of life date. Check docs.newrelic.com/docs/data apis/manage data/drop data using nerdgraph/ for current guidance.

Pitfall 7: Treating the ADR as a one time document

An observability ADR written at launch reflects the system at launch. Six months later the system has three new services, traffic is 3x higher, and nobody updated the document. The next engineer makes decisions based on a stale architecture that no longer matches reality.

Fix: Treat the ADR as a living document with a mandatory review cadence tied to real triggers: new service onboarding, quarterly cost review, significant traffic change. Assign ownership.

Terms used.

Head based sampling
A sampling decision made at the start of a trace (on the first span), before the outcome is known. Cheap and simple; blind to errors and latency outliers that occur later in the trace.

Tail based sampling
A sampling decision made after all (or most) spans in a trace have arrived, allowing decisions based on the full outcome, whether the trace errored, how long it took, whether it crossed a specific service. Requires a stateful buffer to hold spans while waiting for the trace to complete.

Trace observer
New Relic's cloud based endpoint for Infinite Tracing. Receives 100% of your span data, buffers spans per trace, applies tail based sampling rules, and forwards retained traces to NRDB. Deployed per AWS region.

Infinite Tracing
New Relic's managed tail based sampling product. You send all spans to the trace observer; it keeps only the traces your rules select. You pay only for what lands in NRDB, not for what the observer evaluated and dropped.

Cardinality
The count of unique time series for a metric, determined by the number of unique combinations of attribute key value pairs. Exceeding per metric or per account cardinality budgets stops rollup aggregation for the remainder of the UTC day.

Metric aggregate pruning
A New Relic feature that excludes specific attributes from metric rollup aggregation while retaining them on raw metric data. Used to manage cardinality for attributes that are high value in raw context but dangerous in rollups.

Pipeline Control
New Relic's telemetry pipeline management product (introduced April 2025). Includes a self hosted Gateway (OpenTelemetry based) and a managed Cloud option. Replaces NRQL drop rules for new customers.

Pipeline Control Gateway
The self hosted component of Pipeline Control, deployed in your own infrastructure. Intercepts telemetry before it leaves your network and applies filter, sample, and transform rules.

NRQL drop rule (legacy)
A pre Pipeline Control mechanism for dropping data at ingest, defined via NerdGraph. End of life for new customers as of mid 2026; replaced by Pipeline Control cloud rules.

Data Plus
New Relic's higher tier data option. Offers extended retention, higher query limits, HIPAA/FedRAMP eligibility, and streaming export at a higher per GB rate than Original Data. Verify current specifics at the pricing docs.

Retention tier
The duration for which a data type is stored before automatic deletion. Different data types (logs, metrics, traces, events) have different defaults; extended retention can be purchased within limits.

ADR (Architecture Decision Record)
A short, structured document capturing a significant architectural decision: context, the decision made, alternatives considered, and consequences. Used to make decisions auditable and reversible.

NrConsumption
A New Relic event type that tracks data ingest by account, data type, and time period. Used to monitor actual ingest against budget and identify top contributors.

Going deeper.

The next thing to study: With your architecture documented, the operational practice is continuous governance, monitoring your ingest with NrConsumption NRQL queries, building dashboards that track ingest by source, and running quarterly ADR reviews against actual cost data. Study New Relic's Data Governance and Optimization guide for a structured maturity model.

On the OpenTelemetry path: If your organization is moving toward OTel native instrumentation, study the OpenTelemetry Collector's tailsampling and probabilisticsampler processors alongside New Relic's OTLP endpoint, the same architectural tradeoffs apply, but the configuration syntax is YAML based OTel rather than New Relic specific.

The honest capstone bridge: This lesson is the end of the ladder, but observability architecture is never finished. The system changes, the traffic changes, the pricing changes, and the questions your team asks change. The engineers who do this well are not the ones who built the perfect setup on day one, they are the ones who built a setup defensible enough to survive, with review mechanisms that catch drift before it becomes a crisis. You are now one of them.


Part 15. Debug.

New Relic: Debugging at Staff Level.
The staff level playbook for debugging with New Relic, the characteristic ways an observability instrumented system fails, the first fifteen minutes triage order and why that order, how to bisect a distributed fault, the classic nightmare bugs, the false trails that reliably fool people, and when to stop root causing and stabilize.

Debugging with an observability platform is a different skill from debugging with a debugger. You are not stepping through code; you are reasoning backward from telemetry to cause, across services, under time pressure, with incomplete and sometimes misleading data. This page is about doing that well: knowing how the telemetry itself lies, in what order to look, how to cut a distributed search space in half, and, the hardest staff judgment, when to stop investigating and just make the bleeding stop.

A meta point that governs everything below: in this domain, some of your hardest bugs are bugs in the observability, not in the system. A missing span, a dropped trace, an attribute you never captured, a clock skew across hosts, these masquerade as application faults and send whole teams down the wrong tunnel. Staff level debugging here means holding two hypotheses at once: "the system is broken" and "my view of the system is broken."

How this layer fails.

The characteristic failure modes of an observability instrumented system are not the same as the failure modes of the application itself, they are the ways the telemetry distorts, drops, or misrepresents what happened.
The dropped trace blind spot. Default head based sampling decides whether to keep a trace at the request's start, before anyone knows it will be slow or error. So the exact traces you most want to inspect are disproportionately the ones that were never kept. The system fails, and your best diagnostic instrument has no record of it.
The broken trace stitch. A service forgets to propagate traceparent, or a message broker sits between two services and severs the context, and the trace splits into two disconnected fragments. The waterfall looks complete, it just quietly ends at the boundary, so you conclude the downstream work was fast when in truth it was never linked.
The missing attribute wall. You need to know whether the failure is tenant specific, region specific, or flag specific, and the attribute that would answer it was never captured. The query is trivial; the data does not exist. You cannot retroactively add a dimension to events already written.
The wrong event type void. You query for data an OTLP pipeline wrote to Span, or for something stored as an event, and get an empty result that looks like "no problem here" rather than "you asked the wrong table."
Aggregate anesthesia. A p95 or an average smooths a bimodal reality into a comfortable middle. One tenant on fire, ninety nine healthy, and the mean looks merely warm. The dashboard is green while a customer is down.
Cardinality and cost self inflicted wounds. A high cardinality attribute promoted to a metric dimension explodes the number of time series, slows queries, and can trip account cardinality limits, so the instrument degrades exactly when load is highest.
Clock skew distortion. Spans and logs are timestamped by the hosts that emit them. When those clocks disagree, the waterfall shows a child starting before its parent, or negative durations, or a log that appears to precede the event it describes.
Ingest lag masquerading as recovery. Telemetry arrives with latency. During a fast moving incident, "the graph went quiet" can mean "it recovered" or "ingest is delayed" or "the service died and stopped emitting", three very different worlds that look identical for a few minutes.

The triage sequence.

The first fifteen minutes are about narrowing, not solving. The order below is chosen so that each step either localizes the problem or hands you a specific artifact (a marker, a facet, a trace.id) to carry into the next.
Confirm the symptom is real and read its shape (first 2 min). Open the affected entity's APM summary. Which golden signal moved, latency, throughput, or errors, and when did it start? The shape is a branch point: latency only points downstream; throughput collapse points upstream of this service; errors only points at a change (deploy/config/dependency). Getting this wrong sends you the wrong direction for the whole incident, so spend the two minutes.
Check for a deployment marker at the inflection point (next 1 min). Before anything clever, ask "did something change here?" If a marker sits at the exact moment the line stepped, you have very likely found the cause in sixty seconds, go to the diff, not the trace. Most incidents are changes, and this is the cheapest possible test for "was it a change."
Establish blast radius by faceting (next 3 min). Take the moved signal and FACET it, by host, endpoint, tenant, region. One host? Suspect that box or pod. One endpoint? Suspect that code path or its dependency. One tenant/region? Suspect data shape or a regional dependency. Everything uniformly? Suspect a shared dependency or platform wide change. This single step usually cuts the search space by an order of magnitude and tells you whether you are chasing a local or a global fault.
Follow the narrowed signal into a trace (next 5 min). Now, not before, open distributed tracing for the affected slice. Find the widest latest span (where time lives) or the erroring span (where failure lives), and read the gaps as carefully as the bars. Pivot from the guilty span to the entity that owns it.
Land on logs in context for the "why" (remaining time). Carry the trace.id from the guilty span into. This is where a distributed abstraction becomes a concrete "connection pool exhausted" or "downstream returned 503." You arrive here already knowing where to read, so logs are a scalpel, not a firehose.

The logic of the order: cheapest and most orienting first (shape, then "did it change"), then narrow the population (facet), then pay the cost of descending into individual requests (trace), and only finally read the verbose detail (logs). Reverse this order, start in logs, and you burn your fifteen minutes drowning.

Localizing the fault.

Distributed debugging is a search problem: the fault is somewhere in a graph of services, hosts, time, and request attributes, and your job is to halve that space repeatedly. New Relic gives you several axes to bisect along.
Bisect by service, along the trace. The trace waterfall is a bisection tree. Is the latency in this span's own work, or in the gap waiting on its child? Walk down the tree toward the child that owns the time; each hop halves the number of services still in play until you reach a leaf that is genuinely slow rather than merely waiting.
Bisect by dimension, with FACET. When you do not yet know which population is affected, faceting is binary search over attributes. Facet by host to separate "one bad box" from "all boxes." Facet by endpoint to separate "one code path" from "the whole service." Facet by tenant/region to separate "bad data/regional dependency" from "universal." Each facet either isolates the culprit or eliminates a whole axis.
Bisect by time, against change events. Pin the exact inflection timestamp from a TIMESERIES query, then line it up against deployment markers, config changes, feature flag flips, and infrastructure events. "It started at 14:07" plus "the flag flipped at 14:06" is often the entire investigation. Time is frequently the fastest axis because changes are discrete and timestamped.
Bisect the stack vertically. Symptom in the browser but backend clean? The fault is above your service, RUM, network, third party script. Backend metrics clean but the host is thrashing? The fault is below, infrastructure. Walk RUM becomes APM becomes infrastructure and stop at the layer where the numbers first go abnormal; the layers above are victims, the layer below is (probably) the cause.
Bisect "is it the system or is it my telemetry." When results are contradictory or impossible (a child before its parent, a service that "went fast" right at a broker boundary, a green dashboard over a real outage), spend one deliberate cycle asking whether the instrument is the fault: broken trace stitch, clock skew, dropped sample, wrong event type, ingest lag. Ruling the telemetry in or out early prevents the classic multi hour chase of an application bug that does not exist.

The hard bugs.

These are the recurring nightmares. Each fools people the same way; here is how a staff engineer corners each.

1. The intermittent tail (a heisenbug in the p99). Everything is fine except a thin, unpredictable slice of slow requests, and every trace you open happens to be fast, because head based sampling kept the boring ones. Cornering it: stop hunting individual traces and query the population, to characterize the tail statistically, finding the shared attribute of the slow requests even when you cannot catch one live. If the interesting traces are being sampled away, this is the case for tail based Infinite Tracing: keep the slow and erroring, drop the routine.

2. The prod only ghost. Reproduces in production, never in staging. Almost always an environmental difference telemetry can name: data shape (a tenant with a million row table), scale (connection pool exhaustion only at real concurrency), a config/secret that differs, or a dependency that behaves differently under load. Cornering it: facet the production symptom by every environmental attribute you have (tenant, region, host, version) until the differentiator falls out, then reproduce that specific condition rather than generic load.

3. The severed trace. A request genuinely crosses five services but the trace shows three, because context propagation broke at a boundary (often an async hop or a broker). You conclude the missing two are fast; they are actually invisible. Cornering it: treat a trace that "ends" suspiciously early as a propagation bug until proven otherwise, verify traceparent is forwarded across each boundary, and query the downstream service's Span data directly by time to see the work the trace failed to link. Fix the propagation before you trust any latency conclusion.

4. The clock skew phantom. A child span appears to start before its parent, or a span shows negative or absurd duration, or logs sequence impossibly. People chase a causality bug that does not exist. Cornering it: recognize the signature (impossible ordering, negative durations) as host clock disagreement, not application logic. Reason about durations within a single host where the clock is consistent, and treat cross host ordering near the skew margin as unreliable. Then go fix NTP.

5. The cardinality/cost cliff. Queries slow down, metrics look truncated, ingest spikes, because someone promoted a high cardinality attribute (user ID, request UUID) to a metric dimension and multiplied the time series count past the account's budget. It looks like a platform problem; it is a self inflicted data model problem. Cornering it: identify the offending dimension (which attribute suddenly has millions of unique values), then prune it with drop/attribute rules before ingest and move that identifier to events/logs where high cardinality is cheap. See concepts L10.

False trails.

Certain symptoms in this domain reliably point people at the wrong cause. Recognizing the pattern saves hours.
"The graph went flat, so it recovered." A flat line can equally mean the service died and stopped emitting, or that ingest is lagging. Absence of data is not health. Confirm recovery with a positive signal (successful requests appearing), not with the absence of a bad one.
"No error logs, so there's no error." Logs only contain what code chose to write. A silent failure, an unhandled path, or a crash before the log statement produces no error line. Absence of an error log is not evidence of correctness, corroborate with error rate and traces.
"Average latency is fine, so latency is fine." The mean is anesthesia over a bimodal reality. Always check a high percentile and facet; a healthy average routinely hides one endpoint or tenant in agony.
"The trace shows the downstream call was fast." Only if the trace was actually stitched across that boundary. A severed trace shows fast because it shows nothing. Verify propagation before trusting a "fast" downstream.
"The APM entity is red, so the bug is in that service." Golden signals are symptoms, not locations. A service can be red purely because a dependency is slow or a caller is hammering it. Red means "pain observed here," never "cause lives here", the trace decides ownership.
"Throughput dropped, so the service is broken." A throughput collapse usually means requests are not arriving, the fault is upstream (load balancer, DNS, a caller that stopped), and every minute spent inside the quiet service is wasted. Read a throughput drop as "look upstream."
"It started right when we deployed, so the deploy is the bug." Usually true, occasionally a trap: the deploy can coincide with an independent event (a dependency's own change, a traffic surge, a scheduled job), or merely expose a latent bug that a config or data change actually triggered. The marker is a very strong prior, not a proof, confirm the mechanism.

When to stop debugging.

Root cause is a means, not the goal. The goal is a healthy system and unharmed users, and there is a moment in most serious incidents where continuing to investigate costs more reliability than it buys. Staff level judgment is knowing that moment.

Mitigate first when the bleeding is ongoing and reversible. If users are being harmed right now and you have a plausible reversible lever, roll back the suspect deploy, flip the feature flag off, shed load, fail over, scale out, pull it before you fully understand the cause. A rollback that restores service in three minutes beats a root cause found in ninety while customers suffer for all ninety. The deploy marker lining up with the inflection is more than enough justification to roll back now and understand later; you do not need certainty to reverse a change, you only need a strong prior and reversibility.

But preserve the evidence while you stabilize, this is the staff move that juniors miss. Mitigation destroys the crime scene: roll back and the guilty version stops emitting, restart and the leaked memory is gone, fail over and the bad host goes quiet. Before you pull the lever, spend thirty seconds capturing what you will need to root cause afterward: note the exact incident time window, save (or screenshot) the key NRQL queries and the guilty trace, record the bad version/config, and copy a representative trace.id and its logs. Because everything lives in NRDB with your retention window, well captured telemetry lets you do the full post incident investigation later, calmly, without having kept the outage running to study it. Mitigate the user impact; keep the data.

Escalate rather than persist when you are past your depth or your time budget. If fifteen minutes of the triage sequence has not localized the fault and impact is significant, the correct move is not a sixteenth minute of the same, it is widening the incident: pull in the service owner, the on call for the suspect dependency, or a second set of eyes, while continuing to mitigate user impact in parallel. Ego debugging a live outage solo is a failure mode, not heroism.

Stop root causing entirely, for now, when the marginal telemetry has run out. If you have exhausted what the captured data can tell you, the attribute you need was never recorded, the interesting traces were sampled away, the window predates retention, then further staring will not conjure data that does not exist. Stabilize, ship the instrumentation you now know you were missing (the custom attribute, the propagation fix, the tail based sampling), and be ready to catch it fully the next time. Sometimes the honest deliverable of an incident is not the root cause but the observability change that guarantees you will find it on the recurrence.

See also.
Tools, the instrument panel these plays are run on
Concepts ladder, the underlying model of NRDB, MELT, tracing, and sampling
Debugging, general systematic debugging discipline, of which this is the observability specific application
Incident response, the broader incident command and comms frame around mitigate first
SRE and reliability engineering, error budgets, on call, and blameless post incident review


Part 16. Tools.

New Relic: Tools.
The staff engineer's instrument panel for New Relic, what each part of the platform is really for, how to reach for the right one under pressure, and what to wire up before the incident so you are not instrumenting blind at 3am.

New Relic is not a pile of features; it is a small set of instruments that all read from the same store (NRDB) and all speak the same query language (NRQL). Once you internalize that everything, every chart, every alert, every SLO, is a NRQL query over rows with attributes, the "tools" stop feeling like separate products and start feeling like different lenses onto one dataset. This page is about picking the right lens fast, using each one the way a staff engineer does rather than the way the tutorial shows, and knowing the question each lens simply cannot answer.

The toolbox at a glance.

Core tools, deeply.
The APM entity summary, your triage vital signs monitor.

What it is. Every instrumented service is an entity with a stable GUID, and its summary page shows the three golden signals, latency (response time percentiles), throughput (requests/min), and error rate, plus Apdex, the user satisfaction score derived from your response time target. It is the emergency room vitals monitor for a service.

How a staff engineer actually uses it. Not as a dashboard to admire, but as a branch point. The tutorial teaches you to read the numbers; the staff move is to read the shape and immediately decide which of three worlds you are in. Latency up but throughput and errors flat? A downstream dependency or resource is slow, go to tracing. Throughput cratered? Traffic is not arriving, the problem is upstream of this service (load balancer, DNS, a caller that stopped calling), and staring at this service will waste your time. Error rate up but latency flat? Fast failures, usually a bad deploy, a poisoned config, or a dependency returning 4xx/5xx quickly. You spend fifteen seconds here to decide which other tool to open, then leave.

One power move. Overlay deployment markers on the golden signal charts. The instant a latency or error line steps at the exact moment of a marker, you have collapsed a root cause investigation into "the last deploy did it", and you can go straight to the diff instead of the trace.

Its blind spot. It is an aggregate. It tells you the p95 got worse; it cannot tell you which requests are in that tail or why. It also lies by omission when the pain is uneven, a healthy looking average can hide one tenant, one endpoint, or one host that is on fire. The summary is where you start, never where you conclude.
Distributed tracing, the "where did the time go" instrument.

What it is. A trace is the tree of spans for a single request as it crosses every entity it touched, stitched together by a shared traceId and W3C traceparent propagation. The waterfall lays every span out chronologically so you can see, visually, where the wall clock time lives.

How a staff engineer actually uses it. You do not read the waterfall top to bottom. You scan for the widest bar that starts latest, that is the span holding the request open, and you ignore the narrow bars entirely, however numerous. The second staff habit is reading the gaps: unaccounted for time between a parent span ending its own work and its child span starting is often the real story (queueing, connection pool exhaustion, GC pause, a synchronous call you forgot was synchronous). Then you pivot: from the guilty span to the entity that owns it (whose problem is this?), and from the span to its correlated logs (what did that code say?).

One power move. Query the Span event type directly with NRQL when the UI's single trace view is too narrow. across a time window turns "this one trace was slow" into "this operation is slow across thousands of traces," which is the difference between an anecdote and a pattern, and the difference between fixing a symptom and fixing the cause.

Its blind spot. It only shows you the requests that were sampled and kept. With default head based sampling, the decision to keep a trace is made at the request's start, before anyone knows it would be slow or error, so the exact traces you most want are the ones most likely to have been dropped. Tracing shows you the requests it happened to keep, not necessarily the request that hurt. (This is precisely the gap Infinite Tracing and tail based sampling exist to close, see concepts L10.)
The NRQL query editor, the universal instrument.

What it is. NRQL reads rows out of NRDB. Every chart and every alert in the platform is secretly one of these queries. Which means the query editor is not one tool among many, it is the substrate the others are painted on.

How a staff engineer actually uses it. The moment a pre built page cannot answer the question, you drop to NRQL rather than clicking around hoping a different screen has the view. The staff instinct is to reach for FACET early and often: an aggregate hides the culprit, and faceting by host, endpoint, tenant, or errorMessage splits the aggregate until the outlier reveals itself. The second instinct is to know your event types cold, Transaction, Span, Log, Metric, SystemSample, because the single most common reason a query returns nothing is querying the wrong FROM. When in doubt, (or the data explorer's attribute list) tells you which attributes actually exist before you filter on one that does not.

One power move. Faceted TIMESERIES to find when and who at once: turns "errors are up" into "errors are up on these two hosts starting at 14:07," which frequently ends the investigation on the spot because 14:07 lines up with something you can name.

Its blind spot. NRQL can only answer questions about data you actually ingested. It cannot reconstruct an attribute you never captured, cannot look further back than your retention window, and, because the Metric type is pre aggregated, cannot recover the individual events behind a rolled up metric. A perfectly worded query over data that was never collected returns an empty, misleading result set, not an error.
Logs and logs in context, the last mile detail instrument.

What it is. Logs land in the Log event type in NRDB. When forwarded through an APM agent, each line is decorated with trace.id, span.id, entity.guid, and entity.name, the "logs in context" linkage that lets you jump from a span straight to the exact lines that code emitted during that span's execution.

How a staff engineer actually uses it. Logs are the last stop, not the first. The amateur mistake is to open logs and start grepping a firehose; the staff move is to arrive at logs already carrying a trace.id from a specific bad trace, so returns exactly the handful of lines that matter instead of ten million lines of noise. Logs answer "why," after tracing has answered "where." Staff engineers also invest in parsing rules ahead of time so that the status code, tenant, or queue name buried in a message string becomes a real filterable attribute, turning logs from prose you skim into data you query.

One power move. Pivot the other direction too: take a single alarming log line and use its trace.id to open the whole distributed trace it belongs to. One error line becomes the full cross service story of the request that produced it.

Its blind spot. Logs only contain what someone chose to log. They cannot tell you about the code path that failed silently, the branch that logged nothing, or the request that died before reaching your logging statement. Absence of an error log is not evidence of absence of an error, it is often evidence of a missing log line.
Dashboards, the standing state instrument.

What it is. A dashboard is a set of NRQL backed widgets, time series for evolution, billboards for a single thresholded value, tables for raw rows, ideally composed around one stakeholder question.

How a staff engineer actually uses it. As a shared model of "normal," not as a debugging tool. During an incident, dashboards are for orientation and communication (what is the blast radius, is it recovering), while the actual root causing happens in tracing and NRQL. The staff discipline is subtractive: every widget must answer a named sub question of the dashboard's headline question, and any widget nobody can explain gets deleted, because an unexplained widget quietly erodes trust in the whole board. Template variables are the force multiplier, one well built dashboard bound to an environment or service variable replaces twenty near duplicate boards.

One power move. Keep the dashboard as code (JSON via NerdGraph) in the same repo as the service. The dashboard then evolves with the service in code review, survives the person who built it leaving, and can be stamped out identically for every new service.

Its blind spot. A dashboard only shows the questions you thought to ask in advance. Novel failures, the ones that actually page you, rarely announce themselves on an existing widget. Dashboards are a map of known territory; incidents happen off the edge of the map.
Alerts, workflows, and Service Levels, the unattended watch instrument.

What it is. An alert condition is a NRQL query on a schedule; crossing its threshold opens an incident that flows through policies and workflows to destinations (Slack, PagerDuty, email). Service Levels express an SLI as a good events ÷ valid events NRQL ratio, against an SLO target and window, yielding a live error budget and burn rate alerts.

How a staff engineer actually uses it. The goal is alerts humans trust, and trust is destroyed by noise. So the staff moves are: prefer baseline/anomaly thresholds for seasonal signals over brittle static numbers; configure loss of signal deliberately (a service going dark should usually page, but a batch job that is idle by design should not); and FACET a single condition into per host/per tenant signals rather than maintaining dozens of conditions. Above raw thresholds, mature teams page on SLO burn rate, fast burn (budget gone in hours, wake someone) versus slow burn (a quiet sustained bleed, a ticket), so the page correlates with real user pain rather than metric jitter.

One power move. Drive alerting off error budget instead of instantaneous metrics. A p99 that briefly spikes at 3am but consumes a negligible slice of the monthly budget should not wake anyone; burn rate alerting encodes exactly that judgment so you stop paging on cosmetic blips.

Its blind spot. Alerts can only fire on conditions you predicted and instrumented. They are structurally blind to the unknown unknown, the failure mode nobody wrote a condition for. This is why alerting is necessary but never sufficient, and why the ad hoc NRQL escape hatch matters so much when the page finally comes for a reason no condition anticipated.
Browser (RUM), Infrastructure, and NerdGraph, the edges of the stack.

Browser / RUM + Session Replay answers the one question server side telemetry structurally cannot: what the real user's browser actually experienced, Core Web Vitals (LCP, INP, CLS), JS errors, Ajax timing, with Session Replay reconstructing the DOM so you can watch the bad experience. Reach for it when your backend looks clean but users complain; the pain is often in render, hydration, or a third party script the server never sees. Its blind spot: it sees the browser, not the cause inside your service, you still have to trace inward.

Infrastructure agent / Kubernetes answers whether the host, container, or pod beneath a healthy looking app is starved (CPU, memory, disk, noisy neighbor, throttled pod). Reach for it when the app's own metrics are unremarkable but something outside the process is squeezing it. Its blind spot: it sees resource pressure, not application logic, a memory graph tells you that you are leaking, never what is leaking.

NerdGraph + as code is the meta tool: the GraphQL API through which dashboards, alert conditions, drop rules, and entity metadata become reproducible, versioned, and fleet wide. The staff use is refusing to hand click the same dashboard or alert across forty services, you define it once, apply it programmatically, and keep it in git. Its blind spot: it is plumbing, not insight; it makes your observability reproducible but does nothing to tell you whether what you are reproducing is the right thing to measure.

Choosing under pressure.

Four situations cover most of what actually pages you. Reach in this order.
"A service is slow." APM summary first (confirm it is latency, not errors/throughput, and check for a deploy marker) becomes distributed tracing to find the guilty span becomes logs in context on that span for the why. Do not open logs first; you will drown before you know where to look.
"Errors are spiking." APM summary to confirm error rate and read the shape becomes NRQL on Transaction or Span faceted by errorMessage and host/endpoint to see whether it is one error everywhere or everything on one host becomes if it correlates with a deploy marker, go to the diff, not the trace. The facet is what turns "errors up" into a named cause.
"Users say it's slow but our charts look fine." Browser/RUM first, the discrepancy usually means the pain is in the browser (render, third party script, INP) or in a network hop your APM does not cover. Confirm the real user symptom, then trace inward from the browser interaction to the backend and, if needed, to infrastructure.
"We got paged but nothing looks obviously wrong." Trust the alert enough to check the specific signal it fired on (open the condition, read its NRQL, run that exact query for the incident window), then widen with facets. Half the time the aggregate dashboards look calm because the pain is isolated to the dimension the alert was watching and the dashboards are not.

The through line: aggregates orient you, but you almost always have to descend into a specific facet, span, or trace to find the cause. The tool that lets you descend arbitrarily is NRQL, which is why it sits under everything else.

Setup that pays rent.

The staff truth is that the incident is not the time to add instrumentation, by then the evidence you needed was never recorded. What you configure in calm weather is what you get to debug with in a storm.
Deployment markers, wired into CI/CD. The single highest leverage thing to set up before you need it. When every deploy stamps a marker on your entities, half of all incidents become a five second "the line stepped at the marker" instead of an hour of investigation. If you configure one thing, configure this.
Trace context propagation across every service boundary, including queues and async hops. A trace that breaks at the first message broker or the first service that forgot to forward traceparent is a trace that cannot answer "where did the time go" for exactly the distributed requests you most need it for. Verify propagation end to end while things are calm.
Logs in context and parsing rules, before the outage. Enabling agent log decoration (so logs carry trace.id) and writing parsing rules to promote the status code / tenant / queue name out of message strings is tedious calm weather work that pays off as the difference between and grepping a firehose at 3am.
The custom attributes that carry your domain. Agents give you host, endpoint, and status code for free. They cannot know your tenantId, plan, featureFlag, or region, and those are exactly the facets that turn "errors are up" into "errors are up for enterprise tenants in eu west since the flag flip." Decide and add these before the incident, because you cannot retroactively query an attribute you never captured.
SLOs defined from real SLIs, with burn rate alerts, ahead of the pressure. Defining "what does healthy mean" as a NRQL ratio during calm reflection is honest; defining it mid incident to justify or dismiss a page is not. Set the target and window when nobody is watching, and let burn rate, not raw metric jitter, decide what wakes a human.
Drop rules and a cardinality budget you actually chose. Before a high cardinality attribute (a user ID or request UUID as a metric dimension) quietly explodes your ingest bill and slows your queries, decide what you keep, sample, and drop. Cost governance configured up front is an engineering decision; configured after the bill arrives, it is damage control. See concepts L10.
Dashboards and alerts as code. Building your standing observability in NerdGraph/JSON from the start means it is versioned, reviewable, and reproducible across the fleet, so a new service is observable the day it ships, not weeks later when someone remembers to hand build its board.

See also.
Debugging at staff level, the playbook that uses these instruments to corner real failures
Concepts ladder, the route up, from "I installed an agent" to observability architecture
Dictionary, every term used here, defined
OpenTelemetry, the vendor neutral instrumentation path that feeds the same NRDB
SLOs and alerting, the discipline behind Service Levels and burn rate paging
SRE and reliability engineering, where observability meets error budgets and on call


Part 17. Dictionary.

New Relic Observability Platform, Dictionary.

Exhaustive, alphabetically sorted glossary of New Relic terms of art. Each entry is a plain language definition of 1, 3 sentences with a brief example where it clarifies the concept. Precise numeric limits and pricing figures are not hardcoded here, check docs.newrelic.com for current values, as they change with product releases.

A.

Agent (APM agent)
A language specific library you install inside your application process that automatically collects telemetry (metrics, traces, logs) and ships it to New Relic. Agents exist for Java.NET, Node.js, Python, Ruby, PHP, Go, and others. The agent wraps framework internals so that web transactions, database calls, and external HTTP requests are instrumented without manual code changes.

Alert condition
The rule that defines when New Relic should open an incident. A condition specifies a NRQL query, an evaluation window, and one or more thresholds (static or baseline); when the query result crosses the threshold for long enough, an incident is created. Conditions live inside alert policies and can target any NRDB data type.

Alert policy
A named container that groups one or more alert conditions and controls how incidents within it are aggregated into issues. The policy's issue creation preference (one issue per policy, per condition, or per entity) determines how noisy or consolidated your notification stream is.

Anomaly detection
A threshold mode in which New Relic trains a seasonal model on historical data for a signal and raises an incident when live values deviate significantly from the predicted band. The model adapts over time and supports automatic or custom seasonality settings, reducing false positives caused by predictable traffic patterns (e.g., nightly traffic dips).

Apdex (Application Performance Index)
An open industry standard that converts raw response time samples into a satisfaction score between 0 (worst) and 1 (best). You set a target response time T; requests faster than T count as Satisfied, requests between T and 4T count as Tolerating, and anything slower counts as Frustrated. The formula is. New Relic displays Apdex on the APM summary page by default.

APM (Application Performance Monitoring)
The New Relic product area that monitors the internals of running application services, transactions, errors, database calls, external calls, and JVM/CLR metrics, via a language level agent. APM surfaces the golden signals for each service and links to distributed traces, logs, and infrastructure data from a unified service entity.

Attribute
A key value pair attached to any piece of telemetry (event, span, log, or metric data point) that provides dimensional context. Examples. Attributes are queryable in NRQL and drive FACET clauses.

Auto instrumentation
The ability of a New Relic agent or an OpenTelemetry SDK to instrument framework and library calls automatically at startup, without requiring manual startSpan/endSpan calls in application code. Java and.NET agents achieve this via bytecode manipulation; Node.js and Python agents patch module exports at require/import time.

B.

Baseline alert
An alert condition that uses an anomaly detection model as its threshold rather than a fixed number. Instead of "alert when error rate 5 %", a baseline alert says "alert when error rate is more than N standard deviations above the predicted value." This adapts automatically to seasonal and growth trends.

Billboard widget
A dashboard widget that displays a single aggregated NRQL value (e.g., current error rate) in large text, optionally with traffic light coloring based on warning and critical thresholds. Useful for at a glance status boards.

Burn rate
In service level management, the speed at which an error budget is being consumed relative to the rate that would exactly exhaust it by the end of the SLO window. A burn rate of 1.0 means you are consuming the budget at exactly the sustainable pace; a burn rate of 10 means you will exhaust it in 1/10th of the remaining window and should page someone.

C.

Cardinality
The number of unique attribute value combinations observed for a given dimensional metric within a measurement period (typically one day). High cardinality, for example, a metric tagged with a unique request id, can strain query performance and hit per account cardinality limits. New Relic enforces cardinality caps per metric name and per account; you can inspect cardinality with.

CLS (Cumulative Layout Shift)
One of Google's Core Web Vitals. Measures the total unexpected visual shift of page elements during the lifespan of a page load. A low CLS (ideally 0.1) indicates a visually stable experience; high CLS is often caused by images or ads without reserved dimensions.

Cloud integrations
Polling based or push based connectors that pull inventory and metric data from cloud provider APIs (AWS CloudWatch, Azure Monitor, GCP Cloud Monitoring) into NRDB without requiring an agent on each cloud resource. Examples: AWS Lambda integration, Azure App Service integration, GCP Kubernetes Engine integration. Data arrives as infrastructure entities in the entity explorer.

Consumption based pricing
New Relic's primary billing model, which charges for two dimensions: data ingested (GB/month) and user seats by type (Full Platform, Core, or Basic). There are no per host or per APM agent fees. A free tier includes a monthly GB allowance and one free Full Platform user; check current pricing at newrelic.com/pricing.

Core Web Vitals (CWV)
Three Google defined browser performance metrics that New Relic's Browser agent collects via the Real User Monitoring pipeline: LCP (largest contentful paint), INP (interaction to next paint, which replaced FID), and CLS (cumulative layout shift). New Relic surfaces CWV on the Browser summary page and links them to session replays for visual diagnosis.

D.

Dashboard
A collection of widgets (charts, billboards, tables, markdowns) that visualize NRQL query results, arranged in a grid layout. Dashboards can be private, account scoped, or shared via public links. Template variables allow a single dashboard to filter across services, environments, or time ranges dynamically.

Dashboard widget
A single chart panel within a dashboard. Widget types include line, area, bar, pie, table, billboard, heatmap, histogram, and JSON. Each widget is backed by one or more NRQL queries.

Data explorer
The New Relic UI surface (under "Query your data" or the metrics/events explorer) that lets you browse event types, metric names, and their available attributes without writing NRQL from scratch. You select an event type, a function, and optional facets from dropdowns, and the explorer generates and runs the query.

Data ingest (GB)
The primary billing unit in New Relic's consumption model: the compressed, normalized volume of telemetry written to NRDB per calendar month. Ingest includes all MELT data types. You can inspect current ingest by account and source in the Data Management Hub.

Data Management Hub
The New Relic UI section (under Administration) where you can view ingestion volume by data source, set ingest budgets, configure drop rules (or Pipeline Control rules), and manage data partitions. It is the primary cost control interface.

Data Plus
An optional higher tier data storage add on (priced per GB above the standard rate) that unlocks extended retention for most data types, higher query concurrency and longer query timeouts, FedRAMP and HIPAA compliance eligibility, log obfuscation, and streaming/historical data export capabilities. Check docs.newrelic.com for current GB pricing and exact retention periods.

Data retention
How long telemetry is stored in NRDB before being purged. Retention periods differ by data type and plan tier: standard plans offer shorter retention for metrics and events, while Data Plus extends retention significantly. Extended retention is also purchasable as an add on for specific data types.

Dimensional metric
A metric data point stored in the Metric event type with arbitrary key value attribute pairs (dimensions) that allow slicing and dicing at query time. Contrast with APM "metric timeslice" data, which is pre aggregated and less flexible. Dimensional metrics come from the Metric API, OTel, cloud integrations, and the infrastructure agent.

Distributed tracing
The practice of tracking a request's path across multiple services by propagating a shared trace context (trace ID + span ID) through every hop. New Relic's distributed tracing UI stitches spans from all participating services into a single waterfall view so you can see where latency accumulates and where errors originate across service boundaries.

Drop rules
Configuration that tells New Relic's ingest pipeline to discard matching data before it is written to NRDB, reducing cost and noise. You can drop entire events/logs, drop specific attributes from matching records, or (with Pipeline Control, the newer replacement) apply gateway level filtering before data leaves your network. As of mid 2025, NRQL drop rules in the Logs UI are being replaced by Pipeline Control rules and are expected to reach end of life in mid 2026, confirm the current migration timeline in the docs.

E.

Entity
Any monitored thing New Relic knows about, a service, host, container, browser app, mobile app, Lambda function, dashboard, workload, etc. Entities have a globally unique GUID, carry tags, report golden signals, and participate in the entity relationship graph. The entity model is the conceptual backbone of the New Relic platform.

Entity explorer
The New Relic UI page (also called the "Explorer" or accessed via the left nav "All entities") that lists every entity visible to your account, filterable by type, tag, health status, and alert state. It is the starting point for navigating from a platform wide view down to a single service or host.

Entity relationship
A directed edge in New Relic's entity graph, describing how two entities are connected (e.g., a service calls another service, a pod runs on a node, an app is deployed on a host). Relationships power service maps and workload dependency views, and are now directly queryable via NRQL against NRDB.

Error budget
The fraction of requests (or time) within an SLO window that is permitted to fail while still meeting the SLO. If your SLO is 99.9% availability over 30 days, your error budget is 0.1% of total requests (or 43 minutes of downtime). When the budget is exhausted, reliability work takes precedence over new feature development.

Error rate
The percentage (or raw count) of requests or transactions that result in an error within a given time window. In APM, New Relic tracks HTTP 4xx/5xx status codes and unhandled exceptions as errors. Alert conditions on error rate are one of the most common reliability signals.

Event
A discrete, timestamped, schema less record written to NRDB. Events have a required eventType field and any number of attribute key value pairs. APM transactions, page views, alert incidents, and custom business events are all stored as events. Events are the most flexible MELT data type and the most common target of NRQL queries.

Event type
The name of the table like collection within NRDB where a set of events is stored, analogous to a SQL table name. Examples: Transaction, PageView, SystemSample, Log, NrAiIncident. You reference event types in NRQL with.

F.

FACET
A NRQL clause that groups query results by one or more attribute values, equivalent to SQL's. Example: returns a row per application. FACET can accept multiple attributes  and is the primary way to break metrics down by dimension in dashboards.

Full Platform user
A New Relic user seat type with access to all platform capabilities including APM, dashboards, alerts, and query tools. Contrasted with Core users (limited to certain observability features) and Basic users (free, read only access to dashboards). Billing for Full Platform users is per seat per month; check current pricing at newrelic.com/pricing.

G.

Golden signals
The four metrics Google's SRE book identifies as sufficient to monitor any service: latency (how long requests take), traffic (how much demand the system is handling), errors (the rate of failing requests), and saturation (how "full" the service is). New Relic's APM summary page surfaces these four signals by default for every instrumented service.

H.

Head based sampling
A distributed tracing sampling strategy in which the decision to record a trace is made at the very start of a request (the "head"), before any downstream spans are collected. The decision propagates with the trace context so all services either record or drop their spans consistently. Head based sampling is simple and low overhead but cannot bias toward interesting traces (errors, slow outliers) because the outcome is unknown at decision time.

I.

INP (Interaction to Next Paint)
One of Google's Core Web Vitals (replaced FID in 2024). Measures the latency from a user's interaction (click, tap, keyboard input) to the next visual frame the browser paints in response. A low INP (ideally 200 ms) indicates a responsive UI.

Infinite Tracing
New Relic's tail based sampling solution for distributed tracing. You send 100% of spans to a New Relic hosted trace observer endpoint (AWS based); the observer buffers and analyzes complete traces, then retains the most relevant ones (errors, outliers, a representative sample of normal traces) and discards the rest. Infinite Tracing removes the need to pre configure sampling rates and is especially useful for high volume, microservices heavy environments.

Infrastructure agent
A lightweight daemon installed on hosts (Linux, Windows, macOS) that collects CPU, memory, disk, network, and process metrics; discovers running services; and forwards logs. It is the foundation of New Relic's infrastructure monitoring and reports data as SystemSample, ProcessSample, NetworkSample, and related event types.

K.

Kubernetes monitoring
New Relic's set of integrations for Kubernetes clusters, deployed via the Helm chart. Components include the DaemonSet (per node metrics), (kube state metrics scraping), (control plane metrics), the Prometheus agent, and a Logs plugin. The integration creates entities for clusters, namespaces, nodes, pods, containers, and deployments, all navigable in the entity explorer.

L.

Latency
The time elapsed between a request being received and the response being sent, typically measured in milliseconds. In New Relic APM, latency is surfaced as percentiles (p50, p95, p99) on the transaction overview page. High tail latency (p99) often indicates intermittent resource contention or slow database queries.

LCP (Largest Contentful Paint)
One of Google's Core Web Vitals. Measures the time from page navigation start until the largest visible content element (image or text block) is rendered. A good LCP is under 2.5 seconds. New Relic's Browser agent reports LCP per page view and aggregates it in the Core Web Vitals dashboard.

Log forwarding
The process of routing log streams from agents, sidecar containers, or third party forwarders (Fluentd, Fluent Bit, Logstash, the infrastructure agent's log forwarder, AWS FireLens, etc.) to New Relic's Log API for ingest and storage in NRDB. New Relic supports many forwarder plugins and integrations out of the box.

Logs in context
A feature that automatically decorates application logs with trace metadata (trace ID, span ID, entity GUID) emitted by the APM agent, then correlates those logs with the corresponding APM transaction and distributed trace in the UI. When you click into a slow transaction trace, related log lines appear inline without a separate log search.

Loss of signal
An alert condition setting that fires an incident (or closes existing incidents) when no data has arrived for a signal within a configurable time window. Useful for detecting when an agent stops reporting, a service goes completely dark, or a critical cron job fails to emit its heartbeat metric.

M.

MELT
The four primary telemetry data types in modern observability, and in New Relic specifically: Metrics, Events, Logs, and Traces. Each has a distinct shape and query path in NRDB, but all four are queryable via NRQL and can be correlated through shared entity GUIDs and trace/span IDs.

N.

NerdGraph
New Relic's GraphQL API for programmatic access to platform data and configuration, creating alert conditions, configuring Infinite Tracing, managing workloads, running NRQL queries, and more. NerdGraph is the primary API surface for automation and is accessible at.

NRDB (New Relic Database)
The proprietary, horizontally scalable time series and event store that powers the entire New Relic platform. NRDB ingests hundreds of billions of data points per day across all customer accounts, stores all MELT telemetry, and serves sub second query results via NRQL. It is purpose built for high cardinality, high throughput observability workloads.

NRQL (New Relic Query Language)
New Relic's SQL like query language for interrogating NRDB. Pronounced "nerkel." Core syntax. NRQL is the engine behind every chart, alert condition, and dashboard widget in the platform.

O.

Observability
The property of a system that allows its internal state to be inferred from its external outputs (telemetry). A system is "observable" when engineers can ask arbitrary new questions about its behavior without deploying new instrumentation. New Relic's platform is designed to make complex distributed systems observable through unified MELT data, rich querying, and cross signal correlation.

OpenTelemetry (OTel)
A vendor neutral CNCF open standard providing APIs, SDKs, and tooling for generating and collecting telemetry (traces, metrics, logs). New Relic is a major OTel contributor and accepts OTel data via the OTLP protocol at its native ingest endpoint. OTel data from any language or framework is normalized into the New Relic entity model and surfaces in APM, distributed tracing, and dashboards.

OTLP (OpenTelemetry Protocol)
The wire protocol defined by the OpenTelemetry project for transmitting telemetry between SDK, collector, and backend. OTLP supports gRPC and HTTP/protobuf transports. New Relic's OTLP endpoint  accepts traces, metrics, and logs over OTLP/HTTP (recommended) or OTLP/gRPC, authenticated via a New Relic license key in the header.

P.

Parsing rules
Configuration that tells New Relic's log ingest pipeline how to extract structured attributes from unstructured log message strings. Rules can use Grok patterns (built in or custom) or JSON parsing. For example, a Grok rule can parse into attributes, so they become NRQL queryable dimensions.

Percentile
A NRQL aggregate function  that returns the value below which N% of samples fall. Percentiles (especially p95 and p99) are the standard way to measure tail latency without the distortion caused by averaging across wildly different response times.

Pipeline Control
New Relic's newer data management layer (introduced to replace NRQL drop rules in the Logs UI) that allows data filtering, transformation, and routing at both a cloud gateway level and within New Relic's ingest pipeline. Pipeline gateway rules execute before data leaves your network; pipeline cloud rules execute during ingest. See the Data Management Hub for configuration.

R.

Real User Monitoring (RUM)
The practice of instrumenting actual end user browsers or mobile apps to collect performance data from real sessions, as opposed to synthetic probes. New Relic's Browser agent (a JavaScript snippet) and Mobile agent implement RUM, reporting page load times, Core Web Vitals, JavaScript errors, AJAX call timing, and session replay data.

S.

Service level (SLI / SLO)
A Service Level Indicator (SLI) is the specific metric you use to measure reliability (e.g., "the ratio of successful requests to total requests"). A Service Level Objective (SLO) is the target value for that indicator over a rolling time window (e.g., "99.9% of requests succeed over a 28 day window"). New Relic's Service Level Management UI lets you define SLIs on any NRDB event, attach them to entities, track error budget burn rate, and alert when burn rate is too high.

Session replay
A Browser monitoring feature that captures a pixel accurate, privacy masked re rendering of a user's browser session, including DOM mutations, mouse movements, clicks, and scroll events. Engineers can watch session replays linked directly from Core Web Vitals or JavaScript error records to understand exactly what a real user experienced.

SINCE / UNTIL
NRQL time range clauses that define the start and end of the query window. means "from 1 hour ago to now." queries a fixed calendar range. Time math operators (ago, ) and absolute timestamps are both supported.

Span
A single named, timed operation within a distributed trace, for example, one HTTP call, one database query, or one function execution. Spans carry a trace ID (shared across all spans in a request), a span ID (unique to this operation), a parent span ID (linking to the caller), a start time, duration, status, and attributes. Spans are stored in NRDB and queried via the Span event type.

Static threshold
An alert condition threshold expressed as a fixed numeric value (e.g., "alert when error rate exceeds 5% for at least 5 minutes"). Contrasted with baseline/anomaly thresholds, which are dynamic. Static thresholds are simple and predictable but require manual tuning as system behavior changes.

T.

Tail based sampling
A distributed tracing sampling strategy where the decision to keep or discard a trace is deferred until the complete trace (all spans) has been collected, enabling intelligent selection of interesting traces, errors, slow outliers, traces from specific users, rather than random sampling. New Relic implements tail based sampling via Infinite Tracing and its trace observer. The OTel Collector's tail sampling processor can also be used before data reaches New Relic.

Telemetry
The automated collection and transmission of observability data, metrics, events, logs, and traces, from running systems to a central platform. In New Relic, telemetry is emitted by agents, OTel SDKs, cloud integrations, and custom API calls, then stored in NRDB.

Template variable
A dashboard level filter that lets users select a value (e.g., a specific environment, service name, or region) from a dropdown, which then substitutes into the NRQL queries of all linked widgets on the dashboard. Template variables avoid the need to create separate dashboards per environment.

Throughput
The volume of work a service is processing per unit time, typically measured in requests per minute (rpm) or transactions per minute (tpm). Throughput is one of the four golden signals and is displayed prominently on the APM summary page. A sudden drop in throughput (with no corresponding traffic reduction) often signals a failure.

TIMESERIES
A NRQL clause that splits query results into equal time buckets and returns a data series suitable for a line chart. Example: returns 60 data points, one per minute. You can specify bucket size explicitly or let New Relic auto select based on the query window.

Trace
The complete record of a single request's journey through a distributed system, composed of one or more spans linked by a shared trace ID. A trace has a root span (the entry point) and a tree of child spans. In New Relic, traces are stored as individual Span records in NRDB and visualized as a waterfall or flame graph in the Distributed Tracing UI.

Trace context propagation (W3C TraceContext)
The mechanism by which trace metadata (trace ID, parent span ID, sampling flags) is passed from one service to the next, typically via HTTP headers (traceparent, tracestate) defined in the W3C TraceContext specification. New Relic agents and OTel SDKs both support W3C TraceContext as the default propagation format, enabling cross vendor trace correlation.

Trace observer
The AWS hosted, always on OTLP endpoint that powers Infinite Tracing. Each New Relic account that enables Infinite Tracing provisions a trace observer in a chosen AWS region. Agents or OTel Collectors send 100% of spans to the trace observer, which performs tail based sampling and forwards retained spans to NRDB for storage and UI rendering.

Trace waterfall
The visual representation of a distributed trace as a hierarchical list of spans, each drawn as a horizontal bar proportional to its duration. The waterfall makes it easy to see which service or operation accounts for the most elapsed time in a request, and to spot gaps indicating uninstrumented hops.

Transaction
In New Relic APM, a single unit of work initiated by an inbound HTTP request, background job, or message consumer, tracked from entry to response. APM agents automatically create a Transaction event for each, recording duration, error status, database time, external call time, and custom attributes. Transactions are the primary unit of APM analysis.

Transaction trace
A detailed recording of a single slow or error prone transaction, capturing the call stack, SQL queries (with query plans in some agents), external calls, and timing for every segment. APM agents capture transaction traces for the slowest requests above a configurable threshold and for all requests that throw unhandled exceptions.

U.

uniqueCount
A NRQL aggregate function that returns an approximate count of distinct values for an attribute using HyperLogLog, which is memory efficient for high cardinality attributes. Example: counts unique visitors. The result is an estimate, not exact, for very large datasets.

W.

W3C TraceContext
See Trace context propagation (W3C TraceContext).

Workflow (notification destination)
The New Relic mechanism for routing issues (groups of related alert incidents) to external notification channels. A workflow defines: which issues to act on (filter criteria), what additional data to enrich the notification with, and where to send it (Slack, PagerDuty, ServiceNow, Jira, email, webhook, etc.). Destinations are configured separately and reused across workflows. Workflows replaced the older "notification channels" model.

Workload
A user defined group of entities that represent a business service, team boundary, or deployment unit, for example, all services, hosts, and databases that make up a checkout flow. Workloads aggregate the health and alert status of member entities into a single view, and SLOs can be attached to workloads for cross entity reliability tracking.

Last updated: June 2026. Always verify pricing, retention limits, and feature availability at docs.newrelic.com, New Relic updates these frequently.
