# API Management: Tools

> The staff engineer's instrument panel for running a fleet of APIs as a governed product — the gateway console, the observability stack, the rate-limit store, and the spec that feeds them all — and, more importantly, knowing which one to reach for when the pager goes off.

API management is fundamentally about **topology and flow**: where requests enter, what they pass through, who owns each config, and how state moves over time. Your tools are the lenses that make that flow visible and controllable. The tutorial teaches you to open each one; this teaches you what question each one actually answers, the one move that earns its keep, and — most important — the blind spot that will burn you if you trust it past where it can see.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| Gateway admin / config (Kong, Apigee, AWS API Gateway, Envoy) | "What policy is *actually* enforced at the door right now, and in what order?" | Route not matching, a policy firing (or not) unexpectedly, verifying the pipeline order |
| Metrics + dashboards (RED: Rate/Errors/Duration) | "Is something wrong, how much, and since when?" | First glance every incident; alerting; capacity trends; canary health |
| Distributed tracing (OpenTelemetry) | "Where in the gateway→service→DB path did the time or the failure go?" | Latency spikes, a slow endpoint, a failure that crosses service boundaries |
| Structured logs + correlation ID | "What exactly happened to *this one request*?" | Reproducing one customer's failure; the exact validation/auth reason for a reject |
| Rate-limit store (Redis) | "What does the shared counter say for this client key right now?" | 429s that shouldn't happen, quota drift across instances, tiering bugs |
| OpenAPI/AsyncAPI spec + linter | "What is the contract we promised, and does the change break it?" | Every version change; contract-test gate; drift between docs and behavior |
| Contract test / schema diff (CI) | "Is this deploy about to break a live consumer?" | Pre-merge gate on any schema change; the breaking-vs-non-breaking decision |
| API analytics (usage by consumer/endpoint) | "*Who* is calling *what*, how often?" | Deprecation migration tracking, capacity planning, billing, abuse patterns |
| Load / throughput tester | "What happens at 2×, 5×, 10× traffic, and where does it fold?" | Before a launch; validating rate limits and circuit breakers under real pressure |
| curl / Chrome DevTools → Network | "What headers and status did the door actually add and return?" | Fast manual probe of the real request/response, correlation IDs, `RateLimit-*` headers |
| API catalog / registry | "Does this API already exist, who owns it, and what depends on it?" | Impact analysis before a change; discovery; governance |

## Core tools, deeply

### The gateway admin / config plane

**What it is.** The control plane for your ingress — the registry of routes, the policy definitions (auth, rate-limit, transforms), and the health of the data-plane proxy that enforces them. This is where the request pipeline from [Gateway architecture](./lessons/L02-gateway-architecture.md) is *declared*: TLS terminate → route → authenticate → authorize → rate-limit → transform → proxy → transform response → log.

**How a staff engineer actually uses it.** Not to click policies on and off — to answer "what is *really* enforced, in what *order*, right now?" The dangerous gap in every gateway is between the config you *think* is live and the config actually running the hot path. So the staff move is to read the effective config as data, not to trust the UI's summary. In the L02 PoC this is the `GET /rules` endpoint: the enforced policy *exposed as data* so a human or a CI job can diff intended against actual. When a reject is mysterious, you go straight to the ordered pipeline and ask which gate fired first — because order is behavior. Rate-limiting declared *before* auth is not a cosmetic mistake; it lets an anonymous flood eat a real client's quota.

**Power move.** Treat the gateway config as version-controlled artifact and diff the *effective* running policy against the committed source on every deploy. Drift between them is the root cause of a whole genre of "but we didn't change anything" incidents.

**Blind spot.** The gateway sees every request cross the door but knows almost nothing about *why the upstream failed*. It reports the status the service returned; it cannot tell you the service's internal cause. A wall of 502s at the gateway is a symptom whose cause lives one hop deeper — the gateway will happily point you at itself when the fault is entirely downstream.

### The observability stack — the three pillars, used as a sequence

**What it is.** Metrics (aggregate trends), logs (discrete events), traces (one request across all hops) — each blind exactly where the others see, per [Observability & analytics](./lessons/L06-observability-analytics.md).

