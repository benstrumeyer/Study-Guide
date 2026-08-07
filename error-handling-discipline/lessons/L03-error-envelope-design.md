# L03 — Designing the Error Envelope

One-line: Give every error a stable, structured shape — code, message, cause chain, metadata — so callers can act on it programmatically instead of parsing strings.

## Intuition

Think about what happens at a hospital intake desk versus a doctor scribbling a note on a napkin. The napkin might say "patient seems bad, something with the heart, maybe." It's true, it's even useful to the doctor who wrote it, and it is completely useless to the next three people in the chain — the nurse, the specialist, the insurance biller — because none of them can act on prose. The intake form, by contrast, has fields: chief complaint code, severity, allergies, insurer ID, referring physician. Every downstream party reads the same fields and knows exactly what to do with each one, without ever needing to parse the doctor's handwriting.

An error envelope is the intake form for a failure. The "napkin" version of error handling is `throw new Error("something went wrong talking to the payment gateway")`. It's true, it's readable by a human staring at a log line, and it's useless to code. A caller who wants to say "if this was a card decline, show the user a retry button; if it was a timeout, retry automatically; if it was anything else, page on-call" cannot safely do that by running `.includes("gateway")` on a message string. Messages get reworded by whoever's editing that code next Tuesday. Codes don't — or shouldn't.

The envelope is the contract: a small, boring, versioned shape that every error — no matter which layer of the system produced it — gets stuffed into before it crosses a boundary anyone else has to program against. Once you have that shape, "handle the error" stops being an act of string archaeology and becomes a `switch` statement on a field that was designed to be switched on.

This lesson is about designing that shape deliberately, instead of discovering it by accident three incidents from now.

## What's actually happening

An error, once it leaves the function where it was detected, has two audiences with conflicting needs:

- **Humans** (on-call engineer at 3am, a support agent reading a ticket) need a message that explains *what happened in this specific instance* — free text, can be verbose, can change wording between releases without breaking anything.
- **Programs** (the calling service, a retry middleware, a UI error boundary, an alerting rule) need a stable, small vocabulary of *categories* they can branch on — a code that does not change wording, ever, without a deprecation process.

Most beginner error handling conflates these two audiences into one field — the message — and then everyone downstream is forced to parse prose to extract structure that was never actually encoded. The envelope's whole job is to split them apart and give each audience its own field.

**The four load-bearing pieces of every envelope:**

1. **Code** — a stable, namespaced identifier from a closed (or append-only) vocabulary. This is the thing callers branch on. It must never change meaning once shipped, and ideally never change spelling either. Treat it like a public API, because it is one.
2. **Message** — human-readable, instance-specific, free to change wording. This is for logs, support tickets, and stack traces — not for `if` statements.
3. **Cause chain** — the error that caused this error, preserved rather than discarded, so a `TIMEOUT` at the API boundary doesn't erase the `ECONNRESET` from the socket three layers down that explains *why*. Every language now has a first-class way to do this (`Error.cause` in JS/TS, `%w` wrapping in Go, `source()` in Rust's `std::error::Error`, chained exceptions in Java/Python).
4. **Metadata** — structured, typed, code-specific context: which field failed validation, which order ID, which upstream service, how many retries were attempted. This is what turns "a validation error happened" into "the `shipping.zip` field failed validation on order `ord_9f2` because it didn't match `^\d{5}$`."

Two more fields separate a toy envelope from a production one:

5. **A correlation/trace ID** so this error can be joined against the distributed trace and the log line that shares its request. Without this, "reproduce the bug" means grepping logs by timestamp and hoping.
6. **A `retryable` flag (or equivalent) and, ideally, an HTTP-status mapping** — because "can I safely retry this" and "what status code do I return at the edge" are two of the most common questions a caller asks of an error, and both should be answerable by inspecting the envelope, not by re-deriving them from the code every time.

And the envelope itself needs a **version field**. Not because you'll rewrite it often, but because the one time you *do* need to add a required field or split a code into two, you need existing consumers — some of which you don't control — to not silently break.

