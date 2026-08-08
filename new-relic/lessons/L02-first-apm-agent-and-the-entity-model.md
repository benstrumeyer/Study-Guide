# Your First APM Agent and the Entity Model

> **Get data flowing, then learn to read it**: Install an APM agent or wire up an OpenTelemetry pipeline, watch your service appear as an entity, and understand every number on the summary page before touching a single alert.

**Tier:** Beginner  ·  **Lesson handle:** Instrument one real service (agent or OTLP), get it appearing as an entity, and produce an annotated screenshot tour explaining its golden signals, Apdex score, and slowest transaction — in plain language a non-engineer could follow.

---

## Intuition

Imagine you own a restaurant. You want to know three things at a glance: how fast are orders reaching the table (latency), how many tables are being served right now (throughput), and how many plates are coming back to the kitchen uneaten (errors). You also want a single number that rolls all of this into a grade — a guest satisfaction score — so a manager can look at one dial instead of three.

That is exactly what New Relic's APM summary page shows you for a software service. The "restaurant" is your running application. The "health grade" is a number called Apdex. The kitchen orders are HTTP requests and background jobs. And the chef who keeps a precise log of every slow meal ticket — the one that took 12 minutes when every other meal took 2 — is the transaction trace engine.

Before any of that data appears, someone has to install the measurement equipment. In a restaurant you might hire a mystery diner or mount cameras. In software you install an APM **agent** — a small library that runs inside your application process and streams telemetry to New Relic. As of 2025–2026, you have two equally supported choices for that equipment:

1. **A New Relic proprietary agent** — one package per language (Node.js, Java, Python, .NET, Go, Ruby, PHP). Drop it in, supply two config values, restart. Most web frameworks and database drivers are instrumented automatically with zero code changes.
2. **An OpenTelemetry SDK + OTLP exporter** — vendor-neutral instrumentation that you point at New Relic's OTLP endpoint. New Relic normalises the incoming signals into the same APM experience you'd get from a proprietary agent.

Both paths land your service in the **entity model** — New Relic's way of saying "a named, trackable thing with a health status." Once you are in the entity model, the whole platform speaks the same language regardless of how the data arrived.

---

## What's Actually Happening

### The agent's job

When you add a New Relic agent to a Node.js or Python process, the agent monkey-patches (wraps) the framework's request-handling code at startup. Every incoming HTTP request becomes a **transaction** — a timed unit of work that the agent tracks from first byte received to last byte sent. Inside that transaction the agent also wraps outbound HTTP calls, database queries, cache operations, and message-queue interactions into **segments**. The complete picture — transaction + its nested segments — is called a **transaction trace** when it crosses a slowness threshold.

All of this data flows out of your process over a background thread to New Relic's collector, where it lands in NRDB (the time-series store you learned about in L01). Nothing the agent measures happens on the hot path; the instrumentation overhead is designed to be small enough that you leave it on in production.

### The entity synthesis step

Raw telemetry — spans, metrics, log lines — is not itself an "entity." New Relic runs a background process called **entity synthesis** that looks at the attributes on your telemetry. When it sees an attribute like `service.name` (OTLP) or `appName` (proprietary agent), it mints a **service entity** with a unique **GUID** (globally unique identifier). That entity is what appears in the entity explorer as a row with a name, a health badge, and a set of golden signals.

Entities are not permanent — they are synthesised from live telemetry and expire if no data arrives for a period (check current docs for the exact expiry window; it has historically been around 8 hours of silence). This is intentional: entities track living services, not ghosts.

```mermaid
stateDiagram-v2
    [*] --> NoEntity
    NoEntity --> Synthesized: telemetry with service.name<br/>or appName arrives
    Synthesized --> Live: golden signals updating
    Live --> Live: new telemetry keeps arriving
    Live --> Expired: no data for roughly 8h of silence
    Expired --> Synthesized: telemetry resumes, new GUID may be minted
```

*An entity exists only while telemetry keeps arriving — it is synthesized, not declared.*

