# OpenAPI, API Governance, and Knowing When REST Is Wrong
> **The API as a product**: A governed spec drives docs, clients, and consistency; knowing which paradigm to pick is the architect's real job.

**Tier:** Master  ·  **Lesson handle:** Produce a one-page API design guideline document anchored to an OpenAPI spec excerpt, and write a short decision memo choosing REST vs GraphQL vs gRPC for two concrete scenarios with explicit tradeoff reasoning.

---

## Intuition

Imagine a city's electrical grid. In the early days, every building owner ran their own generator, picked their own voltage, and wired things however they liked. It worked — until you needed to connect buildings, share power across blocks, or bring in a new contractor who had to re-learn the local quirks from scratch. The moment electricity became infrastructure, someone had to standardize voltage, plugs, safety codes, and inspection procedures. Those standards did not eliminate engineering judgment — they freed engineers to focus on higher-level problems because the boring stuff was settled.

Your API is the same story. A single team can get away with informal conventions. Five teams writing endpoints against the same platform cannot. When the fourth team ships `/users/{id}/get_preferences` instead of `GET /users/{id}/preferences`, clients break, linters miss it, and someone on team three files a bug. A governed API — one where the spec *is* the contract, the style guide is enforced by tooling, and the deprecation policy is written down — is infrastructure. It lets many authors stay coherent without a committee meeting every time someone adds a field.

The other half of this rung is the architect's honest question: **should this even be REST?** REST is one tool. GraphQL is another. gRPC is a third. Senior engineers pick the right tool; junior engineers pick the familiar one. The decision memo you write in the artifact section forces you to reason about tradeoffs out loud, which is what interviewers and tech leads actually want to see.

---

## What's actually happening

### OpenAPI: spec-first vs code-first

OpenAPI (formerly Swagger) is a language-agnostic YAML or JSON document that describes your API's endpoints, request/response shapes, authentication, and documentation in a machine-readable format. That machine-readability is the whole point: the same spec file can generate:

- **Reference documentation** (Swagger UI, Redoc, Stoplight)
- **Client SDKs** in a dozen languages (openapi-generator, kiota)
- **Server stubs** so a team can start a new service from the contract
- **Mock servers** so frontend teams do not block on backend completion
- **Contract tests** that fail the CI build if the live server drifts from the spec
- **Style linting** (Spectral, vacuum) that flags `camelCase` field names when your org standard is `snake_case`

There are two philosophies for getting to an OpenAPI document:

**Code-first** means you write implementation code, annotate it (with decorators, comments, or framework hooks), and generate the spec from those annotations. FastAPI and Spring Boot do this well. The spec stays in sync automatically because it is derived from the code. The risk: if the annotations are messy, the spec is messy, and the spec is what third-party clients read.

**Spec-first** (design-first) means you write the YAML first, review it like a design document, and then generate server stubs and client SDKs from it. The spec is the source of truth; code is the artifact. This is harder to maintain discipline around — it is easy to implement something slightly different and not update the spec — but it forces API design to be deliberate. Teams building public APIs or APIs that multiple consuming teams depend on almost always end up spec-first.

In practice, most mature platforms start code-first for velocity and migrate toward spec-first as the API becomes load-bearing infrastructure. The important thing is that a single canonical spec exists, is versioned, and is tested against the live service.

### What an OpenAPI document contains

At the top level a spec has:

- **`openapi`** — the spec version (e.g., `"3.1.0"`)
- **`info`** — title, version, description, contact
- **`servers`** — base URLs for production, staging, sandbox
- **`paths`** — the actual endpoint definitions
- **`components`** — reusable schemas, responses, parameters, security schemes
- **`security`** — global default security requirements

Each path entry describes one or more HTTP operations. Each operation has parameters (path, query, header, cookie), a request body with a schema, and a set of possible responses, each with its own schema. Schemas are JSON Schema (in 3.1, full JSON Schema; in 3.0, a subset).

