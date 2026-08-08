# L04 — Coaching vs. Managing: Growing People

> **Pull the answer out, don't hand it over**: coaching builds the engineer's capacity to think; managing directs their output. Both are necessary. The skill is knowing which moment calls for which, and having the patience to choose coaching when the temptation is to manage.

**Tier:** Novice  ·  **Lesson handle:** A log of five coaching conversations — the question you asked, what the engineer said, and what you would have said if you'd managed instead — with an assessment of whether you chose the right mode.

---

## Intuition

An engineer comes to your desk. "I'm trying to decide how to structure the consent-audit service — whether to build it as a separate microservice or fold it into the existing user-management service. What do you think?"

You have an opinion. You've built systems like this. You could answer in thirty seconds. In managing mode, you do: "Make it a separate service. The audit trail needs its own scaling profile and we don't want user management to carry that operational overhead." Meeting over.

But now the engineer leaves with your answer. They didn't develop any judgment about how to think through that tradeoff. The next time they face a similar question, they'll come back to you again.

In coaching mode: "What's your current thinking?" You listen. "What are the tradeoffs as you see them?" You listen again. "What would make you lean one way or the other?" Eventually the engineer arrives at roughly the same answer — or a better-reasoned different one — and they did the thinking. The next similar question, they'll work through it themselves.

The managing response was faster. The coaching response was more useful.

---

## What's Actually Happening

### The two modes and when each applies

**Managing** is the mode of direction: you tell the person what to do, how to do it, what the standards are. It's appropriate when:
- The engineer is new and genuinely doesn't have the context or the pattern library to reason about the problem yet.
- The situation is time-critical — there's a production incident and you need specific actions taken in a specific order, right now.
- The decision involves context the engineer genuinely doesn't have and can't quickly get (organizational, strategic, or interpersonal factors above their visibility).
- You've coached and they're still stuck — sometimes you do need to just tell them.

**Coaching** is the mode of development: you ask questions that help the engineer clarify their own thinking, surface what they already know, and arrive at their own answer. It's appropriate when:
- The engineer has the capability to figure this out if given the space and the right questions.
- The goal is to develop their judgment, not just solve this instance.
- They'll face this type of problem again and you want them to own the thinking.
- You have time for the conversation to go somewhere.

The distinction matters because these modes have opposite effects on an engineer's development over time. Consistent managing keeps engineers dependent. Consistent coaching makes them increasingly autonomous. The mistake most engineering managers make is defaulting to managing because it's faster and more satisfying — you get to demonstrate your expertise, the answer is clear, and the problem is solved. Coaching requires patience, tolerance for silence, and trust that the engineer will get there.

### The coaching posture

Coaching requires a specific physical and mental posture: curiosity about the other person's thinking, rather than readiness to share your own.

In practice this means:
- Asking open questions before making any statement of your own view.
- Waiting through the silence after a question rather than filling it. The engineer is thinking. The silence is the coaching moment. Filling it is the managing reflex.
- Asking for their analysis before sharing yours. "What's your read on this?" not "here's my read."
- Following their thread rather than redirecting to yours. If they take the question in a direction you didn't expect, follow it — don't correct course to your predetermined answer.

### Coaching questions that work

A small toolkit of questions covers most coaching situations:

- "What's your current thinking?" — Gets them to start without constraining where they go.
- "What are the tradeoffs as you see them?" — Pushes to the analytical level rather than staying at the option level.
- "What would you do if I weren't available?" — Surfaces the answer they already have but haven't committed to.
- "What's making this hard?" — Distinguishes real uncertainty from anxiety or indecision.
- "What have you already tried?" — Prevents you from suggesting the obvious thing they've already ruled out.
- "What would a great outcome look like?" — Clarifies the success criterion before exploring options.
- "What's your instinct?" — For engineers who over-analyze and under-decide.
- "What would you tell a junior engineer to do here?" — Sometimes explaining to a hypothetical other person surfaces the answer.

The worst coaching question: "Have you considered X?" This is managing with a question mark on it. You're not exploring their thinking; you're leading them to your answer while maintaining plausible deniability as a coach.

### Situational leadership

The classic framework for this is the Hersey-Blanchard Situational Leadership model, simplified: the appropriate management style for a task depends on the combination of the engineer's skill at the task and their motivation to do it.

- **High skill, high motivation**: Delegate. Give them ownership and get out of the way.
- **High skill, low motivation**: Participate. Work alongside, focus on engagement and connection to purpose. Something is wrong in their situation.
- **Low skill, high motivation**: Coach. Guide with questions, provide scaffolding, let them build the judgment.
- **Low skill, low motivation**: Direct. This is a performance problem, not a coaching situation — they need to know what's expected and why it matters before you can develop them.

Applying this practically: before deciding how to respond when an engineer comes to you, read the room. Is this a skill problem or a motivation problem? Is this task in or out of their current wheelhouse? The answer changes your response mode.

### What coaching is not

**Coaching is not abdicating.** "Go figure it out" without questions, scaffolding, or follow-up is not coaching. It's neglect.

**Coaching is not always appropriate.** An engineer in a crisis needs direction. An engineer who is genuinely stuck after trying needs the answer. Ideological commitment to coaching when managing is appropriate is its own failure mode.

**Coaching is not asking questions until they guess your answer.** If you have a clear opinion and you're asking leading questions toward it, you're not coaching — you're running a Socratic manipulation. Either share your view and have a real conversation, or hold it back and let their answer be the answer.

### Developing the coaching muscle

Most engineers who become managers have strong opinions and deep expertise. Those are exactly the things that make coaching hard — the answer is right there, and sharing it feels like using your skills. Coaching requires deliberately downgrading the output of your technical brain.

