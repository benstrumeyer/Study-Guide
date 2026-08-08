# Debugging in Production with Observability

> **The hardest bugs don't live on your laptop**: When a failure only surfaces for 0.3% of requests in a distributed system under real load, your only debugger is the telemetry you thought to collect before the incident.

**Tier:** Expert  ·  **Lesson handle:** A production diagnosis path — which metric flagged the failure, which traces and structured log lines you correlated by trace ID, the high-cardinality attribute that isolated the cohort, and the missing instrumentation that made the investigation harder.

---

## Intuition

Imagine you are the transportation authority for a large city. One morning, commuters start reporting that their trains are arriving late — but only on certain lines, and only sometimes. You cannot stop the entire system to inspect it. You cannot board every train. You cannot reproduce the problem by standing at one platform because by the time you walk there, the train is gone and the passengers have dispersed.

What you do have: speed sensors on the track, GPS beacons on each train broadcasting position every ten seconds, automated announcements logged with timestamps, and cameras at every major station. None of these were installed for this specific problem. But if you correlate them — the GPS track showed Train 47 paused for ninety seconds near Junction B at 8:14, the platform camera shows a door sensor error, the maintenance log shows that door sensor was reported sticky last Thursday — you can reconstruct what happened without ever having been there.

That is observability in production systems. You diagnose from the instruments, not from standing at the failure point. The failure is already over; what you have is the recording.

The black-box flight recorder on an aircraft captures hundreds of parameters continuously. The pilots do not press a special button when things go wrong. The recorder runs always, capturing everything that might matter if the flight ends badly. Incident investigators never saw the cockpit during the emergency — they reconstruct the entire sequence from the recording afterward, and they piece together cause from correlation across multiple streams of data. You want to build the equivalent for your services before your next incident.

---

## What's actually happening

### The three kinds of signal, and the question each answers

Production telemetry comes in three fundamental shapes. Each answers a different question, and each is useless for the other's question. Confusing them — or trying to use one where you need another — is one of the most common expert mistakes.

**Metrics answer: "Is something wrong, and how widely?"**

A metric is a number measured over time — a count, a gauge, or a histogram summarized into rates and percentiles. Your error rate is a metric. Your p99 latency is a metric derived from a histogram. Your active connection count is a metric. Metrics are cheap: you aggregate millions of individual events into a handful of numbers per interval, and you retain them for months. Dashboards and alerts live on metrics. When your on-call phone wakes you at 2 AM, it is almost always a metric threshold that fired.

What metrics cannot do: tell you anything about a specific request. Once you have aggregated a million requests into a single error rate, the individual identity of each request is gone. A metric tells you the city has traffic, not which car is stuck and why.

**Logs answer: "What happened on this specific path?"**

A log is a timestamped record of a discrete event: a request arrived, a database query ran, a retry was attempted, an exception was thrown. Each log entry describes one thing that happened at one moment. Because logs are per-event, they preserve the particulars — the user ID, the query, the error message, the exact timestamp. This is where you find out what actually happened on the failing request.

The crucial distinction within logs: structured versus unstructured. An unstructured log line is a human-readable string: `"ERROR: failed to process request for user 12345 after 3 retries"`. It contains the right information, but a machine cannot reliably extract the user ID or the retry count without a fragile regex. A structured log emits the same event as a machine-parseable record with discrete fields: `{"level":"error","user_id":"12345","retries":3,"message":"failed to process request","trace_id":"abc123"}`. Structured logs mean you can query them — filter by `user_id`, count by `retries`, join by `trace_id` — without text parsing. In a system generating millions of log events per minute, the difference between structured and unstructured is the difference between answerable and unanswerable questions.

**Traces answer: "Where in the chain of calls did this request spend its time, and where did it fail?"**

A distributed trace follows a single request as it moves across service boundaries — from the front-end to the API gateway to the authentication service to the business logic service to the database and back. Each hop in that journey produces a span: a timed record of one unit of work with a start time, a duration, a parent span, and arbitrary key-value attributes. All the spans that belong to the same originating request share a trace ID. Assembled together, they form a waterfall: a complete picture of what happened, in what order, how long each part took, and where things broke.

