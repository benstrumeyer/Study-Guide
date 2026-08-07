# Single-Leader Replication and Failover
> One node decides the order of writes, everyone else replays its diary — and the hard part is what happens the day the diarist dies.

**Tier:** 2/10 - Follow the Leader | **Lesson handle:** `single-leader-replication`

## Intuition

Rung 1 established *why* we keep copies. This rung is about the oldest, most widely deployed answer to *how*: pick one node and make it special.

The core problem with multiple copies of changing data is ordering. If two clients write to two different replicas at the same moment — one sets your account email to `a@x.com`, the other to `b@x.com` — which one is the truth? If every replica is allowed to accept writes, every pair of replicas can disagree, and you've bought yourself a conflict-resolution problem on every single write.

Single-leader replication dodges the entire question with one rule: **exactly one node — the leader (also called primary or master) — accepts writes.** Every other node is a **follower** (replica, secondary, standby). The leader processes each write, appends it to a log, and streams that log to the followers. Followers apply the log entries *in the same order the leader wrote them*. Since everyone replays the same diary in the same order, everyone converges to the same state. No conflicts, ever — because there was never more than one author.

Reads are a different story: clients can usually read from the leader *or* any follower. That's where the read-scaling benefit from Rung 1 comes from, and also where the trouble starts (Rung 3's whole topic). This lesson stays on the write path: how the diary gets copied, how fast, and what happens when the diarist drops dead mid-sentence.

Think of it like a courtroom stenographer. Witnesses (clients) can talk over each other all they want, but only what the stenographer types, in the order she types it, becomes the official record. Copies of the transcript can be mailed anywhere; they're all identical because there's only one original.

This is the architecture inside PostgreSQL streaming replication, MySQL replication, MongoDB replica sets, SQL Server availability groups, and — one layer down — each Kafka partition. When you learn this rung, you've learned the skeleton of most databases in production today.

## What's actually happening

### The write path

A write in a single-leader system takes this journey:

1. Client sends the write to the leader (drivers/proxies route it there; sending a write to a follower gets an error or a redirect).
2. The leader executes the write against its local storage and appends a record of the change to its **replication log**.
3. The leader streams new log entries to each follower over a long-lived connection.
4. Each follower appends the entries to its own log and applies them to its local copy, in log order.
5. At some point — and *when* is the crux of this whole lesson — the leader tells the client "your write succeeded."

### What's in the diary: forms of the replication log

What exactly gets shipped matters more than it first appears. Conceptually there are a few options:

- **Statement-based replication:** ship the SQL text itself (`UPDATE accounts SET balance = balance - 50 WHERE id = 7`). Compact and human-readable, but dangerous: statements that call `NOW()`, `RANDOM()`, or depend on side effects can evaluate differently on each replica, silently forking the copies. Historically MySQL did this; it's now generally avoided as the default because of exactly these hazards.
- **Write-ahead log (WAL) shipping:** ship the storage engine's own low-level log — literally which bytes changed on which disk pages. Perfectly deterministic, since followers apply byte-level changes. The cost: the log is coupled to the storage format, so leader and follower typically must run compatible versions of the same engine. This is how PostgreSQL streaming replication works.
- **Logical (row-based) replication:** ship a description of the change at the row level — "in table `accounts`, the row with primary key 7 now has these column values." Deterministic like WAL shipping, but decoupled from the storage format, which makes cross-version replication and change-data-capture pipelines feasible.

The unifying idea: the log is an **ordered, append-only sequence of changes**, and applying the same sequence in the same order from the same starting state yields the same final state. That sentence is the seed of everything in Rungs 6 and 7 — Raft's replicated log is this idea promoted from an implementation detail to the protocol's central object.

### Synchronous, asynchronous, and the space between

Step 5 above — when the leader acknowledges the client — defines the replication mode:

- **Synchronous:** the leader waits until the follower confirms it has received (and typically durably stored) the write before acknowledging the client. Guarantee: if the leader dies the instant after acking, the write survives on the follower. Cost: every write now takes at least a network round trip to the follower, and — much worse — if the synchronous follower dies or the link to it hiccups, **writes on the leader stall entirely**. One flaky replica can take down your write availability.
- **Asynchronous:** the leader acknowledges as soon as the write is durable locally, and streams to followers in the background. Fast, and follower failures never block writes. Cost: there is a window — usually milliseconds, sometimes much longer under load — during which an acknowledged write exists *only* on the leader. If the leader dies inside that window, the write is gone, even though the client was told it succeeded.
- **Semi-synchronous:** the pragmatic middle. Configure *one* (or some subset of) follower(s) as synchronous and the rest as asynchronous. You get a guarantee that every acknowledged write lives on at least two nodes, without paying the sync tax to every replica. If the synchronous follower goes dark, the system promotes an async follower to synchronous rather than stalling forever.

| Mode | Ack after | Leader dies right after ack — write survives? | Write latency | A follower failing blocks writes? |
|---|---|---|---|---|
| Synchronous (all) | Every follower confirms | Yes, on all followers | Worst — slowest follower sets the pace | Yes — any follower |
| Semi-synchronous | One designated follower confirms | Yes, on ≥ 2 nodes | One extra round trip | Only if the sync follower fails and no replacement is promoted |
| Asynchronous | Leader's local durability only | **Maybe not — window of loss** | Best | No |

**The table's takeaway: you are choosing where acknowledged-but-lost writes are possible and which node failures freeze your write path — there is no mode that avoids both.**

This is the **durability-vs-latency tradeoff** in its purest form, and it's a *per-system* — sometimes even per-transaction — dial, not a law of nature. PostgreSQL's `synchronous_commit` setting (which Rung 10 revisits) lets individual transactions choose how long to wait. A payments write might insist on synchronous confirmation; a page-view counter might happily risk async loss.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1 (sync)
    participant F2 as Follower 2 (async)
    C->>L: WRITE x=5
    L->>L: apply + append to log
    L->>F1: log entry (x=5)
    L->>F2: log entry (x=5)
    F1->>F1: persist entry
    F1-->>L: confirmed
    L-->>C: OK (semi-sync: waited for F1 only)
    Note over F2: applies later —<br/>ack never depended on it
```

**Caption: in semi-synchronous replication the client's OK is gated on the leader plus one follower, so every acknowledged write exists on at least two nodes, while the async follower catches up on its own schedule.**

### Bringing up a new follower

You can't just `rsync` the leader's data directory while it's live — the files are changing under you mid-copy, and you'd get a torn, inconsistent snapshot. The standard dance:

1. Take a **consistent snapshot** of the leader's database at a known position in the replication log (most engines can do this without locking out writes).
2. Copy the snapshot to the new follower.
3. The follower connects to the leader and requests the log **from the snapshot's position onward** (Postgres calls this position the log sequence number; MySQL historically called it the binlog coordinates).
4. The follower replays the backlog until it catches up, then switches to live streaming.

Note the requirement hiding in step 3: the leader must *retain* log segments long enough for the follower to fetch them. If the log has been recycled past the snapshot's position, the follower can't join from that snapshot. This same "snapshot + log position" pattern is exactly how a crashed follower recovers, too — it knows the last log position it durably applied, reconnects, and asks for everything since. Follower recovery is the easy failure. Now for the hard one.

### Failover: when the leader dies

Leader failure requires three steps, each with its own way to ruin your week:

**1. Detect that the leader is dead.** There's no perfect detector. In practice: nodes exchange heartbeats, and if the leader hasn't responded within some timeout, it's *declared* dead. But a declared-dead leader might just be slow — a long garbage-collection pause, a saturated network link, a disk hiccup. This gap between "actually dead" and "merely presumed dead" is the root of almost every failover disaster.

**2. Choose and promote a new leader.** Some coordinator (an external controller, an operator, or an election among the replicas — Rung 6 formalizes this) picks a follower, ideally **the one with the most up-to-date log**, and promotes it.

**3. Reconfigure the world.** Clients and remaining followers must start sending writes to the new leader. And critically: if the old leader ever comes back, it must recognize it has been deposed and demote itself to a follower.

```mermaid
stateDiagram-v2
    [*] --> Healthy: leader serving writes
    Healthy --> Suspected: heartbeats missed past timeout
    Suspected --> Healthy: leader responds (false alarm)
    Suspected --> Promoting: leader declared dead
    Promoting --> NewLeader: most up-to-date follower promoted
    NewLeader --> Reconfigured: clients + followers repointed
    Reconfigured --> Healthy
    NewLeader --> SplitBrain: old leader was alive all along and keeps accepting writes
    SplitBrain --> Reconfigured: old leader detected and forced down
