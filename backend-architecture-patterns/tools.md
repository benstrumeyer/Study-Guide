# Backend Architecture Patterns: Tools

> The staff engineer's instrument panel for backend architecture — the concrete instruments you use to *see* structure, *enforce* boundaries, *observe* distributed behavior, and *record* the decisions that got you here.

Architecture is not a thing you can point at. It is the shape of dependencies, the placement of boundaries, and the flow of messages — all of which are invisible until you instrument them. The mistake juniors make is treating architecture as a diagram drawn once and forgotten. Staff engineers treat it as a *measured, enforced, and observable* property of a running system. The tools below are how you make the invisible visible. None of them are optional at scale; the only question is whether you install them before the pain or after.

A note before the panel: this domain spans the whole ladder in [concepts.md](./concepts.md), from the [big ball of mud](./lessons/L01-why-architecture-exists.md) to [event sourcing](./lessons/L09-cqrs-and-event-sourcing.md). Some instruments (dependency analyzers, ADRs) apply everywhere. Others (distributed tracing, broker consumer-lag dashboards) only earn their keep once you have [crossed the network](./lessons/L06-soa-and-microservices.md). Reach for what the current rung actually needs — instrumenting a well-structured monolith as if it were a service mesh is its own anti-pattern.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Dependency-graph analyzer** | "Which module depends on which, and does anything point the wrong way?" | Layered, hexagonal, and modular-monolith work — anywhere the [dependency rule](./lessons/L04-hexagonal-clean-onion.md) matters |
| **Architecture fitness functions** (automated boundary tests, e.g. ArchUnit-style) | "Is the boundary I designed still holding today, in the build?" | The moment a boundary matters enough to defend — modular monolith onward |
| **Architecture Decision Records (ADRs)** | "Why did we choose this, under what constraints, and are they still true?" | Every non-trivial, hard-to-reverse decision |
| **C4 / structural diagrams** | "What is the system shape at context, container, component level?" | Onboarding, design review, any conversation that keeps talking past itself |
| **Distributed tracing** (OpenTelemetry, Jaeger, Zipkin) | "Where did this one request actually go, and where did it spend its time?" | Any time a request crosses a process boundary |
| **Message-broker observability** (consumer lag, DLQ depth, throughput) | "Are my [events](./lessons/L07-event-driven-and-pipelines.md) flowing, backing up, or dying?" | Event-driven and pipeline architectures |
| **Load / capacity testing** | "Does this boundary hold under the traffic that justified drawing it?" | Before extracting a service; before trusting a scaling story |
| **Correlation IDs + structured logging** | "Which log lines belong to the same causal chain across services?" | The instant you have more than one deployable |
| **Contract tests** (consumer-driven, Pact-style) | "Will this API change break a consumer I can't see?" | Any service with independent consumers and independent deploys |

---

## Core tools, deeply

### Dependency-graph analyzer

**What it is.** A tool that parses your codebase and produces the directed graph of who-imports-whom — at the package, module, or component level. Examples span the ecosystem: dependency-cruiser and madge in JavaScript, import-linter in Python, ArchUnit and jdepend in the JVM world, NetArchTest in .NET, go-cleanarch and the standard `go list` graph in Go. Many IDEs render a dependency matrix natively.

**How a staff engineer actually uses it.** The tutorial usage is "look at a pretty graph." The staff usage is *trend and enforcement*. You do not care what the graph looks like today; you care about its *derivative* — is coupling increasing release over release? You capture the number of cross-boundary edges as a metric and watch it climb. A single upward-pointing dependency in a [layered design](./lessons/L02-layered-n-tier.md), or a single reach into another module's internals in a [modular monolith](./lessons/L05-modular-monolith.md), is not a code-review nit — it is the first crack of a boundary that will be load-bearing in six months. You use the analyzer to find the *cycles* especially: a dependency cycle between two modules means they are secretly one module, and no amount of folder structure will save you when you try to extract one.

**One power move.** Feed the analyzer's output into a graph-cycle detector and fail CI on any *new* cycle. Not all cycles — that would drown you in legacy debt — but any cycle that did not exist on the base branch. This turns "we should really clean up our dependencies someday" into "you cannot merge the thing that would have made it worse."

**Blind spot.** It sees *static* imports only. It is blind to coupling that travels through runtime wiring — a shared database table two modules both read, an event that one service emits and another silently depends on, a config flag that couples deploy order. The most dangerous coupling in a distributed system is exactly the kind a static analyzer cannot see. It also cannot tell you whether a dependency is *appropriate* — it reports structure, not intent. A dependency pointing the "right" way can still be a design mistake.

### Architecture fitness functions

