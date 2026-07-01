# Rung 4 — Separate Facts from Inferences from Guesses

> **Most confident wrongness is a chain of inferences mistaken for a chain of observations.** Sort every belief you hold about a problem into what you actually saw, what you concluded from it, and what you're just assuming — then find the inference the most depends on and ask how you'd actually verify it.

**Tier:** Novice  ·  **Lesson handle:** A line-by-line tag of every belief about a real problem as [fact] / [inference] / [guess], plus a one-sentence verification plan for the load-bearing inference.

---

## Intuition

Picture a detective's incident board — the corkboard covered in photographs, sticky notes, and string.

The detective uses three colors of pin. Red pins mark things that were directly observed: the security camera showed the suspect entering at 9:14 PM, the cashier's receipt has a timestamped signature, the broken window was found by the first officer on scene. These are facts — sourced, datable, verifiable by anyone who checks the same footage or evidence bag.

Yellow pins mark inferences: the suspect must have known the alarm code, the robbery was pre-planned rather than opportunistic, the inside door wasn't forced so someone let them in. Each of these *follows from* the red pins, but only if a set of unstated assumptions holds. Maybe the alarm code is pinned to the wall in the break room. Maybe the door hinges were loose. An inference is a hop across a gap — usually a reasonable hop, but a hop nonetheless.

Blue pins are the hunches: this feels like the same crew that hit the Westside store, the timing suggests someone watching the place for weeks, the getaway route implies local knowledge. These aren't derived from evidence at all. They're pattern-matches from prior experience, background intuition, guesses. Sometimes the best guess in the room turns out to be right. But it starts as a blue pin, not a red one.

Now here is where cases — and engineering problems — collapse. The detective gets tired. The team has a Monday standup. Someone says "we know they had the alarm code" — and nobody corrects them, because everyone already *believed* it. The yellow pin got moved to the red row. A week later, the whole theory of the crime is built on what was actually an inference from a single, debatable observation. When the real explanation surfaces, the team is genuinely baffled: "But we *knew* they had the code."

You've seen this in engineering. The team *knows* the timeout is happening in the database layer. They *know* the cache is warm because they warmed it last Tuesday. They *know* the third-party service has been reliable since the incident in March. Except they don't know any of these things. They inferred one, assumed one, and guessed one — and somewhere between the Slack thread and the third standup, the hedges fell off.

That is what this lesson is about: keeping the pins the right color.

---

## What's actually happening

### The three bins

Before you can keep the pins the right color, you need precise definitions of each bin. These are not fuzzy categories — the distinction is sharp and worth arguing about when it matters.

**Fact:** Something you observed directly or that was recorded in a primary source you can point to. A fact has provenance — you can say *how* you know it, and someone else could in principle go check the same source and agree. "The error log at 14:32:07 shows a connection timeout with error code 1045" is a fact. "There were three database errors in the past hour" is a fact if you pulled it from the monitoring dashboard yourself. A fact does not mean *important* or *load-bearing* — it just means *sourced*.

**Inference:** Something you concluded from one or more facts by applying reasoning, pattern recognition, or domain knowledge. Inferences are usually reasonable — in fact, most useful thinking is inference. The question is not whether you inferred something but whether you *know* you did. "The timeout is happening in the database layer, because the error code is a connection refusal from the DB port" is an inference. It might be right. But it depends on the assumption that error code 1045 always means what you think it means on this version of this database driver, that no proxy is swallowing packets before they reach the DB, that the logs are reporting the right layer. An inference can be very confident and still be wrong.

**Guess:** Something you believe but haven't derived from any particular observation or chain of reasoning. Guesses often come from experience, pattern matching across past incidents, or background assumptions that have calcified over time. "The cache is probably cold — we saw this same latency spike last month when the cache TTL expired" is a guess wearing the clothes of an inference. There's a pattern match there, but it's not a derivation. "The third-party API has probably been fine — they've been solid lately" is a guess. Guesses are not disreputable; they're often the fastest way to orient yourself at the start of an investigation. The problem is calling them something else.

### Engineering examples, end to end

Here is the same scenario tagged three ways:

You're investigating why a feature that was working yesterday is returning errors for a subset of users today.

