# Grafana Cloud

> Hosted metrics, logs, traces, and profiles with native OTLP ingest — the backend our OpenTelemetry instrumentation points at, and where SLOs and alert rules live. **Concept guide:** [slos-and-alerting](../slos-and-alerting/_index.md) in the study-guides workspace.

**Where this sits in the stack.** [OpenTelemetry](./opentelemetry.md) produces the telemetry; Grafana Cloud stores, queries, and alerts on it; [Better Stack](./better-stack.md) probes from outside. Grafana answers *"what is happening inside the system and why."* It structurally cannot tell you the site is unreachable from Sydney, because if the process is down it isn't sending anything. That gap is Better Stack's job, not a Grafana shortcoming.

**Our ingest path (verified).** Native OTLP with basic auth: set `OTEL_EXPORTER_OTLP_ENDPOINT` to `https://otlp-gateway-<REGION>.grafana.net/otlp` and `OTEL_EXPORTER_OTLP_HEADERS` to `Authorization=Basic <base64(instance_id:cloud_api_token)>`. No proprietary agent, no vendor SDK in application code — which is exactly why the exit cost is dashboards rather than a fleet-wide re-instrumentation.

## Observability Backend Comparison

| | **Grafana Cloud (ours)** | **Datadog** | **New Relic** | **Honeycomb** | **Axiom** | **SigNoz Cloud** | **Self-hosted Prom+Loki+Tempo** |
|---|---|---|---|---|---|---|---|
| **Primary billing unit** (the axis) | **active metric series** + **GB ingested** (logs/traces/profiles) + active users | **per host/month** (infra, APM) + GB ingested (logs) | **GB ingested** + **full-platform users** | **events ingested** + metric data points | **GB loaded** + GB-hours of query compute + GB stored | **GB ingested** (logs/traces) + metric samples | **nodes you run** — cloud bill + engineer time |
| Published rates | usage-based above the free tier | infra from $15/host/mo (Pro), $23 (Ent.); APM from $31/host/mo; log ingest from $0.10/GB; indexing $1.70 per million events | $0.40/GB beyond 100 GB free ($0.60 Data Plus); Pro full user $349/user on annual | Pro from $150/mo for 50M events + 250M metric points | Personal $0; Cloud $25/mo platform fee + usage | from $49/mo incl. $49 usage; logs & traces $0.30/GB; metrics $0.10 per million samples | no licence cost |
| **Free tier** | 10k active series, 50 GB logs, 50 GB traces, 50 GB profiles, **14-day retention**, 3 active users, 3 active IRM users, community support | trial only — no perpetual free tier on the pricing page | 100 GB/mo ingest, 1 full-platform user, unlimited basic users, ≥8-day default retention | 20M events/mo, 100M metric data points | 500 GB/mo load, 10 GB-hours query, 25 GB storage, 30-day retention | none (the open-source self-hosted edition is free) | n/a |
| What actually blows the bill up | **label cardinality** — series count, not request count | **host count** — autoscaling and container churn | data volume *and* headcount needing full access | event volume; sampling is the only real lever | data loaded *plus* how much you query | ingest volume | on-call hours and storage growth |
| OTLP ingest | native, first-class | supported alongside its own agent | supported | native | native | OTel-native by design | native, via the Collector |
| Query languages | PromQL, LogQL, TraceQL | proprietary | NRQL | proprietary | APL | PromQL-style + SQL | PromQL, LogQL, TraceQL |
| Exit cost | dashboards + alert rules (data path is OTLP) | agent removal = re-instrumentation | agent removal = re-instrumentation | low (OTLP in) | low | low | n/a |

Read the axis row first, because it is the one that decides the invoice. Two vendors can quote similar headline numbers and produce wildly different bills for the same system: a per-host model punishes horizontal autoscaling, a per-GB model punishes chatty debug logging, a per-event model punishes high-traffic endpoints, and a per-series model punishes a careless label. **Same telemetry, four different bills.** Pick the model that is misaligned with your architecture and you will be re-platforming inside a year.

