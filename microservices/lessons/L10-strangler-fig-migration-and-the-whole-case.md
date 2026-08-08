# Lesson 10 — Strangler-Fig Migration and the Whole Case

> **The canopy never goes dark**: Extract capabilities from a monolith one branch at a time — data ownership first, parallel run to verify, rollback at every step — or defend with evidence why the remaining core stays put.

**Tier:** Master  ·  **Lesson handle:** A migration dossier: a strangler-fig plan extracting at least two capabilities (façade, parallel-run, data-ownership-first, expand-contract, rollback), an argument against a big-bang rewrite, a synthesis showing the decisions cohere, and a defense of one capability kept in the monolith with its change-trigger.

---

## Intuition

There is a species of fig that begins its life as a seed dropped high in the canopy of a tall forest tree — deposited there by a bird, not planted from the ground. The fig germinates in the crook of a branch. It sends roots down the outside of the host trunk, slowly and from many directions at once, each root thin and harmless-looking on its own. Over years the roots thicken and fuse. The fig grows its own canopy, leafing out above and around the host's. The host tree continues to stand and photosynthesize through all of this — it never stops working. Eventually the fig's structure has taken over every function the host tree once performed: sunlight interception, water transport, structural support. At that point the host, no longer exposed to light and no longer needed, dies and rots away. The fig is left standing, hollow at its core where the host used to be, but fully functional, strong, and entirely its own thing. The canopy never went dark.

That is the strangler-fig pattern applied to software. Your monolith is the host tree. You do not cut it down. You do not stop it from serving traffic while you build the replacement. You grow the new system around it, one capability at a time, rerouting each slice of responsibility through the fig's own branches as soon as that slice is verified. The monolith continues to handle everything you have not yet extracted. Eventually it handles nothing, and you remove it. Or — and this is the mature insight — you recognize that some core will never be worth extracting, and you leave it alive deliberately, as a modular monolith inside a distributed system.

The alternative is a big-bang rewrite: chop the host tree down, plant a sapling, and wait two years for it to grow to the same height. In the meantime, nothing sits in the forest.

---

## What's actually happening

### The big-bang rewrite failure mode, argued from first principles

A big-bang rewrite defers all risk to the end. While the rewrite is in progress, the old system continues to accumulate business logic. Bugs get fixed in production. Edge cases get discovered. New requirements arrive. Every one of those changes is a moving-target problem: either someone also applies the change to the rewrite branch (doubling work, introducing drift), or they do not (and the rewrite ships already out of date). The longer the rewrite takes, the wider the gap grows.

The team running the rewrite has no feedback loop. They build against a requirements document and their memory of how the old system behaved, but memory is lossy and requirements documents lie by omission. The old system's behavior is the specification, and they are not running against it continuously. When they finally deploy, the mismatch between what they built and what the business actually needed only becomes visible at that moment — not incrementally, not correctable along the way.

There is also a psychological trap. The decision to do a big-bang rewrite is usually made by people who are frustrated with the old system. That frustration generates energy and optimism at the start, which is why the project gets greenlit. But twelve months in, the new system has all the same accidental complexity as the old one, because the team still does not fully understand the domain, and the frustration energy has been consumed. The project stalls. When it is eventually cancelled — and these projects are cancelled more often than they ship — the team has spent a year or more building nothing the business could use.

The strangler-fig pattern is the engineering answer to this failure mode. It keeps value flowing to users at every point in the migration. Each extraction is a small, verifiable unit of risk. Each extraction leaves the system in a deployable, rollback-able state. The "rewrite" never happens as a single event; it happens as a sequence of incremental improvements that each ship.

### The façade: the routing seam

The strangler-fig pattern starts by placing a façade in front of the monolith. This façade is not a reimplementation; it is a pass-through. Every request that comes in goes to the monolith exactly as before. The façade is simply the point at which you will later reroute traffic, one capability at a time, as new services come online.

