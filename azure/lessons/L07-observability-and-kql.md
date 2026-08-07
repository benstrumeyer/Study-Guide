# Observability — Azure Monitor, Application Insights, and KQL

> Azure Monitor is the umbrella; Log Analytics is the queryable warehouse underneath it; Application Insights is the APM lens that populates that warehouse with your app's telemetry — and KQL is the one language you use to ask all of it questions.

**Tier:** Advanced
**Lesson handle:** Given a .NET service instrumented with Application Insights, you can write KQL from scratch to find the slowest 5% of requests, correlate a failed request to its downstream dependency call, build an alert on a custom metric with a sane action group, and explain — with numbers, not vibes — why your traces are sampled and what that costs you at debug time.

## TL;DR

- **Azure Monitor** is the platform-wide umbrella for metrics, logs, traces, and alerts across every Azure resource — it is not a separate product you "turn on," it's the name for the whole observability plane ARM resources emit into.
- **Log Analytics** is the Kusto-backed query/storage engine. A **Log Analytics workspace** is the actual resource that holds your data — tables, retention, and the KQL query surface all live here.
- **Application Insights is workspace-based** — modern App Insights resources store their data inside a Log Analytics workspace, not a standalone silo (the old "classic" model retired February 29, 2024 and is long gone as of 2026). This means `AppRequests`, `AppExceptions`, `AppDependencies`, and friends are just tables in your workspace, joinable with everything else in that workspace.
- **Metrics, logs, and traces are three different shapes of data with three different cost/fidelity tradeoffs** — metrics are cheap pre-aggregated numbers, logs are expensive detailed records, distributed traces are logs specifically shaped to reconstruct a request's journey across services.
- **Sampling exists because 100% trace capture on a busy service is a cost and ingestion-volume problem, not a nice-to-have** — adaptive sampling in the SDK throttles itself dynamically; you tune it, you don't disable it and hope.
- **KQL (Kusto Query Language) is not SQL** — it's a pipe-forward, verb-based language (`| where`, `| summarize`, `| project`) built for time-series and log shapes, and it's the same language across Log Analytics, Application Insights, Microsoft Sentinel, and Azure Data Explorer.
- **Alerts fire on queries or metric thresholds and hand off to Action Groups**, which are the reusable "who/what gets notified" object — decoupling "when to alert" from "who to tell" the same way an SNS topic decouples publishers from subscribers, except action groups also natively fan out to email, SMS, webhook, Azure Function, Logic App, and ITSM connectors in one object.
- **Distributed tracing across .NET services rides on W3C Trace Context** (the `traceparent` header) — Application Insights' .NET SDK and OpenTelemetry both propagate the same standard, so a request that hops through three microservices produces one correlated operation you can reconstruct end to end in the `AppRequests`/`AppDependencies` tables.

## Intuition

Picture a hospital. **Azure Monitor** is the hospital's entire information system — vital-sign monitors on every bed, lab results, imaging, nurse call buttons, the works. It's not a machine you can point to; it's "how the hospital knows what's happening."

**Metrics** are the vital-sign monitor at the foot of the bed: heart rate, blood pressure, a number every few seconds, cheap to collect, cheap to store, great for "is this patient trending badly" but useless for "why." A CPU-percentage metric graph tells you the server got hot at 2pm; it does not tell you which request caused it.

**Logs** are the nurse's detailed chart notes — free text, timestamped, rich, but expensive to write and expensive to read back at scale. An exception log entry has a stack trace, a message, custom properties — everything, but it costs storage and ingestion dollars proportional to how much you write.

**Traces** (specifically distributed traces) are the patient's full visit reconstructed across departments — check-in, triage, radiology, the specialist consult — each department stamped the same visit ID on their notes, so afterward you can lay every department's note end to end and see the whole visit, in order, with how long each stop took. That's what a `traceparent` header does across your three .NET microservices: every hop stamps the same operation ID so Application Insights can glue "the API gateway called the pricing service which called SQL" into one timeline.