Without traces, distributed systems are nearly impossible to debug. A request fails after 4,000 milliseconds — but which of the six services it touched added that latency? A metric tells you the p99 is elevated. A log line on each service tells you what each service did. But only a trace — with its parent-child span structure and shared trace ID — shows you that the authentication service called an external identity provider, that call took 3,800 milliseconds, and that is where all the time went.

```json
{
  "trace_id": "abc123",
  "span_id": "9f2e1a",
  "parent_span_id": "7c0b44",
  "service": "payments",
  "operation": "chargeCard",
  "start_time": "2026-08-07T14:23:01.100Z",
  "duration_ms": 3800,
  "status": "error",
  "attributes": { "tenant_id": "acme-42", "currency": "EUR" }
}
```

*One span in the waterfall — the shared `trace_id` is what lets you pull every service's spans and log lines for this one request.*

### Events and the unifying picture

All three signal types are specializations of the same underlying concept: an event. Something happened; here is a record of it. Metrics are events that were immediately aggregated and their individual identity discarded. Logs are events kept as individual records, typically full-fidelity. Traces are events that additionally carry relationship metadata linking them to a shared root.

The practical implication: you can derive metrics from events (count the log lines where `"status": 500`), and your trace spans are themselves structured log events with extra context. Modern observability platforms often accept a unified event stream and allow you to query it as metrics, logs, or traces depending on the question you are asking. The architecture under the hood may differ; the conceptual picture is the same.

### The expert move: correlation by trace ID

Having all three signal types is necessary but not sufficient. The expert move is correlating across them using a shared identifier — the trace ID, also called the request ID or correlation ID — to walk from a metric anomaly down to the specific failing request.

The pattern looks like this:

Your error rate metric spikes at 14:23. You know something went wrong; you know approximately when; you know the scale. Now you need to know why.

You query your trace store for traces that completed during that window with an error status. You find an exemplar — a single trace that represents the failing behavior. It has a trace ID.

You take that trace ID and search your structured logs. Every log line emitted during the processing of that request was stamped with the same trace ID. You pull them all, in timestamp order, and you have a complete narrative: every service that touched the request, every decision made, every error thrown, in sequence. The trace gives you the map; the logs give you the text.

```mermaid
sequenceDiagram
    participant OnCall as On-call engineer
    participant Metrics
    participant Traces as Trace store
    participant Logs as Log store

    Metrics-->>OnCall: error rate spike at 14:23
    OnCall->>Traces: query traces in window,<br/>status = error
    Traces-->>OnCall: exemplar trace, trace_id abc123
    OnCall->>Logs: query log lines where<br/>trace_id = abc123
    Logs-->>OnCall: ordered narrative across services
```

*The trace ID is the thread that stitches an anonymous metric spike to a specific, readable narrative of one failing request.*

Without the trace ID connecting them, the logs from service A and the logs from service B for the same user request are just two anonymous entries in two separate log streams. You might suspect they are related, but you cannot prove it. The correlation ID is the thread that stitches the story together.

### You cannot debug with data you did not collect

This is the central lesson of the rung, and it is humbling. When an incident happens, you are constrained to the telemetry that was already running. You cannot go back in time and add instrumentation. If you did not propagate a correlation ID end to end, you cannot correlate. If you logged strings instead of structured fields, you cannot filter. If you never attached the `tenant_id` or `region` or `app_version` to your trace spans, you cannot slice by those dimensions.

This means the work of production debugging happens twice: once proactively, before any incident, when you instrument your code; and once reactively, during the incident, when you read the instruments you already have. Every incident investigation that ends in "we can't tell because we don't have that data" is a design problem, not just bad luck.

The attributes that give you investigative power are high-cardinality: user ID, tenant ID, request ID, session ID, build version, deploy region, feature flag state. "High-cardinality" means the field has many distinct values — thousands or millions — which is exactly what lets you isolate a specific cohort. Low-cardinality fields (environment: production/staging, method: GET/POST/PUT) are useful for coarse slicing but cannot isolate "why is this specific tenant having problems while every other tenant is fine."

Contrast: knowing the error rate is elevated is low-cardinality signal. Knowing it is elevated exclusively for requests where `tenant_id` is in a specific set, on hosts running build version `v2.3.1-rc4`, in the `us-east` region, is high-cardinality signal that makes the diagnosis almost trivial.

