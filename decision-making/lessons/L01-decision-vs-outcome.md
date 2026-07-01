# L01 — Decision vs. Outcome: Separating the Choice from the Dice

> **The foundational flip**: judge a decision by the reasoning available at the time it was made, not by how it happened to land — because luck lives between the two.

**Tier:** Beginner  ·  **Lesson handle:** A written decision autopsy of two past calls — one good-process/bad-outcome, one bad-process/good-outcome — scoring reasoning separately from result.

---

## Intuition

Picture a chess player in the middle of a long tournament game. She is down material — a rook for a bishop — but she has calculated a combination that gives her the best available continuation. Every line she can see favors this move. She plays it. Her opponent makes a mistake three moves later that she could not have predicted, the position collapses, and she loses anyway.

Now ask: was her move good or bad?

The crowd watching the livestream groans. "She played badly." The post-game recap says "a losing choice in the middlegame." Her coach, who went through the position with an engine afterward, says something different: "That was the best move on the board. She played well. She lost."

This distinction — between the quality of the move and the result of the game — is everything. The coach is grading the reasoning. The crowd is grading the outcome. The crowd will never become a strong chess player by doing this, because they will learn to avoid moves that happened to lead to losses and seek moves that happened to lead to wins, without ever understanding *why*. They are chasing noise.

The same confusion contaminates every decision-making environment you will ever work in: product teams, engineering orgs, startups, investment partnerships, medical practices. Outcomes are loud. Reasoning is quiet. And the human brain, built for pattern-matching in environments with fast feedback, defaults to the crowd's method almost automatically. You have to fight for the coach's method. This lesson is where you start.

---

## What's Actually Happening

### Resulting: the name for the mistake

The writer and decision researcher Annie Duke gave this pattern a name: **resulting**. Resulting means judging the quality of a decision by the quality of its outcome. The name is precise — you are reasoning backward from the result to conclusions about the decision, rather than evaluating the decision on its own terms.

Resulting is not just a casual bias. It is systematic and it runs in both directions:

- A good outcome makes you conclude the decision was smart, even if it was reckless.
- A bad outcome makes you conclude the decision was foolish, even if it was sound.

This means you learn the wrong lessons from every experience. You learn to repeat the reckless thing that got lucky and avoid the sound thing that got unlucky. Over time, if you resulting hard enough, your decision process degrades toward whatever is performing well recently — which is often just whatever has been lucky recently.

### Why the brain defaults to this

Two forces make resulting nearly irresistible:

**Outcomes are visible. Reasoning is not.** When a product launch fails, the failure is observable — revenue down, customers churning, press coverage negative. The reasoning that led to the launch is invisible to almost everyone in the org. What was the information available at the time? What alternatives were considered? What uncertainties were acknowledged? Nobody saw that work. So the failure becomes evidence of bad judgment, and nobody can reconstruct why that inference is faulty.

**Hindsight bias rewrites the story.** Once you know how something turned out, it feels like it was always going to turn out that way. The outcome saturates your memory of the decision. If the launch failed, it starts to feel obvious in retrospect that it was going to fail. You remember noticing warning signs you probably did not actually notice at the time, or did not weight heavily. This is not dishonesty — it is a feature of how memory works. The brain is constantly updating its model of the world, and past memories get updated too. Hindsight bias means your post-hoc evaluation of a decision is corrupted by information that did not exist when the decision was made.

Together, these two forces make it genuinely difficult to evaluate past decisions fairly. You have to work against your own cognition.

### The 2x2: where luck lives

The cleanest tool for holding this distinction is a simple two-by-two matrix. On one axis: decision quality (good process vs. bad process). On the other: outcome quality (good result vs. bad result).

```
                    OUTCOME
                  Good        Bad
              ┌───────────┬───────────┐
  DECISION  G │  Deserved │  Bad luck │
  QUALITY   o │  success  │  (learn   │
              │  (confirm │  from     │
              │  process) │  process) │
              ├───────────┼───────────┤
            B │  Dumb     │  Deserved │
            a │  luck     │  failure  │
            d │  (danger  │  (learn   │
              │  zone)    │  from     │
              │           │  process) │
              └───────────┴───────────┘
```

The diagonal — top-left and bottom-right — is where skill and outcome are aligned. These are the less interesting cells for learning purposes. Good process, good outcome: your approach is working, keep going. Bad process, bad outcome: something went wrong, examine what.

The off-diagonal is where luck lives:

**Top-right: good process, bad outcome.** You made the best call given what you knew. The situation was genuinely uncertain. The bad tail of the distribution came in. This is bad luck, and the appropriate response is to examine the reasoning to confirm it was sound, then carry on with the same approach. Changing process here — tightening up, becoming more conservative, second-guessing yourself — is learning the wrong lesson from noise.

