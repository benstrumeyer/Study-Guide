# Time, Clocks, and Ordering

> **"The later timestamp wins" is the line of code that loses customer data without ever throwing an error.**

**Tier:** Intermediate  ·  **Lesson handle:** A two-node concurrent-write scenario traced twice — once under physical-timestamp last-write-wins (showing data loss under clock skew) and once under vector clocks (showing conflict detection) — with values written at each step.

---

## Intuition

Picture two historians — call them Alice in London and Bob in Tokyo — each reconstructing the timeline of an eighteenth-century correspondence between two noblemen. Alice has one trunk of letters, Bob has another. They work independently, then meet to assemble the master timeline.

Here is the wrinkle: both historians use their own wristwatches to timestamp discoveries. Alice's watch runs two minutes fast. Bob's runs thirty seconds slow. Neither knows. When they compare notes, a letter Alice found at "3:02 PM" and a letter Bob found at "3:00 PM" appear to have arrived in that order — Alice's letter first, Bob's second. But look at the content: Bob's letter is a reply to Alice's. Bob's letter cannot possibly have been written before Alice's. The timestamps lied.

This is not a hypothetical embarrassment. It is the situation every distributed system is in, all the time. Every machine in your cluster has its own physical clock. Those clocks drift. The protocol that corrects them — NTP — introduces its own distortions, including jumps backward in time. When two machines each stamp an event with their local clock and then you compare those stamps, you are Alice and Bob squinting at slightly-wrong watches.

The disaster comes when "whose clock stamp is bigger" is the rule you use to decide whose write survives. You have now built a data-loss machine that operates silently and ships no errors.

The fix is not a better clock. The fix is to stop using clocks to answer the question "which event came first" and instead track *causality* directly. That is what Lamport clocks and vector clocks do.

---

## What's actually happening

### Physical clocks drift, and NTP makes it worse in unexpected ways

Every CPU has an oscillator — a tiny crystal vibrating at a designed frequency. "Designed" is doing a lot of work there. Two CPUs made to the same specification will vibrate at slightly different rates. Over minutes and hours, those tiny rate differences accumulate into measurable offsets. This is clock drift, and it is unavoidable in hardware.

NTP (Network Time Protocol) is the standard mechanism for correcting this drift. A machine sends a query to a time server, observes the round-trip time, estimates the server's true time, and adjusts its local clock. NTP is remarkably effective: it typically keeps a well-connected machine within a handful of milliseconds of UTC on a local network, and within tens of milliseconds over the internet.

But "within tens of milliseconds" is not "identical." Two machines in your data center can disagree by one to tens of milliseconds even with NTP running continuously. When a write takes a few hundred microseconds and you are comparing timestamps to order those writes, a ten-millisecond disagreement is enormous.

Worse, when NTP discovers that a machine has drifted ahead, it corrects by either slewing (gradually slowing the clock) or stepping (jumping it backward). Slewing is gentle but slow. Stepping is fast but produces a discontinuity: your machine's clock reads 12:00:00.500, and a moment later it reads 12:00:00.200. Time went backward. Any timestamp taken between those two moments is now suspect. Code that subtracts one timestamp from another to get an elapsed time can produce a negative duration. Code that compares timestamps to order writes will now claim an event happened earlier than it did.

Google's TrueTime (used in Spanner) gives each timestamp not as a point but as an interval — a range of uncertainty — and Spanner waits out that uncertainty before committing, making it safe to compare physical timestamps. That infrastructure costs a great deal to build and operate. Most systems do not have it. Most systems have NTP, which is good but not good enough to make physical timestamps a reliable ordering tool across nodes.

### The happened-before relation

Leslie Lamport's 1978 paper "Time, Clocks, and the Ordering of Events in a Distributed System" is one of the most important papers in computer science. Its central contribution is a definition so simple it fits in two sentences:

Event A *happened-before* event B (written A → B) if any of the following is true:

1. A and B occur on the same node, and A occurs before B on that node.
2. A is the sending of a message and B is the receipt of that same message.
3. There exists some event C such that A → C and C → B (transitivity).

That's the whole definition. No clocks. No timestamps. Just causality: A happened-before B if A could possibly have influenced B.

This is a *partial order*, not a total order. Not every pair of events is comparable. If A → B, they are comparable. If B → A, they are comparable in the reverse direction. But if neither A → B nor B → A, the events are *concurrent*: neither could have influenced the other. They might have happened at the same wall-clock instant, or one might have happened before the other in physical time — we genuinely cannot tell, and more importantly, it does not matter, because no information flowed between them.

