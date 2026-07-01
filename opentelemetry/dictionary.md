# OpenTelemetry & the Observability Discipline — Dictionary

Every term used across the ten lessons, defined in plain English and sorted roughly alphabetically.

---

- **Agent (deployment pattern)**: A Collector instance running close to an application — as a sidecar container or a per-host daemon — so the app can offload telemetry quickly over localhost rather than crossing a network. Keeps the app's blast radius small and adds local enrichment before data travels further.

- **API/SDK split**: OTel's deliberate separation of the programming surface (the API) from the runtime implementation (the SDK). Library authors depend only on the lightweight API, so their code emits spans without dragging a backend choice into the consumer's process; the application owner wires in the SDK once at startup.

- **Automatic (zero-code) instrumentation**: An agent or set of instrumentation libraries that patch known frameworks, HTTP clients, and database drivers to emit spans with little or no developer effort. Gives broad coverage across well-known libraries immediately but cannot see the business logic living between those library calls.

- **Baggage**: A propagation mechanism that carries arbitrary application key-value pairs — such as tenant ID, feature-flag state, or user tier — alongside trace context across network hops. Baggage is readable by every service in a request's path, so it should never carry sensitive data and its size should be kept small to avoid header bloat.

- **Burn rate**: The speed at which a service is consuming its error budget; a burn rate of 1× means budget depletes at exactly the pace implied by the SLO, while a rate of 10× means the full monthly budget vanishes in roughly three days. Fast-burn and slow-burn alerts fire at different thresholds to catch both acute outages and quiet sustained degradation.

- **Cardinality**: The number of distinct time series a metric generates, determined by the unique combinations of its attribute values. Low cardinality (a handful of HTTP methods or status-code classes) is fine; unbounded cardinality (one series per user ID or UUID) overwhelms storage and query engines.

- **Cardinality bomb**: A metric label whose value is unbounded or per-request — raw URLs, user IDs, request UUIDs — that detonates the series count into the millions and explodes storage cost and query time. The correct fix is to move that high-cardinality detail into a span attribute or structured log field, where it belongs.

- **Cardinality budget**: A governed ceiling on the number of unique time series allowed per metric or per team, enforced by Collector processors (dropping or truncating offending labels) rather than discovered as a surprise line item on a vendor bill.

- **Collector** *(see OpenTelemetry Collector)*

- **Context**: The in-process object that holds the currently active span's trace ID and span ID, making it available to child spans without being passed as an explicit argument. When new spans are created, the SDK reads context to set the correct parent automatically.

- **Context propagation**: The act of serializing the active context — trace ID, span ID, and sampling flag — into wire headers (or message metadata) when crossing a process boundary, so the downstream service can continue the same trace rather than start a fresh, disconnected one. Missing a propagation point is the single most common cause of broken traces.

- **Correlation ID**: A stable identifier — request ID, session ID, tenant ID — stamped as a structured field on every log, span attribute, and metric exemplar that touches a given request or customer. Lets an engineer pull everything related to one event across all signals without grep-and-pray.

- **Cost model (volume × cardinality × retention)**: The three levers that determine what an observability practice costs: how many events are emitted (volume), how many unique series are tracked (cardinality), and how long data is kept (retention). Governing all three — not just volume — is what keeps bills predictable.

- **Cross-signal investigation**: The practiced workflow of moving from a metric or SLO alert, to a trace showing which operation is slow or failing, to the correlated log records that carry the exact error message, payload, or decision that explains why. Each signal hands off to the next rather than being investigated in isolation.

- **Decision record**: A short written document capturing an observability architecture choice — why a particular sampling strategy, Collector topology, or cardinality limit was chosen — framed in terms of which questions remain answerable and what they cost. Prevents teams from re-litigating settled tradeoffs or unknowingly undoing them.

- **Error budget**: The total allowed failure implied by an SLO — the complement of the target reliability over the measurement window. A 99.9% monthly SLO grants roughly 43 minutes of downtime; spending that budget faster than planned is the signal to stop shipping and focus on reliability.