**How a staff engineer actually uses it.** Not as three separate dashboards you stare at hopefully, but as an ordered pipeline: **an alert fires (metric) → you open the trace → the trace points at the slow or failing hop → you read that hop's log line → root cause.** The amateur pattern is to jump straight into log grep and drown. The staff pattern is to let the cheap aggregate tell you *that* something is wrong and *roughly where*, let the trace tell you *which hop*, and only then spend attention on the expensive discrete detail. On the metrics themselves, you read the **RED** trio — Rate, Errors, Duration — and you read Duration as **p95/p99, never the mean**, because the mean launders the tail where your worst-served users actually live.

**Power move.** Alert on the *symptom the user feels* (p99 latency, error rate on the critical path against its SLO), not on causes (CPU, memory). Cause-based alerts page you for things that don't matter and stay quiet for things that do; symptom-based alerts tied to an error budget page you exactly when a human should care.

**Blind spot.** Metrics are aggregates — they will tell you 2% of requests are failing and cheerfully hide *which* 2%. If one enterprise customer is getting 100% errors while everyone else is fine, the blended error rate barely twitches. Aggregates conceal per-consumer catastrophes; that's why analytics keyed by consumer (below) exists as a separate lens.

### The correlation ID and structured logs

**What it is.** The unique ID the gateway stamps on every incoming request and propagates downstream in a header, so every log line and every trace span for that request carries the same ID. Logs are the discrete, timestamped record of what happened in one event.

**How a staff engineer actually uses it.** As the join key that turns "grep-and-pray across five services" into a single search. When a customer says "my 3:47pm request failed," you don't hunt — you get the correlation ID (from their response headers, your access log, or the trace) and pull *every* record across *every* hop with one query. The whole value of structured (not free-text) logs is that they're queryable by field: filter to `client_id`, `route`, `status`, and the reason field jumps out. Free-text logs force a regex archaeology dig; structured logs answer questions.

**Power move.** Return the correlation ID *to the client* in a response header. Then a customer's bug report arrives with the exact ID attached, and your triage time collapses from "reproduce it" to "look it up."

**Blind spot.** Logs are only as good as what you thought to log *before* the incident, and they're expensive at volume so you can't log everything. The failure you're chasing is disproportionately the one nobody instrumented — and you cannot retroactively add a log line to a request that already happened. Logs answer questions you anticipated, not the one you didn't.

### The rate-limit store (Redis)

**What it is.** The shared counter behind distributed rate limiting — canonically a Redis sorted set per client key (score = timestamp, member = nonce), pruned and counted in one pipelined round trip. See [Rate limiting & quotas](./lessons/L04-rate-limiting-quotas.md).

**How a staff engineer actually uses it.** As the source of truth when 429s don't add up. The classic bug is a per-instance in-memory counter behind a load balancer: five gateway instances each allow the full limit, so a client silently gets 5× its quota — or, inversely, a key-derivation mismatch splits one client across keys and throttles them early. When the numbers are wrong, you inspect the *actual key* the store is counting under and confirm every instance is reading and writing the same shared key. You also decide its failure posture deliberately: this stage **fails open** (serve briefly unmetered) rather than take the whole API down because Redis blipped — while auth next door **fails closed**.

**Power move.** Make the throttle response *legible*: `429` + `Retry-After` + the `RateLimit-Limit`/`RateLimit-Remaining`/`RateLimit-Reset` headers, so a well-behaved client self-throttles *before* you have to reject it. An API that drops requests without these headers forces every client to guess and turns a fair-use limit into a support ticket.

**Blind spot.** The store tells you the count; it cannot tell you whether the *limit* is right. A perfectly functioning rate limiter set to the wrong threshold looks identical to a broken one from the outside — legitimate traffic getting 429s. The store confirms enforcement is working; only analytics and the business context tell you the number was wrong.

### The spec, the linter, and the contract test

**What it is.** The OpenAPI/AsyncAPI file as the *single source of truth*, plus the CI gate that diffs a proposed schema against the published one. From [Developer portal & catalog](./lessons/L07-developer-portal-catalog.md) and [Versioning & deprecation](./lessons/L05-versioning-deprecation.md).

**How a staff engineer actually uses it.** As the governance gate, not documentation. The spec is what generates the docs, the try-it console, the SDKs, the mock server, *and the gateway's request-validation config* — so the whole class of "docs say one thing, API does another" drift is designed out. The contract test is where you make the **breaking-vs-non-breaking** call mechanical: removing a field, renaming one, narrowing a type, adding a *required* request field, or tightening validation all break consumers; adding an *optional* field, a new endpoint, or widening a type are safe. The test encodes those rules and blocks the deploy when a breaking change appears.

