# L09 — Composing the Whole System Under Constraints

> **The conductor's problem**: every instrument in your orchestra is fine played alone — the cache, the replica, the shard, the queue — but the music only happens when you decide which ones play, when they rest, and how loudly each one enters.

**Tier:** Expert  ·  **Lesson handle:** A full high-level design for one hard product (social feed or ride-hailing): capacity estimates, data model, hot path, scale-out decisions each justified by a named bottleneck, a deep-dive on the signature sub-problem naming its tradeoff, and a list of two or more components you deliberately chose not to add.

---

## Intuition

Picture a symphony orchestra: every player is accomplished, but put them on stage without a score and you get noise. Give them a score but no conductor and you still get chaos — someone enters too early, the cellos drown out the oboe solo that carries the melody.

System design at the expert level is conducting, not playing. You already know how each instrument works — you earned that over rungs one through eight. Rung 9 is the score: introduce each component only when the numbers call for it, sequence decisions so each one constrains the next productively, and know with equal rigor what to leave out.

The failure mode of the intermediate designer is additive: pile in components because more feels safer. Shard everything. Cache every layer. Replicate across three regions on day one. The result is technically "correct" but practically unmaintainable, its failure modes multiplying with every addition, its cost wildly exceeding what the load justifies. The expert works from bottlenecks, not fear.

> **Common misconception:** more components make a design stronger. In fact every component is a debt — it adds failure modes, operational load, and cost — and must be justified by a number from your estimates.

The two hardest products in the standard interview canon — a social feed and a ride-hailing matcher — are hard because each has a signature sub-problem that does not yield to generic advice. For the feed it is fan-out: when a user posts, you must deliver that post to potentially millions of followers, and the delivery strategy cheapest for writing is ruinously expensive for reading, and vice versa. For ride-hailing it is geospatial concurrency: find drivers near a rider quickly, assign exactly one driver per rider under simultaneous competing requests, and keep the spatial index accurate as drivers move every few seconds. Both force you to make a real tradeoff, defend it quantitatively, and explain what you gave up.

This lesson walks both systems. Choose one for your artifact, but read both — the concepts compound.

---

## What's actually happening

### Sequencing the design

The most common mistake in a design session is jumping to solutions before the problem is framed. The expert's sequence:

**1. Requirements and estimates, before any component is named.**

Nail functional scope, non-goals for v1, and the two or three non-functional requirements that will drive architecture. Then run back-of-envelope arithmetic — not for precision, but to identify order-of-magnitude facts: which path is read-heavy or write-heavy, the year-one storage footprint, what peak QPS forces onto your app tier.

The numbers are not decoration. Every component you add later should trace back to one. If you cannot complete the sentence "I am adding this because [number] shows [bottleneck]," don't add it yet.

**2. Data model and store selection, before touching scale.**

Once the estimates reveal your dominant access patterns, model the data. What are the entities and relationships? What query runs on every hot request? Pick the store that makes the dominant query fast at the cost of making some other query slow — and name that trade explicitly. Relational databases give flexible querying and transactions at the cost of horizontal write scaling. Key-value stores give fast point lookups and horizontal scaling at the cost of query richness. Document stores sit between. Column-family stores give efficient range scans over a sort key at the cost of schema rigidity.

Data modeling is not glamorous but it is load-bearing. A schema that forces a join on every hot read will defeat any amount of caching added later. Fix the model before reaching for the cache.

**3. Define the hot path.**

The hot path is the sequence of operations that must complete for the most frequent, most latency-sensitive user action. For the feed: "user opens app, sees populated feed within a few hundred milliseconds." For ride-hailing: "rider requests a ride, is matched within a few seconds." Everything else — analytics, billing, notifications, batch jobs — is off the hot path.

Draw the hot path first. Every component decision that follows asks: does this help the hot path, hurt it, or is it orthogonal? Components that hurt it (extra hops, locks, synchronous calls to slow services) need overwhelming justification. Orthogonal components (async workers, audit logs) should be wired through a queue so they cannot block the hot path even when they slow down.

