# Biases and the Pre-Mortem — Structural Defenses Against Your Own Reasoning

> **The enemy is inside the building**: Your biggest obstacle to a good decision isn't missing information — it's the way your brain quietly filters, weights, and frames the information you already have.

**Tier:** Advanced  ·  **Lesson handle:** A pre-mortem write-up for a real upcoming decision — the imagined failure a year out, top causes from each participant, the disconfirming evidence sought, and any sunk cost found driving the call.

---

## Intuition

Picture the meeting room after six weeks of work. The deck is polished. The sponsor is nodding. Around the table, heads are bobbing in cautious agreement. The energy in the room is the low-grade warmth of relief — we finally have a plan, we can stop arguing, let's move.

And yet. If you could read the private thoughts of everyone sitting there, you would find a different room entirely. The engineer in the corner has been worried for two weeks that the integration timeline is fantasy, but nobody asked and she didn't want to be the one to kill the momentum. The product manager noticed a customer data point that cuts against the whole premise but reasoned it was probably an outlier. The VP has been anchored to the number he said in the kick-off and has quietly adjusted his interpretation of the evidence ever since to protect that number. Everyone in the room is experiencing private doubt. Nobody is voicing it. The group is about to commit to something that nobody privately believes is solid.

This is not a hypothetical. It is the normal condition of group decision-making under social pressure and cognitive load. The project goes forward. Six months later, precisely the things everyone privately doubted are the things that go wrong. In the debrief, someone will say "we should have seen this coming." They did see it coming. They just never said it out loud.

The pre-mortem is one of the most powerful techniques in decision-making because it solves this exact problem. It is, at its heart, a funeral held before the patient is sick — and it is held specifically to give people permission to voice the fears they would otherwise swallow.

Gary Klein, the researcher who developed and named the technique, described it simply: before you commit, you tell everyone in the room to imagine that a year has passed and the plan failed spectacularly. Not "could fail" — it *did* fail. Completely. Embarrassingly. You are now sitting in the wreckage. Everyone writes down privately, before any discussion, why they think it failed. Then you go around the room and surface what people wrote.

The effect is remarkable. Concerns that had been sitting in people's throats for weeks come out immediately. The social dynamic flips: instead of being the pessimist who killed the project, you are doing your job — you are a skilled failure investigator reporting what you found. The exercise licenses dissent at the one moment when dissent is still cheap.

The pre-mortem is the flagship technique of this rung. But it sits inside a broader toolkit for defending your reasoning against the systematic ways your brain misleads you. This lesson builds that toolkit from the ground up.

---

## What's actually happening

### The bias catalog: five patterns you need to know by name

These are not personality flaws or signs of low intelligence. They are default operating modes of the human cognitive system — fast, cheap heuristics that work well in many environments and fail in specific, predictable ways. Naming them is the first step toward catching them.

**Confirmation bias**

This is the tendency to seek, notice, weight, and remember information that supports your existing belief — and to discount, dismiss, or forget information that challenges it. It operates mostly below conscious awareness. You do not feel yourself doing it. You feel, instead, like you are reading the evidence carefully and the evidence happens to support your view.

In a work setting: a team lead becomes convinced the right technical approach is to build a custom solution rather than buy an off-the-shelf tool. In the weeks that follow, she reads every Reddit thread about the limitations of the off-the-shelf options. The threads praising the same tools she barely skims. She forwards horror stories to her manager. She frames every conversation about the decision around her framing. By the time the decision is made, the whole team has been marinaded in a curated information diet that tilted the outcome from the start. The decision looks well-researched. It is actually well-filtered.

**Anchoring**

The first number, option, or framing you encounter acts as a gravitational anchor. Subsequent thinking adjusts from the anchor rather than evaluating options cleanly. The anchor does not have to be accurate or even relevant — it just has to arrive first.

In a work setting: a business development lead opens a partnership negotiation by saying "similar deals in this space tend to be in the range of five to eight million." He pulled that number from a vague recollection of something he read. The other side's actual expectation was closer to three million. But the anchor has been set. The whole negotiation orbits the five-to-eight range. The final deal lands at four-point-two. Everyone feels like they found a compromise. Nobody questions why the range that defined "compromise" was the first number mentioned.

