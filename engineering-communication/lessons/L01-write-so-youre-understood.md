# Rung 1 — Write So You're Understood

> **The foundation of engineering communication**: a single message a reader can act on without coming back to ask what you meant.

**Tier:** Beginner  ·  **Lesson handle:** A before/after rewrite of three real messages you sent this week, each restructured to lead with the point, state the ask and deadline, and remove assumed context, with a note on what each original would have cost in clarifying replies.

---

## Intuition

Think about the last time you mailed a physical package. You, the sender, paid for the box, the padding, the postage, and the label. The recipient just opened it. That's the deal: the cost of safe delivery falls on the person sending, not the person receiving.

Written messages work the same way — or they should. Every message you write is a package you're mailing to a busy person who has maybe two minutes at the moment they open it. Their inbox is a loading dock. Dozens of packages arrive per hour. They're not going to unwrap each one carefully, fish around for the actual contents, then go find you to ask what to do with it. They'll set it aside, maybe permanently.

When you write a message that buries its point in paragraph three, when you don't say what you need or by when, when you assume the reader carries the same mental context you do — you're shipping a box full of packing peanuts and making the recipient pay customs fees. You've saved yourself effort at the exact cost of the person you needed to reach. That's the wrong way around.

The good news is that this is a learnable packaging skill. You don't need to become a brilliant writer. You just need to change the order, add a label, and strip the filler. The package arrives intact. The recipient acts. Nobody sends a follow-up asking "wait, what did you need from me?"

This lesson is entirely about that skill: writing one message that a reader can act on without a clarifying round-trip.

---

## What's Actually Happening

### The natural-order trap

When you sit down to write a message, your brain does something completely reasonable: it replays the thinking you just did. You thought through the background, then the problem, then the options, and finally landed on a conclusion. So you write: background, problem, options, conclusion. This is called natural order — it mirrors the sequence of your own reasoning.

It's also one of the most reliable ways to fail your reader.

The reader doesn't need to retrace your thinking. They need your conclusion first so they can decide whether the rest is worth reading, and what frame to put it in. When you lead with three paragraphs of context, the reader has to hold all of it in working memory, unsure what it's building toward. They might stop before they get to the point. Or they read to the end, discover the ask, and now have to scroll back up to re-evaluate the context in light of what you actually wanted. That's double the cognitive work, all of it yours to give, transferred to them.

Reader order is the reverse of natural order: point first, context second, ask and deadline explicit and near the top.

### BLUF — a spectrum, not a rule

BLUF stands for "Bottom Line Up Front." The military developed this as a writing convention for reports and memos, because in high-volume, high-stakes environments, the person at the top of the chain needs the conclusion before they can decide whether to read further. It's a clean, useful concept.

It is not a rigid formula.

Think of lead-with-the-point as a spectrum between two extremes. On one end: you state the conclusion in the first sentence, give context only to the extent the reader needs it to act, and put the ask right after. On the other end: you build toward the conclusion through context, because the reader won't be receptive to the conclusion unless you've walked them there first.

The second approach — context first, conclusion later — is genuinely correct in some situations:

- **Sensitive news.** If you're telling someone their project is being cancelled, leading with "Your project is cancelled" before any context can feel brutal and disrespectful. A sentence or two of grounding helps the reader orient before the hard thing lands.
- **Persuasive asks.** If you need buy-in from someone who will reflexively resist the conclusion, showing the reasoning first can reduce their defensiveness. This is especially true when you're asking for a significant resource commitment or proposing a path that contradicts prior decisions.
- **Relationship-first cultures.** In some organizations, leading coldly with "here's what I need" — without any acknowledgment of the person — reads as aggressive. A brief human line can change the reception of everything that follows.

Even in these cases, don't bury the point so deep it gets lost. The goal is always that the reader finishes the message knowing exactly what's happening and what (if anything) they need to do. Context-first is a technique, not a license to be unclear.

For day-to-day engineering communication — status updates, questions, requests, alerts, summaries — BLUF is almost always right. Lead with the point.

### The ask and the deadline

Every message either expects something from the reader or it doesn't. If it does, you have two jobs: make the ask unmissable, and give the reader a time frame.

"Unmissable" means the ask is explicit, not implicit. "Just wanted to share this" is not an ask. "Looping you in" is not an ask. If you actually need the reader to review something, say "Please review and tell me if I should proceed." If you need approval, say "Can you approve this?" — not "Let me know your thoughts."