In HTTP terms, this might be a reverse proxy or API gateway that, on day one, forwards 100% of traffic to the monolith unchanged. In event-driven terms, it might be a topic or queue that the monolith still consumes. The critical thing is that the façade exists before you extract anything, so that you have a routing mechanism in place when the time comes. Installing a façade as step zero is cheap; adding one mid-extraction is dangerous because it is a change to the serving path while an extraction is already in flight.

The façade must not accumulate business logic. The moment your façade starts making routing decisions based on user IDs, request content, or time of day, it has become a fat gateway — a new form of monolith that couples all your services to it. The façade's only job is to forward and reroute.

### Sequencing: data ownership is the least reversible step

The most important sequencing insight in a strangler-fig migration is this: a service that has been extracted at the logic level but still reads from the monolith's database is not extracted. It has been split into two things that are secretly one thing. You have not reduced coupling; you have made it invisible. The data ownership boundary is the actual boundary, not the network boundary.

This is why you sequence data ownership first. Before you route any live traffic to the new service, you must answer: where does this capability's data live, and who owns it? If the answer is still "in the shared database," the extraction is not complete and you should not cut over.

The practical sequence for a single capability extraction:

1. Identify the capability's data. Which tables, columns, or document collections does this capability read and write? Are those tables also written by other capabilities in the monolith? If yes, you have a coupling that needs to be resolved before you can own the data privately.

2. Run an expand-contract migration on the schema. In the expand phase, you introduce the new data structure (a new table, a new schema, a new datastore) alongside the old one. Both old and new structures exist simultaneously. The old code continues to write to the old structure. You begin dual-writing to both. In the contract phase, after you have verified parity, you remove the old structure and the old writes.

3. Shadow-read from the new service against the new datastore, comparing results to the monolith's output. This is the parallel run: both systems run, but only the monolith's output is served to users. You are verifying correctness before the stakes are real.

4. Use a feature flag to route a small percentage of traffic to the new service. Monitor for divergence, errors, and latency differences. Expand the percentage incrementally.

5. Cut over to 100%. Leave the monolith's code path alive but dormant for a rollback window. Then remove it.

Each of these steps is reversible until step 5. That reversibility is not an accident — it is the entire point.

```mermaid
stateDiagram-v2
    [*] --> Passthrough
    Passthrough --> Expanding: schema expand phase begins
    Expanding --> ShadowRead: new service verified against new store
    ShadowRead --> PartialCutover: divergence threshold met
    PartialCutover --> FullCutover: percentage reaches 100
    FullCutover --> RollbackWindow: monolith path kept warm
    RollbackWindow --> Done: window closes, old path removed
    RollbackWindow --> Passthrough: rollback triggered
```
*Every state except the final one has a path back to the monolith — that reversibility is the whole point of the sequence.*

The feature flag that drives the partial-cutover stage carries the rollback trigger as data, not as a judgment call made live:

```json
{
  "flag": "route-notifications-to-new-service",
  "rolloutPercentage": 25,
  "cohorts": ["internal-users"],
  "rollbackTrigger": { "errorRateAbove": 0.02, "p99LatencyAboveMs": 800 }
}
``` At every point in this sequence, the system is deployable and the monolith is still serving.

### Expand-contract migrations in depth

Expand-contract is the database migration strategy that makes rollback possible at every step. The key constraint it respects is that you can almost never take your database offline to run a migration — the system must serve traffic throughout.

In the expand phase, you add the new structure without removing the old one. You deploy new code that writes to both. Because old code is still running (rolling deployments are not instantaneous), you need both the old and new structures to be writable simultaneously during the transition. You do not rename columns; you add new ones and copy data. You do not delete tables; you add new tables and keep them in sync via dual-write or change data capture.

In the contract phase, after you have deployed the new service and verified it against the new structure, you remove the old writes. You then run a cleanup migration to remove the old structure. This cleanup migration is lower risk because by the time you run it, no code is writing to the old structure — you can verify this before deploying the cleanup.

The common mistake is to collapse expand and contract into a single migration: rename the column in the same deployment that switches the code. This breaks the rollback path because rolling back the code requires rolling back the migration, which is often destructive.

