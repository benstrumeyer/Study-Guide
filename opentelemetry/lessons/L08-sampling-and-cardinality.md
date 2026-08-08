# Sampling & Cardinality

> **The two great cost levers**: head sampling decides cheap and blind at trace start; tail sampling buffers everything and keeps what matters; cardinality is the metric-label bomb that can take down your backend before anyone notices.

**Tier:** Advanced  ·  **Lesson handle:** A sampling-and-cardinality decision doc for one service — strategy chosen with the keep-errors-and-slow rule, plus a metric label audit table with every high-cardinality label flagged and assigned a concrete fix.

---

## Intuition

Imagine a chain of convenience stores spread across a city, each with a security camera system. The cameras record continuously, but storage is expensive, and the footage from most hours of most days is perfectly boring — nothing happens. So the security team faces a choice.

The first approach is simple: record every tenth minute, regardless. From 9:00 to 9:01, save it. From 9:01 to 9:10, discard it. From 9:10 to 9:11, save it. The rule is cheap, requires no hardware beyond the cameras themselves, and produces a manageable archive. The problem, of course, is that you chose the one-in-ten minutes to keep before anything happened. If a break-in occurs at 9:04, you discarded that footage. You made the decision at the wrong time — before the event, without any knowledge of what was about to unfold. This is head sampling.

The second approach is more sophisticated. Every camera keeps a rolling buffer of the last five minutes of footage in memory — always recording, never immediately saving to long-term storage. But the camera is also connected to a motion sensor. When the sensor fires, the system looks at what just happened in the buffer and decides: that motion event was significant, save the footage. If nothing interesting happened, the buffer silently discards itself after five minutes. You still don't save everything, but you save the footage you actually care about. The trade-off is that you now need memory for those rolling buffers, you need the motion sensor logic, and every camera has to be networked so the whole system can coordinate. This is tail sampling.

The cardinality problem is a different kind of cost trap — less about volume and more about structure. Think of a library catalog. Each book has a card, and cards are organized by author, genre, and subject. That system works fine. But imagine someone decided to add a card for every single sentence in every single book, indexed by the exact text of that sentence. Suddenly you don't have thousands of cards — you have millions. The catalog collapses under its own weight, and finding anything takes forever. This is what happens when you add a per-request label to a metric: you've turned one metric into millions of time series, and your metrics backend is now that collapsing card catalog.

---

## What's actually happening

### Why sampling exists at all

A busy microservices application can process tens of thousands of requests per second. Each request might touch a dozen services, each producing several spans. A trace for a single request might have thirty spans. At ten thousand requests per second, that's three hundred thousand spans per second — every second, continuously. Even at a modest cost per span for storage, network, and indexing, the numbers accumulate quickly. For a large organization, keeping every single span is not just expensive — it may be physically impractical given storage and ingestion limits.

Sampling is the practice of keeping only a representative subset of traces to control this volume. Done well, sampling lets you maintain observability — the ability to investigate any question — without keeping every data point. Done poorly, sampling silently destroys the exact traces you need most.

The core tension in any sampling strategy is this: you want to keep fewer traces to save money, but you want to keep the right traces to actually understand your system. A strategy that keeps ten percent of traces randomly is very good at the first goal and very bad at the second.

### Head sampling: deciding blind

Head sampling makes its decision at the start of a trace — when the root span is created, before any downstream service has done any work, before any errors have occurred, before the response time is known. The sampler runs a simple rule (often just "generate a random number and keep the trace if it falls below the sampling rate") and records its verdict in the sampling flag bit inside the traceparent header.

That flag travels with the trace. Every downstream service that receives the traceparent reads the flag and respects it. If the root decided to drop this trace, every child service also drops its spans. The decision is consistent and cheap — no buffering, no coordination, just a bit flipped at the start. This is the main virtue of head sampling: it is stateless, fast, and trivially distributed. The SDK handles it with a single configuration value, and no Collector infrastructure is needed.

The fatal weakness is equally clear: the sampler decides blind. A trace that will result in a five-hundred error, a three-second timeout, or a deadlock is, at trace creation time, indistinguishable from a trace that will succeed in fifty milliseconds. The sampler has no way to know. At a ten-percent sampling rate, roughly ninety percent of your error traces are discarded — the ones that are most valuable for debugging.

