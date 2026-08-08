# L06 — Standups, Planning & Retros Done Well

> **The recurring cadence**: standups, planning sessions, and retrospectives each have a specific job to do — and each has a distinct set of failure modes when that job drifts.

**Tier:** Intermediate · **Lesson handle:** Audit one recurring meeting you attend (standup, planning, or retro) against its original purpose. Write what has drifted and one concrete change to restore it.

---

## Intuition

The standup was invented to solve a specific problem: how does a team of engineers, working on parallel threads, surface blockers and coordinate dependencies in the minimum possible time? The answer: fifteen minutes, every day, three questions each.

Twenty years later, the standup has been reimagined into a daily status report to management, a team-building ritual, a project update for stakeholders, a place to make architectural decisions, and a venue to resolve disputes that should have been resolved elsewhere. Most standup dysfunctions are straightforward: the meeting has accumulated purposes it was never designed to serve.

The same is true of planning sessions and retrospectives. Each is a precision instrument designed for a specific job. Each fails in a characteristic way when that job is forgotten.

---

## What's Actually Happening

### The standup: coordination, not status

The standup's purpose is team coordination: surfacing blockers, identifying dependencies, and ensuring everyone knows who is working on what — in fifteen minutes or less.

It is explicitly not:
- A status report to a manager or stakeholder.
- A place to make decisions or resolve disputes.
- A deep-dive on any one engineer's work.
- A planning meeting.

The three-question format (what did I do yesterday, what am I doing today, what is blocking me) is a protocol, not a ritual. The questions work because they produce the minimum information needed for coordination without requiring elaboration.

**What standups drift into:**

*The status report standup*: engineers report to the tech lead or manager. The information flows upward, not laterally. The team learns about each other's work, but nobody is coordinating — the manager is accumulating updates. Fix: change who the engineer is speaking to. The standup should be engineers speaking to each other, surfacing what they need from their teammates, not reporting upward.

*The story time standup*: each engineer explains their work in detail. "Yesterday I was working on the authentication middleware, and I hit an interesting problem with the JWT expiration logic, so I tried several approaches..." The standup becomes a fifteen-minute architecture discussion with one person and a passive audience. Fix: the three-question protocol enforces brevity when it is enforced. If someone over-elaborates, the facilitator says "great, any blockers?" and moves on.

*The problem-solving standup*: a blocker is surfaced, and the team immediately convenes to solve it in the standup. The standup runs forty-five minutes. Fix: blockers get named in the standup; they get solved in a follow-up conversation between the people who need to be there. "Let's talk after" is a legitimate standup close for a blocker.

*The synchronous-only standup*: the daily call is mandatory, even though all of the information could have been shared in a Slack update. Fix: async standups (a daily Slack thread with the three answers) are often as effective as synchronous ones for distributed teams, and they leave a written record.

**The fifteen-minute rule is real.** If your standup is consistently running longer, it is doing something other than coordination. Audit what that thing is and either make it explicit (in which case give it its own meeting) or remove it.

### The planning session: a sprint goal, not a task list

The planning session (sprint planning in Scrum, but applicable in any iterative context) has one essential output: a sprint goal. A sprint goal is a one-sentence statement of what the team is trying to accomplish in this sprint — the outcome, not the tasks.

"In this sprint, we will deliver the first end-to-end test of the panel consent flow, from screener completion to confirmation email." That is a sprint goal. It tells you when you are done and why the sprint matters.

"In this sprint, we will complete tickets #234, #235, #238, #241, and #243." That is a task list. It tells you when each task is done, but not whether the sprint accomplished anything.

The difference matters for three reasons:

1. **It gives the sprint a success criterion.** A team with a sprint goal knows, at the end of the sprint, whether they succeeded. A team with a task list knows which tasks are done — not whether the sum of those tasks was useful.

2. **It allows re-prioritization mid-sprint.** When something unexpected comes up, the sprint goal tells you what to protect and what to drop. Without a goal, everything in the sprint is equally important, and nothing can be traded off.

3. **It keeps planning at the right altitude.** Planning sessions drift into ticket decomposition — exactly how will this story be implemented? — which is design work, not planning work, and which belongs elsewhere. A sprint goal keeps the planning session focused on the "why" and leaves the "how" for the people doing the work.

**What planning sessions drift into:**

*The estimation ceremony*: the team spends most of the planning session arguing about story points. The estimates are wrong anyway, and the argument does not improve them. Fix: estimation is useful for forecasting; it is not useful if the estimates are not used for anything. If the team does not use velocity to forecast, consider dropping story points entirely and using shirt sizes or just counting stories.

*The decomposition session*: the planning session becomes a technical design session for each ticket. Two hours are spent on implementation details for stories that will not be started for three weeks. Fix: stories should be estimated and planned at the level of "do we understand this well enough to commit to it?" Deep decomposition belongs in the refinement session before planning, not in planning itself.

*The passive acceptance*: the PM presents the sprint and the engineers nod. No one pushes back on scope, questions assumptions, or challenges whether the goal is achievable. Fix: planning is a negotiation, not a presentation. Engineers own the capacity estimate; the PM owns the priority. The planning session is where those two things are reconciled.

### The retrospective: committed changes, not a complaint session

The retrospective's purpose is to improve how the team works together — to identify specific, actionable changes to process or practice and commit to them. It is not:

- A complaint session.
- A therapy session.
- A morale event.
- A place to relitigate past decisions.

The four-box format (what went well, what could be improved, what to try, what to stop) is a common structure that works. What makes it useful or useless is what happens at the end: committed changes with owners, or a list of observations that disappears into the retrospective notes.

**What retros drift into:**

