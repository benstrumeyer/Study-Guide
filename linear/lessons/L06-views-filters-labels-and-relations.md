---
title: "L06 — Views, Filters, Labels, and Relations"
tier: Intermediate
lesson_handle: "Design a label taxonomy for one team (name the dimensions and the values under each). Build two saved views from filters — one personal, one team-scoped — and confirm they update as issue state changes. Then take one genuinely blocked piece of work and model it fully with a blocking relation and sub-issues, and describe the view you'd use to monitor blocked work."
tags: [linear, project-management, intermediate, views, filters, labels, relations, sub-issues]
series: linear-product-issue-management
rung: 6
---

# Views, Filters, Labels, and Relations

> **Structure you can slice**: Linear's flexibility isn't in settings — it's in dynamic saved views over a clean model, powered by a disciplined label taxonomy and explicit relations.

**Tier:** Intermediate · **Lesson handle:** Design a label taxonomy for one team (name the dimensions and the values under each). Build two saved views from filters — one personal, one team-scoped — and confirm they update as issue state changes. Then take one genuinely blocked piece of work and model it fully with a blocking relation and sub-issues, and describe the view you'd use to monitor blocked work.

---

## Intuition

A well-run warehouse doesn't reorganize its shelves every time someone needs to find something. The shelves have a consistent labeling scheme, and people find things by *describing what they want* — "all the fragile items in aisle 3 due to ship today" — and the system pulls the matching set. Change what's fragile or what ships today, and the same query returns a different set automatically. The power isn't in moving boxes around; it's in a clean labeling scheme plus the ability to ask dynamic questions over it.

That's exactly Linear's answer to the apparent paradox from L01: how can an opinionated, low-configuration tool flex to fit many teams? The flexibility lives in **views** — dynamic saved filters — not in reconfiguring the tool. But dynamic queries are only as good as the labels they filter on, which is why a disciplined **label taxonomy** graduates here from "nice to have" to "load-bearing."

---

## What's Actually Happening

### Views are dynamic saved filters

A **view** is a saved set of filters over the same underlying issues. The critical property is that views are **dynamic**: an issue appears the moment it matches the filter and vanishes the moment it stops matching. A view like "my team's urgent, unstarted bugs" is therefore always live and self-maintaining — you never curate it by hand, and it reflects the current state every time you open it.

