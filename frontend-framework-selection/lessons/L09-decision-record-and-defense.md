# The Bakeoff, the Decision Record, and Defending It

> **Turn judgement into an artifact, then survive the room**: a framework decision that only exists in your head gets re-litigated every quarter by whoever joined most recently — a decision record with pre-registered criteria and a named flip condition is the only thing that actually stays decided.

**Tier:** Expert · **Lesson handle:** Run a scoped bakeoff and produce the full decision record for a real decision — pre-registered weighted criteria, the vertical slice built in two finalists, the choice with consequences accepted, the revisit trigger, and a written steelman of the option you rejected.

---

## Intuition

Picture a hiring panel that interviews five candidates, likes the fourth one best in the moment, and then tries to reconstruct *why* three weeks later when someone asks. Nobody wrote down the rubric before the interviews started, so the retroactive answer always sounds a little like a rationalization — because it is one. The panel that pre-registers "we are weighting systems-design signal at 40%, communication at 30%, coding at 30%, and we will not change those weights after seeing anyone" produces a defensible hire even when the outcome is identical. The rubric written *before* is evidence. The rubric written *after* is a story.

Framework decisions fail the same way constantly. A team "does a spitike," builds a todo app in two frameworks over a long weekend, likes the one that felt nicer to write on a Friday afternoon, and calls it evaluation. Six months later a new hire asks "why did we pick Vue over Angular here?" and the honest answer is "Dave liked it," which is rung 2's bad reasoning wearing a lab coat. The fix is not more rigor for its own sake — it is sequencing. Decide what you are measuring and how much each measurement is worth *before* you look at any code, build something that actually resembles the hard part of your product, write down what you chose and what you gave up, and be ready to make the other side's case better than its own advocate can.

That last piece is the one most engineers skip and the one that actually separates a senior contributor from a staff one. Anybody can defend a choice they like. Defending the choice you *didn't* make — steelmanning it so well that a smart person in the room nods — is what proves you evaluated rather than rationalized. This lesson is the mechanics of doing that: scoping a bakeoff that answers something real, writing a decision record that survives contact with a skeptical new hire two years from now, and handling the room when the room gets political, because it always eventually does.

---

## What's actually happening

### Why most bakeoffs answer nothing

A bakeoff is expensive — real engineer-days, real opportunity cost, real risk of becoming a religious war inside your own team. It only earns that cost if it is built to fail one of the options. Three things make a bakeoff worthless, and all three are common:

1. **The slice is trivial.** A todo list, a counter, a "hello world" CRUD screen — every framework handles these identically well in 2026, for exactly the reason [L01](./L01-convergence-reality.md) covers: the automatic update-tracking layer has already absorbed the differences a benchmark used to expose. A trivial slice produces a trivial result: "both were fine," which is true and useless.
2. **The criteria are written after the code.** If you build first and score after, you are not measuring the frameworks — you are measuring how much you enjoyed the exercise, and then finding numbers to justify the feeling. This is the single most common way a bakeoff becomes theater.
3. **There is no real finalist for "do nothing."** If your team already has a production Angular app and the bakeoff only compares "new React app" against "new Vue app," you have silently pre-decided to migrate before the evaluation even started. [L08](./L08-migration-and-inherited-codebase.md) exists because "keep what we have, modernized" is very often the correct answer, and a bakeoff that never lets it compete cannot discover that.

A bakeoff that avoids all three answers a real, narrow, pre-stated question: *given our actual constraints, does finalist A or finalist B handle the hard part of our actual product better, and by how much?*

### Scoping the vertical slice

The slice has to contain the parts of your product that are genuinely hard to get right, because that is where frameworks actually diverge in 2026 — not in raw render speed (again, [L01](./L01-convergence-reality.md)), but in how much ceremony, how many decisions, and how much governance each option demands from your specific team on your specific problem. A good slice usually needs at least three of these, chosen because they appear in the product you are actually building, not because they are famous framework-comparison topics:

