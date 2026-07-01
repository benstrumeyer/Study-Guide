# CAP as a Daily Dial, and Replication

> **CAP is the most misquoted theorem in engineering**: the version that helps you is narrower, per-request, and you use it every deployment day.

**Tier:** Advanced  ·  **Lesson handle:** For a two-subsystem system, each subsystem's CAP choice during partition, its PACELC stance normally, its replication topology, and for the quorum one concrete N/R/W with what they buy and what fails when a node is down.

---

## Intuition

Picture a branch bank in 1987 — before real-time network links. The branch is connected to headquarters by a dedicated telephone line that carries the day's transaction log. Every night it syncs. During business hours the branch teller has a local copy of every account balance, updated to last night's close.

Then the phone line goes down. A cut cable, a storm, a backhoe in the wrong place. The branch is partitioned from headquarters.

A customer walks in and wants to deposit a hundred dollars. The teller has two choices.

**Choice A — keep the window open.** Accept the deposit. Write it in the branch ledger. Tell the customer "done." The money is recorded locally. When the line comes back, headquarters will learn about it. The customer is served. But: if headquarters simultaneously processed a court order freezing that account five minutes ago, neither side knows. The branch might be depositing into a frozen account. The balance is stale. You've chosen to be **available at the cost of potential inconsistency**.

**Choice B — close the window.** Tell every customer "I'm sorry, the line to headquarters is down, I cannot process transactions until it's restored." No deposits, no withdrawals, nothing that could diverge from the authoritative record. Every customer who walks up gets a refusal. The account is protected from contradiction. But everyone is turned away. You've chosen to be **consistent at the cost of unavailability**.

There is no third option. The phone line is cut. You cannot be both "I'll serve you right now" and "I guarantee the result matches headquarters." You have to pick.

This is CAP, in its honest form. Not "pick two of three properties forever." Pick, **per request, during a partition**, between serving the customer with potentially stale data (AP) or refusing the customer to stay safe (CP).

Now here's the extension that the textbook version misses. Even when the phone line is working perfectly, there's a subtler tradeoff. If you want the teller to check every single transaction in real time against headquarters before confirming, every transaction takes a second or two longer — the round-trip to HQ plus waiting for confirmation. If you let the teller work from the local nightly copy and batch-sync at end of day, every transaction is instant. **No partition needed. Just a latency-versus-freshness tradeoff that lives in normal operation.** This is what PACELC captures. The dial is always live, not just during emergencies.

---

## What's actually happening

### The honest CAP reading

CAP theorem, stated precisely: during a network partition, a distributed system cannot simultaneously guarantee **consistency** (every read returns the most recent write) and **availability** (every request receives a response). You must choose one to sacrifice.

Three things immediately make this more useful:

**First: the choice is per subsystem, not per system.** A payment system and a recommendation system live in the same product. During a partition, the payment system should choose CP — refuse to charge a card if the fraud-check service is unreachable. The recommendation system should choose AP — show stale suggestions rather than a blank page. These are separate decisions made separately for separate data classes. Treating the whole product as "we're a CP system" is a category error.

**Second: the choice is per request, not per eternity.** When the partition heals, you're no longer making the partition tradeoff. A system that chose AP during a partition and then returns to full consistency once the partition heals is not a contradiction. It's correct behavior.

**Third: "consistency" in CAP means something specific.** It means linearizability — every read sees the latest write, as if there is one authoritative copy. It does not mean ACID transactions, schema integrity, or anything else the word "consistent" might evoke. The narrower meaning is what makes CAP's guarantee crisp.

So rewritten for daily use: **during a partition, for each subsystem, decide: do you want it to respond (AP) or to stay safe (CP)?**

### AP versus CP in concrete systems

**AP leanings: cart, session, social feed, preferences.**

These subsystems have one thing in common — a slightly stale answer is better than no answer, and a divergent write can be reconciled or discarded without catastrophe.

If a user's shopping cart on one replica thinks they have three items and another replica thinks they have two, that's a problem worth solving at reconciliation time. It is not a crisis. When the partition heals, you can merge the two carts (union), ask the user to review, or apply a policy. The cost of AP is **reconciliation work**: you need a conflict-resolution strategy ready before the partition happens, not after.

**CP leanings: account balance, inventory count, payment, access control.**

These subsystems have the opposite property — a stale or divergent answer creates a real-world harm that is hard to unwind. If your payment service allows a charge while the fraud engine is unreachable, and the card turns out to be flagged, you've completed a fraudulent transaction. If your inventory service shows one unit remaining on two separated replicas and both sell it, you've oversold. The cost of CP is **unavailability**: requests fail during the partition. Users see errors. That's painful but recoverable. The alternative is often worse.

