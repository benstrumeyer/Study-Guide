# Architect-Level Judgment: Sequencing, Defending, and Revisiting the Whole Portfolio

> **The coherent portfolio**: An architecture is not a list of decisions — it is a system of decisions that reinforce each other, sequenced deliberately and maintained as reality changes.

**Tier:** Master  ·  **Lesson handle:** Write and defend a complete architecture decision dossier for a realistic product — coherent decisions across every domain, each with dial position, ADR, and a named revisit trigger — and present its rationale as you would to an architecture review board.

---

## Intuition

Imagine a jazz ensemble. Each musician makes individual choices — tempo, key, phrasing, volume — but mastery is not about any one instrument playing perfectly in isolation. It is about the musicians listening to each other so that every choice serves the whole. A drummer who plays complex patterns while the pianist is playing sparse chords is not demonstrating skill — they are demonstrating a failure to listen.

Architecture at the staff and principal level works the same way. Every decision you made in rungs 1 through 9 was, in a sense, a single instrument: rendering strategy, framework choice, state boundaries, styling approach, system boundaries, auth placement. Rung 10 is learning to conduct the ensemble.

The junior engineer asks "which framework should we use?" The senior engineer asks "which framework should we use, given our rendering strategy and team size?" The staff engineer asks "given our rendering strategy, team size, hiring pipeline, org structure, and the features on the two-year roadmap, what is the sequenced, coherent set of choices that we can defend today, revisit intelligently as reality shifts, and hand off to a team that doesn't need us in the room?"

The capstone skill is not knowing more facts. It is developing the judgment to see the second-order effects — how framework choice constrains state design, how state design constrains rendering, how rendering constrains the system boundary conversation, how all of it is constrained by your org chart — and to build a dossier that is internally consistent, explicitly reasoned, and actively maintained.

---

## What's Actually Happening

### Decisions Are Not Independent

Every earlier rung presented a decision domain as if it could be evaluated in relative isolation. That was a pedagogical convenience, not a description of reality. In practice, every major architectural decision creates constraints on every other:

- **Rendering strategy (L6) constrains framework choice (L7).** If you commit to heavy SSR with streaming, you eliminate frameworks that have poor server-side stories. If you commit to pure CSR, you give up the rendering-performance lever for public content.
- **Framework choice constrains state and data design (L7).** React's unidirectional data flow makes global mutable stores awkward; a signals-based framework like Solid changes where derived state should live.
- **State design constrains styling approach (L8).** If your design system components own their own state (e.g., headless UI), you need a styling layer that can coexist with component-encapsulated logic. A utility-first approach pairs differently than CSS Modules.
- **Styling approach and framework together constrain the monolith-vs-MFE decision (L9).** Micro-frontends become dramatically harder if teams share a runtime CSS-in-JS library that maintains a single injection order — you've created an invisible coupling that shows up as z-index wars and flash-of-unstyled-content in production.
- **System boundary choice (L9) constrains auth placement.** If you split into micro-frontends or a BFF-fronted multi-service backend, you cannot put auth in a single Next.js middleware anymore — you now need a gateway or a shared session service.
- **All of the above are constrained by org structure.** Conway's Law (introduced in L9) applies to the whole portfolio, not just system boundaries. Your framework choice is a team interface. Your state model is a coordination protocol. Your design system governance is an organizational decision disguised as a technical one.

The second-order effects are where staff engineers earn their title. Anyone can evaluate a single decision in isolation. The hard part is holding the whole board in your head, spotting when two individually-reasonable choices are in tension, and resolving that tension explicitly rather than letting it surface as a production incident six months later.

```mermaid
flowchart TD
    Render["Rendering strategy"] --> Framework["Framework choice"]
    Framework --> State["State and data design"]
    State --> Styling["Styling approach"]
    Framework --> Styling
    Styling --> Boundary["Monolith vs MFE decision"]
    Boundary --> Auth["Auth placement"]
```

*Each decision narrows the option space of the one after it — the coupling chain the bullets above describe, not the recommended build order (that ordering is in the next section).*

### The Portfolio Has a Topology

Not all decisions are created equal as portfolio elements. They differ in two dimensions you've seen throughout this guide:

1. **Reversibility** (L4): How expensive is it to change this decision after the fact? Framework choice is a one-way door. Naming a React component is a two-way door.
2. **Coupling degree**: How many other decisions does this decision constrain? Rendering strategy and system boundaries are high-coupling decisions. Whether you use Tailwind's `gap-4` or `gap-3` is zero-coupling.

A portfolio has a natural dependency order — a topology — and violating it is the source of most "we have to rewrite everything" moments. The canonical mistake is: team picks a framework (high-coupling, one-way door) before they have clarity on rendering requirements (which constrain the framework options). Later, when the product needs SSR for SEO, the framework doesn't support it well, and the "rewrite" conversation begins.

**The rule:** sequence decisions from most-constraining to least-constraining, and from least-reversible to most-reversible. In practice this looks like:

1. Org structure and team topology (constrains everything; very hard to change)
2. System boundary (monolith vs. MFE; high coupling, high cost to change)
3. Auth placement (depends on system boundary; hard to change later)
4. Rendering strategy (constrains framework; medium cost to change)
5. Framework (constrains state, data, and styling; high cost to change)
6. State and data design (constrained by framework; medium cost to change)
7. Styling and design system approach (constrained by framework; medium-to-high cost to change)
8. Design system build vs. buy (lower coupling than approach; medium cost to change)

Within each layer, use the evaluation method from L3. But sequencing the layers this way ensures you are not painting yourself into corners.

### Dial Coherence

In L5 you learned that every decision has a "dial" between cheap-and-fast and robust-and-durable. A portfolio of decisions has a *dial position coherence* requirement: the positions should cluster, not scatter.

A common failure mode is a portfolio where:
- Rendering strategy is dialed to "maximum robustness" (full SSR with streaming, edge-deployed)
- Framework is dialed to "maximum velocity" (prototype-friendly, large surface area, lots of magic)
- State design is dialed to "maximum robustness" (event sourcing, strict immutability)
- Styling is dialed to "maximum velocity" (inline Tailwind, no design tokens, no governance)

This portfolio is incoherent. It cannot be defended to a skeptical stakeholder because the choices do not tell a coherent story about what the team is optimizing for. The "velocity" choices will create bugs that the "robustness" choices cannot catch because they are in different layers. The maintenance burden is higher than either a fully-robust or a fully-velocity portfolio would produce.

A coherent portfolio has a *center of gravity*: a few key constraints and values that most decisions reference. "We are an early-stage B2C consumer app where time-to-first-meaningful-paint and developer iteration speed are the top two criteria" is a center of gravity. "We are a regulated fintech product where audit traceability and WCAG AA compliance are non-negotiable and velocity is secondary" is a different one. Most decisions should be explicable by reference to that center of gravity.

### Revisit Triggers, Not Review Schedules

The final piece of architect-level judgment is knowing when to reopen a decision. The naive approach is a calendar: "We'll revisit the framework choice in Q3." This is almost always wrong. Decisions should be reopened when *conditions change*, not when time passes.

A revisit trigger is a specific, measurable condition whose crossing means the assumptions underlying a decision are no longer valid:

- "Revisit the monolith boundary when any single team owns more than 40% of the monolith's surface area" (org-structure trigger)
- "Revisit the CSR rendering strategy when organic search becomes a top-3 acquisition channel" (business trigger)
- "Revisit the buy-vs-build design system decision when our Radix UI customization patch set exceeds 2,000 lines" (technical trigger)
- "Revisit the Next.js framework choice if bundle size exceeds 500 kB gzipped on the critical path, after optimization" (performance trigger)

Triggers are written at decision time, not revisit time. This matters because the person who made the decision has the most context on what assumptions it rested on. Future maintainers inherit the trigger without needing to reconstruct the original reasoning.

When a trigger fires, you run the full evaluation method from L3 again, updated with current evidence. Sometimes the original choice survives. Sometimes it does not. Either outcome is fine — the point is that the decision is revisited deliberately rather than by crisis.

---

## The Workflow (Copy This)

This is the procedure for producing, presenting, and maintaining an architecture decision dossier. Run it in order.

**Step 1: Establish the center of gravity.**

Write three sentences that capture what this product is optimizing for, what is non-negotiable, and what is explicitly deprioritized. This becomes the preamble of the dossier and the lens through which every subsequent decision is evaluated. If you cannot write these three sentences, you are not ready to make architecture decisions — go back to L2 and surface the real criteria.