Head sampling is not useless. For high-volume, low-value traffic — health checks, trivial read endpoints, chatty background processes — keeping a small fraction is entirely reasonable. The problem is treating it as your only strategy across all traffic.

### Tail sampling: deciding after the fact

Tail sampling flips the order of operations. Instead of deciding at trace start, you buffer all the spans of a trace until the trace completes — or until a timeout fires — and then apply a policy to the completed picture. Did any span in this trace have a status of error? Keep it. Did any span exceed a latency threshold? Keep it. Was this otherwise a perfectly boring success? Sample it down to whatever rate is appropriate.

The result is dramatically better signal preservation. Every error trace survives. Every slow outlier survives. The traces that get dropped are the ones where everything worked fine — which are typically the least useful for debugging. Your sampling rate might still be ten percent overall, but the ten percent you keep is far more informative than a random ten percent would be.

The cost is infrastructure complexity. Tail sampling requires that all spans for a given trace reach the same decision point — typically a Collector gateway — because the policy logic needs to see the whole trace before deciding. If spans for trace `abc123` arrive at two different Collector replicas, neither one can evaluate the full trace. This means the Collector gateway tier needs either sticky routing (all spans for a trace always go to the same replica) or a distributed buffering mechanism. It also means the gateway needs memory to hold all the in-flight spans while traces are completing, which can be substantial under high load.

The right deployment pattern is a two-tier Collector topology. An agent Collector runs close to each service instance — lightweight, handling local batching and forwarding. The gateway Collector tier receives all traffic, routes by trace ID to ensure co-location, buffers for tail sampling, and exports to the backend. This is not a beginner configuration, but it is the mature default for production systems where debugging errors actually matters.

### The relationship between the two: they can coexist

Head sampling and tail sampling are not mutually exclusive. A common production configuration runs head sampling first at the SDK to discard a high fraction of genuinely low-value traffic — health checks, for example — and then routes what survives to a tail-sampling gateway that makes final decisions based on trace outcomes. This two-stage approach controls volume at the source while preserving the ability to keep everything interesting that makes it through.

The key is being intentional about which traffic gets head-sampled and at what rate. Head sampling is dangerous when applied uniformly across all traffic because it does not distinguish boring from important. If you must use only head sampling (because you lack the infrastructure for a stateful gateway), the practical mitigation is to keep your sampling rate high enough that you have decent statistical coverage of errors — though you are always accepting a blind spot.

```mermaid
flowchart TD
    Q1{"Genuinely low-value traffic?<br/>(health checks, trivial pings)"} -->|Yes| A["Head-sample at a low rate,<br/>drop before any downstream cost"]
    Q1 -->|No| Q2{"Gateway Collector available<br/>for stateful buffering?"}
    Q2 -->|No| B["Head-sample at a high rate —<br/>accept the blind spot on errors"]
    Q2 -->|Yes| C["Route to tail-sampling gateway:<br/>keep errors, keep slow, sample the rest"]
```
*The decision procedure behind "head-sample the boring traffic, tail-sample everything you'd need to debug."*

### Cardinality: the ambush that arrives on your billing page

Cardinality is one of the most frequently misunderstood concepts in observability, and the misunderstanding is expensive.

A metric is not a single number. A metric is identified by its name plus all of its attribute key-value pairs together. Every unique combination of attribute values is a separate time series — a separate stream of data points that gets stored, indexed, and queried independently. This is by design: it is what allows you to ask "what is the error rate specifically for GET /users requests in the EU region?" and get a precise answer.

The cardinality of a metric is the count of those unique combinations. A counter named `http.requests.total` with one attribute `http.method` having values `GET`, `POST`, `PUT`, `DELETE`, and `PATCH` has a cardinality of five. Five series. Perfectly manageable.

Now add `http.route` with values like `/users`, `/products`, `/orders`, `/health`. That is roughly twenty combinations. Still fine.

Now someone — well-intentioned, curious about per-user performance — adds `user_id`. Your application has a million users. You now have twenty million series for that one counter. Not twenty. Twenty million. Every unique user_id combined with every route and method creates its own time series, stored forever, queried across by your dashboards, and charged by your metrics vendor.

