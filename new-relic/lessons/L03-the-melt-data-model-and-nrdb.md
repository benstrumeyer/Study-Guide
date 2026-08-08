# The Data Model: MELT, Attributes, and NRDB
> **One store, four shapes**: every signal your system emits — whether a counter, a page-load event, a log line, or a span — lands in NRDB as a row of key-value pairs you can query with NRQL.

**Tier:** Novice  ·  **Lesson handle:** Produce a reference table mapping each of your instrumented data sources to its MELT type and the NRDB event/metric name it writes to, plus the five attributes you'll most often filter on — verified by finding each in the data explorer.

---

## Intuition

Imagine a single, gigantic spreadsheet in the sky. Every column is an attribute — a key-value pair like `appName = "checkout-service"` or `duration = 0.342`. Every row is one telemetry record: one transaction, one log line, one CPU reading, one span. The rows are never stored in separate silos; they all live in the same place. The only thing that differs between a metric and a log entry is *which columns that row has filled in*.

That spreadsheet is NRDB — the New Relic Database. NRQL is the language you use to ask questions of it. The four shapes those rows come in are **Metrics, Events, Logs, and Traces** — MELT for short.

This is the most important mental model in the entire platform. Once you internalize that everything is "rows with attributes," you will never again be confused about why dashboards, alerts, and data explorer all look similar — they are all just different ways to write a SELECT against the same store. Every lesson from here forward is one variation on that idea.

---

## What's actually happening

### NRDB: the physical reality

NRDB is New Relic's proprietary, columnar, time-series-oriented database. It is append-only: records are immutable once written. It partitions data by account, by time, and by *event type* — the name of the table a row belongs to. When you write `FROM Transaction SELECT ...` in NRQL, `Transaction` is an event type — the name of the partition you are querying.

NRDB is optimized for:
- High-cardinality, schema-on-write data (you can add new attribute names on the fly; no migrations)
- Aggregate queries at petabyte scale in under a second
- Time-bounded scans (every query must specify a time window, even if implicitly)

Data enters NRDB through one of several ingest paths — agents, the Telemetry SDKs, the Metric/Event/Log/Trace APIs, or the OpenTelemetry Protocol (OTLP) endpoint. Once inside, all rows are queryable through the same NRQL interface regardless of which path they arrived on.

---

### The four MELT types in detail

#### M — Metrics

**What they are:** Pre-aggregated numeric measurements over time. Instead of storing every individual measurement, the platform stores a roll-up: a count, a sum, a min/max, and sometimes a histogram bucket for a given interval.

**Three sub-types you need to know:**

| Sub-type | What it measures | Example |
|----------|-----------------|---------|
| **gauge** | A value that can go up or down, snapshotted at a point in time | CPU percent, memory used |
| **count** | How many times something happened in an interval (resets to 0 each interval) | HTTP requests per minute |
| **summary** | A pre-computed distribution: count + sum + min + max | Response time distribution from a StatsD flush |

**Where they live in NRDB:** The `Metric` event type. This is *different* from every other MELT type because `Metric` is a special first-class type with its own query syntax. You query it like this:

```sql
FROM Metric
SELECT average(http.server.duration)
WHERE instrumentation.provider = 'opentelemetry'
TIMESERIES 1 minute
```

Notice you name the *metric name* (`http.server.duration`) as an argument to the aggregation function, not as the event type. This is the most common confusion for newcomers.

**Dimensional metrics:** Modern New Relic metrics carry arbitrary key-value attributes — dimensions — so you can `FACET` on them just like any other data. `FROM Metric SELECT average(http.server.duration) FACET http.method` works. Older "metric timeslice" data (from legacy APM agents) predates this model and is less flexible; you will encounter it in the APM UI but it is being phased toward dimensional metrics.

**Why metrics and not raw events?** Metrics are cheap to store long-term because they are pre-aggregated. You lose the individual data points, but you gain the ability to keep the data for months or years at reasonable cost. If you need individual data points, you want Events or Spans.

