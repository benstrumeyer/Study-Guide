# Rung 2 — Requirements and the Back-of-Envelope

> **Build the right house, not the biggest one**: Turn a fuzzy product prompt into a designable problem by scoping it, separating what the system does from how well it must do it, naming the 2–3 non-functional targets that actually drive every downstream decision, and deriving QPS, storage, and read:write ratio with math you can do out loud in under ten minutes.

**Tier:** Beginner  ·  **Lesson handle:** A one-page requirements-and-estimates sheet for a URL shortener — in-scope operations, explicit non-goals, the driving non-functional targets, and a worked calculation deriving writes/day, peak read QPS, read:write ratio, and 5-year storage, each number tied to its assumption.

---

## Intuition

Imagine a contractor who shows up to build a family home without ever measuring the lot or asking how many people will live there. They just start drawing — three stories because three stories looks impressive, a six-car garage because garages are useful, a chef's kitchen because who doesn't want a chef's kitchen. The foundation gets poured. The framing goes up. Six weeks in, the family arrives and the contractor learns: they have two kids, not eight. The lot is forty feet wide. Nobody cooks. The house is wrong in a dozen ways that are now load-bearing and expensive to undo.

This is exactly what happens when a system designer skips requirements and estimation and jumps straight to boxes and arrows. You pick microservices because microservices are modern. You add a distributed cache because caches are fast. You choose a globally replicated database because global feels right. None of those choices are grounded in anything. You have no idea whether you are building for a hundred users or a hundred million, whether reads outpace writes by two-to-one or ten-thousand-to-one, or whether the user cares more about the system never going down or responding in under fifty milliseconds.

The back-of-envelope estimate is the act of pacing the lot before you draw a single wall. It takes ten minutes. You count the people who will use the system, multiply by how often they do the core thing, divide by the seconds in a day, and you have a write rate. You multiply by the read:write ratio and you have a read rate. You multiply by the size of one object and you have a storage curve. Those three numbers — write QPS, read QPS, and storage at five years — are the lot dimensions. Every architectural decision that follows is either a response to those numbers or it is speculation dressed up as design.

The other half of this rung is requirements discipline. A design interview prompt — or a real product brief — almost always arrives as a vague sentence: "Design a URL shortener." That sentence contains almost no information. It does not say whether analytics matter, whether custom aliases are required, whether the system runs in one region or ten, whether it needs to handle ten thousand shortens per day or ten million. Your first job is not to design. Your first job is to ask the five or six questions that convert that sentence into a bounded, designable problem.

---

## What's actually happening

### Functional vs non-functional requirements

Every requirement a system has belongs to one of two buckets.

**Functional requirements** describe what the system does — the operations it exposes, the data it accepts, the outputs it produces. For a URL shortener: shorten a long URL into a short code, redirect a user who visits the short URL to the original long URL, optionally provide analytics on how many times a link was clicked. These are verbs. They describe behavior. If you built the system correctly, you can check each functional requirement by clicking a button or sending a request and watching what happens.

**Non-functional requirements** describe how well the system does it — the qualities it must exhibit while performing those operations. Latency (how fast?), availability (how often up?), durability (can data be lost?), consistency (do all users see the same thing?), throughput (how much load?), scalability (how does it hold up as load grows?). These are adjectives. You cannot check them by clicking a button once. You check them by running the system under load, measuring its behavior over time, or reasoning carefully about its architecture.

The distinction matters for one practical reason: functional requirements tell you what components to build; non-functional requirements tell you how to build them. You need a redirect endpoint because of a functional requirement. You need a cache in front of that redirect endpoint because of a non-functional requirement — specifically, because you estimated that redirect reads happen a hundred times more often than shortens and you need sub-ten-millisecond redirect latency. Strip out the non-functional requirement and the cache is just overhead.

One common mistake at this stage is writing non-functional requirements as vague aspirations: "the system should be fast," "the system should be highly available," "the system should scale." These are useless. "Fast" means nothing without a unit. "Highly available" means nothing without a number of nines. "Scale" means nothing without a target load. Good non-functional requirements are quantified: "redirect latency under fifty milliseconds at the ninety-ninth percentile," "system availability of 99.9% monthly," "sustain ten thousand redirect requests per second at peak." A number you can argue about is infinitely more useful than a word you cannot.

