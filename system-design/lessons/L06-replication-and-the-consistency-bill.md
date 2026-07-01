# Replication and the Consistency Bill

> **Every copy you make is a promise you have to keep**: add replicas for read scale and survival, then decide — deliberately — how much staleness you're willing to let users see.

**Tier:** Intermediate  ·  **Lesson handle:** Replication plan added to the running design: topology justified, write and read paths drawn, one concrete lag-induced bug named with its specific fix, and a placement on the strong-to-eventual spectrum defended from the product's actual tolerance.

---

## Intuition

Picture a restaurant kitchen during the Saturday dinner rush.

There is one head chef. She owns the master recipe binder — the single authoritative source for every dish. When she updates a sauce, crosses out an ingredient, adds a garnish, that change lives in her binder first. Nowhere else.

Now picture twelve line cooks working the stations. Each of them has their own copy of the binder — a photocopy made at the start of the week. They can all plate dishes simultaneously, working from their local copy. The kitchen can serve a hundred covers an hour because twelve people are cooking in parallel, not one.

Here is the catch. When the head chef edits her binder at 6:45 PM — "reduce the salt in the vinaigrette" — her edit does not teleport into every line cook's binder simultaneously. A runner has to carry the updated page to each station. Until that page arrives, a line cook serving table 12 at 6:46 PM will plate the old recipe. The vinaigrette will be too salty. The chef's edit and the line cook's action were separated by a few seconds of lag, and that gap showed up on a plate.

The customer at table 12 sees stale data. That is the consistency bill you pay for read scale.

This is exactly what happens when you add read replicas to a database. The primary (the head chef) takes all writes. The replicas (the line cooks) receive a stream of those writes asynchronously and apply them to their local copy. While a replica is catching up, it serves slightly stale reads. Most of the time, the lag is a few milliseconds and nobody notices. Sometimes — under load, after a network hiccup, or during a heavy batch write — the lag grows to seconds, and users notice in ways that feel like bugs.

The entire art of this rung is understanding that gap, knowing when it matters for your product, and choosing the exact fix that closes just enough of it without killing your throughput.

---

## What's actually happening

### Why replicate — read scale and survival from one mechanism

Replication means keeping a copy of the same data on more than one machine. You do it for two distinct reasons that happen to use the same infrastructure.

**Read scale.** A single database server can only process so many queries per second before it becomes the bottleneck. If your read:write ratio is high — a social feed, a product catalog, a user profile service — you can spread read traffic across multiple replicas while funneling all writes to a single primary. Five replicas each handling a fifth of your read load means five times the read throughput, without splitting the data or complicating write logic.

**Survival (high availability).** If your single database server dies, your entire product dies with it. With replicas, you have a promoted successor. When the primary fails, one replica is elected or promoted to become the new primary. The window of unavailability shrinks from "however long it takes to restore from backup" to "however long it takes to detect failure and reroute traffic" — often seconds to a minute.

Both benefits come from the same act: copying the data to another machine. The tradeoff is the same in both cases too: that copy might lag behind the original.

### Leader-follower, multi-leader, and leaderless

The three main topologies differ in how many machines can accept writes.

**Leader-follower (single leader, primary-replica).** One designated machine — the leader or primary — accepts all writes. It writes to its own storage, then streams those writes to followers (replicas, secondaries) as a replication log. Followers apply the log and answer read queries. This is the topology you get by default in most traditional relational databases and many managed cloud databases.

The write path is simple: all writes go to one place, so there is never a conflict about who has the authoritative version. The cost is that the leader is a single writer — it becomes your write throughput ceiling, and if it goes down, you need a failover process (automatic or manual) to promote a follower.

Reads can go to any follower. This is cheap, fast, and linear to scale. The risk is replication lag, which we will dissect shortly.

**Multi-leader (multi-primary).** Two or more machines can accept writes simultaneously. This is typically used when you need writes to land in more than one geographic region — you want users in Europe to write to a European datacenter without a round-trip to the US, and users in the US to write locally too. Both datacenters replicate to each other.

The benefit is low-latency writes from anywhere on earth and continued write availability if one region goes dark. The cost is that two leaders can accept conflicting writes for the same record at the same time. You now need a conflict-resolution strategy: last-write-wins by timestamp (lossy and vulnerable to clock skew), application-level merge (expensive to build), or designing data structures that are naturally merge-friendly (think counters and sets, not free-form text).

Multi-leader is powerful but carries a heavy complexity tax. Do not reach for it until geo-distributed writes are a real requirement.

**Leaderless.** No single machine is designated the writer. Instead, the client sends writes to multiple replicas simultaneously and considers the write successful once a quorum — say, two out of three — confirms it. Reads also go to multiple replicas in parallel; the client takes the most recent value from the quorum.

