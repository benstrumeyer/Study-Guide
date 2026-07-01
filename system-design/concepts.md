# System Design — From Requirements to Architecture

A guided ladder from the first box-and-arrow diagram to architect-level synthesis. We take one product up the rungs — starting with a URL shortener, then a social feed, then a ride-hailing matcher — and at each rung add exactly the capability the growing load forces on us. Each rung names a concept cluster, orients you to the core ideas, and hands you a concrete artifact that forces the thinking rather than just describing it. Work them in order; every rung assumes the vocabulary and the running design from the rungs below it. The thread that runs through all ten: every "scale it" answer buys throughput by surrendering consistency, simplicity, or cost — and your job is always to name which.

---

## Rung 1 — [Beginner] The Box-and-Arrow Mental Model

**Cluster: What a server-side system is made of**

Before you can scale anything, you need a clear picture of the thing being scaled. A web product, at its simplest, is a handful of boxes connected by arrows: a client (browser, phone) talks over the network to an application server, which reads and writes a database, and returns a response. A load balancer may sit in front to spread traffic; that's the whole skeleton. The skill at this rung is tracing a single request end to end without hand-waving — knowing exactly what each box is responsible for and what travels along each arrow. The URL shortener is the perfect first specimen: a client sends a long URL, the server stores it and returns a short code; later a client sends the short code, the server looks up the long URL and redirects. One server, one database, two operations.

Everything that follows in this guide is the story of what happens when one box can no longer do its job — too many requests, too much data, too slow — and you split it, copy it, or put something in front of it. If you cannot draw and narrate the single-server version cleanly, you cannot reason about why the distributed version exists. So we start here: the irreducible diagram, the request lifecycle, and the vocabulary of client, server, database, load balancer, and the network between them.

**Handle:** Draw the single-server URL shortener as boxes and arrows, then write a numbered walkthrough of both operations — "shorten this URL" and "follow this short code" — naming, for each step, which box does the work and what data crosses each arrow.

---

## Rung 2 — [Beginner] Requirements and the Back-of-Envelope

**Cluster: Pinning down the problem and sizing it in numbers**

Designing before you've defined the problem is the most common and most expensive mistake. The first move is always to scope: who uses this, what are the two or three core operations, and — just as important — what is explicitly *not* in scope. The second move is to separate functional requirements (the system shortens URLs) from non-functional ones (it answers in under 100ms, survives a server dying, handles millions of redirects a day). Only two or three non-functional targets ever truly drive a design; naming them prevents you from optimizing dimensions nobody cares about.

Then you turn words into numbers, out loud, on the corner of the board. Back-of-envelope estimation is the habit of multiplying users by actions to get writes per day, dividing by seconds to get QPS, multiplying objects by bytes to get storage, and applying the read-to-write ratio to find where the real load is. For a URL shortener, reads dwarf writes by orders of magnitude — that single fact will shape every later decision. You don't need precision; you need the right order of magnitude and the powers-of-two and latency intuitions to catch an estimate that's off by a thousandfold. The numbers you derive here are the criteria every later rung is judged against.

**Handle:** Write a one-page requirements-and-estimates sheet for the URL shortener: in-scope operations, out-of-scope non-goals, the two or three driving non-functional targets, and a back-of-envelope calculation deriving writes/day, peak read QPS, the read:write ratio, and 5-year storage — each number with the assumption it rests on.

---

## Rung 3 — [Novice] Picking the Store and Modeling the Data

**Cluster: Choosing a datastore from the access pattern**

With the load named, the first architectural choice is where the data lives. This is a decision about access patterns, not about which database you happen to know. A relational store earns its place when data has relationships, you need transactions, and queries are ad-hoc and varied. A key-value or document store earns its place when the dominant access is a simple lookup by a known key, the schema is flexible, and you need to scale a single access path enormously. The URL shortener is a textbook key-value case: given a short code, return the long URL — one lookup, by key, billions of times.

Modeling the data means writing down the few fields that matter and, crucially, naming the dominant access pattern so you can check the model serves it directly. For the shortener: the short code is the key, the long URL is the value, plus maybe a creation timestamp and owner. The interesting sub-question — how do you generate the short code itself? — surfaces real tradeoffs (a counter that must coordinate, a hash that can collide, a random ID that needs a uniqueness check) and previews the consistency-versus-coordination theme that dominates later rungs. The lesson under the lesson: design the data model around the query you run most, not the query that's easiest to imagine.

**Handle:** Produce the data model for the URL shortener: the key/value or table design, the fields and types, the single dominant access pattern stated in one sentence, and a short comparison of two short-code generation strategies naming what each one trades (coordination cost vs collision risk vs guessability).

---

## Rung 4 — [Novice] Indexing — Making the Hot Query Fast

**Cluster: Turning a scan into a lookup**

A correct data model can still be unusably slow if the database has to scan every row to answer the hot query. Indexing is the move that turns a linear search across millions of rows into a logarithmic jump to the one you want. The intuition is the index at the back of a book: instead of reading every page to find "consistency," you look up the word and jump straight to the page. A database index is the same idea — a sorted, separately-maintained structure that points at the rows — and understanding that it's a B-tree or hash under the hood explains both its power and its price.

