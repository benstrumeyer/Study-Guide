# Reasoning, Chain-of-Thought, and the Folklore Line
> Step-by-step reasoning buys accuracy on hard tasks at a token/latency cost; separate techniques that move the needle from cargo-cult rituals by testing, not believing.

**Tier:** 4/10 - Novice | **Lesson handle:** `reasoning-and-chain-of-thought`

## Intuition

Ask someone to multiply 47 by 68 in their head and blurt the answer instantly, and they'll probably get it wrong. Ask them to work it out on paper — 47 x 68 = 47 x 70 - 47 x 2 = 3290 - 94 = 3196 — and they'll probably get it right. Nothing changed about their underlying arithmetic skill. What changed is that they externalized intermediate steps instead of trying to leap straight from question to answer.

Language models have a version of the same constraint, for a different reason. A model generates its answer one token at a time, left to right, and each token it commits to becomes part of the context for the next one. If you ask a hard multi-step question and demand the final answer immediately, the model has to compress all of the reasoning into the hidden computation behind a single token boundary — there's no scratch space. If instead you let it produce the intermediate steps as text before the final answer, those steps become visible tokens that the model then conditions on when producing the next ones. The model, in effect, gets to think out loud, and its own prior sentence becomes usable working memory for the next one.

That's the real mechanism behind chain-of-thought (CoT) prompting: not that the model becomes smarter, but that it gets more forward passes and more externalized intermediate state to work with before committing to an answer. This buys real accuracy gains on tasks that decompose into steps — arithmetic, multi-hop lookup, logic puzzles, code with several conditions to track. It also costs more output tokens, more latency, and (on models billed per token) more money.

The discipline problem is that "make it think step by step" became a magic incantation somewhere along the way, sprinkled onto every prompt regardless of whether the task has steps to walk through. This lesson draws the line between reasoning techniques that measurably move outcomes and the ritual phrases that survive by folklore, superstition, and the fact that nobody bothered to test the counterfactual.

## What's actually happening

Three distinct things get lumped under "chain-of-thought" and they behave differently.

**1. Prompted CoT ("let's think step by step" / worked examples).** You ask the model, via instruction or via few-shot examples that show reasoning steps, to produce intermediate reasoning in its output before the final answer. This is the classic technique: it's cheap to add, works with any model that can follow instructions, and the mechanism is exactly the externalized-scratch-space effect described above. It helps most on tasks with genuine multi-step structure — the answer is a function of several sub-results the model has to compute and combine. It helps little to not at all on tasks that are single-hop lookups, classification calls, or matters of style, because there's no chain to walk.

**2. Built-in / extended reasoning.** Some models (across vendors, under various names — "thinking," "reasoning," "extended thinking") have a mode where the model generates a reasoning process as part of its own generation before producing the user-facing answer, sometimes with that process shown, sometimes hidden or summarized. This is architecturally different from prompted CoT — it's a capability the model or API exposes, not a prompting trick — but it rests on the same underlying idea: more intermediate tokens, conditioned on by later tokens, before the final answer is fixed. When a model has this mode, layering your own "think step by step" instruction on top is often redundant, occasionally counterproductive (fighting the model's own reasoning format), and always worth testing rather than assuming.

**3. Self-consistency and multi-sample voting.** Instead of one chain of reasoning, you sample several independent reasoning paths (higher temperature, multiple calls) and take the majority answer, or otherwise aggregate. This trades raw compute (multiple calls) for a form of ensembling that catches cases where a single reasoning path derails. It's a legitimate technique for high-stakes, high-variance tasks, but it multiplies cost linearly with the number of samples — worth it only when the accuracy gain is worth the multiple.

All three share a cost profile: more tokens generated means more latency and more spend. None of them help on tasks where the bottleneck is missing information (the model doesn't know a fact, no amount of reasoning invents it) or missing capability (the model fundamentally can't do the sub-task, e.g., precise multi-digit long division without external tools). Reasoning amplifies a capability the model already has; it doesn't manufacture one it doesn't.

The folklore line runs through a pile of prompt rituals that get bundled with CoT in the collective imagination but that don't hold up when isolated and tested:

- **Threats and bribes** ("I'll tip you $200," "my career depends on this"). These occasionally correlate with output changes in specific models on specific tasks, but they aren't a reliable lever, they don't transfer across models or model versions, and they read as noise more often than signal. Treat any claim about them as an untested folk belief until you've run your own eval.
- **Uniform "step by step" prepended to every prompt regardless of task shape.** Helps on genuinely stepwise tasks, does nothing (or adds latency for nothing) on lookups and classifications, and can actively hurt on tasks where the desired output is terse and step-by-step exposition pushes the model toward padding its answer with irrelevant exposition.
- **Vague reasoning requests ("think carefully," "be thorough") with no structure.** Compare this with a request that names the actual sub-steps the task requires ("first extract the relevant dates, then compute the interval, then classify"). The second is doing real work — it's closer to a worked example than a mood-setting phrase. The first is asking the model to somehow know what "carefully" cashes out to for this specific task.
- **Reasoning that isn't checked against a task where it should show a decision boundary.** If you add "explain your reasoning" purely for interpretability and never look at whether the reasoning was correct or whether it changed the final answer, you've paid the token cost without collecting the benefit — you have a transcript, not a lever.

The honest framing: chain-of-thought is a real technique with a real mechanism, but "add reasoning" is not a fact about all prompts — it's a hypothesis about a specific prompt on a specific task, and hypotheses get tested.

```mermaid
flowchart TD
    A["New prompt: does the task<br/>require multiple dependent<br/>sub-steps to reach an answer?"] -->|No: single lookup,<br/>classification, style task| B["Skip CoT.<br/>Ask directly for the answer."]
    A -->|Yes: arithmetic, multi-hop,<br/>logic, multi-condition code| C["Add CoT: instruction or<br/>few-shot worked examples"]
    C --> D{"Model has built-in<br/>extended reasoning?"}
    D -->|Yes| E["Let the model's own reasoning<br/>mode run; avoid redundant<br/>'think step by step' on top"]
    D -->|No| F["Prompted CoT is your<br/>reasoning mechanism"]
    E --> G["A/B against no-CoT baseline<br/>on a held-out eval set"]
    F --> G
    B --> G
    G -->|CoT wins by a margin worth<br/>the token/latency cost| H["Keep it, document why"]
    G -->|No measurable win, or<br/>not worth the cost| I["Drop it — folklore, not lever"]
```
**Whether to add reasoning is a decision gated on task shape, then settled by measurement, not by default habit.**

> **Common misconception:** "Chain-of-thought always improves quality, so I should add 'think step by step' to every prompt." In reality CoT trades tokens and latency for accuracy on tasks that have real intermediate structure. On tasks without that structure it adds cost with no accuracy return, and on tasks demanding terse output it can actively degrade the result by encouraging rambling. The technique is conditional on task shape, not universal.

## The workflow (copy this)

1. **Classify the task before touching the prompt.** Does producing the correct answer plausibly require the model to compute or track more than one intermediate quantity or fact before combining them? If yes, it's a CoT candidate. If the answer is a direct lookup, a single classification, or a style transform, it probably isn't.
2. **Check whether the model already reasons by default.** If you're on a model with a built-in extended-reasoning mode, test with that mode as-is before layering prompted CoT on top. Test both ways if you're unsure — don't assume redundancy is harmless, and don't assume it's harmful either.
3. **Write the reasoning instruction to match the actual sub-steps, not a vague mood.** Weak: "think step by step." Stronger: name the steps the task actually decomposes into ("identify the relevant clause, compute the date delta, then classify as late/on-time"). This also doubles as documentation of your own task analysis.
4. **Decide whether you need the reasoning trace as output, or only as a means to a better final answer.** If a caller downstream only wants the final answer, use your output-format contract (see Lesson 2) to keep the reasoning in a separate field or strip it, so callers don't have to parse prose to find the answer.
5. **Build a small eval set for this specific prompt** — a handful of representative and edge-case inputs with known-correct answers. (This is the seed of what Lesson 8 turns into a full regression gate; here you just need enough to make one A/B decision.)
6. **Run the same prompt two ways: without CoT and with CoT.** Compare accuracy on your eval set, and note the token/latency delta between the two.
7. **Keep CoT only if the accuracy gain is worth the cost it measurably added.** If self-consistency (multi-sample voting) is being considered, test it as a third arm, since it multiplies cost again.
8. **Write down why you kept or dropped it.** A one-line comment or changelog entry ("CoT: +18pp accuracy on date-math cases, worth 3x tokens") turns a folklore decision into an inspectable one — future you, or a teammate, can revisit it when the model changes.

