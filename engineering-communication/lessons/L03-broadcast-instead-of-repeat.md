# Broadcast Instead of Repeat

> **The leverage hinge**: Write a thing once, in a durable and findable place, so many people read it on their own time — instead of explaining the same thing five times in five separate conversations.

**Tier:** Novice  ·  **Lesson handle:** One recurring explanation you currently give repeatedly, converted into a single durable broadcast artifact placed somewhere findable, with the link you'll now send instead of re-explaining.

---

## Intuition

Picture a small town before modern communication. If the mayor wants everyone to know the harvest festival has moved to Saturday, she has two options.

Option one: walk door to door. She explains it to the Petersons. She walks to the Garcias. She explains it again. She finds the Nguyens not home and has to come back. By Friday she's made forty trips, said the same words forty times, and a few households still didn't get the message because she ran out of energy before she reached the edge of town.

Option two: she writes it on a single piece of paper and nails it to the notice board at the center of town. The Petersons see it Monday morning. The Garcias see it Tuesday on their way to the market. The Nguyens see it Wednesday. People who move into town on Thursday see it too. She wrote it once. It answered forty households. It is still answering people who weren't even in town when she wrote it.

The notice board is the entire insight of this lesson. Most engineers, especially early in their careers, behave like the door-to-door mayor. They answer Slack messages one by one. They explain the deployment process in every onboarding call. They give the same context about why a service exists every time a new engineer touches it. They answer the same question about the authentication flow this quarter, last quarter, and the quarter before that.

Every one of those explanations feels natural and helpful in the moment. And every one of them disappears the instant the conversation is over. The next person who needs that answer has to find you again.

The notice board does not disappear. It scales without you.

---

## What's actually happening

### Additive versus multiplicative communication

When you explain something to one person, the value of that explanation is one. When you explain it to another person, the value is two. You've done twice the work to get twice the coverage. This is additive. Your output scales linearly with your hours, and your hours are finite.

When you write that explanation down in a place people can find it, something different happens. The value is not two when two people read it — it might be twenty, because three people forwarded the link to coworkers, and someone found it in a search six months later, and it was included in the team onboarding doc. The work you did once keeps compounding. This is multiplicative. The artifact's value grows independently of your time.

This distinction is not abstract. Staff and principal engineers often describe a qualitative shift that happens somewhere in the middle of their careers: they stop being the person with all the context, and start being the person who makes context available to everyone. The mechanism of that shift is almost always writing. Not brilliant writing — just the discipline of writing it down the first time and putting it somewhere people can find it.

The asymmetry is stark. A thirty-minute synchronous explanation, done five times, costs two and a half hours and leaves zero durable record. A thirty-minute write-up, done once and maintained occasionally, costs perhaps forty-five minutes total over its lifetime and serves everyone indefinitely.

### The "third time" trigger

You will not always know, when you explain something the first time, whether it is a recurring question or a one-off. That is fine. The first explanation is often exploratory — you are working out how to say it, whether your own understanding is solid, what the questioner actually needs.

By the second time, you have a signal. The same question has come from a different person or a different context. Your explanation is getting cleaner; you probably have a mental draft.

The third time is the trigger. If you have explained the same thing three times, you will explain it ten more times. The question is structural — it will keep arising because the answer is not findable. Every minute you spend explaining it a fourth, fifth, and sixth time is a minute you didn't spend writing it once and pointing people to it forever.

"I've said this three times" is not a complaint. It is data. It means there is a structural gap: people need this answer, and it does not exist in a durable, findable form. You are the person who noticed the gap. You are probably the right person to fill it.

### Canonical artifacts: what you're actually building

"Broadcast" is not a single format. It is a posture — writing for an audience of many rather than an audience of one. The canonical forms it takes in engineering work are:

**The status update.** Stakeholders have a recurring need: is the work on track? Are there risks? What decisions are needed from them? The answer to those questions should not require a meeting or a Slack thread. A well-structured status update, posted to the same place on a predictable cadence, is a broadcast. Everyone who needs it reads it when they need it. Nobody has to ask.

