# Lesson 1 — Review Is a Conversation, Not a Gate

> **The framing you start with determines everything that follows**: code review done as an exam produces fear, rubber stamps, and status fights; done as a conversation it catches real bugs, spreads knowledge, and builds a team that owns what it ships.

**Tier:** Beginner  ·  **Lesson handle:** A written statement of the four purposes review serves on your team, plus one sentence — from both perspectives — on separating "comment on the code" from "judgment of the coder."

---

## Intuition

Picture the first time you submitted a pull request to a codebase you cared about. You opened the diff, read it over once, winced at a variable name, shrugged, and clicked "Create." Then you waited. The reviewer's name sat there in the "Requested" column like a judge's nameplate on a bench. Every notification ping felt like a verdict arriving. When the comments came back — even routine ones — your stomach tightened. "Is this code bad? Am I bad?"

Now picture the reviewer's side of that same moment. They have three other things due today. They open your diff. It's eight hundred lines, no description, no ticket link. They skim it. Nothing looks obviously broken. They leave two small style notes so it doesn't look like they rubber-stamped it, click Approve, and get back to their own work. Nobody's happy. The code ships with the subtle logic error neither of them caught because the reviewer never understood what the code was supposed to do.

That's the exam model. Author submits work. Judge grades it. Grade arrives. Author defends or surrenders. The exam model is intuitive because most of us have been through school — we know what submitting work to a grader feels like. But it is the wrong mental model for code review, and it poisons everything downstream.

Here is a better picture: a co-pilot doing a pre-flight checklist with you.

You're the pilot in command. You've done your preflight walkaround, you know the destination, you've filed the plan. Your co-pilot doesn't question whether you can fly. They run the same checklist you ran — not to catch you out, but because two sets of eyes on the fuel gauge, the altimeter setting, the trim tabs, have caught actual problems on actual flights. When the co-pilot says "airspeed indicator looks sluggish," that is not an accusation. It's information. You both want to land safely. You both know the checklist isn't about who is the better pilot — it's about making sure this particular flight goes well.

That's what code review is. The author knows the code best — they wrote it, they thought through the problem, they made dozens of small decisions along the way. The reviewer brings a fresh read, different context, and a different list of things that tend to go wrong. Together they are more likely to catch what matters than either is alone. The checklist is the shared artifact. The goal — ship correct software without surprises — belongs to both of them.

Once you internalize that model, everything else in this ladder follows naturally. Comments become information rather than verdicts. Approval becomes a shared commitment rather than a grade. An unread "LGTM" becomes a genuine problem rather than a kindness. And both sides can get better at this, because it's a learnable skill, not a personality trait.

---

## What's actually happening

### The exam model and why it fails

The exam model is not just uncomfortable — it actively produces bad outcomes.

When the author treats review as a judgment of their competence, they respond to every comment as a threat to manage rather than information to process. They either over-explain defensively ("I did it this way because…" before anyone asked) or they capitulate silently to feedback they think is wrong just to end the discomfort. Neither response serves the code.

When the reviewer treats review as grading, they fall into two failure modes that seem opposite but share a root cause. The first is becoming a gatekeeper — someone who holds the merge button as a form of power, who turns every design preference into a blocker, who makes authors feel like they need permission rather than a second set of eyes. The second is rubber-stamping — approving to be nice, to avoid conflict, or because they ran out of time. Both are products of framing review as a social transaction (who gets the grade, who grants the favor) rather than a technical one (does this code do what it should without surprising the team later).

The exam model also breeds status fights. When approval feels like a judgment from above, the relative seniority of reviewer and author starts mattering more than it should. Junior engineers stop pushing back on feedback they think is wrong because they feel outranked. Senior engineers stop learning from junior engineers' review comments because they feel the grade should flow in one direction. The whole system tilts toward hierarchy when it should tilt toward correctness.

### The conversation model

In the conversation model, both sides are trying to answer the same question: "Is this change ready to live in the codebase?" The author has more context. The reviewer has fresh eyes. Neither has the full picture alone.