### Only 2–3 non-functional targets ever drive a design

This is one of the most practically important things to internalize at this rung, and most beginners skip it entirely. There are dozens of non-functional properties a system could be optimized for. Latency. Throughput. Availability. Durability. Consistency. Geographic distribution. Cost efficiency. Security. Compliance. You cannot optimize for all of them simultaneously — there are real tradeoffs between them — and you should not try, because most of them are not the bottleneck.

The exercise is to look at your functional requirements and your estimated load, and name the two or three non-functional properties that, if you got them wrong, would make the system fail its purpose. For a URL shortener, the answer is roughly: redirect latency (users clicking links expect instant navigation — a two-second redirect is a broken experience), availability (a dead URL shortener is worse than useless — it actively breaks links across the web), and read scalability (the estimation math, which you will do below, shows that reads will dwarf writes by an enormous ratio, so the read path is the bottleneck to optimize).

Notice what is not on that list for a URL shortener: strong consistency. If you shorten a URL and a user in a different data center cannot see it for two seconds, that is almost certainly fine. The system does not need to guarantee that every node sees every write instantly. Knowing this opens up architectural options — eventual consistency, geographic replication with async lag — that would be closed to you if you incorrectly treated consistency as a driving requirement.

Every non-functional requirement you add to your driving list is a cost. It narrows your design space. It makes the system more complex and more expensive. Name only the ones the product actually needs.

### Scope and non-goals as a first-class output

Non-goals are not an afterthought. They are half of what you are producing in this phase, and they are just as important as the goals. A non-goal is an explicit statement that a particular feature, behavior, or quality is out of scope for this design. Non-goals prevent scope creep during the design session. They give you permission to make simplifying assumptions. And they demonstrate to anyone reading your design — a teammate, an interviewer, a future maintainer — that you made a conscious choice, not an oversight.

For the URL shortener, sensible non-goals might include: full analytics dashboards, link expiry or scheduled deletion, user accounts and link management UIs, link preview cards, protection against malicious URLs, and multi-region geographic routing. None of these are impossible to add, but none of them are required to demonstrate that the core system works. By naming them as non-goals, you are free to design around a simple short-code-to-URL mapping without worrying about whether the schema accommodates a user ID foreign key or a scheduled deletion timestamp.

The discipline of writing non-goals forces you to have a conversation — with the interviewer, or with yourself — about where the boundary of the system actually sits. That conversation almost always reveals an assumption one party was making silently. Better to surface it at minute five than at minute forty.

### The estimation chain

Back-of-envelope estimation is arithmetic on assumptions. The assumptions are often wrong by a factor of two or three. That is fine. The goal is not precision — the goal is order-of-magnitude accuracy, enough to tell you whether you need one database or twenty, one server or a thousand, gigabytes of storage or petabytes.

The chain for almost every system looks like this:

**Step 1: Anchor to users and actions.**
Pick a number for daily active users. Be explicit about where it came from. "Assume ten million daily active users based on a mid-size consumer product" is a statement you can challenge. "Ten million" with no attribution is a number you cannot reason about.

For the URL shortener: assume one hundred million daily active users. Of those, a small fraction are creating short links — the rest are clicking them. Assume that one in a thousand users creates a new short link per day. That gives us one hundred thousand new links created per day.

**Step 2: Derive write rate.**
Writes per day divided by seconds per day gives writes per second (write QPS). There are 86,400 seconds in a day — a number worth memorizing. For mental math, round to 100,000 (10^5). So write QPS is roughly 100,000 / 100,000 = 1 write per second. That is a very low write rate. A single moderately sized server handles thousands of writes per second. This already tells you something: the write path for a URL shortener is trivially easy to scale.

**Step 3: Establish the read:write ratio.**
This is the ratio of redirect operations (reads) to shorten operations (writes). For a URL shortener, a reasonable assumption is that every short link gets clicked many times — perhaps an average of one hundred times over its lifetime, with many links accumulating clicks over days or weeks. If one hundred thousand links are created per day and each is clicked one hundred times on average, that is ten million redirect operations per day.

