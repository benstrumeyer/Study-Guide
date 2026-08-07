# OpenTelemetry & the Observability Discipline: Tools

> The staff engineer's instrument panel — the handful of instruments you read a live system through, what each one actually answers, and what to wire up long before the pager goes off.

The tools of this domain are not one product. They are a small set of *instruments* — a trace waterfall, a metrics query, a log search, the Collector you operate, the SDK that produces it all — plus the seams between them. A junior reaches for whichever tool they know best. A staff engineer reaches for the instrument that answers *this* question fastest, then pivots to the next along a thread the signals already share. This page is about knowing which dial to read, how to read it like someone who has been burned before, and what you must instrument *before* you need it.

Everything below assumes the vocabulary from the [concepts ladder](./concepts.md): spans, traces, attributes, context propagation, the three pillars, the Collector pipeline, sampling, and cardinality.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Metrics / dashboards** (RED, USE, SLO burn) | *Is something wrong, and how much?* | First, always — the alert fired here; confirm blast radius and trend before you dig |
| **Trace waterfall / trace explorer** | *Where is it wrong?* — which service, hop, or dependency owns the latency or the error | The metric says "checkout is slow"; you need the *where* |
| **Structured log search** | *What exactly happened?* — the specific exception, input, decision | You have a suspect span and need the ground-truth detail it summarizes away |
| **Exemplars / trace-to-metric links** | *Show me one real request behind this spike* | A metric bucket looks bad and you want an example trace to open, not a guess |
| **Service map / dependency graph** | *What talks to what, and where did the topology change?* | New failure, unfamiliar system, or "who started calling this?" |
| **The OpenTelemetry Collector** (debug exporter, zpages, its own internal metrics) | *Is my telemetry pipeline itself healthy — receiving, processing, exporting, dropping?* | Signals went missing, got delayed, or the bill spiked; suspect the pipeline, not the app |
| **The SDK / instrumentation config** (samplers, resource, processors) | *What am I emitting, at what fidelity, tagged how?* | Traces are fragmenting, sampling is wrong, or `service.name` is garbage |
| **Aggregate span analytics** (group/compare across many traces) | *Is this slow always, or just this once?* | One trace looks bad and you need to know if it's the norm or an outlier |

---

## Core tools, deeply

### Metrics & dashboards (RED / USE / SLO burn)

**What it is.** Cheap, pre-aggregated numbers over time — rate, error ratio, latency percentiles, saturation. This is the instrument you *alert* on because it's small to store and fast to query.

**How a staff engineer actually uses it.** Not by staring at a wall of graphs. You read metrics in the shape of the framings from Rung 9: **RED** (Rate, Errors, Duration) for request-driven services, **USE** (Utilization, Saturation, Errors) for resources like pools and queues. And you don't page on raw jitter — you page on **SLO burn rate**, because a metric wobbling inside its error budget is noise and a metric burning the budget in hours is an incident. The staff move is to open a dashboard already organized around "which SLI is bleeding," so the first graph you see is the one that decides whether you're awake for a reason.

**One power move.** Read latency as a *distribution*, not an average. A flat p50 with a p99 climbing means a subset of requests — one tenant, one shard, one cold cache — is being punished while the mean lies to you. The percentile split tells you it's a tail problem before you've opened a single trace.

**Its blind spot.** Metrics can tell you *that* and *how much*, never *why*. They are aggregates — the individual request that failed is averaged into oblivion. The moment you ask "why," you have already outgrown this instrument and must pivot to traces.

### The trace waterfall

**What it is.** The tree of spans for one request, rendered as horizontal bars on a timeline: the root at top, its children indented beneath, each bar's width the time that span took.

**How a staff engineer actually uses it.** The tutorial reads it top-to-bottom. You read it for **self-time**, not total time. A parent bar is wide because it *contains* its children — that width is mostly waiting on them, not doing work. You hunt for the bar that is wide *and* whose width isn't explained by children beneath it: that's where real time is spent. Then you read that span's `kind` (server vs. client tells you "we were slow" vs. "something we called was slow") and its attributes to learn *what* it was doing. You're triaging the waterfall, not reading it.

