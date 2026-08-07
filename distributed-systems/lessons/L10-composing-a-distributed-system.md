# Composing a Distributed System Honestly

> **A system can be locally sensible in every component and globally incoherent**: when the network finds the seam between two incompatible assumptions, it doesn't warn you first.

**Tier:** Master  ·  **Lesson handle:** An end-to-end distributed design dossier: per-data-class consistency table, delivery/idempotency per critical write, failure-handling defaults, per-subsystem CAP/PACELC/topology, where consensus is used and its cost, and a 3–4 paragraph plain-English defense of guarantees made and refused.

---

## Intuition

Picture a mid-rise building constructed by three contractors who each did excellent work, never spoke to each other, and each assumed the others would adapt to their choices.

The foundation engineer poured a slab for a steel-frame building. The plumbing contractor designed for a concrete-core layout. The electrician ran conduit along walls meant to be hollow service chases. Every drawing is internally consistent. Every material is code-compliant. The building passes inspection floor by floor because inspectors only look at one trade at a time.

The first severe rainstorm arrives. The roof expansion joints, designed for the concrete layout, don't align with the steel frame's flex points. Water follows a conduit into a wall and pools against a junction box. A breaker trips on the fourth floor. The server rack there loses power mid-write on an uncommitted transaction. The client times out, retries, and the retry hits the fifth-floor replica — still on the old leader's state from before the leadership transfer that triggered when the fourth-floor node went silent.

You didn't have a plumbing, electrical, or structural problem. You had an integration problem that only became visible under load in adverse conditions.

Distributed systems fail exactly this way. The caching layer, message queue, payment service, consensus cluster — each built correctly to its own spec. But the payment service assumes the cache is linearizable when it isn't. The queue delivers at-least-once to a handler never built for idempotency. The consensus cluster sits behind a load balancer that, during a partition, routes some clients to the minority side. When it fails, the trace doesn't point at a bug in any one component. It points at the gap between them.

This lesson is about closing those gaps on purpose, before the rain arrives.

---

## What's Actually Happening

### The recurring incoherence patterns

A small number of integration mistakes account for most production incidents in distributed systems. Naming them is the first step toward immunity.

**Strong API over an eventually-consistent cache.** Your endpoint promises the current balance but reads from a cache replicating asynchronously from the primary. Replica lag is normally tens of milliseconds — negligible, until a user deposits money, gets a success response, reloads, and sees the old balance. Or worse: a fraud-detection system reads the cached balance and approves a charge the user can't cover because a recent withdrawal hasn't propagated. You promised a strong guarantee at the API surface and delivered an eventually-consistent one underneath — a mismatch invisible in code review and unit tests that surfaces only in production.

**Idempotent write path feeding a non-idempotent downstream.** Your payment endpoint has full idempotency key support — retries are safe, the client gets exactly-once effect against your service. But on success, it emits an event to a fulfillment system written without dedup. When an internal step retries and emits the event twice, the order ships twice. You paid for idempotency in one place and got false safety, because the guarantee didn't extend through the full chain.

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Payment Service<br/>(idempotent)
    participant Q as Queue<br/>(at-least-once)
    participant F as Fulfillment<br/>(no dedup)
    C->>P: charge (idempotency key)
    P->>P: dedup OK — charged once
    P->>Q: emit "paid" event
    P--xQ: internal retry emits again
    Q->>F: "paid" event #1
    Q->>F: "paid" event #2
    F->>F: ships order TWICE
