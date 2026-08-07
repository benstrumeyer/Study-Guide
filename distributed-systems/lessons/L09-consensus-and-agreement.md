# L09 — Consensus and Agreement Under Failure

> **Replication copies data; consensus decides which data is true** — and that second job is where the whole stack's correctness actually lives.

**Tier:** Expert  ·  **Lesson handle:** A one-page plain-English Raft explainer covering randomized election timeout, majority requirement, minority-must-stop, one real use of consensus, and a correct one-sentence statement of the FLP caveat.

---

## Intuition

Picture a committee of seven people who must pass a resolution. It only passes when more than half the room votes yes. Simple — until you add real-world chaos.

Members wander in and out. One leaves mid-meeting and nobody notices for ten minutes. Another falls asleep and wakes up convinced they're chairing. Notes passed between members occasionally vanish. And critically: you may not wait forever for someone who left — the group must keep operating.

Now imagine the room splits three-and-three, both sides believing they're the legitimate meeting and passing contradictory resolutions. That scenario — two halves proceeding independently and irreconcilably — is split-brain, and it is the worst outcome in distributed coordination.

The committee avoids it with one iron rule: if you can't reach more than half the total membership (not half the room you can currently see — more than half of all seven), you stop passing resolutions until you can. This feels like giving up, but it's correctness. Two committees cannot both reach a majority of the same seven members, because any two groups-of-more-than-half overlap in at least one person, and that overlapping member won't vote yes in both rooms.

That's the entire conceptual core of consensus. Everything in Raft — terms, election timeouts, quorum checks, log commit rules — is machinery in service of this single committee story.

---

## What's Actually Happening

### What consensus is actually for

In distributed systems, "consensus" has a precise meaning: getting a group of machines to agree on a single value, or on the order of entries in an append-only log, despite crashes and lost messages.

The single-value version is the textbook formulation. The practical version — the one Raft solves — is agreeing on a replicated log: an ordered sequence of commands like "set x to 5, then set x to 7, then delete y." If every node applies the same log in the same order, they all end up in the same state. Disagreeing on the log means disagreeing on state. Consensus makes the log a source of truth rather than a collection of competing drafts.

This comes up constantly in real infrastructure:

- **Leader election**: which node is allowed to take writes right now?
- **Distributed locks**: who holds the lock, and for how long?
- **Metadata and configuration stores**: what is the current cluster topology? What shards live on what nodes?
- **The control plane of databases**: which partition's leader is alive? Where should the router send this key?

Notice what is *not* on that list: the actual user data flowing through a high-throughput database. Consensus is expensive — each decision costs a round-trip to a majority of nodes before it can commit. You buy that cost where correctness is non-negotiable and frequency is modest, and avoid it everywhere else.

### Majority quorums: the overlap guarantee

A quorum is the minimum number of nodes that must participate for an operation to count. The standard choice is a strict majority: more than half of all nodes. In a cluster of five, that's three.

The beauty of majority quorums is a simple combinatorial fact: **any two majorities in the same cluster overlap in at least one node.** In a five-node cluster, two majorities of three must share a member (3 + 3 = 6 > 5). That shared node is the witness — it can't have voted for two contradictory decisions, so two contradictory decisions can't both achieve majority.

This is why a minority can never commit anything on its own. If a partition leaves two nodes on one side and three on the other, the three-node side can still form a majority and make decisions. The two-node side cannot, and must refuse writes until it reconnects. It isn't being stubborn — it cannot prove no conflicting decision is being made elsewhere.

### Why cluster size should be odd

You want the smallest cluster that tolerates your desired number of failures.

- A cluster of 3 loses 1 node and still forms a majority of 2. Tolerates 1 failure.
- A cluster of 5 loses 2 nodes and still forms a majority of 3. Tolerates 2 failures.
- A cluster of 4 loses only 1 node before majority becomes impossible (2 of 4 is exactly half, not a strict majority). Also tolerates 1 failure.

A cluster of 4 tolerates the same single failure as a cluster of 3 while requiring an extra node — you've paid for nothing. Even sizes raise the quorum requirement without raising fault tolerance. Use odd sizes: 3, 5, or 7. Seven is uncommon because round-trip cost scales with cluster size — more network round-trips per commit and slower elections.

