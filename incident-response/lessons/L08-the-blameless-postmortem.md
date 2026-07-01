# L08 — The Blameless Postmortem

> **The postmortem is a fork in the road**: run it right and your organization gets smarter; run it wrong and it becomes a scapegoat hunt that makes the next incident worse.

**Tier:** Advanced  ·  **Lesson handle:** A blameless postmortem skeleton with every standard section, plus three blameful sentences rewritten as system-focused questions that point at fixable conditions.

---

## Intuition

Think about how aviation investigates a crash.

When a plane goes down, the investigators do not walk into the hangar and ask, "Which pilot was being an idiot?" They do something much more specific: they ask what about the cockpit, the checklist, the training program, the fatigue schedule, the instrument layout, and the air-traffic-control procedure let a reasonable human action produce a catastrophic outcome. They read the voice recorder not to find guilt but to reconstruct the information environment the crew was operating inside. They know something that most software teams forget: a tired pilot who pulls the wrong lever was put in conditions where pulling the wrong lever was possible. Fix the conditions.

That is the entire philosophy of the blameless postmortem in one image. The cockpit is your system. The lever is the action that triggered the incident. The pilot is your colleague. And the question is never "why did the pilot do that?" — the question is "why does our cockpit let a reasonable pilot pull that lever and have it take down everything?"

The alternative — blame the pilot, fire the pilot — produces a reassuring story that costs you your actual learning. You hired another experienced professional, put them in the same cockpit, and the next incident will find the exact same wrong lever waiting to be pulled. The NTSB does not fire pilots. It changes cockpits. By the time you reach Rung 8, you have a timeline in your hands (from Rung 7). What you do with it determines whether your organization actually improves.

---

## What's actually happening

### The core premise: people act reasonably given what they knew

This is not a soft, political claim. It is a factual one that holds up under scrutiny almost every time.

At the moment your colleague deployed that change on a Friday afternoon, they were operating with a specific set of information: the deploy had passed CI, the change looked small, the staging environment had not complained, and there was no automated guardrail blocking a Friday deploy. Given those inputs, deploying was a perfectly reasonable decision. The fact that it brought down checkout for three hours is not evidence that they were reckless. It is evidence that your system gave a reasonable person a confident-looking green light to do something dangerous.

This matters because the postmortem lives or dies on whether people tell you the truth. If the person who made the decision believes the room is looking for someone to blame, they will not volunteer the full story. They will not mention that the monitoring alert had been flapping for two weeks and they had learned to ignore it. They will not tell you that the deploy tooling had no rollback button visible and they had to google it. They will not surface the quiet judgment call they made at 4 PM because they were worried about their performance review. All of that information — the information you actually need to fix the system — vanishes.

Blame is not just cruel. It is epistemically self-defeating. It poisons the information supply for the very analysis you are trying to do.

### Why "who messed up?" is the wrong question

When you ask "who messed up?" you are implicitly assuming that the incident was caused by a deviation from a norm — that a competent, careful person would have done something different. This assumption is almost always wrong in meaningful ways.

The incident happened inside a normal working day, by a normal person, following what looked like normal procedure. The deviation was not in the person; the deviation was in the gap between what your system made visible and what was actually true. Your monitoring was not watching the right thing. Your deploy pipeline had no guardrail for that configuration. Your runbooks had not been updated when the architecture changed. Your on-call rotation was understaffed and the person was on their fourth consecutive late night.

Those are system properties. They exist independent of who happens to be sitting at the keyboard. If you fix the person and not the system, you have accomplished nothing. The next person will encounter the same invisible cliff.

There is also a second-order effect worth naming. When your organization develops a reputation for postmortems that end with a person being quietly dinged, blamed in front of their peers, or made to stand up and explain themselves, the engineers with the most knowledge about incidents — the ones who were closest to them — start managing their exposure. They minimize their involvement in risky work. They don't raise near-misses. They don't write honest retrospectives. You have just broken your early-warning system. The silence that follows is not a sign that things improved. It is a sign that people learned to hide.

### The blameless question

There is a formulation worth committing to memory and using reflexively:

**"What about our system let a reasonable action cause this harm, and how do we change the system?"**

Every time you feel the room sliding toward a person — "why did he do that," "she should have known," "who approved this" — that question pulls the analysis back to fixable ground. It does two things at once: it reinstates the assumption of good faith ("reasonable action"), and it redirects attention toward something you can actually change ("our system").

