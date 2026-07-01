---
title: "L01 — What Observability Is and Where New Relic Fits"
tier: Beginner
lesson_handle: "Write a one-page plain-English map of New Relic: name the three moving parts (collection → NRDB → UI), explain in your own words why observability differs from old-school metric dashboards, and list which of your systems you'd instrument first and why."
tags: [new-relic, observability, beginner, nrdb, agents, melt]
series: new-relic-observability-platform
rung: 1
---

# What Observability Is and Where New Relic Fits

> **The map before the territory**: before you click a single button, build the mental model — data flows in, lands in one place, and you ask it questions.

**Tier:** Beginner · **Lesson handle:** Write a one-page plain-English map of New Relic: name the three moving parts (collection → NRDB → UI), explain in your own words why observability differs from old-school metric dashboards, and list which of your systems you'd instrument first and why.

---

## Intuition

Imagine you run a restaurant. You have cameras in the kitchen, a receipt printer at every table, and a manager who walks the floor with a clipboard. Each one produces a different kind of signal — video, paper records, handwritten notes. But if those signals live in three separate places and you can only look at one at a time, you are going to be slow when something goes wrong. "The kitchen camera shows a fire, but the receipts are in the office and the manager's notes are in her pocket."

Old-school monitoring is exactly that restaurant: you pick a few things you decided in advance were worth watching (CPU above 90%, response time above 2 s), set an alarm for each one, and wait for the alarm to ring. This works fine for problems you predicted. It falls apart completely for problems you did not predict — and in complex distributed systems, the interesting problems are almost always ones nobody predicted.

**Observability** is the property of a system that lets you answer arbitrary questions about its internal state purely by examining its outputs. The key word is *arbitrary*. You do not need to have predicted the question in advance. You instrumented the system richly enough that you can ask "why did checkout latency spike for users on iOS 18.2 in the Frankfurt region between 14:03 and 14:11?" and get an answer, even though nobody wrote an alert for that specific scenario.

New Relic is a cloud platform built to give your systems that property. It does three things:

1. **Collect** telemetry from your systems — via agents you install, SDKs you call, or the OpenTelemetry Protocol (OTLP) your existing pipelines already speak.
2. **Store** everything in a single, queryable database called NRDB (New Relic Database).
3. **Let you ask questions** through a unified UI: charts, dashboards, alerts, and an ad-hoc query language called NRQL.

That is the whole platform. Everything else — APM, distributed tracing, log management, browser monitoring, infrastructure monitoring — is a different *view* into the same three-part pipeline.

---

## What's Actually Happening

### Part 1: Collection — Agents, SDKs, and OTLP

Telemetry does not appear in New Relic by magic. Something running inside or alongside your process has to capture events, serialize them, and ship them over the network. New Relic calls these things **agents** — but the word is broader than it sounds.

**Language agents** (also called APM agents) are libraries you add as a dependency to your application. New Relic publishes first-party agents for Java, .NET, Node.js, Python, Ruby, PHP, and Go. Once installed and configured with your license key, an agent does several things automatically:

- Wraps outgoing HTTP calls, database queries, and message-queue operations to record how long each one took.
- Captures error stack traces whenever an exception goes unhandled.
- Samples a fraction of incoming requests as distributed traces.
- Periodically flushes batches of metric summaries, event records, and span data to New Relic's ingest endpoints over HTTPS.

**Infrastructure agents** run as a system daemon (not inside your app process). They collect host-level metrics — CPU, memory, disk I/O, network — plus metadata about which processes are running. Kubernetes users get a variant that scrapes pod and node metrics from the cluster.

**OpenTelemetry / OTLP** is increasingly the path organizations choose when they want to avoid vendor lock-in at the instrumentation layer. OpenTelemetry is a CNCF project that defines vendor-neutral APIs and SDKs for producing telemetry. New Relic exposes an OTLP endpoint; you configure your OpenTelemetry SDK or Collector to point at it, and the data lands in NRDB exactly as if a New Relic agent had sent it. The platform then synthesizes the same APM experience — golden signals, entity pages, distributed traces — from the OTLP payload. This means "New Relic agent" and "OpenTelemetry pipeline exporting to New Relic" are functionally equivalent ingestion paths for most use cases.

