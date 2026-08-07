# Observability Built In
> You can't SSH into a pod that no longer exists, so logs, metrics, and traces have to be designed into the system, not bolted on after an incident.

**Tier:** 9/10 - Expert | **Lesson handle:** `observability-built-in`

## Intuition

Picture a request that timed out for one user, once, three hours ago. In the old world, you'd SSH into "the server," `tail -f` a log file, maybe reproduce the bug locally. In a cloud-native system that request touched a load balancer, an ingress controller, four or five services, a message queue, and two databases — and the specific container instance that handled it was replaced by the autoscaler twenty minutes ago. There is no box to log into. The evidence either exists in a system built to capture it, or it's gone forever.

This is the pivot point of the whole ladder. Every earlier rung — statelessness (rung 3), containers and orchestration (rung 5), health probes (rung 6), autoscaling (rung 7), immutable infrastructure (rung 8) — makes instances disposable and interchangeable *on purpose*. That's the whole point of cattle-not-pets. But disposability has a cost: it destroys the one debugging technique that worked for decades, which was "go look at the machine." Observability is how cloud-native architecture pays that cost back. It's not optional tooling you add when things get big — it's the thing that makes disposability survivable at all.

## What's actually happening

**The three pillars, and why you need all three.**

- **Logs** are discrete, timestamped events — "what happened, in this component, at this moment." They're the richest signal per event but the hardest to correlate across services and the most expensive to store at volume.
- **Metrics** are numeric time series — request rate, error rate, latency percentiles, queue depth, CPU. They're cheap to store, cheap to alert on, and great at answering "is something wrong right now" — but they tell you *that* something is wrong, not *why*.
- **Traces** follow a single request as it hops across every service it touches, recording how long each hop took. They're the only pillar built for the specific cloud-native problem: a request that crosses process and machine boundaries.

None of the three subsumes the others. Metrics tell you your p99 latency jumped at 2:14am. Traces tell you which one of your fourteen services is responsible for that jump. Logs tell you the exact error and stack trace inside that one service. You need the dashboard, the trace waterfall, and the log line — in that order — to go from "something's wrong" to "here's the fix."

**Correlation is the whole game.** Three pillars sitting in three separate tools are three separate haystacks. The mechanism that ties them together is the **trace ID** (also called a correlation ID or request ID): a unique identifier generated at the edge — usually at the load balancer or the first service that receives the request — and then propagated on every outbound call that request triggers, typically as an HTTP header (the W3C `traceparent` header is the standardized shape) or a field on a queue message. Every service that touches the request is expected to do two things: pull the trace ID off the incoming request and attach it to (a) every log line it emits for that request and (b) every downstream call it makes. Do this consistently and a trace ID becomes a single search key that pulls the entire cross-service story: search your logs for it, and you get every log line from every service, in causal order, for that one user's one bad request.

This only works if propagation is disciplined. A single service that swallows the header instead of forwarding it creates a broken link in the chain — the trace stops there, and everything downstream becomes invisible again, right back to pre-cloud-native debugging for that hop.

**Instrumentation has to be designed in, not bolted on.** This is the "built in" in the lesson title. If you wait until after an incident to add tracing to the one service that turned out to matter, you've already lost the incident — you get to prevent the *next* one, not diagnose this one. Cloud-native teams treat instrumentation as part of the service contract: every new service ships with structured logging, a metrics endpoint, and trace propagation from its first commit, the same way it ships with a health check. **OpenTelemetry** (an open-source, CNCF-hosted standard) has become the common way to do this without locking yourself to one vendor: it defines a vendor-neutral format and SDKs for emitting all three pillars, so your instrumentation code doesn't change when you switch where the data lands.

**Structured logging, not prose.** A log line like `"user 4821 checkout failed, cart total $340"` is fine for a human eyeballing one file. It's useless for a machine trying to aggregate across a million log lines from a thousand pods. Cloud-native logging is structured — JSON, typically — with consistent field names (`trace_id`, `service`, `level`, `user_id`, `message`) so a log aggregation system can index, filter, and correlate on those fields instead of regex-parsing sentences.

