# Idempotency Keys, PATCH, Bulk Ops, and Error Formats

> **Production-grade writes**: Design retryable creates, surgical partial updates, mixed-result batch endpoints, and machine-readable error bodies that clients can actually act on.

**Tier:** Advanced  ·  **Lesson handle:** Specify three things for one write-heavy resource: (1) an idempotency-key flow for create with the dedup behavior, (2) a PATCH contract naming which patch format you use and why, and (3) a problem+json error body covering a validation failure with per-field detail.

---

## Intuition

Picture a payment terminal at a coffee shop. You tap your card, the network hiccups, and the terminal asks: "Did that go through?" It has no idea. So it tries again. If the payment processor isn't careful, you just bought two lattes. The fix isn't to retry less — networks are unreliable and retries are correct behavior. The fix is to make the operation *safe to retry* by attaching a receipt number before you even start, so the processor can say "I already did this one" instead of doing it twice.

That's an idempotency key in one paragraph.

Now zoom out. Beyond the retry problem, real APIs deal with three more sharp edges that rung 7 covers:

1. **Partial updates** — A client wants to change one field on a resource without sending (and potentially clobbering) all the other fields. PATCH exists for this, but "just use PATCH" is not a design — you need a specific format and contract.

2. **Batch operations** — Sometimes you need to create or update a hundred records in one HTTP round trip. The tricky part isn't doing the work; it's what you return when 97 succeed and 3 fail.

3. **Error bodies** — Clients can't parse `{"message": "something went wrong"}`. They need a structured, machine-readable shape with enough detail to display per-field validation errors in a form without screenscraping your prose.

These four topics feel unrelated but share a theme: *they're all about what happens when things go partially or temporarily wrong*. Idempotency handles temporary network failure. PATCH handles partial intent. Batch handles partial success. Problem+JSON handles partial information in errors. Get these four right and your API stops being a source of bugs in your clients.

---

## What's actually happening

### Idempotency keys

HTTP's safe/idempotent model (from rung 3) covers GET, PUT, and DELETE natively. POST is not idempotent — two identical POST requests are two operations. But many real-world actions are expressed as POST: create a payment, send an email, provision a resource. These are exactly the operations where retries are most dangerous.

The idempotency-key pattern adds a client-generated, server-deduplicated identifier to any POST. Here is the full mechanism:

1. **Client generates a key** — typically a UUID v4, generated fresh before the first attempt. The key travels on every retry of the same logical operation, usually in an `Idempotency-Key` header (Stripe popularized this; it's common enough to be a de facto standard).

2. **Server stores key + outcome** — on the first receipt of a key the server processes the request normally and stores `(key → response)` in a durable store (database, Redis with TTL, etc.) before responding.

3. **On duplicate receipt** — if the same key arrives again (same client retrying), the server looks it up and returns the stored response *without re-executing the operation*. The response is byte-for-byte identical: same status code, same body, same resource state.

4. **Key scoping** — keys are scoped to an authenticated client, not globally. User A's key `abc` and User B's key `abc` are independent records.

5. **Key expiry** — keys expire after some window (Stripe uses 24 hours; choose based on your retry policy). After expiry, the same key on a new request would be treated as a fresh operation — this is rarely an issue because a legitimate retry window is measured in seconds or minutes.

**What happens during the first request if it's still processing?** If a second request with the same key arrives while the first is in-flight (e.g., the client retried extremely fast), the server returns `409 Conflict` to signal "this is already being processed." The client backs off and retries later. This is the correct behavior — the server cannot yet replay the result because it doesn't have one.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    participant D as Dedup Store

    C->>S: POST /orders, Idempotency-Key abc123
    S->>D: Look up key
    D-->>S: Not found
    S->>S: Process order
    S->>D: Store key and response
    S-->>C: 201 Created

    Note over C,S: Client retries same key
    C->>S: POST /orders, same Idempotency-Key
    S->>D: Look up key
    D-->>S: Found, complete
    S-->>C: 201 Created, replay

    Note over C,S: Retry arrives while first request still processing
    C->>S: POST /orders, same Idempotency-Key
    S->>D: Look up key
    D-->>S: Found, in progress
    S-->>C: 409 Conflict
```

*Same key, three outcomes: fresh execution, replayed result, or a 409 while the original is still in flight.*

**What happens if the key is missing?** You have two valid policies: reject the request with `400 Bad Request` (strict mode, good for payments), or process it as if no deduplication is desired (lenient mode). Document which one you use.

### PATCH: JSON Merge Patch vs JSON Patch

PATCH means "apply this partial modification." But the HTTP spec does not define what the request body looks like — that's left to the media type. Two formats dominate:

**JSON Merge Patch (RFC 7396)** — The body is a JSON object that looks like a partial version of the resource. Fields present in the body overwrite the corresponding fields on the resource. Fields absent from the body are left untouched. To explicitly null a field, set it to `null` in the body.

```http
PATCH /orders/ord_123
Content-Type: application/merge-patch+json

{
  "status": "cancelled"
}
```

This sets `status` to `"cancelled"` and touches nothing else. Readable, simple, and easy to implement.

The limitation: you cannot express array operations. If `tags` is `["urgent", "vip"]` and you want to add `"flagged"`, you must send the entire new array. You cannot say "append this element." You also cannot distinguish "omit this field" from "leave this field alone" for nested objects — setting a nested object to `{}` replaces the whole sub-object, not merges it. For most APIs, these are acceptable tradeoffs.

**JSON Patch (RFC 6902)** — The body is a JSON array of operation objects, each with an `op` (add, remove, replace, move, copy, test), a `path` (a JSON Pointer string like `/address/city`), and a `value`. This is a full surgical instruction set.

```http
PATCH /orders/ord_123
Content-Type: application/json-patch+json

[
  { "op": "replace", "path": "/status", "value": "cancelled" },
  { "op": "add", "path": "/tags/-", "value": "flagged" },
  { "op": "test", "path": "/version", "value": 4 }
]
```

The `test` operation is particularly powerful — it functions as a precondition. If the test fails, the entire patch is rejected atomically. This is how you implement optimistic concurrency inside a PATCH body (complementing ETag/If-Match from rung 6).

JSON Patch is more expressive but significantly more complex to implement, parse, and generate on the client. It's the right choice for document-style resources with deep nesting and array manipulation requirements. It's overkill for typical flat domain objects.

```mermaid
flowchart TD
    Q{"Need array-element ops or<br/>JSON Pointer precision?"}
    Q -->|Yes| JP["JSON Patch (RFC 6902)<br/>application/json-patch+json"]
    Q -->|No| JM["JSON Merge Patch (RFC 7396)<br/>application/merge-patch+json"]
```

*Most flat domain objects don't need JSON Patch's precision, so Merge Patch is the default and JSON Patch is the exception.*

**The PATCH vs PUT question** — PATCH and PUT are not exclusive. PUT is appropriate when the client holds the full intended state of the resource and wants to replace it entirely. PATCH is appropriate when the client holds a diff. Many APIs offer both. One nuance: PATCH is not idempotent in the HTTP spec (the same patch applied twice might change the resource twice if the patch is additive). This is worth documenting, especially if you offer JSON Patch with `add` operations.

### Bulk / batch operations

Three patterns exist, each with different tradeoffs:

**1. Batch create endpoint** — `POST /orders/batch` with an array body. The server processes all items and returns an array of per-item results. This is the most common pattern for write-heavy ingestion.

**2. PATCH collection endpoint** — `PATCH /orders` with an array of partial updates, each identifying the target resource. Less common, but reasonable for bulk status updates.

**3. Async batch with job polling** — `POST /batch-jobs`, server returns `202 Accepted` with a job ID, client polls `GET /batch-jobs/{id}` until complete. Use this when individual operations are slow (seconds each) or when the batch is very large (thousands of items). The synchronous patterns above are fine for batches that complete in under ~10 seconds.

The hard design question is **partial success**. Options:

- **All-or-nothing (atomic)** — wrap everything in a transaction. Return `200` if all succeed, `400`/`422` if any fail. Easiest for clients, requires database transaction support, can reject valid items because of one bad one.
- **Best-effort (non-atomic)** — process each item independently. Return `207 Multi-Status` with a per-item result array. Clients must inspect each item's status. More complex for clients, more forgiving for data with mixed quality.
- **Fail-fast** — process in order, stop on first failure. Return the index that failed and what succeeded before it. Rare, only makes sense when items are ordered steps in a workflow.

`207 Multi-Status` is the correct HTTP status for a non-atomic batch response. It signals "I processed your collection and the results are heterogeneous — read the body." Each item in the response array carries its own `status` field (an HTTP status code number), a `resource` (the created/updated object if it succeeded), and an `error` object if it failed.

```mermaid
flowchart TD
    Q{"Do all items need to<br/>succeed together?"}
    Q -->|Yes, atomic| A["All-or-nothing<br/>200, or 400/422 for the whole batch"]
    Q -->|No, mixed quality is fine| B["Best-effort<br/>207 Multi-Status, per-item results"]
    Q -->|Items are ordered workflow steps| C["Fail-fast<br/>stop at first failure, report the index"]
```

*Partial success is the hard design question in batch endpoints, and the right status code depends on which of these three policies you picked.*

### Problem+JSON error bodies (RFC 9457)

RFC 9457 (which supersedes RFC 7807) defines a standard JSON shape for API error responses:

```json
{
  "type": "https://example.com/errors/validation-failed",
  "title": "Validation Failed",
  "status": 422,
  "detail": "The request body contains invalid field values.",
  "instance": "/orders/validate?trace=req_abc123"
}
```

The fields:

- **`type`** — a URI that uniquely identifies this error *category*. It should be a dereferenceable URL pointing to human-readable documentation for this error type. If you don't have docs yet, use `about:blank` as a placeholder (RFC 9457 explicitly allows this, in which case `title` should match the HTTP status phrase).
- **`title`** — a short, human-readable summary of the error *type*. Does not change per-instance ("Validation Failed", not "Email is required").
- **`status`** — the HTTP status code as a number. Included in the body so clients that read only the body (e.g., after logging) have it without parsing headers.
- **`detail`** — a human-readable explanation specific to *this occurrence*. Can mention what the client sent and why it was wrong.
- **`instance`** — a URI identifying *this specific occurrence*. Useful for support: "give me the instance URI and I can look it up in our logs." Optional but valuable.

RFC 9457 explicitly supports extension members. For validation errors, the community convention is an `errors` array with per-field detail:

```json
{
  "type": "https://api.example.com/errors/validation-failed",
  "title": "Validation Failed",
  "status": 422,
  "detail": "One or more fields failed validation.",
  "instance": "/orders?trace=req_abc123",
  "errors": [
    {
      "field": "amount",
      "code": "must_be_positive",
      "detail": "amount must be greater than 0, got -50"
    },
    {
      "field": "currency",
      "code": "unsupported_value",
      "detail": "currency 'XYZ' is not supported; valid values are USD, EUR, GBP"
    }
  ]
}
```

The `Content-Type` for this response is `application/problem+json`. This lets clients distinguish a problem body from a normal API response body even before parsing JSON — they can inspect the content type.

---

## The workflow (copy this)

This workflow applies when you're designing a new write-heavy resource from scratch. Use it to produce the artifact below.

**1. Pick your resource.**
Choose a resource that has a create operation with real-world retry risk (payments, orders, emails, provisioning). Not a simple CRUD entity where double-create is harmless.

**2. Design the idempotency-key contract.**
Decide:
- Header name (recommend `Idempotency-Key`)
- Key format (recommend UUIDv4, client-generated)
- Required or optional? (required is safer for payments)
- What status do you return on in-flight collision? (`409 Conflict`)
- What status do you return on replay? (same as original — `201` again with the same body)
- How long do keys live? (document the TTL)
- What happens if the key is absent and it's required? (`400 Bad Request` with a problem+json body)

**3. Choose your PATCH format.**
Ask: do clients need array-element operations or JSON Pointer precision? If yes: JSON Patch. If no: JSON Merge Patch. Document the Content-Type (`application/merge-patch+json` or `application/json-patch+json`), write down which fields are patchable, and note whether PUT also exists for full replacement.

**4. Decide on batch (if needed).**
Is batch needed? If yes: synchronous `207 Multi-Status` for small batches, async job-polling for large or slow batches. Document atomicity policy.

**5. Define your error catalog.**
List the error `type` URIs you'll use. At minimum: `validation-failed`, `not-found`, `conflict`, `unauthorized`. For each, specify: `title` (fixed), which HTTP status it maps to, and what extension fields (like `errors[]`) it carries.

**6. Write the OpenAPI fragments.**
Capture idempotency key as a header parameter, PATCH body schema referencing the patch media type, and a `responses` entry for your problem+json shape (reuse a `$ref` to a shared `Problem` schema component).

**7. Validate with a scenario walkthrough.**
Walk through three scenarios:
- Happy path create (key present, first request)
- Retry create (key present, second identical request)
- Validation failure (missing required field)

Confirm each returns the right status, right headers, right body shape.

---

## Produce the artifact

Below is a complete three-part specification for an **Order** resource. Fill in or adapt each section for your own resource.

---

### Part 1: Idempotency-Key flow for `POST /orders`

**Header:** `Idempotency-Key: <UUIDv4 client-generated>`

**Required:** Yes. Absence returns:

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://api.example.com/errors/missing-idempotency-key",
  "title": "Missing Idempotency Key",
  "status": 400,
  "detail": "POST /orders requires an Idempotency-Key header containing a UUIDv4."
}
```

**First request (key unseen):**

```http
POST /orders
Content-Type: application/json
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

{
  "customer_id": "cust_abc",
  "amount": 4999,
  "currency": "USD",
  "items": [
    { "sku": "LATTE-LG", "quantity": 2 }
  ]
}
```

Server processes the order, stores `(key → {status: 201, body: {...}})`, responds:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /orders/ord_xyz789
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

{
  "id": "ord_xyz789",
  "status": "pending",
  "customer_id": "cust_abc",
  "amount": 4999,
  "currency": "USD",
  "created_at": "2026-06-14T10:00:00Z"
}
```

**Retry (key seen, operation complete):**
Server retrieves stored response, returns:

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /orders/ord_xyz789
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
X-Idempotent-Replayed: true

{
  "id": "ord_xyz789",
  ... (identical body)
}
```

The `X-Idempotent-Replayed: true` header is a non-standard but extremely useful signal — it tells the client "this is a replay" without them needing to check the order ID.

**In-flight collision (key seen, operation still processing):**

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json

{
  "type": "https://api.example.com/errors/request-in-progress",
  "title": "Request In Progress",
  "status": 409,
  "detail": "A request with this Idempotency-Key is already being processed. Retry after a short delay.",
  "instance": "/orders?trace=req_def456"
}
```

**Key TTL:** 24 hours from first receipt. After expiry, the key is no longer in the dedup store; a new request with the same key string is treated as a fresh create.

**Key mismatch (same key, different body):** Return `422 Unprocessable Entity` — the key was issued for a different payload. This catches bugs in client retry logic.

---

### Part 2: PATCH contract for `PATCH /orders/{id}`

**Format chosen:** JSON Merge Patch (RFC 7396)
**Rationale:** Orders have a flat structure with no array-element operations needed. Fields are either scalars or fully-replaced sub-objects. JSON Merge Patch keeps the client code simple and the wire format readable.

**Media type:** `application/merge-patch+json`

**Patchable fields:**

| Field | Type | Notes |
|---|---|---|
| `status` | enum | Only transitions: `pending → confirmed`, `confirmed → cancelled` |
| `shipping_address` | object | Full object replacement only (Merge Patch semantics) |
| `metadata` | object | Free-form key-value; merged at top level |
| `notes` | string or null | Null to clear |

**Non-patchable fields** (ignored or rejected with `422`): `id`, `customer_id`, `amount`, `currency`, `created_at`. These are immutable after creation. Sending them in the body triggers a `422` with an error listing each immutable field the client attempted to modify.

**Example request:**

```http
PATCH /orders/ord_xyz789
Content-Type: application/merge-patch+json
If-Match: "v3"

{
  "status": "confirmed",
  "notes": "Customer requested gift wrapping"
}
```

**Success response:**

```http
HTTP/1.1 200 OK
Content-Type: application/json
ETag: "v4"

{
  "id": "ord_xyz789",
  "status": "confirmed",
  "notes": "Customer requested gift wrapping",
  "customer_id": "cust_abc",
  "amount": 4999,
  "currency": "USD",
  "created_at": "2026-06-14T10:00:00Z",
  "updated_at": "2026-06-14T10:05:00Z"
}
```

The `If-Match` / `ETag` pairing (from rung 6) is retained — PATCH is still a write and still subject to lost-update races.

**Attempting an invalid status transition:**

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/problem+json

{
  "type": "https://api.example.com/errors/invalid-transition",
  "title": "Invalid Status Transition",
  "status": 422,
  "detail": "Cannot transition order from 'cancelled' to 'confirmed'.",
  "errors": [
    {
      "field": "status",
      "code": "invalid_transition",
      "detail": "Allowed transitions from 'cancelled': none. Orders cannot be un-cancelled."
    }
  ]
}
```

---

### Part 3: Problem+JSON error body — validation failure

This example shows a `POST /orders` request that fails validation on two fields simultaneously.

**Request:**

```http
POST /orders
Content-Type: application/json
Idempotency-Key: 7c9e6679-7425-40de-944b-e07fc1f90ae7

{
  "customer_id": "cust_abc",
  "amount": -50,
  "currency": "XYZ",
  "items": []
}
```

**Response:**

```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/problem+json

{
  "type": "https://api.example.com/errors/validation-failed",
  "title": "Validation Failed",
  "status": 422,
  "detail": "The request body contains 3 validation errors.",
  "instance": "/orders?trace=req_ghi789",
  "errors": [
    {
      "field": "amount",
      "code": "must_be_positive",
      "detail": "amount must be greater than 0, received -50"
    },
    {
      "field": "currency",
      "code": "unsupported_value",
      "detail": "currency 'XYZ' is not a supported currency code; accepted values are USD, EUR, GBP, CAD, AUD"
    },
    {
      "field": "items",
      "code": "must_not_be_empty",
      "detail": "items array must contain at least one item"
    }
  ]
}
```

**Key design choices in this shape:**
- `type` is a stable URI — clients can `switch` on it in code.
- `code` within each error is a stable snake_case string — clients can display localized messages by looking up the code.
- `detail` within each error is English prose for developers reading logs — not for end-user display.
- The idempotency key was provided on this request. A validation failure does **not** consume the key — the operation never executed, so the client may fix the body and resubmit with the same key.

---

## Pitfalls

**Generating idempotency keys inside the retry loop.**
If the client generates a fresh UUID on every attempt, every attempt is treated as a new operation. The key must be generated *once*, before the first attempt, and reused on every retry of the same logical operation. Store it next to your retry counter.

**Returning 200 on an idempotent replay of a 201.**
The replay should return `201` — the same status code as the original. If you return `200` on replay, clients that check `status === 201` to detect "was this newly created?" will get the wrong answer. Replay the original status faithfully.

**Using PATCH to handle required fields the same way as PUT.**
With JSON Merge Patch, absent fields mean "don't change this." This means your PATCH validation must not require fields that aren't present. A common bug: copying the POST/PUT schema for PATCH and making all business-required fields mandatory — then clients can't update just one field without sending everything.

**Nulling out fields unintentionally with Merge Patch.**
If a client sends `{"metadata": {"promo_code": "SUMMER"}}` and the resource has `{"metadata": {"promo_code": "SUMMER", "affiliate": "partnerX"}}`, the `affiliate` key is silently deleted because Merge Patch replaces the entire `metadata` object. Document this clearly. For sub-objects where partial merge is needed, JSON Patch is the better choice, or you can define specific sub-resources (`PATCH /orders/{id}/metadata`).

**Returning 200 for batch operations that partially failed.**
If three items failed, `200 OK` is a lie. Use `207 Multi-Status` and put the status codes in the body. Clients that check only the top-level HTTP status will miss failures entirely and assume success.

**Making `type` in problem+json a human-readable string instead of a URI.**
If `type` is `"validation_failed"`, clients in different languages can all agree on it — but you've lost the ability to link to documentation, you've created a string that might collide with another team's errors, and you've violated the spec. Use a URI. Even `about:blank` with a meaningful `title` is better than a bare string.

**Leaking implementation details in error `detail`.**
`"detail": "NullPointerException in OrderService.java:142"` tells an attacker where to look and embarrasses your team. The `detail` field is for *API consumers*, not stack traces. Log the stack trace server-side, include the `instance` URI so support can find it, and write a human-readable explanation of what went wrong from the caller's perspective.

**Not storing the idempotency key atomically with the result.**
If you process the order and *then* store the key, a crash between those two steps means the key never gets stored. The next retry re-runs the operation. You must write the key to your dedup store as part of the same transaction that creates the order, or use a compare-and-swap on the key to mark "in progress" before processing.

**Different idempotency behavior for 4xx vs 5xx failures.**
A clean rule: if the request fails with a 4xx (client error — bad body, validation failure), the key is *not* consumed. The client should fix the request and retry with the same key. If the request fails with a 5xx (server error — crash, timeout), the key *was* consumed if the operation completed before the crash (you don't know), so the client should retry with the same key and the server deduplication will protect them. This asymmetry is important to document.

---

## Terms used

**Idempotency key** — A client-generated identifier, typically a UUID, attached to a non-idempotent request so the server can detect and deduplicate retries. The server stores the key and the outcome; on replay, it returns the stored outcome without re-executing.

**Dedup store** — The server-side storage (database table, cache, etc.) that maps idempotency keys to their outcomes. Must be durable (survive server restarts) and must be written atomically with the operation it guards.

**In-flight collision** — The situation where a second request with an already-known idempotency key arrives while the first request is still processing. Conventionally handled with `409 Conflict`.

**JSON Merge Patch (RFC 7396)** — A PATCH format where the body is a partial JSON object. Present fields overwrite; absent fields are unchanged; null fields are deleted. Media type: `application/merge-patch+json`.

**JSON Patch (RFC 6902)** — A PATCH format where the body is an array of operation objects (`add`, `remove`, `replace`, `move`, `copy`, `test`) operating on JSON Pointers. More expressive, more complex. Media type: `application/json-patch+json`.

**JSON Pointer (RFC 6901)** — A string syntax for referencing a specific value within a JSON document. Example: `/address/city` refers to the `city` field inside the `address` object. Used by JSON Patch for `path` values.

**207 Multi-Status** — An HTTP status code indicating that the response body contains per-item status information, used for batch/collection operations with heterogeneous outcomes.

**All-or-nothing (atomic batch)** — A batch strategy where all items succeed or none do. Implemented with a database transaction. Returns a single top-level success or failure.

**Best-effort (non-atomic batch)** — A batch strategy where items are processed independently. Returns `207 Multi-Status` with per-item results. Some items may succeed while others fail.

**Problem+JSON / RFC 9457** — An IETF standard defining a JSON format for HTTP error responses. Key fields: `type` (URI), `title` (fixed string), `status` (HTTP code), `detail` (instance-specific explanation), `instance` (URI for this occurrence). Supports extension members like `errors[]` for per-field validation details. Media type: `application/problem+json`. (RFC 9457 supersedes RFC 7807.)

**`type` URI** — In problem+json, the identifier for an error *category*. Should be a stable, dereferenceable URL to documentation for this error type. Clients can branch on it programmatically.

**`instance` URI** — In problem+json, a URI identifying *this specific occurrence* of the error. Useful for log correlation and support lookups.

**Error `code`** — An extension field (not part of the RFC) added to per-field error objects, containing a stable machine-readable string like `must_be_positive`. Enables clients to look up localized UI messages without parsing English prose.

**`X-Idempotent-Replayed`** — A non-standard but common response header set to `true` when the server is returning a cached replay of a previous idempotent request rather than executing the operation fresh.

---

## Going deeper

**Stripe's idempotency guide** is the best practical reference for idempotency keys in payment systems — it covers edge cases like the key/body mismatch policy, TTL choices, and what to do when a 5xx fires during an idempotent operation. Read it even if you're not building payments; the patterns generalize.

**RFC 7396** (JSON Merge Patch) and **RFC 6902** (JSON Patch) are both short and readable. Reading the actual RFC for each takes about 20 minutes and resolves most implementation questions about null handling and array behavior.

**RFC 9457** (Problem Details for HTTP APIs) is the current standard for problem+json. If you find references to RFC 7807, they're pointing at the predecessor — 9457 is largely backward compatible but clarifies several ambiguous points.

**For bulk operations at scale**, look at how large APIs (Google, Stripe, Twilio) structure their batch endpoints. Google's batch documentation for their APIs covers the async job pattern in detail.

**Bridge to rung 8:** Now that your write surface is hardened — idempotent creates, surgical PATCHes, machine-readable errors — the next question is *who is allowed to call these endpoints and how many times*. Rung 8 covers token-based auth, OAuth 2.0 scopes, and rate limiting with correct `429 Retry-After` signaling: the full security and abuse-control layer that every production API needs before it faces real traffic.