**Log Analytics** is the hospital's central records room — every department's notes end up filed there, in one big searchable archive, and **KQL** is the request form you fill out to pull records: "give me every chart note from the ICU in the last hour where blood pressure exceeded X, grouped by floor." **Application Insights** is just the name for "the records room, but specifically for this one hospital wing" — it's not a different records room, it's the same room (workspace) with a specific set of forms (tables: `AppRequests`, `AppExceptions`, `AppDependencies`) pre-populated by the .NET SDK.

**Sampling** is the hospital deciding it cannot photograph every single patient interaction in full 4K video — it takes a representative subset and extrapolates, because full capture of everything, always, would drown the archive and bankrupt the hospital. You tune what fraction gets kept, and you keep 100% of the "this patient coded" (failed request) events regardless of the sampling rate, because that's the AI SDK's actual behavior — it prioritizes anomalies.

**Alerts + Action Groups** are the nurse call system: a rule says "if blood pressure crosses this line, page someone," and the *page list itself* — who gets paged, by pager or by phone or by overhead announcement — is a separate, reusable roster you attach to any number of rules. You don't rebuild the roster every time you add a new vital-sign threshold.

## What's actually happening

### The umbrella and its parts, precisely

**Azure Monitor** is not a resource you create. It is the name Microsoft gives to the whole telemetry pipeline that every Azure resource — VMs, App Services, SQL databases, Key Vaults, your own app — writes into by default or by configuration. Underneath that umbrella there are, broadly, two storage backends and one visualization/alerting layer riding on top of both:

- **Azure Monitor Metrics** — a separate, lightweight, numeric time-series store, purpose-built for near-real-time platform metrics (CPU %, request count, queue depth). Near-instant ingestion, short-ish default retention, cheap.
- **Azure Monitor Logs**, whose actual storage/query engine is **Log Analytics** — a Kusto-backed workspace that holds structured/semi-structured records: activity logs, diagnostic logs, and (critically for you) all of Application Insights' telemetry.
- **Application Insights** is Azure Monitor's Application Performance Monitoring (APM) layer — an SDK plus a thin resource wrapper that ships `AppRequests`, `AppDependencies`, `AppExceptions`, `AppTraces`, `AppPageViews`, and `AppPerformanceCounters` tables *into* a Log Analytics workspace.

The critical 2026 fact: **you cannot create a "classic" (standalone) Application Insights resource anymore** — that model was retired February 29, 2024. Every Application Insights resource you provision today is **workspace-based**: at creation time you point it at a Log Analytics workspace (or one is created for you), and its telemetry lands as tables in that workspace. This matters practically because it means you can `join` your app's `AppRequests` table against, say, the `AzureDiagnostics` table from your Azure SQL database in the *same workspace, same query* — App Insights data was never really "separate," it's Log Analytics with a specific schema and a nicer portal blade on top.

```mermaid
flowchart TB
    subgraph Sources["Telemetry sources"]
        A[".NET app<br/>App Insights SDK / OTel"]
        B["Platform resources<br/>(App Service, SQL, VNet)"]
        C["Custom logs<br/>(agents, diagnostics)"]
    end
    A -->|"AppRequests, AppDependencies,<br/>AppExceptions, AppTraces"| LAW
    B -->|"Diagnostic settings"| LAW
    C -->|"Data Collection Rules"| LAW
    LAW["Log Analytics Workspace<br/>(Kusto engine, KQL surface)"]
    LAW --> Q["KQL queries<br/>(portal, dashboards, workbooks)"]
    LAW --> AL["Alert rules"]
    AL --> AG["Action Group<br/>email / SMS / webhook / Function / Logic App"]
    M["Azure Monitor Metrics<br/>(separate numeric store)"] --> AL
```
*Caption: Azure Monitor is the umbrella label for both stores; Application Insights is the app-shaped set of tables inside the Log Analytics workspace.*

### Metrics vs. logs vs. traces, and why the distinction is load-bearing

These are not three names for the same thing at different verbosity levels — they are architecturally different pipelines with different cost models:

