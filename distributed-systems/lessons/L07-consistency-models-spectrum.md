# Consistency Models as a Spectrum

> **"Consistent" is not a yes/no**: it's a menu, and picking the wrong item shows up as a confused-user support ticket.

**Tier:** Advanced  ·  **Lesson handle:** For one real feature, the user-visible behavior under three models (linearizable, read-your-writes session, bare eventual), the concrete anomaly under each weaker one, and a justified choice of which the feature needs.

---

## Intuition

Imagine ten people collaborating on a giant shared whiteboard in one room. Every person sees every pen stroke the instant it happens — the real-time, single-copy fantasy we implicitly assume when we write code.

Now stretch that room across three continents. Each person watches a camera feed of the whiteboard, and each feed has a different lag. Alice in New York draws a red circle. Bob in London sees it two seconds later; Carla in Tokyo, five. Bob draws a blue arrow pointing at Alice's circle — but when Carla sees Bob's arrow, she hasn't seen the circle yet, so the arrow points at nothing.

This is your distributed database. The whiteboard is the data, the camera feeds are replica reads, the lag is replica lag. The core question: what contract does the system promise about what each viewer sees, and in what order?

Different contracts are possible. Nobody publishes a stroke until everyone acknowledges it (linearizable — perfect but slow). Each viewer's own strokes always appear immediately to them (read-your-writes). Everyone eventually sees all strokes, with no promise about when (eventual). Each contract has a name, a cost, and a characteristic failure mode when you assume a stronger one than you have. The whiteboard carries us through every model.

```mermaid
sequenceDiagram
    participant A as Alice (writes circle)
    participant B as Bob (sees circle, draws arrow)
    participant C as Carla (lagging replica)
    A->>B: circle replicated
    B->>B: draws arrow at circle
    B->>C: arrow replicated (fast link)
    Note over C: sees arrow before circle —<br/>arrow points at nothing
    A-->>C: circle replicated (slow link)
```

**Concurrent replicas can deliver an effect (the arrow) before its cause (the circle) — the anomaly every consistency model above eventual exists to rule out.**

---

## What's actually happening

### The word "consistent" is doing too much work

In casual engineering conversation, "consistent" means at least five different things:

- "My data isn't corrupted." (data integrity — not what we mean here)
- "All my replicas agree." (replica coherence — close but imprecise)
- "I can always read what I just wrote." (read-your-writes — one session guarantee)
- "The system behaves like a single machine." (linearizability — the strongest model)
- "Everything is fine, I guess." (magical thinking)

A consistency model is a formal contract between the storage system and the application: given a history of reads and writes across multiple clients and replicas, which histories are legal? The model does not tell you how the system implements the guarantee — that is replication strategy and consensus, covered in rungs 8 and 9. It tells you what the application is allowed to observe.

The spectrum runs from the strongest, most expensive guarantees to the weakest, cheapest ones. Every point is a real trade-off, not a failing. The skill is knowing which point your feature actually needs.

### Linearizability: the illusion of one copy

A system is linearizable if every operation appears to take effect atomically at a single instant between its invocation and its completion, and the order of those instants is consistent with real time. Said differently: you can always find a sequential history — one operation at a time, one result each — that respects wall-clock order and explains every response every client got.

On the whiteboard: the moment Alice completes her red circle, every camera feed on earth shows it. There is no window during which some viewers see the circle and others do not. The system behaves exactly like a single server with a single copy. You never read a value older than the most recent completed write; two clients never disagree on the current value after both finish their operations.

The cost: the system must coordinate per operation. Before acknowledging a write, it must ensure every reader will now see the new value — generally synchronous replication or consensus, a round-trip to at least a quorum. Under a network partition, a linearizable system must refuse to serve the minority side, because serving it would break the illusion. Latency is never lower than the round-trip to your farthest necessary replica.

Appropriate for: distributed locks, leader election, account balance deductions — any place where two clients must never make conflicting decisions based on the same value.

