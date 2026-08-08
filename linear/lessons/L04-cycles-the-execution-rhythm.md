---
title: "L04 — Cycles: The Execution Rhythm"
tier: Novice
lesson_handle: "Configure a 2-week cycle for a team, plan it to a capacity you can defend using estimates (including some bug work), run it for one iteration, then write a short retro: your completion percentage, what rolled over, and whether your capacity assumption held — with one concrete adjustment for next cycle."
tags: [linear, project-management, novice, cycles, sprints, capacity, momentum]
series: linear-product-issue-management
rung: 4
---

# Cycles: The Execution Rhythm

> **A heartbeat, not a deadline**: cycles are automated, repeating, and — crucially — they don't end in a release. Unfinished work rolls forward; momentum is the point.

**Tier:** Novice · **Lesson handle:** Configure a 2-week cycle for a team, plan it to a capacity you can defend using estimates (including some bug work), run it for one iteration, then write a short retro: your completion percentage, what rolled over, and whether your capacity assumption held — with one concrete adjustment for next cycle.

---

## Intuition

There are two ways to run a distance. One is a series of sprints to a finish line: go all-out, collapse, recover, do it again. The other is a sustainable cadence — a pace you can hold week after week, where the rhythm itself keeps you moving and a slower day just rolls into the next without drama. Sprint-to-the-line running feels productive and burns teams out; cadence running is boring and wins.

Linear's **cycles** are deliberately the second kind, and the naming is almost a trap: people hear "cycle," think "sprint," and import all the Scrum baggage — the commitment ceremony, the sprint that *ends in a shippable increment*, the failure narrative when you don't finish. Linear strips that out. A cycle is a *rhythm for focus*, not a delivery gate. Nothing ships because a cycle ended. Understanding that one difference changes how you plan and how it feels to fall short.

---

## What's Actually Happening

### Cycles are automated and repeating

A **cycle** is a team's repeating planning period. You set a **start day** and a **duration** once, and cycles recur every N weeks automatically — you never hand-create "Cycle 12." **Two weeks** is the most common and Linear's own recommended length: short enough that you don't lose sight of other priorities, long enough to build something substantial. Cycles belong to a team, and in nested structures can be inherited by sub-teams.

```json
{
  "id": "cycle-42",
  "number": 42,
  "team": "ENG",
  "startsAt": "2026-08-10",
  "endsAt": "2026-08-24",
  "scopeHistory": [18, 20, 20, 22],
  "completedIssueCountHistory": [2, 5, 9, 14]
}
```

*`scopeHistory` climbing mid-cycle is the honest signal that work got added after planning; `completedIssueCountHistory` is what the completion percentage is built from.*

### The defining difference: cycles don't end in a release

This is the concept to actually absorb. **A cycle does not end in a release.** It's a container for focus and a source of rhythm, not a promise to ship on a date. Nothing is deployed because the calendar rolled over; work ships when it's done, independent of the cycle boundary. This reframing removes the pathological pressure to stuff a cycle full and declare victory, which is the exact dynamic that makes sprint-based teams either pad estimates or cut corners near the boundary.

### Automatic rollover

Reinforcing that, **incomplete issues roll over automatically** to the next cycle. You don't lose unfinished work and you don't re-plan it by hand — it flows forward. Combined with "no release at the boundary," this means an unfinished issue is a scheduling fact, not a failure to explain. Linear surfaces estimated **workload** and **percent completion** for the cycle so you can *see*, honestly, whether you over-committed — data for next time, not a scoreboard.

### Planning to real capacity

Because estimates aggregate, you can plan a cycle to a defensible **capacity** rather than vibes. The discipline is restraint: plan to what the team can realistically finish and let the rest roll, instead of cramming to look ambitious. Over-loaded cycles don't produce more output; they produce the same output plus a demoralizing pile of "didn't finish."

Two inclusion rules make cycles honest. First, **fold bugs and small fixes into the cycle** rather than treating them as an invisible separate track — all software has more bugs than you can fix, and pretending they live outside the cycle just makes the cycle's numbers lie. Second, **keep issues small** so several get marked Done each week; the felt experience of steady completion is what actually sustains a team. Linear's phrasing is that the goal is *healthy momentum*, not a rush to the end.

### Cycles vs. projects

