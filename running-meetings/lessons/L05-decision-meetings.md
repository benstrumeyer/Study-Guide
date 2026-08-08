# L05 — Decision Meetings — Frameworks & Capturing the Decision

> **The hardest meeting type**: decisions require a named decider, a framed choice, and a recorded outcome — and most decision meetings fail because they omit at least one of the three.

**Tier:** Intermediate · **Lesson handle:** Run a decision meeting with an explicit decider, a stated decision frame, and a written decision record produced before anyone leaves.

---

## Intuition

A team of six meets to decide whether to add a new consent checkpoint to the panel onboarding flow. The context is complex: legal wants it, product worries it will kill conversion, engineering says it is straightforward but needs a decision on the scope. The meeting runs fifty-five minutes. People are engaged. Every concern gets airtime. At minute fifty-eight, the founder says "okay, let's go with option B." Two people nod. The meeting ends.

Three days later: the engineer who owns the implementation has started on option A because she thought "let's go with option B" was a preference, not a decision. The product manager has sent a message to legal saying the team decided to defer until Q2. The founder thinks the build is in progress.

What failed was not the discussion. The discussion was fine. What failed was that no one named the decision being made, no one confirmed who had authority to make it, and no one wrote it down before the meeting ended. "Let's go with option B" is not a decision record. It is a sentence that three different people heard three different ways.

---

## What's Actually Happening

### Discussion is not a decision

The single most common failure in decision meetings is conflating discussion with decision. A rich discussion where everyone shares views and reaches apparent consensus is not a decision unless:

1. A specific choice was named.
2. Someone with authority committed to it.
3. It was written down.

Without these three things, the group has had a conversation, not made a call. The difference becomes visible within forty-eight hours, when people act on their individual interpretations of what happened.

This is not pedantic. Organizations fail to execute good decisions every day because nobody wrote them down clearly enough. The failure is upstream of implementation — it is in the meeting itself.

### Naming the decider

Every decision needs a named decider: the one person who makes the final call when the group cannot reach consensus. This is not a committee. It is one human being.

Naming the decider is uncomfortable because:

- It implies someone's authority over others.
- It suggests the others' input might not determine the outcome.
- It forces accountability — if the decision goes wrong, the decider's name is on it.

All of these are true, and all of them are features, not bugs. A decision with no named decider is a decision that will be relitigated the moment it becomes inconvenient, because no one is accountable for it.

Frameworks for naming the decider:

**DACI**: Driver (runs the process), Approver (makes the final call), Contributors (give input), Informed (receive the outcome). In most engineering decisions, the Driver is the tech lead or PM who owns the process, the Approver is whoever has the organizational authority for this class of decision, the Contributors are the engineers and stakeholders whose input shapes the choice, and the Informed list is everyone else who needs to know.

**Single Accountable Owner (SAO)**: simpler than DACI — one person owns the decision, period. Everyone else can advise. This is more appropriate for high-velocity environments where the DACI overhead is too heavy.

The key move is to name the decider in the meeting invite, not during the meeting. When the question of "who decides?" comes up during a contested discussion, the room has already partially committed to positions, and naming a decider at that point feels like overriding the consensus. Naming it in the agenda removes the drama.

### The decision frame

A decision frame is a one-paragraph statement of what is being decided. It includes:

- **The choice**: what options are being considered.
- **The constraints**: what must be true of any acceptable answer.
- **The success criteria**: how you will know, in three to six months, whether the decision was right.
- **What is out of scope**: decisions that look adjacent but are not being made today.

Writing the decision frame before the meeting is the most leveraged facilitation move available. It forces a reckoning with the actual choice being made — which often turns out to be different from what was assumed — and it gives the discussion a guardrail. When conversation drifts to an out-of-scope question, the facilitator can point to the frame: "That is a good question, but it is out of scope for today's decision. Let me park it."

Decision frames are most valuable for decisions that are complex, contested, or irreversible (see [Decision-Making Under Uncertainty](../../decision-making/_index.md) for the fuller treatment of reversibility). For routine decisions, the frame is a sentence, not a paragraph.

### Reaching commitment: consensus vs. consent vs. mandate

Decision meetings fail in three different ways depending on which resolution method the group is implicitly using, without naming it:

**Consensus** requires everyone to agree. It is the most expensive method and produces the most durable buy-in when it works. When it does not work — when one person's objection can block the group indefinitely — it produces the worst outcomes: either the decision never gets made, or it gets made under the illusion of consensus while the objector quietly rooting against it.

**Consent** requires only that no one objects strongly enough to block. "Can you live with this?" rather than "Do you love this?" Faster than consensus, more honest about disagreement, and often sufficient for decisions that do not require enthusiastic alignment.

**Mandate** is when the decider has heard the input and made the call, regardless of consensus. Fastest, lowest buy-in from those who disagreed. The right tool for decisions where speed matters more than alignment, or where the decider has information or context that others lack.

Naming the method before the meeting starts reduces confusion enormously. "We are going to try to reach consent today. If we cannot, [Name] will make the call." This gives people a clear expectation and prevents the slow erosion of a meeting that is trying to reach consensus on something that should have been a mandate.

### Capturing the decision

The decision record is written before the meeting ends. It does not have to be long. It needs to be specific.

Minimum viable decision record:

```
Decision: [what was decided, in one to two sentences]
Decider: [who made the call]
Date: [today]
Owner: [who is responsible for implementation]
Deadline: [by when]
Assumptions: [what must be true for this to be the right call]
Review trigger: [what would cause us to revisit this decision]
```

The assumptions and review trigger are the pieces most often skipped. They are also the pieces that make the record useful six months later, when someone is wondering why the decision was made and whether it should be revisited. Without them, the decision record is just a changelog entry. With them, it is organizational memory.

Where the record lives matters. A decision record in a Slack message disappears into history. A decision record in a persistent, searchable location — a Notion page, a Confluence doc, a repo DECISIONS.md — is legible to future team members and reviewable at retrospective time.

### The disagreement that persists

Some decision meetings end with genuine commitment. Some end with sullen compliance. The difference is visible within a week: the person who genuinely committed executes the decision; the person who is sullen complies with the letter while creating friction at every opportunity.

You cannot always produce genuine commitment. But you can create the conditions that make it more likely:

1. Make the dissent visible and on the record. "I want to note that [Name] has concerns about X. Those concerns are in the notes. We are proceeding anyway." This is not embarrassing the dissenter — it is honoring their view while moving forward. The disagree-and-commit norm (see [Decision-Making Under Uncertainty, L08](../../decision-making/lessons/L08-disagree-and-commit.md)) only works if the disagreement was actually heard before the commit was asked for.

2. Separate the agreement to implement from the agreement with the decision. You can ask someone to execute a decision they disagree with. You cannot ask them to pretend they agree with it. These are different requests.

3. Have the one-on-one follow-up conversation with the person who objected. Thank them for the input. Explain the reasoning that drove the call. Ask if they have what they need to implement it. This conversation converts a significant percentage of sullen compliance into genuine commitment.

### The panel-company example

At a panel company, the team needs to decide whether to build a new screener in-house or use a third-party vendor. The constraints: the vendor is faster, but the in-house option gives them better control over PII handling, which is essential for the healthcare panels they are targeting. This is a one-way door — once the vendor is integrated into the flow, switching costs are high.

A good decision meeting: the agenda names the decision frame (build vs. buy, constraints listed), the decider (CTO, because this is an architectural choice with compliance implications), and the format (thirty minutes of input from engineering and data leads, fifteen minutes of deliberation, fifteen minutes to write the record). The contributors know in advance that they are advising, not deciding. The CTO has read the pre-read. The decision is made and recorded before the meeting ends.

A bad version of the same meeting: ten people in a room, no named decider, the vendor's sales rep is on the call, and the meeting ends with the phrase "let's keep evaluating."

---

## The Workflow

**Before the meeting:**

1. Write the decision frame: what is being decided, the options, the constraints, the success criteria, and what is out of scope.
2. Name the decider in the agenda.
3. State the resolution method (consensus, consent, or mandate).
4. Prepare the decision record template in the meeting notes doc, blank and ready to fill.

**During the meeting:**