Example:
> "We are building a B2C consumer wellness app where perceived performance (LCP < 2s) and developer iteration speed are the top criteria. Non-negotiable: WCAG AA accessibility and GDPR compliance for EU users. Explicitly deprioritized for v1: operational complexity and horizontal scalability beyond 50k DAU."

**Step 2: Enumerate your decisions in topological order.**

List every decision domain in the dependency order described above. For each, write one sentence naming the chosen option and the primary reason. This forces you to check coherence: if a later decision conflicts with an earlier one, the conflict surfaces here.

Decision domains in order:
1. Org/team topology
2. System boundary (monolith, modular monolith, MFE)
3. Auth placement
4. Rendering strategy
5. Framework
6. State and data design
7. Styling approach
8. Design system (build/buy/extend)

**Step 3: For each decision, write a one-page ADR.**

An ADR (Architecture Decision Record, from L4) has five sections:
- **Context**: what situation forced this decision, including the criteria from Step 1
- **Options considered**: at least two, evaluated against criteria
- **Decision**: what was chosen and why, with explicit tradeoffs acknowledged
- **Dial position**: where on the cheap-and-fast / robust-and-durable spectrum, and why
- **Revisit trigger**: the specific condition that should reopen this decision

**Step 4: Audit for coherence.**

Read the full set of ADRs as a stack. For each pair of adjacent decisions (in topological order), verify:
- Does the later decision's option space respect the constraints set by the earlier decision?
- Do the dial positions form a coherent cluster, or are they scattered?
- Do the revisit triggers form a coherent monitoring set, or are some unmeasurable?

Fix any incoherence before presenting. An incoherent portfolio presented to an architecture review is worse than no portfolio — it signals that the architect does not understand their own system.

**Step 5: Identify the highest-risk assumption in the portfolio.**

Every portfolio rests on assumptions. The highest-risk assumption is the one that, if wrong, would force the most decisions to be revisited simultaneously. Name it explicitly in the dossier preamble. This is not a sign of weakness — it is a sign of intellectual honesty that builds trust with reviewers.

Example: "The highest-risk assumption in this portfolio is that our audience remains primarily returning users navigating from push notifications, not first-visit organic traffic. If organic search becomes a primary channel, the CSR rendering strategy and the framework choice both come up for re-evaluation simultaneously."

**Step 6: Write the defense narrative.**

A defense narrative is a two-to-five minute verbal walkthrough of the dossier for a skeptical architecture review. It has a specific structure:
1. Center of gravity (30 seconds): what are we optimizing for?
2. The most irreversible decisions and why (60-90 seconds): walk through the one-way doors in topological order
3. The highest-risk assumption (30 seconds): name it, name the trigger
4. An invitation for objections (30 seconds): "I expect the most pushback on X — here is why I made that choice, and here is what would have to be true for me to change it"

Never present a defense narrative as a list of features. Present it as a reasoned argument.

**Step 7: Publish and maintain.**

Commit the dossier to the repository alongside the code it describes. Add the revisit triggers to your team's observability dashboard or OKR tracking wherever relevant. Schedule a dossier review when any trigger fires. When a decision is changed, update the ADR rather than creating a new document — preserve the history.

---

## Produce the Artifact

Below is a complete worked example of an architecture decision dossier for a realistic product: **Clearline**, a B2C personal finance dashboard for freelancers. Annual revenue: $0 (seed stage). Team: 4 engineers, 1 designer. Constraints: GDPR, WCAG AA. Horizon: 18 months to Series A.

---

### Clearline Architecture Decision Dossier — v1.0

**Preamble — Center of Gravity**

Clearline is a B2C financial dashboard for freelancers where perceived performance and developer iteration speed are the top two criteria. Non-negotiable: GDPR compliance for EU users and WCAG AA accessibility. Explicitly deprioritized for v1: horizontal scalability beyond 20k DAU, multi-team operational independence, and advanced caching strategies. The highest-risk assumption is that freelancers primarily navigate to Clearline from a bookmarked link or email, not from organic search. If SEO becomes a top acquisition channel before Series A, the rendering strategy and framework choice both require re-evaluation.

---

**ADR-001: Team Topology**