**4. Add scale-out one move at a time, each justified by a named bottleneck.**

This discipline separates expert from advanced. Do not add sharding because sharding is good practice — add it when your estimate shows you will exceed a single machine's write throughput or storage, and name that number. Do not add a cache because caches are fast — add one when hot-path DB reads are your latency bottleneck, and name the hit rate that makes the math work.

Each scale-out move changes the system's failure modes: sharding adds cross-shard query complexity and resharding pain; caching adds invalidation complexity and staleness; replication adds lag and consistency decisions. Every component is a debt — it must earn its place.

**5. Deep-dive the signature sub-problem.**

Every hard product has one genuinely non-obvious sub-problem. Spend time here. For the feed: the fan-out decision. For ride-hailing: geospatial matching under concurrency. The deep-dive shows you understand how the hardest part actually works, not just how to draw boxes.

**6. List and defend what you did not add.**

Name two or more components you considered and declined, with the bottleneck number that would have justified them and why you do not yet hit it. This is the mark of the expert: intellectual honesty about what the current load does not require, plus a clear revisit condition.

---

### The feed's fan-out decision

A social feed is a product where users post content and their followers see it in a roughly reverse-chronological stream. The design problem is delivery: when Alice posts, how does it end up in Bob's feed?

There are three architectures, and none is universally correct.

**Fan-out-on-write (push model).** When Alice posts, the system immediately writes a copy of or pointer to her post into every follower's pre-computed timeline — a materialized list in a key-value store or sorted set: `timeline:{user_id}` → sorted list of post IDs. Bob's feed load is one fast read. The cost is on writes: if Alice has ten million followers, one post triggers ten million writes. This is the celebrity problem — a single high-fan-out write can saturate the write tier for seconds, even with async workers behind a queue. Storage is also multiplied: each post ID lands in potentially millions of timelines.

**Fan-out-on-read (pull model).** Alice's post is written once to a posts table; no timeline materialization. When Bob opens his feed, the system fetches the list of users Bob follows, queries recent posts from each, merges and sorts, and returns. Writes are cheap — one per post. The cost is on reads: a user following two thousand accounts triggers expensive feed assembly on every load, and the posts table takes heavy read traffic.

**Hybrid fan-out.** Most real large-scale feeds route based on follower count. Regular users get fan-out-on-write: posts pushed into follower timelines immediately. Celebrity accounts (above a follower threshold) get fan-out-on-read: their posts are fetched live at feed-load time and merged into the pre-computed timeline. This contains write amplification while keeping reads fast for the majority of content. The system must maintain a celebrity flag and update it as accounts grow or shrink. The read-time merge is bounded — you merge only from the small set of celebrities the user follows, not their entire following list.

```mermaid
flowchart TD
    P[User posts] --> C{Author follower count<br/>above celebrity threshold?}
    C -- No: regular user --> W[Fan-out-on-write:<br/>push post ID into every<br/>follower's timeline via async workers]
    C -- Yes: celebrity --> S[Write once to posts table,<br/>no push]
    R[Follower opens feed] --> T[Read pre-computed timeline]
    T --> M[Merge in recent posts from<br/>followed celebrities, fetched live]
    M --> F[Return assembled feed]
```

**Takeaway: hybrid fan-out routes each post by the author's follower count — push for regular users, pull-and-merge at read time for celebrities — bounding write amplification while keeping most reads one cheap lookup.**

> **Common misconception:** hybrid means doing both push and pull for every post. It doesn't — each post takes exactly one path, chosen by the author's follower count; only the read side merges the two sources.

The fan-out decision is not just about performance. It affects:
- **Storage**: fan-out-on-write multiplies storage per post by average follower count.
- **Consistency**: pre-computed timelines are eventually consistent by design; a follower may not see a post immediately.
- **Ordering**: on-write timelines sort by insertion time; hybrid merges require a merge-sort at read time that must handle clock skew.
- **Operational complexity**: hybrid adds a classification tier (celebrity vs regular) and read-time merge logic.

