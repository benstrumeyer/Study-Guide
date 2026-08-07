# Consensus & Replication

> From "copy the data twice" to Raft, Paxos, and fencing tokens — a 10-rung ladder through how distributed systems agree on anything.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Why Replicate At All](./lessons/L01-why-replicate.md) | Copying data is easy; copying data that keeps changing is the entire field. |
| 2 | [Single-Leader Replication and Failover](./lessons/L02-single-leader-replication.md) | One node orders all writes, everyone else replays its diary — and the hard part is the day the diarist dies. |
| 3 | [Replication Lag and Read Guarantees](./lessons/L03-replication-lag.md) | Async replicas serve the recent past; read-your-writes, monotonic reads, and consistent prefix are the contracts that stop users from noticing. |
| 4 | [Multi-Leader and Leaderless Replication](./lessons/L04-multi-leader-and-leaderless.md) | Once multiple nodes accept writes, conflicts become a permanent design dimension: decide in advance which write wins — or how to keep both. |
| 5 | [Quorums and Their Limits](./lessons/L05-quorums.md) | W + R > N guarantees overlap on at least one node — and knowing why "usually latest" is not "always" is the entire skill. |
| 6 | [Raft Leader Election](./lessons/L06-raft-elections.md) | How a cluster with no boss elects exactly one — numbered terms, randomized timeouts, and overlapping majorities. |
| 7 | [Raft Log Replication, Commitment, and Membership](./lessons/L07-raft-log-replication.md) | How a leader forces followers' logs to mirror its own, what "committed" really means, and how to change the cluster without splitting it. |
| 8 | [Paxos Made Simple, Qualitatively](./lessons/L08-paxos-made-simple.md) | Before proposing your value, ask a majority what they've promised — and if anyone accepted something, that becomes your value. |
| 9 | [Leases, Fencing Tokens, and Split Brain](./lessons/L09-leases-fencing-split-brain.md) | A node can sincerely believe it's still leader; the only cure is a monotonic number checked by the protected resource itself. |
| 10 | [How etcd, ZooKeeper, Postgres, and Kafka Map to the Theory](./lessons/L10-real-systems-mapping.md) | Every production system is one of the previous nine rungs wearing a costume — find the leader, the quorum, and the fence. |