### Sequential consistency: agreed order, not real-time order

Sequential consistency relaxes one constraint: operations must be seen in some single agreed-upon order, but that order need not match wall-clock time.

Imagine a facilitator who collects all strokes from all cameras and re-broadcasts them in a canonical sequence. Everyone sees the same sequence, but it may not reflect true real-time order: Alice drew her circle at 10:00:00 and Bob his arrow at 10:00:01, yet the facilitator might sequence them arrow-then-circle if that is consistent with what each person saw locally.

So any two clients agree on the order of operations, but an external observer with a precise clock might see the agreed order contradict real time. Sequential consistency is rarely what off-the-shelf databases promise under that name; you are more likely to meet it in academic treatments or CPU memory-model discussions.

### Causal consistency: what humans actually need most of the time

Causal consistency narrows the ordering guarantee to operations that are causally related. If write A happened-before write B (A caused, or could have influenced, B), every node must apply them in that order. Concurrent writes — no causal relationship — may be seen in different orders on different replicas, and that is fine.

The whiteboard: Bob saw Alice's circle, then drew his arrow in response. Causal consistency guarantees any viewer who sees Bob's arrow has already seen Alice's circle. It does not guarantee ordering between the circle and a star Carol drew independently at the same time — neither caused the other.

This matches human social intuition almost perfectly. We never want to see a reply before its original message, or a "you have been banned" action before the offensive post that triggered it. Causal consistency prevents exactly those violations.

The cost is substantially lower than linearizability: no global coordination per operation, only causal metadata (vector-clock tags or similar) traveling with writes, and replicas refusing to apply a write before its causal predecessors. This can often be satisfied with local information, so reads can still be served from nearby replicas.

### Eventual consistency: the floor of the spectrum

Eventual consistency makes the weakest promise: if you stop issuing new writes, all replicas will eventually converge to the same value. That is it. While writes are flowing — which in a live system they always are — you can read stale data, read different values from different replicas in the same second, and two clients can observe operations in different orders.

In practice, "eventually" is usually short — milliseconds to a few seconds under normal conditions. But the model provides no bound. Under heavy load, a slow replica, or a congested link, eventual might mean minutes.

On the whiteboard: different viewers see different states of the board at any instant, with no promise about ordering or when anyone catches up — only that if everyone stops drawing, they all eventually agree.

The failure modes are specific and predictable:

- **The stale profile edit.** You update your display name, refresh, and see your old name. You were routed to a replica that hasn't received the write.
- **The disappearing comment.** You post a comment, scroll, and it's gone. The read went to a different replica.
- **The flickering like count.** The count jumps between two values on successive refreshes because two replicas disagree and you are hitting both.
- **The resurrected deletion.** You delete a photo and it briefly reappears, served by a replica that hadn't received the delete.

These are not bugs in the colloquial sense — they are the defined behavior of the model. They become bugs only when your application promised users something stronger.

> **Common misconception:** "Eventual consistency is fine because replication lag is only a few milliseconds." The model gives no bound. Lag is milliseconds in healthy conditions and can be tens of seconds under load or failover — if your feature breaks at 10 seconds of lag, it cannot rely on eventual consistency, whatever the average is.

### Session guarantees: patching the gaps

Eventual consistency is cheap and widely deployed, but in its pure form it produces the anomalies above. Session guarantees are consistency promises scoped to a single client's session rather than the global system: no global coordination, but meaningful per-user monotonicity.

There are four classic session guarantees. The two you will use most:

**Read-your-writes.** After a client performs a write, its subsequent reads reflect that write. No one else is guaranteed to see it yet, but you will. Eliminates the "my profile edit disappeared" anomaly. Implementation: tag the write with a version token and route the client's subsequent reads to a replica that has caught up to at least that version, or to the primary.

