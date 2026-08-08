# L06 — Performance Management & the Hard Cases

> **Clarity is kindness when someone is struggling**: naming the gap early, specifically, and with a real path forward is more humane than silence followed by a surprise — and it's the only version that gives the engineer a real chance to succeed.

**Tier:** Intermediate  ·  **Lesson handle:** A written performance narrative for a struggling direct report — the specific gap, what support has been offered, what the engineer needs to demonstrate and by when, and how you will assess it.

---

## Intuition

You have an engineer who has been underdelivering for three months. Their PRs are late and often incomplete. In sprint reviews, they commit to work they don't finish. You've been hesitant to address it directly because they seem to be trying hard, the team dynamic is good, and the conversation feels expensive. You've dropped hints. You've adjusted their workload downward. You've hoped it would resolve itself.

It doesn't. At the six-month review, you document the issues formally. The engineer is blindsided. They feel ambushed. They say no one told them. And they're partially right — you told them around the edges, but you never said directly: "You are not meeting the performance bar for your level, here is what that means, and here is what has to change."

That conversation is the one that would have helped them. You avoided it thinking you were being kind. You were actually being unkind in a slow way — letting a problem they could have addressed compound until it became a formal event.

Performance management, done well, is an early intervention. Done poorly, it is a late accounting.

---

## What's Actually Happening

### Why managers avoid naming underperformance

The forces that keep managers from having the early, direct performance conversation are real:

**The relationship is at risk.** Naming performance problems feels like putting the relationship in jeopardy. Engineers who feel criticized can become defensive, distant, or disengaged. The manager fears the conversation will make things worse.

**The problem might resolve itself.** There is always a plausible story where this quarter was unusual — the engineer had a personal situation, the project was unclear, the team was understaffed. Waiting to see if the next quarter is different feels reasonable.

**It requires certainty.** Naming underperformance feels like a verdict. What if you're wrong? What if the bar wasn't clear? What if it's your management that's the problem?

All of these concerns are real. But they don't justify the alternative, which is allowing an engineer to operate below the bar for months, sometimes years, without clear feedback — until the problem has compounded into something that is much harder to address, and much more expensive for everyone.

### The performance conversation, stage by stage

**Stage 1: Early observation.** The first time you notice a gap, name it in that week's 1:1, using SBI. Not a formal conversation — a direct observation. "In this sprint you said the feature would be done and it wasn't. That's the second time this sprint. I want to understand what's getting in the way." This is not a performance conversation. It's feedback that might become one.

**Stage 2: Pattern recognition.** If you see the same gap two or three times, name the pattern. "I've noticed three sprints in a row where commitments slipped. That's a pattern I want to address directly. Is something going on?"

**Stage 3: Direct performance conversation.** If the pattern persists after direct feedback, you have a performance issue. A performance conversation is distinct from a feedback conversation: it names the standard explicitly, states that the current behavior is not meeting it, describes what needs to change and by when, and establishes that this is a serious concern — not just one observation among many.

**Stage 4: Performance Improvement Plan (PIP) if needed.** A PIP is a formal, documented, time-bounded plan with specific criteria for success. It is not primarily a legal document — it is a structured last effort to help someone succeed. If the engineer meets the PIP criteria, they stay and the issue is resolved. If they don't, the separation decision becomes clear and defensible.

### The performance conversation structure

A direct performance conversation has a clear structure:

1. **Name the standard**: "At the senior level here, we expect engineers to consistently deliver commitments, to surface blockers early, and to own the quality of their output."

2. **Name the gap, specifically**: "Over the last three sprints, you've missed four of seven commitments. In two of those cases, you surfaced the blocker the day of the deadline rather than earlier. In one case, the code that shipped had bugs that should have been caught in your own testing."

3. **Ask for their perspective**: "What's your understanding of how this period has gone? Is there context I'm missing?" Listen. Don't argue, but don't let the conversation become a negotiation about whether the gap exists.

