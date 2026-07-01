# API gateway platform

> An API gateway is the single door every external (and internal) request walks through — the place where your org enforces authentication, quotas, and style rules *once* instead of in every service.

## Intuition

Think of a building's lobby. There's one reception desk. Every visitor must sign in (auth), wear a badge (identity), and follow the visitor policy (style rules). A guard watches for people making too many trips up the stairs in an hour (quotas). The individual offices behind the elevator don't each hire their own receptionist — that would be chaos. They trust the lobby to enforce the baseline; they only care about their own work.

An API gateway is that lobby. All traffic enters through one choke point. Services behind it see only pre-vetted, pre-stamped requests.

## What's actually happening

**Gateway** — a reverse proxy that sits in front of one or more upstream services. Every request hits the gateway first. The gateway authenticates, rate-limits, logs, and then forwards the request to the right upstream. Upstreams never need to implement these cross-cutting concerns themselves.

**Style-guide linting** — organizations accumulate dozens of services and, without governance, each one makes different decisions: some use camelCase URLs, some omit Content-Type, some never send a caller identity header. A gateway can enforce a shared rulebook. Rules fail fast with a structured error (here: 422 + the exact violation) so the caller knows exactly what to fix. In production the rulebook lives in a schema/style registry (often a Git-tracked YAML); the gateway reloads it on publish so a merged PR to the style repo is the "merge gate."

**Quotas — sliding-window rate limiting** — a fixed-window counter ("100 req/min") resets at a sharp boundary, letting a burst of 200 requests sneak in across the boundary. A sliding window avoids that: for each incoming request, look back exactly *windowSeconds* and count how many requests that client already made. The standard Redis implementation uses a **sorted set** keyed by client ID: score = Unix timestamp, member = a unique nonce. `ZREMRANGEBYSCORE` prunes entries older than the window, `ZADD` inserts the new entry, `ZCARD` counts the set — three pipelined commands, one round trip.

**Schema registry** — a central inventory of every rule, version, and quota policy. Callers can `GET /rules` to learn what the gateway enforces before they send anything. In production this feeds a developer portal and a CI job that lints OpenAPI specs against the rules before merge.

## Walkthrough

The PoC has a Fastify server (`server.ts`) and a React client (`Demo.tsx`).

**Server routes** (all under `/api/pocs/api-design.L09`):

- `GET /proxy?upstream=users|orders` — the main gateway endpoint. It runs the lint pipeline, then the quota check, then proxies to one of two fake upstream services. On success it adds `X-RateLimit-Remaining` and `X-Gateway-Client` headers to the response; on failure it returns structured errors (422 for lint violations, 429 for quota exhaustion).
- `GET /gateway/:upstream/*` — wildcard proxy variant that also demonstrates path routing to the right upstream.
- `GET /rules` — returns the style-guide registry (three rules + quota policy). This is the "schema registry" in miniature.
- `GET /quota/:clientId` — returns the current sliding-window state for any client without consuming a request slot (used by the UI to refresh the gauge).
- `GET /audit` — returns the last 50 gateway entries: client ID, upstream, status code, violations, quota remaining.
- `POST /lint` — dry-run linter: submit any request and get back the violations without routing anywhere.
- `POST /reset` — clears the audit log and all Redis quota keys for a clean demo.
- `GET /health` — reports gateway + Redis status; returns 503 with a `docker compose` hint when Redis is unreachable.

**Lint pipeline** — three rules enforced in order:
1. `require-client-id` — `X-Client-Id` header must be present. Without it the gateway can't attribute quota usage or log the caller.
2. `content-type-json` — POST/PUT/PATCH must declare `application/json`. Prevents silent payload mismatches.
3. `lowercase-paths` — path segments must be lowercase. Catches `GET /Users` or `/GetOrder` sneaking in.

Any violation returns 422 with the full violation list. The client shows each violation's rule ID and human-readable detail.

**Quota check** — after lint passes, the gateway calls `checkQuota(clientId)`. It pipelines three Redis commands against a sorted set (`quota:<clientId>`): prune stale entries, add the current request, count the set. If count > 10, the request is rejected with 429 + `Retry-After`. The UI has a "Flood ×12" button that fires 12 concurrent requests with the same client ID — quota kicks in around request 10 and the audit log shows 429s for the rest.

**Demo interactions** — three cases to explore:
1. **Happy path** — valid `X-Client-Id`, correct headers, under quota → 200 + data from the upstream, quota gauge decrements.
2. **Style violation** — uncheck "Send X-Client-Id" or "Content-Type: application/json" → 422, violation detail shown in the response panel and audit log.
3. **Quota exhaustion** — click "Flood ×12" → the first ~10 succeed (200), the rest get 429. The gauge hits zero and shows the reset countdown.

**Graceful degradation** — if Redis is not running, `getRedis()` catches the connection error and returns `null`. All quota checks short-circuit to "allowed: true" so the gateway keeps working (linting still enforces). The UI shows an amber warning banner directing you to `docker compose --profile cache up -d`.

## Tools

- **Fastify** — the HTTP server and routing layer. Its plugin architecture lets you register the entire gateway as a scoped sub-application at a path prefix, exactly as production gateways are structured.
- **ioredis** — the Redis client. Used here for the sorted-set sliding-window quota. Key methods: `pipeline()` for batching `ZREMRANGEBYSCORE` + `ZADD` + `ZCARD` in one round trip; `keys()` for bulk quota reset.
- **Zod** — validates the `upstream` query parameter so the route handler only ever sees `'users' | 'orders'`.
- **Redis sorted sets** — the data structure powering the sliding window. `ZADD key score member` inserts a timestamped entry; `ZREMRANGEBYSCORE key -inf windowStart` evicts old ones; `ZCARD key` counts the remainder. All three run in a pipeline so quota costs one RTT.
- **`redis-cli` (terminal)** — inspect quota state live: `ZRANGE quota:svc-frontend 0 -1 WITHSCORES` shows every timestamped entry in the window; `TTL quota:svc-frontend` shows expiry. Essential for debugging sliding-window edge cases.
- **Chrome DevTools → Network** — inspect `X-RateLimit-Remaining` and `Retry-After` response headers on every request; compare the 200 and 429 payloads side by side.
- **curl / HTTPie** — send raw requests to probe individual gateway rules without the UI: `curl -H "X-Client-Id: test" http://localhost:4000/api/pocs/api-design.L09/proxy?upstream=users` — fastest way to confirm a violation fires correctly.
- **`GET /audit`** — the gateway's own observability endpoint. In production this feeds a SIEM or a Datadog log pipeline; here it's polled by the React client to populate the audit table.
- **`GET /health`** — the liveness/readiness probe. Returns 503 + a human hint when Redis is down; production load-balancers use this to pull a gateway instance from rotation.
