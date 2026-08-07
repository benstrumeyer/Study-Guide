# Time, Clocks, and Ordering

> **"The later timestamp wins" is the line of code that loses customer data without ever throwing an error.**

**Tier:** Intermediate  ·  **Lesson handle:** A two-node concurrent-write scenario traced twice — once under physical-timestamp last-write-wins (showing data loss under clock skew) and once under vector clocks (showing conflict detection) — with values written at each step.

---

## Intuition

Picture two historians — Alice in London and Bob in Tokyo — each reconstructing the timeline of an eighteenth-century correspondence. Alice has one trunk of letters, Bob has another. They work independently, then meet to assemble the master timeline.

The wrinkle: both timestamp discoveries with their own wristwatches. Alice's runs two minutes fast, Bob's thirty seconds slow. Neither knows. A letter Alice found at "3:02 PM" and one Bob found at "3:00 PM" appear to have arrived in that order — but Bob's letter is a *reply* to Alice's. It cannot have been written first. The timestamps lied.

This is the situation every distributed system is in, all the time. Every machine has its own physical clock. Clocks drift. The protocol that corrects them — NTP — introduces its own distortions, including jumps backward in time. When two machines stamp events with their local clocks and you compare the stamps, you are Alice and Bob squinting at slightly-wrong watches.

The disaster comes when "whose clock stamp is bigger" decides whose write survives. You have built a data-loss machine that operates silently and ships no errors.

The fix is not a better clock. The fix is to stop using clocks to answer "which event came first" and instead track *causality* directly. That is what Lamport clocks and vector clocks do.

---

## What's actually happening

### Physical clocks drift, and NTP makes it worse in unexpected ways

Every CPU has an oscillator — a crystal vibrating at a designed frequency. Two CPUs made to the same specification vibrate at slightly different rates, and over hours those differences accumulate into measurable offsets. This is clock drift, and it is unavoidable in hardware.

NTP (Network Time Protocol) corrects drift: a machine queries a time server, observes round-trip time, estimates true time, and adjusts. It is remarkably effective — typically within a few milliseconds of UTC on a local network, tens of milliseconds over the internet.

But "within tens of milliseconds" is not "identical." When a write takes a few hundred microseconds and you compare timestamps to order writes, a ten-millisecond disagreement is enormous.

Worse: when NTP finds a machine drifted ahead, it corrects by *slewing* (gradually slowing the clock) or *stepping* (jumping it backward). Stepping produces a discontinuity: the clock reads 12:00:00.500, and a moment later 12:00:00.200. Time went backward. Elapsed-time subtraction can go negative; timestamp comparison will claim an event happened earlier than it did.

> **Common misconception:** "We run NTP, so our clocks are in sync and timestamps are safe to compare." NTP reduces skew; it does not eliminate it, and its corrections can move a clock backward. Any cross-node design that compares wall-clock timestamps must budget for skew — and skew routinely exceeds write latency.

Google's TrueTime (used in Spanner) gives each timestamp as an *interval* of uncertainty, and Spanner waits out that uncertainty before committing, making physical-timestamp comparison safe. That infrastructure is expensive to build and operate. Most systems have NTP — good, but not good enough to make physical timestamps a reliable cross-node ordering tool.

### The happened-before relation

Leslie Lamport's 1978 paper "Time, Clocks, and the Ordering of Events in a Distributed System" is one of the most important papers in computer science. Its central contribution is a definition that fits in two sentences.

Event A *happened-before* event B (written A → B) if any of the following is true:

1. A and B occur on the same node, and A occurs before B on that node.
2. A is the sending of a message and B is the receipt of that same message.
3. There exists some event C such that A → C and C → B (transitivity).

No clocks. No timestamps. Just causality: A → B if A could possibly have influenced B.

This is a *partial order*, not a total order. If A → B or B → A, the events are comparable. If neither holds, the events are *concurrent*: neither could have influenced the other. One may have happened first in physical time — we genuinely cannot tell, and it does not matter, because no information flowed between them.

