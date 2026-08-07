# How etcd, ZooKeeper, Postgres, and Kafka Map to the Theory
> Every production data system is one of the previous nine rungs wearing a costume — learn to find the leader, the quorum, and the fence, and you can read any system's soul from its docs.

**Tier:** 10/10 - Theory in Production | **Lesson handle:** `real-systems-mapping`

## Intuition

You have spent nine rungs building a vocabulary: leaders and followers, replication logs, lag anomalies, quorums and their overlap arguments, terms and elections, commit indexes, prepare/promise, leases and fencing tokens. That vocabulary was not an academic exercise. It is a decoder ring.

Here is the claim this lesson defends: **there are no new ideas in production distributed systems — only the ladder's ideas renamed, recombined, and tuned for a workload.** etcd is Raft with a key-value API bolted on. ZooKeeper is a leader-based atomic broadcast (ZAB) that independently converged on almost everything Raft does, years earlier, with different names. Postgres streaming replication is rung 2 — single-leader log shipping — with a per-transaction dial for the sync/async choice from that rung. Kafka's in-sync replica (ISR) mechanism is a leader-plus-quorum design where the quorum membership itself is managed dynamically, and its high-water mark is a commit index by another name.

Once you see this, documentation stops being a wall of proprietary terminology and becomes a set of answers to three questions you already know how to ask:

1. **Where is the leader?** (Who serializes writes? How is it chosen? What happens when it dies?)
2. **What is the quorum?** (What must acknowledge a write before it is "committed"? Do reads overlap with writes?)
3. **Where is the fence?** (What monotonic number stops a stale leader or stale lock-holder from corrupting state?)

A system that has crisp answers to all three is a consensus-grade system. A system that shrugs at one of them is telling you exactly where it will hurt you — usually during a failover, usually at 3 a.m.

This lesson walks four systems through the decoder ring, then hands you the architect's decision frame: when you actually need consensus, when a boring single-leader database is the right call, and how to keep the expensive machinery out of your hot path.

## What's actually happening

### etcd: Raft with a key-value API

etcd is the most literal mapping on the ladder — it is close to a direct implementation of the Raft paper you studied in rungs 6 and 7, wrapped in a gRPC key-value API. It is the coordination store underneath Kubernetes: every object you `kubectl apply` ends up as a key-value entry whose changes flow through a Raft log.

- **Leader:** a Raft leader, elected exactly as rung 6 described — randomized election timeouts, terms, RequestVote, one vote per term. All writes go through the leader.
- **Log:** every write (a `Put`, a `Delete`, a transaction) becomes an entry in the Raft log. The leader appends, replicates via AppendEntries, and applies to the key-value state machine once the entry is committed — a majority has it. This is rung 7's state-machine replication, verbatim.
- **Quorum:** a majority of the cluster. A 3-node etcd cluster tolerates one failure; a 5-node cluster tolerates two. Writes that reach the leader but not a majority are not committed and can be lost on leader change — which is correct behavior, not a bug: they were never acknowledged.
- **Reads:** here etcd shows you a real menu. Linearizable reads (the default for range requests) are confirmed through the leader's quorum machinery, so you pay a round of coordination for the guarantee that you see the latest committed state. Serializable reads (in etcd's API naming — an unfortunate collision with the transaction-isolation term) may be served locally by any member, which is cheaper but can return stale data — rung 3's lag anomalies, reappearing at the top of the ladder.
- **Fencing:** etcd exposes leases (rung 9's leases, by the same name) and, because every write goes through the Raft log, it can hand out revision numbers that increase monotonically. Systems built on etcd — including Kubernetes' own optimistic concurrency via resource versions — use those monotonic numbers exactly as rung 9's fencing tokens: a stale writer's update is rejected because its number is behind.

The architectural lesson from etcd: it is deliberately small. It holds megabytes-to-a-few-gigabytes of coordination state, not your business data. Every write pays a quorum round trip. That is the cost profile of consensus, and etcd's designers embraced it by scoping the system to data that is worth that cost — cluster membership, configuration, locks, leader election for *other* systems.

### ZooKeeper: ZAB, zxids, and the lock that still needs a fence

ZooKeeper predates Raft and speaks its own dialect, but hold it up against rungs 6-7 and the correspondence is nearly one-to-one.

- **Leader and epochs:** ZooKeeper replicates via ZAB (ZooKeeper Atomic Broadcast). ZAB is leader-based: a leader is elected, and each leader's reign is stamped with an **epoch number** — the same role Raft's *term* plays. Proposals from an old epoch are rejected, just as Raft nodes ignore messages stamped with an old term. Rung 6's "numbered reign" handle applies unchanged.
- **The log and zxids:** every state change is a transaction identified by a **zxid**, a 64-bit number whose high bits are the epoch and low bits are a counter within the epoch. Sort zxids and you get the total order of all writes — this is the replicated log's sequence numbering, made visible in the API. Clients can compare zxids to reason about "did I see a state at least this new?"
- **Quorum:** the leader commits a proposal once a majority of the ensemble has acknowledged it. Majority overlap — rung 5 and 6's core argument — is what guarantees a new leader's history includes everything committed.
- **Sessions and ephemeral nodes:** ZooKeeper's signature primitives. A client holds a session kept alive by heartbeats; **ephemeral znodes** are nodes that vanish when their creating session dies. Combine ephemeral nodes with sequence numbers and you get the classic recipes: leader election (lowest sequential ephemeral node wins) and distributed locks (watch the node ahead of you).
- **The fencing catch:** and here rung 9 comes roaring back. A ZooKeeper lock tells you that *ZooKeeper believes* you hold the lock. But the stale-lease-holder scenario applies in full: your process can win the lock, stall (GC pause, VM freeze), have its session expire, and resume *still believing it holds the lock* while another client has legitimately acquired it. ZooKeeper cannot fix this from its side — the protection must live in the downstream resource. The standard remedy is exactly rung 9's fencing token: use the zxid (or the znode's creation order) as a monotonically increasing number, and have the storage system you are protecting reject requests bearing an older number. **A ZK lock without a fence at the resource is a strong hint, not a guarantee.** Kleppmann's DDIA chapter 9 discussion of locks and fencing is the canonical treatment.

