# Backend Architecture Tradeoffs — Evaluating Before You Commit

Backend architecture is not a search for the "best" design — it's a discipline of naming what you're trading and matching that trade to your actual situation: your load, your team, your budget, your deadline, your risk tolerance. This lesson takes you from the first mental move ("it depends — on what?") up to composing an entire defensible architecture you could present to skeptical engineers and executives. By the end you'll be able to: recognize the ~10 decisions that recur in nearly every backend system; extract real criteria instead of vibes; run a rigorous head-to-head comparison; calibrate how much analysis a decision deserves by how reversible it is; consciously dial between shipping fast and hardening for production; draw service boundaries that match your team's shape; choose consistency and delivery guarantees per data class; navigate build-vs-buy, tenancy, and safe migration; and finally, compose all of it into one coherent, defensible case.

The ten levels build on each other. Levels 1–2 give you the mental move and the map of the terrain. Levels 3–5 give you the evaluation method itself (criteria → comparison → reversibility-calibrated record). Level 6 adds the conscious dial between cutting scope and hardening. Levels 7–9 apply everything to the three hardest domains — system structure, data, and business/ops decisions (build-vs-buy, tenancy, migration). Level 10 is synthesis: composing everything into a single coherent, defensible design.

**How to use this lesson**: Read it top to bottom once to get the whole arc, then come back to individual levels when you're facing a live decision — each level tells you exactly what to produce (a "Handle" — a concrete artifact) to prove you can actually do the thinking, not just recognize the vocabulary. Ask me to go deeper on any level, walk through a worked example again, or quiz you Socratically on the pitfalls — that's what the rest of this conversation is for.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Understand every architecture choice is a tradeoff, not a ranking. Separate requirements from constraints, functional from non-functional, preference from decision. |
| 2 | Beginner | Recognize the ~10 recurring decisions on every backend, name what's really being chosen, and spot the smell that signals each is live. |
| 3 | Novice | Interview stakeholders and turn fuzzy goals into measurable, weighted criteria — hard constraints vs. soft preferences, plus explicit non-goals. |
| 4 | Novice | Run a structured decision matrix: 3+ real options scored against weighted criteria, confidence-flagged, ending in a provisional pick and a spike. |
| 5 | Intermediate | Classify decisions as one-way or two-way doors, size the blast radius, and write a durable Architecture Decision Record (ADR) with trigger conditions. |
| 6 | Intermediate | Consciously set the dial between ship-fast and harden-now; track deliberate technical debt as a loan with a trigger, not a hidden default. |
| 7 | Advanced | Apply the method to system shape: monolith vs. modular monolith vs. microservices, sync vs. async, API style, and Conway's Law — with a fast cut and hardened version for each seam. |
| 8 | Advanced | Design the data layer: storage choice, per-data-class consistency model, partitioning/sharding, caching + invalidation, and idempotency/delivery guarantees. |
| 9 | Expert | Evaluate build vs. buy with real TCO and lock-in analysis; choose a multi-tenancy model; execute safe, reversible migrations via expand-contract. |
| 10 | Master | Compose every decision into one coherent, evolvable architecture; sequence by reversibility; write the fitness functions and the defense you'd give a skeptical room. |

---

## Level 1 — There Is No Best, Only Fit

**Capability**: You understand every architecture choice is a tradeoff — not a ranking. You can explain that "it depends" is only useful once you name what it depends *on*. You separate functional requirements (what the system must do) from non-functional ones (the -ilities), and a preference from a defensible decision.

**Concepts in this cluster**: architecture tradeoff, functional vs. non-functional requirements (the -ilities: scalability, availability, reliability, maintainability, operability, security, performance, testability, cost), constraint vs. requirement, preference vs. decision, the five drivers (load, team, money, deadline, risk tolerance).

**Teaching**

Every architectural choice is a purchase — you hand over something of value to get something else. "Should we add a cache?" isn't a question with a correct answer; it's a question about your specific situation. "It depends" is not a dodge — it's the correct answer, incomplete until you finish the sentence: it depends on load, team size, budget, operational maturity, deadline, and risk tolerance.

Split what you're optimizing for into two categories. **Functional requirements** describe behavior — "a user can submit an order" — and are testable pass/fail. **Non-functional requirements** (the "-ilities") describe *how well* the system behaves: scalability (handles more load), availability (up when needed), reliability (correct results consistently), maintainability (a new engineer can change it), operability (on-call can debug it at 2am), security, performance, testability, cost. Most bad architecture decisions are bad requirements in disguise — an engineer adds Kafka not because the system needs async delivery but because Kafka is interesting, and no explicit non-functional requirement ever justified the complexity.

**Constraints** are different from requirements: a requirement says "we want high availability"; a constraint says "we have one engineer, no on-call rotation, $500/month." Constraints narrow the solution space before you compare anything — they're binary, not something you optimize toward.

The sharpest habit to build is asking: is this a **preference** or a **decision**? A preference ("I like Redis") is not tied to the situation. A decision ("we need sub-5ms reads at 50k RPS and our DB can't do it") is checkable against stated criteria. Preferences masquerading as decisions are everywhere, including in yourself.

