# L09 — Action Items That Actually Land

> **A postmortem with brilliant insight and an empty action-item list is an expensive way to feel virtuous**: converting findings into durable fixes requires four properties, a durability ladder, and someone who checks back weeks later to see if the fix actually worked.

**Tier:** Expert  ·  **Lesson handle:** Three findings rewritten as proper action items (specific change, named owner, priority, where tracked), one placed on the durability ladder with an argument for or against pushing it higher, and one sentence confirming the loop closed.

---

## Intuition

Imagine a doctor who listens carefully, asks all the right questions, runs every test, and then delivers a diagnosis that is textbook correct — and writes nothing down. No prescription. No referral. Just a knowing nod and a handshake.

You would not call that good medicine.

That is exactly what most engineering postmortems produce. The timeline is meticulous. The contributing factors section reads like a graduate thesis. The blameless framing is impeccable. And then, at the bottom of the document, there are eight action items that read like this:

- *Improve monitoring for the payments service.*
- *Better documentation for the deployment process.*
- *Consider adding a circuit breaker.*

Nobody owns them. Nobody scheduled them. They live in a Google Doc that the team will not open again until the next incident, at which point someone will note, with weary recognition, that this is the same incident they had six months ago.

The prescription analogy is precise for another reason. A prescription you will not fill is not just useless — it is slightly worse than nothing. It gives the doctor a false sense of having helped. It gives the patient a false sense of having been treated. It consumes the interaction that might have produced an actual fix.

In the same way, a postmortem loaded with vague, ownerless, unscheduled action items is not neutral. It consumes the team's postmortem energy and goodwill. It produces a document that feels complete. It trains everyone in the room to expect nothing to change — which is the most corrosive outcome of all. The next time a real fix is available, the team's instinct will be to not bother writing it down, because nothing ever gets done anyway.

This lesson is about breaking that cycle. Not by working harder or caring more, but by understanding the four structural properties that make an action item actually ship, the durability ladder that tells you how strong a fix needs to be, and the closing discipline that distinguishes an organization that learns from one that merely documents.

---

## What's actually happening

### The four properties of an action item that ships

Every action item that survives long enough to actually improve a system has four properties. Any one missing and the item quietly dies.

**1. Specific: a concrete change, not a direction of travel**

"Improve monitoring" is a direction. "Add an alert on `payments.checkout.latency_p99 > 2000ms` sustained for three minutes, tied to a runbook at `/runbooks/payments-checkout-slow.md`" is an action item.

The difference is not pedantry. A specific item can be reviewed in a pull request. A specific item can be verified as done. A specific item can be rejected if it turns out to be the wrong fix — and that rejection produces learning. A vague item cannot be done, cannot be verified, and cannot be rejected. It can only be ignored.

Vagueness usually enters action items for one of two reasons. The first is that nobody in the postmortem room actually knew what the specific fix should be, which is honest and fine — the action item should then be "by [date], [owner] will investigate and propose a concrete change for [the gap]." That is specific. The second is that people are writing action items quickly at the end of a long review and the specificity feels like someone else's job. It is not. It belongs in the room, in the document, while the context is fresh.

**2. Named owner: a person, not a team**

"The platform team will add a circuit breaker" ensures nobody does anything. Teams do not do things. People do things. When a team owns an item, every member of the team assumes, at a level slightly below conscious thought, that someone else will pick it up.

The named owner is not the person who will do all the work. Large action items have sub-tasks. The named owner is the person who is accountable for the item reaching done — who will push it into the queue, answer questions about it, notice if it stalls, and confirm when it's complete. One human. Named in the document. Present in the room, ideally, so they can accept or push back on the commitment.

The pushback is important. If the named owner looks at an action item and says "I cannot get to that before the next quarter," that is information. Either the priority gets negotiated up, the scope gets reduced to something that fits the current quarter, or the team consciously accepts the recurrence risk during that window. All of those are better than a document recording a commitment nobody believes.

**3. Prioritized against recurrence risk**

