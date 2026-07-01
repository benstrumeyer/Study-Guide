# Rung 3 — Naming the Decision: Framing a Fog into a Choice

> **Most decisions are never actually made**: they are discussed until people tire, the energy dissipates, and the group drifts into whatever the default was all along — usually the status quo, usually unexamined.

**Tier:** Novice  ·  **Lesson handle:** A written decision frame for one real fuzzy problem — the question, three-plus options including 'do nothing', constraints and success criteria, the named owner, and the deadline.

---

## Intuition

Imagine a survey that asks: "How do you feel about things?"

You want to answer. You sit with the question. But there is nowhere to put your answer. "Things" is everything and nothing. "Feel" could mean emotionally, politically, physically. The question has the shape of a question — it ends with a question mark, it sounds like it wants a response — but it cannot actually be answered, because it hasn't been made into something answerable. A response would be noise. The survey is broken at the level of design, not the level of execution.

Now imagine a different survey: "On a scale of 1 to 5, how satisfied are you with the onboarding process for new hires — specifically, the first two weeks?"

You can answer that in fifteen seconds. The domain is bounded. The evaluative dimension is specified. The timeframe is clear. You know what a useful answer looks like. The second question takes more care to write, but all of that care is paid back the moment someone tries to respond.

Most organizational decisions look like the first survey question. "We should think about our pricing strategy." "We need to sort out the infrastructure situation." "Let's figure out what to do about the performance problem on the team." These are topics, not questions. They have enormous potential energy and no kinetic energy. You can discuss a topic for an hour and leave exactly as undecided as when you arrived, because you were never actually deciding anything — you were circling a subject.

Framing is the discipline of turning a topic into a question that can be answered with a choice. It is the work of making a survey that someone can actually fill out. Done well, it takes ten minutes and saves hours. Done poorly — or skipped — the discussion will spin indefinitely, because there is no target to converge on.

---

## What's Actually Happening

### The anatomy of an un-framed topic

When people say "we need to discuss X," the word "discuss" is doing a lot of protective work. Discussion has no failure mode. You cannot fail to discuss something. A discussion can always be continued. It asks nothing of anyone in particular. No one has to be wrong. No one has to commit.

A decision is different. A decision names a winner among options. It acknowledges that you are giving something up. It puts a name on who was responsible for the call. It sets a date after which continuing to debate is waste rather than prudence. All of that exposure is why people naturally prefer discussion to decision. Discussion is comfortable. Decision is uncomfortable.

The result is a well-documented organizational pathology: the meeting that ends with energy but no decision. People felt heard. Ideas were generated. Some conclusions were nodded at. But the question "what did we actually decide?" produces a long silence, followed by disagreements about what was implicitly agreed. Three weeks later, the same meeting happens again.

This is not a people problem. It is a framing problem. When you give people a topic without a frame, they cannot converge, because they don't know what convergence looks like. Framing makes the target visible.

### What a decision frame contains

A complete decision frame has six components. Each one does distinct work. Leaving any out creates a specific failure mode.

**The question.** This is the most important part, and the hardest to write well. A good decision question specifies: what is being chosen (not just discussed), at what level of granularity, by when the choice must apply, and in what domain. The test: could two different people read this question and agree on what a valid answer looks like? If not, keep rewriting.

Bad: "What should we do about our backend architecture?"
Better: "Should we migrate our monolith to a service-oriented architecture, and if so, which services should be extracted first, by the end of Q3?"

Notice the better version is still not perfect — "service-oriented" is vague, the migration scope is unbounded. But it is already answerable in a way the first version isn't. Every pass of sharpening makes the decision cheaper to make.

**The options.** A decision frame must enumerate the realistic options, and it must always include at least one option that is "do nothing" or "wait." This is not a formality. The do-nothing option is often the correct choice, and if it isn't listed, it isn't actually being evaluated — it's just the invisible default that happens when decision-making fails. Making it explicit forces people to actually weigh it rather than treat it as the automatic fallback.