The power comes from `$ref` — you define a `UserResponse` schema once in `components/schemas` and reference it from twenty endpoints. Change the schema once, and every endpoint that references it is updated.

### Style linting and governance

Style linting is automated style-guide enforcement over the spec. Tools like **Spectral** let you write rules like:

- All paths must use `kebab-case`
- All `200` responses must reference a schema
- The `description` field is required on every operation
- Error responses must use the org-standard `application/problem+json` shape
- No inline schemas in responses — everything must be a `$ref`

These rules run in CI. A pull request that introduces a new endpoint must pass the linter before merge, just like unit tests. This is how many-author consistency works at scale: you do not rely on code review catching every naming deviation; you make violations fail the build.

### API governance at the platform level

Linting is necessary but not sufficient. Governance also means:

**A written API design guide.** Not a wiki page that one engineer maintains — a versioned document that teams cite, that has examples, and that explains the *why* behind each convention. The one-page version you produce in the artifact section is a minimal version of this.

**A design review process.** New APIs, or breaking changes to existing ones, go through a lightweight review before implementation. The reviewer is not a gatekeeper — they are checking for consistency with the platform contract. This catches problems at the cheapest moment: before the code is written.

**A deprecation policy.** Endpoints do not disappear overnight. The policy says: we announce deprecation via a `Deprecation` response header and sunset date (the IETF `Sunset` header is a real standard; verify current status in docs), we maintain deprecated endpoints for a stated period (six months, a year), and we remove them on the announced date. This lets client teams plan. Without a policy, every removal is a crisis.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Deprecated: Deprecation header + Sunset date announced
    Deprecated --> Removed: Sunset date reached, after notice period
    Removed --> [*]
```

*An endpoint is in exactly one of these states, and the sunset date is the only thing allowed to move it forward.*

**A changelog.** Machine-readable (keep a `CHANGELOG.md` with a consistent format) and communicated to consuming teams. Breaking changes get a migration guide.

### Webhooks and server-push in a REST platform

REST is request-driven: the client asks, the server answers. But many real use cases are event-driven: the server needs to push state changes to clients. For a REST platform, the standard solution is **webhooks** — the client registers a callback URL, and the server sends HTTP POST requests to that URL when events occur.

A well-governed webhook system needs:

- A subscription management API (`POST /webhooks`, `DELETE /webhooks/{id}`)
- A defined event envelope with a consistent shape (event type, timestamp, payload, delivery ID)
- Signature verification (HMAC over the payload with a shared secret, sent as a header) so clients can reject spoofed requests
- Retry logic with exponential backoff on delivery failure
- A delivery log API so clients can inspect failed deliveries
- An explicit event catalog in the spec or docs

```mermaid
sequenceDiagram
    participant Client
    participant Server
    Client->>Server: POST /webhooks (register callback URL)
    Note over Server: Event occurs
    Server->>Client: POST callback URL, event envelope + HMAC signature
    Client->>Client: Verify HMAC signature
    alt Delivery fails
        Server->>Client: Retry with exponential backoff
    end
