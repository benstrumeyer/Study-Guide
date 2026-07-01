# Frontend Architecture Tradeoffs — Evaluating Before You Commit
## Concepts Ladder

Most frontend decisions feel urgent in the moment and invisible in hindsight — until the wrong ones calcify into the codebase and start costing you sprints. This ladder builds the judgment to tell a real architecture choice from a reversible detail, to evaluate options with evidence instead of instinct, and to defend the result to people who will reasonably disagree with you. Each rung adds one sharper tool; by the top you can hold the whole portfolio in your head and know when to revisit it.

---

## Rung 1 — [Beginner] What Counts as an Architecture Decision

**Cluster: The frontend decision surface**

Frontend engineers make dozens of choices per day, but only a handful are architecture decisions: the ones that are hard to reverse, carry a wide blast radius, and constrain every choice that follows. This rung names the recurring decision surface — rendering strategy, framework choice, state model, data-fetching layer, styling system, bundling, and auth placement — and teaches you to sort each into "architecture-level" or "implementation detail" by asking two questions: how expensive is reversal, and how many things break if it is wrong?

Learning the vocabulary matters before the method: a *cost* is what you pay to pick an option; a *constraint* is a bound you cannot negotiate past; a *criterion* is what you are optimizing for; a *second-order effect* is the consequence of the consequence, usually the thing that bites you six months later.

**Handle:** Produce a one-page inventory of the live frontend decisions in an existing app, each tagged as architecture-level vs implementation-level with a one-line reason.

---

## Rung 2 — [Beginner] Surfacing the Real Criteria and Constraints

**Cluster: Where requirements actually come from**

Requirements arrive disguised as feature requests, Slack opinions, and inherited conventions. This rung traces them back to their actual sources — users, business model, team shape, and platform — and separates functional requirements ("it must do X") from quality attributes ("it must do X fast enough, securely enough, accessibly enough"). Turning fuzzy goals into weighted, measurable criteria is the skill; spotting the single binding constraint that secretly decides everything is the payoff.

Most failed architecture decisions were not wrong on technical grounds — they were wrong because the engineer optimized for the wrong criterion, or mistook a teammate's preference for a hard constraint. Distinguishing genuine requirements from inherited assumptions and resume-driven preferences is a discipline, not a personality trait.

**Handle:** Write a weighted criteria sheet for one concrete project — each criterion with a weight, a source, and how it would be measured — and identify the single binding constraint.

---

## Rung 3 — [Novice] The Evaluation Method: Comparing Options, Not Vibes

**Cluster: The repeatable evaluation loop**

A good architecture decision is not the one that felt right in the room; it is the one that survived a structured comparison against evidence. This rung installs the loop: enumerate viable options including "do nothing" and "buy," score each against the weighted criteria from rung 2, surface the assumptions each option relies on, spike the riskiest one, reason about second-order effects, and record the rationale. Decision matrices are useful and dangerous — they make the comparison legible while hiding the fact that criteria weights are themselves a choice.

Falsifiable assumptions are the engine here. An opinion says "this will be fast enough"; a falsifiable assumption says "this will render the landing page under 1.2 s on a mid-range Android device on 4G" — and a spike either confirms or kills it before you commit.

**Handle:** Run a full option comparison for one real decision (e.g. rendering strategy) end to end: options table scored against the rung-2 criteria, a named riskiest assumption, and a spike plan to test it.

---

## Rung 4 — [Novice] Reversibility, Blast Radius, and Decision Records

**Cluster: One-way vs two-way doors**

Not all decisions deserve the same deliberation. A two-way door — easily undone, narrow blast radius — should be made fast and revisited cheaply. A one-way door — expensive to reverse, wide blast radius, high coupling — justifies slowing down, gathering evidence, and writing it down. Estimating blast radius means mapping what breaks (files, teams, products, contracts) if the decision turns out to be wrong, and how much coupling it creates between otherwise independent parts of the system.

Capturing decisions durably in Architecture Decision Records (ADRs) — context, decision, consequences — is the practice that turns individual judgment into institutional memory. An ADR is only honest if it also records when reality shifted and the decision was reopened.

**Handle:** Classify three decisions from your app as one-way or two-way doors with blast-radius estimates, then write a complete ADR for the most irreversible one.

---

## Rung 5 — [Intermediate] The Ship-Faster-vs-Harden Dial

**Cluster: Treating every decision as a dial, not a binary**

Every architecture choice has at least two legitimate dial positions: the ship-faster cut (minimum viable, deferred hardening, tracked debt) and the hardened build (resilience, scale, security, observability, testing, operational maturity). Neither position is irresponsible by default — what is irresponsible is picking one without reading the constraints or forgetting to track what was deferred. Deliberate technical debt is a financing decision; reckless technical debt is a surprise bill.

The discipline is threefold: name the dial position explicitly, record the deferred hardening as a ledger entry with a paydown trigger, and know when the right answer is not to build at all. Runway, reversibility, blast radius, and team capacity are the inputs; the dial position is the output.

**Handle:** Take one decision and write both versions explicitly — the ship-faster cut with a tracked debt ledger entry, and the hardened version — plus a written rationale for which position the current constraints justify.

---

## Rung 6 — [Intermediate] Rendering and Delivery Strategy

**Cluster: CSR, SSR, SSG, ISR, streaming, and islands as a spectrum**

