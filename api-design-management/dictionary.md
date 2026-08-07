# API Design & Management — Dictionary

Every term this guide uses, defined plainly, grouped by the rung it belongs to. Alphabetical within each group.

---

## Lifecycle & the two planes

**API management** — running an API as a product through its whole life (design, publish, secure, observe, version, deprecate), not shipping it once and walking away. → [L01](./lessons/L01-api-lifecycle-overview.md)

**Control plane** — the slowly-changing management brain: the route registry, policies (auth, rate limits), and published specs, updated rarely by humans or CI. It *configures* the data plane. → [L01](./lessons/L01-api-lifecycle-overview.md)

**Data plane** — the hot path: the gateway proxy handling live traffic, millions of requests a second, latency-critical, touched on every single request. → [L01](./lessons/L01-api-lifecycle-overview.md)

---

## Gateway architecture

**Fail-closed** — the policy of refusing traffic when a dependency is down, used for auth: never admit unauthenticated traffic just because a dependency blipped. → [L02](./lessons/L02-gateway-architecture.md)

**Fail-open** — the policy of allowing traffic when a dependency is down, used for quota checks: better to serve briefly unmetered than take the whole API down because a store like Redis blipped. → [L02](./lessons/L02-gateway-architecture.md)

**Gateway** — the single reverse-proxy door every request walks through, so auth, rate-limiting, and logging happen once at the door instead of N times inside N services. → [L02](./lessons/L02-gateway-architecture.md)

**Gateway pipeline** — the gateway's ordered stages (terminate TLS, match route, authenticate, authorize, rate limit, transform request, proxy, transform response, log) run as a security-and-efficiency gradient: reject the cheapest-to-reject, most-dangerous requests first. → [L02](./lessons/L02-gateway-architecture.md)

**East-west traffic** — service-to-service traffic inside the trust boundary, governed at scale by a service mesh rather than a single central gateway. → [L02](./lessons/L02-gateway-architecture.md)

**North-south traffic** — traffic from outside clients crossing the trust boundary to reach a service; what a classic central API gateway guards. → [L02](./lessons/L02-gateway-architecture.md)

**Reverse proxy** — a server that sits in front of backend services and forwards requests to them on the client's behalf; the mechanism a gateway is built from. → [L02](./lessons/L02-gateway-architecture.md)

**Service mesh** — the east-west equivalent of a gateway: instead of one central door, a proxy sidecar rides beside every service instance applying the same pipeline concepts (auth, retries, tracing) in a distributed rather than centralized topology. → [L02](./lessons/L02-gateway-architecture.md)

**Sidecar proxy** — the per-instance proxy (e.g. an Envoy sidecar) that a service mesh runs alongside every service, enforcing policy without a central choke point. → [L02](./lessons/L02-gateway-architecture.md)

---

## AuthN & AuthZ at the edge

**401 Unauthorized** — the status code meaning "I don't know who you are" — an authentication failure. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**403 Forbidden** — the status code meaning "I know who you are and you're not allowed" — an authorization failure. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**API key** — a static shared secret string used as a credential; simple, revoked by rotation, good for server-to-server or low-sensitivity calls, or as a first onboarding step. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**aud claim** — the JWT claim naming which API the token was minted for; checking it stops a token stolen from one service from being replayed against another. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**Authentication** — proving *who is calling*; answered before authorization, and a valid identity by itself grants no permission. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**Authorization** — deciding *what an already-identified caller may do*; conflating this with authentication is the classic edge-security bug. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**Capability token** — an unforgeable grant to exactly one action on one resource; the token itself *is* the authority, with no ambient permission beyond it. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**Confused-deputy problem** — where a privileged middleman is tricked into misusing its own authority on a caller's behalf; sidestepped by capability tokens, which hold only the narrow authority actually granted. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**exp claim** — the JWT claim marking the token's expiry; checking it stops replay of old tokens. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**iss claim** — the JWT claim naming the issuing authority; checking it stops tokens minted by a rogue issuer from being trusted. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**JWT** — a signed token carrying identity, scopes, and expiry, verified by the gateway against the issuer's public key; the workhorse credential for public APIs. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**Local verification** — validating a JWT's signature against a cached public key with no network call; fast and scales trivially, but a token stays valid until it expires and can't be instantly revoked. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**mTLS** — mutual TLS, where both client and server present certificates; the strongest mutual proof of identity, ops-heavy to run, common for service-to-service traffic. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**OAuth2** — the framework behind signed, scoped, expiring tokens (typically JWTs) issued by an authorization server and verified by the gateway. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**Scope checking** — the coarse authorization the gateway performs by reading the scopes carried in a token (e.g. rejecting a write route if the write scope is absent); fine-grained, row-level checks stay in the owning service. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