Here is what the wall clock hides: a timestamp forces every pair of events to be comparable — a total order. The real world only guarantees a partial order. Using a total order (timestamps) to represent a partial order (causality) adds information that was never there, and often the added information is wrong.

### Concurrency is not a bug — it is a fact

Concurrency, in the happened-before sense, is the normal state of a distributed system, not an error condition. Two clients on opposite sides of the world write to their nearest replicas at the same instant. Neither write could have known about the other. The system now has two conflicting writes, neither of which is wrong from a causality standpoint, and it must do something with them.

What it does is the entire question of conflict resolution. Happened-before tells you *when* you have a conflict; it does not tell you how to resolve it. Understanding the relation is the prerequisite to understanding every resolution choice.

### Lamport logical clocks: capturing causality without hardware

Lamport's solution is beautifully simple. Each node maintains an integer counter — a Lamport clock. The rules:

- **On any local event:** increment the counter by 1.
- **On sending a message:** increment the counter by 1, then include the current value in the message.
- **On receiving a message:** set the local counter to `max(local_counter, received_counter) + 1`.

That is the entire algorithm. No synchronization, no wall clock — just integer arithmetic.

The key property: if A → B, then L(A) < L(B).

But the limitation is critical: **the converse is not true.** L(A) < L(B) does not imply A → B. Event A might have Lamport value 5, event B value 3, and the two be perfectly concurrent — B's small value just means B's node had done fewer events, which says nothing about B's relationship to A.

> **Common misconception:** "Comparing Lamport values tells me whether two events conflict." It cannot. Lamport clocks give a one-way implication only; concurrency is invisible to them. If you use Lamport clocks to detect conflicts, you will miss some.

Think of Lamport clocks as a one-way mirror: they can reveal some orderings, but you cannot see concurrency through them.

### Vector clocks: making concurrency visible

Vector clocks fix this blind spot. Instead of one integer, each node maintains a *vector* of integers — one entry per node. Node i's vector is `[v0, v1, v2, ...]`.

The rules:

- **On any local event on node i:** increment `V[i]` by 1.
- **On sending a message from node i:** increment `V[i]` by 1, then include the entire vector in the message.
- **On receiving a message at node j with piggybacked vector W:** for each position k, set `V[k] = max(V[k], W[k])`, then increment `V[j]` by 1.

To compare two events with vector timestamps VA and VB:

- **VA < VB** (VA happened-before VB): every element of VA is ≤ the corresponding element of VB, and at least one is strictly less.
- **VB < VA**: the reverse.
- **Concurrent**: neither dominates — some position where VA is larger, some where VB is larger.

This is the key advance: vector clocks detect concurrency *precisely*. Concurrent events have incomparable vectors; causally ordered events have one vector dominated by the other.

That is the information you need to avoid silently discarding data. When two writes are concurrent, you know you have a conflict: surface it, store both versions, apply a merge function — anything but pretending it didn't happen.

```mermaid
sequenceDiagram
    participant A as Node A (clock +10ms)
    participant B as Node B (accurate)
    Note over A: writes $120<br/>wall T=1000ms, stamp 1010ms<br/>vector [1,0]
    Note over B: writes $90<br/>wall T=1002ms, stamp 1002ms<br/>vector [0,1]
    Note over A,B: No message flowed between the writes
    A->>B: replicate ($120, stamp 1010, vec [1,0])
    B->>A: replicate ($90, stamp 1002, vec [0,1])
    Note over A,B: LWW: 1010 > 1002 → keep $120, $90 silently lost
    Note over A,B: Vector clocks: [1,0] vs [0,1] incomparable → CONFLICT DETECTED
```

**Same two writes: physical timestamps silently drop one; vector clocks expose the conflict for an explicit decision.**

### Last-write-wins: a choice with a cost

Last-write-wins (LWW) is the most common conflict-resolution strategy because it is the easiest: keep the write with the higher timestamp (or clock value, or tie-break rule), discard the other.

