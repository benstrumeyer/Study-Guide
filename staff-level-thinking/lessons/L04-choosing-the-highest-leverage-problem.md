# Rung 4 — Choosing the Highest-Leverage Problem (Not the Most Interesting One)

> **The staff engineer's real scarcity isn't problems — it's the judgment to pick among too many good ones.**

**Tier:** Novice  ·  **Lesson handle:** A problem-selection memo: three candidate problems framed, each scored against impact, effort, reversibility, and who-else-could-do-it; the one you'd take named; the opportunity cost of declining the other two stated explicitly.

---

## Intuition

Picture a busy emergency room on a Saturday night. The waiting area is full. Every person in those chairs has a legitimate, real problem. The doctor who just walked onto the floor doesn't have time to treat them all in the next hour. She has to triage.

The amateur triage model is first-come, first-served — the person who's been waiting longest gets seen next. It feels fair. It has a satisfying logic. But it is catastrophically wrong as a prioritization strategy, because the person who walked in ten minutes ago might be bleeding internally while the person who arrived an hour ago has a sprained ankle.

A second flawed model is most-interesting-case-first. The patient with the unusual presentation — the rare drug interaction, the ambiguous imaging, the puzzling symptom cluster — is genuinely more intellectually stimulating. The doctor learns more by working that case. Her colleagues will gather around. But that patient is stable. The person with the chest pain in bay three is not.

The correct triage model asks one thing: *whose outcome does my attention change the most?* Not who arrived first. Not who is most interesting to treat. Not who will be most grateful. Who will be in meaningfully worse shape if I don't see them in the next thirty minutes?

That is exactly the mental model you need as a staff engineer staring at your list of legitimate, real, good problems.

You are the doctor. Your attention is the scarce resource. The problems in the waiting area — the crumbling service, the undefined roadmap, the team that's blocked, the architectural timebomb, the opportunity the company keeps almost seizing — all of them have a case for why they matter. Some of them are fascinating. Some of them are visible to the executives watching. Some of them are well-defined enough that you could start today and feel productive by Tuesday.

None of those reasons is the right reason to pick a problem.

The right reason is: of all the problems I could work on, this is the one where my specific attention, at this specific moment, produces the largest change in expected outcome.

Everything else is triage theater.

---

## What's actually happening

### The real constraint is judgment, not hours

Junior engineers are constrained by skill. Mid-level engineers are constrained by knowledge — of the system, the domain, the codebase. Staff engineers are rarely constrained by either. They are constrained by judgment and time.

This means the failure mode at staff level is not "I didn't know how to do it." The failure mode is "I spent six months doing the wrong thing skillfully." You can be technically excellent, well-liked, and deeply busy while making essentially zero leverage contribution to the organization — if the problems you picked were the wrong ones.

This is uncomfortable to sit with, because the feedback loop is slow. If you write a bug, you find out quickly. If you picked the wrong problem to spend a quarter on, you might not feel that in your bones until the next planning cycle when you look at what actually moved.

### The four axes of the prioritization lens

When you look at a candidate problem, you need to score it honestly on four dimensions. These are not a formula — they are a forcing function for clear thinking.

**1. Expected impact**

Not "this seems important" but: if this problem were solved, what would measurably change? Who would be unblocked? What would become possible that isn't possible now? What would stop being painful? Try to trace the causal chain all the way to something you can point at — a metric, a capability, a risk eliminated.

The word "expected" matters here. You are making a bet under uncertainty. A problem with a 30% chance of a massive impact and a 70% chance of a small impact might be worth more than a problem with a 95% chance of a modest impact. Think in expected value, not in certainty. You will be wrong sometimes. That is built into the model.

**2. Effort**

How much of your time and attention does this consume? Not just the hours to build the solution, but the hours to understand the problem, get alignment, navigate the politics, write the docs, hand it off, and follow through. A problem that looks like two weeks of heads-down work might be four months of scattered attention across a dozen stakeholders. Be honest about the full cost.

Effort also has a shape. Some problems are expensive to start and cheap to maintain once solved. Others are cheap to start and become a permanent maintenance sink. The effort axis should account for this.

**3. Reversibility**

If you're wrong about this problem — if you spend three months on it and it turns out to be the wrong thing — how badly are you stuck? Some bets are cheap to undo. Others create large path dependencies: you've trained a team, committed to an architecture, made promises to partners, deprecated alternatives. Irreversible bets deserve more scrutiny before you make them, not less.

