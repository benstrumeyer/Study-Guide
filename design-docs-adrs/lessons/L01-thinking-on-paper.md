# L01 — Thinking on Paper

> **Writing is the cheapest debugger you have**: a design doc finds the flaws in your plan while they are still a deletable sentence, not a deployed system.

**Tier:** Beginner  ·  **Lesson handle:** A one-page write-up of a decision your team made by talking, plus a list of every question the prose exposed that the conversation skipped.

---

## Intuition

Imagine you are building a model of a complicated piece of furniture — a wardrobe with sliding doors, adjustable shelves, and a hidden drawer — from a bag of parts. Before you open the glue, you lay every piece out on a big table. You hold the left rail next to the right rail and notice they are mirror-images, not identical. You line up the shelf brackets and see you have seven when the design calls for eight. You test-fit the drawer slide and realize it blocks the lower shelf if the shelf sits at standard height. None of these discoveries cost you anything — you have not committed a single drop of glue. The table gave you a low-stakes arena to find the fit problems before they became permanent problems.

Writing a design doc is that tabletop. The act of laying your plan out in full sentences — not bullet fragments, not a verbal sketch, but actual prose that has to parse — forces you to hold the parts next to each other in a way that a twenty-minute hallway chat never does. The conversation felt complete because everyone nodded at the right moments and nobody had to name the thing precisely. The prose does not let you off that easily. It insists: what exactly is the queue? What does it buy you? What happens when it fills? What is the retry behavior? Who owns the dead-letter messages? Each of those questions is a part you have to pick up and examine, and some of them will not fit the way you thought they did.

This is the core reflex the entire guide rests on: **a design doc is a thinking tool first and a communication tool second.** You write it before you build, not to produce an artifact, but to find the things that are wrong with your plan while the cost of finding them is still essentially zero.

---

## What's actually happening

### Conversation is low-resolution by design

Spoken conversation is optimized for speed and social cohesion, not precision. When you say "we'll add a queue between the ingestor and the processor," everyone in the room maps that onto their own mental model of what a queue is, how big it is, what the consumer behavior looks like, and what happens under load. If those mental models differ — and they almost always differ in at least one important dimension — nobody notices, because nobody had to make their model explicit. The nods are agreement on the high-level shape, not on the details. The details are where systems fail.

This is not a failure of intelligence or care. It is just how spoken language works. Ambiguity is the grease that makes conversation flow. "We'll cache that" is a fine thing to say in a meeting. It is a catastrophic thing to leave unresolved in a system that handles payment data.

### Prose has obligations that conversation doesn't

When you write "we will add a queue between the ingestor and the processor," the sentence is not done. A reader who knows nothing else about your system will ask: which queue technology? what are the message schemas? what is the consumer group strategy? what happens when the consumer falls behind? what is the maximum queue depth before we shed load? The sentence opened obligations it has not yet met.

This is not a bug in prose — it is the feature. Each obligation the sentence opens is a question your plan must answer before it is actually a plan. Some of those questions have obvious answers you can state in one line. Some of them reveal that you assumed something that was never actually decided. Some of them expose a genuine tradeoff that the hallway chat glossed over because stopping to discuss it would have made the conversation awkward.

The point is that you would rather surface those questions now, on paper, than later, in a code review where the structural decision is already baked into three services, or — much worse — in an on-call incident at 2 a.m. where the queue you never sized is full and nothing is moving.

### The cost-of-change curve

There is a rough but reliable relationship between how late in the lifecycle you discover a flaw and how much it costs to fix it. The curve is not linear — it is closer to exponential, or at least steeply stepped.

A flaw discovered while writing the plan costs a sentence. You delete the paragraph, reconsider the approach, rewrite it. No code changes hands. No one is blocked. The total cost is the time it took you to notice and revise, plus perhaps a short conversation with a colleague.

The same flaw discovered during implementation costs more. You have scaffolding up. You may have built a service boundary around the wrong abstraction, committed to an interface that other engineers are already writing against, or picked a data model that does not actually accommodate the edge case you just ran into. Fixing it means backing out work, possibly coordinating with other people whose work is now coupled to the decision that turned out to be wrong. The cost is measured in hours or days, not minutes.

The same flaw discovered in production costs more still. Now there is live traffic to protect, possibly live data that was written under the wrong assumption. A fix requires a rollout plan, possibly a migration, possibly a communication to users or stakeholders. If it is a serious enough flaw — a data loss scenario, a security gap, a capacity assumption that did not survive contact with real load — the cost can be enormous.

The design doc is the cheapest possible place to find the flaw. This is not a philosophical claim about documentation being virtuous. It is a purely practical claim about when in the lifecycle it is cheapest to find things that are wrong with your plan.

