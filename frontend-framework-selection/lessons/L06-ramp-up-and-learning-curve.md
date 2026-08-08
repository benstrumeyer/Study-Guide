# Ramp-Up, the Learning Curve, and Time to Productive

> **"Easy to learn" hides two different questions**: how fast can a new hire ship a real PR (the floor), and how long until they stop writing subtly wrong code that passes review anyway (the ceiling) — and the three frameworks rank differently on each.

**Tier:** Intermediate  ·  **Lesson handle:** Build a ramp-up model for a specific hiring plan — floor and ceiling estimates per framework with stated assumptions — and list the three interventions that would most shorten the curve you actually chose.

---

## Intuition

Picture three ways people learn to drive for a living.

The first is a commercial truck licence. Before you touch the wheel there is a real block of training: air brakes, a pre-trip inspection checklist with forty items, backing-up geometry that does not behave like a car's, hours-of-service rules. Nobody puts a new driver alone on a highway in week one. But once you are certified, every truck in the fleet is close to identical. The checklist is the same, the cab layout is the same, the inspection is the same. Driver eleven and driver two hundred drive the same way, and a dispatcher can drop either one into any route without re-training them. The cost was paid once, up front, and it stays paid.

The second is learning to ride a bicycle. Genuinely trivial to start — an afternoon, maybe two, and you are riding to the store. Nobody makes you study first. But "riding a bike" is not one skill; it is a starting point for a thousand different environments, and nobody hands you a manual for the ones you will actually ride in. Quiet suburban street, downtown with delivery trucks double-parked, a mountain descent, a rider who has never once had to think about traffic law until the day a car doors them. The floor is nearly zero. The ceiling — riding well, in the environment you are actually in, without a close call — keeps climbing for years, and different riders plateau at wildly different points depending on what routes they actually rode.

The third is learning to drive an automatic sedan, except half the fleet still has a manual choke from an older model year. The car itself is the easiest thing in the world to drive — easier than the truck, arguably easier than the bike. But if your fleet is mixed, you eventually have to learn the choke too, on the day you're handed an older car, and nobody warns you in advance which car you'll get.

Angular is the truck. React is the bike. Vue is the mostly-automatic fleet with an older sibling still parked in the lot. None of these is "easier" in any single-number sense — they trade the *shape* of the cost, and "shape" is exactly the thing a one-word verdict like "easy to learn" throws away.

---

## What's actually happening

### Floor and ceiling are different measurements, and conflating them is the whole mistake

Say "React is easier to learn than Angular" in a hiring meeting and everyone nods, because it is true of one specific quantity: **time to first shippable PR**. A competent engineer with general JavaScript experience can open a small React codebase, understand a function component, read a couple of hooks, and land a real change inside a week or two. That is the **floor** — the entry cost, the on-ramp, the thing a bootcamp grad or a backend engineer moonlighting on the frontend actually experiences in their first sprint.

But "easy to learn" quietly smuggles in a second claim nobody checked: that the low floor also means a low **ceiling** — meaning, the point at which someone stops needing review comments because they are producing code with subtly wrong assumptions baked in. Floor and ceiling are uncorrelated across these three frameworks. A framework can have a low floor and a high ceiling (React), a high floor and a low ceiling (Angular), or something gentler on both ends with one specific fork in the road (Vue). Knowing which one your org is actually optimizing for — fast onboarding of many people, or a stable steady-state team that rarely turns over — is the whole skill this rung teaches.

Two questions separate the floor from the ceiling cleanly enough to actually measure:

- **Floor question:** "Can this person, with general web development experience and no prior exposure to this specific framework, land a correct, reviewable PR of ordinary difficulty inside two weeks?"
- **Ceiling question:** "After six months in this codebase, does this person's code stop requiring the *same category* of review comment — the wrong-hook-dependency comment, the wrong-injection-scope comment, the Options-API-habit-leaking-into-Composition-code comment?"

Notice the ceiling question is not "are they a senior engineer yet." It is narrower: has the framework's specific failure mode stopped recurring. That is the number that actually predicts review load, incident rate, and how much senior time gets consumed re-explaining the same mistake.

### Angular: the truck — high floor, front-loaded, then unusually flat

