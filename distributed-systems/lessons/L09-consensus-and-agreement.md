# L09 — Consensus and Agreement Under Failure

> **Replication copies data; consensus decides which data is true** — and that second job is where the whole stack's correctness actually lives.

**Tier:** Expert  ·  **Lesson handle:** A one-page plain-English Raft explainer covering randomized election timeout, majority requirement, minority-must-stop, one real use of consensus, and a correct one-sentence statement of the FLP caveat.

---

## Intuition

Picture a committee of seven people who must pass a resolution. The resolution only passes when more than half the room votes yes. Simple enough — until you add the real-world chaos.

Members wander in and out. Sometimes a member leaves mid-meeting and nobody notices for ten minutes. Sometimes they fall asleep and wake up convinced they're chairing the meeting. Notes passed between members occasionally vanish. And critically: you are not allowed to wait forever for someone who left — the group must keep operating.

Now imagine the chair's job. The chair calls for votes. If five members are present, three votes gets it through. If the room splits to three-and-three with both sides thinking they're the legitimate meeting, you have two committees each passing contradictory resolutions. Files signed by both are now legally incoherent. That scenario — two halves proceeding independently and irreconcilably — is split-brain, and it is the worst outcome in distributed coordination.

The committee avoids it with one iron rule: if you can't reach more than half the total membership (not half the room you can currently see, but more than half of all seven), you stop passing resolutions. You sit quietly until you can reach a majority again. This feels like giving up, but it's actually correctness. Two committees cannot both reach a majority of the same seven members, because any two groups-of-more-than-half overlap in at least one person. That overlapping member is the tie-breaker: they won't vote yes in both rooms.

That's the entire conceptual core of consensus. Everything in Raft — terms, election timeouts, quorum checks, log commit rules — is machinery in service of this single committee story.

---

## What's Actually Happening

### What consensus is actually for

People reach for the word "consensus" loosely. In distributed systems it has a precise meaning: getting a group of machines to agree on a single value, or on the order of entries in an append-only log, despite some of those machines crashing and some messages being lost.

The single-value version is the textbook formulation. The practical version — and the one Raft solves — is agreeing on a replicated log. The log is just an ordered sequence of commands: "set x to 5, then set x to 7, then delete y." If every node in the cluster applies the same log in the same order, they all end up in the same state. Disagreeing on the log means disagreeing on state. Consensus is the mechanism that makes the log a source of truth rather than a collection of competing drafts.

This comes up constantly in real infrastructure:

- **Leader election**: which node is allowed to take writes right now?
- **Distributed locks**: who holds the lock, and for how long?
- **Metadata and configuration stores**: what is the current cluster topology? What shards live on what nodes?
- **The control plane of databases**: which partition's leader is alive? Where should the router send this key?

Notice what is not on that list: the actual user data flowing through a high-throughput database. Consensus is expensive. Each decision costs a round-trip to a majority of nodes before it can commit. You buy that cost where correctness is non-negotiable and frequency is modest. You avoid it everywhere you can.

### Majority quorums: the overlap guarantee

A quorum is the minimum number of nodes that must participate for an operation to count. The most common choice is a strict majority: more than half of all nodes in the cluster. In a cluster of five, that's three.

The beauty of majority quorums is a simple combinatorial fact: **any two majorities in the same cluster overlap in at least one node.** In a five-node cluster, one majority of three and another majority of three must share at least one member (because 3 + 3 = 6 > 5). That shared node is the witness — it can't have voted for two contradictory decisions, so two contradictory decisions can't both achieve majority.

This is why a minority can never commit anything on its own. If a partition leaves two nodes on one side and three on the other, the three-node side can still form a majority and make decisions. The two-node side cannot, and must refuse writes until it reconnects. It isn't being stubborn — it's honoring the fact that it cannot prove no conflicting decision is being made elsewhere.

### Why cluster size should be odd

You want the smallest cluster that tolerates your desired number of failures.

