# CAP as a Daily Dial, and Replication

> **CAP is the most misquoted theorem in engineering**: the version that helps you is narrower, per-request, and you use it every deployment day.

**Tier:** Advanced  ·  **Lesson handle:** For a two-subsystem system, each subsystem's CAP choice during partition, its PACELC stance normally, its replication topology, and for the quorum one concrete N/R/W with what they buy and what fails when a node is down.

---

## Intuition

Picture a branch bank in 1987, before real-time network links. The branch connects to headquarters by a dedicated phone line carrying the day's transaction log, synced every night. During business hours the teller works from a local copy of every account balance, current to last night's close.

Then the line goes down — a cut cable, a storm, a backhoe. The branch is partitioned from headquarters.

A customer walks in to deposit a hundred dollars. The teller has two choices.

**Choice A — keep the window open.** Accept the deposit, write it in the branch ledger, tell the customer "done." Headquarters will learn about it when the line returns. But if headquarters froze that account five minutes ago under a court order, neither side knows — the branch may be depositing into a frozen account. You've chosen to be **available at the cost of potential inconsistency**.

**Choice B — close the window.** Tell every customer "the line to headquarters is down, I cannot process transactions until it's restored." Nothing can diverge from the authoritative record, but everyone is turned away. You've chosen to be **consistent at the cost of unavailability**.

There is no third option. The line is cut. You cannot promise both "I'll serve you right now" and "the result matches headquarters." You have to pick.

This is CAP in its honest form. Not "pick two of three properties forever." Pick, **per request, during a partition**, between serving the customer with potentially stale data (AP) or refusing to stay safe (CP).

Here's the extension the textbook version misses. Even when the line works perfectly, a subtler tradeoff remains. If the teller checks every transaction in real time against headquarters, each one takes a round-trip longer. If the teller works from the local copy and batch-syncs at end of day, each transaction is instant. **No partition needed — just a latency-versus-freshness tradeoff that lives in normal operation.** This is what PACELC captures. The dial is always live, not just during emergencies.

---

## What's actually happening

### The honest CAP reading

CAP theorem, stated precisely: during a network partition, a distributed system cannot simultaneously guarantee **consistency** (every read returns the most recent write) and **availability** (every request receives a response). You must choose one to sacrifice.

> **Common misconception:** CAP is not "pick two of three, permanently, for your whole product." Partition tolerance isn't optional in a distributed system — partitions happen. The real choice is between A and C, made per subsystem, per request, only while a partition is in effect.

Three things make the theorem useful:

**First: the choice is per subsystem, not per system.** A payment system and a recommendation system live in the same product. During a partition, payment should choose CP — refuse to charge a card if the fraud-check service is unreachable. Recommendations should choose AP — show stale suggestions rather than a blank page. Treating the whole product as "we're a CP system" is a category error.

**Second: the choice is per request, not per eternity.** When the partition heals, you're no longer making the partition tradeoff. A system that chose AP during a partition and returns to full consistency afterward is behaving correctly.

**Third: "consistency" in CAP means something specific.** It means linearizability — every read sees the latest write, as if there is one authoritative copy. It does not mean ACID transactions, schema integrity, or anything else the word might evoke. The narrow meaning is what makes CAP's guarantee crisp.

Rewritten for daily use: **during a partition, for each subsystem, decide: do you want it to respond (AP) or to stay safe (CP)?**

### AP versus CP in concrete systems

**AP leanings: cart, session, social feed, preferences.**

These share one property — a slightly stale answer beats no answer, and a divergent write can be reconciled or discarded without catastrophe. If one replica thinks a cart has three items and another thinks two, that's a reconciliation problem, not a crisis: merge the carts, ask the user, or apply a policy. The cost of AP is **reconciliation work** — you need a conflict-resolution strategy ready before the partition, not after.

**CP leanings: account balance, inventory count, payment, access control.**

These have the opposite property — a stale or divergent answer creates real-world harm that is hard to unwind. Allow a charge while the fraud engine is unreachable and you may complete a fraudulent transaction; show one remaining unit on two separated replicas and you oversell. The cost of CP is **unavailability**: requests fail during the partition. Painful but recoverable; the alternative is often worse.

