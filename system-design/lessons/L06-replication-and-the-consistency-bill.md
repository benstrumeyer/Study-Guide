# Replication and the Consistency Bill

> **Every copy you make is a promise you have to keep**: add replicas for read scale and survival, then decide — deliberately — how much staleness you're willing to let users see.

**Tier:** Intermediate  ·  **Lesson handle:** Replication plan added to the running design: topology justified, write and read paths drawn, one concrete lag-induced bug named with its specific fix, and a placement on the strong-to-eventual spectrum defended from the product's actual tolerance.

---

## Intuition

Picture a restaurant kitchen during the Saturday dinner rush.

One head chef owns the master recipe binder — the single authoritative source for every dish. When she updates a sauce or crosses out an ingredient, that change lives in her binder first. Nowhere else.

Twelve line cooks each work from their own photocopy of the binder. They can all plate dishes simultaneously, so the kitchen serves a hundred covers an hour instead of what one cook could manage.

Here is the catch. When the head chef edits her binder at 6:45 PM — "reduce the salt in the vinaigrette" — the edit does not teleport into every copy. A runner carries the updated page to each station. Until it arrives, a line cook serving table 12 at 6:46 PM plates the old recipe. The vinaigrette is too salty. A few seconds of lag between the chef's edit and the cook's action showed up on a plate.

The customer at table 12 sees stale data. That is the consistency bill you pay for read scale.

This is exactly what happens when you add read replicas to a database. The primary (the head chef) takes all writes. The replicas (the line cooks) receive those writes asynchronously and apply them to their local copy. While a replica is catching up, it serves slightly stale reads. Most of the time the lag is a few milliseconds and nobody notices. Sometimes — under load, after a network hiccup, or during a heavy batch write — it grows to seconds, and users notice in ways that feel like bugs.

The entire art of this rung is understanding that gap, knowing when it matters for your product, and choosing the exact fix that closes just enough of it without killing your throughput.

---

## What's actually happening

### Why replicate — read scale and survival from one mechanism

Replication means keeping a copy of the same data on more than one machine. You do it for two distinct reasons that happen to use the same infrastructure.

**Read scale.** A single database server can only process so many queries per second before it becomes the bottleneck. If your read:write ratio is high — a social feed, a product catalog, a user profile service — spread read traffic across replicas while funneling all writes to a single primary. Five replicas each handling a fifth of your read load means five times the read throughput, without splitting the data or complicating write logic.

**Survival (high availability).** If your single database server dies, your product dies with it. With replicas, you have a promoted successor: when the primary fails, one replica is promoted to become the new primary. The window of unavailability shrinks from "however long it takes to restore from backup" to "however long it takes to detect failure and reroute traffic" — often seconds to a minute.

Both benefits come from the same act — copying the data to another machine — and carry the same tradeoff: that copy might lag behind the original.

> **Common misconception:** Replicas do not speed up writes. In a leader-follower setup, every write still goes through one leader; replicas multiply *read* throughput only. If writes are the bottleneck, you need partitioning (Rung 7), not more replicas.

### Leader-follower, multi-leader, and leaderless

The three main topologies differ in how many machines can accept writes.

**Leader-follower (single leader, primary-replica).** One designated machine — the leader or primary — accepts all writes. It writes to its own storage, then streams those writes to followers (replicas, secondaries) as a replication log. Followers apply the log and answer read queries. This is the default topology in most traditional relational databases and many managed cloud databases.

The write path is simple: all writes go to one place, so there is never a conflict about who has the authoritative version. The cost is that the leader is a single writer — your write throughput ceiling — and if it goes down, you need a failover process (automatic or manual) to promote a follower. Reads can go to any follower: cheap, fast, and linear to scale. The risk is replication lag, dissected below.

**Multi-leader (multi-primary).** Two or more machines accept writes simultaneously, typically so writes can land in more than one geographic region — Europeans write to a European datacenter, Americans write locally, and the datacenters replicate to each other.

The benefit is low-latency writes from anywhere plus continued write availability if one region goes dark. The cost is that two leaders can accept conflicting writes for the same record at the same time. You now need a conflict-resolution strategy: last-write-wins by timestamp (lossy and vulnerable to clock skew), application-level merge (expensive to build), or data structures that are naturally merge-friendly (counters and sets, not free-form text). Multi-leader carries a heavy complexity tax — do not reach for it until geo-distributed writes are a real requirement.

**Leaderless.** No single machine is designated the writer. The client sends writes to multiple replicas simultaneously and considers the write successful once a quorum — say, two out of three — confirms it. Reads also go to multiple replicas in parallel; the client takes the most recent value from the quorum.

