# L07 — Generate Multiple Options, Including "Do Nothing"

> **A decision is only as good as the option set it chose from**: if you evaluate the first solution in isolation, you are not making a decision — you are ratifying a reflex.

**Tier:** Advanced  ·  **Lesson handle:** Three-plus genuinely different options for a problem (one being do-nothing or solve-smaller), each with its strongest one-line case and its main trade-off, stated in the option's own best terms.

---

## Intuition

Imagine you are house-hunting and you tour exactly one house. You walk through it carefully. You notice the low ceilings, the awkward kitchen layout, the commute. You weigh these against the nice yard and the price. You deliberate. Then you ask yourself: is this house good?

The question sounds reasonable, but it is subtly broken. "Is this good?" is an absolute question. You can only answer it honestly by comparing the house to something — the market, your alternatives, what you could get for the same money a street over. Without that comparison, your brain will manufacture a baseline from thin air. If you have been looking for three months and are exhausted, the baseline slides down and anything livable starts to look great. If you toured a spectacular place the week before, the baseline slides up and the same house looks cramped.

The deeper problem: you will convince yourself you evaluated carefully, because you did walk through every room, because you did weigh the trade-offs. But you only weighed the house against your imagination of what houses could be, not against actual alternatives. The deliberation was real. The anchor it pivoted on was not.

Now imagine you tour three houses before deciding. Something changes. The low ceilings in house one stop being an abstract flaw and become a concrete comparison point — house two has the same price and twelve-foot ceilings. House three is smaller but ten minutes closer to work. Now "is this good?" transforms into "is this better than these specific alternatives given these specific priorities?" That question is answerable. It is also honest. You might still choose house one, but you will know *why*, which means you will be right more often and learn faster when you are wrong.

This is the core intuition behind option generation. It is not about generating more work. It is about converting a subjective yes/no into a real comparison, which is the only kind of comparison where reasoning can actually help you.

---

## What's Actually Happening

### The first idea's undeserved advantage

The first solution that enters your head arrives with a built-in tailwind. It is concrete when everything else is still abstract. It has been shaped into sentences, which makes it feel more real and more considered than alternatives that are still shapeless. Most importantly, from the moment it appears, your brain begins building the case for it — remembering supporting evidence, predicting that it will work, feeling momentum toward execution.

This is not laziness or intellectual dishonesty. It is how minds work. The first-idea bias shows up across expert populations. Experienced engineers, experienced doctors, experienced detectives all show it. The first hypothesis takes root; subsequent evidence is evaluated through it. If the first idea is bad, you spend a lot of energy rationalizing it rather than discarding it.

What makes this dangerous in engineering is that the first idea is often good enough, which means you rarely get clean feedback that you stopped too early. You ship something that works. You never see the simpler version you could have shipped, or the more maintainable version that would have saved you three months of pain two years later. The cost of stopping at one option is mostly invisible, which is why the discipline to force more options has to come from deliberate practice rather than from natural feedback.

### Genuinely different versus strawman options

Once you commit to generating multiple options, the next trap is generating the wrong kind. A **strawman option** is an alternative that looks like a choice but is not really one — it is a foil designed to make the favored option look better by comparison.

The pattern is familiar: "We could rewrite the whole thing from scratch (obviously crazy), or we could use a third-party service (but we'd lose all control), or we could do what I've been planning, which is to add a caching layer." The rewrite and the third-party options were never seriously considered. They were selected because they would lose. The deliberation is rigged.

A **genuinely different option** is one that a reasonable, intelligent person who knew the context might actually pick. It offers a different primary benefit, hits a different set of trade-offs, and carries real costs alongside its advantages. If you cannot articulate a sincere one-line case for an option — if you cannot say "someone would pick this because..." without rolling your eyes — then it is probably a strawman.

The practical test: show your options to a colleague and ask which they would pick. If every reasonable person immediately picks option A and dismisses B and C as obviously bad, your options are not real alternatives.

### The do-nothing baseline

Every option set should include "do nothing," or its close relative, "solve a smaller version." This is not defeatism. It is accuracy.

Do nothing means: we leave the current situation in place. We do not ship anything. The existing behavior continues. The costs of the current situation continue to accrue. This is a real option with real costs and real benefits — the main benefit being that you spend no engineering time, introduce no new bugs, take on no new operational complexity, and keep all your options open.

Solve-a-smaller-version means: instead of solving the full problem, you address the highest-value slice of it at much lower cost. If the full feature takes three months, maybe the core two weeks of it addresses eighty percent of the value.