Most metrics backends have limits on cardinality. Some enforce hard limits and drop series above the threshold. Others allow it but charge proportionally. In either case, a cardinality bomb like this one can saturate ingestion pipelines, slow every query against that metric to a crawl, and produce a billing shock that arrives at the end of the month after the label was shipped.

### What makes a label high-cardinality

The tell is simple: if the set of possible values for the label is unbounded or grows with traffic, it is high-cardinality. Some common offenders:

**User identifiers** — user IDs, session IDs, customer UUIDs. These grow without bound as your user base grows.

**Request identifiers** — trace IDs, request UUIDs, correlation IDs embedded in labels. There is a new one for every single request.

**Raw URLs with embedded identifiers** — `/users/8472/orders/9183` instead of the route template `/users/{id}/orders/{id}`. Every unique combination of user and order creates a new series.

**Raw error messages** — if you put the full exception message text into a metric label, every unique message text is a new series, and error messages often contain variable data (object IDs, timestamps, connection strings).

**Anything with sub-second granularity** — timestamps, latencies expressed as exact values.

None of these values are meaningless. You often genuinely want to know which user had slowness, which exact request UUID failed, which raw URL had errors. The problem is that metrics is the wrong place to ask that question.

### The fix: push high-cardinality to traces and logs

The reason high-cardinality data is expensive on metrics is structural: every unique combination of attribute values becomes a separately stored, separately indexed time series. That's the price you pay for the ability to filter and aggregate metrics efficiently at query time.

Traces and logs do not work this way. A span attribute with a unique user ID per request does not create a million separate stored data structures. It creates one attribute on one span record. Finding all spans for a user involves a text index or a filter scan, not a series explosion. Logs are the same: a structured field `user_id: 8472` on a log record is just a field. It is cheap.

So the pattern is: use metrics for what they're good at — stable, low-cardinality signals you want to alert on and dashboard in aggregate. Use traces and logs for the high-cardinality detail that lets you investigate a specific incident. These two layers complement each other.

When you find a cardinality bomb in a metric label, the fix is one of two things:

1. **Bound the label** — replace the high-cardinality value with a categorized one. Instead of the raw URL `/users/8472/orders/9183`, use the route template `/users/{id}/orders/{id}`. Instead of the raw error message, use the error class name. You lose some specificity but contain the series explosion.

2. **Move it to traces** — remove the label from the metric entirely, and ensure the value exists as a span attribute on the corresponding trace. When you want to investigate a specific user or request, you query traces with that attribute. The metric tells you something is wrong; the trace tells you who it happened to.

Both approaches are often used together. The metric carries bounded, alertable signals. The trace carries the full context for investigation. This is not a limitation — it is the architecture working as intended.

### The spectrums worth understanding

Head versus tail sampling is not a binary choice of bad versus good. The right answer depends on your infrastructure maturity, your traffic profile, and your debugging needs. A small service with low traffic and a simple deployment might be fine with head sampling at a high rate. A large service with complex distributed infrastructure and a need to investigate every error needs tail sampling at the gateway.

Similarly, cardinality is not a binary of safe versus bomb. A label with fifty possible values is different from a label with fifty million. The question is always: what is the realistic upper bound on the number of unique values, and does it stay bounded as the system scales? Labels with ten values are fine. Labels with ten thousand need scrutiny. Labels with unbounded values need to be moved or eliminated.

---

## The workflow (copy this)

**Goal:** Produce a sampling-and-cardinality decision doc for one service that can be code-reviewed, stored in the repo, and revisited when the architecture changes.

**Step 1: Classify your traffic types.**
List the distinct categories of requests your service handles. For each one, characterize it: high volume or low, business-critical or background, likely to error or stable, latency-sensitive or tolerant. This classification drives the sampling strategy per traffic type.

**Step 2: Choose a sampling strategy per traffic type.**
For each traffic category, decide:
- Should this traffic be head-sampled at the SDK? If yes, at what rate? (Only if it is genuinely low-value and you are comfortable losing all its errors.)
- Should this traffic flow to a tail-sampling gateway? If yes, write the policy rule: "always keep traces where any span has status = error; always keep traces where total duration exceeds X; sample down to Y% for everything else."
- Are both stages appropriate? (Head-sample health checks at 0%; route all other traffic to tail sampling.)

