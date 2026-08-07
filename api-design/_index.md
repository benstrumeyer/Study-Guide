# API Design

## The ladder

1. [HTTP verb explorer](./lessons/L01-http-verb-explorer.md) — The request/response envelope — method, URL, headers, body — and the status codes and headers (201 + Location, 204 no body, 404 error envelope) that carry the meaning.
2. [CRUD routes & input validation](./lessons/L02-crud-todos.md) — One resource with GET/POST/PATCH/DELETE, correct explicit status codes, the route-param vs query-param vs body split, and schema validation at the boundary returning structured 400s.
3. [Resource modeling & pagination](./lessons/L03-resource-modeling.md) — Flat vs nested routes, one uniform RFC-7807-shaped error envelope, offset pagination's ghost-row bug vs keyset/cursor stability, plus field-selection allowlists and content negotiation.
4. [Idempotency keys](./lessons/L04-idempotency-keys.md) — Making POST safe to retry when the response is lost — client-generated keys, a server-side key-to-result store that replays instead of repeating work, proven by a ledger that stays at one charge.
5. [API versioning](./lessons/L05-api-versioning.md) — Evolving a shipped contract via URL prefix, version header, or content negotiation, with a translation layer over one shared store and Deprecation/Sunset/Link headers signaling the runway.
6. [Protocol choice: REST vs gRPC vs GraphQL](./lessons/L06-protocol-tradeoffs.md) — REST's HTTP-cacheability vs over-fetching, gRPC's schema-first binary HTTP/2 streaming, GraphQL's client-driven shape and N+1 trap, and OpenAPI as REST's machine-readable contract for typed codegen.
7. [Batch endpoints & long-running operations](./lessons/L07-batch-lro.md) — Best-effort batching with per-item results and 200/207/422 aggregate codes, and the 202-Accepted + poll-URL pattern for work that cannot finish inside the request.
8. [Realtime delivery](./lessons/L08-realtime-event-streams.md) — Polling, SSE, WebSockets, and webhooks compared as transports, a token-bucket rate limiter returning 429 + Retry-After, and a contract-test gate classifying breaking vs safe schema changes.
9. [API gateway platform](./lessons/L09-api-gateway-platform.md) — One door enforcing ordered style-guide lint rules (422 with violations) and sliding-window quotas via a Redis sorted set, plus rules registry, audit log, health endpoint, and deliberate fail-open degradation.
10. [GraphQL Federation](./lessons/L10-federated-graph.md) — Independently-owned subgraphs composed into a supergraph via @key and @external entity resolution, with build-time schema composition and a query plan that sequences, parallelizes, and prunes subgraph fetches.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
</content>
