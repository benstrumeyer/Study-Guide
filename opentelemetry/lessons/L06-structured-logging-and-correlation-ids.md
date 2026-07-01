# Structured Logging & Correlation IDs

> **The pivot move**: Stamping `trace_id` and `span_id` onto every log record turns three disconnected tools into one correlated investigation — and it only works if the logs were structured in the first place.

**Tier:** Intermediate  ·  **Lesson handle:** Convert five free-text log statements into structured records, define the standard field set every log should carry (including `trace_id`, `span_id`, and a correlation ID), and write a before/after showing one debugging pivot from a slow span to its correlated logs.

---

## Intuition

Imagine you work in a library — but this library was built in two different eras.

The old wing was built before the catalog existed. Books arrived and someone shelved them by feel, spine-out, in rough chronological order of acquisition. There is no index. If you know the exact title and roughly when it came in, you can find it. If you want everything about a topic, or everything by a certain author, or everything tagged "database internals," you walk the shelves, pull books at random, squint at the spine, and hope. For a small collection it's fine. For ten million volumes, it's a room of loose papers you can only skim.

The new wing was built catalog-first. Every book that arrives gets a card filed under: title, author, subject, acquisition date, call number, edition, language, shelf location. You can ask: "Find me all books about database internals in English published after 2018 that are currently on loan." The catalog executes the query. You walk to the shelf knowing exactly what you'll find.

Free-text logs are the old wing. You write `log.info("User 4421 placed order 9988 for $142.50 and it failed")` and that sentence lives in a stream of millions of similar sentences. You can grep for it if you know what string to look for. You cannot aggregate across it, cannot group by user, cannot count failures by order value range, cannot join it against anything. At 3 a.m. while a production incident is live and a million lines are scrolling, you are walking the shelves blind.

Structured logs are the new wing. The same event becomes fields: `user_id: 4421`, `order_id: 9988`, `amount_usd: 142.50`, `outcome: failure`. Now a backend can index those fields. A query engine can group by `outcome`, bucket by `amount_usd`, filter to a single `user_id`. You arrive at the answer in seconds instead of minutes. And more importantly — when OTel stamps `trace_id` and `span_id` onto every record — you can cross-reference: from a slow span in the trace waterfall, click straight to the exact log lines that span produced. Not "logs from that service around that time" — the exact lines, with no guesswork. That is the catalog lookup.

The rule is simple enough to tattoo on the inside of your wrist: **variable data goes in fields, never interpolated into the message string**. The message is a static template, the label on the shelf. The fields are the metadata that make the book findable.

---

## What's actually happening

### Free-text logs: why they fail at scale

A free-text log line is a string. It is, at best, greppable. Given a known pattern — an exact error message, a UUID you already have — you can find it with `grep` or a full-text search index. But the moment you want to _aggregate_, you're stuck. How many requests failed for user 4421 this hour? What is the p95 time for order placement? Which tenant produced the most errors today? None of those questions are answerable from free text without either parsing the string at query time (fragile, slow, expensive) or giving up.

The other failure mode is interpolation. When you write:

```
log.info(f"Processing order {order_id} for user {user_id}: amount={amount}")
```

`order_id` and `user_id` are now glued into the message string. They are not fields. If you change the message wording slightly across services, or across versions of the same service, your grep breaks. Your dashboards break. The data is in the string, but it is not accessible as data.

At low volume, free-text logs are fine. They are human-readable, quick to write, and cheap to search. This is why so many codebases are full of them — they work until they don't, and the moment they stop working is always during an incident when the cost of them is maximized.

### Structured logging: the one rule

Structured logging is not a framework or a protocol. It is one rule applied consistently: **emit log records as key-value pairs, with variable data in fields**. The message field (often `event` or `message`) should be a static or near-static string that categorizes the event. The variable parts — IDs, amounts, durations, statuses, hostnames — belong in named fields alongside it.

In JSON form, the structured version of the order failure looks like this:

```json
{
  "timestamp": "2026-06-15T03:12:44.221Z",
  "level": "error",
  "event": "order.placement.failed",
  "user_id": "4421",
  "order_id": "9988",
  "amount_usd": 142.50,
  "failure_reason": "payment_gateway_timeout",
  "service.name": "order-service",
  "environment": "production"
}
```

