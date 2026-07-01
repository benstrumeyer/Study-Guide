# Observability Architecture & Governance

> **The dominant problem at fleet scale is not any one service — it's that without a shared vocabulary and a governed pipeline, every team's telemetry is an island.**

**Tier:** Master  ·  **Lesson handle:** An observability architecture decision record for a multi-service system: the resource/semantic-convention contract, the Collector topology with per-stage responsibilities, the sampling and cardinality-budget policy, a volume×cardinality×retention cost estimate (with "verify against current pricing" callouts), and a paragraph on how vendor-neutrality lets you migrate backends without re-instrumenting — each choice justified by the questions it keeps answerable.

---

## Intuition

Think about the difference between building one house and planning a city.

When you build one house, you make every decision yourself. You pick where the front door goes, what you call each room, how the electrical panel is labeled. Nothing needs to agree with anything outside your lot line. If you change your mind and call the study "the office" or rewire the kitchen, it affects nobody but you.

Now imagine ten thousand houses, each built by a different crew, over ten years, in a city where nobody ever agreed on street names. One crew calls it "Main Street." Another calls it "Central Avenue." A third draws their map in a completely different coordinate system. Emergency services try to navigate. A dispatcher gets a call: "the building on Main Street is on fire." Which one? There are fourteen streets someone called Main.

That is exactly what a large engineering organization's observability practice looks like when it grows without governance. Every service team instruments their code. They emit spans. They emit metrics. They write logs. But Team A names their route attribute `http_route`. Team B names it `http.route`. Team C names it `request.path`. The monitoring platform sees all of it, but when an incident spans three services, the on-call engineer cannot join Team A's traces to Team B's because the key doesn't match. The dashboards exist; they just don't talk to each other.

The city-planning analogy goes further. A city planner doesn't build every house. They establish the grid — the street coordinate system, the zoning rules, the utility conduit specifications — and then individual builders work within those constraints. The constraints look like friction from inside one house. From above, they're what makes the city navigable.

At rung 10, your job is to be the city planner. You are not writing instrumentation for a single service. You are establishing:

- The coordinate system (the resource model and semantic-convention contract) so every signal knows what emitted it and every attribute means the same thing across teams.
- The road network (the Collector topology) so telemetry flows efficiently from every corner of the fleet to the right processing stages and the right backends.
- The zoning laws (the cardinality budget and sampling policy) so no one team can accidentally build a skyscraper in a residential zone and bring down the neighborhood's infrastructure budget.
- The utility cost model so everyone understands what it costs to keep a street lit, and governance can be a conversation about tradeoffs rather than a surprise bill.
- The building code (vendor-neutrality as a strategy) so that when you decide to move from one utility provider to another, you don't need to rebuild every house in the city — just reroute the pipes.

This is the master rung because none of it works without everything below it. You cannot govern cardinality without understanding the data model (rung 3). You cannot design a topology without understanding propagation (rung 4) and sampling (rung 8). You cannot justify a semantic convention contract without knowing what makes telemetry into answers (rung 9). This lesson synthesizes the full ladder into a single governing practice.

---

## What's actually happening

### The fleet-wide resource model: tagging every signal so you always know what emitted it

Every piece of telemetry in OTel carries a resource — a set of key-value attributes that describe the entity that produced it. The resource is not per-signal metadata; it is attached to the entire SDK instance and stamped on everything that instance emits.

The minimum viable resource contract for a fleet has four fields:

- `service.name` — the canonical name of the service. Not the hostname. Not the container ID. The human-meaningful service name that teams refer to in incident tickets and architecture diagrams. This is foundational because it is the primary join key across signals from a single service.
- `deployment.environment` (or an equivalent convention your org chooses) — which environment this is: production, staging, canary. Without this, a metric spike in staging pollutes the alert that pages your on-call.
- `service.version` — the deployed version. This is what lets you correlate a latency increase to a specific release in the error rate chart, and it is the field that makes deployment tracking meaningful.
- Ownership metadata — team, cost center, tier, or however your organization routes accountability. The exact attribute name is yours to choose; what matters is that it exists and is consistently populated.

The resource model is governance, not engineering. A processor in your gateway Collector can enrich missing resource attributes from Kubernetes metadata (pod name, namespace, labels) via the k8sattributes processor. But the authoritative fields — especially `service.name` — must be set correctly at the SDK level, because enrichment can add context but it cannot fix a service that was deployed under an incorrect name. An orphaned telemetry stream with `service.name: unknown` or `service.name: my-test-service` in production is the urban equivalent of an address that doesn't appear on the map.

The contract should be written down, versioned, and linked from every team's instrumentation checklist. It is not a configuration file; it is a social agreement with tooling enforcement.

### The semantic-convention contract: a shared vocabulary across teams

