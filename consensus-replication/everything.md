Consensus Replication. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/high-level-lesson.md)
5. [Why Replicate](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/lessons/L01-why-replicate.md)
6. [Single Leader Replication](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/lessons/L02-single-leader-replication.md)
7. [Replication Lag](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/lessons/L03-replication-lag.md)
8. [Multi Leader And Leaderless](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/lessons/L04-multi-leader-and-leaderless.md)
9. [Quorums](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/lessons/L05-quorums.md)
10. [Raft Elections](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/lessons/L06-raft-elections.md)
11. [Raft Log Replication](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/lessons/L07-raft-log-replication.md)
12. [Paxos Made Simple](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/lessons/L08-paxos-made-simple.md)
13. [Leases Fencing Split Brain](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/lessons/L09-leases-fencing-split-brain.md)
14. [Real Systems Mapping](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/lessons/L10-real-systems-mapping.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/consensus-replication/dictionary.md)


Part 1. Index.

Consensus & Replication.
From "copy the data twice" to Raft, Paxos, and fencing tokens, a 10 rung ladder through how distributed systems agree on anything.
Rubric
Concepts
Dictionary
High Level Lesson

Lessons.


Part 2. Rubric.

Consensus & Replication, Rate Yourself 1 10.
Read each level top to bottom. Your level is the highest one where every descriptor is true of you. Be honest, the ladder only works if you start on the right rung.

Level 1, Why Copies.
You can explain, without looking it up, the three reasons to replicate data: surviving machine failure, putting data close to users, and scaling reads.
You know a "replica" is a full copy of the data and can say why keeping copies identical is the hard part.
You could not yet describe how any real database actually keeps replicas in sync.

Level 2, Follow the Leader.
You can draw single leader (primary/replica) replication from memory: writes go to one node, followers apply the change stream.
You can explain the difference between synchronous and asynchronous replication and the durability vs latency tradeoff each makes.
You can describe what a failover is and name at least one thing that can go wrong during one (e.g. lost writes from an async follower).