### Rollback at every stage

A strangler-fig migration has a rollback strategy at every step because each step is designed to be reversible:

- **Before the façade is installed**: the system is unchanged; nothing to roll back.
- **After the façade, before any extraction**: remove or bypass the façade.
- **During expand-contract**: roll back to the old structure (old code never stopped writing to it).
- **During shadow reads**: shadow traffic has no user impact; simply stop it.
- **During partial feature-flag cutover**: route 100% back to the monolith via the flag.
- **During full cutover, rollback window open**: flip the flag, route back to monolith.
- **After rollback window closes**: rollback requires an incident response, not a flag flip — this is the first step that carries real cost.

The rollback window is a business decision. A low-risk extraction might hold the window open for 48 hours. A high-risk extraction (payments, authentication) might hold it for two weeks. The window costs you operational overhead (the old code path must remain healthy), and it costs you the mental overhead of running two systems. Close it deliberately, not out of impatience.

### The synthesis: every prior rung composed

This is the capstone lesson precisely because an architect extracting a capability from a monolith must hold every prior rung simultaneously. The decisions are not independent.

**Boundaries from business capability (Rung 3).** You pick which capability to extract first based on high cohesion and low coupling to the remaining monolith. A capability that touches fifteen tables and is called from every other capability in the monolith is a poor first extraction — it is tightly coupled and the data untangling is enormous. You start with something at the edge: a capability with its own bounded context, its own natural language (ubiquitous language), and data that is mostly its own. An anticorruption layer at the boundary of the new service protects it from the monolith's data model bleeding in.

**Private data ownership (Rung 4).** You do not declare the extraction complete until the new service owns its data privately. The shared database trap is the single most common way a strangler-fig migration produces a distributed monolith instead of a real extraction. If two things share a database, they share a deploy fate; you have gained the operational tax of distribution without gaining the independence.

**Sync/async communication mix (Rung 5).** When the new service needs data that other capabilities own, you make a design decision: does it call the monolith synchronously (temporal coupling, but simple), does it consume events that the monolith publishes (async, looser coupling, eventual consistency), or does it maintain a local read-replica of what it needs (data duplication, but full autonomy)? Each choice has a cost, and you choose per interaction, not per service.

**Discovery and thin gateway (Rung 6).** The façade in front of the monolith is your API gateway during migration. It is also the place where cross-cutting concerns live: TLS termination, rate limiting, authentication token validation. The new service registers itself with the service registry as it comes online. North-south traffic (from users) goes through the gateway. East-west traffic (between services) goes through discovery. You do not add business logic to the gateway as extraction proceeds.

**Resilience sized to real failure modes (Rung 7).** The monolith, during migration, is a dependency of the new service — the façade may fall back to it, or the new service may call it synchronously during a transitional period. That dependency needs timeouts and a circuit breaker. If the monolith is slow (and it will sometimes be slow — it is the old system), the new service must not let that slowness cascade into a bulkhead failure. Graceful degradation means the new service has a fallback behavior when the monolith is unavailable.

**Dual-write and sagas (Rung 8).** During the expand phase of a data migration, you are by definition dual-writing: the monolith writes to the old structure, and you are writing to the new one. This is the dual-write problem in practice. The transactional outbox pattern — write to the new structure in the same transaction as the old, then publish a change event — is how you keep the two in sync without losing data. Once the extraction is complete, if an operation spans the new service and something still in the monolith, you need a saga: compensating transactions, not distributed locks.

**Observability to verify (Rung 9).** The parallel run produces value only if you can compare the two outputs. Distributed tracing lets you see a single user request flowing through the façade, into both the monolith and the new service, and compare results. Metrics on the RED method (rate, errors, duration) on both paths tell you whether the new service is performing comparably before you commit to cutover. Liveness and readiness probes ensure the new service is healthy before traffic is routed to it. Without observability, the parallel run is a guess, not a verification.

### The senior judgment: deliberately leaving the rest as a modular monolith