The phrase to internalize: **AP pays at reconciliation; CP pays at request time.** You're always paying. Pick which moment, for which data.

### PACELC: the dial that never turns off

Daniel Abadi introduced PACELC as a completion of CAP's insight. The full statement:

> If there is a **P**artition, choose between **A**vailability and **C**onsistency. **E**lse (no partition), choose between **L**atency and **C**onsistency.

The second clause is the one people miss. Normal operation — no partition, all nodes reachable — still presents a tradeoff on every write.

Require a write to be confirmed by three replicas before returning success, and it's durable and consistent — but the client waited for the slowest of three round-trips. A 2ms median write might become 8ms, and across millions of writes that's user-visible slowness and reduced throughput. Acknowledge as soon as the leader accepts and let replicas catch up asynchronously, and the client sees 2ms — but for the next few milliseconds (longer in a bad case) a reader hitting a lagging replica gets stale data.

Every synchronous replica you wait for is a latency cost. Every asynchronous replica you let lag is a staleness cost. No configuration costs nothing.

Practical stances:

- **EL (favors latency):** write to leader, acknowledge, replicate async. Fast writes, possible stale reads. Good for session data, analytics events, social feeds.
- **EC (favors consistency):** write to leader, wait for N replicas to confirm before acknowledging. Slower writes, consistent reads. Good for financial records, inventory, auth state.

A real system often has multiple subsystems, each with its own PACELC stance, just as each has its own CAP choice.

```mermaid
flowchart TD
    S[Request arrives at subsystem] --> P{"Network partition in effect?"}
    P -- Yes --> C1{"Stale answer survivable, or divergence harmful?"}
    C1 -- "Stale is survivable" --> AP["AP: respond, reconcile later"]
    C1 -- "Divergence is harmful" --> CP["CP: refuse, stay safe"]
    P -- No --> C2{"Favor write latency or read freshness?"}
    C2 -- Latency --> EL["EL: ack at leader, replicate async"]
    C2 -- Consistency --> EC["EC: wait for replicas before ack"]
```

**The full decision is two dials, not one: AP/CP only during a partition, EL/EC on every normal-operation write.**

---

### Replication topologies

Once you've made your CAP and PACELC choices, you need a mechanism. There are three major shapes.

### Leader/follower replication

One node — the leader — accepts all writes and replicates them to one or more followers. Reads can go to the leader (always consistent) or to followers (possibly stale, depending on replication lag).

This is the simplest and most common topology, used by many relational databases in their default high-availability configuration and by many distributed key-value stores.

**Strengths:**
- Single write path means no conflicts. There is one authoritative order of writes.
- Simple to reason about. Read from the leader and you see the latest write.
- Followers can serve read-heavy workloads, spreading read load horizontally.

**The dangerous moment: failover.**

When the leader crashes, the system must promote a follower. This sounds routine. In practice it is treacherous for two reasons.

**Lost writes.** If replication is asynchronous, there may be writes the leader acknowledged that no follower ever received. When a new leader is elected from the survivors, those writes are gone — permanently. This happens in real production incidents, not just in theory.

**Split-brain.** If the old leader didn't actually crash — just slow, or partitioned from the cluster but still reachable by some clients — you now have two nodes that both believe they are the leader. Both accept writes. When the partition heals, you have two diverged histories and no obvious winner. Split-brain is one of the nastier failure modes because it's invisible until the merge attempt.

Mitigations exist — fencing tokens, lease timeouts, STONITH (shoot the other node in the head) — but they add complexity and don't eliminate the risk entirely. Know exactly what your system does during a failover.

### Multi-leader replication

Multiple nodes accept writes. Each leader replicates to the others. Reads can go anywhere.

**Why you'd want this: latency across regions.** If your users are in São Paulo and Singapore, a single leader in us-east means every Singapore write crosses the Pacific before it's acknowledged. With multi-leader, Singapore writes to a local leader and the result replicates outward asynchronously — local write latency instead of an intercontinental round-trip.

