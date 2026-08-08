# L09 — Observability and Operating the Distributed System

> **The debugging crisis**: When a request touches ten services and something goes slow, you cannot grep your way to the answer — you need a connected story, not ten disconnected diary entries.

**Tier:** Expert  ·  **Lesson handle:** An observability plan covering trace-context propagation across every hop, top RED-method metrics with percentile framing per service, a log/trace/metric triage policy, liveness vs readiness check definitions, and a from-symptom-to-root-cause runbook.

---

## Intuition

Picture a parcel-courier network that spans a dozen depots, a handful of sorting hubs, and a final-mile crew. When a customer calls and says "my package was supposed to arrive three hours ago — what happened?" you have three fundamentally different ways to investigate.

The first is the **tracking number**. Someone stamped a unique ID on the parcel at the origin, and every depot that touched it scanned the barcode and wrote a timestamped entry. You pull up that one number and you see a complete timeline: arrived at hub A at 09:14, left at 09:31, arrived at hub B at 10:58, sat there until 13:40, left at 13:41. The delay happened at hub B. You know exactly which building to call. This is **distributed tracing** — a single identifier that travels with the request through every service, letting you reconstruct its full journey as one connected timeline of spans.

The second is the **depot throughput dashboard**. It doesn't tell you about any single parcel. It tells you that hub B has processed 4,200 parcels today, that its scan rate dropped 60% between 10:00 and 14:00, and that its average dwell time is usually four minutes but was 47 minutes during that window. This is **metrics** — aggregate numbers that tell you the health and rate of a system right now, or over a window of time. They can tell you something is wrong before any individual customer calls.

The third is the **worker's incident note** — a sticky-on-paper that one handler left in the parcel's sleeve: "conveyor belt jammed at 10:43; package diverted to manual sort." That's not aggregate, and it's not a full journey: it's a discrete fact attached to a specific moment at a specific place. This is a **log entry** — a structured record of a particular event that happened, useful when you already know where to look and need the ground-level detail.

All three are essential. The art is knowing which one to reach for first, and making sure they can talk to each other.

---

## What's actually happening

### The core problem: ten logs and no way to connect them

In a monolith, a slow request produces one stack trace from one process. You open the log, find the timestamp, scroll up a few lines, and the problem is usually visible. The moment you distribute that request across services, each service writes its own logs to its own log collector with no shared identifier. You have ten independent diaries describing different parts of the same story — but there's no sentence in any of them that says "this is the same story." You end up doing archaeology: line up timestamps, guess at causation, argue about which service was responsible. This is not debugging. This is blame assignment theater.

The fix is not better grep. The fix is a shared envelope that every service agrees to read, stamp, and forward.

### Distributed tracing: the shared envelope

A **trace** is the full record of one end-to-end request as it moves through services. A **span** is one service's segment of work inside that trace. Every span records its service name, operation, start time, duration, status, and a handful of key attributes. Spans are linked in a parent-child tree: the API gateway creates the root span, calls Service A and passes along identifiers, Service A creates a child span, calls Service B, which creates a grandchild span, and so on.

The propagation mechanism is called **trace context**. In practice, it's two small headers (a trace ID and a parent span ID) added to every outbound HTTP call, every gRPC call, and every message envelope. The receiving service reads those headers, creates a child span that knows its parent, does its work, and writes its span to a tracing backend.

The result is that when you query the tracing backend for one trace ID, you get a waterfall diagram: time on the X axis, service/operation on the Y axis. You can see at a glance that the overall request took 2.3 seconds, and that 1.9 seconds of it was Service C's database query. You didn't grep ten log files. You looked at one chart and the slow hop lit up.

```mermaid
sequenceDiagram
    participant GW as API Gateway
    participant A as OrderService
    participant B as InventoryService
    GW->>A: GET /orders, traceparent=00-4bf9...-00f0...-01
    A->>B: GET /stock/SKU-991, traceparent=00-4bf9...-a1b2...-01
    B-->>A: 200 OK, span duration 640ms
    A-->>GW: 200 OK
```
*The same trace ID travels on every hop; only the parent span ID changes, letting the backend reassemble one connected waterfall.*