- **Metrics** are numeric, pre-aggregated, dimensioned time series. They're cheap because there's no per-event payload — a metric point is a timestamp, a value, and a handful of dimension key-values. Platform metrics (CPU, memory, HTTP 5xx count) are emitted automatically by every Azure resource at no ingestion cost beyond the resource's own price. You query them fast, over long time ranges, with a simpler query surface (Metrics Explorer, or `AzureMetrics` in KQL for the subset routed to a workspace).
- **Logs** are structured or semi-structured records — one row per event, arbitrary width, arbitrary custom properties. This is where `AppExceptions`, `AppRequests`, and your `ILogger` output (via `AppTraces`) land. You pay per GB ingested and per GB-month retained. This is genuinely expensive at high request volume, which is *why sampling exists* — it's not a bug you work around, it's the intended cost lever.
- **Traces** (in the distributed-tracing sense — not to be confused with the `AppTraces` table, which is really "log lines from your logger") are logs specifically correlated by an operation ID so a single logical request, as it hops across services, reconstructs into one end-to-end picture. The mechanism is the **W3C Trace Context** standard: every hop carries a `traceparent` HTTP header of the form `00-<trace-id>-<parent-span-id>-<flags>`. Application Insights' .NET SDK (and OpenTelemetry, which App Insights now supports natively as an exporter target) read and rewrite this header automatically via `Activity`/`DiagnosticSource` — you don't hand-roll correlation IDs unless you're doing something unusual like crossing a non-HTTP boundary (a queue message, say) where you have to propagate the header yourself in the message properties.

### Sampling — the mechanism, not just the concept

The Application Insights .NET SDK's default is **adaptive sampling**: it targets a configurable events-per-second rate (default around 5/sec per server instance) and dynamically adjusts what fraction of telemetry it keeps to hit that target, using algorithmic sampling that preserves the *statistical* shape of your traffic — it doesn't just drop random events, it samples correlated telemetry as a unit (an entire request + its exceptions + its dependency calls survive or get dropped together, never split), so a sampled trace is still internally consistent.

Two things every .NET engineer forgets and gets burned by:

1. **Failures are prioritized.** The adaptive algorithm is telemetry-type-aware; exceptions and failed requests are far less likely to be sampled out than successful ones, because the whole point of sampling is to keep signal and drop noise, not to drop things at random.
2. **Sampling is per-instance in adaptive mode.** If you scale to 20 instances, each one independently targets ~5 events/sec, so your effective ingestion is roughly 20× that, not a global 5/sec cap. If you need a hard global cap regardless of instance count, you use **fixed-rate sampling** instead, which applies a constant percentage you set explicitly (e.g., keep exactly 20% of telemetry) rather than a target rate.

The dial you actually turn, when you turn one, is in `appsettings.json` or `Startup`/`Program.cs`:

```json
{
  "ApplicationInsights": {
    "ConnectionString": "InstrumentationKey=...;IngestionEndpoint=...",
    "EnableAdaptiveSampling": true
  }
}
```

or, for fixed-rate sampling in code:

```csharp
services.Configure<TelemetryConfiguration>(config =>
{
    var samplingProcessor = new SamplingTelemetryProcessorFactory(next =>
        new SamplingTelemetryProcessor(next) { SamplingPercentage = 20 });
});
```

The tell you're mis-tuned: you can't find a specific failed request in the portal even though your app definitely threw — check whether sampling silently dropped it (rare, given failure prioritization, but possible under extreme load) versus whether it's a query problem (much more common — you filtered on the wrong `operation_Id` or time window).

### KQL — the actual language, with real queries