**Token introspection** — validating a token by calling the auth server on every request; gives instant revocation at the cost of a network round trip in the hot path. → [L03](./lessons/L03-authn-authz-at-the-edge.md)

---

## Rate limiting & quotas

**429 Too Many Requests** — the status code returned when a rate limit or quota is exceeded, ideally paired with `Retry-After` and the `RateLimit-*` headers. → [L04](./lessons/L04-rate-limiting-quotas.md)

**Distributed rate limiting** — enforcing one limit across multiple gateway instances; naive in-memory counters per instance let a client multiply its effective limit by the instance count, so a shared store is required. → [L04](./lessons/L04-rate-limiting-quotas.md)

**Fixed window** — counting requests per fixed clock interval (e.g. per minute); the naive baseline, flawed because a burst at the end of one window plus a burst at the start of the next can double the effective rate while each window looks compliant. → [L04](./lessons/L04-rate-limiting-quotas.md)

**Leaky bucket** — requests enter a queue that drains at a constant rate, smoothing output regardless of arrival spikes; used to protect a fragile upstream that must never exceed a fixed throughput. → [L04](./lessons/L04-rate-limiting-quotas.md)

**Plan tiering** — applying the same rate-limiting machinery keyed by the client's plan (free, pro, enterprise) looked up from the control-plane registry, so limits differ by what the client pays for. → [L04](./lessons/L04-rate-limiting-quotas.md)

**Quota** — a long-term cap on cumulative usage (e.g. 100k requests/month), governing fairness, capacity planning, and monetization rather than instantaneous protection. → [L04](./lessons/L04-rate-limiting-quotas.md)

**Rate limiting** — a short-term cap on request flow (e.g. 10 requests/second), protecting the system from bursts and abuse. → [L04](./lessons/L04-rate-limiting-quotas.md)

**RateLimit headers** — the response headers (`RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`) that tell a well-behaved client its ceiling, what's left, and when the window refreshes, so it can self-throttle before being rejected. → [L04](./lessons/L04-rate-limiting-quotas.md)

**Redis sorted set** — the data structure behind the standard distributed sliding-window implementation: score is a Unix timestamp, member is a per-request nonce; prune, insert, and count are pipelined into one round trip shared across every gateway instance. → [L04](./lessons/L04-rate-limiting-quotas.md)

**Retry-After** — the response header on a 429 telling the client when to try again, in seconds or an HTTP date. → [L04](./lessons/L04-rate-limiting-quotas.md)

**Sliding window** — counting requests in the trailing N seconds from *now*, with no fixed boundary to game; strict trailing-window fairness. → [L04](./lessons/L04-rate-limiting-quotas.md)

**Token bucket** — a bucket of tokens that refills at a fixed rate, with each request spending one; deliberately burst-friendly, since idle time banks capacity a client can spend all at once. → [L04](./lessons/L04-rate-limiting-quotas.md)

---

## Versioning & deprecation

**Breaking change** — a contract change a client's existing code can't survive: removing or renaming a field, narrowing a type, adding a required input, tightening validation, or changing an error code's meaning. Requires a new version and a runway. → [L05](./lessons/L05-versioning-deprecation.md)

**Canonical model** — the single internal shape every API version's request maps into (and every response maps back out of) via the translation layer, so multiple versions can share one data store. → [L05](./lessons/L05-versioning-deprecation.md)

**Consumer migration tracking** — using gateway analytics to see exactly who is still calling an old version, turning "is it safe to remove v1?" into a concrete, named list of remaining callers. → [L05](./lessons/L05-versioning-deprecation.md)

**Content negotiation** — expressing the API version via the `Accept` header's media type (e.g. `application/vnd.company.user.v2+json`); reuses real HTTP negotiation machinery but is more work for clients and routers to construct and parse. → [L05](./lessons/L05-versioning-deprecation.md)

**Contract test** — a CI check that diffs a proposed schema against the published one and blocks the deploy if it matches a breaking-change rule; the automated gate that lets an API evolve for years without breaking last year's client. → [L05](./lessons/L05-versioning-deprecation.md)

**Deprecation header** — the response header on a deprecated-version's responses stating when it was deprecated, making the retirement clock machine-readable. → [L05](./lessons/L05-versioning-deprecation.md)

**Documentation drift** — docs (or a spec) describing behavior the API no longer has; the trust-destroying defect that generating everything from one spec is meant to make structurally impossible. → [L05](./lessons/L05-versioning-deprecation.md) / [L07](./lessons/L07-developer-portal-catalog.md)

**Non-breaking change** — a contract change existing clients survive unmodified: an optional field, a new endpoint, a widened type, or an optional query param. Ships in place, no new version needed. → [L05](./lessons/L05-versioning-deprecation.md)