### What an entity knows about itself

Every service entity carries:

- **Tags** — key-value metadata (environment, team, language, account ID, custom tags you add).
- **Golden signals** — the three values that any reasonable on-call engineer looks at first:
  - **Response time** (latency): the average time from request start to response end, in milliseconds.
  - **Throughput**: requests per minute (rpm) — how busy the service is.
  - **Error rate**: percentage of requests that ended in an error response or an unhandled exception.
- **Apdex** — a satisfaction score from 0 to 1 derived from latency.
- **Related entities** — the services, hosts, and browser applications that New Relic has automatically linked to this entity based on call relationships.

### Apdex explained precisely

Apdex is an industry standard, not a New Relic invention. The formula is:

```
Apdex = (Satisfied + Tolerating × 0.5) / Total requests
```

New Relic classifies each request against a threshold called **T** (the "tolerable threshold"):

| Zone | Condition | Contribution |
|---|---|---|
| Satisfied | Response time ≤ T | 1.0 |
| Tolerating | T < response time ≤ 4T | 0.5 |
| Frustrated | Response time > 4T, or any error | 0.0 |

The default T in New Relic is **0.5 seconds** (500 ms). So a request that responds in 0.4 s is satisfied; one that responds in 1.8 s is tolerating; one that responds in 4 s or throws an exception is frustrated. You can — and should — tune T per application once you know your actual performance baseline. A score around 0.85–0.95 is generally considered healthy; check New Relic documentation for current recommended ranges, as guidance updates with platform changes.

An Apdex of 1.0 means every single request was fast. An Apdex of 0.5 means half your users are frustrated. An Apdex near 0 is a production incident.

### Transactions vs. transaction traces

**Transaction** = a measured unit of work (every request is a transaction; they contribute to aggregate metrics).  
**Transaction trace** = a detailed recording of one specific slow transaction — the stack of segments with individual timings. Not every transaction becomes a trace; the agent captures traces that exceed a threshold (by default the slowest requests, often above 4× the average response time or above a configured absolute threshold). Traces are sampled so they don't flood your storage budget.

The Transactions page in the APM UI shows the aggregate view — "this endpoint accounts for 34% of your wall-clock time." Clicking into a transaction trace shows the individual breakdown: "this specific request spent 820 ms waiting for a PostgreSQL query inside `getUserById`."

---

## The Workflow (Copy This)

This workflow covers both the **proprietary agent path** (Node.js shown as the primary example) and the **OTLP path**. Follow whichever matches your situation; both end at the same place.

### Prerequisites

- A New Relic account (free tier is fine for learning — check current docs for free tier data limits).
- A running web service you can restart. A simple Express or Flask app is perfect; you do not need production traffic.
- Your **New Relic license key** (also called an ingest key). Find it at: `one.newrelic.com` → your account menu (bottom-left) → **API keys** → the key of type **INGEST - LICENSE**.

---

### Path A — New Relic Node.js Agent

**Step 1 — Install the package**

```bash
npm install newrelic
```

**Step 2 — Create the configuration file**

Copy the template that ships with the package:

```bash
cp node_modules/newrelic/newrelic.js .
```

Open `newrelic.js` and set exactly two values:

```js
// newrelic.js (excerpt — only change these two lines)
app_name: ['my-order-service'],   // what you want it called in the UI
license_key: 'YOUR_LICENSE_KEY_HERE',
```

Alternatively, skip the file entirely and use environment variables — New Relic agents honour these:

```bash
export NEW_RELIC_APP_NAME="my-order-service"
export NEW_RELIC_LICENSE_KEY="YOUR_LICENSE_KEY_HERE"
```

**Step 3 — Require the agent first**

The agent must load before any other module so it can wrap frameworks and drivers. Add `-r newrelic` to your start command:

```bash
node -r newrelic server.js
# or in package.json scripts:
# "start": "node -r newrelic server.js"
```

If you use `require` style rather than the CLI flag, add this as the very first line of your entry file:

```js
require('newrelic'); // must be line 1, before express/fastify/knex/etc.
```

**Step 4 — Generate traffic**

The agent does not report anything until real transactions occur. Hit your endpoints a dozen times:

```bash
# simple load generation
for i in {1..20}; do curl -s http://localhost:3000/api/orders > /dev/null; done
```

**Step 5 — Wait and check**

Wait 2–5 minutes. Go to `one.newrelic.com` → **APM & Services**. Your service should appear by the name you set in step 2.

---

### Path B — OpenTelemetry / OTLP (language-agnostic)

Use this path if you are already using OpenTelemetry instrumentation, if you want vendor portability, or if your language does not have a mature New Relic proprietary agent.

**Step 1 — Add OTel SDK and auto-instrumentation packages**

For Node.js as an example:

```bash
npm install @opentelemetry/sdk-node \
            @opentelemetry/auto-instrumentations-node \
            @opentelemetry/exporter-trace-otlp-http
```

**Step 2 — Create a tracing bootstrap file**

```js
// tracing.js — load this before anything else
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-http');

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter(),   // reads env vars below
  instrumentations: [getNodeAutoInstrumentations()],
});

sdk.start();
```

**Step 3 — Set the environment variables**

```bash
# New Relic OTLP endpoint (check docs.newrelic.com for the current URL — it has been stable at otlp.nr-data.net)
export OTEL_EXPORTER_OTLP_ENDPOINT="https://otlp.nr-data.net"
export OTEL_EXPORTER_OTLP_HEADERS="api-key=YOUR_LICENSE_KEY_HERE"

# The service name becomes the entity name in New Relic
export OTEL_SERVICE_NAME="my-order-service"
```

> **Region note:** New Relic has data centres in the US and EU. If your account was provisioned in the EU region, the endpoint is `https://otlp.eu01.nr-data.net`. Check your account settings if data does not appear.

**Step 4 — Start the app with the bootstrap**

```bash
node -r ./tracing.js server.js
```

**Step 5 — Generate traffic and verify**

Same as Path A, Step 4 and Step 5. The entity will appear under **APM & Services** with the same golden-signals summary view.

---

### Reading the Summary Page (both paths)

Once your entity appears, this is the annotated tour:

**1. The header bar**

- **Entity name** — what you set in `app_name` or `OTEL_SERVICE_NAME`. This is your key. Multiple instances of the same service should share the same name so their data aggregates.
- **Health badge** — green/yellow/red, driven by alert conditions on this entity. No alerts configured yet means it shows "not configured." This is normal at this stage.
- **Environment tag** — if you tagged the entity with `environment: production`, it shows here.

**2. The Apdex chart (top left)**

A time-series chart of the Apdex score. The horizontal line is your configured T threshold. Dips below 0.85 are worth investigating. Flat 1.0 can mean either perfect performance or suspiciously low traffic — both are worth knowing.

**3. The Web transactions time chart (top centre)**

This shows average response time split by segment category: web (controller/handler), database, external calls, etc. The stacking is intentional — it tells you where time is being spent in aggregate. If the "database" band is taller than "web," your bottleneck is queries, not application logic.

**4. Throughput chart (top right)**