```

**Caption: failover is a multi-step lifecycle where the dangerous transition is promoting a new leader while the old one is merely slow, not dead — that fork is split brain.**

### The three classic failover disasters

**Lost async writes.** Under asynchronous replication, the most up-to-date follower may still be behind the dead leader. Every write the old leader acknowledged but hadn't yet streamed is simply gone after promotion. Worse: if the old leader later rejoins with those extra writes in its log, they conflict with what the new leader has done since — and the common resolution is to *discard the old leader's unreplicated writes*. Clients were told those writes succeeded. Kleppmann (DDIA ch. 5) recounts an incident at GitHub along these lines where an out-of-date MySQL follower was promoted, and reused auto-incrementing primary keys caused rows to be mismatched with records in an external Redis store, leaking private data between users. The lesson generalizes: discarded writes are extra dangerous when *other systems* have already seen and acted on them.

**Split brain.** If the old leader was never actually dead — just partitioned or paused — you now have **two nodes both accepting writes**, each appending to its own divergent diary. There is no principled way to merge them afterward; you're choosing what data to destroy. Defenses include having the cluster forcibly power off or fence the old leader (this family of techniques is nicknamed STONITH — "shoot the other node in the head"), but crude fencing mechanisms have their own failure modes, up to and including shooting *both* nodes. Rung 9 is entirely about doing this correctly with leases and fencing tokens; for now, hold the shape of the problem: **the old leader's own belief about its status can never be trusted.**

**Timeout tuning.** How long do you wait before declaring the leader dead? Too short, and a routine load spike or GC pause triggers a needless failover — which is expensive, risky (see the previous two paragraphs), and, if the "failure" was load-induced, can make the overload worse by piling recovery traffic onto a struggling system. Too long, and every real leader failure means a long write outage. There is no correct constant; it's a judgment call about your network's tail latencies and your tolerance for each failure mode. This is why many operations teams prefer *manual* failover for planned events and treat automatic failover with suspicion.

> **Common misconception:** "We have automatic failover, so leader failure is a solved problem — the system heals itself." Automatic failover is not a solved problem; it's an *automated gamble*. Every automated failover risks promoting a stale follower (losing acknowledged writes) or deposing a leader that wasn't dead (split brain). Mature systems treat failover as a dangerous operation to be made rare and safe, not a free one to be made fast. The entire consensus machinery of Rungs 6-9 exists because getting this gamble right by hand is nearly impossible.

### Why this rung matters for the ladder

Notice what single-leader replication *assumed away*: it never explained how the cluster agrees on **who the leader is**. Detection, promotion, and reconfiguration were described as things "some coordinator" does — but that coordinator is either a human, a single point of failure itself, or... a consensus protocol. Failover done rigorously *is* the consensus problem. Raft (Rungs 6-7) is best understood as single-leader replication where election and log-consistency rules are made precise enough to prove safe. Everything in this lesson — the log, the ack point, the stale leader, the timeout — reappears there in formal dress.

## The workflow (copy this)

When you evaluate or design any single-leader system (a Postgres HA setup, a MongoDB replica set, a homegrown service with a primary), walk this checklist in order:

1. **Find the log.** What form does replicated change take — statements, WAL bytes, logical rows? → verify: you can state what breaks replication (version skew for WAL shipping, nondeterminism for statements).
2. **Find the ack point.** For each write class, does "success" mean durable on 1 node or ≥ 2? → verify: you can answer "if the leader's disk melts one second after the client's OK, is the write alive?"
3. **Price the sync stall.** If a synchronous follower hangs, what happens to writes? Is there automatic promotion of a replacement sync follower? → verify: you know the blast radius of one bad replica.
4. **Trace new-follower setup.** Snapshot source, log-retention window, expected catch-up time at your write rate. → verify: you can add a replica without stopping writes, and the log won't be recycled out from under it.
5. **Interrogate failover.** Who detects? What's the timeout? Who promotes, and does the chooser prefer the most up-to-date follower? How is the old leader prevented from accepting writes after deposal? → verify: for each of the three disasters (lost writes, split brain, flappy timeout), you can name the specific mechanism that prevents or bounds it — "it won't happen" is not a mechanism.
6. **Decide what loss you can eat.** Explicitly classify writes: which can tolerate async loss, which need semi-sync. → verify: this is written down, not implicit in a config default nobody chose deliberately.

## Produce the artifact

Build a one-page **failover incident playbook** for a hypothetical (or your real) single-leader database. Concretely:

- Draw the topology: leader, one semi-sync follower, one async follower, clients.
- Write the timeline of a leader crash at T+0: when detection fires (your chosen timeout), which follower gets promoted and why, what happens to writes in flight, when clients are repointed.
- Add a section "writes we may have lost": describe exactly which writes are at risk (acknowledged on leader, not yet on the sync follower — should be none if semi-sync is honest; anything only on the async follower's backlog).
- Add a section "if the old leader comes back": the step-by-step demotion procedure and what happens to its unreplicated log suffix.
- Finish with the two numbers a stakeholder will ask for: worst-case write outage duration, and worst-case acknowledged-data loss (should be "zero, provided the semi-sync guarantee held" — and note the caveat).

If you can write this page without hand-waving at any step, you own this rung. Every hand-wave you notice is a preview of a later rung.

## Pitfalls

- **Treating replication mode as a global constant.** It's often per-follower and sometimes per-transaction. "Is it sync or async?" is usually the wrong question; "which writes wait for which nodes?" is the right one.
- **Assuming acknowledged means replicated.** Under async replication, the client's OK proves durability on exactly one machine. Design downstream systems (caches, search indexes, emails to users) knowing that acknowledged writes can vanish in a failover.
- **Statement-based replication with nondeterminism.** Any function of time, randomness, or local state in a replicated statement is a fork bomb for your replicas.
- **Forgetting log retention when adding followers.** A snapshot is only useful if the leader still holds the log from that position forward. Retention too short → followers that can never join; retention unbounded → disk-full incidents on the leader.
- **Promoting whichever follower answered first, not the most up-to-date one.** The gap between the two is exactly the acknowledged data you throw away.
- **Trusting the old leader to notice it was deposed.** A partitioned or paused leader cannot see the memo. Something external must fence it; its own clock and its own beliefs are inadmissible evidence (Rung 9 makes this precise).
- **Tuning the failover timeout once and never revisiting.** The right timeout depends on tail latencies, which drift as load grows. Yesterday's safe timeout is next quarter's flappy failover.

## Terms used

- **Leader (primary, master):** the single node permitted to accept writes.
- **Follower (replica, secondary, standby):** a node that applies the leader's log; typically serves reads.
- **Replication log / change stream:** the ordered, append-only record of changes the leader ships to followers.
- **Statement-based replication:** shipping the write commands themselves; fragile under nondeterminism.
- **WAL shipping:** shipping the storage engine's low-level write-ahead log; deterministic but format-coupled.
- **Logical (row-based) replication:** shipping row-level change descriptions; deterministic and format-decoupled.
- **Synchronous / asynchronous / semi-synchronous:** whether the leader's acknowledgment waits for all, none, or a designated subset of followers.
- **Consistent snapshot:** a copy of the database corresponding to one exact log position, used to seed new followers.
- **Failover:** detecting leader failure, promoting a follower, and reconfiguring writers.
- **Split brain:** two nodes simultaneously believing they are the leader, both accepting writes.
- **STONITH:** "shoot the other node in the head" — forcibly powering off or fencing a presumed-dead node so it cannot keep writing.
- **Failover timeout:** how long without heartbeats before the leader is declared dead; the dial between flappy failovers and slow ones.

## Going deeper

- Kleppmann, *DDIA*, ch. 5, "Leaders and Followers" through "Problems with Replication Lag" — the canonical treatment; this lesson tracks its first half.
- PostgreSQL docs: "High Availability, Load Balancing, and Replication" and the `synchronous_commit` documentation — the cleanest real-world example of the durability dial.
- Ongaro & Ousterhout, "In Search of an Understandable Consensus Algorithm" (the Raft paper), sections 1-2 — read just the motivation now; notice how it frames consensus as the missing piece of exactly the failover story told here.
- The MongoDB replica-set election documentation — a production system's answer to "who promotes the follower," worth skimming after Rung 6 to see the ideas land.

## Check yourself

1. Why does having a single leader eliminate write conflicts, and what did we pay for that property?
2. A client's write is acknowledged under asynchronous replication, and the leader's disk is destroyed 100 ms later, before streaming that entry. What happens to the write, and what should the promoted follower's log look like relative to the dead leader's?
3. What can go wrong with statement-based replication that cannot go wrong with WAL shipping, and what does WAL shipping cost in exchange?
4. Walk through why setting the failover timeout too short and too long are *both* dangerous — name the specific failure each side risks.
5. After a failover, the old leader reboots, healthy, with three log entries the new leader never received. Why can't the system just merge them in, and what is typically done instead?

<details><summary>Answers</summary>

1. All writes flow through one node, so a single total order of writes exists by construction — no two replicas can accept conflicting concurrent writes because only one replica accepts writes at all. The price: the leader is a write-throughput bottleneck and a single point of failure, and failover — replacing it safely — turns out to be the hardest problem in the field.
2. The write is lost despite the client's acknowledgment — async ack proves durability on the leader only. The most up-to-date follower's log is a *prefix* of the dead leader's log: identical up to the last streamed entry, missing the acknowledged-but-unstreamed suffix. Promotion makes that shorter log the new truth.
3. Statement-based replication can diverge silently when statements are nondeterministic — `NOW()`, `RANDOM()`, or anything depending on local state evaluates differently per replica, so replicas fork while believing they're in sync. WAL shipping is deterministic (byte-level page changes) but couples leader and follower to compatible storage-engine versions, complicating upgrades and cross-version setups.
4. Too short: normal tail events (GC pause, load spike, brief network blip) trigger spurious failovers — each one risks lost async writes and split brain, and recovery churn can worsen an overload. Too long: every genuine leader failure means writes are down for the full timeout before recovery even begins. The timeout trades false positives against outage duration; there's no value that zeroes both.
5. The new leader has been accepting writes since promotion, so the old leader's extra entries and the new leader's entries are two divergent histories claiming the same log positions — merging would require conflict resolution that single-leader systems are built to avoid. The common practice is to discard the old leader's unreplicated suffix and re-sync it as a follower — which is precisely why those entries' earlier acknowledgments were a lie, and why anything downstream that saw them (like the external store in the GitHub incident) is now inconsistent.

</details>

## TL;DR

- Single-leader replication: one node orders all writes into a log; followers replay it in order, so all copies converge without conflicts.
- The log can carry statements (fragile under nondeterminism), WAL bytes (deterministic, version-coupled), or logical row changes (deterministic, decoupled).
- The acknowledgment point defines the system: sync = durable on followers but stalls on their failure; async = fast but acknowledged writes can die with the leader; semi-sync = every ack covered by ≥ 2 nodes.
- Durability vs latency is a dial — often per follower or per transaction — not a global truth.
- New followers = consistent snapshot + replay log from the snapshot's position; the leader must retain the log that long.
- Failover = detect (timeout on heartbeats) → promote (most up-to-date follower) → reconfigure (repoint clients, demote the old leader).
- The three failover disasters: lost async writes (stale follower promoted), split brain (old leader never actually died), and timeout misconfiguration (flappy vs slow).
- A deposed leader's own belief that it is leader is worthless; something external must fence it (formalized in Rung 9).
- Rigorous failover *is* the consensus problem — Raft (Rungs 6-7) is this lesson with the hand-waving replaced by proofs.