The phrase to internalize: **AP pays at reconciliation; CP pays at request time.** You're always paying. Pick which moment you'd rather pay at, and for which data it's acceptable.

### PACELC: the dial that never turns off

Eric Brewer introduced PACELC as a completion of CAP's insight. The full statement:

> If there is a **P**artition, choose between **A**vailability and **C**onsistency. **E**lse (no partition), choose between **L**atency and **C**onsistency.

The second clause is the one people miss. Normal operation — no partition, all nodes reachable — still presents a tradeoff every single write.

Imagine you require a write to be confirmed by three replicas before you return success to the client. That write is durable and consistent — any subsequent read from any of those replicas will return the new value. But the client waited for three network round-trips in sequence (or even in parallel, you waited for the slowest of three). If your median write latency was 2ms before synchronous replication, it might be 8ms after. Across millions of writes per day, that adds up to user-visible slowness and reduced throughput.

If instead you acknowledge the write as soon as the leader accepts it and let replicas catch up asynchronously, the client sees 2ms. But for the next few milliseconds (or in a bad case, longer), a reader hitting a lagging replica gets stale data.

The PACELC dial is always live. Every synchronous replica you wait for is a millisecond cost. Every asynchronous replica you let lag is a staleness cost. You are always choosing. There is no configuration that costs nothing.

Practical stances:

- **EL (favors latency):** write to leader, acknowledge, replicate async. Fast writes, possible stale reads. Good for session data, analytics events, social feeds.
- **EC (favors consistency):** write to leader, wait for N replicas to confirm before acknowledging. Slower writes, consistent reads. Good for financial records, inventory, auth state.

A real system often has multiple subsystems each with their own PACELC stance, just as they each have their own CAP choice.

---

### Replication topologies

Once you've made your CAP and PACELC choices, you need a mechanism. There are three major shapes.

### Leader/follower replication

One node — the leader — accepts all writes. It replicates those writes to one or more followers. Reads can go to the leader (always consistent) or to followers (possibly stale, depending on replication lag).

This is the simplest and most common topology. It is used in many well-known relational databases in their default high-availability configuration, as well as many distributed key-value stores.

**Strengths:**
- Single write path means no conflicts. There is one authoritative order of writes.
- Simple to reason about. If you read from the leader, you see the latest write.
- Followers can serve read-heavy workloads, spreading read load horizontally.

**The dangerous moment: failover.**

When the leader crashes, the system must promote a follower to leader. This sounds routine. In practice it is treacherous for two reasons.

**Lost writes.** If replication is asynchronous — the leader acknowledged writes to clients before replicas confirmed — there may be writes the leader accepted that no follower ever received. When the new leader is elected from the surviving followers, those writes are gone. Permanently. This is not a theoretical edge case. It happens in real production incidents.

**Split-brain.** If the old leader didn't actually crash — it was just slow, or partitioned from the cluster but still reachable by some clients — you now have two nodes that both believe they are the leader. Both accept writes. Both tell clients they are authoritative. When the partition heals, you have two diverged histories and no obvious winner. Split-brain is one of the nastier failure modes because it's invisible until the merge attempt.

Mitigations exist — fencing tokens, lease timeouts, STONITH (shoot the other node in the head) — but they all add complexity and don't eliminate the risk entirely. Failover is the dangerous moment in leader/follower replication, and you should know exactly what your system does during one.

### Multi-leader replication

Multiple nodes accept writes. Each leader replicates to the others. Reads can go anywhere.

**Why you'd want this:** latency across regions. If your users are in São Paulo and Singapore, a leader/follower setup with one leader in us-east means every write from Singapore crosses the Pacific before it's acknowledged. With a multi-leader setup, Singapore writes to a local leader and the result replicates to other regions asynchronously. Write latency from Singapore is now 2ms instead of 300ms.

**The unavoidable cost: conflicts.** If two users on different continents update the same record concurrently — and "concurrently" here means within the replication lag window, which could be hundreds of milliseconds — both updates land on different leaders as legitimate writes. When they replicate to each other, the system has two writes to the same key with no obvious ordering. You have a conflict.

Multi-leader replication guarantees conflicts will occur. The question is not how to prevent them but how to resolve them. The resolution strategies are exactly those from rung 6: last-write-wins (loses data), application-defined merge, CRDTs, or presenting the conflict to the user. None of these are free. If your team has not thought carefully about conflict resolution before choosing multi-leader, they will be thinking about it urgently during an incident.

**A common misuse:** multi-leader for a single datacenter to get higher write throughput. This usually creates more complexity than it solves. Single-leader with a high-performance replication pipeline is almost always sufficient within one datacenter, and its failure modes are much easier to reason about.

### Leaderless replication