**The unavoidable cost: conflicts.** If two users on different continents update the same record within the replication-lag window, both updates land on different leaders as legitimate writes. When they replicate to each other, the system has two writes to the same key with no obvious ordering. Multi-leader guarantees conflicts will occur; the question is not prevention but resolution. The strategies are exactly those from rung 6: last-write-wins (loses data), application-defined merge, CRDTs, or presenting the conflict to the user. If your team hasn't thought about conflict resolution before choosing multi-leader, they'll be thinking about it urgently during an incident.

**A common misuse:** multi-leader within a single datacenter for higher write throughput. This usually creates more complexity than it solves — single-leader with a high-performance replication pipeline is almost always sufficient within one datacenter, with far simpler failure modes.

### Leaderless replication

No designated leader. Clients (or a coordinator on their behalf) send reads and writes to multiple replicas directly. The system uses quorums — minimum agreement counts — to determine whether an operation succeeded.

This topology appears in systems designed for high availability and geographic distribution. The key insight: by choosing quorum sizes carefully, you can guarantee that any read set and any write set must overlap, so a read always touches at least one replica holding the latest write.

---

### Quorum mechanics: N, R, and W

The three numbers:

- **N** — the replication factor. How many replicas hold a copy of each piece of data.
- **W** — the write quorum. How many replicas must confirm a write before it's considered successful.
- **R** — the read quorum. How many replicas must respond to a read before the client accepts the answer.

**The invariant that makes it work: R + W > N.**

If W replicas confirmed the write and R replicas must respond to the read, and R + W > N, the read set and write set overlap by at least one replica. That replica has the latest write. The client compares versions across the R responses, takes the newest, and gets a consistent answer.

```mermaid
sequenceDiagram
    participant C as Client
    participant R1 as Replica 1
    participant R2 as Replica 2
    participant R3 as Replica 3
    Note over C,R3: N=3, W=2, R=2
    C->>R1: write x=5
    C->>R2: write x=5
    R1-->>C: ack
    R2-->>C: ack
    Note over R3: missed the write (down or lagging)
    C->>R2: read x
    C->>R3: read x
    R2-->>C: x=5 (v2)
    R3-->>C: x=4 (v1)
    Note over C: read set R2,R3 overlaps write set R1,R2 at R2 — newest version wins
```

**With R + W > N, every read set is guaranteed to include at least one replica that saw the latest write.**

Concretely, with N = 3:

**Option A: W = 3, R = 1.**
Every write must be confirmed by all three replicas. Any single replica can answer a read consistently, because every write hit all of them. But if any replica is down, writes fail. You've traded write availability for consistency. (3 + 1 > 3. ✓)

**Option B: W = 1, R = 3.**
A write is acknowledged as soon as one replica stores it. A read must check all three and take the newest. Writes are fast and available; reads are expensive but consistent. (1 + 3 > 3. ✓)

**Option C: W = 2, R = 2.**
The balanced case. Writes and reads each tolerate one replica being down, and the read and write sets overlap by at least one. (2 + 2 > 3. ✓)

**Option D: W = 1, R = 1.**
Fast everything. But 1 + 1 = 2, not greater than 3. No guaranteed overlap — you might read from a replica that hasn't received the latest write. Availability but no consistency guarantee.

**What breaks when a node is down:**

With N=3, W=2, R=2: one node can be down — writes and reads both still reach quorum on the two survivors. Two nodes down: both writes and reads fail.

**Sloppy quorum and hinted handoff.**

A strict quorum demands responses from the replicas designated to hold the data. But what if one of those is temporarily unreachable — not partitioned from the cluster, just down for maintenance?

A sloppy quorum temporarily accepts writes on other replicas outside the usual set, keeping the write quorum count satisfied. Those stand-ins hold a "hint" that the data really belongs to the offline replica; when it returns, the stand-in pushes the data to it — this is **hinted handoff**.