Leaderless systems trade coordination for raw availability. With no leader to route around, the system absorbs individual node failures without pausing writes. The tradeoff is that the client bears more coordination logic, and strong consistency requires a strict quorum configuration (writes to W nodes, reads from R nodes, where W + R > N, the total replica count).

```mermaid
flowchart TD
    A[Why are you replicating?] --> B{Geo-distributed writes<br/>a hard requirement?}
    B -- No --> C{Read scale or HA<br/>in one region?}
    C -- Yes --> D[Leader-follower<br/>the battle-tested default]
    B -- Yes --> E{Can you define conflict<br/>resolution for every<br/>write-heavy entity?}
    E -- Yes --> F[Multi-leader<br/>+ explicit conflict strategy]
    E -- No --> G[Single leader +<br/>cross-region read replicas]
    A --> H{Write availability matters<br/>more than correctness?<br/>analytics, IoT ingest}
    H -- Yes --> I[Leaderless<br/>quorum W + R > N]
```

**Takeaway: leader-follower is the default; only leave it when geo-writes or extreme write availability force you to, and only with a conflict plan in hand.**

### Replication lag and the read-your-writes bug

Replication lag is the delay between when a write is committed on the leader and when it appears on a follower. On a healthy same-datacenter network, lag is milliseconds. Under load, cross-region replication, a follower catching up after a restart, or a network partition, lag can grow to seconds. Milliseconds of lag is invisible to users. Seconds of lag is not.

The most notorious lag-induced bug is the read-your-writes failure:

```mermaid
sequenceDiagram
    participant U as User
    participant App as App server
    participant L as Leader
    participant F as Follower (lagging)
    U->>App: Submit post
    App->>L: INSERT post
    L-->>App: Committed
    App-->>U: Success! Redirect to profile
    Note over L,F: Replication in flight...
    U->>App: Load profile page
    App->>F: SELECT posts
    F-->>App: (post not here yet)
    App-->>U: Profile WITHOUT the new post
    Note over U: "My post disappeared!"<br/>Posts again → duplicate
```

**Takeaway: the write succeeded — the bug is reading from a lagging follower immediately after that same user's write.**

"I just posted something and it disappeared" is one of the most common user complaints in consumer apps running follower reads with naive routing. The user, confused, posts again — now there are duplicates — or assumes the app is broken and contacts support.

A second class of bug is the monotonic reads violation. A user refreshes their inbox. The first refresh hits follower A (200 ms behind); the second hits follower B, which just restarted and is 4 seconds behind. Newer messages appear on refresh one, then vanish on refresh two. Time appears to go backwards. It's just two followers with different lag, but it feels like data loss.

### Fixes — route post-write reads to leader, read-your-writes, monotonic reads

These are targeted fixes, not blunt instruments. You do not need to abandon replicas.

**Read-your-writes consistency.** After a user performs a write, route their subsequent reads to the leader for a short window — until the replica has confirmed catch-up, or for a fixed period like one second. Implementation: stamp the write with a sequence number or timestamp, pass that token to the client, and have the read path refuse to serve from a follower whose replication position is behind the token. The user sees their own write; everyone else still reads cheaply from followers. This is the minimum fix for the "my post disappeared" bug.

**Monotonic reads.** Route a given user's reads to the same follower for the session (e.g., consistent hash of user ID). You may see stale data, but never older data on a later read than an earlier one — time does not go backwards.

**Synchronous replication for critical writes.** Configure specific writes — or tables — to wait for at least one follower to acknowledge before returning success. A follower is then guaranteed to have the data before the user sees the success screen. The cost is higher write latency and reduced write throughput. Appropriate where staleness is unacceptable: payment confirmations, password resets, anything the user will immediately verify.

The key insight: these are not binary choices. Run a mostly-eventual system with surgical read-your-writes and synchronous replication only where it matters. Pay the bill on the specific rows that need freshness, not across the board.

### CAP made practical and PACELC

The CAP theorem: in the presence of a network partition — some nodes cannot communicate with others — a distributed system must choose between Consistency (every read sees the latest write) and Availability (every request gets a response, even if stale). You cannot guarantee both during a partition.

The useful framing is not a static label but a question you answer at partition time: "When my replicas cannot reach the leader, do they keep serving potentially stale reads, or refuse to serve until connectivity is restored?"

- Serve stale reads → availability over consistency. Fine for a social feed where a few-seconds-old post is acceptable.
- Refuse to serve → consistency over availability. Right for a bank balance — wrong data is worse than no data.

Most consumer products default to availability. Most financial and medical systems default to consistency.