Not all findings carry equal weight. An issue that appears once in three years during a highly unusual traffic pattern merits a note in the postmortem. An issue that has now caused three incidents in twelve months demands immediate attention, possibly immediate design work. Treating them with the same urgency misallocates the team's finite capacity.

Priority should be calibrated against two factors: recurrence likelihood (how often will this bite us again?) and potential impact (how bad is it when it does?). A finding with high recurrence likelihood and high impact — say, a deployment process with no canary stage that has caused two outages — belongs near the top of the priority stack, competing directly with product features for engineering time. A finding with low recurrence and low impact can be a low-priority ticket, done when bandwidth allows.

The honest version of this calibration requires someone willing to say, out loud, that some findings are low priority. That is not giving up. That is resource allocation. An organization that treats every postmortem finding as urgent will rapidly discover that nothing is urgent, because urgency requires scarcity.

**4. Tracked in the same system as normal work**

This is the most structurally important property and the most commonly violated.

An action item that lives only in the postmortem document is not tracked work. It is an archive entry. The team's sprint planning, backlog grooming, and quarterly planning do not know it exists. It will never be scheduled. It will never be prioritized against other work. It will never be completed.

The fix is simple in principle and requires discipline in practice: every action item that comes out of a postmortem gets created as a ticket — in whatever system the team uses to track work — before the postmortem review meeting ends, or within twenty-four hours at the latest. The postmortem document links to the ticket. The ticket links back to the postmortem. That ticket is then subject to the same planning and scheduling processes as everything else the team does.

This sounds obvious. Teams resist it because it requires admitting that postmortem fixes compete with feature work for finite engineering time — which is true, and uncomfortable, and the only honest way to make progress. An action item that does not compete for the team's time in the planning system will never get the team's time. Physics.

### The blunt rule

No owner plus no due date equals a wish, not a fix.

Write it on the wall. Say it at the end of every postmortem review. A finding without both is noted, not actioned. The team that produces findings without owners and dates has discovered a gap in their system and is choosing to leave it open. That is a legitimate choice. It should be made consciously, not by omission.

### The durability ladder

Once you have an action item with all four properties, there is a second question: how strong does this fix need to be?

Not all fixes are equal in durability. Some fixes require a human to do something every time. Some build in a reminder. Some add an automated check. Some change the system so the bad thing becomes structurally impossible. These form a ladder, and where you place a fix on that ladder should be proportional to how often the failure class recurs.

**Rung 1 — One-off manual remediation**

You fixed the current incident. The bad config got corrected. The stale lock got cleared. The misrouted traffic got redirected. You did the thing this one time, and the system is healthy again.

This is not a fix to the failure class. It is a fix to this instance. The conditions that allowed the bad config to exist, the stale lock to accumulate, the traffic to misroute — those are all still present. Next week, next quarter, the same path will be available and some future responder will fix it again.

One-off remediation is necessary — you have to stop the bleeding — but it does not belong on the postmortem's action-item list as if it were a fix. It belongs in the timeline as a mitigation. The action item is what comes after.

**Rung 2 — Process change**

You write a runbook. You update the deployment checklist. You add a step to the onboarding doc. You schedule a recurring reminder to review the configuration.

This is better. A process encodes the lesson. A new engineer following the process benefits from what the team learned. The runbook author does not have to be in the room for the next incident.

But process changes erode. People get busy and skip steps. The runbook goes stale as the system changes. The onboarding doc sits unread. The recurring reminder gets dismissed. Process changes require ongoing human vigilance to remain effective, and human vigilance is reliably finite.

A process change is appropriate for findings with low recurrence risk. It is insufficient for anything your system does frequently or anything that has now happened more than once.

**Rung 3 — Automated guardrail**

A lint rule that rejects the bad config. A CI check that fails the build if the problematic condition is present. A deployment pipeline gate that runs the canary before promoting. A monitoring alert that fires before users feel the impact.