In your artifact, name which fan-out strategy you chose, the follower-count threshold that flips a user to the celebrity path, and the staleness you are accepting.

---

### Ride-hailing's geospatial indexing and matching loop

The signature hard problem: given a rider at a location, find nearby available drivers in low latency, assign exactly one, and do this under a concurrency storm where hundreds of riders request simultaneously and drivers move constantly.

**Geospatial indexing.**

A naive approach — store `(lat, lng)` pairs and query with a bounding box — does not scale. A bounding-box query over millions of rows is a two-dimensional range scan, which a standard B-tree handles poorly (B-trees are one-dimensional). You need a structure that maps 2D space into something efficiently queryable.

*Geohash*: encodes a coordinate into a string whose length determines precision, with the key property that nearby locations share a common prefix. To find drivers near a rider, compute the rider's geohash at a chosen precision (precision 6 gives cells of roughly a kilometer across — neighborhood scale) and look up all drivers in that cell plus its eight neighbors (to handle cell-boundary cases). This is a string prefix lookup — fast in any key-value store. The tradeoff: cells are fixed size, so a dense urban center and a sparse rural area get the same cell size; hot cells in dense cities may need subdividing to avoid overloading one shard.

*Quadtree*: recursively subdivides a rectangle into four quadrants until each leaf holds fewer than some maximum number of drivers. Cells in dense areas are small, sparse areas large — it naturally adapts to density. Finding nearby drivers means traversing root-to-leaf. The operational cost: the tree must update as drivers move, and a tree is harder to partition across machines than a flat geohash key-value index.

For most interview-level designs, geohash is simpler to describe and defend. Use it unless density adaptation is the crux of the discussion.

**Driver location updates.**

Active drivers report location every few seconds. Tens of thousands of active drivers means potentially tens of thousands of writes per second, and the index must reflect near-real-time positions. Use an in-memory store (fast key-value or sorted set) for the live location index. Durability of individual pings is not critical — lose one and the next arrives in seconds. Prioritize write throughput and read latency over durability here.

**The matching loop and concurrency.**

When a rider requests a ride, the system:
1. Finds the rider's geohash cell and reads nearby available drivers.
2. Ranks them by some criterion (proximity, rating, etc.).
3. Attempts to claim the top driver.

"Claim" is where concurrency bites. Two riders may simultaneously see the same driver as their top match. Without coordination, both claims succeed and the driver is double-booked.

The standard solution is compare-and-swap on the driver's status field (`available`, `claimed`, `on_trip`): a conditional write — "set status to `claimed` only if it is currently `available`." If two requests race, exactly one wins; the loser gets a write failure and retries with the next candidate. This is optimistic concurrency: no lock held during search and rank, conflict detected and retried at write time.

```mermaid
sequenceDiagram
    participant R1 as Rider A request
    participant R2 as Rider B request
    participant M as Matching service
    participant S as Driver status store

    R1->>M: request ride
    R2->>M: request ride
    M->>S: read nearby drivers (cell + 8 neighbors)
    Note over M: Both rank Driver X as top match
    M->>S: CAS: X.status available -> claimed (for A)
    S-->>M: success — A gets Driver X
    M->>S: CAS: X.status available -> claimed (for B)
    S-->>M: fail — status already claimed
    M->>S: CAS: next candidate Y available -> claimed (for B)
    S-->>M: success — B gets Driver Y
```

**Takeaway: search and rank are lock-free; only the final claim is a compare-and-swap, so a race resolves with exactly one winner and the loser retries the next candidate.**

> **Common misconception:** "add a lock to the matcher" means holding a mutex through the whole search-and-rank step. That would serialize all matching globally. The lock-equivalent lives only in the single conditional write that claims the driver.