> **Common misconception:** CAP is not "pick two of three." Partition tolerance isn't optional — networks *will* partition. The real choice is only C vs. A, and only *during* a partition. In normal operation CAP says nothing; that's what PACELC covers.

PACELC extends the picture: even with no partition — the normal state of a healthy system — there is a tradeoff between latency and consistency. If every read must reflect the latest write, every read must coordinate with the leader (or wait for a synchronous quorum), which costs latency. If you want low latency, you must allow reads from replicas that might lag. PACELC: during a **P**artition choose **A**vailability or **C**onsistency; **E**lse choose **L**atency or **C**onsistency.

This is the more practically useful framing. The question is not just "what happens if the network breaks" but "what latency am I willing to charge users in normal operation to guarantee freshness?" A nearby replica can serve very-low-latency, slightly stale reads; a synchronous confirmation from a leader on another continent adds hundreds of milliseconds to every read. That is the latency-consistency dial.

**The strong-to-eventual spectrum as a product decision.** Strong consistency: every read sees the most recent completed write. Eventual consistency: if writes stop, replicas converge — but during active writing, different replicas may serve different values. Between the poles are named intermediate points: read-your-writes, monotonic reads, consistent prefix reads (writes never appear out of order), and bounded staleness (data no older than X seconds). These map directly to observable user experiences, and the right placement is a product decision made from the product's real tolerance — not a default you inherit from the database.

---

## The workflow (copy this)

Follow these six steps every time you add replication to a design.

**Step 1: Decide why you're replicating.**
Name the driving reason explicitly: read scale (read QPS exceeds one machine), high availability (single-node failure is catastrophic), or geo-distribution (multiple regions need low-latency writes). The reason determines the topology.

**Step 2: Pick the topology.**
- Read scale or HA in a single region: leader-follower is almost always the right default. Simple, battle-tested, low coordination overhead.
- Geo-distributed writes where cross-region latency on every write is unacceptable: consider multi-leader, with a concrete conflict-resolution strategy identified upfront.
- Write availability over correctness (analytics ingestion, certain IoT workloads): leaderless is worth evaluating.
Write down the topology and the one-sentence justification.

**Step 3: Draw the write path and the read path.**
Literally trace it. Where does a write land first? Does it travel to replicas synchronously before success is returned, or asynchronously after? Where can reads be served from? Are any reads required to go to the leader? This diagram is the artifact — it forces precision and makes the lag window visible.

**Step 4: Identify the lag-induced bug.**
Ask: what is the worst user-visible thing that happens if a follower is ten seconds behind? Name one concrete scenario. "User submits a review, refreshes their profile, review is missing." "User changes their password, tries to log in, old password is still accepted." This is not hypothetical — it will happen.

**Step 5: Apply the targeted fix.**
Match the bug to the minimum fix. Read-your-writes bug: route post-write reads for that user to the leader or use a replica position token. Monotonic reads bug: pin the user session to a single follower. Password or payment scenarios: synchronous replication or always-leader reads for that specific path. Do not over-fix — do not make every read synchronous because one edge case requires it.

**Step 6: Place on the consistency spectrum and defend it.**
State explicitly: "This system is eventual consistency with read-your-writes for the user's own content." Or: "Account balance reads go to the leader — strong consistency there, eventual everywhere else." Then defend it from the product requirement: "The product team has accepted that a user might see a post from another user up to two seconds late. They have not accepted that a user might see their own post missing." That is your defense.

---

## Produce the artifact

Paste this block into your running design document. Fill every field. Leave nothing as "TBD."

```
## Replication Plan

### Why I'm replicating
[ ] Read scale — estimated read QPS: _______, one leader cannot serve it
[ ] High availability — single-node failure is unacceptable for this service
[ ] Geo-distribution — users in _______ regions need low-latency writes
[ ] Other: ________

### Topology chosen
Topology: [ ] Leader-follower  [ ] Multi-leader  [ ] Leaderless
Number of replicas: _______
Justification (one sentence): ________

### Write path
Write arrives at: _______
Replication to followers is: [ ] Synchronous (write waits for follower ack)
                               [ ] Asynchronous (write returns before follower ack)
                               [ ] Semi-synchronous (waits for N of M followers)
Estimated lag under normal conditions: _______
Estimated lag under high write load or follower restart: _______

### Read path
Reads normally served from: [ ] Any follower  [ ] Specific follower  [ ] Leader only
Exceptions (reads always go to leader):
  - _______ because _______
  - _______ because _______

### Lag-induced bug
Scenario: ________
Observable user experience: ________

### Fix applied
Fix type: [ ] Read-your-writes routing  [ ] Replica position token
          [ ] Session-pinned follower   [ ] Synchronous replication
          [ ] Leader reads for this path
Description: ________
Cost accepted: ________

### Consistency spectrum placement
This system is: [ ] Strong  [ ] Bounded staleness (~___s)  [ ] Read-your-writes
                [ ] Monotonic reads  [ ] Eventual
Defended by product requirement: ________
Paths that are exceptions (stronger or weaker): ________
```

