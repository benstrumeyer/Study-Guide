# L07 — Mentoring a Junior Engineer

> **The investment that compounds most**: a junior engineer who becomes capable in eighteen months instead of three years doesn't just add capacity — they become the model for every junior who joins after them, and the culture you're building around development starts to replicate itself.

**Tier:** Advanced  ·  **Lesson handle:** A twelve-week mentoring plan for a specific junior engineer — the skills being built, the task progression from observed to independent, the checkpoints, and how you'll know they've arrived.

---

## Intuition

You're building a panel research platform. Verification is core — every panelist identity claim needs to be checked, gamer credentials validated, device integrity confirmed. It's complex, stateful, and the edge cases are subtle. You could assign it to your senior engineer. It would be done in three weeks.

Or you could assign it to your junior engineer, with the senior as mentor, with a real plan for how to scaffold the work. It will take eight weeks. But at the end of eight weeks, you have a junior engineer who understands identity verification from first principles, has written production code in a complex domain, and can own the next verification feature themselves. The senior learned how to explain their own mental models. The codebase got a feature. The team got a stronger engineer.

The faster path is usually the more expensive one, over time.

---

## What's Actually Happening

### What juniors actually need

Junior engineers arrive with varying technical foundations but a common set of gaps: they don't know what they don't know, they haven't developed the pattern recognition that comes from seeing dozens of codebases and incident postmortems, and they're often uncertain about when their work is good enough versus when it needs more.

What they need from a mentor is not primarily more technical knowledge — documentation can provide that. They need:

**Scaffolded exposure**: Tasks structured so that the complexity is introduced incrementally — not thrown at the whole problem at once, not protected from the problem so long that they don't build the muscle.

**Explicit modeling of judgment**: Senior engineers have internalized hundreds of heuristics they apply without noticing. "I don't write a test for this because it's a pure formatting function and the input/output is obvious." "I add a circuit breaker here because this is a third-party service with a history of flakiness." These are not written anywhere. A mentor's job is to make the invisible visible — to narrate the thinking while modeling it.

**Regular, specific feedback**: Junior engineers need feedback at a much higher frequency than senior engineers. Not because they're failing more — because they're learning more. A week without feedback is a week of potentially compounding in the wrong direction.

**Permission to be wrong without consequence to their reputation**: Juniors who feel that mistakes go on a permanent record stop taking the intellectual risks that accelerate learning. The mentor's job is to create a learning environment where the cost of being wrong is a conversation, not a mark.

**Calibration on what good looks like**: Most juniors cannot yet tell whether their work is good. They need a trusted source who will tell them honestly — not to praise everything, not to criticize everything, but to give them accurate signal about where they are relative to the bar.

### The delegation ladder in practice

The progression for any new skill or domain follows a predictable structure:

**I do, you watch**: The mentor does the work, narrating their thinking out loud. "I'm starting with the data model because everything else depends on how we store panelist state. Here's what I'm considering…" The junior observes and asks questions. This phase is underused — most mentors skip straight to "you try."

**We do it together**: The junior takes the lead, the mentor co-creates — suggesting, questioning, course-correcting in real time. Pairing sessions, whiteboard sessions, live code review. The junior is making the decisions but the mentor is present.

**You do, I watch**: The junior works independently on a scoped task, then walks the mentor through what they did and why. The mentor reviews before it ships. Feedback is given after the fact, not during.

**You do, I review**: The junior works independently and submits work for async review. The mentor gives feedback in the review but doesn't observe the process. The junior incorporates feedback.

**You do**: The junior owns the work end to end, from scoping through shipping. The mentor is a resource, not a gatekeeper.

The mistake most managers make is jumping levels — going from "I do, you watch" straight to "you do, I review" without the middle phases. The junior does the work alone, produces something inadequate, and the mentor gives feedback. The junior doesn't know how to incorporate it because they haven't seen the standard demonstrated. The cycle repeats. Progress is slow and demoralizing.

### Mentoring vs. managing vs. coaching

These overlap, and a good mentor uses all three. But they're distinct:

**Managing**: Performance expectations, deliverable accountability, meeting the bar for the role.