```

*The client registers once, then the server pushes events out of band, signing each one so the client can reject spoofed requests.*

OpenAPI 3.1 added a first-class `webhooks` section in the spec document so you can document the shape of the payloads your server will send, not just the endpoints clients call.

### The Richardson Maturity Model as a vocabulary

Rung 9 introduced the Richardson Maturity Model. At the master tier you use it as a communication tool in governance: when a new team ships an API, you can say "this is level 1 — you have resources but you are not using HTTP methods correctly" and the team understands immediately. The model also sets expectations for the platform: "our baseline is level 2; hypermedia is optional but recommended for discovery APIs."

### Paradigm selection: the architect's real job

This is where the lesson earns the "Master" tier label. REST, GraphQL, and gRPC each solve a real problem. Picking the wrong one costs months of retrofitting. Here is the durable model for the decision:

**REST shines when:**
- Resources map cleanly to URLs (CRUD-heavy domains)
- The API is public or consumed by third parties — HTTP is universal, REST is the lowest-friction interoperability story
- Caching matters — HTTP caching infrastructure works out of the box
- The consumer base is heterogeneous (browsers, mobile, CLI tools, partner integrations)
- Simple operational model — HTTP is easy to debug, load-balance, and monitor

**GraphQL shines when:**
- Clients have very different data needs for the same underlying resource (a mobile client needs 3 fields; a dashboard needs 30)
- Over-fetching and under-fetching are real pain — the client-driven query model eliminates both
- The product team iterates UI frequently and does not want to coordinate backend changes for every new view
- The schema doubles as documentation and type-checking for frontend teams
- You have a complex graph of interconnected types and the client needs to traverse relationships flexibly

**GraphQL's costs (be honest about these):**
- Caching is harder — POST to a single endpoint breaks URL-level HTTP caching; you need client-side or CDN-level query caching
- Authorization is more complex — field-level access control is harder than endpoint-level
- N+1 query problems require DataLoader patterns
- Tooling for rate limiting and observability is less mature than REST
- A bad query can accidentally ask for an enormous response; depth and complexity limits are necessary

**gRPC shines when:**
- Service-to-service communication inside a data center or private network
- Low latency and high throughput matter — binary protobuf encoding is smaller and faster to serialize than JSON
- Bi-directional streaming is needed (real-time feeds, long-lived connections)
- Strong typing across service boundaries is valuable — the `.proto` file is a strict contract
- You control both client and server (gRPC is not universal; browser support requires gRPC-Web or a transcoding proxy)

**gRPC's costs:**
- Not human-readable — debugging requires tooling (grpcurl, Postman gRPC, Buf Studio)
- Browser support is limited without a proxy layer
- Schema evolution requires care with field numbering in protobuf
- Operational complexity — you need to manage proto files, code generation pipelines

**The decision framework in plain language:**

Ask three questions in order:

1. **Who are the clients?** Public/third-party/browser → REST almost always. Internal services → gRPC is worth evaluating. Mobile with complex views → GraphQL is worth evaluating.
2. **What is the data model?** Resource-shaped CRUD → REST. Graph of interconnected types with variable client needs → GraphQL. Typed method calls on services → gRPC.
3. **What are the operational constraints?** Caching critical → REST. Latency and throughput critical in a controlled network → gRPC. Developer velocity and flexible queries → GraphQL.

The answers rarely all point the same way. That is fine — the memo articulates which tradeoffs you are accepting.

```mermaid
flowchart TD
    Q1{"Who are the clients?"}
    Q1 -->|"Public / third-party / browser"| A1["REST, almost always"]
    Q1 -->|"Internal services"| A2["gRPC worth evaluating"]
    Q1 -->|"Mobile, complex views"| A3["GraphQL worth evaluating"]

    Q2{"What is the data model?"}
    Q2 -->|"Resource-shaped CRUD"| B1["REST"]
    Q2 -->|"Graph, variable client needs"| B2["GraphQL"]
    Q2 -->|"Typed method calls on services"| B3["gRPC"]

    Q3{"What are the operational constraints?"}
    Q3 -->|"Caching critical"| C1["REST"]
    Q3 -->|"Latency/throughput critical, controlled network"| C2["gRPC"]
    Q3 -->|"Developer velocity, flexible queries"| C3["GraphQL"]