| Belief | Tag | Reasoning |
|--------|-----|-----------|
| The error rate increased around 11 AM | [fact] | Seen directly in the dashboard |
| The affected users are all on mobile | [inference] | Derived from the user-agent breakdown in the error logs — but assumes user-agent reporting is reliable |
| The deploy at 10:45 AM caused it | [inference] | Temporal correlation, not causation — something *else* could have changed at 10:45 |
| The deploy only changed the payment module | [fact] | Pulled from the git diff |
| Mobile users use a different payment flow | [inference] | Based on last quarter's spec — assumes the spec is current |
| Nobody tested the new flow on mobile | [guess] | Feeling, not verified — you haven't checked the QA notes |
| It'll fix itself if we roll back | [guess] | Optimism from experience; other things may depend on the new code |

Notice how many load-bearing beliefs in a typical incident response are inferences or guesses. That is normal. The problem is not having inferences — you cannot function without them. The problem is not *knowing* you have them.

### The quiet promotion

This is the single most dangerous phenomenon the three-bin framework is designed to catch.

An inference gets stated once with appropriate hedging: "I think the timeout is in the DB layer." Someone else repeats it in the next standup without the hedge: "The timeout is in the DB layer." A third person writes it in the incident doc. By Friday it's in the runbook as a known behavior. Nobody is lying. Nobody is even being careless. Hedges erode through repetition the same way a riverbank erodes: a little at a time, invisibly, until the ground shifts.

The quiet promotion is particularly hard to catch because the inference often *is* correct. Most of the time the timeout really is in the DB layer, and the inference hardens into fact without consequence. The team gets a false confidence in their inference-as-fact pipeline. Then one day the inference is wrong — the timeout is in a DNS lookup that precedes the DB connection — and nobody goes back to question the now-solid-feeling belief that was never actually verified.

The tell: in a discussion, you hear a statement asserted with full confidence, and when you trace it back you cannot find an observation — only another assertion. That's a promoted inference.

### The interrogation habit

The antidote is a single question applied to any load-bearing belief: "How do I actually know this — did I see it, or did I conclude it?"

Tracing a belief to its source is not about doubting everything. It's about knowing what kind of thing you're resting your decision on. This question is most valuable at two moments:

**Before you commit to a diagnosis.** If you're about to spend three days fixing what you believe is the root cause, spend five minutes tracing the belief that root cause. Where does it come from? A log entry? A colleague's memory? A pattern match from last year? If it's the latter two, it probably needs a fast check before you build on it.

**When a discussion stalls or loops.** Most engineering arguments that go nowhere are arguments between two inferences that both parties have promoted to facts. "The bottleneck is clearly the database" vs. "the bottleneck is clearly the API serialization layer" — if neither person can point to a measurement, you have two guesses in a fistfight. The resolution is not to argue harder; it's to pull up a profiler.

### Connection to debugging

The reason most bugs take longer than they should to fix is not that the fix is hard. It's that the team spent time on the wrong fix first, because they diagnosed from an inference rather than a fact.

The false fact that was really an inference is almost always somewhere in the chain. "We know the data coming in is correct" — do you? Did you log it? "We know this code path isn't being hit" — do you? Did you add an instrument or are you reasoning from structure? "We know this worked last time we deployed" — in this environment? With this dataset?

Every time you find yourself saying "we know" about something you haven't directly observed, that is a location where a bug could be hiding. The bug is almost never behind a real fact. It hides behind the belief that felt like a fact.

### Spectrums, not categories

The three bins are useful simplifications. In practice, certainty exists on a spectrum:

- A fact you observed yourself ten minutes ago in a live system is stronger than a fact from a log file that might have a buffering lag.
- An inference derived from two independent observations is stronger than one derived from a single ambiguous one.
- A guess based on deep domain experience is more actionable than a guess based on nothing.

The bins are a forcing function for honest labeling, not a claim that all facts are equal or all guesses are useless. The point is to *know which bin you're in* rather than letting everything float in the unmarked middle.

---

## The workflow (copy this)

Use this when you're orienting on a problem — especially before diagnosing, proposing a fix, or writing a plan.

**Step 1: Dump every belief you currently hold about the problem.**

Don't edit. Don't organize. Just write out every sentence that captures what you "know" or think you know: the symptoms, the cause, the history, the system behavior, the affected scope, the likely fix. Five to fifteen items for most problems. More is fine.

**Step 2: Tag each item [fact], [inference], or [guess].**

Go line by line. Apply the interrogation question: "Did I see this, or did I conclude it?" Be strict. If you conclude it from facts you saw yourself, it's an inference. If you conclude it from something you heard in a meeting, it's an inference with weak provenance (possibly a guess). If you can't trace it at all, it's a guess.

**Step 3: Look at the shape of your list.**

How many facts do you have? If the list is mostly inferences and guesses, you are early in your understanding — be proportionally humble about your confidence. If you have strong facts and your inferences are tightly derived from them, you're in reasonable shape, but still check the next step.