**Coaching**: Questions that help the junior find their own thinking. "What would you do if I weren't available?"

**Mentoring**: Sharing your own experience and perspective explicitly. Saying "here's what I would do and here's why." A mentor shares their opinion more directly than a coach does, because the junior doesn't yet have the pattern library to construct the answer themselves. Pretending otherwise and only coaching is often a disservice to juniors — they need the models before they can deviate from them.

### The structured twelve-week plan

A twelve-week mentoring arc for a junior engineer on a specific skill area:

**Weeks 1–2: Orientation and observation.** Define the skill or domain you're building. Identify two or three exemplary pieces of existing work (production code, design docs, incident postmortems) that demonstrate the standard. Walk through them together, narrating what makes them good. The junior doesn't produce yet — they observe and ask.

**Weeks 3–4: Paired work.** Identify a scoped task in the domain. Work on it together, with the junior driving and you co-piloting. The junior makes decisions; you ask questions and flag things they're missing in real time.

**Weeks 5–8: Supervised independent work.** The junior works on progressively more complex tasks independently, submits for review, and incorporates feedback. Weekly sync to discuss what they encountered and what they're still uncertain about. Focus your review feedback on the two or three most important things, not on everything.

**Weeks 9–11: Near-independent work.** The junior owns a real piece of the codebase or a real feature — with review but minimal intervention during the work itself. You review the output and the reasoning, not the process.

**Week 12: Assessment.** What can they do now that they couldn't twelve weeks ago? What would the next twelve-week arc be? Where are they still uncertain? Where have they built genuine judgment?

### What good mentoring looks like in practice at a panel company

Concreting this: a junior engineer mentored on building panelist verification logic.

Week 1: Mentor walks through the existing identity check code, explaining why each step is there, what happens when a step fails, and what edge cases were discovered in production. Junior reads the code after and writes a summary of their understanding.

Week 2: Mentor designs a new device-integrity check live, narrating each design decision. Junior asks questions and proposes alternatives.

Weeks 3–4: Junior implements a small verification step (email bounce check) with daily pairing sessions. Mentor reviews each PR.

Weeks 5–8: Junior implements a gamer credential check with weekly syncs. Mentor reviews PRs but doesn't pair during implementation. Feedback is specific and focused.

Weeks 9–11: Junior owns the full integration of device + identity checks end to end, from design doc through shipping. Mentor reviews design doc before implementation starts and reviews the final PR, nothing in between.

Week 12: Junior can explain the entire verification pipeline, defend their design decisions, and identify the edge cases that remain. They could onboard the next junior engineer into this domain.

---

## The Workflow (copy this)

**Step 1: Define the skill or domain for this mentoring arc.**
Be specific. "Backend development" is not a domain. "Building stateful verification pipelines in our event-driven architecture" is a domain. Specificity tells you what exemplary work to show, what tasks to assign, and how to assess arrival.

**Step 2: Find the exemplary work.**
Identify two or three pieces of existing work that demonstrate what good looks like in this domain. Walk through them with the junior before they start producing anything. Narrate what makes them good.

**Step 3: Map the task progression.**
For each task in the arc, decide which level of the delegation ladder applies: I do/you watch, we do, you do/I watch, you do/I review, you do. Start at the bottom. Move up as they demonstrate readiness.

**Step 4: Set up the feedback rhythm.**
Weekly sync dedicated to the mentoring arc — not just in the general 1:1. This is where you debrief what they encountered, where they got stuck, and what they're uncertain about. Not a status report — a learning conversation.

**Step 5: At week 12, write the assessment.**
What can they do now? What is still a gap? What would the next arc build? Shared with the junior. This is also a career development input — the assessment connects to L05.

---

## Produce the Artifact

The handle for this lesson is a **twelve-week mentoring plan** for a specific junior engineer.

