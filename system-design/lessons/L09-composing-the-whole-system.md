# L09 — Composing the Whole System Under Constraints

> **The conductor's problem**: every instrument in your orchestra is fine played alone — the cache, the replica, the shard, the queue — but the music only happens when you decide which ones play, when they rest, and how loudly each one enters.

**Tier:** Expert  ·  **Lesson handle:** A full high-level design for one hard product (social feed or ride-hailing): capacity estimates, data model, hot path, scale-out decisions each justified by a named bottleneck, a deep-dive on the signature sub-problem naming its tradeoff, and a list of two or more components you deliberately chose not to add.

---

## Intuition

Picture a symphony orchestra tuning up before a performance. Every player is accomplished. The violins can do extraordinary things. So can the brass, the percussion, the woodwinds. Put them all on stage at once without a score and you get noise. Give them a score but no conductor and you still get chaos — someone comes in too early, someone plays fortissimo through a passage that should be pianissimo, the cellos are technically correct but they are drowning out the oboe solo that carries the entire melody.

System design at the expert level is conducting, not playing. You already know how each instrument works — you earned that over rungs one through eight. Rung 9 is about the score: the discipline of introducing each component only when the numbers call for it, sequencing decisions so that each one constrains the next in a productive way, and knowing with equal rigor what to leave out as what to put in.

The failure mode of the intermediate designer is additive: they keep piling instruments into the orchestra because more is safer. Shard everything. Cache every layer. Replicate across three regions on day one. The result is a system that is technically "correct" but practically unmaintainable, whose failure modes multiply with every component added, and whose cost wildly exceeds what the load justifies. The expert designer works from bottlenecks, not fear.

The two hardest products in the standard interview canon — a social feed and a ride-hailing matcher — are hard precisely because each one has a signature sub-problem that does not yield to generic advice. For the feed it is fan-out: when a user posts, you must deliver that post to potentially millions of followers, but the delivery strategy that is cheapest for writing is ruinously expensive for reading, and vice versa. For the ride-hailing matcher it is geospatial concurrency: you must find drivers near a rider quickly, assign exactly one driver per rider under simultaneous competing requests, and keep that spatial index accurate as drivers move every few seconds. Both problems force you to make a real tradeoff, defend it quantitatively, and explain what you gave up.

This lesson walks both systems. Choose one to produce your artifact, but read both — the concepts compound.

---

## What's actually happening

### Sequencing the design

The single most common mistake in a system design session — whether live on a whiteboard or on paper — is jumping to solutions before the problem is fully framed. The expert's sequence is:

**1. Requirements and estimates, before any component is named.**

Nail functional scope (what the product does), non-goals (what it explicitly does not do in v1), and the two or three non-functional requirements that will drive architecture. Then run back-of-envelope arithmetic. Not to be precise — you will never have enough data to be precise — but to identify order-of-magnitude facts: which path is read-heavy or write-heavy, what the storage footprint looks like in year one, what peak QPS forces onto your app tier.

The numbers are not decoration. Every component you add later should trace back to a number. If you cannot complete the sentence "I am adding this because [number] shows [bottleneck]," you should not add it yet.

**2. Data model and store selection, before touching scale.**

Once you know your dominant access patterns from the estimates, model the data. What are the entities? What are the relationships? What query do you run on every hot request? Pick the store that makes the dominant query fast at the cost of making some other query slow — and name that trade explicitly. Relational databases give you flexible querying and transactions at the cost of horizontal write scaling. Key-value stores give you fast point lookups and horizontal scaling at the cost of richness of query. Document stores sit between. Column-family stores give you efficient range scans over a sort key at the cost of schema rigidity.

Data modeling is not glamorous but it is load-bearing. A poor schema that forces a join on every hot read will defeat any amount of caching you add later. Fix the model before you reach for the cache.

**3. Define the hot path.**

