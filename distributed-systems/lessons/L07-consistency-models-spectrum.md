# Consistency Models as a Spectrum

> **"Consistent" is not a yes/no**: it's a menu, and picking the wrong item shows up as a confused-user support ticket.

**Tier:** Advanced  ·  **Lesson handle:** For one real feature, the user-visible behavior under three models (linearizable, read-your-writes session, bare eventual), the concrete anomaly under each weaker one, and a justified choice of which the feature needs.

---

## Intuition

Imagine a team of ten people collaborating on a giant shared whiteboard in a conference room. In the ideal world, every person sees every pen stroke the instant it happens. That is the real-time, single-copy fantasy we implicitly assume when we write code.

Now stretch that room across three continents. Each person is now watching a camera feed of the whiteboard, and each feed has a different lag. Alice in New York draws a red circle. Bob in London sees it two seconds later. Carla in Tokyo sees it five seconds later. Meanwhile Bob draws a blue arrow that points at Alice's circle — except when Carla finally sees Bob's arrow, she hasn't seen the circle yet, so the arrow appears to point at nothing.

This is your distributed database. The whiteboard is the data. The camera feeds are replica reads. The lag is replica lag. And the core question of this lesson is: what contract does the system promise about what each viewer sees, and in what order?

Different contracts are possible. You could say: nobody publishes a stroke until everyone acknowledges it (linearizable — perfect but slow). You could say: each viewer's own strokes always appear immediately to them (read-your-writes). You could say: everyone will eventually see all the strokes, in some order, but we make no promises about when or in what sequence (eventual). Each contract has a name, a cost, and a characteristic failure mode when you accidentally assume a stronger one than you actually have.

The whiteboard analogy will carry us through every model. Keep it in mind.

---

## What's actually happening

### The word "consistent" is doing too much work

In casual engineering conversation, "consistent" means at least five different things:

- "My data isn't corrupted." (data integrity — not what we mean here)
- "All my replicas agree." (replica coherence — close but imprecise)
- "I can always read what I just wrote." (read-your-writes — one session guarantee)
- "The system behaves like a single machine." (linearizability — the strongest model)
- "Everything is fine, I guess." (magical thinking)

A consistency model is a formal contract between the storage system and the application. It answers the question: given a history of reads and writes across multiple clients and replicas, which histories are legal? The model does not tell you how the system implements the guarantee — that is replication strategy and consensus, covered in rungs 8 and 9. It tells you what the application is allowed to observe.

There is a spectrum running from the strongest, most expensive guarantees at one end to the weakest, cheapest ones at the other. Every point on the spectrum is a real trade-off, not a failing. The skill is knowing which point your feature actually needs.

### Linearizability: the illusion of one copy

Linearizability is the gold standard. A system is linearizable if every operation appears to take effect atomically at a single instant between its invocation and its completion, and the order of those instants must be consistent with real time. Said differently: you can always find a sequential history — one operation at a time, one result each — that is consistent with wall-clock order and explains every response every client got.

Return to the whiteboard. Under linearizability, the moment Alice completes her red circle, every camera feed on earth shows it. There is no window during which some viewers see the circle and others do not (except during the operation itself, while Alice is still drawing). Once her pen lifts, the circle is universally visible.

The consequence for users: the system behaves exactly like a single server with a single copy of the data. You never see a read return a value older than the most recent completed write. You never see two clients disagree on the current value after both have finished their operations.

The cost: to achieve this, the system must coordinate per operation. Before acknowledging a write, it needs to ensure every reader will now see the new value — which generally means synchronous replication or consensus. Every operation pays a round-trip penalty to at least a quorum of nodes. Under a network partition, a linearizable system must refuse to serve reads or writes on the minority side, because serving them would break the illusion. Latency is never lower than the round-trip to your farthest necessary replica.

Linearizability is appropriate for: distributed locks, leader election, account balance deductions, any place where two clients must never make conflicting decisions based on the same value.

### Sequential consistency: agreed order, not real-time order

Sequential consistency relaxes one constraint: operations must be seen in some single agreed-upon order, but that order does not have to match wall-clock time.

Imagine our whiteboard has a facilitator who collects all strokes from all cameras and re-broadcasts them in a canonical sequence. Everyone sees the same sequence, but the sequence may not reflect the true real-time order. Alice drew her circle at 10:00:00, Bob drew his arrow at 10:00:01 in real time — but the facilitator might sequence them as arrow-then-circle if that is consistent with what each person saw locally.

