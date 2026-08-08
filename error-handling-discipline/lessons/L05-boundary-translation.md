# L05 — Boundaries Are Where Errors Change Shape

## Intuition

Think about what happens at a border crossing. Inside the country, people speak the local language, use local currency, follow local customs — none of that is anyone outside's business. At the crossing itself, there's a checkpoint: passports get translated into a standard format, currency gets exchanged at a published rate, and nobody on the other side ever sees your internal ID card, just a stamped, standardized document. The checkpoint is deliberate infrastructure. It doesn't happen by accident, and if it's missing or sloppy, things leak that shouldn't — counterfeit currency gets through, or your home address ends up on a form it never should have touched.

Software has the same checkpoints, and most teams build them badly or not at all. Every module boundary, every service-to-service call, every API endpoint, every queue consumer is a border crossing. On the inside, your code throws rich, specific, implementation-tied errors: `InsufficientFundsError`, `StaleAggregateVersionError`, a raw `PG::UniqueViolation` from the database driver, a `TypeError` from a null pointer three layers deep. None of that is the outside world's business, and none of it is safe or stable enough to hand to a client, a downstream service, or a queue consumer.

L01 taught you to name what kind of thing failed. L02 taught you who decides what to do about it. L03 taught you how to shape an error once you own it. L04 taught you who catches it and who lets it fly. This lesson is about the one place all of that internal discipline has to get re-translated into a completely different vocabulary — because the moment an error crosses a boundary, it stops being your team's problem to describe in your terms and becomes a contract with someone who doesn't know or care about your internals.

If you skip this translation, you get one of two failure modes, both bad: you leak internals (stack traces, SQL fragments, class names, file paths) to people who shouldn't see them, or you flatten everything into a meaningless generic failure that erases information the caller genuinely needed. The discipline in this lesson is what keeps both from happening.

## What's actually happening

**A boundary is any seam where the vocabulary changes.** That includes:

- **Process/network boundaries** — HTTP API, gRPC service, message queue, webhook.
- **Module/package boundaries inside one process** — a domain layer handing control to an infrastructure adapter, or a library your team publishes for other teams to consume.
- **Third-party boundaries** — anything a database driver, an SDK, or an external HTTP client throws at you.
- **Presentation boundaries** — a CLI, a UI, a scheduled job's exit code.

At every one of these, errors cross in **two directions**, and both need a deliberate translation layer:

1. **Inbound translation** (external → internal): untrusted input, a foreign exception type, a driver-specific error code — gets converted into your domain's vocabulary before your business logic ever touches it. This is the *anti-corruption layer* from Domain-Driven Design: a Postgres `23505 unique_violation` becomes a `DuplicateEmailError`; a third-party payment SDK's `CardDeclinedException` becomes your own `PaymentDeclinedError`. Your domain code should never know what database driver or vendor SDK you're using.

2. **Outbound translation** (internal → external): your domain's rich, specific exceptions get converted into the boundary's contract — an HTTP status + error body, a gRPC status code, a queue ack/nack decision, a CLI exit code. This is the direction most teams under-invest in, and it's the focus of this lesson's artifact.

```mermaid
flowchart LR
    Ext["External caller /<br/>third-party SDK"] -->|"inbound translation<br/>(anti-corruption layer)"| Boundary(("Boundary"))
    Boundary -->|"internal domain call"| Domain["Domain / business logic"]
    Domain -->|"internal exception"| Boundary
    Boundary -->|"outbound translation<br/>(sanitized contract)"| Ext2["Client / downstream service"]
```
*Every boundary translates in both directions — foreign errors coming in, domain errors going out.*

Why the shape actually has to *change*, not just get relabeled:

| Property | Internal error | External contract |
|---|---|---|
| Audience | Your team, your logs, your debugger | A client, another team, another company |
| Vocabulary | Rich, specific, tied to implementation (`OptimisticLockException`, `AccountRow`, SQL state codes) | Small, stable, versioned (`404`, `INSUFFICIENT_FUNDS`, `INVALID_ARGUMENT`) |
| Detail level | Full cause chain, stack trace, internal IDs | Sanitized message, public-safe fields only, correlation ID |
| Stability | Can change every sprint as you refactor | Must stay stable — it's an API contract, versioned like one |
| Failure to translate | A bug | A security defect (OWASP A05:2021 — Security Misconfiguration / information disclosure) and a breaking API change |

