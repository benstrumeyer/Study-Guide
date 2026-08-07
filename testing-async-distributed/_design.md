# Design: Testing Async & Distributed Systems

**Cluster:** testing
**Scope:** Testing nondeterminism: fake/controllable clocks, eventual consistency, message ordering, realtime/streaming, race conditions, flaky-by-nature tests, deterministic simulation.

## Ladder (concepts_ladder)

1. sampling-vs-proof — a passing async/distributed test is one sample from a combinatorial interleaving/ordering space, not a proof of correctness
2. controllable-time — advanceable virtual clocks / time-travel testing that fast-forward through timeouts, backoff, and TTLs instead of freezing "now"
3. race-provocation — deliberately forcing a suspected-bad thread/goroutine interleaving via injected sync points, confirmed with race-detector tooling and stress/soak runs
4. delivery-semantics-under-test — a fault-injecting fake broker that reorders, duplicates, and drops messages on command to prove idempotent-consumer and ordering handling
5. convergence-testing — replacing "sleep and hope it replicated" with bounded poll-until-converged assertions, plus testing conflict resolution and session guarantees
6. network-fault-injection-in-ci — fault-injecting proxies that simulate partitions/latency at the integration-test layer, distinct from production chaos engineering
7. realtime-connection-lifecycle-testing — simulating multiple streaming clients to test reconnection/resume, backpressure under a slow consumer, and fan-out ordering
8. deterministic-simulation-testing — running the whole system against a seeded, simulated network/disk/clock substrate so cluster behavior under faults is bit-for-bit reproducible
9. correctness-verification — recording real operation histories under an active fault schedule and checking them against a named consistency model (Jepsen-style, linearizability checkers)
10. testability-by-construction — org-wide platform convention that injectable clock/network/ID/random sources are the default, not a retrofit
11. flaky-by-nature-ci-policy — stability gates, seed-replay requirements, and quarantine rules for a class of test that is probabilistic by design, not by accident

## Lessons

| # | Filename | Title | Teaches | Artifact |
|---|---|---|---|---|
| 1 | `L01-sampling-not-proof.md` | The Sampling Problem: A Green Test Is One Sample, Not a Proof | sampling-vs-proof; interleaving-space; heisenbug; nondeterminism-taxonomy-for-distributed-code | A written interleaving inventory for one real async/concurrent test: every plausible ordering/interleaving the code under test could hit, which ones the single run actually sampled, and which remain unverified. |
| 2 | `L02-virtual-clocks.md` | Controlling Time: Virtual Clocks and Time-Travel Testing | virtual-clock; time-travel-testing; controllable-scheduler | A test suite for a retry-with-exponential-backoff or TTL-expiry feature built entirely on an advanceable fake clock, proving every timeout/backoff/expiry branch with sub-second suite runtime and no real sleeps. |
| 3 | `L03-provoking-races.md` | Provoking Races on Purpose: Stress Testing and Interleaving Injection | race-provocation; deterministic-interleaving-injection; race-detector-tooling; stress-soak-testing | A concurrency test using injected synchronization points (barriers/hooks) to force a specific suspected-bad interleaving, run under a race detector, with before/after confirmation via the forced test plus an N=1000 stress run. |
| 4 | `L04-message-ordering-delivery.md` | Message Ordering and Delivery Semantics Under Test | fault-injecting-fake-broker; idempotent-consumer-test; out-of-order-delivery-test; delivery-semantics | A fake in-memory broker with injectable reordering, duplication, and drop, plus a test suite proving one real consumer reaches the same end state under duplicated, reordered, and dropped-then-retried delivery. |
| 5 | `L05-eventual-consistency.md` | Testing Eventual Consistency: Convergence, Conflicts, and Session Guarantees | convergence-test; eventually-assertion-pattern; conflict-resolution-testing; session-guarantee-testing | A convergence test that writes to one replica, polls a second with a bounded timeout until values converge (reporting the observed window empirically), plus a companion test firing two concurrent conflicting writes and asserting the conflict-resolution outcome matches the documented rule. |
| 6 | `L06-network-fault-injection.md` | Simulating the Network: Partitions, Latency, and Partial Failure in CI | network-fault-injection-in-tests; fault-injecting-proxy; split-brain-integration-test; chaos-vs-ci-fault-injection | An integration test using a fault-injecting proxy in front of a real dependency that injects a mid-request latency spike then a full partition, asserting the caller's timeout/retry/circuit-breaker behavior — plus a paragraph distinguishing this CI-layer technique from production chaos engineering. |
| 7 | `L07-realtime-streaming-testing.md` | Testing Realtime and Streaming Systems: Reconnection, Backpressure, Fan-out | realtime-connection-lifecycle-testing; reconnection-resume-testing; backpressure-testing; multi-client-ordering-test | A test suite for a realtime feature (chat or live dashboard) simulating a client dropping/reconnecting mid-stream, a deliberately slow consumer under backpressure, and multiple fan-out clients — asserting no message loss, correct resume point, and preserved per-key ordering. |
| 8 | `L08-deterministic-simulation-testing.md` | Deterministic Simulation Testing: Replacing the World With a Seed | deterministic-simulation-testing; seeded-fault-injection; replay-from-seed; simulated-io-substrate | A design document, with a minimal working prototype for one component, of a deterministic simulation harness: the simulated clock/network/disk substrate, the seeded fault injector, and one documented case where a specific seed reproduced a bug that manual or chaos testing had failed to pin down reliably. |
| 9 | `L09-linearizability-verification.md` | Verifying the Guarantee: Linearizability Checkers and History-Based Testing | operation-history-recorder; linearizability-checker; property-based-distributed-invariants; jepsen-style-verification | A Jepsen-style verification plan for one real claimed guarantee (e.g., linearizable reads on a key): the fault schedule (partitions, process kills, clock skew), what the history recorder captures, which consistency checker/model you'd run against it, and one concrete violation the checker is designed to catch if the guarantee were actually broken. |
| 10 | `L10-testability-by-construction.md` | The Architect: Testability by Construction Across the Org | testability-by-construction; flaky-by-nature-ci-policy; org-wide-fault-injection-program; heisenbug-triage-playbook | An org-level charter: the platform conventions every service must follow (injectable clock/network/ID-generator/random source), the CI stability-gate and quarantine policy distinguishing flaky-by-nature from flaky-by-bug, the cadence and ownership of the chaos/DST program, and a one-page onboarding doc teaching a new engineer to triage a fresh heisenbug report. |