Read:write ratio = 10,000,000 / 100,000 = 100:1.

Reads dwarf writes by a factor of one hundred. This single fact shapes everything that follows. The read path — the redirect endpoint — needs to be fast and heavily optimized. The write path — the shorten endpoint — can afford to be slower and simpler. You will add a cache in front of redirect reads (rung 5). You will replicate your datastore to add read capacity (rung 6). You will choose your storage technology partly because of how this ratio interacts with access patterns (rung 3). All of that flows from this one number.

**Step 4: Derive read QPS, accounting for peak.**
10,000,000 reads per day / 100,000 seconds per day = 100 reads per second average. But average is not the number you design for. Traffic is not uniform. It spikes in the morning, drops overnight, spikes on viral events. A common rule of thumb: peak load is two to five times the daily average. Call it 500 reads per second at peak. Still a fairly modest number for a cache-backed service, but now the architecture needs to handle it.

**Step 5: Estimate storage.**
How big is one record? A short URL record needs: the short code (7 characters, roughly 7 bytes), the long URL (average maybe 200 bytes), a creation timestamp (8 bytes), and possibly a user identifier or click count (8 bytes each). Call it roughly 300 bytes per record, rounded generously to 500 bytes to account for database overhead, indexes, and metadata.

100,000 writes per day × 500 bytes = 50 megabytes per day.

Five years is roughly 1,800 days. 50 MB/day × 1,800 days = 90 gigabytes.

90 gigabytes of storage over five years. This fits on a single inexpensive disk, let alone a modern managed database. You are not going to need a distributed storage cluster for this data. That is a useful conclusion to reach before you start drawing architecture diagrams.

**Step 6: Sanity-check the order of magnitude.**
Look at your numbers and ask: does this feel right? One write per second, one hundred reads per second, ninety gigabytes over five years for a URL shortener used by a hundred million people daily. The write rate feels low — but it is, because only a tiny fraction of users are creating links. The storage feels small — but URLs are tiny objects and you are not storing click logs in this simplified model. The read:write ratio of 100:1 feels reasonable for a link-click workload. None of these numbers trigger a "something is off by a thousand" alarm, which is the main thing the sanity check is for.

### Powers of two and latency intuition

Two tools help you catch arithmetic errors and evaluate tradeoffs without a calculator.

**Powers of two** let you manipulate large numbers in your head. Memorize: 2^10 ≈ 1,000 (one kilobyte), 2^20 ≈ 1,000,000 (one megabyte), 2^30 ≈ 1,000,000,000 (one gigabyte), 2^40 ≈ one terabyte. Knowing these, you can estimate storage as: 10^5 records × 10^3 bytes = 10^8 bytes = 100 megabytes, just by keeping track of exponents. You do not need a calculator for this arithmetic. You need comfort moving between powers of ten and powers of two.

**Latency intuition** is a rough mental model of how long common operations take, calibrated to help you reason about bottlenecks. The exact numbers change with hardware generation, but the ratios between operations remain remarkably stable. L1 cache access is on the order of nanoseconds. Main memory access is tens to hundreds of nanoseconds. A solid-state disk read is tens of microseconds. A network round trip within a data center is roughly half a millisecond. A network round trip across continents is tens to hundreds of milliseconds. Disk seeks on spinning media are several milliseconds.

These numbers serve one purpose: they let you quickly evaluate whether a design is plausible. If your design requires a hundred sequential database reads to serve one user request, and each read takes a millisecond of network time, your median response time is a hundred milliseconds before you have done any computation. That might be fine for a batch job. It is probably not fine for an interactive product. If you missed that because you never thought about latency orders of magnitude, you will discover it the hard way.

The lesson: you do not need precision. You need enough intuition to catch 1,000x errors before they get built into the architecture.

---

## The workflow (copy this)

Follow these six steps in order. Do not skip to step six. Do not jump to drawing boxes until all six steps are done.

**Step 1: Clarify who, what, and why.**
Ask the questions that pin down the core use case. Who are the users? What are the primary actions they take? What is the product trying to accomplish? For a URL shortener, clarify: are we building for end consumers or developers? Are custom aliases required? Is click analytics a hard requirement or optional? Is this a global product or single-region? Is link expiry in scope? Do not assume. Ask. Write down the answers.

