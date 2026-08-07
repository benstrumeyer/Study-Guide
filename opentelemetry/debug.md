# OpenTelemetry & the Observability Discipline: Debugging at Staff Level

> A playbook for when the observability layer *itself* misbehaves — traces that fragment, spans that vanish, metrics that lie or bankrupt you — and for driving a cross-signal investigation to a root cause in minutes instead of hours.

There are two kinds of debugging in this domain, and a staff engineer holds both. One is *using* telemetry to debug production — the alert→trace→log thread. The other, harder and more specific to OTel, is debugging the telemetry *itself*: the trace that won't join, the label that melted the metrics backend, the spans that arrive with impossible timestamps. This page is mostly about the second, because the first is only as good as the second is trustworthy. If your instruments lie, every investigation built on them inherits the lie.

Assumes the [concepts ladder](./concepts.md) vocabulary throughout.

---

## How this layer fails

The characteristic failure modes of an observability system are not the failure modes of application code. Learn to recognize these shapes on sight:

- **Fragmented traces.** A single logical request shows up as two or more disconnected traces because `traceparent` didn't survive a hop. The tell: a service you *know* is in the path has traces that all start with a fresh root and no parent. This is the single most common OTel failure, and it lives at boundaries — queues, async handoffs, fire-and-forget calls, header-stripping proxies.
- **Silent span gaps.** A waterfall with a suspicious blank stretch that looks like latency but is actually an *uninstrumented* hop — real work happened, no span recorded it, and the time got attributed to the wrong parent. Absence reads as slowness.
- **Sampling holes.** The trace you need to open doesn't exist — head sampling discarded it at the start (blind to the fact it would later error), or a tail rule didn't match it. The incident happened; the evidence was thrown away.
- **Cardinality explosion.** A metric with an unbounded label (`user_id`, request UUID, raw URL, error string) spawns a series per unique value. Symptoms: metrics queries crawl, the backend OOMs or rejects writes, the bill spikes. It's often a *slow bleed* that shipped weeks before anyone noticed.
- **Clock skew artifacts.** Spans with negative duration, or a child span that appears to start *before* its parent, because two hosts disagree on the time. The waterfall geometry becomes physically impossible and latency attribution goes haywire.
- **Context leak / wrong parent.** In a thread pool or async runtime, a span attaches to the wrong request's context — tenant A's log carries tenant B's `trace_id`, or spans from unrelated requests braid into one trace. Rare, prod-only, and deeply confusing.
- **Attribute / convention drift.** Team A emits `http.route`, team B invented `httpPath`; the cross-service query that should join them returns half the data. Correlation quietly fails without any error.
- **Collector as the drop point.** The pipeline is refusing or shedding load — a memory limiter shedding under pressure, an exporter queue full because the backend is slow — so telemetry is delayed or dropped and it looks like the *app* stopped emitting.
- **Resource collapse.** `service.name` fell back to a default, so every instance reports as the same `unknown_service` and all attribution dissolves into one indistinguishable blob.
- **Double instrumentation.** Auto *and* manual instrumentation both wrap the same call, so every operation is counted twice and every trace has duplicated spans — inflating latency sums and error counts.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either localizes the fault or rules out a whole layer, cheapest and broadest first.

1. **Confirm it's real and scope it — metrics first.** Is an SLI actually burning budget, or is this jitter inside tolerance? Read the latency *distribution*, not the average, and note blast radius: one endpoint, one tenant, one host, or everything? You do this first because it costs seconds and decides whether this is an incident at all — and because chasing a single anecdotal trace before you know the scope is how you burn twenty minutes on an outlier.
2. **Ask "is this the system or the telemetry?"** Before you trust any instrument, sanity-check that the instrument works. If traces are missing or dashboards went flat, suspect the *pipeline* (Collector, exporters, resource) before the app. A staff engineer who skips this ends up debugging a "prod outage" that was really a dropped exporter. Glance at the Collector's receive/export/drop metrics.
3. **Localize the where — traces second.** With scope known and instruments trusted, open an affected trace (via an exemplar off the bad metric bucket, so you get a *real* example, not a guess). Find the span that owns the time or the error by self-time, read its `kind` and attributes.
4. **Get the exact what — logs third, by `trace_id`.** Pivot from the suspect span straight to its correlated logs. Facet on a structured field (tenant, version, reason) to turn an anecdote into a pattern.

The *why* of the order: metrics are cheap and global, traces are mid-cost and local, logs are precise and narrow. You spend the expensive, narrow instruments only once the cheap, broad ones have pointed them at the right spot. Inverting the order — grepping logs first — is the classic time sink.

---

## Localizing the fault — cutting the search space in half

Every good localization move in this domain is a **bisection**: find a midpoint that cleanly splits "the fault is before here" from "the fault is after here."

- **Bisect the pipeline at the Collector.** This is the highest-leverage cut for any "my telemetry is missing" problem. Add the `debug` exporter so received telemetry prints to the Collector's stdout. If your span *prints*, the app and propagation are healthy and the fault is downstream (exporter or backend). If it *doesn't*, the fault is upstream (the SDK never emitted, or a processor dropped it). One change halves the entire producer→pipeline→backend chain.
- **Bisect a fragmented trace hop by hop.** Walk the request path and check where `traceparent` is present on the wire and where it's absent. The hop where it goes from present to missing is the break. Sync hops are usually innocent; put your money on the first queue, async boundary, or proxy.
- **Bisect slow vs. fast by comparison.** Open a slow trace and a fast trace of the same operation together. The span that's fat in one and thin/absent in the other is the delta. This converts "which of forty spans is the problem" into a single visual diff.
- **Bisect a cardinality bomb by top-series analysis.** Don't guess which label exploded. Sort metric series by cardinality; the offending label is the one contributing orders of magnitude more unique series than its siblings. The fix reveals itself once the label is named.
- **Bisect in time against the deploy log.** Nearly every observability failure — a new fragmenting boundary, a new high-cardinality label, a doubled span count — starts at a *change*. Line the symptom's onset up against deploys and config changes. The correlation is usually the answer.

