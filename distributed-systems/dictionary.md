# Distributed Systems Fundamentals — When the Network Stops Being Invisible — Dictionary

Every term used across all ten lessons, defined in plain English — look here first when a word feels slippery.

---

- **Acknowledgment (ack)**: A confirmation message that a request was received. Necessary to progress but never sufficient to confirm the action was actually performed — the ack itself can be lost.

- **Asynchronous network**: A network model with no bound on message delay. The FLP impossibility result applies here, meaning no deterministic protocol can guarantee consensus in this model even with just one faulty node.

- **Asynchronous replication**: Acknowledging a write before replicas confirm it. Trades consistency for lower write latency — a follower can lag behind, and an acknowledged write may be lost on leader failure.

- **At-least-once**: A delivery semantic where a message is guaranteed not to be lost but may be delivered more than once. The honest default for reliable messaging; callers must be prepared for duplicates.

- **At-most-once**: A delivery semantic where a message may be lost but is never duplicated. Achieved by sending once without retry; acceptable when loss is tolerable and duplication is worse.

- **Atomic check-and-act**: Performing the "have I seen this key?" check and the resulting effect as one indivisible operation, so two concurrent duplicate deliveries cannot both execute. Usually requires a conditional write or database transaction.

- **Availability (CAP)**: The property of responding to every request even during a partition, possibly returning stale data. A system choosing availability over consistency keeps serving reads and writes but risks diverging replicas.

- **Blast radius**: The scope of damage when a component or decision fails — who is affected, what services break downstream, and how long recovery takes. Minimizing blast radius is a first-class design concern.

- **CAP theorem**: The result that during a network partition a system must choose between availability and consistency; it cannot guarantee both simultaneously. Commonly misquoted as "pick any two of three," but latency is not one of the three properties.

- **Cascading failure**: A failure that propagates as one overloaded or hung component drags down its callers, which then drag down their callers. Timeouts, circuit breakers, and retry budgets are the primary defenses.

- **Causal consistency**: A consistency model guaranteeing that causally related operations are seen in causal order on every node, while allowing concurrent operations to appear in different orders on different nodes.

- **Causality**: The cause-and-effect ordering of events — if A could have influenced B, B must come after A. A correct distributed system preserves causality even when wall-clock order is unknown.

- **Circuit breaker**: A pattern that stops calling a clearly-failing dependency for a cooldown period (open state), then probes cautiously to see if it recovered (half-open state), failing fast in the meantime rather than piling up blocked threads.

- **Clock drift**: The gradual divergence of two physical clocks running at slightly different rates. Even well-synchronized machines drift enough to make timestamp ordering unreliable over short intervals.

- **Clock skew**: The instantaneous difference between two machines' clocks at a given moment. A write on machine A timestamped later than a write on machine B may actually have happened first in real time.

- **Coherence (design)**: The property of a system whose failure handling, delivery semantics, ordering guarantees, consistency model, replication topology, and consensus choices reinforce rather than contradict each other.

- **Commit**: The point at which a log entry is durably agreed upon by a majority of nodes and may be safely applied to state. Before commit, an entry is tentative and may be rolled back.

- **Common knowledge**: A state where all parties know a fact, know that the others know it, know that the others know that they know it, and so on without end. The Two Generals Problem shows this is unattainable over an unreliable network.

- **Concurrent events**: Two events where neither happened-before the other — they could have happened at the same logical moment with no causal relationship. Wall clocks cannot reveal concurrency; vector clocks can.

- **Conditional write / unique constraint**: Storage mechanisms that enforce atomic deduplication by failing a second write of the same key. Used to make at-least-once delivery produce exactly-once effect.

- **Consensus**: The problem of getting a group of machines to agree on a single value or an ordered sequence of values despite crashes and lost messages. Raft and Paxos are the canonical algorithms.

- **Consistency (CAP)**: The property of every read seeing the most recent write, achieved if necessary by refusing requests during a partition rather than returning potentially stale data.

- **Consistency model**: The contract between a storage system and its application defining what values a read may return relative to recent writes. The spectrum runs from linearizability (strongest) through causal to eventual (weakest).

- **Control plane vs data plane**: The architectural separation between the metadata and coordination layer — often consensus-backed, low-throughput — and the high-volume data layer that serves actual user traffic. Mixing them couples their failure modes.

- **Coordination**: Synchronization between nodes — synchronous replication, consensus, distributed locks — that buys stronger guarantees at the cost of latency and availability. Pay for coordination only where the data class requires it.

- **CRDT (conflict-free replicated data type)**: A data structure designed so that concurrent updates from different replicas can always be merged without losing any update, an alternative to last-write-wins conflict resolution.

- **Data-class**: A category of data grouped by its consistency, durability, and availability requirements so that expensive coordination is paid for only where the application actually needs it.

- **Dead-or-slow problem**: The fundamental inability, using only network observations, to distinguish a crashed node from a node that is merely slow due to a GC pause, memory pressure, or network congestion.