Reversibility is asymmetric. A small reversible win is often better than a large irreversible bet when you have meaningful uncertainty. The reversibility lens is a check on overconfidence.

**4. Who else could do this**

This is the most underused filter in the entire prioritization toolkit. Ask it honestly: if not me, then who?

If the answer is "another senior engineer on the team could handle this with modest coaching," that is important information. It means your scarce judgment — the thing that uniquely justifies your altitude — is not actually required here. You might still be the most efficient person to do it. But efficiency is not leverage. If someone else can get to the same outcome, your counterfactual impact is low. The problem would get solved without you.

The who-else-could-do-it test is the practical operationalization of the counterfactual: if I stepped away from this problem entirely, what would actually be different six months from now? If the honest answer is "someone else would have solved it a bit more slowly," that is very different from "it would not have gotten solved, or the organization would have made a significantly worse decision."

Your leverage is highest on problems where your specific vantage point — the breadth you've accumulated, the cross-team relationships you hold, the institutional knowledge you carry, the strategic context you have — produces an outcome that would be substantially worse without you. That is what only you can do. Not "only I am skilled enough" — that's often ego — but "only I have this particular combination of context and relationships and standing."

### Important versus interesting

This deserves its own section because the confusion between these two categories is responsible for an enormous amount of misallocated staff attention.

Interesting problems are intricate. They have technical depth. They reward cleverness. They produce satisfying "aha" moments. They are often unsolved because they are genuinely hard, which means solving them gives you a real signal about your capability. Your colleagues will understand why you worked on them, because the interesting problems are also legible — they have a clear problem statement, a definable solution space, a recognizable genre.

Important problems are frequently none of these things. The most important problem on your plate right now might be "the team doesn't have a shared understanding of where we're going, so every decision takes three times as long as it should." That problem is not intricate. It is not technically deep. It does not reward cleverness. It is vague, socially uncomfortable, and the solution is not even primarily technical. You cannot write a design doc that solves it. You cannot close a ticket when you're done.

Important problems are often vague because they are upstream — they are the condition that generates the downstream problems that are legible. The legible problems feel like work. The upstream vague problem feels like... something else. Coordination. Communication. Facilitation. Things that don't show up cleanly in a quarterly review.

The pull toward interesting over important is not laziness. It is pattern-matching to a model of contribution that made sense at junior levels and stops being correct at staff. When you were a senior engineer, your job was to solve hard technical problems skillfully. Interesting problems were often the right ones. Now your job is to choose which problems deserve to be solved and route the right people to them. That is a different function.

### The gravitational pull toward the legible problem

There is a subtler version of the same distortion: not just interesting over important, but legible over important. Legible problems are well-defined. You understand the shape of the solution before you start. You can write a plan. You can estimate. You will feel competent on day one.

This is a comfort pull, not a leverage pull. The feeling of competence you get from a well-defined problem is real, but it is not a signal that the problem is important. It is a signal that the problem fits the shape of work you are used to.

Staff-level important problems are almost always poorly defined. That is not an accident. If they were well-defined, someone lower in the stack would have already solved them. The fact that a problem is vague and hard to frame is part of what makes it a staff problem. Feeling confused at the start is not a sign you are in the wrong place. It is often a sign you are in exactly the right place.

This is why Rung 4 and Rung 5 are neighbors. Once you pick the right problem, you immediately need a set of skills for operating inside the fog of that problem. That's the next lesson. For now, the point is: do not let the fog drive you back toward the legible problem. The fog is a feature of the terrain you should be on.

### Opportunity cost made real

Every time you say yes to a problem, you are saying no to every other problem you could have worked on in that time.

This is true for everyone. What makes it especially true for staff engineers is that your attention is non-fungible. A junior engineer saying yes to one task and no to another is mostly swapping between two tasks that could be done by similar people. A staff engineer saying yes to one strategic problem is potentially saying no to the one problem where no one else in the organization was positioned to help. That asymmetry matters.

The discipline is to say the no out loud. Not just in your head. When you pick problem A over problems B and C, write down — explicitly — what you are declining and why. This has several effects. First, it forces you to actually think about whether B and C matter, rather than just letting them drift. Second, it surfaces whether anyone else will own them, or whether they will simply go unaddressed. Third, it creates a record that makes your reasoning auditable. If someone asks you in three months why you didn't work on B, you have an answer that shows real thought rather than default drift.

