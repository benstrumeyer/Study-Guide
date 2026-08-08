---
title: "L02 — Issues and Workflow States"
tier: Beginner
lesson_handle: "Create five issues for a real project, each titled as a concrete action, with correct priority and an estimate; then walk one of them through Backlog → Started → Completed, and explain in plain language what each state category signifies and why category matters more than status name."
tags: [linear, project-management, beginner, issues, workflow-states, priority, estimates]
series: linear-product-issue-management
rung: 2
---

# Issues and Workflow States

> **The atom**: an issue is a title, a status, and a team — everything else is optional on purpose, because friction-free capture is the whole point.

**Tier:** Beginner · **Lesson handle:** Create five issues for a real project, each titled as a concrete action, with correct priority and an estimate; then walk one of them through Backlog → Started → Completed, and explain in plain language what each state category signifies and why category matters more than status name.

---

## Intuition

Think about the difference between a good kitchen ticket rail and a bad one. A bad system makes the line cook fill out a form for every order — allergens, table number, seat position, a paragraph of context — before the ticket is even valid. Orders back up not in the kitchen but at the *writing* step. A good system lets a ticket be as simple as "2× burger, medium" and pinned to the rail in one motion; detail gets added only where detail earns its keep. The rail itself has a few clear zones — new, cooking, plated, out — and everyone reads a ticket's zone at a glance.

Linear's issue model is the good rail. An issue needs almost nothing to exist — just a title and a status — so a thought becomes a tracked task in one keystroke, and nothing slips through because filing was too much work. And the workflow is a small set of clearly named *zones* (categories) so anyone can read where a piece of work stands without interpreting one team's idiosyncratic column names.

The temptation, coming from heavier tools, is to treat every issue like a legal document. Resist it. The friction you remove at capture is exactly the friction that was causing work to go untracked in the first place.

---

## What's Actually Happening

### The issue as atomic unit

The **issue** is the most basic concept in Linear; nearly everything else is scaffolding around it. Each issue belongs to exactly one **team** and receives an identifier built from the team's key plus an incrementing number: `ENG-123`, `DESIGN-45`. That identifier is not decoration — it's how you reference the issue in a git commit, in a Slack message, in conversation, and directly in API calls, where you can pass `ENG-123` in place of the internal UUID.

Only two fields are required: a **title** and a **status**. That minimalism is a deliberate design stance. The easier it is to capture a thought as an issue, the less real work slips through the cracks — so Linear makes everything else optional and lets you enrich later.

### Issue properties, precisely

Know these exactly, because the higher levels (views, the API, agents) all key off them:

- **Priority** — a fixed five-point scale: **0 = no priority, 1 = urgent, 2 = high, 3 = medium, 4 = low.** Worth memorizing the numbers because the API uses them directly, and unprioritized issues (0) sort *last*, not first.
- **Estimate** — an optional numeric size on the issue. Hold the honest use of it from the very beginning: estimates exist to *forecast* (a project's graph aggregates them to predict completion), never to grade individuals. Misusing estimates as a personal performance proxy is one of the most common and corrosive mistakes teams make.
- **Labels** — tags used to build a filterable taxonomy (their own treatment at L06). Optional, but the foundation of good views later.
- **Assignee** — the single person responsible. One assignee, by design.
- **Due date** — an optional target date; some intake flows apply automatic deadlines to signal urgency.
- **Relations and sub-issues** — links between issues (blocked/blocking, related, duplicate) and decomposition into children. Covered in depth at L06.

The shape of an issue, roughly as an API consumer would see it:

```json
{
  "id": "9f1e2c9a-4b7e-4d3a-8e2f-1a2b3c4d5e6f",
  "identifier": "ENG-123",
  "title": "Add retry to the payments webhook",
  "priority": 2,
  "estimate": 3,
  "labels": ["bug", "area:billing"],
  "assignee": "priya@example.com",
  "dueDate": "2026-08-21",
  "state": { "name": "In Progress", "type": "started" }
}
```

*`state.type` is the category automations key off; `state.name` is the per-team cosmetic label.*

### Workflow states and — crucially — categories

As work progresses, an issue moves through **workflow states**. States are ordered *per team* and each state belongs to one of a small, fixed set of **categories**. The categories are the load-bearing concept:

- **Triage** — an optional review inbox for incoming work before it enters the real workflow (full lesson at L03).
- **Backlog** — accepted but not yet scheduled.
- **Unstarted** — scheduled, not begun (commonly a status named "Todo").
- **Started** — in flight (commonly "In Progress," "In Review," "Ready to Merge").
- **Completed** — done.
- **Canceled** — abandoned, won't-fix, couldn't-reproduce.

```mermaid
stateDiagram-v2
    [*] --> Triage: created via integration<br/>or cross-team
    [*] --> Backlog: created directly
    Triage --> Backlog: accepted
    Triage --> Canceled: declined
    Backlog --> Unstarted: scheduled
    Unstarted --> Started: work begins
    Started --> Completed: done
    Started --> Canceled: abandoned
    Completed --> [*]
    Canceled --> [*]
```

*An issue occupies exactly one category at a time; status names vary per team, but the categories above are the stable contract.*

There is also a fixed, special **Duplicate** state, applied automatically when you mark an issue as a duplicate of another (shortcut `MM`): it moves the duplicate to a Canceled-type status and merges its attachments and customer requests into the canonical issue. You can't create a custom duplicate status — it's a reserved category of its own.

Here's the point that separates people who *use* Linear from people who *understand* it: **the category carries the meaning; the status name is cosmetic.** A team can name its Started states "In Progress," "In Review," and "Ready to Merge," and every automation, every API consumer, and every agent treats all three as *Started*. When you set an issue's status via the API you pass a `stateId`, but tools reason about the state's *type* (backlog, started, completed…). So two teams with wildly different status names can still be reported on uniformly, because the categories underneath are the same six. This is exactly why Linear can be opinionated about the *categories* while letting you rename the *statuses*.

### Write issues, not user stories

The cultural rule that makes Linear issues good comes straight from the Linear Method: **write issues, not user stories.** Linear treats the "As a [user], I want [x] so that [y]" template as an anti-pattern for product development. Instead, write a short, plain-language description of a concrete task, and — this is the part that matters most — scope it small enough that several issues can be finished in a single week.

The reasoning is motivational and practical at once. Large issues make progress invisible, which is demotivating; small issues produce a steady drumbeat of things marked Done, which sustains momentum. And small issues mean small diffs, which makes code and design review easy. The small-issue habit pays off at every downstream stage — cycle planning, review, forecasting, and (later) an agent's ability to take an issue end-to-end.

---

## The Workflow (Copy This)

A repeatable habit for filing and moving issues:

**1. Capture first, enrich later.** When a thought arrives, hit `C`, type a concrete title, save. Don't stall on labels or estimates at capture time — you can add them in the queue.

**2. Title as an action.** Write the title as the thing to be done — "Add retry to the payments webhook," not "Payments webhook." A reader should know what "done" means from the title alone.

**3. Scope it to a week.** If the issue can't plausibly be finished in a week, split it into sub-issues now (L06), while the shape is fresh.

**4. Set priority honestly.** Reserve Urgent (1) for genuine urgency. If everything is urgent, nothing is.

**5. Estimate for forecasting, not judgment.** Add an estimate so the project graph can forecast — and never use someone's estimates to evaluate them.

**6. Let category, not name, tell you where it is.** As you move an issue, think in categories: is it Backlog, Started, or Completed? The status name is just the local label for that category.

---

## Produce the Artifact

Create five real issues and document them, then narrate one issue's journey.

```
# Five Issues + One Journey

## The five issues (real project: [name])
1. [ENG-__] Title (action phrasing): ____________  | priority: __ | estimate: __
2. [ENG-__] ...
3. [ENG-__] ...
4. [ENG-__] ...
5. [ENG-__] ...
(Each title should make "done" obvious; each should be finishable in ~a week.)

## One issue's journey
Issue: [ENG-__]
- Backlog: it sits here because [accepted, not yet scheduled].
- Started (status name in my team: "______"): moved here when [work actually began].
- Completed (status name: "______"): moved here when [done meant ...].

## Why category > name
My team names its Started states [____, ____]. An automation / the API / an agent
treats them all as "Started" because [category carries meaning, name is cosmetic].
One concrete consequence: [e.g., a "work in progress" view filters on the Started
category and catches both names automatically].
```

---

## Pitfalls

**Pitfall 1: Over-filling issues at capture.** Demanding labels, estimates, assignees, and a paragraph before an issue is "valid" reintroduces exactly the friction that causes work to go untracked.

*Fix*: Title + status is enough to create. Enrich in the queue or during triage.

**Pitfall 2: Vague titles.** "Fix the thing," "Login," "Bug" — titles that don't describe the task force everyone to open the issue to learn anything.

*Fix*: Phrase the title as the concrete action so the queue is readable at a glance.

**Pitfall 3: Giant issues.** A single issue covering a week-plus of work hides progress and produces an unreviewable diff.

*Fix*: Split into sub-issues scoped to finish within a week each.

**Pitfall 4: Estimate abuse.** Turning estimates into a per-person productivity scoreboard poisons them — people inflate to look productive or sandbag to look accurate, and the forecast breaks.

*Fix*: Frame estimates explicitly as forecasting inputs for the project graph, and never cite them in performance conversations.

**Pitfall 5: Fixating on status names over categories.** Building an automation or filter around the literal string "In Progress" breaks the moment a team renames it or adds "Ready to Merge."

*Fix*: Reason in categories (Started, Completed, …). Names are per-team cosmetics; categories are the stable contract.

**Pitfall 6: Everything is Urgent.** Priority inflation makes the field meaningless and defeats the point of triage and views.

*Fix*: Keep Urgent (1) rare and real; use High/Medium/Low for the rest.

---

## Terms Used

**Issue**: The atomic unit of work; belongs to exactly one team; requires only a title and status.

**Identifier**: An issue's `TEAM-number` handle (e.g. `ENG-123`); usable in API calls in place of the UUID.

**Priority**: Fixed scale — 0 none, 1 urgent, 2 high, 3 medium, 4 low; unprioritized sorts last.

**Estimate**: Optional numeric sizing; honest use is forecasting via the project graph, not scoring people.

**Assignee**: The single person responsible for an issue.

**Due date**: Optional target date on an issue.

**Workflow state (status)**: The stage an issue is in; ordered per team; required on every issue.

**Category**: The fixed type a status belongs to — Triage, Backlog, Unstarted, Started, Completed, Canceled (plus Duplicate). Carries the meaning that tools and the API reason over.

**Duplicate**: A fixed state applied automatically when merging duplicates (`MM`); Cancels the duplicate and merges its attachments into the canonical issue.

**Write issues not user stories**: The Linear Method rule to write short, concrete, plain-language tasks scoped small, rather than formal user-story templates.

---

## Going Deeper

**To solidify this lesson:**
- Read Linear's "Issue status" / configuring-workflows doc to see the category list and an example real-world workflow.
- Read the "Write issues not user stories" section of the Linear Method for the reasoning behind small, concrete issues.

**What you're not ready for yet:**
- Customizing the workflow itself (L03) — learn to move through it before reshaping it.
- Relations and sub-issues in depth (L06) — you'll use the basics here; the modeling comes later.

**Bridge to L03:** So far issues live inside "a team" as an abstraction. Next you'll make the team concrete: it's the real unit of configuration, it owns the very workflow states you just moved through, and it comes with **Triage** — the review inbox that keeps incoming work from polluting the backlog, run by a rotating "goalie." The categories you learned here are exactly what you'll arrange when you design a team's 5–7-state workflow.