The practical implication: if you and another client both observe the global state, you will agree on the order of operations — but an external observer with a precise clock might see that the agreed order contradicts real time. Sequential consistency is stronger than eventual but weaker than linearizable. It is rarely what off-the-shelf databases actually promise under that name; you are more likely to encounter it in academic treatments or in CPU memory model discussions.

### Causal consistency: what humans actually need most of the time

Causal consistency narrows the ordering guarantee to operations that are causally related. If write A happened-before write B (A caused B, or at least A could have influenced B), then every node must apply them in that order. Concurrent writes — ones with no causal relationship — may be seen in different orders on different replicas, and that is fine.

The whiteboard: Bob draws his arrow in response to Alice's circle. He saw her circle, then drew. Causal consistency guarantees that any viewer who sees Bob's arrow will have already seen Alice's circle, because there is a causal chain: Alice's circle caused Bob to see it which caused Bob to draw his arrow. What causal consistency does not guarantee: if Carol independently draws a star at the same time as Alice draws her circle, different viewers might see the star before the circle or the circle before the star. That is acceptable because neither drawing caused the other.

This matches human social intuition almost perfectly. We never want to see a reply before its original message. We never want to see a "you have been banned" moderation action before the offensive post that triggered it. Causal consistency prevents exactly those violations.

The cost of causal consistency is substantially lower than linearizability. It does not require global coordination per operation; it requires only that causal metadata (vector clock tags or similar) travels with writes and that replicas refuse to apply a write before its causal predecessors. This can often be satisfied with local information, making it possible to serve reads from nearby replicas while still providing meaningful ordering guarantees.

### Eventual consistency: the floor of the spectrum

Eventual consistency makes the weakest promise: if you stop issuing new writes, all replicas will eventually converge to the same value. That is it. While writes are flowing — which in a live system they always are — you can read stale data, you can read different values from different replicas in the same second, and two clients can observe operations in different orders.

In practice, "eventually" is usually short — milliseconds to a few seconds under normal conditions. But the model provides no bound. Under heavy load, a slow replica, or a congested link, eventual might mean minutes.

Return to the whiteboard. Under eventual consistency, different viewers see different states of the board at any instant. Carla might still see Alice's original empty corner while Bob has already seen four new drawings appear. There is no promise about ordering, no promise about when Carla catches up. The only promise is that if everyone stops drawing, they will all eventually agree.

The failure modes are specific and predictable:

- **The stale profile edit.** You update your display name, refresh the page, and see your old name. You are being routed to a replica that hasn't received the write yet.
- **The disappearing comment.** You post a comment, immediately scroll up and down, and your comment is gone. The read went to a different replica.
- **The flickering like count.** The like count jumps between two values on successive refreshes because two replicas disagree and you are hitting both.
- **The resurrected deletion.** You delete a photo, it briefly reappears. A replica that hadn't received the delete served a subsequent read.

These are not bugs in the colloquial sense — they are the defined behavior of the model. They become bugs only when your application promised users something stronger.

### Session guarantees: patching the gaps

Eventual consistency is cheap and widely deployed, but in its pure form it produces the kinds of user-visible anomalies listed above. Session guarantees are a set of consistency promises scoped to a single client's session rather than the global system. They are a middle ground: you do not pay for global coordination, but you do get meaningful per-user monotonicity.

There are four classic session guarantees. The two you will use most are:

**Read-your-writes.** After a client performs a write, its subsequent reads will reflect that write. No one else is guaranteed to see it yet, but you will. This eliminates the "my profile edit disappeared" anomaly. Implementation: the system tags your write with a version token and routes your subsequent reads to a replica that has caught up to at least that version, or the primary itself.

**Monotonic reads.** Once a client has seen a value at time T, it will never see a value older than T. Time never goes backward for you. This eliminates the "like count flickering" anomaly. Implementation: the system tracks the high-water mark of what you have observed and ensures subsequent reads go to a replica at or ahead of that mark.

Two additional session guarantees complete the picture:

**Monotonic writes.** A client's writes are applied in the order it issued them. If you send write A and then write B, no replica will ever apply B without having first applied A. This prevents subtle re-ordering that could corrupt state.

**Writes-follow-reads.** If a client reads a value V and then writes W, W will be committed only after the write that produced V has been committed. This preserves causality for that client's session, making it a weaker cousin of causal consistency.

