---
title: "L03 — Teams, Workflows, and Triage"
tier: Novice
lesson_handle: "Enable Triage for one team, define a 5–7 state workflow with written entry/exit criteria, set a default status, and configure triage responsibility. Then process three incoming issues from the queue — one accepted into the backlog with labels, one declined with a reason, one snoozed — and explain each decision."
tags: [linear, project-management, novice, teams, sub-teams, workflows, triage]
series: linear-product-issue-management
rung: 3
---

# Teams, Workflows, and Triage

> **The unit of configuration**: issues are the atoms, but the *team* is the machine — it owns the workflow, the cycles, the labels, and the front door (Triage) that keeps noise out of the backlog.

**Tier:** Novice · **Lesson handle:** Enable Triage for one team, define a 5–7 state workflow with written entry/exit criteria, set a default status, and configure triage responsibility. Then process three incoming issues from the queue — one accepted into the backlog with labels, one declined with a reason, one snoozed — and explain each decision.

---

## Intuition

A busy restaurant kitchen doesn't let every walk-in shout orders directly at the line cooks. There's an expo station at the pass: tickets land there, someone reads each one, checks it's complete, decides whether it goes on the line now or waits, and routes it to the right station. Without the expo, the line drowns in half-formed, out-of-order, duplicate tickets and the cooks spend their energy sorting instead of cooking.

**Triage** is Linear's expo station, and the **team** is the kitchen — the thing that actually owns a workflow, a rhythm, and a front door. New engineers treat Linear as a bag of issues; the leap to novice is realizing that almost everything meaningful is configured *at the team level*, and that a team without a functioning intake process will slowly fill its backlog with noise nobody vetted.

---

## What's Actually Happening

### The team is where the system lives

A **team** owns its own issues, its own set of **workflow states**, its own **cycles**, its own **labels**, and its own **archive**. Two teams in the same workspace can be configured completely differently, and every issue belongs to exactly one team — which makes "which team owns this?" the first routing question for any piece of work.

Teams can also nest. A **parent team** can have **sub-teams** that inherit certain settings — workflow configuration, cycles, or labels — depending on how the structure is set up. This lets related groups (say, a platform group with frontend and backend sub-teams) stay aligned on the essentials while still operating independently where they need to. You don't need sub-teams early; just know the mechanism exists so you don't over-create flat teams to simulate hierarchy.

### Designing a workflow: 5–7 states with real criteria

When you customize a team's **workflow**, the hard-won guidance is **5–7 states**, each with clear **entry and exit criteria**. Fewer, and the states don't reflect how work actually moves; more, and the board becomes illegible — nobody agrees what each column means and issues stall in ambiguous middles.