The time frame matters equally. "When you get a chance" is not a deadline. It means the reader can always deprioritize your request in favor of anything more urgent, which is usually everything. If you need a response by Thursday at noon, say Thursday at noon. If you need it today, say today. If it genuinely has no deadline, say that explicitly — "no rush, whenever you have five minutes in the next week" is a real deadline, not a non-answer. It tells the reader how to slot it.

These two things — explicit ask, explicit deadline — are the difference between a message that gets acted on and a message that lives in someone's "I'll get to this" folder forever.

### Preempting the obvious follow-up

You can predict, most of the time, the first question your message will generate. Not every question — but the obvious one, the one you'd ask if you received this message cold.

"Can you review this PR?" will generate: "What am I supposed to be looking at? The whole thing or just the auth flow?"

"I found a bug in the payment service." will generate: "Is it in prod? Is it affecting users right now?"

"We need to make a decision about the database migration." will generate: "What are the options and what's the tradeoff?"

If you don't preempt these, you're committing to at least one more round-trip. One reply, one follow-up reply, before anything actually gets done. Depending on time zones and calendar loads, that's hours or a full day of delay. For a single question. Multiply that by the dozens of messages you send in a week.

Find the obvious question. Answer it in the original message. Put the answer where the reader will see it before they start composing the reply — which usually means right after the ask.

### The curse of knowledge

There is a specific cognitive blindspot that makes this hard, and it affects everyone, including experienced engineers. Once you know something deeply, it becomes nearly impossible to remember what it was like not to know it. You forget that the context is invisible to the reader. You write "the thing we discussed last Tuesday" without considering that the person received eleven Slack messages about twelve different things last Tuesday and has no idea which one you mean. You use an internal acronym that has been dissolved so thoroughly into your own thinking that you've stopped noticing it's an acronym at all.

This is the curse of knowledge. You can't see your own assumed context because it doesn't feel like context to you — it feels like the obvious background of the universe.

The antidote is a specific technique: the reread-as-a-stranger pass. After you finish drafting, pause. Then reread the message as if you have never worked on this project, never attended that Tuesday meeting, don't know what the acronym stands for. Ask: what would confuse a person with none of my context? Where would they have to stop and ask a question? Those are the gaps you need to fill.

This pass takes thirty seconds. It is probably the highest-leverage thirty seconds you will spend on any written communication.

### The cost of ambiguity

Ambiguity is not free. It has a specific, calculable cost in time and attention, spread across everyone in the thread.

Consider: you write a vague one-liner. The reader has to decide whether they understood it correctly, decides they're not sure, and writes a clarifying question. You receive that, parse it, write a response. Now the reader has to re-read the original and the clarification together to assemble the full picture. At minimum: four actions, two people, often a day or more of elapsed time.

If the message went to a group — say, a team channel — multiply the "four actions" by everyone who read the original and also had to read the thread to figure out what was going on. A five-person team reading a confusing message and its three-reply clarification thread consumes something like 20 minutes of total attention across the group, for something that could have been handled in a single clear message.

This isn't about being a fastidious editor. It's about respecting the time of the people you depend on. Every ambiguous message is a small tax on the whole team.

### Concision versus completeness

There is a common misunderstanding: "clear writing is short writing." This produces messages that are telegraphic to the point of uselessness. One-liners that leave the reader needing to ask five questions. Bulleted lists with no connective tissue, where the meaning lives in the gaps between bullets.

Short is not the goal. Actionable is the goal.

The right length is: long enough that the reader can act on it without a follow-up, and not one word longer. If the reader needs to know three pieces of context to make sense of your ask, those three pieces belong in the message. If there are ten pieces of context but only three are necessary for the reader's decision, include three.

This means you sometimes need to write longer messages than you'd like to write. It also means you need to cut ruthlessly when you're tempted to include context "just in case" or to demonstrate how thoroughly you understand the situation. The reader doesn't care about your thoroughness. They care about whether they can act.

---

## The Workflow (Copy This)

Use this nine-step process every time you write a message with stakes — a question to a senior engineer, a status update with a blocker, a request to a cross-team partner, anything where an ambiguous reply would cost time.

1. **Draft without editing.** Get everything out. Don't worry about order. Just write what you know and what you need. This is for you.

2. **Find the point.** Read what you wrote. Ask: if this person reads one sentence, what sentence should it be? That's your point. It might be in the middle or at the end of your draft. Mark it.

