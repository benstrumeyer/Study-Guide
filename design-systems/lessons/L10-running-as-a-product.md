# Running the System as a Product: Strategy, Build-vs-Buy, and Measuring Value

> **A design system that cannot tell its value story will lose its funding**: mastery means running the system as a long-lived internal product — with a roadmap, a budget you must re-earn, and a narrative that leadership believes.

**Tier:** Master  ·  **Lesson handle:** A design-system product strategy: a layered build-vs-buy decision with TCO reasoning, a sequenced investment roadmap, the adoption and value metrics you would report to leadership, and a written trigger for when to sunset or re-platform.

---

## Intuition

Imagine a city that decided, decades ago, to build its own water utility instead of connecting to the regional grid. The city engineers laid pipe, built treatment plants, hired operators, and trained crews. For years nobody asked whether the investment was worth it — the taps worked. Then a new mayor arrived. She asked a simple question: "What does this cost us per year, and what would we pay if we just bought water from the county?" Nobody had a good answer. The infrastructure was embedded. The staff was committed. The pipes were in the walls. And the city had never built a habit of measuring what the utility delivered, because everyone assumed the alternative — no running water — was too awful to contemplate.

A design system is that utility. It is infrastructure. It has customers (your product teams), a budget it must continually re-earn, and embedded pipe that is expensive to rip out once teams build on it. Like any utility, it can be taken for granted when it is working and blamed loudly when it is not. Its operators — the system team — can become invisible to leadership until something breaks or the bill comes due. And like a utility that stopped modernizing its treatment plant, a system that was built for the company's last architectural moment will increasingly fail to serve the company's current one.

The master rung is not about a new technical skill. Every prior rung gave you a technical skill: tokens, theming, components, docs, Figma parity, accessibility, governance, versioning. This rung is about taking all of those dials and running them as a coherent business. You are the utility operator and the utility's advocate. You must know what you built, what it costs, what it saves, what it cannot do, and when the right move is to tear it out and connect to the county grid instead.

---

## What's Actually Happening

### The system as a product, not a project

Most design systems start as projects. A team has a problem — too much inconsistency, too slow to ship, too many accessibility failures — and they build something to fix it. Projects have a defined endpoint. Products do not. A product has users who depend on it, a roadmap that evolves with their needs, a backlog that is never fully empty, and stakeholders who want to see evidence that the investment is paying off.

The moment you ship a system that other teams build on, you have crossed from project to product, whether you acknowledged it or not. Teams now have a dependency. Their velocity depends partly on yours. Their quality floor depends on your quality floor. Their accessibility posture depends on yours. Treating the system as a finished project — "we shipped v1, let's staff down" — is the single fastest way to kill it. The system will drift from the product, teams will route around it, and within a year you will have the same fragmentation problem you started with, plus a legacy library nobody trusts.

Running it as a product means accepting a permanent operating model: users, roadmap, iteration, measurement, stakeholder communication, and a funding argument that you rebuild at least once a year.

### Users, roadmap, stakeholders, and funding

Your users are not the end customers of your company's product. They are the engineers, designers, and product managers who build those products. They have real jobs to do. They will use your system if and only if using it is faster, more correct, and less painful than building their own. That calculus is not fixed — it shifts as the product evolves, as the org restructures, as new frameworks arrive. You must treat them like a product manager treats their users: talk to them regularly, observe where they get stuck, track where they file workarounds, and prioritize against what unblocks them most.

Your roadmap should be sequenced against that user research, against the company's architectural direction, and against your honest assessment of what is locked versus what needs to stay flexible. Rung 9 taught you how to govern contributions. This rung asks you to sequence them. Not everything a user requests should go on the roadmap. Not everything on the roadmap is equally valuable. A good roadmap argument says: here is what we are building next, here is why it matters to product teams, here is what it saves the company, and here is what we are explicitly not building and why.

