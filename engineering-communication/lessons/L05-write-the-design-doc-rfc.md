# L05 — Write the Design Doc / RFC

> **The highest-leverage broadcast**: a document that aligns people who weren't in the room, surfaces disagreement while change is still cheap, and leaves a decision record that survives reorgs.

**Tier:** Intermediate  ·  **Lesson handle:** A design doc or RFC for a real decision, structured as problem framing → criteria → options as tradeoffs → explicit non-goals → recommendation → open questions, circulated to at least two reviewers and driven to a recorded decision.

---

## Intuition

Imagine a pilot who has a destination, a rough idea of the weather, and a strong feeling about the best route — and decides to figure it out in the air. She lifts off, picks a heading, and discovers three hours in that the route crosses restricted airspace, the fuel load doesn't reach the alternate airport, and her co-pilot had a completely different destination in mind.

Contrast that with filing a flight plan before takeoff. The plan takes twenty minutes to write. Air traffic control spots the restricted airspace immediately. The co-pilot reads it and flags that the fuel calculations assumed a tailwind that the forecast doesn't support. The dispatcher notes that the "destination" is actually two airports with the same city name. All of this costs nothing — a few exchanges on the ground, a revised plan, a second look. In the air, each of those corrections would have cost hours, fuel, credibility, and possibly the aircraft.

A design doc is a flight plan filed before you build anything. The analogy is almost embarrassingly direct. The doc is cheap to revise because nothing is built yet. The review process is the ground crew reading it. Every blocking comment caught in review is a course correction that costs a paragraph instead of a sprint. Every assumption surfaced in the "open questions" section is a hole in the map you found before you flew into it.

What makes the flight plan metaphor worth holding onto is the thing it reveals about timing. The plan is not filed because regulations require it (though they might). It is filed because the cost of discovering a mistake is strictly a function of when you discover it. On paper: pennies. In code review: dollars. In production: thousands. The design doc is a deliberate act of moving discovery as far left as possible — into the phase where everything is still words on a screen.

There is one more thing the flight plan captures: it is a shared artifact. Not just for the pilot, but for everyone whose job is affected by the flight. The co-pilot, the dispatcher, the fuel crew, the receiving airport. The design doc serves the same function in software — it creates shared context across people who have different vantage points, different constraints, and different reasons to care. Writing it is not a bureaucratic obligation. It is the act of coordination made durable.

---

## What's actually happening

### The doc as thinking instrument first, record second

Most engineers instinctively treat a design doc as something you write after you know what you're going to do — a formality you perform before getting the sign-off to proceed. This gets the purpose exactly backwards.

The design doc's first job is to make you understand your own proposal. Writing forces a kind of clarity that talking never does. In a conversation, you can gesture. You can say "you know, the cache layer" and your listener nods, and both of you imagine slightly different things, and neither of you notices. In writing, there is no gesture. You have to say exactly what you mean, and the act of saying it exactly is the act of discovering whether you actually mean it.

Engineers regularly start writing a design doc with a clear proposal in mind and finish writing it with a different proposal — not because someone argued them out of it, but because writing the problem statement revealed that the problem they thought they were solving was actually a symptom of a different problem. Or because writing out the options forced them to articulate the tradeoff they had been avoiding. The writing did the thinking.

This means the design doc process should feel a little uncomfortable. If you write it start to finish without changing your mind about anything, you probably wrote a justification for a decision you already made, not a genuine inquiry into what the right decision is. That distinction matters enormously, and we will return to it.

### Problem framing before solution

The most common failure mode in design docs is a document that begins with "We will build X" rather than "We have problem Y." This is not a stylistic quibble. It is a structural error that makes the rest of the document worse.

When the document opens with a solution, the framing of every subsequent section is pulled toward justifying that solution. The options section becomes a comparison where one option is clearly the winner and the others are strawmen. The criteria section is written to match the solution the author already chose. The review degrades into the author defending the proposal against critics, rather than a group of people genuinely interrogating whether the problem is real and whether the proposed solution is the best one.

When the document opens with the problem, something different happens. Reviewers who don't know about the problem yet get the chance to decide whether they think it's real, whether the stated scope is right, and whether the framing captures what actually needs solving. A reviewer might say "I don't think the bottleneck is where you think it is" — and that is enormously valuable feedback that can only happen if the problem is stated separately from the solution. A reviewer who reads "We will do X" cannot respond with "I'm not sure that's the bottleneck" because the question of the bottleneck was never opened.

