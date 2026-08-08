# Staged Rollout: Canary, Percentages, and Blast-Radius Control

> **The same bad change can be a company-wide outage or a one-percent blip you caught**: the difference is whether you staged it.

**Tier:** Intermediate  ·  **Lesson handle:** A staged-rollout design for a real change — the stages, the dimension you're staging along and why, the exact metrics watched at each gate, the halt/rollback threshold, whether a feature flag makes "on" reversible, and one sentence on how it turns a full outage into a contained blip.

---

## Intuition

Coal miners used to carry canaries into the shaft with them. The bird's respiratory system is more sensitive to carbon monoxide and other toxic gases than a human's, so the canary would show distress — or die — before the concentration reached a level dangerous to the miners. The canary was not a sacrifice made out of cruelty. It was a deliberate early-warning instrument. It absorbed the danger first, on purpose, so that the miners behind it could retreat before catastrophe struck.

Staged rollout is the same idea applied to software. You send a small, representative slice of your system — internal employees, one percent of traffic, a single server, one geographic region — through the change first. That slice is the canary. If the change is bad, the canary catches it: error rates spike, latency climbs, conversion drops, somebody's session explodes. You see the signal in the small population before it has propagated to everyone. You halt, roll back the canary's exposure, and the rest of the flock never touches the poisoned air.

The key psychological shift is that you are no longer hoping the change is fine. You are designing a system in which a bad change *cannot* become a full-scale disaster without first announcing itself at a scale you can contain. That shift — from hope to design — is what separates intermediate engineers from beginners on this topic.

---

## What's actually happening

### What blast radius means in a rollout context

Blast radius (introduced in rung 2) is the population of users, systems, or data that a bad change can affect before you can stop it. In a naive rollout — code merged, feature enabled, deploy to all production instances simultaneously — the blast radius is 100% of your users from the moment the deploy completes. A single misconfigured response header, a broken authentication check, a query that times out under production load — any of these hits everyone at once.

Staged rollout is a mechanical way to keep blast radius small for as long as possible. At 1% exposure, a total failure burns one percent of your traffic. That is painful, but it is survivable. At 100% exposure without stages, the same failure burns everything.

The asymmetry matters: the cost of staging is a *slower rollout* — extra hours or days before everyone has the new behavior. The benefit is a ceiling on how bad it can get. That trade almost always favors staging for any change touching a meaningful portion of users.

### The canary: your deliberate first victim

A canary is the smallest slice you can put in harm's way while still getting a meaningful signal. The four most common shapes:

**Internal or dogfood users.** Employees, beta testers, internal accounts. They are tolerant of breakage, they can report it quickly, and they often represent a biased-but-real usage pattern. This is typically stage zero — the pre-production canary. The limitation is that internal usage often differs significantly from external usage patterns: employees don't purchase like customers, they don't hit the same edge cases, and their traffic volume is too small to surface latency regressions that only appear under real load.

**A small percentage of production traffic.** One percent, or even a fraction of a percent, of real external requests get the new behavior. The rest see the old behavior. This is a production canary in the truest sense: real users, real load, real data. A bug that only surfaces at scale, under real usage, will appear here. The limitation is that even one percent of users experiencing a broken checkout flow is real harm — so your monitoring must be sharp enough to catch the signal fast, and your halt threshold must be low enough that you stop before accumulating too many affected users.

**A single host or instance.** In a fleet of servers, you deploy to one host and leave the rest on the old version. Traffic is load-balanced across the fleet; some fraction of requests hit the canary host. This is a natural staging shape for infrastructure changes — kernel upgrades, dependency bumps, runtime version changes — where the risk is per-host behavior.

**One region or one cell.** For globally distributed systems, you deploy to one geographic region or one isolated cell (a partition of the system that serves a subset of tenants) before expanding to others. This is especially powerful when a change's risk is localized — a timezone handling bug, a regional data-residency concern, a new infrastructure component only available in one cloud region.

You choose the canary shape based on where the risk lives. More on dimension selection below.

### Ramping: the gate-and-expand loop

A staged rollout is not a binary "canary or full." It is a ladder: a canary stage is simply the first rung. A well-designed rollout looks something like this:

**Stage 0 — Internal/dogfood.** Duration: hours to a day. Signal: does it crash? Do obvious flows work? Does monitoring show anything unusual at all?

**Stage 1 — 1% of production traffic.** Duration: the "bake time" for this change — long enough that slow-burn issues surface. For a change with a daily or weekly usage cycle, that might mean 24–48 hours, not just 15 minutes. Signal: error rate, latency p50/p99, downstream dependency error rate, conversion-adjacent metrics.