Guardrails do not rely on human vigilance. They enforce the lesson every time, whether or not the person deploying was on-call the night of the incident and absorbed the postmortem. They are cheaper to maintain than process over time because they do not depend on anyone remembering.

The tradeoff is that guardrails require upfront investment. Someone has to write the check, wire it into the pipeline, and maintain it as the system evolves. For a finding that recurs every few months and costs hours of incident response each time, that investment almost always pays back. For a finding that has appeared once in two years of operation, it may be overkill.

**Rung 4 — Design change that makes the failure class impossible**

The ceiling of the ladder. Rather than checking for the bad config, you change the system so the bad config cannot be represented. Rather than alerting when the lock gets stale, you redesign the locking mechanism so staleness is not a concept. Rather than adding a deployment gate to prevent traffic from hitting unhealthy nodes, you build a service mesh that routes around them automatically.

Design changes are expensive. They require architectural thought, migration work, testing, and often coordination across teams. But they are also permanent. Once the failure class is impossible by design, no future responder, no future new hire, no future moment of distraction can reintroduce it. The lesson does not have to be re-learned.

The worked example here is instructive. Suppose your postmortem finds that an operator manually entered a database connection string in a format that the application accepted but processed incorrectly — misrouting writes to the wrong shard. The instance fix is: correct the connection string. The process fix is: add a validation step to the runbook for database config changes. The guardrail fix is: add a startup-time check that validates connection string format and refuses to start with an invalid value. The design fix is: remove the ability for operators to enter raw connection strings at all, replacing it with a configuration UI that accepts only valid values for each field, assembled into a connection string internally.

At every rung, the failure class shrinks. At the design rung, it disappears. The question is whether the cost of climbing the ladder is proportionate to the recurrence risk.

```mermaid
flowchart TD
    R1["Rung 1: One-off manual remediation<br/>(fixed this occurrence)"] --> R2
    R2["Rung 2: Process change<br/>(runbook, checklist)"] --> R3
    R3["Rung 3: Automated guardrail<br/>(lint rule, CI check, gate)"] --> R4
    R4["Rung 4: Design change<br/>(failure class made unrepresentable)"]
```
*Push a fix up the ladder in proportion to recurrence risk — a once-in-years fluke merits Rung 1 or 2; a failure class that recurs three times demands Rung 4.*

### Push up the ladder in proportion to recurrence risk

This is the core calibration principle, and it is worth saying plainly.

A failure class that has appeared once, in unusual circumstances, during a traffic pattern the system has not seen before and may not see again — a note in the postmortem, a process fix at most. Expending significant engineering effort on a one-in-three-years event has a poor expected return.

A failure class that has appeared twice in the same calendar year — a guardrail is warranted. The process fix failed, or was never strong enough to begin with. The recurrence tells you the lesson is not being retained through human vigilance.

A failure class that has appeared three or more times, or that appears regularly enough to have its own informal name among the on-call rotation — this is a design problem. The system is structured in a way that makes this failure easy to reach. No amount of vigilance will hold indefinitely against a system that is designed to fail in a particular way. Redesign is not over-engineering; it is proportionate.

The formula is not precise, and it should not be. Engineering judgment matters here. But the directional principle is firm: every recurrence of a known failure class is a data point that the current level of fix is insufficient. The right response to a third occurrence is not another runbook update.

### Fixing this incident versus fixing the class

Here is a subtle distinction that expert responders internalize and junior responders miss.

The incident you just had is an instance. The failure class is the general category: deployments without canary stages that expose all users to a broken version; stale read replicas serving queries that require fresh data; configuration changes with no validation step before they affect production.

Fixing the instance is the immediate work: restore service, remove the bad config, clear the lock. Fixing the class is the postmortem work: design or build the thing that makes this category of incident less likely or less severe going forward.

These require different thinking. Fixing the instance requires a technician. Fixing the class requires a systems thinker. When a team only ever fixes instances, the same class of incident keeps appearing on their retrospective list month after month, and the team develops a fatalistic sense that incidents are just something that happens to them, not something they can influence.

