# L10 — The Whiteboard Method and Defending the Design

> **A master architect at a whiteboard is a tour guide, not a tourist**: they lead you through the decision space, pointing out every road not taken, so the listener never has to wonder why.

**Tier:** Master  ·  **Lesson handle:** A whiteboard dossier — clarifying questions + non-goals, estimates, API sketch, high-level diagram, one deep-dive, a "buys X / surrenders Y" line for every scaling decision, and a short written defense naming the bottleneck to watch and the condition that would force a redesign.

---

## Intuition

Picture two architects at the same whiteboard, given the same prompt: "Design a URL shortener that can handle Twitter-scale traffic."

The first architect draws silently. A box labeled "App server." Another labeled "DB." An arrow. A cache. A CDN. Within four minutes there is a complete diagram on the board. It looks correct. The interviewer — or the engineering lead, or the skeptical peer — asks, "Why did you use consistent hashing here?" A pause. "Why not Postgres instead of Cassandra?" Another pause. "What happens when a celebrity posts a link and you get ten million hits on one short code in thirty seconds?" Longer pause.

The second architect holds the marker but doesn't draw yet. They say: "Before I put anything on the board, let me make sure I understand what we're building. Are we optimizing for reads, writes, or both? Is link analytics in scope? Do we need custom aliases? Can links expire?" They write the answers in the top-left corner. Then: "Let me sanity-check scale — a billion links created per year is only about thirty writes per second on average, a few hundred at peak. But reads are probably a hundred-to-one over writes, so tens of thousands of redirects per second at peak — and a single viral link can concentrate that on one key. So the write path is easy; the read path needs to handle tens of thousands of QPS with burst headroom on hot keys." Only then does the marker go to the board.

The difference is not knowledge — both architects know consistent hashing. The difference is narration discipline. The second architect has turned a private thought process into a shared map. Every component earns its place by solving an explicitly named problem. When the skeptical question arrives — "why not Postgres?" — the answer is already built into the story: "We established a heavily read-skewed, single-key access pattern with geographic distribution. Postgres can get there with sharding work, but that complexity costs operational simplicity, and the access pattern — single-key reads, no joins — doesn't reward the relational model."

Everything in this lesson is a concrete discipline for reproducing that second architect's behavior on demand, under time pressure, in front of a skeptical audience.

---

## What's actually happening

### The method as a driven sequence

The whiteboard method is not a free-form conversation. It is a sequence with five phases, each with a defined output, and you drive it — you don't wait to be invited into the next phase.

```mermaid
flowchart TD
    P1["Phase 1: Scope + non-goals<br/>Output: in-scope list, non-goals, 2-3 NFRs on the board"]
    P2["Phase 2: Estimates aloud<br/>Output: QPS, storage, read:write ratio — the regime"]
    P3["Phase 3: API contract<br/>Output: 2-4 endpoints, params, response shapes"]
    P4["Phase 4: High-level design<br/>Output: coarse diagram + one write path + one read path narrated"]
    P5["Phase 5: Deep-dive<br/>Output: the 1-2 hard components, alternatives rejected, costs named"]
    P1 --> P2 --> P3 --> P4 --> P5
    CC["Constraint changes mid-session"] -.->|"return to Phase 1 aloud,<br/>trace the impact"| P1
```

**Every phase produces a visible artifact before you advance, and a constraint change sends you back to Phase 1 out loud — never to a frozen restart.**

**Phase 1: Scope clarification and non-goals.** Before you draw or estimate anything, pin the problem. "Design a notification system" contains a dozen different systems depending on what you ask: push to mobile? In-app bell? Email? SMS? Read receipts? Multi-tenancy? Does delivery order matter? Can notifications be lost? Each is a branch in the design tree. Clarify until you can write down: (a) what is in scope, (b) what is explicitly out — the non-goals — and (c) the two or three non-functional requirements that will govern every tradeoff. Non-goals are not admissions of failure; they are precision instruments. "We are not building a real-time presence indicator" closes off a large, expensive design branch and buys you the simpler path. Write the non-goals on the board and leave them there — you will refer back to them when a decision is challenged.

