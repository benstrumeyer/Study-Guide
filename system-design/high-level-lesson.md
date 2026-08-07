# System Design — From Requirements to Architecture: The Full Ladder

This is a ten-level mini-course in system design, told through one running story: you take a single product — starting with a URL shortener, then a social feed, then a ride-hailing matcher — and grow it under real load, adding exactly the capability that load forces on you at each level. By the end you will be able to run a full whiteboard design session end to end — from scoping a vague prompt through every scaling move to narrating the finished design live under questioning; the 10-level map below is the itinerary.

One idea threads through every level and every tool you will pick up: **every "scale it" move buys throughput by surrendering consistency, simplicity, or cost — and your job is always to name which.** A cache buys latency by surrendering freshness. Replication buys read scale and survival by surrendering guaranteed up-to-dateness. Sharding buys unlimited size and write throughput by surrendering easy cross-record queries and transactions. A queue buys resilience and burst absorption by surrendering strict ordering and simplicity. Say the trade out loud, every time, and you will reason like a senior engineer instead of decorating a whiteboard with components you've seen elsewhere.

**How to use this lesson**: Read the levels in order — each one assumes the vocabulary and the running design from the levels below it. Treat the "Prove it" line at the end of each level as an actual exercise if you have time; even sketching it in a sentence or two cements the level before you move to the next. Use this file as the shared script for a spoken conversation — ask questions as you go, or ask to be quizzed level by level.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Draw the client / load balancer / app server / database skeleton and trace one request end to end without hand-waving. |
| 2 | Beginner | Pin down scope and non-goals, name the 2-3 driving non-functional requirements, and do back-of-envelope math for QPS, storage, and read:write ratio. |
| 3 | Novice | Choose a datastore from the dominant access pattern, not familiarity, and model the data around it. |
| 4 | Novice | Make the hot query fast with the one right index, and name what that index costs in writes and storage. |
| 5 | Intermediate | Place a cache correctly, pick the pattern, and name the staleness you're accepting in exchange for latency. |
| 6 | Intermediate | Add replication for read scale and survival, and place the system honestly on the strong-to-eventual consistency spectrum. |
| 7 | Advanced | Shard the data across machines when one can't hold it, choosing the partition key as the single most consequential decision in the design. |
| 8 | Advanced | Decouple async work with queues and front the system with a CDN, load balancer, and stateless app tier. |
| 9 | Expert | Compose every tool into one coherent design for a genuinely hard product, sequencing decisions and defending what you declined to add. |
| 10 | Master | Run the whole process as a repeatable, narrated discipline — driving the conversation and defending every tradeoff under scrutiny. |

---

## Level 1 — The Box-and-Arrow Mental Model

**Capability**: You can draw the canonical shape of a server-side product and trace a single request end to end without hand-waving, naming what each box does and what data crosses each arrow.

**Cluster**: client, server, application server, database, load balancer, request, response, network, latency, single point of failure, redirect, URL shortener.

**Teaching**

Think of a restaurant on a Saturday night. The customer (the **client**) has a desire and no idea how the kitchen works — they just want a plate of food. The front door and host stand act like a **load balancer**: every arrival gets routed to an open table without the customer needing to know which server is free. The kitchen is the **application server** — the place actual work happens: logic, decisions, transformation of raw ingredients into a dish. The pantry is the **database** — the long-term, authoritative store that the kitchen consults and updates but that never talks to the customer directly. Every path between stations — host stand to kitchen, kitchen to pantry — is the **network**, and every arrow on a system diagram carries measurable **latency**.

Four facts fall out of this picture, and they are the foundation of the guide. The kitchen doesn't store food permanently — it borrows from the pantry, uses it, and the pantry stays authoritative. The host stand doesn't cook — it routes; mixing that job with cooking creates chaos. If the pantry burns down, the whole restaurant stops serving even if the kitchen is fine — the pantry is a **single point of failure**. And you can add a second kitchen without rebuilding the front door or the pantry — you scale one box without touching the others.

Each box owns exactly one job. The **client** expresses intent and renders responses; it holds no business logic and no authoritative data, and it is adversarial and unreliable by default — it can send you anything, close mid-request, or run many copies of itself simultaneously. The **application server** runs your code — validating input, computing an answer, reading and writing data — but should be **stateless**: it holds nothing in local memory between requests so any copy of it can serve any request, which is what makes horizontal scaling possible later. The **database** is where data survives a crash; it answers "what is the current state of the world." The **load balancer** sits in front of your application tier, spreads requests across healthy instances, and lets you add or remove servers without touching a single client — it earns its place even with one server behind it, because it lets you add a second later without breaking anything.