- A cluster of 3 can lose 1 node and still form a majority of 2. It tolerates 1 failure.
- A cluster of 5 can lose 2 nodes and still form a majority of 3. It tolerates 2 failures.
- A cluster of 4 can lose 1 node before majority becomes impossible (2 of 4 is exactly half, not a strict majority). It also tolerates 1 failure.

So a cluster of 4 tolerates the same 1 failure as a cluster of 3, but requires 4 nodes to operate normally instead of 3. You've paid for an extra node and gotten nothing. Even cluster sizes raise the quorum requirement without raising fault tolerance. Always use odd sizes: 3, 5, or 7 are the common choices. Seven is unusual because the round-trip cost scales with cluster size — larger clusters mean more network round-trips per commit and slower elections.

### The minority-must-stop rule

This rule is non-negotiable. A minority partition — a group of nodes that cannot form a majority on their own — must refuse all writes. Not "should try to be cautious about writes." Refuse. Full stop.

The temptation to violate it is real. Imagine you're the operations engineer watching two nodes become isolated. Those two nodes still hold valid data. Users are hitting them. Returning errors feels wrong. Surely you could keep reads alive?

Reads are more nuanced (there are patterns for serving stale reads honestly, advertising them as such), but writes on the minority side are definitively forbidden. The moment a minority side accepts a write, it has diverged from the truth that may be forming on the majority side. When the partition heals, you don't just have two logs that need merging — you have two logs making contradictory claims about a single source of truth. That's split-brain. Recovering from it ranges from painful to catastrophic depending on what data was written.

The rule has a corollary for cluster operators: never, under pressure, manually configure a minority partition to accept writes "just for now." Every split-brain incident in production history has a human decision point where someone overrode this rule because the pain of unavailability was immediate and visible, and the pain of corrupted state was future and abstract.

### Raft's approach to leader election

Raft is a consensus algorithm designed to be understandable — the paper's stated goal. The core insight is that you can decompose the consensus problem into three relatively independent subproblems: leader election, log replication, and safety. Raft handles them sequentially rather than interleaving them.

**Terms.** Raft's time is divided into terms — numbered logical epochs. In each term, there is at most one leader. Terms are monotonically increasing integers. When a node sees a message from a higher term, it immediately steps down to follower status. This is how stale leaders get cleaned up: the moment a formerly-isolated leader hears from the rest of the cluster running in a higher term, it knows it has been superseded and stops issuing writes.

**Normal state.** In a healthy cluster, one node is the leader. All writes go to the leader. The leader sends heartbeats to all followers at regular intervals. Followers reset a timer on each heartbeat.

**Election timeout.** Every follower has an election timeout — a randomized wait after which, if no heartbeat has been received, the follower concludes the leader is dead and starts an election. The randomization is critical: if all followers had the same timeout, they'd all start an election simultaneously and deadlock trying to get votes from each other. With randomized timeouts, one follower will usually time out first, start an election, and gather votes before the others even notice the leader is gone.

**Becoming a candidate.** When a follower's election timeout fires, it increments its term number (starting a new logical epoch), votes for itself, and sends a vote request to all other nodes. A node will grant its vote if it hasn't already voted in this term and if the candidate's log is at least as up-to-date as the voter's own log (the log-currency check is what prevents a stale candidate from becoming leader and overwriting entries the cluster already committed).

**Winning the election.** A candidate wins if it collects votes from a majority of the cluster. It immediately becomes leader and starts sending heartbeats to suppress other candidates. If no candidate wins (split vote — rare with randomization, but possible), everyone waits for their election timeout to fire again with a fresh random value. This is the probabilistic escape from deadlock: eventual progress is very likely even though it's not guaranteed in a single round.

### Log replication and commit

Once a leader is elected, its job is to replicate entries and commit them.

**Appending entries.** When the leader receives a write from a client, it adds the entry to its own log and immediately sends it to all followers in the next AppendEntries message (the same message used for heartbeats, just with payload).

**Committing.** The leader waits until a majority of nodes (including itself) have written the entry to their logs. Once a majority has acknowledged, the entry is committed. The leader applies it to its state machine and responds to the client. On subsequent messages, followers learn the commit index has advanced and apply the entry to their own state machines.

