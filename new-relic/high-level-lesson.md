# New Relic — Observability Platform: The Full Ladder

New Relic is a cloud-based observability platform. Three moving parts, always: **collection** (language/APM agents, the infrastructure agent, browser/mobile SDKs, OpenTelemetry/OTLP, or cloud integrations pull telemetry out of your systems), **NRDB** (New Relic Database — a proprietary, columnar, time-series store that holds everything, called MELT: Metrics, Events, Logs, Traces), and the **UI/query layer** (NRQL — New Relic Query Language — powers every chart, dashboard, and alert you will ever see). After level 10 you will be able to instrument a real system, read and write NRQL fluently, follow a request across services via distributed tracing, correlate logs to traces, build dashboards that answer real questions, stitch frontend/backend/infrastructure into one story, define SLOs with burn-rate alerting, and design a cost-governed observability architecture at scale. The ten levels build cumulatively: each rests on the data model and query fluency built in the levels before it.

**How to use this lesson:** Read it top to bottom once for the whole arc, then treat each Level section as a reference you return to when you're actually doing that thing. This file is self-contained — nothing here requires any other document — designed to be read aloud and discussed conversationally. Ask questions as you go; each level ends with the hands-on "Prove it" artifact that would demonstrate real mastery of that rung.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | What observability is and where New Relic fits |
| 2 | Beginner | Your first APM agent and the entity model |
| 3 | Novice | The data model: MELT, attributes, NRDB |
| 4 | Novice | NRQL: querying the whole platform |
| 5 | Intermediate | Distributed tracing across services |
| 6 | Intermediate | Log management and logs-in-context |
| 7 | Advanced | Dashboards that answer real questions |
| 8 | Advanced | Frontend (RUM) and infrastructure monitoring |
| 9 | Expert | Alerts, service levels, and error budgets |
| 10 | Master | Sampling, cardinality, cost, and observability architecture |

---

## Level 1 — What Observability Is and Where New Relic Fits

**Capability:** Explain monitoring vs. observability, describe the platform shape, and know the pricing model at a high level.

**Cluster:** monitoring vs. observability; platform shape (collection → NRDB → UI); accounts and the consumption-pricing model; what an agent does; dashboard vs. alert.

**Teaching**

Old-school **monitoring** answers known-unknowns: you pick metrics you decided in advance were worth watching, set a threshold, and get paged when it's crossed. It works when you can enumerate your failure modes in advance. **Observability** is different in kind, not degree: it is the property that lets you answer *arbitrary* questions about a system's internal state purely from its external outputs — including questions nobody predicted. "Why did checkout latency spike for iOS 18.2 users in Frankfurt between 14:03 and 14:11" is an observability question; nobody wrote an alert for that specific scenario, but the system answers it anyway if it was instrumented richly enough.

New Relic's architecture has exactly three parts, and everything else in the platform (APM, tracing, logs, browser monitoring, infrastructure monitoring) is just a different *view* onto this same pipeline:

1. **Collection** — language/APM agents (Java, .NET, Node.js, Python, Ruby, Go, PHP) that wrap your framework and DB/HTTP calls automatically; the infrastructure agent (a host daemon for CPU/memory/disk/network); browser and mobile SDKs; cloud integrations (AWS/Azure/GCP polling or streaming); or OpenTelemetry/OTLP as the vendor-neutral path. All of these do the same job: capture raw signal, ship it over the network.
2. **NRDB** — New Relic's proprietary, append-only, columnar time-series/event store. It stores every MELT type in one place using the same underlying shape: a timestamp plus a set of key-value **attributes**. Because everything is structurally the same kind of row, you can correlate across signal types in a single query — e.g., latency (a metric) joined conceptually to an error log containing a specific exception.
3. **UI/API layer** — where you write NRQL, build dashboards, and define alerts. Every chart in the UI has a "View query" option showing the raw NRQL that generated it — the UI is a wrapper around the query layer, not a separate system.

NRDB is account-scoped: every record belongs to an account ID, and larger orgs group multiple accounts (prod, staging, per-team) under a parent account for cross-account visibility. This matters early because if you put prod and staging data in the same account, staging noise pollutes prod dashboards and alerts unless you filter on environment in every query.

**Billing** is consumption-based along two axes: **data ingest** (GB/month, with a free tier and a per-GB rate above it — "Data Plus" is a pricier tier with longer retention and higher query limits) and **user seats** (Full Platform users get everything; Core users get a defined subset cheaper; Basic users are free/read-only). Total cost is roughly `(GB above free tier × rate) + (Full users × rate) + (Core users × rate)`. This means you have exactly two cost levers: how much you send, and how many people need full access — which is why sampling, cardinality, and drop rules (Level 10) are cost engineering, not just tidiness.

A **dashboard** is a standing collection of charts that answers a question at a glance. An **alert** actively watches a signal and notifies you when a threshold is crossed. You cannot usefully alert on what you haven't instrumented — instrumentation always comes first.

Practically: don't instrument everything at once (each agent ships data, data costs money — start with your highest-value, most customer-facing services); don't treat the out-of-the-box summary page as the finish line (it's a starting point — real observability begins the moment you hit a question it can't answer); an alert firing is not the same thing as having observability — the real payoff is the ability to drill: chart → trace → span → log, an investigation flow the later levels build explicitly.

**Prove it:** Write a one-page plain-English map of New Relic — name the three moving parts (collection → NRDB → UI), explain in your own words why observability differs from old-school metric dashboards, and list which of your systems you'd instrument first and why.

---

## Level 2 — Your First APM Agent and the Entity Model

**Capability:** Install a language APM agent (or wire OTLP), see it auto-instrument a service, and read the resulting summary page fluently.

**Cluster:** installing an agent; auto-instrumentation of frameworks/DB/HTTP; the entity concept and entity explorer; golden signals + Apdex; transactions and transaction traces; OTLP as the vendor-neutral alternative.

**Teaching**

A New Relic **APM agent** is a library added to your app that hooks into your web framework, DB drivers, and HTTP clients at process startup (it must load *first* — before any other module — so it can wrap them). Every incoming request becomes a **transaction**, timed end to end; every nested operation inside it (a DB query, an outbound HTTP call) becomes a timed **segment**. None of this happens on the hot path in a blocking way — the agent flushes batches asynchronously to New Relic's ingest endpoints.