Context propagation is how trace context travels across service boundaries. When Service A receives a request and creates a trace, it must pass the trace ID forward to Service B when it calls Service B. If it forgets — if it issues the outbound HTTP request without attaching the trace headers — then Service B's spans for that work become orphaned. They exist, but they are not linked to the originating trace. The waterfall has a gap. You can see that Service A made a call that took 800ms, but you cannot see what happened inside Service B during that call. Context propagation must be wired at every service boundary: outbound HTTP calls, message queue publishes, async job enqueues. It does not happen automatically unless your framework does it for you.

### Statistical reasoning: bugs that do not happen to everyone

A failure hitting 0.3% of requests is invisible to a casual reading of logs ("I checked and it looked fine") but statistically significant at scale. If you handle a million requests per day, that is three thousand failures — enough to hurt real users, enough to cost real money, but small enough that picking a random log line will almost certainly show you a success, not a failure.

Percentiles are more honest than averages here. Your average response time might be 200ms. Your p99 — the 99th percentile, the value that 99% of requests are faster than — might be 4,000ms. Those two numbers describe the same system with very different implications. The average is dominated by the fast majority; the p99 reveals the tail experience. Tail latency is what your slowest users feel. It is often where timeouts cascade, where retries compound, where systems enter failure modes.

Statistical diagnosis means asking: is the anomaly uniform across all requests, or is it confined to a cohort? A regression that affects only one geographic region, or only users above a certain account age, or only requests that touch a specific code path introduced in last Tuesday's deploy — these patterns are invisible in aggregate metrics but visible when you slice by the right high-cardinality attribute. The slice is your hypothesis; the data either confirms or falsifies it.

### Broadened evidence sources

Production debugging uses instruments beyond the usual three. Core dumps capture the entire memory state of a process at the moment of a crash — call stack, heap, variable values. They are expensive to collect and to analyze, but for crashes that are otherwise undiagnosable they can be the only source of ground truth. Crash reports from client applications serve a similar role: structured summaries of the call stack and device state at the moment of an exception on a device you do not control. Dashboards aggregate multiple metrics into a visual narrative of system health — useful for noticing correlated changes across services at a glance. Structured event logs from application frameworks (router logs, ORM query logs, background job logs) are often a separate stream from your application's own logging but carry valuable operational context.

All of these share the same property: they were recorded before you knew you would need them. Your job as an expert engineer is to treat every production incident as consuming from an already-running recording.

### The observer effect in production

Changing the system while observing it is dangerous in production in ways it never is locally. Adding verbose debug logging under load can itself cause performance degradation. Enabling expensive sampling on a struggling service might deepen the failure. Redeploying to add instrumentation changes the binary and may not reproduce the bug. In production, unlike with a debugger on a local process, you cannot freely pause and examine state. You must change observation without changing behavior.

The practical rules: add passive instrumentation (new structured fields on existing log events, new trace attributes) rather than new code paths. Increase log verbosity cautiously on a small fraction of traffic. Prefer reading existing telemetry over generating new telemetry during an active incident. Save the instrumentation additions for the fix that follows the incident.

### Sampling tradeoffs

No production system can retain every trace at full fidelity forever — the volume is too large. Sampling is how you manage this. Head sampling makes the decision at the start of a request: sample this trace, or not. It is simple but means you may not have the trace for the specific failing request. Tail sampling makes the decision after the trace completes, meaning you can decide "always keep traces that had errors" — but it requires buffering the full trace before making the decision, which is architecturally expensive.

The consequence for debugging: you may not have the exact trace for a specific failing request. You have to reason from exemplars — representative failing traces — rather than from the specific trace for the user who filed the support ticket. This is a fundamental constraint of production observability. You are doing statistical, inferential diagnosis rather than deterministic, step-through debugging. The skill is learning to be confident in that inference.

---

## The workflow (copy this)

1. **Alert fires, or anomaly is noticed.** Note the timestamp range and the metric that flagged it. What is the blast radius — how many users, what fraction of requests, which services, which regions?

2. **Scope on dashboards.** Pull up service-level dashboards for the affected time window. Look for correlated signals: error rate up, latency up, throughput change? Are other services affected, or is this isolated? Does the anomaly align with a deploy, a traffic spike, a downstream dependency?