Now a backend can index `user_id`, `order_id`, `failure_reason`. You can group by `failure_reason`, filter to a `user_id`, aggregate `amount_usd`. The event is a clean string that names the category of thing that happened. The variable context is in the fields where it can be used as data.

Most modern logging libraries support structured output natively. Python's `structlog`, Java's Logback with a JSON encoder, Node's `pino`, Go's `zap` or `slog` — all of them let you pass extra key-value context alongside the message. The migration is usually not a rewrite. It is changing how you call your existing logger.

### Trace–log correlation: the decisive move

Structured logs are a significant upgrade over free text. But they are still a third disconnected tool alongside your metrics and your traces. You might have a span showing that `order-service` took 4.2 seconds on a particular request. You have logs from `order-service`. But which logs belong to that specific request? Without correlation, you are back to timestamp guessing: "the span ran from 03:12:40 to 03:12:44, let me look at logs from that service in that time range." That is imprecise. Under load, a service processes hundreds of requests concurrently. The logs are interleaved. Timestamp filtering gives you all of them, not just yours.

The OTel move is simple and decisive: at the moment you emit any log record, look at the active span context and stamp the `trace_id` and `span_id` onto the record as fields.

```json
{
  "timestamp": "2026-06-15T03:12:44.221Z",
  "level": "error",
  "event": "order.placement.failed",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "user_id": "4421",
  "order_id": "9988",
  "failure_reason": "payment_gateway_timeout",
  "service.name": "order-service"
}
```

Now you have a direct join key. When you are looking at the slow span in the trace waterfall and you want to know what happened, your backend can execute: "give me all logs where `trace_id = 4bf92f3577b34da6a3ce929d0e0e4736` and `span_id = 00f067aa0ba902b7`." You get back exactly the lines that span produced. Not the lines from that service in that time window. Exactly that span's lines.

The reverse pivot works too. When you see a suspicious log — an error, an anomaly — you can follow `trace_id` to the full trace for that request and see the entire call tree: how long each operation took, what services were involved, where the latency concentrated. This is what Rung 2 described as the difference between three disconnected tools and one correlated investigation. Metrics say something is wrong. A trace says where. A correlated log says what exactly, right next to the span that called it.

### Where the trace context comes from

You do not need to read the trace context yourself or pass it around manually. OTel's context system (Rung 4 and Rung 5) maintains the active span for every thread or async task. When you call your logging library, you (or OTel's logging bridge) read `trace_id` and `span_id` from the active span at that moment and inject them into the record. This is automatic once the bridge is wired up. You write your log statement the same way you always have; the fields appear.

If you are instrumenting from scratch, you can also inject them manually — read `tracer.current_span()`, extract the span context, and pass `trace_id` and `span_id` as fields to your logger. This is useful in languages or frameworks where the bridge is not yet mature.

### Correlation IDs more broadly

`trace_id` and `span_id` are the OTel-native correlation fields. But they are not the only IDs that matter. A production investigation often needs to answer:

- "Show me everything that happened for this one HTTP request" — that is what `trace_id` is for.
- "Show me everything for tenant XYZ over the last hour" — that requires a `tenant_id` field.
- "Show me everything in this user session" — that requires a `session_id` field.
- "Show me everything triggered by this background job run" — that requires a `job_run_id` or `correlation_id` field.

The pattern is the same: these identifiers must be **structured fields** on every log record where they are relevant, not interpolated into the message. And they must be consistent — the same field name across every service — so a query engine can join across service boundaries.

OTel's `Baggage` mechanism (introduced at Rung 4) can propagate application-level identifiers like `tenant_id` automatically across service hops, so a downstream service can read them from context and add them to its logs without the caller threading them explicitly. This is convenient but has cost and security tradeoffs worth understanding before adopting it widely.

The mental model: a fully correlated log record is like a library card entry that says not just which shelf the book is on, but which library it came from, who requested it, what collection it belongs to, and the exact call sequence that led to the request. Every field is a dimension you can filter or group by later.

### The OTel logs bridge

One concern teams raise when adopting structured logging is: "Do we have to rewrite every log statement?" The answer, with OTel's approach, is no. The **logs bridge** is a connector that routes your existing logging framework's output through the OTel pipeline. You keep Python's standard `logging`, or Java's SLF4J/Logback, or Node's `winston` — whatever you have. The bridge intercepts the records those frameworks produce and does two things: converts them to OTel's log data model, and injects the active trace context (trace_id, span_id) onto each record before shipping them downstream.