The practice: next time an engineer brings you a problem and your first instinct is to answer it, ask one question first. Just one. "What's your current thinking?" Then listen. Then decide whether to ask another question or answer. Over time, the reflex to question before answering becomes automatic.

---

## The Workflow (copy this)

**Step 1: When an engineer brings you a problem, pause before responding.**
Ask yourself: does this person have the capability to work through this themselves? Is the situation time-critical? Is the goal development or solution?

**Step 2: Start with a question regardless of mode.**
"What's your current thinking?" is almost always the right first move, even if you're going to end up directing. It tells you what they already know, prevents you from explaining things they already understand, and gives them a chance to arrive at the answer before you provide it.

**Step 3: In coaching mode, track your own impulses.**
Every time you feel the urge to fill silence, share your view, or suggest a specific option, note it (mentally). Let it pass. Ask another question instead. The urge is the signal that you're in the coaching posture.

**Step 4: Know when to switch modes.**
If after two or three coaching exchanges the engineer is still going in circles, or if the situation is time-critical, switch to managing explicitly: "Let me share my view here." The transition doesn't undermine the coaching — it shows you're paying attention to what they need, not ideologically committed to a method.

**Step 5: After the conversation, debrief with yourself.**
Which mode did you use? Was it the right one? What would have happened if you'd done the opposite? Logging a few of these over a few weeks builds the calibration.

---

## Produce the Artifact

The handle for this lesson is a **coaching conversation log**. Over one week, record five interactions where an engineer came to you with a problem or question. For each:

```markdown
## Coaching Log — [Date] — [Engineer Name]

**The problem they brought:** [one sentence]

**Mode I chose:** [ ] Coaching  [ ] Managing  [ ] Mixed

**First thing I actually said:**

**Questions I asked (if coaching):**
1. 
2. 
3. 

**What I would have said if I'd managed instead:**

**What the engineer said/decided:**

**Was this the right mode? Why?**

**What would I do differently?**
```

The goal is not to have coached in every instance — the goal is to have been deliberate about which mode you chose and why. If you find you managed in every case, that's the data.

---

## Pitfalls

**Pitfall 1: Coaching when the engineer needs a direct answer**

The tell: an engineer has been stuck on the same decision for three days. You ask coaching questions. They don't get any clearer. You ask more questions. They feel like you're not helping.

Fix: read the energy. Frustration and stuckness after sustained effort is a signal that coaching has run its course. Switch modes: "Let me just tell you what I'd do here, and then you can decide if that changes your thinking." Coaching is a tool, not a principle.

---

**Pitfall 2: "Have you considered X?" as disguised managing**

The tell: your coaching questions contain specific options or approaches you favor. "Have you thought about breaking this into two services?" is not a coaching question — it's a leading question.

Fix: notice when your question contains a specific answer. Either share your view directly ("I'd consider breaking this into two services — here's why") or ask a genuinely open question ("How are you thinking about the service boundaries?").

---

**Pitfall 3: Filling the silence**

The tell: you ask "what's your thinking?" and there's a two-second pause. You start talking again. The coaching moment closes.

Fix: after asking a coaching question, wait. Count to five silently if you have to. The discomfort is yours, not theirs. They are often formulating the answer you wanted them to surface.

---

**Pitfall 4: Coaching only senior engineers, managing only juniors**

The tell: you apply coaching to senior engineers who already know the answer and managing to junior engineers who are still building their reasoning skills. This is backwards — juniors benefit enormously from coaching questions that build their judgment; seniors sometimes genuinely need direction on organizational context they don't have.

Fix: calibrate to the specific task and the specific person, not to seniority level. A senior engineer entering a new domain is effectively a novice in that domain. A junior engineer who has done this specific task ten times may not need coaching.

---

## Terms Used

- **Coaching**: A developmental mode in which the manager asks questions to help the engineer find their own thinking, build judgment, and become more autonomous. The goal is to make the engineer less dependent on the manager over time.

- **Managing (directing)**: A mode in which the manager tells the engineer what to do, how to do it, or what the standard is. Appropriate in time-critical situations, early in someone's tenure, or when coaching has run its course.

- **Situational leadership**: The principle that the appropriate management style depends on the engineer's skill and motivation for a specific task — not on their general seniority or their relationship with the manager.

- **Intentional silence**: The deliberate practice of not filling the pause after a coaching question. The silence is where the engineer's own thinking surfaces.

- **Leading question**: A question that contains or implies the answer the asker wants, rather than genuinely exploring the other person's thinking. A leading question is managing disguised as coaching.

- **Delegation**: Transferring ownership of an outcome to an engineer, rather than just assigning tasks. Coaching is one of the tools that makes delegation safe — by building the engineer's judgment before they operate independently.

---

## Going Deeper

**Read:** Michael Bungay Stanier's *The Coaching Habit* — the most practical and concise book on applying a coaching posture to management conversations. The "AWE question" (And What Else?) is a single tool that extends almost any coaching exchange.

**Read:** Herminia Ibarra and Anne Schoar's research on managerial coaching for an academic grounding in why it works and when it doesn't.

**Practice:** For one week, before every conversation with a direct report, decide in advance which mode you're entering. Then debrief: did you stay in that mode? Was it right? Two weeks of this data is enough to calibrate your default.

**Bridge to L05 — Goal-Setting, Leveling & Career Growth:**

Coaching is the tool for developing people in the moment. Goal-setting and career development is the frame that makes all of those moments add up to a direction. L05 covers how to have real conversations about where someone is, where they want to go, and what the specific path looks like — including the hardest version of this: telling someone they're not at the level they think they are.
