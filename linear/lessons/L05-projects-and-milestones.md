---
title: "L05 — Projects and Milestones"
tier: Intermediate
lesson_handle: "Create a real project with a named lead, a one-paragraph brief, start/target dates at appropriate granularity, and 2–3 milestones. Add issues with estimates, then post a project update whose health status you can justify by pointing at the progress graph — and note what the graph forecasts for completion versus your target date."
tags: [linear, project-management, intermediate, projects, milestones, project-updates, forecasting]
series: linear-product-issue-management
rung: 5
---

# Projects and Milestones

> **The deliverable**: cycles are *when*, projects are *what, and toward what outcome* — owned by one person, dated to your real certainty, and forecast from the estimates underneath.

**Tier:** Intermediate · **Lesson handle:** Create a real project with a named lead, a one-paragraph brief, start/target dates at appropriate granularity, and 2–3 milestones. Add issues with estimates, then post a project update whose health status you can justify by pointing at the progress graph — and note what the graph forecasts for completion versus your target date.

---

## Intuition

A cycle is the week's shift schedule; a project is the actual dish you're building toward — "launch the new checkout," "ship the mobile onboarding." Two very different questions. The shift schedule keeps a steady rhythm regardless of what's cooking. The dish has an owner who wrote the recipe, a set of stages that mark real progress (mise en place → sauce → plating), and an honest guess at when it'll be ready that tightens as it nears the pass.

The mistake teams make is running everything as loose cycle work with no thematic home, so "are we going to make the launch?" has no crisp answer — you're staring at a pile of tickets trying to infer a trajectory. A **project** gives that pile an owner, a boundary, stages, and a forecast, so the launch question has a real answer grounded in the work itself rather than in someone's gut.

---

## What's Actually Happening

### What a project is

A **project** groups issues (and optional documents) around a specific, time-bound **outcome** — a feature launch is the archetype. It has its own overview page, description, progress graph, milestone list, and update feed. Linear's mental model is that a feature should *start* as a project tied to a business outcome: define the user problem and the scope boundary first, then break it into issues — rather than starting from a giant spec or a scattering of loose tickets.

### The lead, and a short brief

Every project should have a named **lead** who owns the brief/spec and general execution. Others collaborate on the brief, split up the areas of work, and then write their own issues. This "one named owner responsible for the brief and delivery" rule is load-bearing — unowned projects drift and stall.

The brief itself should be *short*. Linear's practice is a concise project brief plus well-formed issues, not an exhaustive spec, on the theory that if issue quality is high the team moves fast with less ceremony. A common anti-pattern is writing a giant document for work that should be explored in smaller chunks; prefer a crisp problem statement and scope boundary over an encyclopedia.

### Dates at the granularity of your certainty

Projects have a **start date** and a **target date**, and the nice bit of realism is that you choose them at a *granularity matching your actual certainty*: a year, half-year, quarter, month, or precise day. Early on you say "Q3"; as it gets imminent you tighten to a specific day. This lets you plan honestly instead of inventing false precision — and those same timeframes work when grouping or filtering projects in roadmap/initiative views later. (You *can* create a project without a target date, but Linear encourages a clear start and end; open-ended work is often better modeled as an initiative.)

### One project per issue; projects span teams

An issue belongs to **at most one project** at a time. The sanctioned workaround for genuinely shared work is to create **sub-issues** and assign each to a different project. Conversely, a single project can be **shared across multiple teams** — when more than one team is involved, the project view splits into per-team tabs — which is how cross-functional launches are modeled without duplicating anything.

### Milestones: stages of completion

Inside a project, **milestones** mark meaningful stages of completion (e.g., "API complete," "internal beta," "GA"). You assign issues to milestones and can then filter and track progress against each stage, so "how close is the beta?" is answerable directly rather than by eyeballing a list.

```json
{
  "id": "proj-mobile-onboarding",
  "name": "Mobile onboarding v2",
  "lead": "priya@example.com",
  "startDate": "2026-Q3",
  "targetDate": "2026-10-15",
  "milestones": [
    { "name": "API complete",  "targetDate": "2026-09-01" },
    { "name": "Internal beta", "targetDate": "2026-09-20" },
    { "name": "GA",            "targetDate": "2026-10-15" }
  ]
}
```

*`startDate` at quarter granularity, `targetDate` at day granularity — precision matched to actual certainty, tightening as the project nears.*

### Project updates and health

**Project updates** are short posted statuses, each carrying a **health** signal — on-track, at-risk, or off-track — plus a written note. They're the mechanism for keeping stakeholders aligned *asynchronously*, replacing the weekly status meeting. The discipline is that the health you post should be defensible from the data: don't say "on-track" when the progress graph says otherwise.

### The estimate-driven progress graph