This is not pretending no one acted. Someone did act. Someone deployed. Someone merged. Someone made a call. Blameless does not mean anonymous or consequence-free in the sense of professional growth conversations. What it means is that the postmortem document and the postmortem meeting are explicitly not the venue for assigning fault. The venue is the analysis of conditions. The output is a list of conditions to change.

### The standard sections

A postmortem document has a predictable skeleton. The sections are not arbitrary; each one exists because it forces a specific kind of attention.

**Summary.** One to three sentences that give someone who was not in the room enough context to understand what happened. What system was affected, roughly when, roughly what users experienced, and roughly what the fix was. This section is the first thing your VP will read and the last thing you should write, because you will say it better after you have filled in everything else.

**Impact.** The factual accounting of user harm. How many users were affected, by what kind of failure (total outage versus degradation), for how long, and — if you can reconstruct it — what downstream effects the failure caused (lost transactions, failed jobs, data that had to be reconciled). Write this in terms of users and outcomes, not in terms of servers and percentages. "The checkout service returned HTTP 500 errors" is less useful than "users were unable to complete purchases for two hours forty minutes, affecting an estimated N active sessions."

**Timeline.** The chronological sequence of facts built from evidence, not from memory. You built this in Rung 7. Carry it in here without editorializing. Mark began, detected, declared, key actions, mitigated, and resolved. Note the gaps: time-to-detect (TTD), time-to-mitigate (TTM), time-to-resolve (TTR). Those gaps are where to look for leverage.

**Contributing factors.** This is where the real analytical work happens, and it is worth slowing down. A contributing factor is one of several conditions that combined to allow the incident to occur. Note the plural: you are looking for threads, not a single root cause. The singular root cause framing is a trap because it implies that fixing one thing would have prevented everything, which is almost never true. If your deploy had no rollback button and your monitoring was watching the wrong metric and your on-call engineer had not slept enough and your change-review process had a known gap for a specific config type, those are four contributing factors. Each one is a place to invest. Write each as a neutral, factual statement: "The deploy pipeline did not require a rollback path to be specified before deployment." Not "Engineers did not know how to roll back."

**What went well.** This section is not ceremonial optimism. It exists because postmortems that skip it produce organizations that only know how to see failure, which is not a useful cognitive posture. What detections worked? What escalation happened faster than expected? What automated mitigation kicked in? Which on-call engineer stayed calm and made good calls under pressure? Documenting what went well tells you which investments are paying off and which behaviors to reinforce. It also reminds responders that they did real things right under real pressure.

**What went poorly.** The honest list of things that made this harder than it needed to be. Slow detection. Confusing runbooks. A monitoring dashboard that required three steps to find. A key service owner who was in a different time zone and unreachable. A deploy that could not be rolled back without a full redeploy. Write these as system observations, not as criticisms of people.

**Where we got lucky.** This section is consistently the most skipped and consistently the most valuable. A near-miss is a future incident that you got away with this time. If your database failover had happened automatically but the replica had not been up-to-date and no one had checked the lag in six months, that is a near-miss. Write it down. If you had caught the issue five minutes before a major traffic spike that would have made everything much worse, write that down too. Near-misses are places where the same contributing factors that caused this incident nearly caused a different, possibly worse one. They are the highest-leverage action items in the document.

**Action items.** Every section above was preparation for this one. The postmortem's value is entirely in whether this section produces durable change. Each action item needs an owner, a due date, and a way to be tracked. "Improve monitoring" is not an action item. "Add an alert on p99 checkout latency with a threshold of 800ms, owned by the platform team, due in two weeks, tracked in the project tracker" is an action item. Rung 9 goes deep on action items; for now the principle is: specific, owned, time-bounded, tracked alongside normal work.

### Facilitating the review meeting

The postmortem document is written before the meeting. The meeting is not a drafting session; it is a review session where the group pressure-tests the document, adds context the author missed, and validates the action items. This distinction matters because it means the meeting can stay focused rather than collapsing into freeform storytelling.

Your job as facilitator is to keep the room curious rather than accusatory. Two concrete practices help.

First, describe the job explicitly at the start: "We are here to understand what happened so we can make the system better. We are not here to assign blame or assess anyone's performance. If you notice the discussion sliding in that direction, say so." Naming the norm at the start makes it easier to enforce midstream.