**Stage 2 — 10%.** Duration: another bake period. At ten percent you have enough statistical volume that even relatively rare bugs become visible. Signal: same metrics, now with more data.

**Stage 3 — 50%.** The majority of users still have the old behavior. This is your last chance to catch things that only manifest at significant load.

**Stage 4 — 100%.** Full rollout. Monitoring continues; the rollback window does not close immediately.

The exact percentages are not sacred. Some teams do 1/5/20/50/100. Some do 1/10/100. What matters is that each stage is a *gate* with defined health checks, not just a waypoint on a timer.

### What "health at the gate" means

This is where most staging implementations fall apart. Defining that you will pause at each stage is easy. Defining *when it is safe to advance* is hard, and teams often skip it.

A gate should be defined in terms of observable signals, not elapsed time. The question is: "What would have to be true for us to feel confident this stage looks like the old baseline?" Typical signals:

**Error rate.** The percentage of requests returning 5xx responses (or application-level error codes). A change that introduces a bug will usually show up here. The question is not whether the error rate is zero — it never is — but whether it has increased from the pre-rollout baseline. Define a threshold: "If the error rate in the canary cohort exceeds X times the baseline, halt."

**Latency.** p50 (median) and p99 (tail) latency for key endpoints. A change that introduces a slow query, a synchronous external call, or a tight loop will show up in p99 before users complain at scale. A regression in p99 that is invisible at 1% becomes catastrophic at 100% because tail latency compounds under load.

**Business/conversion metrics.** Error rate and latency tell you about system health. Conversion metrics — checkout completion rate, signup completion rate, core engagement events — tell you about user-facing health. A change can have a perfectly normal error rate and still be silently breaking something that matters: a form that now fails validation on legitimate inputs, a pricing calculation that rounds incorrectly, a redirect that sends users to a dead page. These bugs are invisible to infrastructure monitoring and only visible in business metrics. Watch them.

**Downstream dependency health.** If your change increases call volume to a downstream service, that service's error rate is a signal for your rollout, not just theirs.

The bake time at each gate must be long enough for the metrics to be statistically meaningful and for slow-burn patterns to emerge. A change with a weekly usage cycle (say, a billing feature) may need to sit at each stage for several days before advancing. A change affecting a real-time feed may show problems within minutes. Calibrate bake time to the usage cadence of the affected behavior.

```mermaid
flowchart TD
    A["Stage live<br/>(e.g., 1% of traffic)"] --> B{"Bake time elapsed?"}
    B -->|No| C["Keep watching metrics"]
    C --> B
    B -->|Yes| D{"Metrics within<br/>halt threshold?"}
    D -->|Yes| E["Advance to next stage"]
    D -->|No| F["Halt: diagnose the signal"]
    F --> G{"Causal or coincidental?"}
    G -->|Causal| H["Roll back<br/>(flag off / redeploy)"]
    G -->|Coincidental| I["Reset bake timer,<br/>resume watching"]
```

*Advancing on a health gate instead of a clock is what makes a canary a safety instrument rather than just a slower rollout.*

### Feature flags: decoupling deploy from enable

A feature flag is a runtime switch — typically a configuration value — that controls whether a piece of behavior is active. The critical insight is that it decouples two operations that are often conflated:

**Deploy**: getting code onto production servers. This is a relatively slow, mechanical operation. Reverting it requires a redeploy.

**Enable**: activating the new behavior for users. With a feature flag, this is a configuration change — usually a database write or a config service update — that takes effect immediately, without a redeploy.

