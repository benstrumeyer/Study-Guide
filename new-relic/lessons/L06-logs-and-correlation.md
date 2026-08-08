# Log Management and Logs-in-Context
> **Correlated logs, not collected logs**: Wire logs to traces and entities so every incident ends at the exact line that explains it.

**Tier:** Intermediate  ·  **Lesson handle:** Forward logs from one service, confirm they're correlated (open a trace and jump to its logs, or filter logs by `trace.id`), and write a debugging walkthrough that starts at a latency spike and ends at the exact log line explaining it.

---

## Intuition

Picture a busy emergency room. When a patient arrives, the triage nurse stamps their wristband with a unique visit ID. Every doctor, lab technician, and pharmacist who touches that patient writes notes in the same chart, referenced by that ID. At the end of the shift, the attending physician can read the entire story of the visit in chronological order — from intake vitals to the final prescription — without hunting through three separate filing rooms.

Now picture a software system where logs have no wristband. A latency spike fires at 14:23:07. You open your APM chart, see a slow transaction, then switch to your log aggregator, paste in a rough timestamp range, and start grepping. Maybe the relevant log is there. Maybe it's on a different service. Maybe the timestamp is slightly off because the clocks skew by 200ms. You are the doctor hunting through three filing rooms in the dark.

**Logs-in-context is the wristband.** Every log line your application emits while handling a request gets stamped with the same `trace.id` and `span.id` that New Relic's distributed tracing already assigned to that request. The log line and the trace span are now the same record from two different angles. When you open a slow trace in New Relic, there is a "Logs" tab. You click it. The logs for that exact span are already there.

This lesson is about setting up that stamp, confirming it works, and then practicing the investigation workflow that makes it feel inevitable.

---

## What's Actually Happening

### The three moving parts

Logs-in-context requires three things to line up simultaneously:

**1. Log decoration** — your APM agent (or OpenTelemetry SDK) intercepts your logging framework at the library level and injects metadata fields into each log record before it is written anywhere. The fields are:

- `trace.id` — the same W3C-compatible trace ID that appears on every span in the current distributed trace
- `span.id` — the specific span ID for the code currently executing when this log line fires
- `entity.guid` — the New Relic entity identifier for this service (a stable, globally unique string)
- `entity.name` — the human-readable service name
- `hostname` — the machine or pod that emitted the log

These are injected as structured fields in JSON logging or, for text-format loggers, appended as a compact token called `NR-LINKING`:

```
NR-LINKING|<entity.guid>|<hostname>|<trace.id>|<span.id>|<entity.name>|
```

New Relic's log ingest pipeline parses this token on arrival and promotes its contents to top-level attributes, so the querying experience is identical regardless of whether you used JSON or text format.

Once parsed, that log line is a `Log` row with the same correlation fields a `Span` carries — this is the whole trick:

```json
{
  "eventType": "Log",
  "timestamp": 1749825607841,
  "message": "slow query detected: SELECT * FROM orders WHERE customer_id = 8821 took 4498ms",
  "level": "WARN",
  "trace.id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span.id": "00f067aa0ba902b7",
  "entity.guid": "MzYxMDzY2fEFQTXxBUFBMSUNBVElPTnw0NTY3",
  "entity.name": "order-service",
  "hostname": "order-prod-03"
}
```

*Same `trace.id` and `span.id` as the span it explains — the UI join is a plain `WHERE` clause.*

**2. Log forwarding** — the decorated log records need to physically arrive in NRDB. There are several paths:

- **APM agent built-in forwarder (default on modern agents):** The agent itself batches log records and ships them to New Relic's Log API over HTTPS. No third-party shipper is needed. This is the zero-config path for most teams.
- **Infrastructure agent log forwarding:** The New Relic infrastructure agent (`newrelic-infra`) can tail log files on disk. Useful when the application cannot be modified or when the APM agent is not installed.
- **Fluent Bit / Fluentd plugin:** Lightweight file-based tail with the New Relic output plugin. Common in Kubernetes where a DaemonSet tails stdout/stderr from every pod.
- **OTLP (OpenTelemetry Protocol):** The OpenTelemetry Collector's `otlp` exporter can send logs directly to New Relic's OTLP endpoint. This is the recommended path for teams already using OTel SDKs, because the same SDK that instruments traces can also capture log records — and it already has `trace.id` and `span.id` in scope.
- **Log API (direct HTTP):** POST newline-delimited JSON to `https://log-api.newrelic.com/log/v1` with your License Key. Useful for scripts or custom shippers.