---

#### E — Events

**What they are:** Discrete records representing something that *happened* — a completed HTTP transaction, an error, a deployment, a browser page load. Each event is one row in NRDB with a full set of attributes captured at the moment it occurred.

**Key event types you will see immediately:**

| Event type | Source | What it records |
|------------|--------|-----------------|
| `Transaction` | APM agent | One completed web or background transaction |
| `TransactionError` | APM agent | An error (exception) thrown during a transaction |
| `Span` | APM agent / OTLP | One span in a distributed trace (see Traces below) |
| `SystemSample` | Infrastructure agent | Host-level CPU, memory, disk, network — sampled every ~5 s |
| `ProcessSample` | Infrastructure agent | Per-process CPU and memory |
| `NetworkSample` | Infrastructure agent | Network interface stats |
| `StorageSample` | Infrastructure agent | Disk and filesystem stats |
| `BrowserInteraction` | Browser agent | A user interaction (page navigation, AJAX-triggered SPA route) |
| `PageView` | Browser agent | A traditional full-page load |
| `MobileRequest` | Mobile agent | An HTTP request from a mobile app |
| `NrAuditEvent` | Platform | Account-level audit trail |

**How events are queried:**

```sql
FROM Transaction
SELECT average(duration), percentile(duration, 95), count(*)
WHERE appName = 'checkout-service'
FACET request.method
SINCE 1 hour ago
```

Every column name in that query — `duration`, `appName`, `request.method` — is an attribute on the `Transaction` event type. You can discover all available attributes for any event type in the **data dictionary** (`docs.newrelic.com/attribute-dictionary`) or by clicking any chart in the UI and selecting "View query."

**Default vs. custom attributes:** Agents write a fixed set of default attributes automatically (`appName`, `duration`, `error`, `host`, `transactionType`, etc.). You can add your own with agent APIs:

```python
# Python agent example
import newrelic.agent
newrelic.agent.add_custom_attribute('customer_tier', 'enterprise')
```

Custom attributes appear on the same event row and are immediately queryable. There is a limit on the number of custom attributes per event and on total attribute value size — check the current docs for exact figures, as these limits are updated periodically.

---

#### L — Logs

**What they are:** Arbitrary text or structured (JSON) records emitted by your application or infrastructure, enriched with metadata and stored in NRDB.

**Where they live:** The `Log` event type (sometimes you will also see it referred to as the `Log` data type in UI labels). Querying looks like this:

```sql
FROM Log
SELECT message, level, hostname
WHERE level = 'ERROR'
AND service.name = 'checkout-service'
SINCE 30 minutes ago
```

**Important attributes on Log:**

| Attribute | Meaning |
|-----------|---------|
| `message` | The raw log message |
| `level` (or `log.level`) | Severity: DEBUG, INFO, WARN, ERROR, FATAL |
| `hostname` | The host that emitted the log |
| `service.name` | Service name (especially with OpenTelemetry) |
| `timestamp` | When the log was emitted (milliseconds since epoch) |
| `trace.id` | Links this log line to a distributed trace |
| `span.id` | Links to the specific span within that trace |

The `trace.id` and `span.id` attributes are the magic behind **logs-in-context**: when your APM agent injects trace correlation into logs (covered in L06), these attributes are written automatically, and the New Relic UI can jump from a trace's waterfall view directly to the correlated log lines without you doing anything extra.

Logs can be ingested via:
- The New Relic infrastructure agent's log forwarding capability
- Fluent Bit / Fluentd plugins
- The Log API (HTTP)
- OpenTelemetry log exporters
- Direct APM agent log forwarding (recent agent versions support this natively)

---

#### T — Traces

**What they are:** Distributed traces are not a single event type; they are composed of individual *spans*, each of which is a `Span` event in NRDB. A trace is a tree of spans sharing the same `trace.id`.

**Where spans live:** The `Span` event type.

