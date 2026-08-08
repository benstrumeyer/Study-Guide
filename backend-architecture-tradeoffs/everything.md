Backend Architecture Tradeoffs. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/high-level-lesson.md)
5. [What A Tradeoff Is](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/lessons/L01-what-a-tradeoff-is.md)
6. [The Recurring Decisions Map](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/lessons/L02-the-recurring-decisions-map.md)
7. [Criteria And Constraints](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/lessons/L03-criteria-and-constraints.md)
8. [Options Vs Criteria Matrix](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/lessons/L04-options-vs-criteria-matrix.md)
9. [Reversibility Blast Radius Adr](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/lessons/L05-reversibility-blast-radius-adr.md)
10. [The Ship Faster Vs Harden Dial](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/lessons/L06-the-ship-faster-vs-harden-dial.md)
11. [Structure Coupling Conway](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/lessons/L07-structure-coupling-conway.md)
12. [Data Consistency Delivery](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/lessons/L08-data-consistency-delivery.md)
13. [Build Buy Tenancy Migration](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/lessons/L09-build-buy-tenancy-migration.md)
14. [The Defensible Architecture Case](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/lessons/L10-the-defensible-architecture-case.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/backend-architecture-tradeoffs/dictionary.md)


Part 1. Index.

Backend Architecture Tradeoffs.
Evaluate options before committing; know what to cut to ship and what to harden with time.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what a tradeoff is
L02: the recurring decisions map
L03: criteria and constraints
L04: options vs criteria matrix
L05: reversibility blast radius adr
L06: the ship faster vs harden dial
L07: structure coupling conway
L08: data consistency delivery
L09: build buy tenancy migration
L10: the defensible architecture case


Part 2. Rubric.

Backend Architecture Tradeoffs, Evaluating Before You Commit.

Self Assessment Rubric (1, 10).

Rate yourself by what you can do on demand, under pressure, without Googling the framework, not by what you've read or could reconstruct with an hour of prep. The levels are capability anchors, not knowledge checklists. Be honest: inflating your score just means you study the wrong things next.


Part 3. Concepts.

Backend Architecture Tradeoffs, Evaluating Before You Commit.

A guided ladder from first principles to architect level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle, a small deliverable that forces you to do the thinking, not just read about it. Work them in order; every rung assumes the vocabulary of the ones below it.

Rung 1, Beginner There Is No Best, Only Fit.

Cluster: What an architecture tradeoff actually is

Every architectural choice is a purchase: you hand over something of value to receive something else. "Should we add a cache?" is not a question with a correct answer, it is a question about your specific load, team size, budget, deadline, and risk tolerance. "It depends" is not a dodge; it is the answer, and your job is to decode what it depends on. Learning to separate functional requirements (what the system must do) from non functional requirements, the ilities: scalability, reliability, maintainability, operability, is the first move. Learning to tell a preference ("I like Redis") from a decision ("we need sub 5ms reads at 50k RPS and our DB can't do it") is the second.

Handle: Take one familiar backend choice, for example, "should we add a cache?", and write a half page note listing what it buys (latency, throughput, reduced DB load, cost savings at scale) and what it costs (cache invalidation complexity, stale data risk, ops overhead, another moving part to fail). For each side, state the specific conditions under which that side dominates. No recommendation yet, just the two columns.

Rung 2, Beginner The Map of Recurring Decisions.

Cluster: A guided tour of the decisions that appear on nearly every backend

Before you can evaluate well, you need to recognize what you're evaluating. A small set of decisions recurs across nearly every backend system: monolith vs microservices, synchronous vs asynchronous communication, SQL vs NoSQL, strong vs eventual consistency, cache or not, REST vs gRPC vs GraphQL, build vs buy, single tenant vs multi tenant. For each, there is a plain English version of what is actually being chosen (not just the buzzwords) and a characteristic symptom, the smell that signals the decision is now live on the table rather than theoretical.

Handle: Produce a one line per decision cheat sheet for the 10 recurring decisions above. Each entry has three fields: the decision name, the plain English question it answers (e.g., "Where does code boundary == team boundary?"), and the smell that signals it needs to be decided now rather than deferred (e.g., "two squads are stepping on each other's deploys").

Rung 3, Novice Surfacing the Real Criteria.

Cluster: Deciding on evidence instead of vibes

Most bad architecture decisions are made against requirements nobody actually checked. The work at this rung is elicitation: turning "it needs to be fast" into a latency budget, "it needs to scale" into a peak RPS number, "the team is small" into a headcount and average tenure. Hard constraints are binary, miss them and the option is off the table. Soft preferences are weighted, they shift the score but don't disqualify. Non goals are as important as goals: explicitly stating "we are not optimizing for sub 100ms reads at this stage" prevents a team from gold plating the wrong dimension. The failure mode here is optimizing for a requirement nobody actually has.

Handle: Write a weighted criteria sheet for a real or sample decision. Include 5, 8 named criteria, each marked either hard constraint (with the threshold that disqualifies an option) or weighted preference (with a numeric weight that makes the relative importance explicit). Add at least one explicit non goal. The criteria sheet should be specific enough that two engineers using it would score the same option the same way.

Rung 4, Novice Comparing Options Against Criteria.

Cluster: The comparison method itself

Given real criteria, the next discipline is generating and comparing genuine options, not just the first idea versus doing nothing. Good comparison always includes at least three options: the obvious choice, a simpler alternative, and the "do nothing / keep what we have" baseline. Each option is scored against each weighted criterion, with a one line justification per cell and a confidence flag (is this a known fact, a reasonable estimate, or a guess?). Assumptions must be explicit because they are where options get unfairly promoted. Spiking, a time boxed experiment to retire a single critical unknown, converts guesses to facts before the decision locks. Analysis paralysis is real; timebox the evaluation.

Handle: Build a decision matrix: options as columns, weighted criteria from Rung 3 as rows. Score each cell, write one justification line, and flag confidence (high / medium / guess). Sum the weighted scores to reach a provisional pick. Add one row at the bottom: the single experiment (spike) that would most change the answer, and what you'd do if the experiment went each way.

Rung 5, Intermediate One Way Doors, Blast Radius, and the Decision Record.

Cluster: The evaluation method capstone

Not all decisions deserve the same rigor. Two way doors, cheap to reverse choices, can be made quickly, tried, and unwound if wrong. One way doors, choices that are expensive or impossible to undo, demand more deliberation before committing. The blast radius of a wrong choice quantifies the damage if you have to live with it: a bad column name is low blast radius; a bad sharding key is catastrophic. Second order effects matter too: the decision forecloses certain futures and opens others. Cost of delay (waiting for more information) must be weighed against cost of being wrong (locking in a bad choice). All of this gets written into an Architecture Decision Record (ADR), a short document capturing context, options considered, the decision made, the consequences accepted, and the conditions that would force a revisit.

Handle: Author a complete ADR for a decision from the previous rungs. Classify it explicitly as a one way or two way door and justify the classification. State the blast radius if the decision is wrong. List 2, 3 trigger conditions, specific observable events, that would reopen the decision for revision.

Rung 6, Intermediate The Dial: Cut to Ship vs Harden With Time.

Cluster: The two dials made explicit and general

Every implementation decision has a dial: how much hardening to invest now versus how much to defer in exchange for shipping faster. The MVP cut accepts deliberate technical debt, known shortcuts taken consciously, with the intent to pay them down. Accidental debt (shortcuts taken without awareness) is not a dial position; it's a loss. The reversibility test governs what's safe to defer: anything cheap to add later can wait; anything whose absence bakes a constraint into the system cannot. Deliberate debt must be tracked, a brief register entry noting what was deferred, the risk it carries while deferred, and the trigger that forces paydown, so it remains a loan and does not become a default.

Handle: For one decision, write two paired specs: a ship faster cut and a hardened version. Then write a tracked debt register entry for the cut: what's deferred, the specific risk it carries, and the concrete trigger (metric threshold, event, deadline) that forces paying it down. Add a one paragraph defense of which dial position you'd choose right now, given a stated deadline, headcount, and risk tolerance.

Rung 7, Advanced Structure, Coupling, and Conway.

Cluster: Applying the method to system shape

Now the evaluation method meets the biggest structural decisions. Monolith vs modular monolith vs microservices is not primarily a technology choice, it is a coupling and team topology choice. Where you draw service boundaries determines transaction boundaries, failure domains, deployment independence, and organizational cognitive load. Conway's Law is not a suggestion: your architecture will reflect your communication structure whether you plan it or not, so you might as well plan it. Synchronous request/response creates temporal coupling; asynchronous queues and events decouple availability but introduce delivery guarantees and ordering complexity. API style (REST, gRPC, GraphQL) is a coupling decision: gRPC tightens contracts, GraphQL loosens them for clients, REST sits between. Each of these has a ship faster cut (start in a modular monolith, extract later) and a hardened distributed version.

Handle: Produce a service boundary proposal for a sample domain (3, 5 services). Justify each boundary from team topology and coupling analysis. Specify sync vs async per interaction type and name the API style with a reason. Provide a ship faster cut (modular monolith, same codebase, separated modules) alongside the hardened distributed version, and state the trigger that graduates from one to the other.

Rung 8, Advanced Data, Consistency, and Delivery Guarantees.

Cluster: The hardest to reverse layer

The data model is the most expensive one way door in most systems. Storage technology (relational, document, column family, graph, time series, search index) is hard to swap after data accumulates. The consistency model, strong, read your writes, monotonic read, eventual, is a contract with the application layer; loosening it later is often easier than tightening it. CAP theorem is the academic framing; PACELC is the operational reality: even when partitions are absent, there is a latency consistency tradeoff. Partitioning and sharding affect not just scale but query patterns, hot spot risk, and the cost of resharding. Caching is a consistency decision as much as a performance one: every cache has an invalidation strategy, and that strategy has failure modes. Idempotency and delivery guarantees (at most once, at least once, effectively exactly once via outbox pattern and dedup keys) protect correctness across retries and failures.

Handle: Design the data and consistency plan for a specific feature. Choose a storage technology and justify it. Specify the consistency model per data class (e.g., user profile vs event log vs inventory count). Choose a partition/shard key and explicitly name its hot spot risk and resharding cost. Propose a cache and its invalidation strategy. Define an idempotency scheme for the feature's critical write. Each element gets a ship faster cut and a hardened version.

Rung 9, Expert Build vs Buy, Tenancy, and Safe Migration.

Cluster: The decisions that are mostly business and operations

Build vs buy is an architecture decision that masquerades as a procurement decision. The real variables are total cost of ownership over the expected horizon (not just licensing vs engineering time), vendor lock in and the cost of exit, and whether the capability is a differentiator (worth owning) or undifferentiated heavy lifting (worth buying). The right answer is sometimes "neither, don't do this feature yet." Multi tenancy models, pool (shared infrastructure, logical isolation), silo (per tenant infrastructure), and bridge (shared compute, isolated storage), trade isolation, blast radius, and cost against each other in ways that are extremely expensive to change after customers are on board. Safe migration is the skill of changing your mind about a data model or service boundary without downtime or data loss: expand contract (parallel change) migrations, dual writes during transition, backfill jobs, shadow reads, and feature flagged cutovers with rollback paths.

Handle: Write a build vs buy memo for a concrete capability (e.g., search, auth, payments, notifications). Include a TCO estimate over a 3 year horizon, a lock in and exit cost analysis, and a recommendation with explicit assumptions. Then write an expand contract migration plan for one schema or service boundary change: step by step, with the old path and new path running simultaneously, a backfill strategy, and a rollback step at each stage.

Rung 10, Master Making and Defending the Whole Case.

Cluster: Synthesis at architect level

The final rung is not a new technique, it is the ability to compose everything below into one coherent design without local optima that fight each other. Individual decisions that each look correct can combine into a system that is collectively fragile, expensive, or unmaintainable. Sequencing matters: decisions with more dependencies and less reversibility must be made first; decisions that are cheap to revisit can wait. The evolutionary architecture mindset replaces prediction with fitness functions, measurable properties the system must maintain as it changes, and designs for change rather than designing for a forecasted steady state. Stakeholder dynamics are real: dissent that surfaces late is more expensive than dissent that surfaces during design review, so psychological safety in the room is an architecture input. Knowing when good enough is right, resisting the urge to reach for the hardened version when the two way door cut serves the moment, is a senior judgment call, not a shortcut.

Handle: Produce an end to end architecture decision dossier for a non trivial system of your choosing. It should contain: a weighted criteria sheet (Rung 3), the major decisions each as a mini ADR with its dial position (Rungs 5, 9), an explicit statement of how the decisions cohere (where they support each other, where they create tension), a reversibility ordered roadmap (which decisions lock in first and why), the explicitly accepted risks and tracked debt, and a concise written defense, 3, 5 paragraphs, that you could present in a design review to skeptical peers and executives.


Part 4. High Level Lesson.

Backend Architecture Tradeoffs, Evaluating Before You Commit.

Backend architecture is not a search for the "best" design, it's a discipline of naming what you're trading and matching that trade to your actual situation: your load, your team, your budget, your deadline, your risk tolerance. This lesson takes you from the first mental move ("it depends, on what?") up to composing an entire defensible architecture you could present to skeptical engineers and executives. By the end you'll be able to: recognize the 10 decisions that recur in nearly every backend system; extract real criteria instead of vibes; run a rigorous head to head comparison; calibrate how much analysis a decision deserves by how reversible it is; consciously dial between shipping fast and hardening for production; draw service boundaries that match your team's shape; choose consistency and delivery guarantees per data class; navigate build vs buy, tenancy, and safe migration; and finally, compose all of it into one coherent, defensible case.

The ten levels build on each other. Levels 1, 2 give you the mental move and the map of the terrain. Levels 3, 5 give you the evaluation method itself (criteria becomes comparison becomes reversibility calibrated record). Level 6 adds the conscious dial between cutting scope and hardening. Levels 7, 9 apply everything to the three hardest domains, system structure, data, and business/ops decisions (build vs buy, tenancy, migration). Level 10 is synthesis: composing everything into a single coherent, defensible design.

How to use this lesson: Read it top to bottom once to get the whole arc, then come back to individual levels when you're facing a live decision, each level tells you exactly what to produce (a "Handle", a concrete artifact) to prove you can actually do the thinking, not just recognize the vocabulary. Ask me to go deeper on any level, walk through a worked example again, or quiz you Socratically on the pitfalls, that's what the rest of this conversation is for.

The 10 Level Map.

Level 1, There Is No Best, Only Fit.

Capability: You understand every architecture choice is a tradeoff, not a ranking. You can explain that "it depends" is only useful once you name what it depends on. You separate functional requirements (what the system must do) from non functional ones (the ilities), and a preference from a defensible decision.

Concepts in this cluster: architecture tradeoff, functional vs. non functional requirements (the ilities: scalability, availability, reliability, maintainability, operability, security, performance, testability, cost), constraint vs. requirement, preference vs. decision, the five drivers (load, team, money, deadline, risk tolerance).

Teaching

Every architectural choice is a purchase, you hand over something of value to get something else. "Should we add a cache?" isn't a question with a correct answer; it's a question about your specific situation. "It depends" is not a dodge, it's the correct answer, incomplete until you finish the sentence: it depends on load, team size, budget, operational maturity, deadline, and risk tolerance.

Split what you're optimizing for into two categories. Functional requirements describe behavior, "a user can submit an order", and are testable pass/fail. Non functional requirements (the " ilities") describe how well the system behaves: scalability (handles more load), availability (up when needed), reliability (correct results consistently), maintainability (a new engineer can change it), operability (on call can debug it at 2am), security, performance, testability, cost. Most bad architecture decisions are bad requirements in disguise, an engineer adds Kafka not because the system needs async delivery but because Kafka is interesting, and no explicit non functional requirement ever justified the complexity.

Constraints are different from requirements: a requirement says "we want high availability"; a constraint says "we have one engineer, no on call rotation, $500/month." Constraints narrow the solution space before you compare anything, they're binary, not something you optimize toward.

The sharpest habit to build is asking: is this a preference or a decision? A preference ("I like Redis") is not tied to the situation. A decision ("we need sub 5ms reads at 50k RPS and our DB can't do it") is checkable against stated criteria. Preferences masquerading as decisions are everywhere, including in yourself.