- **Exporter**: The final stage in an SDK pipeline or Collector, responsible for sending serialized telemetry to one or more backends (Jaeger, Prometheus, a vendor's SaaS endpoint). Swapping or fan-outing backends without touching application code is done by reconfiguring exporters.

- **Fast-burn / slow-burn alert**: A two-tier alerting pattern for SLO error budgets. Fast-burn pages on-call immediately when consumption is rapid enough to exhaust the budget in hours; slow-burn files a ticket when a quiet sustained leak will exhaust it over days. Together they cover both acute outages and creeping degradation.

- **Free-text log**: A log line written as a human-readable prose string with variable data interpolated directly into the message. Greppable but not reliably queryable, aggregatable, or joinable by field — the pattern that structured logging replaces.

- **Gateway (deployment pattern)**: A central, high-capacity Collector tier that receives telemetry from agents across the fleet and performs stateful or expensive operations: tail sampling (which requires seeing the full trace), org-wide policy enforcement, and routing to multiple backends. Agents offload quickly; gateways decide and route.

- **Head sampling**: A sampling decision made at the very start of a trace — before any spans have been completed and the outcome is unknown. Cheap and stateless, but blind: it discards errors and slow traces at the same rate as boring successes unless configured to keep 100% of everything (defeating the purpose).

- **Instrumentation**: The act of adding code (spans, metric increments, log statements) or attaching agents that cause a system to emit telemetry. Good instrumentation is deliberate — placed where business-meaningful questions will be asked — not just sprayed everywhere.

- **Log**: A timestamped record of a discrete event — an error, a decision, an incoming payload — carrying the specific contextual detail that metrics summarize away and traces merely point at. The signal you read to understand exactly what happened on a given line of execution.

- **Logs bridge**: OTel's mechanism for routing output from an existing logging framework (Logback, Winston, slog) through the OTel pipeline so those log records are enriched with the active trace context and flow alongside the other signals. Avoids rewriting logging calls while gaining trace–log correlation.

- **Manual instrumentation**: Developer-written spans, attribute additions, and exception recordings around business logic that the automatic layer cannot introspect. Necessary for anything application-specific: pricing decisions, queue-depth checks, tenant-level operations.

- **Metric**: A cheap, pre-aggregated number tracked over time — a count, a rate, a latency percentile, a gauge — that answers "is something wrong and roughly how wrong?" Metrics are the right signal to dashboard and alert on because they are low-cost to store and query even at high sample rates.

- **Monitoring**: The practice of watching a predefined set of known failure modes — disk full, CPU over threshold, heartbeat missing — and firing an alert when one crosses its limit. Monitoring catches anticipated failures; it cannot help you investigate a failure mode you had not yet imagined.

- **Observability**: The property of a system that lets an engineer ask new, previously unanticipated questions about its internal state purely from the data it already emits — without deploying new code to investigate. Higher observability means shorter time-to-understanding for novel failures.

- **OpenTelemetry (OTel)**: The CNCF project that defines an open, vendor-neutral data model, API, SDK, wire protocol, and Collector for producing and shipping telemetry. By separating how telemetry is generated from where it goes, OTel lets teams instrument once and switch or fan out backends freely.

- **OTel API**: The thin, stable programming surface that application and library code depends on to create spans, record metrics, and emit log records. The API has no opinion about backends; it is a no-op until an SDK implementation is registered.

- **OTel SDK**: The concrete, configured implementation of the OTel API — wiring together samplers, span processors, exporters, and resource detection — registered once at process startup. The SDK is where backend choices, sampling rates, and batching behavior are decided.

- **OTLP (OpenTelemetry Protocol)**: The canonical wire protocol for transmitting OTel telemetry between SDKs, Collectors, and backends, available over gRPC and HTTP/JSON. Speaking OTLP to a Collector is the recommended pattern because it keeps all routing logic out of the application.

- **parent_span_id**: The field on a span that identifies which span called it, establishing the parent-child relationship that makes a trace a tree. A root span has no parent_span_id; every other span inherits the context of the span that created it.

- **Processor**: The middle stage in a Collector or SDK pipeline that transforms the telemetry stream in flight — batching records for efficiency, filtering out noisy or sensitive data, enriching spans with resource attributes, or making tail-sampling decisions. Processors are where operational policy lives without touching application code.

- **Receiver**: The ingestion stage of an OTel Collector that listens for incoming telemetry over one or more protocols — natively OTLP, but also Jaeger, Zipkin, Prometheus scrape, and others. Multiple receivers can run simultaneously so the Collector accepts telemetry from heterogeneous sources.

- **RED method**: A framework for measuring the health of request-driven services using three signals: Rate (how many requests per second), Errors (what fraction fail), and Duration (how long they take). RED gives a concise SLI surface for any service that handles discrete requests.

- **Resource**: The bundle of attributes describing the entity that produced the telemetry — service name, version, deployment environment, host, container ID — attached once to all signals from that process. Resources are what make fleet-wide queries possible: "show me all errors from service X in production."

- **Sampling**: The practice of recording and storing only a representative subset of traces to control volume and cost. The art is in choosing which traces to keep: random sampling is simple; intelligent sampling retains errors, outliers, and slow traces at higher rates.

- **Sampling flag**: The single bit inside the `traceparent` header (the `flags` field) that signals whether this trace has been selected for recording. All services in the call chain respect this flag so the keep-or-drop decision made at the head is applied consistently across every span of the trace.

- **Semantic conventions**: OTel's standardized vocabulary of attribute names, span naming patterns, and metric names for common operations — HTTP requests, database calls, messaging systems, RPC. Adhering to conventions makes telemetry portable: the same dashboards, alerts, and queries work across any conforming service or language.

- **Semantic-convention contract**: A fleet-wide agreement, usually enforced via linting or Collector processors, that every team's instrumentation follows the same attribute names and naming rules. Without it, one team's `http.url` and another's `request.url` cannot be queried together.

- **Service.name**: The standard OTel resource attribute that identifies the service emitting telemetry. It is the primary key for filtering and correlating signals across a distributed system; missing or duplicated service names are among the most common instrumentation mistakes.

- **Signal**: OTel's term for a category of telemetry data. The three defined signals are logs, metrics, and traces, each with its own data model and pipeline, but all sharing the resource and context layers so they can be correlated.

- **SLI (Service Level Indicator)**: A carefully chosen metric that directly reflects the user experience — typically expressed as the ratio of good events to total valid events (e.g., successful HTTP responses over all non-health-check requests). SLIs are the inputs to SLOs and should measure what users actually feel.

- **SLO (Service Level Objective)**: The agreed target value for an SLI over a rolling time window — for example, 99.9% of requests complete successfully over any 30-day period. SLOs replace raw uptime percentages with a quantified, budgetable reliability commitment.

- **Span**: The atomic unit of a trace: one named, timed operation with a start time, end time, status, kind, and a set of key-value attributes. Spans nest into a tree via parent-child relationships to form a complete trace.

- **Span attributes**: Key-value pairs attached to a span that describe the work it performed — the HTTP route, the database query, the response status code, the user tier. Attributes are what make a trace searchable and filterable; sparse attributes mean traces can only tell you a span was slow, not why.

- **Span kind**: An enum on a span indicating its role in the interaction: `SERVER` (received an inbound call), `CLIENT` (made an outbound call), `PRODUCER` / `CONSUMER` (sent or received a message asynchronously), or `INTERNAL` (in-process work with no external boundary). Kind affects how UIs render traces and how sampling decisions can be targeted.

- **Span status**: The outcome marker on a span: `UNSET` (default, not explicitly marked), `OK` (explicitly succeeded), or `ERROR` (something went wrong). Setting `ERROR` with an attached exception event is the correct way to make a failure findable via trace search.

- **Structured logging**: Emitting log records as machine-parseable key-value pairs or JSON objects, with variable data in named fields rather than interpolated into a prose message string. Structured logs are filterable, aggregatable, and joinable in a way that free-text logs are not.

- **Tail sampling**: A sampling strategy that buffers all spans for a trace until the trace is complete, then decides whether to keep or drop it based on the actual outcome — retaining errors and slow traces, sampling healthy fast ones. Requires a stateful Collector (typically a gateway) that sees the whole trace before deciding.

- **Telemetry**: The collective term for all data a running system emits about its own behavior: logs describing discrete events, metrics tracking aggregated numbers over time, and traces recording the path of individual requests. OTel provides a unified model for generating, transporting, and correlating all three.

- **Three pillars**: The widely used framing that logs, metrics, and traces are the three distinct shapes of observability data, each answering a different class of question. Under OTel they share a resource model and context layer so they can be correlated rather than siloed.

- **Time series**: A single named stream of metric values sampled at regular intervals, identified by one unique combination of metric name and attribute values. Every distinct combination of labels creates a separate time series; this is why cardinality is the primary cost driver for metrics storage.

- **Trace**: The complete record of a single request's journey through a distributed system, represented as a tree of spans all sharing the same `trace_id`. A trace answers "where did the time go and which service or operation was responsible?"

- **trace_id**: The globally unique identifier shared by every span that belongs to the same request trace. It is generated at the root span, propagated via `traceparent` across every hop, and is the join key that assembles all spans into a tree — and that correlates logs back to the trace that produced them.

- **Trace waterfall**: The canonical UI visualization of a trace as nested horizontal time bars, where horizontal position is wall-clock time and nesting represents parent-child span relationships. A bar that starts late and is wide reveals where the latency actually lives, as opposed to where the caller is waiting.

- **Trace–log correlation**: The practice of stamping the active `trace_id` and `span_id` onto every log record emitted during that span's execution. Enables the pivoting workflow: find a slow or erroring span in a trace, click through to the exact log lines that fired during it, without scanning all logs for the time range.

- **traceparent**: The primary W3C Trace Context HTTP header, carrying four fields: the spec version, the `trace_id`, the `parent_span_id` of the sending span, and the sampling flags. Any HTTP library or messaging system that reads and writes this header can participate in distributed tracing.

- **tracestate**: A companion W3C Trace Context header that travels alongside `traceparent` and carries vendor-specific or additional tracing state as a list of key-value pairs. Vendors use it for things like sampling metadata or routing hints without polluting the standard `traceparent` fields.

- **USE method**: A framework for measuring resource health using three signals: Utilization (how busy the resource is as a fraction of capacity), Saturation (how much demand is queued waiting), and Errors (how often the resource fails). USE complements RED: RED for services, USE for the infrastructure they run on.

- **Vendor-neutrality**: The property OTel provides of letting teams instrument their code once against the open standard API, then route that telemetry to any compliant backend — or switch backends — without modifying application instrumentation. The Collector's exporter stage is where backend choice is expressed.

- **W3C Trace Context**: The IETF-standardized HTTP header specification that defines how trace context is serialized onto a network request, using the `traceparent` and `tracestate` headers. Adoption by every major HTTP framework and cloud platform means traces can cross organizational and vendor boundaries without breaking.