The hot path is the sequence of operations that must complete for the most frequent, most latency-sensitive user action. For the feed it is "user opens app, sees populated feed within a few hundred milliseconds." For ride-hailing it is "rider requests a ride, is matched to a driver within a few seconds." Everything else — analytics, billing, notifications, batch jobs — is off the hot path.

Draw the hot path first. Every component decision that follows asks: does this help the hot path, hurt the hot path, or is it orthogonal? Components that hurt the hot path (extra network hops, locks, synchronous calls to slow services) must be justified with overwhelming benefit. Components that are orthogonal to the hot path (async background workers, audit logs) should be wired through a queue so they cannot block the hot path even if they slow down.

**4. Add scale-out one move at a time, each justified by a named bottleneck.**

This is the sequencing discipline that separates expert from advanced. Do not add sharding because sharding is good practice. Add it when your single-node estimate shows you will exceed the write throughput or storage capacity of a single machine, and name that number. Do not add a cache because caches are fast. Add one when your hot-path DB reads are your latency bottleneck, and name the cache-hit rate you need to make the math work.

Each scale-out move changes the system's failure modes and operational complexity. Sharding adds cross-shard query complexity and resharding pain. Caching adds invalidation complexity and staleness risk. Replication adds lag and consistency decisions. Every component added is a debt — it must earn its place.

**5. Deep-dive the signature sub-problem.**

Every hard product has one sub-problem that is genuinely non-obvious. Spend time here. For the feed: the fan-out decision. For ride-hailing: geospatial matching under concurrency. The deep-dive demonstrates that you understand not just how to draw boxes but how the hardest part of the system actually works.

**6. List and defend what you did not add.**

Name two or more components you considered and decided against, with the bottleneck number that would have justified them and why you do not yet hit that number. This is the mark of the expert: intellectual honesty about what the current load does not require, and a clear articulation of the revisit condition.

---

### The feed's fan-out decision

A social feed is a product where users post content and other users — their followers — see that content in a roughly reverse-chronological stream. The design problem is delivery: when Alice posts something, how does it end up in Bob's feed?

There are three architectures, and none of them is universally correct.

**Fan-out-on-write (push model).** When Alice posts, the system immediately writes a copy of or pointer to her post into the pre-computed timeline of every follower. Bob's feed is a materialized list in something like a key-value store or sorted set: `timeline:{user_id}` → sorted list of post IDs. When Bob opens his feed, the system does one fast read of his pre-computed timeline. Reads are cheap and fast. The cost is on writes: if Alice has ten million followers, her single post triggers ten million writes. This is called the celebrity problem. A single high-fan-out write can saturate your write tier for seconds. Even with async workers behind a queue, the write amplification is severe. Storage is also multiplied: each post ID appears in potentially millions of timelines.

**Fan-out-on-read (pull model).** When Alice posts, her post is written once to a posts table. No timeline materialization. When Bob opens his feed, the system fetches the list of users Bob follows, queries the posts table for recent posts from each of those users, merges and sorts them, and returns the result. Writes are cheap — one write per post. The cost is on reads: every feed load triggers multiple queries fanned out to the following list, which may be large. For a user who follows two thousand accounts, the feed assembly is expensive. Read latency suffers. This model is also sensitive to read throughput on the posts table.

**Hybrid fan-out.** Most real large-scale feed systems use a hybrid that routes based on follower count. Regular users (low follower count) get fan-out-on-write: their posts are pushed into follower timelines immediately. Celebrity accounts (high follower count, above some threshold) get fan-out-on-read: their posts are not pushed; instead, when any user loads their feed, the system fetches recent celebrity posts live and merges them into the pre-computed timeline. This contains the write amplification problem while keeping reads fast for the majority of content. The system must maintain a celebrity flag on accounts and update it as accounts grow or shrink. The merge at read time adds a small amount of read complexity but it is bounded — you only merge from a small set of celebrities the user follows, not their entire following list.