The cost: you silently deleted a write. The losing client received no error — their write appeared to succeed and then vanished. Whether that cost is acceptable depends entirely on what the data means.

**LWW is acceptable when:**

- The data is a cache of derived values that can be recomputed; losing an update means a briefly stale entry.
- The business semantics truly are "last edit wins" — a user changing their profile picture twice rapidly: keeping the second change is exactly right.
- The write is idempotent in the application domain: concurrent writes all carry the same value, so losing one is harmless.

**LWW is catastrophic when:**

- The value is a counter. Two nodes increment concurrently; one increment is lost. Your inventory count is wrong by one, forever, silently.
- The value is a set. Node A adds X, node B adds Y, concurrently. One write is lost; your set is missing an element.
- The value is money. Two concurrent transfers; LWW discards one. A customer's transaction just evaporated.

The general pattern: LWW is dangerous whenever concurrent writes are *additive* rather than *substitutive*. If writes replace a value, picking one may be fine. If writes modify a shared aggregate, LWW corrupts the aggregate.

### CRDTs: making concurrency safe by design

The alternative to picking a winner is designing the data structure so concurrent writes always merge without loss. This is the domain of CRDTs — conflict-free replicated data types.

A CRDT has a mathematically defined merge operation that is commutative (merge order doesn't matter), associative (grouping doesn't matter), and idempotent (merging with yourself changes nothing). Together these guarantee that no matter what order updates arrive in, or how many times they are delivered, all replicas converge to the same value.

Example: a grow-only counter (G-counter) keeps a separate counter per node and sums them. Node A increments its entry, node B increments its own; merge and both increments survive. A G-set does the same for set additions. Richer CRDTs handle deletions and LWW registers (using vector clocks so "last" means causally last, not just a bigger timestamp).

CRDTs are not free: they add implementation complexity, constrain which operations are expressible without semantic compromise, and carry storage overhead for merge metadata. But when concurrent writes must all survive, CRDTs are the principled tool. The alternative — surfacing conflicts to application code for manual resolution — is also valid, but harder for users to reason about.

This lesson does not go deep on CRDTs. The point: LWW is a *choice*, not an inevitability, and the choice has alternatives.

---

## The workflow (copy this)

When reasoning about ordering and conflict in a distributed system:

1. **Ask: do I need to order events across nodes?** If all reads and writes go to a single node, physical time is fine (or at least consistent). If multiple nodes accept writes, physical time is unreliable.

2. **Ask: is causal ordering enough, or do I need to detect concurrency?** If you only need causally related events applied in causal order, Lamport clocks suffice. If you need to *detect* when two events are concurrent (to resolve a conflict), you need vector clocks.

3. **Draw the event diagram before writing any code.** List the nodes, list events in per-node order, draw arrows for every message send/receive pair. This is your ground truth for which events are concurrent.

4. **Trace the clock values.** Apply the Lamport or vector rules step by step through the diagram. Do not do this in your head for non-trivial scenarios.

5. **Identify the concurrent writes.** Under vector clocks, these are the pairs where neither vector dominates. These are your conflicts.

6. **Choose a resolution strategy explicitly.** Pick LWW (and document the data loss it accepts), CRDTs (and design the data type accordingly), merge functions (application-specific), or multi-version storage (surface conflicts to the caller). Justify the choice against the data's semantics.

7. **Never order cross-node events by wall clock alone.** No exceptions in a system where clock skew can exceed write latency.

```mermaid
flowchart TD
    A[Writes on multiple nodes?] -->|No| B[Single node orders everything<br/>physical time is consistent]
    A -->|Yes| C{Need to DETECT<br/>concurrent writes?}
    C -->|No, just causal order| D[Lamport clocks suffice]
    C -->|Yes| E[Vector clocks]
    E --> F{Are concurrent writes<br/>additive or substitutive?}
    F -->|Substitutive| G[LWW acceptable —<br/>document the loss it accepts]
    F -->|Additive| H[CRDT, domain merge function,<br/>or multi-version + surface conflict]
```