```mermaid
flowchart LR
    A["Flaw found while writing<br/>(cost: a sentence)"] --> B["Flaw found during implementation<br/>(cost: hours to days, coordination)"]
    B --> C["Flaw found in production<br/>(cost: incidents, migrations, comms)"]
```

*Each stage of discovery is meaningfully more expensive than the last — the curve is steeply stepped, not flat.*

### The spectrum: working doc vs. documentation theater

It is important to be precise about what makes a design doc useful, because there is a failure mode that looks exactly like a design doc but provides none of the benefit. That failure mode is documentation theater.

Documentation theater is a document written after the decision is already made, for the purpose of demonstrating that a process was followed. It has all the sections a design doc should have. It may be quite long. But because it was written after the decision, the author was not using it to think — they were using it to perform. The alternatives section lists two options that were never seriously considered alongside the option that was already chosen. The risks section is reassuring. The open questions section is empty. The document was never going to change anything, because everything was already decided when the first word was typed.

The same artifact — a markdown file with headings, alternatives, and a recommendation — can be either a working doc or documentation theater. The difference is entirely in when and why it was written. A working doc is written before the decision is locked, while uncertainty is still real and questions are still open, by someone who is genuinely using the act of writing to clarify their own thinking. Documentation theater is written after the decision, to satisfy a requirement or protect the author, by someone who already knows what the document will say.

```mermaid
flowchart TD
    Q{"When was this doc written?"}
    Q -->|"Before the decision was locked"| W["Working doc<br/>Uncertainty still real, questions stay open"]
    Q -->|"After the decision was already made"| T["Documentation theater<br/>Alternatives were never real, questions section is empty"]
```

*Same headings, same shape — the difference is entirely whether the writing happened before or after the decision was locked.*

This distinction matters because documentation theater is not just useless — it is actively costly. It takes time to write and time to read. It trains reviewers to skim because they learn that the "alternatives" section never contains genuine alternatives. It gives the appearance of rigor while providing none of the substance. Over time, a culture of documentation theater produces a large corpus of records that nobody trusts, because everyone knows the records describe the world as the author wished it had been deliberated, not as it actually was.

The goal of this lesson — and this guide — is to help you write working docs, not theater.

### Why writing-to-think beats writing-to-perform

When you write to think, you are the first and most important reader of the document. You are not trying to persuade anyone yet. You are trying to find out whether your plan actually holds together. This means you are actively looking for the parts that do not fit, the assumptions you cannot defend, the questions you do not have answers to. You want to find the problems, because finding them on paper is cheap.

When you write to perform, you are writing for an audience you want to impress or satisfy. This flips the incentive. Now the gaps in your plan are embarrassments to hide rather than findings to surface. You write around the hard questions instead of into them. You present the decision as more certain than it was. You make the alternatives look weaker than they were.

The practical tell is what you do when the prose exposes a genuine uncertainty. A working doc author stops, notes the uncertainty explicitly — "open question: we have not decided whether to use a pull or push consumer model; this matters because..." — and either resolves it or flags it for review. A theater doc author writes through the uncertainty, presenting a veneer of confidence that the underlying plan does not support.

The list of questions the prose exposed is not a sign that your thinking was sloppy. It is the entire point of the exercise. A plan that produced no open questions during the writing process was almost certainly not examined thoroughly enough.

---

## The workflow (copy this)

This workflow is designed for the lesson's handle: taking a decision your team already made by talking and writing it up as if you were deciding now. The purpose is to train the reflex of noticing what the prose forces you to name that the conversation left implicit.

**Step 1: Pick the decision.**
Choose a recent decision — made in the last week or two — that your team reached through conversation rather than a written doc. It should be consequential enough that it involved at least two people and some back-and-forth, but small enough that you can describe the outcome in a paragraph. A good example: "we decided to add a caching layer in front of the user-profile service." A less useful example: "we decided to use tabs instead of spaces" (too trivial) or "we decided to rewrite the entire backend" (too large for a first practice).

**Step 2: Write the decision as if you are deciding now.**
Open a blank document. Write in present tense, as if the decision has not yet been made. Write the problem first — what is the pain, who feels it, what does the current state cost? Then write the proposed approach — what will you do, at a high level, and why? Do not look at your notes or Slack history yet. Write from your mental model of the decision.

**Step 3: Watch for the "wait, what about..." moments.**
As you write, you will hit sentences that force a choice you did not consciously make. "We will add a caching layer" — what layer? In front of the database? In front of the service? Both? With what TTL? Invalidation strategy? Every time you hit one of these, do not skip over it. Either answer it in the prose ("we will add an in-memory cache at the service layer with a 60-second TTL and cache-aside invalidation") or note it explicitly as an open question.