Angular asks a new engineer to absorb a real conceptual stack before their first PR feels natural, and this rung should not pretend otherwise. Four things land in week one:

1. **Dependency injection.** Hierarchical injectors, `providedIn: 'root'`, and the now-preferred functional `inject()` form are not hard individually, but they are *unfamiliar* to anyone coming from React or Vue, where nothing resembling a DI container exists. A new hire has to learn where a service comes from before they can safely add one.
2. **The CLI and project structure.** Angular's CLI generates a blessed shape for everything — modules or standalone bootstrapping, routing, testing scaffolding — and a new engineer has to learn that shape before they can find where things live, because the shape is imposed rather than chosen by the team ad hoc.
3. **The signals-versus-RxJS judgement call.** Signals are the stable, recommended default for component state as of 2025, but RxJS remains fully supported and is still the right tool for genuine stream composition — multiple async sources, debouncing, cancellation. A new hire has to learn *both* well enough to know which one a given piece of state calls for, and picking wrong here is exactly the kind of subtly-wrong code that passes review by an inattentive reviewer and then compounds.
4. **A large blessed API surface.** First-party router, forms (including the newer signal-based Signal Forms alongside reactive forms), and HTTP client each have their own idiom to learn, on top of the current `@if`/`@for`/`@switch`/`@defer` block control-flow syntax that replaced the older structural directives.

None of that is optional reading — a PR that gets the DI scope wrong, or reaches for a `Subscription` where a `computed` would do, does not compile cleanly in spirit even if it compiles literally, and a good reviewer will bounce it. So the floor is genuinely higher than React's or Vue's: figure real weeks, not days, before a new hire's PRs stop needing structural correction.

The payoff is the second half of the curve, and it is the reason Angular teams defend the front-loading. Once someone has climbed that hill, **the ongoing cost is unusually flat**. Every Angular file in every Angular repo looks approximately the same, because the CLI and the framework's opinionation removed the "which pattern did this team pick" question that React and, to a lesser extent, Vue leave open. `ng update` carries the whole codebase across major versions with automated schematics, so an engineer who ramped up two years ago is not relearning the project every time it upgrades. The ceiling, once reached, stays reached — there is no long tail of ecosystem churn to keep absorbing, because Angular made most of those decisions once, centrally, and keeps them consistent through tooling rather than through tribal knowledge.

### React: the bike — low floor, long tail, and a boundary that never fully closes

React's entry genuinely is the easiest of the three to *start*. A function component, `useState`, a `useEffect` or two, and props flowing down — that is a legitimate mental model an engineer with general JavaScript experience can hold after a day, and it is enough to ship a real, small PR inside the first week. There is no DI container to learn, no CLI-imposed project shape to internalize, no framework-mandated router or HTTP client. **The floor is low because React does not make you learn its opinions before your first PR — it does not have many.**

That absence is exactly where the cost migrates to instead of disappearing, and this is the part "React is easy" conveniently omits. Three things keep the ceiling climbing long after the floor is cleared:

1. **Ecosystem decisions with no default answer.** State management, data fetching, routing, forms, and styling are each a real decision your specific codebase made, and a new hire has to learn *your* answer, not *the* answer — because the next React codebase they touch will have made different ones. There is no `ng update` flattening this; every team's stack is genuinely its own onboarding surface.
2. **The server/client boundary in an RSC app.** React Server Components are production-real in 2026, most maturely in Next.js, and the ecosystem has converged on patterns for them — but teams still report real friction at the server/client seam: which components can use hooks, which can touch the database directly, what crosses the boundary and what cannot. This is not a solved, memorized rule the way "services are injectable" is in Angular; it is ongoing judgment that a new hire keeps getting subtly wrong for months, because the failure mode (a client-only API used somewhere that renders on the server, or a server-only import leaking into client code) often does not fail loudly.
3. **The residual re-render intuition the compiler removes the *work* from, not the *reasoning* about.** React Compiler 1.0, stable since October 2025, auto-memoizes components and hooks at build time, which means a new hire genuinely does not need to hand-write `useMemo`/`useCallback`/`React.memo` correctly anymore to get good performance — a real, measurable reduction in one specific class of subtly-wrong code. But the compiler does not remove the underlying mental model of "this component re-renders when its inputs change, and effects run on a dependency array" — it removes the chore of manually optimizing around that model, not the need to understand it when something genuinely does need to be excluded from a dependency array, or when an effect is doing something an effect should not.

