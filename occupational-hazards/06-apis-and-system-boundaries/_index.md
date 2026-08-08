# APIs & System Boundaries

> An API is a promise to callers you cannot see — the cost of doing it right is an afternoon; the cost of getting it wrong is their outage, your incident, and double charges you can never fully un-ring.

### Contract & versioning

- **No API versioning** — prefix all public routes with `/v1/` from day one; adding a version later requires migrating every existing caller simultaneously.
- **Breaking changes with no deprecation window** — follow expand/contract: add the new field/endpoint first, give callers a documented sunset date (minimum 30 days for internal, 90+ for external), then remove the old shape only after traffic drops to zero.
- **Leaking internal IDs or raw DB errors** — map persistence errors to generic API errors before they leave the service boundary; never expose table names, column names, or auto-increment PKs in responses.
- **Public endpoints with no auth gating** — "nobody knows the URL" is not access control; gate every endpoint with at minimum an API key or JWT, even on internal services.
- **Webhooks with no signature verification** — verify every inbound webhook with HMAC-SHA256 against a shared secret before processing; reject anything that fails the check with 401.

### Reliability boundaries

- **No idempotency key on POST/payment endpoints** — require callers to send a client-generated `Idempotency-Key` header and deduplicate on it server-side; return the cached response on replay instead of re-executing.

```http
POST /charges
Idempotency-Key: 7c2f9e1a-8b3d-4c5f-9a1e-2d6b8f0c1234
Content-Type: application/json

{"amount": 4200, "currency": "usd"}
```
```json
{ "id": "ch_1N8fXyz", "status": "succeeded", "replayed": true }
```
*A retry with the same key returns the cached result — the charge never runs twice.*

- **No rate limiting** — apply per-client token-bucket or sliding-window limits at the gateway; return 429 with a `Retry-After` header so clients back off cleanly.
- **No timeouts on outbound calls** — set explicit connect and read timeouts on every HTTP/DB/queue client (e.g., `timeout=5s`); never rely on the OS or library default, which is often infinite.
- **No circuit breaker** — wrap calls to each external dep in a circuit breaker (half-open after a cooldown); fail fast with a cached/degraded response instead of queuing threads behind a dead service.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: failure threshold exceeded
    Open --> HalfOpen: cooldown elapses
    HalfOpen --> Closed: probe call succeeds
    HalfOpen --> Open: probe call fails
```
*The breaker only trusts the dependency again after a probe call in the half-open state succeeds.*
- **Synchronous hot-path calls to flaky deps** — move non-critical calls (analytics, notifications, enrichment) off the hot path into async workers/queues; keep your p99 decoupled from their uptime.
- **No retry with backoff** — retry transient failures with exponential backoff and a hard max-attempts cap; log each retry attempt so you can tell retries from new requests in traces.
- **Retry storms with no jitter** — add full jitter (`sleep = rand(0, base * 2^attempt)`) to every retry loop; synchronized retries after an outage re-spike the dep at the exact moment it recovers.
- **Unversioned response shape changes** — treat any removal or rename of a response field as a breaking change; add fields freely, but remove them only after a versioned migration.

## Pre-flight checklist

- [ ] New public route: has `/v1/` prefix and auth gating
- [ ] Changing a response field: is it additive-only, or does it need a new version + deprecation window?
- [ ] POST endpoint that mutates state or money: idempotency key implemented and tested
- [ ] Outbound HTTP/DB call: explicit timeout set, circuit breaker or fallback in place
- [ ] Retry logic: exponential backoff + jitter + max-attempts cap
- [ ] Webhook receiver: HMAC signature verified before any processing
- [ ] Rate limiter: per-client limit at the gateway, 429 + Retry-After returned
- [ ] Error responses: no raw DB errors, stack traces, or internal IDs leaking to callers
- [ ] Hot-path dependency: is it synchronous and flaky? If yes, push it async