Anchoring also operates inside a team. The first person to speak in a discussion sets the anchor for what the options are, what the right order-of-magnitude is, what success looks like. This is one reason you should solicit independent written views before any group discussion begins — once someone has spoken, everyone else adjusts to what they said.

**Sunk cost fallacy**

Past investment — time, money, effort, reputation — is treated as a reason to continue a course of action, even when the forward-looking case for continuing is weak or negative. The logic is emotionally compelling: "we've come this far," "we've already put so much into this," "walking away now would mean all that was wasted." But none of that logic is valid. The past investment is gone whether you continue or stop. The only question that matters is: given where we are right now, what is the best next move?

In a work setting: a company has spent eighteen months and considerable engineering resources building a platform feature that users are not adopting. The data has been clear for six months. But the team keeps iterating because "we're so close" and because admitting the feature failed would mean explaining to leadership why eighteen months of investment yielded nothing. So they keep going. The sunk cost is not a reason to continue — it is a reason to keep the real decision out of the room.

The sunk cost is not just about money. Sunk reputation is equally powerful. If you publicly championed a direction, admitting it's wrong costs you face. The sunk reputational investment biases you toward finding reasons the direction is still right. This is why public commitments before analysis is complete are dangerous: they turn the ego into a stakeholder.

**Availability heuristic**

You judge the probability of something happening based on how easily examples come to mind — how vivid and recent they are, not how statistically representative they are. A dramatic, recent failure becomes proof that a whole category of risk is high. A quiet, background risk with no recent vivid examples gets systematically underweighted.

In a work setting: a startup's founding team just watched a competitor get publicly burned by a security breach. The breach was in every newsletter. For the next quarter, security concerns dominate every product discussion — features get delayed, architectural decisions get re-examined. Meanwhile, the actual statistical risk that has historically killed startups at this stage (running out of runway, failing to retain early customers) gets relatively less attention because those failures are quiet and diffuse and not in the news this week. The team is allocating worry based on what's vivid, not what's probable.

**Groupthink**

In a cohesive group with social pressure toward consensus, dissenting views get suppressed — sometimes explicitly, often through self-censorship. The group develops an illusion of unanimity. People who have concerns don't voice them because they don't want to be the holdout, the pessimist, the person who slows things down. High-status members signal their preference early and others align. The result is a decision that looks like it has buy-in but actually has compliance — and often neither has genuinely stress-tested the core assumptions.

Groupthink is worst in groups that value harmony, move fast, have a dominant leader who expresses opinions early, or have recently succeeded together and developed overconfidence in their collective judgment. It is invisible from inside the group. The meeting feels productive and collaborative. The decision feels shared. The private doubts are filed away.

### Why willpower fails and structure works

Once you know these five patterns, the natural instinct is to try to think your way out of them. To be more open-minded. To really consider the counterevidence. To remind yourself that the sunk cost doesn't matter.

This does not work reliably. The biases operate before conscious reasoning engages. By the time you are consciously evaluating evidence, your attention has already been shaped by confirmation bias. By the time you are weighing options, the anchor has already been set. Willpower is fighting on the wrong battlefield.

What does work is changing the *structure* of the decision process so that the biases have fewer places to hide. Structure means:

- Getting independent views before group discussion, so anchoring from early speakers doesn't flatten everyone's thinking.
- Scheduling a specific exercise to surface bad news, so people don't have to volunteer it in a hostile social environment.
- Assigning specific people to argue the opposing case, so dissent has an official role rather than a social cost.
- Writing down what you believe and why before the evidence comes in, so you can compare after and see where your interpretation shifted.
- Naming the sunk cost explicitly in a meeting, so it stops operating as an unspoken pressure.

Structure works because it changes the defaults. Biases thrive when the path of least resistance is to go along, to filter, to protect the existing position. Structure makes the bias-correcting behavior the path of least resistance — or at least, makes it explicit and scheduled rather than heroic and optional.

### The pre-mortem move in full

Klein's technique is simple enough to explain in two minutes and powerful enough to change what a group decides. The full move:

Before a major commitment is finalized, you take thirty to sixty minutes and run this exercise:

1. The facilitator frames it: "Imagine we're sitting here twelve months from now. The project went forward. It failed — not a little, badly. What went wrong?"
2. Everyone writes privately, silently, for five to ten minutes. No discussion yet. The silence is load-bearing — it prevents the first person's ideas from anchoring everyone else's list.
3. Go around the room. Each person reads one item from their list. Record everything without debate. No defending. No "well that won't happen because..." Just capture it.
4. Continue around the room until the list is largely exhausted.
5. Look at the full list together. Which concerns are appearing across multiple people? Which are new to some and obvious to others? Which items were nobody going to mention if you'd just asked "any concerns?"

The critical insight about why this works: the exercise changes the social permission structure. You are not asking people to raise objections to the plan — you would get polite hedging. You are asking them to be good forensic investigators of a failure that already happened. That framing licenses them to go further. It transforms pessimism from an obstruction into an obligation.

There is a subtler effect too: the instruction "it failed spectacularly" bypasses the optimism bias that softens imagined futures. When you ask someone to imagine failure, they tend to imagine mild failure, a hiccup, something manageable. When you assert that it failed spectacularly, you're forcing the imagination further and surfacing the feared scenarios people hadn't let themselves think through.

### Why pre-mortem beats "what could go wrong?"

The standard risk-review question is "what could go wrong?" This question fails in predictable ways.

First, it keeps the future uncertain. "Could go wrong" allows the optimistic brain to answer "well, lots of things could go wrong but probably won't." The pre-mortem removes the uncertainty. It already went wrong. Your job is to explain why.

Second, "what could go wrong?" is adversarial to the plan. Anyone who answers is, in some sense, arguing against the work the group has done. The pre-mortem is not adversarial — you're doing forensics on an event that already happened, in a universe where the plan went forward. You're not questioning whether to proceed, you're examining what the proceeding looked like.

Third, risk reviews tend to surface the risks people are comfortable naming — the expected, acceptable risks. Pre-mortems tend to surface the risks people have been uncomfortable naming — the ones that felt like they would insult someone's work, or expose a concern that had been tacitly agreed not to discuss.

### Companion habits: the rest of the structural toolkit

The pre-mortem is the headline move, but it works best inside a set of companion practices.

**Seek disconfirming evidence actively.** Before a major decision, assign someone explicitly to find the best case against the current direction. Not to be negative — to be thorough. What is the strongest argument that this is wrong? What data would, if true, change the answer? Where would you find that data? Then go look. If you cannot think of what evidence would change your mind, that is a sign that you have stopped reasoning and started rationalizing.

**Assign a devil's advocate or red team with teeth.** The devil's advocate role only works if the person playing it has genuine permission to push hard and the group is genuinely committed to taking it seriously. A performative devil's advocate — where everyone listens politely and then proceeds exactly as planned — is worse than nothing. It creates an illusion of scrutiny without the substance. Give the role to someone who will use it, give them specific questions to attack, and require that any decision memo address their objections directly.

**Solicit written views before the group discussion.** Ask each stakeholder to write down their assessment and recommendation before they see what anyone else has written. Collect and share. This prevents the anchor problem — everyone has formed a position independently before the first speaker frames the choice. It also makes it much easier to notice when someone has changed their view because of new information versus because they wanted to avoid conflict with a senior person.

**Treat fast agreement as a smell.** In a hard decision, fast agreement usually means one of three things: the decision was actually easy and not a hard decision, someone dominant in the room has signaled a preference and everyone is aligning, or the group has tacitly agreed not to surface the real disagreements. A good default: if a significant decision gets unanimous agreement in under twenty minutes without anyone raising a meaningful concern, stop and ask whether you've actually had the hard conversation.

### Sunk cost in real time

Sunk cost is perhaps the easiest of the biases to name in the abstract and the hardest to excise in practice, because it arrives wrapped in the language of commitment, loyalty, and not being a quitter.

The reframe that helps most: treat the past investment as having bought you to where you are now. Standing here, with what you know now, what is the best move forward? The past spend is not irrelevant to the story — it matters enormously for learning and accountability. But it should have zero weight in the forward decision. You cannot spend it again. You cannot un-spend it. The only question is what happens next.

A concrete practice: when you're in a meeting where sunk cost is live, name it explicitly. "I want to name something. I'm hearing the argument that we should continue partly because of how much we've invested. That's worth flagging as a sunk cost — the investment is gone either way. Let's separate that from the forward case. What's the forward case?" This is not always comfortable to say. It is almost always useful.