A representative setup (close to what Linear's own product team runs) maps names to categories like this:

- **Backlog** category: *Icebox*, *Backlog*
- **Unstarted**: *Todo*
- **Started**: *In Progress*, *In Review*, *Ready to Merge*
- **Completed**: *Done*
- **Canceled**: *Canceled*, *Won't Fix*, *Could Not Reproduce*

Notice that several named statuses can share one category — which is exactly why (from L02) automations and the API reason about the *category*, not the name.

```json
{
  "team": "ENG",
  "defaultStateId": "state-icebox",
  "states": [
    { "name": "Icebox",      "type": "backlog" },
    { "name": "Backlog",     "type": "backlog" },
    { "name": "Todo",        "type": "unstarted" },
    { "name": "In Progress", "type": "started" },
    { "name": "In Review",   "type": "started" },
    { "name": "Done",        "type": "completed" },
    { "name": "Won't Fix",   "type": "canceled" }
  ]
}
```

*Six status names, five categories — the category is what an automation or view filters on.*

You also set a **default status**: the state newly created issues land in. By default it's the first Backlog status, but if Triage is enabled, integration-created and cross-team issues default to Triage instead. The discipline is to write down, for each status, what has to be true for an issue to *enter* it and what has to be true to *leave* it — that's what stops issues from rotting in "In Review" for two weeks.

### Triage: the review inbox

**Triage** is an optional but extremely high-value per-team feature: a dedicated **review inbox** where issues wait to be vetted before entering the real backlog. Turn it on in Team Settings and it appears under the team name in the sidebar (navigate with `G` then `T`). Issues land in Triage in three situations: when they're created by an **integration** (a bug from Sentry, a message from Slack), when they're created by a **member of another team** filing into yours, or when someone **creates them directly in the triage view**.

The purpose is to give you a deliberate moment — before work hits your backlog — to review, label, prioritize, deduplicate, and route each incoming issue. From the queue you can: **accept** it into the backlog (optionally you can require a priority be set before it's allowed to leave Triage); **decline** it (moves it to a Canceled-type status, with an optional comment explaining why); mark it a **duplicate** (`MM`, merging it into the canonical issue); or **snooze** it to hide it and resurface later at a time you choose or when there's new activity. This is the mechanism that keeps a backlog trustworthy — everything in it was looked at by a human on purpose.

```mermaid
flowchart TD
    A["Issue lands in Triage"] --> B{"Duplicate of an<br/>existing issue?"}
    B -->|"Yes"| C["Mark Duplicate (MM)<br/>merge into canonical issue"]
    B -->|"No, but not ready to decide"| D["Snooze until<br/>a chosen time/activity"]
    B -->|"No, and not worth doing"| E["Decline<br/>with a comment"]
    B -->|"No, and worth doing"| F{"Team requires priority<br/>before leaving Triage?"}
    F -->|"Yes"| G["Set priority, then accept"]
    F -->|"No"| H["Accept as-is"]
    G --> I["Issue enters Backlog"]
    H --> I
```

*The goalie's per-issue decision when clearing the queue — every branch ends in an explicit, recorded choice, not a default.*

### Triage responsibility: the "goalie"

An inbox with no owner is an inbox that gets ignored. **Triage responsibility** assigns a rotating owner for monitoring the queue — Linear's own teams call this person the "goalie," and engineers or PMs rotate through it, typically weekly. You can drive the rotation off a paging schedule (PagerDuty, Opsgenie, Rootly, Incident.io) or run a custom one via the opened-up API, and whoever's currently responsible is visible to anyone creating an issue, plus recorded in issue history. Linear recommends this for any team using Triage — it's the difference between "someone will get to it" and "Priya has it this week."

### Automating intake (higher plans)

On top of manual triage, three features scale it. **Triage rules** auto-route incoming issues by conditions — route by customer name, source, or keyword to the right team or assignee (hold Shift to build "any of these" conditions). **Triage Intelligence** uses an LLM to analyze each new issue against your existing ones and proactively suggest assignee, label, and team, and surface likely duplicates or related issues. **Triage Automations** use Linear Agent to carry out flexible, instruction-based actions on triage issues — automatic translation, attaching a relevant document, adding a context comment. These are Business/Enterprise features; the manual foundation (Triage + responsibility) is the part every team should adopt first.

---

## The Workflow (Copy This)

Setting up and running a team's intake:

**1. Design the workflow before the team fills up.** Pick 5–7 states across the categories and write one line of entry criteria and one line of exit criteria for each. Set the default status.

**2. Turn on Triage.** Team Settings → Triage. Decide whether to require priority before an issue can leave.

**3. Assign responsibility.** Set a rotation (or at least notifications) so the queue always has a named owner. Connect a paging schedule if you have one.

**4. Process the queue on a cadence.** The goalie clears Triage daily-ish: for each issue — accept (label + prioritize + route), decline (with a reason), duplicate, or snooze.

**5. Add rules once patterns emerge.** When you notice yourself routing the same kind of issue the same way repeatedly, encode it as a triage rule.

---

## Produce the Artifact

Stand up and exercise a real team's intake.

```
# Team Intake Setup: [team name]

## Workflow (5–7 states)
| Status name | Category | Entry criteria | Exit criteria |
|-------------|----------|----------------|---------------|
| ...         | Backlog  | ...            | ...           |
| ...         | Unstarted| ...            | ...           |
| ...         | Started  | ...            | ...           |
| ...         | Completed| ...            | ...           |
| ...         | Canceled | ...            | ...           |
Default status for new issues: ______
Require priority before leaving Triage? [yes/no] — because ______

## Triage responsibility
Rotation: [weekly / paging schedule: ____]. Current goalie: ______

## Three processed issues
1. Accepted → backlog. Labels applied: [____]. Why: ______
2. Declined. Reason comment: "______". Why decline vs. backlog: ______
3. Snoozed until [date/activity]. Why snooze vs. accept now: ______
```

---

## Pitfalls

**Pitfall 1: Too many workflow states.** Ten-plus statuses feel expressive but make the board unreadable and stall issues in ambiguous middles.

*Fix*: Cap at 5–7 with written entry/exit criteria. If you want a new status, first check whether a label captures the distinction instead.

**Pitfall 2: Triage with no owner.** An unassigned queue is an ignored queue; issues pile up and the backlog stops being trustworthy.

*Fix*: Always set triage responsibility — a rotation or at minimum notifications.

**Pitfall 3: Using Triage as a second backlog.** If everything gets "accepted" without real review, Triage is just a slower path to the same unvetted pile.

*Fix*: Genuinely decide per issue — accept, decline, duplicate, or snooze. Declining with a reason is a feature, not a failure.

**Pitfall 4: Treating settings as global.** Changing a workflow and expecting it everywhere — configuration is per-team.

*Fix*: Confirm which team you're editing. Use sub-teams and inheritance intentionally when several teams should share settings.

**Pitfall 5: Automating intake before understanding it.** Jumping straight to triage rules/intelligence encodes a routing logic you haven't validated by hand.

*Fix*: Run manual triage long enough to see the real patterns, then automate the ones that repeat.

---

## Terms Used

**Team**: The unit of configuration — owns its issues, workflow, cycles, labels, and archive. Every issue belongs to exactly one.

**Sub-team**: A team nested under a parent, inheriting settings such as workflow, cycles, or labels.

**Workflow**: The ordered set of statuses a team's issues move through; best kept to ~5–7 with clear entry/exit criteria.

**Default status**: The state new issues land in (first Backlog status, or Triage if enabled).

**Triage**: A per-team review inbox where incoming issues wait to be reviewed, labeled, prioritized, and routed before entering the backlog. Navigate with `G` then `T`.

**Triage responsibility**: A rotating ownership schedule for the queue (the "goalie"), optionally driven by a paging schedule.

**Triage rules**: Condition-based auto-routing of incoming issues to the right team or assignee.

**Triage Intelligence**: LLM suggestions of assignee/label/team plus duplicate detection on new triage issues (higher plans).

**Triage Automations**: Instruction-based actions run by Linear Agent on the triage queue (higher plans).

---

## Going Deeper

**To solidify this lesson:**
- Read Linear's "Triage" and "Configuring workflows" docs — both are short and authoritative.
- Read Linear's "How our CX team works in Linear" write-up for a real-world goalie/close-the-loop intake system.

**What you're not ready for yet:**
- Cycles (L04) — the team owns them, but planning a cadence deserves its own lesson.
- Triage automation via agents (L10) — build the manual muscle first.

**Bridge to L04:** You've built the team's front door and its workflow. Next comes its heartbeat: **cycles**, Linear's automated, repeating sprints. You'll learn why a cycle deliberately does *not* end in a release, why incomplete work rolls over automatically, and how to plan to a capacity you can actually hit — turning the backlog you're now curating into a sustainable weekly rhythm.