---

## Pitfalls

**Pitfall 1: Assuming followers are instantly current.**
The tell: you add read replicas to relieve load, then get bug reports that look like data loss — users can't see records they just created, updates appear to revert. You're reading from followers immediately after writes without any routing logic.
Fix: audit every read path that follows a write in the same user flow. Apply read-your-writes routing or a replica position check on those paths. The rest of your reads can stay on followers.

**Pitfall 2: Multi-leader without a conflict-resolution plan.**
The tell: two users in different regions update the same record simultaneously, and one update silently disappears. Or your system picks a winner by wall-clock timestamp, and clock skew causes recent writes to be overwritten by older ones.
Fix: before choosing multi-leader, define the conflict-resolution strategy for every write-heavy entity. Last-write-wins requires synchronized clocks and accepts data loss. Application-level merge requires keeping both versions and reconciling. CRDTs (conflict-free replicated data types) work for specific data shapes. If you cannot define a satisfactory strategy, reconsider whether single-leader with cross-region read replicas is sufficient.

**Pitfall 3: Treating CAP as "pick two" trivia rather than a partition-time operational choice.**
The tell: you say "we chose AP" in the design document and never revisit it, then are surprised when a follower partitioned for thirty seconds serves badly stale data on a critical path.
Fix: CAP is a decision about what your system does when connectivity breaks. Document it as a behavior: "During a network partition, read replicas will continue serving reads from their local state rather than returning errors." Then evaluate that behavior per read path. Some paths should return errors during extended partitions; others genuinely tolerate stale data. Make the choice per path, not per system.

**Pitfall 4: Ignoring the no-partition latency cost (PACELC).**
The tell: you chose "consistency" because it sounds safer, then discover every read now requires a round trip to a leader in another datacenter, adding 150 ms to the median request. Technically correct, too slow to be useful.
Fix: separate the partition-time decision from the normal-operation decision. For normal operation, ask: what is the latency cost of guaranteeing consistency here, and is it worth it? Often the answer is consistency on writes, eventual reads for most paths, and leader reads for the few paths where staleness causes real harm.

**Pitfall 5: Promising strong consistency you cannot operationally deliver.**
The tell: the design document says "strong consistency" but the implementation uses asynchronous replication, and under load the system quietly degrades to eventual behavior. Nobody notices until an incident.
Fix: strong consistency is a specific operational commitment — every read goes to a node that has confirmed the latest write, meaning either all reads on the leader or synchronous quorum reads. If you cannot guarantee that in production, do not promise it. Be explicit about the model you can actually operate: "We target eventual consistency with typical lag under 500 ms, and read-your-writes routing for user-owned content."

---

## Terms used

- **Replication**: storing copies of the same data on multiple machines, so reads can be served from multiple nodes and the system survives the failure of any single node.

- **Leader / Primary**: in a leader-follower topology, the single machine that accepts all write operations. The authoritative source for current state.

- **Follower / Replica / Secondary**: a machine that receives a stream of writes from the leader, applies them to its local copy, and serves read queries. It does not accept client writes directly.

- **Multi-leader**: a topology where two or more machines accept writes simultaneously. Required for geo-distributed write performance; introduces write conflicts that require an explicit resolution strategy.

- **Leaderless**: a topology where writes go directly to multiple replicas in parallel, and a write succeeds once a quorum confirms it. No single machine is the authoritative writer.

- **Replication lag**: the delay between when a write is committed on the leader and when it is visible on a follower. Normally milliseconds; can grow to seconds under load or network issues.

- **Read-your-writes consistency**: after a user performs a write, any subsequent read by the same user reflects that write. Implemented by routing post-write reads to the leader or to a replica confirmed to be past the write's position.

- **Monotonic reads**: a user never sees older data on a later read than on an earlier one within the same session. Implemented by pinning a user's reads to a single replica.

- **Strong consistency**: every read reflects the most recent completed write, regardless of which node serves it. Requires coordination (leader reads or synchronous quorum reads) and pays a latency cost.

- **Eventual consistency**: if writes stop, all replicas converge to the same value. During active writes, different replicas may return different values. The weakest model and the cheapest in latency.

- **CAP theorem**: during a network partition, a distributed system must choose between Consistency (every read sees the latest write) and Availability (every request gets a response). You cannot guarantee both when nodes cannot communicate.

