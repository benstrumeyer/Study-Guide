# Microservices: Tools

> The staff engineer's instrument panel for a system that runs across many processes — because in a distributed system, no single machine's logs hold the answer, and the incident is not the time to start instrumenting.

In a monolith, your debugger and a stack trace are usually enough — the whole story lives in one process. The moment you split into services, that story fragments across N machines, and the tools that matter change completely. The instruments here are not "nice to have observability." They are the only way you can answer basic questions — *where did this request go, which hop was slow, why did the order never ship* — because the [operational tax](./concepts.md) you pay at every boundary is precisely the loss of the free, in-process observability you used to take for granted. This page is about the panel you watch and the moves a staff engineer actually makes with it.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Distributed tracing** | "Where did *this one request* spend its time, and which hop failed?" | A specific slow or failed request that crossed service boundaries |
| **Metrics + RED dashboards** | "What is the aggregate rate, error rate, and latency *right now* — and is the tail moving?" | Watching health, catching a trend, deciding if there *is* an incident |
| **Structured logs** | "What discrete event happened *here*, with what fields?" | You already know the service and want the local detail a span didn't carry |
| **Service dependency map / topology view** | "Who calls whom, and what is downstream of this failure?" | Blast-radius reasoning; finding the real source of a cascade |
| **Service mesh / sidecar telemetry** | "What is happening on the wire between services — retries, timeouts, mTLS, east-west traffic?" | Network-level failures the app code can't see |
| **Health checks (liveness / readiness)** | "Should the platform restart this, or just stop routing to it?" | Wiring how the platform reacts to a sick instance |
| **Load & chaos testing** | "How does this behave under pressure or when a dependency dies?" | *Before* production — proving resilience assumptions are real |
| **Correlation IDs** | "Which log lines, across all services, belong to the same request?" | The connective tissue that makes every other tool joinable |

## Core tools, deeply

### Distributed tracing

**What it is.** A trace stitches one request's journey across every service into a single connected timeline. Each hop is a *span* with a start, a duration, and a parent; a shared trace context is propagated from the edge inward so the gateway, the order service, the inventory service, and the payment call all report spans under one trace ID. The result is a waterfall you can read top to bottom.

**How a staff engineer actually uses it.** Not "turn on tracing and browse." You sample aggressively but keep *tail-based* retention for the requests that matter — the slow ones and the errored ones — because the 99th-percentile request is the one you'll be paged about, and head-based sampling throws it away. You go straight to a trace for a *specific* bad request (pulled from a customer complaint, a log line, or a metric anomaly) and read the waterfall for the longest span or the span that carries an error tag. In a fan-out, you look for the span that's serial when it should have been parallel, or the one downstream call that's quietly retrying three times inside its parent.

**One power move.** Attach business-meaningful attributes to spans — order ID, tenant, endpoint, "cache hit/miss" — so a trace search can answer "show me every slow request *for this one enterprise customer*" instead of "show me slow requests." That turns tracing from a latency tool into a targeted forensics tool.

**Blind spot.** Tracing tells you *where* time went, never *why*. A span that took 900ms tells you the hop was slow; it does not tell you the GC paused, the connection pool was exhausted, or a lock was contended. And an *un-instrumented* hop is invisible — the trace shows a gap you'll mistake for the caller being slow. Tracing also can't see the request that never started because the caller's circuit breaker was already open.

### Metrics and the RED dashboard

**What it is.** Aggregate time-series counters and histograms per service. The house framing from [Rung 9](./lessons/L09-observability-and-operating-the-system.md) is **RED — Rate, Errors, Duration** — the three numbers that tell you a service's health at a glance.

**How a staff engineer actually uses it.** You watch **percentiles, never averages.** The average hides the tail, and the tail is what users feel and what propagates backpressure upstream as one slow dependency fills every caller's queues. p50 tells you the typical experience; p99 and p99.9 tell you whether you're about to cascade. You watch *duration as a distribution over time*, so a widening gap between p50 and p99 warns you of the "slow, not down" failure long before an error-rate alert would fire. You alert on symptoms users feel (error rate, latency SLO burn) rather than causes (CPU), because the causes are many and the symptoms are few.

**One power move.** Put the *client's* view of a dependency next to the dependency's own view on one board. When the payment service reports p99 of 40ms but the order service's *outbound* call to payment reports p99 of 4 seconds, the gap is the network, the connection pool, or the queue — and you've localized the fault to the wire in one glance instead of an afternoon.

**Blind spot.** Metrics are aggregates; they can tell you *that* 2% of requests error but never *which* request or *why this one*. You cannot drill from a spiked counter to a single failing call — for that you need a trace or a log. Metrics also lie by omission: a cardinality you didn't think to label (per-tenant, per-endpoint) simply isn't there when you need it at 3am.