Second, intervene quickly when blame language surfaces. Not harshly — a facilitator who makes people feel scolded has just introduced a different kind of psychological threat. Lightly redirect: "Let's stay with what the system gave us at that moment — what information was visible?" That question does two things simultaneously: it returns to evidence, and it reinstates the in-the-moment framing.

Watch the senior people in the room. A VP who turns the session punitive — even through non-verbal cues, sighing, head-shaking, pointed questions about "how did this happen" directed at individuals — will erase the psychological safety in the room in a single meeting. If you are in that position, the best thing you can do before the postmortem starts is to go first with vulnerability: share something you personally didn't know that you think you should have had better visibility on. Model the stance you want from others.

### Hindsight bias: the postmortem's invisible trap

Hindsight bias is the tendency to believe, after learning the outcome, that the correct answer was obvious all along. It is not a personality flaw; it is a feature of human cognition that activates automatically when you know how a story ends.

In a postmortem, hindsight bias sounds like: "It's obvious the cache would expire under that load pattern." "Anyone looking at the graph would have seen this coming." "The warning signs were right there."

The problem is that none of those things were obvious before they knew. At the time, the cache expiry was one of a hundred potential failure modes, none of which were shouting. The graph was one of fifty panels in a dashboard the on-call engineer had been looking at for four hours. The warning signs were invisible against the background noise of normal operations.

To fight hindsight bias in the postmortem, anchor every analysis in what was actually knowable at the time. The test is: "Was there a specific, visible, actionable signal available to this person at this moment that pointed clearly to this specific failure?" If the answer is "sort of" or "in retrospect" or "if you knew what to look for," then the action item is not "the engineer should have caught it" — the action item is "make that signal specific, visible, and actionable."

A useful phrase for the facilitator is: "Let's be careful about hindsight here. What did we actually have available to know at that point in the timeline?" It is not a rhetorical question. Ask it, and wait for a real answer. The conversation that follows is where the genuine learning lives.

### Counterfactual reasoning: fantasies that feel like analysis

Counterfactual reasoning is the cousin of hindsight bias. Where hindsight bias says "the right answer was obvious," counterfactual reasoning says "if only they had done X, none of this would have happened."

"If only she had checked the dashboard before deploying." "If only he had read the runbook all the way through." "If only someone had caught this in code review."

These statements feel like analysis because they have a logical structure: premise, therefore conclusion. But they are fantasies about a timeline that did not happen. They tell you nothing about the actual incident you are studying, because in the actual incident those things did not happen. And they tell you nothing actionable, because "people should do X more carefully" is not a system change you can make.

The correct response to a counterfactual is to turn it into a system question. "If only she had checked the dashboard" becomes: "What would have had to be true about the dashboard — its visibility, its signal-to-noise ratio, its placement in the workflow — for checking it to have been the natural thing to do?" That is a question with fixable answers. "She should have been more careful" is not.

The distinction is between a fantasy about human behavior and a question about system design. The postmortem is only equipped to answer the second kind.

### Tells that blame is leaking back in

Even in teams that genuinely intend to run blameless postmortems, certain phrases reliably signal that the analysis has drifted back toward blame. Learn to hear them as cues to reframe.

**"Human error."** This is almost always the end of an analysis masquerading as an explanation. Calling something "human error" says nothing about why a human was in a position to make that error or what made the error easy. Every "human error" is a system design question waiting to be asked. Reframe: "What aspect of the system made this the natural action to take?"

**"Should have known."** This phrase always contains a hidden assumption: that the knowledge was available and visible in a form that a normal person would have absorbed. Usually it wasn't. Reframe: "What would it have taken for that knowledge to be easily available at the relevant moment?"

**Naming individuals as causes.** "The incident was caused by Alice's deploy" is not a contributing factor; it is a sentence waiting to be used as evidence in a performance conversation. Reframe: "The incident was triggered by a deploy that introduced a misconfiguration in the rate-limiter config. The deploy pipeline did not validate rate-limiter config at deploy time."

Each of these reframes follows the same pattern: move from a person to a condition. The condition is something you can change. The person is not a lever you can pull.

### Three worked reframes

**Original:** "Why did he deploy on a Friday?"
The implicit charge is that deploying on a Friday is reckless and he knew better. It answers nothing about the system.

**Reframe:** "Why does our system allow a deploy to reach production on a Friday afternoon with no automated guardrail that would either block it or require an explicit override with an on-call contact designated?"

This version of the question has a fixable answer: deploy-freeze automation, a required acknowledgment step, a policy enforced at the tooling level.

---