One additional wrinkle: sunk time and sunk reputation operate the same way as sunk money, but they're less visible. "We've been working on this for a year" is a sunk time argument. "I've been telling clients this is our direction" is a sunk reputation argument. Both are emotionally powerful and analytically irrelevant to the forward bet.

### The hard truth about self-debiasing

Here is the uncomfortable part of this rung: you are significantly better at spotting these biases in other people than in yourself. When you watch someone else anchor to an early number and then rationalize their way to that number, it is obvious. When you do it yourself, it feels like rigorous thinking.

This asymmetry gets worse as the stakes rise. When the decision is small and low-ego, you can often catch yourself. When the decision is large, public, tied to your identity or career, when you have already staked a position or invested heavily — the appetite for being-wrong evidence shrinks. Not because you become less intelligent, but because the emotional cost of being wrong becomes high enough that the brain works overtime to avoid it. The protection is not conscious. It just happens.

This is why structural defenses must be scheduled, assigned, and on the record — not practiced in the moment as a kind of virtue. Scheduling a pre-mortem before you feel you need one. Assigning disconfirmation to a specific person before you know what the disconfirming evidence will be. Writing down your current beliefs and the assumptions underlying them before the decision is made, so there is a record to compare against. Making dissent a named role rather than a social act of courage.

These are not techniques you deploy when you notice you might be biased. By the time you notice, the bias has usually already shaped the analysis. These are techniques you deploy as a matter of process, for every significant decision, regardless of how confident you feel.

---

## The workflow (copy this)

Use this sequence for any significant decision — something that is hard to reverse, involves real stakes, or has meaningful group buy-in required.

**Step 1: Lock the frame before the analysis.**
Write down, in one or two sentences: what are we deciding, what are the real options, and who is the decision owner? (See Rung 3.) Do this before any substantive discussion. A fuzzy frame is where confirmation bias starts — people fill the vagueness with their preferred conclusion.

**Step 2: Solicit written positions before group discussion.**
Ask each person with meaningful input to write down independently: what they currently think the right call is and why, what their top concern is, and what evidence would change their mind. Collect these before the group convenes. Read them aloud or share them at the start of the meeting. This establishes an anchor-free baseline and surfaces concerns that might not survive a live discussion.

**Step 3: Name any sunk costs in the room.**
Before evaluating options, explicitly list what has already been spent — time, money, reputation — that might be influencing the discussion. Name them as sunk costs. Separate them from the forward case. Make it explicit that the past spend will not appear as a criterion in the forward evaluation.

**Step 4: Run the pre-mortem.**
Frame: it is a year from now, the decision went forward, it failed badly. Five to ten minutes of private writing. Then surface one item per person, round the room, no debate. Record everything. Look for clusters: items multiple people raised independently. Look for surprises: items that were in one person's head but not the group's.

**Step 5: Assign disconfirmation.**
From the pre-mortem list and from your own analysis: what evidence, if discovered, would most change the decision? Assign specific people to go look for that evidence before commitment is finalized. Set a date to report back. This is not a courtesy — if the evidence comes back and nobody looks at it, the exercise was theater.

**Step 6: Assign a devil's advocate if the decision is high-stakes.**
Name a specific person. Give them a specific question to attack. Require the decision memo to respond to their best objections.

**Step 7: Revise and commit.**
Incorporate what the pre-mortem surfaced. If it changed your assessment of any option, say so explicitly. If it didn't change anything, say why. Then make the call. A pre-mortem that produces no revisions is either a sign the decision was very solid or a sign the exercise wasn't taken seriously — worth a moment's reflection to distinguish between them.

---

## Produce the artifact

Copy and fill out this template for your upcoming decision.