> **Common misconception:** "More nodes means more reliable." Past the point that meets your failure-tolerance target, extra nodes *raise* the quorum you must reach on every commit — more machines that can fail before you lose a majority, and higher latency. Size for the failures you need to survive, not for a vague sense of safety.

### The minority-must-stop rule

This rule is non-negotiable. A minority partition — nodes that cannot form a majority on their own — must refuse all writes. Not "should be cautious about writes." Refuse. Full stop.

The temptation to violate it is real. You're the ops engineer watching two isolated nodes that still hold valid data and still receive traffic. Returning errors feels wrong. Reads are more nuanced (there are patterns for serving stale reads honestly, advertised as such), but writes on the minority side are definitively forbidden. The moment a minority accepts a write, it diverges from the truth forming on the majority side. When the partition heals, you have two logs making contradictory claims about a single source of truth. That's split-brain — recovery ranges from painful to catastrophic depending on what was written.

The corollary for operators: never, under pressure, manually configure a minority partition to accept writes "just for now." Every split-brain incident in production history has a human decision point where someone overrode this rule because the pain of unavailability was immediate and visible, and the pain of corrupted state was future and abstract.

### Raft's approach to leader election

Raft is a consensus algorithm designed to be understandable — the paper's stated goal. It decomposes consensus into three relatively independent subproblems — leader election, log replication, and safety — and handles them separately rather than interleaving them.

**Terms.** Raft's time is divided into terms — monotonically increasing logical epochs, each with at most one leader. When a node sees a message from a higher term, it immediately steps down to follower. This is how stale leaders get cleaned up: the moment a formerly-isolated leader hears from the cluster running in a higher term, it knows it has been superseded and stops issuing writes.

**Normal state.** One node is the leader; all writes go to it. The leader sends heartbeats to all followers at regular intervals, and followers reset a timer on each heartbeat.

**Election timeout.** Every follower has a randomized election timeout — if no heartbeat arrives before it fires, the follower concludes the leader is dead and starts an election. The randomization is critical: with identical timeouts, all followers would start elections simultaneously and deadlock competing for votes. With randomized timeouts, one follower usually times out first and gathers votes before the others notice the leader is gone.

**Becoming a candidate.** When the timeout fires, the follower increments its term, votes for itself, and requests votes from all other nodes. A node grants its vote if it hasn't already voted in this term and the candidate's log is at least as up-to-date as its own — the log-currency check that prevents a stale candidate from becoming leader and overwriting committed entries.

**Winning the election.** A candidate wins by collecting votes from a majority, then immediately sends heartbeats to suppress other candidates. If no one wins (a split vote — rare with randomization), everyone waits for a fresh randomized timeout and tries again. This is the probabilistic escape from deadlock: eventual progress is very likely, though not guaranteed in any single round.

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: election timeout (no heartbeat)
    Candidate --> Leader: wins majority of votes
    Candidate --> Follower: higher term / other leader's heartbeat
    Candidate --> Candidate: split vote → new randomized timeout
    Leader --> Follower: sees message from higher term
```

**Every Raft node cycles through three roles, and a higher term number always forces a step-down — that's how stale leaders die.**

### Log replication and commit

Once elected, the leader's job is to replicate entries and commit them.

**Appending entries.** When the leader receives a write, it appends the entry to its own log and sends it to all followers in the next AppendEntries message (the same message used for heartbeats, just with payload).

**Committing.** The leader waits until a majority of nodes (including itself) have written the entry to their logs. Then the entry is committed: the leader applies it to its state machine and responds to the client. Followers learn the advanced commit index on subsequent messages and apply the entry themselves.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: write(x=5)
    L->>L: append to own log
    L->>F1: AppendEntries(x=5)
    L->>F2: AppendEntries(x=5)
    F1-->>L: ack (stored)
    Note over L: majority stored (L + F1)<br/>→ entry COMMITTED
    L->>L: apply to state machine
    L-->>C: success
    F2-->>L: ack (late)
    L->>F1: next message carries commit index
    L->>F2: next message carries commit index
```