The header carrying that trace ID is a real, standardized value — not an internal convention each team invents:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
```

The critical detail is that trace context must propagate **everywhere**: across synchronous HTTP and gRPC hops, but also across asynchronous message queue boundaries. A message published to a queue should carry the trace ID in its metadata or headers, so the consumer can create a child span that connects back to the producer's trace. This is the single most commonly dropped stitch in real systems. The moment trace context crosses an async hop without propagation, the trace breaks into two unconnected fragments and you're back to archaeology.

### The three signals and what question each answers

| Signal | Question it answers | Granularity | Best for |
|---|---|---|---|
| **Traces** | What happened to *this* request? | Per-request | Root-cause of a specific slow or failing request |
| **Metrics** | What is the aggregate rate/error/health *right now*? | Time series aggregate | Alerting, dashboards, trend detection |
| **Logs** | What discrete event happened at this place/time? | Per-event, per-service | Ground-level detail once you know where to look |

These three signals are complementary, not substitutes. The skill isn't picking one — it's using them in the right order for the right purpose.

When a customer reports slowness, you don't start with logs. You start with metrics to confirm the signal is real and to scope which services are behaving abnormally right now. Once you've identified the abnormal service or time window, you pull a trace from that window to find the exact slow span. Once you have the slow span, you use the span's attributes — service name, trace ID, timestamp — to pull logs from exactly that service, at exactly that timestamp, for context on why the operation was slow. Metrics → Trace → Log. The order matters because each signal scopes the next search.

The converse mistake: starting with logs when you have latency degradation affecting thousands of requests. You cannot grep your way out of a percentile problem. Log volume under load is enormous, and individual log lines don't tell you about the distribution of latency across the request population. A trace shows you one representative slow request; metrics show you the aggregate shape of the problem.

### Why averages lie and percentiles tell the truth

Suppose your "User Profile" service has an average response time of 80ms. That sounds fine. What the average hides: 90% of requests complete in 20ms, and 10% complete in 620ms. Those slow 10% are the users who feel the product is broken. They are also often the users whose requests are retried, meaning they generate more load, which makes the problem worse. The average is 80ms. The p99 is 620ms. These are different universes.

The **RED method** frames three questions per service:

- **Rate**: How many requests per second is this service handling?
- **Errors**: What fraction of those requests are returning errors (explicitly or implicitly)?
- **Duration**: How long are requests taking, expressed as *percentiles*, not averages?

Percentile framing — specifically p50, p95, p99, and sometimes p99.9 for high-traffic systems — is the baseline expectation at the expert level. An alert on average latency will fail to fire until things are catastrophically bad. An alert on p99 latency will catch the tail degradation early, when the problem is still localized.

**Tail latency has a second property**: it propagates upstream. If Service B has a p99 of 800ms, and Service A calls Service B three times per request, then Service A's p99 latency is at least 800ms (and in practice higher, because it's the worst of three independent draws from that distribution). Upstream callers fan-in the tail latency of their dependencies. This means a slow leaf service makes every service above it in the call chain slower. You detect it early by watching per-service RED metrics — the degradation appears at the leaf first, then travels up the dependency graph.

### Cascading failure and catching it early

Tail latency is the early warning. What follows, if you ignore it, is cascading failure. When Service B is slow, Service A's calls to it start taking longer. Service A has a thread pool (or connection pool, or concurrency semaphore). Those threads are now held for 800ms per call instead of 30ms. The pool fills up. New requests from Service A's callers start queuing. Queues fill. Callers time out. Timeouts trigger retries. Retries increase load on an already-slow Service B. The system locks up from the inside out.

The observability signal that catches this before it becomes a cascade: a rising p99 duration on Service B's outbound metric panel, combined with a rising queue-depth or in-flight-request count on Service A. Both of those are numeric signals on a dashboard. You can alert on them. If your alert fires on p99 > threshold, you have a window to act — scale Service B, circuit-break Service A's calls to it, shed load — before the cascade completes.

This is why observability is not a nice-to-have. Without it, you find out about the cascade when users start reporting errors. With it, you find out thirty seconds after the tail starts climbing.

### Health checks: liveness vs readiness (and the cost of confusing them)

Every service in a container orchestration system like Kubernetes exposes health check endpoints. There are two, and they serve fundamentally different purposes.

A **liveness probe** answers the question: "Is this process alive and not wedged?" It should be dead-simple — check that the process can respond at all, maybe check that internal locks or goroutines haven't deadlocked. If the liveness probe fails, the orchestrator assumes the process is stuck and restarts the container. The contract is: failure means "I am broken in a way I cannot recover from; please restart me."

A **readiness probe** answers the question: "Is this service ready to receive production traffic right now?" It can check more: is the database connection pool initialized? Has the service finished loading its configuration or caching its startup data? Is the service's upstream dependency responding? If the readiness probe fails, the orchestrator stops routing traffic to this instance, but it does **not** restart it. The contract is: failure means "I am alive but temporarily not fit for traffic; remove me from load balancing rotation until I recover."

Confusing these two has predictable failure modes. If you put dependency checks in a liveness probe, and the dependency goes down, every instance of your service will be restarted in a loop — even though the service itself is perfectly healthy and the dependency will return on its own. You've turned a degraded-service situation into a full outage of your service, triggered by your own orchestration. This is a restart loop, and it's one of the most avoidable self-inflicted wounds in a microservices deployment.

The rule: liveness probes should be trivially cheap and test only the process itself. Readiness probes may check dependencies, but should fail gracefully (route traffic away) rather than catastrophically (restart).

### The observability spectrum

Teams don't arrive at full observability overnight. The spectrum runs roughly:

**Logs only**: Every service writes text logs. You grep. Works for one service with low request volume. Breaks completely for latency diagnosis at scale.

**Logs + structured IDs**: Services emit structured JSON logs with a `correlation_id` that's threaded through from the entry point. You can grep all services for one ID. Better, but still labor-intensive, and doesn't give you timing data per hop.

**Logs + metrics dashboards**: You add per-service counters and histograms (request rate, error rate, duration distribution). You can alert on RED signals. You can see aggregate health. You still can't trace a single request through the system.

**Full distributed tracing**: You add trace context propagation. Every request is a waterfall. Slow hops are visible immediately. This is the threshold for expert-level operation.

**Correlated traces + metrics + logs with exemplars**: The fullest form. An exemplar is a specific trace ID embedded in a metric data point. When your p99 metric fires an alert, you can click on the alerting data point and jump directly to a representative trace from that window. From the trace, you can jump to logs for the slow span. The three signals are linked. Investigation that used to take forty minutes of hypothesis-generating takes five minutes of navigation.

Most production systems at scale are somewhere between "metrics dashboards" and "full distributed tracing." The direction of travel is always toward the correlated end.

---

## The workflow (copy this)

This is the from-symptom-to-root-cause order. Execute it in sequence; do not skip to logs.

1. **Receive the symptom.** A user report, an alert firing, or a dashboard anomaly. Define it precisely: which endpoint, which time window, what behavior (slow? erroring? both?).

2. **Check metrics first.** Go to your RED dashboard. Look at Rate, Error rate, and p99 Duration for the entry-point service in the affected time window. Confirm the anomaly is real and measurable. If error rate is elevated, you may have a different problem than latency — branch accordingly.

3. **Fan out the metric view.** Look at RED for every service in the call path, not just the entry point. You are looking for the service where Duration p99 first starts climbing or Error rate first spikes. The service where the signal appears earliest in the causal chain is your candidate.

4. **Pull a representative trace.** In your tracing UI, filter for traces from the affected endpoint, in the affected time window, with high duration. Open one. You should see a waterfall of spans. Find the span with the longest duration or the error status. That is the slow hop.

5. **Read the span's attributes.** The span will record the operation (e.g., a database query name, an external API call, a queue publish). It records service name and any key attributes that were set at instrumentation time. This tells you what the service was doing when it was slow.

6. **Correlate to logs.** Using the span's service name, timestamp, and ideally the trace ID as a log filter, pull logs from that service in that narrow window. You are looking for error messages, slow query warnings, lock contention notices, dependency timeout messages — the ground-level discrete events.

7. **Form a hypothesis and verify.** Based on what the span attributes and logs tell you, form a cause hypothesis. Can you verify it in the metrics? (E.g., "the database is slow" → check database-level metrics if available. "The dependency is returning 503s" → check the dependency's error rate metric.)

8. **Document and act.** Write a brief timeline: symptom observed, metric confirmed at T+N, trace pinpointed slow hop, logs identified root cause. This is the blamelessly-written incident record. It makes the next investigation faster.

---

## Produce the artifact

```
OBSERVABILITY PLAN — [Service Name / System Name]
=================================================