**Phase 2: Estimates, spoken aloud.** Back-of-envelope math is not about the exact number. It is about finding the regime: two hundred QPS and two hundred thousand QPS are different worlds, and the partitioning strategy, caching tier, and database choice all shift between them. Speak the math: "Assume a hundred million daily active users, ten percent post per day — ten million writes per day, roughly a hundred writes per second average; with a ten-to-one peak factor, call it a thousand. Reads are maybe fifty per write, so fifty thousand reads per second at peak." No calculator — powers of ten and comfortable rounding. The estimates answer: one machine or a hundred? Gigabytes or petabytes? Does the read:write ratio justify a cache? Write the numbers on the board next to the non-goals.

**Phase 3: API contract.** Before drawing the internals, define the surface the outside world sees — two or three endpoints, their parameters, their response shape. This forces two things. First, it confirms you and your listener agree on what the system does; if you define an endpoint they didn't expect, you find the misalignment before building around it. Second, it gives the internal design a north star: every component you draw has to serve the contract. If you can't trace a component back to an endpoint, question whether it belongs.

**Phase 4: High-level design.** Now you draw — deliberately coarse. Client, load balancer, app servers, primary store, maybe a cache. Then narrate one request end-to-end. Write path: POST /shorten hits the load balancer, routes to an app server, which generates an ID, writes the database, writes the cache, returns the short code. Read path: GET /r/{code} → load balancer → app server checks the cache, on a miss queries the database, returns the redirect. You are establishing the skeleton — components and data flows — before going deep on anything. Many candidates skip this and dive straight into the hard problem. That's a mistake: the high-level diagram is the map, the deep-dive is the territory, and without the map your audience is lost the moment you start discussing consistent hashing or write-ahead logs.

**Phase 5: Deep-dive on the one or two deciding components.** Every system has one or two components where the interesting engineering lives. URL shortener: ID generation and the read path at scale. Feed system: fan-out. Ride-hailing: geospatial matching. Chat: message ordering and delivery guarantees. Pick the hardest sub-problem — ideally the one the estimates surfaced — and go deep. This is where you earn the master tier: not just naming the tool (consistent hashing), but why you're reaching for it (range partitioning creates hot spots when short codes are accessed by recency), what it costs (resharding is operationally expensive, cross-node queries are harder), and how you'd manage the cost (virtual nodes reduce resharding pain; eventual consistency on analytics is acceptable because the contract established analytics latency is not critical).

### Thinking out loud — making the space visible

"Thinking out loud" is so common a phrase it has lost its meaning. What it actually requires is narrating three specific things most people keep private:

**Assumptions.** When you don't know a number, say so and state what you're assuming. "I'm assuming a ten-to-one read:write ratio — if it's actually fifty-to-one we'd invest more heavily in the caching tier." This is precision, not weakness. An assumption you name can be corrected; an assumption you hide becomes a bug in the design that only surfaces under scrutiny.

**Rejected alternatives.** For every significant component there is at least one other thing you could have done. Name it and reject it explicitly: "I could use a relational database here. I'm not, because the access pattern is pure key lookup — no joins, no complex queries — and the write volume makes row-level locking a bottleneck. The relational model buys us nothing and costs us horizontal scale." Rejecting an alternative explicitly demonstrates that you know it exists, evaluated it, and chose deliberately. This is the single biggest differentiator between a solid candidate and an outstanding one.

**Confidence levels.** Some parts of your design are certain; others are guesses. Say which is which. "I'm confident cache-aside works here — the read:write ratio is high and TTL invalidation is acceptable because link destinations don't change. I'm less certain about shard count — that depends on write growth, and I'd instrument it and revisit after six months of production data." Calibrated confidence is a senior skill: false certainty about everything is a junior mistake, and so is uncertainty about everything. The master tier knows which decisions are load-bearing and which are revisable.

> **Common misconception:** "Thinking out loud" means narrating everything you know about every component. It doesn't — it means narrating the *decision structure*: the assumption, the rejected alternative, the confidence level. A stream of trivia about Redis internals is noise; "I chose cache-aside over write-through because mutations are rare" is signal.

### The running cost commentary

Every scaling move has two sides: what it buys and what it surrenders.

| Move | Buys | Surrenders |
|---|---|---|
| Caching layer | Read latency, read throughput, reduced load on primary store | Staleness up to TTL / invalidation complexity |
| Message queue | Decoupling, burst absorption | Write-path latency (producer returns before work is done); at-least-once delivery forces idempotent consumers |
| Sharding | Horizontal write scale, storage scale | Cross-shard query simplicity; resharding ops burden |

