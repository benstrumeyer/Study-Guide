# Reading the Real Constraints Before Naming a Framework

> Before you can choose React, Vue, or Angular, you have to build the sheet that makes the choice for you — and learn to distrust every reason you were about to give instead.

**Tier:** Beginner
**Lesson:** L02

## Intuition

Imagine you're buying a car, and someone asks "what should I buy?" before telling you anything about yourself. Do you drive 5 miles a day or 500? Do you haul lumber or commute solo? Do you live somewhere it snows six months a year? Is your budget $8,000 or $80,000? Nobody sane answers "buy a Miata" before that conversation happens — and yet this is exactly how framework decisions get made every day. Someone asks "React or Vue or Angular?" and gets an answer before anyone has said how big the team is, what it already knows, what industry it's shipping into, or how long the thing needs to live.

The car question and the framework question have the same shape: the right answer is a *function of your constraints*, not a property of the car (or the framework). A Miata isn't a bad car. It's a bad answer to "what do I buy to move my family and a fridge across three states." React isn't a bad framework. It's a bad answer to "my team is four Angular devs who ship to a regulated healthcare client and need one blessed way to do things for the next eight years."

This lesson is about building the sheet of facts that has to exist *before* a framework name gets written down anywhere. Get the sheet right, and the framework choice often becomes almost mechanical — the sheet does the deciding, you just read off the answer. Get the sheet wrong — or skip it and reach for a name first — and you'll spend the next two years justifying a decision you never actually made, you just picked.

## What's actually happening

Here's the failure mode in slow motion, because it's worth seeing exactly how it happens so you recognize it in the room.

A tech lead has used React for six years. A new project starts. Someone asks "what should we build this in?" The tech lead says "React" in under two seconds, with total confidence. Nobody asked a single question about the team, the client, the timeline, or the platform. That confidence *feels* like expertise. It is actually the opposite: it's a decision made entirely from personal history, dressed up as a technical judgment. The tell is the speed. Real constraint-driven decisions take longer than two seconds, because you have to go collect the facts first.

This isn't a hypothetical. It's the modal way framework decisions actually get made in industry, and by 2026 it's a worse mistake than it used to be, not a better one — because the thesis of this whole guide is that the frameworks converged. Read the companion lessons on [react](../../react/_index.md), [vue](../../vue/_index.md), and [angular](../../angular/_index.md) and you'll find all three now ship automatic fine-grained update tracking, Vite-based tooling, server rendering, and mature ecosystems. The performance gap that used to justify snap decisions ("React is faster, ship it") has been compiled and signal-tracked away — see [frontend-architecture-tradeoffs](../../frontend-architecture-tradeoffs/_index.md) for the full decision process this lesson feeds into. What's left to differentiate on is almost entirely *organizational*: who you can hire, who enforces consistency, how fast people ramp, and what you already have running in production. None of that lives in the framework. All of it lives in your constraint sheet.

So the actual work of "choosing a framework" is mostly the work of *finding out things about your own organization that you don't currently know*, followed by a comparatively short step of reading a table. Most teams skip straight to the table. This lesson makes you build the sheet first.

### The constraint sheet

Treat this as a form you fill out — literally, write it down, don't do it in your head — before any framework name enters the conversation. Eight rows. Each one is a question about *your* situation, not about the frameworks.

**1. Team size and shape.** How many engineers, at what levels, organized how? A 3-person startup team and a 40-person team split across four squads are answering a completely different question even if the app looks similar. A tiny team can tolerate more decisions-per-day (fewer people to disagree). A large team drowns in unmade decisions unless something forces convergence.

**2. Existing skills.** What does the team already know, right now, not what they're willing to learn? Be honest about the gap between "we could learn Angular" and "three of us have shipped production Angular before." Ramp-up cost is real money and real calendar time — [L06](./L06-ramp-up-and-learning-curve.md) goes deep on this axis specifically.

**3. Hiring market.** Who can you actually hire, in your location, at your budget, on your timeline? Not "which framework has more jobs" — that's the market from the *employer's* side. You need the inverse: how deep is the *candidate* pool for the framework you're considering, given your specific constraints (remote vs. onsite, contractor vs. FTE, salary band, visa sponsorship or not)? [L04](./L04-hiring-pool-as-architecture.md) is the full lesson on this.

**4. Timeline hardness.** Is the deadline a real external commitment (a client contract, a compliance date, a fundraising milestone) or a soft internal target that can slip two weeks without consequence? A hard deadline six weeks out is itself a constraint that can outrank almost everything else — you may not have the runway to ramp anyone up on anything new, no matter how good it'd be in year two.

