# Rung 9 — Form Falsifiable Hypotheses and Run Cheap Experiments

> **The most valuable experiment in engineering is the one that kills a bad idea early and cheap**: convert an uncertain belief into a falsifiable claim, design the cheapest test that could disprove it, and let the result actually change your mind.

**Tier:** Expert  ·  **Lesson handle:** A load-bearing uncertainty written as a falsifiable hypothesis (with the result that would disprove it), plus the cheapest experiment designed to settle it.

---

## Intuition

A patient walks into a clinic with fatigue, night sweats, and a mild fever. The doctor has two competing theories. The scary one: lymphoma. The manageable one: a low-grade viral infection. Both fit the symptoms. Both are possible.

Here is where a good doctor and a bad one diverge — not in knowledge, but in sequencing. The bad doctor books the expensive full-body imaging, the tissue biopsy, the specialist referral, all in parallel, because "better safe than sorry." The good doctor orders one cheap blood test — a complete blood count with differential — because if the result comes back with normal lymphocyte counts, it rules out the scary diagnosis almost entirely. If the CBC looks normal, you've just saved two thousand dollars and a week of terror. If it doesn't, you proceed with exactly the same next step you were going to anyway.

That is the core move of this rung: **size the test to the uncertainty**. Before you commit to the full investigation, find the single cheap result that would disprove your most load-bearing fear — or your most load-bearing hope. Run that first. Let it kill the bad path before you've walked a mile down it.

Engineers face this constantly. You have a belief — "the database is the bottleneck" — and you are about to spend two weeks refactoring the query layer. A five-minute timing spike might tell you you're wrong, that the bottleneck is actually in the serialization layer downstream, and you'd be refactoring the wrong thing. The experiment costs five minutes. The refactor costs two weeks. The value of the experiment is enormous, and it is only enormous if you run it before the refactor.

This is not about being timid or over-cautious. It is about being precise. An expert engineer does not skip thinking — they compress it. They find the belief that is doing the most load-bearing work, ask what evidence would prove it false, and reach for the cheapest thing that generates that evidence. Everything else follows from that.

---

## What's actually happening

### Falsifiability: the dividing line between knowledge and faith

The philosopher Karl Popper made the distinction famous in science, but it applies just as plainly to engineering reasoning: **a claim is only meaningful if it can, in principle, be wrong**. A belief that cannot be disproved is not knowledge — it is faith. It may still be a reasonable working assumption, but you should hold it differently than you hold things you have actually checked.

In daily engineering practice, the line between falsifiable and unfalsifiable beliefs is constantly crossed without notice. Consider these pairs:

- "The system is slow" vs. "p95 latency on the user-profile endpoint exceeds 800ms under our current production load."
- "The team is misaligned" vs. "The last three sprint planning meetings ended with three engineers having different understandings of the acceptance criteria for the same ticket."
- "The architecture won't scale" vs. "At ten times current write volume, the single-writer lock on the state table will become the bottleneck, causing write queues to back up past our SLA."

The left-hand versions feel like observations. They are not. They are moods dressed as claims. You cannot run an experiment to disprove "the system is slow" because the claim is not specific enough to be contradicted by any particular measurement. But you absolutely can run an experiment to disprove the p95 claim. You measure it. Either it's above 800ms or it isn't.

The discipline of falsifiability forces you to be specific. And specificity, more than almost any other property, is what separates expert reasoning from novice reasoning. Novices hold vague beliefs and get confused when evidence doesn't settle the question. Experts hold specific beliefs, which means the evidence actually has something to bite on.

### Where the load-bearing beliefs come from

Not every belief is worth testing. The beliefs worth testing are the ones your plan depends on. A **load-bearing belief** — first introduced in rung 4 when you sorted facts from inferences from guesses — is one where if it turns out to be wrong, a significant part of your approach collapses. It is the inference you treated as a fact, the assumption you imported without checking, the guess that is doing the most work.

Rung 4 is where you identify which of your beliefs are facts, which are inferences, and which are guesses. Rung 9 is where you take the most load-bearing inference or guess and sharpen it into a falsifiable hypothesis — and then test it cheaply before betting your implementation on it.

The connection to rung 8 is equally tight. When you traced second- and third-order effects, you likely found an "and then what?" that worried you — a downstream consequence you were uncertain about, a place where your fix might create a new problem. That uncertainty is a prime target for a cheap experiment. If you can run a probe that either confirms or disconfirms the downstream concern before you ship, you should.

### The structure of a falsifiable hypothesis

