# Serverless Architecture: Tools

> The staff engineer's instrument panel for a system with no server to SSH into — because your only window into a function is what it emitted before it vanished, the tools you wire up *before* the incident are the whole game.

Serverless takes away the two things you leaned on your whole career: a long-lived process you could attach a debugger to, and a box you could log into and poke. In their place you get a fleet of short-lived environments that appear, do one job, and are reaped — most of them before you ever knew they existed. So the toolbox here is not about *reproducing* the running system. It's about *reading the exhaust*: logs, metrics, traces, and the platform's own view of concurrency and throttling. Master these and you can reconstruct what happened to a request that lived for 40 milliseconds three hours ago. Skip them and you are guessing.

This guide assumes the vocabulary from [the route up](./concepts.md) — cold starts, warm environments, concurrency, throttling, GB-seconds, the connection problem. If a term here is unfamiliar, that's your signal to drop back to the concepts ladder.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **Structured invocation logs** (CloudWatch Logs-shaped) | *What did this one invocation do and say?* | First stop for any error, exception, or "it worked once and not the next time." |
| **Platform metrics** (invocations, errors, duration, throttles, concurrency) | *How is the function behaving in aggregate, right now vs. normal?* | The moment an alarm fires or someone says "it's slow" — before you read a single log line. |
| **Distributed tracing** (X-Ray-shaped) | *Where in the chain of functions and services did the time go, or the request die?* | Multi-hop flows, latency you can't localize, "it's slow but each function looks fine." |
| **The concurrency & throttling view** | *Am I hitting a limit, and is one function starving the others?* | Throttle errors, mysterious latency under load, a burst that "should have scaled." |
| **The cost/usage explorer** (GB-seconds, invocation counts) | *What is this design actually costing, and which function is the whale?* | Bill spikes, pre-launch sizing, the memory-vs-duration tuning loop. |
| **Local invoke / emulator** (SAM-local-shaped) | *Does my handler logic work at all before I deploy?* | Fast inner-loop iteration on pure logic — never for faithfully reproducing the cloud. |
| **Infrastructure-as-code + a deploy framework** (SAM / Serverless Framework / Terraform-shaped) | *What exactly is deployed, and can I reproduce or roll it back?* | Every change. The unit of truth is the template, not the console. |
| **The managed state machine console** (Step Functions-shaped) | *Where did this orchestrated workflow stall, and with what state?* | Any failure inside an orchestrated flow (Rung 7 territory). |

## Core tools, deeply

### Structured invocation logs

**What it is.** Every invocation writes to a log stream, and the platform stamps each one with a request ID, a report line summarizing duration, billed duration, memory used, and — crucially — whether that invocation paid an init cost (a cold start). This is the closest thing you have to a debugger.

**How a staff engineer actually uses it.** The tutorial teaches you to `print()` and go read the console. That does not scale to a thousand concurrent clones. The staff move is to log **structured JSON, one object per event, with a correlation ID threaded through from the very first entry point**, so that later you can query the logs as data — "show me every invocation for order 8842 across all six functions" — instead of eyeballing free-text. You never chase a single log stream; you query across all of them by correlation ID. You also make the **init phase log a distinct marker** so you can tell cold-start-tainted invocations apart from warm ones without guessing from the report line.

**One power move.** Log the correlation ID and the event source's own message/record ID *before you do any work* — the very first line of the handler. When something fails deep in an async chain, that one habit lets you walk backward from the dead-letter record to the exact invocation that dropped it. Retrofitting this mid-incident is impossible; the invocations you need to inspect are already gone.

**Blind spot.** Logs only contain what you chose to emit. A function that died because the *environment* was killed mid-execution (out of memory, duration timeout) may leave nothing but the platform's own terse report line — no application log, because your code never got to the `catch`. Logs also can't tell you *why* the platform reaped a warm environment; that decision is invisible to you by design.

### Platform metrics

**What it is.** The platform emits, per function, counts of invocations, errors, throttles, and concurrent executions, plus a duration distribution. These are pre-aggregated and available in near real time.

**How a staff engineer actually uses it.** You read metrics *before* logs, always — logs tell you about one invocation, metrics tell you which invocation to go find. The staff instinct is to look at **shape, not absolute numbers**: is the error rate a flat baseline or a step change? Is duration's *p99* climbing while its *p50* stays flat (a cold-start or tail-latency story) or is the whole distribution shifting right (a downstream dependency slowing down)? You alarm on **error rate and throttle count as ratios**, not raw counts, because raw counts scale with traffic and will page you at 3am for a busy Tuesday.

**One power move.** Put invocations, errors, throttles, and concurrency on a *single* dashboard with a shared time axis, so a throttle spike and an error spike line up visually. Half of serverless incidents are "errors, because throttles, because concurrency ceiling" — and that causal chain is obvious the instant the three lines are stacked and invisible when they're on three separate screens.