**Monotonic reads.** Once a client has seen a value at time T, it never sees a value older than T. Time never goes backward for you. Eliminates the "like count flickering" anomaly. Implementation: track the client's observed high-water mark and route subsequent reads to a replica at or ahead of it.

Two more complete the picture:

**Monotonic writes.** A client's writes are applied in the order it issued them: no replica ever applies write B without first applying the same client's earlier write A. Prevents subtle re-ordering that could corrupt state.

**Writes-follow-reads.** If a client reads value V and then writes W, W is committed only after the write that produced V. This preserves causality for that client's session — a weaker cousin of causal consistency.

A system can offer some session guarantees without others. Combining read-your-writes, monotonic reads, and monotonic writes gives you PRAM (pipelined RAM) consistency, also called FIFO consistency; adding writes-follow-reads to those three yields causal consistency.

### Placing the models on the spectrum

```mermaid
graph TD
    A["Linearizability"] -->|"relaxes: real-time ordering requirement"| B["Sequential consistency"]
    B -->|"relaxes: global agreement on total order"| C["Causal consistency"]
    C -->|"relaxes: ordering of concurrent operations"| D["Eventual consistency + session guarantees"]
    D -->|"relaxes: per-client monotonicity"| E["Eventual consistency (bare)"]
```

**Each step down the spectrum trades away one specific guarantee in exchange for cheaper coordination, lower latency, and higher availability — and admits a new class of anomaly.**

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

Every step toward stronger consistency costs something, and not purely in latency:

**Linearizability** requires coordination on every write and on reads that must be fresh — at minimum one round-trip to a quorum. Under a network partition, the minority side must go offline or return errors. You are trading availability for the guarantee.

**Causal consistency** requires causal metadata on every message and replicas that buffer writes arriving out of causal order. The bookkeeping is non-trivial, especially fanned out across many nodes and services.

**Session guarantees** require sticky routing or version tokens the client presents on every read. Both add complexity to the routing layer and can degrade to primary reads if you are not careful.

**Eventual consistency** requires none of the above. Writes are acknowledged at the nearest replica; reads are served from the nearest replica. Latency and availability are as good as the network and replication factor allow. The cost is paid entirely in application complexity: you must design your product to tolerate the anomalies.

This cost gradient is why the engineering rule exists.

### The engineering rule: weakest model that keeps the product correct

This is the single most practical takeaway from this lesson.

Use the weakest consistency model that prevents the anomalies your feature cannot tolerate.

Not the weakest model you think you can get away with. Not the strongest model because it is "safer." The weakest model where the product is still correct by your product definition. This requires articulating, for each feature, what "correct" means — a product and engineering conversation, not a purely technical one.

> **Common misconception:** "When in doubt, use the strongest model — it can't hurt." It can: linearizability costs latency on every operation and availability during partitions. Over-paying is a real failure mode (see Pitfall 5), just quieter than under-paying.

Some examples:

- **Inventory counter for a flash sale.** Overselling by even one unit is a business problem. Use linearizability on the decrement operation. Pay the coordination cost.
- **Social feed showing posts from people you follow.** A post appearing a second late is fine, as is cross-person reordering. Eventual consistency is correct here.
- **Your own profile settings.** If you change your display name, you must see the new name on refresh. Read-your-writes is sufficient; you do not need linearizability.
- **Comment thread.** You must never see a reply before the original message. Causal consistency is the correct model. Bare eventual is not.
- **Real-time collaborative document.** Concurrent edits must converge without losing data. This needs conflict resolution on top of causal consistency, or a CRDT.
- **Shopping cart.** Adding items must never be lost; reads can be briefly stale. Monotonic reads plus at-least-once delivery is reasonable. The cart does not need linearizability.

Notice the pattern: the model choice is driven by the anomaly, and the anomaly is driven by the product definition of correctness.

---

## The workflow (copy this)

Use this workflow any time you are designing or auditing a feature that touches replicated data.