Standard views ship built-in: Backlog, Active, All, and the personal **My Issues** collection (issues assigned to you, created by you, and ones you're subscribed to). You can save any filter as a **custom view** and scope its visibility to just yourself, a team, or the whole workspace. Views can even be scoped down inside a single project as tabs, and every view has an overview sidebar (`Cmd/Ctrl-I`) summarizing the set and offering quick filters.

```json
{
  "name": "My urgent, unstarted",
  "scope": "personal",
  "filters": {
    "assignee": "me",
    "priority": 1,
    "stateCategory": "unstarted"
  }
}
```

*A saved view is just a stored filter — this is what "dynamic" cashes out to: it's re-evaluated every time you open it, not curated by hand.*

### Labels: the taxonomy views depend on

Good filtering depends entirely on clean inputs, which is why **labels** are load-bearing at this level. A useful taxonomy is a consistent, shared set of labels organized by *dimension* — for example a **type** dimension (bug / feature / chore), an **area** dimension (auth / billing / mobile), and maybe an **effort** or **risk** dimension. Consistency is the whole game: "all frontend bugs" is only a possible view if "frontend"/"bug" are applied the same way every time.

The failure mode is **label sprawl**: dozens of one-off tags nobody filters on, which is both noise and a sign the taxonomy was never designed. Fewer, well-chosen, consistently-applied labels beat a large ad-hoc pile. Design the dimensions deliberately, then apply them uniformly (Triage from L03 is where a lot of that application happens).

### Relations: modeling how work connects

**Relations** are typed links between issues that let you model reality:

- **Blocked / blocking** — a dependency: issue A can't proceed until issue B is done. This is the most operationally important relation because it's what lets you later *ask* "what's blocked and why."
- **Related** — a soft connection worth surfacing but not a hard dependency.
- **Duplicate** — marks one issue as a duplicate of another; merges attachments/customer requests into the canonical issue and cancels the duplicate (`MM`).

The key discipline: relations only help later if you capture them *now*. A blocker you didn't record can't show up in a "blocked work" view or be reasoned about by an agent.

```json
{
  "issue": "ENG-501",
  "blockedBy": ["ENG-498"],
  "relatedTo": ["ENG-512"],
  "labels": ["type:bug", "area:billing", "risk:high"]
}
```

*The blocking relation and the labels are what a "what's blocked and why" view actually filters on — nothing here is inferred.*

### Sub-issues: decomposition

**Sub-issues** break a large task into finishable child pieces — the mechanism that makes the "scope to a week" rule from L02 practical, and the sanctioned workaround for associating one logical effort with multiple projects (each sub-issue in a different project, from L05). A parent with clear sub-issues shows visible progress as children complete.

### Bulk actions and the command menu

Because the data model is clean and uniform, **bulk actions** are unusually powerful. Select many issues (`Cmd/Ctrl-A` selects all in a view), then relabel, reassign, restatus, or move them to a cycle or project in one motion. The **command menu** (`Cmd/Ctrl-K`) exposes every one of these actions contextually. This is the level where the earlier discipline pays off tangibly: the small, well-labeled, well-related issues you were taught to write are exactly what make views, bulk edits, and (at L10) agent reasoning actually work. Messy inputs make all three unreliable.

---

## The Workflow (Copy This)

Making a busy workspace legible:

**1. Design the label dimensions first.** Decide the 2–4 dimensions (type, area, …) and the allowed values under each. Write them down as the taxonomy.

**2. Apply labels consistently.** Enforce the taxonomy at Triage and creation time; resist inventing one-off labels.

**3. Build views for real questions.** For each recurring question ("what's mine and started?", "what's blocked?", "urgent bugs this cycle?"), save a view; scope personal vs. team appropriately.

**4. Capture relations as you go.** When something is blocked, record the blocking relation immediately — not later.

**5. Decompose big work into sub-issues.** Split anything too large to finish in a week so progress is visible.

**6. Use bulk actions for reorganizations.** Select-all + one action instead of editing issues one by one.

---

## Produce the Artifact

Design a taxonomy, build views, and model a blocker.

```
# Legibility Setup: [team]

## Label taxonomy
- Dimension "type": [bug, feature, chore, ...]
- Dimension "area": [auth, billing, mobile, ...]
- Dimension "[effort/risk/...]": [...]

## Two saved views
1. Personal view: "[name]" — filter: [assignee = me AND status category = Started]
   Confirmed dynamic? [changed an issue's state and watched it enter/leave: yes]
2. Team view: "[name]" — filter: [team = X AND priority = Urgent AND category = Unstarted]

## Modeled blocker
Issue [A] is blocked by [B] (relation captured). [A] decomposed into sub-issues:
[A.1], [A.2], [A.3].
View to monitor blocked work: filter [has blocking relation / label "blocked"] scoped
to [team], because ______
```

---

## Pitfalls

**Pitfall 1: Label sprawl.** Dozens of one-off tags make filtering unreliable and signal there was never a real taxonomy.

*Fix*: Define a small set of dimensions with fixed values; apply them consistently; prune the rest.

**Pitfall 2: Manually curating lists that should be views.** Hand-maintaining a "current work" list that goes stale the moment anything changes.

*Fix*: Express it as a filter and save it as a view — it updates itself.

**Pitfall 3: Not capturing blockers.** A dependency that lives only in someone's head can't be surfaced or reasoned about.

*Fix*: Record blocking relations the moment you hit a dependency.

**Pitfall 4: Giant issues instead of sub-issues.** Undecomposed work hides progress and can't be split across projects.

*Fix*: Break into sub-issues sized to finish within a cycle.

**Pitfall 5: Over-scoping view visibility.** Saving everything as a workspace view clutters everyone's sidebar.

*Fix*: Scope personal views to yourself; promote to team/workspace only what others genuinely share.

**Pitfall 6: Editing issues one at a time.** Reorganizing by opening each issue is slow and error-prone.

*Fix*: Use `Cmd/Ctrl-A` + a bulk action; let the command menu show you what's possible.

---

## Terms Used

**View**: A dynamic saved filter over issues; scoped to you, a team, or the workspace; updates automatically as issues match or stop matching.

**My Issues**: Built-in views of issues assigned to, created by, or subscribed to by you.

**Label**: An optional tag; the basis of a filterable taxonomy organized by dimension (type, area, …).

**Label taxonomy**: A deliberately designed, consistently applied set of label dimensions and values.

**Relation**: A typed link between issues — blocked/blocking, related, or duplicate.

**Sub-issue**: A child issue decomposing a larger task; also the workaround for multi-project association.

**Bulk action**: An operation (relabel, reassign, restatus, move) applied to many selected issues at once.

**Command menu**: The `Cmd/Ctrl-K` palette exposing every contextual action.

---

## Going Deeper

**To solidify this lesson:**
- Read Linear's docs on custom views, filters, and labels for the exact filter operators available.
- Practice building the five most common views for your team and note which questions each answers.

**What you're not ready for yet:**
- Initiatives/roadmaps (L07) — grouping projects, not just issues.
- Programmatic filtering via the API (L09) — the same filter logic, server-side.

**Bridge to L07:** You can now slice issues cleanly. Next you'll zoom out to the strategy layer: **initiatives** group projects under company goals, and **roadmaps** connect them to timelines — so a single feature carries meaning from company goal all the way down to a live issue in a cycle. The clean labels and relations you built here are what make that whole chain legible enough to report on, by humans and agents alike.
