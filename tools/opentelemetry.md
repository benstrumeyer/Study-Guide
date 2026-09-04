# OpenTelemetry

> Vendor-neutral instrumentation — one set of SDKs and one wire protocol (OTLP) that emits traces, metrics, and logs to whatever backend you point them at. **Concept guide:** [opentelemetry](../opentelemetry/_index.md) in the study-guides workspace.

**Where this sits in the stack.** OTel is the *instrumentation* layer and nothing else. [Grafana Cloud](./grafana-cloud.md) is the *backend* that stores, queries, and alerts on what OTel emits. [Better Stack](./better-stack.md) is the *external prober* that watches from outside the process entirely. The three compose into one story — emit, store, probe — and treating any pair of them as competitors is the beginner error.

## Instrumentation Comparison

| | **OpenTelemetry (ours)** | **Datadog agent** | **New Relic agent** | **Prometheus client libs** | **statsd** |
|---|---|---|---|---|---|
| **Backend lock-in** (the axis) | **None.** Change the OTLP endpoint, redeploy, code untouched | **Total.** Their tracer *is* the API your code calls; leaving means re-instrumenting every service | **Total.** Same shape | None, but the data model is Prometheus-shaped | None, but the data model is statsd-shaped |
| Signals covered | traces + metrics + logs (profiles maturing) | all, vendor-shaped | all, vendor-shaped | metrics only | metrics only (counters, gauges, timers) |
| Wire format | OTLP — open spec, gRPC and HTTP/protobuf | proprietary | proprietary | Prometheus exposition / remote-write | statsd line protocol |
| Transport model | push (SDK → Collector → backend) | push via agent | push via agent | **pull** — the backend scrapes `/metrics` | push, fire-and-forget UDP |
| Cross-signal correlation | built in — `trace_id`/`span_id` stamped onto logs, exemplars onto metrics | built in, inside that vendor | built in, inside that vendor | none natively | none |
| Spec owner | CNCF, multi-vendor governance | Datadog | New Relic | CNCF (Prometheus) | de facto, Etsy-origin |
| Cost of adding a *second* backend | fan-out in the Collector, zero code change | run a second agent, dual-instrument | same | remote-write to two targets | duplicate the daemon |
| What you rewrite when you switch vendors | dashboards and alert rules | dashboards, alert rules, **and all instrumentation** | dashboards, alert rules, **and all instrumentation** | dashboards | dashboards |

The last row is the whole argument. Both paths cost you dashboards. Only the vendor-agent path also costs you a pass over every service in the fleet, which is why that migration never gets scheduled and the lock-in holds.

## Traces vs Metrics vs Logs vs Profiles

| | Definition | Example |
|---|---|---|
| **Trace** | A causally-linked tree of spans following one request across services; the unit of *"where did the time go."* | A checkout request fanning through gateway → auth → inventory → payment, 840 ms total, 610 ms of it in one inventory call |
| **Span** | One timed operation inside a trace, carrying attributes and a parent pointer. | `SELECT ... FROM inventory` — 610 ms, `db.system=postgres`, `user.tier=free` |
| **Metric** | A numeric aggregate over time, cheap to store and query, with no per-request detail. | `parity_diff_total` — a monotonic counter, one point per scrape |
| **Log** | A timestamped record of a discrete event, structured or not; the unit of *"what exactly happened."* | `WARN parity mismatch field=discount old=0.15 new=0.14 trace_id=4bf9…` |
| **Profile** | Sampled stack traces attributing resource use to code paths; the unit of *"which function is burning the CPU."* | 38% of CPU inside `serializeCart`, visible as a flame graph |

The point of putting these in one table is that they are **four views of one dataset**, not four tools — provided trace context is propagated. A log line carrying `trace_id` is joinable to the span that emitted it and to the exemplar on the metric that aggregated it. Drop context propagation and you are back to four tools that disagree.

## Gotchas & Mental Model Traps

