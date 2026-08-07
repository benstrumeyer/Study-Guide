# Why Vibes-Testing Fails
> Eyeballing a few outputs cannot scale past non-determinism and plausible-looking failure, so every prompt change is an unprovable gamble until you measure.

**Tier:** 1/10 - Beginner — Why Vibes Fail | **Lesson handle:** `why-vibes-testing-fails`

## Intuition

You change a prompt. You run it three times in the playground. The outputs look good. You ship it.

This is "vibes-testing," and almost everyone who builds with LLMs does it at first, because it feels like the natural way to iterate — the same way you'd tweak a CSS value and eyeball the page. The problem is that an LLM is not a CSS value. It is a stochastic function over a combinatorially large input space, and "looks good" is a judgment you formed from a sample size of three, on inputs you happened to think of, read by you, the person who already knows what the "right" answer should look like.

Vibes-testing isn't wrong because you're lazy or careless. It's wrong because the thing you're testing — a non-deterministic text generator whose failures are fluent, well-formatted, and confident-sounding — is specifically the kind of system that defeats casual human inspection. A buggy sort function crashes or returns garbage; you notice immediately. A buggy prompt returns a grammatically perfect paragraph that is subtly, plausibly wrong, and you have to already know the answer to catch it. Most of the time, when you're the one testing your own prompt, you don't have that outside knowledge to catch yourself with — you see what you expect to see.

This lesson is about naming the failure precisely, so the rest of this guide's motivation is obvious: you need a way to test LLM behavior that doesn't depend on a human's spot-check intuition, because that intuition is the exact thing this class of system is built to fool.

## What's actually happening

Three independent forces combine to make vibes-testing fail, and it's worth separating them because they call for different fixes later in this guide.

**1. Non-determinism means a sample of one (or three) tells you almost nothing.**

Most LLM APIs are not deterministic even at temperature 0 — batching, hardware non-determinism, and provider-side changes mean the same input can produce different outputs on different calls. At any temperature above 0, this is by design: the model samples from a probability distribution over next tokens. That means your prompt doesn't have "an output" — it has an *output distribution*. When you run it three times and all three look fine, you have not verified the prompt works. You've drawn three samples from a distribution and, if you're unlucky (or the failure rate is anywhere below "constantly"), simply not seen the tail yet. A prompt that fails on 1 in 20 real inputs will look flawless in a three-shot manual check essentially every time you try it.

**2. Plausible-looking failure is invisible to a skim.**

LLM failure modes rarely look like failure. A model asked to summarize a contract might drop the one clause that mattered while producing four other perfectly accurate sentences. A model asked to extract a date might silently normalize "March 3rd" into the wrong ISO date. A model asked a factual question might hallucinate a citation that reads exactly like a real one. None of these trigger the pattern-recognition that catches an obviously broken UI or a stack trace. You have to already know the ground truth to catch them — and if you already know the ground truth for every case, you don't need the model. This is the core asymmetry: generation is easy to skim, verification is the actual work, and vibes-testing skips the work.

**3. You are the worst-calibrated judge of your own prompt.**

When you write a prompt and then evaluate its outputs, you're grading your own homework with full knowledge of what you intended. You unconsciously fill gaps, forgive near-misses, and test with inputs shaped like the ones you were picturing when you wrote the prompt in the first place — never the weird real-world input that breaks it. This is confirmation bias with a friendly UI. It's not a discipline failure; it's a structural property of testing-by-reading-and-liking rather than testing-by-checking-against-a-predefined-answer.

None of these three problems is fixable by "being more careful" while eyeballing outputs. They're fixable only by changing the *method* — replacing a human glance with a repeatable, adversarial-enough, sufficiently-sampled check. That method is the eval harness, which is the subject of the next lesson in this guide. This lesson's job is just to make the failure undeniable before you build the fix.

```mermaid
flowchart TD
    A["You change a prompt"] --> B["Run it a few times by hand"]
    B --> C{"Do the outputs\nlook right to you?"}
    C -->|"Yes, looks good"| D["Ship it"]
    D --> E["Non-determinism: next run,\ndifferent sample from the\noutput distribution"]
    D --> F["Plausible failure: wrong answers\nread just as fluently as right ones"]
    D --> G["Confirmation bias: you tested\ninputs shaped like the ones\nyou were already picturing"]
    E --> H["Regression ships unnoticed"]
    F --> H
    G --> H
```
**Every path out of "looks good to me" loops back to a regression you didn't catch, because the check never touched the thing that actually varies.**

