# OpenTelemetry & the Observability Discipline — High-Level Lesson

OpenTelemetry (OTel) is the open, vendor-neutral standard, data model, and toolkit for *producing* telemetry — the layer beneath observability products like Sentry, New Relic, Datadog, and Grafana. Its whole premise: instrument your code once against a stable open standard, and route that telemetry anywhere, without ever re-instrumenting when you switch backends. But OTel is a **discipline** before it's a library. The hard parts aren't the API calls — they're knowing which question needs which signal, what a careless label costs you at scale, and how to keep a whole fleet's telemetry consistent enough to correlate.

By the end of this lesson you will be able to: explain why observability is a different property than monitoring; read a distributed trace and know exactly where the latency lives; understand why traces break across service boundaries and how to fix it; instrument code deliberately instead of blindly; make logs queryable and joinable to traces; design and operate a Collector pipeline; reason fluently about sampling and cardinality cost tradeoffs; turn telemetry into SLOs and a real incident investigation; and architect and govern an observability practice for an entire fleet of services.

The ten levels build strictly on each other: you can't reason about sampling until you understand traces; you can't govern cardinality without understanding the data model; you can't design a Collector topology without understanding propagation.

**How to use this lesson:** Read it top to bottom once, then use it as an oral study companion — ask to be quizzed level by level, or ask "why" on anything that feels hand-wavy. The Glossary at the end is your quick lookup during Q&A.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why observability exists and how OTel sits beneath observability products |
| 2 | Beginner | Know the three pillars (metrics/traces/logs) and which answers which question |
| 3 | Novice | Read the trace data model: spans, kinds, attributes, semantic conventions |
| 4 | Novice | Understand context propagation and why traces fragment across hops |
| 5 | Intermediate | Choose auto vs. manual instrumentation deliberately; grasp the API/SDK split |
| 6 | Intermediate | Make logs structured and correlated to traces via trace_id/span_id |
| 7 | Advanced | Own the Collector pipeline: receivers, processors, exporters, agent/gateway |
| 8 | Advanced | Control cost via sampling strategy and cardinality discipline |
| 9 | Expert | Turn telemetry into answers: SLI/SLO/error budgets, RED/USE, cross-signal investigation |
| 10 | Master | Architect and govern observability for an entire fleet |

---

## Level 1 — Why Observability Exists

**Capability:** Explain monitoring vs. observability, and why OTel is the vendor-neutral layer beneath observability products, not a competitor to them.

**Concepts in this cluster:** monitoring vs. observability; telemetry as self-description; OTel as the vendor-neutral layer beneath the products.

### Teaching

Picture an old car's dashboard: a fuel gauge, a temperature gauge, an oil light. Engineers decided in advance what could go wrong and built one fixed sensor per failure mode. That's **monitoring** — watching a predetermined, closed list of known failure modes (disk full, CPU high, heartbeat missing) and alerting when a threshold crosses. It's cheap, bounded, and genuinely valuable for the failures you already know about. But it has a hard ceiling: the word "known." When a new category of failure shows up — a slow downstream dependency, a subset of users hitting a sharding bug — monitoring has no sensor for it. You get a vague complaint and nothing on your dashboard moves.

**Observability** is different: it's the property of being able to ask *new, unanticipated* questions about your system purely from data it already emits, without shipping new code to investigate. The decisive test: when a user says "it's slow," can you find out *why* — which endpoint, which dependency, which tenant, which deploy — from data you already have? If the honest answer is "I need to add logging and wait for it to happen again," you have monitoring with gaps, not observability. The moment you need the data is exactly the moment it's too late to add it — which is why you instrument *before* incidents, based on what questions you imagine needing to answer, not what you're currently measuring.

**Telemetry** is the umbrella term for all the data a running system emits about its own behavior — logs, metrics, traces. **Instrumentation** is the act of making a system emit that data, whether automatically (a framework logging every request) or manually (a developer recording a business-level outcome). Both matter: automatic gives you coverage of known patterns; manual gives you meaning the framework can't know.

OpenTelemetry is the open, CNCF-hosted standard, data model, and toolkit that produces this telemetry. Its defining move is **decoupling generation from destination**. Before OTel, using a product like Datadog or New Relic meant installing that vendor's proprietary agent — the thing that made your code emit data *and* the thing that shipped it to their backend, welded together. Switching vendors meant ripping out and redoing all your instrumentation. OTel breaks that weld: you instrument against an open standard (transmitted via **OTLP**, the OpenTelemetry Protocol) that virtually every backend can ingest. OTel is not a competitor to Datadog or Sentry — it's the layer beneath them, the way JPEG is a standard that Photoshop, GIMP, and Preview all read; you don't choose JPEG *instead of* a viewer, you choose a viewer and it speaks JPEG. This is why the practical argument for OTel is portability: vendor relationships change, pricing changes, features get deprecated — and with OTel, switching backends becomes a configuration change on a Collector (Level 7), not a months-long re-instrumentation project. Real organizations sit on a spectrum from fully proprietary to fully OTel-native, and OTel is explicitly designed to let you migrate incrementally rather than in one big-bang cutover.

**Prove it (Handle):** Write a one-page memo — monitoring vs. observability in your own words with one example each from a system you know, why OTel sits beneath the observability product rather than competing with it, and the first service you'd instrument plus the first question you'd want it to answer.

---

## Level 2 — The Three Pillars

**Capability:** Describe metrics, traces, and logs, the question each answers, and why they're complementary rather than redundant.

**Concepts in this cluster:** metrics, traces, logs — what each is, what question each answers, why they're complementary.

### Teaching

The "three pillars" are the three shapes telemetry takes, and knowing which one to reach for first is the mark of a real practitioner versus a log-grepper.