3. **Narrow to a cohort.** Slice the metric by every high-cardinality dimension available: region, version, tenant size tier, feature flag state. Does the elevated error rate disappear when you filter to a specific region or version? If yes, you have a cohort. That cohort is your hypothesis.

4. **Find exemplar traces.** Query your trace store for traces in the affected time window with error status, filtered to the cohort if you identified one. Pick one representative failing trace. If you have a specific user complaint, try to find the trace for that request by searching for their user ID as a trace attribute.

5. **Walk the trace waterfall.** Identify which span has the error or the anomalous duration. Which service? Which operation? What is the parent span — who called into this service? What are the child spans — what did this service call before failing?

6. **Pull structured logs by trace ID.** Take the trace ID from your exemplar. Search your log aggregation system for all log lines with that trace ID. Read them in timestamp order. You now have the narrative of that specific request's journey.

7. **Slice structured logs for pattern.** Do not stop at one trace. Query for all log lines with the error condition in the affected window, aggregated by the attribute you suspect (tenant ID, region, version). Are the errors disproportionately concentrated on one value of that attribute?

8. **Localize to a service boundary and operation.** Based on the trace waterfall and log narrative, identify the specific service and operation where the failure originates. Is it a downstream dependency returning errors? A timeout? A logic error visible in the log fields?

9. **Note the missing instrumentation.** What questions could you not answer because a field was missing from a log event, a service boundary was not propagating trace context, or a key attribute was not attached to spans? Write these down. They become instrumentation tasks.

10. **Form and communicate a hypothesis.** State the cause concisely: "The `payments` service is returning 5xx for requests where the `currency` field is not `USD`, starting at 14:23, correlated with deploy `v3.1.4`. Appears to be a code path that handles non-USD currency that was broken in that deploy."

---

## Produce the artifact

```
PRODUCTION DIAGNOSIS PATH
=========================

INCIDENT SUMMARY
  Alert / anomaly:         [what metric fired, at what time]
  Time window:             [start] → [end]
  Blast radius:            [% of requests affected, estimated user count, affected regions/services]

STEP 1 — METRIC SIGNAL
  Metric(s) that flagged:  [error_rate, p99_latency, etc.]
  Threshold / change:      [from X to Y over Z minutes]
  Correlated metrics:      [what else moved at the same time]
  Isolating slice found:   [region=X? version=Y? tenant_tier=Z? — or "no slice found yet"]

STEP 2 — EXEMPLAR TRACE
  Trace ID:                [the ID of the representative failing trace]
  Failing span:            [service name + operation name where error / latency lives]
  Span duration anomaly:   [expected vs. actual]
  Error on span:           [error type / message captured on span]
  Parent span:             [who called the failing service]
  Child spans:             [what the failing service called before failing]

STEP 3 — STRUCTURED LOG NARRATIVE (from trace ID)
  Key log lines, in order:
    [timestamp] [service] [message / relevant fields]
    [timestamp] [service] [message / relevant fields]
    ...
  First log evidence of error:   [timestamp + service + message]
  Confirming fields in logs:     [user_id=X, tenant_id=Y, version=Z, etc.]

STEP 4 — COHORT ISOLATION
  High-cardinality attribute used to isolate:  [field name]
  Value(s) that show the failure:              [value(s)]
  Error rate in this cohort:                   [X%]
  Error rate outside this cohort:              [Y%]
  Conclusion:                                  [confined to cohort / not confined]

STEP 5 — HYPOTHESIS
  Failure localized to:    [service] → [operation]
  Probable cause:          [one sentence]
  Corroborating evidence:  [which log fields / span attributes support it]
  Contradicting evidence:  [anything that does not fit; none if clean]

STEP 6 — MISSING INSTRUMENTATION (for follow-up)
  [ ] [Service or boundary] was missing [field/attribute/trace context]
      → could not answer: [what question this blocked]
  [ ] [Service or boundary] logged unstructured strings instead of structured fields
      → could not answer: [what question this blocked]
  [ ] [Alert / metric] did not exist
      → would have caught: [what earlier signal was unavailable]
```

---

## Pitfalls

