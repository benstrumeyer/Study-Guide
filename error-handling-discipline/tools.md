# Error Handling as a Discipline: Tools

> The instrument panel a staff engineer wires up *before* the incident — the tools that turn "something is failing" from a customer's tweet into a metric that moved, a trace that points, and a dead-letter row you can read.

Error handling is not a tool you install; it is a discipline you practice with tools. But the discipline is invisible without instruments. A swallowed error (L07), a leaking boundary (L05), a retry storm (from the retry-and-idempotency rung) — none of these announce themselves. You find them only if you built the nervous system that senses them ahead of time. This page is that nervous system, laid out as a panel: what each instrument is, how a staff engineer actually drives it, the one power move most people miss, and — just as important — the blind spot each one has, because a tool you trust past its edge is worse than no tool.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| Structured logging | *What exactly happened, to whom, in which operation?* | First responder for any single-instance failure with a known correlation ID. |
| Metrics / counters | *How often, how fast is it rising, is it getting worse?* | When you need volume and trend, not one story — dashboards and alerts live here. |
| Distributed tracing | *Where in the chain of calls did it break, and how long did each hop take?* | Cross-service or cross-boundary failures where "which service" is the actual question. |
| Error-tracking platform (Sentry-style) | *Is this a new failure or the 400,000th of a known one — and who touched that code?* | Grouping, deduping, and alerting on uncaught exceptions; triage across a fleet. |
| Dead-letter queue / failure table | *Which units of work gave up, and can I replay them?* | Async, jobs, consumers — the designated place errors go when they can't resolve in-line. |
| Circuit breaker + timeout | *Is a sick dependency about to take me down with it?* | Blast-radius containment (L08) — bounding the damage a failing call can do. |
| Static analysis / lint | *Where did we ship a silent-failure shape this week?* | At commit/CI time — the regression net under every other tool. |
| Fault injection / chaos | *Does my error handling actually work, or does it only look like it does?* | Before you trust the path — proving the handler, not the happy path. |
| Error budget / SLO | *Have we spent too much reliability to keep shipping fast?* | The org-level dial (L10) — when to stop feature work and pay down failure. |

## Core tools, deeply

### Structured logging

**What it is.** Log output emitted as key/value fields — `op`, `correlationId`, `errorName`, `cause` — instead of a free-text sentence a human wrote under deadline pressure. The difference is not cosmetic: a structured line is a queryable record; a string is something you `grep` and pray.

**How a staff engineer actually uses it.** Not "add a log so we can see it." The tutorial move is `logger.error(e)`. The staff move is to treat the log line as a *contract*: every error log carries the correlation ID threaded from the request origin, the operation name that doubles as a metric tag, and the full cause chain — never a hand-written message that severs the stack trace. They log at a level that *survives production filtering* (warn/error), because a `debug` line for something actionable is functionally a silent failure with the mic still plugged in. And they log the decision, not just the fact: "reserve failed, dead-lettering after 1 retry" tells the next reader what the code chose, which is half of debugging.

**Power move.** Make the log statement impossible to get wrong by hiding it behind a single `reportError(err, { op, correlationId, extra })` helper (the enforcement wrapper from L07). Now "did we log it with context?" is answerable by grepping for one function name instead of re-reading 200 catch blocks — and the correlation ID can't be forgotten because the type system demands it.

**Blind spot.** Logs tell you a story about *one* occurrence; they are terrible at *volume and trend*. You cannot look at a log stream and know "this is 3x yesterday." A log with no correlation ID is a dead end, and a log at the wrong sampling rate — error events sampled away *because they're rare* — is a lie of omission. Logging answers "what happened here," never "how bad is it overall." That is the metric's job.

### Metrics / counters

**What it is.** A numeric time series — `errors_total{op, error_type}` incremented on every catch — that makes failure *volume* visible without reading a single log line.

**How a staff engineer actually uses it.** They tag the counter with dimensions they'll actually slice by: operation and error type at minimum, so "the database is down" and "the input was malformed" don't blur into one meaningless `errors_total` that pages nobody usefully. The staff instinct is to count *at the catch site*, in the same wrapper that logs, so the two can never drift apart — a system where the log fires but the counter doesn't is a system that lies to its dashboard. Rates, not raw counts, drive alerts: "error rate crossed threshold over 5 minutes," because a raw count climbs forever and tells you nothing about *now*.

**Power move.** Emit the counter with enough dimensionality that a *new* alert can be built from data you're already collecting, without a code deploy. When an incident reveals you care about failures-per-tenant, the tag is already there and you carve the alert in the query layer that afternoon — instead of shipping instrumentation mid-incident, which is the exact anti-pattern the "setup that pays rent" section exists to prevent.