Your stakeholders are anyone with budget authority or strategic interest in the system: engineering leadership, design leadership, product leadership, and sometimes finance. They are not your daily users. They will not read component documentation. They need a different communication layer: a periodic value report, a clear funding ask, and a narrative they can relay upward without misrepresenting what you do.

Funding for a design system is almost always indirect — headcount allocated to a shared platform team, not a line item someone can cut in a quarter. That indirectness makes it fragile. When the company runs a headcount reduction, shared platform teams get scrutinized hard because their output is not a shipped feature. If you have never built the habit of measuring and communicating value, you are a sitting target.

### Composing the prior rungs into one coherent strategy

Every decision from rungs 1 through 9 has a dial position. The question at the master level is: do your dial positions form a coherent whole, and does the sequence in which you locked them make sense?

Some dials should be locked early and held firmly: your token architecture (rung 2–3), your semantic aliasing strategy (rung 3), your theming model (rung 4), and your accessibility defaults (rung 8). These are foundations. Once product teams build on them, changing them is a migration that ripples across every surface. Getting them right early is dramatically cheaper than retrofitting.

Other dials should stay flexible longer: the exact component scope (rung 5), the documentation tooling (rung 6), the Figma sync mechanism (rung 7). These are high-churn surfaces. The design tool will evolve. The component library needs will shift as new product areas open. Locking these prematurely either means painful migration later or, worse, means the system can't follow the product where it goes.

A coherent strategy states, explicitly, which decisions are locked and which remain open — and why. It communicates to stakeholders that the system is not a black box of indefinite cost but a layered investment with defensible sequencing.

### Build-vs-buy per layer, not once

The build-vs-buy question is not a single decision made at the beginning of the system's life. It is a per-layer, periodic decision that should be revisited when the layer's constraints change. At the master level, you need to hold three honest models in your head simultaneously.

**Model A: Adopt a mature off-the-shelf system wholesale.** You use an established open-source design system — something with wide adoption, extensive documentation, and its own accessibility investment — and you layer your brand on top through theming. The value proposition is time: you skip years of foundational work. The cost is that the system was not built for your product's specific needs, your brand expression is constrained by what the off-the-shelf system supports, and you take on a dependency on an external roadmap you do not control. If the off-the-shelf project slows its accessibility coverage, you slow yours. If it makes a breaking architectural change, you absorb it.

**Model B: Build on headless primitives.** You adopt a behavior-and-accessibility layer — a library that provides correctly implemented interactive behavior (focus management, ARIA patterns, keyboard handling) with no styling opinion — and you build your own styled components on top. You own the design completely. You benefit from concentrated accessibility expertise you would struggle to replicate. The cost is that you are now responsible for every pixel, every token, every variant. You have more work than Model A and less than Model C.

**Model C: Own the full stack.** You build tokens, components, behavior, documentation, and tooling from scratch. This gives you the maximum control and the maximum cost. It is justified when your product has genuinely unusual interaction patterns that no off-the-shelf system handles, when your brand expression is too distinctive for a theming layer to accommodate, when you are at a scale where the talent and investment are available, or when a prior off-the-shelf choice has accumulated so much drift from your product that re-platforming is cheaper than continuing to maintain the gap.

The honest mistake most teams make is choosing Model C by default — not-invented-here, the assumption that their product is special enough to justify owning everything — without doing the math on what that actually costs. Model C is rarely the right starting point. It is sometimes the right destination after you have outgrown Model B.

### TCO reasoning

Total cost of ownership is the concept that saves you from bad build-vs-buy arguments. A shallow buy argument says: "this open-source library is free." A shallow build argument says: "we'll have full control." TCO forces you to add up all the costs that are easy to forget.

For a layer you buy or adopt, TCO includes: the engineering time to evaluate the library and negotiate the initial adoption decision; the ongoing work of staying current with upstream releases (often significant if the upstream team moves quickly); the effort to extend the library where it does not cover your needs; the risk exposure when it does not cover an accessibility requirement you are liable for; the eventual migration cost if the library's architecture diverges from yours; and the cost of friction — every time your developers hit a wall in the off-the-shelf system and spend an afternoon understanding whether to hack around it or file an upstream issue, that is a real cost that never appears on a procurement invoice.