Document the rules explicitly. Vague rules ("keep the interesting ones") do not translate into Collector configuration.

**Step 3: Verify the sampling flag propagation.**
If you are using head sampling, confirm that the sampling flag in traceparent is read and respected by all downstream services. A trace where the root decided to drop but a child service independently decided to keep produces orphaned spans — spans with no corresponding trace — which are noise in your backend. If you are using tail sampling at the gateway, confirm that all spans for a given trace are routed to the same Collector replica (trace-ID-based routing or consistent hashing).

**Step 4: Enumerate every metric your service emits.**
Pull the list of metrics from your SDK configuration, auto-instrumentation output, and any custom instruments in the codebase. For each metric, list its name and every attribute it carries. This is your raw audit input.

**Step 5: For each metric attribute, assess cardinality.**
For each attribute on each metric, answer: what is the realistic upper bound on the number of unique values? Is this bound stable as traffic scales? Is this bound stable as the user base grows? Label the assessment: low (fewer than a few hundred), medium (a few hundred to a few thousand), high (tens of thousands or more), or unbounded (no practical limit).

**Step 6: Flag every high or unbounded attribute as a cardinality bomb.**
For each flagged attribute, assign one of the two fixes: (a) bound it — specify what the bounded version looks like, or (b) move it to traces — confirm that the same value exists as a span attribute somewhere in the trace for this request.

**Step 7: Write the decision doc.**
Combine the outputs of steps 1–6 into a single document: the sampling strategy section (traffic categories + rules) and the metric label audit table (metric name, attribute name, cardinality assessment, fix assigned). This is your artifact.

---

## Produce the artifact

The following template is the full sampling-and-cardinality decision doc. Fill in each section for your service.

```markdown
# Sampling & Cardinality Decision — [Service Name]

_Last updated: YYYY-MM-DD  |  Author: [name]  |  Reviewed by: [name]_

---

## Sampling Strategy

### Traffic Classification

| Traffic Type        | Volume  | Business-Critical | Error-Prone | Latency-Sensitive |
|---------------------|---------|-------------------|-------------|-------------------|
| [e.g. POST /orders] | High    | Yes               | Yes         | Yes               |
| [e.g. GET /health]  | High    | No                | No          | No                |
| [e.g. batch job X]  | Low     | Yes               | Sometimes   | No                |

### Sampling Rules

**Head sampling (SDK-level):**
- [Traffic type]: [rate]% — rationale: [e.g., "health checks, zero debug value"]
- [All other traffic]: routed to tail-sampling gateway without SDK-level drop

**Tail sampling (Collector gateway):**
- KEEP: any trace where at least one span has status = error
- KEEP: any trace where root span duration exceeds [X] ms
- SAMPLE DOWN: all remaining traces to [Y]%

**Propagation check:**
- [ ] All downstream services read and respect the sampling flag in traceparent
- [ ] Tail-sampling gateway routes by trace ID (consistent hashing or sticky routing confirmed)

---

## Metric Label Audit

| Metric Name              | Attribute         | Cardinality   | Assessment  | Fix                                      |
|--------------------------|-------------------|---------------|-------------|------------------------------------------|
| http.server.duration     | http.method       | ~5            | Low         | Keep as-is                               |
| http.server.duration     | http.route        | ~50           | Low         | Keep as-is                               |
| http.server.duration     | http.status_code  | ~10           | Low         | Keep as-is                               |
| http.server.duration     | user_id           | ~1,000,000    | BOMB        | REMOVE — user_id exists as span attribute|
| db.client.duration       | db.statement      | Unbounded     | BOMB        | BOUND — use db.operation (SELECT/INSERT) |
| app.payments.total       | payment_uuid      | Unbounded     | BOMB        | REMOVE — payment_uuid on span attribute  |
| app.cache.hits           | cache_key         | ~500          | Medium      | Monitor growth; consider bounding        |

### Bombs Summary

| Metric              | Label         | Fix Type      | Bounded Value / Span Attribute Location         |
|---------------------|---------------|---------------|-------------------------------------------------|
| http.server.duration| user_id       | Move to trace | Span attr `enduser.id` on server span           |
| db.client.duration  | db.statement  | Bound         | Replace with `db.operation` (verb only)         |
| app.payments.total  | payment_uuid  | Move to trace | Span attr `payment.id` on payment-create span   |

---

## Sign-off

- [ ] Sampling rules translated into Collector gateway tail-sampling processor config
- [ ] Cardinality bombs removed from metric instruments in code
- [ ] Bounded label values confirmed against semantic conventions where applicable
- [ ] High-cardinality values confirmed present as span attributes on traces
```

