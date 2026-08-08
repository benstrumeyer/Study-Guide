System Design. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/high-level-lesson.md)
5. [Box And Arrow Mental Model](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/lessons/L01-box-and-arrow-mental-model.md)
6. [Requirements And Back Of Envelope](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/lessons/L02-requirements-and-back-of-envelope.md)
7. [Picking The Store And Modeling Data](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/lessons/L03-picking-the-store-and-modeling-data.md)
8. [Indexing The Hot Query](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/lessons/L04-indexing-the-hot-query.md)
9. [Caching Latency Vs Staleness](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/lessons/L05-caching-latency-vs-staleness.md)
10. [Replication And The Consistency Bill](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/lessons/L06-replication-and-the-consistency-bill.md)
11. [Partitioning Sharding And Keys](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/lessons/L07-partitioning-sharding-and-keys.md)
12. [Queues And The Cdn Load Balancer Edge](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/lessons/L08-queues-and-the-cdn-load-balancer-edge.md)
13. [Composing The Whole System](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/lessons/L09-composing-the-whole-system.md)
14. [Whiteboard Method And Defense](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/lessons/L10-whiteboard-method-and-defense.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/system-design/dictionary.md)


Part 1. Index.

System Design, From Requirements to Architecture.
Take one product up the rungs and learn the one truth under every scaling move: throughput is always bought by surrendering consistency, simplicity, or cost, name which.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the box and arrow mental model
L02: requirements and the back of envelope
L03: picking the store and modeling the data
L04: indexing, making the hot query fast
L05: caching, buying latency with staleness
L06: replication and the consistency bill
L07: partitioning, sharding, and the keys that decide everything
L08: decoupling with queues, and the cdn/load balancer edge
L09: composing the whole system under constraints
L10: the whiteboard method and defending the design


Part 2. Rubric.

System Design, From Requirements to Architecture.

Self Assessment Rubric (1, 10).

Rate yourself by what you can do on demand, at a whiteboard, without notes, not by what you've read or could reconstruct given an afternoon of prep. Each level is a capability anchor describing observable behavior, not a list of terms you can recite. The honest score is the one that predicts how you'd perform if a senior engineer handed you a blank board and said "design this." Inflating it only means you'll study the wrong rung next.


Part 3. Concepts.

System Design, From Requirements to Architecture.

A guided ladder from the first box and arrow diagram to architect level synthesis. We take one product up the rungs, a URL shortener, then a social feed, then a ride hailing matcher, and at each rung add exactly the capability the growing load forces on us. Each rung names a concept cluster, orients you to the core ideas, and hands you a concrete artifact that forces the thinking rather than describing it. Work them in order; every rung assumes the vocabulary and the running design from the rungs below it. The thread through all ten: every "scale it" answer buys throughput by surrendering consistency, simplicity, or cost, and your job is always to name which.

The ladder: rungs 1, 8 each add one scaling tool to the same running design; rungs 9, 10 compose and defend them, and every tool is paid for in consistency, simplicity, or cost.

Rung 1, Beginner The Box and Arrow Mental Model.

Cluster: What a server side system is made of

Before you can scale anything, you need a clear picture of the thing being scaled. A web product, at its simplest, is a handful of boxes connected by arrows: a client talks over the network to an application server, which reads and writes a database and returns a response; a load balancer may sit in front to spread traffic. The skill at this rung is tracing a single request end to end without hand waving, knowing exactly what each box is responsible for and what travels along each arrow. The URL shortener is the perfect first specimen: a client sends a long URL, the server stores it and returns a short code; later a client sends the short code, the server looks up the long URL and redirects. One server, one database, two operations.

Everything that follows is the story of what happens when one box can no longer do its job, too many requests, too much data, too slow, and you split it, copy it, or put something in front of it. If you cannot draw and narrate the single server version cleanly, you cannot reason about why the distributed version exists.

Handle: Draw the single server URL shortener as boxes and arrows, then write a numbered walkthrough of both operations, "shorten this URL" and "follow this short code", naming, for each step, which box does the work and what data crosses each arrow.

Rung 2, Beginner Requirements and the Back of Envelope.

Cluster: Pinning down the problem and sizing it in numbers

Designing before you've defined the problem is the most common and most expensive mistake. First scope: who uses this, what are the two or three core operations, and what is explicitly not in scope. Then separate functional requirements (the system shortens URLs) from non functional ones (it answers in under 100ms, survives a server dying, handles millions of redirects a day). Only two or three non functional targets ever truly drive a design; naming them prevents you from optimizing dimensions nobody cares about.

Then turn words into numbers, out loud. Back of envelope estimation is the habit of multiplying users by actions to get writes per day, dividing by seconds to get QPS, multiplying objects by bytes to get storage, and applying the read to write ratio to find where the real load is. For a URL shortener, reads dwarf writes by orders of magnitude, that single fact will shape every later decision. You don't need precision; you need the right order of magnitude, plus the powers of two and latency intuitions to catch an estimate that's off by a thousandfold. The numbers you derive here are the criteria every later rung is judged against.

Handle: Write a one page requirements and estimates sheet for the URL shortener: in scope operations, out of scope non goals, the two or three driving non functional targets, and a back of envelope calculation deriving writes/day, peak read QPS, the read:write ratio, and 5 year storage, each number with the assumption it rests on.

Rung 3, Novice Picking the Store and Modeling the Data.

Cluster: Choosing a datastore from the access pattern

With the load named, the first architectural choice is where the data lives, a decision about access patterns, not about which database you happen to know. A relational store earns its place when data has relationships, you need transactions, and queries are ad hoc and varied. A key value or document store earns its place when the dominant access is a simple lookup by a known key, the schema is flexible, and you need to scale one access path enormously. The URL shortener is a textbook key value case: given a short code, return the long URL, one lookup, by key, billions of times.

Modeling the data means writing down the few fields that matter and naming the dominant access pattern so you can check the model serves it directly. For the shortener: short code as key, long URL as value, plus maybe a creation timestamp and owner. The interesting sub question, how do you generate the short code?, surfaces real tradeoffs (a counter that must coordinate, a hash that can collide, a random ID that needs a uniqueness check) and previews the consistency versus coordination theme of later rungs. The lesson under the lesson: design the data model around the query you run most, not the query that's easiest to imagine.

Handle: Produce the data model for the URL shortener: the key/value or table design, the fields and types, the single dominant access pattern stated in one sentence, and a short comparison of two short code generation strategies naming what each one trades (coordination cost vs collision risk vs guessability).

Rung 4, Novice Indexing, Making the Hot Query Fast.

Cluster: Turning a scan into a lookup

A correct data model can still be unusably slow if the database must scan every row to answer the hot query. An index turns that linear search into a logarithmic jump, like the index at the back of a book: instead of reading every page to find "consistency," you look up the word and jump straight to the page. A database index is a sorted, separately maintained structure that points at the rows; knowing it's a B tree or hash under the hood explains both its power and its price.

The price is the lesson. Every index must be updated on every write, so it slows writes and consumes storage; an unused index is pure dead weight. The skill is choosing the one index that serves the dominant access pattern and resisting the urge to index everything. For the shortener, the short code must be indexed (it usually is, as the primary key); a secondary index on "owner" only earns its place if you actually query by owner. This is the first rung where the guide's spine becomes explicit: you buy read speed by paying in write speed and storage. Name the trade every time.

Handle: Take the shortener's hot query and write the before/after: the slow full scan version, the index that fixes it, a plain English explanation of why the lookup goes from linear to logarithmic, and an honest statement of the index's cost in write latency and storage, plus one candidate index you'd decline to add and why.

Rung 5, Intermediate Caching, Buying Latency With Staleness.

Cluster: A faster copy in front of the slow thing

Even an indexed lookup hits the database, and at extreme read volume the database becomes the bottleneck. A cache is a small, fast copy of the hottest data placed in front of the slow store, so most reads never touch the database at all. For the shortener, a tiny fraction of short codes get the overwhelming majority of traffic, caching those resolves most redirects from memory. The placement patterns each have a personality: cache aside (app checks the cache, falls back to the DB, populates the cache) is the common default; read through, write through, and write behind move the responsibility and change the consistency and durability story.

The price is staleness and complexity. The hardest problem in caching is invalidation: when the underlying data changes, the cached copy is a lie until it's evicted or refreshed. You manage this with TTLs (let it expire), explicit invalidation (delete on write), and an eviction policy (LRU and friends) for when the cache fills. Say the trade plainly: a cache buys latency and throughput and relieves the backend by surrendering freshness, you can now serve out of date data, and you must decide how stale is acceptable for this product. For a URL mapping that almost never changes, very stale is fine; for an account balance, it is not.

Handle: Add a cache to the shortener's read path: pick the pattern (and justify it from the read/write mix), state what you cache and what you deliberately don't, choose a TTL and eviction policy, describe the invalidation story, and write the one sentence tradeoff naming exactly what staleness you've accepted and why it's tolerable here.

Rung 6, Intermediate Replication and the Consistency Bill.

Cluster: Copies of the data for scale and survival

A single database is both a scaling ceiling and a single point of failure. Replication, copies of the data on multiple machines, solves both: read replicas multiply read capacity, and a standby copy means one machine dying doesn't lose the data or take the system down. The common topology is leader follower: one node accepts writes and streams them to followers that serve reads. Leaderless and multi leader topologies exist for higher write availability and multi region writes, each trading simplicity for resilience.

The bill arrives as replication lag and the consistency questions it forces. Followers are always a little behind the leader, so a user who writes and immediately reads from a follower may not see their own change, the "I posted a comment and it vanished" bug. The fixes (route reads after a write to the leader, or read your writes consistency) cost complexity or capacity. Here the foundational theorem becomes practical: when the network partitions, you must choose between remaining available and remaining consistent, and even without a partition there is a standing latency versus consistency dial (the PACELC framing). The real skill is placing the system honestly on the strong to eventual spectrum based on what the product can actually tolerate, and saying which guarantee you're surrendering for the read scale.

Handle: Add replication to the running design: choose a topology and justify it, draw the write and read paths, describe a concrete user visible bug that replication lag would cause and the specific fix you'd apply, and place the system on the strong to eventual consistency spectrum with a one line defense rooted in the product's real tolerance.

Rung 7, Advanced Partitioning, Sharding, and the Keys That Decide Everything.

Cluster: Splitting data across machines when one can't hold it

Replication copies the whole dataset to every node; eventually the dataset is too large for any single machine, or the write volume exceeds what one leader can take. Partitioning (sharding) splits the data itself across many machines, each owning a slice. The partition key is the single most consequential decision in the design, because it determines where every row lives and how every query must route. Range partitioning keeps ranges together (good for scans, but invites hot spots when traffic clusters). Hash partitioning spreads load evenly (but a naive hash turns adding a node into a full reshuffle). Consistent hashing limits the reshuffle to a fraction of keys and is the workhorse of large distributed stores.

The price is steep and permanent feeling: queries that span shards become slow or impossible, cross shard transactions are hard, and joins that were free inside one database become application level work. Hot keys, a celebrity short code or a viral user, can overload one shard no matter how even the scheme looks on paper, so you need mitigations (splitting hot keys, a cache layer, replicating the hot partition). And you will choose the wrong key eventually, so a resharding plan is part of the design, not an afterthought. The trade: sharding buys essentially unlimited scale by surrendering the easy single node queries and transactions you used to take for granted.

Handle: Design the shard scheme for the product as it grows: pick the partition key and strategy and justify the choice, identify the hot key/celebrity risk and a concrete mitigation, name one query or transaction that sharding makes hard and how you'd cope, and sketch the resharding plan you'd run when a shard runs too hot.

Rung 8, Advanced Decoupling With Queues, and the CDN/Load Balancer Edge.

Cluster: Asynchrony off the request path, and the front door

Two more tools complete the kit. First, the message queue (or log): when work doesn't need to finish before the user gets a response, sending an email, updating analytics, fanning out a post, you put a queue between producer and consumer. This absorbs spikes, smooths load, and lets the two sides fail and scale independently. The bill is delivery semantics: at least once delivery means consumers will sometimes see a message twice, so they must be idempotent (a dedup key so processing twice is harmless); ordering is not free; and a backlog that grows faster than it drains is a new failure mode to monitor. Effectively once is achievable only through idempotency and patterns like the outbox, never by wishing.

Second, the edge. A CDN caches static and cacheable content near users, so a request for an image or a cached redirect never reaches your origin, buying latency and slashing origin load. A load balancer spreads requests across many identical servers using a policy you can name (round robin, least connections, hashing). The quiet prerequisite that makes both the load balancer and horizontal scaling work is statelessness: if any server can handle any request because session state lives in a shared store rather than server memory, you can add and remove servers freely. The trade across this rung: asynchrony and the edge buy throughput, spike tolerance, and low latency by surrendering simplicity, more moving parts, weaker delivery guarantees, new failure modes to operate.

Handle: Extend the design with a queue and an edge tier: name one piece of work you'd move onto a queue and why, specify its delivery semantics and the idempotency/dedup scheme that makes at least once safe, then add a CDN (state what it serves) and a load balancer (name the policy), and explain how you made the application tier stateless so it can scale horizontally.

Rung 9, Expert Composing the Whole System Under Constraints.

Cluster: Assembling the pieces for a genuinely hard product

Now the running example graduates from the friendly URL shortener to products where the hard part is structural: a social feed and a ride hailing matcher. The skill is composition, assembling estimation, data modeling, indexing, caching, replication, sharding, queues, and the edge into one design where the choices reinforce rather than fight each other, adding each component only where the numbers demand it. Sequencing is the discipline: requirements and estimates first, then data model and store, then the hot path, then scale out moves one at a time, each justified by a specific bottleneck.

