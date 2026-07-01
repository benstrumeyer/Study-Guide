# Premortems, Change Windows, and the Two-Person Rule

> Adding human process to the deadly quadrant — imagine the failure, pick a safe time, require a second pair of eyes.

**Tier:** Advanced · **Lesson handle:** A premortem doc for a real high-radius change, with a chosen change window and a named second reviewer

---

## Intuition

Picture the Friday afternoon when somebody rotates a CRM OAuth token without telling anyone, without a backup, at 4:57 PM. By 5:30 the incentives webhook is dead. By 6:00 the field coordinator has thirty panelists who just completed a survey and can't receive their payment link. By Monday morning you have an inbox full of support tickets from real people — verified, consented, paid members of the GEG panel — asking where their money is. The field crew is blocked from launching the next wave because the broken token is also the credential the survey tool uses to write back completion status.

No amount of idempotent scripting or canary rollouts would have saved you from this one. The script was fine. The rollback procedure was fine, technically. What failed was human judgment: the wrong person, working alone, at the worst possible moment, on an operation that was both wide (touches every active panelist's reward flow) and irreversible (the old token is gone the moment the new one is issued).

The controls in this lesson are not code. They are rituals — cheap cognitive tools you run *before* you touch anything. A premortem forces you to imagine the catastrophe while the cost of imagining is still zero. A change window schedules the catastrophe, if it comes, to arrive when people are awake and the blast radius is lowest. The two-person rule ensures that at least one other human has read the exact command and said "yes, I understand what this does." Together they form a lightweight governance layer that sits on top of your technical controls and catches the failure modes that no script can see.

The honest caveat up front: these rituals are friction. Real friction, not theoretical friction. They add time. They require coordination. That is the point. You are purchasing time — time to detect, time to respond, time to roll back — by spending a smaller amount of time before the change. Reserve them for the deadly quadrant: operations that are both wide in blast radius *and* irreversible or near-irreversible. A typo fix in a README does not need a premortem. A bulk export of participant PII to a new vendor does.

---

## What's actually happening

### The premortem

A premortem is a structured imagination exercise borrowed from psychology and project management, made famous in engineering circles by Gary Klein's research on decision-making under uncertainty. The mechanics are deliberately simple: before the change runs, you sit down — alone or with your second reviewer — and you write a short document that begins with the sentence *"It is two weeks after we ran this change, and something went catastrophically wrong. What happened?"*

You then write everything down. Not what you think *might* go wrong in a vague, hand-wavy sense. You write specific failure narratives. "The webhook secret was rotated but the new secret was never propagated to the incentives platform, so every reward trigger for the next 48 hours silently 404'd and no one noticed because the dashboard only alerts on 5xx, not 4xx." You write that sentence. You name the platform. You name the error code. You name why the alert didn't fire.

This technique is powerful because it bypasses a cognitive bias called *planning fallacy* — our tendency to be unrealistically optimistic about our own plans when we are in execution mode. Asking "what could go wrong?" when you are enthusiastic about a plan produces thin answers. Asking "it already went wrong, explain how" unlocks the back of your brain that knows where the masquerade doors are, where the alerts have gaps, where the backup procedure was written by someone who left the team.

In the context of Interpret's glue stack, a premortem surfaces things like: "We assumed the AI-generated sync job has idempotency guards, but we never verified that — if we trigger it twice during the rollout we could double-insert consent records." Or: "We don't have a tested restore path for the CRM contact table — our snapshot is three days old and we'd lose 72 hours of panel updates." These are not abstract risks. They are specific things you can *fix* before you run the change, at a cost of maybe an hour. The alternative is discovering them during an incident at 11 PM.

### Change windows

A change window is a pre-agreed time slot during which high-risk operations are allowed to run. The selection criteria are two-sided: minimize blast radius and maximize response capacity.

Minimizing blast radius means choosing a time when the systems you are touching have the fewest active users. For a research panel like the GEG, that means understanding when participants are typically in the field completing surveys, when reward emails are typically being triggered, when field coordinators are actively monitoring dashboards. A token rotation at 2 AM on a Tuesday, when no field waves are live and no surveys are closing, is a fundamentally different risk than the same operation at 5 PM Friday when a wave is open, coordinators are watching completions tick up, and the on-call engineer has just started their weekend.

Maximizing response capacity means choosing a time when the people who can diagnose and fix a problem are awake, reachable, and not distracted. This sounds obvious. It is violated constantly. The worst time to run a high-risk change is Friday afternoon, not because your engineering is worse on Friday, but because your *recovery* is worse. The people who know the system are mentally checked out. The vendor's support queue will not be answered until Monday. The field coordinator who could tell you whether the payment links are broken is already offline.

A good change window is specific: "Tuesday at 10 AM Eastern, after the Monday field wave closes but before the Wednesday outreach batch starts, with both the lead engineer and the field ops coordinator confirmed available for the following two hours." It is also protected: if the prep work is not complete or the rollback is not verified before the window opens, you do not run the change. You reschedule.

### The two-person rule

The two-person rule has its origins in nuclear weapons safety, where the physical presence of two independent operators was required before a launch could proceed. The principle translates directly to high-stakes software operations: any action that is both *wide* (affects many records, many integrations, many participants) and *irreversible* (cannot be cleanly undone in minutes) requires a second human being to review the exact command, script, or configuration change before it executes.

"Review" here is not rubber-stamping. The second reviewer must be able to answer three questions without asking the author: What does this do? What is the largest thing that could go wrong? What is the rollback procedure? If they cannot answer those three questions from what they are looking at, the change is not ready to run.

In a glue stack where much of the automation is AI-generated — Lovable scaffolds, Claude-written webhook handlers, Cursor-authored sync jobs — the two-person rule is especially valuable because it catches the assumption the AI made that is technically valid but operationally wrong. The AI does not know that your panelist ID column is not the same as the participant UUID in the incentives platform. A second human reviewer who has worked with both systems does.

The cost is real: you need to find a second person, give them enough context to review meaningfully, and wait for them. For a change that runs once a quarter and touches the core of your panel data, that cost is trivially justified. For a daily low-risk config update, it is not. The rule applies to the deadly quadrant only, and keeping it there is what gives it credibility.

---

## The workflow (copy this)

**Step 1 — Classify the change before anything else.**
Ask two questions: (a) If this goes wrong, how many panelists, records, or integrations are affected? (b) If this goes wrong, can I undo it in under 15 minutes with a tested procedure? If the answer to (a) is "a lot" and the answer to (b) is "not really," you are in the deadly quadrant. All three controls apply.

**Step 2 — Write the premortem first, before scheduling anything.**
Open a doc. Write "It is two weeks after we ran [change name], and it went catastrophically wrong." Then write at least five specific failure narratives. For each one, identify: the trigger, the downstream effect, the detection gap (why didn't the alert fire?), and whether your current rollback procedure would have saved you. Mark any narrative where the answer to the last question is "no" — those are your action items.

**Step 3 — Fix what the premortem exposed.**
This is the payoff. The premortem is not a document you file; it is a checklist of things to harden before you proceed. Take the action items, fix them, and update the premortem to reflect the mitigations.

**Step 4 — Choose the change window.**
Check the field calendar. Identify when the next field wave opens and closes. Pick a slot that is at least 24 hours after the most recent wave close and at least 48 hours before the next wave opens. Confirm that both the lead engineer and the field ops coordinator are available for two hours following the window start. Write the window into the premortem doc.

**Step 5 — Name the second reviewer and brief them.**
The second reviewer is not optional and not interchangeable. They must be someone who understands both the technical operation and the operational context — what the data means, who it affects, what "broken" looks like in the real world. Share the premortem doc with them at least 24 hours before the change window. Ask them to be able to answer the three questions: What does this do? What could go wrong? What is the rollback?

**Step 6 — Run the change window.**
At the agreed time, with both people present (or reachable in real time), the second reviewer reads the exact command or script one final time and verbally or in writing says "confirmed." The author executes. Both people monitor the post-change signals for the agreed watch period before declaring success.

**Step 7 — Document the outcome in the premortem doc.**
Whether it went smoothly or something unexpected happened, write a two-paragraph outcome note. If something unexpected happened, add it to the failure narratives for the next similar change. The premortem becomes a living record of what the system actually does versus what you thought it did.

---

## Produce the artifact

Choose one real or realistic high-radius change in the glue stack you manage or will manage. Good candidates: rotating a CRM OAuth token, migrating panelist records to a new schema, changing the webhook secret on a payment/incentives integration, re-syncing a consent table from a cold backup.

Produce a premortem document containing:

1. **Change name and one-line description** — what it does and why.
2. **Blast radius estimate** — how many panelists, records, and integrations are in scope if this goes wrong.
3. **Reversibility assessment** — what the rollback procedure is, and whether it has been tested.
4. **At least five failure narratives** — specific, named, written in past-tense catastrophe form. For each one: trigger, downstream effect, detection gap, rollback answer.
5. **Action items** — what you hardened as a result of writing the narratives.
6. **Change window** — the specific date, time, and duration, with the reasoning (field calendar reference, responder availability).
7. **Named second reviewer** — who they are, why they are the right second pair of eyes for this specific change, and confirmation that they have been briefed.

This document is the handle. It should be legible to a non-technical operations leader and should make her confident that you have imagined the failure before it happened.

---

## Pitfalls

**Treating the premortem as a checkbox.** A premortem written in five minutes by someone who already knows they are going to run the change regardless is not a premortem — it is cover. The value comes from the uncomfortable narratives, the ones where your rollback procedure fails or the alert doesn't fire. If your premortem has no action items, you did not write it honestly.

**Choosing a change window based on convenience, not risk.** "Friday at 4 PM works for everyone's schedule" is not a change window. A change window is chosen based on field activity and responder availability, not meeting calendars. Convenience and risk often point in opposite directions. When they do, risk wins.

**Naming a rubber-stamp second reviewer.** The two-person rule is defeated if the second reviewer is someone who will say "looks good" without actually reading the command. The right second reviewer sometimes slows you down by asking hard questions. That is the feature, not the bug.

**Applying these controls to every change.** This is the opposite failure. If you run a premortem on a CSS color change, the tool loses credibility and people stop taking it seriously for the changes that genuinely need it. Reserve the full triad — premortem, change window, two-person rule — for the deadly quadrant. For medium-risk changes, a lightweight version (one paragraph of failure narrative, a non-peak time slot) is appropriate. For low-risk changes, standard code review and a watchful eye are enough.

**Skipping the outcome note.** The premortem doc's most valuable long-term contribution is the outcome section. If you close the doc after the change runs, you lose the institutional memory of what actually happened versus what you predicted. Over time, a library of outcome notes is an honest map of where your system surprises you.

---

## Terms used

**Premortem** — A structured pre-change exercise in which you assume the change has already failed catastrophically and write down how, in order to surface risks and gaps while the cost of fixing them is still low.

**Change window** — A pre-agreed, calendar-blocked time slot during which a high-risk operation is allowed to execute, chosen to minimize blast radius and maximize response capacity.

**Two-person rule** — A control requiring that any operation which is both wide in blast radius and irreversible must be reviewed by a second human being — who can independently answer what it does, what could go wrong, and how to roll back — before it executes.

**Deadly quadrant** — The classification for changes that are simultaneously wide in blast radius and low in reversibility; the category where the full suite of human process controls applies.

**Planning fallacy** — The cognitive bias toward unrealistic optimism about one's own plans when in execution mode; the premortem is specifically designed to counteract it.

**Masquerade door** — A change that appears reversible (a "two-way door") but is secretly one-way — for example, a token rotation where the old credential is invalidated the moment the new one is issued.

**Watch period** — The time immediately following a change execution during which both the author and the second reviewer actively monitor post-change signals before declaring success.

---

## Going deeper

The premortem technique originates in Gary Klein's research on naturalistic decision-making. His book *Sources of Power* (1998) describes how expert practitioners mentally simulate outcomes before committing to a course of action. The engineering adaptation — write the failure narrative before you run the change — is a direct application of this.

The two-person rule in nuclear safety is codified in the U.S. Department of Defense's Personnel Reliability Program. The engineering analog is discussed in Adam Shostack's *Threat Modeling: Designing for Security*, which covers how to apply adversarial thinking to system changes before they happen rather than after.

For the change window concept in large-scale operations, Google's Site Reliability Engineering book (available free online) covers "production change risk" in its chapter on being on-call, including how to reason about when a change's risk profile is lowest. The principles transfer directly from server infrastructure to integration/SaaS estates.

The broader principle — that human process controls and technical controls are complements, not substitutes — is the foundation of the next lesson, which takes these manual gates and asks: what would it look like to bake them into the tooling itself, so the safe path is the default path rather than the path that requires discipline to remember?
