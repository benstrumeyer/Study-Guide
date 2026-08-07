# API Design & Management — Concepts

The route up. Eight rungs, one per lesson, each naming a concept **Cluster** and giving a concrete **Handle** — a small deliverable that forces the thinking rather than letting you nod along. Work them in order.

The throughline: **an API is a product you run, not a thing you ship.** Designing the contract is the blueprint; management is the twenty years afterward with tenants inside. The single structure that makes management tractable is the **control plane / data plane split** — a slowly-changing registry of routes, policies and specs that configures a fast per-request proxy — and almost every rung below is either something the control plane holds or something the data plane enforces.

```mermaid
flowchart TD
  R1["Rung 1<br/>Lifecycle and the control/data plane split"] --> R2["Rung 2<br/>Gateway pipeline"]
  R2 --> R3["Rung 3<br/>AuthN and AuthZ at the edge"]
  R3 --> R4["Rung 4<br/>Rate limiting and quotas"]
  R4 --> R5["Rung 5<br/>Versioning and deprecation"]
  R5 --> R6["Rung 6<br/>Observability and analytics"]
  R6 --> R7["Rung 7<br/>Portal and catalog"]
  R7 --> R8["Rung 8<br/>Traffic management and resilience"]
  R3 -.identity precedes counting.-> R4
  R6 -.analytics reveal remaining consumers.-> R5
  R6 -.canary ramps need metrics.-> R8
```

Why this order and not another: rungs 1 and 2 build the *place* where everything else happens — you cannot enforce a policy until you know where policy is enforced. Rungs 3 and 4 are the two gates that must run in that order, because a per-client quota is meaningless without a client identity. Rung 5 is the first rung about *time* rather than a single request, and it is the first that genuinely needs the earlier machinery. Rung 6 is deliberately placed after versioning even though it feels foundational, because observability's management payoff — knowing who still calls the old version — only becomes urgent once you're versioning. Rung 7 turns the whole thing into a product surface. Rung 8 is last because progressive delivery and auto-rollback are unbuildable without the metrics of rung 6 and the routing of rung 2, and its retry policy is only safe on top of design guarantees you already hold.

---

## Rung 1 — API Lifecycle Overview

**Cluster: An API as a product with a life, and the two planes that run it**
→ [L01](./lessons/L01-api-lifecycle-overview.md)

Six stages — design, publish, secure, observe, version, deprecate — and they form a **loop**, not a line, because cutting a new version re-enters design and production usage feeds back into the contract. Design is the blueprint and is covered in the sibling design course; management picks up at the moment that contract meets real consumers.

```mermaid
flowchart LR
  D["Design: shape the contract"] --> P["Publish: make it findable"]
  P --> S["Secure: guard the door"]
  S --> O["Observe: watch it run"]
  O --> V["Version: evolve safely"]
  V --> Dep["Deprecate: retire on a runway"]
  V -.new contract.-> D
  O -.usage feedback.-> D
```

Underneath all six sits the structural idea the rest of the guide leans on: the **control plane** — route registry, policies, published specs, changed rarely by humans or CI — *configures* the **data plane**, the gateway proxy on the hot path. That split is why a rate-limit policy can change without redeploying the proxy, and why the proxy stays fast by never running management logic inline. It is also an org-design answer: platform teams own the control plane, service teams own their routes and specs and SLOs, security owns the policy the gateway enforces. The gateway is the one place all three responsibilities physically meet.

**Handle:** Take one endpoint you own and write a one-page lifecycle map for it. For each of the six stages, name what exists today, what doesn't, and *which team* would own it. Then classify every artifact you listed as control plane or data plane.

---

## Rung 2 — Gateway Architecture

**Cluster: One door, one ordered pipeline**
→ [L02](./lessons/L02-gateway-architecture.md)

A gateway is a reverse proxy running an ordered pipeline, so auth, rate-limiting and logging happen once at the door instead of N times inside N services. The order is not arbitrary — it is a security-and-efficiency gradient: reject the cheapest-to-reject, most-dangerous requests first, and only spend a backend call on what survives every gate.

```mermaid
flowchart TD
  C[Client] --> T["1. Terminate TLS"]
  T --> R["2. Match route"]
  R --> AN["3. Authenticate"]
  AN -->|fail| E401["401"]
  AN --> AZ["4. Authorize"]
  AZ -->|fail| E403["403"]
  AZ --> RL["5. Rate limit / quota"]
  RL -->|fail| E429["429"]
  RL --> TxR["6. Transform request"]
  TxR --> U["7. Proxy to upstream"]
  U --> TxS["8. Transform response"]
  TxS --> Log["9. Log / meter"]
```

