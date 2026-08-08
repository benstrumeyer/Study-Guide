# Observability — Metrics, Logs, Traces

> Observability is the ability to ask new questions of a live system without shipping new code. This lesson teaches the three pillars — metrics, logs, traces — what each is good and bad at, and the honest founding-engineer playbook for the pillar you've owned the least.

**Tier:** Operate
**Lesson handle:** observability-metrics-logs-traces

## Intuition

Here's the distinction that matters in the interview and on the job: **monitoring answers questions you already knew to ask; observability lets you ask questions you didn't.**

Monitoring is the dashboard you built last quarter — CPU, request rate, error count. It's pre-defined. When the thing you anticipated goes wrong, the dashboard lights up and you're a hero. The problem is that the interesting outages are almost never the ones you anticipated. They're "checkout is slow but only for users in Brazil who paid with a saved card." No dashboard you built in advance has that panel.

Observability is the property of a system that lets you sit down during that incident and *interrogate it* — slice by region, by payment method, by user cohort — and get answers from data you're already collecting, without deploying a new build to add logging. The classic framing is "unknown unknowns": you can debug failure modes you never predicted.

This is your weakest pillar, and you've been honest about that. So read this as the lesson that matters most to you. The good news: observability is not a genius skill. It's a set of boring, learnable habits. The senior move isn't knowing the fanciest tracing backend — it's knowing which of the three pillars to reach for, knowing when you're flying blind, and saying so out loud with a plan instead of bluffing.

## What's actually happening

There are three pillars. Each is a different shape of data, with a different cost curve and a different superpower. You will be expected to know not just what they are, but **when to reach for which.**

### Metrics — cheap aggregate trends

A metric is a number measured over time: requests per second, p99 latency, error rate, queue depth. They're stored as time series — pre-aggregated, tiny, cheap to keep for a long time.

- **Good at:** "Is something wrong, and roughly where?" Trends, alerting thresholds, dashboards, capacity signals. You can keep a year of metrics for almost nothing.
- **Bad at:** "*Why* is it wrong?" A metric tells you error rate jumped to 5%; it cannot tell you *which* requests failed or what they had in common. Metrics are aggregates — the individual events are gone.
- **The cardinality trap (read this twice):** Metrics are cheap *because* they're low-dimensionality. The moment you attach a high-cardinality label — `user_id`, `request_id`, `email` — you no longer have one time series, you have one per unique value. A million users = a million time series. This is the single most common way teams blow up their observability bill and melt their metrics backend. Rule of thumb: metric labels should be **bounded, low-cardinality dimensions** (region, endpoint, status_code, instance), never unbounded identifiers. Identifiers belong in logs and traces, not metric labels.

### Logs — detailed discrete events

A log line is a record of one thing that happened: "order 8821 failed validation: missing shipping zip." Rich, specific, high-cardinality by nature.

- **Good at:** Detail and forensics. Once you've narrowed *where* the problem is (via metrics), logs tell you exactly *what* happened to a specific request, with all the context you chose to capture.
- **Bad at:** Aggregate trends and cost at scale. Logs are voluminous and expensive to store and index. Answering "what's my error rate" by counting log lines is slow and pricey compared to a metric.
- **Structured logging is the unlock.** A log line like `Order failed for user bob` is a dead end — you can grep it, barely. A *structured* log emits key/value fields, usually JSON: `{"event":"order_failed","order_id":8821,"user_id":"u_44","reason":"missing_zip","region":"BR","latency_ms":920}`. Now your log backend can filter, group, and aggregate by any field. This is the difference between "I can search my logs" and "I can ask my logs questions." Structured logs are most of the way to observability on their own, which is why they're the boring tool you reach for first.

### Traces — one request across services

A trace follows a *single request* as it hops through your system — frontend to API gateway to auth service to database to payment provider — and records how long each hop (each "span") took.

