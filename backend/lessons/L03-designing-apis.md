# Level 3 · Designing APIs — REST, Contracts, and Versioning

## Where you are

Level 1 gave you the request/response loop cold — you can read a raw HTTP exchange byte by byte. Level 2 opened the black box between the socket and your code: routing, middleware, handlers, concurrency. You can now build a service with routes that work. What you cannot yet do — and what trips up nearly every engineer at exactly this point — is design the *set* of endpoints as something other than an accumulation of whatever felt convenient at the time. Level 3 is the discipline of treating your API as a contract: something you write down, something other people (other teams, other services, a mobile app you'll never see the code for) build against, and something you can change later without breaking them. The bar moves from "it works when I test it" to "a stranger can integrate against this without reading my source."

This builds directly on L2 — you have handlers; now you decide what they should look like as a coherent whole. It sets up L4: an API's job is to move data in and out, and the moment you ask "where does this data live and how do I keep it correct," you're doing persistence design. L3 hands L4 a clean, validated boundary to honor.

---

## The API as a contract

The single mental shift this level asks of you: an API is not "the routes I happen to have." It's a promise. The moment someone else writes code that calls your endpoint, you have made an implicit commitment about its shape, behavior, and stability. Break that commitment and their code breaks — often in production, without warning, because they had no reason to expect the ground to move.

This reframes almost every decision. "Should this field be `user_id` or `userId`?" is not a taste question, it's a contract question — pick one, document it, never waffle within the same API. "Can I just remove this field, nobody uses it" — you don't actually know that; you don't control every client. "Can I change what this endpoint returns when X happens" — only if you reserved the right to, in writing, in advance.

A staff engineer treats an API's public shape the way a language designer treats a stable ABI: additions are cheap, changes are expensive, removals are the most expensive thing you can do. The discipline is front-loading enough design thought that expensive changes stay rare.

In practice, "the contract" is a concrete artifact: an OpenAPI (Swagger) spec, or at minimum a written document listing every endpoint, its request shape, response shape, error shapes, and status codes. If you can't point at that artifact, you don't have a contract, you have a website that happens to return JSON.

## Resource modeling: nouns, not verbs

REST's foundational move is to model your domain as **resources** — nouns — addressed by URLs, and to use HTTP methods to express the verb. This sounds pedantic until you've worked with an API that got it backwards.

Compare two APIs for a task tracker:

```
Verb-shaped (wrong):
POST /createTask
POST /getTaskById
POST /updateTaskStatus
POST /deleteTask

Resource-shaped (REST):
POST   /tasks           -> create a task
GET    /tasks/{id}      -> fetch a task
PATCH  /tasks/{id}      -> update a task
DELETE /tasks/{id}      -> delete a task
```

The verb-shaped API forces every client to learn a bespoke vocabulary per action, and forces you to invent a new endpoint per verb (`archiveTask`, `restoreTask`, `duplicateTask`...). The resource-shaped API reuses four HTTP methods across an unbounded number of nouns. Once a client understands "a task is a resource at `/tasks/{id}`," they already know the shape for `/projects/{id}`, `/comments/{id}`, and everything you add later — the *pattern* is the API, not the individual endpoint.

Resource modeling means naming things as they exist in the domain: `tasks`, `projects`, `users`, `comments` — durable domain nouns, not `taskCreationRequest` or `taskStatusChange`. Collections are plural (`/tasks`), individual resources are collection-plus-identifier (`/tasks/42`). Relationships nest when the relationship is truly containment (`/projects/7/tasks`) but should usually flatten to the top-level collection with a filter when the resource has independent identity (`/tasks?project_id=7`) — you want to `GET /tasks/42` directly without knowing which project it's nested under.

A common pitfall: forcing every operation into CRUD when the domain has a real verb that doesn't reduce to create/read/update/delete. "Publish this post," "cancel this order," "refund this payment" are actions, not attribute updates. Two accepted patterns: model the action as a sub-resource (`POST /orders/42/cancellation` — treating "the act of cancelling" as a resource you create) or as a state transition (`PATCH /orders/42` with `{"status": "cancelled"}`, if transitions are validated server-side). Both are fine; `POST /cancelOrder?id=42` is not — that's the verb-shaped anti-pattern creeping back. Pick a convention and hold it across the whole API; the inconsistency costs more than which convention you picked.

## HTTP methods: safety and idempotency, not just tradition

You already know the methods exist. This level demands that you understand and *rely on* the two properties that make them meaningful: **safety** and **idempotency**.

- **Safe** means the method must not change server state. `GET`, `HEAD`, `OPTIONS` are safe — a client, proxy, browser prefetcher, or crawler can call them freely because nothing happens. If your `GET /tasks/42/delete` actually deletes the task, you have broken a promise every piece of HTTP-aware infrastructure relies on, and eventually a crawler or link-preview bot will delete your users' data for you.
- **Idempotent** means calling it once has the same effect as calling it N times. `GET`, `PUT`, `DELETE` are idempotent. `PUT /tasks/42 {"title": "Buy milk"}` sets the title — do it twice, same end state. `DELETE /tasks/42` twice: the second call may 404, but the *state* is identical. `POST` is neither safe nor (by default) idempotent: `POST /tasks` creates a new task every time — exactly what you want for "create," exactly what bites you on retry.

Why this is not academic: idempotency is what makes it *safe for a client to retry after a timeout*. A client sends `PUT /tasks/42`, the network times out before the response arrives, and the client has no idea whether the server processed the request. If the operation is idempotent, it can simply retry — worst case it repeats a no-op. If the operation is `POST /charges` and it is *not* idempotent, blindly retrying on timeout can charge the customer twice. This single property — can I safely retry this? — is why idempotency deserves this much attention, and why L7 (queues, workers, at-least-once delivery) leans on it just as hard: any system that might redeliver work needs the receiving operation to tolerate redelivery.

Method semantics, concretely:

| Method | Safe | Idempotent | Meaning |
|---|---|---|---|
| GET | yes | yes | Retrieve a representation, no side effects |
| HEAD | yes | yes | Like GET but headers only |
| PUT | no | yes | Replace the resource wholesale with the given representation |
| DELETE | no | yes | Remove the resource |
| PATCH | no | no (by convention, though it can be designed to be) | Apply a partial modification |
| POST | no | no | Create a new resource, or perform a non-idempotent action |

> **Common misconception:** "PATCH is idempotent because it's just an update." It isn't automatically. `PATCH /tasks/42 {"op": "increment_priority"}` is not idempotent — twice increments twice. `PATCH /tasks/42 {"priority": 3}` (a field-set) *is*. Idempotency depends entirely on whether the patch body describes a target state (idempotent) or a delta operation (not). Know which one you're building.

## Status-code discipline

Status codes are how your response tells the caller, without parsing the body, whose problem the outcome is. This is L1's load-bearing idea back with teeth: in L1 you learned what 200/404/500 mean; in L3 you have to *choose* correctly and *consistently* across dozens of endpoints — a much harder discipline than recognizing codes when you see them.

The families, applied with intent:

- **2xx — it worked.** `200 OK` for a successful GET/PATCH/PUT that returns a body. `201 Created` for a successful POST that created a resource — carrying a `Location` header pointing at the new resource's URL. `204 No Content` for a successful operation with nothing to return (a DELETE, or a PUT where you don't echo the body).
- **3xx — go elsewhere.** Less common in JSON APIs, but `304 Not Modified` matters for caching (paired with `ETag`/`If-None-Match`); redirects matter more at the web-app layer.
- **4xx — the caller's fault.** `400 Bad Request` for malformed input (unparseable JSON, wrong types). `401 Unauthorized` means "I don't know who you are" (missing or invalid credentials) — despite the name, it's about authentication. `403 Forbidden` means "I know who you are and you may not do this" — true authorization failure. `404 Not Found` for a resource that doesn't exist (or that the caller isn't allowed to know exists — some APIs deliberately return 404 instead of 403 to avoid leaking existence). `409 Conflict` for a state clash (unique-constraint collision, optimistic-locking version mismatch). `422 Unprocessable Entity` for input that's well-formed JSON but semantically invalid (a negative quantity, an email without an @). `429 Too Many Requests` for rate limiting.
- **5xx — your fault.** `500 Internal Server Error` for an unhandled exception. `503 Service Unavailable` when you're deliberately shedding load or a dependency is down.