**Blind spot.** A counter tells you the volume moved; it cannot tell you *why* or *for whom*. It has no stack trace, no payload, no user. High cardinality (per-user, per-request tags) will melt your metrics backend — so the one thing you most want in the moment (which user, which request) is exactly what the metric refuses to hold. Metrics point; logs and traces explain.

### Distributed tracing

**What it is.** A trace stitches every hop of one logical operation — service to service, boundary to boundary — into a single timeline of spans, each with timing and its own error status. It is the tool built for the question "*where* did it break," which in a distributed system is usually the whole ballgame.

**How a staff engineer actually uses it.** They propagate context across boundaries so the `correlationId` in a log line and the `traceId` in the span are the same identifier — that linkage is what makes a log searchable *from* a trace and back. When a request fails three services deep, the staff move is to open the trace first and read it as a map: which span carries the error status, which hop ate 4 seconds before timing out, where a retry silently doubled the work. Tracing turns "service B says it's C's fault, C says it's B's" into a picture nobody can argue with.

**Power move.** Attach the error and its cause as a span event at the exact frame it occurred, so the trace shows not just *that* the operation failed but the precise boundary (L05) where an internal error should have been translated and wasn't. You catch leaking-abstraction bugs by *looking* instead of reasoning.

**Blind spot.** Tracing is only as honest as its propagation. One service that drops the trace context — a thread boundary, a queue hop, a fire-and-forget call — and the trace goes dark exactly where you needed it, showing a clean parent with an invisible failing child. Sampling compounds this: trace one request in a thousand and the *specific* failing request is almost never the one you kept. Tracing shows you the path when the path is intact; it is blind at precisely the seams where paths most often break.

### Error-tracking platform (Sentry-style)

**What it is.** A service that captures uncaught exceptions and reported errors across your whole fleet, *groups* them by fingerprint (this is the same bug happening 400,000 times, not 400,000 bugs), and alerts on new or regressed groups — with the stack, the release, and often the commit and author attached.

**How a staff engineer actually uses it.** Not as a nicer log viewer. They use the *grouping* to answer the only triage question that matters at scale: "is this new?" A brand-new error group after a deploy is a smoking gun pointed at that release; a known group whose rate just 10x'd is a regression. They tie groups to releases so "this started at 14:02" maps to "the deploy at 14:00," collapsing root-cause time. And they set the platform to alert on *first occurrence of a new group*, not on volume alone, so novel failures surface before they become common ones.

**Power move.** Wire the release version and source maps/symbols in, so a minified production stack resolves to the real function and line, and the platform can tell you *which deploy* introduced a group. "New error group, first seen 3 minutes after release 1.4.2, here's the diff" is the fastest root-cause signal in the whole panel.

**Blind spot.** These platforms see *thrown and reported* errors. The silent failure — the bare `catch {}`, the swallowed promise, the sentinel `null` returned in place of an exception (L07) — is invisible to them by definition, because nothing was ever reported. The platform's clean dashboard can read as "we're healthy" when it actually means "we're not catching the failures we hid from ourselves." It measures the errors you surfaced, never the ones you buried.

### Dead-letter queue / failure table

**What it is.** The designated quarantine where a unit of async work goes when it has failed past its retry budget — inert, inspectable, countable, and ideally replayable. It is "no error dies silently" (L07) expressed for messaging: instead of a poison message vanishing after N attempts, it lands somewhere with a depth metric someone is paged on.

**How a staff engineer actually uses it.** They treat DLQ depth as a first-class alerting signal, not a place messages go to be forgotten — a DLQ with no consumer and no depth alert is just a slower silent failure. The staff move is to make dead-lettering a *deliberate decision* in the handler ("one retry for transient, else quarantine and rethrow a typed error so the caller knows the order is stuck"), and to build the replay path *at the same time* as the DLQ, because a quarantine you can't drain is a graveyard. Every code path gets an answer to "where does this failure go if nothing else works": request → error response + log; job → failure table; consumer → DLQ topic; batch → per-row quarantine file.

**Power move.** Capture enough context in the dead-lettered record (the original payload, the correlation ID, the failure reason, the timestamp) that replay is a one-command operation *after* you fix the bug — so a poison-message incident ends with "reprocessed 1,240 quarantined orders" instead of "manually reconstructed what we lost."