```
**A chain with one non-idempotent link is not idempotent — exactly-once effect must hold end to end.**

**CP consensus store behind a partition-blind load balancer.** Your configuration store is a properly replicated consensus cluster — CP, refuses writes on the minority side during a partition. But your load balancer doesn't know the partition topology and happily routes traffic to minority-side nodes. If those serve stale reads rather than errors, minority-side clients operate on out-of-date config while believing it's authoritative. You paid for consensus; the routing layer undermined the guarantee at the consumer.

**Treating the cache as outside the consistency boundary.** Caches *are* consistency boundaries. Every system in front of your database is a potential source of stale reads, and stale reads under the wrong circumstances produce incorrect decisions. Designers routinely draw the boundary around the database tier and forget the cache — even though clients read almost exclusively from the cache in production.

**Designing for the happy path and treating partition as an edge case.** Partitions are not exotic. Slow nodes, GC pauses, congested links, and mis-routed traffic produce partition-like effects regularly under real load. A system never designed for partition behavior doesn't degrade gracefully — it fails however its unexamined defaults dictate, usually in the worst direction.

### Coherence as a design property

Coherence means the failure handling, delivery semantics, ordering assumptions, consistency model, replication topology, and consensus usage of a system reinforce each other rather than contradict each other. A coherent system's components were designed with awareness of each other's guarantees.

You don't achieve coherence by making everything maximally consistent — linearizability everywhere kills throughput and availability. Nor by making everything eventually consistent — that kills correctness where it's actually needed. Coherence comes from deliberate per-data-class decisions, honesty about what you've decided, and ensuring the components touching each data class share the same assumptions.

### Deciding per data-class

The most powerful move a distributed system designer can make is to stop treating consistency as a single global dial and start treating it as a per-data-class property.

A data-class is a category of data grouped by its consistency, durability, and availability needs. A well-designed system might have four to eight:

**Financial ledger data** — balances, transaction records, anything that can cause overdrafts or double-charges — needs strong consistency and high durability. You pay for linearizability, accept the latency, and build idempotency all the way through the chain. The blast radius of a violation here is real money loss.

**User session data** — login state, preferences, cart contents — tolerates stale reads, eventual convergence, even loss at the margin. A cart item vanishing for five seconds is annoying, not a financial loss. Read-your-writes as a session guarantee is usually sufficient and cheap: no consensus, no synchronous replication.

**Analytics and telemetry** — event streams, counters, logs — can almost always be at-most-once or at-least-once with approximate aggregates. You absolutely do not pay for coordination here.

**Configuration and feature flags** — needs to be correct but changes slowly. A consensus-backed config store with a short-TTL cache in front is usually right: strong consistency on cache miss, cheap reads most of the time.

**Derived / materialized data** — search indexes, recommendation models, dashboards — is fine eventually consistent with the source of truth, as long as staleness is bounded and visible to users when relevant.

The rule: pay for coordination only where correctness demands it. Every guarantee bought beyond what correctness requires is a tax on latency, availability, and operational complexity.

```mermaid
flowchart TD
    A[Data class] --> B{Blast radius of a<br/>consistency violation?}
    B -->|Real harm: money, safety,<br/>access control, unrecoverable| C[Pay for coordination:<br/>linearizable / CP,<br/>sync replication,<br/>idempotency through the chain]
    B -->|Annoying but recoverable| D{Does the user need to<br/>see their own writes?}
    D -->|Yes| E[Session guarantees:<br/>read-your-writes,<br/>async replication]
    D -->|No| F[Eventual consistency:<br/>AP, approximate,<br/>no coordination tax]
    C --> G[Document the guarantee<br/>+ its mechanism]
    E --> G
    F --> H[Document the refused<br/>guarantee explicitly]
