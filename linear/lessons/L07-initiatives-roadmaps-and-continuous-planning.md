---
title: "L07 — Initiatives, Roadmaps, and Continuous Planning"
tier: Advanced
lesson_handle: "Model one real company goal as an initiative containing at least two projects. Trace a single feature all the way down — initiative → project → the issues planned into a cycle — and write the one-sentence 'why' that connects a specific issue back up to the initiative. Then describe what the roadmap view tells a leader that the project view alone does not."
tags: [linear, project-management, advanced, initiatives, roadmaps, strategy, continuous-planning]
series: linear-product-issue-management
rung: 7
---

# Initiatives, Roadmaps, and Continuous Planning

> **Why the work matters**: initiatives group projects under a company goal, so one feature carries meaning at every altitude at once — in a single connected model, not a deck you re-sync by hand.

**Tier:** Advanced · **Lesson handle:** Model one real company goal as an initiative containing at least two projects. Trace a single feature all the way down — initiative → project → the issues planned into a cycle — and write the one-sentence 'why' that connects a specific issue back up to the initiative. Then describe what the roadmap view tells a leader that the project view alone does not.

---

## Intuition

Most companies keep strategy and execution in two different universes. Strategy lives in a slide deck: a quarterly roadmap with big colored bars and confident arrows. Execution lives in the tracker: a churning pile of tickets. The two are connected only by a human who periodically translates between them — pulling status out of the tracker, massaging it into the deck, and hoping the deck is still true by the time the meeting happens. The moment anything changes, the deck is a polite fiction.

Linear's bet is that this gap shouldn't exist. **Initiatives** put the strategic layer *inside the same model as the work*, so "the roadmap" isn't a separate artifact that drifts — it's a live view of the same issues your engineers are actually moving. The payoff: a single piece of work carries meaning at every altitude simultaneously, and "in progress" means something you can verify rather than something someone asserted in a status meeting.

---

## What's Actually Happening

### Initiatives: goals that group projects

An **initiative** expresses a high-level company goal and organizes the **projects** that contribute to it. Where an issue answers "what am I doing now," a cycle answers "what are we doing this fortnight," and a project answers "what deliverable are we shipping," an initiative answers the different question: **why does this matter, and how do multiple efforts connect** toward one objective. It holds a curated list of projects and surfaces their combined progress and health.

Initiatives can nest into **sub-initiatives**, letting a large strategic area break into smaller strategic areas that still roll up into the larger objective. Recent initiative properties also let you manage them as first-class objects as the roadmap grows. Use an initiative when the question isn't just *what* the team is shipping but *why* and *how the efforts connect* — and note this is also the natural home for open-ended work that doesn't fit a single dated project.

```json
{
  "id": "init-activation",
  "name": "Increase activation",
  "projects": ["proj-mobile-onboarding", "proj-signup-simplify"],
  "subInitiatives": ["init-onboarding-redesign"]
}
```

*An initiative is a curated list of project ids (plus optional sub-initiative ids) — the roadmap view rolls this up automatically, nothing is hand-reconciled.*

### The full chain: initiative → project → cycle → issue

The reason the whole hierarchy earns its keep is that it makes one piece of work meaningful at every level, in **one connected model** rather than four tools reconciled by hand. Concretely, a feature exists as:

- an **initiative** — the strategic goal ("increase activation"),
- decomposing into one or more **projects** — the deliverables ("new onboarding flow"), each with a lead and brief,
- whose **issues** get planned into **cycles** — the execution rhythm — and worked to Done.

Because it's one model, "in progress" is verifiable: a roadmap item is in progress not because someone mentioned it, but because a team is demonstrably moving scoped issues through a real cycle. You can trace any issue back up to the initiative it serves and state, in one sentence, *why* it exists.

```mermaid
flowchart TD
    I["Initiative<br/>Increase activation"] --> P1["Project<br/>Mobile onboarding v2"]
    I --> P2["Project<br/>Simplified signup"]
    P1 --> C1["Cycle Aug 10-24"]
    C1 --> ISS1["ENG-501<br/>Add progress bar"]
    C1 --> ISS2["ENG-502<br/>Skip step for returning users"]
```

*One connected model, not four reconciled by hand — a leaf issue traces straight back to the company goal it serves.*

### Roadmaps and the leadership view

The workspace-level **initiatives** and **roadmap** views are built for the strategic altitude. A leader sees the goals, the projects under each, their health, and their timelines in one place; can group by start/target date (using the same date granularities from L05); and can spot dependencies and forecast completion from historical data. This is what the roadmap tells a leader that a single project view can't: the *portfolio* picture — which goals are on track, where efforts collide or depend on each other, and whether the sum of the projects actually adds up to the objective.

### Continuous planning

