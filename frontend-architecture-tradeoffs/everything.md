Frontend Architecture Tradeoffs. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/high-level-lesson.md)
5. [What Architecture Decision Is](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/lessons/L01-what-architecture-decision-is.md)
6. [Criteria Constraints And Context](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/lessons/L02-criteria-constraints-and-context.md)
7. [The Evaluation Method](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/lessons/L03-the-evaluation-method.md)
8. [Reversibility And Blast Radius](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/lessons/L04-reversibility-and-blast-radius.md)
9. [Ship Faster Vs Harden Dial](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/lessons/L05-ship-faster-vs-harden-dial.md)
10. [Rendering And Delivery](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/lessons/L06-rendering-and-delivery.md)
11. [Framework State And Data](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/lessons/L07-framework-state-and-data.md)
12. [Styling And Design System](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/lessons/L08-styling-and-design-system.md)
13. [Boundaries Mfe And Auth](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/lessons/L09-boundaries-mfe-and-auth.md)
14. [Portfolio Judgment And Defense](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/lessons/L10-portfolio-judgment-and-defense.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/frontend-architecture-tradeoffs/dictionary.md)


Part 1. Index.

Frontend Architecture Tradeoffs.
Evaluate options before committing; know what to cut to ship and what to harden with time.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what architecture decision is
L02: criteria constraints and context
L03: the evaluation method
L04: reversibility and blast radius
L05: ship faster vs harden dial
L06: rendering and delivery
L07: framework state and data
L08: styling and design system
L09: boundaries mfe and auth
L10: portfolio judgment and defense


Part 2. Rubric.

Frontend Architecture Tradeoffs, Evaluating Before You Commit.

Self Assessment Rubric (1, 10).

How to rate yourself honestly: Pick the highest level where you can perform the described behavior on demand, under real constraints, without prompting or looking it up. Not "I've heard of this", "I do this naturally."


Part 3. Concepts.

Frontend Architecture Tradeoffs, Evaluating Before You Commit.

Concepts Ladder.

Most frontend decisions feel urgent in the moment and invisible in hindsight, until the wrong ones calcify into the codebase and start costing you sprints. This ladder builds the judgment to tell a real architecture choice from a reversible detail, to evaluate options with evidence instead of instinct, and to defend the result to people who will reasonably disagree with you. Each rung adds one sharper tool; by the top you can hold the whole portfolio in your head and know when to revisit it.

Rung 1, Beginner What Counts as an Architecture Decision.

Cluster: The frontend decision surface

Frontend engineers make dozens of choices per day, but only a handful are architecture decisions: the ones that are hard to reverse, carry a wide blast radius, and constrain every choice that follows. This rung names the recurring decision surface, rendering strategy, framework choice, state model, data fetching layer, styling system, bundling, and auth placement, and teaches you to sort each into "architecture level" or "implementation detail" by asking two questions: how expensive is reversal, and how many things break if it is wrong?

Learning the vocabulary matters before the method: a cost is what you pay to pick an option; a constraint is a bound you cannot negotiate past; a criterion is what you are optimizing for; a second order effect is the consequence of the consequence, usually the thing that bites you six months later.

Handle: Produce a one page inventory of the live frontend decisions in an existing app, each tagged as architecture level vs implementation level with a one line reason.

Rung 2, Beginner Surfacing the Real Criteria and Constraints.

Cluster: Where requirements actually come from

Requirements arrive disguised as feature requests, Slack opinions, and inherited conventions. This rung traces them back to their actual sources, users, business model, team shape, and platform, and separates functional requirements ("it must do X") from quality attributes ("it must do X fast enough, securely enough, accessibly enough"). Turning fuzzy goals into weighted, measurable criteria is the skill; spotting the single binding constraint that secretly decides everything is the payoff.

Most failed architecture decisions were not wrong on technical grounds, they were wrong because the engineer optimized for the wrong criterion, or mistook a teammate's preference for a hard constraint. Distinguishing genuine requirements from inherited assumptions and resume driven preferences is a discipline, not a personality trait.

Handle: Write a weighted criteria sheet for one concrete project, each criterion with a weight, a source, and how it would be measured, and identify the single binding constraint.

Rung 3, Novice The Evaluation Method: Comparing Options, Not Vibes.

Cluster: The repeatable evaluation loop

A good architecture decision is not the one that felt right in the room; it is the one that survived a structured comparison against evidence. This rung installs the loop: enumerate viable options including "do nothing" and "buy," score each against the weighted criteria from rung 2, surface the assumptions each option relies on, spike the riskiest one, reason about second order effects, and record the rationale. Decision matrices are useful and dangerous, they make the comparison legible while hiding the fact that criteria weights are themselves a choice.

Falsifiable assumptions are the engine here. An opinion says "this will be fast enough"; a falsifiable assumption says "this will render the landing page under 1.2 s on a mid range Android device on 4G", and a spike either confirms or kills it before you commit.

Handle: Run a full option comparison for one real decision (e.g. rendering strategy) end to end: options table scored against the rung 2 criteria, a named riskiest assumption, and a spike plan to test it.

Rung 4, Novice Reversibility, Blast Radius, and Decision Records.

Cluster: One way vs two way doors

Not all decisions deserve the same deliberation. A two way door, easily undone, narrow blast radius, should be made fast and revisited cheaply. A one way door, expensive to reverse, wide blast radius, high coupling, justifies slowing down, gathering evidence, and writing it down. Estimating blast radius means mapping what breaks (files, teams, products, contracts) if the decision turns out to be wrong, and how much coupling it creates between otherwise independent parts of the system.

Capturing decisions durably in Architecture Decision Records (ADRs), context, decision, consequences, is the practice that turns individual judgment into institutional memory. An ADR is only honest if it also records when reality shifted and the decision was reopened.

Handle: Classify three decisions from your app as one way or two way doors with blast radius estimates, then write a complete ADR for the most irreversible one.

Rung 5, Intermediate The Ship Faster vs Harden Dial.

Cluster: Treating every decision as a dial, not a binary

Every architecture choice has at least two legitimate dial positions: the ship faster cut (minimum viable, deferred hardening, tracked debt) and the hardened build (resilience, scale, security, observability, testing, operational maturity). Neither position is irresponsible by default, what is irresponsible is picking one without reading the constraints or forgetting to track what was deferred. Deliberate technical debt is a financing decision; reckless technical debt is a surprise bill.

The discipline is threefold: name the dial position explicitly, record the deferred hardening as a ledger entry with a paydown trigger, and know when the right answer is not to build at all. Runway, reversibility, blast radius, and team capacity are the inputs; the dial position is the output.

Handle: Take one decision and write both versions explicitly, the ship faster cut with a tracked debt ledger entry, and the hardened version, plus a written rationale for which position the current constraints justify.

Rung 6, Intermediate Rendering and Delivery Strategy.

Cluster: CSR, SSR, SSG, ISR, streaming, and islands as a spectrum

Rendering strategy is one of the highest leverage frontend architecture choices because it touches time to first byte, interactivity timing, SEO, infrastructure cost, and operational complexity all at once. Client side rendering, server side rendering, static generation, incremental static regeneration, streaming, and the islands architecture are not competing frameworks, they are points on a spectrum, each with distinct tradeoffs that map to distinct content and audience profiles.

Hydration cost is the hidden tax of SSR: sending HTML to the browser and then re executing the same JavaScript to attach behavior is expensive, and partial or progressive hydration strategies exist precisely to pay only the hydration cost you need. Applying the dial: the cheap default (full CSR or full SSG) versus the hardened multi mode setup each carries a different operational burden that must be named alongside the performance and cost consequences.

Handle: Produce a decision record selecting a rendering strategy for a given app profile, scored against criteria, with the ship faster default and the hardened variant both spelled out and the perf/cost consequences named.

Rung 7, Advanced Framework, State, and Data Boundaries.

Cluster: Three tightly coupled choices evaluated together

Framework selection, state architecture, and data fetching strategy cannot be evaluated independently because they constrain each other: a framework choice limits state primitives; a state model shapes how you fetch and cache; a performance budget forces code splitting boundaries that feed back into both. The framework tradeoff is lock in, hiring pool, and longevity against the productivity of an opinionated toolchain; the strong default is the most boring option that meets your criteria.

The most common state architecture mistake is modeling server data as client state, reaching for a global store to hold data that should live in a cache with invalidation rules. State placement lives on a spectrum from local component state to lifted state to context to a client store to server state, and each step to the right adds coordination cost that only pays off when the problem genuinely requires it.

Handle: Design the state and data architecture for a non trivial feature: a diagram of where each piece of state lives and why, the fetching/caching strategy with invalidation rules, and a stated performance budget the framework choice must respect.

Rung 8, Advanced Styling and Design System: Build vs Buy.

Cluster: Styling strategy as an architecture choice

Styling is not a cosmetic decision. Runtime CSS in JS, zero runtime or compiled CSS in JS, and utility first CSS trade against each other on runtime performance, SSR compatibility, theming ergonomics, and the size of the generated CSS artifact, and the wrong choice for a server rendered product shows up as a flash of unstyled content or a hydration mismatch. The architecture question is not which syntax feels nicest but which tradeoffs match the rendering model and performance budget.

The design system build vs buy decision amplifies the styling choice: a bespoke design system is a long running product with its own versioning, governance, accessibility debt, and maintenance tax. Adopting an off the shelf system, even one that constrains your visual language, is often the staff level move because it buys back months of engineering that compound into user facing features. The case for building must clear the bar of "we have tried the existing options and they fail our binding constraints."

Handle: Write a build vs buy decision record for a design system plus a styling strategy choice, including a total cost of ownership comparison and the ongoing operational/governance burden of each option.

Rung 9, Expert System Boundaries: Monolith, Micro Frontends, and Where Auth Lives.

Cluster: The highest blast radius structural choices

Micro frontends and module federation solve a real problem, independent deployability across large teams, but they introduce runtime coupling, version negotiation, bundle duplication, integration testing complexity, and a shared dependency coordination tax that a monolithic SPA simply does not have. The default is the monolith. Conway's Law means the right boundary is the org boundary: if two teams cannot coordinate a deploy without blocking each other, a split may be warranted; if they can, the split is overhead.

Auth placement carries security consequences that make it one of the highest stakes choices on the board. Auth at the client is the weakest position, it can be bypassed. Auth at the edge trades latency for a thin session surface. A backend for frontend owns the session and hides tokens from the browser entirely. The right placement follows from the threat model and the session management strategy, not from what the framework tutorial demonstrated.

Handle: Produce a boundary decision record that places auth and chooses a composition model (monolith/MFE/federation) justified primarily by team topology and blast radius, with the operational cost of the split made explicit.

Rung 10, Master Architect Level Judgment: Sequencing, Defending, and Revisiting the Whole Portfolio.

Cluster: Composing individual decisions into a coherent architecture

Individual decisions made in isolation can be locally correct and globally incoherent, a streaming SSR rendering strategy that fights a runtime CSS in JS library, a micro frontend split that contradicts the team topology, a hardened state architecture that outpaces the team's operational maturity. The master level skill is composing all the decisions so their dial positions reinforce each other, sequencing them by reversibility and dependency so earlier choices do not close off later options unnecessarily, and holding the whole under a single coherent rationale.

Defending to skeptical stakeholders requires evidence, not authority: named tradeoffs, explicit criteria weights, spike results, and the alternatives you considered and rejected. Equally important is setting trigger conditions, named metrics or org events that signal when a past decision should be reopened. Architecture that cannot be revisited becomes legacy; the discipline is in knowing when the constraints that drove a decision have changed enough to warrant the cost of changing course.

Handle: Write and defend a complete architecture decision dossier for a real or realistic product, coherent decisions across every domain, each with dial position, ADR, and a named revisit trigger, and present its rationale as you would to an architecture review.


Part 4. High Level Lesson.

Frontend Architecture Tradeoffs, Evaluating Before You Commit.

Frontend engineers make dozens of choices a day, but only a handful are architecture decisions: hard to reverse, wide blast radius, constraining everything downstream. Most bad architectures aren't the result of picking the wrong technology, they're the result of never noticing a decision was architectural, optimizing for the wrong criterion, or picking a position on a dial without naming it. This course builds that judgment rung by rung. By the end you'll be able to: spot which of your daily choices are actually load bearing; extract real, weighted criteria instead of vague goals; run a disciplined option comparison instead of going with vibes; classify decisions by reversibility and write them down so future you (or your successor) understands why; deliberately choose a ship fast or hardened position and track the debt; and apply all of that to the five recurring domains every frontend hits, rendering, framework/state/data, styling/design systems, and system boundaries/auth, before finally composing everything into one coherent, defensible portfolio.

How to use this lesson: Each level below builds on the one before it, the vocabulary and method from Levels 1, 5 are the toolkit that Levels 6, 9 apply to specific domains, and Level 10 shows how to combine all nine into one coherent whole. Read it in order the first time. After that, use it as a reference: jump to whichever level matches the decision in front of you, and use its "Prove it" prompt as a concrete exercise you can talk through out loud.

The 10 Level Map.

Level 1, What Counts as an Architecture Decision.

Capability: Name the recurring frontend decision surface and separate real architecture decisions from reversible implementation details, using the vocabulary precisely: cost, constraint, criterion, second order effect.

Cluster: The frontend decision surface

Think of a house renovation. Some decisions are load bearing, which wall to remove, where the electrical panel goes, and get them wrong, you're not patching drywall, you're pouring a new foundation. Others are finishing work, paint color, cabinet pulls, wrong calls there cost an afternoon. Frontend engineering has exactly this split, and most engineers never make it explicit: every decision, however small, gets the same ten minute treatment because it all "looks like code."

Teaching

There's a recurring set of decision domains every non trivial frontend hits: rendering/delivery (CSR, SSR, SSG, ISR, streaming, islands), framework (React, Vue, Svelte, Solid.), state management (local, lifted, context, store, server state), data fetching (REST, GraphQL, tRPC, BFF), styling/design system, build tooling/bundling, auth placement, and module/repo topology (monolith, monorepo, micro frontends). Within each domain, some choices are architecture level and some are implementation level, and the split rests on two axes:
Reversibility, how much work to change this later? Architecture level decisions require touching many files/layers/teams to reverse; implementation level decisions are reversible in an afternoon by one engineer in one bounded module.
Blast radius, if this is wrong, how much of the system does the wrongness contaminate? A CSS in JS choice ripples into bundle size, your SSR pipeline, and your design token architecture (wide). Whether a button's hover state is or touches one file (narrow).

What makes architecture decisions genuinely hard is second order effects, consequences that don't show up immediately but cascade through adjacent decisions over time. Choosing React Server Components doesn't just change how HTML gets delivered; it forecloses client side stores inside server components, changes your data fetching mental model (async in a server component becomes a sequential waterfall unless you deliberately Promise.all), and pushes you toward a specific build toolchain. The second order effect is frequently more consequential than the first order outcome, and naming it explicitly (even without resolving it) is the habit this level builds.

Four terms do the real work here: cost (the resources consumed making and living with a decision, upfront plus ongoing), constraint (a hard boundary with a concrete failure mode if violated, not to be confused with a preference: "we prefer TypeScript" is a preference, "we cannot ship 150KB JS because our users are on 3G" is a constraint), criterion (a measurable thing you're optimizing for, with a direction and ideally a threshold), and second order effect (as above).

The workflow: name the decision domain becomes state the specific choice being compared (not "how should we handle styling" but "CSS Modules or Tailwind") becomes estimate reversibility via the six month migration question becomes estimate blast radius by drawing what gets contaminated becomes tag it A rchitecture, I mplementation, or B orderline becomes for every A / B, name one second order effect.

Common failure modes: tagging everything A (paralysis) or everything I (a codebase full of randomly distributed load bearing walls, where every refactor becomes a three month project); naming the domain without naming the specific choice ("we made a state decision" tells you nothing); confusing constraints with preferences ("we have to use React because everyone knows it" forecloses evaluation before it starts); skipping the second order effect column, which is precisely where the highest value, least effort insight lives.

Prove it: Produce a one page inventory of the live frontend decisions in an existing app, each tagged architecture level vs implementation level with a one line reason.

Level 2, Surfacing the Real Criteria and Constraints.

Capability: Trace requirements to their actual source, distinguish functional requirements from quality attributes, turn a fuzzy goal into a measurable weighted criterion, and find the single binding constraint.

Cluster: Where requirements actually come from

A car buyer's brief reads "reliable, room for two kids, keep costs down", until they mention, almost as an aside, that they live on a dirt road that floods every spring. That's the binding constraint, and everything else is secondary. Frontend briefs read exactly the same way: stated goals are vague ("fast, reliable, easy to maintain"), and the binding constraint is usually buried in a subordinate clause or never stated because it lives in someone's head as obvious.

Teaching

Every requirement traces to one of four sources: users (what the person needs, often understated because PMs assume it), business (time to market, conversion, SEO, compliance, frequently disguised as technical requirements), team (what the engineers can actually build and maintain given size/skill/runway, the most politically suppressed category), and platform (existing infra, CDN, auth system, design system, these show up as neutral sounding "we use X" statements that are often quietly load bearing).

Separate functional requirements ("users can filter by date range") from quality attributes, how well the system does something: performance, accessibility (WCAG level), security, operability, maintainability, time to market. Each is a dimension a solution can be better or worse on, and the criteria sheet forces you to name which apply and how much they matter relative to each other.

Weighting isn't about scoring technologies yet (that's Level 3), it's forcing stakeholder clarity about what wins when things trade off. Use three tiers: must have (binding constraint, a true gate, with a concrete failure mode if violated, like "we fail the security audit"), should have (primary criterion, solutions that miss it must justify why), nice to have (secondary, sacrificed first). Numerical weights are fine but create false precision; the tier conversation is where the value lives.

The binding constraint is the one must have that eliminates the most candidate solutions regardless of how well they score elsewhere, "must render in under 200ms on 3G" rules out a pure SPA no matter how nice everything else about it is. It's usually the last thing mentioned in the brief, or stated as a neutral fact ("we're deploying to AWS GovCloud") that the person stating it doesn't realize is binding.