## Produce the artifact

Take one prompt from your own work (or the running example from Lesson 2/3) that involves at least one multi-step computation — for instance, a prompt that extracts a set of line items from a receipt and computes whether the total is internally consistent.

Write two versions:

**Version A — no reasoning requested:**
```
Given this receipt, output only the final answer: does the sum of line items equal the stated total? Answer "true" or "false".

Receipt:
{receipt_text}
```

**Version B — reasoning requested, structured:**
```
Given this receipt, verify the total.

Steps:
1. List each line item and its amount.
2. Sum the amounts.
3. Compare the sum to the stated total.
4. State whether they match.

Receipt:
{receipt_text}

Respond with your steps, then end with a final line: "ANSWER: true" or "ANSWER: false".
```

Build a tiny eval set: 5-8 receipts, including at least one with a deliberately wrong total, one with a tricky discount line, and one with a currency-formatting quirk (comma vs. period). Run both prompt versions against every case, score exact-match on the final true/false answer, and record token counts for each version. Write a short verdict: did reasoning change the accuracy, and was the extra cost worth it for this task? That verdict — with the numbers behind it — is the artifact. It's a miniature of the regression harness Lesson 8 formalizes.

## Pitfalls

- **Applying CoT uniformly across a prompt library instead of per-task.** A style-rewrite prompt and a multi-step math prompt do not need the same reasoning treatment; a blanket house rule of "always think step by step" is itself folklore.
- **Confusing a visible reasoning trace with a correct one.** The model can produce fluent, confident-sounding steps that reach the wrong conclusion, or worse, steps that don't actually reflect why it landed on the final answer (the trace can be post-hoc rationalization rather than the true causal path). A reasoning trace existing is not evidence it helped — only the eval-set comparison is evidence.
- **Never testing the no-CoT baseline.** If you only ever tested "with CoT" and it seemed fine, you don't know whether you're paying tokens for nothing. The comparison is the whole point.
- **Letting reasoning traces leak into user-facing output** when only the final answer was wanted, because the output-format contract wasn't specified (see Lesson 2's role-task-context-format skeleton and Lesson 5's structured outputs).
- **Treating built-in extended-reasoning models identically to non-reasoning models** — re-adding prompted CoT out of habit when the model already reasons natively can waste tokens or produce redundant/conflicting structure. Test the model you're actually using.
- **Mistaking self-consistency (multi-sample voting) for a free upgrade.** It costs N times the calls for its accuracy gain; without measuring the gain, you can't tell if it's worth N times the bill.
- **Believing anecdotes over your own eval.** A blog post, a colleague's one-off observation, or a vendor's marketing copy about a reasoning trick is a hypothesis to test on your task, not a fact to inherit. Techniques that helped on someone else's task, model, and prompt may not transfer to yours.

## Terms used

- **Chain-of-thought (CoT):** Prompting the model to produce intermediate reasoning steps as text before its final answer, so those steps become context for later tokens.
- **Prompted CoT:** CoT induced via instruction or few-shot worked examples, as opposed to a model's built-in reasoning capability.
- **Extended / built-in reasoning:** A model or API capability where the model generates an internal reasoning process before its user-facing answer, independent of prompt wording.
- **Self-consistency:** Sampling multiple independent reasoning paths for the same input and aggregating (e.g., majority vote) to reduce the chance a single derailed chain determines the answer.
- **Task shape:** Whether a task decomposes into multiple dependent sub-steps (favors CoT) versus a single lookup/classification/style transform (does not).
- **Folklore technique:** A prompting habit that persists by repetition and anecdote rather than by holding up under a controlled comparison on your own task.
- **Eval set:** A small, representative set of inputs with known-correct outputs used to compare two prompt variants (full treatment in the companion llm-app-evaluation guide and in Lesson 8 of this guide).
- **Token/latency cost:** The generation-time and spend penalty of producing additional output tokens (the reasoning trace itself), which scales with trace length.

## Going deeper