```

*Three independent questions, each casting a vote — the memo weighs the votes rather than expecting them to agree.*

---

## The workflow (copy this)

**Step 1: Establish the spec as the source of truth.**
Pick spec-first or code-first. Document the choice. If code-first, add a CI step that generates the spec and commits it; if the generated spec differs from the committed one, the build fails. If spec-first, add a contract test that hits the live service and validates it against the spec.

**Step 2: Write the design guide.**
One page. Cover: naming conventions, error format, pagination contract, versioning strategy, auth defaults. This is the document new teams read before designing endpoints. Version it like code.

**Step 3: Instrument a linter.**
Add Spectral (or equivalent) to CI. Start with the built-in `oas` ruleset. Add org-specific rules one at a time; do not add 40 rules on day one or teams will disable the linter. Prioritize: naming, required descriptions, error shape.

**Step 4: Define the deprecation policy.**
Write it down: notice period, `Deprecation` header, sunset date, removal process. Add a linter rule that flags endpoints with a `deprecated: true` marker but no `x-sunset-date` extension.

**Step 5: Design the webhook system (if needed).**
Define the subscription API, the event envelope schema, and the signature verification scheme. Document the event catalog in the spec using the `webhooks` section. Add delivery retry behavior to the runbook.

**Step 6: Make the paradigm selection.**
For any new initiative, write a one-page decision memo. State the use case, list the three or four decision-relevant tradeoffs, name the winner and what you are accepting by not choosing the alternatives.

**Step 7: Generate everything from the spec.**
Docs: point your doc host at the spec. Client SDKs: run the generator in CI on spec changes. Mock server: stand one up for frontend teams from day one. Contract tests: run on every deployment.

---

## Produce the artifact

### Artifact A: One-page API design guideline (Acme Corp)

```
ACME CORP — API DESIGN GUIDELINES v1.0
=======================================

NAMING
- Paths: plural nouns, kebab-case.  /payment-methods, /order-items
- Path parameters: camelCase.  /users/{userId}
- Query parameters: camelCase.  ?pageSize=20&sortBy=createdAt
- JSON fields: camelCase throughout.
- Boolean fields: is/has prefix.  isActive, hasExpired

HTTP METHODS
- GET   — read, safe, idempotent, cacheable
- POST  — create or trigger non-idempotent action
- PUT   — full replacement, idempotent
- PATCH — partial update via JSON Merge Patch (RFC 7396)
- DELETE — remove, idempotent

STATUS CODES (minimum set)
- 200 OK, 201 Created (include Location header), 204 No Content
- 400 Bad Request, 401 Unauthorized, 403 Forbidden,
  404 Not Found, 409 Conflict, 422 Unprocessable Entity,
  429 Too Many Requests, 500 Internal Server Error

ERROR FORMAT  (application/problem+json — RFC 9457)
{
  "type": "https://errors.acme.com/validation-failed",
  "title": "Validation Failed",
  "status": 422,
  "detail": "The 'email' field is not a valid email address.",
  "instance": "/users",
  "traceId": "abc123"
}
All 4xx and 5xx responses MUST use this shape.

PAGINATION
- Cursor-based for all collection endpoints.
- Request:  ?limit=20&cursor=<opaque_string>
- Response: { "data": [...], "nextCursor": "...", "hasMore": true }
- Maximum page size: 100.  Default page size: 20.

VERSIONING
- URL-path major version prefix: /v1/, /v2/
- Minor/patch changes are additive (non-breaking) and require no version bump.
- Breaking changes require a new major version and a migration guide.
- Deprecated endpoints must carry:
    Deprecation: true
    Sunset: <ISO 8601 date>
  Minimum notice period before removal: 6 months.

AUTH DEFAULTS
- All endpoints require Bearer token auth unless explicitly documented as public.
- OAuth 2.0 with short-lived access tokens and refresh tokens.
- Scopes: read:<resource>, write:<resource>, admin:<resource>.
- Rate limit headers on every response: X-RateLimit-Limit,
  X-RateLimit-Remaining, X-RateLimit-Reset.