**Decision path: which clock mechanism you need, then which resolution strategy the data's semantics can tolerate.**

---

## Produce the artifact

Copy this template and fill it in for any two-node concurrent-write scenario. Tracing it twice — once under LWW with physical timestamps, once under vector clocks — makes the data loss visible.

```
TWO-NODE CONCURRENT WRITE TRACE
================================

Scenario: [describe what's being written, e.g. "user account balance"]
Nodes: Node A, Node B
Initial value: [e.g. balance = $100]

--- PHYSICAL TIMESTAMP TRACE (Last-Write-Wins) ---

Timeline (all times approximate wall-clock, skew = ~X ms):

  Node A wall clock: [e.g. 10ms fast relative to true time]
  Node B wall clock: [e.g. accurate]

  Event 1: Node A writes [value, e.g. balance=$120] at wall time T=1000ms (A's clock: 1010ms)
  Event 2: Node B writes [value, e.g. balance=$90]  at wall time T=1002ms (B's clock: 1002ms)

  [Events 1 and 2 are concurrent — no message passed between them]

LWW resolution:
  A's timestamp: 1010ms
  B's timestamp: 1002ms
  Winner:        Node A (higher timestamp)
  Surviving value: $120
  Discarded value: $90  ← SILENT DATA LOSS

  Error thrown: none
  Client B's write acknowledgment: success (lie)

--- VECTOR CLOCK TRACE ---

Initial vector clocks: A=[0,0], B=[0,0]  (format: [countA, countB])

  Event 1: Node A writes $120
    A increments own counter: A=[1,0]
    Write carries vector: [1,0]

  Event 2: Node B writes $90
    B increments own counter: B=[0,1]
    Write carries vector: [0,1]

  [No message has flowed between A and B — vectors are incomparable]

Conflict detection:
  Write 1 vector: [1,0]
  Write 2 vector: [0,1]
  Comparison:
    Position 0: 1 > 0  (A is ahead here)
    Position 1: 0 < 1  (B is ahead here)
  Neither dominates → CONCURRENT → CONFLICT DETECTED

Resolution options available:
  [ ] LWW with tie-break rule (still loses one write, but at least it's a documented choice)
  [ ] Store both versions, surface conflict to application
  [ ] Apply CRDT merge if data type supports it
  [ ] Apply domain-specific merge function

  Chosen strategy: [fill in]
  Reason: [justify against data semantics]

--- SUMMARY ---

  Under LWW+physical timestamps: one write silently lost, no error, wrong data
  Under vector clocks:            conflict detected, resolution is an explicit choice
```

---

## Pitfalls

**Pitfall 1: Ordering distributed events by timestamp**
The tell: code that does `if event_a.timestamp < event_b.timestamp: apply_a_first()` across events from different nodes.
Fix: Use happened-before to determine order. If events are concurrent, there is no causal order to respect — choose a resolution strategy explicitly rather than using timestamp as a proxy.

**Pitfall 2: Assuming NTP makes clocks identical**
The tell: "we run NTP so our clocks are in sync" as justification for timestamp-based ordering, or a distributed lock using wall-clock lease expiry without accounting for skew.
Fix: NTP reduces drift but does not eliminate it. Budget for skew in any design using physical timestamps. For distributed locks, use fencing tokens (monotonically increasing numbers from the lock service) rather than relying on clock agreement.

**Pitfall 3: Using Lamport clocks to detect concurrent writes**
The tell: assuming that comparing Lamport values tells you whether a conflict exists.
Fix: Lamport clocks only establish the one-way implication A → B implies L(A) < L(B). The converse is false — concurrent events can have any Lamport relationship. Detecting concurrency requires vector clocks.

**Pitfall 4: Vector clocks that grow unbounded with node churn**
The tell: adding nodes (auto-scaling, rolling deploys, recovery with new IDs) makes vector clocks grow without bound because they track every node that ever existed.
Fix: Prune entries for nodes that no longer exist, using garbage collection keyed to global checkpoints. Some systems use dotted version vectors or hybrid approaches to bound size. Understand your node identity scheme — reusing IDs on restart versus fresh IDs per boot has very different implications for vector clock maintenance.

