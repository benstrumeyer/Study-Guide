# Making and Defending the Whole Case

> **The synthesis rung**: Compose every prior decision into one coherent, evolvable architecture — and own every tradeoff out loud in front of skeptical people.

**Tier:** Master  ·  **Lesson handle:** Produce an end-to-end architecture decision dossier for a non-trivial system: the criteria, each major decision as a mini-ADR with its dial position, a coherence map showing how decisions support each other, a reversibility-ordered roadmap, explicitly accepted risks and debt, and a written defense you could deliver in a design review.

---

## Intuition

Think of a building architect presenting a design to a city planning board. She doesn't walk in with a single blueprint and a shrug. She walks in with a binder: site constraints, load analysis, materials tradeoffs, code compliance, phased construction schedule, and a crisp written rationale for every major call. When a board member says "why concrete instead of steel?", she doesn't say "it depends." She says "steel saves three weeks but requires crane access we don't have on this lot — here's the site map." Every answer traces back to a documented criterion.

That's what a defensible architecture looks like. Not a diagram. A binder.

The problem with most architecture presentations is that they show the *conclusion* — the boxes-and-arrows diagram — while hiding the *reasoning*. Stakeholders and dissenting engineers can't engage with a diagram. They can engage with a case. A case has premises, evidence, tradeoffs, and acknowledged risks. A diagram has none of those things.

The other failure mode is the opposite: a beautiful binder that describes a system so precisely that it becomes a liability the moment the business changes direction. The goal is a *defensible* architecture, not a *predicted* one. The difference is that a defensible architecture explicitly chooses which decisions to make now and which to defer, and explains why. It treats the design as a living thing that should remain evolvable, not a finished specification to be implemented exactly.

By this rung you have the tools: criteria sheets (L3), head-to-head comparisons (L4), ADRs and reversibility calibration (L5), the ship-vs-harden dial (L6), structural and coupling decisions (L7), data and consistency choices (L8), build/buy and migration strategy (L9). This rung is about composing all of them into a single coherent case and standing behind it.

---

## What's actually happening

### The coherence problem

Individual decisions can each be locally correct and globally incoherent. Consider:

- You choose microservices for independent deployability (L7 decision, reasonable).
- You choose a shared relational database for simplicity (L8 decision, reasonable in isolation).
- You choose synchronous HTTP between services for low latency (L7 decision, reasonable in isolation).

Each decision has a defensible rationale. Together they produce a distributed monolith: the services can't deploy independently because they share a schema, and the synchronous coupling means a downstream service outage propagates upstream. The decisions fight each other. You've paid the cost of microservices (operational complexity, network overhead) without getting the benefit (independent deployability).

Coherence means the decisions *reinforce* rather than fight each other. Achieving it requires explicitly mapping the dependencies between decisions before finalizing any of them.

### The sequencing problem

Some decisions constrain others. You cannot make sensible data partitioning choices before you've chosen your consistency model. You cannot make sensible deployment topology choices before you've drawn your service boundaries. You cannot make sensible build/buy choices before you've defined what your core differentiating logic actually is.

The sequencing principle from L5 (reversibility ordering) extends here: make the decisions that constrain the most others *first*, make them carefully, and treat them as load-bearing walls. Make the decisions that are cheap to reverse *last* or *never* — defer them until you have signal.

The dependency graph of architectural decisions typically looks like:

```
[Business constraints & criteria]
         |
[Core consistency model per data class]
         |
[Service boundary / coupling topology]
         |
[Data ownership & storage technology]
         |
[Deployment model & operational posture]
         |
[Build vs buy per capability]
         |
[API contracts & client protocols]
         |
[Observability, caching, and everything else]
```

Decisions higher in this graph are harder to undo and constrain more. Decisions lower are more local. This is the sequencing order.

```mermaid
flowchart TD
    A["Business constraints and criteria"] --> B["Core consistency model per data class"]
    B --> C["Service boundary and coupling topology"]
    C --> D["Data ownership and storage technology"]
    D --> E["Deployment model and operational posture"]
    E --> F["Build vs buy per capability"]
    F --> G["API contracts and client protocols"]
    G --> H["Observability, caching, and everything else"]
```
*Each node constrains the ones below it — reordering the sequence is how a locally-correct decision ends up fighting one made earlier.*