Leaderless systems trade coordination for raw availability. Because there is no leader to route around, the system can absorb failures of individual nodes without pausing writes at all. The tradeoff is that the client bears more coordination logic, and strong consistency is harder to guarantee without a strict quorum configuration (writes to W nodes, reads from R nodes, where W + R > N, the total replica count).

### Replication lag and the read-your-writes bug

Replication lag is the delay between when a write is committed on the leader and when it appears on a follower. Under normal conditions on a healthy network in the same datacenter, lag is milliseconds. Under load, cross-region replication, a follower that fell behind during a restart, or a network partition, lag can grow to seconds.

Milliseconds of lag is invisible to users. Seconds of lag is not.

The most notorious lag-induced bug is the read-your-writes failure. Here is the exact sequence:

1. A user submits a post. The write hits the leader and succeeds.
2. The app returns a success response and redirects the user to a page that shows their post.
3. That page's database query is routed to a follower.
4. The follower has not yet received the replication of the post.
5. The page loads. The post is missing.
6. The user, confused, posts again. Now there are duplicates — or they assume the app is broken and contacts support.

"I just posted something and it disappeared" is one of the most common user complaints in consumer apps running on follower-read architectures with naive routing. The bug is not in the write logic. The write succeeded. The bug is in reading from a lagging follower immediately after a write the same user just made.

A second class of bug is the monotonic reads violation. Imagine a user refreshing their inbox. The first refresh hits follower A, which has lag of 200 ms. The second refresh hits follower B, which just restarted and has lag of 4 seconds. The user sees newer messages appear on refresh one, then older messages on refresh two. Time appears to go backwards. Messages seem to vanish and reappear. This is just two followers with different lag levels, but it feels like data loss.

### Fixes — route post-write reads to leader, read-your-writes, monotonic reads

These are targeted fixes, not blunt instruments. You do not need to abandon replicas entirely.

**Read-your-writes consistency.** After a user performs a write, route their subsequent reads to the leader for a short window — say, until the system has confirmed the replica has caught up, or for a fixed period like one second. You can implement this by stamping the write with a sequence number or timestamp, passing that token to the client, and having the read path refuse to serve from a follower whose replication position is behind that token. The user sees their own write. Everyone else still reads from followers.

This is the minimum fix for the "my post disappeared" bug. It is targeted: only the user who wrote anything gets the slightly more expensive read. The rest of the user base continues enjoying cheap follower reads.

**Monotonic reads.** Route a given user's reads to the same follower for the duration of a session. If follower A handles your reads at the start of the session, it handles them throughout. You may see stale data, but you will never see older data on a later read than you saw on an earlier one — time does not go backwards. Session stickiness is the simplest implementation, using a consistent hash of the user ID to pick a replica.

**Synchronous replication for critical writes.** You can configure specific writes — or specific tables — to wait for at least one follower to acknowledge before returning success to the client. Now a follower is guaranteed to have the data before the user sees the success screen. The cost is higher write latency (you are waiting for a round trip to the follower) and reduced write throughput. This is appropriate for writes where staleness would be unacceptable: payment confirmations, password resets, anything the user will immediately verify.

The key insight is that these are not binary choices. You can run a mostly-eventual system with surgical read-your-writes and synchronous replication only where it matters. The bill is paid on the specific rows where you need freshness, not across the board.

### CAP made practical and PACELC

The CAP theorem states that in the presence of a network partition — a situation where some nodes cannot communicate with others — a distributed system must choose between Consistency (every read sees the latest write) and Availability (every request gets a response, even if it might be stale). You cannot guarantee both simultaneously during a partition.

The useful way to think about CAP is not as a static property of the system but as a question you answer at partition time: "When my replicas cannot reach the leader, do I let them continue serving potentially stale reads, or do I make them refuse to serve until connectivity is restored?"

If you allow stale reads during a partition, you are choosing availability over consistency. Your users get responses, but those responses might not reflect recent writes. This is appropriate for a social feed where showing a post that is a few seconds old is fine.

If you refuse to serve during a partition, you are choosing consistency over availability. Your users get errors instead of stale data. This is appropriate for a bank balance display — wrong data is worse than no data.

Most consumer products default to availability. Most financial and medical systems default to consistency.

PACELC extends the picture. Even when there is no partition — which is the normal state of a healthy system — there is a tradeoff between latency and consistency. If you want every read to reflect the latest write, every read must coordinate with the leader (or wait for a synchronous quorum), which costs latency. If you want low latency, you must allow reads from replicas that might lag. PACELC says: during a Partition choose Availability or Consistency; Else (normal operation) choose Latency or Consistency.

This is the more practically useful framing. The question is not just "what happens if the network breaks" but "what latency am I willing to charge users in normal operation in order to guarantee freshness?" A geographically distributed system where the nearest replica is in the same city as the user can provide very low latency reads that are slightly stale. Requiring a synchronous confirmation from a leader in another continent adds hundreds of milliseconds to every read. That is the latency-consistency dial.

