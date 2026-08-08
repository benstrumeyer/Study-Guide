# L07 — The Collector & Exporters

> **The pipeline you own**: the OpenTelemetry Collector turns a collection of instrumented apps into a governed, vendor-neutral telemetry pipeline — apps speak OTLP to one place, and that place alone decides where data goes, how it is shaped, and what it costs.

**Tier:** Advanced  ·  **Lesson handle:** A Collector design sketch for one system: draw the receivers → processors → exporters pipeline, decide agent vs. gateway (or both) with justification, mark exactly where batching, PII redaction, and the export fan-out live, and name the one config change that would migrate you to a new backend.

---

## Intuition

Picture a large office building — twenty floors, two hundred tenants, a constant river of mail flowing in and out every day. Each tenant generates their own correspondence: invoices, parcels, confidential documents, promotional mailers. Left to their own devices, each tenant would have to negotiate their own carrier contracts, figure out how to stamp packages, worry about whether their mail is addressed correctly, and keep a stock of every courier's proprietary envelopes. That is the world without a Collector: every application linked to a vendor SDK, every team responsible for their own credentials, their own retry logic, their own batching strategy, and their own migration pain the day the contract changes.

Now introduce a professional mailroom in the lobby. The mailroom has **inbound docks** — the loading bays where mail arrives in whatever format the sender used, no matter the carrier. It has a **sorting and processing floor** — where staff bundle small letters into efficient batches, open confidential envelopes only long enough to black out sensitive fields before resealing, check addresses, and affix the right postage. And it has **outbound courier desks** — one for FedEx, one for UPS, one for the internal courier that goes only to the sister building down the street. The tenants upstairs never interact with any carrier directly. They drop their mail in the lobby chute and go back to work. The mailroom decides which courier takes which parcel, and on the day the building switches from FedEx to a new carrier, the tenants notice nothing. The chute address does not change. The lobby phone number does not change. Only the outbound desk arrangement changes.

The **OpenTelemetry Collector** is that mailroom. Your applications are the tenants. OTLP — the OpenTelemetry Protocol — is the standard lobby chute format that every tenant uses. Receivers are the inbound docks. Processors are the sorting floor. Exporters are the outbound courier desks. The moment you put a Collector in your architecture, you have separated the question "how do I instrument my code?" from the question "where does telemetry end up?" That separation is what makes vendor-neutrality real rather than theoretical.

---

## What's actually happening

### The Collector as a standalone process

The Collector is not a library you link into your application. It is a separate, independently deployed process — its own binary, its own config file, its own resource footprint. It runs alongside your application stack, not inside it.

This distinction matters more than it might seem. A library you link into your app shares fate with your app: if your app is CPU-saturated, so is the telemetry export path. If your app crashes mid-trace, partially buffered spans are lost with it. A separate process has its own memory, its own retry queue, its own goroutines for flushing to the network. If the downstream backend goes down, the Collector absorbs the back-pressure, retries with exponential backoff, and your application continues running unaware of the disruption. Your app's OTLP calls hit the local Collector and return quickly. The Collector handles the chaos downstream.

The Collector is distributed as two flavors: the **Core distribution** (the minimal set of components maintained by the OTel project itself) and the **Contrib distribution** (the much larger set that includes community-maintained receivers, processors, and exporters for dozens of vendor formats and third-party systems). For most real deployments you reach for Contrib, because that is where the receiver for your existing metrics format lives and where the exporters for your chosen backends are.

Configuration is a single YAML file that declares three top-level sections — `receivers`, `processors`, `exporters` — and then a `service` section that wires them into named pipelines. A pipeline is just a list: "for the traces signal, receive from these receivers, pass through these processors in order, then hand to these exporters." Traces, metrics, and logs each get their own pipeline, but they share the same pool of declared components. You can run multiple pipelines, fan out to multiple exporters, and chain different processor sets for different signals.

```yaml
receivers:
  otlp: { protocols: { grpc: {} } }
processors:
  batch: { timeout: 5s, send_batch_size: 512 }
exporters:
  otlp/tempo:
    endpoint: tempo.internal:4317
service:
  pipelines:
    traces: { receivers: [otlp], processors: [batch], exporters: [otlp/tempo] }
```
*The three top-level sections declared once, then wired into a named pipeline in `service`.*