No designated leader. Clients (or a coordinator on their behalf) send reads and writes to multiple replicas directly. The system uses quorums — minimum agreement counts — to determine whether an operation succeeded.

This is the topology used in several systems designed for high availability and geographic distribution. The key insight is that by choosing quorum sizes carefully, you can guarantee that any read set and any write set must overlap, ensuring a read always touches at least one replica that has the latest write.

---

### Quorum mechanics: N, R, and W

The three numbers:

- **N** — the replication factor. How many replicas hold a copy of each piece of data.
- **W** — the write quorum. How many replicas must confirm a write before it's considered successful.
- **R** — the read quorum. How many replicas must respond to a read before the client accepts the answer.

**The invariant that makes it work: R + W > N.**

If W replicas confirmed the write and R replicas must respond to the read, and R + W > N, then the read set and the write set must overlap by at least one replica. That overlapping replica has the latest write. The client compares versions across the R responses, takes the newest, and gets a consistent answer.

Let's make it concrete. Suppose N = 3 (three replicas). You want to choose R and W.

**Option A: W = 3, R = 1.**
Every write must be confirmed by all three replicas before success. A single replica can answer a read. Strongly consistent — any replica you read from has the latest write, because every write hit all of them. But if any replica is down, writes fail. You've traded availability for consistency on writes. (3 + 1 > 3. ✓)

**Option B: W = 1, R = 3.**
A write is acknowledged as soon as one replica stores it. But a read must check all three replicas and take the newest. Writes are fast and available. Reads are expensive (must contact all replicas) but consistent. (1 + 3 > 3. ✓)

**Option C: W = 2, R = 2.**
The balanced case. Writes need two confirmations (tolerate one replica being down). Reads need two responses (also tolerate one replica being down). The read set and write set overlap by at least one. Consistent, and can tolerate one replica failure on both reads and writes. (2 + 2 > 3. ✓)

**Option D: W = 1, R = 1.**
Fast everything. But 1 + 1 = 2, which is not greater than 3. No guaranteed overlap. You might read from a replica that hasn't received the latest write. This is a sloppy quorum — it provides availability but not consistency.

**What breaks when a node is down:**