Three orderings carry the whole argument: authenticate *before* rate-limiting, because per-client quotas need an identity — flip them and an anonymous flood eats a real client's quota; rate-limit *before* proxying, because shielding the upstream is the entire point; log *last*, so the record holds the real status code and latency instead of a guess.

Two shape decisions live here. **Traffic taxonomy**: north-south traffic crosses a trust boundary and is guarded by one central gateway; east-west service-to-service traffic at scale is governed by a service mesh — the same pipeline concepts applied as a sidecar proxy beside every instance. One lobby versus a guard on every floor. And **fail-open versus fail-closed is per stage, not global**: auth fails closed because you never admit unauthenticated traffic just because a dependency blipped, while the quota stage fails open because serving briefly unmetered beats taking the API down.

**Handle:** Implement (or read closely) a gateway route that runs the nine stages in order, then deliberately break it: move the rate-limit check before authentication and describe concretely what an anonymous flood now does to a paying client's quota. Then write your fail-open/fail-closed policy stage by stage, with a one-line justification each.

---

## Rung 3 — AuthN & AuthZ at the Edge

**Cluster: Identity is not permission**
→ [L03](./lessons/L03-authn-authz-at-the-edge.md)

Authentication proves *who is calling*; authorization decides *what they may do*. A valid token is identity, not permission, and conflating the two is the classic edge-security bug — the one where a logged-in user reads someone else's record because the code asked "are you authenticated?" and forgot "are you authorized for *this* row?" The status codes carry the distinction: 401 is "I don't know who you are," 403 is "I know and you're not allowed."

The credential mechanisms run weakest to strongest — a static API key, then an OAuth2/JWT signed token carrying identity and scopes and expiry, then a capability token, then mTLS where both sides present certificates. JWT validation at the gateway is **four checks**, each stopping a specific attack: signature (forged tokens), `exp` (replay of old tokens), `aud` (a token stolen from one service replayed at another), `iss` (a rogue issuer). The `aud` check is the skipped one, and skipping it is what turns a leak anywhere into a leak everywhere. The validation strategy is a genuine tradeoff — local verification is one CPU check and scales trivially but can't revoke instantly; introspection revokes instantly but puts a network hop on every request; the common middle ground is local verify plus short expiry plus a revocation list for emergencies.

Capability tokens deserve their own beat because they invert the model. Instead of "here's who I am, go check a permissions table," the token *is* the authority — an unforgeable grant to one action on one resource, with nothing beyond it.

```mermaid
flowchart LR
  Auth["Auth service"] -->|"mints token scoped to one room only"| Client
  Client -->|token| GW[Gateway]
  GW -->|"token authorizes this room"| R42["Room 42 stream"]
  GW -.token cannot reach.-x R43["Room 43 stream"]
```

That is how the **confused-deputy problem** gets sidestepped: a privileged middleman can't be tricked into misusing authority it was never handed. Even a fully compromised client can't reach the other room. Contrast a broad scope covering every session, where one leak exposes all of them. Meanwhile, edge authorization stays *coarse* — the gateway does the cheap scope gate, and fine-grained "is this yours?" checks stay in the service that owns the data.

**Handle:** Probe each of the four JWT checks in isolation against a real endpoint — send an expired token, a wrong-audience token, a token from an untrusted issuer, and a valid token missing the required scope — and record the exact status code each produces. Then take one broad-scope grant in your system and redesign it as a capability narrowed to a single resource.

---

## Rung 4 — Rate Limiting & Quotas

**Cluster: Two time horizons, one counting machine**
→ [L04](./lessons/L04-rate-limiting-quotas.md)

Rate limiting protects in the short term ("no more than 10 per second"); quotas govern the long term ("100k per month"). Same machinery, different horizon and different purpose — one shields the system from bursts, the other serves fairness, capacity planning and monetization. This rung sits after authentication for the reason rung 2 already established: you must know *who* before you can count *their* requests.

Four canonical algorithms, each fixing the previous one's flaw. Fixed window counts per clock-minute and has the boundary-burst hole — 100 requests at the end of one window plus 100 at the start of the next is 200 in two seconds, technically compliant. Sliding window looks back exactly N seconds from now, so there's no boundary to game. Token bucket refills a pool at a fixed rate and is deliberately **burst-friendly**: idle time banks capacity. Leaky bucket drains a queue at a constant rate, smoothing output to protect a fragile upstream. The picking rule follows from the requirement, not from habit.

The scaling trap is distributed enforcement: three gateway instances each holding an in-memory counter of 10/s let a client do 30/s while every instance believes it's enforcing the limit. The fix is one shared store — canonically a Redis sorted set per client, score being a timestamp and member a per-request nonce, with prune, insert and count pipelined into a single round trip.

