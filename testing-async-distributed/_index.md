---
title: "Testing Async & Distributed Systems"
type: index
tags: [testing, distributed-systems, concurrency, nondeterminism]
---

# Testing Async & Distributed Systems

A passing test for async or distributed code is one sample from a combinatorial interleaving/ordering space, not a proof of correctness — this guide teaches the discipline for closing that gap: virtual clocks that fast-forward through timeouts and backoff, fault-injecting brokers and proxies that reorder, duplicate, and drop on command, convergence and linearizability checks that replace "sleep and hope," and the deterministic-simulation-testing technique that makes distributed faults bit-for-bit reproducible. It finishes with the org-wide convention-setting that makes injectable time, network, and randomness the default instead of a retrofit.

## Map

- [Rubric](./rubric.md) — rate yourself 1-10 across the dimensions that separate a novice from an architect
- [Concepts](./concepts.md) — the route up, rung by rung
- [Dictionary](./dictionary.md) — every term used in this guide, defined

## Lessons

1. [The Sampling Problem: A Green Test Is One Sample, Not a Proof](./lessons/L01-sampling-not-proof.md)
2. [Controlling Time: Virtual Clocks and Time-Travel Testing](./lessons/L02-virtual-clocks.md)
3. [Provoking Races on Purpose: Stress Testing and Interleaving Injection](./lessons/L03-provoking-races.md)
4. [Message Ordering and Delivery Semantics Under Test](./lessons/L04-message-ordering-delivery.md)
5. [Testing Eventual Consistency: Convergence, Conflicts, and Session Guarantees](./lessons/L05-eventual-consistency.md)
6. [Simulating the Network: Partitions, Latency, and Partial Failure in CI](./lessons/L06-network-fault-injection.md)
7. [Testing Realtime and Streaming Systems: Reconnection, Backpressure, Fan-out](./lessons/L07-realtime-streaming-testing.md)
8. [Deterministic Simulation Testing: Replacing the World With a Seed](./lessons/L08-deterministic-simulation-testing.md)
9. [Verifying the Guarantee: Linearizability Checkers and History-Based Testing](./lessons/L09-linearizability-verification.md)
10. [The Architect: Testability by Construction Across the Org](./lessons/L10-testability-by-construction.md)