**The PR or change description.** Every pull request is a broadcast to future readers: the reviewer today, the engineer who bisects this commit in eight months, the team member who wonders why this behavior exists. The description should carry the *why*, not just the *what*. "Fixed the auth bug" is not a broadcast; it is a label. "The session token was not being invalidated on password reset because the logout handler was not called from that path — this adds the explicit invalidation call" is a broadcast. Future-you will thank you.

**The canonical answer.** Some questions recur for structural reasons: a confusing API boundary, an unintuitive deployment step, a legacy behavior with a non-obvious rationale. The canonical answer lives in a doc, a wiki page, a team FAQ, a README section — somewhere durable and linkable. When the question comes up again, you send the link. You do not re-explain.

**The decision record.** A decision was made. People will wonder why. The decision record is the broadcast to that future audience: here is what we decided, here is why, here are the alternatives we considered and why we set them aside. It closes the loop permanently.

### Findability is half the leverage

Here is the failure mode that nullifies everything in the previous section: you write a perfectly clear, thorough explanation, and you put it in a place no one will ever find.

An answer buried in a scrolling Slack thread has a conversation's reach. Someone might find it if they search exactly the right terms, but the odds are against them. More likely, the next person to have the same question will ask again because they did not know there was an answer, or they searched and it did not come up, or they found a thread that looked relevant and couldn't tell which message was the actual answer.

Findability requires deliberate choices:

- **Title the artifact clearly.** "Notes from Thursday" is not findable. "How we handle session invalidation on password reset" is findable.
- **Put it where people look.** If your team keeps technical decisions in a specific wiki space, that is where the decision record goes. If onboarding questions tend to get asked in a specific channel, the answer to recurring onboarding questions goes in a doc linked from that channel's topic.
- **Link to it proactively.** After you post the broadcast, share the link in the relevant channels. Pin it if appropriate. Add it to the onboarding doc if it belongs there. The broadcast's reach is partly a function of how widely you distribute the first link.
- **Make it searchable.** Use the words people will search for, not only the words that are technically precise. If engineers call a thing "the old auth service" even though its formal name is "LegacyIdentityProvider," your document should contain both.

A perfectly written artifact in the wrong place — or a perfectly written artifact that no one was ever told exists — provides approximately zero leverage. Findability is not a nice-to-have. It is load-bearing.

### Why synchronous explanation feels faster and is a trap

There is a real reason engineers default to the one-on-one explanation: it feels faster. You know the answer. Someone is asking. You tell them. Three minutes, done.

This feeling is correct in the narrow frame. For this person, right now, explaining verbally is faster than sitting down to write something. The problem is that the narrow frame is a lie.

What you are actually doing is deferring the cost to other people and to future-you. You paid three minutes. The next person who has the same question will also pay three minutes of their time and three minutes of yours. The person after that pays again. The person who has the question at 11pm when you are asleep pays much more — they either block, or they spend twenty minutes trying to piece together an answer from scattered Slack threads.

The synchronous explanation also carries a hidden assumption: that you will always be available, that the answer only needs to travel to people who have direct access to you, and that your context will never need to survive your departure from the team. All three assumptions are wrong.

Writing it down is an upfront investment for a compounding return. The math is almost always favorable by the third instance. The trap is that the upfront cost is visible and the compounding return is invisible until you look for it.

### The unread-broadcast failure mode

There is a failure mode on the other side: the broadcast that exists but is never read.

An update that is five paragraphs of unbroken narrative, written for an audience of one with assumed context, is not a broadcast — it is a diary entry that happened to be posted publicly. A design doc that buries the decision in paragraph seven after six paragraphs of background is not findable even to someone who found the document.

Rung 1 of this guide covered writing a message a reader can act on without a clarifying round-trip. That principle matters even more when you are not present to clarify. When you send someone a link instead of explaining in person, the artifact has to do the work of the explanation entirely on its own. There is no "does that make sense?" at the end. There is no following up on the confused look.

This means broadcasts require more care about structure, not less. The status update needs headers: *Progress*, *Risks*, *Asks*, *Next*. The canonical answer needs the question stated explicitly at the top, not assumed. The PR description needs the *why* in the first three lines, not buried in a comment thread. Skimmability is not laziness on the part of your readers — it is the realistic recognition that most people reading your broadcast will be doing so while partially distracted, time-boxed, or scanning for the specific thing they need.