And the **response contract matters as much as the algorithm**: `429` plus `Retry-After` plus the limit/remaining/reset headers let a well-behaved client self-throttle *before* it gets rejected. An API that drops requests silently forces every client to guess and retry blindly, which makes overload worse. Tiering is where this meets the business — the same sliding window, keyed by the plan looked up from the control-plane registry.

**Handle:** Implement a sliding-window limiter backed by a shared store, then flood it past its limit and watch the window drain and refill in the store itself. Emit the full header set on the rejection. Finally, run two instances behind a splitter and prove the shared counter holds the total limit rather than multiplying it.

---

## Rung 5 — Versioning & Deprecation

**Cluster: You cannot un-ship a contract**
→ [L05](./lessons/L05-versioning-deprecation.md)

Once a client reads a field, its shape is a promise. Evolution therefore means running old and new side by side behind a version boundary and retiring the old on a *dated, posted* runway. Every version walks the same state machine, and management is largely the discipline of moving versions through it deliberately rather than letting them drift.

```mermaid
stateDiagram-v2
  [*] --> Preview: publish
  Preview --> Active: promote to GA
  Active --> Deprecated: announce successor
  Deprecated --> Sunset: date arrives
  Sunset --> [*]: removed
```

Three ways to express the boundary — URL prefix, a version header, content negotiation — and through the management lens the question is how easily the gateway routes on each. URL prefix usually wins operationally because the router matches on path without parsing anything, even though a purist objects that a URL should identify a resource rather than a representation.

Underneath any boundary sits the **translation layer**, the thing that stops "we versioned" from rotting into "we run two databases": each version's shape maps through an adapter to one canonical model over one store, and reads run the mapping in reverse. What makes this survivable is knowing breaking versus non-breaking cold — removing or renaming a field, narrowing a type, adding a required input, tightening validation, or changing an error code's meaning all break; adding optional fields, new endpoints, widened types and optional query params are safe in place. A contract test in CI diffs the proposed schema against the published one and blocks the deploy when a breaking rule matches.

Deprecation becomes **machine-actionable** through headers on every deprecated response: when it was deprecated, when it stops responding, and a link to the successor version. That turns "someday" into a runway a consumer's own tooling can act on. The last piece is consumer migration tracking — which is exactly why the next rung exists.

**Handle:** Pick a change you want to make to a live endpoint and classify it against the breaking rules. If it breaks, write the full sunset plan: the boundary you'd use, the adapter mapping both shapes to one canonical model, the three deprecation headers with real dates, and the evidence you'd require before removal.

---

## Rung 6 — Observability & Analytics

**Cluster: You cannot manage what you cannot see**
→ [L06](./lessons/L06-observability-analytics.md)

Three pillars, three different questions. **Metrics** are cheap aggregate numbers over time and answer *how much / how often* — but are blind to any single request's story. **Logs** are discrete timestamped events answering *what happened here* — full detail, expensive at volume, no trend view. **Traces** follow one request across every hop and answer *where the time went* — the only view that spans services. Each is useless for the others' job, which is why the debugging loop uses them in sequence: an alert fires on a metric, you open the trace for a failing request and it points at the guilty hop, you read that hop's log line and find the root cause.

For a request-driven API the metric shortlist is **RED** — rate, errors, and duration as a *distribution*, never a mean. A 50ms mean with a 3s p99 means one user in a hundred is having a terrible time and your dashboard is hiding them.

The glue that makes cross-hop debugging possible is a **correlation ID** stamped at the gateway and propagated downstream, so every log line and span carries it and one search returns the whole request. Without it, debugging is grep-and-pray. Distributed tracing formalizes this: each hop emits a span sharing the trace ID, and the spans assemble into a waterfall where the hop that ate the latency is obvious at a glance.

The management layer adds a distinction pure operators miss: **API analytics** are business-facing — which consumers call which endpoints how often, feeding capacity planning, deprecation tracking, usage-based billing and product decisions — while **operational monitoring** is health-facing: error rates, latency, saturation, alerts, incident response. The gateway produces both for free, because every request already passes through it. Finally, SLIs, SLOs and an **error budget** turn all of it into a contract: spend the budget deliberately on risky changes while it holds, freeze when it's exhausted, and reliability becomes a number a team manages rather than a vibe.

**Handle:** Take one slow or flaky path and debug it in the prescribed order — find the metric that should have alerted, pull a trace for a bad request and identify the hop, then read that hop's log line. If any step is impossible, that's your gap: add the correlation ID, the p99 panel, or the structured log field, then define one SLO and its error budget for the path.

---

## Rung 7 — Developer Portal & Catalog

**Cluster: An API nobody can find is functionally unshipped**
→ [L07](./lessons/L07-developer-portal-catalog.md)

