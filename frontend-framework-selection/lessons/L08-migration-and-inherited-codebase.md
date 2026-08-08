# Migration and the Codebase You Already Have

> **The incumbent doesn't have to win the argument — it just has to already be running in production.**

**Tier:** Advanced  ·  **Lesson handle:** Write a migration analysis for an existing codebase with three costed options — stay and modernise, incremental strangler, full rewrite — including the diverted engineer-months, the seam design, and the specific trigger that would justify the most expensive option.

---

## Intuition

Imagine your house has a kitchen from 1998. The cabinets are dated, the layout fights you every time you cook for more than two people, and you've started daydreaming about a full gut renovation with an island and better light. A contractor could absolutely build you that kitchen. It would also mean six weeks without a working kitchen, a rented Airbnb or a lot of takeout, a change order when they open the wall and find the wiring isn't what the inspection report said, and a final bill that is — reliably, almost as a law of nature — higher than the estimate.

Or: you could reface the cabinets, swap the counters, replace the fixtures, and repaint, over three weekends, while still cooking dinner in the kitchen every night in between. It won't be the magazine kitchen. It will be a working kitchen, upgraded, for a fraction of the cost and disruption, and you never once ordered pizza because the stove was disconnected.

Framework migrations are the second scenario disguised as the first. The daydream is a clean rewrite: new framework, new patterns, no legacy cruft, a fresh start unburdened by anyone else's decisions. The reality most teams underprice is that the "kitchen" — the app — has to keep serving customers, generating revenue, and shipping features the entire time you're renovating it, and the version of your team that estimated the rewrite is not the version of your team that will still be paying for it eighteen months later when the migration is 80% done and two of the four engineers who understood the old system have left.

This lesson is about pricing that choice honestly — for once running the arithmetic before the decision, not after the postmortem.

---

## What's actually happening

### The incumbent's advantage is real, structural, and usually undercounted

When you already have a codebase in a framework, "switch frameworks" is never actually being compared against "keep doing nothing." It is being compared against every other thing your engineering org could do with the same engineer-months: features, reliability work, paying down a different debt, or simply shipping faster than a competitor who isn't mid-migration. Engineers systematically undercount the incumbent's advantage because migration work is more *interesting* than product work — it's a chance to write something new, use current idioms, clean up old mistakes — and interesting work gets its costs rationalized in a way that boring work doesn't.

Here is the honest ledger, priced as specifically as you can manage for a real decision:

**Diverted engineer-months.** Every engineer-month spent on the migration is an engineer-month not spent on the roadmap. This is the most direct cost and the easiest to name, and it is also the one advocates most reliably lowball, because the estimate is made by people who have never done this exact migration on this exact codebase before. Multiply your gut estimate by something — teams that have actually run these report a 2-4x factor between the estimate and the reality is common, not exceptional, and the multiplier is worse the larger and older the codebase.

**Feature slowdown while two stacks coexist.** During any migration longer than a sprint, you are running two frontend stacks in parallel — the old one and the new one — and every feature that touches both has to be built, tested, and reasoned about twice, or built once and back-ported. Product velocity does not merely pause during a migration; it drops below its pre-migration baseline, because the coordination tax of two systems is higher than the throughput of either one alone. Teams that plan a migration assuming feature velocity holds steady are planning against a number that has never once been true in a codebase of meaningful size.

**Retraining.** Every engineer who knows the old framework cold now needs to become productive in the new one, and "productive" does not mean "can write a component" — it means "writes idiomatic code a reviewer doesn't have to fix." That's the floor-versus-ceiling distinction from rung 6, applied to people who already have a job to do. Retraining cost scales with team size and with how deep the old framework's idioms are baked into how the team thinks — an Angular team moving to React is relearning not just syntax but the entire mental model of ownership over routing, state, and DI that Angular used to hand them for free.

**A duplicated design system.** Whatever component library, token system, and styling approach the old app uses almost never ports cleanly to the new framework. In practice teams end up either maintaining two design systems side by side for the migration's duration, or attempting a parallel design-system migration at the same time as the framework migration — which is how a six-month plan becomes a fourteen-month plan. (The build-vs-buy and TCO framing for a design system is its own decision; see the styling and design-system material in [../../frontend-architecture-tradeoffs/_index.md](../../frontend-architecture-tradeoffs/_index.md) if that's the fork you're actually standing at.)