Here is the thing the wall clock hides: it forces every pair of events to be comparable. A timestamp is a total order. It says "this one was first, full stop." But the real world only guarantees a partial order. When you use a total order (timestamps) to represent a partial order (causality), you are adding information that was never there. And often the information you add is wrong.

### Concurrency is not a bug — it is a fact

Concurrency, in the happened-before sense, is not an error condition. It is the normal state of a distributed system. Two clients on opposite sides of the world both write to their nearest replica at the same instant. Neither write could possibly have known about the other. They are concurrent. The system now has two conflicting writes, neither of which is wrong from a causality standpoint, and it must do something with them.

What it does with them is the entire question of conflict resolution. The happened-before relation tells you when you have a conflict. It does not tell you how to resolve it. Different systems make different choices, with different tradeoffs. Understanding the happened-before relation is the prerequisite to understanding all of those choices.

### Lamport logical clocks: capturing causality without hardware

Lamport's solution to tracking happened-before without physical clocks is beautifully simple. Each node maintains an integer counter, called a Lamport clock or logical clock. The rules are:

- **On any local event:** increment the counter by 1.
- **On sending a message:** increment the counter by 1, then include the current value in the message.
- **On receiving a message:** set the local counter to `max(local_counter, received_counter) + 1`.

That is the entire algorithm. There is no synchronization, no coordination, no wall clock. Just integer arithmetic.

The key property this gives you: if A → B, then L(A) < L(B). If A happened-before B, A's Lamport timestamp is strictly less than B's.

This is genuinely useful. If you see two events where one has a much larger Lamport clock value, you have evidence that the larger one came later in the causal chain.

But here is the limitation — and it is critical: the converse is not true. L(A) < L(B) does not imply A → B. Two concurrent events can have any relationship between their Lamport values. Event A might have Lamport value 5 and event B might have Lamport value 3, and they might be perfectly concurrent. The small Lamport value doesn't mean B happened first; it means B's node had only done 3 events before B, which tells you nothing about B's relationship to A.

This means Lamport clocks can tell you "A definitely happened before B" (when L(A) < L(B) and you have additional structural knowledge), but they *cannot* tell you "A and B are concurrent." Concurrency is invisible to Lamport clocks. If you try to use Lamport clocks to detect conflicts, you will miss some.

Think of Lamport clocks as a one-way mirror: you can use them to detect some orderings, but you cannot see concurrency through them.

### Vector clocks: making concurrency visible

Vector clocks fix this blind spot. Instead of one integer per node, each node maintains a *vector* of integers — one entry per node in the system. Node i's vector clock is written `[v0, v1, v2, ...]` where `vi` is node i's current count.

The rules:

- **On any local event on node i:** increment `V[i]` by 1.
- **On sending a message from node i:** increment `V[i]` by 1, then include the entire vector in the message.
- **On receiving a message at node j with piggybacked vector W:** for each position k, set `V[k] = max(V[k], W[k])`, then increment `V[j]` by 1.

Now, to compare two events with vector timestamps VA and VB:

- **VA < VB** (VA happened-before VB): every element of VA is ≤ the corresponding element of VB, and at least one element is strictly less.
- **VB < VA** (VB happened-before VA): the reverse.
- **VA and VB are concurrent**: neither VA ≤ VB nor VB ≤ VA. There exists some position where VA is larger, and some position where VB is larger.

This is the key advance: vector clocks can detect concurrency precisely. If two events are concurrent, their vector timestamps will be *incomparable* — neither dominates the other element-wise. If one happened before the other, its vector will be dominated by the other's.

This is the information you need to build a system that does not silently discard data. When you detect that two writes are concurrent, you know you have a conflict. You can surface it, store both versions, apply a merge function, or use some other policy. What you *cannot* do — honestly — is pretend the conflict didn't happen.

### Last-write-wins: a choice with a cost

Last-write-wins (LWW) is the most common conflict resolution strategy in distributed systems, for the simplest possible reason: it is easy to implement. Keep the write with the higher timestamp (or the higher Lamport clock value, or whichever tie-breaking rule you pick), discard the other. Done.

The cost is that you have just silently deleted a write. The client that "lost" the race received no error. Their write appeared to succeed. From their perspective, they made a change and it vanished. From the system's perspective, everything is fine.

Whether this cost is acceptable depends entirely on what the data means.

**LWW is acceptable when:**

