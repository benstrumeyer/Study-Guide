# Quorums and Their Limits

> W + R > N guarantees the read set and write set overlap on at least one node — which usually gets you the latest value, and knowing exactly why "usually" is not "always" is the entire skill.

**Tier:** 5/10 - Counting Votes | **Lesson handle:** `quorums`

## Intuition

You run a leaderless store (the Dynamo style from the previous rung): every key lives on N replicas, and clients talk to replicas directly — no leader deciding write order. The obvious question is: how many replicas must confirm a write before you call it successful, and how many must you ask on a read before you trust the answer?

Write to all N and read from 1? Then a single dead replica blocks every write. Write to 1 and read from all N? Now reads are fragile instead. Write to 1 and read from 1? Fast, but the node you read from may never have seen the write.

The quorum insight is pure pigeonhole counting. Pick a write quorum W and a read quorum R. If **W + R > N**, then any set of W nodes and any set of R nodes must share at least one member — there simply aren't enough nodes for them to be disjoint. Concretely with N = 5, W = 3, R = 3: the write landed on some 3 nodes, your read contacts some 3 nodes, and 3 + 3 = 6 > 5, so at least one node you read from has the write. Version your values, take the newest among the R responses, and you get the latest write.

That's it. There is no cryptography, no election, no magic — just an overlap argument. Hold onto that framing, because everything in this lesson, including every failure mode, follows from asking: *"under these exact circumstances, does the overlap argument still hold, and does 'newest version wins' still identify the right value?"* Quorums give you a strong heuristic, not a proof of correctness in all cases — the second half of this lesson is about the gap.

## What's actually happening

### The N/W/R model

Three numbers define a leaderless replication scheme per key:

- **N** — the replication factor: how many nodes hold a copy of this key. Usually a small odd number like 3 or 5, chosen from a larger cluster by a placement function (consistent hashing, typically). N is *not* the cluster size — a 100-node cluster with N = 3 stores each key on 3 specific "home" nodes.
- **W** — the write quorum: the client (or a coordinator node acting for it) sends the write to *all* N replicas in parallel, but reports success as soon as W of them acknowledge.
- **R** — the read quorum: the client queries all N (or at least R) replicas and waits for R responses, then picks the value with the highest version.

Two things people miss on first read:

1. **Writes go to all N, not just W.** W is a *success threshold*, not a target set. The other N − W replicas still receive the write; the client just doesn't wait for them. This matters later: a "failed" write (fewer than W acks) may still have landed on some replicas.
2. **"Newest" needs a version.** Picking the latest among R responses requires the values to be comparable — a version number, timestamp, or version vector attached to each write. The quorum condition guarantees you *see* the newest write; the versioning scheme is what lets you *recognize* it. If versioning is sloppy (say, last-write-wins timestamps under clock skew), overlap alone saves nothing.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Replica A
    participant B as Replica B
    participant X as Replica C (slow/down)
    Note over C,X: N=3, W=2, R=2
    C->>A: write k=v2 (version 7)
    C->>B: write k=v2 (version 7)
    C->>X: write k=v2 (version 7)
    A-->>C: ack
    B-->>C: ack
    Note over C: 2 acks = W reached, write succeeds<br/>(C never acked - still has v1)
    C->>A: read k
    C->>X: read k
    A-->>C: v2 (version 7)
    X-->>C: v1 (version 6)
    Note over C: R=2 responses, versions differ:<br/>return v2 (highest version), repair X
