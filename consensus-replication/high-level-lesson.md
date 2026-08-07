# Consensus & Replication — The High-Level Lesson

> One self-contained mini-course over the whole ladder: why we copy data, how leaders and quorums keep copies honest, Raft and Paxos step by step, leases and fencing tokens, and how etcd, ZooKeeper, Postgres, and Kafka wear the theory in production. Built for voice Q&A — everything you need is in this one file.

Canon behind everything here: Kleppmann's *Designing Data-Intensive Applications* chapters 5 and 9, Ongaro & Ousterhout's Raft paper ("In Search of an Understandable Consensus Algorithm"), and Lamport's "Paxos Made Simple." Each Part below matches one rung of the ladder, and each Part gives you the Handle (the core mental model in one sentence), the full mechanism in plain prose, one worked example, and a few self-quiz questions you can answer out loud.

---

## Part 1 — Why Copies

**The Handle:** *Copying data is easy; copying data that keeps changing is the entire field.*

### The mechanism

Replication means keeping the same data on multiple machines, called replicas. There are exactly three reasons anyone bothers, and every replication design decision traces back to which of the three you care about most.

First, **fault tolerance**. Machines die. Disks corrupt, power supplies fail, someone trips over a cable, a whole datacenter loses cooling. If your data lives on one machine, that machine's death is your outage and possibly your data loss. With copies on several machines, one death is an inconvenience instead of a catastrophe.

Second, **latency and geographic locality**. The speed of light is a real constraint. A user in Sydney talking to a database in Virginia pays roughly two hundred milliseconds of round trip before the database does any work at all. Put a replica in Sydney and reads become local and fast.

Third, **read scaling**. One machine can only serve so many queries per second. If your workload is read-heavy — and most web workloads are overwhelmingly read-heavy — you can spread reads across ten replicas and serve roughly ten times the read traffic. Note that this does nothing for write traffic: every replica still has to see every write.

Here is the pivot the whole ladder turns on. If data never changed, replication would be trivial — copy the files once, hand out the copies, done. Nobody would write books about it. The entire field exists because data keeps changing *while* you're copying it. Every write has to somehow reach every replica, and until it reaches all of them, the replicas disagree. That window of disagreement — how long it lasts, who can observe it, what promises you make about it — is what the next nine parts are about.

Two more distinctions you need immediately. A **node failure** is a machine that stopped — crashed, powered off, dead. A **network failure** is a machine that's fine but unreachable — and here's the cruel part: *from the outside, you cannot tell these apart.* A node that doesn't answer might be dead, or slow, or on the other side of a partition, happily serving other clients. Every hard problem in this ladder — split brain, failed failover, dueling leaders — grows from that ambiguity.

And the first look at the fundamental tension: when replicas disagree, you can either refuse to answer until they agree (choosing consistency, sacrificing availability) or answer from whatever copy you have (choosing availability, risking stale or conflicting answers). You will meet this tension in some costume in every single part below. There is no clever trick that dissolves it; there are only informed choices about where to stand.

### Worked example

Imagine a small e-commerce product catalog on a single Postgres box in Virginia. Three pains arrive with growth: European users complain the site feels slow (latency), a disk failure last month caused four hours of downtime and a nervous restore from backup (fault tolerance), and Black Friday read traffic pinned the CPU (read scaling). The team adds two replicas — one in Virginia, one in Frankfurt. Now: the Frankfurt replica serves European reads fast; if the primary dies, a replica can take over; and read queries spread across three machines. But the moment they do this, a new class of question appears that never existed before: a merchant updates a price in Virginia — for how long does Frankfurt still show the old price? Who sees which? That question — not the copying — is the field.

### Self-quiz

1. What are the three motivations for replication, and which one does adding replicas *not* help with?
2. Why is "the network is down" indistinguishable from "the node is dead," and why does that matter?
3. In one sentence: why is replication of changing data fundamentally harder than replication of static data?

---

## Part 2 — Follow the Leader

**The Handle:** *One node decides the order of writes; everyone else replays its diary.*

### The mechanism

The most common replication design, by an enormous margin, is **single-leader replication**, also called primary/replica or master/standby. One node is designated the leader. Every write in the entire system goes to the leader and only the leader. The leader applies the write locally, records it in a **replication log** — an ordered diary of every change — and streams that log to the followers. Each follower replays the diary in order and arrives at the same state.

Why this works so well: because a single node orders all writes, there is exactly one history. No two writes can conflict, because the leader serialized them — one came first, period. Followers never have to negotiate or merge anything; they just replay. Reads can go to any replica (with caveats that fill Part 3), writes go to one place.

What's actually in the diary? Two conceptual flavors. **Statement-based** replication ships the SQL statements themselves — fragile, because statements like `NOW()` or `RANDOM()` evaluate differently on each replica. Almost everything real ships the **write-ahead log or row-based changes**: the actual byte-level or row-level effects of the write. Deterministic by construction — the follower applies exactly what the leader applied.