**Step 4: Find the load-bearing inference.**

Ask: if this inference is wrong, what falls apart? Which inference, if it turned out to be false, would most invalidate your diagnosis, your plan, or your proposed fix? This is your most important belief to examine. There is usually one or two that matter far more than the others.

**Step 5: Write a one-sentence verification plan for the load-bearing inference.**

Not a paragraph. One sentence. "To check whether the timeout is actually in the DB layer, I'll add timing instrumentation around the connection call and watch one failing request." It doesn't have to be cheap, but make it concrete. You're producing a verifiable claim — which is exactly what Rung 9 (falsifiable hypotheses) develops into a full experimental discipline.

**Step 6: Check for promoted inferences.**

Read through the list again. Are any items stated in a way that suggests they're facts when they're actually inferences? Rewrite them with their hedge: "I believe," "the evidence suggests," "appears to be." This is not epistemic cowardice — it's precision. When you share your analysis with a colleague, the hedges tell them which parts need eyes and which parts they can depend on.

---

## Produce the artifact

Copy and fill in this template for the problem you're currently working on. The discipline of filling it in is the exercise.

```
BELIEF INVENTORY — [Problem name or description]
Date: [today]
Author: [you]

--- FACTS (directly observed, primary source) ---
[fact] <belief>  |  Source: <where you got this>
[fact] <belief>  |  Source: <where you got this>
...

--- INFERENCES (concluded from facts + reasoning) ---
[inference] <belief>  |  Rests on: <the facts or assumptions this follows from>
[inference] <belief>  |  Rests on: <the facts or assumptions this follows from>
...

--- GUESSES (pattern match, intuition, no clear derivation) ---
[guess] <belief>  |  From: <experience / analogy / vague feeling>
[guess] <belief>  |  From: <experience / analogy / vague feeling>
...

--- LOAD-BEARING INFERENCE ---
The inference most of my analysis rests on:
  [inference] <restate it>

If this inference is wrong, it would change:
  <what breaks, what you'd diagnose differently, what you'd recommend differently>

Verification plan (one sentence):
  To check this, I will: <concrete action that would confirm or refute it>

--- PROMOTED INFERENCES TO WATCH ---
Items I was treating as facts before this exercise:
  <list — these are the quiet promotions you caught>
```

You don't have to produce this document publicly. Running it privately in a scratch buffer before a hard conversation, an incident post-mortem, or a design review is still valuable. The act of labeling forces honesty.

---

## Pitfalls

**Pitfall 1: Tagging optimistically** — calling a guess a fact because you're confident in it.

The tell: you tag something [fact] and then, when asked for the source, you say "I mean, it's obviously..." or "everyone knows that..." or "we've always seen it that way." Confidence is not provenance.

Fix: When you tag something [fact], require yourself to write a source. If you can't name one — a log entry, a number from a dashboard, a document you read this week — it doesn't qualify. Downgrade it.

---

**Pitfall 2: Never re-tagging as the situation changes.**

The tell: you complete the belief inventory at the start of an investigation and never touch it again, even after running experiments, finding new evidence, or having the team push back on your inferences.

Fix: A belief inventory is a living document during active investigation. When you get new information, go back and re-tag. An inference that you confirmed becomes a fact. A guess that got refuted should be struck. The tagging is not a one-time ritual; it's a discipline you apply as understanding evolves.

---

**Pitfall 3: Trusting a relayed fact without checking its provenance.**

The tell: a teammate says "the database is definitely the bottleneck — I saw it in the metrics." You tag this [fact] in your inventory. You didn't see the metrics. You heard a report of them. That is not the same.

Fix: A fact you received secondhand is at most a strong inference — one that you could verify if you went to the same source your teammate cited. If the belief is load-bearing, go check the source yourself. "Jake said the metrics showed X" is an inference about what Jake saw and an inference about whether he interpreted it correctly. The fact lives in the metrics dashboard, not in Jake's memory.

---

**Pitfall 4: The team's shared inference that nobody re-checks.**

The tell: the belief has been in the codebase comments, the runbook, and the incident post-mortems for so long that nobody has any memory of how it was originally established. It's just *known*. It has institutional weight without institutional evidence.

Fix: When a belief is very old and very load-bearing, ask: "What would we do if this turned out to be false?" If the answer is "we'd have to rethink a lot," that's exactly the belief worth spending an hour verifying against current reality. Systems change. A belief that was true eighteen months ago may have stopped being true when you migrated to the new message broker. Old inferences are not more solid because they're old — they're more dangerous, because they've had more time to be promoted to facts.