Both of these options are legitimate, and both are frequently the right answer. The elaborate solution built when the honest answer was "not yet" is one of the most common and most expensive mistakes in engineering. The requirements were not clear enough. The user base was not large enough to know what they actually needed. The system was not stable enough to build on top of. Or simply: there were five higher-priority problems and the team did not have bandwidth.

Including do-nothing in your option set forces you to actually justify your proposed intervention. If do-nothing is genuinely worse than your proposal, you will be able to say why. If you find yourself unable to articulate why do-nothing is worse, that is important information.

### Steelmanning the options you are not going to pick

A steelman is the strongest possible version of an argument — the best case for an option, stated in the option's own terms, without undermining it. It is the opposite of a strawman.

Steelmanning is uncomfortable because it means temporarily inhabiting the perspective that contradicts your inclination. If you are leaning toward option A, you have to spend genuine effort finding the most compelling argument for options B and C. Done honestly, this sometimes changes your mind. Done consistently, it almost always improves your final decision even when it does not change it, because you have surfaced the actual risks of your preferred option and thought about how to mitigate them.

The practical form is a one-line best case for each option, stated as if you believed it: "This approach is worth considering because it gives us deployment isolation, which means we can roll it out gradually and observe behavior before full exposure." Not "this might work if you don't care about cost." The former is a steelman. The latter is a strawman with polite phrasing.

One useful self-test: could the engineer who would naturally favor this option read your description of it and feel fairly represented? If your characterization of an option's strengths makes its advocates wince, you have not steelmanned it.

### Trade-offs as spectrums, not winners

When you lay options side by side, the temptation is to declare a winner on each dimension: option A wins on performance, option B wins on simplicity. But real engineering decisions are rarely clean-cut in this way. Trade-offs come in spectrums.

Consider the axis of "faster to ship" versus "more maintainable." Option A ships in two weeks but will generate ongoing maintenance overhead because it reaches into internal state that should not be touched. Option B takes five weeks but does it cleanly and will be easy to extend. Which is better? You cannot answer that in the abstract — it depends on how long you expect this code to live, what the team's current workload looks like, whether the fast path has a realistic maintenance plan or whether "we'll clean it up later" is wishful thinking.

Framing trade-offs as spectrums does two things. First, it keeps the comparison honest — you are not pretending that one option dominates across all dimensions, which is almost never true for genuinely different approaches. Second, it forces you to identify *what actually matters* for this decision. The spectrum labels (fast-to-ship vs. maintainable, flexible vs. coupled, robust vs. complex) tell you which values are in tension. Making those tensions explicit is most of the work of deciding.

### Decision quality is capped by option-set quality

This is the governing principle. You cannot make a good decision from a bad option set. The best decision-making process — the most careful weighing of trade-offs, the most honest assessment of probabilities, the most disciplined consideration of second-order effects — cannot rescue a comparison that only includes one serious option and two strawmen.

This lesson is about generating the option set. Rung 8 (tracing second- and third-order effects) is about deepening your evaluation of each option once you have a real set to evaluate. The two skills are sequential: you cannot rigorously trace downstream consequences of options you never generated.

This also means that the leverage is at generation time. Once you have three genuinely different options, honest evaluation is relatively tractable. The hard work is forcing yourself to generate alternatives when you already have momentum toward a solution, when the deadline is close, when the first idea feels really good. That is exactly when the discipline to pause and ask "what else could we do?" pays the highest dividends.

---

## The Workflow (copy this)

1. **State the problem cleanly first.** Before generating options, make sure you have done the work of rungs 1–6: you know what problem you are actually solving, you have surfaced your assumptions, you have decomposed it, and you have examined it from first principles. Option generation on a muddled problem statement just gives you a muddled option set.

2. **Generate three or more approaches without evaluating them.** Write them down without editorializing. Do not add "but this probably won't work" or "this is expensive" while you are in generation mode. Keep your inner critic quiet until you have a real list. Push yourself past the first two ideas — the third and fourth ideas are often where the genuine alternatives live.

3. **Force-add do-nothing (or solve-a-smaller-version).** Add it explicitly as a named option, even if it feels obvious. This is non-negotiable. If it is obviously worse than the alternatives, that will become clear during steelmanning and you can note why. If it is not obviously worse, you have learned something important.

4. **Check for strawmen.** Read your option list and ask: could a reasonable, informed person sincerely advocate for each of these? If any option feels like it was included to lose, replace it with something a real advocate might prefer.

5. **Steelman each option.** For each option, write the strongest one-line case for it: "This is worth considering because..." Make sure it reflects the option's own best argument, not a minimally charitable summary.

