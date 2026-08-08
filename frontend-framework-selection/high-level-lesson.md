# Choosing a Frontend Framework: React vs Vue vs Angular

This is a ten-level mini-course in *choosing*, not in *coding*. It does not teach you React, Vue, or Angular — full ladders for each already exist elsewhere, and this file cross-links them rather than repeating them. What it teaches is the harder and rarer skill: reading a real organization's constraints, running an honest comparison across three excellent options, and producing a decision you could defend to a skeptical room. By the end you will be able to state, accurately, why raw performance stopped deciding frontend framework choices by 2026, read a team's real constraints before naming a framework, compare the three architectures without tribalism, treat hiring pool as a technical input, price governance and consistency at team scale, convert "easy to learn" into calendar time, weigh the ecosystem and meta-framework layer above the core library, cost a migration honestly, run a scoped bakeoff and write a decision record, and — at the top — recognize when the framework isn't actually the question being asked.

**How to use this lesson:** Read it top to bottom once, then use it as a reference to quiz yourself — for each level, can you explain the concept cluster and reproduce its "Handle" artifact without notes? Ask me to go deeper on any level, drill you with questions, or walk a concrete scenario through the whole ladder.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | State the 2026 baseline accurately: what each framework did to get automatic update tracking, and why that kills the benchmark argument. |
| 2 | Beginner | Build the constraint sheet before naming a framework; recognize and dismantle the bad reasons people reach for first. |
| 3 | Novice | Compare the three architectures honestly, making each one's strongest case in its own terms. |
| 4 | Novice | Treat hiring pool as a hard technical input, using only claims you can actually defend. |
| 5 | Intermediate | Price governance and consistency at team scale, and find the crossover where freedom stops being free. |
| 6 | Intermediate | Convert "easy to learn" into floor (time to first PR) and ceiling (time to stop writing subtly wrong code). |
| 7 | Advanced | Weigh the meta-framework and ecosystem layer, which usually matters more than the core library. |
| 8 | Advanced | Cost a migration honestly against the incumbent's underrated advantage, and pick the cheapest path that actually works. |
| 9 | Expert | Run a time-boxed bakeoff with pre-registered criteria and write a decision record that survives being reopened. |
| 10 | Master | Recognize when "which framework" is a proxy for a different, unstated question — and answer that one instead. |

---

## Level 1 · [Beginner] The Convergence Reality: Why Performance Stopped Deciding

**Concept cluster:** automatic update tracking as the shared destination; three different mechanisms (compiler vs. signals vs. proxy-plus-Vapor); what benchmarks used to measure versus what they measure now; the four false claims to inoculate against.

**Teaching:** For most of the last decade, "which frontend framework is fastest" was a real, answerable, decision-relevant question. By 2026 it stopped being any of those three things, and most people arguing about it don't know the argument ended. Here is the accurate state of the world, and it matters that you hold the *exact* mechanism each framework used, because getting this wrong is the single most common way people embarrass themselves in a framework discussion.

**React** is at 19.2.8, with no React 20 and no major version bump since December 2024 — the cadence has been minor/patch on the 19.x line for about 20 months. The headline change is **React Compiler 1.0**, stable since October 2025: a build-time tool that reads your component code and automatically inserts the memoization — `useMemo`, `useCallback`, `React.memo` — engineers used to write by hand. You don't rewrite your components; the compiler rewrites what they compile to. React partnered with Vite, Next.js, and Expo so new apps can start compiler-enabled, and lint rules catching compiler-unfriendly patterns ship in `eslint-plugin-react-hooks`. The critical framing: **React did not adopt signals.** It kept its existing mental model — immutable props flowing down, a component re-rendering as a unit, a virtual DOM diff — and used the compiler to make that model cheap instead of replacing it. Same user-facing outcome as the other two, completely different mechanism.

**Angular** is at version 22 (`@angular/core@22.1.1`), on a twice-yearly major cadence. Angular's route was the opposite of React's: it added **signals** — `signal`, `computed`, `effect`, `linkedSignal`, signal-based inputs, signal-based queries — as a genuine runtime reactivity primitive, stable since Q2 2025. Then it went further than the other two by deleting its old detection mechanism outright: **zoneless change detection** is stable since v20.2, and by v21/v22 it's the *default* for new apps — Zone.js, which used to monkey-patch nearly every browser API to detect changes, is now optional. Angular no longer globally rechecks everything; it uses signal-driven, targeted updates. Existing Zone.js apps can migrate incrementally.

**Vue** is the one most people get wrong right now, so hold this precisely. Latest *stable* Vue is 3.5.41. **Vue 3.6 has not shipped stable** — npm shows it sitting at release-candidate (`3.6.0-rc.2`) and beta (`3.6.0-beta.17`) tags only. The feature everyone's heard about, **Vapor Mode**, is feature-complete in that 3.6 RC and is **100% opt-in** — not production-default, not even in a stable release yet. What Vapor does: it's a second compilation strategy that compiles templates straight to fine-grained DOM operations, dropping the virtual DOM entirely for components that opt in, while keeping the exact same `<script setup>` authoring surface. The reason Vue didn't need a "signals migration" the way Angular did is that Vue's reactivity was *already* fine-grained and dependency-tracked via Proxy objects, going back to Vue 3's original design — Vapor is about removing the VDOM *render* layer, not about adding reactivity that was missing.