For a layer you build, TCO includes: the initial build cost (often underestimated, especially for accessibility, theming, and documentation); the ongoing maintenance tax — the cost of keeping the layer current as browsers evolve, as your own product evolves, as new accessibility requirements emerge; the governance burden — the human cost of reviewing contributions, communicating changes, writing migration guides, and managing deprecations (everything rung 9 taught you, as a line item); the cost of drift — when you own the stack, the risk that your system drifts from the product's real needs is yours to manage, and the compounding cost of that drift is substantial; and the onboarding cost — every new engineer, designer, and product manager who joins the company needs to learn your system, and that cost is real and ongoing.

A good TCO analysis is not a precise spreadsheet. Precise numbers give false confidence. It is an honest qualitative comparison of the two or three viable options across these dimensions, with a clear statement of which assumptions are driving the conclusion.

### Measuring value

Leadership needs evidence. "The system is healthy" is not evidence. "We shipped components" is output, not outcome. You need metrics that connect the system's output to business value, and you need a reporting cadence that keeps those metrics visible.

**Adoption** is the foundational metric. It measures the degree to which product teams are consuming the system rather than reinventing it. You can measure it at the component level (what percentage of instances of a given UI pattern use the system's component?), at the surface level (what fraction of your product's screens are built primarily on system components?), and at the team level (how many product teams have integrated the system into their workflow?). Adoption is a leading indicator: if it is declining, everything else will eventually decline with it.

**Engineering hours saved** is the metric leadership most wants to see and the hardest to measure honestly. The standard approach is to estimate the time it takes to build and maintain a UI pattern from scratch versus consuming it from the system, multiply by the number of instances across the product, and derive a rough figure. The numbers will be imprecise. State the assumptions explicitly. A directionally honest number stated with clear assumptions is more credible than false precision.

**Consistency** is measurable but indirect. One approach is to track the number of visual or behavioral discrepancies caught in design review or QA that were caused by teams not using the system. Another is to track the ratio of "system components used" to "custom one-off implementations" in code review over time. Consistency directly affects user trust, brand coherence, and the speed of future design changes.

**Accessibility coverage** is increasingly a compliance and legal question, not just a quality question. Track what percentage of your interactive components have passed accessibility audit. Track whether new surfaces are being built on system components (which carry a11y by default) or on custom code (which may not). This metric often resonates with legal and risk teams in ways that pure engineering metrics do not.

**Time to ship a new surface** is a lagging but powerful indicator. When a new product team starts a project, how long does it take them to get to their first usable UI? Teams building on a mature design system can move dramatically faster in the early phases than teams assembling their own primitives. Tracking this over time and comparing system-using teams to teams who rolled their own makes the value story concrete.

### Diagnosing bypass

When teams route around the system, the natural response is frustration: they are fragmenting the product, incurring technical debt, making your metrics look bad. But bypass is not a discipline problem. It is a diagnostic signal.

Teams bypass the system for three reasons, and each has a different fix. The first is friction: consuming the system is harder than it should be. Installation is complex. Documentation is incomplete. The API requires reading source code to understand. The fix is investment in the developer experience of the system itself — the system's own onboarding, documentation, and API ergonomics.

The second is gaps: the system does not cover what they need. They have a legitimate requirement that is not in the library, and building on top of what the system provides does not get them there easily. The fix is roadmap prioritization: if this gap is real and recurring, it belongs on the roadmap. If it is genuinely one-off, the fix is better guidance on when to go off-system and how to do it in a way that does not fragment the token layer.

The third is trust: the system has failed them before — shipped a breaking change without warning, had an accessibility regression that burned them in a release, been so slow to respond to issues that they gave up waiting. Trust is the hardest to rebuild and the most important. The governance model from rung 9 is what prevents trust from eroding: clear versioning, reliable changelogs, a contribution process that feels fair, and a team that communicates proactively when things go wrong.