### The evolutionary architecture mindset

An evolutionary architecture is one that can respond to change at the rate the business requires, without requiring a full rewrite. The mechanism is *fitness functions*: automated or semi-automated checks that verify the architecture's structural properties are still holding.

A fitness function is not a feature test. It tests architectural properties:
- "No service crosses more than one bounded-context boundary" (a linting rule over import graphs or API call logs)
- "P99 latency of the checkout critical path stays under 400ms" (a load test run in CI)
- "No service directly reads another service's database" (a network policy check)
- "The total deployed artifact size stays under X GB" (a CI gate)

The implication for making the case: when you choose an architecture, you should be able to state the fitness functions that would tell you if it's drifting. If you can't, you don't understand what you're trying to preserve.

```sql
-- fitness function: no cross-tenant query is possible
SELECT * FROM documents
WHERE tenant_id = 'tenant_b' AND id IN (
  SELECT id FROM documents WHERE tenant_id = 'tenant_a'
);
-- run in CI with tenant_a's auth token; expect zero rows every time
```
*A fitness function is a test over an architectural property, not a feature — this one fails the build the moment tenant isolation regresses.*

### The role of acknowledged debt

Every architecture ships with debt. The question is whether the debt is *tracked* or *hidden*. Tracked debt is a named loan with a stated repayment condition: "We are deploying to a single region until we hit 10k DAU in a second region, at which point we evaluate multi-region." Hidden debt is a bomb: the team forgets the assumption was an assumption, and it detonates when the assumption is violated.

The discipline of making the whole case requires naming every significant assumption and deferral explicitly. This is not weakness — it's the proof that the architect understands the design well enough to know where it will break.

### Defending to dissent

Architecture reviews fail in two ways: the presenter caves to the loudest voice, or the presenter dismisses every objection. The goal is neither. It's to *steelman* every objection — state it as strongly as possible, then either update the design or explain why you're not.

A steelmanned objection says: "I understand why you're worried about X. The strongest version of that concern is Y. Here's why I'm not changing the design: Z. If I'm wrong about Z, here's the signal that would show it and the mitigation I'd take."

This matters because architecture reviews are adversarial in a productive sense. The dissenters are doing you a favor: they're running the adversarial test before production does.

---

## The workflow (copy this)

This workflow produces the architecture decision dossier. Budget a few hours for a real system; you can run it in 45 minutes on a well-scoped problem.

**Step 1: Write the situation brief (15 minutes)**

Before touching any decision, write two to three paragraphs:
- What is the system? What does it do?
- What constraints are non-negotiable? (Regulatory, budget, existing infrastructure, team size, timeline)
- What is the primary *stress* the architecture must survive? (Volume, compliance, change rate, geographic distribution, latency sensitivity)

If you can't write this brief clearly, you are not ready to make architecture decisions. Stop and get clarity.

**Step 2: Extract and rank criteria (20 minutes)**

Apply the L3 criteria-extraction process. For each criterion:
- Name it precisely (not "scalable" — "handles 50k concurrent writes without degrading P99 read latency beyond 200ms")
- Mark it as a hard constraint or a quality to optimize
- Assign a weight (1-3) reflecting how much it should drive tradeoffs

Produce a criteria sheet. This is the foundation everything else is scored against.

**Step 3: Map the decision dependencies**

List every major decision the system requires. Then draw the dependency graph: which decisions constrain which others? Use the layer hierarchy from "What's actually happening" as a starting scaffold. Reorder until dependencies flow one direction. This is your sequencing order — you'll make decisions top-to-bottom.

**Step 4: Make each decision as a mini-ADR, in sequence**

For each decision, write:
- **Decision point**: What is being decided?
- **Options considered**: At least two real alternatives (use L4 scoring)
- **Chosen option**: What you're doing
- **Dial position**: Where on the ship-fast vs harden-now axis (L6), with explicit justification
- **Reversibility**: One-way door, two-way door, or staged? (L5)
- **Dependencies**: Which earlier decisions does this rely on? Which later decisions does it constrain?
- **Fitness function**: How would you know if this decision is drifting?