Spend disproportionate effort on the problem framing section. Write it as if someone who has never heard of this problem will read it and needs to understand why it matters, what it costs not to solve it, and what "solved" actually looks like. That person exists — they are called "everyone who joins the team after you write this doc."

### Decision criteria stated up front

After the problem, but before the options, name what makes a good answer. These are the criteria by which options will be judged.

This step feels bureaucratic until you try to run a review without it. When criteria are unstated, every reviewer brings their own implicit criteria, and the discussion consists of people talking past each other because they are optimizing for different things. One reviewer thinks operational complexity is the dominant concern. Another thinks developer experience is paramount. A third is silently worried about the six-month cost, not the implementation cost. None of them say this out loud because it has not been established that criteria need to be discussed. The result is a review that generates a lot of heat and not much light.

When criteria are stated explicitly — "we will judge options on: (1) operational burden on the on-call rotation, (2) migration path for existing data, (3) time to implement, with (1) weighted most heavily" — something important happens. Reviewers can disagree with the criteria before arguing about the options. That is a much more productive disagreement to have. If a reviewer believes developer experience should outrank operational burden, they can say so, and the group can decide. Once the criteria are agreed upon, evaluating options becomes almost mechanical.

Criteria also protect you from the most common review dynamic: the reviewer who blocks on a concern the author silently considered and rejected. When criteria are explicit, a reviewer who raises an unlisted concern is implicitly proposing a criterion change, not just a technical objection. That is a clearer conversation.

### Options as defended tradeoffs, not a verdict

The options section is where most design docs break down. The typical failure looks like this: there is one real option, which is the author's proposal, and there are one or two perfunctory alternatives listed to give the appearance of deliberation. The alternatives are described briefly and dismissed quickly. The conclusion is foregone.

This is the "verdict disguised as options" failure, and reviewers can smell it from the opening sentence of the alternatives. It transforms the review into theater: everyone knows the decision is made, and the document is cover.

The genuine alternative is to treat options as defended tradeoffs. "Defended" means you make the strongest honest case for each option — not a strawman, not a perfunctory listing, but the real argument a rational person would make for choosing it. "Tradeoffs" means you name what each option costs, not just what it gains. No option is all upside. If you cannot find the downside of your recommended option, you have not thought hard enough.

Always include the do-nothing option, the buy-vs-build option, and the defer option where any of them are genuinely plausible. The do-nothing option forces you to be explicit about what the cost of inaction is — which is sometimes zero, in which case your proposal needs reexamination. The defer option forces you to think about whether this problem actually needs solving now, or whether solving it now forecloses options you will want later.

Your recommendation belongs in this section, stated clearly: "I recommend Option B. Here is what we give up by not choosing Option A, and here is why I believe that tradeoff is worth making." The recommendation is not a conclusion that emerges inevitably from the options. It is a judgment call, and you are accountable for it. Own it.

### Explicit non-goals

Non-goals are the scope boundary of the document, stated affirmatively. They are not things you forgot to include. They are things you thought about, considered, and consciously decided are outside scope for this proposal — along with a brief note on why.

Non-goals serve two purposes. The first is to prevent the review from sprawling into territory the document was never meant to cover. Without them, a reviewer might spend their review energy on "but what about the mobile client?" — a perfectly valid concern that is simply not on the table for this decision. Non-goals let you say "out of scope, see [this other doc or workstream]" rather than defending your omission as if it were an oversight.

The second purpose is harder to see but more important: non-goals are a credibility signal. A document with a clear, thoughtful non-goals section tells reviewers that the author knows where the edges of the problem are and has made deliberate choices about them. This is different from an author who simply forgot about the mobile client. The reviewer can engage more confidently because they know the boundary is intentional and considered.

Write non-goals as complete thoughts, not just labels. "Non-goal: mobile client" is weaker than "Non-goal: changes to the mobile client API — this doc proposes changes to the server-side storage layer only; mobile API compatibility is preserved and any mobile-side work is tracked separately." The second version tells reviewers exactly what they need to know to stop worrying about that dimension.

### The recommendation and the rationale for a future reader

The recommendation section should be written for two audiences simultaneously: the reviewers who are reading it now, and the engineer who will read this document in eight months trying to understand why the system is the way it is.