**The strong-to-eventual spectrum as a product decision.** Strong consistency means every read sees the result of the most recent completed write. Eventual consistency means that if writes stop, replicas will converge to the same value — but during active writing, different replicas may serve different values. Between these poles are named intermediate points: read-your-writes, monotonic reads, consistent prefix reads (you never see writes out of order), and bounded staleness (you see data no older than X seconds). These are not academic distinctions. They map directly to observable user experiences, and the right placement on this spectrum is a product decision made from the product's real tolerance for those experiences — not a default you inherit from the database.

---

## The workflow (copy this)

Follow these six steps every time you add replication to a design.

**Step 1: Decide why you're replicating.**
Name the driving reason explicitly. Is it read scale (your read QPS exceeds what one machine can serve)? High availability (a single-node failure would be catastrophic)? Geo-distribution (users in multiple regions need low-latency writes)? The reason determines the topology.

**Step 2: Pick the topology.**
- Read scale or HA in a single region: leader-follower is almost always the right default. Simple, battle-tested, low coordination overhead.
- Geo-distributed writes where cross-region latency on every write is unacceptable: consider multi-leader, with a concrete conflict-resolution strategy identified upfront.
- Write availability over correctness (e.g., analytics ingestion, certain IoT workloads): leaderless is worth evaluating.
Write down the topology and the one-sentence justification.

**Step 3: Draw the write path and the read path.**
Literally trace it. Where does a write land first? How does it travel to replicas — synchronously before success is returned, or asynchronously after? Where can reads be served from? Are any reads required to go to the leader? This diagram is the artifact. It forces precision and makes the lag window visible.

**Step 4: Identify the lag-induced bug.**
Ask: what is the worst user-visible thing that happens if a follower is ten seconds behind? Name one concrete scenario. "User submits a review, refreshes their profile, review is missing." "User changes their password, tries to log in, old password is still accepted." This is not hypothetical — it will happen.

**Step 5: Apply the targeted fix.**
Match the bug to the minimum fix. Read-your-writes bug: route post-write reads for that user to the leader or use a replica position token. Monotonic reads bug: pin the user session to a single follower. Password or payment scenarios: synchronous replication or always-leader reads for that specific path. Do not over-fix. Do not make every read synchronous because one edge case requires it.

**Step 6: Place on the consistency spectrum and defend it.**
State explicitly: "This system is eventual consistency with read-your-writes for the user's own content." Or: "Account balance reads go to the leader — strong consistency there, eventual everywhere else." Then defend it from the product requirement. "The product team has accepted that a user might see a post from another user up to two seconds late. They have not accepted that a user might see their own post missing." That is your defense.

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
The tell: you add read replicas to relieve load, then start getting bug reports that look like data loss — users can't see records they just created, updates appear to revert. You're reading from followers immediately after writes without any routing logic.
Fix: audit every read path that follows a write in the same user flow. Apply read-your-writes routing or a replica position check on those paths. The rest of your reads can stay on followers.

**Pitfall 2: Multi-leader without a conflict-resolution plan.**
The tell: two users in different regions update the same record simultaneously, and one update silently disappears. Or your system picks a winner based on wall-clock timestamps, which are unreliable and can cause recent writes to be overwritten by older ones due to clock skew.
Fix: before choosing multi-leader, define the conflict-resolution strategy for every write-heavy entity. Last-write-wins requires synchronized clocks and accepts data loss. Application-level merge requires you to keep both versions and reconcile. CRDTs (conflict-free replicated data types) work for specific data shapes. If you cannot define a satisfactory strategy, reconsider whether you actually need multi-leader writes or whether a single-leader with cross-region read replicas is sufficient.

**Pitfall 3: Treating CAP as "pick two" trivia rather than a partition-time operational choice.**
The tell: you say "we chose AP" in the design document and never revisit it, then are surprised when a follower that's been partitioned for thirty seconds serves badly stale data on a critical path.
Fix: CAP is a decision about what your system does when connectivity breaks. Document it as a behavior: "During a network partition, read replicas will continue serving reads from their local state rather than returning errors." Then evaluate whether that behavior is acceptable for every read path that uses replicas. Some paths should probably return errors during extended partitions. Others genuinely can tolerate stale data. Make the choice per path, not per system.

**Pitfall 4: Ignoring the no-partition latency cost (PACELC).**
The tell: you chose "consistency" because it sounds safer, then discover that every read now requires a round trip to the leader in another datacenter, adding 150 ms of latency to the median user request. The system is technically correct but too slow to be useful.
Fix: separate the partition-time decision from the normal-operation decision. For normal operation, ask: what is the latency cost of guaranteeing consistency here, and is it worth it? Often the answer is: consistency on writes, eventual reads for most paths, synchronous or leader reads for the small number of paths where staleness would cause real harm.