**Step 2: List the functional operations.**
Write out the operations the system must support, as plain verbs. Keep the list short — five or fewer operations for most systems at interview scope. For the URL shortener: (1) shorten a long URL into a unique short code, (2) redirect a user who visits a short URL to the original long URL, (3) optionally return basic click analytics per link. These are the boxes you will eventually build. Do not add operations that were not confirmed in step one.

**Step 3: Write explicit non-goals.**
Name at least three things the system will not do in this design. For the URL shortener: no user account management, no custom alias support, no link expiry, no geographic routing, no analytics dashboards, no malicious URL detection. Write them down. Defend them if challenged. These boundaries protect you from designing a system that is three times larger than what the problem requires.

**Step 4: Pick the 2–3 driving non-functional requirements.**
Look at your functional operations and your intuition about the product, and name the non-functional properties that would make the system fail if you got them wrong. For the URL shortener: (1) redirect latency — users expect instant navigation, so the read path must be fast; (2) availability — a broken redirect breaks the web pages pointing at these links; (3) read scalability — the read:write ratio will be large, so the read path must be built to scale independently. Write these down with rough targets: "redirect p99 under 50ms," "99.9% monthly availability," "sustain peak read QPS without degradation."

**Step 5: Estimate write QPS, read QPS, and storage out loud.**
Work through the chain from step 1 of the estimation section above. State your assumption at each step. "I am assuming 100 million DAU. I am assuming 0.1% create a link per day. That gives me 100,000 writes per day, or about 1 write per second." Then derive read QPS from the read:write ratio. Then derive storage from object size and write rate over five years. Write all numbers down with their derivation.

**Step 6: Sanity-check the order of magnitude.**
Read back your numbers. Do they feel right given your intuition about the product? Is write QPS suspiciously high or low? Is storage blowing up faster than expected? If a number surprises you, trace back through the chain and find the assumption that produced it. Either defend the assumption or revise it. Your numbers do not need to be accurate — they need to be defensible.

---

## Produce the artifact

Copy this template and fill it in for the URL shortener. This is your requirements-and-estimates sheet. One page. Every section required.

```
=== REQUIREMENTS & ESTIMATES: URL Shortener ===

--- CLARIFICATIONS ---
Q: Who are the primary users?
A: End consumers clicking links; a smaller population of creators shortening them.

Q: Is custom alias support required?
A: No — out of scope for this design.

Q: Is click analytics required?
A: Basic per-link click counts only; dashboards are out of scope.

Q: Is link expiry required?
A: No — out of scope for this design.

Q: Single-region or multi-region?
A: Single-region for now.

--- FUNCTIONAL REQUIREMENTS ---
1. Shorten a long URL into a unique short code.
2. Redirect a visitor of a short URL to the original long URL.
3. Return total click count for a given short code (basic analytics).

--- NON-GOALS (explicit out of scope) ---
- Custom aliases
- Link expiry / scheduled deletion
- User accounts and link management UI
- Analytics dashboards / breakdown by referrer or geography
- Malicious URL detection or content moderation
- Multi-region geographic routing

--- DRIVING NON-FUNCTIONAL REQUIREMENTS ---
1. Redirect latency: p99 under 50 ms (users expect instant navigation)
2. Availability: 99.9% monthly uptime (dead redirects break the web)
3. Read scalability: sustain peak read load without degradation

--- ESTIMATES ---

Assumptions:
- Daily active users (DAU): 100 million
- Fraction creating a new link per day: 0.1% (1 in 1,000 users)
- Average clicks per link over its lifetime: ~100

Writes per day:
  100,000,000 DAU × 0.001 = 100,000 new links/day

Write QPS:
  100,000 writes/day ÷ 86,400 sec/day ≈ 1 write/sec
  (rounds to ~1–2 writes/sec; trivially low)

Read:write ratio:
  100,000 links × 100 clicks/link = 10,000,000 redirects/day
  10,000,000 ÷ 100,000 = 100 reads per write  →  100:1

Read QPS (average):
  10,000,000 reads/day ÷ 86,400 sec/day ≈ 115 reads/sec

Peak read QPS (3× average):
  ~350 reads/sec  (cache makes this very manageable)

Storage per record:
  short code:   7 bytes
  long URL:     ~200 bytes (average)
  created_at:   8 bytes
  metadata:     ~35 bytes
  ──────────────────────
  total:        ~250 bytes; round up to 500 bytes w/ overhead + index

Storage per day:
  100,000 writes × 500 bytes = 50 MB/day

Storage at 5 years:
  50 MB/day × 365 × 5 = ~91 GB
  → Fits easily on a single managed database; no distributed storage needed.

--- ORDER-OF-MAGNITUDE SANITY CHECK ---
- Write QPS of ~1/sec: low but correct — only 0.1% of users create links.
- Read QPS of ~350/sec peak: modest; a well-placed cache reduces DB hits to near zero.
- 91 GB over 5 years: tiny; a $50/month managed database instance handles this.
- Read:write ratio of 100:1: confirms cache is the critical optimization on the read path.
```

