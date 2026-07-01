# What Counts as an Architecture Decision

> **The map before the territory**: learn to name the recurring frontend decisions and separate the ones that are expensive to undo from the ones that are cheap — because that separation determines how much rigor each decision deserves.

**Tier:** Beginner  ·  **Lesson handle:** A one-page inventory of the live frontend decisions in an existing app, each tagged as architecture-level vs implementation-level with a one-line reason.

---

## Intuition

Imagine you are renovating a house. Some decisions are load-bearing: which walls to remove, where to run the new electrical panel, whether to move the staircase. Get those wrong and you are not patching drywall — you are pouring a new foundation. Other decisions are finishing work: paint color, cabinet hardware, light fixtures. Wrong calls there cost an afternoon and a trip to the hardware store.

Frontend engineering has exactly this split, and most developers spend years not making it explicitly. They treat every decision with the same level of care — or more commonly, the same lack of care — because everything looks like code. The wall-load question and the paint-color question both arrive as a GitHub issue or a Slack thread, and they get the same ten-minute treatment.

The cost of that conflation is asymmetric. Swapping a paint color is a Saturday. Moving a load-bearing wall is three weeks, a structural engineer, and a permit. In frontend terms: renaming a CSS class is a grep-and-replace. Migrating your entire client-side state to a server-side rendering model is a multi-month rewrite that touches every route, every data fetch, every test, and every deployment pipeline.

The first skill of a staff-level frontend engineer is not knowing which option is better. It is knowing, *before picking*, which category of decision you are making — so you calibrate the effort spent deciding, the documentation you leave behind, and the care you take when executing.

This lesson gives you the map. Every subsequent lesson in this guide navigates a specific territory on that map. You cannot use the later lessons well if you are not sure whether the decision you are facing is on the map at all, or whether it belongs to the cheaper finishing-work category that you can simply ship and revisit.

---

## What's Actually Happening

### The decision surface

A frontend application is not a monolith of custom logic. It is a set of recurring, nameable **decision domains** — categories of choices that every non-trivial frontend must make, where each domain has a small vocabulary of competing options and a set of tradeoffs between them.

The core decision domains are:

| Domain | The recurring question | Representative options |
|---|---|---|
| **Rendering and delivery** | When and where does HTML become interactive content? | CSR, SSR, SSG, ISR, streaming SSR, partial hydration |
| **Framework** | What component model and reactivity system governs the UI? | React, Vue, Svelte, Solid, Qwik, vanilla JS, HTMX |
| **State management** | Where does mutable application state live and how does it flow? | Local component state, lifted state, context, external store (Redux/Zustand/Jotai), server state (React Query/SWR/tRPC) |
| **Data fetching** | How does the client negotiate with the server for data? | REST, GraphQL, tRPC, server actions, BFF pattern |
| **Styling and design system** | How do visual tokens become UI? | Global CSS, CSS Modules, utility-first (Tailwind), CSS-in-JS (runtime or zero-runtime), design token layer, third-party component library |
| **Build tooling and bundling** | How does source code become something a browser can run? | Webpack, Vite, esbuild, Turbopack, Parcel; monorepo tooling (Nx, Turborepo) |
| **Auth placement** | Who owns identity verification and session management? | BFF/edge auth, client-handled tokens, server-only sessions, third-party auth provider surfaced where |
| **Module and repo topology** | How is code divided into deployable and shareable units? | Single-repo SPA, monorepo, micro-frontends, package extraction |

This list is not exhaustive, but it covers the decisions that staff engineers are most often asked to make or review, and the ones most likely to create multi-month pain if chosen carelessly.

### Architecture-level vs implementation-level

Within each domain, some choices are **architecture-level** and others are **implementation-level**. The distinction rests on two axes:

**Reversibility** — how much work does it take to change this decision later? A decision is architecture-level if reversing it requires touching many files across many layers, retraining team members, replacing infrastructure, or negotiating new third-party contracts. An implementation-level decision is reversible by one engineer in one afternoon without touching anything outside a bounded module.

**Blast radius** — if this decision turns out to be wrong, how much of the system does the wrongness contaminate? An architecture-level decision with a wide blast radius means a bad call propagates into the component library, the test suite, the CI pipeline, the deployment topology, and the onboarding docs. An implementation-level decision with a narrow blast radius means the wrongness is contained: one file, one feature, one service.

Here is how that plays out concretely in the styling domain:

- **Architecture-level**: choosing CSS-in-JS (runtime) as your styling system. This choice couples your bundle size to your component tree, constrains your SSR strategy (runtime CSS-in-JS needs the style extraction pipeline plumbed into the server renderer), shapes your design token architecture, and makes it very difficult to migrate later without rewriting every styled component. That is wide blast radius and low reversibility.
- **Implementation-level**: choosing whether the `<Button>` component's hover state uses `opacity: 0.8` or `opacity: 0.9`. Both are within the styling system you already chose. Changing it is a one-line diff. That is narrow blast radius and high reversibility.