**Step 1: Name the feature and its data.**
One sentence: what data is being read or written, and by whom?

**Step 2: Write the anomaly story for eventual consistency.**
Assume bare eventual. What is the worst-case user-visible behavior? Be specific — not "data could be stale" but the actual support ticket: "User updates billing address, checks out, order ships to old address."

**Step 3: Check whether read-your-writes eliminates it.**
Would the anomaly go away if the same user always reads their own writes? If yes, a session guarantee may be sufficient.

**Step 4: Check whether monotonic reads eliminates it.**
Would the anomaly go away if the user's view of the data only moves forward? If yes, add monotonic reads.

**Step 5: Check whether causal consistency eliminates it.**
Is there a cross-user causality violation? (Reply before message, action before trigger.) If yes, you need at least causal consistency.

**Step 6: Check whether only linearizability will do.**
Is there a competing-write scenario where two clients must never both believe they won? (Lock acquisition, inventory decrement, unique username claim.) If yes, you need linearizability.

**Step 7: Record your choice and the anomaly it prevents.**
Write it down in the ticket or design doc: "This feature uses read-your-writes because: ..." This prevents the next engineer from silently upgrading or downgrading the requirement.

**Step 8: Verify your infrastructure actually provides the model you chose.**
Check how reads are routed and whether writes replicate synchronously or asynchronously. A routing configuration change can silently downgrade your consistency model.

```mermaid
flowchart TD
    S["Write the bare-eventual anomaly story"] --> Q1{"Fixed by reading<br>your own writes?"}
    Q1 -->|Yes| RYW["Read-your-writes session guarantee"]
    Q1 -->|No| Q2{"Fixed by view never<br>going backward?"}
    Q2 -->|Yes| MR["Monotonic reads"]
    Q2 -->|No| Q3{"Cross-user causality violation?<br>(reply before message)"}
    Q3 -->|Yes| CC["Causal consistency"]
    Q3 -->|No| Q4{"Competing writes where two clients<br>must never both win?"}
    Q4 -->|Yes| LIN["Linearizability"]
    Q4 -->|No| EV["Bare eventual is fine"]
    RYW --> V["Record choice + verify infrastructure provides it"]
    MR --> V
    CC --> V
    LIN --> V
    EV --> V
```

**Walk down from the cheapest fix: pick the first model that eliminates your feature's specific anomaly, then verify your infrastructure actually delivers it.**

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
The tell: your code reads from the database and immediately makes a decision that would be wrong if the value is one second old, but you never asked what consistency model the read uses. Most databases default to something weaker than linearizable for performance: Cassandra and DynamoDB default to eventual; PostgreSQL read replicas are asynchronously replicated. Even databases that advertise strong consistency often have read modes that bypass the guarantee.
Fix: check the default read consistency of every data store you use and make the consistency level explicit in the query or client configuration. Never assume.