**What it is.** An automated test that asserts an architectural property and fails the build when the property is violated. The canonical form is ArchUnit (JVM) and its ports (ArchUnitNET, PHPArkitect, Python's import-linter contracts, ESLint boundary plugins): tests that say "nothing in the domain package may import anything in the infrastructure package," or "controllers may not call repositories directly." Fitness functions generalize beyond dependencies — a latency-budget assertion in a load test is a fitness function; a check that no service shares another's database is a fitness function.

**How a staff engineer actually uses it.** The insight from [Rung 10](./lessons/L10-composing-and-migrating-styles.md) is that *an unenforced boundary is just a folder*. A fitness function is how a boundary stops being aspirational. The staff move is to write the fitness function *at the same moment you draw the boundary*, not after it has already eroded. When you carve a module, the very first commit includes the test that forbids other modules from reaching into its internals. You are encoding the architecture decision as an executable, so that the next engineer — who has never read your design doc — is stopped by a red build instead of a stern comment.

**One power move.** Write a fitness function that permits the current known violations via an explicit, dated allow-list, then forbid all new ones. This is the "ratchet": you inherit a mud codebase, you cannot fix it all today, but you can guarantee it never gets *worse*, and every allow-listed exception is now a visible, countable piece of debt with a name attached.

**Blind spot.** A fitness function only checks the properties you thought to assert. It gives false confidence: a green suite means "the rules I wrote are satisfied," not "the architecture is sound." It cannot catch the boundary you should have drawn but didn't, and it cannot judge whether a rule still makes sense. Fitness functions also tend to check *structure* over *behavior* — they will happily pass a system where every dependency points inward but the domain model is anemic and all the real logic leaked into services.

### Architecture Decision Records (ADRs)

**What it is.** A short, immutable, numbered document capturing one decision: the context and constraints in force, the options considered, the choice made, and the consequences accepted. ADRs live in the repo next to the code, in version control, so they evolve with the system rather than rotting in a wiki.

**How a staff engineer actually uses it.** The junior reads an ADR as documentation. The staff engineer uses it as a *reversibility ledger*. The most valuable line in any ADR is the one recording the *constraint that forced the decision* — "we chose synchronous calls because we had no broker and a two-week deadline." Two years later, when someone asks "why is this synchronous, it should obviously be an event," the ADR answers instantly: the constraint was time and infrastructure, both of which may now have changed. ADRs turn architecture from folklore into an auditable trail. You write them not to justify yourself but to *free your successor* — including your future self — to revisit a choice knowing exactly which assumptions it rested on. See the sibling [design-docs-adrs](../design-docs-adrs/_index.md) guide for the craft of writing them well.

**One power move.** When you *reject* a tempting pattern — you decided *not* to go microservices, *not* to add CQRS — write the ADR anyway. The "we deliberately stayed a modular monolith because our real constraint was team size, not scale" record is worth ten times its weight, because it preempts the resume-driven re-litigation of a settled question every time a new engineer arrives excited about services.

**Blind spot.** An ADR records what you believed *at decision time*. It cannot tell you the belief has expired. Nothing in the tool alerts you when a constraint dissolves; a superseding ADR only gets written if a human notices. ADRs also capture intent, not reality — a decision recorded and then quietly not implemented looks identical on paper to one that was honored.

### Distributed tracing

**What it is.** Instrumentation (OpenTelemetry is the vendor-neutral standard, with backends like Jaeger, Zipkin, Tempo, or a commercial APM) that stitches together the spans of a single logical request as it hops across processes, threads, and async boundaries, giving you one waterfall view of where the request went and how long each leg took.

**How a staff engineer actually uses it.** In a monolith you have a stack trace; the instant you [cross the network](./lessons/L06-soa-and-microservices.md), the stack trace ends at the process boundary and the causal chain vanishes into other people's logs. Tracing is how you get the stack trace *back* for a distributed system. The staff usage is not "find the slow endpoint" — it is *understanding the true call graph*, which almost never matches the architecture diagram. You will discover the fan-out you didn't know about: one user request quietly triggering forty downstream calls because someone put a service call inside a loop three services deep. Tracing is the only tool that reveals *emergent* topology — the shape the system actually has at runtime, as opposed to the shape you designed.

**One power move.** Propagate a single correlation/trace ID from the very edge (the load balancer or API gateway) through every synchronous call *and into every event you publish*, carrying it in message headers so an async consumer three hops later still logs the originating request's ID. This bridges the gap tracing normally can't cross — the temporal decoupling of [event-driven flows](./lessons/L07-event-driven-and-pipelines.md) — and lets you reconstruct a causal chain that spans both synchronous and asynchronous boundaries.

**Blind spot.** Tracing shows you *what happened*, not *what should have happened*. A perfectly traced request can still be architecturally wrong. It is also sampled — to control cost you usually trace a fraction of requests, so the one pathological request that caused the incident may not have been captured. And tracing across async/event boundaries only works if every producer and consumer cooperates in propagating context; one uninstrumented hop and the trace goes dark.

### Message-broker observability

**What it is.** The dashboards and metrics around your broker (Kafka, RabbitMQ, SNS/SQS, Pub/Sub): consumer lag (how far behind real-time each consumer group is), dead-letter-queue depth, publish and consume throughput, partition distribution, and redelivery counts.

**How a staff engineer actually uses it.** In an event-driven system, *consumer lag is your primary vital sign* — it is the async equivalent of a synchronous system's latency. A growing lag means a downstream consumer is falling behind, which means the [eventual consistency](./lessons/L07-event-driven-and-pipelines.md) window is *widening* in real time and users are increasingly seeing stale data. The staff engineer watches lag the way an SRE watches error rate. Dead-letter-queue depth is the second vital: a DLQ filling up means messages are failing repeatedly, which in an [at-least-once](./lessons/L07-event-driven-and-pipelines.md) system usually points at a non-idempotent consumer or a poison message that will re-fail forever.

**One power move.** Alert on the *rate of change* of consumer lag, not just its absolute value. A steady lag of ten thousand messages might be fine for a batch consumer; a lag climbing by a thousand per second on a consumer that was at zero a minute ago is an incident in progress, and the derivative catches it a full outage earlier than a static threshold would.

**Blind spot.** Broker metrics tell you messages are *moving*, not that they are *correct*. A consumer can happily process every event, keep lag at zero, and be silently applying them wrong — dropping fields, double-counting, violating an invariant. The broker cannot see semantics. It also cannot see the [dual-write](./lessons/L07-event-driven-and-pipelines.md) gap: an event that was never published because the producer's transaction committed and then the publish failed leaves *no trace at all* in broker metrics, because from the broker's perspective it simply never existed.

---

## Choosing under pressure

You rarely have time to reach for everything. Here is what to grab first in the situations that actually recur.

- **"The codebase is turning to mud — everything breaks everything."** Reach for the **dependency-graph analyzer** first, and specifically its cycle detector. Mud is coupling made concrete, and the analyzer draws you the exact map of which boundaries are already gone. Then install a **fitness-function ratchet** so it stops getting worse while you decide what to fix. Diagrams and ADRs come after you can see the shape.

- **"A request is slow / failing somewhere across our services and nobody knows where."** Reach for **distributed tracing** first — it is the only tool that reconstructs the cross-process causal chain. If tracing is sampled and missed the request, fall back to **correlation IDs in structured logs** to stitch the chain by hand. Do not start reading individual service logs in isolation; that is the trap that burns the first hour of every distributed incident.

- **"We're about to extract a service (or split a module)."** Reach for the **dependency-graph analyzer** to confirm the boundary is actually clean (no cycles across it), **contract tests** to pin the API so consumers don't break, and a **load test** to verify the boundary holds under real traffic before you commit to the network hop. Write the **ADR** capturing *why* you're extracting — the specific constraint from [Rung 6](./lessons/L06-soa-and-microservices.md) that justified buying the operational tax.

- **"Users are seeing stale or inconsistent data in an event-driven system."** Reach for **broker observability** first — check consumer lag (widening consistency window) and DLQ depth (failing consumers). If lag is zero and messages are flowing, the bug is *semantic* (a consumer applying events wrong, or a missing event from a [dual-write](./lessons/L07-event-driven-and-pipelines.md) gap), and you escalate to tracing plus the [debugging playbook](./debug.md).

---

## Setup that pays rent

The defining staff move in this domain is this: **the incident is not the time to add the instrument.** You cannot install distributed tracing while a distributed request is failing; you cannot reconstruct a causal chain from logs that never carried a correlation ID. Everything below must exist *before* you need it, because each one is useless retroactively.

**Correlation IDs from day one of the second deployable.** The moment you have more than one process, generate a request ID at the edge and thread it through every call and every message header. Retrofitting this during an incident is impossible — the requests you need to trace have already happened without IDs. This is the single cheapest, highest-leverage thing you can instrument, and it costs almost nothing to add early.

**Tracing wired in before you distribute.** Adopt OpenTelemetry instrumentation as part of the *same change* that introduces the first network hop, not as a follow-up ticket. The follow-up ticket never ships until the first outage, and the first outage is exactly when you needed the trace.

**Fitness functions written with the boundary, not after it.** Every time you draw a boundary that matters — a layer rule, a module wall, a "no shared database" invariant — commit the test that enforces it in the same PR. A boundary defended only by good intentions and code review has a half-life measured in weeks.

**ADRs as a standing habit, not a heroic effort.** Keep the template trivial and the barrier low, so writing one is a five-minute reflex on every hard-to-reverse decision. The value compounds silently: you won't feel the payoff until the day someone asks "why is this like this," and the answer is one file away instead of lost with the engineer who left.

**Broker dashboards and lag alerts provisioned with the first consumer.** Consumer lag and DLQ alerts should exist before the first event flows in production. A DLQ with no alert is a silent graveyard where failed messages — and the correctness bugs they represent — accumulate invisibly until a customer notices.

**Structured logging over string logging, everywhere.** Logs you can query by field (service, request ID, event type) are an instrument; logs you can only `grep` are archaeology. Structured logging is nearly free to adopt early and brutally expensive to retrofit across a fleet of services mid-incident.

---

## See also
- [concepts.md](./concepts.md) — the ten-rung ladder these tools serve
- [debug.md](./debug.md) — the staff-level debugging playbook that puts these instruments to work
- [design-docs-adrs](../design-docs-adrs/_index.md) — the craft of the decision records referenced above
- [distributed-systems](../distributed-systems/_index.md) — the failure theory behind the distributed instruments
- [observability](../opentelemetry/_index.md) — tracing, metrics, and structured logging in depth