The same axis applies in every domain. Choosing React is architecture-level. Choosing whether to use `useCallback` in a particular component is implementation-level. Choosing GraphQL with a client-side normalized cache is architecture-level. Choosing whether a particular query uses `cache-first` or `network-only` fetch policy is implementation-level (usually).

### Second-order effects

What makes architecture decisions genuinely hard — and worth naming explicitly — is that they produce **second-order effects**: consequences that do not appear immediately but propagate through adjacent decisions over time.

Choosing React Server Components as your rendering strategy does not just affect how HTML is delivered. It constrains your state management options (no client-side stores in server components), changes your mental model for data fetching (every async in a server component becomes a sequential waterfall unless you use `Promise.all` deliberately), alters how you structure your component tree, and pushes you toward a build toolchain that supports React's transform pipeline. Each of those cascades further. The second-order effects are often more consequential than the first-order outcome.

Naming architecture decisions explicitly — and tagging them in a decision record — creates the forcing function to think through at least one level of second-order effect before committing. That is the purpose of the inventory artifact at the end of this lesson.

### Vocabulary of tradeoffs

Before you can evaluate an architecture decision, you need four precise terms. Imprecise vocabulary leads to vague comparisons. Vague comparisons lead to picking the familiar option.

**Cost** — the resources (time, money, cognitive load, team velocity) consumed by making and living with a decision, including the switching cost if the decision turns out wrong. Cost has two components: the upfront implementation cost and the ongoing maintenance cost.

**Constraint** — a hard boundary that a decision must stay inside. Constraints are non-negotiable. "We cannot ship JavaScript larger than 150 KB to the initial page load because our primary users are on 3G connections in Southeast Asia" is a constraint. "We prefer TypeScript" is not a constraint — it is a preference. Distinguishing them matters because violating a constraint is not a tradeoff, it is a failure mode.

**Criterion** — a variable that a decision should optimize for, with a direction (more or less) and ideally a threshold. "Time to First Byte under 200 ms" is a criterion. "Developer experience" is not a criterion until it is made measurable: "a new engineer can ship a feature end-to-end in their first week." Criteria are what you weigh when comparing options.

**Second-order effect** — a consequence of a decision that does not appear in the immediate outcome but emerges through the interaction of the decision with adjacent systems over time. Second-order effects are the main reason architecture decisions are hard to reverse: by the time the second-order effect becomes visible, ten other decisions have been made that depend on it.

---

## The Workflow (copy this)

This is the procedure for tagging any decision you encounter in the wild as architecture-level or implementation-level. Run it whenever you face a non-trivial technical choice. It takes five to ten minutes.

**Step 1: Name the decision domain.**
Which of the core domains does this choice belong to? (Rendering, framework, state, data-fetching, styling, build, auth, topology.) If it does not fit any of them cleanly, note that — it may be a cross-cutting concern or a new domain worth naming.

**Step 2: State the choice explicitly.**
Write down the two or more options you are actually comparing. "Should we use CSS Modules or Tailwind?" not "how should we handle styling?" Vague questions produce vague answers. The choice needs to be specific enough that you can imagine having made each option and living with the consequences.

**Step 3: Estimate reversibility.**
Ask: "If we pick option A today and realize in six months it was wrong, what does the migration to option B look like?" Count the files, the layers, the coordination required, the external dependencies that would need to change. If the migration is bounded — one module, one team, one sprint — it is probably implementation-level. If it fans out across the codebase — routing, components, tests, CI, deployment — it is architecture-level.

**Step 4: Estimate blast radius.**
Ask: "If this decision turns out to be wrong, which parts of the system does the wrongness touch?" Draw a rough system map and circle what gets contaminated. If the circle is small and self-contained, it is probably implementation-level. If the circle covers multiple teams, the design system, the server infrastructure, and the onboarding docs, it is architecture-level.

**Step 5: Tag the decision.**
Use one of three tags:
- **[A]** — Architecture-level. Low reversibility and/or wide blast radius. Deserves explicit criteria, comparison of options, and a written decision record.
- **[I]** — Implementation-level. High reversibility and narrow blast radius. Ship the reasonable choice, document it in a code comment if the reasoning is non-obvious, move on.
- **[B]** — Borderline. The decision has characteristics of both. Treat it as [A] but timebox the evaluation to one hour rather than a full decision-making session.

**Step 6: Name one second-order effect.**
For every decision tagged [A] or [B], name one consequence that will not appear immediately but will emerge later through interaction with an adjacent system. You do not need to resolve it now — just name it. This habit builds the muscle for the deeper evaluation work in later lessons.

---

## Produce the Artifact

