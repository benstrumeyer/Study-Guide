# New Relic: Tools

> The staff engineer's instrument panel for New Relic — what each part of the platform is really for, how to reach for the right one under pressure, and what to wire up before the incident so you are not instrumenting blind at 3am.

New Relic is not a pile of features; it is a small set of instruments that all read from the same store (NRDB) and all speak the same query language (NRQL). Once you internalize that everything — every chart, every alert, every SLO — is a NRQL query over rows-with-attributes, the "tools" stop feeling like separate products and start feeling like different lenses onto one dataset. This page is about picking the right lens fast, using each one the way a staff engineer does rather than the way the tutorial shows, and knowing the question each lens simply cannot answer.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **APM entity summary** (golden signals + Apdex) | "Is this service healthy right now, and if not, is it latency, throughput, or errors?" | First glance at any suspect service — the fastest health read you have |
| **Distributed tracing / trace waterfall** | "Across all the services this request touched, *where* did the time or the error actually happen?" | Any slow or failing request that crosses a service boundary |
| **NRQL query editor (query builder / data explorer)** | "Whatever I can phrase as a question about the raw data" | The moment a canned chart stops answering your question — the universal escape hatch |
| **Logs UI + logs-in-context** | "What did the code actually say while this specific request/span was running?" | The last mile of a root cause, after a trace points you at the guilty span |
| **Dashboards** | "What is the standing state of this system/flow, at a glance, for me and for stakeholders?" | Steady-state monitoring and shared situational awareness — not live debugging |
| **Alerts + workflows** | "Did a signal I care about cross a line I decided in advance?" | Continuous, unattended watching — the thing that pages you |
| **Service Levels (SLI/SLO + error budget)** | "Are we meeting the reliability promise, and how fast are we burning the budget?" | Reliability governance and deciding whether to page on *meaningful* degradation |
| **Browser (RUM) + Session Replay** | "What did the real user actually experience in their browser?" | Frontend-perceived slowness or errors that server-side metrics look clean for |
| **Infrastructure agent / Kubernetes UI** | "Is the host, container, or pod under the service starved or unhealthy?" | When the app looks fine in isolation but the box under it might not be |
| **NerdGraph API + as-code (dashboards/alerts/drop rules)** | "How do I make this observability reproducible, versioned, and fleet-wide?" | Anything you need to do to many entities, or keep in git rather than in the UI |

---

## Core tools, deeply

### 1. The APM entity summary — your triage vital-signs monitor

**What it is.** Every instrumented service is an *entity* with a stable GUID, and its summary page shows the three golden signals — latency (response-time percentiles), throughput (requests/min), and error rate — plus Apdex, the user-satisfaction score derived from your response-time target. It is the emergency-room vitals monitor for a service.

**How a staff engineer actually uses it.** Not as a dashboard to admire, but as a *branch point*. The tutorial teaches you to read the numbers; the staff move is to read the *shape* and immediately decide which of three worlds you are in. Latency up but throughput and errors flat? A downstream dependency or resource is slow — go to tracing. Throughput cratered? Traffic is not arriving — the problem is upstream of this service (load balancer, DNS, a caller that stopped calling), and staring at this service will waste your time. Error rate up but latency flat? Fast failures — usually a bad deploy, a poisoned config, or a dependency returning 4xx/5xx quickly. You spend fifteen seconds here to decide *which* other tool to open, then leave.

**One power move.** Overlay deployment markers on the golden-signal charts. The instant a latency or error line steps at the exact moment of a marker, you have collapsed a root-cause investigation into "the last deploy did it" — and you can go straight to the diff instead of the trace.

**Its blind spot.** It is an aggregate. It tells you the p95 got worse; it cannot tell you *which* requests are in that tail or *why*. It also lies by omission when the pain is uneven — a healthy-looking average can hide one tenant, one endpoint, or one host that is on fire. The summary is where you start, never where you conclude.

### 2. Distributed tracing — the "where did the time go" instrument

**What it is.** A trace is the tree of spans for a single request as it crosses every entity it touched, stitched together by a shared `traceId` and W3C `traceparent` propagation. The waterfall lays every span out chronologically so you can see, visually, where the wall-clock time lives.

