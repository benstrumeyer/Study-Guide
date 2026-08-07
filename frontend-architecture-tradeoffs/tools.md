# Frontend Architecture Tradeoffs: Tools

> The staff engineer's instrument panel for making, recording, and defending frontend architecture decisions — the concrete artifacts that turn instinct into evidence.

This domain has no CLI. Its instruments are documents, tables, and small experiments — the things that let you compare options instead of arguing vibes, and that let a decision survive the person who made it. A junior engineer treats these as ceremony to be skipped under deadline. A staff engineer knows they are the deadline: the half-day spent on a criteria sheet is what saves the quarter spent unwinding the wrong rendering strategy. Below is the toolbox, how each instrument is actually wielded when the stakes are real, and — just as important — what each one cannot tell you.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Decision inventory** | Which of my choices are architecture-level, and which are reversible details? | At the start of a project or audit, before you spend deliberation budget on the wrong things |
| **Weighted criteria sheet** | What am I actually optimizing for, and which constraint secretly decides everything? | Before comparing any options — this is the ruler every other tool measures against |
| **Options / decision matrix** | Which option scores best against the criteria I committed to? | When you have 2+ viable paths and need a legible, defensible comparison |
| **The spike** | Is my riskiest assumption actually true on real hardware / real data? | When a decision hinges on a falsifiable claim you can cheaply test before committing |
| **Blast-radius map** | If this is wrong, how much breaks and how expensive is the reversal? | When sorting one-way from two-way doors, and sizing how much rigor a decision deserves |
| **ADR (Architecture Decision Record)** | Why did we choose this, what did we reject, and what would make us reopen it? | The moment a one-way-door decision is made — and when reality later forces a reversal |
| **Debt ledger entry** | What hardening did we consciously defer, and what triggers paying it down? | Whenever you pick the ship-faster dial position over the hardened one |
| **Revisit trigger** | What metric or org event signals this decision has expired? | At decision time — never retrofitted, because by then the context is already lost |

---

## Core tools, deeply

### The weighted criteria sheet

**What it is.** A short table: each row a criterion (time-to-first-byte, hiring pool, reversal cost, SEO reach, operational burden), each with a weight, a *source*, and a stated way it would be measured. It is the concepts-ladder rung-2 artifact made physical, and it is the single most load-bearing instrument on this panel because every other tool measures against it.

**How a staff engineer actually uses it.** The tutorial version treats weights as neutral fact-finding. The real move is the opposite: you write the criteria sheet knowing it is *itself the decision in disguise*, because whoever sets the weights has already chosen the winner. So you set the weights *before* you look at the options — publicly, with the stakeholders in the room — precisely so nobody (including you) can back-fit the weights to the answer they wanted. The other real move is hunting for the single binding constraint: the one criterion whose weight is effectively infinite because failing it disqualifies the option regardless of everything else. Find that first and half the matrix collapses.

**Power move.** Attach a *source* to every weight — "SEO weighted high because 60% of signups arrive from organic search, per analytics" — so the sheet defends itself. A criterion with no source is somebody's preference wearing a lab coat, and naming the source is how you tell a genuine requirement from a resume-driven one (rung 2's whole point).

**Blind spot.** The sheet cannot tell you whether your weights are *right* — only whether you applied them consistently. Garbage weights produce a beautifully rigorous wrong answer. It also flattens interactions: framework, state, and data (rung 7) constrain each other, and a flat criteria sheet scored per-decision misses that a locally-optimal styling choice fights the rendering strategy globally.

### The options / decision matrix

**What it is.** Options down the rows (always including "do nothing" and "buy"), weighted criteria across the columns, a score in each cell, a weighted total per option.

**How a staff engineer actually uses it.** They distrust it in exact proportion to how convincing it looks. A matrix makes a comparison legible while hiding that the weights were a choice and the scores are guesses dressed as integers. So the staff move is to treat the total as a *conversation starter, not a verdict*: when the numbers say A wins by two points, you ask "do I actually believe A is better, or did I just pick weights that made it win?" — and if the honest answer is that B feels right, that is a signal your criteria sheet is missing a criterion you care about. The matrix's real value is surfacing that gap, not producing the number.

**Power move.** Run a sensitivity check: jiggle the two most subjective weights by a reasonable amount and see if the winner changes. If a five-percent weight nudge flips the decision, you don't have a decision — you have a coin flip wearing a spreadsheet, and you should say so out loud rather than launder the randomness through false precision.

**Blind spot.** It cannot price second-order effects — the consequence of the consequence that bites six months out. A matrix scores the option you can see today; the hydration tax, the coordination cost of a global store, the governance burden of a bespoke design system all land later and never fit cleanly in a cell.