### Receivers: the inbound docks

A receiver defines how telemetry enters the Collector. The most important is the **OTLP receiver**, which listens for OTel's own native protocol over gRPC or HTTP/protobuf. Every modern OTel SDK can speak OTLP, so if you control the application stack and are starting fresh, configuring every service to send OTLP to the local Collector is the clean path.

The wider value of the receiver catalog is migration. Real systems are not greenfield. They have Prometheus scrapers exporting metrics in the Prometheus text format, Jaeger clients sending spans to a Jaeger collector endpoint, Zipkin clients, Fluent Bit agents writing logs in the Fluent format, StatsD counters. The Collector has receivers for all of these. This means you can introduce the Collector into an existing mixed-format stack, have it ingest everything it already knows how to speak, and then normalize all of it into OTel's internal data model before it reaches the processing stage. The receiving format is entirely decoupled from the exporting format. You can receive Prometheus metrics and export them to Datadog. You can receive Jaeger spans and export them as OTLP to Grafana Tempo. The Collector becomes the translation layer that lets you modernize incrementally.

One subtlety: the OTLP receiver over gRPC binds to a port and waits for pushes. The Prometheus receiver, by contrast, scrapes — it polls configured targets. Both are "receivers" in the Collector model, but they have different operational characteristics. Knowing which of your receivers are push-based and which are pull-based matters for firewall rules and latency expectations.

### Processors: the sorting floor

Processors sit between receivers and exporters. They see every piece of telemetry that passes through and can transform it, filter it, augment it, or buffer it. They run in the order declared in the pipeline. The order is not arbitrary — it matters which processor sees the data first.

**Batch processor.** The single most universal processor. Without it, every span is exported as it arrives: one network call per span, thousands of network calls per second under any real load. The batch processor holds spans in memory until either a configurable time window closes or a configurable batch size is reached, then flushes the whole batch in a single export call. This turns thousands of round trips into tens of round trips. The downstream backend's ingestion layer thanks you. The network bill thanks you. The latency profile of your application thanks you, because it is not waiting for export acknowledgment on every span. Put the batch processor in almost every pipeline, close to the exporter.

**Filter processor.** Drops telemetry you do not want to pay for or look at. Health check spans — the constant stream of "is the server alive?" pings your load balancer fires at every instance every few seconds — generate enormous span volume that nobody ever opens in anger. Filter them out. Internal background job spans that are always successful and always within latency targets can be dropped or sampled down. The filter processor can match on span name, resource attributes, metric name, log body pattern, and more. Removing noise here makes every subsequent processor cheaper and every downstream query faster.

**Attributes processor.** A Swiss Army knife for rewriting attribute values and keys. You can add attributes that are not in the original span — for example, stamping a `deployment.region` attribute on everything that passes through a Collector running in us-east-1, so that if your application code forgot to set it, the pipeline picks up the slack. You can delete attributes. You can hash or mask attribute values — a critical mechanism for PII redaction. If a span attribute carries a full customer email address because an engineer added it for debugging, the attributes processor can replace it with a SHA-256 hash or simply delete it before the data ever leaves your controlled network and reaches a vendor's ingestion layer. The attributes processor is not a security boundary on its own — defense in depth still applies — but it is the appropriate place for systematic attribute-level redaction.

**Resource processor.** Similar to the attributes processor but targets the Resource — the set of attributes describing the entity that produced the telemetry, such as `service.name`, `environment`, `version`, `host.name`. If your applications are not setting `environment` correctly, the resource processor can inject it at the Collector level for everything running in production.

**Memory limiter processor.** The Collector can be overwhelmed during traffic spikes. The memory limiter monitors the Collector's own heap and begins dropping telemetry if it exceeds a configured threshold, preferring to drop rather than OOM-crash and lose the pipeline entirely. Put this processor first in every pipeline, before all others, so it can shed load before any other processor has done expensive work on data that will be dropped anyway.

