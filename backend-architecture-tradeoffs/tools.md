# Backend Architecture Tradeoffs: Tools

> The staff engineer's instrument panel for making, recording, and defending backend architecture decisions — the concrete artifacts that turn instinct into evidence, and that let a decision survive the person who made it.

This domain has no CLI. Its instruments are documents, tables, small experiments, and runbooks — the things that let you compare options instead of arguing vibes, and that let a sharding key or a consistency model be chosen on the record instead of in a hallway. A junior engineer treats these as ceremony to be skipped under deadline. A staff engineer knows they *are* the deadline: the half-day spent on a criteria sheet is what saves the two quarters spent unwinding the wrong storage engine after data has accumulated behind it. Backend decisions bite harder than frontend ones because the data model is the most expensive one-way door in the building — you cannot refactor a shard key the way you refactor a component. Below is the toolbox, how each instrument is actually wielded when the stakes are real, and — just as important — what each one cannot tell you.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Decision inventory** | Which of my choices are architecture-level one-way doors, and which are reversible details? | At the start of a system or audit, before you spend deliberation budget on the wrong things |
| **Weighted criteria sheet** | What am I actually optimizing for, and which non-functional -ility secretly decides everything? | Before comparing any options — this is the ruler every other tool measures against |
| **Options / decision matrix** | Which option scores best against the criteria I committed to? | When you have 2+ viable paths (always including "do nothing" and "buy") and need a legible, defensible comparison |
| **The spike** | Is my riskiest assumption actually true against production-shaped data and load? | When a decision hinges on a falsifiable claim you can cheaply test before committing |
| **Blast-radius map** | If this is wrong, how much breaks, how much data is trapped, and how expensive is the reversal? | When sorting one-way from two-way doors, and sizing how much rigor a decision deserves |
| **ADR (Architecture Decision Record)** | Why did we choose this, what did we reject, and what would make us reopen it? | The moment a one-way-door decision is made — and when reality later forces a reversal |
| **Debt ledger entry** | What hardening did we consciously defer, and what trigger forces paying it down? | Whenever you pick the ship-faster dial position over the hardened one |
| **Revisit trigger** | What metric or org event signals this decision's constraints have expired? | At decision time — never retrofitted, because by then the original context is already lost |
| **Capacity / load model** | Will this survive peak, and where is the hot spot or the throughput ceiling? | Before choosing a partition scheme, a consistency model, or a sync-vs-async boundary |
| **Expand-contract migration runbook** | How do I change my mind about a schema or boundary without downtime or data loss? | The moment you accept that a chosen data model must evolve — which is always, eventually |

---

## Core tools, deeply

### The weighted criteria sheet

**What it is.** A short table: each row a criterion (p99 read latency, peak write throughput, durability target, operational headcount, blast radius of a bad shard key), each with a weight, a *source*, and a stated way it would be measured. It is the rung-3 artifact made physical, and it is the single most load-bearing instrument on this panel because every other tool measures against it.

**How a staff engineer actually uses it.** The tutorial version treats weights as neutral fact-finding. The real move is the opposite: you write the criteria sheet knowing it is *itself the decision in disguise*, because whoever sets the weights has already chosen the winner. So you set the weights *before* you look at the options — publicly, with the stakeholders in the room — precisely so nobody (including you) can back-fit them to the answer they wanted. The other real move is hunting for the single binding constraint: the one criterion whose weight is effectively infinite because failing it disqualifies the option regardless of everything else. "We need read-your-writes on the balance field" is a binding constraint that quietly eliminates every eventually-consistent store on the table — find it first and half the matrix collapses.

**Power move.** Attach a *source* to every weight — "sub-5ms p99 reads weighted high because checkout blocks on this call and 60% of revenue flows through it, per traces" — so the sheet defends itself. A criterion with no source is somebody's preference wearing a lab coat, and naming the source is how you tell a genuine requirement from a resume-driven one (the rung-3 elicitation discipline).

**Blind spot.** The sheet cannot tell you whether your weights are *right* — only whether you applied them consistently. Garbage weights produce a beautifully rigorous wrong answer. It also flattens interactions: storage, consistency, partitioning, and delivery guarantees (rung 8) constrain each other, and a flat sheet scored per-decision misses that a locally-optimal cache choice silently loosens a consistency contract the application layer depends on.

### The options / decision matrix

**What it is.** Options down the rows (always including "do nothing / keep what we have" and "buy it"), weighted criteria across the columns, a score in each cell with a one-line justification and a confidence flag (fact / estimate / guess), a weighted total per option.