### The spike

**What it is.** A small, timeboxed, throwaway experiment that tests one falsifiable assumption on real conditions — a mid-range Android on 4G, a production-sized dataset, the actual auth flow — before you commit to the path that assumption underwrites.

**How a staff engineer actually uses it.** They spike the *riskiest* assumption, not the most interesting one. The discipline is converting an opinion ("SSR will be fast enough") into a falsifiable claim ("the landing page renders under 1.2s on a mid-range Android on 4G") and then building the smallest possible thing that can kill that claim. The output that matters is not the demo — it is the number, and whether the number survives contact with reality. A spike that "worked" but never produced a measurement against the criterion is a prototype you fell in love with, not evidence.

**Power move.** Timebox it and pre-commit to what result kills the option. "If p75 exceeds 1.5s, we drop SSR" — written down before you run it — is what stops a spike from degrading into building the real thing, and stops you from moving the goalposts when you're emotionally invested in the outcome.

**Blind spot.** A spike measures the slice you built under the conditions you chose. It cannot see load, the long tail of real devices, the interaction with the code you haven't written, or the operational burden of running the thing at 3am. It de-risks one assumption; it does not de-risk the system.

### The blast-radius map

**What it is.** A quick enumeration of what breaks if a decision is wrong — files, modules, teams, downstream products, external contracts — and how much coupling the decision introduces between parts that were independent.

**How a staff engineer actually uses it.** They use it to *ration rigor*. Deliberation is expensive; you cannot ADR every choice. The map sorts decisions into one-way doors (wide radius, costly reversal — slow down, gather evidence, write it down) and two-way doors (narrow radius, cheap reversal — decide fast, move on, revisit if wrong). The staff failure mode this prevents is the inverse: agonizing over a two-way door while waving a one-way door through in a standup.

**Power move.** Estimate reversal in *the currency of the constraint that matters* — usually engineer-weeks and the number of teams who must coordinate — not in abstract "hard/easy." "Reversing this means three teams re-cut their bundle boundaries over roughly a quarter" is a number that ends the debate about whether this deserves an ADR.

**Blind spot.** Blast radius is an estimate made from where you stand today, and coupling has a way of growing after the decision ships. The map is honest about *known* dependencies; the ones that hurt are the couplings that form later because the decision made them easy.

### The ADR (Architecture Decision Record)

**What it is.** A short durable document: context, the decision, the alternatives considered and rejected, and the consequences accepted. It is how one person's judgment becomes institutional memory.

**How a staff engineer actually uses it.** They write the *rejected* options with as much respect as the chosen one, because the ADR's real audience is a future engineer who will look at the choice, think it's obviously wrong, and be one edit away from undoing it. The rejected-alternatives section is the message in a bottle that says "we thought of that, here's why it lost" — it is what stops a good decision from being casually reversed by someone who wasn't in the room. The other real move: an ADR is only honest if it records *consequences you dislike*. An ADR with no downsides listed is marketing, and readers can smell it.

**Power move.** Give every ADR a "revisit when" line at the bottom — the named metric or org event that should reopen it (see below). An ADR without one silently claims to be true forever, which is how architecture becomes legacy.

**Blind spot.** An ADR records the decision, not whether it was correct, and it cannot enforce itself. It is inert paper unless someone links to it, reads it, and honors the revisit trigger. It captures memory; it does not create discipline.

### The debt ledger entry

**What it is.** A tracked record of hardening you consciously deferred when you chose the ship-faster dial position — what you cut, why, and the trigger that should force paying it down.

**How a staff engineer actually uses it.** They use it to keep the distinction between *deliberate* debt (a financing decision, taken with eyes open, logged) and *reckless* debt (a surprise bill nobody chose). The ledger entry is what makes deferral defensible: "we shipped full CSR and deferred SSR; paydown trigger is organic-search traffic exceeding X% or LCP regressing past Y." Written down, that's a responsible financing choice. Unwritten, it's the thing that ambushes the team two quarters later when nobody remembers it was a choice at all.

**Power move.** Every entry gets a *paydown trigger*, not a date. "Fix later" rots; "fix when concurrent users cross 5k" fires exactly when the debt starts costing more than the fix. Triggers tie the debt to reality instead of to a calendar nobody rereads.

**Blind spot.** The ledger records what you *knew* you were deferring. It is silent on the hardening you didn't realize you were skipping — the unknown unknowns that no ledger can enumerate because you didn't know to write them down.

### The revisit trigger

**What it is.** A named condition — a metric threshold or an organizational event — that signals a past decision's constraints have shifted enough to justify reopening it.