**Successor-version link** — the `Link: <...>; rel="successor-version"` header on a deprecated response, a machine-readable pointer to the replacement version. → [L05](./lessons/L05-versioning-deprecation.md)

**Sunset header** — the response header (per RFC 8594) stating the exact date a deprecated version stops responding, so monitoring can parse it and auto-alert. → [L05](./lessons/L05-versioning-deprecation.md)

**Translation layer** — the adapters that map each version's request/response shape to and from one canonical model over one shared data store; the thing that stops "we versioned" from rotting into "we run two databases." → [L05](./lessons/L05-versioning-deprecation.md)

**URL-prefix versioning** — expressing the version boundary in the path (`/v1/users`, `/v2/users`); unambiguous on every request and trivial for the gateway to route on path alone, which is why it's the most common choice. → [L05](./lessons/L05-versioning-deprecation.md)

**Version header** — expressing the API version via a request header (e.g. `Accept-Version: 2`) instead of the URL; keeps URLs clean but requires every client to remember the header and the router to inspect it. → [L05](./lessons/L05-versioning-deprecation.md)

**Version state machine** — the states every API version moves through deliberately: Preview → Active → Deprecated → Sunset → removed. → [L05](./lessons/L05-versioning-deprecation.md)

---

## Observability & analytics

**API analytics** — the business-facing view the gateway produces for free: which consumers call which endpoints how often, feeding capacity planning, deprecation tracking, usage-based billing, and product decisions. → [L06](./lessons/L06-observability-analytics.md)

**Correlation ID** — a unique ID the gateway stamps on a request and passes downstream in a header, carried by every log line and trace span for that request, so one search returns the whole request's record across every service. Also called a trace ID. → [L06](./lessons/L06-observability-analytics.md)

**Distributed tracing** — the practice (standardized by OpenTelemetry) of each hop emitting a span sharing a common trace ID, so the spans assemble into a waterfall showing which hop ate the latency or failed. → [L06](./lessons/L06-observability-analytics.md)

**Error budget** — the allowed failure implied by an SLO (100% − SLO), spent deliberately: ship risky changes while budget remains, freeze changes when it's exhausted. → [L06](./lessons/L06-observability-analytics.md)

**Logs** — discrete, timestamped events answering "what happened in this exact event"; full detail, expensive at volume, no built-in trend view. → [L06](./lessons/L06-observability-analytics.md)

**Metrics** — cheap aggregate numbers over time answering "how much / how often"; drive dashboards and alerts but are blind to any single request's story. → [L06](./lessons/L06-observability-analytics.md)

**Operational monitoring** — the health-facing view the gateway also produces for free: error rates, latency, saturation, feeding alerts, SLOs, and incident response. → [L06](./lessons/L06-observability-analytics.md)

**p99 latency** — the 99th-percentile response time; used instead of the mean because the mean hides the tail — a 50ms mean with a 3s p99 means one user in a hundred has a terrible time. → [L06](./lessons/L06-observability-analytics.md)

**RED method** — the metric shortlist for a request-driven API: Rate (requests/sec), Errors (failed requests/sec), Duration (latency as a distribution — p50/p95/p99, never just the mean). → [L06](./lessons/L06-observability-analytics.md)

**SLI** — a service level indicator: a measured signal, e.g. the fraction of requests served under 200ms. → [L06](./lessons/L06-observability-analytics.md)

**SLO** — a service level objective: the target set on an SLI, e.g. 99.9% of requests under 200ms over 30 days. → [L06](./lessons/L06-observability-analytics.md)

**Span** — one hop's timed record within a distributed trace, sharing the trace's correlation ID with every other span in the same request. → [L06](./lessons/L06-observability-analytics.md)

**Trace ID** — see Correlation ID. → [L06](./lessons/L06-observability-analytics.md)

**Traces** — one request followed across every hop (gateway → auth → service → DB), answering "where did the time or failure go"; the only pillar that spans hops. → [L06](./lessons/L06-observability-analytics.md)

---

## Developer portal & catalog

**API catalog** — a governance-facing, searchable inventory of every API in the org — owner, version state, SLOs, dependencies, spec — answering "does an API for this already exist?" and "what breaks if I change this?" → [L07](./lessons/L07-developer-portal-catalog.md)

**Code-first** — generating the API spec from annotated code rather than writing the spec first; faster for internal APIs where you own both ends and the contract isn't a negotiated commitment. → [L07](./lessons/L07-developer-portal-catalog.md)

**Design-first** — writing the spec before any code and reviewing the contract with consumers, then generating server stubs from it; the governance gate that catches breaking changes before code exists, best for public and partner APIs. → [L07](./lessons/L07-developer-portal-catalog.md)