**Why this is safe.** Because the entry is stored on a majority before it commits, any future leader elected must have that entry in its log. The vote-grant rule (only vote for candidates with a log as current as yours) ensures that a node missing committed entries cannot win an election. The majority that committed the entry overlaps with any future majority, so the winner of any future election will hold the committed entry.

**Log convergence.** Followers may temporarily lag or have conflicting entries (from a leader that failed mid-replication). When a new leader takes over, it resolves this by checking where each follower's log diverges from its own and overwriting the follower's log from the divergence point forward. Followers accept this: the leader's log, having won election, is authoritative.

The result is that all nodes apply the same entries in the same order. Their state machines are deterministic replicas of each other. This is the log replication half of Raft.

### What consensus is not good for

Every commit in a consensus-backed system costs one majority round-trip. In a five-node cluster that might mean two or three network hops, depending on topology. In a wide-area deployment the speed-of-light cost means committing decisions might take tens or hundreds of milliseconds.

This is fine for leader election (happens rarely). Fine for acquiring a distributed lock (happens on a per-job or per-session basis). Fine for updating a routing table entry (configuration changes are infrequent).

It is not fine for every row written to a database. High-volume transactional data does not go through consensus directly. What goes through consensus is the metadata and coordination layer: which shard's leader is alive, where to route this key, whether this global transaction should commit. The data itself flows through the leader's write path to followers, possibly using synchronous replication but not full-consensus round-trips per row.

This separation — control plane backed by consensus, data plane backed by replication — is a recurring pattern in databases, distributed file systems, and coordination services. The consensus cluster is small (3 or 5 nodes), highly available, and slow for high-volume workloads. The data plane is large, fast, and borrow its authority from what the consensus cluster says.

### The FLP result

In 1985, Fischer, Lynch, and Paterson proved a foundational result: in a fully asynchronous network — one where there is no bound on message delay — no deterministic protocol can guarantee that a group of processes will reach consensus if even one process can fail.

This result feels devastating. It says the thing you are trying to build is impossible.

The key word is "guarantee." FLP does not say consensus can't happen. It says no deterministic protocol can guarantee it will happen in a finite amount of time. In a fully asynchronous model, you can never prove a node is dead (as opposed to merely slow), and without that proof, a deterministic algorithm can be kept in limbo forever by a sufficiently adversarial network.

Real systems escape this by violating the fully-asynchronous assumption. Timeouts introduce a weaker assumption about timing: "I'll treat a node as dead if I haven't heard from it in T milliseconds." This is not a formal proof of death — the node might be alive but slow — but it's enough for practical progress. Randomized timeouts (like Raft's election timeouts) add probabilistic guarantees: the chance of indefinite deadlock drops exponentially with each round.

The correct one-sentence summary of FLP for practitioners: **In a fully asynchronous network, no deterministic protocol can guarantee consensus even with a single faulty node — real systems escape this by using timeouts and randomization to make indefinite stalling astronomically unlikely rather than provably impossible.**

This is different from saying "consensus is impossible." It is saying: perfect, guaranteed, timer-free consensus is impossible. Practical consensus systems are not perfectly guaranteed — they are very, very likely to converge, and they have been extremely reliable in practice. Understanding the distinction prevents two bad mistakes: dismissing consensus as impossible (wrong), and treating it as perfectly reliable (also wrong — a sufficiently long network partition or clock stoppage can stall a Raft cluster).

### A note on linearizable reads and leader leases

One subtle point worth naming: even in a Raft cluster, reads are not automatically linearizable. If a follower serves a read, it might return a stale value — the leader might have committed something the follower hasn't yet applied.

Options for linearizable reads include: routing all reads through the leader (simplest, but concentrates load), or using a leader lease — a time-bounded guarantee that no other leader will be elected during the lease period, letting the leader serve reads without a quorum round-trip but requiring careful clock assumptions. This is an optimization over pure Raft and introduces subtle correctness conditions. The naive safe choice is to send reads through the leader and, if needed for very high read throughput, serve explicitly-stale reads from followers with clear client acknowledgment.

---

## The Workflow (copy this)