**3. Correlation in NRDB** — once both traces and logs are in NRDB with matching `trace.id` values, New Relic's UI joins them at query time. No ETL job, no pre-join pipeline. The Logs tab on a trace detail page is executing something equivalent to:

```sql
FROM Log SELECT * WHERE trace.id = '<this trace id>' SINCE 30 minutes ago
```

and displaying the results inline. Because logs and spans share the same `trace.id` field, any NRQL query you can write against `Span` you can mirror against `Log`.

### What the APM agent actually does

When the agent initializes, it detects which logging library your application imported (Log4j, Logback, Winston, structlog, Serilog, etc.) and installs an appender or handler into that library's handler chain. The appender runs synchronously before each log record is handed off to the configured sink (console, file, etc.). It reads the current transaction context from the agent's thread-local state, copies `trace.id` and `span.id` into the record, and lets the record continue normally. The forwarding side is a separate async buffer that drains to New Relic's Log API in the background.

This is why you generally do not need to change your application code at all — the agent instruments the logging library the same way it instruments HTTP clients or database calls.

### The entity model connection

`entity.guid` on a log record is the bridge to the Entity model introduced in L02. When New Relic sees a log with a known `entity.guid`, it links that log to the entity's summary page. This is why the "Logs" tab appears directly on your service's APM summary — the platform is filtering `FROM Log WHERE entity.guid = '<this entity>'` in the background.

---

## The Workflow (copy this)

This procedure uses a Node.js service as the running example, but the steps translate directly to Java, Python, .NET, Ruby, Go, and PHP. The agent-specific configuration details differ; the conceptual flow does not.

### Step 1 — Verify your agent version supports automatic logs-in-context

Open **APM → [your service] → Settings → Agent** in the New Relic UI, or check your dependency manifest. Automatic log forwarding (decoration + forwarding in one) became the default on:

- Node.js agent ≥ 8.11.0
- Java agent ≥ 7.6.0
- Python agent ≥ 7.12.0.176
- .NET agent ≥ 9.7.0
- Ruby agent ≥ 8.6.0
- Go agent ≥ 3.15.0
- PHP agent ≥ 10.1.0

If you are below these versions, update the agent. Check the current docs for exact minimum versions — these numbers do shift with patch releases.

### Step 2 — Check that automatic logging is enabled (it usually already is)

In your APM agent configuration file or environment variables, look for the logging section. For Node.js (`newrelic.js`):

```js
// newrelic.js
exports.config = {
  app_name: ['order-service'],
  license_key: process.env.NEW_RELIC_LICENSE_KEY,
  logging: {
    level: 'info',
  },
  application_logging: {
    enabled: true,           // master switch
    forwarding: {
      enabled: true,         // ships logs to New Relic
      max_samples_stored: 10000,
    },
    local_decorating: {
      enabled: false,        // only needed if you use a third-party forwarder
    },
    metrics: {
      enabled: true,         // log-level counts visible in APM summary
    },
  },
};
```

For Java with Logback, the equivalent properties are `newrelic.config.application_logging.enabled=true` and `newrelic.config.application_logging.forwarding.enabled=true`. For all agents, environment variables mirror the config keys with underscores (e.g., `NEW_RELIC_APPLICATION_LOGGING_ENABLED=true`).

If you have `forwarding.enabled=true`, you do not need a separate log shipper. The agent is your shipper. Disable any duplicate shippers to avoid double-counting your log ingest (which costs money).

### Step 3 — Confirm logs are flowing

Deploy or restart your service with the updated configuration. Generate some traffic (run your integration test suite, or hit the service a few times manually). Then:

1. Go to **Logs** in the New Relic left nav.
2. In the search bar, type: `entity.name:"order-service"` (substitute your service name).
3. Set the time picker to "Last 30 minutes."
4. You should see log records. Click one. In the attribute panel on the right, verify that `trace.id` and `span.id` are present and non-empty.

If `trace.id` is absent, the log fired outside of a New Relic transaction context (for example, during app startup). Logs emitted during request handling should always carry the trace ID. Logs from initialization code do not, because no transaction exists yet — this is expected.

### Step 4 — Open a trace and pivot to its logs

1. Go to **APM → [your service] → Distributed tracing**.
2. Find a recent trace — filter by "Errors" or sort by duration to find an interesting one.
3. Click into the trace waterfall.
4. In the trace detail panel, click the **Logs** tab.