```

**A quorum read tolerates stale replicas because the overlap node's higher version outvotes them.**

### Choosing W and R: the tuning space

Given N, the condition W + R > N leaves you a dial:

| Configuration (N = 3) | Reads | Writes | Tolerates | Typical use |
|---|---|---|---|---|
| W = 2, R = 2 | Moderate | Moderate | 1 node down for both reads and writes | Balanced default |
| W = 3, R = 1 | Very fast | Slow, fragile | 0 down for writes, 2 down for reads | Read-heavy, writes rare |
| W = 1, R = 3 | Slow, fragile | Very fast | 2 down for writes, 0 down for reads | Write-heavy ingest, rare reads |
| W = 1, R = 1 | Fast | Fast | 2 down either way | **No overlap** — reads can miss recent writes; pure eventual consistency |

**The W/R dial trades read latency against write latency against fault tolerance — and W + R ≤ N deliberately abandons the overlap guarantee for speed.**

Notes on the dial:

- **Availability:** writes need W reachable replicas; reads need R. Smaller thresholds ride through more failures. With W = 2, R = 2, N = 3, losing one node is invisible; losing two blocks both reads and writes for keys homed on those nodes.
- **Latency:** you wait for the W-th (or R-th) fastest response, so the threshold acts as a straggler filter. W = 2 of 3 means one slow replica doesn't slow your write. This is a big practical reason quorum systems feel fast: they take the best W out of N, not the worst.
- **W + R ≤ N is a legitimate choice**, not a bug — Cassandra's consistency level ONE/ONE is exactly this. You accept that reads may return stale values in exchange for the lowest latency and highest availability. The system still converges eventually via the repair mechanisms below. What you must not do is choose it *believing* you still have the overlap guarantee.
- Even numbers of N are awkward (quorums like 2-of-2 per half lose the tolerance benefit), which is one reason N = 3 and N = 5 dominate — the same "majorities must intersect" logic you'll meet again in Raft on the next rung.

### How stale replicas catch up: read repair and anti-entropy

A leaderless system has no leader streaming a log at followers, so stale replicas need other paths back to freshness. There are two, and they're complementary:

**Read repair** happens opportunistically on the read path. When a quorum read returns divergent versions — like the diagram above, where replica C answered with stale v1 — the client (or coordinator) writes the winning newer value back to the stale replicas. Hot keys get read often, so hot keys get repaired quickly. The catch is the contrapositive: *cold keys don't get read, so read repair alone lets rarely-read data stay stale indefinitely* — dangerous, because a replica failure could then permanently drop the only fresh copies before anyone notices.

**Anti-entropy** is the background sweep that covers the cold keys: replicas periodically compare their contents pairwise and copy missing or newer values to each other. Comparing entire datasets naively would be brutal, so implementations use Merkle trees (hash trees over key ranges) to find differing ranges cheaply — if two replicas' top-level hashes match, the whole range matches and the comparison stops there. Anti-entropy runs without any ordering guarantee and may propagate writes long after they happened; it's a convergence mechanism, not a freshness mechanism.

Mnemonic: read repair is *demand-driven* healing, anti-entropy is *scheduled* healing. Production systems (Cassandra, Riak, Dynamo as described in its paper) run both.

### Sloppy quorums and hinted handoff: availability over overlap

Now a design fork that reveals what quorums actually promise. Suppose a network partition cuts a client off from all N home replicas for a key, but the client can still reach *other* nodes in the cluster. Should the write fail?

A **strict quorum** says yes: W acks must come from the N designated home replicas, or the write errors out. This preserves the overlap argument at the cost of availability.

A **sloppy quorum** says no: accept the write on any W reachable nodes, including nodes that aren't home replicas for this key. A stand-in node stores the write with a *hint* — "this really belongs to replica B" — and when B becomes reachable again, the stand-in forwards the write home. That forwarding is **hinted handoff**.

Sloppy quorums buy real availability — writes keep succeeding through partitions that would stall a strict quorum. But be precise about the price: **during the window before handoff completes, W + R > N no longer implies overlap**, because the W nodes holding the write may not be home replicas at all, while your read quorum queries the home replicas and finds none of them. A "successful quorum write" followed by a "successful quorum read" can miss the write entirely. Sloppy quorums are best understood as durability insurance (the write survives on *some* W nodes) rather than a consistency guarantee. Dynamo defaulted to sloppy quorums; Riak follows suit; Cassandra's classic quorums are strict, with hinted handoff used as a repair accelerator.

> **Common misconception:** "W + R > N makes the system linearizable — quorum reads always return the latest committed write, like a single up-to-date copy." No. The overlap condition guarantees your read *contacts* a node that received the newest write, but linearizability requires much more: a single, total, real-time order of operations that everyone agrees on. Quorum systems without consensus fail this in at least three independent ways, detailed next. Kleppmann is blunt about this in DDIA chapter 9, and it's the single most common false belief about Dynamo-style stores. If you need linearizable operations, you need consensus (rungs 6-8) — not bigger quorums.

### Why even strict quorums are not linearizable

This is the heart of the rung. Each failure mode below is a concrete answer to "where does the overlap argument stop being enough?"

**1. Concurrent writes with last-write-wins clobber data silently.**
Two clients write the same key at the same moment; neither saw the other. Both writes reach quorums. Which is "newest"? If the system breaks ties with wall-clock timestamps (LWW), the winner is decided by whichever coordinator's clock reads later — and with clock skew, that can be the write that *started earlier*. The loser is discarded on every replica as repair spreads the "winner," and no error is ever surfaced. The quorum machinery worked perfectly; the *versioning scheme* destroyed data. This is why rung 4's version vectors exist — to detect concurrency and keep siblings instead of guessing — and why "Cassandra with LWW can silently lose acknowledged writes under concurrency" is a true sentence that surprises people.

**2. Partial write success has no rollback.**
A write reaches only some replicas — say the client crashes after 1 ack when W = 2, or the write errors out reporting failure after landing on 1 of 3 nodes. Quorum systems have no distributed transaction wrapping the N replica writes, so there's no abort: the value simply *exists on some replicas and not others*. The client was told the write failed, yet subsequent reads may or may not return it, depending on which replicas answer — and read repair may later spread it to all replicas, resurrecting a "failed" write. Linearizability requires operations to be atomic — visible everywhere or nowhere — and this is visibly neither.

**3. Read-repair races let time run backwards across readers.**
A write is landing on replicas one by one (or being read-repaired outward). Reader X's quorum happens to include a node with the new value → X sees it and returns it. Moments later, reader Y's quorum happens to catch only old copies (the new value hasn't reached Y's overlap node yet — e.g., the repair to it is still in flight) → Y sees the old value. From the outside: the new value appeared, then disappeared. That violates linearizability's real-time ordering — once any read returns a value, no later read may return an older one. Kleppmann notes it's *possible* to patch this specific race at a price (synchronous read repair on the read path, plus reading back a quorum before writes), but LWW conflicts and sloppy quorums stay broken regardless, so real Dynamo-style stores don't claim linearizability.

The unifying diagnosis: quorum overlap is a *static, per-operation* property, but linearizability is a *dynamic, cross-operation* property about ordering. Overlap tells you fresh data is in the room; it doesn't make everyone agree on the sequence of events. Ordering everyone agrees on is precisely what consensus provides — which is why the next three rungs exist.

```mermaid
flowchart TD
    A[Choosing N/W/R] --> B{Need reads to reflect<br/>latest acked write<br/>in the common case?}
    B -- No, eventual is fine --> C[W + R <= N<br/>e.g. W=1, R=1<br/>max speed and availability]
    B -- Yes --> D{Must writes succeed even<br/>when home replicas<br/>are unreachable?}
    D -- Yes --> E[Sloppy quorum + hinted handoff<br/>durability yes, overlap guarantee void<br/>until handoff completes]
    D -- No --> F[Strict quorum, W + R > N<br/>overlap holds, still NOT linearizable]
    F --> G{Need true linearizability?<br/>locks, uniqueness, leader election}
    G -- Yes --> H[Quorums are the wrong tool:<br/>use consensus - Raft/Paxos, rungs 6-8]
    G -- No --> I[Tune W vs R for workload:<br/>read-heavy: raise W, lower R<br/>write-heavy: lower W, raise R]