---

## Pitfalls

**Pitfall 1: Designing before estimating.**
The tell: you have drawn components — a distributed cache cluster, a horizontally sharded database, a message queue — before writing down a single number. The components have no load figure behind them. You are building a three-story house without measuring the lot.
Fix: establish a rule for yourself — no architecture box gets drawn until you have a QPS figure and a storage figure that justify it. Every component should be a response to a specific number.

**Pitfall 2: Optimizing a non-functional requirement nobody named.**
The tell: you are spending ten minutes on strong consistency guarantees, or cross-region replication, or sub-millisecond latency — and when you trace back, nobody established these as driving requirements. You are solving a problem the product does not have.
Fix: after step 4 of the workflow, read your driving NFR list out loud and ask: "Is this actually required, or did I add it because I find it interesting?" If you cannot point to a consequence for the user if you got it wrong, drop it from the driving list.

**Pitfall 3: Precision theater instead of order-of-magnitude reasoning.**
The tell: you are computing 86,400 exactly rather than rounding to 100,000. You are arguing over whether storage per record is 247 bytes or 312 bytes. You are spending effort on decimal places in a domain where your user assumption is probably off by a factor of two anyway.
Fix: work in round numbers and powers of ten. The goal is to know whether you need gigabytes or terabytes, one server or fifty. Precision in the estimate implies a certainty in the assumptions that does not exist. Round aggressively. Move on.

**Pitfall 4: Forgetting the read:write ratio.**
The tell: your estimates include write QPS and storage, but you never derived read QPS or the ratio between them. Your architecture treats reads and writes as roughly equivalent workloads.
Fix: always derive the read:write ratio explicitly, even if it seems obvious. For most consumer-facing systems, reads substantially outnumber writes — sometimes by one hundred to one or more. This asymmetry is the primary architectural driver for caches, read replicas, and CDNs. If you skip it, you will under-invest in the read path and over-engineer the write path.

**Pitfall 5: Omitting non-goals, letting scope creep in.**
The tell: forty-five minutes into a design session, you are being asked about analytics dashboards, link expiry, custom domains, and user account systems — none of which were part of your original design — and you do not have a principled reason to decline.
Fix: write non-goals down at the start, get agreement on them from the interviewer or teammate, and reference them when scope-expanding questions come in. "That is out of scope per our non-goals — happy to discuss it briefly and then table it" is a complete and defensible answer.

**Pitfall 6: Vague non-functional requirements.**
The tell: your NFR list says "the system should be fast" and "the system should be available." Neither statement has a number. You cannot design against it or evaluate whether your design meets it.
Fix: attach a unit and a threshold to every non-functional requirement you keep. "Fast" becomes "p99 redirect latency under 50 ms." "Available" becomes "99.9% monthly uptime, meaning under 45 minutes of downtime per month." These constraints are now testable. They also force you to make conscious tradeoffs — 99.9% availability has very different architectural implications from 99.999%.

---

## Terms used

- **Functional requirement**: A statement of what the system does — the operations, inputs, and outputs it supports. Checked by exercising the system and observing behavior.