---

## Pitfalls

**Pitfall 1: Head sampling that discards all your error traces**

The tell: your error rate in metrics shows incidents, but when you go to investigate in traces, you find almost no error traces. The sampling rate is low (say, five percent) and most errors fell in the ninety-five percent that was discarded before anything happened.

Fix: Head sampling should only be applied to traffic where you are genuinely comfortable losing all the errors — health checks, trivial pings, truly boring read paths with no debugging value. For any endpoint where you will ever want to investigate a failure, route to tail sampling. If you have no tail-sampling gateway, raise your head sampling rate to something where error coverage is acceptable for debugging — accepting that this partially defeats the cost savings.

---

**Pitfall 2: Tail sampling deployed at the agent instead of the gateway**

The tell: you configured a tail-sampling processor in your per-host agent Collector. Traces appear fragmented — some spans are present, others are missing, and the trace waterfall has gaps. Your tail-sampling policies are not working correctly.

Fix: Tail sampling requires seeing the complete trace before making a decision. An agent Collector only sees the spans produced by the one service it is co-located with. It cannot see spans from upstream or downstream services, so it cannot evaluate the full trace. Tail sampling belongs in a gateway Collector that receives spans from all agents. Move the tail-sampling processor there, configure trace-ID-based routing to ensure all spans for a trace reach the same gateway replica, and simplify your agent to batching and forwarding only.

---

**Pitfall 3: Unbounded metric labels shipped to production**

The tell: your metrics backend starts reporting high series counts. Queries against the affected metric become slow. The bill at the end of the month is significantly higher than expected. By the time this is discovered, the label has been in production for weeks.

Fix: Audit metric labels before shipping, not after. The question "what is the upper bound on unique values for this attribute?" should be asked at code review time for any new metric instrument. Establish a cardinality budget and enforce it via Collector processors or backend-side limits. The best time to catch a cardinality bomb is in a pull request, not on a billing page.

---

**Pitfall 4: Failing to template raw URL paths**

The tell: a metric with `http.route` or a similar URL attribute is showing thousands of distinct values in the backend. Each unique resource ID embedded in the path — `/users/8472`, `/orders/9183` — is being treated as a distinct route.

Fix: The `http.route` attribute must use the route template, not the resolved path. `/users/{id}` is the right value; `/users/8472` is the wrong value. Most well-configured auto-instrumentation handles this correctly, but custom middleware or hand-crafted metrics often get it wrong. Check your actual exported values against expected templates. If your framework does not produce route templates, extract the pattern from your router's configuration and record it explicitly as a metric attribute.

---

**Pitfall 5: Sampling logs and metrics as if they were traces**

The tell: someone proposes "sampling the logs too — we'll keep one in ten log lines, same as traces." Or a cost-cutting measure drops twenty percent of metric data points at the Collector.

Fix: Logs and metrics do not work like traces. A trace is a coherent unit — a whole trace is meaningful, a partial trace is confusing. Dropping spans from a trace produces an incomplete picture that is harder to read than no trace at all. But logs and metrics are not coherent units in the same way. Dropping metric data points breaks rate calculations and percentile estimates. Dropping log lines breaks the ability to reconstruct what happened. The cost levers for logs are structured queries and retention policies; the cost lever for metrics is cardinality control. Sampling by line or data point is not a safe substitute for either.

---

**Pitfall 6: Assuming "we'll just keep everything" is a safe default**

The tell: a team argues that sampling is an optimization to worry about later, and for now they will simply ingest all traces at full fidelity. This seems reasonable at early scale. At production load, the telemetry bill arrives.