The load-bearing idea is **the spec as single source of truth**. One OpenAPI file for REST, or AsyncAPI for event and streaming surfaces, describes every path, parameter and response shape — and everything else regenerates from it: reference docs, the try-it console, typed client SDKs, a mock server consumers can build against before you're finished, the gateway's request-validation config, and the CI contract lint. Change the spec once and every artifact follows.

```mermaid
flowchart TD
  Spec["OpenAPI / AsyncAPI spec: the one source of truth"]
  Spec --> Docs["Reference docs"]
  Spec --> Console["Try-it console"]
  Spec --> SDK["Generated client SDKs"]
  Spec --> Mock["Mock server"]
  Spec --> GW["Gateway route + request validation"]
  Spec --> Lint["CI contract lint"]
```

The payoff is **no drift**. The single most trust-destroying API defect is documentation that says one thing while the API does another, and generating the docs from the same spec the gateway validates against makes that defect structurally impossible rather than merely discouraged.

This forces a workflow choice. **Design-first** writes the spec before any code and reviews the contract with consumers — best for public and partner APIs, because the contract review *is* the governance gate where breaking changes get caught before code exists. **Code-first** generates the spec from annotated code and is faster for internal APIs where you own both ends and the contract isn't a negotiated commitment.

Portal and catalog are twins with different jobs. The **portal** is consumer-facing — docs, console, self-serve keys, onboarding guides — and optimizes time-to-first-successful-call; it is the storefront. The **catalog** is governance-facing — a searchable inventory of every API with owner, version state, SLOs, dependencies and spec — and answers "does an API for this already exist?" (killing duplicate builds) and "what breaks if I change this?" (impact analysis). Onboarding itself is a funnel you can measure step by step, and the north-star metric is time-to-first-successful-call.

**Handle:** Take one endpoint and generate at least three artifacts from its single spec file — docs, a mock server, and either a typed client or the gateway's validation config. Then register it in a catalog entry with owner, version state and SLO, and time yourself going from "cold developer landing on the docs" to a first successful call. Whatever step ate the most time is the one to fix.

---

## Rung 8 — Traffic Management & Resilience

**Cluster: Roll out change safely, survive failure gracefully**
→ [L08](./lessons/L08-traffic-management-resilience.md)

Two jobs the gateway is uniquely positioned to do, and both are traffic-shaping problems. **Progressive delivery** means never flipping all traffic to new code at once: a canary routes a small slice to the new version while watching its error and latency, ramping only if the metrics hold and auto-rolling-back the moment they don't; blue-green keeps two full environments and flips all traffic at once but can flip back instantly; feature flags decouple deploy from release entirely, shipping code dark and enabling it per cohort with no redeploy.

The **resilience quartet** works as a set, not a menu. A **timeout** caps how long you wait, because without one a single slow upstream hangs every caller and the hang cascades. **Retry with backoff and jitter** handles transient failures — the jitter matters because without it every failed client retries in lockstep and the synchronized herd re-crushes the recovering service. A **circuit breaker** stops calling a dead dependency after N consecutive failures so callers fail fast instead of piling up. A **bulkhead** isolates resource pools per dependency so one saturated dependency can't drain the pool everything else needs. The breaker is the centerpiece and is a small state machine worth being able to write from memory.

```mermaid
stateDiagram-v2
  Closed --> Open: failures exceed threshold
  Open --> HalfOpen: cooldown elapsed
  HalfOpen --> Closed: probe request succeeds
  HalfOpen --> Open: probe request fails
```

When demand genuinely exceeds capacity, the honest responses are **load shedding** — deliberately dropping the lowest-value traffic so 80% of users are served well instead of 100% badly — and **graceful degradation**, serving a cached or partial result rather than an error page.

And the thread back to design closes the loop the guide opened with: retries are only safe when the operation is idempotent. Auto-retrying a bare write can double-charge or double-create, so the resilience layer and the idempotency-key pattern are the same conversation — you can only turn on aggressive retries once the operations underneath are safe to repeat.

**Handle:** Harden one write path with all four resilience mechanisms and verify each independently: force a slow dependency and confirm the timeout fires, kill it entirely and watch the breaker go open then half-open then closed, and confirm your retries ride an idempotency guarantee by replaying the same request and checking nothing duplicated. Then canary a change behind a metric you'd actually roll back on, and name the traffic you'd shed first under overload.

---

## Where to go next

- [Rubric](./rubric.md) — rate yourself level by level against the same eight rungs, with the honest signal for each stuck point.
- [High-level lesson](./high-level-lesson.md) — the whole arc in one continuous read.
- [Tools](./tools.md) — the concrete tooling behind each rung.
- [Debug](./debug.md) — failure symptoms and how to chase them down.