You will see every log line emitted by every span in this trace, sorted by timestamp, across all services. If your checkout service called a payment service and both have logs-in-context enabled, you see both services' logs here, interleaved in the order they happened.

This is the payoff. You have not left the trace view. You have not typed a timestamp into a separate log tool.

### Step 5 — Filter logs by `trace.id` in NRQL

Copy the `trace.id` value from the trace detail page (it's in the trace header). Then open the NRQL query builder and run:

```sql
FROM Log
SELECT timestamp, message, span.id, service.name
WHERE trace.id = '1a2b3c4d5e6f7890abcdef1234567890'
ORDER BY timestamp ASC
SINCE 1 hour ago
```

This returns exactly the logs for one request, in time order, across all participating services. You can extend this pattern to find every trace that produced a particular log pattern:

```sql
FROM Log
SELECT uniques(trace.id)
WHERE message LIKE '%payment_gateway_timeout%'
SINCE 1 hour ago
```

Then feed one of those `trace.id` values back into the Distributed Tracing UI to see the full trace for a request that hit that error.

### Step 6 — Write a parsing rule for structured fields (optional but recommended)

If your logs contain structured data embedded in the `message` field (common with frameworks that stringify JSON inside a text log line), create a parsing rule to promote those fields to top-level attributes:

1. Go to **Logs → Manage data → Parsing**.
2. Click **Create parsing rule**.
3. Name it (e.g., "order-service JSON body").
4. Set the field to parse: `message`.
5. Add a NRQL filter to scope it: `entity.name = 'order-service'`.
6. Use a Grok pattern or a JSON built-in to extract fields. New Relic supports Grok, Logstash-style patterns, and a built-in JSON extractor.

After parsing, a log line like:

```
INFO {"order_id": "ord_8821", "customer_id": "cus_4402", "amount_cents": 4999, "duration_ms": 843}
```

becomes a log record with `order_id`, `customer_id`, `amount_cents`, and `duration_ms` as queryable attributes. You can then run:

```sql
FROM Log
SELECT average(duration_ms), percentile(duration_ms, 95)
WHERE entity.name = 'order-service'
FACET customer_id
SINCE 1 day ago
```

This turns your logs into an ad-hoc metrics source — a powerful capability that L03 (the MELT data model) foreshadowed.

---

## Produce the Artifact

Work through this debugging walkthrough on your own service. Write down each step as you go; the act of narrating what you see is the learning.

### The scenario

Your team's latency alert fires at 14:23 UTC. The p95 response time for `POST /orders` has jumped from 180ms to 1,400ms. You have five minutes before the on-call rotation escalates.

### The walkthrough (fill in the blanks with your real findings)

**Step A — Find the spike on the chart**

Go to **APM → [your service] → Summary**. The throughput and response time chart is front and center. Find the spike at 14:23. Note: `____________` (what you see — a step change? a gradual rise? only certain error codes?).

**Step B — Pivot to a slow trace**

Click the spike region on the chart. New Relic will filter the transaction list to that time window. Sort by duration descending. Click the slowest trace. Note the trace duration: `____________` ms. Note the slowest span in the waterfall: `____________` (service name + operation name).

**Step C — Examine the slow span**

Click the slow span in the waterfall. In the attribute panel, find:
- `db.statement` or `http.url` (what external call was made): `____________`
- `duration.ms`: `____________`
- `span.id`: `____________` (copy this)

**Step D — Jump to logs for this trace**

Click the **Logs** tab in the trace detail panel. You see `____________` log lines for this trace.

Scan the log lines around the time of the slow span. Look for WARN or ERROR level entries, or any message containing words like "timeout", "retry", "circuit", "fallback". Note what you find: `____________`.

**Step E — Confirm in NRQL**

Open the query builder. Run:

```sql
FROM Log
SELECT timestamp, level, message, span.id
WHERE trace.id = '<paste your trace.id here>'
ORDER BY timestamp ASC
SINCE 2 hours ago
```

Find the log line that corresponds to the slow span (match `span.id`). The `message` field of that line is your answer. Fill in: `____________`.

**Step F — State the root cause**

Based on what the log line says, write a one-sentence root cause: `____________`.

This is the artifact. A narrative that starts at a chart and ends at a single log line, with every intermediate step documented. Keep it. When you write an incident postmortem, this is the section that gets copied almost verbatim.

---

## Pitfalls

### Pitfall 1: Duplicate log ingest

**Symptom:** You see every log line twice in the Logs UI. Your monthly ingest bill is double what you expected.

**Cause:** The APM agent is forwarding logs AND you also have a Fluent Bit DaemonSet or Fluentd shipper tailing the same log files.

**Fix:** Pick one forwarding path. If the APM agent is forwarding (the zero-config default), disable the external shipper for that service. If you have a centralized shipping infrastructure you want to control, set `application_logging.forwarding.enabled=false` in the agent config and let your external shipper handle delivery. Use `application_logging.local_decorating.enabled=true` so the agent still decorates logs with `trace.id` and `span.id` without forwarding them — then your external shipper ships the decorated logs.

### Pitfall 2: `trace.id` is missing from log records

**Symptom:** Logs arrive in New Relic but the `trace.id` attribute is absent or blank. The Logs tab on a trace is empty.

**Cause (a):** The log is fired from a thread or async context that the agent did not propagate its context into. In async frameworks (Node.js async/await, Python asyncio, Java virtual threads), the agent must be configured to propagate context through async boundaries — most modern agents do this automatically, but check your agent's async propagation docs.

**Cause (b):** The log fires before the agent has fully initialized (during application startup). Normal — no fix needed. Startup logs rarely matter for request-time debugging.

**Cause (c):** Distributed tracing is disabled in the agent config. Verify `distributed_tracing.enabled=true`.

**Cause (d):** You are using a logging library that the agent does not instrument (rare but possible with custom or very new libraries). Switch to a supported library or use manual API calls to inject context.

### Pitfall 3: NR-LINKING token appears literally in production logs

**Symptom:** Your log files on disk (or in stdout) contain ugly strings like `NR-LINKING|abc123|...` appended to every message.

**Cause:** `local_decorating.enabled=true` is set. This mode is designed for cases where a third-party shipper reads log files — the token is how New Relic extracts the metadata from plain-text files. If you use the agent's built-in forwarder, the metadata is injected as proper structured fields and the token never appears in file output.

**Fix:** If you want clean log files, use the built-in forwarder (`forwarding.enabled=true`) and set `local_decorating.enabled=false`. The NR-LINKING token is only useful for the file-tail-shipper scenario.

### Pitfall 4: Parsing rules match too broadly and cause unexpected mutations

**Symptom:** A parsing rule intended for one service is also transforming logs from other services, overwriting a field name that means something different in that other service.

**Cause:** The NRQL `WHERE` clause on the parsing rule was too general (e.g., just `level = 'INFO'` instead of `entity.name = 'order-service' AND level = 'INFO'`).

**Fix:** Always scope parsing rules to a specific entity or log attribute combination. Use the "Test against a sample log" feature in the Parsing UI before saving a rule — it shows you exactly which existing log records match the filter, so you can see if the rule is too broad before it goes live.

### Pitfall 5: Log obfuscation and debugging conflict

**Symptom:** You need to debug a customer-facing issue but the log lines that would explain it have their key fields masked with `XXXXXXXX`.

**Cause:** An obfuscation rule (intentionally set up to protect PII) is masking fields that are also needed for debugging.

**Fix:** Design obfuscation rules to target specific attribute names (e.g., the `credit_card` attribute) rather than broad regex over `message`. Mask values, not the attribute names. When designing obfuscation rules, distinguish between MASK (irreversible — replaces with X's, good for credit card numbers, SSNs) and HASH (reversible with the original plaintext — good for email addresses or user IDs where you may need to correlate later using the hash). Always have the security and on-call teams agree on which fields are truly PII before applying MASK rules that could blind incident response.

### Pitfall 6: Log volume causing cost surprise

**Symptom:** After enabling log forwarding, your New Relic bill increases more than expected.

**Cause:** Verbose DEBUG or TRACE level logs that were previously written only to a local file are now being forwarded at full volume.

**Fix:** Configure the minimum log level forwarded by the agent. In most agents this is separate from the minimum level written locally. A common pattern: write DEBUG locally (for developer use), but only forward INFO and above to New Relic. In Node.js:

```js
application_logging: {
  forwarding: {
    enabled: true,
    max_samples_stored: 10000,
  },
},
// Set your logger's own level — the agent respects it
```

For more surgical control, use New Relic's **Drop rules** (under Logs → Manage data → Drop filters) to discard specific log patterns after they arrive but before they are stored. Drop rules reduce storage cost but not ingest cost — the data still crosses the wire. Log-level filtering at the agent is cheaper.

---

## Terms Used

**Logs-in-context**
The feature that correlates log records with APM traces and entities by injecting shared identifiers (`trace.id`, `span.id`, `entity.guid`) into each log record at emit time. Enables pivoting from a trace span directly to its logs without a separate query.

**Log decoration**
The act of adding New Relic metadata fields to a log record. Decoration happens in-process, at the logging library layer, before the record reaches any sink. Decoration without forwarding produces decorated files that a separate shipper can tail.

**Log forwarding**
The act of physically shipping log records to New Relic's Log API. Can be performed by the APM agent (built-in, zero-config), the infrastructure agent (file tail), Fluent Bit/Fluentd, the OTel Collector, or direct HTTP POST.

**NR-LINKING token**
A compact encoded string appended to plain-text log lines when `local_decorating` mode is active. Format: `NR-LINKING|{entity.guid}|{hostname}|{trace.id}|{span.id}|{entity.name}|`. New Relic's ingest pipeline parses this token and promotes its fields to top-level log attributes. Not visible in the Logs UI after parsing.

**`trace.id`**
A 32-character hexadecimal string that identifies one end-to-end distributed trace. Every span in the trace shares the same `trace.id`. When a log record carries this field, it can be joined to the corresponding trace in NRDB.

**`span.id`**
A 16-character hexadecimal string that identifies one specific span within a trace. Provides finer-grained correlation — you can match a log line to the exact operation (a specific database call, a specific HTTP request) that produced it.

**`entity.guid`**
A globally unique identifier for an entity in the New Relic entity model. A stable string that persists across deployments. When present on a log record, the Logs UI links that record to the entity's summary page and makes it appear on the entity's Logs tab.

**Parsing rule**
A server-side rule that extracts structured attributes from an existing log field (typically `message`) using Grok, JSON, or regex patterns. Parsing rules run on ingest and produce new queryable attributes without modifying the raw log.

**Obfuscation rule**
A server-side rule that replaces sensitive values in log attributes before storage. Supports MASK (replace with X's — irreversible) and HASH (replace with SHA-256 hash — reversible with the original value). Configured under Logs → Manage data → Obfuscation.

**Drop rule (Drop filter)**
A server-side rule that discards log records matching a NRQL filter before they are stored in NRDB. Reduces storage cost. Does not reduce ingest cost (bytes still cross the wire).

**Local decorating**
An agent mode where log records are decorated with the NR-LINKING token and written to the local file/stdout, but not forwarded by the agent. Used when a separate shipper handles delivery.

**OTLP log export**
Sending log records over the OpenTelemetry Protocol to New Relic's OTLP endpoint (`otlp.nr-data.net:4318`). The OTel SDK captures log records with trace context already attached (because the SDK manages both), making this path naturally produce logs-in-context without additional agent instrumentation.

---

## Going Deeper

### What to study next

**Log parsing depth:** The built-in Grok patterns cover the most common log formats (Apache, nginx, JSON, syslog). For custom formats, learn the Grok syntax — it is a named-capture extension of regex that New Relic (and the Elastic stack) share. The New Relic docs have a Grok pattern library.

**Query-time parsing:** New Relic also offers parsing that runs at query time rather than at ingest. This lets you try out attribute extraction without committing to a permanent rule and without incurring the re-parse cost of changing ingest rules. Useful for one-off investigations.

**Log drop rules vs. sampling:** If log volume is a cost problem, understand the difference between dropping records at the New Relic ingest boundary (drop rules) and sampling before they leave your service (agent-level sampling or an OTel Collector sampling processor). The latter is cheaper because bytes never cross the wire.

**Infrastructure agent log tailing:** If you have services without APM agents (scripts, legacy batch jobs, third-party software), the infrastructure agent can tail log files from disk. Study the `logging.d/` configuration directory and how to add custom attributes (like `service.name`) to file-tailed logs so they still appear on the right entity.

**OpenTelemetry log bridge:** The OTel specification defines a "log bridge" API that intercepts records from existing logging frameworks (Log4j, SLF4J, Python logging, etc.) and re-emits them as OTel log records with trace context attached. If your organization is moving toward OTel, this is the long-term path — it keeps logs-in-context working without depending on a New Relic-specific agent.

### Bridge to the next rung

L07 covers **Dashboards That Answer Real Questions** — turning NRQL fluency into diagnostic tools that humans actually use. The NRQL you have practiced against `Log` events in this lesson (faceting by `customer_id`, computing `average(duration_ms)` from parsed log fields) applies directly: a dashboard is nothing more than saved NRQL queries arranged around a specific question. The skill that makes dashboards useful is deciding what question to start with — which is a design problem, not a technical one.