Requests per minute. Combine this with the response time chart: throughput rising while response time also rises often signals resource saturation. Throughput falling while error rate rises often signals an upstream dependency failure (you're returning errors so fast the response time looks good).

**5. Error rate chart**

Percentage of requests that errored. Clicking into this takes you to the **Errors** page where errors are grouped by class and message.

**6. The Transactions tab**

The table of all instrumented transactions sorted by impact (% of total wall-clock time by default). This is how you find the one endpoint that is causing 60% of your latency budget even though it handles only 8% of your traffic. Each row shows:
- Transaction name (usually `Controller/route/method` format for web apps)
- Average response time
- Calls per minute
- % of time

Click any transaction name to see its **transaction traces** — individual slow request recordings with the full segment waterfall.

**7. A transaction trace (drill-down)**

When you click into a trace you see a waterfall:

```
POST /api/orders                    1,240 ms (total)
  ├─ middleware: auth                   8 ms
  ├─ handler: createOrder             232 ms
  │    ├─ Datastore/users SELECT      190 ms  ← this is the problem
  │    └─ Datastore/orders INSERT      30 ms
  └─ External: payment-service        998 ms  ← this too
```

Each bar represents a segment. The length represents time. This is where "the app is slow" becomes "the `users SELECT` query is slow and the payment-service call is serially awaited."

---

## Produce the Artifact

Your deliverable for this lesson is an **annotated screenshot document** — a short written tour of your own service's APM summary page. It does not need to be pretty; it needs to demonstrate that you can read what you are looking at.

Fill in this template after following the workflow above:

```markdown
# APM Summary Tour: [Your Service Name]

**Date captured:** YYYY-MM-DD
**Instrumentation method:** New Relic Node.js agent / OTLP (circle one)
**Traffic generated:** [describe what you did — curl loop, load test, real users]

## Golden Signals (at time of screenshot)

| Signal | Value | What it means for this service |
|---|---|---|
| Response time | ___ ms | [your plain-language read] |
| Throughput | ___ rpm | [your plain-language read] |
| Error rate | __% | [your plain-language read] |

## Apdex

- Score: ___
- T threshold: ___ ms (default or custom?)
- Plain-language read: "At this moment, roughly ___% of users were satisfied, ___% were tolerating, and ___% were frustrated."

## Slowest Transaction

- Transaction name: ___
- Average time: ___ ms
- Why I think it is slow (from the trace waterfall): ___

## One Thing I Would Investigate Next

[Free text: what caught your eye? A specific query? A spike at a particular time? An external call?]
```

---

## Pitfalls

**Pitfall 1: The agent is not the first require**

If you load Express, Knex, or any other framework before `require('newrelic')`, the agent cannot wrap those libraries. You will see partial or missing instrumentation — some routes tracked, others not. The agent must be the absolute first module loaded.

*Fix:* Move `require('newrelic')` to line 1 of your entry file, or use the `-r newrelic` CLI flag consistently.

---

**Pitfall 2: Wrong or missing license key**

The agent starts silently and logs to `newrelic_agent.log` in your working directory. If data does not appear after 5 minutes, check that file. A 403 or 401 error in the log means the key is wrong or missing.

*Fix:* Verify the key at `one.newrelic.com` → API keys. Make sure there are no extra spaces or newline characters copied into the config.

---

**Pitfall 3: No traffic = no entity**

The entity only appears after at least one transaction is recorded. If you start the agent and immediately check the UI, nothing will be there yet.

*Fix:* Generate real HTTP traffic, wait 2–5 minutes, then check. If using `curl` in a loop, make sure the endpoint actually runs application code (health check endpoints that bypass middleware may not create meaningful transactions).

---

**Pitfall 4: Two services with the same name**

If you run a staging and a production service with the same `app_name`, their data merges into one entity. This produces confusing metrics — production errors mixed with staging load tests.

*Fix:* Use distinct names: `my-order-service-staging` vs `my-order-service-production`, or use the `environment` tag to separate them (though at time of writing the entity is still distinguished primarily by name and account, not environment tag alone — check current docs for entity isolation options).

---

**Pitfall 5: Apdex T never tuned**

The default T of 0.5 s is a guess. For a batch processing service that legitimately takes 3 seconds, a T of 0.5 s means your Apdex will always be terrible — not because the service is broken, but because the threshold is wrong.

*Fix:* After one week of normal operation, look at your p50 and p95 response times. Set T to roughly your p50. A 95th-percentile response at 4T or below is a reasonable target. You adjust T at: `one.newrelic.com` → APM & Services → [your app] → **Application settings**.

---

**Pitfall 6: OTLP endpoint region mismatch**

If your New Relic account is in the EU data centre and you send to the US endpoint (`otlp.nr-data.net`), data is rejected silently or with a 403.

*Fix:* Check your account's region in the account settings UI. EU accounts use `otlp.eu01.nr-data.net`.

---

**Pitfall 7: Confusing "transactions" with "traces"**

Newcomers often use these words interchangeably. In New Relic's vocabulary they are distinct: every request is a transaction (contributes to aggregate metrics), but only some transactions produce a trace (a detailed segment-by-segment recording).

*Fix:* When discussing data in New Relic, use "transaction" when talking about the aggregate view (throughput, average latency, error rate) and "trace" when talking about a specific captured request recording.

---

## Terms Used

**Agent**
A language-specific library that runs inside your application process, automatically wrapping frameworks and drivers to capture telemetry without code changes. Examples: `newrelic` npm package, `newrelic` Python package, New Relic Java agent JAR.

**OTLP (OpenTelemetry Protocol)**
The wire protocol used to send OpenTelemetry signals (traces, metrics, logs) to a backend. New Relic accepts OTLP natively at a dedicated endpoint, making it an alternative ingestion path to the proprietary agent.

**Entity**
Any monitored "thing" that New Relic synthesises from telemetry attributes — a service, a host, a browser application, a Lambda function. Each entity has a unique GUID and appears in the entity explorer. Entities are synthesised from live data; they expire when telemetry stops arriving.

**Entity GUID**
A globally unique identifier assigned to each entity by New Relic's synthesis pipeline. You will see GUIDs when using NerdGraph (New Relic's GraphQL API) to query or link entities programmatically.