A well-formed hypothesis has four parts:

1. **The claim**: a specific, measurable assertion about how the system currently behaves — not a goal, not a wish, but a belief about reality.
2. **The mechanism**: a one-sentence causal story for why you believe the claim is true. This matters because it tells you what to actually test.
3. **The kill result**: the specific result that, if it came back, would disprove the claim. This is defined before the experiment runs.
4. **The confidence threshold**: roughly how surprised you'd have to be to update your belief. "If the DB call is under 100ms in isolation, my hypothesis is dead."

The kill result is the piece most engineers skip, and it is the most important. Without it, any result can be rationalized as confirmation. Humans are extremely good at explaining away evidence that contradicts their favored theory. The only protection against this is deciding, in advance and in writing, what it would look like to be wrong.

### Seeking disconfirmation

Confirmation bias is not a moral failing — it is a structural property of human cognition. When you have a theory, your pattern-recognition system is actively searching for evidence that fits it and discounting evidence that doesn't. This means that running an experiment you expect to confirm your hypothesis generates almost no information. You will find the confirming evidence, feel validated, and proceed — even if the disconfirming evidence was right there, quietly off to the side.

The correction is deliberate and uncomfortable: **actively seek the evidence that would prove your favored theory wrong**.

This means choosing the test most likely to kill your hypothesis, not the one most likely to confirm it. It means, after running the test, explicitly asking "what would the disconfirming result look like?" and checking whether you saw any of it. It means noticing when you are elaborately explaining away an anomalous result rather than taking it seriously.

This is hard. Intellectual honesty has a real cost — the cost of abandoning an idea you've invested time in, of telling a stakeholder the approach is wrong, of going back to the drawing board. The payoff is equally real: you stop throwing engineering effort at a path that was going to fail anyway. You find out in five minutes instead of five weeks.

A useful mental trick: after forming your hypothesis, play the role of a skeptical colleague who is convinced it is wrong. What evidence would they point to? What would they measure first? That is the experiment you should run.

### The spectrum of experiment cost

Not all experiments cost the same, and not all uncertainties warrant the same investment. There is a rough spectrum, from cheapest to most expensive:

**Back-of-envelope estimate**: You reason about the likely magnitude of an effect using basic math and known order-of-magnitude facts. No code, no environment, no data access required. Takes minutes. Example: "At our current 10k requests/minute and a 50-byte average payload, we're generating roughly 30MB/minute of traffic. The concern about bandwidth saturation is probably not load-bearing at this scale." This type of experiment is criminally underused. Many expensive engineering debates could be settled by a five-minute calculation.

**Code read or trace**: You look at the code path, the query plan, the configuration — without running anything. You are looking for structural confirmation or disconfirmation. "Is there actually a lock here?" "Does this code path actually execute the N+1 query I think it does?" Often surfaces the answer without any runtime at all.

**Timing spike or microbenchmark**: A small, throwaway script that measures the specific thing you believe is the bottleneck. Five to twenty minutes to write. Produces direct measurement of the claim. This is the canonical cheap experiment for performance hypotheses and is frequently decisive.

**Production probe**: A targeted read from production data or production metrics that addresses the hypothesis without any code change. "Look at the p95 breakdown in existing observability tooling." "Pull a sample of the relevant records and check the distribution." Requires production access and careful scoping, but generates real-world data without any risk.

**Throwaway prototype**: A minimal implementation of the uncertain piece — not the full solution, just the part whose feasibility is in question. "Can I get this third-party API to return the shape I need?" "Does this caching strategy actually reduce the DB load in a local simulation?" Costs more than a timing spike but far less than a full implementation.

**Controlled canary or A/B**: A limited production deployment to a subset of traffic or users. This is expensive in engineering and operational overhead, and it is appropriate only when the uncertainty is high-stakes and cannot be resolved with cheaper experiments. Do not start here.

```mermaid
flowchart TD
    A["Load-bearing uncertainty"] --> B{"Can a back-of-envelope<br/>calculation settle it?"}
    B -->|Yes| C["Run the calculation"]
    B -->|No| D{"Can a code read<br/>settle it?"}
    D -->|Yes| E["Read the code or query plan"]
    D -->|No| F{"Can a timing spike<br/>settle it?"}
    F -->|Yes| G["Write the spike"]
    F -->|No| H{"Can a production probe<br/>settle it?"}
    H -->|Yes| I["Pull the production data"]
    H -->|No| J["Throwaway prototype,<br/>or last resort, a canary"]
```
*Work left to right through the cost spectrum — stop at the first cheap test that would actually resolve the uncertainty.*