The strangler-fig pattern has a natural endpoint that most treatments underemphasize: you are allowed to stop extracting before the monolith is empty. In fact, stopping early is often the right call.

The argument for further extraction is always about organizational scaling: independent deployability, team autonomy, the ability for two squads to release without coordinating. That argument has weight when the teams exist and when the coupling is actually costing you velocity. It has no weight when the capability in question is owned by one team, changes slowly, and has no need to deploy independently of the rest.

The correct question to ask of every remaining capability in the monolith is: "Does this capability have organizational pressure that justifies the operational tax?" If the answer is no — the team is small, the domain is stable, the release cadence is shared — then the capability belongs in the modular monolith. Extracting it anyway is not ambitious architecture; it is waste. You have taken on the distributed systems problems of Rungs 5 through 9 for a capability that gained nothing from the extraction.

Conway's Law is the honest framing here. Your architecture will, over time, reflect your communication structure. If you have one team owning authentication, one team owning billing, and five teams owning different parts of your core product, those boundaries will emerge naturally. But if you have two full-stack teams each owning half the product, splitting their work into a dozen services does not change how they collaborate — it just adds network calls to what were previously function calls.

The deliverable of a mature architect is not a fully decomposed system. It is a system where every service exists because there is an organizational reason for it to be independent, and every part that remains in the monolith has a documented reason for staying there, with a named trigger for when that might change.

### The spectrum of end states

Rethink the goal from "microservices" to "the right amount of distribution for this organization right now."

At one end: a single modular monolith with clean internal module boundaries. Zero operational tax. All the benefits of simplicity: easy transactions, easy joins, easy tracing, easy deploy. The right choice for a small team, a new product, or a stable bounded domain.

In the middle: a small set of services extracted along genuine organizational seams. A payments service extracted because PCI compliance requires it to be isolatable. An authentication service extracted because every team needs it and no team should own it. A notifications service extracted because it has genuinely different scaling behavior from the core product. The remaining product logic stays in a modular monolith that the two or three product teams deploy together. This is the most common healthy end state for a medium-sized product.

At the other end: fine-grained services, one per bounded context, potentially dozens. Appropriate for a very large organization where dozens of teams need full autonomy and the operational overhead has been absorbed into a platform engineering team with a mature service mesh, automated service provisioning, and self-service observability. Not appropriate, and actively harmful, for an organization that does not have that infrastructure or those team sizes.

"More services" is never automatically the goal. The goal is the minimum distribution that gives you the organizational independence you actually need.

---

## The workflow (copy this)

**Phase 0: Assess the monolith**

1. Map every capability in the monolith to a business capability or bounded context. Name each one in its own language (ubiquitous language per context).
2. Score each capability on two axes: coupling (how many other capabilities touch its data or call its logic) and organizational pressure (does a team need to own and deploy this independently?).
3. Identify capabilities with low coupling and high organizational pressure. These are your first extraction candidates.
4. Identify capabilities that have high coupling, low organizational pressure, or both. Mark them as "stays in modular monolith unless trigger fires."
5. Document the trigger for each "stays" capability: what business or organizational change would make extraction worth it?

**Phase 1: Install the façade**

6. Place a routing layer in front of the monolith. On day one it forwards 100% of traffic unchanged.
7. Verify that the façade adds no meaningful latency overhead. This is baseline.
8. Add observability to the façade: trace context injection, request logging, metrics. You need this before extraction starts.

**Phase 2: First extraction — data ownership first**

9. Pick the first capability. Audit its data: which tables/documents does it own? Which are shared with other capabilities?
10. For shared data, plan the expand-contract migration: new structure alongside old, dual-write period, then cleanup.
11. Run the expand phase. Deploy code that writes to both old and new structures simultaneously.
12. Validate parity: read from both structures and diff the results. Fix divergences before proceeding.
13. Stand up the new service. Wire it to the new data structure only. It does not read from the monolith's tables.
14. Add the new service to the service registry. The façade does not route to it yet.

**Phase 3: Parallel run**