- **Real auth** — a login flow with a token refresh path and at least one protected route, not a mocked "isLoggedIn" boolean. Auth is where a framework's opinions about routing, guards, and async state either pay for themselves or get in the way.
- **A data grid with real behavior** — sorting, filtering, pagination or virtualization against a dataset large enough to matter, ideally with at least one derived/computed column. This is where the automatic reactivity story ([L01](./L01-convergence-reality.md)) either holds up under real interaction complexity or reveals where you still have to think.
- **A form with server-side validation** — client validation that has to reconcile with field-level errors coming back from an API, including the unhappy path (submit, get 422, show the right errors, let the user fix and resubmit without losing their other field values). Forms are notoriously where a framework's ecosystem gap — or lack of one — shows up fastest.
- **One interaction that is actually hard for your product** — a drag-and-drop reorder, an optimistic update with rollback, a multi-step wizard with branching, a real-time presence indicator. Pick the thing that, if either finalist handled badly, would actually hurt your users. Generic slices produce generic results; your hardest interaction produces a signal that means something to you specifically.

Time-box it. A slice that takes three weeks per finalist has usually grown scope creep, and by week two the exercise has become "build a real app" rather than "answer a question." A slice sized to two to four focused engineer-days per finalist, built by engineers who are roughly equally fluent in both (or who both self-rate their fluency before starting, so you can discount for the gap), is large enough to be honest and small enough to actually finish.

```mermaid
flowchart TD
    A["Name the real open question"] --> B["Pick 2 finalists (+ keep-what-we-have if relevant)"]
    B --> C["Write and weight criteria — nobody has seen code yet"]
    C --> D["Scope the vertical slice: auth + grid + validated form + your hardest interaction"]
    D --> E["Time-box: 2-4 focused engineer-days per finalist"]
    E --> F["Build both, blind to each other's approach where practical"]
    F --> G["Score against the pre-registered criteria — no new criteria added now"]
    G --> H["Write the decision record"]
    H --> I["Steelman the rejected option"]
    I --> J["Defend in the room"]
```
*The order matters more than any individual step: criteria before code is the whole discipline, and everything after step G is just writing down and defending what the criteria already decided.*

### Writing criteria that cannot be gamed after the fact

Criteria go stale the moment someone can retroactively reweight them to fit a preferred outcome. Two disciplines prevent that:

**Weight before you see code, and freeze the weights.** A criteria table might look like this for a mid-size SaaS team choosing between "stay on Angular" and "adopt Vue for new surfaces":

| Criterion | Weight | What "5/5" looks like |
|---|---|---|
| Hiring pool fit for our specific market ([L04](./L04-hiring-pool-as-architecture.md)) | 25% | We can name three realistic channels to fill a mid-level role in under 6 weeks |
| Ramp-up cost for our next 4 hires ([L06](./L06-ramp-up-and-learning-curve.md)) | 20% | A hire with adjacent-framework experience ships a real PR in week 1 |
| Governance fit for our team shape ([L05](./L05-degrees-of-freedom-and-governance.md)) | 20% | The framework's opinionation matches how much platform-team capacity we actually have |
| Ecosystem coverage for our long tail ([L07](./L07-ecosystem-and-meta-frameworks.md)) | 15% | Our data grid, auth SDK, and payments vendor all have first-class support |
| Migration cost from what we run today ([L08](./L08-migration-and-inherited-codebase.md)) | 15% | Cost is quantified in engineer-months, not "a lot" or "not much" |
| Slice quality (does the built code actually work well) | 5% | Deliberately small — this is a tiebreaker, not the main event |

Notice the slice itself is a *small* weight. This is the discipline the "todo app bakeoff" habit gets backwards: the code you write in a four-day exercise mostly tells you about ergonomics and day-one friction, which matters, but it is dwarfed by hiring, governance, and migration cost over a multi-year horizon. If your weighting has the slice's code quality above 20%, ask honestly whether you are measuring the decision or measuring how fun the exercise was.

**Score independently, then reconcile.** Have every evaluator score each criterion for each finalist without conferring first, then discuss disagreements out loud. A scoring gap of 4 points on "ecosystem coverage" is a real finding — it usually means one evaluator hit a gap the other didn't, and that gap is worth writing down explicitly rather than averaging away.

### The decision record

A decision nobody wrote down is a decision that gets re-litigated by whoever is in the room, usually the newest and least-informed person, which is a strange way to run an organization. The record is the artifact that ends that cycle. It has a fixed shape, and the shape matters as much as the content because it is what makes the record checkable by someone who wasn't in the room:

1. **Context.** What prompted this decision now — a new product line, a hiring crunch, an aging codebase, a merger. One paragraph. If you cannot state the trigger, you may be solving a problem that does not exist yet.
2. **Constraints and weights.** The criteria table above, pasted in as-is, timestamped *before* the slice was built. This is the single most important section for surviving re-litigation, because it proves the reasoning predates the outcome.
3. **Options considered — including "keep what we have" and "do nothing."** Every serious option gets a paragraph: what it is, roughly how it scored, and why it was or wasn't the finalist. "Keep what we have" must be a real, scored option, not a straw man included to look thorough. If keeping the incumbent scores well and you're recommending a switch anyway, you need to be explicit about which non-quantified factor tipped it — and be honest that this is a judgement call, not an artifact of the scoring.
4. **The decision.** State it in one sentence. No hedging. "We are adopting Vue 3.5 with Nuxt for new customer-facing surfaces, keeping the existing Angular admin console as-is" is a decision. "We're leaning toward maybe exploring Vue further" is not a decision, it's a postponement wearing a decision's clothes.
5. **Consequences accepted.** What you are explicitly giving up by choosing this. If your finalist scored lower on ramp-up cost, say so and say by how much. A decision record that only lists upsides was written by someone still trying to win the argument, not someone who already won it and is now documenting it honestly.
6. **The flip condition.** The single sentence, written now, that states exactly what would have to become true for this decision to be wrong. Not "we'll revisit this sometime" — a measurable, named condition. "If our EU enterprise pipeline closes two deals requiring Angular-specific compliance tooling within 12 months, revisit the admin console decision" is a flip condition. "If things change" is not.

That flip condition is this lesson's one addition to the general ADR shape you already know from [../../frontend-architecture-tradeoffs/_index.md](../../frontend-architecture-tradeoffs/_index.md) — framework choice specifically tends to get re-argued by people who weren't in the room, so the flip condition has to be sharp enough that a skeptical stranger reading it eighteen months later can check it against reality without needing your original context.

### Defending it: the steelman is the test

The single best signal that a decision was evaluated rather than rationalized is whether the person defending it can make the rejected option's case *better than its own advocate could.* This is not a courtesy — it is a diagnostic. If you cannot articulate why a reasonable, competent team would have chosen the other finalist, one of two things is true: either you didn't actually evaluate it fairly, or you got lucky and haven't noticed the case you're missing.

Concretely: after the decision record is written, write a half-page steelman of the option you rejected, addressed to the strongest possible critic. For a "we chose Angular over React" decision, the steelman might be: *"React's ecosystem gives you the deepest hiring pool in the industry and React Native code-sharing with the mobile team we don't currently have but might in 18 months. If our compliance posture turns out to be less rigid than we're assuming today, or if our platform-team headcount doesn't materialize, Angular's opinionation becomes a liability rather than an asset — we'd be paying an onboarding tax for governance we're not using. A team that weighted hiring pool higher than governance fit would have reasonably landed on React, and that team would not be wrong."* Notice this steelman uses the same criteria table, just with different weights defensibly applied — that's what makes it a steelman and not a strawman with a compliment attached.

### The political failure modes

Every real bakeoff eventually meets a room that isn't purely technical, and staff-level judgement includes handling that room without either capitulating or becoming defensive. Four patterns recur often enough to name:

**The resume-driven advocate.** Someone is pushing a framework because it is what they want to have shipped when they interview elsewhere next year, not because of fit. You will rarely be able to say this out loud, and you shouldn't need to — the criteria table does the work for you. Redirect every argument back to a named, weighted criterion: "that's a real point about developer experience — which criterion does it map to, and how would you weight it against hiring pool for our market?" If their argument can't attach to a criterion, it's not a technical argument; let the process reveal that rather than accusing anyone of anything.

**The executive who read one article on the plane.** A VP heard that some company shipped a rewrite with a framework and it went great, and now that framework is the assumed answer. The move is not to argue the article — it's to ask what specific outcome they're hoping the framework produces, translate that into a criterion, and show them where it sits in your weighted table. Usually the outcome they want (faster shipping, easier hiring, fewer bugs) is already a criterion you scored, and you can show your work rather than relitigate the premise.

