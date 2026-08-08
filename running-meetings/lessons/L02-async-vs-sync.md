# L02 — Should This Be a Meeting? — Async vs. Sync

> **The upstream decision**: before you design the meeting, decide whether you need one at all — because the most powerful facilitation move is canceling the meeting that should have been an email.

**Tier:** Beginner · **Lesson handle:** A written decision for each meeting you own — sync or async, with the reason stated.

---

## Intuition

In 2020, most knowledge-work teams were forced, almost overnight, to move everything to remote. The first instinct was to replicate every in-person interaction as a video call. Standups became Zoom standups. Hallway conversations became Slack messages that then became video calls because Slack felt insufficient. One-off check-ins became calendar invites.

What many teams noticed, after a few months, was counterintuitive: some things got dramatically better. Design reviews where the designer shared their screen and everyone annotated in Figma were more structured than the whiteboard sessions they replaced. Written RFCs circulated for comment before any live discussion produced far better feedback than the live discussion had. The forced switch to async surfaced how much synchronous time had been consumed by things that did not actually require it.

The teams that came out ahead were the ones who learned to ask, deliberately and specifically, whether this particular interaction required both people (or all people) to be present at the same moment — or whether it could be better served by an artifact that people engaged with on their own schedule.

---

## What's Actually Happening

### Why sync is the default and why that's wrong

Synchronous meetings are the default in most organizations for reasons that have nothing to do with their functional value:

**Coordination feels like management.** Calling a meeting signals initiative. Sending a document for async review feels passive, lower-status, like you are making someone else do the work. This is an illusion, but it is a powerful one.

**Meetings resolve social ambiguity faster than text.** When there is conflict or confusion, a meeting feels like action. Text feels like it might be misread, might go unresponded to, might generate a reply that creates more confusion. The meeting is the path of less social risk, even when it is the path of more time cost.

**The cost is invisible.** As established in L01, meeting costs are distributed across attendees and feel like "just time." The person calling the meeting does not feel the cost as acutely as the people who attend it.

**Presence feels like care.** Asking someone to a meeting signals that you value their input. Asking them to read a doc and comment can feel like you are sending them homework. This is especially pronounced with senior stakeholders.

None of these reasons are about the work. They are about social dynamics. And they are the primary driver of meeting overload in most organizations.

### The actual decision criteria

The question is not "is this important enough to discuss?" It is: **does this interaction require real-time back-and-forth to succeed?**

Sync is worth its cost when:

1. **The interaction itself is the output.** Pair programming, a difficult feedback conversation, a brainstorm where ideas build on each other in real time, a negotiation where the back-and-forth is doing the work. Here, the live interaction is not delivering information — it is creating something that the participants could not create alone.

2. **The topic is emotionally sensitive.** Text is a lossy format for emotional nuance. A written message about someone's performance, a difficult piece of feedback, a conversation about someone leaving a project — these are more likely to go wrong in text than in a live conversation where tone is audible and response can be immediate.

3. **Real-time disambiguation is needed.** When the question cannot be well-formed without the answer, and the answer will produce new questions, and those questions will produce new answers, the round-trip latency of async becomes a bottleneck. Debugging a complex system together, working through a design that neither person fully understands yet — these benefit from sync.

4. **Trust and relationship need active investment.** Connection between people is built in synchronous time. A 1:1, a team offsite, a coffee sync — these produce social capital that makes all the async work downstream function better. This is a legitimate use of sync time, but it should be named as such, not disguised as a working meeting.

Async is better when:

1. **The goal is to share information.** An announcement, a status update, a summary of what happened in a meeting someone missed. All of these are better as written artifacts — they can be reviewed at the reader's pace, referenced later, and shared with people who were not in the original audience.

2. **The goal is to gather independent judgment.** When you want to know what each person thinks without social influence, async forces individual thinking before group thinking. A pre-meeting written response to a design doc collects better feedback than the same question asked live, where the first answer anchors everyone else.

3. **The audience is distributed across timezones.** Synchronous meetings require everyone's schedule to align. For a globally distributed team, this alignment is expensive or impossible, and it structurally privileges the timezones that can attend meetings at reasonable hours.

4. **The output is a decision or an artifact that needs a record.** A thread in Slack, a comment on a doc, an RFC with a deadline — these produce a searchable, referenceable record. A meeting's record depends on whoever was taking notes, which is often nobody.

### The hybrid trap

The worst outcome is neither good sync nor good async but a hybrid that is bad at both: the meeting where a document is read aloud, or the meeting that could have been a message but is now forty-five minutes of verbal status delivery. The hybrid trap happens when the facilitator is not sure which mode they want, so they default to sync (it feels safer) while hoping the async artifacts (the doc, the slide deck) will carry the information load. They do not. Live reading of a document is slower and less accurate than silent reading of the same document.

If the output should be a document, write the document first. Then either circulate it for async comment, or bring it to a meeting where everyone has read it and the sync time is used for discussion — not for reading it together.

### The "could this be async" test

For any meeting you are about to schedule or attend, ask:

> If I sent a well-written message or document instead, would the outcome be substantively worse?

If the answer is "no" — the document would produce the same quality of alignment, decision, or feedback — the meeting is not necessary. If the answer is "yes" — the live interaction is genuinely going to produce something the document cannot — the meeting is justified.

A sharper version: **what specifically would happen in this meeting that cannot happen in a document?** If the answer is "we can ask questions in real time" — that is a real answer, sometimes. If the answer is "it just feels more efficient" — that is usually the social bias toward sync, not a functional need.

### Cost-of-delay for async

The main objection to async is speed: a meeting resolves something in an hour that an async thread might take two days to resolve. This is sometimes true. When decision latency is the bottleneck — when blocked engineers are waiting for an answer and the cost of waiting for an async response exceeds the cost of a meeting — sync wins, even if the meeting is not the ideal format.