**How a staff engineer actually uses it.** You do not read the waterfall top-to-bottom. You scan for the *widest bar that starts latest* — that is the span holding the request open — and you ignore the narrow bars entirely, however numerous. The second staff habit is reading the *gaps*: unaccounted-for time between a parent span ending its own work and its child span starting is often the real story (queueing, connection-pool exhaustion, GC pause, a synchronous call you forgot was synchronous). Then you pivot: from the guilty span to the entity that owns it (whose problem is this?), and from the span to its correlated logs (what did that code say?).

**One power move.** Query the `Span` event type directly with NRQL when the UI's single-trace view is too narrow. `FROM Span SELECT ... WHERE ... FACET name` across a time window turns "this one trace was slow" into "this *operation* is slow across thousands of traces," which is the difference between an anecdote and a pattern — and the difference between fixing a symptom and fixing the cause.

**Its blind spot.** It only shows you the requests that were *sampled and kept*. With default head-based sampling, the decision to keep a trace is made at the request's *start*, before anyone knows it would be slow or error — so the exact traces you most want are the ones most likely to have been dropped. Tracing shows you the requests it happened to keep, not necessarily the request that hurt. (This is precisely the gap Infinite Tracing and tail-based sampling exist to close — see [concepts L10](./lessons/L10-sampling-cardinality-cost-and-architecture.md).)

### 3. The NRQL query editor — the universal instrument

**What it is.** NRQL reads rows out of NRDB: `SELECT <aggregation> FROM <eventType> WHERE <filters> FACET <dimension> SINCE <window> TIMESERIES`. Every chart and every alert in the platform is secretly one of these queries. Which means the query editor is not one tool among many — it is the substrate the others are painted on.