If you see bypass increasing, investigate which of these three causes is driving it before responding. Blaming teams for bypassing a system that has friction, gaps, or trust problems is the surest way to accelerate the bypass.

### Knowing when to sunset, re-platform, or merge

A design system is not permanent. Its constraints were set in response to the product's situation at a specific moment. If the product's situation changes enough — new platform, major brand pivot, acquisition, architectural re-platform, org restructure — the system's foundational assumptions may no longer hold. Continuing to maintain and evolve a system whose constraints no longer match the product is expensive, demoralizing, and ultimately futile.

You need written triggers: explicit conditions that, if met, mandate a formal re-evaluation of whether to continue, re-platform, merge, or sunset. Without written triggers, the decision to sunset or re-platform is always uncomfortable and always delayed. The system has inertia. Teams depend on it. The maintainers have sunk years into it. The incentive to continue is always present; the incentive to stop requires a forcing function.

Useful triggers include: adoption falls below a threshold and has not recovered after a defined remediation window; the product undergoes a platform migration (web to native, or the reverse) that the system was not designed to support; a critical layer (accessibility coverage, token architecture, theming model) has diverged so far from the product's needs that a migration would be smaller than the ongoing maintenance tax of bridging the gap; or a consolidation event such as an acquisition brings a more mature system into the org that the existing system cannot match without a rebuild.

A sunset is not a failure. A system that served the company for five years, then was deliberately re-platformed as the product moved to a new architectural moment, is a success. What is not a success is a system that is neither invested in nor retired — kept on life support, neither serving the product well nor being replaced, accumulating drift and frustration.

### Organizational cost over the lifetime

This is the number that almost no system proposal includes honestly. A design system requires permanent human investment. The minimum viable operating model for a system in active use is: at minimum one full-time maintainer who treats the system as their primary job; design involvement that is not purely opportunistic; a contribution review process that does not create a bottleneck; and a documentation discipline that means new additions do not ship undocumented.

As the system grows in scope — more components, more platforms, more themes, more contributing teams — the human cost grows with it. The governance model from rung 9 is partly an answer to this scaling problem (federated models distribute the cost), but it does not eliminate it. Every federated contribution still requires review. Every breaking change still requires a migration guide and a communication plan. Every new team onboarding still costs someone time.

When building the funding argument, include this cost explicitly. Leadership that approves a design system investment without understanding the ongoing operating cost will eventually be surprised by it, and surprise creates political risk. A leadership team that approved the investment understanding the full lifetime cost is your ally when headcount pressure arrives.

---

## The Workflow (Copy This)

1. **Audit the current layer stack.** For each layer (tokens, theming, components, documentation, tooling), document what you currently have, when it was built, under what assumptions, and whether those assumptions still hold. Note where you are on the build-vs-buy spectrum per layer and whether that position was deliberate or inherited.

2. **Run a per-layer build-vs-buy evaluation.** For each layer, write a short TCO comparison of your current approach versus the realistic alternative (e.g., "continue owning our token pipeline vs. adopting a token management tool"). Include governance burden, maintenance tax, accessibility coverage, and drift risk. State the assumptions driving the recommendation. Land on a recommendation per layer.

3. **Sequence the investment roadmap.** Identify which layers need to be locked now (foundations: tokens, theming, a11y) and which should stay open. Build a roadmap with three horizons: what ships in the next quarter to unblock the most-bypassed product teams; what ships in the next two to three quarters to lock the foundations; and what is deferred with an explicit re-evaluation date.

4. **Define your value metrics and baseline them.** Choose four to six metrics from the set above (adoption by team, adoption by surface, engineering-hours saved estimate, consistency delta, a11y coverage, time-to-ship comparison). Establish your current baseline for each. Commit to a reporting cadence.

5. **Write the bypass diagnostic.** List every known bypass or workaround in the product. For each, categorize it as friction, gap, or trust. Prioritize the friction and trust fixes immediately — these have the highest leverage. Prioritize the gap fixes against the roadmap.

