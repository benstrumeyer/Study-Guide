# L10 — The Whiteboard Method and Defending the Design

> **A master architect at a whiteboard is a tour guide, not a tourist**: they lead you through the decision space, pointing out every road not taken, so the listener never has to wonder why.

**Tier:** Master  ·  **Lesson handle:** A whiteboard dossier — clarifying questions + non-goals, estimates, API sketch, high-level diagram, one deep-dive, a "buys X / surrenders Y" line for every scaling decision, and a short written defense naming the bottleneck to watch and the condition that would force a redesign.

---

## Intuition

Picture two architects standing at the same whiteboard, both holding the same marker, given the same prompt: "Design a URL shortener that can handle Twitter-scale traffic."

The first architect draws silently. A box appears labeled "App server." Another labeled "DB." An arrow. A cache. A CDN. Within four minutes there is a complete diagram on the board. It looks correct. The interviewer — or the engineering lead, or the skeptical peer — looks at it and asks, "Why did you use consistent hashing here?" A pause. "Why not Postgres instead of Cassandra?" Another pause. "What happens when a celebrity posts a link and you get ten million hits on one short code in thirty seconds?" Longer pause.

The second architect holds the marker but doesn't draw yet. They say: "Before I put anything on the board, let me make sure I understand what we're actually building. Are we optimizing for reads, writes, or both? Is link analytics in scope? Do we need custom aliases? Can links expire?" They write the answers in the top-left corner. Then: "Let me sanity-check scale — if a billion links get created per year that's roughly thirty thousand per second at peak, and reads are probably a hundred-to-one over writes, so three million reads per second in the worst case. That means I need a read path that can handle something like a hundred thousand QPS comfortably with burst headroom." Only then does the marker go to the center of the board.

The difference is not knowledge. Both architects know consistent hashing. The difference is narration discipline. The second architect has turned a private thought process into a shared map. Every decision lands with a stated reason. Every component earns its place by solving an explicitly named problem. When the skeptical question arrives — "why not Postgres?" — the answer is already built into the story: "We established that we need three million reads per second and geographic distribution, which is why I reached for a store that partitions horizontally by default. Postgres can get there with a lot of sharding work, but that complexity costs us operational simplicity, and the access pattern here — single-key reads with no joins — doesn't reward the relational model."

That is the whole method. Everything in this lesson is a concrete discipline for reproducing that second architect's behavior on demand, under time pressure, in front of a skeptical audience.

---

## What's actually happening

### The method as a driven sequence

The whiteboard method is not a free-form conversation. It is a sequence with five phases, each with a defined output, and you drive it — you don't wait to be invited into the next phase.

**Phase 1: Scope clarification and non-goals.** Before you draw anything or estimate anything, you pin the problem. A prompt like "design a notification system" contains at least a dozen different systems depending on what you ask. Push notifications to mobile? In-app bell? Email? SMS? Read receipts? Multi-tenancy? Does delivery order matter? Can notifications be lost? Do you store notification history? Each of these is a branch in the design tree. Clarify until you can write down: (a) what is in scope, (b) what is explicitly out of scope — the non-goals — and (c) the two or three non-functional requirements that will govern every tradeoff you make. Non-goals are not admissions of failure. They are precision instruments. When you say "we are not building a real-time presence indicator," you have just closed off a large, expensive design branch and bought yourself the simpler path. Write the non-goals on the board. Leave them there. You will refer back to them when someone challenges a decision.

**Phase 2: Estimates, spoken aloud.** Back-of-envelope math is not about arriving at the exact number. It is about finding the regime. An application that handles two hundred QPS lives in a completely different regime than one that handles two hundred thousand. The tools you reach for, the partitioning strategy, the caching tier, the database choice — all of these shift dramatically between those two numbers. Speak the math out loud: "Assume a hundred million daily active users, ten percent post per day, that's ten million writes per day, roughly a hundred writes per second average, but with a ten-to-one peak factor, call it a thousand writes per second. Reads are maybe fifty per write, so fifty thousand reads per second at peak." You do not need a calculator. You need powers of two and comfortable rounding. The purpose is to establish: do we need one machine or a hundred? Do we need gigabytes of storage or petabytes? Does our read:write ratio justify a caching tier? The estimates answer those questions. Write them on the board alongside the non-goals.