- **Context**: 4 engineers, 1 designer, seed stage. Speed of feature delivery is top priority. No current plans for multiple product teams.
- **Options considered**: Single full-stack team (chosen) vs. Frontend/Backend split teams.
- **Decision**: Single full-stack team. A split would create coordination overhead that is fatal at this team size. Every engineer touches every layer.
- **Dial position**: 9/10 toward velocity. No handoff cost, no API contract negotiation, no cross-team sprint coordination.
- **Revisit trigger**: Reopen when the team exceeds 8 engineers, or when a distinct product surface (e.g., mobile app, embedded widget) requires independent deploy cadence.

---

**ADR-002: System Boundary**

- **Context**: Single team, seed stage, 20k DAU ceiling for v1, no distinct organizational boundary that would justify team-aligned ownership of separate services.
- **Options considered**: Modular monolith (chosen) vs. true monolith vs. micro-frontends.
- **Decision**: Modular monolith. A true monolith with no internal module boundaries creates technical debt that becomes expensive after 12 months. Micro-frontends are unjustifiable at this team size (see L9). A modular monolith gives module-level isolation within a single deploy, preserving future extraction options without paying MFE operational costs today.
- **Dial position**: 5/10 — balanced. The modular structure is the one concession to future durability; everything else in the boundary decision is velocity-dialed.
- **Revisit trigger**: Reopen when a distinct team (3+ engineers) owns a module end-to-end and their deploy cadence conflicts with the main repo's cadence more than twice per quarter.

---

**ADR-003: Auth Placement**

- **Context**: Single deploy, GDPR requirement, no third-party embedding. Auth must be GDPR-compliant (no cross-border data transfer without SCCs).
- **Options considered**: Auth in Next.js middleware + server-side session (chosen) vs. client-side JWT-only vs. third-party identity provider (Auth0 / Clerk).
- **Decision**: Third-party identity provider (Clerk), configured with EU data residency. Auth0 and Clerk both offer GDPR-compliant EU tenants. Building auth in-house at seed stage is an unacceptable distraction and a security risk. Clerk's cost ($0 to $25/month at this scale) is not a constraint.
- **Dial position**: 8/10 toward robustness on the auth decision specifically. Security and compliance are non-negotiable; cutting costs here is false economy.
- **Revisit trigger**: Reopen if Clerk's pricing becomes prohibitive (>$500/month) at scale, or if a compliance requirement emerges that Clerk cannot satisfy (e.g., FedRAMP for a government contract).

---

**ADR-004: Rendering Strategy**

- **Context**: Freelancer dashboard, authenticated-only content (no public pages except marketing site, which is out of scope). Users navigate from bookmarks/email. SEO is not a current acquisition channel. LCP < 2s is the performance target.
- **Options considered**: CSR (client-side rendering, chosen) vs. SSR (Next.js pages) vs. hybrid SSR/CSR.
- **Decision**: CSR via React SPA with code-splitting per route. The dashboard is fully authenticated — Google cannot index it regardless of rendering strategy. SSR adds server infra cost and latency on the data-fetch path without a corresponding benefit. With aggressive code splitting and a CDN-served JS bundle, LCP < 2s is achievable on median connections.
- **Dial position**: 8/10 toward velocity. No server rendering infrastructure, no hydration complexity, no streaming edge cases.
- **Revisit trigger**: Reopen when organic search enters the top-3 acquisition channels (track in analytics; set alert at 15% of new signups from organic). Also reopen if P75 LCP exceeds 2.5s after code-splitting optimization (track in Core Web Vitals dashboard).

---

**ADR-005: Framework**

- **Context**: CSR rendering strategy chosen. Full-stack team with React experience. 4 engineers. Hiring pipeline targets React engineers. 18-month horizon.
- **Options considered**: React + Vite (chosen) vs. Next.js (CSR mode) vs. Remix vs. SvelteKit.
- **Decision**: React + Vite. Next.js in CSR mode is React + Vite with extra configuration surface and a framework abstraction we are not using. Remix and SvelteKit have smaller hiring pools locally. Vite's dev server speed is a meaningful iteration velocity multiplier at this stage. React's ecosystem (Radix UI, TanStack Query, React Hook Form) directly satisfies adjacent decisions.
- **Dial position**: 7/10 toward velocity. React is not the most performant option, but it has the best ecosystem fit for the adjacent decisions and the lowest hiring friction.
- **Revisit trigger**: Reopen if bundle size on the critical render path exceeds 500 kB gzipped after optimization (indicating framework overhead is hurting LCP). Also reopen if the team grows to 10+ engineers and the hiring pool constraint becomes less binding.