For a service on the free tier, the binding constraint is almost always **10k active series**, not the 50 GB of logs. One high-cardinality metric label — a user ID, a request ID, an unbounded route template — can exhaust it single-handedly while the log allowance sits barely touched.

## SLI vs SLO vs SLA vs Error Budget

| | Definition | Example |
|---|---|---|
| **SLI** | The measured indicator itself — a number your system actually emits. | Proportion of checkout requests returning < 500 in under 300 ms, computed from an OTel histogram |
| **SLO** | An internal target on an SLI over a window, chosen by you and enforced by you. | "99.5% of checkout requests succeed under 300 ms, measured over 28 rolling days" |
| **SLA** | A contractual promise about an SLI, with a financial penalty attached. Strictly looser than your SLO. | "99.0% monthly availability or 10% service credit" — deliberately slacker than the 99.5% SLO |
| **Error budget** | `1 − SLO`, treated as a spendable quantity: how much failure you are permitted before shipping stops. | 0.5% of 28 days ≈ 3h 22m of allowed badness; burn it and the release train halts |
| **Burn rate** | How fast the error budget is being consumed relative to the window. | Burning 14.4× budget → page now; 1× → a ticket, not a page |

The distinction that matters operationally: an **SLO is a decision rule**, not a chart. If nothing changes about what you ship when the number moves, you have a dashboard, not an SLO.

## The Parity-Gate Pattern — an SLO in Everything But Name

This is the senior move worth internalizing, and it deserves its own section because it inverts the usual relationship between metrics and decisions.

During a runtime migration, a team ran the old and new implementations side by side and emitted a single counter, `parity_diff_total`, incremented every time the two implementations disagreed on a result. Then they did the thing that makes it senior rather than merely careful: **they made flatness of that counter, across a real production traffic window, the gate for promoting traffic to the new runtime.** Not a review meeting. Not a sign-off. A metric that had to stay at zero under real load, or the migration did not advance.

Why this is an SLO despite never being called one:

- It is an **SLI** — a precisely defined, system-emitted number (`parity_diff_total`).
- It carries a **target** — flat, i.e. zero, which is a strict SLO with a zero error budget.
- It has a **window** — a real traffic window, not an arbitrary duration.
- It drives a **decision** — promote traffic, or don't. That is the error-budget policy, expressed as a release gate.

The generalizable lesson: the highest-value metric you will ever emit is usually not one destined for a dashboard somebody glances at. It is one that is **wired to a decision** and blocks something concrete when it moves. Dashboards inform; gates decide. Grafana Cloud's alerting is where this idea is operationalized, but the design work is choosing the number and binding it to a consequence.

**And the trap that rides along with it, in their own words: "a flat metric is a wish until something collects it."** A shadow-mode proof that ran only on unit-test infrastructure is not evidence about production — it is evidence about your test harness. Zero can mean "the implementations agree" or it can mean "nothing incremented this counter because nothing exercised the path, the exporter was unconfigured, or the scrape never landed." Those two zeroes are indistinguishable on a graph and are the reason the gate has to be *a real traffic window against a real backend*. Before trusting a flat line, verify the pipeline is live: confirm the series exists in the backend, and prove the counter *can* move by deliberately making it move once.

## Gotchas & Mental Model Traps

1. **"Free tier means free forever, so cost is not a design concern."** — The free tier is a *shape* constraint before it is a cost constraint. 10k active series and 14-day retention change how you label metrics and how long a postmortem can look back. Design for the shape now; the invoice is the easy part later.
2. **"14-day retention is plenty."** — Until you need a quarter-over-quarter comparison, a slow regression's origin, or evidence for an incident review held three weeks late. Anything you will want long-term must be exported or recorded elsewhere. Retention is a decision, not a default to accept silently.
3. **"We'll cut cost by dropping logs."** — On a series-plus-GB model, the runaway is usually **metric cardinality**, not log volume. Audit labels before you touch log levels, or you will inflict pain on debuggability and save nothing.
4. **"Alerting on a dashboard panel is the same as alerting on an SLO."** — Panel-threshold alerts fire on instantaneous badness and train people to ignore pages. Burn-rate alerts fire on *sustained budget consumption* and stay credible. The difference is whether your on-call still reads the pages after six months.
5. **"3 active users is a technicality."** — On the free tier it is a real org constraint: Grafana visualization is capped at 3 active users per month and IRM at 3 active IRM users. Decide deliberately who those seats belong to before someone's first login silently consumes one.
6. **"The backend is down, so we're blind."** — You are blind *to internals*. This is precisely the failure mode a black-box prober covers, and the reason [Better Stack](./better-stack.md) is not redundant with Grafana. Never let both halves of monitoring share a single failure domain.
7. **Comparing vendors on headline price rather than on billing model.** — See the comparison table. The model, not the rate card, determines the bill.