Do not write one ADR. Write one per major decision. Typical systems have five to ten major decisions.

**Step 5: Draw the coherence map**

After all decisions are made, create a simple table or diagram showing:
- Each decision
- Which architectural property it serves (from the criteria sheet)
- Which other decisions it reinforces
- Any tensions it creates with other decisions

If two decisions fight each other, you have a coherence problem. Either resolve it by revising one decision, or explicitly accept it and name the mitigation.

**Step 6: Write the reversibility-ordered roadmap**

Separate your decisions into three tiers:
- **Tier 1 — Make now, hard to undo**: These are the load-bearing walls. You're committing to them. List them and explain why you're confident enough to commit.
- **Tier 2 — Make now, staged commitment**: You're making a decision with a planned checkpoint to revise. State the checkpoint condition.
- **Tier 3 — Defer**: You're explicitly not deciding this yet. State what signal would trigger the decision.

This roadmap is your answer to "why aren't you solving X now?" It shows that deferral is intentional, not avoidance.

**Step 7: Write the accepted risks and debt register**

For every assumption that could be wrong, write:
- The assumption
- The consequence if it's violated
- The early signal you'd see
- The mitigation you'd take

For every tracked debt item:
- The shortcut taken
- The condition that triggers repayment
- The estimated cost of repayment (rough: days/weeks/months)

**Step 8: Write the defense narrative**

Write two to three pages (or prepare a ten to fifteen minute talk) that covers:
1. The situation brief and the one to two architectural properties the whole design is optimizing for
2. The three to four decisions that are most load-bearing, each with its rationale and dial position
3. The hardest tradeoff you made — the place where the design most visibly sacrifices something — and why
4. The biggest open risk, and why you're accepting it
5. The fitness functions you'd run to know if the design is holding

This is what you present. Not the diagram. This.

---

## Produce the artifact

Here is a skeleton dossier for a worked example: a **real-time collaborative document editor** (think: a simpler version of Google Docs) for a B2B SaaS company. The team is eight engineers, the product is six months from launch, and the company has 50 pilot customers.

---

### Architecture Decision Dossier: Collaborative Document Editor

#### Situation Brief

We are building a real-time collaborative document editor for B2B customers (teams of 5–500 people). The primary stress is *collaboration under conflict*: multiple users editing the same document simultaneously, with changes visible to all editors within one to two seconds. Secondary stress is *customer data isolation*: enterprise buyers require that their documents cannot be accessed by other tenants.

Non-negotiable constraints:
- SOC 2 Type II compliance within 12 months
- Team of 8 engineers, no dedicated ops team
- Must ship a working beta in 6 months
- Budget: managed cloud only, no bare metal

Primary optimization target: **low-latency collaboration with tenant isolation**. Everything else is secondary.

---

#### Criteria Sheet

| Criterion | Type | Weight | Measurable form |
|---|---|---|---|
| Conflict-free collaboration | Hard constraint | 3 | No data loss or corruption under concurrent edits in testing |
| Sub-2s propagation latency | Quality | 3 | P95 change propagation < 2000ms globally |
| Tenant data isolation | Hard constraint | 3 | No cross-tenant query possible at DB layer |
| Operational simplicity | Quality | 2 | On-call burden < 2 incidents/week at 50 customers |
| SOC 2 readiness | Hard constraint | 2 | Audit trail on all document mutations |
| Cost efficiency | Quality | 1 | Infra cost < 15% of ARR at 500 customers |

---

#### Decision 1: Conflict resolution model

**Decision point**: How do we handle concurrent edits to the same document?

**Options considered**:
- Last-write-wins (LWW): Simple, but destroys data under conflict. Fails the hard constraint. Eliminated.
- Operational Transformation (OT): Proven (Google Docs), complex to implement correctly, O(n) complexity with collaborator count.
- Conflict-free Replicated Data Types (CRDTs): Eventually consistent, composable, library support available (Yjs, Automerge), handles offline-first naturally.