**5. Platform surfaces.** Web only? Web plus native mobile? If you need to share code with a mobile app, that's not a "nice to have," it's often the single most decisive fact on the whole sheet — React Native's tie to React is a real, structural pull, not a marketing claim, and no equivalent exists for Vue or Angular.

**6. Industry and compliance posture.** Are you shipping to a regulated industry — finance, healthcare, insurance, government? Do you need long audit trails, predictable upgrade paths, and defensible "why did we choose this" documentation for a compliance review three years from now? This doesn't mechanically pick a framework, but it changes how much you weigh "one blessed way to do things" against "maximum flexibility."

**7. Codebase lifespan.** Is this a six-week prototype you'll throw away, an MVP you hope survives to Series A, or a system-of-record you expect to still be running in 2036? The honest answer changes how much migration cost and upgrade discipline should weigh in your decision — see [L08](./L08-migration-and-inherited-codebase.md).

**8. Existing code.** Is there already a codebase? What's it written in? Rewriting a working system in a different framework is a cost that has to be justified on its own terms, separately from whether the new framework is "better" in the abstract. If you already have 200,000 lines of Angular, the bar for switching isn't "is Vue nice," it's "is Vue nice enough to justify a rewrite with its own budget, timeline, and risk of stalling out at 60% migrated."

Notice what's *not* on this list: raw rendering benchmarks, GitHub star counts, which framework a conference talk was excited about, which framework is "more modern." Those aren't constraints on your organization. They're properties of the tools, and by 2026 the tools have converged enough on the properties that used to matter that they're close to noise. [L01](./L01-convergence-reality.md) makes the full case for why. This lesson is about the eight rows that are actually about *you*.

Fill in all eight honestly before anyone says "React" or "Vue" or "Angular" out loud. That ordering — constraints first, name second — is the entire discipline this lesson is trying to install. The name should be the *output* of the sheet, never an input to it.

## The workflow (copy this)

1. **Block time before the framework conversation, not during it.** Get the constraint sheet filled out in a separate meeting or doc, ideally by someone who has to defend it later (see [L09](./L09-decision-record-and-defense.md)). If "what framework?" comes up in the same breath as "what are we building?", you're already at risk of skipping the sheet.
2. **Write down the eight rows with real answers**, not aspirational ones. "Existing skills: the team could learn Vue" is not a real answer. "Existing skills: 1 of 5 engineers has shipped Vue, the rest are React-only" is a real answer.
3. **Circle the row that's hardest to change.** Team skill can shift over months. A hard compliance deadline six weeks out cannot. An existing 150k-line codebase cannot be wished away. This is the binding constraint — see below — and it should visibly dominate the rest of the sheet.
4. **Only now open the framework comparison** — [L03](./L03-three-architectures-honestly.md) for the honest technical comparison of the three architectures.
5. **Check every candidate justification against "what would have to be true."** Use the section below as the filter. If a reason someone gives doesn't survive that question, it doesn't go on the sheet.
6. **Write the decision record while the reasoning is fresh** — don't do this from memory two weeks later. [L09](./L09-decision-record-and-defense.md) gives you the format.

## Produce the artifact

Take a real (or realistic) project you're close to — current job, a side project, something from your own history — and produce two things:

**A.** A filled-out eight-row constraint sheet, written as plain prose or a table, one to three sentences per row, honest about gaps ("we don't actually know our hiring market for Vue in this metro" is a valid, useful answer).

**B.** One sentence naming the binding constraint — the single row that, if it flipped, would change your answer — and one sentence naming the condition under which it *would* flip. Example shape: "The binding constraint is the existing 80k-line Angular codebase; that stops binding if leadership approves a 12-month rewrite budget, which nobody has proposed."