**Pitfall 2: Promising read-your-writes but routing reads to a lagging replica.**
The tell: a "save settings" endpoint writes to the primary, but the next page load hits a round-robin load balancer that sends the read to a replica 200ms behind. Users see old settings; support tickets arrive.
Fix: after a write the user must immediately see, either route the subsequent read to the primary, or pass a consistency token (the write's logical timestamp) so reads only go to a replica that has caught up. Many databases support this as a "read-after-write" or "session consistency" mode.

**Pitfall 3: Conflating eventual with "fast."**
The tell: "eventual consistency is fine because replication is fast in practice" used to justify eventual for a feature that cannot tolerate stale reads. In healthy conditions, lag may be 5ms; under load, failover, or a slow follower, it may be 30 seconds or longer.
Fix: test under degraded conditions. Inject artificial replica lag and run your feature. If the behavior is unacceptable under 10 seconds of lag, you cannot rely on eventual consistency, whatever the average is.

**Pitfall 4: Ignoring monotonic-read violations on refresh.**
The tell: a user refreshes and sees older data than before the refresh. Common with read replicas behind a load balancer and stateless sessions — each request may hit a different replica, so the user's view of time oscillates backward.
Fix: sticky sessions (same client, same replica), or read tokens where the client presents its observed high-water mark and the server routes to a caught-up replica, or document the limitation and make the product tolerant of it.

**Pitfall 5: Using strong consistency where causal would do (over-paying).**
The tell: a social feature — comment threads, notification feeds, activity logs — runs on synchronous replication or a linearizable store, adding latency to every write, when the actual requirement is only that replies appear after their parents.
Fix: audit the actual anomaly the feature cannot tolerate. If it is only causal ordering, a causally consistent store or a simple parent-pointer check on reads may suffice. Linearizability for social feeds pays for a guarantee nobody needs.

**Pitfall 6: Describing models abstractly instead of as user anomalies.**
The tell: design documents say "this service uses eventual consistency" without specifying what that means for the user. The next engineer assumes it is fine. A year later a critical feature silently depends on a stronger guarantee that was never validated.
Fix: always translate the model into the specific user-visible anomaly that becomes possible under weaker models — the artifact template is the habit. If you cannot describe the anomaly in one concrete sentence, you do not understand the model well enough to choose it.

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

## Check yourself

1. What does linearizability guarantee that sequential consistency does not?
2. A user posts a comment, refreshes, and the comment is gone. Which session guarantee is missing, and what is one implementation that provides it?
3. Why does a comment thread need causal consistency rather than bare eventual — and why does it *not* need linearizability?
4. Your feature works fine with 5ms replica lag. What must you verify before declaring eventual consistency acceptable?
5. State the engineering rule for choosing a consistency model, and name one failure mode of ignoring it in each direction.

<details><summary>Answers</summary>

1. That the single agreed order of operations also respects real time (wall-clock order). Sequential consistency guarantees one total order everyone agrees on, but that order may contradict real time.
2. Read-your-writes. One implementation: tag the write with a version token and route the client's subsequent reads to a replica that has caught up to at least that version (or to the primary).
3. Bare eventual can show a reply before its parent message — a causality violation users notice. Causal consistency orders causally related writes everywhere. Linearizability is unnecessary because there is no competing-write scenario: nothing requires all users to agree on a real-time total order of comments.
4. Behavior under degraded conditions — inject artificial lag (seconds to tens of seconds) and confirm the feature is still acceptable. The model gives no bound on "eventually"; average lag is not a guarantee.
5. Use the weakest model that prevents the anomalies your feature cannot tolerate. Too weak: user-visible anomalies become product bugs (stale profile edits, oversold inventory). Too strong: over-paying in latency on every operation and lost availability during partitions.

</details>

---

## TL;DR

- A consistency model is a contract about which read/write histories are legal — not about how replication is implemented.
- Linearizability = the illusion of one copy respecting real time; needed for locks, leader election, inventory decrements; costs a quorum round-trip per operation and availability during partitions.
- Sequential consistency = one agreed total order that need not match wall-clock time; mostly academic/CPU-memory-model territory.
- Causal consistency = causally related writes are ordered everywhere, concurrent writes are not; prevents reply-before-message; much cheaper than linearizable.
- Eventual consistency = replicas converge only if writes stop; anomalies (stale reads, disappearing writes, flicker, resurrected deletes) are defined behavior, not bugs.
- "Eventually" has no bound — milliseconds normally, possibly minutes under load or failover. Test with injected lag.
- Session guarantees (read-your-writes, monotonic reads, monotonic writes, writes-follow-reads) fix per-user anomalies without global coordination; the first three = PRAM/FIFO, all four = causal.
- The engineering rule: use the weakest model that prevents the anomalies your feature cannot tolerate — anomaly-driven, product-defined.
- Always translate a model choice into the concrete support ticket it prevents, record it in the design doc, and verify the read/write path actually provides it.