The hard sub problems are where mastery shows. A feed forces the fan out decision: fan out on write (push each post into every follower's precomputed timeline, fast reads, expensive writes, brutal for celebrities with millions of followers) versus fan out on read (assemble the timeline at read time, cheap writes, expensive reads), and the hybrid most real systems land on. Ride hailing forces geospatial indexing (geohash or quadtree to find nearby drivers fast) and a matching loop under heavy concurrency. Both force rate limiting and deduplication. For each you must name the trade out loud, fan out on write buys read latency by surrendering write cost and consistency at the celebrity tail, and defend the components you declined to add as rigorously as the ones you kept.

Handle: Produce a full high level design for one hard product (feed or ride hailing): the estimates, the data model, the hot path, and the scale out tier, and deep dive the signature sub problem (fan out strategy for the feed, geospatial matching for ride hailing), naming the tradeoff it makes and explicitly listing two components you chose not to add and why the load doesn't justify them.

Rung 10, Master The Whiteboard Method and Defending the Design.

Cluster: The repeatable method, narrated and defended

The final rung is not a new component, it is running the whole process as a repeatable, narrated discipline, the way a strong candidate or a lead architect does at a real whiteboard. The method is a sequence you drive rather than wait to be walked through: clarify scope and surface non goals, estimate the load, define the API contract, draw the high level design, then deep dive the one or two components that decide whether the system works at all. Throughout, you think out loud, stating assumptions, naming what you're guessing, and rejecting alternatives explicitly so the listener sees the decision space, not just the destination.

What separates a master from a competent designer is the running commentary on cost. Every time you reach for a scaling tool, cache, replica, shard, queue, CDN, you say in the same breath what it buys and what it surrenders: consistency, simplicity, or money. That habit is what makes a skeptical senior engineer trust that you're trading deliberately rather than decorating the board with components you've seen elsewhere. You adapt live when the interviewer changes a constraint ("now it's read after write critical" / "now it's a billion users"), you point to the single most likely bottleneck before it bites, and, the hardest judgment, you know when the simple design is already correct and refuse to over build it. Then you hold the room: every major decision, its trigger, its tradeoff, and the condition that would make you revisit it.

Handle: Run the full method end to end on a fresh prompt of your choice and capture it as a whiteboard dossier: the clarifying questions and non goals, the estimates, the API sketch, the high level diagram, the one deep dive, and, threaded through every scaling decision, an explicit "this buys X by surrendering Y" line, closing with a short written defense you could deliver to a skeptical principal engineer including the one bottleneck you'd watch and the condition that would make you redesign.


Part 4. High Level Lesson.

System Design, From Requirements to Architecture: The Full Ladder.

This is a ten level mini course in system design, told through one running story: you take a single product, starting with a URL shortener, then a social feed, then a ride hailing matcher, and grow it under real load, adding exactly the capability that load forces on you at each level. By the end you will be able to run a full whiteboard design session end to end, from scoping a vague prompt through every scaling move to narrating the finished design live under questioning; the 10 level map below is the itinerary.

One idea threads through every level and every tool you will pick up: every "scale it" move buys throughput by surrendering consistency, simplicity, or cost, and your job is always to name which. A cache buys latency by surrendering freshness. Replication buys read scale and survival by surrendering guaranteed up to dateness. Sharding buys unlimited size and write throughput by surrendering easy cross record queries and transactions. A queue buys resilience and burst absorption by surrendering strict ordering and simplicity. Say the trade out loud, every time, and you will reason like a senior engineer instead of decorating a whiteboard with components you've seen elsewhere.

How to use this lesson: Read the levels in order, each one assumes the vocabulary and the running design from the levels below it. Treat the "Prove it" line at the end of each level as an actual exercise if you have time; even sketching it in a sentence or two cements the level before you move to the next. Use this file as the shared script for a spoken conversation, ask questions as you go, or ask to be quizzed level by level.

The 10 Level Map.

Level 1, The Box and Arrow Mental Model.

Capability: You can draw the canonical shape of a server side product and trace a single request end to end without hand waving, naming what each box does and what data crosses each arrow.

Cluster: client, server, application server, database, load balancer, request, response, network, latency, single point of failure, redirect, URL shortener.

Teaching

Think of a restaurant on a Saturday night. The customer (the client) has a desire and no idea how the kitchen works, they just want a plate of food. The front door and host stand act like a load balancer: every arrival gets routed to an open table without the customer needing to know which server is free. The kitchen is the application server, the place actual work happens: logic, decisions, transformation of raw ingredients into a dish. The pantry is the database, the long term, authoritative store that the kitchen consults and updates but that never talks to the customer directly. Every path between stations, host stand to kitchen, kitchen to pantry, is the network, and every arrow on a system diagram carries measurable latency.

Four facts fall out of this picture, and they are the foundation of the guide. The kitchen doesn't store food permanently, it borrows from the pantry, uses it, and the pantry stays authoritative. The host stand doesn't cook, it routes; mixing that job with cooking creates chaos. If the pantry burns down, the whole restaurant stops serving even if the kitchen is fine, the pantry is a single point of failure. And you can add a second kitchen without rebuilding the front door or the pantry, you scale one box without touching the others.

Each box owns exactly one job. The client expresses intent and renders responses; it holds no business logic and no authoritative data, and it is adversarial and unreliable by default, it can send you anything, close mid request, or run many copies of itself simultaneously. The application server runs your code, validating input, computing an answer, reading and writing data, but should be stateless: it holds nothing in local memory between requests so any copy of it can serve any request, which is what makes horizontal scaling possible later. The database is where data survives a crash; it answers "what is the current state of the world." The load balancer sits in front of your application tier, spreads requests across healthy instances, and lets you add or remove servers without touching a single client, it earns its place even with one server behind it, because it lets you add a second later without breaking anything.

The arrows are the network, and every arrow silently costs you three things: latency (the time for a byte to cross, a same datacenter round trip might be a millisecond, a cross continent one tens to hundreds of milliseconds, and latency never improves with more bandwidth, only with less distance or fewer hops), bandwidth (rarely the bottleneck for small JSON APIs, often the bottleneck for video or bulk data), and failure (any arrow can break at any time, a diagram that assumes every arrow always works is a diagram of a system that's never been in production).

Trace a request and its response end to end for the URL shortener's two operations. Shortening: client sends the long URL to the load balancer, which forwards it to an app server; the app server validates the URL, generates a short code, and issues a write to the database; the database durably stores the mapping and confirms; the app server returns the short URL through the load balancer back to the client. Following a short code: client requests the short path; the app server looks up the code with a database read; the database returns the long URL; the app server responds with an HTTP redirect (a 3xx status with a Location header), the server never fetches the destination itself; the client fires a brand new request to that address, outside the system's concern.

The redirect path in full: every hop is a network arrow with latency and a failure mode, and the response retraces them all.

The reason you draw boxes at all is architectural: putting two things in the same box says they scale, fail, and deploy together; separate boxes say they can do all three independently. That's why splitting a monolith into an app tier and a data tier matters, you can scale the bottleneck without touching what isn't. Every system, however large, is boxes with jobs and arrows with costs, a big system is just more boxes and more careful management of what fails.

A five step workflow to run every time: name the actors, name the core operations (two or three, for the shortener, "shorten" and "follow"), draw the minimal boxes (nothing you can't justify with a one verb job description), draw arrows per operation, then walk one request aloud naming the work and data on every hop. If you can't say what crosses a given arrow, you don't understand the design yet.

Common traps: adding a box you can't explain with a crisp verb (a "cache" or "queue" you can't justify is decoration, not design); letting the load balancer creep into business logic (it routes and health checks, never reasons about your domain); forgetting the database is a real machine across a real network (every DB call has latency and can fail); treating arrows as free (count them, each is a latency cost and a failure point); designing boxes before naming operations (operations dictate data flows, data flows dictate boxes); and omitting the response path (a response can get stuck just like a request can).

Prove it: Draw the single server URL shortener as boxes and arrows, then write a numbered walkthrough of both operations, "shorten this URL" and "follow this short code", naming, for each step, which box does the work and what data crosses each arrow.

Level 2, Requirements and the Back of Envelope.

Capability: You can take a vague prompt, scope it into functional and non functional requirements plus explicit non goals, name the 2 3 non functional targets that actually drive the design, and derive QPS, storage, and read:write ratio through defensible arithmetic.

Cluster: functional requirement, non functional requirement (NFR), scope, non goal, back of envelope estimation, daily active users (DAU), QPS, peak load, read:write ratio, storage estimate, powers of two, latency numbers, capacity planning, assumption.

Teaching

Designing before scoping is like a contractor pouring a foundation before measuring the lot or asking how many people will live in the house, you end up with a three story mansion for a family of two on a forty foot lot. The fix takes ten minutes and it's arithmetic on stated assumptions: count users, multiply by actions, divide by seconds, and you have order of magnitude numbers that every later architectural decision either responds to or ignores at its peril.

Start with the functional requirements, the verbs, what the system does: shorten a URL, redirect on visit, maybe return a click count. These are checkable by clicking a button. Then the non functional requirements (NFRs), the adjectives, how well it does it: latency, availability, durability, throughput, consistency. These are checkable only under load or by reasoning about architecture, and they must be quantified, "fast" is useless, "p99 redirect latency under 50ms" is designable. Of the dozens of possible NFRs, only 2 3 ever actually drive a design. For the shortener: redirect latency (a two second redirect breaks the experience), availability (a dead shortener breaks every link pointing at it), and read scalability (because, as the math below shows, reads dwarf writes). Strong consistency is notably not on that list, a shortened URL that takes two seconds to propagate is fine, and knowing that opens design options (eventual consistency, geo replication) that would otherwise feel unsafe to reach for.

Scope and non goals are half the deliverable, not an afterthought. Naming what's out, custom aliases, link expiry, analytics dashboards, malicious URL detection, multi region routing, licenses you to build a simple system without guilt, and signals a conscious choice rather than a forgotten feature.

The estimation chain, worked concretely: anchor to DAU with a stated source (100 million DAU, 0.1% create a link per day becomes 100,000 writes/day). Derive write QPS by dividing by seconds/day (round 86,400 to 100,000 for mental math: 1 write/sec, trivially low). Establish the read:write ratio by estimating clicks per link (100,000 links no 100 clicks each = 10,000,000 redirects/day becomes 100:1 read:write). This single ratio shapes everything downstream: it's the reason you'll cache the read path (Level 5), replicate for read scale (Level 6), and pick a store built for point lookups (Level 3). Derive average and peak load (peak is typically 2 5x average, call it 350 reads/sec here, still modest). Estimate storage from bytes per record times records times retention (a 500 byte record no 100,000/day no 5 years ≈ 90 GB, trivially small, no distributed storage needed). Finally, sanity check the order of magnitude, do these numbers feel plausible, or did an assumption produce something absurd?
Common misconception: back of envelope numbers need to be accurate. They need to be order of magnitude right, the point is finding the regime (one machine or a hundred? gigabytes or petabytes?). A 2x error changes nothing downstream; a 1000x error changes everything, and only the latter is worth catching.

Two mental tools make this fast. Powers of two: 2 10≈1K, 2 20≈1M, 2 30≈1B, 2 40≈1T, lets you juggle bytes and counts without a calculator. Latency numbers: L1 cache in nanoseconds, RAM in tens to hundreds of nanoseconds, SSD reads in tens of microseconds, same datacenter network round trip around half a millisecond, cross continent tens to hundreds of milliseconds. These exist to catch designs wrong by a factor of a thousand, if answering one request needs a hundred sequential 1ms network calls, you've built a 100ms minimum system before doing any real work.

Common traps: drawing architecture before writing a single number (no box gets drawn until a QPS or storage figure justifies it); optimizing an NFR nobody actually named (if you can't state the user consequence of getting it wrong, drop it); precision theater (arguing over 247 vs 312 bytes per record when your DAU assumption is off by 2x anyway); forgetting to derive the read:write ratio at all (this asymmetry is the primary driver behind caches, replicas, and CDNs, skip it and you under invest in reads); letting scope creep in without written non goals; and writing NFRs with no units ("the system should be fast" is not designable, "p99 under 50ms" is).

Prove it: Write a one page requirements and estimates sheet for the URL shortener: in scope operations, out of scope non goals, the two or three driving non functional targets, and a back of envelope calculation deriving writes/day, peak read QPS, the read:write ratio, and 5 year storage, each number with the assumption it rests on.

Level 3, Picking the Store and Modeling the Data.

Capability: You choose a datastore on the merits of the access pattern, not familiarity, and you model a schema around the single dominant query.

Cluster: access pattern, relational database, key value store, document store, NoSQL, schema, primary key, transaction, join, normalization, collision, ID generation.

Teaching

Picture two filing systems: a library card catalog with cross referenced drawers for every subject, author, and keyword, powerful, but every new document costs painstaking upkeep, versus a theater coat check, where a numbered ticket takes you straight to the coat in three seconds flat, but you can only ever look things up by that one number. Relational databases are the card catalog; key value and document stores are the coat check. The temptation is always to build the card catalog because it feels more capable, but capability you don't exercise is complexity you pay for daily.

Relational fits when three things are true: data has genuine relationships you need to traverse (a join lets you combine tables at query time to answer questions you didn't fully anticipate at schema design time); you need transactions, atomic all or nothing multi write guarantees (a bank transfer is the textbook case, enforced via ACID); or your queries are varied and not fully known upfront (an admin dashboard that slices data differently depending on what's clicked). The cost: schema rigidity, join overhead at query time, and difficulty scaling writes horizontally without giving up transactional guarantees.

Key value and document stores fit when there's high volume lookup by a known key with no query planning overhead needed; a single stable access path (a session store is always looked up by session ID, never by anything else); and flexible or heterogeneous schema (different records can have genuinely different shapes without migration pain). The cost: any query beyond the primary key falls entirely on you, a secondary lookup structure, denormalization, or an accepted full scan.

The single most important habit at this level: before naming a technology, write one sentence, "Given, retrieve." That's your access pattern. For the shortener: "Given a short code, retrieve the long URL." Then check whether your proposed model answers that sentence in one direct lookup, with no join, no secondary scan, no in app assembly. If yes, the model serves the pattern. If no, you're fighting it, and every request pays a compound cost. The dominant pattern is the one on the critical, high volume, user facing path, secondary patterns (admin queries, analytics) can tolerate slower paths.

The store falls out of the access pattern sentence, and every branch's cost is named before a technology is.
Common misconception: "NoSQL scales, SQL doesn't." Relational databases scale enormously far with replicas and partitioning, and a key value store still pays full price for every query that isn't by the key. The choice is access pattern fit, not a scalability tier list.

For the shortener, the model is: short code (the key, 6 8 chars, unique), long url (the value), plus owner id, created at, click count. As a relational table, short code is the primary key and the hot query is a single indexed lookup, no joins. As a key value store, the key is literally the short code and the value is a serialized blob. Either is defensible at this scale, the point is articulating the reasoning and naming what secondary queries you're trading away ("all links by user X" needs a secondary index if relational, a separate lookup structure if key value).

The sub problem hiding under every "just add an ID" step is ID generation, and it previews a theme that recurs for the rest of the guide: coordination vs. collision risk vs. predictability. A global counter guarantees uniqueness with zero collision risk but becomes a coordination bottleneck under concurrency (every write serializes through it, mitigated by pre allocating ranges, at the cost of complexity and some wasted codes). Hashing the long URL needs no coordination but risks collisions on the hash prefix and reveals that the same input always produces the same output (sometimes a feature, sometimes a privacy leak). A random code needs a uniqueness check before insert, the standard production answer is to pre generate a pool of random codes in batches, checked for uniqueness once at fill time rather than per request, eliminating hot path coordination entirely while keeping collision risk manageable.

Common traps: choosing the database you already know instead of the one the access pattern demands; modeling for the imagined query instead of the frequent one (indexing created at because you picture running reports, while the actual hot query, lookup by short code, pays for a scan); over normalizing a workload that's really just single entity lookups; deferring ID generation until a concurrency question exposes the gap; and treating "NoSQL" as license to skip modeling, schema less means the database doesn't enforce it, not that your application doesn't need one; your app code becomes the schema enforcer.

Prove it: Produce the data model for the URL shortener: the key/value or table design, the fields and types, the single dominant access pattern stated in one sentence, and a short comparison of two short code generation strategies naming what each one trades (coordination cost vs collision risk vs guessability).

Level 4, Indexing: Making the Hot Query Fast.

Capability: You identify the query a system runs constantly, make it fast with the one right index, and can state precisely what that index costs.

Cluster: index, full table scan, B tree, hash index, logarithmic vs. linear, primary key, secondary index, cardinality, query planner, write amplification, storage overhead.

Teaching

Think of a 900 page textbook. Finding every mention of "consistent hashing" by reading page 1 through 900 is a full table scan, O(n), cost grows linearly with size. Flipping to the back of book index and jumping straight to the four listed pages is an index lookup. Someone did real work to build that index, and it takes up real pages. A database index is the same trade, done automatically: build a separate sorted structure (typically a B tree) that maps key values to row locations, and every future lookup by that key jumps directly there instead of scanning everything.

Without an index, on a 10 million row table means checking every row in the worst case: O(n), hundreds of milliseconds to seconds. With a B tree index, the engine descends a balanced tree of depth roughly proportional to log(n), around 4 5 node reads to find a match among 10 million rows, and only 5 6 among 100 million. That's logarithmic vs. linear: a 100x increase in data adds only 7 extra comparisons with a B tree, versus 100x more work with a scan. The practical effect: hundreds of milliseconds becomes single digit milliseconds, often sub millisecond in memory. A hash index gives O(1) average case equality lookups but destroys key order, so it can't do range queries or sorting, which is why B trees are the default for general purpose indexes.

Every table's primary key is automatically indexed, and in most engines it's the clustered index, rows are physically stored in that order, so a primary key lookup is as fast as it gets. A secondary index, anything beyond the primary key, is non clustered: its leaves hold the key plus the primary key, so satisfying a query typically means two lookups (index, then table) unless the query only needs columns already present in the index itself (a covering index, which needs zero extra lookups).

No index is free. Write amplification: every insert/update/delete must update every index touching the changed columns, ten indexes means up to ten times the write work per row change. Storage overhead: an index occupies real disk (or RAM) proportional to row count and key size. An unused index is pure cost with zero benefit, a common, quietly expensive form of technical debt.
Common misconception: more indexes make the database faster. Each index speeds only the queries that match it, and taxes every write to the table. An index nothing queries is a pure loss you keep paying on every insert.

The discipline: index the dominant access pattern; decline the rest until they become dominant. For the shortener, that's short code, the redirect runs millions of times a day. An admin "recent links" query sorted by created at running a few hundred times a day for admins only does not earn a permanent write cost tax on every insert; you decline that index and revisit only if the dashboard becomes a high QPS customer facing feature. Cardinality, the number of distinct values a column holds, matters here too: a boolean or three value enum rarely benefits from a standalone index, because following a million pointers to fetch half the table is slower than just scanning it; the query planner knows this and will ignore a low cardinality index even if you build one.

Common traps: indexing everything reactively (treat each index as a resource allocation, name the query it serves, or schedule it for removal); indexing a low cardinality column and being confused when the planner ignores it; forgetting indexes slow writes (know your read:write ratio first, the shortener's index is nearly free because writes are rare; the same index on a million events per second ingestion table is a real problem); assuming the primary key index covers everything (it only accelerates lookups on that one column); never auditing for unused indexes (most engines track scan counts, check quarterly); and expecting an index to help a query that wraps the column in a function like, a plain index on email cannot match that predicate; you need a functional index or a normalized stored form.

Prove it: Take the shortener's hot query and write the before/after: the slow full scan version, the index that fixes it, a plain English explanation of why the lookup goes from linear to logarithmic, and an honest statement of the index's cost in write latency and storage, plus one candidate index you'd decline to add and why.

Level 5, Caching: Buying Latency With Staleness.

Capability: You place a cache correctly, choose the right pattern for the read/write mix, and can name precisely what staleness you've accepted in exchange for speed.

Cluster: cache, cache hit, cache miss, cache aside, read through, write through, write behind, TTL, eviction, LRU, invalidation, staleness, cache stampede, hot key.

Teaching

Picture a basement pantry (the database) that holds everything, and a countertop spice rack (the cache) holding the twelve spices used every single day. Reaching for cumin on the counter takes one second; jogging to the basement takes ten. The counter can go stale (you refill the jar but forget to update the label, an invalidation miss), it has limited space (an eviction problem), and if five cooks reach for the same empty jar at once, they all sprint to the basement simultaneously, a stampede.

Caching works because real traffic follows a power law skew: a small fraction of keys absorb the overwhelming majority of reads (the ten viral links today account for half your redirect traffic). Because the hot key fraction is small, you don't need infinite memory, you need a cache sized to the hot working set. The latency payoff is dramatic: an in process cache hit might take microseconds, a networked cache like Redis a single digit millisecond, versus 5 20ms for a warm database read and tens to hundreds of milliseconds for a cold one.

Four placement patterns, each with a personality. Cache aside (the default): the application checks the cache, falls back to the database on a cache miss, and populates the cache itself. Pragmatic and explicit, cold data never occupies memory, but the first request after an eviction or deploy pays full database cost, and many simultaneous misses can stampede the backend. Read through moves population responsibility into the cache layer itself, so the app only ever talks to the cache, conceptually tidier, requires library/proxy support. Write through writes synchronously to both cache and database on every write, freshest, but doubles write latency; use it when reads on recently written data are frequent and you can't tolerate even the brief cache aside staleness. Write behind acknowledges the write once the cache is updated and flushes to the database asynchronously, lowest write latency and load, but risks losing data if the cache node crashes before flushing; appropriate for tolerant use cases like view counters, never for anything financial. For the shortener, heavily read skewed, writes rare, mappings immutable, cache aside is the natural default.

What to cache: hot, expensive to fetch, read heavy data (a URL mapping, a user profile, a product page). What not to: write heavy or consistency critical data (account balances, one second of staleness can let a user overspend), user specific low traffic data (shopping carts, no hot key skew to exploit), and write only data (audit logs). Also watch granularity: caching a whole rendered page means any single field change invalidates the whole page; caching individual records means each write invalidates exactly one entry.

Invalidation is the hardest problem in caching, famously one of the two hard things in computer science. Two strategies dominate: TTL (time to live), simplest, no coordination needed, but accepts staleness up to the TTL window; fine for immutable data, wrong for a bank balance. Explicit invalidation on write, the writer deletes (not updates, deleting avoids a race where an old value overwrites a fresh one) the affected cache entry so the next read repopulates from the authoritative source; the challenge at scale is that one write can fan out to many denormalized cache entries. Separately, the cache stampede (dog pile / thundering herd) happens when a popular entry expires and many simultaneous requests all miss and race to the database at once; mitigations include TTL jitter (randomize expiry so entries don't all die together), probabilistic early refresh, or a lock on first population for extremely hot keys.

Eviction policies decide what gets removed when the cache is full. LRU (least recently used) evicts what hasn't been touched recently, works well for typical hot key skew, the sensible default. LFU tracks access counts and rewards consistent popularity but is slower to adapt when traffic shifts. FIFO and random eviction exist but are rarely the right production choice (random performs surprisingly well precisely because hot key skew makes cold victims statistically likely).
Common misconception: a cache makes the system faster, full stop. A cache makes hits faster; every miss still pays full database cost plus a wasted cache check, and a cache with no database fallback isn't a cache, it's an unreliable source of truth whose restart is an outage.

The spine of this level: staleness is the price of the ticket. For an immutable URL mapping, staleness is essentially free, a cached value is always correct because the source never changes, so a TTL of a day or week costs nothing in user experience. For an account balance, even one second is dangerous, the right answer there is often to not cache write decision critical values at all. How stale is tolerable is a product decision, never a technology default, your job is to make that decision explicit and documented.

Common traps: caching write heavy data where invalidation churn outpaces the hit rate; treating invalidation as an afterthought until users report ghost data; running a cache with no eviction policy or memory cap until the process swings into swap and collapses; ignoring stampede risk on your hottest keys; treating the cache as a source of truth with no database fallback (a cold cache should never be a production incident); and caching at the wrong granularity.

Prove it: Add a cache to the shortener's read path: pick the pattern (and justify it from the read/write mix), state what you cache and what you deliberately don't, choose a TTL and eviction policy, describe the invalidation story, and write the one sentence tradeoff naming exactly what staleness you've accepted and why it's tolerable here.

Level 6, Replication and the Consistency Bill.

Capability: You add replicas for read scale and survival, understand exactly what bill that incurs, and can place a system honestly on the strong to eventual consistency spectrum with a product grounded defense.

Cluster: replication, leader/primary, follower/replica, multi leader, leaderless, replication lag, read your writes, monotonic reads, strong consistency, eventual consistency, CAP theorem, PACELC, failover, high availability (HA).

Teaching

A head chef keeps the one master recipe binder; twelve line cooks each work from a photocopy so a hundred covers an hour can be served in parallel instead of one. When the chef edits the vinaigrette recipe, a runner has to physically carry the update to each station, until it arrives, a cook plating from an old copy serves the wrong dish. That gap is replication lag, and it's the bill you pay for replication's two benefits: read scale (spread reads across many copies instead of one bottlenecked machine) and survival/high availability (a dead primary doesn't kill the system if a follower can be promoted).

Three topologies. Leader follower (single primary): one machine accepts all writes and streams a replication log to followers, which serve reads. Simple, conflict free by construction, the default for most relational and managed databases, the cost is that the leader is your write throughput ceiling and needs a failover process when it dies. Multi leader: two or more machines accept writes, typically for low latency geo distributed writes, the cost is write conflicts requiring resolution (last write wins by timestamp is lossy and vulnerable to clock skew; application level merge is expensive; CRDTs work for specific mergeable data shapes). Leaderless: no designated writer, clients write to and read from a quorum of replicas (W + R total replicas), trading coordination for raw availability; the client bears more logic.

Replication lag is normally milliseconds but can grow to seconds under load, cross region replication, or a follower catching up after restart. The signature bug is the read your writes failure: a user posts, the write succeeds on the leader, but the next page load routes to a lagging follower, the post appears to vanish, and users post again (duplicates) or assume the app is broken. A related bug is a monotonic reads violation: two refreshes hit followers with different lag and data appears to move backward in time.

The fixes are targeted, not blunt. Read your writes consistency: route a user's reads to the leader (or a replica confirmed past their write's position) for a short window after they write. Monotonic reads: pin a session's reads to the same follower throughout, so time never appears to reverse even if the data is stale. Synchronous replication for critical writes: make specific writes wait for at least one follower's acknowledgment before returning success, appropriate for payment confirmations and password resets, at the cost of higher write latency. None of these require abandoning replicas wholesale, you pay the freshness bill only on the specific paths that need it.

The CAP theorem: when a network partition occurs, a distributed system must choose between Consistency (every read sees the latest write) and Availability (every request gets a non error response), it cannot guarantee both. The useful framing: it's a decision about behavior at partition time, not a static label you slap on a system once.
Common misconception: CAP means "pick two of three." Partition tolerance isn't optional, real networks partition whether you like it or not. The only real choice is what you do during a partition: refuse some requests (consistency) or serve possibly stale answers (availability). Most consumer products default to availability (a slightly stale feed is fine); most financial and medical systems default to consistency (wrong data is worse than no data). PACELC extends this to normal operation: even absent a partition, there's a standing latency versus consistency dial, guaranteeing every read reflects the latest write requires coordination (routing to the leader or a synchronous quorum), which costs latency; low latency requires accepting reads that might lag.

The strong to eventual spectrum is a product decision, not a database default. Strong consistency means every read reflects the most recent write, achieved via leader reads or synchronous quorums, at a latency cost. Eventual consistency means replicas converge if writes stop, but may diverge during active writes, cheapest in latency, weakest in guarantee. Between the poles sit named intermediate points, read your writes, monotonic reads, bounded staleness, each mapping to an observable user experience. Your job is to place each read path honestly on this spectrum and defend the placement from what the product can actually tolerate, not from what feels safest to claim.

Common traps: assuming followers are instantly current and getting bug reports that look like data loss (audit every read after write flow and apply targeted routing); adopting multi leader without a real conflict resolution plan; treating CAP as one time trivia ("we chose AP") instead of a per path operational decision that should be revisited when a partition actually happens; ignoring PACELC's normal operation latency cost of "choosing consistency" (150ms leader round trips add up); and promising strong consistency you can't operationally deliver under load, which degrades silently until an incident exposes it.

Prove it: Add replication to the running design: choose a topology and justify it, draw the write and read paths, describe a concrete user visible bug that replication lag would cause and the specific fix you'd apply, and place the system on the strong to eventual consistency spectrum with a one line defense rooted in the product's real tolerance.

Level 7, Partitioning, Sharding, and the Keys That Decide Everything.

Capability: You split data across many machines once one node can no longer hold or serve it, treating the partition key as the single most consequential design decision, and you plan for hot keys and resharding from day one.

Cluster: partitioning, sharding, partition key, range partitioning, hash partitioning, consistent hashing, hot key, celebrity problem, cross shard query, distributed transaction, rebalancing, resharding, hot spot.

Teaching

A fulfillment company outgrows its single warehouse and opens regional ones, Philadelphia for the Northeast, Dallas for the South, Phoenix for the West. Before a single pallet moves, they need one rule for which region holds which product: that rule is the partition key. Pick it carelessly, say, by product category when 70% of sales are electronics, and one warehouse overflows while another gathers dust. Pick it well and you get near linear growth: add a warehouse, move a bounded slice, serve the same traffic across more hardware.

Sharding becomes necessary when vertical scaling and replication both run out of road: replication multiplies read capacity but every write still funnels through one leader, and a single leader eventually saturates (tens of thousands of writes/sec is a rough ceiling for a well tuned relational leader); separately, a table can outgrow what fits comfortably in memory, degrading every lookup regardless of replica count. Partitioning splits the data itself across independent nodes so writes distribute and no single machine holds everything.
Common misconception: replication and sharding solve the same problem. Replication puts a full copy on every node, read scale and survival. Sharding puts a different slice on each node, write scale and dataset size. Adding replicas does nothing for a write bottleneck or a table that no longer fits on one machine.

Every row lives on exactly one shard, chosen by the partition key, and that key controls four things at once: write distribution, read locality (queries filtering on the key hit one shard; queries that don't must scatter gather across all of them), join/transaction feasibility (rows on different shards can't be joined or transacted atomically without extra machinery), and resharding cost.

Range partitioning divides the key space into contiguous ranges (user IDs 1 25M on shard A, etc.), its virtue is efficient range scans, since a query for "everything in the last 24 hours" hits one shard. Its danger is hot spots: partitioning by timestamp means all current writes land on the shard holding "now," making it the system's bottleneck while shards holding old data sit idle. Hash partitioning applies a hash function to the key and distributes evenly regardless of key skew, but naive modulo hashing  means changing the shard count reshuffles nearly every row, since and disagree almost everywhere. Consistent hashing solves that: arrange hash values on a ring, assign nodes to arcs, and adding or removing a node moves only the data on the adjacent arc, roughly 1/N of the dataset, at the cost of implementation complexity (virtual nodes are typically needed to smooth out uneven arc sizes).

Even a perfectly uniform hash doesn't save you from the hot key / celebrity problem: one entity (a viral post, a celebrity account) can receive so disproportionate a share of traffic that its shard becomes a bottleneck no matter how even the scheme looks on paper. Mitigations: split the hot key by appending a suffix and scattering its data across N sub shards; cache the hot partition so most reads never reach the shard; replicate the hot shard specifically; or detect and route known hot keys through dedicated handling. Plan for this before you're paged, it is not premature optimization.

The bill sharding imposes: cross shard queries (anything not filtered on the partition key becomes scatter gather across every shard, a system with 16 shards running a 100 QPS scatter gather query is really running 1600 internal queries); cross shard joins (the database engine can't see across shards, you either join in application code or denormalize, and neither is free); and distributed transactions (a transaction spanning shards needs two phase commit or a similar protocol, slow, brittle, and best avoided by designing data boundaries so atomic operations land on one shard; when unavoidable, sagas, the outbox pattern, or accepted eventual consistency are the usual escapes).

Resharding is not optional to plan for, you will eventually choose the wrong key or shard count. Principles: use more logical shards than physical nodes so growth means moving logical shards rather than recomputing every row's assignment; use a double write migration (write to both old and new layouts while a background job migrates existing data, then cut over reads once verified) to avoid a maintenance window; monitor shard hotness continuously (write rate, read rate, storage, latency per shard) so drift is caught before it becomes an incident; and actually test the resharding runbook on staging before you need it live.

Common traps: choosing a key that looks uniform on the whiteboard but correlates with real usage, producing a hot shard within weeks; naive modulo hashing that forces a full data reshuffle on every growth event; ignoring celebrity keys until they cause an incident; assuming cross shard joins will "just work" in production the way they did against a single dev database; having no resharding plan so resharding never actually happens even when everyone agrees it's overdue; and treating distributed transactions as a solved problem rather than a last resort.

Prove it: Design the shard scheme for the product as it grows: pick the partition key and strategy and justify the choice, identify the hot key/celebrity risk and a concrete mitigation, name one query or transaction that sharding makes hard and how you'd cope, and sketch the resharding plan you'd run when a shard runs too hot.

Level 8, Decoupling With Queues, and the CDN/Load Balancer Edge.

Capability: You take non essential work off the request path with a queue, understand exactly what delivery guarantee you're accepting and what it costs, and you build the front door, CDN, load balancer, and a genuinely stateless app tier.

Cluster: message queue, log, producer, consumer, asynchronous processing, at most once, at least once, effectively once, idempotency, dedup key, outbox pattern, ordering, backlog, CDN, edge, origin, load balancer, round robin, least connections, stateless, session store, horizontal scaling.

Teaching

A busy restaurant kitchen doesn't have the waiter stand at the pass waiting for each dish before taking the next order, the waiter clips a ticket to the rail and walks away immediately; cooks pull tickets at whatever pace they can sustain. That rail is your message queue: it decouples the producer (the waiter) from the consumer (the cooks) so neither has to move at the other's speed. This buys spike absorption (ten thousand messages arriving in ten seconds get processed at a steady rate rather than overwhelming a downstream service instantly), independent failure (a crashed consumer just means messages wait; the producer never notices), and independent scaling (add consumers when the backlog grows, without touching producers). Work that doesn't need to finish before the user gets a response, sending an email, generating a thumbnail, fanning a post out to followers, is the textbook candidate for asynchronous processing. A log is a close cousin that retains messages for a retention window rather than deleting on acknowledgment, letting multiple independent consumer groups replay the same stream.

Every queue makes a promise about failure called a delivery semantic. At most once: sent once, never retried, acceptable only when loss is cheap (low stakes telemetry). At least once: retained and retried until acknowledged, meaning a consumer may see the same message twice, the default choice for real work queues, and it shifts a burden onto you: the consumer must be idempotent. Effectively once: infrastructure guarantees exactly one effect, typically via transactional coordination, expensive, not universally available, don't assume it.
Common misconception: the queue will deliver each message exactly once. Real queues default to at least once: duplicates arrive on retries, redeploys, and consumer crashes. Idempotency isn't optional hardening, it's part of the design, or you ship duplicate charges and duplicate emails.

Idempotency means performing an operation once or many times produces the same result. Charging a card is not naturally idempotent; setting a status to "active" is. For non idempotent operations, use a dedup key, a stable identifier the producer attaches, which the consumer checks before doing the work ("have I seen this ID? if yes, skip"), or the outbox pattern, where the producer writes both its business change and the to be published message into the same database transaction, and a separate relay process publishes from that outbox and marks it sent. The outbox eliminates the class of bugs where a state change happens without its corresponding message, or vice versa, because writing to two separate systems (DB and queue) in two separate steps is never truly atomic.

Two failure modes are new once you add a queue. Ordering: most queues only guarantee order within a partition, not globally, if event B must follow event A for the same entity, route both by that entity's ID to the same partition, and accept the tradeoff of reduced parallelism (a single consumer per partition for strict order). Backlog growth: when a consumer falls behind a producer, the backlog rises, monitor it continuously as a first class health signal, because an unmonitored backlog can grow for hours before anyone notices work is silently getting later and later.

The CDN (content delivery network) caches content at geographically distributed edge nodes near users, so a request for a static asset never has to reach your origin server at all, cutting a 100ms cross continent round trip to 5ms and slashing origin load (with a side benefit of DDoS absorption, since volumetric attacks hit the edge, not you). What belongs on a CDN: static assets, videos, and any response identical for all users. What does not: personalized content, session specific data, write paths. The mechanism runs on cache control headers, get them wrong and you either expose your origin to full load or leak one user's cached response to another.

A load balancer sits in front of your application tier and picks a server per request using a named policy: round robin (simple, fair when requests cost about the same), least connections (routes to whichever server has the fewest active connections, better when request durations vary widely), or hashing (routes by a stable attribute like client IP, used for sticky sessions, which is usually a symptom of a design flaw rather than something you want). Health checks let the load balancer silently route around dead servers and add them back on recovery, which is what makes horizontal scaling, adding more machines rather than a bigger one, actually work operationally.

The quiet prerequisite underneath all of this is statelessness: an application server that holds no per request or per user data in local memory. If a user's session lives in one server's memory, that user must always route back to that exact server (sticky sessions), your horizontal scaling tier is an illusion. The fix is moving session data to a shared external session store (typically an in memory store like Redis) so any server can serve any request, any server can crash without anyone noticing, and ten more servers thrown at a spike are immediately useful.

Common traps: at least once delivery paired with a non idempotent consumer, producing duplicate charges or emails on every retry or deploy; an unmonitored backlog that silently balloons for hours; assuming ordering across partitions without paying the cost of routing by entity key; storing session state in server memory and then adding a second server behind a load balancer (this "works" locally and breaks mysteriously in staging); caching personalized content at the CDN (users see each other's data); and routing write paths through the CDN cache by accident.

Prove it: Extend the design with a queue and an edge tier: name one piece of work you'd move onto a queue and why, specify its delivery semantics and the idempotency/dedup scheme that makes at least once safe, then add a CDN (state what it serves) and a load balancer (name the policy), and explain how you made the application tier stateless so it can scale horizontally.

Level 9, Composing the Whole System Under Constraints.

Capability: You assemble every prior tool into one coherent design for a genuinely hard product, sequencing decisions so each is justified by a specific bottleneck, and you defend what you declined to add as rigorously as what you kept.

Cluster: high level design, fan out on write, fan out on read, hybrid fan out, timeline, celebrity problem (fan out context), geospatial index, geohash, quadtree, matching, concurrency, rate limiting, deduplication, bottleneck, capacity planning, hot path.

Teaching

An orchestra of accomplished players still produces noise without a conductor's score. That's the difference between advanced and expert system design: you already know every instrument from Levels 1 8; the expert skill is sequencing and restraint, adding each component only when a number demands it, and being equally rigorous about what you leave out.

The correct sequence: (1) requirements and estimates before any component is named, every component you add later must trace to a stated number ("I am adding this because number shows bottleneck "). (2) data model and store selection before touching scale, get the schema right for the dominant query first; a bad schema defeats any amount of caching layered on top later. (3) define the hot path, the sequence of operations for the single most frequent, most latency sensitive action (feed: "open app, see populated feed in a few hundred ms"; ride hailing: "request a ride, get matched in a few seconds"), and route everything orthogonal to it (analytics, notifications) through a queue so it can never block the hot path. (4) add scale out one move at a time, each justified by a named bottleneck, every addition (cache, replica, shard) is a debt of complexity and failure modes; it must earn its place. (5) deep dive the signature sub problem, the one genuinely hard, non generic piece. (6) list and defend what you declined to add, naming the bottleneck each declined component would address and the number showing you don't hit it yet.

The composed system: every box maps to a level of this ladder, and each earned its place from a named bottleneck, none is decoration.

The feed's fan out decision is the signature sub problem for a social feed. Fan out on write pushes a new post into every follower's pre computed timeline immediately, reads are a single fast fetch, but a user with ten million followers turns one post into ten million writes (the celebrity problem in this context), multiplying both write load and storage. Fan out on read stores the post once and assembles each user's feed at read time by querying everyone they follow, writes are cheap, but reads become expensive, especially for a user following thousands of accounts. Most real large scale systems land on a hybrid: fan out on write for ordinary accounts, fan out on read (merged live at read time) for accounts above a follower count threshold. This bounds write amplification while keeping the common case fast, at the cost of a small amount of read time merge complexity and a celebrity classification tier. Whichever you choose, name the staleness the pre computed path accepts and how deletions propagate.

Ride hailing's signature sub problem is geospatial matching under concurrency. A naive bounding box query doesn't scale because B trees are one dimensional. A geohash encodes coordinates into a string where nearby locations share a prefix, turning proximity search into a fast prefix lookup, you query the rider's cell plus its eight neighbors to catch boundary cases; the tradeoff is fixed cell size, meaning dense cities and sparse rural areas get the same granularity unless you subdivide hot cells. A quadtree recursively subdivides space so dense areas get small cells and sparse areas get large ones automatically, at the cost of being harder to update as drivers move and harder to partition across machines. Driver locations update every few seconds at high write throughput, and durability of any single ping doesn't matter (the next one arrives in seconds), an in memory store optimized for write throughput and read latency is the right choice.

The matching loop itself creates a concurrency problem: two riders can simultaneously see the same nearby driver as their top match. The standard fix is an optimistic compare and swap on the driver's status field ("set to claimed only if currently available"), no lock held during the search, conflict detected and resolved only at the claim write, with the loser retrying against the next candidate. Under heavy oversupply of riders relative to drivers, conflict rates rise and a lease based soft reservation reduces retry churn at a small latency cost.

Both hard products additionally need rate limiting (protecting the system from a single client hammering it, token bucket or sliding window, enforced at the edge) and deduplication (a dedup key on timeline entries so a retried fan out write doesn't show a post twice; a client generated idempotency key on ride requests so a retried tap doesn't create two trips).

The discipline that separates expert from advanced is naming, with the same rigor as anything you add, the components you chose not to add: "I am not sharding the posts table today because my write QPS estimate is well within a single primary's capacity; if it grows past threshold, I'd partition by user id with consistent hashing." That sentence, bottleneck, number, revisit condition, is the whole discipline in one line.

Common traps: adding a component you can't justify with " number shows bottleneck "; fan out on write with no celebrity exception, which lets one viral account saturate the write tier; geospatial matching with no concurrency control (or a lock so coarse it serializes every match attempt globally); skipping rate limiting because it feels uninteresting; local optimizations that fight globally (sharding a timeline store for write scale, then paying for it with an expensive cross shard read time merge that partially cancels the benefit); and treating declined components as an afterthought list rather than giving them the same bottleneck and number rigor as accepted ones.

Prove it: Produce a full high level design for one hard product (feed or ride hailing): the estimates, the data model, the hot path, and the scale out tier, and deep dive the signature sub problem (fan out strategy for the feed, geospatial matching for ride hailing), naming the tradeoff it makes and explicitly listing two components you chose not to add and why the load doesn't justify them.

Level 10, The Whiteboard Method and Defending the Design.

Capability: You run the entire design process as a repeatable, narrated discipline, driving the sequence yourself, stating tradeoffs as a reflex, adapting live to changed constraints, and defending every decision to a skeptical reviewer.

Cluster: whiteboard method, scope clarification, non goals, API contract, high level design, deep dive, assumption, rejected alternatives, bottleneck, tradeoff, over engineering, revisit condition, narration.

Teaching

Two architects get the same prompt. The first draws silently, boxes, a cache, a CDN, and freezes when someone asks "why consistent hashing here, and not Postgres?" The second doesn't draw yet: they ask what's in scope, do the arithmetic out loud, then put marker to board, and when the same question comes, the answer is already built into the story they told. The difference isn't knowledge; it's narration discipline: turning a private thought process into a shared, defensible map.

The method is a five phase sequence you drive, not wait to be invited through. Phase 1, scope clarification and non goals: pin what's in scope, what's explicitly not, and the 2 3 non functional requirements that will govern every later tradeoff; write the non goals on the board and refer back to them when scope creep questions arrive. Phase 2, estimates, spoken aloud: the goal is finding the regime (one machine or a hundred? gigabytes or petabytes?), not precision, round aggressively, use powers of two, say the math as you do it. Phase 3, API contract: two to four endpoints, their inputs and outputs, sketched before the internal design, so you and your listener agree on what the system does and every internal component can be traced back to a contract it serves. Phase 4, high level design: draw the coarse skeleton first (client, load balancer, app tier, primary store, cache if justified) and narrate one write path and one read path end to end before going deep on anything, skipping straight to the hard problem loses your audience. Phase 5, deep dive: pick the one or two components where the real engineering lives (fan out for a feed, geospatial matching for ride hailing) and explain not just the tool but why you reached for it, what alternative you rejected, and what it costs.

"Thinking out loud" specifically means narrating three things most people keep private. Assumptions: when you don't know a number, say so and state what you're assuming, a named assumption can be corrected; a hidden one becomes a silent bug in the design. Rejected alternatives: for every significant choice, name at least one thing you could have done instead and say why it loses here, this is the single biggest differentiator between a solid and an outstanding design session, because it proves the choice was deliberate. Confidence levels: say which parts you're certain of and which are guesses, false certainty everywhere is a junior mistake, and so is hedging everywhere; knowing which decisions are load bearing versus revisable is the senior skill.

The running cost commentary is the guide's spine made into a live habit: every scaling move gets both sides stated as a reflex, in the same breath, "adding a Redis cache aside layer buys sub millisecond reads and cuts primary load 90%, and costs us up to TTL length staleness on link metadata, which is fine because destinations are immutable." That fifteen second sentence builds trust because it ties the decision back to the specific access pattern and the non functional requirements from Phase 1.

A strong reviewer will change a constraint mid session, "now read after write consistency is required for everyone," or "scope just grew ten times." The discipline is to return to Phase 1 aloud and trace the impact through the architecture component by component: "that invalidates cache aside as described, because a write followed by a stale cache read breaks the guarantee, I'd either write through on the rare mutation path, or route reads immediately after a write to the primary using a token." You're demonstrating live impact analysis, not memorized design recall, the specific answer matters less than showing you can trace the chain.

Every design at a given scale has one bottleneck, the component that fails first. Naming it proactively, with a metric and a threshold, is the mark of production experience: "the database write path is what I'd watch, at current volume it's fine, but a tenfold viral spike would build replication lag, so I'd instrument lag from day one and have a write sharding playbook ready if it sustains above five seconds during peak." That's a complete statement: component, metric, threshold, escalation plan.

The hardest judgment of all is knowing when the simple design is already correct and refusing to over engineer it. A system doing five hundred QPS with a three person team and a six week deadline needs Postgres, a small cache, and two or three app servers behind a load balancer, not Kafka, not consistent hashing, not multi region active active. Explicitly declining a component you know how to build is as much a signal of mastery as correctly building one you need.

Common traps: letting a component appear on the board with no spoken reason (nothing goes up until you've said what it solves and what it costs); waiting to be prompted between phases instead of driving them yourself; over building the simple case because you know the advanced tools and feel the pull to use them; freezing or hand waving when a constraint changes mid session instead of tracing the impact live; defending a choice by authority ("this is what Netflix uses") instead of by tradeoff rooted in your own estimates; and only naming the bottleneck when directly asked instead of volunteering it as a standard closing move.

Prove it: Run the full method end to end on a fresh prompt of your choice and capture it as a whiteboard dossier: the clarifying questions and non goals, the estimates, the API sketch, the high level diagram, the one deep dive, and, threaded through every scaling decision, an explicit "this buys X by surrendering Y" line, closing with a short written defense you could deliver to a skeptical principal engineer including the one bottleneck you'd watch and the condition that would make you redesign.

Glossary.

Access pattern: The shape of the queries an application runs most, reads vs. writes, point lookups vs. range scans. Drives store and index choice before anything else.

API contract: The explicit agreement between caller and service, endpoints, inputs, outputs, errors, that lets both sides evolve independently.

Application server: The stateless process running business logic, auth, validation, computation, DB calls, behind a load balancer.

Assumption: A stated premise treated as true because it can't be verified in the time available; naming it lets others challenge it.

Asynchronous processing: Work handed off to complete later rather than blocking the caller, e.g. transcoding after an upload acknowledgment.

At least once / at most once / effectively once: Delivery guarantees for a queue, respectively: may duplicate but never loses; may lose but never duplicates; guarantees exactly one effect (expensive, rare).

Back of envelope estimation: Rapid order of magnitude arithmetic converting a vague prompt into QPS, storage, and bandwidth figures, meant to catch thousand x errors, not achieve precision.

Backlog: Messages produced but not yet consumed; sustained growth means consumers are falling behind producers.

Bottleneck: The single component whose throughput limits the whole system at a given load; relieving it reveals the next one.

B tree: The balanced sorted tree structure behind most general purpose indexes; O(log n) lookup and range scan support, at the cost of write overhead on every mutation.

Cache / cache aside / read through / write through / write behind: A fast copy of hot data in front of a slow store. Cache aside: app checks cache, falls back to DB on miss, populates cache. Read through: cache layer fetches on miss transparently. Write through: every write hits cache and DB synchronously. Write behind: writes ack immediately, DB flush happens async (risk: data loss on crash).

Cache stampede: Many simultaneous requests missing a just expired popular key and hammering the database at once; mitigated with TTL jitter or single flight locks.

Cardinality: Number of distinct values a column holds; high cardinality columns make good index candidates, low cardinality ones usually don't.

CAP theorem: During a network partition, a distributed system must choose Consistency or Availability, not both.

CDN: Geographically distributed edge servers caching static/cacheable content near users, reducing latency and origin load.

Celebrity problem: A hot key scenario where one very popular entity overloads the shard or fan out path holding its data.

Client: The party initiating a request, untrusted, unreliable, multi instance by default.

Collision: Two independently generated IDs turning out identical; ID schemes must make this astronomically unlikely.

Consistent hashing: Ring based partitioning where adding/removing a node moves only a bounded fraction ( 1/N) of keys, unlike naive modulo hashing.

Cross shard query / distributed transaction: A query or transaction needing data on more than one shard, slow, complex, best minimized by partition key choice.

Daily active users (DAU): Foundational input for load estimation, multiply by actions per user to get first pass QPS.

Dedup key / deduplication: A stable identifier a consumer checks to recognize and skip a duplicate message, required for idempotency under at least once delivery.

Eviction / LRU: Removing cache entries to free space when full; LRU evicts the least recently used entry, the sensible default for hot key skewed workloads.

Fan out on write / fan out on read / hybrid fan out: Feed delivery strategies, push at write time (fast reads, expensive celebrity writes); assemble at read time (cheap writes, expensive reads); or route by follower count to get both.

Full table scan: Reading every row to find matches, O(n), a sign an index is missing on the hot query.

Functional / non functional requirement: What a system does (functional) vs. how well it does it, latency, availability, throughput (non functional). Only 2 3 NFRs ever actually drive a design.

Geohash / quadtree: Spatial index structures, a string encoding where nearby points share a prefix (geohash), or a tree that recursively subdivides space by density (quadtree), both used for proximity queries.

High availability (HA) / failover: Continuing to serve despite component failure, typically via redundancy and automatic promotion of a standby.

Horizontal / vertical scaling: Adding more machines (horizontal, suits stateless tiers) vs. making one machine bigger (vertical, simple but hits a ceiling and stays a single point of failure).

Hot key / hot spot: A key or shard receiving disproportionate traffic, becoming a bottleneck while peers idle.

Idempotency: An operation producing the same result whether run once or many times, required for safe retries under at least once delivery.

Index / primary key / secondary index: A sorted side structure speeding lookups. The primary key is automatically indexed and usually clustered (physical row order); a secondary index needs an extra lookup unless it's covering.

Latency / latency numbers: Time for one request to travel and return; a rough mental table (L1 cache, RAM, SSD, network round trip) that catches implausible designs early.

Leader/follower, multi leader, leaderless: Replication topologies, single writer with read replicas; multiple writers needing conflict resolution; no designated writer, quorum based.

Load balancer / round robin / least connections: Distributes requests across a stateless app server pool using a named policy; enables horizontal scaling and automatic health based routing.

Message queue / log / producer / consumer: A durable buffer decoupling producers from consumers in time and pace; a log additionally retains messages for replay by multiple consumer groups.

Monotonic reads: Guarantee that a client never sees older data on a later read than an earlier one within a session.

NoSQL / key value store / document store: Non relational stores optimized for lookup by key at scale, trading query flexibility for horizontal scalability and schema flexibility.

Non goal: An explicit statement of what's out of scope, preventing creep and licensing simplifying assumptions.

Ordering: Guarantee about message sequence; usually only per partition, not global, and requires routing by entity key to achieve.

Outbox pattern: Writing a business change and its to be published event in one DB transaction, with a separate relay publishing reliably, avoids dual write inconsistency.

PACELC: Extends CAP, during a Partition choose Availability or Consistency; Else (normal operation) choose Latency or Consistency.

Partition key / partitioning / sharding: The field deciding which shard a row lives on, the single most consequential decision in a sharded system, controlling load distribution, routing, and resharding cost.

QPS: Requests per second, the primary sizing unit for compute capacity.

Range / hash partitioning: Contiguous key ranges per shard (good for scans, risks hot spots) vs. hashed keys per shard (even distribution, painful naive resharding).

Rate limiting: Capping requests per client per window to protect services from abuse or overload.

Read:write ratio: Proportion of reads to writes; a high ratio (common in consumer apps) drives caching and read replica investment.

Read your writes: Guarantee that a user sees their own just completed write on their next read.

Rebalancing / resharding: Redistributing data after adding/removing capacity; resharding is the more disruptive form, changing the topology itself.

Redirect: An HTTP 3xx response telling a client to fetch a different URL; the origin server's job ends once it returns the redirect.

Replication / replication lag: Copying data across machines for read scale and survival; lag is the delay before a follower reflects a leader's write.

Revisit condition: A pre agreed threshold ("revisit sharding at 50k write QPS") that should trigger re evaluating a decision.

Scope: The bounded set of features and behaviors a design targets.

Session store / stateless: A shared external store holding session data so application servers hold no per user memory state, making them interchangeable behind a load balancer.

Single point of failure (SPOF): A component whose failure takes down the whole system.

Staleness: The degree to which cached or replicated data lags the authoritative source; every cache or replication decision implicitly accepts some maximum.

Storage estimate: Bytes per entity times entity count times retention, used to size infrastructure.

Strong consistency / eventual consistency: Every read reflects the latest write (requires coordination, costs latency) vs. replicas converge only if writes stop (cheapest, weakest).

Tradeoff: The explicit acknowledgment that gaining one property costs another, the throughline of the entire guide: name what a scaling move buys and what it surrenders, every time.

TTL: A duration after which a cache entry (or similar) is considered stale and eligible for eviction or refresh, the simplest invalidation mechanism.

Write amplification: The multiplier on write cost from maintaining indexes and replicas, N indexes means up to N times the write work per row change.

TL;DR.
Every scaling move buys throughput by surrendering consistency, simplicity, or cost, name which, out loud, every time.
Boxes own one job each; arrows are a real network with latency and failure. Trace one request end to end before calling a design done. (L1)
Scope and non goals first, then arithmetic: DAU becomes QPS becomes read:write ratio becomes storage. Only 2 3 NFRs ever drive a design. (L2)
Pick the store from "Given, retrieve ", never from familiarity. (L3)
Index the dominant query only; every index taxes every write. Decline the rest until they become dominant. (L4)
Cache aside the hot read path; how much staleness is tolerable is a product decision, not a technology default. (L5)
Replication buys read scale and survival; the bill is lag, fix read your writes on the specific paths that need it, not wholesale. (L6)
Shard when one machine can't hold the data or the writes; the partition key controls distribution, locality, transactions, and resharding pain. (L7)
Queues decouple pace: at least once delivery + idempotent consumers is the standard contract. CDN + load balancer + stateless app tier is the front door. (L8)
Compose in order, requirements becomes model becomes hot path becomes scale out becomes deep dive, and defend what you declined to add with the same bottleneck and number rigor. (L9 10)


Part 5. Box And Arrow Mental Model.

Lesson 1, The Box and Arrow Mental Model.
Every system you will ever design is just boxes connected by arrows: learn to draw those boxes honestly, name what each one owns, and trace a single request across every hop without hand waving.

Tier: Beginner Lesson handle: A box and arrow diagram of a single server URL shortener plus a numbered, hop by hop walkthrough of both the "shorten" and "follow" operations, naming the work done inside each box and the data carried on each arrow.

Intuition.

Imagine a restaurant on a Saturday night.

A customer walks in and stands at the host stand. The host checks the reservation book, finds an open table, and seats the customer. The customer orders; the waiter carries the ticket to the kitchen; the line cook pulls ingredients from the pantry and assembles the dish. The finished plate travels back the same path in reverse. The customer eats, pays, and leaves.

You just watched a distributed system process a request.

The customer is the client, the party with a desire and no idea how the kitchen works. The front door and host stand act like a load balancer, a gatekeeper that receives every arrival and decides where to direct them. The kitchen is the application server, where actual work happens: logic, decisions, transformations. The pantry is the database, long term storage the kitchen consults and updates but that never talks to the customer directly. The path between every station is the network, and just like carrying a plate to table 14 takes measurable time, every arrow on your diagram carries measurable latency.

Notice what the analogy already gives you:
The kitchen does not store food permanently. The pantry holds the authoritative record.
The host stand does not cook. It routes. Mixing those jobs creates chaos.
If the pantry burns down, the restaurant cannot serve anything, even if the kitchen and host stand are fine. That pantry is a single point of failure.
Adding a second kitchen does not require rebuilding the front door or the pantry, you can scale one piece without touching the others.

Every insight in the rest of this guide traces back to those four facts. Systems design is the discipline of taking the restaurant's common sense separations and applying them to software at scale.

What's Actually Happening.

The four boxes and what each one owns.

The Client

The client is whatever initiates a request, usually a browser or mobile app on a user's device. It does not hold your business logic or own your data. Its job is to express intent, "shorten this URL," "follow this short code", and render the response.

Clients live outside your control. A user can run many of them at once, close them mid request, and send you anything, including malformed or malicious input. Every design decision must account for an adversarial, unreliable, multi instance client population. The client is not your friend; it is your customer.

The Application Server

The application server is the box where your code runs. It receives an HTTP request from the client (or the load balancer in front of it), executes logic, validates input, computes an answer, reads or writes data, and returns an HTTP response.

The application server owns your business logic, but deliberately owns nothing else. It should not store files permanently or hold the authoritative copy of data. The moment application servers accumulate state, you lose the ability to run multiple interchangeable copies, and horizontal scaling becomes impossible.

Think of it as a skilled worker who brings their brain to work but leaves all the materials in the warehouse, replaceable by another worker with the same skills without losing anything.

The Database

The database is where data lives persistently. When the application server exits, crashes, or is replaced, the database still holds the record of everything that happened. It answers the question "what is the current state of the world?"

Databases are complex systems in their own right, concurrent reads and writes, crash durability, indices for fast lookup. For now, treat the database as a reliable, long lived store that the application server queries and mutates, but that never directly serves the client.

The physical separation matters: the application server talks to the database over the network. That wire is not free. Every query has latency, typically single digit milliseconds within a well tuned data center, but never zero. When a single request triggers twenty database queries, you feel it.

The Load Balancer

The load balancer sits in front of your application servers. It receives incoming requests and distributes them across however many app server instances you run. It knows which servers are healthy and routes traffic away from ones that have crashed.

Early in a system's life, including our running example, there is one application server and the load balancer does essentially nothing except forward traffic. That is not wasteful: it is the component that lets you add a second and third app server later without changing a single client. Clients talk to one stable address; the load balancer abstracts the fleet behind it. It also commonly terminates TLS, handles basic rate limiting, and records access logs.
Common misconception: "A load balancer is pointless until you have multiple servers." Wrong, it is the stable public address that makes adding servers later invisible to clients, and it carries TLS termination and health checking from day one.

The arrows are the network, requests and responses, latency lives here.

Every line on your diagram represents data crossing a wire. Wires introduce three things you cannot escape:

Latency is the time for data to travel from one end to the other. A round trip from a browser in New York to a server in Virginia costs several milliseconds at minimum, even if the server does no work, it is a function of distance and the speed of light, and it does not improve with more bandwidth. Ten sequential database queries at two milliseconds each add twenty milliseconds to your response time before any compute happens.
Common misconception: "A faster connection means lower latency." Bandwidth is how much data moves per second; latency is how long one byte takes to arrive. A bigger pipe does not shorten the pipe.

Bandwidth is how much data can travel per unit of time. For most web APIs, small JSON payloads, bandwidth is not the constraint. For video streaming or bulk export, it becomes a primary concern. Knowing which kind of product you are building is the first filter.

Failure is routine. Any arrow can fail at any time: the app server to database link goes down, the database is unreachable for thirty seconds, the load balancer loses contact with an app server. Your diagram needs to answer: what happens to the user when any given arrow breaks? A diagram that assumes all arrows always work describes a system that has never been in production.

When you draw an arrow between two boxes, you silently accept those three costs. Naming them explicitly separates a thoughtful design from a wishful one.

The request lifecycle traced step by step.

A user types a URL into their browser and presses Enter:
The browser (client) constructs an HTTP GET request and opens a TCP connection to the address in the URL, which resolves via DNS to the load balancer's IP.
The load balancer accepts the connection, reads the request, picks a healthy application server, and forwards the request over its own connection to that server.
The application server parses the path and headers, identifies the operation, runs its logic, likely querying the database, and constructs a response.
The application server sends the response back to the load balancer.
The load balancer forwards the response to the browser.
The browser renders the page (or follows the redirect), and the cycle ends.

Steps 1 and 5 cross the public internet, high latency, unreliable. Steps 2, 4 cross a private network inside a data center, low latency, more reliable, but still fallible.

Why systems are drawn as boxes, you scale by splitting, copying, and fronting boxes, not rewriting code.

The box and arrow diagram is not just a communication tool. It is an architectural commitment.

Putting two things in the same box says: these scale together, fail together, and deploy together. Separate boxes say: these can scale, fail, and deploy independently.

That separation has real power. If the application server is the bottleneck, add a second copy behind the load balancer without touching the database. If the database is the bottleneck, upgrade, replicate, or shard it without touching the app servers. You scale by operating on individual boxes.

The spectrum runs from a single box toy, one machine running a web server process and a database process side by side, to a massive distributed system where each box is a fleet of hundreds of machines and the arrows carry retries, timeouts, and circuit breakers. The mental model is identical at every scale: boxes with jobs, arrows with costs. A large system's complexity is just more boxes, more arrows, and more careful management of what fails.

This is why your first move in any design session is to draw the boxes, not because they are the final answer, but because they force you to state explicitly what the pieces are and what each is responsible for, before the interesting problems inside any single piece distract you.

The Workflow (copy this).

Use this five step workflow every time you start a system design problem, from job interview to greenfield project.

Step 1, Name the actors.
Who sends requests? Who receives them? For a URL shortener: a user with a browser (or any HTTP client), one actor type. A more complex system might have end users, admins, and partner services, each potentially a different client side box.

Step 2, Name the core operations.
Not every edge case, the minimum set of operations that define the product. For a URL shortener: (a) given a long URL, produce a short code; (b) given a short code, redirect the user to the long URL. Two operations. Name them before drawing anything.

Step 3, Draw the minimal boxes.
Resist adding boxes you've seen in other designs. Start with the irreducible minimum: client, application server, database, plus a load balancer, which we always include even when it does almost nothing today. Every box you add must be justified by a job no existing box should own.

Step 4, Draw arrows for each operation.
For each operation from step 2, trace the flow: which boxes does a request touch, in which order, and what data crosses each arrow? Use different notation for "shorten" and "follow" if it helps. Arrows are directional, requests go one way, responses come back.

Step 5, Walk one request aloud, naming the work and data per hop.
The most important step, and the one most people skip. Say aloud or write as a numbered list: "The client sends X to the load balancer. The load balancer forwards X to the app server. The app server does Y and sends query Z to the database. The database returns W. The app server constructs response V and sends it back." If you cannot say what data crosses a given arrow, you do not understand the design yet. Go back and think.

The five step loop: operations come before boxes, and you are not done until every arrow's payload can be spoken aloud.

Produce the Artifact.

Below is the deliverable for this lesson: a box and arrow diagram of the single server URL shortener, followed by a numbered walkthrough of both operations.

Operation A: Shorten a URL.

The user submits a long URL and wants a short link back.
Client becomes Load Balancer: The browser sends with a JSON body. This is a write request, it will create new data.
Load Balancer becomes Application Server: The load balancer confirms the target app server is healthy and forwards the request unchanged. The app server's IP is private; the client never knows it.
Application Server (internal work): The app server parses the body, validates that the value looks like a real URL, and generates a short code, typically six to eight characters not used before (collision avoidance is a topic for Rung 3). Pure compute so far: string parsing, perhaps a random code generator, no I/O yet.
Application Server becomes Database: The app server issues a write query: store the mapping. The data crosses the network to the database.
Database (internal work): The database validates the insert, enforces constraints (e.g., the short code must be unique), writes the row to disk durably.
Database becomes Application Server: The database returns success (or an error if the code already exists).
Application Server becomes Load Balancer: The app server builds the response: with body.
Load Balancer becomes Client: The load balancer forwards the response to the browser. The user sees their short link.

Summary of data on each arrow:
Client becomes LB, long URL in body
LB becomes App: same request forwarded
App becomes DB:
DB becomes App: success confirmation
App becomes LB, short URL in body
LB becomes Client: same response forwarded

Operation B: Follow a Short Code.

The user clicks a short link and expects to land on the original long URL.
Client becomes Load Balancer: The browser sends. This is a read request, it will not change any data.
Load Balancer becomes Application Server: The load balancer forwards the GET to a healthy app server. (In a single server setup, there is only one choice.)
Application Server (internal work): The app server parses the path and extracts the short code aB3xZ9. It cannot answer without asking the database.
Application Server becomes Database: The app server issues a read query. This crosses the network.
Database (internal work): The database looks up the short code. If an index exists on short code, this is a fast logarithmic lookup (covered in Rung 4). It retrieves the long url value.
Database becomes Application Server: The database returns.
Application Server becomes Load Balancer: The app server builds the response: (a redirect) with the header. No response body is needed, the browser knows what to do with a 301.
Load Balancer becomes Client: The load balancer forwards the redirect response to the browser.
Client (follow up): The browser reads the Location header and immediately sends a new GET request to the long URL. That request goes to example.com's servers, entirely outside our system. From our system's perspective, the job is done.

Every hop is a network crossing with real latency, and our system's job ends at the 301, the browser, not the shortener, fetches the destination.

Summary of data on each arrow:
Client becomes LB:
LB becomes App: same request forwarded
App becomes DB:
DB becomes App:
App becomes LB, header set
LB becomes Client: same redirect forwarded

What is a redirect? A redirect is an HTTP response with a 3xx status code and a Location header telling the client to go somewhere else. The browser does not display the response body; it reads the location and immediately fires a new request to that URL.
Common misconception: "The shortener fetches the long URL and serves its content." It never does. The shortener only tells the browser where to go, the moment it returns the 301, its job is finished, and the destination site does the rest.

Pitfalls.

Pitfall 1: Drawing boxes you cannot explain, the silent box with no verb.
The tell: you add a "cache" or "CDN" or "message queue" box because you've seen them in other diagrams, but when asked "what does this box do?" you reach for vague language: "it makes things faster," "it handles async stuff." Every box must have a job stated as a single active verb: "stores key value pairs," "routes incoming requests," "runs application logic." Boxes you cannot explain make a design seem sophisticated while hiding confusion. The fix: before drawing any box, ask "what is the one job this box owns that no other box should?" If the answer is not crisp, you are not ready to add it.

Pitfall 2: Confusing the load balancer with the application server.
The tell: you describe the load balancer as "the thing that handles requests," or you put business logic ("if the user is authenticated, do X") inside it. The load balancer's job is routing and health checking, it knows nothing about your application's domain. The fix: ask "does this decision require knowledge of my application's data or rules?" If yes, it belongs in the application server. If it is purely traffic management (which server is alive, how to distribute load), it belongs in the load balancer.

Pitfall 3: Forgetting the database is a separate machine across a real network.
The tell: you describe a database query as instantaneous, or say "the server looks up the URL" without acknowledging the network call. This undercounts latency and hides failure modes. The fix: every time you reference a database operation, name the arrow: "the app server sends a query across the network; the database returns the result across the network." In a well run data center that round trip might be a millisecond or two, but it is never zero, and it can fail.

Pitfall 4: Treating the network arrow as free.
The tell: you add boxes liberally, a separate service for every concern, without counting the arrows connecting them. The request now crosses six services instead of two, and you haven't asked what happens when one is slow or down. The fix: count the arrows on the critical path. Every arrow is a latency cost and a failure point. When the count grows, ask "which of these could be collapsed without mixing concerns?" The goal is not to minimize boxes at the expense of separation, it is to never add arrows carelessly.

Pitfall 5: Designing boxes before knowing the operations.
The tell: you start drawing infrastructure, "we'll need a CDN, probably microservices, definitely a message queue", before articulating what the system does. That is designing a kitchen before choosing the cuisine. The fix: always run steps 1 and 2 of the workflow (actors and operations) before drawing a single box. Operations dictate data flows; data flows dictate boxes. Boxes drawn before operations are decoration.

Pitfall 6: Omitting the response path.
The tell: your walkthrough traces the request forward, client to load balancer to app server to database, then stops, as if the response magically appears in the browser. The fix: trace every response explicitly, in reverse order, naming the data on each arrow. The response path has its own latency and failure modes. A response stuck in the app server behind a slow network write is just as bad as a request that never arrived.

Terms Used.

Client: The party that initiates a request. In web systems, typically a browser or mobile application on a user's device. It sends requests and receives responses; it does not hold authoritative data or run core business logic.

Server: A machine or process that listens for requests and returns responses. A generic term, in practice a system has many servers with specific roles (application server, database server, etc.).

Application server: The server that runs your application's business logic. It receives requests (from the load balancer or directly from clients), does computation, reads and writes data via the database, and returns responses. Also called an app server or backend server.

Database: A persistent store that holds the authoritative state of your data. The application server queries and mutates the database; the database survives crashes and restarts. Examples include relational databases (PostgreSQL, MySQL) and non relational stores.

Load balancer: A component that sits in front of a fleet of application servers, receives incoming requests, and distributes them across healthy servers. It decouples the client facing address from the individual machines behind it, enabling horizontal scaling and automatic failover.

Request: A message sent from a client (or one server to another) asking for work to be done or data to be returned. In HTTP, a request has a method (GET, POST, etc.), a path, headers, and optionally a body.

Response: A message sent back in reply to a request. In HTTP, a response has a status code, headers, and optionally a body. The status code signals success, redirect, client error, or server error.

Network: The infrastructure, cables, switches, routers, wireless links, that carries data between machines. The network introduces latency, finite bandwidth, and the possibility of failure. Every arrow on a system design diagram represents a network connection.

Latency: The time for a unit of data to travel from one point to another, usually measured in milliseconds. Latency is a function of distance and the physical medium; it cannot drop below the speed of light floor. Sequential operations accumulate latency additively.

Single point of failure: A component whose failure stops the entire system. If one machine runs both the application server and the database, that machine is a single point of failure. Redundancy eliminates single points of failure.

Redirect: An HTTP response with a 3xx status code (commonly 301 Moved Permanently or 302 Found) and a Location header indicating a different URL. The client immediately makes a new request to that URL. The original server does not fetch the destination; it only tells the client where to go.

URL shortener: A service that accepts a long URL and returns a short, opaque identifier that, when visited, redirects the user to the original long URL. The core data model is a mapping from short code to long URL. Used as this guide's running specimen because it has exactly two operations and a trivially simple data model, keeping the focus on architecture rather than domain.

Going Deeper.

Read:
The HTTP specification's description of 3xx redirect responses is worth reading directly, it explains the difference between 301 (permanent, browser may cache the redirect) and 302 (temporary, browser should always re check). Understanding what the client does with a redirect deepens your intuition about where work happens.
Any introductory treatment of the client server model and the OSI or TCP/IP network stack will give you a richer picture of what "the network" actually is and why latency has a physical floor.

Practice:
Draw a box and arrow diagram for a second familiar application, a login flow, a tweet being posted, a photo upload. Apply the five step workflow. Notice what stays the same (client, load balancer, app server, database) and what differs (the operations, the data on each arrow, the number of database round trips).
Describe your URL shortener diagram to someone unfamiliar with software. Use the restaurant analogy. If they can follow the story, "the short link is stored in the pantry, and when I visit it the kitchen looks it up and tells my browser where to go", your mental model is clear enough to build on.

Bridge to Rung 2:
The diagram you have drawn is correct for a single user and a single request. It breaks the moment you ask "what if a million people use this?" Before adding boxes, a cache, a second app server, a replica database, you need to know whether you actually need them. That means sizing the load: requests per second, data volume, read to write ratio. Adding infrastructure before answering those questions is guessing dressed up as engineering. Rung 2 teaches you to pin a vague prompt to a concrete scale estimate, so every box you add later is justified by a real number rather than instinct.

Check yourself.
Name the four boxes in the minimal web architecture and the one job each box owns.
What three costs does every arrow on a diagram silently carry?
Trace the "follow a short code" operation hop by hop, naming the data on each arrow.
Why does a load balancer earn its place even when only one application server sits behind it?
When the URL shortener returns a 301, who fetches the destination page, and why does that matter?

Answers
Client, expresses intent and renders responses; load balancer, routes requests to healthy servers; application server, runs business logic; database, holds the authoritative, persistent state.
Latency (time to cross the wire), bandwidth (finite data per unit time), and failure (any arrow can break at any time).
Client becomes LB. LB becomes App: forwarded request. App becomes DB. DB becomes App: the long URL. App becomes LB: with Location header. LB becomes Client: forwarded redirect. Client then issues a fresh GET to the long URL, outside our system.
It gives clients one stable address, so app servers can be added, removed, or replaced later without any client side change; it also health checks, and commonly terminates TLS and rate limits.
The browser does. The shortener only returns the Location header, its job ends at the 301, so it never bears the cost or failure modes of fetching the destination.

TL;DR.
Every system is boxes (components with one job each) and arrows (network hops with real costs).
The minimal architecture: client (intent + rendering), load balancer (routing + health checks), application server (business logic, stateless), database (authoritative persistent state).
Every arrow carries three unavoidable costs: latency, bandwidth limits, and possible failure. Bandwidth does not fix latency.
Keep app servers stateless so you can run interchangeable copies; the database holds the truth.
Include a load balancer from day one, it is the stable address that makes later scaling invisible to clients.
Workflow: name actors becomes name operations becomes draw minimal boxes becomes draw arrows per operation becomes walk one request aloud, naming work and data per hop.
If you cannot state a box's job as one active verb, delete the box; if you cannot name the data on an arrow, you don't understand the design yet.
A redirect (301/302 + Location) tells the browser where to go; the shortener never fetches the destination.
Trace the response path too, it has its own latency and failure modes.
Same box, same fate: things in one box scale, fail, and deploy together; separate boxes scale independently.


Part 6. Requirements And Back Of Envelope.

Rung 2, Requirements and the Back of Envelope.
Build the right house, not the biggest one: Turn a fuzzy product prompt into a designable problem by scoping it, separating what the system does from how well it must do it, naming the 2, 3 non functional targets that actually drive every downstream decision, and deriving QPS, storage, and read:write ratio with math you can do out loud in under ten minutes.

Tier: Beginner Lesson handle: A one page requirements and estimates sheet for a URL shortener, in scope operations, explicit non goals, the driving non functional targets, and a worked calculation deriving writes/day, peak read QPS, read:write ratio, and 5 year storage, each number tied to its assumption.

Intuition.

Imagine a contractor who builds a family home without measuring the lot or asking how many people will live there. Three stories because three stories looks impressive, a six car garage because garages are useful. Six weeks in, the family arrives: two kids, not eight; a forty foot lot; nobody cooks. The house is wrong in a dozen ways that are now load bearing and expensive to undo.

This is exactly what happens when a system designer skips requirements and estimation and jumps straight to boxes and arrows. Microservices because microservices are modern. A distributed cache because caches are fast. A globally replicated database because global feels right. None of it grounded in anything, you have no idea whether you are building for a hundred users or a hundred million, whether reads outpace writes by two to one or ten thousand to one, or whether the user cares more about uptime or fifty millisecond responses.

The back of envelope estimate is pacing the lot before you draw a single wall. It takes ten minutes. Count the users, multiply by how often they do the core thing, divide by seconds in a day: write rate. Multiply by the read:write ratio: read rate. Multiply by object size: storage curve. Those three numbers, write QPS, read QPS, and storage at five years, are the lot dimensions. Every architectural decision that follows is either a response to those numbers or it is speculation dressed up as design.

The other half of this rung is requirements discipline. A design prompt almost always arrives as a vague sentence: "Design a URL shortener." That sentence contains almost no information, nothing about analytics, custom aliases, regions, or whether it must handle ten thousand shortens per day or ten million. Your first job is not to design. Your first job is to ask the five or six questions that convert that sentence into a bounded, designable problem.

What's actually happening.

Functional vs non functional requirements.

Every requirement belongs to one of two buckets.

Functional requirements describe what the system does, the operations it exposes, the data it accepts, the outputs it produces. For a URL shortener: shorten a long URL into a short code, redirect a visitor to the original URL, optionally report click counts. These are verbs. You verify them by sending a request and watching what happens.

Non functional requirements describe how well it does it, latency (how fast?), availability (how often up?), durability (can data be lost?), consistency (do all users see the same thing?), throughput (how much load?), scalability (how does it hold up as load grows?). These are adjectives. You cannot check them with one click; you check them by measuring under load or reasoning about the architecture.

The distinction matters for one practical reason: functional requirements tell you what components to build; non functional requirements tell you how to build them. You need a redirect endpoint because of a functional requirement. You need a cache in front of it because of a non functional one, you estimated reads happen a hundred times more often than writes and you need sub ten millisecond redirects. Strip out the non functional requirement and the cache is just overhead.

Never write non functional requirements as vague aspirations. "Fast" means nothing without a unit; "highly available" means nothing without a number of nines. Good NFRs are quantified: "redirect latency under fifty milliseconds at the ninety ninth percentile," "99.9% monthly availability," "sustain ten thousand redirect requests per second at peak." A number you can argue about is infinitely more useful than a word you cannot.

Only 2, 3 non functional targets ever drive a design.

Most beginners skip this entirely. There are dozens of non functional properties a system could optimize for, latency, throughput, availability, durability, consistency, geographic distribution, cost, security, compliance. You cannot optimize for all of them simultaneously (there are real tradeoffs between them), and you should not try, because most of them are not the bottleneck.

The exercise: look at your functional requirements and estimated load, and name the two or three properties that, if you got them wrong, would make the system fail its purpose. For a URL shortener: redirect latency (a two second redirect is a broken experience), availability (a dead shortener actively breaks links across the web), and read scalability (the math below shows reads dwarf writes, so the read path is the bottleneck).

Notice what is not on that list: strong consistency. If a freshly shortened URL takes two seconds to appear in another data center, that is almost certainly fine. Knowing this opens architectural options, eventual consistency, async geographic replication, that would be closed if you wrongly treated consistency as driving.
Common misconception: "More non functional guarantees = a better design." Every NFR you add to your driving list is a cost: it narrows the design space and makes the system more complex and expensive. A design that promises strong consistency the product never needed is a worse design, not a more thorough one. Name only what the product actually needs.

Scope and non goals as a first class output.

Non goals are half of what you produce in this phase. A non goal is an explicit statement that a feature, behavior, or quality is out of scope. Non goals prevent scope creep during the session, license simplifying assumptions, and show anyone reading the design, teammate, interviewer, future maintainer, that you made a conscious choice, not an oversight.

For the URL shortener, sensible non goals: full analytics dashboards, link expiry, user accounts and management UIs, link preview cards, malicious URL protection, multi region routing. None are impossible to add; none are required to show the core system works. Naming them frees you to design a simple short code to URL mapping without wondering whether the schema accommodates a user ID foreign key or a deletion timestamp.

Writing non goals forces a conversation, with the interviewer, or with yourself, about where the system boundary actually sits. That conversation almost always surfaces an assumption someone was making silently. Better at minute five than at minute forty.

The estimation chain.

Back of envelope estimation is arithmetic on assumptions. The assumptions are often wrong by a factor of two or three. That is fine, the goal is not precision but order of magnitude accuracy: enough to tell you whether you need one database or twenty, gigabytes or petabytes.

One chain of multiplications takes you from a DAU assumption to write QPS, peak read QPS, and 5 year storage, the three numbers every later design decision answers to.

Step 1: Anchor to users and actions.
Pick a daily active user number and say where it came from. "Assume ten million DAU based on a mid size consumer product" can be challenged; a bare "ten million" cannot be reasoned about.

For the URL shortener: assume one hundred million DAU. Most are clicking links, not creating them. Assume one in a thousand creates a new link per day: one hundred thousand new links per day.

Step 2: Derive write rate.
Writes per day ÷ seconds per day = write QPS. There are 86,400 seconds in a day, worth memorizing; for mental math round to 100,000 (10 5). So write QPS ≈ 100,000 / 100,000 = 1 write per second. A single moderately sized server handles thousands of writes per second, so this already tells you the write path is trivially easy to scale.

Step 3: Establish the read:write ratio.
The ratio of redirects (reads) to shortens (writes). Assume each link gets clicked about one hundred times over its lifetime. 100,000 links/day no 100 clicks = ten million redirects per day.

Read:write ratio = 10,000,000 / 100,000 = 100:1.

This single fact shapes everything that follows. The read path must be fast and heavily optimized; the write path can afford to be slower and simpler. You will cache redirect reads (rung 5), replicate the datastore for read capacity (rung 6), and choose storage technology partly on how this ratio interacts with access patterns (rung 3). All of that flows from this one number.

Step 4: Derive read QPS, accounting for peak.
10,000,000 reads/day ÷ 100,000 sec ≈ 100 reads per second average. But you design for peak, not average, traffic spikes in the morning, on viral events. Rule of thumb: peak is two to five times the daily average. Call it a few hundred reads per second at peak. Modest for a cache backed service, but now the architecture must handle it.

Step 5: Estimate storage.
One record: short code (7 chars ≈ 7 bytes), long URL ( 200 bytes average), creation timestamp (8 bytes), user ID or click count (8 bytes each). Roughly 250 bytes; round generously to 500 bytes for database overhead, indexes, and metadata.

100,000 writes/day no 500 bytes = 50 MB per day.

Five years ≈ 1,800 days. 50 MB/day no 1,800 = 90 GB.

That fits on a single inexpensive disk, let alone a managed database. You are not going to need a distributed storage cluster, a useful conclusion to reach before drawing architecture diagrams.

Step 6: Sanity check the order of magnitude.
One write per second, a hundred reads per second, ninety gigabytes over five years, for a hundred million daily users. The write rate feels low, it is, because only 0.1% of users create links. Storage feels small, URLs are tiny and this model stores no click logs. The 100:1 ratio feels right for a link click workload. Nothing triggers a "something is off by a thousand" alarm, which is the main thing the sanity check is for.

Powers of two and latency intuition.

Two tools let you catch arithmetic errors and evaluate tradeoffs without a calculator.

Powers of two let you manipulate large numbers in your head. Memorize: 2 10 ≈ 1,000 (kilobyte), 2 20 ≈ 1,000,000 (megabyte), 2 30 ≈ 1,000,000,000 (gigabyte), 2 40 ≈ one terabyte. Then storage becomes exponent bookkeeping: 10 5 records no 10 3 bytes = 10 8 bytes = 100 MB.

Latency intuition is a rough mental model of how long common operations take. The exact numbers change with hardware generations, but the ratios stay remarkably stable: L1 cache access on the order of nanoseconds; main memory tens to hundreds of nanoseconds; an SSD read tens of microseconds; a network round trip within a data center roughly half a millisecond; a cross continent round trip tens to hundreds of milliseconds; a spinning disk seek several milliseconds.

These numbers exist to test plausibility. If a design needs a hundred sequential database reads per user request at a millisecond of network time each, the median response is a hundred milliseconds before any computation, maybe fine for a batch job, probably not for an interactive product. Miss that, and you discover it the hard way.
Common misconception: "Back of envelope math needs to be accurate to be useful." No, your DAU assumption is probably off by 2, 3 no anyway. The estimate's job is to catch 10x and 1,000x errors before they are built into the architecture. Precision beyond one significant figure is theater.

The workflow (copy this).

Follow these six steps in order. Do not jump to drawing boxes until all six are done.

Step 1: Clarify who, what, and why.
Pin down the core use case. Who are the users? What are the primary actions? For the URL shortener: consumers or developers? Custom aliases required? Click analytics a hard requirement? Global or single region? Link expiry in scope? Do not assume. Ask. Write down the answers.

Step 2: List the functional operations.
Plain verbs, five or fewer for most interview scope systems. For the URL shortener: (1) shorten a long URL into a unique short code, (2) redirect a short URL visitor to the original URL, (3) optionally return basic click analytics per link. These are the boxes you will eventually build. Do not add operations that were not confirmed in step one.

Step 3: Write explicit non goals.
Name at least three things the system will not do. For the URL shortener: no user accounts, no custom aliases, no link expiry, no geographic routing, no analytics dashboards, no malicious URL detection. Write them down and defend them if challenged, they protect you from designing a system three times larger than the problem requires.

Step 4: Pick the 2, 3 driving non functional requirements.
Name the properties that would make the system fail if wrong. For the URL shortener: (1) redirect latency, the read path must be fast; (2) availability, a broken redirect breaks the pages pointing at it; (3) read scalability, the read:write ratio is large, so the read path must scale independently. Attach rough targets: "redirect p99 under 50 ms," "99.9% monthly availability," "sustain peak read QPS without degradation."

Step 5: Estimate write QPS, read QPS, and storage out loud.
Work the estimation chain, stating each assumption: "I am assuming 100 million DAU. I am assuming 0.1% create a link per day. That gives 100,000 writes per day, about 1 write per second." Then derive read QPS from the ratio, and storage from object size no write rate no five years. Write every number down with its derivation.

Step 6: Sanity check the order of magnitude.
Read the numbers back. Is write QPS suspiciously high or low? Is storage blowing up? If a number surprises you, trace back to the assumption that produced it and either defend it or revise it. Your numbers do not need to be accurate, they need to be defensible.

Produce the artifact.

Copy this template and fill it in for the URL shortener. One page. Every section required.

Pitfalls.

Pitfall 1: Designing before estimating.
The tell: you have drawn components, a distributed cache cluster, a sharded database, a message queue, before writing down a single number. You are building a three story house without measuring the lot.
Fix: no architecture box gets drawn until a QPS figure and a storage figure justify it. Every component should be a response to a specific number.

Pitfall 2: Optimizing a non functional requirement nobody named.
The tell: ten minutes spent on strong consistency or cross region replication when nobody established them as driving requirements. You are solving a problem the product does not have.
Fix: after step 4, read your driving NFR list aloud and ask: "Is this required, or did I add it because I find it interesting?" If you cannot name a user consequence of getting it wrong, drop it.

Pitfall 3: Precision theater instead of order of magnitude reasoning.
The tell: computing 86,400 exactly instead of rounding to 100,000; arguing whether a record is 247 or 312 bytes while the user assumption is off by 2 no anyway.
Fix: work in round numbers and powers of ten. The question is gigabytes vs terabytes, one server vs fifty. Precision implies a certainty the assumptions do not have. Round aggressively. Move on.

Pitfall 4: Forgetting the read:write ratio.
The tell: you estimated write QPS and storage but never derived read QPS or the ratio, and your architecture treats reads and writes as equivalent workloads.
Fix: always derive the ratio explicitly. For most consumer systems reads outnumber writes, sometimes 100:1 or more, the primary driver for caches, read replicas, and CDNs. Skip it and you under invest in the read path while over engineering the write path.

Pitfall 5: Omitting non goals, letting scope creep in.
The tell: forty five minutes in, you are fielding questions about dashboards, expiry, custom domains, and accounts with no principled reason to decline.
Fix: write non goals at the start, get agreement, and reference them when scope expanding questions arrive. "That is out of scope per our non goals, happy to discuss briefly and table it" is a complete answer.

Pitfall 6: Vague non functional requirements.
The tell: an NFR list that says "fast" and "available" with no numbers. You cannot design against it or evaluate whether you met it.
Fix: attach a unit and threshold to every NFR you keep. "Fast" becomes "p99 redirect latency under 50 ms." "Available" becomes "99.9% monthly uptime, under 45 minutes of downtime a month." Now they are testable, and they force conscious tradeoffs: 99.9% has very different architectural implications from 99.999%.

Terms used.
Functional requirement: A statement of what the system does, the operations, inputs, and outputs it supports. Checked by exercising the system and observing behavior.
Non functional requirement: A statement of how well the system performs, latency, availability, throughput, durability, consistency. Checked by measuring the system under realistic conditions.
Scope: The set of features and behaviors included in a design. What the system will do.
Non goal: An explicit statement that a particular feature or behavior is out of scope for this design. Prevents scope creep and licenses simplifying assumptions.
QPS (queries per second): A rate of requests arriving at a system. "Write QPS" refers to operations that mutate state; "read QPS" to operations that retrieve state.
Throughput: The amount of work a system completes per unit of time. Related to QPS but broader, requests, bytes, or operations per second depending on context.
Read:write ratio: The ratio of read operations to write operations over a time window. A 100:1 ratio heavily favors optimizing the read path.
Daily active users (DAU): The number of distinct users who interact with a product at least once in a day. The foundational assumption for load estimation.
Peak load: The highest request rate a system receives, typically several times the daily average. The number you size infrastructure to survive.
Back of envelope estimation: A rapid, rough calculation using round numbers and order of magnitude reasoning to derive key load and storage figures. The goal is catching 10x and 1000x errors, not accuracy.
Storage estimate: A calculation of persistent storage consumed over a time horizon, derived from write rate, object size, and elapsed time.
Powers of two: Order of magnitude shorthand: 2 10 ≈ 1,000; 2 20 ≈ 1,000,000; 2 30 ≈ 1,000,000,000. Useful for byte/KB/MB/GB mental arithmetic.
Latency numbers: A rough mental table of how long common operations take, cache access, memory access, SSD read, intra datacenter round trip, cross continent round trip. Used to test whether a design's response time profile is plausible.
Capacity planning: Estimating the compute, storage, and network resources a system will require at a given load, to choose infrastructure before building.
Assumption: A stated premise underlying an estimate or decision. Made explicit so it can be challenged and revised.

Going deeper.

Read:
Jeff Dean's "Numbers Every Engineer Should Know" is the canonical reference for latency intuition. The exact figures update with hardware generations, but the ratios between operations remain stable and are the part worth internalizing.
The "Capacity Planning" chapters in any large scale system design reference cover the estimation chain in greater depth, including how to account for replication overhead, compaction, and storage efficiency factors.

Practice:
Run the same estimation chain on a social media feed. Assume 500 million DAU; the average user scrolls twenty posts per session and posts once per week. Derive write QPS, read QPS, read:write ratio, and five year storage for posts. Notice how the ratio changes versus the URL shortener.
Run it again for a real time chat application. Assume 100 million DAU; the average user sends ten messages per day and reads two hundred. Notice how different storage looks when messages are small but the write rate is far higher.
For each problem, write explicit non goals before estimating and name the 2, 3 driving NFRs. Then ask: do the numbers change which NFRs are actually driving?

Bridge to rung 3, Picking the store and modeling the data:
The numbers you derived are the criteria for the next decision. The URL shortener has: a write rate of one per second (very low), a read rate of a hundred to a few hundred per second (moderate), a 100:1 read:write ratio (reads dominate), and a dataset that fits comfortably in memory. At rung 3 you will ask: given this access pattern, almost always "look up a URL by its short code," never joins, never full dataset aggregation, what storage model fits? A key value or document store matches; a relational database would work but carries complexity the problem does not need. You could not have that conversation without the estimates. The estimates are the input. The store choice is the output.

That is the chain. Clarify the scope. Derive the numbers. Let the numbers drive the decisions. Every rung from here is a more precise version of that same loop.

Check yourself.
What is the practical difference between a functional and a non functional requirement, what does each tell you about the architecture?
Why should you name only 2, 3 driving non functional requirements instead of listing every desirable property?
Walk the estimation chain from a DAU assumption to 5 year storage. What are the intermediate numbers you must derive along the way?
For the URL shortener, why is strong consistency not a driving requirement, and what does dropping it buy you?
What is the actual purpose of back of envelope estimation, given that the assumptions are often off by 2, 3 no?

Answers
Functional requirements are verbs, what the system does, and tell you which components to build (a shorten endpoint, a redirect endpoint). Non functional requirements are adjectives, how well it does it, and tell you how to build them (a cache in front of the redirect path because of latency + read volume). Functional is checked by exercising the system once; non functional by measuring under load.
Every NFR on the driving list is a cost: it narrows the design space and adds complexity and expense. Most properties are not the bottleneck for a given product, and optimizing un named ones means solving problems the product does not have. Pick only the ones that would make the system fail its purpose if wrong.
DAU becomes no action rate = writes/day becomes ÷ 100,000 sec = write QPS; writes/day no reads per object = reads/day becomes read:write ratio and average read QPS becomes no 2, 5 for peak; writes/day no bytes per record = storage/day becomes no 1,800 days = 5 year storage. Then sanity check every order of magnitude.
If a newly shortened link takes a couple of seconds to become visible everywhere, nothing breaks for users. Dropping strong consistency opens up eventual consistency and async replication, cheaper, simpler, more available architectures that would be off the table otherwise.
To catch 10x and 1,000x errors before they are built into the architecture, one database or twenty, gigabytes or petabytes. Order of magnitude accuracy, not precision; the numbers need to be defensible, not exact.

TL;DR.
A vague prompt ("design a URL shortener") is not designable, ask 5, 6 clarifying questions first to bound the problem.
Functional requirements (verbs) tell you what to build; non functional requirements (adjectives) tell you how to build it.
Quantify every NFR: "fast" becomes "p99 redirect latency 50 ms"; "available" becomes "99.9% monthly."
Only 2, 3 NFRs ever drive a design; each extra guarantee is a cost. For a URL shortener: redirect latency, availability, read scalability, and not strong consistency.
Non goals are a first class output: write them down, get agreement, and use them to decline scope creep.
Estimation chain: DAU becomes writes/day becomes write QPS (÷ 100k sec/day) becomes read:write ratio becomes avg and peak (2, 5 no ) read QPS becomes bytes/record becomes 5 year storage.
URL shortener at 100M DAU: 1 write/sec, 100:1 read:write, 115 avg / 350 peak reads/sec, 91 GB over 5 years, one modest database plus a cache.
Memorize 86,400 sec/day (round to 10 5), powers of two (2 10 ≈ 10 3. 2 40 ≈ 1 TB), and rough latency ratios (RAM ≪ SSD ≪ intra DC network ≪ cross continent).
The goal is catching 10x/1,000x errors, not precision, round aggressively, state every assumption, and let the numbers drive every later decision.


Part 7. Picking The Store And Modeling Data.

Lesson 3, Picking the Store and Modeling the Data.
The access pattern is the spec: your database choice is correct if and only if your most frequent query maps to a single, direct lookup, everything else is a secondary concern.

Tier: Novice Lesson handle: The URL shortener's data model: the key/value or table design with fields and types, the dominant access pattern in one sentence, and a comparison of two short code generation strategies naming what each trades.

Intuition.

Imagine you are designing the filing system for a large office building, and you have two options.

The first is a library card catalog, hundreds of tiny drawers labeled by subject, author, title, keyword, and cross reference. Someone can ask "find me everything on 19th century maritime law" and you can pull cross referenced cards and assemble a rich answer to a question you never anticipated. The cost: every new document means deciding which drawers it belongs in and updating the index.

The second is a coat check, a numbered rack. Patron hands you ticket 847, you walk directly to hook 847 and retrieve the coat in seconds. No catalog, no search. The cost: you can only look things up by ticket number. "Find all coats with a red lining" means walking every hook.

Relational databases are the card catalog. Key value and document stores are the coat check.

The engineer's temptation is to always build the card catalog, because it feels more capable and more "correct." But capability you don't exercise is complexity you pay for every day. If your system will overwhelmingly ask "given this short code, what URL does it point to?" you are paying catalog maintenance costs for a coat check question. The coat check wins.

The insight that unlocks the rest of this lesson: choose your store by how you will retrieve data, not by what you know or what feels familiar. Before you name a database technology, name your dominant access pattern. The store follows from the pattern.

What's actually happening.

When relational fits.

A relational database organizes data into tables, rows and columns with defined types, and enforces relationships between tables through foreign keys. Its critical capability is the join: combining data from multiple tables at query time based on a shared value, which lets you answer questions that were not fully anticipated when the schema was designed.

Relational databases shine in three situations.

First, when the data has genuine relationships that need to be traversed. A user has many orders, each order has line items, each line item references a product in a category. "Which users bought an 'outdoor' product last month?" traverses three or four joins, natural for a relational database. A key value store would need this data pre joined at write time, which only works if you knew the question in advance.

Second, when you need transactions, a set of writes that all succeed or all fail, leaving no partial state. A bank transfer is the textbook case: debit A and credit B must be atomic; if the server crashes between them, the database rolls back. Relational databases provide the ACID guarantees (Atomicity, Consistency, Isolation, Durability). Most key value stores support multi key transactions only in limited forms, or not at all.

Third, when the queries are varied and not fully known at write time. Analytics dashboards, admin panels, reporting tools slice data differently depending on what the user clicks. A relational database lets you add a secondary index on any column after the fact. In a key value store keyed by user ID, "all users who signed up in the last 30 days" is a full scan.

The tradeoffs relational databases carry: schema rigidity (altering a column across hundreds of millions of rows is painful), join resolution overhead at query time, and difficulty scaling writes horizontally without giving up some transactional guarantees. These costs are worth paying when the access patterns justify them.

When key value and document fit.

A key value store is as simple as its name: given the key, retrieve the value in roughly constant time. No schema enforcement, no join, no secondary query path unless you build one. The value is opaque to the database, a string, a JSON blob, a binary payload.

A document store is a mild generalization: the value is a structured document (usually JSON or BSON), and the database understands its structure enough to index nested fields and support some query operators. But the primary design assumption is still "look up a document by its identifier."

These stores excel when three things are true simultaneously.

First, high volume lookup by a known key. If every read is "give me record X by its identifier" at millions of reads per second, the relational machinery of query planners and join resolution is overhead you pay for nothing. A key value store serves the lookup as a single hash or tree probe with no planning step.

Second, a single, stable access path. A session store is the canonical example: you always look up by session ID, never by user email, never by creation time. The access pattern is locked. If "query all sessions created before date X" were a requirement, the session store would be the wrong home for it (or you would materialize a separate index).

Third, flexible or heterogeneous schema. If records have meaningfully different shapes, user A has a shipping address, user B does not; item X has a color, item Y has a voltage, a document store handles this with no migration. Relational tables handle nullable columns clumsily and adding optional fields at scale painfully.

The tradeoff these stores carry: any query beyond the primary key is your problem. Lookup by email means maintaining a separate lookup structure, denormalizing into a secondary collection, or accepting a full scan. Every secondary access pattern you discover late becomes a refactoring project.

The store choice falls out of one question, is the hot query a single key lookup?, refined by transactions, query variety, and schema shape.

Naming the dominant access pattern and checking the model serves it.

Before drawing a single table or key structure, write one sentence in the following form:
"Given, retrieve."

This is your dominant access pattern. URL shortener: "Given a short code, retrieve the long URL." Social feed: "Given a user ID and a cursor, retrieve the 20 most recent posts." Session store: "Given a session ID, retrieve the session payload."

Now ask: does the proposed data model answer this sentence in a single, direct lookup, no join, no secondary scan, no in application assembly? If yes, the model serves the pattern. If no, the model is fighting it, and every request pays a compound cost.

The dominant access pattern is not the only access pattern, it is the one that happens most often, at the highest volume, on the critical path of user facing requests. Other patterns (analytics, admin lookups, background jobs) can tolerate more latency and be served by secondary structures or infrequent scans. Do not optimize the primary data model for the query that runs once a day.
Common misconception: "Pick the database first, then figure out the schema." Backwards. The access pattern determines the model, and the model determines which store types are even candidates. A technology named before the access pattern sentence is written is a guess dressed up as a decision.

Modeling the URL shortener.

The URL shortener is the canonical novice level system design problem because the access pattern is so clean it reveals the choice almost immediately.

The functional requirements from rung 2 might look like:
A user submits a long URL and receives a short code (e.g. abc123).
Anyone who visits is redirected to the original long URL.
Optionally, the creator can see how many times their link was clicked.

The dominant access pattern is: "Given a short code, retrieve the long URL."

Every record in your store needs:

As a relational table:

The primary key is short code. A lookup by short code hits the primary key index directly, one query, no joins.

As a key value store, the key is literally the short code and the value is the rest of the record, probably serialized as JSON:

Both models answer the dominant access pattern in one direct lookup. The choice hinges on secondary requirements: if "show me all links created by user X" must be a first class fast query, a relational table with an index on owner id handles it cleanly. If that query is rare, a separate lookup table or background scan is acceptable and the key value model stays simpler under high read load.

At typical interview scale, either model is defensible. The point is not to pick the right answer, it is to articulate the reasoning: state the dominant access pattern, show the model serves it directly, then name what secondary queries you are trading away.

The short code generation sub problem.

You have a data model. Now you need to produce the short code field. This sounds trivial and turns into a surprisingly rich sub problem. Three common strategies:

Strategy 1: A global counter.
A single auto incrementing integer; each new link gets the next value, base 62 encoded into a short alphanumeric string. Uniqueness is guaranteed because a central authority issues each value exactly once.

The tradeoff: the counter is a coordination bottleneck. Every write must increment it atomically; if it is a single database row behind a lock, all writes serialize through that lock. Manageable at moderate scale, painful as write throughput climbs into the thousands per second. Pre allocating ranges (batching N integers into application memory) mitigates this but adds complexity and can waste codes on server restart.

Strategy 2: Hash the long URL.
Run the long URL through a hash function (MD5, SHA 1, SHA 256) and take the first 6 8 characters. No coordination, two servers hashing the same URL independently produce the same code.

Two tradeoffs. First, collisions: different URLs can share a hash prefix. Low probability but not zero, so you must check whether the code exists and retry with a suffix or longer prefix. Second, idempotency cuts both ways: the same URL always yields the same code, nice for deduplication, but a privacy problem if it reveals that someone else already shortened the same URL.

Strategy 3: Randomly generated code.
Generate a random 6 8 character alphanumeric string. No coordination, no content derived collisions.

The tradeoff: a uniqueness check before insert. With a code space large relative to the record count, collisions are rare and the check is fast, but it is still a read before write on the hot path, and two workers can generate the same code and both pass the check before either write lands, requiring a retry loop.
Common misconception: "Random 6 character codes are so unlikely to collide that no check is needed." The birthday effect makes duplicates appear far earlier than intuition suggests as the store fills, every random generation scheme needs a uniqueness check or a unique constraint plus retry.

For most interview discussions, the preferred approach is: pre generate random codes in batches, store them in a pool, and hand them out one at a time. This amortizes the uniqueness check across the pool rather than per request, eliminates the live counter's coordination bottleneck, and is straightforward to implement. When the pool runs low, a background worker refills it.

This sub problem previews a recurring theme: generating globally unique identifiers at scale always trades among coordination (slow but guaranteed), collision probability (fast but needs retry logic), and predictability (sequential vs random vs content derived).

The workflow (copy this).

Use this six step sequence every time you are asked to design a new service and need to make a storage decision.
State the dominant access pattern in one sentence. Write "Given, retrieve." If you cannot write it without hedging or listing three alternatives, you have not understood the requirements yet. Go back to the requirements phase.
List the data the operations touch. Every field the dominant read needs, every field the dominant write produces, every field secondary operations might need. Group them by the record they describe.
Match the store type to the access pattern. Is the dominant pattern a lookup by a known key? If yes, key value or document is a candidate. Does the system need multi record transactions, joins, or varied query dimensions? If yes, relational is a candidate. Write one sentence justifying the choice from the access pattern, not from familiarity.
Sketch keys, tables, and fields with types. If relational: one block per entity. If key value: a key structure and a sample value with field names and types. This is a sketch, not production DDL.
Verify the hot query maps to one direct lookup. Does the pattern from step 1 resolve to a single primary key lookup? If it requires a join, a secondary index scan, or multiple round trips, revise the model. If it genuinely cannot resolve in one lookup, call that out and name the tradeoff.
Decide ID generation. For every entity needing a generated identifier, name the strategy, counter, hash, random, or pre generated pool, and state what it trades: coordination overhead, collision handling, predictability.

Produce the artifact.

Below is the artifact template for the URL shortener. Fill in the bracketed sections in your own answer.

Pitfalls.

Pitfall 1: Choosing the database you already know
The tell: your justification uses phrases like "I'm most comfortable with MySQL" or "we always use Postgres at work", the selection is about familiarity, not the access pattern.
Fix: write the access pattern sentence first, before naming any technology. Then ask which store type serves that sentence in one direct lookup. If the store you know does not match, say so, and if team expertise is a real practical tradeoff, name it as one.

Pitfall 2: Modeling for the imagined query, not the frequent one
The tell: the primary key is optimized for a "nice to have" query, keying on created at for imagined time based reports, while the actual dominant query (lookup by short code) now needs a secondary index scan on every user facing request.
Fix: return to step 1. The dominant access pattern drives the primary key. Every other query is secondary and can pay the cost of a secondary index or separate structure.

Pitfall 3: Over normalizing a key value workload
The tell: a simple record decomposed into three related tables ("URLs table, Users table, URL User junction table") for a system where every read is a single entity lookup and no many to many relationship is ever traversed.
Fix: normalize for relationships that genuinely need traversal at query time. If the dominant read touches one entity and related data can be embedded without update anomalies, embed it. Normalization is a tool against redundancy and inconsistency, not a correctness requirement for every system.

Pitfall 4: Ignoring ID generation until it bites
The tell: the sketch shows a short code field but the candidate says "we'll figure out ID generation later." The interviewer asks how two servers handle simultaneous requests and there is no answer.
Fix: address ID generation when you finalize the data model. It takes thirty seconds to say "pre generated random pool, checked for uniqueness at fill time, so the hot path has no coordination", and that sentence closes the concurrency question before it is asked.

Pitfall 5: Assuming NoSQL means no modeling
The tell: the candidate picks a document store, says "we don't worry about schema because it's schema less," and the data model sketch is empty.
Fix: schema less means the database does not enforce the schema, your application enforces it implicitly on every read. A document store requires at least as much thought about data shape as a relational one; the difference is who checks it. Sketch the field names and types anyway.
Common misconception: "Schema less" is a license to skip modeling. It is a property of the enforcement mechanism, not of the data, a schema always exists; the only question is whether the database or your application code is the enforcer.

Pitfall 6: Treating the dominant access pattern as the only access pattern
The tell: a model perfectly optimized for the hot read, and no answer to "how does a user see all the links they created?"
Fix: after optimizing for the dominant pattern, list every other query the system must support and say how each is served, secondary index, separate lookup table, background aggregation, or accepted full scan on a small dataset. Name the tradeoff explicitly rather than leaving a gap.

Terms used.
Relational database: a database that organizes data into tables of rows and columns, enforces relationships between tables via foreign keys, and supports flexible queries including joins across multiple tables. Examples: PostgreSQL, MySQL, SQLite.
Key value store: a database whose entire interface is "put a value at this key" and "give me the value at this key." Lookups by any dimension other than the key require additional structure. Examples: Redis, DynamoDB (in its simplest use), Memcached.
Document store: a key value store where values are structured documents (typically JSON), and the database can index fields within the document to support some query operators beyond the primary key. Examples: MongoDB, Firestore, CouchDB.
NoSQL: an umbrella term for databases that do not use the relational table model as their primary data structure. Includes key value stores, document stores, wide column stores, and graph databases. The term describes what these systems are not (not relational/SQL) rather than a coherent property they share.
Schema: the defined structure of data, field names, types, constraints, and relationships. In a relational database the schema is enforced by the database engine. In a document store the schema is enforced by the application. In both cases, a schema exists; the difference is who checks it.
Access pattern: the specific question a query asks of the data, expressed as "given X, retrieve Y." The dominant access pattern is the question asked most often, at highest volume, on the critical user facing path.
Primary key: the field (or combination of fields) that uniquely identifies a record and determines how the database physically organizes and indexes it. In a relational table. In a key value store: the key itself.
Transaction: a set of database operations that execute as a unit, either all succeed or all fail, with no partial state persisted. Essential for maintaining consistency when multiple records must change together.
Join: a relational database operation that combines rows from two or more tables based on a shared field value. Enables answering questions that span multiple entities. Has no direct equivalent in pure key value stores.
Normalization: the process of organizing a relational schema to reduce redundancy and anomalies by decomposing data into separate tables connected by foreign keys. Normalized schemas trade query flexibility for write simplicity and consistency.
Collision: in the context of ID generation, a collision occurs when two different inputs (or two independent random draws) produce the same output identifier, threatening uniqueness. Collision handling strategies include retry loops, longer identifiers, or coordination.
ID generation: the mechanism by which new records receive unique identifiers. Common strategies: auto incrementing counter (coordinated), hashing input data (deterministic, collision prone at prefix), random generation (uncoordinated, requires uniqueness check), and pre generated pools (amortized uniqueness check, no hot path coordination).

Check yourself.
What one sentence template captures a dominant access pattern, and what test does your data model have to pass against it?
Name the three situations where a relational database is the right fit, and the three conditions under which key value/document stores excel.
For the URL shortener, why is either a relational table or a key value store defensible, and what actually decides between them?
Compare the global counter and the pre generated random pool for short code generation: what does each trade?
Why does "schema less" not mean "no schema"?

Answers
"Given, retrieve." The model passes if that sentence resolves to a single, direct lookup, no join, no secondary scan, no in application assembly.
Relational: traversable relationships (joins), multi record transactions (ACID), varied queries not known at write time. Key value/document: high volume lookup by a known key, a single stable access path, flexible/heterogeneous schema.
Both serve "given short code, retrieve long URL" in one primary key lookup. The deciding factor is secondary requirements, e.g. whether "all links by user X" must be a first class fast query (favors relational with an owner id index) versus maximal simplicity under high read load (favors key value).
Counter: guaranteed uniqueness with no collision handling, but every write serializes through a coordination point (mitigated by range pre allocation at the cost of complexity). Pool: no hot path coordination because uniqueness is checked at fill time, but you need pool management infrastructure and a background refill job.
The schema still exists, field names, types, expectations, but the application enforces it implicitly on every read instead of the database enforcing it on write. You must still model the data.

Going deeper.

Read:
Any introductory chapter on the relational model will deepen your intuition for normalization and joins, focus on understanding why foreign keys and third normal form exist, not just the syntax.
For key value and document stores, look for writing on "single table design" patterns, this counterintuitive idea (putting multiple entity types in one table, keyed deliberately) illustrates how access pattern first thinking changes data modeling entirely.
Amazon's original Dynamo paper (2007, freely available; the design ancestor of DynamoDB) is an excellent account of why a major system chose a specific storage model from operational constraints, worth reading once you are comfortable with the basics.

Practice:
Take the social feed system (posts, follows, timelines) and write the dominant access pattern sentence for each of the three main reads: load a user's feed, look up a single post, look up a user's profile. For each, sketch a table or key structure and verify that the hot query resolves in one lookup. Note where the models conflict, a post that must be retrieved by ID (key value friendly) but also queried by author (needs a secondary path).
Try modeling a ride hailing system's trip record. A trip has a driver, a rider, a start location, an end location, a status, and a fare. Write two different schemas, one relational, one document, and list one access pattern each model handles better than the other.

Bridge to Rung 4:
You now have a data model and a primary key, and your dominant access pattern resolves to a single lookup on that key. In rung 4 you will discover that "single lookup" is not automatically fast, without the right physical structure, even a primary key search degrades on a large table. Rung 4 is about indexes: the B tree structures that turn a linear scan of millions of rows into a logarithmic search, and the write overhead and storage cost you pay to maintain them. The model is the foundation; the index is what makes the hot query fast at scale.

TL;DR.
Write the dominant access pattern first: "Given, retrieve." The store follows from the pattern, never from familiarity.
The model is correct when the hot query resolves in one direct lookup, no join, no secondary scan, no in app assembly.
Relational fits: traversable relationships, ACID transactions, varied/unknown at write time queries. Costs: schema rigidity, join overhead, harder horizontal write scaling.
Key value/document fits: high volume single key lookups, one stable access path, heterogeneous schema. Cost: every secondary query path is yours to build.
URL shortener: short code is the primary key; both relational and key value models are defensible, secondary queries ("all links by user X") decide.
Short code generation trades coordination vs collisions vs predictability: counter (coordinated, guessable), hash (idempotent, prefix collisions, privacy leak), random (uniqueness check on hot path), pre generated pool (preferred: checks amortized off the hot path).
"Schema less" moves schema enforcement from the database to your application, it never removes the need to model.
Always name ID generation and secondary query handling explicitly; they are the two questions interviewers use to probe an otherwise clean model.


Part 8. Indexing The Hot Query.

Rung 4, Indexing: Making the Hot Query Fast.
The central trade: an index buys read speed by spending write speed and storage, add only the indexes that earn their keep.

Tier: Novice Lesson handle: A before/after for the shortener's hot query: the slow full scan version, the index that fixes it, a plain explanation of linear to logarithmic complexity, an honest statement of the index's write and storage cost, and one index you would decline to add and why.

Intuition.

Imagine a 900 page textbook. You want every page that discusses "consistent hashing." Option A: read every page from 1 to 900, flagging occurrences. That is a full table scan, it works, and its cost doubles when the book doubles. Option B: flip to the index at the back, "consistent hashing, pp. 312, 447, 601, 788", and jump straight there.

That back of book index is not magic. Someone had to build it, sorting every meaningful term alphabetically, and it takes up real pages at the back. And if a term appears on nearly every page (like "database"), its index entry is barely helpful, you almost have to read the whole book anyway.

A database index is exactly this, maintained automatically. Declare an index on the short code column of the links table and the engine builds a separate sorted structure, typically a B tree, mapping short code values to row locations on disk. From then on, every lookup by short code jumps directly to the right place. And from then on, every insert or update to links must also update that structure, because the index must stay accurate.

This lesson is about adding exactly the right indexes, no more, no fewer, and speaking clearly about what each one costs.

What's actually happening.

Full scan vs index lookup, O(n) to O(log n).

Your URL shortener has grown to ten million rows in links. A redirect request arrives for short code x7q2r:

Without an index, the engine has no idea where x7q2r lives. It checks row one, then row two, and so on. In the worst case, the row is near the end, or doesn't exist, it reads all ten million rows. This is O(n): work scales linearly with row count. At ten million rows that is typically hundreds of milliseconds to seconds, depending on disk speed and row size; at one hundred million rows, roughly ten times worse.

With a B tree index on short code, the same query follows a tree path. A B tree is a balanced tree of wide, fixed size nodes: each node holds a sorted list of keys and pointers, to child nodes, or at the leaves, to table rows. Because each node fans out to on the order of a hundred children or more, ten million rows means a tree only about four levels deep. The engine descends root to leaf in a handful of node reads and follows the pointer to the row. A few reads instead of ten million. This is O(log n): doubling the dataset adds roughly one comparison to the path.

A B tree descent reaches the row in 4 node reads; a full scan may read all ten million rows to find the same one.

The practical effect: a query costing hundreds of milliseconds without an index typically costs single digit milliseconds with one, often sub millisecond if the index is in memory. That is why the query planner, the part of the engine that decides how to execute each query, chooses an index scan over a full scan whenever it estimates the index is selective enough to be worth it.

What an index actually is, a sorted side structure.

A B tree index is a physical object stored separately from the table, occupying its own pages on disk. Leaf nodes hold (key, row pointer) pairs in sorted key order; internal nodes hold separator keys and child pointers. The structure rebalances itself automatically as rows are inserted and deleted. (The "B" does not stand for "binary", B tree nodes are wide, holding many keys each, and its inventors never officially said what it stands for; "balanced" is a common reading.)

A hash index is a different structure: a hash table mapping key becomes row pointer. Exact equality lookups are O(1) on average, faster than a B tree for a point lookup. But hash indexes cannot support range queries, prefix matches, or sorting, because hashing destroys key order. B trees handle all of those, which is why general purpose relational databases default to B tree; hash indexes appear as an explicit option for narrow workloads.
Common misconception: "Hash lookups are O(1), so a hash index is strictly better for my lookup query." O(1) equality is real, but the moment your access pattern grows a range filter, a prefix match, or an ORDER BY, the hash index is useless for it. B tree is the default because access patterns evolve.

Both structures share the same fundamental property: they are side structures that point at rows in the main table, a fast navigation layer, not a copy of the rows.

Primary vs secondary indexes.

Every table (in practice) has a primary key, and the database automatically maintains an index on it. In some major engines, MySQL's InnoDB, SQL Server by default, the primary key index is the clustered index: table rows are physically stored in primary key order, so a primary key lookup lands directly on the row data. In others, PostgreSQL, Oracle by default, tables are heaps, and the primary key index is just an ordinary (if automatic) index pointing into the heap.

A secondary index is any index you add beyond the primary key. Its leaf entries hold the indexed key plus a pointer to the row, in clustered table engines, the primary key value; in heap engines, a direct row location. When the pointer is a primary key, fetching the full row takes two lookups: the secondary index to find the primary key, then the primary key index to fetch the row. This double lookup is called a key lookup or bookmark lookup, and it is part of the overhead of a secondary index.

The distinction matters practically: if your query only needs columns that are all present in the index itself, a covering index, the engine never touches the table rows at all. A covering index on lets the redirect query read long url straight off the index leaf. Zero extra lookups. This is one of the most powerful tuning moves available.
Common misconception: "The table has a primary key, so it's indexed, my query will be fast." The primary key index accelerates lookups by the primary key column only. gains nothing from an index on id. Every filtered column needs its own index to avoid a scan.

The cost, write amplification and storage overhead.

No index is free. Two costs are always real.

Write amplification. Every insert, update, or delete must also update every index covering the touched columns. Insert a new short link and the engine writes the row and a new entry into the short code B tree, maintaining sorted order, occasionally splitting a full node. Ten indexes on a table means up to ten times the write overhead of one. In a write heavy workload this shows up directly as reduced write throughput and higher insert/update latency.

Storage overhead. An index occupies disk proportional to row count and key size. A single B tree on an integer key over ten million rows can run to a couple hundred megabytes; a compound index over a wide string column at a billion rows runs to gigabytes. Where the working set must fit in memory, index storage translates to RAM pressure in the buffer pool, which itself affects how fast index lookups actually are.

An unused index is pure overhead: it costs write amplification and storage and returns nothing. This is common in long lived systems where access patterns changed but old indexes were never removed. Auditing for unused indexes and dropping them is legitimate maintenance that can meaningfully improve write performance.

Choosing the one index that serves the dominant pattern.

The shortener has one query that runs on every redirect, vastly more often than anything else:

This is the hot query. It runs millions of times a day and filters on short code. The index to create is on short code. Done.

What about other queries? An admin dashboard shows the most recent links:

This runs perhaps a few hundred times a day, only for admins. At ten million rows it might take a couple hundred milliseconds to scan and sort, uncomfortable, not catastrophic, and rare. Indexing created at would tax every insert forever to speed up a query that barely runs. The trade is unfavorable: decline it now, revisit if the dashboard becomes a hot path.

This is the core discipline: index the dominant access pattern; decline the rest until they become dominant. You are buying read speed by spending write speed and storage, spend that budget where the reads actually happen.

A secondary factor is cardinality, the number of distinct values in a column. An index on a low cardinality column (a boolean is active, a three value status enum) is nearly useless for selective lookups: if half the rows match, the planner often correctly decides a full scan is cheaper than chasing a million index pointers. High cardinality columns, unique codes, UUIDs, timestamps, benefit most.

The planner makes this judgment automatically from statistics about column distributions. But it can only choose among the indexes you gave it, and it will not remove the ones you built on columns it never uses.

The workflow (copy this).

Follow these six steps whenever deciding whether to add, keep, or remove an index.

Step 1: Identify the hot query.
What query does this system run the most? Shortener: the redirect lookup. Social feed: "20 most recent posts for user X." Ride hailing: "drivers within 5 km of this point." Name it and write it down. If uncertain, check application metrics or slow query logs for the query with the highest frequency or total time.

Step 2: Check whether it is scanning.
Any filter on a non indexed, non primary key column is a full scan. Confirm with the execution plan ( in PostgreSQL, EXPLAIN in MySQL, equivalents elsewhere): "Seq Scan" / "Full Table Scan" means unoptimized; "Index Scan" / "Index Seek" means the index is in play.

Step 3: Pick the column(s) the lookup filters on.
The index must cover the WHERE clause. For: short code. For: consider a compound index on, the engine finds the user's rows already in time order, skipping a separate sort.

Step 4: Add the matching index.
Express it as a CREATE INDEX statement (exact DDL varies by engine). Name it clearly. On large production tables, index creation has locking/concurrency considerations; many engines offer or an equivalent to avoid blocking writes.

Step 5: Confirm the planner uses it.
Re run the execution plan and verify it shows an index scan. If not, common for low cardinality columns or tiny tables, investigate; the planner may have a point. A few hundred row table is often faster to scan than to traverse via index, so the planner rightly ignores the index there.

Step 6: State the write and storage cost, and audit unused indexes.
Write down explicitly: "This index adds one additional write per insert/update to links and costs approximately X MB." On an existing system, pull index usage statistics and flag indexes with near zero scans for removal, verify they are truly unused across all code paths, not just recent traffic, but do not leave them in place out of inertia.

An index must pass three gates, serves the hot query, selective enough to use, affordable on writes, or you decline it.

Produce the artifact.

Below is the before/after artifact for the URL shortener's hot query, the concrete deliverable for this rung.

Pitfalls.

Pitfall 1: Indexing everything
The tell: more indexes on a table than the application has distinct access patterns, sometimes more indexes than columns. Teams add indexes reactively, one per slow query alert, and never remove any; every insert ends up triggering half a dozen B tree updates.
Fix: treat each index as a resource allocation. For every index, name the query it serves. If no query uses it, schedule it for removal. Audit index usage statistics at least once a quarter.

Pitfall 2: Indexing a low cardinality column
The tell: you index is active (boolean) or a three value status column, the planner ignores it, and the query is still slow.
Fix: understand why. If half the rows match, the planner correctly prefers a full scan, chasing a million index pointers to fetch half the table is slower than reading it sequentially. If you need plus, a compound index on or may help, depending on the distribution.

Pitfall 3: Forgetting that indexes slow writes
The tell: a team adds indexes to fix read latency, then later notices batch imports or high frequency write endpoints have become mysteriously slow. No one connects the dots.
Fix: whenever you add an index, ask "what is this table's write pattern?" For the shortener, writes are rare relative to reads, so the short code index's write cost is trivially small. On a table ingesting millions of events per second, the same index might be a serious problem. Know your read:write ratio before committing.

Pitfall 4: Assuming the primary key index covers secondary lookups
The tell: a developer sees links has a primary key on id, concludes "it's indexed, I'm fine," then filters on short code and wonders why it is slow.
Fix: the primary key index only accelerates lookups by the primary key column. Every other filtered column needs its own secondary index, a separate structure. A primary key index says nothing about.

Pitfall 5: Never auditing for unused indexes
The tell: a legacy table has twelve indexes from five years of feature work. Three of those features were removed; their indexes remain, silently taxing every write.
Fix: most relational databases track index scan counts. Periodically query the system catalog for indexes with zero or near zero scans over the past month, review, and drop the ones serving dead code paths. This is free write performance.

Pitfall 6: Expecting the index to help when the query planner cannot use it
The tell: you index email, but your query is. The index sits unused; the query still scans.
Fix: a standard B tree on email stores values as is; a predicate that wraps the column in a function (LOWER, YEAR, CAST) cannot match the stored keys. Solutions: a functional index on the expression itself (many engines support this), or normalizing the column at write time so queries match the stored form. Indexes match the exact expression in the WHERE clause, not the column name in isolation.

Terms used.
Index, a sorted side structure (separate from the table) that maps key values to row locations, allowing the database to jump directly to matching rows without scanning the entire table.
Full table scan, the access method where the database engine reads every row in the table sequentially to find matches. Cost is O(n): proportional to the number of rows.
B tree, balanced tree data structure used by most relational database indexes. Leaf nodes store (key, row pointer) pairs in sorted order; internal nodes store separator keys and child pointers. Depth is O(log n), making lookups O(log n). Supports equality, range, and prefix queries.
Hash index, index structure based on a hash table. Lookup by exact equality is O(1) average case. Cannot support range queries or sorting because hashing destroys key order.
Logarithmic vs linear, logarithmic (O(log n)) means work grows very slowly as data grows: doubling the dataset adds roughly one step. Linear (O(n)) means work grows in direct proportion to data size.
Primary key, the column (or combination of columns) that uniquely identifies each row. The database automatically indexes it; in some engines (InnoDB, SQL Server) the table rows are physically stored in primary key order (clustered index), while heap organized engines (PostgreSQL, Oracle by default) store rows unordered.
Secondary index, any index beyond the primary key, created explicitly to accelerate specific queries. Its leaf entries point at rows indirectly (via primary key in clustered engines, via row location in heap engines), which can require a second lookup to retrieve full row data.
Cardinality, the number of distinct values in a column. High cardinality (unique codes, UUIDs) means an index is highly selective and very useful. Low cardinality (booleans, small enums) means many rows match any given value, reducing the index's selectivity.
Query planner, the component of the database engine that decides how to execute a query: which indexes (if any) to use, in what order to join tables, whether to sort or hash. It uses statistics about table sizes and column distributions to estimate the cheapest plan.
Write amplification, the multiplier on write cost introduced by maintaining indexes. Each index on a table means each write to that table also triggers an index update. N indexes = up to N times the write work per row change.
Storage overhead, the disk space consumed by index structures. A B tree index stores key values and pointers for every row, typically consuming meaningful additional storage proportional to the number of rows and the key size.

Going deeper.

Read:
Look up B tree internals: how nodes split on insert and merge on delete, and why the tree stays balanced. The Wikipedia article on B+ trees (the variant most databases actually use, where all data lives in the leaves) is accurate and readable.
Read your database engine's documentation on index types and the EXPLAIN / command. Learning to read an execution plan is one of the highest leverage skills in applied system design, the plan tells you exactly what the planner decided and why.
For deeper treatment of covering indexes, partial indexes, and multi column compound indexes, look into the indexing chapters of any of the major database internals books covering PostgreSQL and MySQL.

Practice:
Take the URL shortener from rung 3. Write the redirect query explicitly. Add the short code index. Run EXPLAIN before and after. Confirm the access method changes from scan to index scan.
Design the access patterns for a Twitter like feed (user posts). The hot query is "fetch the 20 most recent posts by user X." What column(s) does the index go on? What is the write cost (users post frequently)? Is the trade favorable?
Find a table in any project you work on. Pull up index usage statistics for the last 30 days. Identify any indexes with zero scans. Document what query you believe they were added for. Decide whether to keep or remove each one.

Bridge to rung 5:
The hot redirect query is now fast, a handful of node reads instead of a ten million row scan. But it still hits the database: network round trip, buffer pool check, possibly disk I/O if the index page is cold. The next layer avoids the database entirely for the hottest reads by placing a cache in front of it. Rung 5, Caching, picks up exactly here: you will place a cache, choose how it gets populated and invalidated, and confront the central cache tradeoff, the faster read you get by not hitting the database comes at the cost of staleness. How stale is acceptable? That is rung 5's question.

Check yourself.
Why is a full table scan O(n) and a B tree lookup O(log n)? What happens to each when the table grows 100 no?
Your shortener's links table has a primary key on id. Will use that index? Why or why not?
Name the two costs every index imposes, and explain why the short code index is worth them while a created at index (for a rare admin query) is not.
You created an index on email, but still does a full scan. Why, and what are two fixes?
When would the query planner correctly ignore an index you created?

Answers
A scan examines every row, so work grows in proportion to row count: 100 no data = 100 no work. A B tree descends a balanced tree whose depth grows with the logarithm of row count: 100 no data adds only a handful of comparisons (e.g., 23 becomes 30 binary comparisons from 10M to 1B rows).
No. The primary key index only accelerates lookups by id. short code needs its own secondary index; without one, the query scans.
Write amplification (every insert/update must also update each index) and storage overhead (the index stores a key + pointer per row). The short code index serves a query running millions of times daily on a read heavy table, the trade is strongly favorable. The created at index would tax every insert forever to speed up a query that runs a few hundred times a day for admins.
The B tree stores email values as is; the predicate compares a function of the column, which cannot match the stored keys. Fixes: create a functional index on, or normalize the value (e.g., lowercase it) at write time so the plain index matches.
When the index would not help: low cardinality columns where a large fraction of rows match (sequential scan is cheaper than chasing pointers), or very small tables where scanning is faster than tree traversal.

TL;DR.
An index is a sorted side structure (usually a B tree) mapping key values to row locations, a back of book index the database maintains automatically.
Without it, a filtered lookup is a full scan: O(n). With it: O(log n), at 10M rows, 4, 5 node reads instead of 10M row reads; 100 no more data adds only 7 comparisons.
Every index costs write amplification (each insert/update also updates each index) and storage (key + pointer per row). An unused index is pure overhead, audit and drop.
The primary key index only helps primary key lookups; every other filtered column needs its own secondary index.
Hash indexes give O(1) equality but no ranges, prefixes, or sorting, that's why B tree is the default.
Low cardinality columns (booleans, small enums) make poor indexes; the planner will rightly ignore them.
Indexes must match the exact WHERE expression, cannot use a plain index on email.
Core discipline: index the dominant access pattern; decline the rest until they become dominant. For the shortener: index short code, decline created at.
Always verify with EXPLAIN before and after, and state each index's write/storage cost out loud.


Part 9. Caching Latency Vs Staleness.

Lesson 5, Caching: Buying Latency With Staleness.
The core trade: Put a small, fast copy of your hottest data in front of the slow store so most reads never touch the database, but name exactly what staleness you accepted to get there.

Tier: Intermediate Lesson handle: A cache plan for the URL shortener's read path: the chosen pattern justified from the read/write mix, what you cache and deliberately don't, a TTL and eviction policy, the invalidation story, and a one sentence tradeoff naming the accepted staleness.

Intuition.

Picture a kitchen with a basement pantry that holds everything and a small spice rack next to the stove. The pantry is the source of truth, but jogging downstairs for cumin mid recipe takes ten seconds instead of one, so the twelve spices you use daily live on the counter.

The counter copy can go stale: refill the jar with a different brand and forget to relabel it, and the counter lies. The counter can also run out of space, thirty jars and it's clutter. And if five cooks all find the cumin jar empty at the same moment, they all sprint to the pantry at once and stampede the stairwell.

That is caching in a paragraph. Pantry = database. Counter = cache. Daily spices = hot keys. Wrong label = TTL or invalidation failure. Clutter = eviction. Stairwell pile up = cache stampede. Every concept in this lesson lives in that kitchen.

What's actually happening.

Why a cache exists, the hot key skew.

If every row were read with equal frequency, a cache wouldn't help much, you'd need nearly the whole dataset in memory to see any benefit. Real traffic doesn't behave that way. It follows roughly a power law: a tiny fraction of keys, the hot keys, absorb the vast majority of reads. In a URL shortener, today's ten viral links account for half the redirect traffic. In a social network, a handful of celebrity profiles are fetched millions of times per hour while most profiles are barely touched.

This skew is what makes caching powerful. If five percent of your keys take eighty percent of your traffic, caching that five percent absorbs eighty percent of your database reads. You don't need infinite memory, just enough for the hot fraction of the working set, which is by definition small.

The latency numbers explain the payoff. An in process cache hit takes microseconds. A networked in memory store like Redis takes roughly a single digit millisecond round trip. A database read from a warm buffer pool might take five to twenty milliseconds; a cold read that hits disk can take tens to hundreds. The cache wins by keeping the answer somewhere physically closer and faster, RAM instead of disk, often on the same machine or rack.

The flip side: memory is expensive and finite. You must pick what deserves a spot on the counter.

The placement patterns and their personalities.

Four main patterns put a cache in front of a store. They differ in who reads/writes the cache and what they promise about consistency.

Cache aside (also called lazy loading) is the default, reach for it unless you have a specific reason not to. The application is in charge. On a read: check the cache; on a hit, return immediately; on a miss, read the database, store the result under that key with a TTL, and return it. On a write: update the database, then invalidate (or optionally update) the cache entry.

The cache aside contract: the app owns both the miss fill on reads and the delete on writes, forget either half and you get staleness.

Cache aside is pragmatic and explicit: you only cache what actually gets read, so cold data never occupies memory. The downside is that the first request after a miss (or after a deploy that wiped the cache) pays full database cost, and many simultaneous first reads can overwhelm the database. That's the stampede problem, covered below.

Read through moves cache population from the application into the cache layer itself (a smart client or caching proxy). On a miss, the cache layer fetches from the database on the app's behalf, stores it, and returns it. Application code is simpler, it only ever talks to the cache for reads, but you need a library or proxy that supports it, and you lose some visibility at the cache boundary.

Write through pairs naturally with read through. Every write goes to the cache layer, which synchronously writes the database before acknowledging. The cache is always fresh for recently written keys; the cost is that every write pays double and write latency rises. It makes sense when reads on recently written keys are frequent and even brief staleness is unacceptable.

Write behind (also called write back) is the most aggressive: the write is acknowledged as soon as the cache is updated, and the cache layer flushes to the database asynchronously, often batching. Write latency and database write load drop dramatically. The cost is serious: if the cache node crashes before flushing, writes are lost. You traded durability for throughput. Appropriate where losing a few seconds of data is tolerable, analytics counters, gaming leaderboards, view counts, and completely inappropriate for anything financial or safety critical.

For the URL shortener, each short code written once, then read potentially millions of times, cache aside is the natural fit. Writes are rare, so write through overhead buys nothing, and because mappings are immutable, a cached value is never wrong.

What to cache and what not to cache.

Three questions drive the decision:

Is this key read frequently? Hot keys are the primary candidates. A key read once a week wastes memory and adds complexity for no benefit.

Is the value expensive to compute or retrieve? A slow join, a third party network call, or an aggregation over millions of rows earns its cache slot far more than a cheap point read.

Is the read to write ratio high? A key written every five seconds and read once a minute gains nothing: invalidation or TTL churn evicts it before anyone reads it, so the hit rate stays near zero.

All three gates must pass, frequency, read skew, and product level staleness tolerance, before anything earns a cache slot.

Good candidates: the short code becomes long URL mapping (written once, read millions of times, tiny value); a social profile (changes rarely, read thousands of times a day); product catalog and category pages. Bad candidates: account balances (write frequent and correctness critical, staleness is unacceptable); shopping carts (write heavy, user specific, no hot key skew to exploit); audit logs and event streams (never read back through the cache path); anything that changes faster than your TTL.

There is a subtler anti pattern: caching at the wrong granularity. A full rendered HTML page is very coarse, one write to any field on that page invalidates the whole entry. Individual records are fine grained, each write invalidates exactly one entry. Choosing the granularity is part of the design.

The hardest problem: invalidation.

Phil Karlton's famous quip, that there are only two hard things in computer science, cache invalidation and naming things, survives because it is true. Invalidation sits at the intersection of concurrency, consistency, and operational complexity.

TTL (time to live) is the simplest strategy: every entry carries an expiry, after which it is evicted or overwritten on the next read. No coordination between writer and cache is needed. The price is staleness for up to the TTL: with a sixty second TTL, users may see data sixty seconds out of date. For a URL shortener where links rarely change, an hour is fine; for a bank balance, any TTL is too long. TTL alone is sufficient when the staleness window is acceptable to the product.

Explicit invalidation on write is the precise approach: every write also deletes or updates the affected cache entries. In cache aside, the standard idiom is to delete on write rather than update, so the next read repopulates fresh from the database. Deleting avoids a race: if you update the cache with new value V while another thread that read V−1 is about to write it back, you can end up with a stale entry that no TTL will rescue promptly.
Common misconception: "On a write, update the cache with the new value, it's fresher than deleting." Updating opens the race above; a concurrent reader can clobber your update with the old value. Delete on write forces the next reader to fetch the authoritative value. Delete, don't update, unless you've specifically engineered around the race.

The challenge at scale is fan out: the writer must know every cache key a write affects. A profile update might invalidate the profile entry, every cached search result containing it, and every cached feed item displaying it. Keeping that fan out under control is one of the central complexity costs of caching.

The cache stampede (also called dog pile effect or thundering herd) is the failure mode where a popular entry expires and dozens or hundreds of simultaneous requests all miss at once, all race to the database to recompute the value, and all write it back simultaneously. The database goes from near zero load to massive load in an instant.

Mitigations, in order of robustness: TTL jitter, expire entries between, say, 3540 and 3660 seconds instead of exactly 3600, so mass expiries don't align. Probabilistic early refresh, a request that finds an entry near expiry refreshes it early with small probability, so the cache is renewed before it actually expires. A lock on population, the first miss acquires a distributed lock, repopulates, and releases; other concurrent misses wait briefly and read the fresh entry. Most complex, but eliminates the stampede for very hot keys.

Eviction policies.

When the cache is full, something must go. The eviction policy decides what.

LRU (Least Recently Used) evicts the entry touched least recently, if you haven't used it in a while, you probably won't soon. LRU fits the typical hot key distribution: popular keys stay resident, the cold long tail gets evicted.

LFU (Least Frequently Used) evicts the entry with the fewest total accesses. It rewards consistently popular keys, a key read a million times but quiet for five minutes probably deserves its slot more than one read twice five minutes ago. Costs: tracking counts adds overhead, and LFU adapts slowly when traffic shifts (a formerly hot key keeps its high count and lingers).

FIFO (First In, First Out) evicts the oldest entry by insertion time. Simple, but ignores access patterns; rarely right for production.

Random eviction picks a victim at random. Surprisingly competitive with LRU in many workloads: under hot key skew, a random victim is statistically likely to be cold. Simpler than LRU, no bookkeeping.

For a URL shortener's read cache, LRU is the sensible default: today's viral codes stay near the front of the LRU order; codes untouched for days drift back and get evicted first.

The spine: staleness is the price of the ticket.

Every caching decision is a purchase: you buy latency and throughput by surrendering freshness. The question is never "should I use a cache?" but "how stale can I afford to be, and is the price right for this data?"

For a URL shortener, mappings are immutable in most designs, staleness is essentially free, because the database copy never changes. A TTL of a day or a week would go unnoticed.

For an account balance, one second of staleness is dangerous: a user sees sufficient funds, clicks purchase, but another device already spent the money. The right answer is not to cache balances at all, or to cache them only for display with a very short TTL and never use the cached value for write decisions.

The fundamental principle: how stale is tolerable depends on the product, not the technology. The cache doesn't decide; the product requirements decide. Your job is to make that decision explicit so anyone reading the design can audit the tradeoff.
Common misconception: "A cache makes the system faster, so adding one is always a safe improvement." A cache adds a second copy of truth that can disagree with the first. If you can't state the staleness window and the invalidation contract, you haven't added speed, you've added an unversioned consistency bug waiting for traffic.

The workflow (copy this).

Use this six step sequence every time you add a cache to a design.

Step 1: Confirm read heaviness and hot key skew.
Verify the read:write ratio makes caching worthwhile, 95% reads is an excellent candidate; 50/50 is marginal. Then look for skew: if a small fraction of keys takes a large fraction of traffic, a small cache absorbs most reads. If traffic is flat across keys, hit rate will be low and the complexity may not pay.

Step 2: Pick the pattern from the read/write mix.
Read heavy, write infrequent (URL shortener, profiles, catalog): cache aside. Read heavy where freshness on recently written records matters: write through. Write heavy needing burst absorption: write behind (accepting the durability risk). Read through is a cache aside variant that simplifies app code if your library supports it.

Step 3: Choose what to cache.
Make a short explicit list: "We cache X, Y, Z. We deliberately do not cache A, B, C", with a reason for each. Hot, expensive, read heavy data goes in. Write heavy, consistency critical, rarely read data stays out.

Step 4: Set the TTL and eviction policy.
Long TTL (hours to days) for immutable or rarely changing data; short TTL (seconds to minutes) for frequently changing data, and question whether caching that is worthwhile at all. Choose LRU unless you have a specific reason otherwise. Size the cache from the hot working set: distinct hot keys no value size.

Step 5: Define invalidation on writes.
Write down, explicitly, what happens to the cache on each write. TTL only: state the maximum staleness window and confirm the product tolerates it. Explicit invalidation: name every cache key deleted or updated per write type, and couple the invalidation to the database write path, not optional, not an afterthought.

Step 6: State the staleness you accept.
One sentence naming the trade: "We accept up to sixty seconds of staleness on URL mappings in exchange for near zero database read load on hot links." This forces the decision into the open for future readers.

Produce the artifact.

Copy this fenced block and fill it in for your design.

Pitfalls.

Pitfall 1: Caching write heavy data.
The tell: invalidation logic runs more often than the cache is read; hit rate near zero for the entries you thought were worth caching.
Fix: Estimate the read:write ratio per key type before caching. If writes outpace reads, don't cache it.

Pitfall 2: Ignoring invalidation until users complain.
The tell: users report old data, a deleted photo still showing, yesterday's price after a promotion ended. Invalidation was an afterthought or absent.
Fix: Design invalidation with the cache, not after it. Write the invalidation contract in step 5 before code. Test it: write a value, update the backing store, verify the next read returns the new value.

Pitfall 3: No eviction policy, or a cache that grows without bound.
The tell: cache node memory climbs for days until the process crashes or the OS swaps and performance collapses.
Fix: Always configure a memory limit and eviction policy. In Redis, maxmemory and; in process libraries accept a max entry count or byte size at construction. Size from the hot working set, set the limit slightly above, let LRU do the rest.

Pitfall 4: Cache stampede on popular key expiry.
The tell: periodic sharp bursts of DB load that correlate with the TTL of your hottest entries, then settle.
Fix: TTL jitter to spread expirations. For your single most trafficked key (viral URL, pinned tweet, featured product), consider a background refresh job that repopulates before expiry so that key is never cold.

Pitfall 5: Treating the cache as a source of truth.
The tell: reads have no database fallback, so a cache flush (deploy, memory pressure, maintenance) produces empty results or errors.
Fix: The cache is a best effort read accelerator; the database is the source of truth. Every cache read needs a miss path to the database. A system that breaks when the cache is empty turns every eviction into an incident.

Pitfall 6: Wrong granularity of caching.
The tell: a single field update invalidates a large cached object that is expensively recomputed, or entries are so fine grained that their count explodes and memory savings vanish.
Fix: Cache at the granularity of a natural read unit, a profile page, a product listing, a short code mapping, not individual database fields, and not entire multi record pages unless those pages rarely change.

Terms used.
Cache: A small, fast storage layer holding copies of frequently accessed data so reads can be served without hitting the slower primary store.
Cache hit: A read that finds its key already in the cache; no database trip needed.
Cache miss: A read that does not find its key in the cache; the application falls back to the database and usually stores the result for next time.
Cache aside: A pattern in which the application checks the cache on reads, populates it on misses, and invalidates entries on writes. Also called lazy loading.
Read through: A pattern in which the cache layer itself fetches from the database on a miss; the application only ever talks to the cache.
Write through: A pattern in which every write goes through the cache layer, which synchronously writes both cache and database before acknowledging. Fresh cache, higher write latency.
Write behind: A pattern in which writes are acknowledged once the cache is updated and flushed to the database asynchronously. Lower write latency and DB load, at the risk of data loss if the cache crashes before flushing.
TTL (time to live): The duration after which a cache entry is considered stale; the next read after expiry is a miss.
Eviction: Removing an entry to make room when the cache hits its memory or entry count limit.
LRU (Least Recently Used): An eviction policy removing the least recently accessed entry; keeps hot keys resident, evicts cold ones.
Invalidation: Removing or updating a cache entry when the underlying data changes, so future reads don't return stale values.
Staleness: A cache entry holding a value that no longer matches the authoritative database value. Bounded by the TTL in a TTL only scheme, or by the correctness of explicit invalidation.
Cache stampede: Many simultaneous requests missing an expired popular entry at once and overwhelming the database with concurrent reads. Also called dog pile effect or thundering herd.
Hot key: A key receiving a disproportionately large share of traffic; the top few hot keys often account for the majority of reads in a skewed workload.

Going deeper.

Read:
Study the Redis documentation on eviction policies ( options) to understand the practical tradeoffs between LRU, LFU, and random eviction at the implementation level.
Look up "cache invalidation patterns" in the context of distributed systems, the Facebook Memcached paper ("Scaling Memcache at Facebook") is a landmark description of how invalidation complexity grows when you have hundreds of cache servers and many database replicas.
Read about probabilistic cache expiry (also called XFetch) as a concrete algorithmic approach to preventing stampedes without locks.

Practice:
Take the URL shortener from Lesson 4. Add an explicit cache plan: write out the six step workflow for it. Vary the assumptions, what changes if short codes are mutable (a premium feature lets users retarget their link)? Now invalidation matters and the "immutable = no invalidation needed" reasoning breaks down.
Design a cache plan for a social network's user profile page. The profile changes a few times per week at most but is read thousands of times per day per active user. Pattern? TTL? What do you invalidate on a profile update?
Think through a cache plan for a flash sale e commerce site. Prices and inventory change rapidly during a sale; product descriptions change rarely. Which fields do you cache, with what TTL? What happens if the cache serves $50 but the database already says $40 because a flash discount just activated?

Bridge to Rung 6:
Caching gives you enormous read throughput from a single database, but it doesn't solve what happens when that database goes down. The cache is a read accelerator; the database is still the single node accepting writes and holding authoritative state, one hardware failure or botched deployment and the write path goes dark. The answer is replication: followers that hold a copy of the data, so reads continue from a follower when the leader is down and a follower can be promoted when the leader fails. Rung 6 adds replicas, forces you to reason about replication lag (its own form of staleness, distinct from cache staleness), and places your system on the strong to eventual consistency spectrum. Everything you learned about staleness carries forward, a replica experiencing replication lag is, in a precise sense, a cache with an unpredictable TTL.

Check yourself.
Why does hot key skew make caching effective even with a cache far smaller than the dataset?
In cache aside, why is delete on write safer than update on write?
A teammate proposes caching shopping cart contents "because carts are read on every page." What two questions expose why this is a bad candidate?
What is a cache stampede, and what are three mitigations in order of increasing robustness?
Write the one sentence staleness tradeoff for the URL shortener's cache plan.

Answers
Traffic follows roughly a power law: a small fraction of keys absorbs most reads. Caching just that hot fraction (e.g. 5% of keys taking 80% of traffic) absorbs most database reads, so the cache only needs to hold the hot working set.
Update on write races with concurrent readers: a reader holding the old value can write it back after your update, leaving a stale entry with no TTL rescue coming soon. Delete forces the next reader to fetch the authoritative value from the database.
"Is the read to write ratio high?" (carts are write heavy, so invalidation churn kills the hit rate) and "is there hot key skew?" (carts are per user with no shared hot keys, so there is no skew to exploit).
A popular entry expires and many simultaneous requests all miss at once, racing to the database and overwhelming it. Mitigations: TTL jitter (spread expirations), probabilistic early refresh (renew before expiry), and a lock on population (only the first miss recomputes; the rest wait).
Something like: "We accept up to 1 hour of staleness on URL mappings in exchange for absorbing 95% of redirect reads in cache, and since mappings are immutable, a cached value is always correct."

TL;DR.
Caching buys latency and throughput by accepting staleness, always name the staleness you accepted.
It works because of hot key skew: a small fraction of keys takes most traffic, so a small cache absorbs most reads.
Patterns: cache aside (default; app fills on miss, deletes on write), read through (cache layer fills), write through (sync double write, fresh but slower writes), write behind (async flush, fast but can lose data on crash).
Cache only what passes three gates: read frequently, high read:write ratio, staleness tolerable for the product.
Invalidation: TTL when the staleness window is acceptable; delete on write (not update) for precision; jitter/early refresh/population lock against stampedes.
Eviction: LRU is the sensible default; configure a memory limit or the cache grows until something breaks.
The cache is never the source of truth, every read needs a database fallback on miss.
URL shortener answer: cache aside, LRU, long TTL with jitter, no invalidation needed because mappings are immutable.


Part 10. Replication And The Consistency Bill.

Replication and the Consistency Bill.
Every copy you make is a promise you have to keep: add replicas for read scale and survival, then decide, deliberately, how much staleness you're willing to let users see.

Tier: Intermediate Lesson handle: Replication plan added to the running design: topology justified, write and read paths drawn, one concrete lag induced bug named with its specific fix, and a placement on the strong to eventual spectrum defended from the product's actual tolerance.

Intuition.

Picture a restaurant kitchen during the Saturday dinner rush.

One head chef owns the master recipe binder, the single authoritative source for every dish. When she updates a sauce or crosses out an ingredient, that change lives in her binder first. Nowhere else.

Twelve line cooks each work from their own photocopy of the binder. They can all plate dishes simultaneously, so the kitchen serves a hundred covers an hour instead of what one cook could manage.

Here is the catch. When the head chef edits her binder at 6:45 PM, "reduce the salt in the vinaigrette", the edit does not teleport into every copy. A runner carries the updated page to each station. Until it arrives, a line cook serving table 12 at 6:46 PM plates the old recipe. The vinaigrette is too salty. A few seconds of lag between the chef's edit and the cook's action showed up on a plate.

The customer at table 12 sees stale data. That is the consistency bill you pay for read scale.

This is exactly what happens when you add read replicas to a database. The primary (the head chef) takes all writes. The replicas (the line cooks) receive those writes asynchronously and apply them to their local copy. While a replica is catching up, it serves slightly stale reads. Most of the time the lag is a few milliseconds and nobody notices. Sometimes, under load, after a network hiccup, or during a heavy batch write, it grows to seconds, and users notice in ways that feel like bugs.

The entire art of this rung is understanding that gap, knowing when it matters for your product, and choosing the exact fix that closes just enough of it without killing your throughput.

What's actually happening.

Why replicate, read scale and survival from one mechanism.

Replication means keeping a copy of the same data on more than one machine. You do it for two distinct reasons that happen to use the same infrastructure.

Read scale. A single database server can only process so many queries per second before it becomes the bottleneck. If your read:write ratio is high, a social feed, a product catalog, a user profile service, spread read traffic across replicas while funneling all writes to a single primary. Five replicas each handling a fifth of your read load means five times the read throughput, without splitting the data or complicating write logic.

Survival (high availability). If your single database server dies, your product dies with it. With replicas, you have a promoted successor: when the primary fails, one replica is promoted to become the new primary. The window of unavailability shrinks from "however long it takes to restore from backup" to "however long it takes to detect failure and reroute traffic", often seconds to a minute.

Both benefits come from the same act, copying the data to another machine, and carry the same tradeoff: that copy might lag behind the original.
Common misconception: Replicas do not speed up writes. In a leader follower setup, every write still goes through one leader; replicas multiply read throughput only. If writes are the bottleneck, you need partitioning (Rung 7), not more replicas.

Leader follower, multi leader, and leaderless.

The three main topologies differ in how many machines can accept writes.

Leader follower (single leader, primary replica). One designated machine, the leader or primary, accepts all writes. It writes to its own storage, then streams those writes to followers (replicas, secondaries) as a replication log. Followers apply the log and answer read queries. This is the default topology in most traditional relational databases and many managed cloud databases.

The write path is simple: all writes go to one place, so there is never a conflict about who has the authoritative version. The cost is that the leader is a single writer, your write throughput ceiling, and if it goes down, you need a failover process (automatic or manual) to promote a follower. Reads can go to any follower: cheap, fast, and linear to scale. The risk is replication lag, dissected below.

Multi leader (multi primary). Two or more machines accept writes simultaneously, typically so writes can land in more than one geographic region, Europeans write to a European datacenter, Americans write locally, and the datacenters replicate to each other.

The benefit is low latency writes from anywhere plus continued write availability if one region goes dark. The cost is that two leaders can accept conflicting writes for the same record at the same time. You now need a conflict resolution strategy: last write wins by timestamp (lossy and vulnerable to clock skew), application level merge (expensive to build), or data structures that are naturally merge friendly (counters and sets, not free form text). Multi leader carries a heavy complexity tax, do not reach for it until geo distributed writes are a real requirement.

Leaderless. No single machine is designated the writer. The client sends writes to multiple replicas simultaneously and considers the write successful once a quorum, say, two out of three, confirms it. Reads also go to multiple replicas in parallel; the client takes the most recent value from the quorum.

Leaderless systems trade coordination for raw availability. With no leader to route around, the system absorbs individual node failures without pausing writes. The tradeoff is that the client bears more coordination logic, and strong consistency requires a strict quorum configuration (writes to W nodes, reads from R nodes, where W + R N, the total replica count).

Takeaway: leader follower is the default; only leave it when geo writes or extreme write availability force you to, and only with a conflict plan in hand.

Replication lag and the read your writes bug.

Replication lag is the delay between when a write is committed on the leader and when it appears on a follower. On a healthy same datacenter network, lag is milliseconds. Under load, cross region replication, a follower catching up after a restart, or a network partition, lag can grow to seconds. Milliseconds of lag is invisible to users. Seconds of lag is not.

The most notorious lag induced bug is the read your writes failure:

Takeaway: the write succeeded, the bug is reading from a lagging follower immediately after that same user's write.

"I just posted something and it disappeared" is one of the most common user complaints in consumer apps running follower reads with naive routing. The user, confused, posts again, now there are duplicates, or assumes the app is broken and contacts support.

A second class of bug is the monotonic reads violation. A user refreshes their inbox. The first refresh hits follower A (200 ms behind); the second hits follower B, which just restarted and is 4 seconds behind. Newer messages appear on refresh one, then vanish on refresh two. Time appears to go backwards. It's just two followers with different lag, but it feels like data loss.

Fixes, route post write reads to leader, read your writes, monotonic reads.

These are targeted fixes, not blunt instruments. You do not need to abandon replicas.

Read your writes consistency. After a user performs a write, route their subsequent reads to the leader for a short window, until the replica has confirmed catch up, or for a fixed period like one second. Implementation: stamp the write with a sequence number or timestamp, pass that token to the client, and have the read path refuse to serve from a follower whose replication position is behind the token. The user sees their own write; everyone else still reads cheaply from followers. This is the minimum fix for the "my post disappeared" bug.

Monotonic reads. Route a given user's reads to the same follower for the session (e.g., consistent hash of user ID). You may see stale data, but never older data on a later read than an earlier one, time does not go backwards.

Synchronous replication for critical writes. Configure specific writes, or tables, to wait for at least one follower to acknowledge before returning success. A follower is then guaranteed to have the data before the user sees the success screen. The cost is higher write latency and reduced write throughput. Appropriate where staleness is unacceptable: payment confirmations, password resets, anything the user will immediately verify.

The key insight: these are not binary choices. Run a mostly eventual system with surgical read your writes and synchronous replication only where it matters. Pay the bill on the specific rows that need freshness, not across the board.

CAP made practical and PACELC.

The CAP theorem: in the presence of a network partition, some nodes cannot communicate with others, a distributed system must choose between Consistency (every read sees the latest write) and Availability (every request gets a response, even if stale). You cannot guarantee both during a partition.

The useful framing is not a static label but a question you answer at partition time: "When my replicas cannot reach the leader, do they keep serving potentially stale reads, or refuse to serve until connectivity is restored?"
Serve stale reads becomes availability over consistency. Fine for a social feed where a few seconds old post is acceptable.
Refuse to serve becomes consistency over availability. Right for a bank balance, wrong data is worse than no data.

Most consumer products default to availability. Most financial and medical systems default to consistency.
Common misconception: CAP is not "pick two of three." Partition tolerance isn't optional, networks will partition. The real choice is only C vs. A, and only during a partition. In normal operation CAP says nothing; that's what PACELC covers.

PACELC extends the picture: even with no partition, the normal state of a healthy system, there is a tradeoff between latency and consistency. If every read must reflect the latest write, every read must coordinate with the leader (or wait for a synchronous quorum), which costs latency. If you want low latency, you must allow reads from replicas that might lag. PACELC: during a Partition choose Availability or Consistency; Else choose Latency or Consistency.

This is the more practically useful framing. The question is not just "what happens if the network breaks" but "what latency am I willing to charge users in normal operation to guarantee freshness?" A nearby replica can serve very low latency, slightly stale reads; a synchronous confirmation from a leader on another continent adds hundreds of milliseconds to every read. That is the latency consistency dial.

The strong to eventual spectrum as a product decision. Strong consistency: every read sees the most recent completed write. Eventual consistency: if writes stop, replicas converge, but during active writing, different replicas may serve different values. Between the poles are named intermediate points: read your writes, monotonic reads, consistent prefix reads (writes never appear out of order), and bounded staleness (data no older than X seconds). These map directly to observable user experiences, and the right placement is a product decision made from the product's real tolerance, not a default you inherit from the database.

The workflow (copy this).

Follow these six steps every time you add replication to a design.

Step 1: Decide why you're replicating.
Name the driving reason explicitly: read scale (read QPS exceeds one machine), high availability (single node failure is catastrophic), or geo distribution (multiple regions need low latency writes). The reason determines the topology.

Step 2: Pick the topology.
Read scale or HA in a single region: leader follower is almost always the right default. Simple, battle tested, low coordination overhead.
Geo distributed writes where cross region latency on every write is unacceptable: consider multi leader, with a concrete conflict resolution strategy identified upfront.
Write availability over correctness (analytics ingestion, certain IoT workloads): leaderless is worth evaluating.
Write down the topology and the one sentence justification.

Step 3: Draw the write path and the read path.
Literally trace it. Where does a write land first? Does it travel to replicas synchronously before success is returned, or asynchronously after? Where can reads be served from? Are any reads required to go to the leader? This diagram is the artifact, it forces precision and makes the lag window visible.

Step 4: Identify the lag induced bug.
Ask: what is the worst user visible thing that happens if a follower is ten seconds behind? Name one concrete scenario. "User submits a review, refreshes their profile, review is missing." "User changes their password, tries to log in, old password is still accepted." This is not hypothetical, it will happen.

Step 5: Apply the targeted fix.
Match the bug to the minimum fix. Read your writes bug: route post write reads for that user to the leader or use a replica position token. Monotonic reads bug: pin the user session to a single follower. Password or payment scenarios: synchronous replication or always leader reads for that specific path. Do not over fix, do not make every read synchronous because one edge case requires it.

Step 6: Place on the consistency spectrum and defend it.
State explicitly: "This system is eventual consistency with read your writes for the user's own content." Or: "Account balance reads go to the leader, strong consistency there, eventual everywhere else." Then defend it from the product requirement: "The product team has accepted that a user might see a post from another user up to two seconds late. They have not accepted that a user might see their own post missing." That is your defense.

Produce the artifact.

Paste this block into your running design document. Fill every field. Leave nothing as "TBD."

Pitfalls.

Pitfall 1: Assuming followers are instantly current.
The tell: you add read replicas to relieve load, then get bug reports that look like data loss, users can't see records they just created, updates appear to revert. You're reading from followers immediately after writes without any routing logic.
Fix: audit every read path that follows a write in the same user flow. Apply read your writes routing or a replica position check on those paths. The rest of your reads can stay on followers.

Pitfall 2: Multi leader without a conflict resolution plan.
The tell: two users in different regions update the same record simultaneously, and one update silently disappears. Or your system picks a winner by wall clock timestamp, and clock skew causes recent writes to be overwritten by older ones.
Fix: before choosing multi leader, define the conflict resolution strategy for every write heavy entity. Last write wins requires synchronized clocks and accepts data loss. Application level merge requires keeping both versions and reconciling. CRDTs (conflict free replicated data types) work for specific data shapes. If you cannot define a satisfactory strategy, reconsider whether single leader with cross region read replicas is sufficient.

Pitfall 3: Treating CAP as "pick two" trivia rather than a partition time operational choice.
The tell: you say "we chose AP" in the design document and never revisit it, then are surprised when a follower partitioned for thirty seconds serves badly stale data on a critical path.
Fix: CAP is a decision about what your system does when connectivity breaks. Document it as a behavior: "During a network partition, read replicas will continue serving reads from their local state rather than returning errors." Then evaluate that behavior per read path. Some paths should return errors during extended partitions; others genuinely tolerate stale data. Make the choice per path, not per system.

Pitfall 4: Ignoring the no partition latency cost (PACELC).
The tell: you chose "consistency" because it sounds safer, then discover every read now requires a round trip to a leader in another datacenter, adding 150 ms to the median request. Technically correct, too slow to be useful.
Fix: separate the partition time decision from the normal operation decision. For normal operation, ask: what is the latency cost of guaranteeing consistency here, and is it worth it? Often the answer is consistency on writes, eventual reads for most paths, and leader reads for the few paths where staleness causes real harm.

Pitfall 5: Promising strong consistency you cannot operationally deliver.
The tell: the design document says "strong consistency" but the implementation uses asynchronous replication, and under load the system quietly degrades to eventual behavior. Nobody notices until an incident.
Fix: strong consistency is a specific operational commitment, every read goes to a node that has confirmed the latest write, meaning either all reads on the leader or synchronous quorum reads. If you cannot guarantee that in production, do not promise it. Be explicit about the model you can actually operate: "We target eventual consistency with typical lag under 500 ms, and read your writes routing for user owned content."

Terms used.
Replication: storing copies of the same data on multiple machines, so reads can be served from multiple nodes and the system survives the failure of any single node.
Leader / Primary: in a leader follower topology, the single machine that accepts all write operations. The authoritative source for current state.
Follower / Replica / Secondary: a machine that receives a stream of writes from the leader, applies them to its local copy, and serves read queries. It does not accept client writes directly.
Multi leader: a topology where two or more machines accept writes simultaneously. Required for geo distributed write performance; introduces write conflicts that require an explicit resolution strategy.
Leaderless: a topology where writes go directly to multiple replicas in parallel, and a write succeeds once a quorum confirms it. No single machine is the authoritative writer.
Replication lag: the delay between when a write is committed on the leader and when it is visible on a follower. Normally milliseconds; can grow to seconds under load or network issues.
Read your writes consistency: after a user performs a write, any subsequent read by the same user reflects that write. Implemented by routing post write reads to the leader or to a replica confirmed to be past the write's position.
Monotonic reads: a user never sees older data on a later read than on an earlier one within the same session. Implemented by pinning a user's reads to a single replica.
Strong consistency: every read reflects the most recent completed write, regardless of which node serves it. Requires coordination (leader reads or synchronous quorum reads) and pays a latency cost.
Eventual consistency: if writes stop, all replicas converge to the same value. During active writes, different replicas may return different values. The weakest model and the cheapest in latency.
CAP theorem: during a network partition, a distributed system must choose between Consistency (every read sees the latest write) and Availability (every request gets a response). You cannot guarantee both when nodes cannot communicate.
PACELC: extends CAP with the normal operation tradeoff, even without a partition, there is a choice between Latency and Consistency. Low latency reads allow slight staleness; guaranteed fresh reads require coordination that adds latency.
Partition (network): a condition where some nodes cannot communicate with others; messages are lost or indefinitely delayed. CAP's "P."
High availability (HA): the system continues operating when individual components fail. In replication, HA means promoting a follower when the primary dies.
Failover: detecting that the leader has failed, promoting a follower to be the new leader, and rerouting client traffic. Automatic (common in managed databases) or manual.

Going deeper.

Read:
For a deeper treatment of how replication logs work, how follower catch up operates after a restart, and the precise definitions of the consistency models named here, the distributed systems literature on state machine replication and logical clocks is foundational.
Revisit the Rung 5 caching lesson. The interaction between cache invalidation and replication lag is subtle: a cache might serve a value that was already stale on the follower it was populated from.

Practice:
Take the running design you built in Rungs 1 5 (a feed or a URL shortener). Add a concrete replication plan using the artifact template above. Identify the one read path most likely to produce a read your writes failure and write the fix routing logic in pseudocode.
Sketch the replication plan for two different products: a social feed (high read QPS, user generated content, eventual consistency acceptable) and a banking transaction ledger (correctness critical, staleness unacceptable). Notice how different the consistency spectrum placements are, and why.

Bridge to Rung 7, Partitioning and Sharding:
Replication copies the entire dataset to multiple machines, every replica holds everything. This works until the dataset is too large for one machine, or write throughput exceeds what a single leader can handle. Then replication alone cannot save you: you must split the data across machines, each responsible for only a slice. That is sharding. The partition key decision in Rung 7 is as consequential as the topology decision here: the wrong key produces hot spots that bottleneck one shard the same way an overloaded leader bottlenecks the whole system. Read scaling through replication, write and size scaling through partitioning, both layers active in any system at sufficient scale.

Check yourself.
Your app adds read replicas and users start reporting "my post disappeared right after I submitted it." What exactly happened, and what is the minimum fix?
What is the difference between the guarantee read your writes provides and the guarantee monotonic reads provides, and how is each typically implemented?
In a leaderless system with N=3 replicas, why does W=2, R=2 give you consistent reads while W=1, R=1 does not?
A teammate says "we're a CP system, so we're safe." What two follow up questions does PACELC tell you to ask?
When does replication stop being enough, forcing you into partitioning/sharding?

Answers
The write committed on the leader, but the post write read was routed to a follower that had not yet applied the replication. Minimum fix: read your writes routing, send that user's reads to the leader for a short window, or use a replica position token so reads only go to followers caught up past the write.
Read your writes: a user always sees their own writes (route post write reads to the leader or a caught up replica). Monotonic reads: a user never sees time go backwards across successive reads (pin the user's session to one follower, e.g., by consistent hashing the user ID).
W + R N guarantees the read quorum and write quorum overlap in at least one node, so every read touches at least one replica with the latest write. With W=1, R=1 (sum 2, not 3), a read can hit a replica the write never reached.
First: "What does the system actually do during a partition, refuse to serve, on which paths?" Second: "What latency are we paying in normal operation for that consistency, and is it worth it per path?" (PACELC: partition becomes A or C; else becomes L or C.)
When the dataset no longer fits on a single machine, or write throughput exceeds what one leader can absorb. Replicas each hold the full dataset and only scale reads; splitting data across machines (sharding) scales writes and size.

TL;DR.


Part 11. Partitioning Sharding And Keys.

Rung 7, Partitioning, Sharding, and the Keys That Decide Everything.
The single most consequential choice in a sharded design: the partition key determines where every row lives, how every query routes, and whether your system grows gracefully or collapses under one celebrity's traffic spike.

Tier: Advanced Lesson handle: A shard scheme for the growing product, partition key and strategy justified, hot key/celebrity risk and a concrete mitigation, one query or transaction sharding makes hard plus your coping plan, and a resharding runbook for when a shard runs hot.

Intuition.

Picture a fulfillment company that started as a single warehouse. For years it worked fine. Then the product took off: the warehouse maxed out its floor space, forklifts queued three deep at the single loading dock, and the inventory system, one server, one database, began returning errors at 2 a.m. on Black Friday.

So management opens regional warehouses: Philadelphia for the Northeast, Dallas for the South, Phoenix for the West. They need exactly one thing before the first pallet moves: a rule for which region holds which SKU. That rule is the partition key.

Pick the rule carelessly and you get disaster. Partition by "product category" when 70 percent of sales are electronics, and Philadelphia overflows while Phoenix shelves gather dust. The split helped in theory but made things worse in practice because the rule created uneven load.

Pick it well and you get near linear growth: add a warehouse, move a bounded slice of inventory, serve the same traffic across more hardware. And since moving inventory between warehouses is expensive and error prone, you'd better get the rule right the first time, or be very deliberate about when and how you change it.

That is sharding. Warehouses are your database nodes, SKUs are your rows, the partitioning rule is the key you choose. The rest of this lesson is how to choose it, what happens when you choose wrong, and how to survive the resharding you will eventually need.

What's actually happening.

Why sharding becomes necessary.

Before sharding, you scale a single database vertically: bigger machine, more RAM, faster disks. Vertical scaling is easy at first and eventually hits a wall, and well before the biggest available machine's ceiling, the write throughput of a single leader becomes the constraint.

Replication (Rung 6) extends read capacity, but writes still funnel to one leader. A single leader in a well tuned relational database handles on the order of tens of thousands of writes per second; if growth demands hundreds of thousands, replication alone can't fix it.

Data volume is the other forcing function. Even at modest write rates, a table can grow until indexes no longer fit in memory, B tree traversals hit disk, and query latency climbs regardless of replica count. When one machine can't hold the data you need to query quickly, you must split the data.

Sharding answers both problems: partition the dataset across independent nodes, each owning a subset, so writes distribute across leaders and no single machine holds the entire table.
Common misconception: Sharding and replication solve the same problem. They don't. Replication copies the same data to more nodes (more read capacity, more durability); sharding puts different data on each node (more write capacity, more total storage). Real systems usually do both: each shard is itself a replicated leader follower group.

The partition key is the most consequential design choice.

Every row lives on exactly one shard, whichever one the partition key says. On a write, the routing layer reads the key, applies the partitioning strategy, and sends the write to the target shard. On a read, the same logic routes it, or, if the read doesn't include the partition key, the system must fan out to all shards and merge results.

So the partition key controls:
Write distribution. If many writes share the same key value, or values that hash to the same shard, one shard does all the work while others idle.
Read locality. Queries filtering on the partition key go to exactly one shard. Queries that don't must scatter gather.
Join and transaction feasibility. If rows in the same join or transaction live on different shards, executing it requires slow, complex cross machine coordination, or gets pushed into application logic.
Resharding cost. Some strategies make adding a shard cheap; others require moving nearly every row.

There is no universally correct partition key, only the key that fits your dominant access patterns, distributes load evenly given your expected data distribution, and doesn't make your most critical transactions impossible.

A query that includes the partition key hits one shard; one that doesn't fans out to every shard and pays for all of them.

Range partitioning: good scans, bad hot spots.

Range partitioning divides the key space into contiguous ranges, one per shard: user IDs 1, 25 million on shard A, 25, 50 million on shard B; or January's events on shard A, February's on shard B.

Its major virtue: range queries are efficient. All events from the last 24 hours live on the shard holding recent timestamps, one sequential scan, no shard boundary crossings.

The danger is hot spots. If your key correlates with activity, you get skew. Partitioning by timestamp is the classic trap: every current write goes to the shard holding "now," which becomes the bottleneck while shards holding old data sit nearly idle, plenty of spare capacity, all of it in the wrong place.

Range partitioning fits when you have genuine range query requirements and a key that doesn't correlate with write activity.

Hash partitioning: even spread, painful resharding.

Hash partitioning applies a hash function to the key and takes the result modulo the shard count: sends row 1234 to shard 2.

A good hash distributes values uniformly, even if the keys themselves are skewed toward some ID range, the hash flattens that skew. That's the big advantage.

The problem is naive resharding. Change from 4 shards to 5 and the formula changes from to: almost every row now hashes to a different shard. Migrating means moving nearly the entire dataset, a massive, risky, traffic interrupting operation. Mitigations exist (below), but naive modulo hashing makes resharding genuinely painful.

Consistent hashing: bounded resharding, more complexity.

Consistent hashing exists specifically to bound resharding cost. Arrange all possible hash values on a ring; nodes own arcs of the ring; a key belongs to the node owning the arc where the key falls (walking clockwise to the next node).

Add a node and it takes over part of one existing arc, only that arc's rows move, roughly of the data for N prior nodes. Remove a node and its arc is absorbed by a neighbor; only that data moves. Everything else stays put.

The tradeoff is complexity: you implement the ring, handle arc assignments, use multiple virtual nodes per physical node to smooth out the stochastic arc sizes, and reason about node failure mid migration.

Consistent hashing is not always necessary. Many well designed systems instead use a large fixed number of logical shards (say, 1024) distributed across physical nodes, and rebalance by moving whole logical shards rather than rehashing rows, at the cost of committing to a large enough shard count upfront.

Decision rule: range only for real range scans on a non hot key; otherwise hash, with logical shards by default, consistent hashing when growth is frequent and you can afford the machinery.

Hot keys and the celebrity problem.

Hash partitioning distributes key values evenly, but it distributes load evenly only if each value maps to a bounded number of rows and requests. When one key holds enormous data or receives a disproportionate share of traffic, the shard holding it becomes a hot spot regardless of strategy.
Common misconception: "We hash partition, so we can't have hot spots." Hashing spreads different keys evenly, but every request for the same key lands on the same shard. A perfect hash function does nothing for one key that's 100x hotter than the rest.

The celebrity problem is the textbook case. You shard a social network by user id; 99.9 percent of users generate modest traffic. Then a user with 50 million followers joins. Every post triggers a massive fan out of reads and writes against the one shard holding their data, a point load a single shard can't absorb, no matter how uniform the hash.

Common mitigations:

Split the hot key. Append a suffix, instead of, scatter across. Writes spread across N shards; reads fan out and aggregate. More application complexity, but genuinely distributed load.

Cache the hot partition. Put a cache (Rung 5) in front of the affected shard so it sees only misses. Often sufficient for read heavy celebrity data; doesn't help write heavy hot keys, but many celebrity access patterns are read dominated after the initial fan out write.

Replicate the hot shard. Add read replicas for just the affected shard, Rung 6 applied surgically to the hot partition.

Detect and route at the application layer. Maintain a short list of known hot keys and route them through special handling, dedicated nodes, purpose built caches. Operational overhead, but effective for predictable cases (a handful of celebrities or trending items).

Hot keys are not hypothetical, nearly every sharded system at scale hits them. Planning for them before the 3 a.m. page is part of the sharding design, not premature optimization.

The cost: cross shard queries, distributed transactions, and the joins that become app work.

Sharding distributes data to buy scale. The bill comes due when queries and transactions need data that doesn't live on one shard.

Cross shard queries. A query filtering on the partition key routes to one shard. A query without it goes to all shards, scatter gather: every shard processes in parallel, the routing layer merges results. It works, but it's slower (round trips to every shard) and it multiplies internal load: 16 shards and a 100 QPS scatter gather query is 1,600 internal queries per second. Plan for this.

Joins across shards. When joined rows live on different shards, the database engine, which sees only its own shard, can't execute the join. Your options: join in application code (fetch from both shards, merge in memory) or denormalize so joined data is co located. Neither is free: app side joins add network traffic and are easy to get wrong; denormalization bloats storage and complicates writes.

Distributed transactions. A transaction touching two shards needs a coordination protocol, two phase commit or a variant. 2PC works but is slow (multiple coordination round trips), brittle (a coordinator failure can strand participants in an uncertain state), and scales poorly. Most sharded systems avoid it by designing the data model so atomic operations land on one shard; when that's impossible, they use sagas, compensating transactions, or accept eventual consistency.

The honest framing: sharding is not a drop in upgrade. You're trading cross shard flexibility for single shard throughput and capacity. Make the trade consciously, identify the queries and transactions sharding breaks, decide how you'll cope, and document it.

Resharding: plan for it now.

You will eventually pick the wrong shard count or key. Traffic shifts, distributions drift, celebrities emerge, a launch moves the hottest partition. Resharding is expensive and risky, and the systems that handle it smoothly planned for it from day one.

Logical shards vs physical nodes. Create more logical shards than physical nodes and distribute them. Growth then means moving logical shards to a new node, no change to partitioning logic. This decouples the key from the hardware layout and makes incremental growth cheap.

Double write migration. To change the key or strategy, write to both old and new layouts simultaneously while a background job migrates existing data; once complete and verified, cut reads over and stop writing to the old layout. Requires careful bookkeeping of what's migrated, but avoids a maintenance window.

Monitoring shard hotness. Instrument each shard's write rate, read rate, storage, and latency. Alert when any shard deviates significantly from the average, that deviation is your early warning. The worst time to discover a hot shard is during an incident.

Test the resharding procedure. Resharding should be a documented, rehearsed runbook. Run a drill on staging. Know the duration, the traffic impact, and the rollback.

The workflow (copy this).

Step 1, Confirm sharding is forced by the numbers.
Revisit your back of envelope from Rung 2: peak write QPS, projected dataset size at one and three years. If a single well tuned machine with replication handles both, sharding is premature complexity. Be specific: "We project 80,000 writes/second at peak year two load, and a single leader saturates around 20,000" is a reason to shard. "We might get big" is not.

Step 2, Enumerate candidate partition keys.
List three to five candidates. For each: Is it present in my most frequent queries (if not, every query is scatter gather)? Does it distribute load evenly given expected data distribution? Are there known skew cases (celebrities, trending items, temporal clustering)? Is it stable, so rows won't move because the key changed? Write the candidates down with brief annotations.

Step 3, Pick the key and strategy.
Choose the candidate that satisfies the dominant query pattern and distributes load most evenly. Pair it with a strategy: range for genuine range scan needs without temporal hot spots; hash for maximum uniformity; consistent hashing for frequent incremental growth if you can absorb the implementation overhead. Document why you chose it and why you rejected the alternatives.

Step 4, Check load distribution and hot keys.
Model the expected key distribution, analyze existing data or reason from the product: will 0.1 percent of users drive 50 percent of traffic? Will writes cluster in time? For each known or predictable hot key, name a mitigation (splitting, caching, dedicated replicas) and state whether it's in the initial design or deferred with a stated revisit condition.

Step 5, Name the query sharding breaks and the coping plan.
Identify the one or two queries or transactions your choice makes hard, and write the plan explicitly. "Queries by email (not the partition key) become scatter gather, we'll maintain a secondary email becomes user ID lookup table and accept one extra hop." Or: "Transfers between two users' accounts are cross shard, we'll use an outbox pattern with eventual consistency and an 'in progress' UI state instead of two phase commit." Hiding the hard cases is how designs become incidents.

Step 6, Write the resharding runbook (sketch).
Even a sketch beats nothing. Initial logical shard count? Trigger for adding physical nodes (e.g., any shard over 70 percent disk or 80 percent write capacity)? Migration procedure, double write, background copy, cut over? Owner, duration, rollback? The goal: resharding is a boring, rehearsed operation, not a heroic incident.

Produce the artifact.

Fill every field. Leave nothing as "TBD" unless you explicitly annotate it as a deferred decision with a named revisit condition. A shard scheme with three honest "we don't know yet, revisit at X" fields is more useful than one with seven optimistic assumptions.

Pitfalls.

Pitfall 1: Choosing the key for today's data, not tomorrow's traffic.
The tell: a hot shard appears within weeks of launch, carrying several times its neighbors' write load. The root cause is a key that looked uniform on the whiteboard but correlates with actual usage. Fix: before finalizing, model the distribution using product insight, not just data uniformity, "what do the top 0.1 percent of users do?" and "will writes cluster temporally or geographically?" If you can't answer, say so and set a revisit condition.

Pitfall 2: Naive modulo hashing forces a full reshuffle on growth.
The tell: adding one shard means a migration script that touches every row, takes days, needs a maintenance window, and has "restore from backup" as its rollback plan. Fix: over provision logical shards at design time (e.g., 256 logical shards across 4 physical nodes) so adding a fifth node means moving logical shards, not recomputing every key assignment. Or adopt consistent hashing if you have the complexity budget.

Pitfall 3: Ignoring celebrity keys until they cause an incident.
The tell: a known popular entity suddenly drives 10x traffic and its shard maxes out while the rest of the cluster idles. Fix: make celebrity identification part of the design. Ask "which entities will be wildly disproportionate?" and name a mitigation, even "monitor and apply key splitting when any key exceeds N percent of a shard's traffic." A named but unbuilt mitigation beats a gap you haven't thought about.

Pitfall 4: Assuming cross shard joins still work.
The tell: a feature works perfectly against a single development database and breaks or silently returns incomplete results against the sharded cluster, because a join spans shards the engine can't see. Fix: after choosing the key, walk your five most critical queries and check each can be served from a single shard. For any that can't, decide the coping plan before launch, not during the outage.

Pitfall 5: No resharding plan, so resharding never gets done.
The tell: a shard has run hot for three months; everyone agrees something must change; but with no runbook and unknown risk, every attempt stalls and the system slowly degrades. Fix: write the runbook at design time and run one drill on staging before you're under pressure. The barrier to resharding falls dramatically once the team has done it in a low stakes environment.

Pitfall 6: Treating distributed transactions as a solved problem.
The tell: the design says "we'll use distributed transactions to keep both shards consistent" without acknowledging the latency, coordination overhead, and failure modes. Fix: treat them as a last resort. First try redesigning the data model to co locate transactional rows. If you can't, consider the outbox pattern, sagas, or explicit eventual consistency with compensating operations, and document which path you chose and why.

Terms used.
Partitioning: Dividing a dataset into disjoint subsets (partitions) that are stored and managed independently, often on different machines. Sharding is partitioning for horizontal scale.
Sharding: Horizontal partitioning of a database across multiple independent nodes, each holding a subset of the data. Each node (shard) acts as the primary for its subset.
Partition key (shard key): The field or combination of fields used to determine which shard a given row belongs to. Every routing decision, for reads and writes, starts by reading the partition key.
Range partitioning: A partitioning strategy where the key space is divided into contiguous ranges. Rows whose key falls within a range are co located on one shard. Good for range scans; vulnerable to hot spots when writes concentrate at one end of the range.
Hash partitioning: A partitioning strategy where a hash function is applied to the partition key and the result (often modulo the shard count) determines the target shard. Good for even distribution; resharding under naive modulo hashing requires moving almost all data.
Consistent hashing: A hash based partitioning strategy that arranges hash values on a ring and assigns nodes to arcs of that ring, so that adding or removing a node requires moving only a bounded fraction of data (roughly 1/N).
Hot key: A partition key value that receives a disproportionately large share of reads or writes, causing the shard that holds it to become a bottleneck while other shards run lightly loaded.
Celebrity problem: A specific instance of the hot key problem where a single entity (a famous user, a trending item) generates traffic many orders of magnitude above the typical entity, overwhelming the shard that holds their data.
Cross shard query: A query that requires data from more than one shard, typically because the filter does not include the partition key. Executed as a scatter gather: the query is sent to all shards in parallel and results are merged by the routing layer.
Distributed transaction: A transaction that modifies data on more than one shard (or more than one independent database node). Requires a coordination protocol such as two phase commit. Correct but slower and more fragile than single shard transactions.
Rebalancing: Moving data between shards to restore an even load distribution after skew develops. Can be triggered by adding or removing a physical node, or by detecting that one shard is significantly hotter than others.
Resharding: Changing the sharding topology, the partition key, the strategy, or the shard count, requiring data to be migrated from one assignment to another. The most disruptive form of rebalancing.
Hot spot: A shard (or a region of the key space in range partitioning) that receives a disproportionate share of traffic, leading to latency degradation or resource saturation on that node while the rest of the cluster is underutilized.

Going deeper.

Read:
Chapter 6 of Designing Data Intensive Applications (Kleppmann) is the canonical deep dive on partitioning strategies, rebalancing algorithms, and the interaction between partitioning and secondary indexes. The treatment of consistent hashing and partition aware secondary indexes is particularly valuable.
The DynamoDB paper ("Dynamo: Amazon's Highly Available Key Value Store") describes consistent hashing with virtual nodes in a production context, with the engineering rationale for virtual nodes explained clearly enough to inform your own designs.
The Cassandra documentation on partition keys and clustering keys illustrates how range partitioning within a shard (via clustering columns) can coexist with hash based sharding across nodes, even distribution and local range scans.

Practice:
Take the social feed system you've been designing across previous rungs and shard it by user id. Write out the full shard scheme block. Then introduce a celebrity with 10 million followers and walk through: where does their data live? What happens to that shard during a post event? Which mitigation would you apply?
Model the resharding cost: with 8 shards on modulo 8 hashing growing to 16 shards, estimate the fraction of rows that must move. Then model the same growth with 256 logical shards across 8 physical nodes. The difference is instructive.
Pick any query your sharded feed system needs, "get all posts by users I follow, sorted by time", and trace it through the shard topology. Count the round trips. Is it single shard, scatter gather, or something needing a secondary lookup service? This exercise builds the instinct for partition key selection.

Bridge to Rung 8:
Sharding solves the data scale problem but creates a new one: sharded writes often need side effects. When a user posts on shard 3, the post must fan out to followers on shards 1, 5, 7, and 11. Doing those writes synchronously in the request path is slow and fragile, one unavailable shard fails the whole post. The natural answer is to decouple the fan out via a message queue: the write completes on shard 3, an event goes on a queue, and idempotent consumers fan out asynchronously. That decoupling, queues and idempotent consumers, is exactly what Rung 8 covers. The routing layer that directs traffic to the correct shard is also critical infrastructure in its own right: highly available, fast, topology aware. It's a load balancer like component, and Rung 8's treatment of load balancers and the stateless app tier completes the picture of how sharded traffic is handled end to end.

Check yourself.
Your team proposes partitioning an events table by timestamp "because our dashboards query by date range." What goes wrong, and what would you ask before agreeing?
Why does going from 4 to 5 shards under naive modulo hashing move almost every row, while consistent hashing moves roughly 1/N of the data?
You shard by user id with a perfectly uniform hash. A celebrity joins. Why does the hash not save you, and name two mitigations with the traffic pattern each suits.
A query filters on a column that is not the partition key. What does the system do, and what happens to internal query load as shard count grows?
What are the two main alternatives to a cross shard join, and what does each one cost?

Answers
All current writes land on the shard holding "now", a temporal hot spot, while cold shards idle. Ask whether range scans are truly the dominant access pattern and whether the key correlates with write activity; consider hashing on another key, or a compound scheme (hash across nodes, range within a shard).
Modulo hashing ties every row's placement to the shard count: changing to changes almost every row's assignment. Consistent hashing places keys on a ring; a new node takes over only part of one arc, so only that arc's rows ( 1/N) move.
Hashing spreads different keys evenly, but all traffic for one key lands on one shard, one wildly hot key is a point load. Mitigations: split the key with suffixes (helps write heavy fan out), cache the hot partition or add replicas for that shard (helps read heavy), detect and route for a known short list.
Scatter gather: the query fans out to every shard in parallel and the routing layer merges results. Internal load multiplies by shard count, 16 shards at 100 QPS is 1,600 internal queries/second.
Application side join (fetch from each shard, merge in memory, more network traffic, easy to get wrong) or denormalization (co locate the joined data, more storage, more complex writes to keep copies in sync).

TL;DR.
Shard only when the numbers force it: single leader write ceiling or dataset size, not "we might get big."
The partition key decides write distribution, read locality, join/transaction feasibility, and resharding cost, it's the most consequential choice in the design.
Range partitioning: great range scans, hot spot prone (timestamp keys are the classic trap). Hash: even spread, but naive modulo makes resharding move nearly everything. Consistent hashing: 1/N moves per node change, at higher complexity.
Default trick: many fixed logical shards over few physical nodes, grow by moving whole logical shards.
Uniform hashing does not prevent hot keys: one celebrity key still lands on one shard. Mitigate by splitting, caching, surgical replication, or detect and route, and plan it up front.
Queries missing the partition key become scatter gather; internal load multiplies by shard count.
Cross shard joins become app side joins or denormalization; cross shard transactions mean 2PC (slow, brittle), prefer co locating atomic operations, or use outbox/sagas.
Name the query sharding breaks and your coping plan in writing, before launch.
Write the resharding runbook at design time and drill it on staging; monitor per shard hotness for early warning.


Part 12. Queues And The Cdn Load Balancer Edge.

Lesson 8, Decoupling With Queues, and the CDN/Load Balancer Edge.
The two moves that let your system breathe: pull expensive work off the synchronous request path with a queue, and push content toward users at the edge with a CDN and load balancer.

Tier: Advanced Lesson handle: The design extended with a queue and an edge tier, one piece of work moved to a queue with its delivery semantics and idempotency/dedup scheme, a CDN with what it serves, a load balancer with a named policy, and an explanation of how the app tier was made stateless.

Intuition.

Picture a busy restaurant on a Saturday night. Orders come in far faster than any single cook can plate them. Without a system, the waiter would stand at the pass waiting for each dish before taking the next order, and every spike in demand would collapse the kitchen.

What actually happens: the waiter tears off a ticket and clips it to the rail above the hot line, then walks away immediately to take the next order. The cooks pull tickets at whatever pace they can sustain. During a rush the backlog on the rail grows, but the kitchen doesn't explode; when things slow down, the rail empties. The waiter (producer) and the cooks (consumers) are decoupled, they never have to work at the same speed at the same moment.

That rail is your message queue.

Now add a greeter at the front door and ten identical tables. When a group arrives, the greeter seats them at whichever table is free or least busy. Every table is stocked identically, so it does not matter which one a guest gets.

That greeter and those interchangeable tables are your load balancer and stateless application servers. These two images carry almost everything this lesson teaches; the rest is mechanics, what can go wrong, what guarantees the rail makes you, and how to make your tables truly interchangeable.

What's actually happening.

The queue and the log, absorbing spikes, decoupling failure.

A message queue is a buffer between a producer (the thing that creates work) and a consumer (the thing that does it). The producer writes a message and moves on; the consumer reads when it is ready. The two sides operate at their own pace, and that one property cascades into several architectural wins.

Spike absorption. A producer can write ten thousand messages in ten seconds while the consumer processes a steady hundred per second, the backlog just takes a hundred seconds to drain. Without the queue, those ten thousand requests would hit a service that handles a hundred per second, and almost all would fail. The queue converts a spike in arrival rate into a steadier processing rate.

Independent failure. If the consumer crashes, messages wait in the queue; on restart it picks up where it left off, and the producer never knows anything happened. Without a queue, a downstream crash propagates to the caller as an error or forces the caller to implement retries.

Independent scaling. Backlog growing? Add consumer instances, don't touch the producer. Producer quiet? Scale consumers down. Each side sizes to its own workload.

Asynchronous processing is the umbrella name for this pattern. Any work that doesn't need to finish before the user gets a response is a candidate: sending an email after account creation, generating a thumbnail after an image upload, fan out on write to followers' timelines, re indexing a search document after an edit. The user taps "upload", gets a "processing" confirmation in under a second, and the heavy work happens behind the scenes.

A log (message log, event log) is a close cousin. Where a queue typically deletes a message once acknowledged, a log retains messages for a configurable retention window, and consumers track their own position (offset). Because the data persists, multiple independent consumer groups can replay the same stream, useful when an analytics pipeline and a notification service both need to react to the same upload events without coordinating. The tradeoff is storage: a high throughput log retaining days of messages needs significant disk, and old messages must be pruned or tiered.

The user's response never waits on the heavy work, and redelivery after a crash is made harmless by the dedup check before the ack.

Delivery semantics, what the queue promises, and what it costs you.

Every queue or log makes a promise about what happens to a message in the face of crashes, network failures, and retries. This promise is the delivery semantic. There are three.

At most once. The queue sends the message once and does not retry. If the consumer crashes mid processing, the message is gone. Right only when loss is cheap and cheaper than guaranteeing delivery, metrics, telemetry, low stakes analytics.

At least once. The queue retains the message until the consumer explicitly acknowledges it. If the ack never arrives, consumer crash, timeout, network hiccup, the queue delivers again, so the consumer may receive the same message more than once. This is the default choice for most work queues because no message is lost, but it shifts a burden onto the consumer: handle duplicate delivery without duplicate work. That is the idempotency requirement, and it is the most commonly skipped step when engineers first add a queue.

Effectively once (called exactly once in some systems). The infrastructure ensures each message is processed exactly once, typically by coordinating the consumer's state change with the ack in a transaction. Expensive, hard to implement correctly across a distributed system, available only in some systems under specific conditions, never assume it.

The practical takeaway: you will use at least once the vast majority of the time, so every consumer you write must be idempotent.
Common misconception: "Exactly once means my consumer will never see a duplicate message." It doesn't, even systems advertising exactly once typically deliver duplicates under the hood and make processing effects apply once, only within the boundaries of that system (its own state store or transactions). Any side effect outside those boundaries (an email, a third party API call) still needs your own idempotency handling.

Idempotency, doing the same work twice without doing it twice.

An operation is idempotent if performing it multiple times produces the same result as performing it once. Charging a credit card is not naturally idempotent: charge twice, bill twice. Sending an email is not: two deliveries, two emails. Setting a user's status to "active" is: setting it twice leaves it active.

For non idempotent operations, you need a strategy.

Dedup key. Each message carries a unique identifier, set by the producer at creation time, not by the queue infrastructure. Before executing the side effect, the consumer checks whether it has already processed that ID; if yes, it skips the work and acks. The key is usually stored in a fast key value store with a TTL long enough to cover the queue's redelivery window. The consumer's logic: "look up this ID; if seen, skip; if not, do the work and record the ID."

Outbox pattern. The producer writes the work item to a database table (the outbox) in the same transaction as the business side change. A background relay polls the outbox, publishes to the queue, and marks each row published once the queue acknowledges. If the relay crashes mid publish, it retries, the row is still unpublished. Because the outbox write and the business change are atomic, you never get a state change without a message or a message without a state change. This eliminates the phantom publish and missed publish bugs that come from writing to a database and a queue in two separate operations.

The dedup key is simpler and works well when the producer can assign stable identifiers. The outbox pattern is more robust when the producer's business logic and the queue must stay in sync.

Ordering and backlog growth as new failure modes.

Adding a queue introduces two failure modes engineers often discover the hard way.

Ordering. Most queues do not guarantee global ordering, only ordering within a partition or topic. If you need "process event B only after event A for the same user" and your queue fans events across partitions, you may not get it. The fix is to route events for the same entity (user, order, object) to the same partition using that entity's ID as the partition key, the same idea as the partition key from rung 7. Strict ordering costs parallelism: the only way to guarantee sequence is a single consumer per partition.

Backlog growth. The backlog is the count of messages waiting to be processed; normally it stays near zero. When the consumer slows (slow external call, a bug causing retries, upstream latency) and the backlog grows faster than it drains, messages accumulate, the queue's storage fills, and in the worst case old messages exceed their ack window and are redelivered, making the consumer even slower. The tell is a backlog metric rising monotonically. The fix: add consumers, optimize the consumer's hot path, or rate limit the producer. Monitor the backlog continuously. It is the queue's health signal.
Common misconception: "The queue fixed my overload problem." A queue doesn't add capacity, it buys time. If producers outrun consumers on average (not just in spikes), the backlog grows without bound and the queue merely delays the failure. Sustained imbalance needs more consumer throughput or less producer volume, not a bigger buffer.

The CDN, caches content near users, slashes origin load.

A CDN (content delivery network) is a geographically distributed set of servers, edge nodes or points of presence, that cache content closer to the user. Instead of every user in London fetching a JavaScript bundle from a data center in Virginia, the bundle is cached at an edge node in Frankfurt: the round trip drops from roughly a hundred milliseconds to a few, and your origin handles one fetch per cache population instead of thousands.

CDNs act as a reverse proxy in front of your origin (your application server or object storage). The CDN sits at the DNS level: your domain resolves to the CDN, which either serves from cache or fetches from origin and caches the response.

What belongs on the CDN: static assets (images, fonts, CSS, JavaScript), videos, large binary downloads, and API responses identical for all users (a public product catalog, a sports score page). What does not: personalized content, responses that vary per user or session, write operations.

The cache key is typically the URL. The CDN respects cache control headers your origin sends; tells it to keep the content for one day before re fetching. Getting these headers wrong is the most common CDN mistake: omitting them leaves your origin exposed to full load, and setting them on personalized endpoints causes users to see each other's data.

A secondary benefit: DDoS mitigation. Because the CDN absorbs the first hit and forwards only cache misses, a volumetric attack floods the CDN's edge, not your servers.

The load balancer, spreading traffic across an interchangeable tier.

A load balancer sits in front of your application server tier. Users and CDN cache misses connect to the load balancer; it selects a server and forwards the request. The servers never talk directly to the public internet.

Load balancers implement several policies for choosing a server.

Round robin. Requests cycle through servers in order: 1, 2, 3, 1, 2. Simple and fair when requests cost about the same and servers are equally powerful. Falls apart when request costs vary dramatically, a mix of cheap reads and expensive video encodes piles up on unlucky servers.

Least connections. Routes each new request to the server with the fewest open connections. Better than round robin when request duration varies significantly, at the cost of the balancer tracking real time state.

Hashing. Hashes some attribute of the request, typically client IP or a session token, so all requests with the same hash reach the same server. Useful for "sticky sessions", but as you'll see next, sticky sessions are usually a symptom of a design mistake rather than a feature you want.

Load balancers also handle health checks: every few seconds a lightweight probe goes to each server, and one that stops responding is removed from the pool until it recovers. This gives you horizontal scaling without manual intervention, add servers and the balancer starts using them; remove them and it stops.

Statelessness, the quiet prerequisite.

Here is the thing that breaks load balancers silently: servers that hold state in memory.

Suppose your application stores each user's session in a hash map in the server process's memory. Alice authenticates and her session lands on server 2. Her next request routes to server 3, which has no memory of her session, she appears logged out. You've built a system that only works if Alice always hits the same server, which means sticky sessions, which means you can't freely route traffic, which means you can't freely add or remove servers, you've lost horizontal scaling.

The fix is to make your application servers stateless: no session state or user specific data held between requests. Everything that must survive across requests lives in a shared store, a database, a cache, or a session store all servers can read. Then any request can go to any server, a server can crash and restart without users noticing, and ten new servers added during a spike immediately handle real traffic.

Statelessness is not just a nice property, it is the prerequisite for everything the load balancer promises. Without it, your horizontal scaling tier is an illusion.

Making an existing stateful app stateless usually means: session data into a shared in memory store (with a TTL), uploaded file buffers into object storage rather than local disk, in process locks and queues out to external services. It is often the most disruptive refactor a team makes, but it pays dividends for every year that follows.
Common misconception: "Adding a load balancer scales my app." The balancer only distributes traffic; the scaling comes from a pool of interchangeable servers behind it. If servers hold in memory session state, the balancer must pin users to servers, and adding servers helps only new sessions, statelessness is what makes the pool actually elastic.

Route each request by three questions, cacheable for everyone becomes CDN; otherwise through the load balancer to any stateless server; and inside the handler, anything the user doesn't need finished goes to the queue.

The workflow (copy this).
Find work that doesn't need to finish before you respond. For every action your request handler performs, ask: "Does the user need this done before the response, or just to know we received it?" Email notifications, thumbnail generation, search index updates, downstream fan outs, almost never synchronous.
Put that work on a queue. Define a message schema (the data the consumer needs). Have the handler write the message and return without waiting.
Choose your delivery semantic. Default to at least once unless you have a specific reason for at most once (low value telemetry) or the infrastructure for effectively once. Write down what you chose and why.
Make the consumer idempotent. For every consumer, ask: "What happens if this message is delivered twice?" If the answer is "duplicate side effects", implement a dedup key or the outbox pattern. This is not optional, it is the price of at least once delivery.
Front static and public cacheable content with a CDN. Enumerate what your system serves that is identical for all users: assets, public pages, public API responses. Route these through the CDN, and set cache control headers on origin responses so the CDN knows how long to cache each resource type. Do not route personalized or write paths through the CDN cache.
Put a load balancer over a stateless app tier. Ensure app servers hold no in process session state, move it to a shared store. Choose a policy (round robin for uniform traffic, least connections for mixed). Verify health checks are configured so unhealthy servers are removed automatically.

Produce the artifact.

Below is the canonical extension block to add to your existing design document. Fill in the bracketed fields.

Pitfalls.

Pitfall 1: At least once delivery with a non idempotent consumer

The tell: duplicate emails, double charges, duplicate rows, side effects happening twice for a single user action, correlating with consumer restarts, deployments, or network blips (exactly when the queue retries).

Fix: audit every consumer with "what happens on a second delivery of the same message?" If the answer involves a write, a charge, an email, or any external call, implement a dedup key: set by the producer at message creation from a stable identifier (upload ID, order ID, a UUID generated at request time), checked by the consumer against a short lived store before doing work and recorded after. Treat idempotency as a design contract, not an afterthought.

Pitfall 2: An unmonitored backlog that silently grows

The tell: asynchronous work (thumbnails, emails, index updates) takes longer and longer, minutes, then hours. By the time on call investigates, the backlog is enormous and consumers are drowning in retries.

Fix: treat backlog as a first class operational metric. Alert on sustained growth (e.g., backlog rising for five consecutive minutes, or exceeding N messages). The alert tells you whether to add consumers, fix a slow external dependency, or scale back the producer. A queue without a backlog monitor is a blind spot.

Pitfall 3: Assuming ordering without paying for it

The tell: a timeline shows events out of order; a consumer state machine receives "order shipped" before "order placed", or a delete before the create it depends on.

Fix: ordering is not free and not the default in partitioned systems. If you need "all events for entity X in sequence", route them to one partition by hashing the entity ID, and accept that for that entity there is a single consumer, so throughput scales with the number of distinct entities, not consumer instances. If you need cross entity global ordering, redesign, distributed global ordering is expensive and almost never actually required.

Pitfall 4: Storing session state in server memory, then adding a load balancer

The tell: users randomly log out mid session; features work in local development (one server, no balancer) but break in staging (two servers behind one); adding a second server "breaks things" in ways that are hard to diagnose.

Fix: move session state to a shared external store before adding a second server. It may require refactoring session management end to end, but the sooner it happens the cheaper it is. Once stateless, you can add and remove servers freely, run zero downtime deploys by draining a server first, and scale horizontally without routing constraints.

Pitfall 5: Caching uncacheable or personalized content at the CDN

The tell: users see other users' data; a logged in user gets a cached "anonymous" page; one region sees stale pricing after a price change. Hard to reproduce, because it depends on what the CDN cached, when, and at which edge node.

Fix: be explicit about what the CDN caches. Personalized endpoints must return (or equivalent); user specific API endpoints should not be routed through the CDN cache at all. Audit cache control headers in every feature review. "This response is public and identical for all callers" is an explicit design decision, not an implicit assumption.

Pitfall 6: Routing write paths through the CDN

The tell: POST/PUT/DELETE requests occasionally receive cached responses; mutations appear to succeed but the backend never received them; a GET returns stale data immediately after the write that should have invalidated it.

Fix: CDNs are designed for reads. Write paths must bypass the CDN cache and reach the origin, either by configuration (most platforms pass through non GET/HEAD methods by default) or by routing writes to a separate domain. Do not rely on defaults, verify this explicitly in your configuration.

Terms used.
Message queue, A durable buffer that accepts messages from producers and delivers them to consumers, decoupling the two sides in time and throughput.
Log (message log), A persistent, ordered sequence of messages that consumers read by tracking their own position (offset); multiple independent consumer groups can replay the same log.
Producer, A component that writes messages to a queue or log.
Consumer, A component that reads and processes messages from a queue or log.
Asynchronous processing, A pattern where work is handed off to a queue and executed later by a consumer, independent of the original request's response time.
At most once, Delivery semantic where the queue sends each message once and discards it regardless of whether the consumer processed it; messages may be lost.
At least once, Delivery semantic where the queue retains a message and redelivers it until the consumer acknowledges it; messages may be delivered more than once.
Effectively once (exactly once), Delivery semantic where infrastructure guarantees each message is processed exactly once, typically through transactional coordination; expensive and not universally available.
Idempotency, The property of an operation where performing it multiple times produces the same result as performing it once; required for consumers under at least once delivery.
Dedup key, A stable identifier set by the producer on each message that the consumer checks before processing to detect and skip duplicate deliveries.
Outbox pattern, A reliability pattern where the producer writes both a business side change and a queue message to the same database transaction; a relay publishes the message and marks it sent, guaranteeing consistency between state and queue.
Ordering, The guarantee that messages for a given entity are processed in the sequence they were produced; requires routing to a single partition and accepting reduced parallelism.
Backlog, The number of messages waiting in a queue that have not yet been consumed; a growing backlog signals that consumers cannot keep up with producers.
CDN (content delivery network), A network of geographically distributed edge servers that cache and serve content close to users, reducing latency and origin load.
Edge, The CDN's points of presence, servers distributed globally that cache and serve content close to end users.
Origin, The authoritative server (application server or object storage) that the CDN fetches from on a cache miss.
Load balancer, A component that distributes incoming requests across a pool of application servers, provides health checking, and enables horizontal scaling.
Round robin, A load balancing policy that cycles requests through servers in sequence; simple and fair for uniform request costs.
Least connections, A load balancing policy that routes each new request to the server with the fewest active connections; better for variable duration requests.
Stateless, The property of an application server that holds no per user or per session state in its own memory; all persistent state lives in a shared external store.
Session store, A shared external store (typically an in memory key value store) that holds session data so any app server can service any request.
Horizontal scaling, Adding more server instances to a pool to increase aggregate capacity, as opposed to making a single server larger (vertical scaling).

Going deeper.

Read:
The conceptual writing on message queues and event driven architecture from any reputable distributed systems curriculum covers delivery semantic tradeoffs in depth. Focus on consumer groups, offset management, and partition assignment.
For the outbox pattern specifically, search for "transactional outbox", it has become a canonical name and is well documented in microservices literature.
For CDN configuration, major providers' documentation explains cache control header semantics clearly; Vary, and cache invalidation APIs are valuable reading.

Practice:
Take the image upload or notification system you designed in earlier rungs. Identify every synchronous step in the post upload handler, move each non essential step to a queue consumer, and write out each consumer's idempotency contract explicitly.
Design the fan out step for a social feed: when user A posts, how does the post reach A's followers' timelines? Put the fan out on a queue. Decide: fan out to all followers at write time (fan out on write), or assemble the timeline at read time (fan out on read)? How does the queue fit each model?
Audit an existing design for statelessness. List every piece of data the app server holds in process memory; for each, name the shared store it should move to.

Bridge to Rung 9: You now have every major tool: a data store modeled for access patterns, indexes on the hot queries, caches reducing read pressure, replicas for read scale and survival, sharding for write scale, a queue decoupling async work, a CDN and load balancer forming a resilient front door, and a stateless app tier that scales horizontally. Rung 9 asks you to compose them into one coherent design for a real product, a social feed, a ride hailing matcher, and to deep dive the single hardest sub problem in it. The skills are all there; rung 9 demands judgment: which tools, in which order, for a given set of constraints, under time pressure. That is the move from advanced to expert.

Check yourself.
Your queue is at least once and the consumer charges a credit card. What exactly goes wrong, and what are the two standard fixes?
A producer publishes 200 msg/s sustained while consumers drain 150 msg/s. What happens, how do you detect it, and what are your three options?
Why does storing sessions in app server memory quietly destroy horizontal scaling, even with a load balancer in place?
Which of these belongs behind the CDN cache, and why: a public product catalog GET, a logged in user's order history, a POST that creates an order?
You need all events for a given order processed in sequence. How do you get that from a partitioned queue, and what do you give up?

Answers
Redelivery (after a crash, timeout, or network blip before the ack) causes a second charge. Fixes: a dedup key, a producer assigned stable ID the consumer checks in a fast store before executing and records after, or the outbox pattern, writing the message and the business change in one database transaction with a relay publishing to the queue.
The backlog grows without bound: async work gets ever slower, storage fills, and old messages can exceed their ack window and be redelivered, slowing consumers further. Detect it with a continuously monitored backlog metric alerting on sustained growth. Options: add consumers, optimize the consumer's hot path (or fix the slow dependency), or rate limit the producer.
Requests routed to a different server find no session, so users appear logged out. The workaround, sticky sessions, pins users to servers, so you can no longer freely route, drain, remove, or add servers; the pool stops being elastic. Statelessness (session data in a shared store) is the prerequisite for real horizontal scaling.
Only the public catalog GET: it is identical for all callers. The order history is personalized (must be or bypass the CDN cache) and the POST is a write, which must bypass the cache and reach the origin.
Route all of that order's events to one partition by using the order ID as the partition key. You give up parallelism for that entity: a single consumer per partition, so throughput scales with the number of distinct orders, not with consumer instances.

TL;DR.
A queue decouples producer speed from consumer speed: spikes become backlog, consumer crashes become pauses, and each side scales independently. A log is a queue that retains messages so multiple consumer groups can replay them.
Move any work the user doesn't need finished before the response (emails, thumbnails, fan out, indexing) onto a queue.
Delivery semantics: at most once (may lose), at least once (may duplicate, the default), effectively once (expensive, rare). At least once means every consumer must be idempotent.
Idempotency strategies: dedup key (producer assigned ID checked before doing work) or outbox pattern (message and state change in one DB transaction, relay publishes).
Ordering only holds within a partition, partition by entity ID and accept reduced parallelism. Monitor the backlog; a queue buys time, not capacity.
CDN edges cache content near users and shield the origin. Cache only what is identical for all users; personalized responses get; writes bypass the cache entirely. Cache control headers are the contract.
The load balancer spreads traffic (round robin for uniform load, least connections for variable, hashing for stickiness) and health checks servers out of the pool.
Statelessness is the prerequisite: sessions in a shared store, uploads in object storage, no in process locks. Only then is any server interchangeable and the tier truly horizontally scalable.


Part 13. Composing The Whole System.

L09, Composing the Whole System Under Constraints.
The conductor's problem: every instrument in your orchestra is fine played alone, the cache, the replica, the shard, the queue, but the music only happens when you decide which ones play, when they rest, and how loudly each one enters.

Tier: Expert Lesson handle: A full high level design for one hard product (social feed or ride hailing): capacity estimates, data model, hot path, scale out decisions each justified by a named bottleneck, a deep dive on the signature sub problem naming its tradeoff, and a list of two or more components you deliberately chose not to add.

Intuition.

Picture a symphony orchestra: every player is accomplished, but put them on stage without a score and you get noise. Give them a score but no conductor and you still get chaos, someone enters too early, the cellos drown out the oboe solo that carries the melody.

System design at the expert level is conducting, not playing. You already know how each instrument works, you earned that over rungs one through eight. Rung 9 is the score: introduce each component only when the numbers call for it, sequence decisions so each one constrains the next productively, and know with equal rigor what to leave out.

The failure mode of the intermediate designer is additive: pile in components because more feels safer. Shard everything. Cache every layer. Replicate across three regions on day one. The result is technically "correct" but practically unmaintainable, its failure modes multiplying with every addition, its cost wildly exceeding what the load justifies. The expert works from bottlenecks, not fear.
Common misconception: more components make a design stronger. In fact every component is a debt, it adds failure modes, operational load, and cost, and must be justified by a number from your estimates.

The two hardest products in the standard interview canon, a social feed and a ride hailing matcher, are hard because each has a signature sub problem that does not yield to generic advice. For the feed it is fan out: when a user posts, you must deliver that post to potentially millions of followers, and the delivery strategy cheapest for writing is ruinously expensive for reading, and vice versa. For ride hailing it is geospatial concurrency: find drivers near a rider quickly, assign exactly one driver per rider under simultaneous competing requests, and keep the spatial index accurate as drivers move every few seconds. Both force you to make a real tradeoff, defend it quantitatively, and explain what you gave up.

This lesson walks both systems. Choose one for your artifact, but read both, the concepts compound.

What's actually happening.

Sequencing the design.

The most common mistake in a design session is jumping to solutions before the problem is framed. The expert's sequence:

1. Requirements and estimates, before any component is named.

Nail functional scope, non goals for v1, and the two or three non functional requirements that will drive architecture. Then run back of envelope arithmetic, not for precision, but to identify order of magnitude facts: which path is read heavy or write heavy, the year one storage footprint, what peak QPS forces onto your app tier.

The numbers are not decoration. Every component you add later should trace back to one. If you cannot complete the sentence "I am adding this because number shows bottleneck," don't add it yet.

2. Data model and store selection, before touching scale.

Once the estimates reveal your dominant access patterns, model the data. What are the entities and relationships? What query runs on every hot request? Pick the store that makes the dominant query fast at the cost of making some other query slow, and name that trade explicitly. Relational databases give flexible querying and transactions at the cost of horizontal write scaling. Key value stores give fast point lookups and horizontal scaling at the cost of query richness. Document stores sit between. Column family stores give efficient range scans over a sort key at the cost of schema rigidity.

Data modeling is not glamorous but it is load bearing. A schema that forces a join on every hot read will defeat any amount of caching added later. Fix the model before reaching for the cache.

3. Define the hot path.

The hot path is the sequence of operations that must complete for the most frequent, most latency sensitive user action. For the feed: "user opens app, sees populated feed within a few hundred milliseconds." For ride hailing: "rider requests a ride, is matched within a few seconds." Everything else, analytics, billing, notifications, batch jobs, is off the hot path.

Draw the hot path first. Every component decision that follows asks: does this help the hot path, hurt it, or is it orthogonal? Components that hurt it (extra hops, locks, synchronous calls to slow services) need overwhelming justification. Orthogonal components (async workers, audit logs) should be wired through a queue so they cannot block the hot path even when they slow down.

4. Add scale out one move at a time, each justified by a named bottleneck.

This discipline separates expert from advanced. Do not add sharding because sharding is good practice, add it when your estimate shows you will exceed a single machine's write throughput or storage, and name that number. Do not add a cache because caches are fast, add one when hot path DB reads are your latency bottleneck, and name the hit rate that makes the math work.

Each scale out move changes the system's failure modes: sharding adds cross shard query complexity and resharding pain; caching adds invalidation complexity and staleness; replication adds lag and consistency decisions. Every component is a debt, it must earn its place.

5. Deep dive the signature sub problem.

Every hard product has one genuinely non obvious sub problem. Spend time here. For the feed: the fan out decision. For ride hailing: geospatial matching under concurrency. The deep dive shows you understand how the hardest part actually works, not just how to draw boxes.

6. List and defend what you did not add.

Name two or more components you considered and declined, with the bottleneck number that would have justified them and why you do not yet hit it. This is the mark of the expert: intellectual honesty about what the current load does not require, plus a clear revisit condition.

The feed's fan out decision.

A social feed is a product where users post content and their followers see it in a roughly reverse chronological stream. The design problem is delivery: when Alice posts, how does it end up in Bob's feed?

There are three architectures, and none is universally correct.

Fan out on write (push model). When Alice posts, the system immediately writes a copy of or pointer to her post into every follower's pre computed timeline, a materialized list in a key value store or sorted set: becomes sorted list of post IDs. Bob's feed load is one fast read. The cost is on writes: if Alice has ten million followers, one post triggers ten million writes. This is the celebrity problem, a single high fan out write can saturate the write tier for seconds, even with async workers behind a queue. Storage is also multiplied: each post ID lands in potentially millions of timelines.

Fan out on read (pull model). Alice's post is written once to a posts table; no timeline materialization. When Bob opens his feed, the system fetches the list of users Bob follows, queries recent posts from each, merges and sorts, and returns. Writes are cheap, one per post. The cost is on reads: a user following two thousand accounts triggers expensive feed assembly on every load, and the posts table takes heavy read traffic.

Hybrid fan out. Most real large scale feeds route based on follower count. Regular users get fan out on write: posts pushed into follower timelines immediately. Celebrity accounts (above a follower threshold) get fan out on read: their posts are fetched live at feed load time and merged into the pre computed timeline. This contains write amplification while keeping reads fast for the majority of content. The system must maintain a celebrity flag and update it as accounts grow or shrink. The read time merge is bounded, you merge only from the small set of celebrities the user follows, not their entire following list.

Takeaway: hybrid fan out routes each post by the author's follower count, push for regular users, pull and merge at read time for celebrities, bounding write amplification while keeping most reads one cheap lookup.
Common misconception: hybrid means doing both push and pull for every post. It doesn't, each post takes exactly one path, chosen by the author's follower count; only the read side merges the two sources.

The fan out decision is not just about performance. It affects:
Storage: fan out on write multiplies storage per post by average follower count.
Consistency: pre computed timelines are eventually consistent by design; a follower may not see a post immediately.
Ordering: on write timelines sort by insertion time; hybrid merges require a merge sort at read time that must handle clock skew.
Operational complexity: hybrid adds a classification tier (celebrity vs regular) and read time merge logic.

In your artifact, name which fan out strategy you chose, the follower count threshold that flips a user to the celebrity path, and the staleness you are accepting.

Ride hailing's geospatial indexing and matching loop.

The signature hard problem: given a rider at a location, find nearby available drivers in low latency, assign exactly one, and do this under a concurrency storm where hundreds of riders request simultaneously and drivers move constantly.

Geospatial indexing.

A naive approach, store pairs and query with a bounding box, does not scale. A bounding box query over millions of rows is a two dimensional range scan, which a standard B tree handles poorly (B trees are one dimensional). You need a structure that maps 2D space into something efficiently queryable.

Geohash: encodes a coordinate into a string whose length determines precision, with the key property that nearby locations share a common prefix. To find drivers near a rider, compute the rider's geohash at a chosen precision (precision 6 gives cells of roughly a kilometer across, neighborhood scale) and look up all drivers in that cell plus its eight neighbors (to handle cell boundary cases). This is a string prefix lookup, fast in any key value store. The tradeoff: cells are fixed size, so a dense urban center and a sparse rural area get the same cell size; hot cells in dense cities may need subdividing to avoid overloading one shard.

Quadtree: recursively subdivides a rectangle into four quadrants until each leaf holds fewer than some maximum number of drivers. Cells in dense areas are small, sparse areas large, it naturally adapts to density. Finding nearby drivers means traversing root to leaf. The operational cost: the tree must update as drivers move, and a tree is harder to partition across machines than a flat geohash key value index.

For most interview level designs, geohash is simpler to describe and defend. Use it unless density adaptation is the crux of the discussion.

Driver location updates.

Active drivers report location every few seconds. Tens of thousands of active drivers means potentially tens of thousands of writes per second, and the index must reflect near real time positions. Use an in memory store (fast key value or sorted set) for the live location index. Durability of individual pings is not critical, lose one and the next arrives in seconds. Prioritize write throughput and read latency over durability here.

The matching loop and concurrency.

When a rider requests a ride, the system:
Finds the rider's geohash cell and reads nearby available drivers.
Ranks them by some criterion (proximity, rating, etc.).
Attempts to claim the top driver.

"Claim" is where concurrency bites. Two riders may simultaneously see the same driver as their top match. Without coordination, both claims succeed and the driver is double booked.

The standard solution is compare and swap on the driver's status field (available, claimed, on trip): a conditional write, "set status to claimed only if it is currently available." If two requests race, exactly one wins; the loser gets a write failure and retries with the next candidate. This is optimistic concurrency: no lock held during search and rank, conflict detected and retried at write time.

Takeaway: search and rank are lock free; only the final claim is a compare and swap, so a race resolves with exactly one winner and the loser retries the next candidate.
Common misconception: "add a lock to the matcher" means holding a mutex through the whole search and rank step. That would serialize all matching globally. The lock equivalent lives only in the single conditional write that claims the driver.

CAS works well when conflicts are rare (most riders claim different drivers). When the system is heavily oversubscribed, far more riders than drivers, conflict rates rise, and a lease based approach (a driver briefly holds a soft reservation for a requesting rider) reduces retry churn at the cost of slightly higher match latency.

Rate limiting.

Both systems need it, for different reasons. The feed: prevent a single client (malicious, or a runaway mobile app doing rapid background refreshes) from hammering feed assembly. Ride hailing: prevent a rider from firing repeated match requests when no drivers are available, and protect the location update path from over frequent pings.

Rate limiting belongs at the edge, the load balancer or a dedicated layer before the app tier. Canonical algorithms: token bucket (smooth burst handling) or sliding window counter (precise enforcement). Rate limit state is small, changes frequently, and needs no strong durability, it lives naturally in an in memory store.

Deduplication.

In the feed: if a fan out worker retry writes the same post to a timeline twice, Bob must not see it twice. Use the post ID as a dedup key on timeline entries, enforce uniqueness at write time or filter at read time.

In ride hailing: a mobile client retrying a request must not create two pending trips. Use a client generated idempotency key; the server stores the key and its result, and a repeated key returns the cached result instead of processing anew.

The discipline of declined components.

Real rigor means naming what you chose not to build at the current scale and the condition that would change that. For example:
"I am not sharding the posts table across multiple regions today because my write QPS estimate is well within what a single primary with replicas can handle. If writes grow beyond that threshold, I would partition by user id with consistent hashing."
"I am not adding a separate notification service today because push notifications are off the hot path and an async worker on the same event queue handles them. If notification fan out volume justifies its own scaling tier, I would split it out."

These statements show the interviewer, or your technical reviewer, that you understand the tradeoffs, not just the components.

The workflow (copy this).

Six steps for any hard product design. They are numbered because order matters.

Step 1. Re run requirements and estimates for the specific product.

Five to ten minutes before touching a diagram. Pin functional requirements, non goals, and the two or three architecture driving non functional requirements. Then estimate: daily active users, read:write ratio, peak QPS, storage per entity and total at one year. Write the numbers down, they are your justification budget.

Step 2. Model the data and pick the store.

List the major entities and relationships. Write out the dominant query, the one the hot path runs every request. Design the schema around it. Pick the store that makes it fast, and name what the alternatives would have given you and why you passed.

Step 3. Define and trace the hot path.

Draw the single most critical user interaction end to end. Name every component it touches and the latency budget per hop. If any hop looks wrong, too slow, too many sequential steps, fix it at the data model level before reaching for caching.

Step 4. Add scale out one move at a time, each justified by a number.

Ask: what breaks first under this load? That is your first scale out move. Add it, name the number, describe the operational complexity it brings. Repeat: what breaks next? Work through caching, replication, sharding, and async queues in the order your bottlenecks demand, not textbook order.

Step 5. Deep dive the signature sub problem.

For the feed: which fan out strategy? What celebrity threshold in the hybrid? What staleness does the pre computed timeline accept? What happens to timelines when a post is deleted?

For ride hailing: geohash or quadtree, and why? Trace the matching loop including the concurrency control step. What happens when a claim fails? How many retries before surfacing an error to the rider?

Step 6. List and justify components you declined.

At least two. For each: the bottleneck it would address, the estimate showing you do not yet hit it, and the revisit condition.

Produce the artifact.

Below is the template. Fill it in for either the social feed or the ride hailing matcher. The fenced block is your deliverable. Every blank should be a specific answer; no generic placeholders.

A well filled artifact is three to four pages of dense specifics. If you find yourself writing "use a fast store" rather than "use a sorted set in Redis keyed by with entries scored by post timestamp," you are staying too high. Drive it down to where someone could start building.

Pitfalls.

Pitfall 1: Scaling components the load does not justify.
The tell: you added a component and cannot complete the sentence "I added this because number shows bottleneck ", it's there because it sounds right for this type of system.
Fix: Go back to your estimates. Find the number that justifies each component. If it is not there, either run the estimate that produces it or move the component to declined.

Pitfall 2: Fan out on write without a celebrity exception.
The tell: every post is pushed to every follower's timeline, no distinction between two hundred followers and twenty million. A celebrity post would take seconds and saturate your fan out workers.
Fix: Hybrid model with an explicit celebrity threshold. State the threshold in follower count, describe the read time merge for celebrity posts, and name the staleness the merge introduces.

Pitfall 3: Geospatial matching that ignores concurrency.
The tell: the matcher finds the nearest driver and assigns them, with no mention of two riders finding the same driver simultaneously. Or a "lock" held through the entire search and rank step, serializing all matching globally.
Fix: Compare and swap on the driver's status field. Search and rank are lock free; concurrency control lives only in the claiming write. Describe the retry path explicitly.

Pitfall 4: Skipping rate limiting because it is "not the interesting part."
The tell: nothing prevents a single client from issuing unlimited feed requests or location pings; you never mentioned it.
Fix: Rate limiting layer at the edge. State the algorithm, window, and limit. Two or three sentences suffice, but it must be present, rate limiting saves every other component from overload.

Pitfall 5: Local optima that fight globally.
The tell: a decision optimizing one layer creates a problem in another, e.g., sharding the timeline store by user id for write scalability, then needing a cross shard scatter gather to merge celebrity posts, adding hot path latency that partially negates the pre computation.
Fix: When you shard or partition, explicitly trace the effect on the hot path. Does it help reads, writes, or both? If it helps writes but hurts reads under a read heavy pattern, is that right? Sometimes yes, the point is choosing deliberately.

Pitfall 6: Treating declined components as afterthoughts.
The tell: ending with "we could also add X, Y, Z" and no reason why you did not. This reads as "I ran out of time" or "I listed every component I know."
Fix: Give each declined component the same rigor as accepted ones: the bottleneck it addresses, the estimate showing you do not hit it, the revisit condition. Absence must be an active decision, not an oversight.

Terms used.
High level design: a diagram and accompanying description showing the major system components, how they connect, and how data flows through them, distinct from a low level implementation design.
Fan out on write: a feed delivery strategy in which a post is propagated to every follower's pre computed timeline at write time, making reads fast at the cost of multiplied write volume.
Fan out on read: a feed delivery strategy in which a post is stored once and each user's feed is assembled on demand at read time by querying the posts of everyone they follow, keeping writes cheap at the cost of expensive reads.
Hybrid fan out: a feed delivery strategy that routes based on author follower count, fan out on write for regular users, fan out on read for celebrities, to bound write amplification while keeping most reads fast.
Timeline: the materialized, pre computed, ordered list of post IDs or content that a user sees when they open their feed; the output of fan out on write.
Celebrity problem: the condition in fan out on write where a single author with a very large follower count causes a single post to generate millions of writes, overwhelming the write tier.
Geospatial index: a data structure that organizes records by geographic location to enable efficient queries such as "find all drivers within 2 km of this point."
Geohash: a geospatial encoding scheme that maps a (latitude, longitude) coordinate to a string where nearby locations share a common prefix, enabling fast neighbor lookups via string prefix matching.
Quadtree: a tree data structure that recursively partitions a 2D space into four quadrants, with leaf cells sized to contain at most a fixed number of points, naturally adapting cell resolution to geographic density.
Matching: the process of selecting and assigning a driver to a rider in a ride hailing system, including the geospatial search, ranking, and concurrency safe claim step.
Concurrency: the condition in which multiple operations are in progress simultaneously, potentially interacting; in matching, this manifests as multiple riders competing for the same driver.
Rate limiting: a mechanism that caps the number of requests a client can make in a given time window, protecting downstream services from overload and preventing abuse.
Deduplication: the process of detecting and discarding duplicate records or requests, ensuring a retried write or message results in exactly one effect rather than multiple.
Bottleneck: the single component or resource in a system that limits overall throughput or latency; the constraint that scale out effort should address first.
Capacity planning: the practice of estimating load (QPS, storage, bandwidth) and comparing it against component limits to determine when and how to scale.
Hot path: the sequence of operations that executes on every instance of the most frequent, latency sensitive user action; the path whose performance most directly affects user experience.

Going deeper.

Read:
The engineering blogs of large social and location aware platforms describe their feed and matching architectures at length, search for "feed architecture," "fan out at scale," "geospatial indexing for ride hailing," and "matching service" in engineering blog collections. Read for the reasoning behind tradeoffs, not just the component choices.
Alex Xu's System Design Interview volumes (Volume 1 and Volume 2) cover the social feed (news feed design) and other large systems with worked examples close to the interview format.
Martin Kleppmann's Designing Data Intensive Applications provides the theoretical foundation for the consistency, replication, and partitioning decisions that appear throughout both systems.

Practice:
If you designed the social feed for this lesson's artifact, now design the ride hailing matcher from scratch. Work through the geohash vs quadtree decision, the driver location update pipeline, and the concurrency control in the matching loop. Apply the same six step workflow.
If you designed ride hailing, go back and design the feed. Work through all three fan out strategies, pick the hybrid, and articulate exactly where the celebrity threshold sits and what the merge at read time looks like.
Time yourself: set a hard limit of forty minutes for the full design. This trains the pacing you will need in a live setting.

Bridge to rung 10:
Composing the system is necessary but not sufficient for the expert setting. Rung 10, The Whiteboard Method and Defending the Design, is about running this process live, in real time, under questioning. The difference is not the quality of the design; it is the fluency with which you produce it while narrating your reasoning aloud, responding to "what if" challenges without losing your thread, and defending every tradeoff under scrutiny. The methods are the same. The performance dimension is new.

Start preparing by doing your rung 9 artifact again, but speak it aloud as you write. Narrate every decision. Practice saying "I am adding this because my write QPS estimate of X exceeds what a single node can handle" rather than silently drawing a box labeled "sharded DB." The voice is the bridge.

Check yourself.
What sentence must you be able to complete before adding any component to a design, and what do you do if you can't complete it?
Why does hybrid fan out solve the celebrity problem, and what new complexity does it add at read time?
In the ride hailing matcher, exactly where does concurrency control live, and why is holding a lock through search and rank wrong?
Why is geohash usually easier to defend than a quadtree in an interview, and what is geohash's main weakness?
What three things must accompany every declined component in your artifact?

Answers
"I am adding this because number shows bottleneck." If you can't, either run the estimate that produces the number or move the component to the declined list with a revisit condition.
It routes celebrity posts to fan out on read, so one post never triggers millions of timeline writes. The new complexity: a celebrity classification tier plus a read time merge of live celebrity posts into the pre computed timeline (a bounded merge sort that must handle clock skew).
Only in the claiming write: a compare and swap that sets driver status to claimed only if currently available. Search and rank stay lock free. A mutex held through search and rank would serialize all match attempts globally.
Geohash is a flat string prefix lookup, simple to describe, fast in any key value store, easy to partition. Its weakness is fixed cell size: dense urban cells can become hot and may need subdividing, whereas a quadtree adapts cell size to density.
The bottleneck it would address, the estimate showing you do not yet hit that bottleneck, and the specific revisit condition that would trigger adding it.

TL;DR.
Expert design is conducting, not playing: sequence decisions, and justify every component with a number, "I am adding this because number shows bottleneck."
Order matters: requirements and estimates becomes data model and store becomes hot path becomes scale out moves one at a time becomes signature deep dive becomes declined components.
Fix the data model before caching; a hot path join defeats any cache.
Feed's signature problem is fan out: push is cheap reads / ruinous celebrity writes, pull is cheap writes / expensive reads; the hybrid routes by follower count and merges celebrity posts at read time.
Ride hailing's signature problem is geospatial concurrency: geohash cell + 8 neighbors for search, in memory store for high churn driver locations, compare and swap on driver status for the claim.
Search and rank lock free; concurrency control only in the conditional claiming write, with retry next candidate on failure.
Rate limiting at the edge (token bucket or sliding window); dedup via post ID keys (feed) and client idempotency keys (ride hailing).
Declined components get full rigor: bottleneck, number showing you don't hit it, revisit condition.
Every component is a debt, sharding, caching, and replication each add failure modes that must earn their place.


Part 14. Whiteboard Method And Defense.

L10, The Whiteboard Method and Defending the Design.
A master architect at a whiteboard is a tour guide, not a tourist: they lead you through the decision space, pointing out every road not taken, so the listener never has to wonder why.

Tier: Master Lesson handle: A whiteboard dossier, clarifying questions + non goals, estimates, API sketch, high level diagram, one deep dive, a "buys X / surrenders Y" line for every scaling decision, and a short written defense naming the bottleneck to watch and the condition that would force a redesign.

Intuition.

Picture two architects at the same whiteboard, given the same prompt: "Design a URL shortener that can handle Twitter scale traffic."

The first architect draws silently. A box labeled "App server." Another labeled "DB." An arrow. A cache. A CDN. Within four minutes there is a complete diagram on the board. It looks correct. The interviewer, or the engineering lead, or the skeptical peer, asks, "Why did you use consistent hashing here?" A pause. "Why not Postgres instead of Cassandra?" Another pause. "What happens when a celebrity posts a link and you get ten million hits on one short code in thirty seconds?" Longer pause.

The second architect holds the marker but doesn't draw yet. They say: "Before I put anything on the board, let me make sure I understand what we're building. Are we optimizing for reads, writes, or both? Is link analytics in scope? Do we need custom aliases? Can links expire?" They write the answers in the top left corner. Then: "Let me sanity check scale, a billion links created per year is only about thirty writes per second on average, a few hundred at peak. But reads are probably a hundred to one over writes, so tens of thousands of redirects per second at peak, and a single viral link can concentrate that on one key. So the write path is easy; the read path needs to handle tens of thousands of QPS with burst headroom on hot keys." Only then does the marker go to the board.

The difference is not knowledge, both architects know consistent hashing. The difference is narration discipline. The second architect has turned a private thought process into a shared map. Every component earns its place by solving an explicitly named problem. When the skeptical question arrives, "why not Postgres?", the answer is already built into the story: "We established a heavily read skewed, single key access pattern with geographic distribution. Postgres can get there with sharding work, but that complexity costs operational simplicity, and the access pattern, single key reads, no joins, doesn't reward the relational model."

Everything in this lesson is a concrete discipline for reproducing that second architect's behavior on demand, under time pressure, in front of a skeptical audience.

What's actually happening.

The method as a driven sequence.

The whiteboard method is not a free form conversation. It is a sequence with five phases, each with a defined output, and you drive it, you don't wait to be invited into the next phase.

Every phase produces a visible artifact before you advance, and a constraint change sends you back to Phase 1 out loud, never to a frozen restart.

Phase 1: Scope clarification and non goals. Before you draw or estimate anything, pin the problem. "Design a notification system" contains a dozen different systems depending on what you ask: push to mobile? In app bell? Email? SMS? Read receipts? Multi tenancy? Does delivery order matter? Can notifications be lost? Each is a branch in the design tree. Clarify until you can write down: (a) what is in scope, (b) what is explicitly out, the non goals, and (c) the two or three non functional requirements that will govern every tradeoff. Non goals are not admissions of failure; they are precision instruments. "We are not building a real time presence indicator" closes off a large, expensive design branch and buys you the simpler path. Write the non goals on the board and leave them there, you will refer back to them when a decision is challenged.

Phase 2: Estimates, spoken aloud. Back of envelope math is not about the exact number. It is about finding the regime: two hundred QPS and two hundred thousand QPS are different worlds, and the partitioning strategy, caching tier, and database choice all shift between them. Speak the math: "Assume a hundred million daily active users, ten percent post per day, ten million writes per day, roughly a hundred writes per second average; with a ten to one peak factor, call it a thousand. Reads are maybe fifty per write, so fifty thousand reads per second at peak." No calculator, powers of ten and comfortable rounding. The estimates answer: one machine or a hundred? Gigabytes or petabytes? Does the read:write ratio justify a cache? Write the numbers on the board next to the non goals.

Phase 3: API contract. Before drawing the internals, define the surface the outside world sees, two or three endpoints, their parameters, their response shape. This forces two things. First, it confirms you and your listener agree on what the system does; if you define an endpoint they didn't expect, you find the misalignment before building around it. Second, it gives the internal design a north star: every component you draw has to serve the contract. If you can't trace a component back to an endpoint, question whether it belongs.

Phase 4: High level design. Now you draw, deliberately coarse. Client, load balancer, app servers, primary store, maybe a cache. Then narrate one request end to end. Write path: POST /shorten hits the load balancer, routes to an app server, which generates an ID, writes the database, writes the cache, returns the short code. Read path: GET /r/ code becomes load balancer becomes app server checks the cache, on a miss queries the database, returns the redirect. You are establishing the skeleton, components and data flows, before going deep on anything. Many candidates skip this and dive straight into the hard problem. That's a mistake: the high level diagram is the map, the deep dive is the territory, and without the map your audience is lost the moment you start discussing consistent hashing or write ahead logs.

Phase 5: Deep dive on the one or two deciding components. Every system has one or two components where the interesting engineering lives. URL shortener: ID generation and the read path at scale. Feed system: fan out. Ride hailing: geospatial matching. Chat: message ordering and delivery guarantees. Pick the hardest sub problem, ideally the one the estimates surfaced, and go deep. This is where you earn the master tier: not just naming the tool (consistent hashing), but why you're reaching for it (range partitioning creates hot spots when short codes are accessed by recency), what it costs (resharding is operationally expensive, cross node queries are harder), and how you'd manage the cost (virtual nodes reduce resharding pain; eventual consistency on analytics is acceptable because the contract established analytics latency is not critical).

Thinking out loud, making the space visible.

"Thinking out loud" is so common a phrase it has lost its meaning. What it actually requires is narrating three specific things most people keep private:

Assumptions. When you don't know a number, say so and state what you're assuming. "I'm assuming a ten to one read:write ratio, if it's actually fifty to one we'd invest more heavily in the caching tier." This is precision, not weakness. An assumption you name can be corrected; an assumption you hide becomes a bug in the design that only surfaces under scrutiny.

Rejected alternatives. For every significant component there is at least one other thing you could have done. Name it and reject it explicitly: "I could use a relational database here. I'm not, because the access pattern is pure key lookup, no joins, no complex queries, and the write volume makes row level locking a bottleneck. The relational model buys us nothing and costs us horizontal scale." Rejecting an alternative explicitly demonstrates that you know it exists, evaluated it, and chose deliberately. This is the single biggest differentiator between a solid candidate and an outstanding one.

Confidence levels. Some parts of your design are certain; others are guesses. Say which is which. "I'm confident cache aside works here, the read:write ratio is high and TTL invalidation is acceptable because link destinations don't change. I'm less certain about shard count, that depends on write growth, and I'd instrument it and revisit after six months of production data." Calibrated confidence is a senior skill: false certainty about everything is a junior mistake, and so is uncertainty about everything. The master tier knows which decisions are load bearing and which are revisable.
Common misconception: "Thinking out loud" means narrating everything you know about every component. It doesn't, it means narrating the decision structure: the assumption, the rejected alternative, the confidence level. A stream of trivia about Redis internals is noise; "I chose cache aside over write through because mutations are rare" is signal.

The running cost commentary.

Every scaling move has two sides: what it buys and what it surrenders.

The running cost commentary means you say both sides every time, as a reflex. "I'm adding a Redis caching layer, that buys sub millisecond read latency and cuts primary store load by roughly ninety percent given our read:write ratio, but we accept up to TTL length staleness on link metadata, which is fine because we established link destinations are immutable." Fifteen seconds. It demonstrates you understand consistency, tied the decision to the actual access pattern, and validated the tradeoff against the Phase 1 requirements. That is not padding, it is building trust.

Adapting live when a constraint changes.

A strong interviewer or design reviewer will change a constraint mid session. "Now assume read after write consistency is required for all users." Or: "We now need a billion users instead of a hundred million." Or: "Actually, links can be mutated after creation." Each is a test of whether your design is understood or memorized. A memorized design freezes when the constraint changes. An understood design, where every component is anchored to a reason, can navigate.

The discipline: when a constraint changes, return to Phase 1 aloud. "Okay, read after write consistency required. Let me trace what that changes. It invalidates cache aside as described, because a write to the primary followed by a read could hit a stale cache entry. To satisfy read after write I either write through the cache on every mutation, feasible here because mutations are rare, or route reads immediately after writes to the primary, bypassing cache, via a sticky session or token. Let me think about which is simpler given our traffic shape." You are narrating the impact analysis in real time. That is the skill. The specific answer matters less than demonstrating you can trace a constraint change through the architecture to its consequences.

Pointing at the single most likely bottleneck.

Every design at a given scale has one component that fails first. Naming it before it bites is a sign of experience, not pessimism, but the practical art of knowing where to put the monitoring, the runbooks, and the headroom.

The bottleneck is usually the component with the most traffic, the most stateful coordination, or the most expensive failure mode. In a heavily read biased system at moderate scale, it is often the database read path. In a fan out write system, queue depth and consumer lag. In a geospatial matching system, the hot region where demand spikes and supply is thin.

Say it explicitly at the close: "The component I'd watch most carefully is the database write path. At a thousand writes per second we're well within single leader capacity, but a tenfold viral growth spike would build replication lag on followers and could saturate leader throughput. I'd instrument replication lag from day one and have a playbook ready for horizontal write sharding if lag consistently exceeds five seconds during peak." That is a complete, actionable statement: component, metric, threshold, escalation plan.

The hardest judgment, knowing when the simple design is already right.

The master tier is not defined by reaching for the most complex tool. It is defined by knowing when not to. A system handling five hundred QPS, with three engineers and six weeks to production, does not need Kafka, consistent hashing, or multi region active active replication. It needs Postgres, a small Redis cache, a few app servers behind a load balancer, and a well indexed schema.
Common misconception: More architecture signals more seniority. In reality over engineering is more common at the advanced level than at the beginner level, advanced practitioners know the complex tools and feel the pull to use them. Reviewers read an unjustified Kafka cluster as inexperience, not sophistication.

The discipline is: justify every component against the estimates. "We said write volume is a hundred per second. A single well provisioned Postgres instance handles tens of thousands of writes per second. There is no problem here for sharding to solve. I'm explicitly declining to add it." Explicitly declining is as important as explicitly adding, it proves the design is intentional in both directions.

The workflow (copy this).

Use this sequence every time, in interviews, in design reviews, in architectural proposals.
Clarify scope and state non goals. Ask until you can write: what is in scope, what is not, and which two or three non functional requirements (latency, availability, consistency, scale) govern every tradeoff. Write them on the board and leave them there.
Estimate aloud. DAU becomes QPS (read and write, average and peak) becomes storage per year becomes bandwidth. Find the regime. Round aggressively. Write the numbers on the board.
Sketch the API contract. Two to four endpoints or method signatures. Parameters and response shape. Confirm alignment before building anything.
Draw the high level design. Coarse skeleton first: client, load balancer, app servers, primary store, cache if the estimates justify it. Narrate one request end to end through the write path and one through the read path.
Deep dive the deciding component. Pick the one or two components the estimates make hard. Go deep: explain why you chose this tool, name the alternative you rejected, state what you buy and what you surrender.
For every scaling move, say "buys X, surrenders Y." Make this a reflex. Caching, sharding, replication, queues, each one gets the two sided sentence before you move on.
Name the bottleneck and the revisit condition. Which component fails first if load grows? What metric do you watch? What is the threshold that triggers a redesign? State it explicitly before closing.

Produce the artifact.

Pitfalls.

Pitfall 1: Silent decisions
The tell: a component appears on the board with no spoken reason. A CDN materializes. A Kafka cluster gets drawn. The audience has no idea why.
Fix: nothing goes on the board until you have said out loud what problem it solves and what it costs. If you catch yourself drawing silently, stop, name the component, and give the two sided sentence before continuing.

Pitfall 2: Waiting to be driven instead of driving
The tell: you pause after each phase and look at the interviewer or reviewer, waiting for a prompt to continue.
Fix: own the sequence. After Phase 1 say, "Let me estimate before I draw anything." After Phase 2 say, "Let me sketch the API contract." You set the pace. The reviewer's job is to redirect or probe, not to pull you forward.

Pitfall 3: Over building the simple case
The tell: you reach for sharding, Kafka, and a multi region active active topology for a system your own estimates say handles two hundred writes per second and can tolerate a few minutes of downtime.
Fix: after estimating, ask explicitly whether the simple design, one or two app servers, a single primary database, a small cache, already satisfies all the non functional requirements. If it does, say so and defend it: "I'm explicitly not adding a message queue, the write volume is well within synchronous handling capacity, and async processing would introduce delivery complexity the numbers don't justify."

Pitfall 4: Not adapting when a constraint changes
The tell: when the interviewer changes a constraint, you either ignore it ("yeah, that's fine") or freeze and reach for a completely different memorized design.
Fix: return to Phase 1 aloud. Say which non functional requirement has shifted, trace the impact through the design component by component, and identify the minimum surgical change that satisfies the new constraint. You are demonstrating impact analysis, not redesigning from scratch.

Pitfall 5: Defending by authority instead of by tradeoff
The tell: "We use Cassandra because that's what Netflix does." Or: "Consistent hashing is the industry standard for this."
Fix: every defense has to be rooted in your estimates and your non functional requirements. "We use a hash partitioned store because the access pattern is pure single key lookup at a write volume that exceeds single node capacity, and the data model has no cross entity queries requiring range scans." That is a defense. Citing authority is not.

Pitfall 6: Naming the bottleneck only when challenged
The tell: the bottleneck only comes up when the reviewer asks "what breaks first?"
Fix: build the bottleneck statement into the closing of every design, always. It signals production experience and pre empts the most common probing question, which gives you narrative control.

Terms used.
Whiteboard method, The structured five phase discipline for presenting a system design: scope clarification, estimation, API contract, high level design, and deep dive, with narrated tradeoffs throughout.
Scope clarification, The opening phase where you pin what is in scope, what is explicitly not, and which non functional requirements govern every tradeoff.
Non goals, Capabilities explicitly excluded from scope. Writing them down prevents scope creep and justifies simpler design choices.
API contract, The external facing surface of the system: the endpoints or methods, their inputs, and their outputs. Defined before the internal design so both parties agree on what the system does.
High level design, The coarse skeleton of the system, major components and data flows, before any deep dive. The map before the territory.
Deep dive, A close examination of the one or two components where the hard engineering problem lives, including mechanism, alternatives rejected, and failure handling.
Bottleneck, The component that saturates first as load grows. Naming it proactively, with the metric and threshold that signal its approach, is a sign of production experience.
Tradeoff, Every architectural decision has two sides: what it gains and what it gives up. A tradeoff is not balanced if only one side is stated.
Assumption, A stated, named placeholder for information you don't have. Assumptions you name can be corrected; assumptions you hide become silent bugs in the design.
Consistency, The degree to which all readers see the same data at the same time. Strong consistency means every read reflects the latest write; eventual consistency means reads may return stale data for some window of time.
Simplicity, The property of a design that minimizes components, operational burden, and failure modes. Simplicity is not laziness, it is the hardest constraint to defend under pressure to add complexity.
Cost (in architecture), What a scaling move gives up: consistency, simplicity, latency, money, or operational burden. A cost is always paired with a benefit; stating only the benefit is incomplete.
Over engineering, Adding components or complexity beyond what the estimates and non functional requirements justify. The most common failure mode at the advanced tier.
Revisit condition, The specific metric or threshold that, when crossed, signals that the current design can no longer meet its non functional requirements and must be changed. A revisit condition makes the design's limits explicit and actionable.
Narration, The discipline of speaking every decision out loud as it is made, including the alternatives rejected and the cost accepted. Narration is what separates a design that can be understood from one that can only be memorized.
QPS (queries per second), The rate of requests a system must handle, used to determine whether a single node, a caching tier, or horizontal scaling is required.
Read:write ratio, The proportion of reads to writes, used to justify caching tiers and replica sets.
Back of envelope estimation, Fast, order of magnitude arithmetic done during Phase 2 to establish the regime of the problem: one machine or a hundred, gigabytes or petabytes.
Non functional requirement, A constraint on how the system behaves rather than what it does: latency targets, availability guarantees, consistency level, throughput floor.
High availability, The property of a system that continues serving requests despite component failures, typically achieved through redundancy and automatic failover.
Stateless, An application server that holds no per user state, enabling any request to be routed to any instance. Statelessness is what makes horizontal scaling of the app tier simple.
Idempotency, The property of an operation that can be applied more than once without changing the result beyond the first application. Required for safe retry logic in distributed systems.
Fan out on write, Writing to each follower's timeline at write time, so reads are fast but writes are expensive for users with large follower counts.
Fan out on read, Computing a user's feed at read time by merging followed users' recent posts. Reads are expensive; writes are cheap.
Hybrid fan out, Applying fan out on write for ordinary users and fan out on read for high follower count accounts, to avoid the celebrity problem at write time.
Consistent hashing, A partitioning strategy that assigns data to nodes on a virtual ring, minimizing the data movement required when nodes are added or removed.
Replication lag, The delay between a write being committed on the primary and being visible on a replica. The primary metric for how close a replica is to the primary's state.
Cache stampede, The spike of simultaneous requests to the origin that occurs when a popular cached item expires and many clients miss concurrently. Mitigated with jitter on TTL or probabilistic early refresh.
Hot spot, A partition, node, or cache key that receives disproportionate traffic, often because the partition key was poorly chosen or because a single entity is unusually popular (the celebrity problem).
Outbox pattern, A technique for reliable event publishing: write the event to a local "outbox" table in the same transaction as the business data, then a separate process reads the outbox and publishes to the queue. Prevents the dual write inconsistency.

Going deeper.

Read:
The prior nine lessons in this guide form the component vocabulary you recruit in Phase 5 deep dives. Rung 5 (Caching) is where to go when your deep dive centers on invalidation. Rung 7 (Partitioning and Sharding) is where to go when consistent hashing or hot keys are the hard problem. Rung 9 (Composing the Whole System) is the practice run for the assembly skill you are now narrating as a live method.
Look for published design review processes at companies that have shared them publicly, companies like Stripe, Cloudflare, and Dropbox have engineering blog posts describing how they run internal design reviews. Notice the common thread: every one of them has a version of "state the problem, state the constraints, then propose and evaluate alternatives."

Practice:
Time a full mock session end to end: give yourself forty five minutes, pick a prompt you haven't seen before ("design a distributed rate limiter" or "design a hotel booking system"), and work through all five phases out loud, speaking every assumption, every rejected alternative, and every buys/surrenders sentence. Record it if you can. The gaps in narration are obvious on playback.
Practice the constraint change drill: run Phase 1 through Phase 4 for any familiar prompt, then introduce one constraint change ("now assume read after write consistency is hard required" or "now assume the user base is ten times larger") and narrate the impact analysis without redrawing from scratch.
Run the dossier template on two or three different prompts until filling in every section is automatic. The template is a muscle, it needs repetitions, not study.

Bridge, this guide is the spine:
This guide teaches you to run the method. The depth at each phase comes from the preceding nine rungs. When you reach for a sharding strategy in Phase 5, the full precision for that decision lives in Rung 7. When you discuss cache invalidation, Rung 5 is the deep reference. When you are choosing between relational and document stores in Phase 3, Rung 3 is where the full reasoning lives. The whiteboard method is the orchestration layer; every other guide in this series is a component you can now recruit deliberately, on demand, with stated reasons and named costs.

Check yourself.
What are the five phases of the whiteboard method, and what visible artifact does each one leave on the board?
An interviewer changes a constraint mid session ("reads must now be read after write consistent"). What is the disciplined response, step by step?
Give the two sided "buys / surrenders" sentence for adding a message queue.
Your estimates show 200 writes/sec and tolerance for minutes of downtime. What does the master tier move look like here, and what sentence do you say?
What four elements make a bottleneck statement complete and actionable?

Answers
(1) Scope + non goals becomes in scope list, non goals, and 2 3 non functional requirements written on the board; (2) estimates aloud becomes QPS/storage/ratio numbers on the board; (3) API contract becomes 2 4 endpoints with params and response shapes; (4) high level design becomes coarse diagram plus one narrated write path and one narrated read path; (5) deep dive becomes the one or two hard components with rejected alternatives and stated costs.
Return to Phase 1 aloud: name which non functional requirement shifted, trace its impact through the design component by component (e.g., it invalidates cache aside because a read after a write can hit a stale entry), then identify the minimum surgical change (write through on mutation, or route post write reads to the primary), impact analysis, not a redesign from scratch.
A queue buys decoupling and burst absorption; it surrenders write path latency (the producer returns before the work is done) and introduces at least once delivery, which forces idempotent consumers.
Explicitly decline complexity: "A single well provisioned Postgres instance handles tens of thousands of writes per second, there is no problem here for sharding (or Kafka) to solve, so I'm explicitly declining to add it." Declining out loud is as important as adding out loud.
The component, the metric to watch, the threshold for concern, and the escalation/redesign plan, e.g., "watch the DB write path; instrument replication lag; worry if it exceeds 5s sustained at peak; playbook ready for write sharding."

TL;DR.
Drive a fixed five phase sequence, scope/non goals becomes estimates aloud becomes API contract becomes coarse high level design becomes deep dive on the 1 2 deciding components, and never wait to be pulled forward.
Nothing goes on the board silently: every component gets a spoken problem it solves and a spoken cost.
Narrate the three private things: assumptions ("I'm assuming 10:1 reads"), rejected alternatives ("not Postgres, because."), and confidence levels (certain vs. revisable).
Estimates find the regime, not the exact number, one machine or a hundred, gigabytes or petabytes, and every later component must be justified against them.
Every scaling move gets the reflex sentence: "buys X, surrenders Y" (cache: latency for staleness; queue: decoupling for write latency + idempotency burden; sharding: write scale for cross shard simplicity).
When a constraint changes mid session, return to Phase 1 aloud and trace the impact, minimum surgical change, not a memorized redesign.
Close every design by naming the bottleneck: component + metric + threshold + escalation plan.
Knowing when the simple design is already right, and declining complexity out loud, is the master tier move; over engineering is the advanced tier failure mode.
Defend by tradeoff rooted in your own estimates and NFRs, never by authority ("Netflix does it").


Part 15. Debug.

System Design: Debugging at Staff Level.
A design fails in two places, on the whiteboard, where the reasoning is wrong before anything is built, and in production, where the tradeoff you named came due. This is the playbook for cornering both: the characteristic failure modes of scaled architectures, the order you look at things, and when a staff engineer stops root causing and stabilizes.

"Debugging" in system design has two honest meanings, and a staff engineer works both. The first is debugging a design, catching the flawed reasoning at the whiteboard or in the design doc, before a line of code exists, when it is a hundred times cheaper to fix. The second is debugging the running system the design became, where the bill for every scaling tool, the cache's staleness, the replica's lag, the shard's hot key, the queue's redelivery, arrives as a real incident at 3am. The through line from concepts.md holds here too: almost every production failure at this layer is the surrender you accepted (consistency, simplicity, or cost) finally being collected. Debugging is often just finding which bill came due.

How this layer fails, a taxonomy.

These are the characteristic failure modes of scaled architectures, specific to the tools on this ladder, not generic "the server is down."
Read your writes violation (replication lag). A user writes to the leader, immediately reads from a follower that's milliseconds behind, and their own change has vanished. The "I posted a comment and it disappeared" bug. It's intermittent, user specific, and invisible in aggregate metrics because the write succeeded, the data is there, just not on the replica that answered.
Stale cache / invalidation failure. The underlying data changed but a cached copy is still serving the old value, a lie with a TTL. Ranges from harmless (a URL mapping that never changes) to dangerous (a stale permission, a stale price, a stale balance). The nastier cousin is the cache that was never invalidated on write and will stay wrong until it happens to evict.
Hot key / hot shard. One partition takes traffic wildly disproportionate to its share, a celebrity user, a viral short code, a Monday morning range, and overloads a single machine while the rest of the fleet idles. The scheme looks perfectly balanced on paper and is on fire in one spot.
Queue backlog / consumer lag. Producers outrun consumers and the backlog grows faster than it drains. A new failure mode that didn't exist before you added asynchrony: the work isn't lost, it's just arriving later and later, and "eventually" quietly becomes "hours."
Duplicate / out of order processing. At least once delivery means a consumer sometimes sees a message twice or out of order; a non idempotent consumer double charges, double sends, or corrupts state. The message system did exactly what it promised, the design assumed exactly once, which doesn't exist.
Thundering herd / cache stampede. A hot cache entry expires and a thousand concurrent requests all miss and hit the database simultaneously, or a restarted node comes back with a cold cache and gets flattened. The system was fine until the instant of expiry or restart.
Retry storm / metastable failure. Something gets briefly slow, clients retry, retries add load, load makes it slower, more retries, the system stays down under a load it created, even after the original trigger is gone. It won't self heal because the retries are the problem now.
Split brain / lost writes (multi leader & leaderless). A partition lets two nodes both accept writes, or a failover promotes a follower that was behind, and conflicting or dropped writes result. The availability you bought for write paths, billed as consistency.
Cross shard query collapse. A query that was trivial inside one database now fans out to every shard, and the tail shard decides the latency, or a transaction that needs two shards has no clean way to stay atomic. The scale you bought, billed as the easy queries you used to take for granted.

The triage sequence, the first fifteen minutes.

Order matters because it moves from cheap and common to expensive and rare, and because each step narrows the next. Don't skip ahead to the exotic cause while the boring one is unchecked.
What changed? First, always. Deploys, config flips, feature flag flips, a traffic surge, a dependency's incident. The overwhelming majority of incidents are triggered by a change, and the fastest fix is often to reverse it. If a deploy correlates with the onset, you may be done before you've understood anything, roll back, then investigate at leisure.
Is it everyone or someone? Blast radius. All users or one shard's worth? All requests or only writes then reads? One region? This single question splits the taxonomy in half: "some users, intermittent, write then read" screams replication lag; "one slice of the keyspace" screams hot shard; "everyone, everything" points at a shared dependency or the edge.
Read path or write path? Which of the two arrows is broken? Writes failing but reads fine points at the leader, the queue, or a lock; reads failing but writes fine points at replicas, cache, or the query path. Keeping these separate (the habit from tools.md) is what makes this a two second question instead of a two hour one.
Follow the request through the boxes, in order. Client becomes edge/CDN becomes load balancer becomes app becomes cache becomes datastore becomes replicas/shards becomes queues. Walk the same diagram you designed, checking health and latency at each hop. The failure is at the first box where the numbers go wrong; everything downstream of a saturated box is a symptom, not the cause.
Look at saturation before errors. A resource near 100% utilization produces queueing delay that masquerades as a dozen unrelated errors. Check the utilization of the suspect box (CPU, connections, queue depth, replica lag) before you chase the error messages, because the errors are usually the saturation's shadow.

Localizing the fault, cutting the search space in half.

The distributed systems move is to bisect by dimension, not by reading logs linearly. Each cut halves the space.
Bisect by layer. Is the fault above or below a given box? Hit the cache directly, then the database directly. If the DB is fast and the cache is slow, the fault is at or above the cache. One probe eliminates half the stack.
Bisect by tenant / key. Reproduce with a specific user or key that's failing versus one that isn't. If it's key dependent, you've localized to a shard or a hot partition; if it's universal, the partition layer is exonerated and you look at shared infrastructure.
Bisect by time. Pin the exact onset moment and line it up against the deploy/config/flag timeline. "It started at 14:32" plus "the flag flipped at 14:31" is a near complete diagnosis. The correlation is the bisection.
Bisect the read/write split deliberately. Force a read from the leader; if the anomaly vanishes, it was replica lag. Bypass the cache; if it vanishes, it was staleness. Each targeted bypass is a clean binary answer that removes a whole class of cause.
Bisect fan out by shard. For a cross shard query that's slow, time it per shard. The tail shard is almost always one hot partition, and now you've turned "the query is slow" into "this one shard is slow," which is a different and solvable problem.

The hard bugs, and how a staff engineer corners each.
The intermittent read your writes ghost. Reproduces only sometimes, only for the user who just wrote, never in a test that reads slowly. Corner it by removing the timing luck: read immediately after a write, from a follower, in a tight loop, now it's deterministic. The fix is a routing decision (read after write goes to the leader, or a session sticks to a consistent replica), not a code patch. Name it as lag, not as data loss, and the panic drains out of the room.
The cache stampede at expiry. Invisible until a hot key expires, then a synchronized flood. Corner it by looking at DB load at the moment of the latency spike and correlating with TTL boundaries, the sawtooth aligned to your TTL is the fingerprint. Staff engineers defuse it before it bites (request coalescing so one miss populates for all, jittered/staggered TTLs, serving stale while revalidate) because reproducing it in prod is expensive and cruel.
The metastable retry storm. The hardest, because the original trigger is gone and the system still won't recover, the retries are self sustaining. Corner it by recognizing the shape: load stays pinned above capacity with no external cause, and healthy looking clients are the source. You don't root cause your way out live; you break the loop (shed load, disable retries, drain the queue) and then find the original spark. Trying to understand it before breaking the loop just prolongs the outage.
The hot shard that the scheme swears is balanced. Aggregate shard metrics look even because they average over time; the hot shard is bursting. Corner it with per key or per partition traffic at fine granularity, not fleet averages. The fix is rarely a better hash, it's isolating the offender (split the hot key, replicate that partition, front it with a dedicated cache). Resharding is the plan you designed before this happened (L07), which is why it's a plan and not a panic.
The duplicate that only happens on redelivery. Everything's correct until a consumer restarts, a visibility timeout lapses, or a rebalance replays messages, then a charge fires twice. Corner it by forcing the redelivery (kill a consumer mid batch) rather than waiting for it. The fix is never "make delivery exactly once", that doesn't exist, it's idempotency: a dedup key so processing twice is harmless, the outbox pattern so producing and committing are atomic (L08).

False trails, symptoms that point at the wrong cause.
"The database is slow" when the database is idle. High end to end latency with a bored database usually means queueing in front of the DB, connection pool exhaustion, a saturated app tier, or lock contention. The DB is the victim of a backlog, not the cause. Check pool utilization and wait time before you tune a single query.
Blaming the newest component. The cache or queue you added last is the reflexive suspect, but it's often faithfully exposing a pre existing bug (a non idempotent handler, a race) that only surfaced under the concurrency the new component enabled. The trigger is not always the cause.
"It's a network problem." The universal escape hatch. Real partitions happen, but "network" is more often a misread of replica lag, a timeout that's actually saturation downstream, or a retry storm. Demand the specific evidence (packet loss, partition, DNS) before accepting it, because it's the diagnosis people reach for when they've stopped looking.
The coincidental deploy. A deploy near the onset is a strong signal, but not proof. Sometimes the deploy is innocent and a traffic surge or an upstream incident is the real trigger. Roll back anyway if it might help (it's cheap and reversible), but keep looking; don't let the rollback close the investigation if symptoms persist.
Averages hiding the tail. A healthy mean latency with users screaming means your pain lives at p99, one hot shard, one slow replica, one GC pause. The average is the most reliable liar in the room; look at the distribution, not the mean.

When to stop debugging, mitigate first, root cause later.

The staff judgment call is that understanding is not the goal during an incident, stability is. A junior engineer keeps digging for the root cause while users suffer; a staff engineer stabilizes first and investigates second, and knows exactly when to make that switch.

Switch to mitigation the moment these are true: users are actively harmed, and you have a lever that stops the harm without needing to understand the cause. Roll back the correlated deploy, flip the feature flag off, shed load, fail over, serve stale from cache, drain the queue. You do not need to know why to know that reversing the last change or reducing the load will help. Reach for the reversible lever first, always.

Preserve evidence while you stabilize, because mitigation destroys the crime scene. Before you roll back or restart, capture what the post mortem will need: a snapshot of the metrics at peak, a sample of failing request IDs, the current queue depth and replica lag, a thread/heap dump if a node is wedged, the exact timeline of what flipped when. A restart that clears the wedged state also clears the evidence; grab it in the same motion. Then stabilize, breathe, and root cause from the artifacts instead of from the live fire.

The deeper judgment, sometimes the simple design was already right. Not every incident demands a new component. The staff move is often to remove complexity (turn off the clever cache tier that's causing the stampede) rather than add more, and to resist the reflex to over build a fix in the adrenaline of the moment. The best post incident change is frequently smaller than the system that failed. Fix the trigger, harden the one weak seam, and refuse to bolt on architecture the numbers don't justify.

See also.
Tools, the instruments (estimation, the diagram, the tradeoff ledger) you debug with.
Concepts ladder, every failure here is a bill from a tradeoff named there.
Resilience & failure handling, designing so these failure modes degrade gracefully instead of cascading.
Incident response, the operational discipline around mitigate first and evidence preservation.
Distributed systems, the theory under lag, split brain, and delivery semantics.


Part 16. Tools.

System Design: Tools.
The instruments a staff engineer actually reaches for at the whiteboard and in the design doc, the number sense, the diagram, the access pattern lens, and the tradeoff ledger, plus the one rule underneath them all: every scaling tool buys throughput by surrendering consistency, simplicity, or cost, so name which.

System design has no compiler and no CLI. Its "tools" are instruments of thought and communication: the estimation you do out loud, the diagram you draw, the lens you choose a store through, and the ledger where you write down what each decision costs. A junior engineer treats these as ceremony to get past before the "real" design. A staff engineer knows they are the design, the diagram is the artifact a team builds against, the estimate is the criterion every later choice is judged by, and the tradeoff ledger is the thing that makes a skeptical principal engineer trust you. This page is the panel of instruments, when to reach for each, and the blind spot every one of them hides.

The toolbox at a glance.

Core tools, deeply.

Back of envelope estimation, the number sense.

What it is. Turning words into orders of magnitude, out loud: users times actions gives writes per day; divide by 86,400 seconds gives average QPS; multiply average by a peak factor gives the QPS you actually provision for; objects times bytes gives storage; the read to write ratio tells you which side of the system is under real load.

How a staff engineer uses it. Not to be precise, to be directionally decisive. The estimate exists to answer one question: is this a single box problem or a distributed problem? Most systems, honestly estimated, need far less than the candidate assumes, and the staff move is often to stop scaling because the numbers don't justify it. When the numbers do bite, they point at the exact bottleneck, a read:write ratio of 1000:1 tells you to spend your design budget on the read path and leave writes boring. The estimate is done aloud so the room sees the assumptions, because the assumption is where the argument actually lives.

Power move. Carry the read:write ratio as a first class number, not a footnote. It is the single fact that most shapes the design, it justifies (or kills) the cache, the read replicas, the fan out choice, and stating it early lets every later decision inherit its authority.

Blind spot. Estimation tells you the average and the total. It is blind to distribution, the hot key, the celebrity, the viral spike, the tail latency that a mean hides. A system that is comfortable on average numbers can still be on fire at p99 or at one overloaded shard. Estimation sizes the ocean; it cannot see the wave.

The box and arrow diagram, the shared picture.

What it is. Boxes for the parts (client, load balancer, app server, database, cache, queue, CDN) and arrows for what travels between them. The unit of the whole discipline: everything from Rung 1 onward is the story of one box that can no longer do its job, and what you split, copy, or place in front of it.

How a staff engineer uses it. As the forcing function for honesty. You cannot hand wave on a diagram, either the arrow from app server to cache exists or it doesn't, and if it does you must say what crosses it and what happens on a miss. A staff engineer draws the single box version first and narrates one request end to end before adding a single scaling component, because a diagram you can't trace a request through is a decoration, not a design. Every box added later has to earn its place against a named bottleneck.

Power move. Draw two arrows for every stateful box, the read path and the write path, in different strokes. Most design bugs (replication lag, cache staleness, write through vs write behind) live in the difference between those two paths, and separating them on the board makes the bug visible before it's built.

Blind spot. The diagram shows structure, not behavior under stress. It cannot show you the 200ms of replication lag on that follower arrow, the retry storm when a box is slow, or the backlog growing in that queue. A clean diagram can describe a system that thrashes. Structure is necessary; it is not sufficient.

The access pattern lens, choosing the store.

What it is. The discipline of choosing a datastore from how the data is read and written, never from which database you happen to know. Relational earns its place when data has relationships, you need transactions, and queries are ad hoc; key value or document earns its place when the dominant access is a lookup by a known key at enormous scale. (See L03.)

How a staff engineer uses it. They refuse to let a product name a database before it names its dominant access pattern in one sentence. "Given a short code, return the long URL, billions of times" is a store decision made for you. The lens also drives the data model: you model around the query you run most, not the query that's easiest to imagine, and you write that dominant access pattern down so the model can be checked against it.

Power move. Force the dominant access pattern into a single sentence, subject, key, cardinality, frequency, and pin it above the data model. If a proposed store can't serve that one sentence in one hop, it's the wrong store, and the sentence tells you before you've written a schema.

Blind spot. The lens optimizes for the dominant pattern and quietly discounts the secondary ones. The store that's perfect for the billion times lookup may be miserable for the occasional analytics query, the admin's ad hoc filter, or tomorrow's feature. It answers "what fits today's hot path," not "what will hurt when the second access pattern arrives."

The latency & powers of two number table, the calibration.

What it is. The internalized rough magnitudes: memory reads in nanoseconds, an SSD in tens of microseconds, a same datacenter round trip in a fraction of a millisecond, a cross continent round trip in the low hundreds of milliseconds; and the powers of two that turn "a few billion rows at a hundred odd bytes" into a storage number without a calculator. Numbers described in prose here on purpose, memorize the magnitudes, not fake exact constants.

How a staff engineer uses it. As a lie detector for their own estimates and everyone else's. An estimate that lands a thousandfold off, storage in petabytes for a URL table, or a latency budget that assumes a cross region hop is free, gets caught in the moment because the magnitudes don't feel right. It also grounds the non functional targets: "under 100ms" means something specific about how many sequential network hops and disk seeks you can afford on the hot path.

Power move. Budget the hot path in round trips, not milliseconds. Count the sequential hops a request must make, client to edge, to app, to cache, on miss to DB, to a follower, and multiply by the honest per hop latency. If the count blows the target, you've found the thing to cache or collapse before you've tuned anything.

Blind spot. These are steady state, uncontended numbers. Under load, queueing dominates, a resource at 90% utilization has wait times that no per operation latency figure predicts (that's queueing theory capacity planning's whole subject). The table tells you the cost of one operation in a quiet system, not the cost of the millionth concurrent one.

The tradeoff ledger, the spine of the discipline.

What it is. A running commentary, spoken in the same breath as every scaling decision, of the form "this buys X by surrendering Y," where Y is always consistency, simplicity, or cost. It is the thread through all ten rungs and the single habit that separates a master from someone decorating a board with components.

How a staff engineer uses it. Reflexively, out loud, for the components they decline as rigorously as the ones they keep. Adding a cache? It buys read latency and backend relief by surrendering freshness, now say how stale is tolerable for this product. Adding read replicas? Buys read capacity by surrendering read your writes consistency. Sharding? Buys unbounded scale by surrendering easy cross node joins and transactions. The ledger is what lets a skeptical senior engineer trust that you are trading deliberately rather than pattern matching.

Power move. For every scaling component, also state the trigger and the revisit condition: what bottleneck justifies it now, and what change in the numbers would make you tear it out. "Cache because reads are 1000:1 and the mapping rarely changes; revisit if writes climb or the data needs to be read after write fresh." A decision with a trigger and an exit is an argument; one without is a decoration.

Blind spot. The ledger disciplines how you decide, not whether the number behind the decision is real. It will happily let you make a beautifully reasoned tradeoff on a fabricated estimate. It's downstream of honest estimation, garbage in, elegantly justified garbage out.

Choosing under pressure, which instrument first.
"Design me a system for X" (cold start, interview or doc). Requirements & non goals sheet first, then estimation, then the box and arrow diagram, in that order, always. Scope before size, size before structure. Reaching for a component before you've scoped and sized is the single most common and most expensive mistake (L02).
"Which database should we use?" The access pattern lens, before any product name is spoken. Make them state the dominant access pattern in one sentence; the store usually falls out of it. If two stores still tie, the tradeoff ledger breaks the tie.
"It's too slow / it won't scale." Estimation and the number table first, locate the actual bottleneck in the read:write mix and the hop budget before adding anything. Then the diagram's read path to see where the hot query lives. You do not add a cache because slowness is vaguely in the air; you add it at the specific box the numbers indict.
"Someone proposed a big architecture, is it right?" The tradeoff ledger, run as an audit. For every component on their diagram, ask what it buys and what it surrenders and what bottleneck triggered it. Components with no trigger are the ones to cut; the discipline is defending the simple design and refusing to over build.

Setup that pays rent, instrument before you need it.

The staff move is that none of this is invented at the whiteboard under pressure, it's practiced cold so it's available warm. The incident is not the time to develop number sense; the interview is not the time to first try narrating a tradeoff.
Memorize the magnitudes, not the trivia. Have the latency numbers and powers of two in muscle memory so estimation is fluent and interruption proof. You can't derive them mid sentence while also reasoning about fan out.
Keep a personal library of reference estimates. Rough QPS, storage, and read:write shapes for a handful of canonical products (a shortener, a feed, a chat, a ride matcher). New problems anchor against known ones far faster than they estimate from zero.
Rehearse the tradeoff sentence until it's automatic. "This buys by surrendering; I'd revisit if." When it's a reflex, it fires even when the rest of your attention is on a hard sub problem, and that reflex is what reads as seniority.
Pre draw the running design. Because this guide takes one product up the rungs, keep the current diagram warm between sessions so each new component lands on a design you can already trace end to end, not one you're re deriving.
Own the read and write paths as separate objects in your head. Most of the hard bugs (see./debug.md) live in their difference; keeping them distinct by default means you spot lag, staleness, and ordering problems as you draw, not after they ship.

See also.
Concepts ladder, the ten rungs these instruments serve.
Dictionary, every term used above, defined.
Debugging at staff level, what to do when the design (or the system it became) is going wrong.
Queueing theory & capacity planning, the math behind why utilization, not per op latency, decides your tail.
Staff level thinking, the judgment layer under "name the trade" and "refuse to over build."


Part 17. Dictionary.

System Design, From Requirements to Architecture, Dictionary.

Every term used across all ten rungs of this guide, defined in plain English, your quick reference when a word stops you cold.
Access pattern: The shape of the queries your application runs most, reads vs. writes, point lookups vs. range scans, single row vs. multi row fetches. Choosing the right store and index is almost entirely driven by knowing your dominant access pattern before you design anything else.
API contract: The explicit agreement between a caller and a service, what endpoints or methods exist, what inputs they accept, what outputs they return, and what errors they can produce. A stable API contract lets the two sides evolve independently as long as neither breaks the agreed shape.
Application server: The process that runs your business logic, it receives a parsed request, executes code (authentication, validation, computation, database calls), and produces a response. It is stateless by design in most modern architectures so that multiple copies can sit behind a load balancer without coordinating.
Asynchronous processing: Work that is handed off to another process or system and completed later, rather than blocking the caller until it finishes. A user submitting a video upload gets an immediate acknowledgment; the actual transcoding happens asynchronously in the background.
Assumption: A fact you are treating as true because you cannot verify it in the time available, for example, "I'm assuming peak traffic is ten times average." Good system design surfaces every assumption explicitly so reviewers can challenge the ones that matter most.
At least once: A delivery guarantee where the system ensures a message is delivered a minimum of one time but may deliver it more than once on retries. Consumers must handle duplicate delivery gracefully, typically via idempotency.
At most once: A delivery guarantee where the system fires a message once and never retries, the message may be lost but will never be duplicated. Appropriate only when occasional loss is acceptable and duplicates are worse than gaps.
Back of envelope estimation: A rough arithmetic exercise, done in minutes, not hours, that converts a vague prompt into order of magnitude numbers for QPS, storage, and bandwidth. The goal is to catch wrong by a thousand times mistakes before committing to a design.
Backlog: The queue of messages or tasks that have been produced but not yet consumed. A growing backlog signals that consumers are falling behind producers; left unchecked it causes memory pressure or unbounded lag.
B tree: The data structure most relational databases use for general purpose indexes. It organizes keys in sorted order across a balanced tree of fixed size pages, giving O(log n) lookup, O(log n) insert, and efficient range scans, at the cost of extra writes to maintain the tree structure on every mutation.
Bottleneck: The single component whose throughput limits the throughput of the whole system. Every system has one bottleneck at any given load; good scaling work identifies it, relieves it, and then finds the next one.
Cache: A fast, usually in memory store that holds a copy of recently or frequently accessed data so the original (slower) source does not need to be hit on every request. A cache trades memory and staleness risk for reduced latency and reduced load on the backing store.
Cache aside: A caching pattern where the application checks the cache first, and on a miss fetches from the database and populates the cache itself before returning the result. The application owns cache population logic; the cache and database are never directly coupled.
Cache hit: A cache lookup that finds the requested data already present and returns it without touching the backing store. A high hit rate is the primary measure of a cache's effectiveness.
Cache miss: A cache lookup that finds no entry for the requested key, forcing a fetch from the slower backing store. Misses drive latency spikes and extra database load.
Cache stampede: A failure mode where a popular cache entry expires and many concurrent requests all miss simultaneously, each racing to fetch from the database and repopulate. The sudden burst of backend requests can overwhelm the database; mitigated with probabilistic early expiration or a single flight lock.
CAP theorem: A theoretical result stating that a distributed system can guarantee at most two of three properties simultaneously: Consistency (every read sees the latest write), Availability (every request gets a non error response), and Partition tolerance (the system continues operating despite network partitions). In practice, partitions happen, so real systems choose between consistency and availability when a partition occurs.
Capacity planning: The discipline of estimating how much compute, storage, memory, and network a system needs to handle projected load, including headroom for peak spikes and growth, before you build or scale it.
Cardinality: The number of distinct values a column or field can take. A high cardinality column (e.g., user ID) is a good index candidate because it eliminates most rows per lookup. A low cardinality column (e.g., boolean flag) makes a poor standalone index because it still leaves large fractions of the table to scan.
CDN (content delivery network): A geographically distributed network of edge servers that cache and serve static or cacheable content close to end users. A CDN reduces round trip latency, offloads bandwidth from the origin server, and absorbs large traffic spikes for assets like images, videos, and JavaScript bundles.
Celebrity problem: A hot key scenario specific to partitioned or sharded systems where data about a very popular entity (a celebrity's posts, a viral item) all lands on one partition, overloading it while other partitions sit idle. Solved by special casing hot keys, for example, pre sharding a celebrity's fan out or adding a dedicated cache layer.
Client: The entity that initiates a request, a browser, mobile app, CLI tool, or another service. The client sends a request, waits for (or later polls for) a response, and uses the result to continue its work.
Collision: In the context of ID generation, two independently generated IDs turning out to be identical. Collisions in primary keys corrupt data; good ID schemes (UUIDs, Snowflake IDs, etc.) make collisions astronomically unlikely or impossible.
Concurrency: Multiple operations executing at overlapping times, either truly in parallel on multiple CPU cores or interleaved on a single core. Concurrency introduces races and ordering issues that must be controlled with locks, transactions, or idempotent design.
Consistent hashing: A partitioning scheme where both data keys and server nodes are placed on a conceptual ring. Each key is owned by the nearest node clockwise on the ring. When a node is added or removed, only the keys adjacent to that node move, minimizing the resharding cost compared to simple modulo hashing.
Cross shard query: A query that must touch more than one partition to assemble its result, for example, a join or aggregation across shards. Cross shard queries are slow, complex, and expensive; a good partition key choice minimizes how often they occur.
Daily active users (DAU): The number of distinct users who interact with the product on a given day. DAU is a foundational input for back of envelope estimates: multiply DAU by average actions per user to get a first pass QPS.
Database: A system designed to store, organize, and retrieve data durably. Databases enforce structure (schema or schemaless), support queries, and typically guarantee some form of durability so data survives crashes.
Deep dive: The portion of a system design session where you zoom in on the one or two hardest sub problems, the feed ranking algorithm, the matching engine, the deduplication pipeline, and show you understand the details that make it hard. A good deep dive demonstrates that you can move from high level boxes to implementation level tradeoffs.
Dedup key: A unique identifier attached to a message or operation that allows a consumer or server to recognize and discard a duplicate attempt. The dedup key is the concrete mechanism for achieving idempotency in at least once delivery systems.
Deduplication: The process of detecting and discarding duplicate messages, requests, or records. Deduplication is required whenever a system retries operations and the underlying action must not be applied twice.
Distributed transaction: A transaction that spans multiple databases or services, requiring all participants to either commit or roll back together. Distributed transactions are expensive and complex; most systems avoid them by designing data boundaries so that the critical atomic operation fits within a single service or partition.
Document store: A NoSQL database that stores data as self describing documents (typically JSON or BSON), each with its own flexible structure. Document stores are well suited for hierarchical or variable shape data and for access patterns that fetch an entire entity by ID in one round trip.
Edge: A server or point of presence located physically close to end users, in a CDN PoP, a carrier hotel, or a regional data center. Edge nodes serve cached content with minimal round trip time and absorb traffic before it reaches the origin.
Effectively once: Delivery semantics where a message produces its intended effect exactly once even if it is delivered more than once, achieved by combining at least once delivery with idempotent consumers rather than by preventing all duplicate deliveries at the infrastructure level.
Eviction: The process by which a cache removes entries to make room for new ones when it reaches capacity. Common eviction policies include LRU (least recently used), LFU (least frequently used), and random. The policy determines which entries are sacrificed when memory runs out.
Eventual consistency: A consistency model where replicas are not guaranteed to agree at every instant, but are guaranteed to converge to the same state if writes stop. Reads may return stale data; the system accepts that temporary divergence in exchange for higher availability and lower latency.
Failover: The process of automatically promoting a standby or replica to take over from a failed primary, so the system continues serving requests with minimal interruption. Failover time and data loss window (RPO) are the key parameters to design around.
Fan out on read: A feed delivery strategy where a user's timeline is assembled at read time by fetching posts from all followed accounts and merging them. Writes are cheap; reads are expensive because they fan out across many accounts on every request.
Fan out on write: A feed delivery strategy where a post is pushed to the timelines of all followers at write time. Reads are fast (a single timeline fetch); writes are expensive for accounts with many followers.
Full table scan: A query execution strategy that reads every row in a table to find the ones matching the predicate. Scans are O(n) in the number of rows and become unacceptably slow at scale; the existence of a scan in a hot query is usually a signal that an index is missing.
Functional requirement: A statement of what the system must do, a feature or behavior the product must support (e.g., "users can post a photo"). Functional requirements define the system's capabilities.
Geohash: A string encoding of a latitude/longitude pair that divides the globe into a hierarchical grid of cells. Nearby locations share a common prefix, so proximity queries become prefix lookups, making geohashes a simple way to index and search spatial data.
Geospatial index: An index designed to efficiently answer location based queries, "find all restaurants within 2 km of this point." Common implementations include geohashes, R trees, and quadtrees.
Hash index: An index that stores a hash of each key and maps it directly to the data location. Hash indexes give O(1) point lookups but cannot answer range queries because hashing destroys key order.
Hash partitioning: A sharding strategy that assigns each record to a partition by applying a hash function to the partition key. Hash partitioning distributes load evenly and avoids range based hot spots, but makes range queries that span many keys expensive.
High availability (HA): The property of a system that continues serving requests despite individual component failures, typically expressed as a target uptime percentage (e.g., 99.9%). HA is achieved through redundancy, replication, and automatic failover.
High level design: A diagram and brief narrative showing the major components of a system, services, stores, queues, CDN, load balancer, and how they connect, without yet diving into implementation details. A high level design is the skeleton you fill in during a deep dive.
Horizontal scaling: Adding more machines to a tier rather than making the existing machine bigger. Horizontal scaling suits stateless services well; it requires careful thought for stateful services because data must be partitioned or replicated across the new nodes.
Hot key: A cache or partition key that receives a disproportionately large share of traffic, causing a single node to become a bottleneck while others are underutilized. Hot keys arise naturally from skewed data (viral content, celebrity accounts) and require explicit handling.
Hot path: The sequence of operations that runs on every user facing request and therefore dominates latency. Optimizing the hot path, keeping it in memory, minimizing round trips, eliminating synchronous I/O, has the highest leverage on user experience.
Hot spot: A partition, shard, or node that receives far more load than its peers, typically because the partition key concentrates traffic. Hot spots are the signature failure mode of poor partitioning choices.
Hybrid fan out: A feed delivery strategy that uses fan out on write for ordinary users and fan out on read for celebrity or high follower accounts. The hybrid avoids the write amplification of fanning out to millions of followers while keeping reads fast for the typical case.
ID generation: The process of creating unique identifiers for new records. Requirements include uniqueness, some degree of ordering (for range queries and sorting), and scalability across distributed nodes without coordination overhead.
Idempotency: The property of an operation that produces the same result whether executed once or many times. Idempotent operations are safe to retry, which is essential in distributed systems where at least once delivery is the practical guarantee.
Index: A data structure maintained alongside a table or collection that lets the database locate rows matching a condition without reading the entire dataset. Indexes trade write overhead and storage for read speed.
Invalidation: The act of removing or marking stale a cache entry when the underlying data changes, so that subsequent reads fetch fresh data. Invalidation is the hardest problem in caching because it requires the cache to know about writes that may happen anywhere in the system.
Join: A relational operation that combines rows from two or more tables based on a matching condition. Joins are powerful but expensive at scale; heavily joined schemas often motivate denormalization or migration to a document store.
Key value store: A database that stores data as opaque values addressed by a unique key, with no built in structure beyond that key. Key value stores are extremely fast for point lookups and highly scalable, but they offer no query language beyond "get by key."
Latency: The time elapsed between a request being sent and a response being received. Latency is perceived directly by users and is a primary non functional target; it is distinct from throughput, which measures how many requests complete per unit time.
Latency numbers: A set of rough, order of magnitude benchmarks, L1 cache access, RAM access, SSD read, network round trip, disk seek, that every system designer should know intuitively. These numbers anchor back of envelope reasoning about what is fast and what is slow.
Leader/follower: See Primary/replica. A replication topology where one node (leader/primary) accepts all writes and propagates changes to one or more followers (replicas) that serve reads.
Leaderless replication: A replication topology with no designated primary; any replica can accept writes. Clients write to and read from multiple replicas using quorum rules (e.g., write to W nodes, read from R nodes where W + R total replicas) to achieve configurable consistency.
Least connections: A load balancing algorithm that routes each new request to the backend with the fewest active connections at that moment. It adapts better than round robin when request durations vary widely.
Log (message log): An append only, ordered sequence of records, the fundamental data structure underlying message queues and event streaming systems. The log retains messages for a configurable retention window so consumers can read from any offset, replay history, or catch up after downtime.
Logarithmic vs. linear: A comparison of algorithmic complexity. Logarithmic (O(log n)) operations, like B tree lookups, grow very slowly with data size. Linear (O(n)) operations, like full table scans, grow proportionally with data size and become impractical at millions or billions of rows.
LRU (least recently used): A cache eviction policy that removes the entry that was accessed least recently when the cache is full. LRU works well when recency is a good proxy for future usefulness, which is true for many workloads.
Matching: In the context of a ride hailing or marketplace system, the algorithm that pairs supply (drivers, sellers) with demand (riders, buyers) according to proximity, availability, and business rules. Matching is a canonical hard sub problem that typically requires a geospatial index and low latency state.
Message queue: A middleware component that decouples producers (which write messages) from consumers (which read and process them), allowing each to operate at its own pace. Message queues absorb traffic spikes, enable asynchronous processing, and provide a buffer for retry.
Monotonic reads: A consistency guarantee that ensures if a client reads a value, any subsequent read by the same client will return the same value or a newer one, it will never see an older version. Monotonic reads prevent confusing time travel effects for a single user session.
Multi leader replication: A replication topology where more than one node can accept writes. Multi leader setups improve write availability and can reduce write latency across data centers, but they introduce write conflicts that must be detected and resolved.
Network: The communication infrastructure, wires, switches, routers, protocols, over which clients, servers, and services send messages to each other. Network latency and bandwidth are physical constraints that every distributed system designer must account for.
Non functional requirement (NFR): A constraint on how the system performs rather than what it does, latency targets, availability SLAs, throughput floors, consistency guarantees, security requirements. NFRs drive architectural choices; ignoring them produces a system that technically works but fails in production.
Non goal: An explicit statement of what the system will not do or does not need to support. Non goals bound scope, prevent scope creep, and signal to reviewers that you made a deliberate choice rather than forgetting a feature.
NoSQL: A broad umbrella for databases that do not use the relational model and SQL as their primary interface. The category includes key value stores, document stores, wide column stores, and graph databases, each optimized for different access patterns.
Normalization: The process of organizing a relational schema to eliminate data redundancy by decomposing tables so that each fact is stored once. Normalized schemas reduce write anomalies and storage but require joins for reads; heavy read workloads often accept some denormalization.
Ordering: The guarantee about the sequence in which messages or events are delivered to a consumer. Strict global ordering is expensive; most systems provide per key or per partition ordering, which is sufficient for most use cases and much cheaper to achieve.
Origin: In a CDN architecture, the authoritative server that holds the canonical copy of content and is contacted by edge nodes on a cache miss. The origin should be shielded from direct end user traffic; the CDN takes the load.
Outbox pattern: A technique for reliably publishing events alongside a database write without a distributed transaction. The service writes both its business record and the event to publish into the same local database transaction (to an "outbox" table); a separate relay process reads the outbox and publishes to the message queue, guaranteeing at least once delivery.
Over engineering: Building more complexity, flexibility, or scale than the current problem requires. Over engineering wastes time, increases maintenance burden, and often produces systems that are harder to debug than simpler alternatives. Naming it explicitly in a design review signals architectural maturity.
PACELC: An extension of the CAP theorem that adds the latency consistency tradeoff for normal (non partition) operation: during a Partition, choose between Availability and Consistency; Else (normally), choose between Latency and Consistency. PACELC is a more complete framework for classifying real database tradeoffs.
Partition (network): A situation where a network failure splits a distributed system into two or more groups that cannot communicate with each other. Partitions are the P in CAP; any distributed system must decide what to do when a partition occurs.
Partition key: The field (or combination of fields) used to decide which shard or partition a record belongs to. The partition key is the single most consequential choice in a sharded design, it determines load distribution, query routing, and whether hot spots will form.
Partitioning: The act of dividing a dataset across multiple nodes or storage units so that each node holds a subset of the data. Partitioning is the mechanism that lets a system scale beyond what a single machine can store or serve.
Peak load: The highest traffic rate the system must handle, typically the worst case spike during a special event, daily rush hour, or viral moment. Capacity planning must provision for peak load, not just average load.
Powers of two: A mental shortcut for capacity planning: knowing that 2 10 ≈ 1 thousand, 2 20 ≈ 1 million, 2 30 ≈ 1 billion, and 2 40 ≈ 1 trillion makes byte and count arithmetic fast and intuitive during back of envelope estimation.
Primary key: A column or set of columns that uniquely identifies each row in a table. Most storage engines physically sort data by primary key, making primary key lookups fast; choosing a poor primary key (e.g., a random UUID in a write heavy table) can cause write hot spots.
Primary/replica: A replication topology where one node (the primary or leader) accepts writes and streams changes to one or more replicas (followers) that serve reads. The primary is the source of truth; replicas improve read throughput and provide standby capacity for failover.
Producer: A service or process that creates and publishes messages to a queue or log. The producer does not know or care which consumer will process the message or when.
QPS (queries per second): The rate at which a system receives requests. QPS is the primary unit for sizing compute capacity; a common back of envelope step is deriving peak QPS from DAU and average daily actions per user.
Quadtree: A spatial data structure that recursively subdivides a two dimensional space into four quadrants. Quadtrees are used for proximity queries, each level of the tree narrows the search area, and can adapt to data density by subdividing only populated cells.
Query planner: The component of a database engine that, given a SQL query, chooses the execution strategy, which indexes to use, which join algorithm to apply, in what order to access tables. Understanding the query planner helps you write queries and design schemas that produce efficient plans.
Range partitioning: A sharding strategy that assigns each record to a partition based on where its key falls within defined ranges (e.g., user IDs 1, 1 M go to shard 1, 1 M, 2 M to shard 2). Range partitioning supports range scans efficiently but is prone to hot spots if writes are skewed toward one range.
Rate limiting: Enforcing a maximum number of requests a client or user can make within a time window. Rate limiting protects services from abuse, prevents a single noisy neighbor from exhausting resources, and is a standard component of any public facing API.
Read:write ratio: The proportion of read requests to write requests in a workload. A heavily read skewed ratio (e.g., 100:1) favors caching and read replicas; a write heavy ratio pushes toward write optimized storage engines and careful index management.
Read through: A caching pattern where the cache itself is responsible for fetching from the backing store on a miss, transparently to the application. The application always reads from the cache; the cache handles population.
Read your writes: A consistency guarantee that ensures a client who just performed a write will see that write reflected in any subsequent read from that client. It prevents the jarring experience of submitting a post and then not seeing it in your own feed.
Rebalancing: The process of redistributing data across shards or nodes after adding or removing capacity. Rebalancing is necessary to restore even load distribution; the challenge is doing it without downtime or excessive data movement.
Redirect: An HTTP response (typically a 301 or 302 status code) that tells the client to fetch the resource from a different URL. URL shorteners work by storing a mapping from short code to long URL and responding to short URL requests with a redirect.
Relational database: A database that organizes data into tables of rows and columns, enforces relationships through foreign keys, and exposes a SQL query interface. Relational databases provide strong consistency, expressive queries, and joins, at the cost of schema rigidity and horizontal scalability constraints.
Replication: The act of maintaining copies of the same data on multiple nodes. Replication serves two purposes: read scalability (more nodes can serve reads) and fault tolerance (if one node fails, another still has the data).
Replication lag: The delay between a write being committed on the primary and that write becoming visible on a replica. Lag is caused by network delay and processing time; it means reads from replicas may return stale data.
Request: A message sent from a client to a server asking it to perform some action or return some data. A request carries a method, a target resource, optional headers, and an optional body.
Resharding: A more disruptive form of rebalancing where the number of shards changes, typically because the system has grown beyond its original capacity. Resharding requires remapping all keys to new shard assignments and migrating data, which is why the initial choice of partition strategy matters so much.
Response: The message a server sends back to a client after processing a request. A response carries a status code, headers, and an optional body with the requested data or error information.
Revisit condition: A pre agreed trigger that should prompt re evaluating a design decision, for example, "revisit sharding when writes exceed 50k QPS" or "revisit the fan out strategy when any account exceeds 10 M followers." Naming revisit conditions demonstrates that you understand the limits of your current design.
Round robin: A load balancing algorithm that distributes requests to backends in a fixed rotating sequence, giving each backend an equal share of requests. Round robin is simple and works well when requests are roughly equal in cost and backends are homogeneous.
Schema: The formal description of a dataset's structure, table names, column names, data types, constraints, and relationships. Relational databases enforce a schema at write time; document and key value stores may be schema on read or schemaless.
Scope: The bounded set of features, users, and behaviors the system is being designed to support. Defining scope early prevents the design from expanding indefinitely and lets you make concrete tradeoff decisions.
Secondary index: An index on a field other than the primary key, allowing efficient lookups by that field. Secondary indexes slow down writes (because the index must be updated on every mutation) and consume extra storage, but they are essential for queries on non primary key columns.
Server: A process or machine that listens for incoming requests, processes them, and returns responses. In distributed systems, "server" is context dependent, an application server handles business logic, a database server handles data persistence, and so on.
Session store: A fast, usually in memory store (often Redis) that holds user session data, authentication tokens, shopping cart contents, so that any application server in a stateless tier can serve any request from any user without local state.
Sharding: A synonym for horizontal partitioning, splitting a dataset across multiple database nodes so that each node owns a subset of the data. Sharding is the primary way to scale a database beyond the limits of a single machine.
Single point of failure (SPOF): A component whose failure causes the entire system to become unavailable. Identifying and eliminating SPOFs, by adding redundancy and automatic failover, is a core concern of high availability design.
Staleness: The degree to which cached or replicated data lags behind the authoritative source. Every caching or replication decision implicitly accepts some maximum staleness; making that acceptance explicit is a sign of design rigor.
Stateless: A service that holds no per request or per user state in local memory between requests. Stateless services can be scaled horizontally without coordination, any instance can handle any request, because all persistent state lives in a shared external store.
Storage estimate: A back of envelope calculation of how many bytes a system needs to store, derived from the number of entities, size per entity, retention period, and replication factor. Storage estimates reveal whether a system fits on one machine, a handful of servers, or requires a distributed store.
Storage overhead: The extra disk space consumed by an index, a replica, or a data structure above and beyond the raw data itself. Indexes always cost storage; the question is whether the query speed up is worth it.
Strong consistency: A consistency model where every read returns the most recently committed write, as if there were only one copy of the data. Strong consistency simplifies application logic but requires coordination across replicas, which adds latency and reduces availability.
Throughput: The number of requests or operations a system completes per unit of time. Throughput and latency are related but distinct: a system can have high throughput (many requests per second) while still having high latency (each request takes a long time) if requests are processed in parallel.
Timeline: In the context of a social feed, the ordered list of posts a user sees when they open the app. Timelines can be materialized (pre computed and stored) via fan out on write, or assembled on the fly via fan out on read.
Tradeoff: An explicit acknowledgment that gaining one property (e.g., consistency) costs another (e.g., availability or latency). Every design decision is a tradeoff; naming them, rather than pretending a choice is purely beneficial, is the hallmark of a senior engineer.
Transaction: A group of database operations that execute as an atomic unit, either all succeed and are committed, or all fail and are rolled back. Transactions enforce the ACID properties (Atomicity, Consistency, Isolation, Durability) that prevent partial updates from corrupting data.
TTL (time to live): A duration after which a cache entry, a DNS record, or a session token is automatically considered expired and eligible for eviction or refresh. TTL is the simplest form of cache invalidation, it bounds staleness without requiring the writer to notify the cache.
URL shortener: A service that maps a long URL to a short, human friendly code and responds to requests for the short code with an HTTP redirect to the long URL. URL shorteners are a classic introductory system design problem because they illustrate ID generation, key value storage, and redirect mechanics simply.
Vertical scaling: Making a single machine bigger, more CPU, more RAM, faster disks. Vertical scaling is simple (no code changes required) but has a hard ceiling at the largest available machine size and creates a single point of failure.
Write amplification: The phenomenon where a single logical write to a database triggers multiple physical writes, to the primary data file, to one or more indexes, to the write ahead log, and to replicas. Indexes and replication both increase write amplification; high write amplification workloads demand careful index pruning.
Write behind (write back): A caching pattern where the application writes to the cache and the cache asynchronously flushes to the backing store later. Write behind improves write latency but risks data loss if the cache node fails before flushing.
Write through: A caching pattern where every write goes to both the cache and the backing store synchronously before the write is acknowledged. Write through keeps the cache consistent with the store but adds write latency compared to writing only to the store.