This means adoption is incremental. In phase one, you wire the bridge and your existing logs — however unstructured — start flowing through the OTel Collector alongside your traces and metrics, and they automatically carry `trace_id` and `span_id`. In phase two, you migrate log statements from free-text to structured key-value as you touch that code for other reasons. The two improvements are decoupled.

The caveat: if your logs are still free-text, you get trace correlation (the IDs are there as fields) but not field-level queryability (because your domain data is still buried in the message string). Both improvements are worth doing; the bridge just lets you sequence them without a big-bang rewrite.

### What a standard log record looks like

When you define the field set for your service's logs, you are making a commitment that shapes how findable your logs will be during incidents. A minimal standard field set includes:

| Field | Purpose |
|---|---|
| `timestamp` | When the event happened, at millisecond or nanosecond precision, in UTC |
| `level` | Severity (trace, debug, info, warn, error, fatal) |
| `event` (or `message`) | A static or near-static string naming the category of event |
| `service.name` | Which service emitted this record — the same value as the OTel resource attribute |
| `trace_id` | The active trace ID, for cross-signal correlation |
| `span_id` | The active span ID, for pinning the log to an exact operation |
| `request_id` | A per-request correlation ID, often set at the gateway and propagated inbound |
| `tenant_id` | If multi-tenant, which tenant's context this event belongs to |
| domain fields | `user_id`, `order_id`, `payment_id`, `duration_ms`, etc. — event-specific context |

`service.name` deserves particular emphasis. It is the same attribute that lives on the OTel Resource (introduced in Rung 5). When it is consistent across your logs, traces, and metrics, a backend can pivot across all three signals for a given service without any manual configuration. When it is inconsistent — `order-svc` in one signal, `order_service` in another — that pivot breaks silently.

### An unstructured, uncorrelated log in practice

An unstructured log with no trace context is not just inconvenient. In practice, at scale, it is a log you will never find when it matters. The evidence it carries — the exact error detail, the specific ID, the millisecond timing — will exist in your log storage and be completely invisible to you under incident pressure, because you cannot query for it precisely. It will sit in the haystack while you guess needles.

This is not a theoretical concern. It is the most common failure mode in observability: teams instrument traces well, set up dashboards, and then discover at 3 a.m. that their logs are uncorrelated free-text blobs and the trace waterfall stops at the service boundary because no one stamped the IDs. The trace says "something was slow here." The logs say nothing useful because there is no join key.

---

## The workflow (copy this)

This workflow takes you from a codebase with free-text, uncorrelated logs to one with structured, correlated records and a verified pivot.

**Step 1: Audit five representative log statements.**
Pick five log statements from different call sites: one at a service entry point, one from a database call, one from an external API call, one from a business-logic branch, one from an error handler. Write them down exactly as they are now.

**Step 2: Identify what is interpolated into the message string.**
For each statement, circle every variable — every ID, status, amount, duration, hostname, flag — that is currently baked into the string. These are the fields you need to extract.

**Step 3: Rewrite each statement as a structured call.**
Keep the message as a static category label. Move every variable into a named field alongside it. If your logging library supports keyword arguments, use them. If it supports a context dictionary, pass one. The variable data must be a separate field, not part of the string.

**Step 4: Define and document your standard field set.**
Write a short spec (even a code comment or a team wiki page) that names the fields every log record in your service must carry: `timestamp`, `level`, `event`, `service.name`, `trace_id`, `span_id`, `request_id`, and whichever domain IDs your service handles. This becomes the contract other teams can rely on.

**Step 5: Wire the OTel logging bridge.**
Follow your language's OTel logging documentation to connect your logging framework to the OTel SDK. Once wired, `trace_id` and `span_id` will be injected automatically from the active span context onto every record. Emit a test log inside a manually started span and confirm the fields appear in the output.

**Step 6: Verify the pivot.**
Using your backend's log query interface, take a specific `trace_id` from a recent trace and run the query: "all logs where `trace_id = <that value>`." Confirm you get back the exact log lines from that request and no others. Then go to the trace waterfall for the same `trace_id` and confirm the backend surfaces the correlated logs alongside the span. This is the artifact: a working pivot from span to log and back.