**Transform processor.** A more powerful, expression-language-driven transformation layer for reshaping telemetry that the attributes processor cannot handle. Useful for more complex remapping tasks during a migration when two services use different attribute conventions for the same concept.

The ordering principle for processors: memory limiter first, then filtering and sampling (so downstream processors touch only data you are keeping), then transformation and enrichment, then batching last (so the batch accumulates already-processed, already-redacted data). Batching before filtering means you batch data you are about to throw away. Redacting after batching means your batch buffers contain PII while waiting to flush.

### Exporters: the outbound courier desks

An exporter takes the processed telemetry stream and sends it to a specific destination. The **OTLP exporter** is the universal option: it speaks OTel's native protocol to any backend that has an OTLP ingestion endpoint, which now includes every major observability platform. Vendor-specific exporters exist for backends that do not yet accept OTLP natively, or that have supplemental APIs you want to use for richer integration.

The critical design insight is that exporters are **the seam**. Everything upstream of an exporter — your application code, your SDK configuration, your Collector receivers, your processors — is entirely backend-agnostic. The only thing that knows about your specific backend is the exporter block in the Collector config. When you migrate from one backend to another, you change one section of one YAML file. Your application code changes nothing. Your instrumentation changes nothing. Your processor pipeline changes nothing. You swap the exporter, update the credentials, and the pipeline continues flowing to the new destination.

This also enables **fan-out**: configuring multiple exporters in a pipeline so that telemetry goes to more than one destination simultaneously. The Collector handles the fan-out transparently, sending the same data to each exporter independently. Fan-out is the foundation of migration strategies: you export to both old and new backend simultaneously during a transition period, validate that the new backend receives and queries correctly, then remove the old exporter. No downtime, no data gap, no re-instrumentation.

Fan-out also supports heterogeneous routing: sending traces to one backend, logs to another, metrics to a third, because each signal's pipeline can have different exporters. Your traces might go to a purpose-built distributed tracing tool. Your metrics might go to a time-series database or a hosted metrics platform. Your logs might go to a log aggregation service. The Collector makes this multi-destination architecture operationally trivial — the application just sends OTLP and has no opinion on where each signal lands.

One detail: the **debug exporter** (formerly called the logging exporter) writes telemetry to the Collector's own stdout in a human-readable format. Its value is purely diagnostic — when you are building a new pipeline and want to see what data looks like as it flows through, or when something is disappearing somewhere in the processor chain and you need to verify what the exporter is actually receiving. Never leave the debug exporter wired into a production pipeline as the only exporter, but never underestimate its value during development.

### The pipeline as a first-class architecture concern

Putting it together: the pipeline is the unit you design, not the individual components. A pipeline declaration says: "for traces, receive from the OTLP receiver; pass through memory limiter, then filter, then attributes, then batch; then export to the OTLP exporter pointed at Grafana Tempo." That is one pipeline. You can run three — one for traces, one for metrics, one for logs — each with slightly different processor chains appropriate to the signal type.

The moment this pipeline exists, your application's only architectural commitment is: send OTLP to the Collector address. That address can be a Unix socket on localhost (fastest possible), a localhost port, or a remote address — but from the application's point of view it is a fire-and-forget call to a local endpoint. The application does not know whether the Collector is fanning out to three backends, doing tail sampling, redacting PII, or enriching with resource attributes. It does not need to know.

### Deployment topologies: agent vs. gateway

The Collector is flexible enough to run in two very different roles, and most production deployments run it in both.

**Agent pattern.** A Collector instance runs close to each application — either as a sidecar container in the same Pod (Kubernetes), as a DaemonSet instance on every node, or as a process on the same host as the application. The agent is the first stop for all telemetry from the applications it neighbors. Its job is focused and lightweight: receive OTLP from the local app, do cheap stateless transforms (basic filtering, resource enrichment, batching), and forward upstream. Because the agent is co-located, the hop from app to Collector is nearly free — local TCP or a Unix socket, measured in microseconds. This means the application's SDK can use a short export timeout and retry budget without affecting request latency. The agent also has access to local context: the host's name, the pod metadata in a Kubernetes downward API, the instance's cloud provider region from IMDS. The resource processor can inject all of this without any application code change.