**Bottom-left: bad process, good outcome.** You made a poorly-reasoned call. You ignored base rates, you were overconfident, you did not examine the downside seriously. But things happened to work out. This is the most dangerous cell. The temptation is to feel smart and to do the same thing again. In reality, you got away with it once. A bad process is a bad process regardless of whether this particular run happened to hit the good tail.

The bottom-left cell is where companies build systematic overconfidence. A few quarters of good-process/bad-luck results look like incompetence. A few quarters of bad-process/good-luck results look like genius. If the org is resulting, it will fire the cautious careful people and promote the lucky reckless ones — and then wonder why performance deteriorates.

### The cost of resulting

What actually happens when an organization results systematically?

**It tightens process on randomness.** A decision made with good reasoning leads to a bad outcome, and the response is to add approvals, reviews, gates. The process becomes slower and more bureaucratic not because the underlying reasoning failed, but because the random variable landed badly. People stop making the call they think is right and start making the call that is easiest to defend if it goes wrong.

**It loosens process on luck.** A sloppily-reasoned decision leads to a good outcome, and the response is to celebrate and replicate. The approach that worked — even if it worked by chance — becomes the template. This is how survivor bias gets institutionalized.

**It prevents learning.** The only way to improve your decision-making is to examine your reasoning process, identify where it was strong, and identify where it was weak. If you are examining outcomes instead, you are looking at the wrong variable. Your signal is swamped with noise. You will spend years "learning lessons" that are not real lessons.

### Spectrum, not binary

This framing of "good process" versus "bad process" risks making it sound like a binary, but it is not. Almost no real decision is pure skill (deterministic) or pure luck (pure variance). Most decisions sit on a spectrum, and understanding where a particular decision sits matters.

**Mostly-skill decisions** are ones where the outcome is heavily determined by the quality of the reasoning and execution: writing code that meets a spec, calculating the right dose of a medication, designing a load-bearing structure. Here, process quality and outcome quality will usually correlate tightly. A bad outcome is strong evidence of a reasoning failure. Resulting less often, though still possible.

**Mostly-luck decisions** are ones where the outcome is heavily determined by forces outside your control: which day a virus mutates and triggers a pandemic, whether a seed-stage company's market timing happens to align with a macro trend, whether a job interview committee is in a good mood. Here, outcomes tell you almost nothing about decision quality. A bad outcome is weak evidence of anything. Resulting is catastrophic.

**Most real decisions live in the middle** — product launches, hiring calls, architectural decisions, pricing strategies. There is genuine skill involved. There is also genuine uncertainty and variance. The right mental move is to locate roughly where on the spectrum a decision sits before you start evaluating the outcome, so you know how much evidential weight the outcome deserves.

### The team fairness angle

There is a moral dimension here that is easy to miss when you are focused on individual learning.

When an organization results, it punishes people who make good decisions under uncertainty and rewards people who make lucky decisions. This is not just inefficient — it is unfair in a way that corrodes trust and changes behavior.

If someone on your team made a sound call that went badly due to factors outside their control, and you respond by criticizing their judgment, you are teaching them something. You are teaching them that the game is about outcomes, not reasoning. The lesson they learn is: do not make calls that could look bad if the tail risk comes in. Cover yourself. Build consensus before acting so the blame is distributed. Avoid decisions where you can be identified as the responsible party.

This is how smart, capable people stop taking smart risks. The good-process/bad-luck cell — which is where courageous, well-reasoned decisions sometimes land — becomes personally dangerous. So people stop making those decisions. The organization becomes slower, more defensive, and paradoxically takes on more risk in the aggregate because the reasoning-oriented people have stepped back and the instinct-oriented people who do not worry about such things are still moving fast.

Separating decision quality from outcome quality is therefore not just a personal intellectual habit. It is a management practice, a team norm, and an organizational design question. How you respond when good-process/bad-luck hits tells your team everything about what game you are playing.

---

## The Workflow (copy this)

Use this three-step sequence every time you want to evaluate a past decision honestly.

**Step 1: Name the decision and write the reasoning as it existed at the time.**

Before you look at the outcome (ideally before the outcome is even known), write down:
- What was being decided, in one sentence
- What options were on the table
- What information was available at the time of the decision
- What uncertainties were acknowledged
- What the reasoning was for the choice made

This is the hardest step, because hindsight bias starts working immediately. If you are doing this after the fact, try to reconstruct the state of knowledge at the time — what did you know, and when did you know it? What did you not know? What were the genuine uncertainties?

**Step 2: Record the outcome separately.**

Write down what happened. Not why it happened, not who was responsible — just the observable facts of the result.

**Step 3: Score reasoning and result independently, then compare.**