The architectural lesson from ZooKeeper: it shows that consensus systems converge. ZAB and Raft were developed independently, decompose the problem differently on paper, and still end up with a leader, numbered reigns, majority commit, and a totally ordered log — because rungs 6-8 taught you there is essentially one safety core (majority overlap plus "newer reign wins") that any correct design must contain.

### Postgres streaming replication: rung 2, all grown up

Postgres is the reminder that most of the world's replicated data does *not* run on consensus — it runs on single-leader replication, rung 2, engineered to a very high standard.

- **Leader:** one primary accepts all writes. It streams its **write-ahead log (WAL)** — the physical byte-level change log — to replicas, which replay it. This is rung 2's "one node decides the order of writes; everyone else replays its diary," with the diary being the WAL.
- **The sync/async dial:** rung 2 presented synchronous vs asynchronous followers as a design fork. Postgres makes it a *per-transaction setting*: `synchronous_commit` controls how far a commit must propagate before the client gets an acknowledgment — from "not even flushed locally yet" through "flushed on the primary" up to "applied and visible on a synchronous standby." One application can run its money-moving transactions at the strict end and its logging inserts at the loose end, on the same database. This is the durability-vs-latency tradeoff turned into a knob.
- **Replication slots:** the primary tracks each replica's position in the WAL and retains WAL segments until the replica has consumed them, so a slow or briefly disconnected follower can catch up without a full re-clone. This is the bookkeeping that makes rung 2's "set up a new follower from a snapshot, then replay the log from that point" robust in practice.
- **Lag anomalies, alive and well:** reads on an async replica are exactly rung 3. A user who writes to the primary and immediately reads from a replica can miss their own write; two successive reads load-balanced across replicas can go backwards in time. Every mitigation from rung 3 — read-from-primary for recent writers, session pinning, LSN-gated reads (wait until the replica has replayed past the log position of your write) — is a technique Postgres operators actually deploy.
- **Failover — the missing consensus:** core Postgres does not elect leaders. Promotion of a standby is an external decision, made by an operator or by tooling built around Postgres. And that is precisely where rung 2's failover horror stories and rung 9's split brain live: if the failover tooling promotes a standby while the old primary is merely partitioned — not dead — you have two primaries accepting writes. Mature HA setups therefore bring the ladder's upper rungs back in from outside: they use a consensus store to elect the primary and a lease/fencing discipline so an old primary is prevented from taking writes (up to and including STONITH — powering off the old node). The pattern to internalize: **the database does rung 2; something else must do rungs 6 and 9 around it.**