**The seam.** For as long as old and new coexist, something has to route traffic between them, share auth and session state, keep navigation feeling like one product instead of two, and — usually the sharpest edge — keep design consistent across a boundary users should never notice. That seam is not free to build and it is not free to maintain; it is itself a piece of software with bugs, and it typically outlives every estimate for how long the migration would take, because the seam is what's left running long after the "real" migration work has quietly stalled at 80%.

**The counterfactual features not shipped.** This is the cost nobody puts a line item on and the one that matters most. Every engineer-month above is also a month of product the business didn't get: the retention feature that shipped a quarter late, the competitor who wasn't mid-migration and used that quarter to eat your lunch, the customer who churned because a fix that should have taken a day took three weeks because it touched the seam. This is the actual bill, and it is denominated in market position, not engineering hours — which is exactly why it's the line item most likely to be missing from the slide deck that got the rewrite approved.

None of this means the incumbent always wins. It means the incumbent starts every argument several points ahead, and a serious migration analysis has to overcome that head start with numbers, not with "the new framework will be nicer to work in."

### The paths, in ascending cost

Once you've priced staying, price leaving properly — and "leaving" is not one option, it's a ladder, and almost every team should be standing on a lower rung of it than the one they're eyeing.

```mermaid
flowchart TD
    A["Modernise in place"] --> B["Route-level strangler"]
    B --> C["Shared seam layer<br/>(web components / design tokens)"]
    C --> D["Micro-frontends"]
    D --> E["Full rewrite"]

    A -.->|"cost & risk"| B
    B -.-> C
    C -.-> D
    D -.-> E
```

*Each rung costs more and carries more risk than the one before it. Most teams should stop climbing well before the top.*

**1. Modernise in place.** This is the answer more often than anyone expects, and it deserves its own emphasis because "modernise" gets dismissed as the boring option before anyone has actually priced what it buys. You are not stuck with the framework you started with three years ago — you're stuck with decisions from three years ago, and most of those can be unwound without changing frameworks at all:

- An Angular codebase from the NgModule, Zone.js, RxJS-everywhere era can move to standalone components (the default and Google's supported migration path), the `@if`/`@for`/`@switch`/`@defer` control-flow syntax (with an official migration schematic), stable signals as the default reactivity model, and zoneless change detection (stable since v20.2, the default for new apps). An app that has made this migration is not "old Angular" anymore — it's a materially different product to build in, with `ng update` having done the version-to-version work automatically the whole way.
- A React codebase drowning in hand-written `useMemo`/`useCallback`/`React.memo` calls can adopt React Compiler 1.0 (stable since October 2025), which removes the need for most manual memoization going forward and, per the official incremental-adoption guide, doesn't require a source rewrite to start. Vite, Next.js, and Expo all support enabling it on an existing app. This doesn't touch your routing or state-management choices — it only removes one specific category of complexity — but that category is often a large fraction of what made the codebase feel exhausting to work in.
- A Vue 2-era or Options-API-heavy codebase can move to the Composition API with `<script setup>` as the default authoring form for new and touched components — Options API remains fully supported, so this is incremental by design, not a forced rewrite. If the app is still on Vuex, migrating to Pinia is close to a free win: Vuex is effectively retired (its last release was `4.1.0` in October 2022) while Pinia is the actively maintained, officially recommended state library, and the migration is well-trodden.

Modernise-in-place is cheap relative to everything below it because it uses the framework's own supported migration tooling, it can be done incrementally on the pieces of the app that actually need it, and it doesn't require the seam, the parallel design system, or the retraining cost of an actual framework change. Before anyone in the room says the word "rewrite," this option should have been tried, or at minimum priced and explicitly rejected in writing.

**2. Route-level strangler.** Named for the strangler-fig pattern: the new framework grows around the old one route by route, both apps living behind one router or reverse proxy, until the old app has nothing left inside it. New routes and any route you're touching heavily anyway get built in the new stack; everything else stays put until it's touched. This is genuinely incremental — you can stop at any point and still have shipped value — and it bounds the blast radius of any single migration decision to one route at a time. The cost is the seam (routing, shared auth/session, consistent nav and layout across the boundary) and the fact that "old" and "new" coexist for a long time, sometimes permanently for low-traffic routes nobody ever gets around to migrating. That's not a failure state — a route that never gets migrated because it was never worth the engineer-months is the strangler pattern working exactly as intended.

**3. A shared seam layer.** When the strangler boundary needs to be finer-grained than whole routes — a shared header, a design system, a piece of shared state that both stacks need to read — teams build an explicit seam: framework-agnostic web components, a shared design-token layer consumed by both stacks' styling systems, or a thin shared-state bridge (a small pub/sub layer, or state synced through the URL or a shared store both apps can read). This is real infrastructure with its own maintenance cost, and it should be built only as wide as the actual coexistence problem requires — a seam built "for flexibility" before anyone needs it is exactly the kind of speculative cost this ladder's earlier rungs warn against.

**4. Micro-frontends.** Splitting the frontend into independently deployable pieces, potentially in different frameworks, owned by different teams. This is justified only when the org already has the team topology that requires it — genuinely independent teams that need to ship on independent cadences without coordinating a release — not as a migration technique adopted because it sounds architecturally sophisticated. Micro-frontends solve an organizational problem (team autonomy) at a real technical cost (duplicated framework runtime, cross-app consistency, a harder debugging story); adopting them to solve a migration problem when the org doesn't have that team-autonomy need is paying an ongoing tax for a benefit nobody's collecting. See [../../frontend-architecture-tradeoffs/_index.md](../../frontend-architecture-tradeoffs/_index.md) for the fuller build-vs-buy-style treatment of when micro-frontends earn their cost.

**5. The full rewrite.** Occasionally correct, usually not. A full rewrite means the ledger above — diverted months, feature slowdown, retraining, duplicated design system, seam maintenance, counterfactual features — all paid at once and up front, with the added risk that a big-bang rewrite has no partial-credit fallback: an 80%-done strangler migration has shipped 80% of its value in production; an 80%-done rewrite has shipped nothing, because nothing cuts over until all of it is done. This is the option that requires the highest bar of justification, and the bar should be met before the project starts, not discovered as the reason it's taking longer than planned.

### The narrow conditions that actually justify leaving

The failure mode this lesson is built to prevent is "we left because the new thing seemed nicer." The conditions that genuinely justify absorbing the incumbent's advantage and paying for a real migration are narrow and nameable:

- **An unsupported stack with no upgrade path.** Not "old" — actually unmaintained, with security patches that have stopped, or a version so far behind that the upgrade path itself no longer exists (no schematic, no `ng update`/codemod chain, nothing to run). AngularJS (1.x) reaching end of life is the canonical historical example of this condition; "our Angular app is on version N-3" is not the same condition, because `ng update` almost certainly still gets you there incrementally.
- **An unhirable stack.** Not "harder to hire for than React" — genuinely can't staff it at any reasonable cost or timeline in your market, to the point that open reqs sit empty for quarters. This is a real condition for a shrinking number of legacy technologies; it is not a real condition for any of the three frameworks in this ladder in 2026, all of which have durable, active hiring pools (see rung 4).
- **A platform requirement the current stack cannot serve.** The clearest version is mobile code-sharing: a product that genuinely needs to share substantial logic with a React Native app, where the current stack is Angular or Vue and there's no realistic bridge. This is a real, technical, non-negotiable constraint — not a preference.
- **An acquisition or consolidation mandate.** Two companies merge, leadership mandates one stack for the combined engineering org, and the mandate is a business decision made above the technical argument. You can (and should) push back on the framing, cost it honestly, and negotiate the timeline — but "corporate says pick one" is a real trigger that doesn't require the technical case the other conditions do.

Notice what's absent from that list: "the new framework has nicer syntax," "we'd rather not maintain this anymore," "a new hire is more excited about the other one," and "we read that everyone's moving to X." Those are all real feelings and none of them clear the bar on their own — they're inputs to rung 2's constraint sheet, not a decision by themselves. If your actual justification is one of those, the honest move is to say so explicitly in the decision record and let it be weighed against the ledger above, not to dress it up as a technical requirement it isn't.

---

## The workflow (copy this)

Run this whenever a migration is on the table for a codebase that already exists and already ships.

1. **Price staying, in writing, before anyone prices leaving.** Estimate the cost of the modernise-in-place path for this specific codebase using the framework's own current tooling (see the list above per framework). This number is your baseline — everything else has to beat it, not just look nicer than it.

2. **Build the full ledger for the leave option**, not just the parts that are fun to estimate: diverted engineer-months (then apply a realism multiplier), feature-slowdown period and its expected duration, retraining cost per engineer, design-system duplication cost, seam design and maintenance cost for the expected coexistence window, and — explicitly, in a line item — the counterfactual features not shipped, priced in business terms if you can (a delayed feature, a competitive gap) and in engineer-months if you can't.

3. **Walk the ladder from cheapest to most expensive** — modernise in place, route-level strangler, seam layer, micro-frontends, full rewrite — and for each rung ask: does this rung alone solve the actual problem? Stop climbing the moment the answer is yes. Do not evaluate the full rewrite until every cheaper rung has been explicitly ruled out in writing.

4. **Check the leave decision against the narrow-conditions list.** If the real reason isn't an unsupported stack, an unhirable stack, a hard platform requirement, or a consolidation mandate, name the real reason honestly (team morale, a preference, an org-political need for a fresh start) and weigh it as what it is — not as a technical requirement dressed up to look load-bearing.

5. **If you're leaving, design the seam before you design the migration schedule.** How do routing, auth/session, navigation, and visual consistency work while both stacks coexist? Underpricing the seam is the single most common way a migration estimate goes wrong.

6. **Write the decision record** (full template and defense technique in rung 9) with the ledger, the ladder walk, the seam design if applicable, and — critically — the trigger condition that would justify going one rung further than you're choosing to go today.

---

## Produce the artifact

Below is a filled-in migration analysis for a realistic case: a five-year-old internal admin dashboard, built in AngularJS-to-Angular-8-era Angular (NgModules, RxJS-heavy, no signals, Karma tests), eight engineers, actively used by three internal teams, with a backlog full of feature requests the business actually cares about.

---

### Migration Analysis: InternalOps Admin Dashboard

**Status:** Decision made · **Codebase age:** 5 years, Angular 8 → incrementally updated to Angular 16, never adopted standalone/signals/zoneless · **Team:** 8 engineers, all currently productive in Angular

---

#### Option A — Modernise in place

Move the existing Angular 16 codebase to Angular 22 idioms: standalone components (schematic-assisted), `@if`/`@for`/`@switch` control flow (schematic-assisted), signals for new and touched component state, zoneless change detection once the signal migration covers enough of the app to make it safe, and Vitest replacing the retired Karma runner.

**Ledger:**
- Diverted engineer-months: ~5 (spread over two quarters, done incrementally alongside feature work — not a dedicated migration sprint)
- Feature slowdown: minimal; this is done file-by-file as files are touched, not as a stop-the-world effort
- Retraining: low — the team already knows Angular; signals and the new control-flow syntax are additive concepts, not a new mental model
- Design system: untouched — no duplication, no seam
- Seam maintenance: none — there is no coexisting second stack
- Counterfactual features not shipped: near zero, since this rides alongside the existing roadmap rather than displacing it

**Total estimated cost: ~5 engineer-months, no feature-velocity dip, no seam.**

#### Option B — Route-level strangler to React

Rebuild the dashboard's highest-traffic routes in React + Next.js behind a shared reverse proxy, migrating the rest over 12-18 months as they're touched.

**Ledger:**
- Diverted engineer-months: ~26 (estimated 14, multiplied by 1.8x based on how much shared internal tooling — auth guards, permission directives, a custom data-grid component — has no React equivalent and must be rebuilt)
- Feature slowdown: real for the duration — every cross-cutting change (a new permission level, a new nav item) has to be built or reasoned about in both stacks until the older routes are gone
- Retraining: moderate — 8 engineers becoming productive (not just capable) in React, estimated at 6-8 weeks of reduced output per engineer during ramp
- Design system: the dashboard's Angular Material-based component set has no direct React equivalent; budget a parallel component layer, ~6 engineer-weeks, maintained in both stacks until the Angular side is fully retired
- Seam maintenance: shared auth/session across the proxy boundary, consistent nav — ongoing cost for the full 12-18 month window, roughly 0.5 engineer-weeks/month
- Counterfactual features not shipped: the backlog has 11 requested features from the three internal teams that depend on this dashboard; at reduced velocity during the migration, expect 4-6 of those to slip a full quarter

**Total estimated cost: ~35-40 engineer-months over 12-18 months, plus a real feature-velocity dip for the duration.**

#### Option C — Full rewrite in React

Stop feature work on the Angular app; rebuild the entire dashboard in React over an estimated two quarters; cut over at completion.

**Ledger:** Same categories as Option B, but front-loaded and un-hedged by incremental delivery — no partial value ships until the whole thing is done, and the two-quarter estimate for a codebase this size and age (5 years, unknown number of undocumented edge cases in permission logic) should be treated as a floor, not a target. All 11 backlog features are frozen for the duration. No trigger condition (see below) is present that would justify this option today.

**Total estimated cost: comparable dollar cost to Option B, materially higher risk, zero partial-value delivery, and it does not appear justified by any of the narrow leave-conditions.**

---

**Decision: Option A.**

Nothing about this codebase meets a leave-condition: Angular is not unsupported (Angular 22 is current, `ng update` chains all the way from 16), the team is not unhirable (all 8 engineers are already productive and no hiring is planned), there is no platform requirement Angular can't serve (no mobile code-sharing need, no mandate), and there is no consolidation event. The React options are being considered for a preference-shaped reason — "the team would enjoy working in React more" — which is a real input but does not clear the bar for a 35-40 engineer-month, feature-slowing migration against a codebase with an active backlog three teams are waiting on.

**Trigger condition that would flip this decision:** if InternalOps is acquired by or merged into a business unit whose engineering org standardizes on React org-wide, or if the dashboard needs to share substantial logic with a React Native mobile companion app that becomes a real roadmap item — either condition would justify revisiting Option B, and the seam and ledger work above is retained as the starting estimate for that future decision.

---

## Pitfalls

**Pitfall 1: Estimating the rewrite with the enthusiasm discount.** The people estimating a rewrite are usually the people who want to do it, and wanting to do it makes every unknown look smaller than it is. Fix: apply a realism multiplier to any from-scratch estimate (2-4x is a reasonable starting assumption for a codebase of meaningful age and size) and require the estimator to separately list every piece of undocumented business logic they're assuming will port cleanly.

**Pitfall 2: Skipping modernise-in-place because it's "not a real fix."** Teams frequently jump straight to comparing strangler-vs-rewrite because staying feels like admitting defeat. But if the actual complaint is "manual memoization is exhausting" or "our change detection is slow" or "we're stuck on the Options API," the framework's own current tooling (React Compiler, zoneless signals, Composition API + Pinia) may solve the *actual* complaint for a fraction of the cost of leaving. Fix: before comparing any leave option, write down what specifically is painful about today, and check whether modernise-in-place addresses that pain directly.

**Pitfall 3: Never pricing the counterfactual features.** Migration proposals routinely include the diverted-engineer-months line and never the "what didn't ship because of this" line, because the first is a number you can compute from a spreadsheet and the second requires talking to product about what the backlog was worth. Fix: get an actual list of what's in the backlog and what stalls if this migration consumes the team's capacity — make the business cost visible in the same document as the engineering cost, not left for someone to discover later.

**Pitfall 4: Building the seam wider than the coexistence problem requires.** Teams sometimes build a full micro-frontend architecture as the seam for what is really a two-route strangler migration, because it's the "correct" architecture in the abstract. Fix: size the seam to the actual boundary — a reverse-proxy route split and a shared auth cookie is often sufficient; reach for web components, shared design tokens, or a full micro-frontend split only when the coexistence problem genuinely requires that granularity.

**Pitfall 5: No trigger condition for revisiting.** A rejected rewrite with no documented trigger gets re-proposed every time a new engineer joins who's excited about the other framework, and each re-proposal re-litigates the same argument from scratch because nothing was written down. Fix: every migration decision record — including "we're staying" — names the specific condition that would flip it, exactly as the decision-record discipline in rung 9 requires. That single paragraph is what turns a settled decision into something that stays settled.

**Pitfall 6: Assuming feature velocity holds steady during a strangler migration.** Plans built on "we'll keep shipping the roadmap at the current pace while also migrating" are plans built on a number that isn't real. Fix: budget the slowdown explicitly as its own line item, communicated to stakeholders in advance, rather than discovering it three sprints in when the roadmap is visibly behind and nobody remembers agreeing to that.

---

## Terms used

**Strangler-fig pattern** — An incremental migration strategy where the new system grows around the old one piece by piece (here, route by route) until nothing of the old system remains; named for the strangler fig vine, which grows around a host tree until the host is gone.

**Seam** — The boundary infrastructure that lets an old and new stack coexist during a migration: shared routing, shared auth/session, consistent navigation, and often a shared design-token or component layer. Real software with its own maintenance cost.

**Modernise in place** — Upgrading a codebase's idioms and patterns within its current framework, using that framework's own supported migration tooling, without changing frameworks.

**Diverted engineer-months** — Engineering capacity spent on the migration instead of on the product roadmap; the most direct and most commonly underestimated cost of a migration.

**Counterfactual features** — The product work that did not ship because engineer-months went to migration instead; the cost line most migration proposals omit because it requires product input, not just an engineering estimate.

**Realism multiplier** — A deliberate inflation factor (commonly 2-4x) applied to a from-scratch migration or rewrite estimate, because first-time estimates on unfamiliar-in-practice work reliably run low.

**Micro-frontends** — An architecture that splits a frontend into independently deployable, potentially independently-framework'd pieces, owned by separate teams; justified by team-autonomy needs, not by migration convenience.

**Trigger condition** — The specific, named condition under which a rejected option (most often a full rewrite) should be revisited; a required element of any migration decision record so the decision doesn't get re-litigated from scratch.

**`ng update`** — Angular's first-party, schematic-driven CLI migration tool that carries a codebase across major versions automatically, applying most of the mechanical changes a manual migration would otherwise require by hand.

**React Compiler** — A build-time tool (stable at 1.0 since October 2025) that automatically inserts memoization equivalent to manual `useMemo`/`useCallback`/`React.memo`, adoptable incrementally on an existing app without a source rewrite.

**Vuex → Pinia** — Vue's state-management transition: Vuex is effectively retired (last published `4.1.0`, October 2022) while Pinia is the actively maintained, officially recommended replacement, with a well-trodden incremental migration path.

---

## Going deeper

For the general reversibility and blast-radius framing this lesson's ladder is built on — why some architecture decisions are one-way doors and some aren't, and how that should change how much evaluation effort they deserve — see [../../frontend-architecture-tradeoffs/_index.md](../../frontend-architecture-tradeoffs/_index.md). For the mechanics of each framework's own current modernisation tooling in full depth — standalone components and zoneless change detection in Angular, React Compiler adoption in React, and the Composition-API-plus-Pinia migration path in Vue — the full ladders are in [../../react/_index.md](../../react/_index.md), [../../vue/_index.md](../../vue/_index.md), and [../../angular/_index.md](../../angular/_index.md); this lesson deliberately stayed at the level of pricing the decision, not executing it.

The next rung, **L09: The Bakeoff, the Decision Record, and Defending It**, takes the ledger-and-trigger-condition discipline you just practiced here and generalizes it into the full decision-record format — pre-registered criteria, a scoped bakeoff, and the technique for defending a decision in the room, including against the specific pressure this lesson anticipates: the advocate who wants to leave for reasons that feel technical but are actually preferences.

---

## Check yourself

<details><summary>Questions</summary>

1. Why does the "diverted engineer-months" line item routinely underestimate a migration's real cost, and what's the standard correction?
2. Name the six categories in the incumbent's-advantage ledger. Which one is most commonly missing from a migration proposal, and why?
3. A team wants to migrate from Vue Options API components to React because "the team would enjoy React more." Walk through why this does not clear the bar for a leave decision, and what it should be treated as instead.
4. What's the difference between a route-level strangler migration and a full rewrite in terms of how partial progress is valued?
5. Give a concrete example of a modernise-in-place path for each of the three frameworks, and explain why each one addresses a *specific* pain point rather than being a generic "update your dependencies" move.
6. Why does every migration decision record — including a decision to stay — need a named trigger condition?

</details>

<details><summary>Answers</summary>

1. Estimates are usually made by people who both want to do the migration and have never done this exact migration on this exact codebase, so unknowns (undocumented business logic, missing framework-equivalent components, edge cases) get systematically underweighted. The standard correction is applying a realism multiplier — commonly 2-4x — to the raw estimate, and separately listing what's being assumed to port cleanly.
2. Diverted engineer-months, feature slowdown while stacks coexist, retraining, duplicated design system, seam maintenance, and counterfactual features not shipped. The counterfactual-features line is most commonly missing, because it requires pulling in product's view of the backlog rather than being computable from an engineering spreadsheet alone.
3. "The team would enjoy it more" is a real input but not one of the narrow leave-conditions (unsupported stack, unhirable stack, hard platform requirement, consolidation mandate). It should be named honestly as a preference in the decision record and weighed explicitly against the full ledger cost, not treated as a technical requirement that settles the question on its own.
4. A strangler migration ships value incrementally — each migrated route is live and useful before the rest is done, so an 80%-done strangler migration has delivered roughly 80% of its value. A full rewrite has no cutover until everything is complete, so an 80%-done rewrite has shipped nothing to production and captured none of its value yet.
5. Angular: standalone components, `@if`/`@for`/`@switch` control flow, and zoneless signals address the NgModule/Zone.js-era pain directly using Angular's own schematic-assisted migration path. React: adopting React Compiler 1.0 removes the specific burden of manual `useMemo`/`useCallback`/`React.memo` without touching routing or state-management choices. Vue: moving from Options API to Composition API with `<script setup>`, and from the retired Vuex to Pinia, addresses state-management and authoring-ergonomics pain using Vue's own supported, incremental path. Each targets the actual stated complaint rather than being justified by "the framework is old."
6. Without a named trigger, a rejected option (especially a full rewrite) gets re-proposed whenever a new voice joins who prefers the alternative, and each re-proposal re-litigates the whole argument from scratch because nothing was written down about what would actually justify revisiting it. A trigger condition converts a settled decision into one that stays settled until the specific, named thing actually happens.

</details>

## TL;DR

- The incumbent framework starts every migration argument with a real, structural advantage: switching is never compared against doing nothing, it's compared against everything else those engineer-months could have shipped.
- Price the full ledger before comparing options: diverted engineer-months (apply a 2-4x realism multiplier), feature slowdown while stacks coexist, retraining, a duplicated design system, seam maintenance, and — the line most proposals omit — the counterfactual features that didn't ship.
- Walk the ladder from cheapest to most expensive and stop the moment a rung solves the actual problem: modernise in place, then route-level strangler, then a shared seam layer, then micro-frontends (only if the org's team topology needs them), then a full rewrite.
- Modernise-in-place is underrated and often the right answer: Angular's standalone components, control-flow syntax, signals, and zoneless change detection; React Compiler 1.0 adoption; Vue's Composition API plus Pinia over the retired Vuex — all reachable via each framework's own supported, incremental tooling.
- The narrow conditions that genuinely justify leaving: an unsupported stack with no upgrade path, an unhirable stack, a hard platform requirement the current stack can't serve, or a consolidation/acquisition mandate. "Nicer to work in" is a real feeling, not one of these.
- If you're leaving, design the seam — routing, auth/session, nav, visual consistency across the boundary — before you design the schedule; underpricing the seam is the most common way a migration estimate goes wrong.
- A full rewrite has no partial-credit path: nothing ships until it's all done, unlike a strangler migration where each migrated piece delivers value immediately.
- Every migration decision record needs a named trigger condition — including a decision to stay — so the question doesn't get re-litigated from scratch by the next person who prefers the other framework.