Put together, this is what Linear calls **continuous planning**: strategy stays honestly and mechanically linked to execution, so a PM can convert live execution data into stakeholder language without maintaining a separate deck that's stale the moment it's made. Planning becomes an ongoing read of a coherent model rather than a periodic translation exercise. Linear's own practice is monthly-ish direction-setting — pick a few high-impact projects toward the goals, leave slack for feedback-driven work — rather than planning every hour of every week.

### Why this matters for L09–L10

This connectedness is the setup for the programmable layers. A clean initiative → project → cycle → issue chain is precisely what lets automated reporting and AI be trustworthy: when the hierarchy is real, an agent asked "how's initiative X tracking?" can answer from live, coherent data. When it's fragmented — projects not tied to initiatives, issues not in cycles, ownership unclear — any summary layered on top just launders the confusion. The strategy layer isn't only for humans; it's what makes the model machine-legible.

---

## The Workflow (Copy This)

Connecting strategy to execution:

**1. Name the goal as an initiative.** State the objective in outcome terms ("increase activation"), not output terms ("ship onboarding").

**2. Attach the contributing projects.** Add the 2+ projects that actually move the goal; use sub-initiatives if the area is large.

**3. Verify the chain is real.** For each project, confirm its issues are planned into cycles and owned — not floating.

**4. Write the one-sentence 'why' for a sample issue.** Pick a leaf issue and state how it ladders up to the initiative. If you can't, the chain is broken.

**5. Read the roadmap as a portfolio.** Group by date, look for dependencies and collisions, and check whether the projects sum to the goal.

**6. Plan continuously, not exhaustively.** Revisit direction on a monthly-ish cadence; leave slack for feedback-driven work.

---

## Produce the Artifact

Model a goal and trace it end to end.

```
# Initiative: [company goal, stated as an outcome]

## Contributing projects
1. [project] — lead: ____ — how it moves the goal: ____
2. [project] — lead: ____ — how it moves the goal: ____
(sub-initiatives, if any: ____)

## Trace one feature down
Initiative: [goal]
  → Project: [deliverable]
    → Issues in cycle [dates]: [ENG-__], [ENG-__]
One-sentence 'why' for [ENG-__]: "This exists because ______, which advances
[initiative] by ______."

## Roadmap vs. project view
The roadmap tells a leader [portfolio-level thing: which goals are on track, where
dependencies/collisions are, whether projects sum to the goal] that the single project
view does not, because ______.
```

---

## Pitfalls

**Pitfall 1: Initiatives as output labels.** Naming an initiative after a feature ("Onboarding v2") instead of an outcome ("increase activation") loses the *why* that initiatives exist to capture.

*Fix*: State initiatives as outcomes; let projects be the outputs beneath them.

**Pitfall 2: A roadmap deck alongside Linear.** Maintaining a separate slide roadmap re-creates the drift problem initiatives were meant to solve.

*Fix*: Make the initiatives/roadmap view *the* roadmap; present from it.

**Pitfall 3: Broken chains.** Projects not attached to initiatives, or issues not in cycles, so "in progress" can't be verified.

*Fix*: Enforce the chain — every project under an initiative, every active issue in a cycle, every project owned.

**Pitfall 4: Planning every hour.** Over-planning leaves no room for feedback-driven work and makes the plan brittle.

*Fix*: Pick a few high-impact projects per period; leave deliberate slack.

**Pitfall 5: Ignoring the machine-legibility payoff.** Treating the hierarchy as bureaucracy rather than the substrate that makes reporting and AI trustworthy.

*Fix*: Keep the chain coherent precisely so summaries — human or agent — have real data to stand on (L10).

---

## Terms Used

**Initiative**: A high-level company goal that organizes the projects contributing to it; expresses *why* work matters and *how* efforts connect. Can nest into sub-initiatives.

**Sub-initiative**: An initiative nested under a parent initiative, for breaking a large strategic area into smaller ones that still roll up.

**Roadmap**: A time-oriented view of projects/initiatives connecting strategy to timelines; the leadership/portfolio surface.

**Continuous planning**: Keeping strategy mechanically linked to live execution so planning is an ongoing read of a coherent model, not periodic deck translation.

**The chain (initiative → project → cycle → issue)**: The connected hierarchy that lets one piece of work carry meaning at every altitude and be verified as truly in progress.

---

## Going Deeper

**To solidify this lesson:**
- Read Linear's "Initiatives and sub-initiatives" doc and its "Continuous planning in Linear" write-up.
- Read the Linear Method's "Set the product direction" and "Set useful goals" sections.

**What you're not ready for yet:**
- Wiring automated reporting/integrations (L08) — easier once the strategy chain is coherent.
- Agent-driven rollups (L10) — they depend on exactly this chain being real.

**Bridge to L08:** You've connected strategy to execution. Next you'll make execution *maintain itself*: **integrations and automation** so status updates without anyone dragging cards, plus **intake** paths (support integrations, Customer Requests, Linear Asks) that funnel real-world feedback into this coherent model — closing the loop from a customer's words to a shipped fix and back.
