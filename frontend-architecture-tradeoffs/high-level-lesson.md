# Frontend Architecture Tradeoffs — Evaluating Before You Commit

Frontend engineers make dozens of choices a day, but only a handful are *architecture* decisions: hard to reverse, wide blast radius, constraining everything downstream. Most bad architectures aren't the result of picking the wrong technology — they're the result of never noticing a decision was architectural, optimizing for the wrong criterion, or picking a position on a dial without naming it. This course builds that judgment rung by rung. By the end you'll be able to: spot which of your daily choices are actually load-bearing; extract real, weighted criteria instead of vague goals; run a disciplined option-comparison instead of going with vibes; classify decisions by reversibility and write them down so future-you (or your successor) understands *why*; deliberately choose a ship-fast or hardened position and track the debt; and apply all of that to the five recurring domains every frontend hits — rendering, framework/state/data, styling/design systems, and system boundaries/auth — before finally composing everything into one coherent, defensible portfolio.

**How to use this lesson:** Each level below builds on the one before it — the vocabulary and method from Levels 1–5 are the toolkit that Levels 6–9 apply to specific domains, and Level 10 shows how to combine all nine into one coherent whole. Read it in order the first time. After that, use it as a reference: jump to whichever level matches the decision in front of you, and use its "Prove it" prompt as a concrete exercise you can talk through out loud.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Name the frontend decision surface; separate architecture decisions from implementation details |
| 2 | Beginner | Trace requirements to their real source; turn fuzzy goals into weighted, measurable criteria; find the binding constraint |
| 3 | Novice | Run a repeatable evaluation loop: enumerate options, score against criteria, spike the riskiest assumption |
| 4 | Novice | Classify one-way vs two-way doors, estimate blast radius, write honest ADRs with revisit triggers |
| 5 | Intermediate | Treat every decision as a dial between ship-faster and hardened; track deliberate debt with a ledger |
| 6 | Intermediate | Choose a rendering/delivery strategy (CSR/SSR/SSG/ISR/streaming/islands) matched to content volatility and audience |
| 7 | Advanced | Evaluate framework, state placement, and data-fetching as one coupled system, bounded by a performance budget |
| 8 | Advanced | Decide styling strategy and design-system build-vs-buy on total cost of ownership, not developer taste |
| 9 | Expert | Place system boundaries (monolith vs MFE) and auth by team topology and blast radius, not by trend |
| 10 | Master | Sequence and compose the whole portfolio, defend it to skeptics, and set triggers to revisit it honestly |

---

## Level 1 — What Counts as an Architecture Decision

**Capability:** Name the recurring frontend decision surface and separate real architecture decisions from reversible implementation details, using the vocabulary precisely: cost, constraint, criterion, second-order effect.

**Cluster: The frontend decision surface**

Think of a house renovation. Some decisions are load-bearing — which wall to remove, where the electrical panel goes — and get them wrong, you're not patching drywall, you're pouring a new foundation. Others are finishing work — paint color, cabinet pulls — wrong calls there cost an afternoon. Frontend engineering has exactly this split, and most engineers never make it explicit: every decision, however small, gets the same ten-minute treatment because it all "looks like code."

**Teaching**

There's a recurring set of **decision domains** every non-trivial frontend hits: rendering/delivery (CSR, SSR, SSG, ISR, streaming, islands), framework (React, Vue, Svelte, Solid...), state management (local, lifted, context, store, server-state), data fetching (REST, GraphQL, tRPC, BFF), styling/design system, build tooling/bundling, auth placement, and module/repo topology (monolith, monorepo, micro-frontends). Within each domain, some choices are **architecture-level** and some are **implementation-level**, and the split rests on two axes:

- **Reversibility** — how much work to change this later? Architecture-level decisions require touching many files/layers/teams to reverse; implementation-level decisions are reversible in an afternoon by one engineer in one bounded module.
- **Blast radius** — if this is wrong, how much of the system does the wrongness contaminate? A CSS-in-JS choice ripples into bundle size, your SSR pipeline, and your design-token architecture (wide). Whether a button's hover state is `opacity: 0.8` or `0.9` touches one file (narrow).

What makes architecture decisions genuinely hard is **second-order effects** — consequences that don't show up immediately but cascade through adjacent decisions over time. Choosing React Server Components doesn't just change how HTML gets delivered; it forecloses client-side stores inside server components, changes your data-fetching mental model (async in a server component becomes a sequential waterfall unless you deliberately `Promise.all`), and pushes you toward a specific build toolchain. The second-order effect is frequently more consequential than the first-order outcome, and naming it explicitly (even without resolving it) is the habit this level builds.

Four terms do the real work here: **cost** (the resources consumed making and living with a decision — upfront plus ongoing), **constraint** (a hard boundary with a concrete failure mode if violated — not to be confused with a preference: "we prefer TypeScript" is a preference, "we cannot ship >150KB JS because our users are on 3G" is a constraint), **criterion** (a measurable thing you're optimizing for, with a direction and ideally a threshold), and **second-order effect** (as above).

The workflow: name the decision domain → state the specific choice being compared (not "how should we handle styling" but "CSS Modules or Tailwind") → estimate reversibility via the six-month migration question → estimate blast radius by drawing what gets contaminated → tag it **[A]**rchitecture, **[I]**mplementation, or **[B]**orderline → for every [A]/[B], name one second-order effect.

Common failure modes: tagging everything [A] (paralysis) or everything [I] (a codebase full of randomly-distributed load-bearing walls, where every refactor becomes a three-month project); naming the domain without naming the specific choice ("we made a state decision" tells you nothing); confusing constraints with preferences ("we have to use React because everyone knows it" forecloses evaluation before it starts); skipping the second-order-effect column, which is precisely where the highest-value, least-effort insight lives.

**Prove it:** Produce a one-page inventory of the live frontend decisions in an existing app, each tagged architecture-level vs implementation-level with a one-line reason.

---

## Level 2 — Surfacing the Real Criteria and Constraints

**Capability:** Trace requirements to their actual source, distinguish functional requirements from quality attributes, turn a fuzzy goal into a measurable weighted criterion, and find the single binding constraint.

**Cluster: Where requirements actually come from**

A car-buyer's brief reads "reliable, room for two kids, keep costs down" — until they mention, almost as an aside, that they live on a dirt road that floods every spring. That's the **binding constraint**, and everything else is secondary. Frontend briefs read exactly the same way: stated goals are vague ("fast, reliable, easy to maintain"), and the binding constraint is usually buried in a subordinate clause or never stated because it lives in someone's head as obvious.

**Teaching**

Every requirement traces to one of four **sources**: **users** (what the person needs, often understated because PMs assume it), **business** (time-to-market, conversion, SEO, compliance — frequently disguised as technical requirements), **team** (what the engineers can actually build and maintain given size/skill/runway — the most politically suppressed category), and **platform** (existing infra, CDN, auth system, design system — these show up as neutral-sounding "we use X" statements that are often quietly load-bearing).

Separate **functional requirements** ("users can filter by date range") from **quality attributes** — how well the system does something: performance, accessibility (WCAG level), security, operability, maintainability, time-to-market. Each is a dimension a solution can be better or worse on, and the criteria sheet forces you to name which apply and how much they matter relative to each other.

Weighting isn't about scoring technologies yet (that's Level 3) — it's forcing stakeholder clarity about what wins when things trade off. Use three tiers: **must-have** (binding constraint — a true gate, with a concrete failure mode if violated, like "we fail the security audit"), **should-have** (primary criterion — solutions that miss it must justify why), **nice-to-have** (secondary — sacrificed first). Numerical weights are fine but create false precision; the tier conversation is where the value lives.