- **Good at:** Distributed latency and causality. "The checkout request took 4 seconds — *which service ate the time?*" A trace shows you the waterfall: auth was fast, the DB was fast, the payment call hung for 3.8s. In a microservices or multi-service system this is the only pillar that answers "where in the chain."
- **Bad at:** Being free or simple. Tracing requires instrumentation in every service and a backend to store/query spans. It also usually requires **sampling** at scale (you can't trace 100% of millions of requests), which means the specific trace you want might not have been kept.
- **It only works if context propagates.** A trace is stitched together by a **trace ID** that's generated when the request enters the system and **passed along every hop** (in headers, in message metadata). If service B doesn't forward the trace ID to service C, the trace breaks there. This is why tracing is an *adoption* problem as much as a tech problem — every service has to play along.

### The thread that ties them together: correlation IDs

The pillars are far more powerful connected than separate. Generate a **request ID / trace ID** at the edge, **propagate it** through every service, and **stamp it on every log line and every span**. Now the workflow is: metric alerts you that p99 spiked → you find a slow trace → you grab its trace ID → you pull every log line tagged with that ID across all services. You've gone from "something is slow" to "here is the exact failing request and everything that happened to it" in three moves. Without correlation IDs you have three disconnected piles of data; with them you have one navigable system.

```mermaid
sequenceDiagram
    participant Client
    participant Edge as Edge/Gateway
    participant Auth as Auth Service
    participant DB as Order DB

    Client->>Edge: request, no trace id yet
    Edge->>Edge: generate trace id abc123
    Edge->>Auth: check token (x-trace-id abc123)
    Auth-->>Edge: ok (log: trace_id abc123)
    Edge->>DB: fetch order (x-trace-id abc123)
    DB-->>Edge: slow response (log: trace_id abc123, latency_ms 3800)
    Edge-->>Client: response
```

*One trace id, generated once and forwarded on every hop, is what lets a slow-metric alert lead straight to the exact log lines that explain it.*

A minimal version of the edge hand-off from the diagram above, as middleware:

```javascript
app.use((req, res, next) => {
  req.traceId = req.headers['x-trace-id'] || crypto.randomUUID();
  res.setHeader('x-trace-id', req.traceId);
  next();
});
```

### The Golden Signals — your default metrics

When someone asks "what should I even measure?", the boring correct answer is the four Golden Signals (from Google's SRE practice). Memorize these:

- **Latency** — how long requests take (track p50/p95/p99, *and split successful vs. failed* — a fast error is still an error).
- **Traffic** — how much demand (requests/sec, or your domain equivalent).
- **Errors** — rate of failed requests (explicit 5xx, plus implicit failures like wrong content).
- **Saturation** — how full the system is (CPU, memory, queue depth, connection pool) — your leading indicator of "about to fall over."

If a service emits clean Golden Signals, you can detect and roughly localize almost any incident. They're the default dashboard. Everything else is added because a specific incident taught you to add it. (Alerting *on* these signals is its own discipline — see [SLOs and Alerting](../../slos-and-alerting/_index.md) and [Alerting That Doesn't Lie](./L04-alerting-that-doesnt-lie.md).)

## The workflow (copy this)

This is the founding-engineer playbook for standing up observability when you've never owned it end-to-end. Resist the urge to start with the fancy thing.