Rendering strategy is one of the highest-leverage frontend architecture choices because it touches time-to-first-byte, interactivity timing, SEO, infrastructure cost, and operational complexity all at once. Client-side rendering, server-side rendering, static generation, incremental static regeneration, streaming, and the islands architecture are not competing frameworks — they are points on a spectrum, each with distinct tradeoffs that map to distinct content and audience profiles.

Hydration cost is the hidden tax of SSR: sending HTML to the browser and then re-executing the same JavaScript to attach behavior is expensive, and partial or progressive hydration strategies exist precisely to pay only the hydration cost you need. Applying the dial: the cheap default (full CSR or full SSG) versus the hardened multi-mode setup each carries a different operational burden that must be named alongside the performance and cost consequences.

**Handle:** Produce a decision record selecting a rendering strategy for a given app profile, scored against criteria, with the ship-faster default and the hardened variant both spelled out and the perf/cost consequences named.

---

## Rung 7 — [Advanced] Framework, State, and Data Boundaries

**Cluster: Three tightly coupled choices evaluated together**

Framework selection, state architecture, and data-fetching strategy cannot be evaluated independently because they constrain each other: a framework choice limits state primitives; a state model shapes how you fetch and cache; a performance budget forces code-splitting boundaries that feed back into both. The framework tradeoff is lock-in, hiring pool, and longevity against the productivity of an opinionated toolchain; the strong default is the most boring option that meets your criteria.

The most common state architecture mistake is modeling server data as client state — reaching for a global store to hold data that should live in a cache with invalidation rules. State placement lives on a spectrum from local component state to lifted state to context to a client store to server state, and each step to the right adds coordination cost that only pays off when the problem genuinely requires it.

**Handle:** Design the state-and-data architecture for a non-trivial feature: a diagram of where each piece of state lives and why, the fetching/caching strategy with invalidation rules, and a stated performance budget the framework choice must respect.

---

## Rung 8 — [Advanced] Styling and Design System: Build vs Buy

**Cluster: Styling strategy as an architecture choice**

Styling is not a cosmetic decision. Runtime CSS-in-JS, zero-runtime or compiled CSS-in-JS, and utility-first CSS trade against each other on runtime performance, SSR compatibility, theming ergonomics, and the size of the generated CSS artifact — and the wrong choice for a server-rendered product shows up as a flash of unstyled content or a hydration mismatch. The architecture question is not which syntax feels nicest but which tradeoffs match the rendering model and performance budget.

The design system build-vs-buy decision amplifies the styling choice: a bespoke design system is a long-running product with its own versioning, governance, accessibility debt, and maintenance tax. Adopting an off-the-shelf system — even one that constrains your visual language — is often the staff-level move because it buys back months of engineering that compound into user-facing features. The case for building must clear the bar of "we have tried the existing options and they fail our binding constraints."

**Handle:** Write a build-vs-buy decision record for a design system plus a styling-strategy choice, including a total-cost-of-ownership comparison and the ongoing operational/governance burden of each option.

---

## Rung 9 — [Expert] System Boundaries: Monolith, Micro-Frontends, and Where Auth Lives

**Cluster: The highest-blast-radius structural choices**

Micro-frontends and module federation solve a real problem — independent deployability across large teams — but they introduce runtime coupling, version negotiation, bundle duplication, integration testing complexity, and a shared-dependency coordination tax that a monolithic SPA simply does not have. The default is the monolith. Conway's Law means the right boundary is the org boundary: if two teams cannot coordinate a deploy without blocking each other, a split may be warranted; if they can, the split is overhead.

Auth placement carries security consequences that make it one of the highest-stakes choices on the board. Auth at the client is the weakest position — it can be bypassed. Auth at the edge trades latency for a thin session surface. A backend-for-frontend owns the session and hides tokens from the browser entirely. The right placement follows from the threat model and the session management strategy, not from what the framework tutorial demonstrated.

**Handle:** Produce a boundary decision record that places auth and chooses a composition model (monolith/MFE/federation) justified primarily by team topology and blast radius, with the operational cost of the split made explicit.

---

## Rung 10 — [Master] Architect-Level Judgment: Sequencing, Defending, and Revisiting the Whole Portfolio

**Cluster: Composing individual decisions into a coherent architecture**

Individual decisions made in isolation can be locally correct and globally incoherent — a streaming SSR rendering strategy that fights a runtime CSS-in-JS library, a micro-frontend split that contradicts the team topology, a hardened state architecture that outpaces the team's operational maturity. The master-level skill is composing all the decisions so their dial positions reinforce each other, sequencing them by reversibility and dependency so earlier choices do not close off later options unnecessarily, and holding the whole under a single coherent rationale.

Defending to skeptical stakeholders requires evidence, not authority: named tradeoffs, explicit criteria weights, spike results, and the alternatives you considered and rejected. Equally important is setting trigger conditions — named metrics or org events that signal when a past decision should be reopened. Architecture that cannot be revisited becomes legacy; the discipline is in knowing when the constraints that drove a decision have changed enough to warrant the cost of changing course.

**Handle:** Write and defend a complete architecture decision dossier for a real or realistic product — coherent decisions across every domain, each with dial position, ADR, and a named revisit trigger — and present its rationale as you would to an architecture review.