Use this process when designing a system that might need consensus — the goal is to use it precisely where it buys you something and avoid it everywhere else.

**Step 1: List the facts the whole cluster must agree on.**
Write out every piece of state in your system. For each item ask: "If two nodes disagree about this, does data get corrupted or does safety break?" Common answers: current leader, current config, lock holder, sequence number for global ordering. Rare answers: actual user data rows.

**Step 2: Separate control plane from data plane.**
Put the items from step 1 on one list (consensus candidates). Everything else goes on the data plane. The data plane will use replication, not consensus — the consistency model you pick there depends on rung 7 and 8 tradeoffs, not this one.

**Step 3: Pick your cluster size.**
Choose 3, 5, or 7. Map the choice to fault tolerance (3→1 failure, 5→2 failures, 7→3 failures). Use 3 unless your availability requirements demand tolerating 2 or more simultaneous node failures. Never use an even size.

**Step 4: Name the minority-must-stop behavior explicitly.**
For each consensus-backed resource, write down: "During a partition where this side cannot reach a majority, it will return [specific error] and refuse [specific operation]." Explicit is better than relying on the library's default — your operators need to know what will happen and what the error means.

**Step 5: Budget the commit latency.**
Estimate the round-trip time across your cluster. This is your minimum commit latency per consensus decision. If any use case in your control plane needs sub-millisecond decisions at scale, you've probably misclassified something as control plane. Move it back to the data plane with a weaker guarantee and document why.

**Step 6: Document what you do and do not guarantee to clients.**
Consensus-backed operations: "This write is durable and ordered." Follower reads: "This read is at-most-[X milliseconds] stale." Never use the word "consistent" without saying which model.

---

## Produce the Artifact

The lesson handle is a one-page plain-English Raft explainer. Fill this template out as if writing for a new engineer who will operate your Raft-backed system. It should be readable in under five minutes and correct enough to prevent the most common operational mistakes.

```markdown
# Raft Explainer — [System Name]

## What this cluster is used for
[One sentence: what coordination job this consensus cluster performs.]
Example: "This 3-node etcd cluster elects a leader for our write coordinator
and stores shard routing metadata."

## Cluster composition
- Total nodes: [N] (always odd)
- Fault tolerance: can lose [N/2 rounded down] nodes and still commit
- Quorum size: [majority = floor(N/2)+1] nodes must acknowledge each commit

## How a leader gets elected
1. Every follower has a randomized election timeout (e.g., 150–300 ms).
2. If a follower receives no heartbeat before its timeout fires, it increments
   its term, votes for itself, and requests votes from all other nodes.
3. The first candidate to collect votes from [quorum size] nodes wins and
   becomes leader for this term.
4. Randomization prevents all followers from timing out at once, which would
   cause repeated split votes and no progress.

## What "majority" means and why it matters
Any two groups each containing more than half of [N] nodes overlap in at
least one node. This makes it impossible for two conflicting decisions to
both reach majority, so there is at most one authoritative truth.

## The minority-must-stop rule
If a partition leaves fewer than [quorum size] nodes able to communicate,
those nodes MUST refuse writes. They will return [error name/code]. This is
correct behavior — it prevents split-brain divergence. Do not override it
manually. Do not treat these errors as bugs.

## How a write commits
1. Client sends write to leader.
2. Leader appends entry to its log, sends to all followers.
3. Leader waits until [quorum size] nodes (including itself) have stored it.
4. Leader marks entry committed, applies to state machine, responds to client.
5. Followers learn the commit index on the next message and apply it.

## What this cluster does NOT do
- It does not route or store [high-volume data type].
- It does not guarantee sub-[latency estimate] commits.
- Follower reads are [stale / not served / served with explicit staleness label].

## One real use of consensus in this system
[One concrete sentence: e.g., "When the current write-coordinator crashes,
nodes run an election and the new leader's identity is committed to this
cluster before any node reroutes traffic."]

## The FLP caveat
In a fully asynchronous network, no deterministic protocol can guarantee
consensus even with a single faulty node — this cluster escapes the
impossibility by using timeouts and randomization, making indefinite
stalling astronomically unlikely rather than provably impossible.

## Operational notes
- If [quorum size] or more nodes are healthy: cluster operates normally.
- If fewer than [quorum size] nodes are healthy: writes block or error;
  reads may still work depending on configuration.
- Never add/remove nodes in a way that creates an even-sized cluster
  transiently if you can avoid it.
- A new leader may take up to [election timeout upper bound × 2] to elect
  after the previous leader fails.
```