Sloppy quorum trades strict consistency for availability. While the hint sits on the stand-in, a read quorum over the original replica set might miss the latest write — the overlap guarantee is temporarily violated. Sloppy quorum is an AP-leaning choice: writes keep flowing during partial outages at the cost of possible stale reads immediately afterward.

---

### Read repair and anti-entropy

Even with quorums enforced, replicas drift — a replica can miss a write in a transient network hiccup, and over time the replica set diverges.

**Read repair** is the inline fix. When a read contacts R replicas and compares responses, it may notice one replica has an older version. It writes the newer value back to the lagging replica as part of completing the read. The act of reading heals the divergence — no background job needed.

Its limitation: rarely-read data is rarely repaired. A key no one reads for months might stay diverged indefinitely.

**Anti-entropy** (background reconciliation) covers this gap. A background process periodically compares replicas — Merkle trees are the classic structure for efficiently identifying which keys differ — and syncs the differences. Slower and less immediate than read repair, but it catches the long tail.

Together, read repair and anti-entropy are how eventual consistency's "eventually" becomes bounded in practice rather than a theoretical forever.

> **Common misconception:** "async replication is fine because replicas catch up in milliseconds." Replica lag is usually small but is unbounded under load, network trouble, or a struggling follower. Any workflow that reads a value it just wrote must either read from the leader, use a read-your-writes session guarantee, or explicitly tolerate the staleness window.

---

## The workflow (copy this)

Apply this for each subsystem — at design time, during architecture review, and when debugging a production incident.

1. **Name the subsystem and its data class.** What data does it own? What is the cost of serving a stale value? Of refusing a request?

2. **Make the partition choice (CAP).** During a partition, should this subsystem prefer AP (respond with possibly stale data) or CP (refuse to stay safe)? Write it down explicitly. "The cart is AP. The payment processor is CP."

3. **Make the normal-operation choice (PACELC).** No partition: favor latency (EL) or consistency (EC)? This determines whether replication is synchronous or asynchronous.

4. **Choose a replication topology.**
   - Simplicity and a clear single write path: **leader/follower**.
   - Low write latency across geographic regions: **multi-leader**, but plan conflict resolution before you build.
   - High availability, and you can accept quorum complexity: **leaderless quorum**.

5. **If leaderless quorum: choose N, R, W.** Work through the math:
   - Pick N (typically 3 or 5).
   - Decide your priority: write availability, read availability, or balanced.
   - Choose W and R such that R + W > N.
   - Verify: how many node failures can you tolerate on writes? On reads?
   - Decide: strict quorum, or sloppy quorum with hinted handoff?

6. **If leader/follower: specify the failover plan.** What triggers promotion? How do you prevent split-brain? What happens to unconfirmed writes if replication was async?

7. **Write it all in the artifact table.** See below.

---

## Produce the artifact

Fill this table once per subsystem. Two subsystems minimum for a meaningful system design.

```
## CAP / PACELC / Replication Design

| Field                        | Subsystem A: [Name]        | Subsystem B: [Name]        |
|------------------------------|----------------------------|----------------------------|
| Data class                   |                            |                            |
| Partition choice (CAP)       | AP / CP                    | AP / CP                    |
| Cost of AP choice            | [reconciliation strategy]  | [reconciliation strategy]  |
| Cost of CP choice            | [requests refused / error] | [requests refused / error] |
| Normal-op stance (PACELC)    | EL / EC                    | EL / EC                    |
| Replication topology         | leader-follower / multi-leader / leaderless | leader-follower / multi-leader / leaderless |
| If leaderless: N             |                            |                            |
| If leaderless: W             |                            |                            |
| If leaderless: R             |                            |                            |
| R + W > N? (verify)          | yes / no                   | yes / no                   |
| Nodes down before writes fail|                            |                            |
| Nodes down before reads fail |                            |                            |
| Strict or sloppy quorum      | strict / sloppy            | strict / sloppy            |
| Conflict resolution          | N/A / LWW / merge / CRDT   | N/A / LWW / merge / CRDT   |
| Failover plan                |                            |                            |
| Split-brain mitigation       |                            |                            |
```

