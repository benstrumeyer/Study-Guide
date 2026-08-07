# Consensus & Replication — The Route Up

> Ten rungs from "why do we copy data at all" to architect-level judgment about consensus in production systems. Each rung assumes only the rungs below it. Canon for the whole ladder: Kleppmann's *Designing Data-Intensive Applications* ch. 5 and 9, Ongaro & Ousterhout's Raft paper ("In Search of an Understandable Consensus Algorithm"), and Lamport's "Paxos Made Simple."

---

## Rung 1 — Why Copies
**Concepts:** what replication is; the three motivations (fault tolerance, latency/geo-locality, read scaling); replica; node failure vs network failure; why the hard part is *change*, not copying — keeping N copies identical while writes keep arriving; a first look at the consistency-vs-availability tension.

**Handle:** *Copying data is easy; copying data that keeps changing is the entire field.*

Lesson: [L01 — Why Replicate At All](./lessons/L01-why-replicate.md)

## Rung 2 — Follow the Leader
**Concepts:** single-leader (primary/replica) replication; the replication log / change stream (statement-based vs WAL/row-based, conceptually); synchronous vs asynchronous vs semi-synchronous followers; durability-vs-latency tradeoff; setting up new followers from a snapshot; failover: detecting a dead leader, promoting a follower, and the ways failover goes wrong (lost async writes, accidental split brain, timeout tuning).

**Handle:** *One node decides the order of writes; everyone else replays its diary.*

Lesson: [L02 — Single-Leader Replication and Failover](./lessons/L02-single-leader-replication.md)

## Rung 3 — Lag Pathologies
**Concepts:** replication lag; eventual consistency as a weak, unbounded promise; the three classic lag anomalies and the guarantee that fixes each — read-your-writes (read what you just wrote), monotonic reads (time never runs backwards across refreshes), consistent prefix reads (causes before effects); implementation techniques: read-from-leader for recent writers, session/replica pinning, timestamp-gated reads; why cross-device read-your-writes is harder.

**Handle:** *Async replicas are time travelers from the recent past — guarantees are the rules that keep users from noticing.*

Lesson: [L03 — Replication Lag and Read Guarantees](./lessons/L03-replication-lag.md)

## Rung 4 — Many Writers
**Concepts:** multi-leader replication and when it earns its complexity (multi-datacenter, clients with offline writes, collaborative editing); replication topologies; write conflicts as the defining cost; conflict detection and resolution: last-write-wins and why it silently discards data, merge values, application-level resolution, a nod to CRDTs; leaderless replication (Dynamo style): clients write to N replicas directly, versioning with version vectors to tell concurrent from causal.

**Handle:** *The moment two nodes can accept writes, "which write wins?" stops being a bug and becomes your data model.*

Lesson: [L04 — Multi-Leader and Leaderless Replication](./lessons/L04-multi-leader-and-leaderless.md)

## Rung 5 — Counting Votes
**Concepts:** quorum reads and writes; the N/W/R condition W + R > N and why overlap usually yields the latest value; tuning W and R for workload; read repair and anti-entropy as the two catch-up paths; sloppy quorums and hinted handoff (availability over overlap); the limits — why even strict quorums are not linearizable: concurrent writes with LWW, partial write success without rollback, read-repair races; monitoring staleness in leaderless systems.

**Handle:** *W + R > N means the read set and write set must share at least one node — an overlap argument, not a magic spell.*

Lesson: [L05 — Quorums and Their Limits](./lessons/L05-quorums.md)

## Rung 6 — Raft: The Election
**Concepts:** the consensus problem (many nodes, one agreed value/sequence, despite crashes); why majorities: any two majorities intersect; Raft's decomposition — leader election, log replication, safety; server states (follower, candidate, leader); terms as a logical clock; RequestVote RPC; election timeout, randomized timeouts to break split votes; one-vote-per-term; stale-term rejection — any message from an older term is refused, and a deposed leader steps down on seeing a newer term; heartbeats.