Write for the skim. Lead with the point. Use headers. Put the ask up front. Dense, unstructured broadcasts are worth exactly as much as no broadcast at all.

### The status update as the canonical broadcast form

The status update deserves special attention because it is the highest-leverage recurring broadcast for most engineers, and also the most commonly done wrong.

Stakeholders — your manager, adjacent teams, the people who depend on your work — have a recurring information need. They need to know: is this on track? Are there surprises? Is anything blocking? What do you need from them? What happens next?

What they do not need: a narrative account of everything that happened this week. A detailed technical explanation of the implementation. A summary of the meetings you attended. An account of how hard the problem turned out to be.

The difference is orientation. A diary entry describes what happened to the writer. A status update delivers what the reader needs. Those are different documents.

A skeletal status update that serves stakeholders well has four parts:

1. **Progress** — what moved since the last update. Specific, concrete, tied to the thing you are building.
2. **Risks** — anything that could affect the timeline or outcome. Named explicitly, not buried in hedged language.
3. **Asks** — decisions or actions you need from the reader. Explicit, with deadlines if relevant.
4. **Next** — what you expect to happen before the next update.

That is it. It should be readable in two minutes. It should not require the reader to have been in any particular meeting to understand it. It should tell them everything they need to know and nothing they do not.

A status update in this form, posted on a predictable cadence to a shared channel or document, eliminates a large category of "just checking in" messages, alignment meetings, and escalations-that-wouldn't-have-been-necessary-if-people-had-known. It is one of the highest-return writing habits an engineer can build.

---

## The workflow (copy this)

This is the repeatable loop for converting a recurring explanation into a durable broadcast.

**Step 1: Notice the repeat.**
The moment you find yourself explaining something you have explained before — the same concept, the same context, the same answer — flag it mentally. You do not have to stop and write immediately. But name it: "This is a recurrence."

**Step 2: Check whether an artifact already exists.**
Before writing from scratch, spend two minutes looking. Does a doc already exist that covers this? Is there an existing FAQ, README section, or wiki page you could update or link to? Creating a second canonical answer to the same question is often worse than having no canonical answer, because now there are two possibly-divergent sources and neither one is authoritative.

**Step 3: Write it once, well.**
Draft the artifact. Aim for the minimum structure that makes it usable to someone who was not in the room when you learned this. State the question explicitly at the top. Lead with the answer, not the background. Use headers if it covers more than one thing. Keep it as short as the content allows — but no shorter. Apply Rung 1 principles: lead with the point, supply the context the reader needs, do not assume they share your background.

**Step 4: Place it findably.**
Choose the right home. If it is a decision, it belongs in the decision log. If it is a process answer, it belongs in the team runbook or wiki. If it is a recurring onboarding question, it belongs in the onboarding doc. If you are not sure where it goes, pick the most obvious place and note the location somewhere visible so you can link to it later.

**Step 5: Share the link, not the explanation.**
When you finish writing, post the link to the relevant channel or thread. Write one sentence of context: "I've been getting questions about X — wrote up the canonical answer here: [link]." Do not re-explain the content in the post. The point is that the artifact does the explaining now.

**Step 6: Send the link, not the explanation, going forward.**
The next time someone asks, send the link. Add a sentence of warmth if appropriate — "Good question, wrote this up a while back" — but do not re-explain from scratch. This is the step most engineers skip, because it can feel brusque. It is not brusque; it is respectful of the questioner's ability to read. If the document does not answer their question, they will say so, and you will learn what needs to be added.

**Step 7: Update in place.**
When the answer changes — when the process is updated, when the decision is revisited, when the API changes — update the artifact. Do not write a new doc and leave the old one to become stale. Update the existing one, note the change at the top if it is significant ("Updated June 2026: the deployment process now requires an approval step"), and re-share the link if the change is consequential. The artifact is a living document, not a historical record.

---

## Produce the artifact

Use this template to convert a recurring explanation into a durable broadcast. Copy the structure; fill it with your own content.