So the shape is inverted from Angular's: cheap to start, and then a long, un-centrally-flattened tail of "which of the thousand ecosystem decisions does this codebase use" and "did that cross the server/client boundary correctly" that keeps producing reviewable mistakes well past the point an Angular engineer's mistakes would have stopped.

### Vue: the gentlest entry, with one real fork in the road

Vue's floor is arguably the lowest of the three. Single-file components read close to plain HTML/CSS/JS, `<script setup>` is the established default authoring form for new code, and the reactivity is proxy-based and intuitive — you mutate a `ref` or a reactive object and the template updates, with none of React's re-render mental model or Angular's DI/CLI/RxJS stack to absorb first. A new hire with general web experience can be shipping real PRs within days, not weeks, and this part of Vue's reputation is earned.

The one place the curve is not simply flat is the **Options-versus-Composition fork**, and it deserves to be named precisely rather than waved at. Composition API is the established default for new Vue code, and `<script setup>` is the standard way to author it. Options API remains fully supported — it is not deprecated, and Vue's dual-API stance is a stable, deliberate choice, not a transition in progress. That is good news for anyone maintaining an older codebase. It is a real cost for anyone onboarding into a **mixed** one, because a codebase old enough to have Options-API components sitting next to newer Composition-API ones asks a new hire to learn two different ways of expressing the same concepts — `data()`/`methods`/`computed` blocks versus `ref`/`computed`/`<script setup>` — and to recognize which idiom a given file is using before touching it. Get that wrong and you get a PR that mixes the two styles inside one component, which is exactly the kind of subtly-wrong-but-technically-working code a distracted reviewer waves through.

The practical takeaway: Vue's floor is low regardless of codebase age, but its ceiling depends heavily on whether the specific codebase you're onboarding into is single-API or mixed. A greenfield Vue app built entirely in Composition API has close to React's low floor with almost none of React's long tail — no server/client boundary equivalent, no comparably fragmented ecosystem, because vue-router and Pinia are the official, near-universal answers rather than one of many equally-valid choices. A Vue 2-era codebase that has been incrementally modernized, by contrast, hands a new hire a real second thing to learn, indefinitely, until the Options-API files are migrated or retired.

### Why raw framework popularity does not settle this

It would be convenient if "more popular framework, easier to hire experienced people who already know it" made this whole analysis moot. It narrows the problem but does not solve it. Even a new hire who already knows React well still has to learn *your* ecosystem stack and *your* server/client boundary conventions — the long tail is per-codebase, not per-framework, so prior React experience shrinks the floor but does not flatten the tail. An experienced Angular engineer, by contrast, transfers almost completely, because the tail was flattened centrally by the framework rather than left for each team to build its own version of. This is the same degrees-of-freedom axis from the governance rung, reappearing here as a hiring-and-training cost rather than a consistency cost — worth cross-referencing rather than re-deriving.

```mermaid
flowchart TD
    Q{"What does your hiring plan\nactually need flattened?"}
    Q -->|"Many new hires,\nfast, ongoing"| Floor["Optimize for a LOW FLOOR"]
    Q -->|"Small, stable team,\nrare turnover, long codebase life"| Ceiling["Optimize for a LOW CEILING cost"]

    Floor --> ReactF["React / Vue: both ship\na real PR in days-to-two-weeks"]
    Ceiling --> AngularC["Angular: front-loaded weeks,\nthen unusually flat forever"]

    ReactF --> Tail{"Is the codebase's ecosystem\nstack + RSC boundary stable\nand documented?"}
    Tail -->|"Yes - one blessed stack,\nwritten idiom guide"| ReactGood["Tail cost shrinks close\nto Vue's"]
    Tail -->|"No - ad hoc, undocumented"| ReactBad["Tail cost keeps climbing\nfor months per hire"]

    AngularC --> Mixed{"Is this Vue, and is the\ncodebase mixed Options/Composition?"}
```

