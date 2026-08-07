---
title: "Load & Performance Testing"
type: index
tags: [load-performance-testing, load-testing, stress-testing, k6, gatling, locust, capacity-planning, testing, study-guide]
---

# Load & Performance Testing

A 10-rung ladder on proving a system's real capacity under realistic traffic — the load/stress/soak/spike taxonomy, reading percentiles and tail latency instead of trusting the mean, scripting k6/Gatling/Locust against real traffic shape, and the coordinated-omission trap that makes closed-loop tools lie. It climbs from "a load test is a falsifiable question" through finding the knee, proving backpressure and graceful degradation, running tests without causing a self-inflicted incident, and wiring performance budgets into CI, up to org-wide capacity forecasting and a standardized performance-testing program.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: A Load Test Is a Question, Not a Vibe](./lessons/L01-load-test-is-a-question.md)
- [L02: Percentiles, Tails, and SLIs Under Load](./lessons/L02-percentiles-tails-and-slis.md)
- [L03: Scripting the Critical Path (k6 / Gatling / Locust)](./lessons/L03-scripting-k6-gatling-locust.md)
- [L04: Traffic Shape: Why the Flat Hammer Lies](./lessons/L04-traffic-shape-flat-hammer-lies.md)
- [L05: Finding the Knee: Ramped Stress Testing](./lessons/L05-finding-the-knee.md)
- [L06: Soak and Spike: Time and Shock as Dimensions](./lessons/L06-soak-and-spike.md)
- [L07: Backpressure: Proving the System Bends Instead of Breaks](./lessons/L07-backpressure-bends-not-breaks.md)
- [L08: Running Load Tests Without Causing an Incident](./lessons/L08-running-tests-without-an-incident.md)
- [L09: Continuous Performance Testing: Budgets as a CI Gate](./lessons/L09-continuous-performance-testing.md)
- [L10: The Architect: Capacity Forecasting and the Org-Wide Performance Program](./lessons/L10-capacity-forecasting-and-org-program.md)