A system can offer some session guarantees without others. Offering all four gets you PRAM (pipelined RAM) consistency, a model sometimes also called FIFO consistency.

### Placing the models on the spectrum

Here is the spectrum from strongest to weakest, with the key property that each step weakens:

```
Linearizability
    | relaxes: real-time ordering requirement
    v
Sequential consistency
    | relaxes: global agreement on total order
    v
Causal consistency
    | relaxes: ordering of concurrent operations
    v
Eventual consistency  (+ optional session guarantees)
    | relaxes: per-client monotonicity
    v
Eventual consistency (bare)
```

Each step down the spectrum means cheaper coordination, lower latency, higher availability — and a new class of anomaly that becomes possible.

### Translating models into user-visible anomalies

Abstract model definitions are easy to forget. Concrete user-visible anomalies are not. For every system you build, translate the model into the failure story.

| Model | What the user might experience |
|---|---|
| Linearizable | Nothing surprising. Every read reflects the latest completed write. The system may be slower or unavailable during a partition. |
| Sequential consistency | Users who compare notes in real time might see different sequences of events, but each user sees a consistent story internally. |
| Causal consistency | Two users who haven't communicated might see events in different orders. But reply-before-message and action-before-trigger violations never occur. |
| Read-your-writes (session) | Your own edits always appear to you. Other users may see stale data for a short time. |
| Monotonic reads (session) | The data you see never goes backward. But on first load you might see something stale. |
| Bare eventual | Any of: stale reads, disappearing writes, flickering values, resurrected deletions. Temporary but real. |

### The cost gradient

Every step toward stronger consistency costs something. The costs are real and not purely about latency:

**Linearizability** requires coordination on every write and on reads that must be fresh. This means at minimum one round-trip to a quorum. Under a network partition, the minority side must go offline or return errors. You are trading availability for the guarantee.

**Causal consistency** requires causal metadata to travel with every message and for replicas to buffer writes that arrived out of causal order. The bookkeeping is non-trivial, especially as you fan out across many nodes and services.

**Session guarantees** require sticky routing or read-your-writes tokens (a version number the client presents on every read). Both add complexity to your routing layer and can degrade to primary reads if you are not careful.

**Eventual consistency** requires none of the above. Writes are acknowledged at the nearest replica; reads are served from the nearest replica. Latency is as low as the network allows. Availability is as high as the replication factor supports. The cost is paid entirely in application complexity: you must design your product to tolerate the anomalies.

This cost gradient is why the engineering rule exists.

### The engineering rule: weakest model that keeps the product correct

This is the single most practical takeaway from this lesson.

Use the weakest consistency model that prevents the anomalies your feature cannot tolerate.

Not the weakest model you think you can get away with. Not the strongest model because it is "safer." The weakest model where the product is still correct by your product definition.

This requires articulating, for each feature, what "correct" means. It is a product and engineering conversation, not a purely technical one.

Some examples:

- **Inventory counter for a flash sale.** Overselling by even one unit is a business problem. Use linearizability on the decrement operation. Pay the coordination cost.
- **Social feed showing posts from people you follow.** A post appearing a second late is fine. You can tolerate seeing things out of order across different people. Eventual consistency is correct here.
- **Your own profile settings.** If you change your display name, you must see your new name on refresh. Read-your-writes session guarantee is sufficient. You do not need linearizability.
- **Comment thread.** You must never see a reply before the original message. Causal consistency is the correct model. Bare eventual is not.
- **Real-time collaborative document.** Concurrent edits must converge without losing data. This needs conflict resolution on top of causal consistency, or a CRDT.
- **Shopping cart.** Adding items must never be lost. Reads can be briefly stale. Monotonic reads plus at-least-once delivery is reasonable. The cart does not need linearizability.

Notice the pattern: the model choice is driven by the anomaly, and the anomaly is driven by the product definition of correctness.

---

## The workflow (copy this)

Use this workflow any time you are designing or auditing a feature that touches replicated data.

**Step 1: Name the feature and its data.**
Write one sentence: what data is being read or written, and by whom?

**Step 2: Write the anomaly story for eventual consistency.**
Assume bare eventual. What is the worst-case user-visible behavior? Be specific. Not "data could be stale" — write the actual support ticket: "User updates billing address, checks out, order ships to old address."

**Step 3: Check whether read-your-writes eliminates it.**
Would the anomaly go away if the same user always reads their own writes? If yes, a session guarantee may be sufficient.