- **Deduplication (dedup)**: Recognizing and discarding a duplicate request or message, usually by checking a stored idempotency key. The server-side complement to the client-side retry.

- **Distributed lock**: A lock coordinated across machines, typically built on a consensus system, that ensures only one holder can act at a time. Losing the lock lease mid-operation is a common hazard.

- **Election timeout**: A randomized wait after which a follower that has heard nothing from the leader declares itself a candidate and starts an election. Randomization reduces the chance of simultaneous competing elections.

- **End-to-end argument**: The principle that only the communicating endpoints can truly verify and guarantee a correctness property; intermediate network hops and middleware cannot substitute for an application-level check.

- **End-to-end check**: A verification of the actual outcome at the real endpoints — querying the target system to confirm the effect happened — rather than trusting that receiving or sending a message implies success.

- **Eventual consistency**: A model promising only that replicas will converge to the same value if writes stop arriving. Reads may return stale values for an unbounded but typically short window.

- **Exactly-once delivery**: A guarantee that a message is delivered neither zero nor more than one time over an unreliable channel. The Two Generals Problem shows this is impossible to guarantee end-to-end.

- **Exactly-once effect**: The achievable outcome where a logical action happens exactly once even though the message carrying it may arrive multiple times, achieved by combining at-least-once delivery with idempotent deduplication.

- **Exponential backoff**: Increasing the wait between retries — typically doubling each time — so that clients back off a struggling dependency instead of hammering it with a constant request rate.

- **Failover**: Promoting a follower to leader after the leader fails. Risks losing un-replicated writes if replication was asynchronous, or causing split-brain if the old leader is slow rather than dead.

- **Failure detector**: A component that suspects (but never proves with certainty) that a node has failed, typically by combining timeouts with periodic heartbeat messages. All practical failure detectors are probabilistic.

- **Fallacies of distributed computing**: The eight false assumptions newcomers commonly make: the network is reliable; latency is zero; bandwidth is infinite; the network is secure; topology does not change; there is one administrator; transport cost is zero; the network is homogeneous.

- **FLP result**: The impossibility result (Fischer, Lynch, Paterson) proving that no deterministic protocol can guarantee consensus in a fully asynchronous network if even one node can fail. In practice, weak synchrony assumptions let real systems make progress.

- **Happened-before relation**: A partial order where event A happened-before event B if A could have causally influenced B — either they are on the same node and A came first, or A is a send and B is the corresponding receive. The formal basis of causality.

- **Hinted handoff**: Temporarily storing writes meant for an unreachable replica at another node and delivering them when the target replica returns online, preserving availability during brief outages.

- **Idempotency**: The property that performing an operation once or many times produces the same result and the same side effects. The necessary property for any operation that will be retried.

- **Idempotency key**: A unique, client-generated identifier sent with every attempt of a logical operation so the server can recognize duplicates and return the original result rather than executing again.

- **Incident response**: Operating a live distributed system during failure with the correct mental model: distinguishing slow nodes from dead ones, avoiding retry storms, reasoning carefully about possible split-brain, and minimizing blast radius.

- **Inbox/outbox pattern**: Recording the intent to send a message durably in an outbox table within the same transaction as the business change, then delivering it asynchronously and deduplicating on receipt via an inbox record. Decouples messaging from the calling transaction.

- **Jitter**: Randomization added to backoff intervals so that clients that failed at the same moment do not re-synchronize and retry in lockstep, which would recreate the thundering herd.

- **Lamport logical clock**: A monotonically increasing integer counter associated with each node. It increments on every local event and is set to max(local, received) + 1 on message receipt, capturing happened-before but unable to detect concurrency.

- **Last-write-wins (LWW)**: A conflict-resolution rule that keeps the write with the latest timestamp and silently discards concurrent ones. Simple to implement but risks data loss under clock skew or genuinely concurrent writes.

- **Leader election**: The process by which a cluster chooses one node to act as the single coordinator for writes. In Raft this is driven by randomized election timeouts and requires a majority vote.

- **Leader/follower replication**: A replication topology where all writes go through a single leader and are replicated out to followers. Simple to reason about but the leader is a single point of write throughput and failover is delicate.

- **Leaderless replication**: A replication topology where reads and writes go directly to multiple replicas, relying on quorum counts rather than a designated coordinator to determine success.

- **Linearizability**: The strongest single-object consistency model: the system behaves as if there is a single copy of the data and each operation takes effect atomically at some instant between its start and completion, respecting real-time order.

- **Log replication**: The mechanism by which a Raft leader appends an entry to its local log and copies it to followers; the entry commits and becomes durable only once a majority of nodes have stored it.

- **Majority**: More than half of the nodes in a cluster. The key property: any two majorities overlap by at least one node, which is why majority quorums prevent two conflicting decisions from both being accepted.

- **Message broker**: Middleware that transports messages between services. Its actual delivery guarantees are at-most-once or at-least-once; any stronger guarantee must be enforced by the endpoints themselves.

- **Monotonic reads**: A session guarantee that once a client has seen a value at version V, it will never see an older version in a later read. Prevents confusing time-travel for a single user.