The discipline is to estimate this cost explicitly rather than assuming it. "We need a quick sync" is usually said without asking: how long would the async version actually take? Would the cost of that delay be material? In many cases, a well-formed question in Slack gets an answer in thirty minutes. In those cases, the hour-long meeting was not faster — it was just more visible.

### The async-first norm

High-performing remote teams (GitLab, Basecamp, and others have documented this publicly) default to async and require a justification for sync, rather than the reverse. This is a culture norm, not just a personal practice. When the default is async, meetings that do happen are higher-quality because they are held for the right reasons, people arrive prepared, and the facilitation expectation is higher.

Setting this norm on a team requires naming it explicitly — "we default to async, and here is what that means for how we communicate" — and modeling it consistently. The first few times you respond to a "can we jump on a call?" with a well-formed written response that resolves the question without the call, you are teaching the norm.

---

## The Workflow

**Step 1: Before scheduling any meeting, answer these questions in writing:**

- What is the specific outcome I need?
- Does achieving it require real-time interaction? Why?
- What would happen if I sent a well-written async message instead?
- Who specifically needs to be there, and what do they need to do in real time that they could not do asynchronously?

**Step 2: If async can serve the purpose, choose the right async format:**

- **Announcement / information share** → Slack message or email with clear subject and TL;DR
- **Request for independent feedback** → shared doc with comment access and a deadline
- **Decision with low controversy** → structured Slack message: context, options, recommendation, respond by [date]
- **Complex proposal needing input** → written RFC with a review period
- **Status update** → written update in a shared channel or doc, not a meeting

**Step 3: If sync is needed, name exactly why in the invite body.**

"We need to sync on X" is not a justification. "We need a live conversation because the decision requires back-and-forth between engineering and product that a doc cannot replicate" is a justification. Writing this forces clarity and gives attendees context that helps them prepare.

**Step 4: After each meeting, ask: would this have worked as async?**

Do this for a month. Track the ones where the answer is "probably yes." You are building calibration.

---

## Produce the Artifact

The handle for this lesson is a **sync/async decision log** for every meeting you own. For each:

```markdown
## Meeting: [name]

**Mode:** Sync / Async / Hybrid (describe)

**Justification for sync (if sync):**
[What specifically happens in real time that cannot happen in a document?]

**Alternative async format (if shifting to async):**
[What would replace this meeting? What format? What cadence?]

**Decision:** Keep as sync / Convert to async / Cancel
```

Do this for every recurring meeting you own. Then, for at least one, actually make the switch — cancel the meeting and replace it with an async process. Note what happens.

---

## Pitfalls

**Pitfall 1: Async as avoidance**

The tell: you default to async on sensitive topics because you are conflict-averse, not because async is genuinely better for the topic.

Fix: emotional conversations, feedback that involves nuance or personal impact, and situations where the relationship is strained — these are the cases where sync is almost always worth it. Apply the async-first norm to information and decisions, not to human dynamics.

---

**Pitfall 2: Async that just moves the meeting into a document**

The tell: you write an RFC, share it, nobody reads it, and you end up having the meeting anyway to explain the document.

Fix: async only works if the artifact is well-enough written that people engage with it. "Here is a doc, please comment" will fail if the doc is unclear, too long, or does not make the decision being requested obvious. Write the async artifact with the same care you would give a meeting agenda. And set a real deadline — "please comment by Thursday" — with the norm that the decision happens whether or not everyone weighs in by then.

---

**Pitfall 3: Declaring async victory prematurely**

The tell: you replace four meetings with async processes, things seem fine for two weeks, and then you discover that a key coordination that was happening informally in those meetings is no longer happening anywhere.

Fix: when converting a meeting to async, explicitly map the functions the meeting was serving — including the informal, social, coordination functions — and ensure each one has a replacement. The standup that you replaced with a Slack thread may have also been the place where two engineers noticed they were blocked on the same thing. That serendipitous coordination needs a new home.

---

**Pitfall 4: Using async for time-sensitive decisions**

The tell: you send an RFC for a decision that needs to be made in four hours, nobody reads it in time, and now you are blocked.

Fix: async has inherent latency. When decision latency is the bottleneck and the cost of delay is real, sync is the right tool. The discipline is to know your decision's time constant before choosing the format. A decision that can absorb two days of latency is an async candidate. A decision that needs to happen before end of day probably is not.

---

## Terms Used

- **Async (asynchronous communication)**: Communication where sender and receiver are not present at the same time — email, Slack, shared docs. Respects schedule autonomy and creates a written record.
- **Sync (synchronous communication)**: Communication where participants are present at the same time. Expensive and powerful; worth its cost when the real-time interaction itself produces the output.
- **RFC (request for comments)**: A structured written proposal shared for input before a decision is made — a formalized version of async design review.
- **Async-first norm**: A team culture in which async is the default mode of communication and sync requires justification, rather than the reverse.
- **Decision latency**: The time between when a decision is needed and when it is made. High decision latency is a legitimate reason to choose sync over async.

---

## Going Deeper

**Read:** Gitlab's Remote Work Handbook (public, free online) has the most thorough practical treatment of async-first culture in a real engineering organization. Their meeting guidelines section is directly applicable.

**Read:** Cal Newport's *A World Without Email* argues for a structural, rather than personal, approach to async communication — useful for understanding why individual discipline is not enough.

**Bridge to L03 — Agendas, Pre-Reads & Desired Outcomes:**

You have decided a meeting is justified. Now you have to design it. L03 covers the work that happens before the meeting starts: writing an agenda that is a contract, not a list; producing pre-reads that actually get read; and writing the desired outcome that tells you whether the meeting succeeded.