CAS works well when conflicts are rare (most riders claim different drivers). When the system is heavily oversubscribed — far more riders than drivers — conflict rates rise, and a lease-based approach (a driver briefly holds a soft reservation for a requesting rider) reduces retry churn at the cost of slightly higher match latency.

**Rate limiting.**

Both systems need it, for different reasons. The feed: prevent a single client (malicious, or a runaway mobile app doing rapid background refreshes) from hammering feed assembly. Ride-hailing: prevent a rider from firing repeated match requests when no drivers are available, and protect the location-update path from over-frequent pings.

Rate limiting belongs at the edge — the load balancer or a dedicated layer before the app tier. Canonical algorithms: token bucket (smooth burst handling) or sliding window counter (precise enforcement). Rate-limit state is small, changes frequently, and needs no strong durability — it lives naturally in an in-memory store.

**Deduplication.**

In the feed: if a fan-out worker retry writes the same post to a timeline twice, Bob must not see it twice. Use the post ID as a dedup key on timeline entries — enforce uniqueness at write time or filter at read time.

In ride-hailing: a mobile client retrying a request must not create two pending trips. Use a client-generated idempotency key; the server stores the key and its result, and a repeated key returns the cached result instead of processing anew.

**The discipline of declined components.**

Real rigor means naming what you chose not to build at the current scale and the condition that would change that. For example:

- "I am not sharding the posts table across multiple regions today because my write QPS estimate is well within what a single primary with replicas can handle. If writes grow beyond that threshold, I would partition by user_id with consistent hashing."
- "I am not adding a separate notification service today because push notifications are off the hot path and an async worker on the same event queue handles them. If notification fan-out volume justifies its own scaling tier, I would split it out."

These statements show the interviewer — or your technical reviewer — that you understand the tradeoffs, not just the components.

---

## The workflow (copy this)

Six steps for any hard product design. They are numbered because order matters.

**Step 1. Re-run requirements and estimates for the specific product.**

Five to ten minutes before touching a diagram. Pin functional requirements, non-goals, and the two or three architecture-driving non-functional requirements. Then estimate: daily active users, read:write ratio, peak QPS, storage per entity and total at one year. Write the numbers down — they are your justification budget.

**Step 2. Model the data and pick the store.**

List the major entities and relationships. Write out the dominant query — the one the hot path runs every request. Design the schema around it. Pick the store that makes it fast, and name what the alternatives would have given you and why you passed.

**Step 3. Define and trace the hot path.**

Draw the single most critical user interaction end to end. Name every component it touches and the latency budget per hop. If any hop looks wrong — too slow, too many sequential steps — fix it at the data-model level before reaching for caching.

**Step 4. Add scale-out one move at a time, each justified by a number.**

Ask: what breaks first under this load? That is your first scale-out move. Add it, name the number, describe the operational complexity it brings. Repeat: what breaks next? Work through caching, replication, sharding, and async queues in the order your bottlenecks demand, not textbook order.

**Step 5. Deep-dive the signature sub-problem.**

For the feed: which fan-out strategy? What celebrity threshold in the hybrid? What staleness does the pre-computed timeline accept? What happens to timelines when a post is deleted?

For ride-hailing: geohash or quadtree, and why? Trace the matching loop including the concurrency-control step. What happens when a claim fails? How many retries before surfacing an error to the rider?

**Step 6. List and justify components you declined.**

At least two. For each: the bottleneck it would address, the estimate showing you do not yet hit it, and the revisit condition.

---

## Produce the artifact

Below is the template. Fill it in for either the social feed or the ride-hailing matcher. The fenced block is your deliverable. Every blank should be a specific answer; no generic placeholders.