- **PACELC**: extends CAP with the normal-operation tradeoff — even without a partition, there is a choice between Latency and Consistency. Low-latency reads allow slight staleness; guaranteed-fresh reads require coordination that adds latency.

- **Partition (network)**: a condition where some nodes cannot communicate with others; messages are lost or indefinitely delayed. CAP's "P."

- **High availability (HA)**: the system continues operating when individual components fail. In replication, HA means promoting a follower when the primary dies.

- **Failover**: detecting that the leader has failed, promoting a follower to be the new leader, and rerouting client traffic. Automatic (common in managed databases) or manual.

---

## Going deeper

**Read:**
- For a deeper treatment of how replication logs work, how follower catch-up operates after a restart, and the precise definitions of the consistency models named here, the distributed systems literature on state machine replication and logical clocks is foundational.
- Revisit the Rung 5 caching lesson. The interaction between cache invalidation and replication lag is subtle: a cache might serve a value that was already stale on the follower it was populated from.

**Practice:**
- Take the running design you built in Rungs 1-5 (a feed or a URL shortener). Add a concrete replication plan using the artifact template above. Identify the one read path most likely to produce a read-your-writes failure and write the fix routing logic in pseudocode.
- Sketch the replication plan for two different products: a social feed (high read QPS, user-generated content, eventual consistency acceptable) and a banking transaction ledger (correctness critical, staleness unacceptable). Notice how different the consistency spectrum placements are, and why.

**Bridge to Rung 7 — Partitioning and Sharding:**
Replication copies the entire dataset to multiple machines — every replica holds everything. This works until the dataset is too large for one machine, or write throughput exceeds what a single leader can handle. Then replication alone cannot save you: you must split the data across machines, each responsible for only a slice. That is sharding. The partition key decision in Rung 7 is as consequential as the topology decision here: the wrong key produces hot spots that bottleneck one shard the same way an overloaded leader bottlenecks the whole system. Read scaling through replication, write and size scaling through partitioning — both layers active in any system at sufficient scale.

---

## Check yourself

1. Your app adds read replicas and users start reporting "my post disappeared right after I submitted it." What exactly happened, and what is the minimum fix?
2. What is the difference between the guarantee read-your-writes provides and the guarantee monotonic reads provides, and how is each typically implemented?
3. In a leaderless system with N=3 replicas, why does W=2, R=2 give you consistent reads while W=1, R=1 does not?
4. A teammate says "we're a CP system, so we're safe." What two follow-up questions does PACELC tell you to ask?
5. When does replication stop being enough, forcing you into partitioning/sharding?

<details><summary>Answers</summary>

1. The write committed on the leader, but the post-write read was routed to a follower that had not yet applied the replication. Minimum fix: read-your-writes routing — send that user's reads to the leader for a short window, or use a replica position token so reads only go to followers caught up past the write.
2. Read-your-writes: a user always sees their *own* writes (route post-write reads to the leader or a caught-up replica). Monotonic reads: a user never sees time go backwards across successive reads (pin the user's session to one follower, e.g., by consistent-hashing the user ID).
3. W + R > N guarantees the read quorum and write quorum overlap in at least one node, so every read touches at least one replica with the latest write. With W=1, R=1 (sum 2, not > 3), a read can hit a replica the write never reached.
4. First: "What does the system actually *do* during a partition — refuse to serve, on which paths?" Second: "What latency are we paying in *normal* operation for that consistency, and is it worth it per path?" (PACELC: partition → A or C; else → L or C.)
5. When the dataset no longer fits on a single machine, or write throughput exceeds what one leader can absorb. Replicas each hold the full dataset and only scale reads; splitting data across machines (sharding) scales writes and size.

</details>

---

## TL;DR

| Decision | Default | When to deviate |
|---|---|---|
| Why replicate | Read scale + HA from the same copies | Geo-distributed writes → different topology |
| Topology | Leader-follower | Multi-leader only with a conflict plan; leaderless for write availability over correctness |
| Lag | Milliseconds normally, seconds under load — plan for seconds | — |
| "My post disappeared" | Read-your-writes routing (leader reads or position token) for that user only | — |
| Time going backwards | Pin user session to one follower (monotonic reads) | — |
| Critical writes (payments, passwords) | Synchronous replication or leader reads on that path only | — |
| CAP | A choice at partition time: serve stale or refuse to serve — per path, not per system | — |
| PACELC | Normal-operation dial: latency vs. freshness | — |
| Spectrum placement | Eventual + surgical stronger guarantees where the product demands them | Strong only if you can operationally deliver it |