**Phase 3: API contract.** Before you draw the internal design, define the surface that the outside world sees. What endpoints or methods exist? What do they accept and return? This is not full API documentation — two or three endpoints, their parameters, and their response shape is enough. The API sketch forces two things. First, it confirms that you and your listener agree on what the system actually does — if you define an endpoint they didn't expect, you find the misalignment before you've built anything around it. Second, it gives you a north star for the internal design. Every component you draw has to serve the contract you just defined. If you can't trace a component back to a contract endpoint, you should question whether it belongs.

**Phase 4: High-level design.** Now you draw. The initial diagram should be deliberately coarse. Client, load balancer, application servers, the primary data store, maybe a cache. One-request-end-to-end narration: here is what happens when a user calls POST /shorten. The request hits the load balancer, routes to an app server, the app server generates an ID, writes to the database, writes to the cache, returns the short code. That's the write path. The read path: GET /r/{code} arrives at the load balancer, the app server checks the cache, on a miss queries the database, returns the redirect. At this level you are establishing the skeleton — the components and the data flows — before you go deep on anything. Many candidates skip this and dive immediately into the hard problem. That's a mistake. The high-level diagram is the map; the deep-dive is the territory. Without the map, your audience is lost when you start discussing consistent hashing or write-ahead logs.

**Phase 5: Deep-dive on the one or two deciding components.** Every system has one or two components where the interesting engineering lives. For a URL shortener it is probably the ID generation strategy and the read path at scale. For a feed system it is fan-out. For a ride-hailing system it is the geospatial matching. For a chat system it is message ordering and delivery guarantees. Pick the hardest sub-problem — ideally the one the estimates surfaced — and go deep. This is where you earn the master tier: you don't just name the tool (consistent hashing), you explain why you're reaching for it (the alternative, range partitioning, creates hot spots when short codes are accessed based on recency), what it costs (resharding is operationally expensive, and cross-node queries are harder), and how you'd manage the cost (virtual nodes reduce resharding pain; you accept eventual consistency on the analytics side because the contract established that analytics latency was not critical).

### Thinking out loud — making the space visible

The phrase "thinking out loud" is so common it has lost its meaning. What it actually requires is narrating three specific things that most people keep private:

**Assumptions.** When you don't know a number, say so and state what you're assuming. "I'm going to assume a ten-to-one read:write ratio — if it's actually fifty-to-one we'd invest more heavily in the caching tier." This is not weakness. It is precision. An assumption you name can be corrected. An assumption you hide becomes a bug in the design that only surfaces under scrutiny.

**Rejected alternatives.** For every significant component, there is at least one other thing you could have done. Name it and reject it explicitly. "I could use a relational database here. The reason I'm not is that the access pattern is pure key lookup — there are no joins, no complex queries, and the write volume makes row-level locking a bottleneck at scale. The relational model buys us nothing here and costs us horizontal scale." When you reject an alternative explicitly, you demonstrate that you know it exists, that you evaluated it, and that your choice is deliberate rather than accidental. This is the single biggest differentiator between a solid candidate and an outstanding one.

**Confidence levels.** Some parts of your design you are certain about. Others are guesses. Say which is which. "I'm confident that a cache-aside pattern works here because the read:write ratio is high and TTL invalidation is acceptable — link destinations don't change. I'm less certain about the right shard count — that depends on how the write volume grows, and I'd want to instrument it and revisit after six months of production data." Calibrated confidence is a senior engineering skill. Expressing false certainty about everything is a junior mistake. Expressing uncertainty about everything is also a junior mistake. The master tier knows which decisions are load-bearing and which are revisable.

### The running cost commentary

Every scaling move has two sides: what it buys and what it surrenders. A caching layer buys latency and read throughput. It surrenders consistency — you accept that some fraction of reads will return stale data until the TTL expires or the cache is invalidated. A message queue buys decoupling and burst absorption. It surrenders latency on the write path (the producer returns before the work is done) and introduces the complexity of at-least-once delivery and idempotent consumers. Sharding buys horizontal write scale and storage scale. It surrenders cross-shard query simplicity and introduces the operational burden of resharding.

