# Composing a Distributed System Honestly

> **A system can be locally sensible in every component and globally incoherent**: when the network finds the seam between two incompatible assumptions, it doesn't warn you first.

**Tier:** Master  ·  **Lesson handle:** An end-to-end distributed design dossier: per-data-class consistency table, delivery/idempotency per critical write, failure-handling defaults, per-subsystem CAP/PACELC/topology, where consensus is used and its cost, and a 3–4 paragraph plain-English defense of guarantees made and refused.

---

## Intuition

Picture a mid-rise building constructed by three contractors who each did excellent work, never spoke to each other, and each assumed the others would adapt to their choices.

The foundation engineer poured a slab for a steel-frame building. The plumbing contractor designed for a concrete-core layout. The electrician ran conduit along load-bearing walls that were supposed to be hollow service chases. Every drawing is internally consistent. Every material is code-compliant. Every weld is clean. The building passes inspection floor by floor because inspectors only look at one trade at a time.

The first severe rainstorm arrives. The roof expansion joints, which were designed for the concrete layout, don't align with the steel frame's flex points. Water finds the gap. It follows a conduit into a load-bearing wall and pools against a junction box. A breaker trips on the fourth floor. The fourth-floor server rack loses power. The process that was mid-write on an uncommitted transaction hangs. The client times out, retries, and the retry hits the replica on the fifth floor — which is still on the old leader's state from before the leadership transfer that happened when the fourth-floor node went silent.

You didn't have a plumbing problem. You didn't have an electrical problem. You didn't have a structural problem. You had an integration problem that only became visible under load in adverse conditions.

Distributed systems fail exactly this way. Individual pieces — the caching layer, the message queue, the payment service, the consensus cluster — each built correctly according to their own spec. But the payment service speaks to the cache with an assumption of linearizability that the cache doesn't actually provide. The message queue delivers at-least-once to a downstream handler that was never built for idempotency. The consensus cluster sits behind a load balancer that, during a partition, routes some clients to the minority side. Everything is fine until it isn't, and when it isn't, the failure trace doesn't point at a bug in any one component. It points at the gap between them.

This lesson is about closing those gaps on purpose, before the rain arrives.

---

## What's Actually Happening

### The recurring incoherence patterns

There are a small number of integration mistakes that account for the vast majority of production incidents in distributed systems. Naming them is the first step toward immunity.

**Strong API over an eventually-consistent cache.** Your application exposes an endpoint that promises to return the current balance. Under the hood it reads from a cache that replicates asynchronously from the primary database. The cache's replica lag is normally under 50 milliseconds — negligible for most purposes. But a user deposits money, gets a success response, immediately reloads the page, and sees the old balance. Or worse: a downstream fraud-detection system reads the cached balance to decide whether to approve a charge, and approves a charge the user can't actually cover because the recent withdrawal hasn't propagated yet. You promised a strong guarantee at the API surface. You delivered an eventually-consistent one underneath. The mismatch is invisible in code review and unit tests. It surfaces in production under conditions you didn't anticipate.

**Idempotent write path feeding a non-idempotent downstream.** You built your payment processing endpoint with full idempotency key support. Retries are safe. The client gets exactly-once effect against your service. But your service, on a successful payment, emits an event to a fulfillment system that was written without dedup. When your service retries an internal step and emits the event twice, the fulfillment system ships the order twice. You paid for idempotency in one place and got false safety from it, because the guarantee didn't extend through the full chain.

**CP consensus store behind an AP load balancer serving the partitioned minority.** Your configuration store is a properly replicated consensus cluster — CP, refuses to serve stale reads during a partition. But your load balancer doesn't know about partition topology. During a network split, it happily routes traffic to the minority-side nodes, which are correctly refusing writes but are they correctly refusing reads? If your implementation returns stale configuration values rather than errors during a partial partition, clients on the minority side operate with out-of-date config while believing it's authoritative. You paid for consensus. You didn't get its guarantee at the consumer because the routing layer undermined it.

**Treating the cache as outside the consistency boundary.** Caches are consistency boundaries. Every system that sits in front of your database is a potential source of stale reads, and stale reads under the wrong circumstances produce incorrect decisions. Designers routinely draw the consistency boundary around the database tier and forget the cache entirely, even though clients read almost exclusively from the cache in production.