6. **Write the sunset/re-platform triggers.** Document two to four specific, observable conditions that would mandate a formal re-evaluation. Share these with leadership so the criteria are agreed in advance.

7. **Prepare the leadership pitch.** One page (or one slide deck): what the system is, what it costs to run, what it saves, what the roadmap is, and what you need from leadership. The pitch should include the metrics baseline, the TCO summary, and the sunset triggers. Deliver it on a regular cadence — at minimum annually, ideally quarterly.

---

## Produce the Artifact

```markdown
# Design System Product Strategy

**Date:** [YYYY-MM]
**Owner:** [Team / Name]
**Stakeholders:** [Engineering Leadership, Design Leadership, Product Leadership]

---

## 1. Layer Inventory and Build-vs-Buy Decisions

| Layer              | Current Model        | TCO Factors                                      | Recommendation        |
|--------------------|----------------------|--------------------------------------------------|-----------------------|
| Token pipeline     | [Built / Adopted]    | [governance burden, maintenance, drift risk]     | [Continue / Re-eval]  |
| Theming model      | [Built / Adopted]    | [complexity, runtime/build tradeoff]             | [Continue / Re-eval]  |
| Component layer    | [Full build / Headless / Off-shelf] | [scope, a11y coverage, brand fit]  | [Continue / Re-eval]  |
| Documentation      | [Built / Tool]       | [co-location, maintenance, freshness]            | [Continue / Re-eval]  |
| Tooling/automation | [Built / Adopted]    | [pipeline cost, contributor friction]            | [Continue / Re-eval]  |

**Assumptions driving the above:** [State the 2–3 assumptions your TCO rests on]

---

## 2. Sequenced Investment Roadmap

### Now (0–3 months) — Unblock
- [Specific friction fix that most-bypassed teams need]
- [Gap that most impedes adoption]
- [Trust repair: communication, versioning, or regression fix]

### Next (3–9 months) — Lock Foundations
- [Token architecture finalization]
- [Theming model completion]
- [Accessibility gate implementation]

### Later (9–18 months) — Expand + Evaluate
- [Scope expansion based on product roadmap alignment]
- [Re-evaluation of any build-vs-buy call flagged above]

---

## 3. Value Metrics and Current Baseline

| Metric                              | Current Baseline     | Target (6 months)    | Reporting Cadence |
|-------------------------------------|----------------------|----------------------|-------------------|
| Adoption: % teams on system         | [X%]                 | [Y%]                 | Monthly           |
| Adoption: % surfaces using system   | [X%]                 | [Y%]                 | Quarterly         |
| Engineering-hours saved (estimate)  | [X hrs/quarter]      | [Y hrs/quarter]      | Quarterly         |
| A11y coverage: % components passed  | [X%]                 | [Y%]                 | Per release       |
| Bypass incidents diagnosed          | [N]                  | [Direction: down]    | Monthly           |
| Time-to-ship comparison             | [Narrative baseline] | [Narrative target]   | Bi-annually       |

**Assumptions in hours-saved estimate:** [State them explicitly]

---

## 4. Bypass Diagnostic

| Bypass / Workaround                 | Category (friction / gap / trust) | Action                        |
|-------------------------------------|-----------------------------------|-------------------------------|
| [Description of workaround]         | [Category]                        | [Fix or roadmap item]         |

---

## 5. Sunset / Re-platform Triggers

The following conditions, if observed and confirmed over [N months], mandate a formal
re-evaluation of whether to continue, re-platform, merge, or sunset the system:

1. **Adoption floor breach:** Adoption falls below [X%] of teams and does not recover
   within [N months] of remediation investment.

2. **Platform migration:** The product undergoes a platform shift the system was not
   designed to support, and the estimated migration cost exceeds [Y% of annual operating cost].

3. **Drift threshold:** A core layer (token architecture, theming model, a11y coverage)
   has diverged from product needs such that the ongoing bridging cost exceeds the estimated
   re-platform cost over [N years].

4. **Consolidation event:** An acquisition or org merger brings a more mature system into
   scope, and the cost of maintaining two systems exceeds the cost of migration.

---

## 6. Annual Funding Argument (Summary)

**What we run:** [One sentence]
**What it costs:** [Headcount + tooling, honest number]
**What it saves:** [From value metrics, with assumptions stated]
**What we need:** [Specific ask: headcount, tooling budget, executive sponsorship]
**What happens without it:** [Honest consequence: drift, bypass, fragmentation cost]
```

