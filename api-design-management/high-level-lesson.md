# API Management — the full course

API *design* shapes the contract: which nouns exist, which verbs act on them, what every outcome looks like. API *management* is everything that happens to that contract once it's real and other people depend on it — publishing it so they can find it, securing it at the front door, protecting it from abuse, evolving it without breaking anyone, watching it in production, and eventually retiring it on a schedule instead of by surprise. Design is the blueprint; management is running the building for years with tenants inside. This course builds that discipline in eight levels, each anchored to the lifecycle stage it governs, and each carried by diagrams because management is fundamentally about *topology and flow* — where requests enter, what they pass through, who owns which piece, and how state moves over time.

This folder is the operational sibling of the `api-design` course. Design taught you to build a correct endpoint; this teaches you to run a fleet of them as a governed product. If you did the design course, Level 9 there (the gateway PoC) is the seed that this whole course grows out of.

**How to use this lesson.** Read top to bottom once for the lifecycle arc — the levels follow a request's journey and an API's life, so each builds on the last. Every level has a diagram (Mermaid first, ASCII fallback beneath) plus prose that fully stands on its own, so nothing is lost if you're listening rather than looking. Then treat it as a reference: open the matching leaf file (`L0N-*.md`) for the deep dive on any single stage.

## The 8-Level Map

| Level | Topic | Lifecycle stage | Leaf |
|---|---|---|---|
| 1 | API lifecycle overview | The whole loop: design → publish → secure → observe → version → deprecate | [L01](L01-api-lifecycle-overview.md) |
| 2 | Gateway architecture | The single ingress choke point and its request pipeline | [L02](L02-gateway-architecture.md) |
| 3 | AuthN & AuthZ at the edge | Proving who's calling and what they may do — keys, OAuth2/JWT, capability tokens, mTLS | [L03](L03-authn-authz-at-the-edge.md) |
| 4 | Rate limiting & quotas | Protecting the system from overload and abuse — token bucket, sliding window, tiering | [L04](L04-rate-limiting-quotas.md) |
| 5 | Versioning & deprecation | Evolving a live contract and retiring old ones on a runway | [L05](L05-versioning-deprecation.md) |
| 6 | Observability & analytics | Seeing what the API is doing — metrics, logs, traces, SLOs at the API layer | [L06](L06-observability-analytics.md) |
| 7 | Developer portal & catalog | Making the API discoverable and self-serve — spec as source of truth | [L07](L07-developer-portal-catalog.md) |
| 8 | Traffic management & resilience | Safe rollout and graceful failure — canary, circuit breakers, retries, backpressure | [L08](L08-traffic-management-resilience.md) |

---

## Level 1 — API lifecycle overview

**Concepts:** the API-as-product mindset; the six lifecycle stages (design, publish, secure, observe, version, deprecate) as a loop rather than a line; the control plane vs data plane split; who owns each stage.

**Teaching.** The single mental shift that separates management from design is treating an API as a **product with a lifecycle**, not a feature you ship once. A product has a launch, a growing user base you don't control, a support burden, versions, and eventually a sunset. Every management practice in this course is one stage of that lifecycle.

The stages form a loop, not a straight line, because you re-enter *design* every time you version:

```mermaid
flowchart LR
  D[Design] --> P[Publish]
  P --> S[Secure]
  S --> O[Observe]
  O --> V[Version]
  V --> Dep[Deprecate]
  V -.new contract.-> D
  O -.feedback.-> D
```

```
  Design --> Publish --> Secure --> Observe --> Version --> Deprecate
    ^                                  |            |
    |------------- feedback -----------|            |
    |------------- new contract --------------------|
```

A second structural idea that runs through the whole course is the **control plane vs data plane** split. The *data plane* is the hot path — the gateway proxying live requests to services, millions of times a second, where latency is everything. The *control plane* is the management brain — the registry of routes, the policy definitions, the rate-limit configs, the published specs — updated rarely, by humans or CI. Every management platform (Kong, Apigee, AWS API Gateway, Envoy/Istio) is architecturally a control plane that *configures* a fast data plane. Keeping them separate is why you can change a rate-limit policy without redeploying the proxy, and why the proxy stays fast by never doing management logic inline.