**Designing for the happy path and treating partition as an edge case.** Network partitions are not exotic. Slow nodes, GC pauses, congested links, and mis-routed traffic produce partition-like effects regularly in any system under real load. A system that was never designed for partition behavior doesn't degrade gracefully — it fails in whatever way its unexamined defaults dictate, usually in the worst possible direction.

### Coherence as a design property

Coherence, in this context, means that the failure handling, delivery semantics, ordering assumptions, consistency model, replication topology, and consensus usage of a system reinforce each other rather than contradict each other. A coherent system's components were designed with awareness of each other's guarantees.

Coherence is not a property you achieve by making everything maximally consistent. Linearizability everywhere would kill your throughput and your availability. It's not a property you achieve by making everything eventually consistent, either — that kills correctness for operations that actually need it. Coherence is achieved by making deliberate, per-data-class decisions, being honest about what you've decided, and ensuring that the components touching each data class share the same assumptions.

### Deciding per data-class

The most powerful move a distributed system designer can make is to stop thinking about consistency as a single global dial and start thinking about it as a per-data-class property.

A data-class is a category of data grouped by its consistency, durability, and availability needs. A well-designed system might have four to eight distinct data classes, each with different requirements:

**Financial ledger data** — account balances, transaction records, anything that can cause overdrafts or double-charges if wrong — needs strong consistency and high durability. You pay for linearizability here. You accept the latency. You build idempotency all the way through the chain. The blast radius of a consistency violation here is a real money loss, a real user harm.

**User session data** — login state, preferences, shopping cart contents — can tolerate stale reads, eventual convergence, and even loss at the margin. If a user adds an item to their cart and it disappears for five seconds, that's annoying. It's not a financial loss. You don't need consensus for this. You don't even need synchronous replication. Read-your-writes as a session guarantee is usually sufficient, achievable cheaply.

**Analytics and telemetry** — event streams, counters, logs — can almost always be at-most-once or at-least-once with approximate aggregates. The cost of a missed event or a double-counted click is negligible. You absolutely do not pay for coordination here.