> **Common misconception:** "I tested it and it worked, so the prompt is fine." Working on the inputs you tried is not the same claim as working — it's a claim about a handful of points in an enormous space of possible inputs, sampled from a process that gives different answers on different calls, judged by the one person least likely to notice a subtle miss. "It worked when I tried it" and "it works" are different statements, and vibes-testing can only ever support the first one.

## The workflow (copy this)

This lesson doesn't hand you the eval harness yet — that's Lesson 2. What it gives you is the diagnostic you run *before* you build anything, to prove to yourself (and to anyone else on the team) that vibes-testing is currently the only thing standing between your prompt and production, and that it is not enough.

1. **Pick a prompt you've already "vibes-approved."** Something you tested by hand, liked the output of, and either shipped or were about to ship.
2. **Run it 10 times on the exact same input**, not three. Diff the outputs against each other. If it's a generation task, read them side by side. If it's extraction/classification, check whether the extracted value is literally identical across runs.
3. **Count how many of the 10 outputs you would be comfortable showing to the pickiest stakeholder on your team.** Not "close enough" — comfortable, no caveats.
4. **Now do the harder version:** write down 5 inputs *unlike* the ones you tested with — an empty input, a huge input, an input in a different format, an adversarial phrasing, an input from a real user log if you have one. Run the same prompt against those. Read each output as if you were the user who submitted it, not the engineer who wrote the prompt.
5. **Tally the gap.** Write down, in one sentence each, every case where the output was wrong, incomplete, or different from another run — even if it "still sort of worked."

That tally is the artifact. It is not a pass/fail gate yet (that comes with the harness in Lesson 2) — it's evidence. The point of this exercise is to make the invisible failure rate visible exactly once, by hand, so that "we should probably write some tests for this" stops being a hypothetical and becomes something you watched happen to your own prompt.

## Produce the artifact

Do this for one real prompt in a project you're working on right now — ideally one already in production or about to be.

Write a short **Vibes-Test Postmortem** (a few paragraphs, no tooling required) that answers:

- **The prompt:** what it's supposed to do, one sentence.
- **The 10-run same-input test:** how many of the 10 outputs were you fully comfortable with? What varied between runs?
- **The 5 unlike-inputs test:** for each of the 5 inputs, one line — output was correct / output was wrong / output was wrong in a way that looked correct at a glance.
- **The one you almost missed:** pick the single worst failure and describe specifically why it looked fine on first read. This is the sentence that will motivate everyone who reads it later.
- **The honest conclusion:** one line stating whether you would still trust this prompt in production based on a skim, now that you've looked closer.

Keep the artifact. In Lesson 2, this same prompt and these same test inputs become the seed of your first real eval harness — the failures you just found by hand are the first regression tests you'll encode so they can never sneak back in silently.

## Pitfalls

- **Testing only the happy path you designed for.** You wrote the prompt with certain inputs in mind; testing with those inputs just confirms you can predict your own intentions, not that the prompt handles reality.
- **Mistaking fluency for correctness.** A confident, well-formatted, grammatically clean answer feels trustworthy. Fluency and correctness are produced by different parts of the process and are not correlated the way your gut assumes.
- **Re-running until you get a good one.** If you regenerate three times and judge the prompt by the best of the three, you've measured the ceiling of the distribution, not its typical behavior — and production traffic doesn't get to retry until it likes the answer.
- **Treating "no crash" as "no failure."** LLM failures are almost never exceptions. A wrong summary, a hallucinated fact, a mis-parsed field — none of these throw an error. The absence of an error tells you nothing.
- **Anchoring on your own reading of the output.** You know what you meant. A real user, a downstream system, or a stricter reviewer does not have that context, and will read the same output very differently.
- **Skipping this because "the model is good now."** Model capability improving does not remove non-determinism or plausible-looking failure — a more capable model still samples from a distribution and still produces fluent wrong answers, just rarer and subtler ones, which is arguably worse because they're even harder to catch by eye.

## Terms used