The class is where the leverage lives. One design change that eliminates a failure class is worth more than ten clean incident responses to that class. If postmortems reliably produce only instance fixes, the learning system is stalled.

When writing action items, ask explicitly: is this action fixing the instance, or is it fixing the class? Instance fixes belong in the incident timeline. Class fixes are the action items.

### The over-correction trap

Guilt is a terrible prioritization heuristic.

A long, painful incident produces a lot of guilt. That guilt wants to express itself as thoroughness, which produces a postmortem with thirty action items. Every contributing factor, every near-miss, every "we got lucky here" produces its own item. The review meeting ends with everyone feeling that justice has been done.

Thirty action items is functionally zero action items. The team has finite capacity. Thirty items against that capacity means nothing will be prioritized, nothing will be scheduled, and the entire list will sit untouched until the document is opened again for the next incident.

Five action items, selected through honest prioritization and resourced through real scheduling conversations, will produce more improvement than thirty items in a document nobody reads. The discipline of limiting the list — of saying "this item is low-priority given recurrence risk, we are consciously deferring it" — is a form of quality, not laziness.

The owner of this discipline in a mature postmortem process is usually the incident commander or the team lead. Someone has to be willing to say: we are not writing down thirty items, we are writing down the five that will actually be done. The rest get noted in the findings and consciously deprioritized.

### Closing the loop

The postmortem meeting ends. The action items are in the tracking system, with owners and due dates. Everyone goes back to work.

Six weeks later, someone should check.

Not casually, not as part of a conversation, but as a scheduled step: someone with responsibility for the incident program looks at the action items from the postmortem, confirms that the ones due have been completed, and asks the one question that most teams never ask: did this fix actually work?

"Actually work" has a specific meaning. It does not mean the PR merged. It means the failure class did not recur. Or, if it did recur, that it was less severe, or was caught faster, or caused less user harm. The test of a fix is not its existence. The test is whether incidents trend better over time.

This is genuinely hard to measure for individual items. A guardrail that prevents a class of deployment failure is working when deployments stop failing that way — which is, by definition, an absence of events. You are checking for something that did not happen. The way to build confidence is to track the failure class over time: how many incidents of this type in the six months before the fix, how many in the six months after? Not a controlled experiment, but a signal.

If the fix worked: close the loop explicitly. Note in the postmortem document that the action item was completed and appears to have reduced the failure class. This is not just tidiness — it builds the team's confidence that postmortems lead to real change, which is the foundation of psychological safety around the whole process.

If the fix did not work: open a new finding. The failure class recurred despite the fix, which means the fix was at the wrong level of the durability ladder, or addressed the wrong contributing factor, or was not fully implemented. A recurrence after a nominally completed fix is one of the most informative events in an incident program. It should not be buried in shame; it should be studied.

---

## The workflow (copy this)

**Step 1 — Triage findings by recurrence risk**

At the end of the postmortem review, list all findings. For each, estimate recurrence likelihood (low / medium / high) and potential impact (low / medium / high). Any finding with low likelihood and low impact is a note; move on. Any finding with medium or high on either dimension becomes a candidate action item.

**Step 2 — Write action items with all four properties**

For each candidate finding, write an action item that specifies:
- The concrete change (not a direction, a specific artifact or behavior)
- The named owner (one person)
- The priority relative to current work (high / medium / low, and what it bumps)
- Where it will be tracked (ticket number or system, before the meeting ends)

If you cannot name an owner in the room, create an action item for someone to identify the right owner by a specific date. That meta-item still has an owner and a due date.

**Step 3 — Place each item on the durability ladder**

Ask: given the recurrence risk, is the proposed fix at the right rung? A finding with high recurrence risk and a process-change fix is almost certainly under-resourced. A finding with low recurrence risk and a proposed design change may be over-resourced. For each mismatch, argue it explicitly in the postmortem document: "We are fixing this at the guardrail level rather than redesign because the recurrence risk is medium and the redesign cost is high."