Level 3, Lag Pathologies.
You can explain replication lag and why "eventual consistency" is a deliberately vague promise.
You can describe read your writes and monotonic reads from memory, including a concrete user visible symptom of each being violated (e.g. your own comment vanishing, or time appearing to move backwards on refresh).
You can name at least one implementation technique for each guarantee (e.g. read your own writes from the leader; pin a user's reads to one replica).

Level 4, Many Writers.
You can explain when multi leader replication is worth its complexity (multi datacenter, offline clients) and why write conflicts are its defining problem.
You can describe last write wins conflict resolution and explain why it silently drops data.
You can sketch leaderless (Dynamo style) replication: clients write to several replicas directly, and reads reconcile stale copies.

Level 5, Counting Votes.
You can state the quorum condition W + R N and explain why overlapping read and write sets usually let a read see the latest write.
You can explain read repair and anti entropy as the two ways stale replicas catch up in leaderless systems.
You can name at least three ways strict quorums still fail to guarantee linearizability (e.g. sloppy quorums, concurrent writes with LWW, a write that partially succeeded).
You know a sloppy quorum plus hinted handoff trades consistency for write availability, and can say when that trade is acceptable.

Level 6, Raft: The Election.
You can explain what problem consensus solves and why a majority (not "all nodes") is the right vote threshold.
You can walk through a Raft leader election from memory: terms, the follower/candidate/leader states, RequestVote, and why randomized election timeouts break split votes.
You can explain why a node rejects any message from an older term, and what happens when a deposed leader comes back.

Level 7, Raft: The Log.
You can trace a write through Raft end to end: leader appends, AppendEntries fans out, entry commits once replicated on a majority, commit index advances, state machines apply.
You can state the Log Matching and Leader Completeness properties in your own words and explain the election restriction (voters refuse candidates with less up to date logs).
You can explain why a new leader never commits entries from previous terms by counting replicas alone (the figure 8 scenario), and how committing a current term entry fixes it.
You can describe why one at a time membership changes (or joint consensus) are needed to avoid two disjoint majorities.

Level 8, Paxos, Qualitatively.
You can describe single decree Paxos qualitatively: proposers, acceptors, the prepare/promise and accept phases, and why a proposer must adopt the highest numbered value already accepted.
You can explain how Multi Paxos amortizes phase 1 into something that looks a lot like a stable leader.
You can compare Raft and Paxos honestly: same safety core (two majority quorum rounds, proposal ordering), different decomposition and understandability goals.
You can state what the FLP result does and doesn't say (no guaranteed termination with async networks and one faulty process, safety is still achievable, liveness needs timing assumptions).

Level 9, Leases and Fences.
You can explain split brain precisely, two nodes both believing they hold a role, and name the mechanisms that prevent or defang it.
You can explain why a lease is a lock with a timer, why process pauses (GC, VM stalls) make lease holders dangerous, and reproduce Kleppmann's stale lease holder scenario from memory.
You can explain fencing tokens: a monotonically increasing number issued with each lease, checked by the storage/downstream system, so a stale holder's writes are rejected.
You know why "the node checks its own clock" is never sufficient protection, and where the fencing check must live (the resource, not the client).

Level 10, Theory in Production.
You can map real systems onto the theory without notes: etcd as a Raft replicated KV store, ZooKeeper's ZAB as a leader based atomic broadcast, Postgres streaming replication as single leader WAL shipping (with synchronous commit picking the sync/async point), Kafka ISR as a leader follower quorum with the high water mark as its commit index.
You can say what each of those systems does not give you (e.g. Postgres async replicas can serve stale reads; Kafka with unclean.leader.election can lose acknowledged writes; a ZooKeeper lock without fencing is unsafe).
Given a design problem, leader election for a job scheduler, cross region writes, a distributed lock, you choose between consensus service, single leader DB, and quorum store, and can defend the choice in terms of failure modes, not vibes.
You can spot consensus misuse: putting Raft in the hot path where a single leader design suffices, or trusting a quorum read to be linearizable when it is not.


Part 3. Concepts.

Consensus & Replication, The Route Up.
Ten rungs from "why do we copy data at all" to architect level judgment about consensus in production systems. Each rung assumes only the rungs below it. Canon for the whole ladder: Kleppmann's Designing Data Intensive Applications ch. 5 and 9, Ongaro & Ousterhout's Raft paper ("In Search of an Understandable Consensus Algorithm"), and Lamport's "Paxos Made Simple."

Rung 1, Why Copies.

Concepts: what replication is; the three motivations (fault tolerance, latency/geo locality, read scaling); replica; node failure vs network failure; why the hard part is change, not copying, keeping N copies identical while writes keep arriving; a first look at the consistency vs availability tension.

Handle: Copying data is easy; copying data that keeps changing is the entire field.

Lesson: L01, Why Replicate At All

Rung 2, Follow the Leader.

Concepts: single leader (primary/replica) replication; the replication log / change stream (statement based vs WAL/row based, conceptually); synchronous vs asynchronous vs semi synchronous followers; durability vs latency tradeoff; setting up new followers from a snapshot; failover: detecting a dead leader, promoting a follower, and the ways failover goes wrong (lost async writes, accidental split brain, timeout tuning).

Handle: One node decides the order of writes; everyone else replays its diary.

Lesson: L02, Single Leader Replication and Failover

Rung 3, Lag Pathologies.

Concepts: replication lag; eventual consistency as a weak, unbounded promise; the three classic lag anomalies and the guarantee that fixes each, read your writes (read what you just wrote), monotonic reads (time never runs backwards across refreshes), consistent prefix reads (causes before effects); implementation techniques: read from leader for recent writers, session/replica pinning, timestamp gated reads; why cross device read your writes is harder.

Handle: Async replicas are time travelers from the recent past, guarantees are the rules that keep users from noticing.

Lesson: L03, Replication Lag and Read Guarantees

Rung 4, Many Writers.

Concepts: multi leader replication and when it earns its complexity (multi datacenter, clients with offline writes, collaborative editing); replication topologies; write conflicts as the defining cost; conflict detection and resolution: last write wins and why it silently discards data, merge values, application level resolution, a nod to CRDTs; leaderless replication (Dynamo style): clients write to N replicas directly, versioning with version vectors to tell concurrent from causal.

Handle: The moment two nodes can accept writes, "which write wins?" stops being a bug and becomes your data model.

Lesson: L04, Multi Leader and Leaderless Replication

Rung 5, Counting Votes.

Concepts: quorum reads and writes; the N/W/R condition W + R N and why overlap usually yields the latest value; tuning W and R for workload; read repair and anti entropy as the two catch up paths; sloppy quorums and hinted handoff (availability over overlap); the limits, why even strict quorums are not linearizable: concurrent writes with LWW, partial write success without rollback, read repair races; monitoring staleness in leaderless systems.

Handle: W + R N means the read set and write set must share at least one node, an overlap argument, not a magic spell.

Lesson: L05, Quorums and Their Limits

Rung 6, Raft: The Election.

Concepts: the consensus problem (many nodes, one agreed value/sequence, despite crashes); why majorities: any two majorities intersect; Raft's decomposition, leader election, log replication, safety; server states (follower, candidate, leader); terms as a logical clock; RequestVote RPC; election timeout, randomized timeouts to break split votes; one vote per term; stale term rejection, any message from an older term is refused, and a deposed leader steps down on seeing a newer term; heartbeats.

Handle: A term is a numbered reign; at most one king per term, and everyone ignores letters stamped with an old reign.

Lesson: L06, Raft Leader Election

Rung 7, Raft: The Log.

Concepts: the replicated log and state machine replication; AppendEntries RPC (also the heartbeat); the consistency check (prevLogIndex/prevLogTerm) and forcing followers to match the leader; commit index and applying to the state machine; Log Matching property; election restriction, voters reject candidates with less up to date logs; Leader Completeness; why a leader only commits by counting replicas for current term entries (the figure 8 scenario from the paper); log compaction/snapshots in brief; membership changes, why switching configs naively can create two disjoint majorities, and joint consensus / single server changes as the fix.

Handle: The log is the truth and the leader is its only author; commit means "a majority has written this sentence down."

Lesson: L07, Raft Log Replication, Commitment, and Membership

Rung 8, Paxos, Qualitatively.

Concepts: single decree Paxos from Paxos Made Simple: proposers, acceptors, learners; proposal numbers; phase 1 (prepare/promise, an acceptor promises to ignore lower numbered proposals and reports any value it already accepted) and phase 2 (accept); the key rule, a proposer must adopt the highest numbered accepted value it hears about; why chosen values stick; dueling proposers and the liveness gap; Multi Paxos: a stable leader amortizes phase 1 and starts to look like Raft; Raft vs Paxos compared honestly (same majority overlap safety core, different decomposition); FLP result stated carefully, no deterministic guaranteed termination in a fully async system with one possible crash; safety yes, liveness needs timeouts/randomness.

Handle: Paxos in one line: before proposing your value, ask a majority what they've already promised, and if anyone accepted something, that becomes your value.

Lesson: L08, Paxos Made Simple, Qualitatively

Rung 9, Leases and Fences.

Concepts: split brain defined precisely; leases as locks with expiry, granted by a consensus service; why wall clocks and timers lie, GC pauses, VM stalls, network delay mean a node can believe it holds a lease it has lost (Kleppmann's stale lease holder scenario); why the client checking its own clock can never be sufficient; fencing tokens, a monotonically increasing number issued with each lease grant, validated by the downstream resource, so stale holders' writes are rejected; where the check must live (the storage system, not the client); epoch/generation numbers as the same idea inside replication protocols; STONITH and other split brain defenses in brief.

Handle: Never trust a node that says "I'm still the leader", trust the monotonic number stamped on its requests.

Lesson: L09, Leases, Fencing Tokens, and Split Brain

Rung 10, Theory in Production.

Concepts: mapping four real systems onto the ladder, etcd: Raft replicated KV store, linearizable writes through the leader, the machinery under Kubernetes; ZooKeeper: ZAB atomic broadcast (leader based, epoch numbers ≈ terms), zxid ordering, sessions and ephemeral nodes for locks/election, and why a ZK lock still needs fencing; Postgres streaming replication: single leader WAL shipping, synchronous commit choosing the sync/async point per transaction, replication slots, stale reads on async replicas; Kafka ISR: partition leader + in sync replicas, + min.insync.replicas as a write quorum, high water mark as commit index, unclean leader election trading acknowledged writes for availability; the architect's decision frame, when you need consensus vs a single leader DB vs a quorum store, keeping Raft out of the hot path, and reading any new system's docs by asking "where's the leader, what's the quorum, what's the fencing?"

Handle: Every production system is one of these ladders wearing a costume, find the leader, the quorum, and the fence, and you've read its soul.

Lesson: L10, How etcd, ZooKeeper, Postgres, and Kafka Map to the Theory


Part 4. High Level Lesson.

Consensus & Replication, The High Level Lesson.
One self contained mini course over the whole ladder: why we copy data, how leaders and quorums keep copies honest, Raft and Paxos step by step, leases and fencing tokens, and how etcd, ZooKeeper, Postgres, and Kafka wear the theory in production. Built for voice Q&A, everything you need is in this one file.

Canon behind everything here: Kleppmann's Designing Data Intensive Applications chapters 5 and 9, Ongaro & Ousterhout's Raft paper ("In Search of an Understandable Consensus Algorithm"), and Lamport's "Paxos Made Simple." Each Part below matches one rung of the ladder, and each Part gives you the Handle (the core mental model in one sentence), the full mechanism in plain prose, one worked example, and a few self quiz questions you can answer out loud.

Part 1, Why Copies.

The Handle: Copying data is easy; copying data that keeps changing is the entire field.

The mechanism.

Replication means keeping the same data on multiple machines, called replicas. There are exactly three reasons anyone bothers, and every replication design decision traces back to which of the three you care about most.

First, fault tolerance. Machines die. Disks corrupt, power supplies fail, someone trips over a cable, a whole datacenter loses cooling. If your data lives on one machine, that machine's death is your outage and possibly your data loss. With copies on several machines, one death is an inconvenience instead of a catastrophe.

Second, latency and geographic locality. The speed of light is a real constraint. A user in Sydney talking to a database in Virginia pays roughly two hundred milliseconds of round trip before the database does any work at all. Put a replica in Sydney and reads become local and fast.

Third, read scaling. One machine can only serve so many queries per second. If your workload is read heavy, and most web workloads are overwhelmingly read heavy, you can spread reads across ten replicas and serve roughly ten times the read traffic. Note that this does nothing for write traffic: every replica still has to see every write.

Here is the pivot the whole ladder turns on. If data never changed, replication would be trivial, copy the files once, hand out the copies, done. Nobody would write books about it. The entire field exists because data keeps changing while you're copying it. Every write has to somehow reach every replica, and until it reaches all of them, the replicas disagree. That window of disagreement, how long it lasts, who can observe it, what promises you make about it, is what the next nine parts are about.

Two more distinctions you need immediately. A node failure is a machine that stopped, crashed, powered off, dead. A network failure is a machine that's fine but unreachable, and here's the cruel part: from the outside, you cannot tell these apart. A node that doesn't answer might be dead, or slow, or on the other side of a partition, happily serving other clients. Every hard problem in this ladder, split brain, failed failover, dueling leaders, grows from that ambiguity.

And the first look at the fundamental tension: when replicas disagree, you can either refuse to answer until they agree (choosing consistency, sacrificing availability) or answer from whatever copy you have (choosing availability, risking stale or conflicting answers). You will meet this tension in some costume in every single part below. There is no clever trick that dissolves it; there are only informed choices about where to stand.

Worked example.

Imagine a small e commerce product catalog on a single Postgres box in Virginia. Three pains arrive with growth: European users complain the site feels slow (latency), a disk failure last month caused four hours of downtime and a nervous restore from backup (fault tolerance), and Black Friday read traffic pinned the CPU (read scaling). The team adds two replicas, one in Virginia, one in Frankfurt. Now: the Frankfurt replica serves European reads fast; if the primary dies, a replica can take over; and read queries spread across three machines. But the moment they do this, a new class of question appears that never existed before: a merchant updates a price in Virginia, for how long does Frankfurt still show the old price? Who sees which? That question, not the copying, is the field.

Self quiz.
What are the three motivations for replication, and which one does adding replicas not help with?
Why is "the network is down" indistinguishable from "the node is dead," and why does that matter?
In one sentence: why is replication of changing data fundamentally harder than replication of static data?

Part 2, Follow the Leader.

The Handle: One node decides the order of writes; everyone else replays its diary.

The mechanism.

The most common replication design, by an enormous margin, is single leader replication, also called primary/replica or master/standby. One node is designated the leader. Every write in the entire system goes to the leader and only the leader. The leader applies the write locally, records it in a replication log, an ordered diary of every change, and streams that log to the followers. Each follower replays the diary in order and arrives at the same state.

Why this works so well: because a single node orders all writes, there is exactly one history. No two writes can conflict, because the leader serialized them, one came first, period. Followers never have to negotiate or merge anything; they just replay. Reads can go to any replica (with caveats that fill Part 3), writes go to one place.

What's actually in the diary? Two conceptual flavors. Statement based replication ships the SQL statements themselves, fragile, because statements like NOW or RANDOM evaluate differently on each replica. Almost everything real ships the write ahead log or row based changes: the actual byte level or row level effects of the write. Deterministic by construction, the follower applies exactly what the leader applied.

The crucial dial is synchronous versus asynchronous followers. With a synchronous follower, the leader waits for that follower's acknowledgment before confirming the write to the client, you get a guaranteed up to date second copy, at the cost of every write paying the round trip, and stalling completely if that follower is down. With asynchronous followers, the leader confirms immediately and the log arrives when it arrives, fast and available, but if the leader dies right now, recently confirmed writes may exist nowhere else. They're gone. The practical middle ground is semi synchronous: one follower is sync (so there's always a guaranteed second copy somewhere), the rest are async. All sync is essentially never done, one slow node would stall every write in the system. This is the durability versus latency tradeoff, and it's per system, sometimes per transaction.

Adding a new follower is mechanically pleasant: take a consistent snapshot of the leader, copy it over, then have the follower request the log from the snapshot position forward and catch up. No downtime, no locks.

Then there's the part that ends careers: failover. The leader dies; a follower must be promoted. Three steps, each a trap. Step one, detect the death, but Part 1 told you that you can't distinguish dead from slow. Your only tool is a timeout, and tuning it is choosing between slow recovery (long timeout) and false alarms during load spikes (short timeout). Step two, choose the new leader, usually the most caught up follower, because it has the most data. Step three, reconfigure, clients and followers must all start treating the new leader as leader. What goes wrong: if replication was async, the new leader is missing the old leader's final writes, writes clients were told succeeded, and they're typically just discarded. If the old leader wasn't actually dead and comes back believing it's still leader, you now have two nodes accepting writes: split brain, the nightmare scenario, which Part 9 treats properly. Failover is where single leader replication quietly borrows every hard problem from consensus, which is why Parts 6 through 8 exist.

Worked example.

Walk one write through. A client executes against the leader. The leader applies it, appends the row change to its log at, say, position 4218, and, semi sync config, waits for follower A to confirm receipt of 4218 before telling the client "committed." Followers B and C receive position 4218 milliseconds later, asynchronously. Now the leader's power supply dies. Detection: followers notice missing heartbeats, wait out a 15 second timeout. Promotion: follower A is chosen, and because it was the synchronous one, position 4218 is safely there; nothing acknowledged is lost. Had the config been fully async and B (behind at position 4210) been promoted, positions 4211, 4218, all acknowledged writes, would vanish. That's the whole sync/async bargain in one story.

Self quiz.
Why does a single leader eliminate write conflicts entirely?
What exactly can you lose with asynchronous replication during failover, and why is semi synchronous a popular compromise?
Name the three steps of failover and one way each can go wrong.

Part 3, Lag Pathologies.

The Handle: Async replicas are time travelers from the recent past, guarantees are the rules that keep users from noticing.

The mechanism.

Since followers are async at any interesting scale, every follower serves the database as it existed some moments ago. Usually milliseconds; under load spikes or big migrations, seconds or minutes. That gap is replication lag, and because reads scale by going to followers, your users are constantly reading the recent past. The design question is never "how do we eliminate lag", you can't, but "which specific weirdness will users see, and which promise hides each one?"

The weak default promise is eventual consistency: if writes stop, replicas eventually converge. Notice what it doesn't say: no bound on "eventually," and nothing about what you see while writes are happening, which is always. It's less a guarantee than a confession. The useful move, straight from DDIA chapter 5, is to name three specific anomalies and match each to the minimal guarantee that kills it.

Anomaly one: your own write vanishes. You post a comment; the write goes to the leader. You refresh; the read goes to a lagging follower that hasn't seen it. Your comment appears to be gone. Nothing is lost, but you can't know that, so you re submit or file a bug. The fix is read your writes (read after write) consistency: a user always sees the effects of their own writes. Deliberately narrow, it promises nothing about seeing other people's fresh writes, and that narrowness makes it cheap. Implementations, in ascending sophistication: route reads of things the user can edit (their own profile) to the leader; route all of a user's reads to the leader for a time window after they write; or, the principled version, remember the log position of the user's last write and require any replica serving their reads to have applied at least that position, waiting or forwarding to a fresher node if not. Use logical log positions for that token, never wall clock time. The cross device wrinkle: write from phone, read from laptop. Now the "last write position" must live server side keyed by user, not in a device cookie, and both devices may need routing to the leader's datacenter, consistency turns out to be a whole system routing and metadata problem, not a database setting.

Anomaly two: time runs backwards. You refresh twice; the first refresh hits a nearly caught up replica and shows a new comment, the second hits a more lagged replica and the comment has un happened. Worse than staleness, because a regression is visible where mere staleness isn't. The fix is monotonic reads: your personal view of the database only ever moves forward. Implement by pinning each user to one replica (hash the user ID, but note a replica failure causes one visible regression at switchover), or by carrying a high water mark token: "the furthest log position I have observed," advanced on every read, with every read requiring a replica at least that fresh. Same token machinery as read your writes with a different update rule; real systems that bother do both, tracking the max of last write position and freshest read position.

Anomaly three: effects before causes. Kleppmann's Mr. Poons asks Mrs. Cake a question; she answers. An observer reads a replica where the answer arrived but the question hasn't, and sees her answering before being asked. Crucially, this cannot happen in a plain single leader system, one totally ordered log means every replica's state is a prefix of history. It appears when the database is sharded: question on partition 1, answer on partition 2, separate logs, no global order between them. The fix is consistent prefix reads: readers see writes in an order consistent with how they happened. In practice: put causally related data on the same partition so one log orders it; explicit causal dependency tracking exists but is heavy machinery few systems fully implement.

Worked example.

A social app on one leader plus five async replicas. Bug reports: "my comment disappears after posting" and "comments flicker in and out as I scroll." Diagnosis by anomaly: the first is read your writes, the second monotonic reads. Minimal prescription: on each write, stash the returned log sequence number in the user's session record (server side, so it works across devices); on each read, pick any replica whose applied position ≥ the session token, and update the token to the position actually read. Both anomalies die, no reads move to the leader except during genuine lag spikes, and replicas keep doing their job.

Self quiz.
Match the anomaly to the guarantee: "my write vanished on refresh," "a read went backwards," "I saw the effect before the cause."
Why is eventual consistency "more a confession than a guarantee"?
Why can the effects before causes anomaly not occur in an unsharded single leader system, and what makes it possible?

Part 4, Many Writers.

The Handle: The moment two nodes can accept writes, "which write wins?" stops being a bug and becomes your data model.

The mechanism.

Everything so far had one leader, one ordered history, zero write conflicts. Multi leader replication breaks that on purpose: multiple nodes accept writes, each replicates its writes to the others. Why would anyone? Three situations earn the complexity. Multi datacenter deployment: a leader per datacenter means local write latency everywhere and each DC keeps working through inter DC partitions. Offline clients: your phone's calendar is effectively a leader that accepts writes while disconnected and syncs later. Collaborative editing: every user's cursor is a tiny leader.

The defining cost: two leaders can accept conflicting writes to the same data before either hears about the other. There is no longer one history; there are several, and something must reconcile them. Detection is usually asynchronous, you find out about the conflict after both writes committed, so you can't just reject one.

Resolution strategies, from crude to principled. Last write wins (LWW): attach a timestamp, keep the highest, discard the rest. Simple, convergent, and it silently throws away committed data, plus the timestamps come from unsynchronized clocks, so "last" may not even be last. Fine for genuinely disposable data like caches; quietly dangerous everywhere else. Merge the values: keep both, like Git conflict markers or a shopping cart union, pushes the problem to the reader or the user. Application level resolution: the database detects the conflict and hands both versions to your code, which knows the domain and decides. The principled far end is CRDTs, conflict free replicated data types, data structures (counters, sets, sequences) whose merge operation is mathematically commutative and convergent, so any merge order yields the same result. Real but specialized; know they exist.

Then the stranger cousin: leaderless replication, Dynamo style, used by Cassandra and Riak. No leader at all. The client (or a coordinator on its behalf) sends every write to all N replicas directly and reads from several replicas directly. No failover exists because there's nothing to fail over, a dead replica is just one fewer response. The immediate problem: with no leader ordering writes, how do you tell whether two versions of a key are causally ordered (one overwrote the other, safe to keep just the newer) or concurrent (neither knew about the other, a genuine conflict needing merge)? The answer is version vectors: each replica tracks a counter per writer; version A supersedes B if A's counters are all ≥ B's; if each exceeds the other somewhere, they're concurrent and both are kept as "siblings" for the application to merge. That causal versus concurrent distinction is the intellectual heart of leaderless systems.

Worked example.

A retailer runs leaders in Virginia and Frankfurt. A product's price is edited to $19 in Virginia and, three hundred milliseconds later and before replication catches up, to €18 equivalent $21 in Frankfurt. Both commit locally; replication then delivers each write to the other side. With LWW, Frankfurt's later timestamp wins everywhere, the Virginia edit silently vanishes, and nobody is told. With application level resolution, the system detects two versions with no causal order and invokes the pricing team's rule: "highest price wins pending review, and file a ticket." Same conflict, radically different business outcome. That's the sense in which conflict resolution is your data model: the database can only tell you a conflict happened; only the domain knows what "wins" should mean.

Self quiz.
What are the three situations where multi leader replication earns its complexity?
Why is last write wins dangerous, in two distinct ways?
In a leaderless system, what question do version vectors answer, and what are the two possible answers?

Part 5, Counting Votes.

The Handle: W + R N means the read set and write set must share at least one node, an overlap argument, not a magic spell.

The mechanism.

Leaderless systems need a rule for "how many replicas is enough." The rule is the quorum condition. With N replicas total, a write is deemed successful once W replicas confirm it, and a read queries R replicas and takes the newest version it sees. If W + R N, then any read set and any write set must overlap in at least one node, pigeonhole principle, nothing deeper. That overlapping node holds the latest write, so the read sees it. Say the argument out loud: if W nodes have the write and R nodes are read, and W + R exceeds N, they can't be disjoint sets. That's the entire theorem.

Common config: N=3, W=2, R=2. Tuning is a workload decision: read heavy systems might pick W=3, R=1 (expensive writes, cheap reads); write heavy the reverse. W=1 is fast and dangerous, one node's death can lose the only copy. Note availability: writes tolerate N−W node failures, reads tolerate N−R.

Stale replicas catch up two ways. Read repair: when a read notices one replica returned an older version, it writes the newer version back to it, repair rides along on the read path, so hot data stays fresh. Anti entropy: a background process continuously compares replicas and syncs differences, the safety net for cold data that reads never touch.

There's also a deliberate weakening: the sloppy quorum. During a partition, the "home" replicas for a key may be unreachable; a sloppy quorum accepts the write on any W reachable nodes, including nodes that don't normally own the key, with hinted handoff shipping the data to the proper owners when they return. Great availability; but note it breaks the overlap guarantee entirely while in effect, because the W nodes that took the write may not be nodes R will read.

Now the part people get wrong on whiteboards: even strict quorums are not linearizable. W + R N does not give you the behavior of a single machine. Three failure modes. First, concurrent writes: two clients write simultaneously, replicas receive them in different orders, and if conflict resolution is LWW with skewed clocks, a write acknowledged as successful can be silently lost, the quorum overlapped fine, and the data still evaporated. Second, partial writes: a write reaches 1 of 3 replicas and then the client crashes; W was never met, no rollback occurs (there are no transactions here), so the write is neither committed nor absent, some reads will see it, others won't, indefinitely, until repair runs. Third, read repair races: a read can observe a value mid repair such that a later read sees an older value, even monotonicity breaks in corners. The honest summary: quorums give you "reads usually see recent writes." For guaranteed single copy behavior, you need consensus, which is Parts 6 through 8. And because "eventual" is unbounded, mature leaderless shops measure staleness, distribution of replica lag, rather than trusting the word.

Worked example.

N=3, W=2, R=2, key. A write of version 7 lands on replicas A and B; C is briefly partitioned and still holds version 6. Write acknowledged (W=2 met). A read queries B and C: it receives version 7 from B, version 6 from C, keeps 7, the overlap node B saved it, and read repairs C up to 7. Now the failure flavor: a different write reaches only A (client crashed; W never met, client got an error or nothing). No rollback removes it from A. A later R=2 read hitting A and C might surface that half written value; one hitting B and C won't. The system isn't broken, this is simply what the quorum contract does and doesn't promise.

Self quiz.
State the quorum condition and give the one sentence overlap argument for why it works.
What do read repair and anti entropy each cover, and why do you want both?
Give two concrete reasons a strict quorum still isn't linearizable.

Part 6, Raft: The Election.

The Handle: A term is a numbered reign; at most one king per term, and everyone ignores letters stamped with an old reign.

The mechanism.

The consensus problem: multiple nodes must agree on one value, or in practice, one sequence of values, despite crashes and partitions, and once agreed, the decision must never change. Part 2's failover pain and Part 5's quorum limits both point here: you need a protocol where "who is the leader" and "what has been decided" are themselves agreed facts.

The single load bearing mathematical idea: any two majorities of the same cluster intersect. In a five node cluster, any two groups of three share at least one node. Decisions made by majority therefore can't contradict each other, some witness overlaps. Every safety property in Raft and Paxos reduces to this.

Raft's contribution is decomposition into understandable pieces: leader election (this part), log replication (Part 7), and safety rules binding them. Each server is in one of three states: follower (passive, responds to requests), candidate (asking for votes), leader (handles all client writes, replicates to everyone). Time is divided into terms, numbered consecutively, a logical clock, not wall time. Each term begins with an election and has at most one leader; a split vote means that term simply has no leader and a new term starts.

The flow. Followers expect regular heartbeats from the leader. A follower that hears nothing for its election timeout assumes the leader is dead, increments the term, becomes a candidate, votes for itself, and sends RequestVote RPCs to everyone. Each server grants at most one vote per term, first come first served (persisted to disk, so a crash restart can't double vote). A candidate with a majority becomes leader and immediately heartbeats to assert the reign. Why at most one leader per term: a winner needed a majority of votes; one vote per term means two majorities in the same term would require overlapping voters to have voted twice. Impossible.

Split votes, two candidates splitting the votes so nobody wins, are broken by randomized election timeouts: each server picks a random timeout in a range (say 150, 300ms), so usually one server times out first, wins before others even wake up. Elegant use of randomness for liveness, while safety never depends on timing.

Terms double as the protocol's immune system: every RPC carries the sender's term. Receive a message with a term newer than yours becomes update your term and become a follower immediately (yes, even a leader, this is how a deposed leader that was partitioned away steps down the moment it rejoins). Receive a message with an older term becomes reject it. That stale term rejection is what makes old leaders harmless: a leader from term 3, back from a partition into a term 5 world, finds every request refused and the refusals themselves carry term 5, which demotes it. Letters stamped with an old reign go straight in the bin.

Worked example.

Five servers, S1, S5, term 3, S1 leading. S1 gets partitioned from the rest. S3's election timeout (217ms, randomly drawn) fires first; S3 increments to term 4, votes for itself, requests votes. S2, S4, S5 haven't voted in term 4, so they grant, four votes, majority, S3 is leader of term 4 and starts heartbeating. Meanwhile S1, isolated, still believes it leads term 3; any client writes it takes cannot commit (no majority reachable, this matters in Part 7). The partition heals. S1 heartbeats S2 with term 3; S2 rejects, replying with term 4; S1 sees the newer term and drops to follower. One king at a time, transition automatic, no human in the loop.

Self quiz.
Why can there be at most one leader per term? Walk the two majorities argument.
What problem do randomized election timeouts solve, and why doesn't safety depend on them?
A partitioned old leader rejoins the cluster. Step by step, what makes it harmless?

Part 7, Raft: The Log.

The Handle: The log is the truth and the leader is its only author; commit means "a majority has written this sentence down."

The mechanism.

The cluster's purpose is agreeing on one sequence of commands, a log, that each server feeds, in order, into a deterministic state machine. Same commands, same order, same start state becomes same end state on every server. That's state machine replication; consensus on the log is consensus on the state. Raft's simplification: the leader's log is the truth and the leader is its only author. Followers never contribute entries; they converge to match the leader, deleting conflicting entries of their own if needed.

Each entry holds a command, an index (position), and the term of the leader that created it. The (index, term) pair is the entry's identity.

Replication runs through one RPC, AppendEntries (an empty one is the heartbeat). Client sends a command becomes leader appends it locally (uncommitted) becomes sends AppendEntries to all followers in parallel becomes when a majority of servers store it, the leader marks it committed, applies it to its state machine, and answers the client. Followers learn the commit point lazily, via a leaderCommit field piggybacked on later messages.

How followers are forced to match: every AppendEntries carries prevLogIndex and prevLogTerm, the identity of the entry immediately before the new ones. The follower checks: do I have exactly that entry? Yes becomes append (deleting any conflicting tail) and succeed. No becomes refuse. On refusal, the leader walks its per follower nextIndex pointer backward and retries until the logs agree, then ships everything after, overwriting the follower's divergent tail. This cheap check yields, by induction, the Log Matching property: if two logs share an entry with the same index and term, they are identical up through that index. One (index, term) pair fingerprints an entire prefix. Divergent tails exist because leaders crash mid replication, those tails are uncommitted leftovers, and only uncommitted entries can ever be overwritten.

Why committed entries survive leader changes: the election restriction. A voter rejects any candidate whose log is less up to date than its own, compare last entries: higher last term wins; tie on term, longer log wins. A committed entry sits on a majority; a candidate needs a majority of votes; the two majorities intersect, so some voter holds the entry and won't vote for a candidate missing it. Hence Leader Completeness: every future leader already contains every committed entry, with no explicit state transfer step. Note what Raft did not do: it doesn't elect the server with the most complete log, only one sufficiently complete, and data flows exclusively leader becomes follower.

The subtlest rule, the paper's Figure 8. You'd guess "on a majority = committed." Not for old term entries. The scenario, five servers: term 2, leader S1 replicates an entry at index 2 to S2 only, crashes. Term 3, S5 (elected by S3, S4, S5, none of whom have that entry) writes its own index 2 entry locally, crashes. Term 4, S1 returns, wins election, resumes spreading its old term 2 entry, it reaches S3, so it's now on a majority (S1, S2, S3). If S1 declared it committed and then crashed, S5 could still win term 5 (its last term, 3, beats everyone's last term, 2) and overwrite that "committed" entry everywhere. Catastrophe: majority presence of an old term entry doesn't block a newer term rival from winning, because elections compare terms first. The fix: a leader only counts replicas toward commitment for entries of its own current term. Old inherited entries commit indirectly, the new leader appends a current term entry, and when that reaches a majority, Log Matching commits the entire prefix, old entries included. Now safe: a majority carries a current term tip, and no older term candidate can outvote it. This is why real implementations have every fresh leader immediately append a no op entry, the vehicle for promptly committing everything inherited. Memorize the distinction: present on a majority and committed are different predicates.

Two operational codas. Log compaction: logs grow forever, so each server snapshots its applied state at some index, records the last included index and term (keeping the consistency check working across the boundary), discards the log before it; a leader ships a full snapshot (InstallSnapshot) to any follower too far behind. Membership changes: switching from an old server set to a new one naively lets the two configurations form disjoint majorities during the transition, two leaders, split brain by configuration. Fixes: joint consensus (a transitional config where decisions require majorities of both old and new sets) or the simpler, now standard single server changes, add or remove one server at a time, because any old config majority and new config majority necessarily overlap when they differ by one member.

Worked example.

Three servers, leader L in term 5, log through index 9. Client sends. L appends (index 10, term 5), sends AppendEntries with prevLogIndex 9, prevLogTerm 5 to F1 and F2. F1 matches and accepts, that's two of three, majority: L sets commitIndex to 10, applies, answers the client. F2 was briefly down; when it returns, it rejects the next AppendEntries (its log ends at 7). L walks nextIndex back to 8, finds agreement, ships entries 8, 10 plus leaderCommit=10; F2 appends and applies. If instead L had crashed right after only appending locally, index 10 was never committed, no client was answered, and the next leader, necessarily holding everything committed, may lawfully overwrite it. Both branches keep the promise: nothing acknowledged is ever lost.

Self quiz.
State the Log Matching property and the cheap check that enforces it.
Why must a leader only count replicas for current term entries when committing? Sketch the Figure 8 danger.
Why can changing cluster membership naively cause split brain, and what are the two fixes?

Part 8, Paxos, Qualitatively.

The Handle: Paxos in one line: before proposing your value, ask a majority what they've already promised, and if anyone accepted something, that becomes your value.

The mechanism.

Paxos, from Lamport's "Paxos Made Simple," solves single decree consensus: many nodes agree on one value, forever. Three roles (usually co located on each server): proposers propose values, acceptors vote, they are the memory and the majority, and learners find out what was chosen.

Every proposal carries a globally unique, totally ordered proposal number (e.g., round counter plus server ID). Two phases.

Phase 1, prepare/promise. A proposer picks a proposal number n and sends prepare(n) to a majority of acceptors. An acceptor receiving prepare(n), where n exceeds any proposal it has seen, responds with a promise: "I will never accept any proposal numbered below n", and, critically, it reports the highest numbered proposal it has already accepted, if any. Lower numbered prepares get ignored.

Phase 2, accept. With promises from a majority, the proposer sends accept(n, v). And here is the rule the entire safety argument hangs on: if any acceptor reported an already accepted value, the proposer must abandon its own value and propose the highest numbered one it heard. Only if every promise came back empty may it use its own value. Acceptors accept unless they've promised a higher number in the meantime. A value accepted by a majority is chosen, decided, permanent.

Why chosen values stick: suppose value v was chosen, accepted by majority M. Any later proposer must first get promises from some majority M′. M and M′ intersect, so at least one acceptor in M′ has accepted v and reports it in phase 1. The later proposer is forced to adopt v. Every subsequent proposal, forever, carries v. The decision can be re proposed under higher numbers but never changed. Same overlap theorem as Raft, wielded differently: Raft filters at election time (who may lead), Paxos filters at proposal time (what may be proposed).

The liveness gap: dueling proposers. Proposer A prepares with n=5; B prepares with n=6, invalidating A's promises; A's accept fails, so A prepares with n=7, invalidating B; forever. Safety holds throughout, nothing wrong is ever chosen, but nothing is chosen at all. The standard fix is electing a distinguished proposer, i.e., a leader, using timeouts and randomness, exactly Raft's opening move.

Single decree agrees on one value; databases need a log. Multi Paxos: run one Paxos instance per log slot, and let a stable leader amortize phase 1 across all future slots, one prepare, then just phase 2 accepts per entry, one round trip each. Squint and you see Raft: a leader appending entries, replicating to majorities. The honest comparison: identical safety core (majority overlap plus "never contradict what a majority may have decided"), different decomposition. Paxos gives you a minimal primitive and leaves leadership, log management, and reconfiguration as underspecified exercises, hence the folklore that every Paxos deployment is really an unspecified variant. Raft bakes the leader in from line one and specifies everything, trading a little generality for a spec you can implement from the paper. One structural difference worth citing: in some Multi Paxos variants a new leader pulls missing state from acceptors during phase 1; in Raft data flows only leader becomes follower, and the election restriction ensures the leader never needs to pull.

Finally, the theory boundary: the FLP impossibility result, stated carefully. In a fully asynchronous system, no clocks, no timing bounds at all, with even one process that might crash, no deterministic consensus algorithm can guarantee termination. Not "consensus is impossible": safety is always achievable; it's guaranteed liveness that's off the table, and only under those strict assumptions. Real systems escape by being partially synchronous, timeouts and randomized retries deliver termination in practice with probability one. Every real protocol makes the same bargain: safety unconditionally, liveness whenever the network cooperates.

Worked example.

Five acceptors choosing a configuration value. Proposer P1 runs prepare(n=8) and gets five empty promises; it sends accept(8, "blue"); acceptors A1 and A2 accept, then P1 crashes. No majority accepted; "blue" is not chosen, but it's live in two acceptors' memories. Proposer P2 now runs prepare(n=9) reaching A2, A3, A4. A2 reports "I accepted (8, blue)." The rule bites: P2 must abandon its own preference ("green") and send accept(9, "blue"). A2, A3, A4 accept, majority, "blue" is chosen. Notice the asymmetry: had P2's prepare majority been A3, A4, A5 (all empty), it could legally have chosen "green," and that's fine, because "blue" had not been chosen, no majority ever held it. The rule is exquisitely calibrated: it preserves anything that might have been chosen and constrains nothing else.

Self quiz.
Walk both phases of single decree Paxos, and state the one rule about adopting reported values.
Give the overlap argument for why a chosen value can never be changed.
What exactly does FLP prove, and what does it not prove?

Part 9, Leases and Fences.

The Handle: Never trust a node that says "I'm still the leader", trust the monotonic number stamped on its requests.

The mechanism.

Split brain, precisely: two nodes simultaneously believe they hold an exclusive role, leader, lock holder, and act on it, producing divergent, often unmergeable state. Part 2's failed failovers and Part 7's naive membership changes were both roads here. This part is about the general defense, because the problem outlives consensus: even with a perfect consensus service issuing locks, the clients of that service can still stampede each other.

The standard tool is a lease: a lock with an expiry. A coordination service (etcd, ZooKeeper, themselves consensus backed) grants "you are the leader / lock holder for the next 10 seconds," renewable by heartbeat. Expiry is the whole point, a holder that crashes silently releases the lock by simply failing to renew, no explicit release needed.

Now the trap that Kleppmann made famous. A lease holding client checks "is my lease still valid?", yes, three seconds left, and then experiences a stop the world GC pause. Or a VM migration stall, or swap thrashing, or a preempted container, or plain network delay on the write it sends next. The process freezes for fifteen seconds. Meanwhile the lease expires; the service, correctly, grants it to another client. The first client's world then resumes exactly where it left off, mid instruction, inside the code path that already checked the lease, and fires its write. Two holders acting at once. The unfixable core: a process cannot detect its own pause, because detection code is paused too, and checking the clock before sending a request says nothing about when the request arrives. No amount of client side clock discipline closes this hole. Wall clocks and timers lie; more precisely, they can't testify about the gap between check and effect.

The fix is to move the check to the only place with ground truth: the resource being written. Fencing tokens. Every lease grant comes with a monotonically increasing number, grant 33, then grant 34, never reused, never decreasing (a consensus backed service produces this trivially; it's a counter in the replicated log). Every request the holder sends to the downstream resource, storage, database, whatever the lock protects, carries its token. The resource remembers the highest token it has seen and rejects anything lower. Replay the pause: client A holds token 33, pauses; B gets token 34 and writes (storage now remembers 34); A wakes and writes with 33 becomes rejected. Stale holders don't need to know they're stale, their writes just bounce. The check must live in the storage system, not the client, because the client is exactly the party that can't be trusted to know its own state; this does mean the resource must cooperate, which is the practical friction, a plain POSIX filesystem or a vanilla REST endpoint has no fencing check, and then the lock is advisory at best.

Recognize the same idea inside the protocols you've already learned: Raft's terms are fencing tokens for leadership (stale term rejection is fencing), ZooKeeper's epochs and zxids likewise, Kafka's leader epochs, Postgres timeline IDs. The pattern is universal: a monotonic generation number, checked by the receiver, turning "I believe I'm in charge" into "prove your reign number is current." Cruder defenses exist for the cases fencing can't reach, STONITH ("shoot the other node in the head": forcibly power off the old leader before promoting a new one), but power control has its own failure modes; fencing at the resource is the principled answer.

Worked example.

A job scheduler uses a distributed lock so exactly one worker processes a payment batch. Worker A acquires the lease, token 51, and begins writing results to the storage service, stamping every write with 51. A hits a nineteen second GC pause. The lease expires; worker B acquires it with token 52 and starts writing; storage's high water mark moves to 52. A's process thaws mid loop and issues its next write, token 51 attached. Storage compares 51 52 and rejects with a permanent error; A's job harness aborts and re checks the lock service, discovering the truth. Without the token, A's thawed writes would have interleaved with B's, a double processed payment batch and a very bad week. Note where the intelligence lives: A never detected anything; storage did.

Self quiz.
Why can't a lease holder reliably protect itself by checking its own lease expiry before each operation?
Describe the fencing token mechanism end to end, who issues, who carries, who checks, who rejects?
Name two places inside replication/consensus protocols where the fencing idea already appears under another name.

Part 10, Theory in Production.

The Handle: Every production system is one of these ladders wearing a costume, find the leader, the quorum, and the fence, and you've read its soul.

The mechanism.

Four real systems, mapped rung by rung.

etcd is the ladder with the least costume: a key value store that is literally a Raft implementation, Parts 6 and 7 running in production as the brain of every Kubernetes cluster. Writes go to the Raft leader, enter the replicated log, commit on majority; linearizable reads are served through the leader (or via a quorum ReadIndex check that confirms leadership before answering). Its lease API with monotonic revisions is Part 9 as a product. When etcd loses quorum, Kubernetes control plane writes stop, an availability sacrifice made deliberately, because cluster metadata is exactly the data you never want split brained.

ZooKeeper predates Raft and runs ZAB (ZooKeeper Atomic Broadcast), a leader based protocol that is, at the altitude of this course, a sibling of Raft: elected leader, epoch numbers playing the role of terms, all writes ordered through the leader, committed on majority acknowledgment. Every change gets a zxid, epoch in the high bits, counter in the low bits, a globally ordered stamp, which is Log Matching's (term, index) pair wearing a trench coat. ZooKeeper's signature primitives, sessions and ephemeral nodes (znodes that vanish when their creator's session dies), power the classic recipes: leader election ("lowest sequential ephemeral node wins") and locks. The Part 9 punchline applies with full force: a ZooKeeper lock is a lease, session expiry is subject to exactly the GC pause trap, and a ZK held lock still needs a fencing token (use the znode's zxid or version as the monotonic number) checked at the resource. Holding the lock is not the same as being safe to act.

Postgres streaming replication is Part 2 verbatim: single leader (primary) ships its WAL, the write ahead log is the replication log, to followers. The sync/async dial is synchronous commit, and elegantly it's settable per transaction: on waits for the synchronous standby to confirm (semi sync durability for the money tables), local returns after the local WAL flush only (fast, lossy on failover, fine for analytics writes). Replication slots make the primary retain WAL until each follower has consumed it, so a slow follower never falls permanently off the log (the cost: a dead follower with a forgotten slot fills the primary's disk). Reads on async replicas hit every Part 3 anomaly, and Postgres itself won't fix them, read your writes is your application's job, via the token techniques from Part 3. Failover is not built in consensus: external tooling (Patroni, notably, using etcd or ZooKeeper as the consensus substrate, the ladder eating its own tail) manages promotion, and timeline IDs increment on every promotion as the fencing epoch that stops a resurrected old primary's WAL from being replayed.

Kafka looks exotic and maps cleanly. Each partition has a leader broker; producers write only to the leader; followers replicate the log, single leader replication per partition. The twist is the ISR, the in sync replica set, the leader's dynamically maintained list of followers currently caught up. means the leader waits for every ISR member before acknowledging; pair it with and you have a write quorum: "at least two replicas hold this or the produce fails." The high water mark, the offset up to which all ISR members are replicated, the only region consumers may read, is Raft's commit index in Kafka clothing. Leader changes carry leader epochs (fencing again). And Kafka exposes the CAP dial as one terrifying boolean: unclean leader election. When every ISR member is dead, do you elect a stale out of sync replica as leader, restoring availability but discarding acknowledged writes, or stay down until an ISR member returns? Default is safe (off); some ops teams flip it under pressure and rediscover Part 2's async failover data loss at scale.

Now the architect's decision frame, which is the real graduation. When do you need what? A single leader database with solid failover tooling covers most applications, you accept seconds of write unavailability during failover and manage lag anomalies in the app. A leaderless quorum store buys always available writes and tunable consistency, paid for in conflict handling and staleness monitoring, right for high volume data where LWW or merging is genuinely acceptable. Full consensus, etcd, ZooKeeper, is for small, critical, coordination shaped data: cluster membership, leader election, configuration, locks. The cardinal design rule: keep consensus out of the hot path. Consensus pays a majority round trip per write and degrades under partition by design; so use it to elect a leader or hold a lease once, then let the elected system serve traffic at full speed, which is exactly the Kubernetes architecture (etcd holds truth; everything else caches and watches) and the Patroni architecture (consensus for promotion decisions, plain streaming replication for data).

And the portable reading skill, for every new system whose docs you'll ever skim: ask three questions. Where's the leader? (Who orders writes, one node, one per partition, per datacenter, nobody?) What's the quorum? (What must acknowledge before "committed", a majority, W of N, the ISR, one sync standby?) What's the fence? (Which monotonic number, term, epoch, zxid, timeline, token, stops the old regime's writes?) Answer those and you've read the system's soul; the rest is configuration.

Worked example.

Design review: a payments platform. Ledger entries becomes single leader Postgres, for ledger transactions (acknowledged means on two nodes, Part 2's semi sync), Patroni over etcd for failover (consensus off the hot path, timeline IDs as the fence). Session/cart data becomes a leaderless store, N=3, W=2, R=2, merge on read for carts (Parts 4, 5; LWW would eat items). Exactly one batch settlement worker becomes an etcd lease plus a fencing token checked by the settlement service's storage layer (Part 9, because the lock alone is not enough). Event backbone becomes Kafka with, unclean election off (an acknowledged payment event must never vanish). Every choice is a rung; nothing here required an idea outside this file.

Self quiz.
For each of etcd, ZooKeeper, Postgres streaming, and Kafka ISR: name its leader, its quorum, and its fence.
Why does a lock held via ZooKeeper still need a fencing token at the resource?
What does enabling unclean leader election in Kafka trade for what, and which earlier Part is that exact bargain from?
State the three questions you ask of any new distributed system's documentation.

The whole ladder in one breath.

Copying changing data is the field (1). One leader ordering writes into a replayed log is the workhorse, and failover is its weak joint (2). Async followers serve the recent past, so name the anomaly and buy the minimal guarantee, read your writes, monotonic reads, consistent prefix (3). Let multiple nodes write and "who wins" becomes your data model, LWW discards, merges push work to readers, version vectors tell concurrent from causal (4). Quorums work by overlap, W + R N, and still aren't linearizable (5). Real agreement needs consensus: Raft elects one king per numbered term, majorities intersect, old reigns get ignored (6); the leader's log is the truth, commit means a majority wrote it down, and only current term counting makes that safe (7). Paxos is the same overlap theorem at proposal time: ask a majority first, adopt whatever they've accepted (8). Never trust a node's belief about itself, trust the monotonic fencing token checked at the resource (9). And every production system, etcd, ZooKeeper, Postgres, Kafka, is these rungs in costume: find the leader, the quorum, and the fence (10).


Part 5. Why Replicate.

Why Replicate At All.
Copying data is easy; copying data that keeps changing is the entire field.

Tier: 1/10 Why Copies Lesson handle:

Intuition.

Imagine you keep your only copy of a novel in progress on one laptop. Three separate anxieties should be nagging at you:
The laptop might die. Hard drives fail, coffee gets spilled, machines get stolen. One copy means one point of failure.
The laptop might be far away. If you're traveling and the manuscript lives on a desktop at home, every edit round trips across the world. Distance is latency.
The laptop might be busy. If ten editors all want to read the draft at once, one machine serving all of them becomes the bottleneck.

The fix for all three is the same instinct: make copies and put them in different places. That's replication. A replica is simply a node (a machine, a process, a database instance) that holds a copy of the same data.

If the manuscript were finished, frozen forever, replication would be a solved, boring problem: run copy, verify a checksum, done. Static content distribution (think: mirroring a CD image to a dozen download servers) is exactly this, and nobody writes textbook chapters about it.

The trouble starts the moment the data keeps changing. You fix a typo on your laptop. Now the copy at home is wrong. An editor in another city adds a comment to their copy at the same moment. Now there are three versions of the truth and no obvious answer to "what does the manuscript actually say?" Every hard problem in this entire ladder, replication lag, write conflicts, quorums, Raft, Paxos, fencing tokens, is downstream of this one fact:

Replication is not the problem of copying data. It is the problem of keeping N copies in agreement while writes keep arriving and machines keep failing.

Kleppmann's Designing Data Intensive Applications opens chapter 5 with essentially this observation, and the rest of the ladder is the field's forty year effort to answer it.

What's actually happening.

The three motivations, precisely.

Systems replicate data for three reasons, and it matters which one is driving a given design, because they pull the architecture in different directions.

Caption style takeaway: all three motivations want more copies in more places, and every additional copy in every additional place makes "keep them identical" harder.

Notice what's not on the list: replication does not, by itself, scale writes. Every replica must eventually apply every write (otherwise it stops being a replica of the same data). Ten replicas mean ten machines each doing the full write workload. Scaling writes is the job of partitioning/sharding, splitting the data so different nodes hold different subsets, which is a different technique that composes with replication but is out of scope for this ladder.

Replica.

A replica is a node that stores a copy of the dataset (or, in partitioned systems, a copy of one partition, but for this ladder, picture the whole dataset). The core design question of the entire field is:
When a write arrives, how does it get onto every replica, and what do we tell the client in the meantime?

The three broad answers, one designated node accepts all writes (single leader), several nodes may accept writes (multi leader), any node may accept writes (leaderless), are rungs 2 and 4. For now, just hold the question.

Two very different kinds of failure.

To reason about replication you must keep two failure modes distinct, because they demand different defenses and get confused constantly:
Node failure: a machine crashes, its disk dies, its process is killed, someone unplugs it. The node is gone (perhaps temporarily). Crucially, in the classic "crash stop" or "crash recovery" model, a failed node does nothing, it doesn't send messages, it doesn't lie, it just falls silent.
Network failure (partition): the machines are all healthy, but messages between some of them are lost or delayed. The node is fine, you just can't reach it, or it can't reach its peers.

Here's the vicious part: from the outside, these two are indistinguishable. If replica B stops answering replica A, A cannot tell whether B crashed, B is alive but the link is down, B is merely slow (garbage collection pause, overloaded CPU), or A's own network is the broken one. There is no reliable "are you actually dead?" test in an asynchronous network, all you have are timeouts, and a timeout only tells you "I didn't hear back in time," not why.

The takeaway: silence is ambiguous, every failure handling decision in a distributed system is a bet made without knowing which of four situations you're actually in.

Why does the distinction matter if you can't observe it? Because the consequences of guessing wrong differ wildly. If B truly crashed and A takes over B's duties, great. If B was merely partitioned away and A takes over, you may now have two nodes both believing they're in charge, accepting writes independently, diverging silently. That catastrophe has a name, split brain, and rungs 6 and 9 are largely about preventing it. For now, plant the flag: the ambiguity of silence is the root cause of most of the machinery you'll learn later.

Why change is the hard part: divergence.

Walk through the smallest possible example. Three replicas (A, B, C) each hold. A client sends a write. The write reaches A immediately, B a moment later, and, because the network is having a bad day, C not for several seconds.

The takeaway: between the moment a write lands on the first replica and the moment it lands on the last, the copies disagree, and any reader who touches the wrong replica sees the past.

That window of disagreement is unavoidable in any physical system: propagating a change takes nonzero time, and networks delay or drop messages. So the real questions of the field are not "can we avoid divergence?"  but:
How long does the window last, and who is allowed to notice it? (Rung 3: replication lag and read guarantees.)
What if two writes happen during the window, on different replicas? (Rung 4: conflicts.)
How many replicas must confirm before we tell the client "done"? (Rungs 2 and 5: sync/async, quorums.)
Who decides the authoritative order of writes, and what happens when that decider fails? (Rungs 6 8: consensus.)

Every one of those is a question about change, not about copying. Hence the handle for this rung: copying data is easy; copying data that keeps changing is the entire field.

The first look at consistency vs availability.

Now combine the two ideas, ambiguous failure and divergence, and you hit the field's most famous tension.

Suppose a network partition splits your replicas: A and B on one side, C on the other. Clients on C's side keep sending reads and writes to C. C faces a forced choice:
Refuse to serve. "I can't reach a majority of my peers; I might be stale or my writes might conflict; come back later." This preserves consistency (no one ever observes divergent data) at the price of availability (some clients get errors even though C is a perfectly healthy machine).
Serve anyway. Answer reads from possibly stale local data; accept writes that the other side doesn't know about. This preserves availability at the price of consistency, readers may see old data, and when the partition heals, C's writes and A/B's writes must somehow be reconciled.

The takeaway: during a partition you cannot have both, a cut off replica either goes silent (consistent but unavailable) or keeps talking (available but possibly wrong), and system design is deciding in advance which.

This is the intuition behind the CAP theorem, which you'll see cited (and mis cited) everywhere. Treat it gently for now, the formal statement is narrower than folklore suggests, and Kleppmann himself argues the theorem is too blunt an instrument for real design work. What survives scrutiny, and what you should internalize at rung 1, is just this: when replicas can't talk to each other, "always answer" and "always agree" become mutually exclusive, and every replicated system has made a choice, explicitly or by accident, about which one bends. Rungs 3, 5, and 9 will sharpen this into precise, named guarantees.
Common misconception: "We run three replicas, so we can handle failures and our reads scale and users everywhere get low latency, replication solved all three." Not automatically, and sometimes not at all. The three motivations conflict in the details. Fault tolerance wants a failover story and enough confirmed copies before acknowledging a write (which adds latency). Geo locality wants replicas far apart (which stretches the divergence window). Read scaling wants many replicas serving reads (which multiplies opportunities to read stale data). A design that names which motivation is primary will make coherent tradeoffs; a design that assumes replication is a free three for one will discover the conflicts in production. And none of the three helps write throughput, that's partitioning's job.

One more framing to carry up the ladder.

It's worth naming the shape of the solution space before you climb, so the later rungs land in an organized mind. Every replicated system answers three questions:
Who may accept writes? One node (single leader), a few (multi leader), or any (leaderless). This is the biggest fork in the road, rungs 2 and 4.
When do we acknowledge a write? After one copy is durable? After all? After some majority? This trades durability against latency, rungs 2 and 5.
What do readers get to assume? Nothing (eventual consistency), or named guarantees like read your writes, rung 3.

And beneath all three sits the enforcement problem: whatever the rules are, they must keep holding while nodes crash and networks partition and nobody can tell which is which. That's what consensus (rungs 6 8) and fencing (rung 9) are for.

The workflow (copy this).

When you encounter any replicated system, a database you're evaluating, a design doc you're reviewing, an interview whiteboard, run this five question audit. It's the rung 1 lens, and it stays useful all the way up the ladder.
Why is this data replicated? Name the primary motivation: fault tolerance, latency/geo locality, or read scaling. If the answer is "all three equally," be suspicious, push until one is primary, because it dictates the tradeoffs. becomes Verify: you can state, in one sentence, which failure or slowness the replication exists to prevent.
How many replicas, and where? Same rack? Same datacenter? Cross region? Placement determines both what failures you survive (two replicas in one rack die together) and how big the divergence window is (cross region propagation is slower than cross rack). becomes Verify: for each replica, you can say what failure it protects against that the others don't.
Does the data change, and how fast? Write rate and write pattern determine how hard the hard part is. Effectively immutable data (published articles, container images) makes replication nearly trivial; hot mutable data (account balances, inventory counts) buys the whole ladder. becomes Verify: you can characterize the write rate qualitatively and name the most contended piece of data.
During the divergence window, who can notice? Trace one write and one concurrent read from a different replica, like the sequence diagram above. Is a stale read harmless (a like count off by one) or harmful (a double spent balance)? becomes Verify: you've written down one concrete stale read scenario and labeled it acceptable or unacceptable.
When silence happens, what's the bet? Pick a replica, imagine it goes silent, and ask: does the system treat it as dead (and risk split brain if it wasn't) or wait (and risk unavailability if it was)? You won't be able to fully evaluate the answer until later rungs, but you can already find where the choice is made. becomes Verify: you can point at the timeout, the failover trigger, or the "we just page a human" gap.

Produce the artifact.

Write a one page Replication Rationale for a system you actually know, a database at work, a side project, even a hypothetical you invent (e.g., a URL shortener, a multiplayer game's leaderboard). Structure it exactly as the workflow above:
System & data: one paragraph, what the data is, roughly how it's read and written.
Primary motivation: which of the three, and one sentence defending why it's primary over the other two.
Replica map: a small diagram (three boxes is fine) showing replica count and placement, annotated with which failure each placement survives.
Divergence scenario: your own version of the sequence diagram, one write, one concurrent read from a lagging replica, and a verdict: is the stale read acceptable here? Why or why not?
Silence scenario: one paragraph, replica X goes quiet; list the four possible causes from this lesson and state what you'd want the system to do, acknowledging you don't yet know the safe mechanism (that's rungs 6 and 9).
Open questions: three questions this exercise raised that you can't answer yet. Keep the page; you'll answer them as you climb, and the diff between this page and your rung 10 understanding is the measure of the ladder.

Done well, this page is also exactly the framing section of a real design doc, the part most engineers skip and most incidents trace back to.

Pitfalls.
Treating replication as backup. Replication propagates everything, including the you ran by accident, which arrives at every replica within the divergence window. Replicas protect against machine failure; backups protect against bad writes. You need both, and they are not interchangeable.
Assuming replication scales writes. Every replica applies every write. Adding replicas adds read capacity and fault tolerance; write scaling requires partitioning. Designs that add replicas to fix write bottlenecks make the problem worse (more copies to keep in sync).
Forgetting that copies must be independent to tolerate faults. Three replicas on the same physical host, the same rack, or behind the same switch share fate. The fault tolerance motivation is only served to the degree the replicas' failure causes are uncorrelated.
Believing you can distinguish a dead node from a slow one. Any design step that begins "when we detect the node has crashed." is hiding the ambiguity of silence problem. You detect silence, never death. Systems that forget this promote a second writer while the first is still alive.
Ignoring the divergence window because it's usually milliseconds. "Usually" is doing enormous work in that sentence. Under load, during recovery, or across regions, lag can stretch to seconds or minutes (rung 3 is about exactly this). If your correctness argument requires the window to be small, you don't have a correctness argument, you have a weather forecast.
Invoking "CAP theorem" to end a design discussion. At this rung, use the tension qualitatively: partitions force a choice between answering and agreeing. Wielding the formal theorem correctly requires precision about what "consistent" and "available" mean in its statement, precision this ladder builds up rather than assumes.

Terms used.
Replication, keeping copies of the same data on multiple nodes, and propagating changes so the copies agree.
Replica, a node holding one such copy.
Node, one machine/process participating in the system.
Fault tolerance / high availability, the system continues operating despite node or network failures.
Latency, time between a request and its response; here, dominated by physical distance and propagation delay.
Read scaling, increasing total read throughput by letting multiple replicas serve reads.
Partitioning (sharding), splitting a dataset so different nodes hold different subsets; the write scaling counterpart to replication (out of scope for this ladder).
Node failure, a node stops working (crash, disk death); in the crash model it falls silent rather than misbehaving.
Network failure / partition, nodes are healthy but messages between some of them are lost or delayed.
Timeout, the only failure detector available in practice: "I didn't hear back within T." Detects silence, not its cause.
Divergence window, the interval during which some replicas have applied a write and others haven't.
Stale read, a read served by a replica that hasn't yet applied a relevant write.
Eventual consistency, the weak promise that, absent new writes, replicas converge eventually (unbounded); sharpened at rung 3.
Split brain, two nodes simultaneously acting as the authoritative writer; previewed here, dissected at rung 9.
Consistency vs availability tension, during a partition, a cut off replica must either stop serving (consistent, unavailable) or serve possibly stale/conflicting data (available, inconsistent).

Going deeper.
Kleppmann, Designing Data Intensive Applications, ch. 5 opening pages, the three motivations and the "the difficulty is change" framing this lesson follows; read just the intro and "Leaders and Followers" preamble, saving the rest for rung 2.
Kleppmann, DDIA ch. 8 ("The Trouble with Distributed Systems"), the definitive treatment of why silence is ambiguous: unreliable networks, process pauses, and clocks. Technically ahead of this rung, but the first half reads fine now and will make rungs 6 9 feel inevitable.
Kleppmann's critique of CAP (search: "A Critique of the CAP Theorem," Kleppmann), for when someone cites CAP at you in a meeting and you want the precise version.
The rest of this ladder: rung 2 answers "who accepts writes" for the most common case; rung 3 measures the divergence window; rung 5 counts copies; rungs 6 9 make failure handling safe.

Check yourself.
Name the three motivations for replication, and for each, give one design pressure it creates that conflicts with one of the others.
Why can't replica A ever be certain that silent replica B has crashed? List at least three distinct situations that look identical to A.
A team adds three read replicas to fix a database that's bottlenecked on writes. What happens, and why?
Walk through the divergence window: describe, step by step, how a client can read seconds after another client successfully wrote.
During a network partition, a cut off replica receives a read request. What are its two options, and what does each sacrifice?

Answers
Fault tolerance, wants independent placement and confirmed copies before acking writes, which adds write latency (conflicts with the latency motivation). Latency/geo locality, wants replicas spread far apart, which stretches the divergence window (conflicts with keeping copies in agreement / fault tolerant failover across regions). Read scaling, wants many replicas serving reads, which multiplies chances of stale reads and the number of places every write must land (conflicts with consistency and with fast, confirmed writes).
Because in an asynchronous network the only observable is silence past a timeout, and silence is consistent with: (a) B crashed; (b) the network link dropped while B runs fine; (c) B is alive but stalled/slow (GC pause, overload); (d) A's own connectivity is broken and A is the isolated one. No message A fails to receive can tell these apart.
Nothing improves, likely things get worse. Replication doesn't scale writes: every replica must apply every write, so the write bottleneck remains and there are now more copies to keep in sync. Write scaling needs partitioning, not more replicas.
Writer sends; it lands on replica A (and is acknowledged); propagation to replica C is delayed by the network. Seconds later a reader's request is routed to C, which hasn't applied the write yet and still holds. C answers from its local (stale) state. Once propagation completes, C converges to 150, but the reader already saw the past.
Refuse to serve until it can coordinate with its peers, preserves consistency (no divergent answers) but sacrifices availability (a healthy machine returns errors). Serve from local state, preserves availability but sacrifices consistency (reads may be stale; accepted writes may conflict with the other side and need reconciliation after the partition heals).

TL;DR.
Replication = keeping copies of the same data on multiple nodes; a replica is one such copy.
Three motivations: fault tolerance, latency/geo locality, read scaling, name which one is primary, because they conflict in the details.
Replication does not scale writes (every replica applies every write) and is not a backup (it faithfully copies your mistakes).
Static data makes replication trivial; the entire field exists because data changes while copies are being kept.
The divergence window, between the first and last replica applying a write, is physically unavoidable; design decides how long it is and who may notice.
Node failure and network failure are different problems but produce the identical observation: silence past a timeout. You detect silence, never death.
Guessing "dead" about a node that was merely partitioned is how you get two writers at once (split brain, rung 9's subject).
During a partition, a cut off replica must choose: stop answering (consistent, unavailable) or answer anyway (available, possibly stale/conflicting). Every system has made this choice, explicitly or by accident.
The ladder ahead: who accepts writes (rungs 2, 4), how stale reads get tamed (3), how many copies count (5), how the decider is chosen safely (6 8), how stale deciders are fenced off (9), and how real systems assemble it all (10).


Part 6. Single Leader Replication.

Single Leader Replication and Failover.
One node decides the order of writes, everyone else replays its diary, and the hard part is what happens the day the diarist dies.

Tier: 2/10 Follow the Leader Lesson handle:

Intuition.

Rung 1 established why we keep copies. This rung is about the oldest, most widely deployed answer to how: pick one node and make it special.

The core problem with multiple copies of changing data is ordering. If two clients write to two different replicas at the same moment, one sets your account email to, the other to, which one is the truth? If every replica is allowed to accept writes, every pair of replicas can disagree, and you've bought yourself a conflict resolution problem on every single write.

Single leader replication dodges the entire question with one rule: exactly one node, the leader (also called primary or master), accepts writes. Every other node is a follower (replica, secondary, standby). The leader processes each write, appends it to a log, and streams that log to the followers. Followers apply the log entries in the same order the leader wrote them. Since everyone replays the same diary in the same order, everyone converges to the same state. No conflicts, ever, because there was never more than one author.

Reads are a different story: clients can usually read from the leader or any follower. That's where the read scaling benefit from Rung 1 comes from, and also where the trouble starts (Rung 3's whole topic). This lesson stays on the write path: how the diary gets copied, how fast, and what happens when the diarist drops dead mid sentence.

Think of it like a courtroom stenographer. Witnesses (clients) can talk over each other all they want, but only what the stenographer types, in the order she types it, becomes the official record. Copies of the transcript can be mailed anywhere; they're all identical because there's only one original.

This is the architecture inside PostgreSQL streaming replication, MySQL replication, MongoDB replica sets, SQL Server availability groups, and, one layer down, each Kafka partition. When you learn this rung, you've learned the skeleton of most databases in production today.

What's actually happening.

The write path.

A write in a single leader system takes this journey:
Client sends the write to the leader (drivers/proxies route it there; sending a write to a follower gets an error or a redirect).
The leader executes the write against its local storage and appends a record of the change to its replication log.
The leader streams new log entries to each follower over a long lived connection.
Each follower appends the entries to its own log and applies them to its local copy, in log order.
At some point, and when is the crux of this whole lesson, the leader tells the client "your write succeeded."

What's in the diary: forms of the replication log.

What exactly gets shipped matters more than it first appears. Conceptually there are a few options:
Statement based replication: ship the SQL text itself. Compact and human readable, but dangerous: statements that call NOW, RANDOM, or depend on side effects can evaluate differently on each replica, silently forking the copies. Historically MySQL did this; it's now generally avoided as the default because of exactly these hazards.
Write ahead log (WAL) shipping: ship the storage engine's own low level log, literally which bytes changed on which disk pages. Perfectly deterministic, since followers apply byte level changes. The cost: the log is coupled to the storage format, so leader and follower typically must run compatible versions of the same engine. This is how PostgreSQL streaming replication works.
Logical (row based) replication: ship a description of the change at the row level, "in table accounts, the row with primary key 7 now has these column values." Deterministic like WAL shipping, but decoupled from the storage format, which makes cross version replication and change data capture pipelines feasible.

The unifying idea: the log is an ordered, append only sequence of changes, and applying the same sequence in the same order from the same starting state yields the same final state. That sentence is the seed of everything in Rungs 6 and 7, Raft's replicated log is this idea promoted from an implementation detail to the protocol's central object.

Synchronous, asynchronous, and the space between.

Step 5 above, when the leader acknowledges the client, defines the replication mode:
Synchronous: the leader waits until the follower confirms it has received (and typically durably stored) the write before acknowledging the client. Guarantee: if the leader dies the instant after acking, the write survives on the follower. Cost: every write now takes at least a network round trip to the follower, and, much worse, if the synchronous follower dies or the link to it hiccups, writes on the leader stall entirely. One flaky replica can take down your write availability.
Asynchronous: the leader acknowledges as soon as the write is durable locally, and streams to followers in the background. Fast, and follower failures never block writes. Cost: there is a window, usually milliseconds, sometimes much longer under load, during which an acknowledged write exists only on the leader. If the leader dies inside that window, the write is gone, even though the client was told it succeeded.
Semi synchronous: the pragmatic middle. Configure one (or some subset of) follower(s) as synchronous and the rest as asynchronous. You get a guarantee that every acknowledged write lives on at least two nodes, without paying the sync tax to every replica. If the synchronous follower goes dark, the system promotes an async follower to synchronous rather than stalling forever.

The table's takeaway: you are choosing where acknowledged but lost writes are possible and which node failures freeze your write path, there is no mode that avoids both.

This is the durability vs latency tradeoff in its purest form, and it's a per system, sometimes even per transaction, dial, not a law of nature. PostgreSQL's synchronous commit setting (which Rung 10 revisits) lets individual transactions choose how long to wait. A payments write might insist on synchronous confirmation; a page view counter might happily risk async loss.

Caption: in semi synchronous replication the client's OK is gated on the leader plus one follower, so every acknowledged write exists on at least two nodes, while the async follower catches up on its own schedule.

Bringing up a new follower.

You can't just rsync the leader's data directory while it's live, the files are changing under you mid copy, and you'd get a torn, inconsistent snapshot. The standard dance:
Take a consistent snapshot of the leader's database at a known position in the replication log (most engines can do this without locking out writes).
Copy the snapshot to the new follower.
The follower connects to the leader and requests the log from the snapshot's position onward (Postgres calls this position the log sequence number; MySQL historically called it the binlog coordinates).
The follower replays the backlog until it catches up, then switches to live streaming.

Note the requirement hiding in step 3: the leader must retain log segments long enough for the follower to fetch them. If the log has been recycled past the snapshot's position, the follower can't join from that snapshot. This same "snapshot + log position" pattern is exactly how a crashed follower recovers, too, it knows the last log position it durably applied, reconnects, and asks for everything since. Follower recovery is the easy failure. Now for the hard one.

Failover: when the leader dies.

Leader failure requires three steps, each with its own way to ruin your week:

1. Detect that the leader is dead. There's no perfect detector. In practice: nodes exchange heartbeats, and if the leader hasn't responded within some timeout, it's declared dead. But a declared dead leader might just be slow, a long garbage collection pause, a saturated network link, a disk hiccup. This gap between "actually dead" and "merely presumed dead" is the root of almost every failover disaster.

2. Choose and promote a new leader. Some coordinator (an external controller, an operator, or an election among the replicas, Rung 6 formalizes this) picks a follower, ideally the one with the most up to date log, and promotes it.

3. Reconfigure the world. Clients and remaining followers must start sending writes to the new leader. And critically: if the old leader ever comes back, it must recognize it has been deposed and demote itself to a follower.

Caption: failover is a multi step lifecycle where the dangerous transition is promoting a new leader while the old one is merely slow, not dead, that fork is split brain.

The three classic failover disasters.

Lost async writes. Under asynchronous replication, the most up to date follower may still be behind the dead leader. Every write the old leader acknowledged but hadn't yet streamed is simply gone after promotion. Worse: if the old leader later rejoins with those extra writes in its log, they conflict with what the new leader has done since, and the common resolution is to discard the old leader's unreplicated writes. Clients were told those writes succeeded. Kleppmann (DDIA ch. 5) recounts an incident at GitHub along these lines where an out of date MySQL follower was promoted, and reused auto incrementing primary keys caused rows to be mismatched with records in an external Redis store, leaking private data between users. The lesson generalizes: discarded writes are extra dangerous when other systems have already seen and acted on them.

Split brain. If the old leader was never actually dead, just partitioned or paused, you now have two nodes both accepting writes, each appending to its own divergent diary. There is no principled way to merge them afterward; you're choosing what data to destroy. Defenses include having the cluster forcibly power off or fence the old leader (this family of techniques is nicknamed STONITH, "shoot the other node in the head"), but crude fencing mechanisms have their own failure modes, up to and including shooting both nodes. Rung 9 is entirely about doing this correctly with leases and fencing tokens; for now, hold the shape of the problem: the old leader's own belief about its status can never be trusted.

Timeout tuning. How long do you wait before declaring the leader dead? Too short, and a routine load spike or GC pause triggers a needless failover, which is expensive, risky (see the previous two paragraphs), and, if the "failure" was load induced, can make the overload worse by piling recovery traffic onto a struggling system. Too long, and every real leader failure means a long write outage. There is no correct constant; it's a judgment call about your network's tail latencies and your tolerance for each failure mode. This is why many operations teams prefer manual failover for planned events and treat automatic failover with suspicion.
Common misconception: "We have automatic failover, so leader failure is a solved problem, the system heals itself." Automatic failover is not a solved problem; it's an automated gamble. Every automated failover risks promoting a stale follower (losing acknowledged writes) or deposing a leader that wasn't dead (split brain). Mature systems treat failover as a dangerous operation to be made rare and safe, not a free one to be made fast. The entire consensus machinery of Rungs 6 9 exists because getting this gamble right by hand is nearly impossible.

Why this rung matters for the ladder.

Notice what single leader replication assumed away: it never explained how the cluster agrees on who the leader is. Detection, promotion, and reconfiguration were described as things "some coordinator" does, but that coordinator is either a human, a single point of failure itself, or. a consensus protocol. Failover done rigorously is the consensus problem. Raft (Rungs 6 7) is best understood as single leader replication where election and log consistency rules are made precise enough to prove safe. Everything in this lesson, the log, the ack point, the stale leader, the timeout, reappears there in formal dress.

The workflow (copy this).

When you evaluate or design any single leader system (a Postgres HA setup, a MongoDB replica set, a homegrown service with a primary), walk this checklist in order:
Find the log. What form does replicated change take, statements, WAL bytes, logical rows? becomes verify: you can state what breaks replication (version skew for WAL shipping, nondeterminism for statements).
Find the ack point. For each write class, does "success" mean durable on 1 node or ≥ 2? becomes verify: you can answer "if the leader's disk melts one second after the client's OK, is the write alive?"
Price the sync stall. If a synchronous follower hangs, what happens to writes? Is there automatic promotion of a replacement sync follower? becomes verify: you know the blast radius of one bad replica.
Trace new follower setup. Snapshot source, log retention window, expected catch up time at your write rate. becomes verify: you can add a replica without stopping writes, and the log won't be recycled out from under it.
Interrogate failover. Who detects? What's the timeout? Who promotes, and does the chooser prefer the most up to date follower? How is the old leader prevented from accepting writes after deposal? becomes verify: for each of the three disasters (lost writes, split brain, flappy timeout), you can name the specific mechanism that prevents or bounds it, "it won't happen" is not a mechanism.
Decide what loss you can eat. Explicitly classify writes: which can tolerate async loss, which need semi sync. becomes verify: this is written down, not implicit in a config default nobody chose deliberately.

Produce the artifact.

Build a one page failover incident playbook for a hypothetical (or your real) single leader database. Concretely:
Draw the topology: leader, one semi sync follower, one async follower, clients.
Write the timeline of a leader crash at T+0: when detection fires (your chosen timeout), which follower gets promoted and why, what happens to writes in flight, when clients are repointed.
Add a section "writes we may have lost": describe exactly which writes are at risk (acknowledged on leader, not yet on the sync follower, should be none if semi sync is honest; anything only on the async follower's backlog).
Add a section "if the old leader comes back": the step by step demotion procedure and what happens to its unreplicated log suffix.
Finish with the two numbers a stakeholder will ask for: worst case write outage duration, and worst case acknowledged data loss (should be "zero, provided the semi sync guarantee held", and note the caveat).

If you can write this page without hand waving at any step, you own this rung. Every hand wave you notice is a preview of a later rung.

Pitfalls.
Treating replication mode as a global constant. It's often per follower and sometimes per transaction. "Is it sync or async?" is usually the wrong question; "which writes wait for which nodes?" is the right one.
Assuming acknowledged means replicated. Under async replication, the client's OK proves durability on exactly one machine. Design downstream systems (caches, search indexes, emails to users) knowing that acknowledged writes can vanish in a failover.
Statement based replication with nondeterminism. Any function of time, randomness, or local state in a replicated statement is a fork bomb for your replicas.
Forgetting log retention when adding followers. A snapshot is only useful if the leader still holds the log from that position forward. Retention too short becomes followers that can never join; retention unbounded becomes disk full incidents on the leader.
Promoting whichever follower answered first, not the most up to date one. The gap between the two is exactly the acknowledged data you throw away.
Trusting the old leader to notice it was deposed. A partitioned or paused leader cannot see the memo. Something external must fence it; its own clock and its own beliefs are inadmissible evidence (Rung 9 makes this precise).
Tuning the failover timeout once and never revisiting. The right timeout depends on tail latencies, which drift as load grows. Yesterday's safe timeout is next quarter's flappy failover.

Terms used.
Leader (primary, master): the single node permitted to accept writes.
Follower (replica, secondary, standby): a node that applies the leader's log; typically serves reads.
Replication log / change stream: the ordered, append only record of changes the leader ships to followers.
Statement based replication: shipping the write commands themselves; fragile under nondeterminism.
WAL shipping: shipping the storage engine's low level write ahead log; deterministic but format coupled.
Logical (row based) replication: shipping row level change descriptions; deterministic and format decoupled.
Synchronous / asynchronous / semi synchronous: whether the leader's acknowledgment waits for all, none, or a designated subset of followers.
Consistent snapshot: a copy of the database corresponding to one exact log position, used to seed new followers.
Failover: detecting leader failure, promoting a follower, and reconfiguring writers.
Split brain: two nodes simultaneously believing they are the leader, both accepting writes.
STONITH: "shoot the other node in the head", forcibly powering off or fencing a presumed dead node so it cannot keep writing.
Failover timeout: how long without heartbeats before the leader is declared dead; the dial between flappy failovers and slow ones.

Going deeper.
Kleppmann, DDIA, ch. 5, "Leaders and Followers" through "Problems with Replication Lag", the canonical treatment; this lesson tracks its first half.
PostgreSQL docs: "High Availability, Load Balancing, and Replication" and the synchronous commit documentation, the cleanest real world example of the durability dial.
Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm" (the Raft paper), sections 1 2, read just the motivation now; notice how it frames consensus as the missing piece of exactly the failover story told here.
The MongoDB replica set election documentation, a production system's answer to "who promotes the follower," worth skimming after Rung 6 to see the ideas land.

Check yourself.
Why does having a single leader eliminate write conflicts, and what did we pay for that property?
A client's write is acknowledged under asynchronous replication, and the leader's disk is destroyed 100 ms later, before streaming that entry. What happens to the write, and what should the promoted follower's log look like relative to the dead leader's?
What can go wrong with statement based replication that cannot go wrong with WAL shipping, and what does WAL shipping cost in exchange?
Walk through why setting the failover timeout too short and too long are both dangerous, name the specific failure each side risks.
After a failover, the old leader reboots, healthy, with three log entries the new leader never received. Why can't the system just merge them in, and what is typically done instead?

Answers
All writes flow through one node, so a single total order of writes exists by construction, no two replicas can accept conflicting concurrent writes because only one replica accepts writes at all. The price: the leader is a write throughput bottleneck and a single point of failure, and failover, replacing it safely, turns out to be the hardest problem in the field.
The write is lost despite the client's acknowledgment, async ack proves durability on the leader only. The most up to date follower's log is a prefix of the dead leader's log: identical up to the last streamed entry, missing the acknowledged but unstreamed suffix. Promotion makes that shorter log the new truth.
Statement based replication can diverge silently when statements are nondeterministic, NOW, RANDOM, or anything depending on local state evaluates differently per replica, so replicas fork while believing they're in sync. WAL shipping is deterministic (byte level page changes) but couples leader and follower to compatible storage engine versions, complicating upgrades and cross version setups.
Too short: normal tail events (GC pause, load spike, brief network blip) trigger spurious failovers, each one risks lost async writes and split brain, and recovery churn can worsen an overload. Too long: every genuine leader failure means writes are down for the full timeout before recovery even begins. The timeout trades false positives against outage duration; there's no value that zeroes both.
The new leader has been accepting writes since promotion, so the old leader's extra entries and the new leader's entries are two divergent histories claiming the same log positions, merging would require conflict resolution that single leader systems are built to avoid. The common practice is to discard the old leader's unreplicated suffix and re sync it as a follower, which is precisely why those entries' earlier acknowledgments were a lie, and why anything downstream that saw them (like the external store in the GitHub incident) is now inconsistent.

TL;DR.
Single leader replication: one node orders all writes into a log; followers replay it in order, so all copies converge without conflicts.
The log can carry statements (fragile under nondeterminism), WAL bytes (deterministic, version coupled), or logical row changes (deterministic, decoupled).
The acknowledgment point defines the system: sync = durable on followers but stalls on their failure; async = fast but acknowledged writes can die with the leader; semi sync = every ack covered by ≥ 2 nodes.
Durability vs latency is a dial, often per follower or per transaction, not a global truth.
New followers = consistent snapshot + replay log from the snapshot's position; the leader must retain the log that long.
Failover = detect (timeout on heartbeats) becomes promote (most up to date follower) becomes reconfigure (repoint clients, demote the old leader).
The three failover disasters: lost async writes (stale follower promoted), split brain (old leader never actually died), and timeout misconfiguration (flappy vs slow).
A deposed leader's own belief that it is leader is worthless; something external must fence it (formalized in Rung 9).
Rigorous failover is the consensus problem, Raft (Rungs 6 7) is this lesson with the hand waving replaced by proofs.


Part 7. Replication Lag.

L03, Replication Lag and Read Guarantees.
Async replicas serve the recent past; three named guarantees, read your writes, monotonic reads, consistent prefix, are the contracts that stop users from noticing.

Tier: 3/10 Lag Pathologies Lesson handle:

Intuition.

In L02 you built a single leader system: one node orders the writes, followers replay its diary. If your followers are asynchronous, and at any interesting scale they are, because synchronous replication to every follower would make one slow node stall every write, then every follower is a time traveler from the recent past. It has a perfectly correct copy of the database as it existed some moments ago. Usually "some moments" is milliseconds. Sometimes, during a load spike, a network hiccup, a big schema migration, a follower restart, it's seconds or minutes.

Here's the thing that makes this a design problem rather than a footnote: reads scale by going to followers. The whole point of read replicas is to spread queries across them. So your users are constantly reading from the past, and the question is not "how do we eliminate lag" (you can't, physics and queues exist) but "which specific weirdness will users see, and what promise do we make to hide each one?"

The vague promise most systems make is eventual consistency: if you stop writing, all replicas eventually converge to the same value. Notice what that promise does not say. It puts no bound on "eventually", the lag is unbounded in theory. It says nothing about what you see while writes are happening, which is always. "Eventual consistency" is less a guarantee and more a confession.

The useful move, this is the heart of DDIA chapter 5's lag section, is to stop talking about consistency as one dial from "eventual" to "strong" and instead name the specific anomalies users experience and the specific guarantee that kills each one:

Each guarantee is cheaper than full blown strong consistency, and each can be bolted onto an eventually consistent read path with a targeted technique. That's the skill this rung teaches: diagnose the anomaly, prescribe the minimal guarantee, know how it's implemented and what it costs.

What's actually happening.

Where lag comes from.

A follower applies the leader's replication log in order. Lag is simply the distance between the leader's newest committed write and the last log position the follower has applied. It grows when:
The follower is busy serving reads and can't apply the log as fast as it arrives.
The network between leader and follower is slow or partitioned briefly.
A single huge transaction (bulk update, migration) lands on the leader and the follower must chew through it.
The follower restarted and is catching up from a snapshot.

Under light load, lag on a healthy LAN replica is typically tiny, small enough that nobody notices. But it is a distribution with a tail, and the anomalies below live in the tail. A system that is fine 99.9% of the time still shows a vanished comment to someone every day if it serves enough reads. Design for the tail, not the median.

Anomaly 1: reading your own writes (and not finding them).

The canonical sequence, straight out of DDIA:

The write goes to the leader, the read goes to a follower that hasn't seen the write yet, the user's own data appears to be lost.

Nothing is actually lost. The comment is durably committed on the leader and will arrive at the follower shortly. But the user can't know that. From their side, the system ate their data, and many will re submit (hello, duplicate comments) or file a bug or leave.

The guarantee that fixes this is read your writes consistency (also called read after write): a user always sees the effects of their own writes on subsequent reads. Note the deliberately narrow scope, it says nothing about seeing other users' recent writes promptly. That narrowness is what makes it cheap. Other users don't know your write just happened, so they can't be surprised by its brief absence; only you can.

How do you implement it? Several techniques, roughly in order of increasing sophistication:
Read from leader for things the user may have modified. If you can predict what a user edits, e.g., a user can only edit their own profile, route reads of "my own profile" to the leader and everyone else's profile to followers. Simple, effective, no bookkeeping. Falls apart when most content is potentially user editable (a collaborative wiki), because then everything routes to the leader and your read replicas are decorative.
Time window routing. Track when the user last wrote; for some window afterward (chosen comfortably above your typical lag), send that user's reads to the leader. After the window, followers are almost certainly caught up. The window is a heuristic, a lag spike longer than your window breaks the guarantee, but it's a pragmatic 90% solution.
Timestamp gated reads (the principled one). When the user writes, remember the log position (LSN, offset, logical timestamp) of that write, in the session, or returned to the client. On each read, present that timestamp; a follower checks "have I applied the log at least up to here?" If yes, serve the read. If no, either wait until it catches up or forward the read to the leader or a fresher replica. This is exact rather than heuristic: the guarantee holds no matter how weird the lag gets. The cost is plumbing, every read carries a token, and replicas must expose "what have you applied?"

Terminology note: the timestamp here should be a logical one, a log sequence number, not wall clock time. Wall clocks across machines disagree (you'll meet the full horror of this in L09); log positions are unambiguous.
Sticky routing / session pinning. Pin each session's reads to one designated replica (or to the leader) so at least the sequence of reads is coherent. This is really a monotonic reads technique (next section) but it's often deployed as a blunt instrument for both.

Cross device is where it bites. The user posts a comment from their phone, then opens their laptop and looks for it. Guarantees now must be per user, not per device or per session:
The "remember my last write timestamp" state must live somewhere both devices can see, a shared service keyed by user ID, not in one device's local memory or cookie.
Devices on different networks may be routed to different datacenters. Your phone on cellular and your laptop on home wifi can land on replicas an ocean apart. If the guarantee requires reading from the leader, both devices' relevant reads must be routed to the datacenter that has the leader, which cuts against latency based geo routing.

Cross device read your writes is the first place many teams discover that "consistency" is not a database setting but a whole system routing and metadata problem.

Anomaly 2: time running backwards (monotonic reads).

Now a subtler one. A user makes the same query twice and the second result is older than the first:
User refreshes a thread, request lands on Follower A (nearly caught up), sees a brand new comment.
User refreshes again, request lands on Follower B (more lagged), the comment is gone.

They didn't write anything; this isn't read your writes. They watched an event un happen. It's worse than plain staleness, because staleness is invisible if consistent, you can't miss what you never saw, whereas a regression is glaring.

Monotonic reads is the guarantee that fixes it: within a sequence of reads by one user, they never see time go backwards. Once you've observed the database at some point in the log, every later read observes that point or later. It's a guarantee stronger than eventual consistency but weaker than read your writes plus, it doesn't promise freshness at all, only that your personal view moves forward.

Implementations:
Replica pinning: hash the user ID (not the request) to pick the replica, so a given user always reads from the same follower. One replica's view of the log only ever moves forward, so pinned reads are automatically monotonic. Failure mode: when the pinned replica dies or is removed, the user gets rehashed to a different one, and if the new one is behind the old one, you get exactly one visible regression at switchover. Also, hashing users to replicas fights load balancing, a hot user or celebrity endpoint doesn't spread.
Timestamp gating again: carry a high water mark in the session, "the furthest log position I have observed", updated on every read. Each read requires a replica at least that fresh. This handles replica failure cleanly (any sufficiently caught up replica can serve) at the cost of the same token plumbing as before. Notice it's the same mechanism as technique 3 above with a different update rule: read your writes advances the token on writes, monotonic reads advances it on reads. Real systems that bother with tokens usually do both: token = max(position of my last write, freshest position I've read).

Anomaly 3: effects before causes (consistent prefix reads).

The famous DDIA example. Mr. Poons asks, "How far into the future can you see, Mrs. Cake?" Mrs. Cake replies, "About ten seconds usually." An observer reads through a replica where the answer has arrived but the question hasn't, and sees Mrs. Cake apparently answering before being asked.

For this to happen, the question and the answer must travel through different replication streams that can be observed out of order. In a single leader system with one totally ordered log, applied in order, this specific anomaly can't occur, every replica's state is a prefix of the leader's history, just possibly a short one. The anomaly appears when the database is partitioned (sharded): the question lives on partition 1, the answer on partition 2, each partition has its own leader and its own log, and there is no global ordering between the two logs. A reader hitting a fresh replica of partition 2 and a stale replica of partition 1 sees the effect without the cause.

Consistent prefix reads is the guarantee: if a sequence of writes happens in some order, anyone reading them sees them in an order consistent with that, you may see a prefix of history, but never a scrambled one where causally later writes appear without their causes.

Fixes are genuinely harder here, because the root cause is the absence of a global order:
Write causally related data to the same partition so one log orders them (works when the causal unit is natural, like "all messages in one conversation thread"; doesn't generalize).
Track causal dependencies explicitly, the write of the answer records "depends on the question at position X," and replicas withhold the answer until X is visible. This is real machinery (you'll see the same tracking idea reappear as version vectors in L04) and few systems do it fully.
Or give up granularity and make reads hit a consistent snapshot across partitions, which drags in distributed transactions / snapshot machinery well beyond this rung.

The honest takeaway at rung 3: know that this anomaly exists, know that it's a sharding pathology rather than a single leader one, and know that "put causally linked things on one shard" is the everyday mitigation.

The map: anomaly becomes guarantee becomes mechanism.

Diagnose the anomaly first; each one has its own minimal guarantee and its own cheap to heavy menu of mechanisms.
Common misconception: "Eventual consistency means the data is only slightly stale, so it's basically fine." Eventual consistency bounds nothing. It doesn't bound how stale (lag is unbounded in a partition or overload), and it doesn't order anything, it permits your own writes to vanish, permits reads to regress, permits effects before causes. Every one of those is compatible with "the replicas converge once writes stop." If your product would be embarrassed by any of the three anomalies, "we're eventually consistent" is not an answer; you must name and implement the specific guarantee.

Why not just make it all synchronous?.

The recurring temptation: "these session token schemes are fiddly, let's just replicate synchronously / read everything from the leader." Recall the L02 tradeoff and extend it:

The fourth row is the engineering position: keep async's throughput, pay a metadata tax to buy back exactly the guarantees your product needs.

There's a deeper point Kleppmann makes here: application developers keep re solving these problems by hand (tokens, pinning, windows) because the database's transaction abstraction stops at its own borders. Stronger system level answers, transactions that span the replication boundary, linearizability, exist and cost more; that thread picks up at rung 5 (quorums and their limits) and beyond. At this rung, you're doing it by hand, and doing it by hand well.

The workflow (copy this).

When someone reports a "consistency bug" on a replicated system, run this diagnosis:
Reproduce the shape, not the instance. Ask: did the reporter write the missing data themselves ( becomes read your writes)? Did data appear and then disappear across two reads ( becomes monotonic reads)? Did they see B which depends on A without A ( becomes consistent prefix)? The fix differs per shape, do not skip this step.
Confirm lag is the mechanism. Check replica lag metrics for the window of the report (every serious replication setup exposes applied log position per replica; alert on the tail, e.g. p99, not the average). If lag was near zero, you have a different bug, look at caches, CDNs, and client state before blaming replication.
Scope the guarantee as narrowly as the product allows. Whose reads need it (just the writer? everyone?), on which data (own profile? whole feed?), across which boundary (session? device? datacenter?). Every widening costs more.
Pick the cheapest mechanism that covers the scope:
Predictable own data edits becomes route those reads to the leader. Done.
Broad own data edits, single session becomes session token carrying last write log position; replicas gate on it.
Regression complaints becomes pin user becomes replica, or fold a read high water mark into the same token.
Cause/effect inversions becomes co locate the causal chain on one partition before reaching for causality tracking.
Handle the cross device case explicitly. If the product has multi device users, decide now: either the token/state lives server side keyed by user ID, or you accept and document that the guarantee is per device.
Verify under induced lag. Add artificial replication delay in a test environment (or pause a test replica's apply loop), then run the exact user sequence from step 1 and confirm the anomaly is gone. A guarantee you haven't tested under real lag is a hope.
Keep the escape hatch monitored. Token gated reads that wait for a replica to catch up turn lag spikes into latency spikes; ones that forward to the leader turn lag spikes into leader load spikes. Alert on whichever you chose.

Produce the artifact.

Write a one page read guarantee spec for a small app you know well (your own side project is ideal, e.g., a comments/threads feature). It must contain:
Topology assumption: one leader, N async read replicas, expected lag "usually small, tail up to tens of seconds."
Anomaly table: the three anomalies, each with a concrete user story in your app's terms ("Ben posts a comment from his phone, opens his laptop.").
Decision per anomaly: guarantee it, or explicitly accept it, with one sentence of product justification either way. (Accepting is a legitimate answer; unexamined acceptance is not.)
Mechanism per guaranteed anomaly: which technique from this lesson, what state it needs (token contents, where stored), what the request flow looks like, and its failure behavior when lag spikes (wait vs forward vs degrade).
The cross device paragraph: state precisely whether your read your writes holds across devices, and what state placement makes that true.

Success criterion: a colleague who has read this lesson could implement your spec without asking you a clarifying question, and could tell for each anomaly whether it can still occur and under exactly what conditions.

Pitfalls.
Treating "eventual consistency" as a guarantee. It's the absence of guarantees plus a convergence promise. Name the specific anomaly you're defending against, or you're defending against nothing.
Designing for median lag. The anomalies live in the tail, the migration, the overloaded replica, the flaky link. A time window heuristic tuned to typical lag fails exactly when lag is abnormal, which is exactly when users pile in.
Using wall clock timestamps as your read token. Two machines' clocks disagree; a log sequence number is the only honest "how far along are you" measure. (L09 turns this from a pitfall into a theme.)
Storing the read your writes token client side and calling it done. Works per device; silently fails the phone becomes laptop case. Decide per user vs per device deliberately.
Pinning users to replicas and forgetting the failover path. The regression you were preventing comes back, once, at the worst moment, when the pinned replica dies and the user lands on a more lagged one. Combine pinning with a session high water mark if regressions truly matter.
Solving read your writes and believing you've solved monotonic reads (or vice versa). They're independent: leader reads after my writes does nothing for the user who wrote nothing and refreshed twice; replica pinning does nothing to make your own fresh write visible if your pinned replica is lagged. Check each anomaly separately.
Blaming replication for a cache problem. CDN, application cache, and browser cache produce identical looking staleness. Confirm with replica lag metrics before adding token machinery that fixes nothing.
Buying full linearizability because tokens felt fiddly. Routing all reads to the leader "just to be safe" quietly deletes your read scaling story. Sometimes it's right (small read volume, high stakes), but make it a decision, not a reflex.

Terms used.
Replication lag, the delta between the leader's latest committed log position and the position a follower has applied.
Eventual consistency, the weak promise that, absent new writes, replicas converge; bounds neither staleness nor ordering meanwhile.
Read your writes (read after write) consistency, a user's reads always reflect that user's own prior writes.
Monotonic reads, a user's successive reads never observe an earlier state than one already observed; time doesn't run backwards.
Consistent prefix reads, readers see writes in an order consistent with the order they happened; no effects without causes. Chiefly a sharded system concern.
Log sequence number (LSN) / log position, a replica comparable, monotonically increasing identifier of how much of the replication log has been applied; the correct currency for read tokens.
Session token / high water mark, per session (or per user) record of the minimum log position a serving replica must have applied.
Replica pinning (sticky routing), deterministically routing a given user's reads to one replica so their observed history is that replica's forward only history.
Partition (shard), a horizontal slice of the data with its own leader and log; the reason a global write order may not exist.
Cross device consistency, extending per user guarantees across the user's devices, requiring server side, user keyed guarantee state.

Going deeper.
Kleppmann, DDIA ch. 5, "Problems with Replication Lag", the canonical treatment; this lesson's three anomalies and the Mr. Poons example come from here. Read the closing section on why these problems push toward transactions and stronger models, it foreshadows ch. 9.
DDIA ch. 9 (Consistency and Consensus), where the informal guarantees of this lesson get formalized: linearizability as the strongest single object guarantee, causal consistency as the formalization of consistent prefix intuitions.
Werner Vogels, "Eventually Consistent" (ACM Queue / CACM, 2008), the classic articulation from Amazon's side, including the client centric consistency vocabulary (read your writes, monotonic reads, session consistency) this lesson uses.
Terry et al., "Session Guarantees for Weakly Consistent Replicated Data" (Bayou project), the research origin of these exact four session guarantees; short and readable.
Practical anchors you'll formalize at rung 10: Postgres exposes replica apply positions and lets you compare them to the leader's write position (the raw material for token gating), and hosted databases increasingly ship "bounded staleness" or "session" consistency modes, those modes are precisely the guarantees from this lesson, productized.

Check yourself.
A user posts a comment, refreshes, and it's missing; a different user also refreshes and doesn't see the comment either. Which of the two experienced an anomaly requiring a guarantee, and why is the other case fine?
Explain how a session token implements both read your writes and monotonic reads. What advances the token in each case, and what does a replica do with it?
Why can't the consistent prefix anomaly (answer visible before question) occur in an unsharded single leader system where followers apply the log in order?
Your team implements read your writes by routing a user's reads to the leader for 30 seconds after any write. Name two distinct conditions under which a user still fails to see their own write.
Why is replica pinning by user ID sufficient for monotonic reads in the happy path, and what event reintroduces the anomaly?

Answers
Only the author experienced an anomaly. Read your writes is deliberately scoped to one's own writes: the author knows the write happened, so its absence looks like data loss. The other user has no knowledge that a write occurred milliseconds ago, so briefly not seeing it is indistinguishable from the comment not existing yet, ordinary, acceptable staleness under eventual consistency.
The token is a log position: token = max(position of the user's latest write, highest position observed by any of the user's reads). Writes advance it (giving read your writes); reads advance it (giving monotonic reads, you can never observe earlier than you've already observed). On each read, the serving replica checks "have I applied the log to at least the token's position?", if yes it serves, if no it waits, or the read is forwarded to a fresher replica or the leader.
Because every follower applies the single totally ordered leader log strictly in order, any follower's state is always a prefix of the leader's history, possibly short, never scrambled. The question precedes the answer in that one log, so no replica can have applied the answer without the question. The anomaly needs multiple independent logs (partitions) with no global order between them.
(a) A lag spike longer than 30 seconds, the window is a heuristic tuned to typical lag, and fails in the tail. (b) The cross device case: the "wrote recently" state is tracked for the session/device that wrote; the user's other device reads via a normal follower path (possibly in another datacenter) and misses the write. (Also acceptable: the window state itself being stored client side and lost.)
A single replica's applied log position only moves forward, so a user reading exclusively from one replica sees a forward only history, monotonic by construction. The anomaly returns when the pinning breaks: the pinned replica fails or is removed, the user is rehashed to a different replica, and if that replica is further behind than the last state the user observed, the next read regresses, one visible backwards step at switchover.

TL;DR.
Async followers are correct copies of the past; lag is a distribution with a tail, and the anomalies live in the tail.
"Eventual consistency" bounds nothing, not staleness, not ordering. It's a confession, not a contract.
Three anomalies, three guarantees: own write vanished becomes read your writes; reads went backwards becomes monotonic reads; effect before cause becomes consistent prefix reads.
Read your writes: route own data reads to the leader, use a post write leader read window, or (principled) gate reads on the log position of your last write.
Monotonic reads: pin each user to one replica, or carry a read high water mark; one session token (max of write position and read position) buys both guarantees.
Consistent prefix is a sharding pathology, no global order across partition logs; everyday fix is co locating causally related writes on one partition.
Tokens must be log positions, never wall clock timestamps.
Cross device guarantees demand server side, user keyed state and datacenter aware routing, per device tokens silently fail the phone becomes laptop test.
Diagnose the anomaly shape first, then buy the narrowest guarantee that fixes it; "read everything from the leader" deletes your read scaling.
Test guarantees under artificially induced lag; monitor the escape hatch (waiting = latency spikes, forwarding = leader load).


Part 8. Multi Leader And Leaderless.

L04, Multi Leader and Leaderless Replication.
Once more than one node can accept a write, conflicts stop being failures and become a permanent design dimension: you must decide, in advance, which write wins, or how to keep both.

Tier: 4/10 Many Writers Lesson handle:

Intuition.

Everything in rungs 2 and 3 rested on one comforting fact: a single leader decides the order of writes. Every write flows through one node, so there is exactly one authoritative history, and followers merely replay it. Lag was annoying, but the truth was never in dispute.

This rung is about what happens when you give up that comfort, on purpose.

Why would you? Because a single leader is a single place on the planet. If your leader lives in Virginia and your user lives in Sydney, every write pays a round trip across the Pacific. If the network between Sydney and Virginia partitions, Sydney can't write at all, even though the Sydney datacenter is perfectly healthy. And if your "node" is a phone that goes into airplane mode, a single remote leader means the calendar app simply stops working offline.

So we let multiple nodes accept writes. Two broad shapes:
Multi leader replication, several leaders (typically one per datacenter, or one per device), each accepting writes locally and asynchronously exchanging changes with the others.
Leaderless replication, no leader at all. Clients (or a coordinator acting on their behalf) send writes directly to several replicas, Dynamo style.

Both buy availability and latency. Both pay the same price: two nodes can now accept conflicting writes for the same data at the same time, and nobody was in charge of ordering them. "Which write wins?" is no longer a bug report; it's a question your data model must answer.

The handle for this rung: the moment two nodes can accept writes, "which write wins?" stops being a bug and becomes your data model.

What's actually happening.

Multi leader replication: when it earns its complexity.

Multi leader (also called master master or active/active) means each leader is simultaneously a leader for its local clients and a follower for the other leaders' changes. It adds real operational complexity, subtle conflict bugs, tricky interactions with autoincrement keys, triggers, and constraints, so it only makes sense in situations where a single leader genuinely can't serve:
Multi datacenter operation. One leader per datacenter. Users write to their nearest DC at local network latency; the DCs exchange changes asynchronously in the background. A partition between datacenters doesn't stop writes in either one, each DC keeps operating and syncs when the link heals. Contrast the single leader version: every write from every region crosses the WAN to the one leader DC, and an inter DC partition takes half your users' write path down.
Clients with offline operation. Your phone's calendar app is, in effect, a leader: it accepts writes while offline and syncs asynchronously when connectivity returns. Every device is a "datacenter" with an extremely unreliable link. This is multi leader replication pushed to its extreme.
Collaborative editing. Two people typing in the same document are two leaders accepting writes concurrently. Real time collaboration is a conflict resolution problem wearing a UI; the smaller you make the unit of change (a keystroke rather than a paragraph lock), the more concurrent and conflict prone the writes, and the more sophisticated the merge machinery must be.

Notice the common thread: in all three, the network between writers is slow, unreliable, or intermittently absent, and forcing writes through a single distant leader would sacrifice exactly the latency or availability the product needs.

Replication topologies.

With more than two leaders, changes have to travel between them along some pattern:
All to all: every leader sends its writes to every other leader. Most robust, no single node's failure blocks propagation between two others, but messages can arrive over different paths at different speeds, so writes may arrive at a replica in a different order than they were causally made (an update can arrive before the insert it modifies). Ordering by timestamp isn't a real fix, because clocks across nodes aren't reliably synchronized; doing this properly needs causality tracking (the version vector idea below).
Circular: each leader forwards to the next in a ring. Fewer connections, but one dead node breaks the ring until someone reconfigures it.
Star / tree: one root forwards between subtrees. Same fragility at the root.

In ring and star topologies, writes pass through intermediate nodes, so replicas tag changes with the identifiers of nodes they've already passed through to avoid infinite forwarding loops.

Write conflicts: the defining cost.

The core problem, distilled: two leaders both accept a write to the same record, each acknowledges its client immediately, and only later, when changes are exchanged asynchronously, does anyone notice the writes conflict. Both clients were told "success." There is no take back.

Both users were told their write succeeded before either leader knew about the other's write, conflict resolution necessarily happens after the fact.

With a single leader, the second writer would have either blocked or failed; the conflict would have been prevented. In multi leader, prevention would require synchronous cross leader coordination on every write, which throws away the entire point of having multiple leaders. So conflicts must be detected and resolved instead. Your options, roughly in ascending order of respect for your data:

1. Avoid conflicts where possible. Route all writes for a given record through the same leader, e.g., a user's own data always goes to their "home" datacenter. Within that record's world, replication is effectively single leader again. This is the most practical advice in the whole area and the first thing to reach for. But it can't always be guaranteed: the home DC fails, or the user changes location, and then you're back to genuine multi leader conflicts.

2. Last write wins (LWW): converge by timestamp. Give every write a timestamp; when replicas see conflicting versions, keep the one with the highest timestamp and discard the rest. Every replica applies the same rule to the same data, so they all converge to the same value, which is the property you need (convergence: all replicas must end up in the same final state). LWW is popular because it's trivially simple. It is also silent data loss by design: writes that were acknowledged as successful, the client was told "yes, saved", are later thrown away, with no error, no log entry the application sees, nothing. And because the "last" in last write wins is decided by node clocks that are never perfectly synchronized, the discarded write isn't even reliably the earlier one. LWW is defensible when losing some concurrent writes is genuinely acceptable (e.g., a cache, or data where each key is written by only one writer). It is quietly catastrophic when users believe their saves are durable.

3. Merge the values. Instead of picking a winner, combine them, concatenate both titles ("Budget v2 / Budget FINAL"), take the union of two edited sets, keep both versions and flag them. This preserves data but requires the merge to make sense for the type, and a string concat rarely does.

4. Application level resolution. The database detects the conflict and hands both versions to your application code, either on write (a conflict handler runs as soon as the conflict is detected during replication, in the background, no user present) or on read (the database stores all conflicting versions as siblings, and the next reader gets all of them and must resolve, like a merge conflict in version control). This is the honest option: only the application knows whether "Budget FINAL" should beat "Budget v2." It's also work you now own, and resolution code paths are notoriously under tested because conflicts are rare in development and constant at scale.

5. CRDTs, a nod. Conflict free replicated data types are data structures (counters, sets, maps, sequences) engineered so that concurrent updates always merge automatically and deterministically, by construction, the merge function is built into the type's mathematics rather than bolted on afterwards. They're the principled endpoint of the "merge the values" idea and the machinery under serious collaborative editing and offline first systems. Treat them as a pointer for now: the point at this rung is knowing they exist and why, because ad hoc merge logic is hard to get right, so people built types where merge is a solved property.
Common misconception: "Conflicts are an error condition, a well built multi leader system prevents them." No. Conflict prevention requires synchronous coordination between leaders on every write, which is precisely the latency/availability cost multi leader exists to avoid. In any multi leader or leaderless system running as designed, conflicts are normal operation. The design question is never "how do we stop conflicts", it's "what happens to the losing write, and can we live with that?" If your answer is LWW, say out loud: "we will silently discard acknowledged writes," and check the room's faces.

Leaderless replication: Dynamo style.

Leaderless replication removes the leader concept entirely. Amazon's Dynamo paper popularized the design, and it lives on in Dynamo style open source systems such as Apache Cassandra and Riak (note: Amazon's DynamoDB product has a different architecture than the Dynamo paper, don't conflate them).

The mechanics:
Data is replicated to N nodes (say, three).
A client (or a coordinator node forwarding for it) sends a write to all N replicas in parallel and considers it successful once enough of them acknowledge.
A read is also sent to several replicas in parallel, and the client may get different answers back, some replicas have the new value, some have an old one, because a write can succeed overall while individual replicas missed it (a node was down, or the request was lost).

That last point deserves emphasis, because it's the mental shift from everything before this rung: a node being down does not block writes. No failover, no promotion ceremony, no "leader election", the write simply lands on the replicas that are up, and the missed replica catches up later. Two catch up mechanisms exist (read repair, where stale values discovered during reads are fixed up, and anti entropy background sync), rung 5 treats those, along with the question of how many acknowledgments are enough. Here we care about a different question: with no leader ordering writes, how does anyone tell which version of a value is newest, and whether two versions even have a newest?

Version vectors: concurrent vs causal.

The deep issue is that "newer" is not always well defined. Two writes can be:
Causally ordered: B happened after A and knew about A, B read the value A wrote (or a descendant of it) before writing. B supersedes A; overwriting A is correct and loses nothing.
Concurrent: neither writer knew about the other's write. Neither supersedes the other. Note that "concurrent" here is about information flow, not wall clock time, two writes seconds apart are still concurrent if neither saw the other; two writes microseconds apart are causally ordered if the second read the first. Any resolution that keeps only one of two concurrent writes is discarding data.

Timestamps cannot make this distinction, they impose a total order on writes that may have no order. The tool that can is the version vector.

The idea, built up from one replica: the replica keeps a version number for the key, bumped on every write. When a client wants to write, it must first have read the value, and it sends back the version number it read. That tells the replica exactly what the client knew: the new write supersedes everything up to that version (causal, safe to overwrite) but is concurrent with any versions the replica assigned after it. The replica keeps concurrent versions side by side as siblings rather than overwriting.

With multiple replicas accepting writes, one counter isn't enough, each replica maintains its own counter, and the value carries the whole vector: one entry per replica, e.g. meaning "this value reflects the first 2 writes numbered by A, the first 1 by B, none by C." Comparison is then mechanical:

A version vector turns "which is newer?" into a per slot comparison, and, crucially, gives you a third honest answer: neither, they're concurrent.

Worked micro example: vs, the first dominates in every slot, so it causally supersedes the second; overwrite freely. But vs, each is ahead in one slot. Concurrent. A system that respects your data keeps both as siblings and surfaces them; a reader later gets both, merges them (or the app does), and writes back the merged value with a vector that dominates both, collapsing the siblings.

This is what "conflict becomes your data model" means concretely: in a leaderless store used honestly, a read can return multiple values, and your application signs up to handle that. The classic worked example is a shopping cart: two devices concurrently add items; siblings arise; the merge is set union, so nothing a customer added is lost. But note the wrinkle, naive union can resurrect removed items (one side deleted it, the other side's copy survives the union), which is why real systems record deletions as explicit markers (tombstones) rather than mere absence. Every one of these details is your problem the moment you chose "many writers."

One frame for both designs.

Multi leader and leaderless look different but sit on the same tradeoff surface:

The table's real lesson: conflict handling isn't a feature of one design, it's the tax every "many writers" design pays, and only the collection mechanism differs.

The workflow (copy this).

When you're evaluating (or being interviewed about) a many writers design, walk this checklist in order:
Challenge the premise. Do you actually need multiple writers? If a single leader with read replicas meets the latency and availability requirements, stop, rungs 2, 3 are vastly simpler. Multi leader/leaderless must be earned by multi region write latency, offline operation, or write availability under partition.
Name the conflict domain. For which records can two writers actually collide? Often it's narrow (shared documents yes; a user's private profile no).
Avoid first. Can you route each record's writes to one home leader and make conflicts rare by construction? Design that in; treat true conflicts as the exception path.
Choose resolution per data type, and say the LWW sentence out loud. For each conflict prone field: is silent overwrite acceptable (LWW), is there a natural merge (sets, counters, max), or must the application/user decide (siblings)? If you pick LWW, explicitly state "acknowledged writes to this field can be silently discarded" and get sign off.
Decide how causality is tracked. Timestamps (accepting clock skew and false ordering) or version vectors (accepting sibling handling in the app)? If siblings: who merges, when, and how are deletions protected (tombstones)?
Trace one conflict end to end. Write the sequence: two writers, both acked, changes exchanged, conflict detected where, resolved by what code, converging to which value, and what each original writer sees afterward. If you can't narrate this, the design isn't done.

Produce the artifact.

Build a one page conflict matrix for a concrete system, do it for a real or hypothetical app you know well (a note taking app with offline mode is ideal). A table with one row per writable field/record type:

Then write, in two sentences under the table, the LWW confession for every row that uses it: what data gets discarded, and why that's acceptable. If you can't write the confession comfortably, change the resolution strategy. This artifact is exactly the thing to sketch on a whiteboard when a system design interview turns to multi region writes.

Pitfalls.
Treating LWW as harmless because it's the default. Several leaderless stores default to timestamp based conflict handling. Defaults feel safe; this one silently discards acknowledged writes under concurrency, and clock skew means not even the truly latest write reliably wins.
Believing timestamps establish causality. They establish a total order over events that may be causally unrelated. Two concurrent writes get an arbitrary winner; a causally later write can lose to an earlier one if the earlier writer's clock runs fast.
Confusing version vectors with wall clock versioning. A version vector counts writes seen per replica; it contains no notion of time. Its power is exactly that it can say "concurrent" where a timestamp is forced to fabricate an order.
Merging sets by naive union and resurrecting deleted items. Deletion must leave a tombstone that participates in the merge, or the item you removed on one device comes back when the other device syncs.
Adopting multi leader for a workload that never needed it. If all writers are in one region and offline writes aren't a requirement, multi leader adds conflict machinery, weird autoincrement/trigger/constraint interactions, and testing burden for nothing.
Assuming "no leader" means "no ordering problems." Leaderless systems don't dodge the which write wins question; they relocate it into every key's version metadata and every read path.
Writing conflict resolution code and never exercising it. Conflicts are rare on a developer laptop and routine in production. If your sibling merge path isn't tested with genuinely concurrent writes, assume it's wrong.

Terms used.
Multi leader replication, replication where several nodes accept writes, each propagating its changes to the others asynchronously (aka master master, active/active).
Leaderless replication, replication with no distinguished write node; clients send writes to multiple replicas directly (Dynamo style).
Replication topology, the pattern along which multi leader changes propagate: all to all, circular (ring), or star.
Write conflict, two writes to the same data accepted by different nodes, neither aware of the other, both acknowledged.
Convergence, the requirement that all replicas end in the same final state once they've seen the same set of writes.
Last write wins (LWW), conflict resolution that keeps the version with the highest timestamp and silently discards the rest.
Conflict avoidance, routing all writes for a given record through one designated leader so conflicts can't arise for that record.
Siblings, multiple concurrent versions of a value stored side by side, awaiting merge by the application or a later writer.
Version vector, per value metadata with one counter per replica, enabling the causal vs concurrent distinction between versions.
Causal (ordering), write B knew about write A (read it or its descendant before writing); B supersedes A.
Concurrent (writes), neither write knew about the other, regardless of wall clock timing; neither supersedes the other.
Tombstone, an explicit deletion marker kept so that merges don't resurrect removed items.
CRDT (conflict free replicated data type), a data type whose concurrent updates merge automatically and deterministically by construction.
Read repair / anti entropy, the two catch up mechanisms in leaderless systems (treated properly in rung 5).

Going deeper.
Kleppmann, Designing Data Intensive Applications, ch. 5, the sections "Multi Leader Replication" and "Leaderless Replication" are the canonical treatment this lesson compresses; the "Detecting Concurrent Writes" walkthrough (the shopping cart example, version number diagrams) is worth working line by line.
DeCandia et al., "Dynamo: Amazon's Highly Available Key value Store" (SOSP 2007), the paper that made leaderless replication mainstream; read it for the design reasoning (availability over consistency for a shopping cart) as much as the mechanics.
Shapiro et al., "Conflict free Replicated Data Types" (2011), the CRDT foundation paper, when the nod in this lesson becomes a genuine interest.
Kleppmann's talks and writing on CRDTs and collaborative editing (the Automerge project), the modern bridge from this rung to real offline first applications.
Next rung (L05) picks up the question this lesson deliberately deferred: how many replicas must acknowledge a leaderless write or answer a read for the whole scheme to hold together, quorums, and their sharp limits.

Check yourself.
Name the three situations where multi leader replication earns its complexity, and state the single common thread that unites them.
Why can't a multi leader system simply prevent write conflicts the way a single leader system does? What would prevention cost?
LWW makes replicas converge, so what exactly is wrong with it? State the failure in terms of what the client was told.
Two versions of a key carry version vectors and. What is their relationship, and what should a well behaved store do with them?
In a leaderless system, why is "a replica was down during the write" not an error, and what mental habit from single leader systems does this break?

Answers
Multi datacenter operation (local latency writes, DCs survive inter DC partitions), clients with offline operation (each device is a leader syncing later), and collaborative editing (each user's edits are concurrent local writes). Common thread: the network between writers is slow, unreliable, or intermittently absent, so forcing all writes through one distant leader would destroy the latency/availability the product requires.
Prevention requires ordering, and ordering requires every write to coordinate synchronously with the other leaders before acknowledging, a cross leader (typically cross WAN) round trip on every write. That surrenders exactly the local latency and partition tolerant write benefits that justified multi leader in the first place. So conflicts are instead detected after both writes are acknowledged, and resolved.
LWW discards data silently: both clients were told their write succeeded, then one acknowledged write is thrown away with no error. Worse, "last" is judged by node timestamps, and clock skew means the discarded write isn't even reliably the earlier one, LWW can pick a causally older value as the winner.
Neither vector dominates: A's counter is higher in the first (3 vs 2), B's is higher in the second (2 vs 1). The versions are concurrent, neither writer had seen the other's write. The store should keep both as siblings and hand both to the next reader (or a merge function); a later write that merges them carries a vector dominating both, collapsing the siblings.
The write is sent to all N replicas and succeeds once enough of them acknowledge; a missed replica simply catches up later (read repair / anti entropy, rung 5). It breaks the habit of thinking a node failure on the write path demands a ceremony, failover, promotion, election. In leaderless designs there is no distinguished node whose loss matters that way.

TL;DR.
Multi leader = several leaders (per DC or per device) accepting writes locally, syncing asynchronously; earned only by multi DC latency, offline clients, or collaborative editing.
Leaderless = no leader; writes go to all N replicas in parallel, succeed with enough acks; node failure on the write path needs no failover ceremony.
Both share the same tax: two writers can accept conflicting writes, both get acknowledged, and resolution must happen after the fact.
Conflict avoidance (home leader routing per record) is the first tool, it makes most records effectively single leader.
LWW converges by timestamp and silently discards acknowledged writes; clock skew means the loser isn't even reliably older. Use only where losing concurrent writes is explicitly acceptable.
Better options: type appropriate merges (union with tombstones), application level resolution on write or on read (siblings), and CRDTs where merge is built into the data type.
Timestamps fake an order between causally unrelated writes; version vectors (one counter per replica) distinguish "supersedes" from "concurrent" mechanically.
Concurrent means "neither writer knew of the other," not "same instant", the distinction is information flow, not wall clock time.
If a read can return siblings, handling them is part of your data model, deletions need tombstones, and the merge path needs real concurrent write tests.
Deferred to rung 5: how many acks/reads are enough (quorums) and the catch up machinery (read repair, anti entropy).


Part 9. Quorums.

Quorums and Their Limits.
W + R N guarantees the read set and write set overlap on at least one node, which usually gets you the latest value, and knowing exactly why "usually" is not "always" is the entire skill.

Tier: 5/10 Counting Votes Lesson handle: quorums

Intuition.

You run a leaderless store (the Dynamo style from the previous rung): every key lives on N replicas, and clients talk to replicas directly, no leader deciding write order. The obvious question is: how many replicas must confirm a write before you call it successful, and how many must you ask on a read before you trust the answer?

Write to all N and read from 1? Then a single dead replica blocks every write. Write to 1 and read from all N? Now reads are fragile instead. Write to 1 and read from 1? Fast, but the node you read from may never have seen the write.

The quorum insight is pure pigeonhole counting. Pick a write quorum W and a read quorum R. If W + R N, then any set of W nodes and any set of R nodes must share at least one member, there simply aren't enough nodes for them to be disjoint. Concretely with N = 5, W = 3, R = 3: the write landed on some 3 nodes, your read contacts some 3 nodes, and 3 + 3 = 6 5, so at least one node you read from has the write. Version your values, take the newest among the R responses, and you get the latest write.

That's it. There is no cryptography, no election, no magic, just an overlap argument. Hold onto that framing, because everything in this lesson, including every failure mode, follows from asking: "under these exact circumstances, does the overlap argument still hold, and does 'newest version wins' still identify the right value?" Quorums give you a strong heuristic, not a proof of correctness in all cases, the second half of this lesson is about the gap.

What's actually happening.

The N/W/R model.

Three numbers define a leaderless replication scheme per key:
N, the replication factor: how many nodes hold a copy of this key. Usually a small odd number like 3 or 5, chosen from a larger cluster by a placement function (consistent hashing, typically). N is not the cluster size, a 100 node cluster with N = 3 stores each key on 3 specific "home" nodes.
W, the write quorum: the client (or a coordinator node acting for it) sends the write to all N replicas in parallel, but reports success as soon as W of them acknowledge.
R, the read quorum: the client queries all N (or at least R) replicas and waits for R responses, then picks the value with the highest version.

Two things people miss on first read:
Writes go to all N, not just W. W is a success threshold, not a target set. The other N − W replicas still receive the write; the client just doesn't wait for them. This matters later: a "failed" write (fewer than W acks) may still have landed on some replicas.
"Newest" needs a version. Picking the latest among R responses requires the values to be comparable, a version number, timestamp, or version vector attached to each write. The quorum condition guarantees you see the newest write; the versioning scheme is what lets you recognize it. If versioning is sloppy (say, last write wins timestamps under clock skew), overlap alone saves nothing.

A quorum read tolerates stale replicas because the overlap node's higher version outvotes them.

Choosing W and R: the tuning space.

Given N, the condition W + R N leaves you a dial:

The W/R dial trades read latency against write latency against fault tolerance, and W + R ≤ N deliberately abandons the overlap guarantee for speed.

Notes on the dial:
Availability: writes need W reachable replicas; reads need R. Smaller thresholds ride through more failures. With W = 2, R = 2, N = 3, losing one node is invisible; losing two blocks both reads and writes for keys homed on those nodes.
Latency: you wait for the W th (or R th) fastest response, so the threshold acts as a straggler filter. W = 2 of 3 means one slow replica doesn't slow your write. This is a big practical reason quorum systems feel fast: they take the best W out of N, not the worst.
W + R ≤ N is a legitimate choice, not a bug, Cassandra's consistency level ONE/ONE is exactly this. You accept that reads may return stale values in exchange for the lowest latency and highest availability. The system still converges eventually via the repair mechanisms below. What you must not do is choose it believing you still have the overlap guarantee.
Even numbers of N are awkward (quorums like 2 of 2 per half lose the tolerance benefit), which is one reason N = 3 and N = 5 dominate, the same "majorities must intersect" logic you'll meet again in Raft on the next rung.

How stale replicas catch up: read repair and anti entropy.

A leaderless system has no leader streaming a log at followers, so stale replicas need other paths back to freshness. There are two, and they're complementary:

Read repair happens opportunistically on the read path. When a quorum read returns divergent versions, like the diagram above, where replica C answered with stale v1, the client (or coordinator) writes the winning newer value back to the stale replicas. Hot keys get read often, so hot keys get repaired quickly. The catch is the contrapositive: cold keys don't get read, so read repair alone lets rarely read data stay stale indefinitely, dangerous, because a replica failure could then permanently drop the only fresh copies before anyone notices.

Anti entropy is the background sweep that covers the cold keys: replicas periodically compare their contents pairwise and copy missing or newer values to each other. Comparing entire datasets naively would be brutal, so implementations use Merkle trees (hash trees over key ranges) to find differing ranges cheaply, if two replicas' top level hashes match, the whole range matches and the comparison stops there. Anti entropy runs without any ordering guarantee and may propagate writes long after they happened; it's a convergence mechanism, not a freshness mechanism.

Mnemonic: read repair is demand driven healing, anti entropy is scheduled healing. Production systems (Cassandra, Riak, Dynamo as described in its paper) run both.

Sloppy quorums and hinted handoff: availability over overlap.

Now a design fork that reveals what quorums actually promise. Suppose a network partition cuts a client off from all N home replicas for a key, but the client can still reach other nodes in the cluster. Should the write fail?

A strict quorum says yes: W acks must come from the N designated home replicas, or the write errors out. This preserves the overlap argument at the cost of availability.

A sloppy quorum says no: accept the write on any W reachable nodes, including nodes that aren't home replicas for this key. A stand in node stores the write with a hint, "this really belongs to replica B", and when B becomes reachable again, the stand in forwards the write home. That forwarding is hinted handoff.

Sloppy quorums buy real availability, writes keep succeeding through partitions that would stall a strict quorum. But be precise about the price: during the window before handoff completes, W + R N no longer implies overlap, because the W nodes holding the write may not be home replicas at all, while your read quorum queries the home replicas and finds none of them. A "successful quorum write" followed by a "successful quorum read" can miss the write entirely. Sloppy quorums are best understood as durability insurance (the write survives on some W nodes) rather than a consistency guarantee. Dynamo defaulted to sloppy quorums; Riak follows suit; Cassandra's classic quorums are strict, with hinted handoff used as a repair accelerator.
Common misconception: "W + R N makes the system linearizable, quorum reads always return the latest committed write, like a single up to date copy." No. The overlap condition guarantees your read contacts a node that received the newest write, but linearizability requires much more: a single, total, real time order of operations that everyone agrees on. Quorum systems without consensus fail this in at least three independent ways, detailed next. Kleppmann is blunt about this in DDIA chapter 9, and it's the single most common false belief about Dynamo style stores. If you need linearizable operations, you need consensus (rungs 6 8), not bigger quorums.

Why even strict quorums are not linearizable.

This is the heart of the rung. Each failure mode below is a concrete answer to "where does the overlap argument stop being enough?"

1. Concurrent writes with last write wins clobber data silently.
Two clients write the same key at the same moment; neither saw the other. Both writes reach quorums. Which is "newest"? If the system breaks ties with wall clock timestamps (LWW), the winner is decided by whichever coordinator's clock reads later, and with clock skew, that can be the write that started earlier. The loser is discarded on every replica as repair spreads the "winner," and no error is ever surfaced. The quorum machinery worked perfectly; the versioning scheme destroyed data. This is why rung 4's version vectors exist, to detect concurrency and keep siblings instead of guessing, and why "Cassandra with LWW can silently lose acknowledged writes under concurrency" is a true sentence that surprises people.

2. Partial write success has no rollback.
A write reaches only some replicas, say the client crashes after 1 ack when W = 2, or the write errors out reporting failure after landing on 1 of 3 nodes. Quorum systems have no distributed transaction wrapping the N replica writes, so there's no abort: the value simply exists on some replicas and not others. The client was told the write failed, yet subsequent reads may or may not return it, depending on which replicas answer, and read repair may later spread it to all replicas, resurrecting a "failed" write. Linearizability requires operations to be atomic, visible everywhere or nowhere, and this is visibly neither.

3. Read repair races let time run backwards across readers.
A write is landing on replicas one by one (or being read repaired outward). Reader X's quorum happens to include a node with the new value becomes X sees it and returns it. Moments later, reader Y's quorum happens to catch only old copies (the new value hasn't reached Y's overlap node yet, e.g., the repair to it is still in flight) becomes Y sees the old value. From the outside: the new value appeared, then disappeared. That violates linearizability's real time ordering, once any read returns a value, no later read may return an older one. Kleppmann notes it's possible to patch this specific race at a price (synchronous read repair on the read path, plus reading back a quorum before writes), but LWW conflicts and sloppy quorums stay broken regardless, so real Dynamo style stores don't claim linearizability.

The unifying diagnosis: quorum overlap is a static, per operation property, but linearizability is a dynamic, cross operation property about ordering. Overlap tells you fresh data is in the room; it doesn't make everyone agree on the sequence of events. Ordering everyone agrees on is precisely what consensus provides, which is why the next three rungs exist.

Quorum tuning is a three branch decision, eventual, available but sloppy, or strict, and none of the branches ends at linearizable.

Monitoring staleness.

In a single leader system (rung 2/3), lag is easy to measure: leader log position minus follower log position, in one number. Leaderless systems have no log and no single reference point, so staleness is genuinely harder to quantify, there's no built in "this replica is 4 seconds behind" metric, because there's no ordering to be behind in.

What you can do in practice:
Measure divergence at read time: track how often quorum reads return conflicting versions, and how many stale replicas each read repairs. Rising mismatch rates mean growing entropy.
Track the repair machinery: hinted handoff queue depth (hints piling up = writes not reaching home replicas), anti entropy/Merkle repair cycle time (how long until a cold stale key is guaranteed swept).
Probabilistic bounds: research and some operators approach staleness statistically, given N/W/R, replication delay distributions, and request rates, estimate the probability a read misses the latest write (the "probabilistically bounded staleness" line of work associated with Bailis et al.). Treat the numbers as expectations, not guarantees.
End to end canaries: write a known value, read it through the normal quorum path from elsewhere, measure the freshness window directly. Crude, honest, effective.

The operational takeaway: in leaderless systems, eventual consistency ships with no built in eventuality clock, if staleness matters to your product, you must build the measurement yourself.

The workflow (copy this).

When you design or evaluate a quorum configuration, run this exact sequence:
Fix N from durability needs. How many simultaneous node/AZ losses must the data survive? N = 3 across failure domains is the standard answer; N = 5 for the paranoid or geo spread. becomes Verify: losing your worst case failure domain still leaves ≥ max(W, R) replicas reachable.
Write down the workload shape. Read heavy or write heavy? What are acceptable p99s for each? becomes Verify: you can state the read:write ratio within an order of magnitude.
Choose W and R against the table above. Start from W = R = majority (e.g., 2/2 for N = 3); move the dial only for a stated reason. Decide explicitly whether W + R N is required, and write the decision down. becomes Verify: W + R compared to N appears in your design doc as a deliberate line, not an accident of defaults.
Choose strict vs sloppy. If writes must survive home replica partitions, take sloppy + hinted handoff and document that reads may miss "successful" writes until handoff completes. Otherwise take strict. becomes Verify: your runbook mentions hint queue depth as a health signal if sloppy.
Choose the versioning scheme deliberately. LWW only if losing concurrent writes to the same key is genuinely acceptable (immutable/append style keys, or single writer per key by construction). Otherwise version vectors + application merge. becomes Verify: for your hottest key, describe what happens when two clients write it in the same millisecond, if the answer is "one write vanishes silently" and that's not fine, change the scheme.
Hunt for linearizability requirements hiding in the design. Uniqueness constraints, locks, leader election, "exactly one," compare and set, account balances that must never double spend. Any hit means this data does not belong in the quorum store, route it to a consensus system (etcd/ZooKeeper, rungs 6 10). becomes Verify: grep the requirements for "unique," "only one," "lock," "at most once."
Instrument staleness before launch. Version mismatch rate on reads, read repair count, hint queue depth, anti entropy cycle time, plus one end to end freshness canary. becomes Verify: a dashboard exists and you've seen it move during a test partition.

Produce the artifact.

Build a one page N/W/R decision memo for a concrete (real or invented) service, for example, a shopping cart store or a device telemetry store on a Cassandra/Riak style database. It must contain:
The chosen N, W, R with one sentence of justification each, and the explicit statement "W + R =, N =, therefore overlap does/does not hold."
A failure table: for 0, 1, and 2 simultaneous node failures, state whether reads and writes still succeed.
Strict or sloppy, with the sentence that names what you gave up.
The versioning scheme, plus a two line trace of what happens when two concurrent writes hit the same key.
One requirement from the service that you refused to put in the quorum store because it needs linearizability, and where it goes instead.
Three staleness metrics you will alert on.

If you can fill all six sections without hedging, you own this rung. Keep the memo, rung 10 will have you check it against how Cassandra and Dynamo actually shipped.

Pitfalls.
Treating W as "the write goes to W nodes." It goes to all N; W is when you stop waiting. Consequence: writes that report failure may still exist on some replicas and later resurface via repair.
Believing W + R N becomes linearizable. The lesson's core correction. Overlap ≠ ordering. LWW concurrency, partial writes, and read repair races each break it independently.
Running sloppy quorums while reasoning as if they were strict. During partitions, your W acks may come from zero home replicas. If a design review says "quorum read, so we'll see it," ask "strict or sloppy?" first.
LWW as an unexamined default. Last write wins is a data loss policy with good marketing. It's fine for genuinely immutable or single writer keys; for anything else, concurrent writes silently vanish, and clock skew picks the victim.
Confusing N with cluster size. Each key has N home replicas selected from the cluster; quorum math is per key, over those N.
Relying on read repair alone for convergence. Cold keys never get read, so they never get repaired, without anti entropy, a stale replica can hold a cold key's only surviving old copy forever.
Assuming staleness is bounded because the system is "eventually consistent." Eventual consistency carries no clock. Unmeasured, "eventual" can be arbitrarily long, instrument it.
Cranking W and R both to N "for safety." Now any single slow or dead replica blocks everything, and you've bought availability collapse without gaining linearizability. If you need that much safety, you needed consensus, not bigger quorums.

Terms used.
N (replication factor), number of replicas holding each key.
W (write quorum), acks required before a write is reported successful.
R (read quorum), responses required before a read returns.
Quorum condition, W + R N; forces read and write sets to intersect.
Coordinator, the node (or client library) that fans a request out to the N replicas and counts acks.
Read repair, writing the newest version back to stale replicas discovered during a read.
Anti entropy, background pairwise replica synchronization, typically Merkle tree driven.
Merkle tree, hash tree over key ranges letting two replicas find differences without exchanging full contents.
Strict quorum, W/R counted only from the key's N home replicas.
Sloppy quorum, W/R counted from any reachable nodes during a partition.
Hinted handoff, a stand in node forwarding writes to the proper home replica once it's reachable.
Last write wins (LWW), conflict "resolution" by highest timestamp; discards concurrent siblings.
Version vector, per key vector of per node counters distinguishing concurrent from causally ordered writes (rung 4).
Linearizability, the guarantee that operations appear to execute atomically in a single real time order, as if on one copy; quorums alone do not provide it.
Staleness, the gap between what a replica returns and the newest acknowledged write.

Going deeper.
Kleppmann, DDIA ch. 5, "Leaderless Replication" section, the canonical treatment of N/W/R, read repair, anti entropy, sloppy quorums, and "Limitations of Quorum Consistency." This lesson is largely that section, slowed down.
Kleppmann, DDIA ch. 9, "Linearizability", the precise definition, and the explicit argument for why Dynamo style quorums fail it (including the read repair race diagram).
DeCandia et al., "Dynamo: Amazon's Highly Available Key value Store" (SOSP 2007), the primary source for sloppy quorums, hinted handoff, Merkle tree anti entropy, and vector clocks in production.
Bailis et al., "Probabilistically Bounded Staleness", the quantitative approach to "how stale is eventually consistent, really."
Cassandra documentation on consistency levels, see how ONE/QUORUM/ALL and LOCAL QUORUM map exactly onto the R/W dial, per query.
Next rungs: this lesson ends at "quorums can't give you ordering." L06 L08 build the machine that can, majority intersection reappears as the safety core of Raft and Paxos, now combined with terms/ballots to get one agreed order.

Check yourself.
State the quorum condition and, in one sentence, the pigeonhole argument for why it usually yields the latest value on reads.
Your N = 3 system runs W = 1, R = 1. A user writes their profile and immediately re reads it, and sees the old value. Is the system malfunctioning? What would you change if this matters, and what does it cost?
Explain the difference between strict and sloppy quorums, and describe the exact window in which a sloppy quorum system can lose the overlap guarantee despite W + R N.
Give the three independent reasons a strict quorum system with W + R N still fails linearizability.
Why is read repair insufficient on its own for convergence, and what mechanism plugs the gap?

Answers
W + R N: a write is acked by some set of W replicas, a read waits for some set of R replicas; since W + R exceeds the total N, the two sets cannot be disjoint, so at least one replica in the read set holds the newest acked write, and version comparison surfaces it.
Not malfunctioning, W = 1, R = 1 gives W + R = 2 ≤ 3, so there's no overlap guarantee and stale reads are expected behavior. If read your writes matters, raise the thresholds (e.g., W = 2, R = 2), accepting higher latency and lower availability (one down node no longer invisible to both paths), or handle it at the application layer with session guarantees (rung 3).
Strict quorums count W/R only among the key's N home replicas; sloppy quorums accept any reachable nodes as stand ins during a partition, with hinted handoff forwarding the writes home later. The dangerous window is between a sloppy write's acceptance on stand in nodes and the completion of hinted handoff: the write's W nodes and a reader's R home replicas can be completely disjoint, so a successful quorum read can miss a successful quorum write.
(a) Concurrent writes resolved by last write wins: timestamps pick a winner (skewed clocks can pick the earlier started write) and the loser is silently discarded despite being acknowledged. (b) Partial write success with no rollback: a write landing on fewer than W replicas isn't undone, so it's visible to some readers and not others, and may be resurrected by repair after being reported as failed. (c) Read repair races: while a value propagates, one reader's quorum can include a fresh node and a later reader's quorum only stale nodes, so the newer value appears and then "un appears," violating real time ordering.
Read repair only triggers on reads, so keys that are rarely read are never repaired and can stay stale indefinitely, risky if the remaining fresh copies are then lost. Anti entropy plugs the gap: a background process that pairwise compares replicas (efficiently, via Merkle trees) and copies missing or newer values regardless of read traffic.

TL;DR.
Leaderless quorum systems are defined by three numbers: N replicas per key, W acks to call a write successful, R responses to trust a read.
W + R N forces the read set and write set to share a node, a pigeonhole overlap argument, nothing more.
Writes are sent to all N replicas; W is when you stop waiting, so even "failed" writes can exist on some replicas.
The W/R dial trades read latency vs write latency vs fault tolerance; W + R ≤ N (e.g., 1/1) is a legal choice that knowingly gives up overlap for speed.
Stale replicas heal two ways: read repair (on demand, misses cold keys) and anti entropy (background Merkle tree sweeps).
Sloppy quorums + hinted handoff keep writes available during partitions, but until handoff completes, W + R N no longer implies overlap.
Even strict quorums are not linearizable: LWW silently drops concurrent writes, partial writes have no rollback, and read repair races make values appear then disappear.
Overlap is a per operation freshness property; linearizability is a cross operation ordering property, ordering requires consensus (next three rungs).
Anything needing "exactly one" (locks, uniqueness, leader election) does not belong in a quorum store.
Eventual consistency ships without a clock: measure staleness yourself (mismatch rates, hint queues, repair cycle times, freshness canaries).


Part 10. Raft Elections.

Raft Leader Election.
How a cluster with no boss elects exactly one, using numbered terms, randomized timeouts, and the fact that any two majorities must overlap.

Tier: 6/10 Raft: The Election Lesson handle:

Intuition.

Everything on the previous rungs had a hidden dependency we never resolved. Single leader replication (rung 2) assumed someone picks the leader, and failover, the process of picking a new one, was exactly where things went wrong: two nodes both believing they're primary, lost writes, split brain. Quorums (rung 5) let us dodge the leader entirely, but we paid for it with concurrent write conflicts and non linearizable reads. What we actually want is the best of both: one node deciding the order of writes (so there are no conflicts), chosen and re chosen automatically and safely when nodes crash.

That is the consensus problem: get a group of machines to agree on a single value, or a single sequence of values, even while some of them crash, restart, or get cut off by the network. "Who is the leader right now?" is itself a consensus question, and it's the one Raft answers first.

Raft's core metaphor, and the handle for this rung: a term is a numbered reign; at most one king per term, and everyone ignores letters stamped with an old reign. Time in a Raft cluster is divided into terms, reign number 1, reign number 2, reign number 3. Each term has at most one leader. If a king goes silent, the nobles don't fight a civil war with two simultaneous kings; someone declares a new, higher numbered reign and stands for election in it. Every message carries its term number, and the rule that keeps the kingdom sane is brutally simple: any message stamped with an old term is refused, and any node that sees a newer term immediately submits to it, including a deposed king who was ruling in blissful ignorance behind a network partition.

Why does this produce at most one leader per term? Because winning requires votes from a majority of the cluster, each node votes at most once per term, and any two majorities of the same set must share at least a node. Two candidates can't both assemble a majority in the same term, because the shared voter only voted for one of them. This is the same overlap argument you learned for quorums in rung 5 (W + R N means the sets intersect), Raft applies it to ballots instead of reads and writes.

The last piece is timing. If every follower noticed a dead leader at the same instant, they'd all stand for election simultaneously, split the vote, and repeat forever. Raft breaks the symmetry with randomness: each node waits a slightly different random amount of time before declaring candidacy. Usually one node's timer fires first, it wins before anyone else even wakes up, and the election is over in a single round trip.

What's actually happening.

The consensus problem, stated properly.

You have N servers (Raft is typically described with N = 5, tolerating 2 failures). You want them to behave, from the outside, like a single reliable machine. Servers may crash and recover; the network may delay, drop, or reorder messages; messages may take arbitrarily long. The one thing Raft assumes you don't have is Byzantine behavior, no lying or corrupted nodes, just crashed or slow ones.

Raft (from Ongaro & Ousterhout's paper "In Search of an Understandable Consensus Algorithm") deliberately decomposes the problem into three subproblems:
Leader election, choose one node to be in charge (this lesson).
Log replication, the leader accepts commands and replicates them to everyone (rung 7).
Safety, invariants ensuring elected leaders never overwrite committed history (mostly rung 7, but the term machinery here is where safety starts).

This decomposition is Raft's whole pitch. Paxos (rung 8) solves the same problem with the same majority overlap core, but its decomposition is famously harder to hold in your head. Raft chose understandability as a first class design goal.

Server states: follower, candidate, leader.

At any moment, every Raft server is in exactly one of three states:
Follower. Passive. Responds to requests from leaders and candidates; issues no requests of its own. Every server starts here.
Candidate. A follower that stopped hearing from a leader, gave up waiting, and is now asking for votes.
Leader. Won an election. Handles all client requests, and continuously broadcasts heartbeats to assert it's alive.

The entire Raft election protocol is this one state machine, and note that every state has an arrow back to Follower triggered by seeing a higher term.

Terms: a logical clock for reigns.

Time is divided into terms, numbered with consecutive integers. Each term begins with an election. If a candidate wins, it serves as leader for the rest of that term. If the vote splits and nobody wins, the term simply ends with no leader, and a new term (with a new election) begins shortly after. So every term has at most one leader, possibly zero.

Terms function as a logical clock (you don't need Lamport's general formulation here, just the idea that a counter can order events when wall clocks can't be trusted):
Every server persists its currentTerm, crucially, to stable storage, so it survives a crash and restart.
Every RPC carries the sender's term. Both requests and responses.
If a server receives any message with a term higher than its own, it updates currentTerm to that value and, if it was a candidate or leader, immediately reverts to follower. The reign it was living in is over; it just found out late.
If a server receives a request with a term lower than its own, it rejects it. That's the stale letter from the old reign, and it goes in the bin.

This pair of rules is doing enormous work. Consider a leader that gets partitioned away from the cluster. The other side elects a new leader in term 5 while the old leader still believes it rules term 4. When the partition heals, the very first message the old leader receives from anyone in term 5, or the first rejection stamped "term 5" in response to its own messages, forces it to step down. And in the meantime, while still deluded, every request it sent was stamped "term 4" and got rejected by every node that had moved on. A stale leader is not dangerous in Raft because nobody listens to it: it can talk, but its letters carry the old seal.
Common misconception: "The election timeout detects that the leader has crashed." No, it detects that the leader is unreachable or silent from this follower's point of view. A perfectly healthy leader on the other side of a network partition, or one stalled in a long GC pause, triggers elections just the same. Raft never distinguishes a dead node from a slow or partitioned one (no failure detector can, in an asynchronous network), and it doesn't need to: the term mechanism guarantees that whichever leader ends up with the newer term wins, and the other steps down. There can transiently be two nodes that think they're leader, but never two in the same term, and the older term one can't get anything done. Why it also can't commit writes is rung 7's story.

Heartbeats and the election timeout.

A leader asserts its authority by sending periodic heartbeats to every follower, in Raft these are AppendEntries RPCs carrying no log entries (the same RPC does log replication in rung 7; empty ones are pure "I'm alive"). Heartbeats go out on a short fixed interval.

Each follower runs an election timeout: a timer, reset every time the follower hears from the current leader (or grants a vote to a candidate). If the timeout expires with no contact, the follower concludes the reign has ended and starts an election. The paper suggests election timeouts randomly chosen from a range like 150, 300 ms, with heartbeats sent much more frequently than that; the safe operating regime is:

Heartbeats must arrive many times per timeout window (or healthy leaders get deposed constantly), and timeouts must be far shorter than the mean time between server failures (or the cluster spends its life electing).

The election itself: RequestVote.

When a follower's election timeout fires, it:
Increments currentTerm (declaring a new reign).
Transitions to candidate.
Votes for itself.
Sends RequestVote RPCs in parallel to every other server.
Restarts its election timer.

Each receiving server applies the voting rule:
If the candidate's term is older than mine becomes reject.
If I have already voted for someone else in this term becomes reject. One ballot per term, and votedFor is persisted to stable storage, so a server that votes, crashes, and restarts cannot be tricked into voting twice in the same term. (Without persistence, a crash and reboot could mint the double vote that lets two leaders win one term.)
Otherwise becomes grant the vote, record votedFor, reset my election timeout.

(There is one more condition, the voter compares the candidate's log with its own and refuses candidates with less up to date logs. That election restriction is what makes elections safe for committed data, and it belongs to rung 7. For this rung, take on faith that a vote can also be refused on log freshness grounds.)

The candidacy resolves one of three ways:
It wins: votes from a majority of the full cluster (counting its own). It becomes leader and immediately blasts heartbeats to everyone, establishing authority and stopping further timeouts from firing.
Another leader emerges: the candidate receives a heartbeat/AppendEntries from a node claiming leadership with a term ≥ its own. It concedes and reverts to follower. (If the claimed term were smaller, it would reject the RPC and stay a candidate, old reign, bin.)
Nobody wins (split vote): votes scatter, no majority forms, and the candidate's election timer fires again. It bumps the term once more and re runs the election.

One timeout fires, one round trip of votes, heartbeats lock it in, and the old leader is neutralized the moment it hears the new term.

Why at most one leader per term: the majority overlap argument.

Suppose candidates X and Y both win term 7. X gathered votes from a majority Mx; Y from a majority My. In a cluster of N nodes, any two majorities satisfy Mx + My N, so Mx ∩ My is non empty, some server S voted for both. But S persists votedFor and grants at most one vote per term. Contradiction. Therefore at most one leader per term, with no clocks, no coordinator, no configuration, pure counting.

This is also why Raft clusters use odd sizes and why availability is quantized: a 5 node cluster needs 3 votes, so it survives 2 failures; a 4 node cluster also needs 3 votes and also survives only 2 failures, while adding a fourth machine to fail. If a majority of nodes are down or unreachable, no election can succeed and the cluster stops accepting writes, Raft explicitly chooses consistency over availability under partition.

Split votes and randomized timeouts.

The failure mode the design must handle: leader dies, several followers time out at nearly the same moment, all become candidates in the same new term, and each grabs a couple of votes, no majority. Everyone times out and tries again. If timeouts were identical, this could repeat indefinitely (this is the liveness problem that the FLP result, coming in rung 8, says no deterministic asynchronous protocol can fully escape).

Raft's fix is almost embarrassingly simple: each server picks its election timeout uniformly at random from an interval, fresh each time. With spread out timeouts, in most rounds a single server times out first, wins before rivals awaken, and its heartbeats reset everyone else's timers. Even when a split vote does occur, the next round's fresh random draws make a repeat collision less likely, so repeated splits die out quickly in practice. The paper reports this approach elects leaders rapidly and considers it a major understandability win over ranking based schemes, which they found subtly fragile. Randomness for liveness, counting for safety, keep those two roles separate in your head.
Common misconception: "Higher term = better leader / more up to date data." A term number is not a fitness score. A flaky node with a twitchy network link can time out repeatedly and inflate its term far beyond the cluster's, while holding a hopelessly stale log. The term mechanism only guarantees uniqueness within a term and deposition of the old; it says nothing by itself about the winner having the right data. What stops the stale but high term node from winning is the election restriction (voters refuse candidates with older logs, rung 7). What a wandering high term can do is disrupt: a partitioned node returns with term 47 and forces a perfectly good leader in term 9 to step down and re elect. That disruption is real; production Raft implementations soften it with mechanisms like Pre Vote (a candidate first checks it could plausibly win before incrementing its term), described in Ongaro's thesis and adopted by real systems such as etcd.

The workflow (copy this).

When you need to reason about a Raft election scenario, an interview whiteboard, an incident review, a design doc, walk it with this checklist:
Write down the cluster size N and the majority size (⌊N/2⌋ + 1). Every question about "can X get elected / can the cluster make progress" reduces to whether a majority is reachable. becomes verify: 5 nodes becomes 3; 4 nodes becomes 3; 3 nodes becomes 2.
Track each node's currentTerm and votedFor as columns in a table. These are the only two pieces of persistent election state. Advance them event by event.
For every message, stamp the term and apply the two rules mechanically: receiver's term higher becomes sender's request rejected (and the response's term forces the sender to step down); message's term higher becomes receiver adopts it and reverts to follower. Never reason about "who is really the leader", only about terms and majorities.
For every candidacy, list who can still vote in that term. A node that already voted (or already advanced past that term) is unavailable as a voter. Count: majority or not?
For liveness questions, ask "whose timeout plausibly fires first, and can its RequestVotes reach a majority?" Partitions turn this into a graph reachability check: a candidate in a minority partition can never win; a candidate in a majority partition eventually will.
For any "two leaders?!" scare, check the terms. Two simultaneous self believed leaders in different terms is normal and harmless during transitions; two in the same term means someone violated persistence of votedFor or miscounted a majority, an implementation bug, not a protocol behavior.

This mechanical style, terms and vote tables, never intuition about "who's in charge", is exactly how the Raft paper's safety argument works, and it scales to every gnarly scenario.

Produce the artifact.

Run one full election trace by hand, on paper or in a text file. Setup: five servers S1, S5, all followers in term 3, S3 the leader of term 3. Trace this exact scenario, maintaining a table of (state, currentTerm, votedFor) per server at each step:
S3 is partitioned away from S1, S2, S4, S5 (it keeps running).
S5's election timeout fires first. Show its transition, term bump, self vote, and RequestVotes.
S1 and S2 grant votes; S4's messages are delayed. Does S5 win? With whose votes, and what's the count?
S5 begins heartbeats. Show what happens to S4's pending timeout when a heartbeat arrives.
The partition heals. S3 (still leader, term 3) sends a heartbeat to S1. Write the exact exchange, term stamps included, and S3's resulting state change.
Extension: rewind to step 2 and have S5 and S2 time out simultaneously. Play out the split vote (who can vote for whom, given one vote per term?), then the re election in the next term.

You're done when your table never shows two leaders in the same term at any row, and when you can point at the specific rule (stale term rejection, one vote per term, higher term step down) justifying every single transition. Keep this trace, rung 7 extends the same scenario with log entries.

Pitfalls.
Confusing "no leader visible to me" with "no leader exists." A follower behind a partition will start elections against a healthy cluster. It will lose (can't reach a majority), but its term keeps climbing. Design consequence: rejoining nodes can disrupt a stable leader, hence Pre Vote in production systems.
Forgetting that currentTerm and votedFor must be persisted before responding. An implementation that acks a vote before fsync ing votedFor can crash, restart amnesiac, and vote again in the same term, breaking the one leader per term proof. This is a classic real world Raft implementation bug.
Thinking heartbeat interval and election timeout are independent knobs. Set the election timeout too close to the heartbeat interval (or run on a network whose delays approach the timeout) and you get spurious elections under load; set it very long and failover takes that long. The constraint is broadcastTime electionTimeout MTBF, and violating the left inequality manifests as mysterious leadership churn during traffic spikes or GC pauses.
Even sized clusters. 4 nodes tolerate the same number of failures as 3 (one, wait, check yourself: majority of 4 is 3, so it tolerates 1 failure; majority of 3 is 2, also 1 failure) while adding a node that can fail and a vote that can split. Use odd N.
Believing a deposed leader can corrupt data during the overlap window. Two self believed leaders in different terms can coexist briefly, but the old one's requests are stamped with the old term and rejected everywhere that matters. (The full argument for why it can't commit writes needs the log machinery, rung 7.)
Treating elections as rare, exotic events. Any GC pause, VM migration, or network blip longer than the election timeout triggers one. Healthy clusters hold elections routinely; monitoring term numbers over time is a first class health signal in real deployments.

Terms used.
Consensus, getting a set of unreliable machines to agree on a value or sequence despite crashes and network faults.
Term, Raft's numbered epoch; begins with an election, has at most one leader, orders events like a logical clock.
Follower / Candidate / Leader, the three server states; passive, campaigning, ruling.
RequestVote RPC, the message a candidate sends to ask for a ballot in its term.
AppendEntries RPC, the leader's message for replicating log entries; sent empty, it is the heartbeat.
Heartbeat, an empty AppendEntries asserting the leader is alive, resetting follower timeouts.
Election timeout, randomized per node timer; expiry with no leader contact triggers candidacy.
Split vote, an election round where no candidate reaches a majority; resolved by re election in a higher term with fresh random timeouts.
Majority (quorum), ⌊N/2⌋ + 1 servers; any two majorities intersect, which is the entire safety basis.
votedFor, the persisted record of this server's single ballot in the current term.
Stale term rejection, refusing any request stamped with a term lower than one's own.
Step down rule, any leader or candidate that observes a higher term reverts to follower immediately.
Split brain, two nodes simultaneously acting as leader with effect; Raft prevents the harmful version by making old term leaders powerless.
Pre Vote, a production refinement where a would be candidate polls whether it could win before incrementing its term, preventing disruptive elections from rejoining nodes.

Going deeper.
Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm" (2014), read §5.1, 5.2 for exactly this lesson's material, plus Figure 2, which is the whole protocol on one page. Genuinely one of the most readable systems papers ever written.
Diego Ongaro's PhD thesis, "Consensus: Bridging Theory and Practice", expands the paper; the Pre Vote discussion and the timing/availability analysis live here.
The Raft visualization at raft.github.io and the "Secret Lives of Data" interactive walkthrough, watching randomized timeouts race and split votes resolve does more for intuition than any prose.
Kleppmann, DDIA ch. 9, situates leader election inside the broader consensus/total order broadcast picture and connects it to what rungs 8, 9 cover.
etcd's raft package documentation, a production grade implementation's notes on what the paper leaves out (Pre Vote, leader lease reads, learner nodes); a preview of rung 10.

Check yourself.
Why can two candidates never both win the same term? Name every rule the argument depends on.
A leader for term 6 is partitioned away for ten minutes while the rest of the cluster elects a new leader in term 7 and keeps working. The partition heals. Walk through, message by message, how the old leader is neutralized, and why nothing it did during the partition harmed the cluster.
What problem do randomized election timeouts solve, and why doesn't Raft need randomness for safety, only for liveness?
Which two pieces of election state must survive a crash, and what specifically breaks if each one is lost on restart?
Your 5 node cluster shows term numbers climbing steadily all afternoon while the same node remains leader. What is happening, and what production mechanism addresses it?

Answers
Winning requires votes from a majority of the cluster; each server grants at most one vote per term (votedFor, persisted to stable storage); and any two majorities of N servers must share at least one server. That shared server voted for at most one of the two candidates, so at most one can have reached a majority. Depends on: majority vote requirement, one vote per term, persistence of votedFor, and the pigeonhole overlap of majorities.
During the partition, every request the old leader sends is stamped term 6; every node that participated in term 7 rejects it (stale term rejection), so it accomplishes nothing that counts. After healing, the first message it receives carrying term 7, a heartbeat from the new leader, or a rejection response stamped term 7 to one of its own RPCs, causes it to set currentTerm = 7 and revert to follower (step down rule). Nothing was harmed because a leader that can't get its messages accepted by a majority can't commit anything.
Randomized timeouts solve the split vote livelock: if all followers timed out identically, they'd repeatedly become simultaneous candidates and divide the vote forever. Random draws make one node usually fire first and win alone. Safety never depends on this, even with simultaneous candidates and endless split votes, the majority + one vote per term rules still guarantee at most one leader per term. Randomness only ensures the protocol eventually finishes, not that it's correct.
currentTerm and votedFor. Lose votedFor and a restarted server can vote twice in one term, allowing two majorities and two leaders in the same term. Lose currentTerm and a restarted server could regress to an older term, accept stale term messages it should reject, or reuse a term number in ways that break the one reign per number invariant.
Some node (likely flaky or behind an intermittent partition) keeps timing out, incrementing its term, and starting doomed elections; each attempt forces a term bump across the cluster (and can transiently depose a healthy leader). The production fix is Pre Vote: a node first asks whether a majority would plausibly vote for it before actually incrementing its term and campaigning.

TL;DR.
Consensus = many unreliable machines agreeing on one value/sequence; "who leads?" is the first instance Raft solves.
Raft decomposes into leader election + log replication + safety; this rung is election.
Three states: follower (passive), candidate (campaigning), leader (heartbeating). All start as followers.
Time = numbered terms; each term has at most one leader, possibly zero (split vote).
Every message carries a term: lower term requests are rejected; seeing a higher term forces anyone, including a leader, down to follower.
Election: timeout fires becomes increment term, vote for self, RequestVote to all becomes majority wins becomes heartbeats suppress further elections.
At most one leader per term because any two majorities overlap and each node casts one persisted vote per term.
Randomized election timeouts break split vote symmetry, randomness buys liveness; counting majorities buys safety.
currentTerm and votedFor must be persisted before responding, or the one leader proof collapses on crash restart.
A stale leader isn't dangerous, it's ignored; term numbers, not wall clocks, decide who's in charge.


Part 11. Raft Log Replication.

L07, Raft Log Replication, Commitment, and Membership.
How a Raft leader forces every follower's log to mirror its own, what "committed" really means, why the commit rule has a subtle term restriction, and how to change the cluster itself without splitting it in two.

Tier: 7/10 Raft: The Log Lesson handle:

Intuition.

Rung 6 got you a king: one leader per term, elected by a majority, keeping its reign alive with heartbeats. But a king who can't issue decrees is useless. This rung is about the decrees.

The mental model: the cluster's entire purpose is to agree on one sequence of commands, a log. Every server keeps a copy of this log and feeds it, in order, into a deterministic state machine (a key value store, a lock table, whatever the application is). If every server applies the same commands in the same order to the same starting state, every server ends up in the same state. That's state machine replication, and it's the whole game. Consensus on a log is consensus on the state.

Raft's move is to make this brutally simple by declaring: the leader's log is the truth, and the leader is its only author. Followers never negotiate, never merge, never contribute entries of their own. The leader appends; followers converge to match the leader, deleting their own conflicting entries if necessary. All the cleverness in this lesson exists to answer two questions that fall out of that dictatorship:
When is an entry safe to apply? ("Committed", the leader can't just apply its own writes immediately, because it might die and be replaced by someone who never saw them.)
How do we make sure the next king honors the old king's committed decrees? (Leaders change; committed entries must survive every change, forever.)

The handle for this rung: the log is the truth and the leader is its only author; commit means "a majority has written this sentence down." Hold onto that, and one refinement we'll earn the hard way, a majority having written it down is necessary but, for old term entries, not quite sufficient.

What's actually happening.

The log's anatomy.

Each log entry holds three things: a command for the state machine, the index (its position, 1 based), and the term in which the leader created it. The (index, term) pair is the entry's identity. Two entries at the same index with the same term are guaranteed to be the same entry, that's not an assumption, it's a property the protocol enforces, and it's load bearing for everything below.

AppendEntries: one RPC to rule the log.

The leader drives all replication through a single RPC, AppendEntries, which doubles as the heartbeat (an AppendEntries with zero entries is a heartbeat, same consistency machinery, no payload). When a client sends a command:
The leader appends the entry to its own log (uncommitted).
It sends AppendEntries to every follower in parallel, carrying the new entry (or a batch).
When a majority of servers (counting itself) have the entry in their logs, the leader marks it committed, applies it to its own state machine, and replies to the client.
Followers learn the commit point piggybacked on later AppendEntries/heartbeats (a field called leaderCommit) and apply entries up to it.

Note the asymmetry: replication is eager and parallel; learning about commitment is lazy and piggybacked. Followers might apply an entry noticeably later than the leader did. That's fine, commitment is a global fact the moment the majority holds the entry; when each server notices is a local detail.

An entry is committed the moment a majority stores it, the leader answers the client then, and followers apply it later when the commit index reaches them via piggyback.

The consistency check: how followers are forced to match.

Here's the mechanism that makes "the leader's log is the truth" enforceable. Every AppendEntries carries two extra fields: prevLogIndex and prevLogTerm, the index and term of the entry immediately before the new ones. The follower checks: do I have an entry at prevLogIndex with exactly prevLogTerm?
Yes becomes append the new entries (deleting any conflicting entries at or after that point that disagree in term) and reply success.
No becomes reply failure. Don't append anything.

On failure, the leader decrements its per follower nextIndex pointer and retries, sending an earlier prevLogIndex each time, walking backward until it finds the point where the two logs agree. From there it ships everything after, overwriting the follower's divergent tail. (Implementations optimize the walk back, the follower can hint the conflicting term and its first index so the leader can skip a whole term per round trip, but the naive one step version is already correct.)

This check is an induction. The base case: empty logs trivially match. The inductive step: if the follower's log matched the leader's up through prevLogIndex, and it now appends the same entries the leader has after that point, it matches through the new end too. Run that induction over the whole history and you get the Log Matching property:
If two logs contain an entry with the same index and term, then the logs are identical in all entries up through that index.

That's a remarkably strong statement from such a cheap check. It means a single (index, term) pair acts as a fingerprint of an entire log prefix. Raft leans on this constantly, it's why the election restriction below can compare whole logs by looking at just the last entry.

Why can followers' logs disagree with the leader's at all? Leader crashes. A leader might append entries locally, replicate them to some followers, and die. Its successor never saw those entries. Followers holding them now have garbage tails, uncommitted leftovers from a dead reign, and the consistency check systematically erases them. The critical safety point: only uncommitted entries can ever be overwritten. Committed entries live on a majority, and, next section, the election rules guarantee every future leader already has them.

The election restriction: not just any winner.

Rung 6's election rules (one vote per term, majority wins) guarantee at most one leader per term, but they'd happily elect a server whose log is missing committed entries. Since leaders never remove their own entries and force everyone else to match, electing a stale logged leader would un commit committed data, the one unforgivable sin.

Raft's fix lives in RequestVote: a voter rejects any candidate whose log is less up to date than its own. "Up to date" is a two level comparison on the last entry:

Later last term wins; on a tie, longer log wins, a candidate must be at least as up to date as each voter it convinces.

Why this suffices: a committed entry is stored on a majority. A candidate needs votes from a majority. Any two majorities intersect (rung 6's one theorem, again), so at least one voter holds the committed entry. That voter's log contains it, and by Log Matching, everything before it. If the candidate wins that voter's vote, the candidate's log is at least as up to date, which (with the current term commit rule below) means it contains the entry too. This is the Leader Completeness property: if an entry is committed in some term, it appears in the log of every leader of every later term. Committed data is never lost, ever, without any explicit "transfer the committed data to the new leader" step, the election itself filters for it.

Notice what Raft did NOT do: it did not pick the server with the most up to date log, and there's no mechanism for a new leader to fetch entries it's missing (unlike, say, Multi Paxos variants where a new leader reconciles state from acceptors). Raft only guarantees the winner is sufficiently up to date, and data only ever flows leader becomes follower. That one directionality is a deliberate simplification, it's a big part of why Raft is easier to reason about than Paxos.

The commit rule's fine print: counting only current term replicas.

Here's the subtlest thing in the Raft paper, the famous Figure 8 scenario. You'd think the commit rule is simply "an entry replicated on a majority is committed." Almost. That rule is unsafe when the entry is from a previous term.

The scenario, with five servers S1, S5:
Term 2: S1 is leader. It appends an entry at index 2 (term 2) and replicates it to S2 only, then crashes. The entry sits on S1, S2.
Term 3: S5 wins an election with votes from S3, S4, and itself (none of whom have the index 2 entry, so the election restriction doesn't block it). S5 appends its own entry at index 2 (term 3) locally, then crashes before replicating it anywhere.
Term 4: S1 comes back and wins the election (its log, last entry term 2, beats S2, S3, S4's, and it doesn't need S5's vote). S1 continues replicating its old index 2/term 2 entry and gets it onto S3. The term 2 entry is now on a majority: S1, S2, S3. Is it committed?
If S1 said yes and applied it, then crashed, S5 could still win term 5 (its last entry has term 3, which beats last term 2 logs; it collects votes from S2, S3, S4). S5 would then propagate its index 2/term 3 entry, overwriting the term 2 entry on everyone. An "applied" entry just vanished from the log. Catastrophe.

The problem: majority replication of an old term entry doesn't prevent a server with a newer term conflicting entry from winning an election, because the election restriction compares terms first, and the old entry's term loses that comparison even from a majority of logs.

Raft's fix is minimal and slightly counterintuitive: a leader only ever counts replicas to determine commitment for entries of its own current term. In step 3/4 above, S1 (leader of term 4) may not declare the term 2 entry committed no matter how many servers hold it. Instead, S1 commits it indirectly: it appends a new entry of term 4, and when that reaches a majority, everything before it, including the term 2 entry, becomes committed at once (Log Matching guarantees the prefix travels with it). And now it's genuinely safe: a majority holds an entry with term 4 at the tip, so no server with a term 3 log tip can outvote that majority anymore.

Replay the failure with the fix: if S1 crashes before getting a term 4 entry onto a majority, the term 2 entry was never declared committed, no client was answered, and S5 overwriting it destroys nothing that was promised. If S1 crashes after, S5 can no longer win, the majority's last log term is 4 and beats S5's 3. Both branches are safe. This is why real Raft implementations have every fresh leader immediately append a no op entry in its new term: it's the vehicle for committing all inherited entries promptly, without waiting for the next client write.
Common misconception: "An entry on a majority of servers is committed." No, presence on a majority and committed are different predicates. Committed means the leader of some term counted a majority of replicas for an entry of that same term (which then commits its whole prefix). The Figure 8 entry sat on a majority and was still legally overwritten. Corollary misconception: "the election picks the server with the most complete log." It picks a server whose log is at least as up to date as a majority's, which, with the current term commit rule, is enough to guarantee it holds every committed entry, but not every uncommitted one.

Log compaction: snapshots, in brief.

Logs grow forever; disks don't. Raft compacts with snapshots: each server independently serializes its state machine's current state at some applied index, records the last included index and term (needed to keep the consistency check working across the boundary), and discards the log up to that point. Snapshots only ever cover committed, applied entries, so nothing that could still change is thrown away. If a follower is so far behind (or freshly joined) that the entries it needs have been compacted away, the leader ships the whole snapshot via an InstallSnapshot RPC and resumes normal AppendEntries from there. Conceptually minor, operationally essential.

Membership changes: the cluster reconfiguring itself.

Everything above assumes a fixed set of servers. Real clusters need to grow, shrink, and replace machines. The naive approach, push a new configuration to every server and have each switch when it receives it, is broken, and it's worth seeing exactly why.

Suppose you grow a 3 server cluster S1, S2, S3 to 5 by adding S4, S5. During the transition, some servers still operate under C old (majority = 2 of 3) while others operate under C new (majority = 3 of 5). Now this can happen in the same term window: S1 and S2, still on C old, form a 2 of 3 majority and elect a leader; S3, S4, S5, on C new, form a 3 of 5 majority and elect a different leader. Two disjoint groups, each holding a legitimate majority by its own configuration's rules. Two leaders, two logs diverging, clients answered by both, split brain, manufactured entirely by the configuration change, no network partition required. The invariant that saved us everywhere else, any two majorities intersect, silently broke, because the two majorities were computed against different denominators.

Raft's original answer is joint consensus: transition through an intermediate configuration C old,new in which every decision, elections and commitment, requires a majority of C old and separately a majority of C new. The leader appends C old,new as a log entry (configurations are just log entries; servers adopt a configuration as soon as it's in their log, not waiting for commit); once C old,new is committed under joint rules, the leader appends C new; once C new commits, the change is done and old servers can shut down. At no instant can C old and C new each independently form a deciding majority, the joint phase always stands between them, and it demands both.

The simpler alternative, favored in Ongaro's dissertation and most modern implementations (etcd's Raft library among them): single server changes. Only add or remove one server at a time. The observation: any majority of the old config and any majority of the new config necessarily overlap when they differ by one member, so the disjoint majorities disaster is structurally impossible, no joint phase needed. Need to change three servers? Do three sequential single server changes, each committing before the next begins. Two practical companions: new servers usually join as non voting learners first, catching up on the log so a voting change doesn't stall commitment behind an empty replica; and a leader asked to remove itself keeps leading until C new commits, then steps down.

The workflow (copy this).

When you need to reason about a Raft log question, in an interview, a design review, or debugging an etcd incident, walk this sequence:
Draw the logs. Servers as rows, indexes as columns, term number in each cell. Every Raft argument becomes tractable as this picture; almost none are tractable without it. becomes verify: you can point at each server's last (index, term).
Locate the commit index. Find the highest entry that a leader counted onto a majority in that leader's own term. Everything at or before it is committed; everything after is provisional and legally erasable. becomes verify: for the entry you marked, name the term of the leader that committed it and confirm it equals the entry's term (or the entry precedes such an entry).
Run any proposed election through the restriction. For each candidate, compare (lastLogTerm, lastLogIndex) against each potential voter; check whether a majority can legally vote yes. becomes verify: every electable candidate's log contains your step 2 commit point.
Replay AppendEntries convergence for divergent followers. Walk nextIndex backward to the match point; everything after gets overwritten. becomes verify: only entries above the commit index got deleted.
For membership questions, compute majorities under each configuration in play and check for a possible disjoint pair. becomes verify: either a joint phase or a single server delta makes disjoint majorities impossible.

The same five steps are the code review checklist for anyone implementing or operating this stuff: where's the commit index, who can win, what gets overwritten, do the quorums overlap.

Produce the artifact.

Build the Figure 8 scenario with your own hands, it's the exam question for this entire rung. On paper or in a text file:
Draw five servers S1, S5, empty logs except index 1 = term 1 on everyone.
Execute the four step timeline from the "fine print" section above, redrawing the grid after each step. At step 3, mark the moment the term 2 entry reaches S1, S2, S3.
Branch A (broken rule): declare it committed, crash S1, elect S5 in term 5 (list the exact voters and check each vote against the election restriction), and overwrite index 2. Write one sentence naming the violated guarantee (Leader Completeness / state machine safety).
Branch B (real rule): S1 appends a term 4 no op at index 3, replicates it to S2 and S3, and only then commits index 2 and 3 together. Now attempt S5's term 5 election and show, voter by voter, why it fails.
Cap it with a three line summary: what the naive rule was, the exact interleaving that breaks it, the fix.

If you can produce this from memory a day later, you understand Raft commitment better than most working engineers. Optional extension: sketch the disjoint majorities diagram for a 3 becomes 5 membership change and show which servers form each phantom majority.

Pitfalls.
Applying before committing. The leader must not apply an entry (or answer the client) when it merely has the entry, or even when it's on a majority from an old term, only when the current term counting rule says committed. Figure 8 is the punishment.
Confusing "in the log" with "durable." Followers acknowledge AppendEntries after persisting; a follower's volatile buffer doesn't count. Raft's majority math assumes acked = fsynced (the paper's persistent state). Implementations that ack before persisting silently break the intersection argument after a power failure.
Thinking followers can "fill in" a new leader. Data flows one way. If an entry isn't in the new leader's log, it's gone, the guarantee is only that committed entries are always already there.
Treating heartbeats and replication as separate machinery. They're the same RPC. A heartbeat still carries prevLogIndex/prevLogTerm and leaderCommit, it detects divergence and advances followers' commit knowledge even when idle.
Forgetting that configuration entries take effect on append, not commit. A server uses the newest configuration in its log immediately. Getting this wrong in either direction breaks the joint consensus argument.
Client visible duplicates. Commit guarantees the log applies exactly once per server, but a client that times out and retries can get its command into the log twice. Real systems layer session IDs + sequence numbers on top; Raft alone doesn't give you exactly once semantics at the client boundary.
Assuming reads are free. A leader that serves reads from local state without confirming leadership can serve stale data after being silently deposed. (Full treatment belongs to rung 9's leases; just don't walk out of this rung thinking commitment solved reads.)

Terms used.
State machine replication, replicate a log of commands; apply deterministically in order; identical state everywhere.
AppendEntries, leader becomes follower RPC carrying new entries, the consistency check fields, and leaderCommit; empty payload = heartbeat.
prevLogIndex / prevLogTerm, identity of the entry just before the batch; the follower must hold exactly this entry or reject.
nextIndex / matchIndex, leader's per follower bookkeeping: next entry to send, highest entry known replicated.
Commit index, highest log index known committed; entries at or below are safe to apply and immortal.
Log Matching property, same (index, term) in two logs becomes identical logs up through that index.
Election restriction, voters refuse candidates with less up to date logs (last term, then last index).
Leader Completeness, every leader of every later term holds every entry committed in an earlier term.
Figure 8 / current term commit rule, a leader counts majorities only for its own term's entries; old term entries commit as prefix passengers.
Snapshot / InstallSnapshot, compact applied log prefix into a state image; ship it whole to hopelessly lagging followers.
Joint consensus (C old,new), transition config requiring majorities of both old and new sets for every decision.
Single server change, reconfigure one member at a time so consecutive configs' majorities always overlap.
Learner (non voting member), replica receiving the log without counting toward majorities, typically pre voting catch up.

Going deeper.
Ongaro & Ousterhout, In Search of an Understandable Consensus Algorithm (the Raft paper), sections 5.3, 5.4 are this lesson; Figure 8 is the diagram to internalize; section 6 covers membership, section 7 snapshots.
Diego Ongaro's PhD dissertation, Consensus: Bridging Theory and Practice, the fuller treatment: single server changes, the readable TLA+ spec, and a bug found in an earlier single server change formulation (a good humility lesson: even the simplification needed care).
Kleppmann, DDIA ch. 9, situates Raft style total order broadcast among the consistency models; read it to connect "committed log entry" to "linearizable operation."
The Raft visualization at raft.github.io and the "Raft Scope" interactive, step through elections and log repair; watching nextIndex walk backward once is worth pages of prose.
etcd's raft library documentation, the most read production Raft; note its choices: single server changes, learners, and pre vote.
Ahead: rung 8 rebuilds the same majority overlap safety core from Paxos's angle, after Figure 8, Paxos's "adopt the highest numbered accepted value" rule will look like a familiar friend in different clothes.

Check yourself.
A follower receives AppendEntries with prevLogIndex=10, prevLogTerm=5, but its own entry at index 10 has term 4. What does it do, what does the leader do next, and what property ensures this terminates with matched logs?
State the Log Matching property and explain in two sentences why the consistency check's induction makes it hold.
In the Figure 8 scenario, the term 2 entry at index 2 reaches servers S1, S2, S3, a majority, while S1 leads term 4. Why exactly is it still unsafe to commit, and what must happen before it becomes committed?
Why does electing a leader by "most votes from any majority, subject to the up to date check" guarantee no committed entry is ever lost? Name the two overlap arguments involved.
You switch a 3 node cluster directly to a 5 node configuration by broadcasting the new member list. Describe a concrete interleaving that produces two simultaneous leaders, and name both mechanisms Raft offers to prevent it.

Answers
The follower rejects the RPC (its entry at index 10 doesn't match term 5). The leader decrements nextIndex for that follower and retries with an earlier prevLogIndex, walking back until follower and leader agree at some index; from there it resends all subsequent entries, and the follower deletes its conflicting tail and appends the leader's. Termination is guaranteed because nextIndex only decreases toward index 0, where the logs trivially agree (empty prefix), so a match point always exists.
Log Matching: if two logs contain an entry with the same index and term, the logs are identical in all preceding entries. It holds by induction: a leader creates at most one entry per (index, term) and never modifies its own log, and a follower only accepts an entry after proving it holds the exact same previous entry, so agreement at any point implies agreement at the point before it, all the way down.
Because the entry's term (2) is older than the current term (4), a majority holding it does not block elections: the election restriction compares last log terms first, so S5, holding a term 3 entry, could still assemble a majority (S2, S3, S4 in term 5) and win, then overwrite index 2 everywhere. It becomes committed only when S1 replicates an entry of its own term 4 to a majority; that commits the term 4 entry and, via Log Matching, the whole prefix including index 2, and simultaneously makes S5 unelectable, since a majority now ends in term 4.
Overlap one: a committed entry sits on a majority of servers; the winning candidate collected votes from a majority; the two sets intersect, so some voter held the entry. Overlap two (the up to date check plus current term commit rule): that voter only granted its vote because the candidate's log was at least as up to date, which, since the entry was committed with a current term majority whose last terms/indexes reflect it, forces the candidate's log to contain the entry. Together: every future leader holds every committed entry (Leader Completeness).
S1, S2, S3 are the old cluster; S4, S5 are added. S1 and S2 haven't yet received the new configuration and compute majorities as 2 of 3: they elect S1 with S2's vote. Meanwhile S3, S4, S5 hold the new configuration and compute majorities as 3 of 5: they elect S3 with S4's and S5's votes. Both quorums are valid under their own configuration and share no member, two leaders at once. Preventions: joint consensus (an intermediate C old,new phase where every election and commit needs a majority of both configurations), or single server changes (alter membership one node at a time, so any old config majority and new config majority must overlap).

TL;DR.
Raft replicates a log of commands; identical logs applied in order produce identical state machines, the log is the system.
The leader is the log's only author; AppendEntries (also the heartbeat) pushes entries and forces followers to match, overwriting uncommitted divergent tails.
The consistency check (prevLogIndex/prevLogTerm, reject on mismatch, leader walks nextIndex back) yields Log Matching: same (index, term) becomes identical prefix.
Committed = the leader counted the entry onto a majority in the leader's own current term; committed entries are applied, answered to clients, and immortal.
Old term entries are never committed by counting (Figure 8); they commit as passengers when a current term entry reaches a majority, hence the new leader no op.
Elections filter for completeness: voters reject candidates with a less up to date log (last term, then last index), so every future leader already holds all committed entries, data never flows follower becomes leader.
Snapshots compact the applied prefix; InstallSnapshot rescues followers who fell behind the compaction horizon.
Naive config switches let old and new configurations form disjoint majorities becomes two leaders; fix with joint consensus (majorities of both) or one server at a time changes.
Configuration entries take effect when appended, not when committed; new nodes join as non voting learners first.
Rule of thumb for any log question: draw the grid of (index, term) cells, find the commit index, run the election restriction, the answer falls out.


Part 12. Paxos Made Simple.

Paxos Made Simple, Qualitatively.
Before proposing your value, ask a majority what they've already promised, and if anyone accepted something, that becomes your value.

Tier: 8/10 Paxos, Qualitatively Lesson handle:

Intuition.

You already know Raft (rungs 6 7): a leader is elected, the leader dictates the log, a majority acknowledgment means committed. Raft feels like a system design. Paxos is the thing underneath, the minimal protocol for getting a set of unreliable machines to agree on one value, once, forever, even while messages get delayed, reordered, or lost, and machines crash and come back.

Here is the core intuition, stripped of all machinery. Suppose five people are trying to agree on where to have dinner, but they can only communicate by unreliable mail, and any of them might fall asleep mid conversation. The naive approach, "whoever shouts first wins", fails because two people can shout at nearly the same time and different subsets of the group hear different shouts. The group ends up split, with some believing "sushi was chosen" and others believing "pizza was chosen." That is the disaster consensus exists to prevent: two different values both looking chosen.

Paxos's fix is a two step courtship:
Ask before you propose. Before pushing your value, contact a majority and ask: "Has anyone already accepted something? And will you promise to ignore proposals older than mine?"
Adopt what you hear. If anyone in that majority already accepted a value, you abandon your own value and propose theirs instead, specifically, the one attached to the highest numbered proposal among the responses.

That second rule is the entire soul of Paxos. It means that once a value has been accepted by a majority, every later proposer is forced to discover it (majorities overlap, rung 5's argument again) and re propose that same value. The chosen value becomes sticky: later rounds can re decide it, but they can never decide something else. Proposers change; the value, once chosen, does not.

Everything else in the paper, proposal numbers, promises, the two phases, is scaffolding to make that one rule work under arbitrary message delays and crashes.

One framing to carry through this lesson: Raft answers "who is in charge?" first, then replicates a log. Paxos answers "what is the value?" directly, and leadership emerges later as an optimization. Same safety core (majority overlap), opposite decomposition.

What's actually happening.

The cast: proposers, acceptors, learners.

Lamport's Paxos Made Simple splits the participants into three roles. In practice one server usually plays all three, but keeping them separate makes the protocol legible:
Proposers want to get a value chosen. Think: a client facing server that received a write and wants the cluster to agree on it.
Acceptors are the memory of the system. They vote. A value is chosen when a majority of acceptors have accepted the same proposal. Acceptors must persist their state to stable storage, a rebooted acceptor that forgets its promises breaks everything.
Learners just need to find out what was chosen. They don't vote.

Single decree Paxos decides exactly one value. Not a log, not a sequence, one slot, one value, decided once and immutable forever. Keep that firmly in mind; the "but databases need a log!" objection is answered by Multi Paxos, below.

Proposal numbers.

Every proposal carries a number n. Proposal numbers must be unique across all proposers and totally ordered. A standard trick: each proposer draws numbers from a disjoint set (e.g., a counter concatenated with its server ID), so no two proposers ever use the same n. Higher numbers are "newer", they take precedence, but note carefully: a higher number wins the right to drive a round, not the right to pick a fresh value. The adoption rule strips that freedom away.

Proposal numbers play the same logical clock role that terms play in Raft: they order attempts, and stale attempts get rejected. But where Raft ties a term to a single elected leader, Paxos lets anyone grab a higher number at any time. That freedom is where Paxos's liveness problems come from.

Phase 1: Prepare / Promise.

A proposer that wants value v chosen picks a proposal number n higher than any it has used, and sends prepare(n) to (at least) a majority of acceptors.

An acceptor receiving prepare(n) checks the highest numbered prepare it has already responded to:
If n is higher than anything it has promised before, it replies with a promise: "I will never accept any proposal numbered less than n." Crucially, the promise also reports the highest numbered proposal the acceptor has already accepted, if any, both its number and its value.
If the acceptor has already promised some n' n, it ignores (or NACKs) the prepare.

Two things are happening in one message. The promise is a lock against the past: it freezes out lower numbered proposals so they can't sneak in mid round. The report is a confession about the past: it tells the proposer what may already have been chosen.

Phase 2: Accept.

If the proposer collects promises from a majority, it sends accept(n, value) to those acceptors. But which value? This is the key rule:
If any acceptor in the promise responses reported an already accepted proposal, the proposer MUST use the value of the highest numbered accepted proposal among those responses. Only if no acceptor reported anything may the proposer use its own value.

An acceptor receiving accept(n, v) accepts it, records (n, v) to stable storage, unless it has meanwhile promised some higher n'. (Promises made after the prepare can still kill the accept; that's legal and safe, just wasted work.)

When a majority of acceptors accept proposal (n, v), the value v is chosen. No acceptor necessarily knows it's chosen at that instant, chosenness is a global fact about the set of acceptors, discovered later by learners (commonly: acceptors notify a distinguished learner, or the proposer counts accept acknowledgments).

The proposer wanted sushi but was forced to propose pizza, because one acceptor confessed a prior acceptance, this adoption rule is what makes chosen values permanent.

Why chosen values stick: the overlap argument.

Suppose value v was chosen: a majority M accepted proposal (n, v). Now some later proposer runs prepare(n') with n' n. To proceed, it needs promises from a majority M'. Any two majorities intersect, so some acceptor a is in both M and M'.

Walk through what a does. Either a accepted (n, v) before promising n', in which case its promise reports (n, v) and the new proposer sees it; or a promised n' first, but then a would have refused the accept(n.) at the lower number n, contradicting a ∈ M. So if v was truly chosen, every subsequent successful phase 1 hears about a proposal numbered ≥ n carrying value v (an easy induction extends this: any acceptance numbered above n also carries v). The adoption rule then forces the new proposer to carry v forward. Different proposal numbers keep getting chosen; the value is pinned forever.

Notice the shape of the argument: it's the same majority overlap reasoning as quorum reads (rung 5) and Raft's election restriction (rung 7). The read set (promises) must intersect the write set (acceptances), and the intersection carries the truth forward. Paxos's phase 1 is, in a real sense, a quorum read of the protocol's own history performed before every write.

A subtle beauty here: the proposer might adopt a value that was accepted by only ONE acceptor and never actually chosen. That's fine, safety only requires that if something was chosen it survives; re proposing a merely accepted value is harmless, it just means that proposal attempt finishes the job an earlier proposer started. Paxos proposers are janitors as much as authors: half the protocol's elegance is that "helping an old proposal finish" and "making a new proposal" are the same code path.

Dueling proposers: safety forever, progress maybe.

Paxos never violates safety, but it can fail to finish. The classic livelock:
Proposer P1 completes phase 1 with n=1.
Proposer P2 completes phase 1 with n=2, acceptors' promises to n=2 now doom P1's accepts.
P1's accept(1.) is rejected. P1 retries with n=3, dooming P2's accepts.
P2 retries with n=4. forever.

Two proposers can leapfrog each other indefinitely, each phase 1 ing the other's phase 2 to death. Nothing wrong ever gets chosen; nothing ever gets chosen at all.

A proposal round can be knocked back to Idle from either phase by a higher numbered rival, safety survives every such knockback, but progress requires the dueling to stop.

The standard fix is to elect a distinguished proposer, a leader, and have everyone else stand down, plus randomized backoff so duels self resolve. And here Lamport is honest in the paper itself: reliable leader election in an asynchronous system is exactly the kind of problem that can't be solved with guaranteed termination.

FLP, stated carefully.

The Fischer, Lynch, Paterson impossibility result (1985) says: in a fully asynchronous system (no bounds on message delay or processing speed), no deterministic consensus protocol can guarantee termination if even one process may crash. The intuition: with unbounded delays you can never distinguish "that node crashed" from "its message is slow," and an adversarial scheduler can exploit that ambiguity forever, always keeping the system one delayed message away from deciding.

Read the fine print, because people constantly misquote this:
It does not say consensus is impossible. Paxos and Raft exist and are safe.
It does not say termination is impossible in practice. It says guaranteed termination is impossible for a deterministic protocol under fully asynchronous assumptions.
The escape hatches are exactly what real systems use: timeouts (partial synchrony, assume delays are usually bounded, and progress resumes whenever the network behaves for long enough) and randomness (randomized backoff / randomized election timeouts break symmetry with probability 1).

So the division of labor in both Paxos and Raft is identical: safety is unconditional, no timing assumption, no clock, no luck is ever needed to prevent two values being chosen. Liveness is conditional, you make progress when the network is calm enough for one proposer/leader to complete a round uncontested. Raft's randomized election timeouts and Paxos's distinguished proposer plus backoff are the same FLP escape hatch wearing different clothes.

Multi Paxos: amortize phase 1, and squint, it's Raft.

Single decree Paxos costs two round trips (prepare, accept) to decide one value. A database needs a sequence of decisions, a log. Naive approach: run an independent Paxos instance per log slot. Correct, but every write pays phase 1, and dueling proposers can stall any slot.

Multi Paxos is the optimization everyone actually deploys: elect a stable distinguished proposer (a leader), have it run phase 1 once for its proposal number covering all future log slots at once, think of it as one bulk prepare for the infinite suffix of undecided slots, and then decide each subsequent slot with phase 2 alone. One round trip per write, through one node that orders everything.

Now hold Multi Paxos and Raft side by side:

Same engine, different assembly: Paxos derives the minimal per value protocol and bolts a leader on top for efficiency; Raft starts from the leader and never lets the log get holes.

The honest comparison, then. They are equivalent in safety power and nearly equivalent in steady state message cost. The real differences:
Decomposition. Paxos is bottom up: one bulletproof primitive (single decree), composed into a log, with leadership as an optimization layer. Raft is top down: strong leader first, and the log is defined as whatever the leader says, which eliminates whole categories of states (holes, out of order decisions) from ever existing.
Where recovery complexity lives. In Multi Paxos, a new leader may find a swiss cheese log, some slots decided, some merely accepted somewhere, some empty, and must run adoption per slot to repair it. In Raft, the election restriction (rung 7) ensures the winner's log already contains everything committed, so recovery is "overwrite followers to match me."
Specification completeness. Paxos Made Simple proves the core in a few pages but leaves leader election, log management, and reconfiguration as exercises, so real Paxos systems each fill the gaps differently. Ongaro & Ousterhout's stated motivation for Raft was understandability, and its paper reads like an implementation manual. This is why new systems overwhelmingly pick Raft, while Paxos lineage persists in older/hyperscale systems (Google's Chubby lock service is the famous published example of a Multi Paxos production system, described in the "Paxos Made Live" experience paper).

Don't absorb the folklore that "Paxos is broken and Raft fixed it." Paxos is the proof; Raft is the engineering write up. Understanding single decree Paxos is what lets you verify Raft's claims instead of taking them on faith, the figure 8 commit rule from rung 7, for instance, is exactly Paxos's "a merely accepted old value might resurface" phenomenon in Raft clothing.

The workflow (copy this).

Use this drill whenever you need to reason about a Paxos round, an interview whiteboard, a paper, or a postmortem of a Paxos family system. The discipline is to track acceptor state, because acceptors are the only memory that matters.
Draw the acceptor table. One row per acceptor, three columns: promised n (highest prepare responded to), accepted n, accepted v. Initialize all to none. This table IS the system state; proposers are stateless drivers.
For each prepare(n): for every acceptor that receives it, compare n to promised n. If higher: set and record what that acceptor reports back, its current (accepted n, accepted v) or "nothing." If lower or equal: the acceptor ignores it. Mark lost messages explicitly; Paxos only ever needs a majority to respond.
Compute the proposer's forced value. Among the majority of promises collected, find the highest accepted n reported. If any exists, the proposer's value is forced to that accepted v. Write it down before moving on, this is the step people fumble.
For each accept(n, v): for every receiving acceptor, if n ≥ promised n, set. Otherwise the accept is rejected.
Check chosenness. Scan the table: is there any (n, v) accepted by a majority? If yes, v is chosen, and from now on, every correctly executed future round must re derive v at step 3. If you ever produce a trace where step 3 yields a different value after chosenness, you made a bookkeeping error; find it.
Stress the trace. Re run with an adversarial schedule: delay one accept until after a later prepare; crash the proposer between phases; deliver messages to different majority subsets. Safety must hold in every interleaving, that's the point of the exercise.

Produce the artifact.

Hand trace this scenario on paper (or in a text file) using the workflow above. Five acceptors A1, A5; majority = 3.

Scenario: the interrupted round.
Proposer P1 (value "X") sends prepare(1) to A1, A2, A3. All promise. None report anything. P1 computes: free to use "X".
P1 sends accept(1, "X"), but only A1's copy arrives. A1 records accepted (1, "X"). Then P1 crashes.
Proposer P2 (value "Y") sends prepare(2) to A2, A3, A4. All promise; none report anything (A1 wasn't asked!). P2 is free to use "Y".
P2 sends accept(2, "Y") to A2, A3, A4. All accept. "Y" is chosen (3 of 5).
P1 recovers, retries: prepare(3) to A1, A3, A5. A1 reports (1, "X"); A3 reports (2, "Y"); A5 reports nothing.
Your task: what MUST P1 propose in accept(3.)? Complete the round and confirm the final state.

Deliverables for your trace:
The acceptor table after every numbered step.
The answer to step 6 with a one sentence justification citing the adoption rule ("highest numbered accepted value among promises", note 2 1, so "Y" outranks "X" even though "X" was accepted first in wall clock order. which is exactly why the rule uses proposal numbers, not time).
A two sentence explanation of why step 3 was safe even though P2 never learned about A1's accepted "X": was "X" ever chosen? Could it have been, given the messages that were actually delivered?
Bonus: modify step 2 so that P1's accept(1, "X") reaches A1, A2, A3 before crashing. Now re run steps 3 6 and show that "X" survives, including the detail that P2's prepare(2) at A2/A3 now reports (1, "X") and forces P2's hand.

If your bonus trace ends with "Y" chosen anywhere, you've broken safety and mis applied a rule, audit step 3 of the workflow.

Pitfalls.
Thinking the highest proposal number wins the value. The highest number wins control of the round, and the round's value is then forced by the adoption rule. New proposers are frequently just couriers for old values. If your mental model has "n=9 overwrites what n=5 did," invert it: n=9 finds out what n≤8 did and carries it forward.
Confusing "accepted" with "chosen." An acceptor accepting (n, v) is one vote. Chosen = majority accepted the same proposal. A single acceptance can be superseded (the artifact's step 5 shows "X" accepted then abandoned. wait, check your trace: it's not abandoned by deletion, it's outranked by a higher numbered acceptance elsewhere and simply loses the adoption comparison). Nothing is ever erased in Paxos; old acceptances just stop being the highest.
Forgetting that promises must survive crashes. promised n and (accepted n, accepted v) must be on disk before the acceptor responds. An acceptor that reboots amnesiac can promise n=2 after having accepted under a regime it swore to uphold, and two values can end up chosen. Same reason Raft persists currentTerm and votedFor.
Believing FLP means "consensus is impossible" or that Paxos "solves" FLP. Paxos is safe always, live only under partial synchrony, it lives within FLP's boundaries, it doesn't cross them. Any vendor claiming guaranteed termination deterministic async consensus is selling you a violation of a theorem.
Treating Paxos vs Raft as a religious war. They share the majority overlap safety core. Choose Raft for new implementations (complete spec, ecosystem); understand Paxos to reason about correctness and about systems (Chubby/Spanner lineage, some ZooKeeper adjacent literature) described in Paxos vocabulary.
Assuming a proposer needs responses from the same acceptors in both phases. It needs a majority of promises and a majority of acceptances, the sets may differ. The overlap argument does the work, not set identity.
Common misconception: "Phase 1 is leader election." It is not, phase 1 is a per proposal information gathering round: freeze out lower numbers, learn what may already be accepted. Nothing about completing phase 1 makes you a leader; another proposer can immediately run a higher numbered phase 1 and void yours. Leadership in Multi Paxos is an optimization layered on top (a distinguished proposer who bulk runs phase 1 once), not a property of the core protocol. If you carry the Raft idea "first win an election, then you're in charge for the term" into single decree Paxos, the dueling proposers livelock will look like a bug to you instead of the expected cost of leaderlessness.

Terms used.
Proposer, role that drives rounds, trying to get a value chosen.
Acceptor, voting role; persists promises and acceptances; majorities of acceptors define truth.
Learner, role that discovers the chosen value without voting.
Proposal number (n), globally unique, totally ordered round identifier; higher preempts lower. Raft analog: term.
Prepare / Promise (phase 1), proposer asks a majority to bar lower numbered proposals; acceptors respond with a promise plus their highest accepted proposal, if any.
Accept (phase 2), proposer asks acceptors to record (n, v); succeeds at an acceptor unless a higher promise intervened.
Adoption rule, the proposer must propose the value of the highest numbered accepted proposal reported in phase 1; own value only if none reported.
Chosen, a majority of acceptors accepted the same proposal; permanent from that instant.
Single decree Paxos, the protocol deciding exactly one value.
Multi Paxos, stable leader + per slot phase 2 over a log of Paxos instances; phase 1 amortized across slots.
Distinguished proposer, the elected sole proposer that makes Multi Paxos efficient and duel free.
Dueling proposers, livelock where alternating higher numbered prepares void each other's accepts forever.
FLP impossibility, no deterministic protocol guarantees consensus termination in a fully asynchronous system with one possible crash; safety unaffected.
Partial synchrony, assumption that the network eventually behaves for long enough; the practical escape from FLP via timeouts.

Going deeper.
Leslie Lamport, "Paxos Made Simple" (2001), the primary text for this rung; short, prose only, and worth reading now that you have the map. Watch how every rule is derived backwards from the safety requirement.
Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm" (Raft, 2014), re read section comparing to Paxos with this lesson's table in hand.
Chandra, Griesemer & Redstone, "Paxos Made Live" (2007), Google's account of turning the algorithm into Chubby; the canonical "the paper leaves the hard parts out" testimony.
Fischer, Lynch & Paterson, "Impossibility of Distributed Consensus with One Faulty Process" (1985), the FLP paper; the proof technique (bivalent configurations) is worth one careful pass.
Kleppmann, DDIA ch. 9, situates Paxos among consensus/total order broadcast siblings (Raft, ZAB, Viewstamped Replication).
Lamport's original "The Part Time Parliament" (1998), the allegorical version; historically interesting, famously the reason "Paxos Made Simple" had to exist.
Rung 9 next: consensus gives you leases and epochs; fencing tokens are how the outside world enforces them.

Check yourself.
An acceptor receives prepare(7). It previously promised n=5 and accepted (5, "B"). What exactly does it reply, and what two commitments does that reply encode?
Why can a value, once chosen, never be un chosen, even by a proposer with a much higher proposal number? Sketch the overlap argument.
A proposer completes phase 1 with promises from acceptors A1, A2, A3: A1 reports accepted (4, "P"), A2 reports accepted (6, "Q"), A3 reports nothing. The proposer's own value is "R". What must it send in phase 2, and why?
What precisely does FLP forbid, and name the two escape hatches real systems use.
In what sense is Multi Paxos "Raft with the pieces glued in a different order"? Name one structural difference between their logs.

Answers
It replies promise(7) reporting accepted proposal (5, "B"). Commitments: (a) it will never accept any proposal numbered below 7 from now on; (b) it has disclosed its highest acceptance so the proposer can apply the adoption rule.
If v was chosen, a majority M accepted it. Any later phase 1 needs promises from a majority M', and M ∩ M' is non empty, so at least one promise reports a proposal (numbered ≥ the choosing proposal, by induction) carrying v. The adoption rule forces the new proposer to propose v again. Higher numbers can only re decide v, never replace it.
accept(n, "Q"), the adoption rule requires the value of the highest numbered reported acceptance; 6 4, so "Q" beats "P", and the proposer's own "R" is only usable when no acceptance is reported at all.
FLP: in a fully asynchronous system with even one potentially crashing process, no deterministic protocol can guarantee termination of consensus. It does not forbid safety, nor termination in practice. Escapes: timeouts/partial synchrony, and randomization.
Both rest on majority overlap with an epoch number (proposal number ≈ term); Multi Paxos elects a distinguished proposer and amortizes phase 1 exactly as Raft elects a leader and then streams AppendEntries. Structural difference: Multi Paxos log slots can be decided out of order (holes possible, repaired by a new leader per slot); Raft's log is contiguous by construction and the election restriction makes the new leader's log already complete.

TL;DR.
Single decree Paxos gets a majority of acceptors to permanently agree on one value; proposers drive, learners observe.
Phase 1 (prepare/promise): grab a proposal number n, ask a majority to bar lower numbers and confess prior acceptances.
Phase 2 (accept): propose a value, but the adoption rule forces you to use the highest numbered accepted value reported, if any. Your own value only on a clean slate.
Chosen = majority accepted the same proposal. Majority overlap + adoption rule becomes chosen values are permanent; later rounds can only re decide them.
Acceptor state (promised n, accepted n, accepted v) must survive crashes, it's the system's only memory.
Dueling proposers can livelock forever: safety is unconditional, liveness needs a distinguished proposer + backoff.
FLP: deterministic async consensus can't guarantee termination with one possible crash, hence timeouts and randomness in every real system.
Multi Paxos = stable leader + one bulk phase 1 + per slot phase 2 ≈ Raft with a different decomposition (value first vs leader first; holey log vs contiguous log).
Paxos is the proof; Raft is the engineering manual. Learn Paxos to verify, pick Raft to build.


Part 13. Leases Fencing Split Brain.

L09, Leases, Fencing Tokens, and Split Brain.
A node can sincerely believe it is the leader long after it has been deposed; the only cure is a monotonic number checked by the resource being protected, not by the node itself.

Tier: 9/10 Leases and Fences Lesson handle:

Intuition.

You've climbed eight rungs. You know how a single leader orders writes (rung 2), how quorums overlap (rung 5), and how Raft and Paxos elect exactly one leader per term (rungs 6 8). So here's an uncomfortable question: after all that machinery guarantees at most one leader per term, what stops an old leader, one from a previous term, who hasn't yet noticed it was deposed, from continuing to serve writes?

Inside Raft itself, the answer is stale term rejection: every RPC carries a term number, and followers refuse messages stamped with an old reign. But most real systems don't keep everything inside the consensus protocol. A common pattern is: use a consensus service (etcd, ZooKeeper) to elect a leader or grant a lock, and then let that leader talk to some other resource, a storage bucket, a file server, a database, a payment API, that knows nothing about terms. The consensus service is airtight; the gap is between the lock holder and the thing it's locking.

The intuition to burn in: "I currently hold the lease" is a belief about time, and processes are terrible at knowing what time it is. A node can be paused, by a garbage collector, a hypervisor, a page fault storm, a laptop lid, for longer than its lease duration, and when it wakes up it resumes mid instruction, fully convinced it's still in charge. No amount of the node checking its own clock fixes this, because the check itself can be followed by an arbitrary pause before the protected action lands.

The fix is beautifully dumb: give every lease grant a number that only ever goes up, make the lease holder stamp that number on every request, and make the downstream resource reject any request stamped with a number smaller than one it has already seen. That number is a fencing token. It converts "trust the node's sense of time" into "trust arithmetic at the resource." You've actually seen this idea twice already wearing different clothes: Raft's terms and Paxos's proposal numbers are fencing tokens internal to the protocol. This rung takes the idea out of the protocol and applies it to everything the protocol protects.

What's actually happening.

Split brain, precisely.

Split brain is the condition in which two or more nodes simultaneously act in a role that the system's correctness requires to be exclusive, two nodes both accepting writes as primary, two processes both holding what each believes is an exclusive lock, and their effects reach shared state.

Three parts of that definition earn their place:
Simultaneously act, not simultaneously believe. A deposed leader that believes it's leader but whose writes never land anywhere is harmless. Split brain is only dangerous at the moment stale authority touches shared state. This is why fencing works: it doesn't prevent stale belief (nothing can), it prevents stale belief from having effects.
A role required to be exclusive. Multi leader replication (rung 4) has many writers by design, with conflict resolution as the declared cost. Split brain is undeclared multi writer: the system was designed around exclusivity, so there is no conflict resolution story, and concurrent writes silently corrupt.
Effects reach shared state. The damage mode is usually divergence: two "primaries" each accept different writes, each builds a history the other doesn't have, and there is no principled way to merge them afterward. You saw the failover version of this in rung 2 (a recovered old leader with unshipped async writes); this rung generalizes it.

Leases: locks that expire.

A lease is a lock with a time limit. A client asks a lock service "may I be the exclusive writer for resource X?", and the service grants: "yes, for the next T seconds; renew before then or you lose it."

Why the expiry? Because a plain lock plus a crashed holder equals a system stuck forever. If the holder dies without releasing, someone must eventually be able to take over. The expiry is the takeover mechanism: liveness is bought by making the grant temporary.

In practice the lock service is itself a consensus replicated system (rungs 6 7 are exactly why etcd and ZooKeeper can play this role): the lease grant is a write to a replicated state machine, so all replicas of the lock service agree on who holds the lease and until when. That part is solid. Hold onto that: the lock service's own bookkeeping is not where the bug lives.

Where the bug lives: the holder's sense of time.

The lease contract implicitly requires the holder to stop acting when its lease expires. The holder enforces this with. its own clock and timers. And a process's relationship with time is far weaker than everyday programming lets you assume. Kleppmann (DDIA ch. 8) catalogs the ways a process can lose an arbitrary amount of time without noticing:
Stop the world garbage collection. GC pauses are usually short, but worst case pauses in managed runtimes can run to many seconds under memory pressure. The process is frozen mid instruction and resumes with no idea time passed.
Virtualization stalls. A VM can be suspended, live migrated to another host, or starved of CPU by a noisy neighbor. From inside, execution just. skips.
OS level pauses: swapping/thrashing, a laptop lid closing, SIGSTOP from an operator or a debugger, a slow synchronous disk write.
Network delay on the far side: even if the process never pauses, its request can sit in a queue or retransmit loop long enough that it arrives after the world has moved on. The request itself is a time traveler.

Now run the canonical disaster, Kleppmann's stale lease holder scenario. Client 1 holds a lease on a file and wants to write to a storage service:
Client 1 acquires the lease, checks "is my lease still valid?", yes, comfortably.
Client 1 enters a stop the world GC pause that lasts longer than the lease duration.
The lock service, hearing no renewal, expires the lease, correctly, exactly as designed.
Client 2 acquires the lease, also correctly, and writes to the file.
Client 1's GC ends. It resumes at the instruction after its validity check, the write. The write lands. The file is corrupted by a client that did everything the protocol asked of it.

Every participant behaved correctly in isolation; corruption happens because storage has no way to tell a live leaseholder from a ghost.

The crucial, slightly vertiginous observation: no check the client performs on itself can close this gap. Suppose the client re checks its lease immediately before writing. The pause can strike between the check and the write. Suppose it confirms with the lock service over the network right before writing. The confirmation can be true when sent and stale when the write lands, because the write itself can be delayed in the network. Any protocol of the form "client verifies, then client acts" has a window between verify and act, and an adversarial scheduler (which is what GC pauses and network delays amount to) can always stretch that window past the lease expiry. The verification must move to a place that has no window: the same system that applies the write, at the moment it applies it.

Fencing tokens: monotonic numbers, checked at the resource.

A fencing token is a number the lock service issues alongside every lease grant, with one property: it strictly increases across grants. Grant 33 to client 1, then grant 34 to client 2; if client 1 reacquires later it gets 35, never 33 again. (A counter in the lock service's replicated state machine gives you this for free; ZooKeeper's zxid and etcd's revision are exactly such counters.)

The protocol changes in two places:
The holder stamps. Every request the leaseholder sends to the protected resource carries its token.
The resource checks. The storage system remembers the highest token it has ever processed, and rejects any request bearing a smaller one. That's the entire check, a comparison and a stored integer.

Replay the disaster with fencing. Client 1 holds token 33. It pauses; client 2 acquires with token 34 and writes; storage records 34. Client 1 wakes and sends its write stamped 33. Storage compares: 33 34, rejected. Client 1 learns, via the rejection, that its reign ended, which is exactly how a deposed Raft leader learns about a new term: not by consulting a clock, but by being refused by something that has seen a higher number.

Safety no longer depends on any node's sense of time, only on a comparison performed by the resource at the moment of the write.

Why does this work when self checking couldn't? Because the check and the effect are now atomic at the same place. There is no window between "verify token" and "apply write" that a pause can widen, the resource does both as one step. The stale holder's belief is still wrong, and stays wrong for as long as it likes; it just can't act on it.

Notice what fencing does not require: it doesn't require the resource to know about leases, expiry times, or the lock service's clock. It requires the resource to store one integer per protected object and do one comparison. That minimalism is why the pattern generalizes so widely, and its cost is the pattern's one real constraint, which we'll hit in Pitfalls: the resource must cooperate. A downstream system with no ability to check a token (a plain POSIX file write, a third party API that accepts any authenticated request) cannot be fenced, and no client side cleverness substitutes.

The same idea inside the protocols: epochs and generations.

Here's the unifying view that makes rungs 6 9 click together. Fencing tokens are not a bolt on trick; they are the externalized form of a device every leader based replication protocol already carries internally:

One idea, six costumes: number the reigns, and have the receiver refuse anything stamped with an old reign.

In every row the pattern is identical: authority is numbered; the number only increases; and the recipient of a command, not its sender, enforces recency. Raft's stale term rejection from rung 6 is fencing where the fenced resource is the follower's log. Paxos's phase 1 promise from rung 8 is fencing where the resource is the acceptor's vote. The lesson of this rung is that when your architecture pushes effects outside the protocol's walls, to a blob store, a database, a queue, the numbering must travel with them, and the last hop must check.

Other split brain defenses, briefly.

Fencing is the most portable defense, but you'll meet others in the wild, mostly from the high availability clustering tradition:
STONITH, "Shoot The Other Node In The Head." When a cluster manager promotes a new primary, it first forcibly powers off or resets the old one via an out of band channel (a smart power distribution unit, a server's baseboard management controller). Instead of making the old leader's writes rejectable, you make the old leader stop existing. Crude and effective, with two caveats: it needs hardware or hypervisor support for out of band control, and the shot must reliably land before the new primary starts, a STONITH mechanism that can itself hang just relocates the race.
Quorum gated activity: refuse to act as primary unless you can currently reach a majority. This is Raft's own posture, a leader partitioned from a majority can't commit anything, so its authority over the replicated state is inert even while its belief persists. But it protects only the replicated state itself, not external side effects: code on a partitioned leader can still fire off an email or an external API call.
Witness / tiebreaker nodes: a lightweight third participant whose only job is to break symmetry between two data nodes so that exactly one side of a partition can claim a majority, quorum thinking specialized for two node setups.

The honest hierarchy: quorum machinery protects decisions inside the consensus boundary; STONITH tries to eliminate the stale actor; fencing makes the stale actor's actions harmless at each resource. Defense in depth uses more than one.

The workflow (copy this).

When you design (or review) any system with an exclusive role, a lock, a leader, a singleton worker, an "only one cron runner", walk this checklist:
Name the exclusive role and the blast radius. What exactly must be exclusive, and what shared state does the role holder touch? List every downstream system its writes reach (DB, object store, queues, third party APIs, files). Split brain risk lives per downstream resource, not per lock.
Identify the authority source. Who grants the role? If it's a consensus backed service (etcd, ZooKeeper, a Raft group), good. If it's "a heartbeat timeout and vibes" with no quorum, you have the rung 2 failover risks plus everything in this lesson.
Assume the holder pauses at the worst moment. Mentally insert an arbitrary length freeze between every "check" and every "act" in the holder's code. If correctness survives, you're fenced. If any check then act pair breaks, that pair is your vulnerability.
Route a monotonic token with the grant. Use the lock service's native counter (etcd revision, ZooKeeper zxid) rather than inventing one, it's already consensus replicated and monotonic.
Push the comparison into each downstream resource. For each system from step 1, decide how it rejects stale tokens: a conditional write / compare and set keyed on the token, a version column checked in the same transaction as the write, an epoch field the server validates. The check must be atomic with the effect, inside the resource.
For unfenceable resources, change the plan. If a downstream can't check anything (fire and forget API, plain file share), either front it with a proxy that can, make the operations idempotent so duplicates and stragglers are harmless, or accept and document the residual split brain window. Do not paper over it with client side re checks.
Treat rejection as the deposition signal. The holder's code path for "token rejected" should be: stop all work for this role immediately, drop the lease, rejoin as a candidate. Never retry a fenced write.

Per downstream resource, the only two safe outcomes are "the resource checks a token" or "stale writes are harmless by construction", everything else is a documented gap.

Produce the artifact.

Build a fencing audit for one real system you know, a work system, a side project, or (if neither fits) the classic "singleton cron job that must not double run" setup. One page, four sections:
Role and grant. State the exclusive role, who grants it, and whether the grantor is consensus backed. One paragraph.
Blast radius table. Every downstream resource the role holder writes to, one row each, with columns: resource, can it check a token? (yes / with work / no), current defense, worst case corruption if a stale holder writes.
The pause storyboard. Write out your system's version of the Kleppmann scenario as a numbered timeline (like steps 1 5 above): where exactly would a GC pause or VM stall have to land for a stale holder to corrupt something? If you can't construct one, either your system is fenced or you haven't looked hard enough, say which.
The fix paragraph. For the single worst row of your table, specify the concrete fencing mechanism: what the token is, where it comes from, and the exact conditional operation the resource performs (e.g., "UPDATE. WHERE fence token =:mine executed in the same transaction as the payload write").

Done well, this artifact is interview gold: it demonstrates you can carry the theory from rungs 6 8 across the boundary into messy production reality, which is precisely what rung 10 will formalize.

Pitfalls.
Believing the lock service's correctness is the whole story. etcd and ZooKeeper can be flawlessly consistent and your system still corrupts data, because the gap is between the holder and the resource, outside the lock service entirely. Auditing the lock service's guarantees while ignoring the last hop is the most common form of this mistake.
Client side re checking as a "fix." Checking the lease right before the write shrinks the window; it cannot close it. Any verify then act sequence on the client has a gap a pause can widen indefinitely. If a design's safety argument contains the phrase "the client checks first," it isn't a safety argument.
Common misconception: "We set the lease timeout generously, 30 seconds, so a GC pause can't outlast it." Lease duration is a liveness knob, not a safety mechanism. There is no pause duration that is impossible: multi minute stalls happen (swap storms, VM migration, an operator's stray SIGSTOP, a debugger left attached). Longer leases just trade slower failover for the same unbounded risk. Safety must not depend on any assumed bound on pause length, that is the entire reason fencing exists.
Tokens that aren't actually monotonic. Deriving the token from a wall clock timestamp reintroduces clock trust (clocks can step backwards, and two grants can share a millisecond). The token must come from the lock service's replicated, strictly increasing counter.
Checking the token outside the effect's atomic scope. A resource that validates the token, then applies the write in a separate step, has recreated the client's check then act gap one hop downstream. The comparison and the mutation must be one atomic operation (same CAS, same transaction).
Fencing reads but not all writes, or fencing only some paths. Every path by which the role holder mutates shared state must carry and check the token. One unfenced background job or admin script is a hole in the fence, and fences with holes are decoration.
Assuming rejection reaches the stale holder promptly. Fencing guarantees the stale write doesn't land; it doesn't guarantee the stale holder finds out quickly (its rejection response can be delayed too). Design the holder to abdicate on any staleness signal, and design everything else to not care whether the ghost knows it's dead.
STONITH as a checkbox. If the "shoot" path shares fate with the failure you're defending against (e.g., the fencing agent runs on the same flaky network), the gun can jam exactly when needed. Verify the out of band channel is genuinely out of band.

Terms used.
Split brain, two or more nodes simultaneously acting in a role that correctness requires to be exclusive, with effects reaching shared state.
Lease, a lock with an expiry time; the holder must renew it to retain the role, so a crashed holder is eventually superseded.
Lock service, a (typically consensus replicated) service that grants locks/leases; e.g., etcd or ZooKeeper used for leader election.
Stop the world pause, any interval where a process makes no progress and doesn't know it (GC, VM suspension, swapping, SIGSTOP).
Fencing token, a strictly increasing number issued with each lease grant, stamped on the holder's requests, and validated by the downstream resource, which rejects tokens lower than the maximum already seen.
Check then act gap, the window between a client verifying a condition and acting on it, during which the condition can silently become false; the structural reason client side checks can't provide safety.
Epoch / generation / term / view number, protocol internal fencing tokens: numbered reigns whose recipients reject messages from older reigns (Raft terms, ZAB epochs, Kafka leader epochs, Paxos proposal numbers).
STONITH, "Shoot The Other Node In The Head": forcibly powering off the old primary via an out of band channel before promoting a new one.
Witness / tiebreaker node, a minimal third node that lets one side of a two node partition form a majority.
Compare and set (CAS), an atomic conditional operation ("write only if the current value/version matches X"); the natural primitive for implementing the resource side token check.

Going deeper.
Kleppmann, DDIA ch. 8 ("The Trouble with Distributed Systems"), the definitive treatment of process pauses, unreliable clocks, and the lease/fencing scenario this lesson is built on; ch. 9 connects it back to consensus.
Kleppmann, "How to do distributed locking" (blog post), the widely cited critique of the Redlock algorithm; the sharpest short argument for why expiry based locks without fencing are unsafe, plus the ensuing debate with Redlock's author is a masterclass in safety vs liveness reasoning.
Gray & Cheriton, "Leases: An Efficient Fault Tolerant Mechanism for Distributed File Cache Consistency" (1989), where the lease concept originates.
Burrows, "The Chubby lock service for loosely coupled distributed systems" (2006), Google's lock service paper; note its "sequencer" mechanism, which is a fencing token by another name, and its frank discussion of how clients misuse locks.
Ongaro & Ousterhout, Raft paper, section 5.1, reread the term mechanics from rung 6 through this lesson's lens: terms as internal fencing tokens.
ZooKeeper documentation on zxid and recipes for locks, see how the recipe's correctness discussion quietly assumes downstream fencing.
Forward hook: rung 10 examines where etcd, ZooKeeper, Postgres, and Kafka each keep their leader, quorum, and fence, this lesson supplies the "fence" third of that reading frame.

Check yourself.
Define split brain precisely. Why does a deposed leader that merely believes it is still leader not yet constitute split brain?
Walk through the stale lease holder scenario from memory: five steps, starting with client 1 acquiring the lease and ending with corruption. Where exactly must the pause fall?
Why can no client side check, however frequent, however close to the write, make an expiry based lock safe on its own? Name the structural gap.
Your storage layer validates fencing tokens, but it validates the token in one request and applies the write in a second request. What classic mistake is this, and why does it fail?
Name the fencing token analogue in each of: Raft, single decree Paxos, ZooKeeper's ZAB, Kafka partition leadership. Who performs the recency check in each?

Answers
Split brain: two or more nodes simultaneously acting in a role that correctness requires to be exclusive, with their effects reaching shared state. Mere belief isn't split brain because no shared state has been touched, stale belief is unavoidable and harmless; stale effects are the failure. Fencing exploits exactly this distinction: it lets the belief persist while blocking the effects.
(1) Client 1 acquires the lease and checks it's valid. (2) Client 1 enters a stop the world pause longer than the lease duration, the pause must fall between the validity check and the protected write. (3) The lock service correctly expires the unrenewed lease. (4) Client 2 correctly acquires the lease and writes. (5) Client 1 resumes at the write instruction and its stale write lands, corrupting the resource.
Any client side protocol has the form verify then act, and there is always a window between the verify and the act. A pause (GC, VM stall) or network delay can stretch that window arbitrarily, so the verified condition can be false by the time the action takes effect. Since no bound on pause/delay length can be assumed, no client side check closes the window. Safety requires the check to be atomic with the effect, which only the resource itself can provide.
It recreates the check then act gap one hop downstream: between the validation request and the write request, a higher token write can be accepted, after which the already validated stale write still lands. The token comparison and the mutation must happen as one atomic operation inside the resource (same CAS or same transaction).
Raft: the term, checked by every server on every RPC (old term messages rejected). Paxos: the proposal number, checked by acceptors, who promise to ignore lower numbered proposals. ZAB: the epoch (high bits of the zxid), checked by followers, who reject proposals from an old epoch's leader. Kafka: the partition leader epoch, checked by replicas/brokers, which reject requests from a stale leader. In every case the receiver of the command enforces recency, the sender is never trusted about its own authority.

TL;DR.
Split brain = two nodes acting in a role that must be exclusive, with effects reaching shared state; stale belief alone is harmless.
A lease is a lock with expiry, expiry buys liveness (crashed holders get superseded) but creates the stale holder hazard.
Processes lose arbitrary time without noticing: GC pauses, VM stalls, swapping, SIGSTOP, and network delay on the request itself.
Kleppmann's scenario: pause lands between "lease valid?" and the write; the lease expires, another client takes over, then the ghost's write lands.
No client side check can fix this, every verify then act sequence has a stretchable window. Lease duration is a liveness knob, never a safety mechanism.
Fencing token: strictly increasing number issued with each grant; holder stamps every request; the resource rejects any token below the max it has seen.
The check must be atomic with the effect, inside the downstream resource, and every mutation path must carry it.
Raft terms, Paxos proposal numbers, ZAB epochs, and Kafka leader epochs are the same idea inside the protocols: number the reigns, receiver rejects old reigns.
Resources that can't check tokens can't be fenced: front them with a checking proxy, make operations idempotent, or document the residual window (and consider STONITH).
Rejection is the deposition signal: on a fenced write, abdicate immediately, never retry.


Part 14. Real Systems Mapping.

How etcd, ZooKeeper, Postgres, and Kafka Map to the Theory.
Every production data system is one of the previous nine rungs wearing a costume, learn to find the leader, the quorum, and the fence, and you can read any system's soul from its docs.

Tier: 10/10 Theory in Production Lesson handle:

Intuition.

You have spent nine rungs building a vocabulary: leaders and followers, replication logs, lag anomalies, quorums and their overlap arguments, terms and elections, commit indexes, prepare/promise, leases and fencing tokens. That vocabulary was not an academic exercise. It is a decoder ring.

Here is the claim this lesson defends: there are no new ideas in production distributed systems, only the ladder's ideas renamed, recombined, and tuned for a workload. etcd is Raft with a key value API bolted on. ZooKeeper is a leader based atomic broadcast (ZAB) that independently converged on almost everything Raft does, years earlier, with different names. Postgres streaming replication is rung 2, single leader log shipping, with a per transaction dial for the sync/async choice from that rung. Kafka's in sync replica (ISR) mechanism is a leader plus quorum design where the quorum membership itself is managed dynamically, and its high water mark is a commit index by another name.

Once you see this, documentation stops being a wall of proprietary terminology and becomes a set of answers to three questions you already know how to ask:
Where is the leader? (Who serializes writes? How is it chosen? What happens when it dies?)
What is the quorum? (What must acknowledge a write before it is "committed"? Do reads overlap with writes?)
Where is the fence? (What monotonic number stops a stale leader or stale lock holder from corrupting state?)

A system that has crisp answers to all three is a consensus grade system. A system that shrugs at one of them is telling you exactly where it will hurt you, usually during a failover, usually at 3 a.m.

This lesson walks four systems through the decoder ring, then hands you the architect's decision frame: when you actually need consensus, when a boring single leader database is the right call, and how to keep the expensive machinery out of your hot path.

What's actually happening.

etcd: Raft with a key value API.

etcd is the most literal mapping on the ladder, it is close to a direct implementation of the Raft paper you studied in rungs 6 and 7, wrapped in a gRPC key value API. It is the coordination store underneath Kubernetes: every object you ends up as a key value entry whose changes flow through a Raft log.
Leader: a Raft leader, elected exactly as rung 6 described, randomized election timeouts, terms, RequestVote, one vote per term. All writes go through the leader.
Log: every write (a Put, a Delete, a transaction) becomes an entry in the Raft log. The leader appends, replicates via AppendEntries, and applies to the key value state machine once the entry is committed, a majority has it. This is rung 7's state machine replication, verbatim.
Quorum: a majority of the cluster. A 3 node etcd cluster tolerates one failure; a 5 node cluster tolerates two. Writes that reach the leader but not a majority are not committed and can be lost on leader change, which is correct behavior, not a bug: they were never acknowledged.
Reads: here etcd shows you a real menu. Linearizable reads (the default for range requests) are confirmed through the leader's quorum machinery, so you pay a round of coordination for the guarantee that you see the latest committed state. Serializable reads (in etcd's API naming, an unfortunate collision with the transaction isolation term) may be served locally by any member, which is cheaper but can return stale data, rung 3's lag anomalies, reappearing at the top of the ladder.
Fencing: etcd exposes leases (rung 9's leases, by the same name) and, because every write goes through the Raft log, it can hand out revision numbers that increase monotonically. Systems built on etcd, including Kubernetes' own optimistic concurrency via resource versions, use those monotonic numbers exactly as rung 9's fencing tokens: a stale writer's update is rejected because its number is behind.

The architectural lesson from etcd: it is deliberately small. It holds megabytes to a few gigabytes of coordination state, not your business data. Every write pays a quorum round trip. That is the cost profile of consensus, and etcd's designers embraced it by scoping the system to data that is worth that cost, cluster membership, configuration, locks, leader election for other systems.

ZooKeeper: ZAB, zxids, and the lock that still needs a fence.

ZooKeeper predates Raft and speaks its own dialect, but hold it up against rungs 6 7 and the correspondence is nearly one to one.
Leader and epochs: ZooKeeper replicates via ZAB (ZooKeeper Atomic Broadcast). ZAB is leader based: a leader is elected, and each leader's reign is stamped with an epoch number, the same role Raft's term plays. Proposals from an old epoch are rejected, just as Raft nodes ignore messages stamped with an old term. Rung 6's "numbered reign" handle applies unchanged.
The log and zxids: every state change is a transaction identified by a zxid, a 64 bit number whose high bits are the epoch and low bits are a counter within the epoch. Sort zxids and you get the total order of all writes, this is the replicated log's sequence numbering, made visible in the API. Clients can compare zxids to reason about "did I see a state at least this new?"
Quorum: the leader commits a proposal once a majority of the ensemble has acknowledged it. Majority overlap, rung 5 and 6's core argument, is what guarantees a new leader's history includes everything committed.
Sessions and ephemeral nodes: ZooKeeper's signature primitives. A client holds a session kept alive by heartbeats; ephemeral znodes are nodes that vanish when their creating session dies. Combine ephemeral nodes with sequence numbers and you get the classic recipes: leader election (lowest sequential ephemeral node wins) and distributed locks (watch the node ahead of you).
The fencing catch: and here rung 9 comes roaring back. A ZooKeeper lock tells you that ZooKeeper believes you hold the lock. But the stale lease holder scenario applies in full: your process can win the lock, stall (GC pause, VM freeze), have its session expire, and resume still believing it holds the lock while another client has legitimately acquired it. ZooKeeper cannot fix this from its side, the protection must live in the downstream resource. The standard remedy is exactly rung 9's fencing token: use the zxid (or the znode's creation order) as a monotonically increasing number, and have the storage system you are protecting reject requests bearing an older number. A ZK lock without a fence at the resource is a strong hint, not a guarantee. Kleppmann's DDIA chapter 9 discussion of locks and fencing is the canonical treatment.

The architectural lesson from ZooKeeper: it shows that consensus systems converge. ZAB and Raft were developed independently, decompose the problem differently on paper, and still end up with a leader, numbered reigns, majority commit, and a totally ordered log, because rungs 6 8 taught you there is essentially one safety core (majority overlap plus "newer reign wins") that any correct design must contain.

Postgres streaming replication: rung 2, all grown up.

Postgres is the reminder that most of the world's replicated data does not run on consensus, it runs on single leader replication, rung 2, engineered to a very high standard.
Leader: one primary accepts all writes. It streams its write ahead log (WAL), the physical byte level change log, to replicas, which replay it. This is rung 2's "one node decides the order of writes; everyone else replays its diary," with the diary being the WAL.
The sync/async dial: rung 2 presented synchronous vs asynchronous followers as a design fork. Postgres makes it a per transaction setting: synchronous commit controls how far a commit must propagate before the client gets an acknowledgment, from "not even flushed locally yet" through "flushed on the primary" up to "applied and visible on a synchronous standby." One application can run its money moving transactions at the strict end and its logging inserts at the loose end, on the same database. This is the durability vs latency tradeoff turned into a knob.
Replication slots: the primary tracks each replica's position in the WAL and retains WAL segments until the replica has consumed them, so a slow or briefly disconnected follower can catch up without a full re clone. This is the bookkeeping that makes rung 2's "set up a new follower from a snapshot, then replay the log from that point" robust in practice.
Lag anomalies, alive and well: reads on an async replica are exactly rung 3. A user who writes to the primary and immediately reads from a replica can miss their own write; two successive reads load balanced across replicas can go backwards in time. Every mitigation from rung 3, read from primary for recent writers, session pinning, LSN gated reads (wait until the replica has replayed past the log position of your write), is a technique Postgres operators actually deploy.
Failover, the missing consensus: core Postgres does not elect leaders. Promotion of a standby is an external decision, made by an operator or by tooling built around Postgres. And that is precisely where rung 2's failover horror stories and rung 9's split brain live: if the failover tooling promotes a standby while the old primary is merely partitioned, not dead, you have two primaries accepting writes. Mature HA setups therefore bring the ladder's upper rungs back in from outside: they use a consensus store to elect the primary and a lease/fencing discipline so an old primary is prevented from taking writes (up to and including STONITH, powering off the old node). The pattern to internalize: the database does rung 2; something else must do rungs 6 and 9 around it.

The architectural lesson from Postgres: single leader replication with no built in consensus is not a deficiency, it is a division of labor. The database optimizes the data path; the comparatively rare, comparatively slow act of choosing a leader is delegated to a small consensus system. Which is exactly the decision frame at the end of this lesson.

Kafka ISR: a quorum whose membership is itself managed.

Kafka replicates each topic partition across brokers, and its design is the most instructive hybrid on the list, leader based like rung 2, quorum acknowledged like rung 5, with a commit index like rung 7 and an availability trapdoor that reprises rung 2's failover pathology.
Leader: each partition has one leader broker; producers send to it and (traditionally) consumers fetch from it. Followers replicate by fetching the leader's log, same shape as rung 2.
The ISR: the leader tracks its in sync replicas, the followers that are caught up (within a configured staleness bound). Crucially, the ISR is dynamic: a follower that falls behind is removed from the set; when it catches up, it rejoins. Compare with Raft, where the voting membership is fixed until an explicit configuration change (rung 7's membership change machinery). Kafka instead shrinks the acknowledgment set on the fly, which keeps writes fast when a replica is sick, at the price of subtler durability reasoning.
The write quorum: a producer setting means the leader acknowledges only after all current ISR members have the record. The broker side floor min.insync.replicas says the ISR must contain at least that many members for such writes to be accepted at all. Together they form rung 5's W: "this write is not acknowledged until W replicas have it", with the twist that the set being counted can shrink. If the ISR shrinks below the floor, Kafka refuses acknowledged writes rather than silently weakening the guarantee: choosing consistency over availability, explicitly.
High water mark = commit index: the high water mark is the offset up to which all ISR members have replicated. Consumers (by default) can only read up to it. That is rung 7's commit index wearing a Kafka costume: the boundary between "replicated enough to survive a leader failure" and "exists only on some nodes and may be rewritten." On leader failover, log entries beyond the high water mark on the old leader can be discarded, exactly as uncommitted Raft entries can be overwritten.
Unclean leader election, the trapdoor: if every ISR member is gone, Kafka faces rung 2's cruel failover choice. Wait for an ISR member to return (unavailable, but no acknowledged write is lost) or promote an out of sync replica (available again, but acknowledged writes that only lived on the dead ISR members are gone). The setting unclean.leader.election.enable names the tradeoff and defaults to the safe side. There is no third option, rungs 1 through 9 told you why.
Epochs as fences: Kafka stamps leadership generations with epoch numbers (leader epochs for partitions, producer epochs for idempotent/transactional producers). Requests carrying a stale epoch are rejected, rung 9's fencing tokens, embedded in the protocol. And Kafka's own controller, the component that decides partition leadership, runs on a Raft based metadata quorum (KRaft) in modern deployments, having historically used ZooKeeper: consensus at the control plane, leader plus ISR on the data plane.

The architectural lesson from Kafka: you can build a high throughput data path that does not run a full consensus protocol per record, by pairing a cheap leader based data plane with a consensus backed control plane that decides who leads and fences the deposed. Keep this pattern in your pocket, it is the most common shape of "consensus in production."

The comparison, side by side.

The same three questions, leader, quorum, fence, fully characterize four systems that look nothing alike on the surface.

Each production system is a bundle of specific rungs, and the dotted lines mark the rungs a system leaves for YOU to supply.
Common misconception: "We use ZooKeeper/etcd for locks, so our critical section is safe." No. The consensus service guarantees agreement about who holds the lock, it cannot stop a paused, stale process from acting as if it still holds it. Rung 9's scenario (GC pause outlives the session, old holder wakes up and writes) applies to every coordination service ever built, because it is a property of the client's execution, not of the service. Safety requires the downstream resource to check a fencing token (zxid, etcd revision, epoch). If your storage layer cannot reject stale tokens, your "distributed lock" is an optimization for reducing contention, not a correctness mechanism.

The architect's decision frame.

With the four dissections done, here is the judgment layer, the part interviews and design reviews actually probe.

1. Do you need consensus at all? Consensus is for when the cost of two nodes disagreeing is catastrophic and automatic: leader election, distributed locks, cluster membership, configuration that everything else depends on. It is not for your business data path, quorum round trips per operation and small state limits make that a losing proposition. Most applications need consensus only indirectly: their database's HA tooling uses it, their Kubernetes cluster runs on it, their Kafka controller runs on it.

2. Single leader DB, quorum store, or consensus system?
Single leader database (Postgres et al.): the default for transactional business data. Strongest single node semantics, mature tooling, and rung 3's lag mitigations are well understood. Accept that failover is the fragile moment and invest there.
Leaderless/quorum store (Dynamo style, rung 4 5): when write availability across failures and partitions matters more than strict ordering, and your data model tolerates conflict resolution. Accept sloppy semantics; do not pretend W+R N gives you linearizability (rung 5 told you why it does not).
Consensus system (etcd/ZooKeeper): for the small, critical coordination state, and almost nothing else.

3. Keep consensus out of the hot path. The Kafka pattern generalizes: run consensus at the control plane (who leads, what is the config, who holds the lease), and let the data plane be a cheaper leader based or quorum based pipeline that the control plane supervises and fences. If you find a design where every user request transits a Raft quorum, ask hard whether the request data truly needs consensus grade agreement, or whether only the leadership over that data does.

Route the decision by data criticality and write pattern, and notice consensus appears twice: once as a store, once as the hidden supervisor of every other option.

The workflow (copy this).

This is the repeatable procedure for reading any replicated system's documentation, the one this whole ladder was building toward. Run it whenever you evaluate a new database, queue, or coordination service.
Find the leader. Search the docs for: leader, primary, master, coordinator. Determine: is there one per cluster, one per shard/partition, or none (leaderless)? becomes verify: you can state in one sentence who serializes writes for a given key.
Find the reign counter. Search for: term, epoch, generation, ballot, view, timeline. If it exists, the system knows how to depose stale leaders; note where old reign requests get rejected. If you cannot find one, treat failover claims with suspicion. becomes verify: you can name the field and who checks it.
Find the commit rule. Search for: ack, quorum, ISR, majority, commit, high water mark, synchronous commit style dials. Determine exactly what must happen before the client is told "written." becomes verify: you can answer "if the leader dies one millisecond after acking my write, is it durable?" with yes/no/depends on setting, and name the setting.
Find the read path. Ask: do reads go through the same machinery as writes (linearizable), or can they be served from any replica (stale)? Which is the default? becomes verify: you can name the rung 3 anomalies possible under the default config.
Find the fence. Ask: when the system hands out a lock/lease/leadership, what monotonic number accompanies it, and which component rejects stale numbers? If the answer is "the client is expected to behave," you have found the gap you must close. becomes verify: you can describe the stale holder scenario and point to the line of defense.
Find the trapdoors. Search for the availability escape hatches: unclean/forced election, sloppy quorum, async fallback, "allow stale." Each one is a documented trade of a rung level guarantee for uptime. becomes verify: you can say which guarantee each trapdoor sells and what the failure story looks like.
Write it down as a dissection sheet (next section) while it is fresh. The discipline of filling every row is what catches the gap you would otherwise discover in an incident.

Produce the artifact.

Produce a system dissection sheet for one real system not covered above, good candidates: MongoDB replica sets, Redis Sentinel/Cluster, CockroachDB, Consul, RabbitMQ quorum queues, NATS JetStream. Use the system's official documentation as your source, and refuse to leave a cell blank, "the docs don't say" is itself a finding worth writing down.

Template (markdown table, one sheet per system):

Acceptance criteria for the artifact:
Every row cites where in the docs you found the answer (page/section name).
The "can acked writes be lost" row names concrete settings, not vibes.
The verdict row makes a falsifiable claim ("I would not use X for distributed locking without a downstream fence, because.").

Do two sheets and compare them side by side, and you will feel the decoder ring click: different vocabulary, same nine rungs.

Pitfalls.
Trusting a lock without a fence. The most consequential production mistake in this space. ZooKeeper/etcd/Redis based locks all share it: the coordination service's opinion about lock ownership cannot bind a paused client. The check must live in the resource being protected. (Rung 9, always rung 9.)
Reading "quorum" as "linearizable." Kafka, Dynamo style W+R N, and Mongo style write concerns all describe durability quorums. Rung 5 showed the gap between quorum overlap and linearizability; do not assume the marketing term closes it.
Assuming replicas are read equivalent. Postgres async replicas, etcd serializable reads, and ZooKeeper's locally served reads all reintroduce rung 3's anomalies. If the read path bypasses the commit machinery, budget for staleness or gate reads on a log position.
Confusing the control plane's guarantees with the data plane's. "Kafka uses Raft" (via KRaft) is true of its metadata. Your records live under leader+ISR rules, whose guarantees are set by acks and min.insync.replicas, not by Raft.
Treating failover as free because it is automatic. Automatic election shrinks the outage window, but every failover is still a run of rung 6 (who wins?) plus rung 2 (what un replicated writes die?) plus rung 9 (is the old leader fenced?). Rehearse it; do not discover the answers in production.
Putting big or hot data in the consensus store. etcd and ZooKeeper are sized and tuned for coordination state. Using them as a general database saturates the quorum path and destabilizes the thing your whole platform leans on.
Ignoring the trapdoor settings until an incident flips them. unclean.leader.election.enable, forced promotion scripts, sloppy quorum modes: decide your position on each before the 3 a.m. page, and write it down.

Terms used.
ISR (in sync replicas): Kafka's dynamically maintained set of followers considered caught up with the partition leader; the acknowledgment set for.
High water mark: the partition offset up to which all ISR members have replicated; Kafka's commit index, consumers read only up to it by default.
min.insync.replicas: broker/topic setting: the minimum ISR size required for writes to be accepted; the floor of Kafka's write quorum.
Unclean leader election: electing a non ISR (out of date) replica as partition leader; restores availability at the cost of acknowledged writes.
ZAB: ZooKeeper Atomic Broadcast, ZooKeeper's leader based replication protocol; plays the role Raft plays in etcd.
zxid: ZooKeeper's 64 bit transaction id: epoch in the high bits, per epoch counter in the low bits; totally orders all state changes and doubles as a fencing token.
Ephemeral znode: a ZooKeeper node deleted automatically when its creating session ends; building block for locks and leader election recipes.
WAL (write ahead log): Postgres's physical change log; the "diary" shipped to standbys in streaming replication.
synchronous commit: Postgres setting (per transaction capable) choosing how far a commit propagates before acknowledgment, the sync/async dial from rung 2.
Replication slot: primary side bookkeeping that retains WAL until a given replica has consumed it.
STONITH: "shoot the other node in the head", forcibly powering off a possibly alive old primary so it cannot cause split brain.
Control plane vs data plane: the machinery that decides who leads and what the config is (small, consensus grade) vs the machinery that moves the data (big, cheaper guarantees).
KRaft: Kafka's Raft based metadata/controller quorum, replacing the historical ZooKeeper dependency for the control plane.

Going deeper.
Kleppmann, DDIA ch. 9, the canonical treatment of linearizability, the lock/fencing discussion, and how ZooKeeper style total order broadcast relates to consensus. Read it now that you have the ladder; it will read like a summary.
Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm", reread section by section and annotate each mechanism with the etcd behavior it explains. The paper becomes an etcd operations manual.
Lamport, "Paxos Made Simple", after this lesson, reread with the question "what does Multi Paxos share with ZAB and Raft?" and watch the single safety core surface in all three.
Kleppmann, "How to do distributed locking" (blog essay), the fencing token argument applied to a real lock implementation debate; the sharpest short piece on rung 9 in the wild.
The systems' own docs: etcd's API guarantees documentation; the ZooKeeper programmer's guide (recipes chapter); the Postgres high availability chapter; Kafka's replication design documentation. Read each with the dissection sheet open, that is the exercise.
Next ladders from here: transactions and isolation levels (DDIA ch. 7), linearizability vs causal consistency in depth, and CRDTs for the coordination free end of the spectrum.

Check yourself.
For each of the four systems, name its term/epoch analogue and the component that rejects stale reign requests. Which of the four leaves the most fencing work to you?
A producer writes to Kafka with, replication factor 3. The write is acknowledged; the leader then crashes. Under what condition is the write safe, and what setting could still lose it?
Your app writes to Postgres, then immediately reads from an async replica and sometimes misses its own write. Name the anomaly, the rung it comes from, and two concrete mitigations.
Why is "we hold a ZooKeeper lock" insufficient to protect a shared file store, and what exactly must the file store do to close the gap?
A teammate proposes routing every user request through etcd "for consistency." Give the two part argument (cost and scope) for why that is the wrong layer, and describe the control plane/data plane split you would propose instead.

Answers
etcd: Raft term, enforced inside Raft, peers reject old term RPCs. ZooKeeper: ZAB epoch (high bits of the zxid), enforced by the ensemble rejecting old epoch proposals. Postgres: nothing built in for promotion safety, external HA tooling must supply fencing (this is the one that leaves the most to you, alongside ZooKeeper's client side lock fencing). Kafka: leader epoch (and producer epoch), enforced by brokers rejecting stale epoch requests. Best answers note two gaps: Postgres has no internal fence at all, and ZooKeeper fences its own protocol but not your downstream resources.
Acknowledgment required all current ISR members (at least 2) to have the record, so at least one surviving ISR member has it, and electing a new leader from the ISR preserves it. It can still be lost if all ISR members fail and unclean.leader.election.enable allows a non ISR replica, which never saw the write, to become leader.
Read your writes violation (rung 3, replication lag). Mitigations: route that user's reads to the primary for a window after their write; pin the session to one replica; gate reads on a WAL position, wait until the replica has replayed past the LSN of the user's commit before serving the read.
The lock only records ZooKeeper's view of ownership. The client can stall (GC pause, VM freeze), its session can expire, another client can acquire the lock, and the first client resumes acting on a lock it no longer holds. The file store must require a fencing token (e.g., the lock's zxid) with every request and reject any request whose token is lower than the highest it has already seen.
Cost: every etcd write is a quorum round trip and etcd is sized for small coordination state, putting the request path through it caps throughput at the consensus quorum and endangers everything else that depends on etcd. Scope: user request data does not need consensus grade agreement; only leadership and configuration over the serving system does. Proposal: keep consensus in the control plane (elect the serving leader, hold leases, issue fencing tokens via etcd), and run the data path as a leader based pipeline that the control plane supervises and fences, the Kafka/KRaft pattern.

TL;DR.
Every production system answers three questions: where is the leader, what is the quorum, where is the fence. Systems that dodge one are telling you where they will fail.
etcd = Raft, literally: terms, majority commit, linearizable writes; use it only for small coordination state; opt in local reads are stale.
ZooKeeper = ZAB: epochs ≈ terms, zxids totally order the log; ephemeral nodes give locks and elections, but a ZK lock still needs a fencing token (the zxid) checked by the resource.
Postgres streaming = rung 2 at industrial strength: WAL shipping, synchronous commit as a per transaction sync/async dial, replication slots; async replicas exhibit every rung 3 anomaly; leader election and fencing must come from outside.
Kafka = leader + dynamic quorum: ISR is the ack set, + min.insync.replicas is W, the high water mark is the commit index, leader/producer epochs are fences, and unclean leader election is the documented trapdoor that trades acked writes for availability.
Consensus belongs in the control plane (who leads, who holds the lease); keep it out of the per request hot path.
Locks from any coordination service are advisory until the downstream resource checks a monotonic token.
When evaluating a new system, fill in the dissection sheet, leader, reign counter, commit rule, read path, fence, trapdoors, and refuse to leave a row blank.


Part 15. Debug.

Consensus & Replication: Debugging at Staff Level.
The bug is almost never inside one node, it's a disagreement between nodes about who leads, what committed, and what time it is. Debug the relationship, not the machine, and mitigate the divergence before you root cause it.

Debugging replication is unlike debugging a single process in one decisive way: there is no single place where the truth lives. A crashed service leaves a stack trace; a divergent cluster leaves five machines each holding a different, internally consistent, sincerely believed version of events. The skill is not "find the broken node", often no node is broken in isolation, it's reconstructing the timeline of who believed what, when, from evidence scattered across machines whose clocks you don't fully trust. This page is the playbook for doing that under pressure. It assumes you know the ladder in concepts and have the instruments in tools wired up.

How this layer fails.

Replication failures cluster into a recognizable taxonomy. Learn the shapes and you'll classify an incident in its first minute instead of its first hour.
Stale reads (lag anomalies). The most common by far, and usually not a bug at all, a read routed to an async follower that's behind returns the recent past. Presents as "my write disappeared," "the count went backwards," "I saw the reply before the comment." These are rung 3's read your writes, monotonic reads, and consistent prefix violations. Benign in mechanism, alarming in symptom; the first job is to recognize it's expected lag, not lost data.
Lost acknowledged writes. A write the client was told succeeded is gone. The classic cause is rung 2's failover trap: an async leader acked a write, died before the follower received it, and a follower with no knowledge of that write got promoted. Also arises from Kafka unclean leader election and from quorum systems where a write partially succeeded and was never repaired. This is the genuinely dangerous class, durability was violated, and the fix is usually a config that traded it away.
Split brain (undeclared multi writer). Two nodes simultaneously act as the exclusive role, both touch shared state, and their histories diverge with no principled merge. Presents as data that "can't exist" (two different values for a key that should have one), constraint violations, or reconciliation nightmares. The mechanism is rung 9: a stale leader that never learned it was deposed, or a partition that let two sides each elect.
Election storms (leadership flapping). Leadership churns repeatedly, each election costing an unavailability window. Presents as intermittent write failures and periodic latency spikes with no obvious trigger. The root cause is almost always upstream: disk fsync latency spiking past the heartbeat/election timeout, a lossy link, or an overloaded leader missing heartbeats. The consensus layer is the victim, not the villain.
Stuck / no progress clusters. The cluster is up but commits nothing, no leader can be elected (lost quorum: too many nodes down to form a majority), or dueling proposers (rung 8's Paxos liveness gap) keep pre empting each other, or a config change split the cluster into two disjoint majorities (rung 7's membership change hazard). Presents as writes hanging forever while nodes look individually healthy.
Silent divergence. Replicas drift apart without erroring, last write wins quietly discarded a concurrent update (rung 4), a quorum read hit a read repair race, or bit rot went uncaught. The scariest class because there's no symptom until someone notices two replicas disagree, long after the causing event.

The triage sequence.

The first fifteen minutes have an order, and the order encodes what's cheap to check and what's catastrophic to miss.

First: is there exactly one leader, agreed by a majority? Fan the status probe across every node and diff role + term/epoch. This is first because split brain is the most damaging failure and the fastest to confirm or rule out, one glance at "four nodes say leader=3/term=12, one says leader=1/term=11" and you've found both a split brain and its stale node. If two nodes claim leadership in different terms, stop triaging and jump to mitigation (fence the stale writer), divergence is actively accruing while you read logs. If exactly one leader is agreed, you've ruled out the scary class and can breathe.

Second: is leadership stable over time, or flapping? Look at the leader change counter and the term number trajectory over the last hour. This is second because a flapping cluster produces every other symptom, stale reads, write failures, latency spikes, as downstream noise, and chasing those symptoms while leadership thrashes is chasing shadows. A climbing term count reframes the whole incident from "random write failures" to "election storm," which is a different investigation. If it's flapping, pivot immediately to why (next: disk and network).

Third: how far behind is each follower, and which one served the bad read? Now, and only now, having established leadership is singular and stable, pull lag metrics and, if you have it, the trace for the specific bad request. This is third because stale reads are the highest frequency complaint but the lowest severity cause; you check it after ruling out the two catastrophic classes, because a stale read on a healthy single leader cluster is expected behavior (rung 3) and the "fix" is routing, not panic.

The logic of the order: check the rare but catastrophic before the common but benign, because the cost of missing a split brain for ten minutes dwarfs the cost of taking ten minutes to confirm a stale read. You spend early minutes buying certainty about the dangerous classes, then descend to the likely but survivable one.

Localizing the fault.

The search space is "which node, which link, which moment", and the leverage is that every replication tool lets you diff members against each other to cut it in half.
Bisect by node via the fan out diff. The single most powerful cut: fan the status probe across all members and split them into "agrees with the majority" and "doesn't." The odd one out, wrong term, stale leader belief, log index frozen while others advance, is very often your culprit, and you've gone from N suspects to one in a single command. The bug is a disagreement, so the diagnostic is a diff.
Bisect by layer: consensus service vs the resource it protects. When something is wrong, ask which side of the fence. Is the consensus service (etcd/ZooKeeper) itself confused, no agreed leader, churning term, or is it healthy and picking one leader cleanly while the downstream resource (storage, DB) is the thing accepting stale writes? These are opposite bugs with opposite fixes. The consensus layer's own status probe answers this in one look: a clean, stable leader there means the bug is below the fence (missing/broken fencing token), not in consensus.
Bisect by time: zoom out before you zoom in. Replication incidents have a "before" that is the actual cause and a "now" that is only the symptom. Widen the window to yesterday and look for the ramp: the config change, the traffic increase, the disk that began degrading, the deploy. The step change in a metric localizes the cause in time, which usually localizes it in change, and "what changed at 14:03" is a far smaller search space than "what's wrong now."
Bisect the write path with a trace. For a single bad read/write, a distributed trace tells you exactly which replica served it and where in leader becomes followers becomes commit the latency or wrong answer entered. That converts "the cluster is stale" (whole system suspect) into "this read hit replica 4, which is 8 seconds behind" (one node, one cause).
Bisect by unit to separate durability from staleness. When lag is high, split the question by measurement unit: is the bytes/entries gap growing (durability risk, data not yet replicated) or is the replay gap the problem (data received but not applied)? Postgres's separate sent/flushed/replayed positions make this cut directly, a flushed but not replayed gap fingers a stuck replay (a long read query blocking it), not a network problem.

The hard bugs.

These are the ones that eat days. Each has a signature and a cornering technique.

The stale leader that won't die (split brain by belief). A leader from an old term, frozen by a GC pause or an asymmetric partition, resumes and keeps serving writes convinced it's still in charge. Why it's hard: the node reports itself perfectly healthy, its whole problem is that it doesn't know it's deposed, so it can't tell you. How a staff engineer corners it: never trust a node's self report; the cross node term diff exposes it instantly (it's the one node in an old term). Then check whether its writes are actually landing downstream, if the fencing token is working, the stale leader is harmless noise (it believes, but its writes are rejected); if its writes are landing, you have real divergence and the fence is broken or absent. The bug isn't the stale belief (unpreventable), it's the missing rejection at the resource.

The election storm hiding a slow disk. Leadership flaps every few minutes; each election blips write availability. Why it's hard: the symptom (intermittent write failures) points at the network or the consensus layer, so teams tune election timeouts and swap NICs while the real culprit sits one layer down. How a staff engineer corners it: overlay leader change count against disk fsync/commit latency on one time axis. The heartbeat is a disk write; when fsync stalls past the election timeout, followers assume death and elect. The overlay makes the mechanism undeniable, every election spike sits directly on a fsync spike, and the fix is faster storage or a timeout tuned to the disk's real p99, not anything in the network.

The disappearing acknowledged write (the failover heisenbug). A write acked as durable vanishes after a failover. Why it's hard: it's timing dependent and prod only, it needs the leader to die in the exact window after acking async but before the follower received, so it never reproduces on demand and never in a calm test. How a staff engineer corners it: stop trying to reproduce it live and instead manufacture the window with fault injection, ack a write, immediately kill the leader before replication, promote a follower, confirm the write is gone. That turns a once a quarter mystery into a repeatable lab result, and the fix is architectural (synchronous/quorum commit for writes that must survive failover, or accepting the durability tradeoff explicitly), not a patch.

Dueling proposers / the stuck but healthy cluster (liveness gap). Every node is up, quorum exists, yet nothing commits. Why it's hard: health checks are all green; there's no error, just silence, so monitoring built around "is the node up" sees nothing wrong. How a staff engineer corners it: watch the commit index, if it's frozen while nodes are individually healthy, you have a liveness failure, not a crash. In Paxos family systems, suspect dueling proposers (rung 8: two proposers pre empting each other forever) and look for the stable leader mechanism to have failed. In Raft, suspect a botched membership change that split the cluster into two disjoint majorities (rung 7), check whether the config the nodes are running actually agrees. The tell is always "healthy nodes, frozen progress."

Silent LWW divergence (the bug with no symptom). Two replicas hold different values for a key that should have one, and nothing errored, last write wins quietly discarded a concurrent update (rung 4) based on a timestamp comparison, possibly using skewed clocks. Why it's hard: there's no failure event to trace back from; you discover it during an unrelated audit, weeks late, with the causing write long gone. How a staff engineer corners it: you mostly prevent rather than cure, anti entropy and read repair surface divergence, version vectors (rather than wall clock LWW) distinguish concurrent from causal so nothing is silently dropped, and a consistency checker in pre prod catches the class before it ships. Post hoc, the only handle is comparing replica contents directly and reconstructing causality from whatever versioning metadata survives.

False trails.

Symptoms that reliably send people at the wrong cause:
"Data disappeared" becomes assuming data loss. Ninety percent of the time it's a stale read off a lagging async replica (rung 3), the data is fine, sitting on the leader; the read was just routed to a follower behind. Check which replica served the read before you declare a durability incident. Real loss is rare; stale reads are hourly.
"The network is flaky" becomes tuning the network during an election storm. The election storm's real cause is usually the disk (fsync past the heartbeat timeout), not the network. The network gets blamed because "followers thought the leader died" sounds like packet loss. Overlay disk latency before touching a NIC.
"The clocks are synced, so it can't be a timing bug" becomes trusting time for correctness. Perfect NTP sync does not prevent split brain, a GC or hypervisor pause freezes the process mid instruction while the clock keeps running, and the process resumes convinced no time passed (rung 9). Good clocks explain a class of bugs but never license trusting time for correctness. The pause, not the clock, is the villain.
"The consensus service elected one leader, so we're safe" becomes forgetting the fence. etcd/ZooKeeper correctly picking one leader is necessary but not sufficient; if the downstream resource doesn't validate fencing tokens, a stale holder still corrupts it. Teams verify the lock service (which works) and never test that the protected resource rejects stale tokens (rung 9's exact gap).
"Quorum reads/writes, therefore linearizable" becomes assuming W+R N buys consistency. Overlap guarantees the read set touches a node with the latest write; it does not guarantee you read that value under concurrent writes with LWW, partial write failures, or read repair races (rung 5's limits). "Usually latest" is not "always latest," and the gap is where the bug lives.
"One node is slow, that's the problem" becomes treating a symptom as the cause. A lagging replica is often downstream of the real issue, a leader flooding writes faster than physics allows, a saturated link, or a long read query blocking replay. Bisect by unit (received vs applied) before you blame the slow node itself.

When to stop debugging.

Root causing and stabilizing are different jobs, and a staff engineer knows when to switch. The moment divergence is actively accruing, two leaders both landing writes, replicas drifting apart in real time, you stop root causing and mitigate, because every minute of investigation is another minute of corruption you'll have to reconcile later. Understanding why the second leader emerged is worthless if, while you understand it, the two histories grow another thousand conflicting writes.

The mitigate first / rollback first calls:
Split brain in progress becomes fence or fence off immediately. Kill or isolate the stale writer (STONITH, revoke its lease, block it at the resource) to stop divergence now. If a recent deploy or config change caused it, roll that change back, a fast rollback to a known good state usually beats a slow forward fix under active corruption.
Election storm becomes widen the timeout / shed load to stabilize, then diagnose. Get leadership to hold still (raise the election timeout above the disk's real p99, or reduce write load) so the cluster is available while you find the slow disk at leisure. A flapping cluster can't even be reliably observed; stabilizing it is a prerequisite to diagnosis, not a substitute for it.
Lost write / durability incident becomes stop the bleeding, then investigate. Fail traffic away from the suspect path, freeze failovers, and switch durability critical writes to synchronous/quorum commit before you reconstruct exactly which writes were lost.

Preserve evidence while you stabilize, this is the discipline that separates a clean recovery from a blind one. Before you kill the stale node, snapshot its state and its logs, it holds the only copy of the writes it accepted while split, and you'll need them to reconcile. Capture the metric window (screenshot or export the overlay dashboard around the incident) before retention ages it out. Grab the divergent replicas' contents before any repair process overwrites them. The instinct under pressure is to nuke the bad node and move on; the staff move is to quarantine it, remove it from service so it stops causing harm, but keep it intact so it can still testify. You mitigate to stop the harm and preserve to enable the post mortem, and a rushed mitigation that destroys the evidence turns one incident into two.

The judgment in one line: stabilize when the cost of continued divergence exceeds the value of understanding it in the moment, which, for anything actively corrupting shared state, is almost immediately, and never let the stabilization erase the record you'll need to make it never happen again.

See also.
Tools, the instruments this playbook drives: status probes, lag metrics, election counters, fault injection, consistency checkers.
Concepts, the ten rung ladder whose failure modes this page diagnoses.
Failover lesson, the anatomy of the lost acknowledged write trap.
Fencing lesson, why split brain is a belief problem and fencing is the only cure.
Real systems mapping, how these failures show up specifically in etcd, ZooKeeper, Postgres, and Kafka.
Incident response, the broader mitigate first, preserve evidence discipline this page applies to replication.
SRE and reliability engineering, the operational frame around failover rehearsal and error budgets.
Distributed systems, the failure model foundations underneath all of it.


Part 16. Tools.

Consensus & Replication: Tools.
The instruments a staff engineer keeps within reach when the question is "who is the leader, what has committed, and how far behind is everyone else", and the ones you wish you had wired up before the pager went off.

You cannot debug what you cannot see, and replication is the layer where "seeing" is genuinely hard: the truth is smeared across N machines that each hold a slightly different opinion about reality, and the interesting failures live in the disagreements between those opinions, not inside any single node. A single machine profiler shows you one process's soul. Here, no single vantage point tells the truth, the fault is almost always relational ("leader thinks it's leader; a majority disagrees"), so your tools are the ones that let you stand outside the cluster and compare its members. This page is that instrument panel. Every rung of the ladder shows up here as something you can measure.

The toolbox at a glance.

Core tools, deeply.

The consensus service's own status probe.

What it is. Every real consensus system ships a way to ask a single node "what do you currently believe?", etcd's endpoint status and endpoint health subcommands, ZooKeeper's four letter word admin commands (ruok, stat, mntr, srvr), Kafka's topic describe against the controller. Each returns that node's local view: its role, its term or epoch, its log/commit position, whether it can see a leader.

How a staff engineer actually uses it. The tutorial move is to run it against one endpoint and read the answer. The staff move is to run it against every member at once and diff the answers, because the single most valuable fact in a replication incident is whether the members agree. Point the probe at all N nodes in a tight loop and lay the results side by side: if four nodes name node 3 as leader in term 12 and one node still names node 1 as leader in term 11, you have found your split brain and your stale node in one glance, you didn't diagnose a node, you diagnosed a disagreement. The commit/log index across members is your second column: it tells you who is caught up and who is a time traveler from the recent past (rung 3). This "fan out, then diff" habit is the through line of every tool on this page.

One power move. Watch the term/epoch number over time, not just its current value. A term that climbs steadily, 11, 14, 19, 27 over ten minutes, is a cluster that keeps electing and re electing because something (slow disk, network flakiness, an overloaded leader missing heartbeats) keeps knocking the leader down. The rate of term increase is a health metric in disguise, and it points at the cause long before the symptom (intermittent write unavailability) is legible.

Blind spot. It reports belief, not truth. A node cheerfully tells you "I am the leader, term 11" while the rest of the world has moved to term 12 without it, that's the exact stale leader belief rung 9 warns about, and the probe cannot detect it from inside the node, because the node's whole problem is that it doesn't know. Only the cross node diff exposes the lie. Never trust one node's self report as ground truth about the cluster.

Replication lag metrics.

What it is. A per follower measure of how far behind the leader it is. Postgres exposes this precisely in the pg stat replication view (sent vs write vs flush vs replay positions per standby, and the write lag/flush lag/replay lag time intervals), Kafka exposes replica lag and consumer lag against the high water mark, and most systems expose a "replica N entries/bytes/seconds behind" gauge.

How a staff engineer actually uses it. You learn the shape of healthy lag for your system in calm weather so the abnormal shape is obvious under stress. Lag is never zero on async replicas and that's fine; what matters is the second derivative. Steady small lag is health. Lag that grows monotonically means a follower is receiving slower than the leader is producing, it will never catch up on its own, and if you fail over to it you lose every un replayed write (the rung 2 failover trap). Lag measured in seconds is what your users feel (the stale read); lag measured in bytes/entries is what your durability depends on (how much you'd lose on failover). A staff engineer watches both and knows they answer different questions.

One power move. Distinguish the transport stages. Postgres hands you sent becomes written becomes flushed becomes replayed as separate positions per standby; the gap between flushed and replayed is a smoking gun that the standby received the data fine but is stuck applying it, usually a long running read query on the standby blocking WAL replay, or replay itself being CPU/IO bound. That single distinction turns "the replica is behind" (useless) into "the replica has the data but can't apply it because query X holds a conflicting lock" (actionable).

Blind spot. Lag tells you distance, never direction of causation. A replica pinned at high lag could be a slow replica, a saturated network link, a leader flooding writes faster than physics allows, or a replica busy serving reads. And lag is silent about split brain entirely, two leaders can each show perfectly healthy zero lag to their own followers while diverging from each other. Lag is a within one leader's world metric.

Leader change and election counters.

What it is. A monotonic counter of how many times leadership has changed (etcd surfaces a leader changes seen counter; Kafka surfaces ISR shrink/expand rates and leader election counts; ZooKeeper epoch increments serve the same role), ideally graphed over time.

How a staff engineer actually uses it. This is your flapping detector, and flapping is the most under diagnosed replication pathology in production. Systems don't only fail by stopping, they fail by thrashing: electing a leader, losing it to a missed heartbeat, electing another, and paying the full unavailability cost of an election (during which no writes commit) on every cycle. A flat leader change line is a boring, healthy cluster. A staircase is a cluster whose real problem is upstream, disk fsync latency spiking past the heartbeat timeout, a network with periodic loss, or a leader so overloaded it can't heartbeat on time. The counter doesn't name the cause but it reframes the incident from "occasional write failures" to "chronic election storm," which is a completely different (and correct) investigation.

One power move. Overlay leader changes against fsync/commit latency (etcd exposes WAL fsync duration; Postgres and Kafka expose disk commit timing). Election storms driven by slow disk are astonishingly common, the heartbeat is a disk write, the disk stalls past the election timeout, followers assume the leader died, and you get a spurious election that a faster disk would have entirely prevented. The overlay makes that mechanism visible in one chart and saves you from "fixing" the network when the villain was the disk.

Blind spot. The counter tells you that leadership churned, never why, and a low count can still hide a very bad single event (one 90 second election during a partition dwarfs the impact of ten clean 200ms ones). Pair it with duration, not just frequency.

The time series stack (Prometheus + Grafana or equivalent).

What it is. The substrate that ingests every metric above from every node and lets you overlay them on one timeline. Not glamorous; utterly load bearing.

How a staff engineer actually uses it. The single skill that separates a fast replication debugger from a slow one is reading N nodes on one shared time axis. The bug is a relationship between machines, so the tool has to render the relationship: leader term on top, per follower lag beneath, election counter beneath that, disk fsync latency at the bottom, all sharing an x axis. When the disk latency spike, the election, and the lag cliff line up at the same instant, the causal story writes itself. Any single node's dashboard would have shown you a symptom; only the overlay shows you the sequence.

One power move. Build the overlay dashboard before the incident (see "Setup that pays rent") and, when paged, always widen the time window first, zoom out to yesterday before you zoom in. Replication problems have a "before" that is the actual cause (the config change, the traffic ramp, the disk that started degrading) and a "now" that is only the symptom. The instinct to zoom into the current spike hides the ramp that caused it.

Blind spot. Metrics are sampled and aggregated; a 15 second scrape interval cannot see a 3 second GC pause that expired a lease, and a p99 gauge hides the one request that violated linearizability. Metrics find chronic and statistical problems. For the single decisive event you need logs and traces, not gauges.

The linearizability / consistency checker (Jepsen).

What it is. A harness, Jepsen is the canonical one, with Knossos and Elle as its consistency checking cores, that hammers a distributed system with concurrent operations while injecting partitions, records a history of what was requested and what was returned, and then searches that history for an ordering that would satisfy the claimed guarantee. If no such ordering exists, the system violated its promise, and you get a concrete counterexample.

How a staff engineer actually uses it. You reach for it in two moments: vetting a system (or a specific configuration of one) before you bet production data on its consistency claims, and reproducing a suspected correctness bug in a controlled harness where you can iterate. The staff insight is that consistency bugs are almost never reproducible by staring at code or by normal load testing, they require the adversarial concurrency plus partition that Jepsen manufactures on purpose. A vendor's "we're linearizable" is a claim; a green Jepsen run against your config and version is closer to evidence.

One power move. Test the configuration you actually run, not the vendor's demo. Most real world consistency losses aren't the algorithm being wrong, they're an operator choosing an availability favoring knob (an async commit mode, unclean leader election enabled, a quorum that doesn't actually satisfy W + R N) that trades away the guarantee. Point the checker at your exact settings and it will tell you what your settings actually promise, which is frequently weaker than what you assumed.

Blind spot. It is an existence/counterexample tool, not a proof: a clean run means "no violation found under the schedules I explored," never "guaranteed correct." Absence of a red result is weak evidence, especially for rare timing windows. And it's a pre production/lab instrument, you don't run Jepsen against live prod.

The fault injector.

What it is. The means to cause the conditions replication protocols exist to survive: partition the network ( to add loss/delay, iptables/firewall rules to sever links, including the crucial asymmetric partition where A reaches B but B can't reach A), freeze a process (SIGSTOP to simulate a GC or hypervisor pause), kill a node hard, or skew a clock.

How a staff engineer actually uses it. Failover code is the least tested code in most systems because it only runs during disasters, so a staff engineer manufactures the disaster on a schedule, in a controlled environment, and watches whether the failover is clean. The high value scenarios are the nasty ones the naive tests skip: the asymmetric partition (which breaks naive leader election that assumes reachability is symmetric), the process pause right at lease expiry (the rung 9 fencing test, does the downstream resource actually reject the stale token?), and the partition that heals while an old leader is still serving (does it step down on seeing the higher term?).

One power move. Deliberately create the two leaders at once condition and then verify the downstream resource, not the consensus service, rejects the stale writer. Teams test that etcd/ZooKeeper picks one leader (it does; that part is solid) and forget to test that the storage bucket or database actually validates fencing tokens. The bug rung 9 warns about lives in that gap, and only injecting a real split brain while watching the protected resource proves your fence is load bearing rather than decorative.

Blind spot. You can only inject faults you imagined. Injection builds confidence against your catalog of known failure modes; it is structurally blind to the novel one. It's a confidence builder and a regression net, not a discovery tool for unknown unknowns.

The clock / NTP view.

What it is. Per node clock offset and drift, from chrony or ntp, exported as a metric.

How a staff engineer actually uses it. The instant a lease, timeout, or split brain symptom appears, you check whether the machines even agree on what time it is, because a huge fraction of "impossible" replication bugs are one node's clock quietly drifting, making its lease expiry math wrong or its timeout fire early/late. You don't use wall clock agreement to build correctness (rung 9's entire lesson is that you can't), but a large offset is a fast, cheap explanation for otherwise baffling behavior.

One power move. Alert on clock offset crossing a fraction of your smallest safety critical interval (lease duration, election timeout) before it causes an incident, a node drifting toward half its lease duration is a fencing incident that hasn't happened yet.

Blind spot. Good clocks do not make a system correct, this is the deepest trap on the page. A perfectly synchronized cluster still split brains under a GC pause, because the pause freezes the process, not the clock, and it resumes convinced no time passed. Clocks explain a class of bugs; they never license you to trust time for correctness. That's what fencing tokens are for.

Choosing under pressure.

"Users say a write they just made disappeared / a read is stale." Consensus status probe first, fanned across all nodes, confirm there's one agreed leader and find which node is behind. Then lag metrics to quantify how far, and tracing to learn which replica served the bad read. Ninety percent of these are a read routed to a lagging async replica (rung 3), not data loss, the probe then lag sequence tells you which in under two minutes.

"The cluster is intermittently unavailable / latency spikes come and go." Leader change counter first, check for an election storm. If leadership is flapping, overlay disk fsync latency and heartbeat timing; the villain is usually slow disk or a flaky link starving heartbeats, not the consensus algorithm. If leadership is stable, it's a different problem (saturation, GC) and you pivot to node level profiling.

"I think we have two leaders / data is diverging." Fan the status probe across every node and diff term/epoch and role, split brain is visible the instant two nodes claim leadership in different terms. Then check the clock view (drift is a common trigger) and pull structured logs stamped with term + node id to reconstruct when the second leader emerged and what it touched. Do not try to merge divergent data before you've fenced the stale writer.

"We're about to adopt system X / change a consistency critical config." Reach for the linearizability checker against your exact version and config, plus fault injection for the failover paths. This is the one situation where the right move is a lab tool, not a production probe, you're buying evidence before you bet data on a claim.

Setup that pays rent.

The staff move is refusing to add instrumentation during the incident, mid outage is the worst possible time to discover you have no per node lag metric and no way to diff who thinks it's leader. Wire these up while it's boring:
Export the consensus internals to your metrics stack, per node. Term/epoch, leader identity, commit/log index, and leader change count from every member, not just an aggregate. The whole diagnostic method is cross node diffing, and you can't diff what you only collected in aggregate.
Per follower lag, in both bytes/entries and seconds. The two units answer the two different questions (durability at failover vs staleness users feel). Collect both or you'll be guessing about one during an incident.
Disk fsync/commit latency on consensus nodes. This is the hidden cause behind most election storms, and it's invisible unless you're already recording it. Graph it on the same board as leader changes so the correlation is one glance away.
Structured logs stamped with node id, term/epoch, and a request id that survives across nodes. The ability to line up what five machines believed at the same instant is what makes a split brain timeline reconstructable instead of a séance. Without the shared request id and the term stamp, the logs are five separate stories you cannot join.
Clock offset per node, alerted well below your smallest safety interval. Cheap to collect, and it turns a class of "impossible" bugs into a five second check.
The overlay dashboard, pre built. Leader term, per follower lag, election count, disk fsync, request rate, one board, shared x axis, saved and linked from your runbook. Building it calmly today is worth an hour; building it at 3am costs you the incident.
A failover you've actually rehearsed. Injected, in staging, on a schedule, including the asymmetric partition and the process pause at lease expiry cases. Failover code you've never triggered is a hypothesis, not a safety net.

See also.
Concepts, the ten rung ladder these tools instrument, from replication lag (rung 3) to fencing tokens (rung 9).
Debugging at Staff Level, the playbook that puts these instruments to work when the cluster misbehaves.
Fencing lesson, why the fault injector must validate the downstream resource, not the lock service.
Real systems mapping, where etcd's, ZooKeeper's, Postgres's, and Kafka's own probes and metrics come from.
Distributed systems, the broader failure model context these tools operate inside.
Observability with OpenTelemetry, the tracing and metrics substrate the overlay dashboard is built on.
Time, clocks, and timezones, why the clock view helps and why it can never be trusted for correctness.


Part 17. Dictionary.

Consensus & Replication, The Route Up, Dictionary.

Every term used across all ten lessons, defined in plain English, look here first when a word feels slippery.
acks=all (Kafka): A Kafka producer setting requiring the partition leader to wait until all in sync replicas have the write before acknowledging. Combined with min.insync.replicas, it forms Kafka's version of a write quorum.
Acceptor (Paxos): A node in Paxos that votes on proposals. It promises to ignore proposals numbered lower than any it has already seen, and reports any value it has already accepted, this is what makes chosen values stick.
Anti entropy: A background process in leaderless systems that compares replicas and copies over missing data. Slower than read repair but catches values that are rarely read.
AppendEntries RPC: The Raft message a leader sends to replicate log entries to followers; sent empty, it doubles as the heartbeat. It carries the consistency check (prevLogIndex/prevLogTerm) that forces follower logs to match the leader's.
Asynchronous replication: The leader acknowledges a write without waiting for followers to confirm it. Fast, but writes acknowledged only by the leader can be lost if it dies before followers catch up.
Candidate (Raft): The server state entered when a follower's election timeout fires: it increments its term, votes for itself, and sends RequestVote RPCs. It becomes leader on a majority of votes, or steps back to follower on discovering a higher term or a legitimate leader.
Commit index (Raft): The highest log index known to be safely replicated on a majority. Entries up to the commit index are applied to the state machine; entries beyond it may still be discarded.
Consensus: The problem of getting a group of nodes to agree on a single value (or a single sequence of values) despite crashes and network faults. The safety core of every solution is the same: any two majorities intersect.
Consistent prefix reads: The guarantee that if writes happen in a causal order, readers see them in that order, you never see the answer before the question. Violated when different partitions replicate at different speeds.
CRDT (conflict free replicated data type): A data structure designed so that concurrent updates on different replicas can always be merged automatically into the same result, without a central decider. One principled answer to multi leader write conflicts.
Dueling proposers: The Paxos liveness failure where two proposers keep issuing higher numbered proposals that invalidate each other's earlier phase, so no value is ever chosen. Safety is never violated; progress just stalls until one backs off (in practice, until a stable leader emerges).
Election restriction (Raft): Voters refuse to vote for a candidate whose log is less up to date than their own (compared by last entry's term, then length). This is how Raft guarantees a new leader already holds every committed entry.
Election timeout (Raft): How long a follower waits without hearing from a leader before starting an election. Timeouts are randomized per server so elections rarely collide in split votes.
Ephemeral node (ZooKeeper): A ZooKeeper entry that is automatically deleted when its creating client's session ends. The building block for locks and leader election, with the caveat that the lock holder still needs a fencing token to be safe.
Epoch / generation number: A monotonically increasing number identifying which "reign" a message or leader belongs to, used inside replication protocols to reject stale actors. Raft terms, ZAB epochs, and fencing tokens are all this one idea.
etcd: A key value store that replicates every write through Raft, giving linearizable writes through the leader. It is the coordination store underneath Kubernetes.
Eventual consistency: The weak promise that if writes stop, replicas will converge, with no bound on when. It says nothing about what reads return in the meantime.
Failover: Promoting a follower to leader after the old leader is declared dead. The classic failure modes: lost asynchronous writes, two nodes both believing they are leader (split brain), and timeout tuning that triggers promotions during ordinary slowness.
Fencing token: A monotonically increasing number issued with each lease or lock grant. The downstream resource, not the client, checks the token and rejects requests carrying an older number, so a node holding an expired lease cannot corrupt anything.
Figure 8 scenario (Raft): The Raft paper's example showing why a leader may not count replicas to commit entries from previous terms: an old term entry can reach a majority and still be overwritten later. A leader only commits by counting replication of a current term entry, which indirectly commits everything before it.
FLP result: The impossibility theorem stating that in a fully asynchronous system where even one node may crash, no deterministic protocol can guarantee consensus terminates. Real systems keep safety unconditional and buy liveness with timeouts and randomness.
Follower (Raft): The passive server state: it answers RPCs from leaders and candidates and resets its election timeout on each valid heartbeat. All servers start here.
Heartbeat: A periodic message from the leader (in Raft, an empty AppendEntries) that tells followers a leader is alive and suppresses new elections.
High water mark (Kafka): The offset up to which all in sync replicas have replicated a partition; consumers only read below it. Kafka's analogue of the Raft commit index.
Hinted handoff: The companion to sloppy quorums: when a stand in node accepts writes for an unreachable home node, it hands them back once the home node recovers.
ISR (in sync replicas, Kafka): The set of replicas of a Kafka partition that are currently caught up with the leader. Only ISR members are eligible to become leader without losing acknowledged writes.
Joint consensus: Raft's mechanism for membership changes: a transition period during which decisions require majorities of both the old and new configurations, so no moment exists where two disjoint majorities could elect two leaders. Single server at a time changes are the simpler alternative.
Last write wins (LWW): Resolving conflicting writes by keeping the one with the latest timestamp. Simple and popular, but it silently discards concurrent writes, data loss disguised as tidiness.
Leader Completeness (Raft): The safety property that once an entry is committed, every leader of every later term contains it. Enforced by the election restriction.
Leaderless replication: The Dynamo style: clients (or a coordinator) send writes to N replicas directly, with no node in charge of write order. Reads and writes use quorums, and versioning distinguishes concurrent from causal updates.
Lease: A lock with an expiry time, granted by a coordination service so a crashed holder cannot block others forever. Dangerous on its own: a paused or partitioned node can keep acting on a lease it has already lost, which is why leases need fencing tokens.
Linearizability: The strong guarantee that operations appear to take effect atomically at some instant between their start and end, as if there were a single copy. Even strict quorums do not provide it, thanks to LWW conflicts, partial write failures, and read repair races.
Log compaction / snapshot (Raft): Discarding the log prefix that is already applied, replacing it with a snapshot of the state machine, so the log doesn't grow without bound and slow followers can be caught up from the snapshot.
Log Matching property (Raft): If two logs contain an entry with the same index and term, the logs are identical up through that entry. Maintained by the AppendEntries consistency check.
min.insync.replicas (Kafka): The minimum number of in sync replicas that must have a write before an produce succeeds. This is the W of Kafka's quorum.
Monotonic reads: The guarantee that once you've seen a value, later reads never show an earlier state, time doesn't run backwards across page refreshes. Usually implemented by pinning a user's reads to one replica.
Multi leader replication: More than one node accepts writes, each replicating to the others. Earns its complexity in multi datacenter setups, offline capable clients, and collaborative editing, and its defining cost is write conflicts.
Multi Paxos: Running Paxos for a sequence of values with a stable leader that amortizes phase 1 across many decisions. At that point it structurally resembles Raft, same majority overlap safety core, different decomposition.
N / W / R (quorum condition): N replicas hold the data, writes must be confirmed by W of them, reads consult R. If W + R N, every read set overlaps every write set in at least one node, so a read usually sees the latest write. An overlap argument, not a magic spell.
Paxos (single decree): Lamport's consensus protocol for choosing one value. Phase 1 (prepare/promise): a proposer asks a majority of acceptors to promise to ignore lower numbered proposals and to report any value already accepted. Phase 2 (accept): the proposer proposes, but must adopt the highest numbered accepted value it heard about, which is why chosen values stick.
Proposal number (Paxos): The unique, totally ordered number attached to each Paxos proposal, playing roughly the role Raft terms play: acceptors ignore anything numbered lower than what they've promised.
Quorum: Any subset of replicas large enough that two such subsets must overlap, usually a majority. The overlap is what carries information from one decision to the next.
Raft: The consensus algorithm designed for understandability, decomposed into leader election, log replication, and safety. A strong leader is the sole author of the log; a majority quorum backs every election and every commit.
Read repair: Fixing stale replicas at read time: when a quorum read returns differing versions, the reader writes the newest value back to the out of date replicas.
Read your writes: The guarantee that after you write, your own subsequent reads include that write. Implemented by reading recent writers from the leader, session pinning, or timestamp gated reads, and notably harder across a user's multiple devices.
Replica: Any node holding a copy of the data. Copying data is easy; keeping N copies identical while writes keep arriving is the entire field.
Replication lag: The delay between a write landing on the leader and appearing on an asynchronous follower. Normally sub second; under load or network trouble, unbounded, and the source of the classic read anomalies.
Replication log: The ordered record of changes a leader ships to its followers, conceptually either the SQL statements themselves (statement based) or the resulting low level row changes (WAL/row based). Followers replay it to stay identical.
Replication slot (Postgres): A Postgres mechanism making the leader retain WAL until a given replica has consumed it, so a slow or disconnected follower doesn't permanently fall behind, at the cost of disk growth on the leader.
RequestVote RPC: The Raft message a candidate sends to gather votes. Each server grants at most one vote per term, first come first served, subject to the election restriction.
Semi synchronous replication: One follower is synchronous and the rest asynchronous, guaranteeing an up to date copy exists on at least two nodes without paying full synchronous latency on every follower.
Single leader replication: One node (the leader/primary) accepts all writes and decides their order; followers replay its replication log. The dominant design in relational databases.
Sloppy quorum: Accepting writes on reachable nodes that aren't the designated N "home" nodes during a partition, availability bought by giving up the overlap guarantee, so a later quorum read may miss the write until hinted handoff completes.
Split brain: Two nodes simultaneously believing they are the leader and both accepting writes, diverging the data. Caused by failover on an imperfect failure detector; defended against with epochs/fencing, majority quorums, and STONITH.
Split vote (Raft): An election where no candidate gets a majority because votes divided. Raft resolves it by having each server wait a randomized timeout before retrying, so one candidate usually gets ahead.
State machine replication: The pattern under all of this: if every node applies the same deterministic operations in the same order, every node ends in the same state. Consensus's real job is agreeing on that order.
STONITH ("shoot the other node in the head"): A split brain defense that forcibly powers off or isolates the old leader before promoting a new one, ensuring at most one is actually running.
synchronous commit (Postgres): The Postgres setting choosing, per transaction, how far a commit must replicate before being acknowledged, from leader only through flushed on a synchronous standby. The sync/async dial exposed as a knob.
Synchronous replication: The leader waits for a follower to confirm a write before acknowledging it. Durable but fragile: one slow or dead synchronous follower stalls all writes, which is why fully synchronous setups are rare.
Term (Raft): A monotonically increasing number acting as a logical clock: each term has at most one leader, and any message stamped with an older term is refused. A deposed leader discovering a newer term steps down immediately.
Unclean leader election (Kafka): Allowing a replica that was not in sync to become partition leader when no ISR member is available. Restores availability at the cost of throwing away acknowledged writes, off by default for a reason.
Version vector: A per replica counter set attached to values in leaderless systems, letting the system tell whether two versions are causally ordered (one supersedes the other) or concurrent (both must be kept or merged).
WAL (write ahead log): The append only log of low level changes a database writes before applying them, for crash recovery. Shipping it to followers is the basis of physical replication, e.g. Postgres streaming replication.
Write conflict: Two leaders (or replicas) concurrently accepting different writes to the same data. The defining cost of multi leader and leaderless designs; resolved by LWW, merging, application logic, or CRDTs.
ZAB (ZooKeeper Atomic Broadcast): ZooKeeper's leader based replication protocol, with epoch numbers playing the role of Raft terms and zxids providing a total order of updates. Different lineage from Raft, same shape.
zxid (ZooKeeper): ZooKeeper's 64 bit transaction id combining an epoch with a counter, giving every state change a globally ordered identifier.