For current reviewers, the recommendation should be clear, justified against the stated criteria, and honest about what it gives up. State the tradeoff you are accepting explicitly. "We are choosing Option B, which means accepting higher operational complexity in exchange for a significantly simpler migration path. Given that our on-call rotation is already stretched, we believe the migration path matters more right now."

For the future reader, the recommendation section is a decision record. They will not remember the conversation that accompanied the review. They will not know which concerns were raised and resolved. What they will have is this document. Write the rationale with enough specificity that the decision is legible without context. "This was the obvious choice" is not legible. "We prioritized migration simplicity because the team's on-call capacity was a binding constraint in Q2 and a complex migration would have required dedicated staffing we did not have" is legible.

### Open questions

An open questions section is a mark of intellectual honesty. It says: here is what I do not yet know, and here is where I am inviting specific help.

Open questions are not admissions of failure. They are an invitation. A reviewer who reads an open question section and sees their exact domain of expertise listed will engage with that question in a way they would not have if the question were simply unaddressed. Naming what you do not know attracts the people who do know it.

Open questions also protect the recommendation. If a question is genuinely open — if the answer could change the recommendation — say so explicitly. "If the answer to Q3 is X, we should reconsider Option A." This tells reviewers that their response to Q3 actually matters, and that the review is not theater.

### The post-hoc justification trap

This is the most important pitfall and deserves its own treatment.

A genuine design doc is an inquiry. The author has a strong hypothesis, writes it down, subjects it to review, and is willing to have that hypothesis overturned or modified by what reviewers say. The document is the thinking, not the justification.

A post-hoc justification is a document written after the decision is already emotionally or politically committed to, with the goal of generating cover for a conclusion that was reached by other means. The document looks like a design doc from the outside. It has a problem statement, options, a recommendation. But the options section has a winner that was never in doubt. The criteria were written to favor the predetermined conclusion. Review comments that threaten the conclusion are deflected rather than incorporated.

The cost of the post-hoc justification is high. It wastes reviewers' time and goodwill. It trains people to stop engaging seriously with review requests. It surfaces problems later — in code review, in production, in the post-mortem — that would have been cheap to catch in the doc. And it degrades the doc corpus: a corpus full of foregone-conclusion docs stops being useful for institutional learning because the reasoning recorded is not the real reasoning.

The test: would you actually change the recommendation if a reviewer made a strong enough argument? If the honest answer is no, you are writing a justification. The honest thing to do in that case is to say so directly — "we have decided to do X, here is why" — rather than wrapping it in the form of an inquiry.

### Running the review

Writing the document is half the job. Running the review is the other half.

**Invite the right people, explicitly.** Do not post a link in a Slack channel and hope the right eyes find it. Identify the people whose concern domain intersects with this decision — the team who owns adjacent infrastructure, the on-call who will carry the operational weight, the security or data reviewer if applicable — and send it to them directly with a clear ask.

**Set a deadline.** A document without a review deadline will drift. Reviewers have other things to do. "Let me know what you think" is not a deadline. "Please review by end of day Thursday so we can meet Friday to close on the decision" is a deadline. The deadline should give reviewers enough time to actually read and think — two days is usually the minimum for a substantive doc, a week is generous — but it should be real and you should hold to it.

**Distinguish blocking from suggestion.** Not every comment has equal weight. A reviewer who says "I think we should call this function 'processPayload' instead of 'handleData'" is making a suggestion. A reviewer who says "this approach doesn't account for the eventual consistency window and we had a P0 incident because of that last year" is blocking. Ask reviewers to tag their comments explicitly if your team culture supports it, or do the tagging yourself when you triage responses. Conflating blocking concerns with stylistic preferences is how reviews become unmanageable.

**Close with a recorded decision.** The review is not over when the comments stop. It is over when a decision is recorded: what was decided, who decided it, what was considered and explicitly deferred or rejected, and what the next step is. This can be a sentence at the top of the doc, an addendum section, or an entry in a decision log. The format matters less than the fact that it exists and is durable.

**The doc-that-dies-in-limbo failure.** A design doc that receives feedback, generates discussion, and then goes cold without a recorded decision is sometimes worse than no doc at all. It creates the illusion of a process without the substance of one. Future readers find a doc full of unresolved comments and no conclusion. Teams build on ambiguous foundations. Name a decision-maker before the review starts — a single person whose job is to synthesize the feedback and make the call — and hold them accountable for closing.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> InReview: circulated to reviewers
    InReview --> Decided: decision recorded
    InReview --> Limbo: feedback stops,<br/>no decision made
    Limbo --> Decided: decision-maker<br/>forces closure
    Decided --> [*]
