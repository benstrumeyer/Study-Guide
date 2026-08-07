---
title: "SRE — Tools: the instrument panel"
type: tools
tags:
  - type/tools
  - skill/sre
  - skill/reliability
---

# SRE — Tools: the Instrument Panel

> The instruments a reliability engineer keeps within reach — what each one answers, how a staff engineer actually drives it, the one move that earns its keep, and the blind spot that will burn you if you trust it alone.

Reliability has no single tool; it has an *instrument panel*. The skill is not knowing any one of these deeply so much as knowing **which dial to read first** when the system is misbehaving, and — the real staff move — having wired the panel up *before* the outage, because the incident is never the time to start adding instrumentation. Everything below assumes the mental model from [concepts](./concepts.md): reliability is a measured, budgeted property, and these tools are how you measure and defend it.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Metrics / time-series (Prometheus, Grafana, Datadog, New Relic)** | "Is it healthy *right now*, and how does that compare to normal?" | Always-on. First glance in any incident; the backbone of SLOs and alerts. |
| **Distributed tracing (OpenTelemetry, Jaeger, Tempo)** | "*Where* in the request path is the time/error going?" | When latency or errors are real but you don't know which hop owns them. |
| **Log aggregation (Loki, ELK/OpenSearch, Splunk)** | "What exactly happened on *this* request/host at *this* second?" | After metrics/traces narrow the suspect; for the specific error string. |
| **SLO tooling (Sloth, Nobl9, built-in SLO features)** | "Are we meeting our promise, and how much budget is left?" | Weekly for policy; during incidents to size the blast radius against budget. |
| **Alerting / on-call (Alertmanager, PagerDuty, Opsgenie)** | "Does a human need to wake up, and who?" | Configured up front; tuned continuously against fatigue. |
| **Load generators (k6, Locust, Gatling, vegeta)** | "How much can it take before it bends, and where does it bend?" | Before launches, before big campaigns, when validating capacity headroom. |
| **Chaos tooling (Chaos Mesh, Gremlin, Litmus, `tc`/`iptables`)** | "Does the resilience I *designed* actually hold?" | In game days and steady-state experiments — never blind in prod. |
| **Incident tooling (status pages, incident bots, timelines)** | "Who's coordinating, what's the state, what did we learn?" | The moment an incident is declared; and again in the postmortem. |

## Core tools, deeply

### Metrics and dashboards — the always-on vital signs

**What it is.** A time-series database scraping or receiving numeric signals (request rate, error rate, latency percentiles, saturation) plus a visualization layer. This is your ECG: continuous, cheap, always running.

**How a staff engineer actually uses it.** Not by staring at a wall of forty graphs. You build **one dashboard per service that leads with the four signals that matter** — latency, traffic, errors, saturation (the "golden signals") — arranged so a glance tells you *which* is abnormal. You reason in **percentiles, never averages**: p50 hides the pain, p99 is where users churn. And crucially you pin your **SLI lines and SLO thresholds directly on the graph**, so "is this bad?" is answered by the chart itself instead of a gut call. The tutorial teaches you to plot CPU; the staff move is to plot the user's experience and treat host metrics as secondary evidence.

**One power move.** Overlay the current window against *the same window last week* (week-over-week). Most "is this normal?" panic evaporates the instant you see that Tuesday 2pm always looks like this. Seasonality is the cheapest false-alarm killer you own.

**Blind spot.** Metrics are **pre-aggregated and low-cardinality by design** — they tell you *that* p99 latency doubled, never *which customer, endpoint, or code path* did it. The moment your question contains "which specific…", metrics are out of road and you must move to traces or logs. Metrics also lie by omission: a signal you never thought to emit is invisible, and the gap looks identical to "healthy."

### Distributed tracing — the request's travel diary

**What it is.** Per-request spans stitched across services so you can see the whole journey of one call — which hop, how long, where it errored. The connective tissue for anything past a single process. See [OpenTelemetry](../opentelemetry/_index.md) for the deep dive.