*The complaint session*: the team vents. The same issues come up every sprint. Nothing changes. Trust in the retro erodes. Fix: the facilitator must steer observations toward action: "That's a pattern we've seen. What specifically could we change to address it? Who would own that?"

*The yes-yes retro*: everyone says things are basically fine. No honest observations surface. Fix: psychological safety is the precondition for a useful retro. If people do not feel safe saying what is actually wrong, the retro will be performative. Building that safety is a longer-term leadership task, not a facilitation fix for the next retro. In the short term: anonymous submission of observations (via a Google Form or Retrium) can surface things that people will not say in a room.

*The action item graveyard*: the team generates ten action items per retro, none of which are ever completed, because they do not have owners or are too vague to be actionable. Fix: the retro should end with at most three committed changes. Each has an owner and is specific enough to verify: "We will send a meeting agenda 24 hours before planning, starting next sprint. Owner: [Name]." Not "we will improve meeting preparation."

### Cadence and the entropy trap

All three meeting types share a common failure mode: entropy. Recurring meetings drift from their purpose over time. New items accumulate. The original format is forgotten. The meeting becomes a container for whatever needs discussing, rather than a precision instrument for a specific job.

The protection against entropy is a periodic format audit: every quarter, check each recurring meeting against its stated purpose. Ask:

- Is this meeting doing what it is supposed to do?
- Has anything been added that does not belong here?
- What has been lost from the original format that we should restore?

This takes fifteen minutes and prevents the gradual decay that turns a useful meeting into a calendar obligation.

---

## The Workflow

**Standup:**
1. Three questions, fifteen minutes maximum.
2. Engineers speak to each other, not to management.
3. Blockers are named; solutions are taken offline.
4. The facilitator enforces the fifteen-minute box.
5. Any topic that needs more than two minutes of discussion gets a follow-up meeting scheduled.

**Planning session:**
1. Open with: "What is the sprint goal?" Do not proceed until this is answered.
2. Negotiate scope to fit capacity (engineering's estimate) against priority (PM's input).
3. Commit to the sprint goal, not just the task list.
4. Decomposition happens in refinement, not planning.
5. Close with the sprint goal written down and confirmed by the team.

**Retrospective:**
1. Use a structured format (four-box, start/stop/continue, or equivalent).
2. Collect observations before discussing — silent writing or anonymous submission.
3. Group and vote to surface the highest-priority items.
4. For each item: what specific change would address this? Who owns it? By when?
5. End with at most three committed changes. Write them in the sprint planning doc or team wiki.
6. Open the next retro by reviewing last sprint's committed changes: did they happen?

---

## Produce the Artifact

The handle for this lesson is a **recurring meeting audit** for one meeting you attend (standup, planning, or retro):

```markdown
## Recurring Meeting Audit

**Meeting:** [name and type]
**Cadence:** [daily / weekly / biweekly]
**Duration:** [minutes] | **Attendees:** [count]

**Original purpose:**
[What was this meeting designed to produce?]

**Current purpose (observed):**
[What does it actually produce, based on the last four occurrences?]

**Drift observed:**
- [What has been added that does not belong here?]
- [What from the original format has been lost?]
- [Specific failure modes that match the patterns above?]

**One concrete change to restore the meeting to its purpose:**
[Specific, actionable, with an owner and a start date]

**How you will know it worked:**
[What will be observable in the next four occurrences if the change is effective?]
```

---

## Pitfalls

**Pitfall 1: Adding to the standup instead of creating a separate meeting**

The tell: the standup grows to accommodate team-wide announcements, a metrics review, a quick design discussion, and a celebration for someone's birthday. It now runs forty minutes.

Fix: each addition to the standup should be evaluated as a separate meeting type. An announcement is an async message. A metrics review is a separate sync. A design discussion needs the right people and a real agenda. The standup is not a general-purpose team gathering.

---

**Pitfall 2: Running planning without a sprint goal**

The tell: the team exits planning with a sprint backlog but no shared understanding of what the sprint is trying to accomplish.

Fix: refuse to close planning without a written sprint goal. If the team cannot agree on one, that disagreement is the most important thing to surface before the sprint starts — not after.

---

**Pitfall 3: Retro without follow-through**

The tell: the retro is pleasant and generative. The same three issues come up every sprint. None of them have been addressed. The team has stopped believing the retro produces change.

Fix: open every retro with "what happened with the action items from last sprint?" Make follow-through the first agenda item. If nothing happened, that is the most important thing to discuss before generating new action items.

---

## Terms Used

- **Standup**: A brief daily coordination meeting; three questions, fifteen minutes maximum.
- **Sprint goal**: A one-sentence statement of the outcome a sprint is designed to achieve, distinct from the task list.
- **Retrospective**: A recurring meeting to identify and commit to process improvements.
- **Refinement**: A pre-planning session where stories are decomposed and estimated before they enter the planning meeting.
- **Entropy (meeting)**: The drift of a recurring meeting from its original purpose as additions accumulate and the format erodes.
- **Committed change**: A retrospective output with an owner, a deadline, and a verifiable definition of done.

---

## Going Deeper

**Read:** Esther Derby and Diana Larsen's *Agile Retrospectives* is the canonical book on retrospective facilitation. The five-phase structure they describe (set the stage, gather data, generate insights, decide what to do, close the retrospective) is more robust than the four-box format and worth learning.

**Read:** [Agile Delivery Process](../../agile-delivery-process/_index.md) in this corpus for the fuller treatment of sprint cadence and delivery mechanics.

**Bridge to L07 — Design Reviews & Technical Discussions:**

Standups, planning, and retros are cadence meetings — they recur by default. L07 covers a different category: the design review and technical discussion, which are called for a specific purpose and require the facilitator to manage content they are also thinking about.