The project's **progress graph** forecasts a completion date from the **aggregate of issue estimates** and the rate of completion. This is the honest use of estimates surfacing again (from L02): they're a *forecasting input for the project*, never a per-person score. The graph is what turns "are we going to make the target date?" from a gut call into a read — if the forecast line lands past your target, that's your at-risk signal, and it's grounded in the actual work remaining.

### Projects vs. cycles vs. initiatives

Hold the whole ladder: an issue can sit in a **cycle** (scheduled this fortnight) and a **project** (part of this deliverable) at once, and projects roll up into **initiatives** (the company goal — L07). Cycles give rhythm; projects give direction and a forecast; initiatives give strategic meaning. Also note projects have their *own* lifecycle **statuses** — backlog, planned, started, paused, completed, canceled — distinct from the workflow states issues move through.

---

## The Workflow (Copy This)

Standing up a project that stays honest:

**1. Frame the outcome first.** Write the user problem and scope boundary before creating issues. Name the lead.

**2. Write a short brief.** A crisp problem statement plus scope, not a spec novel.

**3. Date to your certainty.** Set start/target at the coarsest granularity that's still honest; tighten as it nears.

**4. Break into issues with estimates.** Small, concrete issues (L02), each estimated so the graph can forecast.

**5. Add 2–3 milestones.** Mark the stages that actually matter and assign issues to them.

**6. Post updates with defensible health.** On a cadence, post an update whose on-track/at-risk/off-track call you can justify from the progress graph.

---

## Produce the Artifact

Create and instrument one real project.

```
# Project: [name]

Lead: ______
Brief (one paragraph): [user problem + scope boundary]
Start date: [granularity + value]  Target date: [granularity + value]
Teams involved: [one / which several]

## Milestones (2–3)
1. ______ — issues assigned: [n]
2. ______ — issues assigned: [n]
3. ______ (optional)

## Issues + estimates
[list a handful with estimates so the graph has data]

## Project update
Health: [on-track / at-risk / off-track]
Justification from the progress graph: [forecast line lands ~[date] vs. target [date],
so ...]
Note to stakeholders: "______"
```

---

## Pitfalls

**Pitfall 1: No named lead.** A project everyone owns is a project no one drives; it stalls quietly.

*Fix*: Assign one lead responsible for the brief and delivery.

**Pitfall 2: A giant brief instead of good issues.** Over-specifying up front wastes effort and still doesn't produce workable tasks.

*Fix*: Short brief + well-formed issues. Push the detail into the issues, where it's actionable.

**Pitfall 3: False-precision dates.** Committing to an exact day months out invents certainty you don't have and erodes trust when it slips.

*Fix*: Use the coarsest honest granularity (quarter/month) early; tighten to a day as it approaches.

**Pitfall 4: Trying to put one issue in two projects.** Issues are single-project by design; forcing it leads to duplicates.

*Fix*: Use sub-issues assigned to different projects for genuinely shared work.

**Pitfall 5: Health that ignores the graph.** Posting "on-track" against a forecast that says otherwise turns updates into fiction.

*Fix*: Let the progress graph set the health signal; write the note to explain it.

**Pitfall 6: Estimates as performance scores.** Same trap as L02 — it corrupts the very forecast the graph depends on.

*Fix*: Keep estimates framed as project-forecasting inputs only.

---

## Terms Used

**Project**: Time-bound work with a clear outcome, comprising issues and optional documents; has a lead, brief, progress graph, and updates. An issue belongs to at most one; projects can span teams.

**Lead**: The single named owner of a project's brief and delivery.

**Milestone**: A marker of a meaningful stage of completion inside a project; issues are assigned to milestones for tracking.

**Start / target date**: A project's bounds, chosen at a granularity (year/half/quarter/month/day) matching your certainty.

**Project update**: A posted status carrying health (on-track/at-risk/off-track) plus a note; aligns stakeholders asynchronously.

**Progress graph**: The project's forecast of completion, derived from aggregate issue estimates and completion rate.

**Project status**: A project's lifecycle stage — backlog, planned, started, paused, completed, canceled — distinct from issue workflow states.

---

## Going Deeper

**To solidify this lesson:**
- Read Linear's "Projects" doc for lead/brief conventions, date granularity, and project views.
- Read the Linear Method sections on scoping projects down and giving every project an owner.

**What you're not ready for yet:**
- Initiatives and roadmaps (L07) — the layer projects roll up into.
- Insights across projects (L07/L08) — needs several real projects to be meaningful.

**Bridge to L06:** You now have issues, cycles, and projects — a lot of work to look at. Next you'll learn to *slice* it: **views** (dynamic saved filters), a disciplined **label** taxonomy, and **relations/sub-issues** to model dependencies and decomposition. These are what make a busy project legible — and, later, what make it legible to an agent.