**How a staff engineer actually uses it.** You don't open tracing to browse; you open it holding a **specific slow or failed request** and ask *where the wall-clock time went*. The instinct is to find the span that owns the latency, then ask whether it's the work itself or **time spent waiting on a downstream** — that distinction (self-time vs. blocked-on-dependency) is what separates "our code is slow" from "we're a victim of someone else's slow." Staff engineers also read traces for **fan-out**: one incoming request that quietly triggers forty downstream calls is an N+1 you'd never see in a metric.

**One power move.** Trace-based **exemplars**: link a spike on your latency graph directly to a handful of real traces that *are* that spike. You jump from "p99 is bad" to "here is exactly one of the bad requests" in one click, collapsing the slowest step of any latency investigation.

**Blind spot.** Tracing is almost always **sampled** — you keep a fraction of requests to control cost. So the exact rare request you want may simply not have been kept, and *absence of a bad trace is not evidence of health*. Tracing also shows you *shape and timing*, not *why*: it says the DB span took 900ms, not that a missing index caused it.

### Log aggregation — the ground truth, expensive

**What it is.** Centralized, searchable, structured event records from every host and service. The highest-fidelity, highest-cost signal.

**How a staff engineer actually uses it.** Logs are where you go **last and precisely**, after metrics and traces have already told you *which service, which window, which request*. You arrive with a filter, not a search bar — a trace ID, a request ID, a customer ID — and pull the exact events. The staff discipline is upstream: insisting on **structured logs with correlation IDs** so that a log line can be joined to the trace and the metric spike. Grepping unstructured text at 3am is the failure mode you engineer *away* from in calmer times.

**One power move.** Carry the **trace/request ID as a first-class field** across every service and into the logs. One ID pasted into the log tool reconstructs the entire causal chain of a single failed request across ten services — the difference between five minutes and two hours.

**Blind spot.** Logs are **local and unaggregated by nature** — one line tells you what happened on one request, and it is dangerously easy to over-fit a whole incident to the one dramatic error you happened to find. A scary log line may be a routine, always-present warning; logs have no built-in sense of "normal." They're also the first thing to get sampled or dropped under load, exactly when you need them most.

### Load generators — finding the bend before traffic does

**What it is.** Tools that synthesize controlled traffic at chosen shapes and volumes so you can watch the system deform. Backbone of [capacity planning](./lessons/L07-capacity-planning-and-load.md).

**How a staff engineer actually uses it.** Not to chase a vanity "requests per second" number, but to find the **knee of the curve** — the load at which latency stops being flat and starts climbing toward the cliff. You ramp gradually and watch *which resource saturates first* (CPU, connections, a downstream pool, a lock), because that first bottleneck *is* your real capacity limit no matter what the box could theoretically do. The tutorial hits an endpoint; the staff move is to reproduce a **realistic traffic mix and think time**, because uniform hammering finds bottlenecks that never occur and misses the ones that do.

**One power move.** Load-test against a **production-shaped environment with production-shaped data volumes**. A query that's instant on 10k rows and catastrophic on 10M is invisible on a toy dataset — the most common way load tests pass and prod still falls over.

**Blind spot.** A load test measures the system **as it is today, in this environment, with this data** — it cannot see the noisy neighbor, the cache that's warm in the test and cold in reality, or the emergent behavior of *real* concurrent users doing weird things. Passing a load test buys confidence, not a guarantee.

### Chaos tooling — proving the resilience you claim

**What it is.** Controlled fault injection: killing instances, adding network latency, dropping packets, exhausting resources — to verify the failure handling from [designing for failure](./lessons/L08-designing-for-failure.md) actually works. See [chaos engineering](./lessons/L09-chaos-engineering-resilience-testing.md).

**How a staff engineer actually uses it.** Around a **hypothesis and a blast radius**, never "let's break stuff." You state what *should* happen ("if this replica dies, requests fail over within N seconds with zero user errors"), you set a small, contained scope, you keep a hand on the kill switch, and you run it as a scheduled **game day** with the team watching. The value isn't the breakage — it's discovering that the failover you designed was never actually wired up, in daylight, with everyone present, instead of at 3am.

**One power move.** Inject **latency, not just outright death.** Hard failures are the easy case your code probably handles; a dependency that goes *slow but not down* is what silently exhausts your thread pools and takes the whole service with it. Slow is deadlier than dead, and only latency injection finds it.