- **Vibes-testing** — informally judging LLM output quality by reading a handful of examples and going with your gut, without a predefined expected answer or repeatable check.
- **Non-determinism** — the property that the same input can produce different outputs across runs, from sampling temperature above 0 and/or provider-side inference variability even near temperature 0.
- **Temperature** — a generation parameter controlling how much randomness is injected into next-token sampling; higher temperature means more varied (and less predictable) output.
- **Output distribution** — the full range of possible outputs a model could produce for a given input, each with some probability; a single sample tells you one draw from that range, not the range itself.
- **Confirmation bias** — the tendency to notice and weight evidence that confirms what you already believe (here: that your prompt works) while discounting or not looking for disconfirming evidence.
- **Ground truth** — a trusted, predefined correct answer for a given input, used to check output against rather than relying on subjective judgment. Building a set of these is the subject of Lesson 3.
- **Regression** — a case that used to work correctly and silently stops working after a change, often to a prompt, model version, or surrounding code.

## Going deeper

- Try the 10-run same-input test on a prompt that uses structured output (JSON extraction, classification) rather than free text — the drift is often easier to see because you can diff field values directly instead of reading prose.
- If you have access to real production inputs or user logs for this prompt, swap 2-3 of your "5 unlike inputs" for real ones. Production input is reliably stranger than anything you'll think to invent, which is exactly why Lesson 3 builds the golden set from mined production data rather than hand-authored examples.
- Notice which of the three failure forces (non-determinism, plausible failure, confirmation bias) hit hardest for your specific prompt. Different prompt types are vulnerable to different ones — a creative-writing prompt suffers most from non-determinism, a data-extraction prompt from plausible-looking wrong values, and a "does this look right" review prompt from confirmation bias in the reviewer.

## Check yourself

1. Why does running a prompt three times and liking all three outputs fail to establish that the prompt works?
2. Give an example (real or hypothetical) of an LLM output that would be "plausible-looking" wrong rather than obviously wrong.
3. Why are you, the prompt's author, structurally a worse judge of your own prompt's output than someone unfamiliar with your intent?
4. What's the difference between "no crash occurred" and "no failure occurred" in the context of an LLM call?
5. What did the Vibes-Test Postmortem artifact in this lesson actually measure, and why is it evidence rather than a pass/fail verdict?

<details>
<summary>Answers</summary>

1. Because the model's output is a draw from a probability distribution, not a fixed value — three samples (especially three you may have subconsciously regenerated toward looking good) can miss a failure mode that shows up regularly across the full range of real traffic and inputs.
2. Any output that is fluent, well-formatted, and internally consistent but factually or logically wrong — e.g., a summary that omits the one clause that mattered, a date extractor that silently normalizes to the wrong value, or a citation that reads exactly like a real one but doesn't exist.
3. Because you already know what you intended the prompt to produce, so you unconsciously fill gaps, forgive near-misses, and test with inputs shaped like the ones you pictured while writing it — you're grading your own homework with the answer key in hand.
4. LLM failures (wrong summaries, hallucinated facts, mis-parsed fields) almost never raise exceptions — the call completes successfully and returns fluent text, so "it didn't crash" carries zero information about whether the content was correct.
5. It measured the actual failure rate and failure character of one specific prompt, made visible by hand — a tally of real gaps, not a formal gate. It's evidence that vibes-testing was insufficient for this exact prompt, and it becomes the seed test cases for the real eval harness in Lesson 2.

</details>

## TL;DR

- Vibes-testing = judging LLM output by reading a few examples and trusting your gut, with no predefined expected answer.
- It fails for three structural reasons: **non-determinism** (a few samples don't represent the output distribution), **plausible-looking failure** (wrong answers read just as fluently as right ones), and **confirmation bias** (you test with inputs shaped like your own assumptions and grade with the answer already in your head).
- A prompt "looking good" on a handful of manual runs is a claim about those specific runs, not a claim that the prompt works.
- No crash does not mean no failure — most LLM failure modes never raise an exception.
- A better model reduces but does not eliminate any of these three problems, and can make failures subtler rather than solving the underlying issue.
- The fix isn't "be more careful while eyeballing" — it's replacing the eyeball with a repeatable, adversarial-enough, sufficiently-sampled check, which is what the eval harness (Lesson 2) exists to do.
- This lesson's artifact — the Vibes-Test Postmortem, run on a real prompt of yours — is meant to make the failure rate undeniable to you personally, and its found failures become the seed cases for your first real harness.
