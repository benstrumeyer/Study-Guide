# Rung 2 — Requirements and the Back-of-Envelope

> **Build the right house, not the biggest one**: Turn a fuzzy product prompt into a designable problem by scoping it, separating what the system does from how well it must do it, naming the 2–3 non-functional targets that actually drive every downstream decision, and deriving QPS, storage, and read:write ratio with math you can do out loud in under ten minutes.

**Tier:** Beginner  ·  **Lesson handle:** A one-page requirements-and-estimates sheet for a URL shortener — in-scope operations, explicit non-goals, the driving non-functional targets, and a worked calculation deriving writes/day, peak read QPS, read:write ratio, and 5-year storage, each number tied to its assumption.

---

## Intuition

Imagine a contractor who builds a family home without measuring the lot or asking how many people will live there. Three stories because three stories looks impressive, a six-car garage because garages are useful. Six weeks in, the family arrives: two kids, not eight; a forty-foot lot; nobody cooks. The house is wrong in a dozen ways that are now load-bearing and expensive to undo.

This is exactly what happens when a system designer skips requirements and estimation and jumps straight to boxes and arrows. Microservices because microservices are modern. A distributed cache because caches are fast. A globally replicated database because global feels right. None of it grounded in anything — you have no idea whether you are building for a hundred users or a hundred million, whether reads outpace writes by two-to-one or ten-thousand-to-one, or whether the user cares more about uptime or fifty-millisecond responses.

The back-of-envelope estimate is pacing the lot before you draw a single wall. It takes ten minutes. Count the users, multiply by how often they do the core thing, divide by seconds in a day: write rate. Multiply by the read:write ratio: read rate. Multiply by object size: storage curve. Those three numbers — write QPS, read QPS, and storage at five years — are the lot dimensions. Every architectural decision that follows is either a response to those numbers or it is speculation dressed up as design.

The other half of this rung is requirements discipline. A design prompt almost always arrives as a vague sentence: "Design a URL shortener." That sentence contains almost no information — nothing about analytics, custom aliases, regions, or whether it must handle ten thousand shortens per day or ten million. Your first job is not to design. Your first job is to ask the five or six questions that convert that sentence into a bounded, designable problem.

---

## What's actually happening

### Functional vs non-functional requirements

Every requirement belongs to one of two buckets.

**Functional requirements** describe what the system does — the operations it exposes, the data it accepts, the outputs it produces. For a URL shortener: shorten a long URL into a short code, redirect a visitor to the original URL, optionally report click counts. These are verbs. You verify them by sending a request and watching what happens.

**Non-functional requirements** describe how well it does it — latency (how fast?), availability (how often up?), durability (can data be lost?), consistency (do all users see the same thing?), throughput (how much load?), scalability (how does it hold up as load grows?). These are adjectives. You cannot check them with one click; you check them by measuring under load or reasoning about the architecture.

The distinction matters for one practical reason: functional requirements tell you what components to build; non-functional requirements tell you how to build them. You need a redirect endpoint because of a functional requirement. You need a cache in front of it because of a non-functional one — you estimated reads happen a hundred times more often than writes and you need sub-ten-millisecond redirects. Strip out the non-functional requirement and the cache is just overhead.

Never write non-functional requirements as vague aspirations. "Fast" means nothing without a unit; "highly available" means nothing without a number of nines. Good NFRs are quantified: "redirect latency under fifty milliseconds at the ninety-ninth percentile," "99.9% monthly availability," "sustain ten thousand redirect requests per second at peak." A number you can argue about is infinitely more useful than a word you cannot.

### Only 2–3 non-functional targets ever drive a design

Most beginners skip this entirely. There are dozens of non-functional properties a system could optimize for — latency, throughput, availability, durability, consistency, geographic distribution, cost, security, compliance. You cannot optimize for all of them simultaneously (there are real tradeoffs between them), and you should not try, because most of them are not the bottleneck.

The exercise: look at your functional requirements and estimated load, and name the two or three properties that, if you got them wrong, would make the system fail its purpose. For a URL shortener: redirect latency (a two-second redirect is a broken experience), availability (a dead shortener actively breaks links across the web), and read scalability (the math below shows reads dwarf writes, so the read path is the bottleneck).

Notice what is *not* on that list: strong consistency. If a freshly shortened URL takes two seconds to appear in another data center, that is almost certainly fine. Knowing this opens architectural options — eventual consistency, async geographic replication — that would be closed if you wrongly treated consistency as driving.