**Blind spot.** Metrics are aggregates. They will tell you 2% of invocations are failing but not *which* 2% or *why* — for that you need logs or traces. And a metric that looks healthy can hide a bimodal reality: a function whose p50 is fine and whose p99 is catastrophic looks "mostly OK" on an average.

### Distributed tracing

**What it is.** A trace stitches together the segments of a single logical request as it hops across API gateway, function, data store, and downstream function, showing where wall-clock time was spent and where the request errored.

**How a staff engineer actually uses it.** In a fan-out architecture, "the system is slow" is never answerable from one function's metrics — every function looks fine in isolation while the *end-to-end* request is terrible because of a serial chain or a slow dependency. Tracing is the only tool that shows you the **critical path across the whole invocation graph**. The staff move is to instrument the boundaries that matter: the outbound call to the data store, the call to the next function, the third-party API — so the trace waterfall immediately shows whether time went to *your* code, to the *network*, or to *waiting*. You also lean on tracing to make **cold starts visible as their own segment**, so you can quantify how much of your p99 is init cost versus real work.

**One power move.** Propagate the trace context across **asynchronous** hops (queue messages, stream records, events), not just synchronous calls. Most teams only trace the sync path and go blind the moment a request crosses into a queue. Threading the trace ID into the message attributes so the consuming function continues the same trace turns "the event disappeared into the queue" into a continuous waterfall.

**Blind spot.** Tracing is sampled — you are usually not capturing every request, so a rare failure may simply not have a trace. It also shows you *where* time went, not *why*; a 900ms data-store segment tells you the store was slow, not whether it was your query, a connection stall (Rung 6), or the store itself throttling.

### The concurrency and throttling view

**What it is.** The platform's own accounting of how many environments are running a given function right now, against its reserved/account concurrency limits, and a count of invocations it *refused* (throttled) because a limit was hit.

**How a staff engineer actually uses it.** This is the tool that explains the class of incident that makes no sense from logs alone: the function is healthy, the code is unchanged, yet requests are failing or lagging. You read the throttle metric against the concurrency ceiling to see whether you've hit a wall. The staff nuance is the **noisy-neighbor read**: because functions can share an account-wide concurrency pool, one function's traffic burst can throttle a *completely different, innocent* function. When function B starts throwing throttles and nothing about B changed, you go look at what A is doing.

**One power move.** Use **reserved concurrency as a blast-radius fuse**, not just a scaling guarantee — cap the concurrency of any function that talks to a fragile downstream (a relational database, a rate-limited third-party API) so that a traffic spike throttles *at the function* instead of stampeding the fragile thing behind it. You are trading some availability of that one function for the survival of the shared dependency. That's a deliberate design decision you make before the incident, encoded in the template.

**Blind spot.** The concurrency view tells you a limit was hit but not whether the *right* fix is more limit or less load — raising the ceiling on a function fronting a small database just moves the failure from "throttled function" to "toppled database" (the connection problem, Rung 6). It's a symptom gauge, not a diagnosis.

### The cost / usage explorer

**What it is.** A per-function accounting of invocation counts and GB-seconds of compute consumed, which is the raw material of the pay-per-invoke bill (Rung 8).

**How a staff engineer actually uses it.** Cost tuning and performance tuning are one knob in serverless — because compute is billed as memory times duration, and more memory buys more CPU which shortens duration, the memory setting is simultaneously a latency dial and a cost dial. The staff move is to treat the cost explorer as a **profiler**: the function burning the most GB-seconds is both your biggest bill and, often, your best latency win, and the two frequently move *together* when you retune memory. You look for the counterintuitive wins — a function that got *cheaper* when you gave it *more* memory because it finished faster.

**One power move.** Attribute cost per-function (via tagging) *before* you need to, so that when the bill jumps you can answer "which function?" in one query instead of a forensic afternoon. Then watch the ratio of *idle-cost-to-active-cost* across the fleet — a function that costs meaningful money while doing nothing (keep-warm pings, provisioned concurrency you forgot about) is often pure waste.

**Blind spot.** The explorer shows *compute* cost cleanly but hides the surrounding tax — the event sources, the data transfer, the orchestration-step charges, the logging ingestion — which for a chatty, fan-out design can dwarf the function bill itself. A function that looks cheap can sit inside an architecture that is expensive.

### Local invoke / emulator and infrastructure-as-code

**What they are.** A local runner (SAM-local-shaped) executes your handler on your laptop against a synthetic event; the IaC template plus a deploy framework (SAM / Serverless Framework / Terraform-shaped) is the single source of truth for what actually exists in the cloud.

**How a staff engineer actually uses them.** The local runner is for **tightening the inner loop on pure logic** — does the handler parse this event, does the branch fire — and nothing more. The staff engineer is ruthless about *not* trusting it for anything the cloud owns: IAM permissions, real event-source behavior, concurrency, cold starts, and the limits are all things your laptop cannot honestly reproduce (this is the local-dev gap from Rung 9). The IaC template is where the real discipline lives: **every deployed thing exists because it's in the template**, so reproducing an environment, diffing prod against staging, and rolling back are all just operations on version-controlled text.

