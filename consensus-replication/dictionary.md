# Consensus & Replication — The Route Up — Dictionary

Every term used across all ten lessons, defined in plain English — look here first when a word feels slippery.

---

- **acks=all (Kafka)**: A Kafka producer setting requiring the partition leader to wait until all in-sync replicas have the write before acknowledging. Combined with `min.insync.replicas`, it forms Kafka's version of a write quorum.

- **Acceptor (Paxos)**: A node in Paxos that votes on proposals. It promises to ignore proposals numbered lower than any it has already seen, and reports any value it has already accepted — this is what makes chosen values stick.

- **Anti-entropy**: A background process in leaderless systems that compares replicas and copies over missing data. Slower than read repair but catches values that are rarely read.

- **AppendEntries RPC**: The Raft message a leader sends to replicate log entries to followers; sent empty, it doubles as the heartbeat. It carries the consistency check (prevLogIndex/prevLogTerm) that forces follower logs to match the leader's.

- **Asynchronous replication**: The leader acknowledges a write without waiting for followers to confirm it. Fast, but writes acknowledged only by the leader can be lost if it dies before followers catch up.

- **Candidate (Raft)**: The server state entered when a follower's election timeout fires: it increments its term, votes for itself, and sends RequestVote RPCs. It becomes leader on a majority of votes, or steps back to follower on discovering a higher term or a legitimate leader.

- **Commit index (Raft)**: The highest log index known to be safely replicated on a majority. Entries up to the commit index are applied to the state machine; entries beyond it may still be discarded.

- **Consensus**: The problem of getting a group of nodes to agree on a single value (or a single sequence of values) despite crashes and network faults. The safety core of every solution is the same: any two majorities intersect.

- **Consistent prefix reads**: The guarantee that if writes happen in a causal order, readers see them in that order — you never see the answer before the question. Violated when different partitions replicate at different speeds.

- **CRDT (conflict-free replicated data type)**: A data structure designed so that concurrent updates on different replicas can always be merged automatically into the same result, without a central decider. One principled answer to multi-leader write conflicts.

- **Dueling proposers**: The Paxos liveness failure where two proposers keep issuing higher-numbered proposals that invalidate each other's earlier phase, so no value is ever chosen. Safety is never violated; progress just stalls until one backs off (in practice, until a stable leader emerges).