The price is the lesson. Every index you add must be updated on every write, so it makes writes slower and consumes storage; an unused index is pure dead weight. The skill is choosing the *one* index that serves the dominant access pattern and resisting the urge to index everything. For the shortener, the short code is the lookup key, so it must be indexed (it usually is, as the primary key); a secondary index on "owner" only earns its place if you actually query by owner. This is the first rung where the guide's spine becomes explicit: you buy read speed by paying in write speed and storage. Name the trade every time.

**Handle:** Take the shortener's hot query and write the before/after: the slow full-scan version, the index that fixes it, a plain-English explanation of why the lookup goes from linear to logarithmic, and an honest statement of the index's cost in write latency and storage — plus one candidate index you'd *decline* to add and why.

---

## Rung 5 — [Intermediate] Caching — Buying Latency With Staleness

**Cluster: A faster copy in front of the slow thing**

Even an indexed lookup hits the database, and at extreme read volume the database becomes the bottleneck. A cache is a small, fast copy of the hottest data placed in front of the slow store, so most reads never touch the database at all. For the shortener, a tiny fraction of short codes get the overwhelming majority of the traffic — caching those resolves most redirects from memory. The placement patterns each have a personality: cache-aside (the app checks the cache, falls back to the DB, and populates the cache) is the common default; read-through, write-through, and write-behind move the responsibility and change the consistency and durability story.

The price of a cache is staleness and complexity. The hardest problem in caching is invalidation: when the underlying data changes, the cached copy is now a lie until it's evicted or refreshed. You manage this with TTLs (let it expire), explicit invalidation (delete on write), and an eviction policy (LRU and friends) for when the cache fills. The trade is the whole point and must be said plainly: a cache buys you latency and throughput and relieves the backend, and it pays for that by surrendering freshness — you can now serve data that is out of date, and you must decide how stale is acceptable for this product. For a URL mapping that almost never changes, very stale is fine; for an account balance, it is not.

**Handle:** Add a cache to the shortener's read path: pick the pattern (and justify it from the read/write mix), state what you cache and what you deliberately don't, choose a TTL and eviction policy, describe the invalidation story, and write the one-sentence tradeoff naming exactly what staleness you've accepted and why it's tolerable here.

---

## Rung 6 — [Intermediate] Replication and the Consistency Bill

**Cluster: Copies of the data for scale and survival**

A single database is both a scaling ceiling and a single point of failure. Replication — keeping copies of the data on multiple machines — solves both: read replicas multiply read capacity, and a standby copy means one machine dying doesn't lose the data or take the system down. The common topology is leader-follower: one node accepts writes and streams them to followers that serve reads. Leaderless and multi-leader topologies exist for higher write availability and multi-region writes, each trading simplicity for resilience.

The bill arrives as replication lag and the consistency questions it forces. Followers are always a little behind the leader, so a user who writes and immediately reads from a follower may not see their own change — the "I posted a comment and it vanished" bug. The fixes (route reads after a write to the leader, or use read-your-writes consistency) cost complexity or capacity. This is where the foundational theorem becomes practical: when the network partitions, you must choose between remaining available and remaining consistent, and even with no partition there is a standing latency-versus-consistency dial (the PACELC framing). The real skill is placing the system honestly on the strong-to-eventual spectrum based on what the product can actually tolerate — and saying which guarantee you're surrendering to get the read scale.

**Handle:** Add replication to the running design: choose a topology and justify it, draw the write and read paths, describe a concrete user-visible bug that replication lag would cause and the specific fix you'd apply, and place the system on the strong-to-eventual consistency spectrum with a one-line defense rooted in the product's real tolerance.

---

## Rung 7 — [Advanced] Partitioning, Sharding, and the Keys That Decide Everything

**Cluster: Splitting data across machines when one can't hold it**

Replication copies the whole dataset to every node; eventually the dataset is too large for any single machine to hold, or the write volume exceeds what one leader can take. Partitioning (sharding) splits the data itself across many machines, each owning a slice. The choice of partition key is the single most consequential decision in the entire design, because it determines where every row lives and how every query must route. Range partitioning keeps ranges together (good for scans, but invites hot spots when traffic clusters). Hash partitioning spreads load evenly (but a naive hash turns adding a node into a full reshuffle). Consistent hashing limits the reshuffle to a fraction of keys and is the workhorse of large distributed stores.

The price of sharding is steep and permanent-feeling: queries that span shards become slow or impossible, transactions across shards are hard, and joins that were free inside one database become application-level work. Hot keys — a single celebrity short code or a viral user — can overload one shard no matter how even your scheme looks on paper, so you need mitigations (splitting hot keys, adding a cache layer, replicating the hot partition). And you will choose the wrong key eventually, so a resharding plan is part of the design, not an afterthought. The trade to name: sharding buys you essentially unlimited scale by surrendering the easy, single-node queries and transactions you used to take for granted.

**Handle:** Design the shard scheme for the product as it grows: pick the partition key and strategy and justify the choice, identify the hot-key/celebrity risk and a concrete mitigation, name one query or transaction that sharding makes hard and how you'd cope, and sketch the resharding plan you'd run when a shard runs too hot.