**Step 4: Check whether monotonic reads eliminates it.**
Would the anomaly go away if the user's view of the data only moves forward? If yes, add monotonic reads.

**Step 5: Check whether causal consistency eliminates it.**
Is there a cross-user causality violation? (Reply before message, action before trigger.) If yes, you need at least causal consistency.

**Step 6: Check whether only linearizability will do.**
Is there a competing-write scenario where two clients must never both believe they won? (Lock acquisition, inventory decrement, unique username claim.) If yes, you need linearizability.

**Step 7: Record your choice and the anomaly it prevents.**
Write it down in the ticket or design doc. "This feature uses read-your-writes because: ..." This prevents the next engineer from silently upgrading or downgrading the requirement.

**Step 8: Verify your infrastructure actually provides the model you chose.**
Check how your reads are routed. Check whether your writes are synchronous or async to replicas. A routing configuration change can silently downgrade your consistency model.

---

## Produce the artifact

The output of this workflow is a per-feature consistency table. Here is the template. Fill it in for the feature you are currently designing or auditing.

```
# Consistency Model Decision — [Feature Name]

## Feature description
[One sentence: what data, what operation, which users]

## Anomaly analysis

| Model                  | User-visible behavior                                      | Acceptable? |
|------------------------|------------------------------------------------------------|-------------|
| Linearizable           | [describe — usually: no surprising behavior]               | Yes / Over-paying? |
| Causal consistency     | [describe cross-user ordering visible to users]            | Yes / No    |
| Read-your-writes       | [describe: own edits visible; others may see stale]        | Yes / No    |
| Monotonic reads        | [describe: no backward time for this user]                 | Yes / No    |
| Bare eventual          | [describe the specific anomaly: stale X, flickering Y]     | Yes / No    |

## Chosen model
[Name the weakest model where every "Acceptable?" above is "Yes"]

## Justification
[One paragraph: what anomaly you are preventing, why it matters for this product,
and why a stronger model would be over-paying]

## Infrastructure check
- Read path: [where reads are routed — primary, nearest replica, session-pinned replica]
- Write path: [sync/async replication, quorum size if applicable]
- Does the infrastructure actually provide the chosen model? [Yes / No / Needs validation]

## Open questions
- [Any unresolved concerns about routing, failover behavior, or edge cases]
```

---

## Pitfalls

**Pitfall 1: Assuming linearizability by default.**
The tell: your code calls a database read and immediately makes a decision that would be wrong if the value is one second old, but you never asked what consistency model the read uses. Most databases default to something weaker than linearizable for performance. Cassandra and DynamoDB default to eventual. PostgreSQL read replicas are asynchronously replicated. Even databases that advertise strong consistency often have read modes that bypass the guarantee.
Fix: check the default read consistency of every data store you use. Make the consistency level explicit in the query or client configuration. Never assume.