**Metrics** are cheap, pre-aggregated numbers tracked over time — the math is done *before* you ask for it. A counter increments in memory; a histogram bucket records a latency; every few seconds the summarized values ship out. This pre-aggregation is what makes them cheap to store and fast to query, which is exactly why metrics are what you dashboard and alert on. Common shapes: **counters** (only go up — requests, errors; you usually look at rate of change), **gauges** (go up or down — queue depth, memory), and **histograms** (distributions, letting you compute percentiles like p50/p95/p99). Metrics answer *is something wrong, and roughly how much?* Their fatal weakness: aggregation destroys detail. A metric saying "error rate jumped to 3.4% at 14:03" can't tell you *which* requests, *which* downstream call, or *what* the error message was.

**Traces** follow one specific request's journey through every service and operation it touches, structured as a tree of **spans** (Level 3 goes deep on this). They answer *where is the problem in the request path?* — not just "checkout is slow" but "the call to `payments-service.charge()` owns 1,180ms of the 1,240ms total, and the DB query inside it is the real cost." Traces give you the *specific path of a specific instance*, and they're the signal for cross-service causality — a metric sees a symptom per-service, a trace sees the causal chain across services. The catch: traces are almost always **sampled** in production (Level 8) — storing every span at scale is too expensive, so you might not have the exact trace you want, only a representative one.

**Logs** are timestamped records of discrete events — an error, a decision, a payload — carrying the *specific* detail traces and metrics summarize away. They answer *what exactly happened at this moment?* A log can carry the actual SQL statement, the raw database error, the exact malformed input — detail that would be a catastrophe as a metric label and only partially expressible as a span attribute. The critical distinction here is **structured vs. free-text**: a free-text line (`"user checkout failed for some reason"`) is greppable but not queryable, aggregatable, or joinable; a **structured** log emits key-value fields (`{"event":"charge.failed","user_id":"u_9821","decline_code":"51"}`) that a backend can index and filter like a database. Logs alone fail at scale because of volume and lack of path — without a trace to hand you a specific `trace_id` to filter on, finding the relevant lines among millions is an archaeology project.

**Why complementary, not redundant:** a metric fires an alert (error rate jumped at 14:03), a trace narrows it to one span (the payments call, gRPC UNAVAILABLE), and correlated logs reveal the specific cause (Stripe returned a 503 rate-limit). Each pillar contributes something the others structurally cannot: metrics can't say *which* request; traces can't hold full error text or resource-health detail; logs alone lose the cross-service causal path. Before OTel, these lived as three unrelated tools (Prometheus, Jaeger, an ELK stack) each with its own service-naming and no shared identity. OTel's contribution is making all three first-class **signals** under one shared data model — every signal carries a **Resource** (`service.name`, environment, version) and shares a **context** model, so a log emitted during an active span automatically inherits that span's `trace_id`. This is what turns three disconnected investigations into one continuous pivot: alert → trace → log.

**Prove it (Handle):** A one-page three-pillars decision card: for three concrete failure scenarios on a real service, name which pillar you'd consult first/second/third and one sentence on what each would tell you.

---

## Level 3 — Spans, Traces & Attributes

**Capability:** Read the trace data model in detail — spans, their fields, kinds, attributes — and know semantic conventions as the shared cross-language vocabulary.

**Concepts in this cluster:** the span (name, timing, status, kind, attributes); the trace as a tree; semantic conventions as the shared vocabulary.

### Teaching