**Entity Explorer**
The UI surface at `one.newrelic.com` → **All entities** that shows all synthesised entities in your account. You can filter by type, tag, health status, or search by name.

**Golden Signals**
The three most universally useful indicators of service health: latency (response time), throughput (requests per minute), and error rate. A fourth signal — saturation — is typically visible via infrastructure monitoring rather than APM. Coined by Google SRE.

**Apdex**
Application Performance Index. An industry-standard score (0–1) representing user satisfaction with response time. Calculated from three zones (satisfied, tolerating, frustrated) relative to a configurable time threshold T. A score of 1.0 means all users were satisfied; lower scores indicate proportional degradation.

**T (Apdex Threshold)**
The time boundary used in Apdex calculation. Requests faster than T are satisfied; requests between T and 4T are tolerating; requests slower than 4T or that error are frustrated. Default in New Relic is 500 ms.

**Transaction**
In APM, a single measured unit of work — typically one HTTP request/response cycle or one background job execution. Transactions aggregate into the metrics you see on charts.

**Transaction Trace**
A detailed recording of one specific slow transaction, showing every timed segment (database queries, external calls, custom segments) in a waterfall view. Captured by the agent when a transaction exceeds a slowness threshold.

**Segment**
A timed unit of work *within* a transaction — a database query, an outbound HTTP call, a template render, or any custom instrumented block. Segments are the rows in a transaction trace waterfall.

**Auto-instrumentation**
The agent's ability to wrap popular libraries (Express, Django, JDBC, Redis, etc.) automatically at startup without requiring any changes to application code.

**Entity Synthesis**
New Relic's background process that inspects attributes on incoming telemetry and mints entity records with GUIDs and tags. This is what turns raw spans and metrics into the named services you see in the UI.

---

## Going Deeper

Now that you can get data flowing and read the summary page, the natural next question is: what *is* all this data, structurally? When you see a chart of response time, what kind of record is being queried? When you see a trace, where does it live?

The answer is in the platform's data model — the MELT taxonomy (Metrics, Events, Logs, Traces) and how NRDB stores and indexes them. Understanding this model is what turns you from a dashboard consumer into someone who can write their own queries, build custom charts, and alert on exactly the signal they care about — rather than whatever the pre-built pages happen to show.

**L03 — The Data Model: MELT, Attributes, and NRDB** is the conceptual spine of everything else. Once you see that metrics, events, logs, and spans are all attributed records in one store, the rest of the platform becomes one idea applied repeatedly.