That last row is the part people miss: an untranslated internal error leaking across a boundary isn't just ugly, it's a security bug (stack traces reveal file paths, framework versions, sometimes query fragments with table/column names an attacker can use) *and* an API stability bug (a client that pattern-matched on your old exception's `.message` string breaks the next time you refactor, because you never gave them a contract — you gave them your internals by accident).

The fix is structural, not habitual: **translation happens in one place per boundary, as a dedicated layer, driven by an explicit map** — not scattered `try/catch` blocks with ad hoc `if (err.message.includes(...))` string-sniffing at each call site. A boundary translator is a function (or middleware, or interceptor) with one job: take whatever the inside threw, and return whatever the outside contract requires. It has three jobs at minimum:

- Look up the specific translation for known domain error types.
- Redact/strip anything unsafe (stack traces, internal identifiers, cause chains) from what crosses.
- Provide a **fail-closed default** for anything *not* in the map — an unmapped exception must never fall through to something more specific than "internal error," because an unmapped 500 is safe and an unmapped 200 (or worse, a leaked internal string) is not.

This is also why boundary translation has to be tested as a contract, not just eyeballed: the map is code, the map can silently drift when someone renames or removes a domain exception class, and a silently-broken map turns a `404` into a `500` with zero visible diff in a code review that only touches the domain layer.

## The workflow

1. **Inventory every boundary in the system.** Draw it if you have to — HTTP API surface, gRPC surface, every queue consumer, every repository/DB adapter, every third-party SDK call site, any package you publish for other teams. If a system diagram doesn't already mark these, that's itself a gap (see `../distributed-systems/_index.md` and `../microservices/_index.md`).

2. **For each boundary, decide the contract shape it needs**, because it is *not* the same shape everywhere:
   - HTTP → status code + structured error body (RFC 7807 `application/problem+json` is a good default).
   - gRPC → a `google.rpc.Status` code (`INVALID_ARGUMENT`, `NOT_FOUND`, `FAILED_PRECONDITION`, `INTERNAL`, …), not an HTTP status shoehorned in.
   - Queue consumer → not a status code at all, but a **retry decision**: ack (done), nack-and-retry (transient), or dead-letter (poison — see `../message-queues/_index.md` and L09).
   - CLI → an exit code + stderr message, no stack trace unless `--verbose`.
   - Internal library boundary → your own typed error hierarchy, documented and versioned like any other API (see `../api-design/_index.md`).

3. **Build the translation map as a single, explicit table**, not inline conditionals. One file, one function, one source of truth per boundary. Example shape: `Map<ErrorConstructor, { status, code, publicMessage }>`.

4. **Implement translation as infrastructure, not business logic** — an Express/Fastify error-handling middleware, a gRPC interceptor, a queue consumer's outer wrapper, a repository adapter's catch block. Domain code throws domain errors and knows nothing about HTTP or gRPC (this is the hexagonal / ports-and-adapters shape: the domain is the hexagon's core, the boundary adapters are the edges — see `../backend-architecture-patterns/_index.md`).

5. **Decide, per field, what's preserved vs. redacted vs. logged-only.** The cause chain (L03) and stack trace go to your logs/tracing system with a correlation ID (see `../opentelemetry/_index.md`, `../sentry/_index.md`) — never into the response body. The public message is a separate, deliberately-written, user-safe string.

6. **Default to fail-closed for anything unmapped.** An exception type the map doesn't recognize is, by definition, one you haven't reasoned about yet — treat it like a fault (L01), return the boundary's generic failure code, and log it loudly. Never let an unmapped error "pass through" more informative than that.

7. **Write a contract test per boundary** that asserts the mapping holds: given domain error X, the boundary returns exactly status/code Y, and the body never contains stack traces, SQL, or internal file paths. Treat changes to the mapping table like changes to a public API — code review it as one.

8. **Watch for boundary chains.** In a call graph like `API → Service A → Service B`, each hop is its own boundary. If B returns a translated `404`, and A's outbound HTTP client re-wraps that into a generic `Error` before A's own boundary translates *again*, you can lose the original signal and the client of A gets a `500` for what was really a `404` two hops down. Boundary translators need to know how to *recognize and re-propagate* a well-formed upstream error contract, not just wrap everything they didn't throw themselves.

## Produce the artifact

**The endpoint:** `POST /accounts/:id/withdraw` — a funds-withdrawal endpoint, because it has a naturally rich domain-error surface: not found, invalid input, business-rule violation, and concurrency conflict all show up for free.

**Step 1 — domain errors that know nothing about HTTP.**

```typescript
// domain/errors.ts
export abstract class DomainError extends Error {
  abstract readonly kind: string;
  constructor(message: string, readonly cause?: unknown) {
    super(message);
  }
}

export class ValidationError extends DomainError {
  readonly kind = "VALIDATION_ERROR";
  constructor(message: string, readonly field: string) { super(message); }
}

export class AccountNotFoundError extends DomainError {
  readonly kind = "ACCOUNT_NOT_FOUND";
  constructor(readonly accountId: string) {
    super(`Account ${accountId} not found`);
  }
}

export class InsufficientFundsError extends DomainError {
  readonly kind = "INSUFFICIENT_FUNDS";
  constructor(readonly accountId: string, readonly available: number, readonly requested: number) {
    super(`Account ${accountId} has ${available}, requested ${requested}`);
  }
}

export class ConcurrentModificationError extends DomainError {
  readonly kind = "CONCURRENT_MODIFICATION";
  constructor(readonly accountId: string) {
    super(`Account ${accountId} was modified concurrently`);
  }
}
```

Note: no `AccountNotFoundError` field ever says "404." The domain doesn't know what a 404 is. That knowledge belongs entirely to the boundary.

**Step 2 — the translation map (the artifact's core).**

```typescript
// http/errorTranslation.ts
import {
  DomainError, ValidationError, AccountNotFoundError,
  InsufficientFundsError, ConcurrentModificationError,
} from "../domain/errors";

interface Translation {
  status: number;
  code: string;
  publicMessage: (err: DomainError) => string;
}

// Single source of truth: domain error constructor -> external contract.
const TRANSLATION_MAP = new Map<Function, Translation>([
  [ValidationError, {
    status: 400,
    code: "VALIDATION_ERROR",
    publicMessage: (e) => e.message,
  }],
  [AccountNotFoundError, {
    status: 404,
    code: "ACCOUNT_NOT_FOUND",
    publicMessage: () => "Account not found.",
  }],
  [InsufficientFundsError, {
    status: 422,
    code: "INSUFFICIENT_FUNDS",
    publicMessage: () => "Insufficient funds for this withdrawal.",
  }],
  [ConcurrentModificationError, {
    status: 409,
    code: "CONCURRENT_MODIFICATION",
    publicMessage: () => "This account was updated by another request. Please retry.",
  }],
]);

// RFC 7807-shaped fail-closed default for anything not in the map.
const FALLBACK: Translation = {
  status: 500,
  code: "INTERNAL_ERROR",
  publicMessage: () => "An unexpected error occurred.",
};

export function translateError(err: unknown, correlationId: string) {
  const translation =
    err instanceof DomainError
      ? TRANSLATION_MAP.get(err.constructor) ?? FALLBACK
      : FALLBACK;

  if (translation === FALLBACK) {
    // Full detail goes to logs/tracing only — never to the response body.
    logger.error("unmapped or non-domain error at HTTP boundary", { err, correlationId });
  }

  return {
    status: translation.status,
    body: {
      type: `https://api.example.com/errors/${translation.code}`,
      title: translation.code,
      status: translation.status,
      detail: err instanceof DomainError ? translation.publicMessage(err) : translation.publicMessage(err as any),
      correlationId,
    },
  };
}
```

**Step 3 — wire it as boundary infrastructure, not inline in the handler.**

```typescript
// http/errorMiddleware.ts
import { translateError } from "./errorTranslation";