---

**ADR-006: State and Data Design**

- **Context**: React + Vite. Financial dashboard with frequent polling of transaction data. Auth state lives in Clerk. Server state (transactions, accounts, categories) is the majority of state. UI state (modals, filters, pagination) is secondary.
- **Options considered**: TanStack Query for server state + Zustand for UI state (chosen) vs. Redux Toolkit vs. SWR + Context vs. full Zustand.
- **Decision**: TanStack Query handles all server state (fetching, caching, background refresh, optimistic updates). Zustand handles UI state that crosses component boundaries. Local `useState` for component-local state. Three-tier state model (L7): server state in TanStack Query, global UI state in Zustand, local state in components. Redux Toolkit is overengineered for this team size and domain.
- **Dial position**: 6/10 toward robustness. TanStack Query's cache invalidation is the one place where being deliberate pays dividends — stale financial data is a trust-breaking UX failure.
- **Revisit trigger**: Reopen if the number of Zustand stores exceeds 5 (indicates state sprawl that may need consolidation or rethinking). Also reopen if real-time updates (WebSocket) become a product requirement — TanStack Query's model changes meaningfully with push-based data.

---

**ADR-007: Styling Approach**

- **Context**: React + Vite. 1 designer. WCAG AA required. Design system to be decided in ADR-008. Team has strong Tailwind experience. No SSR (so no server-side CSS injection concerns).
- **Options considered**: Tailwind CSS utility-first (chosen) vs. CSS Modules vs. styled-components / Emotion.
- **Decision**: Tailwind CSS. Zero runtime overhead (no CSS-in-JS injection). Constraint-based design tokens via `tailwind.config.js` enforce consistency without a custom design token pipeline. CSS-in-JS is eliminated because it adds bundle size and runtime cost with no benefit in a CSR context. CSS Modules are viable but slower to write and harder to co-locate with component variants.
- **Dial position**: 7/10 toward velocity. Tailwind's constraint system provides enough guardrails that the speed gain does not come at the cost of visual consistency.
- **Revisit trigger**: Reopen if the project adopts SSR (runtime CSS injection order becomes a problem). Also reopen if the team grows to include engineers who strongly prefer a different model and productivity visibly suffers (subjective, so set a 6-month review if this concern is raised by 2+ engineers).

---

**ADR-008: Design System — Build vs. Buy vs. Extend**

- **Context**: 1 designer, 4 engineers, seed stage. WCAG AA required. Financial dashboard with a defined, constrained set of component types (tables, charts, forms, badges). Radix UI primitives are accessible by default.
- **Options considered**: Extend Radix UI primitives + Tailwind (chosen) vs. build from scratch vs. buy Shadcn/UI vs. buy a commercial system (MUI, Chakra).
- **Decision**: Shadcn/UI (which is itself Radix UI + Tailwind, copy-pasted into the project). Shadcn/UI gives us accessible primitives, full source ownership (no upstream breaking changes), and Tailwind-native styling. The "buy" framing is misleading — Shadcn/UI is not a dependency; it is a starter kit we own and can modify freely. MUI and Chakra bring in CSS-in-JS at runtime, conflicting with ADR-007. Building from scratch would cost 2-3 engineer-months of accessible component work we should not do at this stage.
- **Dial position**: 7/10 toward velocity. The Shadcn/UI baseline handles 80% of component needs. We own the remaining 20% (custom chart components, financial data tables) and build them against the same Radix/Tailwind primitives.
- **Revisit trigger**: Reopen if the Shadcn/UI component customization layer exceeds 3,000 lines of overrides (indicates we have diverged enough that the starter-kit value is gone). Also reopen if a distinct brand design language is required (e.g., post-acquisition white-labeling) that the current system cannot accommodate without a rewrite.

---

**Coherence Audit**

| Decision | Dial | Coupling to adjacent decisions |
|---|---|---|
| Team topology (velocity-9) | 9 | Enables modular monolith over MFE |
| System boundary (balanced-5) | 5 | Enables Next.js middleware auth; constrains MFE |
| Auth (robustness-8) | 8 | GDPR compliance; isolated from other decisions |
| Rendering (velocity-8) | 8 | Eliminates SSR framework need; enables Vite |
| Framework (velocity-7) | 7 | Constrains state library ecosystem; Tailwind compatible |
| State/data (robustness-6) | 6 | TanStack Query + Zustand; no Redux overhead |
| Styling (velocity-7) | 7 | Zero-runtime; SSR-incompatible (acceptable) |
| Design system (velocity-7) | 7 | Radix + Tailwind; consistent with styling |

