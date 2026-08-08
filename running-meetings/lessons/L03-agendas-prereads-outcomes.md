# L03 — Agendas, Pre-Reads & Desired Outcomes

> **The design phase**: the quality of a meeting is set before it starts — by the clarity of the outcome you are chasing, the agenda that structures the time, and the pre-reads that let attendees arrive ready to work.

**Tier:** Novice · **Lesson handle:** A full agenda — with time boxes and a stated desired outcome — written for an upcoming meeting you own.

---

## Intuition

Two meetings. Both are one hour. Both cover the same topic: whether to change the data retention policy on the panel platform.

**Meeting A** has an invite that says: "Data retention policy discussion. Please join." Eight people attend. The first ten minutes are spent re-explaining the context to the two people who have not been following the thread. The next twenty are spent discussing a specific edge case that is interesting but not the decision. At minute fifty, someone asks, "So are we deciding today?" The meeting ends at sixty minutes with the group agreeing to "follow up."

**Meeting B** has an invite with a three-paragraph agenda: “We need to decide by end of this meeting whether to move from 24-month to 18-month retention on PII fields. Context is in the linked doc (10-min read). Agenda: (10 min) confirm shared understanding of the constraint, (20 min) discuss the two options, (15 min) make the call, (10 min) document the decision and owners. Decider: CTO. Input needed from: eng lead, data lead, legal.” Five people attend. Everyone has read the doc. The decision is made at minute forty-five. The last fifteen minutes produce a written record.

The content of the two meetings is identical. The output is not. The difference is entirely in what happened before either meeting started.

---

## What's Actually Happening

### The desired outcome is the load-bearing piece

The most important thing to write before writing an agenda is the desired outcome: the one sentence that describes what is specifically different after this meeting than before it.

The desired outcome is not a topic. It is a result.

- **Topic:** "Data retention policy"
- **Desired outcome:** "A decision, recorded in Confluence, on whether to move to 18-month retention on PII fields, with an implementation owner named."

The distinction matters because the desired outcome determines everything else: who needs to be in the room (the people whose presence is required to achieve this outcome), what the agenda items are (the steps that produce this outcome), how long the meeting needs to be (enough time to actually produce this outcome), and when the meeting is done (when the outcome exists, not when the clock runs out).

The most common meeting design failure is that the desired outcome is implicit — the organizer has it in their head but has not written it down. Without it explicit, attendees arrive with different assumptions about what the meeting is for, and the meeting becomes a negotiation about what it should accomplish, run live during the time that was supposed to accomplish it.

Write the desired outcome first. Then write the agenda. This sequence prevents the common failure of writing a thorough agenda for a meeting with no clear purpose.

### What an agenda actually is

An agenda is not a list of topics. It is a design for how a group of people will spend time together to produce a specific outcome.

A real agenda has:

1. **The desired outcome** — the one sentence at the top that everything else serves.
2. **Named items** — each with a label that indicates its type: "Discussion: X", "Decision: Y", "Information: Z". The type signals what kind of participation is needed. Discussion requires engagement from all. Decision requires a decider and a call. Information requires attention and perhaps questions, but not debate.
3. **Time budgets** — how long each item gets. These are predictions that will be wrong, but they are important anyway, because they force a reckoning with scope. If the agenda adds to more time than the meeting has, the agenda is wrong — it needs to be cut before the meeting starts, not run over time during it.
4. **The named decider** — for any decision item, who makes the final call if consensus is not reached.
5. **A close slot** — explicit time (five to ten minutes) for the summary, action items, and any parking lot items. This is the most consistently dropped agenda item and the most important one. If you do not schedule the close, you will not have it.

### The pre-read: what it is for and why it fails

A pre-read is any artifact shared before the meeting that provides context attendees need to participate fully. The point is to shift context-setting from synchronous to asynchronous: instead of spending the first fifteen minutes of a meeting re-explaining the situation, attendees arrive already briefed and the meeting can start at the level of discussion, decision, or input rather than recap.

Pre-reads fail for two reasons:

**Nobody reads them.** This is the facilitator's fault, not the attendees'. The pre-read fails to get read when:
- It is shared too late (morning-of does not give people time to absorb it).
- It is too long and the relevant section is not clearly marked.
- There is no consequence for not reading it — the meeting works fine without the pre-read, because the facilitator reads the doc aloud for the first fifteen minutes.

The fix: share pre-reads at least twenty-four hours ahead. Keep them under fifteen minutes of reading. State at the top what the reader needs to know, in two or three sentences. Make not-reading them costly by starting the meeting at the level the pre-read was supposed to bring people to, and offering to reschedule with the people who have not read it.

**They are the wrong artifact.** Sometimes the pre-read is a slide deck when the meeting is a decision meeting, or a design doc when the meeting is a brainstorm. The pre-read should be the artifact that most efficiently delivers the specific context this specific meeting requires — no more, no less.

### Agenda scope is almost always wrong in the same direction

Almost every agenda has too many items for the time. This is because agenda items are added optimistically — each one feels like it "should only take ten minutes" — without accounting for discussion, disagreement, or the human tendency to talk past the scheduled end of a topic.

The discipline: for each item, estimate how long it would take if everything goes smoothly. Then multiply by 1.5. Sum the estimates. If the total exceeds the meeting time, cut items before the meeting starts. The items cut first should be the lowest-priority ones, and they should be explicitly deferred — put on a future agenda, converted to async, or dropped — not left to fall off the end of the meeting when time runs out.

This sounds obvious and is consistently violated because cutting agenda items before the meeting feels pessimistic. The facilitator believes they can cover everything if people are efficient. They are almost never right. The last item on a too-long agenda is the item that gets rushed or dropped — and it is often the most important item, the one that was saved for last because it is hardest.

### Writing the agenda for the attendees, not for yourself

The agenda serves two audiences: the facilitator and the attendees. Facilitators often write agendas in the form that is useful to them (a reminder of the points they want to cover) rather than in the form that is useful to attendees (enough context to understand why they are there and what is expected of them).

An attendee reading a good agenda should be able to answer:
- Why am I specifically in this meeting?
- What do I need to contribute?
- What will I walk away with?
- What should I read or prepare beforehand?

If the agenda does not answer these questions, attendees will arrive unprepared for their specific role, and the meeting will spend time establishing context that should have been in the agenda.

### The panel-company example

At a panel company moving fast on a new real-time response feature, the design lead schedules a "design review" for next Tuesday. The invite has no agenda, no pre-read, and says "please come ready to discuss the new flow."

Seven people show up. Three have seen the mocks. Two have not. One person spent the first half of the meeting learning the context. The engineer who owns the implementation has a hard dependency question that never gets addressed because the discussion stayed at the conceptual level. The meeting ends without a decision on the one thing that would unblock a week of work.

A better approach: the agenda says "Outcome: decide on the notification timing model (Option A: real-time push, Option B: batched at session close) so engineering can proceed. Pre-read: [link to mocks and timing analysis, 8 minutes]. Decider: product lead, with input from eng and design. We will spend 40 minutes on the decision and 10 minutes writing the implementation brief."

Same people, same topic, different result.

---

## The Workflow

**Step 1: Write the desired outcome before anything else.**

Finish the sentence: "After this meeting, [specific thing] will exist / be decided / be known by [specific people]." If you cannot finish it, you are not ready to schedule the meeting.

**Step 2: Identify who specifically needs to be there.**

For each attendee: what is their specific role in achieving the desired outcome? If their role is "to stay informed," they probably do not need to be in the meeting — they can receive the async summary.

**Step 3: Write the agenda items.**

Work backward from the desired outcome: what steps does the group need to take to produce it? Each step is an agenda item. Label each item with its type (discussion, decision, information). Assign a time budget.

**Step 4: Check the math.**

Do the time budgets add up to less than the meeting duration, with at least five to ten minutes left for the close? If not, cut items or extend the meeting. Do not leave them in an agenda that cannot hold them.

**Step 5: Identify and produce the pre-read.**