**Handle:** *A term is a numbered reign; at most one king per term, and everyone ignores letters stamped with an old reign.*

Lesson: [L06 — Raft Leader Election](./lessons/L06-raft-elections.md)

## Rung 7 — Raft: The Log
**Concepts:** the replicated log and state-machine replication; AppendEntries RPC (also the heartbeat); the consistency check (prevLogIndex/prevLogTerm) and forcing followers to match the leader; commit index and applying to the state machine; Log Matching property; election restriction — voters reject candidates with less up-to-date logs; Leader Completeness; why a leader only commits by counting replicas for *current-term* entries (the figure-8 scenario from the paper); log compaction/snapshots in brief; membership changes — why switching configs naively can create two disjoint majorities, and joint consensus / single-server changes as the fix.

**Handle:** *The log is the truth and the leader is its only author; commit means "a majority has written this sentence down."*

Lesson: [L07 — Raft Log Replication, Commitment, and Membership](./lessons/L07-raft-log-replication.md)

## Rung 8 — Paxos, Qualitatively
**Concepts:** single-decree Paxos from *Paxos Made Simple*: proposers, acceptors, learners; proposal numbers; phase 1 (prepare/promise — an acceptor promises to ignore lower-numbered proposals and reports any value it already accepted) and phase 2 (accept); the key rule — a proposer must adopt the highest-numbered accepted value it hears about; why chosen values stick; dueling proposers and the liveness gap; Multi-Paxos: a stable leader amortizes phase 1 and starts to look like Raft; Raft vs Paxos compared honestly (same majority-overlap safety core, different decomposition); FLP result stated carefully — no deterministic guaranteed termination in a fully async system with one possible crash; safety yes, liveness needs timeouts/randomness.

**Handle:** *Paxos in one line: before proposing your value, ask a majority what they've already promised — and if anyone accepted something, that becomes your value.*

Lesson: [L08 — Paxos Made Simple, Qualitatively](./lessons/L08-paxos-made-simple.md)

## Rung 9 — Leases and Fences
**Concepts:** split brain defined precisely; leases as locks with expiry, granted by a consensus service; why wall clocks and timers lie — GC pauses, VM stalls, network delay mean a node can *believe* it holds a lease it has lost (Kleppmann's stale-lease-holder scenario); why the client checking its own clock can never be sufficient; fencing tokens — a monotonically increasing number issued with each lease grant, validated by the downstream resource, so stale holders' writes are rejected; where the check must live (the storage system, not the client); epoch/generation numbers as the same idea inside replication protocols; STONITH and other split-brain defenses in brief.

**Handle:** *Never trust a node that says "I'm still the leader" — trust the monotonic number stamped on its requests.*

Lesson: [L09 — Leases, Fencing Tokens, and Split Brain](./lessons/L09-leases-fencing-split-brain.md)

## Rung 10 — Theory in Production
**Concepts:** mapping four real systems onto the ladder — etcd: Raft-replicated KV store, linearizable writes through the leader, the machinery under Kubernetes; ZooKeeper: ZAB atomic broadcast (leader-based, epoch numbers ≈ terms), zxid ordering, sessions and ephemeral nodes for locks/election — and why a ZK lock still needs fencing; Postgres streaming replication: single-leader WAL shipping, `synchronous_commit` choosing the sync/async point per transaction, replication slots, stale reads on async replicas; Kafka ISR: partition leader + in-sync replicas, `acks=all` + `min.insync.replicas` as a write quorum, high-water mark as commit index, unclean leader election trading acknowledged writes for availability; the architect's decision frame — when you need consensus vs a single-leader DB vs a quorum store, keeping Raft out of the hot path, and reading any new system's docs by asking "where's the leader, what's the quorum, what's the fencing?"

**Handle:** *Every production system is one of these ladders wearing a costume — find the leader, the quorum, and the fence, and you've read its soul.*

Lesson: [L10 — How etcd, ZooKeeper, Postgres, and Kafka Map to the Theory](./lessons/L10-real-systems-mapping.md)