**Dial distribution**: Auth outlier at 8 (justified by non-negotiable compliance). All others cluster 5–9 toward velocity. This is coherent for a seed-stage B2C product. The one-robustness outlier (auth) is defensible because it addresses a non-negotiable constraint, not a performance preference.

**Second-order tension**: ADR-007 (Tailwind, no SSR) is coupled to ADR-004 (CSR rendering). If ADR-004 is reopened due to organic search growth, ADR-007 must be reviewed simultaneously — Tailwind itself is fine with SSR, but the "no server-side CSS injection concerns" argument disappears and the CSS-in-JS alternatives become more competitive.

---

**Defense Narrative (spoken, 3 minutes)**

"Clearline is a financial dashboard for freelancers. Our two top criteria are perceived performance under 2-second LCP and developer iteration speed. Everything else is secondary except two non-negotiables: GDPR compliance and WCAG AA accessibility.

The most irreversible decision we made is system boundary. We chose a modular monolith over micro-frontends because we have four engineers and a single full-stack team. MFEs solve an organizational problem we do not yet have. The module boundaries we are drawing today preserve the option to extract services later without paying the MFE operational tax now.

From there, everything follows. Because our users are authenticated and navigate from bookmarks, SSR gives us no benefit. CSR lets us use React with Vite, which is the fastest dev experience and the deepest hiring pool for our team. CSR plus Tailwind plus Shadcn/UI is a coherent, zero-runtime, accessible stack that a 4-person team can maintain without a dedicated platform team.

The highest-risk assumption is that organic search stays below 15% of new signups. If it crosses that threshold, the rendering and framework decisions both come up for re-evaluation simultaneously — that is a real cost, and I want to name it rather than hide it.

I expect the most pushback on not using Next.js, since it is the dominant React framework. My position is that Next.js in CSR mode is React plus complexity we are not using. If we ever need SSR, the migration from Vite to Next.js is a two-week project, not a rewrite — we stay in React, and our component library is framework-agnostic. That reversibility is why I am comfortable with this choice now."

---

## Pitfalls

**Pitfall 1: Defending choices instead of positions.**

The failure mode in an architecture review is becoming attached to the specific choices rather than the reasoning behind them. A skeptical reviewer who challenges your framework choice should not encounter defensiveness — they should encounter the criteria and the tradeoffs. If you cannot say "here is what would have to be true for me to change this," you are defending a choice, not a position. Fix: write the revisit trigger *before* the review. It forces you to articulate the conditions of change.

**Pitfall 2: Scattered dial positions with no coherent story.**

A portfolio where rendering is dialed to maximum robustness and styling is dialed to maximum velocity and state design is dialed back to maximum robustness cannot be explained in one sentence. Reviewers sense the incoherence even when they cannot articulate it. Fix: after writing all ADRs, tabulate the dial positions and ask whether they cluster. If they scatter, ask which ones are wrong.

**Pitfall 3: Revisit triggers that cannot be measured.**

"Revisit when the codebase becomes hard to navigate" is not a trigger — it is a feeling. Feelings are not monitored by dashboards. Fix: every trigger must reference a specific, observable metric with a threshold. "When the average time to onboard a new engineer exceeds 3 weeks, measured by time-to-first-PR" is a trigger. "When the codebase gets too complex" is not.

**Pitfall 4: Writing ADRs after the fact as documentation, not decisions.**

ADRs written after the team has already committed to a choice are archaeology, not architecture. They tend to omit the options that were seriously considered and the arguments against the chosen option. Fix: the ADR is the decision-making artifact, written *during* the evaluation, not after. The options-considered section should contain options the team genuinely evaluated, not strawmen.

**Pitfall 5: Treating the dossier as a one-time artifact.**

The most common failure of decision dossiers is that they are written once, praised, and then ignored until a crisis forces a rewrite. Fix: the revisit triggers are not aspirational — they are observable conditions wired into monitoring. Nominate a specific person to own the dossier review when a trigger fires. Put the triggers in the same place the team monitors other operational concerns.

**Pitfall 6: Topology inversion — making high-coupling decisions last.**