## Common Misconceptions

1. **"Grafana Cloud is just hosted dashboards."** — Grafana OSS is the dashboard layer. Grafana Cloud is the storage and query backend too — Mimir for metrics, Loki for logs, Tempo for traces, Pyroscope for profiles — plus alerting and IRM. Conflating the two badly understates what you are adopting and what you'd have to run yourself.
2. **"Grafana Cloud replaces uptime monitoring."** — It cannot. It observes from *inside*. A process that is dead, DNS that fails to resolve, or a cert that expired at the edge produces no telemetry at all — the graph just goes quiet, which is also what a traffic lull looks like.
3. **"Self-hosting Prometheus + Loki + Tempo is free."** — Zero licence cost, non-zero everything else: nodes, storage growth, upgrades, and an on-call rotation for your observability stack, which is the system you need most when things are already on fire. Free means "you are the vendor now."
4. **"Alerts should fire on every anomaly."** — Alerts should fire on **error-budget burn** that a human must act on now. Everything else is a ticket or a dashboard. Page fatigue is the failure mode that silently disables all monitoring, and it is self-inflicted.
5. **"Grafana locks us in too."** — Meaningfully less than an agent-based vendor. Because ingest is OTLP, the data path is portable and the exit cost is dashboards and alert rules. That is a genuinely different category of cost from opening every service to rip out a proprietary tracer — see [opentelemetry.md](./opentelemetry.md).
6. **"An SLO is a reporting artifact."** — An SLO with no consequence attached is a chart. The parity-gate story above is the counterexample: the number blocked a promotion, which is what made it an SLO.

## Further Reading

1. **[Grafana Cloud pricing](https://grafana.com/pricing/)** — verified free tier: 10k active series, 50 GB logs, 50 GB traces, 50 GB profiles, 14-day retention, 3 active users, 3 active IRM users, community support.
2. **[Send OTLP data to Grafana Cloud](https://grafana.com/docs/grafana-cloud/send-data/otlp/send-data-otlp/)** — verified OTLP endpoint format and the `OTEL_EXPORTER_OTLP_*` environment variables.
3. **[Configure an OTel SDK for Grafana Cloud](https://grafana.com/docs/grafana-cloud/machine-learning/agent-observability/configure/sdk/)** — verified basic-auth header: `Authorization=Basic <base64(instance_id:cloud_api_token)>`.
4. **[Datadog pricing](https://www.datadoghq.com/pricing/)** — verified per-host model: infra from $15/host/mo, APM from $31/host/mo, log ingest from $0.10/GB, indexing $1.70 per million events.
5. **[New Relic pricing](https://newrelic.com/pricing)** — verified per-GB + per-user model: 100 GB/mo free, $0.40/GB beyond, Pro full user $349/user annual.
6. **[Honeycomb pricing](https://www.honeycomb.io/pricing)** — verified per-event model: 20M events/mo free, Pro from $150/mo for 50M events.
7. **[Axiom pricing](https://axiom.co/pricing)** — verified multi-dimension model: Personal free at 500 GB/mo load, 10 GB-hours query, 25 GB storage, 30-day retention.
8. **[SigNoz pricing](https://signoz.io/pricing/)** — verified per-GB model with no per-user or per-host charge: $0.30/GB logs and traces, $0.10 per million metric samples, from $49/mo.
9. **[Google SRE Workbook: Implementing SLOs](https://sre.google/workbook/implementing-slos/)** — the canonical treatment of SLIs, SLOs, error budgets, and burn-rate alerting.