Beyond do-nothing, the options should be meaningfully different from each other. "Build a React frontend" and "build a Vue frontend" are options for a different, narrower question. The options at the decision-frame level should represent genuinely divergent paths, not variations on a single theme.

A common mistake is to present only two options, forcing a false binary. Real decisions almost always have a third path: a partial version, a trial, a hybrid, a deferral to a specific future date. The false binary is seductive because it feels decisive, but it forecloses options that might dominate both listed choices.

**Constraints.** Constraints are the things that are not on the table for this decision. Budget ceiling. Regulatory requirements. Team capacity. Things already committed to. Constraints are what make the option space finite. Without them, every option spawns ten sub-options, and the frame is useless. When you write the constraints down, you also discover the latent disagreements about what the constraints actually are — a constraint one person treats as fixed, another person treats as negotiable, and that disagreement needs to surface before the decision, not after.

**Success criteria.** How will you know, six months from now, whether you made the right call? This is harder to write than it sounds. "The product is successful" is not a criterion. "Monthly active users exceed 10,000 by month six with less than 5% week-over-week churn" is a criterion, though even that needs a source-of-truth. The act of writing success criteria forces a confrontation with what you actually care about. If you can't write success criteria, you don't yet understand what you're deciding.

Success criteria also serve a second purpose: they make the decision reviewable. At Rung 9, we'll build full decision records that capture the reasoning at time-of-decision. The seed of that record is planted here.

**The owner.** A decision with no named owner is not a decision — it is a resolution. Committees can inform, advise, and deliberate, but they cannot own. Ownership means one person is accountable for making the call, for communicating it, and for living with the consequences. This doesn't mean the owner ignores input. It means that when input conflicts and someone has to break the tie, there is a clear answer for who that is.

The absence of an owner is one of the most reliable predictors of a decision that never gets made. When everyone owns it, no one owns it, and the decision hangs indefinitely while everyone waits for someone else to go first.

**The deadline.** A decision without a deadline is a wish. The deadline is not the date by which implementation must complete — it is the date by which the choice must be made. The deadline forces prioritization: "we'll get to this eventually" is a comfortable fiction that lets people avoid the discomfort of deciding. A real deadline makes the cost of deferral visible.

Good deadlines are grounded in something real: "we need to sign the contract by the 15th," "the team needs this answer before they start the next sprint," "we're losing $X per week while this is unresolved." Bad deadlines are arbitrary: "let's aim to decide this by end of month" — which will be pushed to next month when end of month arrives.

### Why framing creates value

Here is a precise claim: a question framed wrong cannot be answered right.

If you walk into a room and ask "what should we do about the database?" you will get a discussion about databases. You will get opinions about technologies, anecdotes about past projects, concerns about migration cost, enthusiasm from the person who's been wanting to pitch their favorite tool for three years. What you will not get is a decision, because nothing about the question structure produces one.

If instead you ask "given our current read-latency issues at 10k concurrent users, should we add read replicas to our existing Postgres cluster, migrate to a different database, or invest in application-level caching — and we need to choose before the next billing cycle to lock in infrastructure costs" — now the room has something to do. People can argue for or against specific options. The constraints bound the space. The deadline creates urgency. The question has an answer-shape.

The value of framing is not that it makes decisions easy. It is that it makes them possible. A fuzzy topic can be discussed forever. A crisp frame can be converged on.

### Framing surfaces latent disagreement

One of the most underappreciated functions of writing a decision frame is that the act of writing it reveals disagreements that were invisible during discussion.

In a discussion, people can talk about the same topic while meaning very different things by it. "We should improve developer experience" could mean: invest in local dev tooling, reduce CI/CD cycle time, rewrite the worst legacy service, hire a dedicated platform team, or any of twenty other things. As long as no one writes down a specific question, everyone can nod along while secretly imagining different answers.