3. **Move the point to the first sentence.** Rewrite the opening so the point is sentence one. It doesn't have to be beautiful — it just has to be first.

4. **Make the ask explicit and unmissable.** Find where you're asking the reader to do something. If it isn't stated as a direct request, rewrite it as one. Put it in its own sentence or its own paragraph. Don't let it hide at the end of a long clause.

5. **Add the deadline.** Right after the ask: "by end of Thursday," "today if possible, tomorrow is fine otherwise," "no rush — sometime in the next week." Every ask gets a time frame.

6. **Preempt the obvious question.** Read your ask. Ask yourself: what's the first question a reasonable person would have? Answer that question, right there, in the message.

7. **Do the reread-as-a-stranger pass.** Read the full message as someone with no context. Mark every sentence where that stranger would have to stop and ask something. Fix each one.

8. **Cut what the reader doesn't need to act.** Remove background context that isn't required for the reader's decision. Remove sentences that demonstrate your work but don't change the reader's action. Remove qualifiers and hedges that soften the ask to the point of unclarity.

9. **Send.** Don't hold it. A good-enough clear message sent now is worth more than a perfect message composed tomorrow.

---

## Produce the Artifact

The artifact for this lesson is a before/after rewrite of three real messages. Go find three messages you sent in the last week — Slack messages, emails, pull request descriptions, anything. For each one, apply the workflow above and produce a rewrite. Then add a note estimating what the original would have cost in clarifying replies.

Use this template:

```
---
MESSAGE 1
---

ORIGINAL:
[paste the original message verbatim]

WHAT'S WRONG:
- [name the structural problem — buried lede, missing ask, missing deadline, assumed context, etc.]
- [name any additional problems]

REWRITE:
[your restructured version — point first, explicit ask, deadline, assumed context stripped]

COST OF THE ORIGINAL:
[estimate: how many clarifying replies would this have generated? who would have been involved?
e.g., "Likely one reply asking what I needed, one follow-up from me clarifying,
then the actual work starts. Minimum two people, one day of delay."]

---
MESSAGE 2
---

ORIGINAL:
[paste verbatim]

WHAT'S WRONG:
- [...]

REWRITE:
[...]

COST OF THE ORIGINAL:
[...]

---
MESSAGE 3
---

ORIGINAL:
[paste verbatim]

WHAT'S WRONG:
- [...]

REWRITE:
[...]

COST OF THE ORIGINAL:
[...]
```

If you can't find three messages from the last week, use these three prompts as stand-ins and write realistic examples from your own experience:

- A Slack message asking a senior engineer to look at your PR
- An email to a cross-team partner about a dependency that might slip
- A status update in a team channel about a task that's blocked

The rewrite is the artifact. Keep it. When you notice yourself falling back into natural order in future messages, re-read the rewrite. The pattern will start to feel wrong before you finish typing it.

---

## Pitfalls

**Pitfall 1: The buried lede**

The tell: your message reads fine, but the key sentence — the actual point — is somewhere in the middle or at the end, after two or three sentences of setup.

Fix: Find the sentence that contains the real news or the real request. Cut everything before it. Put it first. Then put the context after it, framed as "here's why" or "here's the background." The context reads differently and better once the reader knows where it's going.

---

**Pitfall 2: The context dump**

The tell: you spend the first three paragraphs explaining the full history of a situation before you tell the reader why you're contacting them. By the time you get to the ask, the reader has either stopped reading or lost the thread.

Fix: Ask yourself whether each piece of context is strictly necessary for the reader to respond correctly. If the reader could respond correctly without knowing it, cut it. If they might ask about it, put it in a "background" section after the ask, clearly labeled so the reader can choose to read it or skip it based on whether they need it.

---

**Pitfall 3: The ask-less FYI**

The tell: your message ends without a clear action item, but you actually wanted something — a decision, an approval, a sanity check, acknowledgment that the reader got the information. "Just wanted to flag this" is the classic signature.

Fix: Decide what you want the reader to do. Even if the answer is "nothing, this is just FYI," say that explicitly: "No action needed — just keeping you in the loop." If you actually want something, name it as a direct request.

---

**Pitfall 4: The deadline-less ask**

The tell: "Whenever you get a chance," "No big rush, but..." or no time frame at all. The reader has no way to prioritize your request relative to the dozen other things competing for their attention.