**A write commits the moment a majority has stored it — the leader never waits for every follower.**

**Why this is safe.** Because the entry is stored on a majority before it commits, any future leader must have it: the vote-grant rule ensures a node missing committed entries cannot win an election, and the majority that committed the entry overlaps with any future election majority.

**Log convergence.** Followers may temporarily lag or hold conflicting entries (from a leader that failed mid-replication). A new leader resolves this by finding where each follower's log diverges from its own and overwriting from that point forward. Followers accept this: the leader's log, having won election, is authoritative.

The result: all nodes apply the same entries in the same order. Their state machines are deterministic replicas of each other.

### What consensus is not good for

Every commit costs one majority round-trip. In a wide-area deployment, speed-of-light cost means committing a decision can take tens or hundreds of milliseconds.

That's fine for leader election (rare), distributed locks (per-job or per-session), and routing-table updates (infrequent). It is not fine for every row written to a database. High-volume transactional data does not go through consensus directly. What does is the metadata and coordination layer: which shard's leader is alive, where to route this key, whether this global transaction should commit. The data itself flows through the leader's write path to followers — possibly with synchronous replication, but not full-consensus round-trips per row.

This separation — control plane backed by consensus, data plane backed by replication — is a recurring pattern in databases, distributed file systems, and coordination services. The consensus cluster is small (3 or 5 nodes), highly available, and slow for high-volume workloads. The data plane is large, fast, and borrows its authority from what the consensus cluster says.

### The FLP result

In 1985, Fischer, Lynch, and Paterson proved a foundational result: in a fully asynchronous network — no bound on message delay — no deterministic protocol can guarantee that a group of processes reaches consensus if even one process can fail.

The key word is "guarantee." FLP does not say consensus can't happen; it says no deterministic protocol can guarantee it happens in finite time. In a fully asynchronous model you can never prove a node is dead (rather than merely slow), and without that proof, a deterministic algorithm can be kept in limbo forever by a sufficiently adversarial network.