> **Common misconception:** "More non-functional guarantees = a better design." Every NFR you add to your driving list is a cost: it narrows the design space and makes the system more complex and expensive. A design that promises strong consistency the product never needed is a *worse* design, not a more thorough one. Name only what the product actually needs.

### Scope and non-goals as a first-class output

Non-goals are half of what you produce in this phase. A non-goal is an explicit statement that a feature, behavior, or quality is out of scope. Non-goals prevent scope creep during the session, license simplifying assumptions, and show anyone reading the design — teammate, interviewer, future maintainer — that you made a conscious choice, not an oversight.

For the URL shortener, sensible non-goals: full analytics dashboards, link expiry, user accounts and management UIs, link preview cards, malicious-URL protection, multi-region routing. None are impossible to add; none are required to show the core system works. Naming them frees you to design a simple short-code-to-URL mapping without wondering whether the schema accommodates a user-ID foreign key or a deletion timestamp.

Writing non-goals forces a conversation — with the interviewer, or with yourself — about where the system boundary actually sits. That conversation almost always surfaces an assumption someone was making silently. Better at minute five than at minute forty.

### The estimation chain

Back-of-envelope estimation is arithmetic on assumptions. The assumptions are often wrong by a factor of two or three. That is fine — the goal is not precision but order-of-magnitude accuracy: enough to tell you whether you need one database or twenty, gigabytes or petabytes.

```mermaid
flowchart TD
    A["Assume DAU<br/>(state your source)"] --> B["× actions per user/day<br/>= writes/day"]
    B --> C["÷ ~100,000 sec/day<br/>= write QPS"]
    B --> D["× reads per object<br/>= reads/day → read:write ratio"]
    D --> E["÷ sec/day = avg read QPS<br/>× 2–5 = peak read QPS"]
    B --> F["× bytes per record<br/>= storage/day → × ~1,800 days = 5-yr storage"]
    C --> G["Sanity-check every<br/>order of magnitude"]
    E --> G
    F --> G
```

**One chain of multiplications takes you from a DAU assumption to write QPS, peak read QPS, and 5-year storage — the three numbers every later design decision answers to.**

**Step 1: Anchor to users and actions.**
Pick a daily-active-user number and say where it came from. "Assume ten million DAU based on a mid-size consumer product" can be challenged; a bare "ten million" cannot be reasoned about.

For the URL shortener: assume one hundred million DAU. Most are clicking links, not creating them. Assume one in a thousand creates a new link per day: one hundred thousand new links per day.

**Step 2: Derive write rate.**
Writes per day ÷ seconds per day = write QPS. There are 86,400 seconds in a day — worth memorizing; for mental math round to 100,000 (10^5). So write QPS ≈ 100,000 / 100,000 = 1 write per second. A single moderately sized server handles thousands of writes per second, so this already tells you the write path is trivially easy to scale.

**Step 3: Establish the read:write ratio.**
The ratio of redirects (reads) to shortens (writes). Assume each link gets clicked about one hundred times over its lifetime. 100,000 links/day × 100 clicks = ten million redirects per day.

Read:write ratio = 10,000,000 / 100,000 = 100:1.

This single fact shapes everything that follows. The read path must be fast and heavily optimized; the write path can afford to be slower and simpler. You will cache redirect reads (rung 5), replicate the datastore for read capacity (rung 6), and choose storage technology partly on how this ratio interacts with access patterns (rung 3). All of that flows from this one number.

**Step 4: Derive read QPS, accounting for peak.**
10,000,000 reads/day ÷ 100,000 sec ≈ 100 reads per second average. But you design for peak, not average — traffic spikes in the morning, on viral events. Rule of thumb: peak is two to five times the daily average. Call it a few hundred reads per second at peak. Modest for a cache-backed service, but now the architecture must handle it.

**Step 5: Estimate storage.**
One record: short code (7 chars ≈ 7 bytes), long URL (~200 bytes average), creation timestamp (8 bytes), user ID or click count (8 bytes each). Roughly 250 bytes; round generously to 500 bytes for database overhead, indexes, and metadata.

100,000 writes/day × 500 bytes = 50 MB per day.

Five years ≈ 1,800 days. 50 MB/day × 1,800 = 90 GB.

That fits on a single inexpensive disk, let alone a managed database. You are not going to need a distributed storage cluster — a useful conclusion to reach *before* drawing architecture diagrams.