1. **"We're on OpenTelemetry, so we're not locked in."** — Portability is real for the *wire*, not for everything built on top. Dashboards, alert rules, and query languages (PromQL vs. a proprietary DSL) are backend-shaped and do not travel. OTel converts a migration from a re-instrumentation project into a re-dashboarding project. That is an enormous win, not a free lunch.
2. **"A flat metric is a wish until something collects it."** — Emitting a counter is not observing it. A `parity_diff_total` that reads zero during a shadow-mode run on unit-test infrastructure is evidence about your test harness, not about production. Instrumentation without an exporter, a live endpoint, and a real traffic window proves nothing at all. See the parity-gate pattern in [grafana-cloud.md](./grafana-cloud.md) for how this is done properly.
3. **Cardinality is cheap on traces and ruinous on metrics.** — A `user.id` attribute on a *span* is free and frequently the thing that cracks an incident. The same attribute on a *metric* multiplies active series and eats a series budget alive (Grafana Cloud's free tier stops at 10k active series). New OTel users routinely get this exactly backwards.
4. **"Auto-instrumentation covers us."** — Auto-instrumentation covers *framework boundaries*: HTTP in, DB out, queue publish. It knows nothing about your domain. The spans that actually resolve incidents are the manual ones you wrapped around a business decision, and they are the ones nobody adds until after the first bad night.
5. **"The Collector is optional."** — Technically true; the SDK can ship straight to a backend. But the Collector is where fan-out to a second backend, tail-based sampling, PII redaction, and credential centralization live. Skip it and every service holds the backend credential, and every routing change becomes a fleet redeploy.
6. **Semantic conventions matter more than the SDK version.** — `http.request.method` vs. the older `http.method` decides whether your backend's prebuilt dashboards light up or sit empty. Pin a semconv version deliberately; a silent semconv drift looks exactly like an outage in your dashboards.
7. **Histograms have a delta/cumulative temporality choice, and backends disagree.** — This is the single most common "OTLP worked, but the numbers are wrong" bug. Set temporality explicitly to match your backend rather than inheriting a default.

## Common Misconceptions

1. **"OpenTelemetry is a backend."** — It stores nothing and queries nothing. It is SDKs, an agent-side Collector, and a protocol. Pointed at nothing, it produces nothing you can look at. It *requires* a backend such as Grafana Cloud.
2. **"OTel is a competitor to Grafana."** — They are adjacent layers of the same pipeline. Grafana Cloud's ingest path *is* OTLP. Asking "OTel or Grafana?" is like asking "engine or fuel?"
3. **"OTel replaces Prometheus."** — What OTel replaces is the vendor's proprietary *SDK*, not the time-series database. Prometheus stays a perfectly good pull-based metrics backend; the OTel Collector can scrape Prometheus endpoints and can write to Prometheus-compatible storage.
4. **"Switching off a vendor agent is a config change."** — It is not. Their tracer, not OTLP, is what your application code calls, so leaving means opening every service. That asymmetry *is* the lock-in, and it is the entire reason to start on OTel before you have an opinion about backends.
5. **"OTLP means every backend behaves identically."** — Backends differ at the edges: which resource attributes become indexed labels, how histograms are handled, what gets silently dropped. Portability is a floor, not a promise of identical behavior.
6. **"Instrumentation is a day-two concern."** — Instrumentation added after an incident answers the *last* incident. The counter that gates a risky migration has to exist before the migration ships.

## Further Reading

1. **[OpenTelemetry Documentation](https://opentelemetry.io/docs/)** — official concepts, per-language SDKs, and the Collector.
2. **[OTLP Specification](https://opentelemetry.io/docs/specs/otlp/)** — the wire protocol that makes a backend swap a config change instead of a project.
3. **[Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)** — the attribute names that decide whether prebuilt dashboards work out of the box.
4. **[OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)** — receivers, processors, exporters; where fan-out, sampling, and redaction belong.
5. **[Send OTLP data to Grafana Cloud](https://grafana.com/docs/grafana-cloud/send-data/otlp/send-data-otlp/)** — verified: native OTLP ingest at `https://otlp-gateway-<REGION>.grafana.net/otlp` via `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL`, and `OTEL_EXPORTER_OTLP_HEADERS`.
6. **[Grafana: configure an OTel SDK with Basic auth](https://grafana.com/docs/grafana-cloud/machine-learning/agent-observability/configure/sdk/)** — verified source for the exact header shape: `OTEL_EXPORTER_OTLP_HEADERS="Authorization=Basic <base64(instance_id:cloud_api_token)>"`.
7. **[OpenTelemetry in Datadog](https://docs.datadoghq.com/opentelemetry/)** — the vendor's own OTLP ingest path; worth reading to judge how real an exit from a vendor agent actually is.