Fix: Give a real time frame, even a loose one. "By Thursday EOD," "sometime this week," "today if you have five minutes" — all of these are actionable. If the deadline is genuinely open, say "no deadline, but sooner is better" so the reader knows they're not holding anything up by deprioritizing it.

---

**Pitfall 5: The wall of text**

The tell: your message is one or two enormous paragraphs with no visual breaks. The reader can't skim it to find the important parts, so they either read all of it carefully (expensive) or skip it entirely (catastrophic).

Fix: Break long messages into short paragraphs with a single idea each. If there are multiple things the reader needs, number them. If there's a key ask, give it its own line. White space is not wasted space — it makes the message scannable, and scannable messages get acted on.

---

**Pitfall 6: The over-terse one-liner**

The tell: you've internalized "be concise" so hard that you've written a message so short it's ambiguous. "LGTM?" on a pull request. "What do you think?" on a design. The reader doesn't know what you're asking them to evaluate or how thoroughly.

Fix: Short is not the goal — actionable is. If the reader needs context to respond, include it. A two-sentence message that takes thirty seconds to understand is better than a six-word message that requires a follow-up.

---

## Terms Used

- **Ask (the request):** The specific action you need the reader to take. A message's ask should be explicit, direct, and near the top — not implied, buried, or left for the reader to infer.

- **BLUF (bottom line up front):** A writing convention where the conclusion or key point leads the message, with supporting context following. Originally from military memo culture; broadly applicable to any written communication where the reader needs the conclusion to determine whether and how to engage with the rest.

- **Burden of understanding:** The cognitive work required to extract meaning from a message. Good writing moves this burden from the reader to the writer — the writer does the work of organizing, sequencing, and clarifying so the reader doesn't have to.

- **Context (assumed vs supplied):** Assumed context is information the writer has but hasn't stated, expecting the reader to bring it themselves. Supplied context is information explicitly included in the message. Good messages supply all context the reader needs to act and assume nothing invisible.

- **Curse of knowledge:** A cognitive blindspot where, once you know something well, you can't reliably remember what it was like not to know it. In writing, this causes you to omit context you consider obvious but that the reader actually needs.

- **Lead with the point:** To put the conclusion, key finding, or main request in the first sentence of a message, rather than building toward it through background and context.

- **Round-trip:** A clarifying exchange that happens because a message was ambiguous — you send, they reply with a question, you reply to the question, and only then does work proceed. Round-trips are expensive because they add latency and split attention across multiple threads.

- **Writing as thinking:** The idea that the act of writing forces clarification of thought — you can't write clearly about something you don't understand clearly. This is a reason to draft first (to think) and then restructure for the reader (to communicate).

- **Audience:** The specific person or people who will receive a message. Different audiences have different context, different stakes, and different things they need to act — good writing is calibrated to the actual audience, not a generic one.

- **Concision:** Expressing what needs to be said with the minimum words that don't sacrifice clarity. Not shortness for its own sake — shortness in service of actionability.

- **Signpost:** A word or phrase that tells the reader what kind of information is coming next, or why it matters. Examples: "Background:", "The ask:", "Why this matters:", "Next steps:". Signposts reduce cognitive load by letting the reader orient before they read.

- **Deadline:** The point in time by which a response or action is needed. Every ask should carry a deadline, explicit or approximate, so the reader can prioritize it correctly.

---

## Going Deeper

**Read:** Any writing on "pyramid principle" style — the idea of leading with the conclusion and using the rest of the document to support it — will deepen the structural thinking behind leading with the point.

**Practice:** Before you send your next ten messages, spend thirty seconds on each doing only the reread-as-a-stranger pass. Don't restructure the whole thing — just ask "where would a stranger stop and ask a question?" Fix those spots. Notice how often the answer is "the first sentence."

**Practice:** Set a recurring five-minute block at the end of the day to find one message you sent that generated a clarifying reply. What was vague? What context did you assume? Rewrite it in your notes. Over a few weeks, your pattern recognition will improve enough that you'll catch these before you send.

**Bridge to Rung 2:** You've learned to write a message that a reader can act on. That's necessary but not sufficient. The next dimension is whether you're writing it in the right *place*. A perfectly clear message sent in the wrong channel — a decision buried in Slack when it should be in a tracked document, a sensitive conversation in a public channel when it should be private, a time-sensitive ask sent by email when the person checks Slack hourly — can fail as completely as a vague one. Rung 2 covers how to choose the channel on purpose: sync vs async, ephemeral vs durable, and why the channel is itself part of the message.
