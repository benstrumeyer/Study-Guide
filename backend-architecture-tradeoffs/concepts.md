# Backend Architecture Tradeoffs — Evaluating Before You Commit

A guided ladder from first principles to architect-level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle — a small deliverable that forces you to do the thinking, not just read about it. Work them in order; every rung assumes the vocabulary of the ones below it.

---

## Rung 1 — [Beginner] There Is No Best, Only Fit

**Cluster: What an architecture tradeoff actually is**

Every architectural choice is a purchase: you hand over something of value to receive something else. "Should we add a cache?" is not a question with a correct answer — it is a question about your specific load, team size, budget, deadline, and risk tolerance. "It depends" is not a dodge; it is the answer, and your job is to decode what it depends *on*. Learning to separate functional requirements (what the system must do) from non-functional requirements — the -ilities: scalability, reliability, maintainability, operability — is the first move. Learning to tell a preference ("I like Redis") from a decision ("we need sub-5ms reads at 50k RPS and our DB can't do it") is the second.

**Handle:** Take one familiar backend choice — for example, "should we add a cache?" — and write a half-page note listing what it *buys* (latency, throughput, reduced DB load, cost savings at scale) and what it *costs* (cache invalidation complexity, stale-data risk, ops overhead, another moving part to fail). For each side, state the specific conditions under which that side dominates. No recommendation yet — just the two columns.

---

## Rung 2 — [Beginner] The Map of Recurring Decisions

**Cluster: A guided tour of the decisions that appear on nearly every backend**

Before you can evaluate well, you need to recognize what you're evaluating. A small set of decisions recurs across nearly every backend system: monolith vs microservices, synchronous vs asynchronous communication, SQL vs NoSQL, strong vs eventual consistency, cache or not, REST vs gRPC vs GraphQL, build vs buy, single-tenant vs multi-tenant. For each, there is a plain-English version of what is actually being chosen (not just the buzzwords) and a characteristic symptom — the smell that signals the decision is now live on the table rather than theoretical.

**Handle:** Produce a one-line-per-decision cheat sheet for the ~10 recurring decisions above. Each entry has three fields: the decision name, the plain-English question it answers (e.g., "Where does code boundary == team boundary?"), and the smell that signals it needs to be decided *now* rather than deferred (e.g., "two squads are stepping on each other's deploys").

---

## Rung 3 — [Novice] Surfacing the Real Criteria

**Cluster: Deciding on evidence instead of vibes**

Most bad architecture decisions are made against requirements nobody actually checked. The work at this rung is elicitation: turning "it needs to be fast" into a latency budget, "it needs to scale" into a peak RPS number, "the team is small" into a headcount and average tenure. Hard constraints are binary — miss them and the option is off the table. Soft preferences are weighted — they shift the score but don't disqualify. Non-goals are as important as goals: explicitly stating "we are not optimizing for sub-100ms reads at this stage" prevents a team from gold-plating the wrong dimension. The failure mode here is optimizing for a requirement nobody actually has.

**Handle:** Write a weighted criteria sheet for a real or sample decision. Include 5–8 named criteria, each marked either *hard constraint* (with the threshold that disqualifies an option) or *weighted preference* (with a numeric weight that makes the relative importance explicit). Add at least one explicit non-goal. The criteria sheet should be specific enough that two engineers using it would score the same option the same way.

---

## Rung 4 — [Novice] Comparing Options Against Criteria

**Cluster: The comparison method itself**

Given real criteria, the next discipline is generating and comparing genuine options — not just the first idea versus doing nothing. Good comparison always includes at least three options: the obvious choice, a simpler alternative, and the "do nothing / keep what we have" baseline. Each option is scored against each weighted criterion, with a one-line justification per cell and a confidence flag (is this a known fact, a reasonable estimate, or a guess?). Assumptions must be explicit because they are where options get unfairly promoted. Spiking — a time-boxed experiment to retire a single critical unknown — converts guesses to facts before the decision locks. Analysis paralysis is real; timebox the evaluation.

**Handle:** Build a decision matrix: options as columns, weighted criteria from Rung 3 as rows. Score each cell, write one justification line, and flag confidence (high / medium / guess). Sum the weighted scores to reach a provisional pick. Add one row at the bottom: the single experiment (spike) that would most change the answer, and what you'd do if the experiment went each way.

---

## Rung 5 — [Intermediate] One-Way Doors, Blast Radius, and the Decision Record

**Cluster: The evaluation method capstone**

Not all decisions deserve the same rigor. Two-way doors — cheap-to-reverse choices — can be made quickly, tried, and unwound if wrong. One-way doors — choices that are expensive or impossible to undo — demand more deliberation before committing. The blast radius of a wrong choice quantifies the damage if you have to live with it: a bad column name is low blast radius; a bad sharding key is catastrophic. Second-order effects matter too: the decision forecloses certain futures and opens others. Cost of delay (waiting for more information) must be weighed against cost of being wrong (locking in a bad choice). All of this gets written into an Architecture Decision Record (ADR) — a short document capturing context, options considered, the decision made, the consequences accepted, and the conditions that would force a revisit.

**Handle:** Author a complete ADR for a decision from the previous rungs. Classify it explicitly as a one-way or two-way door and justify the classification. State the blast radius if the decision is wrong. List 2–3 trigger conditions — specific observable events — that would reopen the decision for revision.

---

## Rung 6 — [Intermediate] The Dial: Cut to Ship vs Harden With Time

**Cluster: The two dials made explicit and general**