```
*A doc stuck in Limbo has all the cost of review and none of the alignment.*

### ADR vs RFC vs design doc

These terms are used inconsistently across organizations, so any specific definition is provisional. That said, some qualitative distinctions tend to hold.

An Architecture Decision Record (ADR) is typically short — sometimes a page or less — and captures a single, specific decision in a standardized format. It is written after the decision is made, as a record of the context, the decision, and the consequences. The ADR's primary audience is the future: engineers who need to understand why the system is built the way it is.

A Request for Comments (RFC) is typically heavier than an ADR and is written before the decision is made. The "request for comments" framing signals that the document is explicitly soliciting input — it is an inquiry, not a record. RFCs tend to be used for changes with broader organizational impact, or where the author genuinely does not know the answer and wants the community's help finding it.

A design doc sits between these: heavier than an ADR, more bounded than an RFC. It is written before implementation, contains a recommendation, and is reviewed by a defined set of stakeholders rather than the whole organization. Most day-to-day technical decisions at the intermediate engineer level take the design doc form.

Your organization may use these terms differently, and that is fine. The underlying practice — framing the problem, laying out options, driving to a recorded decision — is what matters. The label is secondary.

---

## The workflow (copy this)

Use this sequence for every non-trivial technical decision.

**Step 1: Confirm the doc is warranted.**
A design doc is appropriate when the decision: (a) affects more than one person's work, (b) has more than one viable path, or (c) cannot easily be reversed. If none of these apply, a direct message or a short Slack note is enough. Do not generate process overhead for decisions that do not need it.

**Step 2: Write the problem statement cold.**
Before touching any other section, write the problem statement without looking at your proposed solution. Describe the problem as a person who doesn't know your solution would need to understand it. Include: what is currently happening, what is going wrong or suboptimal about it, what "solved" looks like, and why this matters now. If you cannot write this without referencing your solution, the problem statement is not clear enough yet.

**Step 3: State decision criteria.**
List the properties a good solution must have, ordered by priority. Three to five criteria is usually right — more than that and they stop being useful. Be honest about what you actually care about, not what sounds good to write down.

**Step 4: Draft the options.**
List every viable option you can think of, including do-nothing, buy/adopt, and defer. For each option: describe it honestly, make the strongest case for it, and name its costs. Write the options before writing the recommendation — if you find yourself writing the options section already knowing the conclusion, notice that and slow down.

**Step 5: Name the non-goals.**
List the concerns that are explicitly out of scope. For each one, say briefly why it is out of scope (deferred to another workstream, irrelevant to this decision, intentionally accepted as a constraint).

**Step 6: Write the recommendation.**
State which option you recommend, why, and what you are giving up. Write the rationale legibly for a future reader who has no context. If you are not confident enough in the recommendation to write a specific tradeoff, the options section needs more work.

**Step 7: Write the open questions section.**
List what you genuinely do not know. For questions whose answers might change the recommendation, say so explicitly.

**Step 8: Identify reviewers and set a deadline.**
Name the specific people who need to review this document. Assign one person (often yourself) as decision-maker. Set a specific deadline for feedback and a specific date by which the decision will be recorded.

**Step 9: Send it — with a cover note.**
Do not just post the link. Send a short note that says: what the doc is about, what kind of feedback you need (technical concerns? criteria disagreements? awareness only?), and what the deadline is. This is the pre-read pattern — it dramatically increases the quality of the review.

**Step 10: Triage feedback, record the decision.**
Read every comment. Distinguish blocking from suggestion. Respond to blockers explicitly — either incorporate them or explain why you are not. Close the review by recording the decision at the top of the document: what was decided, what was considered and not adopted, and who made the call.

---

## Produce the artifact

Copy this skeleton and fill it in.

```markdown
# [Title: what this document decides]

**Status:** Draft / In Review / Decided  
**Author:** [name]  
**Decision-maker:** [name — the person who closes this]  
**Reviewers:** [names]  
**Feedback deadline:** [date]  
**Decision date:** [date or TBD]  

---

## Problem

[What is happening now? What is wrong or suboptimal about it? What does "solved" look like?
Who is affected and how? Why does this need addressing now rather than later?]

---

## Decision criteria

We will judge options against the following, in priority order:

1. [Most important criterion — be specific]
2. [Second criterion]
3. [Third criterion]
4. [Optional: fourth/fifth]