With N=3, W=2, R=2: one node can be down. Writes still succeed (the two surviving nodes confirm). Reads still succeed (the two surviving nodes respond). Two nodes down: writes fail (can't reach quorum). Reads also fail.

**Sloppy quorum and hinted handoff.**

There's a useful nuance here. A strict quorum demands responses from exactly the replicas designated to hold the data. But what if one of those replicas is temporarily unreachable — not partitioned from the cluster, just down for maintenance?

A sloppy quorum temporarily accepts writes to other replicas not in the usual set, keeping the write quorum count satisfied. Those stand-in replicas hold a "hint" that this data really belongs to the offline replica. When the offline replica returns, the stand-in pushes the data to it — this is **hinted handoff**. The data gets where it belongs, eventually.

Sloppy quorum trades strict consistency for higher availability. While the hint is sitting on the stand-in, a read quorum of the original replica set might not include the latest write — the overlap guarantee is temporarily violated. So sloppy quorum is an AP-leaning choice: it keeps writes going during partial outages at the cost of possible stale reads immediately afterward.

---

### Read repair and anti-entropy

Even with quorums enforced, replicas drift. A replica might miss a write because of a transient network hiccup. Over time the set of replicas diverges.

**Read repair** is the inline fix. When a read contacts R replicas and compares their responses, it may notice that one replica has an older version than another. It writes the newer value back to the lagging replica as part of completing the read. No background job needed. The act of reading heals the divergence.

Read repair has a limitation: if data is rarely read, it is rarely repaired. A key that no one reads for months might stay diverged indefinitely.

**Anti-entropy** (background reconciliation) covers this gap. A background process periodically compares replicas using a mechanism that lets it efficiently identify which keys differ (Merkle trees are the classic data structure for this) and syncs the differences. This is slower and less immediate than read repair, but it catches the long tail of rarely-accessed data.

Together, read repair and anti-entropy are how eventual consistency's "eventually" becomes something bounded in practice rather than a theoretical forever.

---

## The workflow (copy this)

Apply this for each subsystem in your system — at design time, during architecture review, and when debugging a production incident.

1. **Name the subsystem and its data class.** What data does this subsystem own? What is the cost of serving a stale value? What is the cost of refusing a request?

2. **Make the partition choice (CAP).** During a network partition, should this subsystem prefer AP (respond with possibly stale data) or CP (refuse requests to stay safe)? Write it down explicitly. "The cart is AP. The payment processor is CP."

3. **Make the normal-operation choice (PACELC).** When there is no partition, do you favor latency (EL) or consistency (EC)? This determines whether replication is synchronous (wait for replicas before acknowledging) or asynchronous (acknowledge immediately, replicate in background).

4. **Choose a replication topology.**
   - If you need simplicity and a clear single write path: **leader/follower**.
   - If you need low write latency across geographic regions: **multi-leader**, but plan your conflict-resolution strategy before you build.
   - If you need high availability and can accept quorum complexity: **leaderless quorum**.

5. **If leaderless quorum: choose N, R, W.** Work through the math:
   - Pick N (typically 3 or 5).
   - Decide your priority: write availability, read availability, or balanced.
   - Choose W and R such that R + W > N.
   - Verify: how many node failures can you tolerate on writes? On reads?
   - Decide: strict quorum (always use the designated N replicas) or sloppy quorum (accept stand-ins, use hinted handoff)?

6. **If leader/follower: specify the failover plan.** What triggers promotion of a follower? How do you prevent split-brain? What happens to unconfirmed writes if replication was async?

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
Fix: CAP applies per subsystem, per request, during a partition. Never make one global consistency choice for the entire product. Every subsystem has its own data class and its own partition tradeoff.

**Pitfall 2: Ignoring PACELC's normal-case cost.**
The tell: an architecture review focuses entirely on partition behavior and never mentions replication lag, synchronous versus asynchronous replication, or write latency under normal load.
Fix: explicitly choose your PACELC stance for every subsystem. Document whether replication is synchronous or asynchronous and state the latency implications. PACELC runs in normal operation. You will feel it on every write.

**Pitfall 3: Split-brain from naive failover.**
The tell: the old leader "crashes" (actually just loses network briefly), the cluster promotes a new leader, the old leader comes back, and now two nodes both believe they are authoritative. Both accept writes. The logs diverge. Clients are served different values depending on which leader they hit.
Fix: design failover to include a fencing mechanism before promoting a new leader. A fencing token (a monotonically increasing number) lets the new leader reject writes from the old leader when it comes back. Alternatively, ensure the old leader is truly fenced (unreachable by clients) before the new one starts. A split-brain mitigation that is not enforced is the same as none.

**Pitfall 4: Quorum math that doesn't satisfy R + W > N.**
The tell: someone sets W=1, R=1 for performance, or W=1, R=2 on N=3, thinking "1+2=3 is fine." The invariant is strictly greater than N, not equal.
Fix: verify R + W > N explicitly for every quorum configuration. Write it in the artifact. If it doesn't hold, you have no overlap guarantee and your reads may miss the latest write. If you intentionally choose not to satisfy it (sloppy quorum), name that explicitly and note the consistency implications.

**Pitfall 5: Assuming asynchronous replication is consistent.**
The tell: the system uses async replication for low write latency, but the runbook says "reads from any replica are fine" without noting they may be stale. An incident occurs where a record is updated and a downstream service immediately reads it from a lagging replica, gets the old value, and makes a wrong decision.
Fix: async replication means replica lag is real. If a workflow requires reading the value you just wrote, either route that read to the leader, or use read-your-writes guarantee (a session guarantee that must be explicitly enforced), or accept that there is a window of staleness and design the downstream to tolerate it.

**Pitfall 6: An AP load balancer in front of a CP store.**
The tell: the team designs the payment service to be CP — it refuses requests during a partition. But the load balancer in front of it continues routing traffic to an isolated replica that can't reach the leader. Requests land on a node that should refuse them, but because the load balancer doesn't know the node is partitioned, clients get responses from a node that has stale or inconsistent state.
Fix: CP guarantees must be enforced end-to-end. If the store is CP, the routing layer must also be CP-aware — either route only to the leader, or the store must detect it cannot reach quorum and return an explicit error rather than a potentially stale response. Availability-favoring infrastructure silently undermines consistency guarantees at the storage layer.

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
- Find the quorum configuration in a system you operate or are familiar with (your database's high-availability config, your cache cluster config). Work out whether R + W > N is satisfied. Work out how many node failures you can tolerate before writes fail versus before reads fail.
- Identify one place in a system you've worked on where async replication was used but the code assumed consistent reads. What was the window of potential staleness? What would the wrong answer have caused?

**Bridge to rung 9:**

Quorum reads and writes get you far. But they don't answer a harder question: how do the replicas agree on *who is the current leader*? How do they agree that a *specific write has committed* and not just been tentatively applied? How do they prevent two nodes from simultaneously believing they won a leader election?

These questions belong to **consensus** — the problem of getting a group of machines to agree on a single ordered truth despite crashes and lost messages. Quorum replication assumes someone or something is coordinating correctly. Consensus is how that coordination actually works. Rung 9 opens Raft: the election that produces one leader from a majority, the log that commits only when a majority stores an entry, and the FLP result that tells you why consensus is hard in theory even when it works well in practice.