**Pitfall 2: Promising read-your-writes but routing reads to a lagging replica.**
The tell: you have a "save settings" endpoint that writes to the primary, but the subsequent page load hits a round-robin load balancer that sends the read to a replica. The replica is 200ms behind. Users see their old settings. Support tickets arrive.
Fix: after a write that the user must immediately see, either route the subsequent read to the primary, or pass a consistency token (the write's logical timestamp) to the load balancer so it routes only to a replica that has caught up. Many databases support this as a "read-after-write" or "session consistency" mode.

**Pitfall 3: Conflating eventual with "fast."**
The tell: the argument "eventual consistency is fine because replication is fast in practice" is used to justify eventual consistency for a feature that actually cannot tolerate stale reads. In healthy conditions, replication lag may be 5ms. Under load, failover, or a slow follower, it may be 30 seconds or longer.
Fix: test under degraded conditions. Inject artificial replica lag and run your feature. If the behavior is unacceptable under 10 seconds of lag, you cannot rely on eventual consistency even if average lag is 5ms.

**Pitfall 4: Ignoring monotonic-read violations on refresh.**
The tell: a user refreshes the page and sees older data than they saw before the refresh. This is especially common in systems that use read replicas behind a load balancer and where the session is stateless. Each request may hit a different replica; if one replica is ahead of another, the user's view of time can oscillate backward.
Fix: implement sticky sessions (same client always goes to the same replica), or implement read tokens where the client presents its observed high-water mark and the server routes to a replica that has caught up, or document this as a known limitation and make the product tolerant of it.

**Pitfall 5: Using strong consistency where causal would do (over-paying).**
The tell: a social feature — comment threads, notification feeds, activity logs — is running with synchronous replication or a linearizable store, adding meaningful latency to every write, when the actual correctness requirement is only that replies appear after their parent messages.
Fix: audit the actual anomaly the feature cannot tolerate. If it is only a causal ordering requirement, a causally consistent store or a simple parent-pointer check on reads may be sufficient. Linearizability for social feeds is paying for a guarantee nobody needs.

**Pitfall 6: Describing models abstractly instead of as user anomalies.**
The tell: design documents say "this service uses eventual consistency" without specifying what that means for the user. The next engineer assumes it is fine. A year later a critical feature silently depends on a stronger guarantee that was never validated.
Fix: always translate your consistency model into the specific user-visible behavior and the specific anomaly that becomes possible under weaker models. The artifact template in this lesson is the habit. If you cannot describe the anomaly in one concrete sentence, you do not understand the model well enough to choose it.

---

## Terms used

- **Consistency model** — the contract between storage and application defining what values a read may return relative to recent writes; answers "which histories of reads and writes are legal?"

- **Linearizability** — the strongest single-object model: the system behaves as one copy with each operation taking effect at a single instant respecting real-time order; any two clients who finish their operations agree on the current value.

- **Sequential consistency** — a model where all nodes agree on one total order of operations, not necessarily matching real time; weaker than linearizable because the agreed order need not respect wall-clock order.

- **Causal consistency** — a model guaranteeing causally related operations are seen in order everywhere, while allowing concurrent (causally unrelated) operations to be seen in different orders on different replicas; never allows a reply to appear before its message.

- **Eventual consistency** — a model promising only that replicas converge if writes stop; while writes are flowing, reads may return stale values, different replicas may disagree, and there is no ordering guarantee.

- **Read-your-writes** — a session guarantee that a client always sees its own most recent write in subsequent reads; does not require other clients to see the write yet.

- **Monotonic reads** — a session guarantee that a client never sees data go backward in time across successive reads; once you have seen value V, you will never subsequently see a value older than V.

- **Monotonic writes** — a session guarantee that a client's writes are applied in the order it issued them; no replica will apply write B without having first applied write A from the same client.

- **Session guarantee** — a consistency promise scoped to a single client's session rather than the global system; cheaper than global coordination while eliminating the most user-visible anomalies.

- **Stale read** — a read that returns an older value because the replica serving it has not yet received the latest write; the defining failure mode of eventual consistency.

- **Replica lag** — the delay between a write being accepted by the primary and a given replica reflecting it; determines how stale a read from that replica can be.

---

## Going deeper

**Read:**
- Herlihy and Wing, "Linearizability: A Correctness Condition for Concurrent Objects" (1990) — the formal definition of linearizability, worth reading once for precise vocabulary.
- Bailis et al., "Highly Available Transactions: Virtues and Limitations" (VLDB 2014) — a clear taxonomy of which consistency models are achievable without sacrificing availability; the session guarantees in this lesson are precisely the "highly available" ones from that paper.
- The Jepsen project analyses (jepsen.io) — empirical studies of what consistency guarantees real databases actually provide under failure, as opposed to what they advertise; essential reading for calibrating trust in vendor documentation.

**Practice:**
- Take a feature you are currently building or maintaining. Fill out the artifact template from this lesson. Be honest about what model your infrastructure actually provides on the read path.
- Find a database you use. Look up its default read consistency mode and its strongest available read consistency mode. Understand what you have to do to opt into the stronger guarantee, and what it costs.
- Write the support ticket that would arrive if your feature silently dropped from its current consistency model to bare eventual. If you cannot write a specific ticket, the model may not matter for this feature.

**Bridge to Rung 8 — CAP as a Daily Dial, and Replication:**
Every step toward stronger consistency has a cost: latency goes up, and during a network partition availability goes down. This lesson showed you the spectrum of contracts. Rung 8 names the mechanism that forces the trade-off. The CAP theorem formalizes that during a partition you must choose between consistency (serving fresh data) and availability (serving any data at all). PACELC extends the insight to the common case: even without a partition, every read and write on a replicated system is a dial between latency and consistency. Rung 8 then shows how replication topologies — leader/follower, multi-leader, quorum reads — are the physical implementation of where you set that dial for each subsystem. The consistency model you chose in this lesson is the target; the replication strategy is how you hit it.