**How a staff engineer actually uses it.** They set it at decision time, because that is the only moment you still remember *why* the decision was contingent. A trigger says "the monolith is right until we have three teams who cannot deploy without blocking each other" — encoding the exact condition (a Conway's-Law org boundary from rung 9) under which today's correct answer becomes tomorrow's bottleneck. Retrofitting triggers is nearly impossible: once the original context evaporates, all you can do is argue about the current state with no baseline.

**Power move.** Wire the trigger to something already measured — an existing dashboard metric, a headcount number, a p75 you already alert on — so it can actually fire without anyone remembering to check. A trigger nobody monitors is a wish.

**Blind spot.** A trigger only catches the futures you imagined. The change that actually forces the reversal is often one you didn't anticipate, which is why triggers reduce — but never eliminate — the need for periodic portfolio review (rung 10).

---

## Choosing under pressure

**"There's no time — just pick something."** Reach for the **blast-radius map** first, and only that. Thirty seconds of "is this a one-way or two-way door?" is the highest-leverage triage you can do. If it's a two-way door, decide now on instinct and move — deliberation would be waste. If it's a one-way door, that is precisely the moment to *refuse* the false urgency and buy an hour for a criteria sheet, because the reversal cost dwarfs the hour.

**"Two options, the team is split, the debate is circular."** The argument is circular because you're comparing options without a shared ruler. Stop scoring and build the **weighted criteria sheet** together — the split is almost always a disagreement about *weights*, not about facts, and surfacing the weights ends the loop. Then the matrix mostly fills itself in.

**"We agree on the criteria but disagree on whether it'll perform."** That's a factual dispute, and factual disputes get **spikes**, not more meetings. Convert the disagreement into a falsifiable claim, pre-commit to the kill threshold, and let the number settle it. An afternoon of measurement beats a week of confident assertion from both sides.

**"Leadership wants a decision recorded and defensible."** Lead with the **ADR**, and make its rejected-alternatives section the strongest part. Skeptical stakeholders (rung 10) are moved by *named tradeoffs and considered-and-rejected options*, not by authority — the ADR that shows its work is the one that survives the review.

---

## Setup that pays rent

The staff move is that the decision is not the moment to *start* generating evidence — by then you're improvising rigor under pressure. You instrument first, so the tools have data to bite on:

- **Stand up a decision log before the first big decision.** A single folder of ADRs with a consistent template means that when the hard choice arrives, writing it down is a ten-minute fill-in, not a from-scratch essay you'll skip because you're busy. The template *is* the discipline; the empty template you set up in calm is what you reach for in the storm.
- **Wire the metrics your future triggers will read.** Revisit triggers and spike thresholds both need numbers — LCP/TTFB percentiles, organic-traffic share, bundle sizes, per-team deploy frequency. If those aren't already measured, your falsifiable assumptions have nothing to be tested against and your triggers can never fire. Instrument the handful of metrics your rendering, state, and boundary decisions will hinge on *before* you need to decide, because you cannot spike against a number you don't collect.
- **Keep a running debt ledger, not a per-crisis one.** A live ledger that every ship-faster choice appends to means deferred hardening accumulates visibly instead of ambushing you. Start it empty on day one; a ledger created *in response* to a debt fire has already failed at its one job.
- **Pre-agree the criteria weights for recurring decision types.** Teams re-litigate the same rendering and state-placement tradeoffs on every feature. A house default — "we weight reversal cost and operational burden this way unless a project argues otherwise" — turns most decisions into fast two-way doors and reserves real deliberation for the genuinely novel one-way doors.
- **Adopt the composition default in writing.** Rung 9's lesson — the monolith is the default, a split is overhead until team topology forces it — belongs in a written standard *before* someone excited about micro-frontends proposes one under deadline. A pre-committed default means the burden of proof sits with the split, where it belongs, instead of with the person defending boring.

The through-line: every instrument here works best when it already exists, half-filled, before the pressure arrives. Setting them up is the calm-day work that the incident cannot spare time for.

---

## See also

- [Concepts ladder](./concepts.md) — the ten rungs these tools operationalize
- [Debugging at staff level](./debug.md) — what to do when the decision practice itself goes wrong
- [Dictionary](./dictionary.md) — precise definitions of criterion, constraint, blast radius, and the dial
- [Design docs & ADRs](../design-docs-adrs/_index.md) — the ADR as a first-class practice
- [Staff-level thinking](../staff-level-thinking/_index.md) — the judgment layer these instruments serve
- [Decision-making](../decision-making/_index.md) — the general discipline underneath the frontend specifics