Ownership matters because "API management" at staff level is partly an org-design answer: platform/infra teams typically own the gateway and portal (the control plane), individual service teams own their routes and specs, and security owns the auth policy — the gateway is where those three responsibilities meet at one enforced choke point.

**Prove it:** Draw your own product's request path end to end — client → DNS → gateway → auth → rate limit → service → database — and for each hop, name which lifecycle stage governs it and which team owns the config. If you can't name the owner, you've found a governance gap.

---

## Level 2 — Gateway architecture

**Concepts:** the gateway as reverse-proxy ingress; the ordered request pipeline (terminate TLS → route → authenticate → authorize → rate-limit → transform → proxy → transform response → log); north-south vs east-west traffic; the sidecar/service-mesh variant; fail-open vs fail-closed per stage.

**Teaching.** A gateway is a reverse proxy that *every* request passes through before reaching any service, so that cross-cutting concerns are implemented once at the door instead of N times inside N services. The heart of it is an **ordered pipeline** — the order is not arbitrary, it's a security and efficiency gradient: reject the cheapest-to-reject, most-dangerous requests first.

```mermaid
flowchart TD
  C[Client] --> T[1. TLS terminate]
  T --> R[2. Route match]
  R --> AuthN[3. Authenticate]
  AuthN --> AuthZ[4. Authorize]
  AuthZ --> RL[5. Rate limit / quota]
  RL --> Tx[6. Transform request]
  Tx --> U[7. Proxy to upstream]
  U --> RTx[8. Transform response]
  RTx --> L[9. Log / meter]
  L --> C
```

```
Client
  | (1) terminate TLS
  | (2) match route
  | (3) authenticate  --fail--> 401
  | (4) authorize     --fail--> 403
  | (5) rate limit     --fail--> 429
  | (6) transform request
  v (7) proxy to upstream service --> (8) transform response --> (9) log/meter --> Client
```

Why this order: you authenticate *before* rate-limiting because per-client quotas need a client identity; you rate-limit *before* proxying because the whole point is to shield the upstream from load; you log *last* so the record includes the real outcome. Getting the order wrong is a real bug — rate-limiting before auth, for instance, lets an anonymous flood consume a legitimate client's quota.

**North-south vs east-west** is the traffic taxonomy that decides gateway shape. North-south is traffic crossing the trust boundary — outside clients hitting your edge — and that's what a classic API gateway guards. East-west is service-to-service traffic *inside* the boundary, and at scale that's governed by a **service mesh** (Envoy sidecars, Istio) where a proxy rides alongside every service instance rather than sitting at one central door. Same pipeline concepts (auth, retries, observability), different topology: centralized door vs distributed sidecars.

A per-stage design decision that recurs everywhere: **fail-open vs fail-closed.** If the rate-limit store (Redis) is unreachable, do you reject all traffic (fail-closed, safe but self-inflicted outage) or let it through unmetered (fail-open, available but unprotected)? The mature answer is per-stage: fail-*closed* on auth (never let unauthenticated traffic through just because a dependency is down) and fail-*open* on the non-critical quota check (better to serve unmetered briefly than to take down the whole API because Redis blipped).

**Prove it:** Take the Fastify gateway pattern from the design course's L09 and list its pipeline stages in order; for each, decide fail-open or fail-closed and justify it in one sentence. The auth stage should be the one you refuse to compromise on.

---

## Level 3 — AuthN & AuthZ at the edge

**Concepts:** authentication (who are you) vs authorization (what may you do); API keys vs OAuth2 bearer/JWT vs mTLS vs capability tokens; JWT validation at the gateway (signature, exp, aud, iss); scopes and audience; token introspection vs local verification; the confused-deputy problem.

**Teaching.** Two different questions live at the front door and conflating them is the classic mistake. **Authentication** answers *who is calling* — it verifies identity. **Authorization** answers *what this caller is allowed to do* — it checks permission. A valid token proves identity; it does not by itself grant access to a specific resource.

The common credential mechanisms, from simplest to strongest:

```mermaid
flowchart TD
  K[API key: static shared secret]
  J[OAuth2 / JWT: signed, scoped, expiring bearer]
  C[Capability token: unforgeable grant to one action]
  M[mTLS: both sides present certs]
  K --> J --> C --> M
```