Two traps corrupt criteria sheets before you start: inherited assumptions (carried forward from a past project, never revisited, test with "what happens if we ignore this?"; if the answer is "nothing," it's an assumption, not a requirement) and resume driven preferences (an engineer wants to use/learn a tool, test with "who benefits if we choose this?"). Neither is automatically wrong, but both must be labeled, not smuggled in as requirements.

Workflow: collect the raw brief becomes highlight every statement implying a preference/requirement/deadline/platform fact becomes tag each with its source becomes translate each into a criterion with a name, source, threshold, measurement method, and weight tier becomes challenge every must have with "what's the actual consequence of missing this?" becomes find and circle the binding constraint becomes prune assumptions and preferences becomes share the sheet with stakeholders for confirmation, not consensus.

Common failures: listing criteria without weighting them (produces unresolvable arguments later); treating "we use X" as automatically binding rather than a platform cost with a real switching cost estimate; accepting fuzzy thresholds ("fast" means different things to different people, every criterion needs a number and a measurement method someone outside the room could run); missing a binding constraint because it was stated as a neutral fact; building the sheet alone instead of getting review; letting a nice to have get silently promoted to must have under deadline pressure.

Prove it: Write a weighted criteria sheet for one concrete project, each criterion with a weight, a source, and how it would be measured, and identify the single binding constraint.

Level 3, The Evaluation Method: Comparing Options, Not Vibes.

Capability: Run a repeatable evaluation loop, enumerate options including "do nothing" and "buy," score against weighted criteria, name the riskiest assumption, spike it, reason about second order effects, and write an explicit rationale.

Cluster: The repeatable evaluation loop

Human brains are bad at comparing multiple options against multiple criteria simultaneously, we anchor on the first option, over weight what's easy to quantify, and confuse familiarity with fitness. "We use Next.js because everyone uses Next.js" is the availability heuristic wearing an engineering costume. The evaluation method doesn't eliminate bias; it makes it visible enough to catch.

Teaching

The loop has five moves: (1) enumerate viable options, always including "do nothing" (keep the current approach, it has real costs and benefits; omitting it makes the whole comparison dishonest) and "buy" (a library/hosted service that solves this so you don't build it, skipping this is how teams build undifferentiated infrastructure); (2) score each option against your Level 2 weighted criteria; (3) name your riskiest assumption; (4) spike it; (5) write a short rationale.

A decision matrix (rows = options, columns = weighted criteria) is valuable not for the number it produces but because filling it in forces you to be explicit about what you're optimizing for and to notice which cells you filled in quickly (you knew) versus slowly (you were guessing). Tag every cell's evidence quality: K nown (measured or direct production experience), I nferred (a case study, documented behavior, a credible teammate's past experience), or A ssumed (no real evidence, your gut). The evidence tag column is more valuable than the scores themselves; it shows you where your confidence actually lives. After computing weighted totals, if more than two high weight cells are tagged A, you don't have a decision yet, you have a list of things to find out.

A spike is a time boxed (typically 4 hours to 2 days, anything longer is a prototype, not a spike) experiment that answers exactly one falsifiable question with a yes/no and supporting evidence. It converts your riskiest A tagged, high weight cell into a K before the cost of being wrong gets paid in production. Write the pass/fail criterion before you start; if you can't state a binary outcome, you haven't scoped it tightly enough.

Every comparison also has a ghost option, the second order effect that no candidate makes explicit. A rendering strategy choice is also a deployment topology choice, a caching model choice, a team skill requirement choice. Spend twenty minutes per top candidate asking "what else does choosing this commit us to that isn't in the matrix?" If you find something expensive and not yet reflected in your criteria, add it as a row and re score.

The output is a four to six sentence rationale: what you chose, what the top competitor was and why it lost, what your riskiest assumption was and how the spike resolved it, and what conditions would make you revisit. Write it before implementation starts, a rationale written after the fact is a justification, not a decision record, and the alternatives you didn't pick get conveniently forgotten.

Common failures: false precision (trusting the weighted total when the underlying scores are mostly A tags); criteria gaming (adding or reweighting a criterion after seeing scores, specifically to make your preferred option win, lock weights before scoring); skipping "do nothing" (comparing new options only against each other, never against the honest status quo); letting spike scope creep into a week long prototype; writing the rationale retroactively; ignoring second order effects because the matrix "doesn't have a column for that"; and running this whole heavyweight loop on decisions that are actually cheap and reversible (gate the method on reversibility, Level 4 tells you how).

Prove it: Run a full option comparison for one real decision end to end: options table scored against the Level 2 criteria, a named riskiest assumption, and a spike plan to test it.

Level 4, Reversibility, Blast Radius, and Decision Records.

Capability: Classify every decision as a one way or two way door, estimate blast radius across surface area / coupling / external commitment, and write honest, durable ADRs with revisit triggers.

Cluster: One way vs two way doors

Jeff Bezos's 2015 framing: Type 1 decisions (one way doors, expensive to reverse) deserve deliberation; Type 2 decisions (two way doors, cheaply reversed) should be made fast and revisited freely. Treating every decision like a one way door produces paralysis; treating every decision like a two way door produces silently accumulating irreversible debt that eventually forces a rewrite.

Teaching

A two way door is localized (lives in one file/module), mechanically reversible (no public contracts, stored data, or consumer dependencies to unwind), and the cost of delaying the decision usually exceeds the cost of a wrong pick. A one way door is load bearing (constrains many other decisions), requires migration to reverse (converting data, rewriting contracts, touching large surfaces), and a wrong choice costs weeks to months, not hours.

Blast radius is estimated along three axes: surface area (how many files/modules/services encode the decision, a URL scheme's surface area is your entire product: every link, every redirect, every sent email), coupling (how many other decisions this one forces or forecloses), and external commitment (public contracts, API routes, shared URLs, cookie names, that require coordination outside your codebase to change). The dangerous combination is low reversibility plus high blast radius; that's the quadrant that sinks projects. Plot decisions on a 2 no 2 (reversible/irreversible no small/large blast radius) to decide rigor: irreversible+wide becomes full evaluation method + ADR; reversible+wide becomes deliberate but not agonizing, document so reversal is mechanical; irreversible+small becomes pick carefully, lightweight record; reversible+small becomes decide in fifteen minutes, no ADR.

An ADR (Architecture Decision Record), Michael Nygard's 2011 format, captures Context (the situation and constraints that forced the choice, written as a snapshot in time), Options considered (each with real pros/cons, not padded, not omitted), Decision (one sentence + reasoning naming which criteria tipped it), and Consequences (what it enables, what it constrains, what you're accepting, and critically, a revisit trigger: a specific measurable condition, "if catalog exceeds 50,000 SKUs," not "if it doesn't scale", that signals the decision should reopen). ADRs live versioned in the repo, numbered sequentially, never deleted, superseded ADRs get their status updated and link forward.

Common failures: labeling everything two way to move fast, then discovering six months later the product rests on undocumented irreversible choices nobody remembers the reasoning for; documenting the decision but not the rejected options (a future engineer can't tell if the original reasoning still holds); writing cons as soft hedges ("adds some complexity") instead of concrete costs; setting no revisit trigger, so the ADR calcifies into cargo cult architecture; confusing blast radius with implementation difficulty (a technically trivial URL slug format choice can have enormous blast radius because it's baked into every indexed page and marketing email); and filing ADRs somewhere nobody will ever find them.

Prove it: Classify three decisions from your app as one way or two way doors with blast radius estimates, then write a complete ADR for the most irreversible one.

Level 5, The Ship Faster vs Harden Dial.

Capability: Treat every decision as a dial rather than a binary; make and defend an explicit MVP cut with a tracked debt ledger, or the hardened version, based on runway, blast radius, team capacity, and observability, and know when the answer is "don't build it."

Cluster: Treating every decision as a dial, not a binary

A track car's stiff suspension and a luxury sedan's soft one are both deliberate, the mistake is running the wrong suspension for the road you're actually on, or worse, not knowing which one you installed. Every architecture choice has a ship faster position (minimum viable, deferred hardening) and a hardened position (resilience, observability, security, testing, operability) and neither is inherently irresponsible, what's irresponsible is picking one without reading the constraints, or forgetting to track what was deferred.

Teaching

Ward Cunningham's technical debt metaphor is precise: borrowing time now with the explicit intent to repay later. Deliberate debt is named (you can state the shortcut and its cost), bounded (you know the blast radius if it's never paid), and tracked (findable by a future maintainer). Reckless debt has none of these properties, it's not faster in the long run, it's just hidden, and you'll pay it with interest on a schedule you don't control.

Four inputs set the dial position, and naming them turns a gut call into a defensible one: runway/reversibility (how long does this code need to survive?, connects directly to Level 4: two way doors can stay soft, one way doors deserve hardening even at the MVP stage because the fast cut's cost compounds); blast radius (what's the worst realistic failure?, sets a floor on hardening that no amount of runway pressure overrides, e.g. an un rate limited payment endpoint); team/carrying cost (a sophisticated solution only one engineer understands is a trap the moment they leave, complexity has ongoing maintenance cost regardless of how fast it was to build); observability and recovery speed (a fast cut in a well instrumented system that can detect and rollback in minutes is much safer than the identical cut with no telemetry and hours long detection).

The debt ledger is what makes fast cuts safe rather than reckless: each entry names what was deferred, why, the cost if unpaid, and, non negotiably, a pay down trigger: a concrete observable event (a user count, an incident, a milestone), not a wish like "when we have time." Without the trigger, "later" never arrives.

There's a third, under used dial position: don't build it at all. If you're about to hand roll auth because the timeline doesn't allow a secure implementation, the right move is usually Auth0/Clerk/Supabase Auth, not a fast, insecure version of your own. Ask "does this need to be our code?" before reaching for the dial.

Workflow: name the decision and its blast radius sentence becomes write the hardened version first (if you can't describe "done well," you don't know what you're deferring) becomes write the fast cut explicitly, itemized, not just "it's simpler" becomes score against the four inputs becomes choose a position and write the one paragraph rationale becomes write the debt ledger entry with its trigger.

Common failures: naming a fast cut with a vague pay down condition ("when we have time" = never); treating blast radius as uniform across domains (auth/payments/deletion are not the same risk class as date formatting); writing a "hardened version" that's textbook aspirational rather than something your team could actually build in finite time; hardening for social proof rather than real risk (Zod + strict TypeScript + Chromatic on a 30 day landing page is theater, not risk management); confusing a chosen fast cut with an undiscovered bug (debt is chosen before the code ships; a bug is a failure mode you didn't know about); and forgetting the "don't build it" option entirely.

Prove it: Take one decision and write both versions explicitly, the ship faster cut with a tracked debt ledger entry, and the hardened version, plus a written rationale for which position the current constraints justify.

Level 6, Rendering and Delivery Strategy.

Capability: Treat CSR, SSR, SSG, ISR, streaming, and islands as points on a spectrum, articulate hydration cost and edge vs origin tradeoffs, and match rendering mode to content volatility and audience, spelling out the ship fast default and hardened variant.

Cluster: CSR, SSR, SSG, ISR, streaming, and islands as a spectrum

Think of a printed newspaper (production paid once, distribution nearly free, can't be updated after the trucks leave) versus a diner printing fresh menus daily versus a waiter describing specials verbally at your table (fully dynamic, fully personalized, but work per diner). Rendering strategy is exactly this spectrum, and the mistake is inheriting whatever your framework defaulted to instead of choosing deliberately.

Teaching

CSR ships a near empty shell plus a JS bundle; the browser builds the DOM. FCP and TTI are both late; SEO needs extra tooling; but the server is nearly stateless. Fits authenticated dashboards where SEO doesn't matter and the load cost is paid once per session. SSR renders complete HTML per request, giving early FCP, then hydrates. Fits frequently changing or per request personalized content. SSG pre renders everything at build time to static files served from a CDN, the lowest possible TTFB, zero server, but content is frozen until the next build; build time grows with page count (a 100k page site at 5s/page is 138 hours, the fix is ISR or incremental builds, not "don't use SSG"). ISR (Next.js) sits between: pages are statically served but individually re generated in the background after a TTL or on demand webhook, the performance of static with eventual freshness. Streaming SSR sends HTML in chunks as it's ready (React 18 Suspense) so fast parts of a page aren't blocked behind slow ones, improves perceived performance even when raw latency doesn't change. Islands architecture (Astro) ships mostly inert static HTML with only specific interactive regions hydrated, dramatically less JS for content heavy pages with isolated widgets.

Hydration, re executing your component tree on top of already delivered server HTML to attach event listeners, is a hidden tax that scales with bundle size, tree depth, and serialized data payload. Full hydration means a real "double render" cost; partial hydration (islands) and progressive hydration (defer below the fold hydration until scroll) exist precisely to pay only the hydration cost you actually need. A common trap: SSR improves FCP but does nothing for TTI if your JS bundle still takes 4 seconds to parse on a mid range phone, measure them separately.

Edge vs. origin matters as much as how: an origin server in us east 1 costs a Tokyo user 150, 250ms of pure network latency before rendering even starts; edge compute (Cloudflare Workers, Vercel Edge) runs close to the user (often 30ms) but constrains the runtime (no arbitrary Node.js, limited filesystem, and, critically, most databases don't replicate to every edge PoP, so a fast edge to user leg can be undone by a slow edge to database leg).

The two master inputs before touching any framework: content volatility (never/rarely becomes SSG; scheduled becomes SSG/ISR; continuous not per user becomes SSR/ISR with short TTL; per request per user becomes SSR/CSR) and audience (public + Google indexed becomes SSR/SSG for SEO; authenticated only becomes CSR is fine; mobile first/low bandwidth becomes minimize JS via SSG+islands). These two almost always point you at a region of the spectrum before you score anything.

Common failures: picking the strategy because "we're a Next.js shop" instead of running the method first and letting the strategy drive the framework; treating ISR as a free lunch when it's really a distributed staleness window (fine for a nightly updated catalog, a bug for live pricing); ignoring hydration cost on "SSR" pages and being baffled that FCP improved but TTI didn't; SSG on huge catalogs with no build time strategy; serving SSR from one region for a global audience (SSR fixes compute per request, not network distance, that needs a CDN or edge); mixing rendering modes per route without documenting the routing contract, so someone accidentally adds getServerSideProps to what was meant to be a static page; and assuming React means "hydrate everything" when islands/partial hydration are available in the same ecosystem.

Prove it: Produce a decision record selecting a rendering strategy for a given app profile, scored against criteria, with the ship faster default and the hardened variant both spelled out and the perf/cost consequences named.

Level 7, Framework, State, and Data Boundaries.

Capability: Evaluate framework, state architecture, and data fetching as one coupled system bounded by a performance budget; place every piece of state correctly on the local becomes lifted becomes context becomes store becomes server state spectrum; design cache/invalidation rules explicitly.

Cluster: Three tightly coupled choices evaluated together

Renovate a kitchen: pick cabinets first because you like the style, then discover the fridge doesn't fit the cabinet run, then discover the appliance layout needs a load bearing wall moved. Frontend teams do this constantly, pick React because everyone knows it, bolt on Redux when props get messy, bolt on React Query when the Redux thunks for server data become unmaintainable, and end up with three state systems that barely know about each other and a bundle that takes four seconds to parse on a mid tier phone. Evaluate performance budget first, framework second, state/data strategy third, in that order.

Teaching

The coupling runs through four concrete mechanisms. First, state primitives are framework specific (useState/context/useTransition in React vs. signals in Solid vs. stores in Svelte), if you need optimistic updates with rollback, you need to know your framework supports that pattern before you commit to a fetching strategy. Second, server state modeled as client state doubles your consistency problem: put a fetched order list in a Redux slice and you now have two sources of truth (the database and the slice) that you must manually keep in sync on every mutation, every invalidation, every remount, typically 30, 50% of a team's state management code, and still done imperfectly. Third, bundle size is a forcing function: a 200KB compressed budget doesn't fit React+Router+Redux+React Query plus your app code, the budget has to be set before you assemble the stack, not discovered as a violation afterward. Fourth, code split boundaries aren't free, every dynamic import is a waterfall (fetch becomes parse becomes execute becomes render), and a route split on a slow network can be a 1, 3 second blank screen you need to design a loading state for.

State placement is a spectrum, not a binary: local (useState, a UI toggle, one consumer), lifted (prop drilled to a common ancestor, sibling coordination, small trees), context (stable, low frequency, ambient values like theme/locale/auth identity, misusing it for high frequency state causes excessive re renders), client store (Zustand/Jotai/Redux, genuinely client owned shared state: wizard step, selection, optimistic UI), server state (TanStack Query/SWR/Apollo, anything fetched from a server and subject to staleness). The rule: state lives at the lowest point in the tree where all its consumers can reach it; the most common mistake is putting server data in a client store, the second most common is lifting everything into a global store "in case we need it later."

The server state trap, concretely: cancel an order without a server state library and you must manually update the Redux slice, handle optimistic rollback yourself, notice that another tab's cancellation left your store stale, and decide on remount whether to trust stale data or refetch and show a loading flash. A server state library gives cache invalidation, automatic deduplication of simultaneous requests, and first class optimistic updates with rollback as reusable, tested primitives instead of hand rolled reducer logic.

A performance budget ("TTI 3s on a Moto G4 on 4G") translates into a JS parse and execute ceiling (roughly 300, 500KB uncompressed for that target) that rules out heavy stack combinations unless you code split aggressively, or, for a strict budget, points you toward near zero runtime frameworks (Solid 7KB, Svelte near zero) or a zero JS approach entirely. For an internal tool on corporate laptops, the budget is permissive and React+Redux Toolkit+TanStack Query is fine. The budget is a constraint, not a preference, if the stack doesn't fit, you change the stack, not the budget.

Workflow: anchor the performance budget (target device, target metric, KB ceiling) becomes inventory every piece of state a concrete feature needs (what is it / who owns it / does it originate server side / how often does it change) becomes place each on the spectrum via the decision tree (originates from a server? becomes server state library; else consumed by 1 tree and stable/ambient? becomes context; else shared but volatile? becomes client store; else siblings in a small subtree? becomes lift; else becomes local) becomes design the cache contract per query key (stale time, what invalidates it, optimistic update path with explicit rollback) becomes map code split boundaries and their estimated sizes becomes only then select the framework against the budget (runtime size, ecosystem tax once routing/state/data libraries are added, hiring/longevity) becomes validate the whole thing coheres (does the framework support your placement decisions? do your stale times survive your code split boundaries without a loading flash on every navigation?).

Common failures: choosing the framework before the budget; modeling server state as client state (the Redux slice with FETCH ORDERS SUCCESS pattern, correct in a pre 2020 era, wrong now); a global store for everything "for consistency"; cache invalidation by intuition instead of a written table (a new mutation gets added and someone forgets to invalidate the right query key); code splitting at the wrong granularity (either one 800KB bundle or dozens of tiny waterfall inducing chunks); optimistic updates with no explicit onError rollback; and ignoring framework lock in within the ecosystem itself (the router and the rendering model are their own one way doors, separate from the framework choice).

Prove it: Design the state and data architecture for a non trivial feature: a diagram of where each piece of state lives and why, the fetching/caching strategy with invalidation rules, and a stated performance budget the framework choice must respect.

Level 8, Styling and Design System: Build vs Buy.

Capability: Evaluate styling strategy (runtime CSS in JS vs zero runtime vs utility first) on runtime cost, SSR compatibility, and theming ergonomics; evaluate a design system's total cost of ownership and governance burden; know when adopting an off the shelf system is the staff level move.

Cluster: Styling strategy as an architecture choice

A restaurant needs plates. Commission a ceramicist (perfectly branded, six months, $40,000) or buy from a supplier (functional, $800, available tomorrow) or buy and brand (a middle path). Most restaurants correctly buy plates; a rare few (Per Se, Noma) commission ceramics because the plate is the experience and they can maintain it. Most restaurants that commission plates regret it within a year. Design systems and styling strategies work the same way: the question is never "what's ideal in a perfect world" but "what's the minimum governed system that lets us ship at our scale without a dedicated design system team?"

Teaching

Styling sits on two orthogonal axes: when styles resolve (runtime vs. compile time) and how they're expressed. Runtime CSS in JS (styled components, Emotion) gives full dynamic theming and colocation but costs JS parse time ( 15, 30ms of scripting on low power Android before any paint), style recalculation on theme change, and real SSR/hydration complexity, the server must serialize the stylesheet into the HTML or you get a flash of unstyled content; it's flatly incompatible with React's streaming render (renderToPipeableStream) in some implementations. Zero runtime / compiled CSS in JS (vanilla extract, Linaria, Panda CSS, StyleX) keeps the CSS in JS authoring feel but extracts to static at build time, no runtime engine, full SSR/streaming compatibility, at the cost of losing arbitrary JS expression driven dynamic styles (you fall back to CSS custom properties for theming). Utility first (Tailwind) composes atomic classes directly in markup, tree shaken to only what's used, near zero unused CSS, predictable specificity, excellent SSR compatibility, no runtime, at the cost of markup verbosity and a token layer that lives in config rather than CSS variables. Plain CSS/CSS Modules is underrated: zero runtime, full SSR compatibility, no special tooling, and a well structured cascade can be highly maintainable.

Separately, decide what you build: build from scratch (every component, your own token schema, your own a11y, your own docs, 12, 36 person months before production grade, before maintenance); adopt headless/unstyled primitives (Radix UI, React Aria, Ariakit, fully accessible, keyboard navigable behavior with zero visual opinion, so you bring your own styling, the standard move when you need bespoke visuals but can't reimplement focus trapping and ARIA from scratch); extend a pre styled library (shadcn/ui on Radix, Chakra, Mantine, Ant Design, ship a polished UI day one, but risk the escape velocity problem: once your product diverges from the library's opinions, you fight its CSS specificity on every feature); adopt a full design system (MUI, Spectrum, fine for low differentiation internal tools, wrong for a consumer product where the UI is the brand).

Total cost of ownership is the staff level framing, not "how long to build v1" but "what does this cost to maintain over three years, including everything indirect." Bespoke systems hide cost in ongoing a11y audits, doc maintenance, consumer migration friction on API changes, and design engineer sync overhead per new component (commonly underestimated 2, 4x on initial build alone). Adopted systems hide cost in upstream breaking change migrations (major version bumps are routinely multi week efforts at scale), the escape velocity tax, and shipping a library you only use 30% of if it can't tree shake.

Governance burden is the hidden weight of "build" that teams systematically underweight: a design system is a product with a release cadence, a deprecation policy, a contribution model, and someone who owns accessibility, not a library you write once. If you can't name the owner, release cadence, and breaking change communication plan before you start, you're building a component dumping ground with no owner, not a design system.

Workflow: establish non negotiables (SSR/streaming required rules out most runtime CSS in JS; bundle budget rules out heavy engines; a11y compliance level rules out untested primitives) becomes map visual differentiation need (does the UI need to look like us, or just work well?) becomes estimate real TCO in person weeks per option, honestly (if you've never built a fully accessible Select with keyboard nav, budget two weeks for that component alone) becomes name the required governance model for any "build" option becomes run the reversibility filter (styling strategy is a one way door, migrating a large codebase off runtime CSS in JS is multi month with no automated path) becomes make the call and write the decision record with the TCO comparison and revisit triggers.

Common failures: conflating "we have a component library" with "we have a design system" (the latter requires governance; the former is just reusable code); choosing styling strategy on developer experience feel alone, discovering the SSR incompatibility six months into a streaming migration; building a design system with no dedicated team (it will always lose to feature work deadline pressure and fragment into N variants of Button within 18 months); adopting a full pre styled library for a product needing high visual differentiation and then fighting it with everywhere; attempting a big bang styling migration instead of "migrate on touch" with a tracked kill date; overcomplicating theming with a JS engine when CSS custom properties toggled by a attribute would work with zero runtime cost and every styling strategy; and treating accessibility as a post launch phase (budget it into the TCO explicitly, headless primitives make it the default rather than the retrofit).

Prove it: Write a build vs buy decision record for a design system plus a styling strategy choice, including a total cost of ownership comparison and the ongoing operational/governance burden of each option.

Level 9, System Boundaries: Monolith, Micro Frontends, and Where Auth Lives.

Capability: Reason from first principles about the highest blast radius structural decisions, place system boundaries by team topology (not by trend), and place auth by threat model and session management strategy (not by tutorial default).

Cluster: The highest blast radius structural choices

One kitchen feeds every table when a restaurant opens, the head chef knows every ticket, expediting is a conversation. As it grows, stations (sushi, raw bar, dessert) start finishing plates independently; now you need a shared pickup window, a routing signal for whose ticket is whose, a shared check system, and rules about cross contamination. When it works, it's extraordinary; when the dessert station changes its ticket format without telling the sushi bar, service grinds to a halt at 7pm Saturday. Split when teams are already split. Don't split to solve a coordination problem, you'll create three new ones.

Teaching

Conway's Law (Melvin Conway, 1968) isn't a warning, it's physics: you cannot sustainably build a boundary that cuts across a team boundary, because every touch of that seam demands coordination, and coordination that's slow enough gets shortcut, and the seam rots. The Inverse Conway Maneuver (Team Topologies, Skelton & Pais) says: if you want a target architecture, reorganize the teams to match it first, then let architecture follow, most architects get this backwards, drawing the diagram and then complaining teams don't fit it.

Composition sits on a spectrum, not a binary: monolithic SPA (one deployable, one pipeline, low ops cost, high coordination cost as team count grows); route level code splitting in one shell (often mis marketed as micro frontends, it's really a modular monolith with dynamic imports; good for 2, 4 teams on one product); build time composition via versioned packages (independent authoring, shell still must rebuild to pick up changes, decouples ownership without decoupling deploy cadence); runtime composition via Module Federation (Webpack 5+/Vite/Rspack, a host consumes remotes resolved at runtime, true independent deployability, at the price of runtime version negotiation risk, a fetch the manifest first load cost, and a genuine distributed systems problem in the browser: a remote can be down or at the wrong version); iFrame composition (hard sandbox, postMessage only communication, poor performance, right for strict tenant isolation, rarely right for a first party split); edge side/server driven assembly (the shell is assembled at the edge or a BFF from independent upstream fragments, the browser never knows about the split, solving the version mismatch problem at the cost of server infrastructure).

The operational tax of any split is real and permanent: a contract to maintain (the host/remote interface is now a public API, break it silently and you break production), a new failure mode (a remote failing to load needs loading/error/fallback states you previously didn't), an observability gap (a remote's error shows up in the host's tracker with a differently minified stack trace), a shared dependency problem (two Reacts loading because version ranges didn't overlap, extremely hard to diagnose), and deployment choreography (ordered deploys become a full time job past a handful of remotes). The break even point is roughly three plus teams, each on independent cadences, each owning a genuinely distinct product surface, each willing to invest in shared infrastructure. Below that, a modular monolith with strong internal boundaries wins.

Auth placement is one of the highest stakes decisions on the board because authentication ("who are you") and authorization ("what can you do") can be placed separately and each placement carries a different threat model. Client only auth (JWT decoded/checked in the browser) is not enforcement, JavaScript is attacker controlled territory, DevTools can delete a route guard, and an XSS bug can exfiltrate a token straight out of localStorage; it should only ever be UX polish layered on top of real server side enforcement. A BFF with HttpOnly session cookies is the most defensible model for first party apps: the browser holds a cookie it cannot read, so XSS can't exfiltrate what JavaScript can't access, and CSRF is mitigated via SameSite, the cost is needing a server layer at all. Edge middleware auth validates a session before the origin is even hit, pushing enforcement geographically close to the user, great for protecting whole route prefixes and fast redirects, poor for fine grained authorization requiring database lookups. API gateway auth solves backend enforcement (never trust the client for authorization) but doesn't solve where the frontend safely stores its token. The practical composite most apps land on: HttpOnly cookies via a BFF or auth proxy, validated at the edge for fast redirects, enforced again at every API call, with client side checks reserved for UX only.

In a micro frontend split, auth becomes a composition problem too: a shared auth service issuing a root domain scoped HttpOnly cookie (cleanest, every remote validates independently, no cross remote messaging needed) beats shell owned auth passed via props/context (the shell becomes a single point of failure the whole app blocks on) beats per remote auth (users log in repeatedly, almost always wrong for anything presenting as one product), with SSO via identity federation (Okta/Auth0/Azure AD, each remote validating independently against a JWKS endpoint) as the mature org answer.

Workflow: map the actual team topology before touching any architecture diagram (who owns what surface, what cadence, what current friction) becomes identify natural seams (a line where ownership, cadence, and minimal well defined cross seam state all align, if no such line exists, you have a monolith needing better module boundaries, not an MFE problem) becomes price the split explicitly (contract versioning, new failure modes, shared dependency matrix, deployment choreography, observability) becomes price the alternative of just improving module boundaries in the monolith (cheaper for most teams up to 40 engineers on one product) becomes apply the reversibility test (a runtime composition MFE split is a one way door, recombining remotes later is a multi quarter project) becomes site the auth model explicitly becomes write the boundary decision record with team topology as a first order input, not a footnote.

Common failures: splitting because it "feels like the right scale" rather than because teams are already split (size is not the criterion, team topology is); storing tokens in localStorage (XSS exploitable by any script on the page, including third party analytics and chat widgets); a platform team owning a shell that product teams must file tickets against, replacing a release train bottleneck with a ticket queue bottleneck; ignoring shared dependency version drift between remotes; enforcing auth only client side; and drawing the MFE split before the host/remote contract is defined at all.

Prove it: Produce a boundary decision record that places auth and chooses a composition model (monolith/MFE/federation) justified primarily by team topology and blast radius, with the operational cost of the split made explicit.

Level 10, Architect Level Judgment: Sequencing, Defending, and Revisiting the Whole Portfolio.

Capability: Compose all individual decisions into one coherent architecture whose dial positions reinforce each other; sequence by reversibility and dependency; defend the whole with evidence to skeptical stakeholders; set measurable triggers to revisit the portfolio honestly as reality shifts.

Cluster: Composing individual decisions into a coherent architecture

A jazz ensemble: each musician's individual choices (tempo, phrasing, volume) can be locally excellent, but mastery is listening to each other so every choice serves the whole. A drummer playing complex patterns against a pianist's sparse chords isn't demonstrating skill, they're demonstrating a failure to listen. Every earlier level in this guide taught one instrument in isolation; this level is learning to conduct the ensemble.

Teaching

Decisions are never actually independent: rendering strategy constrains framework choice (heavy streaming SSR eliminates frameworks with poor server side stories); framework constrains state/data design (React's unidirectional flow makes some patterns awkward that a signals based framework wouldn't be); state design constrains styling (headless UI components that own their own state need a styling layer that coexists with that encapsulated logic); styling and framework together constrain the monolith vs MFE call (a shared runtime CSS in JS injection order across independently deployed remotes is an invisible coupling that shows up as z index wars and flash of unstyled content in production); system boundary constrains auth placement (split into MFEs or a multi service backend and a single Next.js middleware auth check no longer works, you now need a gateway or shared session service); and all of it is constrained by org structure, because Conway's Law applies to the whole portfolio, not just the boundary decision, your framework choice is a team interface, your state model is a coordination protocol, your design system governance is an organizational decision wearing a technical disguise.

The portfolio has a topology: decisions differ in reversibility (Level 4) and in how many other decisions they constrain. The canonical failure, "we have to rewrite everything", comes from violating the natural dependency order: picking a high coupling, one way door decision (framework) before clarity exists on what constrains it (rendering requirements), then discovering months later the chosen framework can't do SSR well when SEO suddenly matters. The correct sequence, most constraining/least reversible first: org structure and team topology becomes system boundary becomes auth placement becomes rendering strategy becomes framework becomes state and data design becomes styling approach becomes design system build vs buy. Evaluate within each layer with the Level 3 method, but get the order right first.

Dial coherence (Level 5's dial, applied to the whole set): a coherent portfolio's dial positions cluster around one shared center of gravity, two or three criteria and constraints that most decisions can be explained by reference to ("we're an early stage B2C app optimizing perceived performance and iteration speed" is one center of gravity; "we're a regulated fintech optimizing audit traceability and WCAG AA, with velocity secondary" is a different one). A portfolio where rendering is dialed to maximum robustness, framework to maximum velocity, state design back to maximum robustness, and styling to maximum velocity is incoherent, it can't be explained in one sentence, reviewers sense it even without articulating why, and its maintenance burden ends up higher than either a fully robust or fully velocity portfolio would produce.

Revisit triggers, not review schedules. "We'll revisit the framework choice in Q3" is almost always wrong, because decisions should reopen when conditions change, not when a calendar date arrives. A trigger is a specific, measurable condition ("revisit the monolith boundary when any single team owns more than 40% of the surface area"; "revisit CSR if organic search becomes a top 3 acquisition channel"; "revisit the buy vs build design system call if our Radix customization patch set exceeds 2,000 lines") written at decision time by the person with the most context, so future maintainers inherit the trigger without reconstructing the reasoning. When a trigger fires, rerun the full Level 3 evaluation method fresh, the original choice may survive, or it may not; either is fine, because the point is deliberate revisiting instead of crisis driven rewriting.

Workflow for the capstone dossier: (1) write three sentences establishing the center of gravity, what's optimized for, what's non negotiable, what's explicitly deprioritized; (2) enumerate every decision domain in topological order, one sentence each, which surfaces conflicts immediately; (3) write a one page ADR per decision (context, options, decision, dial position, revisit trigger); (4) audit the full stack for coherence, for every adjacent pair, does the later decision respect the earlier one's constraints, do dial positions cluster, are triggers actually measurable?; (5) name the single highest risk assumption in the whole portfolio, the one that, if wrong, forces the most decisions to reopen simultaneously, stated plainly rather than hidden, because naming it builds reviewer trust rather than undermining it; (6) write a two to five minute spoken defense narrative: center of gravity (30s) becomes the most irreversible decisions in topological order and why (60, 90s) becomes the highest risk assumption and its trigger (30s) becomes an explicit invitation for objections, naming where you expect pushback and what would change your mind (30s); (7) publish the dossier alongside the code, wire the triggers into your actual monitoring/OKR tooling, and when a decision changes, update its ADR in place rather than starting a fresh document, preserve the history.

Common failures: defending specific choices instead of the reasoning behind them (a reviewer challenging your framework pick should meet criteria and tradeoffs, not defensiveness, if you can't say what would change your mind, you're defending a choice, not a position); scattered dial positions with no coherent story (reviewers sense incoherence even unarticulated); revisit triggers that are feelings, not metrics ("when the codebase gets too complex" is not monitorable, "when time to first PR for new engineers exceeds 3 weeks" is); writing ADRs after the team already committed, turning them into archaeology that omits the seriously considered alternatives; treating the dossier as a one time artifact instead of a living document someone owns; and topology inversion, picking the exciting, concrete decision (framework) before the org structure and system boundary clarity that should have constrained it.

Prove it: Write and defend a complete architecture decision dossier for a real or realistic product, coherent decisions across every domain, each with dial position, ADR, and a named revisit trigger, and present its rationale as you would to an architecture review.

Glossary.

ADR (Architecture Decision Record), A structured document capturing one significant decision: context, options considered, decision, consequences, and a revisit trigger; versioned alongside the code it governs, numbered sequentially, never deleted (only superseded).

Architecture decision, A choice about structure, technology, or constraints that is expensive to reverse and shapes all subsequent work; the distinguishing quality is that it creates path dependencies.

Auth placement, The layer responsible for enforcing authentication/authorization: client, edge, BFF, or API gateway. Determines latency, security surface, and which teams can change it.

Backend for frontend (BFF), A server side adapter purpose built for a specific frontend client; aggregates, reshapes, and secures data, and can own the session so tokens never reach the browser.

Binding constraint, A requirement that eliminates an entire class of solutions before evaluation begins, regardless of how well those solutions score elsewhere.

Blast radius, The maximum scope of harm if a decision turns out wrong, estimated across surface area, coupling, and external commitment.

Build vs buy, Whether to construct a capability in house or adopt an existing library/SaaS/OSS solution; "buy" trades customization for speed, "build" trades time for exact fit control.

Bundle budget / performance budget, A hard ceiling on JS/CSS payload (or a broader metric like TTI/LCP) that triggers a build failure or review gate if exceeded; a forcing function against silent performance decay.

Cache invalidation, Marking cached data stale or removing it so fresh data is fetched; notoriously hard because the system must know when, which, and who without over or under invalidating.

Client side rendering (CSR), Server sends a mostly empty shell; the browser executes JS to construct the DOM. Simple deployment, slow FCP, poor SEO without extra tooling.

Code splitting, Dividing a JS bundle into chunks loaded on demand rather than all at once; a prerequisite for respecting a bundle budget as an app grows.

Context, A mechanism for passing data through a component tree without prop drilling; appropriate for low frequency, broadly needed values, misused for high frequency state.

Conway's Law, Systems mirror the communication structure of the organizations that build them; architecture decisions must account for, or deliberately reshape, team topology.

CSS in JS, Expressing styles as JS objects/template literals colocated with component logic; runtime variants add JS overhead, zero runtime variants extract to static CSS at build time.

Data fetching, The pattern by which a frontend retrieves data: fetch on render, fetch then render, render as you fetch, or server side fetching; determines perceived latency and cache strategy.

Debt ledger, A tracked list of deliberate technical debt items, each with what was deferred, why, the cost if unpaid, and a pay down trigger.

Decision matrix, A table scoring candidate options against weighted criteria; makes tradeoffs explicit and auditable, but the weights themselves embed assumptions that must be stated separately.

Decision record, See ADR.

Deliberate debt, Technical debt incurred knowingly with a documented repayment plan; contrast with accidental/reckless debt, which accumulates through ignorance or haste.

Design system, A governed product (tokens, components, documentation, versioning, ownership) enabling consistent interfaces across teams; distinct from a mere component library, which lacks the governance layer.

Design tokens, Named, platform agnostic variables encoding atomic visual decisions (color, spacing, type scale), compiled into CSS custom properties or platform specific constants.

Edge rendering / edge compute, Executing rendering or auth logic at CDN edge nodes near the user; reduces TTFB but constrains the runtime environment.

Framework lock in, The degree to which adopting a framework makes migrating away prohibitively expensive; not inherently bad, but a long term commitment that should be acknowledged explicitly.

Hardening, Post functional completeness work making a feature production safe: error boundaries, rate limiting, validation, a11y compliance, monitoring, load testing.

Hydration, Attaching JS event listeners and framework state to already delivered server rendered HTML; a "double render" cost that partial/progressive hydration exist to reduce.

Incremental static regeneration (ISR), Pages pre rendered statically but individually regenerated in the background after a TTL or on demand signal; CDN performance with eventual freshness.

Independent deployability, The property that one team can build, test, and release its portion of a system without coordinating with others; the central promise (and cost) of micro frontends.

Islands architecture, A page delivered as mostly static HTML with isolated, independently hydrated interactive "islands"; most of the page ships zero JS.

Lifted state, State moved from a child to a common ancestor so siblings can share it; motivates a store/context/server state solution once lifting spans too many levels.

Micro frontends, Independently owned, developed, and deployed vertical slices of a frontend, typically aligned to product domains; team autonomy traded for shared dependency and integration testing complexity.

Module federation, A Webpack(/Vite/Rspack) feature letting a bundle expose/consume modules from other independently deployed bundles at runtime; the primary mechanism enabling runtime MFE composition.

Monolithic SPA, An entire frontend compiled into one deployment unit and rendered client side; simple early, harder to scale across teams as it grows.

MVP cut, The decision about which functionality to exclude to ship sooner; only safe if the exclusion doesn't require undoing architectural decisions made for the MVP.

Observability, The degree to which a running system's internal state can be inferred from logs, metrics, and traces; designed in, not bolted on.

One way door, A decision effectively irreversible once made, where undoing it costs enough (migration, data loss, broken contracts) that the team will likely live with it indefinitely.

Operability, The ease with which a system can be deployed, monitored, scaled, and debugged by the team running it.

Partial hydration, Hydrating only the interactive components on a page, leaving static parts with zero JS runtime cost.

Proof of concept (PoC), A minimal, throwaway implementation validating technical feasibility; explicitly not production code, distinct from a spike (which targets one falsifiable question) and an MVP.

Quality attributes, Non functional requirements (performance, availability, security, maintainability, testability, accessibility, scalability) that compete with each other and must be explicitly prioritized.

Reversibility, The ease with which a decision can be undone; a spectrum from trivial (renaming a CSS class) to practically irreversible (migrating off a framework with thousands of usages).

Revisit trigger, A pre defined, measurable condition that, when met, signals a past decision should be re evaluated; converts a point in time decision into a living one.

Second order effects, Consequences that arise from a decision's interaction with the broader system over time, not from the decision directly; often more consequential than the first order outcome.

Server state, Data originating on the server, fetched asynchronously, requiring synchronization with the server's authoritative copy; conflating it with local UI state is a leading cause of stale data bugs.

Server side rendering (SSR), The server generates complete HTML per request, then the client hydrates it; improves TTFB/SEO/perceived load at the cost of per request compute and hydration overhead.

Session management, The strategy for creating, storing, validating, and expiring an authenticated session (stateful server sessions, stateless JWTs, or a hybrid); affects scalability, revocability, and attack surface.

Spike, A time boxed (1, 3 day) investigation into a risky unknown, producing knowledge rather than shipped code; answers exactly one falsifiable question.

State colocation, Keeping state as close as possible to the components that use it; violating it (storing everything globally) creates invisible coupling across the app.

Static site generation (SSG), HTML generated at build time and served as static files; fastest possible TTFB and simplest hosting, but content is only as fresh as the last build.

Store, A dedicated, centralized state container shared across many components (Redux, Zustand, Pinia); excels at genuinely cross cutting client state, overused when applied to local UI state.

Streaming SSR, Sending HTML in chunks as they become ready rather than waiting for the full render; lets fast content render while slow content is still being computed.

Team topology, The deliberate design of team structures and interaction modes (Skelton & Pais) to optimize delivery flow; provides the vocabulary for matching org structure to desired architecture.

Technical debt, Accumulated cost of past shortcuts and deferred improvements; inevitable, and the goal is to make it visible, deliberate, and managed rather than invisible and compounding.

Time to first byte (TTFB), Elapsed time from request to first response byte; a leading indicator of server/network performance, directly shaped by rendering strategy and edge vs. origin placement.

Total cost of ownership (TCO), The full lifetime cost of a technology choice, including implementation, licensing, hosting, maintenance, upgrades, and migration risk, countering the bias toward "free" or "cheap" options that carry large hidden burdens.

Two way door, A decision reversible cheaply if wrong; should be made quickly and with less deliberation to preserve velocity.

Undifferentiated heavy lifting, Infrastructure every company must do but that provides no competitive advantage (auth, logging, CI/CD, DNS); the case for aggressively buying/using managed services for it.

Utility first CSS, Composing styles from small, single purpose classes applied directly in markup (Tailwind); eliminates dead CSS accumulation and naming decisions at the cost of markup verbosity.

Weighted criteria, Evaluation criteria assigned numerical weights reflecting relative importance; the act of arguing about weights is often more valuable than the resulting score.

Zero runtime CSS, CSS in JS authoring that extracts to static CSS files at build time, producing no JS runtime overhead (Linaria, vanilla extract, StyleX); dynamic styles must be expressed via CSS custom properties.


Part 5. What Architecture Decision Is.

What Counts as an Architecture Decision.
The map before the territory: learn to name the recurring frontend decisions and separate the ones that are expensive to undo from the ones that are cheap, because that separation determines how much rigor each decision deserves.

Tier: Beginner Lesson handle: A one page inventory of the live frontend decisions in an existing app, each tagged as architecture level vs implementation level with a one line reason.

Intuition.

Imagine you are renovating a house. Some decisions are load bearing: which walls to remove, where to run the new electrical panel, whether to move the staircase. Get those wrong and you are not patching drywall, you are pouring a new foundation. Other decisions are finishing work: paint color, cabinet hardware, light fixtures. Wrong calls there cost an afternoon and a trip to the hardware store.

Frontend engineering has exactly this split, and most developers spend years not making it explicitly. They treat every decision with the same level of care, or more commonly, the same lack of care, because everything looks like code. The wall load question and the paint color question both arrive as a GitHub issue or a Slack thread, and they get the same ten minute treatment.

The cost of that conflation is asymmetric. Swapping a paint color is a Saturday. Moving a load bearing wall is three weeks, a structural engineer, and a permit. In frontend terms: renaming a CSS class is a grep and replace. Migrating your entire client side state to a server side rendering model is a multi month rewrite that touches every route, every data fetch, every test, and every deployment pipeline.

The first skill of a staff level frontend engineer is not knowing which option is better. It is knowing, before picking, which category of decision you are making, so you calibrate the effort spent deciding, the documentation you leave behind, and the care you take when executing.

This lesson gives you the map. Every subsequent lesson in this guide navigates a specific territory on that map. You cannot use the later lessons well if you are not sure whether the decision you are facing is on the map at all, or whether it belongs to the cheaper finishing work category that you can simply ship and revisit.

What's Actually Happening.

The decision surface.

A frontend application is not a monolith of custom logic. It is a set of recurring, nameable decision domains, categories of choices that every non trivial frontend must make, where each domain has a small vocabulary of competing options and a set of tradeoffs between them.

The core decision domains are:

This list is not exhaustive, but it covers the decisions that staff engineers are most often asked to make or review, and the ones most likely to create multi month pain if chosen carelessly.

Architecture level vs implementation level.

Within each domain, some choices are architecture level and others are implementation level. The distinction rests on two axes:

Reversibility, how much work does it take to change this decision later? A decision is architecture level if reversing it requires touching many files across many layers, retraining team members, replacing infrastructure, or negotiating new third party contracts. An implementation level decision is reversible by one engineer in one afternoon without touching anything outside a bounded module.

Blast radius, if this decision turns out to be wrong, how much of the system does the wrongness contaminate? An architecture level decision with a wide blast radius means a bad call propagates into the component library, the test suite, the CI pipeline, the deployment topology, and the onboarding docs. An implementation level decision with a narrow blast radius means the wrongness is contained: one file, one feature, one service.

Here is how that plays out concretely in the styling domain:
Architecture level: choosing CSS in JS (runtime) as your styling system. This choice couples your bundle size to your component tree, constrains your SSR strategy (runtime CSS in JS needs the style extraction pipeline plumbed into the server renderer), shapes your design token architecture, and makes it very difficult to migrate later without rewriting every styled component. That is wide blast radius and low reversibility.
Implementation level: choosing whether the component's hover state uses or. Both are within the styling system you already chose. Changing it is a one line diff. That is narrow blast radius and high reversibility.

The same axis applies in every domain. Choosing React is architecture level. Choosing whether to use useCallback in a particular component is implementation level. Choosing GraphQL with a client side normalized cache is architecture level. Choosing whether a particular query uses or fetch policy is implementation level (usually).

Second order effects.

What makes architecture decisions genuinely hard, and worth naming explicitly, is that they produce second order effects: consequences that do not appear immediately but propagate through adjacent decisions over time.

Choosing React Server Components as your rendering strategy does not just affect how HTML is delivered. It constrains your state management options (no client side stores in server components), changes your mental model for data fetching (every async in a server component becomes a sequential waterfall unless you use Promise.all deliberately), alters how you structure your component tree, and pushes you toward a build toolchain that supports React's transform pipeline. Each of those cascades further. The second order effects are often more consequential than the first order outcome.

Naming architecture decisions explicitly, and tagging them in a decision record, creates the forcing function to think through at least one level of second order effect before committing. That is the purpose of the inventory artifact at the end of this lesson.

Vocabulary of tradeoffs.

Before you can evaluate an architecture decision, you need four precise terms. Imprecise vocabulary leads to vague comparisons. Vague comparisons lead to picking the familiar option.

Cost, the resources (time, money, cognitive load, team velocity) consumed by making and living with a decision, including the switching cost if the decision turns out wrong. Cost has two components: the upfront implementation cost and the ongoing maintenance cost.

Constraint, a hard boundary that a decision must stay inside. Constraints are non negotiable. "We cannot ship JavaScript larger than 150 KB to the initial page load because our primary users are on 3G connections in Southeast Asia" is a constraint. "We prefer TypeScript" is not a constraint, it is a preference. Distinguishing them matters because violating a constraint is not a tradeoff, it is a failure mode.

Criterion, a variable that a decision should optimize for, with a direction (more or less) and ideally a threshold. "Time to First Byte under 200 ms" is a criterion. "Developer experience" is not a criterion until it is made measurable: "a new engineer can ship a feature end to end in their first week." Criteria are what you weigh when comparing options.

Second order effect, a consequence of a decision that does not appear in the immediate outcome but emerges through the interaction of the decision with adjacent systems over time. Second order effects are the main reason architecture decisions are hard to reverse: by the time the second order effect becomes visible, ten other decisions have been made that depend on it.

The Workflow (copy this).

This is the procedure for tagging any decision you encounter in the wild as architecture level or implementation level. Run it whenever you face a non trivial technical choice. It takes five to ten minutes.

Step 1: Name the decision domain.
Which of the core domains does this choice belong to? (Rendering, framework, state, data fetching, styling, build, auth, topology.) If it does not fit any of them cleanly, note that, it may be a cross cutting concern or a new domain worth naming.

Step 2: State the choice explicitly.
Write down the two or more options you are actually comparing. "Should we use CSS Modules or Tailwind?" not "how should we handle styling?" Vague questions produce vague answers. The choice needs to be specific enough that you can imagine having made each option and living with the consequences.

Step 3: Estimate reversibility.
Ask: "If we pick option A today and realize in six months it was wrong, what does the migration to option B look like?" Count the files, the layers, the coordination required, the external dependencies that would need to change. If the migration is bounded, one module, one team, one sprint, it is probably implementation level. If it fans out across the codebase, routing, components, tests, CI, deployment, it is architecture level.

Step 4: Estimate blast radius.
Ask: "If this decision turns out to be wrong, which parts of the system does the wrongness touch?" Draw a rough system map and circle what gets contaminated. If the circle is small and self contained, it is probably implementation level. If the circle covers multiple teams, the design system, the server infrastructure, and the onboarding docs, it is architecture level.

Step 5: Tag the decision.
Use one of three tags:
A, Architecture level. Low reversibility and/or wide blast radius. Deserves explicit criteria, comparison of options, and a written decision record.
I, Implementation level. High reversibility and narrow blast radius. Ship the reasonable choice, document it in a code comment if the reasoning is non obvious, move on.
B, Borderline. The decision has characteristics of both. Treat it as A but timebox the evaluation to one hour rather than a full decision making session.

Step 6: Name one second order effect.
For every decision tagged A or B, name one consequence that will not appear immediately but will emerge later through interaction with an adjacent system. You do not need to resolve it now, just name it. This habit builds the muscle for the deeper evaluation work in later lessons.

Produce the Artifact.

The proof artifact for this rung is a one page frontend decision inventory for a real app you have access to, ideally an app you work on, but a public open source project works if not.

Here is the template. Fill in one row per decision domain. You will have at least eight rows (one per domain), and may have more if your app has made multiple distinct choices within a domain (for example, a mix of SSR and SSG for different route types).

Worked example.

Here is a filled example for a hypothetical e commerce storefront built on Next.js 14 with the App Router.

Notice a few things about this example:
Most decisions in a live app are tagged A. That is expected. Frontend apps make a lot of load bearing choices early, often without realizing they are load bearing.
The one I tag (module topology) is I specifically because of the team's current size. If the team grew to four independent squads shipping separate features, this would flip to A overnight. Context matters.
The "one second order effect" column is often where the most useful insight lives. The observation that RSC prevents client side state in the same component tree is the kind of thing that bites teams six months in. Writing it down during the inventory is the first step to anticipating and designing for it.

When you fill out your own inventory, do not try to be exhaustive or perfect on a first pass. The goal is to build the habit of seeing the decision surface explicitly. A complete inventory with some uncertain tags is better than a perfect one that never gets written.

Pitfalls.

Pitfall 1: Treating every decision as architecture level.

Some engineers, after learning about blast radius and reversibility, swing to over tagging. Everything becomes A. The result is paralysis: every small choice triggers a full evaluation session, design docs, and stakeholder reviews. That is not the goal.

The fix: Apply the reversibility test rigorously. Ask the six month migration question. If you can describe the reversal in two sentences and it takes one afternoon, it is I. Ship it.

Pitfall 2: Treating every decision as implementation level.

The opposite failure is more common, especially in teams without senior guidance. Engineers who have not been burned by a bad architecture call tend to treat everything as a detail. "We'll change it if we need to." The result is a codebase where load bearing walls are distributed randomly, and every refactor turns into a three month project.

The fix: Whenever you hear yourself or a teammate say "we can always change this later," ask the migration question explicitly. How many files? How many layers? What else would have to change? Name the blast radius out loud.

Pitfall 3: Naming the domain but not the specific choice.

"We made a state management decision" is not useful. It tells you nothing about what was decided, why, or what it forecloses. Domain names are categories, not decisions.

The fix: Always complete the sentence: "We chose specific option in domain because criterion." The "because" is load bearing, it is what distinguishes a decision from a default.

Pitfall 4: Confusing constraints with preferences.

Teams routinely treat preferences as constraints, which makes options appear non negotiable when they actually are. "We have to use React because everyone knows it" is a preference masquerading as a constraint. It forecloses the evaluation before it starts.

The fix: For every constraint in your inventory, ask: "What happens if we violate this?" If the answer is "someone would be unhappy" or "it would be harder to hire," that is a preference or a cost, not a constraint. True constraints have concrete failure modes: "we violate our SLA," "we fail the security audit," "we cannot ship to the App Store."

Pitfall 5: Skipping the second order effect column.

The second order effect column is the one most teams skip, and the one with the highest return on the five seconds it takes to fill in. The second order effects are precisely what turns a reasonable architecture choice into a regretted one three years later.

The fix: For every A and B tag, spend sixty seconds asking: "What else does this touch? What decision will we make next that this choice will constrain?" Write it down even if it is uncertain. Uncertainty is fine. Silence is not.

Pitfall 6: Producing the inventory once and treating it as final.

An inventory is not a snapshot of eternal truth. It is a snapshot of the choices made and their context at a point in time. Team size changes. Traffic patterns change. New framework versions change the reversibility calculus. An inventory that is never revisited goes stale and misleads.

The fix: Treat the inventory as a living document. Put a review date on it, quarterly is usually right for a growing team. Tag decisions that are approaching their review threshold (for example, "Revisit if team grows past 10 engineers").

Terms Used.
Architecture decision, a technical choice that is expensive to reverse, has a wide blast radius if wrong, and constrains other decisions made after it.
Implementation decision, a technical choice that is cheap to reverse, has a narrow blast radius, and can be changed without touching adjacent systems.
Decision domain, a recurring category of frontend choices (rendering, framework, state, data fetching, styling, build, auth, topology) that every non trivial application must address.
Reversibility, the effort required to undo a decision after it has been made and lived with. Architecture decisions are low reversibility; implementation decisions are high reversibility.
Blast radius, the scope of contamination if a decision turns out to be wrong. Architecture decisions have wide blast radius; implementation decisions have narrow blast radius.
Cost, the resources (time, money, cognitive load, team velocity) consumed by making and living with a decision, including upfront implementation cost and ongoing maintenance cost.
Constraint, a hard boundary that a decision must stay inside, with a concrete failure mode if violated. Distinguished from a preference, which is negotiable.
Criterion, a variable that a decision should optimize for, ideally with a direction and a measurable threshold. Criteria are what you weigh when comparing options against each other.
Second order effect, a consequence of a decision that does not appear immediately but emerges over time through interaction with adjacent systems. The main reason architecture decisions are hard to reverse.
Decision inventory, a structured list of the architecture and implementation decisions active in a codebase, each tagged with its level, reason, and second order effects.

Going Deeper.

On reversibility as a decision making framework.

Jeff Bezos's "two way door / one way door" distinction is the most cited framing of this idea in product development. The core insight, that irreversible decisions deserve more process than reversible ones, applies directly to frontend architecture. See his 2015 Amazon shareholder letter for the original framing (it is short and worth reading directly).

On second order thinking.

Howard Marks's memo "Now It's All Bad" (Oaktree Capital, 2020) is the clearest articulation of second order thinking in an investment context, but the framework transfers directly to engineering. The question is always: "And then what?" Engineering decisions that look locally correct often look regrettable when you ask that question twice.

To practice the inventory.

Take any open source Next.js or Remix starter (the official templates on GitHub are good) and run the inventory procedure against it. Starter templates are particularly instructive because their default choices are often made for the average case, which may not match your actual constraints. Every place where the starter's default is wrong for your context is a place where an architecture decision deserves explicit revisiting.

Bridge to the next rung.

You can now see the decision surface and tag choices by level. The next problem is: once you know you are facing an architecture decision, what do you optimize for? Lesson 2, Surfacing the Real Criteria and Constraints, takes the inventory you just built and shows you how to extract explicit, weighted, measurable criteria from the messy human context that surrounds every real architecture brief. Most bad architecture choices come not from picking the wrong option but from optimizing for an unstated or wrong criterion; Lesson 2 is the antidote.


Part 6. Criteria Constraints And Context.

Surfacing the Real Criteria and Constraints.
Know what you are optimizing for before you pick anything: Most bad architecture decisions come from optimizing for the wrong criterion, not from picking the wrong tool.

Tier: Beginner Lesson handle: Write a weighted criteria sheet for one concrete project, each criterion with a weight, a source, and how it would be measured, and identify the single binding constraint.

Intuition.

Imagine you are helping someone buy a car. They hand you a one page description: "I need something reliable for getting to work and back, I have two kids, and I try to keep expenses down." You could spend an hour comparing sedans on horsepower. But then they mention, almost in passing, that they live on a dirt road that floods in spring. That one detail, the road, is the binding constraint. Everything else is secondary. A sedan with great fuel economy fails immediately; you are now shopping for ground clearance first and everything else second.

Frontend architecture briefings read exactly like that car description. The stated goals are vague and friendly ("fast, reliable, easy to maintain"). The binding constraint is usually buried in a subordinate clause, delivered as an aside in a meeting, or not stated at all, it lives in someone's head as an obvious assumption. The entire discipline of surfacing criteria and constraints is the art of finding the dirt road before you start comparing cars.

The flip side is equally important: not every goal is a constraint. "We want it to be fast" is a goal. "Our SLA requires a Lighthouse performance score above 85 on a simulated 4G connection, or the contract gets reviewed" is a criterion with a source, a threshold, and a measurement method. Most teams operate on goals. Staff engineers operate on criteria.

What's Actually Happening.

When you receive an architecture brief, whether it is a PRD, a Slack message, or a hallway conversation, it contains several overlapping types of information that are easy to conflate.

The four sources of requirements.

Every frontend requirement originates in one of four places:

1. Users. What the person using the interface actually needs in order to accomplish their goal. These are often understated in briefs because product managers assume them. "People need to find their order history quickly" is a user requirement. Users do not care what rendering strategy you choose; they care about the outcome: speed, clarity, reliability, accessibility.

2. Business. What the organization needs in order for the product to generate value. Time to market, conversion rate, SEO ranking, revenue attribution, compliance with regulations. Business requirements are often stated as deadlines ("ship before Q3 budget review") or targets ("10% improvement in activation rate"). They frequently disguise themselves as technical requirements.

3. Team. What the engineering team can realistically build and maintain given its size, skill set, and runway. A brilliant microservices micro frontend architecture is a liability if the team has four engineers, two of whom are contractors rotating out in six weeks. Team constraints are the most politically sensitive and therefore the most frequently suppressed in briefs.

4. Platform. What the deployment environment, existing infrastructure, and third party integrations permit or require. A company already running on a particular CDN, an existing auth system everyone depends on, a design system the company has spent three years building, these are platform constraints. They show up as "we use X" statements that feel like neutral facts but are often load bearing decisions.

Functional requirements vs. quality attributes.

A functional requirement describes what the system does: "Users can filter their invoice list by date range." A quality attribute describes how well it does it: "The filter results must appear within 200ms on a median consumer device." Both are requirements. Both need to end up on your criteria sheet.

Quality attributes have a formal taxonomy. The most important ones for frontend work:
Performance: Load time, interaction latency, Core Web Vitals, time to interactive. Always specify the measurement device, connection, and percentile.
Accessibility: WCAG conformance level (A, AA, AAA), specific assistive technology support, screen reader compatibility.
Security: Authentication requirements, data exposure rules, CSP headers, third party script policy.
Operability: Error observability, feature flags, A/B testing support, rollback capability, deployment frequency.
Maintainability: Onboarding time for new engineers, test coverage expectations, code ownership clarity.
Time to market: Hard deadlines, milestone dependencies, dependencies on other teams.

Each of these is a dimension along which a solution can be better or worse. The criteria sheet forces you to name which ones apply, how much they matter relative to each other, and how you will measure them.

Weights: relative importance, not scores.

Weighting criteria is not about scoring technology options, that comes in L03. It is about forcing clarity among stakeholders about what actually matters more when things trade off. "We want it to be fast AND accessible AND cheap AND fast to build" is the default answer everyone gives. Weighting makes the implicit priorities explicit: if performance and time to market conflict, which wins? You need the answer before the conflict arises, not during a code review at midnight.

A practical weighting system uses three tiers:
Must have (binding constraint): The system cannot ship without satisfying this. It is not a preference. It is a gate.
Should have (primary criterion): Strongly preferred. Solutions that miss this need to justify it explicitly.
Nice to have (secondary criterion): Valuable if achievable at low cost. Sacrificed first when tradeoffs arise.

Numerical weights (1, 10, percentages, MoSCoW) are fine, but they often create false precision. The tier system forces you to have a real conversation about what a must have actually means, which is where the value lives.

The binding constraint.

Every non trivial project has one criterion that secretly decides most of the real choices. This is the binding constraint. It is called "binding" because it constrains the solution space more than any other single factor: options that fail on the binding constraint are eliminated regardless of how well they perform on everything else.

Common examples:
"We need to launch in six weeks" (team runway is binding, you cannot choose technology you do not already know)
"The app must render on government agency devices running IE11" (browser compatibility is binding, it eliminates most modern bundling options)
"This is a public health tool and it must meet WCAG 2.1 AA" (accessibility is binding, the rendering and styling choices all flow from it)
"The content must be indexable by Google, and 70% of our revenue is organic search" (SEO is binding, you are now on SSR/SSG regardless of framework preference)
"We are acquiring a company that already has a React 16 codebase we need to integrate with" (existing platform is binding, library choices must compose with that system)

The binding constraint is often the last thing mentioned in a brief. People save the hard thing for last, or they mention it as if it is obviously understood. Your job is to pull it to the top.

Inherited assumptions and resume driven preferences.

A large fraction of the "requirements" in any brief are not requirements at all. They are inherited assumptions, things that were true of the last project, or were decided once and never revisited, and resume driven preferences, which are things an engineer on the team wants to use because they find them interesting.

Neither of these is automatically wrong. Sometimes the inherited assumption is correct. Sometimes the engineer's preferred tool is the right one. The problem is that they arrive disguised as requirements ("we use React" stated as a constraint when the team has no actual React commitment) and distort the criteria sheet before you start.

The test for an inherited assumption: "What happens if we do not do this?" If the answer is "nothing bad, we just always have done it this way," it is an assumption, not a requirement. Document it as such.

The test for a resume driven preference: "Who benefits if we choose this?" If the primary beneficiary is the engineer proposing it, and the user/business/team benefit is speculative, treat it as a preference with low weight until evidence appears.

The Workflow (copy this).

Run this procedure once per architecture decision you are about to make. It takes 30, 90 minutes depending on project complexity. Do it before you open a browser tab to compare frameworks.

Step 1: Collect the raw brief.
Gather every artifact you have: the PRD, the Slack thread, the design mockups, the existing codebase, the meeting notes, any SLAs or legal requirements. Print or paste them somewhere you can annotate.

Step 2: Highlight every statement that implies a preference or requirement.
Go through the brief and highlight anything that sounds like a constraint, a goal, a deadline, a platform fact, or a team capability. Do not filter yet. Just collect. Look especially for:
Numbers ("within 200ms," "by end of Q3," "fewer than 3 engineers")
Superlatives ("as fast as possible," "must be fully accessible")
Existing tools named as facts ("we use Postgres," "it's on Vercel," "we have a design system")
Implied audiences ("our users are mostly on mobile," "it's B2B, so our users are on laptops")

Step 3: Tag each statement with its source.
For every highlighted statement, note where it came from: User, Business, Team, or Platform. If you are not sure, that is a signal to ask.

Step 4: Translate each statement into a criterion.
Fuzzy goals become measurable criteria. Each criterion needs:
A name (one to four words)
A source (User / Business / Team / Platform)
A threshold or description of "good enough"
A measurement method (how will you know if a solution meets this?)
A weight tier (Must / Should / Nice)

Examples of translation:

Step 5: Challenge the must haves.
For every criterion you tagged as Must, ask: "What is the actual consequence of not meeting this?" If the answer is vague ("it would be bad"), push for specifics. If the answer is concrete and severe ("we lose the contract," "we are legally non compliant," "the product cannot launch"), it is a genuine binding constraint. If the answer is soft, demote it to Should and note the reason.

Step 6: Find the binding constraint.
Review the Must have list. Ask: "If I could only satisfy one of these, which one eliminates the most candidate solutions?" That is your binding constraint. Write it at the top of the sheet and circle it. Every option you evaluate in the next step must clear this bar first.

Step 7: Prune inherited assumptions and preferences.
Review the full list and apply the two tests above. For any statement that fails the test, either remove it from the criteria sheet or explicitly demote it to a note: "Preference, not requirement, included at low weight."

Step 8: Share and get sign off.
Send the criteria sheet to the stakeholders whose requirements you captured. The goal is not consensus, it is confirmation. You want them to tell you if you missed something, misweighted something, or misunderstood a constraint. This step takes one email or one 15 minute meeting and it prevents weeks of rework.

Produce the Artifact.

Here is a concrete scenario and a filled in criteria sheet as a model. Then, a blank template you fill in for your own project.

Scenario: Internal analytics dashboard for a SaaS company.

The brief (as received):
"We need a new dashboard for our internal ops team, maybe 40 users total. They need to see customer health metrics, usage data from our data warehouse, and be able to drill down into individual accounts. We've talked about making it accessible to customers later, but that's not confirmed. It needs to look reasonably good, we have a Figma design system. Engineering wise we have three frontend engineers, one of whom is part time. Our backend team uses Python/FastAPI and they're already building the API. We want to ship something by end of Q3. Oh, and our company just signed a HIPAA BAA with a healthcare customer, so we need to be careful about data handling."

Criteria sheet:

Binding constraint (circled): HIPAA data handling (number 1).

This eliminates any solution that introduces uncontrolled third party scripts, any state management approach that logs state to external services, and any error tracking setup that could capture request payloads. It also constrains the deployment target, no free tier hosting that might not sign a BAA.

Assumptions and preferences removed:
"Looks reasonably good" was translated to "Design system adoption" (Should) rather than treated as a vague quality bar. "Reasonably good" with no design system is a speculative aesthetic preference; "uses existing design tokens" is measurable.
"Maybe accessible to customers later" was noted as a Nice to have ("upgrade path") rather than a current requirement. It affects architectural choices at the margins (avoid deeply internal only auth patterns), but does not change the core decision.
No framework was specified in the brief, so none was added to the criteria sheet. Framework choice comes in L07 after the criteria are known.

Blank template.

Copy this for your own project. Aim for five to ten rows. More than ten usually means you have not pruned inherited assumptions yet.

Pitfalls.

Pitfall 1: Listing criteria but not weighting them.

What it looks like: A Notion page with twelve bullet points, "performance, accessibility, SEO, DX, maintainability, time to market, scalability, security, testability, bundle size, compatibility, design system." No weights. No thresholds.

Why it fails: When tradeoffs appear (and they always appear), the team argues because the priorities were never explicit. One engineer says "we should use X for performance." Another says "Y is more maintainable." Both are right; neither knows which dimension wins.

The fix: Force a Must/Should/Nice decision for every criterion. If you cannot agree on the tier, that is the conversation to have now, not during implementation.

Pitfall 2: Treating "we use X" as a binding constraint.

What it looks like: "We use Redux, so the state management is decided." "We're a React shop." "We have Webpack configured, so we're keeping Webpack."

Why it fails: Existing technology choices are platform constraints, they are real costs to change, but they are not always binding. The question is: "What is the cost of changing this, and does that cost exceed the benefit of a better choice?" Sometimes the answer is yes, the existing choice stands. Sometimes the answer is no, the switching cost is acceptable. Treating it as a binding constraint without asking the question forecloses the latter.

The fix: Log existing technology as a Platform constraint with a realistic switching cost estimate. "We use Redux, switching cost is estimated at 3 engineer weeks. This is a Should keep, not a Must keep." Then let the evaluation decide if it is worth it.

Pitfall 3: Accepting fuzzy thresholds.

What it looks like: Criterion: "Good performance." Threshold: "Fast." Measurement: "We'll know it when we see it."

Why it fails: "Fast" means different things to different people. An engineer who grew up building game engines thinks "fast" means 16ms frame budgets. A product manager thinks "fast" means "doesn't feel sluggy in a demo." A user on a 3G connection in rural coverage thinks "fast" means "loads before I give up and close the tab." When you measure "we'll know it when we see it," you get arguments, not data.

The fix: Every criterion needs a threshold in observable units and a measurement method that could be run by someone who was not in the original meeting. If you cannot write down how you would measure it, you do not understand the requirement yet. Go back to the source and ask for a number.

Pitfall 4: Missing the binding constraint because it was stated as a fact.

What it looks like: A brief mentions "We're deploying to AWS GovCloud" once, in a list of infrastructure facts, with no emphasis. The team spends two weeks evaluating frameworks. Later they discover that GovCloud has restrictions on which third party services are available, which breaks the auth provider they selected.

Why it fails: Binding constraints are often stated as neutral facts because the person stating them does not realize they are binding. They are obvious to the person who knows the infrastructure. They are invisible to the people making the frontend choices.

The fix: In Step 2 of the workflow, treat all platform facts as potential binding constraints and ask the "what happens if we ignore this?" question for each one. Any platform fact that answers "something breaks" is a Must.

Pitfall 5: Building the criteria sheet alone.

What it looks like: A senior engineer writes the criteria sheet from memory, based on what they heard in the kickoff meeting, and then uses it to make architecture choices without review.

Why it fails: Requirements live in people's heads, not in documents. The PD has a business constraint she mentioned in a meeting three weeks ago and assumed everyone wrote down. The backend lead has a platform constraint about the authentication system that he considers obvious. The designer knows that the component library has a strict accessibility mandate from the brand team. None of these are in your notes.

The fix: Step 8 of the workflow is not optional. Share the sheet. The goal is not consensus, it is discovery. Thirty minutes of review prevents weeks of rework.

Pitfall 6: Conflating a nice to have with a must have under time pressure.

What it looks like: "We'd really love dark mode from day one." At the kickoff, this is a Nice. Under deadline pressure, someone treats it as a Must because the CEO mentioned it in a demo. The team spends a week on theming infrastructure, ships late, and the CEO does not notice the dark mode in the demo anyway.

Why it fails: Nice to haves expand to fill available time. If they are not explicitly labeled and defended as Nice, they get promoted by enthusiasm, politics, or squeaky wheel dynamics.

The fix: Every time a Nice to have gets promoted to Must during a project, require an explicit conversation: "What existing Must are we deprioritizing to make room for this?" That friction is protective. If the answer is "nothing, we're adding time," that needs to be a visible, acknowledged decision, not a silent scope creep.

Terms Used.
Binding constraint: The single criterion whose failure eliminates a candidate solution regardless of how well it performs on other dimensions. The constraint that most tightly narrows the solution space.
Criterion: A named, weighted, measurable requirement. Distinct from a goal (which is vague) and a preference (which is subjective). A criterion has a source, a threshold, and a measurement method.
Functional requirement: A statement about what the system does, a capability or behavior it must have.
Quality attribute: A statement about how well the system does something, a measurable property like performance, accessibility, security, or maintainability.
Source of requirement: The origin of a criterion: User (person using the interface), Business (the organization's goals), Team (engineering capacity and knowledge), or Platform (existing infrastructure and integrations).
Weight tier: A three level classification of criteria, Must have (binding), Should have (primary), Nice to have (secondary). Forces explicit prioritization before tradeoffs arise.
Inherited assumption: A belief carried forward from a previous project or decision without checking whether it still applies. Disguised as a requirement; revealed by asking "what happens if we ignore this?"
Resume driven preference: A technology choice motivated primarily by an engineer's desire to use or learn a tool, rather than by demonstrated fit to the project's criteria. Not automatically wrong, but should be labeled and weighted accordingly.
Threshold: The concrete, observable definition of "good enough" for a criterion. Without a threshold, a criterion cannot be measured and therefore cannot be used to evaluate options.
Measurement method: The specific, repeatable procedure by which you determine whether a solution meets a criterion's threshold. Can be automated (CI test) or manual (checklist, survey), but must be runnable by someone not present when the criterion was defined.

Going Deeper.

What to read:
Software Architecture in Practice (Bass, Clements, Kazman), Chapter 4 covers quality attributes with a rigour that applies directly to the criteria sheet. Skip the chapters on hardware if you are focused on frontend.
The ATAM (Architecture Tradeoff Analysis Method) literature is formal but the core idea, eliciting quality attribute scenarios from stakeholders, is exactly this workflow at higher fidelity.
Rachel Andrew's writing on the "right tool for the job" pattern in CSS and layout systems is a practical example of criteria first thinking applied to one specific frontend domain.

What to practice:
Take a brief from a previous project, something you already shipped, and write a retroactive criteria sheet. Then compare it to the choices you actually made. Where did the choices match the criteria? Where did unstated criteria or hidden binding constraints drive decisions the official brief didn't capture? This exercise is more revealing than any thought experiment.
In your next planning meeting, try naming one inherited assumption or resume driven preference out loud. Not as a challenge, as a clarification: "I want to note that this is a preference rather than a constraint, is that right?" Watch the conversation that follows.

Bridge to L03:
Once your criteria sheet exists, you have a stable surface to evaluate options against. L03 introduces the evaluation method: a disciplined, evidence driven way to compare competing solutions against your criteria rather than reaching for the familiar tool. The criteria sheet is the input; the evaluation method is what you do with it. Without the criteria sheet, the evaluation method is empty. With it, the comparison becomes systematic.


Part 7. The Evaluation Method.

L03, The Evaluation Method: Comparing Options, Not Vibes.
The spine of the guide: A disciplined, evidence driven loop for comparing competing options against weighted criteria, so every decision domain that follows has a repeatable method underneath it.

Tier: Novice Lesson handle: Run a full option comparison for one real decision end to end, options table scored against rung 2 criteria, a named riskiest assumption, and a spike plan to test it.

Intuition.

Imagine you are buying a car. You have a budget, three passengers every day, and you drive 40 miles of highway. A friend recommends a two seat sports car because he loves his. Another friend recommends whatever he bought last year. You test drive the sports car and it feels great.

None of that is a decision process. That is vibes with a steering wheel.

A real decision process looks like this: you write down what you actually need, cargo volume, fuel economy, rear seats, budget ceiling, and you weight those criteria by how much each one matters. Then you list every option that could plausibly work, including renting, including doing nothing. Then you score each option against each criterion, using evidence where you have it and marking your assumptions where you do not. You find the cell in the matrix where your evidence is thinnest and you go gather evidence there before committing.

Architecture decisions work exactly the same way. The "car that feels great on the test drive" is React because you used it last job. The "friend's recommendation" is whatever framework got a good conference talk. The method in this lesson replaces vibes with a loop you can run on any decision domain in this guide, rendering strategy, state management, styling, system boundaries, and reach a choice you can explain and defend six months later when reality has changed.

The loop has five steps:
Enumerate viable options (including "do nothing" and "buy something off the shelf").
Score each option against the weighted criteria you extracted in L02.
Name your riskiest assumption, the cell in the matrix you scored from thin air.
Design a spike to test that assumption before you commit.
Write a one paragraph rationale that captures what you chose, what you rejected, why, and what would make you revisit.

That is the whole method. The rest of this lesson is about how to do each step well and how to avoid the ways it goes wrong.

What's Actually Happening.

The cognitive trap you are escaping.

Human brains are bad at comparing options against multiple criteria simultaneously. We anchor on the first option we encounter, we over weight the criteria we can easily quantify, and we confuse familiarity with fitness. The psychological term is "availability heuristic" combined with "confirmation bias": we reach for the tool we know and then find evidence that confirms the reach was correct.

In frontend work this manifests as:
"We use Next.js because everyone uses Next.js", availability heuristic.
"We evaluated Redux and it has 22,000 GitHub stars", quantifying the wrong criterion.
"We built a prototype in Framework X and it felt clean", anchoring on the prototype's aesthetics rather than its fit against criteria.

The evaluation method does not eliminate bias. It surfaces bias explicitly enough that you can catch it.

The decision matrix as a forcing function.

A decision matrix is a table where rows are options and columns are criteria. Each cell holds a score, typically 1, 5, and the final column is a weighted sum. The matrix is not magic. Its value is not the number it produces. Its value is that it forces you to:
Be explicit about what you are optimizing for (the columns).
Be explicit about what the evidence is for each score (the cell annotations).
Notice which cells you filled in quickly because you knew the answer and which cells you filled in slowly because you were guessing.

The cells you filled in by guessing are your assumptions. Assumptions are not bad, you cannot fully evaluate anything without them. But unexamined assumptions are dangerous. Making them visible is the whole point.

Spikes as evidence gathering machines.

A spike is a time boxed experiment designed to answer exactly one question. It is not a prototype. It is not a proof of concept for the whole system. It answers one specific falsifiable question: "Does this option satisfy criterion X at the performance level we need?" The output of a spike is a yes/no answer plus the evidence that supports it.

Spikes are valuable because they convert assumptions into facts before the cost of being wrong gets paid in production. A two day spike that proves your riskiest assumption wrong is worth weeks of rework later.

Second order effects and the option you did not model.

Every option comparison has a ghost option: the second order consequence that none of the options make explicit. When you choose a rendering strategy, you are also choosing a deployment topology, a caching model, and a team skill requirement. When you choose a state management library, you are also choosing a data fetching pattern and a testing approach.

A rigorous evaluation names these second order effects as additional criteria rows in the matrix, or at minimum calls them out as risks in the rationale. If you skip this, you will optimize perfectly for the stated criteria and get surprised by the unstated ones.

What "do nothing" and "buy" really mean.

Every option comparison should include two options that teams habitually skip:

"Do nothing" means: what happens if we leave the current decision in place? For a greenfield project this is "ship with no state management library and use prop drilling and local state." For a migration project this is "keep the existing approach and pay its ongoing cost." Doing nothing has a cost. Name it explicitly so you are comparing real alternatives, not "our chosen option" against a vacuum.

"Buy it off the shelf" means: is there a library, a hosted service, or an abstraction that solves this problem so we do not have to? Teams that skip this option consistently build undifferentiated infrastructure. The question "should we build this or buy it" deserves a cell in the matrix, not a casual dismissal.

The Workflow (copy this).

Run this loop for every architecture decision that scores "expensive to undo" from L01. For cheap reversible decisions, skip to step 5 and write a one line rationale.

Step 1: List your weighted criteria

Pull these from your L02 work. You should have 4, 8 criteria with explicit weights (e.g., 1, 5 where 5 = must have, 1 = nice to have). If you do not have these yet, stop and do L02 first. An evaluation without criteria is just a popularity contest.

Example criteria for a rendering strategy decision:

Step 2: Enumerate options, including do nothing and buy

Write down every option that could plausibly satisfy the top two or three criteria. Do not pre filter by familiarity. You are looking for genuine alternatives. For a rendering decision, the options might be:
Full client side rendering (Vite + React, no SSR)
Server side rendering on every request (Next.js / Remix)
Static site generation with incremental static regeneration (Next.js ISR)
Static generation + client hydration for dynamic sections (Astro islands)
Edge rendered HTML (Cloudflare Workers + a thin framework)
Do nothing: keep the current Rails monolith serving HTML and sprinkle React only where needed

Each option is a real candidate until the matrix eliminates it.

Step 3: Fill the matrix, score evidence quality as you go

Build the table. For each cell, score 1, 5 how well the option satisfies the criterion. But immediately next to the score, write one of three evidence tags:
K, Known. You have a benchmark, a measurement, or direct production experience.
I, Inferred. You have indirect evidence: a case study, a framework's documented behavior, a teammate's credible past experience.
A, Assumed. You have no real evidence. This is your gut.

Example fragment (rendering strategy, two criteria):

The column of evidence tags is more valuable than the scores. It tells you where your confidence lives.

Step 4: Compute weighted scores, then pause

Multiply each score by its weight and sum the row. This gives you a ranked list. Do not ship that list directly.

Instead, read the A tags. Every assumed score in a high weight criterion cell is a risk. Write them out:
"We scored Edge rendered 5/5 on TTFB based on theoretical latency numbers. We have never run this stack. If that score is actually a 3/5 in our specific deployment context, the ranking changes materially."

That sentence is the thing you must test before you commit.

Step 5: Name the riskiest assumption and design a spike

Pick the single A tag in the highest weight column that, if wrong, would change which option wins. That is your riskiest assumption. Write it as a falsifiable claim:
Riskiest assumption: Edge rendered HTML from Cloudflare Workers will produce a TTFB under 100ms for 95% of requests to our product catalog, given our database and API latency profile.

Now design a spike to test it. A spike plan has four parts:
Question: What specific, measurable thing will you learn?
Method: What will you build or run?
Time box: How long will you spend? (Typical range: 4 hours to 2 days. More than 2 days is a prototype, not a spike.)
Pass/fail criterion: What answer makes you confident in your score?

Example spike plan:
Question: Can our product catalog endpoint deliver sub 100ms TTFB from the edge 95% of the time?
Method: Build a single Workers function that proxies our existing product API, caches at the edge for 60s, and renders a static HTML shell. Deploy to Cloudflare. Run WebPageTest from 5 global locations with 10 runs each.
Time box: 1 day.
Pass/fail: Median TTFB under 100ms from US East, US West, EU West. If any region exceeds 200ms median, assumption fails.

If the spike passes, update your A to K and confirm the ranking. If it fails, update the score, re rank, and proceed with the now more honest matrix.

Step 6: Reason about second order effects

Before you commit to the winning option, spend 20 minutes on this question for each option in your top two:
"If we choose this option, what else does that commit us to that is not in the matrix?"

Write these down. Common second order effects in frontend decisions:
Rendering strategy choice becomes deployment platform constraints, cold start latency for serverless, CDN cache invalidation model.
State management choice becomes testing strategy, code splitting granularity, data fetching pattern compatibility.
Styling choice becomes design token format, Storybook setup, bundle size on critical path.

You are not trying to enumerate every downstream consequence. You are looking for consequences that are (a) expensive to undo and (b) not reflected in your current criteria. If you find one, add it as a criterion to the matrix and re score.

Step 7: Write the rationale

The rationale is a single paragraph, four to six sentences, that captures:
What option you chose.
What the top one or two competing options were and why they lost.
What your riskiest assumption was and how the spike resolved it.
What conditions would make you revisit this choice.

This paragraph becomes the first paragraph of your Architecture Decision Record (covered in L04). Write it now, before the decision is stale.

Example:
We chose ISR on Next.js deployed to Vercel. The main competitor was edge rendered HTML on Cloudflare Workers, which scored higher on theoretical TTFB but failed our spike: our product API adds 180ms of latency that cannot be hidden at the edge without a caching layer we have not built. ISR's 4/5 TTFB score is confirmed by our Vercel pilot deployment measuring 320ms median TTFB on US East, against the 600ms+ we measured on our current CSR setup. We would revisit this if our catalog grows beyond 50,000 SKUs (ISR rebuild time becomes a problem) or if we build an edge compatible API cache (which would change the Workers spike result).

That is a rationale. Notice what it is not: it is not a list of the technology's features. It is not a defense of the framework. It is a record of the decision process, the evidence, and the conditions for change.

Produce the Artifact.

Below is a blank template. Fill it in for one real decision you are facing or have recently made. The rendering strategy decision is the worked example in this lesson, but you can substitute any decision from L01 that scored "expensive to undo."

Option Comparison: Decision Name.

Date:
Decider(s):
Context (one sentence):

Weighted Criteria (from L02).

Options.

Do nothing (keep current approach)
Buy / use existing tool

Decision Matrix.

Evidence tags: K = Known, I = Inferred, A = Assumed

Riskiest Assumption.
"We scored option score on criterion based on what. If the real score is lower, then other option wins instead."

Spike Plan.

Second Order Effects.

Rationale (4, 6 sentences).
We chose. The main competitor was which lost because. Our riskiest assumption was and the spike confirmed / rejected it by. We would revisit this choice if.

Pitfalls.

Pitfall 1: False precision, the matrix produces a number so you trust it.

The weighted total at the end of the matrix is not a ground truth. It is a summary of your assumptions and evidence quality. A matrix where every high weight cell is tagged A is not a decision; it is a structured list of things you need to find out.

Fix: After computing the weighted total, count the A tags on criteria with weight 4 or 5. If there are more than two, you do not have enough evidence to commit. Design spikes first.

Pitfall 2: Criteria gaming, you pick the winner first, then design criteria to justify it.

This is the most common failure mode. You know you want to use the framework your team knows. So you add a "team familiarity" criterion and weight it 5/5. Suddenly your preferred option wins.

This is not always wrong, team familiarity is a legitimate criterion. But it is wrong when you add it after looking at the scores, specifically to shift the outcome.

Fix: Write down your criteria and weights before you fill in any scores. Then fill in the scores. Do not adjust weights after seeing the scores unless you can articulate a criterion level reason (not an outcome level one) for the change.

Pitfall 3: Missing "do nothing", the current approach is invisible.

Teams consistently fail to put the current approach in the matrix. This means they are comparing new options against each other rather than against the status quo. The current approach has known costs and known benefits. Omitting it makes the comparison dishonest.

Fix: The "do nothing" row is mandatory. Score it as honestly as you score the alternatives.

Pitfall 4: The spike scope creeps into a prototype.

A spike is one question, one day (maximum two). If your spike requires building a complete feature, you have either scoped it wrong or chosen the wrong assumption to test. A spike that takes a week is just delaying the decision under the label of "doing research."

Fix: Write the spike's pass/fail criterion before you start building. If you cannot state a binary outcome, you have not scoped it tightly enough. The spike ends when you can answer yes or no to the question.

Pitfall 5: The rationale is written after the decision was already implemented.

A rationale written retrospectively is not a rationale; it is a justification. The context, the alternatives, the riskiest assumption, all of these are most accurately captured at the moment of decision, not three months later when the option you did not choose has been forgotten.

Fix: Write the rationale before you start implementation. The skeleton in the "Produce the Artifact" section should be filled in before a single line of production code is written.

Pitfall 6: Second order effects are not criteria, so they are ignored.

The decision matrix only captures what you put in it. If your rendering strategy choice implies a specific deployment platform choice, and that platform choice has significant cost or lock in implications, those implications belong in the matrix, or at minimum in the rationale as named risks.

Fix: After filling in the matrix, spend fifteen minutes explicitly asking "what else does this option commit us to?" for each of the top two options. If you find something expensive, add it to the matrix. If you find something small, put it in the rationale.

Pitfall 7: Using the method for cheap reversible decisions.

The evaluation loop is overhead. Running it on "should we use Tailwind's cn utility or a custom classnames wrapper" is waste.

Fix: Gate this method on reversibility. If the decision scores "easy to undo" from L01, make the call in ten minutes, write a one line rationale, and move on. Reserve the full loop for decisions that are expensive to reverse or have wide blast radius.

Terms Used.
Decision matrix, A table where rows are options and columns are criteria; cells hold scores; the final column holds a weighted sum of scores. Used to make tradeoffs explicit and comparable across multiple criteria simultaneously.
Weighted criteria, Criteria with an assigned importance score (typically 1, 5) that allows different criteria to exert proportional influence on the final score. Higher weight means the criterion matters more to the outcome.
Evidence tag, A label on a cell in the decision matrix indicating the quality of evidence behind the score: K Known (measured), I Inferred (indirect evidence), A Assumed (no evidence).
Spike, A time boxed experiment designed to answer exactly one falsifiable question. Output is a yes/no answer plus the evidence that produced it. Not a prototype; not a proof of concept for the whole system.
Riskiest assumption, The A tagged cell in the highest weight column whose score, if wrong, would change which option wins the matrix. The spike is designed to test this assumption before commitment.
Second order effect, A consequence of choosing an option that is not captured by the stated criteria, a downstream commitment, constraint, or cost that the option choice implies.
Rationale, A 4, 6 sentence record of what was chosen, what was rejected and why, what the riskiest assumption was and how it was resolved, and what conditions would make the decision worth revisiting.
"Do nothing", The option of leaving the current approach in place. Always included in the matrix as an explicit row so its costs and benefits are honestly compared to the alternatives.
Falsifiable claim, A statement that can be proven wrong by a concrete experiment. "Sub 100ms TTFB on 95% of requests" is falsifiable. "Good performance" is not.
False precision, The error of treating the weighted total from a decision matrix as a reliable measurement when the underlying scores are mostly assumptions. The number looks precise; the confidence behind it is not.
Criteria gaming, The error of choosing criteria or weights after seeing the scores, specifically to make a predetermined preferred option win the matrix.

Going Deeper.

Practice this rung by running the full loop on a decision you have already made. Take a technology choice from the last six months, a framework, a library, a data layer. Reconstruct the matrix as best you can. Find the cells you would have tagged A. Ask: did you run a spike? If not, did the assumption turn out to be correct?

Doing this retrospectively is uncomfortable and instructive. The goal is to calibrate how often your assumptions were wrong and in which direction, so your future spike planning is better targeted.

Read next:
"Architecture Decision Records: A Practical Guide", Michael Nygard's original blog post on ADRs, and the GitHub repo for templates.
Marty Cagan's Inspired has a chapter on discovery spikes that translates directly to this method even though it is framed as product work.
The "option value" concept from real options theory explains formally why preserving reversibility has economic value, useful background for the next rung.

Bridge to L04: You now know how to run a decision comparison and write a rationale. L04 takes that rationale and turns it into a durable record, one that captures not just what you chose but the context, the constraints, and the signals that should trigger a revisit. It also introduces the reversibility lens formally: how much rigor a decision deserves depends on how expensive it is to undo, and the decision record is where you name that cost explicitly.


Part 8. Reversibility And Blast Radius.

Reversibility, Blast Radius, and Decision Records.
Calibrate your rigor to the cost of being wrong: one way doors earn the full evaluation method; two way doors get decided fast and revisited cheaply.

Tier: Novice Lesson handle: Classify three decisions from your app as one way or two way doors with blast radius estimates, then write a complete ADR for the most irreversible one.

Intuition.

Imagine you are hiking in an unfamiliar forest. You reach a fork. The left path has a sign: "Trail loops back to this junction in 20 minutes." The right path has a sign: "Rope bridge over canyon, one way, bridge removed after crossing."

You do not need to deliberate for forty five minutes at the left fork. Walk down it, see what is there, walk back if you dislike it. The cost of being wrong is twenty minutes.

At the right fork you stop. You ask questions. You check your water supply, your daylight, whether anyone knows where you went. You write a note. The cost of being wrong is not twenty minutes, it is a canyon.

Architecture decisions work exactly the same way. Some are the left fork: you pick an answer, ship it, and swap it out next sprint if it turns out to be wrong. Others are the right fork: once you cross, extracting yourself is months of pain, migration risk, and probably some customer visible breakage.

Jeff Bezos named this distinction publicly in 2015 in a shareholder letter. He called them Type 1 decisions (one way doors, slow down, be careful) and Type 2 decisions (two way doors, decide fast, iterate). The framing stuck in engineering culture because it solves a real failure mode: teams that treat every decision like a one way door become slow and paralyzed by process; teams that treat every decision like a two way door accumulate irreversible debt that eventually forces a rewrite.

The second concept this lesson introduces is blast radius: not just "can we reverse this?" but "if we get this wrong and have to fix it, who and what gets dragged into the repair?" A decision that affects one module has a small blast radius. A decision that is encoded into your URL structure, your data model, your authentication contracts, and your deployment pipeline simultaneously has a blast radius that spans teams, codebases, and possibly end user, facing breaking changes.

Reversibility and blast radius together tell you how much time to spend deciding and how carefully to document the outcome. That is the whole lesson.

What's Actually Happening.

The two door taxonomy.

A two way door is a decision you can walk back in a day or a week without material harm. Characteristics:
The decision is localized: it lives in one file, one module, one service boundary, and its effects do not leak across many surfaces.
Reversion is mechanical: you can swap the implementation without touching public contracts, stored data, or anything a consumer depends on.
The cost of delay often exceeds the cost of a wrong choice. Waiting another sprint to pick a local state management pattern costs more in blocked work than just picking one and changing it later if it is wrong.

A one way door is a decision whose reversion is expensive enough to matter in a planning conversation. Characteristics:
The decision is load bearing: it constrains many other decisions. Choosing a rendering model constrains your deployment target, your data fetching patterns, your SEO approach, and your caching strategy simultaneously.
Reversion requires migration: changing your mind means converting stored data, updating public URLs, renegotiating API contracts, or rewriting large surface areas.
The cost of a wrong choice is measured in weeks or months of future engineering time, not hours.

Neither category is a moral judgment. Most frontend decisions are two way doors. That is healthy, it means you can move fast in most directions. The problem is treating one way doors as two way doors because that feels faster right now.

Blast radius.

Blast radius is the answer to: "If this decision turns out to be wrong, what is the total scope of the repair?"

You estimate blast radius along three axes:

Surface area: How many files, modules, components, or services encode this decision? A CSS in JS choice that lives inside a design system package has a smaller surface area than the same choice scattered across 400 component files. A URL routing scheme is in every link, every redirect, every server config, every analytics event, every email you have ever sent, its surface area is the entire product.

Coupling: How many other decisions does this one constrain? A choice of rendering strategy (server side vs. client side) is highly coupled: it affects where data fetching happens, how you handle authentication, what your CDN configuration looks like, and what your build pipeline produces. A choice of icon library is almost entirely uncoupled.

External commitment: Have you made a public contract with this decision? API routes, publicly shared URLs, and cookie names are examples. Once a user has bookmarked a URL or another team's service depends on an API shape, reversing that decision requires coordination outside your codebase, and often outside your company.

A decision can be low reversibility (hard to walk back mechanically) but small blast radius if it is contained. A decision can be high reversibility (mechanically easy to change) but large blast radius if changing it requires touching hundreds of files. The interesting cases are the ones that combine low reversibility with large blast radius: those are the decisions that sink projects.

The coupling matrix.

A useful mental model is to lay decisions out on two axes:

Top right quadrant (hard to reverse, high blast radius): these are your irreversible one way doors. Run the full evaluation method from L03. Write an ADR. Revisit with a scheduled trigger.

Top left quadrant (easy to reverse, high blast radius): these feel reversible, but a reversion would be expensive simply because of surface area. Decide deliberately but not agonizingly. Document the decision so a future engineer can run the reversal mechanically without archaeology.

Bottom right quadrant (hard to reverse, small blast radius): pick carefully, but if you are wrong the containment is manageable. Write a lightweight record.

Bottom left quadrant (easy to reverse, small blast radius): decide in fifteen minutes, ship it, move on. Do not write an ADR for this.

Architecture Decision Records.

An ADR (Architecture Decision Record) is a short document that captures one significant architectural decision: the context it was made in, the options considered, the choice made, and the consequences, including the tradeoffs accepted. The format was formalized by Michael Nygard in 2011 and has been a standard practice in engineering organizations ever since.

The critical insight in Nygard's framing is that the context is as important as the decision. A future maintainer reading "we chose GraphQL" without context cannot evaluate whether to revisit that choice. A future maintainer reading "we chose GraphQL because we had three consumer teams each needing different field subsets and REST was producing massive over fetching; we accepted the complexity of a schema registry and the operational burden of a GraphQL gateway" can evaluate whether those conditions still hold.

ADRs are not meant to be long. They are meant to be honest. A good ADR captures the moment a decision was made well enough that a future engineer can decide whether reality has shifted enough to revisit it.

ADRs live in your repository, versioned alongside the code they govern. Common conventions place them in or. They are numbered sequentially (.) so they can be referenced from code comments, pull requests, and onboarding docs. Once an ADR is superseded, you do not delete it, you update its status to and write a new one explaining the change.

An ADR is always in exactly one status; superseding never deletes the record, it links forward to the new one.

The Workflow (Copy This).

Run this procedure whenever you are about to make or document a significant frontend decision.

Step 1: Name the decision.
Write it as a single question with a verb: "How should we handle client side authentication state?" or "What rendering strategy will we use for the product listing page?" A named decision is one you can classify. An unnamed decision is one that happens implicitly and gets regretted later.

Step 2: Classify the door type.
Ask two questions:
"If we pick the wrong answer and have to change it in six months, how many days of engineering work is the reversal?" Under two days: probably two way. Over ten days: probably one way. Between two and ten: look at blast radius.
"Does this decision constrain other decisions?" If it forces your hand on three or more other choices, it is more likely one way.

Step 3: Estimate blast radius.
List the surfaces this decision touches: files, modules, services, public contracts, downstream teams, stored data. Assign a rough scope: contained (one module), distributed (many files in one repo), cross boundary (API contracts, stored data, or other teams).

Step 4: Choose your rigor level.
Two way door, small blast radius: decide in fifteen minutes with your current information. No ADR required. Leave a brief comment in the code if the choice is non obvious.
Two way door, large blast radius: run a quick option compare (see L03), pick, and leave a short note either inline or in a lightweight doc. You do not need the full ADR format, but the "why" should be findable.
One way door, any blast radius: run the full evaluation method. Write a full ADR before committing.

Step 5: Write the ADR (for one way doors).
Use the template in the next section. Fill every field. Be honest about the downsides of the option you chose, an ADR with no listed cons is a sign someone was writing advocacy rather than a decision record.

Step 6: Set a revisit trigger.
The moment you write the ADR, add one sentence under "Consequences" that reads: "Revisit this decision if specific condition." Examples: "if our team grows beyond 10 frontend engineers", "if time to interactive on low end devices exceeds 5 seconds", "if a third consumer team requires a different data shape." This is the circuit breaker that prevents ADRs from becoming stale dogma.

Step 7: Link the ADR to the code.
Add a comment at the relevant entry point, the root layout, the auth provider, the routing config, that points to the ADR. Future engineers will thank you.

Produce the Artifact.

Part A: The classification table.

Take three decisions from your current or most recent frontend project. For each one, fill in this table. If you do not have an active project, use the reference scenario at the bottom of this section.

Reference scenario (use this if you have no active project):

You are building a medium sized e commerce storefront: a product catalog, a cart, a checkout flow, and a user account section. You are a team of four engineers. The site will be public facing and SEO matters. You are three weeks into the project.

Decisions to classify:
Whether to store cart state in localStorage, a server side session, or a React context that resets on page reload.
Whether to use CSS Modules or Tailwind CSS for component styling.
Whether to render product listing pages server side (SSR/SSG) or client side (SPA with API calls).

Work through the classification table for these three before reading the worked example below.

Worked example for the reference scenario:

Decision 1, Cart state storage:

Cart state stored in localStorage survives page reloads and browser closes, which has UX implications. Cart state on the server is accessible across devices and enables server side cart validation. Cart state in React context only is lost on reload.
Reversal cost: If you start with localStorage and migrate to server side sessions, you need to: write a migration path for existing carts, add server infrastructure, update every cart read/write call. Call it 8, 12 days.
Blast radius: Distributed to cross boundary. The cart is touched by the product listing page (add to cart), the cart page, the checkout flow, the header (cart count badge), and the server if you later add validation. If you also expose a cart API to a mobile app, you have crossed a boundary.
Classification: One way door with distributed to cross boundary blast radius. Full ADR required.

Decision 2, CSS Modules vs. Tailwind CSS:
Reversal cost: This is mostly find and replace work. A component written in CSS Modules has a file alongside it; a component written in Tailwind has utility classes inline. Migrating 100 components is tedious but mechanical. Call it 3, 5 days of someone's time, no risk of breaking behavior.
Blast radius: Distributed (touches every component file) but no external contracts, no stored data, no other teams.
Classification: Two way door, large blast radius (because of surface area). Run a quick option compare, write a brief rationale in the repo (a one paragraph is enough), then ship it.

Decision 3, SSR vs. client side rendering for product listings:
Reversal cost: The rendering strategy is encoded in your framework configuration, your deployment target (a Node server vs. a static CDN), your data fetching patterns (getServerSideProps vs. useEffect + API call), your caching strategy, and your SEO metadata approach. Changing from SSR to CSR or vice versa means restructuring data fetching in every page, redeploying to a different infrastructure target, and potentially rewriting your caching layer. Call it 15, 25 days plus deployment risk.
Blast radius: Cross boundary. Touches framework config, deployment config, every product page, SEO meta tags, CDN rules, and potentially your analytics setup (server side rendering events fire differently than client side events).
Classification: One way door with cross boundary blast radius. Full ADR required.

Part B: The ADR.

Write a full ADR for the most irreversible decision you identified. Use this template verbatim:

Worked ADR for Decision 3 from the reference scenario:

Pitfalls.

Pitfall 1: Classifying every decision as a two way door to move faster.

The failure mode: a team that is under delivery pressure labels every decision "we can change it later" and ships without ADRs. Then six months in, the product is built on three or four quietly irreversible choices that no one documented, the original engineers have moved to other teams, and no one knows why things are the way they are.

The fix: Before labeling a decision two way, ask explicitly: "What would the reversal actually require?" If you cannot answer that question concretely in two sentences, it is probably a one way door.

Pitfall 2: Writing an ADR that documents the decision but not the rejected options.

The failure mode: "We chose GraphQL. It gives us flexible queries and reduces over fetching." A future engineer considering a migration to tRPC cannot evaluate whether the GraphQL choice was made for reasons that still apply.

The fix: For every option you rejected, write at least one sentence about why. "We rejected REST because three consumer teams needed different field subsets and maintaining three versioned endpoints was going to be a coordination burden we could not absorb at our team size." That one sentence is the archaeology a future engineer needs.

Pitfall 3: Writing ADR cons as soft hedges rather than real costs.

The failure mode: "Con: GraphQL adds some complexity." This is not useful. It sounds like a disclaimer appended to make the ADR look balanced.

The fix: Name the concrete cost. "Con: GraphQL requires a schema registry, a gateway service, and team familiarity with resolver patterns; we estimate 3, 4 sprints of setup before the efficiency gains appear." Now a future reader can evaluate whether that cost was worth paying.

Pitfall 4: Setting no revisit trigger.

The failure mode: An ADR written in year one is still treated as authoritative in year three even though the team has tripled in size, the traffic has changed by an order of magnitude, and the original constraints no longer exist. Stale ADRs become cargo cult architecture, the team keeps doing something because the doc says to, but no one can defend why.

The fix: Every ADR must have a revisit trigger. The trigger should be specific and measurable: a team size threshold, a traffic number, a feature flag being enabled, a dependency being deprecated. Vague triggers ("revisit if the architecture does not scale") are worthless because "does not scale" is never officially declared.

Pitfall 5: Confusing blast radius with complexity.

The failure mode: A developer says "this decision has a high blast radius" when what they mean is "this is technically complicated." Blast radius is about scope of repair after a wrong choice, not about how hard the implementation is. A technically simple decision (e.g., the format of your URL slugs: vs. ) can have enormous blast radius because it is encoded in billions of indexed URLs, every marketing email ever sent, and every external site that has linked to you.

The fix: Estimate blast radius by asking "if we changed this, what would we have to touch?" not "how hard is this to implement?"

Pitfall 6: Filing ADRs in a place no one will find them.

The failure mode: ADRs live in a Confluence space that was last visited in 2022, or in a Notion database that only two people have access to, or in a folder that is not linked from the README.

The fix: ADRs belong in the repository, in a directory mentioned in the project README. They version alongside the code. A future engineer checking out the repo finds them in and can read the history of why things are the way they are.

Terms Used.

Two way door: A decision that can be reversed with low cost and low risk; should be made quickly and revisited freely. Characterized by localized scope and mechanical reversibility.

One way door: A decision whose reversal is expensive in time, risk, or coordination; earns deliberate evaluation and durable documentation before committing.

Blast radius: The scope of impact if a decision turns out to be wrong. Estimated across three axes: surface area (how many files/modules/services encode it), coupling (how many other decisions it constrains), and external commitment (whether public contracts exist).

Surface area: The count of code locations, files, or services that must change if a decision is reversed.

Coupling: The degree to which one decision forces or forecloses other decisions. High coupling decisions constrain multiple other choices simultaneously.

External commitment: A public contract made by a decision, a published URL, an API contract, a cookie name, that requires coordination outside the codebase to change.

ADR (Architecture Decision Record): A short document capturing one significant architectural decision, including the context at decision time, the options considered, the choice made, the consequences, and a revisit trigger. Stored in version control alongside the code it governs.

Revisit trigger: A specific, measurable condition written into an ADR that, if it becomes true, signals that the decision should be re evaluated. Prevents ADRs from becoming stale dogma.

Status (of an ADR): The lifecycle state of a decision record: Proposed (under discussion), Accepted (in force), Superseded (replaced by a newer ADR), or Deprecated (no longer relevant because the system it governed no longer exists).

ISR (Incremental Static Regeneration): A Next.js rendering mode where static pages are regenerated in the background at a configured interval, combining CDN edge performance with bounded data staleness. Used in the worked example as the chosen rendering strategy.

Going Deeper.

Practice: Take the project you used in L03 (the evaluation scorecard exercise). Look at the option you chose. Write its ADR from memory, pretend you are the engineer who made the call. Then ask a colleague to read only the ADR and tell you what questions it leaves unanswered. Those gaps are the parts of your architectural thinking that have not yet become explicit.

Reading:
Michael Nygard's original 2011 blog post on ADRs ("Documenting Architecture Decisions") remains the best introduction to the format. It is short and precise.
The CLI (GitHub: npryce/adr tools) automates ADR numbering and status updates; worth knowing exists even if you do not use it.
Amazon's "one way door / two way door" framing in Bezos's 2015 shareholder letter is worth reading in full, it is a concise argument for why decision speed and decision quality are not opposites.
RFC 2119 ("Key words for use in RFCs") is the origin of "MUST", "SHOULD", "MAY" in technical writing and is useful when writing the "Decision" section of an ADR so that commitments are stated with the right level of obligation.

Bridge to L05: Now that you know how to classify decisions by reversibility and document them durably, the next question is how to choose the position on a decision deliberately rather than by default. L05 introduces the Ship Faster vs Harden dial: the same option space exists on every decision, and staff engineers choose where to sit on it consciously, name the debt the fast end incurs, and ensure that debt gets tracked and paid.


Part 9. Ship Faster Vs Harden Dial.

The Ship Faster vs Harden Dial.
Deliberate positioning: Every architecture choice can be dialed cheaper and faster or more robust, and staff engineers choose the position explicitly, for reasons they can defend.

Tier: Intermediate Lesson handle: Take one decision, write both versions explicitly, the ship faster cut with a tracked debt ledger entry, and the hardened version, plus a written rationale for which position the current constraints justify.

Intuition.

Think of a car's suspension tuning. A track car runs a stiff, low suspension: maximum cornering grip, instant response, zero body roll. Drive it over a pothole at 60 mph and you feel every crack in the asphalt through your spine. A luxury sedan runs a soft, compliant suspension: it absorbs the rough road, passengers barely notice the bumps, but push it hard into a corner and the body leans and the tires slide. Neither setup is wrong. Both are deliberate. The mistake is running the wrong suspension for the road you are actually driving on, or worse, not knowing which one you installed.

Every frontend architecture decision has this dial. On one end: fast to build, fast to ship, fewer constraints, minimal ceremony. On the other end: hardened against failure, observable, testable, secure, scalable, operable at 3 a.m. when something breaks. The dial is not a slider from "bad" to "good." Both ends represent real value, and the right position depends on the road, your constraints, your runway, your blast radius, your team.

The failure mode junior engineers fall into is not knowing the dial exists. They pick whatever ships fastest because it "feels pragmatic," and they do not write down what they left out. The failure mode senior engineers fall into is always spinning the dial toward hardened because it feels more professional, even when the product won't live long enough to pay back that investment.

Staff level judgment is knowing where the dial is, naming both ends clearly, choosing a position with reasons, and making the debt visible so it does not silently accumulate.

What's Actually Happening.

Technical debt is not a dirty word, misclassification is.

Ward Cunningham coined "technical debt" as a precise metaphor: borrowing time now by making a simplified choice, with the explicit intention of paying it back when you have more information or more runway. The key word is explicit. Debt you know about and are tracking is a liability on the balance sheet. Debt you do not know about is a bug in your accounting.

The moment you make a fast cut without naming it, you have not incurred debt, you have created a hidden liability. You will pay for it, with interest, on a schedule you do not control.

Deliberate technical debt has three properties:
Named: you can state what shortcut was taken and what it cost.
Bounded: you know the blast radius, what breaks if this debt is never paid.
Tracked: it lives somewhere a future maintainer (including future you) will find it.

Reckless technical debt has none of these properties. It is not faster in the long run; it is just hidden.

The two ends of the dial.

The ship faster cut means accepting a constraint, a simplification, or a deferral that would not survive in a long lived production system. Examples:
Hardcoding a config value instead of building a config system
Using localStorage for session state instead of a proper auth store
Writing no error boundaries because you only have one page
Skipping integration tests because the component tree is small
Skipping rate limiting on an internal API because it is only called by one button
Using a single monolithic CSS file instead of a scoped design token system

None of these are wrong. They are often completely correct choices at the right moment. The cut is only reckless if you do not name it.

The hardened version means building for the failure modes and scale that are not yet present but are predictable. Examples of hardening:
Error boundaries and graceful degradation at every async boundary
Observability: structured logging, performance marks, error telemetry
Security: input sanitization, auth checks at the data fetch layer, rate limiting
Testing: unit coverage of business logic, integration tests for the user visible flows, contract tests for the API boundary
Operability: feature flags to decouple deployment from release, rollback strategy, runbooks

Hardening is not free. It takes time, adds complexity, and requires maintaining the infrastructure that enforces it. Investing in hardening before you have validated the product is one of the most common ways teams write code that never ships.

The four inputs that set the dial position.

When you choose where to set the dial, you are implicitly trading across four axes. Making them explicit turns a gut call into a defensible position.

1. Runway and reversibility

How long does this decision have to survive? A prototype for a funding demo that will be rewritten in six months is on a different time horizon than the authentication layer of a product with paying customers. Decisions with short survival windows earn fast cuts. The question is not "is this code good?" but "how long does this code have to be good for?"

This connects directly to L04's reversibility framing. Two way doors (decisions you can change cheaply) can be left soft. One way doors (decisions where changing later is expensive) deserve more hardening even at the MVP stage, because the cost of the fast cut compounds with time.

2. Blast radius

What is the worst realistic outcome if this cut fails in production? A misconfigured date formatting utility breaks one view, blast radius is small. An un rate limited payment endpoint gets hammered, blast radius is catastrophic. Blast radius sets the floor on how much hardening is non negotiable regardless of runway. Some cuts you cannot make even at zero runway, because the failure mode is unacceptable.

3. Team and carrying cost

Complexity has carrying cost. A sophisticated caching layer that one engineer understands becomes a trap when that engineer leaves. Sophisticated setups require sophisticated maintenance. A fast cut that keeps complexity in a domain the whole team can reason about is often safer than a hardened solution nobody can debug at 2 a.m.

4. Observability and recovery speed

A fast cut in a well observed system is much safer than the same fast cut with no telemetry. If you can detect a failure within minutes and roll back within five, a lot of hardening that protects against rare failure modes becomes optional. Conversely, if your recovery time is measured in hours and your detection relies on user complaints, you need to harden more defensively.

The debt ledger.

The mechanism that makes fast cuts safe is the debt ledger, a tracked list of the specific shortcuts that were made, why they were made, what they cost, and what the trigger for paying them back should be.

The ledger does not have to be sophisticated. A section in your project's decision log, a label in your issue tracker, a comment block in a relevant file, what matters is that it is findable by someone who was not in the room. A debt ledger entry is not a TODO comment. It has:
What was deferred: the specific hardening that was skipped
Why: the constraint that justified the skip (time, runway, validation gap)
Cost if unpaid: what breaks or degrades if this never gets addressed
Pay down trigger: the concrete signal that means this debt should now be paid (user count, revenue, incident, team size)

Without the trigger, debt entries are wishes. With the trigger, they are commitments.

If the ledger lives in a tracker rather than a markdown file, the same four fields plus provenance become a structured record:

Same fields as the markdown template, shaped for a tracker or issue label automation to query.

When not to build at all.

There is a third position on the dial that gets too little attention: do not build it. The ship faster cut assumes you are building something. But sometimes the right architecture decision is to use a third party service, not write the component at all, or stop the feature entirely.

If you find yourself about to build an auth system from scratch because the timeline does not allow for a secure one, the correct answer is often not "build the fast, insecure version", it is "use Auth0/Clerk/Supabase Auth and don't own this problem." Not building eliminates the debt entirely. The question to ask before reaching for the dial is: does this need to be our code?

The Workflow (Copy This).

Run this sequence when you face any architecture decision where timeline pressure is a real input.

Step 1: Name the decision and its blast radius

Write one sentence describing the decision. Then write one sentence describing the worst realistic outcome if this decision fails or ages badly. If you cannot write the blast radius sentence, stop, you do not understand the decision well enough to cut it safely.

Step 2: Write the hardened version first

Before you think about what to cut, articulate what "done well" actually looks like. If you cannot describe the hardened version, you do not know what you are deferring.

Step 3: Write the fast cut explicitly

Now write what you would actually do given real constraints. Be specific about each thing you are leaving out, not just vague about "it's simpler."

Step 4: Score each cut against the four inputs

For each input, write one sentence assessing how it bears on this decision:
Runway: How long does this code have to survive?
Blast radius: What is the worst realistic failure?
Team capacity: Who can maintain the hardened version?
Observability and recovery: How fast can you detect and fix a failure?

Step 5: Choose a position and write a one paragraph rationale

Do not just pick. Write the rationale. The act of writing it forces precision and surfaces assumptions.

Step 6: Write the debt ledger entry

Produce the Artifact.

Pick one real or realistic architecture decision from your current or imagined project. Work through the workflow above and produce the following deliverable.

Template.

Worked Example: Error Handling in a Next.js Dashboard.

Here is a complete filled in artifact so you have a concrete reference.

Decision: How much error handling infrastructure to build for a new analytics dashboard that currently has three data fetching routes.

Blast radius: Data fetches fail silently or throw uncaught errors, crash the whole page, and the user sees a white screen with no recovery path. Support load spikes; engineers debug blind.

Hardened Version:
React error boundaries at each widget boundary (not just the page root)
Structured error telemetry: every caught error sends to Sentry with component name, user ID, and the failed query
Retry logic with exponential backoff for transient network failures
Per widget skeleton becomes error becomes retry UI states
Integration test: simulate fetch failure, assert error UI renders and retry works
Runbook documenting "dashboard widget errors" alert response

Estimated cost: 3, 4 days including tests and Sentry integration.

Fast Cut:
Single root level error boundary that renders "Something went wrong, please refresh"
console.error on caught exceptions (no structured telemetry)
No retry logic; user must manually refresh
No skeleton states; widgets show a loading spinner indefinitely on failure
No integration tests; manual QA before deploy

What it explicitly defers:
Per widget granularity: acceptable because all widgets show non critical analytics, not blocking workflows
Sentry: acceptable because the team will see crashes in Vercel's error log for now; pay down trigger is 50 DAU
Retry logic: acceptable because the API is internal with 99.9% uptime on the same VPC

Estimated cost: 4 hours.

Constraint Assessment:

Chosen Position: Fast cut, leaning toward the center of the dial.

Rationale: The dashboard is internal only today, used by five people, with no customer facing exposure and no PII. The root level error boundary prevents white screen crashes. The team can see errors in Vercel logs. Structured telemetry and per widget granularity are genuine improvements but cost 3 days we need for the Q2 customer launch. The fast cut is acceptable here because blast radius is bounded, observability through Vercel logs is adequate at this scale, and the pay down trigger ( 50 DAU or customer facing exposure) is concrete. The moment this dashboard ships to customers, the debt ledger entry below activates.

Debt Ledger Entry:

Pitfalls.

Pitfall 1: "We'll clean it up later" without a trigger.

The most common failure. Fast cuts are named but the pay down condition is vague: "before it gets too big," "when we have time," "after launch." Without a concrete trigger, "later" is never. The fix is mechanical: every debt entry must have a pay down trigger that is an observable event, not a wish.

Fix: The trigger must be a signal you will actually see: a user count, an incident type, a product milestone, a team size. "When we have more time" does not qualify.

Pitfall 2: Treating blast radius as uniform.

Engineers often think "we can cut this, it's just the frontend." But blast radius varies enormously by domain. Auth, payments, and data deletion have catastrophic failure modes. Date formatting and copy text do not. Applying the same rigor to both wastes time in one case and creates real risk in the other.

Fix: Before any fast cut, write the worst realistic failure scenario in one sentence. If it involves data loss, security breach, or financial error, the blast radius floor overrides the timeline pressure.

Pitfall 3: The hardened version is a fantasy.

Some engineers write down the hardened version as what a textbook says it should be, rather than what is actually achievable. "Full E2E test coverage" sounds right but may require infrastructure that does not exist. If the hardened version is not something you could actually build, it is not a useful reference point.

Fix: The hardened version should be buildable by your team with your current stack in a finite time. It is not the theoretical best possible; it is the best practical version.

Pitfall 4: Hardening for social proof, not risk.

"We should add TypeScript strict mode, Zod validation, storybook stories, and chromatic visual regression tests before we write any more components" sounds rigorous. But if you are building a landing page for an unvalidated product that might be killed in 30 days, this hardening is not managing risk, it is performing professionalism.

Fix: Ask: what failure mode does this hardening protect against? If the failure mode is not a realistic threat at the current stage, the hardening is optional, not obligatory.

Pitfall 5: Not distinguishing fast cuts from bugs.

A fast cut is a known simplification. A bug is an unknown failure. They feel the same from the outside but require completely different responses. If you treat a security flaw as a "known fast cut we accepted," you are misclassifying a bug as debt to avoid accountability.

Fix: Fast cuts must be chosen before the code is written, not discovered after it breaks. If you find a failure mode you did not know about, that is a bug, not a debt ledger entry.

Pitfall 6: Forgetting the "don't build it" option.

The dial has a hidden position: zero. If a fast cut of a feature is still risky and hardening it is too expensive, sometimes the right answer is not to build that feature at all, or to buy a third party solution. Defaulting to "fast cut" without considering "not build" produces a lot of in house implementations of commodity infrastructure.

Fix: Before running the workflow, ask: does this need to be our code? Can a third party service eliminate this decision entirely?

Terms Used.

Technical debt (deliberate): A known simplification accepted now, explicitly named and tracked, with intent to address it later at a defined trigger point. Distinguished from reckless debt by being visible and bounded.

Reckless technical debt: A simplification whose cost and failure modes are not understood, named, or tracked. Not a strategy, a liability hidden off balance sheet.

The dial: A mental model for every architecture decision as a continuous spectrum from ship faster (minimal, fast, less resilient) to hardened (robust, observable, safe at scale). The correct position is context dependent, not inherently one end or the other.

Fast cut: The ship faster end of the dial applied to a specific decision, the minimum viable implementation that ships the feature while deferring hardening that is not yet justified by constraints.

Hardened version: The robust end of the dial, the implementation that handles the predictable failure modes, includes observability and testing, and survives the scale and team changes the product will encounter.

Debt ledger: A tracked record of deliberate fast cuts, including what was deferred, why, what breaks if unpaid, and the pay down trigger. The mechanism that converts reckless debt into deliberate debt.

Pay down trigger: The concrete, observable event that signals a debt ledger entry should now be addressed. Must be specific enough that you will notice when it fires.

Blast radius: The worst realistic scope of impact if a fast cut decision fails or ages badly. Sets the floor below which hardening is non negotiable.

Carrying cost: The ongoing cost of maintaining a piece of architecture, in engineer time, cognitive load, and onboarding overhead. More sophisticated solutions have higher carrying cost regardless of upfront implementation time.

Observability: The degree to which you can detect, diagnose, and measure failures in a running system. High observability reduces the required hardening for a given blast radius by shortening detection and recovery time.

Going Deeper.

Ward Cunningham's original debt metaphor (1992 OOPSLA talk): most discussions of technical debt have drifted from his original meaning. Reading the source is clarifying.

"A Philosophy of Software Design" by John Ousterhout: the chapters on complexity and strategic vs. tactical programming give rigorous language for what the dial is doing at the code level.

The "You Aren't Gonna Need It" (YAGNI) principle: the canonical statement of why hardening for speculative requirements is its own form of waste. Pair it with the blast radius check to distinguish legitimate YAGNI from dangerous cuts.

Your own post mortems: the most valuable training data. For each incident, ask: was this the failure of a known fast cut (unpaid debt), an unknown failure mode (a bug), or a hardened system that failed anyway (insufficient hardening)? Each answer points to a different fix.

Practice drill: Take the last three tickets you closed. For each one, write the hardened version you did not build, and a debt ledger entry, even retroactively. You will quickly develop a feel for where you are naturally dialing fast and where you are over investing.

Bridge to L06: You have the method for positioning any decision on the dial. The next rung applies it to the first concrete decision domain: rendering and delivery strategy, where to run your code, how your HTML gets to the browser, and why that choice is the one that sets the performance and architecture ceiling for everything built on top of it.


Part 10. Rendering And Delivery.

L06, Rendering and Delivery Strategy.
Pick the right delivery mode, not the default one: Map your app's content volatility and audience onto the rendering spectrum, score the options with the method, and document the perf and cost consequences of each position on the dial.

Tier: Intermediate Lesson handle: A decision record selecting a rendering strategy for a concrete app profile, scored against criteria, with the ship faster default and the hardened variant both named and their perf/cost/operational consequences spelled out.

Intuition.

Imagine a newspaper. Not a website, an actual physical newspaper. The editors set the type the night before, print ten thousand copies, and truck them to doorsteps by 6 AM. Every reader gets the exact same page. The cost of production is paid once; distribution is nearly free. The limitation is obvious: if something changes after the trucks leave, you can't update the copy sitting on someone's kitchen table.

Now imagine a diner that prints menus fresh each morning. More work per day, but last night's sold out special is already gone. Now imagine a waiter who describes today's specials verbally at your table, fully dynamic, fully personalised, but the waiter has to do work for every single diner.

Rendering strategy is that same spectrum. At one end you pay the production cost once, at build time, and hand out identical pre made responses forever. At the other end you compute a fresh, personalised response for every request. Every point on the spectrum makes a different deal: less per request work vs. fresher content vs. personalisation vs. how fast the first byte reaches the user's browser.

The mistake teams make is not choosing a position deliberately, they just use whatever their framework defaulted to, or whatever they used on the last project. This lesson is about making the choice consciously.

What's Actually Happening.

The rendering spectrum, named precisely.

Client Side Rendering (CSR)
The server sends a near empty HTML shell and a JavaScript bundle. The browser downloads the bundle, executes it, calls APIs, and constructs the DOM entirely in the client. First Contentful Paint (FCP) is late because nothing meaningful is in the initial HTML. Time to Interactive (TTI) is also late. SEO is hard unless you bolt on a separate prerender layer. The upside: the server is nearly stateless, you can serve the shell from a CDN forever. Subsequent navigation is fast because only data travels over the wire, not markup.

When it fits: authenticated dashboards and internal tools where SEO is irrelevant and users have already paid the load cost once per session.

Server Side Rendering (SSR)
Every request triggers a server side render. The server fetches data, runs your framework's render function, produces a complete HTML string, and sends it down. The browser gets meaningful HTML immediately, FCP is early. Then the JavaScript bundle arrives and "hydrates" the server rendered HTML, attaching event listeners without re rendering. TTI depends on how large the hydration payload is.

When it fits: pages where content changes frequently (feeds, search results, live scores) or where per request personalisation is required.

Static Site Generation (SSG)
At build time, the framework pre renders every page to static HTML files. Those files are uploaded to a CDN. Every user receives the same file from the edge. TTFB is as low as it can go, you're literally serving a file. There is no server to slow things down or scale up. The cost is that content is frozen until the next build, and build times grow with the number of pages.

When it fits: marketing sites, documentation, blogs, anything where content changes on a publishing cadence rather than user driven real time updates.

Incremental Static Regeneration (ISR)
A middle position between SSG and SSR, pioneered by Next.js. Pages are pre rendered statically, but individual pages can be re validated and re generated in the background after a configured time window (or on demand via a webhook). The user gets a static, CDN cached response most of the time, but stale pages are quietly regenerated without a full site rebuild.

When it fits: e commerce product pages, news articles, profile pages, high volume pages that change occasionally but don't need per request freshness.

The revalidate value is the staleness window from the rendering strategy decision record, not a magic number.

Streaming SSR
A refinement of SSR: instead of waiting for all data to be ready before sending any HTML, the server streams HTML in chunks. The browser can start rendering and parsing resources while the slow parts of the page are still being computed. React 18's Suspense based streaming and HTTP chunked transfer encoding power this. The user sees something on screen sooner; perceived performance improves even when raw data latency does not.

When it fits: any SSR page where some data is fast (the shell, navigation) and some is slow (user specific feed, personalized recommendations). Streaming lets you not block the fast parts on the slow ones.

Islands Architecture
The page is server rendered as mostly static HTML. Only specific interactive regions, "islands", are hydrated with JavaScript. Everything else is inert HTML with zero JS overhead. Astro pioneered this explicitly; Qwik takes it further with resumability (serializing component state into the HTML so hydration is deferred until the exact moment of interaction). The win is dramatic: a mostly static page pays almost no hydration cost.

When it fits: content heavy sites with isolated interactive widgets, a marketing page with a pricing calculator, a documentation site with a copy button, a blog with a comment section.

The hydration cost you cannot ignore.

Every SSR or SSG page that ships JavaScript pays a hydration cost. Hydration is the process of the browser re running your component tree on top of the server rendered HTML to attach event listeners. It is redundant work, you are essentially rendering twice. For small apps this is negligible. For large apps it is a serious TTI tax.

The hydration cost scales with:
Bundle size (larger bundle = more parse and execute time)
Component tree depth (more components = more reconciliation work)
Data payload (larger serialized state = more deserialization)

Partial hydration (islands) addresses this by only hydrating what actually needs it. Progressive hydration addresses it by deferring hydration of below the fold components until they scroll into view.

The edge vs. the origin.

Where your rendering runs matters as much as how. An origin server in us east 1 adds 150, 250 ms of network latency for a user in Tokyo before a single byte is sent. Edge compute (Cloudflare Workers, Vercel Edge Functions, Deno Deploy) runs your render logic in a datacenter close to the user, often under 30 ms of network overhead. The tradeoff: edge runtimes are constrained. You cannot run arbitrary Node.js (no native modules, limited filesystem access, shorter CPU budgets). Database connections at the edge are expensive because most databases don't replicate to every PoP, you end up with a fast edge to user leg and a slow edge to database leg that eats your gains.

The decision matrix:
Static assets and pre rendered HTML: always serve from CDN edge. No debate.
SSR with a regional database: probably better at the origin, close to your data.
SSR with edge compatible data (KV stores, distributed databases, or caching layers): edge runtime can win.
Streaming with personalization headers (A/B test, geo, auth): edge is natural because you can modify the stream without touching the origin.

Content volatility and audience: the two master inputs.

Before touching any framework, answer two questions:

1. How often does this content change?

2. Who is the audience and what do they care about?

These two inputs together, volatility and audience, almost always point to a region of the rendering spectrum. The rest of the decision is about confirming the fit with the criteria you extracted in L02 and applying the dial from L05.

Content volatility is the first fork; audience and SEO needs narrow the remaining branches down to a rendering mode.

The Workflow (copy this).

Run this every time you face a rendering strategy decision. The steps map directly to the method from L03 and the dial from L05.

Step 1: Classify every major page or view by content volatility.

List the distinct page types in your app (home, product detail, search results, user dashboard, checkout, etc.) and assign each a volatility label: static, scheduled, continuous, or. If a single page mixes volatility levels (e.g., a product page with a static description but a live inventory count), note that too, it is a candidate for islands or streaming.

Step 2: State your audience constraints.

Write one sentence each on: (a) whether SEO matters and why, (b) the performance profile of your target user (device class, connection speed, geography), (c) whether personalisation is required and at what granularity (none / cohort level / per user).

Step 3: Translate constraints into measurable criteria.

Pull the criteria framework from L02. For rendering decisions, the typical criteria are:
TTFB (time to first byte): target a number, e.g., p75 200 ms
FCP (first contentful paint): target a number, e.g., p75 1.5 s on 4G mobile
TTI (time to interactive): target a number, e.g., p75 3.5 s
SEO crawlability: binary (is full HTML present in the initial response?)
Infra cost: CDN only vs. compute per request, quantified if possible
Operational complexity: number of moving pieces to deploy, monitor, and debug
Build time / deploy latency: how long between "content changes" and "user sees it"

Weight these. For a marketing site, TTFB and SEO dominate. For a SaaS dashboard, TTI and operational simplicity dominate.

Step 4: Generate your candidate options.

Based on steps 1, 3, name two to four realistic rendering strategies for the app. Don't list all six modes for the sake of it, name only the ones that plausibly fit. Common candidates for a given profile:
Public content site: SSG vs. ISR vs. SSR
Mixed public/auth app: SSG for marketing + CSR for app shell vs. SSR throughout vs. hybrid per route
High volume e commerce: SSG+ISR vs. edge SSR

Step 5: Score each candidate against each criterion.

Use a simple 1, 3 scale (1 = poor fit, 2 = acceptable, 3 = strong fit) or a quantitative estimate where you have data. For criteria you are uncertain about, note the uncertainty rather than guessing. A table works well.

Step 6: Apply the dial.

For each serious candidate, name the "ship faster" version and the "hardened" version explicitly:
Ship faster: what is the simplest implementation of this strategy, fewest moving parts, lowest ops burden, fastest to production?
Hardened: what does the robust, production tuned version look like, edge delivery, cache invalidation strategy, monitoring, fallbacks?

Name the debt the fast version incurs. Name the operational burden the hardened version adds.

Step 7: State your decision and record it.

Pick the strategy. Write the decision record (see "Produce the Artifact" below). The record captures not just what you chose but why the alternatives lost, what assumptions the choice rests on, and under what conditions you should revisit.

Produce the Artifact.

Below is a worked example. The scenario: a mid size recipe and meal planning app. It has a public recipe catalog ( 50,000 recipes), a personalised meal planner (authenticated users), and a weekly "featured recipes" editorial section updated by a small content team. SEO on the catalog is a primary acquisition channel.

Rendering Strategy Decision Record, RecipePlan App.

Date: 2026 06 13
Author: your name
Status: Proposed

App profile.

Criteria and weights.

Candidate strategies.

Option A, SSG for catalog + CSR for planner
Pre render all recipe pages at build time. Serve from CDN. The planner is a separate authenticated SPA shell, full CSR.

Option B, ISR for catalog + SSR for planner
Render recipe pages on first request then cache at edge with a 1 hour TTL. Re render on demand via webhook when content changes. SSR the planner per request.

Option C, SSR throughout
Full server render for every route. Single deployment target. No static phase.

Option D, SSG for catalog + SSR for planner (hybrid per route)
Pre render the catalog at build time. SSR only the authenticated routes. Same framework handles both; the CDN serves static pages directly and routes auth requests to the server.

Scoring.

Option C's TTFB on catalog assumes origin server in us east 1; 150+ ms baseline for non US users before rendering begins.
Option A and D: with 50k pages and 20 edits/day, a full rebuild takes 12, 18 minutes on current CI. This is within the stated 30 minute tolerance but approaching it.

Decision: Option B, ISR for catalog + SSR for planner.

ISR wins over pure SSG because it solves the build latency risk without sacrificing CDN delivery. Recipe pages are served from edge cache (TTFB 50 ms at CDN PoPs) and are freshened within 1 hour of any content edit, with an on demand revalidation webhook for urgent corrections. The planner is SSR per request; it's authenticated and personalised so caching at the CDN layer would require per user cache keys, which eliminates the cost benefit.

Option C was eliminated primarily on infra cost and TTFB. Serving 50k recipes from an origin server means paying compute for every catalog view and incurring network latency for non local users, both unnecessary given the low content volatility.

Option A was close, but the build latency ceiling is already being approached. If the content team grows or the catalog expands to 200k pages, the build time crosses the 30 minute tolerance. ISR avoids that ceiling.

The dial: ship faster default vs. hardened variant.

Ship faster default (ship in week 1)
Deploy Next.js with getStaticProps + on all recipe routes
SSR the route segment with getServerSideProps
Host on Vercel or similar PaaS that handles ISR out of the box
No custom CDN config; the platform CDN is good enough to start
No on demand revalidation webhook yet, rely on time based TTL

Debt incurred:
Content changes take up to 1 hour to propagate (acceptable per current SLA, but no escape hatch for urgent corrections)
No explicit cache monitoring; you won't know if ISR revalidation is silently failing
SSR planner has no fallback if the data layer is slow; a slow query blocks the response

Hardened variant (sprint 3, 4)
Add an on demand revalidation webhook triggered by the CMS on publish; urgent corrections propagate in 5 minutes
Instrument TTFB and cache hit ratio per route segment (Vercel Analytics or custom header logging)
Add Suspense streaming boundaries to the planner so slow personalization data doesn't block the shell render
Configure stale while revalidate behavior explicitly; add a header for the catalog routes to control CDN behavior across providers
Add a fallback UI for the planner when SSR data fetch exceeds 2 seconds (skeleton + deferred hydration)

Operational burden added:
CMS webhook endpoint to build, secure, and monitor
Cache invalidation observability (you need to know when it breaks)
Streaming boundaries require careful data dependency mapping

Assumptions and revisit triggers.

(End of worked example)

Pitfalls.

Pitfall 1: Choosing the rendering strategy based on the framework you already know.

The symptom: "We're a Next.js shop, so we'll use SSR." The fix: run the method first. The framework is a constraint you apply after you know the target strategy, not before. If your analysis lands on SSG heavy with islands, a framework that treats SSR as the default path will fight you. Let the strategy drive the framework choice, not the reverse.

Pitfall 2: Treating ISR as a free lunch.

ISR is genuinely useful but it introduces a distributed caching problem. Pages can be stale for the full TTL window. Different CDN PoPs can serve different versions of the same page simultaneously during revalidation. If your content has correctness requirements (pricing, availability, legal text), ISR's stale window is a bug, not a tradeoff. Either use a short TTL (which increases revalidation load) or add on demand invalidation. Document the staleness window explicitly in your decision record.

Pitfall 3: Ignoring hydration cost on "SSR" pages.

Teams add SSR to improve FCP and are baffled when their Lighthouse TTI score is still terrible. FCP improved, the user sees content sooner. But TTI didn't because the 400 KB JavaScript bundle takes 4 seconds to parse and execute on a mid range Android phone, and hydration blocks interactivity. SSR improves FCP; it does nothing for TTI unless you also reduce the JS payload. If you care about TTI, measure it separately and use bundle analysis, code splitting, and partial hydration to address it.

Pitfall 4: SSG on large catalogs without a build time strategy.

A 100,000 page site with a 5 second average build time per page takes 138 hours to build. Obviously nobody waits for that, but the degraded version is still painful: a 10 minute full rebuild blocks deployments and frustrates the content team. The fix is not "don't use SSG" but "use ISR for the long tail and SSG only for the high traffic head, and/or use incremental builds that only rebuild changed pages."

Pitfall 5: Serving SSR from a single region origin for a global audience.

You added SSR, FCP improved in your local testing, you shipped, and your European users still see 2 second TTFBs because your server is in Ohio. TTFB is a network and compute problem; SSR solves the compute per request part but adds nothing to the network part. The network part is solved by edge delivery. If your SSR renders can run at the edge (no native Node.js modules, edge compatible data access), move them there. If they can't, put a CDN in front and cache aggressively where personalisation allows.

Pitfall 6: Mixing rendering modes without documenting the routing contract.

Many apps end up with SSG for marketing, SSR for authenticated routes, and CSR for the in app shell, which is a legitimate and good pattern. The pitfall is not documenting which routes use which mode, so the next engineer adds a getServerSideProps to a statically generated marketing page (now it's silently SSR and serving from origin instead of CDN) or adds client side navigation that jumps from a hydrated CSR app into a server rendered page and creates a jarring full page reload. Document the routing contract: which path prefixes are static, which are server rendered, which are client rendered.

Pitfall 7: Conflating "we use React" with "we have to hydrate everything."

The islands architecture and partial hydration approaches exist in the React ecosystem (via Astro, or via manual lazy loading of interactive components). You do not have to hydrate the entire page just because the page was built with React components. If 80% of your page is inert content and 20% is interactive, only 20% needs hydration JS. Audit your interactivity budget before defaulting to full hydration.

Terms Used.

CSR (Client Side Rendering): The server sends a minimal HTML shell; the browser executes JavaScript to fetch data and construct the full DOM. FCP is late; SEO requires additional tooling.

SSR (Server Side Rendering): The server renders a complete HTML document on each request. FCP is early; TTI depends on hydration cost.

SSG (Static Site Generation): Pages are pre rendered at build time and served as static files from a CDN. TTFB is minimal; content is frozen until the next build.

ISR (Incremental Static Regeneration): Pre rendered static pages that are re generated in the background after a configured TTL expires or on an explicit revalidation signal. Combines CDN delivery with eventual freshness.

Streaming SSR: Server sends HTML in chunks over a persistent HTTP connection as data becomes available, rather than buffering the full render. Improves perceived performance for pages with heterogeneous data latency.

Islands Architecture: A page rendering approach where the majority of the page is inert server rendered HTML and only explicitly designated interactive regions ("islands") are hydrated with JavaScript.

Hydration: The browser side process of attaching JavaScript event listeners and state to server rendered HTML, making it interactive. Hydration is redundant rendering work, it re runs component logic the server already ran.

Partial Hydration: Only hydrating the interactive components on a page rather than the entire component tree. Reduces TTI on content heavy pages.

Progressive Hydration: Deferring hydration of off screen components until they enter the viewport, spreading the hydration cost over time.

TTFB (Time to First Byte): How long from the request being sent until the first byte of the response arrives. Affected by server location, compute time, and network latency.

FCP (First Contentful Paint): How long until the browser renders the first non empty content (text, image). Affected by TTFB and how much meaningful content is in the initial HTML.

TTI (Time to Interactive): How long until the page is reliably responsive to user input. Affected by JavaScript bundle size and hydration cost.

Edge compute: Running server side logic in a CDN provider's network close to the user, rather than a centralised origin server. Low network latency; constrained runtime environment.

Stale while revalidate: A caching pattern where a stale (expired) cached response is served immediately while a fresh version is fetched in the background, trading correctness for perceived speed.

Content volatility: How frequently the content on a given page changes relative to how frequently users request it. The primary input to rendering mode selection.

Revalidation webhook: A server endpoint that, when called (typically by a CMS on content publish), triggers immediate cache invalidation and re generation of affected pages in an ISR setup.

Going Deeper.

Measure before you commit. Before finalising a rendering strategy, run a Lighthouse audit or WebPageTest on a representative prototype of your heaviest page type in each candidate mode. Synthetic numbers in your scoring table are useful; real measurements from a staging environment are better.

Read on hydration cost specifically:
Miško Hevery's writing on Qwik and resumability is the clearest articulation of why traditional hydration is wasteful and what an alternative looks like.
The Astro docs section on the islands architecture explains partial hydration concretely with before/after JS payload numbers.
Ryan Carniato's "Why Efficient Hydration in JavaScript Frameworks is so Challenging" (dev.to) walks through the mechanics of reconciliation during hydration.

Practice the drill:
Take an app you know well, a side project, a past employer's product, anything you can reason about concretely. Apply steps 1, 7 of the workflow above. The goal is not to produce a perfect record; it's to practice translating "I know this app" into "I have explicit criteria and I can score options against them." The discomfort you feel when you try to put a number on "infra cost" or "operational complexity" is the point, that discomfort surfaces the assumptions you normally leave implicit.

Bridge to L07:
Rendering strategy sets the outer shape: where HTML is produced and when. But the framework you use to produce it, the state model that populates it, and the data layer that feeds that state all have to be compatible with the rendering strategy you just chose. SSR constraints the data fetching pattern (you must be able to fetch on the server, often without browser only APIs). ISR constrains how you think about per user state (it cannot live in the static layer). Streaming constrains how you compose Suspense boundaries. L07 treats framework, state, and data as a coupled system and shows how a mismatch between any two of them surfaces as bugs, performance problems, or architectural regret.


Part 11. Framework State And Data.

Framework, State, and Data Boundaries.
Three decisions, one system: Framework choice, state placement, and data fetching are a coupled system, evaluate them together or regret them separately.

Tier: Advanced Lesson handle: A state and data architecture diagram for a non trivial feature: every piece of state mapped to its justified home, a fetching/caching strategy with explicit invalidation rules, and a stated performance budget the framework choice must respect.

Intuition.

Imagine you are renovating a kitchen. You pick cabinets first because you like the style. Then you pick appliances, but the refrigerator is too wide for the cabinet run you already committed to. Then you hire an electrician and discover the appliance layout requires moving a load bearing wall. Each decision felt reasonable in isolation. Together they produced a kitchen you can barely cook in.

Frontend architecture does this constantly. A team picks React because everyone knows it. Three months later they add Redux because props are getting messy. Six months after that they add React Query because the Redux thunks handling server data have become unmaintainable. A year in, they have three state systems that barely know about each other, a bundle that takes four seconds to parse on a mid tier phone, and a hiring requirement that reads "must know React + Redux + React Query + TypeScript", a stack assembled by accident.

The right mental model: framework, state placement, and data fetching are a single coupled system, not three independent choices. The framework constrains the state primitives available to you. Your state placement decisions determine which data needs to cross network boundaries and how often. Your data fetching strategy determines whether your state layer is managing server data (a trap) or just UI state (its actual job). Your performance budget, how much JavaScript you can afford to ship, constrains all three.

Evaluate them together, in that order: performance budget first, framework second, state and data strategy third.

What's Actually Happening.

The coupling mechanism.

The three decisions are coupled through four concrete mechanisms:

1. State primitives are framework specific. React gives you useState, useReducer, context, and (via concurrent features) useDeferredValue and useTransition. Svelte gives you reactive assignments and stores. Vue gives you ref, reactive, and Pinia. Solid gives you fine grained signals. If you need optimistic updates with rollback, you need to know whether your framework's state primitive supports that pattern before committing to a data fetching strategy. If you decide to use Svelte stores but then realize you need React Server Components for your rendering strategy (from L06), you have a conflict at the foundation.

2. Server state in client state doubles your consistency problem. When you fetch a list of orders and put it in a Redux slice, you now have two sources of truth: the database and your Redux store. You have to write code to keep them in sync. Every mutation must update both. Every cache invalidation must be explicit. Most teams underestimate how much code this is, it is typically 30, 50% of their state management code, and overestimate how well they will do it. The right answer is: server state lives in a server state library (TanStack Query, SWR, Apollo) and is not modeled as client state at all. This is not a library preference; it is a recognition that the problem is different.

3. Bundle size is a forcing function. A 200 KB JavaScript budget (compressed) does not accommodate React (45 KB) + React Router (25 KB) + Redux Toolkit (15 KB) + React Query (13 KB) + your application code. Something has to give. If you set the budget after choosing the stack, you have already failed. The budget is a constraint that belongs at the top of the evaluation, not the bottom. For a content heavy site targeting users in Southeast Asia or sub Saharan Africa, this budget may be 80 KB total. For a SaaS dashboard behind a login used on corporate laptops, it may be 600 KB. Neither number is wrong, but they imply entirely different framework choices.

4. Code splitting boundaries are seams, not free. Every dynamic import is a waterfall: the browser must fetch the bundle, parse it, execute it, then render. A route split boundary on a slow network is a 1, 3 second blank screen. If your feature is large enough that you need to code split it, you must account for that latency in your UX design, your loading states, and your prefetch strategy. These decisions feed back into your framework choice: React's Suspense is designed for this; a vanilla JS module graph handles it differently.

The state placement spectrum.

State placement is not a binary (local vs global). It is a spectrum with at least five distinct positions:

The most common mistake is using a client store for server state. This leads to the consistency problem described above. The second most common mistake is lifting state too high too early, putting everything in a global store because "we might need it later." Global state has a real cost: it makes components harder to test, harder to reuse, and harder to reason about because their behavior depends on ambient global shape.

The right rule: state lives at the lowest point in the tree where all its consumers can reach it. When that point is a server, server state tooling handles it. When that point is a single component, useState handles it. Global stores are for a small category of genuinely global client owned state.

The server state trap in detail.

Consider an order management feature. You fetch a list of orders. A user cancels one. What has to happen?

Without a server state library:
Call the cancel API.
If it succeeds, find the order in your Redux slice and update its status field.
Handle optimistic update if you want snappy UX: update the store before the API call, then roll back if it fails.
If another tab or user cancels a different order, your store does not know, it will show stale data until the next full refetch, which you probably do not have scheduled.
If the component unmounts and remounts, you have to decide: refetch from scratch, or trust the store? If you trust the store, you show stale data. If you refetch, you have a loading flash.

With TanStack Query:
Call the cancel mutation. The mutation's onSuccess callback calls.
TanStack Query refetches the orders list automatically.
Optimistic updates are a first class feature with built in rollback.
Stale while revalidate is configurable per query: you control how long data is "fresh" before a background refetch fires.
Deduplication is automatic: two components mounting simultaneously that both want the orders list result in one network request.

The library did not save you from complexity. It identified the correct complexity, cache invalidation, deduplication, background revalidation, and gave it a home where the solutions are reusable.

The onMutate snapshot and onError rollback are the two halves of an optimistic update, write both or write neither.

Performance budgets as forcing functions.

A performance budget is a measurable ceiling: "Time to Interactive must be under 3 seconds on a Moto G4 on a 4G connection" or "First Contentful Paint must be under 1.5 seconds." The budget is derived from your audience (L06 was the right place to start thinking about this) and from your business goals (a 100ms delay in page load is correlated with a roughly 1% drop in conversion, the actual number varies, but the direction is consistent).

Translating a performance budget to a framework constraint:
TTI 3s on mid tier mobile, 4G: Total JavaScript parse + execute time must stay under roughly 2s (leaving room for HTML, CSS, and network). On a Moto G4 class CPU (roughly 4x slower than a MacBook), that is about 500 KB of uncompressed JS you can afford to execute. This rules out heavy framework + router + state library combinations unless you are aggressive about code splitting and tree shaking.
TTI 1.5s on mid tier mobile: You are likely looking at a zero JS or minimal JS rendering approach (Astro, server side rendering with minimal hydration), or a framework with extremely small runtime (Solid at 7 KB, Svelte at near zero runtime).
No strict performance budget, internal tool: You have more latitude. React + Redux Toolkit + TanStack Query on a corporate laptop is fine.

The budget is not a preference. It is a constraint. Frame it as: "The framework choice must fit within this budget when code split to the feature boundary." If it does not fit, you do not relax the budget, you choose a different framework or a heavier code splitting strategy.

The Workflow (Copy This).

This is the procedure for evaluating framework, state, and data as a coupled system. Run it once per major feature surface or application. Do not run it per component.

Step 1: Anchor the performance budget (30 minutes).

Write down three numbers:
Target device: e.g., "Moto G4 class CPU, 4G connection" or "MacBook Pro, broadband."
Target metric: e.g., "Time to Interactive 3s" or "Largest Contentful Paint 2s."
JavaScript budget (KB, uncompressed): Derive this from WebPageTest or Lighthouse on a representative competitor or your existing app. A common heuristic: if TTI must be under 3s on mid tier mobile, your total JS budget is around 300, 500 KB parsed and executed, not just transferred.

This number is your hard ceiling. Everything downstream must fit inside it.

Step 2: Inventory the state in your feature (45 minutes).

Take a concrete feature, not "the app," but a specific feature like "the checkout flow" or "the order management screen." List every piece of state the feature needs. For each, answer four questions:
What is it? (e.g., "the list of orders," "the selected filter value," "whether the cancel modal is open")
Who owns it? (A single component? Multiple siblings? The whole app?)
Does it originate from a server? (If yes, it is server state by definition.)
How often does it change, and what triggers the change? (User action? Timer? Server push?)

Do not place it yet. Just inventory.

Step 3: Place each piece of state on the spectrum.

For each item in your inventory, assign a home using this decision tree:

Write this as a table. Every row must have a justified home. "We might need it later" is not a justification.

Step 4: Design the fetching and caching strategy.

For each piece of server state, answer:
What query key identifies it? (e.g., )
What is the stale time? (How long after a fetch is the data considered fresh? Zero means "always refetch on mount." 60s means "use cached data for 60 seconds before considering a background refetch." For a financial dashboard, this might be 0. For a product catalog, it might be 5 minutes.)
What mutations invalidate it? (When the user cancels an order, which query keys need to be invalidated?)
Do you need optimistic updates? (If yes, write the rollback path explicitly, not just "it rolls back on error." What does the rollback actually do?)
Is there a background refetch interval? (For live data, yes. For historical data, no.)

Write this as a cache contract. One row per query key.

Step 5: Map code split boundaries.

For your feature, identify:
Which routes or views can be loaded lazily (after the initial paint)?
Which dependencies are shared across split boundaries (and must therefore live in a shared chunk)?
What is the load on demand latency you are willing to tolerate? (For a route transition, 500ms is usually acceptable. For a hover tooltip, it is not.)

Draw the boundary in your diagram. Annotate each chunk with its estimated size. If a chunk exceeds your JavaScript budget, flag it now.

Step 6: Select the framework against the budget.

Now, not before, compare framework options against your budget. For each candidate:
Runtime size: React core is 45 KB (gzipped). Svelte is near zero (it compiles away). Solid is 7 KB. Vue 3 is 22 KB. Angular is 65 KB+ depending on configuration.
Ecosystem tax: If you need routing, add the router. If you need a state library, add it. If you need a server state library, add it. What does the stack weigh fully assembled?
Does the assembled stack fit inside the budget?
Hiring and longevity: How many engineers in your city or target hiring market know this framework? How long has it been maintained? This is a real cost, not a vibe.

Choose the framework that fits the budget and the team. Document the choice as a decision record (the format is in L04).

Step 7: Validate coherence.

Read back your decisions as a system:
Does the framework support the state primitives your placement decisions need? (e.g., if you are using React, does your server state library integrate with React's Suspense model the way you expect?)
Do your code split boundaries respect your stale time choices? (If you lazy load a route that contains a query with a 0 second stale time, users will see a loading flash every navigation, is that acceptable?)
Does the assembled stack fit in the budget?
Is there any state you placed in a client store that is actually server state? If yes, move it.

If any answer is "no," iterate from the relevant step, not from the beginning.

Produce the Artifact.

The artifact for this rung is a state and data architecture document for a concrete feature. Use this skeleton and fill it in for your own feature. The example uses an "Order Management" screen from a B2B SaaS app.

Example: Order Management Screen, State & Data Architecture.

Feature scope: An order management screen with a filterable, paginated list of orders; per order detail drawer; and ability to cancel or re route an order.

Performance budget:
Device: Corporate laptop, broadband (permissive budget, this is an internal tool)
Target metric: Time to Interactive 2s on first load; route transition 500ms
JS budget: 600 KB uncompressed for the full authenticated app shell + this feature

State inventory and placement.

Cache contracts.

Invalidation rules:
cancelOrder on order X: invalidate (all filter combinations) and.
rerouteOrder on order X: same as above.
Rationale: invalidating all orders filter combinations is safe here because the list is paginated and shallow (first page only). If the list had hundreds of variants cached, we would be more surgical. At current scale, broad invalidation is simpler and correct.

Optimistic update for cancel:
On mutation start: find the order in the cache and set.
On mutation error: roll back via the onError context snapshot TanStack Query provides (the library captures the previous state at mutation start and passes it to onError).
On mutation settle: invalidate the query to get the authoritative server state.

Code split boundaries.

Estimated chunk sizes (uncompressed):
App shell (React + React Router + TanStack Query + Zustand + auth context): 180 KB
route chunk (table, filters, shared types): 95 KB
OrderDetailDrawer: 40 KB (loaded on first drawer open; Suspense boundary wraps it)
CancelModal: 15 KB (loaded on first cancel attempt)
Total for authenticated orders flow: 330 KB, within 600 KB budget.

Framework selection rationale.

Chosen: React 18 + TanStack Query v5 + Zustand + React Router v6

Budget fit: 330 KB for the orders feature, within the 600 KB budget for the full authenticated app. The permissive budget (corporate laptop, broadband) makes React's 45 KB runtime acceptable.

State primitive fit: React's Suspense + TanStack Query's suspense mode is used for OrderDetailDrawer, the drawer renders a that shows a skeleton while the order detail query resolves. This requires React 18+ concurrent features, which is why React 17 was not chosen.

Hiring fit: Engineering team of 8; 7 know React. Switching to Svelte or Solid would require retraining and is not justified for an internal tool with this budget.

Longevity: React is maintained by Meta with a large ecosystem. TanStack Query is actively maintained and framework agnostic if we migrate later. Zustand is small and replaceable. These are defensible choices at this scale.

What was rejected and why:
Redux Toolkit: would have required modeling server state as client state (the order list in a Redux slice). Rejected because it creates the consistency problem described above.
Apollo Client: correct for the server state problem, but we have a REST API, not GraphQL. Apollo's normalized cache is powerful but overkill for REST; TanStack Query fits the REST mental model better.
Jotai instead of Zustand: both are valid. Zustand chosen because activeFilters needs to be accessed outside the React tree (for URL sync logic), and Zustand's store is importable without hooks.

Blank template (fill this in for your own feature).

Pitfalls.

Pitfall 1: Deciding the framework before the budget.

What it looks like: "We always use React, so we will use React here." The budget is computed after the fact and discovered to be over.

The fix: State the budget first. Let it constrain the framework choice. If the team has only React experience, that is a legitimate input to the decision, but it does not override a hard performance ceiling. If React genuinely exceeds the budget, the right answer is either to invest in aggressive code splitting, to use a lighter framework, or to escalate the constraint (maybe the budget was wrong). It is not to ignore the budget.

Pitfall 2: Modeling server state as client state.

What it looks like: A Redux slice called ordersSlice with fields like items, loading, error, and reducers like FETCH ORDERS SUCCESS, CANCEL ORDER OPTIMISTIC, CANCEL ORDER ROLLBACK. The slice is manually kept in sync with the server.

The fix: Ask of every piece of state: "Did this originate from a server, or will it be persisted to one?" If yes, it belongs in a server state library. The line is clear. Slice based patterns were correct for an era before server state libraries matured. They are the wrong tool for the job in 2025.

Pitfall 3: Global store for everything.

What it looks like: Every piece of state, including isModalOpen, hoveredRowId, and localSearchText, is in a Zustand or Redux store "for consistency."

The fix: Use the placement decision tree honestly. Local state has no overhead, is trivial to reason about, and does not affect any other component. Putting it in a global store adds indirection without benefit. Reserve global stores for state with multiple producers, multiple consumers, or persistence requirements.

Pitfall 4: Cache invalidation by intuition.

What it looks like: "We invalidate the orders list after a mutation, I think." Nobody has written down which mutations invalidate which query keys. A new engineer adds a bulkExport mutation and forgets to invalidate the list. The UI shows stale data for 30 seconds until the stale time expires.

The fix: Write the cache contract as a table, as shown in the artifact. Every mutation has an explicit list of query keys it invalidates. This is reviewed in code review. It is not implicit knowledge.

Pitfall 5: Code splitting at the wrong granularity.

What it looks like: Either (a) no code splitting at all, the entire app ships in one 800 KB bundle, or (b) every component is lazily loaded, producing dozens of waterfall requests on page load.

The fix: Split at route boundaries first. That is almost always enough. Then identify large sub components that are not shown on initial render (drawers, modals, rich editors) and lazy load those. Do not split smaller than 30, 50 KB chunks; the network round trip overhead is not worth it for small chunks on a fast connection, and on a slow connection you want fewer round trips, not more.

Pitfall 6: Optimistic updates without explicit rollback.

What it looks like: The code does queryClient.setQueryData to apply an optimistic update but does not handle the error case. The mutation fails silently; the UI shows the optimistic state permanently.

The fix: Every optimistic update must have an onError handler that restores the previous state. TanStack Query's mutation API passes the snapshot of the previous state to onError via the context object, you capture it in onMutate and restore it in onError. Write this pattern completely or do not write it at all.

Pitfall 7: Ignoring framework lock in at scale.

What it looks like: Five years in, the team wants to adopt React Server Components, but they chose a version of React and a routing library that predate RSC and cannot be migrated without rewriting half the app.

The fix: When selecting a framework, identify the one way door decisions within the framework ecosystem, not just between frameworks. The router choice is a one way door: changing it later means rewriting every route. The rendering model choice (client only SPA vs SSR vs RSC) is a one way door. Document these as nested decision records. Set a calendar reminder to revisit when the framework major version changes.

Terms Used.
Performance budget: A measurable ceiling for a runtime performance metric (e.g., TTI, LCP, JS parse time) derived from audience device and network characteristics and used as a hard constraint on architectural choices.
Time to Interactive (TTI): The point at which the page is both visually rendered and responsive to user input; blocked primarily by JavaScript parse and execution time.
Server state: Any data that originates from a remote server and has a lifecycle involving staleness, background revalidation, and consistency with other clients. Distinct from client state in that it is not fully owned by the client.
Client state: Data that is fully owned and originated by the client, UI toggles, selection state, wizard step, user preferences not yet persisted.
Stale time: A cache configuration value specifying how long after a fetch a piece of server state is considered "fresh." During the fresh window, no background refetch is triggered on component mount or window focus.
Cache invalidation: The act of marking a cached query as stale (or removing it) so that the next consumer triggers a fresh network request. Triggered explicitly by mutations.
Optimistic update: Applying an anticipated mutation result to the local cache before the server confirms it, for the purpose of snappy UI. Requires an explicit rollback path.
Query key: A serializable identifier (typically an array) that uniquely addresses a cached query in a server state library. Determines deduplication and invalidation targeting.
Code splitting: Dividing a JavaScript application into separate chunks loaded on demand rather than all upfront. Implemented via dynamic import and a bundler (Webpack, Vite, etc.).
Bundle: The output file(s) of a JavaScript build process. Size is measured before and after compression (gzip/brotli); runtime performance is governed by uncompressed parse and execution cost.
Hydration: The process of attaching JavaScript event handlers to server rendered HTML, making it interactive. A cost paid on the client after the initial HTML is rendered.
State lifting: Moving state to a common ancestor component so that multiple children can read and write it. Appropriate for small trees; becomes unwieldy at large depths.
Context (React): A mechanism for passing data through a component tree without explicit prop drilling. Best for stable, infrequently changing ambient values. Re renders all consumers on every change, a real cost for high frequency state.
Conway's Law: The observation that systems tend to mirror the communication structure of the organizations that build them. Relevant to framework and state decisions when multiple teams share a frontend.
Waterfall (loading): A sequence of dependent network requests where each cannot start until the previous completes. A common consequence of aggressive code splitting or deeply nested lazy loads.

Going Deeper.

Practice: Take a feature you have already shipped. Reconstruct its state inventory after the fact. Identify every piece of server state that ended up in a client store. Count the number of reducers or effects that exist solely to keep that client store in sync with the server. That number is the cost of the mistake, and the case you bring to your next architecture conversation.

Read:
Dominik Dorfmeister ("TkDodo"), his blog series "Practical React Query" is the canonical explanation of why server state and client state are different problems. Start with "React Query as a State Manager."
The Zustand README's section on "Flux inspired practice" explains when you do and do not need a global store.
The Chrome DevTools performance profiler's "Bottom Up" view, filtered to "Scripting," shows you how much of your TTI budget JavaScript is consuming. Run it on a throttled CPU before you commit to a stack.
Addy Osmani's "JavaScript Start Up Performance" (2017) is dated on specifics but the CPU cost model for parse/compile/execute is still accurate.

Next rung, L08: Styling and Design System: Build vs Buy. Now that you have the framework and state decisions locked, you face a quieter but equally costly decision: how to style the components those decisions produce. L08 applies the same evaluation method to runtime vs zero runtime CSS in JS, utility classes, and the build vs buy decision for a design system. The question is not "which CSS approach is best", it is "what is the total cost of ownership of each, given the team size, design system maturity, and performance constraints you have just documented."


Part 12. Styling And Design System.

Styling and Design System: Build vs Buy.
The undifferentiated work trap: Styling and design systems are where teams quietly sink years of effort into infrastructure that could have been bought, borrowed, or deliberately avoided.

Tier: Advanced Lesson handle: Write a build vs buy decision record for a design system plus a styling strategy choice, including a total cost of ownership comparison and the ongoing operational/governance burden of each option.

Intuition.

Imagine you are opening a restaurant. You need plates. You could:
Commission a ceramicist to hand throw every piece to your exact specification, perfectly branded, the right weight, the exact color of your walls. Six months, a full time artisan, $40,000.
Buy from a restaurant supplier, white, heavy, stackable, dishwasher safe, available tomorrow for $800. Put your food on them. Nobody comes for the plates.
Buy and brand, same supplier plates, but you pick the shape and add a small logo stamp. Two weeks, $2,000.

Most restaurants correctly buy plates. A few restaurants, Per Se, Noma, commission ceramics, because the plate is the experience and they have the budget and expertise to maintain it. Most restaurants that commission plates regret it within a year when they chip and the artisan has moved to Lisbon.

Design systems and styling strategies work the same way. The question is never "what would be ideal in a perfect world?" The question is: "What is the minimum governed system that lets us ship product at our scale, without a dedicated team of design system engineers to maintain it?"

The styling layer and the component library are two separable but entangled decisions. You pick your styling strategy first (it constrains what you can use), then decide how much of the design system you build vs buy vs extend. Most teams collapse these into "we'll figure it out as we go" and discover eighteen months later that they have three ways to express a button and no one who owns the debt.

What's actually happening.

The styling strategy axis.

Styling tools sit on a spectrum defined by two orthogonal pressures: when styles are resolved (runtime vs compile time) and how styles are expressed (semantic class names vs utility classes vs CSS in JS).

Runtime CSS in JS (styled components, Emotion, vanilla extract's runtime mode): styles are generated and injected into the DOM at runtime via JavaScript. The bundle includes a style engine. Benefits: full dynamic theming, colocation of styles with components, prop driven style logic with no extra indirection. Costs: JS parse time for the style engine, style recalculation on every theme change, hydration complexity with SSR (the server must serialize the style sheet and inject it into HTML so the client doesn't flash unstyled content), and bundle size. On a low powered Android phone, styled components adds 15 30ms of scripting time before any paint, not catastrophic, but measurable and non recoverable.

Zero runtime / compiled CSS in JS (vanilla extract static mode, Linaria, Panda CSS, StyleX): styles are extracted at build time to static files. The component ships with a deterministic class name; no style engine runs in the browser. Benefits: no runtime cost, full SSR/streaming compatibility, works with static site generators. Costs: you lose fully dynamic, prop driven styles that depend on arbitrary runtime values (you can still theme via CSS custom properties, but you cannot compute a color from a JavaScript expression at runtime). The authoring model feels like CSS in JS but the output is vanilla CSS.

Utility first (Tailwind CSS, UnoCSS): styles are expressed as atomic utility classes in markup. The build tool tree shakes to emit only the classes your markup actually uses. Benefits: near zero unused CSS, no naming overhead, predictable specificity (almost all utilities are single class), excellent SSR compatibility, no runtime, well understood performance ceiling. Costs: markup verbosity, moving logic from CSS to markup can feel regressive, large components become hard to read without abstraction (which is the point, components are the abstraction), and the design token layer must be configured in tailwind.config.js rather than CSS variables (though these can coexist).

Plain CSS / CSS Modules: CSS Modules scope class names at build time but otherwise emit ordinary CSS. Plain CSS with custom properties and a well structured cascade can be highly maintainable. It has no runtime cost, full SSR compatibility, and requires no special build tooling beyond what webpack/Vite already do. It is underrated by teams chasing novelty.

The design system axis.

Separately from how you write styles, you must decide what you build, the component vocabulary and token system your product shares.

Build from scratch: you implement every component, Button, Modal, Select, DatePicker, DataTable, Toast, Combobox. You define your own token schema. You own accessibility. You write your own tests. You write your own documentation. This sounds empowering. It is also 12 36 person months of work before you have a production grade system, and that is before maintenance, versioning, theming, and the four engineers who will eventually quit and leave no one who knows why the z index system works the way it does.

Adopt headless / unstyled primitives (Radix UI, React Aria, Headless UI, Ariakit): you get fully accessible, keyboard navigable behavior for complex interactive components, with no opinions on visual appearance. You bring your own styling strategy. This is the most powerful pattern for product teams that need bespoke visuals but cannot afford to reimplement focus trapping, ARIA roles, and keyboard navigation for every modal and combobox from scratch.

Extend a pre styled component library (shadcn/ui on top of Radix, Chakra UI, Mantine, Ant Design): you copy or install components that are both behavioral and visual, then customize. This trades visual flexibility for a much lower floor, you can ship a polished UI on day one. The risk is the "escape velocity" problem: once the library's opinions diverge from your product direction, you are fighting the library's CSS specificity or prop API on every feature.

Adopt a full design system (Material UI, Ant Design, Spectrum/Adobe): a complete, opinionated design language. Best for internal tools, enterprise dashboards, or apps where visual differentiation is low priority. Worst for consumer products where the "MUI look" undercuts brand.

Total Cost of Ownership (TCO).

This is the staff level framing. The question is not "how long does it take to build v1?" The question is: "What does this choice cost to maintain for three years, including all indirect costs?"

For a bespoke system, TCO includes:
Initial build time (commonly underestimated by 2 4x)
Accessibility audits and fixes (ongoing)
Documentation maintenance
Consumer friction when APIs change (internal migration cost)
The cost of engineer time spent maintaining the system instead of shipping features
Design engineer sync overhead for every new component

For an adopted system, TCO includes:
Integration and customization time upfront
Cost of upstream breaking changes (major version migrations, Chakra v2 becomes v3, MUI v4 becomes v5 are both multi week migrations at scale)
The "escape velocity" cost when the library's design language diverges from yours
Runtime cost of a library you only use 30% of (if it cannot be tree shaken)
Governance: who decides when to upgrade? Who tests the upgrade? Who communicates breaking changes to consumers?

Neither is free. The analysis must be honest about both.

Governance burden.

This is the hidden weight of the build option that teams systematically ignore. A design system is not a library you write once; it is a product with consumers, versioning, a changelog, a deprecation policy, and release cadence. Someone must own it. The moment you ship a component that other teams use, you have taken on a support contract. That contract costs attention, and attention is the scarcest resource in engineering.

The governance questions that must be answered before you build:
Who is the design system's product owner?
What is the release cadence?
How are breaking changes communicated?
What is the contribution model, can any engineer add a component, or does it go through review?
What is the deprecation policy?
Who writes the docs?
Who owns accessibility?

If you cannot answer all of these before you start, you are not building a design system. You are building a component dumping ground with no owner.

The workflow (copy this).

Use this procedure when you need to make (or audit) a styling strategy and design system decision.

Step 1. Establish your non negotiables.
List the hard constraints before evaluating options. Common non negotiables: SSR/streaming required (rules out most runtime CSS in JS), bundle size budget (rules out heavy style engines), accessibility compliance level (rules out any option without tested primitives), theming across tenant brands (requires CSS custom properties or a compile time token system), existing team CSS expertise (raises the cost of a full paradigm shift).

Step 2. Map your product's visual differentiation need.
Ask: "Does our UI need to look like us, or does it need to work well?" These are not opposites, but they determine how much you should invest in a bespoke system. An internal operations dashboard has low differentiation need. A consumer app where the UI is the product has high differentiation need. A B2B SaaS product sits somewhere in the middle, recognizable but not precious.

Step 3. Estimate real TCO for each option.
For each candidate option, estimate in person weeks:
Initial implementation to "production ready v1"
Ongoing maintenance per quarter (patches, new components, docs updates)
Major migration cost when the option's major version changes or you need to escape
Accessibility debt you are inheriting or creating

Be honest. If you have never built a production grade Select component with full keyboard navigation and screen reader support, budget two weeks for that one component alone.

Step 4. Identify the governance model required.
For any option that involves building, name the owner, release model, and contribution process. If you cannot fill these in, the build option is not viable regardless of the technical argument.

Step 5. Run the options through the reversibility filter (from L04).
Styling strategy is a one way door, migrating from runtime CSS in JS to utility first across a large codebase is a multi month effort with no automated path. Design system adoption is slightly more reversible but still expensive. Weight these decisions accordingly: they deserve the full evaluation method, not a Slack vote.

Step 6. Make the call, write the record.
Use the decision record template below. The record must include the TCO comparison, the governance plan (or explicit acknowledgment that you are deferring to a vendor's governance), and the trigger conditions that would cause you to revisit the decision.

Produce the artifact.

Below is a filled in decision record for a hypothetical mid stage B2B SaaS product: a project management tool, six engineers, no dedicated design system team, a brand that needs to feel distinct but not precious, SSR via Next.js, with a 200 kB JS budget (total, not per route).

Decision Record: Styling Strategy and Design System, ProjectFlow v2.

Status: Accepted
Date: 2025 03 10
Authors: @kira eng (staff frontend), @dom design (lead designer)
Deciders: Engineering Lead, Design Lead, VP Product

Context.

ProjectFlow's current stack (v1) uses styled components throughout. We are rebuilding the frontend on Next.js 14 with App Router and React Server Components. We have identified three problems with the current approach:
The styled components runtime ( 15 kB gzipped) and style serialization cost 20 40 ms on first paint on mid tier devices, confirmed by WebPageTest traces on Motorola G Power hardware.
SSR with styled components requires ServerStyleSheet, which is incompatible with React streaming (renderToPipeableStream). We are blocked from adopting streaming without a styling migration.
We have 80 custom components of varying quality, no shared token system, and no one who owns the component library. Three engineers have left in the past year who knew why certain z index values exist.

We evaluated three options:

Option A: Stay on styled components, patch SSR.

Keep the existing component library. Wrap styled components in a compatibility layer for streaming. Invest 3 weeks in documenting the current components.

TCO estimate (3 years):
Migration to streaming compatible mode: 3 weeks
Ongoing maintenance of 80 custom components: 1.5 engineer weeks/quarter
Continued runtime cost: 20 40 ms paint penalty, unrecovered
Accessibility debt: extensive; we have 12 open a11y bugs on interactive components; budget 6 weeks to close
Major risk: styled components v6 introduced breaking changes that took us 3 weeks to absorb; v7 is pending

Total estimated: 130 engineer weeks over 3 years

Governance: No owner identified. Same dumping ground risk as today.

Option B: Migrate to Tailwind CSS + Radix UI primitives + shadcn/ui as the copy paste base.

Adopt Tailwind for all new components. Use Radix UI for complex interactive primitives (Select, Dialog, DropdownMenu, DatePicker). Use shadcn/ui as a reference implementation and copy paste base, components live in our repo and we own the source.

TCO estimate (3 years):
Initial migration: 8 weeks (new token config in tailwind.config.ts, migrate 20 highest traffic components, leave legacy components until they are touched)
Ongoing Tailwind/Radix upgrades: 0.5 engineer weeks/quarter (both have strong stability records)
Accessibility: Radix handles ARIA roles, keyboard navigation, and focus management for all interactive primitives, estimated 8 weeks of a11y debt eliminated
New component development: faster authoring (no CSS file to maintain, no naming decisions), estimated 20% reduction in component development time
Risk: Tailwind major upgrades (v3 becomes v4) required configuration changes; migrating the token layer took 1 week

Total estimated: 65 engineer weeks over 3 years

Governance: Tailwind config and the directory are owned by the frontend platform sub team (2 engineers on rotation). shadcn/ui components are ours to modify; no upstream dependency after copy.

Option C: Adopt Mantine (full component library with built in styles).

Use Mantine's full component suite. Customize the theme via Mantine's token system.

TCO estimate (3 years):
Initial integration: 4 weeks (theme setup, migrate existing screens)
Per component escape cost: Mantine uses CSS Modules internally; customization requires classNames prop overrides, which become unmaintainable at scale for heavily customized components. Estimated 20% of components will require escape hatch styling.
Mantine v6 becomes v7 migration took consuming teams 2 4 weeks; major versions arrive roughly annually
Bundle: Mantine core is 35 kB gzipped. With tree shaking, real world usage lands around 18 22 kB for a medium app.
Accessibility: strong, audited. Saves 6 weeks of a11y work.

Total estimated: 90 engineer weeks over 3 years

Governance: Mantine OSS team governs; we follow their cadence. Upside: no maintenance burden for the component API. Downside: no control over breaking change timing.

Decision: Option B.

Reasoning:

Option B has the lowest 3 year TCO at 65 engineer weeks, eliminates the SSR/streaming blocker immediately, and resolves the primary performance regression. Radix UI is the industry standard choice for accessible headless primitives; the a11y savings are real and independently verified by our accessibility consultant.

The Tailwind vs Mantine tradeoff comes down to visual differentiation. ProjectFlow's brand requires a distinct visual language, our research shows users cite the UI as a key differentiator vs competitors. Mantine's escape velocity cost at 20% of components would compound annually. The utility first model keeps us in full control of visual output.

The shadcn/ui copy paste model is a deliberate governance choice: we own the component source, we are not subject to upstream breaking changes, and we have a clear contribution model (PR to, reviewed by platform sub team).

What we are explicitly not doing:
We are not building a published, versioned design system. Components live in the app repo. If we spin up a second product, we will revisit.
We are not writing Storybook docs for every component on day one. We will add them when a component has more than two consumers.
We are not migrating all 80 legacy styled components immediately. We migrate on touch, tracking progress in the label.

Risks accepted:
Tailwind's verbosity in complex components. Mitigation: abstract into named components aggressively; the className string never leaks out of the component file.
Radix Primitives API stability. Mitigation: Radix has an explicit stability guarantee; we pin to minor versions and review the changelog before upgrading.

Trigger conditions for revisiting:
We spin up a second product that needs to share components becomes evaluate a proper monorepo design system
Tailwind v5 introduces breaking changes that require 2 weeks of migration becomes evaluate alternative
Radix is abandoned or forks unrecoverably becomes evaluate React Aria as a drop in replacement (we already use it for the DatePicker)

End of decision record.

Pitfalls.

Pitfall 1: Conflating "we have a design system" with "we have a component library."
A component library is a collection of reusable UI primitives. A design system is a governed product with tokens, documentation, contribution rules, versioning, and an owner. Many teams build the former, announce the latter, and then wonder why the system fragments. Fix: before you call it a design system, fill out the governance section of the decision record. If it has no owner, it is a component library. Name it correctly.

Pitfall 2: Choosing a styling strategy based on DX alone.
"Styled components feels great to write" is a real argument, but it belongs in the authoring ergonomics row of your TCO table, it is worth maybe a 5 10% weight. Runtime cost, SSR compatibility, and bundle size belong in the same table. Teams that choose styled components for DX and then discover the streaming incompatibility six months into an App Router migration have paid a high price for the DX preference. Fix: always run the full criteria evaluation from L02, including the non negotiables check, before weight of DX arguments are allowed onto the table.

Pitfall 3: Building a design system without a dedicated team.
The build option is seductive because it feels like ownership. But a design system maintained as a side project by engineers who also ship features will always lose to feature work under deadline pressure. The system stagnates, consumers fork components to add the prop they need, and you get N variants of Button within 18 months. Fix: if you do not have at least one engineer who spends 50%+ of their time on the system, default to buy or extend. The staff move is to recognize when your org is not ready to pay the maintenance tax.

Pitfall 4: Adopting a full pre styled library and then fighting it.
The tell is when you see in component overrides, or when 30% of your PR comments are about how to escape the library's default styles. This is the escape velocity problem made real. Fix: if your visual differentiation need is high, do not adopt a pre styled library. Use headless primitives and bring your own styling. The upfront investment is higher but the long term cost is lower.

Pitfall 5: Migrating a styling strategy as a single big bang effort.
Runtime to utility migrations across large codebases take months if done as a separate project and often stall. Fix: adopt the "migrate on touch" policy. Any component touched in a feature sprint is migrated as part of that sprint. Track migration progress separately. Set a kill date for the old system (e.g., "legacy styled components components must be migrated before v3 launch") to create urgency without a dedicated migration sprint.

Pitfall 6: Forgetting that CSS custom properties are the theming bridge.
Teams often overcomplicate multi theme support by reaching for JavaScript driven theme engines. In most cases, a well designed CSS custom property schema (e.g., ) toggled by a attribute on the root element is sufficient, works with every styling strategy, has zero runtime cost, and survives SSR. Fix: define your token schema in CSS custom properties first. Let your styling strategy consume them. Keep the theme switch in CSS unless you have a specific requirement that demands JavaScript.

Toggling on the root element re resolves every var reference, no JS theme engine, no runtime cost.

Pitfall 7: Treating accessibility as a separate phase.
"We'll add accessibility after launch" is how you accumulate four engineer weeks of remediation for every month of ignoring it, plus the risk of an ADA complaint on a public product. The headless primitives approach (Radix, React Aria) makes accessibility the default rather than the retrofit. Fix: include accessibility cost in the TCO analysis explicitly, as shown above. If you are building custom interactive components from scratch, budget two to three times what you think the implementation will cost.

Terms used.
Runtime CSS in JS: A styling approach where styles are generated and injected into the DOM by a JavaScript engine at runtime (e.g., styled components, Emotion). Enables dynamic prop driven styles but adds bundle size and paint latency.
Zero runtime CSS in JS: A styling approach that uses CSS in JS authoring syntax but extracts all styles to static CSS at build time (e.g., vanilla extract, Linaria, Panda CSS). No style engine runs in the browser.
Utility first CSS: A styling model where styles are composed from small, single purpose utility classes in markup (e.g., Tailwind CSS). The build tool emits only the classes actually used.
CSS Modules: A build time scoping mechanism that renames class names to be locally unique per file, preventing style collisions. Compatible with all styling strategies that output CSS.
Headless / unstyled primitives: Component libraries that provide accessible interactive behavior (focus management, ARIA attributes, keyboard navigation) without any visual styles (e.g., Radix UI, React Aria, Headless UI). You bring the styles.
Design system: A governed product consisting of tokens, components, documentation, contribution rules, versioning, and an owner. Distinct from a component library, which is just a collection of reusable components without the governance infrastructure.
Token system / design tokens: Named, semantic values for visual properties (color, spacing, typography, shadow) that act as the shared language between design tools and code. Examples.
Total Cost of Ownership (TCO): The full cost of an option over a defined time horizon, including initial build, ongoing maintenance, migration costs, and indirect costs like engineer attention and governance overhead.
Escape velocity: The point at which a team's customizations to an adopted library become so extensive that they are spending more effort working around the library than they would have spent building custom components. A signal to stop adopting and start building.
shadcn/ui: A distribution model (not a library) where component source code is copied into your project and becomes yours to modify. Eliminates upstream breaking change risk while providing a high quality reference implementation.
CSS custom properties (CSS variables): Native CSS variables defined with syntax, accessible via. The standard mechanism for CSS side theming; zero runtime cost, works with every styling strategy.
Governance burden: The ongoing cost of owning a shared system: releases, deprecation, consumer communication, documentation, contribution review. Often the largest hidden cost of the build option.
Streaming SSR incompatibility: A class of problem where a styling library's SSR implementation (e.g., style serialization via a ServerStyleSheet) conflicts with React's streaming render model (renderToPipeableStream), because streaming sends HTML in chunks before the full style sheet is known.

Going deeper.

The practical next step after this lesson is to price a real migration. If your current project uses a runtime CSS in JS library and you are on or moving to React Server Components, spend one hour reading the React team's notes on CSS in JS compatibility (available in the Next.js App Router documentation) and then run the TCO table above with real numbers from your codebase, count your components, estimate migration effort per component, and see where the crossover is.

For the design system question, read the Radix UI and React Aria documentation side by side. The difference in API philosophy is instructive: Radix optimizes for developer ergonomics on React; React Aria optimizes for accessibility first correctness and framework agnosticism. That comparison will sharpen your intuition for what "headless" means in practice.

On governance, Brad Frost's Atomic Design remains the best framing for design token hierarchy, even though the implementation ecosystem has evolved substantially since it was written.

The next rung, L09: System Boundaries: Monolith, Micro Frontends, and Where Auth Lives, applies the same total cost of ownership and governance burden framing to the largest blast radius decisions in frontend architecture: how you split (or don't split) the application itself, and where authentication state lives across those splits. Everything you practiced here about resisting premature investment and naming the maintenance tax applies directly to the micro frontend question, where the costs are an order of magnitude larger.


Part 13. Boundaries Mfe And Auth.

System Boundaries: Monolith, Micro Frontends, and Where Auth Lives.
Conway's Law is not optional: Your system boundaries will mirror your org chart whether you plan them or not, the only question is whether you do it deliberately.

Tier: Expert Lesson handle: Produce a boundary decision record that places auth and chooses a composition model (monolith / MFE / module federation) justified primarily by team topology and blast radius, with the operational cost of the split made explicit.

Intuition.

Imagine a restaurant. When it opens, one kitchen feeds every table. The head chef knows every dish, every ticket, every allergy flag. Expediting is a conversation, not a protocol. That is your monolith.

Now imagine the restaurant grows. You add a sushi bar, a raw bar, a dessert station. Each station starts finishing plates independently. Suddenly you need: a shared pickup window (the shell app), a way to signal whose ticket is whose (routing), a shared check system (auth), and a rule about whose mise en place contaminates whose (shared dependencies). When it works, it is extraordinary. When the dessert station ships a new ticket format and forgets to tell the sushi bar, the whole service floor grinds to a halt at 7 PM on a Saturday.

Micro frontends are the restaurant with stations. The operational overhead is real and permanent. The independence is real and valuable, but only if the stations are genuinely independent teams serving genuinely different menus. If you split one kitchen staffed by four cooks who sit ten feet apart, you have not gained independence; you have gained a distributed monolith with a coordination tax.

That is the entire lesson, restated as architecture:
Split when teams are already split. The org chart precedes the architecture diagram.
Do not split to solve a coordination problem. You will create three new ones.
Auth is a cross cutting concern. Every place you could put it has a different threat model. Picking the wrong place is a one way door with security consequences.

What's actually happening.

Conway's Law as a forcing function.

Melvin Conway's 1968 observation, "Organizations which design systems are constrained to produce designs which are copies of the communication structures of these organizations", is not a warning. It is a description of physics. You cannot sustainably build a boundary that cuts across a team boundary, because every time those two teams change code that touches the seam, they must coordinate. That coordination will be slow and error prone, and eventually someone will shortcut it. The seam will rot.

The inverse is equally true: if you build a monolith but staff it with four teams who own four separate product surfaces and deploy on different cadences, the monolith will become a release bottleneck, and teams will find creative ways to work around each other. The architecture is telling you something.

Team Topologies (Skelton and Pais, 2019) named this as the "Inverse Conway Maneuver": if you want a certain architecture, first reorganize the teams to match it, then let the architecture follow. This is the correct order of operations. Most frontend architects get it backwards: they draw the architecture, then complain that the teams do not fit.

Composition models on a spectrum.

There is not a binary "monolith vs micro frontends." There is a spectrum:

1. Monolithic SPA
A single deployable artifact built from one repository (or a monorepo with a single build). One deployment pipeline. One version in production at any time. All teams share the same release train unless you add feature flags. Low operational cost, high coordination cost as team count grows.

2. Route level code splitting in a single shell
Still one shell app, but routes are lazy loaded bundles that could be owned by different teams. The shell owns the router. Bundles are deployed as part of one pipeline. This is often mis marketed as "micro frontends", it is not. It is modular monolith with dynamic imports. Good for two to four teams on a single product.

3. Build time composition (monorepo, separate packages)
Each team publishes a versioned npm package. The shell app imports them at build time. Independent authoring, but the shell must be rebuilt and redeployed to pick up changes. Decouples team velocity from shared code ownership; does not decouple deployment cadence. Good middle ground when teams have different owners but similar release cycles.

4. Runtime composition, Module Federation
Webpack Module Federation (Webpack 5+, now also Vite, Rspack) lets a "host" app consume "remote" bundles that are resolved at runtime from a separate URL. Each remote can be deployed independently. The host does not need to be rebuilt when a remote changes. This is true independent deployability at the price of:
Runtime version negotiation (shared dependency version conflicts become runtime errors)
Increased initial load complexity (the host must fetch remote manifests before rendering)
A distributed systems problem in the browser: a remote can be down or at the wrong version

5. iFrame composition
The oldest and most isolated composition model. Each micro frontend runs in a hard sandbox. Cross MFE communication is postMessage only. Performance is poor (each iframe is a full browsing context). Visual integration is hard. Suitable for strict tenant isolation (embedding third party widgets, embedding a legacy app in a new shell). Rarely the right answer for a first party product split.

6. Edge side composition / server driven assembly
The shell is assembled at the edge or on a BFF from fragments served by independent upstream apps. Astro's Islands, Next.js with edge middleware routing to different upstreams, or a classic ESI (Edge Side Includes) setup. The browser receives composed HTML; it does not know about the split. Solves the runtime version mismatch problem at the cost of server infrastructure complexity. Increasingly viable with edge runtimes (Cloudflare Workers, Vercel Edge, Deno Deploy).

The operational tax of splitting.

Independent deployability sounds free. It is not. For every boundary you draw, you incur:
A contract to maintain. The interface between host and remote (props, events, routing conventions, shared dependency versions) is now a public API. Breaking it silently breaks a production app. You need a versioning strategy, a compatibility matrix, and a process for coordinated rollouts.
A new failure mode. A remote that fails to load at runtime degrades the host. You need loading states, error boundaries, and fallback UI where you previously needed none.
An observability gap. Errors in a remote show up in the host's error tracker but the stack trace points to the remote's bundle, which may be minified differently. Distributed tracing across MFE boundaries requires deliberate instrumentation.
A shared dependency problem. React cannot be loaded twice. Webpack Module Federation's shared config lets you declare singletons, but version range mismatches between host and remote produce cryptic runtime errors that are invisible at build time.
A deployment choreography problem. If a new remote API requires a host change, you must deploy them in order. You now have distributed deployment dependencies. At two remotes this is manageable. At twelve remotes this is a full time job.

The break even point is roughly: three or more teams, each shipping on independent cadences, each with a genuinely distinct product surface, each willing to invest in the shared infrastructure. Below that threshold, a modular monolith with strong module boundaries almost always wins.

Where auth lives.

Authentication and authorization are not one problem. Authentication answers "who are you?" Authorization answers "what are you allowed to do?" They can be placed separately, and placing them well is one of the highest leverage decisions in a frontend architecture.

The candidate placements and their properties:

Client only auth (JWT decoded in the browser, route guards in JS)
The browser holds the token, checks it, and blocks routes. This is the default for many SPAs. The security model is: "trust the UI to enforce access control."

The problem: JavaScript is attacker controlled territory. A user can open DevTools and delete your route guard. Worse, if you are protecting API calls by attaching a token in the browser, the browser is one XSS away from token exfiltration. Client side auth is not auth; it is UX polish on top of server side auth. It should always be a supplement, never the enforcement layer.

BFF (Backend for Frontend) with HttpOnly session cookies
A thin server layer, a Next.js API route, an Express server, an AWS Lambda, acts as the auth boundary. The browser never sees the token. The BFF exchanges the OAuth code for tokens, stores them server side or in an HttpOnly, Secure, SameSite=Strict cookie, and proxies authenticated requests to upstream APIs. The browser holds a session cookie it cannot read.

This is the most defensible model for first party apps. XSS cannot exfiltrate what JavaScript cannot read. CSRF is mitigated by SameSite. The BFF owns the token rotation logic and the logout surface.

Cost: you need server infrastructure. You cannot deploy a pure static site; you need a server or a serverless function at the auth surface. Cold start latency matters if the BFF is on a serverless function that auth flows pass through.

Edge middleware auth
Vercel Edge Middleware, Cloudflare Workers, or Netlify Edge Functions can intercept requests before they hit your origin, validate a session token or JWT, and redirect or rewrite. This pushes auth enforcement as close to the user as physically possible (edge nodes are geographically distributed) and keeps it off the main application server.

The model works well for: protecting entire route prefixes, redirecting unauthenticated users before they receive any HTML, and rate limiting by identity. It works poorly for: fine grained authorization that requires database lookups (edge runtimes have constrained APIs and latency budgets for external calls) and for apps that need complex session management.

API gateway auth (sidecar / service mesh)
In a micro services backend, auth is often enforced at the API gateway (Kong, AWS API Gateway, Nginx with auth request) or as a sidecar in a service mesh. The frontend sends a token; the gateway validates it before the request ever reaches the upstream service. The frontend does not need to know about this layer, it just sends a Bearer token.

This is correct for the backend. The frontend still needs to hold that token somewhere safe, which brings you back to the cookie vs localStorage debate. API gateway auth solves the backend enforcement problem; it does not solve the frontend storage problem.

The practical answer for most apps:
Store tokens in HttpOnly cookies managed by a BFF or an auth proxy (Auth.js / NextAuth, Remix's session utilities, a dedicated auth service like Clerk or Auth0 with its own session layer).
Validate at the edge for fast redirects and route protection.
Enforce at the API on every request (never trust the client for authorization).
Use client side checks only for UX (hiding buttons, skipping render), never for security.

Auth in a micro frontend architecture.

When you split the frontend, auth becomes a composition problem. Which app owns the login page? Who issues the session? How does Remote B know the user is authenticated when they navigate from a route owned by Remote A?

The options:

Shared auth service, cookie based session: One auth service issues an HttpOnly cookie scoped to the root domain. All remotes on subdomains (app.example.com, dashboard.example.com) receive the cookie automatically. The session is shared without any cross remote communication. Each remote validates the session independently via its own BFF or a shared auth API. This is the cleanest model.

Shell owned auth, token passed via props/context: The shell app handles login, stores a token (ideally in memory, not localStorage), and passes it down to remotes via a shared context or a custom event. Each remote trusts the token it receives from the shell. Risk: this requires the shell to load before any remote can make an authenticated request. Shell auth failures block the whole app.

Per remote auth: Each remote has its own login flow and its own session. Users may be asked to log in multiple times as they navigate between remotes. This is almost always wrong for a product that presents as a unified app. It is occasionally correct for genuinely separate products that happen to share a navigation chrome.

Single sign on with identity federation: An IdP (Okta, Auth0, Azure AD) handles authentication centrally. Each remote validates the token independently against the IdP's JWKS endpoint. No shared session infrastructure; each remote is autonomous. Operationally clean for large orgs with mature identity infrastructure. Overkill for a startup shipping its first MFE split.

The workflow (copy this).

Run this workflow whenever you are evaluating a system boundary decision, whether to split at all, where to split, and where to place auth.

Step 1: Map the team topology before touching the architecture diagram.

Draw the actual org chart of the teams who will own and deploy this frontend. For each team, write:
What product surface do they own?
What is their deploy cadence?
Do they share a release train with other teams today, and is that friction?

If you cannot draw this diagram with confidence, stop. You do not have enough information to make this decision.

Step 2: Identify natural seams.

A natural seam is a line you could draw through the product such that:
One team owns everything on the left, another team owns everything on the right.
The two sides have different deploy cadences.
The data and state crossing the seam is minimal and well defined.

If no such line exists, you do not have a micro frontend problem. You have a monolith that needs better module boundaries.

Step 3: Price the split.

For each seam you identified, write down the operational costs you are signing up for:
Contract versioning strategy (how will host and remote negotiate breaking changes?)
New failure modes (what happens when the remote fails to load?)
Shared dependency matrix (what versions of React, design system, and router will both sides pin?)
Deployment choreography (which deployments must be ordered, and what is the rollback procedure?)
Observability (how will you correlate errors across the boundary?)

If you cannot write a credible answer to each of these, the split is not ready.

Step 4: Price the alternative (better module boundaries in the monolith).

Before committing to the split, honestly estimate the cost of NOT splitting, i.e., investing in cleaner internal module boundaries, stricter ownership conventions, and a monorepo with enforced dependency rules. For most teams up to about 40 engineers on a single product, this is cheaper than MFEs.

Step 5: Apply the reversibility test.

Recall rung 4: one way doors earn the full method. A runtime composition MFE split is a one way door. Once teams are building against separate remotes with separate deploy pipelines, recombining them is a multi quarter project. Apply the full evaluation method. Document the criteria and the weights. Be explicit about what would have to be true for the answer to be "monolith wins."

Step 6: Site auth.

For the composition model you chose, answer:
Where does the session live? (HttpOnly cookie, in memory token, server side session store)
Which app or service issues and rotates the session?
How does a remote know the user is authenticated before making its first API call?
What is the logout surface, and does it terminate all sessions across all remotes?
What is the attack surface for token exfiltration, and how is it mitigated?

Step 7: Write the boundary decision record.

Use the template in the next section. The record must include team topology as a first order input, not a footnote.

Produce the artifact.

Fill in this decision record template. Every field is required. "TBD" is not an acceptable answer.

mermaid
sequenceDiagram
participant Browser
participant Edge as Edge Middleware
participant BFF
participant IdP as Auth0
participant API

Browser Edge: GET /app/dashboard
Edge BFF: Validate session cookie
BFF Edge: No valid session
Edge Browser: Redirect to login
Browser IdP: Authorize with PKCE
IdP Browser: Redirect with auth code
Browser BFF: GET callback with code
BFF IdP: Exchange code for tokens
IdP BFF: Access token, refresh token
BFF Browser: Set Cookie session, HttpOnly
Browser API: Request with session cookie
API Browser: Authorized response

Pitfalls.

Pitfall 1: Splitting because it "feels like the right scale" rather than because teams are split.

The tell: the phrase "we're big enough for micro frontends now." Size is not the criterion. Team topology is the criterion. A 200 engineer company with one unified product team has no business running Module Federation. A 20 engineer company with three teams owning three distinct products does.

Fix: Before drawing the MFE diagram, write down the team topology. If you cannot map each remote to a team that owns and deploys it independently, you do not have a micro frontend problem.

Pitfall 2: Storing auth tokens in localStorage.

The tell. This is the default in hundreds of tutorials because it is the simplest thing that works. It is also XSS exploitable by any third party script on your page, including your analytics provider, your chat widget, and any supply chain compromised npm package.

Fix: Use HttpOnly cookies managed by a BFF. If you cannot add a server layer, use in memory storage (a module scoped variable) with a silent refresh mechanism. Lose the tab refresh persistence; gain XSS resistance.

Pitfall 3: Treating the shell app as a shared infrastructure team's responsibility while product teams own remotes.

The tell: "the platform team owns the shell; product teams own their remotes." The shell becomes a bottleneck. Every time a product team needs a new route registered, a new shared dependency, or a change to navigation, they file a ticket with the platform team. You have replaced a release train bottleneck with a ticket queue bottleneck.

Fix: The shell should be as thin as possible, routing, error boundaries, and the auth cookie handshake only. Anything a product team needs to change to ship a feature should live in their remote, not in the shell. If product teams are frequently modifying the shell, the seam is in the wrong place.

Pitfall 4: Ignoring shared dependency version drift.

The tell: remote A ships React 18.2, remote B ships React 18.3 six months later. Module Federation's shared config should prevent two Reacts from loading, but only if the version ranges overlap. If they do not, you get two React instances, which breaks hooks, context, and refs in ways that are extremely difficult to diagnose.

Fix: Treat shared dependencies (React, React DOM, your design system, your router) as a platform contract. Version them in a shared config. Require approval for major bumps. Test cross remote compatibility explicitly before deploying a shared dependency upgrade.

Pitfall 5: Implementing auth enforcement only on the client.

The tell: a route guard that does. This is not auth enforcement. This is a UI redirect that an attacker or a flaky network can bypass.

Fix: Auth enforcement must live on the server, the BFF, the edge middleware, the API gateway. Client side checks are UX polish only. Every protected API endpoint must validate the session independently, regardless of whether the UI rendered a redirect.

Pitfall 6: Making the MFE split before the contracts are defined.

The tell: "we'll figure out the API between the shell and the remotes as we go." Three months later, the shell is passing a 47 property object to remotes, remotes are reading internal shell state directly, and no one can change the shell without breaking at least one remote.

Fix: Define the contract before you split. Write it down as if it were a published API. What props does the shell pass to each remote? What events can remotes emit? What global state (if any) is shared, and who owns it? The contract is the hardest part of a micro frontend architecture. Do it first.

Terms used.
Monolithic SPA: A frontend application deployed as a single artifact from a single build pipeline. All teams share the same release train.
Micro frontend (MFE): An architectural style in which independently owned and deployed frontend artifacts are composed at runtime or at the edge into a unified user experience.
Module Federation: A Webpack 5 (and later Vite/Rspack) feature that enables a "host" application to consume JavaScript modules from a "remote" application at runtime, without a shared build step.
Shell app (host): In a module federation or MFE architecture, the root application that bootstraps the runtime, owns the top level router, and composes the remotes.
Remote: An independently deployed MFE that is consumed by the shell at runtime.
Conway's Law: The empirical observation that the architecture of a system mirrors the communication structure of the organization that built it.
Inverse Conway Maneuver: Deliberately reorganizing teams to match a desired target architecture, so that Conway's Law works in your favor.
Team Topologies: A framework (Skelton and Pais) for organizing teams to minimize cognitive load and maximize flow; commonly used alongside Conway's Law to reason about system boundaries.
BFF (Backend for Frontend): A thin server layer purpose built to serve a specific frontend client, typically responsible for aggregating upstream APIs, handling auth token exchange, and issuing HttpOnly session cookies.
HttpOnly cookie: A cookie flag that prevents JavaScript from reading the cookie, making it immune to XSS based token exfiltration.
SameSite cookie: A cookie attribute that controls whether the cookie is sent on cross site requests, mitigating CSRF attacks.
PKCE (Proof Key for Code Exchange): An OAuth 2.0 extension that prevents authorization code interception attacks; required for public clients (SPAs, mobile apps).
Edge middleware: Code that runs at geographically distributed edge nodes (e.g., Vercel Edge, Cloudflare Workers) before a request reaches the origin, used here for auth validation and redirects.
Blast radius: The scope of failure or rework caused if a given decision turns out to be wrong; a key input to how much rigor a decision deserves (see rung 4).
Shared dependency version drift: The gradual divergence of a library version (e.g., React) across independently deployed remotes, which causes runtime errors when the module federation shared singleton contract is violated.
Route guard: A client side check that redirects unauthenticated users. Not a security control; a UX convenience.
Session cookie (server side session): An auth pattern where the server stores the actual token and issues only an opaque session identifier to the client as a cookie; the client never sees the token.
Modular monolith: A single deployment unit application with strong internal module boundaries, strict ownership conventions, and enforced dependency rules, the correct alternative to MFEs for teams that do not yet have independent deploy cadences.

Going deeper.
Read: Team Topologies by Matthew Skelton and Manuel Pais. This is the primary source for the org structure first approach to system boundaries. Chapters 3 and 5 are directly applicable.
Read: Building Micro Frontends by Luca Mezzalira (O'Reilly). The most complete treatment of the composition models, with production case studies. Read it before committing to a split, not after.
Read: The OWASP Authentication Cheat Sheet and the OWASP Session Management Cheat Sheet. Non negotiable background for the auth placement decision.
Practice: Take a system you know well and draw its team topology. Then draw its current architecture. Identify every place the two diagrams do not match, those are your highest risk seams.
Practice: For a side project or a work system you can inspect, audit where auth tokens live. Are they in localStorage? In memory? In an HttpOnly cookie? Trace the complete token lifecycle from issuance to expiry to logout.
Bridge to rung 10: You have now made the five major decision domains, rendering, framework/state/data, styling/design system, and now system boundaries/auth. Rung 10 asks: how do these decisions cohere as a portfolio? Do your framework choice, your rendering strategy, and your boundary model reinforce each other or contradict each other? The capstone dossier requires you to sequence them, defend them against a skeptic, and write the conditions under which each one should be reopened.


Part 14. Portfolio Judgment And Defense.

Architect Level Judgment: Sequencing, Defending, and Revisiting the Whole Portfolio.
The coherent portfolio: An architecture is not a list of decisions, it is a system of decisions that reinforce each other, sequenced deliberately and maintained as reality changes.

Tier: Master Lesson handle: Write and defend a complete architecture decision dossier for a realistic product, coherent decisions across every domain, each with dial position, ADR, and a named revisit trigger, and present its rationale as you would to an architecture review board.

Intuition.

Imagine a jazz ensemble. Each musician makes individual choices, tempo, key, phrasing, volume, but mastery is not about any one instrument playing perfectly in isolation. It is about the musicians listening to each other so that every choice serves the whole. A drummer who plays complex patterns while the pianist is playing sparse chords is not demonstrating skill, they are demonstrating a failure to listen.

Architecture at the staff and principal level works the same way. Every decision you made in rungs 1 through 9 was, in a sense, a single instrument: rendering strategy, framework choice, state boundaries, styling approach, system boundaries, auth placement. Rung 10 is learning to conduct the ensemble.

The junior engineer asks "which framework should we use?" The senior engineer asks "which framework should we use, given our rendering strategy and team size?" The staff engineer asks "given our rendering strategy, team size, hiring pipeline, org structure, and the features on the two year roadmap, what is the sequenced, coherent set of choices that we can defend today, revisit intelligently as reality shifts, and hand off to a team that doesn't need us in the room?"

The capstone skill is not knowing more facts. It is developing the judgment to see the second order effects, how framework choice constrains state design, how state design constrains rendering, how rendering constrains the system boundary conversation, how all of it is constrained by your org chart, and to build a dossier that is internally consistent, explicitly reasoned, and actively maintained.

What's Actually Happening.

Decisions Are Not Independent.

Every earlier rung presented a decision domain as if it could be evaluated in relative isolation. That was a pedagogical convenience, not a description of reality. In practice, every major architectural decision creates constraints on every other:
Rendering strategy (L6) constrains framework choice (L7). If you commit to heavy SSR with streaming, you eliminate frameworks that have poor server side stories. If you commit to pure CSR, you give up the rendering performance lever for public content.
Framework choice constrains state and data design (L7). React's unidirectional data flow makes global mutable stores awkward; a signals based framework like Solid changes where derived state should live.
State design constrains styling approach (L8). If your design system components own their own state (e.g., headless UI), you need a styling layer that can coexist with component encapsulated logic. A utility first approach pairs differently than CSS Modules.
Styling approach and framework together constrain the monolith vs MFE decision (L9). Micro frontends become dramatically harder if teams share a runtime CSS in JS library that maintains a single injection order, you've created an invisible coupling that shows up as z index wars and flash of unstyled content in production.
System boundary choice (L9) constrains auth placement. If you split into micro frontends or a BFF fronted multi service backend, you cannot put auth in a single Next.js middleware anymore, you now need a gateway or a shared session service.
All of the above are constrained by org structure. Conway's Law (introduced in L9) applies to the whole portfolio, not just system boundaries. Your framework choice is a team interface. Your state model is a coordination protocol. Your design system governance is an organizational decision disguised as a technical one.

The second order effects are where staff engineers earn their title. Anyone can evaluate a single decision in isolation. The hard part is holding the whole board in your head, spotting when two individually reasonable choices are in tension, and resolving that tension explicitly rather than letting it surface as a production incident six months later.

Each decision narrows the option space of the one after it, the coupling chain the bullets above describe, not the recommended build order (that ordering is in the next section).

The Portfolio Has a Topology.

Not all decisions are created equal as portfolio elements. They differ in two dimensions you've seen throughout this guide:
Reversibility (L4): How expensive is it to change this decision after the fact? Framework choice is a one way door. Naming a React component is a two way door.
Coupling degree: How many other decisions does this decision constrain? Rendering strategy and system boundaries are high coupling decisions. Whether you use Tailwind's or is zero coupling.

A portfolio has a natural dependency order, a topology, and violating it is the source of most "we have to rewrite everything" moments. The canonical mistake is: team picks a framework (high coupling, one way door) before they have clarity on rendering requirements (which constrain the framework options). Later, when the product needs SSR for SEO, the framework doesn't support it well, and the "rewrite" conversation begins.

The rule: sequence decisions from most constraining to least constraining, and from least reversible to most reversible. In practice this looks like:
Org structure and team topology (constrains everything; very hard to change)
System boundary (monolith vs. MFE; high coupling, high cost to change)
Auth placement (depends on system boundary; hard to change later)
Rendering strategy (constrains framework; medium cost to change)
Framework (constrains state, data, and styling; high cost to change)
State and data design (constrained by framework; medium cost to change)
Styling and design system approach (constrained by framework; medium to high cost to change)
Design system build vs. buy (lower coupling than approach; medium cost to change)

Within each layer, use the evaluation method from L3. But sequencing the layers this way ensures you are not painting yourself into corners.

Dial Coherence.

In L5 you learned that every decision has a "dial" between cheap and fast and robust and durable. A portfolio of decisions has a dial position coherence requirement: the positions should cluster, not scatter.

A common failure mode is a portfolio where:
Rendering strategy is dialed to "maximum robustness" (full SSR with streaming, edge deployed)
Framework is dialed to "maximum velocity" (prototype friendly, large surface area, lots of magic)
State design is dialed to "maximum robustness" (event sourcing, strict immutability)
Styling is dialed to "maximum velocity" (inline Tailwind, no design tokens, no governance)

This portfolio is incoherent. It cannot be defended to a skeptical stakeholder because the choices do not tell a coherent story about what the team is optimizing for. The "velocity" choices will create bugs that the "robustness" choices cannot catch because they are in different layers. The maintenance burden is higher than either a fully robust or a fully velocity portfolio would produce.

A coherent portfolio has a center of gravity: a few key constraints and values that most decisions reference. "We are an early stage B2C consumer app where time to first meaningful paint and developer iteration speed are the top two criteria" is a center of gravity. "We are a regulated fintech product where audit traceability and WCAG AA compliance are non negotiable and velocity is secondary" is a different one. Most decisions should be explicable by reference to that center of gravity.

Revisit Triggers, Not Review Schedules.

The final piece of architect level judgment is knowing when to reopen a decision. The naive approach is a calendar: "We'll revisit the framework choice in Q3." This is almost always wrong. Decisions should be reopened when conditions change, not when time passes.

A revisit trigger is a specific, measurable condition whose crossing means the assumptions underlying a decision are no longer valid:
"Revisit the monolith boundary when any single team owns more than 40% of the monolith's surface area" (org structure trigger)
"Revisit the CSR rendering strategy when organic search becomes a top 3 acquisition channel" (business trigger)
"Revisit the buy vs build design system decision when our Radix UI customization patch set exceeds 2,000 lines" (technical trigger)
"Revisit the Next.js framework choice if bundle size exceeds 500 kB gzipped on the critical path, after optimization" (performance trigger)

Triggers are written at decision time, not revisit time. This matters because the person who made the decision has the most context on what assumptions it rested on. Future maintainers inherit the trigger without needing to reconstruct the original reasoning.

When a trigger fires, you run the full evaluation method from L3 again, updated with current evidence. Sometimes the original choice survives. Sometimes it does not. Either outcome is fine, the point is that the decision is revisited deliberately rather than by crisis.

The Workflow (Copy This).

This is the procedure for producing, presenting, and maintaining an architecture decision dossier. Run it in order.

Step 1: Establish the center of gravity.

Write three sentences that capture what this product is optimizing for, what is non negotiable, and what is explicitly deprioritized. This becomes the preamble of the dossier and the lens through which every subsequent decision is evaluated. If you cannot write these three sentences, you are not ready to make architecture decisions, go back to L2 and surface the real criteria.

Example:
"We are building a B2C consumer wellness app where perceived performance (LCP 2s) and developer iteration speed are the top criteria. Non negotiable: WCAG AA accessibility and GDPR compliance for EU users. Explicitly deprioritized for v1: operational complexity and horizontal scalability beyond 50k DAU."

Step 2: Enumerate your decisions in topological order.

List every decision domain in the dependency order described above. For each, write one sentence naming the chosen option and the primary reason. This forces you to check coherence: if a later decision conflicts with an earlier one, the conflict surfaces here.

Decision domains in order:
Org/team topology
System boundary (monolith, modular monolith, MFE)
Auth placement
Rendering strategy
Framework
State and data design
Styling approach
Design system (build/buy/extend)

Step 3: For each decision, write a one page ADR.

An ADR (Architecture Decision Record, from L4) has five sections:
Context: what situation forced this decision, including the criteria from Step 1
Options considered: at least two, evaluated against criteria
Decision: what was chosen and why, with explicit tradeoffs acknowledged
Dial position: where on the cheap and fast / robust and durable spectrum, and why
Revisit trigger: the specific condition that should reopen this decision

Step 4: Audit for coherence.

Read the full set of ADRs as a stack. For each pair of adjacent decisions (in topological order), verify:
Does the later decision's option space respect the constraints set by the earlier decision?
Do the dial positions form a coherent cluster, or are they scattered?
Do the revisit triggers form a coherent monitoring set, or are some unmeasurable?

Fix any incoherence before presenting. An incoherent portfolio presented to an architecture review is worse than no portfolio, it signals that the architect does not understand their own system.

Step 5: Identify the highest risk assumption in the portfolio.

Every portfolio rests on assumptions. The highest risk assumption is the one that, if wrong, would force the most decisions to be revisited simultaneously. Name it explicitly in the dossier preamble. This is not a sign of weakness, it is a sign of intellectual honesty that builds trust with reviewers.

Example: "The highest risk assumption in this portfolio is that our audience remains primarily returning users navigating from push notifications, not first visit organic traffic. If organic search becomes a primary channel, the CSR rendering strategy and the framework choice both come up for re evaluation simultaneously."

Step 6: Write the defense narrative.

A defense narrative is a two to five minute verbal walkthrough of the dossier for a skeptical architecture review. It has a specific structure:
Center of gravity (30 seconds): what are we optimizing for?
The most irreversible decisions and why (60 90 seconds): walk through the one way doors in topological order
The highest risk assumption (30 seconds): name it, name the trigger
An invitation for objections (30 seconds): "I expect the most pushback on X, here is why I made that choice, and here is what would have to be true for me to change it"

Never present a defense narrative as a list of features. Present it as a reasoned argument.

Step 7: Publish and maintain.

Commit the dossier to the repository alongside the code it describes. Add the revisit triggers to your team's observability dashboard or OKR tracking wherever relevant. Schedule a dossier review when any trigger fires. When a decision is changed, update the ADR rather than creating a new document, preserve the history.

Produce the Artifact.

Below is a complete worked example of an architecture decision dossier for a realistic product: Clearline, a B2C personal finance dashboard for freelancers. Annual revenue: $0 (seed stage). Team: 4 engineers, 1 designer. Constraints: GDPR, WCAG AA. Horizon: 18 months to Series A.

Clearline Architecture Decision Dossier, v1.0.

Preamble, Center of Gravity

Clearline is a B2C financial dashboard for freelancers where perceived performance and developer iteration speed are the top two criteria. Non negotiable: GDPR compliance for EU users and WCAG AA accessibility. Explicitly deprioritized for v1: horizontal scalability beyond 20k DAU, multi team operational independence, and advanced caching strategies. The highest risk assumption is that freelancers primarily navigate to Clearline from a bookmarked link or email, not from organic search. If SEO becomes a top acquisition channel before Series A, the rendering strategy and framework choice both require re evaluation.

ADR 001: Team Topology
Context: 4 engineers, 1 designer, seed stage. Speed of feature delivery is top priority. No current plans for multiple product teams.
Options considered: Single full stack team (chosen) vs. Frontend/Backend split teams.
Decision: Single full stack team. A split would create coordination overhead that is fatal at this team size. Every engineer touches every layer.
Dial position: 9/10 toward velocity. No handoff cost, no API contract negotiation, no cross team sprint coordination.
Revisit trigger: Reopen when the team exceeds 8 engineers, or when a distinct product surface (e.g., mobile app, embedded widget) requires independent deploy cadence.

ADR 002: System Boundary
Context: Single team, seed stage, 20k DAU ceiling for v1, no distinct organizational boundary that would justify team aligned ownership of separate services.
Options considered: Modular monolith (chosen) vs. true monolith vs. micro frontends.
Decision: Modular monolith. A true monolith with no internal module boundaries creates technical debt that becomes expensive after 12 months. Micro frontends are unjustifiable at this team size (see L9). A modular monolith gives module level isolation within a single deploy, preserving future extraction options without paying MFE operational costs today.
Dial position: 5/10, balanced. The modular structure is the one concession to future durability; everything else in the boundary decision is velocity dialed.
Revisit trigger: Reopen when a distinct team (3+ engineers) owns a module end to end and their deploy cadence conflicts with the main repo's cadence more than twice per quarter.

ADR 003: Auth Placement
Context: Single deploy, GDPR requirement, no third party embedding. Auth must be GDPR compliant (no cross border data transfer without SCCs).
Options considered: Auth in Next.js middleware + server side session (chosen) vs. client side JWT only vs. third party identity provider (Auth0 / Clerk).
Decision: Third party identity provider (Clerk), configured with EU data residency. Auth0 and Clerk both offer GDPR compliant EU tenants. Building auth in house at seed stage is an unacceptable distraction and a security risk. Clerk's cost ($0 to $25/month at this scale) is not a constraint.
Dial position: 8/10 toward robustness on the auth decision specifically. Security and compliance are non negotiable; cutting costs here is false economy.
Revisit trigger: Reopen if Clerk's pricing becomes prohibitive ( $500/month) at scale, or if a compliance requirement emerges that Clerk cannot satisfy (e.g., FedRAMP for a government contract).

ADR 004: Rendering Strategy
Context: Freelancer dashboard, authenticated only content (no public pages except marketing site, which is out of scope). Users navigate from bookmarks/email. SEO is not a current acquisition channel. LCP 2s is the performance target.
Options considered: CSR (client side rendering, chosen) vs. SSR (Next.js pages) vs. hybrid SSR/CSR.
Decision: CSR via React SPA with code splitting per route. The dashboard is fully authenticated, Google cannot index it regardless of rendering strategy. SSR adds server infra cost and latency on the data fetch path without a corresponding benefit. With aggressive code splitting and a CDN served JS bundle, LCP 2s is achievable on median connections.
Dial position: 8/10 toward velocity. No server rendering infrastructure, no hydration complexity, no streaming edge cases.
Revisit trigger: Reopen when organic search enters the top 3 acquisition channels (track in analytics; set alert at 15% of new signups from organic). Also reopen if P75 LCP exceeds 2.5s after code splitting optimization (track in Core Web Vitals dashboard).

ADR 005: Framework
Context: CSR rendering strategy chosen. Full stack team with React experience. 4 engineers. Hiring pipeline targets React engineers. 18 month horizon.
Options considered: React + Vite (chosen) vs. Next.js (CSR mode) vs. Remix vs. SvelteKit.
Decision: React + Vite. Next.js in CSR mode is React + Vite with extra configuration surface and a framework abstraction we are not using. Remix and SvelteKit have smaller hiring pools locally. Vite's dev server speed is a meaningful iteration velocity multiplier at this stage. React's ecosystem (Radix UI, TanStack Query, React Hook Form) directly satisfies adjacent decisions.
Dial position: 7/10 toward velocity. React is not the most performant option, but it has the best ecosystem fit for the adjacent decisions and the lowest hiring friction.
Revisit trigger: Reopen if bundle size on the critical render path exceeds 500 kB gzipped after optimization (indicating framework overhead is hurting LCP). Also reopen if the team grows to 10+ engineers and the hiring pool constraint becomes less binding.

ADR 006: State and Data Design
Context: React + Vite. Financial dashboard with frequent polling of transaction data. Auth state lives in Clerk. Server state (transactions, accounts, categories) is the majority of state. UI state (modals, filters, pagination) is secondary.
Options considered: TanStack Query for server state + Zustand for UI state (chosen) vs. Redux Toolkit vs. SWR + Context vs. full Zustand.
Decision: TanStack Query handles all server state (fetching, caching, background refresh, optimistic updates). Zustand handles UI state that crosses component boundaries. Local useState for component local state. Three tier state model (L7): server state in TanStack Query, global UI state in Zustand, local state in components. Redux Toolkit is overengineered for this team size and domain.
Dial position: 6/10 toward robustness. TanStack Query's cache invalidation is the one place where being deliberate pays dividends, stale financial data is a trust breaking UX failure.
Revisit trigger: Reopen if the number of Zustand stores exceeds 5 (indicates state sprawl that may need consolidation or rethinking). Also reopen if real time updates (WebSocket) become a product requirement, TanStack Query's model changes meaningfully with push based data.

ADR 007: Styling Approach
Context: React + Vite. 1 designer. WCAG AA required. Design system to be decided in ADR 008. Team has strong Tailwind experience. No SSR (so no server side CSS injection concerns).
Options considered: Tailwind CSS utility first (chosen) vs. CSS Modules vs. styled components / Emotion.
Decision: Tailwind CSS. Zero runtime overhead (no CSS in JS injection). Constraint based design tokens via tailwind.config.js enforce consistency without a custom design token pipeline. CSS in JS is eliminated because it adds bundle size and runtime cost with no benefit in a CSR context. CSS Modules are viable but slower to write and harder to co locate with component variants.
Dial position: 7/10 toward velocity. Tailwind's constraint system provides enough guardrails that the speed gain does not come at the cost of visual consistency.
Revisit trigger: Reopen if the project adopts SSR (runtime CSS injection order becomes a problem). Also reopen if the team grows to include engineers who strongly prefer a different model and productivity visibly suffers (subjective, so set a 6 month review if this concern is raised by 2+ engineers).

ADR 008: Design System, Build vs. Buy vs. Extend
Context: 1 designer, 4 engineers, seed stage. WCAG AA required. Financial dashboard with a defined, constrained set of component types (tables, charts, forms, badges). Radix UI primitives are accessible by default.
Options considered: Extend Radix UI primitives + Tailwind (chosen) vs. build from scratch vs. buy Shadcn/UI vs. buy a commercial system (MUI, Chakra).
Decision: Shadcn/UI (which is itself Radix UI + Tailwind, copy pasted into the project). Shadcn/UI gives us accessible primitives, full source ownership (no upstream breaking changes), and Tailwind native styling. The "buy" framing is misleading, Shadcn/UI is not a dependency; it is a starter kit we own and can modify freely. MUI and Chakra bring in CSS in JS at runtime, conflicting with ADR 007. Building from scratch would cost 2 3 engineer months of accessible component work we should not do at this stage.
Dial position: 7/10 toward velocity. The Shadcn/UI baseline handles 80% of component needs. We own the remaining 20% (custom chart components, financial data tables) and build them against the same Radix/Tailwind primitives.
Revisit trigger: Reopen if the Shadcn/UI component customization layer exceeds 3,000 lines of overrides (indicates we have diverged enough that the starter kit value is gone). Also reopen if a distinct brand design language is required (e.g., post acquisition white labeling) that the current system cannot accommodate without a rewrite.

Coherence Audit

Dial distribution: Auth outlier at 8 (justified by non negotiable compliance). All others cluster 5, 9 toward velocity. This is coherent for a seed stage B2C product. The one robustness outlier (auth) is defensible because it addresses a non negotiable constraint, not a performance preference.

Second order tension: ADR 007 (Tailwind, no SSR) is coupled to ADR 004 (CSR rendering). If ADR 004 is reopened due to organic search growth, ADR 007 must be reviewed simultaneously, Tailwind itself is fine with SSR, but the "no server side CSS injection concerns" argument disappears and the CSS in JS alternatives become more competitive.

Defense Narrative (spoken, 3 minutes)

"Clearline is a financial dashboard for freelancers. Our two top criteria are perceived performance under 2 second LCP and developer iteration speed. Everything else is secondary except two non negotiables: GDPR compliance and WCAG AA accessibility.

The most irreversible decision we made is system boundary. We chose a modular monolith over micro frontends because we have four engineers and a single full stack team. MFEs solve an organizational problem we do not yet have. The module boundaries we are drawing today preserve the option to extract services later without paying the MFE operational tax now.

From there, everything follows. Because our users are authenticated and navigate from bookmarks, SSR gives us no benefit. CSR lets us use React with Vite, which is the fastest dev experience and the deepest hiring pool for our team. CSR plus Tailwind plus Shadcn/UI is a coherent, zero runtime, accessible stack that a 4 person team can maintain without a dedicated platform team.

The highest risk assumption is that organic search stays below 15% of new signups. If it crosses that threshold, the rendering and framework decisions both come up for re evaluation simultaneously, that is a real cost, and I want to name it rather than hide it.

I expect the most pushback on not using Next.js, since it is the dominant React framework. My position is that Next.js in CSR mode is React plus complexity we are not using. If we ever need SSR, the migration from Vite to Next.js is a two week project, not a rewrite, we stay in React, and our component library is framework agnostic. That reversibility is why I am comfortable with this choice now."

Pitfalls.

Pitfall 1: Defending choices instead of positions.

The failure mode in an architecture review is becoming attached to the specific choices rather than the reasoning behind them. A skeptical reviewer who challenges your framework choice should not encounter defensiveness, they should encounter the criteria and the tradeoffs. If you cannot say "here is what would have to be true for me to change this," you are defending a choice, not a position. Fix: write the revisit trigger before the review. It forces you to articulate the conditions of change.

Pitfall 2: Scattered dial positions with no coherent story.

A portfolio where rendering is dialed to maximum robustness and styling is dialed to maximum velocity and state design is dialed back to maximum robustness cannot be explained in one sentence. Reviewers sense the incoherence even when they cannot articulate it. Fix: after writing all ADRs, tabulate the dial positions and ask whether they cluster. If they scatter, ask which ones are wrong.

Pitfall 3: Revisit triggers that cannot be measured.

"Revisit when the codebase becomes hard to navigate" is not a trigger, it is a feeling. Feelings are not monitored by dashboards. Fix: every trigger must reference a specific, observable metric with a threshold. "When the average time to onboard a new engineer exceeds 3 weeks, measured by time to first PR" is a trigger. "When the codebase gets too complex" is not.

Pitfall 4: Writing ADRs after the fact as documentation, not decisions.

ADRs written after the team has already committed to a choice are archaeology, not architecture. They tend to omit the options that were seriously considered and the arguments against the chosen option. Fix: the ADR is the decision making artifact, written during the evaluation, not after. The options considered section should contain options the team genuinely evaluated, not strawmen.

Pitfall 5: Treating the dossier as a one time artifact.

The most common failure of decision dossiers is that they are written once, praised, and then ignored until a crisis forces a rewrite. Fix: the revisit triggers are not aspirational, they are observable conditions wired into monitoring. Nominate a specific person to own the dossier review when a trigger fires. Put the triggers in the same place the team monitors other operational concerns.

Pitfall 6: Topology inversion, making high coupling decisions last.

Teams often pick a framework first because it is concrete and exciting, then discover that the rendering strategy the product actually needs is incompatible with the framework they have already committed to. Fix: enforce the topological ordering in Step 2. You must have clarity on org topology and system boundary before you make framework choices. If you do not have clarity, document the assumption explicitly and set a time bound trigger to revisit.

Pitfall 7: Assuming coherence without auditing.

Each ADR can be individually reasonable while the portfolio is incoherent. The audit step (Step 4) is not optional. Fix: tabulate decisions and dial positions, then read adjacent pairs. The second order tension in the Clearline example, that ADR 007 is coupled to ADR 004, was found by this audit, not by writing each ADR alone.

Terms Used.
Architecture decision dossier: A structured collection of ADRs covering every major decision domain for a product, maintained alongside the code and actively revisited when triggers fire.
Center of gravity: The two or three criteria and constraints that most decisions reference, expressed as a brief preamble to the dossier. A coherent portfolio has one; an incoherent portfolio has none.
Topological decision order: The sequence in which decisions should be made, ordered from most constraining and least reversible to least constraining and most reversible. Violating this order is the source of most "we have to rewrite" moments.
Dial coherence: The property of a portfolio where the dial positions of individual decisions cluster around a shared center of gravity rather than scattering randomly across the velocity to robustness spectrum.
Second order effect: A consequence of a decision that does not appear in the decision's own evaluation but shows up in a downstream decision's option space or constraint set.
Revisit trigger: A specific, measurable condition whose crossing means the assumptions underlying a past decision are no longer valid and the decision should be re evaluated using current evidence.
Defense narrative: A 2 5 minute structured verbal argument presenting the dossier to a skeptical architecture review, organized around the center of gravity, the most irreversible decisions, the highest risk assumption, and an explicit invitation for objections.
Highest risk assumption: The single assumption that, if wrong, would force the most decisions to be revisited simultaneously. Named explicitly in the dossier preamble.
Portfolio incoherence: The state where individually reasonable decisions conflict with each other when combined, producing a maintenance burden higher than either a fully velocity or fully robustness portfolio would.
Conway's Law (from L9): Organizations produce systems that mirror their communication structures. Applies to the full portfolio, not only to system boundary decisions.

Going Deeper.

The architecture decision dossier is a living document. The skills that keep it alive are observability (monitoring the metrics behind your triggers), structured ADR tooling (adr tools, Log4brains, or a simple directory), and the discipline to run the evaluation method again, fresh, without anchoring on the original choice, when a trigger fires.

For deeper reading:
"Fundamentals of Software Architecture" by Richards and Ford (O'Reilly, 2020), covers architectural thinking as a discipline, including fitness functions (their term for what this guide calls revisit triggers) and the concept of architecture as a set of decisions with explicit tradeoffs.
"Team Topologies" by Skelton and Pais, the organizational grounding for Conway's Law and the team topology first principle. Read this before making any system boundary decision on a team larger than 6.
"A Philosophy of Software Design" by Ousterhout, for the simplicity and depth framing that underlies the "minimum code that solves the problem" principle throughout this guide.
Architecture Decision Records (ADR) GitHub, Michael Nygard's original ADR format and a collection of community templates:
"Staff Engineer" by Will Larson, for the organizational context in which architecture decisions are actually made and defended at the staff level.

Bridge: This lesson is the capstone of the guide. There is no rung 11, but the practice never ends. Every production incident is a trigger audit. Every quarterly planning cycle is a chance to check whether the center of gravity has shifted. Every new engineer who joins the team is a reader of the dossier, and their confusion is signal. Master architects do not stop at the dossier, they treat the architecture as a continuously tended garden, not a monument built once and admired from a distance.

The guide began with a simple claim in L1: frontend work is a set of recurring, named decisions, and the expensive ones are worth separating from the cheap ones. Rung 10 is the proof that you have internalized that claim at every level of abstraction, in individual decisions, in the relationships between decisions, and in the organizational and temporal dynamics that make those decisions meaningful or irrelevant over time.


Part 15. Debug.

Frontend Architecture Tradeoffs: Debugging at Staff Level.
When the decision practice itself goes wrong, how to diagnose a bad architecture call, localize which decision poisoned the system, and stabilize before you root cause.

"Debugging" in this domain does not mean fixing a stack trace. It means diagnosing a decision that has started costing the team, sprints bleeding into rework, a rendering choice fighting a styling choice, a boundary that fossilized into a bottleneck. The bug is rarely in the code; it's in the reasoning that produced the code, and often in reasoning made months ago by someone who has since left. This playbook is how a staff engineer finds the poisoned decision, corners the hard ones, and knows when to stop diagnosing and stabilize.

How this layer fails.

The characteristic failure modes here are not compiler errors, they are decisions that were locally plausible and globally wrong. The recurring ones:
Criteria drift. The decision optimized for a criterion that wasn't the real one, the team weighted developer ergonomics when the binding constraint was SEO reach, and now organic traffic is bleeding. The classic tell: a technically excellent choice that nobody is happy with.
Constraint that was actually a preference. Something got treated as a hard constraint ("we must use framework X") that was really a teammate's taste or a resume line. The whole matrix bent around a bound that didn't exist, disqualifying options that would have won.
Second order ambush. The consequence of the consequence lands. SSR was chosen for TTFB; six months later the hydration tax is the top line item in the performance budget. The first order call was right and the second order effect was never priced.
Incoherent portfolio. Each decision is defensible alone but they fight each other, streaming SSR against a runtime CSS in JS library that can't render on the server, a micro frontend split that contradicts the team topology, a hardened state architecture the team's operational maturity can't run. Nothing is individually broken; the composition is (rung 10).
Reversibility misjudged. A one way door was walked through as if it were two way, auth placed at the client, a global store adopted for server data, and now the reversal cost is a quarter nobody budgeted.
Reckless debt surfacing. Deferred hardening that was never logged comes due as a surprise bill. Nobody chose it; it just wasn't written down, so it ambushes the sprint.
Stale decision, expired constraints. The call was correct when made, the constraints that drove it have since changed, and no revisit trigger fired, so a right answer quietly became legacy.

The triage sequence, the first fifteen minutes.

Order matters here, and the order is chosen to cut the most search space per minute:
Read the ADR first, or note its absence. Before touching anything, find the decision record. It tells you the original context, the criteria, and what was rejected, which instantly separates "this was always wrong" from "this was right and the world changed." If there is no ADR, that absence is itself the first finding: an undocumented decision means nobody can tell you why, and you're now debugging archaeology.
Re derive the binding constraint, then check it still holds. The fastest way to find a poisoned decision is to ask "what was the single constraint this bent around, and is that still the real constraint?" A constraint that has expired (or never existed) explains most bad calls faster than any code reading. This is second because it's cheap and it frequently ends the investigation.
Check coherence against the neighbors, not just the suspect. A frontend decision never fails alone, framework, state, data, rendering, and styling constrain each other. So third, look at the decisions adjacent to the symptom: the styling pain is often a rendering choice problem, the state bug is often a data boundary problem. You look here third because it's where the non obvious failures hide.

Why this order: the ADR is the cheapest, highest information read (someone already did the analysis); the binding constraint is the single most common root cause; and coherence is where the expensive, subtle failures live but takes the most effort to inspect. You spend your first fifteen minutes in descending order of information per minute.

Localizing the fault.

The search space is "which of the dozen plus interlocking decisions is causing this?" Halve it with these bisections:
Bisect by blast radius. Sort the candidate decisions by reversal cost. The high blast radius ones (rendering strategy, framework, auth placement, composition model) are both more likely to be the culprit and more likely to have an ADR you can read. Start there; the two way door details are usually noise.
Bisect by the criteria sheet. Line the symptom up against the original criteria. Is the pain in a criterion that was weighted low (you underinvested, a deliberate cut coming due) or weighted high (the decision failed at its own stated goal, a genuine mistake)? That single question cuts the space in half and tells you whether you're looking at debt or error.
Bisect by timeline. Ask when the pain started relative to when the decision shipped. Pain that appeared immediately points at a first order mistake; pain that appeared months later points at a second order effect or an expired constraint. The lag is a fingerprint.
Bisect coherence pairwise. When the portfolio feels incoherent, don't stare at all ten decisions, check them in pairs along the known coupling seams: rendering no styling, framework no state, state no data, composition no team topology. The fight is almost always between two specific neighbors, and pairwise inspection finds it far faster than holistic worry.

The hard bugs.

The invisible until scale second order effect. The decision was right at the size you tested and wrong at the size you shipped to, the hydration tax that's fine on the landing page and brutal across the app, the global store that's tidy with three consumers and a coordination nightmare with thirty. Cornering it: reconstruct the original spike and ask what scale it was run at, then re measure at current scale. The bug isn't the decision; it's that the decision's evidence expired. Fix the process by attaching a scale assumption to every spike so the expiry is visible.

The phantom constraint. An option was disqualified by a "hard constraint" that turns out to be negotiable, and the whole architecture is contorted around avoiding a thing that was never actually forbidden. Cornering it: trace the constraint to its source (the criteria sheet discipline from rung 2). If the source is a person's preference or an inherited convention rather than a real bound, you've found a phantom, and options you thought were closed are suddenly open. These are maddening because the contortion looks like sound engineering until you pull the thread.

The coherence heisenbug. Two individually correct decisions interact badly, but only under specific conditions, the CSS in JS library that works in dev (client rendered) and breaks in prod (server rendered), the state architecture that's fine until the framework's concurrent features touch it. It vanishes when you inspect either decision alone and only appears in composition. Cornering it: stop isolating. Reproduce in the environment where the two decisions actually meet (prod like SSR, real concurrency), because inspecting either half in isolation makes the bug disappear, that's what makes it a heisenbug.

The prod only rendering divergence. Everything is fine locally and broken in production because local dev and prod use different rendering paths, flash of unstyled content, hydration mismatch, SEO that works for your logged in eyes but not for the crawler. Cornering it: the fault lives in the gap between environments, so the move is to make local match prod's rendering mode and reproduce there. Debugging it in the environment where it doesn't happen is the trap.

The silent legacy drift. No incident, no error, just a slowly rising cost from a decision whose constraints quietly expired. The monolith that was right at two teams and is now throttling five; the CSR default that was right before organic search became your top channel. Cornering it: this one has no symptom sharp enough to trigger investigation, which is exactly the danger. You catch it only with periodic portfolio review against revisit triggers (rung 10), it is the bug that debugging on symptom structurally cannot find, so it demands scheduled inspection instead.

False trails.

Symptoms in this domain that reliably point at the wrong cause:
The framework gets blamed for a state problem. "React is slow" is almost always "we modeled server data as client state" (rung 7). The framework is the visible thing; the data boundary decision is the actual fault. Swapping frameworks fixes nothing and costs a quarter.
Styling pain that's really a rendering mode problem. FOUC and hydration mismatches get pinned on the CSS library when the true culprit is the rendering strategy the library was never chosen to fit. You'll rewrite your styling layer and reproduce the bug, because the styling choice was correct for a different rendering model than the one you shipped.
"We need micro frontends" as a cure for a coordination problem. Deploy friction gets diagnosed as a monolith problem when it's a team topology or CI problem. Splitting adds runtime coupling, version negotiation, and bundle duplication, real new costs, to "solve" something a boundary change never addresses (rung 9). The org problem follows you into the new architecture.
The loud recent change blamed over the quiet old decision. When pain surfaces, attention rushes to the most recent commit. But second order effects and expired constraints surface long after their cause, so the recent change is often innocent and the real fault is a decision from two quarters ago. Recency is a bias, not evidence.
A beautiful decision matrix mistaken for a correct one. The most dangerous false trail is your own rigor: a legible, well scored matrix feels like proof, but if the weights were wrong the whole thing is a confident mistake. Don't let the artifact's polish end the investigation into whether its inputs were right.

When to stop debugging.

The staff judgment call is knowing when root causing a decision has become more expensive than stabilizing around it, and having the discipline to switch modes cleanly.

Mitigate first when the bleeding is active. If a rendering or auth decision is actively costing users or revenue right now, you stabilize before you diagnose. Roll back to the last coherent state, or bolt on the cheapest mitigation that stops the loss (edge cache, feature flag off, revert to the prior rendering path), and only then open the investigation. Root cause is a luxury you buy with a stopped bleed, not a thing you do while it's flowing.

Rollback beats forward fix for one way doors gone wrong. If a high blast radius decision is failing, the instinct to "fix it forward" is usually a trap, you're compounding a one way door mistake with more irreversible work under pressure. Reverting to the prior decision, even at a cost, is often cheaper than debugging your way through a bad architecture in production. The reversal you planned for in the blast radius map is the reversal you now execute.

Preserve evidence while you stabilize. The failure of the incident is the best data you will ever get about which decision was wrong, and stabilizing tends to erase it. So before you roll back: snapshot the metrics that were breaching, capture the reproduction (the prod like rendering setup, the scale the second order effect appeared at), and note the exact state. Then write the reversal itself as an ADR, context, what failed, why you reverted, and the revisit trigger that must be met before anyone tries this path again. That record is what stops the team from re litigating the same failed decision in six months, and it turns a painful incident into the institutional memory the next engineer needs.

Know when the answer is "don't build." Sometimes the decision under debug shouldn't have been made at all, and the fix isn't a better version, it's deletion. Removing the micro frontend split, dropping the bespoke design system for an off the shelf one, collapsing back to the monolith: the courage to un make a decision is as much a staff move as making one. If diagnosis reveals the whole branch was a mistake, stabilizing means pruning it, not perfecting it.

See also.
Tools, the instruments that prevent most of these failures if set up beforehand
Concepts ladder, the ten rungs whose failure modes this playbook diagnoses
L04: reversibility and blast radius, the one way/two way judgment behind rollback first
L10: portfolio judgment and defense, coherence, revisit triggers, and periodic review
Incident response, the general mitigate first / preserve evidence discipline
Debugging, systematic fault localization as a general practice
Staff level thinking, the judgment layer behind when to stop


Part 16. Tools.

Frontend Architecture Tradeoffs: Tools.
The staff engineer's instrument panel for making, recording, and defending frontend architecture decisions, the concrete artifacts that turn instinct into evidence.

This domain has no CLI. Its instruments are documents, tables, and small experiments, the things that let you compare options instead of arguing vibes, and that let a decision survive the person who made it. A junior engineer treats these as ceremony to be skipped under deadline. A staff engineer knows they are the deadline: the half day spent on a criteria sheet is what saves the quarter spent unwinding the wrong rendering strategy. Below is the toolbox, how each instrument is actually wielded when the stakes are real, and, just as important, what each one cannot tell you.

The toolbox at a glance.

Core tools, deeply.

The weighted criteria sheet.

What it is. A short table: each row a criterion (time to first byte, hiring pool, reversal cost, SEO reach, operational burden), each with a weight, a source, and a stated way it would be measured. It is the concepts ladder rung 2 artifact made physical, and it is the single most load bearing instrument on this panel because every other tool measures against it.

How a staff engineer actually uses it. The tutorial version treats weights as neutral fact finding. The real move is the opposite: you write the criteria sheet knowing it is itself the decision in disguise, because whoever sets the weights has already chosen the winner. So you set the weights before you look at the options, publicly, with the stakeholders in the room, precisely so nobody (including you) can back fit the weights to the answer they wanted. The other real move is hunting for the single binding constraint: the one criterion whose weight is effectively infinite because failing it disqualifies the option regardless of everything else. Find that first and half the matrix collapses.

Power move. Attach a source to every weight, "SEO weighted high because 60% of signups arrive from organic search, per analytics", so the sheet defends itself. A criterion with no source is somebody's preference wearing a lab coat, and naming the source is how you tell a genuine requirement from a resume driven one (rung 2's whole point).

Blind spot. The sheet cannot tell you whether your weights are right, only whether you applied them consistently. Garbage weights produce a beautifully rigorous wrong answer. It also flattens interactions: framework, state, and data (rung 7) constrain each other, and a flat criteria sheet scored per decision misses that a locally optimal styling choice fights the rendering strategy globally.

The options / decision matrix.

What it is. Options down the rows (always including "do nothing" and "buy"), weighted criteria across the columns, a score in each cell, a weighted total per option.

How a staff engineer actually uses it. They distrust it in exact proportion to how convincing it looks. A matrix makes a comparison legible while hiding that the weights were a choice and the scores are guesses dressed as integers. So the staff move is to treat the total as a conversation starter, not a verdict: when the numbers say A wins by two points, you ask "do I actually believe A is better, or did I just pick weights that made it win?", and if the honest answer is that B feels right, that is a signal your criteria sheet is missing a criterion you care about. The matrix's real value is surfacing that gap, not producing the number.

Power move. Run a sensitivity check: jiggle the two most subjective weights by a reasonable amount and see if the winner changes. If a five percent weight nudge flips the decision, you don't have a decision, you have a coin flip wearing a spreadsheet, and you should say so out loud rather than launder the randomness through false precision.

Blind spot. It cannot price second order effects, the consequence of the consequence that bites six months out. A matrix scores the option you can see today; the hydration tax, the coordination cost of a global store, the governance burden of a bespoke design system all land later and never fit cleanly in a cell.

The spike.

What it is. A small, timeboxed, throwaway experiment that tests one falsifiable assumption on real conditions, a mid range Android on 4G, a production sized dataset, the actual auth flow, before you commit to the path that assumption underwrites.

How a staff engineer actually uses it. They spike the riskiest assumption, not the most interesting one. The discipline is converting an opinion ("SSR will be fast enough") into a falsifiable claim ("the landing page renders under 1.2s on a mid range Android on 4G") and then building the smallest possible thing that can kill that claim. The output that matters is not the demo, it is the number, and whether the number survives contact with reality. A spike that "worked" but never produced a measurement against the criterion is a prototype you fell in love with, not evidence.

Power move. Timebox it and pre commit to what result kills the option. "If p75 exceeds 1.5s, we drop SSR", written down before you run it, is what stops a spike from degrading into building the real thing, and stops you from moving the goalposts when you're emotionally invested in the outcome.

Blind spot. A spike measures the slice you built under the conditions you chose. It cannot see load, the long tail of real devices, the interaction with the code you haven't written, or the operational burden of running the thing at 3am. It de risks one assumption; it does not de risk the system.

The blast radius map.

What it is. A quick enumeration of what breaks if a decision is wrong, files, modules, teams, downstream products, external contracts, and how much coupling the decision introduces between parts that were independent.

How a staff engineer actually uses it. They use it to ration rigor. Deliberation is expensive; you cannot ADR every choice. The map sorts decisions into one way doors (wide radius, costly reversal, slow down, gather evidence, write it down) and two way doors (narrow radius, cheap reversal, decide fast, move on, revisit if wrong). The staff failure mode this prevents is the inverse: agonizing over a two way door while waving a one way door through in a standup.

Power move. Estimate reversal in the currency of the constraint that matters, usually engineer weeks and the number of teams who must coordinate, not in abstract "hard/easy." "Reversing this means three teams re cut their bundle boundaries over roughly a quarter" is a number that ends the debate about whether this deserves an ADR.

Blind spot. Blast radius is an estimate made from where you stand today, and coupling has a way of growing after the decision ships. The map is honest about known dependencies; the ones that hurt are the couplings that form later because the decision made them easy.

The ADR (Architecture Decision Record).

What it is. A short durable document: context, the decision, the alternatives considered and rejected, and the consequences accepted. It is how one person's judgment becomes institutional memory.

How a staff engineer actually uses it. They write the rejected options with as much respect as the chosen one, because the ADR's real audience is a future engineer who will look at the choice, think it's obviously wrong, and be one edit away from undoing it. The rejected alternatives section is the message in a bottle that says "we thought of that, here's why it lost", it is what stops a good decision from being casually reversed by someone who wasn't in the room. The other real move: an ADR is only honest if it records consequences you dislike. An ADR with no downsides listed is marketing, and readers can smell it.

Power move. Give every ADR a "revisit when" line at the bottom, the named metric or org event that should reopen it (see below). An ADR without one silently claims to be true forever, which is how architecture becomes legacy.

Blind spot. An ADR records the decision, not whether it was correct, and it cannot enforce itself. It is inert paper unless someone links to it, reads it, and honors the revisit trigger. It captures memory; it does not create discipline.

The debt ledger entry.

What it is. A tracked record of hardening you consciously deferred when you chose the ship faster dial position, what you cut, why, and the trigger that should force paying it down.

How a staff engineer actually uses it. They use it to keep the distinction between deliberate debt (a financing decision, taken with eyes open, logged) and reckless debt (a surprise bill nobody chose). The ledger entry is what makes deferral defensible: "we shipped full CSR and deferred SSR; paydown trigger is organic search traffic exceeding X% or LCP regressing past Y." Written down, that's a responsible financing choice. Unwritten, it's the thing that ambushes the team two quarters later when nobody remembers it was a choice at all.

Power move. Every entry gets a paydown trigger, not a date. "Fix later" rots; "fix when concurrent users cross 5k" fires exactly when the debt starts costing more than the fix. Triggers tie the debt to reality instead of to a calendar nobody rereads.

Blind spot. The ledger records what you knew you were deferring. It is silent on the hardening you didn't realize you were skipping, the unknown unknowns that no ledger can enumerate because you didn't know to write them down.

The revisit trigger.

What it is. A named condition, a metric threshold or an organizational event, that signals a past decision's constraints have shifted enough to justify reopening it.

How a staff engineer actually uses it. They set it at decision time, because that is the only moment you still remember why the decision was contingent. A trigger says "the monolith is right until we have three teams who cannot deploy without blocking each other", encoding the exact condition (a Conway's Law org boundary from rung 9) under which today's correct answer becomes tomorrow's bottleneck. Retrofitting triggers is nearly impossible: once the original context evaporates, all you can do is argue about the current state with no baseline.

Power move. Wire the trigger to something already measured, an existing dashboard metric, a headcount number, a p75 you already alert on, so it can actually fire without anyone remembering to check. A trigger nobody monitors is a wish.

Blind spot. A trigger only catches the futures you imagined. The change that actually forces the reversal is often one you didn't anticipate, which is why triggers reduce, but never eliminate, the need for periodic portfolio review (rung 10).

Choosing under pressure.

"There's no time, just pick something." Reach for the blast radius map first, and only that. Thirty seconds of "is this a one way or two way door?" is the highest leverage triage you can do. If it's a two way door, decide now on instinct and move, deliberation would be waste. If it's a one way door, that is precisely the moment to refuse the false urgency and buy an hour for a criteria sheet, because the reversal cost dwarfs the hour.

"Two options, the team is split, the debate is circular." The argument is circular because you're comparing options without a shared ruler. Stop scoring and build the weighted criteria sheet together, the split is almost always a disagreement about weights, not about facts, and surfacing the weights ends the loop. Then the matrix mostly fills itself in.

"We agree on the criteria but disagree on whether it'll perform." That's a factual dispute, and factual disputes get spikes, not more meetings. Convert the disagreement into a falsifiable claim, pre commit to the kill threshold, and let the number settle it. An afternoon of measurement beats a week of confident assertion from both sides.

"Leadership wants a decision recorded and defensible." Lead with the ADR, and make its rejected alternatives section the strongest part. Skeptical stakeholders (rung 10) are moved by named tradeoffs and considered and rejected options, not by authority, the ADR that shows its work is the one that survives the review.

Setup that pays rent.

The staff move is that the decision is not the moment to start generating evidence, by then you're improvising rigor under pressure. You instrument first, so the tools have data to bite on:
Stand up a decision log before the first big decision. A single folder of ADRs with a consistent template means that when the hard choice arrives, writing it down is a ten minute fill in, not a from scratch essay you'll skip because you're busy. The template is the discipline; the empty template you set up in calm is what you reach for in the storm.
Wire the metrics your future triggers will read. Revisit triggers and spike thresholds both need numbers, LCP/TTFB percentiles, organic traffic share, bundle sizes, per team deploy frequency. If those aren't already measured, your falsifiable assumptions have nothing to be tested against and your triggers can never fire. Instrument the handful of metrics your rendering, state, and boundary decisions will hinge on before you need to decide, because you cannot spike against a number you don't collect.
Keep a running debt ledger, not a per crisis one. A live ledger that every ship faster choice appends to means deferred hardening accumulates visibly instead of ambushing you. Start it empty on day one; a ledger created in response to a debt fire has already failed at its one job.
Pre agree the criteria weights for recurring decision types. Teams re litigate the same rendering and state placement tradeoffs on every feature. A house default, "we weight reversal cost and operational burden this way unless a project argues otherwise", turns most decisions into fast two way doors and reserves real deliberation for the genuinely novel one way doors.
Adopt the composition default in writing. Rung 9's lesson, the monolith is the default, a split is overhead until team topology forces it, belongs in a written standard before someone excited about micro frontends proposes one under deadline. A pre committed default means the burden of proof sits with the split, where it belongs, instead of with the person defending boring.

The through line: every instrument here works best when it already exists, half filled, before the pressure arrives. Setting them up is the calm day work that the incident cannot spare time for.

See also.
Concepts ladder, the ten rungs these tools operationalize
Debugging at staff level, what to do when the decision practice itself goes wrong
Dictionary, precise definitions of criterion, constraint, blast radius, and the dial
Design docs & ADRs, the ADR as a first class practice
Staff level thinking, the judgment layer these instruments serve
Decision making, the general discipline underneath the frontend specifics


Part 17. Dictionary.

Frontend Architecture Tradeoffs, Evaluating Before You Commit: Dictionary.

An exhaustive, alphabetically sorted glossary of terms used when evaluating and committing to frontend architectural decisions. Every entry is defined plainly and precisely; examples or analogies are included where they sharpen the meaning.

A.

ADR (Architecture Decision Record)
See decision record. The abbreviation is so widely used it has become the canonical term; tools like and GitHub templates use "ADR" as the filename prefix (e.g., ).

Architecture decision
A choice about the structure, technology, or constraints of a system that is difficult or costly to reverse and that shapes all subsequent work. Picking a component framework is an architecture decision; choosing a button label color is not. The distinguishing quality is that the decision creates path dependencies.

Auth placement
The layer of the stack responsible for enforcing authentication and authorization, options include the CDN/edge, a reverse proxy, the backend for frontend, or the client itself. Where auth lives determines latency, security surface, and which teams can change it; placing auth too far toward the client leaves protected routes exposed to determined users.

B.

Backend for frontend (BFF)
A server side adapter layer purpose built for a specific frontend client (or client type) rather than being a general purpose API. The BFF aggregates, reshapes, and secures data from downstream services so the client receives exactly what it needs in one round trip; the tradeoff is an additional service to deploy and maintain.

Binding constraint
A requirement that eliminates an entire class of solutions before evaluation begins, for example, "must render HTML in under 200 ms on a 3G connection" rules out a purely client side SPA regardless of other scores. Binding constraints should be identified first; running a full decision matrix only to be vetoed by a binding constraint wastes effort.

Blast radius
The maximum scope of harm caused if a given decision turns out to be wrong, how many teams, users, or systems are affected. A shared global CSS file has a large blast radius (any change can break any page); a scoped component style has a small one. Blast radius is a key input when deciding how much rigor to apply to a decision.

Build vs buy
The decision whether to construct a capability in house or adopt an existing library, SaaS, or open source solution. "Buy" (including open source) trades customization and vendor independence for faster delivery; "build" trades time and maintenance cost for exact fit control. Total cost of ownership analysis should cover ongoing maintenance, not just initial implementation.

Bundle budget
A hard upper limit on the JavaScript (or CSS) payload delivered to the client, expressed in kilobytes (often gzip compressed). Exceeding the budget triggers a build failure or review gate. Budgets are a forcing function that keeps performance from degrading silently as features accumulate, analogous to a financial budget that requires explicit approval to exceed.

C.

Cache invalidation
The process of marking cached data as stale or removing it so fresh data is fetched. It is notoriously hard to get right because the system must know when data changes, which cached copies are affected, and who needs to be notified, all without over invalidating (hurting performance) or under invalidating (serving stale data). Phil Karlton's quip, "there are only two hard things in computer science: cache invalidation and naming things", reflects genuine engineering pain.

Client side rendering (CSR)
A rendering strategy where the server sends a mostly empty HTML shell and a JavaScript bundle; the browser executes the bundle and constructs the DOM entirely in the client. CSR simplifies deployment (static files on a CDN) but produces a slow Time to First Byte of meaningful content and poor SEO without additional tooling.

Code splitting
The practice of dividing a JavaScript bundle into smaller chunks that are loaded on demand rather than all at once. A route based split ensures users only download code for the page they visit; a component level split defers heavy widgets until they are needed. Code splitting is a prerequisite for respecting a bundle budget as an application grows.

Context
In UI frameworks (e.g., React Context), a mechanism for passing data through the component tree without explicit prop drilling at every level. Context is appropriate for low frequency, broadly needed values (current user, theme, locale); using it for high frequency state causes excessive re renders and is a common misuse.

Conway's Law
The empirical observation, coined by Melvin Conway in 1968, that "organizations which design systems are constrained to produce designs which are copies of the communication structures of those organizations." In practice: if two teams have a hard boundary between them, the system will likely have a hard API boundary at the same point. Architecture decisions must account for, or deliberately reshape, team topology.

CSS in JS
A family of approaches that express component styles as JavaScript objects or tagged template literals colocated with component logic (e.g., styled components, Emotion). CSS in JS enables dynamic, prop driven styling and strong scoping but adds runtime overhead and a JavaScript dependency for styling, which has led many teams to shift toward zero runtime alternatives.

D.

Data fetching
The pattern by which a frontend retrieves data from an API or data source, options include fetch on render (waterfall prone), fetch then render (suspense/loader), render as you fetch (parallel), and server side fetching (no client round trip). The chosen pattern determines perceived latency, loading state complexity, and cache management strategy.

Decision matrix
A table that scores each candidate option against a set of weighted criteria, producing a numeric ranking. The matrix makes implicit tradeoffs explicit and auditable; its weakness is that the weights themselves embed assumptions that should be stated and challenged separately. A decision matrix is a communication tool as much as an analysis tool.

Decision record
See ADR. A short, structured document capturing: the context, the options considered, the decision made, and the consequences accepted. The record is written at decision time and committed alongside the code, so future engineers understand why, not just what, was chosen.

Deliberate debt
Technical debt incurred knowingly and with a documented plan to repay it, for example, hard coding a configuration value to ship faster with a ticket filed to externalize it next sprint. Deliberate debt is a rational tradeoff; it becomes problematic only when the repayment plan is ignored. Contrast with accidental debt, which accumulates through ignorance or haste.

Design system
A shared collection of reusable UI components, design tokens, interaction patterns, and documentation that allows multiple teams to build consistent interfaces without re inventing common elements. A design system is a product in itself, it requires versioning, deprecation policies, and dedicated ownership; treating it as a side project is a common failure mode.

Design tokens
Named variables that encode the atomic visual decisions of a design system, colors, spacing scales, type scales, motion durations, in a platform agnostic format (e.g., JSON or YAML). Tokens are compiled into CSS custom properties, Swift constants, or Android resources, ensuring a single source of truth across platforms. Changing color.brand.primary in one token propagates everywhere automatically.

E.

Edge rendering
Executing rendering logic at CDN edge nodes geographically close to the user rather than at a centralized origin server. Edge rendering reduces Time to First Byte for server rendered content by eliminating trans continental round trips; the tradeoff is constrained runtime environments (no Node.js APIs, limited memory) and added complexity in cache invalidation across hundreds of edge locations.

F.

Framework lock in
The degree to which adopting a particular framework makes migrating away from it prohibitively expensive, because patterns, tooling, hiring pipelines, and developer habits all align to that framework. Lock in is not inherently bad (a stable framework delivers compounding returns) but must be acknowledged as a long term commitment and a one way door for most teams.

H.

Hardening
The work done after a feature is functionally complete to make it production safe: adding error boundaries, rate limiting, input validation, accessibility compliance, monitoring hooks, and load testing. Hardening is routinely underestimated during planning because it is invisible until something breaks in production.

Hydration
The process of attaching JavaScript event listeners and framework state to server rendered HTML that has already been delivered to the browser. Full hydration re executes the entire component tree on the client even though the HTML already exists; this "double render" cost motivates partial hydration and islands architecture. Think of it as the difference between handing someone a printed form (SSR HTML) versus giving them a live, interactive one (after hydration).

I.

Incremental static regeneration (ISR)
A hybrid rendering strategy (pioneered by Next.js) that pre renders pages as static HTML at build time but can re generate individual pages in the background after a configurable time to live expires, without a full rebuild. ISR gives the performance of static delivery with the freshness of server rendering for content that changes infrequently.

Independent deployability
The property of an architecture where one team can build, test, and release their portion of the system without coordinating deployments with other teams. Independent deployability is the central promise of micro frontends and micro services; it requires strict interface contracts between parts and breaks down when teams share mutable global state or unversioned APIs.

Islands architecture
A rendering strategy that delivers a page as mostly static HTML with isolated, independently hydrated interactive components ("islands") embedded within it. Most of the page ships zero JavaScript; only the islands load and hydrate their own bundles. Astro popularized this pattern; the benefit is dramatically less JavaScript shipped to the client.

L.

Lifted state
State that has been moved from a child component up to a common ancestor so that sibling components can share it. Lifting is simple and correct for nearby siblings; when state must be lifted many levels, the resulting prop drilling motivates a store, context, or server state solution instead.

M.

Micro frontends
An architectural style that decomposes a frontend application into independently owned, developed, and deployed vertical slices, typically aligned to product domains (e.g., checkout, catalog, account). Each slice is owned by one team end to end. The benefit is team autonomy and independent deployability; the cost is shared dependency management, consistent UX across seams, and runtime composition overhead.

Module federation
A Webpack (and now Vite/Rspack) feature that allows a JavaScript bundle to expose and consume modules from other independently deployed bundles at runtime, without build time coupling. Module federation is the primary technical mechanism enabling micro frontend composition; it handles version negotiation and shared dependency de duplication.

Monolithic SPA (single page application)
A frontend architecture where the entire application is compiled into one JavaScript bundle (or a small set) and rendered client side, with a single deployment unit. Monolithic SPAs are simple to develop initially but become difficult to scale across teams as the codebase grows, because deployment of any change requires re deploying the whole application.

MVP cut
The decision about which features to exclude from a minimum viable product in order to ship sooner. An MVP cut is only safe if the excluded functionality does not require undoing architectural decisions made for the MVP; cutting a feature is easy, but cutting it in a way that doesn't paint you into a corner requires deliberate design.

O.

Observability
The degree to which the internal state of a running system can be inferred from its external outputs, logs, metrics, and traces. An observable frontend emits structured events for errors, interactions, and performance marks so that on call engineers can diagnose issues without deploying new instrumentation. Observability is designed in, not bolted on.

One way door
A decision that is effectively irreversible once made, where the cost of undoing it (migration effort, data loss, broken contracts) is so high that the team will almost certainly live with it indefinitely. Choosing a primary CSS methodology or a database schema for a live product are one way doors. One way doors demand proportionally more rigor: slower deliberation, broader stakeholder input, explicit documentation.

Operability
The ease with which a system can be deployed, monitored, scaled, and debugged by the team responsible for running it. An operable frontend has clear build pipelines, environment parity, feature flags for safe rollouts, and runbooks for common failure modes. Operability is a quality attribute that is easy to defer and expensive to retrofit.

P.

Partial hydration
A strategy that hydrates only the interactive components on a page rather than the entire component tree. Static parts of the page (header text, marketing copy) are never hydrated and ship no JavaScript runtime cost. Partial hydration is the mechanism underlying islands architecture and is supported natively in frameworks like Astro and Qwik.

Performance budget
See bundle budget, but generalized to encompass all measurable performance metrics: bundle size, Largest Contentful Paint, Time to Interactive, Total Blocking Time, and more. A performance budget is a contract with the user that the product will feel fast; it is enforced by CI gates that fail builds violating any metric.

Proof of concept (PoC)
A minimal, throwaway implementation built to validate that a proposed approach is technically feasible before committing to it. A PoC answers "can we?", it is explicitly not production code and should not be promoted to production. Contrast with a spike (exploration) and an MVP (production grade but minimal).

Q.

Quality attributes
Non functional requirements that characterize how well a system performs its functions, performance, availability, security, maintainability, testability, accessibility, and scalability. Quality attributes compete with each other (security adds latency; testability adds abstraction) and must be explicitly prioritized for a given product context rather than treated as universally important.

R.

Reversibility
The ease with which an architecture decision can be undone or changed once made. Reversibility exists on a spectrum from trivially reversible (renaming a CSS class) to practically irreversible (migrating away from a framework with thousands of component usages). Explicitly assessing reversibility prevents teams from applying the same deliberation overhead to every decision regardless of stakes.

Revisit trigger
A pre defined condition that, when met, signals that a previously made architecture decision should be re evaluated, for example, "revisit the monolith vs micro frontends split if the team grows beyond 20 engineers" or "revisit ISR if page count exceeds 50,000." Documenting revisit triggers in the ADR converts a point in time decision into a living, adaptive one.

S.

Second order effects
Consequences that are not the direct result of a decision but arise from its interactions with the broader system over time. Choosing CSS in JS increases bundle size (first order); that increased bundle size slows mobile load times, which decreases conversion, which reduces revenue (second order chain). Good architecture evaluation traces at least one level beyond the immediate outcome.

Server state
Data that originates on the server, is fetched asynchronously by the client, and must be kept synchronized with the server's authoritative copy. Libraries like TanStack Query and SWR treat server state as a distinct category from local UI state, providing caching, background revalidation, and optimistic updates. Conflating server state with local state is a leading cause of stale data bugs.

Server side rendering (SSR)
A rendering strategy where the server generates a complete HTML document for each request, sends it to the browser, then hydrates it with JavaScript. SSR improves Time to First Byte, SEO, and perceived load time for content heavy pages; the costs are server compute on every request, hydration overhead, and increased deployment complexity versus static delivery.

Session management
The strategy for creating, storing, validating, and expiring a user's authenticated session, options include stateful server sessions (session ID in a cookie, state in a database), stateless JWTs (signed token carries all claims), or a hybrid (short lived JWT + refresh token). The choice affects scalability, revocability, and the surface area for common attacks (CSRF, session fixation, token theft).

Spike
A time boxed investigation, typically one to three days, into an unknown or risky aspect of a problem, without the expectation of shipping production code. A spike produces knowledge (a written finding, a throwaway prototype) that reduces uncertainty enough to estimate and plan real work. Named after an Extreme Programming practice.

State colocation
The principle of keeping state as close as possible to the components that use it, in local component state when only one component needs it, in a shared parent when siblings need it, in a store only when many distant components need it. Colocating state reduces complexity and unnecessary re renders; violating it (storing everything globally) creates invisible coupling across the application.

Static site generation (SSG)
A rendering strategy where HTML pages are generated at build time, before any user request, and served as static files from a CDN. SSG delivers the fastest possible Time to First Byte and the simplest possible hosting; the limitation is that content is only as fresh as the last build, making it unsuitable for frequently changing or user personalized pages.

Store
A dedicated, centralized container for application state that is shared across many components, examples include Redux, Zustand, Pinia, and NgRx. Stores excel at cross cutting state (authentication status, shopping cart contents) that does not belong to any single component subtree. Overusing a store for local UI state is a common anti pattern that adds indirection without benefit.

Streaming SSR
A server side rendering technique where the server begins sending HTML to the browser as soon as the first chunks are ready, without waiting for the entire page to be rendered. The browser can start parsing and rendering above the fold content while the server continues generating the rest. React 18's Suspense aware streaming is the canonical implementation.

T.

Team topology
The deliberate design of team structures and interaction modes to optimize for fast software delivery, drawing on Matthew Skelton and Manuel Pais's Team Topologies framework. The four fundamental team types (stream aligned, enabling, complicated subsystem, platform) and three interaction modes (collaboration, X as a Service, facilitating) provide vocabulary for matching organizational structure to desired architecture. See also Conway's Law.

Technical debt
The accumulated cost of past shortcuts, expedient decisions, and deferred improvements that now make future changes slower and riskier. Like financial debt, it accrues interest, the longer it sits, the more it costs to service. Technical debt is inevitable; the goal is to make it visible, deliberate, and managed rather than invisible and compounding.

Debt ledger
A maintained list of known technical debt items, each with an estimate of its carrying cost and a proposed repayment approach. A ledger makes debt visible to leadership and prevents it from being perpetually deprioritized. Without a ledger, debt is hidden and its aggregate cost is systematically underestimated.

Time to first byte (TTFB)
The elapsed time between a browser making an HTTP request and receiving the first byte of the response. TTFB is a leading indicator of server performance and network latency; it is directly impacted by rendering strategy (SSG and edge rendering minimize it; origin SSR maximizes it) and is a Core Web Vital input.

Total cost of ownership (TCO)
The full cost of a technology choice over its expected lifetime, including initial implementation, licensing, hosting, maintenance, upgrades, migration risk, and the opportunity cost of the engineers who must maintain it. TCO analysis counters the bias toward "free" open source options that carry large maintenance burdens, and toward cheap SaaS options that become expensive at scale.

Two way door
A decision that can be reversed cheaply if it turns out to be wrong, the team can walk back through the door. Most day to day engineering choices are two way doors (a utility function's interface, a color token name). Two way doors should be made quickly, with less deliberation, to preserve velocity. Jeff Bezos popularized this framing at Amazon.

U.

Undifferentiated heavy lifting
Infrastructure or operational work that every company must do but that provides no competitive advantage, authentication, logging pipelines, CI/CD, DNS management. Coined in Amazon's cloud strategy. The principle argues that teams should aggressively buy or use managed services for undifferentiated work so engineering effort concentrates on problems unique to the business.

Utility first CSS
A CSS methodology (popularized by Tailwind CSS) where styles are composed from small, single purpose utility classes applied directly in HTML markup rather than in separate CSS files with semantic class names. Utility first eliminates dead CSS accumulation and removes the need for naming decisions, at the cost of verbose markup and a steeper initial learning curve for developers accustomed to semantic CSS.

W.

Weighted criteria
Evaluation criteria assigned numerical weights that reflect their relative importance to a specific decision. In a decision matrix, a criterion weighted 3 no contributes three times as much to the final score as one weighted 1 no. Weighting forces explicit prioritization; the act of arguing about weights is often more valuable than the final score itself.

Z.

Zero runtime CSS
CSS in JS approaches (e.g., Linaria, vanilla extract, StyleX) that extract styles to static CSS files at build time, producing no JavaScript overhead at runtime. Zero runtime CSS combines the developer experience of colocation with the performance profile of plain CSS; the tradeoff is that dynamic styles (computed from runtime JavaScript values) must be expressed as CSS custom properties rather than arbitrary JS expressions.

Last updated: 2026 06 13