```
=== HIGH-LEVEL DESIGN: [Social Feed / Ride-Hailing Matcher] ===

--- CAPACITY ESTIMATES ---
Daily active users:         ___
Read QPS (peak):            ___
Write QPS (peak):           ___
Read:write ratio:           ___
Storage per primary entity: ___
Total storage at 1 year:    ___
Key non-functional target:  ___ (e.g., feed load < 200ms p99)

--- DATA MODEL ---
Entities:
  [Entity 1]: fields, primary key, store choice
  [Entity 2]: fields, primary key, store choice
  [Entity 3]: (if needed)

Dominant hot-path query: [describe in plain English]
Store choice justification: [why this store for this query]

--- HOT PATH (step-by-step) ---
User action: [e.g., "User opens feed"]
  1. [Client → Load balancer]
  2. [Load balancer → App server (stateless, horizontally scaled)]
  3. [App server → Cache (describe what is cached, TTL)]
     Cache miss: → [DB / pre-computed store]
  4. [Return assembled response]
Latency budget per hop: [rough ms estimate at each step]

--- SCALE-OUT DECISIONS (each justified by a bottleneck) ---
1. [Component]: added because [number] shows [bottleneck].
   Tradeoff accepted: [what this adds in complexity / staleness / cost]
2. [Component]: added because [number] shows [bottleneck].
   Tradeoff accepted: ...
3. (add as many as your numbers justify, no more)

--- SIGNATURE DEEP-DIVE ---

[FOR FEED: Fan-out strategy]
Choice: fan-out-on-write / fan-out-on-read / hybrid
  If hybrid: celebrity threshold = [N followers]
  Write path: [what happens when a user posts]
  Read path:  [what happens when a user loads feed]
  Staleness accepted: [describe]
  Deletion handling: [what happens when a post is deleted]

[FOR RIDE-HAILING: Geospatial matching]
Geospatial index: geohash (precision __) / quadtree
  Driver location update frequency: every __ seconds
  Location store: [in-memory store, why]
  Match loop:
    1. Compute geohash cell for rider
    2. Read drivers from cell + 8 neighbors
    3. Rank by [criterion]
    4. Attempt claim via compare-and-swap on driver.status
    5. On failure (driver already claimed): retry with next candidate
    6. On exhaustion: surface "no drivers available" to rider
  Concurrency control mechanism: [compare-and-swap / optimistic lock]
  Max retries before error: [N]

--- CROSS-CUTTING ---
Rate limiting:  [where, algorithm, what it protects]
Deduplication:  [where, key used, what it prevents]

--- COMPONENTS DECLINED ---
1. [Component]: would address [bottleneck], but estimates show [number] does not
   justify it yet. Revisit condition: [specific threshold].
2. [Component]: would address [bottleneck], but estimates show [number] does not
   justify it yet. Revisit condition: [specific threshold].
```

A well-filled artifact is three to four pages of dense specifics. If you find yourself writing "use a fast store" rather than "use a sorted set in Redis keyed by `timeline:{user_id}` with entries scored by post timestamp," you are staying too high. Drive it down to where someone could start building.

---

## Pitfalls

**Pitfall 1: Scaling components the load does not justify.**
The tell: you added a component and cannot complete the sentence "I added this because [number] shows [bottleneck]" — it's there because it sounds right for this type of system.
Fix: Go back to your estimates. Find the number that justifies each component. If it is not there, either run the estimate that produces it or move the component to declined.

**Pitfall 2: Fan-out-on-write without a celebrity exception.**
The tell: every post is pushed to every follower's timeline, no distinction between two hundred followers and twenty million. A celebrity post would take seconds and saturate your fan-out workers.
Fix: Hybrid model with an explicit celebrity threshold. State the threshold in follower count, describe the read-time merge for celebrity posts, and name the staleness the merge introduces.

**Pitfall 3: Geospatial matching that ignores concurrency.**
The tell: the matcher finds the nearest driver and assigns them, with no mention of two riders finding the same driver simultaneously. Or a "lock" held through the entire search-and-rank step, serializing all matching globally.
Fix: Compare-and-swap on the driver's status field. Search and rank are lock-free; concurrency control lives only in the claiming write. Describe the retry path explicitly.