```
API key       -> static shared secret; simple; revoke = rotate the key
OAuth2 / JWT  -> signed token carrying scopes + expiry; verify locally by signature
Capability tok-> unforgeable grant to ONE specific action/resource; authority IS the token
mTLS          -> both client and server present certificates; strongest, ops-heavy
```

At the gateway, **JWT validation** is the workhorse and it's four checks, not one: verify the *signature* against the issuer's public key (proves the token wasn't forged), check *exp* (not expired), check *aud* (this token was minted for *this* API, not some other service — skipping `aud` is how a token stolen from service A gets replayed against service B), and check *iss* (issued by a trusted authority). Doing this *locally* at the gateway via the issuer's published key is fast and needs no network call per request; the alternative, **introspection**, calls the auth server to validate each token — slower but allows instant revocation. That's the core tradeoff: local JWT verification is fast but a token stays valid until it expires; introspection is a round trip but revocable immediately.

**Capability tokens** deserve special attention because they invert the usual model: instead of "here's who I am, now check a permissions table," a capability token *is* the permission — an unforgeable reference that grants exactly one action on one resource, with no ambient authority beyond it. This is the model behind sandboxed-iframe designs and per-room access grants: you hand a client a token that lets it join room 42's live stream and *nothing else*, so even a fully compromised client can't reach room 43. It sidesteps the **confused-deputy problem** — where a privileged intermediary is tricked into misusing its authority on behalf of a caller — because the token carries only the narrow authority the caller was actually granted.

Authorization at the edge usually means **scope checking**: the JWT carries `scope: ["results:read", "session:write"]` and the gateway rejects a call to a write route if the write scope is absent — coarse-grained gatekeeping done centrally, with fine-grained row-level checks left to the service that owns the data.

**Prove it:** For a live dial-testing session, sketch how a capability token scoped to one room prevents a leaked token from touching another room, and contrast it with a broad JWT `session:*` scope where the same leak exposes every session. Name which check (`aud`, `exp`, scope) stops which attack.

---

## Level 4 — Rate limiting & quotas

**Concepts:** rate limiting (short-term burst protection) vs quotas (long-term fair-use accounting); token bucket vs leaky bucket vs fixed window vs sliding window; per-key dimensions (per-IP, per-client, per-endpoint); distributed rate limiting via Redis; `429` + `Retry-After` + `RateLimit-*` headers; tiering by plan.

**Teaching.** Two related but distinct protections. **Rate limiting** guards the *short term* — "no more than 10 requests per second" — and exists to protect the system from bursts and abuse. **Quotas** govern the *long term* — "100,000 requests per month on the free tier" — and exist for business fairness and monetization. Same enforcement machinery, different time horizon and purpose.

The four canonical algorithms, and the flaw each fixes:

```mermaid
flowchart TD
  FW[Fixed window] -->|boundary burst flaw| SW[Sliding window]
  TB[Token bucket] -->|burst-friendly refill| smooth1[allows controlled bursts]
  LB[Leaky bucket] -->|constant drain| smooth2[smooths output rate]
```

```
Fixed window   : count per clock-minute; resets hard at :00. FLAW: 100 in last sec
                 + 100 in first sec of next window = 200 in 2s.
Sliding window : count requests in the trailing N seconds from NOW. No boundary to game.
Token bucket   : bucket of N tokens, refills R/sec, 1 token per request. Burst-friendly:
                 idle time banks tokens to spend at once.
Leaky bucket   : requests queue and drain at a constant rate. Smooths OUTPUT, not input.
```

The practical picks: **token bucket** when you want to *allow* controlled bursts (an idle client should be able to spend saved-up capacity); **sliding window** when you want *strict* trailing-window fairness with no boundary loophole; **leaky bucket** when you need a *constant* downstream rate regardless of arrival spikes (protecting a fragile upstream). Fixed window is the naive baseline you upgrade away from because of the boundary-burst flaw.

At scale, rate limiting must be **distributed** — if you run five gateway instances, a per-instance counter lets a client do 5× the limit by spreading requests across instances. The fix is a shared store, canonically Redis: a sorted set per client (score = timestamp, member = nonce), pruned and counted in one pipelined round trip so the check costs a single network hop shared across all instances.

The **response contract** matters as much as the algorithm: a throttled request gets `429 Too Many Requests` with `Retry-After: <seconds>` (when to try again) and the `RateLimit-Limit` / `RateLimit-Remaining` / `RateLimit-Reset` headers (the draft standard) so a well-behaved client can self-throttle *before* getting rejected. An API that just drops requests without these headers forces every client to guess.

**Tiering** is where rate limiting meets the business: free tier gets 10 req/s and 100k/month, pro gets 100 req/s and 10M/month, enterprise is custom — the same sliding-window machinery keyed by the client's plan, looked up from the control-plane registry.

**Prove it:** Pick token bucket vs sliding window for two scenarios — (a) a public read API where occasional bursts are fine, (b) a partner write API that must never exceed a fragile upstream's throughput — and justify each. Then explain why a per-instance in-memory counter silently fails behind a load balancer.

---

## Level 5 — Versioning & deprecation

**Concepts:** why you can't un-ship a contract; version boundary strategies (URL prefix, header, content negotiation); the translation-layer pattern; breaking vs non-breaking changes; the deprecation runway (`Deprecation`/`Sunset`/`Link` headers, RFC 8594); consumer migration tracking.

**Teaching.** The premise of the whole level: **you cannot un-deploy a contract.** The moment a client reads a field, that field's shape is a promise, and you usually can't force-update every client at once (mobile apps on old builds, third-party integrations you don't control). So evolution means keeping the old shape alive behind a version boundary while new clients adopt the new one.

The management view of versioning is a **state machine per version** — every version walks the same path:

```mermaid
stateDiagram-v2
  [*] --> Preview
  Preview --> Active
  Active --> Deprecated
  Deprecated --> Sunset
  Sunset --> [*]
```

```
  Preview --> Active --> Deprecated --> Sunset --> (removed)
     |          |            |             |
  early adopters | GA, stable | announced,   | stops responding
                 | supported  | still works, | on the Sunset date
                 |            | Sunset date set
```

The three ways to *express* the boundary each have tradeoffs: **URL prefix** (`/v1/`, `/v2/`) is unambiguous, trivially routable at the gateway, easy to read in logs — the most common choice; **version header** (`Accept-Version: 2`) keeps URLs clean but every client must remember the header and the router must inspect it; **content negotiation** (`Accept: application/vnd.company.v2+json`) is the HTTP-purist option (what GitHub's API does) but verbose. From a *management* standpoint, URL-prefix wins most often precisely because the gateway can route on path alone without parsing headers.

Underneath any boundary sits the **translation layer**: both versions share one data store, and the old version's handlers adapt old-shaped input into the canonical model on the way in and back out on the way out — this is what stops "we versioned" from decaying into "we now maintain two divergent databases."

The management discipline that makes versioning survivable is knowing **breaking vs non-breaking** cold: removing a field, renaming a field, narrowing a type, adding a *required* request field, or tightening validation are all breaking; adding an *optional* field, adding a new endpoint, or widening a type are safe. A contract test in CI diffs the proposed schema against the published one and blocks the deploy if any breaking rule matches — the same gate the design course's Level 8 built.

Deprecation becomes *machine-actionable* through three response headers on every deprecated-version response: `Deprecation: <date>` (when it was deprecated), `Sunset: <date>` (RFC 8594 — when it stops responding, parseable so monitoring can auto-alert as the date nears), and `Link: <successor>; rel="successor-version"` (a pointer to the replacement). Together they turn "we're removing this someday" into a dated runway a client's own tooling can act on. The final management piece is **migration tracking** — the gateway's analytics tell you *who is still calling v1*, so you can reach out to the last 3 integrations by name instead of guessing whether it's safe to flip the switch.

**Prove it:** Lay out a sunset for a v1 endpoint: the announcement, the runway length, the exact headers on every v1 response, and how you'd use gateway analytics to confirm the last consumer migrated before removal. Explain why removing a field is breaking but adding an optional one is not.

---

## Level 6 — Observability & analytics

**Concepts:** the three pillars (metrics, logs, traces) and what each answers; the RED method (Rate, Errors, Duration) for request-driven services; structured logging + correlation IDs; distributed tracing across the gateway→service→DB path; API analytics (usage by consumer/endpoint) vs operational monitoring; SLIs/SLOs/error budgets at the API layer.

**Teaching.** You cannot manage what you cannot see, and the three pillars answer three different questions. **Metrics** are cheap aggregate numbers over time — "how many 500s in the last 5 minutes" — great for dashboards and alerts, useless for explaining one specific failure. **Logs** are discrete timestamped events — "request X from client Y failed validation on field Z" — great for detail, expensive at volume. **Traces** follow one request across every hop — gateway → auth → service → database — showing where the 400ms actually went. You need all three; each is blind where the others see.

```mermaid
flowchart LR
  M[Metrics: aggregate trends]
  L[Logs: discrete events]
  T[Traces: one request, all hops]
  M -->|alerts fire| Ask[Something is wrong]
  Ask --> T
  T -->|find the slow/failing hop| L
  L -->|read the exact detail| Root[Root cause]
```

```
Metrics  --> "how much / how often" (dashboards, alerts)   [aggregate]
Logs     --> "what exactly happened in THIS event"          [discrete]
Traces   --> "where did the time/failure go across hops"    [per-request]

Alert fires (metric) -> open the trace -> the trace points to the log line -> root cause
```

For a request-driven API the metric shortlist is the **RED method**: **R**ate (requests/sec), **E**rrors (failed requests/sec), **D**uration (latency distribution — track p50/p95/p99, never just the mean, because the mean hides the tail where your worst-served users live). RED gives you the health of any endpoint in three numbers.

The glue that makes cross-hop debugging possible is a **correlation ID** (a.k.a. trace ID): the gateway stamps every incoming request with a unique ID, passes it downstream in a header, and every log line and trace span carries it — so you can pull *every* record for one request across every service with one search. Without it, debugging a distributed failure is grep-and-pray. **Distributed tracing** (OpenTelemetry is the standard) formalizes this: each hop emits a *span* with the shared trace ID, and the spans assemble into a waterfall showing exactly which hop was slow.

The management layer adds a distinction operators miss: **API analytics** (business-facing — which consumers call which endpoints how often, for capacity planning, deprecation tracking, and billing) versus **operational monitoring** (health-facing — error rates, latency, saturation). The gateway is uniquely positioned to produce both because every request already passes through it.

Finally, **SLIs/SLOs/error budgets** turn observability into a management contract. An SLI is a measured indicator (e.g. the fraction of requests served under 200ms). An SLO is the target (99.9% of requests under 200ms over 30 days). The gap between 100% and the SLO is the **error budget** — the amount of failure you're *allowed*, spent deliberately on risk (ship faster) or conserved (freeze changes when it's exhausted). This is what makes "reliability" a number a team can manage rather than a vibe.

**Prove it:** For your dial-testing SSE stream, name one metric, one log event, and one trace you'd want when a client reports lag, and state the RED numbers you'd alert on. Then write one SLO for the results-streaming path and describe what spending its error budget would let you do.

---

## Level 7 — Developer portal & catalog

**Concepts:** the spec (OpenAPI/AsyncAPI) as the single source of truth; the developer portal (docs, try-it console, key self-service); the API catalog/registry for discovery and governance; spec-driven workflow (design-first vs code-first); onboarding as a funnel; internal vs external portals.

**Teaching.** An API nobody can find or figure out is functionally not shipped. The **developer portal** is the product surface of your API — where a developer discovers it, reads the reference, tries a call in the browser, and self-serves a key without emailing anyone. The thing that makes a good portal *maintainable* is that it's generated from **the spec as single source of truth**, not hand-written.

```mermaid
flowchart TD
  Spec[OpenAPI / AsyncAPI spec: single source of truth]
  Spec --> Docs[Reference docs]
  Spec --> Console[Try-it console]
  Spec --> SDK[Generated client SDKs]
  Spec --> Mock[Mock server]
  Spec --> GW[Gateway route + validation config]
  Spec --> Lint[CI contract lint]
```

```
         OpenAPI / AsyncAPI spec  (the ONE source of truth)
            |     |      |      |       |         |
         docs  console  SDKs   mock   gateway   CI lint
                                      config
Change the spec once -> every artifact regenerates. No drift.
```

The payoff of one source of truth is **no drift**: change the spec and the docs, the try-it console, the generated SDKs, the mock server, and the gateway's request-validation config all regenerate from it. The failure mode this prevents is the docs saying one thing while the API does another — the single most common and most trust-destroying API defect.

This drives the **design-first vs code-first** choice. *Design-first* writes the OpenAPI spec before any code, reviews the contract with consumers, then generates server stubs — best for public/partner APIs where the contract is a negotiated commitment. *Code-first* generates the spec from annotated code — faster for internal APIs where you control both ends. Management-heavy orgs lean design-first because the contract review *is* the governance gate.

The **API catalog** (or registry) is the portal's governance twin: a searchable inventory of *every* API in the org — who owns it, its version state, its SLOs, its spec. It answers "does an API for this already exist?" (preventing duplicate builds) and "what depends on this if I change it?" (impact analysis). At scale this is how you avoid forty teams building forty slightly-different user services.

Onboarding is worth seeing as a **funnel** you can measure and optimize: land on portal → read overview → get a key → make first successful call → integrate. Every step where developers drop off is friction to remove; time-to-first-successful-call is the north-star metric of a portal. **Internal vs external** portals differ mostly in trust and polish: internal catalogs optimize for discovery and ownership clarity; external portals optimize for onboarding conversion and legal/rate-limit clarity, since your consumers are customers.

**Prove it:** Take one endpoint's OpenAPI spec and list every downstream artifact it should generate (docs, console, SDK, mock, gateway validation). Then define time-to-first-successful-call for a new consumer and name the one onboarding step you'd instrument first.

---

## Level 8 — Traffic management & resilience

**Concepts:** progressive delivery (canary, blue-green, feature flags) at the gateway; load balancing strategies; the resilience quartet (timeouts, retries with backoff+jitter, circuit breakers, bulkheads); backpressure and load shedding; graceful degradation and fallbacks; idempotency as the precondition for safe retries.

**Teaching.** Two jobs live here: rolling out *change* safely, and surviving *failure* gracefully. Both are traffic-shaping problems the gateway is positioned to solve.

**Progressive delivery** means never flipping 100% of traffic to new code at once. **Canary** routes a small slice (1% → 5% → 25% → 100%) to the new version while watching its error/latency metrics, auto-rolling-back if they degrade. **Blue-green** keeps two full environments and flips all traffic at once but can flip *back* instantly if the new one misbehaves. **Feature flags** decouple deploy from release entirely — code ships dark and is enabled per-cohort at runtime.

```mermaid
flowchart LR
  C[Incoming traffic] --> GW{Gateway split}
  GW -->|95%| Stable[v1 stable]
  GW -->|5% canary| New[v2 canary]
  New --> Watch{Metrics OK?}
  Watch -->|yes| Ramp[Increase canary %]
  Watch -->|no| Rollback[Route 100% back to v1]
```

```
traffic --> gateway split --> 95% --> v1 (stable)
                          \-> 5%  --> v2 (canary) --> metrics OK? --yes--> ramp up
                                                                 \-no--> rollback to v1
```

The **resilience quartet** protects the caller from a failing dependency, and the four work as a set:

```
Timeout        : cap how long you wait. Without it, one slow upstream hangs every caller.
Retry+backoff  : retry transient failures, but with EXPONENTIAL backoff + JITTER, or all
                 clients retry in lockstep and create a thundering-herd stampede.
Circuit breaker: after N failures, STOP calling the dead dependency for a cooldown
                 (open state), fail fast, then test with one request (half-open).
Bulkhead       : isolate resource pools so one saturated dependency can't drain the
                 threads/connections every other path needs.
```

The circuit breaker is the star and it's a small state machine: **closed** (calls flow, failures counted), **open** (threshold tripped, calls fail instantly for a cooldown so the sick dependency gets breathing room and callers aren't blocked waiting), **half-open** (after cooldown, let one probe request through — success closes the circuit, failure re-opens it).

```mermaid
stateDiagram-v2
  Closed --> Open: failures > threshold
  Open --> HalfOpen: cooldown elapsed
  HalfOpen --> Closed: probe succeeds
  HalfOpen --> Open: probe fails
```

**Backpressure and load shedding** are the honest-overload responses: when the system is beyond capacity, deliberately shed the *lowest-value* traffic (return `503` to bulk/anonymous callers, protect paying/interactive ones) rather than letting everything degrade into a total collapse. **Graceful degradation** is the same instinct at the feature level — serve a cached or partial result when the fresh path is down, so users get *something* instead of an error.

The thread tying this back to design: **retries are only safe if the operation is idempotent.** Automatically retrying a non-idempotent `POST` can double-charge or double-create. So the resilience layer and the idempotency-key pattern from the design course are the same conversation — you can only turn on aggressive retries once the operations underneath them are safe to repeat.

**Prove it:** For your dial-testing write path (batch writes to Postgres), place a timeout, a retry policy, and a circuit breaker, and explain why each retry must ride on an idempotency key. Then design a canary rollout for a new worm-aggregation algorithm: the traffic split, the metric you watch, and the auto-rollback trigger.

---

## Glossary

- **Control plane / data plane** — the management brain (registry, policy, config, changed rarely) vs the hot request path (the proxy, millions of req/s); management platforms are a control plane configuring a fast data plane.
- **North-south / east-west** — traffic crossing the trust boundary (outside→edge, guarded by a gateway) vs service-to-service inside it (guarded by a service mesh / sidecars).
- **Request pipeline** — the ordered gateway stages: TLS terminate → route → authenticate → authorize → rate-limit → transform → proxy → transform response → log.
- **Fail-open / fail-closed** — on a dependency failure, allow traffic through (available, unprotected) vs reject it (safe, self-inflicted outage); chosen per stage (auth fails closed, quota fails open).
- **AuthN vs AuthZ** — authentication proves *who you are*; authorization decides *what you may do*. A valid token is not automatic access.
- **JWT validation** — the four gateway checks: signature, `exp`, `aud`, `iss`. Local verification is fast but non-revocable; introspection is a round trip but instantly revocable.
- **Capability token** — an unforgeable grant to one specific action/resource; the token *is* the authority, sidestepping the confused-deputy problem.
- **mTLS** — mutual TLS; both client and server present certificates. Strongest, ops-heavy, common for service-to-service.
- **Token bucket / leaky bucket / sliding window / fixed window** — rate-limit algorithms: burst-friendly refill / constant drain / trailing-window count / naive clock-boundary count (which has the boundary-burst flaw).
- **429 + Retry-After + RateLimit-*** — the throttle response contract letting a client self-throttle instead of guessing.
- **Version state machine** — Preview → Active → Deprecated → Sunset → removed; each version walks the same lifecycle.
- **Translation layer** — old-version handlers adapting old-shaped I/O to one canonical data model, so multiple versions share a single store.
- **Deprecation / Sunset / Link headers (RFC 8594)** — machine-actionable signals for when an endpoint was deprecated, when it stops responding, and where its successor lives.
- **Three pillars** — metrics (aggregate trends), logs (discrete events), traces (one request across all hops); each blind where the others see.
- **RED method** — Rate, Errors, Duration; the three metrics that summarize any request-driven service's health. Track p95/p99, not the mean.
- **Correlation / trace ID** — a per-request ID stamped at the gateway and propagated to every log and span, making cross-hop debugging a single search.
- **SLI / SLO / error budget** — a measured indicator / its target / the allowed shortfall from 100%, spent deliberately on risk or conserved.
- **Spec as source of truth** — one OpenAPI/AsyncAPI file generating docs, console, SDKs, mocks, and gateway validation, so nothing drifts.
- **API catalog / registry** — the searchable inventory of every API (owner, version, SLO, spec) enabling discovery and impact analysis.
- **Design-first / code-first** — writing the spec before code (contract is the governance gate) vs generating the spec from code (faster, internal).
- **Canary / blue-green / feature flag** — progressive-delivery strategies: gradual traffic slice / instant environment flip / runtime per-cohort enablement.
- **Resilience quartet** — timeout, retry (with backoff + jitter), circuit breaker, bulkhead; the standard defenses against a failing dependency.
- **Circuit breaker** — a closed → open → half-open state machine that stops calling a dead dependency, fails fast, then probes for recovery.
- **Backpressure / load shedding** — deliberately dropping lowest-value traffic under overload to protect high-value traffic from total collapse.