---

## Pitfalls

**Pitfall 1: Not-invented-here building when buying is right**
The tell: the team defaults to Model C (full stack) without running a genuine TCO analysis, citing "control" and "our product is unique" as justification. The system takes years to reach parity with available headless or off-the-shelf options, consuming maintainer time that could have gone to features only the internal team can build.
Fix: require a written TCO comparison before any layer is committed to a full build. State the assumptions. If "control" is the answer, be specific about what you need to control that the alternative does not provide.

**Pitfall 2: No value metrics, so funding is fragile**
The tell: the system team reports output ("shipped N components this quarter") but has no outcome metrics. Leadership cannot connect the investment to business value. When a headcount reduction arrives, the team cannot make a specific case for why their headcount is worth preserving.
Fix: baseline the value metrics early, before you need them for a funding argument. A baseline you established a year ago is far more credible than one you assembled in response to a budget threat.

**Pitfall 3: Treating it as a finished project**
The tell: after a significant v1 or v2 release, the team is staffed down, the backlog is deprioritized, and the roadmap stalls. Product teams continue to evolve. The system does not. Bypass increases. Within a year, teams are building on top of a system that doesn't cover their needs, carrying both the maintenance cost of custom code and the overhead of an underpowered shared library.
Fix: staff for the operating model, not the build phase. A system in active use requires permanent investment. Communicate this at the outset.

**Pitfall 4: Ignoring bypass signals**
The tell: the team notices teams routing around the system and responds with internal frustration or policy pressure ("teams must use the system"). The underlying cause — friction, gap, or trust — is not diagnosed or addressed. Resentment builds. Bypass accelerates.
Fix: treat every bypass as a product signal. Run the diagnostic. Is it friction, gap, or trust? Each has a different fix. Address it on the roadmap. Report the trend in the value metrics.

**Pitfall 5: Foundations left flexible and churning**
The tell: the token naming scheme, theming model, or component API is iterated on repeatedly in ways that are visible to consumers. Each iteration requires migrations. Teams lose confidence in the system's stability and begin to avoid updating dependencies to avoid churn.
Fix: lock foundations early and hold them. The three-tier token architecture, the semantic aliasing strategy, and the theming model are not surfaces to experiment on in public. Spend the time to get them right before broadly shipping, then treat breaking changes to those layers as high-cost, high-ceremony events.

**Pitfall 6: Never revisiting build-vs-buy as the org changes**
The tell: a build-vs-buy decision made when the company had twenty engineers is still in force when the company has two hundred. Or a decision made for a web product is unchanged after the company ships native apps. The system is carrying a layer it no longer has the capacity to maintain well, or is missing a layer it now needs.
Fix: the sunset/re-platform triggers in the product strategy are partly for this. Schedule a formal build-vs-buy re-evaluation for each layer at least once a year, and always after a major org or product shift.

**Pitfall 7: No sunset plan for a system the product outgrew**
The tell: the system is obviously inadequate — coverage is low, bypass is high, maintainers are demoralized — but no one is willing to make the call to re-platform or sunset because the history of investment makes it feel like a failure. The system limps along, consuming maintenance energy without serving the product, while the re-platform remains a someday conversation.
Fix: the written sunset triggers remove the ambiguity. If the conditions are met, the re-evaluation is mandatory. Frame the sunset as a managed lifecycle event, not a failure. A system that served the company through one architectural era and was deliberately replaced for the next one did exactly what it was supposed to do.

