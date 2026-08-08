# Choosing a Frontend Framework: React vs Vue vs Angular
## Concepts Ladder

Somewhere in the last few years the frontend framework question quietly changed shape and most of the internet did not notice. React, Vue, and Angular all arrived, by three different routes, at the same promise: the framework tracks what changed and you stop hand-optimising renders. React got there with **React Compiler 1.0**, a build-time tool that writes the memoization you used to write by hand. Angular got there with **stable signals and zoneless change detection**, now the default for new apps. Vue was already fine-grained through proxy reactivity and is now removing the last layer — the virtual DOM — via **Vapor Mode, which is feature-complete in the 3.6 release candidate, opt-in, and not yet shipped stable**.

The consequence is uncomfortable for anyone who enjoys the argument: raw render speed no longer decides. What decides is who you can hire, who enforces consistency when you have eight teams instead of one, how long a new engineer takes to become useful, what your ecosystem needs from the long tail, and — most often — what you already run in production.

This ladder teaches the choosing, not the frameworks. Depth lives elsewhere: [./lessons/L03-three-architectures-honestly.md](./lessons/L03-three-architectures-honestly.md) points you at the full ladders in [../react/_index.md](../react/_index.md), [../vue/_index.md](../vue/_index.md), and [../angular/_index.md](../angular/_index.md). The general decision *method* — criteria, reversibility, ADRs, dial positions — lives in [../frontend-architecture-tradeoffs/_index.md](../frontend-architecture-tradeoffs/_index.md), and the platform underneath all three in [../frontend-fundamentals/_index.md](../frontend-fundamentals/_index.md). Rate yourself first in [./rubric.md](./rubric.md).

---

## Rung 1 — [Beginner] The Convergence Reality: Why Performance Stopped Deciding

**Cluster: The 2026 baseline, stated accurately**

You cannot choose well from a mental picture that is three years stale, and almost everyone's is. This rung rebuilds the picture from verified ground: React 19.x with React Compiler 1.0 stable since October 2025; Angular 22 with signals stable since Q2 2025 and zoneless the default for new apps; Vue stable at 3.5.x with Vapor Mode sitting in the 3.6 release candidate as an opt-in second compilation strategy. Two of the three moved to signals. React deliberately did not — it kept immutable props, top-down re-render, and the virtual DOM, and moved the memoization work to build time instead. Same user-facing promise, two different mechanisms.

Then the harder point: why this kills the benchmark argument. The gap those benchmarks measured was mostly the gap between hand-optimised and unoptimised code, and all three have now automated it away. What is left is small next to the things that actually dominate a real page — network waterfalls, bundle size, hydration cost, server rendering strategy, images and fonts, third-party scripts. The whole industry even converged on the same build substrate in Vite, so dev-server and bundling speed no longer separate the ecosystems either. This rung also inoculates you against four claims you will hear repeated confidently and wrongly: that React added signals, that Vue 3.6 shipped, that Vapor is the default, and that Vue dropped the virtual DOM.

**Handle:** Write a one-page "state of the three in 2026" brief — the mechanism each framework uses for automatic update tracking, the exact stability status of each, and three reasons a synthetic benchmark result should not move a framework decision.

---

## Rung 2 — [Beginner] Reading the Real Constraints Before Naming a Framework

**Cluster: The constraint sheet, and the bad reasons it replaces**

Most framework decisions are made backwards: someone names a framework in the first five minutes and the rest of the meeting is a search for justifications. This rung inverts that by building the constraint sheet first — team size and shape, existing skills, hiring market, timeline hardness, platform surfaces, industry and compliance posture, expected lifespan of the codebase, and the code that already exists. The framework name is the *output*, and it should not be speakable until the sheet is filled in.

We start from the wrong reasoning because it teaches faster than the right reasoning does. "The team likes it" — likes it based on what, and what happens when half the team leaves? "It's the fastest" — see rung 1. "It's what I used at my last company" — was that company shaped like this one? "It has the most stars" — stars measure enthusiasm, not fit. Each of these is dismantled the same way: ask what would have to be true for that reason to be *decisive*, and check whether it is. The rung closes on the concept of the **binding constraint** — the single input that, if changed, changes the answer — because naming it turns a sprawling argument into one testable question.