- The data is a cache of derived values that can be recomputed. Losing an update just means a slightly stale cache entry, which gets corrected on the next write or read.
- The business semantics truly are "last edit wins." A user editing their profile picture: if they change it twice rapidly, keeping the second change and discarding the first is exactly right.
- The write is idempotent in the application domain: writing the same value multiple times is the same as writing it once, and losing one of several concurrent writes that all carry the same value is harmless.

**LWW is catastrophic when:**

- The value is a counter. Two nodes increment a counter concurrently. Under LWW, one increment is lost. Your inventory count is now wrong by one, forever, silently.
- The value is a set. Node A adds item X, node B adds item Y, both concurrently. LWW keeps one of the two writes and loses the other. Your set is now missing an element, silently.
- The value is money. A transfer on node A and a different transfer on node B happen concurrently. LWW discards one. One of your customers' transactions just evaporated.

The general pattern: LWW is dangerous whenever concurrent writes are *additive* rather than *substitutive*. If writes replace a value, LWW's choice between them may be fine. If writes modify a shared aggregate, LWW corrupts the aggregate.

### CRDTs: making concurrency safe by design

The alternative to resolving conflicts by picking a winner is designing your data structure so that concurrent writes can always be merged without loss. This is the domain of CRDTs — conflict-free replicated data types.

