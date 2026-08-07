# Design: Resilience & Failure Handling

**Cluster:** resilience
**Scope:** Retries with backoff + jitter, timeouts, circuit breakers, bulkheads, backpressure, load shedding, idempotency, graceful degradation, failing safe vs failing open.

## Ladder (concepts_ladder)

1. assume-failure-mindset — every network call is a contract with chaos, not a guarantee; ask "what happens when this fails" before the happy path
2. failure-taxonomy — transient vs permanent, partial vs total, fail-fast vs silent/hidden failure
3. timeouts-and-deadline-propagation — bound how long you wait, and carry a shrinking deadline end to end across a call chain
4. idempotency — the precondition that makes any repeated delivery (retry, redelivery, replay, recovery) safe instead of corrupting
5. retries-with-backoff-and-jitter — safe repetition that doesn't synchronize every client into a self-inflicted retry storm
6. circuit-breakers — fail fast and stop hammering a sick dependency so it can recover
7. bulkheads — isolate resource pools so one dependency's failure can't starve the rest via shared fate
8. backpressure-and-load-shedding — protect yourself under pressure, not just your dependencies; shed before you fall over
9. graceful-degradation-and-fail-safe-vs-fail-open — deliberately choose what happens when protection kicks in
10. proving-resilience — chaos/failure injection, game days, and instrumenting the resilience mechanisms themselves, not just the system
11. resilience-as-an-organizational-standard — paved-road defaults, design-review gates, and a policy for who owns the tradeoff

## Lessons

| # | Filename | Title | Teaches | Artifact |
|---|---|---|---|---|
| 1 | `L01-assume-failure-mindset.md` | Everything Fails: The Assume-Failure Mindset | assume-failure mindset; failure taxonomy (transient/permanent/partial); fail-fast vs silent failure; cascading failure (preview) | A failure-mode inventory for one real call chain you own: every dependency listed, its current on-failure behavior, and whether that failure is currently transient/permanent and visible/silent. |
| 2 | `L02-timeouts-deadline-propagation.md` | Timeouts and Deadline Propagation | timeout; deadline propagation; per-hop timeout budgeting; resource exhaustion from unbounded waits | A deadline budget table for a real multi-hop call chain: client-facing SLA, per-hop timeout allocation, and a check that the allocations sum correctly with margin. |
| 3 | `L03-idempotency-repetition-safe.md` | Idempotency: Making Repetition Safe | idempotency; idempotency key; natural vs enforced idempotency; at-least-once delivery | An idempotency design doc for one real write endpoint: key strategy, dedup storage + TTL, and the specific double-execution bug it prevents. |
| 4 | `L04-retries-backoff-jitter.md` | Retries With Exponential Backoff and Jitter | retry classification (retryable vs not); exponential backoff; jitter; retry storm / thundering herd; retry budget | A written retry policy for one client-dependency pair: retryable error list, backoff schedule with jitter, max attempts, and a retry budget capping total retry traffic. |
| 5 | `L05-circuit-breakers-fail-fast.md` | Circuit Breakers: Fail Fast, Let It Heal | circuit breaker states (closed/open/half-open); cascading failure containment; threshold tuning; fail-fast | A circuit breaker configuration plus state-transition diagram for one real dependency, with trip threshold, cooldown, and half-open probe rate justified against that dependency's real failure behavior. |
| 6 | `L06-bulkheads-blast-radius.md` | Bulkheads: Containing the Blast Radius | bulkhead; shared fate; resource pool isolation; blast radius | A resource-pool isolation map for one service: every shared pool (connections/threads/queues), which dependencies draw from it, and a redesigned isolation plan removing the worst shared-fate risk. |
| 7 | `L07-backpressure-load-shedding.md` | Backpressure and Load Shedding: Protecting Yourself | backpressure; load shedding; admission control; priority-based shedding | A load-shedding policy for one service under overload: the signal that triggers shedding, the priority order of what gets dropped first, and what the shed caller sees instead of a hang. |
| 8 | `L08-fail-safe-vs-fail-open.md` | Fail Safe vs Fail Open, and Designing the Degraded Path | graceful degradation; fail-safe vs fail-open; fallback design; silent vs loud degradation | A fail-safe/fail-open decision table across every dependency in one feature, paired with the specific degraded-path behavior for each, and a written justification for the fail-safe/fail-open call on the security- or money-sensitive rows. |
| 9 | `L09-proving-resilience-chaos-game-days.md` | Proving Resilience: Chaos, Game Days, and Watching the Mechanisms | chaos engineering / failure injection; game days; resilience-mechanism observability (breaker state, retry exhaustion, shed rate); verification vs assumption | A game-day script for one critical path: the failure you'll inject, the mechanism expected to fire, the dashboard panel that proves it fired, and pass/fail criteria. |
| 10 | `L10-architect-resilience-standard.md` | The Architect: Resilience as an Organizational Standard | paved-road resilience libraries/defaults; resilience review gates in design review; org-wide blast-radius standards; resilience-incident feedback loop into standards | An org-level resilience standard: default timeout/retry/circuit-breaker requirements for any new service, the checklist item added to design review, and the policy for who can grant an exception and how postmortem learnings update the standard. |

## Rubric dimensions

1. Assume-failure mindset — do you instinctively ask "what happens when this fails" before shipping the happy path?
2. Timeouts & deadline propagation — is every cross-process call bounded, with budgets that sum correctly end to end?
3. Idempotency — can you make a write safe to repeat before you bolt retries onto it?
4. Retry discipline — backoff + jitter + a retry budget, or naive immediate/unbounded retries that cause storms?
5. Circuit breakers — tuned thresholds that contain cascades without tripping on normal noise?
6. Bulkheads — are resource pools isolated so blast radius is contained rather than shared?
7. Backpressure & load shedding — do you protect yourself under load, not just react to your dependencies failing?
8. Degradation judgment — is fail-safe vs fail-open decided deliberately per dependency, or defaulted without thought?
9. Verification — do you prove resilience with chaos/game days, or just hope the mechanisms work?
10. Organizational standardization — is resilience a paved-road default and a review gate, or one engineer's personal habit?

## Existing-guide crosslinks

sre-reliability-engineering, distributed-systems, message-queues, backend-architecture-patterns, backend-performance, incident-response, slos-and-alerting, microservices, concurrency, api-design, rest, networking, processes, threat-modeling, system-design

## Missing concept guide flagged by design

None flagged by design.