Semantic conventions are OTel's built-in standardized dictionary of attribute names. They specify things like: a span that represents an inbound HTTP request should have an attribute `http.request.method` for the verb, `http.route` for the matched route pattern (not the raw URL), and `http.response.status_code` for the outcome.

At the level of one service, semantic conventions are just a style guide. At fleet scale, they are the street-naming system.

When Team A's service calls Team B's service, there are two spans involved: a client span on Team A's side and a server span on Team B's side. If both teams follow the same semantic conventions, an analyst can write a single query — "show me all traces where `http.route` is `/api/orders` and `http.response.status_code` is 500" — and it will return spans from both services with consistent, joinable data. If Team A uses `route` and Team B uses `http_route` and Team C uses `endpoint`, that query returns nothing useful.

The semantic-convention contract for your fleet is a document that specifies:

1. Which OTel semantic conventions you require (HTTP, database, messaging, RPC — whatever applies to your stack).
2. Any organization-specific attributes you add on top (tenant ID, feature flag key, business transaction name) and their exact attribute names, types, and cardinality rules.
3. What is forbidden: attribute patterns that create cardinality bombs (raw user IDs, request UUIDs, full SQL query strings with parameter values).
4. How it is enforced: a linter in CI that fails builds for attribute name violations, a processor in the Collector that drops or hashes forbidden high-cardinality fields, or both.

The contract is not optional guidance. Guidance that is optional is a wishlist. The contract is what the Collector enforces, what the CI linter checks, and what the on-call runbook assumes. That is the difference between a city with building codes and a city where each building's electrical system is a complete surprise to the fire department.

### Collector topology as architecture: agents, gateways, and per-stage responsibilities

The Collector is a standalone pipeline process: receivers ingest telemetry, processors transform it, exporters send it to backends. The architecture question at fleet scale is not whether to use the Collector — you should, for every signal — but where to place instances, how many tiers to run, and what each tier is responsible for.

The canonical pattern is two-tier.

**Agent tier** — one Collector per host or one sidecar per pod, running close to the application. The agent's responsibilities are:

- Receive telemetry from the local SDK over OTLP (low latency, local network, no cross-datacenter hop).
- Add local context the SDK doesn't have: Kubernetes pod metadata, host attributes, cloud provider region.
- Batch and compress before forwarding to the gateway tier.
- Buffer briefly against gateway unavailability — not minutes, but enough to survive a transient blip.
- Perform no stateful operations. The agent does not tail-sample. It does not join spans across requests. It is a fast, lightweight relay.

The agent is your offload layer. By receiving on the local network and forwarding over a single persistent connection to the gateway, you eliminate direct connections from every SDK instance to every backend. A fleet of a thousand services talking directly to a backend is a thousand simultaneous connections opening and closing; a fleet of a thousand agents each talking to a small gateway cluster is manageable.

**Gateway tier** — a small cluster of Collectors behind a load balancer, receiving from all agents. The gateway's responsibilities are:

- Tail sampling: buffer traces by trace ID, evaluate the complete trace against policy (keep errors, keep slow traces, probabilistically sample the boring ones), then forward keepers.
- Central policy enforcement: redact PII, drop forbidden attributes, enforce cardinality budgets via the filter processor.
- Fan-out: export to multiple backends simultaneously (e.g., your primary traces backend plus a cold storage bucket).
- Routing by signal or by tenant: send metrics to one backend, traces to another; route team A's signals to team A's namespace.
- Semantic enrichment that requires cross-signal or fleet-wide context.