KQL (Kusto Query Language) is pipe-forward: you start with a table, and pipe it through a chain of verbs, each one transforming the tabular result before the next. There is no `SELECT ... FROM ... WHERE` — instead:

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| summarize FailCount = count() by Name, ResultCode
| order by FailCount desc
```

This reads left to right: start with the requests table, keep the last hour, keep only failures, group and count by endpoint name and result code, sort descending. That's the whole mental model — every line either filters, reshapes, or aggregates what came before it.

Some queries you'll actually write in a real .NET service engagement:

**Find the slowest 5% of requests in the last 24 hours:**
```kusto
AppRequests
| where TimeGenerated > ago(24h)
| summarize P95 = percentile(DurationMs, 95) by bin(TimeGenerated, 1h), Name
| order by TimeGenerated desc
```

**Reconstruct one failed request's full dependency chain** (the distributed-tracing payoff — this is the query that makes the `traceparent` propagation concrete):
```kusto
let opId = "a1b2c3d4e5f6";
union AppRequests, AppDependencies, AppExceptions
| where operation_Id == opId
| project TimeGenerated, ItemType, Name, DurationMs, Success, ResultCode
| order by TimeGenerated asc
```
Because every service on the chain stamped the same `operation_Id` via the propagated `traceparent`, this single query lays out the gateway call, the pricing-service dependency call, the SQL dependency call, and the exception, in chronological order, in one table — without touching three different logging systems by hand.

**Find requests correlated with a specific exception type, joined to the request that triggered them:**
```kusto
AppExceptions
| where TimeGenerated > ago(6h)
| where ExceptionType == "System.Data.SqlClient.SqlException"
| join kind=inner (AppRequests | where TimeGenerated > ago(6h)) on operation_Id
| project TimeGenerated, RequestName = Name1, ExceptionMessage = OuterMessage, DurationMs
```

**Custom business metric from `TrackMetric` / `ILogger` structured logging:**
```kusto
AppTraces
| where Message has "OrderPlaced"
| extend OrderValue = todouble(Properties["OrderValue"])
| summarize TotalRevenue = sum(OrderValue) by bin(TimeGenerated, 1d)
```

**Dependency call latency by target, to spot which downstream is dragging you down:**
```kusto
AppDependencies
| where TimeGenerated > ago(1h)
| summarize avg(DurationMs), percentile(DurationMs, 95), count() by Target, Type
| order by avg_DurationMs desc
```

The verbs worth having cold: `where`, `summarize` (with `by` for grouping and `bin()` for time-bucketing), `project` (column selection/renaming), `extend` (add computed columns), `join`, `union`, `order by`, `take`/`limit`, and the aggregation functions `count()`, `avg()`, `percentile()`, `sum()`, `dcount()` (distinct count). That vocabulary covers the overwhelming majority of interview and on-the-job queries.

### Alerts and action groups — the decoupling that matters

An **alert rule** has three parts: a **signal** (a metric threshold, or a **log query alert** — a scheduled KQL query whose result triggers the alert if it returns rows or crosses a threshold), a **condition** (how often to evaluate, what counts as a breach), and an **action** — which is where it hands off to an **Action Group**.

The Action Group is the reusable object: a named bundle of notification channels (email/SMS/push, voice call, webhook, Azure Function, Logic App, ITSM connector, or Event Hub) that any number of alert rules can point at. This is the same decoupling idea as an SNS topic with multiple subscribers — you define "who gets told" once, then wire dozens of alert rules to it, and when the on-call rotation changes you edit the action group, not every rule.

A log-query alert on the KQL above, in words: "every 5 minutes, run this query over the trailing 15 minutes; if `FailCount` for any endpoint exceeds 50, fire." You author these via the portal, `az monitor scheduled-query` CLI, or Bicep — for a study guide the important thing to retain is that **the query IS the signal** — you're not limited to pre-built metrics, you can alert on literally anything expressible in KQL, including custom business logic like "more than 10 orders failed payment in the last 10 minutes."

```mermaid
sequenceDiagram
    participant Svc as .NET Service A
    participant SvcB as .NET Service B
    participant SQL as Azure SQL
    participant AI as App Insights SDK
    participant LAW as Log Analytics Workspace

    Note over Svc,SQL: traceparent header propagated on every hop
    Svc->>SvcB: HTTP call (traceparent: 00-abc123-...)
    SvcB->>SQL: DB call (same trace-id, new span-id)
    SQL-->>SvcB: result
    SvcB-->>Svc: response
    Svc->>AI: flush AppRequests/AppDependencies (same operation_Id)
    SvcB->>AI: flush its own AppRequests/AppDependencies (same operation_Id)
    AI->>LAW: ingest (subject to sampling)
    Note over LAW: one KQL query on operation_Id<br/>reconstructs the whole chain