The rule is simple: **pick the cheapest experiment that resolves the most uncertainty, especially on the riskiest part of your decomposition**. This connects directly to rung 5, where you identified which parts of the problem are coupled and which carries the most risk. The riskiest part — the one whose failure would invalidate the most other parts — is the first place you should point a cheap experiment.

### What makes an experiment too expensive

An experiment is too expensive if its cost (in time, coordination, engineering effort, or operational risk) exceeds the value of the information it generates. A two-week prototype to test a hypothesis that a ten-minute calculation would settle is an expensive experiment. A full schema migration to test a query performance theory that a read of the existing query plan would answer is an expensive experiment.

The mistake is not running expensive experiments when they are warranted. Sometimes the uncertainty is high-stakes enough, and the cheaper proxies inadequate enough, that the expensive experiment is the right call. The mistake is running the expensive experiment reflexively — out of thoroughness, out of risk aversion, out of the desire to feel like you've "done the work" — without first checking whether a cheaper one would have answered the question.

---

## The workflow (copy this)

**Step 1: Identify the load-bearing uncertainty.**
Look at your current understanding of the problem. Ask: "What belief am I about to act on that, if wrong, would invalidate a significant part of my plan?" This is your target. It is usually one of the inferences from rung 4 that you treated as a fact, or one of the second-order effects from rung 8 that worried you. Write it down in plain language.

**Step 2: Make it falsifiable.**
Rewrite the belief as a specific, measurable claim. Strip the vagueness. Name the system, the metric, the magnitude, the conditions. Turn "the DB is slow" into "the p95 latency on this specific query class exceeds 600ms under production read load." If you cannot make the claim specific enough to be measurable, that is diagnostic — you are holding a mood, not a hypothesis, and you need to figure out what you actually believe.

**Step 3: Name the kill result up front.**
Before you design the experiment, write down: "I would abandon this hypothesis if the result showed ___." Be concrete. Be specific. Commit to it in writing before you run anything. This is the protection against post-hoc rationalization.

**Step 4: Design the cheapest experiment that resolves the uncertainty.**
Work through the spectrum. Can a calculation settle this? A code read? A timing spike? A production probe? Start at the cheapest end and move right only when the cheaper option genuinely cannot answer the question. Do not gold-plate the experiment.

**Step 5: Run the experiment.**
Keep it scoped. The experiment is not the project. It is a targeted probe. Resist the temptation to expand scope mid-experiment ("while I'm here, let me also check…"). Expanding scope increases cost and muddies the result.

**Step 6: Read the result honestly.**
Compare the result to your kill result. Did you see the kill result? If yes, your hypothesis is dead — update your beliefs and revise your plan. If no, your hypothesis survived this test, which increases your confidence but does not prove it. Explicitly look for any anomalous data you might be tempted to explain away. Name it. Either dismiss it with a reason or let it update your belief.

**Step 7: Decide and proceed.**
If the experiment killed your hypothesis, go back to step 1 with a revised hypothesis. If the hypothesis survived, decide whether your confidence is now sufficient to act on it, or whether another cheap experiment would meaningfully reduce the remaining uncertainty. This connects directly to rung 10: the question of when you know enough to move.

---

## Produce the artifact

```
HYPOTHESIS + EXPERIMENT CARD
=============================

## Load-bearing uncertainty
[Write the belief you're about to act on, in plain language.]

## Falsifiable hypothesis
Claim: [Specific, measurable assertion about how the system currently behaves.]
Mechanism: [One-sentence causal story — why do you believe this is true?]
Conditions: [Under what load, context, or scenario does this claim hold?]

## Kill result
I will abandon this hypothesis if: [Specific result, stated in advance.]
E.g. "If the isolated query runs in under 80ms, the DB is not the bottleneck."

## Experiment design
Type: [ ] Back-of-envelope  [ ] Code read  [ ] Timing spike  [ ] Production probe  [ ] Prototype  [ ] Other
Description: [What exactly will you measure or build?]
Scope limit: [What is explicitly out of scope for this experiment?]
Estimated cost: [Time, effort, risk]

## Why not cheaper?
[One sentence: why the cheaper experiment types above this one would not resolve the uncertainty.]

## Result (fill in after running)
Observed: [What did you actually see?]
Kill result triggered? [ ] Yes  [ ] No
Anomalous data noticed: [Any results you were tempted to explain away?]

## Belief update
[One sentence: how has your belief changed as a result? What do you do next?]
```