**Chosen option**: CRDT via Yjs. The library handles the hard parts; we don't implement OT from scratch.

**Dial position**: Ship fast — use Yjs off the shelf. No custom CRDT implementation. We accept whatever consistency guarantees Yjs provides rather than tuning them.

**Reversibility**: One-way door for document data format. Switching conflict resolution models later requires a document migration. Commit carefully.

**Dependencies**: Constrains the server-side sync protocol (must support CRDT state and update messages), constrains the storage model (documents stored as CRDT snapshots + op logs).

**Fitness function**: Load test with 10 simulated concurrent editors, verify zero data loss or corruption.

---

#### Decision 2: Real-time sync transport

**Decision point**: How do clients receive document updates from other editors?

**Options considered**:
- Polling: Adds latency, wastes bandwidth. Fails the 2s propagation criterion at any reasonable poll interval.
- WebSockets with a dedicated sync server: Low latency, stateful, requires sticky sessions or shared state between sync server instances.
- WebRTC with server relay (e.g., Yjs y-webrtc + signaling server): Peer-to-peer reduces server load, adds complexity for presence and persistence.

**Chosen option**: WebSockets with a dedicated sync server backed by Redis pub/sub for multi-instance fan-out.

**Dial position**: Slightly toward harden — we add Redis pub/sub now rather than later because without it we can't run more than one sync server instance, which is a single point of failure. Redis is a cheap, well-understood addition.

**Reversibility**: Two-way door. The sync protocol can be swapped without touching the CRDT model or storage.

**Dependencies**: Requires the CRDT decision (Decision 1) to be settled because the message format depends on the CRDT library's wire protocol.

**Fitness function**: Alert if any WebSocket connection stays disconnected > 30s without a reconnect attempt. Synthetic monitor that joins a document and measures time-to-first-update.

---

#### Decision 3: Tenant isolation model

**Decision point**: How do we guarantee that tenant A cannot access tenant B's data?

**Options considered**:
- Shared database, application-layer filtering: Simple, cheap. Relies entirely on query correctness. One bug exposes all tenants. Fails the hard constraint for enterprise.
- Shared database, row-level security (RLS) enforced by Postgres: Isolation enforced at DB layer, not application layer. One schema, one DB cluster.
- Separate schema per tenant: Stronger isolation, more complex migrations, harder to query across tenants for analytics.
- Separate database per tenant: Strongest isolation, operationally complex, expensive at low tenant counts.

**Chosen option**: Shared database with Postgres row-level security (RLS). RLS policies enforce tenant_id scoping at the DB layer; application queries cannot bypass it.

**Dial position**: Harden now. Retrofitting tenant isolation into a data model is one of the most expensive late-stage rewrites. RLS is not complex to add upfront and the cost of not having it is a SOC 2 failure and potential enterprise deal loss.

**Reversibility**: Semi-reversible. Moving to per-tenant schemas later is a migration, not a rewrite. We accept RLS now and schedule the migration decision at 200+ tenants if query contention appears.

**Fitness function**: Integration test that attempts a cross-tenant query with a valid auth token and verifies it returns zero rows.

---

#### Decision 4: Service topology

**Decision point**: Monolith or services, and if services, where are the seams?

**Options considered**:
- Single monolith: Simple, fast to develop, easy to debug. Risk: the sync server and the document API have different scaling profiles (sync is connection-count-bound, API is request-rate-bound).
- Microservices: Independent scaling, independent deployability. Overkill for 8 engineers; operational complexity is prohibitive without a dedicated ops team.
- Modular monolith with extracted sync server: One deployable unit for the API (document management, auth, billing webhooks), one separate deployable for the WebSocket sync server. Two services, not ten.

**Chosen option**: Modular monolith + dedicated sync service. The sync server is extracted because it has a meaningfully different scaling profile and failure mode. Everything else is one Rails/Django/whatever app.

**Dial position**: Cut to ship on internal modularity. We draw the internal module boundaries clearly but don't enforce them with network calls. The sync service is the only extracted service because it's the only one with a demonstrably different operational profile right now.