```
*Caption: the same operation_Id, carried by the traceparent header, is what lets one KQL query rebuild a multi-service request.*

## The workflow (copy this)

1. **Provision (or confirm) a workspace-based Application Insights resource**, pointed at a Log Analytics workspace:
   ```bash
   az monitor log-analytics workspace create \
     --resource-group rg-wealth-app \
     --workspace-name law-wealth-app

   az monitor app-insights component create \
     --app ai-wealth-app \
     --location eastus \
     --resource-group rg-wealth-app \
     --workspace law-wealth-app
   ```
2. **Wire the connection string into the .NET app** (never the old instrumentation-key-only pattern — connection strings are current):
   ```csharp
   // Program.cs
   builder.Services.AddApplicationInsightsTelemetry(options =>
   {
       options.ConnectionString = builder.Configuration["ApplicationInsights:ConnectionString"];
   });
   ```
   Pull the connection string from Key Vault via `DefaultAzureCredential` in real environments, not appsettings.json in plaintext (see [L08-security-and-governance.md](./L08-security-and-governance.md)).
3. **Confirm distributed tracing is live** across services: check that `System.Diagnostics.Activity` is propagating (built into `HttpClient` and ASP.NET Core middleware by default since .NET Core 3+) — no code needed for standard HTTP hops; only add manual propagation for non-HTTP boundaries like a queue message, where you stash `Activity.Current?.Id` in the message properties and restore it on the consumer side.
4. **Set sampling deliberately, don't leave the default unexamined** — decide adaptive vs. fixed-rate based on whether you need a predictable percentage (compliance/audit shops often want fixed-rate so "we kept exactly 100% of transactions over $10k" is provable) or a predictable cost ceiling (adaptive).
5. **Write the KQL queries you'll actually need before you need them** — slowest requests, failed-request-by-endpoint, dependency latency by target — and save them as **Log Analytics saved queries** or pin them into a **Workbook** (Azure Monitor's dashboard-with-parameters tool) so they're one click away during an incident, not re-typed from scratch at 2am.
6. **Build alert rules on the queries that matter**, pointed at an Action Group you've already staffed correctly:
   ```bash
   az monitor action-group create \
     --resource-group rg-wealth-app \
     --name ag-oncall \
     --short-name oncall \
     --action email oncall-primary ben@example.com

   az monitor scheduled-query create \
     --resource-group rg-wealth-app \
     --name alert-high-failure-rate \
     --scopes /subscriptions/.../workspaces/law-wealth-app \
     --condition "count 'FailCount' > 50" \
     --condition-query "AppRequests | where Success == false | summarize FailCount = count()" \
     --action-groups ag-oncall \
     --evaluation-frequency 5m \
     --window-size 15m
   ```
7. **Verify end to end**: trigger a deliberate failure in a non-prod environment, confirm it lands in `AppExceptions`/`AppRequests` within a couple minutes, confirm the alert fires and the action group notifies, confirm the KQL join across `operation_Id` reconstructs the full chain.

## Produce the artifact

Build a one-page **Log Analytics Workbook** (or a saved-query folder if a full workbook feels like overkill for the time you have) titled "Service Health — [App Name]" containing exactly four tiles, each backed by one of the KQL queries above: (1) failed-request count by endpoint over the last 24h, (2) P95 latency trend by hour, (3) top 5 dependency targets by average latency, (4) exception count by exception type. Pin it, and pair it with one working alert rule (on the failure-rate query) wired to a real Action Group with your own email. This is the artifact an interviewer or a new team lead can look at and immediately trust you've operated a service in production, not just read about App Insights.

## Pitfalls

- **Treating Application Insights as "a separate thing from Log Analytics."** It isn't, post-2024 — it's a schema inside your workspace. The tell: someone insists they need to "export App Insights data into Log Analytics to join it with other logs" — no export is needed, it's already there.
- **Assuming 100% of your telemetry survived sampling, then being confused when a request "vanishes."** The tell: you can find the request in your app's own file logs but not in `AppRequests`. Check the sampling rate and per-instance count before assuming a pipeline bug.
- **Forgetting non-HTTP boundaries break trace propagation automatically.** HTTP hops get `traceparent` for free via `HttpClient`/ASP.NET Core middleware. A queue message, a gRPC call without the right instrumentation, or a fire-and-forget background job will silently start a *new* trace unless you manually propagate the context. The tell: your dependency chain query returns a broken chain — a request with no upstream caller that you know had one.
- **Writing KQL like it's SQL and getting `where` clause ordering wrong for cost.** KQL evaluates top to bottom; filtering with `where TimeGenerated > ago(1h)` as the *first* line after the table name is dramatically cheaper than filtering time last, because time-range filtering lets Kusto skip whole data shards. The tell: a query that "used to be fast" gets slow as data volume grows — check whether the time filter got buried under other `where` clauses.
- **Alerting on raw metric noise instead of a meaningful KQL query.** A CPU% > 90 alert on an autoscaling group is often just noise — the tell is an action group that pages someone every day for a non-event. Prefer alerting on business-meaningful log queries (failure rate, queue backlog age) over raw platform metrics when the platform metric alone doesn't predict a real problem.
- **One Action Group per alert rule instead of a shared roster.** The tell: on-call rotation changes and someone has to edit fifteen different alert rules instead of one action group. Build the action group first, point every rule at it.
- **Ignoring retention and cost until the bill arrives.** Log Analytics workspaces have a configurable retention period (and an "interactive vs. archive" tiering option for older data) — the tell is a workspace quietly retaining verbose debug-level `AppTraces` at full price for 2 years because nobody set an explicit retention policy or a per-table retention override.

## Common misconception

> "Application Insights is a separate product from Log Analytics — I need to export or copy data between them."

False since the classic-to-workspace-based migration completed in 2024. Modern Application Insights *is* a Log Analytics workspace with a specific set of pre-populated tables and a friendlier portal experience layered on top. There's nothing to export; `AppRequests` and your VNet's diagnostic logs can be `join`ed in the same query because they're the same store.

> "Sampling means I might lose the exception that caused my outage."

Misleading. Adaptive sampling specifically prioritizes keeping failed requests and exceptions together as correlated units — it's tuned to preserve signal, not to drop uniformly at random. The far more common reason you "can't find" a failure is a wrong time window or `operation_Id` in your query, not sampling.

> "KQL is basically SQL with different keywords."

Close enough to be dangerous. The pipe-forward, verb-chained execution model changes how you think about query performance (clause *order* matters for cost, unlike SQL's declarative optimizer) and the aggregation-first mental model (`summarize ... by` replaces `GROUP BY` but composes differently with subsequent pipes). Treating it as "SQL with pipes" gets you 80% of the way and then produces confusing, slow queries at the last 20%.

## Check yourself

<details><summary>Why can't you create a "classic" Application Insights resource today, and what does that imply about querying your app's telemetry alongside other Azure diagnostic logs?</summary>
Classic (standalone) Application Insights was retired February 29, 2024. Every App Insights resource is now workspace-based — its telemetry tables live directly inside a Log Analytics workspace. This means you can `join` or `union` your app's `AppRequests`/`AppExceptions` tables with any other data routed into that same workspace (VNet flow logs, SQL diagnostic logs, etc.) in a single KQL query, with no export step.
</details>

<details><summary>You scale a service from 2 to 20 instances with adaptive sampling's default target of ~5 events/sec. What's your actual approximate ingestion rate, and why?</summary>
Roughly 100 events/sec (20 × 5), not 5/sec globally — adaptive sampling targets its rate *per instance*, independently. If you need a hard global ingestion ceiling regardless of instance count, use fixed-rate sampling instead, which applies one constant percentage rather than a per-instance target rate.
</details>

<details><summary>A request crosses three .NET services over plain HTTP calls, then triggers an async background job via a queue message. Where is distributed tracing likely to break, and why?</summary>
At the queue boundary. HTTP hops propagate the W3C `traceparent` header automatically via `HttpClient`/ASP.NET Core middleware — no code needed. Queue messages are not HTTP, so unless you manually stash the trace context (e.g., `Activity.Current?.Id`) into the message properties on the producer side and restore it on the consumer side, the background job starts a brand-new, disconnected `operation_Id`.
</details>

<details><summary>Why does putting `where TimeGenerated > ago(1h)` as the first line of a KQL query matter for cost/performance, not just correctness?</summary>
KQL executes top to bottom, and Kusto can skip entire data shards outside the time range when the time filter appears early — filtering by time first lets the engine avoid scanning data it will discard anyway. Burying the time filter under other `where` clauses (or omitting it) forces a much larger scan before any filtering happens, which gets slower and more expensive as data volume grows.
</details>

<details><summary>What's the actual relationship between an alert rule and an Action Group, and why is that split useful operationally?</summary>
An alert rule defines the signal and condition (a metric threshold or a scheduled KQL query result); the Action Group is a separately-defined, reusable bundle of notification channels (email, SMS, webhook, Function, Logic App, etc.) that the rule points to. Because the roster of "who gets told" is decoupled from "when to fire," you can update an on-call rotation once, in the action group, and every alert rule that references it picks up the change — instead of editing every rule individually.
</details>

<details><summary>Your app throws an exception under load but you can't find it in `AppExceptions`. What are the two most likely causes, in order of likelihood, before you conclude sampling ate it?</summary>
Most likely: a wrong `operation_Id`, wrong time window, or a query bug (e.g., filtering on the wrong exception type or forgetting the correlated request had a different timestamp than the exception). Second: the propagation actually broke (non-HTTP boundary, missing instrumentation). Sampling dropping a failure is the least likely explanation, since adaptive sampling specifically prioritizes keeping failed/exception telemetry.
</details>

## Terms used

- Azure Monitor — see [../dictionary.md](../dictionary.md)
- Log Analytics workspace — see [../dictionary.md](../dictionary.md)
- Application Insights (workspace-based) — see [../dictionary.md](../dictionary.md)
- KQL (Kusto Query Language) — see [../dictionary.md](../dictionary.md)
- Adaptive sampling / fixed-rate sampling — see [../dictionary.md](../dictionary.md)
- W3C Trace Context / traceparent — see [../dictionary.md](../dictionary.md)
- Action Group — see [../dictionary.md](../dictionary.md)
- Log query alert — see [../dictionary.md](../dictionary.md)
- Workbook (Azure Monitor) — see [../dictionary.md](../dictionary.md)
- operation_Id — see [../dictionary.md](../dictionary.md)

## Going deeper

- Previous: [L06-iac-and-deployment.md](./L06-iac-and-deployment.md) — how you'd provision the Log Analytics workspace and Application Insights resource itself as Bicep, rather than by hand with `az`.
- Next: [L08-security-and-governance.md](./L08-security-and-governance.md) — pulling the Application Insights connection string out of Key Vault correctly instead of hardcoding it, and where audit logging fits alongside application telemetry in a regulated shop.
- Also relevant: [L09-reliability-scale-and-cost.md](./L09-reliability-scale-and-cost.md) — retention tiering and reading a bill by tag, since Log Analytics ingestion/retention is a real cost line, not a footnote.
- For the vendor-neutral version of everything in this lesson — the OpenTelemetry SDK, the OTLP wire protocol, and how Application Insights fits as one possible exporter destination rather than the only one — see [../../opentelemetry/_index.md](../../opentelemetry/_index.md).
- For how to turn "what should alert" into a durable practice (burn-rate alerting, error budgets, on-call design) rather than ad hoc thresholds, see [../../slos-and-alerting/_index.md](../../slos-and-alerting/_index.md).
- For the AWS-side mental model this all maps loosely onto (CloudWatch Metrics/Logs, X-Ray for distributed tracing, SNS for alert fan-out) if you want the one-time bridge, see [../../aws/_index.md](../../aws/_index.md) — but treat that as a bridge to cross once, not a crutch; Azure's umbrella-then-workspace shape doesn't split as cleanly as AWS's separate CloudWatch/X-Ray services do, which is exactly why the umbrella framing in this lesson matters more here than it would for AWS.
