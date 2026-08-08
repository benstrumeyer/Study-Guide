# Sampling, Cardinality, Cost, and Observability Architecture
> **Design before you deploy**: an architect's guide to keeping observability affordable, answerable, and defensible at scale.

**Tier:** Master  ·  **Lesson handle:** Write an observability architecture decision record (ADR) for a multi-service system — what you instrument, your sampling strategy, which high-cardinality attributes you keep vs. drop, retention tiers, and an ingest-cost estimate, with explicit "verify against current pricing docs" callouts throughout.

---

## Intuition

Imagine you are building a city water system. You could pipe every drop of rain that falls on the catchment area straight into the reservoir — but the reservoir would overflow, the pipes would burst under pressure, and the bill for pumping would bankrupt the municipality. Instead, engineers build an intake with grilles (coarse filtering), a settling tank (drop noisy sediment early), a treatment plant (transform and enrich what remains), and tiered storage: a high-access fast tank for today's demand, a slower cheaper tank for the weekly reserve, and an archive aquifer for long-term records.

New Relic observability at scale works the same way. Your telemetry pipeline is the water system. Raw spans, logs, metrics, and events are the rainfall. You cannot afford to keep all of it at full fidelity forever, and you do not need to — you need the right drops, at the right granularity, for the right duration.

The four levers are:

1. **Sampling** — which traces you keep at all, and when you decide (at the head, before you know the outcome, or at the tail, after you can see the full picture).
2. **Cardinality control** — how many unique time-series your metrics create, and the cost that creates in both query performance and billing.
3. **Drop and transform rules** — surgical pipeline filters that remove or reshape data before it lands in NRDB and bills you.
4. **Retention tiers** — how long each data type lives, and what you pay to extend it.

A senior architect's job is to combine these four levers into a coherent **observability strategy**: cheap enough to sustain, rich enough to answer every question you care about, and documented well enough that the next engineer does not accidentally undo it.

---

## What's actually happening

### The consumption model

New Relic's pricing has two axes: **data ingested** (measured in GB per month) and **users** (full platform vs. basic). Every account gets a free monthly ingest allowance; beyond that you pay per GB. Data Plus is a higher tier that offers extended retention, higher query limits, HIPAA/FedRAMP eligibility, and streaming export — at a higher per-GB rate.