**One power move.** Keep a **deployed dev/staging account that mirrors prod's event wiring**, and treat *that*, not your laptop, as the place you validate anything involving triggers, permissions, or scale. The teams that get burned are the ones who "tested locally, shipped, and discovered the IAM role was wrong in prod."

**Blind spot.** The emulator's fidelity gap *is* its blind spot — a green local run tells you your logic is plausible, never that the deployed function will work, because everything that makes serverless hard (permissions, limits, concurrency, real sources) is exactly what the emulator fakes or omits.

## Choosing under pressure

When the pager goes off, the wrong first tool costs you the first ten minutes. Here's the first reach for the situations you'll actually hit:

- **"Errors just spiked."** → **Metrics dashboard first**, not logs. You need to know the *shape and blast radius* — one function or the whole fleet, step-change or ramp, correlated with a throttle spike or a deploy — before you drown in individual log lines. The dashboard points you at *which* function's logs to open.

- **"It's slow, but every function looks fine."** → **Distributed tracing.** Per-function metrics are lying to you by omission; the latency is in the *chain* — a serial hop, a slow data-store segment, or cold starts stacked across the path. Only the trace waterfall shows the critical path end to end.

- **"Requests are being rejected / dropped under load."** → **The concurrency & throttling view.** This is almost always a limit — either this function's ceiling or a noisy neighbor eating the shared pool — and no amount of log-reading will show it, because the throttled invocations *never ran* and left no application logs.

- **"The bill jumped and nobody deployed a feature."** → **The cost/usage explorer, per-function.** Find the whale function, then check whether it's more invocations (an upstream retry storm, a runaway event source) or more GB-seconds each (a slowdown, a memory misconfig, or provisioned concurrency left running).

The meta-move: **metrics to localize, then logs or traces to diagnose.** Reaching for logs first is the classic junior reflex — you end up reading the exhaust of one healthy invocation while the actual failure is a throttle wall three functions away.

## Setup that pays rent

The defining truth of serverless operations: *the invocation you need to debug is already gone.* You cannot add logging after the fact and re-run it — that environment was reaped, and the next one is a different clone. So the entire discipline is front-loaded. Wire these in before you need them, because the incident is not the time to add instrumentation:

- **Correlation IDs from the true edge, threaded through every hop — sync and async.** Generate the ID at the first entry point, put it in every log line, every outbound call, every queue message's attributes, every event payload. This is the single highest-leverage thing you can do, and it is worthless if added after the incident because the requests you need to trace have already run without it.

- **Structured JSON logging with a cold-start marker.** One object per event, machine-queryable, with the init phase flagged. So that "which invocations that failed were cold-started?" is a query, not an archaeology dig.

- **A single dashboard stacking invocations, errors, throttles, concurrency, and duration percentiles** on a shared time axis — built *before* the incident, so that during it you're reading a story instead of assembling one.

- **Alarms on ratios, not counts** — error *rate*, throttle *rate* — and on the throttle metric specifically, because throttling is the failure mode that leaves no application-level trace and will otherwise be invisible until a human complains.

- **Distributed tracing turned on across the async boundaries**, with trace context propagated into messages and events, so the first traced incident isn't the one where you discover the queue hop breaks the trace.

- **Dead-letter destinations on every async source and every queue**, wired *before* you ship — because the whole point of a dead-letter target is to catch the events that failed all their retries, and a failed event with nowhere to land is simply lost. You cannot retroactively recover an event that already vanished.

- **Per-function cost tags**, so the day the bill spikes you can answer "which function" in one query.

- **Reserved-concurrency fuses on any function fronting a fragile dependency**, encoded in the template, so a traffic burst throttles safely at the function instead of toppling the database behind it.

The pattern across all of these: serverless gives you no second chance to observe a given invocation. Everything you'll want to know, you have to decide to capture *before* the request arrives. That front-loading — not any clever console trick — is the staff-level move.

## See also

- [Debugging at Staff Level](./debug.md) — how to actually use these instruments when something is on fire.
- [The route up (concepts)](./concepts.md) — the 10-rung ladder these tools serve.
- [L09 — Observability, Local Dev, and Cold-Start Mitigation](./lessons/L09-observability-and-local-dev.md) — the rung this guide operationalizes.
- [L05 — Concurrency, Scaling, and Throttling](./lessons/L05-concurrency-and-scaling.md) and [L06 — Serverless Data Stores and the Connection Problem](./lessons/L06-serverless-data-and-connections.md) — the two limits most of your instruments end up watching.
- Sibling guides: [event-driven-architecture](../event-driven-architecture/_index.md) · [message-queues](../message-queues/_index.md) · [cloud-cost-finops](../cloud-cost-finops/_index.md)