**Example filled rows for a two-subsystem e-commerce system:**

```
| Field                        | Cart Service               | Payment Processor          |
|------------------------------|----------------------------|----------------------------|
| Data class                   | Session / preference       | Financial record           |
| Partition choice (CAP)       | AP                         | CP                         |
| Cost of AP choice            | Merge diverged carts on    | N/A — CP chosen            |
|                              | partition heal; last-add   |                            |
|                              | wins on conflict           |                            |
| Cost of CP choice            | N/A — AP chosen            | Requests return error      |
|                              |                            | while fraud service        |
|                              |                            | unreachable                |
| Normal-op stance (PACELC)    | EL (async replication,     | EC (synchronous to 2       |
|                              | fast writes)               | replicas before ack)       |
| Replication topology         | Leaderless quorum          | Leader/follower            |
| If leaderless: N             | 3                          | N/A                        |
| If leaderless: W             | 1                          | N/A                        |
| If leaderless: R             | 2                          | N/A                        |
| R + W > N? (verify)          | 2 + 1 = 3, not > 3. NO.   | N/A                        |
|                              | --> Fix: W=2, R=2          |                            |
| Nodes down before writes fail| 1 (with W=2)               | 1 (sync to 2 of 3)         |
| Nodes down before reads fail | 1 (with R=2)               | 0 if reads go to leader    |
| Strict or sloppy quorum      | Sloppy (hinted handoff)    | N/A                        |
| Conflict resolution          | Last-add-wins on cart      | N/A                        |
|                              | item conflicts             |                            |
| Failover plan                | N/A (leaderless)           | Automatic promotion with   |
|                              |                            | 30s lease + fencing token  |
| Split-brain mitigation       | N/A                        | Fencing token on every     |
|                              |                            | write; old leader rejects  |
|                              |                            | writes with stale token    |
```

Notice the cart service's first quorum attempt (W=1, R=2) failed the R+W>N check. Catching that in the table is the artifact working correctly.

---

## Pitfalls

**Pitfall 1: Reciting "pick two" as if it's actionable.**
The tell: a team decides "we're a CP system" as a global stance, then is surprised when the recommendations service refuses to respond during a partition because the auth service is slow.
Fix: CAP applies per subsystem, per request, during a partition. Never make one global consistency choice for the entire product.

**Pitfall 2: Ignoring PACELC's normal-case cost.**
The tell: an architecture review focuses entirely on partition behavior and never mentions replication lag, sync-versus-async replication, or write latency under normal load.
Fix: explicitly choose a PACELC stance for every subsystem and document whether replication is synchronous or asynchronous, with the latency implications. PACELC runs in normal operation — you feel it on every write.

**Pitfall 3: Split-brain from naive failover.**
The tell: the old leader "crashes" (actually just loses network briefly), the cluster promotes a new leader, the old one comes back, and now two nodes both accept writes. The logs diverge; clients see different values depending on which leader they hit.
Fix: design failover to include a fencing mechanism before promoting. A fencing token (a monotonically increasing number) lets the new leader reject writes from the old one. Alternatively, ensure the old leader is truly fenced off from clients before the new one starts. A split-brain mitigation that is not enforced is the same as none.

**Pitfall 4: Quorum math that doesn't satisfy R + W > N.**
The tell: someone sets W=1, R=1 for performance, or W=1, R=2 on N=3, thinking "1+2=3 is fine." The invariant is strictly greater than N, not equal.
Fix: verify R + W > N explicitly for every quorum configuration and write it in the artifact. If it doesn't hold, you have no overlap guarantee. If you intentionally relax it (e.g., via sloppy quorum), name that explicitly and note the consistency implications.

**Pitfall 5: Assuming asynchronous replication is consistent.**
The tell: the runbook says "reads from any replica are fine" without noting they may be stale. A record is updated, a downstream service immediately reads it from a lagging replica, gets the old value, and makes a wrong decision.
Fix: if a workflow requires reading the value it just wrote, route that read to the leader, use an explicitly enforced read-your-writes session guarantee, or design the downstream to tolerate the staleness window.