A conversation has turns. Each person says something, the other responds, information accumulates, and eventually both people know more than they did when they started. In a code review conversation, the author's turn is the pull request — the diff, the description, the test coverage, the self-review pass. The reviewer's turn is their reading of it — questions about things they don't understand, flags on things that look wrong, notes on things that could be clearer. The author's response is addressing those things — fixing what's worth fixing, explaining what was intentional, asking about what's unclear. Back and forth. Two people getting smarter about this particular piece of code together.

That back-and-forth is not a weakness or an inefficiency. It's the mechanism. The conversation is where knowledge spreads, where defects surface before they reach users, where a junior engineer learns something about the codebase they couldn't have learned from documentation. Compressing it to "submit, approve, merge" destroys all of that.

### The four real purposes of code review

When someone asks "why do we do code reviews," the most common answer is "to catch bugs." That's true, but it's one-quarter of the story, and leading with it creates the exam framing. Here are all four.

**1. Catch defects before users do.**

This is the most obvious purpose and the easiest to quantify. A reviewer who actually reads the code has a real chance of catching the off-by-one error, the missing null check, the API call that doesn't handle the error case. That's valuable. But it's important to notice that "catch defects" doesn't mean "reviewer is the last line of defense." You have tests. You have CI. You have staging environments. Review is one layer in a defense-in-depth, not a security gate where everything rides on one person's vigilance. That reframe matters — it takes some of the pressure off reviewers and authors alike, and makes it possible to have honest, lightweight conversations instead of exhausting adversarial ones.

**2. Spread knowledge so the change isn't a one-person island.**

Every codebase has areas where only one person understands what's happening. When that person is on vacation and something breaks, the team is stuck. When that person leaves, the knowledge walks out with them. Code review is a structured moment where at least one other person has to understand the change well enough to approve it. Not perfectly — they won't remember every detail six months later — but well enough that they're not completely blind if they need to work in that area. Over time, across dozens of reviews, this distributes understanding across the team in a way that makes the codebase survivable by more than one person.

This also runs in the other direction: a reviewer often learns something from the code they're reviewing. The author made a decision, perhaps an interesting one, and the review is a natural opportunity to ask why. "I see you used X here — I've always reached for Y in this situation, what was your reasoning?" That question might turn up a good reason, and the reviewer learns something. It might turn up "I didn't know about Y," and the author learns something. Either way, the team gets smarter.

**3. Build shared ownership — the codebase belongs to the team.**

There's a psychological thing that happens when you've read a piece of code carefully enough to approve it: you feel some ownership over it. Not jealous ownership, but the kind that makes you notice when something nearby is going wrong, makes you care about maintaining it, makes you feel invested in the system rather than just in your own little corner. Code that has only ever been touched by one person tends to drift — it accumulates local idioms, undocumented assumptions, private conventions. Code that has been through real review tends to be more legible to the team because someone outside the author's head had to understand it.

Shared ownership also changes how post-merge accountability works. When the reviewer approved a change and that change causes a problem, it's not "whose bug is this" — it's a team problem. The reviewer put their name next to the merge too. That shared responsibility is healthy. It makes reviewers take their role seriously rather than treating approval as a low-stakes rubber stamp.

**4. Teach through real code in real context.**

No tutorial, blog post, or architecture document teaches the way a review comment on code you actually wrote does. When a reviewer says "this loop creates a new object on every iteration — if this runs in a hot path, that's a lot of GC pressure," the lesson lands in a way that "avoid allocations in loops" in an abstract document never quite does. You wrote the code. You see exactly where it is. You understand the specific tradeoff. You're much more likely to carry that pattern forward.

This teaching runs both ways. Senior engineers reviewing junior engineers' code have an enormous opportunity to accelerate growth — but only if the comments are framed as information ("here's what I notice and why it matters") rather than corrections ("here's what you got wrong"). Junior engineers reviewing senior engineers' code have an opportunity to ask questions that expose assumptions and occasionally catch real problems — but only if they trust that asking a question won't be read as an accusation.

### What "approve" actually means

In most review tools there's a button. It says "Approve" or "Looks good to me" or something similar. It's easy to treat pressing that button as a formality — the last step before merge, a green light, a rubber stamp that says "I looked at it."

That's not what it means. Approval is a shared commitment. When you approve a pull request, you are saying: "I have read this change carefully enough to believe it is ready to live in the codebase. I stand behind that claim. If something in this change causes a problem later, that's partly on me." You are putting your name next to the merge.