**How a staff engineer actually uses it.** They distrust it in exact proportion to how convincing it looks. A matrix makes a comparison legible while hiding that the weights were a choice and the scores are guesses dressed as integers. So the staff move is to treat the total as a *conversation starter, not a verdict*: when the numbers say Postgres wins by two points over the document store, you ask "do I actually believe that, or did I pick weights that made it win?" — and if the honest answer is that the other option feels right, that is a signal the criteria sheet is missing a criterion you care about. The confidence flags matter more than the scores: a column full of "guess" flags means you have a spike to run, not a decision to make.

**Power move.** Run a sensitivity check — jiggle the two most subjective weights by a reasonable amount and see if the winner changes. If a five-percent weight nudge flips the decision, you don't have a decision; you have a coin flip wearing a spreadsheet, and you should say so out loud rather than launder the randomness through false precision. Add the rung-4 tie-breaker row at the bottom: the single spike that would most change the answer.

**Blind spot.** It cannot price second-order effects — the consequence of the consequence that bites after data accumulates. A matrix scores the option you can see today; the resharding cost, the coordination tax of a distributed transaction, the invalidation bugs a cache introduces all land later and never fit cleanly in a cell.

### The spike

**What it is.** A small, timeboxed, throwaway experiment that tests one falsifiable assumption against real conditions — production-shaped data volume, realistic concurrency, the actual write pattern — before you commit to the path that assumption underwrites.

**How a staff engineer actually uses it.** They spike the *riskiest* assumption, not the most interesting one. The discipline is converting an opinion ("Postgres will handle our write volume") into a falsifiable claim ("a single primary sustains 8k writes/sec at p99 under 20ms with our row size and index set") and then building the smallest thing that can kill that claim. The output that matters is not the demo — it is the number, and whether it survives contact with production-shaped data. Backend spikes live or die on data realism: a query plan that is instant on ten thousand rows and catastrophic on ten million is the entire reason you spike at all, so you load the spike to the *scale you'll ship to*, not the scale that's convenient.

**Power move.** Timebox it and pre-commit to the kill threshold in writing — "if p99 exceeds 20ms at 8k writes/sec we shard, decision made before we run it" — which stops the spike from degrading into building the real thing and stops you from moving the goalposts when you're emotionally invested. Attach the scale you ran at to the result, so the evidence carries its own expiry date.

**Blind spot.** A spike measures the slice you built under the conditions you chose. It cannot see the long tail of production — the hot partition that only forms under a real key distribution, the retry storm, the 3am operational burden of running the thing. It de-risks one assumption; it does not de-risk the system.

### The blast-radius map

**What it is.** A quick enumeration of what breaks if a decision is wrong — tables, services, teams, downstream consumers, and crucially the *data already written* under the choice — plus how much coupling the decision introduces between parts that were independent.