---

## Pitfalls

**Pitfall 1: Even-sized clusters**
The tell: someone adds a fourth node "for redundancy" to a three-node cluster, or a sixth to a five-node cluster. The team feels safer.
Fix: Explain the math. A four-node cluster requires three nodes for a majority — the same requirement as five nodes, but tolerating only one failure instead of two. If you want to tolerate two failures, go to five. If you want to tolerate one, stay at three. Even sizes are almost always wrong.

**Pitfall 2: Letting a minority keep writing**
The tell: a partition occurs, the minority side is receiving traffic, ops is under pressure, someone says "it's only temporary — let's keep it writable." The system is reconfigured or the circuit breaker is disabled.
Fix: This is the definition of split-brain. The moment the partition heals, you have two divergent histories claiming to be the truth. Recovery ranges from hours of manual log reconciliation to permanent data loss depending on what was written. The minority must stop. Make the error message extremely clear so operators understand this is intentional, not a bug.

**Pitfall 3: Using consensus for high-volume data**
The tell: every write to a user table goes through a consensus round-trip. The system is correct but unbearably slow — hundreds of milliseconds per write.
Fix: Consensus belongs on the control plane. Route user data through the leader to followers via synchronous replication (rung 8 tools) if you need strong durability, but don't put every row through a full majority commit. The distinction: replication copies data; consensus agrees on coordination metadata.

**Pitfall 4: Treating consensus as free or transparent**
The tell: an engineer adds a consensus-backed distributed lock around a hot code path "just to be safe," or uses a consensus cluster to store high-frequency counters. Latency spikes under load, and the cluster becomes the bottleneck.
Fix: Every consensus commit costs at least one majority round-trip. Budget this explicitly in your design. Anything taking more than a few hundred consensus decisions per second needs a different tool.

**Pitfall 5: Conflating leader election with strong consistency of all reads**
The tell: "We use Raft, so all reads are linearizable." Follower reads are deployed to distribute read load. Clients start seeing stale data under lag. The team is confused because "we have consensus."
Fix: Raft provides a linearizable write path and a linearizable read path — if you route reads through the leader. Follower reads are not linearizable by default. Document clearly which reads are strong and which are stale. If you need strong reads at scale, explore leader leases and their timing assumptions, or use explicit consistency tokens.

**Pitfall 6: Misstating FLP as "consensus is impossible"**
The tell: an engineer reads about FLP and concludes distributed consensus cannot work, or uses it to dismiss a design requirement for coordination.
Fix: FLP says no deterministic protocol can guarantee consensus in a fully asynchronous model. Real systems use timeouts and randomization, which are not deterministic in the formal sense. Raft works in practice. The caveat is about formal guarantees under adversarial conditions, not about whether consensus systems are usable. The correct takeaway is: consensus systems can stall under extreme conditions, and you should design timeouts and monitoring accordingly.

**Pitfall 7: Ignoring the stale-leader window**
The tell: a new leader is elected after a failure. For a brief period the old leader, now isolated, might not yet know it has been superseded. If it serves reads from a client that hasn't been redirected, those reads might be stale.
Fix: Leaders use term numbers to detect their own staleness — any message from a higher term causes an immediate step-down. But in the window between isolation and discovery, an old leader can serve stale reads. If your application requires strict linearizability, ensure all reads go through a fresh leader (or use a leader lease with correct clock assumptions). Monitor leader churn; frequent re-elections are a signal of network instability or mis-tuned timeouts.

---

## Terms Used

- **Consensus** — the problem of getting a group of machines to agree on a single value or an ordered log despite crashes and lost messages.

