# L03 — Replication Lag and Read Guarantees

> Async replicas serve the recent past; three named guarantees — read-your-writes, monotonic reads, consistent prefix — are the contracts that stop users from noticing.

**Tier:** 3/10 - Lag Pathologies | **Lesson handle:** `replication-lag`

## Intuition

In L02 you built a single-leader system: one node orders the writes, followers replay its diary. If your followers are asynchronous — and at any interesting scale they are, because synchronous replication to every follower would make one slow node stall every write — then every follower is a **time traveler from the recent past**. It has a perfectly correct copy of the database *as it existed some moments ago*. Usually "some moments" is milliseconds. Sometimes — during a load spike, a network hiccup, a big schema migration, a follower restart — it's seconds or minutes.

Here's the thing that makes this a design problem rather than a footnote: **reads scale by going to followers.** The whole point of read replicas is to spread queries across them. So your users are constantly reading from the past, and the question is not "how do we eliminate lag" (you can't, physics and queues exist) but "which *specific weirdness* will users see, and what promise do we make to hide each one?"

The vague promise most systems make is **eventual consistency**: if you stop writing, all replicas eventually converge to the same value. Notice what that promise does *not* say. It puts no bound on "eventually" — the lag is unbounded in theory. It says nothing about what you see *while* writes are happening, which is always. "Eventual consistency" is less a guarantee and more a confession.

The useful move — this is the heart of DDIA chapter 5's lag section — is to stop talking about consistency as one dial from "eventual" to "strong" and instead name the **specific anomalies** users experience and the **specific guarantee** that kills each one:

| You experience... | The fix is called... |
|---|---|
| I posted a comment, refreshed, and my comment is gone | Read-your-writes |
| I saw a comment, refreshed, and it *un-happened* — time ran backwards | Monotonic reads |
| I saw the answer to a question before I saw the question | Consistent prefix reads |

Each guarantee is cheaper than full-blown strong consistency, and each can be bolted onto an eventually-consistent read path with a targeted technique. That's the skill this rung teaches: diagnose the anomaly, prescribe the minimal guarantee, know how it's implemented and what it costs.

## What's actually happening

### Where lag comes from

A follower applies the leader's replication log in order. Lag is simply the distance between the leader's newest committed write and the last log position the follower has applied. It grows when:

- The follower is busy serving reads and can't apply the log as fast as it arrives.
- The network between leader and follower is slow or partitioned briefly.
- A single huge transaction (bulk update, migration) lands on the leader and the follower must chew through it.
- The follower restarted and is catching up from a snapshot.

Under light load, lag on a healthy LAN replica is typically tiny — small enough that nobody notices. But it is a *distribution with a tail*, and the anomalies below live in the tail. A system that is fine 99.9% of the time still shows a vanished comment to someone every day if it serves enough reads. Design for the tail, not the median.

### Anomaly 1: reading your own writes (and not finding them)

The canonical sequence, straight out of DDIA:

```mermaid
sequenceDiagram
    participant U as User
    participant L as Leader
    participant F as Follower (lagging)
    U->>L: INSERT comment "great post!"
    L-->>U: OK (committed on leader)
    Note over L,F: replication log in flight...
    U->>F: SELECT comments (page refresh)
    F-->>U: comments WITHOUT "great post!"
    Note over U: "It ate my comment??"
    L->>F: replicate INSERT (arrives late)
```

**The write goes to the leader, the read goes to a follower that hasn't seen the write yet — the user's own data appears to be lost.**

Nothing is actually lost. The comment is durably committed on the leader and will arrive at the follower shortly. But the *user* can't know that. From their side, the system ate their data, and many will re-submit (hello, duplicate comments) or file a bug or leave.

The guarantee that fixes this is **read-your-writes consistency** (also called *read-after-write*): a user always sees the effects of their **own** writes on subsequent reads. Note the deliberately narrow scope — it says nothing about seeing *other* users' recent writes promptly. That narrowness is what makes it cheap. Other users don't know your write just happened, so they can't be surprised by its brief absence; only *you* can.

How do you implement it? Several techniques, roughly in order of increasing sophistication:

1. **Read-from-leader for things the user may have modified.** If you can predict what a user edits — e.g., a user can only edit their *own* profile — route reads of "my own profile" to the leader and everyone else's profile to followers. Simple, effective, no bookkeeping. Falls apart when most content is potentially user-editable (a collaborative wiki), because then everything routes to the leader and your read replicas are decorative.

2. **Time-window routing.** Track when the user last wrote; for some window afterward (chosen comfortably above your typical lag), send that user's reads to the leader. After the window, followers are almost certainly caught up. The window is a heuristic — a lag spike longer than your window breaks the guarantee — but it's a pragmatic 90% solution.