**Step 4 — Bound the list**

If you have more than about seven action items, prioritize. Deprioritized items do not disappear — they remain in the findings section as acknowledged risks. But the active action-item list should be short enough that the team can track all of it without a spreadsheet.

**Step 5 — Create tracking tickets before the meeting ends**

For each active action item, create a ticket in the team's work-tracking system. The postmortem links to each ticket. The ticket links back to the postmortem. The ticket owner accepts the item before the meeting closes, or the item goes back to negotiation.

**Step 6 — Schedule the verification check**

Before the meeting ends, decide: who will verify these items, and when? Put it on a calendar. The default is four to six weeks out, which gives enough time for items to be completed without so much time that context evaporates. The verifier is not necessarily the incident commander — it can be the team's engineering manager, an SRE anchor, or whoever owns the team's reliability metrics.

**Step 7 — Verify and close the loop**

At the scheduled verification, for each completed item: confirm it was done, assess whether it reduced the failure class (even qualitatively), and note the result in the postmortem document. For incomplete items, escalate or reprioritize. For items that completed but did not reduce the failure class, open a new investigation.

---

## Produce the artifact

The following templates cover the two things the lesson's handle requires: the action-item form and the durability-ladder argument.

```markdown
## Action Items

<!-- Use this block for every finding that rises above "note and accept." -->

| # | Finding (brief) | Specific Change | Owner | Priority | Tracked At | Due |
|---|-----------------|-----------------|-------|----------|------------|-----|
| 1 | [one-line summary of the gap] | [exact artifact: alert name/threshold, lint rule, design change, etc.] | [First Last] | [P1/P2/P3] | [ticket URL] | [YYYY-MM-DD] |
| 2 | | | | | | |
| 3 | | | | | | |

<!-- 
P1 = address before next deploy / within the week
P2 = current sprint / within two weeks  
P3 = this quarter, scheduled not admired

Any finding not on this table is consciously deprioritized; see Findings for rationale.
-->

---

## Durability-Ladder Assessment

**Action item chosen for assessment:** [item number from table above]

**Current proposed fix level:** [one of: one-off remediation / process change / automated guardrail / design change]

**Recurrence history for this failure class:**
- [Date]: [brief description of prior occurrence, or "first occurrence"]
- [Date]: ...

**Argument for this ladder level:**
> [2–4 sentences. Why is this the right level given recurrence risk? If the class has recurred, why isn't the fix at least one rung higher? If proposing a design change for a first occurrence, why is the investment warranted?]

**What a higher-rung fix would look like:**
> [One sentence describing the next rung up, so future teams can act on it if recurrence continues.]

---

## Verification Checkpoint

**Scheduled for:** [YYYY-MM-DD]  
**Verifier:** [First Last]

| # | Item | Status | Did it reduce the failure class? | Notes |
|---|------|--------|----------------------------------|-------|
| 1 | | ☐ Done / ☐ In progress / ☐ Stalled | ☐ Yes / ☐ No / ☐ Too early to tell | |
| 2 | | | | |
| 3 | | | | |

<!-- 
If "No" in column 4: open a follow-on finding. The fix was at the wrong rung or addressed the wrong factor.
If "Stalled": escalate to engineering manager or reprioritize explicitly — don't let it sit.
-->
```

**Worked example — three findings rewritten as proper action items:**

*Before (from the postmortem document):*
- Improve alerting on the payments service.
- Better process for config changes.
- Consider circuit breakers for downstream dependencies.

*After (written as proper action items):*

| # | Finding | Specific Change | Owner | Priority | Tracked At | Due |
|---|---------|-----------------|-------|----------|------------|-----|
| 1 | p99 latency spike went undetected for 14 minutes | Add alert: `payments.checkout.latency_p99 > 2000ms` for 3+ minutes; link to `/runbooks/payments-checkout-slow.md` | Priya Sharma | P1 | INFRA-4421 | 2024-02-09 |
| 2 | Config change deployed to production without validation step | Add required reviewer in the `#config-changes` checklist; config PRs require sign-off from a second engineer before merge | Marcus Chen | P2 | PLAT-889 | 2024-02-16 |
| 3 | Payments service had no fallback when auth dependency timed out | Instrument the auth client call with a 500ms timeout and a cached-credential fallback; validate in staging with chaos injection | Lena Kovač | P2 | PAY-1103 | 2024-02-23 |