- **Majority** — more than half the cluster; any two majorities overlap in at least one node, which is why majority quorums prevent conflicting decisions from both succeeding.

- **Quorum** — a minimum number of nodes that must respond for an operation to count; majority quorums are the standard choice in consensus systems.

- **Split-brain** — a failure where two sides of a partition both act as authoritative, each accepting writes and diverging irreconcilably; recovered only with painful manual reconciliation or data loss.

- **Raft** — a consensus algorithm designed for understandability, using randomized leader election and replicated logs to reach agreement across a cluster.

- **Leader election** — the process by which a cluster chooses one node to coordinate writes; in Raft driven by randomized election timeouts.

- **Election timeout** — a randomized wait in Raft after which a follower, having received no heartbeat, becomes a candidate and starts an election; randomization prevents all followers from timing out simultaneously.

- **Term** — a logical period in Raft during which there is at most one leader; a monotonically increasing integer used to detect and clean up stale leaders.

- **Log replication** — the leader copying ordered entries to followers; an entry commits only once a majority has stored it.

- **Commit** — the point at which a log entry has been stored by a majority and may safely be applied to the state machine; once committed, the entry is durable across any future election.

- **FLP result** — the impossibility result (Fischer, Lynch, Paterson) that no deterministic protocol can guarantee consensus in a fully asynchronous network with even one faulty node; real systems escape by using timeouts and randomization.

- **Asynchronous network** — a network model with no bound on message delay; the FLP result applies under this model.

- **Distributed lock** — a lock coordinated across machines, typically built on consensus to ensure only one holder at a time.

- **Control plane vs data plane** — the separation between the metadata and coordination layer (often consensus-backed, low volume) and the high-throughput data layer (backed by replication with weaker consistency guarantees).

- **Linearizable reads (leader lease note)** — reads that behave as if the system is a single copy; in Raft achieved by routing reads through the leader, or via a leader lease (a time-bounded period during which no other leader can be elected, allowing the leader to serve reads without a quorum round-trip, at the cost of careful clock assumptions).

---

## Going Deeper

**Read:**
- The Raft paper ("In Search of an Understandable Consensus Algorithm," Ongaro and Ousterhout) is intentionally readable and worth a full pass. The extended version covers membership changes (adding and removing nodes) and log compaction (snapshotting old entries) — both operationally important topics the paper's summary glosses over.
- The original FLP paper ("Impossibility of Distributed Consensus with One Faulty Process") is dense but short. Even if you only read the introduction and the result statement, you'll have a clearer handle on what "fully asynchronous" means and why the caveat matters.
- The etcd documentation explains how Raft is deployed in a real system, including the operational modes for read consistency, leader leases, and cluster membership changes.

**Practice:**
- Draw the quorum overlap proof for clusters of 3, 5, and 7 on paper. Pick any two majorities for each size and show the intersection.
- Build the Raft explainer artifact for a real system you work on or know well. Fill in the specific numbers: cluster size, quorum size, election timeout range, what the minority-must-stop error looks like to callers.
- If you run any etcd or ZooKeeper cluster, simulate a partition in a non-production environment: take down enough nodes to form a minority, try to write through it, observe the errors. This makes the minority-must-stop behavior concrete.

**Bridge to Rung 10:**
You now hold every primitive in the distributed systems toolkit. You know what a remote call costs (rung 1), why you can't trust the network or the clock (rungs 2, 6), how to write clients that don't amplify failures (rung 3), how to make retries safe (rung 4), what delivery guarantees are honest (rung 5), how to order events (rung 6), what consistency models mean (rung 7), when to choose CP or AP and how replication works (rung 8), and now how consensus underpins the control plane (rung 9).

The master task — rung 10 — is composition. It's not enough to know each primitive. The questions become: which consistency model does this data class actually need? Does my retry logic interact safely with my dedup logic? Does my consensus cluster election timeout pair correctly with my circuit breaker's open timeout? Does the system's failure handling at the API layer tell a coherent story with the guarantees made at the storage layer?

Coherent design is the difference between a system that works in theory and a system that holds together under incident conditions. Rung 10 is about building and defending that coherence end-to-end.