The running cost commentary means you say both sides every time, as a reflex. "I'm adding a Redis caching layer — that buys sub-millisecond read latency and cuts primary-store load by roughly ninety percent given our read:write ratio, but we accept up to TTL-length staleness on link metadata, which is fine because we established link destinations are immutable." Fifteen seconds. It demonstrates you understand consistency, tied the decision to the actual access pattern, and validated the tradeoff against the Phase 1 requirements. That is not padding — it is building trust.

### Adapting live when a constraint changes

A strong interviewer or design reviewer will change a constraint mid-session. "Now assume read-after-write consistency is required for all users." Or: "We now need a billion users instead of a hundred million." Or: "Actually, links can be mutated after creation." Each is a test of whether your design is understood or memorized. A memorized design freezes when the constraint changes. An understood design — where every component is anchored to a reason — can navigate.

The discipline: when a constraint changes, return to Phase 1 aloud. "Okay — read-after-write consistency required. Let me trace what that changes. It invalidates cache-aside as described, because a write to the primary followed by a read could hit a stale cache entry. To satisfy read-after-write I either write-through the cache on every mutation — feasible here because mutations are rare — or route reads immediately after writes to the primary, bypassing cache, via a sticky session or token. Let me think about which is simpler given our traffic shape..." You are narrating the impact analysis in real time. That is the skill. The specific answer matters less than demonstrating you can trace a constraint change through the architecture to its consequences.

### Pointing at the single most likely bottleneck

Every design at a given scale has one component that fails first. Naming it before it bites is a sign of experience — not pessimism, but the practical art of knowing where to put the monitoring, the runbooks, and the headroom.

The bottleneck is usually the component with the most traffic, the most stateful coordination, or the most expensive failure mode. In a heavily read-biased system at moderate scale, it is often the database read path. In a fan-out write system, queue depth and consumer lag. In a geospatial matching system, the hot region where demand spikes and supply is thin.

Say it explicitly at the close: "The component I'd watch most carefully is the database write path. At a thousand writes per second we're well within single-leader capacity, but a tenfold viral-growth spike would build replication lag on followers and could saturate leader throughput. I'd instrument replication lag from day one and have a playbook ready for horizontal write sharding if lag consistently exceeds five seconds during peak." That is a complete, actionable statement: component, metric, threshold, escalation plan.

### The hardest judgment — knowing when the simple design is already right

The master tier is not defined by reaching for the most complex tool. It is defined by knowing when not to. A system handling five hundred QPS, with three engineers and six weeks to production, does not need Kafka, consistent hashing, or multi-region active-active replication. It needs Postgres, a small Redis cache, a few app servers behind a load balancer, and a well-indexed schema.

> **Common misconception:** More architecture signals more seniority. In reality over-engineering is *more* common at the advanced level than at the beginner level — advanced practitioners know the complex tools and feel the pull to use them. Reviewers read an unjustified Kafka cluster as inexperience, not sophistication.

The discipline is: justify every component against the estimates. "We said write volume is a hundred per second. A single well-provisioned Postgres instance handles tens of thousands of writes per second. There is no problem here for sharding to solve. I'm explicitly declining to add it." Explicitly declining is as important as explicitly adding — it proves the design is intentional in both directions.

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
Fix: nothing goes on the board until you have said out loud what problem it solves and what it costs. If you catch yourself drawing silently, stop, name the component, and give the two-sided sentence before continuing.

**Pitfall 2: Waiting to be driven instead of driving**
The tell: you pause after each phase and look at the interviewer or reviewer, waiting for a prompt to continue.
Fix: own the sequence. After Phase 1 say, "Let me estimate before I draw anything." After Phase 2 say, "Let me sketch the API contract." You set the pace. The reviewer's job is to redirect or probe, not to pull you forward.

**Pitfall 3: Over-building the simple case**
The tell: you reach for sharding, Kafka, and a multi-region active-active topology for a system your own estimates say handles two hundred writes per second and can tolerate a few minutes of downtime.
Fix: after estimating, ask explicitly whether the simple design — one or two app servers, a single primary database, a small cache — already satisfies all the non-functional requirements. If it does, say so and defend it: "I'm explicitly not adding a message queue — the write volume is well within synchronous handling capacity, and async processing would introduce delivery complexity the numbers don't justify."