Fix: Build sampling into the architecture before production load hits, not after. It is significantly harder to retrofit a tail-sampling gateway into a production topology under pressure than to include it in the initial design. The cost of full-fidelity telemetry scales roughly linearly with traffic; the bill at production load can be orders of magnitude higher than at development or staging load. Plan for it. The sampling-and-cardinality decision doc is not a premature optimization — it is a necessary design artifact.

---

## Terms used

- **Sampling** — keeping only a subset of traces to control telemetry volume and cost; every sampling strategy must balance cost reduction against the risk of discarding the traces you need most.

- **Head sampling** — deciding to keep or drop a trace at its start, before the outcome is known; cheap and stateless, built into the SDK and propagated via the sampling flag, but fundamentally blind to errors and outliers.

- **Tail sampling** — buffering a full trace and deciding to keep or drop it only after completion, based on what actually happened; preserves errors and slow outliers, but requires a stateful gateway Collector with trace-ID-based routing.

- **Sampling flag** — the bit in the traceparent header that records the sampling decision made at trace start; downstream services read this bit and respect it so the whole trace agrees on keep or drop.

- **Cardinality** — the count of unique attribute-value combinations for a metric; each unique combination is a separate stored time series, so cardinality directly drives storage cost, query performance, and ingestion limits.

- **Cardinality bomb** — a metric label whose set of possible values is unbounded or grows with traffic (user IDs, request UUIDs, raw URLs with embedded identifiers), causing series explosion when shipped to a metrics backend.

- **Time series** — a single stream of a metric's values over time, uniquely identified by the metric name plus one specific combination of all its attribute values; the unit that metrics backends store, index, and charge for.

- **Span attributes** — key-value pairs on a span describing the work; the right home for high-cardinality data like user IDs, request identifiers, and full URL paths because each attribute lives on one span record rather than creating a separate stored series.

- **Agent (deployment pattern)** — a Collector running close to an application (sidecar or per-host daemon) for local batching and forwarding; not appropriate for tail sampling because it cannot see the full trace.

- **Gateway (deployment pattern)** — a central Collector tier that receives from agents and does stateful work including tail sampling; requires trace-ID-based routing to ensure all spans for a trace reach the same replica.

- **OTLP** — the OpenTelemetry Protocol, the native wire format for transmitting telemetry between SDKs, Collector agents, and gateway tiers.

- **Processor** — the Collector stage that transforms the stream; tail-sampling policies live in a processor at the gateway tier.

- **Trace waterfall** — the UI rendering of a trace as nested time bars; gaps and orphaned spans in the waterfall are a common symptom of broken sampling configuration.

- **Semantic conventions** — OTel's standardized attribute name dictionary; using `http.route` with the correct template format (not raw paths) is a semantic convention rule that also prevents cardinality explosions.

---

## Going deeper

**Read:**
The OpenTelemetry documentation on the tail-sampling processor in the Collector describes the available policy types — status-code, latency, and probabilistic policies — and how to combine them. Reading the configuration schema is the concrete next step after understanding the concepts here. The W3C Trace Context specification explains the exact bit encoding of the sampling flag in traceparent if you want to understand how propagation works at the wire level.

**Practice:**
Take one real service — or a representative service from your organization — and work through the full artifact template above. The metric label audit is particularly valuable to do for real, because cardinality bombs are often already present in production metrics and nobody knows they are there. Pull the actual exported metric names and attribute keys, estimate cardinality for each, and flag anything suspicious.

Run the Collector locally with a tail-sampling processor configured to keep status-error traces and drop everything else, and confirm with a test request that an error trace survives while a success trace is dropped. This hands-on verification makes the buffering mechanics concrete in a way that description alone cannot.

**Bridge to rung 9:**
With sampling controlled — errors and slow traces preserved, cardinality bombs defused — you have the right data arriving at your backend. The next question is how to turn that data into answers under pressure. Rung 9 is about instrumenting backward from the questions you will ask during an incident: what does the SLI/SLO/error-budget model look like for this service, what does a burn-rate alert tell you about urgency, and how do you move fluently from an alert firing to a trace showing the slow span to the correlated logs explaining why it was slow. The data discipline of rung 8 is the foundation; the investigation fluency of rung 9 is what makes that data actionable.