**Pitfall 4: Skipping rate limiting because it is "not the interesting part."**
The tell: nothing prevents a single client from issuing unlimited feed requests or location pings; you never mentioned it.
Fix: Rate-limiting layer at the edge. State the algorithm, window, and limit. Two or three sentences suffice, but it must be present — rate limiting saves every other component from overload.

**Pitfall 5: Local optima that fight globally.**
The tell: a decision optimizing one layer creates a problem in another — e.g., sharding the timeline store by user_id for write scalability, then needing a cross-shard scatter-gather to merge celebrity posts, adding hot-path latency that partially negates the pre-computation.
Fix: When you shard or partition, explicitly trace the effect on the hot path. Does it help reads, writes, or both? If it helps writes but hurts reads under a read-heavy pattern, is that right? Sometimes yes — the point is choosing deliberately.

**Pitfall 6: Treating declined components as afterthoughts.**
The tell: ending with "we could also add X, Y, Z" and no reason why you did not. This reads as "I ran out of time" or "I listed every component I know."
Fix: Give each declined component the same rigor as accepted ones: the bottleneck it addresses, the estimate showing you do not hit it, the revisit condition. Absence must be an active decision, not an oversight.

---

## Terms used

- **High-level design**: a diagram and accompanying description showing the major system components, how they connect, and how data flows through them — distinct from a low-level implementation design.
- **Fan-out-on-write**: a feed delivery strategy in which a post is propagated to every follower's pre-computed timeline at write time, making reads fast at the cost of multiplied write volume.
- **Fan-out-on-read**: a feed delivery strategy in which a post is stored once and each user's feed is assembled on demand at read time by querying the posts of everyone they follow, keeping writes cheap at the cost of expensive reads.
- **Hybrid fan-out**: a feed delivery strategy that routes based on author follower count — fan-out-on-write for regular users, fan-out-on-read for celebrities — to bound write amplification while keeping most reads fast.
- **Timeline**: the materialized, pre-computed, ordered list of post IDs or content that a user sees when they open their feed; the output of fan-out-on-write.
- **Celebrity problem**: the condition in fan-out-on-write where a single author with a very large follower count causes a single post to generate millions of writes, overwhelming the write tier.
- **Geospatial index**: a data structure that organizes records by geographic location to enable efficient queries such as "find all drivers within 2 km of this point."
- **Geohash**: a geospatial encoding scheme that maps a (latitude, longitude) coordinate to a string where nearby locations share a common prefix, enabling fast neighbor lookups via string prefix matching.
- **Quadtree**: a tree data structure that recursively partitions a 2D space into four quadrants, with leaf cells sized to contain at most a fixed number of points, naturally adapting cell resolution to geographic density.
- **Matching**: the process of selecting and assigning a driver to a rider in a ride-hailing system, including the geospatial search, ranking, and concurrency-safe claim step.
- **Concurrency**: the condition in which multiple operations are in progress simultaneously, potentially interacting; in matching, this manifests as multiple riders competing for the same driver.
- **Rate limiting**: a mechanism that caps the number of requests a client can make in a given time window, protecting downstream services from overload and preventing abuse.
- **Deduplication**: the process of detecting and discarding duplicate records or requests — ensuring a retried write or message results in exactly one effect rather than multiple.
- **Bottleneck**: the single component or resource in a system that limits overall throughput or latency; the constraint that scale-out effort should address first.
- **Capacity planning**: the practice of estimating load (QPS, storage, bandwidth) and comparing it against component limits to determine when and how to scale.
- **Hot path**: the sequence of operations that executes on every instance of the most frequent, latency-sensitive user action; the path whose performance most directly affects user experience.

---

## Going deeper

**Read:**
- The engineering blogs of large social and location-aware platforms describe their feed and matching architectures at length — search for "feed architecture," "fan-out at scale," "geospatial indexing for ride-hailing," and "matching service" in engineering blog collections. Read for the reasoning behind tradeoffs, not just the component choices.
- Alex Xu's *System Design Interview* volumes (Volume 1 and Volume 2) cover the social feed (news feed design) and other large systems with worked examples close to the interview format.
- Martin Kleppmann's *Designing Data-Intensive Applications* provides the theoretical foundation for the consistency, replication, and partitioning decisions that appear throughout both systems.