Once telemetry starts flowing, a background process called **entity synthesis** looks at attributes like `appName` (proprietary agent) or `service.name` (OTLP) and mints a **service entity**: a named, monitored thing with a stable, globally unique **GUID**. Entities — services, hosts, browser apps, Lambda functions, Kubernetes pods, dashboards, workloads — are the conceptual backbone of the whole platform; the **entity explorer** ("All Entities") is where you browse them. Entities are synthesized from *live* telemetry, not permanent database rows — they expire after a period of silence (historically around 8 hours; check current docs), because they're meant to represent living services, not ghosts.

Every service entity's summary page shows the **golden signals** (a Google SRE concept: latency, throughput, error rate — sometimes with saturation as a fourth, usually visible via infrastructure monitoring) plus **Apdex**, a 0–1 user-satisfaction score. Apdex formula: `(Satisfied + 0.5 × Tolerating) / Total`, where a request is Satisfied if its response time is ≤ a threshold **T** (default 500 ms), Tolerating if between T and 4T, and Frustrated if slower than 4T or an error. Apdex of 1.0 = everyone happy; near 0 = incident. T is a guess out of the box — tune it after a week of real traffic to roughly your p50, since a wrong T (e.g. 500ms on a legitimately-slow batch job) makes Apdex meaningless.

**Transaction** vs. **transaction trace**: every request is a transaction (it contributes to the aggregate charts — average latency, throughput, error rate). Only some transactions become a **transaction trace** — a detailed waterfall recording of one specific slow or error-prone request's full segment stack, captured because it crossed a slowness threshold. The Transactions tab sorts by "% of total wall-clock time," which is how you find the one endpoint quietly eating 60% of your latency budget while only handling 8% of traffic.

**OpenTelemetry/OTLP** is the fully equivalent alternative ingestion path: instrument with an OTel SDK, point its OTLP exporter at New Relic's endpoint (`otlp.nr-data.net`, or the EU-region variant if your account lives there), and the same entity/golden-signals/trace experience is synthesized — no proprietary agent required. New Relic treats "New Relic agent" and "OTel exporting to New Relic" as interchangeable ingestion paths.

Common failure modes: requiring the agent after other modules (partial instrumentation); wrong/missing license key (silent failure — check the agent log); checking the UI before any traffic has hit the service (no transaction yet = no entity); giving staging and prod services the same `app_name` (their data merges into one entity).

**Prove it:** Instrument one real service (agent or OTLP), get it appearing as an entity, and produce an annotated tour explaining its golden signals, Apdex score, and slowest transaction in plain language a non-engineer could follow.

---

## Level 3 — The Data Model: MELT, Attributes, and NRDB

**Capability:** Name and distinguish all four MELT types, know which event type each data source writes to, and explain why "everything reduces to rows with attributes."

**Cluster:** Metrics, Events, Logs, Traces and how each is stored; event types/data partitions vs. the dimensional Metric type; spans as trace records; default vs. custom attributes.

**Teaching**

Every record in NRDB — regardless of type — is a timestamped set of key-value **attributes**. There is no schema enforced at write time; attribute names and types are inferred from what's actually sent ("schema-on-write"). The four MELT shapes differ in semantics, not in this underlying idea:

**Events** are discrete, timestamped records of something that *happened* — one per occurrence — landing in a named **event type** (New Relic's equivalent of a SQL table): `Transaction` (one web/background request), `TransactionError` (one unhandled exception), `SystemSample`/`ProcessSample`/`NetworkSample`/`StorageSample` (infrastructure agent samples), `PageView`/`BrowserInteraction` (browser agent), `NrAuditEvent`, and any custom event type your app sends via the Event API. Query with `FROM <EventType>`.

**Metrics** are pre-aggregated numeric measurements — you lose individual data points but gain cheap long-term storage. Three sub-types: **gauge** (point-in-time snapshot, e.g. CPU%), **count** (delta per interval, e.g. requests/min), **summary** (pre-computed count+sum+min+max distribution). Crucially, all dimensional metrics — regardless of name — live under one special event type, `Metric`, distinguished by a metric-name argument rather than by a distinct table: `FROM Metric SELECT average(http.server.duration)`. This is the single most common newcomer confusion — you don't write `FROM http.server.duration`, and you can't mix `FROM Metric` with any other event type in one query. Legacy APM agents also wrote "metric timeslice" data (`apm.service.transaction.duration`, `newrelic.timeslice.value`) — queryable but less flexible than modern dimensional metrics, which support full FACET/WHERE semantics via arbitrary attribute dimensions.

**Logs** land in the `Log` event type with a `message` attribute plus whatever structured fields were parsed or attached: `level`, `hostname`, `service.name`, and — when logs-in-context is wired up — `trace.id` and `span.id`.

**Traces** are not one record — a trace is a *tree* of **spans**, each stored as a `Span` event with `trace.id` (shared across the whole tree), its own `id`, a `parent.id` (absent on the root), `name`, `duration.ms`, `entity.name`/`entity.guid`, and an `error` boolean.

Agents populate dozens of **default attributes** automatically (`appName`, `host`, `duration`, `httpResponseCode`); you add **custom attributes** via agent APIs (`add_custom_attribute`) to carry domain context — subject to per-event and account limits.

**Cardinality** — the number of distinct values an attribute can take — is only an expense problem for *metrics*, not events. A metric tagged with `userId` creates one time series per user, exploding cost and hitting per-account cardinality budgets; the same attribute on an *event* is fine, because events are point-in-time rows, not ongoing series. This single distinction is one of the most practically important things to internalize, and it's the seed of the architecture decisions in Level 10.

The **`entityGuid`** attribute is the universal join key: many event types (Transactions, SystemSamples, Spans, logs-in-context-enabled logs) all carry it, and it's how the platform stitches "here's the host CPU underneath this service's throughput chart" without a real database join.

**Prove it:** Produce a reference table mapping each of your instrumented data sources to its MELT type and the NRDB event/metric name it writes to, plus the five attributes you'll most often filter on — verified by finding each in the data explorer.

---

## Level 4 — NRQL: Querying the Whole Platform

**Capability:** Write NRQL from scratch — the right aggregation function, FACET, TIMESERIES, SINCE/UNTIL — and reconstruct the query behind any chart or alert.

**Cluster:** NRQL structure; aggregation functions (count, average, percentile, rate, uniqueCount, filter); FACET; TIMESERIES; time windows; querying Metric vs. event types.

**Teaching**

Every NRQL query has the skeleton: `SELECT <what> FROM <event type> WHERE <filters> FACET <grouping> SINCE <start> UNTIL <end> TIMESERIES <bucket> LIMIT <cap>`. Only `SELECT` and `FROM` are mandatory, but clause order is fixed. You almost never want `SELECT *` (millions of rows) — you want an **aggregation function** that collapses rows into the number(s) you actually need.

The core aggregations: `count(*)` — total matching rows, the denominator of every rate; `average(attribute)` — arithmetic mean, easily distorted by outliers (one 30-second timeout barely moves the average even though the user who hit it had a terrible time — never use average for a latency SLO, use percentile); `percentile(attribute, 95)` — the value below which 95% of samples fall, the correct function for tail latency; `uniqueCount(attribute)` — an approximate distinct-value count via HyperLogLog (accurate to within a few percent at large scale, not exact); `rate(count(*), 1 minute)` — normalizes a count to a per-unit-time rate regardless of the query window's actual width; `sum(attribute)`; `latest(attribute)`; and `filter(aggregation, WHERE ...)` — an inline conditional applied to one column while other columns stay unfiltered, the canonical way to build an error-rate expression: `filter(count(*), WHERE error IS true) / count(*) * 100`.

`FACET <attribute>` is NRQL's GROUP BY — one row per distinct value, up to five attributes simultaneously, defaulting to the top 10 groups (add `LIMIT MAX` or an explicit number to see more; be cautious with very high limits on high-cardinality facets, which slows the query). `TIMESERIES <bucket size>` splits the window into buckets and returns one row per bucket, turning a single aggregate into a trend line; combined with FACET you get a multi-line chart, one line per facet value. `TIMESERIES AUTO` lets NRQL pick a sensible bucket size.

`SINCE`/`UNTIL` set the time window (`SINCE 1 hour ago`, `SINCE 7 days ago`, or an absolute timestamp); `COMPARE WITH 1 week ago` runs the same query twice and returns both windows for comparison. Retention limits how far back you can query — beyond it you get an empty result, not an error.

Querying the `Metric` type is structurally different: the event type is always `Metric`, and the metric name is an *argument* to the aggregation function, e.g. `FROM Metric SELECT average(system.cpu.usage) FACET host.name`. You cannot mix `Metric` with any other `FROM` source in one query — build two separate widgets if you need to correlate them.

The output table's shape predicts how it renders: no FACET/no TIMESERIES → one row → billboard (big number); FACET alone → a row per facet value → table/bar chart; TIMESERIES alone → a row per time bucket → line chart; both → multi-line chart. Alert conditions evaluate the first numeric column of this table, and a faceted alert opens one incident per breaching facet value.

Practical fluency comes from five concrete query shapes: throughput over time (`rate` + `TIMESERIES`), p95 latency by endpoint (`percentile` + `FACET`), error count by host (`count` + `FACET` with `LIMIT MAX`), unique users affected by an error class (`uniqueCount` + `FACET`), and error rate as a time series (`filter` + `TIMESERIES`). Once you can write these five from memory, you can reconstruct — and modify — the NRQL behind any chart in the UI.

**Prove it:** Write five NRQL queries against your own data, each using a different function or clause, and explain in plain English what each row of output means.

---

## Level 5 — Distributed Tracing Across Services

**Capability:** Read a trace waterfall, identify the slowest span, pivot to its owning entity, and pivot again to correlated logs.

**Cluster:** spans, traces, parent/child relationships; W3C trace context propagation; the waterfall UI; correlating a slow trace to a span, entity, and log; span attributes; APM agents and OTLP emitting into the same trace view.

**Teaching**

A **trace** is the complete record of one request's journey across every service it touches, structured as a tree of **spans** sharing one `trace.id`. Each span additionally carries its own `id`, a `parent.id` (pointing to whichever span called it — absent on the root), a `name`, `duration.ms`, `entity.name`/`entity.guid`, an `error` flag, and whatever custom attributes your code adds (`db.statement`, `user.id`).

The mechanism that stitches spans across process boundaries is **trace context propagation** using the **W3C TraceContext** standard: two HTTP headers. `traceparent` carries the trace ID and the calling span's ID in a fixed compact format (`00-<128-bit trace-id>-<span-id>-<flags>`). `tracestate` carries vendor-specific extras — New Relic uses it to pass entity GUID and account context so spans from different accounts or vendors can still be stitched together. When a New Relic APM agent or an OTel SDK makes an outbound HTTP call, it injects both headers automatically; the downstream agent reads them, creates its own span as a child, and passes them onward — no application code changes required either direction. This is why proprietary-agent spans and OTLP spans land in the exact same `Span` event type and render together in one waterfall.

The **trace waterfall** UI reconstructs the tree from `parent.id`/`id` relationships, lays spans on a time axis indented by depth, and color-codes by entity. The longest bars own the most wall-clock time — but read carefully: a parent span's duration *includes* all its children's time, so the bottleneck is the deepest span whose own duration isn't mostly consumed by a child (New Relic distinguishes a span's own "self time" from its children's contribution). New Relic also flags **anomalous spans** automatically — more than 2 standard deviations slower than the same operation's historical peers over roughly the last six hours, and accounting for more than 10% of the trace's total duration — so you don't have to eyeball the whole waterfall for outliers.

The investigation flow: open Distributed Tracing on the entry-point service, sort by duration (or filter to errors) to find a trace worth investigating, open the waterfall, click the longest/most suspicious span to see its entity name, span name, duration, error details, and full attribute set. Click the entity name to jump to that service's own summary page (is *this* service generally healthy, or was this an outlier?). Then — if logs-in-context is configured (Level 6) — click the Logs tab on the span to see the exact log lines emitted during that span's execution, filtered by the same `trace.id`/`span.id`, not a fuzzy timestamp search.

Not every span reaches NRDB: **head-based sampling** (the default) decides at the start of a request, before anything is known about its outcome, whether to keep the whole trace — meaning rare slow/erroring traces have no better chance of survival than routine ones. **Tail-based sampling**, via New Relic's **Infinite Tracing**, defers the decision until the complete trace has arrived at a managed **trace observer**, so it can deliberately keep error and outlier traces (full depth in Level 10).

Common pitfalls: broken traces (a span missing entirely, or appearing at the wrong depth) usually mean an uninstrumented HTTP client, a gateway stripping unrecognized headers, or a downstream service with no agent; a span named `External/api.stripe.com/POST` represents a third-party call you can't instrument further — your investigation pivots to that vendor's status, not your own code; and standard tracing has a duration cap beyond which very long async workflows may appear truncated (Infinite Tracing raises this).

**Prove it:** Trace one real cross-service request end to end: produce the trace waterfall, identify which span owns the latency, and write a short root-cause note linking the slow span to its service entity and the relevant log line.

---

## Level 6 — Log Management and Logs-in-Context

**Capability:** Forward logs from a service, confirm trace/entity correlation, and run a debugging walkthrough from a latency chart to the exact explanatory log line.

**Cluster:** forwarding paths (agent, infra agent, OTLP, APIs); parsing and attributes; querying `Log` with NRQL; logs-in-context via shared `trace.id`/`span.id`/`entity.guid`; obfuscation/parsing rules.

**Teaching**

**Logs-in-context** is the mechanism that turns logs from a grep target into a first-class investigation signal. It requires three things aligned: **log decoration** (the APM agent, or the OTel SDK, intercepts your logging framework — Log4j, Winston, structlog, Serilog — and injects `trace.id`, `span.id`, `entity.guid`, `entity.name`, and `hostname` into each record before it's written anywhere; for text-format loggers this appears as a compact `NR-LINKING|guid|host|traceid|spanid|name|` token that New Relic's ingest pipeline parses into top-level attributes on arrival); **log forwarding** (the physical shipping to NRDB — via the APM agent's built-in forwarder, which is the zero-config default on modern agent versions; the infrastructure agent tailing files on disk; Fluent Bit/Fluentd, common as a Kubernetes DaemonSet; OTLP log export, the natural path if you're already OTel-instrumented since the SDK already has trace context in scope; or a direct HTTP POST to the Log API); and **correlation in NRDB**, which requires no ETL step at all — because logs and spans share the same `trace.id` field, the Logs tab on a trace detail page is just executing `FROM Log SELECT * WHERE trace.id = '...'` and rendering inline.

Mechanically, the agent detects your logging library at startup and installs an appender that runs synchronously — reading the current transaction's `trace.id`/`span.id` from thread-local state and copying it onto the outgoing log record — while a separate async buffer drains to New Relic in the background. No application code changes needed.

Querying is direct NRQL against the `Log` event type: `FROM Log SELECT message, level, hostname WHERE level = 'ERROR' AND service.name = 'checkout-service' SINCE 30 minutes ago`. Given a `trace.id`, you can pull every log line from every participating service for one specific request, in time order: `FROM Log SELECT timestamp, message, span.id WHERE trace.id = '...' ORDER BY timestamp ASC`. Run it the other direction too — find every trace whose logs mention a specific failure pattern via `uniques(trace.id)` — then feed one of those trace IDs back into the tracing UI.

**Parsing rules** extract structured attributes out of unstructured log messages at ingest, using Grok patterns or a built-in JSON extractor, scoped by a NRQL WHERE filter (always scope tightly — an overly broad rule can mutate fields meant for a different service). Once parsed, previously-opaque fields like `order_id` or `duration_ms` become independently queryable and facetable, turning logs into an ad-hoc metrics source. **Obfuscation rules** mask or hash sensitive fields before storage — distinguish **MASK** (irreversible, replace with X's — good for credit card numbers) from **HASH** (reversible with the original — good for user IDs you may still need to correlate on later); target specific attribute *names*, not broad regex over the whole message, or you risk blinding incident response to genuinely needed fields.

The end-to-end debugging workflow this all enables: a latency alert fires → open the APM summary chart, find the spike → click through to the transaction list, sort by duration, open the slowest trace → click the slow span, note its `span.id` → click the Logs tab (or run the NRQL filter directly) → find the WARN/ERROR line that explains it → write the one-sentence root cause. This narrative is exactly what belongs in an incident postmortem.

Common pitfalls: duplicate log ingest (both the APM agent's forwarder and an external shipper both tailing the same files — double cost, double noise; pick one path, and use `local_decorating` without `forwarding` if you want the agent to decorate but a separate shipper to deliver); missing `trace.id` on logs fired during app startup (expected — no transaction context exists yet) or from async contexts the agent didn't propagate into; verbose DEBUG/TRACE logs forwarded at full volume inflating the bill (configure forwarding to a minimum level separate from local logging level, or use drop rules after the fact — though agent-side filtering is cheaper since it never crosses the wire).

**Prove it:** Forward logs from one service, confirm correlation (open a trace, jump to its logs, or filter by `trace.id`), and write a debugging walkthrough that starts at a latency spike and ends at the exact log line explaining it.

---

## Level 7 — Dashboards That Answer Real Questions

**Capability:** Design a dashboard around a stakeholder question, choose the right visualization per sub-question, and make it reusable and versionable.

**Cluster:** composing dashboards from NRQL widgets; chart-type-per-question; template variables/filters; billboard/threshold widgets vs. time series; dashboard-as-code.

**Teaching**

Every dashboard widget is a stored NRQL query rendered as a chosen chart type — there is no separate "dashboard data store," it's the same NRDB you query directly, meaning a dashboard can only surface what NRQL can express. The discipline that separates a useful dashboard from a wall-of-charts nobody looks at is designing around **one specific stakeholder question** ("is the checkout flow healthy right now?") and making every widget answer a named sub-question of that — not just "here are some numbers we had lying around."

**Visualization type is a cognitive-task decision, not an aesthetic one.** Billboard: "what's the current value, and is it healthy?" — pairs with up to five threshold bands (Good/Warning/Approaching Critical/Critical/Neutral) that auto-color the background, turning a number into a status signal an on-call engineer reads in under a second. Line/area: "how has this changed over time?" Bar: categorical comparison right now. Pie: proportional share — only readable with ≤~6 categories of meaningfully different size. Table: row-level drill-down for investigation, not for headline status. Heatmap/histogram: distribution shape. Funnel: ordered drop-off. Bullet: distance to a target. Markdown: context, ownership, runbook links — narrate sparingly.

**Template variables** are named placeholders (`{{variableName}}`) referenced in a widget's `WHERE`, `FACET`, `SELECT`, `FROM`, or `ORDER BY` clauses — critically, **not** in `SINCE`, `UNTIL`, `TIMESERIES`, `LIMIT`, `COMPARE WITH`, `AS`, `SLIDE BY`, or `WITH` (NRQL simply doesn't support variables there; use the dashboard's built-in time picker for time-window control instead). Three variable types: **Text** (free-typed, risky since the viewer must know valid values), **List** (a static comma-separated set defined at config time), and **Query** (populated dynamically by a NRQL query using `uniques()` or `keyset()` — the most powerful, since new services/regions automatically appear as options). An **Include variable** toggle lets specific widgets opt out of a page-wide filter when you want some panels to always show the full picture.

**Dashboard as code**: every dashboard exports as JSON (`... → Manage JSON`) and reimports anywhere, making it version-controllable. For infrastructure-as-code shops, the Terraform provider exposes typed `newrelic_one_dashboard` resources (with `widget_billboard`, `widget_line`, etc. blocks) or a raw `newrelic_one_dashboard_json` resource; a CLI utility converts exported JSON to HCL. The NerdGraph GraphQL API exposes full CRUD (`dashboardCreate`/`Update`/`Delete`) for programmatic management at scale.

The design workflow, concretely: write the question sheet *before* opening the UI (primary question, audience, time horizon, and a bulleted list of secondary questions — each becomes exactly one widget); verify the underlying data exists with a plain count query; build the template variable first (so every subsequent widget can reference it); then build top-down by cognitive priority — a billboard headline row (read in 1 second), a trend-context middle row (read in 10 seconds), and an investigation-starting-point bottom row (read only when something's wrong, e.g. a slowest-transactions table or errors-faceted-by-region to gauge blast radius). A small Markdown widget naming the owner, the SLO, and a runbook link is the "map legend" that keeps the dashboard trustworthy months later.

Pitfalls: building the dashboard data-first ("this query looked interesting, throw it in") instead of question-first — if you can't write a one-sentence question for a widget, it doesn't belong; billboards left without thresholds (a white number the viewer has to mentally baseline is exactly the cognitive work the billboard should eliminate); a template variable that one widget forgot to reference, silently showing stale data while every sibling widget updates; unowned dashboards accumulating noise as everyone adds "just one more chart"; and faceting a time series on a high-cardinality attribute like `userId` — hundreds of illegible lines and an expensive query (reserve that for a table with `FACET` + `LIMIT` instead).

**Prove it:** Build one dashboard that answers a specific stakeholder question using at least one faceted time series, one threshold billboard widget, and a template variable — then write the one-sentence question each widget answers.

---

## Level 8 — Frontend (RUM) and Infrastructure Monitoring

**Capability:** Instrument the browser side of an app and the host/cluster it runs on, then produce a connected narrative from a real user's problem down to the infrastructure resource behind it.

**Cluster:** Browser/RUM — Core Web Vitals, page views, JS errors, session traces/replay; the infrastructure agent; Kubernetes monitoring (including OTel path); cloud integrations; stitching frontend → backend → host into one full-stack view.

**Teaching**

The **Browser agent** is a small JavaScript snippet (roughly 10–15 KB gzipped) hooking into the Performance Observer API, the Fetch/XHR lifecycle, and error events, batching telemetry to New Relic on a harvest cycle (first harvest ~10s after load, then roughly every 30s). Three install paths: **APM auto-injection** (if the backend already has an APM agent, flip a config switch and it injects the snippet automatically, keeping the version current with no separate deploy), **copy/paste** (works for any stack, including static sites), or the **NPM package** `@newrelic/browser-agent` for bundling and tree-shaking. Agent tiers, chosen in the UI with no code change: Lite (page-load timing only), Pro (adds JS errors, AJAX timing, session traces), Pro + Session Replay (adds recorded playback).

Data lands as typed events: `PageView` (one page load), `PageViewTiming` (Core Web Vitals as they stream in), `BrowserInteraction` (a click or SPA route change), `AjaxRequest` (one XHR/Fetch call), `JavaScriptError`, `PageAction` (custom, via `newrelic.addPageAction`). **Core Web Vitals**, measured at the 75th percentile of real users to match Google's own methodology: **LCP** (Largest Contentful Paint — time to render the largest viewport element; good < 2.5s), **INP** (Interaction to Next Paint — click/tap/keypress to next visual update; replaced FID in 2024; good < 200ms), **CLS** (Cumulative Layout Shift — unexpected visual movement score; good < 0.1, often caused by images/ads without reserved dimensions). **Session traces** (Pro+) are a sampled, text-based flight-data-recorder of every network request/JS event/error in one tab session. **Session Replay** (Pro+Session Replay) is a sampled DOM-mutation recording played back like video — privacy-masked by default (text inputs masked, configurable `block_selector` for sensitive elements); never disable default masking casually, it's the difference between diagnosing a layout bug and recording a customer's password.

The **infrastructure agent** is a lightweight host daemon reporting `SystemSample` (CPU/memory/disk/network), `ProcessSample`, `StorageSample`, `NetworkSample`, plus discovering co-located services (MySQL, Redis, Nginx, etc.) via bundled **on-host integrations** that add their own event types. The critical stitch point: when an APM agent and the infrastructure agent share a hostname, New Relic auto-correlates them — the APM summary page gains an inline Infrastructure panel, and the host entity gains an Applications tab. (If hostnames disagree — a custom `app_name` vs. a FQDN mismatch — this link silently breaks; verify with `SELECT uniques(host) FROM Transaction ...` against `SELECT uniques(hostname) FROM SystemSample ...`.)

**Kubernetes monitoring** deploys via the `nri-bundle` Helm umbrella chart — components for kubelet/node metrics, kube-state-metrics, control-plane metrics, a Fluent Bit logging plugin, and optionally eBPF-based Pixie auto-instrumentation. `lowDataMode=true` is a sane default that trims cardinality and volume by dropping some samples — document what it drops, and turn it off for latency-sensitive production clusters that need fine-grained process data. An **OTel-native path** also exists: deploy the OTel Collector as a DaemonSet with `hostmetrics`/`kubeletstats`/`k8scluster`/`k8sevents` receivers, correlated automatically via shared `k8s.cluster.name`/`k8s.namespace.name`/`k8s.pod.name` attributes.

**Cloud integrations** (AWS/Azure/GCP) are polling-based — New Relic calls CloudWatch/Azure Monitor/Cloud Monitoring on your behalf on a schedule (often ~5 minutes), covering services you can't agent-instrument (S3, RDS, Lambda, Cloud Run). Because polling has latency, don't build a time-sensitive alert expecting 1-minute resolution on a cloud-integration metric.

**Entity stitching** is what makes this more than three separate dashboards: a Browser Application entity has a Related Entities panel linking to the APM services it calls (detected via distributed-tracing headers on its AJAX calls); each APM entity links to its host or container; the Kubernetes tree shows namespace → deployment → pod → container. Maps (the entity-relationship graph UI) renders this fan-out visually. The full investigative chain: session trace (browser) → distributed trace → span attributes → host entity — find the worst-LCP page, drill into a slow session's trace, find the slow AJAX call, open its APM distributed trace, find the bottleneck span, check whether the linked host was CPU-saturated at that moment. That chain, written up as a paragraph, is a complete root-cause narrative spanning all three layers.

Pitfalls: injecting the browser snippet late in `<body>` (misses early resource fetches that determine LCP — place it as the very first thing in `<head>`); running APM auto-injection *and* a manual snippet simultaneously (doubles every count); disabling Session Replay's default text masking to "see more" (risks capturing PII); trusting `lowDataMode` blindly on a cluster that later needs fine-grained data it silently dropped.

**Prove it:** Instrument the browser side of one app and one host or cluster it runs on, then produce a full-stack narrative: a real-user Core Web Vitals problem traced down through the backend service to the infrastructure resource behind it.

---

## Level 9 — Alerts, Service Levels, and Error Budgets

**Capability:** Configure NRQL alert conditions deliberately (static vs. baseline, FACET, loss-of-signal), and define an SLO with burn-rate alerting that pages on meaningful budget consumption, not raw noise.

**Cluster:** NRQL alert conditions; static/baseline/anomaly thresholds; FACET signal handling; gaps/loss-of-signal; evaluation windows/aggregation; policies/workflows/destinations; SLI/SLO/error budgets/burn rate.

**Teaching**

An alert **condition** is a NRQL query New Relic evaluates continuously on a sliding aggregation window (default 1 minute, configurable 30s–120min, optionally with a sliding "slide-by" interval for smoother values); when the result breaches a threshold for a configured duration, an **incident** opens. Multiple incidents (from the same condition, or correlated ones) group into an **issue** based on time overlap and entity relationships — the issue is the unit a human acts on. **Policies** contain conditions and set the incident-grouping strategy (one issue per policy / per condition / per condition-and-signal); **workflows** filter issues and route them to **destinations** (Slack, PagerDuty, email, webhook) — policies define grouping, workflows define routing, and they're separate layers on purpose.

Three threshold types, chosen deliberately: **static** (a fixed number — right when the meaningful boundary doesn't depend on baseline, like disk space or a payment endpoint's error count, but wrong if traffic varies 10x by day of week, since a fixed count either misses low-traffic incidents or fires constantly at peak — use `percentage()` instead of raw `count()` for rate-based signals so 0.5% means the same thing regardless of volume); **baseline** (New Relic computes a rolling historical expected range and fires on deviation by N standard deviations — right for cyclical signals like throughput or queue depth, but slow to catch a gradual two-week degradation since the baseline quietly follows it down); **anomaly** (baseline plus explicit upper/lower directionality).

`FACET` on an alert condition tracks one independent signal per unique facet value from a single condition definition — efficient, but dangerous at high cardinality (`FACET userId` could open hundreds of simultaneous incidents; reserve FACET for low-cardinality, genuinely-independently-actionable dimensions like `host`, `environment`, `service.name`).

**Signal handling** covers two distinct failure modes people miss until an incident teaches them: **gap filling** (what value to use when a window returns no rows at all — last known value, a static fill like 0, or none) and **loss of signal** (fires an alert *because data stopped arriving*, independent of any threshold — critical for catching a service that goes completely dark, since a threshold condition literally has nothing to evaluate against silence; the "false silence" anti-pattern, an unconfigured loss-of-signal gap, is one of the most dangerous blind spots in observability). Watch for loss-of-signal misapplied to a FACET condition over dynamic membership (autoscaling instances that scale in normally trigger spurious loss-of-signal incidents) — scope it to stable entities instead.

**Service Level Management (SLM)** builds SLO machinery directly on NRDB. An **SLI** is a ratio — good events ÷ valid events — defined by two NRQL queries (a denominator query for "all events that count," a numerator query for "events that met your bar"), commonly excluding health-check/readiness endpoints from both (otherwise Kubernetes liveness probes inflate your denominator and occasionally fail during restarts, burning budget on non-user-facing noise). An **SLO** is a target attainment percentage over a rolling window (7 or 28 days; 28 is the Google SRE-book-recommended window for mature services). The **error budget** is the complement: a 99.5% SLO over 28 days permits 0.5% bad events, translatable to roughly 201 minutes of full-equivalent outage. **Burn rate** measures how fast that budget is being consumed relative to the sustainable pace — 1.0 is exactly sustainable, 14.4 would exhaust a 28-day budget in about two days (the Google SRE book's recommended fast-burn threshold for a 1-hour detection window). New Relic pre-configures **fast-burn** (short window, high multiplier — page immediately), **slow-burn** (longer window, moderate multiplier — ticket, don't page), and **error budget remaining** alerts from these SRE-book defaults; recalibrate the multiplier if you change your SLO window length, since a threshold calculated for 28 days is 4x too permissive on a 7-day window (formula: `burn_rate_threshold = (tolerated_budget_fraction × SLO_period_hours) / alert_window_hours`).

The design discipline that keeps this from becoming pager fatigue: measure historical attainment before setting a target (an SLO above your actual historical performance guarantees permanent, ignored over-budget alerts); enforce a severity contract in workflow routing, not per-condition (Critical → PagerDuty; Warning → Slack; Informational → dashboard only); always configure the "issue resolved" notification alongside "issue created" (otherwise engineers keep troubleshooting an incident that already recovered); and use a supporting, non-SLO FACET condition (e.g. per-host error rate) routed to a *lower*-severity destination to catch a single bad host before it accumulates into budget-level damage, without double-paging on the same underlying event the SLO alert will also eventually catch.

**Prove it:** Define one SLO (with its SLI as a NRQL query) for a real service, then create a multi-signal alert condition that pages on meaningful budget burn — and write a short justification for the threshold/window choices and how you kept it from being noisy.

---

## Level 10 — Sampling, Cardinality, Cost, and Observability Architecture

**Capability:** Design a cost-conscious, defensible observability architecture for a multi-service system: what to instrument fully, how to sample, what to prune, what retention tier to use.

**Cluster:** head-based vs. tail-based sampling / Infinite Tracing; drop/parsing rules and attribute pruning; high-cardinality attributes and metric cost; the consumption model and Data Plus; data governance — what to keep vs. sample vs. drop.

**Teaching**

Four levers combine into a coherent observability architecture: **sampling** (which traces survive at all, and when the keep/discard decision is made), **cardinality control** (how many unique metric time series you create, and what that costs), **drop/transform rules** (surgical pipeline filters before data lands and bills you), and **retention tiers** (how long each data type is kept, and what extending that costs).

**Head-based sampling** — New Relic APM's adaptive default — makes the keep/discard decision at the very first span, before anything is known about the request's outcome, targeting an adaptive number of traces per minute per service (e.g. the Java agent's historical default of ~120/minute — check current agent docs). At low traffic this captures nearly everything; at high traffic it's blind to outcome — a rare 0.001%-of-traffic timeout has the same sampling odds as a routine fast request, and at genuinely high throughput it is almost certainly discarded. **Tail-based sampling** defers the decision until the complete trace (or a timeout) has arrived, so it can deliberately keep every error, every outlier over a latency threshold, and a random sample of the rest. New Relic's managed implementation is **Infinite Tracing**: you stream 100% of spans to a New Relic-hosted, AWS-based **trace observer**, which buffers per-trace, applies your rules, and forwards only the keepers to NRDB — you pay for what's retained, not for everything evaluated. It earns its cost specifically for high-volume services where head-based sampling would routinely discard the interesting 0.1%; for a low-traffic service where head-based sampling already captures nearly everything, it adds operational complexity without meaningful savings.

**Cardinality** is the number of unique attribute-value combinations for a given metric within a measurement period. A metric tagged with `service.name` + `http.method` + `http.status_code` + `http.route` has a cardinality that's the product across those dimensions; adding `user.id` (millions of values) explodes it past any practical budget. New Relic enforces per-metric and per-account cardinality budgets — exceed a per-metric budget and rollup aggregation stops for that metric for the rest of the UTC day (raw data still arrives and remains queryable, just without the fast pre-aggregated rollups that make dashboards cheap and fast). The fix toolkit: **metric aggregate pruning rules** (exclude a specific attribute like `container.id` or `request.id` from rollup aggregation while retaining it on raw metric data — useful when you want it available for raw per-trace debugging but not exploding rollups), or dropping the attribute entirely if it has no query value at all.

**Drop rules / Pipeline Control**: the legacy mechanism (NRQL drop rules via NerdGraph) applied a WHERE clause to incoming data and discarded matches; as of mid-2025/2026 this is end-of-life for new customers, replaced by **New Relic Control's Pipeline Control** — a **Gateway** (self-hosted, OTel-Collector-based, deployed in your own infrastructure, intercepting telemetry *before it leaves your network* — the cheapest place to cut volume, since bytes that never cross the wire cost nothing) and a **Cloud** option (New Relic applies your rules server-side at ingest, before NRDB). Rules organize into sample-rate, filter, and transform categories, configured via UI or YAML.

**Data governance** is a discipline, not a one-time task: for every attribute, ask who actually queries it (if nobody has faceted or filtered on it in 90 days, it's likely noise); whether its cardinality is helping (`http.route` — useful for faceting; `user.id` — toxic on metrics, fine on events/spans/logs where you search rather than aggregate); what the blast radius is if it's lost (regulatory audit trails vs. nice-to-have); and what retention it actually needs (most operational debugging happens within 24–48 hours; SLO trending needs weeks; compliance logs may need years — match retention to purpose, since Data Plus's extended retention costs more per GB and should only be paid for data you genuinely query at that age).

The **consumption model** has two axes — data ingest (GB/month, with a free allowance and a per-GB rate above it) and user seats — and **Data Plus** is the higher tier unlocking extended retention, higher query concurrency/limits, HIPAA/FedRAMP eligibility, and export. All specific figures here are explicitly moving targets — every number in this level should be treated as illustrative and re-verified against current pricing and cardinality-limit docs before being used in a real budget.

The architectural workflow: map every service's estimated request volume, spans/request, log lines/request, and custom metrics to find your top ingest contributors; choose sampling per service (low-traffic → head-based at high rate is fine; high-traffic with rare important errors → evaluate Infinite Tracing; high-traffic with common, reproducible errors → head-based plus an explicit "keep all error traces" override may suffice without Infinite Tracing); audit every custom-metric attribute into keep-rollup / keep-raw-only / drop buckets and configure pruning or drop rules accordingly; define a retention tier per data type against a documented minimum-useful-window; build a cost spreadsheet (data type × estimated monthly GB after sampling/drops × tier × estimated cost, every number stamped "verify against current pricing"); and write it all up as an **Architecture Decision Record (ADR)** — context, the decision, alternatives considered, consequences (positive and negative tradeoffs stated explicitly) — with a mandatory review cadence (quarterly ingest-actuals-vs-estimate review via the `NrConsumption` event type, plus a trigger on any new service or major traffic change). The architecture is never "done" — it's defensible only as long as someone keeps reviewing it against what actually happened.

Pitfalls at this level are expensive ones: building a cost estimate on stale pricing (always date-stamp your numbers and re-verify quarterly); assuming head-based sampling will show you your errors (at high volume it almost certainly won't — the fix, for any meaningfully-trafficked service, is an explicit keep-all-errors override or Infinite Tracing); tagging a metric with a user or session ID (the single most reliable way to blow a cardinality budget and break rollups account-wide for the rest of the day); dropping data without testing the WHERE clause against live data first (drop rules are immediate and permanent — a "noisy health check" filter can also silently eat the one log line that would have explained a crash); and designing only for today's traffic, not for 3x growth six months from now (parameterize your sampling strategy and set an ingest budget alert on `NrConsumption` so a bill surprise arrives as a warning, not an invoice).

**Prove it:** Write an observability architecture decision record for a multi-service system: what you instrument, sampling strategy (and where tail-based Infinite Tracing earns its cost), which high-cardinality attributes you keep vs. drop, retention tiers, and an ingest-cost estimate — with explicit "verify against current pricing docs" callouts for every number.

---

## Glossary

**Agent (APM agent)** — A language-specific library added to an application process that auto-instruments frameworks/DB/HTTP calls and ships telemetry to New Relic.

**Alert condition** — A NRQL query plus an evaluation window and threshold(s); crossing the threshold opens an incident.

**Alert policy** — A container grouping alert conditions and defining how their incidents consolidate into issues.

**Anomaly detection / Anomaly threshold** — A threshold mode using a trained seasonal model on historical data, firing when live values deviate from the predicted band, with optional upper/lower directionality.

**Apdex** — Industry-standard 0–1 satisfaction score: `(Satisfied + 0.5×Tolerating)/Total`, based on a threshold T (default 500ms).

**APM** — Application Performance Monitoring; the product area covering language-agent-instrumented services.

**Attribute** — A key-value pair on any telemetry record; the universal unit NRDB is built from.

**Auto-instrumentation** — An agent's or OTel SDK's ability to wrap framework/library calls automatically without manual code changes.

**Baseline alert** — An alert condition using a dynamic, historically-computed expected range rather than a fixed number.

**Billboard** — A dashboard widget showing one aggregated value, optionally threshold-colored.

**Burn rate** — Speed of error-budget consumption relative to the sustainable pace; 1.0 = sustainable, 14.4 = exhausts a 28-day budget in ~2 days.

**Cardinality** — Number of unique attribute-value combinations for a metric; expensive on metrics, fine on events.

**CLS (Cumulative Layout Shift)** — Core Web Vital measuring unexpected visual shift; good < 0.1.

**Cloud integrations** — Polling/push connectors pulling cloud-provider metrics (AWS/Azure/GCP) without an agent.

**Consumption-based pricing** — Billing on data ingest (GB/month) + user seats (Full/Core/Basic).

**Core Web Vitals** — LCP, INP, CLS; Google-defined browser performance/ranking metrics.

**Dashboard / Dashboard widget** — A named collection of NRQL-backed chart panels arranged in a grid.

**Data explorer** — UI surface for browsing event types/metric names/attributes without hand-writing NRQL.

**Data ingest (GB)** — Primary billing unit: compressed telemetry volume written to NRDB per month.

**Data Management Hub** — UI section for viewing ingest volume, setting budgets, and configuring drop/Pipeline Control rules.

**Data Plus** — Higher-tier add-on: extended retention, higher query limits, compliance eligibility, export.

**Data retention** — How long telemetry is stored before purge; varies by data type and tier.

**Dimensional metric** — A `Metric`-type data point with arbitrary queryable attribute dimensions.

**Distributed tracing** — Tracking a request across services via propagated trace context, stitched into a waterfall.

**Drop rules** — Ingest-pipeline configuration discarding matching records/attributes before storage (superseded by Pipeline Control for new customers).

**Entity / Entity explorer / Entity relationship** — Any monitored thing (service, host, browser app, etc.) with a GUID; the explorer lists them all; relationships are the graph edges powering service maps.

**Error budget** — The permitted fraction of "bad" events under an SLO.

**Error rate** — Percentage/count of failed requests in a window.

**Event / Event type** — A discrete timestamped record; the "table name" it lives under in NRDB.

**FACET** — NRQL's GROUP BY; splits results per distinct attribute value (up to 5 attributes; defaults to top 10).

**Full Platform user** — The most-capable, most-expensive New Relic user seat type.

**Golden signals** — Latency, traffic/throughput, errors, saturation (Google SRE).

**Head-based sampling** — Trace keep/discard decision made at the start of a request, before the outcome is known.

**INP (Interaction to Next Paint)** — Core Web Vital for responsiveness; replaced FID in 2024; good < 200ms.

**Infinite Tracing** — New Relic's managed tail-based sampling product using a cloud trace observer.

**Infrastructure agent** — Host daemon reporting CPU/memory/disk/network/process metrics and forwarding logs.

**Kubernetes monitoring** — New Relic's cluster integration via the `nri-bundle` Helm chart (or an OTel-native path).

**Latency** — Time from request received to response sent, usually as p50/p95/p99.

**LCP (Largest Contentful Paint)** — Core Web Vital for loading; good < 2.5s.

**Log forwarding** — Routing log streams to New Relic's Log API from an agent, shipper, or the infra agent.

**Logs-in-context** — Decorating logs with `trace.id`/`span.id`/`entity.guid` so the UI can pivot from a trace span straight to its logs.

**Loss of signal** — An alert setting firing an incident specifically because data stopped arriving.

**MELT** — Metrics, Events, Logs, Traces — New Relic's four telemetry types, all queryable via NRQL.

**NerdGraph** — New Relic's GraphQL API for programmatic configuration and data access.

**NRDB** — New Relic Database; the proprietary time-series/event store underlying the whole platform.

**NRQL** — New Relic Query Language; the SQL-like language behind every chart, alert, and dashboard.

**Observability** — The property of inferring internal system state purely from external outputs, including unpredicted questions.

**OpenTelemetry (OTel) / OTLP** — CNCF vendor-neutral telemetry standard / its wire protocol; a first-class New Relic ingestion path.

**Parsing rules** — Ingest-time rules extracting structured attributes from unstructured log messages (Grok/JSON).

**Percentile** — `percentile(attribute, N)`; the value below which N% of samples fall; the right function for tail latency.

**Pipeline Control** — New Relic's current data-filtering/transform layer (Gateway + Cloud), replacing legacy drop rules.

**Real User Monitoring (RUM)** — Instrumenting actual end-user browsers/mobile apps (vs. synthetic probes).

**Service level (SLI/SLO)** — SLI: the measured ratio of good to total events; SLO: the target attainment percentage over a window.

**Session replay** — DOM-mutation recording of a real user session, privacy-masked by default.

**SINCE / UNTIL** — NRQL time-window clauses.

**Span** — A single timed operation within a trace; stored as a `Span` event with trace/parent/span IDs.

**Static threshold** — A fixed-number alert threshold.

**Tail-based sampling** — Trace keep/discard decision deferred until the complete trace is known.

**Telemetry** — The general term for metrics/events/logs/traces emitted by a system.

**Template variable** — A dashboard filter placeholder (`{{name}}`) substituted into widget queries.

**Throughput** — Requests/transactions processed per unit time.

**TIMESERIES** — NRQL clause splitting the time window into buckets for trend-line output.

**Trace / Trace context propagation (W3C TraceContext)** — The full request record across services / the header-based mechanism (`traceparent`, `tracestate`) that ties spans together across process boundaries.

**Trace observer** — The AWS-hosted endpoint powering Infinite Tracing; buffers and tail-samples spans.

**Transaction / Transaction trace** — A single measured unit of work / a detailed recording of one specific slow transaction's segment waterfall.

**uniqueCount** — Approximate (HyperLogLog-based) distinct-value count.

**Workflow (notification destination)** — Routes issues matching a filter to destinations (Slack, PagerDuty, etc.).

**Workload** — A user-defined group of entities (e.g. everything in a checkout flow) aggregated into one health view.