*(Read this as a routing question, not a verdict: the same hiring plan can point at different frameworks depending on which failure — slow onboarding or a long tail of subtle mistakes — actually costs your org more.)*

### Converting the curve into weeks and money

None of the above is decision-grade until it is priced against a specific hiring plan. The method is the same one this whole guide insists on: state your assumptions explicitly, because the entire value of the exercise is in the assumptions being visible and arguable, not in the framework name at the bottom.

**Step 1 — State the hiring plan.** How many engineers, over what window, at what seniority mix, into what kind of codebase (greenfield or an existing one, and if Vue, single-API or mixed)?

**Step 2 — Assign a floor estimate per framework, in weeks**, defined as "weeks until this hire's PRs stop needing structural correction on entry-level framework mistakes." This is a team-specific estimate, not a universal constant — write down what you're assuming and why.

**Step 3 — Assign a ceiling estimate per framework, in weeks**, defined as "weeks until the *specific recurring failure mode* for this framework stops appearing in review." For Angular this is mostly paid once and stays paid. For React this needs an assumption about how stable and documented your ecosystem stack is, because that is the actual lever. For Vue this needs an assumption about whether the codebase is mixed-API.

**Step 4 — Convert weeks to money** using a stated loaded-cost assumption (salary, benefits, overhead — pick a number and say so) and a stated senior-review-tax assumption (how many hours of a senior engineer's time each junior PR consumes above baseline while still on the curve).

**Step 5 — Multiply by headcount and compare total ramp-up cost across frameworks for *this specific plan***, not in the abstract.

### Worked example

Assumptions, stated up front: a team of five new hires joining a mid-size product org over the next two quarters, general web experience but no prior exposure to the specific framework, loaded cost assumed at $2,400/engineer-week, senior review tax assumed at 4 hours/week during the floor period and 1 hour/week during the ceiling period (a stated assumption, not a benchmark).

| | Floor (weeks) | Ceiling (weeks) | Floor cost (5 hires) | Ceiling-period review tax (5 hires) |
|---|---|---|---|---|
| **Angular** (greenfield) | 4 | ~4 (floor and ceiling roughly coincide — front-loaded) | 5 × 4 × $2,400 = **$48,000** | 5 × 4wk × 4hrs × ~$60/hr senior rate ≈ **$4,800**, then near-zero ongoing |
| **React** (greenfield, documented stack, RSC used) | 1.5 | 10 (long tail, assumed partially flattened by a written idiom guide) | 5 × 1.5 × $2,400 = **$18,000** | 5 × 10wk × 1hr × $60/hr ≈ **$3,000**, but continues past week 10 in practice |
| **Vue** (greenfield, single-API) | 1 | 3 | 5 × 1 × $2,400 = **$12,000** | 5 × 3wk × 1hr × $60/hr ≈ **$900** |
| **Vue** (mixed Options/Composition, same headcount) | 1 | 6 (Options-API fork adds real weeks) | 5 × 1 × $2,400 = **$12,000** | 5 × 6wk × 2hr × $60/hr ≈ **$3,600** |

Read this table for its *shape*, not its exact dollars — the dollars are only as good as the assumptions above them, and you should rebuild it with your own numbers before it means anything for a real decision. What the shape shows: React and Vue win decisively on floor cost for this plan, because five people all clear the entry bar in weeks rather than a month. Angular's floor cost is real money up front. But if the ceiling estimate for React's stack is wrong — if there is no idiom guide and the tail runs longer than assumed — the total cost curve inverts within a couple of quarters, because Angular's ceiling cost is a one-time, front-loaded number while React's is an ongoing tax that this table almost certainly understates for an undocumented codebase.

### The levers that flatten each curve

The point of separating floor from ceiling is that different interventions attack different parts of the curve, and spending effort on the wrong one wastes it.

- **A starter template.** Attacks the floor for all three, and attacks Angular's floor hardest, because a template that already encodes the DI/routing/forms decisions removes exactly the front-loaded conceptual weight a new hire otherwise has to absorb cold.
- **A written idiom guide.** This is the single highest-leverage lever for React specifically, because React's long tail is precisely "which of the many valid choices did *this* codebase make" — writing that down converts an open-ended ecosystem question into a lookup. It is close to irrelevant for Angular, which already answers this question centrally, and moderately useful for Vue as a place to state "this codebase is Composition-API-only, do not add Options-API code."
- **Pairing.** Attacks the ceiling for all three by catching the subtly-wrong-code failure mode in real time rather than after it merges — most valuable exactly where the ceiling is highest, which is React's ecosystem/boundary judgment and Vue's mixed-API fork.
- **An internal component library.** Flattens the floor and part of the ceiling simultaneously for React and Vue, because it pre-answers a slice of the ecosystem-decision problem (styling, common patterns) the same way Angular's first-party pieces do natively.
- **The willingness to say no to a second way of doing something.** This is the lever behind Angular's flat ceiling, made explicit: every time a team lets a second state-management library, a second form pattern, or — in Vue — a second authoring API creep into a codebase "because someone preferred it," they are manually re-adding the tail that Angular's opinionation removes by default. Angular teams get this for free from the framework. React and Vue teams have to enforce it themselves, and the enforcement is the actual lever, not a personality trait of the framework.
- **Retiring the Options-API surface, for Vue specifically.** The direct fix to the one named fork: a scheduled or opportunistic migration of remaining Options-API components removes the fork entirely rather than managing around it forever. Not always worth the diverted time — see the migration-cost reasoning in [./L08-migration-and-inherited-codebase.md](./L08-migration-and-inherited-codebase.md) before committing to it as a project rather than an incremental cleanup.

---

## The workflow (copy this)

Run this against a real or realistic hiring plan.

**Step 1: Write the hiring plan.** Headcount, timeframe, seniority mix, and — critically — whether the codebase is greenfield or existing, and if Vue, whether it is single-API or mixed.

**Step 2: For each framework in contention, write the floor estimate in weeks**, with the one-sentence reason: what specifically does a new hire have to absorb before their first PR stops needing structural correction?

**Step 3: For each framework, write the ceiling estimate in weeks**, naming the *specific recurring failure mode* that estimate is tracking — the wrong-injection-scope comment, the ecosystem/boundary comment, the mixed-API-habit comment. A ceiling estimate with no named failure mode is not measuring anything.

**Step 4: State your money assumptions explicitly** — loaded cost per engineer-week, senior review tax during floor and ceiling periods. Mark them as assumptions, not facts, and note who could challenge them.

**Step 5: Build the table.** Floor cost and ceiling-period cost per framework, multiplied by headcount, for this specific plan.

**Step 6: Name the three interventions that most shorten the curve you actually chose**, using the lever list above as the menu, and say which part of the curve each one attacks.

---

## Produce the artifact

### Template

```markdown
## Ramp-Up Model: [org / team name]

### Hiring Plan
- Headcount: [N]
- Timeframe: [window]
- Seniority mix: [assumption]
- Codebase: [greenfield / existing — if Vue, single-API or mixed]

### Floor and Ceiling Estimates

| Framework | Floor (weeks) | What clears at the floor | Ceiling (weeks) | Named recurring failure mode tracked |
|---|---|---|---|---|
| [Framework A] | | | | |
| [Framework B] | | | | |

### Money Assumptions (stated, not sourced as fact)
- Loaded cost per engineer-week: [$X]
- Senior review tax, floor period: [Y hrs/week]
- Senior review tax, ceiling period: [Z hrs/week]

### Total Ramp-Up Cost by Framework
[Table: floor cost + ceiling-period cost x headcount, per framework]

### Chosen Framework and Curve Tradeoff Accepted
[One paragraph: which curve you optimized for, and what you are accepting on the other axis.]

### Three Interventions to Shorten the Curve
1. [Intervention] — attacks [floor / ceiling] because [reason]
2. [Intervention] — attacks [floor / ceiling] because [reason]
3. [Intervention] — attacks [floor / ceiling] because [reason]
```

---

## Pitfalls

### Pitfall 1: Quoting "easy to learn" as a single number

The most common mistake in this whole domain. "React is easier to learn than Angular" is true of the floor and often false, or at least unproven, of the ceiling. Any framework recommendation that cites learning curve without saying which end it means has not actually made an argument.

**Fix:** Force the floor/ceiling split every time the phrase "easy to learn" appears in a real conversation. Ask "easy to start, or cheap to keep correct?"

### Pitfall 2: Estimating Angular's floor from someone who already knows it

Angular's floor estimate collapses to almost nothing for an engineer who has used Angular before, which tempts teams to under-price it for genuinely new hires. The floor number this rung cares about is for someone with general web experience and *no* prior exposure to this specific framework — check the hiring plan's actual candidate pool before borrowing an insider's intuition.

### Pitfall 3: Treating React's tail as fixed rather than as a lever

Teams sometimes price React's ceiling as an inherent framework cost, when in practice it is mostly a function of how documented and consistent the specific codebase's ecosystem choices are. A codebase with a written idiom guide and one blessed stack has a React ceiling much closer to Vue's than to the undocumented-worst-case number. Price the tail for *your* codebase's actual discipline level, not for React in the abstract.

### Pitfall 4: Assuming Vue's Options/Composition fork applies to every Vue codebase

A greenfield Vue app built entirely with `<script setup>` and Composition API has no meaningful fork at all — this pitfall only bites mixed-vintage codebases. Do not import the fork's cost into a decision about a clean, modern Vue app.

### Pitfall 5: Skipping the money conversion because the assumptions feel arbitrary

Every assumption in the worked example above is arguable, and that is the point, not a flaw. A ramp-up estimate that stays in vague words ("Angular takes longer to onboard") never gets challenged, revised, or believed by a skeptical stakeholder. Converting to weeks and dollars — even with soft, stated assumptions — is what makes the estimate falsifiable and therefore usable in a real budget conversation.

### Pitfall 6: Forgetting that the ceiling never fully closes for anyone

Even Angular's flat ceiling is flat, not zero — new hires still write bugs, just not the *specific* DI/signals/CLI category of bug this rung tracks. Do not oversell any framework's ceiling as "solved." The claim is narrower and more defensible: the recurring, framework-specific failure mode stops recurring, not that all mistakes stop.

---

## Terms used

**Floor:** Time until a new hire, with general web experience and no prior exposure to the specific framework, can ship a real, reviewable PR of ordinary difficulty without structural correction.

**Ceiling:** Time until a new hire's code stops requiring the *same named category* of review comment specific to that framework's failure mode — not a claim that they stop making mistakes generally.

**Front-loaded cost:** A learning cost concentrated early, before a new hire's first productive contribution, as opposed to spread across their first months or years.

**Long tail:** An ongoing, per-codebase learning cost that does not resolve at a fixed point, because it depends on decisions the framework left open rather than decisions the framework made centrally.

**Options-versus-Composition fork:** The specific Vue onboarding cost that appears only in codebases old enough to mix Options-API and Composition-API components, requiring a new hire to learn and correctly distinguish both idioms.

**Senior review tax:** The additional senior-engineer time consumed reviewing and correcting a new hire's PRs while they are still on a framework's learning curve, above the review cost of an already-ramped engineer.

**Idiom guide:** A written, team-specific document naming the one blessed way to do each open ecosystem decision (state, data fetching, forms, styling) in a codebase — the primary lever for flattening React's or a mixed Vue codebase's long tail.

---

## Going deeper

- [../concepts.md](../concepts.md) — the full ladder overview and how this rung fits between governance (rung 5) and ecosystem/meta-frameworks (rung 7).
- [./L05-degrees-of-freedom-and-governance.md](./L05-degrees-of-freedom-and-governance.md) — the governance rung this one draws on directly: Angular's flat ceiling and React's/Vue's long tail are the hiring-cost expression of the same degrees-of-freedom axis.
- [./L07-ecosystem-and-meta-frameworks.md](./L07-ecosystem-and-meta-frameworks.md) — the next rung, where the "ecosystem decisions with no default answer" driving React's tail get named and mapped concretely, meta-framework by meta-framework.
- [./L08-migration-and-inherited-codebase.md](./L08-migration-and-inherited-codebase.md) — for the Vue Options-to-Composition migration decision as a costed project rather than a permanent tax.
- [../../react/_index.md](../../react/_index.md), [../../vue/_index.md](../../vue/_index.md), [../../angular/_index.md](../../angular/_index.md) — the full depth ladders for each framework's actual concepts, which is where the floor and ceiling estimates in this rung's worked example ultimately have to be validated against real material, not guessed from a table.

---

## Check yourself

<details><summary>Questions</summary>

1. Define "floor" and "ceiling" precisely enough that someone could disagree with your framework ranking on one axis without disagreeing on the other.
2. Why does Angular's ceiling estimate roughly coincide with its floor estimate, while React's ceiling estimate is a much larger number than its floor?
3. Name the one intervention that most directly attacks React's long tail, and explain why it does almost nothing for Angular.
4. A colleague says "Vue is the easiest of the three, full stop." What question do you ask before agreeing?
5. In the worked example's table, what single assumption — if wrong — would most likely flip the total-cost ranking between React and Angular?

</details>

<details><summary>Answers</summary>

1. Floor: time until a new hire with general web experience and no prior exposure to the specific framework can ship a real PR without structural correction — an entry-cost measurement. Ceiling: time until the *specific, named* recurring framework failure mode stops appearing in that engineer's PRs — a steady-state correctness measurement. They are different quantities because a framework can be cheap to start and expensive to master (React) or the reverse (Angular), so ranking one does not determine the other.

2. Because Angular front-loads almost all of its framework-specific learning — DI, CLI structure, signals-vs-RxJS, the blessed API surface — into the period before a new hire's PRs are considered structurally sound, and once absorbed, the framework's own opinionation and `ng update` migrations keep that knowledge valid indefinitely, so there is little left to keep learning. React's floor is cheap because it imposes almost no opinions up front, which means the cost that Angular pays early gets paid by React later and repeatedly, as an open-ended tail of ecosystem decisions and server/client boundary judgment that never gets centrally resolved.

3. A written idiom guide — because React's tail is specifically "which of many valid answers did this codebase choose," and a guide converts that into a lookup rather than an open question. It does little for Angular because Angular already answers those same questions centrally through the framework itself; there is no open decision space for a guide to document.

4. Ask whether the codebase they mean is single-API (Composition-only, likely greenfield) or a mixed Options/Composition codebase — because Vue's floor is low either way, but the "easiest, full stop" claim only holds without qualification for the single-API case; a mixed codebase adds a real, named ceiling cost the blanket claim ignores.

5. The assumption that React's stack is documented and consistent enough for the idiom guide to actually flatten the ceiling to 10 weeks. If the real codebase has no idiom guide, inconsistent ecosystem choices across teams, or heavy undocumented RSC boundary judgment, React's ceiling estimate is understated and its ceiling-period cost keeps compounding past the table's assumed window — at which point Angular's one-time front-loaded cost can become the cheaper total even though it looked more expensive at first glance.

</details>

## TL;DR

- "Easy to learn" collapses two different measurements: the **floor** (weeks until a new hire ships a real PR without structural correction) and the **ceiling** (weeks until their framework-specific mistakes stop recurring) — and the three frameworks rank differently on each.
- **Angular** front-loads a real conceptual stack — DI, CLI structure, the signals-versus-RxJS judgement, a large blessed API surface — into a genuinely higher floor, then pays off with an unusually flat ceiling because the framework's opinionation and `ng update` migrations keep everyone's knowledge centrally valid.
- **React** has the cheapest floor of the three because it imposes almost no opinions up front, but that cost migrates into a long, un-centrally-flattened tail of ecosystem decisions and server/client boundary judgment in RSC apps — a tail React Compiler 1.0 makes cheaper (no more hand-memoization) but does not eliminate.
- **Vue** has the gentlest floor overall, and stays that way for a single-API (Composition-only) codebase; a mixed Options/Composition codebase adds one specific, nameable ceiling cost that does not exist in a clean modern Vue app.
- Convert the curve to weeks and dollars against a real hiring plan, with assumptions stated explicitly and open to challenge — a vague "X takes longer to ramp" never survives a budget conversation, a costed table does.
- The interventions that flatten each curve are different levers for different problems: starter templates and idiom guides attack the floor and the tail respectively; pairing and an internal component library attack the ceiling; and the willingness to say no to a second way of doing something is the manual version of the discipline Angular gets from the framework for free.