The agent's limitation is that it is stateless and isolated. It sees only the spans from its local application. It cannot perform operations that require seeing all the spans of a trace in one place — notably, tail sampling. An agent cannot decide "keep this trace because it was slow" unless all spans of that trace passed through it, which is not guaranteed when a request crosses services running on different hosts.

**Gateway pattern.** A central Collector tier, typically a small cluster of Collector instances behind a load balancer, that receives from all agents and does work that requires a wider view or organizational scope. The gateway is where you implement tail sampling, because you can configure it so that all spans belonging to one trace_id are routed to the same Collector instance (via a load-balancing exporter on the agents that shards by trace ID). The gateway is also where you enforce org-wide policy: a single place to apply PII redaction rules so that even if an agent misses something, the gateway catches it. The gateway is where you implement complex routing — sending traces above a certain service to one backend, everything else to another. It is also where you aggregate before expensive export: a large fleet's worth of Prometheus metrics can be consolidated and downsampled at the gateway before export to a hosted platform, reducing ingestion cost.

The gateway's operational cost is real. It is a stateful, centralized component. If it goes down, telemetry backs up in the agents' queues (or is dropped). It must be scaled and monitored. Its memory footprint can be substantial if it is buffering full traces for tail sampling. You do not introduce a gateway because it is architecturally elegant; you introduce it because there is a specific problem — tail sampling, centralized policy, volume consolidation — that the agent-only pattern cannot solve.

**The combined topology.** In a typical production system the two patterns compose: every service ships OTLP to its local agent; the agent does cheap stateless work and forwards via OTLP to a gateway cluster; the gateway does the expensive stateful work and fans out to backends. This is the recommended topology for any system where tail sampling or org-wide policy enforcement matters. The agent keeps the application fast and decoupled. The gateway keeps the backends clean and controlled.

```mermaid
flowchart TD
    App["Application SDK"] -->|"OTLP, localhost"| Agent["Agent Collector<br/>(sidecar / per-host)"]
    Agent -->|"memory_limiter, filter,<br/>resource, batch"| Agent
    Agent -->|"OTLP, trace-ID sharded"| Gateway["Gateway Collector cluster"]
    Gateway -->|"memory_limiter, tail_sampling,<br/>attributes redaction, batch"| Gateway
    Gateway --> Tempo["Traces backend"]
    Gateway --> Mimir["Metrics backend"]
    Gateway --> Loki["Logs backend"]
```
*Stateless work stays cheap at the agent; stateful work — tail sampling, redaction — is centralized at the gateway where the full trace is visible.*

### Placing each responsibility

This is the practical question every pipeline designer faces: what goes in the agent, what goes in the gateway?

**Agent:** memory limiter (always), batch processor (always, basic settings), resource enrichment from local metadata, basic noise filtering (health check endpoints, known-benign spans), metric downsampling if your hosts generate high cardinality locally. Keep agents lean. They run on every host; their CPU and memory cost multiplies across the fleet.

**Gateway:** tail sampling (stateful, needs full trace visibility), strict PII redaction policy (centralized, auditable), complex attribute transformation, cross-service routing logic, final batching before export to expensive backends, fan-out to multiple backends. The gateway runs fewer instances but can afford more memory and CPU per instance.

One common mistake is trying to do tail sampling at the agent. An agent sees one service's spans. A request that crosses five services generates spans on five different agents. If the request was slow, the span that holds the root latency might live on agent A while the span with the error lives on agent C. Agent A does not know about agent C's span when it makes its sampling decision. The tail sampling processor at the agent tier will make the wrong decision and drop traces it should keep. Tail sampling belongs at the gateway tier where, with consistent trace-ID-based sharding, every span of a trace arrives at the same Collector instance. This is the setup that rung 8 will examine in depth.

---

## The workflow (copy this)

Use this workflow to produce the lesson's artifact: a Collector design sketch for a real or hypothetical system.

**Step 1: Inventory your telemetry sources.**
List every service and agent that produces telemetry. For each, note: what language/framework, which OTel SDK or existing instrumentation format (Prometheus, Jaeger, Zipkin, Fluent Bit, etc.), and whether it already speaks OTLP. This determines your receiver set.