1. Open by reading the decision frame. Ask if anyone has a different understanding of what is being decided.
2. Gather input (from Contributors, using turn-taking techniques).
3. Name where the group has aligned and where it has not.
4. Call the decision: either the group has reached consent, or the decider makes the call.
5. State the decision out loud, explicitly: "We are deciding X."
6. Fill in the decision record together, in the meeting.

**After the meeting:**

1. Publish the decision record to the shared location.
2. Communicate the decision to the Informed list.
3. Have the follow-up conversation with anyone who dissented.

---

## Produce the Artifact

The handle for this lesson is a **decision record** produced at the end of a real decision meeting:

```markdown
## Decision Record

**Decision title:** [short name]
**Date:** [date]
**Decider:** [name and role]
**Resolution method used:** Consensus / Consent / Mandate

**Decision frame:**
- What was decided: [one to two sentences]
- Options considered: [list]
- Constraints: [list]
- Out of scope: [what was explicitly not decided today]

**The decision:**
[Specific statement of what was chosen]

**Owner:** [who implements]
**Deadline:** [by when]

**Key assumptions:**
- [What must be true for this to be correct]

**Dissent on record:**
[Name any objections that were heard and not resolved, and who holds them]

**Review trigger:**
[What would cause us to revisit this? Date or condition]
```

---

## Pitfalls

**Pitfall 1: Mistaking discussion quality for decision quality**

The tell: the meeting was engaging and everyone contributed, so it feels like something was accomplished — but there is no written record and no named owner.

Fix: separate the quality of the discussion from the quality of the decision output. A great discussion that produces no decision is a great discussion, not a decision meeting. The close is what converts discussion into decision.

---

**Pitfall 2: Consensus theater**

The tell: everyone nods, but nobody is actually committed. The decision will be relitigated the first time something does not go smoothly.

Fix: the consent check is more honest than the consensus check. Ask explicitly: "Can everyone live with this and execute it?" The person who cannot should be heard before the meeting ends, not after.

---

**Pitfall 3: Decision by exhaustion**

The tell: the decision was "made" because the meeting ran to sixty minutes and everyone wanted it to be over. The first person to say something definitive carried the room.

Fix: if the decision is genuinely undecided at the end of the time budget, the right move is to name that and use the mandate: "We've heard the range of views. [Decider], what's your call?" A decision made by exhaustion is not a decision — it is a guess with a time-stamp.

---

**Pitfall 4: Skipping the assumptions**

The tell: the decision record says "we decided X" but not why, or on what basis, or what would need to be true for X to be wrong.

Fix: the assumptions are what make a decision record useful for the future. Six months from now, the question is not just "what did we decide?" but "was this the right call given what we knew?" Without assumptions, you cannot answer the second question. Write at least two assumptions per decision.

---

## Terms Used

- **Decision frame**: A written statement of what is being decided, the options, constraints, success criteria, and what is out of scope.
- **Decider**: The named person who makes the final call on a decision. One person, not a committee.
- **DACI**: Driver, Approver, Contributor, Informed — a framework for assigning decision roles.
- **Consensus**: A resolution method requiring everyone to agree. High cost, high durability.
- **Consent**: A resolution method requiring only that no one objects strongly enough to block. Faster and often sufficient.
- **Mandate**: The decider makes the call after hearing input. Fastest, lowest buy-in from dissenters.
- **Decision record**: A written artifact capturing what was decided, who decided, the assumptions, and what would trigger a revisit.
- **Disagree and commit**: The norm in which a dissenting team member states their disagreement on the record, then executes the decision wholeheartedly.

---

## Going Deeper

**Read:** [Decision-Making Under Uncertainty](../../decision-making/_index.md) — this guide's sibling guide goes deeper on the reasoning behind decisions, how to calibrate uncertainty, and how to write durable decision records.

**Read:** Jeff Bezos's 2016 letter to shareholders has a widely-cited treatment of Type 1 vs. Type 2 decisions (one-way vs. two-way doors) and the failure mode of applying heavyweight decision process to lightweight decisions.

**Bridge to L06 — Standups, Planning & Retros:**

You now know how to run a decision meeting well. L06 covers the recurring meeting types — standup, planning, retro — that form the cadence of most engineering teams. Each has a specific purpose it is designed to serve, and each has specific failure modes when that purpose drifts.