The architectural lesson from Postgres: single-leader replication with no built-in consensus is not a deficiency — it is a division of labor. The database optimizes the data path; the comparatively rare, comparatively slow act of choosing a leader is delegated to a small consensus system. Which is exactly the decision frame at the end of this lesson.

### Kafka ISR: a quorum whose membership is itself managed

Kafka replicates each topic **partition** across brokers, and its design is the most instructive hybrid on the list — leader-based like rung 2, quorum-acknowledged like rung 5, with a commit index like rung 7 and an availability trapdoor that reprises rung 2's failover pathology.

- **Leader:** each partition has one leader broker; producers send to it and (traditionally) consumers fetch from it. Followers replicate by fetching the leader's log — same shape as rung 2.
- **The ISR:** the leader tracks its **in-sync replicas** — the followers that are caught up (within a configured staleness bound). Crucially, the ISR is *dynamic*: a follower that falls behind is removed from the set; when it catches up, it rejoins. Compare with Raft, where the voting membership is fixed until an explicit configuration change (rung 7's membership-change machinery). Kafka instead shrinks the acknowledgment set on the fly — which keeps writes fast when a replica is sick, at the price of subtler durability reasoning.
- **The write quorum:** a producer setting `acks=all` means the leader acknowledges only after all *current ISR members* have the record. The broker-side floor `min.insync.replicas` says the ISR must contain at least that many members for such writes to be accepted at all. Together they form rung 5's W: "this write is not acknowledged until W replicas have it" — with the twist that the set being counted can shrink. If the ISR shrinks below the floor, Kafka refuses acknowledged writes rather than silently weakening the guarantee: choosing consistency over availability, explicitly.
- **High-water mark = commit index:** the high-water mark is the offset up to which all ISR members have replicated. Consumers (by default) can only read up to it. That is rung 7's commit index wearing a Kafka costume: the boundary between "replicated enough to survive a leader failure" and "exists only on some nodes and may be rewritten." On leader failover, log entries beyond the high-water mark on the old leader can be discarded — exactly as uncommitted Raft entries can be overwritten.
- **Unclean leader election — the trapdoor:** if every ISR member is gone, Kafka faces rung 2's cruel failover choice. Wait for an ISR member to return (unavailable, but no acknowledged write is lost) or promote an out-of-sync replica (available again, but acknowledged writes that only lived on the dead ISR members are gone). The setting `unclean.leader.election.enable` names the tradeoff and defaults to the safe side. There is no third option — rungs 1 through 9 told you why.
- **Epochs as fences:** Kafka stamps leadership generations with epoch numbers (leader epochs for partitions, producer epochs for idempotent/transactional producers). Requests carrying a stale epoch are rejected — rung 9's fencing tokens, embedded in the protocol. And Kafka's own controller — the component that decides partition leadership — runs on a Raft-based metadata quorum (KRaft) in modern deployments, having historically used ZooKeeper: consensus at the control plane, leader-plus-ISR on the data plane.

The architectural lesson from Kafka: you can build a high-throughput data path that does *not* run a full consensus protocol per record, by pairing a cheap leader-based data plane with a consensus-backed control plane that decides who leads and fences the deposed. Keep this pattern in your pocket — it is the most common shape of "consensus in production."

### The comparison, side by side

| Question | etcd | ZooKeeper | Postgres streaming | Kafka |
|---|---|---|---|---|
| Where is the leader? | Raft leader, self-elected (terms, randomized timeouts) | ZAB leader, self-elected (epochs) | Primary, chosen by *external* tooling or operator | Per-partition leader, chosen by the controller (consensus-backed control plane) |
| What is the log? | Raft log of KV operations | zxid-ordered transaction log | WAL (physical) | Partition log (the log *is* the product) |
| What must ack a write? | Majority of cluster | Majority of ensemble | Configurable per transaction (`synchronous_commit`), from nothing to sync standbys | Current ISR when `acks=all`, floored by `min.insync.replicas` |
| Commit point | Raft commit index | Quorum-acked proposal | Depends on the dial; async = leader-local | High-water mark |
| Term/epoch analogue | Raft term | ZAB epoch (high bits of zxid) | None built in (timeline IDs exist, but promotion safety is external) | Leader epoch, producer epoch |
| Where is the fence? | Revisions, leases; clients enforce downstream | zxid as token — **you** must enforce it at the resource | Must be added by HA tooling (fencing/STONITH) | Epoch checks inside the protocol |
| Stale reads possible? | Yes, if you opt into serializable (local) reads | Yes — reads are served locally by default (`sync` exists to catch up) | Yes, on async replicas — the rung 3 anomalies | Consumers read only up to high-water mark; follower fetching adds staleness considerations |
| What it's for | Coordination state (small, critical) | Coordination state (small, critical) | Your actual data | High-throughput event streams |

**The same three questions — leader, quorum, fence — fully characterize four systems that look nothing alike on the surface.**

```mermaid
graph TD
    subgraph Ladder["The ladder (rungs 1-9)"]
        R2["Rung 2: single-leader log shipping"]
        R3["Rung 3: lag anomalies & read guarantees"]
        R5["Rung 5: quorum writes W of N"]
        R6["Rung 6: elections, terms/epochs"]
        R7["Rung 7: replicated log, commit index"]
        R9["Rung 9: leases & fencing tokens"]
    end
    ETCD["etcd"]
    ZK["ZooKeeper"]
    PG["Postgres streaming"]
    KAFKA["Kafka ISR"]

    R6 --> ETCD
    R7 --> ETCD
    R9 --> ETCD
    R6 --> ZK
    R7 --> ZK
    R9 -. "fence NOT enforced for you -<br/>use zxid at the resource" .-> ZK
    R2 --> PG
    R3 --> PG
    R9 -. "must be added by<br/>external HA tooling" .-> PG
    R2 --> KAFKA
    R5 --> KAFKA
    R7 --> KAFKA
    R9 --> KAFKA
    R6 -. "outsourced to the<br/>controller quorum" .-> KAFKA
```

**Each production system is a bundle of specific rungs — and the dotted lines mark the rungs a system leaves for YOU to supply.**

> **Common misconception:** "We use ZooKeeper/etcd for locks, so our critical section is safe." No. The consensus service guarantees agreement about *who holds the lock* — it cannot stop a paused, stale process from *acting* as if it still holds it. Rung 9's scenario (GC pause outlives the session, old holder wakes up and writes) applies to every coordination service ever built, because it is a property of the client's execution, not of the service. Safety requires the downstream resource to check a fencing token (zxid, etcd revision, epoch). If your storage layer cannot reject stale tokens, your "distributed lock" is an optimization for reducing contention, not a correctness mechanism.

### The architect's decision frame

With the four dissections done, here is the judgment layer — the part interviews and design reviews actually probe.

**1. Do you need consensus at all?** Consensus is for when the *cost of two nodes disagreeing* is catastrophic and automatic: leader election, distributed locks, cluster membership, configuration that everything else depends on. It is not for your business data path — quorum round trips per operation and small state limits make that a losing proposition. Most applications need consensus only indirectly: their database's HA tooling uses it, their Kubernetes cluster runs on it, their Kafka controller runs on it.

**2. Single-leader DB, quorum store, or consensus system?**
- **Single-leader database (Postgres et al.):** the default for transactional business data. Strongest single-node semantics, mature tooling, and rung 3's lag mitigations are well understood. Accept that failover is the fragile moment and invest there.
- **Leaderless/quorum store (Dynamo-style, rung 4-5):** when write availability across failures and partitions matters more than strict ordering, and your data model tolerates conflict resolution. Accept sloppy semantics; do not pretend W+R>N gives you linearizability (rung 5 told you why it does not).
- **Consensus system (etcd/ZooKeeper):** for the small, critical coordination state — and almost nothing else.

**3. Keep consensus out of the hot path.** The Kafka pattern generalizes: run consensus at the *control plane* (who leads, what is the config, who holds the lease), and let the *data plane* be a cheaper leader-based or quorum-based pipeline that the control plane supervises and fences. If you find a design where every user request transits a Raft quorum, ask hard whether the request data truly needs consensus-grade agreement, or whether only the *leadership over* that data does.

```mermaid
flowchart TD
    START["New system or design decision"] --> Q1{"Is this small, critical<br/>coordination state?<br/>(leases, membership, config,<br/>leader election)"}
    Q1 -- yes --> CONS["Consensus store<br/>(etcd / ZooKeeper)<br/>+ fencing tokens enforced<br/>at every downstream resource"]
    Q1 -- no --> Q2{"Does the data need a single<br/>authoritative write order<br/>and transactions?"}
    Q2 -- yes --> SL["Single-leader database<br/>(e.g. Postgres)<br/>choose sync/async per txn;<br/>failover via external consensus + fence"]
    Q2 -- no --> Q3{"Must writes stay available<br/>through partitions,<br/>and can the app merge conflicts?"}
    Q3 -- yes --> QS["Leaderless quorum store<br/>tune N/W/R; accept rung 5's limits"]
    Q3 -- no --> STREAM["Leader + managed replica set<br/>(Kafka-style: consensus controls<br/>the control plane only)"]
```

**Route the decision by data criticality and write pattern — and notice consensus appears twice: once as a store, once as the hidden supervisor of every other option.**

## The workflow (copy this)

This is the repeatable procedure for reading *any* replicated system's documentation — the one this whole ladder was building toward. Run it whenever you evaluate a new database, queue, or coordination service.

1. **Find the leader.** Search the docs for: leader, primary, master, coordinator. Determine: is there one per cluster, one per shard/partition, or none (leaderless)? → verify: you can state in one sentence who serializes writes for a given key.
2. **Find the reign counter.** Search for: term, epoch, generation, ballot, view, timeline. If it exists, the system knows how to depose stale leaders; note where old-reign requests get rejected. If you cannot find one, treat failover claims with suspicion. → verify: you can name the field and who checks it.
3. **Find the commit rule.** Search for: ack, quorum, ISR, majority, commit, high-water mark, `synchronous_commit`-style dials. Determine exactly what must happen before the client is told "written." → verify: you can answer "if the leader dies one millisecond after acking my write, is it durable?" with yes/no/depends-on-setting, and name the setting.
4. **Find the read path.** Ask: do reads go through the same machinery as writes (linearizable), or can they be served from any replica (stale)? Which is the default? → verify: you can name the rung 3 anomalies possible under the default config.
5. **Find the fence.** Ask: when the system hands out a lock/lease/leadership, what monotonic number accompanies it, and *which component rejects stale numbers*? If the answer is "the client is expected to behave," you have found the gap you must close. → verify: you can describe the stale-holder scenario and point to the line of defense.
6. **Find the trapdoors.** Search for the availability escape hatches: unclean/forced election, sloppy quorum, async fallback, "allow stale." Each one is a documented trade of a rung-level guarantee for uptime. → verify: you can say which guarantee each trapdoor sells and what the failure story looks like.
7. **Write it down as a dissection sheet** (next section) while it is fresh. The discipline of filling every row is what catches the gap you would otherwise discover in an incident.

## Produce the artifact

Produce a **system dissection sheet** for one real system *not* covered above — good candidates: MongoDB replica sets, Redis Sentinel/Cluster, CockroachDB, Consul, RabbitMQ quorum queues, NATS JetStream. Use the system's official documentation as your source, and refuse to leave a cell blank — "the docs don't say" is itself a finding worth writing down.

Template (markdown table, one sheet per system):

```markdown
# Dissection: <system name> (docs version/date consulted)

| Question | Answer | Rung |
|---|---|---|
| Who serializes writes? (leader? per what unit?) | | 2/4 |
| How is the leader chosen? (built-in consensus? external?) | | 6 |
| Reign counter? (term/epoch/etc — name the field) | | 6 |
| What acks a write before the client hears "ok"? | | 5/7 |
| Commit point name (commit index / HWM / ...) | | 7 |
| Can acked writes be lost? Under exactly what settings/failure? | | 2/5 |
| Default read path — stale possible? Which anomalies? | | 3 |
| Fencing: what token, who checks it? | | 9 |
| Availability trapdoors (name the settings) | | 1-9 |
| Verdict: what would I trust it with, and what not? | | — |
```

Acceptance criteria for the artifact:
- Every row cites where in the docs you found the answer (page/section name).
- The "can acked writes be lost" row names concrete settings, not vibes.
- The verdict row makes a falsifiable claim ("I would not use X for distributed locking without a downstream fence, because...").

Do two sheets and compare them side by side, and you will feel the decoder ring click: different vocabulary, same nine rungs.

## Pitfalls

- **Trusting a lock without a fence.** The most consequential production mistake in this space. ZooKeeper/etcd/Redis-based locks all share it: the coordination service's opinion about lock ownership cannot bind a paused client. The check must live in the resource being protected. (Rung 9, always rung 9.)
- **Reading "quorum" as "linearizable."** Kafka `acks=all`, Dynamo-style W+R>N, and Mongo-style write concerns all describe *durability* quorums. Rung 5 showed the gap between quorum overlap and linearizability; do not assume the marketing term closes it.
- **Assuming replicas are read-equivalent.** Postgres async replicas, etcd serializable reads, and ZooKeeper's locally served reads all reintroduce rung 3's anomalies. If the read path bypasses the commit machinery, budget for staleness or gate reads on a log position.
- **Confusing the control plane's guarantees with the data plane's.** "Kafka uses Raft" (via KRaft) is true of its *metadata*. Your records live under leader+ISR rules, whose guarantees are set by `acks` and `min.insync.replicas`, not by Raft.
- **Treating failover as free because it is automatic.** Automatic election shrinks the outage window, but every failover is still a run of rung 6 (who wins?) plus rung 2 (what un-replicated writes die?) plus rung 9 (is the old leader fenced?). Rehearse it; do not discover the answers in production.
- **Putting big or hot data in the consensus store.** etcd and ZooKeeper are sized and tuned for coordination state. Using them as a general database saturates the quorum path and destabilizes the thing your whole platform leans on.
- **Ignoring the trapdoor settings until an incident flips them.** `unclean.leader.election.enable`, forced promotion scripts, sloppy-quorum modes: decide your position on each *before* the 3 a.m. page, and write it down.

## Terms used

- **ISR (in-sync replicas):** Kafka's dynamically maintained set of followers considered caught up with the partition leader; the acknowledgment set for `acks=all`.
- **High-water mark:** the partition offset up to which all ISR members have replicated; Kafka's commit index — consumers read only up to it by default.
- **`min.insync.replicas`:** broker/topic setting: the minimum ISR size required for `acks=all` writes to be accepted; the floor of Kafka's write quorum.
- **Unclean leader election:** electing a non-ISR (out-of-date) replica as partition leader; restores availability at the cost of acknowledged writes.
- **ZAB:** ZooKeeper Atomic Broadcast — ZooKeeper's leader-based replication protocol; plays the role Raft plays in etcd.
- **zxid:** ZooKeeper's 64-bit transaction id: epoch in the high bits, per-epoch counter in the low bits; totally orders all state changes and doubles as a fencing token.
- **Ephemeral znode:** a ZooKeeper node deleted automatically when its creating session ends; building block for locks and leader election recipes.
- **WAL (write-ahead log):** Postgres's physical change log; the "diary" shipped to standbys in streaming replication.
- **`synchronous_commit`:** Postgres setting (per-transaction capable) choosing how far a commit propagates before acknowledgment — the sync/async dial from rung 2.
- **Replication slot:** primary-side bookkeeping that retains WAL until a given replica has consumed it.
- **STONITH:** "shoot the other node in the head" — forcibly powering off a possibly-alive old primary so it cannot cause split brain.
- **Control plane vs data plane:** the machinery that decides *who leads and what the config is* (small, consensus-grade) vs the machinery that *moves the data* (big, cheaper guarantees).
- **KRaft:** Kafka's Raft-based metadata/controller quorum, replacing the historical ZooKeeper dependency for the control plane.

## Going deeper

- **Kleppmann, DDIA ch. 9** — the canonical treatment of linearizability, the lock/fencing discussion, and how ZooKeeper-style total order broadcast relates to consensus. Read it now that you have the ladder; it will read like a summary.
- **Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm"** — reread section by section and annotate each mechanism with the etcd behavior it explains. The paper becomes an etcd operations manual.
- **Lamport, "Paxos Made Simple"** — after this lesson, reread with the question "what does Multi-Paxos share with ZAB and Raft?" and watch the single safety core surface in all three.
- **Kleppmann, "How to do distributed locking"** (blog essay) — the fencing-token argument applied to a real lock implementation debate; the sharpest short piece on rung 9 in the wild.
- **The systems' own docs:** etcd's API guarantees documentation; the ZooKeeper programmer's guide (recipes chapter); the Postgres high-availability chapter; Kafka's replication design documentation. Read each *with the dissection sheet open* — that is the exercise.
- **Next ladders from here:** transactions and isolation levels (DDIA ch. 7), linearizability vs causal consistency in depth, and CRDTs for the coordination-free end of the spectrum.

## Check yourself

1. For each of the four systems, name its term/epoch analogue and the component that rejects stale-reign requests. Which of the four leaves the most fencing work to you?
2. A producer writes to Kafka with `acks=all`, `min.insync.replicas=2`, replication factor 3. The write is acknowledged; the leader then crashes. Under what condition is the write safe, and what setting could still lose it?
3. Your app writes to Postgres, then immediately reads from an async replica and sometimes misses its own write. Name the anomaly, the rung it comes from, and two concrete mitigations.
4. Why is "we hold a ZooKeeper lock" insufficient to protect a shared file store, and what exactly must the file store do to close the gap?
5. A teammate proposes routing every user request through etcd "for consistency." Give the two-part argument (cost and scope) for why that is the wrong layer, and describe the control-plane/data-plane split you would propose instead.

<details><summary>Answers</summary>

1. etcd: Raft term, enforced inside Raft — peers reject old-term RPCs. ZooKeeper: ZAB epoch (high bits of the zxid), enforced by the ensemble rejecting old-epoch proposals. Postgres: nothing built-in for promotion safety — external HA tooling must supply fencing (this is the one that leaves the most to you, alongside ZooKeeper's client-side lock fencing). Kafka: leader epoch (and producer epoch), enforced by brokers rejecting stale-epoch requests. Best answers note *two* gaps: Postgres has no internal fence at all, and ZooKeeper fences its own protocol but not your downstream resources.
2. Acknowledgment required all current ISR members (at least 2) to have the record, so at least one surviving ISR member has it, and electing a new leader from the ISR preserves it. It can still be lost if *all* ISR members fail and `unclean.leader.election.enable` allows a non-ISR replica — which never saw the write — to become leader.
3. Read-your-writes violation (rung 3, replication lag). Mitigations: route that user's reads to the primary for a window after their write; pin the session to one replica; gate reads on a WAL position — wait until the replica has replayed past the LSN of the user's commit before serving the read.
4. The lock only records ZooKeeper's view of ownership. The client can stall (GC pause, VM freeze), its session can expire, another client can acquire the lock — and the first client resumes acting on a lock it no longer holds. The file store must require a fencing token (e.g., the lock's zxid) with every request and reject any request whose token is lower than the highest it has already seen.
5. Cost: every etcd write is a quorum round trip and etcd is sized for small coordination state — putting the request path through it caps throughput at the consensus quorum and endangers everything else that depends on etcd. Scope: user request data does not need consensus-grade agreement; only *leadership and configuration over* the serving system does. Proposal: keep consensus in the control plane (elect the serving leader, hold leases, issue fencing tokens via etcd), and run the data path as a leader-based pipeline that the control plane supervises and fences — the Kafka/KRaft pattern.

</details>

## TL;DR

- Every production system answers three questions: **where is the leader, what is the quorum, where is the fence.** Systems that dodge one are telling you where they will fail.
- **etcd** = Raft, literally: terms, majority commit, linearizable writes; use it only for small coordination state; opt-in local reads are stale.
- **ZooKeeper** = ZAB: epochs ≈ terms, zxids totally order the log; ephemeral nodes give locks and elections — but a ZK lock still needs a fencing token (the zxid) checked *by the resource*.
- **Postgres streaming** = rung 2 at industrial strength: WAL shipping, `synchronous_commit` as a per-transaction sync/async dial, replication slots; async replicas exhibit every rung 3 anomaly; leader election and fencing must come from outside.
- **Kafka** = leader + dynamic quorum: ISR is the ack set, `acks=all` + `min.insync.replicas` is W, the high-water mark is the commit index, leader/producer epochs are fences, and unclean leader election is the documented trapdoor that trades acked writes for availability.
- Consensus belongs in the **control plane** (who leads, who holds the lease); keep it out of the per-request hot path.
- Locks from any coordination service are advisory until the **downstream resource checks a monotonic token.**
- When evaluating a new system, fill in the **dissection sheet** — leader, reign counter, commit rule, read path, fence, trapdoors — and refuse to leave a row blank.