```mermaid
flowchart TD
    A[Request handled] --> B{Did it succeed?}
    B -- yes, body to return --> C[200 OK]
    B -- yes, resource created --> D[201 Created + Location header]
    B -- yes, nothing to return --> E[204 No Content]
    B -- no --> F{Whose fault?}
    F -- server bug / dependency down --> G[500 / 503]
    F -- caller --> H{What went wrong?}
    H -- body unparseable / wrong types --> I[400 Bad Request]
    H -- no valid credentials --> J[401 Unauthorized]
    H -- authenticated but not allowed --> K[403 Forbidden]
    H -- resource doesn't exist --> L[404 Not Found]
    H -- state clash / version mismatch --> M[409 Conflict]
    H -- parses fine, semantically invalid --> N[422 Unprocessable Entity]
    H -- rate limited --> O[429 Too Many Requests]
```

**The takeaway: first split success/failure, then split whose fault it is — the same situation must map to the same code on every endpoint.**

The discipline is picking the *same* code for the *same* situation everywhere, every time. If `/tasks/999` (doesn't exist) returns 404 but `/projects/999` returns 200 with an empty body, you've handed every client an inconsistency to special-case — and inconsistency, not edge cases, is what makes an API hard to use. Write the status-code convention down once, in the contract; deviating requires a documented reason, not developer whim on a Tuesday.

> **Common misconception:** returning `200 OK` with an error described inside the JSON body (`"success": false`) is fine because the client reads the body anyway. It defeats the entire purpose of status codes — it forces every client to parse the body just to know if the call worked, and it breaks everything that inspects status codes generically (monitoring, retry logic, HTTP caches). If it failed, say so at the protocol layer.

## Request/response schema design

A schema is the explicit shape of what goes in and what comes out — field names, types, required versus optional, nesting. Designing it explicitly (rather than letting it fall out of whatever your ORM serializes) is what separates an API from an accidental object dump.

Concrete practices:

- **Never leak your database columns directly.** Your `tasks` table might have an internal `tenant_id` foreign key and a soft-delete flag. Your API response should include exactly the fields a client needs, named for the client's understanding, not your schema's. This is also your seam: L4 can change its internal schema freely as long as this response shape is preserved.
- **Be consistent about naming convention** (`snake_case` vs `camelCase`) — pick one, apply it everywhere, including nested objects and error bodies.
- **Distinguish "absent," "null," and "empty" deliberately.** A `PATCH` body should be able to express "leave this field alone" (absent) versus "set this field to null" (present, null) — conflating the two is a classic PATCH bug. A response returning `"tags": null` versus `"tags": []` forces branching client code either way; decide once and be consistent.
- **Wrap collection responses in an envelope with pagination metadata** rather than returning a bare array, so you can add fields to the envelope later (see pagination below).

Example response shape for a task resource:

```json
{
  "id": "task_9f2a",
  "title": "Buy milk",
  "status": "open",
  "project_id": "proj_44",
  "assignee_id": null,
  "created_at": "2026-07-01T14:32:00Z",
  "updated_at": "2026-07-01T14:32:00Z"
}
```

This is a deliberate, named shape — not "whatever fields the ORM model object happened to have." That distinction is the whole discipline.

## Input validation at the boundary

Validation belongs at the edge of your system, before any application logic runs, for one non-negotiable reason: everything past that boundary should be able to trust its inputs. If you validate scattered throughout the codebase — a little in the handler, a little in the service layer, a little accidentally enforced by a database constraint — no single place guarantees correctness, and the gaps between checks are where bugs and security holes live.

Practically: as soon as a request arrives, before touching the database or business logic, check that required fields are present, types match, and values are within allowed ranges/formats/enums; reject failures with a `400` or `422` and a specific, actionable error. Validate types (`priority` must be an integer, not `"high"`), formats (`email` must look like an email), business constraints expressible without a database round-trip (`quantity` must be positive), and — critically — **never trust anything from the client that determines identity or authorization**: a client must never be able to pass `"user_id": "someone_else"` and have it honored; that value comes from the authenticated session, never the request body.

This connects forward to L6: input validation is your first security boundary. An `id` confirmed to be a well-formed integer before it touches a query is part of what makes parameterized queries (L4) work as intended — validation and parameterization are complementary, not substitutes.

> **Common misconception:** "the frontend already validates this." Client-side validation is a UX nicety, not a security or correctness boundary — any client can be bypassed (curl, a modified mobile app, a malicious script). The server must independently re-validate everything, always.

## Structured, consistent error responses

Just as you commit to a status-code convention, commit to one **error envelope shape** and use it for every error response, regardless of endpoint or failure. A client that writes separate error-parsing code per endpoint has a fragile integration and a bad developer experience.

A reasonable envelope:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The 'priority' field must be an integer between 1 and 5.",
    "field": "priority"
  }
}
```

For multi-field validation failures, an array of field errors under the same envelope. The important properties: a machine-readable `code` (so client code can branch without string-matching prose), a human-readable `message` (for logs and debugging), and enough context (`field`, sometimes a `request_id` for support/correlation — the same correlation-ID discipline you'll formalize in L9). Never return a raw stack trace or unhandled-exception message to the client — that's an information leak (attackers learn your stack, file paths, library versions) and an unprofessional contract to hand a caller who expected documented shapes.

The deeper point: a consistent error envelope is itself part of the contract. Document it once, alongside your status codes, and every endpoint inherits it.

## Content negotiation and media types

Content negotiation is how client and server agree on the *representation format* of a resource — for most modern APIs, agreeing that everything is `application/json`. Understanding the mechanism matters because it's not automatic; it's negotiated via headers.

The `Content-Type` header on a request tells the server how to parse the body. The `Accept` header tells the server what format the client wants back, and the server should honor it or reject with `406 Not Acceptable`. The `Content-Type` on the *response* tells the client how to parse what it received.

Most REST APIs standardize on JSON and treat negotiation as a formality — but still set the headers correctly and reject a request claiming a `Content-Type` you don't support (XML sent to a JSON-only endpoint) rather than silently trying to parse it as JSON and failing confusingly. If you ever need multiple formats (JSON for most clients, CSV for an export endpoint), negotiation via `Accept` is the mechanism, rather than inventing separate URLs per format.

## Pagination: offset vs. cursor

Any endpoint that returns a list needs pagination, because "return everything" does not survive contact with a table that grows. You have two real approaches.

**Offset pagination** (`GET /tasks?limit=20&offset=40`) is the simple, familiar one — "skip 40, take 20." It's easy to implement (`LIMIT`/`OFFSET` in SQL) and lets a client jump to an arbitrary page number, genuinely useful for UI page-number controls. Its problems appear at scale and under concurrent writes: `OFFSET 100000` still makes the database walk through and discard 100,000 rows before returning 20, so cost grows with the offset; and if rows are inserted or deleted while a client pages through, they can see the same row twice or skip one entirely, because "row 41" shifts underneath them between requests.

**Cursor pagination** (`GET /tasks?limit=20&after=eyJpZCI6NDJ9`) replaces the numeric offset with an opaque pointer to the last item the client saw — typically an encoded value derived from a stable, ordered column (often the primary key, or a `created_at` timestamp plus a tiebreaker). The query becomes `WHERE id > <cursor> ORDER BY id LIMIT 20`, which uses an index directly regardless of depth — no discarded-row scan, no O(offset) cost. It's also immune to the shifting-window problem: a cursor identifies a stable position, not a fragile row count. The tradeoff: you lose "jump to page 7" — cursor pagination is inherently sequential (next-page-only, or next/previous if you encode both directions), fine for infinite scroll and API-to-API consumption, a real loss for numbered-page UIs.

The response envelope should carry pagination metadata explicitly:

```json
{
  "data": [ /* tasks */ ],
  "pagination": {
    "next_cursor": "eyJpZCI6NjJ9",
    "has_more": true
  }
}
```

Rule of thumb: cursor pagination is the default for anything that can grow large or is written to concurrently; offset pagination is acceptable for small, mostly-static, or admin-only lists where "jump to page N" earns its keep and the table will never be large enough for the cost to matter.

## Filtering, sorting, and field selection

As collections grow, clients need to narrow and shape what they get back — with one consistent convention, not a new ad hoc query parameter invented per endpoint.

- **Filtering**: query parameters that map to field constraints — `GET /tasks?status=open&project_id=44`. Keep the mapping predictable (field name in, exact-match filter by default) and document special operators (`?created_after=...`) explicitly rather than overloading one parameter with implicit meaning.
- **Sorting**: a single, consistent parameter, commonly `?sort=created_at` or `?sort=-created_at` for descending (the leading-minus convention avoids needing a second parameter for direction).
- **Field selection (sparse fieldsets)**: letting a client ask for only the fields it needs, `?fields=id,title,status` — useful for bandwidth-sensitive clients (mobile) and to avoid over-fetching. Not every API needs this — it's a complexity/payoff tradeoff — but if you offer it, offer it identically on every list endpoint.

The pitfall to name explicitly: inventing a slightly different convention per endpoint because "this one's special." A client should be able to guess the filtering/sorting syntax for endpoint #12 having only seen endpoints #1 through #11. That guessability *is* the value of having a convention.

## Idempotency keys for safe retries

You already know POST isn't idempotent by default. For operations where a duplicate is dangerous — charging a card, sending a payment, placing an order — "the client just retries on timeout" is not acceptable unless you've engineered idempotency in deliberately. The mechanism is an **idempotency key**: the client generates a unique token (typically a UUID) and sends it as a header (`Idempotency-Key: 6f9e2b...`). The server records, per key, the outcome of the first request processed with it. If the same key arrives again — because the client timed out and retried — the server returns the *original* recorded response instead of executing the operation again.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: POST /payments (Idempotency-Key: abc123)
    S->>S: No record for abc123 — charge card, store {abc123: 201, result}
    S--xC: Response lost (network timeout)
    Note over C: Client can't tell if the charge happened
    C->>S: Retry POST /payments (same key abc123)
    S->>S: abc123 already recorded — skip the charge
    S->>C: 201 (stored original response)
```