**Reversibility**: Two-way door for the monolith's internal boundaries. The sync service extraction is more load-bearing — reversing it requires collapsing WebSocket state into the main process.

**Dependencies**: Constrains the deployment model (two services to deploy and operate, not one). Constrains the auth model (sync service must be able to validate auth tokens without calling back to the API service on every message — use JWT validation).

**Fitness function**: Module boundary linter (e.g., a custom ESLint rule or Ruby cop) that fails CI if a module directly imports from another module's internals rather than its public interface.

---

#### Decision 5: Storage technology

**Decision point**: Where do documents live, and how are op logs handled?

**Options considered**:
- Postgres only (documents as JSONB + op log as append-only table): Simple, one technology, CRDT snapshots stored as blobs.
- Postgres + object storage (S3/GCS) for large documents: Keeps DB lean, but adds operational complexity and a second storage tier.
- Purpose-built operational transform / CRDT backend (e.g., Liveblocks, PartyKit): Buy rather than build sync infrastructure entirely.

**Chosen option**: Postgres for document metadata and CRDT snapshots; op log in Postgres append-only table with TTL compaction after snapshot. No separate object storage initially.

**Dial position**: Cut to ship. Postgres handles our scale (50–500 customers) without issue. We add S3 offload when average document size or op log volume exceeds thresholds we measure, not predict.

**Checkpoint condition**: If any document's op log exceeds 10MB without compaction catching up, evaluate S3 offload. If average document JSONB exceeds 5MB, evaluate same.

**Fitness function**: Dashboard metric tracking p95 and max document/op-log sizes. Alert at threshold.

---

#### Coherence Map

| Decision | Serves criterion | Reinforces | Creates tension with |
|---|---|---|---|
| CRDT (Yjs) | Conflict-free collaboration | Sync transport (defines wire format) | Operational simplicity (new technology for team) |
| WebSocket + Redis pub/sub | Sub-2s latency | Sync service topology | Cost (Redis adds infra) |
| RLS tenant isolation | Tenant isolation, SOC 2 | Storage (same Postgres cluster) | Performance (RLS adds query overhead) |
| Modular monolith + sync service | Operational simplicity | Deployment model | Independent scaling (two services, not one) |
| Postgres + op log | Operational simplicity, cost | RLS (same DB) | Future scale (may need S3 later) |

**Coherence assessment**: The CRDT → sync transport → storage decisions form a consistent chain. The modular monolith + Postgres choices consistently prioritize operational simplicity, which is appropriate given the team constraint. The one structural tension is RLS performance overhead vs. sub-2s latency — acceptable because document reads are not on the hot path of the sync protocol.

---

#### Reversibility-Ordered Roadmap

**Tier 1 — Commit now (load-bearing walls)**
- CRDT model (Yjs) — document data format is not migrateable cheaply
- Tenant isolation via RLS — retroactive isolation is one of the most expensive retrofits
- WebSocket sync protocol — agreed wire format with clients

**Tier 2 — Make now, checkpoint to revise**
- Redis pub/sub for sync fan-out — checkpoint: if Redis becomes a reliability bottleneck, evaluate Kafka; trigger is two or more Redis-caused incidents per quarter
- Modular monolith topology — checkpoint: if any internal module exceeds 3 deploys/day blocked by unrelated modules, extract it; trigger is measured deploy contention, not predicted

**Tier 3 — Defer explicitly**
- Multi-region deployment — defer until we have customers outside one geography; trigger is a signed contract with a latency SLA from a second region
- Per-tenant schemas — defer until 200+ tenants or measured query contention attributable to shared schema
- S3 document offload — defer until measured document/op-log size exceeds thresholds defined in Decision 5
- Read replicas — defer until p95 read latency exceeds 100ms; instrument now, act then

---

#### Accepted Risks and Debt Register

