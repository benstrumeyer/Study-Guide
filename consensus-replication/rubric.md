# Consensus & Replication — Rate Yourself 1-10

> Read each level top to bottom. Your level is the highest one where *every* descriptor is true of you. Be honest — the ladder only works if you start on the right rung.

## Level 1 — Why Copies
- You can explain, without looking it up, the three reasons to replicate data: surviving machine failure, putting data close to users, and scaling reads.
- You know a "replica" is a full copy of the data and can say why keeping copies identical is the hard part.
- You could not yet describe how any real database actually keeps replicas in sync.

## Level 2 — Follow the Leader
- You can draw single-leader (primary/replica) replication from memory: writes go to one node, followers apply the change stream.
- You can explain the difference between synchronous and asynchronous replication and the durability-vs-latency tradeoff each makes.
- You can describe what a failover is and name at least one thing that can go wrong during one (e.g. lost writes from an async follower).

## Level 3 — Lag Pathologies
- You can explain replication lag and why "eventual consistency" is a deliberately vague promise.
- You can describe read-your-writes and monotonic reads from memory, including a concrete user-visible symptom of each being violated (e.g. your own comment vanishing, or time appearing to move backwards on refresh).
- You can name at least one implementation technique for each guarantee (e.g. read your own writes from the leader; pin a user's reads to one replica).

## Level 4 — Many Writers
- You can explain when multi-leader replication is worth its complexity (multi-datacenter, offline clients) and why write conflicts are its defining problem.
- You can describe last-write-wins conflict resolution and explain why it silently drops data.
- You can sketch leaderless (Dynamo-style) replication: clients write to several replicas directly, and reads reconcile stale copies.

## Level 5 — Counting Votes
- You can state the quorum condition W + R > N and explain *why* overlapping read and write sets usually let a read see the latest write.
- You can explain read repair and anti-entropy as the two ways stale replicas catch up in leaderless systems.
- You can name at least three ways strict quorums still fail to guarantee linearizability (e.g. sloppy quorums, concurrent writes with LWW, a write that partially succeeded).
- You know a sloppy quorum plus hinted handoff trades consistency for write availability, and can say when that trade is acceptable.

## Level 6 — Raft: The Election
- You can explain what problem consensus solves and why a majority (not "all nodes") is the right vote threshold.
- You can walk through a Raft leader election from memory: terms, the follower/candidate/leader states, RequestVote, and why randomized election timeouts break split votes.
- You can explain why a node rejects any message from an older term, and what happens when a deposed leader comes back.

## Level 7 — Raft: The Log
- You can trace a write through Raft end to end: leader appends, AppendEntries fans out, entry commits once replicated on a majority, commit index advances, state machines apply.
- You can state the Log Matching and Leader Completeness properties in your own words and explain the election restriction (voters refuse candidates with less up-to-date logs).
- You can explain why a new leader never commits entries from previous terms by counting replicas alone (the figure-8 scenario), and how committing a current-term entry fixes it.
- You can describe why one-at-a-time membership changes (or joint consensus) are needed to avoid two disjoint majorities.

## Level 8 — Paxos, Qualitatively
- You can describe single-decree Paxos qualitatively: proposers, acceptors, the prepare/promise and accept phases, and why a proposer must adopt the highest-numbered value already accepted.
- You can explain how Multi-Paxos amortizes phase 1 into something that looks a lot like a stable leader.
- You can compare Raft and Paxos honestly: same safety core (two majority-quorum rounds, proposal ordering), different decomposition and understandability goals.
- You can state what the FLP result does and doesn't say (no *guaranteed* termination with async networks and one faulty process — safety is still achievable, liveness needs timing assumptions).

## Level 9 — Leases and Fences
- You can explain split brain precisely — two nodes both believing they hold a role — and name the mechanisms that prevent or defang it.
- You can explain why a lease is a lock with a timer, why process pauses (GC, VM stalls) make lease-holders dangerous, and reproduce Kleppmann's stale-lease-holder scenario from memory.
- You can explain fencing tokens: a monotonically increasing number issued with each lease, checked by the storage/downstream system, so a stale holder's writes are rejected.
- You know why "the node checks its own clock" is never sufficient protection, and where the fencing check must live (the resource, not the client).

## Level 10 — Theory in Production
- You can map real systems onto the theory without notes: etcd as a Raft-replicated KV store, ZooKeeper's ZAB as a leader-based atomic broadcast, Postgres streaming replication as single-leader WAL shipping (with `synchronous_commit` picking the sync/async point), Kafka ISR as a leader-follower quorum with the high-water mark as its commit index.
- You can say what each of those systems does *not* give you (e.g. Postgres async replicas can serve stale reads; Kafka with `unclean.leader.election` can lose acknowledged writes; a ZooKeeper lock without fencing is unsafe).
- Given a design problem — leader election for a job scheduler, cross-region writes, a distributed lock — you choose between consensus service, single-leader DB, and quorum store, and can defend the choice in terms of failure modes, not vibes.
- You can spot consensus misuse: putting Raft in the hot path where a single-leader design suffices, or trusting a quorum read to be linearizable when it is not.