4. **State what needs to change and by when**: "Over the next four weeks, I need to see you hit your sprint commitments and surface blockers at least two days before a deadline. That's the standard."

5. **Offer support**: "What do I need to do to help you get there? Are there blockers in your work or your environment that I should address?"

6. **Document it**: After the conversation, send a summary email or add a note to the shared record. Not to create a paper trail for an exit — to make the conversation real and to give them something concrete to return to.

### The hardest cases

**The engineer who is technically skilled but behaviorally problematic.** They ship excellent code and leave a trail of interpersonal damage. They interrupt junior engineers, dismiss ideas they disagree with, go around process when they think it's inefficient. The instinct is to protect them because they're technically valuable. The cost is team health, culture, and the morale and tenure of the engineers around them. Technical skill is not a shield against behavioral accountability. The performance conversation here is about the behavior and its impact on the team, not about the technical output.

**The engineer who used to perform well and has stopped.** Disengagement is a performance issue, but it's also usually a signal. Before naming the performance gap, understand what changed. A great engineer who has disengaged has often already decided to leave, or is dealing with something personal, or has lost connection to the purpose of their work. The conversation starts with curiosity, not accusation.

**The engineer who is clearly in the wrong role.** Sometimes the performance issue isn't the engineer's capability — it's a mismatch between their skills and the job. An excellent IC who was promoted to management and is struggling is not a performance failure; they may be a placement error. The appropriate response might be a role change, not a PIP.

**The engineer who needs to leave.** Eventually, some performance processes end in separation. This is one of the most difficult moments in management and one of the most important to do well. A separation handled with clarity, fairness, and dignity — the engineer understands why, the process was unambiguous, they were given a real opportunity to succeed — is hard but clean. A separation handled with delay, ambiguity, or sudden escalation is damaging to the engineer, to the team, and to your credibility as a manager.

### What PIPs are and aren't

A PIP is:
- A structured, documented, time-bounded plan with specific, observable success criteria.
- A genuine attempt to help the engineer succeed.
- The formal version of what should already have been said clearly in previous conversations.

A PIP is not:
- The first time the engineer hears there's a problem.
- A formality before a predetermined exit.
- A replacement for the direct conversations that should have happened earlier.

If you're initiating a PIP and the engineer is genuinely surprised by it, the earlier stages of this process failed. The PIP is the last stage, not the first.

---

## The Workflow (copy this)

**Step 1: Name the gap to yourself before naming it to them.**
Write down: what specifically is the performance issue? What have you observed, when? What standard are they not meeting? If you can't write this in specific, behavioral terms, you're not ready for the conversation.

**Step 2: Have the early conversation, not the late one.**
If you've seen two instances of the same gap, that's enough to name the pattern. Not as a formal event — as a direct observation in the 1:1. The goal is that the engineer knows this is a concern before it becomes a formal performance process.

**Step 3: Separate "what support do you need" from "what you need to change."**
These are both part of the conversation, and they can coexist. But they're different. "What do you need from me" is you offering support. "Here's what needs to change" is you holding the standard. Don't let support-offering become a substitution for standard-holding.

**Step 4: Document the conversation, not for HR, for them.**
After a direct performance conversation, send a note summarizing what was discussed: the concern, the standard, what needs to change, the timeline, and the support you're offering. This is not adversarial — it's a shared reference point.

**Step 5: Follow through on the timeline.**
If you said you'd reassess in four weeks, reassess in four weeks. Nothing undermines a performance process more than a manager who names a standard and then forgets to check.

---

## Produce the Artifact

The handle for this lesson is a **performance narrative** for one engineer who is struggling (real or constructed). Use this template:

```markdown
## Performance Narrative — [Engineer Name]

**Date:**
**Current level:**

### The gap (specific and behavioral)
In [timeframe], I have observed the following:
- [Specific observation #1: situation, behavior, impact]
- [Specific observation #2]
- [Specific observation #3]

This pattern indicates the engineer is not meeting the expectations for [level] in the area of [specific domain].

### What support has been offered
- [What you've done or offered — workload adjustment, additional context, coaching conversations, pairing]
- [Previous feedback conversations and when they happened]

### What needs to change and by when
**Standard:** [What the level requires, stated specifically]
**Expected behavior:** [What you need to see in the next [X] weeks]
**Success looks like:** [How you will know the standard is being met]
**Timeline:** [Specific date for reassessment]

### Next step
[ ] Continue monitoring with weekly check-ins
[ ] Formal performance conversation (using this document)
[ ] Performance Improvement Plan (if the direct conversation doesn't result in change)
```

---

## Pitfalls

**Pitfall 1: Waiting for certainty before naming the issue**

The tell: you tell yourself you'll say something when you have more data, when the pattern is clearer, when you're sure it's a real issue and not just a hard quarter.

Fix: two or three instances of the same gap are a pattern. You don't need five. The cost of naming a concern that turns out to be a rough patch is a conversation. The cost of waiting until it's undeniable is months of unaddressed performance drift, a harder conversation, and a more damaged relationship.

---

**Pitfall 2: The performance conversation that doesn't name a standard**

The tell: you tell the engineer that things need to improve, that you've noticed some issues, that you want to see more. But you don't say what the standard is and what specifically they need to demonstrate.

Fix: every performance conversation needs a specific standard and a specific behavioral description of what meeting it looks like. "Better" is not a standard. "Committing to sprint work you've sized yourself and delivering it without missing more than 20% of commitments per sprint" is a standard.

---

**Pitfall 3: Making the PIP punitive**

The tell: the PIP criteria are so demanding that meeting them is essentially impossible. The PIP is being used to build a case for exit, not to give the engineer a real chance.

Fix: PIPs should set a bar the person could actually reach with genuine effort. If you've already decided the person needs to leave, a PIP that sets them up to fail is dishonest and often legally problematic. Make the decision and handle the separation; don't use process as camouflage.

---

**Pitfall 4: Conflating a culture problem with a performance problem**

The tell: an engineer is performing well technically but creating friction on the team — and you're running the same performance process you'd run for someone missing deliverables.

Fix: behavioral issues (team dynamics, communication style, treatment of colleagues) require their own direct conversation, framed around the specific behaviors and their impact on the team. The standard is different from a technical delivery standard, but it is equally firm. Name the behaviors in SBI form and hold the standard.

---

## Terms Used

- **Performance gap**: The specific, observable difference between what an engineer is doing and what is expected at their level.

- **Performance Improvement Plan (PIP)**: A formal, documented plan with specific criteria for success, given to an engineer who is not meeting the performance bar. Not a firing notice — a last structured opportunity.

- **Standard**: The specific, observable behavior or outcome that constitutes meeting expectations at the engineer's level. Must be named explicitly in any performance conversation.

- **Early intervention**: Naming a performance concern when it is still a pattern of two or three observations, rather than waiting for it to be undeniable. The most important habit in performance management.

- **Separation**: The process of ending an employment relationship. Handled well: clear, fair, kind, with real prior notice. Handled poorly: sudden, ambiguous, or used to punish rather than resolve.

---

## Going Deeper

**Read:** Kim Scott's *Radical Candor* — specifically the chapters on not letting problems fester and on having direct conversations before they become formal processes.

**Read:** Ben Horowitz's *The Hard Thing About Hard Things* — the chapter on laying people off and the emotional reality of performance management at a startup is one of the most honest treatments of this material.

**Practice:** Think of an engineer on your team whose performance you've been uncertain about. Write out the performance narrative template for them. If you can fill it out with three specific observations, you probably owe them a direct conversation. If you can't, you need to observe more carefully before you can have that conversation well.

**Bridge to L07 — Mentoring a Junior Engineer:**

Performance management is about maintaining the bar. Mentoring is about actively growing someone toward it — especially engineers who are early in their career and need explicit scaffolding, modeling, and a structured path from uncertain to capable. L07 covers what effective mentoring looks like at the junior level, where the time investment is highest and the compounding return is largest.