Real systems escape by violating the fully-asynchronous assumption. Timeouts introduce a weak timing assumption: "I'll treat a node as dead if I haven't heard from it in T milliseconds" — not a proof of death, but enough for practical progress. Randomized timeouts (like Raft's) add probabilistic guarantees: the chance of indefinite deadlock drops sharply with each round.

The correct one-sentence summary for practitioners: **In a fully asynchronous network, no deterministic protocol can guarantee consensus even with a single faulty node — real systems escape this by using timeouts and randomization to make indefinite stalling astronomically unlikely rather than provably impossible.**

> **Common misconception:** FLP means "distributed consensus is impossible." It doesn't. It means perfect, guaranteed, timer-free consensus is impossible. Practical consensus systems are extremely reliable but not perfectly guaranteed — a sufficiently long partition or stalled clock can stall a Raft cluster. Both errors are bad: dismissing consensus as impossible, and treating it as infallible.

### A note on linearizable reads and leader leases

Even in a Raft cluster, reads are not automatically linearizable. A follower serving a read might return a stale value — the leader may have committed something the follower hasn't yet applied.

> **Common misconception:** "We use Raft, so all reads are linearizable." Only reads routed through the (current) leader are; follower reads can be stale by default.

Options for linearizable reads: route all reads through the leader (simplest, but concentrates load), or use a leader lease — a time-bounded guarantee that no other leader will be elected during the lease, letting the leader serve reads without a quorum round-trip at the cost of careful clock assumptions. Leases are an optimization with subtle correctness conditions. The naive safe choice: send reads through the leader, and if read throughput demands it, serve explicitly-stale reads from followers with clear client acknowledgment.

---

## The Workflow (copy this)

Use this process when designing a system that might need consensus — apply it precisely where it buys you something, avoid it everywhere else.

**Step 1: List the facts the whole cluster must agree on.**
Write out every piece of state in your system. For each item ask: "If two nodes disagree about this, does data get corrupted or does safety break?" Common answers: current leader, current config, lock holder, sequence number for global ordering. Rare answers: actual user data rows.

**Step 2: Separate control plane from data plane.**
Items from step 1 are consensus candidates. Everything else goes on the data plane, which will use replication, not consensus — the consistency model there depends on rung 7 and 8 tradeoffs, not this one.

**Step 3: Pick your cluster size.**
Choose 3, 5, or 7. Map the choice to fault tolerance (3→1 failure, 5→2, 7→3). Use 3 unless availability requirements demand tolerating 2 or more simultaneous node failures. Never use an even size.

**Step 4: Name the minority-must-stop behavior explicitly.**
For each consensus-backed resource, write down: "During a partition where this side cannot reach a majority, it will return [specific error] and refuse [specific operation]." Explicit beats relying on the library's default — operators need to know what will happen and what the error means.

**Step 5: Budget the commit latency.**
Estimate the round-trip time across your cluster; that's your minimum commit latency per consensus decision. If any control-plane use case needs sub-millisecond decisions at scale, you've probably misclassified something. Move it to the data plane with a weaker guarantee and document why.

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
Fix: Explain the math. A four-node cluster requires three nodes for a majority — the same requirement as five nodes, but tolerating only one failure instead of two. Want to tolerate two failures? Go to five. One? Stay at three. Even sizes are almost always wrong.

**Pitfall 2: Letting a minority keep writing**
The tell: a partition occurs, the minority side is receiving traffic, ops is under pressure, someone says "it's only temporary — let's keep it writable." The system is reconfigured or the circuit breaker is disabled.
Fix: This is the definition of split-brain. When the partition heals, you have two divergent histories claiming to be the truth; recovery ranges from hours of manual log reconciliation to permanent data loss. The minority must stop. Make the error message extremely clear so operators understand it's intentional, not a bug.

**Pitfall 3: Using consensus for high-volume data**
The tell: every write to a user table goes through a consensus round-trip. The system is correct but unbearably slow — hundreds of milliseconds per write.
Fix: Consensus belongs on the control plane. Route user data through the leader to followers via synchronous replication (rung 8 tools) if you need strong durability, but don't put every row through a full majority commit. The distinction: replication copies data; consensus agrees on coordination metadata.

**Pitfall 4: Treating consensus as free or transparent**
The tell: an engineer adds a consensus-backed distributed lock around a hot code path "just to be safe," or stores high-frequency counters in the consensus cluster. Latency spikes under load, and the cluster becomes the bottleneck.
Fix: Every consensus commit costs at least one majority round-trip. Budget this explicitly. Anything needing more than a few hundred consensus decisions per second needs a different tool.

**Pitfall 5: Conflating leader election with strong consistency of all reads**
The tell: "We use Raft, so all reads are linearizable." Follower reads are deployed to distribute read load. Clients start seeing stale data under lag, and the team is confused because "we have consensus."
Fix: Raft provides a linearizable write path, and a linearizable read path only if reads route through the leader. Follower reads are not linearizable by default. Document which reads are strong and which are stale. If you need strong reads at scale, explore leader leases and their timing assumptions, or explicit consistency tokens.

**Pitfall 6: Misstating FLP as "consensus is impossible"**
The tell: an engineer reads about FLP and concludes distributed consensus cannot work, or uses it to dismiss a design requirement for coordination.
Fix: FLP says no deterministic protocol can guarantee consensus in a fully asynchronous model. Real systems use timeouts and randomization, which sidestep the formal assumptions. Raft works in practice. The correct takeaway: consensus systems can stall under extreme conditions, so design timeouts and monitoring accordingly.

**Pitfall 7: Ignoring the stale-leader window**
The tell: a new leader is elected after a failure. For a brief period the old leader, now isolated, doesn't yet know it has been superseded, and serves stale reads to clients that haven't been redirected.
Fix: Term numbers cause an immediate step-down once the old leader hears from a higher term — but in the window between isolation and discovery, it can serve stale reads. If your application requires strict linearizability, ensure all reads go through a fresh leader (or use a leader lease with correct clock assumptions). Monitor leader churn; frequent re-elections signal network instability or mis-tuned timeouts.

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
- The original FLP paper ("Impossibility of Distributed Consensus with One Faulty Process") is dense but short. Even reading only the introduction and the result statement gives you a clearer handle on what "fully asynchronous" means and why the caveat matters.
- The etcd documentation explains how Raft is deployed in a real system, including the operational modes for read consistency, leader leases, and cluster membership changes.

**Practice:**
- Draw the quorum overlap proof for clusters of 3, 5, and 7 on paper. Pick any two majorities for each size and show the intersection.
- Build the Raft explainer artifact for a real system you work on or know well. Fill in the specific numbers: cluster size, quorum size, election timeout range, what the minority-must-stop error looks like to callers.
- If you run any etcd or ZooKeeper cluster, simulate a partition in a non-production environment: take down enough nodes to form a minority, try to write through it, observe the errors. This makes the minority-must-stop behavior concrete.

**Bridge to Rung 10:**
You now hold every primitive in the distributed systems toolkit. You know what a remote call costs (rung 1), why you can't trust the network or the clock (rungs 2, 6), how to write clients that don't amplify failures (rung 3), how to make retries safe (rung 4), what delivery guarantees are honest (rung 5), how to order events (rung 6), what consistency models mean (rung 7), when to choose CP or AP and how replication works (rung 8), and now how consensus underpins the control plane (rung 9).

The master task — rung 10 — is composition. It's not enough to know each primitive. The questions become: which consistency model does this data class actually need? Does my retry logic interact safely with my dedup logic? Does my consensus cluster election timeout pair correctly with my circuit breaker's open timeout? Does the system's failure handling at the API layer tell a coherent story with the guarantees made at the storage layer?

Coherent design is the difference between a system that works in theory and a system that holds together under incident conditions. Rung 10 is about building and defending that coherence end-to-end.

---

## Check yourself

1. Why can two conflicting decisions never both commit in a majority-quorum system?
2. A 4-node cluster and a 3-node cluster tolerate how many failures each — and why is 4 therefore a bad choice?
3. What exactly does Raft's randomized election timeout prevent?
4. State the FLP result in one sentence, including how real systems escape it.
5. Your team wants to serve reads from Raft followers to spread load. What guarantee do those reads lose, and what are two ways to get it back?

<details><summary>Answers</summary>

1. Any two majorities of the same cluster overlap in at least one node, and that node cannot have voted for (or stored) both conflicting decisions — so at most one can reach majority.
2. Both tolerate exactly 1 failure. A 4-node cluster needs 3 for quorum (2 of 4 is only half), so the fourth node adds cost and quorum burden without adding fault tolerance.
3. Simultaneous elections: if all followers timed out at once, they'd repeatedly split the vote and make no progress. Randomization makes one follower usually time out first and win before others become candidates.
4. In a fully asynchronous network, no deterministic protocol can guarantee consensus with even one faulty process — real systems escape by using timeouts and randomization, making indefinite stalling astronomically unlikely rather than provably impossible.
5. They lose linearizability (a follower may lag the leader's committed state). Get it back by routing reads through the leader, or via a leader lease (with careful clock assumptions); otherwise serve follower reads as explicitly stale.

</details>

## TL;DR

- Consensus = a cluster agreeing on one value or one log order despite crashes and lost messages; Raft's practical form is the replicated log.
- Any two majorities overlap in at least one node — that's the entire safety argument; conflicting decisions can't both reach majority.
- Use odd cluster sizes (3, 5, 7): an even size raises quorum cost without raising fault tolerance.
- A minority partition must refuse writes, no exceptions — overriding this rule is how split-brain incidents happen.
- Raft roles: follower → (randomized election timeout) → candidate → (majority of votes) → leader; a higher term always forces step-down.
- A write commits once a majority has stored it; the vote-currency rule guarantees every future leader carries all committed entries.
- Consensus is expensive (one majority round-trip per decision): use it for the control plane (leaders, locks, metadata), never for high-volume data rows.
- Raft reads are linearizable only through the leader; follower reads are stale by default — use leader leases or explicit staleness labels.
- FLP: no deterministic protocol can guarantee consensus in a fully asynchronous network — timeouts and randomization make stalling astronomically unlikely, not impossible.
- Design workflow: list must-agree facts → split control/data plane → pick odd size → name minority-stop errors → budget commit latency → document guarantees.