## 1. Trace Context Propagation

Entry point(s): [List of external-facing entry services]

Propagation points:
  [ ] HTTP/gRPC: W3C traceparent header on all outbound calls
  [ ] Message queues: trace ID in message header/metadata
  [ ] Async workers: extract context from message, create child span
  [ ] Scheduled jobs: create root span at job start

Async hops (verify each):
  - [ ] [Queue/topic name] → [consumer service]: context propagated?
  - [ ] [Queue/topic name] → [consumer service]: context propagated?

## 2. RED Metrics per Service

For each service, define and instrument:

| Service       | Rate metric name        | Error metric name           | Duration metric name (histogram)    |
|---------------|-------------------------|-----------------------------|-------------------------------------|
| [service-a]   | [e.g. http_requests_total] | [e.g. http_errors_total] | [e.g. http_request_duration_seconds] |
| [service-b]   |                         |                             |                                     |

Alert thresholds (per service):
  - p99 duration > [X]ms for [Y] consecutive minutes → page
  - Error rate > [Z]% over [W]-minute window → page
  - Rate drops > [P]% vs rolling baseline → investigate

Dashboard panels (per service tile):
  - Rate (req/s), 5-min window
  - Error rate (%), 5-min window
  - p50 / p95 / p99 duration, 5-min window
  - In-flight request count (detect queue buildup)

