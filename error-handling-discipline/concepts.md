# Error Handling as a Discipline — Concepts (the route up)

1. **error-taxonomy** — Start by learning to name what actually happened: an error, exception, fault, and failure are related but distinct concepts, and the vocabulary you use shapes the decisions you make next.
2. **expected-vs-unexpected** — Split every failure into expected (domain) errors your code anticipated — invalid input, insufficient funds — versus unexpected errors (bugs, faults) nothing anticipated; they deserve fundamentally different handling.
3. **recoverable-vs-fatal** — At the exact failure site, decide whether the system can continue degraded, retry, or must halt — this is a deliberate judgment call, not a default catch-all response.
4. **error-envelope** — Give every error a stable, structured shape (code, message, cause chain, metadata) instead of a bare string, so callers can branch on it programmatically instead of parsing text.
5. **propagation-vs-handling** — Ask, at every catch block, whether this exact frame can actually do something about the failure — if not, let it propagate instead of catching, logging, and rethrowing out of habit.
6. **boundary-translation** — Recognize that internal errors are not external errors: design an explicit translation layer at every module, API, and process boundary so internals never leak.
7. **fail-closed-vs-fail-open** — When an error handler itself doesn't know what happened, choose the safe default deliberately — fail-closed (lock) is usually right on security-adjacent paths, fail-open (leak) rarely is.
8. **no-swallowed-errors** — Build the structural guarantee, not just the habit, that every error gets logged, counted, or surfaced somewhere — an empty catch block should be impossible to ship unnoticed.
9. **blast-radius-containment** — Apply timeouts, circuit breakers, and bulkheads so one failing dependency degrades a feature instead of taking down the whole system.
10. **retry-and-idempotency** — Once you retry anything, you need idempotency — design writes so a retried operation never duplicates or corrupts a side effect.
11. **distributed-partial-failure** — Across network calls and queues, "it failed" isn't binary — design for partial failure with sagas, dead-letter queues, and poison-message handling instead of assuming atomic transactions.
12. **org-level-standard-and-feedback-loop** — Finish by turning the previous eleven rungs into a company-wide standard, and close the loop so every incident feeds back into the taxonomy, envelope, or policy.