```markdown
## Mentoring Plan — [Engineer Name]

**Start date:**
**Domain / skill being built:** [Specific]
**End-state goal:** [What they can do at week 12 that they can't do now]

### Exemplary work to show first
1. [File / PR / doc link — and what makes it exemplary]
2. [Same]

### Task progression

| Week(s) | Task | Delegation level | What I'm watching for |
|---------|------|-----------------|----------------------|
| 1-2 | [Task] | I do, you watch | [Signal of understanding] |
| 3-4 | [Task] | We do together | [Signal of readiness to work solo] |
| 5-8 | [Task] | You do, I review | [Signal of judgment developing] |
| 9-11 | [Task] | You do (I review output only) | [Signal of ownership] |
| 12 | Assessment | — | [Full review of what changed] |

### Weekly sync structure (30 min)
- What did you work on this week?
- Where did you get stuck, and how did you resolve it?
- What are you still uncertain about?
- What's the one thing from my feedback this week you want to make sure you apply next time?

### Week 12 assessment
- What they can do now:
- What's still a gap:
- Next arc:
```

---

## Pitfalls

**Pitfall 1: Skipping the "I do, you watch" phase**

The tell: you assign the task to the junior and review their output. They produce something substandard. You give feedback. They revise. The feedback doesn't fully land because they haven't seen the standard demonstrated.

Fix: for any new domain, do one piece of work yourself first, narrating the thinking. This is not overhead — it's the most efficient form of knowledge transfer. The junior who has seen how you approach the problem knows what they're aiming for.

---

**Pitfall 2: Over-helping (learned helplessness)**

The tell: the junior always has you to rescue them, so they stop trying to work through problems before coming to you. They're making progress but not developing autonomy.

Fix: introduce "what have you already tried?" as the first response to any question. This isn't gatekeeping — it's ensuring the cognitive work happens before the answer arrives. Gradually increase the expected attempt before they bring you a question.

---

**Pitfall 3: Abandoning the junior when things get busy**

The tell: when there's a sprint crunch, the weekly mentoring sync becomes the first thing to drop. The junior is left in the supervised-independent phase without the supervision.

Fix: treat the mentoring sync as non-negotiable during the arc, for the same reason you don't skip 1:1s in a crunch (see L02). The busiest sprints are when juniors need the most support and are most likely to compound in the wrong direction without feedback.

---

**Pitfall 4: Only coaching when the junior needs models**

The tell: you ask coaching questions when the junior doesn't have the pattern library to answer them. They're not stuck because they haven't thought it through — they're stuck because they've never seen this class of problem before.

Fix: juniors need mentoring (showing the model) more than they need coaching (drawing out their own answer). When the answer is beyond their current pattern library, share your view. Save coaching mode for situations where they have the relevant experience but haven't connected it to the current problem.

---

## Terms Used

- **Delegation ladder**: The progression from "I do, you watch" through increasing ownership levels to "you do" autonomously. A tool for keeping a junior moving forward without dropping them in the deep end.

- **Explicit modeling**: Narrating your own thinking while performing a task — making the invisible heuristics visible so the junior has a model to learn from, not just an output to imitate.

- **Scaffolded exposure**: Introducing complexity incrementally — each task slightly harder than the last, with enough support at each level to succeed before moving up.

- **Learning environment**: A context in which mistakes are met with feedback rather than consequence to reputation, enabling the intellectual risk-taking that accelerates growth.

- **Pattern library**: The set of mental models an engineer has built up from seeing many codebases, incidents, and design problems. Juniors have a small one; seniors have a large one. Mentoring is partly the process of transferring patterns from the mentor's library to the junior's.

---

## Going Deeper

**Read:** Camille Fournier's *The Manager's Path* — the chapters on mentoring, from informal mentor to formal tech lead, are practical and grounded in engineering-specific contexts.

**Read:** Liz Wiseman's *Multipliers* — especially the section on "talent magnets" and how great leaders grow people rather than accumulating them. Applies directly to the mentoring relationship.

**Practice:** This week, find one moment where a junior engineer asks you a question and respond with "let me walk you through how I'd think about this" and narrate your reasoning out loud before giving the answer. Notice how different that is from answering directly.

**Bridge to L08 — Delegation & Building Trust:**

Mentoring a junior engineer is a specific, intensive form of delegation with heavy scaffolding. L08 widens the lens: how do you delegate ownership (not just tasks) to engineers at all levels, and how do you build the trust that makes real delegation possible? The tools are the same delegation ladder — applied at a different pace and with less narration.