**Pitfall 6: An AP load balancer in front of a CP store.**
The tell: the payment service is designed CP — it refuses requests during a partition — but the load balancer keeps routing traffic to an isolated replica that can't reach the leader, and clients get responses from a node with stale state.
Fix: CP guarantees must be enforced end-to-end. Either the routing layer is CP-aware (route only to the leader), or the store detects it cannot reach quorum and returns an explicit error rather than a potentially stale response. Availability-favoring infrastructure silently undermines consistency guarantees at the storage layer.

---

## Terms used

- **CAP theorem** — the result that during a network partition a system must choose between availability and consistency; the useful reading is per-subsystem and per-request, not a permanent system-wide identity.

- **Partition (network)** — a split where groups of nodes can communicate within but not across the divide; the specific scenario in which the AP/CP tradeoff must be made.

- **Availability (CAP)** — the property of responding to every request, possibly with stale data, even during a partition.

- **Consistency (CAP)** — the property of every read seeing the latest write, achieved during a partition by refusing requests rather than risking stale answers; specifically means linearizability.

- **PACELC** — the extension of CAP stating that even without a partition, a system trades latency against consistency on every write; the latency/consistency dial is always live.

- **Synchronous replication** — waiting for replicas to confirm a write before acknowledging success to the client; trades latency for consistency.

- **Asynchronous replication** — acknowledging a write before replicas confirm; trades consistency (possible stale reads) for latency (faster writes).

- **Leader/follower replication** — a topology where all writes go through one designated leader and are replicated to followers; simple and consistent on writes but with a dangerous failover moment.

- **Multi-leader replication** — a topology allowing writes at multiple nodes across regions or datacenters; reduces write latency geographically but guarantees write conflicts that must be resolved.

- **Leaderless replication** — a topology where reads and writes go to multiple replicas directly, with quorums determining success; no failover needed, high availability, but quorum math must be right.

- **Quorum** — a minimum number of nodes that must respond for an operation to count; the overlap between write quorum and read quorum is what provides consistency.

- **N/R/W** — replication factor N, read quorum R, write quorum W; the invariant R + W > N guarantees that read and write sets overlap and a read sees the latest write.

- **Read repair** — patching a stale replica inline during a read, by writing back the freshest value observed across the R responses; keeps replicas converging without a separate background job.

- **Hinted handoff** — temporarily storing writes meant for an unreachable replica on a stand-in node, then delivering them to the correct replica when it returns; part of sloppy quorum's availability strategy.

- **Split-brain** — a failure where two sides of a partition both believe they are authoritative (both believe they are the leader), accepting writes independently and diverging in ways that are hard to merge.

- **Failover** — promoting a follower to leader after the leader fails; the dangerous moment in leader/follower replication due to risk of lost writes and split-brain.

- **Replica lag** — the delay between a write being accepted by the leader and a given replica reflecting it; the practical source of stale reads in async replication.

- **Stale read** — a read that returns an older value because the replica serving it has not yet received the latest write.

- **Sloppy quorum** — a quorum that temporarily accepts writes to stand-in replicas outside the designated set, improving availability at the cost of temporarily weakening the R+W>N consistency guarantee.

- **Data class** — a category of data grouped by its consistency, durability, and availability needs; the basis for choosing different CAP/PACELC stances per subsystem.

- **Conflict resolution** — the strategy for deciding which value wins when two concurrent writes to the same key arrive from different leaders; options include last-write-wins, application merge, CRDTs, and user-presented conflicts.

---

## Going deeper

**Read:**
- The original PACELC paper by Daniel Abadi (2012) is short and readable. It makes precise what "E" and "L" and "C" mean in the extended theorem.
- The design documentation for distributed databases that use leaderless replication typically includes a section on quorum configuration and its tradeoffs; reading those sections with N/R/W in mind is concrete and grounding.
- The section on "Problems with Replication Lag" in Martin Kleppmann's *Designing Data-Intensive Applications* (Chapter 5) enumerates the specific anomalies that arise from async replication — read-your-writes violations, monotonic reads violations — with diagrams that make them visceral.