Give the reasoning a score from 1-5:
- 5: The available information was gathered, alternatives were genuinely considered, known uncertainties were stated, the logic connecting evidence to choice is sound
- 3: The reasoning was partially sound — some information gathered, some alternatives considered, but gaps exist
- 1: The reasoning was thin — decision made on gut, confirmation, or convenience; alternatives not considered; uncertainties ignored

Give the outcome a score from 1-5:
- 5: The result was clearly positive by whatever metrics matter
- 1: The result was clearly negative

Now ask: is this a diagonal cell (scores roughly match) or an off-diagonal cell (scores diverge)?

If the scores diverge — good reasoning, bad outcome, or bad reasoning, good outcome — ask: what is the best explanation for the gap? Is there a plausible variance story? Was the decision in a high-luck domain? Or is there a flaw in the reasoning that the outcome is revealing?

Write one or two sentences on what you would do the same and what (if anything) you would change about the *process*, not the outcome.

---

## Produce the Artifact

The handle for this lesson is a **decision autopsy** of two past calls. One should be a case of good process / bad outcome. One should be a case of bad process / good outcome. Use this template for each:

```markdown
## Decision Autopsy

**Decision:** [one sentence — what was being chosen]

**Date / context:** [when, what project or situation]

**Information available at the time:**
- [bullet]
- [bullet]
- [bullet]

**Options considered:**
- Option A: [description]
- Option B: [description]
- (Option C, etc.)

**Uncertainties acknowledged at the time:**
- [what you knew you didn't know]

**Reasoning for the choice made:**
[2-4 sentences explaining the logic that drove the decision]

**The outcome:**
[what actually happened, factually]

---

**Reasoning score (1–5):** [your score]
**Why:** [one sentence justifying the score]

**Outcome score (1–5):** [your score]
**Why:** [one sentence justifying the score]

**Cell:** [ ] Good process / Good outcome
         [ ] Good process / Bad outcome  ← good-luck/bad-luck zone
         [ ] Bad process / Good outcome  ← danger zone
         [ ] Bad process / Bad outcome

**Variance story (if off-diagonal):**
[What external factors explain the gap between reasoning quality and outcome quality?]

**What I'd keep about the process:**
[one sentence]

**What I'd change about the process (not the outcome):**
[one sentence, or "nothing" if reasoning was sound]
```

Write two of these, targeting the two off-diagonal cells. It does not matter how old or small the decisions are. A hiring call, a product feature, a personal investment, a conversation you handled — anything works. The point is to do the exercise until the separation between reasoning quality and outcome quality becomes a reflex, not a concept.

---

## Pitfalls

**Pitfall 1: The hindsight rewrite — "I knew it all along"**

The tell: when you reconstruct past reasoning, it sounds suspiciously like the reasoning you would use *knowing how it turned out*. The uncertainty you felt at the time has vanished from the reconstruction. The warning signs you "noticed" have multiplied.

Fix: try to find contemporaneous evidence — a message you sent, a document you wrote, a conversation you can ask a colleague about — that reflects your actual state of knowledge before the outcome. Treat your post-hoc memory of the reasoning as a draft that needs to be checked against primary sources.

---

**Pitfall 2: Attributing everything to skill on a win, everything to luck on a loss**

The tell: you describe your successes in terms of your own insight, judgment, and execution. You describe your failures in terms of bad timing, market conditions, or other people's mistakes.

Fix: apply the same framework to both. For every success: what role did variance play? What could have gone differently that you did not control? For every failure: was the reasoning actually sound, or is there something in the process that deserves scrutiny?

---

**Pitfall 3: Praising loud wins without asking how they were achieved**

The tell: a project succeeds spectacularly. The team celebrates. Leadership spotlights the leader. Nobody asks whether the process was sound or whether the outcome reflected repeatable skill. The celebration itself closes the inquiry.

Fix: build "process review" into post-mortems on wins, not just losses. Ask: what was the reasoning at the time? What assumptions turned out to be true? Were those assumptions based on evidence or were they hopes that happened to land? This is not to diminish the win — it is to understand what is actually replicable.

---

**Pitfall 4: Fear of admitting a lucky win**

The tell: you know, privately, that a success involved a lot of luck — timing was fortunate, a competitor stumbled, a macro tailwind appeared. But admitting this feels like undermining your own credibility or your team's pride. So you don't say it.

Fix: distinguish between taking appropriate credit (you made a good call and executed well) and accurate accounting (luck contributed). These are not mutually exclusive. "We made the right call and we caught a favorable break" is not a weak position — it is a honest one, and it protects you from over-investing in the lucky elements the next time.

---

**Pitfall 5: Changing the process in response to a bad-luck outcome**

The tell: a well-reasoned decision leads to a bad outcome. The post-mortem identifies what went wrong factually. Leadership responds by adding review stages, requiring additional sign-offs, or changing the criteria for the decision. The process becomes slower and more conservative — but the reasoning that led to the original call was actually sound.