```
**Blast radius of a consistency violation — not habit or fear — decides how much coordination each data class pays for.**

> **Common misconception:** "Strong consistency is the safe default — when in doubt, coordinate." Coordination is never free: it costs latency on every write, availability during every partition, and operational complexity forever. Over-coordinating low-stakes data is a real failure mode, not an excess of caution.

### Making the network's hostility a first-class input

Every previous rung has been, one way or another, about this fact: the network will fail you — regularly, and in ways that look like slowness before they look like failure. A coherent design treats network hostility as the default condition:

**Idempotency is a default, not a patch.** Every retriable write must be safe to retry from the first version. Adding idempotency to a running system is expensive, error-prone, and almost always incomplete. The idempotency key, durable dedup store, and atomic check-and-act belong in v1.

**End-to-end checks are a default, not a luxury.** Delivery of a message does not imply the action was performed; verify at the endpoints. The payment system doesn't trust the queue's delivery confirmation — it checks whether the downstream actually processed the payment. This is the end-to-end argument: only the communicating endpoints can verify the outcome.

> **Common misconception:** "Our queue offers exactly-once delivery, so we don't need idempotency." Exactly-once *delivery* over an unreliable network is unachievable — what queues actually offer is at-least-once delivery plus internal dedup, which can still surface duplicates to your handler across retries, redeliveries, and consumer restarts. Exactly-once *effect* comes from at-least-once delivery combined with idempotent handlers, not from the transport alone.

**Timeouts, backoff, jitter, retry budgets, and circuit breakers are defaults on every external call.** Not "we'll add them when we have time" — day one, on every dependency. Thundering herds and retry storms are self-inflicted wounds that happen when client defaults (infinite waits, instant retries, synchronized wake-ups) collide with a struggling dependency.

### Construct ordering deliberately; waive it explicitly

Ordering is expensive: a global total order across nodes requires coordination, which costs latency and availability. Most data needs only partial order — causality within a specific flow, not across all flows.

Ask where the ordering contract actually matters for correctness. For a financial ledger, the order of debits and credits on an account matters. For telemetry from many devices, only the order within each device's own stream matters.

Where ordering matters, construct it deliberately: Lamport or vector clocks for causality tracking, consensus-backed append-only logs where total order is required. Where it doesn't, waive it explicitly and document the waiver. Don't waive it accidentally by forgetting to think about it.

### Running an incident with the right mental model

When a production system misbehaves, the mental model you bring determines whether you diagnose the incident or amplify it.

**Dead-or-slow is almost always present.** A node silent for five seconds might be dead, processing a huge request, in a GC pause, or healthy but partitioned. You cannot tell which without external information (cluster health tooling, separate heartbeat channels, liveness probes). Treating a slow node as dead and failing over is how split-brain happens. Treating a dead node as slow extends your incident by twenty minutes.

**The retry storm dynamic is always a risk.** A slow dependency plus callers with no circuit breaker means retries pile up, load increases, the dependency slows further, more retries fire. With retry budgets and circuit breakers, the cascade stops early; without them, a slow-dependency incident becomes a full outage.

**Split-brain reasoning must happen before you act.** If two groups of nodes each believe they're authoritative and both accept writes, you have divergent state and a conflict on heal. Last-write-wins by wall clock silently discards data; vector clocks and merge may recover correctly; "we haven't designed for this" means a manual recovery incident. Know the answer before the incident.

### The honesty move

The most underrated practice in distributed systems design is stating out loud, in plain English, which guarantees you make and which you refuse.

This isn't documentation hygiene — it changes how you design. "We guarantee a user will never see a double charge" is a strong statement. Do you have idempotency keys all the way through the payment chain? Downstream dedup? End-to-end reconciliation? If any answer is no, you don't guarantee it — you merely hope for it. Writing the guarantee down and tracing its enforcing mechanism finds your gaps.

Similarly: "during a partition affecting our primary database cluster, reads to our user-profile service may return stale data for up to thirty seconds." That's honest, testable, designable-for. It tells the product team what to communicate and tells downstream consumers not to use profile data for real-time fraud decisions.

The guarantees you refuse matter as much as the ones you make. "We do not guarantee that search results reflect writes within any specific time window" is a correct statement about an eventually-consistent index — and saying it out loud prevents someone from building a feature that assumes otherwise.

> **Common misconception:** "If the documentation says the system is strongly consistent, it is." A guarantee exists only if you can trace it to a mechanism that enforces it. Docs promising strong consistency over async replication describe a hope, not a guarantee — and the gap between the two is where production incidents live.

### The control plane and data plane distinction

In most large distributed systems, a useful pattern is to separate the **control plane** — the metadata and coordination layer: consensus-backed, small in volume, high in consistency requirement — from the **data plane** — the high-volume serving layer: optimized for throughput and latency, often eventually consistent.

The control plane runs Raft or Paxos and decides who is the leader, what the cluster membership is, and what the current configuration is. It is small, slow-moving, and must be correct. The data plane serves user traffic, periodically reads configuration from the control plane, and applies it locally.

Confusing the planes is a coherence failure in both directions: consensus-level coordination on the data plane path is expensive and usually unnecessary; data-plane-level consistency on control-plane decisions (like leader election) causes split-brain.

```mermaid
graph TD
    subgraph CP["Control plane — small, consensus-backed, must be correct"]
        E[Consensus cluster<br/>Raft / Paxos] --> LE[Leader election]
        E --> M[Cluster membership]
        E --> CF[Configuration / feature flags]
    end
    subgraph DP["Data plane — high volume, latency-optimized, tolerates staleness"]
        N1[Serving node] --- N2[Serving node] --- N3[Serving node]
    end
    CF -->|periodic pull,<br/>TTL cache,<br/>last-known-good on failure| N1
    CF --> N2
    CF --> N3
    U[User traffic] --> DP