**Practice:**
- Take a system you know and fill out the artifact table for its two most important subsystems. Do not allow yourself to write "it depends" anywhere in the table. Force a concrete choice for each cell.
- Find the quorum configuration in a system you operate (your database's high-availability config, your cache cluster config). Work out whether R + W > N is satisfied, and how many node failures you tolerate before writes fail versus before reads fail.
- Identify one place in a system you've worked on where async replication was used but the code assumed consistent reads. What was the window of potential staleness? What would the wrong answer have caused?

**Bridge to rung 9:**

Quorum reads and writes get you far. But they don't answer a harder question: how do the replicas agree on *who is the current leader*? How do they agree that a *specific write has committed* and not just been tentatively applied? How do they prevent two nodes from simultaneously believing they won a leader election?

These questions belong to **consensus** — getting a group of machines to agree on a single ordered truth despite crashes and lost messages. Quorum replication assumes someone or something is coordinating correctly; consensus is how that coordination actually works. Rung 9 opens Raft: the election that produces one leader from a majority, the log that commits only when a majority stores an entry, and the FLP result that tells you why consensus is hard in theory even when it works well in practice.

---

## Check yourself

1. State the honest, per-request version of the CAP theorem. What does "consistency" specifically mean in it?
2. What does PACELC's "ELC" clause say, and why does it matter even when the network is healthy?
3. With N=3, W=2, R=2, one node goes down. What still works? What breaks at two nodes down?
4. Why is failover the dangerous moment in leader/follower replication? Name the two failure modes.
5. What problem does anti-entropy solve that read repair alone cannot?

<details><summary>Answers</summary>

1. During a network partition, for each request/subsystem, you must choose between responding with possibly stale data (availability) and refusing the request to stay safe (consistency). Consistency here means linearizability — every read sees the latest write — not ACID or schema integrity.
2. Else (no partition), you still trade latency against consistency on every write: waiting for synchronous replicas costs latency (EC), acknowledging early and replicating async risks stale reads (EL). The dial is always live, not just during partitions.
3. Both reads and writes still succeed — the two surviving nodes satisfy W=2 and R=2. With two nodes down, both reads and writes fail because neither quorum can be reached.
4. (a) Lost writes: with async replication, writes the old leader acknowledged but no follower received are gone permanently after promotion. (b) Split-brain: the old leader wasn't actually dead, so two nodes both accept writes and histories diverge.
5. Read repair only heals keys that get read — rarely-read keys can stay diverged indefinitely. Anti-entropy is a background process (classically using Merkle trees to find differing keys) that reconciles the long tail regardless of read traffic.

</details>

---

## TL;DR

- CAP, honestly stated: during a partition, choose per subsystem and per request between responding with possibly stale data (AP) and refusing to stay safe (CP). "Consistency" means linearizability.
- AP pays at reconciliation; CP pays at request time. You are always paying — pick the moment per data class.
- PACELC (Abadi): even with no partition, every write trades latency (EL, async replication) against consistency (EC, synchronous replication). The dial never turns off.
- Leader/follower: one write path, no conflicts, but failover risks lost async writes and split-brain — fence before promoting.
- Multi-leader: local write latency across regions, but conflicts are guaranteed; choose a resolution strategy (LWW, merge, CRDT, user) before building.
- Leaderless quorum: pick N, W, R with R + W > N so read and write sets must overlap; e.g. N=3, W=2, R=2 tolerates one node down for both reads and writes.
- Sloppy quorum + hinted handoff keep writes flowing during partial outages at the cost of temporarily breaking the overlap guarantee — an AP-leaning move.
- Read repair heals divergence inline on reads; anti-entropy (Merkle-tree background sync) catches rarely-read keys.
- CP must hold end-to-end: an availability-favoring load balancer in front of a CP store silently destroys the guarantee.
- Deliverable: the per-subsystem CAP/PACELC/replication table, with the R+W>N check written out explicitly.