Every implementation decision has a dial: how much hardening to invest now versus how much to defer in exchange for shipping faster. The MVP cut accepts deliberate technical debt — known shortcuts taken consciously, with the intent to pay them down. Accidental debt (shortcuts taken without awareness) is not a dial position; it's a loss. The reversibility test governs what's safe to defer: anything cheap to add later can wait; anything whose absence bakes a constraint into the system cannot. Deliberate debt must be tracked — a brief register entry noting what was deferred, the risk it carries while deferred, and the trigger that forces paydown — so it remains a loan and does not become a default.

**Handle:** For one decision, write two paired specs: a *ship-faster cut* and a *hardened version*. Then write a tracked-debt register entry for the cut: what's deferred, the specific risk it carries, and the concrete trigger (metric threshold, event, deadline) that forces paying it down. Add a one-paragraph defense of which dial position you'd choose right now, given a stated deadline, headcount, and risk tolerance.

---

## Rung 7 — [Advanced] Structure, Coupling, and Conway

**Cluster: Applying the method to system shape**

Now the evaluation method meets the biggest structural decisions. Monolith vs modular monolith vs microservices is not primarily a technology choice — it is a coupling and team-topology choice. Where you draw service boundaries determines transaction boundaries, failure domains, deployment independence, and organizational cognitive load. Conway's Law is not a suggestion: your architecture will reflect your communication structure whether you plan it or not, so you might as well plan it. Synchronous request/response creates temporal coupling; asynchronous queues and events decouple availability but introduce delivery guarantees and ordering complexity. API style (REST, gRPC, GraphQL) is a coupling decision: gRPC tightens contracts, GraphQL loosens them for clients, REST sits between. Each of these has a ship-faster cut (start in a modular monolith, extract later) and a hardened distributed version.

**Handle:** Produce a service-boundary proposal for a sample domain (3–5 services). Justify each boundary from team topology and coupling analysis. Specify sync vs async per interaction type and name the API style with a reason. Provide a ship-faster cut (modular monolith, same codebase, separated modules) alongside the hardened distributed version, and state the trigger that graduates from one to the other.

---

## Rung 8 — [Advanced] Data, Consistency, and Delivery Guarantees

**Cluster: The hardest-to-reverse layer**

The data model is the most expensive one-way door in most systems. Storage technology (relational, document, column-family, graph, time-series, search index) is hard to swap after data accumulates. The consistency model — strong, read-your-writes, monotonic read, eventual — is a contract with the application layer; loosening it later is often easier than tightening it. CAP theorem is the academic framing; PACELC is the operational reality: even when partitions are absent, there is a latency-consistency tradeoff. Partitioning and sharding affect not just scale but query patterns, hot-spot risk, and the cost of resharding. Caching is a consistency decision as much as a performance one: every cache has an invalidation strategy, and that strategy has failure modes. Idempotency and delivery guarantees (at-most-once, at-least-once, effectively-exactly-once via outbox pattern and dedup keys) protect correctness across retries and failures.

**Handle:** Design the data and consistency plan for a specific feature. Choose a storage technology and justify it. Specify the consistency model per data class (e.g., user profile vs event log vs inventory count). Choose a partition/shard key and explicitly name its hot-spot risk and resharding cost. Propose a cache and its invalidation strategy. Define an idempotency scheme for the feature's critical write. Each element gets a ship-faster cut and a hardened version.

---

## Rung 9 — [Expert] Build vs Buy, Tenancy, and Safe Migration

**Cluster: The decisions that are mostly business and operations**

Build vs buy is an architecture decision that masquerades as a procurement decision. The real variables are total cost of ownership over the expected horizon (not just licensing vs engineering time), vendor lock-in and the cost of exit, and whether the capability is a differentiator (worth owning) or undifferentiated heavy lifting (worth buying). The right answer is sometimes "neither — don't do this feature yet." Multi-tenancy models — pool (shared infrastructure, logical isolation), silo (per-tenant infrastructure), and bridge (shared compute, isolated storage) — trade isolation, blast radius, and cost against each other in ways that are extremely expensive to change after customers are on board. Safe migration is the skill of changing your mind about a data model or service boundary without downtime or data loss: expand-contract (parallel-change) migrations, dual writes during transition, backfill jobs, shadow reads, and feature-flagged cutovers with rollback paths.

**Handle:** Write a build-vs-buy memo for a concrete capability (e.g., search, auth, payments, notifications). Include a TCO estimate over a 3-year horizon, a lock-in and exit-cost analysis, and a recommendation with explicit assumptions. Then write an expand-contract migration plan for one schema or service-boundary change: step-by-step, with the old path and new path running simultaneously, a backfill strategy, and a rollback step at each stage.

---

## Rung 10 — [Master] Making and Defending the Whole Case

**Cluster: Synthesis at architect level**

The final rung is not a new technique — it is the ability to compose everything below into one coherent design without local optima that fight each other. Individual decisions that each look correct can combine into a system that is collectively fragile, expensive, or unmaintainable. Sequencing matters: decisions with more dependencies and less reversibility must be made first; decisions that are cheap to revisit can wait. The evolutionary architecture mindset replaces prediction with fitness functions — measurable properties the system must maintain as it changes — and designs for change rather than designing for a forecasted steady state. Stakeholder dynamics are real: dissent that surfaces late is more expensive than dissent that surfaces during design review, so psychological safety in the room is an architecture input. Knowing when *good enough is right* — resisting the urge to reach for the hardened version when the two-way-door cut serves the moment — is a senior judgment call, not a shortcut.

**Handle:** Produce an end-to-end architecture decision dossier for a non-trivial system of your choosing. It should contain: a weighted criteria sheet (Rung 3), the major decisions each as a mini-ADR with its dial position (Rungs 5–9), an explicit statement of how the decisions cohere (where they support each other, where they create tension), a reversibility-ordered roadmap (which decisions lock in first and why), the explicitly accepted risks and tracked debt, and a concise written defense — 3–5 paragraphs — that you could present in a design review to skeptical peers and executives.
