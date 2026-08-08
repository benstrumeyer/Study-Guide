# REST — Designing HTTP APIs: The Route Up

HTTP APIs are everywhere, but most developers learn REST by imitation rather than by understanding its underlying model. This ladder takes you from the foundational mental shift — resources, not endpoints — all the way to the architect's judgment of when REST is the wrong tool entirely. Each rung builds directly on the last. Work through the handles before climbing.

---

## 1. [Beginner] What REST Actually Is: Resources Over HTTP

**Cluster: The mental shift from "endpoints" to "resources".**

A REST API exposes named things (resources) addressed by URIs, and you act on them with a small fixed set of HTTP verbs. Client-server, request/response, and the request line (method + path) form the core unit of communication. Contrast the "verb-in-the-URL" RPC style (`/getUser`, `/createOrder`) with resource-oriented design (`/users`, `/orders`), where the verb is the HTTP method and the noun is the path.

**Handle:** Take three RPC-style routes you've written (e.g. `/createUser`, `/getUserOrders`, `/deleteOrder`) and rewrite them as resources + verbs (`POST /users`, `GET /users/{id}/orders`, `DELETE /orders/{id}`). Write one sentence explaining what the "resource" is in each case.

---

## 2. [Beginner] URI Design and Resource Modeling

**Cluster: Designing readable, consistent URIs.**

Collections vs singletons vs sub-resources, plural nouns, hierarchy and nesting (`/users/{id}/orders`), when nesting becomes too deep, IDs vs slugs, path vs query parameters, and naming conventions (lowercase, hyphens, no file extensions, no trailing verbs). Model relationships carefully and avoid leaking your database schema — your table names and foreign keys are implementation details, not a public contract.

**Handle:** Design the full URI map for a small domain (e.g. a blog: posts, comments, authors, tags) on one page. List every collection and item path, mark which relationships are nested vs referenced by ID, and justify each nesting decision in a phrase.

---

## 3. [Novice] HTTP Methods and Status Codes: Honoring the Contract

**Cluster: The precise semantics of GET, POST, PUT, PATCH, DELETE, and the safe/idempotent properties of each.**

Safe methods (GET, HEAD) have no side effects and may be prefetched or cached freely. Idempotent methods (PUT, DELETE, and GET) can be retried without changing the outcome beyond the first call — this matters enormously for retry logic and distributed systems. Choosing correct status codes across the 2xx/3xx/4xx/5xx families is equally important: 200 vs 201 vs 204, 400 vs 401 vs 403 vs 404 vs 409 vs 422, and never returning 200 with an error body. Use a `Location` header when returning 201 on resource creation.

```mermaid
flowchart TD
    A["Request handled"] --> B{"What happened?"}
    B -->|"Created new resource"| C["201 Created + Location header"]
    B -->|"Read succeeded"| D["200 OK"]
    B -->|"Update/replace succeeded, no body needed"| E["204 No Content"]
    B -->|"Resource not found"| F["404 Not Found"]
    B -->|"Validation failed"| G["422 Unprocessable Entity"]
    B -->|"Duplicate resource"| H["409 Conflict"]
```

*The status code you choose is a direct report of what happened server-side, not a formality.*

**Handle:** Build a status-code + method decision table for one resource's full lifecycle (create, read, update, replace, delete, plus three failure cases: "not found", "validation failed", "duplicate"). Mark each method safe/idempotent/neither and state why.

---

## 4. [Novice] Representations and Content Negotiation

**Cluster: A resource is separate from its representation.**

The same resource (`/users/42`) can be served as JSON, XML, or CSV — the URI names the thing, not the format. `Accept` and `Content-Type` headers carry the negotiation; the client declares what it can accept, the server picks from what it can produce and declares the result. Within JSON, establish consistent conventions: camelCase vs snake_case field names, dates as ISO-8601/RFC-3339 strings, how to handle money and large integers (avoid floating point), nulls vs omitted fields, and whether you wrap responses in an envelope (`{ "data": ... }`) or return raw objects. These choices become a stable public contract the moment you ship.

**Handle:** Write the canonical JSON representation for one resource and document its rules: naming convention, date format, how absent vs null is handled, and whether you wrap in an envelope. Then show the same resource negotiated to a second format — or explain why you only offer JSON and what that tradeoff costs you.

---

## 5. [Intermediate] Statelessness, Pagination, Filtering, and Sorting

**Cluster: Statelessness and the practical query layer for large collections.**