```
**Isolate consensus to the small control plane so the data plane keeps serving (from last-known-good state) even when the consensus cluster degrades.**

---

## The Workflow (copy this)

Use this six-step workflow to produce the design dossier for any non-trivial distributed system. Do it before you build, not after.

**Step 1: Enumerate your data classes.**
List every category of data the system manages. For each: what is the blast radius of a consistency violation? Of an availability failure? These two answers determine how much to pay for coordination.

**Step 2: Build the per-data-class consistency table.**
For each data class: which consistency model? Which replication topology? What staleness bound is acceptable? What happens to reads during a partition? To writes? Fill in every cell — an empty cell is an unresolved design question.

**Step 3: Map delivery semantics and idempotency per critical write.**
For every write with real-world consequences if duplicated or lost: what delivery semantic does the transport provide? What idempotency mechanism catches duplicates? Does the chain extend through every downstream? A chain with one non-idempotent link is not idempotent.

**Step 4: Document failure-handling defaults.**
For every external call: timeout? Retry policy (max attempts, backoff curve, jitter range)? Retry budget as a fraction of traffic? Circuit breaker, and its thresholds? These should be explicit parameters, not implicit library defaults.

**Step 5: Per-subsystem CAP/PACELC position and topology.**
For each subsystem: where does it sit on availability-vs-consistency during a partition, and latency-vs-consistency without one? What replication topology — leader/follower, multi-leader, leaderless? Quorum configuration? Failover behavior? Does the load balancer respect partition topology?

**Step 6: Consensus placement and cost accounting.**
Where does the system use consensus, and why? What write latency does it add? What is the availability impact if quorum is lost? Can consensus be isolated to the control plane so the data plane stays available during a consensus degradation?

After completing these six steps, write the plain-English defense.

---

## Produce the Artifact

The design dossier template. Fill every cell. Leave nothing blank — "TBD" is an unresolved design question that will bite you in production.

```markdown
# Distributed Design Dossier: [System Name]
Date: [Date]  Author: [Name]

---

## 1. Data-Class Consistency Table

| Data Class | Consistency Model | Replication Topology | Acceptable Staleness | Reads During Partition | Writes During Partition | Blast Radius (Consistency Violation) | Blast Radius (Availability Failure) |
|---|---|---|---|---|---|---|---|
| [e.g. Financial ledger] | [e.g. Linearizable] | [e.g. Leader/follower, sync replication] | [e.g. None — must be current] | [e.g. Refuse / return error] | [e.g. Refuse on minority side] | [e.g. Double charge / overdraft] | [e.g. Payment processing down] |
| [e.g. User session] | [e.g. Read-your-writes + eventual] | [e.g. Multi-region async] | [e.g. Up to 5 seconds] | [e.g. Serve stale] | [e.g. Accept, converge later] | [e.g. Stale cart / annoying] | [e.g. Login degraded] |
| [add rows per data class] | | | | | | | |

---

## 2. Per-Critical-Write Delivery & Idempotency