If you can't identify a binding constraint, that's a signal worth sitting with: either your sheet is too vague to have found one yet, or your situation is genuinely open and the decision should be made on softer factors (team preference among equally-qualified options is a legitimate tiebreaker — it's just not a legitimate *starting point*).

## Pitfalls

**"The team likes it."** Ask: what would have to be true for this to be decisive? Answer: it's decisive when every other row on the sheet is roughly tied — same hiring depth, same skill overlap, no hard platform or compliance pull either way. That situation exists, and when it does, team morale is a perfectly good tiebreaker. The mistake is using it as the *first* reason instead of the *last* one. "We like React" said before the sheet is filled out is not a technical decision, it's a preference wearing a technical decision's clothes.

**"It's fastest."** Ask: fastest at what, measured how, and does it matter at your scale? By 2026 this claim is close to meaningless on its own terms — see [L01](./L01-convergence-reality.md) for exactly why all three converged on automatic fine-grained updates and stopped differentiating meaningfully on synthetic benchmarks. What would have to be true for raw framework speed to be decisive: you'd need a workload where the framework's render/reactivity layer is the actual bottleneck, not network waterfalls, bundle size, hydration, or third-party scripts — which is a narrow and unusual case for a typical CRUD or content app. If someone brings you a benchmark, the first question is "which layer of the stack does this even isolate?"

**"It's what my last company used."** Ask: was your last company's context actually this company's context? Same team size? Same industry? Same platform needs? Same codebase age? Familiarity is real and it's not worthless — it lowers your own personal ramp-up cost to zero, which is a legitimate input to row 2 (existing skills). The mistake is treating your personal familiarity as if it were the *team's* familiarity, or the *hiring market's* depth, or a fact about the framework's fitness for this project. It's one engineer's data point smuggled in as an organizational conclusion.

**Stars, hype, "what's modern."** Ask: what would have to be true for popularity itself to be the decisive factor? Genuinely: it's a fair proxy for row 3, hiring pool depth, and for ecosystem long-tail (third-party libraries, Stack Overflow answers, AI-assistant training data coverage) — see [L07](./L07-ecosystem-and-meta-frameworks.md). But "trending" and "hiring pool depth in my metro at my budget" are not the same fact, and star counts don't tell you whether the specific 40 people you could realistically hire in the next quarter know the framework. Convert the vibe into a real number from row 3 before it's allowed on the sheet.

**Skipping the sheet because "obviously it's React" (or Vue, or Angular).** Sometimes the sheet really does converge fast — an existing 300k-line Angular monorepo with a healthcare client and a team of Angular veterans has an obvious answer, and that's fine, you don't need to agonize. The pitfall isn't reaching an obvious answer quickly. It's reaching it *without ever having looked at the sheet*, so that when someone asks "why," the honest answer is "I didn't check" instead of "I checked, and every row pointed the same way."

## Terms used

- **Constraint sheet** — the eight-row inventory of organizational facts (team, skills, hiring, timeline, platform, industry, lifespan, existing code) gathered before naming a framework.
- **Binding constraint** — the single row on the sheet that is hardest to change and therefore dominates the decision; the one row that, if it flipped, would flip the answer.
- **Convergence thesis** — the claim (see [L01](./L01-convergence-reality.md)) that React, Vue, and Angular reached equivalent automatic-update-tracking outcomes by different mechanisms, so raw performance stopped being a differentiator by 2026.
- **Tiebreaker vs. starting point** — the distinction this lesson insists on: preference, familiarity, and popularity are legitimate *tiebreakers* once the constraint sheet is tied, but illegitimate as the *first* reason offered.

## Going deeper

- [L01 — The Convergence Reality](./L01-convergence-reality.md): why the performance argument stopped working, in full.
- [L03](./L03-three-architectures-honestly.md): the honest technical comparison you run the constraint sheet against.
- [L04](./L04-hiring-pool-as-architecture.md): row 3 (hiring market) expanded into its own lesson.
- [L06](./L06-ramp-up-and-learning-curve.md): row 2 (existing skills) expanded.
- [L08](./L08-migration-and-inherited-codebase.md): rows 7 and 8 (lifespan, existing code) expanded.
- [L09](./L09-decision-record-and-defense.md): how to write the sheet down so it survives being questioned later.
- For the frameworks themselves, not the decision process: [react](../../react/_index.md), [vue](../../vue/_index.md), [angular](../../angular/_index.md), and [frontend-fundamentals](../../frontend-fundamentals/_index.md) for the underlying concepts the frameworks all build on.

## TL;DR

Fill out the constraint sheet — team size/shape, existing skills, hiring market, timeline hardness, platform surfaces, industry/compliance posture, codebase lifespan, existing code — before any framework name gets said out loud. The framework should be an *output* of that sheet, never an input to it. "The team likes it," "it's fastest," "it's what my last company used," and star counts are all *sometimes* legitimate — but only as tiebreakers once the sheet is roughly tied, never as the first reason offered. Find the binding constraint — the hardest-to-change row — and let it visibly dominate the decision. By 2026, with React, Vue, and Angular converged on the technical fundamentals, the sheet is doing almost all of the real work.

<details>
<summary>Check yourself (free recall)</summary>

- Name all eight rows of the constraint sheet without looking back at the lesson.
- What is a "binding constraint," and why does identifying it matter more than filling out the other seven rows perfectly?
- Take "we picked React because it's fastest." What question do you ask to test whether that reason is legitimate, and what would have to be true for the answer to be "yes, that's a valid reason here"?
- Why is "the team likes it" sometimes an acceptable reason and sometimes not? What's the difference between the two cases?
- In one sentence, why did the convergence of React, Vue, and Angular on automatic update-tracking make the constraint sheet *more* important, not less?

</details>