**Handle:** Fill in a full constraint sheet for one real or realistic project without naming any framework, then identify the binding constraint and write the one sentence that would flip the decision.

---

## Rung 3 — [Novice] The Three Architectures, Compared Honestly

**Cluster: Strongest honest case for each, in its own terms**

You cannot choose between three things you can only describe as caricatures. This rung builds an accurate mental model of each and makes each one's *best* argument, including the two you would not personally pick. React is a rendering library plus an ecosystem you assemble: immutable props, top-down re-render, hooks, and now a compiler that removes the memoization chore — maximum degrees of freedom, maximum decisions. Vue is single-file components with proxy-based reactivity that never needed a signals migration, `<script setup>` as the default authoring form with Options API still fully supported and not deprecated, and official-but-optional pieces in vue-router and Pinia (which superseded the retired Vuex). Angular is a framework rather than a library: hierarchical DI with `inject()`, first-party router, forms, and HTTP, standalone components as the default, `@if`/`@for`/`@switch`/`@defer` block control flow, Signal Forms, and a CLI whose `ng update` migrations are a genuine differentiator nobody else matches.

The exercise that makes it stick is writing the same small component — a filtered list with a derived count and an async load — in all three, then reading each version for what it reveals about the model rather than for which one has fewer characters. Terseness is not a criterion. What the code tells you about how a hundred engineers will write it in three years is.

**Handle:** Implement one equivalent component in all three frameworks using current 2026 idioms, and write a paragraph per framework making its strongest honest case in the voice of someone who genuinely prefers it.

---

## Rung 4 — [Novice] Hiring Pool as an Architecture Decision

**Cluster: The labour market as a hard technical input**

The framework you pick determines who can work on your codebase for the next five years, which makes it a staffing decision at least as much as a technical one. This rung establishes the ordering you can state safely — React leads by a wide margin in both usage and posting volume, Vue is second by developer usage, Angular is third by usage but concentrates heavily in enterprise — and the discipline of never inventing a number to support it. The salary spread between the three is narrow; seniority, industry, and location dominate it. Angular's pattern is fairly summarised as fewer postings, well-paying postings, longer tenure, clustered in regulated and enterprise settings; React's as the default for startups, agencies, and consumer product; Vue's as strong in SMBs, agencies, the Laravel ecosystem, and notably stronger outside the US. These are directional industry patterns from consistent secondary consensus, not measured facts, and you should present them that way.

The subtlety is that "bigger pool" is not automatically better. A large pool means fast hiring, easy contractor top-ups, and more churn; a smaller specialised pool means slower hiring, longer tenure, deeper average experience, and a real bus-factor exposure. And the pool that matters is *yours* — your city, your band, your outsourcing partner, your remote radius — not the global aggregate. The hiring argument flips when the team you have is already deep in one framework and is not growing much: then retraining cost, not recruiting cost, is the number on the board.

**Handle:** Write a hiring analysis for a specific org — market, band, growth plan, contractor strategy — that reaches a framework-relevant conclusion using only ordinal and relative claims, and names the condition under which the hiring argument stops being decisive.

---

## Rung 5 — [Intermediate] Degrees of Freedom: Governance and Consistency at Team Scale

**Cluster: Who enforces consistency, and what that costs**

This is the axis that decides more real projects than any other, and the one benchmark culture trained people to ignore. Angular makes most of the decisions for you and ships automated migrations to keep everyone on the same version of those decisions. React makes almost none — routing, state, data fetching, forms, styling, and testing are all yours to choose, and yours to re-choose every time a new team spins up. Vue sits deliberately in between with official-but-optional defaults.

The critical insight is that this axis **inverts with scale**. At three engineers, freedom is speed: you pick what you know and ship. At sixty engineers across eight squads, freedom becomes an internal standards programme that somebody has to staff — a platform team, a starter template, lint rules, a component library, upgrade campaigns, and the ongoing archaeology of why squad four does data fetching differently from squad one. That work is real headcount whether or not anyone budgets for it, and Angular's opinionation is best understood as buying it pre-built. The honest counter-argument is equally strong: for teams below the crossover, that same opinionation is a tax on flexibility you were never going to abuse. This rung teaches you to locate the crossover for a specific org rather than to have a view about it in general.