The absence of stated opportunity cost is what allows people to make implicit tradeoffs that they would never make explicitly. "I just never got around to that" is what you say when you never said the no out loud. "I declined that in favor of X because Y" is what you say when you did.

### Defending the choice against the visible thing

Your manager probably has opinions about what you should work on. Some of those opinions are well-calibrated. Some of them reflect what is visible to leadership, what is politically important right now, or what is concrete enough to describe in a status update. None of those are leverage criteria.

There will be moments when the highest-leverage problem is not the one your manager is most excited about. Defending your prioritization in those moments is part of the job. It does not require being combative. It requires being clear.

The defense has a shape:

- "I looked at these three candidate problems."
- "Here's how I scored them on impact, effort, reversibility, and who else could own them."
- "I think problem A is where my specific attention produces the largest outcome change, for these reasons."
- "If we do A, here's what doesn't get my attention. I think B can be owned by [person]. C I'd recommend we consciously defer."

That is not an argument. That is a structured presentation of your reasoning. Most managers, when they see that reasoning laid out, will engage with it substantively rather than just re-asserting the original preference. And when they still disagree after seeing it, that disagreement is now legible and discussable. The conversation becomes "I see your reasoning, but I think impact is actually lower than you estimated because X" rather than "I'd really like you to work on this." That is a better conversation.

---

## The workflow (copy this)

Use this process whenever you are at a decision point about where to direct your attention for a meaningful chunk of time — a sprint, a quarter, a half.

**Step 1: Enumerate candidates without filtering**

Write down every problem you are aware of that has some claim on your attention. Do not rank yet. Do not discard anything at this stage. Include the vague ones, the uncomfortable ones, the ones that don't have clear solutions. This list should feel too long. If it has three items on it, you are probably filtering prematurely.

**Step 2: Write a one-paragraph frame for each**

For each candidate, write a short, honest description: what is the problem, why does it matter, and what would "solved" look like. This step surfaces which problems you understand well and which ones you are only gesturing at. If you cannot write a paragraph, that is information — either the problem is too vague to evaluate yet (might need Rung 5 work first) or it is not actually a problem, it is a vague anxiety.

**Step 3: Score each on the four axes**

Use a simple three-level scale for each axis (low / medium / high). Do not use numbers with false precision. The point is not to produce a score that looks rigorous — it is to force yourself to have an opinion on each dimension for each candidate.

- **Impact:** If solved, what changes and for how many people?
- **Effort:** Full cost in your time and attention, including the non-obvious costs.
- **Reversibility:** If you're wrong, how stuck are you?
- **Who else could do this:** If you stepped away, what would actually be different?

**Step 4: Apply the who-else-could-do-it filter hard**

For any candidate that scores "someone else could handle this," ask: is anyone actually going to handle it, or am I just telling myself that to feel better about not picking it? If the answer is that no one will, it stays in the pool. If someone genuinely could and likely would own it, deprioritize it.

**Step 5: Name the pick**

Write one sentence: "I am choosing to spend my attention on [problem] because [reason]."

No hedging. No "probably." The point is to make a real choice that you can be held to and can revisit with a clear record.

**Step 6: Write the opportunity cost of each decline**

For every problem you are not picking, write: "I am not working on [problem]. I expect [outcome] — either [someone else will own it] or [we will consciously defer it] or [we accept the cost of it going unaddressed]."

This step feels uncomfortable. That discomfort is appropriate. You are making a real tradeoff. It should feel like one.

**Step 7: Pressure-test with one peer**

Share your memo with one person — ideally someone who has standing to argue with you — and ask them to steelman the case for a different pick. The goal is not to get approval. The goal is to find the objection you didn't think of.

---

## Produce the artifact

This is the problem-selection memo template. Fill it in honestly. The uncomfortable fields are the important ones.