## The workflow

Designing an envelope for a real service is not "invent a TypeScript interface and move on." It's a small design process:

1. **Inventory the failure modes, not the error sites.** Walk the service's boundaries — inbound request validation, database, cache, each downstream HTTP/gRPC call, message queue, auth — and list *categories* of things that go wrong at each: validation failure, not-found, conflict, upstream timeout, upstream 5xx, upstream malformed response, rate limit, auth/forbidden, internal bug. You'll find this list is much shorter than the number of `throw` sites in the codebase — that's the point. Many call sites map to the same category.

2. **Design the code taxonomy before you design the schema.** Codes should be namespaced by domain and stable, e.g. `ORDERS.PAYMENT.CARD_DECLINED`, `ORDERS.INVENTORY.OUT_OF_STOCK`, `ORDERS.VALIDATION.INVALID_FIELD`, `ORDERS.UPSTREAM.PAYMENT_GATEWAY_TIMEOUT`. Two rules of thumb: codes should be coarse enough that a caller can reasonably write a `switch` over the ones they care about (don't emit a unique code per validation rule — use one `VALIDATION.INVALID_FIELD` code with a `field` in metadata), and codes should be fine enough that two errors requiring genuinely different handling never share one (don't lump "card declined" and "gateway timed out" under one generic `PAYMENT_FAILED` — one is retryable, one isn't).

3. **Design the schema fields**, per the four-plus-two list above. Decide what's required vs optional, and decide the wire format (JSON over HTTP, protobuf over gRPC, whatever your transport is).

4. **Implement cause chaining in code**, not just in the schema. A schema field named `cause` is decorative if nothing in the codebase ever populates it. This means: every `catch` that re-throws a *different* error type must wrap, not replace (see L04 for the propagate-vs-handle decision this depends on).

5. **Version the envelope explicitly.** Put a literal `"v": 1` (or `schemaVersion`) in the shape. Write down, even informally, what counts as a breaking change (renaming/removing a code, renaming/removing a required field, changing a field's type) versus additive (new optional metadata field, new code value).

6. **Wire it into observability, don't bolt it on after.** The envelope's `code`, `traceId`, and `cause` chain should flow into structured logs and the error-tracking tool (see [[../sentry/_index.md]]) and traces (see [[../opentelemetry/_index.md]]) automatically at the point the envelope is constructed — not re-derived later by a human squinting at a log line.

7. **Document the code vocabulary for consumers** the same way you'd document any API contract (see [[../api-design/_index.md]] and [[../design-docs-adrs/_index.md]]) — a table of codes, what they mean, whether they're retryable, and what HTTP status they map to at the edge.

## Produce the artifact

Below is a versioned error envelope for a sample **Orders API** (checkout/order-management service), expressed as a TypeScript type plus its JSON Schema wire contract, with three populated example instances covering a validation failure, a wrapped upstream timeout, and an authorization failure.

### TypeScript envelope type

```typescript
// errors/envelope.ts
// Error envelope contract — schema version 1.
// Breaking changes (removing/renaming a code or required field) require
// bumping ENVELOPE_VERSION and a documented deprecation window.

export const ENVELOPE_VERSION = 1 as const;

/** Closed, namespaced, append-only vocabulary. Never remove or repurpose
 *  a value once shipped — deprecate and add a new one instead. */
export type OrdersErrorCode =
  | "ORDERS.VALIDATION.INVALID_FIELD"
  | "ORDERS.VALIDATION.MISSING_FIELD"
  | "ORDERS.INVENTORY.OUT_OF_STOCK"
  | "ORDERS.PAYMENT.CARD_DECLINED"
  | "ORDERS.UPSTREAM.PAYMENT_GATEWAY_TIMEOUT"
  | "ORDERS.UPSTREAM.PAYMENT_GATEWAY_UNAVAILABLE"
  | "ORDERS.AUTH.UNAUTHENTICATED"
  | "ORDERS.AUTH.FORBIDDEN"
  | "ORDERS.NOT_FOUND"
  | "ORDERS.INTERNAL.UNEXPECTED";

export interface ErrorCause {
  /** The originating error's own code, if it was already an envelope
   *  (e.g. an upstream service's error passed through). Otherwise the
   *  raw exception name (e.g. "ECONNRESET", "TypeError"). */
  code: string;
  message: string;
  /** Recurse — cause chains can be more than one level deep. */
  cause?: ErrorCause;
}

export interface ErrorEnvelope<
  Code extends string = OrdersErrorCode,
  Meta extends Record<string, unknown> = Record<string, unknown>,
> {
  /** Envelope schema version — NOT the API version. */
  v: 1;
  /** Stable identifier. Callers branch on this. Never parse `message`. */
  code: Code;
  /** Human-readable, instance-specific. May change wording between
   *  releases without notice. Never used for control flow. */
  message: string;
  /** HTTP status this error maps to at a REST boundary. */
  httpStatus: number;
  /** Whether a caller may safely retry the same request unmodified. */
  retryable: boolean;
  /** Request/trace correlation ID — joins this error to logs and traces. */
  traceId: string;
  /** ISO-8601 timestamp of when the error was constructed. */
  timestamp: string;
  /** Code-specific structured context. Typed per-code where practical. */
  metadata: Meta;
  /** The lower-level error that caused this one, if any. Preserved, not
   *  discarded, so root cause survives boundary translation. */
  cause?: ErrorCause;
}

/** Wraps a lower-level error into a cause node without losing its shape. */
export function toCause(err: unknown): ErrorCause {
  if (err instanceof Error) {
    const withCode = err as Error & { code?: string; cause?: unknown };
    return {
      code: withCode.code ?? err.name,
      message: err.message,
      cause: withCode.cause ? toCause(withCode.cause) : undefined,
    };
  }
  return { code: "UNKNOWN", message: String(err) };
}
```

### JSON Schema (wire contract, e.g. for the HTTP error body)

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://orders.example.internal/schemas/error-envelope-v1.json",
  "title": "OrdersErrorEnvelope",
  "type": "object",
  "required": ["v", "code", "message", "httpStatus", "retryable", "traceId", "timestamp", "metadata"],
  "additionalProperties": false,
  "properties": {
    "v": { "const": 1 },
    "code": {
      "type": "string",
      "enum": [
        "ORDERS.VALIDATION.INVALID_FIELD",
        "ORDERS.VALIDATION.MISSING_FIELD",
        "ORDERS.INVENTORY.OUT_OF_STOCK",
        "ORDERS.PAYMENT.CARD_DECLINED",
        "ORDERS.UPSTREAM.PAYMENT_GATEWAY_TIMEOUT",
        "ORDERS.UPSTREAM.PAYMENT_GATEWAY_UNAVAILABLE",
        "ORDERS.AUTH.UNAUTHENTICATED",
        "ORDERS.AUTH.FORBIDDEN",
        "ORDERS.NOT_FOUND",
        "ORDERS.INTERNAL.UNEXPECTED"
      ]
    },
    "message": { "type": "string" },
    "httpStatus": { "type": "integer", "minimum": 100, "maximum": 599 },
    "retryable": { "type": "boolean" },
    "traceId": { "type": "string" },
    "timestamp": { "type": "string", "format": "date-time" },
    "metadata": { "type": "object" },
    "cause": {
      "type": "object",
      "required": ["code", "message"],
      "properties": {
        "code": { "type": "string" },
        "message": { "type": "string" },
        "cause": { "$ref": "#/properties/cause" }
      }
    }
  }
}
```

### Three populated example instances

**1. Domain validation error (expected, not retryable, 422):**

```json
{
  "v": 1,
  "code": "ORDERS.VALIDATION.INVALID_FIELD",
  "message": "The shipping ZIP code does not match a valid US postal format.",
  "httpStatus": 422,
  "retryable": false,
  "traceId": "trc_7f3a1c9e",
  "timestamp": "2026-07-01T14:32:07.112Z",
  "metadata": {
    "field": "shipping.zip",
    "value": "9021X",
    "constraint": "^\\d{5}$"
  }
}
```

**2. Wrapped upstream timeout (expected-at-this-layer, retryable, cause chain preserved down to the socket error, 504):**

```json
{
  "v": 1,
  "code": "ORDERS.UPSTREAM.PAYMENT_GATEWAY_TIMEOUT",
  "message": "Payment gateway did not respond within the 3000ms budget while authorizing order ord_9f2c41.",
  "httpStatus": 504,
  "retryable": true,
  "traceId": "trc_2b88de01",
  "timestamp": "2026-07-01T14:33:52.881Z",
  "metadata": {
    "orderId": "ord_9f2c41",
    "upstreamService": "stripe-gateway",
    "timeoutBudgetMs": 3000,
    "attempt": 1
  },
  "cause": {
    "code": "ETIMEDOUT",
    "message": "connect ETIMEDOUT 10.0.14.22:443",
    "cause": {
      "code": "ECONNRESET",
      "message": "socket hang up"
    }
  }
}
```

**3. Authorization failure (expected, not retryable, 403 — deliberately sparse metadata, no internal details leaked to caller):**

```json
{
  "v": 1,
  "code": "ORDERS.AUTH.FORBIDDEN",
  "message": "The authenticated user does not have permission to cancel this order.",
  "httpStatus": 403,
  "retryable": false,
  "traceId": "trc_c410f9a3",
  "timestamp": "2026-07-01T14:35:10.004Z",
  "metadata": {
    "requiredScope": "orders:cancel",
    "orderId": "ord_5a119b"
  }
}
```

Notice what's *not* in example 3: no user ID, no internal role names, no stack trace. That's boundary translation at work (see L05) — the envelope crossing to an external caller is deliberately thinner than what gets logged internally against the same `traceId`.

## Pitfalls

- **Using the message field as the de facto code.** If any code anywhere does `if (err.message.includes("declined"))`, the envelope has failed at its one job. The fix is always "add or use a code," never "make the message more parseable."
- **Free-text or unnamespaced codes.** `"error": "bad_input"` collides across every service that ever writes that string. Namespace by domain (`ORDERS.VALIDATION.INVALID_FIELD`), not just by shape.
- **Renaming or repurposing a shipped code.** Codes are a public contract the moment one external consumer branches on them. Treat renames like removing a field from a public API — deprecate, dual-emit, then remove, with a version bump for anything breaking.
- **Swallowing the cause chain at a boundary.** Catching a low-level error and re-throwing a clean domain error *without* attaching the original as `cause` destroys the only evidence of what actually broke. Six months later an on-call engineer sees `ORDERS.UPSTREAM.PAYMENT_GATEWAY_TIMEOUT` and has no way to tell if it was DNS, TLS, or the gateway actually being down.
- **Metadata that's actually PII or secrets.** Don't put a full credit card number, password, or unredacted auth token in `metadata` "because it's useful for debugging" — it now flows into every log sink and error tracker with whatever retention and access policy those have, which is rarely the one your compliance team assumes. See [[../owasp-top-10/_index.md]] and [[../threat-modeling/_index.md]].
- **One giant code, `INTERNAL_ERROR`, for everything unexpected.** That's fine *as a fallback* (see `ORDERS.INTERNAL.UNEXPECTED` above) but if 80% of your errors carry that code, the taxonomy step (workflow step 1) was skipped, not the schema step.
- **No `retryable` field, forcing every caller to hardcode "is this code retryable" logic themselves.** That logic then drifts out of sync per-consumer. Put the answer in the envelope once.
- **Confusing the envelope's `httpStatus` with the transport status everywhere.** A message-queue consumer or gRPC handler has no HTTP status to set, but still benefits from the same code/cause/metadata shape — don't let "we're not on HTTP" become an excuse to abandon the envelope; just map the code to whatever transport-native failure signal applies (see [[../message-queues/_index.md]]).
- **No version field, then a breaking change ships silently.** A consumer written against v1 that assumed `metadata.field` always exists on `VALIDATION.INVALID_FIELD` breaks the day someone "cleans up" the schema without a version bump.
- **Reinventing the envelope per-service with no shared library.** In a microservices org, if each service hand-rolls its own envelope shape, boundary translation (L05) has to happen at every single hop instead of once. Ship the envelope type as a shared package (see [[../microservices/_index.md]] and [[../backend-architecture-patterns/_index.md]]).

## Terms used

- **Error envelope** — the stable structured shape (code, message, cause, metadata, etc.) that every error is packaged into before crossing a boundary.
- **Error code** — a stable, namespaced, machine-branchable identifier for a category of failure; distinct from the human-readable message.
- **Cause chain / wrapped error** — the practice of attaching the lower-level error that triggered this one (via `cause`, `%w`, chained exceptions) instead of discarding it when translating error types.
- **Metadata** — structured, code-specific contextual fields (e.g. which field, which order ID) attached to an envelope instance.
- **Correlation ID / trace ID** — an identifier shared across all logs, traces, and errors for a single request, used to reassemble the full story of a failure.
- **Retryable flag** — a boolean (or richer retry-policy field) telling a caller whether the same request can be safely retried as-is.
- **Schema versioning** — an explicit version field on the envelope shape itself, so breaking changes can be introduced without silently corrupting existing consumers.
- **Boundary translation** — converting an internal error representation into the (often thinner, sanitized) shape exposed to an external caller; covered in depth in L05.
- **Closed vs append-only vocabulary** — a code list that either never changes (closed) or only ever grows (append-only), as opposed to one that's freely renamed.

## Going deeper

Sibling lessons in this guide:
- Where the *code* vocabulary comes from in the first place: [[./L01-taxonomy-of-errors.md]]
- What determines whether an error even reaches the point of being wrapped in an envelope, vs handled silently at the failure site: [[./L02-decision-at-failure-site.md]]
- Who is responsible for reading a populated envelope once it exists: [[./L04-propagate-or-handle.md]]
- How the envelope's shape changes as it crosses a service boundary (this lesson's "not in example 3" note, expanded): [[./L05-boundary-translation.md]]
- How `retryable` and `httpStatus` feed the fail-closed/fail-open decision: [[./L06-fail-closed-vs-fail-open.md]]
- Why every envelope must actually reach a log/trace sink, not just exist in code: [[./L07-no-error-dies-silently.md]]
- How envelopes carry the metadata that bulkheads and circuit breakers key off of: [[./L08-containing-blast-radius.md]]
- How the envelope shape has to survive queues and sagas, not just synchronous calls: [[./L09-partial-failure-distributed.md]]
- How one org standardizes this envelope shape across every service instead of each team inventing its own: [[./L10-architect-org-standard.md]]

Existing corpus guides worth pulling in:
- API contract design for how the envelope surfaces at a REST boundary: [[../api-design/_index.md]] and [[../rest/_index.md]]
- Wiring `code`, `traceId`, and `cause` into traces: [[../opentelemetry/_index.md]]
- Wiring the envelope into error tracking/alerting: [[../sentry/_index.md]] and [[../slos-and-alerting/_index.md]]
- Not leaking sensitive data through `metadata`: [[../owasp-top-10/_index.md]] and [[../threat-modeling/_index.md]]
- Documenting the code vocabulary as a real contract: [[../design-docs-adrs/_index.md]]
- Reviewing that new `throw`/`catch` sites actually populate the envelope correctly: [[../code-review/_index.md]]
- How the envelope shape needs to survive across service and process boundaries: [[../microservices/_index.md]] and [[../distributed-systems/_index.md]]
- Domain modeling for deciding what counts as a distinct error code in the first place: [[../domain-driven-design/_index.md]]
- How this data feeds an incident timeline after the fact: [[../incident-response/_index.md]]