**Step 6: Sanity-check the order of magnitude.**
One write per second, a hundred reads per second, ninety gigabytes over five years, for a hundred million daily users. The write rate feels low — it is, because only 0.1% of users create links. Storage feels small — URLs are tiny and this model stores no click logs. The 100:1 ratio feels right for a link-click workload. Nothing triggers a "something is off by a thousand" alarm, which is the main thing the sanity check is for.

### Powers of two and latency intuition

Two tools let you catch arithmetic errors and evaluate tradeoffs without a calculator.

**Powers of two** let you manipulate large numbers in your head. Memorize: 2^10 ≈ 1,000 (kilobyte), 2^20 ≈ 1,000,000 (megabyte), 2^30 ≈ 1,000,000,000 (gigabyte), 2^40 ≈ one terabyte. Then storage becomes exponent bookkeeping: 10^5 records × 10^3 bytes = 10^8 bytes = 100 MB.

**Latency intuition** is a rough mental model of how long common operations take. The exact numbers change with hardware generations, but the ratios stay remarkably stable: L1 cache access on the order of nanoseconds; main memory tens to hundreds of nanoseconds; an SSD read tens of microseconds; a network round trip within a data center roughly half a millisecond; a cross-continent round trip tens to hundreds of milliseconds; a spinning-disk seek several milliseconds.

These numbers exist to test plausibility. If a design needs a hundred sequential database reads per user request at a millisecond of network time each, the median response is a hundred milliseconds before any computation — maybe fine for a batch job, probably not for an interactive product. Miss that, and you discover it the hard way.

> **Common misconception:** "Back-of-envelope math needs to be accurate to be useful." No — your DAU assumption is probably off by 2–3× anyway. The estimate's job is to catch 10x and 1,000x errors before they are built into the architecture. Precision beyond one significant figure is theater.

---

## The workflow (copy this)

Follow these six steps in order. Do not jump to drawing boxes until all six are done.

**Step 1: Clarify who, what, and why.**
Pin down the core use case. Who are the users? What are the primary actions? For the URL shortener: consumers or developers? Custom aliases required? Click analytics a hard requirement? Global or single-region? Link expiry in scope? Do not assume. Ask. Write down the answers.

**Step 2: List the functional operations.**
Plain verbs, five or fewer for most interview-scope systems. For the URL shortener: (1) shorten a long URL into a unique short code, (2) redirect a short-URL visitor to the original URL, (3) optionally return basic click analytics per link. These are the boxes you will eventually build. Do not add operations that were not confirmed in step one.

**Step 3: Write explicit non-goals.**
Name at least three things the system will not do. For the URL shortener: no user accounts, no custom aliases, no link expiry, no geographic routing, no analytics dashboards, no malicious-URL detection. Write them down and defend them if challenged — they protect you from designing a system three times larger than the problem requires.

**Step 4: Pick the 2–3 driving non-functional requirements.**
Name the properties that would make the system fail if wrong. For the URL shortener: (1) redirect latency — the read path must be fast; (2) availability — a broken redirect breaks the pages pointing at it; (3) read scalability — the read:write ratio is large, so the read path must scale independently. Attach rough targets: "redirect p99 under 50 ms," "99.9% monthly availability," "sustain peak read QPS without degradation."

**Step 5: Estimate write QPS, read QPS, and storage out loud.**
Work the estimation chain, stating each assumption: "I am assuming 100 million DAU. I am assuming 0.1% create a link per day. That gives 100,000 writes per day, about 1 write per second." Then derive read QPS from the ratio, and storage from object size × write rate × five years. Write every number down with its derivation.

**Step 6: Sanity-check the order of magnitude.**
Read the numbers back. Is write QPS suspiciously high or low? Is storage blowing up? If a number surprises you, trace back to the assumption that produced it and either defend it or revise it. Your numbers do not need to be accurate — they need to be defensible.

---

## Produce the artifact

Copy this template and fill it in for the URL shortener. One page. Every section required.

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
The tell: you have drawn components — a distributed cache cluster, a sharded database, a message queue — before writing down a single number. You are building a three-story house without measuring the lot.
Fix: no architecture box gets drawn until a QPS figure and a storage figure justify it. Every component should be a response to a specific number.

**Pitfall 2: Optimizing a non-functional requirement nobody named.**
The tell: ten minutes spent on strong consistency or cross-region replication when nobody established them as driving requirements. You are solving a problem the product does not have.
Fix: after step 4, read your driving NFR list aloud and ask: "Is this required, or did I add it because I find it interesting?" If you cannot name a user consequence of getting it wrong, drop it.