Statelessness means every request carries all the information needed to process it — no server-side session affinity, no sticky routing. This constraint is what makes horizontal scaling straightforward. For collections, you need a query layer: pagination (offset/limit is simple but drifts on inserts; cursor/keyset pagination is stable but harder to implement), filtering, sorting, field selection (sparse fieldsets to reduce payload), and communicating the next page to the client (Link headers, next cursor in the body, or total counts). Design query parameters that compose cleanly without accidentally becoming a full query language.

**Handle:** Design the collection-query contract for one large list endpoint: choose offset vs cursor pagination with a written rationale, define the filter/sort/field-selection parameters, and show an example request plus the paginated response shape (including how the client gets the next page).

---

## 6. [Intermediate] Caching, Conditional Requests, and Optimistic Concurrency

**Cluster: HTTP's built-in caching model and the ETag machinery that powers both caching and safe concurrent writes.**

`Cache-Control` directives (`max-age`, `no-store`, `private`, `public`) tell clients and intermediaries how long a response is fresh. `ETag` and `Last-Modified` are validators: on a re-request, the client sends `If-None-Match` or `If-Modified-Since`, and the server returns `304 Not Modified` (no body, saves bandwidth) if nothing changed. The same ETag validator doubles as an optimistic concurrency lock for writes: a `PUT` or `PATCH` sends `If-Match: "<etag>"`, and the server returns `412 Precondition Failed` if the resource was modified by someone else since the client last read it, preventing lost updates. Caching can live at the client, CDN, or reverse proxy — knowing which layer holds a stale copy is essential for debugging.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /resource
    S-->>C: 200 OK, ETag "abc123"
    Note over C,S: Later, client re-requests
    C->>S: GET /resource, If-None-Match "abc123"
    S-->>C: 304 Not Modified, no body
    Note over C,S: Client attempts a write against its stale copy
    C->>S: PUT /resource, If-Match "abc123"
    S-->>C: 412 Precondition Failed, resource changed since read
```

*The same ETag that saves bandwidth on reads also guards writes from clobbering someone else's change.*

**Handle:** Add HTTP caching to one read endpoint (set `Cache-Control` + emit an `ETag`, then demonstrate a `304` on a conditional re-request) and add optimistic concurrency to its update endpoint (require `If-Match`, return `412` on a stale write). Document the full request/response pair for each scenario.

---

## 7. [Advanced] Idempotency Keys, PATCH, Bulk Ops, and Error Formats

**Cluster: Making unsafe operations safe to retry, partial updates done right, and machine-readable errors.**

Network failures happen after the server processes a request but before the client receives the response — for non-idempotent POSTs (like charging a card or creating an order), this means retrying can duplicate side effects. Idempotency keys solve this: the client generates a unique key per logical operation, sends it in a header, and the server deduplicates on it for a window of time. For partial updates, PATCH is the right verb, but you must pick a patch format: JSON Merge Patch (RFC 7396) is simple and human-readable but cannot explicitly set a field to null in all cases; JSON Patch (RFC 6902) is a precise operation list (`add`, `remove`, `replace`) but verbose. Bulk operations that partially succeed need a clear response shape. Machine-readable error bodies via RFC 9457 (`application/problem+json`) — with `type`, `title`, `status`, `detail`, and per-field extensions — give API consumers something they can act on rather than just display.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: POST /orders, Idempotency-Key "xyz"
    S-->>C: 201 Created, order #42
    Note over C,S: Response lost in transit, client retries
    C->>S: POST /orders, Idempotency-Key "xyz"
    S-->>C: 201 Created, order #42, deduplicated, no new order
```

*The server never learns whether the first response was lost, only that the key was already seen.*

**Handle:** Specify three things for one write-heavy resource: (1) an idempotency-key flow for create with the deduplication behavior documented, (2) a PATCH contract naming which patch format you chose and why, and (3) a `problem+json` error body covering a validation failure with per-field detail.

---

## 8. [Advanced] Auth, Rate Limiting, and the API Security Surface

**Cluster: Authentication, authorization, and the controls that keep an API from being weaponized.**