WEBHOOKS
- Subscription: POST /webhooks  →  { url, events[], secret }
- Envelope: { eventType, eventId, occurredAt, data }
- Signature: X-Acme-Signature: sha256=<HMAC-SHA256 of raw body>
- Retry: exponential backoff, up to 72 hours.
```

### Artifact B: OpenAPI spec excerpt anchored to the guidelines

```yaml
openapi: "3.1.0"
info:
  title: Acme Payments API
  version: "1.0.0"
  description: |
    Payment resource management. See Acme API Design Guidelines v1.0.
servers:
  - url: https://api.acme.com/v1
    description: Production
  - url: https://api.sandbox.acme.com/v1
    description: Sandbox

security:
  - bearerAuth: []

paths:
  /payment-methods:
    get:
      operationId: listPaymentMethods
      summary: List payment methods for the authenticated user
      tags: [PaymentMethods]
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            minimum: 1
            maximum: 100
            default: 20
        - name: cursor
          in: query
          schema:
            type: string
      responses:
        "200":
          description: Paginated list of payment methods
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PaymentMethodPage"
        "401":
          $ref: "#/components/responses/Unauthorized"
        "429":
          $ref: "#/components/responses/TooManyRequests"

    post:
      operationId: createPaymentMethod
      summary: Add a new payment method
      tags: [PaymentMethods]
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreatePaymentMethodRequest"
      responses:
        "201":
          description: Payment method created
          headers:
            Location:
              schema:
                type: string
              description: URL of the created payment method
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PaymentMethod"
        "400":
          $ref: "#/components/responses/BadRequest"
        "422":
          $ref: "#/components/responses/UnprocessableEntity"

  /payment-methods/{paymentMethodId}:
    parameters:
      - name: paymentMethodId
        in: path
        required: true
        schema:
          type: string
    get:
      operationId: getPaymentMethod
      summary: Retrieve a payment method by ID
      tags: [PaymentMethods]
      responses:
        "200":
          description: Payment method detail
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/PaymentMethod"
        "404":
          $ref: "#/components/responses/NotFound"

webhooks:
  payment.completed:
    post:
      summary: Fired when a payment reaches terminal success state
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/PaymentCompletedEvent"
      responses:
        "200":
          description: Webhook received

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    PaymentMethod:
      type: object
      required: [id, type, isDefault, createdAt]
      properties:
        id:
          type: string
        type:
          type: string
          enum: [card, bank_account, wallet]
        isDefault:
          type: boolean
        last4:
          type: string
          description: Last 4 digits; only present for card and bank_account types
        createdAt:
          type: string
          format: date-time

    PaymentMethodPage:
      type: object
      required: [data, hasMore]
      properties:
        data:
          type: array
          items:
            $ref: "#/components/schemas/PaymentMethod"
        nextCursor:
          type: string
        hasMore:
          type: boolean

    CreatePaymentMethodRequest:
      type: object
      required: [type, token]
      properties:
        type:
          type: string
          enum: [card, bank_account, wallet]
        token:
          type: string
          description: Tokenized payment instrument from the client-side tokenizer
        isDefault:
          type: boolean
          default: false

    ProblemDetail:
      type: object
      required: [type, title, status]
      properties:
        type:
          type: string
          format: uri
        title:
          type: string
        status:
          type: integer
        detail:
          type: string
        instance:
          type: string
        traceId:
          type: string

    PaymentCompletedEvent:
      type: object
      required: [eventType, eventId, occurredAt, data]
      properties:
        eventType:
          type: string
          example: payment.completed
        eventId:
          type: string
        occurredAt:
          type: string
          format: date-time
        data:
          type: object
          properties:
            paymentId:
              type: string
            amount:
              type: integer
            currency:
              type: string

  responses:
    BadRequest:
      description: Bad request
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/ProblemDetail"
    Unauthorized:
      description: Missing or invalid authentication
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/ProblemDetail"
    NotFound:
      description: Resource not found
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/ProblemDetail"
    UnprocessableEntity:
      description: Validation failed
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/ProblemDetail"
    TooManyRequests:
      description: Rate limit exceeded
      headers:
        Retry-After:
          schema:
            type: integer
      content:
        application/problem+json:
          schema:
            $ref: "#/components/schemas/ProblemDetail"