- Vendor prompting guides (Anthropic, OpenAI, and others each publish their own) consistently frame step-by-step reasoning as conditional on task type rather than a universal setting — read your specific vendor's current guide for how their models expose or expect reasoning, since this is exactly the kind of detail that changes across model generations.
- The companion guide **llm-app-evaluation** covers how to build the eval sets and scoring rubrics referenced in this lesson's workflow at production scale — this lesson only teaches the minimal version needed to make one prompt decision.
- Lesson 8 of this guide ("Testing, Regression, and A/B Evaluating Prompts") turns the ad hoc A/B comparison you just practiced into a repeatable gate that runs on every prompt change, not just once.
- Lesson 9 ("Prompt Injection, Trust Boundaries, and Robustness") is worth previewing if your reasoning traces ever get shown to end users or fed back into another model call — a visible reasoning trace is more attack surface, not less.

## Check yourself

1. What is the actual mechanism by which chain-of-thought prompting improves accuracy on multi-step tasks?
2. Give an example of a task where adding "think step by step" would likely add cost with no accuracy benefit, and explain why.
3. Why can't you tell whether CoT helped just by reading a reasoning trace that looks fluent and confident?
4. What's the difference between prompted CoT and a model's built-in extended-reasoning mode, and why does that difference matter for how you prompt?
5. Self-consistency (multi-sample voting) trades what resource for what benefit, and how would you decide if that trade is worth it for a given task?

<details><summary>Answers</summary>

1. The model generates output left to right, and each token it commits to becomes part of the context conditioning later tokens. Producing intermediate reasoning as text gives the model externalized "scratch space" — later tokens (including the final answer) can condition on earlier reasoning steps, effectively giving the model more computation and working memory than trying to jump straight from question to answer in one step.
2. A single-hop lookup or classification task, e.g., "what currency symbol appears in this string?" — there's no multi-step computation to decompose, so instructing step-by-step reasoning adds output tokens and latency without giving the model any additional structure that helps it get the answer right.
3. A reasoning trace can be fluent and confident while still being wrong, or it can be a post-hoc rationalization that doesn't reflect the actual path the model used to reach its answer. The trace existing and looking plausible is not evidence that it caused a better outcome — only comparing outcomes with and without it (an eval-set A/B) is evidence.
4. Prompted CoT is induced by your instructions or few-shot examples; built-in extended reasoning is a capability the model/API exposes independent of your prompt wording. The difference matters because layering your own "think step by step" instruction on top of a model that already reasons natively can be redundant or even conflict with its own reasoning format — you should test the model you're actually using rather than assume you need to add prompted CoT everywhere.
5. It trades compute (multiple calls/samples, scaling roughly linearly with the number of samples) for reduced variance — catching cases where a single reasoning chain derails, by taking a majority or aggregate answer across several independent chains. Whether it's worth it depends on measuring the accuracy gain from voting against the multiplied cost, the same way you'd measure any other CoT variant: A/B it on a task-specific eval set rather than assuming it's a free upgrade.

</details>

## TL;DR

- CoT works by giving the model externalized intermediate text to condition on before committing to a final answer — not by making the model "smarter."
- It helps on tasks with real multi-step structure (arithmetic, multi-hop lookup, logic, multi-condition code) and does little or nothing on single-hop lookups, classifications, or style tasks.
- Every reasoning trick costs generation tokens and latency; that cost is only worth paying if it's measured against a no-CoT baseline on a task-specific eval set.
- Built-in extended-reasoning models reason natively — test before stacking prompted "think step by step" on top of them.
- Self-consistency (multi-sample voting) trades N times the cost for reduced variance; measure the gain before assuming it's worth the multiple.
- A visible reasoning trace that looks fluent is not evidence it helped — a trace can be confident and wrong, or a rationalization rather than the true causal path.
- Threats, bribes, and vague "think carefully" phrasing are folklore until you've tested them on your own task — they don't reliably transfer across models or prompts.
- Name the actual sub-steps a task decomposes into rather than issuing a vague step-by-step mood instruction; specificity is what makes CoT a lever rather than a ritual.
- Keep the decision to use or drop CoT documented (one line is enough) so it's revisitable, not folklore baked silently into the prompt.
- This lesson's mini eval-set exercise is the seed of the full regression harness built in Lesson 8.