**Pitfall 3: Precision theater instead of order-of-magnitude reasoning.**
The tell: computing 86,400 exactly instead of rounding to 100,000; arguing whether a record is 247 or 312 bytes while the user assumption is off by 2× anyway.
Fix: work in round numbers and powers of ten. The question is gigabytes vs terabytes, one server vs fifty. Precision implies a certainty the assumptions do not have. Round aggressively. Move on.

**Pitfall 4: Forgetting the read:write ratio.**
The tell: you estimated write QPS and storage but never derived read QPS or the ratio, and your architecture treats reads and writes as equivalent workloads.
Fix: always derive the ratio explicitly. For most consumer systems reads outnumber writes, sometimes 100:1 or more — the primary driver for caches, read replicas, and CDNs. Skip it and you under-invest in the read path while over-engineering the write path.

**Pitfall 5: Omitting non-goals, letting scope creep in.**
The tell: forty-five minutes in, you are fielding questions about dashboards, expiry, custom domains, and accounts with no principled reason to decline.
Fix: write non-goals at the start, get agreement, and reference them when scope-expanding questions arrive. "That is out of scope per our non-goals — happy to discuss briefly and table it" is a complete answer.

**Pitfall 6: Vague non-functional requirements.**
The tell: an NFR list that says "fast" and "available" with no numbers. You cannot design against it or evaluate whether you met it.
Fix: attach a unit and threshold to every NFR you keep. "Fast" becomes "p99 redirect latency under 50 ms." "Available" becomes "99.9% monthly uptime — under 45 minutes of downtime a month." Now they are testable, and they force conscious tradeoffs: 99.9% has very different architectural implications from 99.999%.

---

## Terms used

- **Functional requirement**: A statement of what the system does — the operations, inputs, and outputs it supports. Checked by exercising the system and observing behavior.

- **Non-functional requirement**: A statement of how well the system performs — latency, availability, throughput, durability, consistency. Checked by measuring the system under realistic conditions.

- **Scope**: The set of features and behaviors included in a design. What the system will do.

- **Non-goal**: An explicit statement that a particular feature or behavior is out of scope for this design. Prevents scope creep and licenses simplifying assumptions.

- **QPS (queries per second)**: A rate of requests arriving at a system. "Write QPS" refers to operations that mutate state; "read QPS" to operations that retrieve state.

- **Throughput**: The amount of work a system completes per unit of time. Related to QPS but broader — requests, bytes, or operations per second depending on context.

- **Read:write ratio**: The ratio of read operations to write operations over a time window. A 100:1 ratio heavily favors optimizing the read path.

- **Daily active users (DAU)**: The number of distinct users who interact with a product at least once in a day. The foundational assumption for load estimation.

- **Peak load**: The highest request rate a system receives — typically several times the daily average. The number you size infrastructure to survive.

- **Back-of-envelope estimation**: A rapid, rough calculation using round numbers and order-of-magnitude reasoning to derive key load and storage figures. The goal is catching 10x and 1000x errors, not accuracy.

- **Storage estimate**: A calculation of persistent storage consumed over a time horizon, derived from write rate, object size, and elapsed time.

- **Powers of two**: Order-of-magnitude shorthand: 2^10 ≈ 1,000; 2^20 ≈ 1,000,000; 2^30 ≈ 1,000,000,000. Useful for byte/KB/MB/GB mental arithmetic.

- **Latency numbers**: A rough mental table of how long common operations take — cache access, memory access, SSD read, intra-datacenter round trip, cross-continent round trip. Used to test whether a design's response-time profile is plausible.

- **Capacity planning**: Estimating the compute, storage, and network resources a system will require at a given load, to choose infrastructure before building.

- **Assumption**: A stated premise underlying an estimate or decision. Made explicit so it can be challenged and revised.

---

## Going deeper

**Read:**
- Jeff Dean's "Numbers Every Engineer Should Know" is the canonical reference for latency intuition. The exact figures update with hardware generations, but the ratios between operations remain stable and are the part worth internalizing.
- The "Capacity Planning" chapters in any large-scale system design reference cover the estimation chain in greater depth, including how to account for replication overhead, compaction, and storage efficiency factors.