Use one card per load-bearing uncertainty. For a typical engineering decision, one to three uncertainties usually dominate — address those first. Resist filling out this card for low-stakes, easily reversible beliefs; that is overhead you do not need. Reserve it for the claims where being wrong is expensive.

---

## Pitfalls

**Pitfall 1: The unfalsifiable belief dressed as analysis**
*The tell:* Your hypothesis cannot be cleanly stated as a measurable claim. It uses words like "probably," "generally," "tends to," "in most cases" without specifying what would constitute an exception. You feel like you've analyzed the problem, but the belief is structurally identical before and after.
*Fix:* Apply the measurement test: "What number, rate, or binary outcome would I point to?" If you can't name one, the belief isn't specific enough to test. Keep narrowing until you have something a result could contradict.

**Pitfall 2: Designing the test to confirm, not to disprove**
*The tell:* You run an experiment and feel satisfied, but you realize afterward that no result it could have produced would have changed your mind. The test was structured to produce confirming evidence and had no pathway to a disconfirming result.
*Fix:* Before running any experiment, ask: "What result would kill this hypothesis?" If you can't answer that, the test is designed to confirm, not to falsify. Redesign it so the kill result is actually reachable.

**Pitfall 3: Over-investing in the experiment**
*The tell:* You spend a week building a realistic prototype to test something a five-minute calculation would have answered. Or you run a full controlled experiment with statistical rigor to settle a question whose answer only needs to be "approximately right."
*Fix:* Work left-to-right through the cost spectrum explicitly. Ask: "Would a back-of-envelope estimate give me 80% of the confidence this prototype would?" Often the answer is yes. The value of a cheap experiment comes from the cost differential with the next most expensive approach.

**Pitfall 4: Not committing to the kill result before running the test**
*The tell:* You run the experiment, see a result, and immediately begin interpreting it. Any result, positive or negative, ends up getting interpreted as "consistent with" your hypothesis. You never feel like the hypothesis was actually at risk.
*Fix:* Write the kill result before you run anything, and share it with at least one other person who will hold you to it. This makes post-hoc rationalization much harder. The discomfort of pre-committing is the mechanism — it forces you to actually risk the belief.

**Pitfall 5: Testing the convenient uncertainty instead of the load-bearing one**
*The tell:* You run a rigorous, well-designed experiment on a question that is easy to test, while the belief your whole plan depends on remains unexamined. The experiment gives you a satisfying data point but does not reduce the actual risk.
*Fix:* Before designing any experiment, explicitly rank your uncertainties by how load-bearing they are. Ask: "If this belief turned out to be wrong, what would happen to my plan?" Test the highest-ranked uncertainty first, even if it is harder to test. A well-designed cheap experiment on the hard question is almost always better than a perfect test of the easy one.

**Pitfall 6: Ignoring a disconfirming result because you're attached**
*The tell:* The experiment came back with the kill result, and you find yourself generating elaborate explanations for why it doesn't really count — "the test environment wasn't representative," "that's an edge case," "the measurement was probably off." You proceed as if the test confirmed your hypothesis.
*Fix:* Treat generated explanations for anomalous results with deep suspicion. Each explanation is a claim that itself deserves scrutiny. Ask: "Is this explanation independently testable?" If it is, test it. If it isn't, you are rationalizing. The whole point of defining the kill result up front was to prevent this exact move.

---

## Terms used

- **Falsifiable hypothesis**: A claim specific enough that a result could prove it wrong. Distinguishes testable beliefs from unfalsifiable assertions. The core object this lesson produces.

- **Load-bearing belief**: An inference, assumption, or guess that a significant part of your plan depends on. If it turns out to be false, major pieces of your approach collapse. These are the beliefs worth testing.

- **Kill result**: The specific result, defined before an experiment runs, that would disprove the hypothesis. Committing to it in advance is the main protection against post-hoc rationalization.

- **Disconfirming evidence**: Evidence that would prove a hypothesis wrong. Actively seeking disconfirming evidence is the correction for confirmation bias — and the hardest intellectual discipline in this rung.

- **Confirmation bias**: The structural tendency to notice and weight evidence that confirms your existing belief more heavily than evidence that contradicts it. Not a moral failing; a cognitive default that requires deliberate correction.

- **Sizing the experiment**: Matching the cost of the test to the value of the information — specifically, choosing the cheapest experiment that resolves the most uncertainty.

