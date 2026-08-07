# Error Handling as a Discipline — Dictionary

**Error taxonomy** — A shared vocabulary and classification scheme for failures — distinguishing error, exception, fault, and failure as related but distinct concepts — so a team can talk about what went wrong precisely instead of lumping everything under "error."

**Expected error / domain error** — A failure the business logic explicitly anticipates as a normal outcome of the domain, such as insufficient funds or a duplicate email. It's not a bug, and the code should model it as a first-class outcome rather than an exceptional one.

**Unexpected error / fault** — A failure the code did not anticipate — a null dereference, a dropped connection, a bug — indicating either a defect or an environment the system wasn't designed to handle.

**Recoverable error** — A failure the system can respond to by continuing (possibly degraded), retrying, or falling back, without halting the operation entirely.

**Fatal / unrecoverable error** — A failure so severe or ambiguous that the only safe response is to halt the current operation (or process) rather than attempt to continue in an unknown state.

**Error envelope** — A stable, structured shape for representing an error — typically a code, human-readable message, cause chain, and metadata — so callers can inspect and branch on it programmatically instead of parsing free-text strings.

**Error code vs error message** — The error code is a stable, machine-readable identifier callers can branch on; the error message is a human-readable string for logs and UI. Conflating them — branching on message text — breaks the moment the wording changes.

**Cause chaining (wrapped/nested errors)** — The practice of wrapping a lower-level error inside a higher-level one while preserving the original as a "cause," so the full chain of what actually happened is never lost as an error crosses layers.

**Propagation** — Letting an error continue up the call stack unhandled at the current frame because that frame has no useful action to take on it — the deliberate alternative to catching everything everywhere.

**Swallowed error (catch-and-ignore)** — An error caught and silently discarded, with no logging, metric, or rethrow. The failure disappears from observability entirely, and nobody finds out until downstream symptoms appear.

**Catch-log-rethrow anti-pattern** — Catching an error at every layer just to log it and immediately rethrow, producing duplicate log noise without adding any handling value at that frame.

**Error laundering** — Catching an error and re-throwing a new, unrelated error type without preserving the original cause, so the true root cause is lost by the time anyone investigates.

**Boundary translation** — The explicit mapping of internal error types to external contracts at a module, API, or process boundary — for example, mapping a domain exception to an HTTP status code — so internal implementation details never leak to callers.

**Fail-closed** — Choosing, under uncertainty about what actually failed, to deny access or reject the operation by default. The safer posture on security-adjacent paths, since the cost of a false denial is usually lower than the cost of a false grant.

**Fail-open** — Choosing, under uncertainty, to allow the operation to proceed by default. Sometimes correct for availability-critical, non-security paths, but a common source of authorization bugs when applied to trust decisions.

**Blast radius** — The scope of damage a single failure can cause — how much of the system is affected when one dependency, service, or component fails — and the thing that timeouts, bulkheads, and circuit breakers exist to limit.

**Bulkhead pattern** — Isolating resources (thread pools, connection pools, capacity) per dependency or tenant so that one overwhelmed or failing component can't exhaust resources shared by the rest of the system.

**Circuit breaker** — A guard that stops sending requests to a dependency after it starts failing repeatedly, giving it time to recover and preventing the caller from wasting resources on calls likely to fail.

**Timeout budget** — An explicit maximum time allotted to an operation or call chain, allocated across the layers involved, so no single slow dependency can hold resources indefinitely or blow the caller's own deadline.

**Retry with backoff** — Reattempting a failed operation after a delay that increases between attempts (often with jitter), to recover from transient failures without hammering an already-struggling dependency.

**Idempotency** — The property that performing an operation multiple times has the same effect as performing it once. Essential for retries to be safe, typically implemented with idempotency keys or naturally idempotent operations (e.g., "set to X" instead of "add X").

**Dead-letter queue (DLQ)** — A holding queue for messages that repeatedly fail processing, so they're quarantined for inspection instead of blocking the main queue or being silently dropped.

**Poison message** — A message that can never be processed successfully (due to malformed data or a deterministic bug) and will fail every retry. Recognizing and routing these to a DLQ prevents infinite retry loops.

**Saga / compensating transaction** — A pattern for multi-step distributed workflows where each step has a corresponding "undo" action (the compensation), used to unwind partial progress when a later step fails, since a true atomic transaction isn't available across services.

**Partial failure** — The state where some steps of a multi-step or distributed operation succeeded and others failed, leaving the system in an intermediate state that must be explicitly designed for rather than assumed away.

**Error budget** — The allowed amount of unreliability (derived from an SLO) a system can spend before it's considered out of compliance. Ties error-handling and reliability work to a concrete, negotiated number rather than an abstract goal of "zero errors."

**Sentinel error** — A specific, well-known error value or instance used as a comparable signal for a particular condition (e.g., a documented "not found" error), letting callers check for it directly instead of parsing messages or codes.

**Exception vs return-value error handling** — Two competing strategies for signaling failure: exceptions unwind the stack automatically and are easy to ignore by omission, while return-value/result types force the caller to explicitly acknowledge the error at the call site.

**Postmortem / incident review** — A structured after-the-fact review of an incident that identifies what failed, why existing error handling didn't catch or contain it, and what taxonomy, envelope, or policy change should prevent a recurrence.