15. Enable shadow reads: route a copy of production traffic to the new service, but serve the monolith's response to users. Log both responses.
16. Compare outputs systematically: rate of divergence, error rate, latency distribution. Set a threshold for acceptable divergence before cutover (ideally zero for correctness-critical paths).
17. Tune until the threshold is met.

**Phase 4: Incremental cutover**

18. Use a feature flag to route a small percentage of traffic to the new service (start with internal users, then a small percentage of real traffic).
19. Monitor RED metrics on both paths. Watch error rates, latency percentiles, and business-level metrics.
20. Expand the percentage incrementally. At each step, verify before proceeding.
21. Cut over to 100%.

**Phase 5: Rollback window and cleanup**

22. Keep the monolith's code path alive and health-checked for the rollback window period. Document the rollback procedure.
23. After the window closes, remove the monolith's code path for this capability.
24. Run the contract phase of the schema migration: remove the old data structure.
25. Update the architecture documentation. One capability extracted.

**Phase 6: Repeat or stop**

26. Return to the capability assessment. Pick the next extraction candidate, or declare the remaining core a deliberate modular monolith.
27. For the remaining core: document why it stays, name the change-trigger, and stop.

---

## Produce the artifact

The migration dossier. Fill this out for each capability you are extracting, plus one capability you are defending as "stays monolith."

```
===== MIGRATION DOSSIER =====

## System: <monolith name>
## Author: <name>
## Date: <date>
## Extraction candidates: <how many total>

---

## 1. Big-Bang Rewrite Defense

Why we are NOT doing a big-bang rewrite for this system:

- Moving-target problem: [describe how the monolith continues to accrue changes during a rewrite
  and what the gap would look like at month 12]
- Risk deferral: [describe what risks would only surface at the moment of cutover]
- Value gap: [describe what users would not receive during the rewrite period]
- Historical evidence: [qualitative reference to known rewrite failure patterns, not a
  fabricated statistic — e.g., "every previous big-bang rewrite at this org was cancelled or
  shipped 18 months late with reduced scope"]

---

## 2. Extraction: Capability A — <name>

### Boundary rationale
Business capability: <name>
Bounded context: <name>
Ubiquitous language (key terms this context owns): <list>
Why low coupling: <brief description of what other capabilities do NOT touch this data/logic>
Organizational pressure justifying extraction: <which team, which deploy cadence conflict>

### Façade plan
Routing mechanism: <reverse proxy / API gateway / message broker>
Day-one behavior: 100% passthrough to monolith
Rollback mechanism at this stage: remove façade routing rule

### Data ownership plan
Tables/documents owned by this capability: <list>
Shared tables requiring untangling: <list, or "none">
Expand-contract plan:
  - Expand: <new structure to add, dual-write period>
  - Parity check: <how you will validate old and new agree>
  - Contract: <old structure removal after verified>

### Parallel run plan
Shadow traffic approach: <copy of production read traffic, or replay>
Comparison method: <log both, diff responses, alert on divergence above X%>
Cutover threshold: <acceptance criteria, e.g., "zero correctness divergence over 48 hours">

### Feature flag cutover plan
Flag name: <name>
Rollout stages: internal → 5% → 25% → 100%
Metrics watched at each stage: error rate, p99 latency, [business metric]
Rollback trigger: error rate exceeds X% OR latency degrades by more than Y%

### Rollback window
Duration: <e.g., 72 hours>
Rollback procedure: flip flag to 0%, monolith path still healthy
Window close: <date or event>

### Resilience wiring (Rung 7 decisions)
Timeout on monolith calls during transition: <value>
Circuit breaker on monolith dependency: yes/no, threshold
Fallback behavior if monolith unavailable during transition: <describe>

### Communication decisions (Rung 5)
How this service gets data it does not own: <sync call / event consumption / local read-replica>
Why: <rationale>

### Saga / dual-write decisions (Rung 8)
Any cross-service operations during migration: <describe>
How you handle the dual-write period: transactional outbox / CDC / dual-write in application code
Compensating transaction if needed: <describe>

### Observability plan (Rung 9)
Trace context: propagated through façade into both monolith and new service
Metrics: RED on both paths during parallel run
Parity dashboard: exists before cutover starts

---

## 3. Extraction: Capability B — <name>

[Same structure as Capability A]

---

## 4. Synthesis: How the decisions cohere

Boundary choices (Rung 3): [one paragraph — why these two capabilities were chosen as first
extractions; why they are genuinely independent bounded contexts]

Data ownership (Rung 4): [one paragraph — confirm no shared database remains after these
two extractions; how the expand-contract migrations preserve this]

Communication mix (Rung 5): [one paragraph — which interactions are sync, which async, and why
each was chosen; which interactions create temporal coupling and whether that coupling is acceptable]

Gateway and discovery (Rung 6): [one paragraph — how the façade evolves into a thin gateway;
what cross-cutting concerns it owns; what it will never own]

Resilience (Rung 7): [one paragraph — which failure modes are real for this system, how they are
addressed; what graceful degradation looks like for each extracted service]

Distributed data (Rung 8): [one paragraph — whether any sagas are needed after extraction;
how at-least-once delivery is handled if async communication is used]

Observability (Rung 9): [one paragraph — how you will know the extracted system is behaving
correctly; which metrics are your leading indicators]

---

## 5. Defense: Capability C — <name> — stays in modular monolith

Capability: <name>
Rationale for not extracting:
  - Organizational pressure: <none / one team owns it / stable domain / shared deploy acceptable>
  - Coupling cost: <high coupling to remaining monolith, untangling cost exceeds benefit>
  - Operational tax: <what distribution would cost: new service, deploy pipeline, observability, on-call>
  - Benefit if extracted: <honest assessment — is there any real gain?>

Change-trigger: <what organizational or technical change would cause us to revisit this>
  Examples:
    - "A second team takes ownership of this capability"
    - "This capability needs to scale independently by an order of magnitude"
    - "PCI / SOC2 / regulatory requirement isolates this capability"
    - "This capability's release cadence diverges from the monolith's"

Current verdict: STAYS MONOLITH

===== END DOSSIER =====
```

