# L03 — Feedback Models: SBI and Radical Candor

> **The content and the relationship together**: specific behavioral feedback delivered in a context of genuine care is the only kind of feedback that reliably changes behavior — vagueness protects the giver, not the recipient.

**Tier:** Novice  ·  **Lesson handle:** Three written feedback observations using the SBI template (two positive, one corrective) for real situations with a real direct report.

---

## Intuition

An engineer on your team has been cutting corners in code review — approving PRs with minimal comments, missing obvious issues. You've noticed. You decide to address it in the 1:1.

Here is what most managers actually say: "Hey, I just want to make sure we're being rigorous in code reviews. Quality is important to us as a team."

The engineer nods. The behavior doesn't change. Two weeks later you notice the same thing. You bring it up again, slightly more pointedly. The engineer feels like they're being nagged for something vague, and you feel like your feedback isn't landing.

The feedback didn't fail because you were too soft. It failed because it wasn't feedback — it was a general statement about a value. The engineer didn't know what specific behavior you saw, in what specific context, or why it mattered. Without those three things, there's nothing concrete to change.

Now imagine instead: "In the review of Maria's auth refactor on Tuesday, you approved it with one comment and no questions about the session management changes. That code went out and caused the login timeout bug on Thursday. I need you to review changes in that part of the stack with more depth — that's a critical path."

Now the engineer knows exactly what they did, when, and what happened because of it. That feedback can be acted on.

---

## What's Actually Happening

### Why feedback is hard to give

Most managers avoid giving real feedback for the same reason most people avoid hard conversations: it is uncomfortable, the outcome is uncertain, and the social cost of getting it wrong feels high. "What if they get defensive? What if they think I don't like them? What if I'm wrong?"

The result is that most feedback either doesn't happen at all, or happens in a form so hedged and gentle that the message doesn't arrive. This feels kind. It is not. Withholding feedback that someone needs to grow is a failure of care disguised as politeness.

Kim Scott named this pattern **ruinous empathy**: the manager cares about the person but cannot bring themselves to say the hard thing, because the discomfort of the moment feels unkind. The engineer never gets the signal they need to change. They may get surprised in a performance review, or not get the promotion they expected, or leave for a new role with the same blind spot intact. The kindness was actually a disservice.

### The SBI model

SBI stands for **Situation, Behavior, Impact**. It is a three-part structure that turns vague feedback into specific, actionable feedback.

**Situation**: The specific context in which the behavior occurred. Not "you always" or "lately" — a named moment. "In the sprint planning meeting Tuesday" or "when you were presenting the architecture proposal to the client last week" or "during the on-call rotation last month."

Why it matters: without a specific context, the engineer can't reconstruct the moment in their own memory and test their own behavior against your description. They're arguing about a generalization.

**Behavior**: What the person actually did or said, in observable terms. Not your interpretation of their motivation, not a character judgment — the behavior you could have filmed with a camera. "You interrupted the junior engineer three times" not "you were dismissive." "You told me the timeline was fine in the meeting and then Slack'd me an hour later saying it wasn't" not "you weren't being transparent."

Why it matters: behavior can be changed. Character cannot. When feedback attacks character ("you're careless") the person defends their identity. When feedback names behavior ("you merged without tests") they can actually act on it.

**Impact**: The specific effect of that behavior on something that matters. The team, the product, the customer, the relationship, the project. "That cost us a day of debugging." "The junior engineer shut down in the second half of the meeting." "The client left unsure whether we could deliver."

Why it matters: impact is what makes feedback feel real rather than pedantic. Most people, when they learn the actual consequence of their behavior, want to change it. They weren't aware the effect was happening. Impact closes the loop between the action and the consequence.

Put together: "In [situation], you did [behavior], and the impact was [impact]."

This structure works for positive feedback too — and positive feedback is more powerful when it's specific. "Good work this week" lands and disappears. "In the customer escalation call Thursday, you listened to the complaint fully before responding, and the customer's tone shifted completely. That's exactly how to handle that type of situation — and it saved the account." That lands and teaches.

### Radical Candor

SBI is the structure. Radical Candor is the relational frame.

Kim Scott's framework has two axes:

- **Care personally**: You genuinely care about the person's wellbeing, growth, and humanity — not just their performance.
- **Challenge directly**: You tell them the truth, clearly, even when it's uncomfortable.

The four quadrants:

**Radical Candor** (high care, high challenge): The target. "I'm saying this because I want you to grow, and here's the truth." Feedback given in this frame lands differently — the engineer knows you're in their corner even as you name the problem.

**Ruinous Empathy** (high care, low challenge): The most common failure mode for managers who care. You care too much about the discomfort of the moment to say the thing that needs to be said. The feedback never arrives, or arrives so softened it doesn't register. This is the "kind" failure.

**Obnoxious Aggression** (low care, high challenge): You challenge directly but you've given no signal that you actually care about the person. The feedback is technically accurate but lands as an attack. The engineer becomes defensive, not receptive. This is the "brutal honesty" failure — honesty without the humanity.

**Manipulative Insincerity** (low care, low challenge): Political, vague, non-committal non-feedback. "Great job" when it wasn't. Nodding while privately thinking the work was poor. This is the most corrosive quadrant — it destroys trust when the person eventually learns the gap between what was said and what was meant.

The practical implication: before you give feedback, build enough of a relationship with the person that they believe you care about them. Without that foundation, direct feedback reads as cold criticism. The 1:1s in L02 are not just logistics — they are how you build the relationship that makes feedback possible.

### When to give feedback

**Positive feedback**: as soon as you observe it. Delayed positive feedback loses specificity and loses the reinforcement signal. "That was excellent on Thursday" is weaker than telling them Thursday afternoon.

**Corrective feedback**: soon — within a few days — but after the moment has passed. Corrective feedback given in the heat of the moment (during the incident, right after the meeting) often lands as emotional and personal. Give it when you've had time to structure it clearly and when the engineer is in a state to hear it.

**Corrective feedback given privately**. Positive feedback can be given publicly (and often should be). Corrective feedback in front of others creates shame rather than learning.

**Corrective feedback given consistently**: the corrective feedback that never lands is the one that only appears at the six-month review after the problem has been festering for months. Consistent, timely feedback — including small course corrections in 1:1s — prevents the need for the high-stakes conversation.

### The feedback conversation

A corrective feedback conversation has a natural shape:

1. State the observation in SBI form. Be direct. Don't lead with a positive to "sandwich" the negative — it muddies the signal.
2. Ask for their perspective. "How did that land for you? Did you see it the same way?" This is not an invitation to relitigate the feedback — it's an acknowledgment that you might be missing context.
3. Listen. Sometimes there's context that changes the picture. More often, the engineer acknowledges the impact and the conversation moves to what changes.
4. Ask what they'll do differently. Don't prescribe — ask. "What would you do differently next time?" If they're stuck, offer a suggestion.
5. Express confidence that they can make the change. Not empty reassurance — genuine belief that this is fixable.

---

## The Workflow (copy this)

**Step 1: Collect observations, not judgments.**
When you notice something worth feeding back on, write it down immediately: the situation, the behavior, the impact. Don't let it become a general feeling about the person's character. "Monday 2pm planning: interrupted Priya twice while she was explaining the data model. Priya got quieter for the rest of the meeting." Not: "disrespectful to junior engineers."

**Step 2: For each observation, categorize: positive or corrective? Is this a pattern or a one-off?**
Single observations of small behaviors can be positive reinforcement but may not warrant a corrective conversation. A second occurrence of the same corrective observation is a pattern — it warrants a direct conversation, not another silence.

**Step 3: Write the SBI draft before the 1:1.**
"In [situation], you [behavior]. The impact was [impact]." Keep it to two or three sentences. Read it aloud. Does it sound like a judgment on character, or a description of a behavior and its consequences? If it's the former, rewrite.

**Step 4: Deliver it early in the 1:1, not at the end.**
Feedback buried at the end of a 1:1 gets the least time and attention, and gives the engineer no time to process or respond. Deliver corrective feedback near the start: "I want to share something I observed this week that I think is worth discussing."

**Step 5: Close the loop.**
Two weeks after corrective feedback, revisit: "I want to follow up on what I mentioned about code reviews. Have you had a chance to apply the approach we talked about? What have you noticed?" This signals that the feedback was real, not just a moment, and that you're paying attention.

---

## Produce the Artifact

The handle for this lesson is **three written feedback observations** using SBI. Use this template:

```markdown
## Feedback Observation — [Engineer Name]

**Type:** [ ] Positive  [ ] Corrective

**Situation:** [The specific context — when, where, what meeting/project/interaction]

**Behavior:** [What the person actually did or said — observable, not interpretive]

**Impact:** [The specific effect on the team, project, product, or relationship]

**Delivered?** [ ] Yes, in [1:1 / async / real-time]  [ ] Not yet

**Their response:** [What they said or how they received it, if delivered]

**Follow-up action:** [What you'll watch for / what they committed to / when you'll revisit]
```

Write two positive observations and one corrective. For the corrective, focus on a real, recent situation — not a hypothetical. If you're tempted to soften or generalize the Behavior field, that's the sign you need to get more specific, not less.

---

## Pitfalls

**Pitfall 1: The feedback sandwich**

The tell: you give a positive, then the real feedback, then another positive to end on a high note. "Great work on the deployment... though I did want to mention the test coverage was low... but overall really solid quarter!"

Fix: skip the sandwich. It muddies the signal on both the positive and the corrective feedback. If you have something positive to say, say it in its own moment, when it happened. If you have something corrective to say, say it directly. People are smart — they know what the sandwich means, and they spend the whole time waiting for "but."

---

**Pitfall 2: Attributing motivation or character instead of naming behavior**

The tell: the Behavior field of your SBI draft contains words like "dismissive," "careless," "disrespectful," or "doesn't care about quality." These are interpretations of inner states, not descriptions of actions.

Fix: rewrite until the Behavior field passes the camera test — a camera could have recorded what you're describing. "He approved the PR without running the test suite" passes. "He was lazy about testing" does not.

---

**Pitfall 3: Delivering corrective feedback at the end of every 1:1, or saving it for reviews**

The tell: you've been holding a corrective observation for three weeks because there's never a good moment. Or you're saving "the real feedback" for the quarterly review.

Fix: feedback is perishable. The older it is, the harder it is to reconstruct the specific situation accurately, and the more it has accumulated into a character judgment rather than a behavioral observation. Give corrective feedback within the week, while the situation is fresh.

---

**Pitfall 4: Mistaking "they didn't argue" for "they heard it"**

The tell: you gave the feedback, the engineer nodded, you moved on. At the next 1:1 you notice the behavior hasn't changed. You feel like they ignored you.

Fix: closing the loop is part of the feedback. The behavior change is the confirmation of receipt. If the behavior didn't change, follow up: "I mentioned X a few weeks ago. I haven't seen a change. What's getting in the way?"

---

## Terms Used

- **SBI (Situation, Behavior, Impact)**: A three-part structure for delivering specific, actionable feedback. Situation names the context; Behavior names what the person did in observable terms; Impact names the effect on something that matters.

- **Radical Candor**: Kim Scott's framework — care personally and challenge directly. The quadrants are: Radical Candor (the goal), Ruinous Empathy (care without challenge), Obnoxious Aggression (challenge without care), Manipulative Insincerity (neither).

- **Ruinous empathy**: Caring about someone's feelings so much that you can't deliver honest feedback. The most common failure mode for managers who genuinely care about their team.

- **Camera test**: A check for the Behavior field — if a camera could have recorded it, it's behavioral. If it requires inference about character or motivation, it's not behavioral and needs to be rewritten.

- **Feedback loop**: The time between a behavior and the feedback that helps the person adjust. Short feedback loops accelerate growth. Long loops (quarterly reviews, annual performance discussions) are not sufficient as primary feedback mechanisms.

- **Pattern vs. one-off**: A single instance of a behavior may be worth a brief positive or no feedback at all. A second instance of a corrective behavior is a pattern that warrants a real conversation.

---

## Going Deeper

**Read:** Kim Scott's *Radical Candor* — the full book, not just the quadrant. The chapter on the specific failure modes (ruinous empathy especially) is where most managers find themselves.

**Read:** Douglas Stone and Sheila Heen's *Thanks for the Feedback* — the companion book written from the receiver's perspective. Understanding how feedback is received changes how you deliver it.

**Practice:** Give one piece of specific positive feedback in SBI form this week. Do not send it in writing first — deliver it verbally, in person or on video. Notice how it lands differently than "great job."

**Bridge to L04 — Coaching vs. Managing:**

Feedback tells someone what to do differently. Coaching helps them figure it out themselves. These are not the same thing, and switching between them at the right moment is one of the most important judgment calls in management. L04 covers when to direct, when to coach, and how to build the coaching muscle — the skill of asking rather than telling.
