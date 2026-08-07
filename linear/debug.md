---
title: "Linear — Product & Issue Management: Debugging at Staff Level"
tags: [linear, project-management, issue-tracking, debugging, automation, webhooks, data-model, study-guide]
---

# Linear: Debugging at Staff Level

> When the operation stops telling you the truth — automations that silently stopped firing, a roadmap that says "on track" while nothing ships, an agent narrating confusion as fact — this is how a staff engineer localizes the fault and stabilizes before root-causing.

"Debugging" in Linear is rarely a stack trace. It's diagnosing when the *system you run on top of Linear* — the data model, the automations, the cadence, the agent layer — has drifted away from reality, so that the instruments now lie to you. The characteristic failure of a Linear operation is not a crash; it's a slow, quiet divergence between what the tool *says* is happening and what's *actually* happening, until one day a stakeholder asks a question and every dashboard gives a confident wrong answer. This playbook is about catching that divergence fast, cutting the search space, and knowing when to stop investigating and stabilize. It assumes you know the [concepts](./concepts.md) and the [instrument panel](./tools.md).

---

## How this layer fails

The failure modes here are specific to an opinionated, model-driven, automation-heavy tracker. Learn to recognize each by its signature:

- **Data-model drift.** The slow one. Label sprawl (forty one-off tags where five would do), estimates missing or fictional, issues orphaned from any cycle or project, projects not connected to any initiative, Started issues that stopped moving weeks ago. Nothing breaks; the model just stops corresponding to reality, and every view built on it silently returns confidently-wrong slices. This is the root cause under most other symptoms.
- **Silent automation death.** The GitHub/GitLab integration stops advancing issue status, a webhook stops arriving, a triage rule stops routing. Because these are supposed to be invisible, their *absence* is invisible too. Work quietly reverts to being managed by hand and nobody notices until status is wildly stale.
- **Cadence dysfunction.** Cycles that always roll over the same volume (chronic over-commitment mis-read as a people problem), status batched into the last day (a burn-down that's flat then cliff-edges), estimates sandbagged or uniform so the completion graph is smooth and meaningless. The rhythm exists on paper but has stopped producing honest signal.
- **The "on-track" lie.** A project update says on-track while the estimate-weighted progress graph forecasts a date past target — usually because scope crept in silently (issues added without anyone deciding to slip) or because health is being set by optimism instead of by the graph. The most dangerous failure because it's *reassuring*.
- **Local-first sync surprises.** Linear's active DB lives in the browser and syncs in the background. Almost always this is invisible and fast — but a stale tab, a flaky connection, or two people editing the same field can produce a "why did my change revert / why do we see different states" moment that looks like a data bug and is really a sync-timing artifact.
- **Programmatic-surface surprises.** Scripts hitting the API get bitten by the quiet rules: an issue created without a `stateId` lands in Backlog (or Triage, if enabled) and someone reads that as a bug; a burst of post-create edits floods the activity log because they fell outside the ~3-minute creation window; a fetch-everything-then-filter job trips rate limits and half-completes.
- **Agent/MCP amplification.** An agent connected over MCP produces a confident summary that's subtly wrong — not because the agent is broken, but because it faithfully summarized a fragmented model. Or an over-broad token lets an automation mutate more than intended. The agent didn't fail; it *magnified* a data-model failure you already had.

---

## The triage sequence — the first 15 minutes

When something looks wrong, resist the urge to open the failing issue and stare. Work outside-in, cheapest-and-broadest first, because the fault is usually upstream of the symptom.

1. **First: is this a *reality* problem or a *representation* problem?** Ask "is the work actually wrong, or is only Linear's picture of it wrong?" A stuck issue that's genuinely blocked is a different investigation than a done-but-still-shows-Started issue (a representation/automation fault). This fork decides everything downstream — don't debug the automation if the work itself is stuck, and don't chase the team if the work shipped and only the tracker lied. It's the fastest, highest-leverage cut you make.
2. **Second: check whether an automation silently died.** If the picture is stale, the prime suspect is a broken loop, not a hundred humans forgetting to update status simultaneously. Look at whether integration-driven state transitions and webhooks are still happening *at all* — a whole class of issues going stale in the same way at the same time screams "the thing that used to move them stopped," not "everyone got lazy." Correlated staleness is an automation signature.
3. **Third: inspect the data model where the symptom lives.** Now go narrow. Are the affected issues properly labeled, estimated, assigned, in a cycle, in a project connected to an initiative? Most "the dashboard is wrong" reports resolve here: the view was correct and the *data feeding it* was drifted. You're checking whether the model still corresponds to reality in this slice.

The order is reality-then-automation-then-data because it moves from the cut that reframes the whole problem (is the work or the picture broken), to the cheap systemic check (did a loop die), to the narrow expensive one (is the data drifted) — and each step, if it hits, saves you from the more expensive next one.

---

## Localizing the fault — cutting the search space

The core question in every Linear investigation is *how do I halve the set of things this could be?* Your bisection tool is the same one that runs the whole product: **the view.**

- **Bisect by build a "should-not-exist" view.** Encode the invariant you think is violated as a filter — Done-but-no-linked-PR, urgent-and-unassigned, In-this-cycle-with-no-estimate — and read the *count*. Zero means your hypothesis is wrong; move on. Non-zero, and you've isolated the exact set to inspect, and its size tells you whether you're chasing one anomaly or a systemic breakage. This is the fastest cut in the whole toolkit: turn "something's wrong somewhere" into "these 14 issues, specifically."
- **Bisect representation vs. reality by picking one issue and grounding it.** Take a single suspect issue and check its *real* state (is the PR actually merged? is the work actually blocked?) against Linear's state. One grounded example tells you which side of the reality/representation fork you're on, and generalizes: if this issue's automation didn't fire, the others in its cohort probably didn't either.
- **Bisect automation by cohort.** If issues are going stale, split them by *what should have moved them*: issues that depend on the git integration vs. issues that depend on a triage rule vs. issues moved by hand. If exactly one cohort is stale and the others are fine, you've localized to that one integration without touching the others.
- **Bisect timing for programmatic/sync issues by the clock.** For "my change reverted" or "the script did something weird," reach for the activity log and *when* things happened. Sync artifacts and the 3-minute-creation-window behavior both reveal themselves as timing patterns — two edits within seconds, or a cluster of changes right at creation — that are invisible if you only look at final state.
- **Bisect scope creep by diffing the project over time.** When a forecast slipped, the question is "did we get slower or did the project get bigger?" Look at whether issue count / total estimate in the project grew. Growing scope with steady velocity is a *decision* problem, not an execution one — and that reframes who you talk to.

---

## The hard bugs

The nightmares of this domain — the ones that eat days if you approach them naively:

- **The zombie automation (silent, correlated staleness).** An integration or webhook stopped firing and everything downstream quietly reverted to manual, so status rots uniformly. It's a nightmare because *nothing errors* — success and "the thing never ran" look identical from the issue's point of view. Corner it by watching for the *pattern*: a cohort going stale in lockstep is an automation death, never a coincidence of human forgetfulness. Confirm by grounding one issue (was the PR actually merged while Linear still says In Review?), then check the automation's own delivery/activity signals rather than the issues.
- **The confident-wrong dashboard (drift heisenbug).** A view or an agent summary is subtly wrong and you can't reproduce *why* because the view logic is correct — the fault is in data that keeps changing under you as people file more sloppy issues. It behaves like a heisenberg bug: every time you look, the specific offending issues are different. Corner it by attacking the *invariant* instead of the instance: build the should-not-exist view, watch whether it stays empty over time, and treat any recurring non-emptiness as a filing-discipline fix (labels, required fields at triage), not a one-off cleanup. You're fixing the source of drift, not the symptom.
- **The scope-creep slip (the on-track lie).** The project reads on-track for weeks, then "suddenly" misses — but it was never sudden; scope grew a little at a time and the health signal followed vibes instead of the graph. It's a nightmare because it's *reassuring right up until it isn't*. Corner it by making the estimate-weighted forecast, not human optimism, set the health status, and by diffing project scope over time so silent additions are visible as additions. The bug is social (nobody *decided* to slip) but the evidence is in the graph.
- **The sync phantom (local-first heisenbug).** "My change reverted" or "we see different states" — a genuine one-off caused by background sync timing or a conflicting concurrent edit, impossible to reproduce because it depended on the exact interleaving. It's a nightmare because you'll burn hours hunting a data-corruption bug that isn't there. Corner it by first *ruling it in or out cheaply*: reload to force a fresh sync, check the activity log for two near-simultaneous edits, and only escalate as a real bug if a clean reload still shows the wrong state. Most of the time the log shows the interleaving and the mystery evaporates.
- **The agent that summarized confusion.** An MCP-connected agent gives a fluent, wrong answer and everyone assumes the agent is broken. The trap is debugging the *agent* when the fault is the *model* it read. Corner it by asking the same question of the raw data yourself: if *you* can't cleanly answer "what's blocking the launch" from the issues, relations, and ownership, the agent had no chance either. The fix is upstream — encode the missing relations and ownership — not in the prompt.

---

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"The team got lazy about updating status."** Almost always a dead automation, not a discipline problem. Humans don't collectively stop updating in a correlated pattern; integrations do. Check the loop before you blame the people.
- **"The estimates are wrong, that's why the forecast is off."** Sometimes. But just as often the estimates are fine and *scope silently grew* — the forecast moved because the project got bigger, not because the work got slower. Diff the scope before you re-estimate everything.
- **"The agent/MCP integration is buggy."** Usually the agent is faithfully reflecting a fragmented data model. A confident-wrong summary points at your ownership/label/relation hygiene far more often than at the model or the server.
- **"There's a data-corruption bug — my change disappeared."** Usually a local-first sync artifact or a concurrent edit, not corruption. A forced reload plus a glance at the activity log resolves the overwhelming majority of these before they deserve a bug report.
- **"The API is returning the wrong default state."** The API did exactly what it's documented to do — no `stateId` means Backlog, or Triage if the team enabled it. The bug is in the script's assumption, not the API.
- **"Triage is overflowing because we get too many requests."** Often it's not volume — it's an unassigned or broken triage responsibility, so nobody owns the goalie role and a manageable inflow simply never gets cleared. Check ownership before you blame demand.

---

## When to stop debugging

Root-causing is a luxury the situation sometimes doesn't afford. A staff engineer knows when to stop investigating and stabilize — and crucially, how to stabilize *without destroying the evidence* they'll need to root-cause later.

**Mitigate-first when the operation is actively misleading decisions.** If a broken dashboard or a false "on-track" is about to drive a real decision — a launch commitment, a staffing call, a customer promise — you stop investigating the *why* and correct the *picture* first. Manually set the honest project health, post a plain-language update stating "this instrument is currently unreliable, here's the real status," and only then go find the cause. A wrong number that people are acting on is more urgent than the reason it's wrong.

**Rollback-first on a bad bulk action or migration.** Bulk actions and API migrations aren't cleanly transactional. If a bulk relabel or a script did the wrong thing to a large set, your first move is containment — stop the script, quarantine the affected set with a view, and reverse what's cleanly reversible — before you diagnose how it happened. Speed of containment beats completeness of understanding when the blast radius is still growing.

**Stabilize a dead automation by going manual, loudly.** If an integration died mid-cycle, don't let work silently rot while you debug the webhook. Announce that status is being managed by hand for now, update the critical issues manually, *then* fix the loop. The interim manual state is the mitigation; the fix is the follow-up.

**How you preserve evidence while stabilizing:** don't delete, don't hard-overwrite, don't clear the drifted state before you've captured it. Snapshot the offending set into a saved view (it freezes *which* issues were affected even as you fix them), screenshot or export the misleading graph before you correct the health status, and note the timestamp window from the activity log before edits pile on top of it. The goal is to make the operation trustworthy again *now* while keeping enough of the wreckage that you can still write the honest post-mortem later. Stabilize the present, but never at the cost of being unable to explain the past.

The judgment line: you keep root-causing while the cost of being wrong is bounded and the instruments are still honest. You switch to mitigate-or-rollback the moment either a real decision is riding on a lying instrument, or the blast radius of the fault is still expanding. Understanding is the goal; a stable, honest operation is the constraint — and the constraint wins.

---

## See also

- [Tools](./tools.md) — the instrument panel these failures show up on.
- [Concepts ladder](./concepts.md) — the model whose drift is the root cause under most of these bugs.
- [L03: teams, workflows, and triage](./lessons/L03-teams-workflows-and-triage.md) — triage ownership and the goalie role.
- [L08: integrations, intake, and automation](./lessons/L08-integrations-intake-and-automation.md) — the automations that fail silently.
- [L10: agents, MCP, and agent-driven product operations](./lessons/L10-agents-mcp-and-agent-driven-product-operations.md) — why a fragmented model makes agents lie.