**Where the data goes.** Because instances are disposable, nothing can be stored on the instance's local disk and expected to survive — that's the same statelessness argument from rung 3, applied to telemetry. Logs, metrics, and traces are shipped off-box, usually by a sidecar or node-level agent, to centralized backends built for the volume: a log aggregation platform, a metrics time-series database, a distributed tracing backend. This is itself often a managed service (rung 8's "buy the undifferentiated heavy lifting" applies directly — running your own log cluster at scale is a full-time job).

```mermaid
sequenceDiagram
    participant Client
    participant Edge as Edge / Load Balancer
    participant SvcA as Order Service
    participant SvcB as Inventory Service
    participant SvcC as Payment Service
    participant Backend as Observability Backend

    Client->>Edge: Request
    Edge->>SvcA: trace_id=abc123
    SvcA->>Backend: log(trace_id=abc123, "order received")
    SvcA->>SvcB: trace_id=abc123
    SvcB->>Backend: log(trace_id=abc123, "stock checked")
    SvcA->>SvcC: trace_id=abc123
    SvcC->>Backend: log(trace_id=abc123, "charge failed")
    SvcC-->>SvcA: error
    SvcA-->>Client: 500
    Note over Backend: One trace_id search reconstructs<br/>the full cross-service story
```
**One trace ID, generated at the edge and propagated on every hop, is the search key that reassembles a distributed request into a single story.**

> **Common misconception:** "We have logs, so we have observability." Logs alone answer "what happened in this one component." Observability is the ability to ask *arbitrary* new questions about system behavior *after the fact*, without having shipped code that anticipated the question — and that requires metrics for the "is something wrong" signal, traces for the "where" across service boundaries, and correlated logs for the "why," all tied together. A pile of unindexed, uncorrelated log files is monitoring at best, not observability.

## The workflow (copy this)

1. **Generate a trace ID at the edge.** The first component that sees an external request (load balancer, API gateway, or your outermost service) creates a trace ID if one isn't already present, and attaches it to the request context.
2. **Propagate on every hop.** Every service, when it makes an outbound HTTP call or publishes a queue message, forwards the trace ID — as a header (`traceparent` if following W3C Trace Context) or a message attribute. Treat a dropped trace ID as a bug, not a shrug.
3. **Log in structured form, every time, with the trace ID attached.** JSON logs with at minimum: timestamp, service name, trace ID, level, message, and relevant business IDs (user ID, order ID). Ship to a centralized aggregator — never rely on local disk.
4. **Expose metrics for the four golden signals** (a widely used SRE framing): latency, traffic, errors, saturation. At minimum, per service: request rate, error rate, latency percentiles (p50/p95/p99 — averages hide the tail), and resource saturation (CPU, memory, queue depth). Scrape or push these to a metrics backend on a short interval.
5. **Instrument traces at service boundaries.** Each service creates a "span" for the work it does on behalf of a trace, records start/end time, and nests spans for calls it makes to other services — this is what produces the waterfall view showing where time actually went.
6. **Wire alerts to metrics, not logs.** Alert on symptoms a human cares about (error rate over threshold, latency SLO breach) rather than on the presence of any single error log line — cloud-native systems produce a constant low hum of transient errors (a pod restarting, a retry succeeding) that are noise, not incidents.
7. **When paged, work top-down: metric → trace → log.** The metric tells you something's wrong and roughly when. The trace for a representative slow/failed request tells you which service and which hop. The log from that specific service, filtered by that trace ID, tells you the exact cause.

## Produce the artifact

Take one real (or realistic) service you operate or are designing and write:

1. A **trace ID propagation checklist**: list every outbound call your service makes (HTTP calls to other services, messages published to a queue, jobs enqueued) and confirm, for each, that the trace ID is attached. Flag any gap.
2. A **structured log line example** for one meaningful event in that service (e.g., "payment declined"), as JSON, including at minimum: `timestamp`, `service`, `trace_id`, `level`, `message`, and one business-relevant field.
3. A **four golden signals table** for that service: name the specific metric you'd track for latency, traffic, errors, and saturation, and what alert threshold would page someone.

This is the same discipline as writing a health check in rung 6 — small, concrete, and it forces you to notice the gaps (a queue publish with no trace ID, a metric nobody's actually alerting on) before an incident does it for you.

## Pitfalls

- **Treating dashboards as observability.** A dashboard answers questions you thought to ask when you built it. Real observability is answering a question you *didn't* anticipate, at 3am, by drilling from metric to trace to log — if your system can only answer pre-built dashboard questions, it's monitoring, not observability.
- **Dropping the trace ID at a boundary.** One service that doesn't forward it — often a third-party integration, a legacy service bolted on, or a fire-and-forget queue publish — breaks the chain and creates a blind spot exactly where you're most likely to need visibility (a new or fragile integration).
- **Logging to local disk and assuming it'll be there later.** The container may be gone by the time anyone looks. If it isn't shipped off-box, it doesn't exist for debugging purposes — same failure mode as rung 3's local state, applied to telemetry.
- **Alerting on logs instead of metrics.** Paging on "any ERROR-level log line" in a system that retries transient failures by design produces alert fatigue fast, and the team starts ignoring pages — which is worse than no alerting.
- **Cardinality explosions in metrics.** Tagging a metric with a high-cardinality field (user ID, request ID) turns a cheap time series into an expensive, sometimes backend-crashing one. Metrics want low-cardinality labels (service name, status code, region); traces and logs are where high-cardinality detail belongs.
- **Bolting on observability after the incident that needed it.** If instrumentation isn't part of the definition of done for a new service, the first time anyone notices the gap is during an outage — which is the most expensive possible time to discover it.
- **Sampling traces too aggressively without a plan for rare events.** Tracing every request at scale can be costly, so teams sample — but naive uniform sampling can silently drop the 1% of requests that are slow or erroring, which are exactly the ones worth having a trace for. (Tail-based sampling, which decides after the fact to keep traces that were slow or failed, addresses this but adds its own complexity.)

## Terms used

- **Logs** — discrete, timestamped event records emitted by a service.
- **Metrics** — numeric time-series data (rates, counts, gauges, histograms) used for trend and threshold-based alerting.
- **Traces** — records of a single request's path across services, broken into timed spans, used to see where time went across a distributed call chain.
- **Trace ID / correlation ID** — a unique identifier generated at the start of a request and propagated on every downstream call so all telemetry for that request can be tied together.
- **Span** — one timed unit of work within a trace, typically corresponding to one service's handling of one hop.
- **OpenTelemetry** — a CNCF-hosted, vendor-neutral standard and set of SDKs for emitting logs, metrics, and traces in a consistent format.
- **Structured logging** — logging in a machine-parseable format (typically JSON) with consistent field names, instead of free-text sentences.
- **Four golden signals** — latency, traffic, errors, and saturation; a widely used minimal set of metrics for understanding a service's health.
- **Cardinality** — the number of distinct values a metric label can take; high-cardinality labels are expensive for metrics systems and better suited to logs/traces.
- **Sampling** — capturing only a subset of traces (or logs) to control volume and cost, with tail-based sampling favoring retention of unusual (slow/failed) traces.

## Going deeper

- The **CNCF observability landscape** (rung 10 covers reading the CNCF landscape qualitatively) includes the specific tools teams commonly reach for in this space — log aggregators, metrics time-series databases, and distributed tracing backends — several of which are CNCF projects themselves.
- **W3C Trace Context** is the standardized shape for the `traceparent` header that lets trace IDs propagate correctly even across services built by different teams or in different languages.
- The distinction this lesson draws between "monitoring" (watching known signals for known failure modes) and "observability" (being able to ask new questions of a system you didn't specifically instrument for that question) is worth sitting with — it's the conceptual core of why cloud-native teams invest in this before they need it, not after.

## Check yourself

1. Why does statelessness (rung 3) make observability *harder* than it would be for a system with long-lived, pettable servers?
2. What specific mechanism ties a log line in Service A to a log line in Service B for the same user request, and where does it get created?
3. A dashboard shows p99 latency spiking. What's the next thing you look at, and what does it tell you that the metric alone couldn't?
4. Why is alerting on individual ERROR log lines usually a worse idea than alerting on an error-rate metric crossing a threshold?
5. Name one reason a team might deliberately choose not to trace every single request, and one risk that choice introduces.

<details>
<summary>Answers</summary>

1. There's no persistent machine to log into after the fact — the instance that handled a failed request may already be gone (autoscaled down or replaced), so any telemetry not deliberately captured and shipped off-box at the time is lost forever.
2. The trace ID (correlation ID), created at the edge (load balancer or first-hit service) and propagated on every outbound call as a header or message attribute; every service attaches it to its log lines.
3. The distributed trace for a representative slow request — it shows which specific service/hop in the call chain the latency actually occurred in, which the aggregate metric alone can't tell you.
4. Cloud-native systems produce a constant background rate of transient, self-healing errors (a pod restart, a retry that succeeds) that are normal, not incidents; paging on any error line causes alert fatigue and trains the team to ignore pages, whereas a rate-based threshold filters for genuinely abnormal conditions.
5. Reason: cost/volume — tracing every request at high scale is expensive to store and process. Risk: naive uniform sampling can drop exactly the rare slow/failed requests that would have been most valuable to have a trace for, unless tail-based sampling or similar is used.

</details>

## TL;DR

Disposable, ephemeral instances mean you can never again debug by logging into "the machine" — so logs, metrics, and traces have to be designed into every service from its first commit, not added after an incident proves you needed them. The three pillars answer different questions (metrics: is something wrong; traces: where across services; logs: why, specifically) and are only useful together when a trace ID, generated at the edge and propagated on every hop, ties them into one correlated story. Structured logging, low-cardinality metrics on the four golden signals, and disciplined trace propagation are the concrete mechanics; alert on metrics, drill into traces, and finish in logs.