```sql
FROM Span
SELECT *
WHERE trace.id = '4bf92f3577b34da6a3ce929d0e0e4736'
ORDER BY timestamp ASC
```

**Key span attributes:**

| Attribute | Meaning |
|-----------|---------|
| `trace.id` | Groups all spans belonging to one end-to-end request |
| `id` (or `span.id`) | Unique identifier for this span |
| `parent.id` | The parent span's ID (null for the root span) |
| `name` | The operation name (e.g., `WebTransaction/Action/checkout`) |
| `duration.ms` | How long this span took, in milliseconds |
| `entity.name` | The service entity this span belongs to |
| `error` | Boolean; true if the span recorded an error |
| `db.system` | For database spans, the DB type (postgres, mysql, redis) |

The distributed tracing UI reconstructs the waterfall view by loading all `Span` records with the same `trace.id` and building a tree from `parent.id` relationships. Under the hood it is just a NRQL query. You can replicate the same query yourself in the data explorer.

A raw `Span` row — the same attributed-record shape as every other MELT type, just with tree-building fields on it:

```json
{
  "eventType": "Span",
  "trace.id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "id": "00f067aa0ba902b7",
  "parent.id": "a1b2c3d4e5f60718",
  "name": "Datastore/statement/MySQL/orders/select",
  "duration.ms": 4501,
  "entity.name": "order-service",
  "error": false,
  "db.system": "mysql"
}
```

*One span, one row — `parent.id` is the only field that turns a flat table into a tree.*

---

### Why the Metric type is special

Most of the MELT types — Events (including Spans and Logs) — use the same query syntax: `FROM <EventType> SELECT ...`. Metrics are different because many distinct metric series all live under the single `Metric` event type, distinguished by their metric *name* (e.g., `http.server.duration`, `system.cpu.usage`, `apm.service.transaction.duration`).

This means:

```sql
-- Events: the event type IS the table
FROM Transaction SELECT average(duration)

-- Metrics: the event type is always "Metric"; the metric name is an argument
FROM Metric SELECT average(http.server.duration)
```

The reason for this design is that dimensional metrics must support arbitrary-cardinality label sets across thousands of series without creating thousands of separate event types. One `Metric` table with a `metricName` column (plus all the dimension attributes) is far more efficient than one event type per metric.

When you see infrastructure data in NRQL, you may encounter *both* forms: older infrastructure agents wrote to event types like `SystemSample`; newer agent versions and OTel pipelines write to `FROM Metric` with metric names like `system.cpu.usage.idle`. Both exist in the platform simultaneously during transitions. The data explorer will show you which one your environment uses.

---

### Attributes: the universal thread

Every record in NRDB — regardless of MELT type — is a set of **attributes**: typed key-value pairs. Attribute types include string, numeric (long or float), and boolean. There is no schema enforcement at write time; the schema is inferred from what was actually written.

**Cardinality** is the number of distinct values an attribute can have. `host` might have cardinality 50 (you have 50 hosts). `userId` might have cardinality 10 million. High-cardinality attributes on *metrics* are expensive because each unique combination of dimension values creates a separate metric series. High-cardinality attributes on *events* are fine because events are point-in-time records, not ongoing series.

This distinction — cardinality is only a cost problem for metrics, not events — is one of the most practically important things to understand about the data model. It informs architectural decisions in L10.

**The `entityGuid` attribute** is worth calling out specifically. Many records — Transactions, SystemSamples, Spans, even Logs when logs-in-context is configured — carry an `entityGuid` attribute. This is the globally unique identifier for the entity (service, host, browser app) that produced the record. It is how the platform joins data from different event types: when the APM summary page shows the host CPU underneath the throughput chart, it is effectively doing a `WHERE entityGuid = X` join across `Transaction` and `SystemSample`.

---

## The workflow (copy this)

This procedure builds your personal MELT reference table by looking up real data in your account. You need a New Relic account with at least one APM agent running (set up in L02).