The moment you write "should we hire a dedicated platform engineer in Q3, or instead allocate 20% of existing engineer time to platform work?" — suddenly the disagreement is visible. The person who was thinking "new hire" and the person who was thinking "20% time" can no longer nod at each other. They have to argue it out. This is good. The disagreement existed before the frame. The frame just made it legible.

This is uncomfortable, which is part of why framing is often avoided. Writing a crisp frame makes conflict explicit. Keeping things fuzzy maintains a false peace. But the false peace has a price: the decision never gets made, or it gets made differently by different people who each thought the group had decided something else.

### Framing differs by door type

If you came from Rung 2, you know that decisions should be sorted by reversibility before anything else. That sorting changes how you frame.

For a **two-way door** — a reversible decision — the right frame emphasizes cheapness and speed of trial. The "options" section should almost always include a trial or pilot option. The success criteria should be measurable quickly. The deadline should be soon, because the cost of delay often exceeds the cost of a wrong call you can reverse. A good two-way-door frame makes the cheapest path forward obvious, because the main risk is delay, not error.

For a **one-way door** — an irreversible or hard-to-reverse decision — the frame should surface the irreversibility explicitly. The options section should include waiting for more information as a named option. The constraints section should capture what can't be undone. The success criteria should include what a failure would look like. The deadline should be set against the point at which delay itself starts costing more than any remaining information could be worth. One-way door frames are slower to write and slower to decide, and that is appropriate — the cost of a wrong call that you can't undo is much higher than the cost of extra time spent deciding.

A frame that treats a one-way door as a two-way door (rushing an irreversible commitment) is one of the most reliably expensive mistakes in decision-making. A frame that treats a two-way door as a one-way door (agonizing over something you can easily undo) is expensive in a different way: it wastes time and trains learned helplessness about decisions.

### Energy is not resolution

One more thing to name explicitly, because it is so common and so costly: the feeling that a good meeting produced a decision is often wrong.

A meeting can generate enormous energy without generating any resolution. Creative ideation feels like progress. Agreement on the problem feels like alignment on the solution. "We all want the same thing" feels like we've decided something. None of that is a decision.

The test is simple: at the end of the meeting, can you say, with a name, what was chosen, who owns it, and when it needed to be chosen by? If any of those three are missing, you had a discussion, not a decision. The meeting may have been valuable — discussions generate ideas, build buy-in, surface information. But it was not a decision, and confusing it for one will cost you.

This is not a cynical observation. It is a precise one. Knowing the difference between discussion and decision is the most practical skill in organizational life.

---

## The Workflow (copy this)

Follow these seven steps in order. Each step takes five to fifteen minutes. The whole frame should take under an hour to produce.

**Step 1 — Capture the trigger.**
Write one to three sentences on what prompted this decision right now. What changed? What will happen if you don't decide? What is the cost of delay? The trigger is what makes the deadline grounded rather than arbitrary. If you can't name a real trigger, ask whether this is actually a decision that needs to be made, or whether it is a topic someone would like to discuss.

Example: "Our database read latency has exceeded our SLA threshold for the past two weeks. This is causing customer-facing errors during peak traffic. We need to decide on a mitigation path before the next major marketing push, which is in five weeks."

**Step 2 — Draft the question.**
Write the decision as a specific question with answer-shape. Read it back and ask: could two reasonable people disagree about what a valid answer looks like? If yes, tighten it. The goal is not a perfect question — it is a question specific enough that when you present it to a room, everyone knows what they're deciding.

Write one draft. Then deliberately try to make it more specific. Then stop.

**Step 3 — Enumerate the options.**
List every realistic option, including do-nothing and wait. Aim for at least three options, usually no more than five. For each option, write one sentence on its essential character — what it is, not whether it's good. This is not the place for advocacy. You are mapping the space, not arguing for a direction.

Force yourself to include a trial/pilot option if you're in two-way-door territory. Force yourself to include "wait for X information" as an explicit option if the decision is one-way or if there's information arriving soon that meaningfully changes the calculus.