The running cost commentary means you say both sides every time, as a reflex, not as a performance. "I'm adding a Redis caching layer here — that buys us sub-millisecond read latency and reduces load on the primary store by roughly ninety percent given our read:write ratio, but it means we accept up to TTL-length staleness on link metadata, which is fine because we established link destinations are immutable." That sentence takes fifteen seconds to say. It demonstrates that you understand consistency, that you tied the decision to the specific access pattern, and that you validated the tradeoff against the non-functional requirements established in Phase 1. You are not padding — you are building trust.

### Adapting live when a constraint changes

A strong interviewer or design reviewer will change a constraint mid-session. "Now assume read-after-write consistency is required for all users, not just the writer." Or: "Scope changed — we now need to support a billion users instead of a hundred million." Or: "Actually, links can be mutated after creation." Each of these is a test of whether your design is understood or memorized. If you memorized a design for a URL shortener, you will freeze when the constraint changes. If you understand the design — if every component is anchored to a reason — you can navigate.

The discipline is: when a constraint changes, return to Phase 1 aloud. "Okay — read-after-write consistency required. Let me trace what that changes. It invalidates the cache-aside pattern as I've described it, because a write to the primary and a subsequent read could hit a stale cache entry. To satisfy read-after-write I need either to write-through the cache on every mutation — which is feasible here because mutations are rare — or to route reads immediately after writes to the primary, bypassing cache, using a sticky session or a token-based mechanism. Let me think about which is simpler given our traffic shape..." You are narrating the impact analysis in real time. This is the skill. The specific answer matters less than demonstrating that you can trace a constraint change through the architecture to its consequences.

### Pointing at the single most likely bottleneck

Every design at a given scale has one component that fails first. Naming it before it bites is a sign of experience. It is not pessimism — it is the practical art of knowing where to put the monitoring, the runbooks, and the headroom.

The bottleneck is usually the component that handles the most traffic, the one with the most stateful coordination, or the one whose failure mode is the most expensive. In a heavily read-biased system at moderate scale, it is often the database read path. In a fan-out write system, it is often the fan-out queue depth and consumer lag. In a geospatial matching system, it is often the hot geographic region where demand spikes and supply is thin.

Say the bottleneck explicitly in the design review: "The component I'd watch most carefully is the database write path. At a thousand writes per second we are well within single-leader capacity, but if write volume grows tenfold — which it might in a viral growth scenario — we will start seeing replication lag build up on followers and potentially leader throughput saturation. I'd instrument replication lag from day one and have a playbook ready for horizontal write sharding if lag consistently exceeds five seconds during peak." That is a complete, actionable statement: the component, the metric, the threshold, the escalation plan.

### The hardest judgment — knowing when the simple design is already right

The master tier is not defined by reaching for the most complex tool. It is defined by knowing when not to. A system that handles five hundred QPS, has a team of three engineers, and needs to be in production in six weeks does not need Kafka, does not need consistent hashing, and does not need a multi-region active-active replication topology. It needs a Postgres database, a small Redis cache, two or three application servers behind a load balancer, and a well-indexed schema.

Over-engineering is a real failure mode, and it is more common at the advanced level than at the beginner level — because advanced practitioners know the complex tools and feel the pull to use them. The discipline is: justify every component against the estimates. "We said the write volume is a hundred per second. A single well-provisioned Postgres instance handles tens of thousands of writes per second. There is no problem to solve here with sharding. I'm explicitly declining to add it." Explicitly declining is as important as explicitly adding. It proves that your design is intentional in both directions.

---

## The workflow (copy this)

Use this sequence every time — in interviews, in design reviews, in architectural proposals.

1. **Clarify scope and state non-goals.** Ask until you can write: what is in scope, what is not, and which two or three non-functional requirements (latency, availability, consistency, scale) govern every tradeoff. Write them on the board and leave them there.

2. **Estimate aloud.** DAU → QPS (read and write, average and peak) → storage per year → bandwidth. Find the regime. Round aggressively. Write the numbers on the board.

3. **Sketch the API contract.** Two to four endpoints or method signatures. Parameters and response shape. Confirm alignment before building anything.

4. **Draw the high-level design.** Coarse skeleton first: client, load balancer, app servers, primary store, cache if the estimates justify it. Narrate one request end-to-end through the write path and one through the read path.

5. **Deep-dive the deciding component.** Pick the one or two components the estimates make hard. Go deep: explain why you chose this tool, name the alternative you rejected, state what you buy and what you surrender.