**Handle:** Price the governance work for a named org at its current size and at 3x — the artifacts, the owners, the recurring cost — and state where the opinionation crossover sits for it and why.

---

## Rung 6 — [Intermediate] Ramp-Up, the Learning Curve, and Time to Productive

**Cluster: Floor versus ceiling, converted into calendar time**

"Easy to learn" is a useless phrase because it collapses two different quantities. The **floor** is how quickly a new hire ships a real PR. The **ceiling** is how long until they stop writing subtly wrong code that passes review. The three frameworks rank differently on these, and knowing which one your situation cares about is the whole skill.

Angular front-loads: dependency injection, the CLI and project structure, the signals-versus-RxJS judgement, and a large blessed API surface make the first weeks heavy — and then the ongoing cost is unusually flat, because every file in every repo looks the same and `ng update` carries you across majors. React inverts it: the entry is genuinely easy, and the long tail is where the cost hides — ecosystem decisions with no default answer, the server/client boundary in an RSC app, and the residual re-render intuitions the compiler removes the *work* of but not entirely the *reasoning* about. Vue has the gentlest entry of the three, with one real fork in the road when a codebase mixes Options API and Composition API code and a newcomer must learn both. This rung converts all that into money and weeks against a concrete hiring plan, and covers the levers that flatten any of the curves: a starter template, a written idiom guide, pairing, an internal component library, and the willingness to say no to a second way of doing something.

**Handle:** Build a ramp-up model for a specific hiring plan — floor and ceiling estimates per framework with stated assumptions — and list the three interventions that would most shorten the curve you actually chose.

---

## Rung 7 — [Advanced] Ecosystem, Meta-Frameworks, and the Long Tail

**Cluster: The choice above and below the framework**

In practice you rarely adopt a framework; you adopt a meta-framework and an ecosystem, and those often matter more than the core library. On the React side, Next.js 16 is the dominant and most opinionated RSC host, React Router 8 carries the Remix lineage, and TanStack Start/Router and Astro hold the less-opinionated and islands positions — meaning "we chose React" still leaves the largest decision unmade. Vue's answer is Nuxt 4: one obvious full-stack choice with hybrid rendering, file routing, and the Nitro server. Angular ships its own SSR with hydration as part of the batteries-included package. Notice how the degrees-of-freedom axis from rung 5 reappears one level up.

React Server Components need an honest read, because they are the most over- and under-sold thing in the field. They are production-real and no longer experimental, most mature in Next.js, with converged ecosystem patterns — and teams still report boundary coupling, architectural constraints, and smaller wins than expected. "Mature enough to ship, still has sharp edges" is the defensible line. Below the framework sits the long tail that quietly decides projects: component libraries, data grids, charting, complex forms, i18n, auth SDKs, testing tooling, and whether your CMS, payments, and analytics vendors ship a first-class SDK for your choice. Vite being the shared substrate across all three ecosystems means tooling speed is off the table as a differentiator. And there is exactly one genuinely framework-locked capability worth weighing: React Native for shared mobile code — decisive when the mobile app is real and the sharing is real, a mirage when the "shared" code turns out to be a handful of types and a fetch wrapper.

**Handle:** Produce an ecosystem fit matrix for one concrete product: meta-framework choice with rationale, the six long-tail dependencies it actually needs and their maturity per framework, and an explicit verdict on whether mobile code-sharing is decisive here.

---

## Rung 8 — [Advanced] Migration and the Codebase You Already Have

**Cluster: The incumbent's advantage, priced honestly**

Most framework decisions are not greenfield, and in a brownfield decision the incumbent starts with an enormous and legitimate advantage that engineers systematically undercount because migration work is more interesting than product work. This rung prices the move properly: engineer-months diverted from the roadmap, the feature slowdown while two stacks coexist, retraining, a duplicated design system, the integration seam that must be maintained for the entire transition, and the counterfactual value of the features you did not ship. Against that you weigh a benefit that is usually softer than advocates claim.