| Write Operation | Transport Delivery Semantic | Client Idempotency Key | Server Dedup Mechanism | Downstream Chain Idempotent? | Notes |
|---|---|---|---|---|---|
| [e.g. Charge payment] | [e.g. At-least-once via queue] | [e.g. UUID v4, client-generated] | [e.g. Unique constraint on idempotency_key in payments DB] | [e.g. Yes — fulfillment service deduplicates on payment_id] | |
| [e.g. Send confirmation email] | [e.g. At-least-once] | [e.g. payment_id] | [e.g. Dedup table with TTL 7 days] | [e.g. Email provider is idempotent on message_id] | |
| [add rows per critical write] | | | | | |

---

## 3. Failure-Handling Defaults

| Dependency | Timeout | Max Retries | Backoff | Jitter | Retry Budget | Circuit Breaker Threshold | Circuit Breaker Recovery |
|---|---|---|---|---|---|---|---|
| [e.g. Payments DB] | [e.g. 2s per call] | [e.g. 3] | [e.g. 100ms * 2^n] | [e.g. ±50ms uniform] | [e.g. 5% of total traffic] | [e.g. >20% error rate in 10s window] | [e.g. Half-open probe every 30s] |
| [e.g. Fraud service] | [e.g. 500ms] | [e.g. 2] | [e.g. 50ms * 2^n] | [e.g. ±25ms] | [e.g. 10%] | [e.g. >30% error rate] | [e.g. Half-open probe every 15s] |
| [add rows per external dependency] | | | | | | | |

---

## 4. Per-Subsystem CAP / PACELC Position & Topology

| Subsystem | CAP Choice (During Partition) | PACELC Choice (Normal Operation) | Replication Topology | Quorum Config (N/R/W) | Failover Behavior | Load Balancer Partition-Aware? |
|---|---|---|---|---|---|---|
| [e.g. Payments DB] | [e.g. CP — refuse minority writes] | [e.g. Consistency over latency — synchronous replication] | [e.g. Leader/follower, 3 replicas] | [e.g. N=3, sync to 2] | [e.g. Manual promotion, 60s window] | [e.g. Yes — health checks exclude minority nodes] |
| [e.g. Session store] | [e.g. AP — serve stale during partition] | [e.g. Latency over consistency] | [e.g. Leaderless, async] | [e.g. N=3, R=1, W=1] | [e.g. Automatic, best-effort] | [e.g. No — any node acceptable] |
| [add rows per subsystem] | | | | | | |

---

## 5. Consensus Usage & Cost