| Item | Type | Assumption | Violation signal | Mitigation |
|---|---|---|---|---|
| Yjs library correctness | Risk | Yjs handles all CRDT edge cases correctly | User-reported data loss or corruption | Fuzz test with concurrent edit simulator; maintain escape hatch to replay op log |
| Redis as sync fan-out SPOF | Debt | Redis availability = sync availability | Redis downtime > 30s during business hours | Redis Sentinel now; Redis Cluster if incidents recur |
| Postgres for op logs at scale | Debt | Op log volume stays < 10MB/document | Measured threshold breach | Migrate to S3 offload (pre-scoped in Decision 5) |
| Single-region deployment | Risk | No customer SLA requires multi-region | First enterprise customer with regional data residency requirement | GCP/AWS multi-region architecture pre-scoped as a Tier 3 decision |
| 8-engineer team covers on-call | Risk | Operational complexity stays low | > 3 incidents/week | Reduce surface area: cut unextracted services, evaluate managed alternatives |

---

#### Defense Narrative

**The one-paragraph case**

This architecture makes one primary bet: that the biggest risk to this product is data integrity under collaboration, and that operational complexity is the biggest risk to a team of eight. Every major decision is a consequence of those two priorities. We use Yjs to not implement a CRDT from scratch. We use a modular monolith to not operate ten services. We use Postgres RLS to harden tenant isolation at the data layer before we have a compliance incident. We defer multi-region, per-tenant schemas, and object storage until the system tells us it needs them — not because we think those problems won't come, but because adding them now would cost us the six-month timeline and introduce complexity we can't staff.

**The hardest tradeoff**

We chose a shared Postgres cluster with RLS over per-tenant schemas. Per-tenant schemas would give us stronger blast-radius isolation and make tenant offboarding trivial. We're not doing it because at our current scale, the migration complexity and operational overhead of schema-per-tenant is not justified, and RLS enforced at the DB layer satisfies our SOC 2 auditor. If we reach 200 tenants or see query contention, we migrate — it's hard but it's been done, and we've pre-scoped the path.

**The biggest open risk**

Yjs is a third-party CRDT library we are treating as a black box. If there are correctness bugs in edge cases, we may lose user data in ways that are difficult to diagnose after the fact. Our mitigation is a fuzz test harness that runs concurrent edit simulations before every release, and an op log that makes replaying document state possible. We accept this risk because the alternative — implementing OT or a custom CRDT — is a multi-month investment that takes the team off product work during the most critical six months of the company.

**How we'll know if it's holding**

The fitness functions that would tell us the architecture is drifting:
1. CRDT fuzz test fails: data integrity is at risk.
2. Cross-tenant query integration test fails: tenant isolation has regressed.
3. p95 propagation latency > 2s in synthetic monitor: sync performance has degraded.
4. Module boundary linter fails: internal coupling is increasing.
5. Any document op log > 10MB: storage assumptions are violated.

If all five are green, the architecture is holding. If any is red, we have a specific, scoped problem to fix — not a "the system is slow" investigation.

---

## Pitfalls

**Pitfall 1: Presenting the diagram instead of the case**

The boxes-and-arrows diagram shows what you decided, not why. Stakeholders who disagree cannot engage with a diagram — they can only say "I don't like it." Stakeholders who ask questions cannot get answers from a diagram. Always lead with the criteria and the case; use the diagram as a visual aid, not the substance.

*Fix*: Build the narrative first. Add the diagram last, as an illustration of decisions already explained in prose.

**Pitfall 2: Making decisions out of sequence**

Choosing your deployment topology before settling your data consistency model is like choosing a roof before knowing the floor plan. Decisions made out of dependency order tend to conflict later.

*Fix*: Draw the dependency graph before making any decisions. If you can't draw it, you don't understand the design well enough yet.

**Pitfall 3: Hiding debt instead of tracking it**

"We'll deal with that later" said with no written record is a hidden bomb. The team that encounters it six months from now has no context for why the shortcut was taken and no checkpoint that was supposed to trigger repayment.

*Fix*: Write every deferred decision as a Tier 3 item with a named trigger condition. If you won't write the trigger, admit to yourself that you're hiding it, not deferring it.

**Pitfall 4: Local optima per decision**

Each decision looks great in isolation; together they fight. This is the hardest pitfall to spot because it requires holding the whole design in mind simultaneously.