**Step 4 — State the constraints.**
List the things that are not negotiable for this decision. Budget ceiling, timeline, regulatory requirements, prior commitments, resource availability. Write these as factual statements, not preferences. "We cannot exceed $50k in infrastructure cost this quarter" is a constraint. "We prefer not to exceed $50k" is a preference. The difference matters — constraints eliminate options; preferences merely weigh them.

If you are unsure whether something is a constraint or a preference, write it as a question and resolve it before finalizing the frame.

**Step 5 — Write the success criteria.**
Write two to four specific, observable outcomes that would tell you, in hindsight, that this decision worked out well. At least one criterion should be measurable. At least one should have a timeframe. "The system performs well" is not a criterion. "P95 read latency under 100ms at 15k concurrent users, sustained for four consecutive weeks after the change" is a criterion.

Don't write criteria that you can always claim were met. "The team is happier with the developer experience" is almost impossible to falsify. If you can't write falsifiable criteria, you don't yet know what you care about.

**Step 6 — Assign the owner and set the deadline.**
Name one person as decision owner. This is the person who makes the call if the group can't reach consensus, who communicates the decision once made, and who is accountable for tracking whether the success criteria are met.

Set a decide-by date. This is not an implementation deadline — it is the date by which the choice will be made. Ground it in the trigger you wrote in Step 1. If the trigger doesn't generate a real deadline, reexamine whether the decision actually needs to be made now.

**Step 7 — Circulate and pressure-test.**
Share the frame (not the solution — just the frame) with two or three people who will be affected by or informed about the decision. Ask them: Is the question right? Are there options missing? Are the constraints accurate? Do you disagree with any of the constraints? Are the success criteria the right ones?

This step is not consensus-building on the answer. It is quality control on the question. You are specifically looking for: options you haven't listed, constraints that are actually preferences in disguise, and success criteria that are unmeasurable or already implicitly guaranteed.

Revise based on what you learn, then lock the frame and begin the actual decision process.

---

## Produce the Artifact

Use this template. Fill in every field. Leave nothing blank — if you genuinely can't fill a field, write "unknown — needs resolution" and treat that as a blocker before proceeding.

```
DECISION FRAME
==============

Trigger
-------
[1-3 sentences: what changed, what happens if we don't decide, why now]

Decision question
-----------------
[A single crisp question with answer-shape. Test: two people can agree on
 what a valid answer looks like.]

Options (include do-nothing; aim for 3-5)
-----------------------------------------
A. [Option name]: [One sentence on what this is]
B. [Option name]: [One sentence on what this is]
C. Do nothing / maintain status quo: [One sentence on what this means concretely]
D. Wait for [specific information]: [One sentence on what we'd be waiting for and when it arrives]
[Add options as needed]

Constraints (things not on the table for this decision)
--------------------------------------------------------
- [Constraint 1: factual statement, not preference]
- [Constraint 2]
- [Constraint 3]
[Note any that are actually preferences in disguise and need resolution]

Success criteria (how we'll know this worked, in hindsight)
------------------------------------------------------------
- [Criterion 1: observable, time-bounded where possible]
- [Criterion 2]
- [Criterion 3: at least one should be measurable]

Decision owner
--------------
[Full name and role — one person only]

Decide-by date
--------------
[Date, and the reason this date is grounded in reality]

Open questions before deciding
------------------------------
- [Any constraint or criterion that needs resolution before the frame is final]

Circulated to (for frame review, not solution advocacy)
-------------------------------------------------------
- [Name, role] — feedback by [date]
- [Name, role] — feedback by [date]
```

Once this template is filled out, you have a decision frame. You do not yet have a decision. The frame is the input to the decision process — analysis, deliberation, recommendation, and ultimately the call. But you cannot make a good decision without it.

---

## Pitfalls