The gateway is stateful because tail sampling is stateful — it needs to see all spans of a trace before deciding. This statefulness has a critical implication: tail sampling requires that all spans of the same trace land on the same gateway instance. You achieve this via trace-ID-aware load balancing (the loadbalancingexporter in OTel's contrib repo routes by trace ID). Without it, a trace's spans scatter across gateway instances, none of which ever sees the complete trace, and tail sampling produces garbage.

A single gateway instance is a single point of failure. The gateway tier must be a cluster. It must have health checks, autoscaling, and sufficient replica count to survive an instance failure during peak traffic without dropping traces. The size of the gateway cluster is driven by the volume and the memory required for tail-sampling buffers — estimating this is part of the cost model work.

**A third tier** is sometimes warranted for organization-scale federation: a global aggregation layer that receives from multiple regional gateways and provides a unified view across regions or business units. This is uncommon and should be deferred until the two-tier model is genuinely insufficient.

The topology decision document should specify, for each tier:

- What it receives and from whom.
- What processors run and why.
- What it exports and to where.
- What happens when it is unavailable (backpressure behavior, buffer limits, drop policy).

Every rule that lives in a Collector config is a rule that is enforced consistently without needing every team to implement it themselves. That is the governance dividend.

### Sampling and cardinality as policy, not per-team choice

At rung 8, you learned the mechanics of head and tail sampling, and cardinality as a concept. At rung 10, you govern them.

**Sampling policy** means: there is one authoritative set of rules for which traces the fleet keeps, and it lives in the gateway's tail-sampling processor configuration, not in individual service SDKs. Letting teams configure their own sampling rates is the equivalent of letting each building in the city manage its own connection to the water main — the aggregate pressure is unpredictable, and no one can reason about total volume.

The baseline tail-sampling policy should always include:

- Keep all traces with at least one error span (status: error). These are the traces you will investigate; dropping them is dropping evidence.
- Keep all traces exceeding a latency threshold — the specific threshold depends on your SLOs, but anything in the range of your p99 target or above is a candidate. These are the slow traces that SLO burn-rate alerts are pointing at.
- Probabilistically sample the remaining "boring" successes at a rate calibrated to your volume budget. The rate is not a guess; it comes from your cost model and your retention target.
- Keep a small always-on sample of every service's normal traffic for baseline comparison.

The tail-sampling configuration in the gateway is versioned, reviewed, and deployed the same way application configuration is deployed. Changes to sampling policy are not ad-hoc; they go through review because they affect evidence retention.

**Cardinality budgets** are enforced in the pipeline, not negotiated per team per quarter. Every metric your fleet emits should map to a signal with a documented, bounded set of label values. The gateway's filter and transform processors reject or hash attribute values that exceed defined cardinality thresholds.

Practically: before a team ships a new metric, they submit its definition — name, unit, type, and the complete set of label dimensions — for review against the cardinality budget. If a proposed label is unbounded in production (e.g., `user_id`, `request_id`, `raw_sql_query`), it is rejected from metrics. The same information belongs in a span attribute, where high cardinality is the point — you're navigating to a single trace, not storing a time series per user.

The budget itself is a number: the maximum number of active time series the fleet will maintain, derived from your cost model and your backend's capabilities. Dividing by the number of services gives a per-service budget. Enforcing it per-service prevents one team's cardinality explosion from degrading every other team's query performance.

### The cost model: volume × cardinality × retention

Every observability dollar spent is approximately the product of three variables:

**Volume** — how much data you produce. For traces and logs, this is bytes per second or events per second. For metrics, it is data points per scrape interval. Volume scales with traffic, with instrumentation density, and with sampling rates.

**Cardinality** — for metrics, the number of unique time series. For traces and logs, the average richness of attributes per event (more attributes = more bytes = more indexing cost). Cardinality is where the most surprising cost surprises originate, because a single label with ten thousand unique values creates ten thousand time series overnight.

**Retention** — how long you keep data. A trace from last week is expensive because it consumes storage for a week. A trace from ninety days ago costs ninety times as long. Retention is often set by compliance requirements (you must keep logs for N days) or by operational convenience (you want sixty days of traces to do a month-over-month comparison), but each day of retention for each byte of data is priced.

The practical use of the model is not to produce a precise dollar figure — backends price differently, compression ratios vary, and costs shift with vendor negotiations. The use is to reason about tradeoffs:

- Cutting tail sampling's "boring success" rate from 10% to 1% reduces trace volume by nearly 90% (at the cost of less statistical visibility into normal latency distributions).
- Reducing metric label cardinality from 50,000 series to 5,000 series reduces metrics cost by roughly 90% (at the cost of less per-entity breakdowns).
- Reducing log retention from ninety days to thirty days reduces log storage cost by roughly two-thirds (at the cost of a narrower window for forensic investigation).

Each of these is a question about which questions you need to keep answerable, and at what cost. That framing — which questions, at what cost — is the master-level mental model.

> **Verify against current pricing**: Any specific numbers in your decision record should be accompanied by a callout to verify against your actual vendor pricing at the time of decision. Pricing models for observability backends change frequently. The ratios (volume, cardinality, retention) are stable as drivers; the dollar amounts are not.

The cost model also informs gateway sizing. Tail-sampling memory is a function of trace volume times the buffer window (typically one to five minutes). If your fleet produces a high volume of concurrent traces and your tail-sampling window is several minutes, the memory requirement per gateway instance is substantial. That is a capacity planning input, not an afterthought.

### Vendor-neutrality as strategic asset

OTel's vendor-neutrality is often described as a feature ("works with any backend"). At fleet scale, it is a strategic posture.

The key architectural constraint is: no service writes directly to a vendor-specific backend. Every SDK sends OTLP to the local agent Collector. The Collector sends to the gateway. The gateway sends to the backend via exporters. The vendor lives exclusively in the exporter configuration.

When you instrument directly to a vendor's SDK or ship directly to a vendor's endpoint, you create a dependency between your application code and that vendor. Migrating away means touching every service — potentially hundreds of repositories — to swap out the SDK, update the configuration, retrain engineers on a new API surface, and re-instrument anything the new vendor's auto-instrumentation handles differently.

When you instrument to OTel and route through the Collector, migration is a configuration change in the gateway's exporter block. You add the new exporter alongside the old one, validate that the new backend is receiving the expected data, run both in parallel for a burn-in period, then remove the old exporter. Not a single service is touched. Not a single instrumentation point changes.

This is not theoretical. Many organizations have migrated between observability backends under cost pressure, feature gaps, or acquisitions. The ones that had OTel at the instrumentation layer treated it as a weekend of configuration work. The ones that had vendor-specific instrumentation treated it as a multi-quarter migration project.

The decision to enforce OTLP-only at the service boundary — no direct vendor SDK calls from application code — is one of the highest-leverage architectural decisions a platform team makes. It belongs in the decision record, explained in these terms: the cost of the constraint (teams cannot use vendor-specific SDK features directly) versus the benefit (backend migration is a pipeline change, not an engineering project).

Multi-homing — sending the same signal to two backends simultaneously — is a natural consequence of this architecture. You can shadow traffic to a new vendor while maintaining the current one, do a cost or capability comparison in production conditions, and cut over with confidence. The Collector's fan-out exporter pattern makes this trivial in configuration.

### Tying it all together: the decision record as artifact

The observability architecture decision record is not a design document in the abstract sense. It is a set of specific choices, each answered with two questions:

1. Which questions does this choice keep answerable?
2. What does it cost (in money, in operational complexity, in engineering time) to keep them so?

Every element of the architecture should be justifiable in these terms. If you cannot answer why a sampling policy exists in terms of which incidents it leaves you able to investigate, it is cargo-culted from someone else's blog post. If you cannot state the cardinality budget in terms of what it allows versus what it forecloses, it is an arbitrary number.

The record is also a living document. Fleet scale means the architecture needs a review cadence — at minimum annually, or whenever: traffic doubles, a new signal type is introduced, a major new service tier is added, the vendor pricing model changes materially, or an incident reveals a gap in coverage. The rubric at rung 1 is the instrument for that review.

---

## The workflow (copy this)

**Step 1 — Write the resource/semantic-convention contract.**

Draft a document with four sections: (a) required resource attributes and their exact names and meanings; (b) required semantic conventions by domain (HTTP, database, messaging, whatever applies to your fleet); (c) organization-specific custom attributes with cardinality rules; (d) forbidden patterns with the rationale for each. Get sign-off from one representative per team before finalizing. Specify enforcement mechanism (CI linter, Collector processor, or both).

**Step 2 — Draw the Collector topology with per-stage responsibilities.**

Produce a diagram (even a text-based one) showing: application SDK → agent Collector → gateway Collector → backend(s). For each stage, write a bulleted list of: what it receives, what processors run (and what each does), what it exports, and failure behavior. Explicitly call out where tail sampling lives, which processor enforces cardinality budgets, and where fan-out exporters are configured.

**Step 3 — Write the sampling policy.**

Specify the tail-sampling rules in order of priority: keep errors (define error — status code error? exception recorded? both?), keep slow traces (define threshold relative to your SLOs), keep a baseline sample of normal traffic (specify rate), keep any synthetic or canary traffic (yes or no and why). Specify who owns this configuration and how changes to it are reviewed and deployed. Specify what happens to spans from services not yet routing through the gateway (head-sampled at SDK, or rejected?).

**Step 4 — Set cardinality budgets per signal.**

For metrics: specify the total series budget for the fleet and a per-service budget. Specify the enforcement mechanism. For traces: specify the maximum number of attribute keys per span and flag any known high-cardinality attributes that belong in traces but not metrics. For logs: specify which fields must be structured (key-value) versus allowed to be free text.

**Step 5 — Build the cost estimate.**

Estimate current volume per signal type (events/sec for traces and logs; series count for metrics). Estimate retention requirements per signal. Multiply by current backend pricing. Flag every number with "verify against current pricing — this estimate is based on [date]." Calculate the impact of the sampling policy on trace volume. Calculate the impact of the cardinality budget on metrics cost. Document the estimates in the decision record with a review date.

**Step 6 — Write the vendor-migration paragraph.**

In plain language, describe: what a backend migration looks like operationally (Collector exporter configuration change, parallel run, cutover), what the organization would need to do (update exporter config, validate data parity, notify teams of endpoint changes if any), what would not need to change (no service-level instrumentation, no SDK changes, no attribute renaming), and how long you estimate it would take. This paragraph makes the value of vendor-neutrality concrete to stakeholders who think of it as an abstract principle.

**Step 7 — Review for gaps.**

Walk the ladder. Can you always know what service emitted a signal (resource model)? Can you join signals across services (semantic conventions)? Can you navigate from a metric alert to a trace to a correlated log (propagation and correlation IDs from rungs 4 and 6)? Can you investigate errors and slow traces even at low overall sampling rates (tail sampling policy)? Can you predict cost before a new service ships (cardinality budget process)? Can you change backends without touching service code (vendor-neutrality enforcement)? For each "no," record it as a known gap with a remediation plan and owner.

---

## Produce the artifact

The full observability architecture decision record. Copy, fill in the bracketed fields, remove the instructional comments.

```markdown
# Observability Architecture Decision Record
**Date:** [YYYY-MM-DD]
**Authors:** [names]
**Review date:** [YYYY-MM-DD or "annually"]

---

## 1. Resource & Semantic-Convention Contract

### Required resource attributes
| Attribute | Meaning | Who sets it | Enforcement |
|---|---|---|---|
| `service.name` | Canonical service name matching architecture diagram | SDK configuration | CI linter + Collector reject if missing |
| `deployment.environment` | `production` / `staging` / `canary` | SDK configuration / k8s label | Collector k8sattributes enrichment |
| `service.version` | Deployed artifact version | SDK configuration / CI injection | CI linter |
| `team.owner` | Owning team identifier | SDK configuration | CI linter |

### Required semantic conventions
- HTTP services: `http.request.method`, `http.route`, `http.response.status_code`
- Database clients: `db.system`, `db.name`, `db.operation` (no `db.statement` with parameter values in production)
- Messaging: `messaging.system`, `messaging.destination.name`, `messaging.operation`
- [Add others applicable to your stack]

### Organization-specific attributes
| Attribute | Type | Cardinality rule | Allowed in metrics? |
|---|---|---|---|
| `tenant.id` | string | bounded per deployment | No — traces/logs only |
| `feature_flag.key` | string | bounded set | Yes, if < [N] values |
| [custom] | | | |

### Forbidden patterns
- Raw user identifiers (user IDs, email addresses) as metric labels — use traces.
- Request UUIDs as any attribute on metrics — use traces.
- Full SQL query strings with parameter values — redact to operation + table.
- Raw URLs with query strings — normalize to route pattern.

### Enforcement
- CI: [linter name/link] fails build on attribute name violations.
- Collector gateway: filter processor drops or hashes forbidden attributes before export.

---

## 2. Collector Topology

### Diagram
```
[Service SDK] --OTLP--> [Agent Collector (per-host/sidecar)]
                                   |
                               (OTLP, batched)
                                   v
                     [Gateway Collector Cluster (N replicas)]
                                   |
                    +--------------+--------------+
                    v                             v
             [Primary backend]           [Secondary backend / cold storage]
```

### Agent tier responsibilities
- Receive: OTLP from local SDK (gRPC, localhost)
- Processors: k8sattributes (add pod/namespace metadata), batch, memory_limiter
- Export: OTLP to gateway load balancer
- Failure behavior: buffer [N] MB in memory; drop oldest on overflow; log drop events

### Gateway tier responsibilities
- Receive: OTLP from agents
- Processors:
  - `tail_sampling`: keep errors, keep p99+ latency outliers, [X]% baseline sample
  - `filter`: drop/hash forbidden attributes per semantic-convention contract
  - `transform`: normalize attribute names for legacy services during migration window
  - `batch`: aggregate before export
  - `memory_limiter`: circuit breaker on OOM
- Export: [primary exporter] + [secondary exporter if applicable]
- Trace-ID-aware routing: [loadbalancingexporter configuration reference]
- Failure behavior: backpressure to agents; [N] minute buffer; alert on drop rate > 0

### Who owns Collector configuration
- Agent configs: platform team, deployed via [CD system]
- Gateway configs: platform team, PR review required for sampling/cardinality changes

---

## 3. Sampling & Cardinality-Budget Policy

### Tail-sampling rules (in priority order)
1. Keep any trace with a span where status = error
2. Keep any trace with end-to-end latency > [threshold, e.g., p99 SLO target × 2]
3. Keep [X]% of remaining traces uniformly (baseline visibility)
4. Keep 100% of traces tagged with `synthetic: true` (canary/smoke tests)
5. Drop the remainder

### Head sampling (for services not yet on gateway)
- SDK-level probabilistic sampling at [Y]%
- Document which services are in this state; track migration to tail sampling

### Cardinality budgets
- Fleet metric series budget: [N] total active series (verify against backend limits)
- Per-service budget: [N/number-of-services] series (reviewed per team onboarding)
- Enforcement: gateway filter processor rejects new series exceeding per-service limit after [grace period]
- New metric review process: [link to process doc]

### Review cadence
- Sampling policy: reviewed on traffic doublings or after any incident where evidence was insufficient
- Cardinality budget: reviewed quarterly against actual series count from backend

---

## 4. Cost Estimate

> **All figures below must be verified against current vendor pricing at the time of decision. Pricing models change. These are order-of-magnitude estimates for architectural reasoning only.**

| Signal | Estimated volume | Retention | Estimated cost driver |
|---|---|---|---|
| Traces | [N] spans/sec at [sampling rate]% kept | [D] days | Volume × retention; verify |
| Metrics | [N] active series | [D] days | Series count × retention; verify |
| Logs | [N] events/sec | [D] days | Volume × retention; verify |

**Sensitivity analysis:**
- Reducing trace sampling rate from [X]% to [Y]% reduces trace cost by approximately [(X-Y)/X × 100]%.
- Reducing metric cardinality from [A] to [B] series reduces metric cost by approximately [(A-B)/A × 100]%.
- Reducing log retention from [D1] to [D2] days reduces log storage cost by approximately [(D1-D2)/D1 × 100]%.

**Gateway sizing:**
- Tail-sampling buffer: [estimated concurrent traces] × [average trace size bytes] × [buffer window minutes] = [N] GB per instance
- Recommended minimum replicas: [N] (verify against load test)

---

## 5. Vendor-Neutrality & Migration Strategy

All application services instrument against the OTel API and SDK, shipping OTLP to the local agent Collector. No service writes directly to a vendor-specific endpoint or imports a vendor-proprietary SDK for telemetry. The vendor lives exclusively in the gateway's exporter configuration.

**What a backend migration looks like:**
1. Add the new backend's exporter to the gateway configuration alongside the existing exporter.
2. Run both exporters in parallel for [N] days; validate data parity (same traces appearing in both, metrics matching, log volumes matching).
3. Update any dashboards, alert rules, or runbook links that reference the old backend's UI.
4. Remove the old exporter from gateway configuration and deploy.
5. Decommission the old backend account/namespace after [retention window] days.

**What does not change:** No service-level code. No SDK changes. No attribute renaming. No team-level action required.

**Multi-homing:** The same pattern supports parallel export to two backends indefinitely — for cost comparison, capability evaluation, or regulatory multi-region requirements.

---

## 6. Gaps & Remediation

| Gap | Impact | Owner | Target date |
|---|---|---|---|
| [Service X not emitting service.version] | Cannot correlate latency change to deploy | [Team] | [Date] |
| [Tail sampling not yet covering service Y] | Head-sampled only; errors may be dropped | [Team] | [Date] |
| [No cardinality enforcement for legacy metrics] | Budget at risk | Platform | [Date] |

---

## 7. Decision Rationale

Each choice in this record is justified by the questions it keeps answerable:

- **Resource contract** → We can always answer "what service emitted this, in what environment, at what version, owned by whom." Without it, orphan telemetry is uninvestigable.
- **Semantic-convention contract** → We can join traces across Team A and Team B using the same attribute name. Without it, cross-service investigation requires knowing each team's naming choices.
- **Two-tier Collector topology** → Agents provide fast local offload and context enrichment; gateways provide stateful tail sampling and central policy. Without the gateway tier, tail sampling is impossible; without the agent tier, every SDK has a direct connection to the backend.
- **Tail-sampling policy** → We keep all errors and all slow traces, which are the traces we investigate under incident conditions. We sample normal traffic to control cost while retaining baseline visibility.
- **Cardinality budgets** → We prevent series explosions before they appear on the bill, rather than discovering them during a cost review.
- **Vendor-neutrality enforcement** → Backend migration is a configuration change, not an engineering project. The constraint (no vendor-specific SDK in app code) costs negligible engineering effort; the benefit is full portability.
```

---

## Pitfalls

**Pitfall 1: No `service.name` discipline — orphan telemetry**

The tell: your backend shows a service named `my-app-test`, `localhost`, `unknown`, or the container image tag instead of a human-meaningful service name. Traces from that service cannot be correlated to anything else, and incident routing is impossible because nobody knows which team owns it.

Fix: add `service.name` validation to your CI pipeline. The linter should fail any deployment that does not explicitly set `service.name` to a value on an approved list. The approved list is maintained by the platform team and is the canonical service registry. Enrichment in the Collector can patch some fields from Kubernetes metadata, but the canonical name must come from the deployment configuration, not from hostname inference.

**Pitfall 2: Letting each team pick attribute names — unjoinable data**

The tell: you write a query joining Team A's traces to Team B's metrics using a shared attribute, and the join returns nothing. You inspect the spans manually and discover Team A uses `http.route`, Team B uses `endpoint`, and Team C uses `request_path`. Three services, three names for the same concept.

Fix: the semantic-convention contract must be enforced, not recommended. The CI linter checks attribute names against the approved dictionary. The gateway's transform processor normalizes known aliases during a transition period, then drops the aliasing rule on a deadline. New services that want to use a non-standard attribute name go through a review process where the platform team either adds it to the contract or explains why the existing convention covers the use case.

**Pitfall 3: Cardinality budgets unenforced — the surprise bill**

The tell: metrics cost doubles in a sprint. Investigation reveals that a new service shipped with a label dimension whose value is a per-request UUID, creating millions of new time series that your backend is now storing and indexing.

Fix: cardinality budgets must be enforced in the pipeline, not just documented. The gateway's filter processor should track active series per service and alert (or hard-drop) when a service approaches its budget. New metric definitions should go through a lightweight review before launch — the review is not bureaucratic overhead; it is the moment where someone looks at the label dimensions and asks "is this cardinality bounded?" If the answer is no, the label moves to a trace attribute.

**Pitfall 4: A single gateway instance — single point of failure**

The tell: your gateway goes down for three minutes during a deploys. Every service loses telemetry for that window. Your on-call dashboard goes blank during an incident. The incident postmortem notes that trace evidence for the causal period is missing.

Fix: the gateway tier is a cluster of at minimum two instances, preferably three or more, behind a load balancer with health checks. Replica count is sized for peak traffic plus one instance failure. Tail-sampling requires trace-ID-aware routing, so the load balancer uses consistent hashing by trace ID, not round-robin. The agents should be configured to retry and buffer briefly on gateway unavailability, so a rolling restart of the gateway does not drop telemetry.

**Pitfall 5: Vendor lock-in via app-level exporters**

The tell: you decide to evaluate a new backend. Your engineers report that migrating requires updating the SDK in every service, because services are currently importing the vendor's proprietary SDK and exporting directly to the vendor's endpoint. The migration is estimated to take a full quarter.

Fix: the architectural constraint — no vendor-specific SDK in application code, OTLP only to the local agent — must be established before the fleet grows, not after. If you are already in a locked-in state, the remediation path is to introduce the Collector as a sidecar that accepts the vendor's native protocol (most have a Collector receiver) and then migrate services to OTLP on their own schedule, while the sidecar translates in the interim. The constraint goes into the platform team's onboarding checklist and is enforced by requiring Collector-based exporting as the approved pattern in architecture review.

**Pitfall 6: Cost numbers stated as fact rather than estimates**

The tell: the decision record says "this architecture will cost $X per month." Six months later, the vendor changes its pricing model, ingestion volume grows faster than expected, and the actual cost is materially different. The document has lost credibility and is no longer consulted.

Fix: all cost figures in the decision record must be marked with a verification callout: "estimated at [date] based on [vendor pricing page or contract]; verify against current pricing before using for budget planning." The model (volume × cardinality × retention) is stable and should be stated plainly. The dollar figures are snapshots that expire. Make this explicit so the document retains authority as a reasoning framework even after the numbers drift.

**Pitfall 7: Governance docs that nobody follows because they aren't enforced in the pipeline**

The tell: the semantic-convention contract exists as a Confluence page. Six months after it was written, you query for `http.route` across the fleet and half the services use a different attribute name. The document was read once during onboarding and never consulted again.

Fix: governance that lives only in documentation is aspirational, not operative. Every rule in the contract must have a corresponding enforcement mechanism: a CI lint check, a Collector processor rule, a required review gate. The document describes the policy and the rationale; the pipeline enforces it automatically so that compliance is the path of least resistance, not a matter of individual discipline. When a new team asks why they can't use the attribute name they prefer, the answer is in the document — and the pipeline already said no before they got to ask.

---

## Terms used

- **Observability** — the property of being able to ask new, unanticipated questions about a system purely from the data it already emits, without shipping new code to investigate.
- **Telemetry** — the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.
- **Signal** — OTel's term for a category of telemetry (logs, metrics, traces) treated as first-class under a shared data model.
- **Resource** — the set of attributes describing the entity that produced telemetry (service.name, environment, version, host), tagged onto every signal.
- **service.name** — the standard resource attribute naming the service that emitted a signal; foundational to fleet-wide correlation.
- **Semantic conventions** — OTel's standardized dictionary of attribute names and span-naming rules so telemetry is consistent across languages, libraries, and vendors.
- **Semantic-convention contract** — a fleet-wide agreement that every team's instrumentation uses the same attribute names so telemetry correlates across services.
- **OpenTelemetry Collector** — a standalone, vendor-neutral pipeline process that receives, processes, and exports telemetry, decoupling apps from backends.
- **Receiver** — the Collector stage that accepts incoming telemetry, natively over OTLP plus other formats.
- **Processor** — the Collector stage that transforms the stream: batching, filtering, redacting, enriching, sampling.
- **Exporter** — the Collector (or SDK) stage that sends telemetry to one or more backends; the seam where backends are swapped or fanned out.
- **OTLP** — the OpenTelemetry Protocol, the native wire protocol for transmitting OTel telemetry between SDKs, Collectors, and backends.
- **Agent (deployment pattern)** — a Collector running close to an application (sidecar or per-host daemon) for fast offload and local context.
- **Gateway (deployment pattern)** — a central Collector tier that receives from agents and does heavy stateful work like tail sampling and org-wide policy.
- **Tail sampling** — buffering a full trace and deciding after completion (keep errors and slow traces, sample boring successes); requires a stateful gateway.
- **Head sampling** — deciding to keep or drop a trace at its start, before the outcome is known; cheap and stateless but blind to errors and outliers.
- **Sampling flag** — the bit in traceparent that propagates the keep/drop decision so all spans of a trace agree.
- **Cardinality** — the number of unique combinations of a metric's attribute values; each combination is a separate stored time series.
- **Cardinality bomb** — a metric label that is unbounded or per-request (user ID, UUID, raw URL) and explodes the series count, cost, and query time.
- **Cardinality budget** — a governed limit on cardinality per signal, enforced by pipeline processors rather than discovered via a bill.
- **Cost model (volume × cardinality × retention)** — the rough drivers of telemetry cost, used to govern and budget an observability practice.
- **Vendor-neutrality** — OTel's property of letting you instrument once against the standard and route telemetry to any backend, enabling migration without re-instrumenting.
- **Decision record** — a written justification of observability architecture choices in terms of which questions stay answerable and what they cost.
- **SLO (Service Level Objective)** — the target value for an SLI over a window (e.g., 99.9% over 30 days).
- **Burn rate** — how fast the error budget is being consumed; the basis for fast-burn and slow-burn alerting.
- **Span** — the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.
- **Span attributes** — key-value pairs on a span describing the work (e.g., http.route, db.statement, http.response.status_code).
- **trace_id** — the identifier shared by every span in one trace, the key that links them into a tree and joins correlated logs.
- **Trace–log correlation** — stamping trace_id and span_id onto every log record so you can pivot from a span to its exact logs and back.
- **Structured logging** — emitting logs as key-value/JSON records with variable data in fields rather than interpolated into a message string, so they are queryable.
- **Context propagation** — serializing context across a network or async boundary so a downstream service continues the same trace instead of starting a new one.
- **Cross-signal investigation** — the workflow of moving from a metric/SLO alert to a trace to correlated logs to reach root cause.

---

## Going deeper

**Read:**

- The OTel specification's resource semantic conventions — the authoritative list of standard resource attributes. Reading the spec directly, rather than a blog post, is how you know which attributes are stable versus experimental.
- The OpenTelemetry Collector contrib repository's processor and exporter documentation — specifically the `tail_sampling`, `filter`, `transform`, `k8sattributes`, and `loadbalancingexporter` components. Each has configuration reference docs that make the topology design concrete.
- Your chosen backend's documentation on cardinality limits, series pricing, and retention pricing. These change; bookmark the pricing pages, not articles that quote them.

**Practice:**

- Write the resource/semantic-convention contract for a real or hypothetical fleet of five services. Before you write a single attribute name, ask: what incident question does this field answer, and what would happen if two teams used different names for it?
- Sketch a two-tier Collector topology on paper, labeling each arrow with what it carries and each box with what decisions it makes. Then identify: where does tail sampling live, and why can't it live at the agent tier?
- Take a metric from a system you operate. Enumerate all its label dimensions. For each dimension, classify it as bounded, effectively bounded, or unbounded. Propose what to do with the unbounded ones.
- Estimate the cost impact of halving your trace sampling rate. Then estimate the cost impact of quartering your metric cardinality. Which lever has more effect in your system? The answer shapes your governance priorities.

**Bridge to rung 10 (capstone synthesis):**

This is the capstone. There is no rung 11.

The bridge from here goes back to the rubric. Mastery at this level is not a permanent state — it is a practice that needs to be re-evaluated as the fleet changes. A year from now, your traffic has doubled, two new service tiers have been added, the vendor you selected has changed its pricing model, and three teams have joined who weren't part of the original contract discussion. Run the rubric again. Not as a test, but as a diagnostic: which rungs does the current architecture still honor, and which have drifted?

The arc from rung 1 to rung 10 is the arc from "why does observability exist" to "how do you govern it at scale." Completing that arc doesn't mean the work is done. It means you now have the vocabulary to keep doing the work as the system — and the organization — evolves around you.

The final question every master-level practitioner carries: does the telemetry we have today let us answer the questions we haven't thought to ask yet? That is the definition of observability from rung 1, still true at rung 10, now applied to the entire organization's telemetry estate.
