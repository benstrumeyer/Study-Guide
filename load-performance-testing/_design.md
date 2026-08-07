# Design Spec — Load & Performance Testing

Source: `load-performance-testing.json` · cluster: **testing**

**Scope:** k6/Gatling/Locust; load vs stress vs soak vs spike; SLIs under load, percentiles, capacity planning, finding the knee, backpressure verification.

## Concepts ladder (12 rungs → mapped to 10 lessons)
1. A load test is a falsifiable question, not a vibe check
2. The taxonomy: load vs stress vs soak vs spike
3. Percentiles and tail latency
4. Tool anatomy — k6, Gatling, Locust
5. Traffic shape realism
6. Coordinated omission
7. Finding the knee
8. Soak and spike dynamics
9. Backpressure and graceful degradation
10. Safe execution
11. Continuous performance testing
12. Capacity forecasting and the org-wide performance testing program

## Lessons (10)

| # | Title | One-line | Artifact |
|---|---|---|---|
| 1 | A Load Test Is a Question, Not a Vibe | Load testing reframed as a falsifiable hypothesis test, with the load/stress/soak/spike taxonomy as four different questions you can ask. | Test-type decision card: 4 scenarios mapped to test type + the question each answers. |
| 2 | Percentiles, Tails, and SLIs Under Load | Averages hide the pain; learn to read p50/p95/p99/p99.9 and define the actual SLI/SLO a load test is gating. | SLI table for one endpoint: metric, percentile, target, error ceiling, justification. |
| 3 | Scripting the Critical Path (k6 / Gatling / Locust) | The three major tools have different scripting models and tradeoffs; write a first script against a real critical path with real checks. | Runnable load-test script in one tool, parameterized rate, pass/fail checks. |
| 4 | Traffic Shape: Why the Flat Hammer Lies | Request mix, arrival pattern, think time, and payload realism separate a trustworthy test from a fantasy number; coordinated omission is how closed-loop tools quietly lie. | Traffic-shape spec from real access-log data + open-loop config snippet. |
| 5 | Finding the Knee: Ramped Stress Testing | Step load up methodically until throughput flattens and latency bends — that bend is real capacity. | Filled stress-test plan + results: ramp steps, metrics per step, knee, bottleneck resource. |
| 6 | Soak and Spike: Time and Shock as Dimensions | Some failures only surface after hours; some only surface in the seconds of a sudden surge. | Soak drift table (hour 1 vs hour N) + spike recovery timeline. |
| 7 | Backpressure: Proving the System Bends Instead of Breaks | Past the knee, a well-built system sheds load and degrades gracefully — prove it under test, don't assume it. | Backpressure verification report with metric/log evidence and pass/fail verdict. |
| 8 | Running Load Tests Without Causing an Incident | A stress test is a self-inflicted incident by design; environment choice, staging parity, blast radius, and game-day discipline keep it on purpose. | Load-test safety checklist/runbook: kill switch, blast radius, on-call, rollback. |
| 9 | Continuous Performance Testing: Budgets as a CI Gate | A one-time test is a photo; wired into CI with a budget and trend tracking, it becomes a film that catches regressions. | CI pipeline stage spec (pseudo-YAML): scoped test, budget gate, trend history. |
| 10 | The Architect: Capacity Forecasting and the Org-Wide Performance Program | At the org level, load testing becomes a forecasting discipline and a standardized program — tooling, ownership, cadence, cost. | Org-level performance-testing program one-pager. |

## Rubric dimensions (12)
1. Taxonomy fluency
2. Measurement literacy
3. Tool competence
4. Traffic realism
5. Coordinated-omission awareness
6. Knee-finding
7. Time & shock dynamics
8. Backpressure verification
9. Environment safety
10. CI integration
11. Capacity forecasting
12. Org-level ownership

## Dictionary terms (36)
k6, Gatling, Locust, JMeter, Vegeta, load test, stress test, soak test, spike test, percentile (p50/p95/p99/p99.9), tail latency, throughput, the knee, saturation, headroom, open-loop vs. closed-loop load generation, coordinated omission, think time, traffic shape, request mix, ramp profile, virtual user (VU), arrival pattern / Poisson process, backpressure, load shedding, circuit breaker, graceful degradation, game day, blast radius, performance budget, capacity planning, SLI/SLO under load, error rate, distributed load generation, HdrHistogram, Little's Law.

## Existing-guide crosslinks (15)
profiling-benchmarking, backend-performance, sre-reliability-engineering, slos-and-alerting, distributed-systems, message-queues, database-internals, query-optimization, testing-strategy, testing-in-ci, cicd-pipelines, incident-response, kubernetes, concurrency, opentelemetry.

## Missing concept guides
None flagged.