---

## Pitfalls

**Pitfall 1: The big-bang temptation disguised as a strangler fig**
The tell: the team is extracting ten capabilities simultaneously, each in an early stage of parallel run, while the monolith continues to receive all production writes. The migration board has thirty items in progress and nothing in "done."
Fix: one capability at a time, all the way to done. "Done" means the monolith's code path for that capability has been removed, the rollback window has closed, and the old schema has been cleaned up. Starting the next extraction before the first is fully done creates compounding risk.

**Pitfall 2: Extracting logic but not data**
The tell: the new service exists as a deployed binary, has its own API, but its data store is the monolith's shared database, accessed via a separate connection string. The service's README says "owns the notifications capability" but its ORM models point at the same Postgres instance as everything else.
Fix: the shared database test: if the new service and the monolith are in the same database, they share a deploy fate. Until the data ownership boundary is real, the extraction is not real. Do not declare victory or close the rollback window until expand-contract is complete.

**Pitfall 3: No rollback path**
The tell: the team cuts over at 100% on a Friday afternoon, removes the monolith's code path the same day, and runs the contract migration (dropping the old columns) in the same deployment.
Fix: expand and contract are separate deployments separated by a rollback window. The old code path stays alive and health-checked during the window. The contract migration runs only after the window closes, in a separate deployment, after verifying no code is writing to the old structure.

**Pitfall 4: The façade that becomes a fat gateway**
The tell: three months into the migration, the façade contains routing logic based on user tier, A/B test cohort, and request payload. It calls three services to assemble a response before returning it. The team calls it an "orchestrating gateway."
Fix: the façade's only job is to forward and reroute. Aggregation logic belongs in a Backend for Frontend (BFF) layer that is explicitly a product component, not in the routing infrastructure. When you notice business logic accumulating in the façade, extract it into its own service immediately.