---

**Pitfall 5: Over-verifying trivial facts while the load-bearing inference stays unchecked.**

The tell: you spend the first two hours of an investigation confirming things you already know with high confidence, because confirming feels productive. The scary load-bearing inference — the one where if you're wrong you've wasted a week — stays unexamined.

Fix: Step 4 of the workflow exists for this reason. Before you start confirming anything, ask which inference is the one you'd most regret being wrong about. Start there. The trivial verifications can wait, or be delegated, or often turn out to be unnecessary once the load-bearing belief is resolved.

---

**Pitfall 6: Collapsing inference and guess into one bin.**

The tell: you have a rough mental model of "things I'm pretty sure about" vs. "things I'm not sure about," but within "pretty sure" you don't distinguish between things you derived from evidence and things you're just pattern-matching on experience.

Fix: Even if you merge inference and guess in communication (both need hedges), keep them separate in your own thinking. An inference you can trace to a derivation is falsifiable in a specific way — if the underlying facts change, the inference updates. A guess that came from intuition is harder to falsify because its source is diffuse. The distinction tells you how to attack it: an inference can be checked by revisiting its premises; a guess often needs a direct measurement.

---

## Terms used

**Fact** — A belief with a traceable, primary source: something directly observed, measured, or recorded that another person could independently verify by checking the same source.

**Inference** — A belief derived from one or more facts by applying reasoning or domain knowledge. Reasonable and often correct, but dependent on the soundness of its premises and the validity of the reasoning step.

**Guess** — A belief held without a clear derivation from observed evidence; typically based on pattern recognition, intuition, or prior experience. Not inherently wrong, but not reliably right either.

**Quiet promotion (of an inference to a fact)** — The gradual process by which a hedged, uncertain statement loses its hedges through repetition in conversation, documentation, and shared memory, until the team treats it as an established observation.

**Provenance (of a belief)** — The traceable origin of a claim: where it came from, how it was established, and whether a different person could go check the same source.

**Load-bearing belief** — The belief in a chain of reasoning that the most other beliefs depend on. If the load-bearing belief is wrong, the most of the analysis built on top of it collapses.

**Checkable claim** — A belief stated in a form that makes it possible to confirm or refute, typically by specifying what evidence would distinguish true from false. Close cousin to a falsifiable hypothesis (Rung 9).

**Assumption** — A belief taken for granted without explicit examination; often an imported constraint or background condition that has not been stated or questioned.

**Reasoning trace** — An explicit account of the steps by which you moved from observations to conclusions, making each hop visible so it can be examined.

**Confirmation bias** — The tendency to seek out and weight evidence that supports a belief you already hold, while discounting or missing evidence that would challenge it. A belief-inventory helps surface this by forcing you to state the belief before you go looking.

**Disconfirming evidence** — Evidence that, if found, would reduce confidence in a belief rather than increase it. Actively looking for this is harder than it sounds; the three-bin framework creates space for it by making the inference explicit and therefore vulnerable.

---

## Going deeper

**Read:** Any good account of scientific reasoning will cover the fact/inference distinction — it is the core discipline of empirical inquiry. Karl Popper's concept of falsifiability (covered in Rung 9) is the formal development of what we've been building here: making inferences into claims that can be tested and disproven.

**Practice:** Take the last incident post-mortem or the last design discussion you were part of. Reconstruct the belief inventory from memory. How many of the "root cause" statements were facts? How many were inferences? How many were guesses that got promoted? This retrospective application is uncomfortable but calibrating.

**Bridge to Rung 5 — Decompose: Break the Problem into Solvable Parts:**

After you've completed a belief inventory, something useful happens automatically: the [fact] rows and the [inference] rows start to reveal the problem's natural structure. The facts you have define the territory you can see clearly. The inferences define the joints — the places where your understanding is held together by reasoning rather than observation. The guesses often mark whole regions you haven't entered yet.

When you move to Rung 5 (Decompose), you'll carve a too-big problem into its real joints. A clean fact/inference split is one of the best inputs to that process. The sub-problems where you have mostly facts are the ones you can reason about with confidence. The sub-problems where you have mostly inferences are the ones with the most risk — and the ones that should be attacked first. The places where everything is guesses are the parts you need to explore before you decompose at all.

In other words: sorting your beliefs is not just an epistemic habit. It's a roadmap. The inference under the most weight is not just something to verify — it's the most important part of the problem to isolate. That insight is the entry point to Rung 5.