**Pitfall 1: No correlation IDs — you cannot stitch the request**

The tell: You have log lines from Service A and log lines from Service B that you believe are related to the same user complaint, but you have no way to prove it. You are left doing timestamp proximity guessing.

Fix: Every request entering your system should be assigned a unique trace/request/correlation ID at the entry point — the API gateway, the load balancer, the consumer of the message queue. That ID must be passed forward in every outbound call (as an HTTP header, a message attribute, a job parameter) and stamped on every log event and span emitted during the request's lifetime. This is not optional. Without it, distributed debugging is guesswork.

**Pitfall 2: Logging strings instead of structured fields**

The tell: Your logs contain all the right information, but it is embedded in human-readable sentences. To find all requests where `retries > 2`, you have to write a regex against a sentence that may be formatted slightly differently depending on which engineer wrote the log statement. Queries are slow, fragile, or impossible.

Fix: Log events as structured records. The message field is for humans; the key-value fields are for machines. Every attribute you might want to filter or aggregate on — user ID, tenant ID, error type, retry count, duration, status code — should be a discrete field, not interpolated into a string.

**Pitfall 3: Averages hiding tail problems**

The tell: Your average latency dashboard looks fine. Users are complaining. You look at average latency by service and see nothing alarming. The p99 is 8,000ms. The average is 210ms.

Fix: Replace averages with percentile histograms for latency and other bounded metrics. Alert on p99 and p95, not mean. The average is the wrong summary statistic for latency distributions, which are typically right-skewed with a long tail. Averages wash out exactly the signal you need.

**Pitfall 4: Low-cardinality data that cannot isolate a cohort**

The tell: The only dimensions you can slice your error metric by are `environment` (production/staging) and `http_method` (GET/POST). The failure is confined to a specific tenant on a specific version, but neither of those dimensions are available. You cannot isolate it.

Fix: Before the incident, attach high-cardinality attributes to your trace spans and log events: `user_id`, `tenant_id`, `account_tier`, `app_version`, `deploy_sha`, `region`, `feature_flag_state`. The cost of carrying these fields is low; the investigative value is enormous. Ask yourself: if a cohort-specific failure happened right now, could I slice to isolate it?

**Pitfall 5: Reproducing-locally tunnel vision**

The tell: You spend two hours trying to reproduce a production failure in your development environment. You cannot reproduce it. You assume the bug is not real or is "something weird with production." The incident continues.

Fix: Accept early that some production failures are not reproducible locally — they depend on scale, timing, real traffic patterns, or production-specific data. Shift your effort to reading the telemetry. Reproducing locally is a valid approach for many bugs; for production-only failures, it is often a time sink. The repro is the trace.

**Pitfall 6: Alert fatigue masking the signal**

The tell: Your on-call rotation has desensitized to the monitoring system because it fires constantly for non-critical conditions. When the real failure happens, the alert is acknowledged and dismissed before anyone reads it carefully, or it is lost in a sea of noise.

Fix: Alerts should fire on conditions that require a human action. Everything else is a dashboard. Audit your alerts periodically: for each alert, ask "what is the action when this fires?" If the answer is "nothing, we just check it," it should be a dashboard metric, not an alert. Reducing alert noise is prerequisite to trusting alerts enough to act on them.

---

## Terms used

- **Observability** — The property of a system that allows you to understand its internal state from its external outputs. An observable system can be diagnosed from its telemetry without requiring you to modify and redeploy it. Observability is a design quality, not a tool.

- **Telemetry** — The collective output a system emits about its own behavior: metrics, logs, traces, events, core dumps. Telemetry is the recording; observability is the quality of what got recorded.

- **Metric** — A numeric measurement aggregated over time — a count, rate, gauge, or histogram summary. Metrics answer whether something is wrong and at what scale, but discard individual event identity in the process of aggregation.

- **Logs (structured vs. unstructured)** — Timestamped records of discrete events. Structured logs emit each event as a machine-parseable record with discrete key-value fields; unstructured logs emit human-readable strings. Structured logs are queryable; unstructured logs require fragile text parsing.

- **Distributed trace / span** — A distributed trace follows one request across service boundaries, comprising a tree of spans. A span is one unit of work in that tree: a service handling part of the request, with a start time, duration, parent span reference, and attributes. All spans in a trace share a trace ID.