**Original:** "She should have escalated sooner."
The implicit charge is that she failed at judgment. It answers nothing.

**Reframe:** "At the point where faster escalation would have helped, what signal or threshold would have told a reasonable responder that escalation was warranted? Was that signal clearly defined? Was it visible in the tooling? Was the escalation path documented and easy to execute?"

This version reveals that your severity thresholds were ambiguous and your escalation runbook required looking up a phone number in a shared document that hadn't been updated in eight months.

---

**Original:** "The team that owns the payment service didn't respond quickly enough."
The implicit charge is that another team was slow or careless.

**Reframe:** "What is the defined SLA for the payment team's on-call response? Was the page routed correctly? Did the incident command structure have a clear path to contact that team when the primary escalation did not respond?"

This version reveals that your cross-team escalation paths had never been tested and the contact information in the runbook was stale.

In every case, the reframe costs you a satisfying attribution and gives you a tractable problem.

---

## The workflow (copy this)

**Step 1: Start from the timeline.**
Do not open a blank document and try to write from memory. Open the timeline you built in Rung 7 and use it as your spine. Every section in the postmortem is derived from the evidence in that timeline. If something is not in the timeline, it should not be asserted confidently in the postmortem.

**Step 2: Write impact in user terms.**
Before touching contributing factors, nail down what users actually experienced and for how long. This keeps the document anchored in what actually mattered, and it gives action items a concrete measure of success: did the next incident of this type produce less impact?

**Step 3: Draft contributing factors thread by thread.**
For each distinct thread you see in the timeline — monitoring gap, tooling gap, process gap, knowledge gap — write a neutral factual statement. Aim for three to seven contributing factors. Fewer than three usually means you stopped early. More than seven usually means you haven't finished the analysis and are listing symptoms rather than conditions.

**Step 4: Fill in what went well, what went poorly, and where we got lucky.**
Go through the timeline section by section and pull out anything in each category. The "where we got lucky" section deserves extra time. Ask explicitly: "Were there any moments where this could have been significantly worse and something — chance, timing, an unrelated safeguard — kept it from being?"

**Step 5: Draft action items.**
For each contributing factor, ask: "What would make this condition impossible or much harder to encounter?" Write the most specific action item you can. Add an owner and a due date as a placeholder even if they are TBD — a postmortem with TBD owners is a document whose action items will never ship.

**Step 6: Write the summary last.**
Two to three sentences. What happened, when, how it was resolved. Clear enough for someone who doesn't know the system.

**Step 7: Run the meeting.**
Circulate the draft twenty-four hours before. Open the meeting by naming the blameless norm. Walk through the timeline section first, then contributing factors. Invite additions and corrections. Watch for hindsight bias and counterfactuals; redirect with system questions. Close by confirming owners for every action item.

**Step 8: Scrub the document for blame tells.**
After the meeting, before publishing, read every sentence and ask: "Does this sentence assign cause or judgment to a specific person?" If yes, reframe. Check for: "human error," "should have," "failed to," and individual names as subjects of causal sentences.

**Step 9: Publish and track.**
A postmortem that lives only in a meeting is a postmortem that will be forgotten. Publish it somewhere your team will find it. Create the action items as real tickets in your normal work tracker. Set a reminder to check back in thirty days on whether they moved.

---

## Produce the artifact