*Durability-ladder argument for item 2 (config validation):*

Current proposed fix level: **process change** (required reviewer in checklist).

Recurrence history: this is the second incident in eight months caused by an unreviewed config change reaching production.

Argument: a process change is a starting point, but two occurrences within a year suggests the process will erode. The medium-term fix should be a guardrail: a CI check that flags config changes and blocks merge without an approval from the `config-owners` CODEOWNERS group. The process change ships now because it can be done this week; the guardrail is a follow-on action item at P2 for the same owner within the quarter. If a third incident occurs before the guardrail ships, escalate to P1.

What a higher-rung fix would look like: a deployment pipeline stage that validates all config values against a schema and rejects deployments with invalid or unreviewed config files, making the reviewer's judgment machine-verifiable rather than social.

*Verification sentence:*

On 2024-03-15, Marcus confirmed PLAT-889 merged; no config-related incidents have occurred in the four weeks since, and the `#config-changes` channel shows two PRs caught by the new review requirement before reaching production.

---

## Pitfalls

**Pitfall 1: The ownerless item**

The tell: the action item says "the team will" or "we should" or names a team rather than a person.

Fix: Before the postmortem meeting closes, point at every item that does not have a first and last name. Ask explicitly: who is taking this? If nobody volunteers, either the item is not actually a priority (deprioritize it consciously) or it needs to be raised to the engineering manager who can assign it. Do not let the meeting end with an unowned item on the active list.

**Pitfall 2: The vague directive**

The tell: the item contains "improve," "enhance," "better," "consider," or "look into" without a specific artifact described afterward.

Fix: Ask "what would done look like?" for every item before it goes in the document. If the answer is "we'll know it when we see it," the item is not ready to be an action item. It should be rewritten as "by [date], [owner] will propose a specific implementation for [the gap] for team review." That is still specific and ownable.

**Pitfall 3: Items that live only in the doc**

The tell: action items are listed in the postmortem document with no corresponding tickets in the work-tracking system.

Fix: Create tickets in the tracking system before or immediately after the postmortem review meeting. The postmortem document is an artifact of learning. The tracking system is where work gets scheduled. An item that exists only in the postmortem document will never be scheduled, which means it will never be done. The two-minute investment in creating a ticket is the difference between a wish and a work item.

**Pitfall 4: The thirty-item dump**

The tell: the action-item list has more items than the team can reasonably complete before the next quarter's planning cycle, often produced by guilt or thoroughness theater in the postmortem review.

Fix: After writing the initial list, force a prioritization pass. Every item goes into one of three buckets: active (will be scheduled and done), deferred (acknowledged risk, will not be done now, explicitly noted), or no-action (single occurrence, low recurrence risk, not worth the investment). Deprioritizing is not giving up — it is resource allocation. Five items done is better than thirty items on a list nobody looks at.

**Pitfall 5: Fixing the instance, not the class**

The tell: the action items all describe restoring the specific thing that broke, not changing the conditions that allowed it to break.

Fix: After writing each item, ask: "If this action item is completed, can the same failure class recur by a different path?" If yes, the item fixes an instance, not the class. Add a second item that addresses the class — the structural condition — even if it requires more work or a higher rung on the durability ladder.

**Pitfall 6: Never closing the loop**

The tell: postmortem documents have a completed section and an action-item section, but no verification record; the team cannot say whether the fixes worked.

Fix: Schedule the verification checkpoint before the postmortem meeting ends. Assign a verifier. Put it in a calendar. When the checkpoint arrives, update the document with the status of each item and a one-line assessment of whether the failure class has trended better. If items are incomplete, escalate — do not simply note and move on. The verification step is what separates an organization that learns from one that documents.

