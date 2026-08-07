# Cloud Design Patterns & Well-Architected

> Designing for the cloud's realities.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Why the Cloud Is a Different Machine](./lessons/L01-why-the-cloud-is-different.md) | The Fallacies of Distributed Computing, routine hardware failure, metered cost, and horizontal scale — and what a design pattern actually is. |
| 2 | [The Well-Architected Pillars as a Lens](./lessons/L02-well-architected-pillars.md) | Six pillars (operational excellence, security, reliability, performance efficiency, cost optimization, sustainability) as six questions that pull against each other. |
| 3 | [Health Endpoint Monitoring: The Cloud's Dial Tone](./lessons/L03-health-endpoint-monitoring.md) | Liveness vs readiness, shallow vs deep checks, and why load balancing, auto-healing, and safe deploys all ride on this one signal. |
| 4 | [The Resilience Quartet: Timeout, Retry, Circuit Breaker, Bulkhead](./lessons/L04-resilience-quartet.md) | Four catalog patterns composed into one reflex — bound the wait, retry the blip, trip on the sick, wall off the blast. |
| 5 | [Cache-Aside: The Fast Copy](./lessons/L05-cache-aside.md) | Check cache, load-and-populate on miss — what it buys, what it costs, and when caching is overkill or harmful. |
| 6 | [Leveling the Load: Queue, Competing Consumers, Throttling](./lessons/L06-queue-based-load-leveling.md) | A queue turns a spike into a line, many consumers drain it in parallel, and throttling is the bouncer when the buffer overflows. |
| 7 | [Sidecar and Ambassador: Companion Processes](./lessons/L07-sidecar-and-ambassador.md) | Offload cross-cutting concerns to a companion process beside the app; the ambassador is the sidecar that owns the outbound network. |
| 8 | [Strangler Fig: Evolving a Live System](./lessons/L08-strangler-fig.md) | Route slices from legacy to new behind a facade until the old system withers — a rewrite you can pause and roll back, plus the anti-corruption layer. |
| 9 | [Distributed Data: CQRS and Saga](./lessons/L09-cqrs-and-saga.md) | Split reads from writes only when they truly diverge, and run cross-service transactions as local commits with compensations instead of one impossible lock. |
| 10 | [The Architect: Pattern Selection and Pillar Tradeoffs](./lessons/L10-pattern-selection-and-tradeoffs.md) | Match pattern to problem, know when the answer is 'no pattern yet,' and defend the pillar tradeoff to SRE, security, and finance at once. |