1. **Start with structured logs.** Make every service emit JSON logs with consistent field names (`event`, `level`, `service`, `user_id`, etc.). This is the highest leverage, lowest cost move and it works with tools you already have. Ship them somewhere queryable.
2. **Add an error tracker.** Drop in something boring and proven — Sentry is the default — to capture exceptions with stack traces, group them, and tell you which errors are new vs. recurring and how many users each hits. This alone covers a huge fraction of "what's broken" without building anything.
3. **Add basic metrics + a dashboard.** Emit the four Golden Signals per service and put them on one dashboard. Hosted (Datadog, Grafana Cloud, [New Relic](../../new-relic/_index.md)) over self-hosted when you're small — you want to debug your product, not babysit a metrics cluster.
4. **Introduce correlation IDs.** Generate a request ID at the edge, propagate it, stamp it on every log line. Cheap, and it makes the logs you already have dramatically more powerful.
5. **Add tracing only when you have a multi-service latency problem you can't solve with the above.** This is when you reach for OpenTelemetry as the vendor-neutral standard — instrument once, send anywhere. Don't lead with it. See [OpenTelemetry](../../opentelemetry/_index.md) for the deep dive.
6. **Name the gap and pull in the owner.** You're interviewing into a founding role under a Director who *owns infra*. The right move when you hit the edge of your observability competence is not to quietly guess — it's: *"We've got structured logs and Sentry, so we can answer 'what broke.' We do not have distributed tracing yet, so cross-service latency is a blind spot. I'd propose adding OTel tracing to the two services on the checkout path first — can we pair on the backend setup, since you own that infra?"* That sentence — **name the gap, name the boring proven fix, name who you'll pull in** — is the senior judgment they're hiring for. Model it deliberately. It reads as stronger than pretending you've run a tracing platform you haven't.

## Produce the artifact

Write down the **three questions you most need to be able to answer about a system you operate**, and for each, name **which pillar answers it.** This forces you to think in pillars instead of tools. A worked example:

| Question I need to answer | Pillar | Why |
|---|---|---|
| "Is the app healthy right now / are we trending bad?" | **Metrics** (Golden Signals) | Cheap aggregate trend; this is the at-a-glance health check. |
| "This specific user's action failed — what exactly happened?" | **Logs** (structured, by user_id/request_id) | Per-event detail and full context for one request. |
| "Checkout is slow — which service in the chain is eating the time?" | **Traces** | Only the trace shows the cross-service latency waterfall. |

Do your own version for a system you actually work on (even your side projects). If you find a question that *no* pillar answers, you've just found a gap in your instrumentation — that's the artifact doing its job.

## Pitfalls

- **Confusing monitoring with observability in the interview.** If you describe dashboards and call it observability, you've revealed the gap. The line is: monitoring = known questions, observability = new questions on live data.
- **Unstructured logs.** `console.log("it broke")` is not observability. If you can't filter and aggregate by field, you have text, not data.
- **High-cardinality metric labels.** Putting `user_id` or `request_id` in a metric label is the classic way to explode cost and crash the backend. Identifiers go in logs/traces; metric labels stay bounded.
- **Tracing with broken context propagation.** A trace that doesn't carry its ID across every hop is a trace that ends at the first lazy service. Tracing is an everyone-plays-along problem.
- **Leading with the fancy tool.** Standing up a full tracing platform before you have structured logs and an error tracker is backwards. Boring first, fancy when an incident demands it.
- **Logging secrets / PII.** Structured logs capture *everything you stamp on them*. Passwords, tokens, full card numbers, personal data — scrub them at the logging layer, or your debugging tool becomes a breach.
- **Over-alerting on raw metrics.** Metrics tell you something moved; that's not automatically page-worthy. Alerting discipline is a separate skill — see [Alerting That Doesn't Lie](./L04-alerting-that-doesnt-lie.md).

## Terms used

See the [dictionary](../dictionary.md) for full definitions: observability, monitoring, the three pillars (metrics, logs, traces), time series, structured logging, cardinality, span, trace ID / correlation ID, context propagation, sampling, Golden Signals (latency, traffic, errors, saturation), p50/p95/p99, error tracker.

## Going deeper

- [OpenTelemetry](../../opentelemetry/_index.md) — the vendor-neutral instrumentation standard; the deep dive on traces and propagation.
- [New Relic](../../new-relic/_index.md) — a worked example of a hosted observability platform tying the pillars together.
- [SLOs and Alerting](../../slos-and-alerting/_index.md) — turning these signals into reliability targets and pages that don't lie.
- Sibling rungs: [SLIs, SLOs, Error Budgets](./L02-slis-slos-error-budgets.md) (what to measure against) and [Alerting That Doesn't Lie](./L04-alerting-that-doesnt-lie.md) (what to do with the signals).