```
PRE-MORTEM WRITE-UP
===================

Decision being examined:
[One sentence: what is being decided, what the leading option is]

Decision owner: [Name]
Deadline for commitment: [Date]
Pre-mortem facilitator: [Name]
Date run: [Date]

---

PART 1 — THE IMAGINED FAILURE
"It is [DATE, ~12 months from now]. The decision went forward.
It failed badly. Describe what the failure looks like."

[2-4 sentences of vivid, specific imagined failure — not vague "it didn't work"
but concrete: what did users do, what broke, what was the business impact]

---

PART 2 — CAUSES SURFACED (from individual pre-mortem writes)

Participant: [Name]
Their top causes:
  1.
  2.
  3.

Participant: [Name]
Their top causes:
  1.
  2.
  3.

[Repeat for each participant]

---

PART 3 — CLUSTERS AND SURPRISES

Items raised by multiple people independently:
  -
  -

Items that surprised some participants (were not on their radar):
  -
  -

---

PART 4 — DISCONFIRMING EVIDENCE SOUGHT

For each major concern from Part 2/3, list:

Concern: [State it]
Evidence that would, if found, most change the decision:
Who is assigned to look: [Name]
Report-back date: [Date]
Result (fill in after): 

---

PART 5 — SUNK COSTS NAMED

List all past investments that might be influencing this decision:
  - [Time / money / reputation already spent]:

Explicit statement: The above sunk costs will not appear as a criterion
in the forward evaluation. The forward case stands or falls on its own merits.

---

PART 6 — POST-MORTEM OF THE PRE-MORTEM
(fill in after decision is made)

Did the pre-mortem change the decision or any of its conditions? [Yes/No/Partially]
If yes, what changed:
If no, was the exercise valuable anyway? (i.e., did it surface concerns that were
then addressed, even if the conclusion held):
```

---

## Pitfalls

**Pitfall 1: The pre-mortem as theater after the emotional commitment is made.**
The tell: the pre-mortem is scheduled after a long alignment process in which the decision has already been effectively made at a social level — the sponsor has signaled strong preference, the team has been briefed as if it's decided, the prep work is already underway. The session produces concerns, everyone nods, the concerns are noted in a doc, and the plan proceeds exactly as before.
Fix: Schedule the pre-mortem *before* social momentum has calcified — ideally as a mandatory step in the decision process, not a last check before announcement. If the pre-mortem cannot, in principle, change the outcome, don't run it. Run it only when the decision is still genuinely open.

**Pitfall 2: Debiasing others while exempting yourself.**
The tell: you are excellent at calling out when someone else is anchoring or showing sunk-cost thinking, but you have not applied the same scrutiny to your own position. You frame your view as "the baseline" and other views as the deviations that need defending.
Fix: Apply the same scrutiny you'd apply to a colleague's reasoning to your own. A useful habit: write down your position and the three best arguments against it, before you know what position others will take. If you find you cannot generate strong arguments against your own view, treat that as a sign of confirmation bias, not a sign your view is obviously correct.

**Pitfall 3: A devil's advocate with no teeth.**
The tell: someone is assigned to play devil's advocate, they raise some concerns, the group listens politely, and the decision proceeds with no explicit response to the concerns raised. The role becomes a ritual rather than a process.
Fix: Require the decision memo or commit document to explicitly address the devil's advocate's strongest objections. Not dismiss them — address them. If the objection is wrong, say why. If the objection is right, say what changed. The devil's advocate's concerns should appear in writing alongside the decision.

**Pitfall 4: Mistaking comfort for consensus.**
The tell: the meeting ends with heads nodding and a feeling of warmth, but nobody said anything challenging. You interpret the absence of dissent as agreement.
Fix: Distinguish between *buy-in* (people genuinely believe this is the right call) and *compliance* (people are going along because the social cost of dissenting was too high). The strongest signal of real buy-in is that people voiced concerns and were heard — not that they stayed quiet. If the meeting was comfortable throughout, probe: did we actually stress-test this, or did we just not create a safe enough environment for dissent?

**Pitfall 5: Sunk-cost rationalization dressed up as strategic thinking.**
The tell: the forward case for continuing is framed in terms of "not wasting" past investment, "maintaining credibility," or "we're too far in to turn back." The analysis focuses heavily on what stopping would mean, rather than what continuing would produce.
Fix: Run a clean forward analysis. Assume you are starting fresh today with no prior investment. Given what you know now, would you start this? If no, or if you'd do it materially differently, that gap is the sunk cost talking. The forward case must stand on its own.

**Pitfall 6: Availability bias in the pre-mortem itself.**
The tell: the failure scenarios that come up in the pre-mortem are the ones that are vivid and recent — the kind of failure you just read about in a case study, or that your last project experienced — rather than the statistically most likely failure modes for this specific decision.
Fix: After the pre-mortem surfaces vivid scenarios, step back and ask: are these the most probable failure modes, or just the most memorable? What does the base rate say about how decisions like this typically fail? (See Rung 4 on base rates.) The pre-mortem surfaces what's in people's heads; base rates tell you what actually happens most often. Use both.