The five factors that most often tip the scale: load (volume and pattern, bursty vs. steady, read vs. write heavy, not just peak), team (a two person team cannot operate a Kubernetes cluster, and most "best practice" advice online assumes a bigger, more specialized team than yours), money (build cost and run cost, a technically superior option that costs 3x more isn't superior for an 18 month runway startup), deadline (which cuts are safe to defer vs. which create one way doors, Level 6 formalizes this), and risk tolerance (a hobbyist project and a healthcare system absorb very different failure modes).

The workflow: (1) name the choice as a concrete fork, not a fuzzy category; (2) fill the BUYS column with concrete, mechanism level entries (not "better performance" but "lower read latency on user profiles because cache hits are sub millisecond vs. 8 12ms from Postgres"); (3) fill the COSTS column just as concretely (not "complexity" but "a new operational dependency we provision, monitor, and wake up for at 2am"); (4) name the conditions under which each side wins, this is what turns "it depends" from a shrug into a guide; (5) check those conditions against your actual situation. The winner isn't "the best", it's the better fit.

Watch for: stopping at "it depends" without naming the "on what"; filling BUYS generously and COSTS meagerly for your preferred option (fix: write COSTS first, get a second opinion from someone with a different preference); generic entries that sound credible but carry no information ("complexity" isn't a cost, "a new failure mode where cache and database diverge, producing intermittent wrong data that's hard to reproduce" is); treating constraints as if they were requirements you could optimize; and anchoring on whatever architecture you read about most recently.

Prove it: Take one familiar backend choice ("should we add a cache?") and write a half page tradeoff note: BUYS column, COSTS column, and the specific conditions under which each side dominates. No recommendation yet, just the two columns and the conditions.

Level 2, The Map of Recurring Decisions.

Capability: You can name and plainly explain the decisions that come up on nearly every backend, state in plain English what's actually being chosen, and name the one symptom that signals each is live on the table right now.

Concepts in this cluster: the ten recurring forks, monolith vs. service decomposition, sync vs. async communication, SQL vs. NoSQL, strong vs. eventual consistency, cache or not, REST vs. gRPC vs. GraphQL, single vs. multi tenant, build vs. buy, stateless vs. stateful services, vertical vs. horizontal scaling, plus the underlying structure (a scarce resource, two strategies trading against it, a context that decides which trade is acceptable) and the idea of a "default you get if you don't decide."

Teaching

Every recurring decision has the same shape: a scarce resource (latency, developer time, operational complexity, money, consistency, deployment independence), two strategies that trade against each other across it, and a context that determines which trade is acceptable. Naming the resource converts "it depends" into "it depends on how much deployment independence we need relative to how much operational complexity we can absorb."

1. Monolith vs. service decomposition, really about who can deploy what without coordinating with whom. Monolith: everything ships together, deployment coupling becomes organizational coupling. Decomposed: independent deploys, but now you pay for network calls, partial failure, distributed tracing. Smell: a "coordination tax", a recurring release freeze ritual. Default: monolith, which is fine until the coordination tax exceeds the operational cost of a seam.

2. Sync vs. async communication, whether the caller blocks. Sync chains couple availability (if B is slow, A is slow); async decouples in time but the caller no longer knows when, or whether, work completed. Smell: latency stacking up across chained sync calls, or a downstream failure taking down an operation the user didn't need to wait for. Default: synchronous HTTP.

3. SQL vs. NoSQL, not "old vs. new." Relational gives enforced schema, arbitrary joins, ACID transactions, decades of tooling, right when access patterns aren't fully known upfront. Document/NoSQL gives flexible schema and horizontal scale, at the cost of you doing the denormalization work and paying write amplification. Smell: a five table join running slow, or a JSON blob awkwardly living in a TEXT column. Default: Postgres/MySQL, a good default for most cases.

4. Strong vs. eventual consistency, whether every reader sees the latest write immediately. Strong consistency requires coordination (leader, quorum, 2PC), the price of correctness for bank balances, inventory counts. Eventual buys throughput and availability for data that tolerates staleness (view counts, like counts). The mistake is applying one model globally, never apply consistency to "the system," always to a specific datum. Smell: two users modifying the same record concurrently, or adding read replicas to a hot table. Default: whatever your DB gives you on a single node, which quietly becomes eventual the moment you add a read replica.

5. Cache or not, trading memory and invalidation complexity for latency and reduced origin load. The real question isn't "cache or not" but "cache what, at which layer, with what TTL, and how does invalidation work?" Phil Karlton's quip about cache invalidation being one of the two hard problems in CS is funny because it's true, a cache that invalidates wrong is faster and wrong. Smell: the same expensive query at the top of the slow query log repeatedly. Default: no cache, correct until repetition makes it expensive.

6. REST vs. gRPC vs. GraphQL, a contract format and transport decision that determines who controls the contract and how versioning works. REST: universal, no enforced schema by default, easy over/under fetching. gRPC: schema enforced at compile time via, fast binary serialization, streaming, but browsers can't speak it directly. GraphQL: client specifies exact shape needed, eliminating over/under fetching, at the cost of harder caching and N+1 query risk. Smell: a mobile app making five round trips to assemble one screen (GraphQL), or JSON serialization showing up in an internal service profiler (gRPC). Default: REST over JSON.

7. Single vs. multi tenant, whether each customer gets an isolated deployment or shares infrastructure with logical isolation (a tenant id column). Single tenant: total isolation, doesn't scale operationally past a handful of customers. Multi tenant: efficient, but a bug in isolation logic is a catastrophic security failure, and a noisy neighbor degrades everyone. Smell: an enterprise prospect asking "how is our data isolated?" Default depends on origin story, B2C defaults multi tenant, enterprise B2B defaults single tenant.

8. Build vs. buy, whether to solve a problem with custom code or a managed/commercial service. The right question: "is this a core differentiator, or infrastructure?" Authentication, PDF generation, email delivery are rarely differentiators, buy them. The mistake is counting only the build cost and forgetting the ongoing operational tax that "build" installs. Smell: someone proposing to build a "simple version" of something with mature existing solutions. Default: engineers default to building, because building is what engineers enjoy, buying requires someone to push back.

9. Stateless vs. stateful services, whether an instance holds per request state in memory. Stateless scales horizontally without coordination, any instance can serve any request. Stateful (WebSockets, live match state, collaborative editing) binds a client to an instance. Advice: push state external wherever possible; reserve stateful for genuine low latency in memory needs. Smell: a real time feature where the server needs to "remember" something between messages. Default: stateless for most HTTP services.

10. Vertical vs. horizontal scaling, bigger machine vs. more machines. Vertical is operationally simple but has a finite, nonlinearly priced ceiling. Horizontal has no fixed ceiling but requires the app to be architected for it (stateless, sharded). Closely tied to number 9, stateless services are the forcing function that makes horizontal scaling tractable. Smell: a single instance pegged at CPU/memory saturation during peak. Default: vertical initially.

Pitfalls: treating these ten as independent when they couple tightly (microservices forces the sync/async question and the API style question; horizontal scaling pushes you toward stateless); trying to decide all ten upfront on a greenfield project (most can be deferred safely, Level 5 gives you the triage); trusting a smell as proof rather than a heuristic (rule out simpler explanations like a missing index first); assuming "buy" is automatically cheaper (compute real TCO for both); and applying one consistency model everywhere instead of per datum.

Prove it: Produce a one line per decision cheat sheet for the ten recurring decisions: decision name, the plain English question it answers, and the smell that signals it's live right now rather than theoretical.

Level 3, Surfacing the Real Criteria.

Capability: You can interview a stakeholder or read a brief and extract actual criteria instead of vibes, turning "it needs to be fast" into a latency budget, distinguishing hard constraints from soft preferences, and stating explicit non goals.

Concepts in this cluster: functional requirement vs. quality attribute, hard constraint vs. weighted preference, threshold, non goal, phantom requirement (cargo culting, resume driven development, premature scale anxiety), stakeholder map, criteria sheet.

Teaching

Architecture decisions almost never hinge on functional requirements, any reasonable architecture can implement most behaviors. They hinge on quality attributes, because a quality attribute rules out whole families of approaches at once. "Latency under 50ms at p99" eliminates any path requiring a synchronous round trip to a geographically distant database.

Not all criteria are equal. A hard constraint is binary, if a solution fails it, it's disqualified no matter how well it scores elsewhere (GDPR data residency; a regulatory 24 hour opt out propagation window). A weighted preference is a spectrum where more is better, scored and summed. Conflating the two is dangerous: treat a compliance requirement as a preference and you might pick an option that scores 9/10 overall but is legally disqualified.

A criterion without a threshold is not a criterion. "Low latency" is a direction; "p99 under 200ms at 5,000 RPS, measured at the load balancer" is testable. Adding thresholds forces two useful conversations: where did this number come from (user research? regulation? competitive benchmark?), and is it actually binding (if stakeholders shrug at 400ms too, it's a soft preference, not a hard line).

Non goals are load bearing, not an afterthought. "We are not optimizing for multi region active active availability in v1" is a real architectural decision that needs to be written down, it prevents scope creep and records a deliberate bet.

The most common failure isn't a missing criterion, it's a phantom one. Sources: cargo culting ("Netflix uses Kafka, so we need Kafka"), resume driven development (the engineer shapes criteria toward technology they're excited about), and premature scale anxiety ("we might have a million users someday", designing for that when you have a hundred). The cure: for every criterion, ask "what breaks if we miss this, who is harmed, and by how much?" If you can't answer concretely, it's probably phantom.

The workflow: name the decision in one sentence (if it needs "and," you have two decisions); walk the stakeholder map (product, the team that builds it, the team that operates it, finance, security/compliance, downstream teams); interview, don't survey, ask "what would cause you to say this was wrong a year from now?" and write their exact words before translating to engineering language; sort what you heard into functional vs. quality; write a threshold for every quality attribute, replacing every direction word ("fast," "scalable," "reliable," "cheap," "maintainable") with a number; classify each as hard constraint or weighted preference with an honest weight; write at least two specific non goals; get the sheet reviewed by an engineer and a non engineer before you look at any options; and freeze the sheet, no adding criteria once evaluation starts.

Pitfalls: writing criteria after you've already decided (symptom: every threshold conveniently includes your preferred option, fix: write criteria before naming candidates); using direction words with no number attached; missing actual decision makers (compliance/finance blocking a choice on a criterion nobody surfaced); giving every weighted preference the same weight (forces no differentiation, force at least one 5 and one 1); phantom criteria from scale anxiety (replace "must support 10M users" with a reversibility criterion: "must not make scaling catastrophically difficult if growth justifies it"); no non goals, or vague ones that resolve no real argument; and treating the sheet as permanent rather than archiving it into the ADR (Level 5) and revisiting when circumstances change.

Prove it: Write a weighted criteria sheet for a real or sample decision, 5 to 8 named criteria, each marked hard constraint (with disqualifying threshold) or weighted preference (with numeric weight), plus at least one explicit non goal. It should be specific enough that two engineers using it would score an option the same way.

Level 4, Comparing Options Against Criteria.

Capability: You can run a structured comparison, generate at least three genuine options, score each against weighted criteria with every assumption labeled fact/estimate/guess, and know when to timebox a spike instead of researching forever.

Concepts in this cluster: decision matrix, anchor trap, confidence flag (H/M/L), spike, weighted total, provisional pick, hard constraint elimination, row by row scoring, criteria freeze.

Teaching

The anchor trap: the first option you seriously consider becomes the default, and everything else gets evaluated as a deviation from it rather than as a genuine alternative. In backend architecture the anchor is almost always whatever someone already built or read about last week. The decision matrix doesn't stop that option from winning, it stops it from winning by default.

Two failure modes dominate informal comparison: selective criteria application (you unconsciously ask "but can it scale?" about the boring option and never about the exciting one, the matrix forces every option through every criterion), and confidence conflation (treating a measured fact the same as a guess). The confidence flag, H (measured/direct experience), M (strong indirect evidence), L (extrapolation/guess), separates the two and points you at the experiments that matter.

A decision matrix has options as columns (at least three: "do nothing," the simplest possible thing, and something that maximizes your highest weighted criterion, cap at five), weighted criteria as rows (from your frozen Level 3 sheet, never invent new criteria mid scoring), and cells containing a score (1 5), a one line justification, and a confidence flag. The weighted total, sum of score no weight per option, is not the decision; it's the structured opinion your current knowledge supports.

Wherever you wrote L, you've found a guess that could flip the outcome. Rank by impact (weight no potential swing); the single highest impact low confidence cell is your spike target, a small, timeboxed investigation (benchmark, PoC, expert conversation) that converts the guess into a fact. You don't spike everything, only the one thing that would most change the answer.

Timebox the whole exercise: 2 4 hours to draft a matrix, 1 2 days if a spike is genuinely needed. The provisional pick is explicitly provisional, "given what we know now, this scores best; here's the experiment that would change the answer."

Workflow: bring the frozen L3 criteria sheet; generate ≥3 options before scoring any of them; build the skeleton (options as columns, criteria as rows, weighted total row at bottom); score row by row (one criterion across all options, not one option across all criteria, prevents anchoring one option's score to another's); compute weighted totals; find the highest impact L cell and name the spike; write the provisional pick with caveats; hand the matrix to a skeptic and see if they'd change a score.

Pitfalls: building the matrix around a decision you've already made (weights conveniently match the preferred option's strengths, fix: generate options before looking at weights, have an outsider pick the winner blind); omitting "do nothing" (always include the current state as an explicit scored option); inventing criteria mid scoring to defend a score you don't like; treating all L cells as equally risky (compute weight no swing, only the top one or two matter before committing); analysis paralysis (the timebox isn't optional, if you can't reach a provisional pick in budget, you're avoiding a decision, not researching it); scoring column by column (anchors every score to the first one written); and running the hard constraint check after computing totals instead of as a pre filter (an option that fails a must have is not a candidate no matter its weighted score).

Prove it: Build a decision matrix, options as columns, weighted criteria from Level 3 as rows, each cell scored with a one line justification and confidence flag, weighted totals summed to a provisional pick, plus the single spike that would most change the answer and what you'd do given each result.

Level 5, One Way Doors, Blast Radius, and the Decision Record.

Capability: You classify any decision as a two way door (cheap to reverse) or one way door (expensive to reverse) and apply proportional rigor. You estimate blast radius, reason about second order effects, and write ADRs that a colleague can actually use.

Concepts in this cluster: two way door, one way door, blast radius (scope, depth, speed of propagation), foreclosed options/second order effects, cost of delay vs. cost of being wrong, Architecture Decision Record (title/context/decision/consequences/status plus door type/blast radius/trigger conditions), trigger conditions, rigor budget.

Teaching

A two way door: rollback cost is low (hours to days), blast radius is contained (one service/team/store), no external contracts depend on it. Examples: a logging library, an internal module structure. A one way door: reversal is expensive enough to affect the team's trajectory, high rollback cost, wide blast radius, external parties coupled to the outcome (client SDKs, documented APIs, a published event schema six teams consume). This is a spectrum, but polarizing it is a useful forcing function: classifying is really asking "if I'm wrong, what does fixing it cost?"

Blast radius has three dimensions: scope (how many systems/teams/customers are affected), depth (how deeply embedded the choice becomes, a feature flag is shallow, a denormalized model baked into 40 queries across 8 services is deep), and speed of propagation (how fast a wrong call becomes load bearing). Wider blast radius demands more certainty before committing.

The most underestimated dimension of a one way door isn't reversal cost, it's what the choice forecloses. Choosing a relational primary store forecloses trivial horizontal write sharding; you may not feel this for years, until you hit 50,000 writes/sec and are living in the consequence. Ask, for every one way door: "what can we no longer do easily once we walk through this?"

Every decision carries a temporal pressure too: cost of delay (value lost per week not deciding) versus cost of being wrong (cost if you decide now and it's wrong). For two way doors, cost of delay usually dominates, decide fast. For one way doors, cost of being wrong can be catastrophic relative to a short delay, invest in analysis, spike, consult stakeholders. This asymmetry is why senior engineers look "slow" on certain calls, they feel the asymmetry, where a junior engineer just sees paralysis.

The ADR (Michael Nygard's format, 2011) has five core sections, Title, Context, Decision, Consequences, Status, plus three fields this curriculum adds as essential: Door type (with rationale), Blast radius (scope/depth/propagation/foreclosed options), and trigger conditions, specific, observable events that would force the decision to be reopened. "If write throughput exceeds 20,000/sec for 72 hours" is a trigger; "if scale increases significantly" is not, no monitoring system could ever evaluate it. The trigger conditions field is what separates a live document from a tombstone.

Workflow: name the decision precisely ("we are deciding whether to X in order to Y"); classify the door (estimate reversal cost in engineering weeks, under 2 weeks scoped to one team is two way; over 8 weeks with coordinated cutover or external coupling is one way); set the analysis budget proportionally (half a day for two way, days to a week plus a spike for one way); map blast radius for the top 2 3 options; weigh cost of delay against cost of being wrong; draft the ADR leaving no section blank; review trigger conditions by asking "what would have to be true in six months for us to regret this?"; circulate for review (one way doors get 48 hours of comment, two way doors get FYI only); file it where future engineers will actually find it, co located with the code it governs.

Pitfalls: classifying everything as one way (paralysis dressed as rigor, force the engineering weeks estimate); classifying a genuinely one way decision as two way because reversal seems tractable in isolation ("we can always migrate later" said about a schema with live customer data and six dependent teams, do the blast radius analysis, don't just ask "can we undo this?" in a vacuum); writing ADRs no one reads (co locate with code, actually monitor the trigger conditions); ADRs with only positive consequences (a sales pitch, not analysis, name at least two genuine negatives); vague adjective form triggers; treating ADR review as a vote (distinguish stakeholder input, which catches blind spots, from stakeholder veto, the author is accountable); and skipping the ADR because "everyone in the room knows why" (the ADR is for the engineer who joins in 18 months, not the people currently in the room).

Prove it: Author a complete ADR for a decision from earlier levels. Classify it explicitly as one way or two way with justification, state the blast radius if wrong, and list 2 3 specific, observable trigger conditions that would reopen it.

Level 6, The Dial: Cut to Ship vs. Harden With Time.

Capability: You consciously set the dial between cutting scope to ship and hardening for production, and can defend the setting. You distinguish deliberate technical debt (a tracked loan) from accidental debt (silent, forgotten, and expensive when it detonates).

Concepts in this cluster: dial position, fast cut, hardened version, deliberate vs. accidental technical debt, the reversibility test applied to deferral, the five hardening dimensions (resilience, scale, security, observability, operability), debt register, trigger, flag day.

Teaching

Every decision sits on a fader between the thinnest functionally correct version and the version that handles production load, adversarial traffic, partial failure, and a 3am pager. The mistake isn't cutting corners, it's cutting them without noticing, discovering the fader position only when the cut corner collapses months later. The scaffolding analogy: scaffolding is not a mistake, it's deliberate temporary structure, labeled clearly, with a defined condition for when it comes down. Refusing scaffolding entirely (over hardening a feature that might die in beta) is the mirror failure.

Accidental debt is a fast cut nobody wrote down, a year later it's load bearing, the original context is gone, and replacing it is a major project because the cheap window closed unnoticed. Deliberate technical debt is a loan with documented terms: the principal (what you didn't build), the interest (the ongoing risk), and the trigger (the condition forcing paydown). The debt register is the mechanism that converts accidental into deliberate, writing the entry is the act of borrowing with awareness, not bureaucracy.

The reversibility test, applied to deferral: if I take the fast cut now, can I swap in the hardened version later without a flag day? High reversibility (hidden behind a stable interface, like / for a cache) becomes cut freely. Low reversibility (wire protocol, on disk format, public API shape, a schema with millions of rows) becomes harden earlier, because the fast cut may bake in a constraint the hardened version has to break.

The five hardening dimensions, useful because "harden" means different things to different people: resilience (retries, circuit breakers, bulkheads, graceful degradation), scale (throughput, connection limits, back pressure), security (auth, input validation, secret rotation), observability (structured logs, metrics, traces, alerting), operability (deploy safety, migration tooling, runbooks). You don't harden all five equally for every decision, a private beta feature needs security hardened early but can defer resilience; a background job processor needs resilience and operability early but can defer scale.

The dial position is a function of concrete constraints, not preference: time to market/competitive window, headcount and expertise (a two person team cannot run Kafka, sharded Postgres, and a service mesh simultaneously), blast radius (an experimental admin tool vs. a payment pipeline), data longevity (schema and migration tooling compound in value; a rate limiter can wait), and existing system maturity.

Workflow: name the decision precisely; write the hardened version first, this is the only way to know what a cut actually defers (skip this and you'll miss whole categories, usually observability and operability); apply the reversibility test to each component, sorting into safe to defer vs. risky to defer; write the fast cut, naming exactly what's omitted and the constraint accepted; write a debt register entry per deferred item (, the trigger must be measurable, not "when it becomes a problem"); write a one paragraph dial position defense naming the constraints, what you're accepting, and the revisit condition.

Pitfalls: writing the fast cut first (you won't know what you're deferring, always write hardened first, even if it costs 20 minutes you feel you don't have); vague triggers ("when we need to" guarantees the debt is never paid, every trigger must be a specific, measurable event); treating reversibility as binary rather than something that compounds, "we can always refactor later" ages badly as data and dependents accumulate, so ask "in 18 months with 10x data, how hard is the swap?"; writing a debt register nobody reads (it needs a home someone actually looks at, and a named owner, default to tech lead if unassigned); using "we had to move fast" as a defense with no named constraint (a real defense states the timeline, headcount, and what you'd have built differently with one more resource); hardening everything equally (waste disguised as rigor, calibrate to blast radius and data longevity); and omitting operability, the dimension most often cut and the one that causes the most pain later.

Prove it: For one decision, write paired specs, a ship faster cut and a hardened version, a tracked debt register entry (what's deferred, the risk, the measurable trigger), and a one paragraph defense of which dial position you'd choose right now given a stated deadline, headcount, and risk tolerance.

Level 7, Structure, Coupling, and Conway.

Capability: You evaluate system shape decisions end to end, monolith vs. modular monolith vs. microservices, service seams, sync vs. async, API style, and use Conway's Law prescriptively rather than being surprised by it. You price the operational tax of distribution honestly.

Concepts in this cluster: cohesion, coupling, the four structural options (monolith, modular monolith, microservices, distributed monolith), transactional boundaries and sagas/compensating transactions, sync vs. async interaction choice, REST/gRPC/GraphQL as coupling decisions, Conway's Law, Inverse Conway Maneuver, Team Topologies (stream aligned, platform, enabling, complicated subsystem), operational tax of distribution.

Teaching

Cohesion (how strongly things inside a module belong together) and coupling (how strongly a module depends on another's internals) run in opposite directions. The structural goal is always high cohesion within a boundary, low coupling across boundaries.

The four stops on the structural spectrum: the monolith (one artifact, in process calls, shared DB, fast to build, dangerous without discipline); the modular monolith (one artifact, but modules have enforced public APIs and own their data slice, most of the organizational clarity of microservices with almost none of the operational cost, and frequently the right starting point); microservices (independently deployed, own databases, network calls, buys independent deployability and isolated failure domains, but bills you immediately for service discovery, tracing, retries, network auth, deploy coordination); and the distributed monolith, the worst of both worlds failure where services are deployed separately but remain tightly coupled (shared database, coordinated deploys, synchronous call chains), the failure mode to avoid above all.

Transactional boundaries: inside one process/DB, wrapping operations in a transaction gets you atomicity for free. Across service boundaries, you don't, a failed payment after inventory is reserved needs a saga (a sequence of local transactions, each with a compensating transaction to undo it) rather than a distributed transaction. Rule of thumb: if two operations must succeed or fail together, they belong inside the same transactional boundary, almost always the same service or database. If you're drawing a boundary and the answer to "what breaks if this is only eventually consistent?" is "a core business invariant," the boundary is in the wrong place.

Sync vs. async encodes assumptions about time and coupling, not just implementation style. Sync is right when the caller genuinely cannot proceed without the response, the latency budget is tight, or the failure must surface immediately. Async is right when the caller can proceed without waiting, you want to decouple deployment/availability across a bounded context, or you need buffering against spikes. The risk of async: failure becomes invisible unless you build observability (queue depth alerts, dead letter queues, processing lag monitoring) from day one.

API style is a coupling decision, not a syntax preference. REST is contract light (loose coupling, wide tooling, but no enforced schema without OpenAPI), right for external APIs with diverse, uncontrolled clients. gRPC is contract heavy by design (the file is the contract; schema drift is impossible, but changing it requires coordinated regeneration), right for internal, performance sensitive service to service calls. GraphQL moves query complexity to the client to solve over/under fetching, right at a BFF (backend for frontend) layer aggregating multiple sources, not as a wholesale internal API replacement.

Conway's Law: your system's architecture will mirror your organization's communication structure whether you plan it or not. Fight it and you lose, three teams sharing one service will produce three competing design philosophies and a bottleneck; two services owned by one team will drift toward coupling because informal communication makes cross service shortcuts feel free. The Inverse Conway Maneuver: design the team structure you want first, and let architecture follow, form the team boundary, and the API contract will get enforced because the communication across it becomes formal. Team Topologies names four team types (stream aligned, platform, enabling, complicated subsystem) with different interaction modes; the architecture implication is to ask not just "is this a cohesive domain?" but "can one team own this completely, data, deploy, on call?"

The operational tax of distribution is real and often underpriced: service discovery, distributed tracing (a request touching five services produces five log streams needing correlation IDs and a trace aggregator), retry/timeout/circuit breaker logic, service to service authentication (mTLS, service accounts), schema versioning for async messages (Avro + Schema Registry), and deployment coordination across N artifacts instead of one. This is a minimum of several engineer months of platform work before microservices is production ready, which is exactly why starting as a modular monolith defers the tax until the seams are proven and the team is ready to own them.

Workflow: map the domain into candidate bounded contexts named with business verbs, not technical nouns; for each candidate boundary ask the transactional question (what must be atomic?) to see whether it can actually be split; check each boundary against team topology (can one team own the DB, contract, deploy, and on call?); for each cross boundary interaction choose sync or async explicitly; choose API style per interaction (external/diverse clients becomes REST; internal performance sensitive becomes gRPC; BFF aggregation becomes GraphQL); run the ship vs harden dial on each seam (fast cut = modular monolith with enforced code boundaries; hardened = separate deployable, own DB, async via queue, with an explicit upgrade trigger); write every deferred extraction into the debt log as a tracked loan.

Pitfalls: drawing boundaries around technical layers ("the database service," "the cache layer") instead of business capabilities, every context should be explainable in one sentence to a non technical stakeholder; making every boundary a microservice on day one before the operational bill has been budgeted; splitting services before splitting teams (one team owning two services will let them drift toward coupling through informal shortcuts); choosing sync everywhere because it feels simpler (availability compounds multiplicatively across a synchronous chain, five services at 99.9% each yields 99.5% overall, without anyone intending it); choosing async everywhere because it feels modern (eventual consistency is a contract that must be monitored, not a free pass, a silently down consumer on a payment step is a real incident); treating API style as taste rather than a coupling decision (version and contract test whatever you choose); and ignoring the distributed monolith tell, separately deployed services that still share a database or require coordinated deploys.

Prove it: Produce a service boundary proposal for a sample domain (3 5 services). Justify each boundary from team topology and coupling analysis, specify sync vs. async per interaction with reasons, name the API style with a reason, and provide a fast cut (modular monolith) alongside the hardened distributed version with the trigger that graduates one to the other.

Level 8, Data, Consistency, and Delivery Guarantees.

Capability: You reason fluently about the hardest to reverse layer. You choose storage and consistency per data class on the merits, design partition keys with hot spot and re shard risk in view, choose caching strategies knowing their invalidation problem, and design idempotency for at least once delivery.

Concepts in this cluster: CAP theorem and PACELC, the consistency model ladder (eventual, read your writes, monotonic, causal, linearizability/serializability), SQL/NoSQL/polyglot persistence as an access pattern decision, partitioning/sharding/replication and hot partitions, the four caching patterns (cache aside, write through, write behind, read through) and the invalidation problem, cache stampede, delivery semantics (at most once, at least once, exactly once), idempotency keys, and the transactional outbox pattern.

Teaching

Data is the plumbing behind the walls: you can repaint (swap a library), even knock down light partitions (refactor a module), but re routing the drain stack, resharding a live table your clients treat as strongly consistent, is a multi quarter project with real risk of data loss. This is why the reversibility audit (Level 5) and the ship vs harden dial (Level 6) apply here with maximum seriousness.

CAP theorem: during a network partition, choose Consistency or Availability. PACELC is the more honest everyday framing: else (no partition), there is still a Latency/Consistency tradeoff, because serving a strongly consistent read requires contacting a quorum of replicas, that coordination costs milliseconds every single query, partition or not. This is why strong consistency is never free, and why you classify data and pay the consistency tax only where correctness actually requires it.

The consistency ladder, weakest to strongest: eventual (replicas converge given no new writes, fine for caches, counters, feeds); read your writes/session consistency (the writer always sees their own write, fine for profile edits, settings); monotonic reads (never see data go backward in time); causal consistency (causally related writes are seen in order, relevant to comment threads, collaborative editing); linearizability (every read reflects the latest globally committed write, financial balances, inventory, seat reservations); serializability (transactions behave as if run sequentially, slightly weaker in wall clock ordering than linearizability). Never apply one tier to "the system", classify per data class.

The "SQL vs. NoSQL" framing is dated; the real question is what access pattern the data has. Relational wins when access patterns aren't fully known upfront, correctness requires cross entity transactions, and the team knows SQL, the cliff is joins at huge scale or single leader write throughput beyond roughly 10k/sec. Document stores win when access patterns are known and stable (fetch the whole entity by ID) and you need horizontal write scale, the cliff is unanticipated ad hoc queries. Wide column (Cassandra) wins for write heavy, massive scale, partition key based access, with schema designed around queries, not entities, the cliff is anything that scans across partition keys. Key value (Redis) wins for point reads/writes by a single key at microsecond latency, almost universally a caching layer. Time series and search engines are purpose built secondary stores, not primary store replacements. Polyglot persistence, using several engines, each for the data class it fits, is normal; the cost is operational surface area and keeping stores in sync.

Partitioning/sharding splits data across nodes to scale write throughput and dataset size beyond one machine; replication copies data for fault tolerance and read scaling (and introduces leader/follower lag). A good shard key distributes writes evenly, appears in the dominant query patterns, and doesn't need to change. The pathological failure is a hot spot partition, a celebrity's user id, a timestamp prefix where all new writes hit "today," a low cardinality status column. Fixes: random suffixing/bucketing for timestamps, application level fan out caching for celebrity reads, never shard on low cardinality keys. Re sharding is expensive, the shard key is a one way door, choose it with the end state in mind, and set an explicit re shard trigger in the ADR in advance rather than deciding under a live fire drill.

The four caching patterns: cache aside (app checks cache, falls back to DB on miss, populates cache, most common, works for read heavy infrequently changing data); write through (every write hits cache and DB synchronously, no invalidation problem, but cold key writes pay cache latency for nothing); write behind (write to cache, async flush to DB, very low latency, dangerous: a cache crash before flush loses writes, tolerable only for approximable data); read through (cache is the sole interface, fetching from DB itself on miss). The invalidation problem: on a write, always delete the cache key rather than update it in place, updating risks a race where two concurrent writers leave the cache holding the stale value. TTL is the backstop, not a substitute for correct invalidation. Cache stampede (a popular key expires and hundreds of requests simultaneously regenerate it) is fixed with jittered/probabilistic early expiration or a regeneration lock.

Delivery guarantees: at most once (fire and forget, may lose messages, fine for metrics); at least once (retries until acked, may duplicate, the default and the baseline you should design for with every durable queue); exactly once (marketing more often than reality, Kafka's guarantee holds only within Kafka's own boundary; the moment you write to an external DB or call an external API you're back to at least once). The practical answer to at least once is idempotency: a caller generated idempotency key, checked and stored atomically alongside the operation's result (the same transaction or via outbox), with a sensible TTL (24 hours to 7 days). This is how Stripe's charge API avoids double charging on a client retry.

The transactional outbox pattern solves "how do I atomically write business data and publish an event without a distributed transaction?", write both the business row and a pending event row to an outbox table in the same local transaction; a separate poller or CDC process (e.g., Debezium) reads the outbox and publishes, marking rows processed. This guarantees the event is never silently lost, combined with consumer side idempotency for end to end effectively exactly once behavior.

Workflow: enumerate data classes individually (a "user" and a "user session" are different classes); for each, note write/read frequency and pattern, acceptable staleness, and the cost of a wrong read vs. a lost write; assign a consistency tier (Tier 1 strong, balances, inventory, reservations; Tier 2 session, profile edits; Tier 3 eventual, view counts, feeds); choose storage per class and write down why; design the partition key only for classes approaching single node limits, checking hot spot and re shard risk explicitly, "not sharded yet, revisit at X GB or Y writes/sec" is a valid, honest answer; design the cache layer per Tier 2/3 class (key pattern, TTL, invalidation trigger, delete not update, stampede protection), and generally don't cache Tier 1 data at the application layer without explicit coordination; design idempotency for every critical write (who generates the key, where it's stored atomically, TTL, whether it emits a downstream event via outbox); and set the ship vs harden dial explicitly per decision, as in Level 6.

Pitfalls: one consistency model for everything (classify per data class, always); updating the cache in place instead of deleting on write (the race condition trap); choosing a partition key for today's queries instead of the dominant future ones; treating "exactly once" as an architectural axiom rather than a system boundary scoped optimization on top of idempotent, at least once design; an outbox table with no TTL or archival plan (it fills the disk and, being in the same transaction, blocks business writes too); re sharding as a fire drill instead of a pre planned, triggered event; hot spotting on a monotonically increasing key (auto increment IDs or raw timestamps as shard keys, use UUIDs/ULIDs or bucket suffixes); and treating the schema as "provisional" when in production it behaves like the least reversible decision in the system.

Prove it: Design the data and consistency plan for a specific feature, storage choice with justification, consistency model per data class, a partition/shard key with hot spot and reshard risk named, a cache and its invalidation strategy, and an idempotency scheme for the critical write. Each element gets a ship faster cut and a hardened version.

Level 9, Build vs. Buy, Tenancy, and Safe Migration.

Capability: You evaluate decisions that are mostly business and operations. You compute real total cost of ownership for build/buy, know when "don't build this at all" is correct, choose a tenancy model against isolation and compliance needs, and execute schema/service changes safely via expand contract.

Concepts in this cluster: total cost of ownership (TCO, build, operational, opportunity, vendor, exit cost), undifferentiated heavy lifting, lock in (API, data, operational), exit analysis, multi tenancy models (pool, silo, bridge), expand contract migration (parallel change), dual write, backfill, shadow read, feature flagged cutover.

Teaching

Build vs. buy masquerades as a procurement question but is really an architecture decision. TCO has five components most teams undercount: build cost (chronically underestimated 2 4x once you count edge cases, runbooks, and the first two outages); operational cost (for homegrown infrastructure, typically 30 50% of build cost per year, forever); opportunity cost (what the team didn't build instead, almost always the decisive number and almost always left blank in the spreadsheet); vendor cost (priced for your growth, the $500/month line at seed becomes $8,000/month at Series B); and exit cost (the asymmetric risk that makes "just try it" expensive in hindsight).

Undifferentiated heavy lifting (Werner Vogels's phrase) is why the answer is almost always "buy" for infrastructure: if your moat is the matching algorithm or the pricing model, the message queue, email delivery, and auth layer give you zero strategic advantage from building them better than existing options, you only get the cost of building them wrong.

Lock in has three flavors of different severity: API lock in (code calls vendor APIs directly, moderate, bounded to integration code); data lock in (proprietary format with no clean export, high exit cost); operational lock in (team workflow and tooling optimized entirely around one vendor, often underestimated). An exit analysis asks concretely: "if we had to leave in 90 days, what would that actually take?", written before the vendor demo, not after you're excited.

Multi tenancy has three canonical models. Pool (shared DB, shared infra, tenant id column isolation): lowest cost, weakest isolation, maximum blast radius (one bad query or migration can touch every tenant), right for early stage/SMB products with a small team. Silo (dedicated DB and deployment per tenant): highest cost, strongest isolation, minimum blast radius, right for enterprise SaaS with compliance requirements (SOC 2, HIPAA, FedRAMP) or accounts willing to pay for dedication. Bridge (hybrid, small tenants pooled, large/enterprise tenants siloed, sometimes called "pod architecture"): most real systems land here, routing by tier; the decision is often made for you the moment a sales contract requires SOC 2 Type II.

Safe migration: the most dangerous migrations try to do everything atomically (rename the column, ship the new code, all at once), creating a window of incompatibility with no safe rollback. Expand contract (parallel change) eliminates it in three phases. Expand: add the new thing without removing the old, new column, new endpoint, new table, alongside the existing one; the system stays backward compatible. Migrate: dual write (every write goes to both old and new, sync for strong consistency or async for lower latency with a reconciliation job to catch drift), backfill (bring existing data forward, batched to avoid table locks), shadow read (read from new in the background, compare against old, log discrepancies, don't yet trust it), feature flagged cutover (a runtime flag moves traffic 1% becomes 10% becomes 50% becomes 100%, watching a metric at each step, with instant rollback via the same flag, no deploy required). Contract: once old path traffic is confirmed zero and the new path is trusted, delete the old thing, a separate deploy, and the one phase with no rollback, requiring explicit sign off.

Workflow, Part A (build vs. buy): name the decision in one sentence; generate ≥3 options (build, buy, managed service, sometimes self hosted open source); run 3 year TCO for each, including the honest opportunity cost line; run the exit analysis (data export format, migration effort, retraining, rebuild cost, scored Low/Medium/High); score against the Level 3 criteria sheet; write a one page memo with the recommendation and the explicit dissenting case (what would have to be true for the losing option to be right).

Workflow, Part B (migration): define start state and end state precisely before describing the journey; list every code path touching the old shape (reads, writes, background jobs, event consumers, external contracts); write the expand phase with an exact migration script and app change, verifying old and new code both work; write the migrate phase (dual write location and sync/async mode, backfill script/batch size/runtime, shadow read flag and acceptance threshold, cutover percentage ladder with a rollback triggering metric); write the contract phase (what gets deleted, who signs off that old path traffic is truly zero); write an explicit rollback procedure for each phase, noting phase 3 has none.

Pitfalls: leaving opportunity cost blank in the TCO spreadsheet (force the sentence: "if we build this, we don't build X", then ask which your business would rather have); treating all lock in as equivalent (score by type, API lock in is usually weeks to fix, proprietary data lock in can be years); skipping the exit analysis until you're already excited about a vendor (write it before the demo); pool tenancy with a missing tenant id filter in one query, a data breach waiting to happen (push scoping into the ORM/query builder or Postgres row level security so the safe path is the only path); entering the contract phase without confirming old path traffic is actually zero (search the codebase, check API analytics, check batch jobs and external partners before dropping anything); async dual writes with no reconciliation job (silent divergence you discover only when the new store's row count doesn't match); and feature flags that require a deploy to flip (that's a config variable, not a rollback lever, your rollback SLA is only as fast as your flag flip).

Prove it: Write a build vs buy memo for a concrete capability, a 3 year TCO estimate, a lock in/exit cost analysis, and a recommendation with explicit assumptions. Then write an expand contract migration plan for one schema or service boundary change: old and new paths running simultaneously, a backfill strategy, and a rollback step at every stage.

Level 10, Making and Defending the Whole Case.

Capability: You compose many coupled decisions into one coherent architecture where the choices reinforce rather than fight each other. You sequence by reversibility and dependency, hold the evolutionary architecture mindset, and can walk a skeptical room through the full design and hold it under pressure.

Concepts in this cluster: coherence map, decision dependency graph, reversibility ordered roadmap (Tier 1 commit now / Tier 2 checkpoint / Tier 3 defer), evolutionary architecture and fitness functions, tracked debt at the whole system level, steelmanning dissent, architecture decision dossier.

Teaching

Individual decisions can each be locally correct and globally incoherent. Microservices for independent deployability (reasonable), a shared relational database for simplicity (reasonable in isolation), synchronous HTTP between services for low latency (reasonable in isolation), combined, they produce a distributed monolith: you pay the operational cost of microservices without earning the independent deployability benefit, because the shared schema and synchronous coupling defeat it. Coherence means decisions reinforce each other; achieving it requires explicitly mapping dependencies before finalizing any of them.

Some decisions constrain others structurally. You can't sensibly choose a partition key before choosing your consistency model. You can't sensibly choose deployment topology before drawing service boundaries. The typical dependency graph, roughly top to bottom: business constraints and criteria becomes core consistency model per data class becomes service boundary/coupling topology becomes data ownership and storage technology becomes deployment model and operational posture becomes build vs. buy per capability becomes API contracts and client protocols becomes observability, caching, and everything else. Decisions higher up are harder to undo and constrain more, make them first, carefully, and treat them as load bearing walls; decisions lower down are more local and can wait for signal.

An evolutionary architecture responds to change at the rate the business requires without a full rewrite, via fitness functions, automated checks on architectural properties, not feature tests: "no service crosses more than one bounded context boundary" (an import graph lint), "checkout p99 stays under 400ms" (a CI load test), "no service directly reads another's database" (a network policy check). If you can't state the fitness functions for a design, you don't understand what you're trying to preserve.

Every architecture ships with debt; the only question is whether it's tracked (a named loan: "single region until 10k DAU in a second region, then re evaluate") or hidden (a bomb the team forgets was ever an assumption). Naming every significant assumption and deferral explicitly is not weakness, it's proof you understand the design well enough to know where it will break.

Defending to dissent fails two ways: caving to the loudest voice, or dismissing every objection. The fix is steelmanning: state the objection as strongly as possible, then either update the design or explain precisely why not, including the signal that would change your mind. Reviewers surfacing dissent are running the adversarial test before production does, treat them as allies, not obstacles.

Workflow, producing the dossier: write a situation brief (system, non negotiable constraints, the primary stress the architecture must survive); extract and rank criteria per Level 3, precisely and weighted; map the decision dependency graph and reorder until dependencies flow one direction, that's your sequencing order; make each major decision as a mini ADR in sequence (decision point, options considered, chosen option, dial position with justification per Level 6, reversibility per Level 5, dependencies on earlier/later decisions, and a fitness function); draw the coherence map, for each decision, which criterion it serves, which other decisions it reinforces, and any tensions it creates (a decision creating tension with three others is a candidate for revision); write the reversibility ordered roadmap in three tiers, Tier 1 (commit now, hard to undo, load bearing walls, with the confidence to commit stated explicitly), Tier 2 (commit now with a named checkpoint condition to revise), Tier 3 (explicitly deferred, with the signal that would trigger the decision); write the accepted risks and debt register (assumption, consequence if violated, early signal, mitigation; for tracked debt: shortcut taken, repayment trigger, rough repayment cost); and write the defense narrative, two to three pages or a 10 15 minute talk covering the one to two properties the whole design optimizes for, the 3 4 most load bearing decisions with rationale, the hardest tradeoff made and why, the biggest open risk and why it's accepted, and the fitness functions that would tell you the design is holding.

Pitfalls: presenting the diagram instead of the case (a diagram shows what, not why, stakeholders can only say "I don't like it" in response to a picture; build the narrative first, add the diagram as illustration); making decisions out of sequence (choosing deployment topology before consistency model is choosing a roof before the floor plan, draw the dependency graph first); hiding debt instead of tracking it ("we'll deal with that later," unwritten, is a bomb with no context for the team that inherits it, write every deferred item as a Tier 3 entry with a named trigger); local optima per decision (each looks great alone, together they fight, the coherence map's "creates tension with" column exists specifically to catch this, and you have to fill it honestly); over specifying the deferred future (solving problems you don't have yet in excruciating, probably wrong detail, "we defer X until trigger Y" is a complete answer); caving to the loudest voice in review (pre write your steelmans before the meeting so the loudest voice doesn't win by default); and treating "defensible" as "finalized" (a defensible architecture states what would change its own decisions, even load bearing walls can move if the building needs to change, so include trigger conditions on every Tier 1 decision too).

Prove it: Produce an end to end architecture decision dossier for a non trivial system of your choosing: a weighted criteria sheet (Level 3), the major decisions each as a mini ADR with dial position (Levels 5 9), an explicit statement of how the decisions cohere (where they support each other, where they create tension), a reversibility ordered roadmap, the explicitly accepted risks and tracked debt, and a concise 3 5 paragraph written defense you could present in a design review to skeptical peers and executives.

Glossary.

ADR (Architecture Decision Record), A short, structured document capturing a single architectural decision: context, options considered, decision made, consequences, status, plus (in this curriculum) door type, blast radius, and trigger conditions. The team's durable memory of why, not just what.

At least once delivery, A messaging guarantee ensuring every message is delivered at least once, possibly more than once. The default for durable queues; requires idempotent consumers.

At most once delivery, A guarantee where a message may be lost but never delivered more than once.

Exactly once delivery, A guarantee of exactly one delivery, extremely hard to achieve across system boundaries; usually approximated with at least once plus idempotency.

Asynchronous messaging, Sender emits and continues without waiting; receiver processes independently, decoupling the two in time.

Availability, In CAP terms, every request to a non failing node gets a response, even during a partition.

Backfill, A one time job populating a new column/table/store with historical data, run alongside live traffic.

Blast radius, The scope, depth, and propagation speed of damage if a decision turns out wrong.

Build vs. buy, Developing a capability in house vs. purchasing/licensing it.

Cache invalidation, Marking or removing a cached entry when the source data changes.

Cache aside (lazy loading), App checks cache first, falls back to DB on miss, populates cache.

Cache stampede (thundering herd), Many concurrent requests miss an expired cache key simultaneously and all try to regenerate it.

CAP theorem, A distributed store can guarantee at most two of Consistency, Availability, Partition tolerance.

Cohesion, The degree to which elements inside a module belong together and serve one purpose.

Consistency, The guarantee that all nodes see the same data at the same time; ranges from eventual to strong (linearizable).

Constraint, A hard boundary a solution must not violate; binary, unlike weighted criteria.

Conway's Law, Organizations design systems that mirror their own communication structure.

Cost of delay, Economic value lost per unit time by not deciding/delivering.

Coupling, The degree to which one module depends on another's internals.

Criteria weighting, Assigning relative importance to evaluation criteria before scoring options.

Decision matrix, A table comparing options (columns) against weighted criteria (rows), each cell scored with justification and confidence.

Dedup key, A unique identifier letting a consumer detect and discard duplicate deliveries.

Dual write, Writing to both old and new stores simultaneously during a migration transition.

Event driven architecture, Components communicate via produced/consumed events rather than direct calls.

Eventual consistency, Replicas converge to the same value given no new writes; reads may be stale meanwhile.

Evolutionary architecture, Architecture designed to change incrementally, using fitness functions to detect drift.

Expand contract migration (parallel change), Add new form becomes migrate data/traffic becomes remove old form, keeping the system valid throughout.

Feature flag, A runtime toggle enabling/disabling a code path without a deploy.

Fitness function, An automated check verifying the system still satisfies a specific architectural property.

GraphQL, A query language letting clients specify exact data shape needed, reducing over/under fetching.

gRPC, A high performance RPC framework using Protocol Buffers and HTTP/2, contract heavy by design.

Hot partition (hot spot), A shard receiving disproportionate load due to a poorly chosen key.

Idempotency, The property that repeating an operation produces the same result as doing it once.

Managed service, A cloud provider operated service handling provisioning, patching, and scaling for you.

Message queue, A durable intermediary buffering messages between producer and consumer.

Microservices, Small, independently deployable services, each owning its data and API.

Modular monolith, One deployable artifact with internally enforced module boundaries and data ownership.

Monolith, One deployable unit sharing process, memory, and usually a database.

Multi tenancy, One running instance serving multiple customers with logical or physical separation.

MVP cut, The deliberate scoping of what's required for initial release vs. deferred.

NoSQL, Non relational databases (document, key value, wide column, graph) trading some ACID/query flexibility for scale or schema flexibility.

Non functional requirement (NFR), A quality attribute describing how well the system behaves (performance, availability, security, etc.).

Observability, The degree to which internal state can be inferred from external outputs (logs, metrics, traces).

One way door, A decision difficult or impossible to reverse; deserves disproportionate deliberation.

Two way door, A decision cheap to reverse; should be made quickly by the smallest appropriate group.

PACELC, Extends CAP: absent a partition, there's still a latency/consistency tradeoff.

Parallel change, See expand contract migration.

Partitioning / Sharding, Splitting a dataset across disjoint subsets/nodes for independent storage and scale.

Pool vs. silo model, Multi tenancy isolation approaches: shared infra with logical isolation (pool) vs. dedicated infra per tenant (silo); bridge is the hybrid.

Polyglot persistence, Using multiple database technologies, each fit to its access pattern, within one system.

Read through cache, The cache itself fetches from the DB on a miss; the app only ever talks to the cache.

Replication, Maintaining copies of data on multiple nodes for availability, durability, or read scaling.

REST, An HTTP architectural style using verbs and URLs as resource identifiers; contract light by default.

Reversibility, The ease with which a decision can be undone; a first class input to how much analysis it deserves.

Second order effects, Non obvious downstream consequences of a decision, what it forecloses later.

Service boundary, The explicit interface/contract where one unit of responsibility ends and another begins.

Shadow read, Querying old and new stores simultaneously, serving old to users while validating new in the background.

Shard key, The field determining which shard a piece of data belongs to; must distribute load evenly and rarely need to change.

SQL, The standard relational query language; enforces schema, supports ACID transactions and joins.

Strong consistency, Any read after a write returns that write's value, requiring cross replica coordination.

Synchronous request/response, Caller blocks until the callee responds; creates temporal coupling.

Team topology, The organizational structure/interaction mode of engineering teams (stream aligned, platform, enabling, complicated subsystem).

Tech debt, Accumulated cost of shortcuts and deferred improvements; fine when deliberate and tracked, a problem when accidental.

Tenant isolation, The guarantee that one tenant cannot access or affect another's data/resources.

Total cost of ownership (TCO), The full lifecycle cost of a choice: build, operational, opportunity, vendor, exit.

Tradeoff, An exchange where gaining one desirable property requires sacrificing another.

Transactional outbox, Writing business data and a pending event to the same local transaction, with a separate process publishing the event reliably afterward.

Undifferentiated heavy lifting, Operational work that doesn't differentiate your product competitively (patching, load balancers), the case for buying/managed services.

Vendor lock in, Dependence on a vendor's proprietary APIs/formats/services deep enough that switching is prohibitively costly.

Weighted criteria, See criteria weighting.


Part 5. What A Tradeoff Is.

There Is No Best, Only Fit.
The core mental move: every architecture choice buys something and costs something, your job is to name both columns explicitly, then match them to your actual situation.

Tier: Beginner Lesson handle: Take one familiar backend choice (e.g. "should we add a cache?") and write a half page note listing what it BUYS and what it COSTS, with the specific conditions under which each side wins, no recommendation yet, just the two columns.

Intuition.

Imagine you are fitting out a van for a road trip. Someone asks: "Should we bring a roof rack?"

A bad answer: "Yes, roof racks are great."
A slightly better answer: "It depends."
A useful answer: "A roof rack buys you cargo space and frees up the interior. It costs you fuel efficiency, wind noise, and the risk of forgetting you loaded it before pulling into a parking garage. It is the right call if you are hauling bikes or a kayak and you are driving open highways. It is the wrong call if you are driving mostly city streets, you have no gear that won't fit inside, or your trip budget is tight."

That last answer is what a staff engineer sounds like. Not because they are smarter, but because they have trained themselves to automatically ask: what does this option buy, what does it cost, and what circumstances tip the scales?

This is the only mental move this lesson teaches. Everything else in this guide is an elaboration of it.

The reason "it depends" has become a punchline in engineering interviews is that people stop there. "It depends" is actually correct, it is just incomplete. The job is to finish the sentence: it depends on load, team size, budget, operational maturity, tolerance for downtime, how fast things are changing, and half a dozen other variables. When you name those variables, "it depends" transforms from a dodge into a framework.

What's Actually Happening.

Every choice is a trade, not a selection.

When you pick an architecture option, you are not selecting the "right" one from a menu. You are entering a trade. You are giving up some things in exchange for other things. The question is never "is this good?", it is always "does what I'm getting outweigh what I'm giving up, given my specific situation?"

This framing matters because it kills the temptation to search for a universally correct answer. There is no such thing. Redis is not better than Postgres. Microservices are not better than a monolith. Event driven is not better than request response. Each of these options is better at some things than others, and better for some teams in some circumstances than others.

Requirements vs. constraints.

Before you can evaluate a trade, you need to understand what you are optimizing for. This splits cleanly into two categories:

Functional requirements are what the system must do. They describe behavior. "A user can submit an order." "The system processes payments." "Search results are returned within 2 seconds." These are testable. Either the system does the thing or it does not.

Non functional requirements (also called quality attributes, or the " ilities") are how well the system must do it. They describe qualities. "The system must handle 10,000 concurrent users." "The API must be available 99.9% of the time." "We must be able to deploy new features without downtime." "A data breach must not expose personally identifiable information."

The ilities include:
Scalability, can it handle more load?
Availability, is it up when users need it?
Reliability, does it produce correct results consistently?
Maintainability, can a new engineer understand and change it?
Operability, can on call engineers debug and recover it at 2am?
Security, does it resist abuse?
Performance, how fast and resource efficient is it?
Testability, can you verify correctness cheaply?
Cost, what does it spend to run?

Most bad architecture decisions are bad requirements in disguise. The engineer added a Kafka message queue not because the system needed async event delivery, but because they personally find Kafka interesting. The team split into microservices not because they had independent scaling needs, but because they heard it is what mature companies do. When you trace these decisions back, you often find no explicit non functional requirement that justified the added complexity. The ility was assumed, not stated.

Constraints are the non negotiables that narrow the solution space before you even start comparing options. Budget, team size, existing infrastructure, regulatory requirements, hard deadlines. A constraint is different from a requirement: a requirement says "we want high availability"; a constraint says "we have one engineer available to run this system, no on call rotation, and a $500/month infrastructure budget." The constraint eliminates whole categories of options before you even compare them.

The difference between a preference and a decision.

A preference is something you like. "I prefer Go to Java." "I prefer serverless to running VMs." Preferences are fine to have. They are not fine to use as decision drivers, because they are not tied to the situation.

A decision is a choice made against stated criteria. "We chose Go over Java because our team has three engineers who already know it, our latency target is sub 10ms and Go's garbage collector pause profile fits that better than the JVM's, and we need the binary to be deployable as a single file on the target host." Every word of that justification is checkable against the stated criteria.

One of the most uncomfortable skills to develop as a senior engineer is the habit of asking yourself: "Is this a preference or a decision?" It is uncomfortable because preferences masquerading as decisions are everywhere, in yourself as much as in others.

Load, team, money, deadline, risk tolerance.

These five factors are the most common drivers that tip the scales:

Load, what volume of traffic, data, or computation the system must handle. A system that needs to serve 100 requests per day has radically different architecture options available than one serving 1,000,000. Load is also not just about the peak, it is about the pattern. Bursty load is different from steady load. Write heavy is different from read heavy. A reporting system that does batch jobs at night is different from a real time messaging system.

Team, who will build and operate this. A team of two generalists cannot operate a Kubernetes cluster. A team of ten with a dedicated platform engineer can. "Best practice" advice on the internet is almost always written for teams larger and more specialized than the team reading it.

Money, both to build (engineering time) and to run (infrastructure cost). A technically superior solution that costs three times as much to operate is not superior for a startup with eighteen months of runway.

Deadline, how much time you have to ship. Every additional component added to a system costs time to build, integrate, test, and operate. Deadlines force cuts. The skill is knowing which cuts are safe (can be hardened later) and which are not (create one way doors you will regret). This guide will return to that distinction in Rung 6.

Risk tolerance, what failure modes the system, team, and business can absorb. A hobbyist side project has very different risk tolerance than a healthcare system processing medical records. A startup in year one can tolerate data loss that would bankrupt an established enterprise. Risk tolerance shapes which ilities matter most.

The Workflow (copy this).

When you encounter any architecture choice, at design time, in a code review, in a meeting, run this five step procedure before reaching for a recommendation:

Step 1: Name the choice clearly.
State the fork as a concrete binary or short list: "We are deciding whether to add a Redis cache in front of the user profile read path" or "We are deciding between a monolith, a modular monolith, and microservices for the initial launch."

Do not let the choice stay fuzzy. Fuzzy choices produce fuzzy reasoning. If someone asks "should we improve the architecture?" that is not a choice yet, it is a category. Push until you have a specific fork.

Step 2: Fill the BUYS column.
What does each option give you? Be concrete. "Lower read latency on user profiles" is concrete. "Better performance" is not. "Horizontal scaling without redeploying the database" is concrete. "Scalability" is not. If you find yourself writing a single word ility, expand it: better scalability how, at what layer, under what kind of load?

Step 3: Fill the COSTS column.
What does each option take from you? Again, be concrete. Not "complexity" but "a new operational dependency we need to provision, monitor, and handle failover for." Not "slower development" but "two extra days per feature to write and maintain the consumer side of the event contract."

Step 4: Name the conditions.
This is the step most people skip. Under what specific circumstances does each option win? The conditions are what convert "it depends" from a shrug into a guide. "The cache wins when the read/write ratio on user profiles is above 10:1 and profile data can tolerate up to 60 seconds of staleness." "The monolith wins when the team is fewer than six engineers and each engineer deploys to more than one domain."

Step 5: Check against your actual situation.
Now, and only now, look at the conditions you wrote and compare them to what is actually true about your system, team, and business. The option whose winning conditions most closely match your reality is the better fit. Not the best. The better fit.

Produce the Artifact.

The artifact for this rung is a tradeoff note: a short, structured document you write for a single concrete choice. It has no recommendation section, only the two columns and the conditions. The recommendation comes later, in Rung 4. Right now, the goal is to demonstrate you can map both sides of a trade without collapsing prematurely into a verdict.

Here is a worked example. The choice is: Should we add a Redis cache in front of our user profile read endpoint?

Tradeoff note: Redis cache on user profile reads.

The fork: Add Redis as a read through cache in front of the endpoint, versus continue reading directly from Postgres on every request.

Cache aside: check the cache first, fall back to the database on a miss, repopulate before returning.

BUYS (what the cache gives us)

COSTS (what the cache takes from us)

Conditions under which the cache wins
Read/write ratio on user profiles is above roughly 8:1 (currently 15:1, so this holds).
Profile data can tolerate up to N seconds of staleness for display fields, and we can enumerate which fields are display fields vs. gating fields, and cache only the former.
The team has someone who has operated Redis before, or is willing to invest time in the learning curve.
The Postgres connection pool is approaching saturation (currently at 60% peak utilization, not yet critical, but directionally heading there).

Conditions under which staying on direct Postgres wins
The team is already stretched thin and cannot absorb a new operational dependency.
The profile data cannot be split into "safe to cache" and "never cache" buckets, if subscription status and display name live in the same object and both need to be served, partial caching creates more bugs than it saves latency.
Read latency is not currently a user facing problem (if the 8, 12ms is well inside the overall page load budget and users are not complaining).
The Postgres connection pool has plenty of headroom and traffic is not growing rapidly.

No recommendation yet. This note is an input to a decision conversation, not the decision itself. The conditions section is what makes it useful: someone reading this can check the conditions against reality and see which column applies to their situation.

This is the full artifact for Rung 1. Notice what it does not contain: no conclusion, no "therefore we should," no statement that one option is better. Those come later. Right now, the only goal is to prove you can map both sides of a trade without your conclusion leaking into the description.

If you find yourself unable to fill the COSTS column for your preferred option, that is a red flag, not that the option is wrong, but that you have not thought hard enough. Every architecture option has real costs. If you cannot name them, you do not understand the option well enough to recommend it.

Pitfalls.

Pitfall 1: Stopping at "it depends".

The fix: treat "it depends" as the start of your answer, not the end. After you say "it depends," immediately ask yourself: "on what, specifically?" Write the list. If you cannot write at least three specific factors, you have not thought it through yet.

Pitfall 2: Listing only the BUYS for your preferred option.

When people have already decided what they want to do, they unconsciously fill the BUYS column for that option generously and the COSTS column meagerly. The reverse happens for the option they do not like.

The fix: write the COSTS column first for your preferred option. It is harder, but it forces honesty. Then get a second opinion: show your tradeoff note to someone who does not share your preference and ask them what you missed in the COSTS column.

Pitfall 3: Generic entries in either column.

"Complexity" is not a cost. "Performance" is not a benefit. These are category labels, not entries. Generic entries sound credible but carry no information, you cannot evaluate them against your situation.

The fix: for every entry, ask "how?" and "how much?" until you arrive at a concrete mechanism. "Complexity" becomes "a new failure mode where cache and database diverge, which manifests as intermittent incorrect data that is hard to reproduce in testing." That is a real entry.

Pitfall 4: Treating constraints as requirements.

A constraint is a fixed boundary; a requirement is something you optimize toward. Confusing them leads to designing for goals you cannot actually move.

The fix: before you start filling the tradeoff note, write down your constraints separately. "We have two engineers, a $300/month infrastructure budget, and a six week deadline." These constrain the solution space before comparison. An option that requires a dedicated platform engineer to operate is eliminated by constraint, not compared against.

Pitfall 5: Confusing preferences with conditions.

"I find Kafka easier to reason about than polling" is a preference. "Kafka is the right choice when you have multiple downstream consumers that need independent replay and you need to decouple producer throughput from consumer throughput" is a condition. Preferences belong to you; conditions belong to the situation.

The fix: when writing the conditions section, remove the word "I" entirely. If a condition cannot be stated without reference to your personal experience or taste, rewrite it as an objective property of the situation, or discard it.

Pitfall 6: Anchoring on the option you heard about most recently.

The last conference talk you attended, the last blog post you read, the last company whose architecture you studied, these all bias your pattern matching. If you find yourself reaching for the same solution across radically different problems, that is anchoring.

The fix: before comparing options, write down the situation first (constraints, requirements, conditions). Then generate options. Do not evaluate an option you have not yet stated. This forces you to derive the options from the situation rather than searching for situations that justify your preferred option.

Terms Used.
Architecture tradeoff, a choice between options where each option buys some qualities and costs others; there is no option that dominates on all dimensions.
Functional requirement, a description of what the system must do: a behavior, a feature, a capability. Testable as pass/fail.
Non functional requirement (quality attribute, ility), a description of how well the system must perform its function: latency, throughput, availability, security, maintainability, etc. These are the things being traded in most architecture decisions.
Constraint, a hard boundary that eliminates options before comparison begins. Budget, team size, regulatory requirements, existing infrastructure, fixed deadlines.
Load, the volume and pattern of work the system must handle: requests per second, data volume, concurrency, burst vs. steady, read heavy vs. write heavy.
Preference, a liking for an option that is personal to the engineer, not grounded in the situation. Valid as a tiebreaker; not valid as a primary driver.
Decision, a choice made against explicitly stated criteria, traceable back to specific conditions in the situation.
BUYS column, the explicit list of what an option gives you: the qualities it improves, the problems it solves, the risks it reduces.
COSTS column, the explicit list of what an option takes from you: the complexity it adds, the risks it introduces, the time and money it requires, the ilities it trades away.
Conditions, the specific circumstances under which one side of a trade outweighs the other. The answer to "it depends, on what?"
Tradeoff note, the artifact for this rung: a structured short document that names a specific choice, fills both columns, and states the conditions under which each side wins. No recommendation.
Scalability, the ability to handle increasing load without proportional degradation in quality.
Availability, the fraction of time a system is operational and accessible to users.
Reliability, the consistency with which a system produces correct results.
Maintainability, the ease with which a system can be understood, changed, and extended by engineers.
Operability, the ease with which a system can be monitored, debugged, and recovered during incidents.
Cache invalidation, the process of removing or updating cached data when the underlying source data changes, so stale data is not served. One of the famously hard problems in distributed systems.

Going Deeper.

What to read next:
Pat Helland, "Life Beyond Distributed Transactions" (2007), a short, readable paper by a Microsoft engineer who shipped transaction systems for decades. It demonstrates tradeoff thinking at expert depth on one of the hardest problems in distributed systems. You do not need to understand all of it now; read it to see what the mature version of "it depends" looks like in writing.
"Designing Data Intensive Applications" by Martin Kleppmann, Chapter 1, the first chapter is the best single overview of what non functional requirements look like in practice for backend systems. It defines reliability, scalability, and maintainability with more precision than most definitions you will find elsewhere.
The C4 model (c4model.com), a lightweight notation for sketching the thing you are making tradeoffs about. You cannot evaluate the costs of a coupling decision if you cannot draw the coupling. This is not required for Rung 1, but it is worth a one hour skim.

Practice:

Take three architecture decisions you have made in the last six months, or three that you see in your current codebase. For each one, write a tradeoff note using the artifact skeleton above. Do not go back and reconstruct the reasoning that justified the original choice; instead, try to write the note fresh, as if you were deciding today. Notice which COSTS columns are hard to fill. The hard ones are where your understanding has gaps.

Bridge to Rung 2:

Now that you can analyze a single choice in isolation, the next question is: what kinds of choices recur in backend systems? Before you can apply the tradeoff discipline systematically, you need a map of the terrain, the recurring forks that appear in almost every system at some point. That is what Rung 2 gives you: the vocabulary and the lay of the land, so you can recognize these decisions when they appear in your own work, before they have already been made by inertia.


Part 6. The Recurring Decisions Map.

The Map of Recurring Decisions.
Learn the terrain before you pick a path: Every backend faces the same 10 forks. This lesson names them, tells you what is actually being traded at each one, and gives you the single smell that tells you the fork is in front of you right now.

Tier: Beginner Lesson handle: A one line per decision cheat sheet, name, the question it answers, and the smell that signals you need to decide it now.

Intuition.

Imagine you are driving across an unfamiliar country. You have not yet decided on a route, but you know, because someone handed you a map at the border, that you will encounter roughly ten types of terrain: mountain passes, river crossings, toll roads, ferry terminals. You do not need to know right now which pass you will take or which ferry line is fastest. You just need to know that the Alps exist, that the Rhine must be crossed somewhere, and that ferry terminals require you to book in advance. With that map in hand, when you hit the first mountain village and see road signs, you recognize the situation. You are not surprised. You know what kind of decision is coming.

Backend architecture works the same way. There are roughly ten recurring decision forks that appear, in some form, in nearly every non trivial system. They are not exotic. They are the Alps and the river crossings of distributed software. Engineers who have built a few systems recognize them instantly. Engineers who have not built enough systems get surprised by them, and because they are surprised, they often make the decision reflexively, based on the last thing they read on a blog, rather than on the actual constraints of their situation.

This lesson is the map. It does not tell you which road to take. That comes in later rungs. It tells you what the roads are, what is actually being traded at each fork, and, most practically, what the early symptom looks like when that fork is approaching in your own system.

Read this lesson actively. For each decision, ask yourself: "Have I seen this fork before? What did the system I was working on actually decide? Was that decision made on purpose, or did it just happen by default?"

The defaults are the traps. Every one of these decisions has a default, the thing you get when you do not decide. The defaults are not always wrong, but they should never be invisible. This lesson makes them visible.

What's Actually Happening.

Each recurring decision is a point in a system's design where two fundamentally different approaches are available, each optimizing for different goals, and those goals genuinely conflict. That is what makes them decisions rather than implementation details. Implementation details have one clearly correct answer given the requirements. Decisions are where the requirements themselves pull in different directions.

There is a structure common to all of them:
A resource that is scarce or has a cost, latency, developer time, operational complexity, money, consistency, throughput, deployment independence.
Two strategies that trade against each other across that resource, one optimizes X at the cost of Y; the other optimizes Y at the cost of X.
A context that determines which trade is acceptable, which is why the same decision can have different right answers in different organizations building different products.

When you see a recurring decision, what you are really seeing is a specific resource scarcity expressing itself. The monolith vs microservices decision is really about deployment independence and operational complexity. The sync vs async decision is really about coupling and latency tolerance. The build vs buy decision is really about time and control. Naming the resource makes the tradeoff concrete. It converts "it depends" into "it depends on how much deployment independence we need relative to how much operational complexity we can absorb."

That conversion, from vague dependency to named resource, is the skill this lesson is training. Later rungs will teach you how to measure the resource and make the call. This rung teaches you to name the fork when you see it.

The Workflow (Copy This).

Run this procedure whenever you join a new system, inherit a codebase, or start a greenfield design. It takes about thirty minutes with a whiteboard and produces a fast orientation to where the real architectural decisions live.

Step 1: List the system's main responsibilities.
Write down, in one sentence each, what the system does. "Accepts ride requests from riders." "Dispatches drivers in real time." "Stores ride history for billing." Keep these at the capability level, not the code level.

Step 2: For each responsibility, scan the cheat sheet below.
Ask: "Which of the ten recurring decisions is most live for this capability?" A responsibility might touch several, but usually one fork dominates. Note it.

Step 3: Check the smell column.
For each fork you flagged, read the smell. Is that smell present in the system right now? If yes, the decision is active, the system is in the middle of the fork whether it knows it or not. Mark it "active."

Step 4: Check what the current system decided, or defaulted to.
Most systems have made these decisions implicitly. "We use Postgres" is an implicit SQL decision. "Everything is one Django app" is an implicit monolith decision. Write down what the current answer is for each active fork.

Step 5: Note whether the decision was intentional.
If there is an ADR (Architecture Decision Record), a design doc, or even a Slack message explaining why, the decision was intentional. If you cannot find a reason, it was probably a default. Defaults are not always wrong, but they are worth examining.

You will not resolve any of these forks in this exercise. The goal is a populated map: which forks are live, what the current implicit answer is, and which ones might be worth revisiting.

The Recurring Decisions, Full Treatment.
Monolith vs. Service Decomposition.

What is actually being chosen: How many independently deployable units the system is made of, and therefore who can deploy what without coordinating with whom.

In a monolith, all the code lives in one deployable artifact. Deploying a fix to the billing module means deploying the entire application. The teams that own user authentication, the ride dispatch engine, and the billing reports all ship together. That creates coupling at the deployment level, and coupling at the deployment level eventually becomes coupling at the organization level, because every team has to coordinate every release.

In a service decomposed architecture (ranging from a handful of services to the extreme of microservices), each service deploys independently. The billing team ships billing without waiting for the dispatch team. But now the dispatch service and the billing service have to communicate over a network, which means latency, serialization, partial failure, and distributed tracing. You traded deployment coupling for operational complexity.

The one symptom that tells you this fork is live: Your release process has a "coordination tax", a recurring multi team meeting, a shared release calendar, or a rule like "deployments freeze on Fridays because too many teams are touching prod." That tax is the deployment coupling becoming visible. The question is whether decomposing the most contentious seams would reduce the tax more than it would increase operational overhead.

The default you get if you do not decide: Monolith. You start with one Django app, one Rails app, one Spring Boot application, and you keep adding to it. This is a perfectly reasonable default for the first two years of almost any product. The monolith default stops being free when the coordination tax starts exceeding the operational cost of a seam.
Synchronous vs. Asynchronous Communication.

What is actually being chosen: Whether a caller waits for the result before moving on, or whether it fires the work and continues, and consequently, how tightly the availability of two components is coupled.

When Service A calls Service B synchronously, A is blocked until B responds. If B is slow, A is slow. If B is down, A fails. The call graph of a synchronous system is a chain of dependencies, and the weakest link sets the availability ceiling for the whole chain. The upside is simplicity: the caller always knows whether the work succeeded before it continues.

When A sends a message to a queue and B processes it asynchronously, A and B are decoupled in time. B can be down for ten minutes and A never notices, because the messages are buffered. But now A does not know when the work completed, and it may never learn whether B succeeded or failed without a separate notification mechanism. The upside is resilience and throughput; the downside is operational complexity and the need to design for eventual state.

The one symptom that tells you this fork is live: You catch yourself writing code that says "call Service B, wait for it to finish, then call Service C, wait for it to finish, then respond to the user", and the total latency is adding up to multiple seconds. Or the converse: you realize that a failure in one step is causing the entire user facing operation to fail, when the user could have gotten a "we will process this in the background" response and moved on. Either symptom means you are at the sync/async fork.

The default you get if you do not decide: Synchronous HTTP. REST over HTTP is the path of least resistance for service to service communication. It is not wrong, but it silently installs the coupling. The queue based decoupling default costs more to set up and requires more operational care. Most teams reach for sync first and add async when the coupling bites them, which is reasonable, but better when it is a conscious decision.
SQL vs. NoSQL (Relational vs. Non Relational Storage).

What is actually being chosen: Whether the data model is normalized, queryable by arbitrary joins, and strongly consistent, or whether it is denormalized, pre shaped for specific access patterns, and horizontally scalable at the cost of weaker consistency and fewer query time flexibility options.

This fork is widely misunderstood because it gets framed as "old vs. new" or "worse vs. better." Neither is accurate. A relational database gives you: a schema enforced by the engine, arbitrary multi table joins, ACID transactions that span multiple rows, and decades of operational tooling. A document store (MongoDB, DynamoDB, Firestore) gives you: a flexible schema that can evolve without migrations, pre shaped data retrieval in a single read for the common access pattern, and horizontal scalability that is genuinely difficult to achieve with relational engines. The cost of the document store is that joins become your problem, you denormalize deliberately, which means you think hard about access patterns upfront and you pay a write amplification cost when the same data needs to exist in multiple shapes.

The practical summary: SQL is the right default for most business data, because the access patterns are not fully known upfront and you will want to ask questions of the data you did not anticipate. NoSQL makes sense when you have a known, stable access pattern and the query volume is high enough that horizontal sharding is a real requirement, or when the data is genuinely document shaped and you would be fighting the relational model.

The one symptom that tells you this fork is live: You are writing a query that joins five tables and it runs in three seconds, or you find yourself adding a read replica just to handle reporting queries, or you realize your data is a JSON blob that you are awkwardly storing in a TEXT column. All of these are the relational vs document fork becoming visible.

The default you get if you do not decide: Postgres (or MySQL). This is actually a good default for most use cases. The fork becomes live when scale or schema flexibility specifically requires revisiting it.
Strong Consistency vs. Eventual Consistency.

What is actually being chosen: Whether every reader sees the most recent write immediately, or whether the system guarantees convergence eventually but allows stale reads in the interim, and consequently, how much coordination overhead the system pays at write time.

Strong consistency means: after a write completes, any subsequent read by any node or client will see that write. Achieving this across multiple servers requires coordination, typically a leader, a quorum, or a two phase commit, which adds latency and creates a single point of contention. For data where stale reads cause real harm, bank balances, inventory counts, seat reservations, strong consistency is the price of correctness.

Eventual consistency means: after a write, different nodes may temporarily return different values, but they will converge to the same value without further writes. This buys significant throughput and availability improvements, a system that does not need to coordinate writes across replicas can handle much higher write rates. For data where stale reads are tolerable, a social media like count, a product's view count, a search index that lags by a few seconds, eventual consistency is often the right trade.

The mistake is choosing globally. Real systems need strong consistency for some data and can tolerate eventual consistency for others. The user's bank balance needs strong consistency. The number of users currently viewing a product page can be eventually consistent. Applying one model globally either over pays (strong consistency everywhere is slow) or under pays (eventual consistency everywhere causes anomalies in places they really hurt).

The one symptom that tells you this fork is live: You are building a feature where two users can modify the same record concurrently, an inventory item that two buyers are purchasing simultaneously, a document that two editors are updating, a shared counter. Or you are considering read replicas for a hot table. Either situation puts you at the consistency fork.

The default you get if you do not decide: Whatever your database default is. Postgres gives you strong consistency by default on a single node. The moment you add a read replica, you have introduced eventual consistency for reads that hit the replica, often without the team realizing it.
Cache or Not (and What to Cache).

What is actually being chosen: Whether to trade memory and cache invalidation complexity for lower latency and reduced load on the origin, and at which layer of the stack to make that trade.

Caching is a spectrum. HTTP response caching at the CDN layer, in process memory caching with a TTL, a shared Redis cache, query result caching, full page caching, these are all different tools with different invalidation semantics and different failure modes. What they share: you are storing a computed result somewhere faster than the source of truth, and you accept that the cached value may be stale for some window of time.

The real decision is not "cache or not" but "cache what, at which layer, with what TTL, and how does invalidation work when the source data changes?" The invalidation question is the hard one. Phil Karlton's famous quip, "There are only two hard things in computer science: cache invalidation and naming things", is funny because it is true. A cache that does not invalidate correctly does not make the system faster; it makes it faster and wrong.

The one symptom that tells you this fork is live: A specific endpoint or query is appearing at the top of your slow query log repeatedly with the same inputs, or a single database table is absorbing a disproportionate share of read load. That is the pattern of cacheable data. The fork is live the moment you notice the repetition.

The default you get if you do not decide: No cache. This is correct for systems where data mutates frequently and staleness is not acceptable. The default becomes expensive when the same expensive computation is repeated thousands of times per minute for the same inputs.
REST vs. gRPC vs. GraphQL.

What is actually being chosen: The contract format and transport protocol for a communication boundary, and consequently, who has power over the contract, how hard versioning is, and what the client's query flexibility looks like.

REST (typically JSON over HTTP/1.1) is the lingua franca of web APIs. Every HTTP client speaks it. The browser, the mobile app, the third party integration, all of them can call a REST API without special tooling. The cost is: there is no enforced schema (unless you add OpenAPI separately), the client gets whatever shape the server decided to return (which may be too much or too little), and versioning is entirely managed by convention.

gRPC uses Protocol Buffers and HTTP/2. The schema is enforced at compile time, if client and server disagree on a field, the build fails. Binary serialization is significantly faster and smaller than JSON. Bidirectional streaming is first class. The cost: not every client can speak gRPC easily (browsers especially), and the tooling is more complex. gRPC is the right choice for high throughput, latency sensitive service to service communication where both ends are under your control.

GraphQL gives the client the power to specify exactly what data it wants in a single request. The client asks for the fields it needs; the server assembles the response. This eliminates over fetching (the server returns too many fields) and under fetching (the client needs multiple round trips to assemble data from several endpoints). The cost: caching is harder (the query is a POST body, not a URL), and the server must implement a resolver architecture that is operationally more complex than a simple REST controller.

The one symptom that tells you this fork is live: You have a mobile app that is calling five separate REST endpoints to assemble a single screen (under fetching), GraphQL. You have two internal services calling each other ten thousand times a second and JSON serialization is showing up in your profiler (high volume internal service), gRPC. You are building a public API that third party developers will call from any language or browser, REST. Each of these smells points to a different option.

The default you get if you do not decide: REST over JSON. This is a reasonable default for almost all cases. The fork becomes live when either performance (gRPC) or client flexibility (GraphQL) is a concrete, measured pain point.
Single Tenant vs. Multi Tenant.

What is actually being chosen: Whether each customer gets their own isolated instance of the system, or whether all customers share one system with logical isolation, and consequently, how you isolate data, how you handle noisy neighbors, and how you price and operate the product.

Single tenancy means each customer has their own deployment: their own database, their own application servers, their own VPC. The data isolation is total. A bug that corrupts one customer's data cannot affect any other customer. But operating one deployment per customer does not scale gracefully, at a hundred customers you have a hundred databases to migrate, a hundred deployments to monitor, a hundred versions to keep in sync.

Multi tenancy means all customers share infrastructure, with a tenant id column in every table (or a separate schema per tenant in Postgres, or a separate RLS policy). Operational efficiency is high: you run one database migration and all customers are upgraded. The risk is that a bug in the tenant isolation logic allows Customer A to see Customer B's data, a catastrophic security failure, and that a heavy customer (the noisy neighbor) can degrade performance for everyone else.

The middle path is increasingly common: shared application tier, separate database per tenant. This gives operational efficiency at the application layer while maintaining strong data isolation. It is more complex to set up but avoids the nightmare of multi tenant data leakage.

The one symptom that tells you this fork is live: You are selling B2B software. The moment your first enterprise customer says "we need to know our data is isolated from other customers", or the moment you have a prospect who is a direct competitor of one of your existing customers, you are at the multi tenancy fork. If you built single tenant and the operational burden of managing hundreds of deployments is becoming real, the fork is live from the other direction.

The default you get if you do not decide: Depends on the origin story. B2C products built quickly default to full multi tenancy because it is operationally simple. B2B products built for enterprise default to single tenancy because the sales conversation demands it. The fork is live when the default is misaligned with what the customers actually need.
Build vs. Buy (or Managed vs. Self Hosted).

What is actually being chosen: Whether to solve a problem by writing custom code (or running open source software yourself), or by paying for a service that solves the problem for you, and consequently, how much control and customization you have versus how much time and operational overhead you save.

This fork appears in disguise constantly. "Should we build our own authentication system or use Auth0?" is build vs. buy. "Should we run our own Kafka cluster or use Confluent Cloud?" is build vs. buy. "Should we write our own PDF generation service or use a third party API?" is build vs. buy.

The buy option trades money for time and operational simplicity. The build option trades time and operational complexity for control, customization, and (at very high scale) cost reduction. The mistake is evaluating only the build cost and forgetting the operational cost: running your own Kafka cluster is not free after you write the code to set it up. It requires ongoing maintenance, version upgrades, capacity planning, incident response. Every "build" decision installs a hidden recurring operational tax.

The right question is: "Is this problem a core differentiator for our product, or is it infrastructure?" Authentication, PDF generation, email delivery, payment processing, and search are rarely differentiators. The email infrastructure does not make Stripe better than its competitors. Stripe's core payment logic does. Stripe should build the payment logic and buy the email delivery.

The one symptom that tells you this fork is live: You are about to write code to solve a problem that is not specific to your product's core logic. Someone on the team says "let's just build a simple version of X", and X is something that has mature commercial or open source solutions. That is the smell.

The default you get if you do not decide: Engineers default to building. Building is what engineers do, and it is satisfying. The buy option requires someone to push back and say "this is not the thing we should be spending time on." That push back is the decision.
Stateless vs. Stateful Services.

What is actually being chosen: Whether a service instance holds no per request or per user state in memory (stateless), so any instance can handle any request, or whether it holds state in memory that must be preserved across requests from the same client (stateful).

Stateless services scale horizontally without coordination. If you need to handle more load, you add instances. A load balancer can send any request to any instance because all instances are equivalent. Horizontal scaling is cheap and operational complexity is low.

Stateful services bind a client to a specific instance, either through sticky sessions, or because in memory state is required for correct operation. WebSocket connections are inherently stateful: a client is connected to a specific server, and if that server dies, the connection dies with it. Gaming servers that hold the live state of a match in memory are stateful. Real time collaborative editing servers that hold a document's operational transform log in memory are stateful.

The practical advice: make services stateless wherever possible. Push state to an external store, a database, a cache, a queue, so the application tier can remain stateless and therefore horizontally scalable without coordination. Reserve stateful services for cases where the latency of external state access is genuinely incompatible with the latency requirement.

The one symptom that tells you this fork is live: You are building a real time feature, a chat connection, a live dashboard, a collaborative tool, and you realize the server needs to "remember" something about a connected client between messages. Or you are debugging a load balancing problem and you discover that certain requests only work on certain servers because of in memory state. Both are the stateful service fork.

The default you get if you do not decide: Stateless, for most HTTP services. The fork becomes live the moment WebSockets, streaming, or low latency in memory state enter the picture.
Vertical Scaling vs. Horizontal Scaling.

What is actually being chosen: Whether to handle more load by making the machine bigger (vertical) or by adding more machines (horizontal), and consequently, what the ceiling of the approach is and how the system must be architectured to exploit it.

Vertical scaling (bigger instances) is operationally simple. There is one server; you give it more CPU and RAM. The application does not need to change. The ceiling is the largest instance your cloud provider offers, which is significant but finite, and the cost grows nonlinearly, doubling the RAM does not double the price, it more than doubles it.

Horizontal scaling (more instances) has no fixed ceiling in theory, you can always add more servers. But it requires the application to be architectured for it: stateless services, sharded data stores, and an awareness that requests will arrive at different instances. Horizontal scaling is the only realistic option for systems that need to handle global traffic spikes measured in orders of magnitude.

This fork is closely related to the stateless vs stateful fork. Stateless services scale horizontally by default. Stateful services require additional engineering to scale horizontally. The decision to scale horizontally is often the forcing function that drives the decision to make services stateless.

The one symptom that tells you this fork is live: Your monitoring shows a single instance at CPU or memory saturation during peak load. The first response, "let's upgrade to a bigger box", is a vertical scaling decision. The question is whether a bigger box is a permanent solution or a short term bridge before horizontal scaling is needed.

The default you get if you do not decide: Vertical, initially. It is operationally simpler. The fork becomes live when the biggest available instance is still not enough, or when the cost curve of vertical scaling becomes unreasonable.

Produce the Artifact.

Below is the cheat sheet that is the deliverable for this rung. Copy it, fill in the "Current Answer" and "Intentional?" columns for your own system, and mark each decision Active, Latent, or Resolved.

Status definitions:
Active: The smell is present right now. This decision is live.
Latent: The smell is not present yet, but you can see it coming within the next 6, 12 months.
Resolved: The decision was made explicitly and the reasoning is documented.

The Recurring Decisions Cheat Sheet.

How to use this cheat sheet:
Print or paste it into a shared doc with your team.
Fill in "Current Answer" for each row based on what the system actually does today, not what you wish it did.
For each row, mark "Intentional?" as Yes (there is a documented reason), No (it was a default), or Unknown (you cannot find the reasoning).
Assign a Status: Active, Latent, or Resolved.
Any row that is Active and Intentional: No is a candidate for the deeper evaluation process in later rungs.

The goal is not to second guess all ten decisions at once. The goal is to make the implicit explicit. Once you can see which decisions were made on purpose and which were defaults, you know where to spend attention.

Pitfalls.

Pitfall 1: Treating these as independent decisions.

They are not. The decisions couple to each other in ways that matter. If you decompose into microservices (decision 1), you will immediately need to decide on synchronous vs. asynchronous communication between them (decision 2), and the communication protocol (decision 6). If you choose horizontal scaling (decision 10), you are almost forced toward stateless services (decision 9). If you choose multi tenancy (decision 7), the consistency question (decision 4) gets much harder.

The fix: When one decision becomes active, scan the cheat sheet and ask which other decisions it is pushing you toward. Note the dependencies explicitly.

Pitfall 2: Deciding all ten at once at the start of a greenfield project.

The instinct to "design the whole architecture upfront" is understandable but expensive. Many of these decisions can be deferred safely, the monolith default is fine for two years; the SQL default is fine until you have real query performance data; the synchronous default is fine until you have measured the coupling cost. Deciding early forces you to commit to constraints you do not yet understand.

The fix: Separate the decisions into "must decide now" (because the cost of changing later is prohibitive) and "can defer" (because the default is acceptable and the real constraints are not yet visible). Rung 5 of this curriculum, on one way doors and blast radius, gives you the framework for that triage.

Pitfall 3: Using the wrong smell to diagnose the fork.

The smells in the cheat sheet are heuristics, not proofs. The slow query symptom might mean you need a cache, or it might mean you need a better index, or it might mean you are running a bad query. The coordination tax smell might mean you need microservices, or it might mean you need a better release process. Do not jump from smell to solution without ruling out the simpler explanations first.

The fix: When a smell appears, write down at least two possible explanations before picking one. Cheap investigations, adding an index, profiling a query, running a load test, are almost always worth doing before committing to an architectural change.

Pitfall 4: Treating "buy" as always cheaper.

The buy option has a sticker price that is visible. The operational cost of "build" is often invisible because it is distributed across engineering time over months. But managed services have their own hidden costs: vendor lock in, feature constraints, pricing changes, dependency on a third party's reliability. "Buy" is not automatically cheaper.

The fix: When evaluating build vs. buy, write down the total cost of ownership for both options over 24 months, not just the initial build or licensing cost. Include the operational tax for build and the lock in risk for buy.

Pitfall 5: Applying the same consistency model everywhere.

The consistency fork (decision 4) is the one most likely to be applied globally and incorrectly. Teams either default to strong consistency everywhere (because it feels safer) or to eventual consistency everywhere (because it scales better) without asking which data classes actually need which model.

The fix: For each consistency decision, name the specific data entity it applies to. "User account balance: strong consistency. Product view count: eventual consistency." Never apply a consistency model to "the system", always apply it to a specific datum.

Terms Used.
Monolith: A system where all components are bundled into a single deployable artifact. Deployment of any component requires deploying the whole.
Microservices: An architecture where each component is independently deployable. The boundary between services is enforced at the network level.
Service decomposition: The general practice of splitting a system into independently deployable units, ranging from a handful of services to the microservices extreme.
Synchronous communication: A call pattern where the caller blocks and waits for the callee to return a result before continuing.
Asynchronous communication: A call pattern where the caller sends a message and continues without waiting for the result. The callee processes the message at its own pace.
Message queue: An intermediary that buffers messages between a sender and receiver, enabling asynchronous communication and decoupling availability.
Relational database (SQL): A database that stores data in tables with enforced schemas, supports multi table joins, and provides ACID transaction guarantees.
Document store (NoSQL): A database that stores data as documents (often JSON), with flexible schemas and access patterns optimized for pre shaped data retrieval.
Strong consistency: A guarantee that any read after a write will return the most recently written value, across all nodes.
Eventual consistency: A guarantee that all nodes will converge to the same value given sufficient time, but reads immediately after a write may return stale data.
Cache: A layer that stores the result of an expensive computation closer to the reader, reducing the need to recompute or re fetch it from the origin.
Cache invalidation: The process of removing or updating a cached value when the source data changes, to prevent stale reads.
TTL (Time To Live): A duration after which a cached value is considered stale and must be re fetched.
REST: Representational State Transfer, an architectural style for APIs using HTTP verbs (GET, POST, PUT, DELETE) and URLs as resource identifiers.
gRPC: A high performance RPC framework using Protocol Buffers and HTTP/2. Commonly used for internal service to service communication.
GraphQL: A query language for APIs where the client specifies the shape of the data it wants, eliminating over fetching and under fetching.
Single tenancy: An architecture where each customer has a dedicated, isolated deployment (database, servers, infrastructure).
Multi tenancy: An architecture where all customers share infrastructure, with logical isolation implemented in the application layer (e.g., tenant id columns).
Noisy neighbor: In a multi tenant system, a customer whose heavy usage degrades performance for other customers sharing the same infrastructure.
Build vs. buy: The decision to solve a problem with custom code (build) or a third party product or managed service (buy).
Vendor lock in: The dependency that accumulates when a system is tightly coupled to a specific vendor's proprietary API, data format, or feature set.
Stateless service: A service that holds no per request or per client state in memory; any instance can handle any request.
Stateful service: A service that holds state in memory that must be preserved across requests from the same client.
Vertical scaling: Increasing capacity by upgrading to a larger, more powerful machine.
Horizontal scaling: Increasing capacity by adding more machines, distributing load across instances.
ADR (Architecture Decision Record): A short document that records the context, options considered, and reasoning behind a significant architectural decision.
Deployment coupling: The property of a system where changes to one module require the entire system to be re deployed.

Going Deeper.

The best way to internalize this map is to apply it to real systems you have worked on. Take the cheat sheet and fill it out for the last three systems you have touched, not hypothetically, but based on what you actually know. Where you find "Intentional? No" and "Status: Active," you have identified the places where real architecture work is needed.

To go deeper on any individual fork:
Martin Fowler's blog (martinfowler.com) has canonical treatments of most of these decisions, particularly on microservices, event driven architecture, and NoSQL patterns.
Designing Data Intensive Applications by Martin Kleppmann is the definitive technical treatment of decisions 3, 4, and 8 in particular.
The original Building Microservices by Sam Newman covers decision 1 and 6 in depth.

Bridge to Rung 3, Surfacing the Real Criteria:

You now have a map of the terrain. The next rung teaches you to decide which fork in front of you actually matters right now, and what the real criteria are for choosing a path through it. Most bad architecture decisions are not made at the wrong fork, they are made with the wrong criteria. The next lesson shows you how to extract the criteria before you compare options, so the comparison has something honest to measure against.


Part 7. Criteria And Constraints.

Surfacing the Real Criteria.
Criteria first, options second: Most bad architecture calls are bad requirements in disguise, pin down what actually matters before you touch a whiteboard.

Tier: Novice Lesson handle: Write a weighted criteria sheet for a real or sample decision: 5, 8 named criteria, each marked hard constraint or weighted preference, with the threshold or weight that makes it real, and at least one explicit non goal.

Intuition.

Imagine you are apartment hunting in a new city. You open a spreadsheet, list three apartments, and start comparing them: square footage, commute time, monthly rent, parking situation, natural light. After an hour of debate you pick the one with the best natural light and the shortest commute.

Two weeks after moving in you discover your company requires you to be on site by 7 AM, and the apartment's parking situation means a 40 minute bus ride. The natural light is gorgeous. You picked the wrong apartment not because you compared poorly, but because you compared the wrong things. You optimized for criteria that felt important instead of criteria that were actually binding.

This is the failure mode that kills architecture decisions. A team spends a week debating whether to use a message queue or a direct HTTP fan out, eventually picks the queue because it "feels more scalable," and then discovers six months later that their actual bottleneck is a single Postgres table that neither option addresses. The queue was not wrong, exactly. It just answered a question nobody had.

The fix is not better comparison. It is better excavation. Before you compare any two options, you need a written list of what the system must do and what qualities it must have, stated precisely enough that someone could tell, without ambiguity, whether a proposed solution passes or fails.

That written list is called a criteria sheet, and producing it is the only thing this lesson is about.

What's actually happening.

When an engineer says "it depends," they are acknowledging that the right answer is a function of context. But "it depends" without enumeration is useless. The skill this lesson builds is converting the implicit list in your head into an explicit, ordered, weighted list on paper. Let's name the components precisely.

Functional requirements vs. quality attributes.

A functional requirement describes what the system does: "users can upload a video," "the API returns the 100 most recent orders for a given customer," "the job scheduler fires tasks no more than once." These are behaviors.

A quality attribute (sometimes called a non functional requirement) describes how well the system does it or what properties it must have while doing it: "the API must return in under 200 ms at the 99th percentile," "the system must handle 50,000 concurrent connections," "the data must be durable across a single availability zone failure." These are constraints on the behavior.

Architecture decisions almost never hinge on functional requirements, any reasonable architecture can be made to implement most behaviors. They hinge on quality attributes, because quality attributes rule out whole families of approaches at once. "Latency under 50 ms at p99" eliminates any path that requires a synchronous round trip to a geographically distant database. "Exactly once delivery" eliminates any queue implementation that cannot produce idempotent consumers. The quality attributes are the real levers.

Hard constraints vs. weighted preferences.

Not all criteria are equal. Some are hard constraints: binary pass/fail lines that eliminate an option outright, regardless of how well it scores elsewhere. Others are weighted preferences: dimensions where more is better (or less is worse) and the best option is the one that scores highest across the weighted sum.

The distinction matters because conflating them produces bad decisions. If you treat a regulatory requirement (GDPR data residency: all user data must live in EU regions) as a weighted preference, you might pick an option that scores 9/10 overall but fails compliance. That option is not "almost good enough." It is disqualified. Hard constraints are not negotiable; they do not trade off against other dimensions.

Weighted preferences, by contrast, require you to be explicit about the relative importance of dimensions. "Performance" and "operational simplicity" are both good things. When they conflict, as they often do, you need to have decided in advance which matters more for this particular system at this particular moment.

Thresholds make criteria real.

A criterion without a threshold is not a criterion. "Low latency" is a direction, not a requirement. "p99 response time under 200 ms, measured at the load balancer, under a sustained load of 5,000 requests per second" is a criterion you can test against. "Scalable" is a direction. "Must handle 10x current traffic (from 500 RPS to 5,000 RPS) without a re architecture, within the current 3 person team's operational budget" is a criterion.

The act of adding thresholds forces two useful conversations:
Where did this number come from? "200 ms" is a common heuristic because research suggests users notice latency above roughly 100, 200 ms in interactive interfaces. But if your system is an overnight batch job, 200 ms is irrelevant. If it is a low frequency financial settlement system, even 5 seconds might be acceptable. The number needs a source: user research, product requirements, a regulatory mandate, a competitive benchmark, or an explicit engineering judgment call.
Is this number actually binding? When you say "200 ms" out loud, stakeholders often reply "well, 400 ms is probably fine too." That is important information. A threshold that nobody will actually enforce is a soft preference masquerading as a hard constraint. Get it on record as a preference so you do not over engineer for it.

Non goals are load bearing.

Every criteria sheet must include explicit non goals: things the system is deliberately not trying to achieve. Non goals do two things. First, they prevent scope creep during evaluation, without them, someone will always propose a requirement that sounds reasonable in isolation but expands the problem. Second, they signal where you are making a deliberate bet that might need to be revisited: "We are not optimizing for multi region active active availability in v1. We accept that a regional outage means downtime." That is a real architectural decision, and it needs to be written down, not merely omitted.

The failure mode: optimizing for a requirement nobody has.

The most common way a criteria sheet goes wrong is not missing a real criterion, it is including a phantom one. Phantom requirements usually come from one of three sources:
Cargo culting: "Netflix uses Kafka, so we need Kafka." The implicit criterion is "must use the same technology as companies we admire," which is not a real criterion.
Resume driven development: The engineer who will build it is excited about a technology, so the criteria sheet gets shaped, subtly or not, to favor that technology.
Premature scale anxiety: "We might have a million users someday." Maybe. But the p99 latency at 100 users is not the same problem as at one million, and designing for the latter when you have the former is a phantom requirement that will cost you velocity without delivering any real value.

The cure is to ask, for every criterion: "What breaks if we miss this threshold? Who specifically is harmed, and by how much?" If you cannot answer that concretely, the criterion is probably phantom.

The workflow (copy this).

Run this procedure every time you are about to make a meaningful architectural decision. "Meaningful" means: the decision will take more than a week to implement, or would be painful to reverse, or affects more than one team.

Step 1: Name the decision in one sentence.

Write down what you are deciding. Not the solution, the question. "Should we use Kafka or direct HTTP fan out for the order events pipeline?" "Should the notification service be an independent microservice or a module inside the monolith?" If you cannot write the question in one sentence without conjunctions, you are looking at two decisions, not one. Split them.

Step 2: List everyone who has a stake in this outcome.

Walk the stakeholder map: the product team (what user or business outcome depends on this?), the engineering team that will build it (what are their constraints and constraints?), the engineering team that will operate it (what is their on call load and tooling?), finance (what does this cost?), security or compliance (what mandates apply?), and any downstream teams whose systems integrate with this one. Each stakeholder group has criteria you might not think of from inside engineering.

Step 3: Conduct short interviews, not surveys.

Do not send a Google Form asking stakeholders to rank importance on a 1, 5 scale. Sit with them for 20 minutes and ask:
"What does success look like to you, specifically?"
"What would cause you to say this was the wrong call a year from now?"
"What is the one thing this system absolutely cannot do, or absolutely must do?"
"Are there any constraints, budget, compliance, team size, deadline, that are non negotiable?"

Write down their exact words before translating them into engineering language. The translation often loses nuance. "I need to be able to fix it myself at 2 AM" is different from "the system must have a low operational burden", the first one implies team skill constraints and tooling preferences that the second does not capture.

Step 4: Separate what you heard into functional requirements and quality attributes.

Go through your notes and sort each thing you heard into: behaviors the system must exhibit (functional), or properties the system must have (quality). Do not discard the functional requirements, they are important for scoping, but know that the quality attributes are where the architecture lives.

Step 5: For each quality attribute, write a threshold.

Do not allow vague direction words. Replace every instance of:
"fast" becomes "p99 latency under X ms at Y RPS, measured at Z"
"scalable" becomes "must handle X times current peak without rearchitecting, within Y team months of work"
"reliable" becomes "must achieve X nines of uptime, meaning no more than Y minutes of downtime per Z period; or: must not lose a write once committed"
"cheap" becomes "monthly cloud spend must stay under $X at current scale"
"maintainable" becomes "a mid level engineer with no prior context must be able to diagnose and fix a p1 incident in under Y hours using only existing runbooks"

If you cannot write the threshold, that is a signal: either the criterion is phantom (remove it), or you need to do discovery work to find the real number before proceeding.

Step 6: Classify each criterion as hard constraint or weighted preference.

Ask: "If a solution fails this, is it automatically disqualified, no matter how well it does on everything else?" If yes: hard constraint. If no: weighted preference.

For weighted preferences, assign a weight (1, 5 or a percentage) that reflects how much this criterion matters relative to the others. Be honest. If team size is 3 and everyone is already stretched, operational simplicity might genuinely outweigh raw performance. Write that down.

Step 7: List explicit non goals.

Write down at least two things you are explicitly not trying to achieve in this decision. Common ones:
"We are not optimizing for multi region failover in this iteration."
"We are not trying to support more than X tenants in v1."
"We are not trying to minimize infrastructure cost below the current budget."
"We are not trying to pick a technology that will work for the next 10 years, we are picking what will work for the next 18 months."

Step 8: Get the sheet in front of at least one other engineer and one non engineer stakeholder.

The engineer will catch missing technical constraints. The non engineer will catch where engineering has translated a business requirement into something the business does not actually recognize. Both types of misreadings are common and both are fatal.

Step 9: Freeze the sheet before you look at options.

This is the hardest step. Once you start evaluating options, the temptation is to add criteria that favor the option you prefer, or remove criteria that disqualify it. If the sheet changes after you start evaluation, document why, because a stakeholder changed their mind, or because discovery revealed a new constraint, and restart the evaluation. Do not silently reshape the criteria to fit the answer.

Produce the artifact.

Below is a worked example and then a blank template.

Worked example: Notification delivery service.

Decision: Should the notification delivery service (email + push + SMS) be extracted from the monolith into a standalone service, or remain as an embedded module?

Context: E commerce platform, 200k monthly active users, 3 person backend team, 18 month runway, 2 engineers who have run microservices in production before.

Criteria sheet

Non goals:
We are not trying to build a multi tenant notification platform that other teams or products could use. This is for this product only.
We are not trying to achieve notification delivery SLAs stronger than p95 targets above. We are not a mission critical alert system.
We are not evaluating whether to change notification providers (SendGrid, Twilio). That is a separate vendor decision.

Reading this sheet:

Hard constraints 2, 5, and 6 are filters. Any option that violates them is out. An extracted microservice that requires a dedicated on call rotation fails criterion 2 immediately, regardless of how well it scores on blast radius isolation. An embedded module that cannot enforce opt out propagation within 24 hours fails criterion 5.

Weighted preferences 1, 3, 4, and 7 are scored. After filtering, you score remaining options on these four dimensions, multiply by weight, sum, and compare. Criterion 3 (blast radius isolation, weight 4) matters twice as much as criterion 4 (deployment independence, weight 2). If two options are equivalent on blast radius and one is better on deployment independence, you take the better one, but not at the cost of blast radius.

The non goals tell the evaluator what not to add. If someone proposes a criterion like "must support white labeling for future B2B customers," the non goals section is the answer: that is explicitly out of scope for this decision.

Blank template.

Fill in this template before you produce any candidate options. If a cell is empty, that is a gap in your understanding, not an acceptable blank.

Pitfalls.

Pitfall 1: Writing criteria after you have already decided.

Symptom: The criteria sheet mysteriously fits exactly one option. Every threshold is calibrated to just barely include the preferred choice and just barely exclude the alternatives.

Fix: Write the criteria sheet before you name any candidate options. If you have already been thinking about options, put them in a separate document and do not look at it until the criteria sheet is frozen and reviewed by someone who has not seen your preferred option.

Pitfall 2: Using direction words instead of thresholds.

Symptom: The sheet contains "fast," "scalable," "reliable," "maintainable," "cheap," or "simple" without a number attached.

Fix: For every direction word, ask: "What is the worst acceptable value of this property?" That number is your threshold. If you genuinely cannot answer, mark the criterion as an open question and assign someone to find the answer before evaluation proceeds.

Pitfall 3: Missing the actual decision makers.

Symptom: The criteria sheet reflects only engineering concerns. Later, a non engineer stakeholder blocks the chosen option on a criterion that was never on the sheet (compliance, cost, organizational politics).

Fix: Before you finalize the sheet, explicitly walk it past product, legal/compliance, finance, and whoever owns the team's roadmap. Twenty minutes each. You are not asking them to approve the criteria, you are asking them if you have missed anything that would make them object to the eventual choice.

Pitfall 4: Too many weighted criteria, all at the same weight.

Symptom: The sheet has eight weighted preferences all at weight 3/5, so the scoring is noise. Any option with a slight advantage on any dimension "wins."

Fix: Force differentiation. At least one criterion should be weight 5 (most important) and at least one should be weight 1 (least important, but still on the sheet because it is real). If you cannot rank your preferences, you have not thought hard enough about the actual tradeoffs yet.

Pitfall 5: Phantom criteria from premature scale anxiety.

Symptom: The sheet includes "must support 10 million concurrent users" for a system that currently has 2,000 daily active users and no meaningful growth hypothesis.

Fix: Ask the scale anxiety question: "What breaks if we miss this threshold, who specifically is harmed, and when does that happen?" If the answer is "well, if we grow a lot, someday." the criterion is phantom. Replace it with a reversibility criterion instead: "Must not make it catastrophically difficult to scale to 10M users if growth justifies it." That is a real, testable criterion about architectural flexibility, not an ungrounded demand for a system that does not need to exist yet.

Pitfall 6: No non goals.

Symptom: The criteria sheet has no non goals section, or it has vague non goals like "we are not trying to over engineer this."

Fix: Non goals must be specific enough to resolve a real argument. "We are not building for multi tenancy" resolves the argument about whether to add a tenant id column to every table. "We are not trying to achieve sub 10ms latency" resolves the argument about whether to add an in process cache. If a non goal would not resolve any real argument, it is too vague to be useful.

Pitfall 7: Treating the criteria sheet as permanent.

Symptom: The criteria sheet gets written, gets used to pick an option, and is then filed away and never updated. Six months later, the system is re architected under constraints that were never written down.

Fix: The criteria sheet is a living document for the duration of the decision. Once the decision is made, it gets archived in the ADR (Architecture Decision Record, see L05) as the "why" behind the "what." If circumstances change (new regulatory requirement, the team doubles in size, a product pivot changes the volume projections), the ADR should be revisited and either reaffirmed or superseded.

Terms used.
Functional requirement: A behavior the system must exhibit, what it does, not how well it does it. Example: "The system must send an email when an order is placed."
Quality attribute (non functional requirement): A property the system must have while exhibiting its behaviors. Example: "The email must be sent within 30 seconds of order placement at p95."
Hard constraint: A criterion that is binary pass/fail. An option that fails a hard constraint is disqualified regardless of its score on other dimensions. Example: "All data must reside in EU West regions (GDPR)."
Weighted preference: A criterion where performance is a spectrum and more is better (or less is worse). Options that pass all hard constraints are ranked by their weighted score across preferences. Example: "Operational simplicity (weight 4/5)."
Threshold: The specific, measurable value that defines the boundary of a criterion. Turns a direction word into something testable. Example: "p99 200 ms at 5,000 RPS."
Non goal: An explicit statement of what the system is deliberately not trying to achieve in this decision. Prevents scope creep and records deliberate bets.
Phantom requirement: A criterion that sounds real but is not backed by an actual user need, business outcome, or constraint. Common sources: cargo culting, resume driven development, premature scale anxiety.
Criteria sheet: The written artifact produced by this lesson: a table of 5, 8 named criteria, each marked hard constraint or weighted preference, with threshold or weight, source, and at least one explicit non goal.
Stakeholder map: The set of people and groups whose work or outcomes are affected by the decision. Engineering, product, legal/compliance, finance, and downstream teams are common stakeholders missed in architecture exercises.
Open question: A criterion where the threshold is a guess that should be resolved by a spike, interview, or experiment before the evaluation proceeds. Open questions are not a reason to delay the criteria sheet, they are things to track and close.

Going deeper.

Practice: Take a real decision your team made in the last six months, a database choice, a framework upgrade, a service split. Reconstruct what the criteria sheet would have looked like if you had written one. Then compare it to what actually drove the decision. Are there criteria on your reconstructed sheet that were never explicitly discussed? Are there things that drove the decision that never made it to the sheet? That gap is the cost of skipping this step.

Read: The RFC and ADR (Architecture Decision Record) literature gives you formats for capturing the criteria sheet as part of a durable decision record. Michael Nygard's original ADR proposal (freely available online) is worth reading for context. The "Context" section of an ADR is exactly where the criteria sheet lives.

Next: L04, Comparing Options Against Criteria. Once the criteria sheet is frozen, the comparison is almost mechanical: you generate real candidate options, score each one against the hard constraints and weighted preferences, and flag where a score is a guess that needs a cheap experiment to validate. The criteria sheet you built in this lesson is the scoring rubric for that exercise. The quality of the comparison is entirely determined by the quality of the criteria.


Part 8. Options Vs Criteria Matrix.

Comparing Options Against Criteria.
Traceable over intuitive: A decision matrix turns your criteria sheet into a head to head comparison where every score has a reason and every guess has a flag.

Tier: Novice Lesson handle: Build a decision matrix: options as columns, weighted criteria as rows, each cell scored with a one line justification and a confidence flag, ending in a provisional pick and the single experiment that would most change the answer.

Intuition.

Imagine you are buying a used car. You have already done the work from L03: you know you need something reliable for a 45 minute highway commute, that you have $12,000 to spend, and that cargo space matters because you haul gear on weekends. You have your criteria written down with weights.

Now you walk onto the lot and the first car you see is a clean 2019 Honda Civic. It is priced right, it looks great, and your gut says yes. You pull out your phone and start researching, but you are only researching that Civic. You are trying to confirm a decision you have already made emotionally rather than compare it against anything.

This is the anchor trap, and it kills more architecture decisions than any technical mistake. The first option you seriously consider becomes the default. Everything else gets evaluated as a deviation from it rather than as a genuine alternative.

The decision matrix is the antidote. It forces you to generate real alternatives before you start scoring, then score all of them against the same criteria with the same rigor. The Civic might still win, but now it wins because it actually scored better, not because it walked onto the lot first.

In backend architecture, the anchor is almost always the thing someone already built or the thing someone read about last week. "We should use Kafka" arrives with the same confidence as "we should buy that Civic" and with the same absence of comparison. The decision matrix does not prevent Kafka from winning. It prevents Kafka from winning by default.

What's actually happening.

The comparison problem.

When you compare options informally, two failure modes dominate.

The first is selective criteria application: you unconsciously apply different criteria to different options. You ask "but can it scale?" about the boring option and never ask it about the exciting one. The matrix forces every option through every criterion.

The second is confidence conflation: you treat things you know for certain the same as things you are guessing. "PostgreSQL handles 10,000 writes/second at our schema complexity" might be a fact you measured. "Cassandra would handle it better" is almost certainly a guess. When both live in the same sentence, you cannot tell which beliefs are load bearing. The confidence flag in the matrix separates facts from guesses and points you toward the experiments that matter.

Weighted scoring.

A decision matrix has three structural elements:

Options are the columns. Each is a genuine candidate, meaning something you could actually implement. You need at least three, the "do nothing / keep what you have" option, the simplest possible new option, and the option that maximizes the highest weighted criterion. More than five and the matrix becomes a spreadsheet project rather than a decision tool.

Criteria are the rows. These come directly from your L03 criteria sheet, do not invent new criteria during scoring, because that is how you retroactively justify the option you already prefer. Each criterion carries a weight (1, 5 or a percentage). Higher weight means a criterion can swing the outcome; lower weight means a criterion is a tiebreaker at best.

Scores are the cells. Each cell is a number (1, 5 works well) plus a one line justification plus a confidence flag (H / M / L, High, Medium, Low). The number without the justification is an opinion. The justification without the confidence flag pretends everything is equally known. You need all three.

The final row is a weighted sum: for each option, multiply each score by its criterion weight and add. This gives you a number to sort by. The number is not the decision, it is the structured opinion your current knowledge supports.

The role of the spike.

Wherever you wrote L (Low confidence) in a cell, you have identified a guess that could change the outcome. Rank those guesses by their potential impact: a low confidence score on a weight 5 criterion is dangerous; a low confidence score on a weight 1 criterion is fine to live with. The single highest impact low confidence cell is where your spike goes.

A spike is a small, timeboxed investigation, a proof of concept, a benchmark, a conversation with someone who has run the system in production, designed to convert a guess into a fact. One good spike before committing is worth more than a month of architecture discussion. You do not spike everything; you spike the one thing that would most change the answer.

Timeboxing to avoid paralysis.

A decision matrix is a tool, not a religion. The point is to make a traceable decision faster and with more confidence, not to achieve certainty before moving. Timebox the matrix exercise: for most backend decisions a staff engineer should be able to produce a draft matrix in two to four hours and a refined one (after any spikes) in one to two days. If you are still adding rows and columns after that, you are procrastinating with extra steps.

The provisional pick at the bottom of the matrix is explicitly provisional. It says: "Given what we know now, this option scores best. Here is the one experiment that would change the answer. If we run that experiment and the result holds, this becomes the committed pick."

The workflow (copy this).

Time budget: 2, 4 hours to draft, 1, 2 days if a spike is needed.

Step 1, Bring your criteria sheet.
Do not start until L03 is done. You need criteria that are already weighted and measurable. If you are tempted to run this lesson without L03, you will invent criteria on the fly to justify the option you prefer. Do the prior work.

Step 2, Generate at least three options before evaluating any.
Write them all down before you score a single one. Required candidates:
Option A: "Do nothing / keep what we have." This is almost always a legitimate option and it is almost always omitted because it feels defeatist. It is not. It is the baseline every other option must beat.
Option B: The simplest thing that could possibly work. One database, one server, no new infrastructure. Boring on purpose.
Option C+: Options that maximize one or more of your highest weighted criteria, even if they introduce complexity.

Cap at five options. If you have more than five serious candidates, do a quick pass to eliminate options that fail a hard constraint (from L03) before building the matrix.

Step 3, Build the skeleton.
Create a table. Options are column headers. Criteria (with weights) are row labels. Leave cells empty for now. Add a "Weighted Total" row at the bottom.

Step 4, Score each cell independently.
For each (option, criterion) pair:
Write a score from 1 to 5 (5 = excellent fit, 1 = poor fit).
Write a one line justification. This forces you to have a reason. If you cannot write one, your score is a guess, mark it L.
Write a confidence flag: H (you measured it or have direct production experience), M (you have strong indirect evidence, benchmarks, credible case studies, architectural reasoning), L (you are extrapolating or guessing).

Do not let one person fill in the whole matrix alone. Disagreements on scores or confidence levels are signal, they mean two people have different models of reality, and you want to surface that before committing.

Step 5, Compute the weighted totals.
For each option: sum of (score no weight) across all criteria. Write the totals in the final row.

Step 6, Identify the highest impact low confidence cell.
Look at every L cell. For each, compute (weight no score) to estimate its potential impact on the total. The L cell with the highest impact is your spike target. Write it down explicitly: "The single experiment that would most change this answer is."

Step 7, Write the provisional pick.
State which option has the highest weighted total and why. Note the caveats, which criteria it scores poorly on, which L cells could flip it. If the spike is cheap (a few hours), run it and return to Step 4 with the result. If the spike is expensive, the provisional pick becomes the committed pick with a logged assumption.

Step 8, Hand the matrix to a skeptic.
Ask them to find the one score they would change and why. If they change it, update the cell and recompute. If the outcome flips, your decision was sitting on a single assumption, that is important to know before committing.

Produce the artifact.

Below is a worked example. The scenario: a team is choosing a job queue for an internal background processing service. The service processes image thumbnails on upload. Current volume is 200 jobs/day; projected 18 month volume is 50,000/day. The team is three engineers, all comfortable with Python and PostgreSQL. No dedicated ops person.

Criteria (from L03 criteria sheet):

Options:
Note: weighted total = sum of (score no weight) per row.

Hard constraint check:
C2 (throughput): Option A fails, score 2 with "H" confidence and a hard constraint. Option A is eliminated.
C3 (delivery): All remaining options have scores ≥ 3. Option C has an M confidence score of 3, flag for review.

Highest impact low confidence cell:
Option C / C3: confidence M, score 3, weight 4, potential swing of up to 8 weighted points if Celery acks are actually misconfigured in our standard setup. Option D / C6: confidence M, score 1, weight 2, potential swing of 4 points; smaller impact.

Spike target: "Set up Celery with Redis locally, send 100 jobs, kill the worker mid job, and confirm jobs are re queued with our default config. Time budget: 2 hours."

Provisional pick: Option B (PostgreSQL backed queue), weighted total 85.

Rationale: highest score by a significant margin (85 vs 77 for SQS, 66 for Redis). Wins on operational simplicity, the highest weighted criterion, because it requires no new infrastructure. Strong delivery guarantee. Only gap is queue visibility (C4 = 3), which can be addressed with a lightweight dashboard after launch.

The spike on Option C / C3 could improve C's score, but even a perfect score there (20+20+20+12+6+6 = 84) would not beat Option B. Option B's lead is robust to the main uncertainty.

Decision matrix template (blank):

Pitfalls.

Pitfall 1: Building the matrix around a decision you have already made.

Symptom: Your preferred option scores 5 on every high weight criterion. The criteria weights conveniently match the preferred option's strengths. No cell is marked L because you wrote the scores with confidence that was borrowed from your conclusion.

Fix: Generate the options list before you look at the criteria weights. Score every option before you compute any totals. Ask someone who was not in the room to pick the highest score option from your matrix before telling them which one you were expecting to win.

Pitfall 2: Omitting "do nothing".

Symptom: The matrix compares three new architectures but never asks whether the current system, with minor fixes, is good enough.

Fix: Always include the current state as an explicit option with an explicit score. Sometimes it wins. When it does not, the matrix shows concretely why the migration is worth its cost, which you will need when you explain the decision to the team.

Pitfall 3: Inventing criteria during scoring to defend a score.

Symptom: You are filling in the matrix and you notice Option B scores poorly on something you care about, so you add a new criterion row to capture it.

Fix: Criteria are frozen before scoring starts. They come from L03. If you discover a criterion you genuinely missed, stop, add it to the criteria sheet with an explicit weight and rationale, then score all options on it, not just the one that prompted it. Never add a criterion that only affects one option.

Pitfall 4: Treating all low confidence scores as equally risky.

Symptom: You have six L cells, you note them all as "things to verify someday," and the spike never happens.

Fix: Compute the impact of each L cell explicitly: (weight no potential score swing). Only the top one or two matter before committing. The others are acceptable uncertainty, log them as assumptions in the ADR (coming in L05) and move.

Pitfall 5: Analysis paralysis, the matrix expands forever.

Symptom: You keep adding options, refining criteria, splitting scores, requesting more data. Two weeks in, nothing has been decided.

Fix: The timebox is not optional. Two to four hours for a draft. One to two days if a spike is required. If you cannot make a provisional pick within that budget, the problem is not the matrix, the problem is that you are using the matrix to avoid a decision you are afraid of. Name that fear out loud; it is usually faster to address it directly than to research it away.

Pitfall 6: Scoring options in the wrong order.

Symptom: You score your preferred option first, then use it as a reference point for all other scores. Every other option is "slightly worse" or "slightly better" on each dimension, anchored to the first score you wrote.

Fix: Score all options on one criterion at a time, not one option across all criteria. Go row by row, not column by column. This forces you to compare apples to apples for each dimension before moving to the next.

Pitfall 7: Ignoring the hard constraints as an elimination pass.

Symptom: An option fails a hard constraint (a must have from L03) but still ends up in the final comparison because it has a high weighted total.

Fix: Run the hard constraint check as a pre filter before you compute totals. Any option that fails a hard constraint, regardless of its score, is eliminated. A system that cannot meet a must have is not a candidate, no matter how well it scores on nice to haves.

Terms used.
Decision matrix: A structured table where options are columns, weighted criteria are rows, each cell contains a score and justification, and the final row is a weighted total, making the comparison traceable rather than intuitive.
Anchor trap: The cognitive bias where the first option seriously considered becomes the default; all subsequent options are evaluated as deviations from it rather than as independent candidates.
Confidence flag: A label attached to each cell score indicating how well evidenced the score is: H (measured or direct experience), M (strong indirect evidence), L (extrapolation or guess). Separates facts from guesses.
Spike: A small, timeboxed investigation, proof of concept, benchmark, or expert conversation, designed to convert a specific low confidence guess into a high confidence fact before committing.
Weighted total: The sum of (score no criterion weight) across all criteria for a given option. The number is not the decision; it is the structured opinion your current knowledge supports.
Provisional pick: The option with the highest weighted total at the end of the matrix exercise, held explicitly as provisional until the highest impact spike result is known.
Hard constraint elimination: The pre filter step that removes any option failing a must have criterion before weighted totals are computed.
Row by row scoring: Scoring all options on one criterion before moving to the next, to prevent anchoring one option's scores to another's.
Criteria freeze: The rule that no new criteria may be added after scoring begins, to prevent retroactive justification of a preferred option.

Going deeper.

Practice drill: Take a decision your team made in the last six months, any architectural choice, and reconstruct the matrix retroactively. What were the real options? What were the actual criteria and weights? Where would the low confidence cells have been? Does the matrix support the decision that was made, or does it surface an assumption that was never tested? Retroactive matrices are surprisingly revealing.

Read next: L05, One Way Doors, Blast Radius, and the Decision Record. The matrix tells you what to pick. L05 tells you how seriously to treat the choice: calibrating the depth of your analysis against how reversible the decision is, and capturing the reasoning in a format your future team can interrogate. The ADR is how the matrix becomes institutional memory rather than a document no one can find.


Part 9. Reversibility Blast Radius Adr.

One Way Doors, Blast Radius, and the Decision Record.
Calibrate rigor to reversibility: the depth of analysis a decision deserves is proportional to how expensive it is to undo, and every decision worth making is worth writing down.

Tier: Intermediate Lesson handle: Author a complete Architecture Decision Record for a decision from the previous rungs, explicitly classifying it as a one way or two way door, stating the blast radius, and listing the trigger conditions that would reopen it.

Intuition.

Imagine two doors in a hallway. The first is a standard door, push it open, walk through, change your mind, walk back. The second is an airlock: once you step through and the outer door seals, the pressure equalizes, and returning requires a full repressurization cycle that takes 20 minutes and disrupts everyone in the building.

You would treat those two doors differently before stepping through them. For the regular door, a quick glance is enough, the cost of being wrong is trivial. For the airlock, you stop. You double check the room number. You ask someone who has been in there before. You mentally rehearse what you will do if the room is wrong.

Architecture decisions are the same. Most are regular doors. A few are airlocks. The single biggest source of wasted analysis in software teams is applying airlock level rigor to regular doors, and the single biggest source of catastrophic architectural mistakes is treating an airlock like a regular door.

The mental move this lesson teaches is: before you analyze a decision, classify its door type. That classification sets your analysis budget, your confidence threshold, and the format of whatever you write down.

The thing you write down is called an Architecture Decision Record, or ADR. An ADR is not a design document (those describe systems), not a ticket (those track work), and not a postmortem (those explain failures after the fact). An ADR is a durable record of why a specific choice was made at a specific moment under specific constraints. It is the team's defensible memory.

What's Actually Happening.

Two Way Doors and One Way Doors.

Jeff Bezos popularized this framing in Amazon's 2015 shareholder letter, but the underlying idea is older, it is just the economics of reversibility.

A two way door is a decision where, if it turns out to be wrong:
The rollback cost is low (hours to days of engineering, not months).
The blast radius is contained (one service, one team, one data store).
No external contracts depend on it (no clients, SLAs, or third parties are coupled to the choice).

Examples: which logging library to use, whether to add a Redis cache in front of a hot read path, how to structure the internal modules of a new service, which HTTP router to use in a Go binary.

A one way door is a decision where reversal is expensive enough that it materially affects the team's trajectory:
The rollback cost is high (requires a migration, a protocol change, or coordinated cutover across many systems).
The blast radius is wide (other teams' services, customer data, a public API contract, or a billing model depend on it).
External parties have coupled themselves to the outcome (a client SDK, a documented API, a data warehouse ETL, a contractual SLA).

Examples: the wire protocol between your service and its clients (once SDKs ship, changing it breaks them), the primary data model for your most read entity, whether you run multi tenant or single tenant infrastructure, the event schema published to a Kafka topic consumed by six downstream teams.

The distinction is not binary, it is a spectrum, but polarizing it into two buckets is a useful forcing function. When you classify, you are really asking: if I am wrong, what does fixing it cost?

Blast Radius.

Blast radius borrows military language deliberately: it means "how much gets damaged if this choice detonates." You measure blast radius along three dimensions:
Scope, How many systems, teams, or customers are affected by a bad call? A choice scoped to a single internal microservice has a small scope. A choice about how authentication tokens are structured affects every service that issues or validates tokens.
Depth, How deeply embedded does the choice become? A feature flag is shallow, you can flip it. A denormalized data model baked into 40 SQL queries across 8 services is deep, you cannot flip it without touching all 40 queries.
Speed of propagation, How fast does a wrong call become load bearing? A schema change that ships in one migration and is immediately depended on by production traffic is propagating fast. A database index change that only affects query plans propagates slowly because query plans are re evaluated automatically on rollback.

Blast radius drives your confidence threshold: the wider the blast radius, the more certain you need to be before committing.

Second Order Effects and Foreclosed Options.

The most underestimated dimension of one way doors is not the cost of reversal, it is what the choice forecloses.

When you choose a relational database for your primary data store, you are not just choosing PostgreSQL. You are foreclosing the ability to horizontally shard writes trivially, because relational transactions assume a single source of truth. That second order effect may not matter for years, and then you hit 50,000 writes per second and suddenly you are living in the consequence.

When you choose to build a monorepo with a shared internal library that all services import, you are not just choosing a code organization pattern. You are foreclosing the ability to deploy services at different cadences without coordinating library versions, a second order coupling that becomes painful when Team A wants to ship weekly and Team B ships quarterly.

The discipline is to ask, for every one way door: what can we no longer do easily once we walk through this? Write that list down. It belongs in the ADR under "Consequences."

Cost of Delay vs. Cost of Being Wrong.

Every decision also has a temporal pressure. Waiting to decide is not free, markets move, competitors ship, team momentum stalls. The calculus is:
Cost of delay: What value or advantage do we lose for every week we do not decide?
Cost of being wrong: What does it cost, in engineering, in customer trust, in money, if we decide now and the decision turns out to be wrong?

For two way doors, cost of delay is usually high relative to cost of being wrong (low). Decide fast, move on.

For one way doors, cost of being wrong can be catastrophic relative to cost of delay (often low, at least in the short term). Invest in the analysis, run the spike, consult the stakeholders.

This is why senior engineers seem "slow" on certain decisions: they have learned to feel the asymmetry. A junior engineer sees a slow decision and thinks "analysis paralysis." A staff engineer sees the same decision and thinks "appropriate rigor for a one way door."

The Architecture Decision Record.

An ADR is a short, structured document that captures the reasoning behind a significant architectural choice. The most widely used format (Michael Nygard's original, from 2011) has five sections:
Title, Short, imperative. "Use PostgreSQL as the primary store for user records." Not "Database decision."
Context, The forces at play. What is the current situation? What constraints are non negotiable? What are we optimizing for?
Decision, The choice itself, stated plainly.
Consequences, Both positive and negative. What gets better? What gets harder? What is now foreclosed?
Status, Proposed, Accepted, Deprecated, Superseded.

This lesson adds three fields that the original format omits but that are essential for staff level practice:
Door type, One way or two way, with a brief rationale.
Blast radius, Scope, depth, speed of propagation.
Trigger conditions, The specific, observable events that would force this decision to be reopened. Not "if things change", that is useless. Specific thresholds: "if write throughput exceeds 20,000/sec on the primary," "if a second tenant requires data isolation below the application layer," "if the API is consumed by more than three external clients."

The trigger conditions field is what separates a good ADR from a bad one. Without it, the ADR is a tombstone, it records a choice but gives no guidance on when to revisit. With it, the ADR is a live document: it tells the team exactly when the reasoning expires.

The Workflow (copy this).

Run this workflow every time you are about to make a significant architectural decision. "Significant" means: it will be hard to undo, it affects more than one team or system, or it constrains future choices in ways that are not obvious.

Step 1: Name the decision precisely.

Write one sentence in the form: "We are deciding whether to specific action in order to goal."

Bad: "We need to think about our database."
Good: "We are deciding whether to adopt PostgreSQL or DynamoDB as the primary store for the Orders entity, in order to support 10,000 writes/sec at P99 50ms."

The precision matters because vague decisions produce vague ADRs that no one consults.

Step 2: Classify the door.

Ask: if we choose this and it is wrong, what does reversal cost? Be specific, estimate in engineering weeks, not adjectives.
Under 2 weeks of engineering, scoped to one team: two way door.
2, 8 weeks, touches multiple systems or requires a migration: borderline, lean toward one way.
Over 8 weeks, requires coordinated cutover, affects external parties or customer data: one way door.

Write down your classification and the reasoning. If two people on the team disagree on the classification, that is itself valuable information, surface the disagreement, do not paper over it.

Classifying a decision's door type sets the analysis budget for everything that follows.

Step 3: Set your analysis budget.

Two way door: time box analysis to half a day. Make a decision by end of day. Document in one paragraph.

One way door: justify investing days to a week. Run a spike if there is a factual unknown (load test, prototype, cost estimate). Consult stakeholders who will be downstream of the choice. Schedule a decision review.

Step 4: Map the blast radius.

For the top two or three options, answer:
Which systems would need to change if this option turns out to be wrong?
Which teams would be affected?
How fast does the choice become load bearing (hours, days, months)?
What does this option foreclose?

You are not trying to be exhaustive, you are trying to catch the non obvious second order effects.

Step 5: Check the cost of delay vs. cost of being wrong asymmetry.

Ask: is there meaningful value in waiting two more weeks to gather information? If yes, and the cost of being wrong is high, wait and gather it. If cost of delay is high (team is blocked, a launch depends on this, a competitor is moving), accept the uncertainty and document it explicitly in the ADR.

Step 6: Draft the ADR.

Use the template in the next section. Fill every field. Leave no section blank, if you cannot fill a section, that is a signal the decision is not ready to make.

Step 7: Review the trigger conditions.

Before finalizing, ask: "What would have to be true, six months from now, for us to regret this?" Turn each answer into a specific, observable trigger condition. Write them down.

Step 8: Circulate and accept.

For one way doors: share with affected teams, give 48 hours for comment, update based on feedback. Change status from Proposed to Accepted only after review.

For two way doors: share for awareness, not approval. No blocking review needed.

Step 9: File it where future engineers will find it.

An ADR that lives only in someone's head or in a Slack thread is worthless. It belongs in version control, co located with the code it governs, or in a dedicated directory.

Produce the Artifact.

Below is a filled in ADR template using a concrete decision from the prior rungs of this guide: whether to adopt an event driven architecture (Kafka) or synchronous REST calls for inter service communication in a nascent e commerce platform.

ADR 007: Inter Service Communication Protocol.

Date: 2024 03 15
Author: Platform Team
Status: Accepted
Supersedes: ADR 002 (initial service mesh decision, now obsolete)

Context.

We are building out a three service backend: Orders, Inventory, and Notifications. Currently all three communicate via synchronous REST calls. We are seeing two pain points:
When Inventory is slow (P99 800ms), Orders' P99 degrades because it calls Inventory synchronously during checkout.
Notifications are triggered from four places in Orders and two in Inventory. Every new notification type requires changes in both services.

We considered two options during the criteria and comparison rungs (see L03 criteria sheet, L04 comparison matrix):
Option A: Keep synchronous REST, add circuit breakers and bulkheads.
Option B: Introduce Kafka; Orders and Inventory emit events; Notifications subscribes.

Current scale: 500 orders/day. Projected 12 month scale: 20,000 orders/day. Team size: 4 engineers, no dedicated ops.

Door Type.

One way door.

Rationale: Adopting Kafka changes the communication contract between all three services. Once Notifications subscribes to order.created and inventory.adjusted events, rolling back means re adding synchronous call sites in Orders and Inventory, rewriting Notifications' ingestion logic, and doing a coordinated cutover, estimated at 3, 5 weeks of engineering across two teams. Additionally, once we publish an event schema, downstream consumers (including future services) will couple to it, making schema changes expensive.

If this were purely internal to one service with no external contract, it would be a two way door. The external contract (the event schema consumed by Notifications and future services) is what crosses it into one way territory.

Decision.

We will keep synchronous REST for Order becomes Inventory calls (circuit breaker added) and introduce Kafka only for the Notifications fan out.

This is a hybrid: we take the event driven benefit where it buys the most (decoupling Notifications from six call sites) without committing the entire communication layer to Kafka before we have operational experience running it.

Blast Radius.

Scope: Orders, Inventory, Notifications services. No external clients (API is internal only at this stage). One downstream team (Growth) has expressed intent to consume notification events in Q3, their coupling is prospective, not yet live.

Depth: Notifications' entire ingestion layer will be rebuilt around Kafka consumption. This is moderately deep, rolling back requires rewriting that layer. Orders and Inventory gain a new Kafka producer dependency, but their existing REST API is unchanged, making their blast radius shallower.

Speed of propagation: The event schema becomes load bearing on deploy day. A bad schema choice will be in production traffic immediately. We will mitigate by using Avro with a schema registry, which allows additive evolution.

Foreclosed options:
We cannot trivially move Notifications back to polling without a significant rewrite.
We are implicitly adopting an at least once delivery model for notification events. Exactly once semantics would require idempotency keys in Notifications' consumer, which we are not building now. This means duplicate notifications are possible during Kafka redelivery, acceptable for "your order shipped" emails, unacceptable for "your payment was charged." We will document which notification types are not safe to duplicate and route those through the synchronous path.

Consequences.

Positive:
Notifications team can add new notification types without touching Orders or Inventory.
Orders P99 is no longer coupled to Notifications latency.
Natural audit log of all order and inventory events, usable for future analytics.

Negative:
We now operate a Kafka cluster. Estimated ongoing ops burden: 2 hours/week at this scale. We are using Confluent Cloud managed to cap this.
Debugging notification failures requires tracing through Kafka consumer lag, not just reading a synchronous call stack. Team needs to learn new observability patterns.
Eventual consistency: a notification may fire 200ms after the order is confirmed, not synchronously with the API response. Acceptable for our use case.
The Growth team's prospective consumption of our event stream means we need to treat the schema as a public contract sooner than we would like.

Trigger Conditions.

The following observable events would force us to reopen this decision:
Kafka consumer lag exceeds 60 seconds for any notification type in production. This would indicate our managed cluster sizing is wrong or our consumer throughput is insufficient, a signal we need to revisit the deployment model.
A notification type requires exactly once delivery semantics (e.g., financial confirmations, identity verification emails). The current at least once model is insufficient for these; we would need to add idempotency infrastructure or route them via the synchronous path explicitly.
A second downstream consumer (beyond Growth) wants to subscribe to our events before we have formalized schema governance. Two consumers means breaking schema changes have compounding blast radius, we would need to adopt schema versioning or a compatibility policy before proceeding.
Orders becomes Inventory latency SLA is breached despite circuit breakers (P99 200ms for more than 3 days). This would signal that decoupling Orders from Inventory via events (Option B in full) is worth the migration cost.
Team grows beyond 8 engineers and a dedicated platform/ops function exists. At that point, running Kafka in house becomes viable and the Confluent Cloud cost ( $400/month at current volume) may justify migration to self hosted.

Options Considered.

This ADR was written against the criteria sheet in L03 and the comparison matrix in L04. The decision to use a hybrid approach maps to the "dial position" framework introduced in L06.

Blank Template (copy for your own decisions).

Pitfalls.

Pitfall 1: Classifying everything as a one way door.

The symptom: every decision gets a full ADR, weeks of review, multiple stakeholders. The team ships slowly, not because they are careful but because they are paralyzed.

The fix: force yourself to estimate reversal cost in engineering weeks before starting any analysis. If the honest answer is "under two weeks, scoped to one team," it is a two way door. Make a quick call and document it in a paragraph, not a full ADR. Reserve full ADR treatment for decisions that genuinely score above 8 weeks or that touch external parties.

Pitfall 2: Classifying a one way door as two way because reversal feels tractable in isolation.

The symptom: "We can always migrate later", said about a database schema, an API wire format, a multi tenant data model. In isolation, migration seems possible. In production, with live customer data and six teams depending on the schema, it is not.

The fix: blast radius analysis. Do not ask "can we undo this?" in isolation. Ask "can we undo this while serving live traffic, with the current team size, without breaking the six downstream consumers?" The answer is almost always different. If the blast radius analysis surfaces a second order dependency that makes reversal genuinely expensive, reclassify.

Pitfall 3: Writing ADRs no one reads.

The symptom: ADRs exist in a folder, dated 2021, never updated, never linked from anything.

The fix: two practices. First, co locate ADRs with the code they govern, an ADR about the Orders service's data model lives in the Orders service repo. Second, write trigger conditions into the ADR and actually monitor them. When a trigger condition fires, when write throughput crosses the threshold, when the second tenant arrives, the team should be pulled back to the ADR, not discover two years later that the conditions changed years ago.

Pitfall 4: ADRs with no negative consequences listed.

The symptom: the Consequences section lists three positives and nothing negative. This is not an ADR, it is a sales pitch.

The fix: if you cannot name at least two genuine negative consequences of your chosen option, you have not thought hard enough. Every architectural choice trades something. The negatives are the most important part of the ADR because they are what future engineers need to understand when those costs start materializing. A consequences section with only positives is a sign the author was advocating, not analyzing.

Pitfall 5: Trigger conditions written in adjective form.

The symptom: "If scale increases significantly," "if the team grows," "if performance degrades." These are useless. No one will ever look at an ADR and say "scale has increased significantly, time to revisit."

The fix: every trigger condition must be a sentence a monitoring system could theoretically evaluate. Numbers, not adjectives. "Write throughput exceeds 20,000/sec on the primary for more than 72 hours" is a trigger condition. "If write throughput gets too high" is not.

Pitfall 6: Treating the ADR as a vote seeking exercise.

The symptom: the ADR is circulated, receives comments requesting changes to the decision itself, and the author modifies the decision to satisfy the loudest commenters.

The fix: distinguish between stakeholder input and stakeholder veto. Circulating an ADR for review is about catching blind spots (second order effects the author missed, downstream dependencies they were unaware of), not about reaching consensus by dilution. The author is accountable for the decision. Incorporate factual corrections and missing context; resist pressure to pick a weaker option just because it is less controversial.

Pitfall 7: Skipping the ADR because "everyone knows why we did this".

The symptom: the team makes a major architecture choice verbally in a meeting, ships it, and the reasoning lives only in the heads of the three people who were in the room.

The fix: the ADR is written for the engineer who joins 18 months from now, or for the team six months from now when the original authors have moved on. The question is not "does the current team know why?" It is "will the next team?" Write it down.

Terms Used.
Two way door: A decision that is cheap to reverse, low rollback cost, contained blast radius, no external contracts coupled to the outcome.
One way door: A decision whose reversal is expensive enough to materially affect the team's trajectory, high rollback cost, wide blast radius, or external parties coupled to the choice.
Blast radius: The scope, depth, and propagation speed of damage if a decision turns out to be wrong. Measured across: how many systems/teams/customers are affected, how embedded the choice becomes, and how fast it becomes load bearing.
Foreclosed options: The things you can no longer do easily once a decision is in place, the second order effects of making a choice.
Cost of delay: The value or advantage lost for every unit of time spent not deciding.
Cost of being wrong: The engineering, operational, and business cost of making a decision now that turns out to be incorrect.
Architecture Decision Record (ADR): A short, structured document capturing the context, decision, consequences, and status of a significant architectural choice. The team's durable memory of why, not just what.
Trigger conditions: Specific, observable events written into an ADR that, when they occur, signal that the decision's original reasoning may no longer hold and the choice should be reconsidered.
At least once delivery: A messaging guarantee where a message is delivered one or more times, duplicates are possible, but no messages are dropped. Contrast with exactly once (no duplicates, no drops), which is harder and more expensive to guarantee.
Schema registry: A service (e.g., Confluent Schema Registry) that stores and enforces versioned schemas for messages exchanged over a message bus, enabling compatibility checks and controlled evolution.
Rigor budget: The time and analysis effort a decision merits, set proportionally to its reversibility and blast radius.

Going Deeper.

To practice: Take the last three significant decisions your team made. Classify each as a one way or two way door. For any classified as one way, write the blast radius and trigger conditions. How many were documented at all? How many had explicit trigger conditions? The gap between what you find and what this lesson prescribes is your team's institutional memory debt.

To read:
Michael Nygard's original ADR proposal (2011): cognitect.com/blog/2011/11/15/documenting architecture decisions, the origin of the format, still the best introduction.
The adr tools project on GitHub (npryce/adr tools): a command line tool for managing ADRs in a repository; useful for teams that want lightweight tooling without a wiki.
"Thinking in Bets" by Annie Duke: not an architecture book, but the best treatment of decision quality vs. outcome quality, directly applicable to how you evaluate architectural choices after the fact.
Amazon's 2015 letter to shareholders (Bezos): two way vs. one way door framing in its original context, plus the organizational reasoning for why the distinction matters at scale.

Bridge to the next rung: You now have a method for calibrating analysis to reversibility and recording decisions durably. The next question is: once you have made a defensible choice, how do you decide how fully to implement it right now? Every recurring decision has a fast, minimal version and a fully hardened version. L06, "The Dial: Cut to Ship vs. Harden With Time", teaches you to choose consciously between them, defer hardening on purpose, and write the technical debt down as a tracked loan rather than a hidden liability.


Part 10. The Ship Faster Vs Harden Dial.

The Dial: Cut to Ship vs Harden With Time.
Deliberate debt vs accidental debt: every recurring decision has a fast cut and a hardened build, a staff engineer can articulate both, choose between them out loud, and write the debt down as a tracked loan instead of a silent surprise.

Tier: Intermediate Lesson handle: For one decision, write paired specs, a "ship faster" cut and a "harden" version, plus a tracked debt register entry (what's deferred, the risk it carries, and the trigger that forces paying it down) and a one paragraph defense of which dial position you'd pick now and why.

Intuition.

Picture a mixing board fader. All the way left: you cut every non essential part of the design and ship the thinnest version that's functionally correct. All the way right: you build the version that handles production load, adversarial traffic, partial failures, schema migrations, and a 3 a.m. pager. Every architecture decision sits somewhere on that fader, and the fader has a position whether you chose it or not.

The mistake most engineers make is not that they cut corners. It's that they cut corners without noticing, then discover the fader position six months later when the corner they cut collapses. The skill this lesson teaches is the opposite: you look at the fader, you name both endpoints explicitly, you slide it deliberately to the position your constraints justify, and you write down what you skipped so the team can find it later.

The vivid analogy is scaffolding on a building. Scaffolding is not a mistake. It is a deliberate, load bearing temporary structure that exists to make the building go up faster. A contractor who puts up scaffolding and then forgets to take it down, or who takes it down too early before the concrete has cured, has made a costly error. A contractor who refuses to use scaffolding at all because it is "not the final structure" will never finish the building. Neither posture is correct. The correct move is: put up scaffolding, label it clearly as temporary, define the condition under which it comes down, and respect that condition.

That is exactly what deliberate technical debt is. It is scaffolding. You put it up on purpose, you label it, you specify the load bearing condition under which you replace it with permanent structure, and you do not let it outlive its usefulness.

What's Actually Happening.

Two failure modes, not one.

Engineers tend to treat "cutting corners" as a single failure mode to avoid. In practice there are two failure modes that are mirror images of each other:

Accidental debt is what happens when you make a fast cut without naming it. You write an in process job queue instead of a real broker because you were in a hurry. Nobody writes it down. The system ships. A year later, the job queue is load bearing, nobody remembers it was a stopgap, and the engineer who inherits it treats it as an architectural decision rather than a deferred one. Refactoring it is now a major project, not because it was hard to build right the first time, but because the window to replace it cheaply closed without anyone marking it on the calendar.

Over hardening is the mirror failure. You spend six weeks building a fully distributed, multi region, zero downtime job queue before you know whether the feature it serves will survive the next product review. The job queue is production grade, but the product dies in beta and takes the job queue with it. You paid the hardening tax on something that didn't need to last.

Both failures are expensive. The dial metaphor captures this: there is a correctposition for each decision given your current constraints, and the professional job is to find it rather than defaulting to either extreme.

The reversibility test (from rung 5, applied here).

Rung 5 introduced one way doors. The dial calibrates directly off reversibility. The question is: if I take the fast cut now, can I replace it later without a flag day?
High reversibility becomes safe to cut further. If you can swap in the hardened version behind an interface with no downstream changes, take the cut aggressively. In process caching versus Redis is this situation: the interface  is identical. You can defer Redis until the in process cache becomes a bottleneck, and the swap is one file change.
Low reversibility becomes harden earlier. Wire protocol, on disk format, public API shape, database schema with millions of rows: these are hard to unwind. If the fast cut bakes in a constraint that the hardened version must break, you are not deferring hardening, you are making the hardened version more expensive to eventually build.

The practical rule: cut freely on things hidden behind an abstraction; harden early on anything that leaks into other systems, other teams, or long lived data.

Deliberate vs accidental debt.

The term "technical debt" is overloaded in the industry. For this lesson, split it into two kinds:

Deliberate technical debt is a loan with documented terms. You know what you borrowed (the hardened version you didn't build), you know the interest rate (the operational or scaling risk you accepted), and you know the balloon payment date (the trigger that forces you to pay it down). A deliberate debt entry looks like: "We're using a single Postgres instance with no read replicas. This is acceptable below 500 concurrent users. If DAU exceeds 20k or query p99 exceeds 200ms, we provision replicas within one sprint."

Accidental technical debt is a loan you forgot you took. It has no terms. Nobody knows the principal, nobody is tracking the interest, and the balloon payment arrives as an outage or a refactor that takes three months and blocks everything else. Most "tech debt" conversations in industry are actually conversations about accidental debt that was never written down.

The debt register (the artifact this lesson asks you to produce) is the mechanism that converts accidental debt into deliberate debt. Writing the entry is not bureaucracy, it is the act of borrowing with awareness.

The five dimensions of hardening.

When engineers say "harden," they often mean different things. It is useful to name the dimensions explicitly so you can decide, per decision, which dimensions to harden now and which to defer:
Resilience, failure modes: retries, circuit breakers, bulkheads, timeout contracts, graceful degradation. The fast cut often has none of this; the hardened version fails predictably rather than cascading.
Scale, throughput, connection limits, horizontal scaling, back pressure. The fast cut is often right sized for today's load; the hardened version is designed for an order of magnitude more.
Security, authentication, authorization, input validation, audit logging, secret rotation, network segmentation. The fast cut often trusts the network and hardcodes secrets in environment variables; the hardened version treats both as adversarial.
Observability, structured logs, metrics with cardinality limits, distributed traces, runbooks, dashboards, alerting on SLIs. The fast cut often has console.log; the hardened version has a pager.
Operability, deployment safety (canary, feature flags, rollback), schema migration tooling, runbooks, on call documentation, data backfill tooling. The fast cut ships and then someone figures out how to operate it; the hardened version ships with a deploy checklist and a runbook attached.

You do not always need to harden all five dimensions at once. A feature in private beta probably needs security hardened early (it's touching real user data) but can defer resilience until it's on the critical path. A background job processor needs resilience and operability hardened early but may defer scale until the queue depth warrants it.

Constraints that should move the dial.

The dial position is not a personal preference. It is a function of concrete constraints:
Time to market / competitive window, If you are two weeks from a launch that competes with a well funded rival, cutting more is rational. If you are building infrastructure that will serve ten teams, cutting the same amount is reckless.
Headcount and expertise, A two person team cannot operate a Kafka cluster, a sharded Postgres, and a service mesh simultaneously. The hardened version must match the operational capacity of the team that will run it.
Blast radius, What breaks if this fails? An experimental admin tool has a blast radius of two engineers. A payment processing pipeline has a blast radius of every transaction in flight. Higher blast radius moves the dial right, independent of schedule.
Data longevity, Data written today will be read for years. Hardening the schema and the migration tooling has compounding value. Hardening the API rate limiter can wait until you have real traffic patterns.
Existing system maturity, If you are adding a feature to a ten year old codebase with zero observability, adding observability to your new piece is disproportionately valuable because it will become the model for the rest of the system.

A staff engineer is expected to make these tradeoffs explicitly. "We're cutting X because of Y constraint, and we'll pay it down when Z" is the full statement. "We're cutting X because we didn't have time" is a statement that will not survive a postmortem.

The Workflow (copy this).

Run this workflow any time you are making a non trivial architecture decision under time or resource pressure.

Step 1. Name the decision in one sentence.

Be specific about what is being decided. Not "how do we handle auth" but "how do we validate JWT tokens on inbound API requests in the checkout service." Vague decision statements produce vague dial positions.

Step 2. Specify the hardened version first.

Before you think about cuts, write down what the fully hardened version looks like. This is the version you would build if schedule were not a constraint and you expected this system to run for five years. Include:
The mechanism (what components, what protocols, what guarantees)
The failure modes it handles
The scale it can absorb
The operational surface (how you deploy, monitor, and roll back)

Writing the hardened version first is not a wasted exercise. It is the only way to know what you are deferring when you take a cut. If you design the cut first, you will fool yourself into thinking the cut is complete.

Step 3. Apply the reversibility test.

For each major component of the hardened version, ask: if I defer this, can I add it later without a flag day? Group components into:
Safe to defer, can be added behind an existing interface, no protocol or schema change, no downstream breakage
Risky to defer, introduces a constraint the hardened version must break to undo

Anything in the "risky" column is a candidate for hardening even in the fast cut.

Step 4. Write the fast cut.

Given what is safe to defer, write the fast cut version. Be explicit about each thing you are omitting or simplifying, and in each case state the constraint you are accepting as a result. This is not a hand wave ("we'll add retries later"); it is a specification of the simpler version with its limitations named.

Step 5. Write the debt register entry.

For each deferred component, write one entry:

Keep the trigger specific. "When it becomes a problem" is not a trigger. "When p99 queue depth exceeds 10k messages for two consecutive days" is a trigger.

Step 6. Choose and defend your dial position.

Write one paragraph (not a bullet list) that states:
Which dial position you are choosing (fast cut, hardened, or a specific point between)
The constraints that justify this position
What you are explicitly accepting as a result
The condition under which you would revisit

This paragraph is the artifact you defend in an architecture review. It should be written in the voice of someone who has thought about the problem, not someone who ran out of time.

Produce the Artifact.

Below is a worked example you can use as a template. The scenario: a small B2C product team building a notification delivery system for a new feature. They have four weeks to launch, two backend engineers, and no existing notification infrastructure.

Decision: How to deliver in app and email notifications.

Hardened version.

Mechanism: A dedicated notification service backed by a message broker (e.g., RabbitMQ or SQS). Producers publish events to named queues. The notification service consumes events, applies template rendering, routes to delivery adapters (in app via WebSocket push or polling, email via SendGrid), and writes delivery records to a Postgres table. Retries use exponential backoff with a dead letter queue. All delivery attempts are logged with correlation IDs to a structured log aggregator.

Failure modes handled: Producer failure does not drop notifications (broker durability); consumer crash does not duplicate deliveries (at least once with idempotency key check on delivery record); delivery adapter failure triggers retry up to 5 times before DLQ; DLQ has a separate process that alerts on call and allows manual replay.

Scale: Designed for 50k, 500k notification events per day. Message broker horizontally scalable. Delivery workers scale independently of the producing services.

Operational surface: Canary deploy of consumer workers. Runbook for DLQ investigation. Dashboard: queue depth, consumer lag, delivery success rate, DLQ depth. Alert if DLQ depth 0 or delivery success rate 99%.

Fast cut version.

Mechanism: A notifications table in the existing application Postgres database. Producers INSERT a row with. A background cron job (running every 30 seconds via pg cron or an application level scheduler) selects undelivered rows, calls the delivery adapters (SendGrid for email, stores a flag for in app polling), and marks rows as delivered. In app notifications are surfaced by a polling endpoint  called by the frontend every 60 seconds.

Limitations accepted:
No retry logic. If SendGrid returns a 5xx, the notification is skipped until the next cron run. Transient failures may add up to 30 seconds of delay.
No dead letter queue. Permanently failed deliveries (e.g., invalid email) will be retried indefinitely until manually inspected.
No observability beyond delivered at column. No structured log of delivery attempts.
Cron job is a single point of failure. If the scheduler crashes mid run, some notifications may be processed twice (no idempotency key).
Scale ceiling is roughly 5k, 10k events/day before the polling pattern produces noticeable Postgres load.

Debt register entries.

Dial position defense.

We are choosing a dial position about 25% of the way toward hardened, justified by three constraints: four week timeline, two engineer team, and a launch where notification volume will be under 500 events per day for the first month. The fast cut keeps all new infrastructure inside Postgres, a system the team already operates, monitors, and can query with a SELECT statement. Introducing a message broker at this stage would add operational burden (broker provisioning, consumer process management, monitoring a new system) that two engineers cannot absorb alongside the feature work still in flight.

The risks we are explicitly accepting are: silent failures on permanently undeliverable emails (DEBT N01), 60 second notification latency (DEBT N02), and rare duplicate deliveries on cron crash (DEBT N03). DEBT N01 is the one that concerns me most, silent failures are the kind of debt that doesn't announce itself. For that reason, I've set its trigger to 30 days regardless of user reports, so we are forced to inspect it even if no one complains. I would revisit this entire dial position the moment the team grows past four backend engineers or notification volume exceeds 5k/day, at that point the Postgres polling pattern becomes a bottleneck and the operational leverage of a real broker starts to pay for itself.

Pitfalls.

Pitfall 1: Writing the fast cut first.

If you design the cut before you design the hardened version, you don't know what you're deferring. You will miss entire categories of hardening (often observability and operability, which engineers tend to think about last). Always write the hardened version first, even if it takes 20 minutes you feel you don't have. The 20 minutes is cheap compared to discovering a deferred category two years later.

Fix: Make "hardened version first" a mandatory step in your decision template. If a review shows only the fast cut, the document is incomplete.

Pitfall 2: Vague triggers.

"When we need to" and "when it becomes a problem" are not triggers. They ensure the debt will never be paid, because there will always be something more urgent than a problem that hasn't manifested yet.

Fix: Every debt entry must have a trigger that is a specific, observable, measurable event. "When p99 exceeds 200ms" or "when DAU exceeds 20k" or "when the first on call incident is caused by this." If you can't write a specific trigger, you haven't thought clearly enough about the risk.

Pitfall 3: Treating reversibility as binary.

Engineers sometimes say "we can always refactor later" about things that are not actually reversible. A wire protocol spoken by a mobile client that you don't control is not reversible. A database schema with a year of production writes is not reversible in an afternoon. Reversibility is a spectrum, and the cost of reversal compounds over time.

Fix: When you claim something is safe to defer, ask: "In 18 months, with 10x the data and 3x the services depending on this, how hard is the swap?" If the answer is "much harder than today," that is a signal to harden earlier even if today's reversal cost seems low.

Pitfall 4: Writing the debt register and then ignoring it.

A debt register that nobody reads is identical in outcome to no debt register. Engineers write the entries during the architecture review and never open the file again.

Fix: The debt register needs a home in a system people actually look at, the team wiki, the sprint planning document, a recurring engineering health review. The owner field is not decoration: one named person is responsible for monitoring the trigger. If no one owns it, assign it to tech lead by default and make it a standing agenda item in the bi weekly engineering sync.

Pitfall 5: Using "we had to move fast" as a dial position defense.

This is not a defense. It is a description of a feeling. A panel of reviewers (or a postmortem committee) will ask: fast relative to what? What would you have built differently with one more week? What is the actual risk of the cut? "We were under deadline pressure" without specifying the constraints, the alternatives considered, and the risks accepted is not an architecture decision, it is an excuse with scaffolding.

Fix: The defense paragraph (step 6 of the workflow) must name the constraints specifically (timeline, headcount, blast radius, data longevity) and must name what you would have built had the constraint been different. "With two more weeks and a third engineer, we would have added the DLQ and idempotency key before launch" is a real defense. It shows the dial was chosen, not defaulted to.

Pitfall 6: Hardening everything equally.

The opposite mistake: a team so burned by past debt that they refuse to take any cuts, and spend three weeks hardening a feature before they know if it will survive the first product review. This is waste disguised as rigor.

Fix: Calibrate hardening investment to blast radius and data longevity. An experiment behind a feature flag that will be evaluated in 30 days should be cut aggressively on all dimensions except security. A payment flow should be hardened early on resilience, idempotency, and observability even if the initial volume is low. The reversibility test answers the question: "Is the cost of hardening now lower than the cost of hardening later?" For most experiments, the answer is "later." For most payment flows, the answer is "now."

Pitfall 7: Omitting operability from the hardening checklist.

Resilience and scale are the hardening dimensions engineers think about first. Operability, runbooks, deploy safety, rollback procedures, on call documentation, is the dimension that gets cut most often and causes the most pain.

Fix: Explicitly include operability in your hardened version spec. If your fast cut omits it, write a debt entry for it. "No runbook for this service" is a legitimate debt entry. "The deploy process requires manual SSH to the production box" is a legitimate debt entry. Naming it makes it payable.

Terms Used.
Dial position, A metaphor for where a given architecture decision sits on the spectrum between fast cut (minimal, deferred hardening) and fully hardened. The position should be chosen deliberately, not defaulted.
Fast cut, The minimal version of a decision that is functionally correct but defers hardening on one or more dimensions (resilience, scale, security, observability, operability). A fast cut is acceptable when the deferred hardening is safe to add later without a flag day.
Hardened version, The production grade version of a decision that handles the expected failure modes, scales to projected load, is observable, and is operable by the on call team. Writing the hardened version first is mandatory before you can reason about what a fast cut defers.
Deliberate technical debt, A loan with documented terms: the principal (what you didn't build), the interest (the ongoing risk), and the trigger (the condition that forces paydown). Opposite of accidental debt.
Accidental technical debt, A fast cut that was never written down, whose terms are unknown, and whose balloon payment arrives as an outage or a surprise refactor. The goal of the debt register is to eliminate this category.
Debt register, A living document that tracks each deliberate debt entry with: what was deferred, the ongoing risk, a specific measurable trigger for paydown, an estimated paydown cost, and a named owner. Not a backlog, a ledger.
Trigger, The specific, observable, measurable condition that forces a debt to be paid down. Must be concrete enough that a reasonable engineer would agree when it has been met. "When p99 latency exceeds 300ms for two consecutive days" is a trigger. "When it becomes a problem" is not.
Reversibility test, The question: if I defer hardening this component, can I add it later without a flag day? Things that can be swapped behind an interface with no downstream breakage are safe to defer. Things that leak into wire protocols, public schemas, or long lived data are risky to defer.
Flag day, A migration that requires coordinated simultaneous changes across multiple services, teams, or clients. Flag days are expensive to coordinate and risky to execute. A fast cut that creates a flag day dependency when hardened is a risky deferral.
Hardening dimensions, The five categories of hardening: resilience (failure modes), scale (throughput and horizontal scaling), security (authentication, authorization, secrets), observability (logs, metrics, traces, alerts), and operability (deploy safety, runbooks, rollback).
Blast radius, The scope of impact if a component fails. High blast radius components (payment processing, authentication, core data writes) justify moving the dial toward hardened even under schedule pressure.

Going Deeper.

Read: Ward Cunningham's original 1992 debt metaphor is worth reading in its two paragraph source form, it is far more nuanced than most second hand summaries. Martin Fowler's distinction between deliberate/inadvertent and reckless/prudent technical debt (his "Technical Debt Quadrant") gives this lesson's deliberate/accidental split a richer taxonomy.

Practice: Pick the three highest risk pieces of technical debt in a system you currently work on. For each one, write a debt register entry using the template above. You will almost certainly discover that none of them have written triggers or named owners, that discovery is the point.

The connection to the next rung: Rung 7 applies the dial to the highest leverage structural decisions: service boundaries, coupling, and team topology. The reason those decisions are so hard is that they are low reversibility almost by definition, a service boundary baked into a wire protocol and staffed by a dedicated team is a near one way door. The fast cut for service decomposition (a monolith with internal module boundaries) and the hardened version (independent deployed services) have very different blast radii when the seam turns out to be wrong. The ship vs harden dial runs through every seam decision you make, and the reversibility test is the primary instrument for reading it.


Part 11. Structure Coupling Conway.

L07, Structure, Coupling, and Conway.
Your org chart is your architecture: where you draw service boundaries and how you wire them together is inseparable from how your teams are shaped.

Tier: Advanced Lesson handle: Produce a service boundary proposal for a sample domain that justifies the boundaries from team topology and coupling, picks sync vs async per interaction, names the API style with a reason, and gives a ship faster cut (start modular monolith) alongside the hardened distributed version.

Intuition.

Imagine a newspaper. The editorial team, the ad sales team, and the printing team all work under one roof. They share a building, a cafeteria, and a Wi Fi network, but they have separate chains of command, separate budgets, and separate rhythms. Editorial doesn't need to ask Ad Sales for permission to change a headline. Printing doesn't interrupt Editorial to report a paper jam. Each group has clear ownership, defined handoffs, and room to move independently within their lane.

Now imagine that management decides to physically separate the three groups into three buildings across the city. Nothing about the actual work changed. But now every handoff that was a hallway conversation becomes a scheduled phone call. Every shared printer becomes a dispatch request with a ticket number. Every informal "hey, can you just tweak that?" becomes a cross building coordination. The work is the same. The cost of coordination just tripled.

This is the central tension in system structure decisions. Distribution is not free. Every time you draw a line between two services, you are converting what was a cheap, reliable function call into a costly, failure prone network hop. You get something in return, independent deployability, isolated failure domains, the ability to scale one piece without the other, but you pay a very real operational tax every single day.

The newspaper analogy also contains Conway's Law: the communication structure of the organization will be reflected in the system's architecture, whether you intended it or not. If your three teams share a single codebase but can barely coordinate a shared deployment, the codebase will slowly develop hidden friction zones at the boundaries of team ownership. If you split into microservices before your team topology is ready, you will end up with a distributed monolith, all the pain of network calls, none of the independence, because the services are still deeply coupled in their data and deployment cadence.

The skill this lesson builds is the ability to look at a domain, look at a team shape, and propose a structure that fits both, along with a fast path to start and a hardened path to finish.

What's Actually Happening.

Cohesion and Coupling.

These two terms have precise meanings and they run in opposite directions:

Cohesion is how strongly the things inside a module belong together. High cohesion means everything in a module exists to serve the same responsibility. An OrderService that handles creating orders, pricing orders, applying discounts, and managing inventory has low cohesion, it has been stuffed with things that don't naturally belong together. An OrderService that only handles the lifecycle of an order (create, confirm, cancel, complete) has high cohesion.

Coupling is how strongly a module depends on other modules. Low coupling means you can change one module without touching another. High coupling means a change in InventoryService breaks OrderService because OrderService imported InventoryService's internal data types, called its internal methods, or shared its database tables.

The structural goal is always: high cohesion within a boundary, low coupling across boundaries. Both halves matter. A system of 50 loosely coupled modules with no internal cohesion is a mess of "utils" folders and catch all services. A tightly cohesive module with high coupling to everything around it is a bottleneck that nothing can change without your permission.

The Four Structural Options.

When designing a system, you are always choosing somewhere on a spectrum. The major stops are:

1. The monolith. One deployable artifact. Modules are just directories or namespaces. All calls are in process function calls. The database is shared. This is the fastest to build and the most dangerous to neglect, because without discipline, a monolith becomes a big ball of mud where everything imports everything and nobody knows what anything does.

2. The modular monolith. Still one deployable artifact, but internal structure is enforced: each module has a public API and owns its own data slice. Other modules cannot reach into the database tables of a sibling module or call its internal functions. The module boundary is enforced in code (by package visibility, by architectural fitness functions, by strict linting rules). This gives you most of the organizational clarity of microservices with almost none of the operational cost. It is frequently the right starting point.

3. Microservices. Multiple deployable artifacts, each with its own process and ideally its own database. Calls cross network boundaries. This buys you independent deployability and isolated failure domains, but it bills you immediately: you need service discovery, distributed tracing, retry logic, circuit breakers, network authentication between services, and a deployment pipeline that can handle many artifacts. These are not optional extras, they are the price of entry.

4. The distributed monolith. This is what you get when you split into microservices before the seams are clean. The services are deployed separately but they are tightly coupled: they share a database, they make synchronous chains of calls where one service cannot respond until three others have responded, or they are deployed in lockstep because a schema change in Service A requires Service B to update simultaneously. This is the worst of all worlds. It is the failure mode to avoid above all others.

Transactional vs. Distributed Boundaries.

This is where the cost of distribution becomes viscerally real. Inside a single process with a single database, you can wrap a dozen operations in a transaction and get atomicity for free. If anything fails, the whole thing rolls back. The data is always consistent.

Across service boundaries, you have no such luck. If OrderService calls InventoryService to reserve stock, and then calls PaymentService to charge the card, and the payment fails, you now have reserved stock that nobody paid for. Rolling that back requires compensating transactions (explicit undo operations that must be designed and implemented) or a saga pattern (a sequence of local transactions with compensating actions for each step). Neither is free. Neither is invisible. Both require careful design.

The rule of thumb: if two operations must succeed or fail together, they belong inside the same transactional boundary. That almost always means the same service or the same database. When you are drawing a service boundary, ask: "What breaks if I can guarantee eventual consistency here but not immediate consistency?" If the answer is "the core business invariant is violated," the boundary is in the wrong place.

A saga: no distributed transaction spans the three services, so a late failure needs an explicit compensating step to undo the earlier reservation.

Sync vs. Async.

Every interaction between two components is either synchronous (the caller waits for a response) or asynchronous (the caller fires a message and continues; the response, if any, arrives later through a different channel). These are not just implementation choices, they encode fundamentally different assumptions about time and coupling.

Synchronous interactions are appropriate when:
The caller genuinely cannot proceed without the response (a price lookup before displaying a checkout total)
The latency requirement is tight (a login authentication cannot wait 30 seconds for an event to be processed)
The failure mode must be immediate (if inventory reservation fails, the caller must know now so it can tell the user)

Asynchronous interactions are appropriate when:
The caller can proceed without waiting (an order confirmation email can be sent minutes after the order is placed)
The interaction crosses a bounded context and you want to decouple deployment timelines (the analytics system should not need to be running for orders to be placed)
You need natural buffering against load spikes (payment processing can queue up during a flash sale without the order service needing to wait for each payment to complete)

The risk of async is that failure becomes invisible. If the email queue goes down, orders still succeed, and nobody sees an error until a customer complains they never got a confirmation. Observability, alerting on queue depth, dead letter queues, processing lag, is not optional when you adopt async.

API Style as a Coupling Decision.

The choice between REST, gRPC, and GraphQL is not a religious preference. Each one makes different bets about who controls the contract, how tightly the client and server are coupled, and what the primary communication pattern is.

REST (HTTP + JSON, resource oriented): Loose coupling, wide tooling support, human readable payloads, easy to cache. The tradeoff is that REST has no enforced schema by default, you are relying on documentation and convention unless you add OpenAPI. Over fetching (getting more fields than you need) and under fetching (needing multiple requests to assemble one view) are endemic problems as systems grow. REST is the right default for external APIs where client diversity is high and you don't control the callers.

gRPC (HTTP/2 + Protocol Buffers, procedure oriented): Tight coupling by design, the file is the contract, and both client and server are generated from it. This is a strength (schema drift is impossible) and a weakness (changing the contract requires coordinated regeneration). gRPC gives you strongly typed, high throughput, low latency calls with streaming support. It is the right choice for internal service to service communication where both sides are owned by the same organization and performance matters. The operational cost: browser clients cannot call gRPC directly, the files must be versioned carefully, and debugging requires tooling (the binary encoding is not human readable).

Client and server are both generated from this file, a field renamed here fails the build on both sides rather than at runtime.

GraphQL: The client specifies the exact shape of the data it needs. This solves over/under fetching by design and is excellent for product APIs where many different clients (mobile, web, third party) need to compose data differently. The tradeoff: query complexity is moved to the client, caching is harder (every query is a POST to the same endpoint), and naive resolvers produce N+1 database query problems at scale. GraphQL is not a replacement for a well designed internal API, it is a translation layer, typically at the BFF (backend for frontend) level.

The coupling insight: REST and GraphQL are contract light (flexibility, looser coupling), gRPC is contract heavy (rigidity, tighter but explicit coupling). Choose based on who controls both sides and how often the contract changes.

Conway's Law and Team Topology.

Melvin Conway's 1967 observation: "Organizations which design systems are constrained to produce designs which are copies of the communication structures of those organizations."

The practical consequence is not just that your system will look like your org chart, it is that if you fight Conway's Law, you will lose. If three teams own one shared service, that service will have three competing design philosophies, three different release cadences trying to coordinate, and three sets of priorities creating a bottleneck. If two services are owned by one team, those services will drift toward tight coupling because the team communicates informally and the cost of a cross service dependency feels zero.

The modern response to Conway's Law is Inverse Conway Maneuver: design the team structure you want, then let the architecture follow. If you want a clean boundary between Orders and Inventory, form a team that owns Orders and a team that owns Inventory. Their communication will be formal and deliberate (API contracts, event schemas, SLAs), which will enforce the seam.

Team Topologies (the framework from Skelton and Pais) names four team types:
Stream aligned teams own a product flow end to end (the Orders team, the Checkout team)
Platform teams build internal tooling that stream aligned teams consume (the infrastructure team, the data platform team)
Enabling teams help other teams level up on a capability (a security guild, a performance consulting team)
Complicated subsystem teams own areas of deep technical specialization (a machine learning team, a real time pricing engine team)

Each team type implies a different interaction mode. Stream aligned teams consuming a platform service should interact via a self service API, not via tickets and meetings. Complicated subsystem teams expose clean interfaces so stream aligned teams don't need to understand the internals.

The architecture implication: when you are drawing service boundaries, you are also drawing team boundaries. Ask not just "is this a cohesive domain?" but "is this a thing one team can own completely, including its database, its deployment, and its on call rotation?"

The Operational Tax of Distribution.

This is the rung where many engineers underestimate the bill. Distributing a system is not just adding network calls. The moment you have two separately deployed services, you now need:
Service discovery: how does Service A find Service B's address? (DNS, a service mesh, a load balancer)
Distributed tracing: a single request that touches five services produces five separate log streams. Without correlation IDs and a trace aggregator (Jaeger, Zipkin, Honeycomb), debugging an incident means stitching logs together by hand.
Retry and timeout logic: network calls fail transiently. You need timeouts (a hung downstream cannot hang your service indefinitely), retries with exponential backoff, and circuit breakers (to avoid hammering a struggling downstream with retries)
Authentication between services: internal service to service calls should not bypass auth. mTLS (mutual TLS), service accounts, or a service mesh handles this.
Schema versioning for async messages: when you publish an event on a queue, every consumer must understand it. Changing the event schema requires backward compatibility, versioned schemas (Avro + Schema Registry is the standard in Kafka based systems), or a consumer upgrade ceremony.
Deployment complexity: a deploy that was a single artifact is now a coordinated release across N services, each with its own rollout, readiness probe, and rollback procedure.

None of this is insurmountable. But it is a minimum of several engineer months of platform work before a microservices system is production ready. Starting as a modular monolith defers this entire tax until you know the seams are real and the team is ready to own them.

The Workflow (copy this).

Run this procedure every time you are deciding where to draw boundaries and how to wire them together.

Step 1: Map the domain into candidate bounded contexts.

List the major nouns in your system. Cluster nouns that change together, are owned by the same business function, and would need to be deployed together if a rule changed. These clusters are your candidate bounded contexts. Name each one with a business verb: OrderFulfillment, InventoryManagement, CustomerIdentity, PaymentProcessing.

Do not use technical nouns at this stage. "DatabaseService" and "CacheLayer" are not bounded contexts. Business capabilities are.

Step 2: For each candidate boundary, ask the transactional question.

"What operations must succeed or fail atomically?" Draw a table:

Operations that must be atomic cannot be casually split across service boundaries. Operations that are eventually consistent are good candidates for async decoupling.

Step 3: Check each boundary against team topology.

For each proposed service, ask:
Which team would own this?
Does that team currently exist or would it need to be formed?
Can one team own the database, the API contract, the deployment, and the on call rotation?
Is the team size appropriate (the "two pizza rule" is a heuristic, not a law, but a service owned by 15 people will have coordination overhead)?

If a proposed service would be jointly owned by two teams with different priorities and release cadences, that is a warning sign. Either the boundary is wrong, or the team structure needs to change first.

Step 4: For each interaction across a boundary, choose sync or async.

For every place where one context needs something from another, answer:
Does the caller need an immediate response to proceed?
Is the latency budget compatible with a synchronous call (including retry overhead)?
What is the failure mode if the callee is down, does the caller fail too, or queue and retry?

If the answer is "the caller can proceed without the response" or "we want to decouple availability," choose async. Document the event name, payload schema, and consumer expectations.

Step 5: Choose the API style for each interaction.

For each synchronous interaction:
External/third party callers becomes REST (with OpenAPI spec)
Internal service to service, performance sensitive becomes gRPC (with versioned.proto)
BFF layer aggregating multiple services for a product client becomes GraphQL

For async interactions, name the event schema, the broker (Kafka, RabbitMQ, SQS), and the delivery guarantee (at least once almost always; exactly once only when you have a specific idempotency design).

Step 6: Run the ship vs harden dial on each seam.

For each boundary you drew, ask:
If we started as a modular monolith with this boundary enforced in code, what would we lose?
At what scale or team size does distribution become worth the operational tax?
What is the cost of extracting this boundary later once the modular monolith is running?

Produce two rows in your proposal: a fast cut (modular monolith, same deployment, boundary enforced in code) and a hardened build (separate deployable, own database, async via queue). Document the trigger that would cause you to upgrade from cut to build.

Step 7: Write the debt down.

Every seam that starts as a modular monolith boundary is a tracked deferral. Write it as a loan: "We are deferring extraction of InventoryManagement into its own service. Trigger to revisit: team size crosses 8 engineers, or independent deploy becomes a monthly bottleneck, or inventory throughput requirements diverge from order throughput requirements."

Produce the Artifact.

Below is a worked example and a skeleton to fill in for your own domain.

Worked Example: E Commerce Platform.

Domain: An e commerce platform with orders, inventory, payments, notifications, and customer accounts.

Team shape: 4 squads, 6, 8 engineers each.
Squad A: Checkout (owns the purchase flow)
Squad B: Catalog and Inventory (owns products and stock)
Squad C: Payments (owns payment processing and reconciliation)
Squad D: Platform (owns auth, notifications, infrastructure)

Proposed Boundaries.

Transactional Boundaries.

Sync vs. Async Per Interaction.

API Style Decisions.

Ship vs Harden Dial.

Tracked Deferrals (Debt Log).

Skeleton (fill in for your domain).

Pitfalls.

Pitfall 1: Drawing boundaries around technical layers instead of business capabilities.

"The database service," "the API gateway," "the cache layer" are not service boundaries. They are infrastructure components. A service should own a business capability end to end: its own storage, its own API, its own business logic. If your UserService owns users but a DatabaseService owns the actual writes, you have split the wrong dimension and introduced a layer of coupling that buys you nothing.

Fix: Name your contexts with business verbs. Every context should be explainable in one sentence to a non technical stakeholder: "The Inventory team owns the real time count of available stock and the rules for reserving and releasing it."

Pitfall 2: Making every boundary a microservice on day one.

This is the most common failure mode for teams that have read the microservices literature but not yet paid the operational bill. Six services with three engineers is a recipe for a system where everyone is on call for everything, where deploys require choreographing six pipelines, and where adding a feature requires opening PRs in four repositories.

Fix: Start as a modular monolith. Enforce the boundaries in code. Extract to a separate service only when a specific, measurable trigger is hit, not because "that's how Netflix does it."

Pitfall 3: Splitting services before splitting teams.

If one team owns two services, those services will drift toward coupling. The team will take shortcuts across the boundary because it feels like internal refactoring, not an API contract change. Six months later the two services share a database table, call each other's internal endpoints, and can only be deployed together.

Fix: Conway's Law runs in one direction. If you want a clean architectural boundary, put it between two teams first. The architecture will follow the org chart.

Pitfall 4: Choosing sync everywhere because it feels simpler.

Synchronous chains of calls are brittle. If Service A calls B which calls C which calls D, and D has a 10 second timeout, Service A's P99 latency is now at least 10 seconds. Availability compounds multiplicatively: if each service is 99.9% available, a chain of five synchronous calls is 99.5% available. More services, more calls, lower availability, without anyone intending it.

Fix: For every synchronous call, ask: "Does the caller actually need this response to proceed?" If the honest answer is no, make it async. Async does not mean unreliable, it means you are explicit about the delivery guarantee and you build the observability to monitor it.

Pitfall 5: Choosing async everywhere because it feels modern.

Async introduces its own failure modes: messages can be lost, reordered, or processed multiple times. If a payment processing step is async and the consumer is down, customers are silently charged without their orders being fulfilled. "Eventual consistency" is not a get out of jail free card, it is a contract that must be honored, monitored, and designed for.

Fix: Use async for interactions where eventual consistency is genuinely acceptable. Document what "eventual" means: "within 30 seconds under normal load." Build dead letter queues, alerting on processing lag, and idempotent consumers from the start.

Pitfall 6: Treating API style as a technology preference rather than a coupling decision.

Teams that choose gRPC because "it's faster" without versioning their files will break clients on every schema change. Teams that choose REST because "it's simpler" and never add an OpenAPI spec will have API contracts that exist only in institutional memory.

Fix: Whatever style you choose, treat the contract as a first class artifact. Version it, test it, and run contract tests (Pact, Dredd, or schema registry validation) in CI so you know immediately when a change is breaking.

Pitfall 7: Ignoring the distributed monolith failure mode.

The classic tell: services are deployed separately but share a database. Or: deploying Service B requires Service A to be deployed first because the schema migration runs in A's deploy pipeline and B reads the new columns. Or: Service A calls Service B which calls Service C which calls Service A in a cycle.

Fix: Each service must own its own data. Services communicate only through published APIs or events, never through shared database tables. Before splitting a service, verify the seam is truly clean: no shared tables, no circular dependencies, no coordinated deploys.

Terms Used.
Cohesion: The degree to which elements inside a module belong together and serve the same responsibility. High cohesion is a goal.
Coupling: The degree to which a module depends on the internals of other modules. Low coupling is a goal.
Bounded context: A named domain boundary within which a specific model applies and a specific team has ownership. Comes from Domain Driven Design.
Modular monolith: A single deployable artifact whose internal modules enforce strict API boundaries and data isolation, as if they were separate services.
Distributed monolith: The worst of both worlds failure where services are deployed separately but remain tightly coupled in data, contracts, or deploy cadence.
Transactional boundary: The set of operations that must succeed or fail atomically. Operations within a transactional boundary belong in the same service or database.
Saga: A pattern for managing distributed transactions: a sequence of local transactions, each with a compensating transaction that can undo it if a later step fails.
Compensating transaction: An explicit undo operation that reverses the effect of a completed step in a saga.
Sync (synchronous) interaction: A call where the caller blocks and waits for a response before proceeding.
Async (asynchronous) interaction: A call where the caller sends a message and continues; the response (if any) arrives later through a separate channel.
REST: An HTTP based API style, resource oriented, typically using JSON. Contract light by default; requires OpenAPI or equivalent for enforcement.
gRPC: An RPC framework using HTTP/2 and Protocol Buffers. Contract heavy by design; high performance; ideal for internal service to service calls.
GraphQL: A query language for APIs where the client specifies the exact data shape. Ideal for BFF layers aggregating multiple backend sources.
Conway's Law: The observation that a system's architecture will mirror the communication structure of the organization that built it.
Inverse Conway Maneuver: Deliberately designing the team structure to produce the desired architecture, rather than letting the architecture follow the existing org chart.
Team Topologies: A framework (Skelton and Pais) that names four team types, stream aligned, platform, enabling, complicated subsystem, and defines their interaction modes.
BFF (Backend for Frontend): An API layer purpose built for a specific client (mobile, web, third party), typically aggregating multiple backend services.
Dead letter queue: A queue where messages that fail processing repeatedly are routed, so they can be inspected and reprocessed without blocking the main queue.
Operational tax: The ongoing engineering cost of running distributed infrastructure, tracing, retries, timeouts, deployment complexity, schema versioning.
Schema Registry: A service that stores and validates event schemas (typically Avro), enforcing backward compatibility on produce and consume.
Contract test: A test that verifies a service's API or event conforms to the contract that consumers expect, without running the full integration.

Going Deeper.

Read:
Building Microservices by Sam Newman, the definitive treatment of service decomposition, data isolation, and the operational tax, with extensive discussion of when not to split.
Team Topologies by Skelton and Pais, the framework behind Inverse Conway Maneuver; essential reading for connecting org design to architecture.
Designing Data Intensive Applications by Martin Kleppmann, Chapter 9 on consistency and Chapter 11 on stream processing are the best technical treatment of the async/consistency tradeoffs introduced here.
Domain Driven Design by Eric Evans, the source of bounded context and the vocabulary for drawing domain boundaries before drawing service boundaries.

Practice:
Take a system you know well and draw its actual bounded contexts. Then draw the team boundaries that would be needed to enforce them cleanly. Where do they differ from the current org chart?
Find one synchronous call in a system you work on and trace its blast radius: what services fail if the callee goes down for 60 seconds? Is that acceptable?
Run the ship vs harden dial on one seam in a real system: write the fast cut, write the hardened build, and write the measurable trigger that separates them.

Bridge to L08: You now know where to draw the lines. The next rung goes inside the lines, to the data layer, where the most expensive to undo decisions live. Choosing your consistency model, your caching strategy, and your sharding scheme are the decisions that aging systems most regret. L08 gives you the tools to make them with failure modes in view rather than after the fact.


Part 12. Data Consistency Delivery.

L08, Data, Consistency, and Delivery Guarantees.
The hardest to undo layer: Choose consistency per data class, build failure modes into every storage and caching decision, and keep even the data model as reversible as possible.

Tier: Advanced Lesson handle: Design the data and consistency plan for a feature: storage choice with justification, the consistency model per data class, a partition/shard key with its hot spot and re shard risk, a cache + invalidation strategy, and an idempotency scheme for a critical write, each with a ship faster cut and a hardened version.

Intuition.

Imagine you are renovating a building while people are living in it. The plumbing, the pipes hidden behind the walls, is the hardest thing to change. You can repaint the walls, swap the light fixtures, and even knock down non load bearing partitions without evacuating anyone. But the moment you need to reroute the drain stack, you have to drain the building, open the walls, and hope you measured correctly before you poured the concrete back. Get the pipe diameter wrong and you are re opening everything.

Data is your plumbing. The access patterns baked into your schema, the consistency guarantees your clients have learned to depend on, the shard keys that determined how your data is physically distributed, these are behind the walls. Every other architectural decision is a light fixture by comparison. You can swap a monolith for microservices in two years of careful strangler fig work. Re sharding a 10 TB table that your clients treat as strongly consistent, while taking zero downtime, is a multi quarter project with real probability of data loss or incorrect reads along the way.

This is why data decisions deserve the most deliberate application of the method from rungs 5 and 6: the reversibility audit before you commit, and the ship vs harden dial set explicitly, with the debt written down.

The second intuition this rung builds: there is no single consistency model for an entire system. Different data classes have different needs, and conflating them is where most teams go wrong. The message that triggers a payment needs different guarantees than the user's display name. The shopping cart that must survive a network partition needs different guarantees than the inventory count that must be exact. The moment you apply one consistency policy globally, either "everything is eventually consistent" or "everything goes through a serializable transaction", you are over engineering half your system and under engineering the other half simultaneously.

What's actually happening.

The CAP theorem and its more honest sibling, PACELC.

CAP theorem says: during a network Partition, a distributed system must choose between Consistency (every read sees the latest write) and Availability (every request gets a response). This is real and not negotiable during an actual split brain event.

But most of the time you are not experiencing a partition. PACELC adds the clause that matters for day to day performance: Even in the Else case (no partition), there is a tradeoff between Latency and Consistency. To serve a strongly consistent read, a distributed database must coordinate, it must contact a quorum of replicas to confirm the latest write before returning. That coordination costs latency. Every millisecond you spend coordinating is a millisecond your client is waiting. Cassandra's "tunable consistency" dial, ONE, QUORUM, ALL, is directly this tradeoff made explicit and per query. DynamoDB's strongly consistent read option costs twice the read capacity units of an eventually consistent read and adds 5ms of latency because it must contact the leader replica.

The practical implication: strong consistency is not free even when the network is healthy, and the cost is latency, not availability. This is why the right move is to classify your data and pay the consistency tax only where correctness requires it.

Consistency models, named precisely.

From weakest to strongest:

Eventual consistency: Given no new writes, all replicas will converge to the same value, eventually. Reads may return stale data. Suitable for: user profile caches, recommendation results, counters where approximate is fine, social media like counts.

Read your writes consistency (also called "session consistency"): A client that writes a value will always see that write in subsequent reads, even if other clients might see stale data. Achieved in practice by routing a session's reads to the replica it last wrote to, or by tagging writes with a version and having reads wait for that version. Suitable for: user settings, profile edits, anything where the person who just changed something must see their change reflected.

Monotonic read consistency: Once a client reads a value, subsequent reads will never return an older version. Protects against the confusing experience of data appearing to go backward in time. Often bundled with read your writes.

Causal consistency: Writes that are causally related are seen in order by all clients. If Alice posts a reply and Bob sees the reply, Bob will also see the original message. Harder to implement; relevant for collaborative editing, comment threads.

Linearizability (strong consistency): Every operation appears to take effect at a single instant in time, and all reads reflect the most recent completed write globally. This is what you get from a single leader relational database behind a serializable transaction. This is what you pay coordination cost for. Suitable for: financial balances, inventory levels where overselling is unacceptable, seat reservations, any "there can be only one" resource allocation.

Serializability: Transactions execute as if they ran one after another in some sequential order, even when they ran concurrently. Slightly weaker than linearizability (the sequential order doesn't have to match real time order) but still very strong. Postgres's SERIALIZABLE isolation level.

SQL vs NoSQL vs polyglot persistence.

The framing "SQL vs NoSQL" is 2012 marketing. The real question is: what access patterns does your data have, and which storage engine is designed for those patterns?

Relational (PostgreSQL, MySQL): Optimized for arbitrary ad hoc queries, enforced schema, joins, transactions with ACID guarantees. The schema is the contract; the engine enforces it. Excellent fit when: your access patterns are not fully known at design time (you will want to query it in ways you haven't thought of yet), correctness requires cross entity transactions, your team already knows SQL. The performance cliff: joins across very large tables, or write throughput into a single leader beyond 10k writes/second.

Document stores (MongoDB, DynamoDB in document mode, Firestore): Optimized for reading and writing a complete entity, a user, an order, a product, as a single atomic blob. No joins; denormalize by embedding. Excellent fit when: access patterns are known and stable (you always fetch the whole document by its ID or a small number of access paths), you need horizontal write scaling, the entity's sub structure varies significantly between instances. The cliff: ad hoc queries that weren't anticipated at schema design time require full collection scans or expensive secondary indexes.

Wide column (Cassandra, HBase, ScyllaDB): Optimized for write heavy workloads at massive scale with partition key based access. Schema is query first: you design your tables around the specific queries you need to run, not around the entities. Excellent fit when: write throughput requirements exceed what a single leader RDBMS can serve, data is naturally time series or event log shaped, you need linear horizontal scalability. The cliff: any query that requires scanning across partition keys is very expensive; cross partition transactions are not supported; the operational complexity is significant.

Key value (Redis, DynamoDB in KV mode): Optimized for point reads and writes by a single key with microsecond latency. Excellent fit when: the access pattern is literally "give me X" with no filtering or joining. Used almost universally as a caching layer in front of slower stores.

Time series (InfluxDB, TimescaleDB, Prometheus): Optimized for append heavy writes of timestamped measurements and range queries over time. Excellent fit when: the data is metrics, events, sensor readings. Terrible fit for anything else.

Search (Elasticsearch, OpenSearch, Typesense): Optimized for full text search, faceted filtering, relevance ranking. An index built over your primary store, not a replacement for it. Fit: search boxes, log analytics.

Polyglot persistence is the practice of using multiple storage engines in the same system, each for the data class it is best suited for. An e commerce platform might use PostgreSQL for orders and inventory (ACID required), Redis for cart sessions and rate limiting (ephemeral, low latency), Elasticsearch for product search (full text + facets), and S3 for product images (blob storage). The cost is operational complexity and the need to keep stores in sync. The benefit is that each data class is served optimally.

Partitioning, sharding, and replication.

Replication is copying the same data to multiple nodes. Its purpose is fault tolerance and read throughput (reads can fan out to replicas). It does not help write throughput beyond what one leader can handle, and it introduces the consistency lag between leader and followers.

Partitioning (sharding) is splitting data across multiple nodes so that each node owns a subset. It increases write throughput and allows datasets larger than one machine's disk. The hard part is choosing the partition key.

A good partition key:
Distributes writes evenly across partitions (avoids hot spots)
Is present in all or most queries (avoids scatter gather)
Does not need to change (changing it requires re sharding)

The pathological failure mode is a hot spot partition: a key that concentrates writes or reads onto a single node. Classic examples:
Sharding a social media feed by user id for a celebrity with 50 million followers, all reads for their feed hit one partition
Sharding an event log by timestamp prefix, all new writes go to the "today" partition
Sharding by status for a job queue, all active jobs are, which maps to one shard

The fix for timestamp hot spots is to add a random suffix or bucket the time into multiple shard keys. The fix for celebrity read hot spots is application level fan out caching. The fix for low cardinality keys is to never use them as shard keys.

Re sharding, splitting a partition into two when it grows too large, or rebalancing data across more nodes, is expensive. In Cassandra, you change the replication factor and run. In a manually sharded relational database, you are moving rows between databases while keeping the application running. This is a multi week operation for large datasets. The shard key is a one way door. Choose it with the end state in mind.

Caching strategies and the invalidation problem.

"There are only two hard problems in computer science: cache invalidation and naming things." The joke is old because the problem is real.

The four main caching patterns:

Cache aside (lazy loading): The application checks the cache first. On a miss, it reads from the database, writes to the cache, and returns the result. The cache holds only data that has been read at least once. Invalidation: on write, the application explicitly deletes the cache entry (delete, not update, more on why below). This is the most common pattern and works well for read heavy data that changes infrequently.

Write through: On every write, the application writes to both the cache and the database synchronously. The cache always has fresh data. The cost: every write pays cache latency, including writes to data that is never subsequently read (cold keys pollute the cache). Invalidation is a non problem: the write updates both stores simultaneously.

Write behind (write back): The application writes to the cache only; the cache asynchronously flushes to the database. Very low write latency. Dangerous: a cache crash before the flush loses writes. Only acceptable for data where loss is tolerable (counters that can be approximated, view counts).

Read through: The cache sits in front of the database; the application only ever talks to the cache. On a miss, the cache fetches from the database itself. The cache is the single interface. This is what Redis in "Redis as the primary store" mode looks like, or a CDN in front of an API.

The invalidation problem in detail: Why delete rather than update on a write? Because of race conditions. Scenario: two concurrent requests both write to the database. Request A writes first, then request B writes, then request A tries to update the cache with its (now stale) value, then request B updates the cache with its value. Result: the cache ends up with A's stale value, not B's. Deleting the key on any write forces the next reader to fetch the authoritative value from the database. This is the correct default.

TTL (time to live) is the escape hatch: even if invalidation logic has a bug, the entry will expire. Set a TTL on almost every cache entry. The TTL is a backstop, not a substitute for correct invalidation.

Cache stampede (also called thundering herd): a popular cache entry expires, and simultaneously hundreds of requests miss and all try to regenerate the value from the database at the same time. Fix: probabilistic early expiration (recompute the entry slightly before it expires, with increasing probability as expiration approaches), or mutex/lock on regeneration (first miss acquires a lock, regenerates, others wait).

Idempotency and delivery guarantees.

A distributed system cannot guarantee that a message is delivered exactly once. Networks fail after the receiver has processed the message but before the acknowledgment is sent back. The sender retries. The receiver processes the message twice.

The three delivery semantics:

At most once: The sender fires and forgets, or retries zero times. The message may be lost. Acceptable for: metrics, low stakes notifications, UDP style fire and forget telemetry.

At least once: The sender retries until it receives an acknowledgment. The message will be delivered, but may be delivered multiple times. This is the default for almost every durable message queue (SQS, Kafka, RabbitMQ). The receiver must be able to handle duplicates safely. This is the baseline to design for.

Exactly once: The semantic that every distributed systems marketing team claims and almost no system actually delivers end to end. Kafka's exactly once semantics work within the Kafka broker itself (for a producer writing to a topic and a consumer reading from it, with the consumer committing offsets atomically with the write to its output topic). The moment you cross a Kafka boundary to write to a database or call an external API, you are back to at least once.

The practical solution to at least once delivery is idempotency: design your receiver so that processing the same message twice produces the same result as processing it once.

Idempotency key: A unique identifier for a logical operation, sent by the caller and stored by the receiver. On receipt of a request, the receiver checks whether it has already processed this idempotency key. If yes, return the stored result. If no, process and store the result atomically. This is how Stripe's API works: the client generates a UUID for each charge attempt; if the network times out and the client retries, Stripe returns the result of the original charge rather than charging again.

Implementation requirements:
The idempotency key must be stored durably alongside the operation's result, in the same transaction as the operation itself (or using the outbox pattern, see below).
The check and set must be atomic. A read then write with no transaction between them has a race condition.
The key should have a TTL, you do not need to store idempotency state forever, only long enough that retries are plausible (24 hours to 7 days is typical).

The outbox pattern: How do you guarantee that a database write and a message publication happen atomically, without a distributed transaction? You don't publish from the application directly. Instead:
In the same database transaction that mutates the business data, write an event to an outbox table (same database, same transaction).
A separate process, a CDC (change data capture) listener like Debezium, or a polling poller, reads from the outbox table and publishes to the message queue.
On successful publish and acknowledgment, mark the outbox entry as processed.

This gives you guaranteed at least once delivery without a two phase commit: either the business write and the outbox entry both commit, or neither does. The outbox poller will retry until the message is acknowledged. Combined with idempotency on the consumer, the system achieves end to end exactly once semantics in practice.

The publish step is decoupled from the write, so a crashed poller only delays delivery, it never loses the event or the business row.

The workflow (copy this).

Run this for every new feature that touches persistent data. Budget 30, 90 minutes. The output is a data and consistency plan that lives in the ADR from rung 5.

Step 1, Enumerate your data classes.
List every distinct entity or event your feature reads or writes. Do not lump them together. A "user" and a "user session" are different classes with different consistency needs.

For each class, answer:
What is the write frequency? (per second, per hour, per day)
What is the read frequency and pattern? (by ID, by range, full text, aggregated)
What is the acceptable staleness window? (zero, 1s, 1min, minutes/hours)
What is the cost of a wrong read? (user sees stale data = cosmetic; user gets wrong balance = financial)
What is the cost of a lost write? (lost like = cosmetic; lost payment = unacceptable)

Step 2, Assign a consistency tier to each class.
Based on step 1, place each data class into one of three tiers:
Tier 1 (Strong): Zero tolerance for stale reads or lost writes. Requires linearizability or serializability. Examples: financial balances, inventory counts, seat reservations, auth tokens.
Tier 2 (Session): The user who made a change must see it reflected; other users can see stale data briefly. Requires read your writes. Examples: profile updates, settings, content drafts.
Tier 3 (Eventual): Staleness is acceptable. Approximate is fine. Examples: view counts, recommendation feeds, social like counts, cached search results.

Step 3, Choose storage per class.
Match each class to a storage engine based on access patterns and consistency tier:
Tier 1 + relational access patterns becomes PostgreSQL (default choice for most backend systems at startup/scale up stage)
Tier 1 + high write throughput becomes consider CockroachDB, Spanner, or sharded Postgres
Tier 2 + document shaped, schema varies becomes MongoDB or DynamoDB
Tier 3 + ephemeral/low latency becomes Redis
Any class with full text search requirements becomes Elasticsearch as a secondary index over the primary store
Time series/metrics data becomes TimescaleDB or a dedicated TSDB

Write down why for each choice. "PostgreSQL because it handles our consistency requirements and our access patterns include ad hoc reporting queries we haven't anticipated yet" is a reason. "PostgreSQL because it's what we know" is also a legitimate reason when team familiarity is the binding constraint, write that down too.

Step 4, Design the partition/shard key.
For each data class that will grow beyond single node capacity, choose a partition key:
List the top 3 query patterns for this class. The partition key must appear in each of them (or you accept scatter gather cost).
Check for hot spot risk: will a small number of key values receive the majority of writes? If yes, add a random bucket suffix or choose a different key.
Check for re shard risk: will this key need to change as the product evolves? If yes, choose a more stable surrogate key.

If the data class is below 100 GB and below 5,000 writes/second, you do not need to shard yet. Note this explicitly. "Not sharded; will revisit at 50 GB or 2,000 writes/sec" is a valid answer. Do not pre shard speculatively.

Step 5, Design the cache layer.
For each Tier 2 and Tier 3 data class:
What is the cache key? (must include enough context to be unique, not user)
What is the TTL? (start shorter than you think, 60s for something you'd accept stale, 5s for something borderline Tier 1/2)
What triggers invalidation? (list every write path that makes this cache entry stale)
On invalidation: delete the key, do not update it in place (avoids the race condition above)
What happens on a stampede? (add jitter to TTL, or a per key lock for expensive regeneration)

For Tier 1 data: do not cache at the application layer without explicit coordination. Read from the primary store. The latency cost of coordination is acceptable; serving stale financial data is not.

Step 6, Design the idempotency scheme for each critical write.
A "critical write" is any write whose double processing has a non cosmetic consequence: charges, reservation holds, inventory decrements, email sends, SMS sends, external API calls.

For each critical write:
Who generates the idempotency key? (the caller, the key must be created before the first attempt, not after)
Where is it stored? (the same database that stores the operation result, in the same transaction)
What is the key format? (, e.g., )
What is the TTL? (24 hours minimum; 7 days for payments)
Does this write produce a downstream event? If yes, use the outbox pattern.

Step 7, Set the dial for each decision.
For each decision in steps 3, 6, state the ship faster cut and the hardened version:

Produce the artifact.

Below is a filled in example of the data and consistency plan for a hypothetical event ticketing feature being added to an existing marketplace product. Use this as the skeleton and replace the content with your actual feature.

Data and Consistency Plan, Event Ticketing Feature.

Date: 2026 06 13
Author: Staff Engineer, Platform
Feature: Users can browse events, select seats, reserve them for a 10 minute hold, and complete purchase.

Data Classes.

Consistency Tiers.
Tier 1 (Strong): seat inventory, reservation, order
Tier 2 (Session): user session
Tier 3 (Eventual): event, event view count

Storage Choices.

Partition / Shard Key Analysis.

seat inventory is the only class with near term sharding risk.
Current size estimate: 500 events x 5,000 seats = 2.5M rows. Well within single Postgres instance.
On sale write volume estimate: 500 concurrent users, each attempting 1 reservation/second during peak on sale = 500 writes/second. Within single Postgres with connection pooling (PgBouncer).
Decision: Not sharded. Revisit at 10,000 concurrent users or 50M rows.
Future shard key if needed, distributes by event, which is the natural unit of independent load. Hot spot risk: single blockbuster event could concentrate load. Mitigate with section level queueing in the application layer before that.

Cache Layer.

Stampede protection: search results key uses TTL jitter (±20% of base TTL) to prevent coordinated expiration during traffic spikes.

Idempotency Scheme, Reservation Create.

The reservation write is the critical path. Double processing creates a double hold (two seats reserved for one user) and a double inventory decrement.
Idempotency key, caller uuid is generated client side before the first attempt.
Storage: reservations table has a unique index on idempotency key. The upsert is.
Atomicity: The inventory decrement and the reservation insert happen in a single Postgres transaction. The idempotency key insert is part of the same transaction.
TTL: Idempotency keys are soft deleted after 7 days via a nightly cleanup job (keep 7 days because holds can be retried for up to 24h; 7 days provides margin).
Downstream event: On successful reservation, an outbox table row is inserted (same transaction) with event type reservation.created. A Debezium CDC connector picks this up and publishes to the reservations Kafka topic. Email confirmation and analytics consumers subscribe to this topic and handle their own deduplication via the reservation's idempotency key field in the event payload.

Ship vs Harden Dial.

Pitfalls.

Pitfall 1: One consistency model for everything.
The most common mistake. Teams building their first distributed system pick "eventually consistent" everywhere to maximize write throughput, then discover they have oversold 200 tickets. Or they pick serializable transactions everywhere to stay safe, then discover they can't handle the on sale traffic spike. Fix: classify each data class independently before choosing consistency level. The classification table in the workflow is the tool.

Pitfall 2: Caching update instead of delete on write.
When a write happens, updating the cache entry in place seems more efficient than deleting it, why force a round trip? The problem is the race condition: two concurrent writes to the same entity can result in the stale write winning the cache. Fix: always delete (invalidate) the cache key on any write to the underlying data. Let the next read repopulate it.

Pitfall 3: Choosing the partition key for the current access patterns, not the future ones.
A startup shards its users table by signup date because today's queries filter by cohort. Two years later, the product feature that generates 90% of queries filters by plan type. Every query is now a full shard scan. Fix: identify the one or two access patterns that will dominate at scale (usually: fetch by ID, and one secondary axis). Prefer a shard key that is present in the primary key access pattern. Use secondary indexes sparingly; they do not change the partition key but they allow some non key access patterns to be served from a single shard.

Pitfall 4: Exactly once as an architecture axiom.
Marketing for message queues and streaming platforms says "exactly once delivery." Engineers hear this and stop thinking about duplicates. The guarantee exists only within the bounds of the specific system (within Kafka, for example), and breaks the moment you write to an external sink without idempotency. Fix: assume at least once delivery everywhere and build idempotent receivers. Exactly once is a performance optimization you layer on top of a correct at least once design, not a substitute for idempotency.

Pitfall 5: The outbox table without a TTL or archival plan.
The outbox pattern is correct, but the outbox table grows without bound unless you clean it up. Teams discover this at 3 AM when the outbox table fills the disk and stops accepting inserts, which means no writes to the business tables either (same transaction). Fix: processed outbox rows should be deleted or archived on a schedule, typically by the CDC connector on successful acknowledgment, or by a nightly job with a delete.

Pitfall 6: Re sharding as a fire drill.
Teams decide their shard key was wrong only when performance is already degraded. Re sharding under load requires: dual write to old and new shard layout, a backfill of historical data, a cutover window, and a rollback plan. Each of these is a multi day operation. Fix: set an explicit re shard trigger in the ADR ("we will revisit the shard key when we reach X GB or Y writes/sec") so the decision is made in advance, not under pressure.

Pitfall 7: Hot spot on a monotonically increasing key.
Using an auto incrementing integer or a timestamp as the shard key means all current writes go to the highest value partition. This is not an edge case, it is the default behavior of naive sharding. Fix: for time series data, append a random bucket suffix to distribute writes. For entity IDs, use UUIDs or ULIDs rather than sequential integers when partitioning by ID.

Pitfall 8: Treating the data model as provisional when it isn't.
"We'll refactor the schema later." Later never comes. Schema changes on a live production database are among the most operationally expensive tasks in backend engineering: they require migrations that are backward compatible (so old code can still run), they require online schema change tools (pt online schema change, pg reorg) for large tables to avoid table locks, and they require careful coordination across multiple deploy steps. Fix: design the schema as carefully as you design the public API. Use the reversibility audit from rung 5. The schema is the one way door.

Terms used.
PACELC: Extension of CAP theorem: in the absence of a Partition, there is still a tradeoff between Latency and Consistency.
Linearizability: The strongest consistency guarantee; every operation appears instantaneous and reads always reflect the latest write globally.
Serializability: Transactions execute as if run sequentially, even if concurrent; slightly weaker than linearizability in wall clock ordering guarantees.
Read your writes consistency: A client that writes a value will always see that value in its own subsequent reads.
Polyglot persistence: Using multiple different storage engines within the same system, each optimized for a specific data class or access pattern.
Partition key (shard key): The field whose value determines which physical node stores a given row or document.
Hot spot: A partition or shard receiving a disproportionate share of reads or writes, causing it to become a bottleneck.
Re sharding: Redistributing data across a new set of partitions, typically because the original shard key caused hot spots or the data volume outgrew the partition layout.
Cache aside: A caching pattern where the application reads from cache first, falls back to the database on a miss, and writes to cache manually.
Write through: A caching pattern where every write goes to both cache and database synchronously.
Write behind (write back): A caching pattern where writes go to cache first and are asynchronously flushed to the database.
Cache stampede (thundering herd): A situation where many concurrent requests miss the cache simultaneously and all attempt to regenerate the value from the database.
TTL (time to live): A maximum age after which a cache entry is considered expired and will be evicted.
At most once delivery: A message delivery guarantee where a message may be lost but will never be delivered more than once.
At least once delivery: A message delivery guarantee where a message will be delivered, but may be delivered more than once. The default for durable message queues.
Exactly once delivery: A message delivery guarantee where a message is delivered exactly one time. Achievable only within specific system boundaries; requires idempotency outside them.
Idempotency key: A unique identifier for a logical operation that allows a receiver to detect and discard duplicate requests.
Outbox pattern: A pattern for atomic publication of events by writing them to a local outbox table in the same database transaction as the business write, and relying on a separate process to publish them to a message broker.
CDC (change data capture): A mechanism for capturing row level changes in a database (inserts, updates, deletes) and streaming them to other systems. Debezium is the most common CDC tool for Postgres and MySQL.
Scatter gather: A query pattern where the database must contact multiple partitions to answer a single query, because the query predicate does not include the partition key. Expensive at scale.

Going deeper.

On consistency models: Kyle Kingsbury's Jepsen reports (jepsen.io) are the most rigorous public documentation of how real databases behave under partition and failure conditions. The Jepsen report on your chosen database is required reading before relying on its consistency guarantees in production.

On the outbox pattern: "Transactional outbox" in the microservices.io pattern catalog. Debezium documentation for the specific CDC implementation. Chris Richardson's "Microservices Patterns" book covers this in Chapter 3.

On sharding: Martin Kleppmann's "Designing Data Intensive Applications" Chapters 5 and 6 are the canonical text on replication and partitioning, with detailed treatment of the tradeoffs this rung only surfaces.

On idempotency: Stripe's engineering blog posts on idempotency keys are the most practical treatment of production implementation, including TTL management and the edge cases that appear at scale.

Practice: Take one existing feature you own. Run the workflow from this rung against it. Find one data class whose consistency tier is wrong, either over engineered (paying serializable cost for an eventually consistent use case) or under engineered (accepting staleness for data that should be fresh). Write the ADR entry for what you would change.

Bridge to rung 9: You now know how to choose the right storage, consistency model, and delivery guarantees for a new feature. Rung 9 tackles the adjacent problem: what do you do when the storage choice was already made and it was wrong, or when you need to adopt a new vendor service versus building it yourself? The build vs buy decision and the mechanics of safe, staged migration, the tools for changing the plumbing while people are still living in the building.


Part 13. Build Buy Tenancy Migration.

Build vs Buy, Tenancy, and Safe Migration.
The money, blast radius, and reversibility rung: These are the decisions a staff engineer is paid to get right, not because they're the hardest to code, but because they're the hardest to undo.

Tier: Expert Lesson handle: Write a build vs buy memo with a TCO and lock in/exit analysis and a recommendation, plus an expand contract migration plan for one schema or service change that lets the system run both old and new paths and roll back at any step.

Intuition.

Imagine you're opening a restaurant. You need a point of sale system. You could spend six months building a custom one that fits your workflow perfectly, buy an off the shelf product like Toast for $120/month, or hire a managed service that handles the hardware, software, and PCI compliance for you. The code question, "can we build it?", is never the right question. You obviously can. The right questions are: "What does building it actually cost over three years? What does it cost to leave if we pick wrong? And what is the blast radius if the vendor goes down at 7 PM on a Saturday?"

That is build vs buy. The answer is almost never build, and yet teams build constantly, because engineers are optimists about their own output and pessimists about vendors.

The tenancy question is the restaurant's physical layout: do each of your corporate clients get their own private dining room (silo), a reserved section of the main floor (bridge), or a seat at the shared tables (pool)? The answer shapes your costs, your isolation guarantees, and the blast radius when something catches fire.

The migration question is: once you've made a decision, how do you change it without taking the restaurant dark? The answer is you never close the kitchen, you run the old line and the new line in parallel, test the new one under real load, and only cut over when you trust it. You leave the old burners live until you're certain you'll never need them again.

These three questions, build/buy, tenancy, and safe migration, are the ones that turn into multi quarter incidents when answered carelessly. This lesson gives you a repeatable method for answering all three.

What's Actually Happening.

Build vs Buy: The Real Costs.

The surface trade is capability vs control. The real trade is total cost of ownership (TCO) vs strategic leverage.

TCO has five components:
Build cost, engineering time to design, implement, test, and document. Teams chronically underestimate this by 2 4x. A feature that "should take a sprint" is rarely done in a sprint when you count the edge cases, the operational runbook, and the first two outages.
Operational cost, the ongoing burden once it's live. On call rotations, monitoring, patching, capacity planning, incident response. For most homegrown infrastructure, this is 30 50% of the original build cost per year, forever.
Opportunity cost, what your team didn't build while building this. For a 4 engineer team spending 6 months on a homegrown job queue, the opportunity cost is 6 months of product features. This is almost never in the spreadsheet. It is almost always the decisive number.
Vendor cost, the sticker price of the bought option, plus seats, plus the support tier you'll actually need when things go wrong at 2 AM. Vendors price for your growth, which means the $500/month line at seed becomes $8,000/month at Series B.
Exit cost, the cost to leave. Schema migration, data export, retraining, rebuild time. This is the asymmetric risk that makes "just try it" expensive in hindsight.

Undifferentiated heavy lifting is the concept that makes the build vs buy answer almost always "buy" for infrastructure. If your company's moat is the business logic, the matching algorithm, the pricing model, the recommendation engine, then the queue, the email delivery system, the search index, and the auth layer are all undifferentiated. You get zero strategic advantage from building them better than Kafka, Sendgrid, Elasticsearch, and Auth0. You only get the cost of building them wrong.

The phrase comes from Werner Vogels and it is load bearing: the question isn't "can we build a better message queue" but "should we?" The answer is almost never yes unless messaging is your product.

Lock in has three flavors:
API lock in, your code calls vendor APIs directly. Exit requires rewriting those call sites. Moderate reversibility; the blast radius is bounded to integration code.
Data lock in, your data lives in a proprietary format or system with no clean export path. High exit cost. AWS Aurora is fairly portable. A vendor's proprietary graph database with no standard export format is not.
Operational lock in, your team has optimized entirely around one vendor's tooling, alerting, and deployment model. Switching requires retraining and process change, not just code change. Often underestimated.

An exit analysis asks: if we had to leave in 90 days, what would that actually take? The answer to that question sets the floor on how much leverage the vendor has over you.

Multi Tenancy Models.

Multi tenancy is the strategy for serving multiple customers (tenants) from a shared system. There are three canonical models:

Pool (shared everything)
All tenants share the same database, the same application instances, and the same infrastructure. Tenant isolation is enforced entirely in application logic, a tenant id column on every table, query filters in every repository method, and very careful access control.
Cost: lowest, one cluster to run, one database to manage, linear scaling with tenant count
Isolation: weakest, a query bug, a missing WHERE clause, or a noisy neighbor can affect every tenant simultaneously
Blast radius: maximum, one bad migration or one runaway query can take down all customers at once
Right for: early stage products, SMB SaaS, situations where tenants are low risk and the team is small

Silo (isolated everything)
Each tenant gets their own database instance, their own application deployment, and often their own infrastructure stack. Tenant isolation is physical, not logical.
Cost: highest, N tenants means N databases, N monitoring setups, N deployment targets
Isolation: strongest, a data breach at one tenant cannot physically reach another
Blast radius: minimum, a bad migration on one tenant affects one tenant
Right for: enterprise SaaS with compliance requirements (SOC2, HIPAA, FedRAMP), high value accounts willing to pay for dedicated infrastructure, situations where one tenant's load could meaningfully affect others

Bridge (hybrid)
Most real systems land here. Small tenants share a pool; large enterprise tenants get silo. The application routes requests to the correct backend based on tenant tier. The bridge is sometimes called "pod architecture" when taken to its logical extreme (Slack uses this).
Cost: moderate, you pay for the silo tenants' dedicated infra and the pool tenants' shared infra
Isolation: tiered, enterprise gets physical isolation, SMB gets logical isolation
Blast radius: tiered, a pool incident affects all pool tenants, a silo incident affects one
Right for: SaaS products with a meaningful enterprise motion, situations where the top 20% of revenue needs stronger guarantees than the bottom 80%

The decision is partly technical and partly commercial. Your enterprise contracts will tell you what you need. The question "do we need SOC 2 Type II?" often decides silo vs pool before you write a line of code.

Safe Migration: The Expand Contract Pattern.

The most dangerous migrations are the ones that try to do everything atomically: rename the column, update the application, ship it all at once. These fail because the old schema and the new code have a window of incompatibility, and if you need to roll back, you're stuck.

The expand contract pattern (also called parallel change or parallel run) eliminates the atomic window. It works in three phases:

Phase 1, Expand
Add the new thing without removing the old thing. Add the new column alongside the old one. Add the new service endpoint alongside the old one. Add the new table alongside the old one. At the end of this phase, both old and new exist simultaneously. The system is backward compatible: old code still works, new code also works.

Phase 2, Migrate
Dual write: every write goes to both old and new. Backfill: bring existing data forward into the new shape. Shadow read: read from new, compare to old, log discrepancies, don't trust the new read yet. Feature flag cutover: flip traffic from old to new in a controlled way, one cohort at a time, with the flag as your rollback lever.

Phase 3, Contract
Once the new path is trusted and old path traffic is zero, remove the old thing. Delete the old column, retire the old endpoint, drop the old table. This is the cleanup phase, and it should be treated as a separate deploy, not bundled with anything else.

The key property: you can roll back at any step in phases 1 and 2. Rolling back from phase 3 is expensive (you dropped the old thing), so treat phase 3 entry as a one way door and require explicit sign off.

The system is only ever in one phase at a time, and every arrow except the last one is reversible.

Dual writes are the mechanism that keeps both paths alive during phase 2. When a write comes in, you write to both the old table and the new table (or service). You can make this synchronous (write to both in the same transaction, strong consistency, higher latency) or asynchronous (write to old first, emit an event, write to new via the event pipeline, eventual consistency, lower latency, but with a reconciliation problem if the event is lost). The choice depends on whether you can tolerate a window of inconsistency between old and new.

Shadow reads let you validate the new path under real production load without exposing its bugs to users. You read from old (that's what the user sees), also read from new in the background, diff the results, and log when they disagree. This is the equivalent of running a new pilot in the jump seat before they fly solo. You accumulate confidence before you commit.

Feature flagged cutover means the switch from old to new is controlled by a runtime flag, not a deploy. You can cut over 1% of traffic, watch the error rate, cut over 10%, watch again, cut over 100%. If anything looks wrong, flip the flag back. No deploy required. This is the difference between a reversible cutover and a prayer.

The Workflow (copy this).

Part A: Build vs Buy Decision.

Step 1, Name what you're deciding.
Write one sentence: "We are deciding whether to build/buy/use a managed service for X to serve use case." If you can't write that sentence, you're not ready to evaluate.

Step 2, Generate at least three options.
Minimum: build it yourself, buy an off the shelf product, use a managed/cloud service. Often there's a fourth: use an open source project you operate yourself. Don't anchor on the first option anyone suggested.

Step 3, Run the TCO for each option over 3 years.
For each option, estimate:
Year 0 build/integration cost (in engineer weeks, converted to salary cost)
Year 1 3 operational cost (on call burden, upgrades, incidents, scaling work)
Year 1 3 vendor cost (if applicable, with growth assumptions)
Opportunity cost: what does your team not build if they build this?

Be honest about the last one. It is always the most important number and teams always leave it blank.

Step 4, Run the exit analysis.
For each option: if you had to leave in 90 days, what would it take? List: data export format, migration effort, retraining, rebuild cost. Score lock in as Low / Medium / High with a one sentence justification.

Step 5, Score against your criteria.
Use the criteria sheet from L03. Score each option on the dimensions that actually matter for your system (latency, compliance, team expertise, etc.).

Step 6, Write the memo.
One page. State the decision, the options considered, the TCO comparison (a table is fine), the lock in scores, the criteria scores, and the recommendation with its two or three decisive factors. Include the dissenting case: what would have to be true for the losing option to be right?

Part B: Migration Plan.

Step 1, Define start state and end state precisely.
"We have a users.address text column. We want a normalized addresses table with a foreign key." Don't describe the journey yet. Just pin both ends.

Step 2, List all the code paths that touch the old shape.
Read paths, write paths, background jobs, event consumers, reporting queries, external API contracts. If you don't know all of them, find them before you plan the migration.

Step 3, Write the expand phase.
What do you add without removing anything? Write the exact migration script and the exact application change. Test: does old code still work? Does new code also work?

Step 4, Write the migrate phase.
Dual write plan: where does the dual write live (application layer? CDC event? trigger?), and is it sync or async?
Backfill plan: what SQL or job backfills old data into the new shape? How long does it run? Does it lock tables? Can it run in batches?
Shadow read plan: which service, which flag, which metric tells you the new read is correct?
Cutover plan: what feature flag controls the switch? What percentage ladder do you use (1% becomes 10% becomes 50% becomes 100%)? What metric triggers a rollback?

Step 5, Write the contract phase.
What do you delete? What deploy contains the deletion? Who signs off that old path traffic is zero before you flip this switch?

Step 6, Write the rollback procedure for each phase.
Phase 1 rollback: revert the migration and the app change. Phase 2 rollback: flip the feature flag, stop the dual write, run a reverse backfill if needed. Phase 3 has no rollback, that's why it requires explicit sign off.

Produce the Artifact.

Artifact 1: Build vs Buy Memo (skeleton).

Artifact 2: Expand Contract Migration Plan (skeleton).

A Worked Example.

Scenario: Your team runs a B2B SaaS product. You currently use a homegrown email delivery system, a Python script that calls SMTP directly, with a queue in Postgres. It's been reliable enough but it has no analytics, bounce handling is manual, and the team spends about 4 hours per week maintaining it. You're evaluating whether to keep it, switch to SendGrid, or switch to AWS SES.

Build option (status quo):
Year 0 cost: already sunk, but the refactor to add analytics would be 3 engineer weeks ($15k at blended rate)
Year 1 3 ops: 4 hr/week no 52 weeks no 3 years no $75/hr = $47k
Opportunity cost: those 3 engineer weeks could have been spent on a feature customers are asking for
Lock in: none, you own the code
Exit cost: nothing, you built it

SendGrid:
Year 0 integration: 1 engineer week ($5k)
Year 1 3 vendor cost: $400/month at your current volume, growing to $800/month by year 3 = $18k total
Year 1 3 ops: 1 hr/week (monitoring, occasional support tickets) = $12k
Opportunity cost: lower, since integration is faster
Lock in: API lock in (medium), exit would require rewriting send/event/webhook integration code, 1 week
Exit cost: low; data (bounce lists, unsubscribes) exportable in standard formats

AWS SES:
Year 0 integration: 1.5 engineer weeks ($7.5k), more config, but closer to your existing AWS infrastructure
Year 1 3 vendor cost: $0.10/1000 emails, likely $3k total at your volume
Year 1 3 ops: 1.5 hr/week = $18k
Lock in: operational lock in (medium), AWS ecosystem dependency, but APIs are well documented and data is yours
Exit cost: medium, reconfiguring DNS records, bounce webhook handling

TCO summary:
Status quo (build): $62k + lost product opportunity
SendGrid: $35k total, no opportunity loss
SES: $28.5k total, slightly more ops burden

Recommendation: SendGrid. The TCO is favorable, the integration is the fastest of the three options, and the lock in risk is low, one week to exit if needed. SES is cheaper but adds AWS operational complexity that isn't already amortized in your team's skill set. The status quo is losing on every dimension: it costs more, has no analytics, and consumes engineering time that should go to product.

Dissenting case: If you anticipate reaching 50M emails/month within 18 months, SES's per email pricing becomes meaningfully cheaper than SendGrid's volume tiers and the operational investment pays back.

Migration scenario: Your users table has a full name text column. You're migrating to first name and last name as separate columns. You have a Rails API, a React frontend, and a nightly reporting job.

Phase 1, Expand:

Application change: UserModel writes to full name AND parses it into first name/last name on every write.
Verify: existing tests pass, new columns populated on new writes.

Phase 2, Migrate:
Dual write: application layer, synchronous. If the split name write fails, surface the error (don't silently swallow it).
Backfill: Run in batches of 5,000 rows overnight.
Shadow reads: Add a shadow name split flag. When on, read from first name/last name in the background, compare against full name parse, log diffs. Run for 48 hours.
Cutover ladder: 1% becomes 10% becomes 100% of user facing reads. Rollback trigger: any diff rate above 0.5% in production.

Phase 3, Contract (after 7 days at 100% with zero diffs):

Pre condition: reporting job has been updated to use, confirmed by QA.

Pitfalls.

Pitfall: The TCO spreadsheet omits opportunity cost.
Every homegrown system comparison leaves the opportunity cost blank because it's hard to quantify. This is the mistake. When a 3 engineer team spends 6 months building a search index, the opportunity cost is approximately 18 engineer months of product work. Convert that to revenue impact. Even a rough estimate is better than zero.

Fix: Force yourself to write one sentence: "If we build this, we don't build X." Then ask whether your business would rather have the homegrown infrastructure or X. That sentence usually decides the question.

Pitfall: Treating all lock in as equivalent.
Teams either dismiss lock in entirely ("we can always migrate") or treat any vendor dependency as catastrophic. Both are wrong. API lock in is usually recoverable in weeks. Data lock in in a proprietary format without export tooling can be a multi year problem.

Fix: Score lock in by type and by exit cost, not as a single dimension. A vendor with well documented data export APIs and standard formats has low data lock in even if the API surface is large.

Pitfall: Skipping the exit analysis because you're excited about the vendor.
Vendor demos are optimized to make you excited. The exit analysis is the question you ask when you're not excited, when you're annoyed, overcharged, and need to leave in 90 days.

Fix: Write the exit analysis before the vendor demo, not after.

Pitfall: Pool tenancy with missing tenant filters.
The most common pool tenancy bug is a query that forgets the tenant id WHERE clause. This is a data breach. It happens in code review, in one off scripts, in reporting queries written by people who aren't thinking about multi tenancy.

Fix: Push tenant scoping into the ORM or query builder so it's impossible to forget. In Rails: default scopes on every model. In Django: custom managers. In raw SQL shops: row level security in Postgres. Make the safe path the easy path.

Pitfall: Running the contract phase without confirming old path traffic is zero.
Teams are impatient. They flip the cutover to 100%, wait two days, and delete the old column. Then a background job that runs monthly hits the missing column. Or an external partner's API integration that nobody knew about starts failing.

Fix: Don't enter phase 3 until you have explicit confirmation that every code path touching the old shape has been updated. Search the codebase. Check your API analytics. Check your event consumers. Check your batch jobs. Then wait the full N day confirmation window before you drop anything.

Pitfall: Async dual writes without reconciliation.
If you dual write asynchronously and the event is lost, the new datastore diverges silently. You discover this during the shadow read phase (or worse, after phase 3 cleanup when you discover the new table has 3% fewer rows than you expected).

Fix: Either use synchronous dual writes (simpler, slightly slower), or build a reconciliation job that periodically counts and spot checks the two stores and alerts on divergence.

Pitfall: Feature flags that can't be rolled back quickly.
If your cutover flag requires a deploy to flip, it's not a feature flag, it's a config variable. In an incident, a deploy takes 15 20 minutes. A real feature flag flips in under a second.

Fix: Use a proper feature flag system (LaunchDarkly, Unleash, Flipt, or a simple Redis backed flag) that evaluates at runtime without a deploy. Your rollback SLA is only as fast as your flag flip.

Terms Used.
TCO (total cost of ownership), The full cost of a system over its lifetime: build, operational, vendor fees, and opportunity costs. Not just the sticker price.
Undifferentiated heavy lifting, Infrastructure work that is necessary but provides no competitive advantage because everyone needs it (queues, auth, email delivery, search). The canonical reason to buy rather than build.
Lock in, The degree to which switching away from a vendor or architecture requires costly migration. Comes in API, data, and operational flavors.
Exit analysis, A concrete description of what it would take to leave a vendor or architecture in a fixed time window (e.g., 90 days). The forcing function for honest lock in assessment.
Opportunity cost, What your team gives up by spending time on one thing instead of another. Almost always the most important TCO line and almost always left blank.
Pool tenancy, A multi tenancy model where all tenants share the same database and infrastructure, isolated only by application logic.
Silo tenancy, A multi tenancy model where each tenant gets dedicated, physically isolated infrastructure.
Bridge tenancy, A hybrid multi tenancy model routing tenants to pool or silo based on tier or requirements.
Expand contract pattern, A migration strategy that adds new things before removing old things, keeping both valid simultaneously and enabling rollback at every step. Also called parallel change.
Dual write, Writing to both the old and new data stores or schemas simultaneously during migration, to keep them in sync during the transition window.
Shadow read, Reading from the new path in the background while still serving the user from the old path, used to validate correctness under real production load without user impact.
Feature flagged cutover, Moving traffic from old to new via a runtime flag rather than a deploy, so rollback takes seconds rather than minutes.
Backfill, A job that migrates existing data from the old shape into the new shape, typically run in batches to avoid table locks or performance impact.
Blast radius, The scope of impact if something goes wrong. Silo tenancy has a small blast radius (one tenant); pool tenancy has a large one (all tenants).

Going Deeper.

On build vs buy: Read "The Build vs Buy Decision" chapter in Will Larson's An Elegant Puzzle. For TCO modeling, Brendan Burns' notes on platform engineering TCO are practical and unsentimental. For lock in specifically, Martin Fowler's bliki entry "Vendor Lock In" is the canonical framing.

On multi tenancy: The AWS SaaS Factory whitepapers are detailed and vendor neutral enough to be useful regardless of your stack. Notion's engineering blog post on their database architecture is a good case study in pool to silo evolution as enterprise requirements emerged.

On migrations: Martin Fowler's Refactoring Databases (Pramod Sadalage co authored) is the textbook. The expand contract pattern is covered in depth. For zero downtime database migrations specifically, Braintree's engineering blog series on Postgres migrations under load is practical and battle tested.

Practice: Take a dependency in your current system, a third party API, a library, a managed service, and write the exit analysis for it. How long would it take to leave? What does that tell you about your current lock in posture? Then find one schema migration in your backlog and write the expand contract plan for it, including the feature flag and the rollback trigger.

Bridge to L10: Every decision in this lesson, build vs buy, tenancy model, migration path, is now an input to the final rung. In L10, you will bring the full set of architectural decisions together into a single defensible case, sequence the decisions that are coupled to each other, and stand in front of a tough review owning every dial position you chose and why. The skill you built here, writing down your reasoning before you're asked for it, is exactly what separates a good architecture review from a great one.


Part 14. The Defensible Architecture Case.

Making and Defending the Whole Case.
The synthesis rung: Compose every prior decision into one coherent, evolvable architecture, and own every tradeoff out loud in front of skeptical people.

Tier: Master Lesson handle: Produce an end to end architecture decision dossier for a non trivial system: the criteria, each major decision as a mini ADR with its dial position, a coherence map showing how decisions support each other, a reversibility ordered roadmap, explicitly accepted risks and debt, and a written defense you could deliver in a design review.

Intuition.

Think of a building architect presenting a design to a city planning board. She doesn't walk in with a single blueprint and a shrug. She walks in with a binder: site constraints, load analysis, materials tradeoffs, code compliance, phased construction schedule, and a crisp written rationale for every major call. When a board member says "why concrete instead of steel?", she doesn't say "it depends." She says "steel saves three weeks but requires crane access we don't have on this lot, here's the site map." Every answer traces back to a documented criterion.

That's what a defensible architecture looks like. Not a diagram. A binder.

The problem with most architecture presentations is that they show the conclusion, the boxes and arrows diagram, while hiding the reasoning. Stakeholders and dissenting engineers can't engage with a diagram. They can engage with a case. A case has premises, evidence, tradeoffs, and acknowledged risks. A diagram has none of those things.

The other failure mode is the opposite: a beautiful binder that describes a system so precisely that it becomes a liability the moment the business changes direction. The goal is a defensible architecture, not a predicted one. The difference is that a defensible architecture explicitly chooses which decisions to make now and which to defer, and explains why. It treats the design as a living thing that should remain evolvable, not a finished specification to be implemented exactly.

By this rung you have the tools: criteria sheets (L3), head to head comparisons (L4), ADRs and reversibility calibration (L5), the ship vs harden dial (L6), structural and coupling decisions (L7), data and consistency choices (L8), build/buy and migration strategy (L9). This rung is about composing all of them into a single coherent case and standing behind it.

What's actually happening.

The coherence problem.

Individual decisions can each be locally correct and globally incoherent. Consider:
You choose microservices for independent deployability (L7 decision, reasonable).
You choose a shared relational database for simplicity (L8 decision, reasonable in isolation).
You choose synchronous HTTP between services for low latency (L7 decision, reasonable in isolation).

Each decision has a defensible rationale. Together they produce a distributed monolith: the services can't deploy independently because they share a schema, and the synchronous coupling means a downstream service outage propagates upstream. The decisions fight each other. You've paid the cost of microservices (operational complexity, network overhead) without getting the benefit (independent deployability).

Coherence means the decisions reinforce rather than fight each other. Achieving it requires explicitly mapping the dependencies between decisions before finalizing any of them.

The sequencing problem.

Some decisions constrain others. You cannot make sensible data partitioning choices before you've chosen your consistency model. You cannot make sensible deployment topology choices before you've drawn your service boundaries. You cannot make sensible build/buy choices before you've defined what your core differentiating logic actually is.

The sequencing principle from L5 (reversibility ordering) extends here: make the decisions that constrain the most others first, make them carefully, and treat them as load bearing walls. Make the decisions that are cheap to reverse last or never, defer them until you have signal.

The dependency graph of architectural decisions typically looks like:

Decisions higher in this graph are harder to undo and constrain more. Decisions lower are more local. This is the sequencing order.

Each node constrains the ones below it, reordering the sequence is how a locally correct decision ends up fighting one made earlier.

The evolutionary architecture mindset.

An evolutionary architecture is one that can respond to change at the rate the business requires, without requiring a full rewrite. The mechanism is fitness functions: automated or semi automated checks that verify the architecture's structural properties are still holding.

A fitness function is not a feature test. It tests architectural properties:
"No service crosses more than one bounded context boundary" (a linting rule over import graphs or API call logs)
"P99 latency of the checkout critical path stays under 400ms" (a load test run in CI)
"No service directly reads another service's database" (a network policy check)
"The total deployed artifact size stays under X GB" (a CI gate)

The implication for making the case: when you choose an architecture, you should be able to state the fitness functions that would tell you if it's drifting. If you can't, you don't understand what you're trying to preserve.

A fitness function is a test over an architectural property, not a feature, this one fails the build the moment tenant isolation regresses.

The role of acknowledged debt.

Every architecture ships with debt. The question is whether the debt is tracked or hidden. Tracked debt is a named loan with a stated repayment condition: "We are deploying to a single region until we hit 10k DAU in a second region, at which point we evaluate multi region." Hidden debt is a bomb: the team forgets the assumption was an assumption, and it detonates when the assumption is violated.

The discipline of making the whole case requires naming every significant assumption and deferral explicitly. This is not weakness, it's the proof that the architect understands the design well enough to know where it will break.

Defending to dissent.

Architecture reviews fail in two ways: the presenter caves to the loudest voice, or the presenter dismisses every objection. The goal is neither. It's to steelman every objection, state it as strongly as possible, then either update the design or explain why you're not.

A steelmanned objection says: "I understand why you're worried about X. The strongest version of that concern is Y. Here's why I'm not changing the design: Z. If I'm wrong about Z, here's the signal that would show it and the mitigation I'd take."

This matters because architecture reviews are adversarial in a productive sense. The dissenters are doing you a favor: they're running the adversarial test before production does.

The workflow (copy this).

This workflow produces the architecture decision dossier. Budget a few hours for a real system; you can run it in 45 minutes on a well scoped problem.

Step 1: Write the situation brief (15 minutes)

Before touching any decision, write two to three paragraphs:
What is the system? What does it do?
What constraints are non negotiable? (Regulatory, budget, existing infrastructure, team size, timeline)
What is the primary stress the architecture must survive? (Volume, compliance, change rate, geographic distribution, latency sensitivity)

If you can't write this brief clearly, you are not ready to make architecture decisions. Stop and get clarity.

Step 2: Extract and rank criteria (20 minutes)

Apply the L3 criteria extraction process. For each criterion:
Name it precisely (not "scalable", "handles 50k concurrent writes without degrading P99 read latency beyond 200ms")
Mark it as a hard constraint or a quality to optimize
Assign a weight (1 3) reflecting how much it should drive tradeoffs

Produce a criteria sheet. This is the foundation everything else is scored against.

Step 3: Map the decision dependencies

List every major decision the system requires. Then draw the dependency graph: which decisions constrain which others? Use the layer hierarchy from "What's actually happening" as a starting scaffold. Reorder until dependencies flow one direction. This is your sequencing order, you'll make decisions top to bottom.

Step 4: Make each decision as a mini ADR, in sequence

For each decision, write:
Decision point: What is being decided?
Options considered: At least two real alternatives (use L4 scoring)
Chosen option: What you're doing
Dial position: Where on the ship fast vs harden now axis (L6), with explicit justification
Reversibility: One way door, two way door, or staged? (L5)
Dependencies: Which earlier decisions does this rely on? Which later decisions does it constrain?
Fitness function: How would you know if this decision is drifting?

Do not write one ADR. Write one per major decision. Typical systems have five to ten major decisions.

Step 5: Draw the coherence map

After all decisions are made, create a simple table or diagram showing:
Each decision
Which architectural property it serves (from the criteria sheet)
Which other decisions it reinforces
Any tensions it creates with other decisions

If two decisions fight each other, you have a coherence problem. Either resolve it by revising one decision, or explicitly accept it and name the mitigation.

Step 6: Write the reversibility ordered roadmap

Separate your decisions into three tiers:
Tier 1, Make now, hard to undo: These are the load bearing walls. You're committing to them. List them and explain why you're confident enough to commit.
Tier 2, Make now, staged commitment: You're making a decision with a planned checkpoint to revise. State the checkpoint condition.
Tier 3, Defer: You're explicitly not deciding this yet. State what signal would trigger the decision.

This roadmap is your answer to "why aren't you solving X now?" It shows that deferral is intentional, not avoidance.

Step 7: Write the accepted risks and debt register

For every assumption that could be wrong, write:
The assumption
The consequence if it's violated
The early signal you'd see
The mitigation you'd take

For every tracked debt item:
The shortcut taken
The condition that triggers repayment
The estimated cost of repayment (rough: days/weeks/months)

Step 8: Write the defense narrative

Write two to three pages (or prepare a ten to fifteen minute talk) that covers:
The situation brief and the one to two architectural properties the whole design is optimizing for
The three to four decisions that are most load bearing, each with its rationale and dial position
The hardest tradeoff you made, the place where the design most visibly sacrifices something, and why
The biggest open risk, and why you're accepting it
The fitness functions you'd run to know if the design is holding

This is what you present. Not the diagram. This.

Produce the artifact.

Here is a skeleton dossier for a worked example: a real time collaborative document editor (think: a simpler version of Google Docs) for a B2B SaaS company. The team is eight engineers, the product is six months from launch, and the company has 50 pilot customers.

Architecture Decision Dossier: Collaborative Document Editor.

Situation Brief.

We are building a real time collaborative document editor for B2B customers (teams of 5, 500 people). The primary stress is collaboration under conflict: multiple users editing the same document simultaneously, with changes visible to all editors within one to two seconds. Secondary stress is customer data isolation: enterprise buyers require that their documents cannot be accessed by other tenants.

Non negotiable constraints:
SOC 2 Type II compliance within 12 months
Team of 8 engineers, no dedicated ops team
Must ship a working beta in 6 months
Budget: managed cloud only, no bare metal

Primary optimization target: low latency collaboration with tenant isolation. Everything else is secondary.

Criteria Sheet.

Decision 1: Conflict resolution model.

Decision point: How do we handle concurrent edits to the same document?

Options considered:
Last write wins (LWW): Simple, but destroys data under conflict. Fails the hard constraint. Eliminated.
Operational Transformation (OT): Proven (Google Docs), complex to implement correctly, O(n) complexity with collaborator count.
Conflict free Replicated Data Types (CRDTs): Eventually consistent, composable, library support available (Yjs, Automerge), handles offline first naturally.

Chosen option: CRDT via Yjs. The library handles the hard parts; we don't implement OT from scratch.

Dial position: Ship fast, use Yjs off the shelf. No custom CRDT implementation. We accept whatever consistency guarantees Yjs provides rather than tuning them.

Reversibility: One way door for document data format. Switching conflict resolution models later requires a document migration. Commit carefully.

Dependencies: Constrains the server side sync protocol (must support CRDT state and update messages), constrains the storage model (documents stored as CRDT snapshots + op logs).

Fitness function: Load test with 10 simulated concurrent editors, verify zero data loss or corruption.

Decision 2: Real time sync transport.

Decision point: How do clients receive document updates from other editors?

Options considered:
Polling: Adds latency, wastes bandwidth. Fails the 2s propagation criterion at any reasonable poll interval.
WebSockets with a dedicated sync server: Low latency, stateful, requires sticky sessions or shared state between sync server instances.
WebRTC with server relay (e.g., Yjs y webrtc + signaling server): Peer to peer reduces server load, adds complexity for presence and persistence.

Chosen option: WebSockets with a dedicated sync server backed by Redis pub/sub for multi instance fan out.

Dial position: Slightly toward harden, we add Redis pub/sub now rather than later because without it we can't run more than one sync server instance, which is a single point of failure. Redis is a cheap, well understood addition.

Reversibility: Two way door. The sync protocol can be swapped without touching the CRDT model or storage.

Dependencies: Requires the CRDT decision (Decision 1) to be settled because the message format depends on the CRDT library's wire protocol.

Fitness function: Alert if any WebSocket connection stays disconnected 30s without a reconnect attempt. Synthetic monitor that joins a document and measures time to first update.

Decision 3: Tenant isolation model.

Decision point: How do we guarantee that tenant A cannot access tenant B's data?

Options considered:
Shared database, application layer filtering: Simple, cheap. Relies entirely on query correctness. One bug exposes all tenants. Fails the hard constraint for enterprise.
Shared database, row level security (RLS) enforced by Postgres: Isolation enforced at DB layer, not application layer. One schema, one DB cluster.
Separate schema per tenant: Stronger isolation, more complex migrations, harder to query across tenants for analytics.
Separate database per tenant: Strongest isolation, operationally complex, expensive at low tenant counts.

Chosen option: Shared database with Postgres row level security (RLS). RLS policies enforce tenant id scoping at the DB layer; application queries cannot bypass it.

Dial position: Harden now. Retrofitting tenant isolation into a data model is one of the most expensive late stage rewrites. RLS is not complex to add upfront and the cost of not having it is a SOC 2 failure and potential enterprise deal loss.

Reversibility: Semi reversible. Moving to per tenant schemas later is a migration, not a rewrite. We accept RLS now and schedule the migration decision at 200+ tenants if query contention appears.

Fitness function: Integration test that attempts a cross tenant query with a valid auth token and verifies it returns zero rows.

Decision 4: Service topology.

Decision point: Monolith or services, and if services, where are the seams?

Options considered:
Single monolith: Simple, fast to develop, easy to debug. Risk: the sync server and the document API have different scaling profiles (sync is connection count bound, API is request rate bound).
Microservices: Independent scaling, independent deployability. Overkill for 8 engineers; operational complexity is prohibitive without a dedicated ops team.
Modular monolith with extracted sync server: One deployable unit for the API (document management, auth, billing webhooks), one separate deployable for the WebSocket sync server. Two services, not ten.

Chosen option: Modular monolith + dedicated sync service. The sync server is extracted because it has a meaningfully different scaling profile and failure mode. Everything else is one Rails/Django/whatever app.

Dial position: Cut to ship on internal modularity. We draw the internal module boundaries clearly but don't enforce them with network calls. The sync service is the only extracted service because it's the only one with a demonstrably different operational profile right now.

Reversibility: Two way door for the monolith's internal boundaries. The sync service extraction is more load bearing, reversing it requires collapsing WebSocket state into the main process.

Dependencies: Constrains the deployment model (two services to deploy and operate, not one). Constrains the auth model (sync service must be able to validate auth tokens without calling back to the API service on every message, use JWT validation).

Fitness function: Module boundary linter (e.g., a custom ESLint rule or Ruby cop) that fails CI if a module directly imports from another module's internals rather than its public interface.

Decision 5: Storage technology.

Decision point: Where do documents live, and how are op logs handled?

Options considered:
Postgres only (documents as JSONB + op log as append only table): Simple, one technology, CRDT snapshots stored as blobs.
Postgres + object storage (S3/GCS) for large documents: Keeps DB lean, but adds operational complexity and a second storage tier.
Purpose built operational transform / CRDT backend (e.g., Liveblocks, PartyKit): Buy rather than build sync infrastructure entirely.

Chosen option: Postgres for document metadata and CRDT snapshots; op log in Postgres append only table with TTL compaction after snapshot. No separate object storage initially.

Dial position: Cut to ship. Postgres handles our scale (50, 500 customers) without issue. We add S3 offload when average document size or op log volume exceeds thresholds we measure, not predict.

Checkpoint condition: If any document's op log exceeds 10MB without compaction catching up, evaluate S3 offload. If average document JSONB exceeds 5MB, evaluate same.

Fitness function: Dashboard metric tracking p95 and max document/op log sizes. Alert at threshold.

Coherence Map.

Coherence assessment: The CRDT becomes sync transport becomes storage decisions form a consistent chain. The modular monolith + Postgres choices consistently prioritize operational simplicity, which is appropriate given the team constraint. The one structural tension is RLS performance overhead vs. sub 2s latency, acceptable because document reads are not on the hot path of the sync protocol.

Reversibility Ordered Roadmap.

Tier 1, Commit now (load bearing walls)
CRDT model (Yjs), document data format is not migrateable cheaply
Tenant isolation via RLS, retroactive isolation is one of the most expensive retrofits
WebSocket sync protocol, agreed wire format with clients

Tier 2, Make now, checkpoint to revise
Redis pub/sub for sync fan out, checkpoint: if Redis becomes a reliability bottleneck, evaluate Kafka; trigger is two or more Redis caused incidents per quarter
Modular monolith topology, checkpoint: if any internal module exceeds 3 deploys/day blocked by unrelated modules, extract it; trigger is measured deploy contention, not predicted

Tier 3, Defer explicitly
Multi region deployment, defer until we have customers outside one geography; trigger is a signed contract with a latency SLA from a second region
Per tenant schemas, defer until 200+ tenants or measured query contention attributable to shared schema
S3 document offload, defer until measured document/op log size exceeds thresholds defined in Decision 5
Read replicas, defer until p95 read latency exceeds 100ms; instrument now, act then

Accepted Risks and Debt Register.

Defense Narrative.

The one paragraph case

This architecture makes one primary bet: that the biggest risk to this product is data integrity under collaboration, and that operational complexity is the biggest risk to a team of eight. Every major decision is a consequence of those two priorities. We use Yjs to not implement a CRDT from scratch. We use a modular monolith to not operate ten services. We use Postgres RLS to harden tenant isolation at the data layer before we have a compliance incident. We defer multi region, per tenant schemas, and object storage until the system tells us it needs them, not because we think those problems won't come, but because adding them now would cost us the six month timeline and introduce complexity we can't staff.

The hardest tradeoff

We chose a shared Postgres cluster with RLS over per tenant schemas. Per tenant schemas would give us stronger blast radius isolation and make tenant offboarding trivial. We're not doing it because at our current scale, the migration complexity and operational overhead of schema per tenant is not justified, and RLS enforced at the DB layer satisfies our SOC 2 auditor. If we reach 200 tenants or see query contention, we migrate, it's hard but it's been done, and we've pre scoped the path.

The biggest open risk

Yjs is a third party CRDT library we are treating as a black box. If there are correctness bugs in edge cases, we may lose user data in ways that are difficult to diagnose after the fact. Our mitigation is a fuzz test harness that runs concurrent edit simulations before every release, and an op log that makes replaying document state possible. We accept this risk because the alternative, implementing OT or a custom CRDT, is a multi month investment that takes the team off product work during the most critical six months of the company.

How we'll know if it's holding

The fitness functions that would tell us the architecture is drifting:
CRDT fuzz test fails: data integrity is at risk.
Cross tenant query integration test fails: tenant isolation has regressed.
p95 propagation latency 2s in synthetic monitor: sync performance has degraded.
Module boundary linter fails: internal coupling is increasing.
Any document op log 10MB: storage assumptions are violated.

If all five are green, the architecture is holding. If any is red, we have a specific, scoped problem to fix, not a "the system is slow" investigation.

Pitfalls.

Pitfall 1: Presenting the diagram instead of the case

The boxes and arrows diagram shows what you decided, not why. Stakeholders who disagree cannot engage with a diagram, they can only say "I don't like it." Stakeholders who ask questions cannot get answers from a diagram. Always lead with the criteria and the case; use the diagram as a visual aid, not the substance.

Fix: Build the narrative first. Add the diagram last, as an illustration of decisions already explained in prose.

Pitfall 2: Making decisions out of sequence

Choosing your deployment topology before settling your data consistency model is like choosing a roof before knowing the floor plan. Decisions made out of dependency order tend to conflict later.

Fix: Draw the dependency graph before making any decisions. If you can't draw it, you don't understand the design well enough yet.

Pitfall 3: Hiding debt instead of tracking it

"We'll deal with that later" said with no written record is a hidden bomb. The team that encounters it six months from now has no context for why the shortcut was taken and no checkpoint that was supposed to trigger repayment.

Fix: Write every deferred decision as a Tier 3 item with a named trigger condition. If you won't write the trigger, admit to yourself that you're hiding it, not deferring it.

Pitfall 4: Local optima per decision

Each decision looks great in isolation; together they fight. This is the hardest pitfall to spot because it requires holding the whole design in mind simultaneously.

Fix: The coherence map step (Step 5) exists specifically for this. Force yourself to fill in the "creates tension with" column honestly. If a decision creates tension with three others, you have a candidate for revision.

Pitfall 5: Over specifying the deferred future

Some architects respond to "you haven't solved X" by solving X right now in excruciating detail, even though X isn't a real problem yet. The result is a system that's more complex than it needs to be and whose future solving machinery is probably wrong anyway because the future hasn't happened.

Fix: "We defer X until trigger condition Y" is a complete and correct answer. You are not required to pre solve every future problem. You are required to know what signal would cause you to solve it.

Pitfall 6: Caving to the loudest voice in the review

Someone in the review will advocate loudly for a different choice. If you don't have a written case, the loudest voice wins by default.

Fix: Before the review, write the steelman for every objection you expect. When the objection comes, say: "I expected this concern. The strongest version of it is steelman. Here's why I'm not changing the design: reason. Here's the signal that would change my mind: trigger." This is not stubbornness, it's discipline. If the objection reveals something your steelman missed, update the design. If it doesn't, hold the line.

Pitfall 7: Treating "defensible" as "finalized"

A defensible architecture is not a closed architecture. It should explicitly state what would change the decisions, that's part of what makes it defensible. An architect who says "this design is complete and correct" is more suspect, not less, than one who says "here are the three things that would cause me to revise Decision 2."

Fix: Include trigger conditions for every Tier 1 decision. Even load bearing walls can be moved if the building needs to change.

Terms used.
Architecture decision dossier: A collected record of all major architectural decisions for a system, including criteria, rationale, dial positions, and accepted risks. The binder, not the diagram.
Coherence map: An explicit mapping of how decisions reinforce or create tension with each other, used to identify local optima that fight globally.
Decision dependency graph: A directed graph showing which architectural decisions constrain which others, used to determine the correct sequencing order.
Evolutionary architecture: An architecture designed to respond to change at the rate the business requires, achieved by specifying fitness functions over structural properties rather than locking in a final topology.
Fitness function: An automated or semi automated check that verifies a specific architectural property is still holding (e.g., no cross module imports, P99 latency under threshold, no cross tenant queries possible).
Load bearing wall: A decision that is both hard to reverse and constrains many downstream decisions. Requires the most deliberation before committing.
Reversibility ordered roadmap: A three tier classification of decisions into: commit now (hard to undo), make now with a checkpoint, and defer explicitly. Replaces a flat project plan with a risk calibrated sequence.
Steelman: The strongest possible form of an opposing argument. Useful in design reviews to force honest engagement with dissent rather than dismissing weaker versions of objections.
Tracked debt: A named architectural shortcut with a written trigger condition for repayment and an estimated repayment cost. Distinguished from hidden debt, which has no trigger and is forgotten.
Trigger condition: A specific, measurable signal that would cause a deferred decision to be made or a tracked debt item to be repaid. What turns "we'll deal with it later" into a real commitment.

Going deeper.

The best written treatment of evolutionary architecture as a discipline is Building Evolutionary Architectures by Ford, Parsons, and Kua, it develops the fitness function idea far beyond what's sketched here and gives patterns for maintaining architectural properties under continuous delivery. For the communication side of architecture reviews, the best practice is to attend as many real reviews as possible, both as presenter and as reviewer; the adversarial dynamic is something you have to feel, not read about.

The ADR format used in L5 remains the right unit of record. Over time, your dossier becomes your ADR log. When decisions are revisited, you don't rewrite the old ADR, you write a new one that supersedes it, keeping the full reasoning history intact. Six months from now, that history will be worth more than any diagram.

This is the end of the curriculum. Every prior rung, fit over best, criteria extraction, head to head comparison, reversibility calibration, the ship vs harden dial, coupling and Conway, consistency and delivery guarantees, build/buy and migration, was preparation for this: being the person in the room who can make the whole case, own every tradeoff, and know exactly what would change their mind.


Part 15. Debug.

Backend Architecture Tradeoffs: Debugging at Staff Level.
When the decision practice itself goes wrong, how to diagnose a bad backend architecture call, localize which decision poisoned the system, and stabilize before you root cause.

"Debugging" in this domain does not mean fixing a stack trace. It means diagnosing a decision that has started costing the team, a shard key that fossilized into a hot spot, a consistency model that's corrupting balances, a service split that turned every feature into a distributed transaction, a tenancy model that leaks one customer's data into another's query. The bug is rarely in the code; it's in the reasoning that produced the code, and often in reasoning made months ago by someone who has since left, encoded now in a few terabytes of data that make the decision hard to unmake. This playbook is how a staff engineer finds the poisoned decision, corners the hard ones, and knows when to stop diagnosing and stabilize.

How this layer fails.

The characteristic failure modes here are not compiler errors, they are decisions that were locally plausible and globally wrong, and whose cost compounds as data accumulates behind them. The recurring ones:
Criteria drift. The decision optimized for a criterion that wasn't the real one, the team weighted write throughput when the binding constraint was read your writes correctness, and now customers see stale balances after their own deposits. The classic tell: a technically excellent, well benchmarked choice that is nonetheless producing user visible wrongness.
Constraint that was actually a preference. Something got treated as a hard constraint ("we must be microservices," "we must use this NoSQL store") that was really a teammate's taste or a resume line. The whole matrix bent around a bound that didn't exist, disqualifying the boring monolith and Postgres option that would have won.
Second order ambush. The consequence of the consequence lands after data accumulates. The shard key was chosen for even writes; a year later one tenant grew to 40% of traffic and now owns a molten partition while the others idle. The first order call was right at launch scale and the second order effect was never priced.
Consistency model mismatch. The store's actual guarantee is weaker than the application assumes. Code written as if reads are strongly consistent runs on an eventually consistent replica, and the bug is intermittent, data dependent, and invisible under light load, it only appears when replication lag and a fast following read collide.
Delivery guarantee gap. A retry path exists with no idempotency behind it. At least once delivery meets a non idempotent handler and the retry double charges, double ships, or double increments. Nothing is "broken", the system is doing exactly what at least once promises, and the missing dedup key is the actual fault.
Incoherent portfolio. Each decision is defensible alone but they fight each other, a strong consistency requirement layered on a cache with no invalidation story, an async event pipeline feeding a report that's queried as if it were synchronous, a per tenant silo model wired to a shared connection pool. Nothing is individually broken; the composition is (rung 10).
Reversibility misjudged. A one way door was walked through as if it were two way, the shard key picked in an afternoon, the storage engine chosen because someone knew it, and now the reversal is an online migration of terabytes that nobody budgeted.
Accidental debt surfacing. Deferred hardening that was never logged comes due as a surprise bill, the read replica that was "coming later," the backfill that never ran, the single primary quietly approaching saturation. Nobody chose it as a loan; it just wasn't written down, so it ambushes the on call.
Stale decision, expired constraints. The monolith was right at two teams and is now throttling six; the un sharded table was right at a gigabyte and is now a page every night. The call was correct when made, the constraints changed, and no revisit trigger fired, so a right answer quietly became legacy.

The triage sequence, the first fifteen minutes.

Order matters here, and the order is chosen to cut the most search space per minute:
Read the ADR first, or note its absence. Before touching anything, find the decision record for the suspect area. It tells you the original context, the criteria, the scale it was validated at, and what was rejected, which instantly separates "this was always wrong" from "this was right and the world (or the data volume) changed." If there is no ADR, that absence is itself the first finding: an undocumented shard key or consistency choice means nobody can tell you why, and you're now debugging archaeology through the schema.
Re derive the binding constraint, then check it still holds. The fastest way to find a poisoned decision is to ask "what single constraint did this bend around, a latency budget, a consistency guarantee, a throughput target, and is that still the real constraint at today's scale?" A constraint that expired (the load grew past what was modeled) or never existed (a phantom "requirement") explains most bad calls faster than any code or query plan reading. This is second because it's cheap and it frequently ends the investigation.
Confirm the data layer is telling the truth before blaming the app. Third, check the actual guarantees the storage and delivery layers provide against what the application code assumes. Is this read hitting a replica with lag? Is this "exactly once" actually at least once with no dedup? Is this transaction actually spanning two services with no distributed guarantee? A staggering share of backend architecture bugs are the app trusting a promise the infrastructure never made, you look here third because it's where the subtle, data dependent, load dependent failures hide.

Why this order: the ADR is the cheapest, highest information read (someone already did the analysis and recorded the scale it was valid at); the binding constraint is the single most common root cause and re deriving it is a whiteboard exercise; and the guarantee mismatch check is where the expensive, intermittent failures live but takes the most effort to inspect because it requires reproducing the timing. You spend your first fifteen minutes in descending order of information per minute.

Localizing the fault.

The search space is "which of the dozen plus interlocking decisions is causing this?" Halve it with these bisections:
Bisect by blast radius. Sort the candidate decisions by reversal cost. The high blast radius ones (storage engine, shard key, consistency model, tenancy model, service boundary) are both more likely to be the culprit and more likely to have an ADR you can read. Start there; the two way door details, a retry count, an index, are usually noise.
Bisect by the criteria sheet. Line the symptom up against the original criteria. Is the pain in a criterion that was weighted low (you underinvested, a deliberate cut coming due, e.g. "we knew we skipped replicas") or weighted high (the decision failed at its own stated goal, a genuine mistake, e.g. "we chose this store for low latency and latency is the problem")? That single question cuts the space in half and tells you whether you're looking at debt or error.
Bisect by timeline and data volume. Ask when the pain started relative to when the decision shipped and what the data volume was then versus now. Pain that appeared immediately points at a first order mistake; pain that appeared as the table crossed some size points at a second order effect or an expired capacity assumption. In backend systems the data volume axis is often more diagnostic than the calendar, the bug that starts at 10M rows is a scale bug, not a code bug.
Bisect read path vs write path. Split the symptom by whether it's a read problem or a write problem. Stale data, wrong reads, and replica lag live on the read path; lost updates, double writes, hot partitions, and lock contention live on the write path. This single cut eliminates half the architecture immediately and points you at either the consistency/caching decisions or the partitioning/delivery decisions.
Bisect coherence pairwise. When the portfolio feels incoherent, don't stare at all ten decisions, check them in pairs along the known coupling seams: consistency no cache, storage engine no query pattern, partition key no access pattern, service boundary no transaction boundary, tenancy model no resource isolation. The fight is almost always between two specific neighbors, and pairwise inspection finds it far faster than holistic worry.

The hard bugs.

The hot partition second order effect. The shard key was right against the key distribution you tested and wrong against the one you shipped to, uniform on paper, Zipfian in reality, so one tenant or one celebrity row melts a single node while the rest idle. It's invisible at launch and brutal at scale. Cornering it: reconstruct the original capacity model and ask what key distribution it assumed, then measure the actual per partition load in production. The bug isn't the key formula; it's that the distribution assumption expired. Corner it with per partition metrics, not aggregate ones, the average partition is healthy, which is exactly why aggregate dashboards hide it.

The replication lag heisenbug. Code assumes read your writes; the read goes to an eventually consistent replica; the bug only fires when a read closely follows a write and lag happens to exceed the gap. It vanishes under a debugger (you're slow enough that lag resolves), vanishes under light load (lag is near zero), and reappears intermittently in production. Cornering it: stop trying to reproduce it by hand. Reproduce it under load with induced lag, or read the code path for a write immediately followed by a read of the same datum routed to a replica, the fault is structural, not timing lucky, so find it by inspecting the routing, not by hoping it fails again while you watch.

The retry storm double write. A non idempotent handler behind an at least once delivery path. Everything is correct until a network blip triggers a retry, and now the payment is charged twice, the inventory decremented twice, the email sent twice. It's rare, load correlated, and catastrophic when it hits. Cornering it: trace one affected record's full write history and look for the duplicated effect with near identical timestamps, that signature says "same logical operation, delivered twice." The fix is never "stop the retries" (retries are correct); it's the dedup key or idempotency table the original design skipped. These are maddening because the delivery layer is behaving exactly as designed.

The distributed transaction in disguise. A service boundary was drawn straight through what should have been a single atomic operation, so "create order and reserve inventory" is now two calls with no shared transaction. Under happy path it works; under partial failure you get orders with no reservation or reservations with no order. It looks like a flaky bug and is actually a boundary mistake (rung 7). Cornering it: map the operation to the services it touches and count the transaction boundaries it crosses. Any business invariant that must hold across two services with no saga or outbox is the bug. Corner it by reproducing a mid operation failure, kill one service between the two calls, and watch the invariant break.

The silent legacy drift. No incident, no error, just a slowly rising cost from a decision whose constraints quietly expired. The monolith that was right at two teams and now blocks six deploys a day; the single primary at 70% and climbing a point a month; the un sharded table whose nightly job creeps from minutes toward hours. Cornering it: this one has no symptom sharp enough to trigger investigation, which is exactly the danger. You catch it only with periodic portfolio review against revisit triggers (rung 10) and trend graphs, not point in time alerts, it is the bug that debugging on symptom structurally cannot find, so it demands scheduled inspection instead.

False trails.

Symptoms in this domain that reliably point at the wrong cause:
The database gets blamed for a data model problem. "Postgres is slow" is almost always "we're doing an N+1, or we never added the index, or we modeled a graph as recursive joins." The database is the visible thing; the schema or access pattern decision is the actual fault. Swapping to a shinier store fixes nothing and costs two quarters of migration to reproduce the same query against a less mature engine.
"We need microservices" as a cure for a coupling problem. Deploy friction and merge conflicts get diagnosed as a monolith problem when they're a module boundary or CI problem inside the monolith. Splitting adds network calls, distributed transactions, version negotiation, and operational surface, real new costs, to "solve" something a clean internal boundary would fix for free (rung 7 and 9). The coupling follows you across the network, now with latency.
The cache blamed for a consistency bug. When users see stale data, attention rushes to the cache. But the stale read is often the replica, not the cache, or it's the cache doing exactly what an absent invalidation strategy guarantees. You'll tune TTLs for a week and reproduce the bug, because the real fault is that the consistency model was never specified per data class (rung 8).
The loud recent deploy blamed over the quiet old decision. When pain surfaces, attention rushes to the most recent commit. But second order effects and expired capacity assumptions surface long after their cause, as data crosses a threshold, not as code changes, so the recent deploy is often innocent and the real fault is a shard key or storage choice from a year ago. Recency is a bias, not evidence; check the data volume timeline before the git log.
A beautiful decision matrix mistaken for a correct one. The most dangerous false trail is your own rigor: a legible, well scored matrix feels like proof, but if the weights were wrong or the spike ran at the wrong scale, the whole thing is a confident mistake with terabytes now committed behind it. Don't let the artifact's polish end the investigation into whether its inputs, especially the scale its numbers were measured at, were right.

When to stop debugging.

The staff judgment call is knowing when root causing a decision has become more expensive than stabilizing around it, and having the discipline to switch modes cleanly.

Mitigate first when the bleeding is active. If a consistency bug is corrupting data or a hot partition is dropping writes right now, you stabilize before you diagnose. Fail over, shed load, flip the feature flag off, route reads back to the primary, add the emergency dedup check, the cheapest mitigation that stops the loss, and only then open the investigation. With data, the added stakes are corruption: a bleed that writes wrong data is worse than one that serves slow reads, so for anything touching write correctness, stopping the writes buys you the room to think. Root cause is a luxury you purchase with a stopped bleed, not a thing you do while it flows.

Rollback beats forward fix for one way doors gone wrong, but data makes rollback its own migration. If a high blast radius decision is failing, the instinct to "fix it forward" is usually a trap, you're compounding a one way door mistake with more irreversible work under pressure. But respect what makes backend rollback different from frontend: you often cannot simply revert, because data was written under the new decision. Reverting a schema or a consistency model is itself an expand contract migration, run backwards, and it must preserve the data written in between. So the move is: stop the bleed with a mitigation now, then execute the reversal as a planned migration with dual writes and a backfill, not a panicked. The reversal you sketched in the blast radius map is the reversal you now execute, carefully, because the data is real.

Preserve evidence while you stabilize. The failure of the incident is the best data you will ever get about which decision was wrong, and stabilizing tends to erase it. So before you fail over or roll back: snapshot the breaching metrics (the per partition load, the replication lag at failure, the duplicate write timestamps), capture the corrupted records themselves before any cleanup job runs, and note the exact data volume and traffic shape when it broke. Then write the reversal itself as an ADR, context, what failed, at what scale, why you reverted, and the revisit trigger that must be met before anyone tries this path again. That record is what stops the team from re litigating the same failed shard key in six months, and it turns a painful incident into the institutional memory the next engineer needs.

Know when the answer is "don't build" or "buy instead." Sometimes the decision under debug shouldn't have been made at all, and the fix isn't a better version, it's deletion or purchase. Collapsing the premature microservice split back into the monolith, dropping the hand rolled eventual consistency scheme for a managed store that guarantees what you need, buying the search or auth capability you tried to build (rung 9): the courage to un make a decision is as much a staff move as making one. If diagnosis reveals the whole branch was a mistake, stabilizing means pruning it, not perfecting it.

See also.
Tools, the instruments that prevent most of these failures if set up beforehand
Concepts ladder, the ten rungs whose failure modes this playbook diagnoses
L05: reversibility, blast radius, and the ADR, the one way/two way judgment behind rollback first
L08: data, consistency, and delivery, the guarantee mismatches behind the hardest bugs here
L10: making and defending the whole case, coherence, revisit triggers, and periodic review
Incident response, the general mitigate first / preserve evidence discipline
Distributed systems, the consistency, delivery, and partition failure modes in depth
Debugging, systematic fault localization as a general practice


Part 16. Tools.

Backend Architecture Tradeoffs: Tools.
The staff engineer's instrument panel for making, recording, and defending backend architecture decisions, the concrete artifacts that turn instinct into evidence, and that let a decision survive the person who made it.

This domain has no CLI. Its instruments are documents, tables, small experiments, and runbooks, the things that let you compare options instead of arguing vibes, and that let a sharding key or a consistency model be chosen on the record instead of in a hallway. A junior engineer treats these as ceremony to be skipped under deadline. A staff engineer knows they are the deadline: the half day spent on a criteria sheet is what saves the two quarters spent unwinding the wrong storage engine after data has accumulated behind it. Backend decisions bite harder than frontend ones because the data model is the most expensive one way door in the building, you cannot refactor a shard key the way you refactor a component. Below is the toolbox, how each instrument is actually wielded when the stakes are real, and, just as important, what each one cannot tell you.

The toolbox at a glance.

Core tools, deeply.

The weighted criteria sheet.

What it is. A short table: each row a criterion (p99 read latency, peak write throughput, durability target, operational headcount, blast radius of a bad shard key), each with a weight, a source, and a stated way it would be measured. It is the rung 3 artifact made physical, and it is the single most load bearing instrument on this panel because every other tool measures against it.

How a staff engineer actually uses it. The tutorial version treats weights as neutral fact finding. The real move is the opposite: you write the criteria sheet knowing it is itself the decision in disguise, because whoever sets the weights has already chosen the winner. So you set the weights before you look at the options, publicly, with the stakeholders in the room, precisely so nobody (including you) can back fit them to the answer they wanted. The other real move is hunting for the single binding constraint: the one criterion whose weight is effectively infinite because failing it disqualifies the option regardless of everything else. "We need read your writes on the balance field" is a binding constraint that quietly eliminates every eventually consistent store on the table, find it first and half the matrix collapses.

Power move. Attach a source to every weight, "sub 5ms p99 reads weighted high because checkout blocks on this call and 60% of revenue flows through it, per traces", so the sheet defends itself. A criterion with no source is somebody's preference wearing a lab coat, and naming the source is how you tell a genuine requirement from a resume driven one (the rung 3 elicitation discipline).

Blind spot. The sheet cannot tell you whether your weights are right, only whether you applied them consistently. Garbage weights produce a beautifully rigorous wrong answer. It also flattens interactions: storage, consistency, partitioning, and delivery guarantees (rung 8) constrain each other, and a flat sheet scored per decision misses that a locally optimal cache choice silently loosens a consistency contract the application layer depends on.

The options / decision matrix.

What it is. Options down the rows (always including "do nothing / keep what we have" and "buy it"), weighted criteria across the columns, a score in each cell with a one line justification and a confidence flag (fact / estimate / guess), a weighted total per option.

How a staff engineer actually uses it. They distrust it in exact proportion to how convincing it looks. A matrix makes a comparison legible while hiding that the weights were a choice and the scores are guesses dressed as integers. So the staff move is to treat the total as a conversation starter, not a verdict: when the numbers say Postgres wins by two points over the document store, you ask "do I actually believe that, or did I pick weights that made it win?", and if the honest answer is that the other option feels right, that is a signal the criteria sheet is missing a criterion you care about. The confidence flags matter more than the scores: a column full of "guess" flags means you have a spike to run, not a decision to make.

Power move. Run a sensitivity check, jiggle the two most subjective weights by a reasonable amount and see if the winner changes. If a five percent weight nudge flips the decision, you don't have a decision; you have a coin flip wearing a spreadsheet, and you should say so out loud rather than launder the randomness through false precision. Add the rung 4 tie breaker row at the bottom: the single spike that would most change the answer.

Blind spot. It cannot price second order effects, the consequence of the consequence that bites after data accumulates. A matrix scores the option you can see today; the resharding cost, the coordination tax of a distributed transaction, the invalidation bugs a cache introduces all land later and never fit cleanly in a cell.

The spike.

What it is. A small, timeboxed, throwaway experiment that tests one falsifiable assumption against real conditions, production shaped data volume, realistic concurrency, the actual write pattern, before you commit to the path that assumption underwrites.

How a staff engineer actually uses it. They spike the riskiest assumption, not the most interesting one. The discipline is converting an opinion ("Postgres will handle our write volume") into a falsifiable claim ("a single primary sustains 8k writes/sec at p99 under 20ms with our row size and index set") and then building the smallest thing that can kill that claim. The output that matters is not the demo, it is the number, and whether it survives contact with production shaped data. Backend spikes live or die on data realism: a query plan that is instant on ten thousand rows and catastrophic on ten million is the entire reason you spike at all, so you load the spike to the scale you'll ship to, not the scale that's convenient.

Power move. Timebox it and pre commit to the kill threshold in writing, "if p99 exceeds 20ms at 8k writes/sec we shard, decision made before we run it", which stops the spike from degrading into building the real thing and stops you from moving the goalposts when you're emotionally invested. Attach the scale you ran at to the result, so the evidence carries its own expiry date.

Blind spot. A spike measures the slice you built under the conditions you chose. It cannot see the long tail of production, the hot partition that only forms under a real key distribution, the retry storm, the 3am operational burden of running the thing. It de risks one assumption; it does not de risk the system.

The blast radius map.

What it is. A quick enumeration of what breaks if a decision is wrong, tables, services, teams, downstream consumers, and crucially the data already written under the choice, plus how much coupling the decision introduces between parts that were independent.

How a staff engineer actually uses it. They use it to ration rigor. Deliberation is expensive; you cannot ADR every choice. The map sorts decisions into one way doors (wide radius, costly reversal, storage engine, shard key, tenancy model, service boundary: slow down, gather evidence, write it down) and two way doors (narrow radius, cheap reversal, a nullable column, a queue's retry count: decide fast, move on, revisit if wrong). In backend work the reversal cost is dominated by data gravity: the expensive part of unwinding a decision is rarely the code, it's migrating or backfilling everything already stored under the old assumption. The failure this prevents is the inverse of the frontend one: agonizing over a column name while waving a sharding scheme through in a standup.

Power move. Estimate reversal in the currency of the constraint that matters, engineer weeks, teams that must coordinate, and gigabytes that must be rewritten live, not in abstract "hard/easy." "Reversing this shard key means an online resharding of 4TB with dual writes over roughly a quarter" is a number that ends the debate about whether this deserves an ADR.

Blind spot. Blast radius is an estimate made from where you stand today, and both coupling and data volume grow after the decision ships. The map is honest about known dependencies; the ones that hurt are the couplings that form later and the data that piles up faster than you modeled.

The ADR (Architecture Decision Record).

What it is. A short durable document: context, the decision, the alternatives considered and rejected, the consequences accepted, and the conditions that would force a revisit. It is how one person's judgment becomes institutional memory.

How a staff engineer actually uses it. They write the rejected options with as much respect as the chosen one, because the ADR's real audience is a future engineer who will look at "we chose eventual consistency for the feed" and be one edit away from "fixing" it into a distributed transaction that tanks availability. The rejected alternatives section is the message in a bottle that says "we thought of that, here's why it lost." The other real move: an ADR is only honest if it records consequences you dislike, "we accept that the outbox pattern adds a poller and a dedup table, and that exactly once is really at least once plus idempotency." An ADR with no downsides listed is marketing, and readers can smell it.

Power move. Give every ADR a "revisit when" line, the named metric or org event that should reopen it. An ADR without one silently claims to be true forever, which is how a correct call becomes legacy.

Blind spot. An ADR records the decision, not whether it was correct, and it cannot enforce itself. It is inert paper unless someone links to it, reads it, and honors the trigger. It captures memory; it does not create discipline.

The debt ledger entry.

What it is. A tracked record of hardening you consciously deferred when you chose the ship faster dial position, what you cut, why, and the trigger that should force paying it down.

How a staff engineer actually uses it. They use it to keep the distinction between deliberate debt (a financing decision, taken with eyes open, logged) and accidental debt (a surprise bill nobody chose, which per rung 6 is not a dial position, it's a loss). The ledger entry is what makes deferral defensible: "we shipped a single primary with no read replicas and deferred sharding; paydown trigger is sustained writes crossing 6k/sec or storage crossing 2TB." Written down, that's a responsible loan. Unwritten, it's the thing that ambushes the on call two quarters later when the primary saturates and nobody remembers the ceiling was a known, accepted choice.

Power move. Every entry gets a paydown trigger, not a date. "Fix later" rots; "fix when p99 write latency crosses 30ms" fires exactly when the debt starts costing more than the fix. Wire the trigger to a metric you already alert on so it can actually fire.

Blind spot. The ledger records what you knew you were deferring. It is silent on the hardening you didn't realize you were skipping, the missing idempotency key you didn't know you'd need until the first retry storm double charged a customer.

The capacity / load model.

What it is. A back of envelope (or spreadsheet) model that turns product numbers into system pressure: expected requests/sec, read:write ratio, row sizes, growth rate, fan out, and the resulting load on each component, then the point at which each component runs out of headroom.

How a staff engineer actually uses it. They build it before choosing a partition scheme or a sync vs async boundary, because most backend one way doors are really capacity decisions in disguise. The model's job is to surface two things: the hot spot (the key or partition that receives disproportionate traffic, the celebrity user, the tenant that's 40% of load) and the ceiling (the throughput or storage point where the current shape stops working). A staff engineer models the skewed distribution, not the average, because the average never pages you, the hot partition does. The model is what tells you whether "just add a cache" answers a real bottleneck or papers over a query you should fix.

Power move. Model the distribution, not the mean. A key that's uniform on paper and Zipfian in reality is the difference between a shard scheme that balances and one that melts one node while nine sit idle. Explicitly write the skew assumption down so the spike can test it.

Blind spot. A capacity model is arithmetic over assumptions, and the assumptions are where reality diverges, traffic patterns shift, a feature goes viral, a batch job you forgot lands at midnight. It sizes the load you predicted; it cannot size the load you didn't imagine. Pair it with a spike to convert its riskiest number from estimate to fact.

The expand contract migration runbook.

What it is. A step by step plan for changing a schema, storage engine, or service boundary while the old and new paths run simultaneously, parallel change, dual writes, backfill, shadow reads, and a feature flagged cutover with a rollback step at every stage.

How a staff engineer actually uses it. They treat it as the tool that demotes one way doors to two way doors. The whole reason the data model is the most expensive door in the building (rung 8) is that you can't change it live, except you can, if you have the runbook. The move is to never do a big bang migration: you expand (add the new column/table/service and dual write to it), backfill (copy historical data in the background, in batches, throttled), verify (shadow read from the new path and compare against the old without serving it), cut over (flip a flag so reads come from the new path, old path still warm), and only then contract (remove the old path once the new one has proven itself). Each stage is independently reversible, which is what makes a "permanent" decision survivable.

Power move. Add the shadow read comparison stage before any cutover, serve from the old path, read from the new in parallel, log every mismatch. It catches the migration bug in production traffic before the new path is authoritative, which is the only place some bugs appear. The mismatch rate is your go/no go signal, and it's a real number, not a hope.

Blind spot. The runbook makes the mechanics of change safe; it says nothing about whether the target design is right. You can flawlessly, reversibly migrate to a worse data model. It de risks the how, not the what, that's the criteria sheet's job.

Choosing under pressure.

"There's no time, just pick something." Reach for the blast radius map first, and only that. Thirty seconds of "is this a one way or two way door, and how much data gets trapped behind it?" is the highest leverage triage you can do. If it's a two way door, a retry count, a nullable field, decide now on instinct and move; deliberation would be waste. If it's a one way door, the shard key, the tenancy model, that is precisely the moment to refuse the false urgency and buy an hour for a criteria sheet, because the reversal cost dwarfs the hour by orders of magnitude.

"Two options, the team is split, the debate is circular." The argument is circular because you're comparing options without a shared ruler. Stop scoring and build the weighted criteria sheet together, the split is almost always a disagreement about weights (how much do we value consistency vs availability, hiring pool vs raw throughput), not about facts. Surface the weights and the loop ends; the matrix mostly fills itself in afterward.

"We agree on the criteria but disagree on whether it'll hold at scale." That's a factual dispute, and factual disputes get spikes and a capacity model, not more meetings. Build the load model to find the ceiling, convert the disagreement into a falsifiable claim against production shaped data, pre commit to the kill threshold, and let the number settle it. An afternoon of measurement beats a week of confident assertion from both sides.

"We committed to a data model and now it's wrong." Don't panic rewrite. Reach for the expand contract migration runbook, it's the tool that makes a "permanent" mistake survivable. Dual write, backfill, shadow read to prove the new path, flag the cutover, keep rollback at every stage. And write the reversal as an ADR so the next person understands why the original call expired.

"Leadership wants a decision recorded and defensible." Lead with the ADR, and make its rejected alternatives section the strongest part. Skeptical stakeholders (rung 10) are moved by named tradeoffs and considered and rejected options, not by authority, the ADR that shows its work is the one that survives the review.

Setup that pays rent.

The staff move is that the incident is not the moment to start generating evidence, by then you're improvising rigor under pressure. You instrument first, so the tools have data to bite on:
Stand up a decision log before the first big decision. A single folder of ADRs with a consistent template means that when the hard choice arrives, writing it down is a ten minute fill in, not a from scratch essay you'll skip because you're busy. The template is the discipline; the empty template you set up in calm is what you reach for in the storm.
Wire the metrics your future triggers and spikes will read. Revisit triggers, debt paydown triggers, and spike thresholds all need numbers, p99 latency per endpoint, writes/sec per table, storage growth rate, per partition load, replication lag, per tenant resource share. If those aren't already measured, your falsifiable assumptions have nothing to be tested against and your triggers can never fire. You cannot spike against a number you don't collect, and you cannot notice a hot partition you never graphed.
Keep idempotency and an outbox as house defaults, not per crisis retrofits. The delivery guarantee decisions from rung 8 (at least once plus dedup keys, the transactional outbox) are brutally expensive to add after the double charge incident and cheap to establish as a pattern up front. Bake the dedup key into the write path early; it is the seatbelt you cannot install mid crash.
Keep a running debt ledger, not a per crisis one. A live ledger that every ship faster choice appends to means deferred hardening, the missing replica, the un sharded table, the deferred backfill, accumulates visibly instead of ambushing you. Start it empty on day one; a ledger created in response to a saturation incident has already failed at its one job.
Pre agree the composition and consistency defaults in writing. Rung 7's lesson, start in a modular monolith, extract services only when team topology forces it, and rung 8's, default to the strongest consistency the load allows, loosen deliberately, belong in a written standard before someone excited about microservices or an exotic store proposes one under deadline. A pre committed default puts the burden of proof on the departure from boring, where it belongs.

The through line: every instrument here works best when it already exists, half filled, before the pressure arrives. Setting them up is the calm day work that the incident cannot spare time for, and in backend systems, where the wrong default silently accretes millions of rows behind it, that calm day work is the difference between a two way door and a catastrophe.

See also.
Concepts ladder, the ten rungs these tools operationalize
Debugging at staff level, what to do when the decision practice itself goes wrong
Dictionary, precise definitions of constraint, blast radius, consistency model, and the dial
L05: reversibility, blast radius, and the ADR, the door classification and record keeping these instruments serve
L08: data, consistency, and delivery, the hardest to reverse layer the migration runbook exists for
Design docs & ADRs, the ADR as a first class practice
Staff level thinking, the judgment layer these instruments serve
Data modeling, the backend specific one way door these tools guard


Part 17. Dictionary.

Dictionary: Backend Architecture Tradeoffs, Evaluating Before You Commit.

An exhaustive, alphabetically sorted glossary of terms used when evaluating, selecting, and documenting backend architecture decisions. Each entry is defined plainly and precisely. Brief analogies appear where they add clarity.

A.

ADR, See Architecture Decision Record.

Architecture Decision Record (ADR)
A short, structured document that captures a single architectural decision: the context that forced the choice, the options considered, the decision made, and the consequences. ADRs create an auditable trail so future engineers understand why the system is the way it is, not just what it is. A common format is Michael Nygard's template: Title / Status / Context / Decision / Consequences.

At least once delivery
A messaging guarantee in which the infrastructure ensures every message is delivered to a consumer at least one time, but may deliver it more than once if an acknowledgment is lost or a retry fires. Consumers must therefore be idempotent, processing the same message twice must produce the same result as processing it once.

Asynchronous messaging
A communication pattern in which the sender emits a message and continues without blocking, rather than waiting for a response. The receiver processes the message independently, decoupling the two parties in time. Compare with synchronous request/response.

Availability
In the CAP theorem sense, the guarantee that every request to a non failing node receives a response (though that response may not reflect the most recent write). High availability systems keep serving traffic even during network partitions or partial failures.

B.

Backfill
A one time data migration job that populates a new column, table, or store with historical records that existed before the new schema or service was introduced. Backfills run in parallel with live traffic and require care to avoid overloading the database or producing inconsistent intermediate states.

Blast radius
The maximum scope of damage a single failure, bug, or bad deployment can cause. A monolith has a large blast radius (one bad deploy can take down everything); a well scoped microservice has a smaller one. Reducing blast radius is a primary reason to decompose systems.

Build vs. buy
The decision to develop a capability in house versus purchasing or licensing an existing product or managed service. Building gives control and differentiation; buying (or using open source) reduces time to market and shifts maintenance burden, but may introduce vendor lock in or capability gaps.

C.

CAP theorem
Eric Brewer's theorem stating that a distributed data store can guarantee at most two of three properties simultaneously: Consistency (every read reflects the latest write), Availability (every request gets a response), and Partition tolerance (the system continues operating despite network partitions). Because partitions are unavoidable in practice, real systems must choose between CP (sacrifice availability) and AP (sacrifice strong consistency). See also PACELC.

Cache invalidation
The process of marking or removing a cached entry when the underlying data changes, so stale data is not served. Often cited as one of the two hard problems in computer science ("cache invalidation and naming things"). Strategies include TTL expiry, event driven invalidation, and write through updates.

Cache aside (lazy loading)
A caching pattern where the application code checks the cache first; on a miss, it fetches from the database, writes the result into the cache, and returns it. The cache is populated on demand rather than proactively. Easy to implement but risks a thundering herd on cold start.

Cohesion
The degree to which the elements inside a module or service belong together and serve a single, well defined purpose. High cohesion means a service does one thing well; low cohesion (a "god service") mixes unrelated concerns and becomes hard to reason about. High cohesion and low coupling are the twin goals of good decomposition.

Consistency
In distributed systems, the guarantee that all nodes see the same data at the same time. Strong consistency means a read always returns the latest committed write. Eventual consistency means replicas will converge to the same value given enough time with no new writes. Not to be confused with the C in ACID, which means data transitions leave the database in a valid state.

Constraint
A hard boundary that a solution must not violate, regulatory requirements, budget caps, existing contracts, or team skill sets. Unlike criteria, constraints are binary: a design either satisfies them or is disqualified. Identifying constraints early prevents wasted evaluation effort.

Conway's Law
Melvin Conway's observation that organizations design systems that mirror their own communication structure. A company with three backend teams will tend to produce a system with three subsystems, regardless of whether that decomposition is technically ideal. The corollary: if you want a certain architecture, align your team structure to match.

Cost of delay
The economic value lost per unit of time by not delivering a capability. Explicitly quantifying cost of delay forces prioritization to account for time value, a medium effort feature with high urgency may be worth more than a low effort feature with no time pressure.

Coupling
The degree to which one module or service depends on the internals of another. Tight coupling means a change in one component forces a change in another; loose coupling means components interact only through stable, narrow interfaces. High coupling is the primary enemy of independent deployability.

Criteria weighting
The assignment of relative importance scores to evaluation criteria before scoring options in a decision matrix. Weighting forces explicit acknowledgment that not all criteria matter equally (e.g., operational cost may matter more than developer ergonomics for a given team).

D.

Decision matrix
A tabular tool for comparing architectural options against a set of weighted criteria. Each option receives a score per criterion; scores are multiplied by weights and summed to produce a total. The matrix surfaces tradeoffs visibly and makes implicit assumptions explicit. The numbers are aids to discussion, not oracles.

Dedup key
A unique identifier attached to a message or operation so that a consumer can detect and discard duplicate deliveries. Common in at least once delivery systems to achieve idempotent processing. Often implemented as a client generated UUID stored in a "processed messages" table or cache.

Dual write
A migration technique in which an application writes to both the old and new data stores simultaneously, keeping them in sync during a transition period. It enables gradual cutover but introduces complexity around write ordering, partial failures, and consistency between stores.

E.

Event driven architecture
An architectural style where components communicate by producing and consuming events, records of something that happened, rather than calling each other directly. Publishers emit events without knowing who (if anyone) will consume them, enabling loose coupling and easy extension. The tradeoff is increased operational complexity and harder end to end tracing.

Eventual consistency
A consistency model where writes propagate asynchronously to all replicas, and the system guarantees that, in the absence of new updates, all replicas will eventually converge to the same value. Suitable for workloads where stale reads are tolerable (shopping cart, social feed counts) but problematic where correctness depends on latest state (bank balances, inventory reservation).

Evolutionary architecture
An approach that treats architecture as something that changes incrementally over time in response to new information, rather than something designed completely upfront. Relies on fitness functions to detect architectural drift and on reversible, incremental changes to avoid big bang rewrites.

Expand contract migration
A zero downtime schema or API change pattern with three phases: (1) expand, add the new column, endpoint, or field while keeping the old one; (2) migrate traffic and data to the new form; (3) contract, remove the old form once nothing depends on it. Ensures backward compatibility throughout.

Exactly once delivery
A messaging guarantee that every message is delivered to the consumer exactly one time, no duplicates, no losses. True exactly once is extremely difficult to achieve across distributed systems and usually relies on idempotency plus transactional commit coordination (e.g., Kafka transactions). In practice, most systems aim for at least once delivery plus idempotent consumers rather than true exactly once.

F.

Feature flag (feature toggle)
A configuration mechanism that enables or disables a code path at runtime without a deployment. Flags allow dark launches, gradual rollouts, A/B tests, and instant kill switches for problematic features. They accumulate as tech debt if not cleaned up after rollout.

Fitness function
An automated check, typically a test, metric threshold, or architectural analysis, that verifies the system continues to satisfy a specific architectural characteristic over time. Borrowed from evolutionary computation. Examples: a test that fails if a service's p99 latency exceeds 200ms, or a linting rule that prevents circular dependencies between modules.

G.

GraphQL
A query language and runtime for APIs in which clients specify exactly the shape and depth of data they need in a single request. Reduces over fetching and under fetching common in REST. Tradeoffs include complex caching (queries are dynamic), N+1 query risk on the server, and a steeper schema design learning curve.

gRPC
A high performance RPC framework from Google that uses Protocol Buffers for schema definition and HTTP/2 for transport. Strongly typed contracts, efficient binary serialization, and built in streaming make it well suited for internal service to service communication. Less human readable than REST+JSON and requires more tooling.

H.

Hot partition
A condition in a partitioned or sharded system where a disproportionate fraction of traffic or data lands on a single shard or partition, exhausting its capacity while other shards sit idle. Common when the shard key is poorly chosen (e.g., keying by user ID when one user generates 80% of traffic). Mitigation includes key salting, sub sharding, or adding per key rate limits.

I.

Idempotency
The property of an operation such that applying it multiple times produces the same result as applying it once. Idempotent endpoints and consumers are safe to retry without side effects. Critical in distributed systems where at least once delivery, network retries, and timeouts make duplicate execution likely.

M.

Managed service
A cloud provider operated service (database, message queue, identity, etc.) where the provider handles provisioning, patching, scaling, and high availability. Reduces operational burden and undifferentiated heavy lifting but may introduce vendor lock in and less fine grained control.

Message queue
A durable intermediary that stores messages produced by one component until a consumer processes them. Decouples producers from consumers in time and rate. Examples: RabbitMQ, Amazon SQS, Redis Streams. Enables buffering, load leveling, and retry logic.

Microservices
An architectural style in which an application is structured as a collection of small, independently deployable services, each owning its own data and exposing a well defined API. Benefits include independent scaling and deployment, technology heterogeneity, and small blast radius. Costs include distributed systems complexity, network overhead, and operational overhead per service.

Modular monolith
A single deployable application whose internal codebase is organized into well defined, loosely coupled modules with enforced boundaries, but without the network boundary of microservices. Offers many of the maintainability benefits of microservices while avoiding distributed systems complexity. A common stepping stone before (or instead of) full decomposition.

Monolith
An application deployed as a single unit, where all components share a process, memory space, and usually a single database. Simple to develop and test initially; becomes harder to scale, deploy safely, and maintain as it grows. Not inherently bad, many successful systems run monoliths at scale.

Multi tenancy
An architecture in which a single running instance of an application serves multiple customers (tenants), with logical (or physical) separation of their data and configuration. Reduces infrastructure cost and operational overhead. Core challenge is ensuring strict tenant isolation so one tenant's data or behavior cannot affect another's.

MVP cut
The deliberate decision about which capabilities are required for an initial release (Minimum Viable Product) versus deferred to later iterations. Defining the MVP cut forces prioritization against user value, not engineering completeness, and prevents scope creep from delaying learning.

N.

NoSQL
A broad category of databases that depart from the relational/tabular model, trading some ACID guarantees or querying flexibility for improved scalability, schema flexibility, or specialized access patterns. Subcategories include document stores (MongoDB), key value stores (Redis, DynamoDB), wide column stores (Cassandra), and graph databases (Neo4j).

Non functional requirement (NFR)
A requirement that specifies how a system behaves rather than what it does, performance, availability, security, maintainability, scalability, compliance. NFRs are often unstated until violated; surfacing them explicitly is essential before committing to an architecture.

O.

Observability
The degree to which the internal state of a system can be inferred from its external outputs. The three pillars are logs (discrete events), metrics (aggregated numeric measurements over time), and traces (end to end request paths across services). A system is observable when engineers can ask novel questions about its behavior without deploying new instrumentation.

One way door
A decision that is difficult or impossible to reverse once made, migrating to a proprietary data format, choosing a specific database engine for a critical system, or committing to a particular API contract with external partners. One way doors deserve disproportionate deliberation. Contrast with two way door.

P.

PACELC
An extension of the CAP theorem by Daniel Abadi that addresses the latency/consistency tradeoff that exists even when the network is not partitioned. The theorem states: if there is a Partition, choose between Availability and Consistency; Else (no partition), choose between Latency and Consistency. More complete than CAP for evaluating real world database behavior.

Parallel change (expand contract)
See Expand contract migration. "Parallel change" specifically emphasizes running old and new code paths simultaneously so the system remains functional throughout the transition.

Partitioning
The division of a dataset into disjoint subsets (partitions) that can be stored, indexed, or processed independently. Horizontal partitioning (splitting rows across nodes) is called sharding. Vertical partitioning (splitting columns or features into separate tables or services) is another form. Partitioning enables horizontal scale but requires careful key selection to avoid hot partitions.

Pool vs. silo model
Two approaches to multi tenancy isolation. In the pool model, all tenants share the same database tables and infrastructure, differentiated only by a tenant ID column, operationally efficient but harder to isolate noisy neighbors. In the silo model, each tenant gets dedicated infrastructure (separate database, separate schema), stronger isolation and easier compliance but higher cost and operational complexity.

Polyglot persistence
The practice of using multiple different database technologies within a single system, each chosen for the access patterns it serves best. A service might use PostgreSQL for transactional records, Redis for session caching, Elasticsearch for full text search, and S3 for blob storage. Maximizes fit for purpose but increases operational surface area and complicates data consistency across stores.

R.

Read through cache
A caching pattern where the cache itself is responsible for fetching from the database on a miss, the application always reads from the cache, and the cache delegates to the backing store as needed. Simplifies application code compared to cache aside but requires a cache that supports this mode (e.g., Redis with a loader plugin, or a caching proxy).

Replication
The process of maintaining copies of data on multiple nodes for availability, durability, or read scaling. Synchronous replication waits for replicas to acknowledge writes before confirming to the client (stronger durability, higher latency). Asynchronous replication confirms immediately and propagates later (lower latency, risk of data loss on primary failure).

REST (Representational State Transfer)
An architectural style for HTTP APIs that treats server side resources as addressable URLs and uses standard HTTP verbs (GET, POST, PUT, DELETE, PATCH) to operate on them. Stateless, widely understood, and easy to cache. Less efficient than gRPC for high throughput internal calls and lacks a machine readable contract by default (though OpenAPI fills that gap).

Reversibility
The ease with which an architectural decision can be undone or changed. Highly reversible decisions (swapping a logging library) can be made quickly; low reversibility decisions (splitting a monolith's database) require more upfront analysis. Reversibility is a first class input when deciding how much time to spend on a decision.

S.

Second order effects
Consequences of an architectural decision that are not immediately obvious, the downstream, indirect, or emergent impacts. Choosing microservices has a first order effect (independent deployability) and second order effects (teams must now manage distributed tracing, service discovery, and contract testing). Failure to reason about second order effects is a primary cause of architecture regret.

Service boundary
The explicit interface and contract between two services or modules, the seam where one unit of responsibility ends and another begins. Well drawn service boundaries align with domain boundaries (business capabilities) and minimize the data and behavior that must cross them. Poorly drawn boundaries create chatty communication and tight coupling between services.

Shadow read
A migration technique in which both the old and new data stores are queried simultaneously; the old store's result is served to the user while the new store's result is compared (logged or shadowed) for correctness validation, without affecting production behavior. Allows testing the new store under real traffic before cutover.

Shard key
The field or composite of fields used to determine which shard a given piece of data belongs to. Choosing a good shard key is critical: it must distribute load evenly (avoiding hot partitions), align with the most common query patterns, and ideally be immutable. Poor shard key selection is hard to fix after the fact.

Sharding
A form of horizontal partitioning where data is split across multiple independent database nodes (shards), each responsible for a subset of the data. Enables horizontal scale beyond what a single node can handle. Introduces complexity around cross shard queries, transactions, and rebalancing.

SQL
Structured Query Language, the standard language for relational databases (PostgreSQL, MySQL, SQLite, etc.). Relational databases enforce schemas, support ACID transactions, and enable powerful ad hoc querying via joins. The right default for most transactional workloads; can be scaled further than commonly assumed before NoSQL alternatives are warranted.

Strong consistency
A guarantee that after a write completes, any subsequent read (from any node) will return that write's value. Requires coordination across replicas (consensus protocols like Paxos or Raft), which adds latency. Contrast with eventual consistency.

Synchronous request/response
A communication pattern where the caller sends a request and blocks until it receives a response. Simple to reason about and debug but creates temporal coupling, if the called service is slow or down, the caller is affected. Contrast with asynchronous messaging.

T.

Team topology
The organizational structure and interaction mode of engineering teams, as popularized by Skelton and Pais's book Team Topologies. Four fundamental team types (stream aligned, platform, enabling, complicated subsystem) and three interaction modes (collaboration, X as a service, facilitating) shape how systems evolve. Closely related to Conway's Law, team structure and architecture co evolve.

Tech debt
The accumulated cost of shortcuts, deferred improvements, and suboptimal decisions made to ship faster. Like financial debt, it accrues "interest" in the form of increased development friction, bug rate, and onboarding time. Not inherently bad, taking on intentional, tracked tech debt to meet a deadline is a valid tradeoff; untracked or unacknowledged debt is the problem.

Tenant isolation
The guarantee that one tenant in a multi tenant system cannot access, affect, or observe another tenant's data or resources. Can be enforced at the data layer (row level security, separate schemas), the network layer (separate VPCs or namespaces), or the application layer. Regulatory requirements (HIPAA, SOC 2, GDPR) often define the required isolation level.

Total cost of ownership (TCO)
The full lifecycle cost of an architectural choice, including initial build or licensing fees, ongoing operational costs (compute, storage, egress, support contracts), maintenance engineering time, and migration costs if the choice needs to change. Comparing TCO, not just upfront cost, is essential when evaluating build vs. buy or managed service options.

Tradeoff
An exchange in which gaining one desirable property requires sacrificing another. Architectural tradeoffs are unavoidable because desirable properties (consistency vs. availability, simplicity vs. scalability, speed of delivery vs. code quality) are often in tension. Explicitly naming tradeoffs, rather than pretending an option has only upsides, is the foundation of honest architecture evaluation.

Transactional outbox
A pattern for reliably publishing events alongside database writes without a distributed transaction. The application writes both its business data and a pending event record to the same local database transaction (the "outbox" table). A separate process (poller or CDC trigger) reads the outbox and publishes events to the message broker, then marks them sent. Guarantees events are never lost even if the broker is temporarily unavailable.

Two way door
A decision that can be easily reversed or changed if it turns out to be wrong, choosing a logging framework, picking an internal variable naming convention, or selecting a pagination style for an internal API. Jeff Bezos popularized this framing: two way door decisions should be made quickly, by the smallest appropriate group, without lengthy approval cycles. Contrast with one way door.

U.

Undifferentiated heavy lifting
Operational work that does not contribute to a company's competitive differentiation, managing server patches, configuring load balancers, tuning replication, running a certificate authority. AWS popularized the phrase to justify using managed services so engineering effort concentrates on what makes the product unique.

V.

Vendor lock in
The state of being so deeply dependent on a specific vendor's proprietary APIs, data formats, or services that switching to an alternative is prohibitively costly. Acceptable when the vendor's capability provides substantial value and the switching cost is understood and accepted upfront. Dangerous when it is accidental or when the vendor's roadmap or pricing diverges from your interests.

W.

Weighted criteria, See Criteria weighting.

Last updated: 2026 06 13