---

## Terms used

- **Action item** — a specific, named-owner, prioritized, tracked change produced by a postmortem to reduce recurrence; without an owner and due date it is merely a wish.

- **Failure class** — the general category of incident, as opposed to the single occurrence; fixing the class is where the real leverage lives. A specific database connection-string error is an instance; "config changes that reach production without validation" is the class.

- **Durability ladder** — the ranking of fix strength from one-off manual remediation, to process change, to automated guardrail, to a design change that makes the failure class impossible. A fix should be placed on the rung proportional to recurrence risk.

- **Guardrail** — an automated check or constraint that prevents a bad action without relying on human vigilance; examples include CI lint rules, deployment pipeline gates, startup-time validation, and alerting thresholds.

- **Closing the loop** — verifying weeks later that action items were actually completed and actually reduce recurrence, and watching whether incidents trend better over time.

- **Postmortem** — the document and review that analyze an incident after resolution to extract durable learning; the source of action items.

- **Contributing factor** — one of several conditions that combined to cause an incident, recorded as a distinct thread rather than collapsed into a single root cause; each contributing factor is a candidate finding.

- **Root-cause analysis** — the slower work of determining why an incident happened; in a blameless postmortem, this is broadened to contributing factors rather than a single root cause, and points at system conditions rather than individual errors.

- **Recurrence risk** — the likelihood that the same failure class will appear again, used to calibrate both priority and position on the durability ladder.

- **Mitigation** — any action that reduces or stops user-visible harm now, whether or not the underlying cause is understood; distinct from an action item, which addresses the class going forward.

- **Blameless** — the postmortem stance that treats failure as a property of the system rather than the fault of a person, asking what conditions let a reasonable action cause harm; required for honest action items because blame short-circuits system-level analysis.

- **Incident program** — the coherent assembly of detection, triage, severity, mitigation culture, incident command, comms, blameless postmortems, and action items into one learning system with measurable outputs.

- **Psychological safety** — the condition, visibly protected by leadership, in which people can surface problems and tell the truth without fear of punishment; without it, action items will systematically avoid the hardest structural problems.

- **Learning phase** — the post-incident work of studying what happened so the incident class recurs less; action items are its primary output.

---

## Going deeper

**Read:**
- John Allspaw's writing on blameless postmortems and the "etsy culture of learning" describes the organizational conditions that make action items survivable — particularly why blameless framing must extend to the action-item process itself.
- The SRE Workbook chapters on postmortem culture discuss the organizational friction around postmortem action items competing with feature work, and practical mechanisms for tracking them.
- The concept of "error budgets" in site reliability engineering is the accounting system that gives action items a formal claim on engineering time, by quantifying the cost of reliability failures against product velocity.

**Practice:**
- Take a postmortem from your own organization's history — ideally one that produced action items nobody completed — and rewrite every action item using the four-property form. For each, argue where it belongs on the durability ladder given the recurrence history you know.
- In your next postmortem review, use the template from this lesson. Before the meeting ends, confirm that every active action item has a ticket number. Notice the friction — that friction is the gap between your current practice and a working learning system.
- Six weeks after any postmortem with action items, run the verification step even if it is not yet part of your team's process. Just check: done, not done, and did it help? Report back to the team. The act of reporting creates accountability for future action items without requiring any policy change.

**Bridge to Rung 10:**
A single well-run postmortem with excellent action items is progress. An organization that reliably converts incidents into learning — across dozens of postmortems, across teams with different incentives, through the pressure of product velocity — that is a program. Rung 10 is about composing the entire discipline: setting thresholds for what triggers a postmortem, training incident commanders so the IC role is not heroism-dependent, building the psychological safety that makes "blameless" a real property rather than a policy claim, and closing the loop at scale so action items compound into measurable reliability improvement. The action items from this lesson are the atoms. The program is the chemistry.