---

## Terms used

- **Confirmation bias**: The tendency to seek, notice, and weight information that confirms your existing belief, while discounting information that challenges it — operating mostly below conscious awareness.

- **Anchoring**: The cognitive tendency to rely disproportionately on the first piece of information encountered (the anchor) when making judgments; subsequent thinking adjusts from the anchor rather than evaluating cleanly.

- **Sunk cost fallacy**: Treating past investment (time, money, reputation) as a reason to continue a course of action, even when the forward-looking case for continuing is weak; the error is letting irretrievable past spend influence a decision about the future.

- **Availability heuristic**: Judging the probability of an event based on how easily examples come to mind — favoring vivid, recent, emotionally salient examples over statistically representative ones.

- **Groupthink**: The suppression of dissent in a cohesive group under social pressure toward consensus, producing an illusion of unanimity while private doubts go unvoiced.

- **Pre-mortem**: A technique (developed by Gary Klein) in which, before committing to a plan, participants imagine it is a year later and the plan failed spectacularly — then write privately why they think it failed, surfacing suppressed concerns while dissent is still cheap.

- **Disconfirming evidence**: Information that, if true, would weaken or contradict the current leading hypothesis or plan; actively seeking it is a structural defense against confirmation bias.

- **Devil's advocate / red team**: A person or group formally assigned to argue the strongest case against a proposed decision, giving dissent an official role rather than a social cost.

- **Buy-in vs. compliance**: Buy-in is genuine belief that a decision is right; compliance is going along because the cost of dissent is too high. They can look identical in a meeting and behave very differently in execution.

- **Consensus tax**: The cost paid in decision quality when a group optimizes for agreement over accuracy — smoothing over real disagreements to reach a conclusion everyone can live with, rather than the conclusion the evidence best supports.

- **Decision quality**: The quality of the reasoning process, the information used, and the framework applied at the time of the decision — evaluated independently of how the outcome turns out.

- **Inside view**: Forecasting based on the specific details of the current situation, without reference to how similar situations have played out historically; tends toward overconfidence and underestimation of obstacles.

- **Outside view**: Forecasting by asking "how do things like this usually go?" — using base rates from comparable cases as a reality check on inside-view optimism.

- **Overconfidence**: Systematic overestimation of the accuracy of one's own beliefs or predictions; one of the most robust findings in judgment research, particularly pronounced under uncertainty.

---

## Going deeper

**Read:**
The academic foundation is Gary Klein's work on naturalistic decision-making and the pre-mortem technique — his book *Sources of Power* is a thorough account of how experts actually make decisions under uncertainty. Daniel Kahneman's *Thinking, Fast and Slow* is the most thorough treatment of the bias catalog, including anchoring and availability, with the research behind each. The section on "noise" in Kahneman, Sibony, and Sunstein's *Noise* extends the bias framework to organizational judgment.

**Practice:**
Run a pre-mortem on a decision you are genuinely in the middle of — not a hypothetical. Notice whether the act of writing privately before speaking changes what you put down. Then run one with a team. Notice whether the items that come up in the team session were on anyone's spoken list already, or whether they emerged specifically because the exercise created permission.

A second practice: for one week, every time you find yourself making an argument for a course of action, stop and spend three minutes writing the best argument against it. Notice how much effort that takes and how it changes (or doesn't change) your view.

**Bridge to Rung 8 — Disagree and Commit:**
The pre-mortem and the structural debiasing tools are designed to surface dissent while it is still cheap — before the commitment is made. But what happens when the pre-mortem surfaces real, genuine disagreement, the concerns are addressed, and people *still* disagree? This is exactly where Rung 8 begins. Disagree and Commit is the practice of making dissent explicit, choosing anyway when a decision must be made, and then getting genuine commitment to the chosen path — not grudging compliance, not private score-keeping, not quiet sabotage, but wholehearted execution on a path you may not have chosen yourself. The structural habits from this rung make that transition possible: if people feel their concerns were heard, named, and genuinely weighed — not steamrolled — the leap to commitment becomes less costly. Rung 8 picks up at the moment after the call is made and asks: now what?
