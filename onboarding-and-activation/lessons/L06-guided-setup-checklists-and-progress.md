# Guided Setup — Checklists, Progress & Nudges
> A checklist is a map from "I just signed up" to "I got the aha moment" — and the psychology of finishing it is a lever you can pull on purpose.

**Tier:** 6/10 - Guided Setup & Checklists | **Lesson handle:** `guided-setup-checklists-and-progress`

## Intuition

You've filled out a form with a progress bar that started at 60% instead of 0%. You noticed. You probably finished it faster than you would have otherwise. That's not an accident — it's a documented quirk of how people relate to partially-completed goals, and product teams have been borrowing it for onboarding checklists for years.

A setup checklist does two jobs at once. First, it's navigation: it tells a confused new user exactly which five things to do, in what order, out of the hundred things the product could theoretically let them do. Second, it's motivation: the visual act of checking items off, watching a bar fill in, and seeing "3 of 5 done" creates a pull toward finishing that a plain list of instructions doesn't.

This lesson is about designing that second layer deliberately — not just "make a list of setup steps" (that's Lesson 4's friction audit and Lesson 3's first-run design already giving you the steps), but "make the *completion* of that list feel inevitable." The mental model to hold onto is bowling alley bumpers: you're not carrying the user to the pins, you're just making it hard for the ball to end up in the gutter.

## What's actually happening

Two psychological effects do most of the work in a good setup checklist.

**The goal-gradient effect.** People speed up as they perceive themselves getting closer to a goal. The classic demonstration (Clark Hull's rats running mazes, later replicated in human contexts with loyalty cards) is that effort and motivation aren't flat across a task — they ramp as the finish line gets visible. A checklist makes proximity to "done" visible in a way that a vague sense of "I've been using this app for a while" never does. Step 4 of 5 pulls harder than step 1 of 5, purely because the user can see the gap closing.

**The endowed progress effect.** People try harder to reach a goal when they believe they've already made some progress toward it — even if that head-start was handed to them for free. The original research on this (Nunes and Drèze, car-wash loyalty cards) found that customers given a 12-stamp card with 2 stamps pre-filled completed the card faster than customers given a 10-stamp card starting at zero, even though both groups needed exactly 10 more washes. The felt distance to the goal, not the actual distance, is what drives behavior.

Translate both into product terms: a checklist that starts at "0 of 5 complete" is weaker than one that starts at "1 of 5 complete" because you auto-completed something trivial (verified their email, or they already picked a plan) the moment they signed up. It's the same total effort remaining, but it reads as "I'm already underway" instead of "I'm starting from nothing."

There's a third, quieter mechanism worth naming: the **Zeigarnik effect** — the tendency for incomplete tasks to occupy more of our attention than completed ones. This is why a checklist that's *visible but unfinished* (a persistent widget, not a one-time modal) keeps nagging gently at a user's attention across sessions, in a way a checklist they saw once and closed does not.

None of this works if the checklist points at the wrong things. The checklist is only as good as the aha-moment map from Lesson 2 and the friction audit from Lesson 4 — this lesson assumes you already know which steps matter and have already cut the ones that don't. Guided setup doesn't fix a bad path; it just makes a good path harder to abandon.

```mermaid
flowchart TD
    A[User has N remaining setup steps] --> B{How is progress shown?}
    B -->|No checklist, no bar| C[Flat effort<br/>no gradient pull]
    B -->|Checklist starts at 0/N| D[Goal-gradient pull only<br/>near the end]
    B -->|Checklist starts pre-filled<br/>e.g. 1/N free step| E[Endowed progress +<br/>goal-gradient pull<br/>from the start]
    E --> F[Higher completion rate]
    D --> F
    C --> G[Lowest completion rate]
```
**Takeaway: the same remaining work feels shorter, and gets finished faster, when the checklist opens already partway full.**

## The workflow (copy this)

1. **Start from the aha-moment map, not a feature list.** Pull the ordered path to first value you defined in Lesson 2 and refined in Lessons 3-4. The checklist items are that path — no more, no fewer. If a step isn't on the critical path to value, it does not belong on the setup checklist, even if a stakeholder wants it there for visibility.

2. **Cap it at 3-5 visible steps.** A checklist with 10 items reads as a chore, not a game. If your real setup has more steps than that, group them (e.g., "Set up your workspace" collapses profile + timezone + notification prefs into one checked item) or push the non-critical ones into a secondary, dismissible list.

3. **Pre-complete at least one step for free.** Find something the user technically already did (verified their email, created an account, chose a template) and count it as step 1, checked, the moment the checklist renders. This is the endowed-progress move — it must be genuine (don't fake a checkmark for something they haven't done) but it's fine to be generous about what counts.

4. **Order steps by a mix of value and ease, front-loading quick wins.** The first unchecked item should be the easiest one left, not necessarily the most important one. Early quick wins build momentum (goal-gradient again — each checkmark makes the next one feel more reachable); save the one unavoidably effortful step for the middle, once the user has already invested.

5. **Make the checklist persistent but dismissible, not a one-time modal.** A widget in the corner, a progress bar in the nav, or a banner that collapses but doesn't disappear keeps the Zeigarnik pull alive across sessions. A modal the user closes on day one is gone from their mind by day two.

6. **Give each item a direct action, not a link to "learn how."** Clicking a checklist item should either complete the action inline (open the right modal, deep-link to the exact settings panel) or take the user to a screen that's one action away from checking that box. Every extra click between "click checklist item" and "see the checkmark" bleeds motivation.

7. **Show the checkmark immediately and visibly.** The moment a step is done — even if the user did it from somewhere else in the product, not from the checklist itself — the checklist should update. If a user completes step 3 by using the feature normally and the checklist doesn't notice for a day, you've broken the feedback loop that makes the whole mechanism work.

8. **Design the "100% complete" state on purpose.** Decide what happens when the last box is checked: does the checklist celebrate (confetti, a message) and then disappear? Collapse into a small "setup complete" badge? Don't leave a completed checklist sitting around at 100% forever — it has done its job and should get out of the way, otherwise it becomes visual clutter that undercuts the sense of momentum for the *next* thing you want them to do.

9. **Instrument every item, not just checklist-open.** You need per-step completion rates and time-between-steps, not just "did they finish the whole checklist." That data tells you which single step is bleeding the most users — the checklist itself becomes a diagnostic tool, feeding directly into Lesson 9's activation metric and Lesson 10's leak-finding.

```mermaid
sequenceDiagram
    participant U as New user
    participant P as Product
    participant CL as Checklist widget

    U->>P: Signs up
    P->>CL: Render checklist (1 of 5 pre-checked)
    CL-->>U: "You're already 20% there"
    U->>P: Completes step 2 (via checklist link)
    P->>CL: Mark step 2 done
    CL-->>U: 2 of 5 checked, bar fills
    U->>P: Completes step 3 (organically, not via checklist)
    P->>CL: Detect event, mark step 3 done anyway
    CL-->>U: 3 of 5 checked
    Note over U,CL: Goal-gradient pull increases<br/>as remaining steps shrink
    U->>P: Completes final step
    P->>CL: 5 of 5 — trigger completion state
    CL-->>U: Brief celebration, then collapse
```
**Takeaway: the checklist has to notice progress no matter where it happens, or the feedback loop that drives the goal-gradient effect breaks.**

> **Common misconception:** "A progress bar is a progress bar — endowed progress is just about starting above zero." It's specifically about the *user believing the head start was already progress toward the goal*, not an arbitrary bonus. Giving someone 20% off their first checklist step (a discount) doesn't trigger the effect; pre-checking a real, already-completed action does. The mechanism requires the early credit to feel earned and connected to the same goal, not bolted on.

## Produce the artifact

Draft a **setup checklist spec** for a real or hypothetical product. Include:

1. **The aha-moment path** (pulled from your Lesson 2/3 work, or a fresh 3-5 step path if you're starting cold) — the exact ordered actions a new user takes to first value.
2. **The checklist as it will render**, item by item, in order, with:
   - What's pre-checked for free, and why it's a genuine completed action (not a fake credit).
   - The action each item triggers when clicked (inline completion vs. deep link).
   - Which item is deliberately the "easy win" placed early.
3. **The persistence model** — where does this checklist live (corner widget, nav progress bar, dashboard banner), and how does a user dismiss/re-open it without losing state?
4. **The completion state** — what happens at 100%, and what replaces the checklist afterward.
5. **The instrumentation plan** — one event per checklist item (e.g., `checklist_step_completed` with a `step_name` property) plus a `checklist_step_skipped` or time-to-complete field per step, so you can later find the leak.

Keep it to one page. If you can't fit the checklist description in a few sentences per item, it's too complicated for a checklist — go trim it, not the spec.

## Pitfalls

- **Checklist items that aren't on the critical path.** The moment a stakeholder gets a free item added to "increase visibility" of some feature nobody needs yet, the checklist stops being a map to value and starts being a marketing banner. Every item must earn its place by being required for the aha moment.
- **Fake pre-completion.** Checking a box for something the user hasn't actually done erodes trust the instant they notice, and undermines the entire mechanism — endowed progress only works because the credit feels real.
- **Checklists with no completion state.** A checklist stuck at "4 of 5" forever because the last item is broken, or one that sits at "5 of 5" for months because nobody built the collapse logic, both become dead weight the user tunes out — which then also mutes any *future* checklist you try to show them.
- **Confusing "many steps" with "thorough onboarding."** A 12-item checklist doesn't feel more helpful than a 4-item one — it feels like the product is complicated. If your setup genuinely has that many required steps, that's a friction problem to solve with Lesson 4's tools, not a checklist-design problem to paper over.
- **Making the checklist the only path to complete a step.** If checking box #3 requires going through the checklist's exact flow, but the user naturally discovers and uses that feature another way, you'll either double-count or (worse) never mark it done and falsely tell the user they're not finished. Detect the underlying action, not just clicks on the checklist itself.
- **Reusing the goal-gradient/endowed-progress framing to justify manipulation.** These effects are well-documented, but they're tools for guiding a user toward value they actually want, not for extracting commitment toward something that doesn't serve them (a checklist that pushes users to add a payment method before they've gotten any value, for instance). The bowling-alley-bumpers framing exists precisely to keep the target the pins — real value — not the bumpers themselves.

## Terms used

- **Goal-gradient effect** — the tendency to increase effort and speed as perceived proximity to a goal increases; originally documented in animal maze-running studies and later shown in human reward-card completion behavior.
- **Endowed progress effect** — the tendency to pursue a goal harder when given a head start toward it, even an arbitrary one, because the head start is perceived as already-earned progress (Nunes & Drèze car-wash stamp-card study).
- **Zeigarnik effect** — the tendency for incomplete or interrupted tasks to be remembered and to occupy attention more than completed ones.
- **Bowling-alley bumpers** — a metaphor for guided setup: the product doesn't carry the user to the pins (the aha moment), it just narrows the lane so a default, minimal-effort path can't miss.
- **Critical path (to value)** — the minimum ordered set of actions required to reach the aha moment, as defined in Lesson 2; the only legitimate source of checklist items.

## Going deeper

- Nunes, J. C., & Drèze, X., "The Endowed Progress Effect: How Artificial Advancement Increases Effort" (Journal of Consumer Research, 2006) — the original car-wash stamp-card study.
- Hull, C. L. — foundational goal-gradient research on maze-running behavior, the basis for later human-behavior goal-gradient studies (e.g., loyalty-card completion rates accelerating near the end).
- Zeigarnik, B. — the original 1927 memory-for-interrupted-tasks research underlying the Zeigarnik effect.
- Look at how project-management and CRM tools (the kind of product where "getting set up" is itself the product) design their own onboarding checklists — they're often the most self-aware examples because the team building them also builds checklist features for a living.

## Check yourself

<details>
<summary>1. Why does pre-checking a genuinely-completed step at 20% (instead of starting at 0%) tend to increase completion, when the remaining work is identical either way?</summary>

Because of the endowed progress effect — completion is driven by *perceived* distance to the goal, not just actual remaining effort. A head start that's framed as already-earned progress makes the user feel underway rather than starting from nothing, which increases the odds they finish.
</details>

<details>
<summary>Answers</summary>

1. See above — endowed progress effect: perceived proximity to a goal drives effort, and a genuine (not fake) head start shifts that perception favorably even though remaining work is unchanged.

2. **Why should the first unchecked checklist item usually be the easiest remaining one, not the most important one?** Because the goal-gradient effect means completing any step increases motivation to complete the next — an early quick win builds momentum that carries the user into the harder, more valuable steps that follow.

3. **What's wrong with a checklist item that links to a "learn how" article instead of directly triggering the action?** It adds a click (or several) between intent and completion, bleeding the very momentum the checklist is designed to build; every extra step between "click checklist item" and "see the checkmark" is friction eating into the mechanism's effectiveness.

4. **A checklist sits at "5 of 5 complete" indefinitely with no collapse or celebration. What's the harm?** It becomes visual clutter the user tunes out, which mutes the Zeigarnik/goal-gradient pull for any future checklist or progress indicator you try to show them — the completed state needs a deliberate exit, not just an absence of further design.

5. **Why must checklist items be detected by the underlying action, not just by clicks within the checklist widget itself?** Users often complete a step organically elsewhere in the product; if the checklist only tracks clicks on itself, it will either fail to mark real progress (falsely telling the user they're not done) or force a redundant, frustrating re-completion through the checklist's own flow.
</details>

## TL;DR

- A setup checklist has two jobs: navigation (which steps matter, in order) and motivation (making finishing feel inevitable) — this lesson is about the second job.
- **Goal-gradient effect:** effort increases as perceived proximity to the goal increases — visible progress accelerates completion.
- **Endowed progress effect:** a genuine, pre-completed head start (even for something trivial) makes the remaining work feel shorter and gets it finished faster than starting at zero.
- **Zeigarnik effect:** unfinished, visible tasks nag at attention — keep the checklist persistent, not a one-time modal.
- Checklist items must come only from the aha-moment critical path (Lesson 2-4 work) — never add items for stakeholder visibility.
- Cap visible items at 3-5; front-load the easiest win; save effortful steps for the middle once the user is invested.
- Detect completion by the underlying action, not just clicks on the checklist — and design the 100%-complete state on purpose instead of leaving it stale.
- Instrument every item individually; the checklist doubles as a diagnostic tool for finding your biggest activation leak (Lessons 9-10).
- The mental model is bowling-alley bumpers: narrow the lane toward real value, don't fake progress or manipulate toward something the user doesn't actually want.