**Step 7: Establish PII awareness before you ship.**
Before you make the new structured logs the default, walk through each field set and mark any field that could carry personal data: email addresses, full names, raw query strings containing user input. Note these for Collector-level redaction (covered in Rung 7) rather than removing the fields entirely. Removing context in the name of safety tends to make incidents harder to diagnose; the right answer is redaction at the pipeline level, not at the source.

---

## Produce the artifact

### Part 1: Before/after structured-log conversion (five statements)

```
STATEMENT 1 — Service entry point
---------------------------------------------------------
BEFORE (free text):
  log.info(f"Received request from {user_id} for {resource}: method={method}")

AFTER (structured):
  log.info(
    "request.received",
    user_id=user_id,
    resource=resource,
    http_method=method,
  )

---------------------------------------------------------
STATEMENT 2 — Database call
---------------------------------------------------------
BEFORE (free text):
  log.debug(f"Running query {query_name} for tenant {tenant_id}, rows={row_count}")

AFTER (structured):
  log.debug(
    "db.query.completed",
    db_query_name=query_name,
    tenant_id=tenant_id,
    db_row_count=row_count,
  )

---------------------------------------------------------
STATEMENT 3 — External API call
---------------------------------------------------------
BEFORE (free text):
  log.info(f"Payment gateway responded: status={status}, duration={elapsed}ms")

AFTER (structured):
  log.info(
    "payment.gateway.response",
    payment_gateway_status=status,
    duration_ms=elapsed,
  )

---------------------------------------------------------
STATEMENT 4 — Business-logic branch
---------------------------------------------------------
BEFORE (free text):
  log.warn(f"Order {order_id} flagged for manual review: score={risk_score}")

AFTER (structured):
  log.warning(
    "order.fraud_check.flagged",
    order_id=order_id,
    fraud_risk_score=risk_score,
  )

---------------------------------------------------------
STATEMENT 5 — Error handler
---------------------------------------------------------
BEFORE (free text):
  log.error(f"Failed to process order {order_id} for user {user_id}: {str(e)}")

AFTER (structured):
  log.error(
    "order.processing.failed",
    order_id=order_id,
    user_id=user_id,
    error_type=type(e).__name__,
    error_detail=str(e),
  )
```

### Part 2: Standard field-set spec

```
STANDARD LOG FIELD SET — <service-name>
=========================================
REQUIRED ON EVERY RECORD:
  timestamp       UTC ISO-8601, millisecond precision
  level           one of: trace | debug | info | warning | error | fatal
  event           static or near-static string naming the event category
                  format: <domain>.<noun>.<verb> (e.g. order.placement.failed)
  service.name    matches the OTel resource attribute — e.g. "order-service"
  trace_id        active OTel trace ID (injected by bridge; empty string if no span)
  span_id         active OTel span ID (injected by bridge; empty string if no span)

REQUIRED WHEN IN SCOPE:
  request_id      per-HTTP-request correlation ID, set at the gateway, propagated inbound
  tenant_id       the tenant context for multi-tenant requests
  user_id         the authenticated user, when handling a user action

DOMAIN FIELDS (event-specific, always in fields, never in message):
  order_id, payment_id, session_id, job_run_id, etc.
  duration_ms     any timing observation
  error_type      exception class name for error-level records
  error_detail    exception message — scrub before shipping if it may carry PII

DO NOT:
  - Interpolate any of the above into the "event" string
  - Add fields with unbounded cardinality as top-level keys
    (e.g. raw_query_string, full_url — keep those in traces)
  - Log PII in plaintext — flag for Collector-level redaction (see Rung 7)
```

### Part 3: Pivot walkthrough (before/after)