The fan-out decision is not just about performance. It affects:
- **Storage**: fan-out-on-write multiplies storage per post by average follower count.
- **Consistency**: pre-computed timelines are eventually consistent by design; a follower may not see a post immediately.
- **Ordering**: on-write timelines are easy to sort by insertion time. Hybrid merges require a merge-sort at read time, which must handle clock skew.
- **Operational complexity**: hybrid systems add a classification tier (celebrity vs regular) and the merge logic at read time.

When producing your artifact, name which fan-out strategy you chose, name the follower-count threshold at which you would flip a user to the celebrity path, and state the staleness you are accepting.

---

### Ride-hailing's geospatial indexing and matching loop

A ride-hailing system's signature hard problem is: given a rider at a location, find nearby available drivers in low latency, assign exactly one driver, and do this under a concurrency storm where hundreds of riders are requesting simultaneously and drivers are constantly moving.

**Geospatial indexing.**

A naive approach — store driver locations as `(lat, lng)` pairs and query with a bounding box — does not scale. A bounding box query over millions of rows requires a two-dimensional range scan, which a standard B-tree index handles poorly (B-trees are one-dimensional by nature). You need a structure that maps two-dimensional space into something you can query efficiently.

Two common approaches:

*Geohash*: Geohashing encodes a geographic coordinate into a string of characters where the string length determines precision. The key property is that nearby locations share a common prefix. To find drivers near a rider, you compute the geohash of the rider's location at a chosen precision level (say, precision 6, which resolves to roughly city-block granularity) and look up all drivers in that cell and its eight neighbors (to handle riders and drivers near a cell boundary). This is a string prefix lookup — fast in any key-value store. The tradeoff is that geohash cells are fixed size, so a densely packed urban center and a sparse rural area get the same cell size. Hot cells in dense cities may need to be subdivided to avoid overloading a single shard.

*Quadtree*: A quadtree recursively subdivides a rectangular area into four quadrants until each leaf cell contains fewer than some maximum number of drivers. Cells in dense areas are small; cells in sparse areas are large. This naturally adapts to density. Finding nearby drivers means traversing from the root down to the cell containing the rider and reading the leaf. The operational challenge is that quadtrees must be updated as drivers move, and a tree structure is harder to partition across machines than a flat key-value geohash index.

For most interview-level designs, geohash is simpler to describe and defend. Use it unless the density-adaption of quadtrees is the crux of the discussion.

**Driver location updates.**

Drivers report their location every few seconds while active. For a city with tens of thousands of active drivers, this is a high write throughput — potentially tens of thousands of writes per second. These writes must update the geospatial index in near-real-time so that matches are based on current positions. Use an in-memory store (a fast key-value or sorted set store) for the live driver location index. Durability of individual location pings is not critical — if you lose one ping, the next one arrives in a few seconds. Prioritize write throughput and read latency over durability here.

**The matching loop and concurrency.**

When a rider requests a ride, the system:
1. Finds the geohash cell for the rider and reads nearby available drivers.
2. Ranks them by some criterion (proximity, rating, etc.).
3. Attempts to claim the top driver.

"Claim" is where concurrency becomes the problem. Two riders may simultaneously see the same nearby driver as their top match. Both attempt to claim the same driver at the same time. Without coordination, both succeed and the driver is double-booked.

The standard solution is an optimistic lock or compare-and-swap on the driver's status field. The driver record has a status field: `available`, `claimed`, `on_trip`. When the matching service attempts to claim a driver, it does a conditional write: "set status to `claimed` only if current status is `available`." If two requests race, exactly one wins — the other gets a write failure and retries with the next available driver. This is standard optimistic concurrency: no lock held during the computation, conflict detected and retried at write time.

This approach works well when conflicts are rare (most riders claim different drivers). If the system is very overloaded (far more riders than drivers), conflict rates rise. In that case, a lease-based approach — drivers briefly hold a soft reservation for a requesting rider — reduces retry churn, at the cost of slightly increasing match latency.

**Rate limiting.**