**Pitfall 5: Over-extraction into a distributed monolith**
The tell: the system has been fully extracted from the original monolith. There are forty services. No service can deploy without coordinating with three others. Services share a database by giving each other direct connection strings "temporarily." The on-call rotation is a nightmare because no single engineer can trace a request end-to-end.
Fix: re-apply the organizational pressure test at each extraction decision. The distributed monolith is what you get when you apply the strangler-fig pattern without stopping at the right point. Services that have no reason to deploy independently should not exist independently.

**Pitfall 6: Migrating without the observability to verify**
The tell: the parallel run has been running for a week. The team asks "are the results matching?" and nobody knows, because the shadow responses are being logged to a bucket that nobody has queried. The team decides to cut over based on confidence, not data.
Fix: observability is a prerequisite to the parallel run, not a follow-up task. Before you run shadow traffic, you need a dashboard showing divergence rate, error rate, and latency distribution for both paths. Cutover is a data-driven decision, not a confidence vote.

---

## Terms used

- **Strangler-fig pattern**: A migration technique in which a new system is grown around an existing one, taking over its functions incrementally and in parallel, until the original can be decommissioned without downtime.

- **Big-bang rewrite**: A migration strategy in which the existing system is replaced entirely by a new system built in parallel, with a single hard cutover event. Defers all risk to the end and suffers from the moving-target problem.

- **Façade**: A routing layer placed in front of the monolith that initially passes all traffic through unchanged, providing the seam through which traffic is later rerouted to new services as they come online.

- **Modular monolith**: A single deployable unit whose internal code is organized into well-defined modules with clear interfaces, achieving high cohesion without the operational tax of distribution.

- **Distributed monolith**: A system that has been split into multiple deployed services but retains tight coupling through shared databases, synchronous chains, or coordinated deploys — gaining the operational tax of distribution without the independence.

- **Expand-contract migration**: A two-phase schema migration strategy. In the expand phase, new structures are added alongside old ones and both are written simultaneously. In the contract phase, after new code is verified, old structures are removed. Preserves rollback at every step.

- **Parallel run**: A verification technique in which both the old and new systems process the same input simultaneously, with only the old system's output served to users. Results are compared to verify equivalence before committing to cutover.

- **Shadow read**: A specific parallel-run technique where read traffic is duplicated and sent to both the old and new paths; the new path's response is logged for comparison but not served to the user.

- **Feature flag**: A runtime configuration toggle that controls which code path is active for a given request or user cohort. Used in strangler-fig migrations to route traffic incrementally to new services and to enable fast rollback.

- **Rollback**: Returning to the previous working state after a deployment or migration step. In a well-sequenced strangler-fig migration, rollback is possible at every step until the rollback window closes.

- **Data ownership**: The principle that each service has exclusive write authority over its own data, reached by other services only through the owning service's API or published events.

- **Bounded context**: A named, explicitly scoped part of a domain model in which a particular ubiquitous language applies and within which terms have unambiguous meaning. The natural unit of service boundary design.

- **Ubiquitous language**: The shared vocabulary used by both domain experts and engineers to describe a bounded context, embedded in code, schemas, and conversation.

- **Anticorruption layer**: A translation boundary between two bounded contexts that prevents one context's data model or language from leaking into another's, typically implemented as an adapter or mapper at the new service's inbound interface.

- **Operational tax**: The additional complexity, infrastructure, tooling, and failure modes introduced by running code across a network boundary instead of in-process.

- **Conway's Law**: The observation that organizations design systems that mirror their own communication structure. Applied to microservices: service boundaries that do not reflect organizational boundaries will be eroded by Conway's Law over time.

- **Business capability**: A bounded, named thing the business does — not a technical component. The preferred unit of service decomposition.

- **Temporal coupling**: A dependency between two services that requires them to be available simultaneously for a request to succeed. Synchronous communication creates temporal coupling; asynchronous communication reduces it.

- **Transactional outbox**: A pattern for reliable event publishing in which events are written to an outbox table in the same local transaction as the business data, then delivered by a separate process, eliminating the dual-write problem.