```

### Artifact C: Decision memo for two concrete scenarios

```
PARADIGM SELECTION MEMO
Acme Platform — 2024-Q3

====================================================
SCENARIO 1: Customer-facing storefront data API
====================================================

USE CASE
The storefront mobile app and web app need product data, inventory
status, pricing, and personalized recommendations. The mobile app
needs a stripped-down product card (4 fields). The web app product
detail page needs 30+ fields plus related products and reviews.
A partner channel also consumes product data with yet another
field subset.

CANDIDATES EVALUATED: REST, GraphQL

DECISION: GraphQL

REASONING

Over/under-fetching is the dominant pain:
  REST forces us to either (a) build three bespoke endpoints, one
  per consumer shape — expensive to maintain — or (b) return the
  full 30-field document to mobile and eat the bandwidth and parse
  cost. GraphQL eliminates this: each client declares exactly what
  it needs in the query.

Product graph is non-trivial:
  Products have variants, variants have inventory, products have
  reviews, reviews have authors. Clients need to traverse this graph
  variably. REST requires n+1 requests or custom compound documents;
  GraphQL schema lets clients express the traversal in one query
  with DataLoader batching on the server.

Consumer heterogeneity:
  All three consumers (iOS, web, partner) can share one GraphQL
  endpoint. No per-consumer REST API to version independently.

TRADEOFFS WE ARE ACCEPTING
- HTTP caching: per-URL caching does not apply. We will use persisted
  queries and CDN-level query caching (normalized cache keys) to
  recover most of the benefit. This adds operational complexity.
- Field-level authorization: product price is visibility-controlled
  by customer tier. We will implement a directive-based auth layer
  (e.g., @hasScope). This must be reviewed carefully — it is more
  complex than endpoint-level auth.
- Complexity limits: we will enforce query depth and complexity
  scoring to prevent accidental or adversarial "fetch the whole
  graph" queries. Check current tooling docs for implementation.
- We are NOT using GraphQL for write operations (order placement,
  payment). Those remain REST — mutations that carry financial
  consequences are clearer as named REST endpoints with explicit
  idempotency keys (see L7 of this guide series).

====================================================
SCENARIO 2: Internal notification delivery microservice
====================================================

USE CASE
The notification service receives events from a dozen internal
services (order service, inventory service, risk service) and
fans them out to delivery channels (email, SMS, push). It needs
to handle roughly 50,000 events per second at peak, with p99
latency under 5ms for event ingestion. It is never called from
a browser. Both client and server are owned by the same team and
deployed in the same Kubernetes cluster.

CANDIDATES EVALUATED: REST, gRPC

DECISION: gRPC

REASONING

Latency and throughput are primary:
  At 50k events/second across a dozen callers, JSON parsing
  overhead is measurable. Protobuf serialization is substantially
  faster and produces smaller payloads. In a controlled internal
  network this matters; on a public internet endpoint the savings
  are less relevant relative to network latency.

Streaming is natural:
  Callers can open a bidirectional stream and send events as they
  occur. The notification service can send back delivery
  acknowledgements on the same stream. This maps directly to gRPC
  streaming; REST would require polling or WebSockets with
  significantly more application-level protocol design.

Tight typing across services:
  The event envelope is defined in a .proto file. Every service
  that emits events generates its client from the same proto.
  A field rename or type change is a compile-time error, not a
  runtime JSON parse failure. This is valuable when the team owns
  both sides of every call.

No browser consumers:
  The one constraint that would push us away from gRPC (browser
  clients) does not apply. All callers are server processes.