**How a staff engineer actually uses it.** They use it to *ration rigor*. Deliberation is expensive; you cannot ADR every choice. The map sorts decisions into one-way doors (wide radius, costly reversal — storage engine, shard key, tenancy model, service boundary: slow down, gather evidence, write it down) and two-way doors (narrow radius, cheap reversal — a nullable column, a queue's retry count: decide fast, move on, revisit if wrong). In backend work the reversal cost is dominated by *data gravity*: the expensive part of unwinding a decision is rarely the code, it's migrating or backfilling everything already stored under the old assumption. The failure this prevents is the inverse of the frontend one: agonizing over a column name while waving a sharding scheme through in a standup.

**Power move.** Estimate reversal in *the currency of the constraint that matters* — engineer-weeks, teams that must coordinate, and gigabytes-that-must-be-rewritten-live — not in abstract "hard/easy." "Reversing this shard key means an online resharding of 4TB with dual writes over roughly a quarter" is a number that ends the debate about whether this deserves an ADR.

**Blind spot.** Blast radius is an estimate made from where you stand today, and both coupling and data volume grow after the decision ships. The map is honest about *known* dependencies; the ones that hurt are the couplings that form later and the data that piles up faster than you modeled.

### The ADR (Architecture Decision Record)

**What it is.** A short durable document: context, the decision, the alternatives considered and *rejected*, the consequences accepted, and the conditions that would force a revisit. It is how one person's judgment becomes institutional memory.

**How a staff engineer actually uses it.** They write the rejected options with as much respect as the chosen one, because the ADR's real audience is a future engineer who will look at "we chose eventual consistency for the feed" and be one edit away from "fixing" it into a distributed transaction that tanks availability. The rejected-alternatives section is the message in a bottle that says "we thought of that, here's why it lost." The other real move: an ADR is only honest if it records *consequences you dislike* — "we accept that the outbox pattern adds a poller and a dedup table, and that exactly-once is really at-least-once plus idempotency." An ADR with no downsides listed is marketing, and readers can smell it.

**Power move.** Give every ADR a "revisit when" line — the named metric or org event that should reopen it. An ADR without one silently claims to be true forever, which is how a correct call becomes legacy.

**Blind spot.** An ADR records the decision, not whether it was correct, and it cannot enforce itself. It is inert paper unless someone links to it, reads it, and honors the trigger. It captures memory; it does not create discipline.

### The debt ledger entry

**What it is.** A tracked record of hardening you consciously deferred when you chose the ship-faster dial position — what you cut, why, and the trigger that should force paying it down.

**How a staff engineer actually uses it.** They use it to keep the distinction between *deliberate* debt (a financing decision, taken with eyes open, logged) and *accidental* debt (a surprise bill nobody chose — which per rung 6 is not a dial position, it's a loss). The ledger entry is what makes deferral defensible: "we shipped a single primary with no read replicas and deferred sharding; paydown trigger is sustained writes crossing 6k/sec or storage crossing 2TB." Written down, that's a responsible loan. Unwritten, it's the thing that ambushes the on-call two quarters later when the primary saturates and nobody remembers the ceiling was a known, accepted choice.

**Power move.** Every entry gets a *paydown trigger*, not a date. "Fix later" rots; "fix when p99 write latency crosses 30ms" fires exactly when the debt starts costing more than the fix. Wire the trigger to a metric you already alert on so it can actually fire.

**Blind spot.** The ledger records what you *knew* you were deferring. It is silent on the hardening you didn't realize you were skipping — the missing idempotency key you didn't know you'd need until the first retry storm double-charged a customer.

### The capacity / load model

**What it is.** A back-of-envelope (or spreadsheet) model that turns product numbers into system pressure: expected requests/sec, read:write ratio, row sizes, growth rate, fan-out, and the resulting load on each component — then the point at which each component runs out of headroom.

**How a staff engineer actually uses it.** They build it *before* choosing a partition scheme or a sync-vs-async boundary, because most backend one-way doors are really capacity decisions in disguise. The model's job is to surface two things: the *hot spot* (the key or partition that receives disproportionate traffic — the celebrity user, the tenant that's 40% of load) and the *ceiling* (the throughput or storage point where the current shape stops working). A staff engineer models the skewed distribution, not the average, because the average never pages you — the hot partition does. The model is what tells you whether "just add a cache" answers a real bottleneck or papers over a query you should fix.

**Power move.** Model the *distribution*, not the mean. A key that's uniform on paper and Zipfian in reality is the difference between a shard scheme that balances and one that melts one node while nine sit idle. Explicitly write the skew assumption down so the spike can test it.

**Blind spot.** A capacity model is arithmetic over assumptions, and the assumptions are where reality diverges — traffic patterns shift, a feature goes viral, a batch job you forgot lands at midnight. It sizes the load you predicted; it cannot size the load you didn't imagine. Pair it with a spike to convert its riskiest number from estimate to fact.

### The expand-contract migration runbook

**What it is.** A step-by-step plan for changing a schema, storage engine, or service boundary while the old and new paths run simultaneously — parallel change, dual writes, backfill, shadow reads, and a feature-flagged cutover with a rollback step at *every* stage.

**How a staff engineer actually uses it.** They treat it as the tool that *demotes one-way doors to two-way doors*. The whole reason the data model is the most expensive door in the building (rung 8) is that you can't change it live — except you can, if you have the runbook. The move is to never do a big-bang migration: you *expand* (add the new column/table/service and dual-write to it), *backfill* (copy historical data in the background, in batches, throttled), *verify* (shadow-read from the new path and compare against the old without serving it), *cut over* (flip a flag so reads come from the new path, old path still warm), and only then *contract* (remove the old path once the new one has proven itself). Each stage is independently reversible, which is what makes a "permanent" decision survivable.

**Power move.** Add the shadow-read comparison stage before any cutover — serve from the old path, read from the new in parallel, log every mismatch. It catches the migration bug in production traffic *before* the new path is authoritative, which is the only place some bugs appear. The mismatch rate is your go/no-go signal, and it's a real number, not a hope.

**Blind spot.** The runbook makes the *mechanics* of change safe; it says nothing about whether the target design is right. You can flawlessly, reversibly migrate to a worse data model. It de-risks the *how*, not the *what* — that's the criteria sheet's job.

---

## Choosing under pressure

**"There's no time — just pick something."** Reach for the **blast-radius map** first, and only that. Thirty seconds of "is this a one-way or two-way door, and how much data gets trapped behind it?" is the highest-leverage triage you can do. If it's a two-way door — a retry count, a nullable field — decide now on instinct and move; deliberation would be waste. If it's a one-way door — the shard key, the tenancy model — that is precisely the moment to *refuse* the false urgency and buy an hour for a criteria sheet, because the reversal cost dwarfs the hour by orders of magnitude.

**"Two options, the team is split, the debate is circular."** The argument is circular because you're comparing options without a shared ruler. Stop scoring and build the **weighted criteria sheet** together — the split is almost always a disagreement about *weights* (how much do we value consistency vs availability, hiring pool vs raw throughput), not about facts. Surface the weights and the loop ends; the matrix mostly fills itself in afterward.

**"We agree on the criteria but disagree on whether it'll hold at scale."** That's a factual dispute, and factual disputes get **spikes and a capacity model**, not more meetings. Build the load model to find the ceiling, convert the disagreement into a falsifiable claim against production-shaped data, pre-commit to the kill threshold, and let the number settle it. An afternoon of measurement beats a week of confident assertion from both sides.

**"We committed to a data model and now it's wrong."** Don't panic-rewrite. Reach for the **expand-contract migration runbook** — it's the tool that makes a "permanent" mistake survivable. Dual-write, backfill, shadow-read to prove the new path, flag the cutover, keep rollback at every stage. And write the reversal as an ADR so the next person understands why the original call expired.

**"Leadership wants a decision recorded and defensible."** Lead with the **ADR**, and make its rejected-alternatives section the strongest part. Skeptical stakeholders (rung 10) are moved by *named tradeoffs and considered-and-rejected options*, not by authority — the ADR that shows its work is the one that survives the review.

---

## Setup that pays rent

The staff move is that the incident is not the moment to *start* generating evidence — by then you're improvising rigor under pressure. You instrument first, so the tools have data to bite on:

- **Stand up a decision log before the first big decision.** A single folder of ADRs with a consistent template means that when the hard choice arrives, writing it down is a ten-minute fill-in, not a from-scratch essay you'll skip because you're busy. The template *is* the discipline; the empty template you set up in calm is what you reach for in the storm.
- **Wire the metrics your future triggers and spikes will read.** Revisit triggers, debt paydown triggers, and spike thresholds all need numbers — p99 latency per endpoint, writes/sec per table, storage growth rate, per-partition load, replication lag, per-tenant resource share. If those aren't already measured, your falsifiable assumptions have nothing to be tested against and your triggers can never fire. You cannot spike against a number you don't collect, and you cannot notice a hot partition you never graphed.
- **Keep idempotency and an outbox as house defaults, not per-crisis retrofits.** The delivery-guarantee decisions from rung 8 (at-least-once plus dedup keys, the transactional outbox) are brutally expensive to add *after* the double-charge incident and cheap to establish as a pattern up front. Bake the dedup key into the write path early; it is the seatbelt you cannot install mid-crash.
- **Keep a running debt ledger, not a per-crisis one.** A live ledger that every ship-faster choice appends to means deferred hardening — the missing replica, the un-sharded table, the deferred backfill — accumulates visibly instead of ambushing you. Start it empty on day one; a ledger created *in response* to a saturation incident has already failed at its one job.
- **Pre-agree the composition and consistency defaults in writing.** Rung 7's lesson — start in a modular monolith, extract services only when team topology forces it — and rung 8's — default to the strongest consistency the load allows, loosen deliberately — belong in a written standard *before* someone excited about microservices or an exotic store proposes one under deadline. A pre-committed default puts the burden of proof on the departure from boring, where it belongs.

The through-line: every instrument here works best when it already exists, half-filled, before the pressure arrives. Setting them up is the calm-day work that the incident cannot spare time for — and in backend systems, where the wrong default silently accretes millions of rows behind it, that calm-day work is the difference between a two-way door and a catastrophe.

---

## See also

- [Concepts ladder](./concepts.md) — the ten rungs these tools operationalize
- [Debugging at staff level](./debug.md) — what to do when the decision practice itself goes wrong
- [Dictionary](./dictionary.md) — precise definitions of constraint, blast radius, consistency model, and the dial
- [L05: reversibility, blast radius, and the ADR](./lessons/L05-reversibility-blast-radius-adr.md) — the door-classification and record-keeping these instruments serve
- [L08: data, consistency, and delivery](./lessons/L08-data-consistency-delivery.md) — the hardest-to-reverse layer the migration runbook exists for
- [Design docs & ADRs](../design-docs-adrs/_index.md) — the ADR as a first-class practice
- [Staff-level thinking](../staff-level-thinking/_index.md) — the judgment layer these instruments serve
- [Data modeling](../data-modeling/_index.md) — the backend-specific one-way door these tools guard