## 3. Log / Trace / Metric Triage Policy

Use METRICS when:
  - Alerting on aggregate health
  - Answering "is the system degraded right now?"
  - Trending over time

Use TRACES when:
  - Investigating a specific slow or failing request
  - Finding which hop in a multi-service call is responsible
  - Debugging unexpected call paths

Use LOGS when:
  - You know which service and roughly when
  - You need the discrete event detail the span doesn't carry
  - Debugging logic errors vs performance errors

Log structure requirements:
  - All logs: structured JSON (not freeform text)
  - Required fields: timestamp, level, service, trace_id, span_id, message
  - Do NOT log: PII, secrets, full request/response bodies (sample or redact)
  - Do NOT log at DEBUG in production by default — use sampling or dynamic log level

## 4. Health Checks

Liveness probe (each service):
  Endpoint: GET /healthz
  Checks: process can respond; no deadlock
  Must NOT check: databases, external dependencies
  Failure action: container restart
  Timeout: [e.g. 1s]
  Failure threshold: [e.g. 3 consecutive failures]

Readiness probe (each service):
  Endpoint: GET /readyz
  Checks: DB pool initialized, required config loaded, critical upstream responsive
  Failure action: remove from load balancing rotation (no restart)
  Timeout: [e.g. 2s]
  Failure threshold: [e.g. 2 consecutive failures]

## 5. Root-Cause Runbook (slow request)

Given: a user report or alert that a specific endpoint is slow.

Step 1 — Metrics
  Open RED dashboard for [entry service].
  Confirm p99 latency anomaly in [time window].
  Expand to all downstream services. Identify the first service where p99 rises.

Step 2 — Trace
  In tracing UI: filter endpoint=[affected], duration > [threshold], time=[window].
  Open one representative trace.
  Identify the longest-duration or error span.