Both the feed and the ride-hailing system need rate limiting, but for different reasons. The feed needs rate limiting to prevent a single client from hammering the feed assembly service with requests (either a malicious client or a runaway mobile client making rapid background refreshes). The ride-hailing service needs rate limiting to prevent a rider from firing repeated match requests when no drivers are available, and to protect the driver location update path from clients reporting locations too frequently.

Rate limiting belongs at the edge — either in the load balancer or in a dedicated rate-limiting layer before requests hit the app tier. The canonical algorithm is token bucket (smooth burst handling) or sliding window counter (precise enforcement). The state for rate limiting (tokens consumed per user in the current window) is small, changes frequently, and does not need strong durability — it lives naturally in an in-memory store.

**Deduplication.**

In the feed, deduplication ensures that if the same post somehow gets written to a timeline twice (due to a retry in the fan-out workers), Bob does not see it twice. Use a dedup key on timeline entries — the post ID is sufficient — and enforce uniqueness at write time or filter duplicates at read time.

In ride-hailing, deduplication ensures that a rider's request, if retried by a mobile client, does not create two pending trip requests. Use a client-generated idempotency key on the request endpoint. The server stores the key and its result; if the same key arrives again, return the cached result rather than processing a new request.

**The discipline of declined components.**

Real design rigor means naming what you chose not to build at the current scale and stating the condition under which you would add it. For example:

- "I am not sharding the posts table across multiple regions today because my write QPS estimate is well within what a single primary with replicas can handle. If writes grow beyond that threshold, I would partition by user_id with consistent hashing."
- "I am not adding a separate notification service today because push notifications are not on the hot path and can be handled by an async worker reading from the same event queue. If notification fanout volume justifies its own scaling tier, I would split it out."

These statements show the interviewer — or your technical reviewer — that you understand the tradeoffs, not just the components.

---

## The workflow (copy this)

Use these six steps for any hard product design. They are numbered because order matters.

**Step 1. Re-run requirements and estimates for the specific product.**

Spend five to ten minutes on this before touching a diagram. Pin the functional requirements (what must the system do for v1), the non-goals (what it must not spend complexity budget on today), and the two or three non-functional requirements that will drive architecture. Then estimate: daily active users, request patterns (read:write ratio), peak QPS, storage per entity and total storage at one year. Write these numbers down. They are your justification budget.

**Step 2. Model the data and pick the store.**

List the major entities and their relationships. Write out the dominant query — the one the hot path runs on every request. Design the schema or data structure around that query. Pick the store that makes that query fast. Name what the alternative stores would have given you and why you did not choose them.

**Step 3. Define and trace the hot path.**

Draw the single most critical user interaction end to end. Name every system component it touches. Identify the latency budget for each hop. If any hop looks wrong — too slow, too many sequential steps — fix it at the data model level before reaching for caching.

**Step 4. Add scale-out one move at a time, each justified by a number.**

Review your estimates. Ask: what is the first thing that breaks under this load? That is your first scale-out move. Add it, name the number that justifies it, and describe what operational complexity it adds. Then repeat: what breaks next? Work through caching, replication, sharding, and async queues in the order your bottlenecks demand, not in the order they appear in a textbook.

**Step 5. Deep-dive the signature sub-problem.**

For the feed: write out the fan-out decision. Which strategy did you choose? What is the threshold for the celebrity path in the hybrid model? What staleness does the pre-computed timeline accept? What happens to the timeline when a user deletes a post?

For ride-hailing: write out the geospatial index choice (geohash or quadtree) and why. Trace the matching loop including the concurrency control step. What happens when the match attempt fails (driver was claimed)? How many retries before you surface an error to the rider?

**Step 6. List and justify components you declined.**

Name at least two components you considered and did not add. For each: name the bottleneck it would address, state the number from your estimates that shows you do not yet hit that bottleneck, and state the revisit condition that would trigger adding it.

---

## Produce the artifact