**The principal engineer relitigating a decision from a previous job.** Someone senior has strong priors from a different org with a different team shape, hiring market, and product, and is applying those priors here without adjusting for context. Ask directly what was different about that org — team size, industry, timeline — and whether those differences map onto a criterion in your table. Often the previous decision was *correct for that org* and simply doesn't transfer, and naming the specific variable that changed is more persuasive than disagreeing with the conclusion.

**The quietly non-adopting team.** The most dangerous failure mode is not the loud objection — it's the team that nods in the room and then keeps writing the old pattern in every PR, because nobody actually checked whether the decision landed. This is not a defense-in-the-room problem, it's a rollout problem, and the fix is operational: a lint rule, a PR template checklist, or a named migration deadline with an owner, not another meeting. If a decision needs to be re-argued every sprint because adoption never happened, the record didn't fail — the rollout did, and that's a different lesson (governance, [L05](./L05-degrees-of-freedom-and-governance.md)) wearing a framework-choice costume.

---

## The workflow (copy this)

1. **Name the real open question in one sentence.** Not "which framework is better" — "given constraint sheet X, does A or B handle our hardest interaction better, and is that gap worth the migration cost." If you can't state it this precisely, you're not ready to spend engineer-days on it.

2. **Name the finalists, including "keep what we have."** Two or three options maximum. More than three finalists means you haven't actually narrowed anything yet — go back to [L02](./L02-reading-the-real-constraints.md) and find the binding constraint that should have eliminated the rest.

3. **Write and weight the criteria table before anyone writes code.** Timestamp it. Circulate it for sign-off from whoever will be in the room when the decision is defended, so nobody can claim later that the weights were chosen to favor an outcome.

4. **Scope the vertical slice.** Pick from real auth, a data grid with real behavior, a server-validated form, and your product's actual hardest interaction — at least three of these, chosen from what your product genuinely needs, not from a generic list.

5. **Time-box the build.** Two to four focused engineer-days per finalist. Assign builders with comparable fluency in each option, or record the fluency gap so you can discount for it honestly.

6. **Score independently, then reconcile out loud.** Each evaluator scores privately first. Discuss the gaps. Do not add new criteria at this stage — if something important surfaced during the build that wasn't in the original table, that itself is a finding to write down, not a license to reweight retroactively.

7. **Write the decision record.** Context, weighted constraints, options considered (including keep-what-we-have), the decision in one sentence, consequences accepted, and the flip condition.

8. **Write the steelman.** Half a page making the rejected option's case better than its own advocate would. If you can't, redo the scoring — you likely missed something.

9. **Present with the defense narrative structure**: the open question, the weighted criteria, what the slice showed, the decision, what you're giving up, the flip condition, and an explicit invitation for the strongest objection — met with the steelman you already wrote.

10. **Wire the flip condition somewhere it will actually be checked** — a recurring calendar item tied to a metric, a dashboard, a named owner — not just a sentence in a document nobody reopens.

---

## Produce the artifact

Below is a worked decision record for a realistic mid-size SaaS team. The company: a B2B logistics platform, 40 engineers across 6 squads, currently all-React, considering whether new customer-facing surfaces should stay React or move to Vue for a specific reason surfaced during discovery — a wave of hires is coming from an agency pipeline heavy in Vue/Laravel experience.

---

### Decision Record: Framework for New Customer-Facing Surfaces — Fleetline Logistics

**Status:** Decided, 2026-08. Revisit trigger active — see below.

**Context**

Fleetline is adding a customer-facing shipment-tracking portal, separate from the existing internal operations console (React, 5 years old, actively maintained). Product wants this shipped by three squads that do not yet exist — we are hiring 9 engineers over the next two quarters through an agency partner whose available pool skews toward Vue and Laravel experience, per our recruiter's pipeline data. The question is narrow: should the *new* customer portal be built in React (matching the existing console) or Vue (matching the incoming hiring pool), with the existing console staying as-is either way.

**Constraints and weights** (frozen 2026-07-14, before any slice code was written)

