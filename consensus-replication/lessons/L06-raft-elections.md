# Raft Leader Election
> How a cluster with no boss elects exactly one — using numbered terms, randomized timeouts, and the fact that any two majorities must overlap.

**Tier:** 6/10 - Raft: The Election | **Lesson handle:** `raft-elections`

## Intuition

Everything on the previous rungs had a hidden dependency we never resolved. Single-leader replication (rung 2) assumed *someone* picks the leader, and failover — the process of picking a new one — was exactly where things went wrong: two nodes both believing they're primary, lost writes, split brain. Quorums (rung 5) let us dodge the leader entirely, but we paid for it with concurrent-write conflicts and non-linearizable reads. What we actually want is the best of both: one node deciding the order of writes (so there are no conflicts), chosen and re-chosen *automatically and safely* when nodes crash.

That is the consensus problem: get a group of machines to agree on a single value — or a single sequence of values — even while some of them crash, restart, or get cut off by the network. "Who is the leader right now?" is itself a consensus question, and it's the one Raft answers first.

Raft's core metaphor, and the handle for this rung: **a term is a numbered reign; at most one king per term, and everyone ignores letters stamped with an old reign.** Time in a Raft cluster is divided into terms — reign #1, reign #2, reign #3. Each term has at most one leader. If a king goes silent, the nobles don't fight a civil war with two simultaneous kings; someone declares a *new, higher-numbered* reign and stands for election in it. Every message carries its term number, and the rule that keeps the kingdom sane is brutally simple: any message stamped with an old term is refused, and any node that *sees* a newer term immediately submits to it — including a deposed king who was ruling in blissful ignorance behind a network partition.

Why does this produce at most one leader per term? Because winning requires votes from a **majority** of the cluster, each node votes **at most once per term**, and any two majorities of the same set must share at least a node. Two candidates can't both assemble a majority in the same term, because the shared voter only voted for one of them. This is the same overlap argument you learned for quorums in rung 5 (W + R > N means the sets intersect) — Raft applies it to ballots instead of reads and writes.

The last piece is timing. If every follower noticed a dead leader at the same instant, they'd all stand for election simultaneously, split the vote, and repeat forever. Raft breaks the symmetry with randomness: each node waits a slightly different random amount of time before declaring candidacy. Usually one node's timer fires first, it wins before anyone else even wakes up, and the election is over in a single round trip.

## What's actually happening

### The consensus problem, stated properly

You have N servers (Raft is typically described with N = 5, tolerating 2 failures). You want them to behave, from the outside, like a single reliable machine. Servers may crash and recover; the network may delay, drop, or reorder messages; messages may take arbitrarily long. The one thing Raft assumes you *don't* have is Byzantine behavior — no lying or corrupted nodes, just crashed or slow ones.