| Consensus Use Case | Algorithm / Implementation | Cluster Size | Write Latency Added | Availability Impact if Quorum Lost | Can Data Plane Degrade Gracefully Without It? |
|---|---|---|---|---|---|
| [e.g. Leader election for payments coordinator] | [e.g. Raft via etcd] | [e.g. 3 nodes] | [e.g. ~5–15ms per coordinated write] | [e.g. Payments writes halt] | [e.g. No — payments require coordinator] |
| [e.g. Feature flag config store] | [e.g. Raft via etcd] | [e.g. 3 nodes] | [e.g. ~5–15ms on config change] | [e.g. New configs can't be pushed; cached config serves traffic] | [e.g. Yes — data plane uses TTL cache, degrades to last-known-good] |
| [add rows per consensus use case] | | | | | |

---

## 6. Plain-English Defense of Guarantees

### Guarantees we make

[Write 2–3 sentences per guarantee, naming the mechanism that enforces it.
Example: "A user will never be charged twice for the same transaction. We enforce this with a client-generated idempotency key on every charge request, a unique constraint on that key in the payments database, and an idempotent payment_id in the downstream fulfillment service. Retries at any layer are safe."]

### Guarantees we refuse

[Write 2–3 sentences per refused guarantee, explaining what the user sees instead.
Example: "We do not guarantee that search results reflect recent writes within any specific time window. The search index replicates asynchronously from the primary store and may lag by seconds to minutes under heavy write load. Search results are best-effort and appropriate for discovery, not for authoritative state."]

### Behavior during a partition

[Write 2–3 sentences describing what happens to each major surface during a partition.
Example: "During a network partition affecting our payments database cluster, write operations to the minority-side nodes will be refused with a 503 response. Read operations to the user-profile service will be served from the async replica and may be stale by up to 30 seconds. The search index will continue serving from its last-known-good state."]

### Incident response notes

[Write 2–3 sentences about how to reason about this system during failure.
Example: "A payment service node that stops responding should be treated as possibly-slow rather than dead for the first 30 seconds; premature failover risks split-brain. Retry storms are bounded by the circuit breaker on the fraud service dependency. If the consensus cluster loses quorum, payments halt — do not attempt to force-promote a minority node."]
```

---

## Pitfalls

**Pitfall 1: A single global consistency setting**
The tell: one consistency level applies to all reads and writes — everything is "strongly consistent" or everything is "eventually consistent."
Fix: enumerate your data classes. Different data in the same system has different requirements; a single global dial means the per-data-class analysis hasn't been done. Pay for strong consistency only where the blast radius of a violation is real.

**Pitfall 2: Bolting idempotency on after launch**
The tell: the payment system shipped without idempotency keys and you're adding them now. Pre-existing retries weren't idempotent, historical duplicates may exist, and downstreams that didn't need dedup now do.
Fix: design idempotency in from the first version of any write with real-world consequences. The idempotency contract, dedup storage, and atomic check-and-act belong in the initial design; retrofits are expensive and almost always leave gaps.

**Pitfall 3: Coordination everywhere (over-paying)**
The tell: p99 write latency is high even under light load, because synchronous replication or consensus sits on data that doesn't need it.
Fix: revisit the per-data-class table. Coordination is a tax; if the blast radius of a violation is "mildly annoying," you're over-paying. Session data, telemetry, search indexes, and recommendation data can almost always drop to cheaper consistency.

**Pitfall 4: Coordination nowhere (corruption)**
The tell: aggressively optimized for availability and throughput — no synchronous replication, no consensus, no idempotency anywhere. Fast and available until a partition; then multiple nodes accept conflicting writes, and on recovery you have an unresolvable merge conflict and lost user data.
Fix: run the blast-radius analysis honestly. For data where a violation means real harm — financial data, access control, anything unreconstructable — pay for coordination. The question is never "coordination or not"; it's "where does coordination buy enough correctness to justify its cost?"

**Pitfall 5: Ignoring the cache as a consistency boundary**
The tell: the consistency analysis covers only the database tier, but clients read almost exclusively from the cache in front of it.
Fix: treat every cache as a consistency tier. What is the maximum staleness? The eviction policy? Does write-through vs write-around change your consistency model? Under what conditions can the cache serve data the database has superseded? Answer deliberately.

**Pitfall 6: Defending guarantees you can't actually keep**
The tell: docs say "strong consistency" but replication is asynchronous; the SLA says "no data loss" but there's no synchronous replication or durable write acknowledgment. When pressed, you can't trace the mechanism.
Fix: trace every guarantee to its mechanism. If the mechanism doesn't exist, the guarantee doesn't exist — drop it, implement it, or communicate the gap honestly. The most expensive inconsistency in a distributed system is the one between what your documentation promises and what your implementation delivers.

---

## Terms Used

- **Data-class** — a category of data grouped by its consistency, durability, and availability needs so coordination is paid for only where required. A well-designed system has a small number of explicit data classes, each with documented requirements.

- **Coordination** — synchronization between nodes (synchronous replication, consensus) that buys stronger guarantees at a latency and availability cost. Every unit of coordination is a deliberate tradeoff, not a default.

- **Coherence (design)** — the property of a system whose failure handling, delivery semantics, ordering, consistency model, replication topology, and consensus usage reinforce rather than contradict each other. The opposite of locally sensible, globally incoherent.

- **End-to-end check** — a verification of the actual outcome at the endpoints rather than trusting that a message being delivered implies an action was performed. The end-to-end argument holds that only the communicating endpoints can truly verify a correctness property.

- **Blast radius** — the scope of damage when a decision or component fails: who is affected, what breaks, how long to recover. Used to calibrate how much to pay for coordination on a given data class.

- **Control plane vs data plane** — the separation between the metadata/coordination layer (often consensus-backed, small volume, high consistency requirement) and the high-volume data layer (optimized for throughput and latency, often eventually consistent). Confusing the two produces either over-coordination on the data plane or under-coordination on the control plane.

- **Incident response** — operating a live system during failure with the right mental model: distinguishing slow from dead, avoiding retry storms, reasoning about split-brain before acting rather than after. The mental model you bring to an incident determines whether you diagnose it correctly or amplify it.

- **Idempotency** — the property that performing an operation once or many times yields the same effect. The durable defense against duplicate delivery; must be designed in from the start and must extend through the entire write chain.

- **Idempotency key** — a unique client-generated identifier sent with every retry of a logical operation so the server can dedup and return the original result.

- **At-least-once** — delivery semantic where a message is never lost but may be delivered more than once. The honest default for reliable messaging; requires idempotency at every consumer.

- **Exactly-once effect** — the achievable outcome where an action happens once even though its message may arrive many times, via at-least-once delivery plus idempotent dedup. Not to be confused with exactly-once delivery, which is not achievable over an unreliable network.

- **Linearizability** — the strongest single-object consistency model: the system behaves as one copy with each operation taking effect at a single instant respecting real-time order. Worth paying for where the blast radius of a violation is real.

- **Eventual consistency** — a model promising only that replicas converge if writes stop. Cheap, available, appropriate for data where bounded staleness is acceptable.

- **CAP theorem** — during a network partition, a system must choose between availability (respond to every request, possibly with stale data) and consistency (only respond when the latest write is visible). A daily design dial, not a one-time choice.

- **PACELC** — the extension of CAP stating that even without a partition, a system trades latency against consistency. Relevant for any system with synchronous replication.

- **Quorum** — a minimum number of nodes that must respond for an operation to count. Combined with N/R/W (replication factor, read quorum, write quorum), determines where a system sits on the availability-consistency spectrum.

- **Consensus** — the problem of getting a group of machines to agree on a single value or an ordered log despite crashes and lost messages. The right tool for the control plane; expensive on the data plane.

- **Split-brain** — a failure where two sides of a partition both act as authoritative, diverging and corrupting on merge. Avoided by CP choices and partition-aware routing; recovered from by knowing your conflict-resolution policy in advance.

- **Circuit breaker** — a pattern that stops calling a clearly-failing dependency for a while (open state), then probes to see if it recovered (half-open), failing fast meanwhile. Prevents retry storms.

- **Retry storm** — a self-amplifying flood of retries that turns a partial outage into a total one. Prevented by retry budgets, circuit breakers, and jitter.

- **Thundering herd** — many clients simultaneously retrying or waking up and overwhelming a resource at the same instant. Prevented by jitter on backoff intervals.

- **Replica lag** — the delay between a write being accepted and a given replica reflecting it. The source of stale reads in asynchronous replication.

- **Happened-before relation** — a partial order where A happened-before B if A could have influenced B. The basis of causality tracking with Lamport clocks and vector clocks.

- **Vector clock** — a per-node array of counters that captures causality and can detect concurrency. The tool for knowing when two writes are concurrent and might conflict.

- **Last-write-wins (LWW)** — a conflict-resolution rule that keeps the write with the latest timestamp and silently discards concurrent ones. Risks data loss under clock skew; know when you're using it.

---

## Check yourself

1. Your payment API has idempotency keys and a dedup table, and it emits a "paid" event to a fulfillment service on success. What single question determines whether the user can still get double-shipped?
2. A consensus-backed CP config store sits behind a standard load balancer during a network partition. What guarantee can silently break at the consumer, and why?
3. What two questions determine how much a given data class should pay for coordination?
4. During an incident, a node has been silent for five seconds. Name the two opposite mistakes you can make about it, and the failure each one causes.
5. What does it mean to "trace a guarantee to its mechanism," and what should you do if the trace fails?

<details><summary>Answers</summary>

1. Is the *entire downstream chain* idempotent? Idempotency at your API only gives exactly-once effect against your service. If an internal retry emits the fulfillment event twice and the fulfillment service has no dedup (e.g., on payment_id), the order ships twice. A chain with one non-idempotent link is not idempotent.
2. The consistency guarantee you paid consensus for. The load balancer doesn't know partition topology, so it routes clients to minority-side nodes; if those serve stale reads instead of errors, clients act on out-of-date config while believing it's authoritative.
3. The blast radius of a consistency violation and the blast radius of an availability failure for that data class. Real harm (money, access control, unreconstructable data) justifies paying the coordination tax; "annoying but recoverable" does not.
4. Treating a slow node as dead → premature failover → risk of split-brain (two authoritative sides accepting writes). Treating a dead node as slow → waiting for recovery → extending the incident window. You can't distinguish the cases without external information (health tooling, heartbeats, liveness probes).
5. For every stated guarantee, name the concrete mechanism that enforces it (e.g., "no double charge" → client idempotency key + unique constraint + downstream dedup + reconciliation). If no mechanism exists, the guarantee doesn't exist: drop the claim, build the mechanism, or communicate the gap honestly.

</details>

---

## TL;DR

- Systems fail at the seams: every component can be locally correct while the composition is incoherent — the failure trace points at the gap between components, not at any one of them.
- Coherence means failure handling, delivery semantics, ordering, consistency, topology, and consensus usage all reinforce each other — achieved by deliberate per-data-class decisions, not a global dial.
- Blast radius decides the budget: pay for coordination (linearizability, sync replication, consensus) only where a consistency violation causes real harm; everything else stays cheap.
- Idempotency, end-to-end checks, timeouts/backoff/jitter/retry budgets/circuit breakers are day-one defaults, not patches — and an idempotency chain with one non-idempotent link is not idempotent.
- Construct ordering only where correctness needs it; waive it explicitly everywhere else.
- Keep consensus in the small control plane; let the data plane serve from last-known-good state when the control plane degrades.
- During incidents: silent nodes are dead-or-slow (you can't tell without external signals), retry storms are self-inflicted, and split-brain resolution must be designed before the partition, not after.
- The honesty move: write down every guarantee you make and refuse, and trace each one to an enforcing mechanism — an untraceable guarantee is a hope, and hopes fail in production.
- The dossier (six tables + plain-English defense) is the artifact: fill every cell before you build; every blank cell is an unresolved design question.

---

## Going Deeper

This is the capstone lesson. There is no rung 11. The pointer here is not upward — it is backward and outward.

**Shore up any weak rung before applying this one.** The design dossier is only as strong as the concepts it draws on. If any of these feel shaky, return to the lesson that covers it:

- Rung 1 — if you still sometimes think "I got an error" means "it didn't happen," go back to the third outcome.
- Rung 3 — if your failure-handling defaults table felt arbitrary rather than principled, go back to timeouts, backoff, and jitter.
- Rung 4 — if you couldn't trace your idempotency chain all the way to every downstream, go back to idempotency keys and exactly-once effect.
- Rung 6 — if you reached for wall-clock timestamps to order events, go back to Lamport clocks and vector clocks.
- Rung 7 — if you defaulted to "eventually consistent" without naming the anomaly a user would see, go back to the consistency model spectrum.
- Rung 8 — if your CAP/PACELC table cells felt uncertain, go back to CAP as a daily dial and replication topologies.
- Rung 9 — if you couldn't explain why odd cluster sizes matter or what FLP implies for your consensus placement, go back to Raft and majority quorums.

**Outward pointers — what this lesson underwrites.**
Every guide in this corpus that touches distributed data assumes you know how to make the choices this lesson formalizes. The design dossier is the artifact that lets you walk into a system design review, an architecture decision record, or a production incident post-mortem and say with precision: here is what we guarantee, here is the mechanism, here is what we refused, and here is why. That's the whole game.

**Practice: produce the dossier for a real system.**
Pick a system you work on or know well. Fill in every cell of the template. If you can't fill in a cell, you've found a design gap. If you fill in a cell and then can't trace a mechanism that enforces it, you've found a promise you're making but not keeping. The exercise of writing the plain-English defense, and then pressure-testing it against a skeptical colleague who asks "but what actually happens during a partition?" — that is the capstone practice. The network will ask that question eventually. Answer it first.