```
PROBLEM SELECTION MEMO
Period: [quarter / initiative / sprint]
Author: [you]
Date: [date]

---

CANDIDATE A: [Short name]
Frame: [One paragraph. What is the problem? Why does it matter? What does solved look like?]

Scores:
  Impact:       [Low / Medium / High] — [one sentence of reasoning]
  Effort:       [Low / Medium / High] — [one sentence of reasoning]
  Reversibility:[Low / Medium / High] — [low = easy to undo; high = very sticky]
  Who else:     [Low / Medium / High] — [low = clearly only me; high = others could own this]

---

CANDIDATE B: [Short name]
Frame: [One paragraph.]

Scores:
  Impact:       [L/M/H] — [reasoning]
  Effort:       [L/M/H] — [reasoning]
  Reversibility:[L/M/H] — [reasoning]
  Who else:     [L/M/H] — [reasoning]

---

CANDIDATE C: [Short name]
Frame: [One paragraph.]

Scores:
  Impact:       [L/M/H] — [reasoning]
  Effort:       [L/M/H] — [reasoning]
  Reversibility:[L/M/H] — [reasoning]
  Who else:     [L/M/H] — [reasoning]

---

MY PICK: [Candidate name]

Why: [Two to four sentences. Refer specifically to how this candidate scored relative to the others.
     Name the deciding factor — what made this candidate win the who-else-could-do-it test,
     or have higher expected impact, or be better positioned for your specific vantage point.]

---

OPPORTUNITY COST

Candidate B declined: [One sentence on what this means. Will someone else own it?
                       Are we deferring it consciously? Are we accepting a cost?]

Candidate C declined: [Same treatment.]

---

OPEN QUESTION: [One honest uncertainty about your pick — what would change your mind?]
```

Fill this out before you announce your choice to anyone. The act of writing it tends to surface objections you would not have found by thinking alone.

---

## Pitfalls

**Pitfall 1: Interesting over important**

The tell: You find yourself describing the problem mostly in terms of how hard it is, how clever the solution needs to be, or how much you are learning. You are excited to work on it. When you try to articulate what changes for the organization when it is solved, the answer is vague.

Fix: Write the impact sentence first, before anything else. "If this is solved, [specific thing] changes for [specific people]." If you cannot write that sentence, the problem's importance is unclear, and excitement is doing the work that evidence should be doing.

**Pitfall 2: Picking the legible problem to feel competent**

The tell: The problem you are gravitating toward has a clear solution space and you already have most of the answers. You start planning it before you've considered alternatives. The other candidates feel uncomfortable because they are vague and you don't know how to start.

Fix: Treat the discomfort of vagueness as a signal that you might be in the right place, not the wrong one. Force yourself to write a paragraph frame for the vague problem before dismissing it. You may discover it is genuinely less important — but you need to evaluate it, not avoid it.

**Pitfall 3: Ignoring who else could do this**

The tell: You score a problem high on impact without asking whether your counterfactual presence is required for that impact. You are reasoning about the importance of the problem without reasoning about whether your specific attention is what produces the outcome.

Fix: For each candidate, explicitly ask: if I took myself off this problem entirely, what would actually be different in six months? Be brutal. If the honest answer is "someone else would get it done more slowly," your leverage is modest. Look for the problem where the honest answer is "it would either not get done, or it would get done significantly worse."

**Pitfall 4: No stated opportunity cost**

The tell: You choose a problem without writing down what you are not doing. Your selection process is "I'll work on A" rather than "I'll work on A and decline B and C because..." The declined problems drift — sometimes someone else picks them up, sometimes they just go unaddressed, and the outcome is treated as coincidence rather than your decision.

Fix: Write the opportunity cost section of the memo. Say the no out loud, every time. You made a choice. Own all of it, not just the yes.

**Pitfall 5: Scoring theater**

The tell: You fill in the scoring table, but the scores feel like they were written to justify a conclusion you had already reached. You gave the problem you were already excited about a "high" on impact without real reasoning, and gave the uncomfortable vague problem a "low" without genuinely engaging with it. The memo looks structured but is actually a post-hoc rationalization.

Fix: Write the reasoning sentence for each score before you finalize the score. If you can't write a single honest sentence of reasoning for a score, you don't actually have a view — you have a preference. The reasoning sentence is what makes the score real.

**Pitfall 6: Choosing by visibility to your manager**

The tell: The problem you are gravitating toward is one your manager mentioned recently, or one that gets talked about in leadership meetings, or one where success will be easy to attribute to you in a performance review. You are making a career move, not a leverage move.

Fix: Separate the two questions explicitly. "What is the highest-leverage problem?" and "What problem would help my career most visibly?" Sometimes those overlap. When they don't, you should make that tradeoff consciously and honestly — not by unconsciously collapsing the two questions into one. There are legitimate reasons to sometimes favor the visible problem. But you should choose that with clear eyes, not drift into it.

---

## Terms used

- **Expected leverage**: The probability-weighted impact of choosing to work on a given problem, accounting for uncertainty about whether your bet is correct. You are not choosing the provably best problem — you are making a bet under uncertainty, and the expected value of that bet is what you are trying to maximize.