**Blind spot.** Chaos proves the failure modes **you thought to test**. It builds no protection against the novel, the combinatorial, or the failure you didn't imagine — and a passing experiment can breed exactly the overconfidence that makes the untested mode worse.

### Alerting and on-call routing — the nervous system

**What it is.** Rules over your metrics that decide when a human is interrupted, plus the escalation/paging layer that decides *which* human. Deep dive: [SLOs and alerting](../slos-and-alerting/_index.md).

**How a staff engineer actually uses it.** With a ruthless bar: **page on symptoms the user feels, not causes.** High disk is a ticket; "the checkout SLO is burning budget fast" is a page. The staff instinct is that **every page must be actionable and correspond to real user pain** — anything else is training on-call to ignore the pager, which is how the *real* alert gets missed. You tune with **burn-rate alerts** (fast burn = wake up now; slow burn = look today) so severity maps to urgency. See [alerting that doesn't lie](./lessons/L04-alerting-that-doesnt-lie.md).

**One power move.** Every alert links to a **runbook** — the specific "here's what this means and the first three things to check." An alert without a runbook is a riddle handed to a sleepy person; with one, a junior on-call resolves what used to require the expert.

**Blind spot.** Alerting only fires on conditions you **predicted and encoded**. The genuinely novel outage — the failure mode nobody wrote a rule for — arrives in *silence*, or worse, as a customer tweet. Your alert coverage is a map of your past incidents, not your future ones.

## Choosing under pressure — which instrument first

- **"Users say it's slow / down" (the classic page).** Golden-signals dashboard *first* — confirm it's real and see which of latency/errors/traffic/saturation is abnormal. That single read tells you whether you're chasing a latency problem or an error problem, which routes everything after.
- **"Errors are up but the dashboard looks fine-ish."** Go to **traces** to find which hop is throwing, then **logs** with that trace ID for the exact exception. Resist starting in logs — you'll drown in lines with no sense of scale.
- **"It's slow only sometimes / only for some users."** Metrics won't localize this (they're aggregated). Jump to **traces filtered to the slow cohort**, look for a shared downstream or a fan-out. This is the signature of a tail-latency or single-tenant problem.
- **"We're about to get 10x traffic (launch/campaign)."** This is a *pre*-incident: **load test** to find the knee and the first saturating resource, fix or provision, then optionally **chaos test** the failover you're now relying on. Do this days before, not the morning of.

## Setup that pays rent — wire the panel before you need it

The defining staff move in this whole domain: **the incident is not the time to add instrumentation.** Everything here is done in calm hours so the panel is already lit when the pager fires.

- **Emit the golden signals for every service from day one** — latency (as percentiles), traffic, errors, saturation. If you add nothing else, add these; they answer the first question of every incident.
- **Propagate a correlation ID** end to end and stamp it into logs, traces, and (as an exemplar) metrics. This one decision is what lets you pivot *metric → trace → log* in seconds instead of hours. It is nearly impossible to retrofit mid-incident.
- **Define SLIs/SLOs and draw them on the dashboards** *before* the outage, so "is this bad?" has a pre-agreed answer and isn't litigated live. See [SLIs, SLOs & error budgets](./lessons/L02-slis-slos-error-budgets.md).
- **Attach a runbook to every alert** as you create the alert, not "later." Later never comes, and the person who needed it is asleep.
- **Instrument at your boundaries** — every outbound call to a dependency gets timing and error metrics — so you can always answer "is it us or them?" without redeploying. That question dominates incidents; pre-answer it.
- **Rehearse the tools cold.** Run a game day so the team has actually opened the trace UI and the log query under mild pressure. A tool nobody has driven is not an asset at 3am; it's a second problem.

## See also

- [Debugging at Staff Level](./debug.md) — how to *drive* this panel when things are actively on fire.
- [Concepts — the route up](./concepts.md) — why reliability is a measured, budgeted property.
- [Observability — metrics, logs, traces](./lessons/L03-observability-metrics-logs-traces.md) — the rung these tools implement.
- [OpenTelemetry & the Observability Discipline](../opentelemetry/_index.md) · [SLOs, Error Budgets & Alerting](../slos-and-alerting/_index.md) — the deep dives.