What context do attendees need to participate at the level the agenda assumes? Produce that artifact, keep it short, mark the most important section, and send it at least twenty-four hours before the meeting.

**Step 6: Send the invite with the agenda in the body.**

Not as an attachment. In the body, readable in the calendar preview. An agenda that requires a click to open is an agenda that fewer people read.

---

## Produce the Artifact

The handle for this lesson is a complete **meeting agenda** for an upcoming meeting you own:

```markdown
## [Meeting Name] — [Date]

**Desired outcome:** [One sentence: what specifically exists or is decided after this meeting?]

**Attendees and roles:**
- [Name] — [role: decider / contributor / information-only]
- ...

**Pre-read:** [Link or "none"] — [one sentence on what it covers and how long it takes]

**Agenda:**
| # | Type | Item | Time |
|---|------|------|------|
| 1 | Information | [Context recap for anyone who missed the pre-read] | 5 min |
| 2 | Discussion | [Topic] | 15 min |
| 3 | Decision | [The call to be made — decider: Name] | 15 min |
| 4 | Close | Decisions, owners, next steps, parking lot | 10 min |

**Total:** 45 min (15-min buffer)
```

Write this for a real upcoming meeting. Share it with the intended attendees at least twenty-four hours before the meeting. Note how they respond to the increased specificity.

---

## Pitfalls

**Pitfall 1: Agenda as performance**

The tell: you write a detailed agenda, send it the day before, and then ignore it during the meeting because the conversation goes somewhere more interesting.

Fix: the agenda is a contract. If the conversation goes elsewhere, that is a choice — name it explicitly ("we are departing from the agenda; is that the right call?") rather than drifting. An agenda that is ignored trains attendees to treat future agendas as decoration.

---

**Pitfall 2: The agenda as a topic list**

The tell: your agenda says "1. Updates (15 min), 2. Architecture discussion (20 min), 3. Next steps (10 min)" and you feel you have done the work.

Fix: "Updates" is a topic, not a designed agenda item. What updates? From whom? What is the purpose — information sharing, or are updates surfacing something that needs a decision? Each item should be specific enough that a new attendee who has not been following the thread knows what is happening.

---

**Pitfall 3: Desired outcome that is too vague**

The tell: your desired outcome is "to align on the path forward for the authentication redesign."

Fix: "align" is not an outcome. What alignment, specifically? What would you write in a Slack message after the meeting to describe what was decided? That message is your desired outcome.

---

**Pitfall 4: Pre-reads that nobody reads, and then you summarize them**

The tell: you send a great pre-read, two people read it, and you spend the first fifteen minutes summarizing it for the others.

Fix: start at the level the pre-read was supposed to bring people to. If someone has not read it, offer to reschedule their specific time with you or note which sections are required for the decision at hand. Do not penalize the people who prepared by making them sit through a recap.

---

## Terms Used

- **Desired outcome**: A one-sentence statement of what is specifically different after the meeting than before it. The load-bearing piece of any meeting design.
- **Agenda**: A structured plan for how a meeting's time will be used — with named items, types, time budgets, and a close slot.
- **Pre-read**: An artifact shared before a meeting to shift context-delivery from synchronous to asynchronous.
- **Time budget**: The allocation of minutes to a specific agenda item — a prediction that forces a reckoning with scope before the meeting starts.
- **Decider**: The named person who makes the final call if the group does not reach consensus on a decision item.
- **Close slot**: Scheduled time at the end of a meeting for summarizing decisions, naming owners, and noting deferred items.

---

## Going Deeper

**Read:** Shopify's internal meeting guidelines (summarized publicly in several engineering blog posts) use a version of the desired-outcome frame they call "meeting purpose" — any meeting without one is declined by default.

**Practice:** For your next three meetings, write the desired outcome before any other preparation. Notice how often the outcome clarifies whether the meeting is necessary at all.

**Bridge to L04 — Facilitation Mechanics:**

You have now designed the meeting. L04 covers running it — the real-time mechanics of time-boxing, turn-taking, the parking lot, and the close. These are the moves that keep a well-designed meeting from unraveling once the first agenda item runs long.