**The takeaway: the key lets the server distinguish "the same request, retried" from "a new request," so retries return the stored result instead of charging twice.**

If a genuinely different payment is intended, the client must generate a new key — the key's uniqueness is the client's promise about *intent*, not the server's guess.

Implementation notes: keys need a reasonable expiry (you don't store them forever — a day or so is plenty, since a client retrying a week-old request is a bug, not a legitimate retry), and the check-and-store must be atomic (two near-simultaneous requests with the same key must not both "win" — exactly the concurrency-correctness problem L4's transactions solve). This pattern is the L3 half of a concern that reappears in L7 as "idempotent consumers" for message queues — same underlying problem (at-least-once delivery of *something*, HTTP retry or redelivered message), same fix (make reprocessing a no-op).

## Versioning and backward-compatible evolution

Your API will need to change. Clients you don't control will run old code against it indefinitely. Versioning is how you let both truths coexist.

**Strategies:**

- **URI versioning** — `/v1/tasks`, `/v2/tasks`. Explicit, visible, cacheable, trivially routable (you can run two versions behind different route prefixes, even different code). The cost: it's coarse — a version bump implies the whole API moved even if one endpoint changed, and URLs stop being stable identifiers across versions.
- **Header versioning** — a custom header (`API-Version: 2026-07-01`) or an `Accept` media-type parameter (`Accept: application/vnd.myapi.v2+json`). Keeps URLs stable and is more granular, but is invisible to a human clicking around, harder to test with a plain browser, and easy for client implementers to forget (silently getting a default version they didn't intend).

Neither is objectively correct; URI versioning is more common in practice because of its operational simplicity, and it's the more defensible default absent a specific reason to prefer headers.

**But versioning is the fallback, not the plan.** The actual skill this level wants is evolving an API *without* bumping the version, via disciplined backward-compatible change:

- **Additive changes are (almost) always safe.** A new optional response field doesn't break a client that doesn't look for it — a well-written client ignores unknown fields. A new optional request field with a sensible default doesn't break clients that never send it. A new endpoint never breaks anything.
- **Never change the type or meaning of an existing field.** Renaming `title` to `name`, changing `priority` from a string enum to an integer, changing `created_at` from a Unix timestamp to an ISO string — each silently breaks every client parsing the old shape, often without erroring; it parses to garbage or `null`, which is worse than a crash because it's invisible.
- **Never remove a field or endpoint clients depend on without a deprecation window.** Announce it (in the docs, ideally in a response header like `Deprecation: true` or `Sunset: <date>`), give a real time window, and only then remove.
- **Write a "tolerant reader."** The client side of the same discipline: ignore unknown fields, tolerate a missing optional field with a default, never fail hard on additive change. If you also *build* clients against other APIs, being a tolerant reader is how you avoid being the one who breaks when someone else adds a field.

```mermaid
flowchart TD
    A[Proposed API change] --> B{Purely additive?<br/>new endpoint, new optional field}
    B -- yes --> C[Ship it — no version bump needed]
    B -- no --> D{Changes type/meaning of an existing field,<br/>or makes a field required?}
    D -- yes --> E{Can you achieve it with an optional field<br/>+ default + app-level migration?}
    E -- yes --> F[Do that — stay on current version]
    E -- no --> G[New version: v2 with the breaking shape,<br/>v1 keeps working unmodified]
    D -- no, removing a field/endpoint --> H[Deprecation window first:<br/>docs + Deprecation/Sunset header, then remove]
```

**The takeaway: exhaust additive and default-backed options before ever bumping a version — a version bump is the last resort, not the plan.**

Worked example — the exact scenario the Handle asks you to reason through: a year from now you need a required field, say `estimated_hours`, on task creation. You cannot make it required in the existing `POST /tasks` without breaking every client that doesn't send it (they'd all start getting `400`s from a change they had no warning of). The backward-compatible path: add it as *optional* with a sensible default (`null`, or `0`, whatever's semantically correct); if you eventually truly need it non-null everywhere, do that migration in application logic (require it in your UI, backfill defaults for existing rows) rather than at the contract layer; only if the field's absence is a hard correctness problem you cannot paper over do you introduce `/v2/tasks` where it's required — while `/v1/tasks` keeps working, unmodified, for as long as you've committed to supporting it.

## HATEOAS, in principle

HATEOAS (Hypermedia As The Engine Of Application State) is the REST constraint that a response should include links describing what the client can do *next* — rather than the client hardcoding "after creating a task, I can PATCH it at `/tasks/{id}`," the server tells it:

```json
{
  "id": "task_9f2a",
  "title": "Buy milk",
  "_links": {
    "self": "/tasks/task_9f2a",
    "update": "/tasks/task_9f2a",
    "project": "/projects/proj_44"
  }
}
```

In theory this decouples the client from your URL structure entirely — it follows links the way a human follows links on a webpage, and your URLs can move freely. In practice, almost no API implements it fully, because most client code is written once against a known API shape and never "discovers" navigation dynamically — the theoretical benefit doesn't offset the complexity for most consumers. Know it well enough to recognize it, to explain why "REST" technically implies it (Fielding's original dissertation treats it as a required constraint, which is why purists argue most "REST APIs" aren't really RESTful), and to use it selectively where it earns its keep — commonly pagination links (`next`/`prev`) even in APIs that skip it everywhere else.

## The alternatives: GraphQL, gRPC, plain RPC

REST is the default for a reason, but knowing its edges — where another style trades better — is part of the judgment this level asks for.

**GraphQL** flips the contract: instead of fixed endpoints returning fixed shapes, the client sends a query describing exactly which fields it wants, across a typed schema, and gets back exactly that. This solves REST's classic over-fetching (a mobile client that needs only `title` and `status` but gets the whole task object) and under-fetching (three REST calls to assemble one screen, versus one query traversing relationships in a single round trip). The costs: you lose REST's cacheable-by-URL semantics (a GraphQL endpoint is typically a single `POST /graphql`, so HTTP and CDN caching, which key off URLs, don't apply the same way); query complexity becomes a server-side performance risk you must actively guard against (deeply nested queries — an n+1-style trap echoing L4's N+1 problem, at the API layer); and the tooling/mental-model investment is real. GraphQL earns its keep when many different clients with genuinely different data needs (rich web app, lightweight mobile app, partner integration) hit the same domain.

**gRPC** goes the other direction: a strict, code-generated schema (Protocol Buffers), binary encoding over HTTP/2, built for speed and strong typing rather than human-readability or browser-friendliness. You lose the ability to poke at it with curl, and browsers can't call it natively without a proxy layer (gRPC-Web). You gain performance (smaller payloads, multiplexed streaming) and generated client/server stubs in every major language that are hard to get out of sync with the schema. It's the common choice for internal service-to-service calls in a microservices system (L8 territory), where both sides are code you control.

**Plain RPC** is sometimes the honest answer when resource modeling adds no value — `POST /reindex-search` or `POST /send-weekly-digest` isn't manipulating a "resource" in any meaningful sense, and forcing it into REST's noun-shaped mold is sometimes more contortion than clarity. Not everything needs to be REST-pure; know when a plain action-endpoint is more honest than manufacturing a fake resource to hang a verb off of.

The judgment call, staff-level: default to REST for public and general-purpose APIs (broad client compatibility, cacheability, tooling ubiquity, and most engineers already know it). Reach for GraphQL when client data-shape diversity is the real problem. Reach for gRPC for internal, performance-sensitive, service-to-service calls where you control both ends. Don't reach for any of them out of fashion — reach for the one whose tradeoff matches the problem in front of you.

---

## Prove it

**Handle:** Design (as an OpenAPI-style spec or a written contract) a small REST API for a real domain — say, a task tracker — covering at least two resources with full CRUD, correct methods and status codes, a validated request schema, a consistent error envelope, cursor pagination on the list endpoint, an idempotency-key scheme on one create endpoint, and a written note on how you would add a new required field a year from now without breaking existing clients.

Completing this demonstrates that you can hold an entire API surface in your head as one coherent, deliberate contract rather than a pile of endpoints that happened to work when you tested them. Two resources with full CRUD forces you to apply your conventions (naming, methods, status codes, errors) *consistently* — consistency across endpoints is the actual skill, not correctness on any single one. The validated schema and error envelope prove you've pushed correctness to the boundary rather than scattering it through handler code. Cursor pagination proves you understand *why* offset breaks down, not just that cursors exist. The idempotency-key scheme proves you can make a non-idempotent operation safe to retry — the property every later level (queues in L7, retries in L9) assumes you already have. And the backward-compatible evolution note is the real test: the hardest part of API design was never getting v1 right — it's changing your mind in year two without breaking everyone who trusted you in year one.

## Check yourself

1. A client sends `PUT /tasks/42`, the connection times out, and it never sees a response. Why is it safe for the client to simply retry, and why would the same logic be dangerous for a plain `POST /charges`?
2. Your API returns `200 OK` with `{"success": false, "error": "not found"}` when a task doesn't exist. Name two concrete things this breaks compared to returning a `404`.
3. What's the difference between `401 Unauthorized` and `403 Forbidden`, and why do some APIs deliberately return `404` where `403` would be technically accurate?
4. Why does `OFFSET 100000` get slower as the offset grows, and what property of cursor pagination avoids that cost?
5. A year after launch you need `estimated_hours` to be required on task creation. Walk the backward-compatible path before you'd ever reach for `/v2`.

<details><summary>Answers</summary>

1. `PUT` is idempotent — it sets a target state, so repeating it produces the same end state; worst case the retry is a no-op. A default `POST /charges` executes the operation again on every call, so a blind retry can charge the customer twice. (Fix: an idempotency key that lets the server return the stored original response on retry.)
2. (a) Every client must parse the body just to learn whether the call worked; (b) anything that inspects status codes generically — monitoring, retry logic, HTTP caches — sees a success and behaves wrongly.
3. `401` = "I don't know who you are" (authentication failure — missing/invalid credentials); `403` = "I know who you are and you may not do this" (authorization failure). Some APIs return `404` instead of `403` so an unauthorized caller can't even learn that the resource exists.
4. The database must walk through and discard all offset rows before returning the page — O(offset) work. A cursor becomes a `WHERE id > <cursor>` predicate that hits an index directly, so cost is independent of how deep you are; it also pins a stable position, so concurrent inserts/deletes can't cause skipped or duplicated rows.
5. Add it as optional with a sensible default in the current version; enforce "required" in application logic (UI requirement, backfill for existing rows) rather than at the contract layer; only introduce `/v2/tasks` with the field required if its absence is a hard correctness problem you cannot paper over — and keep `/v1` working unmodified for its committed support window.

</details>

## TL;DR

- An API is a contract, not a route pile: write it down (OpenAPI or equivalent) — endpoints, shapes, errors, status codes.
- Model nouns, not verbs: `POST /tasks`, not `POST /createTask`; real domain actions become sub-resources or validated state transitions.
- Safety and idempotency are the load-bearing method properties — idempotency is what makes retry-after-timeout safe; PATCH is only idempotent if the body describes a target state.
- Same situation → same status code, everywhere; never `200` with an error in the body; 401 = who are you, 403 = you may not.
- Design schemas deliberately (never leak DB columns), validate everything at the boundary, and never trust client-supplied identity.
- One error envelope (machine-readable `code` + human `message`) for every failure, on every endpoint.
- Cursor pagination by default (index-friendly, stable under concurrent writes); offset only for small/static lists that need "jump to page N."
- Idempotency keys make dangerous creates retry-safe: server stores the first outcome per key and replays it on retry; check-and-store must be atomic.
- Versioning is the fallback, not the plan: additive changes are safe, type/meaning changes never are, removals need a deprecation window; exhaust optional-field-plus-default before `/v2`.
- REST by default; GraphQL when client data-shape diversity is the real problem; gRPC for internal service-to-service; plain RPC when a fake resource would be a contortion.