Teams often pick a framework first because it is concrete and exciting, then discover that the rendering strategy the product actually needs is incompatible with the framework they have already committed to. Fix: enforce the topological ordering in Step 2. You must have clarity on org topology and system boundary before you make framework choices. If you do not have clarity, document the assumption explicitly and set a time-bound trigger to revisit.

**Pitfall 7: Assuming coherence without auditing.**

Each ADR can be individually reasonable while the portfolio is incoherent. The audit step (Step 4) is not optional. Fix: tabulate decisions and dial positions, then read adjacent pairs. The second-order tension in the Clearline example — that ADR-007 is coupled to ADR-004 — was found by this audit, not by writing each ADR alone.

---

## Terms Used

- **Architecture decision dossier**: A structured collection of ADRs covering every major decision domain for a product, maintained alongside the code and actively revisited when triggers fire.
- **Center of gravity**: The two or three criteria and constraints that most decisions reference, expressed as a brief preamble to the dossier. A coherent portfolio has one; an incoherent portfolio has none.
- **Topological decision order**: The sequence in which decisions should be made, ordered from most-constraining and least-reversible to least-constraining and most-reversible. Violating this order is the source of most "we have to rewrite" moments.
- **Dial coherence**: The property of a portfolio where the dial positions of individual decisions cluster around a shared center of gravity rather than scattering randomly across the velocity-to-robustness spectrum.
- **Second-order effect**: A consequence of a decision that does not appear in the decision's own evaluation but shows up in a downstream decision's option space or constraint set.
- **Revisit trigger**: A specific, measurable condition whose crossing means the assumptions underlying a past decision are no longer valid and the decision should be re-evaluated using current evidence.
- **Defense narrative**: A 2-5 minute structured verbal argument presenting the dossier to a skeptical architecture review, organized around the center of gravity, the most irreversible decisions, the highest-risk assumption, and an explicit invitation for objections.
- **Highest-risk assumption**: The single assumption that, if wrong, would force the most decisions to be revisited simultaneously. Named explicitly in the dossier preamble.
- **Portfolio incoherence**: The state where individually reasonable decisions conflict with each other when combined, producing a maintenance burden higher than either a fully-velocity or fully-robustness portfolio would.
- **Conway's Law** (from L9): Organizations produce systems that mirror their communication structures. Applies to the full portfolio, not only to system boundary decisions.

---

## Going Deeper

The architecture decision dossier is a living document. The skills that keep it alive are observability (monitoring the metrics behind your triggers), structured ADR tooling (adr-tools, Log4brains, or a simple `/docs/decisions/` directory), and the discipline to run the evaluation method again — fresh, without anchoring on the original choice — when a trigger fires.

For deeper reading:

- **"Fundamentals of Software Architecture" by Richards and Ford** (O'Reilly, 2020) — covers architectural thinking as a discipline, including fitness functions (their term for what this guide calls revisit triggers) and the concept of architecture as a set of decisions with explicit tradeoffs.
- **"Team Topologies" by Skelton and Pais** — the organizational grounding for Conway's Law and the team-topology-first principle. Read this before making any system boundary decision on a team larger than 6.
- **"A Philosophy of Software Design" by Ousterhout** — for the simplicity-and-depth framing that underlies the "minimum code that solves the problem" principle throughout this guide.
- **Architecture Decision Records (ADR) GitHub** — Michael Nygard's original ADR format and a collection of community templates: `https://github.com/joelparkerhenderson/architecture-decision-record`
- **"Staff Engineer" by Will Larson** — for the organizational context in which architecture decisions are actually made and defended at the staff level.

**Bridge**: This lesson is the capstone of the guide. There is no rung 11 — but the practice never ends. Every production incident is a trigger audit. Every quarterly planning cycle is a chance to check whether the center of gravity has shifted. Every new engineer who joins the team is a reader of the dossier, and their confusion is signal. Master architects do not stop at the dossier — they treat the architecture as a continuously-tended garden, not a monument built once and admired from a distance.

The guide began with a simple claim in L1: frontend work is a set of recurring, named decisions, and the expensive ones are worth separating from the cheap ones. Rung 10 is the proof that you have internalized that claim at every level of abstraction — in individual decisions, in the relationships between decisions, and in the organizational and temporal dynamics that make those decisions meaningful or irrelevant over time.