**Pitfall 1: The false binary.**
The tell: the options section lists exactly two choices, usually framed as opposites — "build or buy," "hire or don't hire," "migrate or stay." The problem is that two-option decisions almost always have a third path that one or both listed options are quietly assuming away: a partial build, a time-limited trial, a hybrid approach, a deferral. When you force a binary, you prevent the group from finding solutions that might dominate both listed options.
Fix: After writing your options, ask "what's the version of this that's neither of these?" and "what would a risk-averse smart person do instead?" Add the answer as Option C. If Option C is clearly worse than A and B, fine — but you need to have looked.

**Pitfall 2: Missing the do-nothing option.**
The tell: the options list only active choices, treating inaction as the implicit fallback if no one decides. The problem is that do-nothing is never actually evaluated — it just happens when decision-making fails. If it's not listed, the people who would argue for it can't argue for it explicitly, and its costs and benefits don't get weighed.
Fix: Always include a "do nothing" or "maintain current approach" option. Write one sentence on what that means concretely and what it costs. If do-nothing is genuinely not an option (there's a hard deadline forcing action), note that explicitly — but that almost never turns out to be true.

**Pitfall 3: Anchoring on the first option stated.**
The tell: the discussion gravitates heavily toward whichever option was presented first. Even when other options are listed, they feel like reactions to the anchor rather than independent alternatives. This is anchoring — the first number heard in any negotiation or choice disproportionately influences where the conversation lands.
Fix: When presenting the frame, present all options neutrally before discussing any. Better: present them in a random or alphabetical order rather than in the order you thought of them. Best: ask each person to note their initial reaction to each option independently before discussion begins.

**Pitfall 4: Raising is not deciding.**
The tell: someone surfaces a problem, proposes that the group "needs to decide something about it," and considers their job done. The decision gets raised repeatedly but never framed. Everyone agrees it's important. No one writes the frame.
Fix: Whoever raises a decision should own the frame, or explicitly hand that ownership to someone who accepts it. "We need to decide X" without a named framer and a deadline for producing the frame is just a topic, not a decision-in-progress. The raise should end with "I'll have a decision frame ready by [date]" or "[Name], can you own producing the frame by [date]?"

**Pitfall 5: No deadline.**
The tell: the frame is complete in every way except the decide-by date, which is vague ("soon," "before Q4," "when we have more information"). Without a deadline, the decision ages. It becomes background noise. People stop engaging with it because there's no urgency. It gets superseded by events, or it just silently becomes the do-nothing option by default.
Fix: Ground every deadline in a real trigger from Step 1. If you can't find a real trigger, ask honestly: does this decision actually need to be made right now, or is it a topic masquerading as an urgent decision? If there's a real trigger, the deadline is usually obvious. If there's no trigger, the deadline is probably arbitrary — and an arbitrary deadline is easily ignored.

**Pitfall 6: Solving the easy-to-state version.**
The tell: the question is crisp and answerable, but it's not quite the right question. You've framed something adjacent to the actual problem because the actual problem is harder to name. The easy-to-state version gets decided and implemented, and then it turns out that it didn't solve the thing people were actually worried about.
Fix: After drafting your question, ask "what's the deeper problem this is trying to solve?" and "if we answered this question perfectly, would the underlying concern be resolved?" If the answer to either is no, you've found the real question. Sometimes the framed question is the right level — not every decision needs to be pushed up to first principles. But checking once is cheap.

---

## Terms Used

- **Framing**: The act of converting a vague topic into a crisp, answerable decision question with specified options, constraints, success criteria, a named owner, and a deadline. The frame is the input to decision-making, not the decision itself.

- **Decision vs. discussion**: A discussion is an exchange of information and perspectives on a topic. A decision is a choice among specified options that produces a commitment to a course of action. Discussions can and should inform decisions, but they are not decisions, and confusing the two is one of the most common sources of organizational drift.

- **Do-nothing option**: The explicit option of maintaining the current state, taking no new action, or waiting without a specific trigger. Including it forces genuine evaluation of inaction rather than treating it as the invisible default. Often the right answer; often the unexamined one.

- **Success criteria**: Specific, observable (ideally measurable) outcomes that would indicate, in hindsight, that a decision worked out well. They should be written before the decision is made, not inferred after. Good success criteria are falsifiable — it should be possible for them not to be met.

- **Constraints**: Facts about what is not negotiable for this decision — budget ceilings, regulatory requirements, prior commitments, resource limits. Constraints reduce the option space to what is actually achievable. Preferences are not constraints, and conflating them causes frames to be either too restrictive or disputed during decision-making.

- **Decision owner**: The single named individual accountable for making the call, communicating it, and tracking whether success criteria are met. Ownership is not the same as authority to decide alone — the owner can and should gather input — but when inputs conflict, the owner breaks the tie. Committees cannot own decisions.

- **Deadline (decide-by date)**: The date by which the choice must be made — not the date by which implementation must complete. A grounded deadline is tied to a real trigger (a contract signing, a sprint start, an escalating cost). An ungrounded deadline is arbitrary and will be moved.

- **Default (decision)**: What happens if no explicit decision is made — usually the status quo, the option with the most institutional inertia, or whoever acts first. Making the default explicit is one function of the do-nothing option. When no decision is made, a default is still chosen — it just isn't examined.

- **Anchoring**: The cognitive bias by which the first piece of information encountered disproportionately influences subsequent judgment. In decision framing, the first option listed often anchors the discussion, making other options feel like reactions rather than independent alternatives.

- **Two-way door**: A reversible decision — one where the cost of undoing the choice, if it turns out to be wrong, is low enough that speed of deciding is more important than depth of analysis.

- **One-way door**: An irreversible or very costly-to-reverse decision — one where getting it wrong is expensive enough to justify significant additional deliberation, information-gathering, and care in framing.

- **Decision rot**: The state in which a decision that should be made keeps aging without being decided, consuming ongoing low-level attention, preventing forward progress, and often resolving itself by drift into the default rather than by conscious choice.

- **Conviction theater**: Presenting high confidence in a direction without having done the analysis to support that confidence. Common in decision framing when one option is advocated for loudly before the frame has even been completed.

---

## Going Deeper

### Read

The concept of "framing effects" in decision science is well-documented in Kahneman's work on prospect theory — how the same choice produces different decisions depending on whether it's presented as a gain or a loss. That's a different kind of framing from what this lesson covers (we're building a frame, not studying how frames manipulate), but it's worth understanding that the structure of a question is not neutral. How you word the options influences the outcome. Writing frames carefully is a small act of epistemic hygiene against your own tendency to advocate through structure.