- **Election restriction (Raft)**: Voters refuse to vote for a candidate whose log is less up-to-date than their own (compared by last entry's term, then length). This is how Raft guarantees a new leader already holds every committed entry.

- **Election timeout (Raft)**: How long a follower waits without hearing from a leader before starting an election. Timeouts are randomized per server so elections rarely collide in split votes.

- **Ephemeral node (ZooKeeper)**: A ZooKeeper entry that is automatically deleted when its creating client's session ends. The building block for locks and leader election — with the caveat that the lock holder still needs a fencing token to be safe.

- **Epoch / generation number**: A monotonically increasing number identifying which "reign" a message or leader belongs to, used inside replication protocols to reject stale actors. Raft terms, ZAB epochs, and fencing tokens are all this one idea.

- **etcd**: A key-value store that replicates every write through Raft, giving linearizable writes through the leader. It is the coordination store underneath Kubernetes.

- **Eventual consistency**: The weak promise that if writes stop, replicas will converge — with no bound on when. It says nothing about what reads return in the meantime.

- **Failover**: Promoting a follower to leader after the old leader is declared dead. The classic failure modes: lost asynchronous writes, two nodes both believing they are leader (split brain), and timeout tuning that triggers promotions during ordinary slowness.

- **Fencing token**: A monotonically increasing number issued with each lease or lock grant. The downstream resource — not the client — checks the token and rejects requests carrying an older number, so a node holding an expired lease cannot corrupt anything.

- **Figure-8 scenario (Raft)**: The Raft paper's example showing why a leader may not count replicas to commit entries from *previous* terms: an old-term entry can reach a majority and still be overwritten later. A leader only commits by counting replication of a current-term entry, which indirectly commits everything before it.

- **FLP result**: The impossibility theorem stating that in a fully asynchronous system where even one node may crash, no deterministic protocol can guarantee consensus terminates. Real systems keep safety unconditional and buy liveness with timeouts and randomness.

- **Follower (Raft)**: The passive server state: it answers RPCs from leaders and candidates and resets its election timeout on each valid heartbeat. All servers start here.

- **Heartbeat**: A periodic message from the leader (in Raft, an empty AppendEntries) that tells followers a leader is alive and suppresses new elections.

- **High-water mark (Kafka)**: The offset up to which all in-sync replicas have replicated a partition; consumers only read below it. Kafka's analogue of the Raft commit index.

- **Hinted handoff**: The companion to sloppy quorums: when a stand-in node accepts writes for an unreachable home node, it hands them back once the home node recovers.

- **ISR (in-sync replicas, Kafka)**: The set of replicas of a Kafka partition that are currently caught up with the leader. Only ISR members are eligible to become leader without losing acknowledged writes.

- **Joint consensus**: Raft's mechanism for membership changes: a transition period during which decisions require majorities of *both* the old and new configurations, so no moment exists where two disjoint majorities could elect two leaders. Single-server-at-a-time changes are the simpler alternative.

- **Last-write-wins (LWW)**: Resolving conflicting writes by keeping the one with the latest timestamp. Simple and popular, but it silently discards concurrent writes — data loss disguised as tidiness.

- **Leader Completeness (Raft)**: The safety property that once an entry is committed, every leader of every later term contains it. Enforced by the election restriction.

- **Leaderless replication**: The Dynamo style: clients (or a coordinator) send writes to N replicas directly, with no node in charge of write order. Reads and writes use quorums, and versioning distinguishes concurrent from causal updates.

- **Lease**: A lock with an expiry time, granted by a coordination service so a crashed holder cannot block others forever. Dangerous on its own: a paused or partitioned node can keep acting on a lease it has already lost, which is why leases need fencing tokens.

- **Linearizability**: The strong guarantee that operations appear to take effect atomically at some instant between their start and end — as if there were a single copy. Even strict quorums do not provide it, thanks to LWW conflicts, partial write failures, and read-repair races.

- **Log compaction / snapshot (Raft)**: Discarding the log prefix that is already applied, replacing it with a snapshot of the state machine, so the log doesn't grow without bound and slow followers can be caught up from the snapshot.

- **Log Matching property (Raft)**: If two logs contain an entry with the same index and term, the logs are identical up through that entry. Maintained by the AppendEntries consistency check.

- **min.insync.replicas (Kafka)**: The minimum number of in-sync replicas that must have a write before an `acks=all` produce succeeds. This is the W of Kafka's quorum.

- **Monotonic reads**: The guarantee that once you've seen a value, later reads never show an earlier state — time doesn't run backwards across page refreshes. Usually implemented by pinning a user's reads to one replica.

- **Multi-leader replication**: More than one node accepts writes, each replicating to the others. Earns its complexity in multi-datacenter setups, offline-capable clients, and collaborative editing — and its defining cost is write conflicts.

- **Multi-Paxos**: Running Paxos for a sequence of values with a stable leader that amortizes phase 1 across many decisions. At that point it structurally resembles Raft — same majority-overlap safety core, different decomposition.

- **N / W / R (quorum condition)**: N replicas hold the data, writes must be confirmed by W of them, reads consult R. If W + R > N, every read set overlaps every write set in at least one node, so a read usually sees the latest write. An overlap argument, not a magic spell.

- **Paxos (single-decree)**: Lamport's consensus protocol for choosing one value. Phase 1 (prepare/promise): a proposer asks a majority of acceptors to promise to ignore lower-numbered proposals and to report any value already accepted. Phase 2 (accept): the proposer proposes — but must adopt the highest-numbered accepted value it heard about, which is why chosen values stick.

- **Proposal number (Paxos)**: The unique, totally ordered number attached to each Paxos proposal, playing roughly the role Raft terms play: acceptors ignore anything numbered lower than what they've promised.

- **Quorum**: Any subset of replicas large enough that two such subsets must overlap — usually a majority. The overlap is what carries information from one decision to the next.

- **Raft**: The consensus algorithm designed for understandability, decomposed into leader election, log replication, and safety. A strong leader is the sole author of the log; a majority quorum backs every election and every commit.

- **Read repair**: Fixing stale replicas at read time: when a quorum read returns differing versions, the reader writes the newest value back to the out-of-date replicas.

- **Read-your-writes**: The guarantee that after you write, your own subsequent reads include that write. Implemented by reading recent writers from the leader, session pinning, or timestamp-gated reads — and notably harder across a user's multiple devices.

- **Replica**: Any node holding a copy of the data. Copying data is easy; keeping N copies identical while writes keep arriving is the entire field.

- **Replication lag**: The delay between a write landing on the leader and appearing on an asynchronous follower. Normally sub-second; under load or network trouble, unbounded — and the source of the classic read anomalies.

- **Replication log**: The ordered record of changes a leader ships to its followers — conceptually either the SQL statements themselves (statement-based) or the resulting low-level row changes (WAL/row-based). Followers replay it to stay identical.

- **Replication slot (Postgres)**: A Postgres mechanism making the leader retain WAL until a given replica has consumed it, so a slow or disconnected follower doesn't permanently fall behind — at the cost of disk growth on the leader.

- **RequestVote RPC**: The Raft message a candidate sends to gather votes. Each server grants at most one vote per term, first-come-first-served, subject to the election restriction.

- **Semi-synchronous replication**: One follower is synchronous and the rest asynchronous, guaranteeing an up-to-date copy exists on at least two nodes without paying full synchronous latency on every follower.

- **Single-leader replication**: One node (the leader/primary) accepts all writes and decides their order; followers replay its replication log. The dominant design in relational databases.

- **Sloppy quorum**: Accepting writes on reachable nodes that aren't the designated N "home" nodes during a partition — availability bought by giving up the overlap guarantee, so a later quorum read may miss the write until hinted handoff completes.

- **Split brain**: Two nodes simultaneously believing they are the leader and both accepting writes, diverging the data. Caused by failover on an imperfect failure detector; defended against with epochs/fencing, majority quorums, and STONITH.

- **Split vote (Raft)**: An election where no candidate gets a majority because votes divided. Raft resolves it by having each server wait a randomized timeout before retrying, so one candidate usually gets ahead.

- **State machine replication**: The pattern under all of this: if every node applies the same deterministic operations in the same order, every node ends in the same state. Consensus's real job is agreeing on that order.

- **STONITH ("shoot the other node in the head")**: A split-brain defense that forcibly powers off or isolates the old leader before promoting a new one, ensuring at most one is actually running.

- **synchronous_commit (Postgres)**: The Postgres setting choosing, per transaction, how far a commit must replicate before being acknowledged — from leader-only through flushed-on-a-synchronous-standby. The sync/async dial exposed as a knob.

- **Synchronous replication**: The leader waits for a follower to confirm a write before acknowledging it. Durable but fragile: one slow or dead synchronous follower stalls all writes, which is why fully synchronous setups are rare.

- **Term (Raft)**: A monotonically increasing number acting as a logical clock: each term has at most one leader, and any message stamped with an older term is refused. A deposed leader discovering a newer term steps down immediately.

- **Unclean leader election (Kafka)**: Allowing a replica that was *not* in sync to become partition leader when no ISR member is available. Restores availability at the cost of throwing away acknowledged writes — off by default for a reason.

- **Version vector**: A per-replica counter set attached to values in leaderless systems, letting the system tell whether two versions are causally ordered (one supersedes the other) or concurrent (both must be kept or merged).

- **WAL (write-ahead log)**: The append-only log of low-level changes a database writes before applying them, for crash recovery. Shipping it to followers is the basis of physical replication, e.g. Postgres streaming replication.

- **Write conflict**: Two leaders (or replicas) concurrently accepting different writes to the same data. The defining cost of multi-leader and leaderless designs; resolved by LWW, merging, application logic, or CRDTs.

- **ZAB (ZooKeeper Atomic Broadcast)**: ZooKeeper's leader-based replication protocol, with epoch numbers playing the role of Raft terms and zxids providing a total order of updates. Different lineage from Raft, same shape.

- **zxid (ZooKeeper)**: ZooKeeper's 64-bit transaction id combining an epoch with a counter, giving every state change a globally ordered identifier.