6. **For every scaling move, say "buys X, surrenders Y."** Make this a reflex. Caching, sharding, replication, queues — each one gets the two-sided sentence before you move on.

7. **Name the bottleneck and the revisit condition.** Which component fails first if load grows? What metric do you watch? What is the threshold that triggers a redesign? State it explicitly before closing.

---

## Produce the artifact

```
WHITEBOARD DOSSIER
==================

PROMPT
------
[Write the prompt exactly as given.]

PHASE 1 — SCOPE AND NON-GOALS
------------------------------
In scope:
  - [Feature / behavior A]
  - [Feature / behavior B]
  - [Feature / behavior C]

Non-goals (explicitly out):
  - [X — not in scope because ...]
  - [Y — not in scope because ...]

Non-functional requirements (governing tradeoffs):
  1. [e.g., reads must return in < 100 ms at p99]
  2. [e.g., system must tolerate single-zone failure with no data loss]
  3. [e.g., write availability prioritized over strong read consistency]

PHASE 2 — ESTIMATES
--------------------
Daily active users:         ___
Writes/day:                 ___   → avg write QPS: ___   peak (Nx): ___
Reads/day:                  ___   → avg read QPS:  ___   peak (Nx): ___
Read:write ratio:           ___
Storage per record:         ___ bytes
Records/year:               ___   → storage/year: ___
Bandwidth (peak):           ___

Regime summary: [e.g., "read-heavy, ~50k reads/sec peak; single-leader DB is fine for writes; caching tier justified"]

PHASE 3 — API CONTRACT
-----------------------
[METHOD] /path/{param}
  Request:  { field: type, ... }
  Response: { field: type, ... }
  Notes:    [auth, rate limiting, idempotency key, etc.]

[METHOD] /path/{param}
  Request:  { ... }
  Response: { ... }

PHASE 4 — HIGH-LEVEL DESIGN
----------------------------
[ASCII or described diagram — label every box and arrow]

Example:
  Client
    → Load Balancer (round-robin, stateless app tier)
    → App Servers [N instances]
        → Cache (cache-aside, TTL=60s) -- READ PATH hit
        → Primary DB (single leader, replicas for read scale)
    → [Queue if async work needed]
        → Worker Pool → [downstream store or service]

Write path narrative:
  [Trace one write request end-to-end, naming each hop.]

Read path narrative:
  [Trace one read request end-to-end, including cache hit and miss cases.]

PHASE 5 — DEEP-DIVE
--------------------
Deciding component: [Name it]

Why this is the hard part:
  [One paragraph tying the deep-dive to the estimates and non-functional requirements.]

Alternative considered and rejected:
  [Name the alternative, explain why it loses here.]

Design detail:
  [Walk the mechanism — data structures, protocols, consistency model, failure handling.]

SCALING MOVES — BUYS / SURRENDERS LOG
--------------------------------------
Move 1: [e.g., Add Redis cache-aside layer]
  Buys:      [latency, DB load reduction]
  Surrenders:[staleness up to TTL, cache invalidation complexity]
  Justified by: [non-functional req #1, read:write ratio]

Move 2: [e.g., Shard writes by user_id hash]
  Buys:      [horizontal write scale, storage scale]
  Surrenders:[cross-shard query complexity, resharding ops burden]
  Justified by: [write QPS exceeds single-node capacity at projected growth]

Move 3: [Add as needed]

BOTTLENECK AND REVISIT CONDITION
---------------------------------
Most likely failure point: [Component name]
Metric to watch:           [e.g., replication lag, cache hit rate, DB write latency p99]
Threshold for concern:     [e.g., replication lag > 5s sustained during peak]
Revisit trigger:           [e.g., if write QPS exceeds 10k/s, evaluate write sharding]
Condition to redesign:     [e.g., if read-after-write consistency becomes a hard requirement,
                            the cache-aside pattern must be replaced with write-through
                            or primary-read routing]

DESIGN DEFENSE NOTES
---------------------
Most likely challenge:     [The question you expect]
Response:                  [Tie it back to estimates + non-goals + buys/surrenders log]

Second challenge:          [...]
Response:                  [...]
```

---

## Pitfalls

**Pitfall 1: Silent decisions**
The tell: a component appears on the board with no spoken reason. A CDN materializes. A Kafka cluster gets drawn. The audience has no idea why.
Fix: enforce the rule that nothing goes on the board until you have said out loud what problem it solves and what it costs. If you catch yourself drawing silently, stop, name the component, and give the two-sided sentence before continuing.