| Criterion | Weight | Rationale |
|---|---|---|
| Hiring pool fit for this specific pipeline | 30% | The whole trigger for this decision is a named, real hiring pipeline — this is the binding constraint |
| Ecosystem fit for a customer-facing portal (auth SDK, data grid, forms) | 20% | The portal has a real data grid (shipment lists) and real server-validated forms (address/customs data) |
| Consistency cost with the existing React console | 20% | Two frameworks in one org means two sets of lint rules, two starter templates, two hiring funnels long-term |
| Ramp-up cost for the incoming cohort | 15% | Time to first shipped PR for engineers from this specific pipeline |
| Migration/interop cost (shared auth, shared design tokens) | 15% | The portal must share a login session and visual language with the existing console regardless of framework |

**Options considered**

- **React (matches incumbent).** Scored well on consistency (single framework org-wide, one lint config, one hiring funnel long-term) and ecosystem (existing auth SDK already has a React integration in production). Scored poorly on hiring-pool fit for *this specific* incoming cohort — several agency candidates would need meaningful ramp time on React's ecosystem-assembly model, which is exactly the axis [L06](./L06-ramp-up-and-learning-curve.md) identifies as React's long tail rather than its floor.
- **Vue (matches incoming hires).** Scored well on hiring-pool fit for this cohort and on ramp-up (Nuxt's officially-blessed defaults meant the slice's auth and form work needed less ecosystem-assembly decision-making than the React slice did). Scored moderately on ecosystem fit — the shipment-address form's validation library had a maintained Vue integration, but the data grid required more custom wiring than the React equivalent, which had a drop-in component from the vendor already used elsewhere. Scored poorly on consistency: two frameworks in one 40-engineer org is a real, ongoing cost that [L05](./L05-degrees-of-freedom-and-governance.md) prices as recurring platform-team work, not a one-time cost.
- **Keep everything React, staff the portal from the existing pool instead of the agency pipeline (do nothing to the framework question).** Scored well on consistency and ecosystem. Scored poorly on the actual constraint that triggered this decision — it does not solve the hiring problem, it just declines to use the hiring pipeline that is already contracted and paid for. This option is honestly the "no changes" baseline and was scored fairly, but it does not answer the question that prompted the exercise: we already committed budget to this specific pipeline.

**The decision**

Fleetline builds the new customer-facing portal in Vue 3.5 with Nuxt, hosted as a separate deploy from the existing React operations console, sharing session cookies and a synced design-token package across both.

**Consequences accepted**

We are explicitly accepting a two-framework organization for the next several years, with the recurring governance cost that implies — a second lint config, a second starter template, and two hiring funnels to maintain rather than one. We are accepting that the shared data-grid component the operations console already has in React must be rebuilt (not shared) for the Vue portal, a one-time cost estimated at three engineer-weeks during the slice build. We are accepting that any engineer who needs to move between the console and the portal teams faces a real ramp-up cost in the framework they're moving into.

**Flip condition**

Revisit this decision if the agency pipeline dries up or changes composition such that fewer than 50% of new hires over any two-quarter window have Vue-adjacent experience — at that point the hiring-pool argument that carried 30% of the weight no longer holds, and consistency becomes the dominant unaddressed criterion. Also revisit if the two-framework governance cost, tracked via platform-team hours spent maintaining parallel tooling, exceeds 15 hours/month sustained for two consecutive quarters — that is the threshold at which the recurring cost this decision accepted starts to outweigh the hiring-pool win that justified it.

**Steelman of the rejected option (React)**

A reasonable team weighting consistency and ecosystem more heavily than a single hiring pipeline would correctly choose React here, and that team would not be wrong. The agency pipeline is a real but time-bound advantage — pipelines change, agencies get replaced, and in three years the "we hired for Vue" reasoning may look like exactly the kind of backwards-justified decision this lesson warns against, if the pipeline doesn't persist. A team that weighted the 20-year lifespan of the org's tooling investment above a 9-person hiring wave would reasonably conclude that fragmenting a 40-engineer org's framework story is a worse trade than accepting a slower ramp for one cohort. If Fleetline's agency relationship ends within the next year, this decision should be judged against that steelman directly, not defended reflexively.

---

**What to verify before you consider a decision record finished:**

- The weights are dated *before* the slice was built, and someone besides the author can confirm that.
- "Keep what we have" was actually scored, not included as a formality.
- The consequences-accepted section names a real cost, not a hedge ("some learning curve" is not a cost; "three engineer-weeks to rebuild the shared grid component" is).
- The flip condition names a measurable threshold and a place it will actually be checked.
- The steelman would satisfy the strongest advocate of the rejected option, not just satisfy you.

