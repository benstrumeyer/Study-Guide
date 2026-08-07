---
title: "Resilience & Failure Handling — Building Systems That Survive"
type: index
tags: [resilience, failure-handling, distributed-systems, reliability, architecture]
---

# Resilience & Failure Handling — Building Systems That Survive

Every network call is a contract with chaos, not a guarantee — dependencies time out, connections drop, and naive retries pile up into self-inflicted storms unless the system is built to expect it. This guide walks the full failure-handling toolkit end to end: timeouts and deadline propagation, idempotency, retries with backoff and jitter, circuit breakers, bulkheads, backpressure and load shedding, and the deliberate fail-safe-vs-fail-open call — finishing with resilience as an organizational standard rather than one engineer's personal habit.

## Map

- [Rubric](./rubric.md) — rate yourself 1-10 across the dimensions that separate a novice from an architect
- [Concepts](./concepts.md) — the route up, rung by rung
- [Dictionary](./dictionary.md) — every term used in this guide, defined

## Lessons

1. [Everything Fails: The Assume-Failure Mindset](./lessons/L01-assume-failure-mindset.md)
2. [Timeouts and Deadline Propagation](./lessons/L02-timeouts-deadline-propagation.md)
3. [Idempotency: Making Repetition Safe](./lessons/L03-idempotency-repetition-safe.md)
4. [Retries With Exponential Backoff and Jitter](./lessons/L04-retries-backoff-jitter.md)
5. [Circuit Breakers: Fail Fast, Let It Heal](./lessons/L05-circuit-breakers-fail-fast.md)
6. [Bulkheads: Containing the Blast Radius](./lessons/L06-bulkheads-blast-radius.md)
7. [Backpressure and Load Shedding: Protecting Yourself](./lessons/L07-backpressure-load-shedding.md)
8. [Fail Safe vs Fail Open, and Designing the Degraded Path](./lessons/L08-fail-safe-vs-fail-open.md)
9. [Proving Resilience: Chaos, Game Days, and Watching the Mechanisms](./lessons/L09-proving-resilience-chaos-game-days.md)
10. [The Architect: Resilience as an Organizational Standard](./lessons/L10-architect-resilience-standard.md)