**Pitfall 2: Waiting to be driven instead of driving**
The tell: you pause after each phase and look at the interviewer or reviewer, waiting for a prompt to continue.
Fix: own the sequence. After Phase 1 say, "Let me estimate before I draw anything." After Phase 2 say, "Let me sketch the API contract." You set the pace. The reviewer's job is to redirect or probe, not to pull you forward.

**Pitfall 3: Over-building the simple case**
The tell: you reach for sharding, Kafka, and a multi-region active-active topology for a system your own estimates say handles two hundred writes per second and can tolerate a few minutes of downtime.
Fix: after estimating, explicitly ask yourself whether the simple design — one or two application servers, a single primary database, a small cache — already satisfies all the non-functional requirements. If it does, say so and defend it. "I'm explicitly not adding a message queue here — the write volume is well within synchronous handling capacity, and adding async processing would introduce delivery complexity that isn't justified by the numbers."

**Pitfall 4: Not adapting when a constraint changes**
The tell: when the interviewer changes a constraint, you either ignore it ("yeah, that's fine") or freeze and reach for a completely different memorized design.
Fix: when a constraint changes, return to Phase 1 aloud. Say which non-functional requirement has shifted, trace the impact through the design component by component, and identify the minimum surgical change that satisfies the new constraint. You are demonstrating impact analysis, not redesigning from scratch.

**Pitfall 5: Defending by authority instead of by tradeoff**
The tell: "We use Cassandra because that's what Netflix does." Or: "Consistent hashing is the industry standard for this."
Fix: every defense has to be rooted in your estimates and your non-functional requirements. "We use a hash-partitioned store here because the access pattern is pure single-key lookup at a write volume that exceeds single-node capacity, and the data model has no cross-entity queries that would require range scans." That is a defense. Citing authority is not.

**Pitfall 6: Naming the bottleneck only when challenged**
The tell: you never mention the bottleneck proactively. It only comes up when the reviewer asks "what breaks first?"
Fix: build the bottleneck statement into the closing of every design, always. It signals production experience — you've been on call for a system like this, or you've thought hard about what it would feel like. It also pre-empts the most common probing question, which gives you narrative control.

---

## Terms used