**Practice:**
- Run the same estimation chain on a social media feed. Assume 500 million DAU; the average user scrolls twenty posts per session and posts once per week. Derive write QPS, read QPS, read:write ratio, and five-year storage for posts. Notice how the ratio changes versus the URL shortener.
- Run it again for a real-time chat application. Assume 100 million DAU; the average user sends ten messages per day and reads two hundred. Notice how different storage looks when messages are small but the write rate is far higher.
- For each problem, write explicit non-goals before estimating and name the 2–3 driving NFRs. Then ask: do the numbers change which NFRs are actually driving?

**Bridge to rung 3 — Picking the store and modeling the data:**
The numbers you derived are the criteria for the next decision. The URL shortener has: a write rate of one per second (very low), a read rate of a hundred to a few hundred per second (moderate), a 100:1 read:write ratio (reads dominate), and a dataset that fits comfortably in memory. At rung 3 you will ask: given this access pattern — almost always "look up a URL by its short code," never joins, never full-dataset aggregation — what storage model fits? A key-value or document store matches; a relational database would work but carries complexity the problem does not need. You could not have that conversation without the estimates. The estimates are the input. The store choice is the output.

That is the chain. Clarify the scope. Derive the numbers. Let the numbers drive the decisions. Every rung from here is a more precise version of that same loop.

---

## Check yourself

1. What is the practical difference between a functional and a non-functional requirement — what does each tell you about the architecture?
2. Why should you name only 2–3 driving non-functional requirements instead of listing every desirable property?
3. Walk the estimation chain from a DAU assumption to 5-year storage. What are the intermediate numbers you must derive along the way?
4. For the URL shortener, why is strong consistency *not* a driving requirement, and what does dropping it buy you?
5. What is the actual purpose of back-of-envelope estimation, given that the assumptions are often off by 2–3×?

<details><summary>Answers</summary>

1. Functional requirements are verbs — what the system does — and tell you *which components to build* (a shorten endpoint, a redirect endpoint). Non-functional requirements are adjectives — how well it does it — and tell you *how to build them* (a cache in front of the redirect path because of latency + read volume). Functional is checked by exercising the system once; non-functional by measuring under load.
2. Every NFR on the driving list is a cost: it narrows the design space and adds complexity and expense. Most properties are not the bottleneck for a given product, and optimizing un-named ones means solving problems the product does not have. Pick only the ones that would make the system fail its purpose if wrong.
3. DAU → × action rate = writes/day → ÷ ~100,000 sec = write QPS; writes/day × reads-per-object = reads/day → read:write ratio and average read QPS → × 2–5 for peak; writes/day × bytes-per-record = storage/day → × ~1,800 days = 5-year storage. Then sanity-check every order of magnitude.
4. If a newly shortened link takes a couple of seconds to become visible everywhere, nothing breaks for users. Dropping strong consistency opens up eventual consistency and async replication — cheaper, simpler, more available architectures that would be off the table otherwise.
5. To catch 10x and 1,000x errors before they are built into the architecture — one database or twenty, gigabytes or petabytes. Order-of-magnitude accuracy, not precision; the numbers need to be defensible, not exact.

</details>

---

## TL;DR

- A vague prompt ("design a URL shortener") is not designable — ask 5–6 clarifying questions first to bound the problem.
- Functional requirements (verbs) tell you *what* to build; non-functional requirements (adjectives) tell you *how* to build it.
- Quantify every NFR: "fast" → "p99 redirect latency < 50 ms"; "available" → "99.9% monthly."
- Only 2–3 NFRs ever drive a design; each extra guarantee is a cost. For a URL shortener: redirect latency, availability, read scalability — and *not* strong consistency.
- Non-goals are a first-class output: write them down, get agreement, and use them to decline scope creep.
- Estimation chain: DAU → writes/day → write QPS (÷ ~100k sec/day) → read:write ratio → avg and peak (2–5×) read QPS → bytes/record → 5-year storage.
- URL shortener at 100M DAU: ~1 write/sec, 100:1 read:write, ~115 avg / ~350 peak reads/sec, ~91 GB over 5 years — one modest database plus a cache.
- Memorize 86,400 sec/day (round to 10^5), powers of two (2^10 ≈ 10^3 … 2^40 ≈ 1 TB), and rough latency ratios (RAM ≪ SSD ≪ intra-DC network ≪ cross-continent).
- The goal is catching 10x/1,000x errors, not precision — round aggressively, state every assumption, and let the numbers drive every later decision.