```
SCENARIO: Alert fires. "order-service p99 latency > 3s for the past 5 minutes."

--- BEFORE (free text, no correlation) ---

1. Open the trace waterfall. Find a representative slow trace.
   Span: order-service / POST /orders — 4.1 s
   No correlated logs linked. No log query possible from here.

2. Open the log tool separately. Search:
   service = "order-service"
   time range = [span.start - 30s, span.end + 30s]
   text contains "order"

   Result: 4,800 log lines from concurrent requests, interleaved.
   No way to know which lines came from this specific request.

3. Outcome: read lines manually, guess based on timestamps,
   find nothing conclusive. Escalate. The evidence was there
   the whole time — you just couldn't reach it.

--- AFTER (structured logs + OTel correlation) ---

1. Open the trace waterfall. Find the slow trace.
   trace_id = a3b4c5d6e7f8...
   Span: order-service / POST /orders — 4.1 s
   Backend surfaces: "8 correlated logs for this trace." Click.

2. Log query executed automatically:
   trace_id = "a3b4c5d6e7f8..."

   Result: exactly 8 records, in order:
     [info]  request.received          user_id=9912, resource=/orders
     [debug] db.query.completed        db_query_name=insert_order, duration_ms=12
     [debug] payment.gateway.response  payment_gateway_status=pending, duration_ms=3840
     [warn]  payment.gateway.slow      payment_gateway_status=pending, duration_ms=3840
     [error] payment.gateway.timeout   payment_gateway_status=timeout, duration_ms=3841
     [error] order.processing.failed   order_id=8821, error_type=GatewayTimeoutError
     [info]  request.completed         http_status=500, duration_ms=4101

3. The payment gateway took 3.84 s. Pivot: follow trace_id to
   the full trace. The gateway span shows it was called from
   order-service but the gateway-side span shows it never
   acknowledged. Root cause confirmed: gateway latency.
   Time to diagnosis: 90 seconds.
```

---

## Pitfalls

**Pitfall 1: Interpolating variable data into the message string**
The tell: your log lines read like sentences — `"User 4421 placed order 9988 for $142.50"` — and every line looks slightly different because the numbers change. Your backend's log aggregation shows each sentence as a unique event.
Fix: Make the message a static category name (`"order.placement.attempted"`) and move every variable into a named field. The message should be boring and consistent. The fields carry the information.

**Pitfall 2: Logging without active trace context, then wondering why correlation does not work**
The tell: your logs have `trace_id` and `span_id` fields but they are always empty, or the pivot from a span returns zero logs. This often happens in background threads, async callbacks, or scheduled jobs where the span context was not propagated.
Fix: Confirm the OTel logging bridge is wired correctly and that the code path that emits the log runs within an active span. For background jobs, start a root span explicitly so there is context to inject. Test by adding a log statement inside a known manual span and verifying the fields are populated.

**Pitfall 3: PII embedded in structured fields**
The tell: a security or privacy review surfaces that structured logs contain email addresses, phone numbers, raw user-supplied strings, or payment details as explicit fields, now indexed and retained for 90 days.
Fix: Do not log PII in plaintext. Flag the fields at instrumentation time (comment them or give them a naming convention like `_pii`) and configure Collector-level attribute redaction (covered in Rung 7) to mask or drop them before they reach the backend. The answer is not to remove the fields entirely — that degrades debuggability. The answer is pipeline-level redaction.

**Pitfall 4: Inconsistent field names across services**
The tell: `order-service` logs `user_id`; `payment-service` logs `userId`; `notification-service` logs `uid`. A query for `user_id = 4421` returns results from one service only.
Fix: Define a shared field-naming spec at the team or organization level and enforce it. OTel's semantic conventions cover infrastructure signals well but leave domain fields to you — that is a gap you need to close explicitly. This is a preview of the governance work at Rung 10. The time to agree on `user_id` vs. `userId` is before you have forty services, not after.

**Pitfall 5: Over-logging at high volume**
The tell: you added structured logging for every internal decision, every cache lookup, every retry, and now each request emits hundreds of log lines. Your log storage bill doubled. Query performance is sluggish. On-call engineers are drowning in noise.
Fix: Log at appropriate levels and be deliberate about which events warrant a record. Debug-level logs should be off in production by default, enabled only during active investigation. For high-frequency code paths (tight loops, per-packet processing, cache lookups that succeed), consider whether the event is worth a record at all — or whether a metric would serve better. This tension between log volume and cost is explored more deeply at Rung 8.

**Pitfall 6: Using `trace_id` alone and ignoring span_id**
The tell: your correlated log query returns the right records per trace, but when a trace has twenty spans across five services you cannot tell which span produced which log lines, and logs from a slow downstream span are mixed with logs from the calling span.
Fix: Always stamp both `trace_id` and `span_id`. `trace_id` identifies the request; `span_id` pins the record to the specific operation within that request. When you click into a span in the waterfall, the backend should filter to `span_id = <this span>` — not just `trace_id`. If your backend supports it, confirm it is doing the narrower query.