**How a staff engineer actually uses it.** The moment a pre-built page cannot answer the question, you drop to NRQL rather than clicking around hoping a different screen has the view. The staff instinct is to reach for `FACET` early and often: an aggregate hides the culprit, and faceting by `host`, `endpoint`, `tenant`, or `errorMessage` splits the aggregate until the outlier reveals itself. The second instinct is to know your event types cold — `Transaction`, `Span`, `Log`, `Metric`, `SystemSample` — because the single most common reason a query returns nothing is querying the wrong `FROM`. When in doubt, `FROM <EventType> SELECT keyset()` (or the data explorer's attribute list) tells you which attributes actually exist before you filter on one that does not.

**One power move.** Faceted `TIMESERIES` to find *when* and *who* at once: `FACET host TIMESERIES` turns "errors are up" into "errors are up on these two hosts starting at 14:07," which frequently ends the investigation on the spot because 14:07 lines up with something you can name.

**Its blind spot.** NRQL can only answer questions about data you actually ingested. It cannot reconstruct an attribute you never captured, cannot look further back than your retention window, and — because the `Metric` type is pre-aggregated — cannot recover the individual events behind a rolled-up metric. A perfectly-worded query over data that was never collected returns an empty, misleading result set, not an error.

### 4. Logs and logs-in-context — the last-mile detail instrument

**What it is.** Logs land in the `Log` event type in NRDB. When forwarded through an APM agent, each line is decorated with `trace.id`, `span.id`, `entity.guid`, and `entity.name` — the "logs-in-context" linkage that lets you jump from a span straight to the exact lines that code emitted during that span's execution.

**How a staff engineer actually uses it.** Logs are the *last* stop, not the first. The amateur mistake is to open logs and start grepping a firehose; the staff move is to arrive at logs already carrying a `trace.id` from a specific bad trace, so `FROM Log SELECT * WHERE trace.id = '...'` returns exactly the handful of lines that matter instead of ten million lines of noise. Logs answer "why," after tracing has answered "where." Staff engineers also invest in *parsing rules* ahead of time so that the status code, tenant, or queue name buried in a message string becomes a real filterable attribute — turning logs from prose you skim into data you query.

**One power move.** Pivot the other direction too: take a single alarming log line and use its `trace.id` to open the *whole* distributed trace it belongs to. One error line becomes the full cross-service story of the request that produced it.

**Its blind spot.** Logs only contain what someone chose to log. They cannot tell you about the code path that failed silently, the branch that logged nothing, or the request that died before reaching your logging statement. Absence of an error log is not evidence of absence of an error — it is often evidence of a missing log line.

### 5. Dashboards — the standing-state instrument

**What it is.** A dashboard is a set of NRQL-backed widgets — time series for evolution, billboards for a single thresholded value, tables for raw rows — ideally composed around one stakeholder question.

**How a staff engineer actually uses it.** As a *shared model of "normal,"* not as a debugging tool. During an incident, dashboards are for orientation and communication (what is the blast radius, is it recovering), while the actual root-causing happens in tracing and NRQL. The staff discipline is subtractive: every widget must answer a named sub-question of the dashboard's headline question, and any widget nobody can explain gets deleted, because an unexplained widget quietly erodes trust in the whole board. Template variables are the force multiplier — one well-built dashboard bound to an `environment` or `service` variable replaces twenty near-duplicate boards.

**One power move.** Keep the dashboard as code (JSON via NerdGraph) in the same repo as the service. The dashboard then evolves with the service in code review, survives the person who built it leaving, and can be stamped out identically for every new service.

**Its blind spot.** A dashboard only shows the questions you thought to ask in advance. Novel failures — the ones that actually page you — rarely announce themselves on an existing widget. Dashboards are a map of known territory; incidents happen off the edge of the map.

### 6. Alerts, workflows, and Service Levels — the unattended-watch instrument

**What it is.** An alert condition is a NRQL query on a schedule; crossing its threshold opens an incident that flows through policies and workflows to destinations (Slack, PagerDuty, email). Service Levels express an SLI as a good-events ÷ valid-events NRQL ratio, against an SLO target and window, yielding a live error budget and burn-rate alerts.

**How a staff engineer actually uses it.** The goal is *alerts humans trust*, and trust is destroyed by noise. So the staff moves are: prefer baseline/anomaly thresholds for seasonal signals over brittle static numbers; configure loss-of-signal deliberately (a service going dark should usually page, but a batch job that is idle by design should not); and `FACET` a single condition into per-host/per-tenant signals rather than maintaining dozens of conditions. Above raw thresholds, mature teams page on *SLO burn rate* — fast-burn (budget gone in hours, wake someone) versus slow-burn (a quiet sustained bleed, a ticket) — so the page correlates with real user pain rather than metric jitter.

**One power move.** Drive alerting off error budget instead of instantaneous metrics. A p99 that briefly spikes at 3am but consumes a negligible slice of the monthly budget should not wake anyone; burn-rate alerting encodes exactly that judgment so you stop paging on cosmetic blips.

**Its blind spot.** Alerts can only fire on conditions you predicted and instrumented. They are structurally blind to the unknown-unknown — the failure mode nobody wrote a condition for. This is why alerting is necessary but never sufficient, and why the ad-hoc NRQL escape hatch matters so much when the page finally comes for a reason no condition anticipated.

### 7. Browser (RUM), Infrastructure, and NerdGraph — the edges of the stack

**Browser / RUM + Session Replay** answers the one question server-side telemetry structurally cannot: what the real user's browser actually experienced — Core Web Vitals (LCP, INP, CLS), JS errors, Ajax timing — with Session Replay reconstructing the DOM so you can *watch* the bad experience. Reach for it when your backend looks clean but users complain; the pain is often in render, hydration, or a third-party script the server never sees. Its blind spot: it sees the browser, not the cause inside your service — you still have to trace inward.

**Infrastructure agent / Kubernetes** answers whether the host, container, or pod beneath a healthy-looking app is starved (CPU, memory, disk, noisy neighbor, throttled pod). Reach for it when the app's own metrics are unremarkable but something outside the process is squeezing it. Its blind spot: it sees resource pressure, not application logic — a memory graph tells you *that* you are leaking, never *what* is leaking.

**NerdGraph + as-code** is the meta-tool: the GraphQL API through which dashboards, alert conditions, drop rules, and entity metadata become reproducible, versioned, and fleet-wide. The staff use is refusing to hand-click the same dashboard or alert across forty services — you define it once, apply it programmatically, and keep it in git. Its blind spot: it is plumbing, not insight; it makes your observability reproducible but does nothing to tell you whether what you are reproducing is the *right* thing to measure.

---

## Choosing under pressure

Four situations cover most of what actually pages you. Reach in this order.

1. **"A service is slow."** APM summary first (confirm it is latency, not errors/throughput, and check for a deploy marker) → distributed tracing to find the guilty span → logs-in-context on that span for the why. Do not open logs first; you will drown before you know where to look.

2. **"Errors are spiking."** APM summary to confirm error rate and read the shape → NRQL on `Transaction` or `Span` faceted by `errorMessage` and `host`/`endpoint` to see whether it is one error everywhere or everything on one host → if it correlates with a deploy marker, go to the diff, not the trace. The facet is what turns "errors up" into a named cause.

3. **"Users say it's slow but our charts look fine."** Browser/RUM first — the discrepancy usually means the pain is in the browser (render, third-party script, INP) or in a network hop your APM does not cover. Confirm the real-user symptom, then trace *inward* from the browser interaction to the backend and, if needed, to infrastructure.

4. **"We got paged but nothing looks obviously wrong."** Trust the alert enough to check the *specific* signal it fired on (open the condition, read its NRQL, run that exact query for the incident window), then widen with facets. Half the time the aggregate dashboards look calm because the pain is isolated to the dimension the alert was watching and the dashboards are not.

The through-line: aggregates orient you, but you almost always have to *descend into a specific facet, span, or trace* to find the cause. The tool that lets you descend arbitrarily is NRQL, which is why it sits under everything else.

---

## Setup that pays rent

The staff truth is that the incident is not the time to add instrumentation — by then the evidence you needed was never recorded. What you configure in calm weather is what you get to debug with in a storm.

- **Deployment markers, wired into CI/CD.** The single highest-leverage thing to set up before you need it. When every deploy stamps a marker on your entities, half of all incidents become a five-second "the line stepped at the marker" instead of an hour of investigation. If you configure one thing, configure this.

- **Trace context propagation across every service boundary — including queues and async hops.** A trace that breaks at the first message broker or the first service that forgot to forward `traceparent` is a trace that cannot answer "where did the time go" for exactly the distributed requests you most need it for. Verify propagation end-to-end while things are calm.

- **Logs-in-context and parsing rules, before the outage.** Enabling agent log decoration (so logs carry `trace.id`) and writing parsing rules to promote the status code / tenant / queue name out of message strings is tedious calm-weather work that pays off as the difference between `WHERE trace.id = '...'` and grepping a firehose at 3am.

- **The custom attributes that carry your domain.** Agents give you host, endpoint, and status code for free. They cannot know your `tenantId`, `plan`, `featureFlag`, or `region` — and those are exactly the facets that turn "errors are up" into "errors are up for enterprise tenants in eu-west since the flag flip." Decide and add these before the incident, because you cannot retroactively query an attribute you never captured.

- **SLOs defined from real SLIs, with burn-rate alerts, ahead of the pressure.** Defining "what does healthy mean" as a NRQL ratio during calm reflection is honest; defining it mid-incident to justify or dismiss a page is not. Set the target and window when nobody is watching, and let burn rate — not raw metric jitter — decide what wakes a human.

- **Drop rules and a cardinality budget you actually chose.** Before a high-cardinality attribute (a user ID or request UUID as a metric dimension) quietly explodes your ingest bill and slows your queries, decide what you keep, sample, and drop. Cost governance configured up front is an engineering decision; configured after the bill arrives, it is damage control. See [concepts L10](./lessons/L10-sampling-cardinality-cost-and-architecture.md).

- **Dashboards and alerts as code.** Building your standing observability in NerdGraph/JSON from the start means it is versioned, reviewable, and reproducible across the fleet — so a new service is observable the day it ships, not weeks later when someone remembers to hand-build its board.

---

## See also

- [Debugging at staff level](./debug.md) — the playbook that uses these instruments to corner real failures
- [Concepts ladder](./concepts.md) — the route up, from "I installed an agent" to observability architecture
- [Dictionary](./dictionary.md) — every term used here, defined
- [OpenTelemetry](../opentelemetry/_index.md) — the vendor-neutral instrumentation path that feeds the same NRDB
- [SLOs and alerting](../slos-and-alerting/_index.md) — the discipline behind Service Levels and burn-rate paging
- [SRE and reliability engineering](../sre-reliability-engineering/_index.md) — where observability meets error budgets and on-call