**Step 2: Identify your downstream backends.**
List where telemetry needs to land: which tracing tool, which metrics platform, which log aggregation service. Note whether each accepts OTLP natively or requires a vendor-specific exporter. This determines your exporter set.

**Step 3: Identify pipeline requirements.**
Ask: Do you need tail sampling? (If yes, you need a gateway.) Do you have PII in attributes that must be scrubbed before leaving your network? (Redaction point in the pipeline.) Do you have high-volume noise spans that inflate cost? (Filter processor.) Do you need to fan out one signal to multiple backends? (Multiple exporters or a gateway routing layer.) Do you have format heterogeneity in your sources? (Receivers beyond OTLP.)

**Step 4: Decide topology.**
Based on step 3: agent-only (simplest, no tail sampling), agent + gateway, or gateway-only (rare, appropriate for very small fleets). Justify the decision against the requirements in step 3. If you have tail sampling needs, you must have a gateway.

**Step 5: Design the agent pipeline.**
Declare: which receivers (OTLP at minimum; add format-specific receivers for legacy sources), which processors in order (memory limiter → filter → resource enrichment → batch), which exporter (OTLP to gateway, or OTLP to backend directly if gateway-only). Note the batching configuration: what timeout, what max size.

**Step 6: Design the gateway pipeline (if present).**
Declare: receiver (OTLP from agents), processors in order (memory limiter → tail sampling or filter → attribute transform / PII redaction → batch), exporters (one per backend, or multiple for fan-out). Note where PII redaction lives and what it redacts.

**Step 7: Identify the backend migration change.**
Name exactly what changes in the gateway (or agent, if gateway-less) config to migrate to a new backend: which exporter block is replaced or added, what credential reference changes, whether any processor needs adjustment for the new backend's data model expectations.

**Step 8: Draw the sketch.**
Produce a box-and-arrow diagram (or indented text diagram) showing: App → Agent (receiver → processor chain → exporter) → Gateway (receiver → processor chain → exporters) → Backends. Annotate each arrow with the protocol in use (OTLP/gRPC, OTLP/HTTP, vendor protocol). Annotate each processor box with its responsibility.

---

## Produce the artifact

Below is a Collector design sketch template. Fill in the bracketed fields for your system. The diagram uses plain ASCII so it can live in a README or a design doc without tooling.

```
COLLECTOR DESIGN SKETCH
=======================

SYSTEM: [name of your service or platform]

--- SOURCES ---
Service A  (Go, OTel SDK, speaks OTLP)
Service B  (Java, OTel SDK, speaks OTLP)
Legacy C   (Python, Prometheus metrics endpoint)
Legacy D   (Node, Jaeger client)

--- AGENT PIPELINE (DaemonSet / sidecar, one per host) ---

  Receivers:
    - otlp (gRPC :4317)              <- Services A and B
    - prometheus (scrape :9090)      <- Legacy C
    - jaeger (thrift-compact :6831)  <- Legacy D

  Processors (in order):
    1. memory_limiter   [drop if heap > 80%]
    2. filter           [drop span.name == "GET /health"]
    3. resource         [inject host.name, k8s.pod.name from env]
    4. batch            [timeout: 5s, max_size: 512]

  Exporter:
    - otlp/gateway      [to gateway cluster :4317, trace-ID-sharded]

  Notes: no PII redaction here (gateway is authoritative);
         no tail sampling here (cannot see full trace);
         lightweight — adds < 50ms latency to export path.

--- GATEWAY PIPELINE (3-instance cluster behind LB) ---

  Receivers:
    - otlp (gRPC :4317)              <- all agents

  Processors (in order):
    1. memory_limiter   [drop if heap > 75%]
    2. tail_sampling    [keep: error traces 100%, p99 > 1s 100%,
                         all others: 10%]
    3. attributes       [hash: user.email -> SHA-256;
                         delete: db.statement if matches PII pattern]
    4. batch            [timeout: 10s, max_size: 1024]

  Exporters (fan-out — all run in parallel):
    - otlp/tempo        [traces -> Grafana Tempo :4317]
    - otlp/mimir        [metrics -> Grafana Mimir :4317]
    - otlp/loki         [logs -> Grafana Loki :3100]

  Notes: PII redaction is authoritative here — single chokepoint
         before data leaves private network;
         tail sampling requires trace-ID-consistent routing from
         agents (load balancing exporter on agent side).

--- BACKEND MIGRATION CHANGE ---
  To migrate traces from Grafana Tempo to [new backend]:
    1. Add exporter block:
         otlp/newbackend:
           endpoint: "new-backend.example.com:4317"
           headers:
             authorization: "${NEW_BACKEND_API_KEY}"
    2. Add otlp/newbackend to the gateway traces pipeline exporters list
       alongside otlp/tempo (dual-write for validation period).
    3. Validate data in new backend. Remove otlp/tempo from exporters list.
    Application code: zero changes.
    Agent config: zero changes.
    SDK config: zero changes.

--- SIGNAL → EXPORTER ROUTING ---
  Traces:   otlp/tempo
  Metrics:  otlp/mimir
  Logs:     otlp/loki
```