A **span** is the atomic unit of a trace: one named, timed operation — handling an HTTP request, running a query, calling a downstream service. Every span carries: a **name** (should be a low-cardinality category like `GET /users/:id`, not the instance `GET /users/12345` — instance names in span names break aggregation and bloat backends); **start/end time** (giving duration, the basis of the waterfall); **status** (`ok`, `error`, or `unset` — the default; setting `error` explicitly with a recorded exception is what makes a trace's failure findable); **span kind**; **attributes**; **events** (timestamped points within the span, most often an exception record); and **links** (references to causally-related spans outside the direct parent-child tree — used for fan-in, async queues, batch jobs).

**Span kind** carries real semantic weight — it's a fixed enum with five values that changes how backends interpret and render the span: **server** (received work from a remote caller — an HTTP handler), **client** (initiated an outbound call — a DB query, an API call), **producer** (published to a queue), **consumer** (processed from a queue — often the root of a new sub-trace linked via a span link rather than parent-child), and **internal** (in-process work, no network boundary). Backends use kind to draw service maps and compute wire-time between a client span and its corresponding server span — mislabeling kind produces phantom services or hides real network hops in a dependency graph.

**Attributes** are key-value pairs describing the work — `http.route`, `db.statement`, `http.response.status_code`. Without attributes, a waterfall bar tells you a `GET` handler took 340ms; with them, it tells you the route, the status code, the table queried, and the row count — turning a trace from something you can only *view* into something you can *query* across thousands of instances.

A **trace** is a tree of spans sharing one 128-bit `trace_id`, linked parent-to-child via `parent_span_id`. The root span (no parent) represents the whole request; each child represents a triggered operation, down through however many services the request touches. Rendered as a **trace waterfall** — horizontal bars, left edge = start time, width = duration, nesting = parent-child — a few rules cover most reading: the **wide bar that starts late owns the latency**; nesting shows causality (a child can't run longer than its parent in the sync case); gaps between siblings reveal uninstrumented work; overlapping siblings show concurrency (total time bounded by the slower one, not the sum); and a series of short flat spans that each wait on the last often signals connection-pool exhaustion or a lock.

**Semantic conventions** are OTel's answer to a real problem: left alone, four different teams will name "the HTTP status code" four different ways (`http.status_code`, `http_status`, `statusCode`, `response.status`), and cross-service queries silently die. OTel publishes a standardized dictionary of attribute names and span-naming rules covering HTTP, databases, messaging, RPC, and more, so `http.request.method` means the same thing whether it came from Go, Python, or Java. Conventions carry **stability levels** — some are locked-in stable, some experimental and subject to rename — so part of the craft is checking the current spec rather than copying an old tutorial. The single most common instrumentation mistake is inventing your own attribute name (`myHttpMethod`) where a convention already exists — it doesn't just look sloppy, it silently cuts your service off from every dashboard, alert, and auto-generated service map that expects the standard name.

**Prove it (Handle):** Annotate one real trace waterfall (or a faithful sketch): label each span's kind, identify the span that owns the latency, and for each span's key attributes note whether they follow OTel semantic conventions or are ad-hoc names that should be fixed.

---

## Level 4 — Context Propagation

**Capability:** Explain how one request stays one trace across process boundaries, and diagnose where traces actually fragment.

**Concepts in this cluster:** context as the in-process carrier; propagation across hops; W3C Trace Context (traceparent/tracestate); baggage; what breaks a trace.

### Teaching

Inside one process, OTel maintains a **context**: an in-process, thread/async-local carrier holding the currently active span's trace and span IDs. When you start a new span, the SDK reads the context to find the parent automatically — you never manually thread parent IDs through function calls. It behaves like a stack: pushed on span start, popped on span end.

This works perfectly within one process. The moment you cross a boundary — an HTTP call to another service, a queue publish, spawning async work — the new execution context starts **empty**. If nothing intervenes, the new context has no knowledge of the trace already in flight, and its tracer mints a brand-new `trace_id`. The tree breaks into disconnected fragments. This is **context propagation**'s whole reason for existing: serialize the active context onto the outgoing call ("inject"), and read it back on the receiving side ("extract") so the downstream service continues the *same* trace.

The standard wire format is **W3C Trace Context**: the `traceparent` header, encoding version, `trace_id`, the sender's `parent_span_id`, and trace flags (whose only defined bit is the **sampling flag** — whether this trace was selected for recording, so every service downstream honors the same keep/drop decision rather than each service sampling independently and producing structurally incoherent partial traces). A companion header, `tracestate`, carries vendor-specific metadata alongside it; intermediaries must preserve `tracestate` even if they don't understand its contents — dropping it while passing `traceparent` is a common, quietly damaging mistake.

When propagation works, the downstream service's first span becomes a child of the sender's span, and the waterfall shows one continuous tree. When it fails, there's no error, no warning — the downstream tracer just silently starts a new root trace, and the only symptom is traces that look weirdly shallow and services that look disconnected in the dependency map. Understanding *where* this actually breaks is more valuable than the happy path:

- **Message queues / async messaging.** A queue publish is not an HTTP call auto-instrumentation understands by default — there's no standard mechanism carrying `traceparent` through message metadata unless you put it there explicitly. The producer must inject context into the message headers; the consumer must extract it before processing. Skip either side and the consumer starts a fresh, disconnected trace. Batch jobs add a genuine design decision: one trace per batch, or one per message? — either is fine as long as it's deliberate, not accidental.
- **Fire-and-forget calls.** If you return to the caller before the downstream work finishes, that downstream span often completes *after* the parent has already closed, which some backends render as orphaned. The honest fix is a **span link** rather than forcing a synchronous parent-child relationship.
- **Libraries that rebuild requests.** Middleware or proxies that construct a *new* outgoing request from an incoming one — rather than forwarding it — may copy only headers they recognize, silently dropping `traceparent`/`tracestate` if the library predates trace-context awareness.
- **Async/thread-pool boundaries inside one process.** This is the surprising one: spawning a raw goroutine, thread-pool task, or promise chain without explicitly copying context gives that async unit a *blank* context — any spans created inside it become new root traces, even though logically they're part of the same request, and no network boundary was ever crossed. The fix is always the same: capture context before spawning, restore it inside the async unit, using the SDK's provided propagation utilities.

**Baggage** is a distinct, related mechanism: it propagates arbitrary application key-value pairs (tenant ID, feature flag) alongside trace context across every hop — automatically readable by any downstream service without threading it through function signatures. The caveats are real: every baggage item rides *every* hop (size and overhead), it reaches untrusted third-party systems in your call graph (never put anything sensitive in it), and it is *not* automatically telemetry — a baggage value only becomes queryable if you explicitly read it from context and record it as a span attribute.

**Prove it (Handle):** A propagation map for one real request path: draw every hop (sync calls, queues, async boundaries), mark `traceparent` present/absent per hop, name the single most likely fragmentation point, and write the concrete fix.

---

## Level 5 — Instrumentation: Auto vs Manual

**Capability:** Choose deliberately between automatic and manual instrumentation, and understand the API/SDK split that makes both safe in shared code.

**Concepts in this cluster:** zero-code/auto instrumentation vs. manual spans; breadth vs. business meaning; the API/SDK split.

### Teaching

**Automatic (zero-code) instrumentation** is an agent or set of instrumentation libraries that hooks known frameworks — web servers, HTTP clients, DB drivers, message libraries — and emits spans for them with little or no code change. In Java, a bytecode-rewriting agent attached at JVM startup can cover everything without touching source. In Python, Ruby, Node, you install and register a package at startup. Go, lacking runtime bytecode injection, instruments via compile-time wrapping — same effect. The payoff is immediate breadth: a brand-new service can go from zero telemetry to fully traced HTTP, DB, and outbound calls in the time it takes to add a dependency.

The ceiling is just as real: the agent only knows what it was programmed to know. It sees that you called the database; it has no idea you were `validating_cart` or that a coupon-validation loop silently ran eight times due to a cache miss. Auto-only traces can look technically complete — a clean 400ms span with a DB call and an HTTP call underneath — while explaining nothing about *why* it was slow, because the 200ms lost to business logic is invisible to a library-level hook.

**Manual instrumentation** is where you open spans yourself around business-meaningful boundaries: `cart.validate`, `discount.apply`, `payment.authorize`. The name is where business meaning lives — it should read like a line item on a receipt, not a function name in a call stack (`OrderService.process` couples the trace to your class structure and breaks on every refactor). Attributes are where domain context lives — `order.id`, `discount.code`, `payment.outcome` — the vocabulary that lets a 2 a.m. on-call engineer read the *story* of the request rather than just its I/O. Recording exceptions (`recordException`) and setting span status to `error` on failure are equally essential and often forgotten — without them, a trace can show a "successful" span for a request that actually 500'd, directly contradicting what the logs say.

This is a spectrum, not a binary. A thin proxy service might get 90% of its value from auto-instrumentation alone. A pricing engine with complex rule cascades gets almost all its value from manual spans, because the meaning lives entirely in business logic auto-instrumentation can't see. Most services land in the middle: let auto cover the plumbing, add three to five manual spans at the boundaries where, without them, you genuinely couldn't tell what the system was trying to do.

The **API/SDK split** is the load-bearing architectural decision underneath all of this. The **OTel API** is a thin, stable surface for creating spans and metrics — it has no opinion about backends, samplers, or exporters, and on its own is essentially a no-op. The **OTel SDK** is the actual configured implementation — the tracer provider, samplers, processors, exporters — wired in once at process startup by the application owner. The payoff: a library author can instrument their code against the API alone, with zero risk of forcing a backend, an exporter, or even any telemetry at all onto whoever imports the library. If the consuming application has configured an SDK, the library's spans flow through it and inherit that app's config; if no SDK is configured, the calls are cheap no-ops and nothing breaks. This is what makes "instrument once, decide destination later" real rather than aspirational — and it means shared/internal modules should use *only* the API surface, never configuring a provider or exporter themselves.

**Prove it (Handle):** An instrumentation plan for one service: a table of what auto-instrumentation covers out of the box, three manual spans at business-meaningful boundaries with their attributes, and a note on where the API/SDK split protects shared-code consumers.

---

## Level 6 — Structured Logging & Correlation IDs

**Capability:** Make logs first-class and joinable — structured, and correlated to traces via `trace_id`/`span_id`.

**Concepts in this cluster:** structured vs. free-text logs; trace–log correlation via trace_id/span_id; correlation IDs as fields; the OTel logs bridge.

### Teaching

A **free-text** log (`"user checkout failed for some reason"`) is greppable by a human but structurally useless to a machine — you cannot facet, aggregate, or join on it. The critical failure mode is **interpolation**: writing `log.info(f"Processing order {order_id}...")` glues the variable data into the string, so it exists but isn't accessible *as data*. **Structured logging** is one rule applied consistently: emit records as key-value fields, with the message as a static category label (`"order.placement.failed"`) and every variable — user ID, amount, reason — in a named field alongside it. Now a backend can filter, group, and aggregate on those fields exactly like a database. Most modern logging libraries (structlog, Logback+JSON, pino, zap/slog) support this natively — adopting it is usually a change in *how* you call your existing logger, not a rewrite.

The decisive move that makes logs first-class under OTel is **trace–log correlation**: stamping the active `trace_id` and `span_id` onto every log record emitted during a span's execution. Without this, a slow span and your service's log stream are two separate haystacks — you're reduced to filtering logs by a rough timestamp window and hoping, which under concurrent load returns a jumble of interleaved, unrelated requests. With it, you can execute an exact query — "give me all logs where `trace_id` = X and `span_id` = Y" — and get back precisely the lines that span produced, nothing more. The reverse pivot works too: from a suspicious log line, follow its `trace_id` straight to the full trace tree. This is the literal mechanism behind "three disconnected tools become one investigation." You don't have to wire this by hand — the **logs bridge** routes your existing logging framework's output through the OTel pipeline, automatically reading the active span context at emit time and injecting `trace_id`/`span_id`, so you keep writing log statements the same way and the fields simply appear.

**Correlation IDs** generalize the idea beyond OTel's native trace fields: `tenant_id`, `session_id`, `request_id`, `job_run_id` — any identifier that lets you stitch together everything about one customer, session, or job run across services. These must be structured fields, consistently named across every service, or a cross-service join silently fails (Team A's `user_id` vs. Team B's `userId` return results from one service only). Baggage (Level 4) can propagate identifiers like `tenant_id` automatically across hops so a downstream service can add them to its own logs without the caller threading them explicitly — convenient, with the same cost/security caveats as before.

A minimal standard field set every log record should carry: `timestamp` (UTC, millisecond precision), `level`, `event` (a static category string, never interpolated), `service.name` (matching the OTel Resource attribute — critical for cross-signal pivoting), `trace_id`, `span_id`, `request_id`, and relevant domain/tenant IDs. `service.name` deserves particular weight: when it's consistent across logs, traces, and metrics, a backend can pivot across all three signals for free; when it drifts (`order-svc` vs `order_service`), that pivot silently breaks. An unstructured, uncorrelated log is, in blunt practical terms, a log you will never find when it matters — the detail exists in storage and is functionally invisible under incident pressure because you can't query for it precisely.

**Prove it (Handle):** Convert five real free-text log statements into structured records, define the standard field set every log should carry (including `trace_id`, `span_id`, and a request/correlation ID), and write a before/after showing one debugging pivot from a span to its correlated logs.

---

## Level 7 — The Collector & Exporters

**Capability:** Own the telemetry pipeline — the receivers/processors/exporters model, OTLP, and the agent/gateway topology decision.

**Concepts in this cluster:** the Collector pipeline (receivers/processors/exporters); OTLP; agent vs. gateway topology; exporters as the vendor swap point.

### Teaching

The **OpenTelemetry Collector** turns OTel from "an SDK in my app" into "a telemetry pipeline I own." It's a standalone process — not a library linked into your app, so it has its own memory, its own retry queue, and absorbs backend outages without your application even noticing. It's built from three stage types wired into named pipelines (one per signal) via a single YAML config: **receivers** accept telemetry in — natively via **OTLP** (the OpenTelemetry Protocol, over gRPC or HTTP), but also Prometheus, Jaeger, Zipkin, Fluent Bit, and more, which is what lets you introduce a Collector into an existing mixed-format stack and normalize everything into OTel's model before it reaches processing. **Processors** sit in the middle and transform the stream in a specific, meaningful order: **memory_limiter** first (sheds load rather than OOM-crashing), then filtering (drop health-check noise before anything downstream wastes work on it), then attribute/resource enrichment and transformation (including PII redaction — hashing or deleting sensitive attribute values), then **batch** last (accumulating already-processed, already-redacted records before flushing — batching before filtering means batching data you're about to discard). **Exporters** send the processed stream out to one or many backends.

Exporters are **the vendor swap point** — the single seam where vendor-neutrality stops being a slogan and becomes operational. Everything upstream (app code, SDK config, receivers, processors) is entirely backend-agnostic; only the exporter block knows about your specific backend. Migrating means changing one section of one config file — zero application code changes. This also enables **fan-out**: multiple exporters in one pipeline sending the same data to several destinations simultaneously, which is the mechanism behind zero-downtime migrations (dual-write to old and new backend, validate, then drop the old exporter) and heterogeneous routing (traces to one tool, metrics to another, logs to a third).

Two deployment topologies, usually combined: the **agent** pattern runs a Collector close to each application (sidecar or per-host daemon) — fast local offload over a near-free localhost hop, cheap stateless work (basic filtering, batching, injecting local metadata like pod name or region), and access to local context the app itself may not have. Its limitation is that it's isolated: it only sees the spans from its local application, so it structurally cannot make decisions that require seeing an entire trace. The **gateway** pattern runs a central Collector tier (a small cluster behind a load balancer) receiving from all agents, doing the heavy stateful work: **tail sampling** (Level 8) requires seeing the whole trace, so all spans of one `trace_id` must land on the same gateway instance via trace-ID-aware routing; centralized, auditable PII redaction as a single choke point; complex cross-service routing; and volume consolidation before expensive export. The combined topology — every app to its local agent, every agent to a gateway cluster, the gateway to backends — is the mature default. The single most common design mistake is trying to run tail sampling at the agent tier: an agent sees only one service's spans, so if a request's error lives on a span at a different service, the agent has no way to know and will make the wrong keep/drop call.

**Prove it (Handle):** A Collector design sketch for one system: draw the receivers → processors → exporters pipeline, decide agent vs. gateway (or both) and justify it, mark exactly where batching, PII redaction, and export fan-out live, and name the one config change that would migrate you to a new backend.

---

## Level 8 — Sampling & Cardinality

**Capability:** Reason fluently about the two great cost levers — which traces to keep, and which metric labels to bound — without going blind or bankrupt.

**Concepts in this cluster:** head vs. tail sampling and their tradeoffs; cardinality as series explosion; spotting and defusing a cardinality bomb.

### Teaching

Full-fidelity telemetry at real scale is unaffordable, so you have two cost levers: sampling (keep fewer traces) and cardinality control (keep fewer distinct metric series). Get either wrong and you either bankrupt yourself or go blind exactly when you need to see.

**Head sampling** decides whether to keep a trace at its very start — before anything has happened, encoded as a single bit in the `traceparent` sampling flag that every downstream service respects, so the whole trace agrees on keep-or-drop rather than fragmenting inconsistently. It's cheap, stateless, and requires no infrastructure beyond the SDK. Its fatal flaw is that it decides **blind**: a trace destined for a 500 error or a ten-second timeout is, at creation time, statistically indistinguishable from one that will succeed in 50ms. At a 10% sampling rate, roughly 90% of your error traces are gone before anyone knew they'd be errors.

**Tail sampling** flips the order: buffer every span of a trace until it completes (or times out), then decide based on what actually happened — keep everything that errored, keep everything that exceeded a latency threshold, sample down only the boring successes. The signal preservation is dramatically better: the traces you keep are exactly the ones you'll want during an incident. The cost is real infrastructure complexity — it requires a stateful gateway Collector where every span of a given trace is routed to the same instance (via trace-ID-consistent hashing/routing), and enough memory to buffer in-flight traces. Head and tail sampling are not mutually exclusive: a common production pattern head-samples genuinely low-value traffic (health checks) at the SDK, then routes everything else to a tail-sampling gateway for the real decision.

**Cardinality** is a structurally different cost trap. A metric isn't one number — it's identified by its name *plus* every attribute value combination, and **each unique combination is a separately stored, separately indexed time series**. A counter with a `region` label (a handful of values) is fine. The same counter with `user_id` added is a catastrophe: a million users means a million series, overnight, exploding storage, slowing every query, and sometimes saturating the backend outright — a **cardinality bomb**. The tell is simple: if the set of possible values for a label is unbounded or grows with traffic, it's high-cardinality. Common offenders: user/session/request identifiers, raw URLs with embedded IDs (`/users/8472/orders/9183` instead of the templated `/users/{id}/orders/{id}`), raw error message text, and anything with sub-second timestamp granularity.

None of that data is meaningless — you genuinely want to know which user had a slow request. The point is that **metrics is structurally the wrong place to ask that question**. A span attribute or a structured log field with a unique value per request costs almost nothing (one field on one record, found via index/filter scan, not a stored series). The fix is one of two things: **bound the label** (route-template instead of raw path, error class instead of raw message), or **move it to traces/logs**, where high cardinality is cheap and expected. Practically: metrics carry stable, low-cardinality, alertable signals; traces and logs carry the unbounded, per-request detail you use for investigation — this is not a limitation, it's the architecture working as designed.

**Prove it (Handle):** A sampling-and-cardinality decision doc for one service: choose head vs. tail sampling (or both) with a rule that always keeps errors and slow traces, then audit your metric labels and flag every high-cardinality bomb with a concrete fix (bound it, or move it to traces/logs).

---

## Level 9 — From Telemetry to Answers

**Capability:** Close the loop from signal to decision — instrument backward from the questions you'll need to answer, and run a real cross-signal investigation fluently.

**Concepts in this cluster:** instrumenting toward questions; SLI/SLO/error budget/burn rate; RED and USE; cross-signal investigation.

### Teaching

The expert inversion: instead of instrumenting whatever is easy (auto-instrumentation defaults, whatever the last engineer wired up) and hoping dashboards fall out, you start from the specific questions you'll need to answer under pressure — *is the service failing users right now, and how badly? which operation is slow? what exact error, on what input?* — and instrument backward from them. Every span, metric, and log field should map to at least one such question; anything that doesn't is decoration you're paying for.

The formal version of "is it working?" is a **Service Level Indicator**: a precise ratio, `good events ÷ valid events`. **Valid** defines the denominator (which requests count as attempts — excluding health checks and synthetic probes). **Good** defines the numerator (success by the user's definition — critically including a *latency threshold*, not just non-error status; a 200 after 30 seconds is not a good event, and an SLI that ignores this can be green while users stare at a spinner). Common shapes: availability SLIs, latency SLIs (often at multiple percentiles), quality SLIs (correct/complete response, not just non-error), and freshness SLIs (data staleness).

An **SLO** is a target for that SLI over a rolling window — e.g., 99.9% over 30 days — and it encodes a real business decision about acceptable failure. Too tight an SLO for your actual infrastructure produces a budget that's always exhausted, which produces a team permanently in incident mode, which makes the number meaningless. The SLO implies an **error budget**: the complement of the target over the window (99.9%/30 days ≈ 43 minutes of allowed failure) — a spendable resource, not just a compliance number: a full budget means you can ship riskier changes; a nearly-empty one means slow down. **Burn rate** is the ratio of your current error rate to the rate that would exactly exhaust the budget by window's end — burn rate 1 means "spending exactly on pace," burn rate 10 means "gone in a tenth of the window." This is the bridge from raw metric jitter (meaningless) to an alertable signal (meaningful): you don't page on "CPU over 80%," you page on budget consumption, because that ties the alert directly to user-visible harm rather than an arbitrary internal threshold.

**Fast-burn / slow-burn** is the standard two-tier alert structure: fast-burn evaluates over a short window (minutes) at a high burn-rate multiplier (e.g., 14x — exhausts the budget in about an hour) and pages someone immediately — it catches acute outages. Slow-burn evaluates over a longer window (hours) at a lower multiplier (e.g., 3x — exhausts the budget in days) and files a ticket rather than waking anyone — it catches a quiet sustained bleed that never crosses a single sharp threshold. Neither alert names a cause; both say the same thing — "the user experience is degrading at a rate that consumes budget" — which reframes the investigation as starting fresh from the user's perspective, not from a pre-guessed symptom.

Two complementary frameworks tell you *what* to measure before you can define an SLI: **RED** (Rate, Errors, Duration) for request-driven services — throughput, error fraction, latency distribution — deliberately narrow, because internal resource metrics (CPU, memory) don't matter if the service is meeting its latency SLO regardless of how busy it looks. **USE** (Utilization, Saturation, Errors) for resources the service depends on — connection pools, queues, CPU — where **saturation** (work piling up) is often the leading indicator that appears *before* errors do. Apply RED to what serves users; apply USE to what those services consume.

The payoff is the **cross-signal investigation**: an SLO/burn-rate alert fires (something's wrong, and it matters); you pivot to metrics broken down by an attribute like `http.route` to scope which endpoint; you pivot to traces filtered to that route and `status=error` to find the wide bar that owns the latency and its status-code attribute; you copy that span's `trace_id` and pivot to correlated logs to get the exact exception and triggering input; you check the failing dependency's own RED/USE metrics to find the root cause (e.g., a connection pool at 97% utilization, saturated, since before the alert even fired). This entire chain only works because every lower rung was done correctly: propagation (L4) kept the trace whole across every hop; instrumentation (L5) put meaningful, convention-following attributes on the right spans; structured logging (L6) stamped `trace_id` onto every record; tail sampling (L8) kept the error trace instead of discarding it blind. The final discipline at this level is pruning: for every signal you emit, you should be able to name a specific on-call scenario where you'd need it — if you can't, it's cost without payoff.

**Prove it (Handle):** Define one real SLI (good÷valid ratio) and SLO for a service, specify fast-burn and slow-burn alerts with justified windows, classify the service's key signals under RED or USE, and write a worked cross-signal investigation: alert → trace → correlated log → root cause.

---

## Level 10 — Observability Architecture & Governance

**Capability:** Architect and govern telemetry for an entire fleet, where the dominant problem is consistency, not any single service's instrumentation.

**Concepts in this cluster:** fleet-wide resource and semantic-convention contract; Collector topology; sampling and cardinality policy; the cost model; vendor-neutrality as strategy; the decision record.

### Teaching

At fleet scale the problem stops being "is this one service well-instrumented" and becomes "does everyone's telemetry speak the same language" — because correlation across teams only works if everyone agrees on vocabulary. Ten thousand houses built by different crews with no agreed street names is a city where the dispatcher can't find the fire; ten services with different attribute names for the same concept is telemetry that can't be joined during a cross-service incident.

The **fleet-wide resource model** is the coordinate system: every signal from every service must be tagged with `service.name` (the canonical, human-meaningful name — not a hostname or container ID; the primary join key across signals), `deployment.environment`, `service.version` (what lets you correlate a latency spike to a specific release), and ownership metadata. This is governance, not engineering — a Collector processor can enrich missing fields from Kubernetes metadata, but the authoritative `service.name` must be set correctly at the SDK level, or enrichment can't save you from an orphaned "unknown" stream nobody can route to a team.

The **semantic-convention contract** extends OTel's built-in conventions (Level 3) into a fleet-wide enforced agreement: which conventions are required, which org-specific attributes exist and under what exact names and cardinality rules, which patterns are forbidden (raw user IDs, request UUIDs, full parameterized SQL as attributes), and — critically — *how it's enforced* (a CI linter that fails builds, a Collector processor that drops/hashes violations, or both). A contract that lives only as a wiki page is a wishlist; a contract enforced in the pipeline is what actually keeps `http.route` joinable between Team A and Team B six months after everyone forgot the page existed.

**Collector topology** at fleet scale is the canonical two-tier pattern made explicit and governed: the **agent** tier (one per host/pod) receives locally, adds local context, batches, and does zero stateful work — no tail sampling, because it structurally cannot see a whole trace. The **gateway** tier (a load-balanced cluster, never a single instance) does everything stateful: tail sampling with trace-ID-aware routing so all of one trace's spans land on the same replica, centralized PII redaction as a single auditable choke point, fan-out to multiple backends, and cross-team routing. Every rule that lives in the Collector config is a rule enforced consistently without depending on every team to implement it correctly themselves — that's the actual governance dividend.

**Sampling and cardinality become policy, not per-team choice.** The tail-sampling rule set is authoritative and lives in the gateway config, versioned and reviewed like application code: always keep errored traces, always keep traces past a latency threshold tied to your SLOs, probabilistically sample the rest at a rate driven by your cost model, keep a small always-on baseline for comparison. **Cardinality budgets** are a governed ceiling — a fleet-wide total series count, divided into a per-service allotment — enforced by gateway processors that reject or hash offending labels, with new metrics reviewed *before* they ship rather than discovered on a bill.

The **cost model** is volume × cardinality × retention: volume (events/sec, scaling with traffic and sampling rate), cardinality (unique series for metrics; average attribute richness for traces/logs), and retention (each day kept multiplies storage cost). The model's use isn't a precise dollar prediction — pricing shifts, always verify current figures against the vendor — it's for reasoning about tradeoffs: halving your "boring success" sample rate cuts trace volume nearly in half; quartering metric cardinality cuts metrics cost roughly proportionally; shortening log retention cuts storage cost linearly, at the price of a narrower forensic window. Every one of these is really the same question in disguise: *which questions do we need to keep answerable, and what does it cost to keep them so?*

**Vendor-neutrality as strategic asset** means enforcing, architecturally, that no service ever writes directly to a vendor-specific endpoint or imports a vendor's proprietary SDK — every SDK speaks OTLP to the local agent, the vendor lives *exclusively* in the gateway's exporter config. Organizations that did this treat a backend migration as a weekend of configuration (add the new exporter, dual-write, validate parity, remove the old one) with zero code touched. Organizations that didn't treat the same migration as a multi-quarter project across every repository.

The deliverable of mastery is a **decision record** — not an abstract design doc, but a set of specific, justified choices, each answered against two questions: *which questions does this choice keep answerable, and what does it cost to keep them so?* If you can't answer a sampling policy or a cardinality budget in those terms, it's a cargo-culted number, not a decision. The record is a living document, reviewed on a cadence (at minimum annually, or whenever traffic doubles, a new signal appears, or an incident reveals a coverage gap it should have caught) — and this rung depends on everything below it: you can't govern cardinality without the data model (L3), can't design a topology without propagation (L4) and sampling (L8), can't justify a contract without knowing what makes telemetry into answers (L9). A master can take an organization from "three disconnected tools, an exploding bill, and dashboards nobody trusts" to a correlated, governed, portable, affordable observability practice — and defend every tradeoff in exactly those terms.

**Prove it (Handle):** An observability architecture decision record for a multi-service system: the resource/semantic-convention contract, the Collector topology with per-stage responsibilities, the sampling and cardinality-budget policy, a volume × cardinality × retention cost estimate (with "verify against current backend pricing" callouts), and a paragraph on how vendor-neutrality lets you migrate backends without re-instrumenting — each choice justified by the questions it keeps answerable.

---

## Glossary

- **Agent (deployment pattern)** — A Collector running close to an app (sidecar/per-host daemon) for fast local offload and enrichment before data travels further.
- **API/SDK split** — OTel's separation of the programming surface (API, depended on by code/libraries) from the runtime implementation (SDK, configured once at app startup); lets libraries be instrumented without imposing a backend on consumers.
- **Automatic (zero-code) instrumentation** — Agent/libraries that patch known frameworks and clients to emit spans with little or no code change; broad but blind to business logic.
- **Baggage** — Propagation mechanism for arbitrary application key-value pairs (tenant ID, feature flag) alongside trace context; readable by every hop, so never sensitive, and not automatically telemetry unless explicitly recorded as an attribute.
- **Burn rate** — Speed of error-budget consumption; 1x = exactly on pace, 10x = budget gone ~10x faster than planned.
- **Cardinality** — Number of distinct time series a metric generates from unique attribute-value combinations; the primary cost/scale driver for metrics.
- **Cardinality bomb** — An unbounded or per-request metric label (user ID, UUID, raw URL) that explodes series count; fix by bounding the label or moving the value to traces/logs.
- **Cardinality budget** — A governed ceiling on unique time series per metric/team, enforced by pipeline processors rather than discovered on a bill.
- **Collector** *(see OpenTelemetry Collector)*
- **Context** — In-process carrier of the active span's trace/span IDs so new spans auto-attach to the right parent.
- **Context propagation** — Serializing context across a network/async boundary so a downstream service continues the same trace instead of starting a new one; the most common cause of broken traces is a missed propagation point.
- **Correlation ID** — A stable identifier (request/session/tenant ID) stamped as a structured field across signals to stitch together everything about one request or customer.
- **Cost model (volume × cardinality × retention)** — The three levers determining observability cost.
- **Cross-signal investigation** — The practiced workflow: metric/SLO alert → trace showing where → correlated logs showing why.
- **Decision record** — A written justification of an observability architecture choice in terms of which questions stay answerable and what they cost.
- **Error budget** — Total allowed failure implied by an SLO — the complement of the target over the window.
- **Exporter** — Final Collector/SDK stage sending telemetry to one or more backends; the seam where vendors are swapped or fanned out.
- **Fast-burn / slow-burn alert** — Two-tier SLO alerting: fast-burn pages on rapid budget consumption (acute), slow-burn tickets on sustained quiet degradation.
- **Free-text log** — A human-readable log line with variable data embedded in the string; greppable but not reliably queryable or joinable.
- **Gateway (deployment pattern)** — A central Collector tier doing stateful/expensive work (tail sampling, org-wide policy, routing) that requires seeing the whole trace or fleet.
- **Head sampling** — Keep/drop decided at trace start, before the outcome is known; cheap and stateless, but blind to errors and slow outliers.
- **Instrumentation** — The act of adding code/agents that make a system emit telemetry.
- **Log** — A timestamped record of a discrete event, carrying the specific detail metrics and traces summarize away.
- **Logs bridge** — OTel's mechanism for routing an existing logging framework's output through the OTel pipeline, auto-injecting trace context without rewriting log statements.
- **Manual instrumentation** — Developer-written spans, attributes, and exception recording around business logic the auto layer can't see.
- **Metric** — A cheap, pre-aggregated number tracked over time; answers "is something wrong, and roughly how wrong?"
- **Monitoring** — Watching a predefined set of known failure modes and alerting on thresholds; cannot help with a failure mode you didn't anticipate.
- **Observability** — The property of asking new, unanticipated questions about a system purely from data it already emits, without shipping new code.
- **OpenTelemetry (OTel)** — The CNCF open, vendor-neutral standard, data model, API, SDK, wire protocol, and Collector for producing and shipping telemetry.
- **OTel API** — The thin, stable programming surface for creating spans/metrics; a no-op until an SDK is registered.
- **OTel SDK** — The concrete, configured implementation of the API (samplers, processors, exporters), registered once at startup.
- **OTLP (OpenTelemetry Protocol)** — The canonical wire protocol for OTel telemetry between SDKs, Collectors, and backends.
- **parent_span_id** — Field identifying which span called this one, forming the trace tree; the root span has none.
- **Processor** — Middle Collector/SDK stage that transforms the stream in flight: batching, filtering, enriching, redacting, sampling.
- **Receiver** — Ingestion stage of a Collector, listening for telemetry over OTLP and other protocols.
- **RED method** — Rate, Errors, Duration — the three measurements for request-driven services.
- **Resource** — Attributes describing the entity producing telemetry (service.name, version, environment, host), attached to every signal.
- **Sampling** — Recording only a representative subset of traces to control volume and cost.
- **Sampling flag** — The bit in `traceparent` signaling whether a trace was selected for recording; all services in the chain respect it.
- **Semantic conventions** — OTel's standardized dictionary of attribute names and span-naming rules for portability across languages and vendors.
- **Semantic-convention contract** — A fleet-wide enforced agreement that every team's instrumentation follows the same attribute names.
- **Service.name** — The resource attribute identifying the emitting service; the primary key for cross-signal correlation.
- **Signal** — OTel's term for a telemetry category: logs, metrics, or traces.
- **SLI (Service Level Indicator)** — A precise signal, typically good events ÷ valid events, reflecting user experience.
- **SLO (Service Level Objective)** — The agreed target value for an SLI over a rolling window.
- **Span** — The atomic unit of a trace: one named, timed operation with start/end time, status, kind, and attributes.
- **Span attributes** — Key-value pairs on a span describing the work performed.
- **Span kind** — A span's role: SERVER, CLIENT, PRODUCER/CONSUMER, or INTERNAL.
- **Span status** — A span's outcome: UNSET (default), OK, or ERROR.
- **Structured logging** — Emitting logs as key-value/JSON fields with variable data in named fields, not interpolated into the message.
- **Tail sampling** — Buffering a full trace, then deciding keep/drop based on actual outcome (errors, slow outliers kept); requires a stateful gateway.
- **Telemetry** — All data a running system emits about its own behavior: logs, metrics, traces.
- **Three pillars** — Logs, metrics, traces — the three shapes of observability data.
- **Time series** — A single named stream of metric values identified by one unique attribute-value combination.
- **Trace** — The complete record of one request's journey, as a tree of spans sharing one `trace_id`.
- **trace_id** — The identifier shared by every span in a trace; the join key for the tree and for correlated logs.
- **Trace waterfall** — The visualization of a trace as nested time bars; the wide, late-starting bar owns the latency.
- **Trace–log correlation** — Stamping `trace_id`/`span_id` onto every log record to enable pivoting between a span and its exact logs.
- **traceparent** — The primary W3C Trace Context header: version, trace_id, parent_span_id, sampling flags.
- **tracestate** — Companion W3C header carrying vendor-specific state alongside `traceparent`; must be preserved even if unrecognized.
- **USE method** — Utilization, Saturation, Errors — the three measurements for resource health (queues, CPU, pools).
- **Vendor-neutrality** — OTel's property of letting you instrument once and route to (or switch) any compliant backend without touching instrumentation.
- **W3C Trace Context** — The IETF-standardized header spec (`traceparent`/`tracestate`) for propagating trace context across a network hop.

*OpenTelemetry's spec, component maturity, and vendor pricing all change — verify current stability levels and cost figures against opentelemetry.io/docs before committing to an architecture.*