**Developer portal** — the consumer-facing product surface of an API: reference docs, try-it console, self-serve key issuance, onboarding guides; optimized for time-to-first-successful-call. → [L07](./lessons/L07-developer-portal-catalog.md)

**Mock server** — a server spun up directly from the spec that lets consumers integrate against realistic responses before the real API is finished. → [L07](./lessons/L07-developer-portal-catalog.md)

**Onboarding funnel** — the measurable path from landing on the portal to a first successful call to full integration; each step's drop-off is measurable, and the north-star metric is time-to-first-successful-call. → [L07](./lessons/L07-developer-portal-catalog.md)

**Spec as single source of truth** — the practice of authoring one OpenAPI or AsyncAPI file from which docs, the try-it console, client SDKs, the mock server, and the gateway's own validation config all regenerate, so nothing can drift out of sync. → [L07](./lessons/L07-developer-portal-catalog.md)

**Time-to-first-successful-call** — the north-star onboarding metric: how long it takes a new developer to go from landing on the portal to a successful API call. → [L07](./lessons/L07-developer-portal-catalog.md)

**Try-it console** — an interactive, spec-generated UI that lets a developer send a real request to the API from within the docs. → [L07](./lessons/L07-developer-portal-catalog.md)

---

## Traffic management & resilience

**Backpressure** — signaling upstream that a system is at capacity so callers slow down or fail fast, rather than the system silently degrading under load it can't handle.

**Blue-green deployment** — running two full environments and flipping all traffic to the new one at once, with the ability to flip back instantly if it misbehaves. → [L08](./lessons/L08-traffic-management-resilience.md)

**Bulkhead** — isolating resource pools (threads, connections) per dependency so one saturated dependency can't drain the pool every other path needs. → [L08](./lessons/L08-traffic-management-resilience.md)

**Canary release** — routing a small slice of traffic (e.g. 1% → 5% → 25% → 100%) to a new version while watching its error rate and latency, ramping only if metrics hold and auto-rolling-back the instant they don't. → [L08](./lessons/L08-traffic-management-resilience.md)

**Circuit breaker** — a state machine that, after N consecutive failures to a dependency, stops calling it for a cooldown window so callers fail fast instead of piling up on a doomed request. → [L08](./lessons/L08-traffic-management-resilience.md)

**Feature flag** — a runtime switch that decouples deploy from release: code ships dark and is enabled per cohort without a redeploy. → [L08](./lessons/L08-traffic-management-resilience.md)

**Graceful degradation** — serving a cached or partial result when the fresh path is down, so users get something rather than an error page. → [L08](./lessons/L08-traffic-management-resilience.md)

**Half-open state** — the circuit breaker state after its cooldown elapses, where exactly one probe request is let through: success returns the breaker to closed, failure sends it back to open. → [L08](./lessons/L08-traffic-management-resilience.md)

**Idempotency key** — a client-supplied identifier attached to a write so a retried request with the same key is recognized and not double-applied; the precondition that makes retrying a non-`GET` operation safe. → [L08](./lessons/L08-traffic-management-resilience.md)

**Jitter** — randomizing the delay before a retry so that many clients failing at once don't all retry in lockstep. → [L08](./lessons/L08-traffic-management-resilience.md)

**Load shedding** — deliberately dropping the lowest-value traffic (e.g. bulk or anonymous callers) under genuine overload, so a majority of users are served well instead of everyone being served badly. → [L08](./lessons/L08-traffic-management-resilience.md)

**Progressive delivery** — the umbrella practice of never flipping all traffic to new code at once, covering canary releases, blue-green deployment, and feature flags. → [L08](./lessons/L08-traffic-management-resilience.md)

**Retry with backoff** — retrying a failed request after a transient failure, with the delay growing exponentially between attempts (and randomized via jitter) rather than retrying immediately. → [L08](./lessons/L08-traffic-management-resilience.md)

**Thundering herd** — the failure mode where many clients, having failed at the same moment, retry in lockstep and re-crush a dependency just as it starts recovering; prevented by adding jitter to backoff. → [L08](./lessons/L08-traffic-management-resilience.md)

**Timeout** — a cap on how long a caller waits for a dependency; without one, a single slow upstream hangs every caller and the hang cascades. → [L08](./lessons/L08-traffic-management-resilience.md)

---

## Where to go next

- [Concepts](./concepts.md) — the eight rungs these terms belong to, in order, with the throughline connecting them.
- [Rubric](./rubric.md) — self-assessment against the same eight rungs.
- [High-level lesson](./high-level-lesson.md) — the whole arc in one continuous read.