---

## Terms used

- **Structured logging** — emitting log records as key-value or JSON fields with variable data in named fields rather than interpolated into a message string, so backends can index, filter, group, and join on the data.

- **Free-text log** — a human-readable prose log line where variable data is embedded in the string; greppable but not reliably facetable, aggregatable, or joinable.

- **Trace–log correlation** — the practice of stamping `trace_id` and `span_id` onto every log record so you can pivot from a span in the trace waterfall to its exact log lines, and back from a log to its full trace.

- **Correlation ID** — an identifier (request ID, tenant ID, session ID, job run ID) carried as a structured field to stitch together all events belonging to one request, customer, or logical unit across services.

- **trace_id** — the identifier shared by every span in one trace; when stamped on a log record, it is the join key that links the log to the trace tree.

- **span_id** — the identifier of a specific span within a trace; stamping it on a log record pins that record to the exact operation that produced it.

- **Logs bridge** — OTel's mechanism for routing an existing logging framework's output through the OTel pipeline, automatically injecting trace context onto each record without requiring a rewrite of log statements.

- **Signal** — OTel's term for a category of telemetry (logs, metrics, traces); the three signals share a data model that makes cross-signal correlation like trace–log pivots possible.

- **Three pillars** — metrics (is something wrong?), traces (where?), logs (what exactly?) — the three shapes of telemetry; this lesson is about making the third pillar queryable and connected to the first two.

- **Span** — the atomic unit of a trace: one named, timed unit of work; its `trace_id` and `span_id` are the fields a log inherits when correlation is wired.

- **Context** — the in-process carrier of the active span and its IDs; the logging bridge reads this at emit time to inject `trace_id` and `span_id` without the developer threading them manually.

- **Baggage** — OTel's mechanism for propagating application-level key-value pairs (like `tenant_id`) across service hops alongside trace context; can be read by downstream services to add domain correlation fields to their logs.

- **service.name** — the OTel resource attribute naming the service; when it matches across logs, traces, and metrics, backends can pivot across all three signals for a service without manual mapping.

- **Resource** — the set of attributes (service.name, environment, version) describing the entity that produced telemetry; the logging bridge typically stamps these onto log records alongside trace context.

- **OpenTelemetry Collector** — the vendor-neutral pipeline process that receives, processes, and exports telemetry; Rung 7 covers how it handles all three signals including logs, and how processors can redact PII fields before they reach a backend.

- **OTLP** — the OpenTelemetry Protocol; the wire format over which the logging bridge sends log records to the Collector or directly to a backend.

---

## Going deeper

**Read:**
- OTel's official specification for the log data model defines the canonical field names (`TraceId`, `SpanId`, `SeverityText`, `Body`, `Attributes`) and their semantics — worth reading once to understand what the bridge is actually producing.
- Your logging framework's OTel integration page (structlog, Logback, pino, zap, slog all have first-party or well-maintained third-party bridges) — the wiring is usually ten lines of configuration.
- OTel semantic conventions for log bodies and attributes — the spec defines which fields should be at the top level vs. nested under `attributes`, a distinction that matters for backend indexing.

**Practice:**
- Take a service you own and run the five-statement audit from the workflow. How many of the statements are currently free-text? How many carry no trace context? Convert one call site completely through to a verified pivot.
- Deliberately emit a log from outside a span (e.g., at startup, from a background thread) and observe that `trace_id` is empty. Then wrap the same code in a root span and watch the field populate. Understanding the gap is as important as knowing the wiring.
- Query your log backend for all records where `trace_id` is present versus absent. The ratio tells you how much of your codebase has working correlation. Set a goal for that ratio.

**Bridge to Rung 7:**
You now have all three signals instrumented and correlated. Metrics, traces, and logs each exist as first-class records sharing a common vocabulary. The next question is: where do they go, and who controls the routing? Right now, each signal might be shipping directly from the SDK to a backend — or three different backends. At Rung 7, you meet the Collector: the vendor-neutral pipeline that sits between your applications and every destination. It is where you gain the power to fan out to multiple backends simultaneously, transform and redact records in transit (including stripping the PII fields you flagged in this lesson), apply sampling policy, and switch backends without touching a single line of application code. The correlation you built here is the value that pipeline exists to preserve and deliver.