**1. Open the data explorer.**
Navigate to **Query your data** in the left nav, then select **Data explorer** (the tab that shows event types as a list). Alternatively, go directly to `one.newrelic.com/data-explorer`.

**2. Find your Transaction events.**
In the data explorer, click **Events** and then type `Transaction` in the search box. Select it. You should see a count chart. Click **Dimensions** to see a sample of the attributes on these rows. Note the names — especially `appName`, `duration`, `error`, `transactionType`, and `request.uri`. Write them down.

**3. Confirm your app name.**
Click **Filter** and add `appName = <your service name>`. Confirm the chart shows data. This is your most common filter attribute.

**4. Find your Metric data.**
Switch to **Metrics** in the data explorer. Type a metric name prefix relevant to your stack — for a Node.js APM agent, try `apm.service`; for OpenTelemetry, try `http.server`. Expand a metric and look at its dimensions (attributes). Note which ones repeat across metrics: `entity.name`, `transactionType`, `httpResponseCode` equivalents.

**5. Find your Log data.**
If you have log forwarding configured, click **Logs** in the top nav. Search for a recent error message. Click any row to expand it and see all attributes. Note `hostname`, `level`, `service.name`, and whether `trace.id` is present (it will be if logs-in-context is active).

**6. Find your Span data.**
Go to **Distributed tracing** in the left nav. Click any trace. In the waterfall view, click any span, then click **Attributes** in the right panel. You are looking at the raw `Span` event attributes for that row in NRDB.

**7. Verify with raw NRQL.**
Open the NRQL console (`Query your data > Query builder`). Run:

```sql
FROM Transaction SELECT * LIMIT 1 SINCE 10 minutes ago
```

Expand the single result row. Every key you see is an attribute you can filter, facet, or aggregate on. Now repeat for `FROM Span SELECT * LIMIT 1 SINCE 10 minutes ago`.

**8. Fill in the reference table** (see next section).

---

## Produce the artifact

Copy this table into your notes or a doc, then fill in the right-hand columns based on what you found in the data explorer. The example values shown are for a fictional Node.js e-commerce backend; yours will differ.

```markdown
## My MELT Reference Table
_Verified: <date> | Account: <account ID>_

| Data source | MELT type | NRDB event type / metric prefix | Top 5 filter attributes |
|-------------|-----------|--------------------------------|------------------------|
| Node.js APM agent (web txns) | Event | `Transaction` | `appName`, `duration`, `error`, `request.uri`, `httpResponseCode` |
| Node.js APM agent (errors) | Event | `TransactionError` | `appName`, `errorMessage`, `errorClass`, `transactionName`, `request.uri` |
| Node.js APM agent (spans) | Trace | `Span` | `trace.id`, `entity.name`, `name`, `duration.ms`, `error` |
| Infrastructure agent (host) | Event | `SystemSample` | `hostname`, `cpuPercent`, `memoryUsedBytes`, `entityGuid`, `agentVersion` |
| Infrastructure agent (OTel path) | Metric | `Metric` / `system.cpu.*` | `host.name`, `state`, `entity.guid`, `instrumentation.provider`, `newrelic.source` |
| Log forwarding (Fluent Bit) | Log | `Log` | `hostname`, `level`, `service.name`, `message`, `trace.id` |
| Browser agent (page loads) | Event | `PageView` | `appName`, `duration`, `pageUrl`, `userAgentName`, `city` |
| Browser agent (interactions) | Event | `BrowserInteraction` | `appName`, `duration`, `targetUrl`, `browserInteractionName`, `errorCount` |
```

**The lesson handle is complete when:** you have filled every row with real values from your account, and you can find each attribute name in the data explorer or data dictionary to confirm it exists on that event type.

---

## Pitfalls

**Pitfall 1: Querying metrics with event syntax.**