---

## Options

### Option A: [Name]

[Honest description. Strongest case for this option. What it costs.]

**Pros:** ...  
**Cons:** ...  

---

### Option B: [Name]

[Honest description. Strongest case for this option. What it costs.]

**Pros:** ...  
**Cons:** ...  

---

### Option C: Do nothing / Defer

[What happens if we don't act? Is deferral a real option here, and under what conditions?]

**Pros:** ...  
**Cons:** ...  

---

## Non-goals

The following are explicitly out of scope for this document:

- **[Topic]:** [One sentence on why it is out of scope.]
- **[Topic]:** [One sentence on why it is out of scope.]

---

## Recommendation

I recommend **Option [X]**.

[Rationale against the criteria above. What we are giving up by not choosing the alternatives.
Write this as if a reader six months from now, with no context, needs to understand why
we made this call.]

---

## Open questions

1. [Question] — [Who might know the answer? Does the answer affect the recommendation?]
2. [Question] — [...]
3. [Question] — [...]

---

## Decision record

*(Filled in after review closes)*

**Decision:** [What was decided.]  
**Rationale:** [Why — synthesizing the review discussion.]  
**Alternatives considered and rejected:** [Brief note on each, with why.]  
**Next steps:** [Who does what by when.]
```

---

## Pitfalls

**Pitfall 1: Solution-first framing**
The tell: the document's first substantive sentence describes what you are going to build, not why. The options section has one real option. Reviewers ask "what problem does this solve?" in the comments.
Fix: Write the problem statement before you open the options section. If you cannot describe the problem without referencing your solution, rewrite the problem statement until you can. Force yourself to ask: "what would a reviewer need to believe about the world in order to agree this is worth solving?"

**Pitfall 2: The foregone-conclusion document**
The tell: you feel defensive when reviewers raise objections. The options section has one genuine option and two strawmen. You find yourself rewriting the criteria to better match your recommendation rather than rewriting the recommendation to better match the criteria.
Fix: Ask yourself honestly before circulating: "Is there a comment I could receive that would change my recommendation?" If the answer is no, you are writing a justification. Either make it a decision record instead (we decided X, here is why) or genuinely reopen the inquiry.

**Pitfall 3: The option-less verdict**
The tell: the options section is either absent or contains one option. The document is structured as a statement of what will be done.
Fix: Force yourself to list at least three options, including do-nothing. If you cannot find a third option, you have not thought broadly enough. Bring in a colleague and ask them to steelman an alternative. A document that presents a single option is not a design doc — it is an announcement.

**Pitfall 4: The document that never reaches a decision**
The tell: the document has a "Status: In Review" that has been there for three weeks. Comments are posted but unresolved. No one knows if the decision was made or when. Work may have started without a recorded decision.
Fix: Name a decision-maker before circulating. Set a hard deadline. When the deadline passes, the decision-maker reads the feedback and records a decision — even if the decision is "we need two more weeks to resolve open question 3." A decision to continue the inquiry is still a decision.

**Pitfall 5: Missing non-goals**
The tell: the review is dominated by concerns about scope you never intended to address. Reviewers keep raising the same out-of-scope concern in different forms. The discussion has spiraled away from the actual decision.
Fix: Write non-goals after you draft the options, when you have a clearer sense of what the document is and is not claiming to solve. If a concern keeps surfacing in review, add it to non-goals mid-review with a one-sentence explanation. Name the parking lot explicitly.

**Pitfall 6: The unreadably long document**
The tell: the document exceeds what can be read in fifteen to twenty minutes. Sections that belong in an appendix or a separate reference are embedded in the main body. Reviewers skim and miss the parts that need their attention.
Fix: The main doc should tell the story: problem, criteria, options, recommendation, open questions. Supporting detail — data analysis, benchmarks, prior art, full API specs — belongs in appendices or linked documents. If a reviewer needs to read a hundred pages to evaluate the recommendation, the recommendation is not well-framed.

**Pitfall 7: No named decision-maker**
The tell: the document has multiple authors or is attributed to a team. Feedback is addressed by committee. No one is accountable for closing. The document drifts.
Fix: Every design doc needs one person whose job is to synthesize the feedback and record the decision. This is not necessarily the most senior person on the thread. It is the person doing the work of running the review. Name them in the header before circulating.

---

## Terms used

- **Broadcast:** Publishing a thing once in a durable, findable place so many people can read it on their own time, rather than repeating it in individual conversations.
- **Burden of understanding:** The work required to make sense of a communication. A well-written doc shifts this burden onto the author, so the reader does not have to do it.
- **Canonical source:** The single authoritative location for a piece of information. A design doc serves as the canonical source for the decision it records.
- **Decision record / Decision log:** A durable, findable record of what was decided, by whom, and why. The decision record section at the end of a design doc serves this purpose.
- **Defended tradeoff:** An option presented with an honest account of both its benefits and its costs, making the strongest case for it, rather than a perfunctory listing. Distinct from a verdict, which presents a conclusion without showing the weighing.
- **Design doc:** A document written before implementation that frames a problem, presents options as defended tradeoffs, and drives to a recorded decision. Typically heavier than an ADR and more bounded than an RFC.
- **Durable vs ephemeral:** Durable communications persist and remain findable over time (a doc, a decision record). Ephemeral communications exist only in the moment (a Slack message, a conversation). Design docs are deliberately durable.
- **Framing:** How a problem or question is set up. Framing determines what questions get asked and what solutions are visible. Poor framing — especially solution-first framing — is the most common design doc failure.
- **Non-goal:** An item that is explicitly out of scope for a document or proposal, stated affirmatively. Not an omission, but a deliberate boundary with a reason.
- **Open questions:** Items a document author genuinely does not know, listed explicitly to invite help from reviewers.
- **Pre-read:** A brief cover note sent with a document that orients the reader before they open it — what it is, what kind of feedback is needed, and by when.
- **RFC (Request for Comments):** A document soliciting broad input before a decision is made. Typically heavier than a design doc, with a wider audience. The framing signals genuine openness to having the approach changed.
- **Rubber stamp:** A review that exists in form but not in substance — where the conclusion was predetermined and the review generates no genuine scrutiny. The post-hoc justification trap produces rubber-stamp reviews.
- **Scope / non-goal:** The boundary of what a document or proposal is and is not addressing. Explicit scope prevents review from sprawling; explicit non-goals protect against reviewers blocking on out-of-scope concerns.
- **Shared context:** The baseline of common knowledge and assumptions that a group holds. A design doc creates shared context by documenting the problem, options, and decision for everyone, including future readers.
- **Stakeholder:** A person whose work, domain, or interests are affected by a decision. Identifying stakeholders is the prerequisite for identifying the right reviewers.
- **Verdict vs options:** A verdict announces a decision without showing the alternatives or the weighing. An options section shows the alternatives and the weighing, then names a recommendation. Good design docs present options, not verdicts.
- **Writing as thinking:** The use of writing not just to communicate conclusions but to arrive at them. Writing forces specificity that conversation does not, and the act of articulating something precisely is often how you discover you do not understand it.

---

## Going deeper

**Read:**
- Any post-mortem or incident review your organization has written where the root cause involved a decision made without shared alignment. Read it as a design doc that was never written: what was the unstated problem? What were the unconsidered options? What assumption went unexamined?
- If your organization has an internal doc corpus with historical design docs or RFCs, read five of them — including old ones that were never implemented. Notice how the ones that generated useful review differ structurally from the ones that didn't.

**Practice:**
- Take a decision you made informally in the last month — a library choice, an architectural shortcut, a scope call — and retroactively write it as a design doc. Fill in the problem statement, the options you could have considered, the criteria you were implicitly using, and the tradeoff you made. Notice what the exercise reveals about your reasoning.
- Write a design doc for a real upcoming decision before having any conversation about it. Circulate it to at least two colleagues. Track which comments you would not have received in a conversation. That delta is the value of the doc.

**Bridge to Rung 6:**
The design doc is where technical feedback actually happens — reviewers commenting, blocking, suggesting, sometimes fundamentally disagreeing with your approach. You will notice, if you run a few reviews, that how you receive that feedback has a massive effect on the quality of the outcome. A reviewer who makes a clumsy, aggressive comment might still be pointing at something real. An author who becomes defensive in response to any challenge turns the review into a negotiation rather than an inquiry.

Rung 6 is about feedback as its own skill: how to give it with enough specificity and clarity that it lands and changes things, and how to receive it without the defensive reflex that turns you into the worst judge of your own work. The design doc is the arena; feedback is what happens in it.

Everything in this lesson assumed that review comments are useful inputs to be acted on. Rung 6 is how you make that actually true — on both sides of the exchange.
