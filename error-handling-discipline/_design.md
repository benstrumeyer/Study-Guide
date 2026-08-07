# Design: Error Handling as a Discipline

**Cluster:** resilience
**Scope:** Error taxonomies (expected vs unexpected, recoverable vs fatal), error contracts and envelopes, propagation vs handling boundaries, fail-closed, blast radius, no swallowed errors.

## Ladder (concepts_ladder)

1. error-taxonomy — error vs exception vs fault vs failure
2. expected-vs-unexpected — expected (domain) errors vs unexpected (bug/fault) errors
3. recoverable-vs-fatal — the decision made at the failure site
4. error-envelope — error contracts and envelopes (code, message, cause chain, metadata)
5. propagation-vs-handling — who owns the catch block
6. boundary-translation — internal errors vs external contracts
7. fail-closed-vs-fail-open — choosing the safe default under uncertainty
8. no-swallowed-errors — observability as a structural guarantee, not a habit
9. blast-radius-containment — bulkheads, circuit breakers, timeout budgets
10. retry-and-idempotency — retry semantics and idempotency
11. distributed-partial-failure — sagas, dead-letter queues, poison messages
12. org-level-standard-and-feedback-loop — org-level error handling standards and the incident feedback loop

## Lessons

| # | Filename | Title | Teaches | Artifact |
|---|---|---|---|---|
| 1 | `L01-taxonomy-of-errors.md` | Naming the Beast: A Taxonomy of Errors | error taxonomy (error vs exception vs fault vs failure); expected vs unexpected errors; recoverable vs fatal (introduced) | A taxonomy worksheet applying the classification to 10 real failures pulled from an existing codebase or production log, each labeled and justified in one sentence. |
| 2 | `L02-decision-at-failure-site.md` | The Decision at the Failure Site | recoverable vs fatal; fail-fast vs fail-safe framing; cost of misjudging severity at the failure site | An annotated real function where every error path is labeled with its recovery decision (continue / degrade / retry / halt) and a one-sentence justification. |
| 3 | `L03-error-envelope-design.md` | Designing the Error Envelope | error contracts and envelopes; error code vs human-readable message; cause chaining / wrapped errors; stable identifiers callers can branch on | A versioned error envelope type/schema (e.g., TypeScript or JSON Schema) for a real or sample service, with three populated example instances. |
| 4 | `L04-propagate-or-handle.md` | Propagate or Handle: The Rule for Every Catch Block | propagation vs handling; catch-log-rethrow anti-pattern; error laundering (losing the original cause) | A call-stack diagram of a real multi-layer request path with each layer marked "propagate" or "handle" and the reasoning for each. |
| 5 | `L05-boundary-translation.md` | Boundaries Are Where Errors Change Shape | boundary translation; internal vs external error contracts; domain error to transport error mapping | A boundary translation map (domain exceptions -> HTTP status/error codes) implemented for one real endpoint, with a test proving the mapping holds. |
| 6 | `L06-fail-closed-vs-fail-open.md` | Choosing the Safe Default: Fail-Closed vs Fail-Open | fail-closed vs fail-open; safe defaults under uncertainty; security-adjacent failure posture | A short decision memo plus a code diff converting one fail-open authorization or validation path in a sample app to fail-closed, with the tradeoff written down. |
| 7 | `L07-no-error-dies-silently.md` | No Error Dies Silently | no swallowed errors; error observability; empty-catch-block anti-pattern; dead-letter/quarantine as a fallback surface | An error-observability checklist plus one real code path instrumented with structured logging and a metric emitted on every catch, verified against a dashboard or log query. |
| 8 | `L08-containing-blast-radius.md` | Containing the Blast Radius | blast radius containment; circuit breakers and bulkheads; timeout budgets; retry with backoff | A resilience spec for one real external call (timeout value, retry policy, circuit breaker thresholds, isolation/bulkhead choice) plus its implementation. |
| 9 | `L09-partial-failure-distributed.md` | Partial Failure in a Distributed World | distributed/async partial failure; sagas and compensating actions; poison-message handling; idempotency under retries | A failure-mode map for one real multi-step distributed workflow (e.g., order -> payment -> fulfillment) showing every partial-failure state and its compensation or dead-letter path. |
| 10 | `L10-architect-org-standard.md` | The Architect: An Error Handling Standard for the Org | org-wide error handling standards; ADR for a shared error contract; code-review checklist integration; linking error handling policy to error budgets/SLOs and postmortems | An ADR-style "Error Handling Standard" document: shared taxonomy, canonical envelope schema, boundary-translation rules, blast-radius defaults, and a review checklist ready to hand to a team. |

## Rubric dimensions

1. Taxonomy fluency — classifies any failure as expected/unexpected, recoverable/fatal within seconds
2. Error contract design — designs stable, versioned error envelopes callers can branch on programmatically
3. Propagation discipline — never writes a catch block without a clear reason it belongs at that frame
4. Boundary translation — never lets internal error types leak across an API/trust/process boundary
5. Fail-closed judgment — picks safe defaults under uncertainty, especially on security-adjacent paths
6. Zero-tolerance for silent failure — instruments every error path so nothing dies unlogged and uncounted
7. Blast-radius engineering — applies timeouts, circuit breakers, and bulkheads by default on external calls
8. Retry and idempotency correctness — retries never cause duplicate or inconsistent side effects
9. Distributed failure modeling — designs for partial failure and compensations rather than assuming atomicity
10. Incident-to-standard feedback loop — turns postmortems into taxonomy, envelope, or policy updates
11. Org-level standardization — can author and land a company-wide error handling standard others adopt
12. Error-code hygiene — error codes and messages stay stable, documented, and are never silently repurposed

## Existing-guide crosslinks

incident-response, slos-and-alerting, sre-reliability-engineering, distributed-systems, microservices, message-queues, api-design, rest, owasp-top-10, threat-modeling, design-docs-adrs, code-review, backend-architecture-patterns, systems-thinking, engineering-safely, concurrency, opentelemetry, sentry, domain-driven-design

## Missing concept guides flagged by design

None flagged — this design's `missing_concept_guides` list is empty; the scope is covered by the existing-guide crosslinks above.