6. **Name the primary trade-off for each option.** What does it cost you that the alternatives do not? What does it give you that the alternatives do not? State these in terms of real dimensions (time to ship, operational complexity, coupling, flexibility, cost, risk) rather than vague quality labels.

7. **Lay them side by side.** Put the options in a table or a structured list where you can see all three simultaneously. The comparison should be visible on one screen, not spread across paragraphs of narrative.

8. **Choose, or flag what information would resolve the choice.** If you can choose now, choose and state why. If you genuinely cannot choose without more information, name the specific thing you need to know and how you would find it. Do not leave the option set open-ended as a way of avoiding the decision.

---

## Produce the Artifact

The handle for this lesson is an option-set table. Here is the template:

```
## Option Set: [Problem Statement in One Line]

| # | Option | Best Case (steelman) | Primary Cost | Key Trade-off |
|---|--------|----------------------|--------------|---------------|
| 1 | [Name] | [Strongest one-line argument for it] | [What you give up] | [Dimension A vs Dimension B] |
| 2 | [Name] | [Strongest one-line argument for it] | [What you give up] | [Dimension A vs Dimension B] |
| 3 | Do nothing / Solve smaller | [Why leaving it alone (or doing less) might be right] | [Cost of inaction] | [Now vs later / scope vs value] |

**Leaning toward:** [Option N]
**Because:** [One or two sentences: which trade-off tips the decision, and why that trade-off matters here]
**Would reconsider if:** [The specific piece of information or change in context that would flip the choice]
```

An example filled in for a concrete engineering decision:

```
## Option Set: Users are complaining that search is slow on large datasets

| # | Option | Best Case (steelman) | Primary Cost | Key Trade-off |
|---|--------|----------------------|--------------|---------------|
| 1 | Add a database index on the search column | Ships in a day, fixes the most common query pattern with near-zero risk | Won't help for full-text or multi-column queries that appear in the roadmap | Fast to ship vs. solves only a slice |
| 2 | Introduce a dedicated search service (e.g., Elasticsearch) | Solves the full search problem including fuzzy matching and filters; scales independently | Weeks of infra work, new operational surface, new failure mode | Robust vs. operationally complex |
| 3 | Do nothing for now | Search slowness is reported by a small cohort; team bandwidth is committed to the payment rewrite for six weeks | User frustration compounds; perception of quality degrades | Opportunity cost now vs. larger cost of distraction |

**Leaning toward:** Option 1
**Because:** The reported complaints are about simple queries, not fuzzy search. The index will fix the complaint path without taking on new operational complexity. The payment rewrite is the top priority.
**Would reconsider if:** Feedback expands to cover fuzzy/filter queries, or if the payment rewrite timeline slips and engineering time opens up.
```

Notice what the table does not do: it does not score options numerically, it does not pretend to be exhaustive, and it does not pretend the decision is obvious. It gives someone reading it — including your future self — a clear picture of what was considered, what was weighed, and where the actual fork in the road was.

---

## Pitfalls

**Pitfall 1: Evaluating the first idea alone**
The tell: you spend a paragraph analyzing why the first solution will work, then note "we could also consider X, but that seems harder." The alternatives appear as an afterthought to a decision already made.
Fix: generate your option list before you evaluate any of them. Separate the two phases. If you already have a favorite, write it down last to counteract the first-mover advantage.

**Pitfall 2: Strawmanning the alternatives**
The tell: the options you did not pick are described in terms of their weaknesses ("this would be expensive and take months, and we'd lose flexibility"), while the favored option is described in terms of its strengths. The comparison is asymmetric.
Fix: apply the same steelmanning effort to every option. For the options you are not picking, write the best case first, then the cost. Anyone reading it should feel the options were treated fairly.

**Pitfall 3: Forgetting do-nothing**
The tell: all three of your options involve building something. The framing is "which of these should we build?" rather than "should we build at all?"
Fix: make do-nothing or solve-a-smaller-version a mandatory slot in every option set. Even if it is obviously wrong for this decision, including it forces you to articulate why — which is a useful sanity check on the complexity you are about to take on.

**Pitfall 4: Falling in love with the first option and rationalizing**
The tell: you can generate the options, but when you steelman the alternatives, you find yourself writing weak cases and then immediately rebutting them. The options section feels like a formality, not a real comparison.
Fix: notice when your steelman of an alternative sounds like an argument you are reluctant to make. That reluctance is a signal. Sit with the strongest version of the alternative for longer. Ask yourself: what kind of team, at what stage, with what priorities, would pick this? If you can answer that honestly, you are steelmanning. If you cannot, you are rationalizing.