**Step 4: Log the questions the writing exposed.**
Keep a running list at the bottom of the document. Every time the prose forces a question you cannot answer — or reveals an assumption you made that might not be true — add it to the list. Don't judge the questions as they arrive. Just collect them.

**Step 5: Compare to what actually happened.**
Now look at your notes, the Slack thread, the pull request description, whatever record exists of how the decision was actually made. For each question your writing exposed: was it addressed somewhere? Was it never addressed? Was it addressed by someone who made a unilateral call without the rest of the team knowing? This comparison is informative in its own right — it shows you where the conversation was thorough and where it relied on implicit agreement.

**Step 6: Reflect on the cost.**
For each open question your writing exposed that was never addressed in the actual decision: what would it cost if that question turns out to matter? Some will be trivial. Some will be non-trivial. The purpose of this step is not to reopen the decision — it is to calibrate your intuition about what the writing found.

```mermaid
flowchart TD
    S1["1. Pick the decision"] --> S2["2. Write it as if deciding now"]
    S2 --> S3["3. Watch for 'wait, what about...' moments"]
    S3 --> S4["4. Log the questions the writing exposed"]
    S4 --> S5["5. Compare to what actually happened"]
    S5 --> S6["6. Reflect on the cost of each unanswered question"]
```

*Steps 3 and 4 are where the exercise earns its keep — everything before and after is setup and reflection.*

---

## Produce the artifact

The artifact for this lesson is a minimal one-pager. Use this template as a starting point. The goal is not to fill every field exhaustively — the goal is to write enough that the prose starts forcing questions, and to capture those questions in the footer.

```markdown
# [Decision Title]

**Date written:** [today's date]
**Status:** [Draft / In Review / Decided]

---

## What we are deciding

[One to three sentences describing the choice in front of us. State it as a real choice, not as
a foregone conclusion. Example: "We need to decide whether to add an in-memory cache at the
user-profile service boundary, and if so, what the invalidation strategy should be."]

## Why this matters now

[Two to five sentences on the pain or forcing function. Who is affected? What does it cost
today? Why is doing nothing not an option (or why might it be)?]

## What we are proposing to do

[A plain-English description of the approach. Not a full design — just enough that a new
engineer on the team could understand what we intend to build and why. Two to five sentences
minimum. Write in complete sentences; resist bullets here, because bullets let you skip the
precision that sentences require.]

## What could go wrong

[Two to five things that could go wrong with the proposed approach. Be honest. Do not write
"risks have been mitigated" — name the actual risks and what, if anything, you would do about
them.]

---

## Questions this writing exposed

[Every "wait, what about..." the act of writing the above forced you to notice.
Write them as questions, not as assertions.

Examples:
- What is the TTL? We said "short" in the meeting but never named a number.
- Who owns the dead-letter queue if messages fail to process?
- We assumed the payload is idempotent — is that actually true for all event types?
- At what queue depth do we start shedding load, and what does shedding look like from the caller's perspective?

An empty list here almost certainly means you did not examine the plan thoroughly enough,
or the decision was genuinely trivial. Be honest about which one it is.]
```

A few notes on using this template:

**The "questions" footer is the most important section.** It is the proof that you were writing to think rather than to perform. A working doc with five real open questions is more valuable than a polished document with none.

**Resist the urge to answer all the questions before finishing.** Part of the exercise is sitting with the incompleteness. The questions you cannot answer are the places where the plan is actually incomplete — that is information worth having.

**Length is not a proxy for quality.** A one-pager that surfaced four genuine open questions is better than four pages that surfaced none. The goal is precision, not volume.

---

## Pitfalls

**Pitfall 1: Writing after deciding**
This is the documentation theater trap. You already know what the decision is, so the writing feels pointless — you are just transcribing what your brain already concluded. The prose will not expose questions because you unconsciously write around them to avoid reopening a settled matter.
*The tell:* The "questions exposed" footer is empty, or the alternatives section contains options that were never seriously considered.
*Fix:* Notice when you are writing in past tense about a decision ("we decided to...") rather than present tense about a choice ("we need to decide..."). If the decision is already made, the most you can do is the Rung 1 exercise: write it up retrospectively and at least let the prose audit the decision for gaps.

**Pitfall 2: Restating the code instead of capturing the decision**
Once implementation is underway, it is tempting to describe the implementation in the doc — the class names, the interface signatures, the sequence of API calls. This is not a design doc; it is a code summary. Code summaries go stale immediately and provide no thinking value.
*The tell:* The doc contains specific function names, variable names, or code snippets. It describes what the system does, not why it was built that way.
*Fix:* Ask yourself: "If we threw away all the code and started over, would this document help us make the same decisions?" If no, you are describing implementation, not capturing a decision.