**Pitfall 5: Promising strong consistency you cannot operationally deliver.**
The tell: the design document says "strong consistency" but the implementation uses asynchronous replication, and under any load spike the system quietly degrades to eventual behavior. Nobody notices until an incident.
Fix: strong consistency is a specific operational commitment. It means every read goes to a node that has confirmed the latest write — which means either routing all reads to the leader, or using synchronous quorum reads. If you cannot guarantee that in production, do not promise it. Be explicit about the model you can actually operate: "We target eventual consistency with typical lag under 500 ms, and we have read-your-writes routing for user-owned content."

---

## Terms used

- **Replication**: the practice of storing copies of the same data on multiple machines, so that reads can be served from multiple nodes and the system can survive the failure of any single node.

- **Leader / Primary**: in a leader-follower topology, the single machine that accepts all write operations. It is the authoritative source for the current state of the data.

- **Follower / Replica / Secondary**: a machine that receives a stream of writes from the leader, applies them to its local copy, and serves read queries. It does not accept client writes directly.

- **Multi-leader**: a topology where two or more machines can accept writes simultaneously. Required for geo-distributed write performance; introduces write conflicts that require an explicit resolution strategy.

- **Leaderless**: a topology where writes go directly to multiple replicas in parallel, and a write is considered successful once a quorum confirms it. No single machine is the authoritative writer.

- **Replication lag**: the delay between when a write is committed on the leader and when it is applied and visible on a follower. Normally milliseconds; can grow to seconds under load or network issues.

- **Read-your-writes consistency**: a guarantee that after a user performs a write, any subsequent read by the same user will reflect that write. Implemented by routing post-write reads to the leader or to a replica confirmed to be past the write's position.

- **Monotonic reads**: a guarantee that a user will never see older data on a later read than they saw on an earlier one within the same session. Implemented by pinning a user's reads to a single replica for the session.

- **Strong consistency**: every read reflects the result of the most recent completed write, regardless of which node serves the read. Requires coordination (leader reads or synchronous quorum reads) and pays a latency cost.

- **Eventual consistency**: if writes stop, all replicas will converge to the same value. During active writes, different replicas may return different values. The weakest consistency model and the cheapest in latency terms.

- **CAP theorem**: in the presence of a network partition, a distributed system must choose between Consistency (every read sees the latest write) and Availability (every request gets a response). You cannot guarantee both when nodes cannot communicate.

- **PACELC**: an extension of CAP that adds the normal-operation tradeoff — even without a partition, there is a choice between Latency and Consistency. Low-latency reads require allowing slightly stale data; guaranteed-fresh reads require coordination that adds latency.

- **Partition (network)**: a network condition where some nodes in a distributed system cannot communicate with others. Messages are lost or indefinitely delayed. CAP's "P" refers to this.

- **High availability (HA)**: the property of a system that continues to operate even when individual components fail. In a replication context, HA means promoting a follower to leader when the primary dies.

- **Failover**: the process of detecting that the current leader has failed and promoting a follower to become the new leader, along with rerouting client traffic to it. Can be automatic (common in managed databases) or manual.

---

## Going deeper

**Read:**
- For a deeper treatment of how replication logs work, how follower catch-up operates after a restart, and the precise definitions of the consistency models named here, the distributed systems literature on state machine replication and logical clocks is foundational.
- Revisit the Rung 5 caching lesson. The interaction between cache invalidation and replication lag is subtle: a cache might serve a value that was already stale on the follower it was populated from.

**Practice:**
- Take the running design you built in Rungs 1-5 (a feed or a URL shortener). Add a concrete replication plan using the artifact template above. Identify the one read path most likely to produce a read-your-writes failure and write the fix routing logic in pseudocode.
- Sketch the replication plan for two different products: a social feed (high read QPS, user-generated content, eventual consistency acceptable) and a banking transaction ledger (correctness critical, staleness unacceptable). Notice how different the consistency spectrum placements are, and why.

**Bridge to Rung 7 — Partitioning and Sharding:**
Replication copies the entire dataset to multiple machines. Every replica holds everything. This works until the dataset is too large to fit on a single machine — or until write throughput exceeds what a single leader can handle. At that point, replication alone cannot save you. You need to split the data across machines, giving each machine responsibility for only a slice of the dataset. That is sharding. The partition key decision you make in Rung 7 is as consequential as the topology decision you made here: the wrong key produces hot spots that bottleneck one shard the same way a single overloaded leader bottlenecks the whole system. The concepts build directly — read scaling through replication, write scaling and size scaling through partitioning, and both layers active in any system at sufficient scale.