The proof artifact for this rung is a **one-page frontend decision inventory** for a real app you have access to — ideally an app you work on, but a public open-source project works if not.

Here is the template. Fill in one row per decision domain. You will have at least eight rows (one per domain), and may have more if your app has made multiple distinct choices within a domain (for example, a mix of SSR and SSG for different route types).

```
App: [name and one-sentence description]
Produced by: [your name]
Date: [today]

| Domain            | The choice made            | Tag | One-line reason for tag                                      | One second-order effect (A/B only)                     |
|-------------------|----------------------------|-----|--------------------------------------------------------------|--------------------------------------------------------|
| Rendering         |                            |     |                                                              |                                                        |
| Framework         |                            |     |                                                              |                                                        |
| State management  |                            |     |                                                              |                                                        |
| Data fetching     |                            |     |                                                              |                                                        |
| Styling           |                            |     |                                                              |                                                        |
| Build tooling     |                            |     |                                                              |                                                        |
| Auth placement    |                            |     |                                                              |                                                        |
| Module topology   |                            |     |                                                              |                                                        |
| [other]           |                            |     |                                                              |                                                        |
```

### Worked example

Here is a filled example for a hypothetical e-commerce storefront built on Next.js 14 with the App Router.

```
App: Storefront — a Next.js 14 e-commerce frontend for a mid-size B2C retailer.
Produced by: Alex
Date: 2026-06-13

| Domain            | The choice made                                  | Tag | One-line reason for tag                                                                 | One second-order effect                                                                  |
|-------------------|--------------------------------------------------|-----|-----------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Rendering         | RSC + SSR for PDPs, SSG for category pages       | [A] | Changing rendering strategy requires rearchitecting every route and data-fetch pattern  | RSC prevents client-side state in the same component tree; forces state to edge or leaf   |
| Framework         | React 18 + Next.js 14 App Router                 | [A] | Migration to any other framework is a full rewrite; no escape hatch                    | App Router is still maturing; bets on React's concurrent features being stable long-term  |
| State management  | Zustand for cart; React Query for server state   | [A] | Replacing either store touches every component that subscribes; test suite follows suit | Two separate mental models for state increases onboarding time for new engineers         |
| Data fetching     | REST (internal BFF) + React Query on the client  | [A] | Migrating to GraphQL requires a new schema, client, and query rewrites across all pages | BFF becomes a bottleneck and single point of failure; needs its own scaling strategy      |
| Styling           | Tailwind CSS utility classes                     | [A] | Migrating styling system means rewriting every component's className attributes         | Tailwind's JIT purge depends on static analysis; dynamic class names need safelist config |
| Build tooling     | Turbopack (via Next.js) + pnpm workspaces        | [B] | Turbopack is Next.js-coupled; switching means reconfiguring CI but is scoped to infra   | pnpm workspace hoisting can cause subtle version conflicts in transitive deps             |
| Auth placement    | NextAuth.js session cookies, validated on server | [A] | Auth placement change requires rethinking every protected route and API handler         | Cookie-based auth complicates CORS strategy if a mobile native app is added later        |
| Module topology   | Single Next.js repo, no micro-frontends          | [I] | Easily extractable into micro-frontends later; current team size makes monolith correct | N/A (tagged [I])                                                                         |
```

Notice a few things about this example:

- Most decisions in a live app are tagged [A]. That is expected. Frontend apps make a lot of load-bearing choices early, often without realizing they are load-bearing.
- The one [I] tag (module topology) is [I] specifically because of the team's current size. If the team grew to four independent squads shipping separate features, this would flip to [A] overnight. Context matters.
- The "one second-order effect" column is often where the most useful insight lives. The observation that RSC prevents client-side state in the same component tree is the kind of thing that bites teams six months in. Writing it down during the inventory is the first step to anticipating and designing for it.

When you fill out your own inventory, do not try to be exhaustive or perfect on a first pass. The goal is to build the habit of seeing the decision surface explicitly. A complete inventory with some uncertain tags is better than a perfect one that never gets written.

---

## Pitfalls

### Pitfall 1: Treating every decision as architecture-level

Some engineers, after learning about blast radius and reversibility, swing to over-tagging. Everything becomes [A]. The result is paralysis: every small choice triggers a full evaluation session, design docs, and stakeholder reviews. That is not the goal.

**The fix:** Apply the reversibility test rigorously. Ask the six-month migration question. If you can describe the reversal in two sentences and it takes one afternoon, it is [I]. Ship it.

### Pitfall 2: Treating every decision as implementation-level

The opposite failure is more common, especially in teams without senior guidance. Engineers who have not been burned by a bad architecture call tend to treat everything as a detail. "We'll change it if we need to." The result is a codebase where load-bearing walls are distributed randomly, and every refactor turns into a three-month project.