This is the artifact. The sketch does not need to be pixel-perfect. It needs to be specific enough that a new engineer can look at it and answer: where does my span go when it leaves my app? Where does PII get scrubbed? What changes if we switch tracing backends? If those three questions have clear answers from the diagram, the sketch is doing its job.

---

## Pitfalls

**Pitfall 1: Apps exporting directly to a vendor backend.**
The tell: your application config contains a vendor hostname, a vendor API key, and a reference to a vendor-specific exporter library. The Collector exists in your infra but services bypass it.
Fix: standardize on OTLP to the local Collector as the only export target for application SDKs. Move vendor credentials into the Collector config. Remove vendor SDK dependencies from application code. The application's only telemetry dependency becomes the OTel SDK and the OTLP exporter pointed at localhost. Enforce this in your SDK configuration templates and in code review checklists.

**Pitfall 2: No batching, or batching with defaults that don't fit your volume.**
The tell: your Collector's exporter is making one network call per span; backend ingestion metrics show extremely high request rates with very small payloads; application latency is elevated because the SDK is waiting for export acknowledgment on every span.
Fix: ensure the batch processor is present in every pipeline, positioned just before the exporter. Tune `send_batch_size` and `timeout` to match your volume and latency tolerance. Higher volume → larger batches. Latency-sensitive pipelines → shorter timeouts. Monitor the Collector's own metrics (it exports self-observability data) to see batch size distributions and export latency.

**Pitfall 3: PII redaction placed after data has already left your network — or not present at all.**
The tell: attribute values containing email addresses, customer names, or other sensitive strings appear in your vendor's trace explorer or log UI. Or: redaction is implemented in application code inconsistently, with some services doing it and others not.
Fix: treat the gateway Collector as the authoritative PII redaction point. Use the attributes processor to hash or delete sensitive fields by name or pattern. This is a single choke point you can audit: one config file, one place to update when the data model changes. Do not rely solely on application-level redaction — it will drift as engineers add debugging attributes.

**Pitfall 4: A single gateway Collector as an unscaled bottleneck and single point of failure.**
The tell: the gateway handles all telemetry for a large fleet from a single instance or single-replica deployment; when it restarts, telemetry gaps appear in every backend; when a traffic spike hits, the gateway falls over and takes all observability with it.
Fix: run the gateway as a small cluster (even three instances provides meaningful resilience). Put a load balancer in front of it. For tail sampling specifically, use a load-balancing exporter on the agents that shards by trace ID — this ensures all spans of one trace reach the same gateway instance without requiring a single instance to handle everything. Size the gateway's memory for the tail sampling buffer plus headroom.

**Pitfall 5: Attempting tail sampling at the agent tier.**
The tell: the tail sampling processor is configured on the agents, not the gateway. Sampled traces are missing spans from some services. The tail sampler keeps traces it should drop (because it never saw the error span from a different service) and drops traces it should keep.
Fix: move tail sampling to the gateway where the full trace can be assembled. At the agent tier, use only head sampling or a simple filter processor. Tail sampling is inherently a stateful, cross-service operation — it requires seeing every span of a trace before deciding, which is only possible at a central tier with trace-ID-consistent routing. This is the topic rung 8 explores in depth.