**Pitfall 3: Gold-plating a trivial decision**
Not every decision earns a written doc. If you spend two hours writing a design doc for a decision that could have been an emoji reaction in Slack, you have created process overhead without commensurate value, and you have trained your team to distrust docs as a bureaucratic burden.
*The tell:* The decision is reversible in an afternoon with no downstream impact. The document is longer than the implementation would be. Nobody will read it.
*Fix:* Ask: "If this turns out to be wrong, how hard is it to undo?" If the answer is "trivially easy," the decision probably does not need a doc. Rung 2 of this guide goes deep on this calibration.

**Pitfall 4: Confusing length with rigor**
A long document feels thorough. It is often not. Length is easy to produce; precision is hard. A five-page doc full of hedged generalities has done less thinking than a one-page doc with three specific, honest claims and two named open questions.
*The tell:* You read it and feel informed but cannot answer a specific question about the decision — what exactly will be built, what constraint is it working within, what would make it wrong.
*Fix:* After writing, ask: "Can a new engineer on this team read this and make a downstream decision without coming back to ask me questions?" If no, the doc is not yet precise enough — and adding more words is not the fix.

**Pitfall 5: Treating the doc as a deliverable rather than a tool**
Some engineers, once they learn that design docs are expected, start writing them for the wrong reason: to show they did the process, not to do the thinking. The doc becomes a deliverable — something to check off — rather than a tool. This is documentation theater by another route.
*The tell:* You feel relief when the doc is "done" rather than when the decision is clear. You measure your work by the existence of the document rather than by what you learned from writing it.
*Fix:* The question to ask is not "did I write the doc?" but "did writing it change what I think, surface a question I did not have before, or reveal a flaw in the plan?" If the answer is no, you were performing, not thinking.

**Pitfall 6: Leaving the "questions exposed" section empty out of embarrassment**
Open questions feel like admissions of incompleteness. Some people clean them up before sharing the doc because they do not want to look like they did not think it through.
*The tell:* The final version of the doc has no open questions, but when you read it honestly, you know there were things you glossed over.
*Fix:* Reframe open questions as a sign of rigor, not sloppiness. An engineer who writes five honest open questions has done more thinking than one who wrote zero — they just found more of the incomplete parts. Surface the questions. That is the point.

---

## Terms used

- **Design doc**: A written record of a decision or plan, produced before or during implementation, used to force precision, surface questions, and communicate intent to stakeholders. In this lesson, it is treated primarily as a thinking tool — the communication value is secondary.

- **Documentation theater**: A document that has the form of a working doc but none of the function — written after the decision is already made, for the purpose of demonstrating that a process was followed rather than to genuinely examine the plan. The alternatives are not real; the risks are reassuring; the open questions are absent.

- **Cost-of-change curve**: The relationship between how late in the lifecycle a flaw is discovered and how much it costs to fix. A flaw found on paper costs a sentence. The same flaw found during implementation costs hours or days. Found in production, it can cost incidents, migrations, and downstream coordination. The curve is not linear — each stage is meaningfully more expensive than the last.

- **Precision-forcing**: The property of writing — as opposed to conversation — that requires the author to name things explicitly, resolve ambiguities, and follow chains of implication to their conclusions. Conversation can proceed on shared nods; prose must be parseable by a reader who holds no shared context with the author.

---

## Going deeper

You can now write to think — you have the reflex. The next question the guide asks is: **which decisions are even worth writing about?**

Not every choice earns a doc. Writing takes time; reading takes time. A practice of documenting everything produces a corpus nobody trusts and a process nobody respects. A practice of documenting nothing means decisions are made in hallway conversations that leave no trace, cannot be revisited, and cannot inform the person who joins the team six months from now.

Rung 2 — *When a Doc Earns Its Cost* — gives you the calibration tool: a small set of questions about irreversibility, reach, and contention that help you decide quickly whether a decision is worth the overhead of a written doc. Once you have both the writing reflex (Rung 1) and the triage reflex (Rung 2), you have the foundation the rest of the guide builds on.

Before moving to Rung 2, one practice worth doing once: take the one-pager you produced for this lesson's handle and share it with whoever was in the original hallway conversation. Walk through the "questions exposed" list together. Notice which questions they find obvious (you have an answer, you just did not know it was a question) and which they find genuinely open (nobody had an answer). That conversation — the one the doc made possible — is the working doc paying its dividend.