A CRDT is a data structure with a mathematically defined merge operation that is commutative (order of merging doesn't matter), associative (grouping of merges doesn't matter), and idempotent (merging with yourself doesn't change the result). These properties together guarantee that no matter what order updates arrive in, no matter how many times they are delivered, all replicas will converge to the same value.

For example: a grow-only counter (G-counter) tracks a separate counter per node and computes the total as their sum. Node A increments its entry; node B increments its entry; merge them and both increments are preserved. A G-set is similar for set additions. More complex CRDTs handle deletions, last-write-wins registers (but with vector clocks to ensure the "last" is causal, not just a timestamp), and richer types.

CRDTs are not free. They add implementation complexity, constrain what operations you can support (some operations are simply not expressible as CRDTs without semantic compromise), and can carry higher storage overhead due to the metadata needed for merging. But when your data falls into the "concurrent writes must both survive" category, CRDTs are the principled tool. The alternative — acknowledging conflicts and surfacing them to application code for manual resolution — is also valid, but harder for users to reason about.

This lesson does not go deep on CRDTs. The point is to know that LWW is a *choice*, not an inevitability, and that the choice has alternatives.

---

## The workflow (copy this)

When you are reasoning about ordering and conflict in a distributed system, follow this sequence:

1. **Ask: do I need to order events across nodes?** If all reads and writes go to a single node, physical time is fine (or at least consistent). If multiple nodes accept writes, physical time is unreliable.

2. **Ask: is causal ordering enough, or do I need to detect concurrency?** If you only need to ensure that causally related events are applied in causal order (X was sent before Y, so Y's effects should see X), Lamport clocks are sufficient. If you need to *detect* when two events are concurrent (to decide how to resolve a conflict), you need vector clocks.

3. **Draw the event diagram before writing any code.** List the nodes. List the events in the order they happen on each node. Draw arrows for every message send/receive pair. This is your ground truth. It shows you exactly which events are concurrent.

4. **Trace the clock values.** Apply the Lamport rules or vector clock rules step by step through your diagram. Do not do this in your head for non-trivial scenarios; you will make mistakes.

5. **Identify the concurrent writes.** Under vector clocks, these are the pairs where neither vector dominates. These are your conflicts.

6. **Choose a resolution strategy explicitly.** Do not let the resolution be "whatever happens to happen." Pick LWW (and document the data loss it accepts), CRDTs (and design your data type accordingly), merge functions (application-specific), or multi-version storage (surface conflicts to the caller). Justify your choice against the data's semantics.

7. **Never order cross-node events by wall clock alone.** This rule has no exceptions in a system where clock skew can exceed your write latency.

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
The tell: you have code that does `if event_a.timestamp < event_b.timestamp: apply_a_first()` across events that came from different nodes.
Fix: Use happened-before to determine order. If events are concurrent, there is no causal order to respect — choose a resolution strategy explicitly rather than using timestamp as a proxy.

**Pitfall 2: Assuming NTP makes clocks identical**
The tell: you say "we run NTP so our clocks are in sync" as justification for timestamp-based ordering. Or you write a distributed lock that uses wall-clock lease expiry without accounting for skew.
Fix: NTP reduces drift, but does not eliminate it. Budget for skew in any design that uses physical timestamps. For distributed locks, use fencing tokens (monotonically increasing numbers from the lock service) rather than relying on clock agreement.

**Pitfall 3: Using Lamport clocks to detect concurrent writes**
The tell: you check "if L(A) != L(B), they're ordered; otherwise they might be concurrent" — or you assume that comparing Lamport values tells you whether a conflict exists.
Fix: Lamport clocks only establish the one-way implication: A → B implies L(A) < L(B). The converse is false. Two concurrent events can have any Lamport relationship. If you need to detect concurrency, you need vector clocks.

**Pitfall 4: Vector clocks that grow unbounded with node churn**
The tell: you add new nodes to the cluster (auto-scaling, rolling deploys, node recovery with new IDs) and your vector clocks grow without bound because they track every node that ever existed.
Fix: Prune vector clock entries for nodes that no longer exist. Use a garbage collection scheme keyed to global checkpoints. Some systems use dotted version vectors or hybrid approaches to bound the size. Understand your node identity scheme — reusing IDs on restart versus assigning fresh IDs on each boot has very different implications for vector clock maintenance.

**Pitfall 5: Ignoring clock skew in distributed locks**
The tell: a distributed lock implementation where the lock expires at `acquire_time + lease_duration` using the holder's local clock, and the lock service uses its own clock for expiry.
Fix: A lock held by a node whose clock is behind will appear to expire before the holder thinks it has. Another node can acquire the lock while the first holder still believes it holds it. Defend against this with fencing tokens: the lock service issues a monotonically increasing token on each acquisition. Any operation that requires lock protection must present the token to the storage system, which rejects operations carrying a token lower than the highest it has seen. This makes expiry mismatches survivable.

**Pitfall 6: Applying LWW to data that cannot tolerate loss**
The tell: your system uses LWW (or "last one to write wins") for a quantity that is incrementally modified: a counter, an account balance, a shopping cart, a set of permissions, a list of tags.
Fix: Audit every piece of data for whether it is substitutive (writes replace the previous value) or additive (writes modify a shared aggregate). Substitutive data can survive LWW. Additive data requires either coordination (serialize the writes through one node) or a merge-safe data structure (CRDT or domain merge function). Defaulting to LWW for all data is an implicit decision to accept silent data corruption on additive writes.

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

## Going deeper

**Read:**
The original Lamport (1978) paper "Time, Clocks, and the Ordering of Events in a Distributed System" is genuinely readable for a foundational paper — the section on logical clocks takes about twenty minutes and is worth every one of them. For vector clocks, the concepts are covered well in the Dynamo paper (Amazon, 2007), which also gives a real-world account of why they used vector clocks and what operational problems arose (hint: the unbounded growth pitfall above is not hypothetical). The original Fidge (1988) and Mattern (1989) papers independently formalized vector clocks if you want the formal proofs.

**Practice:**
Implement the two-node trace from this lesson's artifact by hand with three nodes instead of two. Add a third node C that receives a message from A (establishing A → C) and then writes concurrently with B. Trace the vector clocks and identify which pairs of events are concurrent and which are causally ordered. Then deliberately introduce clock skew into the physical-timestamp trace (give C a clock running 15ms slow) and watch which ordering decisions change.

Implement a simple in-memory key-value store in whatever language you work in. Start with LWW using `System.currentTimeMillis()` or equivalent. Then add vector clocks: each value is stored as `(value, vector_clock)`, and writes detect conflicts when the incoming vector is incomparable to the stored one. Notice what your API must return when a conflict is detected — this is where the design tension becomes concrete.

**Bridge to Rung 7:**
You have now seen that wall-clock order is unreliable, that causality is what actually matters, and that "concurrent" is a real state a system must handle rather than a rare edge case. Rung 7 takes this further: it asks not just "what happened first" but "what is a client *allowed to see* when they read." Consistency models are exactly the formal vocabulary for that question. A linearizable system promises that every read sees the most recent write — which implicitly requires solving the ordering problem you just studied. An eventually consistent system explicitly permits stale reads — which means it is allowed to let a client see an older value even though a newer one has been committed. The spectrum from linearizable to eventual is, at its core, a spectrum of how stale and out-of-order a read may be, and the price you pay for each position on that spectrum is measured in latency, availability, and operational complexity. Every concept from this lesson — concurrency, causality, conflict — reappears in Rung 7 as part of what each consistency model either prevents or permits.