Authentication answers "who are you?" (Bearer tokens in the `Authorization` header); authorization answers "what are you allowed to do?" (scopes, roles, resource ownership). OAuth 2.0 is the standard delegation framework for third-party access — the authorization code flow, scopes, and the distinction between short-lived access tokens and longer-lived refresh tokens are the concepts to internalize; the exact parameter names and endpoint URLs should be verified against current provider docs. API keys are simpler for machine-to-machine clients but carry their own lifecycle and rotation concerns. JWTs are stateless (no lookup), which is convenient, but revocation is genuinely hard — understand the tradeoff before defaulting to them. Rate limiting and throttling protect the service: `429 Too Many Requests` with a `Retry-After` header and rate-limit headers tells clients how to back off gracefully. Never leak internal details in error messages; ensure HTTPS everywhere; scope permissions as narrowly as possible to the resource. Note: verify specific OAuth flows, JWT library behavior, and rate-limit header conventions against current provider/framework documentation — these details shift.

**Handle:** Define the auth and protection model for an API: pick a token scheme with rationale, list the scopes/permissions for two resources, and design the full rate-limit response (status, headers, `Retry-After`) plus what an unauthorized (401) vs forbidden (403) response looks like and why they are different.

---

## 9. [Expert] Versioning, Evolution, and the Richardson Maturity Model

**Cluster: Evolving an API without breaking clients, and mapping how "RESTful" an API actually is.**

A breaking change is anything that forces existing clients to update: removing a field, renaming a field, changing a field's type, changing a status code, or removing an endpoint. Non-breaking changes are additive: new optional fields, new endpoints, new optional query parameters. Additive evolution lets you avoid versioning for a long time — if you're careful. When you do version, the three common strategies are URI versioning (`/v2/users`, simple and visible), header/media-type versioning (cleaner URIs, harder to test in a browser), and "never version" via strict additive-only discipline. Deprecation requires communication: sunset headers, documentation, and a reasonable migration window. HATEOAS (Hypermedia as the Engine of Application State) takes this further: responses include links and link relations so clients discover what transitions are available rather than hardcoding URLs. The Richardson Maturity Model maps the RESTfulness spectrum from Level 0 (one endpoint, one verb, RPC over HTTP) through Level 1 (multiple resources), Level 2 (HTTP verbs and status codes used correctly), to Level 3 (hypermedia controls) — most production APIs target Level 2.

```mermaid
flowchart TD
    L0["Level 0<br/>One endpoint, one verb<br/>(RPC over HTTP)"] --> L1["Level 1<br/>Multiple resources"]
    L1 --> L2["Level 2<br/>HTTP verbs + status codes used correctly<br/>(most production APIs)"]
    L2 --> L3["Level 3<br/>Hypermedia controls (HATEOAS)"]
```

*Each level is a stricter commitment to letting HTTP itself carry the meaning, culminating in responses that tell clients what they can do next.*

**Handle:** Pick a real breaking change (e.g. renaming a field or splitting a resource) and write the migration: classify it as breaking, choose a versioning strategy with rationale, and write the deprecation plan (what you communicate, when, and how long you maintain both). Separately, place an existing API of yours on the Richardson Maturity Model and justify the level with specific examples.

---

## 10. [Master] OpenAPI, API Governance, and Knowing When REST Is Wrong

**Cluster: Treating the API as a product, and the architect's judgment of paradigm fit.**

OpenAPI (formerly Swagger) is the lingua franca for describing REST APIs: schema-first design means you write the spec before writing code, then generate documentation, client SDKs, server stubs, mocks, and contract tests from a single source of truth. Code-first generates the spec from annotations, which is faster to start but tends to produce messier specs. Linting your spec against an org-wide style guide (naming, error shapes, pagination contracts, versioning policy) is how you maintain consistency across many teams. At scale, webhooks fill the gap REST leaves for server-initiated events — you define the event schema, the consumer registers a URL, and the server POSTs to it. For paradigm fit: REST excels at resource-oriented CRUD with caching, broad client support, and human-debuggable HTTP. GraphQL is better when clients have very different data needs and over/under-fetching is a real cost (mobile clients vs dashboards against the same service). gRPC is better for low-latency, high-throughput, typed internal service-to-service communication with streaming needs. The decision is not religious — it is an engineering tradeoff anchored to your clients, your team's tooling, and your operational constraints.

**Handle:** Produce a one-page API design guideline document for a hypothetical org (naming, errors, pagination, versioning, auth defaults) anchored to an OpenAPI spec excerpt showing at least one endpoint with request/response schema and error responses. Then write a short decision memo choosing REST vs GraphQL vs gRPC for two concrete scenarios with explicit tradeoff reasoning (client diversity, latency budget, team tooling, operational maturity).