- **Trace / request / correlation ID** — A unique identifier assigned to a request at its entry point and propagated to every service and log event that handles that request. The correlation ID is the thread that stitches together all telemetry about a single request across services and time.

- **Cardinality / high-cardinality attribute** — Cardinality is the number of distinct values a field can take. High-cardinality attributes (user ID, tenant ID, session ID) have many distinct values and allow isolation of specific cohorts. Low-cardinality attributes (region: 3-4 values, HTTP method: 4-5 values) allow only coarse slicing.

- **Percentile / p99 / tail latency** — A percentile summarizes a distribution: the p99 latency is the value that 99% of requests are faster than. Tail latency refers to the latency of the slowest fraction of requests — the long tail of a right-skewed distribution. Tail latency is often where SLA violations and cascading failures originate.

- **Sampling (head vs. tail)** — Because retaining every trace at full fidelity is too expensive, production tracing systems sample. Head sampling decides whether to keep a trace at the start of the request, before it completes. Tail sampling buffers the full trace and decides afterward (allowing error-biased sampling). Both strategies mean you may not have the specific trace for a specific user complaint.

- **Blast radius** — The scope of a failure: how many users, what fraction of requests, which services, which regions are affected. Quantifying blast radius is the first step in triaging an incident — before diagnosis comes understanding of scale.

- **Cohort** — A subset of requests or users sharing a common attribute (tenant ID, version, region, feature flag state). Production failures are often cohort-specific, which is why high-cardinality slicing is essential.

- **Core dump** — A file capturing the complete memory state of a process at a moment in time, typically at a crash. Contains call stacks, heap state, and variable values. Useful for diagnosing crashes that cannot be reproduced.

- **Crash report** — A structured summary of the call stack and device state generated by an application at the moment of an unhandled exception, typically on a client device. Crash reporting frameworks collect these from users' devices and aggregate them.

- **Dashboard** — A visual display aggregating multiple metrics and time-series into a narrative view of system health. Dashboards are for exploration and situational awareness; alerts are for requiring action.

- **Context propagation (trace context)** — The mechanism by which a trace ID and span context travel across service boundaries. When Service A calls Service B, it attaches the current trace context to the outgoing call (as headers, message attributes, etc.) so Service B's spans are linked into the same trace tree. Without context propagation, trace trees are incomplete.

- **Observer effect** — The phenomenon where the act of observing a system changes its behavior. In production debugging, adding verbose logging, enabling expensive sampling, or redeploying to instrument can alter the failure conditions you are trying to observe. Passive, pre-instrumented telemetry avoids this.

---

## Going deeper

**Read:** The core intellectual framework behind this rung — treating debugging as reading a system's outputs rather than pausing and inspecting its state — is sometimes called "debugging through observability" versus "debugging through control." If you want a deeper treatment, the writings of Charity Majors on observability articulate this distinction clearly and are widely available online. The concepts of the three pillars (metrics, logs, traces) are described in the OpenTelemetry project documentation, which gives a vendor-neutral vocabulary.

**Practice:** The next time you deploy a new service or feature, add instrumentation before you ship: a correlation ID on every request, structured log fields for every error path, high-cardinality attributes on your trace spans. Do not wait for an incident. Then, when a staging environment shows unexpected behavior, practice the full diagnosis path in the artifact above. Walk from a metric anomaly to a trace to a log narrative. Notice what you cannot answer, and add the missing instrumentation.

**Bridge to Rung 10:** Every incident investigation ends with a list — the "missing instrumentation" section of your diagnosis path. Spans that lacked the right attributes. Service boundaries where trace context was not propagated. Log events that were strings instead of structured records. Alerts that did not exist for conditions that mattered. Each item on that list is not just a task; it is evidence of a design problem. The system was not built to be debuggable.

Rung 10 is about shifting that work left: designing errors to be self-describing (fail-fast, with structured context), making state cheap to inspect, building systems where the happy path and the observability path are the same path. The instrumentation gap you kept hitting during your Rung 9 investigations is the syllabus for Rung 10. When you find yourself not just closing the gap after incidents but preventing it in design reviews and architecture decisions, you are operating at the master level.