**One power move.** Open the *slow* trace and a *fast* trace of the same endpoint side by side. The bar that's present-and-fat in one and thin-or-absent in the other is your culprit, and you found it by difference instead of by reading absolute numbers you have no baseline for.

**Its blind spot.** A trace shows you the request that *reached the tracing backend*. It cannot show you the hop nobody instrumented (that's a silent gap, not a fast span), and it cannot show you the trace that sampling threw away. Absence in a waterfall is ambiguous — it means "fast," "uninstrumented," or "sampled out," and the instrument won't tell you which.

### Structured log search

**What it is.** Query over key-value log records — the pillar that carries the exact exception, the malformed input, the decision point that metrics and traces summarize away.

**How a staff engineer actually uses it.** Never as the *first* stop and never by free-text grepping. You arrive at logs having already narrowed to a suspect span, and you pivot *by `trace_id`* — jumping from the failing span straight to the exact log lines it emitted, no timestamp guessing. Logs are the microscope you point at a spot the wider instruments already found. Reaching for full-text log search first, with no trace to anchor you, is the log-grepper's move the whole discipline is trying to retire.

**One power move.** Facet on a structured field you'd normally read as prose — group the failing logs by `tenant_id`, `deploy version`, or `error reason` — and a "random" incident resolves into "every failure is tenant X on the new build." The field was queryable precisely because someone put it in a field instead of the message string.

**Its blind spot.** Logs don't scale to "search everything across all services," and a log with no `trace_id` is an island — you can read it but you can't walk back to the request it belonged to. Uncorrelated logs are, in practice, logs you won't find at 3 a.m.

### The OpenTelemetry Collector (as an instrument, not just a pipe)

**What it is.** The standalone process — receivers → processors → exporters — that all your apps ship to. It is also, and this is underused, a *diagnostic* instrument for your telemetry itself.

**How a staff engineer actually uses it.** When signals go missing, you stop debugging the app and interrogate the pipeline. The Collector's own internal metrics tell you what it *received*, *dropped*, and *exported* — a receiver counting zero means the app isn't sending; an exporter with a growing queue or refused batches means the backend is the bottleneck. The `debug` exporter can be wired in to print received telemetry straight to the Collector's stdout so you can *see* whether a span even arrived and what attributes it carried. The `zpages` extension exposes live in-process diagnostics you can open in a browser. You treat the Collector as a place you can stand *between* the app and the backend and watch the data flow.

**One power move.** During a "where did my telemetry go" mystery, add the `debug` exporter alongside your real one for a few minutes. If the span prints to Collector stdout, the app and propagation are fine and the problem is downstream (the exporter or the backend). If it doesn't print, the problem is upstream (the app never sent it, or a processor dropped it). One change bisects the entire pipeline into "before the Collector" vs. "after."

**Its blind spot.** The Collector sees only what reaches it. It cannot tell you about a span the SDK never created, context that was lost *inside* the application before export, or a trace that head sampling discarded at the source. Upstream-of-the-Collector faults are invisible here.

### The SDK & instrumentation config

**What it is.** The configured implementation wired in at process startup — samplers, span processors, exporters, and the **resource** (the identity attributes like `service.name`, environment, version stamped on everything you emit).

**How a staff engineer actually uses it.** As the *source of truth for fidelity*. When traces fragment, you check whether the async/thread-pool boundary is bridged. When the wrong traces survive, you check the sampler. When everything collapses into one useless bucket, you check the resource — a `service.name` that fell back to a default like `unknown_service` means every instance is masquerading as the same thing. You treat instrumentation config as a dial for "how much truth, tagged how," not a set-and-forget install.

**One power move.** Get `service.name`, environment, and version onto the resource *correctly and fleet-wide* before anything else. It's unglamorous, but it's the join key for every correlation above it — without a trustworthy resource, no dashboard, trace, or log can be reliably attributed to what actually emitted it, and every later investigation inherits the ambiguity.

**Its blind spot.** The SDK config governs *your* code's telemetry. It says nothing about whether a downstream service honors the context you propagated, whether the Collector drops your data, or whether the backend can afford what you're sending. It's the faucet, not the plumbing or the reservoir.

### Exemplars, service maps, and aggregate span analytics (the connective instruments)

**Exemplars** are the bridge that pins a specific example trace to a metric bucket, so a latency spike becomes a *clickable* real request instead of a prompt to go hunting. The staff move is to lean on this seam so the metric→trace pivot is one hop, not a manual search by timestamp.

**Service maps / dependency graphs** answer "what calls what" and, more usefully, "what *changed*" — a new edge in the graph after a deploy is often the whole story. Reach for this when the system is unfamiliar or when the failure is "someone started hammering a dependency."

**Aggregate span analytics** — grouping or comparing an attribute across thousands of traces — answers the question a single waterfall can't: *is this the norm or an outlier?* One slow trace is an anecdote; the same operation slow across the p99 of a thousand traces is a finding.

---

## Choosing under pressure

- **"Checkout is slow / erroring" (an SLO alert fired).** Metrics first to confirm scope and trend and whether the budget is actually burning → exemplar or trace explorer to find *where* the time/error lives → logs by `trace_id` for the exact cause. This is the canonical alert→trace→log thread; run it in that order every time.
- **"My dashboards / traces went blank" (telemetry itself is missing).** Do **not** debug the app first. Go to the Collector — its internal receive/drop/export metrics and the `debug` exporter tell you in one move whether data is arriving and where it's dying. Only after you've located the break (app, Collector, or backend) do you open the app's SDK config.
- **"The metrics backend is slow / the bill exploded."** This is almost always **cardinality**, not load. Go straight to top-series-by-cardinality analysis, find the label with unbounded values (a `user_id`, a raw URL, an error string), and treat it as an incident of its own — see [L08](./lessons/L08-sampling-and-cardinality.md).
- **"A whole service disappeared from the map / everything is `unknown_service`."** This is a **resource** problem, not an outage. Check `service.name` and the resource attributes in the SDK config before you page anyone about a down service.

---

## Setup that pays rent

The staff truth: **the incident is not the time to add instrumentation.** The data you wish you had must already be flowing when the pager fires. Configure these *before* you need them:

- **A correct, fleet-wide resource.** Every signal stamped with a trustworthy `service.name`, environment, and version. This is the join key for all correlation; get it wrong and nothing else is reliably attributable. Standardized `OTEL_SERVICE_NAME` and `OTEL_RESOURCE_ATTRIBUTES` environment variables let you set this at deploy time without touching code.
- **Trace–log correlation on by default.** Wire the logging bridge so every log record automatically carries the active `trace_id` and `span_id`. This single setting is what makes the span→log pivot instant instead of impossible; adding it mid-incident is too late for the incident you're in.
- **Propagation verified across every boundary — especially the async ones.** Sync HTTP hops usually "just work"; queues, scheduled jobs, and thread-pool handoffs are where traces silently fragment. Prove `traceparent` survives each hop in a calm moment (see [L04](./lessons/L04-context-propagation.md)), not while a trace is mysteriously splitting in prod.
- **Tail sampling that always keeps errors and slow outliers.** Head sampling decides blind and will throw away the exact trace you need. Configure the gateway Collector to keep every errored or slow trace *before* the incident, or you'll go to open the smoking-gun trace and find it was sampled away.
- **Cardinality budgets enforced in the pipeline.** Don't discover a cardinality bomb via a surprise bill. Bound your metric labels to known-finite sets and push per-request detail down to traces and logs, as policy, ahead of time.
- **The Collector's own health instrumented.** Scrape the Collector's internal metrics and keep the `debug` exporter and `zpages` one config edit away, so when telemetry goes missing you can watch the pipeline immediately instead of building visibility during the outage.
- **Baselines captured.** A dashboard is only useful against a "normal." Know your services' typical RED/USE shape now, so a deviation is obvious later — you can't spot an anomaly you have no baseline for.

---

## See also

- [Debugging at staff level](./debug.md) — the playbook for when these instruments show something wrong
- [Concepts ladder](./concepts.md) — the vocabulary every instrument here reads in
- [L07: the Collector & exporters](./lessons/L07-the-collector-and-exporters.md) · [L08: sampling & cardinality](./lessons/L08-sampling-and-cardinality.md) · [L09: from telemetry to answers](./lessons/L09-from-telemetry-to-answers.md)
- Sibling guides: [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) · [../slos-and-alerting/_index.md](../slos-and-alerting/_index.md) · [../incident-response/_index.md](../incident-response/_index.md)