```markdown
# Postmortem: [Short Incident Title]

**Date of incident:** YYYY-MM-DD
**Date of postmortem:** YYYY-MM-DD
**Severity:** [S1 / S2 / S3]
**Status:** [Draft / In Review / Final]
**Author(s):** [Names]
**Reviewers:** [Names]

---

## Summary

[2–3 sentences. What system, what users experienced, time range, and how it was resolved.
Write this last.]

---

## Impact

- **Duration:** [HH:MM from first user impact to resolution]
- **Users affected:** [Estimate or known count, and how — total failure vs. degradation]
- **Services affected:** [List services]
- **Downstream effects:** [Failed jobs, data reconciliation needed, lost transactions, SLA penalties, etc.]
- **Detection gap:** [Time from incident start to detection — TTD]
- **Mitigation gap:** [Time from detection to mitigation — TTM]
- **Resolution gap:** [Time from start to full resolution — TTR]

---

## Timeline

[Carry in the factual, evidence-based timeline from your Rung 7 reconstruction.
Format: YYYY-MM-DD HH:MM UTC | Event | Source/Evidence]

| Time (UTC) | Event | Source |
|------------|-------|--------|
| | Incident began (first user impact) | |
| | Detected | |
| | Declared at S[N] | |
| | [Key action 1] | |
| | [Key action 2] | |
| | Mitigated | |
| | Resolved | |

---

## Contributing Factors

[Each factor is a neutral, factual system condition — not a person, not a judgment.
Aim for 3–7 distinct threads.]

1. **[Factor name]:** [One sentence describing the condition as a system property.]
2. **[Factor name]:** [One sentence describing the condition as a system property.]
3. **[Factor name]:** [One sentence describing the condition as a system property.]
4. [Add more as needed]

---

## What Went Well

- [Detection/escalation/tooling/behavior that worked and should be reinforced]
- [...]

---

## What Went Poorly

- [System, tooling, process, or knowledge gap that made this harder]
- [...]

---

## Where We Got Lucky

- [Near-miss 1: what almost happened, and why it didn't]
- [Near-miss 2: ...]
[Do not leave this section empty. If you can't find anything, look harder.]

---

## Action Items

| # | Action | Owner | Due | Tracker link |
|---|--------|-------|-----|--------------|
| 1 | [Specific change — not "improve X" but "implement Y in Z by doing W"] | [@name] | YYYY-MM-DD | [link] |
| 2 | | | | |
| 3 | | | | |

---

## Blameful Language Scrub
[Before publishing, review every sentence. For each one below, confirm it has been reframed:]

Original blameful sentence 1:
> "[paste the original]"

Reframed as a system question:
> "[paste the reframe]"

Original blameful sentence 2:
> "[paste the original]"

Reframed as a system question:
> "[paste the reframe]"

Original blameful sentence 3:
> "[paste the original]"

Reframed as a system question:
> "[paste the reframe]"

[Remove this section before publishing — it is a drafting aid, not a published record.]
```

---

## Pitfalls

**Pitfall 1: Blame disguised as analysis**
The tell: The contributing factors section contains sentences with individual names as subjects, or uses passive constructions that clearly point at a person ("a deploy was made without adequate testing"). The language sounds clinical but the structure assigns fault.
Fix: Read every contributing factor and replace any implicit or explicit subject that is a person with a system subject. "The deployment process did not require test coverage above X% before promotion to production" is the correct form.

**Pitfall 2: Hindsight bias rewriting the past**
The tell: Phrases like "the warning signs were clear," "anyone monitoring this would have caught it," or "this was a foreseeable failure." These feel like honest analysis but contain the unstated assumption that the outcome was predictable from a normal vantage point.
Fix: For every such claim, ask: "Can I point to a specific, visible, actionable signal that existed at the time, in a form a reasonable person would have noticed?" If not, rewrite the sentence as an action item: "Add a specific alert for [condition] so this signal is visible in real time."

**Pitfall 3: Counterfactuals crowding out real findings**
The tell: The meeting spends significant time on "if only" scenarios — what would have happened if someone had acted differently at some point. The energy in the room is directed at a hypothetical timeline.
Fix: When a counterfactual surfaces, ask: "What would the system have needed to provide to make that action the natural path?" Redirect to the actual timeline and the actual conditions that existed.

**Pitfall 4: Skipping "where we got lucky"**
The tell: The section is empty, or contains a single generic line, or was quietly removed from the template.
Fix: Budget explicit time in the postmortem meeting to ask: "At any point in this incident, was there a moment where a slightly different outcome would have made this significantly worse?" Ask it as a direct question to the room and wait through the silence. Near-misses are often the highest-leverage action items in the entire document.

**Pitfall 5: A postmortem with no real action items**
The tell: The action items section contains items like "improve observability," "increase testing coverage," or "document the runbook." No owners. No due dates. Framed as aspirations rather than changes.
Fix: For each action item, apply the test: "If I come back in thirty days and nothing happened, would I be able to tell?" If yes, the action item is specific enough. If the answer is "it depends on what you mean by improved," rewrite it.

**Pitfall 6: A senior person turning the room punitive**
The tell: A VP, director, or staff engineer in the room starts asking pointed questions at individuals ("Why did you make that call?" "What were you thinking at that point?"), or displays visible frustration or disappointment at specific people's decisions. The temperature in the room drops. People start giving shorter answers.
Fix: If you are the facilitator, redirect immediately — not harshly, but clearly. "Let's stay with what the system gave us at that moment" is the formulation. If the senior person continues, it may be necessary to call a short break and address it directly outside the room. A single punitive postmortem can set back psychological safety by months. It is worth interrupting.