Fix: before changing any process in response to a bad outcome, ask explicitly: was the reasoning flawed, or did variance come in? If the reasoning was sound and the bad outcome was within the range of expected possibilities that were acknowledged at the time, the appropriate response is to note the experience, not to change the process. Changing good process in response to bad luck is just resulting, institutionalized.

---

**Pitfall 6: Treating all domains as equally luck-influenced**

The tell: you use the "luck was a factor" framing as a catch-all defense for any bad outcome, including ones where the reasoning was genuinely flawed. "The process was fine, we just got unlucky" becomes a shield against accountability.

Fix: calibrate how luck-laden the domain actually is before you invoke the variance explanation. In deterministic or mostly-deterministic domains — where the same inputs reliably produce the same outputs — a bad outcome is almost always a reasoning failure, not a variance event. The luck explanation deserves more weight in genuinely stochastic, high-variance situations. Be honest about which situation you are in.

---

## Terms Used

- **Resulting**: Judging the quality of a decision by the quality of its outcome. A cognitive error that runs in both directions — treating good outcomes as evidence of good reasoning and bad outcomes as evidence of bad reasoning, regardless of what was actually known at the time.

- **Decision quality**: A measure of how well the reasoning process behind a choice used the available information — whether options were considered, uncertainties acknowledged, and logic was sound. Evaluable at the moment of decision, before any outcome is known.

- **Outcome quality**: A measure of how well the result of a decision matched desired goals. Observable after the fact. Influenced by both decision quality and luck (variance).

- **Process vs. outcome**: The distinction between the quality of the reasoning that produced a choice (process) and the quality of what happened afterward (outcome). These correlate imperfectly because variance exists.

- **Luck (variance)**: The component of an outcome that is determined by factors outside the decision-maker's knowledge and control at the time of the decision. Not a moral category — good luck and bad luck both happen to sound and unsound processes alike.

- **Hindsight bias**: The tendency, after learning an outcome, to believe that outcome was more predictable in advance than it actually was. Corrupts post-hoc evaluations of reasoning because the decision-maker's memory of their prior uncertainty gets overwritten by the knowledge of how things turned out.

- **Confirmation bias**: The tendency to search for, interpret, and remember information in a way that confirms existing beliefs — and to discount information that contradicts them. Relevant to Rung 1 because it shapes which evidence gets incorporated into reasoning in the first place.

- **Probability**: A numerical expression of the degree of belief or relative frequency that an event will occur, ranging from 0 (impossible) to 1 (certain). Decisions under uncertainty involve assigning implicit or explicit probabilities to outcomes.

- **Expected value (EV)**: The probability-weighted average of all possible outcomes of a choice. A decision with positive expected value is one where, averaged over many repetitions, you come out ahead — even if any individual instance can go badly.

- **Variance vs. value**: The distinction between the spread of possible outcomes (variance/luck) and the central tendency or expected payoff (value/skill). High-variance bets can be high-value; low-variance bets can be low-value.

- **Institutional memory**: The accumulated knowledge, reasoning, and experience stored in an organization's people, documents, and processes. When decisions are not written down with their reasoning, institutional memory degrades to outcome memory — which suffers from resulting at scale.

---

## Going Deeper

**Read:** Annie Duke's *Thinking in Bets* is the primary source for resulting and the poker-to-decisions analogy. The first three chapters cover the core material of this lesson in depth, with rich examples from competitive poker and everyday life.

**Practice:** Run the decision-autopsy template on three more past decisions — aim for variety across domains (professional, personal, financial) and across the luck-skill spectrum. Notice how it feels different to score reasoning on a clearly skill-heavy decision versus a clearly luck-heavy one.

**Practice:** Before your next significant decision resolves, write down the reasoning in the template's format while the outcome is still unknown. Then return to it afterward. Notice how your reconstruction of the reasoning would have differed if you had done it post-hoc.

**Bridge to Rung 2 — Two-Way Doors vs. One-Way Doors:**

This lesson established that you should evaluate decisions by their reasoning, not their outcomes. But that principle immediately raises a question: how much reasoning is enough? Should you spend the same amount of time and rigor on every decision?

The answer is no, and the key variable is **reversibility**. Some decisions can be undone cheaply if they turn out to be wrong. Others lock you in. Rung 2 introduces the two-way door / one-way door framework, which gives you a principled way to calibrate how much process a decision deserves. A two-way door (reversible decision) that goes badly can be corrected — so the cost of a reasoning error is low, and speed matters more than thoroughness. A one-way door (irreversible decision) that goes badly cannot be undone — so the cost of a reasoning error is high, and thoroughness matters more than speed.

The distinction you built in Rung 1 — between decision quality and outcome quality — is the foundation. In Rung 2, you learn to use reversibility as the primary dial for how much decision quality to invest in the first place.
