# L07 — Raft Log Replication, Commitment, and Membership

> How a Raft leader forces every follower's log to mirror its own, what "committed" really means, why the commit rule has a subtle term restriction, and how to change the cluster itself without splitting it in two.

**Tier:** 7/10 - Raft: The Log | **Lesson handle:** `raft-log-replication`

## Intuition

Rung 6 got you a king: one leader per term, elected by a majority, keeping its reign alive with heartbeats. But a king who can't issue decrees is useless. This rung is about the decrees.

The mental model: the cluster's entire purpose is to agree on **one sequence of commands** — a log. Every server keeps a copy of this log and feeds it, in order, into a deterministic state machine (a key-value store, a lock table, whatever the application is). If every server applies the same commands in the same order to the same starting state, every server ends up in the same state. That's **state-machine replication**, and it's the whole game. Consensus on a log *is* consensus on the state.

Raft's move is to make this brutally simple by declaring: **the leader's log is the truth, and the leader is its only author.** Followers never negotiate, never merge, never contribute entries of their own. The leader appends; followers converge to match the leader, deleting their own conflicting entries if necessary. All the cleverness in this lesson exists to answer two questions that fall out of that dictatorship:

1. **When is an entry safe to apply?** ("Committed" — the leader can't just apply its own writes immediately, because it might die and be replaced by someone who never saw them.)
2. **How do we make sure the next king honors the old king's committed decrees?** (Leaders change; committed entries must survive every change, forever.)

The handle for this rung: *the log is the truth and the leader is its only author; commit means "a majority has written this sentence down."* Hold onto that, and one refinement we'll earn the hard way — a majority having written it down is necessary but, for old-term entries, not quite sufficient.

## What's actually happening

### The log's anatomy

Each log entry holds three things: a **command** for the state machine, the **index** (its position, 1-based), and the **term** in which the leader created it. The (index, term) pair is the entry's identity. Two entries at the same index with the same term are guaranteed to be the same entry — that's not an assumption, it's a property the protocol enforces, and it's load-bearing for everything below.

### AppendEntries: one RPC to rule the log

The leader drives all replication through a single RPC, **AppendEntries**, which doubles as the heartbeat (an AppendEntries with zero entries is a heartbeat — same consistency machinery, no payload). When a client sends a command:

1. The leader appends the entry to its own log (uncommitted).
2. It sends AppendEntries to every follower in parallel, carrying the new entry (or a batch).
3. When a **majority** of servers (counting itself) have the entry in their logs, the leader marks it **committed**, applies it to its own state machine, and replies to the client.
4. Followers learn the commit point piggybacked on later AppendEntries/heartbeats (a field called `leaderCommit`) and apply entries up to it.

Note the asymmetry: replication is eager and parallel; *learning about commitment* is lazy and piggybacked. Followers might apply an entry noticeably later than the leader did. That's fine — commitment is a global fact the moment the majority holds the entry; when each server *notices* is a local detail.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader (term 3)
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: SET x=5
    L->>L: append entry (index 8, term 3)
    par replicate
        L->>F1: AppendEntries(prevIdx=7, prevTerm=3, entry@8)
        L->>F2: AppendEntries(prevIdx=7, prevTerm=3, entry@8)
    end
    F1-->>L: success
    Note over L: majority holds index 8 → commitIndex = 8
    L->>L: apply x=5 to state machine
    L-->>C: OK
    F2-->>L: success (late — didn't change anything)
    L->>F1: next AppendEntries carries leaderCommit=8
    F1->>F1: apply x=5
```

**An entry is committed the moment a majority stores it — the leader answers the client then, and followers apply it later when the commit index reaches them via piggyback.**

### The consistency check: how followers are forced to match

Here's the mechanism that makes "the leader's log is the truth" enforceable. Every AppendEntries carries two extra fields: **prevLogIndex** and **prevLogTerm** — the index and term of the entry *immediately before* the new ones. The follower checks: *do I have an entry at prevLogIndex with exactly prevLogTerm?*

- **Yes** → append the new entries (deleting any conflicting entries at or after that point that disagree in term) and reply success.
- **No** → reply failure. Don't append anything.

On failure, the leader decrements its per-follower **nextIndex** pointer and retries, sending an earlier prevLogIndex each time, walking backward until it finds the point where the two logs agree. From there it ships everything after, overwriting the follower's divergent tail. (Implementations optimize the walk-back — the follower can hint the conflicting term and its first index so the leader can skip a whole term per round trip — but the naive one-step version is already correct.)

This check is an induction. The base case: empty logs trivially match. The inductive step: if the follower's log matched the leader's up through prevLogIndex, and it now appends the same entries the leader has after that point, it matches through the new end too. Run that induction over the whole history and you get the **Log Matching property**:

> If two logs contain an entry with the same index and term, then the logs are identical in all entries up through that index.

That's a remarkably strong statement from such a cheap check. It means a single (index, term) pair acts as a fingerprint of an entire log prefix. Raft leans on this constantly — it's why the election restriction below can compare whole logs by looking at just the last entry.

Why can followers' logs disagree with the leader's at all? Leader crashes. A leader might append entries locally, replicate them to some followers, and die. Its successor never saw those entries. Followers holding them now have garbage tails — uncommitted leftovers from a dead reign — and the consistency check systematically erases them. The critical safety point: **only uncommitted entries can ever be overwritten.** Committed entries live on a majority, and — next section — the election rules guarantee every future leader already has them.

### The election restriction: not just any winner

Rung 6's election rules (one vote per term, majority wins) guarantee at most one leader per term, but they'd happily elect a server whose log is missing committed entries. Since leaders never remove their own entries and force everyone else to match, electing a stale-logged leader would *un-commit* committed data — the one unforgivable sin.

Raft's fix lives in RequestVote: a voter **rejects any candidate whose log is less up-to-date than its own.** "Up-to-date" is a two-level comparison on the last entry:

```mermaid
flowchart TD
    A[RequestVote arrives:<br/>candidate's lastLogTerm, lastLogIndex] --> B{candidate lastLogTerm<br/>vs my lastLogTerm}
    B -->|candidate's is higher| G[Log check passes → may grant vote]
    B -->|candidate's is lower| R[REJECT: my log is more up-to-date]
    B -->|equal terms| C{candidate lastLogIndex<br/>vs my lastLogIndex}
    C -->|candidate's ≥ mine| G
    C -->|candidate's < mine| R
```

**Later last term wins; on a tie, longer log wins — a candidate must be at least as up-to-date as each voter it convinces.**

Why this suffices: a committed entry is stored on a majority. A candidate needs votes from a majority. Any two majorities intersect (rung 6's one theorem, again), so at least one voter holds the committed entry. That voter's log contains it — and by Log Matching, everything before it. If the candidate wins that voter's vote, the candidate's log is at least as up-to-date, which (with the current-term commit rule below) means it contains the entry too. This is the **Leader Completeness property**: *if an entry is committed in some term, it appears in the log of every leader of every later term.* Committed data is never lost, ever, without any explicit "transfer the committed data to the new leader" step — the election itself filters for it.

Notice what Raft did NOT do: it did not pick the server with the *most* up-to-date log, and there's no mechanism for a new leader to fetch entries it's missing (unlike, say, Multi-Paxos variants where a new leader reconciles state from acceptors). Raft only guarantees the winner is *sufficiently* up-to-date, and data only ever flows leader → follower. That one-directionality is a deliberate simplification — it's a big part of why Raft is easier to reason about than Paxos.

### The commit rule's fine print: counting only current-term replicas

Here's the subtlest thing in the Raft paper, the famous **Figure 8** scenario. You'd think the commit rule is simply "an entry replicated on a majority is committed." Almost. That rule is *unsafe* when the entry is from a **previous term**.

The scenario, with five servers S1–S5:

1. **Term 2:** S1 is leader. It appends an entry at index 2 (term 2) and replicates it to S2 only — then crashes. The entry sits on S1, S2.
2. **Term 3:** S5 wins an election with votes from S3, S4, and itself (none of whom have the index-2 entry, so the election restriction doesn't block it). S5 appends its *own* entry at index 2 (term 3) locally, then crashes before replicating it anywhere.
3. **Term 4:** S1 comes back and wins the election (its log — last entry term 2 — beats S2, S3, S4's, and it doesn't need S5's vote). S1 continues replicating its old index-2/term-2 entry and gets it onto S3. **The term-2 entry is now on a majority: S1, S2, S3.** Is it committed?
4. **If S1 said yes** and applied it — then crashed — S5 could still win term 5 (its last entry has term 3, which beats last-term-2 logs; it collects votes from S2, S3, S4). S5 would then propagate *its* index-2/term-3 entry, overwriting the term-2 entry on everyone. An "applied" entry just vanished from the log. Catastrophe.

The problem: majority-replication of an *old-term* entry doesn't prevent a server with a *newer-term* conflicting entry from winning an election, because the election restriction compares **terms first**, and the old entry's term loses that comparison even from a majority of logs.

Raft's fix is minimal and slightly counterintuitive: **a leader only ever counts replicas to determine commitment for entries of its own current term.** In step 3/4 above, S1 (leader of term 4) may not declare the term-2 entry committed no matter how many servers hold it. Instead, S1 commits it *indirectly*: it appends a new entry of term 4, and when *that* reaches a majority, everything before it — including the term-2 entry — becomes committed at once (Log Matching guarantees the prefix travels with it). And now it's genuinely safe: a majority holds an entry with term 4 at the tip, so no server with a term-3 log tip can outvote that majority anymore.

Replay the failure with the fix: if S1 crashes *before* getting a term-4 entry onto a majority, the term-2 entry was never declared committed, no client was answered, and S5 overwriting it destroys nothing that was promised. If S1 crashes *after*, S5 can no longer win — the majority's last-log-term is 4 and beats S5's 3. Both branches are safe. This is why real Raft implementations have every fresh leader immediately append a no-op entry in its new term: it's the vehicle for committing all inherited entries promptly, without waiting for the next client write.

> **Common misconception:** "An entry on a majority of servers is committed." No — *presence on a majority* and *committed* are different predicates. Committed means the leader of some term counted a majority of replicas **for an entry of that same term** (which then commits its whole prefix). The Figure-8 entry sat on a majority and was still legally overwritten. Corollary misconception: "the election picks the server with the most complete log." It picks *a* server whose log is at least as up-to-date as a majority's — which, with the current-term commit rule, is enough to guarantee it holds every committed entry, but not every uncommitted one.

### Log compaction: snapshots, in brief

Logs grow forever; disks don't. Raft compacts with **snapshots**: each server independently serializes its state machine's current state at some applied index, records the last included index and term (needed to keep the consistency check working across the boundary), and discards the log up to that point. Snapshots only ever cover *committed, applied* entries, so nothing that could still change is thrown away. If a follower is so far behind (or freshly joined) that the entries it needs have been compacted away, the leader ships the whole snapshot via an **InstallSnapshot** RPC and resumes normal AppendEntries from there. Conceptually minor, operationally essential.

### Membership changes: the cluster reconfiguring itself

Everything above assumes a fixed set of servers. Real clusters need to grow, shrink, and replace machines. The naive approach — push a new configuration to every server and have each switch when it receives it — is broken, and it's worth seeing exactly why.

Suppose you grow a 3-server cluster {S1, S2, S3} to 5 by adding S4, S5. During the transition, some servers still operate under C_old (majority = 2 of 3) while others operate under C_new (majority = 3 of 5). Now this can happen in the same term window: S1 and S2, still on C_old, form a 2-of-3 majority and elect a leader; S3, S4, S5, on C_new, form a 3-of-5 majority and elect a *different* leader. Two disjoint groups, each holding a legitimate majority *by its own configuration's rules*. Two leaders, two logs diverging, clients answered by both — split brain, manufactured entirely by the configuration change, no network partition required. The invariant that saved us everywhere else — any two majorities intersect — silently broke, because the two majorities were computed against different denominators.

Raft's original answer is **joint consensus**: transition through an intermediate configuration C_old,new in which every decision — elections *and* commitment — requires a majority of C_old **and separately** a majority of C_new. The leader appends C_old,new as a log entry (configurations are just log entries; servers adopt a configuration as soon as it's in their log, not waiting for commit); once C_old,new is committed under joint rules, the leader appends C_new; once C_new commits, the change is done and old servers can shut down. At no instant can C_old and C_new each independently form a deciding majority — the joint phase always stands between them, and it demands both.

The simpler alternative, favored in Ongaro's dissertation and most modern implementations (etcd's Raft library among them): **single-server changes**. Only add or remove one server at a time. The observation: any majority of the old config and any majority of the new config necessarily overlap when they differ by one member — so the disjoint-majorities disaster is structurally impossible, no joint phase needed. Need to change three servers? Do three sequential single-server changes, each committing before the next begins. Two practical companions: new servers usually join as **non-voting learners** first, catching up on the log so a voting change doesn't stall commitment behind an empty replica; and a leader asked to remove *itself* keeps leading until C_new commits, then steps down.

## The workflow (copy this)

When you need to reason about a Raft log question — in an interview, a design review, or debugging an etcd incident — walk this sequence:

1. **Draw the logs.** Servers as rows, indexes as columns, term number in each cell. Every Raft argument becomes tractable as this picture; almost none are tractable without it. → verify: you can point at each server's last (index, term).
2. **Locate the commit index.** Find the highest entry that a leader counted onto a majority *in that leader's own term*. Everything at or before it is committed; everything after is provisional and legally erasable. → verify: for the entry you marked, name the term of the leader that committed it and confirm it equals the entry's term (or the entry precedes such an entry).
3. **Run any proposed election through the restriction.** For each candidate, compare (lastLogTerm, lastLogIndex) against each potential voter; check whether a majority can legally vote yes. → verify: every electable candidate's log contains your step-2 commit point.
4. **Replay AppendEntries convergence for divergent followers.** Walk nextIndex backward to the match point; everything after gets overwritten. → verify: only entries *above* the commit index got deleted.
5. **For membership questions, compute majorities under each configuration in play** and check for a possible disjoint pair. → verify: either a joint phase or a single-server delta makes disjoint majorities impossible.

The same five steps are the code-review checklist for anyone implementing or operating this stuff: where's the commit index, who can win, what gets overwritten, do the quorums overlap.

## Produce the artifact

Build the Figure-8 scenario with your own hands — it's the exam question for this entire rung. On paper or in a text file:

1. Draw five servers S1–S5, empty logs except index 1 = term 1 on everyone.
2. Execute the four-step timeline from the "fine print" section above, redrawing the grid after each step. At step 3, mark the moment the term-2 entry reaches S1, S2, S3.
3. **Branch A (broken rule):** declare it committed, crash S1, elect S5 in term 5 (list the exact voters and check each vote against the election restriction), and overwrite index 2. Write one sentence naming the violated guarantee (Leader Completeness / state-machine safety).
4. **Branch B (real rule):** S1 appends a term-4 no-op at index 3, replicates it to S2 and S3, and only then commits index 2 and 3 together. Now attempt S5's term-5 election and show, voter by voter, why it fails.
5. Cap it with a three-line summary: *what the naive rule was, the exact interleaving that breaks it, the fix.*

If you can produce this from memory a day later, you understand Raft commitment better than most working engineers. Optional extension: sketch the disjoint-majorities diagram for a 3→5 membership change and show which servers form each phantom majority.

## Pitfalls

- **Applying before committing.** The leader must not apply an entry (or answer the client) when it merely *has* the entry, or even when it's on a majority from an old term — only when the current-term counting rule says committed. Figure 8 is the punishment.
- **Confusing "in the log" with "durable."** Followers acknowledge AppendEntries after persisting; a follower's volatile buffer doesn't count. Raft's majority math assumes acked = fsynced (the paper's persistent state). Implementations that ack before persisting silently break the intersection argument after a power failure.
- **Thinking followers can "fill in" a new leader.** Data flows one way. If an entry isn't in the new leader's log, it's gone — the guarantee is only that *committed* entries are always already there.
- **Treating heartbeats and replication as separate machinery.** They're the same RPC. A heartbeat still carries prevLogIndex/prevLogTerm and leaderCommit — it detects divergence and advances followers' commit knowledge even when idle.
- **Forgetting that configuration entries take effect on *append*, not commit.** A server uses the newest configuration in its log immediately. Getting this wrong in either direction breaks the joint-consensus argument.
- **Client-visible duplicates.** Commit guarantees the log applies exactly once *per server*, but a client that times out and retries can get its command into the log twice. Real systems layer session IDs + sequence numbers on top; Raft alone doesn't give you exactly-once semantics at the client boundary.
- **Assuming reads are free.** A leader that serves reads from local state without confirming leadership can serve stale data after being silently deposed. (Full treatment belongs to rung 9's leases; just don't walk out of this rung thinking commitment solved reads.)

## Terms used

- **State-machine replication** — replicate a log of commands; apply deterministically in order; identical state everywhere.
- **AppendEntries** — leader→follower RPC carrying new entries, the consistency-check fields, and leaderCommit; empty payload = heartbeat.
- **prevLogIndex / prevLogTerm** — identity of the entry just before the batch; the follower must hold exactly this entry or reject.
- **nextIndex / matchIndex** — leader's per-follower bookkeeping: next entry to send, highest entry known replicated.
- **Commit index** — highest log index known committed; entries at or below are safe to apply and immortal.
- **Log Matching property** — same (index, term) in two logs ⇒ identical logs up through that index.
- **Election restriction** — voters refuse candidates with less up-to-date logs (last term, then last index).
- **Leader Completeness** — every leader of every later term holds every entry committed in an earlier term.
- **Figure 8 / current-term commit rule** — a leader counts majorities only for its own term's entries; old-term entries commit as prefix-passengers.
- **Snapshot / InstallSnapshot** — compact applied log prefix into a state image; ship it whole to hopelessly lagging followers.
- **Joint consensus (C_old,new)** — transition config requiring majorities of both old and new sets for every decision.
- **Single-server change** — reconfigure one member at a time so consecutive configs' majorities always overlap.
- **Learner (non-voting member)** — replica receiving the log without counting toward majorities, typically pre-voting catch-up.

## Going deeper

- Ongaro & Ousterhout, *In Search of an Understandable Consensus Algorithm* (the Raft paper) — sections 5.3–5.4 are this lesson; Figure 8 is the diagram to internalize; section 6 covers membership, section 7 snapshots.
- Diego Ongaro's PhD dissertation, *Consensus: Bridging Theory and Practice* — the fuller treatment: single-server changes, the readable TLA+ spec, and a bug found in an earlier single-server-change formulation (a good humility lesson: even the simplification needed care).
- Kleppmann, *DDIA* ch. 9 — situates Raft-style total order broadcast among the consistency models; read it to connect "committed log entry" to "linearizable operation."
- The Raft visualization at raft.github.io and the "Raft Scope" interactive — step through elections and log repair; watching nextIndex walk backward once is worth pages of prose.
- etcd's raft library documentation — the most-read production Raft; note its choices: single-server changes, learners, and pre-vote.
- Ahead: rung 8 rebuilds the same majority-overlap safety core from Paxos's angle — after Figure 8, Paxos's "adopt the highest-numbered accepted value" rule will look like a familiar friend in different clothes.

## Check yourself

1. A follower receives AppendEntries with prevLogIndex=10, prevLogTerm=5, but its own entry at index 10 has term 4. What does it do, what does the leader do next, and what property ensures this terminates with matched logs?
2. State the Log Matching property and explain in two sentences why the consistency check's induction makes it hold.
3. In the Figure-8 scenario, the term-2 entry at index 2 reaches servers S1, S2, S3 — a majority — while S1 leads term 4. Why exactly is it still unsafe to commit, and what must happen before it becomes committed?
4. Why does electing a leader by "most votes from any majority, subject to the up-to-date check" guarantee no committed entry is ever lost? Name the two overlap arguments involved.
5. You switch a 3-node cluster directly to a 5-node configuration by broadcasting the new member list. Describe a concrete interleaving that produces two simultaneous leaders, and name both mechanisms Raft offers to prevent it.

<details><summary>Answers</summary>

1. The follower rejects the RPC (its entry at index 10 doesn't match term 5). The leader decrements nextIndex for that follower and retries with an earlier prevLogIndex, walking back until follower and leader agree at some index; from there it resends all subsequent entries, and the follower deletes its conflicting tail and appends the leader's. Termination is guaranteed because nextIndex only decreases toward index 0, where the logs trivially agree (empty prefix), so a match point always exists.
2. Log Matching: if two logs contain an entry with the same index and term, the logs are identical in all preceding entries. It holds by induction: a leader creates at most one entry per (index, term) and never modifies its own log, and a follower only accepts an entry after proving it holds the exact same previous entry — so agreement at any point implies agreement at the point before it, all the way down.
3. Because the entry's term (2) is older than the current term (4), a majority holding it does not block elections: the election restriction compares last log *terms* first, so S5 — holding a term-3 entry — could still assemble a majority (S2, S3, S4 in term 5) and win, then overwrite index 2 everywhere. It becomes committed only when S1 replicates an entry of its own term 4 to a majority; that commits the term-4 entry and, via Log Matching, the whole prefix including index 2 — and simultaneously makes S5 unelectable, since a majority now ends in term 4.
4. Overlap one: a committed entry sits on a majority of servers; the winning candidate collected votes from a majority; the two sets intersect, so some voter held the entry. Overlap two (the up-to-date check plus current-term commit rule): that voter only granted its vote because the candidate's log was at least as up-to-date, which — since the entry was committed with a current-term majority whose last terms/indexes reflect it — forces the candidate's log to contain the entry. Together: every future leader holds every committed entry (Leader Completeness).
5. S1, S2, S3 are the old cluster; S4, S5 are added. S1 and S2 haven't yet received the new configuration and compute majorities as 2-of-3: they elect S1 with S2's vote. Meanwhile S3, S4, S5 hold the new configuration and compute majorities as 3-of-5: they elect S3 with S4's and S5's votes. Both quorums are valid under their own configuration and share no member — two leaders at once. Preventions: joint consensus (an intermediate C_old,new phase where every election and commit needs a majority of *both* configurations), or single-server changes (alter membership one node at a time, so any old-config majority and new-config majority must overlap).

</details>

## TL;DR

- Raft replicates a log of commands; identical logs applied in order produce identical state machines — the log *is* the system.
- The leader is the log's only author; AppendEntries (also the heartbeat) pushes entries and forces followers to match, overwriting uncommitted divergent tails.
- The consistency check (prevLogIndex/prevLogTerm, reject on mismatch, leader walks nextIndex back) yields Log Matching: same (index, term) ⇒ identical prefix.
- Committed = the leader counted the entry onto a majority **in the leader's own current term**; committed entries are applied, answered to clients, and immortal.
- Old-term entries are never committed by counting (Figure 8); they commit as passengers when a current-term entry reaches a majority — hence the new-leader no-op.
- Elections filter for completeness: voters reject candidates with a less up-to-date log (last term, then last index), so every future leader already holds all committed entries — data never flows follower → leader.
- Snapshots compact the applied prefix; InstallSnapshot rescues followers who fell behind the compaction horizon.
- Naive config switches let old and new configurations form disjoint majorities → two leaders; fix with joint consensus (majorities of both) or one-server-at-a-time changes.
- Configuration entries take effect when appended, not when committed; new nodes join as non-voting learners first.
- Rule of thumb for any log question: draw the grid of (index, term) cells, find the commit index, run the election restriction — the answer falls out.