**Configuration and feature flags** — which data plane nodes pull from a control plane — needs to be correct (you don't want a misconfigured feature flag silently enabling a broken feature) but it changes slowly. A consensus-backed config store with a short TTL cache in front is usually right: strong consistency when the cache misses, cheap reads most of the time.

**Derived / materialized data** — search indexes, recommendation models, aggregated dashboards — is often fine to be eventually consistent with the source of truth, as long as staleness is bounded and visible to users when relevant.

The rule is: pay for coordination only where correctness demands it. Every consistency guarantee you buy beyond what correctness requires is a tax on latency, availability, and operational complexity. The skill is knowing where correctness actually demands it.

### Making the network's hostility a first-class input

Every previous rung in this course has been, in one way or another, about this fact: the network will fail you. Not once as a special event. Regularly, in ways that look like slowness before they look like failure.

A coherent design treats network hostility as a default condition, not an edge case. That means:

**Idempotency is a default, not a patch.** Every write that can be retried must be safe to retry. You design for this from the start. Adding idempotency to a running system is expensive, error-prone, and almost always incomplete. The idempotency key, the durable dedup store, and the atomic check-and-act belong in the first version.

**End-to-end checks are a default, not a luxury.** You don't trust that a message being delivered implies the action was performed. You verify at the endpoints. The payment system doesn't trust the queue's delivery confirmation — it checks whether the downstream actually processed the payment. This is the end-to-end argument: only the communicating endpoints can actually verify the outcome.

**Timeouts, backoff, jitter, retry budgets, and circuit breakers are defaults on every external call.** Not "we should add those." Not "we'll add them when we have time." Default behavior on every dependency, from day one. The thundering herd and the retry storm are both self-inflicted wounds. They happen when client defaults — infinite waits, instant retries, synchronized clocks — collide with a dependency that's struggling.

### Construct ordering deliberately; waive it explicitly

Ordering is expensive. Maintaining a global total order of events across distributed nodes requires coordination. Coordination costs latency and availability. Most data doesn't need total order. Most data needs only partial order — causality within a specific flow, not across all flows simultaneously.

The design question is: where does the ordering contract actually matter for correctness? For a financial ledger, the order in which debits and credits are applied to an account matters. For a stream of telemetry events from many different devices, the order between devices rarely matters — only the order within a device's own stream.

Where ordering matters, you construct it deliberately: Lamport clocks or vector clocks for causality tracking, consensus-backed append-only logs for total order where necessary. Where ordering doesn't matter, you explicitly waive it and document that you've waived it. You don't accidentally waive it by forgetting to think about it.

### Running an incident with the right mental model

When a production distributed system starts misbehaving, the mental model you bring to the incident determines whether you diagnose it correctly or make it worse.

The dead-or-slow problem is almost always present. A node that stopped responding five seconds ago might be dead, or it might be processing a very large request, or it might be in a GC pause, or it might be alive and healthy but partitioned from the rest of the cluster. You cannot determine which without external information (cluster health tooling, separate heartbeat channels, application-level liveness probes). Treating a slow node as dead and initiating failover when it's actually healthy is how split-brain happens. Treating a dead node as slow and waiting for it to recover is how you extend your incident window by twenty minutes.

The retry storm dynamic is always a risk. When a dependency slows down, callers with no circuit breaker pile up retries, which increases load, which slows the dependency further, which triggers more retries. If your retry budgets and circuit breakers are in place, this cascade stops early. If they aren't, you have now turned a slow-dependency incident into a full outage.

Split-brain reasoning must happen before you act, not after. During a partition, if you have two groups of nodes that each believe they are authoritative, and you allow both to accept writes, you have divergent state. When the partition heals, you have a conflict. How does your system resolve it? If the answer is "last-write-wins by wall clock," you will silently discard data. If the answer is "vector clocks and merge," you may get correct behavior. If the answer is "we haven't designed for this," you will have a manual recovery incident. Know the answer before the incident.

### The honesty move

The most underrated practice in distributed systems design is stating out loud, in plain English, which guarantees you make and which you refuse.

This is not just documentation hygiene. It changes how you design, because it forces you to confront your assumptions. "We guarantee that a user will never see a double charge" is a strong statement. Do you actually guarantee that? Do you have idempotency keys all the way through the payment chain? Does your downstream processor have dedup? Do you have an end-to-end reconciliation process? If the answer to any of those is no, you don't actually guarantee it — you merely hope for it. The process of writing the guarantee down and tracing the mechanism that enforces it will find your gaps.

Similarly: "during a partition affecting our primary database cluster, reads to our user-profile service may return stale data for up to thirty seconds." That's honest. That's a real guarantee you can design for and test. It tells your product team what to communicate to users. It tells your downstream consumers not to use user-profile data for real-time fraud decisions.

The guarantees you refuse matter as much as the ones you make. "We do not guarantee that search results reflect writes within any specific time window" is a correct statement about an eventually-consistent search index. Saying it out loud prevents someone from building a feature that assumes otherwise.

### The control plane and data plane distinction

In most large distributed systems, a useful architecture pattern is to separate the control plane — the metadata and coordination layer, usually consensus-backed, small in volume, high in consistency requirement — from the data plane — the high-volume data layer, usually eventually consistent, optimized for throughput and latency.

The control plane is where you run Raft or Paxos. It decides: which node is the leader? What is the current cluster membership? What is the current configuration? It is small, slow-moving, and must be correct.

The data plane is where you serve user traffic. It is large, fast-moving, and can often tolerate approximate consistency. It reads configuration from the control plane periodically and applies it locally.

Confusion between these two planes is a coherence failure. Running consensus-level coordination on the data plane path is expensive and usually unnecessary. Running data-plane-level consistency on decisions that must be control-plane-correct (like leader election) causes split-brain.

---

## The Workflow (copy this)

Use this six-step workflow to produce the design dossier for any non-trivial distributed system. Do it before you build, not after.

**Step 1: Enumerate your data classes.**
List every category of data the system manages. For each, answer: What is the blast radius of a consistency violation here? What is the blast radius of an availability failure here? These two answers together determine how much you should pay for coordination.

**Step 2: Build the per-data-class consistency table.**
For each data class: which consistency model? Which replication topology? What is the acceptable staleness bound? What happens to reads during a partition? What happens to writes during a partition? Fill in every cell. If you can't fill in a cell, you have an unresolved design question — resolve it before moving on.

**Step 3: Map delivery semantics and idempotency per critical write.**
For every write that has real-world consequences if duplicated or lost: what delivery semantic does the transport provide? What idempotency mechanism catches the duplicates? Does the idempotency chain extend all the way through every downstream? A chain that has one non-idempotent link is not idempotent.

**Step 4: Document failure-handling defaults.**
For every external call in the system: what is the timeout? What is the retry policy (max attempts, backoff curve, jitter range)? What is the retry budget as a fraction of total traffic? Is there a circuit breaker, and what are its thresholds? These should be explicit parameters, not implicit defaults inherited from libraries.

**Step 5: Per-subsystem CAP/PACELC position and topology.**
For each subsystem: where does it sit on the availability-consistency axis during a partition? Where does it sit on the latency-consistency axis without one? What is its replication topology — leader/follower, multi-leader, leaderless? What quorum configuration? What is the failover behavior? Does the load balancer respect partition topology?

**Step 6: Consensus placement and cost accounting.**
Where does the system use consensus, and why? What is the write latency added by consensus at those points? What is the availability impact if the consensus cluster loses quorum? Is there a way to isolate consensus to the control plane so the data plane remains available during a consensus cluster degradation?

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
The tell: your service configuration has one consistency level that applies to all reads and all writes. Everything is "strongly consistent" or everything is "eventually consistent."
Fix: enumerate your data classes. Accept that different data in the same system has different requirements. A single global dial is a sign that you haven't done the per-data-class analysis. Pay for strong consistency only where the blast radius of a violation is real. Leave everything else cheap.

**Pitfall 2: Bolting idempotency on after launch**
The tell: the payment system shipped without idempotency keys, and now you're adding them. The retries that existed before the addition were not idempotent. There may be historical duplicates. The downstream systems that didn't need to be idempotent now do.
Fix: design idempotency in from the first version of any write that has real-world consequences. Adding it retroactively is expensive and almost always leaves gaps. The idempotency contract, the dedup storage, and the atomic check-and-act mechanism belong in the initial design.

**Pitfall 3: Coordination everywhere (over-paying)**
The tell: your p99 write latency is high even under light load. You're using synchronous replication or consensus on data that doesn't need it. Your system is over-built for correctness on paths where approximate answers are fine.
Fix: revisit the per-data-class table. Coordination is a tax. If the blast radius of a consistency violation on a data class is "mildly annoying," you are probably over-paying. Session data, telemetry, search indexes, and recommendation data can almost always drop to cheaper consistency without real user impact.

**Pitfall 4: Coordination nowhere (corruption)**
The tell: you've optimized aggressively for availability and throughput. You have no synchronous replication, no consensus, and no idempotency on any path. Under normal conditions, everything is fast and available. Under a partition, multiple nodes accept conflicting writes. On recovery, you have a merge conflict you don't know how to resolve, and some user data is gone.
Fix: run the blast-radius analysis honestly. For data where a consistency violation means real harm — financial data, access control, anything that can't be reconstructed — pay for coordination. The question is never "coordination or no coordination." It is "where does coordination buy enough correctness to justify its cost?"

**Pitfall 5: Ignoring the cache as a consistency boundary**
The tell: your consistency analysis covers only the database tier. You have a cache in front of the database. Clients read almost exclusively from the cache. You have drawn the consistency boundary around the database but the clients never cross it.
Fix: treat every cache as a consistency tier in your design. What is the maximum staleness in the cache? What is the eviction policy? Does a write-through or write-around policy affect your consistency model? Under what conditions can the cache serve data that the database has already superseded? Answer these questions deliberately.

**Pitfall 6: Defending guarantees you can't actually keep**
The tell: your documentation says "strong consistency" but your replication is asynchronous. Your SLA says "no data loss" but you have no synchronous replication and no durable write acknowledgment. When pressed, you can't trace the mechanism that enforces the guarantee.
Fix: trace every guarantee to its mechanism. If the mechanism doesn't exist, the guarantee doesn't exist. Drop the guarantee, implement the mechanism, or accept the gap and communicate it honestly. The most expensive inconsistency in a distributed system is the one between what your documentation promises and what your implementation delivers.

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