---

## Terms Used

- **Design system** — the contract binding tokens, components, documentation, and governance into one coherent source of truth for UI, spanning design and engineering.
- **Drift** — the slow divergence between design intent and shipped code, or between two teams solving the same problem differently; the core failure a design system exists to prevent.
- **Design token** — a named design decision stored as platform-agnostic data instead of a hardcoded value, so one source feeds every platform.
- **Three-tier token architecture** — the structure primitive → semantic → component that separates raw values, role-based meaning, and component-scoped overrides.
- **Theme** — a brand or product skin implemented as a set of semantic-alias bindings, leaving primitives and components untouched.
- **Mode** — a variant within a theme such as light, dark, high-contrast, or density (comfortable/compact).
- **Headless (unstyled) primitive** — a component that supplies correct behavior and accessibility with no styling, wrapped by a thin styled layer.
- **Governance** — the operating model defining who can change the system, how, and to what standard (centralized, federated, or hybrid).
- **Accessibility (a11y)** — the property of being usable by people with disabilities; baked into system components so every consumer inherits it.
- **Accessibility gate** — an automated or manual a11y check in the test/review pipeline that blocks releases with regressions.
- **Adoption** — the degree to which teams and surfaces consume the system instead of reinventing it; the metric that signals a system's real health.
- **Build-vs-buy** — the per-layer decision to adopt an off-the-shelf system, build on headless primitives, or own the full stack.
- **Total cost of ownership (TCO)** — the full lifetime cost of a system layer including governance, maintenance, accessibility, and drift, weighed in build-vs-buy.
- **Value story** — the evidence-backed narrative (adoption, engineering-hours saved, consistency, a11y coverage) that justifies the system's funding to leadership.
- **Bypass** — when teams route around the system rather than consume it; a diagnostic signal of friction, gaps, or lost trust.
- **Sunset** — deliberately retiring, re-platforming, or merging a system whose constraints have changed enough that maintaining it no longer pays off.
- **Semantic versioning (semver)** — the major.minor.patch scheme communicating the impact of a release, where breaking changes bump major.
- **Migration guide** — instructions, ideally with codemods, for moving consumers across a breaking change.
- **Breaking change** — a change that requires consumers to update their code; in a system it ripples through every product at once.
- **Deprecation** — the path by which a component or token is marked obsolete, migrated off, and removed.
- **Distribution strategy** — how the system is packaged and delivered (single package vs per-component, monorepo, internal registry) chosen for upgrade ergonomics.

---

## Going Deeper

This is the capstone rung. There is no rung 11. The work from here is practice, not study.

**Synthesize the ladder.** Go back through rungs 1–9 and write one sentence per rung describing the decision you made (or would make) for your actual system. Where are the inconsistencies? Where did you lock something you should have left flexible, or leave flexible something you should have locked? The product strategy artifact in this lesson is the place where those sentences become a coherent whole.

**Read:** Look for writing from design system practitioners who operate mature systems at scale — people who write candidly about what did not work, what they would do differently, and how the organizational dynamics of a shared platform differ from the dynamics of a product feature team. The most useful writing is usually in long-form blog posts, conference talks with transcripts, or in the documentation of open-source systems that have gone through multiple major versions and documented why.

**Practice:** Run the bypass diagnostic on a real system — yours, or one you can observe. For each bypass you find, trace it to friction, gap, or trust. Write the one-page funding argument for a system you know. Force yourself to baseline the value metrics before you need them.

**The capstone artifact is the product strategy doc.** If you can produce a complete, honest version of the template in this lesson — with real TCO reasoning, real metrics baselines, real bypass diagnoses, and specific written sunset triggers — you have internalized the whole ladder. Everything from the primitive token palette in rung 2 to the governance model in rung 9 feeds into that document. The system is not a collection of components. It is a long-lived organizational commitment, and mastery is knowing how to keep that commitment worth making.