**Practice:**
- If you designed the social feed for this lesson's artifact, now design the ride-hailing matcher from scratch. Work through the geohash vs quadtree decision, the driver location update pipeline, and the concurrency control in the matching loop. Apply the same six-step workflow.
- If you designed ride-hailing, go back and design the feed. Work through all three fan-out strategies, pick the hybrid, and articulate exactly where the celebrity threshold sits and what the merge at read time looks like.
- Time yourself: set a hard limit of forty minutes for the full design. This trains the pacing you will need in a live setting.

**Bridge to rung 10:**
Composing the system is necessary but not sufficient for the expert setting. Rung 10 — The Whiteboard Method and Defending the Design — is about running this process live, in real time, under questioning. The difference is not the quality of the design; it is the fluency with which you produce it while narrating your reasoning aloud, responding to "what if" challenges without losing your thread, and defending every tradeoff under scrutiny. The methods are the same. The performance dimension is new.

Start preparing by doing your rung 9 artifact again — but speak it aloud as you write. Narrate every decision. Practice saying "I am adding this because my write QPS estimate of X exceeds what a single node can handle" rather than silently drawing a box labeled "sharded DB." The voice is the bridge.

---

## Check yourself

1. What sentence must you be able to complete before adding any component to a design, and what do you do if you can't complete it?
2. Why does hybrid fan-out solve the celebrity problem, and what new complexity does it add at read time?
3. In the ride-hailing matcher, exactly where does concurrency control live, and why is holding a lock through search-and-rank wrong?
4. Why is geohash usually easier to defend than a quadtree in an interview, and what is geohash's main weakness?
5. What three things must accompany every declined component in your artifact?

<details><summary>Answers</summary>

1. "I am adding this because [number] shows [bottleneck]." If you can't, either run the estimate that produces the number or move the component to the declined list with a revisit condition.
2. It routes celebrity posts to fan-out-on-read, so one post never triggers millions of timeline writes. The new complexity: a celebrity-classification tier plus a read-time merge of live celebrity posts into the pre-computed timeline (a bounded merge-sort that must handle clock skew).
3. Only in the claiming write: a compare-and-swap that sets driver status to `claimed` only if currently `available`. Search and rank stay lock-free. A mutex held through search-and-rank would serialize all match attempts globally.
4. Geohash is a flat string-prefix lookup — simple to describe, fast in any key-value store, easy to partition. Its weakness is fixed cell size: dense urban cells can become hot and may need subdividing, whereas a quadtree adapts cell size to density.
5. The bottleneck it would address, the estimate showing you do not yet hit that bottleneck, and the specific revisit condition that would trigger adding it.

</details>

---

## TL;DR

- Expert design is conducting, not playing: sequence decisions, and justify every component with a number — "I am adding this because [number] shows [bottleneck]."
- Order matters: requirements and estimates → data model and store → hot path → scale-out moves one at a time → signature deep-dive → declined components.
- Fix the data model before caching; a hot-path join defeats any cache.
- Feed's signature problem is fan-out: push is cheap reads / ruinous celebrity writes, pull is cheap writes / expensive reads; the hybrid routes by follower count and merges celebrity posts at read time.
- Ride-hailing's signature problem is geospatial concurrency: geohash cell + 8 neighbors for search, in-memory store for high-churn driver locations, compare-and-swap on driver status for the claim.
- Search and rank lock-free; concurrency control only in the conditional claiming write, with retry-next-candidate on failure.
- Rate limiting at the edge (token bucket or sliding window); dedup via post-ID keys (feed) and client idempotency keys (ride-hailing).
- Declined components get full rigor: bottleneck, number showing you don't hit it, revisit condition.
- Every component is a debt — sharding, caching, and replication each add failure modes that must earn their place.