- **Opportunity cost**: The value of the best alternative you forgo when you make a choice. Choosing problem A means forgoing whatever value you would have produced by working on B or C instead. The cost is real even when it is invisible — and it is most dangerous when it is never stated.

- **Who-else-could-do-it test**: The question of whether your specific attention is required to produce a given outcome, or whether someone else could reach approximately the same outcome without you. Problems where only you are positioned to produce the outcome have higher counterfactual leverage than problems someone else could handle.

- **Counterfactual test**: Would this outcome have happened without me? A rough test for whether your contribution is actually changing outcomes or whether you are adjacent to something that would have happened anyway.

- **Important vs interesting problem**: Important problems move real outcomes for real people. Interesting problems are intellectually stimulating and reward cleverness. They are not the same category, and the interesting ones are not reliably the important ones.

- **Prioritization lens**: A structured way of evaluating problems across multiple dimensions (impact, effort, reversibility, who-else-could-do-it) to force explicit reasoning rather than relying on gut pull or visibility.

- **Impact vs effort**: A two-axis evaluation of how much a problem moves if solved (impact) versus how much of your attention it consumes to solve (effort). High impact, low effort is the naive ideal — but reversibility and who-else-could-do-it often matter more at staff level.

- **Reversibility**: How easily you can undo a bet if you turn out to be wrong. Low-reversibility bets — those that create strong path dependencies, committed teams, or eliminated alternatives — deserve more scrutiny before you make them.

- **Leverage**: The ratio of outcome produced to input spent. A high-leverage move produces a large outcome change per unit of your attention. Multiplicative contributions (those that improve many people's effectiveness) tend to have higher leverage than additive contributions (those that add only your own output).

- **Legibility problem**: A problem that is easy to describe, scope, plan, and evaluate. Legible problems feel like "real work" and produce the comfortable feeling of competence. Important staff problems are often not legible — they are upstream, vague, and require framing before they can be solved.

- **Additive vs multiplicative impact**: Additive impact adds your output to the system's total. Multiplicative impact improves the rate at which many other people produce output. Staff-level contribution is supposed to be predominantly multiplicative.

- **Visibility vs importance**: Visibility is how prominent a problem is in leadership conversations and status reviews. Importance is how much it actually matters to outcomes. These correlate imperfectly, and optimizing for visibility when importance is what matters is a common and slow-burning failure mode.

- **Only-you work vs most-comfortable work**: Only-you work is the set of problems where your specific combination of context, relationships, and standing produces outcomes no one else is positioned to produce. Most-comfortable work is the set of problems that fit the shape of what you're used to doing. They are not the same set.

- **Framing the problem**: Writing a clear, honest description of what the problem is, why it matters, and what "solved" looks like. Framing is itself a skill and often a deliverable — many important problems are stuck because no one has framed them clearly enough for others to engage with them.

---

## Going deeper

**Read:**

There is a large literature on prioritization frameworks, most of it aimed at product managers. The relevant insight for staff engineers is that the frameworks themselves matter less than the discipline of applying any framework honestly. The point of scoring on four axes is not to produce a correct number — it is to prevent you from letting excitement or comfort make the decision without your awareness.

**Practice:**

Take your current to-do list or backlog — the real one, not a cleaned-up version — and apply the who-else-could-do-it test to every item on it. For each item: if you removed yourself entirely, what would actually change? You will probably find that a meaningful fraction of what is consuming your attention would get handled by someone else. That fraction is worth examining.

**Practice:**

Write a problem-selection memo for a choice you already made, retroactively. Score the problem you picked and two or three alternatives you could have picked instead. Write the opportunity cost section. Then ask yourself honestly: did you make the right call? What would you have seen earlier if you had done this exercise before making the choice?

**Bridge to Rung 5:**

You have chosen the highest-leverage problem. You have written down why you chose it and what you declined. Now you sit down to actually work on it — and you discover it is a fog. The problem statement is real but vague. The solution space is undefined. You are not sure what "solved" even means in enough detail to start. The thing you thought was well enough defined to choose is not well enough defined to execute.

This is not a failure. This is the normal condition of important problems. Every high-leverage problem has this character: if it were already well-defined and scoped and tractable, someone lower in the stack would already be solving it. The fog is part of the territory.

What you need next is the skill of reducing that fog productively — of turning vague important problems into clear enough specifications that a team can move on them, and of shipping the clarity itself as a deliverable before you ship any solution. That is Rung 5: Operating in Ambiguity.