**Blind spot.** A DLQ tells you *that* work failed and *what* the work was; it does not tell you the failure was *safe to retry*. Replay a batch of dead-lettered writes without idempotency (the retry-and-idempotency rung) and you double-charge, double-ship, double-book. The DLQ preserves the message; it has no opinion about whether reprocessing it corrupts a side effect. That judgment lives in your write design, not in the queue.

### Circuit breaker + timeout

**What it is.** A timeout bounds how long you'll wait on a dependency; a circuit breaker watches the failure rate to that dependency and, past a threshold, *stops calling it* for a cooldown — failing fast instead of piling threads against a service that's already drowning. Together they are the primary instruments of blast-radius containment (L08).

**How a staff engineer actually uses it.** They start from the observation that the *default* timeout is almost always "infinite," and infinite is how one slow dependency exhausts your thread pool and turns a degraded feature into a total outage. So they set timeouts deliberately, per dependency, tighter than the caller's own deadline. The breaker's value, in the staff view, is less about the failing dependency and more about *protecting the caller*: an open circuit sheds load off a sick service so it can recover, and gives *your* service a fast, predictable failure to fall back on instead of a slow, resource-eating hang.

**Power move.** Pair the open circuit with an explicit fallback decision that's already been made — cached value, degraded response, fail-closed lock on a security path (L06) — so "the circuit opened" resolves to a *designed* behavior, not an unhandled exception cascading up. The breaker is only half the tool; the fallback is the other half.

**Blind spot.** A breaker only protects you from dependencies it wraps, and only trips on failure *rates* it can see. A dependency that returns *slow-but-successful*, or one that returns wrong data with a 200 status, sails straight through — the circuit stays closed while the damage is done. Breakers contain loud failures; they are blind to a dependency that's quietly lying.

### Static analysis / lint

**What it is.** Rules that run at commit or CI time and flag the *shapes* of bad error handling before they ship: empty catch blocks, unused caught exceptions, unawaited promises, floating rejections. The safety net under the enforcement wrapper.

**How a staff engineer actually uses it.** They know lint is the *weakest-but-cheapest* tier of the convention → lint → wrapper ladder (L07): it catches the shapes it anticipates and misses the ones it doesn't (a catch that logs but drops the `cause`, or catches too broad a type, slips through). So they don't ask lint to carry the whole guarantee — they use it as the regression net that catches the case where someone bypassed the wrapper entirely. The staff move is to add a rule the *day an incident teaches you a new bad shape*, so the same silent-failure pattern can never be reintroduced by the next tired engineer.

**Power move.** Promote the rule from "warning" to "CI-blocking" once the codebase is clean of it — a warning is a suggestion the team learns to scroll past; a blocking rule is a structural guarantee that a whole class of silent failure cannot merge.

**Blind spot.** Lint sees syntax, not semantics. It can prove a catch block *isn't empty*; it cannot prove the handling inside it is *correct* — that the error is logged with context, counted, and given an explicit "then what." A catch block that logs at `debug` and returns `null` passes every lint rule and is still a silent failure. Lint bounds the shape; it can't judge the substance.

### Fault injection / chaos

**What it is.** Deliberately making dependencies fail — throwing from a stubbed call, killing a connection, injecting latency — to test whether your error handling *actually works* rather than merely *exists*.

**How a staff engineer actually uses it.** They treat it as the answer to the deepest trap in this whole discipline: code that *looks* like it handles errors but was only ever run on the happy path. A unit test asserting `reportError` was called proves the code calls a function; it does not prove the metric reaches the backend or the log reaches the aggregator — infra wiring (exporters, shippers, network policy) fails in ways unit tests can't see. So the staff move is to *trigger the real failure* and watch the whole chain: point a call at a SKU that doesn't exist, confirm the log has correlation context, confirm the counter moved, confirm the DLQ row landed, confirm the alert would fire. If you can't point at a dashboard panel and say "there it is," the handling is aspirational.

**Power move.** Inject the failure in a staging environment wired identically to production and verify the *alert actually pages*, not just that its YAML parses — the difference between "we have an alert" and "an on-call human will see this within SLA" is exactly where silent-failure incidents live.

**Blind spot.** Chaos proves the failures you *thought to inject*. It cannot surface the failure mode you didn't imagine — the specific race, the specific partial-failure interleaving, the poison payload no one predicted. It raises your floor; it does not find your unknown unknowns. Passing a chaos test means "the handlers I tested work," never "my error handling is complete."

### Error budget / SLO

**What it is.** A service-level objective (say, 99.9% of requests succeed) implies an error *budget* — the 0.1% you're allowed to fail. Spend it faster than it refills and the discipline says: stop shipping features, pay down reliability. It is the org-level dial (L10) that connects every rung below it to a business decision.