*Fix*: The coherence map step (Step 5) exists specifically for this. Force yourself to fill in the "creates tension with" column honestly. If a decision creates tension with three others, you have a candidate for revision.

**Pitfall 5: Over-specifying the deferred future**

Some architects respond to "you haven't solved X" by solving X right now in excruciating detail, even though X isn't a real problem yet. The result is a system that's more complex than it needs to be and whose future-solving machinery is probably wrong anyway because the future hasn't happened.

*Fix*: "We defer X until trigger condition Y" is a complete and correct answer. You are not required to pre-solve every future problem. You are required to know what signal would cause you to solve it.

**Pitfall 6: Caving to the loudest voice in the review**

Someone in the review will advocate loudly for a different choice. If you don't have a written case, the loudest voice wins by default.

*Fix*: Before the review, write the steelman for every objection you expect. When the objection comes, say: "I expected this concern. The strongest version of it is [steelman]. Here's why I'm not changing the design: [reason]. Here's the signal that would change my mind: [trigger]." This is not stubbornness — it's discipline. If the objection reveals something your steelman missed, update the design. If it doesn't, hold the line.

**Pitfall 7: Treating "defensible" as "finalized"**

A defensible architecture is not a closed architecture. It should explicitly state what would change the decisions — that's part of what makes it defensible. An architect who says "this design is complete and correct" is more suspect, not less, than one who says "here are the three things that would cause me to revise Decision 2."

*Fix*: Include trigger conditions for every Tier 1 decision. Even load-bearing walls can be moved if the building needs to change.

---

## Terms used

- **Architecture decision dossier**: A collected record of all major architectural decisions for a system, including criteria, rationale, dial positions, and accepted risks. The binder, not the diagram.
- **Coherence map**: An explicit mapping of how decisions reinforce or create tension with each other, used to identify local optima that fight globally.
- **Decision dependency graph**: A directed graph showing which architectural decisions constrain which others, used to determine the correct sequencing order.
- **Evolutionary architecture**: An architecture designed to respond to change at the rate the business requires, achieved by specifying fitness functions over structural properties rather than locking in a final topology.
- **Fitness function**: An automated or semi-automated check that verifies a specific architectural property is still holding (e.g., no cross-module imports, P99 latency under threshold, no cross-tenant queries possible).
- **Load-bearing wall**: A decision that is both hard to reverse and constrains many downstream decisions. Requires the most deliberation before committing.
- **Reversibility-ordered roadmap**: A three-tier classification of decisions into: commit now (hard to undo), make now with a checkpoint, and defer explicitly. Replaces a flat project plan with a risk-calibrated sequence.
- **Steelman**: The strongest possible form of an opposing argument. Useful in design reviews to force honest engagement with dissent rather than dismissing weaker versions of objections.
- **Tracked debt**: A named architectural shortcut with a written trigger condition for repayment and an estimated repayment cost. Distinguished from hidden debt, which has no trigger and is forgotten.
- **Trigger condition**: A specific, measurable signal that would cause a deferred decision to be made or a tracked debt item to be repaid. What turns "we'll deal with it later" into a real commitment.

---

## Going deeper

The best written treatment of evolutionary architecture as a discipline is *Building Evolutionary Architectures* by Ford, Parsons, and Kua — it develops the fitness function idea far beyond what's sketched here and gives patterns for maintaining architectural properties under continuous delivery. For the communication side of architecture reviews, the best practice is to attend as many real reviews as possible, both as presenter and as reviewer; the adversarial dynamic is something you have to feel, not read about.

The ADR format used in L5 remains the right unit of record. Over time, your dossier becomes your ADR log. When decisions are revisited, you don't rewrite the old ADR — you write a new one that supersedes it, keeping the full reasoning history intact. Six months from now, that history will be worth more than any diagram.

This is the end of the curriculum. Every prior rung — fit over best, criteria extraction, head-to-head comparison, reversibility calibration, the ship-vs-harden dial, coupling and Conway, consistency and delivery guarantees, build/buy and migration — was preparation for this: being the person in the room who can make the whole case, own every tradeoff, and know exactly what would change their mind.
