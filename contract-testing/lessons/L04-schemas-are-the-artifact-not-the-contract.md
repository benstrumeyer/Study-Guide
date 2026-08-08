# L04 — Schemas Are the Artifact, Not the Contract

## Intuition

You inherit a service. Someone hands you `openapi.yaml`, 900 lines, fully typed, examples for every field. You breathe a sigh of relief — "at least the contract is documented." Then in week two you learn: calling `POST /orders` twice with the same idempotency key sometimes creates two orders (it's not actually idempotent, despite the header). Calling `DELETE /orders/{id}` returns `204` before the downstream inventory-release event has actually fired, so a client that immediately re-queries inventory sees stale data. `GET /orders?status=pending` is *usually* sorted by creation time but under high load falls back to an unordered index scan. None of this is in the schema. All of it is contract.

The schema told you the shape of the door. It did not tell you what's on the other side of it, how long it takes to open, or whether you can slam it twice without breaking something.

This lesson draws the line precisely: a schema is a necessary, high-leverage *artifact* for describing shape — and shape is exactly the part that's cheap to validate mechanically, diff automatically, and version formally. But "contract" (as L01 defined it — what a real consumer actually depends on) is bigger than shape. It includes side effects, ordering, idempotency, rate limits, and error semantics — none of which a type system captures. Treating the schema as if it *were* the whole contract is how teams end up "fully typed" and still get paged.

## What's actually happening

A schema is a formal, machine-checkable description of the **shape** of an interface: field names, types, nullability/optionality, enum values, required-vs-optional, request/response structure, status codes as a set. Four dominant formats, each tied to a wire protocol:

| Format | Wire protocol | Shape it describes |
|---|---|---|
| OpenAPI (Swagger) | REST/HTTP+JSON | paths, methods, request/response bodies, headers, status codes |
| JSON Schema | Any JSON payload | structural validation rules for a JSON document |
| Protocol Buffers (`.proto`) | gRPC / binary | message field numbers, types, service RPC signatures |
| GraphQL SDL | GraphQL | types, fields, queries/mutations/subscriptions, resolvers' declared shape |

What all four have in common: they answer "what does a valid message look like," and a machine can check "does this concrete request/response conform." That's their power — you get **automated verification for free**: schema validators, codegen, linters, diff tools. That's also their exact boundary. A JSON Schema validator will happily pass a `DELETE` response that returns `204` while quietly leaving the resource half-deleted, because "half-deleted" isn't a shape, it's a behavior.

**Why schema-as-contract-artifact matters (the shared source of truth):**

Once a schema is the *agreed, versioned artifact* between provider and consumer teams, three things become possible that aren't possible with tribal knowledge or hand-read source code:

1. **Codegen** — client SDKs and server stubs generated from the same file, eliminating an entire class of "I read the field name wrong" bugs.
2. **Mechanical diffing** — you can `diff` two versions of a schema and get a structured list of what changed (see L02's taxonomy). This is the machine-checkable precursor to automated breaking-change detection (L07 territory, foreshadowed here).
3. **A single reviewable PR** — a schema change is a code review artifact. A team can require sign-off on `openapi.yaml` changes the same way they require sign-off on a migration. Behavior changes rarely get this treatment because they're not concentrated in one file.

**Why schema versioning is deliberate, not incidental:**

A schema isn't just written once — it evolves, and the version scheme communicates *how much trust a consumer can place in "nothing broke."* Three common approaches:

- **File/path versioning** (`/v1/orders`, `/v2/orders`) — coarse-grained, whole-API major version. Simple, but forces consumers to migrate an entire surface at once even if only one field changed.
- **Semver on the schema document itself** (`info.version: 2.3.1` in OpenAPI) — MAJOR.MINOR.PATCH where MAJOR = breaking, MINOR = additive/non-breaking, PATCH = doc/description fixes only. This is the version of the *artifact*, and it should be driven mechanically by a diff tool, not by a human's guess (this is the seed for L07's CI gate).
- **Per-field/per-message versioning** (protobuf field numbers, GraphQL deprecation directives) — the schema format itself has compatibility rules baked in (e.g., protobuf field numbers are never reused; GraphQL fields are additive by default and removal requires an explicit `@deprecated` lifecycle). This pushes compatibility discipline into the format itself rather than relying on a human-maintained version number.

The version number is a promise. "This is 2.4.0, up from 2.3.0" should mean, mechanically and provably, "nothing that validated against 2.3.0 stops validating against 2.4.0." That promise is exactly backward compatibility (L03) restated as a versioning policy.

**What a schema can never capture — the behavioral gap:**

This is the crux of the lesson. Walk through each category concretely:

- **Side effects.** `POST /orders/{id}/cancel` returns `200 { status: "cancelled" }`. The schema says nothing about whether this also: reverses a payment capture, releases inventory, sends a cancellation email, fires a `order.cancelled` event to a queue, or does none of these until an async worker picks it up. A consumer polling for "is the refund done" has no schema-derived way to know when it's safe to check.
- **Ordering guarantees.** `GET /accounts/{id}/transactions` — is the array sorted newest-first, oldest-first, or by no guaranteed order at all? JSON Schema can constrain that it's an array of transaction objects. It cannot say "sorted by `created_at` descending, stable across pagination." If the provider changes the underlying index and the order silently shifts, every schema validator on earth still passes.
- **Idempotency.** A `PUT` is idempotent by HTTP convention, but conventions aren't enforcement. Does calling `PUT /orders/{id}` twice with the same body produce the same final state with no duplicate side effects (e.g., no double-charging on retry)? Nothing in the OpenAPI spec verifies this — it has to be a documented, and separately tested, promise.
- **Rate limits.** `429` might be in the schema's set of possible status codes. The actual limit — 100 req/min per API key, sliding window vs. fixed window, whether burst is allowed — is not expressible in OpenAPI's type system (you can bolt on an `x-rate-limit` vendor extension, but it's not enforced or validated by any standard tool):

```yaml
x-rate-limit:
  requests: 100
  window: 60s
  policy: sliding
```

- **Error semantics.** The schema might declare `400`, `404`, and `500` as possible responses with a shared `ErrorResponse` shape. It does not say: is `404` returned for "resource never existed" and also for "resource existed but you're not authorized to see it" (a common security-by-obscurity pattern)? Is a `500` ever retriable, or does retrying a `500` on this endpoint risk a duplicate side effect? Those are the questions that actually change how a client is written, and they live entirely outside the schema.

The pattern across every example: schemas describe *structure of data at rest* (the shape of a request or a response, frozen at one instant). Contracts describe *behavior over time* (what happens when you call it, what happens when you call it again, what order things happen in, what you can rely on under load). A type system, by construction, cannot express "and don't do this twice."

## The workflow

1. **Pick the endpoint that actually has consumers.** Not a toy — one with at least one real caller you can name (internal service or external partner). This grounds the whole exercise in L01's definition of contract: what a real consumer depends on.
2. **Write the schema for its current, real behavior** — not the aspirational future version. If the endpoint accepts a field the docs don't mention but a client relies on, put it in the schema. The schema must describe reality, not intent.
3. **Assign it a version and pick a version scheme.** State explicitly which scheme (semver on the doc, path versioning, or field-level) and what MAJOR/MINOR/PATCH (or equivalent) will mean for future changes to *this specific artifact*.
4. **Now write down everything you just described that the schema can't express.** Walk the five categories — side effects, ordering, idempotency, rate limits, error semantics — against your actual endpoint. Don't invent hypotheticals; interrogate the real implementation (read the handler code, check what it actually does on a retry, check whether the queue write happens before or after the response is sent).
5. **For each behavioral rule you find, note how someone would actually verify it** (a note for later lessons: this is precisely the seam where a contract test picks up where schema validation stops — L06 formalizes "provider verification" against exactly this kind of list).
6. **Bump the schema version deliberately** the next time you touch the endpoint, and cross-check: did the change require an update to the behavioral appendix too? A field addition might be schema-only; changing what happens on retry is appendix-only; changing a status code's meaning is both.

## Produce the artifact

Below is a versioned OpenAPI fragment for one real-shaped endpoint — `POST /orders/{orderId}/cancel` on an order-management service — followed by the behavioral contract appendix that names what the schema doesn't say.

```yaml
# orders-api.openapi.yaml
openapi: 3.0.3
info:
  title: Orders API
  version: 2.3.0          # semver on the schema artifact itself
  description: >
    Version scheme: MAJOR bumps on any breaking change per the taxonomy
    in L02 (field removal, type narrowing, required-field addition,
    status-code removal). MINOR bumps on additive/non-breaking changes
    (new optional field, new enum value, new endpoint). PATCH is
    docs/description only. Enforced by schema-diff in CI (see L07).

paths:
  /orders/{orderId}/cancel:
    post:
      operationId: cancelOrder
      summary: Cancel an existing order
      parameters:
        - name: orderId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [reason]
              properties:
                reason:
                  type: string
                  enum: [customer_request, fraud_review, out_of_stock]
                idempotencyKey:
                  type: string
                  description: >
                    Client-generated key. See behavioral appendix
                    section 2 — this field's presence in the schema
                    does NOT by itself guarantee idempotent behavior.
      responses:
        '200':
          description: Order successfully transitioned to cancelled
          content:
            application/json:
              schema:
                type: object
                required: [orderId, status, cancelledAt]
                properties:
                  orderId:
                    type: string
                    format: uuid
                  status:
                    type: string
                    enum: [cancelled]
                  cancelledAt:
                    type: string
                    format: date-time
        '409':
          description: Order is not in a cancellable state
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'
        '404':
          description: Order not found, OR caller not authorized to view it
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ErrorResponse'

components:
  schemas:
    ErrorResponse:
      type: object
      required: [code, message]
      properties:
        code:
          type: string
        message:
          type: string
```

```markdown
# Behavioral Contract Appendix — POST /orders/{orderId}/cancel
# Applies to schema version 2.3.0. Update this file in lockstep with
# any schema change that touches this endpoint's semantics.

## 1. Side effects (not expressible in the schema)
On a 200 response, the following happen, in this order, SYNCHRONOUSLY
before the response is returned:
  - Order row transitions `pending|confirmed -> cancelled`.
  - Payment capture (if any) is reversed via the Payments service.
On a 200 response, the following happen ASYNCHRONOUSLY, AFTER the
response is returned (do not assume these are done when you get 200):
  - Inventory release event (`order.cancelled`) is published to the
    `orders` topic. Typical lag: under 2s, no upper bound guaranteed.
  - Cancellation confirmation email is queued (best-effort, may fail
    silently — do not build user-facing logic that depends on it).

## 2. Idempotency
`idempotencyKey` is accepted but NOT currently enforced server-side.
Calling this endpoint twice with the same key and the same orderId
on an already-cancelled order returns 409, NOT a replayed 200. This
means retries on network timeout are safe (worst case 409, not a
double side effect) but the endpoint is idempotent by accident of
state transition, not by idempotency-key deduplication. Do not port
this assumption to other endpoints.

## 3. Ordering guarantees
N/A for this endpoint (single-resource operation, no list response).

## 4. Rate limits
100 requests/min per API key, sliding window. Exceeding returns 429
with `Retry-After` header (not currently in the formal schema — add
in a future MINOR bump). Bursts up to 20 req/sec are absorbed; sustained
bursts trip the limiter within ~3s.

## 5. Error semantics
- 404 is returned both for "order does not exist" and "order exists
  but belongs to a different account" (deliberate, avoids leaking
  existence of other accounts' orders — do not treat 404 as proof
  the ID is unallocated).
- 409 is NOT retriable — the order will not become cancellable by
  waiting and retrying; the caller must check current order status
  via GET /orders/{orderId} before deciding next action.
- 5xx IS safely retriable for this endpoint specifically, because
  side effect ordering in section 1 means a 5xx before the payment
  reversal step leaves the order in its prior state (no partial
  cancellation is possible — verified by provider integration test
  `OrderCancelAtomicityTest`).
```

## Pitfalls

- **"Fully typed" mistaken for "fully specified."** A team with 100% OpenAPI coverage and strict linting can still ship a change that breaks every consumer, because the break was behavioral (an endpoint that used to be synchronous became eventually-consistent) and no type changed at all.
- **Treating the schema's `description` fields as the behavioral contract.** Free-text descriptions in OpenAPI/JSON Schema are not machine-checked, get stale immediately, and nobody re-reads them on every PR. They're documentation, not contract. The appendix pattern above works specifically *because* it's a separate artifact that has to be deliberately updated — putting the same content in a YAML comment inside the schema just recreates the staleness problem with extra steps.
- **Confusing "the schema hasn't changed" with "nothing changed."** A provider can rewrite an endpoint's entire internal implementation — swap from synchronous to async processing, change a database index that silently changes list ordering, start rate-limiting where it didn't before — without touching a single line of the schema, and ship it as a non-event. The schema being stable is not evidence the contract is stable.
- **Versioning the whole API instead of the artifact's actual granularity.** Path-based versioning (`/v1`, `/v2`) is coarse: a one-field addition to one endpoint forces no version bump (good, it's additive) but a breaking change to one endpoint out of fifty forces every consumer of the untouched forty-nine to think about migration too, because the version label is API-wide. Prefer semver-on-the-document (or field-level versioning in protobuf/GraphQL) when consumers only use a subset of the surface.
- **Skipping the appendix because "we'll just write good tests."** Tests verify behavior exists at write-time. The appendix exists so a *new* engineer, six months later, adding a *new* consumer, can learn the idempotency/ordering/error rules without reading the handler source or waiting to get paged. Tests and appendix are complementary, not substitutes — L06 will show the appendix's rules as the literal source for what provider verification tests should assert.
- **Auto-generating the schema from code and calling it done.** Codegen-from-code (e.g., deriving OpenAPI from FastAPI/NestJS decorators) is great for keeping shape in sync, but it mechanically cannot generate the appendix — no decorator says "and this is not actually idempotent." The appendix is always a human-authored, deliberately-reviewed artifact.
- **Bumping PATCH for a behavior change because "the shape didn't change."** If a rate limit tightens from 1000/min to 100/min, no field in the schema changed — but a consumer that worked yesterday now gets 429s it's never seen. This is a contract break invisible to schema diffing. It belongs in the appendix, and arguably should trigger the same MAJOR-equivalent communication (changelog, deprecation notice) as a real breaking schema change, even though no automated diff tool will ever catch it.

## Terms used

- **Schema** — a formal, machine-checkable description of message *shape*: field names, types, required/optional, enums, status codes. Says nothing about behavior.
- **OpenAPI / Swagger** — the dominant schema format for REST/HTTP+JSON APIs; describes paths, operations, request/response bodies.
- **JSON Schema** — a general-purpose vocabulary for validating the structure of any JSON document; often embedded inside OpenAPI.
- **Protocol Buffers (protobuf)** — a binary serialization format with its own `.proto` schema language, used heavily with gRPC; field numbers (not just names) are part of the compatibility contract.
- **GraphQL SDL (Schema Definition Language)** — the type language for a GraphQL API's queries, mutations, subscriptions, and types.
- **Schema versioning** — a deliberate policy for how a schema's version number (or path segment) communicates the compatibility guarantee of a given change; commonly semver-on-the-document, path versioning, or field-level versioning.
- **Behavioral contract** — the set of rules a schema cannot express: side effects, ordering guarantees, idempotency, rate limits, and error semantics. What L01 calls "the contract" minus the part a schema captures.
- **Idempotency key** — a client-supplied token intended to let a provider deduplicate retried requests; its presence in a schema does not guarantee the provider actually enforces deduplication (see artifact section 2).
- **Codegen** — generating client SDKs or server stubs directly from a schema file, eliminating hand-transcription of field names and types.

## Going deeper

- ../api-design/_index.md — the broader discipline of designing the shape this lesson's schema captures; read for REST resource modeling and request/response design choices that precede contract concerns.
- ../api-design-beyond-rest/_index.md — schema formats and shape concerns for GraphQL, gRPC, and event-driven APIs, extending this lesson's four-format table.
- ../distributed-systems/_index.md — for the underlying reasons behind ordering guarantees, eventual consistency, and idempotency being hard in the first place (why section 1-3 of the appendix exist at all).
- ../domain-driven-design/_index.md — bounded contexts and the language of a domain often shape which behavioral rules (side effects, invariants) belong in a service's public contract versus its private implementation.
- ../microservices/_index.md — why independently-deployed services accumulate exactly this shape/behavior split at every boundary, motivating the whole contract-testing guide.
- Sibling lessons: ./L03-compatibility-two-directions-deploy-order.md for how the version bump policy here constrains deploy order; ./L05-consumer-driven-contracts.md and ./L06-provider-verification.md for how the appendix's rules become executable, verified-in-CI assertions instead of a markdown file someone forgets to update; ./L07-contract-tests-in-the-test-topology.md for where automated schema-diffing (mentioned in the versioning section above) actually gets wired into a CI gate.