---

## Terms used

- **Postmortem** — the document and review that analyze an incident after resolution to extract durable learning about what happened and how to prevent recurrence.

- **Blameless** — the postmortem stance that treats failure as a property of the system rather than the fault of a person, asking what conditions let a reasonable action cause harm rather than who made a mistake.

- **Hindsight bias** — the illusion that the correct action was obvious all along, ignoring what was actually knowable at the time; a trap that makes postmortems unfair and produces action items that amount to "people should be more careful."

- **Counterfactual reasoning** — speculating about a timeline that did not happen ("if only she had checked the dashboard"), which feels like analysis but teaches nothing about the real incident because those events did not occur.

- **Contributing factor** — one of several conditions that combined to allow an incident to occur, recorded as a distinct neutral factual thread rather than collapsed into a single root cause or assigned to a person.

- **Where we got lucky** — a postmortem section capturing near-misses — conditions that did not bite this time but will eventually — so they get fixed before they become their own incidents.

- **Action item** — a specific, named-owner, prioritized, tracked change produced by a postmortem to reduce recurrence; without an owner and due date it is a wish, not a commitment.

- **Psychological safety** — the condition, visibly protected by leadership, in which people can surface problems and tell the truth without fear of punishment; without it, "blameless" is an empty word and the information supply for postmortems rots.

- **Timeline** — a precise, chronological, evidence-based reconstruction of an incident marking when it began, was detected, declared, acted on, mitigated, and resolved; the spine from which the postmortem document is derived.

- **Time-to-detect (TTD)** — the interval from when an incident began to when it was detected; a long TTD indicts monitoring.

- **Time-to-mitigate (TTM)** — the interval from detection to when user harm was stopped; a long TTM usually indicts tooling or process.

- **Time-to-resolve (TTR)** — the full interval from an incident's beginning to genuine system recovery.

- **Root-cause analysis** — the work of determining why an incident happened; the blameless version looks for multiple contributing factors rather than a single cause to assign.

- **Impact** — how badly users are harmed by an incident, expressed in user-facing terms (who was affected, for how long, by what kind of failure).

- **Failure class** — the general category of incident, as opposed to the single occurrence; fixing the class is where the real leverage lives.

- **Durability ladder** — the ranking of fix strength from one-off manual remediation, to process change, to automated guardrail, to a design change that makes the failure class impossible; Rung 9 goes deep on this.

- **Guardrail** — an automated check or constraint that prevents a bad action without relying on human vigilance; the preferred form of action item when a contributing factor is a procedure that is easy to skip.

---

## Going deeper

**Read:**
- The original Etsy engineering blog post on "blameless postmortems" (2012, by John Allspaw) — the founding document for this posture in software engineering. The framing of the "second victim" (the engineer who made the call) is worth internalizing.
- Sidney Dekker's *The Field Guide to Understanding Human Error* — the aviation and systems-safety literature that the software industry adapted. Dekker's framing of "old view" (blame the person) versus "new view" (study the system) is the clearest articulation of the philosophical core.
- The "How Complex Systems Fail" paper by Richard Cook — eighteen short theses on why complex systems fail in the ways they do, almost none of which involve individual negligence.

**Practice:**
- Take a postmortem you have already published — or a public postmortem from a company that shares them — and run the blame scrub on it. Find three sentences that contain implicit or explicit person-blame and rewrite each as a system question. Notice how each rewrite points at something different that could be changed.
- Facilitate a "pre-mortem" on an upcoming change: before it ships, ask the room "assume this change causes an incident in three months — what did we not do that we should have?" This exercise builds the blameless muscle before there is any actual blame at stake.
- Record a postmortem meeting (with consent) and review it afterward. Count how many times the subject of a causal sentence was a person versus a system. Track the ratio over six months.

**Bridge to Rung 9:**
The blameless postmortem produces action items. Rung 9 is entirely about whether those action items actually land. The handoff is: a postmortem that ends without specific, owned, tracked action items is a document, not a learning system. Rung 9 shows you how to convert findings into durable fixes — how to push each fix up the durability ladder from "someone will remember to do this manually" to "the system makes this class of mistake architecturally impossible" — and how to close the loop by verifying that action items shipped and actually changed the incident rate. The blameless stance you built here is the prerequisite: you cannot produce honest action items from a postmortem whose findings were shaped by what people were willing to admit in a room where blame was present.