**Pitfall 4: Not adapting when a constraint changes**
The tell: when the interviewer changes a constraint, you either ignore it ("yeah, that's fine") or freeze and reach for a completely different memorized design.
Fix: return to Phase 1 aloud. Say which non-functional requirement has shifted, trace the impact through the design component by component, and identify the minimum surgical change that satisfies the new constraint. You are demonstrating impact analysis, not redesigning from scratch.

**Pitfall 5: Defending by authority instead of by tradeoff**
The tell: "We use Cassandra because that's what Netflix does." Or: "Consistent hashing is the industry standard for this."
Fix: every defense has to be rooted in your estimates and your non-functional requirements. "We use a hash-partitioned store because the access pattern is pure single-key lookup at a write volume that exceeds single-node capacity, and the data model has no cross-entity queries requiring range scans." That is a defense. Citing authority is not.

**Pitfall 6: Naming the bottleneck only when challenged**
The tell: the bottleneck only comes up when the reviewer asks "what breaks first?"
Fix: build the bottleneck statement into the closing of every design, always. It signals production experience and pre-empts the most common probing question, which gives you narrative control.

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

---

## Check yourself

1. What are the five phases of the whiteboard method, and what visible artifact does each one leave on the board?
2. An interviewer changes a constraint mid-session ("reads must now be read-after-write consistent"). What is the disciplined response, step by step?
3. Give the two-sided "buys / surrenders" sentence for adding a message queue.
4. Your estimates show 200 writes/sec and tolerance for minutes of downtime. What does the master-tier move look like here, and what sentence do you say?
5. What four elements make a bottleneck statement complete and actionable?

<details><summary>Answers</summary>

1. (1) Scope + non-goals → in-scope list, non-goals, and 2-3 non-functional requirements written on the board; (2) estimates aloud → QPS/storage/ratio numbers on the board; (3) API contract → 2-4 endpoints with params and response shapes; (4) high-level design → coarse diagram plus one narrated write path and one narrated read path; (5) deep-dive → the one or two hard components with rejected alternatives and stated costs.
2. Return to Phase 1 aloud: name which non-functional requirement shifted, trace its impact through the design component by component (e.g., it invalidates cache-aside because a read after a write can hit a stale entry), then identify the minimum surgical change (write-through on mutation, or route post-write reads to the primary) — impact analysis, not a redesign from scratch.
3. A queue buys decoupling and burst absorption; it surrenders write-path latency (the producer returns before the work is done) and introduces at-least-once delivery, which forces idempotent consumers.
4. Explicitly decline complexity: "A single well-provisioned Postgres instance handles tens of thousands of writes per second — there is no problem here for sharding (or Kafka) to solve, so I'm explicitly declining to add it." Declining out loud is as important as adding out loud.
5. The component, the metric to watch, the threshold for concern, and the escalation/redesign plan — e.g., "watch the DB write path; instrument replication lag; worry if it exceeds 5s sustained at peak; playbook ready for write sharding."

</details>

---

## TL;DR

- Drive a fixed five-phase sequence — scope/non-goals → estimates aloud → API contract → coarse high-level design → deep-dive on the 1-2 deciding components — and never wait to be pulled forward.
- Nothing goes on the board silently: every component gets a spoken problem it solves and a spoken cost.
- Narrate the three private things: assumptions ("I'm assuming 10:1 reads"), rejected alternatives ("not Postgres, because..."), and confidence levels (certain vs. revisable).
- Estimates find the *regime*, not the exact number — one machine or a hundred, gigabytes or petabytes — and every later component must be justified against them.
- Every scaling move gets the reflex sentence: "buys X, surrenders Y" (cache: latency for staleness; queue: decoupling for write latency + idempotency burden; sharding: write scale for cross-shard simplicity).
- When a constraint changes mid-session, return to Phase 1 aloud and trace the impact — minimum surgical change, not a memorized redesign.
- Close every design by naming the bottleneck: component + metric + threshold + escalation plan.
- Knowing when the simple design is already right — and declining complexity out loud — is the master-tier move; over-engineering is the advanced-tier failure mode.
- Defend by tradeoff rooted in your own estimates and NFRs, never by authority ("Netflix does it").