Beyond agents, New Relic also supports:
- **Integrations** for cloud services (AWS CloudWatch metrics, Azure Monitor, GCP) that pull existing metric streams.
- **Flex** — a lightweight YAML-based agent extension that can turn any CLI command or HTTP endpoint into a metric source.
- **Browser and mobile agents** — small JavaScript snippets or mobile SDK libraries that collect real-user timing, JavaScript errors, and AJAX traces from end-user devices.

The common thread: every collection method is doing the same job — capturing raw signal from a system and forwarding it to NRDB. The collection layer is deliberately thin; the value is in the store and the query layer.

### Part 2: NRDB — One Store to Query Them All

NRDB is New Relic's proprietary time-series and event database. It is not Elasticsearch, not Prometheus, not ClickHouse — New Relic built it specifically to handle the volume and query patterns of telemetry data at scale.

The thing that makes NRDB unusual is that it stores every signal type — metrics, events, logs, traces (collectively called **MELT** in New Relic's terminology) — in a single, unified store. You do not query "the metrics database" vs "the log database." You query NRDB, and you use the same query language (NRQL) regardless of what type of data you are asking about.

Every record in NRDB is an **attributed time-series record**: a timestamp, a set of key-value pairs (attributes), and one or more measured values. A web transaction event might have attributes like `appName`, `httpResponseCode`, `duration`, `host`, `userAgent`, and `traceId`. A log line might have `message`, `level`, `service.name`, `span.id`. A span from a distributed trace might have `trace.id`, `parent.id`, `service.name`, `db.statement`, `duration`. These all look structurally similar because they are: they are all attributed records in NRDB.

This is powerful for one specific reason: **you can join across signal types in a single query**. You can ask "show me the 99th-percentile response time (a metric) for transactions that also produced an error log containing 'NullPointerException'." You could not do that if metrics and logs lived in separate databases with separate query interfaces.

NRDB is account-scoped. Every piece of data that lands in New Relic is associated with an **account ID**. Larger organizations often have multiple accounts (prod, staging, different teams) and can optionally group them under a **parent account** for cross-account querying and billing. This account model matters because NRQL queries, dashboards, and alerts are all account-scoped by default.

### Part 3: The UI — Asking Questions

The New Relic UI is a collection of purpose-built views that are all, underneath, running NRQL queries against NRDB and rendering the results. This is not a metaphor — you can click "View query" on almost any chart in the UI and see the raw NRQL that generated it.

The major UI surfaces you will encounter:

**All Entities** — An "entity" in New Relic is any monitored thing: a service, a host, a browser app, a Lambda function, a Kubernetes cluster. The entity list is your map of everything you're watching. Entities have health indicators based on recent telemetry, and clicking one takes you to its summary page.

**APM & Services** — The primary view for language-agent-instrumented services. Shows the four golden signals (throughput, error rate, latency, and saturation via Apdex) plus distributed trace summaries and a JVM/runtime tab where applicable.

**Dashboards** — Collections of charts you compose yourself. Each chart is a NRQL query rendered as a line chart, bar chart, table, billboard, or other visualization. Dashboards are how you build persistent situational awareness for a team.

**Alerts & AI** — Where you define conditions (NRQL queries with thresholds) that trigger notifications when something goes wrong. Alert policies group conditions; notifications go to channels (PagerDuty, Slack, email, webhooks).

**Query Your Data (Data Explorer / NRQL console)** — The raw query interface. Type NRQL, get results. This is the power tool; everything else is a wrapper around it.

### How Billing Works (Conceptually)

New Relic's billing model has two dimensions, and understanding both upfront saves surprises later.

**Data ingest**: You pay for the volume of telemetry data (in GB) that lands in NRDB each month. As of the time of writing, a meaningful free tier of data ingest is included per month (check current docs for the exact figure — it is on the order of 100 GB/month). Above that free tier, you pay a per-GB rate that varies by your plan and retention tier. The "Data Plus" option offers longer retention and higher query limits at a higher per-GB rate.

**Users**: You also pay per user, based on user type. New Relic has three user types:
- **Full platform users** — access every UI capability; the most expensive type.
- **Core users** — access a defined subset of capabilities (logs, infrastructure, some query tools) at a lower price point.
- **Basic users** — free; can use limited features like dashboards shared with them.

Your total bill is roughly: `(GB ingested above free tier × per-GB rate) + (full platform users × per-user rate) + (core users × core rate)`. The practical implication: you have two levers to control cost — how much data you send, and how many people need full access. This is why later lessons cover sampling, cardinality, and data filtering — those are cost levers, not just engineering preferences.

### Monitoring vs. Observability — The Real Distinction

This distinction is worth spending a minute on because the industry uses "monitoring" and "observability" interchangeably, and that sloppiness costs people real debugging time.

**Monitoring** is about known-unknowns. You pick metrics that matter, set thresholds, and get paged when a threshold is crossed. It answers "is the thing I defined as a problem happening?" The implicit assumption is that you could enumerate the ways your system could fail. Monitoring works well when that assumption holds — for simple systems with predictable failure modes.

**Observability** is about unknown-unknowns. It starts from the premise that complex distributed systems fail in ways you did not predict and cannot fully enumerate in advance. Instead of asking "did this specific thing break?", observability asks "given only the outputs of this system, can I reconstruct what happened?" The answer is yes, if you collected the right telemetry at sufficient richness (cardinality, resolution, completeness of context).

The practical difference: a monitoring dashboard tells you *that* latency is high. An observable system — with rich trace data, correlated logs, and dimensional metrics — lets you answer *why* latency is high, down to the specific service, endpoint, database query, or external dependency that is the bottleneck.

New Relic is a monitoring tool in the sense that it has dashboards and alerts. But it is designed for observability in the sense that NRDB stores high-cardinality attributed events that you can query arbitrarily — not just check against predefined thresholds.

---

## The Workflow (Copy This)

This is the mental workflow to run through every time you start using New Relic on a new system. It is not a click-by-click tutorial (that comes in L02); it is a sequence of decisions.

**1. Define what "working" looks like for this system.**
Before you instrument anything, articulate the user-visible outcome you care about. "The checkout API returns a 200 in under 800 ms for 99% of requests." This will become your SLO in L09; for now it gives you a north star.

**2. Identify the ingestion path.**
- Is this a service written in a language with a New Relic APM agent (Java, .NET, Node.js, Python, Ruby, PHP, Go)? → Use the language agent.
- Is this already instrumented with OpenTelemetry? → Configure the OTLP exporter to point at New Relic's endpoint.
- Is this a host or container you want infrastructure-level visibility on? → Install the infrastructure agent.
- Is this a cloud service (RDS, S3, Lambda, etc.)? → Configure the cloud integration.

**3. Install and verify collection.**
After instrumenting, check "All Entities" in the UI. If the entity appears within a few minutes, data is flowing. If it does not appear, check the agent logs for connection errors before touching anything else.

**4. Read the out-of-the-box summary.**
New Relic synthesizes a default APM summary page — throughput, error rate, Apdex, response-time percentiles, top transactions, and a list of recent traces. Spend 15 minutes reading this page *without clicking anything*. Get comfortable with what it shows before you start customizing.

**5. Identify the first question you cannot answer from the summary.**
This is the move from monitoring to observability. Maybe the summary shows high latency but does not tell you which specific endpoint or downstream dependency is responsible. That is your first NRQL exercise (L04).

**6. Write down which systems to instrument next and why.**
Prioritize by: customer-facing impact (frontend, checkout, auth), blast radius (shared services that many others depend on), and historical incident frequency. Document the rationale — you will revisit it when you revisit sampling decisions in L10.

---

## Produce the Artifact

Write a one-page plain-English map of New Relic for your own system. Use the template below and fill in the brackets with your actual context. Aim for 300–500 words. It does not need to be polished — it needs to be *yours*.

```
# My New Relic Map

## The three moving parts in my stack

**Collection**: We will use [APM agent / OTLP pipeline / infrastructure agent] to instrument
[service name(s)]. These run [inside the app process / as a sidecar / as a host daemon] and
send data to NRDB via [HTTPS to the ingest endpoint / the Collector].

**NRDB**: All telemetry lands in account [account ID or name]. We have [one account /
multiple accounts] because [reason]. Retention is set to [X days] for logs and [Y days]
for metrics (check current plan).

**UI**: The main entry points I'll use day-to-day are:
- APM summary page for [service name] to watch golden signals
- Dashboards for [describe the team/on-call view you want]
- Alerts for [describe what must page someone vs. just notify]

## Why this is observability, not just monitoring

Old monitoring for this system meant: [describe what you were doing before — CloudWatch
alarms, Datadog dashboards, nothing, etc.]. That approach broke down when: [describe a
real incident where you couldn't answer "why"].

With full telemetry in NRDB, I'll be able to answer: [a specific question you could not
answer before, like "which downstream service is responsible for the 99th-percentile spike?"].

## Instrumentation priority

1. **[System name]** — because it is customer-facing / has the most historical incidents /
   other teams depend on it.
2. **[System name]** — because [reason].
3. **[System name]** — because [reason].

(Defer: [system name] — low traffic, low blast radius, low incident history.)
```

---

## Pitfalls

**Pitfall 1: Instrumenting everything at once.**
It is tempting to install agents on every service immediately, especially when the New Relic UI makes it easy. Resist. Each agent sends data; data costs money. Start with your highest-value services, understand what you are getting, then expand. A poorly scoped rollout can produce a large ingest bill before anyone has gotten value from the data.

*Fix*: Follow the prioritization in the workflow above. Instrument one or two services, verify they appear in the UI, read the summary pages, and confirm the data is useful before expanding.

**Pitfall 2: Treating the default APM dashboard as the finish line.**
The default summary page is designed to cover the common case. It does not know about your business logic, your SLOs, or the specific failure modes of your system. Teams that stop at the default dashboard are doing monitoring, not observability.

*Fix*: Treat the default dashboard as a starting point. As soon as you have a question it cannot answer, write a NRQL query to answer it (L04). Build dashboards that answer *your* questions (L07).

**Pitfall 3: Confusing an alert with observability.**
An alert fires when a predefined condition is met. It is a useful signal, but it is a coarse one. If your only response to an alert is to look at a dashboard of the same metrics the alert already told you about, you have not gained observability — you have just added a notification layer.

*Fix*: When an alert fires, practice drilling down: traces → spans → logs → the specific call that was slow. This is the investigation flow that L05 and L06 build out explicitly.

**Pitfall 4: Assuming one account is always right.**
If you put production and staging data in the same New Relic account, staging noise will pollute your production dashboards and alerts unless you filter on environment attributes in every query. If you put different teams in separate accounts without a parent account, cross-team troubleshooting becomes painful.

*Fix*: Decide your account structure before you instrument more than one environment. A common pattern is: one account per major environment (prod, staging), grouped under a parent account for organization-level visibility.

**Pitfall 5: Ignoring the data type of what you are sending.**
New Relic has distinct data types for metrics, events, logs, and spans. Each one has different cardinality limits, default retention periods, and query behavior. Sending everything as custom events (because events are flexible) when you actually need metrics is a cardinality and cost mistake.

*Fix*: Learn the MELT model at the conceptual level before you write custom instrumentation (L03 covers this in depth). For now: use the defaults the agent chooses; don't override data types until you understand the trade-offs.

**Pitfall 6: Skipping the entity model.**
New Relic's UI is organized around *entities*, not raw data tables. If your service does not appear as an entity, most of the pre-built UI surfaces (APM pages, service maps, alert conditions) will not work properly.

*Fix*: After instrumenting, verify that "All Entities" shows your service. If it does not appear within 5 minutes, check agent connectivity (license key, endpoint URL, network egress rules) before proceeding.

---

## Terms Used

**Agent**: A library, daemon, or process that collects telemetry from a system and forwards it to New Relic. Can be a New Relic first-party agent or an OpenTelemetry pipeline exporting via OTLP.

**Apdex**: Application Performance Index. A standardized measure of user satisfaction based on response time thresholds: satisfied (T), tolerating (4T), frustrated (>4T). New Relic uses it as one of the four golden signals on APM summary pages.

**APM (Application Performance Monitoring)**: The New Relic product area that covers language-agent-instrumented services. The APM summary page shows golden signals, top transactions, error rates, and distributed trace samples.

**Attributes**: Key-value pairs attached to a telemetry record in NRDB. Attributes are what make NRDB queryable in arbitrary ways — you can filter, group, and facet by any attribute on any record.

**Entity**: Any monitored thing in New Relic — a service, a host, a browser app, a Lambda function, a Kubernetes pod. Entities have health indicators and dedicated UI pages.

**MELT**: The four signal types New Relic ingests — Metrics, Events, Logs, Traces. All four land in NRDB and are queryable via NRQL.

**Monitoring**: The practice of watching predefined metrics and firing alerts when thresholds are crossed. Handles known-unknowns well; breaks down for unknown-unknowns.

**NRDB (New Relic Database)**: New Relic's proprietary time-series and event store. All telemetry from all signal types lands here. The query language is NRQL.

**NRQL (New Relic Query Language)**: SQL-like language for querying NRDB. Powers every chart, dashboard, and alert in the platform. Covered in depth in L04.

**Observability**: The property of a system that lets you understand its internal state purely by examining its external outputs (telemetry). The key characteristic: you can answer questions you did not predict in advance.

**OTLP (OpenTelemetry Protocol)**: The wire protocol defined by the OpenTelemetry project for transmitting telemetry data. New Relic exposes OTLP endpoints, making it compatible with any OTel-instrumented system.

**OpenTelemetry (OTel)**: A CNCF open-source project that defines vendor-neutral APIs, SDKs, and conventions for producing telemetry. A first-class ingestion path into New Relic alongside native agents.

**Telemetry**: The collective term for the data a system emits about itself — logs, metrics, traces, events. The raw material of observability.

**User types (Full Platform / Core / Basic)**: New Relic's three user access tiers. Full platform users have access to all capabilities; Core users have access to a subset at a lower cost; Basic users are free with limited access. User count is a billing dimension alongside data ingest.

---

## Going Deeper

**To solidify this lesson:**
- Read the official New Relic "Intro to New Relic" doc (docs.newrelic.com/docs/new-relic-solutions/get-started/intro-new-relic/) — it is short and matches the mental model here.
- Read the NRDB overview doc (docs.newrelic.com/docs/data-apis/get-started/nrdb-horsepower-under-hood/) — 10 minutes, gives you a feel for scale and design decisions.
- Skim the current pricing page (newrelic.com/pricing) so you know the actual per-GB and per-user numbers for your plan. Do not memorize them; just locate them.

**What you are not ready for yet:**
- Writing NRQL queries (L04) — you need to see data flowing first.
- Understanding the entity relationship model in detail (L02) — that requires having an instrumented service to look at.
- Alerting design (L09) — premature without understanding what good data looks like first.

**Bridge to L02:**
The next lesson gets data actually flowing. You will pick an instrumentation path (New Relic APM agent or OpenTelemetry), instrument a real service, and read the APM summary page the way New Relic intended: as a set of *entities* with *golden signals*, not just a collection of charts. The mental model from this lesson — collection → NRDB → UI — becomes concrete the moment you see your service appear in "All Entities" for the first time.