Below is the template. Fill it in for either the social feed or the ride-hailing matcher. The fenced block is your deliverable. Every blank should be replaced with a specific answer; do not leave generic placeholders.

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

A well-filled artifact will be three to four pages of dense specifics. If you find yourself writing "use a fast store" rather than "use a sorted set in Redis keyed by `timeline:{user_id}` with entries scored by post timestamp," you are staying too high. Drive it down to the level where someone could start building.

---

## Pitfalls

**Pitfall 1: Scaling components the load does not justify.**
The tell: you added a component and cannot complete the sentence "I added this because [number] shows [bottleneck]." You named the component because it sounds correct for this type of system, not because your estimates demanded it.
Fix: Go back to your capacity estimates. Find the number that would justify each component. If that number is not in your estimates, either run the estimate that produces it or remove the component and note it under declined components.

**Pitfall 2: Fan-out-on-write without a celebrity exception.**
The tell: your design pushes every post to every follower's timeline without distinguishing between a regular user with two hundred followers and a celebrity with twenty million. The write path for a celebrity post would take seconds and saturate your fan-out workers.
Fix: Implement the hybrid model with an explicit celebrity threshold. State the threshold (measured in follower count), describe how the merge happens at read time for celebrity posts, and name what staleness the hybrid model introduces at the merge step.

**Pitfall 3: Geospatial matching that ignores concurrency.**
The tell: your matching service finds the nearest driver and assigns them, with no mention of what happens if two riders find the same driver simultaneously. Or you mention a lock but describe it as a mutex held during the entire search-and-rank step, which would serialize all match attempts globally.
Fix: Use compare-and-swap (optimistic concurrency) on the driver's status field. The search and rank step is lock-free; the concurrency control only happens at the write that claims the driver. Describe the retry path explicitly.

**Pitfall 4: Skipping rate limiting because it is "not the interesting part."**
The tell: your design has no mechanism to prevent a single client from issuing unlimited feed requests or location pings, and you have not mentioned it at all.
Fix: Add a rate-limiting layer at the edge (before the app tier). State the algorithm, the window, and the limit. It does not need to be a deep dive — two or three sentences — but it must be present. Rate limiting is infrastructure that saves every other component from overload.

**Pitfall 5: Local optima that fight globally.**
The tell: a decision that optimizes one layer creates a problem in another. For example, you shard the timeline store by user_id for write scalability, but then your feed assembly service needs to do a cross-shard scatter-gather to merge celebrity posts into each user's timeline — adding latency to the hot path that partially negates the value of the pre-computation.
Fix: When you make a sharding or partitioning decision, explicitly trace its effect on the hot path. Ask: does this help reads, help writes, or help both? If it helps writes but hurts reads, is that the right tradeoff given your read-heavy access pattern? Sometimes the answer is yes; the point is that you should choose deliberately.

**Pitfall 6: Treating declined components as afterthoughts.**
The tell: at the end of your design you say "we could also add X, Y, Z" without explaining why you did not. This reads as either "I ran out of time" or "I listed every component I know."
Fix: For each declined component, give it the same rigor you give to accepted components. Name the bottleneck it addresses. State the number from your estimates that shows you do not hit that bottleneck. Give the revisit condition. This demonstrates that the absence of a component is an active design decision, not an oversight.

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
Composing the system is necessary but not sufficient for the expert setting. Rung 10 — The Whiteboard Method and Defending the Design — is about running this process live, in real time, under questioning. The difference between rung 9 and rung 10 is not the quality of the design you produce; it is the fluency with which you produce it while narrating your reasoning aloud, responding to "what if" challenges without losing your thread, and defending every tradeoff under scrutiny from someone who knows the domain well. The methods are the same. The performance dimension is new.

Start preparing for rung 10 by doing your rung 9 artifact again — but this time, speak it aloud as you write. Narrate every decision. Practice saying "I am adding this because my write QPS estimate of X exceeds what a single node can handle" rather than silently drawing a box labeled "sharded DB." The voice is the bridge.