- **Monotonic writes**: A session guarantee that a client's writes are applied on replicas in the order the client issued them, preventing later writes from appearing before earlier ones.

- **Multi-leader replication**: A replication topology allowing writes to be accepted at multiple nodes simultaneously, which reduces write latency in multi-region deployments but requires a conflict-resolution strategy.

- **N/R/W**: Notation for leaderless replication configuration: N is the replication factor (total copies), R is the read quorum, W is the write quorum. When R + W > N, the read and write sets are guaranteed to overlap, providing read-your-writes.

- **NTP (Network Time Protocol)**: The protocol used to synchronize physical clocks across machines over the internet. Its corrections can cause a clock to jump forward or backward, making wall-clock timestamps unsuitable for ordering distributed events.

- **Partial failure**: The defining characteristic of distributed systems — one node can fail while others continue running normally, unlike a single process where a crash stops all components together.

- **Partition (network)**: A network condition where groups of nodes can communicate within their group but not across the divide. The P in CAP; every realistic distributed system design must account for it.

- **Physical clock**: A machine's wall-clock time derived from its hardware oscillator. Unreliable for ordering events across machines because of drift, skew, and NTP jumps.

- **PACELC**: An extension of CAP stating that even without a partition (the Else case), a system faces a tradeoff between Latency and Consistency. Highlights that the consistency-latency tradeoff is always present, not just during failures.

- **Quorum**: A minimum number of nodes that must acknowledge an operation for it to be considered successful. Majority quorums are the standard because any two majorities share at least one common member.

- **Raft**: A consensus algorithm designed for understandability, structured around leader election and a replicated log. It provides the same safety guarantees as Paxos with a clearer decomposition of the problem.

- **Read repair**: The technique of patching a stale replica during a read: after querying multiple replicas and finding disagreement, the freshest value is written back to the lagging replica asynchronously.

- **Read-your-writes**: A session guarantee that a client will always see its own most recent write in subsequent reads, even when reads may be served by replicas. Prevents a user from wondering where their change went.

- **Remote call**: Invoking code on another machine over a network. Unlike a local call it has a third possible outcome — you never learn whether it succeeded — which is the root of most distributed systems complexity.

- **Replica lag**: The delay between a write being accepted by the leader and a given replica reflecting that write. During lag, reads from that replica are stale.

- **Retry**: Re-issuing a failed or timed-out network call. Safe only when combined with backoff, retry budgets, and idempotent operations; dangerous on its own because it adds load precisely when the dependency is struggling.

- **Retry budget**: A cap on retries expressed as a fraction of total outgoing traffic, limiting how much a system can amplify its own load during a partial outage.

- **Retry storm**: A self-amplifying flood of retries that turns a partial or transient outage into a total one, caused by many clients retrying simultaneously without jitter or budgets.

- **RPC (remote procedure call)**: A programming model that makes a remote call look syntactically like a local function call. The resemblance hides the realities of packet loss, variable latency, and partial failure.

- **Sequential consistency**: A consistency model where all nodes agree on one total order of operations, but that order does not need to match real-time order. Weaker than linearizability, stronger than causal consistency.

- **Session guarantee**: A consistency promise scoped to a single client's session rather than the whole system. Read-your-writes, monotonic reads, and monotonic writes are the canonical session guarantees.

- **Split-brain**: A failure scenario where two sides of a network partition both believe they are the authoritative leader and continue accepting writes independently, leading to diverged state that is difficult or impossible to merge.

- **Stale read**: A read that returns an older value because the replica serving it has not yet received or applied the latest write. Acceptable under eventual consistency; a violation under linearizability.

- **Synchronous replication**: Waiting for at least one (or all) replicas to confirm a write before acknowledging success to the client. Trades higher write latency for the guarantee that a committed write survives leader failure.

- **Term**: A logical epoch in Raft during which there is at most one elected leader. Terms are used to detect and reject messages from stale leaders that were partitioned off and then rejoin.

- **Thread pool exhaustion**: Running out of worker threads because in-flight calls hang indefinitely without timeouts, making an otherwise healthy service unable to process any new requests.

- **Thundering herd**: Many clients simultaneously waking up, retrying, or requesting the same resource at the same instant, overwhelming it. Jitter and staggered schedules are the standard mitigations.

- **Timeout**: A bound on how long a caller waits for a response before giving up. Mandatory on every network call to prevent threads from hanging forever and causing thread pool exhaustion.

- **Two Generals Problem**: A classic thought experiment proving that two parties cannot achieve guaranteed common knowledge over a lossy channel, no matter how many acknowledgments they exchange. Underpins the impossibility of exactly-once delivery.

- **Upsert**: An insert-or-update operation that is naturally idempotent on a given key — running it twice with the same key and value produces the same stored result as running it once.

- **Vector clock**: A per-node array of logical counters that tracks causality across the whole cluster. Two vector clocks can be compared element-wise to determine happened-before, happened-after, or concurrency — something a Lamport clock cannot express.