export function errorMiddleware(err: unknown, req, res, next) {
  const { status, body } = translateError(err, req.correlationId);
  res.status(status).json(body);
}
```

The route handler itself just calls the domain and lets errors propagate (L04's "propagate by default" rule) — it never touches HTTP concerns:

```typescript
// http/routes/withdraw.ts
app.post("/accounts/:id/withdraw", async (req, res, next) => {
  try {
    const result = await withdrawFunds(req.params.id, req.body.amount);
    res.status(200).json(result);
  } catch (err) {
    next(err); // -> errorMiddleware
  }
});
```

**Step 4 — the test that proves the mapping holds.**

```typescript
// http/errorTranslation.test.ts
import request from "supertest";
import { app } from "../app";
import * as domain from "../domain/withdrawFunds";

describe("POST /accounts/:id/withdraw — boundary translation", () => {
  test.each([
    [new domain.ValidationError("amount must be positive", "amount"), 400, "VALIDATION_ERROR"],
    [new domain.AccountNotFoundError("acc_123"), 404, "ACCOUNT_NOT_FOUND"],
    [new domain.InsufficientFundsError("acc_123", 10, 500), 422, "INSUFFICIENT_FUNDS"],
    [new domain.ConcurrentModificationError("acc_123"), 409, "CONCURRENT_MODIFICATION"],
  ])("maps %p to %i / %s", async (thrown, expectedStatus, expectedCode) => {
    jest.spyOn(domain, "withdrawFunds").mockRejectedValue(thrown);

    const res = await request(app).post("/accounts/acc_123/withdraw").send({ amount: 50 });

    expect(res.status).toBe(expectedStatus);
    expect(res.body.title).toBe(expectedCode);
    // The load-bearing security assertion: nothing internal leaks.
    expect(JSON.stringify(res.body)).not.toMatch(/at\s+\w+\s+\(.*:\d+:\d+\)/); // no stack frames
    expect(res.body).not.toHaveProperty("stack");
  });

  test("unmapped error fails closed to 500, not a partial leak", async () => {
    jest.spyOn(domain, "withdrawFunds").mockRejectedValue(new TypeError("cannot read property 'x' of undefined"));

    const res = await request(app).post("/accounts/acc_123/withdraw").send({ amount: 50 });

    expect(res.status).toBe(500);
    expect(res.body.title).toBe("INTERNAL_ERROR");
    expect(res.body.detail).toBe("An unexpected error occurred.");
    expect(JSON.stringify(res.body)).not.toContain("cannot read property");
  });
});
```

That second test is the one that actually proves the *discipline*, not just the happy path: an error the map doesn't know about must degrade to the safe default, never to something more specific or more revealing.

## Pitfalls

- **The leaky boundary.** A raw driver exception, SDK error, or unhandled `TypeError` reaches the client with a full stack trace, SQL fragment, or internal file path still attached. This is the single most common real-world instance of OWASP's "improper error handling" — see `../owasp-top-10/_index.md`. It happens whenever a framework's default error handler is left in place in production instead of a boundary translator.

- **String-matching on `.message` instead of using types.** `if (err.message.includes("not found"))` breaks silently the moment someone rewords the message for a log-readability tweak. Translate on the error's *type* (or an explicit discriminant like the `kind` field above), never on its prose.

- **Inconsistent mapping across endpoints.** The same `InsufficientFundsError` returns `422` on one endpoint and `400` on another because two different engineers each wrote their own inline translation instead of sharing one map. This is exactly why the map has to be a single reviewed artifact, not implicit per-handler convention.

- **Losing the cause chain in translation.** Converting `InsufficientFundsError` to a `422` and discarding the original error object entirely means when this fires 40 times in prod, there's no correlation ID, no cause chain, nothing for on-call to grep for. Log the full internal error server-side (with correlation ID) even as you strip it from the response — translation should redact for the client, not for your own logs.

- **Conflating faults and expected errors at the boundary.** Mapping *every* domain error to `500` "to be safe" throws away the taxonomy work from L01/L02 — a client that sent an invalid amount deserves a `400` they can act on, not a `500` that tells them to call support. The boundary is where that upstream decision either gets honored or destroyed.

- **Re-wrapping across boundary chains and losing the original signal.** Service A calls Service B; B's HTTP boundary correctly translates a domain error to a `404`. If A's HTTP client wraps every non-2xx into a generic `UpstreamError` before A's own boundary translates *again*, A's client gets a `500` for what was genuinely a `404` two hops away. Boundary translators in a call chain need to recognize and re-propagate an already-well-formed contract, not blindly re-wrap it (see `../distributed-systems/_index.md`).

- **No contract test on the map, so it silently drifts.** Someone renames `AccountNotFoundError` to `AccountMissingError` during a refactor. The translation map still has the old class reference. The endpoint keeps compiling — TypeScript won't catch a `Map` key that's stale at runtime — but the mapped case now falls through to the `500` default, and nobody notices until a client reports the wrong status code weeks later. The test in this lesson's artifact exists specifically to catch this.

- **Treating boundary translation as an HTTP-only concern.** A queue consumer that catches a `PoisonMessageError` and tries to map it to an HTTP status code is applying the wrong contract to the wrong boundary — a queue boundary needs a retry/ack/dead-letter decision, not a status code (this is developed further in L09). An internally-published library handing raw exception *types* to other teams — instead of a documented, stable error contract — is making the same mistake at a module boundary instead of a network one.

- **Forgetting the inbound direction.** Teams remember to translate domain errors *out* to HTTP but forget to translate driver/SDK errors *in* — so a raw `PG::UniqueViolation` ends up thrown straight out of a repository method and handled (or mishandled) by business logic that has no business knowing what Postgres error codes mean. The anti-corruption layer runs both ways.

## Terms used

- **Boundary** — any seam in the system where the error vocabulary changes: a network hop, a module/package edge, a third-party integration, a presentation layer.
- **Boundary translation** — the deliberate conversion of an error from one side of a boundary's vocabulary to the other; implemented once, centrally, per boundary.
- **Anti-corruption layer** (DDD term) — the inbound-direction translation that converts a foreign system's errors/types into your domain's own vocabulary, so foreign implementation details never leak into your business logic.
- **Error contract** — the stable, versioned, documented shape an error takes once it crosses a boundary (status code + body schema, gRPC status, retry decision) — treated like an API, not like an implementation detail.
- **Transport error** — the boundary-specific representation of a failure (HTTP status/body, gRPC `Status`, queue nack) as opposed to the internal domain exception that caused it.
- **Ports and adapters / hexagonal architecture** — an architectural shape where domain logic (the "hexagon") is isolated from the outside world by adapters at its edges; boundary translators live in the adapters, never in the domain core.
- **RFC 7807 Problem Details** — a standard JSON shape (`type`, `title`, `status`, `detail`) for HTTP API error bodies; used here as the outbound contract format.
- **Fail-closed default mapping** — the rule that any error not explicitly recognized by the translation map degrades to the boundary's safest, least-informative failure response, never to something more specific.
- **Cause chain** — the linked trail from an external error back to its original internal trigger (see L03); preserved in logs/tracing even when stripped from the client-facing response.
- **Contract test** — a test that pins the boundary's behavior (which domain error maps to which external code, and that nothing unsafe leaks) so refactors can't silently break the mapping.

## Going deeper

- Sibling lessons: [L01 Naming the Beast: A Taxonomy of Errors](./L01-taxonomy-of-errors.md) · [L02 The Decision at the Failure Site](./L02-decision-at-failure-site.md) · [L03 Designing the Error Envelope](./L03-error-envelope-design.md) · [L04 Propagate or Handle: The Rule for Every Catch Block](./L04-propagate-or-handle.md) · [L06 Choosing the Safe Default: Fail-Closed vs Fail-Open](./L06-fail-closed-vs-fail-open.md) · [L07 No Error Dies Silently](./L07-no-error-dies-silently.md) · [L08 Containing the Blast Radius](./L08-containing-blast-radius.md) · [L09 Partial Failure in a Distributed World](./L09-partial-failure-distributed.md) · [L10 The Architect: An Error Handling Standard for the Org](./L10-architect-org-standard.md)
- API contract design for the outbound shape itself: `../api-design/_index.md` and `../rest/_index.md`.
- Domain-Driven Design's anti-corruption layer, for the inbound direction of translation: `../domain-driven-design/_index.md`.
- Layered/hexagonal structuring of where translators live: `../backend-architecture-patterns/_index.md`.
- Why leaky boundaries are a security defect, not just an aesthetic one: `../owasp-top-10/_index.md` and `../threat-modeling/_index.md`.
- Boundary translation across service hops and the re-wrapping pitfall: `../distributed-systems/_index.md` and `../microservices/_index.md`.
- Queue/async boundaries needing retry semantics instead of status codes: `../message-queues/_index.md`.
- Making the translation map (and changes to it) reviewable as a real contract: `../design-docs-adrs/_index.md` and `../code-review/_index.md`.
- Tracing the correlation ID from a translated client error back to the full internal cause chain: `../opentelemetry/_index.md` and `../sentry/_index.md`.