Then the realistic paths, in ascending cost: modernise in place, route-level strangler with two apps behind one router or reverse proxy, a shared web-component or design-token layer at the seam, micro-frontends only where the org already has the team topology that justifies them, and the full rewrite that is occasionally correct and usually not. Modernise-in-place deserves its own emphasis because it is the answer more often than anyone expects — an aging Angular app moving to standalone components, new control flow, signals, and zoneless is a different product from AngularJS-era Angular; a React app adopting the compiler and the current lint presets sheds most of its memoization noise; a Vue 2-era codebase moving to Composition API and Pinia is not the same rewrite as moving to another framework. The conditions that genuinely justify leaving are narrow and nameable: an unsupported stack with no upgrade path, an unhirable one, a platform requirement the current stack cannot serve, or an acquisition mandating consolidation.

**Handle:** Write a migration analysis for an existing codebase with three costed options — stay and modernise, incremental strangler, full rewrite — including the diverted engineer-months, the seam design, and the specific trigger that would justify the most expensive option.

---

## Rung 9 — [Expert] The Bakeoff, the Decision Record, and Defending It

**Cluster: From judgement to artifact to surviving the room**

A decision nobody wrote down is a decision that gets re-litigated every quarter, usually by whoever joined most recently. This rung turns judgement into an artifact and then teaches you to defend it. The evidence step is a time-boxed bakeoff scoped to the actual open question: the same non-trivial vertical slice — real auth, a data grid, a form with server-side validation, one genuinely hard interaction — built in the two finalists, judged against criteria written and weighted *before* anyone saw the code. A bakeoff that rebuilds a todo list answers nothing; a bakeoff whose criteria are written afterwards ratifies the prejudice you started with.

The decision record follows the familiar shape — context, constraints and weights, options considered including "keep what we have" and "do nothing", the choice, the consequences accepted, and a named revisit trigger — with one addition this domain demands: an explicit statement of the condition under which the recommendation flips. Then the defence. You state the strongest case for the rejected option better than its advocate can. You name exactly what you are giving up. You say what evidence would change your mind, in advance. And you handle the political failure modes on their own terms: the resume-driven advocate, the executive who read one article on the plane, the principal engineer relitigating a decision from a previous job, and the quietly non-adopting team whose disagreement never reaches the meeting.

**Handle:** Run a scoped bakeoff and produce the full decision record for a real decision — pre-registered weighted criteria, the vertical slice built in two finalists, the choice with consequences accepted, the revisit trigger, and a written steelman of the option you rejected.

---

## Rung 10 — [Master] Staff-Level Judgement: When the Framework Is Not the Question

**Cluster: Reading the decision behind the decision**

At the top of this ladder the most valuable move is often refusing to answer the question as asked. A surprising share of framework debates are proxies for something else: a team that cannot agree on standards and hopes an opinionated framework will settle it for them; an org unwilling to staff a platform function; a rewrite people want because morale is low and greenfield feels good; a hiring problem misdiagnosed as a technology problem; two teams that actually have an ownership dispute. Answering the stated question in those cases produces a decision that is technically defensible and organisationally useless. Naming the real one is the staff-level contribution.

The rest is composure under uncertainty. Choosing per-product rather than mandating one stack for tidiness, while being explicit about what divergence costs in shared tooling, shared hiring, and mobility between teams. Deciding *fast* when the gap between options is smaller than the cost of deliberating — which, given rung 1, is more often than people admit. Writing the flip conditions down so the next person inherits your reasoning and not just your conclusion. Reopening a decision without ego when a trigger fires, and closing one without drama when someone reopens it without cause. The durable risk in a 2026 frontend stack is not picking the wrong framework — all three are excellent, all three will still be maintained, and all three can build almost anything you need. The risk is building an organisation that cannot change its mind.

**Handle:** Take a live framework debate, diagnose whether the stated question is the real one, and produce either the decision dossier with flip conditions or a written redirect to the actual underlying decision — then defend that redirect to the person who asked the original question.
