# Cloud Design Patterns & Well-Architected — The Route Up

Ten rungs from "why is the cloud different from a server under my desk" to "I own how this org chooses patterns and defends its pillar tradeoffs." Each rung assumes only the ones below it. **Covers** names the concept cluster; the **Handle** is the one-line mental model to carry up the ladder.

Canon this guide leans on, attributed: the **Azure Architecture Center — Cloud Design Patterns** catalog (the named patterns — retry, circuit breaker, bulkhead, cache-aside, queue-based load leveling, competing consumers, throttling, sidecar, ambassador, strangler fig, saga, CQRS, health endpoint monitoring), the **AWS Well-Architected Framework** (six pillars) and the **Azure Well-Architected Framework** (five pillars), plus the pattern originators named per rung (Fowler, Nygard, Garcia-Molina & Salem, Greg Young, the Fallacies of Distributed Computing). Verify pillar counts, pattern names, and any service specifics against current vendor docs before you ship — catalogs drift.

Cross-links: [resilience-failure-handling](../resilience-failure-handling/concepts.md) (the deep dive on Rung 4), [caching](../caching/concepts.md) (the deep dive on Rung 5), [event-driven-architecture](../event-driven-architecture/concepts.md) (the deep dive on Rung 6 and part of Rung 9).

---

### Rung 1 — The Why
**Covers:** why the cloud breaks the single-machine mental model — the Fallacies of Distributed Computing (the network is not reliable, latency is not zero, bandwidth is not infinite, topology changes); commodity hardware fails as a matter of routine; resources are metered so every design is also a bill; scale is horizontal, not a bigger box. What a *design pattern* even is: a named, reusable solution to a recurring problem-in-a-context, carrying explicit tradeoffs — not a library or a rule.
**Handle:** In the cloud, failure is routine and everything is a bill — patterns are the catalog of named answers to those two realities.
[Lesson → ./lessons/L01-why-the-cloud-is-different.md](./lessons/L01-why-the-cloud-is-different.md)