> **Verify against current docs**: pricing figures shift. Before committing to a budget, check [newrelic.com/pricing](https://newrelic.com/pricing) and the [New Relic pricing billing docs](https://docs.newrelic.com/docs/accounts/accounts-billing/new-relic-one-pricing-billing/new-relic-one-pricing-billing/) for current per-GB rates, free tier amounts, and Data Plus add-on cost. As of mid-2026 third-party sources report roughly $0.40/GB (original data) and $0.60/GB (Data Plus) above the free allowance — treat these as illustrative, not contractual.

Retention defaults differ by data type and plan. Logs have shorter default retention on original data than on Data Plus; metrics and events have their own defaults. Data Plus historically offered roughly 90 days of extended retention for most types beyond the defaults, plus up to 120 days for logs — but **verify current retention schedules** in the docs before designing around specific numbers.

### Head-based vs. tail-based sampling

**Head-based sampling** is a coin flip at the moment the first span is created. The agent decides — before it knows whether the request will succeed, time out, or error — to keep or discard this trace. The decision propagates via the `traceparent` header: if the root service says "keep," every downstream service also keeps its spans for that trace. New Relic APM agents use adaptive head-based sampling by default, targeting a configurable number of traces per minute per service (the Java agent defaults to 120 traces/minute; other agents have their own defaults — check agent-specific docs). At low traffic this captures nearly everything. At high traffic you keep a statistically representative sample of the shape of your traffic, but individual rare events — a single slow outlier in a sea of fast requests — may be discarded.

This is the fundamental problem with head-based sampling: **it is blind to outcome**. A 30-second database timeout that affects 0.001% of traffic has the same probability of being sampled as a fast, healthy request. At high throughput, slow outliers are almost certainly discarded.

**Tail-based sampling** flips the timing. You buffer span data until the trace is complete (or a timeout elapses), then make the keep/discard decision with full knowledge of the outcome. Want to keep every trace with an error, every trace over 2 seconds, and a 1% random sample of everything else? That is a tail-based policy. The catch: you need somewhere to buffer incomplete traces while you wait. That buffer is stateful infrastructure — either inside your own collector (the OpenTelemetry Collector's `tailsampling` processor) or in New Relic's managed cloud.

**Infinite Tracing** is New Relic's managed tail-based sampling service. You configure your agents or OTLP pipelines to send 100% of span data to a **trace observer** — an AWS-hosted endpoint that buffers spans per trace and applies your sampling policies after the trace closes. You define rules: keep all traces with errors, keep all traces above a latency threshold, keep a random percentage of the remainder. The trace observer then forwards only retained traces to NRDB. You pay for what lands in NRDB, not for what the observer evaluated and discarded.

The cost math matters: Infinite Tracing shifts your spend from "pay for everything you send" to "pay only for what you decide to keep." For a service generating millions of spans per minute, the ingest reduction can far exceed the overhead of routing through the trace observer. For a small service where head-based sampling already captures all meaningful traces, Infinite Tracing may add operational complexity without meaningful saving.

### Cardinality and its effects

A **metric time series** is the combination of a metric name and a unique set of attribute key-value pairs. Every new combination of values creates a new series. If you tag a metric `http.server.duration` with `service.name`, `http.method`, `http.status_code`, and `http.route`, the cardinality is the product of unique values across all those dimensions. Add a `user.id` attribute — potentially millions of unique values — and the cardinality explodes past any practical limit.

New Relic enforces per-account and per-metric cardinality budgets. When you exceed the per-metric budget, New Relic stops creating rollup aggregates for that metric for the rest of the UTC day, though raw data continues to arrive and can still be queried via high-cardinality NRQL queries. When you exceed the account-wide budget, aggregate rollups stop across the board. Rollups are what power fast, cheap NRQL queries; losing them turns every chart into a slow, expensive raw scan.

> **Verify against current docs**: cardinality limits vary by edition and can be increased with add-ons. The [cardinality management docs](https://docs.newrelic.com/docs/data-apis/ingest-apis/metric-api/cardinality-management/) show current default and maximum budgets per account and per metric. Do not design attribute schemas without reading them.

The management tools are:

- **Metric aggregate pruning rules**: tell New Relic to exclude specific attributes from rollup aggregation while keeping them on raw metric data. Ideal for attributes like `container.id` or `request.id` — you want them on raw spans for debugging, but you do not want them cardinality-exploding your rollups.
- **Drop attributes at ingest**: remove the attribute from all stored records entirely, reducing both cardinality and raw ingest volume.
- **Pipeline Control rules**: filter or transform telemetry before it reaches NRDB (see below).

### Drop rules and Pipeline Control

Until mid-2025, New Relic's primary ingest-side filter was the **NRQL drop rule**, configured via NerdGraph. Drop rules applied a NRQL WHERE clause to incoming data and discarded matching records (or attributes within records) before storage. They are simple, powerful, and widely used — but as of mid-2026 they are end-of-life for new customers, replaced by **Pipeline Control cloud rules**.

**New Relic Control** (introduced April 2025) is a broader control plane that includes:

- **Pipeline Control Gateway**: an agent you deploy in your own infrastructure (typically Kubernetes), based on OpenTelemetry Collector internals. It intercepts telemetry before it leaves your network, applies filter/sample/transform rules, and forwards only retained data to New Relic. This reduces both ingest cost and network egress.
- **Pipeline Control Cloud**: the managed equivalent — New Relic applies your rules server-side, after data arrives at their ingestion edge but before it hits NRDB.

Gateway rules are organized into three categories: **sample rate** (probabilistic keep/discard), **filter** (condition-based drop of entire records or attributes), and **transform** (rename, redact, add, or remove fields). You define them via a UI or YAML; no custom code required.

A filter rule dropping load-balancer health-check logs before they leave your network looks roughly like:

```yaml
rules:
  - name: drop-health-check-logs
    type: filter
    signal: logs
    condition: "attributes['http.route'] = '/health' AND attributes['http.status_code'] = 200"
    action: drop
```

*The rule never touches New Relic's ingest bill — the bytes are discarded before they leave the gateway.*

The architectural implication: for any organization with meaningful ingest, Pipeline Control Gateway is worth evaluating. Agent-side filtering is the cheapest place to cut volume — data that never leaves your network costs nothing.

### The data governance mindset

Every attribute you collect is a decision with a price. The governance questions are:

1. **Who actually queries this attribute?** If nobody writes a NRQL WHERE or FACET on it within 90 days, it is almost certainly noise. Audit your saved queries and dashboards.
2. **Is this attribute high-cardinality, and does the cardinality help?** `http.route` (dozens of unique values) is useful for faceting. `user.id` (millions of unique values) is useful for single-trace debugging but toxic for rollups.
3. **What is the blast radius if we lose this data?** Some attributes are regulatory requirements (audit logs for PCI/HIPAA). Some are nice-to-have. Build a tiered list.
4. **What is the minimum retention this data needs?** Most operational debugging is done within 24–48 hours. SLO trending needs weeks. Compliance audit trails may need years. Match retention to purpose.

---

## The workflow (copy this)

This is the end-to-end process for designing observability architecture for a multi-service system.

**Step 1: Map your services and data volumes**

1. List every service that will emit telemetry. For each, estimate:
   - Requests/minute at peak
   - Average spans per request (including downstream calls)
   - Average log lines per request
   - Custom metrics emitted
2. Do rough math: `spans/minute × bytes/span × 60 × 24 × 30` gives you raw monthly span volume before any sampling. Do the same for logs and metrics.
3. Identify your top 3 ingest contributors. This is where your optimization energy should go first.

**Step 2: Choose your sampling strategy per service**

For each service, answer: "Can head-based sampling preserve the traces I need to debug?"

- **Low-traffic services** (under ~1,000 req/min per instance): head-based sampling at a high rate (e.g., 100%) is typically fine. You will see nearly everything.
- **High-traffic services with rare, important errors**: head-based sampling will miss errors. Evaluate Infinite Tracing.
- **High-traffic services where errors are common and easy to reproduce**: head-based sampling plus error sampling rules (keep all error traces, sample the rest at 1%) may be sufficient without Infinite Tracing.
- **Services where latency outliers drive SLO burns**: Infinite Tracing with a latency threshold rule is the right call.

```mermaid
flowchart TD
    A["Per service: peak req/min?"] --> B{"Under ~1,000 req/min?"}
    B -- Yes --> C["Head-based sampling<br/>at a high rate (~100%)"]
    B -- No --> D{"Are errors rare<br/>relative to traffic?"}
    D -- Yes --> E["Evaluate Infinite Tracing<br/>(head-based will miss them)"]
    D -- No errors are common<br/>and easy to reproduce --> F["Head-based + error-boost rule<br/>keep all errors sample the rest"]
    E --> G{"Do latency outliers<br/>drive SLO burn?"}
    G -- Yes --> H["Infinite Tracing with<br/>a latency threshold rule"]
    G -- No --> F
```

*Traffic volume alone doesn't decide the strategy — it's volume combined with how much an undetected outlier would cost you.*

> **Verify against current docs**: Infinite Tracing availability and pricing details — check [Introduction to Infinite Tracing](https://docs.newrelic.com/docs/distributed-tracing/infinite-tracing/introduction-infinite-tracing/) for current region availability and configuration requirements.

**Step 3: Audit your attribute schemas**

1. For every custom metric, list all attributes. Mark each as:
   - `keep-rollup`: low cardinality, useful for faceting (e.g., `env`, `region`, `http.method`)
   - `keep-raw-only`: high cardinality, useful only for per-trace debugging (e.g., `container.id`, `request.id`)
   - `drop`: no known query use case
2. Configure metric aggregate pruning rules for `keep-raw-only` attributes.
3. Configure drop rules (Pipeline Control cloud rules or gateway rules) for `drop` attributes.

**Step 4: Define retention tiers**

Match each data type to a retention requirement:

| Data type | Minimum useful window | Compliance window (if applicable) |
|---|---|---|
| APM traces | 7–14 days (operational debugging) | Not usually regulated |
| Logs | 30 days (operational) | 90–365 days (audit logs, regulated industries) |
| Metrics (rollups) | 13 months (year-over-year trending) | Per regulatory requirement |
| Browser/RUM events | 7–30 days | Not usually regulated |
| Infrastructure events | 8 days default | Not usually regulated |

Configure extended retention for data types where your requirement exceeds the default. Remember that extended retention costs more — only extend what you actually query at that age.

**Step 5: Estimate ingest cost**

Build a spreadsheet with columns:
- Data type (spans, logs, metrics, events)
- Estimated monthly GB (from Step 1, after sampling and drop rules)
- Retention tier (original vs. Data Plus)
- Estimated monthly cost

> **Verify against current pricing docs**: use [newrelic.com/pricing](https://newrelic.com/pricing) for current per-GB rates and free tier allowance before finalizing this estimate. Pricing changes; a spreadsheet built on stale numbers is not a budget.

**Step 6: Write the ADR**

Document your decisions in an Architecture Decision Record (see the "Produce the artifact" section below). File it in your team's decision log. Revisit it quarterly.

**Step 7: Instrument, then validate ingest**

After deploying your configuration:
1. Query `NrConsumption` or the **Data Management Hub** in New Relic to see actual ingest by data type, sub-account, and integration.
2. Compare actual to estimate. Identify surprises.
3. Adjust drop rules and sampling rates based on real numbers, not projections.

---

## Produce the artifact

Below is an ADR template for a fictional three-service e-commerce system (API gateway, order service, inventory service). Fill in the bracketed sections with your real values.

---

```markdown
# ADR-042: Observability Architecture for [System Name]

**Status:** Accepted  
**Date:** [YYYY-MM-DD]  
**Authors:** [Names]  
**Reviewers:** [Names]

---

## Context

[System Name] consists of three backend services:
- `api-gateway` — public-facing, ~50,000 req/min at peak
- `order-service` — ~5,000 req/min at peak, downstream of gateway
- `inventory-service` — ~8,000 req/min at peak, called by order-service

We instrument with New Relic APM agents (Node.js, Java) and ship infrastructure metrics via the New Relic Infrastructure agent. Logs are forwarded via the New Relic Logs Forwarder on Kubernetes.

### Key observability questions this architecture must answer:
1. Which downstream call is responsible when p99 latency spikes on api-gateway?
2. When an order fails, what was the full execution path and what did the logs say?
3. Are we trending toward SLO breach on order-service's 99.9% availability SLO?
4. Which infrastructure hosts are CPU-saturated during peak traffic?

---

## Decision 1: Sampling strategy

### api-gateway (50,000 req/min)

**Decision:** Enable Infinite Tracing.

**Rationale:** At 50,000 req/min, head-based sampling at the default rate (~120 traces/min for the Java agent) would keep roughly 0.24% of traces. Latency outliers and rare errors would almost certainly be discarded. Infinite Tracing configured with:
- Keep 100% of traces with `error.class` present
- Keep 100% of traces where duration > 2,000 ms
- Keep 1% random sample of all other traces

Expected retained trace volume: ~2–4% of raw spans, depending on error rate and latency distribution.

> ⚠️ **Verify:** Confirm Infinite Tracing trace observer region availability and current pricing at [docs.newrelic.com/docs/distributed-tracing/infinite-tracing/introduction-infinite-tracing/](https://docs.newrelic.com/docs/distributed-tracing/infinite-tracing/introduction-infinite-tracing/).

### order-service and inventory-service (5,000–8,000 req/min)

**Decision:** Head-based sampling with error boosting, no Infinite Tracing.

**Rationale:** At this traffic level, default APM adaptive sampling captures a meaningful sample. We configure the agents to keep all error traces (`newrelic.distributed_tracing.sampler.remote.limit` settings per agent — check agent-specific docs for exact configuration keys). Since both services participate in traces initiated by api-gateway, any trace the gateway keeps will already include their spans. Infinite Tracing is unnecessary overhead for these services.

---

## Decision 2: Attribute schema and cardinality control

### Attributes we keep on metric rollups (low cardinality, high query value)

| Attribute | Unique values (est.) | Use case |
|---|---|---|
| `service.name` | 3 | All faceting |
| `env` | 3 (prod/staging/dev) | Environment filtering |
| `http.method` | 5 | Traffic shape analysis |
| `http.status_code` | ~15 | Error rate dashboards |
| `http.route` | ~40 | Per-endpoint latency |
| `cloud.region` | 2 | Regional comparison |

### Attributes we prune from rollups (high cardinality, keep on raw only)

| Attribute | Reason |
|---|---|
| `container.id` | Unique per pod restart; millions of values over time |
| `k8s.pod.uid` | Same issue |
| `trace.id` | Per-request unique; only useful for single-trace lookup |
| `session.id` (frontend) | Per-user-session unique |

**Implementation:** Configure metric aggregate pruning rules in New Relic for each of these attributes. Raw metric data retains them for per-trace debugging via high-cardinality NRQL; rollups do not.

> ⚠️ **Verify:** Check current cardinality budgets at [docs.newrelic.com/docs/data-apis/ingest-apis/metric-api/cardinality-management/](https://docs.newrelic.com/docs/data-apis/ingest-apis/metric-api/cardinality-management/) before finalizing attribute choices.

### Attributes we drop entirely

| Attribute | Reason |
|---|---|
| `user.full_name` | PII; no observability value |
| `request.body` | Security risk; large payload; no observability value |
| `sql.query` (full text) | Can contain PII; use parameterized query shape instead |

**Implementation:** Pipeline Control cloud rules (drop filter) targeting these attribute names across all data types.

---

## Decision 3: Log strategy

### What we log

- Application errors with stack traces: keep all, 30-day retention
- HTTP access logs (INFO level): sample at 10% — full fidelity not needed; metrics cover aggregate traffic shape
- Database slow-query logs (>100 ms): keep all
- Health check logs (200 OK from load balancer probes): **drop entirely** via Pipeline Control filter rule

**Rationale for health check drops:** At 50,000 req/min on api-gateway, load balancer health checks generate roughly 1,440 log lines per hour of pure noise. At ~200 bytes each, that is ~250 MB/month of logs with zero diagnostic value.

### Log retention

| Log type | Retention | Tier |
|---|---|---|
| Application errors | 90 days | Data Plus |
| Sampled access logs | 30 days | Original data |
| Slow-query logs | 90 days | Data Plus |
| Audit/security events | 365 days | Data Plus + extended retention |

> ⚠️ **Verify:** Current default and maximum log retention for Original Data vs. Data Plus at [docs.newrelic.com](https://docs.newrelic.com/docs/logs/ui-data/drop-data-drop-filter-rules/).

---

## Decision 4: Infrastructure and metric retention

- Infrastructure host metrics: 13-month retention (Original data tier) to enable year-over-year capacity planning.
- Custom business metrics (order volume, inventory hits): 13-month retention (Original data tier).
- Kubernetes cluster metrics: 30-day retention; we rely on host-level metrics for capacity trending rather than per-pod metrics, which have cardinality risks.

---

## Ingest cost estimate

> ⚠️ **These numbers are illustrative only. Verify current per-GB pricing at [newrelic.com/pricing](https://newrelic.com/pricing) before using for budget planning.**

| Data type | Raw volume (est.) | After sampling/drops | Monthly GB (est.) | Tier |
|---|---|---|---|---|
| Spans (api-gateway, IT enabled) | ~3 TB | ~60–120 GB | 60–120 GB | Original |
| Spans (order + inventory, head-sampled) | ~200 GB | ~4–8 GB | 4–8 GB | Original |
| Application logs (sampled + drops) | ~500 GB | ~80 GB | 80 GB | Mixed |
| Metrics | ~20 GB | ~20 GB | 20 GB | Original |
| Infrastructure events | ~15 GB | ~15 GB | 15 GB | Original |
| **Total** | | | **~179–243 GB** | |

Free tier allowance covers the first [verify current amount] GB. Remainder at approximately [verify current per-GB rate].

---

## Consequences

**Positive:**
- Infinite Tracing on api-gateway ensures all error traces and all high-latency outliers are retained, regardless of traffic volume. This directly enables the "which downstream call is responsible" question.
- Metric aggregate pruning prevents cardinality exhaustion from container and pod churn, keeping dashboards fast.
- Health check log drops eliminate a large volume of pure noise.
- Tiered retention matches cost to value: expensive Data Plus storage only for data with a genuine long-horizon use case.

**Negative / tradeoffs:**
- Infinite Tracing adds a network hop through the trace observer. Latency impact on the instrumented application is minimal (async export), but architects should verify this holds under their specific network topology.
- Sampled access logs (10%) mean we cannot reconstruct the exact request sequence for non-error traffic. This is an acceptable tradeoff given that metrics capture aggregate traffic shape.
- 365-day log retention for audit events requires Data Plus, which costs more per GB. Estimated additional cost: [calculate at current pricing].

---

## Review cadence

Revisit this ADR:
- **Quarterly**: review `NrConsumption` actuals against estimates; adjust sampling rates or drop rules.
- **On any architecture change** that adds a new service, data type, or significant traffic change.
- **Annually**: reassess retention requirements against compliance posture.

---

*Relevant docs: [New Relic pricing](https://newrelic.com/pricing) · [Infinite Tracing](https://docs.newrelic.com/docs/distributed-tracing/infinite-tracing/introduction-infinite-tracing/) · [Cardinality management](https://docs.newrelic.com/docs/data-apis/ingest-apis/metric-api/cardinality-management/) · [Pipeline Control](https://docs.newrelic.com/docs/new-relic-control/pipeline-control/overview/) · [Data optimize guide](https://docs.newrelic.com/docs/new-relic-solutions/observability-maturity/operational-efficiency/data-governance-optimize-ingest-guide/)*
```

---

## Pitfalls

**Pitfall 1: Building the cost estimate on stale pricing numbers**

Per-GB rates, free-tier allowances, and Data Plus pricing all change. An estimate built from a blog post from a year ago may be off by 30–50%. Always pull numbers from [newrelic.com/pricing](https://newrelic.com/pricing) at the time you are committing to a budget. Mark every number in the ADR with a "verified on [date]" note.

*Fix:* Put a "pricing verified on [date]" line in your ADR. Set a calendar reminder to re-verify quarterly.

---

**Pitfall 2: Head-based sampling and thinking you will see errors**

The most common observability architecture mistake: deploying head-based sampling on a high-traffic service, then discovering during an incident that the one trace showing the bug was discarded. Error traces at 0.1% of traffic are almost guaranteed to be dropped by default head-based sampling at high volume.

*Fix:* For any service handling more than a few thousand requests per minute where errors are rare, evaluate Infinite Tracing with an explicit "keep all error traces" rule. If Infinite Tracing is not appropriate, at minimum configure the agent to keep all error-flagged spans — check your agent's documentation for the sampling target and error-override configuration.

---

**Pitfall 3: Adding a user ID or session ID to a metric**

This is the single most reliable way to blow your cardinality budget. You have a metric `checkout.duration`. You tag it with `user.id`. You have 2 million users. You now have 2 million unique time series for one metric. Rollups stop. Every chart on your checkout dashboard breaks for the rest of the UTC day.

*Fix:* Never put unique-per-request or unique-per-user identifiers on metrics. They belong on spans (where they help you find a specific trace) and on logs (where you search by them). Use metric aggregate pruning for attributes that are high-cardinality but legitimately useful in raw context.

---

**Pitfall 4: Dropping data without testing the downstream impact**

A drop rule that removes "noisy health check logs" may also accidentally remove a health check that fires before a service crash — the one log line you actually needed. Drop rules are permanent and immediate; once a record is dropped, it is gone.

*Fix:* Before enabling a drop rule in production, test the NRQL WHERE clause against live data: run it as a SELECT COUNT(*) query and inspect a sample of matching records. Confirm you understand what you are dropping. For Pipeline Control gateway rules, test in a staging environment first.

---

**Pitfall 5: Designing for current traffic, not for growth**

You instrument 10 services and your ingest is well within free tier. Then you add 30 more services, traffic doubles, and your ingest bill surprises finance. The architecture that worked at small scale was never designed to scale.

*Fix:* Build your sampling strategy to be parameterized, not hard-coded. Document the thresholds at which you would reconsider Infinite Tracing for a service. Build an ingest budget alert in New Relic (alert on `NrConsumption` approaching a threshold) so you have warning before you get a surprise bill, not after.

---

**Pitfall 6: Confusing NRQL drop rules (legacy) with Pipeline Control rules (current)**

As of mid-2026, NRQL drop rules are end-of-life for new customers, replaced by Pipeline Control cloud rules. Documentation examples you find online may show NerdGraph mutations for NRQL drop rules that no longer apply to new accounts.

*Fix:* If you are a new customer (post May 2025), use Pipeline Control cloud rules. If you are an existing customer with legacy NRQL drop rules, plan migration to Pipeline Control before the June 2026 end-of-life date. Check [docs.newrelic.com/docs/data-apis/manage-data/drop-data-using-nerdgraph/](https://docs.newrelic.com/docs/data-apis/manage-data/drop-data-using-nerdgraph/) for current guidance.

---

**Pitfall 7: Treating the ADR as a one-time document**

An observability ADR written at launch reflects the system at launch. Six months later the system has three new services, traffic is 3x higher, and nobody updated the document. The next engineer makes decisions based on a stale architecture that no longer matches reality.

*Fix:* Treat the ADR as a living document with a mandatory review cadence tied to real triggers: new service onboarding, quarterly cost review, significant traffic change. Assign ownership.

---

## Terms used

**Head-based sampling**
A sampling decision made at the start of a trace (on the first span), before the outcome is known. Cheap and simple; blind to errors and latency outliers that occur later in the trace.

**Tail-based sampling**
A sampling decision made after all (or most) spans in a trace have arrived, allowing decisions based on the full outcome — whether the trace errored, how long it took, whether it crossed a specific service. Requires a stateful buffer to hold spans while waiting for the trace to complete.

**Trace observer**
New Relic's cloud-based endpoint for Infinite Tracing. Receives 100% of your span data, buffers spans per trace, applies tail-based sampling rules, and forwards retained traces to NRDB. Deployed per AWS region.

**Infinite Tracing**
New Relic's managed tail-based sampling product. You send all spans to the trace observer; it keeps only the traces your rules select. You pay only for what lands in NRDB, not for what the observer evaluated and dropped.

**Cardinality**
The count of unique time series for a metric, determined by the number of unique combinations of attribute key-value pairs. Exceeding per-metric or per-account cardinality budgets stops rollup aggregation for the remainder of the UTC day.

**Metric aggregate pruning**
A New Relic feature that excludes specific attributes from metric rollup aggregation while retaining them on raw metric data. Used to manage cardinality for attributes that are high-value in raw context but dangerous in rollups.

**Pipeline Control**
New Relic's telemetry pipeline management product (introduced April 2025). Includes a self-hosted Gateway (OpenTelemetry-based) and a managed Cloud option. Replaces NRQL drop rules for new customers.

**Pipeline Control Gateway**
The self-hosted component of Pipeline Control, deployed in your own infrastructure. Intercepts telemetry before it leaves your network and applies filter, sample, and transform rules.

**NRQL drop rule (legacy)**
A pre-Pipeline Control mechanism for dropping data at ingest, defined via NerdGraph. End-of-life for new customers as of mid-2026; replaced by Pipeline Control cloud rules.

**Data Plus**
New Relic's higher-tier data option. Offers extended retention, higher query limits, HIPAA/FedRAMP eligibility, and streaming export at a higher per-GB rate than Original Data. Verify current specifics at the pricing docs.

**Retention tier**
The duration for which a data type is stored before automatic deletion. Different data types (logs, metrics, traces, events) have different defaults; extended retention can be purchased within limits.

**ADR (Architecture Decision Record)**
A short, structured document capturing a significant architectural decision: context, the decision made, alternatives considered, and consequences. Used to make decisions auditable and reversible.

**NrConsumption**
A New Relic event type that tracks data ingest by account, data type, and time period. Used to monitor actual ingest against budget and identify top contributors.

---

## Going deeper

**The next thing to study:** With your architecture documented, the operational practice is continuous governance — monitoring your ingest with `NrConsumption` NRQL queries, building dashboards that track ingest by source, and running quarterly ADR reviews against actual cost data. Study New Relic's [Data Governance and Optimization guide](https://docs.newrelic.com/docs/new-relic-solutions/observability-maturity/operational-efficiency/data-governance-optimize-ingest-guide/) for a structured maturity model.

**On the OpenTelemetry path:** If your organization is moving toward OTel-native instrumentation, study the OpenTelemetry Collector's `tailsampling` and `probabilisticsampler` processors alongside New Relic's OTLP endpoint — the same architectural tradeoffs apply, but the configuration syntax is YAML-based OTel rather than New Relic-specific.

**The honest capstone bridge:** This lesson is the end of the ladder, but observability architecture is never finished. The system changes, the traffic changes, the pricing changes, and the questions your team asks change. The engineers who do this well are not the ones who built the perfect setup on day one — they are the ones who built a setup defensible enough to survive, with review mechanisms that catch drift before it becomes a crisis. You are now one of them.