## Rubric dimensions

1. Identifies every nondeterminism source in an async/distributed code path (time, randomness, ordering, concurrency, network, partial failure) and knows which are already solved by unit-level determinism vs. require system-level technique
2. Replaces real sleeps/fixed waits with virtual clocks or bounded observable-condition polling, never a longer sleep
3. Designs a test that deliberately provokes a specific suspected race and confirms both the provocation and the fix with a race detector
4. Builds or wields a fault-injecting harness (fake broker, fault proxy) to test reordering, duplication, drops, latency, and partitions on command
5. Writes a convergence/'eventually' test for an eventually-consistent system without relying on fixed sleeps, and can state the observed convergence window empirically
6. Tests realtime/streaming reconnection, backpressure, and cross-client ordering guarantees, not just the happy-path connection
7. Can explain deterministic simulation testing and judge when it is worth building versus when chaos/integration testing is sufficient
8. Can design a Jepsen-style verification plan (fault schedule, history recorder, consistency checker) for a real, named guarantee
9. Distinguishes 'flaky because of a real bug the test exposed' from 'flaky because of test design' and applies the correct disposition (fix vs. redesign) rather than reflexive retry
10. Sets or follows org-wide conventions (injectable time/network/IDs) that make async/distributed code testable by construction rather than retrofitted
11. Can state, under hostile questioning, exactly which guarantees a given test suite verifies versus merely suggests, and what residual risk remains unverified
12. Knows where CI-layer fault injection ends and production chaos engineering begins, and does not conflate the two disciplines or their blast-radius rules

## Existing-guide crosslinks

- [distributed-systems](../distributed-systems/_index.md)
- [concurrency](../concurrency/_index.md)
- [message-queues](../message-queues/_index.md)
- [writing-good-tests](../writing-good-tests/_index.md)
- [integration-e2e-testing](../integration-e2e-testing/_index.md)
- [testing-strategy](../testing-strategy/_index.md)
- [sre-reliability-engineering](../sre-reliability-engineering/_index.md)
- [websockets](../websockets/_index.md)
- [testing-in-ci](../testing-in-ci/_index.md)
- [debugging](../debugging/_index.md)
- [quality-assurance](../quality-assurance/_index.md)

## Missing concept guide flagged by design

None — `missing_concept_guides` is empty in the design spec.