Flags make the "on" moment small, observable, and instantly reversible. If you deploy code behind a flag and then flip the flag on for 1% of users, you can flip it off again in seconds. There is no deploy pipeline to wait for, no service restart required. The fast path back (rung 5's rollback-first thinking applied to behavior) is a flag toggle.

Flags also let you ship dark: the code is in production, fully deployed, but the flag is off for everyone. You can verify that the code doesn't crash in production, that it doesn't affect performance in its dormant state, and that your monitoring is wired up correctly — all before a single user sees the new behavior. This is especially valuable for large changes where you want to separate "is the code safe to have in production" from "is the feature ready for users."

The combination of percentage-based flag targeting and staged rollout percentages is powerful: you can set your flag system to show the new behavior to 1% of users, watch the metrics, then dial it up to 5%, 10%, 50%, 100% — each step reversible instantly by lowering the percentage back.

Concretely, the flag itself is a small record your rollout dials up and down, and the code checks it on the hot path rather than branching on a deploy:

```json
{
  "flag": "new_checkout_flow",
  "enabled": true,
  "rollout_percentage": 10,
  "dimension": "user_id_hash",
  "owner": "checkout-team",
  "sunset_date": "2026-09-01"
}
```

```typescript
if (flags.isEnabled("new_checkout_flow", { userId: user.id })) {
  return renderNewCheckout(user);
}
return renderLegacyCheckout(user);
```

**Flag debt** is the dark side. Flags that never reach 100% and get forgotten accumulate in your codebase as permanent conditionals. The code has two paths, both being tested and maintained indefinitely, with no clear owner and no clear cleanup plan. Flags should have a designated owner and a sunset date: either reach full rollout and remove the flag, or acknowledge you're using it as a permanent kill switch and document it as such.

### Choosing the rollout dimension

The dimension is the property you use to decide which users or requests see the new behavior. The right dimension depends on where the risk of your specific change lives.

**By user cohort or user percentage.** The most general-purpose dimension. Your flag system hashes the user ID to a stable bucket; users in the first 1% of buckets see the new behavior. This works for most product changes. The risk with user-percentage staging is that your 1% may not be representative — if your user base is segmented in ways that matter (enterprise vs. consumer, free vs. paid, new vs. veteran), a random 1% may or may not include users who exercise the risky path.

**By geography or region.** Stage by the user's geographic region (country, continent, cloud region). This is the natural dimension when a change's risk is localized to geography: localization bugs, regional compliance changes, infrastructure changes only deployed to one cloud region so far. The limitation is that geography may not align with your risk: if your most valuable users are globally distributed, you may not want your riskiest stage to be the one containing your largest market.

**By traffic percentage.** Route a percentage of incoming requests (not users) to the new behavior. This is useful for stateless API changes where user identity doesn't matter — every request is independent. The limitation is that the same user may experience both behaviors on successive requests, which can cause confusion for stateful flows.

**By tenant or cell.** In multi-tenant systems, stage by which tenant (customer organization) sees the new behavior. This contains blast radius within a single tenant's experience and is the natural fit for changes that affect tenant-level configuration, data, or permissions. In cell-based architectures (where the system is partitioned into independent shards), staging by cell provides blast-radius containment that is architecturally enforced, not just logically enforced.

The discipline is: before you pick a dimension, ask "which users or requests are most likely to trigger the bug in this change, and which users can least afford to be harmed?" Put the low-risk, high-tolerance cohort in the canary; reserve the high-risk, low-tolerance cohort for later stages when you have confidence.

### Blue/green and ring deployments: the same idea, different shapes

Blue/green deployment is a related pattern: you maintain two identical production environments (blue and green), and you shift traffic from the current-active (say, blue) to the new-version (green) all at once — but you keep blue running and ready to receive traffic again instantly. The "rollout" is a single traffic switch, and the "rollback" is switching back. This is extremely fast to roll back but does not give you incremental blast-radius reduction: the moment you switch, 100% of traffic is on the new version. Blue/green is less about blast-radius staging and more about deployment atomicity and fast rollback.

Ring deployments are the explicit multi-stage version: users are assigned to rings (ring 0 = internal, ring 1 = early adopters, ring 2 = general availability, etc.), and a change propagates from inner rings outward. This is the named version of the canary-then-ramp pattern described above. The rings are pre-defined groups rather than arbitrary percentages.

Both are expressions of the same underlying principle: shrink the blast radius of exposure, give yourself observation time, and preserve the ability to stop before reaching full exposure. They trade off speed of full rollout against containment of failure.

### The failure modes that masquerade as safety

This is the most important section of this lesson. Staged rollout is a process that *looks* safe and *feels* safe but can be completely hollow if the mechanics are wrong.

**A canary nobody watches is a slower full rollout.** If you route 1% of traffic to the new version but have no dashboards open, no alerts configured, and nobody designated to look at the metrics during the bake time — you have not staged your rollout. You have just slowed it down. The change will advance to 10%, then 50%, then 100%, at each stage with no health check performed. When the bug manifests at 100%, you'll realize the signal was there at 1% and nobody caught it. A canary is an instrument. An instrument you don't look at is not a safety measure.

**A rollout advancing on a fixed timer is automation pretending to be caution.** "Advance to the next stage after 30 minutes" is not gate-and-expand. It is just a slow deployment. The timer provides the feeling of deliberateness without the substance. Real health-gating advances when metrics look good, halts when they don't, and is explicitly evaluated by a human or by an automated check with a defined threshold — not by a clock reaching a number.

**Too-short bake time.** Even if you do look at metrics, a 15-minute window at each stage is not enough to catch a bug that only surfaces in nightly batch jobs, in weekly billing cycles, or in the interactions that happen when a user session spans multiple days. Calibrate bake time to the usage cadence of the feature, not to the impatience of the team.

**Staging along the wrong dimension.** If your change affects checkout behavior and your canary is internal employees who never purchase anything, the canary will never trigger. The bug will arrive at full exposure with no warning. The choice of dimension is not a formality — it determines whether the canary population actually exercises the risky code paths.

**Auto-rollback that isn't wired in.** Some CI/CD systems can automatically roll back if a health check fails. This is valuable. But "we have auto-rollback" is only meaningful if the halting signal is actually connected to it. If auto-rollback triggers on "service is completely down" but not on "error rate increased 5x," then it will not activate for the subtle bugs that staged rollout is designed to catch.

---

## The workflow (copy this)

Use this sequence when preparing and executing any staged rollout.

**Step 1: Define the change and its risk surface.**
Before you design the stages, write one paragraph describing what the change does and what could go wrong. "This change modifies the checkout price calculation logic. The risk is that an edge case in discount application could cause incorrect prices to be shown or incorrect amounts to be charged." This forces you to think about where the bug would live before you design the observation window.

**Step 2: Choose your rollout dimension.**
Given the risk surface, pick the dimension that best contains this specific change's risk. Ask: which users or requests are most likely to trigger the bug? Which users can least tolerate being affected? Which dimension lets the canary exercise the risky code paths while minimizing harm? Write down your reasoning — "staging by user percentage because the bug would affect any user who completes a checkout, and employee accounts don't purchase."

**Step 3: Decide whether a feature flag is appropriate.**
If the change represents a discrete behavior switch — new UI, new algorithm, new API response format — a feature flag lets you deploy dark first and then control the enable moment precisely. If the change is a server-side bug fix or a transparent refactor with no user-visible behavior difference, a flag may add complexity without meaningful benefit.

**Step 4: Define the stages and their bake times.**
Concrete example: Stage 0 (internal, 24h), Stage 1 (1% production, 48h), Stage 2 (10% production, 24h), Stage 3 (50% production, 24h), Stage 4 (100%). Bake times should reflect the usage cadence of the affected feature.

**Step 5: Define the health metrics and halt thresholds for each gate.**
For each stage, write down: which metrics you will watch, what the current baseline is for each, and what threshold triggers a halt. Example: "Error rate on /checkout/complete: baseline 0.3%, halt threshold 0.6% (2x baseline). Checkout completion rate: baseline 78%, halt threshold 74% (absolute 4 point drop)."

**Step 6: Assign an owner for each stage.**
Who is watching the metrics when the stage goes live? Who has the authority and the tools to halt the rollout? This should be a named person, not "the team."

**Step 7: Deploy to stage 0.**
Deploy the code behind a feature flag (if using one), enable for internal users, watch for crashes and obvious failures. Duration: the defined bake time.

**Step 8: At each gate, explicitly evaluate health before advancing.**
Look at the defined metrics. Compare to baseline. If everything is within threshold, advance. If anything breaches threshold, halt. Do not advance on elapsed time alone.

**Step 9: At halt, diagnose before rolling back or advancing.**
A breach of threshold is a signal, not necessarily a confirmed bug. Investigate: is the signal causal (the new behavior is causing it) or coincidental (an unrelated incident happened to occur during the bake window)? If causal, roll back. If coincidental, document the finding, reset the bake timer, and continue once the incident is resolved.

**Step 10: Complete the rollout or complete the rollback, then clean up.**
If you reach 100%: remove the feature flag when appropriate (set a calendar reminder), archive the rollout design document, and note any metrics anomalies that occurred. If you rolled back: file a ticket for the bug, document what the signal was and at which stage you caught it — this is your evidence that the staging worked.

---

## Produce the artifact

Produce this design document before starting any staged rollout. It should fit on one page.

```
STAGED ROLLOUT DESIGN
=====================

Change: [One sentence describing what this change does]
Date: [Target start date]
Owner: [Named person]

Risk surface:
  [One paragraph: what could go wrong and for whom]

Rollout dimension: [user %, geography, tenant, host, etc.]
Reason: [One sentence explaining why this dimension best contains this change's risk]

Feature flag: [Yes / No / Already deployed dark]
Flag name: [if applicable]
Flag cleanup date: [if applicable]

STAGES
------
Stage 0 — Internal/dogfood
  Audience: [internal employees, beta group, etc.]
  Bake time: [e.g., 24 hours]
  Metrics watched:
    - [Metric 1]: baseline [X], halt if [threshold]
    - [Metric 2]: baseline [X], halt if [threshold]
  Owner during this stage: [name]

Stage 1 — 1% production
  Audience: [1% of [dimension]]
  Bake time: [e.g., 48 hours]
  Metrics watched:
    - [Metric 1]: baseline [X], halt if [threshold]
    - [Metric 2]: baseline [X], halt if [threshold]
    - [Business metric]: baseline [X], halt if [threshold]
  Owner during this stage: [name]

Stage 2 — 10% production
  [same structure]

Stage 3 — 50% production
  [same structure]

Stage 4 — 100%
  Post-rollout monitoring window: [e.g., 72 hours]
  Flag removal target: [date]

HALT/ROLLBACK PROCEDURE
------------------------
If any metric breaches threshold:
  1. [How to immediately halt advance — e.g., lower flag percentage to 0%]
  2. [How to diagnose — e.g., check error logs, compare cohort vs. control]
  3. [How to roll back if causal — e.g., disable flag entirely]
  4. [Who to notify]

BLAST-RADIUS SUMMARY
---------------------
If this change fails at Stage 1 and we halt:
  [One sentence: e.g., "Less than 1% of users experience the bug before we catch it;
   the other 99% never see the broken behavior."]
```

Fill out every field before the rollout begins. A rollout design document with blank metric fields is the sign of a canary nobody intends to watch.

---

## Pitfalls

**Pitfall 1: Canary with no watched metrics**
The tell: the rollout plan says "1% for 24 hours" but there is no dashboard link, no alert, and no named person assigned to monitor the stage. The canary runs unobserved.
Fix: Before advancing from any stage, require an explicit health check sign-off from a named owner who has looked at the defined metrics against baseline. If no baseline was recorded before the rollout, record it now from the control population (users still on the old behavior).

**Pitfall 2: Advancing on a schedule instead of on health**
The tell: the CI/CD pipeline automatically promotes to the next stage after a fixed elapsed time with no health check step — just a timer. Or: the person running the rollout advances because "it's been 30 minutes and nothing has caught fire."
Fix: The advancement decision is a health check, not a time check. Write the metrics comparison into the process explicitly. Elapsed time can be a *minimum* bake period, but it is not a gate condition.

**Pitfall 3: Bake time too short for the usage cycle**
The tell: you advance from 1% to 10% after 20 minutes because the error rate looks flat. But the change affected a nightly report that hasn't run yet, or a weekly billing calculation, or a flow that users only hit on Mondays.
Fix: Map the change to the usage cycle of the affected feature. Features used continuously can have shorter bake times. Features with daily or weekly cycles need bake times that span those cycles — usually at least 24–48 hours minimum per stage.

**Pitfall 4: Feature flag left half-rolled-out (flag debt)**
The tell: the flag was set to 50% six months ago and nobody remembers why, the ticket is closed, the code has two paths, and new engineers don't know which one is "real."
Fix: Every flag gets an owner and a planned outcome at creation time: either "reach 100% and delete the flag by [date]" or "this is a permanent kill switch, documented as such." Set a calendar reminder. Make flag cleanup a first-class ticket, not an afterthought.

**Pitfall 5: Staging along a dimension that doesn't exercise the risk**
The tell: your canary is internal employees, but the bug only surfaces in a flow that requires purchasing something, which employees never do. Your Stage 1 at 1% passes cleanly, your Stage 2 at 10% passes, and the bug arrives at 50% when it was actually present from the start.
Fix: When choosing the dimension, explicitly ask whether the canary population will exercise the risky code paths at all. If not, either choose a different dimension or supplement with synthetic testing that exercises the risky flow against the canary population before advancing.

**Pitfall 6: No defined halt threshold, so nobody knows when to stop**
The tell: during the bake window, someone notices the error rate is "a little higher than normal." Is that a halt condition? Nobody knows. Discussion ensues. Time passes. The rollout advances because there was no explicit threshold and therefore no clear trigger to stop.
Fix: Before the rollout begins, write down the specific numbers: "error rate baseline is 0.3%; halt if it reaches 0.6%." A quantified threshold converts a judgment call under pressure into a documented decision. When the threshold is breached, the halt is automatic — not a consensus decision.

---

## Terms used

- **Blast radius**: The population of users, systems, or data that a failure can affect before it can be stopped. Staged rollout mechanically limits blast radius by keeping exposure small until health is confirmed.

- **Canary**: The smallest deliberately exposed slice of a staged rollout — internal users, 1% of traffic, one host, one region — that absorbs risk before the rest of the population is exposed.

- **Staged rollout**: A deployment practice in which a change is exposed to progressively larger slices of the production population, with health checks at each gate, so that a bad change is caught at small scale rather than reaching full exposure.

- **Percentage / phased rollout**: A specific shaped staged rollout where the progression is defined in terms of the fraction of traffic or users seeing the new behavior (e.g., 1% → 10% → 50% → 100%).

- **Dimension (rollout dimension)**: The property used to divide the population into the cohort seeing the new behavior versus the cohort seeing the old behavior. Common dimensions: user percentage, geography, tenant/cell, host.

- **Feature flag**: A runtime configuration switch that activates or deactivates a piece of behavior without a code deploy. Decouples deploying code (slow, hard to reverse) from enabling behavior (fast, instantly reversible).

- **Kill switch**: A feature flag used specifically to disable behavior rapidly in an emergency, typically kept permanently rather than removed after full rollout.

- **Reversibility**: The ease with which a change can be undone. Feature flags make behavior changes highly reversible; deployed code changes are moderately reversible; data changes are often poorly reversible.

- **Blue/green deployment**: A deployment pattern that maintains two identical production environments and switches traffic atomically between them, enabling fast rollback but not incremental blast-radius staging.

- **Ring deployment**: A named multi-stage rollout pattern in which users are pre-assigned to rings (inner rings receive changes first) and a change propagates from inner rings outward.

- **Bake time**: The minimum observation period at each stage of a rollout before advancing. Should be calibrated to the usage cycle of the affected feature, not to team impatience.

- **Gate (health gate)**: The decision point between rollout stages where metrics are evaluated against thresholds and a named owner decides to advance or halt.

- **Halt threshold**: The specific, pre-defined metric value at which a rollout must stop. Makes the halt decision a documented rule rather than a judgment call made under pressure.

- **Flag debt**: The accumulation of feature flags that have not been cleaned up — either removed after full rollout or formally designated as permanent kill switches — leaving the codebase with unnecessary branching.

- **Theater (safety theater)**: The appearance of a safety practice without its substance — e.g., running a canary stage but not watching any metrics, or calling a timer-based promotion a "health gate."

- **Two-way door**: A decision or action that can be reversed cheaply. Feature flag toggles are two-way doors. Staged rollout keeps the action in two-way-door territory for as long as possible.

- **Rollback**: Reverting to the previous behavior or state. For staged rollouts with feature flags, rollback is typically a flag toggle. For deployed code without flags, rollback requires a redeploy.

---

## Going deeper

**Read:**
- The concept of "blast radius" and the wide-and-irreversible corner from rung 2 — staged rollout is the primary tool for keeping live at the "narrow and reversible" end of the spectrum during a deployment.
- Rung 5's treatment of rollback-first thinking: the mental model there is about securing the way back before taking the risk. Staged rollout is what that looks like in practice for deployments.

**Practice:**
- Take a real change you're working on — or a recent change you shipped — and fill out the staged-rollout design artifact above. Even if you've already shipped it, doing the exercise retroactively reveals which metrics you should have been watching and whether your bake times were appropriate.
- Look at your team's last three incidents. For each, ask: "At what stage of a staged rollout would this have been caught?" This is concrete practice in connecting incident patterns to rollout stage design.
- Find a feature flag in your codebase that has no owner and no cleanup plan. Identify when it was created, what percentage it's at, and whether the code path it guards is still needed. Propose cleanup or formal designation as a kill switch.

**Bridge to rung 7:**
Staged rollout assumes one comfortable thing: that you can reverse the change by flipping a flag or redeploying old code. But what happens when the change you're staging involves a database schema modification? A column added, a column removed, an index changed, a data type altered? The new code and the old code need to be compatible with the schema at the same time — during the window when some servers are on the new version and some are on the old version. You can't just flip a flag. The schema exists independently of the code, and it doesn't roll back when you redeploy. Rung 7 is about exactly this: how to change live schemas and move large volumes of data safely, in backward-compatible steps, so that your staged rollout of the code doesn't require a coordinated hard cutover of the database. It's the place where staged rollout meets its hardest edge case.