**Pitfall 5: Ignoring clock skew in distributed locks**
The tell: a lock that expires at `acquire_time + lease_duration` using the holder's local clock, while the lock service uses its own clock for expiry.
Fix: A holder whose clock runs behind will appear to expire before it thinks it has, letting another node acquire the lock while the first still believes it holds it. Defend with fencing tokens: the lock service issues a monotonically increasing token per acquisition, and the storage system rejects any operation carrying a token lower than the highest it has seen. Expiry mismatches become survivable.

**Pitfall 6: Applying LWW to data that cannot tolerate loss**
The tell: LWW used for a quantity that is incrementally modified — a counter, an account balance, a shopping cart, a set of permissions, a list of tags.
Fix: Audit every piece of data for whether it is substitutive (writes replace the value) or additive (writes modify a shared aggregate). Substitutive data can survive LWW. Additive data requires coordination (serialize writes through one node) or a merge-safe structure (CRDT or domain merge function). Defaulting to LWW everywhere is an implicit decision to accept silent corruption on additive writes.

---

## Terms used

- **Physical clock** — a machine's wall-clock time, driven by a hardware oscillator; unreliable for ordering events across machines because it drifts and can jump under NTP correction.

- **Clock drift** — the gradual divergence of two physical clocks running at slightly different rates; unavoidable in hardware, accumulates over time into measurable offset.

- **Clock skew** — the instantaneous difference between two machines' clocks at a given moment; the snapshot of how wrong one clock is relative to another right now.

- **NTP (Network Time Protocol)** — the protocol that queries time servers and adjusts local clocks; reduces drift to milliseconds on a LAN but does not eliminate it, and can introduce backward jumps.

- **Happened-before relation** — a partial order (written A → B) defined by: A and B are on the same node and A precedes B, or A is a message send and B is its receipt, or transitivity applies; the basis of causality in distributed systems.

- **Concurrent events** — two events where neither happened-before the other; neither could have influenced the other, and the wall clock cannot distinguish them from sequentially ordered events.

- **Lamport logical clock** — an integer counter maintained per node, incremented on each local event and set to `max(local, received) + 1` on message receipt; A → B implies L(A) < L(B), but the converse is false — Lamport clocks cannot detect concurrency.

- **Vector clock** — a per-node array of counters maintained such that the full vector is carried on every message; two events are concurrent exactly when their vectors are incomparable element-wise (neither dominates the other); detects conflicts that Lamport clocks miss.

- **Last-write-wins (LWW)** — a conflict-resolution rule that retains the write with the latest timestamp (or highest clock value) and silently discards concurrent ones; risks data loss when writes are additive rather than substitutive.

- **CRDT (conflict-free replicated data type)** — a data structure with a merge operation that is commutative, associative, and idempotent, guaranteeing that concurrent updates from all replicas converge to the same value without losing any update.

- **Causality** — the cause-and-effect ordering of events: if A could have caused B, causality requires that any correct system apply A's effects before B's, regardless of wall-clock order.

---

## Check yourself

1. State the three clauses of the happened-before relation. Why does it define a partial order rather than a total order?
2. Lamport clocks guarantee that A → B implies L(A) < L(B). Why can't you use L(A) < L(B) to conclude A → B — and what does that make Lamport clocks useless for?
3. Walk through the vector clock receive rule. Given writes with vectors [2,0] and [1,1], are they ordered or concurrent?
4. Give one data type where LWW is a safe resolution strategy and one where it silently corrupts data. What single property separates them?
5. How does a fencing token protect a distributed lock against clock skew that a lease expiry time alone cannot?

<details><summary>Answers</summary>