- **Whiteboard method** — The structured five-phase discipline for presenting a system design: scope clarification, estimation, API contract, high-level design, and deep-dive, with narrated tradeoffs throughout.
- **Scope clarification** — The opening phase where you pin what is in scope, what is explicitly not, and which non-functional requirements govern every tradeoff.
- **Non-goals** — Capabilities explicitly excluded from scope. Writing them down prevents scope creep and justifies simpler design choices.
- **API contract** — The external-facing surface of the system: the endpoints or methods, their inputs, and their outputs. Defined before the internal design so both parties agree on what the system does.
- **High-level design** — The coarse skeleton of the system — major components and data flows — before any deep-dive. The map before the territory.
- **Deep-dive** — A close examination of the one or two components where the hard engineering problem lives, including mechanism, alternatives rejected, and failure handling.
- **Bottleneck** — The component that saturates first as load grows. Naming it proactively, with the metric and threshold that signal its approach, is a sign of production experience.
- **Tradeoff** — Every architectural decision has two sides: what it gains and what it gives up. A tradeoff is not balanced if only one side is stated.
- **Assumption** — A stated, named placeholder for information you don't have. Assumptions you name can be corrected; assumptions you hide become silent bugs in the design.
- **Consistency** — The degree to which all readers see the same data at the same time. Strong consistency means every read reflects the latest write; eventual consistency means reads may return stale data for some window of time.
- **Simplicity** — The property of a design that minimizes components, operational burden, and failure modes. Simplicity is not laziness — it is the hardest constraint to defend under pressure to add complexity.
- **Cost** (in architecture) — What a scaling move gives up: consistency, simplicity, latency, money, or operational burden. A cost is always paired with a benefit; stating only the benefit is incomplete.
- **Over-engineering** — Adding components or complexity beyond what the estimates and non-functional requirements justify. The most common failure mode at the advanced tier.
- **Revisit condition** — The specific metric or threshold that, when crossed, signals that the current design can no longer meet its non-functional requirements and must be changed. A revisit condition makes the design's limits explicit and actionable.
- **Narration** — The discipline of speaking every decision out loud as it is made, including the alternatives rejected and the cost accepted. Narration is what separates a design that can be understood from one that can only be memorized.
- **QPS (queries per second)** — The rate of requests a system must handle, used to determine whether a single node, a caching tier, or horizontal scaling is required.
- **Read:write ratio** — The proportion of reads to writes, used to justify caching tiers and replica sets.
- **Back-of-envelope estimation** — Fast, order-of-magnitude arithmetic done during Phase 2 to establish the regime of the problem: one machine or a hundred, gigabytes or petabytes.
- **Non-functional requirement** — A constraint on how the system behaves rather than what it does: latency targets, availability guarantees, consistency level, throughput floor.
- **High availability** — The property of a system that continues serving requests despite component failures, typically achieved through redundancy and automatic failover.
- **Stateless** — An application server that holds no per-user state, enabling any request to be routed to any instance. Statelessness is what makes horizontal scaling of the app tier simple.
- **Idempotency** — The property of an operation that can be applied more than once without changing the result beyond the first application. Required for safe retry logic in distributed systems.
- **Fan-out-on-write** — Writing to each follower's timeline at write time, so reads are fast but writes are expensive for users with large follower counts.
- **Fan-out-on-read** — Computing a user's feed at read time by merging followed users' recent posts. Reads are expensive; writes are cheap.
- **Hybrid fan-out** — Applying fan-out-on-write for ordinary users and fan-out-on-read for high-follower-count accounts, to avoid the celebrity problem at write time.
- **Consistent hashing** — A partitioning strategy that assigns data to nodes on a virtual ring, minimizing the data movement required when nodes are added or removed.
- **Replication lag** — The delay between a write being committed on the primary and being visible on a replica. The primary metric for how close a replica is to the primary's state.
- **Cache stampede** — The spike of simultaneous requests to the origin that occurs when a popular cached item expires and many clients miss concurrently. Mitigated with jitter on TTL or probabilistic early refresh.
- **Hot spot** — A partition, node, or cache key that receives disproportionate traffic, often because the partition key was poorly chosen or because a single entity is unusually popular (the celebrity problem).
- **Outbox pattern** — A technique for reliable event publishing: write the event to a local "outbox" table in the same transaction as the business data, then a separate process reads the outbox and publishes to the queue. Prevents the dual-write inconsistency.

---

## Going deeper

**Read:**
- The prior nine lessons in this guide form the component vocabulary you recruit in Phase 5 deep-dives. Rung 5 (Caching) is where to go when your deep-dive centers on invalidation. Rung 7 (Partitioning and Sharding) is where to go when consistent hashing or hot keys are the hard problem. Rung 9 (Composing the Whole System) is the practice run for the assembly skill you are now narrating as a live method.
- Look for published design review processes at companies that have shared them publicly — companies like Stripe, Cloudflare, and Dropbox have engineering blog posts describing how they run internal design reviews. Notice the common thread: every one of them has a version of "state the problem, state the constraints, then propose and evaluate alternatives."

**Practice:**
- Time a full mock session end-to-end: give yourself forty-five minutes, pick a prompt you haven't seen before ("design a distributed rate limiter" or "design a hotel booking system"), and work through all five phases out loud — speaking every assumption, every rejected alternative, and every buys/surrenders sentence. Record it if you can. The gaps in narration are obvious on playback.
- Practice the constraint-change drill: run Phase 1 through Phase 4 for any familiar prompt, then introduce one constraint change ("now assume read-after-write consistency is hard required" or "now assume the user base is ten times larger") and narrate the impact analysis without redrawing from scratch.
- Run the dossier template on two or three different prompts until filling in every section is automatic. The template is a muscle — it needs repetitions, not study.

**Bridge — this guide is the spine:**
This guide teaches you to run the method. The depth at each phase comes from the preceding nine rungs. When you reach for a sharding strategy in Phase 5, the full precision for that decision lives in Rung 7. When you discuss cache invalidation, Rung 5 is the deep reference. When you are choosing between relational and document stores in Phase 3, Rung 3 is where the full reasoning lives. The whiteboard method is the orchestration layer; every other guide in this series is a component you can now recruit deliberately, on demand, with stated reasons and named costs.