3. **Timestamp-gated reads (the principled one).** When the user writes, remember the log position (LSN, offset, logical timestamp) of that write — in the session, or returned to the client. On each read, present that timestamp; a follower checks "have I applied the log at least up to here?" If yes, serve the read. If no, either **wait** until it catches up or **forward** the read to the leader or a fresher replica. This is exact rather than heuristic: the guarantee holds no matter how weird the lag gets. The cost is plumbing — every read carries a token, and replicas must expose "what have you applied?"

Terminology note: the timestamp here should be a *logical* one — a log sequence number — not wall-clock time. Wall clocks across machines disagree (you'll meet the full horror of this in L09); log positions are unambiguous.

4. **Sticky routing / session pinning.** Pin each session's reads to one designated replica (or to the leader) so at least the sequence of reads is coherent. This is really a monotonic-reads technique (next section) but it's often deployed as a blunt instrument for both.

**Cross-device is where it bites.** The user posts a comment from their phone, then opens their laptop and looks for it. Guarantees now must be *per-user*, not per-device or per-session:

- The "remember my last-write timestamp" state must live somewhere both devices can see — a shared service keyed by user ID — not in one device's local memory or cookie.
- Devices on different networks may be routed to **different datacenters**. Your phone on cellular and your laptop on home wifi can land on replicas an ocean apart. If the guarantee requires reading from the leader, both devices' relevant reads must be routed to the datacenter that has the leader, which cuts against latency-based geo-routing.

Cross-device read-your-writes is the first place many teams discover that "consistency" is not a database setting but a *whole-system routing and metadata problem*.

### Anomaly 2: time running backwards (monotonic reads)

Now a subtler one. A user makes the *same query twice* and the second result is **older** than the first:

1. User refreshes a thread, request lands on Follower A (nearly caught up) — sees a brand-new comment.
2. User refreshes again, request lands on Follower B (more lagged) — the comment is **gone**.

They didn't write anything; this isn't read-your-writes. They watched an event un-happen. It's worse than plain staleness, because staleness is invisible if consistent — you can't miss what you never saw — whereas a *regression* is glaring.

**Monotonic reads** is the guarantee that fixes it: within a sequence of reads by one user, they never see time go backwards. Once you've observed the database at some point in the log, every later read observes that point or later. It's a guarantee *stronger than eventual consistency but weaker than read-your-writes-plus* — it doesn't promise freshness at all, only that your personal view moves forward.

Implementations:

- **Replica pinning:** hash the user ID (not the request) to pick the replica, so a given user always reads from the same follower. One replica's view of the log only ever moves forward, so pinned reads are automatically monotonic. Failure mode: when the pinned replica dies or is removed, the user gets rehashed to a different one, and if the new one is *behind* the old one, you get exactly one visible regression at switchover. Also, hashing users to replicas fights load balancing — a hot user or celebrity endpoint doesn't spread.
- **Timestamp gating again:** carry a high-water mark in the session — "the furthest log position I have observed" — updated on every read. Each read requires a replica at least that fresh. This handles replica failure cleanly (any sufficiently-caught-up replica can serve) at the cost of the same token plumbing as before. Notice it's the *same mechanism* as technique 3 above with a different update rule: read-your-writes advances the token on writes, monotonic reads advances it on reads. Real systems that bother with tokens usually do both: token = max(position of my last write, freshest position I've read).

### Anomaly 3: effects before causes (consistent prefix reads)

The famous DDIA example. Mr. Poons asks, "How far into the future can you see, Mrs. Cake?" Mrs. Cake replies, "About ten seconds usually." An observer reads through a replica where the *answer* has arrived but the *question* hasn't, and sees Mrs. Cake apparently answering before being asked.

For this to happen, the question and the answer must travel through **different replication streams** that can be observed out of order. In a single-leader system with one totally-ordered log, applied in order, this specific anomaly can't occur — every replica's state is a *prefix* of the leader's history, just possibly a short one. The anomaly appears when the database is **partitioned (sharded)**: the question lives on partition 1, the answer on partition 2, each partition has its own leader and its own log, and there is no global ordering between the two logs. A reader hitting a fresh replica of partition 2 and a stale replica of partition 1 sees the effect without the cause.

**Consistent prefix reads** is the guarantee: if a sequence of writes happens in some order, anyone reading them sees them in an order consistent with that — you may see a prefix of history, but never a scrambled one where causally-later writes appear without their causes.

Fixes are genuinely harder here, because the root cause is the *absence of a global order*:

- Write causally-related data to the **same partition** so one log orders them (works when the causal unit is natural, like "all messages in one conversation thread"; doesn't generalize).
- Track **causal dependencies** explicitly — the write of the answer records "depends on the question at position X," and replicas withhold the answer until X is visible. This is real machinery (you'll see the same tracking idea reappear as version vectors in L04) and few systems do it fully.
- Or give up granularity and make reads hit a **consistent snapshot** across partitions, which drags in distributed transactions / snapshot machinery well beyond this rung.

The honest takeaway at rung 3: know that this anomaly exists, know that it's a *sharding* pathology rather than a single-leader one, and know that "put causally-linked things on one shard" is the everyday mitigation.

### The map: anomaly → guarantee → mechanism

```mermaid
flowchart TD
    A[User-visible weirdness on async replicas] --> B{What exactly happened?}
    B -->|"My own write vanished on refresh"| RYW[Read-your-writes]
    B -->|"A read went BACKWARDS between refreshes"| MR[Monotonic reads]
    B -->|"I saw an effect before its cause"| CPR[Consistent prefix reads]
    RYW --> RYW1["Route own-data reads to leader"]
    RYW --> RYW2["Leader-reads for a window after writing"]
    RYW --> RYW3["Session token: min log position from my writes"]
    MR --> MR1["Pin user to one replica (hash user ID)"]
    MR --> MR2["Session token: high-water mark of my reads"]
    CPR --> CPR1["Co-locate causally related writes on one partition"]
    CPR --> CPR2["Track causal dependencies / snapshot reads (heavy)"]
```

**Diagnose the anomaly first; each one has its own minimal guarantee and its own cheap-to-heavy menu of mechanisms.**

> **Common misconception:** "Eventual consistency means the data is only slightly stale, so it's basically fine." Eventual consistency bounds *nothing*. It doesn't bound how stale (lag is unbounded in a partition or overload), and it doesn't order *anything* — it permits your own writes to vanish, permits reads to regress, permits effects before causes. Every one of those is compatible with "the replicas converge once writes stop." If your product would be embarrassed by any of the three anomalies, "we're eventually consistent" is not an answer; you must name and implement the specific guarantee.

### Why not just make it all synchronous?

The recurring temptation: "these session-token schemes are fiddly — let's just replicate synchronously / read everything from the leader." Recall the L02 tradeoff and extend it:

| Approach | What you gain | What you pay |
|---|---|---|
| All reads from leader | Every anomaly gone (for reads) | Read scaling gone — the reason replicas exist; leader becomes the bottleneck and the single point of read failure |
| Fully synchronous replication | Followers never lag | Every write waits for the slowest follower; one dead follower blocks all writes |
| Async replicas + *no* guarantees | Max throughput, simplest ops | All three anomalies, at the tail, forever |
| Async replicas + targeted guarantees | Anomalies users notice are gone; reads still scale | Session/token plumbing, routing logic, cross-device state |

**The fourth row is the engineering position: keep async's throughput, pay a metadata tax to buy back exactly the guarantees your product needs.**

There's a deeper point Kleppmann makes here: application developers keep re-solving these problems by hand (tokens, pinning, windows) because the database's transaction abstraction stops at its own borders. Stronger system-level answers — transactions that span the replication boundary, linearizability — exist and cost more; that thread picks up at rung 5 (quorums and their limits) and beyond. At this rung, you're doing it by hand, and doing it by hand well.

## The workflow (copy this)

When someone reports a "consistency bug" on a replicated system, run this diagnosis:

1. **Reproduce the shape, not the instance.** Ask: did the reporter *write* the missing data themselves (→ read-your-writes)? Did data appear and then disappear across two reads (→ monotonic reads)? Did they see B-which-depends-on-A without A (→ consistent prefix)? The fix differs per shape — do not skip this step.
2. **Confirm lag is the mechanism.** Check replica lag metrics for the window of the report (every serious replication setup exposes applied-log-position per replica; alert on the tail, e.g. p99, not the average). If lag was near zero, you have a different bug — look at caches, CDNs, and client state before blaming replication.
3. **Scope the guarantee as narrowly as the product allows.** Whose reads need it (just the writer? everyone?), on which data (own profile? whole feed?), across which boundary (session? device? datacenter?). Every widening costs more.
4. **Pick the cheapest mechanism that covers the scope:**
   - Predictable own-data edits → route those reads to the leader. Done.
   - Broad own-data edits, single session → session token carrying last-write log position; replicas gate on it.
   - Regression complaints → pin user→replica, or fold a read high-water mark into the same token.
   - Cause/effect inversions → co-locate the causal chain on one partition before reaching for causality tracking.
5. **Handle the cross-device case explicitly.** If the product has multi-device users, decide now: either the token/state lives server-side keyed by user ID, or you accept and document that the guarantee is per-device.
6. **Verify under induced lag.** Add artificial replication delay in a test environment (or pause a test replica's apply loop), then run the exact user sequence from step 1 and confirm the anomaly is gone. A guarantee you haven't tested under real lag is a hope.
7. **Keep the escape hatch monitored.** Token-gated reads that *wait* for a replica to catch up turn lag spikes into latency spikes; ones that *forward to the leader* turn lag spikes into leader load spikes. Alert on whichever you chose.

## Produce the artifact

Write a one-page **read-guarantee spec** for a small app you know well (your own side project is ideal — e.g., a comments/threads feature). It must contain:

1. **Topology assumption:** one leader, N async read replicas, expected lag "usually small, tail up to tens of seconds."
2. **Anomaly table:** the three anomalies, each with a concrete user story *in your app's terms* ("Ben posts a comment from his phone, opens his laptop...").
3. **Decision per anomaly:** guarantee it, or explicitly accept it — with one sentence of product justification either way. (Accepting is a legitimate answer; unexamined acceptance is not.)
4. **Mechanism per guaranteed anomaly:** which technique from this lesson, what state it needs (token contents, where stored), what the request flow looks like, and its failure behavior when lag spikes (wait vs forward vs degrade).
5. **The cross-device paragraph:** state precisely whether your read-your-writes holds across devices, and what state placement makes that true.

Success criterion: a colleague who has read this lesson could implement your spec without asking you a clarifying question, and could tell for each anomaly whether it can still occur and under exactly what conditions.

## Pitfalls

- **Treating "eventual consistency" as a guarantee.** It's the *absence* of guarantees plus a convergence promise. Name the specific anomaly you're defending against, or you're defending against nothing.
- **Designing for median lag.** The anomalies live in the tail — the migration, the overloaded replica, the flaky link. A time-window heuristic tuned to typical lag fails exactly when lag is abnormal, which is exactly when users pile in.
- **Using wall-clock timestamps as your read token.** Two machines' clocks disagree; a log sequence number is the only honest "how far along are you" measure. (L09 turns this from a pitfall into a theme.)
- **Storing the read-your-writes token client-side and calling it done.** Works per-device; silently fails the phone→laptop case. Decide per-user vs per-device deliberately.
- **Pinning users to replicas and forgetting the failover path.** The regression you were preventing comes back — once, at the worst moment — when the pinned replica dies and the user lands on a more-lagged one. Combine pinning with a session high-water mark if regressions truly matter.
- **Solving read-your-writes and believing you've solved monotonic reads (or vice versa).** They're independent: leader-reads-after-my-writes does nothing for the user who wrote nothing and refreshed twice; replica pinning does nothing to make your *own fresh write* visible if your pinned replica is lagged. Check each anomaly separately.
- **Blaming replication for a cache problem.** CDN, application cache, and browser cache produce identical-looking staleness. Confirm with replica lag metrics before adding token machinery that fixes nothing.
- **Buying full linearizability because tokens felt fiddly.** Routing all reads to the leader "just to be safe" quietly deletes your read-scaling story. Sometimes it's right (small read volume, high stakes) — but make it a decision, not a reflex.

## Terms used

- **Replication lag** — the delta between the leader's latest committed log position and the position a follower has applied.
- **Eventual consistency** — the weak promise that, absent new writes, replicas converge; bounds neither staleness nor ordering meanwhile.
- **Read-your-writes (read-after-write) consistency** — a user's reads always reflect that user's own prior writes.
- **Monotonic reads** — a user's successive reads never observe an earlier state than one already observed; time doesn't run backwards.
- **Consistent prefix reads** — readers see writes in an order consistent with the order they happened; no effects without causes. Chiefly a sharded-system concern.
- **Log sequence number (LSN) / log position** — a replica-comparable, monotonically increasing identifier of how much of the replication log has been applied; the correct currency for read tokens.
- **Session token / high-water mark** — per-session (or per-user) record of the minimum log position a serving replica must have applied.
- **Replica pinning (sticky routing)** — deterministically routing a given user's reads to one replica so their observed history is that replica's forward-only history.
- **Partition (shard)** — a horizontal slice of the data with its own leader and log; the reason a global write order may not exist.
- **Cross-device consistency** — extending per-user guarantees across the user's devices, requiring server-side, user-keyed guarantee state.

## Going deeper

- **Kleppmann, DDIA ch. 5, "Problems with Replication Lag"** — the canonical treatment; this lesson's three anomalies and the Mr. Poons example come from here. Read the closing section on why these problems push toward transactions and stronger models — it foreshadows ch. 9.
- **DDIA ch. 9 (Consistency and Consensus)** — where the informal guarantees of this lesson get formalized: linearizability as the strongest single-object guarantee, causal consistency as the formalization of consistent-prefix intuitions.
- **Werner Vogels, "Eventually Consistent" (ACM Queue / CACM, 2008)** — the classic articulation from Amazon's side, including the client-centric consistency vocabulary (read-your-writes, monotonic reads, session consistency) this lesson uses.
- **Terry et al., "Session Guarantees for Weakly Consistent Replicated Data" (Bayou project)** — the research origin of these exact four session guarantees; short and readable.
- Practical anchors you'll formalize at rung 10: Postgres exposes replica apply positions and lets you compare them to the leader's write position (the raw material for token gating), and hosted databases increasingly ship "bounded staleness" or "session" consistency modes — those modes are precisely the guarantees from this lesson, productized.

## Check yourself

1. A user posts a comment, refreshes, and it's missing; a *different* user also refreshes and doesn't see the comment either. Which of the two experienced an anomaly requiring a guarantee, and why is the other case fine?
2. Explain how a session token implements *both* read-your-writes and monotonic reads. What advances the token in each case, and what does a replica do with it?
3. Why can't the consistent-prefix anomaly (answer visible before question) occur in an unsharded single-leader system where followers apply the log in order?
4. Your team implements read-your-writes by routing a user's reads to the leader for 30 seconds after any write. Name two distinct conditions under which a user still fails to see their own write.
5. Why is replica pinning by user ID sufficient for monotonic reads in the happy path, and what event reintroduces the anomaly?

<details><summary>Answers</summary>

1. Only the author experienced an anomaly. Read-your-writes is deliberately scoped to one's *own* writes: the author knows the write happened, so its absence looks like data loss. The other user has no knowledge that a write occurred milliseconds ago, so briefly not seeing it is indistinguishable from the comment not existing yet — ordinary, acceptable staleness under eventual consistency.
2. The token is a log position: token = max(position of the user's latest write, highest position observed by any of the user's reads). Writes advance it (giving read-your-writes); reads advance it (giving monotonic reads — you can never observe earlier than you've already observed). On each read, the serving replica checks "have I applied the log to at least the token's position?" — if yes it serves, if no it waits, or the read is forwarded to a fresher replica or the leader.
3. Because every follower applies the single totally-ordered leader log strictly in order, any follower's state is always a *prefix* of the leader's history — possibly short, never scrambled. The question precedes the answer in that one log, so no replica can have applied the answer without the question. The anomaly needs multiple independent logs (partitions) with no global order between them.
4. (a) A lag spike longer than 30 seconds — the window is a heuristic tuned to typical lag, and fails in the tail. (b) The cross-device case: the "wrote recently" state is tracked for the session/device that wrote; the user's *other* device reads via a normal follower path (possibly in another datacenter) and misses the write. (Also acceptable: the window state itself being stored client-side and lost.)
5. A single replica's applied log position only moves forward, so a user reading exclusively from one replica sees a forward-only history — monotonic by construction. The anomaly returns when the pinning breaks: the pinned replica fails or is removed, the user is rehashed to a different replica, and if that replica is further behind than the last state the user observed, the next read regresses — one visible backwards step at switchover.

</details>

## TL;DR

- Async followers are correct copies of the *past*; lag is a distribution with a tail, and the anomalies live in the tail.
- "Eventual consistency" bounds nothing — not staleness, not ordering. It's a confession, not a contract.
- Three anomalies, three guarantees: own write vanished → **read-your-writes**; reads went backwards → **monotonic reads**; effect before cause → **consistent prefix reads**.
- Read-your-writes: route own-data reads to the leader, use a post-write leader-read window, or (principled) gate reads on the log position of your last write.
- Monotonic reads: pin each user to one replica, or carry a read high-water mark; one session token (max of write-position and read-position) buys both guarantees.
- Consistent prefix is a *sharding* pathology — no global order across partition logs; everyday fix is co-locating causally related writes on one partition.
- Tokens must be log positions, never wall-clock timestamps.
- Cross-device guarantees demand server-side, user-keyed state and datacenter-aware routing — per-device tokens silently fail the phone→laptop test.
- Diagnose the anomaly shape first, then buy the *narrowest* guarantee that fixes it; "read everything from the leader" deletes your read scaling.
- Test guarantees under artificially induced lag; monitor the escape hatch (waiting = latency spikes, forwarding = leader load).