1. (a) Same node, A precedes B; (b) A is a message send and B is that message's receipt; (c) transitivity through some C. It is a partial order because some pairs satisfy none of the clauses in either direction — those pairs are concurrent and simply not comparable.
2. The Lamport value only reflects how many events a node has locally counted; two concurrent events can carry any pair of values. The converse fails, so Lamport clocks cannot *detect* concurrency — you cannot use them to find conflicts.
3. On receive, take the element-wise max of local and piggybacked vectors, then increment your own entry. [2,0] vs [1,1]: position 0 has 2 > 1, position 1 has 0 < 1 — neither dominates, so the writes are concurrent (a conflict).
4. Safe: a substitutive value such as a profile picture, where the newest edit should genuinely replace the old. Corrupting: an additive value such as a counter, set, or balance, where each concurrent write must survive. The dividing property is substitutive vs additive writes.
5. The lock service issues a monotonically increasing token on each acquisition, and the storage system rejects operations with a token lower than the highest seen. Even if a stale holder still believes it owns the lock (because its clock runs slow), its old token is rejected — correctness no longer depends on the clocks agreeing.

</details>

---

## Going deeper

**Read:**
The original Lamport (1978) paper "Time, Clocks, and the Ordering of Events in a Distributed System" is genuinely readable for a foundational paper — the section on logical clocks takes about twenty minutes and is worth every one of them. For vector clocks, the concepts are covered well in the Dynamo paper (Amazon, 2007), which also gives a real-world account of why they used vector clocks and what operational problems arose (hint: the unbounded growth pitfall above is not hypothetical). The original Fidge (1988) and Mattern (1989) papers independently formalized vector clocks if you want the formal proofs.

**Practice:**
Redo the two-node trace from this lesson's artifact with three nodes. Add a node C that receives a message from A (establishing A → C) and then writes concurrently with B. Trace the vector clocks and identify which event pairs are concurrent and which are causally ordered. Then introduce clock skew into the physical-timestamp trace (give C a clock running 15ms slow) and watch which ordering decisions change.

Implement a simple in-memory key-value store in whatever language you work in. Start with LWW using `System.currentTimeMillis()` or equivalent. Then add vector clocks: each value is stored as `(value, vector_clock)`, and writes detect conflicts when the incoming vector is incomparable to the stored one. Notice what your API must return when a conflict is detected — this is where the design tension becomes concrete.

**Bridge to Rung 7:**
You have now seen that wall-clock order is unreliable, that causality is what matters, and that "concurrent" is a real state a system must handle. Rung 7 asks not just "what happened first" but "what is a client *allowed to see* when they read." Consistency models are the formal vocabulary for that question. A linearizable system promises every read sees the most recent write — which implicitly requires solving the ordering problem you just studied. An eventually consistent system explicitly permits stale reads. The spectrum from linearizable to eventual is, at its core, a spectrum of how stale and out-of-order a read may be, and the price for each position is measured in latency, availability, and operational complexity. Every concept from this lesson — concurrency, causality, conflict — reappears in Rung 7 as part of what each consistency model prevents or permits.

---

## TL;DR

- Physical clocks drift; NTP narrows skew to milliseconds but never to zero, and its corrections can jump a clock backward.
- Cross-node clock skew routinely exceeds write latency, so wall-clock timestamps are unreliable for ordering events across nodes.
- Happened-before (Lamport 1978) defines order by causality alone: same-node sequence, message send→receive, transitivity. It is a partial order — some event pairs are concurrent.
- Lamport clocks: A → B implies L(A) < L(B), but the converse is false — they cannot detect concurrency.
- Vector clocks: concurrent events have incomparable vectors, so conflicts become detectable instead of invisible.
- LWW silently discards one of two concurrent writes with no error — fine for substitutive data (profile picture), catastrophic for additive data (counters, sets, money).
- CRDTs make merges commutative, associative, and idempotent so all concurrent writes survive — at the cost of complexity and metadata.
- Protect distributed locks with fencing tokens, not wall-clock lease expiry.
- Always choose a conflict-resolution strategy explicitly and justify it against the data's semantics.