```

**Quorum tuning is a three-branch decision — eventual, available-but-sloppy, or strict — and none of the branches ends at linearizable.**

### Monitoring staleness

In a single-leader system (rung 2/3), lag is easy to measure: leader log position minus follower log position, in one number. Leaderless systems have no log and no single reference point, so staleness is genuinely harder to quantify — there's no built-in "this replica is 4 seconds behind" metric, because there's no ordering to be behind *in*.

What you can do in practice:

- **Measure divergence at read time:** track how often quorum reads return conflicting versions, and how many stale replicas each read repairs. Rising mismatch rates mean growing entropy.
- **Track the repair machinery:** hinted-handoff queue depth (hints piling up = writes not reaching home replicas), anti-entropy/Merkle-repair cycle time (how long until a cold stale key is guaranteed swept).
- **Probabilistic bounds:** research and some operators approach staleness statistically — given N/W/R, replication delay distributions, and request rates, estimate the probability a read misses the latest write (the "probabilistically bounded staleness" line of work associated with Bailis et al.). Treat the numbers as expectations, not guarantees.
- **End-to-end canaries:** write a known value, read it through the normal quorum path from elsewhere, measure the freshness window directly. Crude, honest, effective.

The operational takeaway: in leaderless systems, *eventual* consistency ships with no built-in eventuality clock — if staleness matters to your product, you must build the measurement yourself.

## The workflow (copy this)

When you design or evaluate a quorum configuration, run this exact sequence:

1. **Fix N from durability needs.** How many simultaneous node/AZ losses must the data survive? N = 3 across failure domains is the standard answer; N = 5 for the paranoid or geo-spread. → *Verify: losing your worst-case failure domain still leaves ≥ max(W, R) replicas reachable.*
2. **Write down the workload shape.** Read-heavy or write-heavy? What are acceptable p99s for each? → *Verify: you can state the read:write ratio within an order of magnitude.*
3. **Choose W and R against the table above.** Start from W = R = majority (e.g., 2/2 for N = 3); move the dial only for a stated reason. Decide *explicitly* whether W + R > N is required, and write the decision down. → *Verify: W + R compared to N appears in your design doc as a deliberate line, not an accident of defaults.*
4. **Choose strict vs sloppy.** If writes must survive home-replica partitions, take sloppy + hinted handoff and *document that reads may miss "successful" writes until handoff completes*. Otherwise take strict. → *Verify: your runbook mentions hint queue depth as a health signal if sloppy.*
5. **Choose the versioning scheme deliberately.** LWW only if losing concurrent writes to the same key is genuinely acceptable (immutable/append-style keys, or single-writer-per-key by construction). Otherwise version vectors + application merge. → *Verify: for your hottest key, describe what happens when two clients write it in the same millisecond — if the answer is "one write vanishes silently" and that's not fine, change the scheme.*
6. **Hunt for linearizability requirements hiding in the design.** Uniqueness constraints, locks, leader election, "exactly one," compare-and-set, account balances that must never double-spend. Any hit means this data does not belong in the quorum store — route it to a consensus system (etcd/ZooKeeper — rungs 6-10). → *Verify: grep the requirements for "unique," "only one," "lock," "at most once."*
7. **Instrument staleness before launch.** Version-mismatch rate on reads, read-repair count, hint queue depth, anti-entropy cycle time, plus one end-to-end freshness canary. → *Verify: a dashboard exists and you've seen it move during a test partition.*

## Produce the artifact

Build a one-page **N/W/R decision memo** for a concrete (real or invented) service — for example, a shopping-cart store or a device-telemetry store on a Cassandra/Riak-style database. It must contain:

1. The chosen N, W, R with one sentence of justification each, and the explicit statement "W + R = _, N = _, therefore overlap does/does not hold."
2. A failure table: for 0, 1, and 2 simultaneous node failures, state whether reads and writes still succeed.
3. Strict or sloppy, with the sentence that names what you gave up.
4. The versioning scheme, plus a two-line trace of what happens when two concurrent writes hit the same key.
5. One requirement from the service that you *refused* to put in the quorum store because it needs linearizability, and where it goes instead.
6. Three staleness metrics you will alert on.

If you can fill all six sections without hedging, you own this rung. Keep the memo — rung 10 will have you check it against how Cassandra and Dynamo actually shipped.

## Pitfalls

- **Treating W as "the write goes to W nodes."** It goes to all N; W is when you stop waiting. Consequence: writes that *report failure* may still exist on some replicas and later resurface via repair.
- **Believing W + R > N ⇒ linearizable.** The lesson's core correction. Overlap ≠ ordering. LWW concurrency, partial writes, and read-repair races each break it independently.
- **Running sloppy quorums while reasoning as if they were strict.** During partitions, your W acks may come from zero home replicas. If a design review says "quorum read, so we'll see it," ask "strict or sloppy?" first.
- **LWW as an unexamined default.** Last-write-wins is a data-loss policy with good marketing. It's fine for genuinely immutable or single-writer keys; for anything else, concurrent writes silently vanish — and clock skew picks the victim.
- **Confusing N with cluster size.** Each key has N home replicas selected from the cluster; quorum math is per-key, over those N.
- **Relying on read repair alone for convergence.** Cold keys never get read, so they never get repaired — without anti-entropy, a stale replica can hold a cold key's only surviving old copy forever.
- **Assuming staleness is bounded because the system is "eventually consistent."** Eventual consistency carries no clock. Unmeasured, "eventual" can be arbitrarily long — instrument it.
- **Cranking W and R both to N "for safety."** Now any single slow or dead replica blocks everything, and you've bought availability collapse without gaining linearizability. If you need that much safety, you needed consensus, not bigger quorums.

## Terms used

- **N (replication factor)** — number of replicas holding each key.
- **W (write quorum)** — acks required before a write is reported successful.
- **R (read quorum)** — responses required before a read returns.
- **Quorum condition** — W + R > N; forces read and write sets to intersect.
- **Coordinator** — the node (or client library) that fans a request out to the N replicas and counts acks.
- **Read repair** — writing the newest version back to stale replicas discovered during a read.
- **Anti-entropy** — background pairwise replica synchronization, typically Merkle-tree driven.
- **Merkle tree** — hash tree over key ranges letting two replicas find differences without exchanging full contents.
- **Strict quorum** — W/R counted only from the key's N home replicas.
- **Sloppy quorum** — W/R counted from any reachable nodes during a partition.
- **Hinted handoff** — a stand-in node forwarding writes to the proper home replica once it's reachable.
- **Last-write-wins (LWW)** — conflict "resolution" by highest timestamp; discards concurrent siblings.
- **Version vector** — per-key vector of per-node counters distinguishing concurrent from causally ordered writes (rung 4).
- **Linearizability** — the guarantee that operations appear to execute atomically in a single real-time order, as if on one copy; quorums alone do not provide it.
- **Staleness** — the gap between what a replica returns and the newest acknowledged write.

## Going deeper

- **Kleppmann, DDIA ch. 5**, "Leaderless Replication" section — the canonical treatment of N/W/R, read repair, anti-entropy, sloppy quorums, and "Limitations of Quorum Consistency." This lesson is largely that section, slowed down.
- **Kleppmann, DDIA ch. 9**, "Linearizability" — the precise definition, and the explicit argument for why Dynamo-style quorums fail it (including the read-repair race diagram).
- **DeCandia et al., "Dynamo: Amazon's Highly Available Key-value Store" (SOSP 2007)** — the primary source for sloppy quorums, hinted handoff, Merkle-tree anti-entropy, and vector clocks in production.
- **Bailis et al., "Probabilistically Bounded Staleness"** — the quantitative approach to "how stale is eventually consistent, really."
- **Cassandra documentation on consistency levels** — see how ONE/QUORUM/ALL and `LOCAL_QUORUM` map exactly onto the R/W dial, per query.
- Next rungs: this lesson ends at "quorums can't give you ordering." **L06-L08** build the machine that can — majority intersection reappears as the safety core of Raft and Paxos, now combined with terms/ballots to get one agreed order.

## Check yourself

1. State the quorum condition and, in one sentence, the pigeonhole argument for why it usually yields the latest value on reads.
2. Your N = 3 system runs W = 1, R = 1. A user writes their profile and immediately re-reads it, and sees the old value. Is the system malfunctioning? What would you change if this matters, and what does it cost?
3. Explain the difference between strict and sloppy quorums, and describe the exact window in which a sloppy-quorum system can lose the overlap guarantee despite W + R > N.
4. Give the three independent reasons a strict-quorum system with W + R > N still fails linearizability.
5. Why is read repair insufficient on its own for convergence, and what mechanism plugs the gap?

<details><summary>Answers</summary>

1. W + R > N: a write is acked by some set of W replicas, a read waits for some set of R replicas; since W + R exceeds the total N, the two sets cannot be disjoint, so at least one replica in the read set holds the newest acked write, and version comparison surfaces it.
2. Not malfunctioning — W = 1, R = 1 gives W + R = 2 ≤ 3, so there's no overlap guarantee and stale reads are expected behavior. If read-your-writes matters, raise the thresholds (e.g., W = 2, R = 2), accepting higher latency and lower availability (one down node no longer invisible to both paths) — or handle it at the application layer with session guarantees (rung 3).
3. Strict quorums count W/R only among the key's N home replicas; sloppy quorums accept any reachable nodes as stand-ins during a partition, with hinted handoff forwarding the writes home later. The dangerous window is between a sloppy write's acceptance on stand-in nodes and the completion of hinted handoff: the write's W nodes and a reader's R home replicas can be completely disjoint, so a successful quorum read can miss a successful quorum write.
4. (a) Concurrent writes resolved by last-write-wins: timestamps pick a winner (skewed clocks can pick the earlier-started write) and the loser is silently discarded despite being acknowledged. (b) Partial write success with no rollback: a write landing on fewer than W replicas isn't undone, so it's visible to some readers and not others, and may be resurrected by repair after being reported as failed. (c) Read-repair races: while a value propagates, one reader's quorum can include a fresh node and a later reader's quorum only stale nodes, so the newer value appears and then "un-appears," violating real-time ordering.
5. Read repair only triggers on reads, so keys that are rarely read are never repaired and can stay stale indefinitely — risky if the remaining fresh copies are then lost. Anti-entropy plugs the gap: a background process that pairwise-compares replicas (efficiently, via Merkle trees) and copies missing or newer values regardless of read traffic.

</details>

## TL;DR

- Leaderless quorum systems are defined by three numbers: N replicas per key, W acks to call a write successful, R responses to trust a read.
- W + R > N forces the read set and write set to share a node — a pigeonhole overlap argument, nothing more.
- Writes are sent to all N replicas; W is when you stop waiting — so even "failed" writes can exist on some replicas.
- The W/R dial trades read latency vs write latency vs fault tolerance; W + R ≤ N (e.g., 1/1) is a legal choice that knowingly gives up overlap for speed.
- Stale replicas heal two ways: read repair (on-demand, misses cold keys) and anti-entropy (background Merkle-tree sweeps).
- Sloppy quorums + hinted handoff keep writes available during partitions, but until handoff completes, W + R > N no longer implies overlap.
- Even strict quorums are not linearizable: LWW silently drops concurrent writes, partial writes have no rollback, and read-repair races make values appear then disappear.
- Overlap is a per-operation freshness property; linearizability is a cross-operation ordering property — ordering requires consensus (next three rungs).
- Anything needing "exactly one" (locks, uniqueness, leader election) does not belong in a quorum store.
- Eventual consistency ships without a clock: measure staleness yourself (mismatch rates, hint queues, repair cycle times, freshness canaries).