---

## Pitfalls

### 1. Writing criteria that describe the outcome you already want

```
// BAD — criterion is really "reasons Vue is better," dressed as neutral language
"Modern developer experience and low ceremony" — 30%

// GOOD — criterion is falsifiable and could favor either finalist
"Time to first shipped PR for engineers from our specific incoming pipeline, measured in the slice" — 30%
```

If a criterion can only ever favor one option no matter how the other one performs, it isn't a criterion — it's a conclusion wearing a table row. Test every criterion by asking "could the other finalist plausibly score higher on this?" If the honest answer is no, rewrite it.

### 2. Letting the slice grow into a full rewrite

A "two to four day vertical slice" that quietly becomes three weeks per finalist has stopped answering a question and started being a parallel unmanaged product effort. Time-box hard, and if a finalist genuinely can't demonstrate the hard interaction within the box, that itself is a finding — write it down as a data point ("Finalist B could not complete the optimistic-update-with-rollback interaction within the time box; ecosystem support for this pattern appears thinner") rather than extending the clock to be fair to it.

### 3. Reweighting after seeing the scores

```
// BAD — weights changed after the fact to match the preferred outcome
"On reflection, hiring pool matters more than we said, so we bumped it from 20% to 35%"

// GOOD — weights are frozen; a surprising result during the slice becomes a
// written observation, and the NEXT bakeoff's criteria table can be informed by it
"Hiring pool stayed at 20% per the frozen table. We separately noted that
ecosystem gaps were larger than expected and will weight that higher next time."
```

The entire value of pre-registration evaporates the moment weights move after you've seen the outcome they're supposed to produce. If a weight turns out to be wrong, that is real information — for the *next* decision, documented explicitly, not a reason to edit this one's math.

### 4. Skipping the steelman because the decision already feels obviously right

The decisions that most need a steelman are the ones that feel most obviously correct to the people who made them, because that feeling is exactly what an unexamined bias produces. If writing the steelman is easy and unconvincing, that's a signal to look harder, not a sign you can skip the step next time.

### 5. A flip condition that's actually just a review date

```
// BAD — a calendar trigger, not a condition
"Revisit this decision in Q2 2027"

// GOOD — a measurable condition, checked whenever it's checked
"Revisit if the agency pipeline's Vue-adjacent hire rate drops below 50%
over any two-quarter window, or if platform-team hours on parallel
tooling exceed 15/month for two consecutive quarters"
```

Calendar-based revisits get rescheduled indefinitely by whoever is busy that quarter. Condition-based revisits get triggered by reality, which does not care about anyone's calendar.

### 6. Treating the political failure modes as things to win rather than diagnose

Arguing directly with a resume-driven advocate or a plane-article executive tends to escalate rather than resolve, because the surface disagreement usually isn't the real one. The move that actually works is translating their objection into a criterion and showing your work against the frozen table — which either satisfies them (the process already accounted for their point) or genuinely improves the record (they surfaced a real gap). Either outcome beats a debate that's actually about status, not frameworks.

### 7. Publishing the record and never wiring the flip condition to anything

A flip condition that lives only as a sentence in a document nobody reopens is functionally the same as not having one. Put the metric on a dashboard someone already watches, or set an actual recurring check with a named owner — not "the team will remember to check this."

---

## Terms used

**Bakeoff** — A time-boxed, scoped comparison of finalist options built against a real vertical slice of the actual product, judged against criteria written and weighted before any code exists.

**Vertical slice** — A small but representative piece of real product functionality (not a toy example) chosen because it exercises the parts of the product that are genuinely hard, so the comparison produces a meaningful signal.

**Pre-registration** — Writing and weighting evaluation criteria before seeing any results, specifically to prevent the criteria from being unconsciously or consciously reshaped to justify a preferred outcome.

**Keep-what-we-have (do-nothing option)** — The option of not changing anything, included and scored fairly alongside the framework finalists rather than as a formality; frequently the correct answer per [L08](./L08-migration-and-inherited-codebase.md).

**Decision record** — The written artifact of a decision: context, weighted constraints, options considered, the decision, consequences accepted, and a flip condition — designed to be checkable by someone who wasn't in the room.

**Flip condition** — A specific, measurable, named condition written at decision time that states exactly what would have to become true for the decision to be wrong, distinct from a calendar-based review date.