Hold the distinction that L05 builds on: a **cycle** is *when* work happens — a recurring schedule with no thematic grouping. A **project** is *what* work delivers — a curated set of issues around an outcome, with a deadline. An issue can be in a cycle and a project at once (it's scheduled *and* part of a deliverable). Cycles give you rhythm; projects give you direction. You need both.

---

## The Workflow (Copy This)

Running a healthy cycle:

**1. Set the cadence once.** Choose a start day and a 2-week duration; let it repeat. Don't recreate cycles manually.

**2. Plan to a capacity you can defend.** Use estimates to fill the cycle to a realistic number, not an aspirational one. Leave slack.

**3. Include bug/maintenance work.** Reserve part of capacity for bugs and small fixes so the plan reflects reality.

**4. Keep issues small.** Anything that can't finish in the cycle gets split, so the cycle shows steady completions.

**5. Don't treat the boundary as a deadline.** Let unfinished work roll. Read the completion percentage as feedback, not a grade.

**6. Retro on the numbers.** At cycle end, look at what completed vs. rolled over and adjust next cycle's capacity assumption by one concrete notch.

---

## Produce the Artifact

Run one real cycle and reflect.

```
# Cycle Retro: [team], cycle [dates]

## Plan
Duration: 2 weeks. Planned capacity (sum of estimates): ____
Bug/maintenance reservation: ____ (why this much: ____)

## Result
Completed: ____%  | Rolled over: [list or count]
Did the capacity assumption hold? [yes/no] — evidence: ____

## Why things rolled over
[Under-estimated? Interrupted by urgent work? Issues too big? ...]

## One adjustment for next cycle
[e.g., cut planned capacity by ~15%, or split issues estimated above N, or
protect more slack for triage-driven urgent work]
```

---

## Pitfalls

**Pitfall 1: Treating a cycle like a Scrum sprint that must ship.** Importing the "cycle ends in a shippable increment" model recreates exactly the deadline pressure Linear removed.

*Fix*: Internalize that cycles don't end in a release. Ship when done; use the cycle only for rhythm.

**Pitfall 2: Overloading the cycle.** Filling it to 100%+ of capacity guarantees a demoralizing rollover pile and tempts corner-cutting.

*Fix*: Plan under capacity and let unfinished work roll — rollover is automatic and blameless.

**Pitfall 3: Hiding bugs outside cycles.** Running feature work in cycles and bugs "on the side" makes completion numbers lie and starves maintenance.

*Fix*: Reserve explicit cycle capacity for bugs and small fixes.

**Pitfall 4: Issues too big to finish in a cycle.** Multi-week issues never get marked Done inside a cycle, so the team never feels progress.

*Fix*: Split into sub-issues sized to finish within the cycle.

**Pitfall 5: Reading completion percentage as a performance grade.** Weaponizing the number recreates estimate-inflation and kills the honesty the metric depends on.

*Fix*: Treat completion percentage as planning feedback for capacity, never as individual evaluation.

---

## Terms Used

**Cycle**: A team's automated, repeating planning period (start day + duration, recurs every N weeks); does not end in a release; incomplete issues roll over.

**Rollover**: Automatic movement of unfinished issues from a completed cycle into the next.

**Capacity**: The realistic amount of work (by estimate) a team can complete in a cycle; the basis for honest planning.

**Workload / completion percentage**: Cycle metrics Linear surfaces — estimated load and how much got done — used as planning feedback.

**Momentum**: The sustaining effect of steady, visible completions; the stated goal of cycles over rushing to a finish.

**Project (contrast)**: A curated, outcome-oriented, deadlined grouping of issues — the *what*, versus the cycle's *when* (L05).

---

## Going Deeper

**To solidify this lesson:**
- Read the Linear Method sections on cycles and momentum for the philosophy behind 2-week, non-release cadences.
- Read Linear's "Cycles" doc for the mechanics of automation, rollover, and cycle stats.

**What you're not ready for yet:**
- Projects and milestones (L05) — the thematic, outcome-oriented counterpart to cycles.
- Insights/velocity analysis (touched at L07/L08) — meaningful only after a few cycles of real data.

**Bridge to L05:** Cycles gave you *when*. Next you'll add *what and why toward a deliverable*: **projects** — outcome-oriented, deadlined groupings with a named lead, a brief, milestones, health updates, and an estimate-driven forecast graph. The small, estimated issues you're now planning into cycles are exactly what a project aggregates to predict its completion date.