That's a real thing to say. It should feel like a real thing. It doesn't mean you've proven the code is correct — you can't prove that, and you're not expected to. It means you've brought genuine attention to it, understood what it's doing and why, thought about the ways it could go wrong, and concluded it's ready. That's all. But that's not nothing.

The corollary is that an approval you haven't earned — one you issued without actually reading the code — isn't a neutral act. It's an active one. You've lent your credibility to a change you don't actually understand. You've laundered unreviewed code with a name. If something goes wrong, you've contributed to a false sense of confidence. This is the "LGTM without reading" anti-pattern, and it's worth understanding why it's worse than no approval at all.

### The LGTM-without-reading anti-pattern

LGTM — "Looks Good To Me" — is a shorthand that's been in developer culture for a long time. Used honestly, it's fine. A reviewer who has genuinely read a change, thought about it, and has no concerns expresses that with LGTM. That's a good use of the shorthand.

The problem is when LGTM becomes a social lubricant — something you say to move things along, to avoid conflict, to be helpful to a colleague who's been waiting, to get through a review that feels too big to really read. In those situations, LGTM is a lie. Not a dramatic, malicious lie — usually just a small, social one. But it has real consequences.

When a reviewer approves without reading, a few things happen. First, the defect-catching purpose of review is completely bypassed — the most important thing review is supposed to do, and it doesn't happen. Second, the approval creates a false paper trail: if someone later asks "did anyone review this before it merged?", the answer looks like yes. Third, the reviewer has missed the knowledge transfer, the shared ownership, the teaching — all of the value that review can provide.

There's also a subtler problem: if LGTM-without-reading becomes the norm on a team, the team gradually stops expecting real review to happen. Authors stop writing good PR descriptions because nobody reads them anyway. Reviewers stop blocking on real concerns because they know the norm is to approve quickly. The review process becomes theater — it looks like it's happening from the outside, but the actual work of catching problems and spreading knowledge has stopped. That's a slow deterioration, and it's hard to notice until something goes badly wrong.

The antidote isn't to make review heavier or more formal. It's to take the commitment seriously — and to be honest when you can't. "I don't have bandwidth to review this carefully today, can someone else take it?" is a legitimate thing to say. "I skimmed it and it looked okay" is a honest statement that appropriately calibrates what you're vouching for. "LGTM" when you haven't read it is not.

### The social posture: author is not their diff

This is probably the most practically important thing in this entire lesson, and it applies equally to both sides.

An author is not their diff. The code you write is not a direct expression of your intelligence, your competence, your worth as an engineer. It is a thing you made, at a particular time, with the information you had, in the context you were in. It is separable from you. That separability is what makes review possible and useful.

When a reviewer says "this function is doing three different things, I think it should be split," that is a statement about a function. It is not a statement about the author's intelligence or judgment. The author might agree and split it. The author might disagree and explain why the three things are cohesive — and the reviewer might be persuaded. Either way, the conversation is about the function. The author's ego shouldn't need to be involved.

On the reviewer's side, the same logic applies in reverse. Comments should be about the code, not the coder. "This loop allocates on every iteration" is a statement about the loop. "You don't understand allocation" is a statement about the person. The first is information. The second is an attack, even if unintended. Reviewers who consistently frame comments as information about code — what it does, what could go wrong, what alternatives exist — make it much easier for authors to hear those comments without defensiveness.

The practical test: before you write a review comment, ask "is this a statement about the code or about the person?" If it's about the person, rephrase it until it's about the code. Before you read a review comment, remind yourself "this person is commenting on my diff, not on me." That mental move — practiced on both sides, every review — is the single most effective thing you can do to make review a productive conversation rather than a stressful one.

### Both sides are learnable skills

There's a temptation to treat review ability as a personality trait. Some people are "good at giving feedback" — diplomatic, insightful, constructive. Others aren't. Some people are "thick-skinned" about receiving feedback. Others take everything personally. This framing is not helpful.

Giving good review is a skill. It involves reading code carefully, asking good questions, framing observations as information rather than verdicts, calibrating what's worth flagging versus what's noise, and communicating clearly under time pressure. None of those things are innate. They can all be practiced.