### Rung 2 — The Frame
**Covers:** the Well-Architected pillars as a lens you run over any design — operational excellence, security, reliability, performance efficiency, cost optimization, and sustainability (AWS's six; Azure names five and treats sustainability as cross-cutting guidance). What question each pillar asks. The core truth: the pillars pull against each other, so "well-architected" is never maxing all six — it's a *defended balance* for this workload. The Well-Architected Review as a structured way to surface the tradeoff.
**Handle:** Six pillars are six questions to ask of any design — and they fight each other, so the job is a defended balance, not a perfect score.
[Lesson → ./lessons/L02-well-architected-pillars.md](./lessons/L02-well-architected-pillars.md)

### Rung 3 — The Dial Tone
**Covers:** health endpoint monitoring — the simplest catalog pattern and the one everything else assumes. Exposing an endpoint a load balancer, orchestrator, or monitor can poll to ask "are you alive and ready?" Liveness vs readiness (am I running vs can I take traffic yet). Shallow checks (process up) vs deep checks (dependencies reachable) and why a too-deep check makes one sick dependency fail the whole fleet. How auto-healing, rolling deploys, and load balancing all ride on this signal.
**Handle:** A service that can't say "I'm healthy" can't be load-balanced, auto-healed, or safely deployed — the health check is the cloud's dial tone.
[Lesson → ./lessons/L03-health-endpoint-monitoring.md](./lessons/L03-health-endpoint-monitoring.md)

### Rung 4 — The Quartet
**Covers:** the four resilience patterns as a *composed set*, not four separate tricks — timeout (bound every wait), retry with backoff + jitter (ride out the transient blip), circuit breaker (stop hammering a dependency that's clearly sick — Nygard, *Release It!*), and bulkhead (isolate resource pools so one failure can't sink the ship). How they stack in one call path, and the anti-patterns each kills: the unbounded wait, the retry storm, the cascading failure. This rung is pattern *recognition and composition* — the [resilience-failure-handling](../resilience-failure-handling/concepts.md) guide teaches each in depth.
**Handle:** Four patterns compose into one reflex — bound the wait, retry the blip, trip on the sick, wall off the blast.
[Lesson → ./lessons/L04-resilience-quartet.md](./lessons/L04-resilience-quartet.md)

### Rung 5 — The Fast Copy
**Covers:** cache-aside — the app checks the cache, and on a miss loads from the store of record and populates the cache itself. When it's the right read-side pattern versus read-through/write-through, and the tradeoff it buys (latency and origin cost down, staleness risk up). When caching is *overkill or harmful*: low read volume, highly volatile data, or data you can't afford to serve stale. Ties to performance efficiency and cost optimization; the [caching](../caching/concepts.md) guide teaches invalidation, stampedes, and coherence.
**Handle:** Check the fast copy first and fill it on a miss — cache-aside trades staleness for latency and cost, so earn it where reads dominate.
[Lesson → ./lessons/L05-cache-aside.md](./lessons/L05-cache-aside.md)

### Rung 6 — The Line
**Covers:** the async load-management trio — queue-based load leveling (put a queue between producer and consumer so a spike becomes a line instead of an outage), competing consumers (many workers pull from one queue to scale throughput and add redundancy), and throttling (reject or slow work when even the queue can't save you). The anti-pattern: synchronous coupling under spiky load, where the caller's burst becomes your database's crisis. Ties to reliability, performance efficiency, and cost; the [event-driven-architecture](../event-driven-architecture/concepts.md) guide teaches the messaging substrate.
**Handle:** A queue turns a spike into a line, many consumers drain the line in parallel, and throttling is the bouncer when the line itself overflows.
[Lesson → ./lessons/L06-queue-based-load-leveling.md](./lessons/L06-queue-based-load-leveling.md)

### Rung 7 — The Companion
**Covers:** the composition patterns that move cross-cutting concerns *out* of the app — sidecar (a companion process deployed beside your app that owns a concern: telemetry, config, TLS, resilience) and ambassador (the specialized sidecar that proxies and manages your *outbound* network calls, applying retry/circuit-breaking on the wire). The service mesh as the industrial form of this idea. When it's overkill: a single small service does not need a mesh, and a sidecar you don't operate is just more to break. Ties to operational excellence and security.
**Handle:** Bolt cross-cutting concerns onto a companion process beside your app instead of into it — and the ambassador is the sidecar that owns the outbound network.
[Lesson → ./lessons/L07-sidecar-and-ambassador.md](./lessons/L07-sidecar-and-ambassador.md)

### Rung 8 — The Slow Replace
**Covers:** evolving and migrating live systems without a big-bang rewrite — the strangler fig pattern (Fowler): stand a facade in front of the legacy system and incrementally route slices of functionality to the new implementation until the old one is dead, with the option to roll back a slice at a time. The anti-corruption layer that keeps the legacy model from leaking into the new one. When it's overkill: a small system is often cheaper to rewrite than to strangle. Ties to operational excellence.
**Handle:** Grow the new system around the old behind a facade, route one slice at a time, and let the legacy wither — a rewrite you can pause and roll back.
[Lesson → ./lessons/L08-strangler-fig.md](./lessons/L08-strangler-fig.md)

### Rung 9 — Distributed Data
**Covers:** the two heavyweight data patterns and why they're a matched pair at scale — CQRS (Greg Young; split the read model from the write model when they genuinely want different shapes, scaling, or consistency) and saga (Garcia-Molina & Salem, 1987; run a business transaction that spans services as a chain of local commits, each with a compensating action to undo, because you *cannot* hold one ACID lock across ten services). Choreography vs orchestration for sagas; the eventual-consistency window you're choosing on purpose. The anti-pattern: forcing a distributed transaction / 2PC across service boundaries, or reaching for CQRS when reads and writes are symmetric. Ties to reliability and performance efficiency; overlaps [event-driven-architecture](../event-driven-architecture/concepts.md).
**Handle:** You can't hold one lock across ten services — split reads from writes only when they truly diverge (CQRS), and run cross-service writes as local commits with compensations (saga).
[Lesson → ./lessons/L09-cqrs-and-saga.md](./lessons/L09-cqrs-and-saga.md)

### Rung 10 — The Architect
**Covers:** pattern *selection* as the actual senior skill — matching a pattern to its problem-in-context, recognizing when the honest answer is "no pattern, you don't have that problem yet" (YAGNI, overkill, cargo-culting the catalog), and reading the anti-pattern that a misapplied pattern becomes. Balancing the six pillars into a written, defended posture for a specific workload; running a Well-Architected Review and turning its findings into decisions; establishing reference architectures and paved roads so the org's pattern choices are consistent, not per-engineer folklore. Defending a tradeoff to SRE, security, and finance in the same room.
**Handle:** The senior move isn't knowing patterns — it's knowing which one the problem needs, when the answer is "none yet," and how to defend the pillar tradeoff to the whole room.
[Lesson → ./lessons/L10-pattern-selection-and-tradeoffs.md](./lessons/L10-pattern-selection-and-tradeoffs.md)