The five factors that most often tip the scale: **load** (volume and pattern — bursty vs. steady, read- vs. write-heavy, not just peak), **team** (a two-person team cannot operate a Kubernetes cluster, and most "best practice" advice online assumes a bigger, more specialized team than yours), **money** (build cost and run cost — a technically superior option that costs 3x more isn't superior for an 18-month-runway startup), **deadline** (which cuts are safe to defer vs. which create one-way doors — Level 6 formalizes this), and **risk tolerance** (a hobbyist project and a healthcare system absorb very different failure modes).

The workflow: (1) name the choice as a concrete fork, not a fuzzy category; (2) fill the BUYS column with concrete, mechanism-level entries (not "better performance" but "lower read latency on user profiles because cache hits are sub-millisecond vs. 8-12ms from Postgres"); (3) fill the COSTS column just as concretely (not "complexity" but "a new operational dependency we provision, monitor, and wake up for at 2am"); (4) name the conditions under which each side wins — this is what turns "it depends" from a shrug into a guide; (5) check those conditions against your actual situation. The winner isn't "the best" — it's the better fit.

Watch for: stopping at "it depends" without naming the "on what"; filling BUYS generously and COSTS meagerly for your preferred option (fix: write COSTS first, get a second opinion from someone with a different preference); generic entries that sound credible but carry no information ("complexity" isn't a cost — "a new failure mode where cache and database diverge, producing intermittent wrong data that's hard to reproduce" is); treating constraints as if they were requirements you could optimize; and anchoring on whatever architecture you read about most recently.

**Prove it**: Take one familiar backend choice ("should we add a cache?") and write a half-page tradeoff note: BUYS column, COSTS column, and the specific conditions under which each side dominates. No recommendation yet — just the two columns and the conditions.

---

## Level 2 — The Map of Recurring Decisions

**Capability**: You can name and plainly explain the decisions that come up on nearly every backend, state in plain English what's actually being chosen, and name the one symptom that signals each is live on the table right now.

**Concepts in this cluster**: the ten recurring forks — monolith vs. service decomposition, sync vs. async communication, SQL vs. NoSQL, strong vs. eventual consistency, cache or not, REST vs. gRPC vs. GraphQL, single- vs. multi-tenant, build vs. buy, stateless vs. stateful services, vertical vs. horizontal scaling — plus the underlying structure (a scarce resource, two strategies trading against it, a context that decides which trade is acceptable) and the idea of a "default you get if you don't decide."

**Teaching**

Every recurring decision has the same shape: a scarce resource (latency, developer time, operational complexity, money, consistency, deployment independence), two strategies that trade against each other across it, and a context that determines which trade is acceptable. Naming the resource converts "it depends" into "it depends on how much deployment independence we need relative to how much operational complexity we can absorb."

**1. Monolith vs. service decomposition** — really about who can deploy what without coordinating with whom. Monolith: everything ships together, deployment coupling becomes organizational coupling. Decomposed: independent deploys, but now you pay for network calls, partial failure, distributed tracing. Smell: a "coordination tax" — a recurring release-freeze ritual. Default: monolith, which is fine until the coordination tax exceeds the operational cost of a seam.

**2. Sync vs. async communication** — whether the caller blocks. Sync chains couple availability (if B is slow, A is slow); async decouples in time but the caller no longer knows when — or whether — work completed. Smell: latency stacking up across chained sync calls, or a downstream failure taking down an operation the user didn't need to wait for. Default: synchronous HTTP.

**3. SQL vs. NoSQL** — not "old vs. new." Relational gives enforced schema, arbitrary joins, ACID transactions, decades of tooling — right when access patterns aren't fully known upfront. Document/NoSQL gives flexible schema and horizontal scale, at the cost of you doing the denormalization work and paying write amplification. Smell: a five-table join running slow, or a JSON blob awkwardly living in a TEXT column. Default: Postgres/MySQL, a good default for most cases.

**4. Strong vs. eventual consistency** — whether every reader sees the latest write immediately. Strong consistency requires coordination (leader, quorum, 2PC) — the price of correctness for bank balances, inventory counts. Eventual buys throughput and availability for data that tolerates staleness (view counts, like counts). The mistake is applying one model globally — never apply consistency to "the system," always to a specific datum. Smell: two users modifying the same record concurrently, or adding read replicas to a hot table. Default: whatever your DB gives you on a single node — which quietly becomes eventual the moment you add a read replica.

**5. Cache or not** — trading memory and invalidation complexity for latency and reduced origin load. The real question isn't "cache or not" but "cache what, at which layer, with what TTL, and how does invalidation work?" Phil Karlton's quip about cache invalidation being one of the two hard problems in CS is funny because it's true — a cache that invalidates wrong is faster and *wrong*. Smell: the same expensive query at the top of the slow-query log repeatedly. Default: no cache, correct until repetition makes it expensive.

**6. REST vs. gRPC vs. GraphQL** — a contract format and transport decision that determines who controls the contract and how versioning works. REST: universal, no enforced schema by default, easy over/under-fetching. gRPC: schema enforced at compile time via `.proto`, fast binary serialization, streaming — but browsers can't speak it directly. GraphQL: client specifies exact shape needed, eliminating over/under-fetching, at the cost of harder caching and N+1 query risk. Smell: a mobile app making five round-trips to assemble one screen (GraphQL), or JSON serialization showing up in an internal-service profiler (gRPC). Default: REST over JSON.

**7. Single- vs. multi-tenant** — whether each customer gets an isolated deployment or shares infrastructure with logical isolation (a `tenant_id` column). Single-tenant: total isolation, doesn't scale operationally past a handful of customers. Multi-tenant: efficient, but a bug in isolation logic is a catastrophic security failure, and a noisy neighbor degrades everyone. Smell: an enterprise prospect asking "how is our data isolated?" Default depends on origin story — B2C defaults multi-tenant, enterprise B2B defaults single-tenant.

**8. Build vs. buy** — whether to solve a problem with custom code or a managed/commercial service. The right question: "is this a core differentiator, or infrastructure?" Authentication, PDF generation, email delivery are rarely differentiators — buy them. The mistake is counting only the build cost and forgetting the ongoing operational tax that "build" installs. Smell: someone proposing to build a "simple version" of something with mature existing solutions. Default: engineers default to building, because building is what engineers enjoy — buying requires someone to push back.

**9. Stateless vs. stateful services** — whether an instance holds per-request state in memory. Stateless scales horizontally without coordination — any instance can serve any request. Stateful (WebSockets, live match state, collaborative editing) binds a client to an instance. Advice: push state external wherever possible; reserve stateful for genuine low-latency in-memory needs. Smell: a real-time feature where the server needs to "remember" something between messages. Default: stateless for most HTTP services.

**10. Vertical vs. horizontal scaling** — bigger machine vs. more machines. Vertical is operationally simple but has a finite, nonlinearly-priced ceiling. Horizontal has no fixed ceiling but requires the app to be architected for it (stateless, sharded). Closely tied to #9 — stateless services are the forcing function that makes horizontal scaling tractable. Smell: a single instance pegged at CPU/memory saturation during peak. Default: vertical initially.

Pitfalls: treating these ten as independent when they couple tightly (microservices forces the sync/async question and the API-style question; horizontal scaling pushes you toward stateless); trying to decide all ten upfront on a greenfield project (most can be deferred safely — Level 5 gives you the triage); trusting a smell as proof rather than a heuristic (rule out simpler explanations like a missing index first); assuming "buy" is automatically cheaper (compute real TCO for both); and applying one consistency model everywhere instead of per datum.

**Prove it**: Produce a one-line-per-decision cheat sheet for the ten recurring decisions: decision name, the plain-English question it answers, and the smell that signals it's live right now rather than theoretical.

---

## Level 3 — Surfacing the Real Criteria

**Capability**: You can interview a stakeholder or read a brief and extract *actual* criteria instead of vibes — turning "it needs to be fast" into a latency budget, distinguishing hard constraints from soft preferences, and stating explicit non-goals.

**Concepts in this cluster**: functional requirement vs. quality attribute, hard constraint vs. weighted preference, threshold, non-goal, phantom requirement (cargo-culting, resume-driven development, premature scale anxiety), stakeholder map, criteria sheet.

**Teaching**

Architecture decisions almost never hinge on functional requirements — any reasonable architecture can implement most behaviors. They hinge on **quality attributes**, because a quality attribute rules out whole families of approaches at once. "Latency under 50ms at p99" eliminates any path requiring a synchronous round-trip to a geographically distant database.

Not all criteria are equal. A **hard constraint** is binary — if a solution fails it, it's disqualified no matter how well it scores elsewhere (GDPR data residency; a regulatory 24-hour opt-out propagation window). A **weighted preference** is a spectrum where more is better, scored and summed. Conflating the two is dangerous: treat a compliance requirement as a preference and you might pick an option that scores 9/10 overall but is legally disqualified.

A criterion without a **threshold** is not a criterion. "Low latency" is a direction; "p99 under 200ms at 5,000 RPS, measured at the load balancer" is testable. Adding thresholds forces two useful conversations: where did this number come from (user research? regulation? competitive benchmark?), and is it actually binding (if stakeholders shrug at 400ms too, it's a soft preference, not a hard line).

**Non-goals** are load-bearing, not an afterthought. "We are not optimizing for multi-region active-active availability in v1" is a real architectural decision that needs to be written down — it prevents scope creep and records a deliberate bet.

The most common failure isn't a missing criterion — it's a phantom one. Sources: **cargo-culting** ("Netflix uses Kafka, so we need Kafka"), **resume-driven development** (the engineer shapes criteria toward technology they're excited about), and **premature scale anxiety** ("we might have a million users someday" — designing for that when you have a hundred). The cure: for every criterion, ask "what breaks if we miss this, who is harmed, and by how much?" If you can't answer concretely, it's probably phantom.

The workflow: name the decision in one sentence (if it needs "and," you have two decisions); walk the stakeholder map (product, the team that builds it, the team that operates it, finance, security/compliance, downstream teams); interview, don't survey — ask "what would cause you to say this was wrong a year from now?" and write their exact words before translating to engineering language; sort what you heard into functional vs. quality; write a threshold for every quality attribute, replacing every direction word ("fast," "scalable," "reliable," "cheap," "maintainable") with a number; classify each as hard constraint or weighted preference with an honest weight; write at least two specific non-goals; get the sheet reviewed by an engineer and a non-engineer before you look at any options; and freeze the sheet — no adding criteria once evaluation starts.

Pitfalls: writing criteria after you've already decided (symptom: every threshold conveniently includes your preferred option — fix: write criteria before naming candidates); using direction words with no number attached; missing actual decision-makers (compliance/finance blocking a choice on a criterion nobody surfaced); giving every weighted preference the same weight (forces no differentiation — force at least one 5 and one 1); phantom criteria from scale anxiety (replace "must support 10M users" with a reversibility criterion: "must not make scaling catastrophically difficult if growth justifies it"); no non-goals, or vague ones that resolve no real argument; and treating the sheet as permanent rather than archiving it into the ADR (Level 5) and revisiting when circumstances change.

**Prove it**: Write a weighted criteria sheet for a real or sample decision — 5 to 8 named criteria, each marked hard constraint (with disqualifying threshold) or weighted preference (with numeric weight), plus at least one explicit non-goal. It should be specific enough that two engineers using it would score an option the same way.

---

## Level 4 — Comparing Options Against Criteria

**Capability**: You can run a structured comparison — generate at least three genuine options, score each against weighted criteria with every assumption labeled fact/estimate/guess, and know when to timebox a spike instead of researching forever.

**Concepts in this cluster**: decision matrix, anchor trap, confidence flag (H/M/L), spike, weighted total, provisional pick, hard-constraint elimination, row-by-row scoring, criteria freeze.

**Teaching**

The **anchor trap**: the first option you seriously consider becomes the default, and everything else gets evaluated as a deviation from it rather than as a genuine alternative. In backend architecture the anchor is almost always whatever someone already built or read about last week. The decision matrix doesn't stop that option from winning — it stops it from winning *by default*.

Two failure modes dominate informal comparison: **selective criteria application** (you unconsciously ask "but can it scale?" about the boring option and never about the exciting one — the matrix forces every option through every criterion), and **confidence conflation** (treating a measured fact the same as a guess). The **confidence flag** — H (measured/direct experience), M (strong indirect evidence), L (extrapolation/guess) — separates the two and points you at the experiments that matter.

A decision matrix has options as columns (at least three: "do nothing," the simplest possible thing, and something that maximizes your highest-weighted criterion — cap at five), weighted criteria as rows (from your frozen Level 3 sheet — never invent new criteria mid-scoring), and cells containing a score (1-5), a one-line justification, and a confidence flag. The **weighted total** — sum of score × weight per option — is not the decision; it's the structured opinion your current knowledge supports.

Wherever you wrote L, you've found a guess that could flip the outcome. Rank by impact (weight × potential swing); the single highest-impact low-confidence cell is your **spike** target — a small, timeboxed investigation (benchmark, PoC, expert conversation) that converts the guess into a fact. You don't spike everything, only the one thing that would most change the answer.

Timebox the whole exercise: 2-4 hours to draft a matrix, 1-2 days if a spike is genuinely needed. The **provisional pick** is explicitly provisional — "given what we know now, this scores best; here's the experiment that would change the answer."

Workflow: bring the frozen L3 criteria sheet; generate ≥3 options before scoring any of them; build the skeleton (options as columns, criteria as rows, weighted-total row at bottom); score row-by-row (one criterion across all options, not one option across all criteria — prevents anchoring one option's score to another's); compute weighted totals; find the highest-impact L cell and name the spike; write the provisional pick with caveats; hand the matrix to a skeptic and see if they'd change a score.

Pitfalls: building the matrix around a decision you've already made (weights conveniently match the preferred option's strengths — fix: generate options before looking at weights, have an outsider pick the winner blind); omitting "do nothing" (always include the current state as an explicit scored option); inventing criteria mid-scoring to defend a score you don't like; treating all L cells as equally risky (compute weight × swing — only the top one or two matter before committing); analysis paralysis (the timebox isn't optional — if you can't reach a provisional pick in budget, you're avoiding a decision, not researching it); scoring column-by-column (anchors every score to the first one written); and running the hard-constraint check *after* computing totals instead of as a pre-filter (an option that fails a must-have is not a candidate no matter its weighted score).

**Prove it**: Build a decision matrix — options as columns, weighted criteria from Level 3 as rows, each cell scored with a one-line justification and confidence flag, weighted totals summed to a provisional pick, plus the single spike that would most change the answer and what you'd do given each result.

---

## Level 5 — One-Way Doors, Blast Radius, and the Decision Record

**Capability**: You classify any decision as a two-way door (cheap to reverse) or one-way door (expensive to reverse) and apply proportional rigor. You estimate blast radius, reason about second-order effects, and write ADRs that a colleague can actually use.

**Concepts in this cluster**: two-way door, one-way door, blast radius (scope, depth, speed of propagation), foreclosed options/second-order effects, cost of delay vs. cost of being wrong, Architecture Decision Record (title/context/decision/consequences/status plus door type/blast radius/trigger conditions), trigger conditions, rigor budget.

**Teaching**

A **two-way door**: rollback cost is low (hours to days), blast radius is contained (one service/team/store), no external contracts depend on it. Examples: a logging library, an internal module structure. A **one-way door**: reversal is expensive enough to affect the team's trajectory — high rollback cost, wide blast radius, external parties coupled to the outcome (client SDKs, documented APIs, a published event schema six teams consume). This is a spectrum, but polarizing it is a useful forcing function: classifying is really asking "if I'm wrong, what does fixing it cost?"

**Blast radius** has three dimensions: **scope** (how many systems/teams/customers are affected), **depth** (how deeply embedded the choice becomes — a feature flag is shallow, a denormalized model baked into 40 queries across 8 services is deep), and **speed of propagation** (how fast a wrong call becomes load-bearing). Wider blast radius demands more certainty before committing.

The most underestimated dimension of a one-way door isn't reversal cost — it's what the choice **forecloses**. Choosing a relational primary store forecloses trivial horizontal write sharding; you may not feel this for years, until you hit 50,000 writes/sec and are living in the consequence. Ask, for every one-way door: "what can we no longer do easily once we walk through this?"

Every decision carries a temporal pressure too: **cost of delay** (value lost per week not deciding) versus **cost of being wrong** (cost if you decide now and it's wrong). For two-way doors, cost of delay usually dominates — decide fast. For one-way doors, cost of being wrong can be catastrophic relative to a short delay — invest in analysis, spike, consult stakeholders. This asymmetry is why senior engineers look "slow" on certain calls — they feel the asymmetry, where a junior engineer just sees paralysis.

The **ADR** (Michael Nygard's format, 2011) has five core sections — Title, Context, Decision, Consequences, Status — plus three fields this curriculum adds as essential: **Door type** (with rationale), **Blast radius** (scope/depth/propagation/foreclosed options), and **trigger conditions** — specific, observable events that would force the decision to be reopened. "If write throughput exceeds 20,000/sec for 72 hours" is a trigger; "if scale increases significantly" is not — no monitoring system could ever evaluate it. The trigger-conditions field is what separates a live document from a tombstone.

Workflow: name the decision precisely ("we are deciding whether to X in order to Y"); classify the door (estimate reversal cost in engineering-weeks — under 2 weeks scoped to one team is two-way; over 8 weeks with coordinated cutover or external coupling is one-way); set the analysis budget proportionally (half a day for two-way, days-to-a-week plus a spike for one-way); map blast radius for the top 2-3 options; weigh cost of delay against cost of being wrong; draft the ADR leaving no section blank; review trigger conditions by asking "what would have to be true in six months for us to regret this?"; circulate for review (one-way doors get 48 hours of comment, two-way doors get FYI only); file it where future engineers will actually find it, co-located with the code it governs.

Pitfalls: classifying everything as one-way (paralysis dressed as rigor — force the engineering-weeks estimate); classifying a genuinely one-way decision as two-way because reversal seems tractable in isolation ("we can always migrate later" said about a schema with live customer data and six dependent teams — do the blast-radius analysis, don't just ask "can we undo this?" in a vacuum); writing ADRs no one reads (co-locate with code, actually monitor the trigger conditions); ADRs with only positive consequences (a sales pitch, not analysis — name at least two genuine negatives); vague adjective-form triggers; treating ADR review as a vote (distinguish stakeholder input, which catches blind spots, from stakeholder veto — the author is accountable); and skipping the ADR because "everyone in the room knows why" (the ADR is for the engineer who joins in 18 months, not the people currently in the room).

**Prove it**: Author a complete ADR for a decision from earlier levels. Classify it explicitly as one-way or two-way with justification, state the blast radius if wrong, and list 2-3 specific, observable trigger conditions that would reopen it.

---

## Level 6 — The Dial: Cut to Ship vs. Harden With Time

**Capability**: You consciously set the dial between cutting scope to ship and hardening for production, and can defend the setting. You distinguish deliberate technical debt (a tracked loan) from accidental debt (silent, forgotten, and expensive when it detonates).

**Concepts in this cluster**: dial position, fast cut, hardened version, deliberate vs. accidental technical debt, the reversibility test applied to deferral, the five hardening dimensions (resilience, scale, security, observability, operability), debt register, trigger, flag day.

**Teaching**

Every decision sits on a fader between the thinnest functionally-correct version and the version that handles production load, adversarial traffic, partial failure, and a 3am pager. The mistake isn't cutting corners — it's cutting them *without noticing*, discovering the fader position only when the cut corner collapses months later. The scaffolding analogy: scaffolding is not a mistake, it's deliberate temporary structure — labeled clearly, with a defined condition for when it comes down. Refusing scaffolding entirely (over-hardening a feature that might die in beta) is the mirror failure.

**Accidental debt** is a fast cut nobody wrote down — a year later it's load-bearing, the original context is gone, and replacing it is a major project because the cheap window closed unnoticed. **Deliberate technical debt** is a loan with documented terms: the principal (what you didn't build), the interest (the ongoing risk), and the trigger (the condition forcing paydown). The **debt register** is the mechanism that converts accidental into deliberate — writing the entry is the act of borrowing with awareness, not bureaucracy.

The **reversibility test**, applied to deferral: if I take the fast cut now, can I swap in the hardened version later without a flag day? High reversibility (hidden behind a stable interface, like `get(key)`/`set(key, value, ttl)` for a cache) → cut freely. Low reversibility (wire protocol, on-disk format, public API shape, a schema with millions of rows) → harden earlier, because the fast cut may bake in a constraint the hardened version has to break.

The five **hardening dimensions**, useful because "harden" means different things to different people: **resilience** (retries, circuit breakers, bulkheads, graceful degradation), **scale** (throughput, connection limits, back-pressure), **security** (auth, input validation, secret rotation), **observability** (structured logs, metrics, traces, alerting), **operability** (deploy safety, migration tooling, runbooks). You don't harden all five equally for every decision — a private-beta feature needs security hardened early but can defer resilience; a background job processor needs resilience and operability early but can defer scale.

The dial position is a function of concrete constraints, not preference: time-to-market/competitive window, headcount and expertise (a two-person team cannot run Kafka, sharded Postgres, and a service mesh simultaneously), blast radius (an experimental admin tool vs. a payment pipeline), data longevity (schema and migration tooling compound in value; a rate-limiter can wait), and existing system maturity.

Workflow: name the decision precisely; **write the hardened version first** — this is the only way to know what a cut actually defers (skip this and you'll miss whole categories, usually observability and operability); apply the reversibility test to each component, sorting into safe-to-defer vs. risky-to-defer; write the fast cut, naming exactly what's omitted and the constraint accepted; write a debt register entry per deferred item (`Principal / Interest / Trigger / Paydown cost / Owner` — the trigger must be measurable, not "when it becomes a problem"); write a one-paragraph dial-position defense naming the constraints, what you're accepting, and the revisit condition.

Pitfalls: writing the fast cut first (you won't know what you're deferring — always write hardened first, even if it costs 20 minutes you feel you don't have); vague triggers ("when we need to" guarantees the debt is never paid — every trigger must be a specific, measurable event); treating reversibility as binary rather than something that compounds — "we can always refactor later" ages badly as data and dependents accumulate, so ask "in 18 months with 10x data, how hard is the swap?"; writing a debt register nobody reads (it needs a home someone actually looks at, and a named owner — default to tech lead if unassigned); using "we had to move fast" as a defense with no named constraint (a real defense states the timeline, headcount, and what you'd have built differently with one more resource); hardening everything equally (waste disguised as rigor — calibrate to blast radius and data longevity); and omitting operability, the dimension most often cut and the one that causes the most pain later.

**Prove it**: For one decision, write paired specs — a ship-faster cut and a hardened version — a tracked-debt register entry (what's deferred, the risk, the measurable trigger), and a one-paragraph defense of which dial position you'd choose right now given a stated deadline, headcount, and risk tolerance.

---

## Level 7 — Structure, Coupling, and Conway

**Capability**: You evaluate system-shape decisions end-to-end — monolith vs. modular monolith vs. microservices, service seams, sync vs. async, API style — and use Conway's Law prescriptively rather than being surprised by it. You price the operational tax of distribution honestly.

**Concepts in this cluster**: cohesion, coupling, the four structural options (monolith, modular monolith, microservices, distributed monolith), transactional boundaries and sagas/compensating transactions, sync vs. async interaction choice, REST/gRPC/GraphQL as coupling decisions, Conway's Law, Inverse Conway Maneuver, Team Topologies (stream-aligned, platform, enabling, complicated-subsystem), operational tax of distribution.

**Teaching**

**Cohesion** (how strongly things *inside* a module belong together) and **coupling** (how strongly a module depends on another's internals) run in opposite directions. The structural goal is always high cohesion within a boundary, low coupling across boundaries.

The four stops on the structural spectrum: the **monolith** (one artifact, in-process calls, shared DB — fast to build, dangerous without discipline); the **modular monolith** (one artifact, but modules have enforced public APIs and own their data slice — most of the organizational clarity of microservices with almost none of the operational cost, and frequently the right starting point); **microservices** (independently deployed, own databases, network calls — buys independent deployability and isolated failure domains, but bills you immediately for service discovery, tracing, retries, network auth, deploy coordination); and the **distributed monolith** — the worst-of-both-worlds failure where services are deployed separately but remain tightly coupled (shared database, coordinated deploys, synchronous call chains) — the failure mode to avoid above all.

**Transactional boundaries**: inside one process/DB, wrapping operations in a transaction gets you atomicity for free. Across service boundaries, you don't — a failed payment after inventory is reserved needs a **saga** (a sequence of local transactions, each with a **compensating transaction** to undo it) rather than a distributed transaction. Rule of thumb: if two operations must succeed or fail together, they belong inside the same transactional boundary — almost always the same service or database. If you're drawing a boundary and the answer to "what breaks if this is only eventually consistent?" is "a core business invariant," the boundary is in the wrong place.

**Sync vs. async** encodes assumptions about time and coupling, not just implementation style. Sync is right when the caller genuinely cannot proceed without the response, the latency budget is tight, or the failure must surface immediately. Async is right when the caller can proceed without waiting, you want to decouple deployment/availability across a bounded context, or you need buffering against spikes. The risk of async: failure becomes invisible unless you build observability (queue depth alerts, dead-letter queues, processing-lag monitoring) from day one.

**API style is a coupling decision**, not a syntax preference. REST is contract-light (loose coupling, wide tooling, but no enforced schema without OpenAPI) — right for external APIs with diverse, uncontrolled clients. gRPC is contract-heavy by design (the `.proto` file *is* the contract; schema drift is impossible, but changing it requires coordinated regeneration) — right for internal, performance-sensitive service-to-service calls. GraphQL moves query complexity to the client to solve over/under-fetching — right at a BFF (backend-for-frontend) layer aggregating multiple sources, not as a wholesale internal-API replacement.

**Conway's Law**: your system's architecture will mirror your organization's communication structure whether you plan it or not. Fight it and you lose — three teams sharing one service will produce three competing design philosophies and a bottleneck; two services owned by one team will drift toward coupling because informal communication makes cross-service shortcuts feel free. The **Inverse Conway Maneuver**: design the team structure you want first, and let architecture follow — form the team boundary, and the API contract will get enforced because the communication across it becomes formal. **Team Topologies** names four team types (stream-aligned, platform, enabling, complicated-subsystem) with different interaction modes; the architecture implication is to ask not just "is this a cohesive domain?" but "can one team own this completely — data, deploy, on-call?"

The **operational tax of distribution** is real and often underpriced: service discovery, distributed tracing (a request touching five services produces five log streams needing correlation IDs and a trace aggregator), retry/timeout/circuit-breaker logic, service-to-service authentication (mTLS, service accounts), schema versioning for async messages (Avro + Schema Registry), and deployment coordination across N artifacts instead of one. This is a minimum of several engineer-months of platform work before microservices is production-ready — which is exactly why starting as a modular monolith defers the tax until the seams are proven and the team is ready to own them.

Workflow: map the domain into candidate bounded contexts named with business verbs, not technical nouns; for each candidate boundary ask the transactional question (what must be atomic?) to see whether it can actually be split; check each boundary against team topology (can one team own the DB, contract, deploy, and on-call?); for each cross-boundary interaction choose sync or async explicitly; choose API style per interaction (external/diverse clients → REST; internal performance-sensitive → gRPC; BFF aggregation → GraphQL); run the ship-vs-harden dial on each seam (fast cut = modular monolith with enforced code boundaries; hardened = separate deployable, own DB, async via queue — with an explicit upgrade trigger); write every deferred extraction into the debt log as a tracked loan.

Pitfalls: drawing boundaries around technical layers ("the database service," "the cache layer") instead of business capabilities — every context should be explainable in one sentence to a non-technical stakeholder; making every boundary a microservice on day one before the operational bill has been budgeted; splitting services before splitting teams (one team owning two services will let them drift toward coupling through informal shortcuts); choosing sync everywhere because it feels simpler (availability compounds multiplicatively across a synchronous chain — five services at 99.9% each yields ~99.5% overall, without anyone intending it); choosing async everywhere because it feels modern (eventual consistency is a contract that must be monitored, not a free pass — a silently-down consumer on a payment step is a real incident); treating API style as taste rather than a coupling decision (version and contract-test whatever you choose); and ignoring the distributed-monolith tell — separately deployed services that still share a database or require coordinated deploys.

**Prove it**: Produce a service-boundary proposal for a sample domain (3-5 services). Justify each boundary from team topology and coupling analysis, specify sync vs. async per interaction with reasons, name the API style with a reason, and provide a fast cut (modular monolith) alongside the hardened distributed version with the trigger that graduates one to the other.

---

## Level 8 — Data, Consistency, and Delivery Guarantees

**Capability**: You reason fluently about the hardest-to-reverse layer. You choose storage and consistency per data class on the merits, design partition keys with hot-spot and re-shard risk in view, choose caching strategies knowing their invalidation problem, and design idempotency for at-least-once delivery.

**Concepts in this cluster**: CAP theorem and PACELC, the consistency-model ladder (eventual, read-your-writes, monotonic, causal, linearizability/serializability), SQL/NoSQL/polyglot persistence as an access-pattern decision, partitioning/sharding/replication and hot partitions, the four caching patterns (cache-aside, write-through, write-behind, read-through) and the invalidation problem, cache stampede, delivery semantics (at-most-once, at-least-once, exactly-once), idempotency keys, and the transactional outbox pattern.

**Teaching**

Data is the plumbing behind the walls: you can repaint (swap a library), even knock down light partitions (refactor a module), but re-routing the drain stack — resharding a live table your clients treat as strongly consistent — is a multi-quarter project with real risk of data loss. This is why the reversibility audit (Level 5) and the ship-vs-harden dial (Level 6) apply here with maximum seriousness.

**CAP theorem**: during a network partition, choose Consistency or Availability. **PACELC** is the more honest everyday framing: *else* (no partition), there is still a Latency/Consistency tradeoff, because serving a strongly consistent read requires contacting a quorum of replicas — that coordination costs milliseconds every single query, partition or not. This is why strong consistency is never free, and why you classify data and pay the consistency tax only where correctness actually requires it.

The consistency ladder, weakest to strongest: **eventual** (replicas converge given no new writes — fine for caches, counters, feeds); **read-your-writes/session consistency** (the writer always sees their own write — fine for profile edits, settings); **monotonic reads** (never see data go backward in time); **causal consistency** (causally related writes are seen in order — relevant to comment threads, collaborative editing); **linearizability** (every read reflects the latest globally-committed write — financial balances, inventory, seat reservations); **serializability** (transactions behave as if run sequentially, slightly weaker in wall-clock ordering than linearizability). Never apply one tier to "the system" — classify per data class.

The "SQL vs. NoSQL" framing is dated; the real question is what access pattern the data has. **Relational** wins when access patterns aren't fully known upfront, correctness requires cross-entity transactions, and the team knows SQL — the cliff is joins at huge scale or single-leader write throughput beyond roughly 10k/sec. **Document stores** win when access patterns are known and stable (fetch the whole entity by ID) and you need horizontal write scale — the cliff is unanticipated ad-hoc queries. **Wide-column** (Cassandra) wins for write-heavy, massive-scale, partition-key-based access, with schema designed around queries, not entities — the cliff is anything that scans across partition keys. **Key-value** (Redis) wins for point reads/writes by a single key at microsecond latency — almost universally a caching layer. **Time-series** and **search** engines are purpose-built secondary stores, not primary-store replacements. **Polyglot persistence** — using several engines, each for the data class it fits — is normal; the cost is operational surface area and keeping stores in sync.

**Partitioning/sharding** splits data across nodes to scale write throughput and dataset size beyond one machine; **replication** copies data for fault tolerance and read scaling (and introduces leader/follower lag). A good shard key distributes writes evenly, appears in the dominant query patterns, and doesn't need to change. The pathological failure is a **hot-spot partition** — a celebrity's `user_id`, a `timestamp` prefix where all new writes hit "today," a low-cardinality `status` column. Fixes: random suffixing/bucketing for timestamps, application-level fan-out caching for celebrity reads, never shard on low-cardinality keys. **Re-sharding is expensive** — the shard key is a one-way door, choose it with the end state in mind, and set an explicit re-shard trigger in the ADR in advance rather than deciding under a live fire drill.

The four **caching patterns**: **cache-aside** (app checks cache, falls back to DB on miss, populates cache — most common, works for read-heavy infrequently-changing data); **write-through** (every write hits cache and DB synchronously — no invalidation problem, but cold-key writes pay cache latency for nothing); **write-behind** (write to cache, async flush to DB — very low latency, dangerous: a cache crash before flush loses writes, tolerable only for approximable data); **read-through** (cache is the sole interface, fetching from DB itself on miss). The **invalidation problem**: on a write, always *delete* the cache key rather than update it in place — updating risks a race where two concurrent writers leave the cache holding the stale value. **TTL** is the backstop, not a substitute for correct invalidation. **Cache stampede** (a popular key expires and hundreds of requests simultaneously regenerate it) is fixed with jittered/probabilistic early expiration or a regeneration lock.

**Delivery guarantees**: **at-most-once** (fire-and-forget, may lose messages — fine for metrics); **at-least-once** (retries until acked, may duplicate — the default and the baseline you should design for with every durable queue); **exactly-once** (marketing more often than reality — Kafka's guarantee holds only within Kafka's own boundary; the moment you write to an external DB or call an external API you're back to at-least-once). The practical answer to at-least-once is **idempotency**: a caller-generated **idempotency key**, checked and stored atomically alongside the operation's result (the same transaction or via outbox), with a sensible TTL (24 hours to 7 days). This is how Stripe's charge API avoids double-charging on a client retry.

The **transactional outbox pattern** solves "how do I atomically write business data and publish an event without a distributed transaction?" — write both the business row and a pending event row to an `outbox` table in the same local transaction; a separate poller or CDC process (e.g., Debezium) reads the outbox and publishes, marking rows processed. This guarantees the event is never silently lost, combined with consumer-side idempotency for end-to-end effectively-exactly-once behavior.

Workflow: enumerate data classes individually (a "user" and a "user_session" are different classes); for each, note write/read frequency and pattern, acceptable staleness, and the cost of a wrong read vs. a lost write; assign a consistency tier (Tier 1 strong — balances, inventory, reservations; Tier 2 session — profile edits; Tier 3 eventual — view counts, feeds); choose storage per class and write down *why*; design the partition key only for classes approaching single-node limits, checking hot-spot and re-shard risk explicitly — "not sharded yet, revisit at X GB or Y writes/sec" is a valid, honest answer; design the cache layer per Tier 2/3 class (key pattern, TTL, invalidation trigger, delete-not-update, stampede protection) — and generally don't cache Tier 1 data at the application layer without explicit coordination; design idempotency for every critical write (who generates the key, where it's stored atomically, TTL, whether it emits a downstream event via outbox); and set the ship-vs-harden dial explicitly per decision, as in Level 6.

Pitfalls: one consistency model for everything (classify per data class, always); updating the cache in place instead of deleting on write (the race-condition trap); choosing a partition key for today's queries instead of the dominant future ones; treating "exactly-once" as an architectural axiom rather than a system-boundary-scoped optimization on top of idempotent, at-least-once design; an outbox table with no TTL or archival plan (it fills the disk and, being in the same transaction, blocks business writes too); re-sharding as a fire drill instead of a pre-planned, triggered event; hot-spotting on a monotonically increasing key (auto-increment IDs or raw timestamps as shard keys — use UUIDs/ULIDs or bucket suffixes); and treating the schema as "provisional" when in production it behaves like the least reversible decision in the system.

**Prove it**: Design the data and consistency plan for a specific feature — storage choice with justification, consistency model per data class, a partition/shard key with hot-spot and reshard risk named, a cache and its invalidation strategy, and an idempotency scheme for the critical write. Each element gets a ship-faster cut and a hardened version.

---

## Level 9 — Build vs. Buy, Tenancy, and Safe Migration

**Capability**: You evaluate decisions that are mostly business and operations. You compute real total cost of ownership for build/buy, know when "don't build this at all" is correct, choose a tenancy model against isolation and compliance needs, and execute schema/service changes safely via expand-contract.

**Concepts in this cluster**: total cost of ownership (TCO — build, operational, opportunity, vendor, exit cost), undifferentiated heavy lifting, lock-in (API, data, operational), exit analysis, multi-tenancy models (pool, silo, bridge), expand-contract migration (parallel change), dual write, backfill, shadow read, feature-flagged cutover.

**Teaching**

Build vs. buy masquerades as a procurement question but is really an architecture decision. **TCO** has five components most teams undercount: **build cost** (chronically underestimated 2-4x once you count edge cases, runbooks, and the first two outages); **operational cost** (for homegrown infrastructure, typically 30-50% of build cost *per year*, forever); **opportunity cost** (what the team didn't build instead — almost always the decisive number and almost always left blank in the spreadsheet); **vendor cost** (priced for your growth — the $500/month line at seed becomes $8,000/month at Series B); and **exit cost** (the asymmetric risk that makes "just try it" expensive in hindsight).

**Undifferentiated heavy lifting** (Werner Vogels's phrase) is why the answer is almost always "buy" for infrastructure: if your moat is the matching algorithm or the pricing model, the message queue, email delivery, and auth layer give you zero strategic advantage from building them better than existing options — you only get the cost of building them wrong.

**Lock-in** has three flavors of different severity: **API lock-in** (code calls vendor APIs directly — moderate, bounded to integration code); **data lock-in** (proprietary format with no clean export — high exit cost); **operational lock-in** (team workflow and tooling optimized entirely around one vendor — often underestimated). An **exit analysis** asks concretely: "if we had to leave in 90 days, what would that actually take?" — written *before* the vendor demo, not after you're excited.

**Multi-tenancy** has three canonical models. **Pool** (shared DB, shared infra, `tenant_id`-column isolation): lowest cost, weakest isolation, maximum blast radius (one bad query or migration can touch every tenant) — right for early-stage/SMB products with a small team. **Silo** (dedicated DB and deployment per tenant): highest cost, strongest isolation, minimum blast radius — right for enterprise SaaS with compliance requirements (SOC 2, HIPAA, FedRAMP) or accounts willing to pay for dedication. **Bridge** (hybrid — small tenants pooled, large/enterprise tenants siloed, sometimes called "pod architecture"): most real systems land here, routing by tier; the decision is often made for you the moment a sales contract requires SOC 2 Type II.

Safe migration: the most dangerous migrations try to do everything atomically (rename the column, ship the new code, all at once), creating a window of incompatibility with no safe rollback. **Expand-contract** (parallel change) eliminates it in three phases. **Expand**: add the new thing without removing the old — new column, new endpoint, new table, alongside the existing one; the system stays backward compatible. **Migrate**: **dual-write** (every write goes to both old and new, sync for strong consistency or async for lower latency with a reconciliation job to catch drift), **backfill** (bring existing data forward, batched to avoid table locks), **shadow read** (read from new in the background, compare against old, log discrepancies, don't yet trust it), **feature-flagged cutover** (a runtime flag moves traffic 1% → 10% → 50% → 100%, watching a metric at each step, with instant rollback via the same flag — no deploy required). **Contract**: once old-path traffic is confirmed zero and the new path is trusted, delete the old thing — a separate deploy, and the one phase with **no rollback**, requiring explicit sign-off.

Workflow, Part A (build vs. buy): name the decision in one sentence; generate ≥3 options (build, buy, managed service, sometimes self-hosted open source); run 3-year TCO for each, including the honest opportunity-cost line; run the exit analysis (data export format, migration effort, retraining, rebuild cost, scored Low/Medium/High); score against the Level 3 criteria sheet; write a one-page memo with the recommendation and the explicit dissenting case (what would have to be true for the losing option to be right).

Workflow, Part B (migration): define start state and end state precisely before describing the journey; list every code path touching the old shape (reads, writes, background jobs, event consumers, external contracts); write the expand phase with an exact migration script and app change, verifying old and new code both work; write the migrate phase (dual-write location and sync/async mode, backfill script/batch size/runtime, shadow-read flag and acceptance threshold, cutover percentage ladder with a rollback-triggering metric); write the contract phase (what gets deleted, who signs off that old-path traffic is truly zero); write an explicit rollback procedure for each phase, noting phase 3 has none.

Pitfalls: leaving opportunity cost blank in the TCO spreadsheet (force the sentence: "if we build this, we don't build X" — then ask which your business would rather have); treating all lock-in as equivalent (score by type — API lock-in is usually weeks to fix, proprietary data lock-in can be years); skipping the exit analysis until you're already excited about a vendor (write it before the demo); pool tenancy with a missing `tenant_id` filter in one query — a data breach waiting to happen (push scoping into the ORM/query builder or Postgres row-level security so the safe path is the only path); entering the contract phase without confirming old-path traffic is actually zero (search the codebase, check API analytics, check batch jobs and external partners before dropping anything); async dual-writes with no reconciliation job (silent divergence you discover only when the new store's row count doesn't match); and feature flags that require a deploy to flip (that's a config variable, not a rollback lever — your rollback SLA is only as fast as your flag flip).

**Prove it**: Write a build-vs-buy memo for a concrete capability — a 3-year TCO estimate, a lock-in/exit-cost analysis, and a recommendation with explicit assumptions. Then write an expand-contract migration plan for one schema or service-boundary change: old and new paths running simultaneously, a backfill strategy, and a rollback step at every stage.

---

## Level 10 — Making and Defending the Whole Case

**Capability**: You compose many coupled decisions into one coherent architecture where the choices reinforce rather than fight each other. You sequence by reversibility and dependency, hold the evolutionary-architecture mindset, and can walk a skeptical room through the full design and hold it under pressure.

**Concepts in this cluster**: coherence map, decision dependency graph, reversibility-ordered roadmap (Tier 1 commit-now / Tier 2 checkpoint / Tier 3 defer), evolutionary architecture and fitness functions, tracked debt at the whole-system level, steelmanning dissent, architecture decision dossier.

**Teaching**

Individual decisions can each be locally correct and globally incoherent. Microservices for independent deployability (reasonable), a shared relational database for simplicity (reasonable in isolation), synchronous HTTP between services for low latency (reasonable in isolation) — combined, they produce a distributed monolith: you pay the operational cost of microservices without earning the independent-deployability benefit, because the shared schema and synchronous coupling defeat it. **Coherence** means decisions reinforce each other; achieving it requires explicitly mapping dependencies before finalizing any of them.

Some decisions constrain others structurally. You can't sensibly choose a partition key before choosing your consistency model. You can't sensibly choose deployment topology before drawing service boundaries. The typical **dependency graph**, roughly top to bottom: business constraints and criteria → core consistency model per data class → service boundary/coupling topology → data ownership and storage technology → deployment model and operational posture → build vs. buy per capability → API contracts and client protocols → observability, caching, and everything else. Decisions higher up are harder to undo and constrain more — make them first, carefully, and treat them as load-bearing walls; decisions lower down are more local and can wait for signal.

An **evolutionary architecture** responds to change at the rate the business requires without a full rewrite, via **fitness functions** — automated checks on architectural properties, not feature tests: "no service crosses more than one bounded-context boundary" (an import-graph lint), "checkout p99 stays under 400ms" (a CI load test), "no service directly reads another's database" (a network policy check). If you can't state the fitness functions for a design, you don't understand what you're trying to preserve.

Every architecture ships with debt; the only question is whether it's tracked (a named loan: "single-region until 10k DAU in a second region, then re-evaluate") or hidden (a bomb the team forgets was ever an assumption). Naming every significant assumption and deferral explicitly is not weakness — it's proof you understand the design well enough to know where it will break.

**Defending to dissent** fails two ways: caving to the loudest voice, or dismissing every objection. The fix is **steelmanning**: state the objection as strongly as possible, then either update the design or explain precisely why not, including the signal that would change your mind. Reviewers surfacing dissent are running the adversarial test before production does — treat them as allies, not obstacles.

Workflow, producing the dossier: write a situation brief (system, non-negotiable constraints, the primary stress the architecture must survive); extract and rank criteria per Level 3, precisely and weighted; map the decision dependency graph and reorder until dependencies flow one direction — that's your sequencing order; make each major decision as a mini-ADR in sequence (decision point, options considered, chosen option, dial position with justification per Level 6, reversibility per Level 5, dependencies on earlier/later decisions, and a fitness function); draw the **coherence map** — for each decision, which criterion it serves, which other decisions it reinforces, and any tensions it creates (a decision creating tension with three others is a candidate for revision); write the **reversibility-ordered roadmap** in three tiers — Tier 1 (commit now, hard to undo, load-bearing walls, with the confidence to commit stated explicitly), Tier 2 (commit now with a named checkpoint condition to revise), Tier 3 (explicitly deferred, with the signal that would trigger the decision); write the accepted-risks-and-debt register (assumption, consequence if violated, early signal, mitigation; for tracked debt: shortcut taken, repayment trigger, rough repayment cost); and write the defense narrative — two to three pages or a 10-15 minute talk covering the one to two properties the whole design optimizes for, the 3-4 most load-bearing decisions with rationale, the hardest tradeoff made and why, the biggest open risk and why it's accepted, and the fitness functions that would tell you the design is holding.

Pitfalls: presenting the diagram instead of the case (a diagram shows *what*, not *why* — stakeholders can only say "I don't like it" in response to a picture; build the narrative first, add the diagram as illustration); making decisions out of sequence (choosing deployment topology before consistency model is choosing a roof before the floor plan — draw the dependency graph first); hiding debt instead of tracking it ("we'll deal with that later," unwritten, is a bomb with no context for the team that inherits it — write every deferred item as a Tier 3 entry with a named trigger); local optima per decision (each looks great alone, together they fight — the coherence map's "creates tension with" column exists specifically to catch this, and you have to fill it honestly); over-specifying the deferred future (solving problems you don't have yet in excruciating, probably-wrong detail — "we defer X until trigger Y" is a complete answer); caving to the loudest voice in review (pre-write your steelmans before the meeting so the loudest voice doesn't win by default); and treating "defensible" as "finalized" (a defensible architecture states what would change its own decisions — even load-bearing walls can move if the building needs to change, so include trigger conditions on every Tier 1 decision too).

**Prove it**: Produce an end-to-end architecture decision dossier for a non-trivial system of your choosing: a weighted criteria sheet (Level 3), the major decisions each as a mini-ADR with dial position (Levels 5-9), an explicit statement of how the decisions cohere (where they support each other, where they create tension), a reversibility-ordered roadmap, the explicitly accepted risks and tracked debt, and a concise 3-5 paragraph written defense you could present in a design review to skeptical peers and executives.

---

## Glossary

**ADR (Architecture Decision Record)** — A short, structured document capturing a single architectural decision: context, options considered, decision made, consequences, status, plus (in this curriculum) door type, blast radius, and trigger conditions. The team's durable memory of *why*, not just *what*.

**At-least-once delivery** — A messaging guarantee ensuring every message is delivered at least once, possibly more than once. The default for durable queues; requires idempotent consumers.

**At-most-once delivery** — A guarantee where a message may be lost but never delivered more than once.

**Exactly-once delivery** — A guarantee of exactly one delivery, extremely hard to achieve across system boundaries; usually approximated with at-least-once plus idempotency.

**Asynchronous messaging** — Sender emits and continues without waiting; receiver processes independently, decoupling the two in time.

**Availability** — In CAP terms, every request to a non-failing node gets a response, even during a partition.

**Backfill** — A one-time job populating a new column/table/store with historical data, run alongside live traffic.

**Blast radius** — The scope, depth, and propagation speed of damage if a decision turns out wrong.

**Build vs. buy** — Developing a capability in-house vs. purchasing/licensing it.

**Cache invalidation** — Marking or removing a cached entry when the source data changes.

**Cache-aside (lazy loading)** — App checks cache first, falls back to DB on miss, populates cache.

**Cache stampede (thundering herd)** — Many concurrent requests miss an expired cache key simultaneously and all try to regenerate it.

**CAP theorem** — A distributed store can guarantee at most two of Consistency, Availability, Partition tolerance.

**Cohesion** — The degree to which elements inside a module belong together and serve one purpose.

**Consistency** — The guarantee that all nodes see the same data at the same time; ranges from eventual to strong (linearizable).

**Constraint** — A hard boundary a solution must not violate; binary, unlike weighted criteria.

**Conway's Law** — Organizations design systems that mirror their own communication structure.

**Cost of delay** — Economic value lost per unit time by not deciding/delivering.

**Coupling** — The degree to which one module depends on another's internals.

**Criteria weighting** — Assigning relative importance to evaluation criteria before scoring options.

**Decision matrix** — A table comparing options (columns) against weighted criteria (rows), each cell scored with justification and confidence.

**Dedup key** — A unique identifier letting a consumer detect and discard duplicate deliveries.

**Dual write** — Writing to both old and new stores simultaneously during a migration transition.

**Event-driven architecture** — Components communicate via produced/consumed events rather than direct calls.

**Eventual consistency** — Replicas converge to the same value given no new writes; reads may be stale meanwhile.

**Evolutionary architecture** — Architecture designed to change incrementally, using fitness functions to detect drift.

**Expand-contract migration (parallel change)** — Add new form → migrate data/traffic → remove old form, keeping the system valid throughout.

**Feature flag** — A runtime toggle enabling/disabling a code path without a deploy.

**Fitness function** — An automated check verifying the system still satisfies a specific architectural property.

**GraphQL** — A query language letting clients specify exact data shape needed, reducing over/under-fetching.

**gRPC** — A high-performance RPC framework using Protocol Buffers and HTTP/2, contract-heavy by design.

**Hot partition (hot spot)** — A shard receiving disproportionate load due to a poorly chosen key.

**Idempotency** — The property that repeating an operation produces the same result as doing it once.

**Managed service** — A cloud-provider-operated service handling provisioning, patching, and scaling for you.

**Message queue** — A durable intermediary buffering messages between producer and consumer.

**Microservices** — Small, independently deployable services, each owning its data and API.

**Modular monolith** — One deployable artifact with internally enforced module boundaries and data ownership.

**Monolith** — One deployable unit sharing process, memory, and usually a database.

**Multi-tenancy** — One running instance serving multiple customers with logical or physical separation.

**MVP cut** — The deliberate scoping of what's required for initial release vs. deferred.

**NoSQL** — Non-relational databases (document, key-value, wide-column, graph) trading some ACID/query flexibility for scale or schema flexibility.

**Non-functional requirement (NFR)** — A quality attribute describing how well the system behaves (performance, availability, security, etc.).

**Observability** — The degree to which internal state can be inferred from external outputs (logs, metrics, traces).

**One-way door** — A decision difficult or impossible to reverse; deserves disproportionate deliberation.

**Two-way door** — A decision cheap to reverse; should be made quickly by the smallest appropriate group.

**PACELC** — Extends CAP: absent a partition, there's still a latency/consistency tradeoff.

**Parallel change** — See expand-contract migration.

**Partitioning / Sharding** — Splitting a dataset across disjoint subsets/nodes for independent storage and scale.

**Pool vs. silo model** — Multi-tenancy isolation approaches: shared infra with logical isolation (pool) vs. dedicated infra per tenant (silo); bridge is the hybrid.

**Polyglot persistence** — Using multiple database technologies, each fit to its access pattern, within one system.

**Read-through cache** — The cache itself fetches from the DB on a miss; the app only ever talks to the cache.

**Replication** — Maintaining copies of data on multiple nodes for availability, durability, or read scaling.

**REST** — An HTTP architectural style using verbs and URLs as resource identifiers; contract-light by default.

**Reversibility** — The ease with which a decision can be undone; a first-class input to how much analysis it deserves.

**Second-order effects** — Non-obvious downstream consequences of a decision — what it forecloses later.

**Service boundary** — The explicit interface/contract where one unit of responsibility ends and another begins.

**Shadow read** — Querying old and new stores simultaneously, serving old to users while validating new in the background.

**Shard key** — The field determining which shard a piece of data belongs to; must distribute load evenly and rarely need to change.

**SQL** — The standard relational query language; enforces schema, supports ACID transactions and joins.

**Strong consistency** — Any read after a write returns that write's value, requiring cross-replica coordination.

**Synchronous request/response** — Caller blocks until the callee responds; creates temporal coupling.

**Team topology** — The organizational structure/interaction mode of engineering teams (stream-aligned, platform, enabling, complicated-subsystem).

**Tech debt** — Accumulated cost of shortcuts and deferred improvements; fine when deliberate and tracked, a problem when accidental.

**Tenant isolation** — The guarantee that one tenant cannot access or affect another's data/resources.

**Total cost of ownership (TCO)** — The full lifecycle cost of a choice: build, operational, opportunity, vendor, exit.

**Tradeoff** — An exchange where gaining one desirable property requires sacrificing another.

**Transactional outbox** — Writing business data and a pending event to the same local transaction, with a separate process publishing the event reliably afterward.

**Undifferentiated heavy lifting** — Operational work that doesn't differentiate your product competitively (patching, load balancers) — the case for buying/managed services.

**Vendor lock-in** — Dependence on a vendor's proprietary APIs/formats/services deep enough that switching is prohibitively costly.

**Weighted criteria** — See criteria weighting.