```markdown
# [Descriptive title that matches what people would search for]

> **Last updated:** [Date]  ·  **Owner:** [Your name]  ·  **Location:** [Where to find this]

## The question this answers

[State the question explicitly, in the words people actually ask it — not the technically
precise version, the version people type into Slack at 3pm.]

## The answer

[Lead with the answer. One to three sentences. Do not make the reader wade through
background before they get the thing they came for.]

## Background / why

[Now the context. Why is the answer what it is? What decision was made, and why?
What would someone get wrong if they only knew the answer and not the rationale?]

## Step-by-step (if applicable)

1. [First concrete step]
2. [Second concrete step]
3. [...]

## What to do if this doesn't work

[Common failure modes and how to handle them. One to three bullets.]

## Related

- [Link to related doc 1]
- [Link to related doc 2]
- [Decision record if one exists]
```

---

And for the status update specifically, use this skeleton. It should take fifteen minutes to write and two minutes to read:

```markdown
# Status Update — [Project/Area Name] — [Date]

## Progress
- [Concrete thing completed or moved since last update]
- [Another concrete thing]

## Risks
- [Named risk — specific, not hedged. "The third-party API rate limits may block
  us from completing the import by end of week" not "There are some concerns
  around timing."]

## Asks
- [Specific request, addressed to a person or role, with a deadline if relevant.
  "Need @manager to decide on the rollout approach by Thursday so we can proceed."]

## Next
- [What you expect to happen before the next update]
- [Expected completion date for the current milestone, if known]
```

---

## Pitfalls

**Pitfall 1: The synchronous reflex — "it's faster to just explain it"**
The tell: you find yourself saying the same thing for the third time and still thinking "I'll just tell them quickly." The math feels right in the moment — three minutes is less than thirty — and you skip the write-up.
Fix: reframe the accounting. The question is not "is explaining this faster than writing it up right now?" The question is "how many more times will I explain this if I don't write it up?" If the answer is more than two, writing wins. The short-term cost of writing is almost always recovered by the second or third future explanation you will never have to give.

**Pitfall 2: The unfindable artifact**
The tell: you wrote it down. You know you wrote it down. But when someone asks the question again, neither you nor they can locate it. The document exists; the leverage does not.
Fix: findability is a first-class concern, not an afterthought. Before you post the link the first time, ask: "If I searched for this in six months, what would I type?" Make sure those words are in the title and the first paragraph. Post the link in a place that is itself durable — a pinned channel message, the team wiki, the onboarding doc — not just a one-time mention in a thread.

**Pitfall 3: Write-once, never-update rot**
The tell: you wrote a canonical answer eighteen months ago. It was accurate then. Three things have changed since and the document now gives wrong answers, but it still shows up when people search. Engineers follow the stale instructions and then have to be rescued.
Fix: own the document you create. When you know something has changed, update it before someone gets burned. Add the date of last review. If you are leaving the team, explicitly hand off ownership of the documents you maintain. A document without an owner will rot; a document with an owner who checks it occasionally stays accurate for years.

**Pitfall 4: The dense, unreadable broadcast**
The tell: you wrote it, you shared it, you can point to it. But no one reads it. People still ask the question because skimming the document does not yield the answer quickly enough. Or they read it and come back with questions that the document should have answered.
Fix: reread your draft before posting as if you are someone who is vaguely interested but slightly time-pressed. If the answer is not in the first three lines, move it there. Add headers. Break up long paragraphs. State the question explicitly at the top. A well-structured five-hundred-word document is worth more than a thorough two-thousand-word one that no one finishes reading.

**Pitfall 5: The broadcast nobody was told exists**
The tell: you wrote a thorough document, placed it in the right location, and then... nothing. People keep asking. You point them to the doc and they say they had no idea it was there.
Fix: publication requires distribution. Writing the artifact is the first step; broadcasting the broadcast is the second. Post the link in the relevant channel when you publish it. Add it to the onboarding doc if it is relevant to new team members. Mention it in the next team meeting. Pin it somewhere visible. The document's initial reach is a function of how loudly you announced it — and that announcement does not have to be loud, just placed correctly.

**Pitfall 6: Two canonical sources for the same question**
The tell: someone links you a document that answers the question you just asked about — but it contradicts a different document someone else linked to last month. Now you have two authoritative-looking sources and no way to tell which is correct.
Fix: before writing a new document, spend two minutes looking for an existing one. If one exists and is mostly accurate, update it rather than writing a new one. If one exists and is badly out of date, update it in place and note the revision history at the top. The goal is one authoritative source per question, clearly owned, clearly located.