- **Cheap experiment**: An investigation that resolves a load-bearing uncertainty at low cost in time, effort, or operational risk. The spectrum runs from back-of-envelope estimates through timing spikes, production probes, and throwaway prototypes.

- **Back-of-envelope estimate**: A rough quantitative calculation using order-of-magnitude facts, done without code or tooling. Often sufficient to rule out or confirm a concern. Frequently underused.

- **Production probe**: A targeted read from production data or observability tooling to answer a specific question, without any code change or deployment. Generates real-world data at low risk.

- **Prototype**: A minimal, throwaway implementation of the uncertain piece of a design, built specifically to test feasibility or behavior rather than to ship. Scoped to the question, not to the full solution.

- **Spike**: A time-boxed technical investigation — often a small script or minimal code path — run specifically to answer a narrow technical question. A specific type of cheap experiment, often used for performance or integration uncertainty.

- **Sizing the experiment**: The practice of choosing the level of investment in a test based on how much information it generates relative to its cost, not based on thoroughness or rigor as ends in themselves.

- **Inference**: A belief that follows from other beliefs or observations but has not been directly verified. The primary target for hypothesis formation — inferences that are load-bearing are the first things to test.

- **Quiet promotion (of an inference to a fact)**: The cognitive pattern where an inference gets treated as a fact through repetition, without ever being verified. Rung 4 is about catching this; rung 9 is about testing the high-value cases.

- **Load-bearing belief**: See above. Used interchangeably with "load-bearing inference" when the belief in question has not been directly checked.

- **Decomposition**: The rung 5 skill of breaking a problem into its constituent parts. The riskiest part of the decomposition is the prime target for a cheap experiment.

- **Risk-first ordering**: The principle that the riskiest or most uncertain part of a plan should be addressed first — including tested first. If the riskiest part fails, you want to know before you've built everything that depends on it.

- **Second-order effect**: A downstream consequence of a change, one step removed from the direct effect. Uncertain second-order effects identified in rung 8 are strong candidates for cheap experiments.

- **Point of sufficient information**: The moment at which further analysis or testing costs more than the uncertainty it removes. Rung 10 is entirely about recognizing this point. This rung is the practice that makes it reachable.

- **Analysis paralysis**: The failure mode of continuing to test, analyze, or deliberate past the point of sufficient information, either because of perfectionism or risk aversion. Running cheap experiments reduces this risk by building justified confidence faster.

- **Residual uncertainty**: The uncertainty that remains after your experiments. Some residual uncertainty is always present and appropriate. The question rung 10 asks is whether the remaining uncertainty is small enough to act on.

---

## Going deeper

**Read:**
- Any treatment of the scientific method that covers the hypothetico-deductive model is useful background — not for the philosophy, but for internalizing the structure of a testable claim. Richard Feynman's public lectures on the scientific method are short, vivid, and directly applicable to engineering thinking.
- Decision theory literature on the value of information formalizes the intuition about sizing the experiment: an experiment is worth running if its expected information value exceeds its cost. You do not need the math — the concept is the thing.

**Practice:**
- Pick your current most load-bearing belief about a system you are working on. Write it down. Try to make it falsifiable. Notice whether you can — if you struggle, that is the whole lesson.
- The next time you are in a meeting where a technical dispute is happening ("I think the problem is X"), ask: "What would we see if X were wrong?" Often the room goes quiet. The question is the practice.
- Before your next performance investigation, write down your hypothesis and your kill result before you open any tooling. Compare what you wrote to what you actually found.

**Bridge to rung 10:**
This rung teaches you to test the beliefs that matter most, cheaply and honestly. But testing generates confidence, not certainty. Once you have run your cheap experiments and updated your beliefs, a new question opens: when is your understanding good enough to act? When does further testing cost more than the remaining uncertainty is worth? When is the responsible move to stop analyzing and commit?

That is the question rung 10 answers. The Master rung is not about more sophisticated testing — it is about the judgment that knows when testing is done. It requires fluency with everything from rung 1 through rung 9: you need to have restated the problem, surfaced assumptions, sorted facts from inferences, decomposed correctly, ruled out dead ends, generated real options, traced downstream effects, and tested your load-bearing beliefs cheaply. When all of that has been done with integrity, rung 10 is the moment you look at the residual uncertainty, look at the cost and reversibility of acting, and make the call.

The trap rung 9 sets up — and rung 10 releases — is the temptation to keep running experiments indefinitely, because uncertainty is always reducible and more information always feels safer. The expert knows how to test. The master knows when to stop.