Roger Martin's work on strategic choice — particularly his "playing to win" framing — gives a practical model for distinguishing between aspirations (what we want to be true) and real strategic choices (what we will do and not do). The discipline is similar: force the fuzzy aspiration into specific, mutually exclusive options.

### Practice

Take one real fuzzy topic that has been discussed in your work or life without resolution. Apply the seven-step workflow. Fill out the decision frame template completely. Pay special attention to Step 3 — enumerate every option you can think of, including do-nothing and wait. Then ask someone else to review the frame before you discuss the solution.

Notice what you learn. Almost always, writing the frame reveals either an option you hadn't considered, a constraint that turns out to be contested, or a disagreement about the success criteria that was invisible during discussion.

### Bridge to Rung 4 — Calibrating Uncertainty

Once you have a frame, you have something to be uncertain about. The options are named. The question is crisp. Now the work is to figure out which option to choose — and that requires reasoning about the probability that each option leads to the outcomes you want.

Rung 4 takes on the mechanics of that reasoning. How confident should you actually be that Option A works? What's your track record on similar calls? Are you confusing inside-view confidence (this feels like it will work) with outside-view evidence (how often do similar moves succeed)? Can you name a number — even a rough one — instead of hiding behind "likely" or "probably"?

The frame from this rung gives you a crisp input. Calibration from Rung 4 gives you the tools to reason honestly about the outputs. Together, they are the foundation of everything that follows.