TRADEOFFS WE ARE ACCEPTING
- Debugging: gRPC traffic is not human-readable without tooling.
  We will add grpcurl to the developer toolbox and require
  structured logging of proto message IDs at service boundaries.
- Proto schema evolution: field numbers are permanent. We will
  enforce a proto style guide (never reuse field numbers, always
  use reserved for deleted fields) in code review.
- Operational overhead: proto compilation must be in the CI
  pipeline for every service that uses this API. We will use
  a shared proto repository and a buf.build CI integration to
  catch breaking changes. Verify current buf.build docs for setup.
- If we ever add a browser-based admin tool that needs to call
  this service directly, we will add a gRPC-Web or Connect
  transcoding layer at that time — not speculatively now.
```

---

## Pitfalls

**Pitfall 1: Treating OpenAPI as documentation, not the contract.**
Teams write the spec after the fact, from the implementation, without testing that the spec matches. The spec drifts. Clients trust the spec. Things break.
*Fix:* Run contract tests (Dredd, schemathesis, or a custom harness) on every deployment that hit the live service and validate responses against the spec. Make spec drift a CI failure, not a documentation problem.

**Pitfall 2: A style guide nobody reads because it lives in a wiki.**
Style guides written in Confluence accumulate dust. New engineers do not know they exist. Existing engineers do not update them when conventions evolve.
*Fix:* Version the style guide as code in the API repository. Link to it from the README and from the linter error messages. When a Spectral rule fires, the error message should include a link to the relevant section: "See API Guidelines §Naming."

**Pitfall 3: Adding too many linter rules too fast.**
A well-intentioned governance team adds 60 rules on day one. Teams find the linter noisy, disable it locally, and stop trusting it.
*Fix:* Ship with five rules that catch the most consequential violations (missing descriptions, wrong error format, unauthenticated endpoints). Add rules incrementally as pain points emerge. Every new rule should have a clear rationale.

**Pitfall 4: Choosing GraphQL because it is fashionable.**
GraphQL solves over/under-fetching and graph traversal problems. If your API is CRUD over five resource types and all consumers need roughly the same data, GraphQL adds complexity without benefit.
*Fix:* Before adopting GraphQL, list the concrete problems you are solving. If you cannot articulate "clients need X but REST would force us to Y," REST is probably fine.

**Pitfall 5: Choosing gRPC for a public API.**
gRPC requires HTTP/2, proto tooling, and code generation. Browser support without a proxy is limited. Partners and third parties will ask for REST or at minimum an HTTP/JSON transcoding layer.
*Fix:* gRPC is for internal service meshes. If the API will be consumed by external parties, REST (or GraphQL for the graph cases) is the right default. If you need gRPC internally and REST externally, a transcoding proxy (grpc-gateway, Cloud Endpoints) can bridge them — verify current tooling options against current docs.

**Pitfall 6: No deprecation policy means every removal is a fire drill.**
Without a stated notice period, removing an endpoint requires hunting down every consumer, negotiating migration timelines, and inevitably someone's integration breaks in production.
*Fix:* Write the policy before you ship the first public endpoint. State it in the style guide. Enforce it with a linter rule that flags missing Sunset dates on deprecated endpoints.

**Pitfall 7: Webhooks without signature verification.**
A webhook receiver that does not verify the HMAC signature will process any POST from anyone who knows the URL. This is a real attack surface.
*Fix:* Always sign webhook payloads and document the verification procedure. Make the X-Acme-Signature header required in the spec. Provide reference verification code in the docs.

**Pitfall 8: Generated clients treated as an afterthought.**
If SDK generation is manual and infrequent, clients get out of date. Developers stop trusting the generated client and write hand-rolled HTTP calls, defeating the point.
*Fix:* Generate clients in CI on every spec change. Publish them to a package registry automatically. Make the generated client the official, supported way to call the API.

---

## Terms used

**OpenAPI** — A language-agnostic specification format (YAML or JSON) for describing REST APIs, including endpoints, schemas, authentication, and documentation. Supersedes the Swagger specification.

**Spec-first (design-first)** — An API development approach where the OpenAPI spec is written and reviewed before implementation begins; code is generated from the spec.

**Code-first** — An approach where the spec is derived from annotations in the implementation code; the spec is an output of development, not an input.

**Spectral** — An open-source JSON/YAML linter that can enforce custom rule sets over OpenAPI documents. Used for API style governance in CI pipelines.

**Contract test** — A test that verifies a live service's responses conform to a stated spec or contract, distinct from unit or integration tests.

**$ref** — A JSON Reference pointer used in OpenAPI to reuse schema definitions from the `components` section.

**Webhooks** — An event delivery mechanism where the server sends HTTP POST requests to a client-registered callback URL when events occur, as opposed to the client polling for updates.

**HMAC-SHA256** — A message authentication code algorithm used to sign webhook payloads so receivers can verify authenticity.

**GraphQL** — A query language and runtime for APIs where clients specify exactly the data they need. Operates over a single endpoint; suited to graph-shaped data with heterogeneous consumer needs.

**gRPC** — A high-performance RPC framework using HTTP/2 and Protocol Buffers (protobuf) for transport and schema. Suited for typed, low-latency service-to-service communication.

**Protocol Buffers (protobuf)** — Google's binary serialization format, used as the schema and encoding layer for gRPC. More compact and faster to parse than JSON.

**Over-fetching** — Receiving more data from an API than the client needs; wasteful in bandwidth-constrained contexts. A motivator for GraphQL adoption.

**Under-fetching** — Receiving too little data from a single API call, requiring multiple round trips to assemble a complete view. Also a GraphQL motivator.

**N+1 problem** — In data fetching: loading a list of N items and then making N additional requests to fetch a related resource for each. Solved by batching (DataLoader in GraphQL, join queries in REST).

**DataLoader** — A batching and caching utility pattern (popularized by Facebook's reference implementation) that aggregates multiple individual data load requests into a single batch query.

**Deprecation policy** — An org-level agreement specifying how long deprecated APIs remain available, how removal is announced, and what migration support is provided.

**Sunset header** — An HTTP response header (`Sunset: <date>`) indicating when a deprecated endpoint will cease to be available. Referenced in IETF standards; verify current status.

**Richardson Maturity Model** — A scale from Level 0 to Level 3 characterizing how fully an HTTP API uses REST constraints (Level 3 includes hypermedia/HATEOAS).

**buf.build** — A schema registry and tooling platform for Protocol Buffers, providing linting, breaking change detection, and code generation for gRPC projects. Verify current feature set against docs.

---

## Going deeper

The canonical next steps from this rung branch in three directions based on what you will build:

**For OpenAPI and governance:** Read the OpenAPI 3.1 specification directly (the spec itself is readable and precise). Study the Spectral rule-writing guide to understand how to encode your org's conventions as code. Look at real public API design guides from Stripe, Twilio, and Adyen — these are published and represent years of production learning.

**For GraphQL:** The GraphQL specification at graphql.org is the ground truth. Study the Apollo Federation architecture if you need GraphQL across multiple backend services. Study the Relay specification for pagination conventions — even if you do not use Relay client-side, the conventions are sound.

**For gRPC:** Read the Protocol Buffers Language Guide (proto3) and the gRPC documentation. Study buf.build for schema registry and breaking-change detection. The Google Cloud APIs Design Guide (published publicly) shows how Google governs a large gRPC-based platform.

**The bridge to what comes after this series:** This ten-rung guide covered the design of an individual API and eventually the governance of a platform of APIs. The adjacent domain is **distributed systems design** — how services that expose these APIs coordinate, handle failures, maintain consistency, and scale. The concepts from this guide (idempotency, ETags, statelessness, event delivery) recur there, but at the system level rather than the endpoint level. That is the next ladder to climb.