---

## Rung 8 — [Advanced] Decoupling With Queues, and the CDN/Load-Balancer Edge

**Cluster: Asynchrony off the request path, and the front door**

Two more scaling tools complete the kit. First, the message queue (or log): when work doesn't need to finish before the user gets a response — sending an email, updating analytics, fanning out a post — you put a queue between the producer and the consumer. This absorbs traffic spikes, smooths load, and lets the two sides fail and scale independently. The bill is delivery semantics: at-least-once delivery means consumers will sometimes see a message twice, so they must be idempotent (use a dedup key so processing twice is harmless); ordering is not free; and a backlog that grows faster than it drains is a new failure mode to monitor. Effectively-once is achievable but only through idempotency and patterns like the outbox, never by wishing.

Second, the edge. A CDN caches static and cacheable content in locations near users, so a request for an image or a cached redirect never travels to your origin at all — buying latency and slashing origin load. A load balancer sits in front of your application tier and spreads incoming requests across many identical servers using a policy you can name (round-robin, least-connections, hashing). And the quiet prerequisite that makes both the load balancer and horizontal scaling work is statelessness: if any server can handle any request because session state lives in a shared store rather than in the server's memory, you can add and remove servers freely. The trade across this rung: asynchrony and the edge buy you throughput, spike-tolerance, and low latency by surrendering simplicity — more moving parts, weaker delivery guarantees, and new failure modes to operate.

**Handle:** Extend the design with a queue and an edge tier: name one piece of work you'd move onto a queue and why, specify its delivery semantics and the idempotency/dedup scheme that makes at-least-once safe, then add a CDN (state what it serves) and a load balancer (name the policy), and explain how you made the application tier stateless so it can scale horizontally.

---

## Rung 9 — [Expert] Composing the Whole System Under Constraints

**Cluster: Assembling the pieces for a genuinely hard product**

Now the running example graduates from the friendly URL shortener to products where the hard part is structural, not incidental: a social feed and a ride-hailing matcher. The skill is composition — assembling estimation, data modeling, indexing, caching, replication, sharding, queues, and the edge into one design where the choices reinforce rather than fight each other, and adding each component only where the numbers actually demand it. Sequencing is the discipline: requirements and estimates first, then data model and store, then the hot path, then scale-out moves one at a time, each justified by a specific bottleneck.

The hard sub-problems are where mastery shows. A feed forces the fan-out decision: fan-out-on-write (push each post into every follower's precomputed timeline — fast reads, expensive writes, brutal for celebrities with millions of followers) versus fan-out-on-read (assemble the timeline at read time — cheap writes, expensive reads), and the hybrid that most real systems land on. Ride-hailing forces geospatial indexing (geohash or quadtree to find nearby drivers fast) and a matching loop under heavy concurrency. Both force rate limiting and deduplication. For every one of these you must name the trade out loud — fan-out-on-write buys read latency by surrendering write cost and consistency at the celebrity tail — and you must be able to defend the components you *declined* to add as rigorously as the ones you kept.

**Handle:** Produce a full high-level design for one hard product (feed or ride-hailing): the estimates, the data model, the hot path, and the scale-out tier — and deep-dive the signature sub-problem (fan-out strategy for the feed, geospatial matching for ride-hailing), naming the tradeoff it makes and explicitly listing two components you chose *not* to add and why the load doesn't justify them.

---

## Rung 10 — [Master] The Whiteboard Method and Defending the Design

**Cluster: The repeatable method, narrated and defended**

The final rung is not a new component — it is running the whole process as a repeatable, narrated discipline, the way a strong candidate or a lead architect does at a real whiteboard. The method is a sequence you drive rather than wait to be walked through: clarify scope and surface non-goals, estimate the load, define the API contract, draw the high-level design, then deep-dive the one or two components that decide whether the system works at all. Throughout, you think out loud — stating assumptions, naming what you're guessing, and rejecting alternatives explicitly so the listener sees the decision space, not just the destination.

What separates a master from a competent designer is the running commentary on cost. Every time you reach for a scaling tool — a cache, a replica, a shard, a queue, a CDN — you say in the same breath what it buys and what it surrenders: consistency, simplicity, or money. That habit is what makes a skeptical senior engineer trust that you're trading deliberately rather than decorating the board with components you've seen in other designs. You adapt live when the interviewer changes a constraint ("now it's read-after-write critical" / "now it's a billion users"), you point to the single most likely bottleneck before it bites, and — the hardest judgment — you know when the simple design is already correct and refuse to over-build it. Then you hold the room: walking through every major decision, its trigger, its tradeoff, and the condition that would make you revisit it.

**Handle:** Run the full method end to end on a fresh prompt of your choice and capture it as a whiteboard dossier: the clarifying questions and non-goals, the estimates, the API sketch, the high-level diagram, the one deep-dive, and — threaded through every scaling decision — an explicit "this buys X by surrendering Y" line, closing with a short written defense you could deliver to a skeptical principal engineer including the one bottleneck you'd watch and the condition that would make you redesign.