- **Non-functional requirement**: A statement of how well the system performs — latency, availability, throughput, durability, consistency. Checked by measuring the system under realistic conditions.

- **Scope**: The set of features and behaviors included in a design. What the system will do.

- **Non-goal**: An explicit statement that a particular feature or behavior is out of scope for this design. Prevents scope creep and licenses simplifying assumptions.

- **QPS (queries per second)**: A rate of requests arriving at a system, measured in operations per second. "Write QPS" refers to operations that mutate state; "read QPS" refers to operations that retrieve state.

- **Throughput**: The amount of work a system completes per unit of time. Related to QPS but broader — can be measured in requests per second, bytes per second, or operations per second depending on context.

- **Read:write ratio**: The ratio of read operations to write operations over a given time window. A ratio of 100:1 means one hundred reads arrive for every one write. High ratios heavily favor optimizing the read path.

- **Daily active users (DAU)**: The number of distinct users who interact with a product at least once in a given day. A foundational assumption for load estimation.

- **Peak load**: The highest rate of requests a system receives over a measurement window — typically several times higher than the daily average. The number you size infrastructure to survive.

- **Back-of-envelope estimation**: A rapid, rough calculation using round numbers and order-of-magnitude reasoning to derive key load and storage figures. The goal is not accuracy; it is catching 10x and 1000x errors before they get built in.

- **Storage estimate**: A calculation of how much persistent storage the system will consume over a time horizon, derived from write rate, object size, and elapsed time.

- **Powers of two**: A shorthand for orders of magnitude used in computing: 2^10 ≈ 1,000; 2^20 ≈ 1,000,000; 2^30 ≈ 1,000,000,000. Useful for converting between bytes, kilobytes, megabytes, and gigabytes in mental arithmetic.

- **Latency numbers**: A rough mental table of how long common operations take — L1 cache access, memory access, SSD read, network round trip within a data center, network round trip across continents. Useful for evaluating whether a design's response-time profile is plausible.

- **Capacity planning**: The practice of estimating the compute, storage, and network resources a system will require at a given load, used to choose infrastructure before building.

- **Assumption**: A stated premise underlying an estimate or design decision. Assumptions should be made explicit so they can be challenged and revised.

---

## Going deeper

**Read:**
- Jeff Dean's "Numbers Every Engineer Should Know" is the canonical reference for latency intuition. The exact figures update with hardware generations, but the ratios between operations remain stable and are the part worth internalizing.
- The "Capacity Planning" chapters in any large-scale system design reference cover the estimation chain in greater depth, including how to account for replication overhead, compaction, and storage efficiency factors.

**Practice:**
- Run the same estimation chain on a social media feed. Assume 500 million DAU; assume the average user scrolls through twenty posts per session and posts once per week. Derive write QPS, read QPS, read:write ratio, and five-year storage for posts. Notice how the read:write ratio changes compared to the URL shortener.
- Run it again for a real-time chat application. Assume 100 million DAU; assume the average user sends ten messages per day and reads two hundred. Derive the same three numbers. Now notice how different the storage situation looks when messages are small but the write rate is ten times higher than the URL shortener.
- For each practice problem, force yourself to write explicit non-goals before estimating. Name the two or three driving NFRs. Then look at your numbers and ask: do the numbers change which NFRs are actually driving?

**Bridge to rung 3 — Picking the store and modeling the data:**
The numbers you derived in this lesson are not just interesting facts. They are the criteria for the next decision. You just learned that the URL shortener has: a write rate of one per second (very low), a read rate of a hundred to three hundred per second (moderate), a read:write ratio of 100:1 (reads dominate), and a total dataset that fits comfortably in memory on a modern machine. At rung 3, you will take those figures and ask: given this access pattern — almost always "look up a URL by its short code," never "join across multiple records," never "aggregate across the full dataset" — what storage model fits best? The answer flows directly from the numbers. A key-value or document store matches the access pattern. A relational database would work but is carrying complexity the problem does not need. You could not have that conversation without the estimates. The estimates are the input. The store choice is the output.

That is the chain. Clarify the scope. Derive the numbers. Let the numbers drive the decisions. Every rung from here is a more precise version of that same loop.