Raft (from Ongaro & Ousterhout's paper "In Search of an Understandable Consensus Algorithm") deliberately decomposes the problem into three subproblems:

1. **Leader election** — choose one node to be in charge (this lesson).
2. **Log replication** — the leader accepts commands and replicates them to everyone (rung 7).
3. **Safety** — invariants ensuring elected leaders never overwrite committed history (mostly rung 7, but the term machinery here is where safety starts).

This decomposition is Raft's whole pitch. Paxos (rung 8) solves the same problem with the same majority-overlap core, but its decomposition is famously harder to hold in your head. Raft chose understandability as a first-class design goal.

### Server states: follower, candidate, leader

At any moment, every Raft server is in exactly one of three states:

- **Follower.** Passive. Responds to requests from leaders and candidates; issues no requests of its own. Every server starts here.
- **Candidate.** A follower that stopped hearing from a leader, gave up waiting, and is now asking for votes.
- **Leader.** Won an election. Handles all client requests, and continuously broadcasts heartbeats to assert it's alive.

```mermaid
stateDiagram-v2
    [*] --> Follower
    Follower --> Candidate: election timeout fires\n(no heartbeat heard)
    Candidate --> Leader: receives votes from\na majority of servers
    Candidate --> Follower: discovers current leader\nor a newer term
    Candidate --> Candidate: election timeout again\n(split vote) -> new term,\nnew election
    Leader --> Follower: sees a message with\na higher term
```

**The entire Raft election protocol is this one state machine — and note that every state has an arrow back to Follower triggered by seeing a higher term.**

### Terms: a logical clock for reigns

Time is divided into **terms**, numbered with consecutive integers. Each term begins with an election. If a candidate wins, it serves as leader for the rest of that term. If the vote splits and nobody wins, the term simply ends with no leader, and a new term (with a new election) begins shortly after. So every term has *at most* one leader — possibly zero.

Terms function as a logical clock (you don't need Lamport's general formulation here — just the idea that a counter can order events when wall clocks can't be trusted):

- Every server persists its `currentTerm` — crucially, to stable storage, so it survives a crash and restart.
- **Every RPC carries the sender's term.** Both requests and responses.
- If a server receives *any* message with a term **higher** than its own, it updates `currentTerm` to that value and — if it was a candidate or leader — immediately reverts to follower. The reign it was living in is over; it just found out late.
- If a server receives a request with a term **lower** than its own, it rejects it. That's the stale letter from the old reign, and it goes in the bin.

This pair of rules is doing enormous work. Consider a leader that gets partitioned away from the cluster. The other side elects a new leader in term 5 while the old leader still believes it rules term 4. When the partition heals, the very first message the old leader receives from anyone in term 5 — or the first rejection stamped "term 5" in response to its own messages — forces it to step down. And in the meantime, while still deluded, every request it sent was stamped "term 4" and got rejected by every node that had moved on. A stale leader is not dangerous in Raft because *nobody listens to it*: it can talk, but its letters carry the old seal.

> **Common misconception:** "The election timeout detects that the leader has *crashed*." No — it detects that the leader is *unreachable or silent from this follower's point of view*. A perfectly healthy leader on the other side of a network partition, or one stalled in a long GC pause, triggers elections just the same. Raft never distinguishes a dead node from a slow or partitioned one (no failure detector can, in an asynchronous network), and it doesn't need to: the term mechanism guarantees that whichever leader ends up with the newer term wins, and the other steps down. There can transiently be two nodes that *think* they're leader — but never two in the same term, and the older-term one can't get anything done. Why it also can't commit writes is rung 7's story.

### Heartbeats and the election timeout

A leader asserts its authority by sending periodic **heartbeats** to every follower — in Raft these are AppendEntries RPCs carrying no log entries (the same RPC does log replication in rung 7; empty ones are pure "I'm alive"). Heartbeats go out on a short fixed interval.

Each follower runs an **election timeout**: a timer, reset every time the follower hears from the current leader (or grants a vote to a candidate). If the timeout expires with no contact, the follower concludes the reign has ended and starts an election. The paper suggests election timeouts randomly chosen from a range like 150–300 ms, with heartbeats sent much more frequently than that; the safe operating regime is:

```
broadcastTime << electionTimeout << MTBF
```

Heartbeats must arrive many times per timeout window (or healthy leaders get deposed constantly), and timeouts must be far shorter than the mean time between server failures (or the cluster spends its life electing).

### The election itself: RequestVote

When a follower's election timeout fires, it:

1. Increments `currentTerm` (declaring a new reign).
2. Transitions to **candidate**.
3. Votes for itself.
4. Sends **RequestVote RPCs** in parallel to every other server.
5. Restarts its election timer.

Each receiving server applies the voting rule:

- If the candidate's term is older than mine → reject.
- If I have **already voted for someone else in this term** → reject. One ballot per term, and `votedFor` is persisted to stable storage — so a server that votes, crashes, and restarts cannot be tricked into voting twice in the same term. (Without persistence, a crash-and-reboot could mint the double vote that lets two leaders win one term.)
- Otherwise → grant the vote, record `votedFor`, reset my election timeout.

(There is one more condition — the voter compares the candidate's log with its own and refuses candidates with less up-to-date logs. That *election restriction* is what makes elections safe for committed data, and it belongs to rung 7. For this rung, take on faith that a vote can also be refused on log-freshness grounds.)

The candidacy resolves one of three ways:

- **It wins:** votes from a majority of the full cluster (counting its own). It becomes leader and immediately blasts heartbeats to everyone, establishing authority and stopping further timeouts from firing.
- **Another leader emerges:** the candidate receives a heartbeat/AppendEntries from a node claiming leadership with a term ≥ its own. It concedes and reverts to follower. (If the claimed term were *smaller*, it would reject the RPC and stay a candidate — old reign, bin.)
- **Nobody wins (split vote):** votes scatter, no majority forms, and the candidate's election timer fires again. It bumps the term once more and re-runs the election.

```mermaid
sequenceDiagram
    participant A as S1 (follower)
    participant B as S2 (follower)
    participant C as S3 (leader, term 4)
    participant D as S4 (follower)
    participant E as S5 (follower)
    Note over C: Leader crashes
    Note over B: S2's randomized timeout fires first
    B->>B: term=5, vote for self
    B->>A: RequestVote(term 5)
    B->>D: RequestVote(term 5)
    B->>E: RequestVote(term 5)
    A-->>B: vote granted (term 5)
    D-->>B: vote granted (term 5)
    Note over B: 4 of 5 votes = majority -> LEADER for term 5
    B->>A: AppendEntries heartbeat (term 5)
    B->>D: AppendEntries heartbeat (term 5)
    B->>E: AppendEntries heartbeat (term 5)
    Note over C: Later, S3 restarts, still thinks term 4
    C->>E: AppendEntries (term 4)
    E-->>C: REJECTED - my term is 5
    Note over C: Sees higher term -> steps down to follower
```

**One timeout fires, one round trip of votes, heartbeats lock it in — and the old leader is neutralized the moment it hears the new term.**

### Why at most one leader per term: the majority-overlap argument

Suppose candidates X and Y both win term 7. X gathered votes from a majority Mx; Y from a majority My. In a cluster of N nodes, any two majorities satisfy |Mx| + |My| > N, so Mx ∩ My is non-empty — some server S voted for both. But S persists `votedFor` and grants at most one vote per term. Contradiction. Therefore at most one leader per term, with no clocks, no coordinator, no configuration — pure counting.

This is also why Raft clusters use odd sizes and why availability is quantized: a 5-node cluster needs 3 votes, so it survives 2 failures; a 4-node cluster *also* needs 3 votes and *also* survives only 2 failures, while adding a fourth machine to fail. If a majority of nodes are down or unreachable, no election can succeed and the cluster stops accepting writes — Raft explicitly chooses consistency over availability under partition.

### Split votes and randomized timeouts

The failure mode the design must handle: leader dies, several followers time out at nearly the same moment, all become candidates in the same new term, and each grabs a couple of votes — no majority. Everyone times out and tries again. If timeouts were identical, this could repeat indefinitely (this is the liveness problem that the FLP result, coming in rung 8, says no deterministic asynchronous protocol can fully escape).

Raft's fix is almost embarrassingly simple: **each server picks its election timeout uniformly at random from an interval, fresh each time.** With spread-out timeouts, in most rounds a single server times out first, wins before rivals awaken, and its heartbeats reset everyone else's timers. Even when a split vote does occur, the *next* round's fresh random draws make a repeat collision less likely, so repeated splits die out quickly in practice. The paper reports this approach elects leaders rapidly and considers it a major understandability win over ranking-based schemes, which they found subtly fragile. Randomness for liveness, counting for safety — keep those two roles separate in your head.

> **Common misconception:** "Higher term = better leader / more up-to-date data." A term number is not a fitness score. A flaky node with a twitchy network link can time out repeatedly and inflate its term far beyond the cluster's — while holding a hopelessly stale log. The term mechanism only guarantees *uniqueness within a term* and *deposition of the old*; it says nothing by itself about the winner having the right data. What stops the stale-but-high-term node from winning is the election restriction (voters refuse candidates with older logs — rung 7). What a wandering high term *can* do is disrupt: a partitioned node returns with term 47 and forces a perfectly good leader in term 9 to step down and re-elect. That disruption is real; production Raft implementations soften it with mechanisms like Pre-Vote (a candidate first checks it could plausibly win before incrementing its term), described in Ongaro's thesis and adopted by real systems such as etcd.

## The workflow (copy this)

When you need to reason about a Raft election scenario — an interview whiteboard, an incident review, a design doc — walk it with this checklist:

1. **Write down the cluster size N and the majority size** (⌊N/2⌋ + 1). Every question about "can X get elected / can the cluster make progress" reduces to whether a majority is reachable. → verify: 5 nodes → 3; 4 nodes → 3; 3 nodes → 2.
2. **Track each node's `currentTerm` and `votedFor`** as columns in a table. These are the only two pieces of persistent election state. Advance them event by event.
3. **For every message, stamp the term and apply the two rules mechanically:** receiver's term higher → sender's request rejected (and the response's term forces the sender to step down); message's term higher → receiver adopts it and reverts to follower. Never reason about "who is really the leader" — only about terms and majorities.
4. **For every candidacy, list who can still vote in that term.** A node that already voted (or already advanced past that term) is unavailable as a voter. Count: majority or not?
5. **For liveness questions, ask "whose timeout plausibly fires first, and can its RequestVotes reach a majority?"** Partitions turn this into a graph-reachability check: a candidate in a minority partition can never win; a candidate in a majority partition eventually will.
6. **For any "two leaders?!" scare, check the terms.** Two simultaneous self-believed leaders in *different* terms is normal and harmless during transitions; two in the *same* term means someone violated persistence of `votedFor` or miscounted a majority — an implementation bug, not a protocol behavior.

This mechanical style — terms and vote-tables, never intuition about "who's in charge" — is exactly how the Raft paper's safety argument works, and it scales to every gnarly scenario.

## Produce the artifact

Run one full election trace by hand, on paper or in a text file. Setup: five servers S1–S5, all followers in term 3, S3 the leader of term 3. Trace this exact scenario, maintaining a table of (state, currentTerm, votedFor) per server at each step:

1. S3 is partitioned away from {S1, S2, S4, S5} (it keeps running).
2. S5's election timeout fires first. Show its transition, term bump, self-vote, and RequestVotes.
3. S1 and S2 grant votes; S4's messages are delayed. Does S5 win? With whose votes, and what's the count?
4. S5 begins heartbeats. Show what happens to S4's pending timeout when a heartbeat arrives.
5. The partition heals. S3 (still leader, term 3) sends a heartbeat to S1. Write the exact exchange, term stamps included, and S3's resulting state change.
6. **Extension:** rewind to step 2 and have S5 *and* S2 time out simultaneously. Play out the split vote (who can vote for whom, given one-vote-per-term?), then the re-election in the next term.

You're done when your table never shows two leaders in the same term at any row, and when you can point at the specific rule (stale-term rejection, one-vote-per-term, higher-term step-down) justifying every single transition. Keep this trace — rung 7 extends the same scenario with log entries.

## Pitfalls

- **Confusing "no leader visible to me" with "no leader exists."** A follower behind a partition will start elections against a healthy cluster. It will lose (can't reach a majority), but its term keeps climbing. Design consequence: rejoining nodes can disrupt a stable leader — hence Pre-Vote in production systems.
- **Forgetting that `currentTerm` and `votedFor` must be persisted before responding.** An implementation that acks a vote before fsync-ing `votedFor` can crash, restart amnesiac, and vote again in the same term — breaking the one-leader-per-term proof. This is a classic real-world Raft implementation bug.
- **Thinking heartbeat interval and election timeout are independent knobs.** Set the election timeout too close to the heartbeat interval (or run on a network whose delays approach the timeout) and you get spurious elections under load; set it very long and failover takes that long. The constraint is broadcastTime << electionTimeout << MTBF, and violating the left inequality manifests as mysterious leadership churn during traffic spikes or GC pauses.
- **Even-sized clusters.** 4 nodes tolerate the same number of failures as 3 (one, wait — check yourself: majority of 4 is 3, so it tolerates 1 failure; majority of 3 is 2, also 1 failure) while adding a node that can fail and a vote that can split. Use odd N.
- **Believing a deposed leader can corrupt data during the overlap window.** Two self-believed leaders in different terms can coexist briefly, but the old one's requests are stamped with the old term and rejected everywhere that matters. (The full argument for why it can't commit writes needs the log machinery — rung 7.)
- **Treating elections as rare, exotic events.** Any GC pause, VM migration, or network blip longer than the election timeout triggers one. Healthy clusters hold elections routinely; monitoring term numbers over time is a first-class health signal in real deployments.

## Terms used

- **Consensus** — getting a set of unreliable machines to agree on a value or sequence despite crashes and network faults.
- **Term** — Raft's numbered epoch; begins with an election, has at most one leader, orders events like a logical clock.
- **Follower / Candidate / Leader** — the three server states; passive, campaigning, ruling.
- **RequestVote RPC** — the message a candidate sends to ask for a ballot in its term.
- **AppendEntries RPC** — the leader's message for replicating log entries; sent empty, it is the heartbeat.
- **Heartbeat** — an empty AppendEntries asserting the leader is alive, resetting follower timeouts.
- **Election timeout** — randomized per-node timer; expiry with no leader contact triggers candidacy.
- **Split vote** — an election round where no candidate reaches a majority; resolved by re-election in a higher term with fresh random timeouts.
- **Majority (quorum)** — ⌊N/2⌋ + 1 servers; any two majorities intersect, which is the entire safety basis.
- **`votedFor`** — the persisted record of this server's single ballot in the current term.
- **Stale-term rejection** — refusing any request stamped with a term lower than one's own.
- **Step-down rule** — any leader or candidate that observes a higher term reverts to follower immediately.
- **Split brain** — two nodes simultaneously acting as leader with effect; Raft prevents the harmful version by making old-term leaders powerless.
- **Pre-Vote** — a production refinement where a would-be candidate polls whether it could win *before* incrementing its term, preventing disruptive elections from rejoining nodes.

## Going deeper

- **Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm" (2014)** — read §5.1–5.2 for exactly this lesson's material, plus Figure 2, which is the whole protocol on one page. Genuinely one of the most readable systems papers ever written.
- **Diego Ongaro's PhD thesis, "Consensus: Bridging Theory and Practice"** — expands the paper; the Pre-Vote discussion and the timing/availability analysis live here.
- **The Raft visualization at raft.github.io and the "Secret Lives of Data" interactive walkthrough** — watching randomized timeouts race and split votes resolve does more for intuition than any prose.
- **Kleppmann, DDIA ch. 9** — situates leader election inside the broader consensus/total-order-broadcast picture and connects it to what rungs 8–9 cover.
- **etcd's raft package documentation** — a production-grade implementation's notes on what the paper leaves out (Pre-Vote, leader lease reads, learner nodes); a preview of rung 10.

## Check yourself

1. Why can two candidates never both win the same term? Name every rule the argument depends on.
2. A leader for term 6 is partitioned away for ten minutes while the rest of the cluster elects a new leader in term 7 and keeps working. The partition heals. Walk through, message by message, how the old leader is neutralized — and why nothing it did during the partition harmed the cluster.
3. What problem do *randomized* election timeouts solve, and why doesn't Raft need randomness for safety — only for liveness?
4. Which two pieces of election state must survive a crash, and what specifically breaks if each one is lost on restart?
5. Your 5-node cluster shows term numbers climbing steadily all afternoon while the same node remains leader. What is happening, and what production mechanism addresses it?

<details><summary>Answers</summary>

1. Winning requires votes from a majority of the cluster; each server grants at most one vote per term (`votedFor`, persisted to stable storage); and any two majorities of N servers must share at least one server. That shared server voted for at most one of the two candidates, so at most one can have reached a majority. Depends on: majority-vote requirement, one-vote-per-term, persistence of `votedFor`, and the pigeonhole overlap of majorities.
2. During the partition, every request the old leader sends is stamped term 6; every node that participated in term 7 rejects it (stale-term rejection), so it accomplishes nothing that counts. After healing, the first message it receives carrying term 7 — a heartbeat from the new leader, or a rejection response stamped term 7 to one of its own RPCs — causes it to set `currentTerm` = 7 and revert to follower (step-down rule). Nothing was harmed because a leader that can't get its messages accepted by a majority can't commit anything.
3. Randomized timeouts solve the split-vote livelock: if all followers timed out identically, they'd repeatedly become simultaneous candidates and divide the vote forever. Random draws make one node usually fire first and win alone. Safety never depends on this — even with simultaneous candidates and endless split votes, the majority + one-vote-per-term rules still guarantee at most one leader per term. Randomness only ensures the protocol eventually *finishes*, not that it's *correct*.
4. `currentTerm` and `votedFor`. Lose `votedFor` and a restarted server can vote twice in one term, allowing two majorities and two leaders in the same term. Lose `currentTerm` and a restarted server could regress to an older term — accept stale-term messages it should reject, or reuse a term number in ways that break the one-reign-per-number invariant.
5. Some node (likely flaky or behind an intermittent partition) keeps timing out, incrementing its term, and starting doomed elections; each attempt forces a term bump across the cluster (and can transiently depose a healthy leader). The production fix is Pre-Vote: a node first asks whether a majority would plausibly vote for it before actually incrementing its term and campaigning.

</details>

## TL;DR

- Consensus = many unreliable machines agreeing on one value/sequence; "who leads?" is the first instance Raft solves.
- Raft decomposes into leader election + log replication + safety; this rung is election.
- Three states: follower (passive), candidate (campaigning), leader (heartbeating). All start as followers.
- Time = numbered **terms**; each term has at most one leader, possibly zero (split vote).
- Every message carries a term: lower-term requests are rejected; seeing a higher term forces anyone — including a leader — down to follower.
- Election: timeout fires → increment term, vote for self, RequestVote to all → majority wins → heartbeats suppress further elections.
- At most one leader per term because any two majorities overlap and each node casts one persisted vote per term.
- Randomized election timeouts break split-vote symmetry — randomness buys liveness; counting majorities buys safety.
- `currentTerm` and `votedFor` must be persisted before responding, or the one-leader proof collapses on crash-restart.
- A stale leader isn't dangerous — it's ignored; term numbers, not wall clocks, decide who's in charge.