---

## Terms used

**Asynchronous communication** — Exchange that does not require both parties to be present at the same time. A document, email, or recorded update is async; a meeting or live Slack conversation is sync.

**Broadcast** — A message written for an audience of many, posted once in a durable and findable place, intended to be read on the reader's own schedule rather than delivered in real-time.

**Canonical source** — The single, authoritative location for a piece of information. When there is a canonical source, that is where updates happen, and everything else points to it rather than duplicating it.

**Cadence** — A regular, predictable rhythm for communication. A weekly status update has a cadence; an irregular one-off explanation does not.

**Durable vs ephemeral** — Durable communication persists and remains findable after the moment of posting (a wiki page, a doc). Ephemeral communication fades from practical accessibility quickly (a Slack message in a scrolling channel, a verbal explanation).

**Findability** — The likelihood that someone who needs an artifact will be able to locate it without already knowing where it is. A function of title clarity, placement, linking, and searchable language.

**Force multiplier** — Something that lets you accomplish more than your individual effort would produce. A durable broadcast is a force multiplier because it carries your explanation further than you could carry it yourself.

**Leverage (additive vs multiplicative)** — Additive leverage: your output scales linearly with your effort (explain once = one person served). Multiplicative leverage: your output compounds beyond your direct effort (write once = many people served over time).

**Living document** — A document that is maintained and updated as the underlying reality changes, as opposed to a snapshot that is accurate at the moment of writing but left to go stale.

**Round-trip** — The back-and-forth required when an initial communication is insufficient: the recipient asks a clarifying question, the sender answers, possibly repeating. Broadcasts eliminate round-trips for the most common questions.

**Shared context** — A body of background knowledge, decisions, and assumptions that a group holds in common, enabling communication without starting from scratch. Broadcasts build shared context scalably.

**Signpost** — A brief pointer that tells readers where to find something, or orients them within a document ("the next section covers X; if you only need Y, skip to section 3").

**Stale documentation** — A document that was accurate when written but no longer reflects current reality. Stale docs are often worse than no doc because they are found and trusted.

**Status update** — A structured, recurring broadcast that tells stakeholders what has progressed, what risks exist, what is needed, and what comes next. Structured to be read in two minutes; not a narrative diary.

**Stakeholder** — Anyone with a legitimate interest in the outcome or progress of a piece of work — a manager, an adjacent team, a depending service owner, an executive sponsor.

**Synchronous communication** — Exchange that requires both parties to be present at the same time. Highest bandwidth; zero durability; highest opportunity cost.

**Working in the open** — The practice of making work, decisions, and reasoning visible by default — in shared channels, public documents, searchable threads — so people who need the information can find it without asking.

---

## Going deeper

**Read:**
- Go back to Rung 1 (Write So You're Understood) and re-read it specifically with the broadcast framing in mind: now the reader is not one person in front of you, but someone who finds your document six months from now with no way to ask a follow-up. Every Rung 1 principle — lead with the point, supply context, name the ask — applies here with more force.
- Think about the documents you have found most useful in your own work. Notice what they have in common structurally. Title, lead, headers, concrete asks. That is the form working.

**Practice:**
- Identify one question you have answered at least twice in the last month. Write the canonical answer this week. Place it where future askers will find it. The next time the question comes, send the link.
- Write one status update for a current project using the four-part skeleton (Progress / Risks / Asks / Next). Show it to the stakeholder you would normally ping for a sync. Ask if it covers what they need.
- For one week, before explaining anything in Slack, ask yourself: "Has someone asked this before?" If yes, write it up before answering. You will be surprised how often the answer is yes.

**Bridge to Rung 4 — Run a Meeting Worth Holding:**
This lesson is about making documents do work that conversations were doing inefficiently. Rung 4 takes the inverse problem: meetings that are happening but should be documents. Once you internalize broadcast-instead-of-repeat, you start to see that the majority of status meetings, update syncs, and "alignment calls" are actually broadcast problems wearing a meeting costume. A meeting is the most expensive communication channel available — it requires everyone to be synchronous, it disappears when it ends, and it scales to exactly the number of people in the room. Rung 4 teaches you to evaluate whether a meeting earns that cost — and what to do when it does not.