The arrows are the network, and every arrow silently costs you three things: **latency** (the time for a byte to cross — a same-datacenter round trip might be a millisecond, a cross-continent one tens to hundreds of milliseconds, and latency never improves with more bandwidth, only with less distance or fewer hops), **bandwidth** (rarely the bottleneck for small JSON APIs, often the bottleneck for video or bulk data), and **failure** (any arrow can break at any time — a diagram that assumes every arrow always works is a diagram of a system that's never been in production).

Trace a **request** and its **response** end to end for the URL shortener's two operations. Shortening: client sends the long URL to the load balancer, which forwards it to an app server; the app server validates the URL, generates a short code, and issues a write to the database; the database durably stores the mapping and confirms; the app server returns the short URL through the load balancer back to the client. Following a short code: client requests the short path; the app server looks up the code with a database read; the database returns the long URL; the app server responds with an HTTP **redirect** (a 3xx status with a `Location` header) — the server never fetches the destination itself; the client fires a brand-new request to that address, outside the system's concern.

```mermaid
sequenceDiagram
    participant C as Client
    participant LB as Load balancer
    participant App as App server
    participant DB as Database
    C->>LB: GET /x7q2r
    LB->>App: forward to a healthy instance
    App->>DB: read long_url for short_code x7q2r
    DB-->>App: long URL
    App-->>LB: 3xx redirect with Location header
    LB-->>C: 3xx redirect
    Note over C: fires a new request to the destination — outside the system
```

**The redirect path in full: every hop is a network arrow with latency and a failure mode, and the response retraces them all.**

The reason you draw boxes at all is architectural: putting two things in the same box says they scale, fail, and deploy together; separate boxes say they can do all three independently. That's why splitting a monolith into an app tier and a data tier matters — you can scale the bottleneck without touching what isn't. Every system, however large, is boxes with jobs and arrows with costs — a big system is just more boxes and more careful management of what fails.

A five-step workflow to run every time: name the actors, name the core operations (two or three — for the shortener, "shorten" and "follow"), draw the minimal boxes (nothing you can't justify with a one-verb job description), draw arrows per operation, then walk one request aloud naming the work and data on every hop. If you can't say what crosses a given arrow, you don't understand the design yet.

Common traps: adding a box you can't explain with a crisp verb (a "cache" or "queue" you can't justify is decoration, not design); letting the load balancer creep into business logic (it routes and health-checks, never reasons about your domain); forgetting the database is a real machine across a real network (every DB call has latency and can fail); treating arrows as free (count them — each is a latency cost and a failure point); designing boxes before naming operations (operations dictate data flows, data flows dictate boxes); and omitting the response path (a response can get stuck just like a request can).

**Prove it**: Draw the single-server URL shortener as boxes and arrows, then write a numbered walkthrough of both operations — "shorten this URL" and "follow this short code" — naming, for each step, which box does the work and what data crosses each arrow.

---

## Level 2 — Requirements and the Back-of-Envelope

**Capability**: You can take a vague prompt, scope it into functional and non-functional requirements plus explicit non-goals, name the 2-3 non-functional targets that actually drive the design, and derive QPS, storage, and read:write ratio through defensible arithmetic.

**Cluster**: functional requirement, non-functional requirement (NFR), scope, non-goal, back-of-envelope estimation, daily active users (DAU), QPS, peak load, read:write ratio, storage estimate, powers of two, latency numbers, capacity planning, assumption.

**Teaching**

Designing before scoping is like a contractor pouring a foundation before measuring the lot or asking how many people will live in the house — you end up with a three-story mansion for a family of two on a forty-foot lot. The fix takes ten minutes and it's arithmetic on stated **assumptions**: count users, multiply by actions, divide by seconds, and you have order-of-magnitude numbers that every later architectural decision either responds to or ignores at its peril.

Start with the **functional requirements** — the verbs, what the system does: shorten a URL, redirect on visit, maybe return a click count. These are checkable by clicking a button. Then the **non-functional requirements (NFRs)** — the adjectives, how well it does it: latency, availability, durability, throughput, consistency. These are checkable only under load or by reasoning about architecture, and they must be quantified — "fast" is useless, "p99 redirect latency under 50ms" is designable. Of the dozens of possible NFRs, only **2-3 ever actually drive a design**. For the shortener: redirect latency (a two-second redirect breaks the experience), availability (a dead shortener breaks every link pointing at it), and read scalability (because, as the math below shows, reads dwarf writes). Strong consistency is notably *not* on that list — a shortened URL that takes two seconds to propagate is fine, and knowing that opens design options (eventual consistency, geo-replication) that would otherwise feel unsafe to reach for.

**Scope** and **non-goals** are half the deliverable, not an afterthought. Naming what's out — custom aliases, link expiry, analytics dashboards, malicious-URL detection, multi-region routing — licenses you to build a simple system without guilt, and signals a conscious choice rather than a forgotten feature.

The estimation chain, worked concretely: anchor to **DAU** with a stated source (100 million DAU, 0.1% create a link per day → 100,000 writes/day). Derive write **QPS** by dividing by seconds/day (round 86,400 to 100,000 for mental math: ~1 write/sec — trivially low). Establish the **read:write ratio** by estimating clicks per link (100,000 links × 100 clicks each = 10,000,000 redirects/day → 100:1 read:write). This single ratio shapes everything downstream: it's the reason you'll cache the read path (Level 5), replicate for read scale (Level 6), and pick a store built for point lookups (Level 3). Derive average and **peak load** (peak is typically 2-5x average — call it ~350 reads/sec here, still modest). Estimate **storage** from bytes-per-record times records times retention (a ~500-byte record × 100,000/day × 5 years ≈ 90 GB — trivially small, no distributed storage needed). Finally, **sanity-check the order of magnitude** — do these numbers feel plausible, or did an assumption produce something absurd?

> **Common misconception:** back-of-envelope numbers need to be accurate. They need to be *order-of-magnitude* right — the point is finding the regime (one machine or a hundred? gigabytes or petabytes?). A 2x error changes nothing downstream; a 1000x error changes everything, and only the latter is worth catching.

Two mental tools make this fast. **Powers of two**: 2^10≈1K, 2^20≈1M, 2^30≈1B, 2^40≈1T — lets you juggle bytes and counts without a calculator. **Latency numbers**: L1 cache in nanoseconds, RAM in tens-to-hundreds of nanoseconds, SSD reads in tens of microseconds, same-datacenter network round trip around half a millisecond, cross-continent tens to hundreds of milliseconds. These exist to catch designs wrong by a factor of a thousand — if answering one request needs a hundred sequential 1ms network calls, you've built a 100ms-minimum system before doing any real work.

Common traps: drawing architecture before writing a single number (no box gets drawn until a QPS or storage figure justifies it); optimizing an NFR nobody actually named (if you can't state the user consequence of getting it wrong, drop it); precision theater (arguing over 247 vs 312 bytes per record when your DAU assumption is off by 2x anyway); forgetting to derive the read:write ratio at all (this asymmetry is the primary driver behind caches, replicas, and CDNs — skip it and you under-invest in reads); letting scope creep in without written non-goals; and writing NFRs with no units ("the system should be fast" is not designable — "p99 under 50ms" is).

**Prove it**: Write a one-page requirements-and-estimates sheet for the URL shortener: in-scope operations, out-of-scope non-goals, the two or three driving non-functional targets, and a back-of-envelope calculation deriving writes/day, peak read QPS, the read:write ratio, and 5-year storage — each number with the assumption it rests on.

---

## Level 3 — Picking the Store and Modeling the Data

**Capability**: You choose a datastore on the merits of the access pattern, not familiarity, and you model a schema around the single dominant query.

**Cluster**: access pattern, relational database, key-value store, document store, NoSQL, schema, primary key, transaction, join, normalization, collision, ID generation.

**Teaching**

Picture two filing systems: a library card catalog with cross-referenced drawers for every subject, author, and keyword — powerful, but every new document costs painstaking upkeep — versus a theater coat check, where a numbered ticket takes you straight to the coat in three seconds flat, but you can only ever look things up by that one number. **Relational databases** are the card catalog; **key-value** and **document stores** are the coat check. The temptation is always to build the card catalog because it feels more capable — but capability you don't exercise is complexity you pay for daily.

**Relational** fits when three things are true: data has genuine relationships you need to traverse (a **join** lets you combine tables at query time to answer questions you didn't fully anticipate at schema design time); you need **transactions** — atomic all-or-nothing multi-write guarantees (a bank transfer is the textbook case, enforced via ACID); or your queries are varied and not fully known upfront (an admin dashboard that slices data differently depending on what's clicked). The cost: schema rigidity, join overhead at query time, and difficulty scaling writes horizontally without giving up transactional guarantees.

**Key-value** and **document** stores fit when there's high-volume lookup by a known key with no query planning overhead needed; a single stable access path (a session store is always looked up by session ID, never by anything else); and flexible or heterogeneous schema (different records can have genuinely different shapes without migration pain). The cost: any query beyond the primary key falls entirely on you — a secondary lookup structure, denormalization, or an accepted full scan.

The single most important habit at this level: before naming a technology, write one sentence — **"Given ___, retrieve ___."** That's your **access pattern**. For the shortener: "Given a short code, retrieve the long URL." Then check whether your proposed model answers that sentence in one direct lookup, with no join, no secondary scan, no in-app assembly. If yes, the model serves the pattern. If no, you're fighting it, and every request pays a compound cost. The dominant pattern is the one on the critical, high-volume, user-facing path — secondary patterns (admin queries, analytics) can tolerate slower paths.

```mermaid
flowchart TD
    A[Write the sentence: Given ___, retrieve ___] --> B{Genuine relationships to traverse,<br/>multi-write transactions,<br/>or varied unplanned queries?}
    B -- yes --> C[Relational<br/>cost: schema rigidity, join overhead,<br/>harder horizontal write scaling]
    B -- no --> D{Single stable access path<br/>by one known key?}
    D -- yes --> E[Key-value / document<br/>cost: every non-key query<br/>is your problem]
    D -- no --> F[Mixed needs: usually relational<br/>until a measured bottleneck<br/>says otherwise]
```

**The store falls out of the access-pattern sentence — and every branch's cost is named before a technology is.**

> **Common misconception:** "NoSQL scales, SQL doesn't." Relational databases scale enormously far with replicas and partitioning, and a key-value store still pays full price for every query that isn't by the key. The choice is access-pattern fit, not a scalability tier list.

For the shortener, the model is: `short_code` (the key, 6-8 chars, unique), `long_url` (the value), plus `owner_id`, `created_at`, `click_count`. As a relational table, `short_code` is the primary key and the hot query is a single indexed lookup, no joins. As a key-value store, the key is literally the short code and the value is a serialized blob. Either is defensible at this scale — the point is articulating the reasoning and naming what secondary queries you're trading away ("all links by user X" needs a secondary index if relational, a separate lookup structure if key-value).

The sub-problem hiding under every "just add an ID" step is **ID generation**, and it previews a theme that recurs for the rest of the guide: coordination vs. collision risk vs. predictability. A **global counter** guarantees uniqueness with zero **collision** risk but becomes a coordination bottleneck under concurrency (every write serializes through it — mitigated by pre-allocating ranges, at the cost of complexity and some wasted codes). Hashing the long URL needs no coordination but risks collisions on the hash prefix and reveals that the same input always produces the same output (sometimes a feature, sometimes a privacy leak). A random code needs a uniqueness check before insert — the standard production answer is to **pre-generate a pool of random codes in batches**, checked for uniqueness once at fill time rather than per-request, eliminating hot-path coordination entirely while keeping collision risk manageable.

Common traps: choosing the database you already know instead of the one the access pattern demands; modeling for the imagined query instead of the frequent one (indexing `created_at` because you picture running reports, while the actual hot query — lookup by short code — pays for a scan); over-normalizing a workload that's really just single-entity lookups; deferring ID generation until a concurrency question exposes the gap; and treating "NoSQL" as license to skip modeling — schema-less means the *database* doesn't enforce it, not that your application doesn't need one; your app code becomes the schema enforcer.

**Prove it**: Produce the data model for the URL shortener: the key/value or table design, the fields and types, the single dominant access pattern stated in one sentence, and a short comparison of two short-code generation strategies naming what each one trades (coordination cost vs collision risk vs guessability).

---

## Level 4 — Indexing: Making the Hot Query Fast

**Capability**: You identify the query a system runs constantly, make it fast with the one right index, and can state precisely what that index costs.

**Cluster**: index, full table scan, B-tree, hash index, logarithmic vs. linear, primary key, secondary index, cardinality, query planner, write amplification, storage overhead.

**Teaching**

Think of a 900-page textbook. Finding every mention of "consistent hashing" by reading page 1 through 900 is a **full table scan** — O(n), cost grows linearly with size. Flipping to the back-of-book index and jumping straight to the four listed pages is an **index** lookup. Someone did real work to build that index, and it takes up real pages. A database index is the same trade, done automatically: build a separate sorted structure (typically a **B-tree**) that maps key values to row locations, and every future lookup by that key jumps directly there instead of scanning everything.

Without an index, `WHERE short_code = 'x7q2r'` on a 10-million-row table means checking every row in the worst case: O(n), hundreds of milliseconds to seconds. With a B-tree index, the engine descends a balanced tree of depth roughly proportional to log(n) — around 4-5 node reads to find a match among 10 million rows, and only 5-6 among 100 million. That's **logarithmic vs. linear**: a 100x increase in data adds only ~7 extra comparisons with a B-tree, versus 100x more work with a scan. The practical effect: hundreds of milliseconds becomes single-digit milliseconds, often sub-millisecond in memory. A **hash index** gives O(1) average-case equality lookups but destroys key order, so it can't do range queries or sorting — which is why B-trees are the default for general-purpose indexes.

Every table's **primary key** is automatically indexed, and in most engines it's the *clustered* index — rows are physically stored in that order, so a primary-key lookup is as fast as it gets. A **secondary index** — anything beyond the primary key — is non-clustered: its leaves hold the key plus the primary key, so satisfying a query typically means two lookups (index, then table) unless the query only needs columns already present in the index itself (a *covering* index, which needs zero extra lookups).

No index is free. **Write amplification**: every insert/update/delete must update every index touching the changed columns — ten indexes means up to ten times the write work per row change. **Storage overhead**: an index occupies real disk (or RAM) proportional to row count and key size. An unused index is pure cost with zero benefit — a common, quietly expensive form of technical debt.

> **Common misconception:** more indexes make the database faster. Each index speeds only the queries that match it, and taxes *every* write to the table. An index nothing queries is a pure loss you keep paying on every insert.

The discipline: **index the dominant access pattern; decline the rest until they become dominant.** For the shortener, that's `short_code` — the redirect runs millions of times a day. An admin "recent links" query sorted by `created_at` running a few hundred times a day for admins only does *not* earn a permanent write-cost tax on every insert; you decline that index and revisit only if the dashboard becomes a high-QPS customer-facing feature. **Cardinality** — the number of distinct values a column holds — matters here too: a boolean or three-value enum rarely benefits from a standalone index, because following a million pointers to fetch half the table is slower than just scanning it; the **query planner** knows this and will ignore a low-cardinality index even if you build one.

Common traps: indexing everything reactively (treat each index as a resource allocation — name the query it serves, or schedule it for removal); indexing a low-cardinality column and being confused when the planner ignores it; forgetting indexes slow writes (know your read:write ratio first — the shortener's index is nearly free because writes are rare; the same index on a million-events-per-second ingestion table is a real problem); assuming the primary key index covers everything (it only accelerates lookups on that one column); never auditing for unused indexes (most engines track scan counts — check quarterly); and expecting an index to help a query that wraps the column in a function like `LOWER(email)` — a plain index on `email` cannot match that predicate; you need a functional index or a normalized stored form.

**Prove it**: Take the shortener's hot query and write the before/after: the slow full-scan version, the index that fixes it, a plain-English explanation of why the lookup goes from linear to logarithmic, and an honest statement of the index's cost in write latency and storage — plus one candidate index you'd decline to add and why.

---

## Level 5 — Caching: Buying Latency With Staleness

**Capability**: You place a cache correctly, choose the right pattern for the read/write mix, and can name precisely what staleness you've accepted in exchange for speed.

**Cluster**: cache, cache hit, cache miss, cache-aside, read-through, write-through, write-behind, TTL, eviction, LRU, invalidation, staleness, cache stampede, hot key.

**Teaching**

Picture a basement pantry (the database) that holds everything, and a countertop spice rack (the cache) holding the twelve spices used every single day. Reaching for cumin on the counter takes one second; jogging to the basement takes ten. The counter can go stale (you refill the jar but forget to update the label — an *invalidation* miss), it has limited space (an *eviction* problem), and if five cooks reach for the same empty jar at once, they all sprint to the basement simultaneously — a *stampede*.

Caching works because real traffic follows a power-law skew: a small fraction of keys absorb the overwhelming majority of reads (the ten viral links today account for half your redirect traffic). Because the **hot key** fraction is small, you don't need infinite memory — you need a cache sized to the hot working set. The latency payoff is dramatic: an in-process **cache hit** might take microseconds, a networked cache like Redis a single-digit millisecond, versus 5-20ms for a warm database read and tens-to-hundreds of milliseconds for a cold one.

Four placement patterns, each with a personality. **Cache-aside** (the default): the application checks the cache, falls back to the database on a **cache miss**, and populates the cache itself. Pragmatic and explicit — cold data never occupies memory — but the first request after an eviction or deploy pays full database cost, and many simultaneous misses can stampede the backend. **Read-through** moves population responsibility into the cache layer itself, so the app only ever talks to the cache — conceptually tidier, requires library/proxy support. **Write-through** writes synchronously to both cache and database on every write — freshest, but doubles write latency; use it when reads on recently-written data are frequent and you can't tolerate even the brief cache-aside staleness. **Write-behind** acknowledges the write once the cache is updated and flushes to the database asynchronously — lowest write latency and load, but risks losing data if the cache node crashes before flushing; appropriate for tolerant use cases like view counters, never for anything financial. For the shortener — heavily read-skewed, writes rare, mappings immutable — **cache-aside** is the natural default.

What to cache: hot, expensive-to-fetch, read-heavy data (a URL mapping, a user profile, a product page). What not to: write-heavy or consistency-critical data (account balances — one second of staleness can let a user overspend), user-specific low-traffic data (shopping carts — no hot-key skew to exploit), and write-only data (audit logs). Also watch granularity: caching a whole rendered page means any single field change invalidates the whole page; caching individual records means each write invalidates exactly one entry.

**Invalidation** is the hardest problem in caching, famously one of the two hard things in computer science. Two strategies dominate: **TTL** (time to live) — simplest, no coordination needed, but accepts staleness up to the TTL window; fine for immutable data, wrong for a bank balance. **Explicit invalidation on write** — the writer deletes (not updates — deleting avoids a race where an old value overwrites a fresh one) the affected cache entry so the next read repopulates from the authoritative source; the challenge at scale is that one write can fan out to many denormalized cache entries. Separately, the **cache stampede** (dog-pile / thundering herd) happens when a popular entry expires and many simultaneous requests all miss and race to the database at once; mitigations include TTL jitter (randomize expiry so entries don't all die together), probabilistic early refresh, or a lock on first population for extremely hot keys.

**Eviction** policies decide what gets removed when the cache is full. **LRU** (least recently used) evicts what hasn't been touched recently — works well for typical hot-key skew, the sensible default. LFU tracks access counts and rewards consistent popularity but is slower to adapt when traffic shifts. FIFO and random eviction exist but are rarely the right production choice (random performs surprisingly well precisely because hot-key skew makes cold victims statistically likely).

> **Common misconception:** a cache makes the system faster, full stop. A cache makes *hits* faster; every miss still pays full database cost plus a wasted cache check, and a cache with no database fallback isn't a cache — it's an unreliable source of truth whose restart is an outage.

The spine of this level: **staleness is the price of the ticket.** For an immutable URL mapping, staleness is essentially free — a cached value is always correct because the source never changes, so a TTL of a day or week costs nothing in user experience. For an account balance, even one second is dangerous — the right answer there is often to not cache write-decision-critical values at all. How stale is tolerable is a **product** decision, never a technology default — your job is to make that decision explicit and documented.

Common traps: caching write-heavy data where invalidation churn outpaces the hit rate; treating invalidation as an afterthought until users report ghost data; running a cache with no eviction policy or memory cap until the process swings into swap and collapses; ignoring stampede risk on your hottest keys; treating the cache as a source of truth with no database fallback (a cold cache should never be a production incident); and caching at the wrong granularity.

**Prove it**: Add a cache to the shortener's read path: pick the pattern (and justify it from the read/write mix), state what you cache and what you deliberately don't, choose a TTL and eviction policy, describe the invalidation story, and write the one-sentence tradeoff naming exactly what staleness you've accepted and why it's tolerable here.

---

## Level 6 — Replication and the Consistency Bill

**Capability**: You add replicas for read scale and survival, understand exactly what bill that incurs, and can place a system honestly on the strong-to-eventual consistency spectrum with a product-grounded defense.

**Cluster**: replication, leader/primary, follower/replica, multi-leader, leaderless, replication lag, read-your-writes, monotonic reads, strong consistency, eventual consistency, CAP theorem, PACELC, failover, high availability (HA).

**Teaching**

A head chef keeps the one master recipe binder; twelve line cooks each work from a photocopy so a hundred covers an hour can be served in parallel instead of one. When the chef edits the vinaigrette recipe, a runner has to physically carry the update to each station — until it arrives, a cook plating from an old copy serves the wrong dish. That gap is **replication lag**, and it's the bill you pay for **replication**'s two benefits: **read scale** (spread reads across many copies instead of one bottlenecked machine) and **survival/high availability** (a dead primary doesn't kill the system if a follower can be promoted).

Three topologies. **Leader-follower** (single primary): one machine accepts all writes and streams a replication log to followers, which serve reads. Simple, conflict-free by construction, the default for most relational and managed databases — the cost is that the leader is your write-throughput ceiling and needs a **failover** process when it dies. **Multi-leader**: two or more machines accept writes, typically for low-latency geo-distributed writes — the cost is write conflicts requiring resolution (last-write-wins by timestamp is lossy and vulnerable to clock skew; application-level merge is expensive; CRDTs work for specific mergeable data shapes). **Leaderless**: no designated writer — clients write to and read from a quorum of replicas (W + R > total replicas), trading coordination for raw availability; the client bears more logic.

**Replication lag** is normally milliseconds but can grow to seconds under load, cross-region replication, or a follower catching up after restart. The signature bug is the **read-your-writes** failure: a user posts, the write succeeds on the leader, but the next page load routes to a lagging follower — the post appears to vanish, and users post again (duplicates) or assume the app is broken. A related bug is a **monotonic reads** violation: two refreshes hit followers with different lag and data appears to move backward in time.

The fixes are targeted, not blunt. **Read-your-writes consistency**: route a user's reads to the leader (or a replica confirmed past their write's position) for a short window after they write. **Monotonic reads**: pin a session's reads to the same follower throughout, so time never appears to reverse even if the data is stale. **Synchronous replication for critical writes**: make specific writes wait for at least one follower's acknowledgment before returning success — appropriate for payment confirmations and password resets, at the cost of higher write latency. None of these require abandoning replicas wholesale — you pay the freshness bill only on the specific paths that need it.

The **CAP theorem**: when a network **partition** occurs, a distributed system must choose between Consistency (every read sees the latest write) and Availability (every request gets a non-error response) — it cannot guarantee both. The useful framing: it's a decision about behavior at partition time, not a static label you slap on a system once.

> **Common misconception:** CAP means "pick two of three." Partition tolerance isn't optional — real networks partition whether you like it or not. The only real choice is what you do *during* a partition: refuse some requests (consistency) or serve possibly-stale answers (availability). Most consumer products default to availability (a slightly stale feed is fine); most financial and medical systems default to consistency (wrong data is worse than no data). **PACELC** extends this to normal operation: even absent a partition, there's a standing latency-versus-consistency dial — guaranteeing every read reflects the latest write requires coordination (routing to the leader or a synchronous quorum), which costs latency; low latency requires accepting reads that might lag.

The **strong-to-eventual spectrum** is a product decision, not a database default. **Strong consistency** means every read reflects the most recent write, achieved via leader reads or synchronous quorums, at a latency cost. **Eventual consistency** means replicas converge if writes stop, but may diverge during active writes — cheapest in latency, weakest in guarantee. Between the poles sit named intermediate points — read-your-writes, monotonic reads, bounded staleness — each mapping to an observable user experience. Your job is to place each read path honestly on this spectrum and defend the placement from what the product can actually tolerate, not from what feels safest to claim.

Common traps: assuming followers are instantly current and getting bug reports that look like data loss (audit every read-after-write flow and apply targeted routing); adopting multi-leader without a real conflict-resolution plan; treating CAP as one-time trivia ("we chose AP") instead of a per-path operational decision that should be revisited when a partition actually happens; ignoring PACELC's normal-operation latency cost of "choosing consistency" (150ms leader round-trips add up); and promising strong consistency you can't operationally deliver under load, which degrades silently until an incident exposes it.

**Prove it**: Add replication to the running design: choose a topology and justify it, draw the write and read paths, describe a concrete user-visible bug that replication lag would cause and the specific fix you'd apply, and place the system on the strong-to-eventual consistency spectrum with a one-line defense rooted in the product's real tolerance.

---

## Level 7 — Partitioning, Sharding, and the Keys That Decide Everything

**Capability**: You split data across many machines once one node can no longer hold or serve it, treating the partition key as the single most consequential design decision, and you plan for hot keys and resharding from day one.

**Cluster**: partitioning, sharding, partition key, range partitioning, hash partitioning, consistent hashing, hot key, celebrity problem, cross-shard query, distributed transaction, rebalancing, resharding, hot spot.

**Teaching**

A fulfillment company outgrows its single warehouse and opens regional ones — Philadelphia for the Northeast, Dallas for the South, Phoenix for the West. Before a single pallet moves, they need one rule for which region holds which product: that rule is the **partition key**. Pick it carelessly — say, by product category when 70% of sales are electronics — and one warehouse overflows while another gathers dust. Pick it well and you get near-linear growth: add a warehouse, move a bounded slice, serve the same traffic across more hardware.

**Sharding** becomes necessary when vertical scaling and replication both run out of road: replication multiplies read capacity but every write still funnels through one leader, and a single leader eventually saturates (tens of thousands of writes/sec is a rough ceiling for a well-tuned relational leader); separately, a table can outgrow what fits comfortably in memory, degrading every lookup regardless of replica count. **Partitioning** splits the *data itself* across independent nodes so writes distribute and no single machine holds everything.

> **Common misconception:** replication and sharding solve the same problem. Replication puts a *full copy* on every node — read scale and survival. Sharding puts a *different slice* on each node — write scale and dataset size. Adding replicas does nothing for a write bottleneck or a table that no longer fits on one machine.

Every row lives on exactly one shard, chosen by the **partition key**, and that key controls four things at once: write distribution, read locality (queries filtering on the key hit one shard; queries that don't must scatter-gather across all of them), join/transaction feasibility (rows on different shards can't be joined or transacted atomically without extra machinery), and resharding cost.

**Range partitioning** divides the key space into contiguous ranges (user IDs 1-25M on shard A, etc.) — its virtue is efficient range scans, since a query for "everything in the last 24 hours" hits one shard. Its danger is **hot spots**: partitioning by timestamp means all *current* writes land on the shard holding "now," making it the system's bottleneck while shards holding old data sit idle. **Hash partitioning** applies a hash function to the key and distributes evenly regardless of key skew — but naive modulo hashing (`hash % N`) means changing the shard count reshuffles nearly every row, since `% 4` and `% 5` disagree almost everywhere. **Consistent hashing** solves that: arrange hash values on a ring, assign nodes to arcs, and adding or removing a node moves only the data on the adjacent arc — roughly 1/N of the dataset — at the cost of implementation complexity (virtual nodes are typically needed to smooth out uneven arc sizes).

Even a perfectly uniform hash doesn't save you from the **hot key / celebrity problem**: one entity (a viral post, a celebrity account) can receive so disproportionate a share of traffic that its shard becomes a bottleneck no matter how even the scheme looks on paper. Mitigations: **split the hot key** by appending a suffix and scattering its data across N sub-shards; **cache the hot partition** so most reads never reach the shard; **replicate the hot shard** specifically; or **detect and route** known hot keys through dedicated handling. Plan for this before you're paged — it is not premature optimization.

The bill sharding imposes: **cross-shard queries** (anything not filtered on the partition key becomes scatter-gather across every shard — a system with 16 shards running a 100 QPS scatter-gather query is really running 1600 internal queries); **cross-shard joins** (the database engine can't see across shards — you either join in application code or denormalize, and neither is free); and **distributed transactions** (a transaction spanning shards needs two-phase commit or a similar protocol — slow, brittle, and best avoided by designing data boundaries so atomic operations land on one shard; when unavoidable, sagas, the outbox pattern, or accepted eventual consistency are the usual escapes).

Resharding is not optional to plan for — you will eventually choose the wrong key or shard count. Principles: use more **logical shards** than physical nodes so growth means moving logical shards rather than recomputing every row's assignment; use a **double-write migration** (write to both old and new layouts while a background job migrates existing data, then cut over reads once verified) to avoid a maintenance window; monitor shard hotness continuously (write rate, read rate, storage, latency per shard) so drift is caught before it becomes an incident; and actually test the resharding runbook on staging before you need it live.

Common traps: choosing a key that looks uniform on the whiteboard but correlates with real usage, producing a hot shard within weeks; naive modulo hashing that forces a full data reshuffle on every growth event; ignoring celebrity keys until they cause an incident; assuming cross-shard joins will "just work" in production the way they did against a single dev database; having no resharding plan so resharding never actually happens even when everyone agrees it's overdue; and treating distributed transactions as a solved problem rather than a last resort.

**Prove it**: Design the shard scheme for the product as it grows: pick the partition key and strategy and justify the choice, identify the hot-key/celebrity risk and a concrete mitigation, name one query or transaction that sharding makes hard and how you'd cope, and sketch the resharding plan you'd run when a shard runs too hot.

---

## Level 8 — Decoupling With Queues, and the CDN/Load-Balancer Edge

**Capability**: You take non-essential work off the request path with a queue, understand exactly what delivery guarantee you're accepting and what it costs, and you build the front door — CDN, load balancer, and a genuinely stateless app tier.

**Cluster**: message queue, log, producer, consumer, asynchronous processing, at-most-once, at-least-once, effectively-once, idempotency, dedup key, outbox pattern, ordering, backlog, CDN, edge, origin, load balancer, round-robin, least-connections, stateless, session store, horizontal scaling.

**Teaching**

A busy restaurant kitchen doesn't have the waiter stand at the pass waiting for each dish before taking the next order — the waiter clips a ticket to the rail and walks away immediately; cooks pull tickets at whatever pace they can sustain. That rail is your **message queue**: it decouples the **producer** (the waiter) from the **consumer** (the cooks) so neither has to move at the other's speed. This buys **spike absorption** (ten thousand messages arriving in ten seconds get processed at a steady rate rather than overwhelming a downstream service instantly), **independent failure** (a crashed consumer just means messages wait; the producer never notices), and **independent scaling** (add consumers when the backlog grows, without touching producers). Work that doesn't need to finish before the user gets a response — sending an email, generating a thumbnail, fanning a post out to followers — is the textbook candidate for **asynchronous processing**. A **log** is a close cousin that retains messages for a retention window rather than deleting on acknowledgment, letting multiple independent consumer groups replay the same stream.

Every queue makes a promise about failure called a **delivery semantic**. **At-most-once**: sent once, never retried — acceptable only when loss is cheap (low-stakes telemetry). **At-least-once**: retained and retried until acknowledged, meaning a consumer *may* see the same message twice — the default choice for real work queues, and it shifts a burden onto you: the consumer must be **idempotent**. **Effectively-once**: infrastructure guarantees exactly one effect, typically via transactional coordination — expensive, not universally available, don't assume it.

> **Common misconception:** the queue will deliver each message exactly once. Real queues default to at-least-once: duplicates arrive on retries, redeploys, and consumer crashes. Idempotency isn't optional hardening — it's part of the design, or you ship duplicate charges and duplicate emails.

**Idempotency** means performing an operation once or many times produces the same result. Charging a card is not naturally idempotent; setting a status to "active" is. For non-idempotent operations, use a **dedup key** — a stable identifier the producer attaches, which the consumer checks before doing the work ("have I seen this ID? if yes, skip") — or the **outbox pattern**, where the producer writes both its business change and the to-be-published message into the *same database transaction*, and a separate relay process publishes from that outbox and marks it sent. The outbox eliminates the class of bugs where a state change happens without its corresponding message, or vice versa, because writing to two separate systems (DB and queue) in two separate steps is never truly atomic.

Two failure modes are new once you add a queue. **Ordering**: most queues only guarantee order within a partition, not globally — if event B must follow event A for the same entity, route both by that entity's ID to the same partition, and accept the tradeoff of reduced parallelism (a single consumer per partition for strict order). **Backlog** growth: when a consumer falls behind a producer, the backlog rises — monitor it continuously as a first-class health signal, because an unmonitored backlog can grow for hours before anyone notices work is silently getting later and later.

The **CDN** (content delivery network) caches content at geographically distributed **edge** nodes near users, so a request for a static asset never has to reach your **origin** server at all — cutting a ~100ms cross-continent round trip to ~5ms and slashing origin load (with a side benefit of DDoS absorption, since volumetric attacks hit the edge, not you). What belongs on a CDN: static assets, videos, and any response identical for all users. What does not: personalized content, session-specific data, write paths. The mechanism runs on cache-control headers — get them wrong and you either expose your origin to full load or leak one user's cached response to another.

A **load balancer** sits in front of your application tier and picks a server per request using a named policy: **round-robin** (simple, fair when requests cost about the same), **least-connections** (routes to whichever server has the fewest active connections — better when request durations vary widely), or hashing (routes by a stable attribute like client IP — used for sticky sessions, which is usually a symptom of a design flaw rather than something you want). Health checks let the load balancer silently route around dead servers and add them back on recovery, which is what makes **horizontal scaling** — adding more machines rather than a bigger one — actually work operationally.

The quiet prerequisite underneath all of this is **statelessness**: an application server that holds no per-request or per-user data in local memory. If a user's session lives in one server's memory, that user must always route back to that exact server (sticky sessions) — your horizontal scaling tier is an illusion. The fix is moving session data to a shared external **session store** (typically an in-memory store like Redis) so any server can serve any request, any server can crash without anyone noticing, and ten more servers thrown at a spike are immediately useful.

Common traps: at-least-once delivery paired with a non-idempotent consumer, producing duplicate charges or emails on every retry or deploy; an unmonitored backlog that silently balloons for hours; assuming ordering across partitions without paying the cost of routing by entity key; storing session state in server memory and then adding a second server behind a load balancer (this "works" locally and breaks mysteriously in staging); caching personalized content at the CDN (users see each other's data); and routing write paths through the CDN cache by accident.

**Prove it**: Extend the design with a queue and an edge tier: name one piece of work you'd move onto a queue and why, specify its delivery semantics and the idempotency/dedup scheme that makes at-least-once safe, then add a CDN (state what it serves) and a load balancer (name the policy), and explain how you made the application tier stateless so it can scale horizontally.

---

## Level 9 — Composing the Whole System Under Constraints

**Capability**: You assemble every prior tool into one coherent design for a genuinely hard product, sequencing decisions so each is justified by a specific bottleneck, and you defend what you declined to add as rigorously as what you kept.

**Cluster**: high-level design, fan-out-on-write, fan-out-on-read, hybrid fan-out, timeline, celebrity problem (fan-out context), geospatial index, geohash, quadtree, matching, concurrency, rate limiting, deduplication, bottleneck, capacity planning, hot path.

**Teaching**

An orchestra of accomplished players still produces noise without a conductor's score. That's the difference between advanced and expert system design: you already know every instrument from Levels 1-8; the expert skill is sequencing and restraint — adding each component only when a number demands it, and being equally rigorous about what you leave out.

The correct sequence: **(1) requirements and estimates before any component is named** — every component you add later must trace to a stated number ("I am adding this because [number] shows [bottleneck]"). **(2) data model and store selection before touching scale** — get the schema right for the dominant query first; a bad schema defeats any amount of caching layered on top later. **(3) define the hot path** — the sequence of operations for the single most frequent, most latency-sensitive action (feed: "open app, see populated feed in a few hundred ms"; ride-hailing: "request a ride, get matched in a few seconds") — and route everything orthogonal to it (analytics, notifications) through a queue so it can never block the hot path. **(4) add scale-out one move at a time, each justified by a named bottleneck** — every addition (cache, replica, shard) is a debt of complexity and failure modes; it must earn its place. **(5) deep-dive the signature sub-problem** — the one genuinely hard, non-generic piece. **(6) list and defend what you declined to add**, naming the bottleneck each declined component would address and the number showing you don't hit it yet.

```mermaid
graph TD
    U[Client] --> CDN[CDN edge: static and shared content]
    U --> LB[Load balancer]
    LB --> A[Stateless app tier]
    A --> CA[Cache: hot reads]
    CA -->|miss| P[(Primary DB)]
    A -->|writes| P
    P -->|replication| R[(Read replicas)]
    A -->|reads| R
    A -->|async work| Q[Queue]
    Q --> W[Workers: fan-out, email, thumbnails]
    P -.->|when one node can't hold it| S[(Shards by partition key)]
```

**The composed system: every box maps to a level of this ladder, and each earned its place from a named bottleneck — none is decoration.**

The **feed's fan-out decision** is the signature sub-problem for a social feed. **Fan-out-on-write** pushes a new post into every follower's pre-computed **timeline** immediately — reads are a single fast fetch, but a user with ten million followers turns one post into ten million writes (the **celebrity problem** in this context), multiplying both write load and storage. **Fan-out-on-read** stores the post once and assembles each user's feed at read time by querying everyone they follow — writes are cheap, but reads become expensive, especially for a user following thousands of accounts. Most real large-scale systems land on a **hybrid**: fan-out-on-write for ordinary accounts, fan-out-on-read (merged live at read time) for accounts above a follower-count threshold. This bounds write amplification while keeping the common case fast, at the cost of a small amount of read-time merge complexity and a celebrity classification tier. Whichever you choose, name the staleness the pre-computed path accepts and how deletions propagate.

**Ride-hailing's** signature sub-problem is geospatial matching under concurrency. A naive `(lat, lng)` bounding-box query doesn't scale because B-trees are one-dimensional. A **geohash** encodes coordinates into a string where nearby locations share a prefix, turning proximity search into a fast prefix lookup — you query the rider's cell plus its eight neighbors to catch boundary cases; the tradeoff is fixed cell size, meaning dense cities and sparse rural areas get the same granularity unless you subdivide hot cells. A **quadtree** recursively subdivides space so dense areas get small cells and sparse areas get large ones automatically, at the cost of being harder to update as drivers move and harder to partition across machines. Driver locations update every few seconds at high write throughput, and durability of any single ping doesn't matter (the next one arrives in seconds) — an in-memory store optimized for write throughput and read latency is the right choice.

The **matching** loop itself creates a **concurrency** problem: two riders can simultaneously see the same nearby driver as their top match. The standard fix is an optimistic **compare-and-swap** on the driver's status field ("set to `claimed` only if currently `available`") — no lock held during the search, conflict detected and resolved only at the claim write, with the loser retrying against the next candidate. Under heavy oversupply of riders relative to drivers, conflict rates rise and a lease-based soft reservation reduces retry churn at a small latency cost.

Both hard products additionally need **rate limiting** (protecting the system from a single client hammering it — token bucket or sliding window, enforced at the edge) and **deduplication** (a dedup key on timeline entries so a retried fan-out write doesn't show a post twice; a client-generated idempotency key on ride requests so a retried tap doesn't create two trips).

The discipline that separates expert from advanced is naming, with the same rigor as anything you add, the components you chose *not* to add: "I am not sharding the posts table today because my write QPS estimate is well within a single primary's capacity; if it grows past [threshold], I'd partition by user_id with consistent hashing." That sentence — bottleneck, number, revisit condition — is the whole discipline in one line.

Common traps: adding a component you can't justify with "[number] shows [bottleneck]"; fan-out-on-write with no celebrity exception, which lets one viral account saturate the write tier; geospatial matching with no concurrency control (or a lock so coarse it serializes every match attempt globally); skipping rate limiting because it feels uninteresting; local optimizations that fight globally (sharding a timeline store for write scale, then paying for it with an expensive cross-shard read-time merge that partially cancels the benefit); and treating declined components as an afterthought list rather than giving them the same bottleneck-and-number rigor as accepted ones.

**Prove it**: Produce a full high-level design for one hard product (feed or ride-hailing): the estimates, the data model, the hot path, and the scale-out tier — and deep-dive the signature sub-problem (fan-out strategy for the feed, geospatial matching for ride-hailing), naming the tradeoff it makes and explicitly listing two components you chose not to add and why the load doesn't justify them.

---

## Level 10 — The Whiteboard Method and Defending the Design

**Capability**: You run the entire design process as a repeatable, narrated discipline — driving the sequence yourself, stating tradeoffs as a reflex, adapting live to changed constraints, and defending every decision to a skeptical reviewer.

**Cluster**: whiteboard method, scope clarification, non-goals, API contract, high-level design, deep-dive, assumption, rejected alternatives, bottleneck, tradeoff, over-engineering, revisit condition, narration.

**Teaching**

Two architects get the same prompt. The first draws silently — boxes, a cache, a CDN — and freezes when someone asks "why consistent hashing here, and not Postgres?" The second doesn't draw yet: they ask what's in scope, do the arithmetic out loud, *then* put marker to board — and when the same question comes, the answer is already built into the story they told. The difference isn't knowledge; it's narration discipline: turning a private thought process into a shared, defensible map.

The method is a five-phase sequence you **drive**, not wait to be invited through. **Phase 1 — scope clarification and non-goals**: pin what's in scope, what's explicitly not, and the 2-3 non-functional requirements that will govern every later tradeoff; write the non-goals on the board and refer back to them when scope-creep questions arrive. **Phase 2 — estimates, spoken aloud**: the goal is finding the *regime* (one machine or a hundred? gigabytes or petabytes?), not precision — round aggressively, use powers of two, say the math as you do it. **Phase 3 — API contract**: two to four endpoints, their inputs and outputs, sketched before the internal design, so you and your listener agree on what the system does and every internal component can be traced back to a contract it serves. **Phase 4 — high-level design**: draw the coarse skeleton first (client, load balancer, app tier, primary store, cache if justified) and narrate one write path and one read path end to end before going deep on anything — skipping straight to the hard problem loses your audience. **Phase 5 — deep-dive**: pick the one or two components where the real engineering lives (fan-out for a feed, geospatial matching for ride-hailing) and explain not just the tool but why you reached for it, what alternative you rejected, and what it costs.

"Thinking out loud" specifically means narrating three things most people keep private. **Assumptions**: when you don't know a number, say so and state what you're assuming — a named assumption can be corrected; a hidden one becomes a silent bug in the design. **Rejected alternatives**: for every significant choice, name at least one thing you could have done instead and say why it loses here — this is the single biggest differentiator between a solid and an outstanding design session, because it proves the choice was deliberate. **Confidence levels**: say which parts you're certain of and which are guesses — false certainty everywhere is a junior mistake, and so is hedging everywhere; knowing which decisions are load-bearing versus revisable is the senior skill.

The **running cost commentary** is the guide's spine made into a live habit: every scaling move gets both sides stated as a reflex, in the same breath — "adding a Redis cache-aside layer buys sub-millisecond reads and cuts primary load ~90%, and costs us up to TTL-length staleness on link metadata, which is fine because destinations are immutable." That fifteen-second sentence builds trust because it ties the decision back to the specific access pattern and the non-functional requirements from Phase 1.

A strong reviewer will change a constraint mid-session — "now read-after-write consistency is required for everyone," or "scope just grew ten times." The discipline is to **return to Phase 1 aloud** and trace the impact through the architecture component by component: "that invalidates cache-aside as described, because a write followed by a stale-cache read breaks the guarantee — I'd either write-through on the rare mutation path, or route reads immediately after a write to the primary using a token." You're demonstrating live impact analysis, not memorized-design recall — the specific answer matters less than showing you can trace the chain.

Every design at a given scale has one **bottleneck** — the component that fails first. Naming it proactively, with a metric and a threshold, is the mark of production experience: "the database write path is what I'd watch — at current volume it's fine, but a tenfold viral spike would build replication lag, so I'd instrument lag from day one and have a write-sharding playbook ready if it sustains above five seconds during peak." That's a complete statement: component, metric, threshold, escalation plan.

The hardest judgment of all is knowing when the simple design is already correct and refusing to **over-engineer** it. A system doing five hundred QPS with a three-person team and a six-week deadline needs Postgres, a small cache, and two or three app servers behind a load balancer — not Kafka, not consistent hashing, not multi-region active-active. Explicitly declining a component you know how to build is as much a signal of mastery as correctly building one you need.

Common traps: letting a component appear on the board with no spoken reason (nothing goes up until you've said what it solves and what it costs); waiting to be prompted between phases instead of driving them yourself; over-building the simple case because you know the advanced tools and feel the pull to use them; freezing or hand-waving when a constraint changes mid-session instead of tracing the impact live; defending a choice by authority ("this is what Netflix uses") instead of by tradeoff rooted in your own estimates; and only naming the bottleneck when directly asked instead of volunteering it as a standard closing move.

**Prove it**: Run the full method end to end on a fresh prompt of your choice and capture it as a whiteboard dossier: the clarifying questions and non-goals, the estimates, the API sketch, the high-level diagram, the one deep-dive, and — threaded through every scaling decision — an explicit "this buys X by surrendering Y" line, closing with a short written defense you could deliver to a skeptical principal engineer including the one bottleneck you'd watch and the condition that would make you redesign.

---

## Glossary

**Access pattern**: The shape of the queries an application runs most — reads vs. writes, point lookups vs. range scans. Drives store and index choice before anything else.

**API contract**: The explicit agreement between caller and service — endpoints, inputs, outputs, errors — that lets both sides evolve independently.

**Application server**: The stateless process running business logic — auth, validation, computation, DB calls — behind a load balancer.

**Assumption**: A stated premise treated as true because it can't be verified in the time available; naming it lets others challenge it.

**Asynchronous processing**: Work handed off to complete later rather than blocking the caller, e.g. transcoding after an upload acknowledgment.

**At-least-once / at-most-once / effectively-once**: Delivery guarantees for a queue — respectively: may duplicate but never loses; may lose but never duplicates; guarantees exactly one effect (expensive, rare).

**Back-of-envelope estimation**: Rapid order-of-magnitude arithmetic converting a vague prompt into QPS, storage, and bandwidth figures, meant to catch thousand-x errors, not achieve precision.

**Backlog**: Messages produced but not yet consumed; sustained growth means consumers are falling behind producers.

**Bottleneck**: The single component whose throughput limits the whole system at a given load; relieving it reveals the next one.

**B-tree**: The balanced sorted-tree structure behind most general-purpose indexes; O(log n) lookup and range-scan support, at the cost of write overhead on every mutation.

**Cache / cache-aside / read-through / write-through / write-behind**: A fast copy of hot data in front of a slow store. Cache-aside: app checks cache, falls back to DB on miss, populates cache. Read-through: cache layer fetches on miss transparently. Write-through: every write hits cache and DB synchronously. Write-behind: writes ack immediately, DB flush happens async (risk: data loss on crash).

**Cache stampede**: Many simultaneous requests missing a just-expired popular key and hammering the database at once; mitigated with TTL jitter or single-flight locks.

**Cardinality**: Number of distinct values a column holds; high-cardinality columns make good index candidates, low-cardinality ones usually don't.

**CAP theorem**: During a network partition, a distributed system must choose Consistency or Availability, not both.

**CDN**: Geographically distributed edge servers caching static/cacheable content near users, reducing latency and origin load.

**Celebrity problem**: A hot-key scenario where one very popular entity overloads the shard or fan-out path holding its data.

**Client**: The party initiating a request — untrusted, unreliable, multi-instance by default.

**Collision**: Two independently generated IDs turning out identical; ID schemes must make this astronomically unlikely.

**Consistent hashing**: Ring-based partitioning where adding/removing a node moves only a bounded fraction (~1/N) of keys, unlike naive modulo hashing.

**Cross-shard query / distributed transaction**: A query or transaction needing data on more than one shard — slow, complex, best minimized by partition-key choice.

**Daily active users (DAU)**: Foundational input for load estimation — multiply by actions per user to get first-pass QPS.

**Dedup key / deduplication**: A stable identifier a consumer checks to recognize and skip a duplicate message, required for idempotency under at-least-once delivery.

**Eviction / LRU**: Removing cache entries to free space when full; LRU evicts the least-recently-used entry, the sensible default for hot-key-skewed workloads.

**Fan-out-on-write / fan-out-on-read / hybrid fan-out**: Feed delivery strategies — push at write time (fast reads, expensive celebrity writes); assemble at read time (cheap writes, expensive reads); or route by follower count to get both.

**Full table scan**: Reading every row to find matches — O(n), a sign an index is missing on the hot query.

**Functional / non-functional requirement**: What a system does (functional) vs. how well it does it — latency, availability, throughput (non-functional). Only 2-3 NFRs ever actually drive a design.

**Geohash / quadtree**: Spatial index structures — a string encoding where nearby points share a prefix (geohash), or a tree that recursively subdivides space by density (quadtree) — both used for proximity queries.

**High availability (HA) / failover**: Continuing to serve despite component failure, typically via redundancy and automatic promotion of a standby.

**Horizontal / vertical scaling**: Adding more machines (horizontal, suits stateless tiers) vs. making one machine bigger (vertical, simple but hits a ceiling and stays a single point of failure).

**Hot key / hot spot**: A key or shard receiving disproportionate traffic, becoming a bottleneck while peers idle.

**Idempotency**: An operation producing the same result whether run once or many times — required for safe retries under at-least-once delivery.

**Index / primary key / secondary index**: A sorted side structure speeding lookups. The primary key is automatically indexed and usually clustered (physical row order); a secondary index needs an extra lookup unless it's covering.

**Latency / latency numbers**: Time for one request to travel and return; a rough mental table (L1 cache, RAM, SSD, network round trip) that catches implausible designs early.

**Leader/follower, multi-leader, leaderless**: Replication topologies — single writer with read replicas; multiple writers needing conflict resolution; no designated writer, quorum-based.

**Load balancer / round-robin / least-connections**: Distributes requests across a stateless app-server pool using a named policy; enables horizontal scaling and automatic health-based routing.

**Message queue / log / producer / consumer**: A durable buffer decoupling producers from consumers in time and pace; a log additionally retains messages for replay by multiple consumer groups.

**Monotonic reads**: Guarantee that a client never sees older data on a later read than an earlier one within a session.

**NoSQL / key-value store / document store**: Non-relational stores optimized for lookup-by-key at scale, trading query flexibility for horizontal scalability and schema flexibility.

**Non-goal**: An explicit statement of what's out of scope, preventing creep and licensing simplifying assumptions.

**Ordering**: Guarantee about message sequence; usually only per-partition, not global, and requires routing by entity key to achieve.

**Outbox pattern**: Writing a business change and its to-be-published event in one DB transaction, with a separate relay publishing reliably — avoids dual-write inconsistency.

**PACELC**: Extends CAP — during a Partition choose Availability or Consistency; Else (normal operation) choose Latency or Consistency.

**Partition key / partitioning / sharding**: The field deciding which shard a row lives on — the single most consequential decision in a sharded system, controlling load distribution, routing, and resharding cost.

**QPS**: Requests per second — the primary sizing unit for compute capacity.

**Range / hash partitioning**: Contiguous key ranges per shard (good for scans, risks hot spots) vs. hashed keys per shard (even distribution, painful naive resharding).

**Rate limiting**: Capping requests per client per window to protect services from abuse or overload.

**Read:write ratio**: Proportion of reads to writes; a high ratio (common in consumer apps) drives caching and read-replica investment.

**Read-your-writes**: Guarantee that a user sees their own just-completed write on their next read.

**Rebalancing / resharding**: Redistributing data after adding/removing capacity; resharding is the more disruptive form, changing the topology itself.

**Redirect**: An HTTP 3xx response telling a client to fetch a different URL; the origin server's job ends once it returns the redirect.

**Replication / replication lag**: Copying data across machines for read scale and survival; lag is the delay before a follower reflects a leader's write.

**Revisit condition**: A pre-agreed threshold ("revisit sharding at 50k write QPS") that should trigger re-evaluating a decision.

**Scope**: The bounded set of features and behaviors a design targets.

**Session store / stateless**: A shared external store holding session data so application servers hold no per-user memory state, making them interchangeable behind a load balancer.

**Single point of failure (SPOF)**: A component whose failure takes down the whole system.

**Staleness**: The degree to which cached or replicated data lags the authoritative source; every cache or replication decision implicitly accepts some maximum.

**Storage estimate**: Bytes-per-entity times entity count times retention, used to size infrastructure.

**Strong consistency / eventual consistency**: Every read reflects the latest write (requires coordination, costs latency) vs. replicas converge only if writes stop (cheapest, weakest).

**Tradeoff**: The explicit acknowledgment that gaining one property costs another — the throughline of the entire guide: name what a scaling move buys and what it surrenders, every time.

**TTL**: A duration after which a cache entry (or similar) is considered stale and eligible for eviction or refresh — the simplest invalidation mechanism.

**Write amplification**: The multiplier on write cost from maintaining indexes and replicas — N indexes means up to N times the write work per row change.

---

## TL;DR

- Every scaling move buys throughput by surrendering consistency, simplicity, or cost — name which, out loud, every time.
- Boxes own one job each; arrows are a real network with latency and failure. Trace one request end to end before calling a design done. (L1)
- Scope and non-goals first, then arithmetic: DAU → QPS → read:write ratio → storage. Only 2-3 NFRs ever drive a design. (L2)
- Pick the store from "Given ___, retrieve ___" — never from familiarity. (L3)
- Index the dominant query only; every index taxes every write. Decline the rest until they become dominant. (L4)
- Cache-aside the hot read path; how much staleness is tolerable is a product decision, not a technology default. (L5)
- Replication buys read scale and survival; the bill is lag — fix read-your-writes on the specific paths that need it, not wholesale. (L6)
- Shard when one machine can't hold the data or the writes; the partition key controls distribution, locality, transactions, and resharding pain. (L7)
- Queues decouple pace: at-least-once delivery + idempotent consumers is the standard contract. CDN + load balancer + stateless app tier is the front door. (L8)
- Compose in order — requirements → model → hot path → scale-out → deep-dive — and defend what you declined to add with the same bottleneck-and-number rigor. (L9-10)