The crucial dial is **synchronous versus asynchronous** followers. With a synchronous follower, the leader waits for that follower's acknowledgment before confirming the write to the client — you get a guaranteed up-to-date second copy, at the cost of every write paying the round trip, and stalling completely if that follower is down. With asynchronous followers, the leader confirms immediately and the log arrives when it arrives — fast and available, but if the leader dies right now, recently confirmed writes may exist nowhere else. They're gone. The practical middle ground is **semi-synchronous**: one follower is sync (so there's always a guaranteed second copy somewhere), the rest are async. All-sync is essentially never done — one slow node would stall every write in the system. This is the durability-versus-latency tradeoff, and it's per-system, sometimes per-transaction.

Adding a new follower is mechanically pleasant: take a consistent snapshot of the leader, copy it over, then have the follower request the log from the snapshot position forward and catch up. No downtime, no locks.

Then there's the part that ends careers: **failover**. The leader dies; a follower must be promoted. Three steps, each a trap. Step one, *detect* the death — but Part 1 told you that you can't distinguish dead from slow. Your only tool is a timeout, and tuning it is choosing between slow recovery (long timeout) and false alarms during load spikes (short timeout). Step two, *choose* the new leader — usually the most caught-up follower, because it has the most data. Step three, *reconfigure* — clients and followers must all start treating the new leader as leader. What goes wrong: if replication was async, the new leader is missing the old leader's final writes — writes clients were told succeeded — and they're typically just discarded. If the old leader wasn't actually dead and comes back believing it's still leader, you now have two nodes accepting writes: **split brain**, the nightmare scenario, which Part 9 treats properly. Failover is where single-leader replication quietly borrows every hard problem from consensus, which is why Parts 6 through 8 exist.

### Worked example

Walk one write through. A client executes `UPDATE accounts SET balance = 90 WHERE id = 7` against the leader. The leader applies it, appends the row change to its log at, say, position 4218, and — semi-sync config — waits for follower A to confirm receipt of 4218 before telling the client "committed." Followers B and C receive position 4218 milliseconds later, asynchronously. Now the leader's power supply dies. Detection: followers notice missing heartbeats, wait out a 15-second timeout. Promotion: follower A is chosen — and because it was the synchronous one, position 4218 is safely there; nothing acknowledged is lost. Had the config been fully async and B (behind at position 4210) been promoted, positions 4211–4218 — all acknowledged writes — would vanish. That's the whole sync/async bargain in one story.

### Self-quiz

1. Why does a single leader eliminate write conflicts entirely?
2. What exactly can you lose with asynchronous replication during failover, and why is semi-synchronous a popular compromise?
3. Name the three steps of failover and one way each can go wrong.

---

## Part 3 — Lag Pathologies

**The Handle:** *Async replicas are time travelers from the recent past — guarantees are the rules that keep users from noticing.*

### The mechanism

Since followers are async at any interesting scale, every follower serves the database *as it existed some moments ago*. Usually milliseconds; under load spikes or big migrations, seconds or minutes. That gap is **replication lag**, and because reads scale by going to followers, your users are constantly reading the recent past. The design question is never "how do we eliminate lag" — you can't — but "which specific weirdness will users see, and which promise hides each one?"

The weak default promise is **eventual consistency**: if writes stop, replicas eventually converge. Notice what it doesn't say: no bound on "eventually," and nothing about what you see while writes are happening — which is always. It's less a guarantee than a confession. The useful move, straight from DDIA chapter 5, is to name three specific anomalies and match each to the minimal guarantee that kills it.

**Anomaly one: your own write vanishes.** You post a comment; the write goes to the leader. You refresh; the read goes to a lagging follower that hasn't seen it. Your comment appears to be gone. Nothing is lost — but you can't know that, so you re-submit or file a bug. The fix is **read-your-writes** (read-after-write) consistency: a user always sees the effects of their *own* writes. Deliberately narrow — it promises nothing about seeing other people's fresh writes, and that narrowness makes it cheap. Implementations, in ascending sophistication: route reads of things the user can edit (their own profile) to the leader; route *all* of a user's reads to the leader for a time window after they write; or, the principled version, remember the log position of the user's last write and require any replica serving their reads to have applied at least that position — waiting or forwarding to a fresher node if not. Use logical log positions for that token, never wall-clock time. The cross-device wrinkle: write from phone, read from laptop. Now the "last write position" must live server-side keyed by user, not in a device cookie, and both devices may need routing to the leader's datacenter — consistency turns out to be a whole-system routing and metadata problem, not a database setting.

**Anomaly two: time runs backwards.** You refresh twice; the first refresh hits a nearly caught-up replica and shows a new comment, the second hits a more-lagged replica and the comment has *un-happened*. Worse than staleness, because a regression is visible where mere staleness isn't. The fix is **monotonic reads**: your personal view of the database only ever moves forward. Implement by pinning each user to one replica (hash the user ID — but note a replica failure causes one visible regression at switchover), or by carrying a high-water-mark token: "the furthest log position I have observed," advanced on every read, with every read requiring a replica at least that fresh. Same token machinery as read-your-writes with a different update rule; real systems that bother do both, tracking the max of last-write position and freshest-read position.

**Anomaly three: effects before causes.** Kleppmann's Mr. Poons asks Mrs. Cake a question; she answers. An observer reads a replica where the answer arrived but the question hasn't, and sees her answering before being asked. Crucially, this *cannot happen* in a plain single-leader system — one totally-ordered log means every replica's state is a prefix of history. It appears when the database is **sharded**: question on partition 1, answer on partition 2, separate logs, no global order between them. The fix is **consistent prefix reads**: readers see writes in an order consistent with how they happened. In practice: put causally related data on the same partition so one log orders it; explicit causal-dependency tracking exists but is heavy machinery few systems fully implement.

### Worked example

A social app on one leader plus five async replicas. Bug reports: "my comment disappears after posting" and "comments flicker in and out as I scroll." Diagnosis by anomaly: the first is read-your-writes, the second monotonic reads. Minimal prescription: on each write, stash the returned log sequence number in the user's session record (server-side, so it works across devices); on each read, pick any replica whose applied position ≥ the session token, and update the token to the position actually read. Both anomalies die, no reads move to the leader except during genuine lag spikes, and replicas keep doing their job.

### Self-quiz

1. Match the anomaly to the guarantee: "my write vanished on refresh," "a read went backwards," "I saw the effect before the cause."
2. Why is eventual consistency "more a confession than a guarantee"?
3. Why can the effects-before-causes anomaly not occur in an unsharded single-leader system, and what makes it possible?

---

## Part 4 — Many Writers

**The Handle:** *The moment two nodes can accept writes, "which write wins?" stops being a bug and becomes your data model.*

### The mechanism

Everything so far had one leader, one ordered history, zero write conflicts. **Multi-leader replication** breaks that on purpose: multiple nodes accept writes, each replicates its writes to the others. Why would anyone? Three situations earn the complexity. Multi-datacenter deployment: a leader per datacenter means local write latency everywhere and each DC keeps working through inter-DC partitions. Offline clients: your phone's calendar is effectively a leader that accepts writes while disconnected and syncs later. Collaborative editing: every user's cursor is a tiny leader.

The defining cost: two leaders can accept *conflicting* writes to the same data before either hears about the other. There is no longer one history; there are several, and something must reconcile them. Detection is usually asynchronous — you find out about the conflict after both writes committed, so you can't just reject one.

Resolution strategies, from crude to principled. **Last-write-wins (LWW)**: attach a timestamp, keep the highest, discard the rest. Simple, convergent, and it *silently throws away committed data* — plus the timestamps come from unsynchronized clocks, so "last" may not even be last. Fine for genuinely disposable data like caches; quietly dangerous everywhere else. **Merge the values**: keep both, like Git conflict markers or a shopping cart union — pushes the problem to the reader or the user. **Application-level resolution**: the database detects the conflict and hands both versions to your code, which knows the domain and decides. The principled far end is **CRDTs** — conflict-free replicated data types — data structures (counters, sets, sequences) whose merge operation is mathematically commutative and convergent, so any merge order yields the same result. Real but specialized; know they exist.

Then the stranger cousin: **leaderless replication**, Dynamo-style, used by Cassandra and Riak. No leader at all. The *client* (or a coordinator on its behalf) sends every write to all N replicas directly and reads from several replicas directly. No failover exists because there's nothing to fail over — a dead replica is just one fewer response. The immediate problem: with no leader ordering writes, how do you tell whether two versions of a key are *causally ordered* (one overwrote the other — safe to keep just the newer) or *concurrent* (neither knew about the other — a genuine conflict needing merge)? The answer is **version vectors**: each replica tracks a counter per writer; version A supersedes B if A's counters are all ≥ B's; if each exceeds the other somewhere, they're concurrent and both are kept as "siblings" for the application to merge. That causal-versus-concurrent distinction is the intellectual heart of leaderless systems.

### Worked example

A retailer runs leaders in Virginia and Frankfurt. A product's price is edited to $19 in Virginia and, three hundred milliseconds later and before replication catches up, to €18-equivalent-$21 in Frankfurt. Both commit locally; replication then delivers each write to the other side. With LWW, Frankfurt's later timestamp wins everywhere — the Virginia edit silently vanishes, and nobody is told. With application-level resolution, the system detects two versions with no causal order and invokes the pricing team's rule: "highest price wins pending review, and file a ticket." Same conflict, radically different business outcome. That's the sense in which conflict resolution is your data model: the database can only tell you a conflict happened; only the domain knows what "wins" should mean.

### Self-quiz

1. What are the three situations where multi-leader replication earns its complexity?
2. Why is last-write-wins dangerous, in two distinct ways?
3. In a leaderless system, what question do version vectors answer, and what are the two possible answers?

---

## Part 5 — Counting Votes

**The Handle:** *W + R > N means the read set and write set must share at least one node — an overlap argument, not a magic spell.*

### The mechanism

Leaderless systems need a rule for "how many replicas is enough." The rule is the **quorum condition**. With N replicas total, a write is deemed successful once W replicas confirm it, and a read queries R replicas and takes the newest version it sees. If **W + R > N**, then any read set and any write set must overlap in at least one node — pigeonhole principle, nothing deeper. That overlapping node holds the latest write, so the read sees it. Say the argument out loud: if W nodes have the write and R nodes are read, and W + R exceeds N, they can't be disjoint sets. That's the entire theorem.

Common config: N=3, W=2, R=2. Tuning is a workload decision: read-heavy systems might pick W=3, R=1 (expensive writes, cheap reads); write-heavy the reverse. W=1 is fast and dangerous — one node's death can lose the only copy. Note availability: writes tolerate N−W node failures, reads tolerate N−R.

Stale replicas catch up two ways. **Read repair**: when a read notices one replica returned an older version, it writes the newer version back to it — repair rides along on the read path, so hot data stays fresh. **Anti-entropy**: a background process continuously compares replicas and syncs differences — the safety net for cold data that reads never touch.

There's also a deliberate weakening: the **sloppy quorum**. During a partition, the "home" replicas for a key may be unreachable; a sloppy quorum accepts the write on *any* W reachable nodes — including nodes that don't normally own the key — with **hinted handoff** shipping the data to the proper owners when they return. Great availability; but note it breaks the overlap guarantee entirely while in effect, because the W nodes that took the write may not be nodes R will read.

Now the part people get wrong on whiteboards: **even strict quorums are not linearizable**. W + R > N does not give you the behavior of a single machine. Three failure modes. First, concurrent writes: two clients write simultaneously, replicas receive them in different orders, and if conflict resolution is LWW with skewed clocks, a write acknowledged as successful can be silently lost — the quorum overlapped fine, and the data still evaporated. Second, partial writes: a write reaches 1 of 3 replicas and then the client crashes; W was never met, no rollback occurs (there are no transactions here), so the write is neither committed nor absent — some reads will see it, others won't, indefinitely, until repair runs. Third, read-repair races: a read can observe a value mid-repair such that a later read sees an *older* value — even monotonicity breaks in corners. The honest summary: quorums give you "reads *usually* see recent writes." For guaranteed single-copy behavior, you need consensus, which is Parts 6 through 8. And because "eventual" is unbounded, mature leaderless shops *measure* staleness — distribution of replica lag — rather than trusting the word.

### Worked example

N=3, W=2, R=2, key `session:42`. A write of version 7 lands on replicas A and B; C is briefly partitioned and still holds version 6. Write acknowledged (W=2 met). A read queries B and C: it receives version 7 from B, version 6 from C, keeps 7 — the overlap node B saved it — and read-repairs C up to 7. Now the failure flavor: a different write reaches only A (client crashed; W never met, client got an error or nothing). No rollback removes it from A. A later R=2 read hitting A and C might surface that half-written value; one hitting B and C won't. The system isn't broken — this is simply what the quorum contract does and doesn't promise.

### Self-quiz

1. State the quorum condition and give the one-sentence overlap argument for why it works.
2. What do read repair and anti-entropy each cover, and why do you want both?
3. Give two concrete reasons a strict quorum still isn't linearizable.

---

## Part 6 — Raft: The Election

**The Handle:** *A term is a numbered reign; at most one king per term, and everyone ignores letters stamped with an old reign.*

### The mechanism

The **consensus problem**: multiple nodes must agree on one value — or in practice, one *sequence* of values — despite crashes and partitions, and once agreed, the decision must never change. Part 2's failover pain and Part 5's quorum limits both point here: you need a protocol where "who is the leader" and "what has been decided" are themselves agreed facts.

The single load-bearing mathematical idea: **any two majorities of the same cluster intersect**. In a five-node cluster, any two groups of three share at least one node. Decisions made by majority therefore can't contradict each other — some witness overlaps. Every safety property in Raft and Paxos reduces to this.

Raft's contribution is decomposition into understandable pieces: **leader election** (this part), **log replication** (Part 7), and safety rules binding them. Each server is in one of three states: **follower** (passive, responds to requests), **candidate** (asking for votes), **leader** (handles all client writes, replicates to everyone). Time is divided into **terms**, numbered consecutively — a logical clock, not wall time. Each term begins with an election and has *at most one* leader; a split vote means that term simply has no leader and a new term starts.

The flow. Followers expect regular **heartbeats** from the leader. A follower that hears nothing for its **election timeout** assumes the leader is dead, increments the term, becomes a candidate, votes for itself, and sends **RequestVote** RPCs to everyone. Each server grants *at most one vote per term*, first-come-first-served (persisted to disk, so a crash-restart can't double-vote). A candidate with a majority becomes leader and immediately heartbeats to assert the reign. Why at most one leader per term: a winner needed a majority of votes; one vote per term means two majorities in the same term would require overlapping voters to have voted twice. Impossible.

Split votes — two candidates splitting the votes so nobody wins — are broken by **randomized election timeouts**: each server picks a random timeout in a range (say 150–300ms), so usually one server times out first, wins before others even wake up. Elegant use of randomness for liveness, while safety never depends on timing.

Terms double as the protocol's immune system: **every RPC carries the sender's term**. Receive a message with a term newer than yours → update your term and become a follower immediately (yes, even a leader — this is how a deposed leader that was partitioned away steps down the moment it rejoins). Receive a message with an *older* term → reject it. That stale-term rejection is what makes old leaders harmless: a leader from term 3, back from a partition into a term-5 world, finds every request refused and the refusals themselves carry term 5, which demotes it. Letters stamped with an old reign go straight in the bin.

### Worked example

Five servers, S1–S5, term 3, S1 leading. S1 gets partitioned from the rest. S3's election timeout (217ms, randomly drawn) fires first; S3 increments to term 4, votes for itself, requests votes. S2, S4, S5 haven't voted in term 4, so they grant — four votes, majority, S3 is leader of term 4 and starts heartbeating. Meanwhile S1, isolated, still believes it leads term 3; any client writes it takes cannot commit (no majority reachable — this matters in Part 7). The partition heals. S1 heartbeats S2 with term 3; S2 rejects, replying with term 4; S1 sees the newer term and drops to follower. One king at a time, transition automatic, no human in the loop.

### Self-quiz

1. Why can there be at most one leader per term? Walk the two-majorities argument.
2. What problem do randomized election timeouts solve, and why doesn't safety depend on them?
3. A partitioned old leader rejoins the cluster. Step by step, what makes it harmless?

---

## Part 7 — Raft: The Log

**The Handle:** *The log is the truth and the leader is its only author; commit means "a majority has written this sentence down."*

### The mechanism

The cluster's purpose is agreeing on one **sequence of commands** — a log — that each server feeds, in order, into a deterministic **state machine**. Same commands, same order, same start state → same end state on every server. That's **state-machine replication**; consensus on the log *is* consensus on the state. Raft's simplification: the leader's log is the truth and the leader is its only author. Followers never contribute entries; they converge to match the leader, deleting conflicting entries of their own if needed.

Each entry holds a command, an **index** (position), and the **term** of the leader that created it. The (index, term) pair is the entry's identity.

Replication runs through one RPC, **AppendEntries** (an empty one is the heartbeat). Client sends a command → leader appends it locally (uncommitted) → sends AppendEntries to all followers in parallel → when a **majority** of servers store it, the leader marks it **committed**, applies it to its state machine, and answers the client. Followers learn the commit point lazily, via a `leaderCommit` field piggybacked on later messages.

How followers are forced to match: every AppendEntries carries **prevLogIndex** and **prevLogTerm** — the identity of the entry immediately before the new ones. The follower checks: do I have exactly that entry? Yes → append (deleting any conflicting tail) and succeed. No → refuse. On refusal, the leader walks its per-follower **nextIndex** pointer backward and retries until the logs agree, then ships everything after, overwriting the follower's divergent tail. This cheap check yields, by induction, the **Log Matching property**: if two logs share an entry with the same index and term, they are identical up through that index. One (index, term) pair fingerprints an entire prefix. Divergent tails exist because leaders crash mid-replication — those tails are uncommitted leftovers, and only uncommitted entries can ever be overwritten.

Why committed entries survive leader changes: the **election restriction**. A voter rejects any candidate whose log is less up-to-date than its own — compare last entries: higher last term wins; tie on term, longer log wins. A committed entry sits on a majority; a candidate needs a majority of votes; the two majorities intersect, so some voter holds the entry and won't vote for a candidate missing it. Hence **Leader Completeness**: every future leader already contains every committed entry, with no explicit state-transfer step. Note what Raft did *not* do: it doesn't elect the server with the *most* complete log, only one *sufficiently* complete, and data flows exclusively leader → follower.

The subtlest rule — the paper's Figure 8. You'd guess "on a majority = committed." Not for old-term entries. The scenario, five servers: term 2, leader S1 replicates an entry at index 2 to S2 only, crashes. Term 3, S5 (elected by S3, S4, S5, none of whom have that entry) writes its *own* index-2 entry locally, crashes. Term 4, S1 returns, wins election, resumes spreading its old term-2 entry — it reaches S3, so it's now on a majority (S1, S2, S3). If S1 declared it committed and then crashed, S5 could *still* win term 5 (its last term, 3, beats everyone's last term, 2) and overwrite that "committed" entry everywhere. Catastrophe: majority presence of an old-term entry doesn't block a newer-term rival from winning, because elections compare terms first. The fix: **a leader only counts replicas toward commitment for entries of its own current term.** Old inherited entries commit *indirectly* — the new leader appends a current-term entry, and when *that* reaches a majority, Log Matching commits the entire prefix, old entries included. Now safe: a majority carries a current-term tip, and no older-term candidate can outvote it. This is why real implementations have every fresh leader immediately append a no-op entry — the vehicle for promptly committing everything inherited. Memorize the distinction: *present on a majority* and *committed* are different predicates.

Two operational codas. **Log compaction**: logs grow forever, so each server snapshots its applied state at some index, records the last included index and term (keeping the consistency check working across the boundary), discards the log before it; a leader ships a full snapshot (InstallSnapshot) to any follower too far behind. **Membership changes**: switching from an old server set to a new one naively lets the two configurations form *disjoint* majorities during the transition — two leaders, split brain by configuration. Fixes: **joint consensus** (a transitional config where decisions require majorities of *both* old and new sets) or the simpler, now-standard **single-server changes** — add or remove one server at a time, because any old-config majority and new-config majority necessarily overlap when they differ by one member.

### Worked example

Three servers, leader L in term 5, log through index 9. Client sends `SET x=5`. L appends (index 10, term 5), sends AppendEntries with prevLogIndex 9, prevLogTerm 5 to F1 and F2. F1 matches and accepts — that's two of three, majority: L sets commitIndex to 10, applies `x=5`, answers the client. F2 was briefly down; when it returns, it rejects the next AppendEntries (its log ends at 7). L walks nextIndex back to 8, finds agreement, ships entries 8–10 plus leaderCommit=10; F2 appends and applies. If instead L had crashed right after only appending locally, index 10 was never committed, no client was answered, and the next leader — necessarily holding everything committed — may lawfully overwrite it. Both branches keep the promise: nothing acknowledged is ever lost.

### Self-quiz

1. State the Log Matching property and the cheap check that enforces it.
2. Why must a leader only count replicas for current-term entries when committing? Sketch the Figure-8 danger.
3. Why can changing cluster membership naively cause split brain, and what are the two fixes?

---

## Part 8 — Paxos, Qualitatively

**The Handle:** *Paxos in one line: before proposing your value, ask a majority what they've already promised — and if anyone accepted something, that becomes your value.*

### The mechanism

Paxos, from Lamport's "Paxos Made Simple," solves **single-decree** consensus: many nodes agree on *one* value, forever. Three roles (usually co-located on each server): **proposers** propose values, **acceptors** vote — they are the memory and the majority — and **learners** find out what was chosen.

Every proposal carries a globally unique, totally ordered **proposal number** (e.g., round counter plus server ID). Two phases.

**Phase 1 — prepare/promise.** A proposer picks a proposal number n and sends *prepare(n)* to a majority of acceptors. An acceptor receiving prepare(n), where n exceeds any proposal it has seen, responds with a **promise**: "I will never accept any proposal numbered below n" — and, critically, it reports the highest-numbered proposal it has *already accepted*, if any. Lower-numbered prepares get ignored.

**Phase 2 — accept.** With promises from a majority, the proposer sends *accept(n, v)*. And here is the rule the entire safety argument hangs on: **if any acceptor reported an already-accepted value, the proposer must abandon its own value and propose the highest-numbered one it heard.** Only if every promise came back empty may it use its own value. Acceptors accept unless they've promised a higher number in the meantime. A value accepted by a majority is **chosen** — decided, permanent.

Why chosen values stick: suppose value v was chosen — accepted by majority M. Any later proposer must first get promises from some majority M′. M and M′ intersect, so at least one acceptor in M′ has accepted v and reports it in phase 1. The later proposer is *forced* to adopt v. Every subsequent proposal, forever, carries v. The decision can be re-proposed under higher numbers but never changed. Same overlap theorem as Raft, wielded differently: Raft filters at *election* time (who may lead), Paxos filters at *proposal* time (what may be proposed).

The liveness gap: **dueling proposers**. Proposer A prepares with n=5; B prepares with n=6, invalidating A's promises; A's accept fails, so A prepares with n=7, invalidating B; forever. Safety holds throughout — nothing wrong is ever chosen — but nothing is chosen at all. The standard fix is electing a distinguished proposer, i.e., a leader, using timeouts and randomness — exactly Raft's opening move.

Single-decree agrees on one value; databases need a log. **Multi-Paxos**: run one Paxos instance per log slot, and let a stable leader amortize phase 1 across all future slots — one prepare, then just phase-2 accepts per entry, one round trip each. Squint and you see Raft: a leader appending entries, replicating to majorities. The honest comparison: identical safety core (majority overlap plus "never contradict what a majority may have decided"), different decomposition. Paxos gives you a minimal primitive and leaves leadership, log management, and reconfiguration as underspecified exercises — hence the folklore that every Paxos deployment is really an unspecified variant. Raft bakes the leader in from line one and specifies everything, trading a little generality for a spec you can implement from the paper. One structural difference worth citing: in some Multi-Paxos variants a new leader *pulls* missing state from acceptors during phase 1; in Raft data flows only leader → follower, and the election restriction ensures the leader never needs to pull.

Finally, the theory boundary: the **FLP impossibility result**, stated carefully. In a *fully asynchronous* system — no clocks, no timing bounds at all — with even one process that might crash, no deterministic consensus algorithm can *guarantee* termination. Not "consensus is impossible": safety is always achievable; it's guaranteed *liveness* that's off the table, and only under those strict assumptions. Real systems escape by being partially synchronous — timeouts and randomized retries deliver termination in practice with probability one. Every real protocol makes the same bargain: safety unconditionally, liveness whenever the network cooperates.

### Worked example

Five acceptors choosing a configuration value. Proposer P1 runs prepare(n=8) and gets five empty promises; it sends accept(8, "blue"); acceptors A1 and A2 accept — then P1 crashes. No majority accepted; "blue" is not chosen, but it's *live* in two acceptors' memories. Proposer P2 now runs prepare(n=9) reaching A2, A3, A4. A2 reports "I accepted (8, blue)." The rule bites: P2 must abandon its own preference ("green") and send accept(9, "blue"). A2, A3, A4 accept — majority — "blue" is chosen. Notice the asymmetry: had P2's prepare majority been A3, A4, A5 (all empty), it could legally have chosen "green," and that's fine, because "blue" had *not* been chosen — no majority ever held it. The rule is exquisitely calibrated: it preserves anything that *might* have been chosen and constrains nothing else.

### Self-quiz

1. Walk both phases of single-decree Paxos, and state the one rule about adopting reported values.
2. Give the overlap argument for why a chosen value can never be changed.
3. What exactly does FLP prove — and what does it *not* prove?

---

## Part 9 — Leases and Fences

**The Handle:** *Never trust a node that says "I'm still the leader" — trust the monotonic number stamped on its requests.*

### The mechanism

**Split brain**, precisely: two nodes simultaneously believe they hold an exclusive role — leader, lock holder — and act on it, producing divergent, often unmergeable state. Part 2's failed failovers and Part 7's naive membership changes were both roads here. This part is about the general defense, because the problem outlives consensus: even with a perfect consensus service issuing locks, the *clients* of that service can still stampede each other.

The standard tool is a **lease**: a lock with an expiry. A coordination service (etcd, ZooKeeper — themselves consensus-backed) grants "you are the leader / lock holder for the next 10 seconds," renewable by heartbeat. Expiry is the whole point — a holder that crashes silently releases the lock by simply failing to renew, no explicit release needed.

Now the trap that Kleppmann made famous. A lease-holding client checks "is my lease still valid?" — yes, three seconds left — and then experiences a **stop-the-world GC pause**. Or a VM migration stall, or swap thrashing, or a preempted container, or plain network delay on the write it sends next. The process freezes for fifteen seconds. Meanwhile the lease expires; the service, correctly, grants it to another client. The first client's world then resumes *exactly where it left off* — mid-instruction, inside the code path that already checked the lease — and fires its write. Two holders acting at once. The unfixable core: **a process cannot detect its own pause**, because detection code is paused too, and checking the clock *before* sending a request says nothing about when the request *arrives*. No amount of client-side clock discipline closes this hole. Wall clocks and timers lie; more precisely, they can't testify about the gap between check and effect.

The fix is to move the check to the only place with ground truth: the resource being written. **Fencing tokens.** Every lease grant comes with a **monotonically increasing number** — grant 33, then grant 34, never reused, never decreasing (a consensus-backed service produces this trivially; it's a counter in the replicated log). Every request the holder sends to the downstream resource — storage, database, whatever the lock protects — carries its token. The resource remembers the highest token it has seen and **rejects anything lower**. Replay the pause: client A holds token 33, pauses; B gets token 34 and writes (storage now remembers 34); A wakes and writes with 33 → rejected. Stale holders don't need to *know* they're stale — their writes just bounce. The check must live in the storage system, not the client, because the client is exactly the party that can't be trusted to know its own state; this does mean the resource must cooperate, which is the practical friction — a plain POSIX filesystem or a vanilla REST endpoint has no fencing check, and then the lock is advisory at best.

Recognize the same idea inside the protocols you've already learned: Raft's **terms** are fencing tokens for leadership (stale-term rejection *is* fencing), ZooKeeper's **epochs** and zxids likewise, Kafka's leader epochs, Postgres timeline IDs. The pattern is universal: a monotonic generation number, checked by the receiver, turning "I believe I'm in charge" into "prove your reign number is current." Cruder defenses exist for the cases fencing can't reach — **STONITH** ("shoot the other node in the head": forcibly power off the old leader before promoting a new one) — but power control has its own failure modes; fencing at the resource is the principled answer.

### Worked example

A job scheduler uses a distributed lock so exactly one worker processes a payment batch. Worker A acquires the lease, token 51, and begins writing results to the storage service, stamping every write with 51. A hits a nineteen-second GC pause. The lease expires; worker B acquires it with token 52 and starts writing; storage's high-water mark moves to 52. A's process thaws mid-loop and issues its next write, token 51 attached. Storage compares 51 < 52 and rejects with a permanent error; A's job harness aborts and re-checks the lock service, discovering the truth. Without the token, A's thawed writes would have interleaved with B's — a double-processed payment batch and a very bad week. Note where the intelligence lives: A never detected anything; *storage* did.

### Self-quiz

1. Why can't a lease holder reliably protect itself by checking its own lease expiry before each operation?
2. Describe the fencing token mechanism end to end — who issues, who carries, who checks, who rejects?
3. Name two places inside replication/consensus protocols where the fencing idea already appears under another name.

---

## Part 10 — Theory in Production

**The Handle:** *Every production system is one of these ladders wearing a costume — find the leader, the quorum, and the fence, and you've read its soul.*

### The mechanism

Four real systems, mapped rung by rung.

**etcd** is the ladder with the least costume: a key-value store that is literally a Raft implementation — Parts 6 and 7 running in production as the brain of every Kubernetes cluster. Writes go to the Raft leader, enter the replicated log, commit on majority; linearizable reads are served through the leader (or via a quorum ReadIndex check that confirms leadership before answering). Its lease API with monotonic revisions is Part 9 as a product. When etcd loses quorum, Kubernetes control-plane writes stop — an availability sacrifice made deliberately, because cluster metadata is exactly the data you never want split-brained.

**ZooKeeper** predates Raft and runs **ZAB** (ZooKeeper Atomic Broadcast) — a leader-based protocol that is, at the altitude of this course, a sibling of Raft: elected leader, **epoch numbers playing the role of terms**, all writes ordered through the leader, committed on majority acknowledgment. Every change gets a **zxid** — epoch in the high bits, counter in the low bits — a globally ordered stamp, which is Log Matching's (term, index) pair wearing a trench coat. ZooKeeper's signature primitives — **sessions** and **ephemeral nodes** (znodes that vanish when their creator's session dies) — power the classic recipes: leader election ("lowest sequential ephemeral node wins") and locks. The Part-9 punchline applies with full force: a ZooKeeper lock is a *lease*, session expiry is subject to exactly the GC-pause trap, and a ZK-held lock **still needs a fencing token** (use the znode's zxid or version as the monotonic number) checked at the resource. Holding the lock is not the same as being safe to act.

**Postgres streaming replication** is Part 2 verbatim: single leader (primary) ships its **WAL** — the write-ahead log is the replication log — to followers. The sync/async dial is `synchronous_commit`, and elegantly it's settable **per transaction**: `on` waits for the synchronous standby to confirm (semi-sync durability for the money tables), `local` returns after the local WAL flush only (fast, lossy-on-failover — fine for analytics writes). **Replication slots** make the primary retain WAL until each follower has consumed it, so a slow follower never falls permanently off the log (the cost: a dead follower with a forgotten slot fills the primary's disk). Reads on async replicas hit every Part-3 anomaly, and Postgres itself won't fix them — read-your-writes is your application's job, via the token techniques from Part 3. Failover is *not* built-in consensus: external tooling (Patroni, notably, using etcd or ZooKeeper as the consensus substrate — the ladder eating its own tail) manages promotion, and **timeline IDs** increment on every promotion as the fencing epoch that stops a resurrected old primary's WAL from being replayed.

**Kafka** looks exotic and maps cleanly. Each partition has a **leader** broker; producers write only to the leader; **followers** replicate the log — single-leader replication per partition. The twist is the **ISR** — the in-sync replica set, the leader's dynamically maintained list of followers currently caught up. `acks=all` means the leader waits for every ISR member before acknowledging; pair it with `min.insync.replicas=2` and you have a write quorum: "at least two replicas hold this or the produce fails." The **high-water mark** — the offset up to which all ISR members are replicated, the only region consumers may read — is Raft's commit index in Kafka clothing. Leader changes carry **leader epochs** (fencing again). And Kafka exposes the CAP dial as one terrifying boolean: **unclean leader election**. When every ISR member is dead, do you elect a stale out-of-sync replica as leader — restoring availability but *discarding acknowledged writes* — or stay down until an ISR member returns? Default is safe (off); some ops teams flip it under pressure and rediscover Part 2's async-failover data loss at scale.

Now the architect's decision frame, which is the real graduation. **When do you need what?** A single-leader database with solid failover tooling covers most applications — you accept seconds of write unavailability during failover and manage lag anomalies in the app. A leaderless quorum store buys always-available writes and tunable consistency, paid for in conflict handling and staleness monitoring — right for high-volume data where LWW or merging is genuinely acceptable. Full consensus — etcd, ZooKeeper — is for **small, critical, coordination-shaped data**: cluster membership, leader election, configuration, locks. The cardinal design rule: **keep consensus out of the hot path.** Consensus pays a majority round trip per write and degrades under partition by design; so use it to elect a leader or hold a lease *once*, then let the elected system serve traffic at full speed — which is exactly the Kubernetes architecture (etcd holds truth; everything else caches and watches) and the Patroni architecture (consensus for promotion decisions, plain streaming replication for data).

And the portable reading skill, for every new system whose docs you'll ever skim: ask three questions. **Where's the leader?** (Who orders writes — one node, one per partition, per datacenter, nobody?) **What's the quorum?** (What must acknowledge before "committed" — a majority, W of N, the ISR, one sync standby?) **What's the fence?** (Which monotonic number — term, epoch, zxid, timeline, token — stops the old regime's writes?) Answer those and you've read the system's soul; the rest is configuration.

### Worked example

Design review: a payments platform. Ledger entries → single-leader Postgres, `synchronous_commit=on` for ledger transactions (acknowledged means on two nodes — Part 2's semi-sync), Patroni over etcd for failover (consensus off the hot path, timeline IDs as the fence). Session/cart data → a leaderless store, N=3, W=2, R=2, merge-on-read for carts (Parts 4–5; LWW would eat items). Exactly-one batch-settlement worker → an etcd lease *plus* a fencing token checked by the settlement service's storage layer (Part 9, because the lock alone is not enough). Event backbone → Kafka with `acks=all`, `min.insync.replicas=2`, unclean election off (an acknowledged payment event must never vanish). Every choice is a rung; nothing here required an idea outside this file.

### Self-quiz

1. For each of etcd, ZooKeeper, Postgres streaming, and Kafka ISR: name its leader, its quorum, and its fence.
2. Why does a lock held via ZooKeeper still need a fencing token at the resource?
3. What does enabling unclean leader election in Kafka trade for what — and which earlier Part is that exact bargain from?
4. State the three questions you ask of any new distributed system's documentation.

---

## The whole ladder in one breath

Copying changing data is the field (1). One leader ordering writes into a replayed log is the workhorse, and failover is its weak joint (2). Async followers serve the recent past, so name the anomaly and buy the minimal guarantee — read-your-writes, monotonic reads, consistent prefix (3). Let multiple nodes write and "who wins" becomes your data model — LWW discards, merges push work to readers, version vectors tell concurrent from causal (4). Quorums work by overlap — W + R > N — and still aren't linearizable (5). Real agreement needs consensus: Raft elects one king per numbered term, majorities intersect, old reigns get ignored (6); the leader's log is the truth, commit means a majority wrote it down, and only current-term counting makes that safe (7). Paxos is the same overlap theorem at proposal time: ask a majority first, adopt whatever they've accepted (8). Never trust a node's belief about itself — trust the monotonic fencing token checked at the resource (9). And every production system — etcd, ZooKeeper, Postgres, Kafka — is these rungs in costume: find the leader, the quorum, and the fence (10).