```sql
-- WRONG: tries to find a Transaction column called "system.cpu.usage"
FROM Transaction SELECT average(system.cpu.usage)

-- RIGHT: use the Metric type
FROM Metric SELECT average(system.cpu.usage) FACET host.name
```

The fix: whenever you want a metric by name, the event type is always `Metric`. The metric name is an argument to the aggregation function.

---

**Pitfall 2: Expecting metrics to have individual data points.**

If you run `FROM Metric SELECT * LIMIT 10` you will get aggregate records, not the raw measurements. Dimensional metrics are pre-aggregated at the source or at ingest. If you need per-request latency values (not averages), query `FROM Transaction SELECT duration` instead — that gives you one row per request.

---

**Pitfall 3: Confusing `Span` the event type with the APM "Transactions" concept.**

Every distributed trace span is a `Span` event. But a web transaction in APM also produces a `Transaction` event *and* potentially a root `Span` event. They overlap but are not the same row. The `Transaction` event has APM-specific computed attributes (Apdex score, error rate for that single request) that the `Span` does not. Use `Transaction` for APM-style aggregate analysis; use `Span` for trace reconstruction and latency decomposition.

---

**Pitfall 4: Adding high-cardinality dimensions to metrics.**

If you push a custom metric and tag it with `userId`, you will create one metric series per user. At millions of users this becomes astronomically expensive and may hit cardinality limits. For per-user data, use a custom *event* (`FROM MyUserEvent`) instead. Save metric dimensions for low-cardinality labels: environment, region, service, status code class (2xx/4xx/5xx, not the exact code), tier.

---

**Pitfall 5: Forgetting that logs are not automatically correlated.**

You can search logs fine without logs-in-context, but the `trace.id` and `span.id` attributes will only appear if your APM agent is configured to inject them — or if you are sending structured logs with those fields populated. Without correlation, logs are just a text search tool. With it, they become a first-class investigation signal. Configuration is covered in L06.

---

**Pitfall 6: Mixing up the legacy metric timeslice format with dimensional metrics.**

Legacy APM agents stored metrics as "timeslice data" — a proprietary compressed format exposed in the UI as golden-signal charts. These are queryable via `FROM Metric SELECT ...` but with some restrictions (they use `newrelic.timeslice.value` internally, with metric names like `HttpDispatcher`). Modern agents and OTel pipelines produce genuine dimensional metrics with full `FACET` support. If a `FACET` clause on a metric returns no data, suspect you are hitting timeslice data. The fix is to upgrade the agent or migrate to OTel.

---

**Pitfall 7: Assuming all event types are listed in the UI.**

The data explorer shows the event types that have received data in the selected time window. If a service has been quiet for 24 hours, its event types may not appear in the list even though historical data exists. To query historical data, extend the time window in NRQL explicitly: `SINCE 7 days ago`.

---

## Terms used

**NRDB (New Relic Database)**
The proprietary append-only, columnar database that stores all telemetry ingested by the New Relic platform. Everything you query with NRQL is a query against NRDB.

**MELT**
Acronym for the four telemetry signal types: Metrics, Events, Logs, Traces. Every signal type is stored in NRDB as attributed records, but each has a distinct structure and query pattern.

**Event type**
The "table name" in NRDB. Examples: `Transaction`, `Span`, `Log`, `SystemSample`. In NRQL this appears after `FROM`. The `Metric` type is a special event type that holds all dimensional metrics across all metric names.

**Attribute**
A key-value pair attached to a NRDB record. The key is a string (the column name); the value is a string, number, or boolean. Attributes are the things you filter (`WHERE`), group by (`FACET`), and aggregate (`average(duration)`).

**Default attribute**
An attribute written automatically by an agent or platform component. You get these for free and do not have to configure anything. Examples: `appName`, `hostname`, `duration`, `transactionType`.

**Custom attribute**
An attribute you add via the agent API (e.g., `addCustomAttribute`, `recordCustomEvent`). Immediately queryable once written. Subject to per-event and account-level limits.