**How a staff engineer actually uses it.** As the objective, non-emotional arbiter of the eternal "ship faster vs. break less" fight. The budget converts "the site feels flaky" into "we've burned 80% of this month's budget in nine days" — a number that ends the argument. The staff move is to tie *alerting* to budget *burn rate*, not to raw error rate: a slow burn is a ticket, a fast burn is a page, and the same underlying metric drives both because the question is "will we blow the budget," not "did an error happen."

**Power move.** Feed every incident back into the budget and the taxonomy (the org-level-standard-and-feedback-loop rung) — so the SLO isn't a static number on a wiki but the closing of the loop that turns each failure into a revised policy, a new envelope field, or a tightened threshold.

**Blind spot.** An SLO measures the dimensions you chose to measure. A 99.99% *availability* budget can sit comfortably green while the service is corrupting data, leaking one tenant's records to another, or failing a critical path that happens to be low-volume. The budget answers "are we reliable on the axis we defined," and is serenely blind to every failure mode off that axis.

## Choosing under pressure

The panel is only useful if you know which instrument to grab first when the pager goes off. Four common situations:

- **"Everything is slow / timing out" (the cascade).** Circuit-breaker and timeout dashboards *first* — you're looking for the one sick dependency whose latency is exhausting a pool upstream (L08). A trace of one slow request confirms *which* hop. Do **not** start in the logs; a cascade produces a blizzard of downstream error lines that all point at each other, and reading them first wastes the minutes that matter.

- **"A specific user reports a specific broken action."** Structured logs, filtered by their correlation/trace ID, *first* — this is the one situation where a single story beats aggregate volume. One user, one operation, one ID threaded through: read the log line, follow it to the trace, find the frame. Metrics are the wrong tool here; the failure may be a handful of occurrences invisible in the aggregate.

- **"Error rate spiked right after a deploy."** Error-tracking platform *first*, sorted by *new groups since the release*. A brand-new group timestamped to the deploy is your root cause and your commit, in one view. Roll back on the strength of that signal before you finish reading the stack — root-causing can wait, the bleeding can't.

- **"Async work is silently not completing."** Dead-letter queue / failure-table depth *first* — this is the failure that produces *no* live error because the message already gave up and left the hot path. If the DLQ is filling, read a quarantined record for the reason. If the DLQ is *empty* and work is still vanishing, you have the worse bug: a consumer acking messages it can't process (L07), and now you're hunting a true silent failure with no quarantine to read.

## Setup that pays rent

The staff move that separates this discipline from wishful thinking: **the incident is not the time to add instrumentation.** Everything below is configured *before* you need it, because every one of these becomes impossible or dishonest to add mid-crisis.

- **The enforcement wrapper, before the first catch block.** A single `reportError(err, { op, correlationId, extra })` helper that logs-with-context *and* increments the counter in one call, so the observability contract is satisfied by using the API, not by remembering to. This is the load-bearing setup; almost everything else assumes it exists.

- **Correlation IDs threaded at the origin, before anything downstream.** Assign a request/job ID at the entry point and propagate it through every log line, span, and outbound call. Retrofitting correlation IDs during an incident is impossible — the IDs weren't captured, so the failures you most want to connect are already unlinkable.

- **Process-level safety nets, before you trust your catch coverage.** Wire unhandled-rejection and uncaught-exception handlers into the same logging/metrics pipeline, so the errors that *bypass* every catch block still leave a trace instead of a silent crash or a console dump.

- **Alert thresholds and a saved log query, before the metric matters.** A counter nobody alerts on is a diary entry. Pre-build the "error rate over threshold → page," the burn-rate alert against the SLO, and the one-minute "last 50 occurrences with context" query — so under pressure you *run* the tool instead of *building* it.

- **DLQ depth alerts and a replay path, before the poison message.** Stand up the dead-letter destination *and* its depth alert *and* the drain/replay command together. A DLQ added after messages started vanishing can't recover what already vanished, and a DLQ with no replay path just relocates the graveyard.

- **Error-level events exempt from sampling, before cost optimization bites.** Decide up front that error/warn logs and their traces sample at or near 100%, independent of whatever sampling controls normal volume — otherwise the rare failure gets sampled away *because* it's rare, exactly when you need it most.

- **The regression net, before the second occurrence.** The lint rule for empty catches and floating promises, CI-blocking, so a silent-failure shape that caused one incident cannot merge its way back into a second.

See [./concepts.md](./concepts.md) for the rung-by-rung route these tools serve, and [./debug.md](./debug.md) for how to drive the whole panel when something is actually on fire.
