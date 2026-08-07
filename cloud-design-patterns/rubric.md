---
title: "Cloud Design Patterns & Well-Architected — Rate Yourself 1-10"
tags: [cloud, design-patterns, well-architected, architecture, resilience, rubric]
---

# Cloud Design Patterns & Well-Architected — Rate Yourself 1-10

Find the highest level where every descriptor is honestly true of you. That is your rung. The descriptors are behavioral — "you can choose and defend X in a design review," not "you have heard of X." Grade on what you could ship or argue today, not on what you read once.

> **Factual note:** This guide stays qualitative about anything vendors keep moving — the exact pillar count (AWS names six pillars including Sustainability; Azure names five and treats sustainability as cross-cutting), the precise wording of catalog patterns, and any service-specific limits. The named patterns come from the Azure Architecture Center catalog and their original authors (Fowler, Nygard, Garcia-Molina & Salem, Greg Young). Verify specifics against current AWS/Azure docs before you ship.

## Level 1 — The cloud is a different machine
- You can state in one sentence why a design that's fine on one server can fail in the cloud, citing at least one Fallacy of Distributed Computing (e.g. "the network is not reliable").
- You understand that in the cloud, hardware failure is a routine event to design around, not an exception to be surprised by.
- You can explain what a "design pattern" is — a named, reusable solution to a recurring problem with explicit tradeoffs — and why that's different from a library.

## Level 2 — The pillars as a lens
- You can name the Well-Architected pillars and say, in a phrase, what question each one asks of a design.
- You can give one concrete example of two pillars pulling against each other (e.g. reliability's redundancy vs cost optimization's spend).
- You understand that "well-architected" means a defended balance for a specific workload, not a perfect score on every pillar.

## Level 3 — The health signal
- You can explain why a health endpoint is the precondition for load balancing, auto-healing, and safe rolling deploys.
- You can distinguish liveness (am I running) from readiness (can I take traffic yet) and say why both matter.
- You can explain the danger of a health check that's too deep — one flaky dependency marking the whole fleet unhealthy — and choose check depth on purpose.

## Level 4 — The resilience quartet
- You can name timeout, retry-with-backoff-and-jitter, circuit breaker, and bulkhead, and say which anti-pattern each one kills.
- You can describe how the four compose in a single outbound call path, in the right order, without pseudo-code.
- You know these are the Azure catalog's resilience patterns (circuit breaker via Nygard) and can point to the resilience-failure-handling guide for the deep mechanics rather than reinventing them.

## Level 5 — Cache-aside
- You can describe the cache-aside read path (check cache, on miss load from source and populate) and contrast it with read-through and write-through.
- You can state exactly what caching buys and what it costs — latency and origin load down, staleness risk up — in one breath.
- You can name a situation where adding a cache is overkill or harmful (low read volume, volatile data, data you can't serve stale) and decline it.

## Level 6 — Leveling the load
- You can explain queue-based load leveling — a queue between producer and consumer turns a traffic spike into a drainable line instead of an outage.
- You can add competing consumers to scale throughput and redundancy, and explain what work that requires of the message (idempotency, ordering assumptions).
- You can say where throttling belongs relative to the queue — the bouncer for when even the buffer can't absorb the load — and name the anti-pattern of synchronous coupling under spiky load.

## Level 7 — Companion processes
- You can explain the sidecar pattern — a co-located companion process that owns a cross-cutting concern — and give two concerns worth offloading (telemetry, TLS, config, resilience).
- You can distinguish an ambassador (the sidecar that proxies and hardens outbound network calls) from a general sidecar, and connect both to the service-mesh idea.
- You can name when a sidecar or mesh is overkill — a single small service — and refuse to add operational surface you don't need.

## Level 8 — Evolving a live system
- You can explain the strangler fig pattern — a facade routing slices from a legacy system to a new one incrementally — and why it beats a big-bang rewrite for a large system.
- You can describe an anti-corruption layer and why it keeps the legacy model from leaking into the new design.
- You can name when strangling is the wrong call — a small system that's cheaper to rewrite outright — and choose accordingly.

## Level 9 — Distributed data
- You can explain CQRS (split read and write models) and articulate the specific conditions that justify it — genuinely divergent read/write shape, scale, or consistency — and when it's premature.
- You can explain a saga as a chain of local commits with compensating actions, and why you reach for it instead of a distributed transaction across services.
- You can contrast choreography and orchestration for a saga, and name the eventual-consistency window you're accepting on purpose.

## Level 10 — The architect
- You can look at a problem and choose the right pattern — or correctly say "no pattern, you don't have that problem yet" — and explain the anti-pattern a misapplied catalog entry would become.
- You can turn the six pillars into a written, defended posture for a specific workload and run (or act on) a Well-Architected Review.
- You can defend a pattern-and-pillar tradeoff to SRE, security, and finance in the same meeting, and set reference architectures / paved roads so the org's choices are consistent rather than per-engineer folklore.