---

## The hard bugs

**The intermittent fragmented trace.** Traces join fine most of the time, then split — but only through one code path, or only under load. The heisenbug flavor: it's the async/queue hop that isn't *always* taken. Corner it by stopping the hunt for a bad trace and instead *proving* propagation on the suspect path deterministically — force the code down that branch in a controlled request and watch whether `traceparent` crosses. Once you can reproduce the split on demand, the missing context injection is right there at the boundary.

**The weeks-old cardinality bleed.** No alert fired the day it shipped; the metrics backend just got slower and the bill crept. By the time anyone looks, the offending label is buried among hundreds. Corner it with top-series-by-cardinality analysis to name the label, then bisect the deploy history to the change that introduced it. The fix is always the same shape: bound the label (route templates, never raw paths) or move the per-request value down to traces/logs where it's cheap — see [L08](./lessons/L08-sampling-and-cardinality.md).

**The clock-skew phantom.** A downstream span looks slow, or shows negative duration, or starts "before" its parent — and no amount of application debugging explains it, because the code is fine and the *clocks* are lying. Corner it by checking the physical geometry first: a child starting before its parent is impossible and immediately indicts time sync, not latency. Confirm via the host/resource attributes of the spans involved and the hosts' clock discipline. The bug is in NTP, not your service.

**The context leak in a shared runtime.** In a thread pool or async executor, a span attaches to a context that leaked from a *different* request — so tenant A's logs surface tenant B's `trace_id`, or unrelated requests braid into one impossible trace. Brutally prod-only and load-dependent. Corner it by looking for the impossible join: one trace that contains spans whose attributes belong to two different requests is the fingerprint. The root cause is almost always an async boundary where the instrumentation didn't correctly scope or restore context.

**The sampled-away incident.** The worst one, because there's *nothing to open* — the smoking-gun trace was discarded before you knew you'd want it. You can't corner a bug whose evidence doesn't exist; you can only prevent it. The fix is retroactive-proofing: tail sampling that always keeps errors and slow outliers, configured *before* the next incident (see the setup section of [tools.md](./tools.md)). When it's already happened, your only move is to raise sampling temporarily and wait for a recurrence — an admission that the evidence for *this* one is gone.

---

## False trails

These symptoms reliably point people at the wrong cause. Learn them so you don't chase them:

- **A wide parent span is not a slow parent.** Its width is mostly *waiting on its children*. Chase self-time, not total time, or you'll "optimize" a span that does nothing but await.
- **A gap in the waterfall is not necessarily latency.** It's just as likely an *uninstrumented* hop — real work with no span. The blank is missing instrumentation, not a slow operation. Adding a span there often reveals the time was somewhere else entirely.
- **A downstream service that "starts late" may be clock skew, not slowness.** Before you page the owning team, rule out time sync — the span's start offset can be a lie told by two disagreeing clocks.
- **A missing trace is not an outage.** It was probably *sampled away*. Don't declare "the service stopped serving" from the absence of traces; confirm with metrics, which aren't sampled the same way.
- **An error-rate "spike" can be a metrics artifact.** A new label splitting series, a relabeling change, or double instrumentation can make counts jump without any real change in behavior. Confirm the spike against traces/logs before you treat it as real.
- **Duplicated spans inflate everything.** If latency sums or call counts look impossibly high, suspect auto + manual instrumentation both wrapping the same call before you suspect a real regression.

---

## When to stop debugging

The staff judgment is knowing when root-causing is the wrong activity — when the responsible move is to *stabilize first and diagnose later*.

- **Mitigate first when the observability pipeline is the thing on fire.** If a cardinality bomb is taking down the metrics backend, do **not** spend the outage identifying precisely which label and why. Drop or aggregate the offending high-cardinality data at the Collector, or roll back the deploy that introduced it, to stop the bleeding — then root-cause the specific label calmly once the backend is breathing. The pipeline melting is an incident; the *why* is a follow-up.
- **Roll back on a change-shaped failure.** If traces started fragmenting, spans started doubling, or cardinality exploded right after a deploy, the fastest path to health is reverting the change, not understanding it live. Observability regressions correlate with deploys so strongly that "roll back and investigate the diff offline" is usually correct.
- **Preserve evidence *while* you stabilize** — this is what separates a staff mitigation from a panicked one. Before you drop that label at the Collector, capture a sample of the offending series names. Before you roll back, note the `trace_id`s of a few affected requests, snapshot the current Collector config, and grab a handful of raw spans via the `debug` exporter. You want the outage to *end* and the investigation to *survive*. Mitigation that erases the evidence just guarantees a second incident.
- **Stop when the answer won't change the action.** If you've localized enough to mitigate and the remaining root-cause detail won't change what you do next, ship the fix and move the deep dive to a blameless write-up. Perfect understanding is a luxury; a stable system with preserved evidence is the job.

---

## See also

- [Tools — the instrument panel](./tools.md) — the instruments this playbook drives
- [Concepts ladder](./concepts.md) — the model every failure mode here is a deviation from
- [L04: context propagation](./lessons/L04-context-propagation.md) · [L07: the Collector & exporters](./lessons/L07-the-collector-and-exporters.md) · [L08: sampling & cardinality](./lessons/L08-sampling-and-cardinality.md)
- Sibling guides: [../incident-response/_index.md](../incident-response/_index.md) · [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) · [../distributed-systems/_index.md](../distributed-systems/_index.md)