Step 3 — Span attributes
  Read the span: service, operation, status, key attributes.
  Hypothesis: what was the service doing?

Step 4 — Logs
  Filter logs: service=[span service], time=[span start ± 30s], trace_id=[trace ID].
  Look for: errors, warnings, slow-query notices, timeout messages.

Step 5 — Verify and act
  Confirm hypothesis against metrics (database slowness? upstream errors?).
  Write a one-paragraph incident summary: symptom → signal → span → cause.
  Remediate or escalate.
```

---

## Pitfalls

**Pitfall 1: Dropping trace context at an async hop**
The tell: your tracing UI shows traces that end at a queue publish, with no connected consumer spans, even though the consumer clearly processed the message. The investigation breaks in two and you're back to guessing.
Fix: treat message headers/metadata as a first-class propagation channel. Extract the trace context in the consumer the same way you extract HTTP headers in a synchronous server, and create a child span. Write an integration test that asserts the consumer's span has a valid parent trace ID.

**Pitfall 2: Dashboards of averages**
The tell: your latency dashboard looks fine until users are already reporting widespread problems. The average has been stable for hours while the tail was climbing.
Fix: replace every average latency panel with p50/p95/p99 panels. Add an alert on p99, not on mean. The axiom is: the average hides the tail, and the tail is what users feel.

**Pitfall 3: No correlation IDs on logs, relying on timestamp alignment**
The tell: when diagnosing a problem, you're filtering logs from five services to the same two-second window and reading them in parallel, making educated guesses about which entries belong to the same request. Under load, dozens of requests overlap in any two-second window.
Fix: assign a correlation ID at the system boundary (API gateway, event consumer entry) and thread it through every downstream call as a log field. Even without full distributed tracing, this reduces multi-service log debugging from hours to minutes.

**Pitfall 4: Liveness/readiness confusion causing restart loops**
The tell: when a downstream dependency (database, third-party API) goes down, all instances of your service begin restarting in a loop. The orchestrator shows "CrashLoopBackOff" or equivalent. The service is perfectly healthy — but it restarts because its liveness probe checks the dependency and fails.
Fix: liveness probes must check only the process itself. Move dependency checks to readiness probes. The readiness probe failing removes instances from rotation (graceful degradation); the liveness probe failing triggers restarts (reserved for genuine process wedge scenarios). These are different failure responses and must not be conflated.

**Pitfall 5: Logging everything and finding nothing**
The tell: log storage costs are enormous. Grepping logs is slow because the volume overwhelms search tooling. Engineers stop looking at logs because there's too much noise and nothing is actionable.
Fix: log events, not state. An event is something that happened and is worth knowing: "payment rejected," "circuit breaker opened," "config reload completed." State snapshots ("request received," "about to call service X") logged on every request create noise without insight. Use sampling or dynamic log levels for high-volume trace-level logging in production. Structured fields make logs filterable; freeform prose does not.

**Pitfall 6: Alerting on causes, not symptoms**
The tell: your on-call engineer receives an alert that the database connection pool is at 90% capacity. They investigate the database. Nothing is wrong with the database. Twenty minutes later, they realize a cache missed and requests are hitting the database ten times more often than usual.
Fix: alert on symptoms that users experience — latency, error rate, availability. These are the signals that matter. Alert on internal indicators (pool size, queue depth, cache hit rate) as supporting diagnostics, not as pages. If no user is affected, it is not an emergency.

---

## Terms used

- **Observability**: The property of a system that allows you to understand its internal state from its external outputs — traces, metrics, and logs. A system is "observable" if you can answer novel questions about its behavior without deploying new code.

- **Distributed tracing**: A technique for following a single request across multiple services by propagating a shared trace context (trace ID, span ID) through every hop, producing a tree of spans that together describe the request's full journey.

- **Trace context**: The small set of identifiers — minimally a trace ID and a parent span ID — that are propagated from one service to the next, enabling spans from different services to be assembled into one connected trace.

- **Span**: A single unit of work within a distributed trace, representing one service's contribution to the overall request. A span records service name, operation name, start time, duration, status, and arbitrary key-value attributes.

- **Correlation ID**: A single identifier (simpler than full trace context) threaded through all log entries belonging to one logical request, allowing multi-service log correlation without a full tracing system.

- **Metrics**: Numeric measurements of system behavior captured over time, typically as counters and histograms. Metrics are aggregated — they describe populations of requests, not individual ones.

- **Logs**: Discrete, timestamped records of events that occurred within a service. Logs are per-event, per-service, and typically text or structured JSON. They are not aggregated; each entry describes one thing that happened.

- **RED method**: A framework for defining per-service operational metrics: Rate (requests per second), Errors (error fraction of requests), Duration (response time distribution, expressed as percentiles).

- **Percentile latency**: A latency value below which a given percentage of requests complete. The p99 latency is the value below which 99% of requests fall; the top 1% are slower. Percentiles reveal tail behavior that averages conceal.

- **Tail latency**: The latency experienced by the slowest fraction of requests (typically the p95–p99.9 range). Tail latency matters disproportionately because it is what users with slow connections or complex requests experience, and because it propagates upstream through service dependencies.

- **Health check**: An endpoint a service exposes so that an orchestration system (or load balancer) can determine whether the service is alive and/or fit for traffic.

- **Liveness probe**: A health check that answers "is this process alive and not wedged?" Failure causes the orchestrator to restart the container. Should test only the process, not dependencies.

- **Readiness probe**: A health check that answers "is this service ready to receive traffic right now?" Failure removes the instance from load balancing rotation without restarting it. May check dependencies.

- **Cascading failure**: A failure mode in which the slowness or failure of one service causes its callers to exhaust their thread/connection pools, which makes them slow or unavailable, which propagates the failure further upstream. Often triggered or accelerated by retry storms.

- **Backpressure**: The signal propagated upstream when a downstream service is saturated and cannot accept more work at the current rate. A well-designed system surfaces backpressure explicitly and uses it to throttle callers rather than collapsing.

- **Exemplar**: A trace ID embedded in a metric data point, linking an aggregate measurement to a representative concrete trace from the same time window. Enables navigation from a metric alert directly to a trace without a manual search.

---

## Going deeper

**Read:**
- Read: The conceptual section on "The Three Pillars of Observability" in any modern site reliability engineering reference — you'll recognize everything from this lesson, now with production operational context.
- Read: The W3C Trace Context specification (w3.org/TR/trace-context) — it's short and tells you exactly what `traceparent` and `tracestate` headers carry and why. Knowing the wire format demystifies propagation.
- Read: "Site Reliability Engineering" (Google) — chapters on monitoring distributed systems and alerting philosophy. The symptom-vs-cause alerting distinction comes from that tradition.

**Practice:**
- Take a system with at least two services (even toy services) and instrument them with an open-source tracing library (OpenTelemetry is the current standard abstraction; it exports to many backends). Make one service call the other. Introduce an artificial delay. Open the trace waterfall and confirm you can see the slow span without reading a single log line.
- Write a readiness probe that checks a database connection, then deliberately take the database down and observe that instances go out of rotation but do not restart. Then move that check to the liveness probe, bring the database back down, and observe the restart loop. You'll never confuse them again.
- Build a RED dashboard for a service you operate. Add p99 duration. Look at it alongside mean duration. Find a request that's in the tail but not visible in the mean. Ask why.

**Bridge to Rung 10:**
Everything in this lesson assumes you're operating a system that is already in microservices form. Rung 10 addresses a question that almost every team eventually faces going the other direction: how do you *get* to this shape incrementally from a monolith you're already running? And how do you honestly assess whether you should? The strangler-fig pattern — extract capability by capability, behind a facade, with parallel-run validation and rollback at each step — is the answer to the first question. The answer to the second question is harder. Rung 10 walks through both, and the observability machinery you built here is what makes the incremental migration safe: you run old and new paths in parallel and let the metrics tell you when the new path is behaving equivalently.