Receiving review is also a skill. It involves reading a full set of comments before reacting to any individual one, sorting comments by type rather than by emotional charge, distinguishing "I disagree with this" from "this is factually wrong and here's why," and knowing when to push back with reasons versus when to accept and move on. Also all learnable.

The reason this matters at rung 1 is that framing these as skills, not traits, is the precondition for getting better. If you believe you're "just a defensive person" then every tense review moment confirms that belief. If you believe receiving review is a learnable skill, then every tense moment is practice.

---

## The workflow (copy this)

These are two parallel checklists — one for the author entering review, one for the reviewer entering review. Run them before you engage. They take less than two minutes. They do a lot to reset the framing from exam to conversation.

**Before you request review (author):**

1. Name the purpose of this change in one sentence. Can you say what problem it solves or what behavior it adds? If not, write the description until you can.
2. Name what you'd want a reviewer to look at most closely. Is there a tricky section? A decision you were unsure about? Put it in the description.
3. Run the author/diff separation. Say to yourself: "Comments on this code are about the code. They are not about me." This sounds trivial. Do it anyway.
4. Check: have you reviewed your own diff before requesting? At least once through, as a reviewer would see it?

**Before you leave your first comment (reviewer):**

1. Name the four purposes of review to yourself. Which ones apply here? Are you here to catch defects? Spread knowledge? Both? Neither (are you asked only for a quick sanity check)? Knowing your goal shapes what you look for.
2. Read the description before reading the diff. What is this change supposed to do? If there's no description, that's the first thing to note — but still try to understand the intent before commenting on the code.
3. Run the code/coder separation. Remind yourself: your comments are going to land on a person. Frame them as information about the code. Never as judgments of the author.
4. Plan a full pass. Don't leave your first comment until you've read the whole thing at least once. You'll comment better when you have the full picture.

---

## Produce the artifact

Write the following. Keep it short — the goal is clarity, not completeness.

```
CODE REVIEW PURPOSE STATEMENT
Team / project: [your team or project name]
Date written: [today]

The four purposes review serves here:
1. Catch defects: [one specific sentence about what kinds of problems review is
   most likely to catch in your codebase — e.g., "logic errors in business rules
   that unit tests don't cover well"]
2. Spread knowledge: [one sentence about what knowledge you want shared —
   e.g., "the data model is complex and only two people understand it well"]
3. Shared ownership: [one sentence about what you want reviewers to feel
   responsible for after approving — e.g., "anyone who approves is vouching
   that the change is safe to roll back if needed"]
4. Teaching: [one sentence about the teaching direction — e.g., "we have
   several new engineers; review is how they learn our patterns"]

Author's separation sentence:
"When a reviewer comments on my code, they are commenting on [the code /
the logic / the approach / the diff] — not on me as an engineer."

Reviewer's separation sentence:
"When I write a comment, I am describing what I see in [the code / the
function / the logic] — not making a judgment about the author's skill."
```

The artifact doesn't need to be perfect. It needs to be written down. The act of writing it forces you to commit to a framing, and having it written down means you can refer back to it — and update it — as your understanding of review evolves.

---

## Pitfalls

**Pitfall 1: Review as gatekeeping.**
The tell: a reviewer regularly holds merges on style preferences, naming opinions, or architecture debates that don't affect correctness. Comments are written as requirements ("you must") rather than observations ("I notice"). Authors feel they need permission rather than a second set of eyes.
Fix: Before blocking a merge, ask "is this wrong, or is this just not how I'd do it?" Wrong things can block. Preferences should be labeled clearly as preferences and left non-blocking, or saved for a follow-up conversation.

**Pitfall 2: The rubber-stamp LGTM.**
The tell: approvals come back within minutes on complex changes. Comments are all nits. There are no questions about intent or design. The reviewer never asks "what does this do."
Fix: If you don't have time to read it properly, say so. Route it to someone who does. If you skimmed it, say "I skimmed this and it looked okay but I didn't go deep — you may want another reviewer." That's honest and useful. A fake approval is not.