**Dimensional metric**
A metric stored in the `Metric` event type that carries arbitrary key-value dimensions (attributes). As opposed to legacy metric timeslice data, dimensional metrics support full `FACET`, `WHERE`, and aggregation semantics.

**Metric sub-types: gauge, count, summary**
The three shapes a dimensional metric can take. A gauge is a point-in-time snapshot (CPU percent right now). A count is a delta (requests since the last flush). A summary is a pre-computed distribution (total + count + min + max over an interval).

**Cardinality**
The number of distinct values an attribute (or combination of attributes) can have. High cardinality is expensive for metrics (each unique combination becomes a separate series) but is fine for event data.

**entityGuid**
A globally unique identifier for an observed entity (service, host, browser app). Appears across multiple event types and is how the platform joins data from different signals about the same entity.

**trace.id**
The W3C-standard (and New Relic) attribute that groups all spans and correlated log lines belonging to one end-to-end distributed request.

**Logs-in-context**
The feature that injects `trace.id` and `span.id` into log records, enabling the UI to correlate log lines directly with trace spans. Covered in depth in L06.

**Data dictionary**
New Relic's official reference listing all default event types and their default attributes, at `docs.newrelic.com/attribute-dictionary`. Your first stop when you need to know the exact attribute name for something.

**Schema-on-write**
NRDB's approach to data structure: there is no predefined schema. Attribute names and types are inferred from what is actually written. You can add new attributes at any time without a migration.

---

## Going deeper

**Immediate next steps:**

1. **Read the data dictionary** for the event types you queried in the workflow above. `docs.newrelic.com/attribute-dictionary` — search for `Transaction` and browse every attribute. This is the most efficient way to discover what is available before you need it.

2. **Query the `Metric` type** directly. Run `FROM Metric SELECT uniques(metricName) LIMIT 50 SINCE 1 hour ago` to see every metric name being ingested into your account. This is the fastest way to discover what your OTel or infrastructure agents are actually sending.

3. **Explore the ingest pipeline docs** if you want to understand what happens between your agent emitting data and it appearing in NRDB — the pipeline control docs cover parsing, enrichment, and filtering at ingest.

4. **Try the Events to Metrics service** (`docs.newrelic.com/docs/data-apis/convert-to-metrics/`). Once you understand why metrics are cheaper than raw events for long-term trends, you may want to create metric roll-ups from high-volume event streams. This is an intermediate topic but worth knowing exists.

**Bridge to L04 (NRQL):**

Now that you know every signal is a row of attributes in NRDB, the next question is: how do you ask precise questions of those rows? L04 is entirely about NRQL — the SELECT language that powers every chart, dashboard, and alert in the platform. With the MELT model in your head, NRQL will feel like a natural extension: you already know the nouns (`FROM Transaction`, `FROM Metric`), and L04 teaches you all the verbs.

---

_Sources consulted while writing this lesson:_
- [New Relic data types: MELT documentation](https://docs.newrelic.com/docs/data-apis/understand-data/new-relic-data-types/)
- [Metric data structure](https://docs.newrelic.com/docs/data-apis/understand-data/metric-data/metric-data-type/)
- [Query the Metric data type](https://docs.newrelic.com/docs/data-apis/understand-data/metric-data/query-metric-data-type/)
- [Events reported by APM](https://docs.newrelic.com/docs/data-apis/understand-data/event-data/events-reported-apm/)
- [Default infrastructure monitoring data](https://docs.newrelic.com/docs/infrastructure/manage-your-data/data-instrumentation/default-infrastructure-events)
- [Span attributes in distributed tracing](https://docs.newrelic.com/docs/distributed-tracing/ui-data/span-attributes/)
- [New Relic attribute dictionary](https://docs.newrelic.com/attribute-dictionary/)
- [Use dimensional metrics to query infrastructure](https://docs.newrelic.com/docs/nrql/using-nrql/query-infrastructure-dimensional-metrics-nrql/)