**Pitfall 5: Generating trivial variants of the same idea**
The tell: your three options are "add the caching layer in service A," "add the caching layer in service B," and "add two caching layers." They differ in details but share the same fundamental approach. They are not a real option set.
Fix: look at the fundamental mechanism each option uses. If they all rely on the same core mechanism (caching, in this example), you have one option with parameter variations. A real option set has options that differ in mechanism: cache vs. pre-compute vs. denormalize vs. do-nothing. Push yourself to find the option that solves the problem a completely different way.

**Pitfall 6: Over-generating until you can't decide**
The tell: you have seven options, each with nuanced trade-offs, and the decision feels more confusing than when you started. You keep generating alternatives to avoid picking.
Fix: three to four options is almost always enough. The goal is not to be exhaustive — it is to ensure you did not stop at one. If you have more than four options, collapse the ones that differ only in implementation details. If you genuinely have five distinct mechanisms, that is fine, but be honest about whether the last two are real alternatives or a form of analysis paralysis.

---

## Terms Used

- **Option set**: The full collection of distinct approaches under consideration for a decision. Decision quality is bounded by option-set quality.

- **Do-nothing baseline**: The option of leaving the current situation as-is. A legitimate choice with its own costs (inaction, continued accrual of existing problems) and benefits (no new complexity, no engineering time spent, options remain open).

- **Solve-a-smaller-version**: A variant of do-nothing where instead of the full solution, you address only the highest-value slice of the problem at lower cost and risk.

- **Strawman option**: An alternative included in an option set that was never seriously intended to win — selected to make the favored option look better by comparison. Recognized by the fact that no reasonable advocate would actually prefer it.

- **Steelman**: The strongest possible version of an argument for an option, stated in the option's own best terms. The opposite of a strawman. A steelman makes the option's advocates feel fairly represented.

- **Trade-off**: The real costs and benefits that distinguish one option from another. Best expressed as a tension between two named dimensions (faster-to-ship vs. more maintainable) rather than as a winner-takes-all comparison.

- **First-order effect**: The direct, intended result of an action — what you are trying to achieve.

- **Anchoring**: The cognitive bias where the first piece of information encountered (the first option, the first price, the first estimate) has disproportionate influence on subsequent judgments, even when it should not.

- **Analysis paralysis**: The state of being unable to decide because you continue generating alternatives or refining options past the point where more information would change the outcome.

- **Engineering judgment**: The capacity to make a sound decision with incomplete information, under time pressure, at the right level of analysis — knowing when the option set is good enough to choose from.

- **Reasoning trace**: An explicit record of how a conclusion was reached — which options were considered, what was weighed, and what made the chosen option preferable. Makes reasoning auditable and correctable.

- **First-principles reasoning**: Solving a problem by identifying what is fundamentally true about the domain, stripping away inherited conventions, and rebuilding from the ground up. Useful for generating options that are genuinely different in mechanism, not just in parameters.

- **Constraint**: A condition the solution must satisfy. Hard constraints eliminate options outright; soft constraints preference among options that pass the hard filter.

- **Load-bearing belief**: An assumption so central to your reasoning that if it were wrong, your conclusion would collapse. In option generation, the belief that one option will work often rests on a load-bearing belief that deserves scrutiny.

- **Risk-first ordering**: The practice of examining the riskiest, most uncertain part of a decision first, rather than the easiest or most appealing part. Applied to option generation: before committing to an option, probe its most dangerous assumption.

---

## Going Deeper

**Read:** Before you choose among your options, each option's consequences extend beyond its immediate effect. The caching layer you add to fix search latency might also shift the bottleneck to cache invalidation, change the behavior of downstream consumers who depended on slightly stale data, and create an operational dependency that affects how the team handles deployments. None of these are the intended effect. All of them are real.

**Practice:** Take the last technical decision you made — any decision where you built or changed something. Write the option set retrospectively. What did you actually consider? Was do-nothing on the list? Were your alternatives real alternatives, or did they exist to lose? How different does the decision look when you see the options side by side?

**Bridge to Rung 8:** Generating options is not the end of the analysis — it is the beginning of the harder question. Once you have a real set of options, each with its steelman and its primary trade-off, you need to ask: what happens *after* each option's first-order effect? Rung 8 is about tracing second- and third-order effects — asking "and then what?" past the intended outcome until you reach the downstream ripples. The option that looks cleanest in isolation sometimes creates a worse problem two or three steps downstream. The option you discarded because it seemed complex might eliminate a class of downstream failure that the simpler option leaves in place. The discipline of option generation sets the table. The discipline of second-order thinking decides whether you have been sitting at the right table all along.