**Pitfall 6: Backend credentials in application config instead of the Collector.**
The tell: API keys and backend endpoints for the observability vendor appear in environment variables on every application pod or in the application's SDK configuration. Rotating a credential requires updating dozens of services.
Fix: the application's only credential is the address of its local Collector — typically localhost or an in-cluster service address with no authentication. The Collector holds the backend credentials in its own config or, better, reads them from a secrets manager at startup. Rotating a backend API key becomes a Collector config change and a Collector restart, not a deployment across every service in the fleet.

---

## Terms used

- **OpenTelemetry Collector** — a standalone, vendor-neutral pipeline process that receives, processes, and exports telemetry, decoupling apps from backends.
- **OTLP** — the OpenTelemetry Protocol, the native wire protocol for transmitting OTel telemetry between SDKs, Collectors, and backends.
- **Receiver** — the Collector stage that accepts incoming telemetry, natively over OTLP plus other formats.
- **Processor** — the Collector stage that transforms the stream: batching, filtering, redacting, enriching, sampling.
- **Exporter** — the Collector (or SDK) stage that sends telemetry to one or more backends; the seam where backends are swapped or fanned out.
- **Agent (deployment pattern)** — a Collector running close to an application (sidecar or per-host daemon) for fast offload and local context.
- **Gateway (deployment pattern)** — a central Collector tier that receives from agents and does heavy stateful work like tail sampling and org-wide policy.
- **Resource** — the set of attributes describing the entity that produced telemetry (service.name, environment, version, host), tagged onto every signal.
- **Sampling** — keeping only a subset of traces to control telemetry volume and cost.
- **Head sampling** — deciding to keep or drop a trace at its start, before the outcome is known; cheap and stateless but blind to errors and outliers.
- **Tail sampling** — buffering a full trace and deciding after completion (keep errors and slow traces, sample boring successes); requires a stateful gateway.
- **Vendor-neutrality** — OTel's property of letting you instrument once against the standard and route telemetry to any backend, enabling migration without re-instrumenting.
- **Cardinality** — the number of unique combinations of a metric's attribute values; each combination is a separate stored time series.
- **Span** — the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.
- **trace_id** — the identifier shared by every span in one trace, the key that links them into a tree and joins correlated logs.
- **Telemetry** — the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.
- **Signal** — OTel's term for a category of telemetry (logs, metrics, traces) treated as first-class under a shared data model.
- **Semantic conventions** — OTel's standardized dictionary of attribute names and span-naming rules so telemetry is consistent across languages, libraries, and vendors.
- **Context propagation** — serializing context across a network or async boundary so a downstream service continues the same trace instead of starting a new one.

---

## Going deeper

**Read:**
The OpenTelemetry Collector documentation (opentelemetry.io/docs/collector) covers the full processor and receiver catalog, configuration reference, and scaling guidance. The contrib repository README lists every available component with its maturity level. The load balancing exporter documentation explains trace-ID-consistent routing in depth.

**Practice:**
Run a Collector locally using Docker. Wire a simple instrumented application to it via OTLP. Configure the debug exporter so you can see spans arriving. Then add a batch processor and a filter processor. Then add a second exporter and observe fan-out. This hands-on loop — receive, transform, fan out — builds the config fluency that no amount of reading substitutes for. The full pipeline from app → local Collector → two different export targets can be running on a laptop in under an hour.

**Bridge to rung 8 — Sampling & Cardinality:**
The Collector pipeline you have designed is the physical infrastructure through which sampling and cardinality control are implemented. Head sampling lives in the SDK (or in a basic processor at the agent). Tail sampling lives in the gateway processor — and rung 8 examines exactly why tail sampling is the harder and more powerful of the two, what it costs in memory and routing complexity, and when it is worth paying for. Cardinality control is also a Collector concern: the filter processor and the transform processor are the tools you reach for when a metric's attribute set is exploding the series count. Rung 8 gives you the analytical framework — burn rate, series budget, the cost model of volume × cardinality × retention — that tells you which signals to sample and which attributes to drop before they hit your bill.