**The fix:** Whenever you hear yourself or a teammate say "we can always change this later," ask the migration question explicitly. How many files? How many layers? What else would have to change? Name the blast radius out loud.

### Pitfall 3: Naming the domain but not the specific choice

"We made a state management decision" is not useful. It tells you nothing about what was decided, why, or what it forecloses. Domain names are categories, not decisions.

**The fix:** Always complete the sentence: "We chose [specific option] in [domain] because [criterion]." The "because" is load-bearing — it is what distinguishes a decision from a default.

### Pitfall 4: Confusing constraints with preferences

Teams routinely treat preferences as constraints, which makes options appear non-negotiable when they actually are. "We have to use React because everyone knows it" is a preference masquerading as a constraint. It forecloses the evaluation before it starts.

**The fix:** For every constraint in your inventory, ask: "What happens if we violate this?" If the answer is "someone would be unhappy" or "it would be harder to hire," that is a preference or a cost, not a constraint. True constraints have concrete failure modes: "we violate our SLA," "we fail the security audit," "we cannot ship to the App Store."

### Pitfall 5: Skipping the second-order effect column

The second-order effect column is the one most teams skip, and the one with the highest return on the five seconds it takes to fill in. The second-order effects are precisely what turns a reasonable architecture choice into a regretted one three years later.

**The fix:** For every [A] and [B] tag, spend sixty seconds asking: "What else does this touch? What decision will we make next that this choice will constrain?" Write it down even if it is uncertain. Uncertainty is fine. Silence is not.

### Pitfall 6: Producing the inventory once and treating it as final

An inventory is not a snapshot of eternal truth. It is a snapshot of the choices made and their context at a point in time. Team size changes. Traffic patterns change. New framework versions change the reversibility calculus. An inventory that is never revisited goes stale and misleads.

**The fix:** Treat the inventory as a living document. Put a review date on it — quarterly is usually right for a growing team. Tag decisions that are approaching their review threshold (for example, "Revisit if team grows past 10 engineers").

---

## Terms Used

- **Architecture decision** — a technical choice that is expensive to reverse, has a wide blast radius if wrong, and constrains other decisions made after it.

- **Implementation decision** — a technical choice that is cheap to reverse, has a narrow blast radius, and can be changed without touching adjacent systems.

- **Decision domain** — a recurring category of frontend choices (rendering, framework, state, data-fetching, styling, build, auth, topology) that every non-trivial application must address.

- **Reversibility** — the effort required to undo a decision after it has been made and lived with. Architecture decisions are low-reversibility; implementation decisions are high-reversibility.

- **Blast radius** — the scope of contamination if a decision turns out to be wrong. Architecture decisions have wide blast radius; implementation decisions have narrow blast radius.

- **Cost** — the resources (time, money, cognitive load, team velocity) consumed by making and living with a decision, including upfront implementation cost and ongoing maintenance cost.

- **Constraint** — a hard boundary that a decision must stay inside, with a concrete failure mode if violated. Distinguished from a preference, which is negotiable.

- **Criterion** — a variable that a decision should optimize for, ideally with a direction and a measurable threshold. Criteria are what you weigh when comparing options against each other.

- **Second-order effect** — a consequence of a decision that does not appear immediately but emerges over time through interaction with adjacent systems. The main reason architecture decisions are hard to reverse.

- **Decision inventory** — a structured list of the architecture and implementation decisions active in a codebase, each tagged with its level, reason, and second-order effects.

---

## Going Deeper

### On reversibility as a decision-making framework

Jeff Bezos's "two-way door / one-way door" distinction is the most cited framing of this idea in product development. The core insight — that irreversible decisions deserve more process than reversible ones — applies directly to frontend architecture. See his 2015 Amazon shareholder letter for the original framing (it is short and worth reading directly).

### On second-order thinking

Howard Marks's memo "Now It's All Bad" (Oaktree Capital, 2020) is the clearest articulation of second-order thinking in an investment context, but the framework transfers directly to engineering. The question is always: "And then what?" Engineering decisions that look locally correct often look regrettable when you ask that question twice.

### To practice the inventory

Take any open-source Next.js or Remix starter (the official templates on GitHub are good) and run the inventory procedure against it. Starter templates are particularly instructive because their default choices are often made for the average case, which may not match your actual constraints. Every place where the starter's default is wrong for your context is a place where an architecture decision deserves explicit revisiting.

### Bridge to the next rung

You can now see the decision surface and tag choices by level. The next problem is: once you know you are facing an architecture decision, what do you optimize for? Lesson 2 — *Surfacing the Real Criteria and Constraints* — takes the inventory you just built and shows you how to extract explicit, weighted, measurable criteria from the messy human context that surrounds every real architecture brief. Most bad architecture choices come not from picking the wrong option but from optimizing for an unstated or wrong criterion; Lesson 2 is the antidote.