- **Dual-write problem**: The impossibility of atomically writing to two separate data stores in a single operation, creating the risk that one write succeeds and the other fails, leaving the stores in an inconsistent state.

- **Saga**: A pattern for coordinating a multi-step operation that spans service boundaries, using a sequence of local transactions each with a compensating transaction that can undo its effect if a later step fails.

- **Compensating transaction**: A business-level operation that reverses or neutralizes the effect of a previously committed local transaction, used in sagas when a later step in a multi-service operation fails.

- **Change data capture (CDC)**: A technique for propagating data changes from a source database to other systems by observing the database's write-ahead log or change stream, rather than relying on application-level dual-writes.

- **API gateway**: A single entry point for external traffic that routes requests to internal services and owns cross-cutting concerns such as authentication, rate limiting, and TLS termination.

- **Service mesh**: Infrastructure that manages east-west (service-to-service) traffic, providing service discovery, load balancing, mTLS, retries, and observability without application code changes.

- **Distributed tracing**: An observability technique that assigns a unique trace ID to a request at its entry point and propagates it through all services, allowing a complete picture of a request's path and the latency of each hop.

- **RED method**: A metrics framework for services: Rate (requests per second), Errors (error rate), Duration (latency distribution, especially percentiles). Provides the minimum viable signal for service health.

- **Circuit breaker**: A resilience pattern that monitors failures on a dependency and, after a threshold is crossed, stops sending requests to that dependency for a cooling-off period, preventing cascading failures.

- **Bulkhead**: A resilience pattern that isolates resources (thread pools, connection pools) used by different dependencies, so that a slow or failed dependency consumes only its allocated resources and does not starve others.

- **Idempotency**: The property of an operation that produces the same result whether applied once or many times. Required for safe retry behavior in at-least-once delivery systems.

- **At-least-once delivery**: A message delivery guarantee in which a message will be delivered a minimum of one time but may be delivered more than once. Requires consumers to be idempotent.

- **Graceful degradation**: The ability of a system to continue serving a reduced but useful response when a dependency is unavailable, rather than failing completely.

- **Domain-driven design (DDD)**: A software design approach that centers the model on the business domain, using techniques such as bounded contexts, ubiquitous language, context maps, and aggregates to align software structure with business structure.

---

## Going deeper

**Read:**
- Martin Fowler's writing on the strangler-fig application pattern (martinfowler.com) is the canonical reference. His patterns catalog also covers the expand-contract database migration pattern explicitly.
- Sam Newman's *Building Microservices* (O'Reilly) dedicates a full chapter to migration strategies and sequences them in exactly the data-first order described here.
- Eric Evans' *Domain-Driven Design* (Addison-Wesley) is the foundation for bounded context identification — the skill that determines whether a strangler-fig migration produces genuine independence or a distributed monolith.

**Practice:**
- Take any codebase you know well (or a public open-source monolith) and fill out the migration dossier for the two most obvious extraction candidates plus one "stays monolith" defense. The discipline of writing the change-trigger is especially valuable — it forces you to articulate what would actually justify the operational tax.
- Implement an expand-contract migration on a personal project database. Add a new column, dual-write to both old and new for a sprint, verify parity, then run the cleanup migration. The muscle memory matters.
- Run a shadow-read experiment: for any query in a side project, run it against two code paths and log the divergence. The instrumentation work alone will teach you more than reading about it.

**Bridge (re-assess against the rubric):**
You have now completed the full ladder. Return to the rubric in `rubric.md` and re-score yourself honestly. The Rung 10 description asks for an observable behavior: can you walk into a room with an existing monolith, assess it against the full framework, produce a coherent migration plan or a coherent defense of the status quo, and defend either position under technical pressure?

If the answer is yes, the ladder has done its job. If parts of the rubric still feel soft — resilience sizing from Rung 7, saga sequencing from Rung 8, observability implementation from Rung 9 — return to those lessons. The synthesis only holds if each rung holds.

The mark of the master is not a fully decomposed system. It is a system where every distribution decision is justified, every non-decision is documented, and the architecture can be explained to a new engineer in a single conversation.