### Structured logs

**What it is.** Log lines emitted as machine-parseable records (key/value fields), not free-text prose — every line carrying the correlation/trace ID so it can be joined to a request's journey.

**How a staff engineer actually uses it.** Logs are the tool of *last* resort in a distributed latency problem, not the first — you don't grep ten services for a slow request a trace would show in seconds. You reach for logs once tracing or metrics have already pointed you at a service, and you want the local detail the span didn't carry: the exact exception, the SQL that ran, the branch taken. The discipline is deciding *in advance* what belongs in a log (a discrete, high-value event with rich local fields) versus a trace (the shape and timing of the request path) versus a metric (anything you'll want to count or graph).

**One power move.** Log the *decision*, not just the outcome — "circuit breaker for payments OPEN, tripped at 51% error over 30s window, will half-open in 20s." A log line that records *why the system chose to do something* collapses a future debugging session, because the hardest distributed bugs are about which branch the system took under load, and that reasoning is otherwise gone forever.

**Blind spot.** Logs are per-service and per-instance; without a correlation ID they are ten disconnected diaries with no shared timeline, and reconstructing a fan-out from them by hand is exactly the misery tracing exists to prevent. Log volume also explodes under incident load — the moment you most need them, they're the most expensive and the slowest to search.

### Service dependency map and topology view

**What it is.** A graph of who-calls-whom, ideally generated from live trace/mesh data rather than a stale wiki diagram, showing traffic and error rates on the edges.

**How a staff engineer actually uses it.** For **blast-radius reasoning.** When payments starts erroring, the map tells you instantly which services sit *downstream* and are about to feel it, and which *upstream* callers are the real origin of a cascade versus innocent bystanders reporting symptoms. It's also the fastest way to catch the [distributed-monolith](./concepts.md) smell in the wild: a single user action that lights up a synchronous chain through five services means the boundary is wrong, and the map shows that chain as a straight line where you expected a star.

**One power move.** Overlay error and latency on the edges and watch the map *during* an incident — the edge that turns red *first* is your source, and everything red *after* it in call order is downstream noise. That single visual reorders your whole investigation.

**Blind spot.** A live map shows *synchronous* call edges beautifully and *asynchronous* (event/queue) coupling terribly — the order service and the service that reacts to `OrderPlaced` look unrelated on the graph even though they're deeply coupled through the broker. For event-driven paths, the map will lull you into thinking two services are independent when they aren't.

### Service mesh and sidecar telemetry

**What it is.** A layer (typically a sidecar proxy beside each service) that carries east-west traffic and reports on it — retries, timeouts, connection state, mTLS, per-route latency — from *outside* your application code.

**How a staff engineer actually uses it.** To see the things application metrics structurally cannot: whether the *proxy* is retrying under you, whether mutual TLS handshakes are failing, whether load is actually balancing across instances or piling onto one. When app-level metrics say "the call succeeded in 20ms" but the user waited two seconds, the mesh often holds the missing time — queued in the proxy, or spent on connection setup. It's also where you enforce timeouts and retry budgets *uniformly* rather than trusting every service to implement [Rung 7 resilience](./lessons/L07-resilience-against-partial-failure.md) correctly by hand.

**One power move.** Read retry and timeout behavior from the mesh to catch a **retry storm** forming — when the mesh shows outbound retries climbing across many callers against one struggling dependency, you're watching a self-inflicted denial-of-service assemble itself, and you can pull the retry budget before it completes.

**Blind spot.** The mesh sees the *envelope*, never the *contents* — it knows a call to `/charge` took 4 seconds and returned 200, but not that the response body said "insufficient funds" in a field your business logic cares about. It also adds its own latency and its own failure modes; a sick sidecar looks exactly like a sick dependency until you think to check.

### Health checks: liveness vs readiness

**What it is.** Two distinct signals the platform treats differently. **Liveness** answers "is this process wedged and in need of a restart?" **Readiness** answers "is it ready to receive traffic *right now*?"

**How a staff engineer actually uses it.** You keep them *separate and honest*, because conflating them causes two opposite disasters. A liveness check that fails on a slow *dependency* restart-loops a perfectly healthy process (it wasn't wedged — its database was slow), amplifying an outage. A readiness check that returns healthy before caches are warm and connections are pooled sends traffic to a cold instance that promptly times out. The staff move is: liveness checks only truly-local wedged-ness (can the event loop respond at all), while readiness reflects "can I actually serve" — and readiness is what you flip to *drain* an instance gracefully before a deploy.

**One power move.** Make readiness *dependency-aware but shallow* — fail readiness when a *hard* dependency is unreachable so the platform stops routing to you, but never make liveness depend on anything remote, so a downstream blip can never trigger a restart storm across your whole fleet.

**Blind spot.** A health check reports the instance's opinion of itself at one instant; it says nothing about tail latency, correctness, or a slow leak. An instance can pass every health check while serving 5% of requests wrong or drifting toward an out-of-memory death ten minutes out.

### Load and chaos testing

**What it is.** Deliberately applying production-shaped load, and deliberately *breaking* dependencies (killing an instance, injecting latency, dropping a broker), to observe behavior before reality does it for you.

**How a staff engineer actually uses it.** To *prove* the resilience spec from [Rung 7](./lessons/L07-resilience-against-partial-failure.md) rather than believe it. Anyone can write "timeout: 2s, circuit breaker trips at 50%." The staff engineer injects 3 seconds of latency into that dependency in a controlled test and watches whether the timeout actually fires, whether the breaker actually trips, whether the bulkhead actually contains the damage — or whether threads pile up and the whole service sinks. The most valuable chaos experiment is injecting *slowness*, not *failure*, because "slow, not down" is the failure mode that sails past naive health checks and is the one nobody's design survives by accident.

**One power move.** Run the load test at the *edge* and watch a trace of a single request *while the system is saturated* — the waterfall under load looks nothing like the waterfall at rest, and the hop that becomes the bottleneck at 10x traffic is almost never the one you'd have guessed at 1x.

**Blind spot.** A test harness generates the load *you thought to model*. It cannot produce the real correlation of traffic, the specific cache-cold cutover, or the thundering-herd retry pattern that a real incident brings. Passing chaos tests proves the failures you imagined are handled; it says nothing about the one you didn't.

## Choosing under pressure

The instinct to "check the logs" is a monolith reflex and it will cost you twenty minutes in a distributed system. Match the tool to the question:

- **"A specific request was slow or failed" →** trace first. One request, one waterfall, one slow or red span. Logs only after the trace names the service.
- **"Is something wrong right now, or is this noise?" →** RED metrics first, at p99. If the tail is climbing but errors are flat, you have a "slow, not down" problem forming — go to traces for the offending hop before it cascades.
- **"Service X is erroring — what else is about to break?" →** dependency map first, for blast radius, then metrics on the downstream services to confirm the spread and find the *upstream* origin.
- **"The call succeeds but the user waited forever" →** compare the caller's *outbound* metric to the callee's *inbound* metric; the gap is the wire. Then the mesh/sidecar telemetry for the connection or retry detail the app can't see.

The through-line: in a distributed system you move from the *aggregate* (metrics: is there a problem, and roughly where) to the *individual* (trace: this exact request's path) to the *local detail* (logs: what happened inside the guilty service). Reaching for logs first inverts that and drowns you.

## Setup that pays rent

The staff move is that **the incident is not the time to add instrumentation.** Every tool above is worthless if it wasn't wired in *before* the pager went off. What you configure in calm:

- **Propagate trace context from day one, at the edge.** If the gateway doesn't inject a trace/correlation ID and every service doesn't forward it, you have ten disconnected log piles the day you need one timeline. This is the single highest-leverage thing to get right, and it's nearly impossible to retrofit under fire.
- **Instrument RED per service with percentiles, and label the cardinality you'll want at 3am** — per-endpoint, per-tenant, per-dependency. You cannot add a label retroactively to data that was never recorded, and "we can't slice by customer" is the sentence you'll say during the incident where it mattered most.
- **Emit structured logs with the correlation ID on every line, and decide the log/trace/metric split deliberately** — so the local detail is joinable to the request and you're not paying to log things you'll only ever count.
- **Separate liveness from readiness before your first real deploy,** and make readiness the thing that drains an instance — so rollout and rollback (the [Rung 10](./lessons/L10-strangler-fig-migration-and-the-whole-case.md) safety net) don't send traffic to cold or dying pods.
- **Stand up the dependency map from live telemetry, not a wiki drawing** — because the diagram in Confluence is wrong within a month and the one thing you need during a cascade is an *accurate* picture of who feeds whom.
- **Wire timeouts, retry budgets, and circuit breakers as defaults** (ideally at the mesh) rather than per-team folklore, and **rehearse a dependency failure with a chaos test** so the first time you watch your breaker trip is not in production.

The reasoning under all of it: observability and resilience are properties you *engineer back in* after distribution took them away. They are not emergent. The team that instruments in calm debugs in minutes; the team that instruments in the incident is still guessing an hour later.

See the debugging playbook — [./debug.md](./debug.md) — for how you actually *use* this panel when a request is on fire.