**Power move.** Design-first for anything public or partner-facing: write and review the spec *before* the code, because the contract review *is* the governance conversation, and it's a hundred times cheaper to move a field in YAML than after three integrators shipped against it.

**Blind spot.** The spec describes the *shape* of the contract, not its *semantics*. It cannot tell you that `status: "active"` now means something subtly different than it did last quarter, or that a field is populated less reliably than before. Schema-compatible, meaning-incompatible changes sail straight through a contract test — the nastiest deprecation bugs are the ones the linter blesses.

## Choosing under pressure

The wrong first tool costs you the first ten minutes of an incident. Match the tool to the situation:

- **"Error rate just spiked."** Metrics first (confirm scope and start time and whether it tracks a deploy), then a *trace* of a failing request to find the hop, then that hop's *logs* for the cause. Do not open logs first — you'll drown in volume before you know where to look.
- **"This one customer says it's broken, but the dashboard looks fine."** Skip aggregate metrics — they're averaging the problem away. Go to **API analytics filtered to that consumer**, or grab their correlation ID and pull the trace + logs directly. Per-consumer catastrophes hide inside healthy blended numbers.
- **"429s are firing when they shouldn't."** The rate-limit **store** first — inspect the actual key and count, and confirm all gateway instances share it — *before* you touch the algorithm or the limit. Most surprise-429 bugs are keying or per-instance-counter bugs, not the threshold.
- **"We're about to ship a schema change."** The **contract test / schema diff** first, in CI, before merge — not after deploy when a consumer's already broken. If it's a breaking change, the tool's job is to *stop* you and route you to a new version boundary.
- **"A downstream dependency is flapping."** Metrics to confirm the blast radius, then the gateway/mesh **circuit-breaker state** — is it open, and is it protecting callers or masking the outage? See [Traffic management & resilience](./lessons/L08-traffic-management-resilience.md).

## Setup that pays rent

The staff move is that **the incident is not the time to add logging.** Everything below is configured *before* you need it, because each one is worthless if it's introduced after the fire starts:

- **Correlation IDs, stamped at the gateway and propagated everywhere, from day one.** Retrofitting a trace ID across ten services mid-incident is impossible; the requests you most need to trace already happened without one. This is the single highest-leverage thing to instrument early.
- **RED metrics on every route, with alerts tied to SLOs, not to raw thresholds.** Define the SLI (fraction of requests under your latency target), the SLO (the number over a window), and the **error budget** *before* launch — so "is this bad enough to page someone" is a settled question, not a 3am judgment call.
- **The `/rules` and `/health` endpoints** (or their equivalents): enforced policy exposed as data so you can diff intended vs actual, and a health signal that returns `503` when a critical dependency is down — the exact signal a load balancer uses to pull an unhealthy instance from rotation.
- **The contract test wired into CI as a *blocking* gate.** A schema diff that only warns is theater; it has to be able to fail the build, or the first breaking change ships the day everyone's in a hurry.
- **API analytics keyed by consumer, always on.** You cannot reconstruct "who was calling v1 before we removed it" after the fact. Migration tracking, capacity planning, and abuse detection all depend on usage data you were already collecting — the gateway is the one place every request passes through, so it's the one place that can produce it for free if you turn it on early.
- **The rate-limit response headers (`Retry-After`, `RateLimit-*`)** and a deliberate **fail-open/fail-closed posture per stage**, decided and documented up front — because "what happens when Redis is down" is a question you want answered by design, not discovered in production.

## See also

- [Debugging at Staff Level](./debug.md) — the playbook for when these instruments show something wrong
- [API Management — the full course](./high-level-lesson.md) — the eight-level lifecycle map and glossary (this folder's overview and concept index)
- [L02 — Gateway architecture](./lessons/L02-gateway-architecture.md) · [L04 — Rate limiting & quotas](./lessons/L04-rate-limiting-quotas.md) · [L06 — Observability & analytics](./lessons/L06-observability-analytics.md)
- [slos-and-alerting](../slos-and-alerting/_index.md) — going deeper on SLIs, SLOs, and error budgets
- [opentelemetry](../opentelemetry/_index.md) — the tracing standard behind the correlation-ID workflow
- [resilience-failure-handling](../resilience-failure-handling/_index.md) — the resilience quartet in depth