So: two of three moved to signals-as-a-primitive (Angular fully, Vue's proxy system was always adjacent to the idea), and React got the same practical outcome through a compiler instead. The accurate one-sentence thesis is: **all three now automatically track what changed so a human no longer hand-optimizes rendering — but they took three different routes to get there, and by 2026 the routes converged on the same user-facing promise.**

Here is why this actually kills the benchmark argument, not just softens it. What synthetic rendering benchmarks used to measure was mostly the *gap between hand-optimized and unoptimized code* — a React app riddled with unnecessary re-renders versus one an expert had carefully memoized, a Vue or Angular app before versus after someone profiled it. All three frameworks just automated that gap away, each in its own way. What's left over on a synthetic benchmark is now small relative to what actually dominates a real page's felt performance: network waterfalls, bundle size, hydration cost, which server-rendering strategy you picked, how you handle images and fonts, and how many third-party scripts marketing bolted on. None of those four things are framework-core problems anymore — they're architecture and ops problems that exist regardless of which of the three you picked. And there's a second convergence that quietly removes another axis of comparison: **all three ecosystems now build on Vite** (created by Evan You, originally for Vue, now the shared substrate for React and Angular tooling too), so dev-server speed and bundling performance don't separate the frameworks either. Server rendering converged too — RSC in React, Nuxt's hybrid rendering in Vue, Angular SSR with hydration — all three now offer roughly the same rendering-mode menu.

```mermaid
flowchart LR
    subgraph React["React — compiler route"]
        R1[Immutable props + top-down re-render] --> R2[React Compiler 1.0<br/>build-time auto-memoization]
    end
    subgraph Angular["Angular — signals route"]
        A1[Zone.js global dirty-checking<br/>DELETED] --> A2[Signals + zoneless<br/>targeted change detection]
    end
    subgraph Vue["Vue — proxy + Vapor route"]
        V1[Proxy-based fine-grained<br/>reactivity, always had it] --> V2["Vapor Mode (opt-in, 3.6 RC)<br/>removes VDOM render layer"]
    end
    R2 --> X[Same outcome:<br/>stop hand-optimizing re-renders]
    A2 --> X
    V2 --> X
```

Inoculate yourself against four specific false claims you will hear stated with total confidence by people who half-read a blog post: **"React added signals"** — false, it's a compiler; **"Vue 3.6 is out"** — false, it's an RC as of mid-2026; **"Vapor Mode is the default"** — false, it's opt-in; **"Vue dropped the virtual DOM"** — false, Vapor is opt-in per-component, the VDOM path remains the default.

**Prove it:** Write a one-page "state of the three in 2026" brief covering: the mechanism each framework uses for automatic update tracking, the exact stability status of each (stable/RC/beta, with the actual claim boundaries — don't overclaim), and three reasons a synthetic benchmark result should not move a real framework decision. Verify by checking your brief doesn't contain any of the four forbidden claims above, and doesn't cite a specific percentage performance number for any of the three (none of those numbers survive scrutiny — they trace to marketing posts, not reproducible benchmarks).

---

## Level 2 · [Beginner] Reading the Real Constraints Before Naming a Framework

**Concept cluster:** the constraint sheet as the first artifact; requirement vs. constraint vs. preference; the four bad reasons people reach for first, and why each fails; the binding constraint.

**Teaching:** Watch how most framework decisions actually get made, because the failure mode is almost universal: someone in the first five minutes of a kickoff says "let's use React" (or Vue, or Angular — pick your tribe), and the rest of the meeting quietly becomes a search for justifications for a conclusion that was reached before any requirement was named. This is backwards, and it's backwards in a way that feels productive because everyone leaves the meeting with an answer. The fix is mechanical: build the constraint sheet *first*, and do not let the framework name enter the conversation until it's filled in. The framework name is an **output** of the sheet, not an input to the discussion.

A constraint sheet, for a real decision, has concrete line items: team size and shape (how many engineers, how many squads, how senior), existing skills (what this specific team already knows, not "frontend developers" in the abstract), the hiring market you actually recruit from (city, remote radius, contractor access), timeline hardness (negotiable, or tied to a funding milestone or a regulator), platform surfaces needed (web only, or web plus a native mobile app that should share code), industry and compliance posture (does this need to survive an audit), the expected lifespan of the codebase (a six-week prototype and a decade-long system are almost unrelated decisions), and — critically — the code that already exists, because very few decisions are actually greenfield.

Now the wrong reasoning, presented first because walking through *why* it fails teaches the right reasoning faster than starting from the right reasoning does.

- **"The team likes it."** Likes it based on what — three weeks of a side project, or five years in production under load? And what happens in eighteen months when half the team that liked it has moved on? Team sentiment is real data about morale, but it is not evidence about fit — treating it as fit-evidence is the most common way a decision gets made for the wrong reason while feeling democratic.
- **"It's the fastest."** You now know exactly why this fails — see Level 1. Opening with this in 2026 signals a model that hasn't been updated in three years.
- **"It's what I used at my last company."** Was that company shaped like this one — same team size, industry, compliance posture, hiring market, existing codebase? Pattern-matching from one lived data point feels like experience talking, and sometimes it is — but it needs checking against the actual constraint sheet, not asserting from authority.
- **"It has the most GitHub stars / community buzz."** Stars measure enthusiasm and visibility, not fit for your regulated fintech team of four who need to still hire and maintain this in 2031.

Notice the pattern across all four: each one is dismantled the same way. Ask *what would have to be true for this reason to be decisive*, and then check whether it actually is true for this project. "The team likes it" would be decisive if liking-it correlated with successful delivery — it doesn't, reliably, on its own. That single move — "what would make this decisive, and is that true here" — is the whole discipline, and it generalizes past this specific decision.

The sheet converges on one output: the **binding constraint** — the single input that, if you changed it, would change the answer. Sometimes it's obvious once named (this team of three has shipped two Angular apps and nothing else, and the timeline is six weeks — the binding constraint is existing skill, full stop, and no benchmark or philosophy argument should be allowed to override it). Sometimes it takes real digging (a "we need to move fast" statement that turns out, on questioning, to actually mean "we need this specific senior engineer's specialty," which is a hiring-pool constraint wearing a speed costume). Naming the binding constraint turns a sprawling, everyone-has-an-opinion argument into one testable question, which is nearly always resolvable, where the sprawling version wasn't.

```mermaid
flowchart TD
    A[Constraint sheet:<br/>team, skills, hiring, timeline,<br/>platform, industry, lifespan, existing code] --> B{Bad reason surfaces?}
    B -->|"team likes it"| C["What would make this decisive?<br/>Is that true here?"]
    B -->|"it's fastest"| C
    B -->|"what I used last time"| C
    B -->|"most stars"| C
    C --> D[Name the binding constraint]
    D --> E[Framework name — the OUTPUT, not the input]
```

**Prove it:** Fill in a full constraint sheet for one real or realistic project — every line item above — without naming any framework anywhere in the document. Then identify the binding constraint and write the single sentence that would flip the eventual decision if that constraint changed. Verify: if you can swap in a different framework name at the bottom without changing anything above it, your sheet wasn't specific enough.

---

## Level 3 · [Novice] The Three Architectures, Compared Honestly

**Concept cluster:** React as library-plus-ecosystem; Vue as SFC-plus-official-optional-pieces; Angular as batteries-included framework; the same-component exercise; why terseness is not a criterion.

**Teaching:** You cannot make a real choice between three things you can only describe as caricatures — "React is just JSX," "Vue is easy," "Angular is enterprise bloat" are all things people say who have not looked closely at any of the three since roughly 2019. This level builds an accurate model of each, and the discipline here is specific: make each framework's **strongest honest case**, including the two you personally would not pick, in the voice of someone who actually prefers it and has good reasons.

**React** is a rendering library plus an ecosystem you assemble yourself. The model: immutable props flow down, a component re-renders as a unit when its inputs change, and — as of 2026 — the React Compiler removes the manual-memoization chore that used to be the price of that model at scale. What React does *not* give you: routing, state management, data fetching, forms, styling conventions, or a testing setup — every one is a separate decision, made once per team, or re-made every time a new team spins up. The honest strength: maximum degrees of freedom, best-of-breed tools at every layer, no architectural ceiling. The honest cost, which Level 5 goes deep on: freedom nobody governs becomes eight different "how we do state management" answers across eight teams.

**Vue** is single-file components (`.vue` files: template, script, style, one file) with proxy-based reactivity that, per Level 1, never needed a signals migration because it was fine-grained from the start. `<script setup>` with the Composition API is the default for new code, but — a deliberate design stance, not a legacy accident — Options API remains fully supported and is not deprecated. Vue's official-but-optional layer is genuinely official: `vue-router` for routing, Pinia for state (Vuex is retired — last npm publish 2022, so "Pinia superseded Vuex" is safe to say). The honest strength: sane blessed defaults without full lock-in, and the lowest entry cost of the three. The honest cost: "official but optional" means a codebase can still drift, since nothing stops a team reaching for a third-party state library instead of Pinia.

**Angular** is a framework in the fuller sense — hierarchical dependency injection (`inject()` now preferred over constructor injection, `providedIn: 'root'` tree-shakable providers), first-party router, forms (including **Signal Forms**, production-ready per Angular's own roadmap — hedge slightly, some secondary sources still call it experimental), first-party HTTP, standalone components as the default (NgModules still work for backward compatibility), and `@if`/`@for`/`@switch`/`@defer` block control flow replacing the old structural directives. `ng update` automated-migration tooling is a genuine differentiator neither other framework matches. The honest strength: one blessed way to do nearly everything, so a hundred engineers across ten years write recognizably similar code. The honest cost: that blessedness is real up-front weight — DI, the CLI's opinions, and a large first-party surface all have to be learned before a meaningfully useful PR, which Level 6 quantifies.

The exercise that actually locks this in: write the same small component — something with real decision surface, like a filtered list with a derived count and an async load — in all three frameworks using current 2026 idioms (React with the compiler assumed on, Vue with `<script setup>`, Angular with signals and standalone components), then read each version not for which has fewer characters but for what it *reveals* about how a hundred engineers would independently write the same thing three years from now. Terseness is not a criterion. What you're actually reading for is: how many *different, equally valid* ways could this same component have been written in this framework? React's answer is "many"; Angular's is "very few"; Vue's is "somewhere between, leaning toward few for the official-path pieces."

**Prove it:** Implement one equivalent component — filtered list, derived count, async load — in all three frameworks with current idioms. Write one paragraph per framework making its strongest honest case in the voice of a genuine advocate, not a strawman. Verify: could someone who actually prefers that framework read your paragraph and nod, not wince?

---

## Level 4 · [Novice] Hiring Pool as an Architecture Decision

**Concept cluster:** the ordinal ranking you can state safely; salary spread as narrow, not a tier gap; the industry-clustering pattern per framework; pool size versus pool depth; "your pool," not the global aggregate.

**Teaching:** The framework you pick determines who can join and be productive on this codebase for the next several years — which makes hiring at least as much a technical input as bundle size or SSR strategy, and a much larger one in practice. The discipline this level teaches is narrower than it sounds: state only what you can actually defend, and *never* invent a specific number to make an argument sound more rigorous than it is. This matters enough to spell out precisely, because the internet is full of confidently-cited numbers for exactly this topic that do not survive being traced to a source — specific job-posting counts, specific salary bands, specific survey percentages you'll see quoted with total confidence are almost always boolean-search artifacts, SEO content-farm numbers, or a secondary blog's summary of a primary source nobody actually reached. If you cite a hard number in this space, go get it yourself from the primary survey or aggregator — never repeat a number you found already digested by someone else.

What you *can* say safely, because it holds up across independent sources: the ordering is stable and unambiguous — **React leads by a wide margin** in both usage and job-posting volume, **Vue is second by developer usage**, **Angular is third by usage but concentrates more heavily by enterprise headcount** than its raw usage number suggests. Overall frontend hiring volume contracted from its 2021–2023 peak, and there's a well-supported *direction* of a sizable drop in React posting volume specifically between 2024 and 2025 — the direction is solid, the magnitude is not something you should quote a figure for. On salary: React highest, Angular close behind, Vue lowest of the three in the US market — but the gap is genuinely narrow, single-digit percent between adjacent frameworks, not a tier difference, and framework choice is a much weaker salary predictor than seniority, industry, and location. Angular's pattern is worth stating plainly: fewer postings, but clustered in finance, insurance, healthcare, and government — industries that pay above median — so "fewer jobs, better-paying jobs, longer tenure" is a fair summary, not a knock.

The industry-clustering pattern, stated as directional consensus (not measured fact, and you should present it that way to whoever you're briefing): **Angular** clusters in banking, insurance, healthcare systems, government, telecom, and large-enterprise internal tooling — driven by its opinionation, `ng update` migration tooling, and long-lived codebases matching long-lived organizations. **React** clusters in startups, agencies, consumer product, marketplaces, and most US venture-backed SaaS — plus anywhere React Native mobile code-sharing matters. **Vue** clusters in SMBs, agencies, the Laravel/PHP ecosystem specifically (Vue is that ecosystem's default frontend), and is notably stronger outside the US, particularly in Asian markets and Europe.

The subtlety that separates a junior take from a senior one here: **a bigger pool is not automatically better.** A large pool buys fast hiring and easy contractor top-ups, at the cost of more churn — it's equally easy for someone to leave into that same large pool. A smaller, specialized pool buys slower hires but typically deeper average experience, longer tenure, and a real cost on the other side of the ledger: bus-factor exposure if your two Angular experts both leave the same quarter. And the pool that matters is never the global aggregate off a state-of-JS survey — it's **your** city, **your** comp band, **your** contractor relationships, **your** remote radius. A market where the only available React engineers are junior, and the only senior talent locally is Angular-trained, runs the hiring argument backwards from the global numbers.

This argument flips entirely under one condition worth naming explicitly: when the team you already have is deep in one framework and isn't growing much. At that point the relevant cost is **retraining**, not recruiting — and retraining five people you already trust and who already know your domain is frequently cheaper than the "easier hiring" argument for a framework switch would suggest, even accounting for the larger nominal pool on the other side.

**Prove it:** Write a hiring analysis for a specific, named org — its market, comp band, growth plan, and contractor strategy — that reaches a framework-relevant conclusion using only ordinal and relative claims (never a specific number you didn't pull yourself from a primary source), and states the condition under which the hiring argument stops being the decisive one for that org. Verify: could a hostile reviewer fact-check every claim in your analysis and find nothing invented?

---

## Level 5 · [Intermediate] Degrees of Freedom: Governance and Consistency at Team Scale

**Concept cluster:** freedom as a spectrum, not a binary; the opinionation axis inverting with team scale; the governance work as real (if unbudgeted) headcount; locating the crossover for a specific org.

**Teaching:** This is the axis that decides more real-world framework choices than any other, and benchmark culture spent a decade training people to ignore it in favor of milliseconds that, per Level 1, stopped mattering. Restate the three positions cleanly: **React makes almost no decisions for you** — routing, state, data fetching, forms, styling, testing are all separate choices, made once per team, and re-made every time a new team spins up inside the same org unless someone actively prevents that. **Angular makes most of the decisions for you**, and — this is the part people undersell — ships automated migration tooling (`ng update`) specifically to keep everyone on the same version of those decisions as the framework evolves, not just at day one. **Vue sits deliberately between the two**, with official-but-optional defaults (Pinia, vue-router) that a team can adopt or bypass.

The insight that makes this level worth its own rung: **this axis inverts with scale.** At three engineers on one team, freedom is pure speed — pick the state library you already know, ship, no coordination cost because there's nobody to coordinate with. At sixty engineers across eight squads, that same freedom becomes an ongoing organizational program somebody has to staff, budgeted or not: a platform team, a starter template every squad should fork from, lint rules, a shared component library, coordinated upgrade campaigns, and the recurring archaeology of why squad four fetches data differently from squad one. That work is real headcount whether or not it shows up on an org chart — Angular's opinionation is best understood as **buying that governance work pre-built into the framework**, at the cost of flexibility you may never have wanted to use anyway.

The honest counter-argument is exactly as strong: below the crossover point, that same opinionation is a tax on flexibility the team was never going to abuse. Three engineers who all agree on state management don't need DI enforcing an agreement they already have. Paying Angular's up-front learning cost (Level 6) to buy consistency nobody was at risk of losing is a bad trade at that scale — exactly as it's a great trade at sixty engineers.

```mermaid
flowchart LR
    subgraph Small["Small team, one squad"]
        S1[Freedom = speed] --> S2[No coordination cost —<br/>nobody to coordinate with]
    end
    subgraph Large["Large org, many squads"]
        L1[Freedom = drift] --> L2["Eight different answers to<br/>'how do we fetch data'"]
        L2 --> L3[Someone must staff:<br/>platform team, starter templates,<br/>lint rules, upgrade campaigns]
    end
    Crossover{{"The crossover:<br/>find it for THIS org"}}
    Small -.->|scale up| Crossover
    Crossover -.-> Large
```

Your job is not to have a general opinion about opinionation — it's to **locate the crossover for a specific, named org**. That means pricing the governance work at the org's current size (how many squads, is there already visible drift, is there already an informal platform function someone's doing unofficially) and at roughly 3x that size (the org's realistic growth plan, if one exists), and then stating plainly which side of the crossover the org sits on today and which side it's heading toward.

**Prove it:** Price the governance work for a named org at its current size and at 3x that size — name the actual artifacts (starter template, lint config, component library, upgrade cadence), name who owns each one (even if "nobody, currently" is the honest answer), and estimate the recurring cost. State where the opinionation crossover sits for this org and why. Verify: your answer should be able to flip if you're handed a different org with the same headcount but different squad-autonomy culture — if it can't flip, you haven't actually located a crossover, you've stated a preference.

---

## Level 6 · [Intermediate] Ramp-Up, the Learning Curve, and Time to Productive

**Concept cluster:** floor (time to first real PR) versus ceiling (time to stop writing subtly-wrong code); how each framework ranks differently on floor versus ceiling; converting the curve into calendar time and money; the levers that flatten any curve.

**Teaching:** "Easy to learn" is a phrase that should make you suspicious every time you hear it in a framework debate, because it silently collapses two genuinely different quantities into one word, and the three frameworks rank differently on each. The **floor** is: how long until a new hire ships a real, non-trivial pull request? The **ceiling** is: how long until they stop writing code that's subtly wrong in ways that pass a lazy code review — the kind of bug that isn't a syntax error, it's a wrong mental model producing plausible-looking code? Knowing *which one your actual situation cares about* — are you hiring juniors into a stable, long-lived codebase, or are you hiring seniors into a fast-moving startup where floor matters and ceiling will sort itself out over a career — is the entire skill this level teaches.

**Angular front-loads its cost.** Dependency injection is a real concept a newcomer has to internalize before DI-heavy code stops looking like magic; the CLI's opinionated structure takes real time; the judgment call of signal versus RxJS is one newcomers get wrong at first; and the sheer size of the blessed first-party surface (router, forms, HTTP, DI, CLI) makes the first weeks heavy. But the *ongoing* cost is unusually flat after that climb — Angular's opinionation (Level 5) means every file in every Angular repo a new hire has seen looks recognizably similar, and `ng update` carries the codebase across majors without relearning.

**React inverts the shape.** Entry is genuinely easy — JSX reads close to the DOM output, hooks are a small learnable surface, a newcomer ships a real PR fast. The cost hides in the long tail: every ecosystem decision (which router, state library, forms library, testing setup — see Level 3) has no single default answer, so early *productivity* is fast but *judgment calibration* against this team's specific choices is slow. In an RSC app, the server/client boundary is a genuinely hard mental model — getting it wrong compiles fine and breaks confusingly later. And even with the compiler removing the manual work of memoization, the underlying re-render reasoning doesn't fully disappear just because the boilerplate did.

**Vue has the gentlest entry of the three**, full stop — `<script setup>` reads close to plain JavaScript, the reactivity model needs no new mental primitive the way signals or DI do, and the official-but-optional ecosystem means a newcomer isn't immediately facing Level 3's "many equally valid ways" problem. The one real fork in the road: a codebase mixing Options API and Composition API code means a newcomer genuinely has to learn *both* styles to be fully productive — a real, specific cost worth naming.

Convert all of this into money and weeks against a *concrete* hiring plan — not "React is easier," but "for our next three hires, junior-to-mid engineers we're recruiting locally, floor matters more than ceiling because we need PRs shipping in week two, and Vue's floor is the shortest of the three for people without prior framework experience." The levers that flatten any of these curves regardless of which framework you picked, and that you should weigh before ever blaming the framework: a real starter template (not a blank `create-x-app`, an actual opinionated skeleton with the team's real patterns in it), a written idiom guide specific to this codebase, deliberate pairing in the first weeks, an internal component library that answers "how do we do buttons/forms/modals" before a newcomer has to invent an answer, and — often underrated — the organizational willingness to actually say no when someone proposes a second way of doing something the team already has a way to do.

**Prove it:** Build a ramp-up model for a specific hiring plan — name the roles you're hiring, state your floor and ceiling estimates per framework with explicit assumptions written out (not just numbers, the reasoning behind them), and then list the three interventions that would most shorten the curve for the framework you actually chose. Verify: if someone disagrees with one of your assumptions, can they point to the exact line where it lives and argue with that line specifically, rather than with your conclusion in the abstract?

---

## Level 7 · [Advanced] Ecosystem, Meta-Frameworks, and the Long Tail

**Concept cluster:** the meta-framework as a separate decision above the core library; the RSC honest-assessment; the long-tail dependencies below the framework; Vite as a shared substrate removing tooling as a differentiator; React Native as the one genuinely framework-locked capability.

**Teaching:** Here's a fact that surprises people who think "we chose React" settles the architecture: in practice you almost never adopt a bare framework, you adopt a **meta-framework and an ecosystem**, and that layer frequently matters more to how the project actually goes than the core library choice did. This level is Level 5's degrees-of-freedom axis reappearing one level up the stack, and it's worth noticing that pattern explicitly.

On the React side: **Next.js 16** is the dominant and most opinionated host for React Server Components (App Router), carrying most of the "one blessed way" energy the bare React library deliberately doesn't provide. **React Router 8** carries the Remix lineage forward — React Router v7+ absorbed the separate Remix project, so "should we use Remix" is now folded into "which React Router features do we lean on." **TanStack Start/Router** and **Astro** occupy the less-opinionated and islands-architecture positions. The point to internalize: "we chose React" leaves the largest single architectural decision still unmade.

Vue's answer is structurally different: **Nuxt 4** is close to the one obvious full-stack choice — hybrid rendering, file-based routing, and the Nitro server bundled as one coherent official path, closer to Angular's single-blessed-way posture than React's assemble-it-yourself posture. Angular ships its own SSR-with-hydration as part of the batteries-included package rather than treating server rendering as a separate ecosystem decision at all.

React Server Components deserve their own honest paragraph, because RSC is simultaneously the most oversold and the most undersold thing in current frontend discourse depending which room you're in. The accurate 2026 read: RSC is **production-real and no longer experimental**, most mature within Next.js, with converged ecosystem patterns — and teams still report real friction: architectural constraints from the server/client boundary, coupling harder to untangle than advertised, and smaller wins than the conference-talk version promised. The defensible line: **"mature enough to ship, still has sharp edges"** — not "solved," not "still experimental."

Below the framework layer sits a long tail that quietly decides more real projects than the framework debate does: component libraries, data grids, charting, complex forms, i18n, auth SDKs, testing infrastructure, and — often the deciding factor in B2B — whether your CMS, payments, and analytics vendors ship a first-class SDK for your framework rather than a community wrapper three versions behind. A framework can win every argument in Levels 1–6 and still be wrong if the one data grid your product needs only has mediocre support for it.

**Vite** being the shared build substrate across React, Vue, *and* Angular tooling now (all three ecosystems build on it) means dev-server speed and bundling performance are fully off the table as framework differentiators — another piece of Level 1's convergence thesis showing up concretely here.

There's exactly one capability in this whole landscape that's genuinely framework-locked, not just conventionally associated with one framework, and it deserves to be weighed on its own: **React Native** for shared mobile code. This is decisive — genuinely, not rhetorically — when the mobile app is real (not a hypothetical "maybe someday") and the code-sharing is real (meaningful business logic and UI genuinely shared, not a thin wrapper). It's a mirage, and you should say so directly when you see it, when the "shared code" turns out on inspection to be a handful of TypeScript types and a fetch wrapper that could've been shared via a plain npm package regardless of framework.

**Prove it:** Produce an ecosystem fit matrix for one concrete product — the meta-framework choice with its rationale, the six long-tail dependencies this specific product actually needs (not a generic list) and each one's maturity per framework, and an explicit, defended verdict on whether mobile code-sharing is decisive for this product or a mirage. Verify: your mobile verdict should survive the question "how much of that shared code would actually change if you built the mobile app with a completely separate native codebase?"

---

## Level 8 · [Advanced] Migration and the Codebase You Already Have

**Concept cluster:** the incumbent's structurally underrated advantage; the full cost accounting of a migration; the ascending-cost ladder of realistic paths; modernize-in-place as the answer more often than expected; the narrow, nameable conditions that genuinely justify leaving.

**Teaching:** Most framework decisions in the real world are not greenfield — there's already a codebase, and in a brownfield decision the incumbent framework starts with an advantage that engineers systematically and predictably undercount, for a simple and slightly embarrassing reason: migration work is more intellectually interesting to think about and pitch than continuing to ship product features in the boring, already-working stack. That asymmetry in *interestingness* quietly biases every internal migration proposal you'll ever read, including good ones, and you should read every migration pitch — including your own — with that bias explicitly in mind.

Price a migration properly, not just the headline "two sprints" estimate migration pitches tend to lead with: engineer-months genuinely diverted from the roadmap (actual headcount pulled off other things, not "slack time"); the feature-delivery slowdown for the entire period two stacks coexist, nearly always longer than the plan assumes; retraining cost; a duplicated design system maintained in both stacks until the migration completes; the integration seam itself (routing between old and new, shared auth state, shared design tokens) as real ongoing work for the whole transition, not a one-time cost; and the counterfactual value of whatever features didn't ship because this happened instead. Weighed against that is a benefit that's usually softer than its advocates claim — "it'll be faster" (Level 1 says probably not meaningfully), "easier to hire for" (Level 4 says check the actual gap), "the old stack is dying" (verify, don't accept as received wisdom).

The realistic paths, laid out in ascending cost, because the jump straight to "full rewrite" skips several cheaper options that solve the actual underlying problem more often than people expect:

1. **Modernize in place.** Upgrade the existing framework to its current idioms without changing frameworks at all.
2. **Route-level strangler.** Two apps behind one router or reverse proxy, migrating route by route, old and new coexisting for the transition.
3. **A shared web-component or design-token layer at the seam**, letting old and new share visual consistency without sharing a framework.
4. **Micro-frontends**, genuinely justified only where the org's team topology already matches that structure — separately-owned, separately-deployed surfaces with real organizational boundaries between them, not a technical pattern bolted onto an org that doesn't actually have that shape.
5. **The full rewrite** — occasionally correct, usually not, and almost always more expensive and slower than its proposal claimed.

**Modernize-in-place deserves special emphasis, because it's underrated specifically because it's boring to propose.** An aging Angular app moving to standalone components, the new `@if`/`@for`/`@switch`/`@defer` control flow, signals, and zoneless change detection ends up a *different product* from AngularJS-era Angular — most of the pain people attribute to "Angular" is really pain specific to the old version they happen to still run. A React app adopting the compiler and current lint presets sheds most of the manual-memoization noise that made older React code feel heavy. A Vue 2-era codebase moving to Composition API and Pinia is a real, meaningful modernization — and it is *not the same project* as moving to a different framework, despite feeling like "a big upgrade" from outside engineering.

```mermaid
flowchart LR
    A[Modernize in place] --> B[Route-level strangler]
    B --> C[Shared component / token layer]
    C --> D[Micro-frontends<br/>only if org topology matches]
    D --> E[Full rewrite]
    style A fill:#2d5,stroke:#333
    style E fill:#d52,stroke:#333
```
*Cost ascends left to right. Most real problems resolve at step 1 or 2 — reaching step 5 without ruling out 1–4 first is the single most common migration mistake.*

The conditions that genuinely justify leaving are narrow, and naming them precisely separates a defensible proposal from an interesting-sounding one: an unsupported stack with **no upgrade path at all** (an actual dead end, not one you dislike); a stack that's become **unhirable** in your real labor market (verify with real numbers, per Level 4); a platform requirement the current stack **structurally cannot serve**; or an acquisition/consolidation mandate that isn't actually a technical decision. If your proposal doesn't map onto one of these four, the honest next step is probably modernize-in-place.

**Prove it:** Write a migration analysis for an existing (real or realistic) codebase with three fully costed options — stay and modernize, incremental strangler, full rewrite — including the diverted engineer-months for each, the seam design for the strangler option specifically, and the one specific trigger condition (from the narrow list above) that would actually justify picking the most expensive option. Verify: if your analysis recommends the full rewrite, can you point to which of the four narrow conditions is actually true here, by name?

---

## Level 9 · [Expert] The Bakeoff, the Decision Record, and Defending It

**Concept cluster:** the scoped, time-boxed bakeoff with pre-registered criteria; the decision record's required shape; the explicit flip condition; the four political failure modes and how to handle each on its own terms.

**Teaching:** A decision that never gets written down is a decision that gets re-litigated every single quarter, usually by whoever on the team joined most recently and wasn't in the room the first time. This level turns everything the earlier levels taught you into a durable artifact, and then teaches you the separate skill of defending that artifact in a room that may not want to hear it.

The evidence step is a **time-boxed bakeoff**, scoped tightly to the actual open question rather than a generic "let's try both." Build the same non-trivial vertical slice in the two finalists — real auth (not a stubbed login form), a data grid with sorting and filtering, a form with genuine server-side validation, one interaction that's actually hard in either framework. Critically, the criteria must be **written down and weighted before anyone writes a line of the bakeoff code**. A bakeoff whose criteria get written afterward doesn't produce evidence, it produces a document that ratifies whatever prejudice the team walked in with. A bakeoff that rebuilds a todo list answers nothing — todo lists don't exercise the parts of a framework that differ under real load, real forms, or a real auth flow.

The decision record itself follows a familiar, recognizable shape: **context** (what situation produced this decision), **constraints and weights** (the Level 2 constraint sheet, now with numbers attached), **options considered** — explicitly including "keep what we have" and "do nothing" as real options, because a record that only compares frameworks someone was already excited about isn't actually a comparison — **the choice**, **the consequences accepted** (stated honestly, not sanitized), and a **named revisit trigger** — written down now while you're thinking clearly, not invented under pressure later. This domain demands one addition beyond the generic ADR shape: an explicit statement of **the condition under which the recommendation flips** — as concrete as "if headcount triples in eighteen months, revisit Level 5's crossover," not "if things change."

Then the defense, which is a genuinely different skill from writing the record. You should be able to **state the strongest case for the rejected option better than its own advocate could state it** — if you can't do this, you haven't actually understood the tradeoff, you've just picked a side. You name exactly what you're giving up, specifically, not in hedged corporate language that avoids committing to a real cost. You state, in advance, **what evidence would change your mind** — this is the single strongest thing you can put in a decision record, because it converts "I've decided" into "I've decided, and here's exactly how you'd show me I'm wrong," which is the sentence that actually earns trust from a skeptical room.

And you handle the recurring political failure modes on their own terms, because each needs a different response:

- **The resume-driven advocate** — pushing a framework because it's good for their next job search. Redirect to the constraint sheet and pre-registered criteria; let the artifact do the work an accusation would otherwise have to do.
- **The executive who read one article on a plane** — usually citing exactly the stale benchmark Level 1 armed you against. State the accurate 2026 position calmly, once, then redirect to the constraint sheet.
- **The principal engineer relitigating a decision from a previous job** — pattern-matching one company's outcome onto this one. Ask directly what was different about that org's constraint sheet versus this one's.
- **The quietly non-adopting team** — disagreement that never reaches the meeting, and shows up later as slow-walking. There's no meeting to win here; it requires actually asking that team what their real objection is before it calcifies into a permanent grievance.

**Prove it:** Run a scoped bakeoff and produce the complete decision record for a real decision — pre-registered weighted criteria written before any code, the vertical slice actually built in the two finalists, the choice made with its consequences stated honestly, the named revisit trigger, and a written steelman of the option you rejected, good enough that its actual advocate would recognize it as fair. Verify: hand your steelman paragraph to someone who genuinely prefers the rejected option — would they say you got their case right?

---

## Level 10 · [Master] Staff-Level Judgement: When the Framework Is Not the Question

**Concept cluster:** the framework debate as proxy for a different problem; the five proxy patterns; composure under uncertainty; choosing fast when the gap is small; the durable organizational risk versus the illusory technical one.

**Teaching:** At the top of this ladder, the single most valuable move available to you is often refusing to answer the question exactly as it was asked — because a surprising share of framework debates are not actually about frameworks. They are a socially acceptable proxy for a different, harder, and usually more uncomfortable conversation that nobody in the room wants to have directly, and the framework argument gives everyone somewhere safe to point their frustration instead.

Learn to recognize the specific shapes this takes, because each one produces a framework debate that looks completely earnest from the inside:

- **A team that can't agree on internal standards** and quietly hopes an opinionated framework (Angular, usually, given Level 5) will impose discipline it can't impose on itself. The tell: the debate circles back to "at least we wouldn't have to argue about this anymore," not to technical merits.
- **An org unwilling to actually staff a platform function**, hoping a framework choice substitutes for the governance headcount Level 5 described. The tell: every solution is "pick the framework that handles this for us," and nobody's proposed hiring anyone.
- **A rewrite people want because morale is low and greenfield feels good** — Level 8's migration-cost blindness, with an emotional driver the cost analysis alone won't address.
- **A hiring problem misdiagnosed as a technology problem** — "we can't find good engineers" becoming "switch to a bigger-pool framework" (Level 4) when the real issue is comp, remote policy, or interview process.
- **Two teams with an actual ownership dispute**, arguing about which framework "the platform" should standardize on as a stand-in for who owns the platform.

Answering the stated question directly in any of these five cases produces a decision that's technically airtight and organizationally useless. **Naming the real underlying question, out loud, and redirecting to it is the specifically staff-level contribution** — the move a senior engineer typically doesn't make, either because they haven't learned to look for it or because it feels riskier than just answering what was asked.

The rest of what this level teaches is composure under genuine uncertainty, which shows up as several distinct, learnable habits:

- **Choosing per-product rather than mandating one stack org-wide for the sake of tidiness** — while being explicit, out loud, about what that divergence costs in shared tooling, shared hiring pipeline, and engineer mobility between teams. Per-product choice is often correct; pretending it's free is not.
- **Deciding fast when the gap between the finalists is smaller than the cost of continuing to deliberate** — which, given everything Level 1 established about convergence, is a more common situation in 2026 than most engineers are comfortable admitting, because deliberating *feels* rigorous even when the two options are close enough that any reasonable tiebreaker would do.
- **Writing the flip conditions down**, always, so the next person inherits your actual reasoning and not just your bare conclusion — the difference between "we chose Angular" and "we chose Angular; if headcount doesn't reach thirty within two years, revisit" is the difference between a decision that can be intelligently reopened and one that can only be blindly relitigated.
- **Reopening a decision without ego when a trigger genuinely fires**, and — the less obvious half of this skill — **closing a reopened decision without drama when someone reopens it without an actual trigger having fired**, which requires being able to point back at the written flip condition and say plainly "that hasn't happened yet" without it becoming a fight about loyalty to the original choice.

The durable point this whole ladder has been building toward: the real risk in a 2026 frontend stack was never picking the "wrong" framework — **all three are excellent, all three will keep being maintained, and all three can build almost anything a real product needs.** The actual risk, the one that compounds silently over years and actually sinks projects, is building an organization that cannot change its mind when a trigger fires — one that either never wrote the trigger down in the first place, or wrote it down and then couldn't act on it because reopening a settled decision had become socially impossible.

```mermaid
flowchart TD
    Q["'Which framework should we use?'"] --> R{Is this actually<br/>about the framework?}
    R -->|Standards nobody enforces| P1[Real question: who owns<br/>internal governance?]
    R -->|No platform team| P2[Real question: will we<br/>staff this function?]
    R -->|Morale is low| P3[Real question: is this<br/>team burned out?]
    R -->|Can't hire| P4[Real question: is it comp,<br/>remote policy, process?]
    R -->|Cross-team friction| P5[Real question: who owns<br/>the platform?]
    R -->|Yes, genuinely| S[Answer it: constraint sheet →<br/>honest comparison → bakeoff →<br/>decision record with flip condition]
    P1 & P2 & P3 & P4 & P5 --> T[Name it out loud.<br/>Redirect. Defend the redirect.]
```

**Prove it:** Take a live or realistic framework debate and diagnose whether the stated question is actually the real one. Produce either the full decision dossier with flip conditions (if the framework question is genuine) or a written redirect naming the actual underlying decision (if it's a proxy) — and then write out how you'd defend that redirect to the specific person who asked the original question, in their voice, anticipating their pushback.

---

## TL;DR

By 2026 all three major frontend frameworks converged on the same promise — automatic tracking of what changed, so nobody hand-optimizes renders — via three different mechanisms: React shipped a build-time **compiler** (React Compiler 1.0, stable Oct 2025) that auto-inserts the memoization engineers used to write by hand, deliberately keeping immutable-props/top-down-re-render/VDOM rather than adopting signals. Angular shipped **stable signals** (Q2 2025) and made **zoneless change detection** the default for new apps (stable since v20.2), deleting its old Zone.js global-dirty-checking model outright. Vue's proxy-based reactivity was already fine-grained, so it's removing the last gap via **Vapor Mode** — feature-complete in the Vue 3.6 release candidate, 100% opt-in, **not yet stable** (latest stable is 3.5.41; do not say "Vue 3.6 shipped" or "Vapor is the default").

Because all three automated away the old hand-optimization gap, and the whole industry converged on Vite as a shared build substrate, **raw render speed stopped being a decision-relevant differentiator.** What actually decides a 2026 framework choice: the real constraint sheet (team, skills, hiring market, timeline, platform, industry, lifespan, existing code) built *before* naming a framework; an honest, non-tribal comparison of the three architectures (React = library + assemble-your-own-ecosystem; Angular = batteries-included, one blessed way, `ng update` migrations; Vue = SFCs with official-but-optional defaults, in between); hiring pool as a real technical input using only ordinal claims you can defend (React leads by far, Vue second by usage, Angular third by usage but enterprise-concentrated; salary spread is narrow, not tiered); governance cost at team scale, inverting with size — freedom is speed at 3 engineers, an unstaffed tax at 60 across 8 squads; ramp-up split into floor (time to first PR) versus ceiling (time to stop writing subtly-wrong code); the meta-framework and long-tail ecosystem layer above the core library, where React Native mobile code-sharing is the one genuinely framework-locked capability; migration costed honestly against the incumbent's underrated advantage, with modernize-in-place as the answer more often than a rewrite; a time-boxed bakeoff with criteria written *before* the code, feeding a decision record with a named flip condition; and, at the top, recognizing when "which framework" is actually a proxy for an unstaffed platform function, low morale, a hiring problem, or an ownership dispute — and redirecting to the real question. The durable risk was never picking the wrong framework — all three are excellent and will keep being maintained. It's building an organization that can't change its mind when a written trigger fires.

<details>
<summary><strong>Check yourself — free recall</strong></summary>

Without looking back at the lesson, try to answer each of these from memory. Then check.

1. Name the mechanism each framework uses to get automatic update tracking, and state which one explicitly did *not* adopt signals.
2. What are the two claims about Vue 3.6 / Vapor Mode you must never make, and what's the accurate phrasing instead?
3. Why does convergence on automatic update tracking specifically undermine the benchmark argument, rather than just making it less interesting?
4. What is a "binding constraint," and why must the framework name be an output of the constraint sheet rather than an input?
5. Name the four bad reasons for picking a framework covered in Level 2, and the one question you ask to dismantle each of them.
6. What's the difference between React's, Vue's, and Angular's stance on "degrees of freedom," and why does that axis invert with team scale rather than staying constant?
7. Define floor and ceiling as used in the ramp-up level, and state which framework front-loads its learning cost versus which one hides cost in the long tail.
8. Name the ascending-cost ladder of migration paths, and the four narrow conditions that actually justify the most expensive one.
9. What must be written *before* code is built in a bakeoff, and why does skipping that ordering invalidate the whole exercise?
10. List the five patterns where a framework debate is a proxy for something else, and explain why answering the stated question directly fails in each case.

</details>