The **binding constraint** is the one must-have that eliminates the most candidate solutions regardless of how well they score elsewhere — "must render in under 200ms on 3G" rules out a pure SPA no matter how nice everything else about it is. It's usually the last thing mentioned in the brief, or stated as a neutral fact ("we're deploying to AWS GovCloud") that the person stating it doesn't realize is binding.

Two traps corrupt criteria sheets before you start: **inherited assumptions** (carried forward from a past project, never revisited — test with "what happens if we ignore this?"; if the answer is "nothing," it's an assumption, not a requirement) and **resume-driven preferences** (an engineer wants to use/learn a tool — test with "who benefits if we choose this?"). Neither is automatically wrong, but both must be labeled, not smuggled in as requirements.

Workflow: collect the raw brief → highlight every statement implying a preference/requirement/deadline/platform fact → tag each with its source → translate each into a criterion with a name, source, threshold, measurement method, and weight tier → challenge every must-have with "what's the actual consequence of missing this?" → find and circle the binding constraint → prune assumptions and preferences → share the sheet with stakeholders for confirmation, not consensus.

Common failures: listing criteria without weighting them (produces unresolvable arguments later); treating "we use X" as automatically binding rather than a platform cost with a real switching-cost estimate; accepting fuzzy thresholds ("fast" means different things to different people — every criterion needs a number and a measurement method someone outside the room could run); missing a binding constraint because it was stated as a neutral fact; building the sheet alone instead of getting review; letting a nice-to-have get silently promoted to must-have under deadline pressure.

**Prove it:** Write a weighted criteria sheet for one concrete project — each criterion with a weight, a source, and how it would be measured — and identify the single binding constraint.

---

## Level 3 — The Evaluation Method: Comparing Options, Not Vibes

**Capability:** Run a repeatable evaluation loop — enumerate options including "do nothing" and "buy," score against weighted criteria, name the riskiest assumption, spike it, reason about second-order effects, and write an explicit rationale.

**Cluster: The repeatable evaluation loop**

Human brains are bad at comparing multiple options against multiple criteria simultaneously — we anchor on the first option, over-weight what's easy to quantify, and confuse familiarity with fitness. "We use Next.js because everyone uses Next.js" is the availability heuristic wearing an engineering costume. The evaluation method doesn't eliminate bias; it makes it visible enough to catch.

**Teaching**

The loop has five moves: (1) enumerate viable options, always including **"do nothing"** (keep the current approach — it has real costs and benefits; omitting it makes the whole comparison dishonest) and **"buy"** (a library/hosted service that solves this so you don't build it — skipping this is how teams build undifferentiated infrastructure); (2) score each option against your Level-2 weighted criteria; (3) name your riskiest assumption; (4) spike it; (5) write a short rationale.

A **decision matrix** (rows = options, columns = weighted criteria) is valuable not for the number it produces but because filling it in forces you to be explicit about what you're optimizing for and to notice which cells you filled in quickly (you knew) versus slowly (you were guessing). Tag every cell's evidence quality: **[K]nown** (measured or direct production experience), **[I]nferred** (a case study, documented behavior, a credible teammate's past experience), or **[A]ssumed** (no real evidence — your gut). The evidence-tag column is more valuable than the scores themselves; it shows you where your confidence actually lives. After computing weighted totals, if more than two high-weight cells are tagged [A], you don't have a decision yet — you have a list of things to find out.

A **spike** is a time-boxed (typically 4 hours to 2 days — anything longer is a prototype, not a spike) experiment that answers exactly one falsifiable question with a yes/no and supporting evidence. It converts your riskiest [A]-tagged, high-weight cell into a [K] before the cost of being wrong gets paid in production. Write the pass/fail criterion *before* you start; if you can't state a binary outcome, you haven't scoped it tightly enough.

Every comparison also has a **ghost option** — the second-order effect that no candidate makes explicit. A rendering-strategy choice is also a deployment-topology choice, a caching-model choice, a team-skill-requirement choice. Spend twenty minutes per top candidate asking "what else does choosing this commit us to that isn't in the matrix?" If you find something expensive and not yet reflected in your criteria, add it as a row and re-score.

The output is a four-to-six sentence **rationale**: what you chose, what the top competitor was and why it lost, what your riskiest assumption was and how the spike resolved it, and what conditions would make you revisit. Write it *before* implementation starts — a rationale written after the fact is a justification, not a decision record, and the alternatives you didn't pick get conveniently forgotten.

Common failures: **false precision** (trusting the weighted total when the underlying scores are mostly [A] tags); **criteria gaming** (adding or reweighting a criterion after seeing scores, specifically to make your preferred option win — lock weights before scoring); skipping "do nothing" (comparing new options only against each other, never against the honest status quo); letting spike scope creep into a week-long prototype; writing the rationale retroactively; ignoring second-order effects because the matrix "doesn't have a column for that"; and running this whole heavyweight loop on decisions that are actually cheap and reversible (gate the method on reversibility — Level 4 tells you how).

**Prove it:** Run a full option comparison for one real decision end to end: options table scored against the Level-2 criteria, a named riskiest assumption, and a spike plan to test it.

---

## Level 4 — Reversibility, Blast Radius, and Decision Records

**Capability:** Classify every decision as a one-way or two-way door, estimate blast radius across surface area / coupling / external commitment, and write honest, durable ADRs with revisit triggers.

**Cluster: One-way vs two-way doors**

Jeff Bezos's 2015 framing: **Type 1 decisions** (one-way doors — expensive to reverse) deserve deliberation; **Type 2 decisions** (two-way doors — cheaply reversed) should be made fast and revisited freely. Treating every decision like a one-way door produces paralysis; treating every decision like a two-way door produces silently accumulating irreversible debt that eventually forces a rewrite.

**Teaching**

A **two-way door** is localized (lives in one file/module), mechanically reversible (no public contracts, stored data, or consumer dependencies to unwind), and the cost of *delaying* the decision usually exceeds the cost of a wrong pick. A **one-way door** is load-bearing (constrains many other decisions), requires migration to reverse (converting data, rewriting contracts, touching large surfaces), and a wrong choice costs weeks-to-months, not hours.

**Blast radius** is estimated along three axes: **surface area** (how many files/modules/services encode the decision — a URL scheme's surface area is your entire product: every link, every redirect, every sent email), **coupling** (how many other decisions this one forces or forecloses), and **external commitment** (public contracts — API routes, shared URLs, cookie names — that require coordination outside your codebase to change). The dangerous combination is low reversibility *plus* high blast radius; that's the quadrant that sinks projects. Plot decisions on a 2×2 (reversible/irreversible × small/large blast radius) to decide rigor: irreversible+wide → full evaluation method + ADR; reversible+wide → deliberate but not agonizing, document so reversal is mechanical; irreversible+small → pick carefully, lightweight record; reversible+small → decide in fifteen minutes, no ADR.

An **ADR (Architecture Decision Record)** — Michael Nygard's 2011 format — captures Context (the situation and constraints that forced the choice, written as a snapshot in time), Options considered (each with real pros/cons — not padded, not omitted), Decision (one sentence + reasoning naming which criteria tipped it), and Consequences (what it enables, what it constrains, what you're accepting, and critically, a **revisit trigger**: a specific measurable condition — "if catalog exceeds 50,000 SKUs," not "if it doesn't scale" — that signals the decision should reopen). ADRs live versioned in the repo (`docs/adr/`), numbered sequentially, never deleted — superseded ADRs get their status updated and link forward.

Common failures: labeling everything two-way to move fast, then discovering six months later the product rests on undocumented irreversible choices nobody remembers the reasoning for; documenting the decision but not the rejected options (a future engineer can't tell if the original reasoning still holds); writing cons as soft hedges ("adds some complexity") instead of concrete costs; setting no revisit trigger, so the ADR calcifies into cargo-cult architecture; confusing blast radius with implementation difficulty (a technically trivial URL-slug format choice can have enormous blast radius because it's baked into every indexed page and marketing email); and filing ADRs somewhere nobody will ever find them.

**Prove it:** Classify three decisions from your app as one-way or two-way doors with blast-radius estimates, then write a complete ADR for the most irreversible one.

---

## Level 5 — The Ship-Faster-vs-Harden Dial

**Capability:** Treat every decision as a dial rather than a binary; make and defend an explicit MVP cut with a tracked debt ledger, or the hardened version, based on runway, blast radius, team capacity, and observability — and know when the answer is "don't build it."

**Cluster: Treating every decision as a dial, not a binary**

A track car's stiff suspension and a luxury sedan's soft one are both *deliberate* — the mistake is running the wrong suspension for the road you're actually on, or worse, not knowing which one you installed. Every architecture choice has a **ship-faster** position (minimum viable, deferred hardening) and a **hardened** position (resilience, observability, security, testing, operability) and neither is inherently irresponsible — what's irresponsible is picking one without reading the constraints, or forgetting to track what was deferred.

**Teaching**

Ward Cunningham's technical-debt metaphor is precise: borrowing time now with the explicit intent to repay later. **Deliberate debt** is named (you can state the shortcut and its cost), bounded (you know the blast radius if it's never paid), and tracked (findable by a future maintainer). **Reckless debt** has none of these properties — it's not faster in the long run, it's just hidden, and you'll pay it with interest on a schedule you don't control.

Four inputs set the dial position, and naming them turns a gut call into a defensible one: **runway/reversibility** (how long does this code need to survive? — connects directly to Level 4: two-way doors can stay soft, one-way doors deserve hardening even at the MVP stage because the fast cut's cost compounds); **blast radius** (what's the worst realistic failure? — sets a floor on hardening that no amount of runway pressure overrides, e.g. an un-rate-limited payment endpoint); **team/carrying cost** (a sophisticated solution only one engineer understands is a trap the moment they leave — complexity has ongoing maintenance cost regardless of how fast it was to build); **observability and recovery speed** (a fast cut in a well-instrumented system that can detect-and-rollback in minutes is much safer than the identical cut with no telemetry and hours-long detection).

The **debt ledger** is what makes fast cuts safe rather than reckless: each entry names what was deferred, why, the cost if unpaid, and — non-negotiably — a **pay-down trigger**: a concrete observable event (a user count, an incident, a milestone), not a wish like "when we have time." Without the trigger, "later" never arrives.

There's a third, under-used dial position: **don't build it at all.** If you're about to hand-roll auth because the timeline doesn't allow a secure implementation, the right move is usually Auth0/Clerk/Supabase Auth, not a fast, insecure version of your own. Ask "does this need to be our code?" before reaching for the dial.

Workflow: name the decision and its blast-radius sentence → write the hardened version first (if you can't describe "done well," you don't know what you're deferring) → write the fast cut explicitly, itemized, not just "it's simpler" → score against the four inputs → choose a position and write the one-paragraph rationale → write the debt ledger entry with its trigger.

Common failures: naming a fast cut with a vague pay-down condition ("when we have time" = never); treating blast radius as uniform across domains (auth/payments/deletion are not the same risk class as date formatting); writing a "hardened version" that's textbook-aspirational rather than something your team could actually build in finite time; hardening for social proof rather than real risk (Zod + strict TypeScript + Chromatic on a 30-day landing page is theater, not risk management); confusing a chosen fast cut with an undiscovered bug (debt is chosen before the code ships; a bug is a failure mode you didn't know about); and forgetting the "don't build it" option entirely.

**Prove it:** Take one decision and write both versions explicitly — the ship-faster cut with a tracked debt ledger entry, and the hardened version — plus a written rationale for which position the current constraints justify.

---

## Level 6 — Rendering and Delivery Strategy

**Capability:** Treat CSR, SSR, SSG, ISR, streaming, and islands as points on a spectrum, articulate hydration cost and edge-vs-origin tradeoffs, and match rendering mode to content volatility and audience — spelling out the ship-fast default and hardened variant.

**Cluster: CSR, SSR, SSG, ISR, streaming, and islands as a spectrum**

Think of a printed newspaper (production paid once, distribution nearly free, can't be updated after the trucks leave) versus a diner printing fresh menus daily versus a waiter describing specials verbally at your table (fully dynamic, fully personalized, but work-per-diner). Rendering strategy is exactly this spectrum, and the mistake is inheriting whatever your framework defaulted to instead of choosing deliberately.

**Teaching**

**CSR** ships a near-empty shell plus a JS bundle; the browser builds the DOM. FCP and TTI are both late; SEO needs extra tooling; but the server is nearly stateless. Fits authenticated dashboards where SEO doesn't matter and the load cost is paid once per session. **SSR** renders complete HTML per request, giving early FCP, then hydrates. Fits frequently-changing or per-request-personalized content. **SSG** pre-renders everything at build time to static files served from a CDN — the lowest possible TTFB, zero server, but content is frozen until the next build; build time grows with page count (a 100k-page site at 5s/page is 138 hours — the fix is ISR or incremental builds, not "don't use SSG"). **ISR** (Next.js) sits between: pages are statically served but individually re-generated in the background after a TTL or on-demand webhook — the performance of static with eventual freshness. **Streaming SSR** sends HTML in chunks as it's ready (React 18 Suspense) so fast parts of a page aren't blocked behind slow ones — improves perceived performance even when raw latency doesn't change. **Islands architecture** (Astro) ships mostly-inert static HTML with only specific interactive regions hydrated — dramatically less JS for content-heavy pages with isolated widgets.

**Hydration** — re-executing your component tree on top of already-delivered server HTML to attach event listeners — is a hidden tax that scales with bundle size, tree depth, and serialized data payload. Full hydration means a real "double render" cost; **partial hydration** (islands) and **progressive hydration** (defer below-the-fold hydration until scroll) exist precisely to pay only the hydration cost you actually need. A common trap: SSR improves FCP but does nothing for TTI if your JS bundle still takes 4 seconds to parse on a mid-range phone — measure them separately.

**Edge vs. origin** matters as much as *how*: an origin server in us-east-1 costs a Tokyo user 150–250ms of pure network latency before rendering even starts; edge compute (Cloudflare Workers, Vercel Edge) runs close to the user (often <30ms) but constrains the runtime (no arbitrary Node.js, limited filesystem, and — critically — most databases don't replicate to every edge PoP, so a fast edge-to-user leg can be undone by a slow edge-to-database leg).

The two master inputs before touching any framework: **content volatility** (never/rarely → SSG; scheduled → SSG/ISR; continuous-not-per-user → SSR/ISR with short TTL; per-request-per-user → SSR/CSR) and **audience** (public + Google-indexed → SSR/SSG for SEO; authenticated-only → CSR is fine; mobile-first/low-bandwidth → minimize JS via SSG+islands). These two almost always point you at a region of the spectrum before you score anything.

Common failures: picking the strategy because "we're a Next.js shop" instead of running the method first and letting the strategy drive the framework; treating ISR as a free lunch when it's really a distributed staleness window (fine for a nightly-updated catalog, a bug for live pricing); ignoring hydration cost on "SSR" pages and being baffled that FCP improved but TTI didn't; SSG on huge catalogs with no build-time strategy; serving SSR from one region for a global audience (SSR fixes compute-per-request, not network distance — that needs a CDN or edge); mixing rendering modes per route without documenting the routing contract, so someone accidentally adds `getServerSideProps` to what was meant to be a static page; and assuming React means "hydrate everything" when islands/partial hydration are available in the same ecosystem.

**Prove it:** Produce a decision record selecting a rendering strategy for a given app profile, scored against criteria, with the ship-faster default and the hardened variant both spelled out and the perf/cost consequences named.

---

## Level 7 — Framework, State, and Data Boundaries

**Capability:** Evaluate framework, state architecture, and data-fetching as one coupled system bounded by a performance budget; place every piece of state correctly on the local→lifted→context→store→server-state spectrum; design cache/invalidation rules explicitly.

**Cluster: Three tightly coupled choices evaluated together**

Renovate a kitchen: pick cabinets first because you like the style, then discover the fridge doesn't fit the cabinet run, then discover the appliance layout needs a load-bearing wall moved. Frontend teams do this constantly — pick React because everyone knows it, bolt on Redux when props get messy, bolt on React Query when the Redux thunks for server data become unmaintainable — and end up with three state systems that barely know about each other and a bundle that takes four seconds to parse on a mid-tier phone. **Evaluate performance budget first, framework second, state/data strategy third — in that order.**

**Teaching**

The coupling runs through four concrete mechanisms. First, **state primitives are framework-specific** (`useState`/context/`useTransition` in React vs. signals in Solid vs. stores in Svelte) — if you need optimistic updates with rollback, you need to know your framework supports that pattern before you commit to a fetching strategy. Second, **server state modeled as client state doubles your consistency problem**: put a fetched order list in a Redux slice and you now have two sources of truth (the database and the slice) that you must manually keep in sync on every mutation, every invalidation, every remount — typically 30–50% of a team's state-management code, and still done imperfectly. Third, **bundle size is a forcing function**: a 200KB compressed budget doesn't fit React+Router+Redux+React Query plus your app code — the budget has to be set *before* you assemble the stack, not discovered as a violation afterward. Fourth, **code-split boundaries aren't free** — every dynamic `import()` is a waterfall (fetch→parse→execute→render), and a route-split on a slow network can be a 1–3 second blank screen you need to design a loading state for.

**State placement** is a spectrum, not a binary: **local** (`useState` — a UI toggle, one consumer), **lifted** (prop-drilled to a common ancestor — sibling coordination, small trees), **context** (stable, low-frequency, ambient values like theme/locale/auth-identity — misusing it for high-frequency state causes excessive re-renders), **client store** (Zustand/Jotai/Redux — genuinely client-owned shared state: wizard step, selection, optimistic UI), **server state** (TanStack Query/SWR/Apollo — anything fetched from a server and subject to staleness). The rule: **state lives at the lowest point in the tree where all its consumers can reach it**; the most common mistake is putting server data in a client store, the second most common is lifting everything into a global store "in case we need it later."

The **server-state trap**, concretely: cancel an order without a server-state library and you must manually update the Redux slice, handle optimistic rollback yourself, notice that another tab's cancellation left your store stale, and decide on remount whether to trust stale data or refetch and show a loading flash. A server-state library gives cache invalidation, automatic deduplication of simultaneous requests, and first-class optimistic updates with rollback as reusable, tested primitives instead of hand-rolled reducer logic.

A **performance budget** ("TTI < 3s on a Moto G4 on 4G") translates into a JS-parse-and-execute ceiling (roughly 300–500KB uncompressed for that target) that rules out heavy stack combinations unless you code-split aggressively — or, for a strict budget, points you toward near-zero-runtime frameworks (Solid ~7KB, Svelte near-zero) or a zero-JS approach entirely. For an internal tool on corporate laptops, the budget is permissive and React+Redux Toolkit+TanStack Query is fine. The budget is a constraint, not a preference — if the stack doesn't fit, you change the stack, not the budget.

Workflow: anchor the performance budget (target device, target metric, KB ceiling) → inventory every piece of state a concrete feature needs (what is it / who owns it / does it originate server-side / how often does it change) → place each on the spectrum via the decision tree (originates from a server? → server-state library; else consumed by >1 tree and stable/ambient? → context; else shared but volatile? → client store; else siblings in a small subtree? → lift; else → local) → design the cache contract per query key (stale time, what invalidates it, optimistic-update path with explicit rollback) → map code-split boundaries and their estimated sizes → *only then* select the framework against the budget (runtime size, ecosystem tax once routing/state/data libraries are added, hiring/longevity) → validate the whole thing coheres (does the framework support your placement decisions? do your stale-times survive your code-split boundaries without a loading flash on every navigation?).

Common failures: choosing the framework before the budget; modeling server state as client state (the Redux-slice-with-`FETCH_ORDERS_SUCCESS` pattern — correct in a pre-2020 era, wrong now); a global store for everything "for consistency"; cache invalidation by intuition instead of a written table (a new mutation gets added and someone forgets to invalidate the right query key); code-splitting at the wrong granularity (either one 800KB bundle or dozens of tiny waterfall-inducing chunks); optimistic updates with no explicit `onError` rollback; and ignoring framework lock-in within the ecosystem itself (the router and the rendering model are their own one-way doors, separate from the framework choice).

**Prove it:** Design the state-and-data architecture for a non-trivial feature: a diagram of where each piece of state lives and why, the fetching/caching strategy with invalidation rules, and a stated performance budget the framework choice must respect.

---

## Level 8 — Styling and Design System: Build vs Buy

**Capability:** Evaluate styling strategy (runtime CSS-in-JS vs zero-runtime vs utility-first) on runtime cost, SSR compatibility, and theming ergonomics; evaluate a design system's total cost of ownership and governance burden; know when adopting an off-the-shelf system is the staff-level move.

**Cluster: Styling strategy as an architecture choice**

A restaurant needs plates. Commission a ceramicist (perfectly branded, six months, $40,000) or buy from a supplier (functional, $800, available tomorrow) or buy-and-brand (a middle path). Most restaurants correctly buy plates; a rare few (Per Se, Noma) commission ceramics because the plate *is* the experience and they can maintain it. Most restaurants that commission plates regret it within a year. Design systems and styling strategies work the same way: the question is never "what's ideal in a perfect world" but "what's the minimum governed system that lets us ship at our scale without a dedicated design-system team?"

**Teaching**

Styling sits on two orthogonal axes: **when** styles resolve (runtime vs. compile time) and **how** they're expressed. **Runtime CSS-in-JS** (styled-components, Emotion) gives full dynamic theming and colocation but costs JS parse time (~15–30ms of scripting on low-power Android before any paint), style recalculation on theme change, and real SSR/hydration complexity — the server must serialize the stylesheet into the HTML or you get a flash of unstyled content; it's flatly incompatible with React's streaming render (`renderToPipeableStream`) in some implementations. **Zero-runtime / compiled CSS-in-JS** (vanilla-extract, Linaria, Panda CSS, StyleX) keeps the CSS-in-JS authoring feel but extracts to static `.css` at build time — no runtime engine, full SSR/streaming compatibility — at the cost of losing arbitrary-JS-expression-driven dynamic styles (you fall back to CSS custom properties for theming). **Utility-first** (Tailwind) composes atomic classes directly in markup, tree-shaken to only what's used — near-zero unused CSS, predictable specificity, excellent SSR compatibility, no runtime — at the cost of markup verbosity and a token layer that lives in config rather than CSS variables. **Plain CSS/CSS Modules** is underrated: zero runtime, full SSR compatibility, no special tooling, and a well-structured cascade can be highly maintainable.

Separately, decide *what you build*: **build from scratch** (every component, your own token schema, your own a11y, your own docs — 12–36 person-months before production-grade, before maintenance); **adopt headless/unstyled primitives** (Radix UI, React Aria, Ariakit — fully accessible, keyboard-navigable behavior with zero visual opinion, so you bring your own styling — the standard move when you need bespoke visuals but can't reimplement focus-trapping and ARIA from scratch); **extend a pre-styled library** (shadcn/ui on Radix, Chakra, Mantine, Ant Design — ship a polished UI day one, but risk the **escape-velocity problem**: once your product diverges from the library's opinions, you fight its CSS specificity on every feature); **adopt a full design system** (MUI, Spectrum — fine for low-differentiation internal tools, wrong for a consumer product where the UI *is* the brand).

**Total cost of ownership** is the staff-level framing — not "how long to build v1" but "what does this cost to maintain over three years, including everything indirect." Bespoke systems hide cost in ongoing a11y audits, doc maintenance, consumer migration friction on API changes, and design-engineer sync overhead per new component (commonly underestimated 2–4x on initial build alone). Adopted systems hide cost in upstream breaking-change migrations (major version bumps are routinely multi-week efforts at scale), the escape-velocity tax, and shipping a library you only use 30% of if it can't tree-shake.

**Governance burden** is the hidden weight of "build" that teams systematically underweight: a design system is a *product* with a release cadence, a deprecation policy, a contribution model, and someone who owns accessibility — not a library you write once. If you can't name the owner, release cadence, and breaking-change communication plan before you start, you're building a component dumping ground with no owner, not a design system.

Workflow: establish non-negotiables (SSR/streaming required rules out most runtime CSS-in-JS; bundle budget rules out heavy engines; a11y compliance level rules out untested primitives) → map visual-differentiation need (does the UI need to look like *us*, or just work well?) → estimate real TCO in person-weeks per option, honestly (if you've never built a fully accessible Select with keyboard nav, budget two weeks for that component alone) → name the required governance model for any "build" option → run the reversibility filter (styling strategy is a one-way door — migrating a large codebase off runtime CSS-in-JS is multi-month with no automated path) → make the call and write the decision record with the TCO comparison and revisit triggers.

Common failures: conflating "we have a component library" with "we have a design system" (the latter requires governance; the former is just reusable code); choosing styling strategy on developer-experience feel alone, discovering the SSR incompatibility six months into a streaming migration; building a design system with no dedicated team (it will always lose to feature-work deadline pressure and fragment into N variants of Button within 18 months); adopting a full pre-styled library for a product needing high visual differentiation and then fighting it with `!important` everywhere; attempting a big-bang styling migration instead of "migrate on touch" with a tracked kill-date; overcomplicating theming with a JS engine when CSS custom properties toggled by a `data-theme` attribute would work with zero runtime cost and every styling strategy; and treating accessibility as a post-launch phase (budget it into the TCO explicitly — headless primitives make it the default rather than the retrofit).

**Prove it:** Write a build-vs-buy decision record for a design system plus a styling-strategy choice, including a total-cost-of-ownership comparison and the ongoing operational/governance burden of each option.

---

## Level 9 — System Boundaries: Monolith, Micro-Frontends, and Where Auth Lives

**Capability:** Reason from first principles about the highest-blast-radius structural decisions — place system boundaries by team topology (not by trend), and place auth by threat model and session-management strategy (not by tutorial default).

**Cluster: The highest-blast-radius structural choices**

One kitchen feeds every table when a restaurant opens — the head chef knows every ticket, expediting is a conversation. As it grows, stations (sushi, raw bar, dessert) start finishing plates independently; now you need a shared pickup window, a routing signal for whose ticket is whose, a shared check system, and rules about cross-contamination. When it works, it's extraordinary; when the dessert station changes its ticket format without telling the sushi bar, service grinds to a halt at 7pm Saturday. **Split when teams are already split. Don't split to solve a coordination problem — you'll create three new ones.**

**Teaching**

**Conway's Law** (Melvin Conway, 1968) isn't a warning, it's physics: you cannot sustainably build a boundary that cuts across a team boundary, because every touch of that seam demands coordination, and coordination that's slow enough gets shortcut, and the seam rots. The **Inverse Conway Maneuver** (Team Topologies, Skelton & Pais) says: if you want a target architecture, reorganize the teams to match it first, then let architecture follow — most architects get this backwards, drawing the diagram and then complaining teams don't fit it.

Composition sits on a spectrum, not a binary: **monolithic SPA** (one deployable, one pipeline, low ops cost, high coordination cost as team count grows); **route-level code splitting in one shell** (often mis-marketed as micro-frontends — it's really a modular monolith with dynamic imports; good for 2–4 teams on one product); **build-time composition via versioned packages** (independent authoring, shell still must rebuild to pick up changes — decouples ownership without decoupling deploy cadence); **runtime composition via Module Federation** (Webpack 5+/Vite/Rspack — a host consumes remotes resolved at runtime, true independent deployability, at the price of runtime version-negotiation risk, a fetch-the-manifest-first load cost, and a genuine distributed-systems problem in the browser: a remote can be down or at the wrong version); **iFrame composition** (hard sandbox, postMessage-only communication, poor performance — right for strict tenant isolation, rarely right for a first-party split); **edge-side/server-driven assembly** (the shell is assembled at the edge or a BFF from independent upstream fragments — the browser never knows about the split, solving the version-mismatch problem at the cost of server infrastructure).

The operational tax of any split is real and permanent: a contract to maintain (the host/remote interface is now a public API — break it silently and you break production), a new failure mode (a remote failing to load needs loading/error/fallback states you previously didn't), an observability gap (a remote's error shows up in the host's tracker with a differently-minified stack trace), a shared-dependency problem (two Reacts loading because version ranges didn't overlap — extremely hard to diagnose), and deployment choreography (ordered deploys become a full-time job past a handful of remotes). **The break-even point is roughly three-plus teams, each on independent cadences, each owning a genuinely distinct product surface, each willing to invest in shared infrastructure.** Below that, a modular monolith with strong internal boundaries wins.

**Auth placement** is one of the highest-stakes decisions on the board because authentication ("who are you") and authorization ("what can you do") can be placed separately and each placement carries a different threat model. **Client-only auth** (JWT decoded/checked in the browser) is not enforcement — JavaScript is attacker-controlled territory, DevTools can delete a route guard, and an XSS bug can exfiltrate a token straight out of `localStorage`; it should only ever be UX polish layered on top of real server-side enforcement. A **BFF with HttpOnly session cookies** is the most defensible model for first-party apps: the browser holds a cookie it cannot read, so XSS can't exfiltrate what JavaScript can't access, and CSRF is mitigated via SameSite — the cost is needing a server layer at all. **Edge middleware auth** validates a session before the origin is even hit, pushing enforcement geographically close to the user — great for protecting whole route prefixes and fast redirects, poor for fine-grained authorization requiring database lookups. **API gateway auth** solves backend enforcement (never trust the client for authorization) but doesn't solve where the frontend safely stores its token. The practical composite most apps land on: HttpOnly cookies via a BFF or auth proxy, validated at the edge for fast redirects, enforced again at every API call, with client-side checks reserved for UX only.

In a micro-frontend split, auth becomes a composition problem too: a **shared auth service issuing a root-domain-scoped HttpOnly cookie** (cleanest — every remote validates independently, no cross-remote messaging needed) beats **shell-owned auth passed via props/context** (the shell becomes a single point of failure the whole app blocks on) beats **per-remote auth** (users log in repeatedly — almost always wrong for anything presenting as one product) — with **SSO via identity federation** (Okta/Auth0/Azure AD, each remote validating independently against a JWKS endpoint) as the mature-org answer.

Workflow: map the actual team topology before touching any architecture diagram (who owns what surface, what cadence, what current friction) → identify natural seams (a line where ownership, cadence, and minimal well-defined cross-seam state all align — if no such line exists, you have a monolith needing better module boundaries, not an MFE problem) → price the split explicitly (contract versioning, new failure modes, shared-dependency matrix, deployment choreography, observability) → price the alternative of just improving module boundaries in the monolith (cheaper for most teams up to ~40 engineers on one product) → apply the reversibility test (a runtime-composition MFE split is a one-way door — recombining remotes later is a multi-quarter project) → site the auth model explicitly → write the boundary decision record with team topology as a first-order input, not a footnote.

Common failures: splitting because it "feels like the right scale" rather than because teams are already split (size is not the criterion — team topology is); storing tokens in `localStorage` (XSS-exploitable by any script on the page, including third-party analytics and chat widgets); a platform team owning a shell that product teams must file tickets against, replacing a release-train bottleneck with a ticket-queue bottleneck; ignoring shared-dependency version drift between remotes; enforcing auth only client-side; and drawing the MFE split before the host/remote contract is defined at all.

**Prove it:** Produce a boundary decision record that places auth and chooses a composition model (monolith/MFE/federation) justified primarily by team topology and blast radius, with the operational cost of the split made explicit.

---

## Level 10 — Architect-Level Judgment: Sequencing, Defending, and Revisiting the Whole Portfolio

**Capability:** Compose all individual decisions into one coherent architecture whose dial positions reinforce each other; sequence by reversibility and dependency; defend the whole with evidence to skeptical stakeholders; set measurable triggers to revisit the portfolio honestly as reality shifts.

**Cluster: Composing individual decisions into a coherent architecture**

A jazz ensemble: each musician's individual choices (tempo, phrasing, volume) can be locally excellent, but mastery is listening to each other so every choice serves the whole. A drummer playing complex patterns against a pianist's sparse chords isn't demonstrating skill — they're demonstrating a failure to listen. Every earlier level in this guide taught one instrument in isolation; this level is learning to conduct the ensemble.

**Teaching**

Decisions are never actually independent: rendering strategy constrains framework choice (heavy streaming SSR eliminates frameworks with poor server-side stories); framework constrains state/data design (React's unidirectional flow makes some patterns awkward that a signals-based framework wouldn't be); state design constrains styling (headless-UI components that own their own state need a styling layer that coexists with that encapsulated logic); styling and framework together constrain the monolith-vs-MFE call (a shared runtime CSS-in-JS injection order across independently-deployed remotes is an invisible coupling that shows up as z-index wars and flash-of-unstyled-content in production); system boundary constrains auth placement (split into MFEs or a multi-service backend and a single Next.js middleware auth check no longer works — you now need a gateway or shared session service); and **all of it is constrained by org structure**, because Conway's Law applies to the whole portfolio, not just the boundary decision — your framework choice is a team interface, your state model is a coordination protocol, your design-system governance is an organizational decision wearing a technical disguise.

The portfolio has a **topology**: decisions differ in reversibility (Level 4) and in how many other decisions they constrain. The canonical failure — "we have to rewrite everything" — comes from violating the natural dependency order: picking a high-coupling, one-way-door decision (framework) before clarity exists on what constrains it (rendering requirements), then discovering months later the chosen framework can't do SSR well when SEO suddenly matters. **The correct sequence, most-constraining/least-reversible first:** org structure and team topology → system boundary → auth placement → rendering strategy → framework → state and data design → styling approach → design system build-vs-buy. Evaluate *within* each layer with the Level-3 method, but get the *order* right first.

**Dial coherence** (Level 5's dial, applied to the whole set): a coherent portfolio's dial positions cluster around one shared **center of gravity** — two or three criteria and constraints that most decisions can be explained by reference to ("we're an early-stage B2C app optimizing perceived performance and iteration speed" is one center of gravity; "we're a regulated fintech optimizing audit traceability and WCAG AA, with velocity secondary" is a different one). A portfolio where rendering is dialed to maximum robustness, framework to maximum velocity, state design back to maximum robustness, and styling to maximum velocity is *incoherent* — it can't be explained in one sentence, reviewers sense it even without articulating why, and its maintenance burden ends up higher than either a fully-robust or fully-velocity portfolio would produce.

**Revisit triggers, not review schedules.** "We'll revisit the framework choice in Q3" is almost always wrong, because decisions should reopen when *conditions change*, not when a calendar date arrives. A trigger is a specific, measurable condition ("revisit the monolith boundary when any single team owns more than 40% of the surface area"; "revisit CSR if organic search becomes a top-3 acquisition channel"; "revisit the buy-vs-build design system call if our Radix customization patch set exceeds 2,000 lines") written at decision time by the person with the most context, so future maintainers inherit the trigger without reconstructing the reasoning. When a trigger fires, rerun the full Level-3 evaluation method fresh — the original choice may survive, or it may not; either is fine, because the point is deliberate revisiting instead of crisis-driven rewriting.

Workflow for the capstone dossier: (1) write three sentences establishing the center of gravity — what's optimized for, what's non-negotiable, what's explicitly deprioritized; (2) enumerate every decision domain in topological order, one sentence each, which surfaces conflicts immediately; (3) write a one-page ADR per decision (context, options, decision, **dial position**, revisit trigger); (4) audit the full stack for coherence — for every adjacent pair, does the later decision respect the earlier one's constraints, do dial positions cluster, are triggers actually measurable?; (5) name the single **highest-risk assumption** in the whole portfolio — the one that, if wrong, forces the most decisions to reopen simultaneously — stated plainly rather than hidden, because naming it builds reviewer trust rather than undermining it; (6) write a two-to-five-minute spoken **defense narrative**: center of gravity (30s) → the most irreversible decisions in topological order and why (60–90s) → the highest-risk assumption and its trigger (30s) → an explicit invitation for objections, naming where you expect pushback and what would change your mind (30s); (7) publish the dossier alongside the code, wire the triggers into your actual monitoring/OKR tooling, and when a decision changes, update its ADR in place rather than starting a fresh document — preserve the history.

Common failures: defending specific choices instead of the reasoning behind them (a reviewer challenging your framework pick should meet criteria and tradeoffs, not defensiveness — if you can't say what would change your mind, you're defending a choice, not a position); scattered dial positions with no coherent story (reviewers sense incoherence even unarticulated); revisit triggers that are feelings, not metrics ("when the codebase gets too complex" is not monitorable — "when time-to-first-PR for new engineers exceeds 3 weeks" is); writing ADRs after the team already committed, turning them into archaeology that omits the seriously-considered alternatives; treating the dossier as a one-time artifact instead of a living document someone owns; and topology inversion — picking the exciting, concrete decision (framework) before the org-structure and system-boundary clarity that should have constrained it.

**Prove it:** Write and defend a complete architecture decision dossier for a real or realistic product — coherent decisions across every domain, each with dial position, ADR, and a named revisit trigger — and present its rationale as you would to an architecture review.

---

## Glossary

**ADR (Architecture Decision Record)** — A structured document capturing one significant decision: context, options considered, decision, consequences, and a revisit trigger; versioned alongside the code it governs, numbered sequentially, never deleted (only superseded).

**Architecture decision** — A choice about structure, technology, or constraints that is expensive to reverse and shapes all subsequent work; the distinguishing quality is that it creates path dependencies.

**Auth placement** — The layer responsible for enforcing authentication/authorization: client, edge, BFF, or API gateway. Determines latency, security surface, and which teams can change it.

**Backend for frontend (BFF)** — A server-side adapter purpose-built for a specific frontend client; aggregates, reshapes, and secures data, and can own the session so tokens never reach the browser.

**Binding constraint** — A requirement that eliminates an entire class of solutions before evaluation begins, regardless of how well those solutions score elsewhere.

**Blast radius** — The maximum scope of harm if a decision turns out wrong, estimated across surface area, coupling, and external commitment.

**Build vs buy** — Whether to construct a capability in-house or adopt an existing library/SaaS/OSS solution; "buy" trades customization for speed, "build" trades time for exact-fit control.

**Bundle budget / performance budget** — A hard ceiling on JS/CSS payload (or a broader metric like TTI/LCP) that triggers a build failure or review gate if exceeded; a forcing function against silent performance decay.

**Cache invalidation** — Marking cached data stale or removing it so fresh data is fetched; notoriously hard because the system must know when, which, and who without over- or under-invalidating.

**Client-side rendering (CSR)** — Server sends a mostly-empty shell; the browser executes JS to construct the DOM. Simple deployment, slow FCP, poor SEO without extra tooling.

**Code splitting** — Dividing a JS bundle into chunks loaded on demand rather than all at once; a prerequisite for respecting a bundle budget as an app grows.

**Context** — A mechanism for passing data through a component tree without prop-drilling; appropriate for low-frequency, broadly-needed values, misused for high-frequency state.

**Conway's Law** — Systems mirror the communication structure of the organizations that build them; architecture decisions must account for, or deliberately reshape, team topology.

**CSS-in-JS** — Expressing styles as JS objects/template literals colocated with component logic; runtime variants add JS overhead, zero-runtime variants extract to static CSS at build time.

**Data fetching** — The pattern by which a frontend retrieves data: fetch-on-render, fetch-then-render, render-as-you-fetch, or server-side fetching; determines perceived latency and cache strategy.

**Debt ledger** — A tracked list of deliberate technical-debt items, each with what was deferred, why, the cost if unpaid, and a pay-down trigger.

**Decision matrix** — A table scoring candidate options against weighted criteria; makes tradeoffs explicit and auditable, but the weights themselves embed assumptions that must be stated separately.

**Decision record** — See ADR.

**Deliberate debt** — Technical debt incurred knowingly with a documented repayment plan; contrast with accidental/reckless debt, which accumulates through ignorance or haste.

**Design system** — A governed product (tokens, components, documentation, versioning, ownership) enabling consistent interfaces across teams; distinct from a mere component library, which lacks the governance layer.

**Design tokens** — Named, platform-agnostic variables encoding atomic visual decisions (color, spacing, type scale), compiled into CSS custom properties or platform-specific constants.

**Edge rendering / edge compute** — Executing rendering or auth logic at CDN edge nodes near the user; reduces TTFB but constrains the runtime environment.

**Framework lock-in** — The degree to which adopting a framework makes migrating away prohibitively expensive; not inherently bad, but a long-term commitment that should be acknowledged explicitly.

**Hardening** — Post-functional-completeness work making a feature production-safe: error boundaries, rate limiting, validation, a11y compliance, monitoring, load testing.

**Hydration** — Attaching JS event listeners and framework state to already-delivered server-rendered HTML; a "double render" cost that partial/progressive hydration exist to reduce.

**Incremental static regeneration (ISR)** — Pages pre-rendered statically but individually regenerated in the background after a TTL or on-demand signal; CDN performance with eventual freshness.

**Independent deployability** — The property that one team can build, test, and release its portion of a system without coordinating with others; the central promise (and cost) of micro-frontends.

**Islands architecture** — A page delivered as mostly static HTML with isolated, independently-hydrated interactive "islands"; most of the page ships zero JS.

**Lifted state** — State moved from a child to a common ancestor so siblings can share it; motivates a store/context/server-state solution once lifting spans too many levels.

**Micro-frontends** — Independently owned, developed, and deployed vertical slices of a frontend, typically aligned to product domains; team autonomy traded for shared-dependency and integration-testing complexity.

**Module federation** — A Webpack(/Vite/Rspack) feature letting a bundle expose/consume modules from other independently-deployed bundles at runtime; the primary mechanism enabling runtime MFE composition.

**Monolithic SPA** — An entire frontend compiled into one deployment unit and rendered client-side; simple early, harder to scale across teams as it grows.

**MVP cut** — The decision about which functionality to exclude to ship sooner; only safe if the exclusion doesn't require undoing architectural decisions made for the MVP.

**Observability** — The degree to which a running system's internal state can be inferred from logs, metrics, and traces; designed in, not bolted on.

**One-way door** — A decision effectively irreversible once made, where undoing it costs enough (migration, data loss, broken contracts) that the team will likely live with it indefinitely.

**Operability** — The ease with which a system can be deployed, monitored, scaled, and debugged by the team running it.

**Partial hydration** — Hydrating only the interactive components on a page, leaving static parts with zero JS runtime cost.

**Proof of concept (PoC)** — A minimal, throwaway implementation validating technical feasibility; explicitly not production code, distinct from a spike (which targets one falsifiable question) and an MVP.

**Quality attributes** — Non-functional requirements (performance, availability, security, maintainability, testability, accessibility, scalability) that compete with each other and must be explicitly prioritized.

**Reversibility** — The ease with which a decision can be undone; a spectrum from trivial (renaming a CSS class) to practically irreversible (migrating off a framework with thousands of usages).

**Revisit trigger** — A pre-defined, measurable condition that, when met, signals a past decision should be re-evaluated; converts a point-in-time decision into a living one.

**Second-order effects** — Consequences that arise from a decision's interaction with the broader system over time, not from the decision directly; often more consequential than the first-order outcome.

**Server state** — Data originating on the server, fetched asynchronously, requiring synchronization with the server's authoritative copy; conflating it with local UI state is a leading cause of stale-data bugs.

**Server-side rendering (SSR)** — The server generates complete HTML per request, then the client hydrates it; improves TTFB/SEO/perceived load at the cost of per-request compute and hydration overhead.

**Session management** — The strategy for creating, storing, validating, and expiring an authenticated session (stateful server sessions, stateless JWTs, or a hybrid); affects scalability, revocability, and attack surface.

**Spike** — A time-boxed (1–3 day) investigation into a risky unknown, producing knowledge rather than shipped code; answers exactly one falsifiable question.

**State colocation** — Keeping state as close as possible to the components that use it; violating it (storing everything globally) creates invisible coupling across the app.

**Static site generation (SSG)** — HTML generated at build time and served as static files; fastest possible TTFB and simplest hosting, but content is only as fresh as the last build.

**Store** — A dedicated, centralized state container shared across many components (Redux, Zustand, Pinia); excels at genuinely cross-cutting client state, overused when applied to local UI state.

**Streaming SSR** — Sending HTML in chunks as they become ready rather than waiting for the full render; lets fast content render while slow content is still being computed.

**Team topology** — The deliberate design of team structures and interaction modes (Skelton & Pais) to optimize delivery flow; provides the vocabulary for matching org structure to desired architecture.

**Technical debt** — Accumulated cost of past shortcuts and deferred improvements; inevitable, and the goal is to make it visible, deliberate, and managed rather than invisible and compounding.

**Time to first byte (TTFB)** — Elapsed time from request to first response byte; a leading indicator of server/network performance, directly shaped by rendering strategy and edge vs. origin placement.

**Total cost of ownership (TCO)** — The full lifetime cost of a technology choice, including implementation, licensing, hosting, maintenance, upgrades, and migration risk — countering the bias toward "free" or "cheap" options that carry large hidden burdens.

**Two-way door** — A decision reversible cheaply if wrong; should be made quickly and with less deliberation to preserve velocity.

**Undifferentiated heavy lifting** — Infrastructure every company must do but that provides no competitive advantage (auth, logging, CI/CD, DNS); the case for aggressively buying/using managed services for it.

**Utility-first CSS** — Composing styles from small, single-purpose classes applied directly in markup (Tailwind); eliminates dead CSS accumulation and naming decisions at the cost of markup verbosity.

**Weighted criteria** — Evaluation criteria assigned numerical weights reflecting relative importance; the act of arguing about weights is often more valuable than the resulting score.

**Zero-runtime CSS** — CSS-in-JS authoring that extracts to static CSS files at build time, producing no JS runtime overhead (Linaria, vanilla-extract, StyleX); dynamic styles must be expressed via CSS custom properties.