**Consequences accepted** — The explicit, honest section of a decision record naming what is being given up by the chosen option, as opposed to a one-sided list of only its benefits.

**Steelman** — The strongest possible honest case for the option you rejected, written to be at least as persuasive as its actual advocate could make it; the diagnostic test for whether an evaluation was genuine rather than a rationalization.

**Resume-driven advocacy** — Advocacy for a technology motivated by what it does for an individual's career narrative rather than the org's actual constraints; handled by redirecting the argument to a named, weighted criterion rather than confronting the motive directly.

**Political failure mode** — Any of the recurring non-technical dynamics (resume-driven advocacy, executive fiat from partial information, senior relitigation from mismatched context, silent non-adoption) that a decision record and its defense process must survive to actually stay decided.

---

## Going deeper

The general shape of an ADR — context, options, decision, consequences — is not specific to framework choice; it's the method taught in full in [../../frontend-architecture-tradeoffs/_index.md](../../frontend-architecture-tradeoffs/_index.md), which this lesson borrows and adds one framework-specific piece to: the explicit flip condition, made necessary because framework decisions get re-argued by newcomers more than almost any other architectural choice.

If your bakeoff's vertical slice needs a refresher on what "current idiom" looks like in each finalist before you build it, the full ladders are the depth companions: [../../react/_index.md](../../react/_index.md), [../../vue/_index.md](../../vue/_index.md), and [../../angular/_index.md](../../angular/_index.md). Building a slice on stale idioms (class components, Options-API-only Vue, NgModule-based Angular) produces a comparison that doesn't reflect what your team would actually ship in 2026, which quietly reintroduces the trivial-slice failure mode from earlier in this lesson.

For the weighting inputs themselves — what belongs in the criteria table and roughly how much it should count — [L04](./L04-hiring-pool-as-architecture.md) through [L08](./L08-migration-and-inherited-codebase.md) are where each criterion in the Fleetline example was actually derived and argued for. This lesson assumes you've already done that work; it teaches what to do with it once you have.

Michael Nygard's original ADR format and the broader literature on decision records (searchable as "Architecture Decision Records") is the primary source the general method traces back to, if you want the un-adapted version before this lesson's framework-specific additions.

**Bridge to L10:** Everything in this lesson assumes the framework question is the right question to be asking. The final rung is staff-level judgement about when it isn't — when a framework debate is actually a proxy for an unstaffed platform function, a misdiagnosed hiring problem, or an ownership dispute between two teams — and what to do instead of running a bakeoff that answers a question nobody actually needed answered.

---

## TL;DR

A bakeoff only earns its cost if it's scoped narrowly and pre-registered: name the real open question, pick finalists including "keep what we have," write and weight criteria *before* anyone sees code, then build a small, real, time-boxed vertical slice (real auth, a real data grid, a server-validated form, your product's actual hardest interaction) rather than a toy app. Score independently against the frozen criteria, then write a decision record — context, weighted constraints, options considered, the decision, consequences honestly accepted, and a measurable flip condition, not a calendar date. Defend it by steelmanning the option you rejected better than its own advocate could; if you can't, the evaluation probably wasn't fair. Handle political pressure (resume-driven advocates, plane-article executives, relitigating seniors, silently non-adopting teams) by redirecting every objection back to the frozen criteria table rather than arguing the surface disagreement.

<details>
<summary>Check yourself (free recall)</summary>

- Name the three things that make a bakeoff answer nothing, and why a todo-list slice fails to expose real framework differences in 2026.
- Why must "keep what we have" be a real, scored option rather than a formality — and what lesson covers why it's so often correct?
- What is the difference between writing criteria before versus after seeing the slice's results, and why does the order matter more than the content?
- Name the six sections of a decision record. Which one is this lesson's specific addition to the general ADR shape, and why does framework choice need it more than most architecture decisions?
- What makes a flip condition different from "we'll revisit this later"? Write one for a decision you've actually been part of.
- What is a steelman, and why is failing to write a convincing one a diagnostic problem rather than just a writing problem?
- Name the four political failure modes and the one technique that addresses all of them.
- Why is a criteria weight of 5% on "slice code quality" defensible, while a weight of 40% on it would be a red flag?

</details>