**Pitfall 3: Hearing every note as an attack.**
The tell: the author responds to questions with defensive explanations before anyone accused them of anything. Or they give short, clipped responses that signal irritation. Or they accept all feedback silently but submit a new PR two weeks later that re-does everything their way.
Fix: Before responding to any comment, read the whole review. Then, for each comment, ask "is this person trying to make me look bad, or are they trying to make the code better?" In the vast majority of cases it's the latter. Start from that assumption.

**Pitfall 4: Reviewer showing off cleverness.**
The tell: review comments reference obscure algorithms, unusual language features, or abstract design patterns that aren't relevant to the change at hand. The comments are more about demonstrating knowledge than improving the code.
Fix: Ask "does this comment make the code better for the team, or does it make me look smart?" If it's the second, cut it. A good review comment teaches something relevant, not something impressive.

**Pitfall 5: Approving to be nice.**
The tell: the reviewer approves because the author has been waiting a long time, or because they're a friend, or because declining feels unkind. The approval comes with a private thought of "it's probably fine."
Fix: Approval is a commitment, not a favor. If you're approving because you feel social pressure to, you're not doing the author a kindness — you're handing them a risk and calling it help. If the code isn't ready, say what specifically needs to change. That's the kind thing to do.

**Pitfall 6: Treating approval as a one-way favor.**
The tell: the author thanks the reviewer profusely, as if review were a gift the reviewer was doing out of generosity rather than a shared responsibility. Or the reviewer talks about "giving" a review. The language makes one party the benefactor and the other the supplicant.
Fix: Both parties are serving the codebase. The author made the change; the reviewer is their partner in deciding whether it's ready. Neither is doing the other a favor. Both are doing the job.

---

## Terms used

- **Pull request (PR):** A proposal to merge a set of commits from one branch into another. The unit of work that goes through code review. Also called a "merge request" in some tools.
- **Diff:** The set of changes between two states of the code — what was added, what was removed, what was modified. What a reviewer reads during review.
- **Base:** The branch or commit a pull request targets for merge. The starting point the diff is measured against.
- **LGTM:** "Looks Good To Me." A shorthand for approval. Meaningful when it reflects genuine review; an anti-pattern when used to bypass reading.
- **Approval:** A formal verdict in a review tool indicating the reviewer considers the change ready to merge. Carries the meaning of a shared commitment — the reviewer is putting their name next to the merge.
- **Gate:** A control point that must be passed before something can proceed. The exam model treats review as a gate; the conversation model treats it as a checkpoint two people run together.
- **Shared ownership:** The state in which multiple people on a team feel responsible for a piece of code — not just the person who wrote it. Review is one mechanism by which ownership spreads.
- **Rubber stamp:** An approval given without genuine review — the physical metaphor of stamping something approved without examining it. An LGTM-without-reading is a rubber stamp.
- **Delta:** The difference a change introduces — similar to diff, but sometimes used more loosely to mean "what's new here." Understanding the delta is the first job of a reviewer.

---

## Going deeper

**Read:**
- Your team's contributing guide or review norms document, if one exists. What does it say review is for? Does it match the four purposes above? Where does it differ — and why might that be?
- If your team doesn't have a written review norm, that's a useful observation to carry forward. Rung 10 of this ladder is about building exactly that.

**Practice:**
- The next time you receive a review comment that triggers any defensiveness at all, pause before responding. Write out the author/diff separation sentence — in a scratch doc, not in the PR comment. Then write your response. You don't have to send both, but writing the separation sentence first usually changes what you send.
- The next time you write a review comment, read it back once and ask: "is this about the code or about the person?" If it's about the person in any way, rephrase.
- Write your four-purposes artifact this week, even if it's just for yourself. Having it written down changes how you approach your next review.

**Bridge to Rung 2:**
The conversation model only works if there's something reviewable to have a conversation about. A pull request with no description, eight hundred lines of unrelated changes, and no context is a conversation that can't start — the reviewer has no idea what they're supposed to be looking at or why. Rung 2 is about the author's side of that contract: writing a PR that someone can actually review. That means one logical scope, a description that carries the why, a signpost to the tricky parts, and a self-review pass before you request anyone else's attention. The best thing you can do after this lesson is go write a PR description as if the reviewer knows nothing about why you made these changes — because they don't.
