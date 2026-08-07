# What a Prompt Actually Is
> A prompt is the full text the model conditions on and continues probabilistically - ambiguity in your words becomes ambiguity in the output.

**Tier:** 1/10 - Beginner | **Lesson handle:** `what-is-a-prompt`

## Intuition

Picture handing a new contractor a single sheet of paper and no other communication channel. Whatever you write on that sheet is the entirety of what they know about the job - not what you meant, not what you assumed was obvious, not the conversation you had in your head before you started typing. Just the words on the page.

That is what a prompt is to a language model. There is no back-channel. The model does not have access to your intent, your mental model of the task, or the version of the instructions you almost wrote before you simplified it. It has the text - every word, every omission, every leftover ambiguity - and it produces output by predicting, one token at a time, what should plausibly follow that text.

This sounds obvious once stated, but it is the single most common source of "the model didn't do what I wanted." People treat prompts like they treat instructions to a competent junior colleague, who fills gaps with shared context, asks clarifying questions, and infers intent from tone. A model does none of that automatically. It fills gaps too - but it fills them by pattern-matching to whatever is statistically plausible given the text, not by reconstructing what you actually meant. If your instruction is vague, the model doesn't get confused and stop - it confidently produces *something* that satisfies the vague instruction, and that something is frequently not what you wanted.

The foundational skill of prompt engineering, before any technique, framework, or trick, is internalizing this: **the prompt is the whole interface.** Everything downstream in this guide - roles, examples, chain-of-thought, schemas, context budgets, versioning, testing - is built on top of this one fact. If you don't take it seriously, no amount of technique will save you, because you'll keep writing prompts that feel clear to you (because you know what you meant) but are ambiguous to the model (because it only has the words).

## What's actually happening

A large language model is, mechanically, a function that takes a sequence of tokens and predicts a probability distribution over the next token. Generation is this function applied repeatedly: predict a token, append it, predict the next one, append that, and so on until a stopping condition is met. "The prompt" is simply the initial sequence of tokens the model is given before this loop starts - and everything the model has generated so far *also* becomes part of the sequence it conditions on for the next token. In other words, the model's own output feeds back into its own input.

This has a few concrete consequences worth sitting with:

**There is no separate "instruction understanding" step.** The model does not read your prompt, form an internal plan, and then execute it in a way that's decoupled from the text. The prediction process *is* the interpretation. Every token the model generates is influenced by every token that came before it (subject to how attention and position work), including your instructions, any examples you gave, and whatever the model has already written in this response. If your instructions are ambiguous at token 50 of the prompt, that ambiguity is live for every single token the model generates afterward - it doesn't get resolved once and then forgotten.

**Ambiguity doesn't average out - it gets resolved arbitrarily.** When a human reads a vague instruction, they often notice the vagueness and either ask or default to a sensible interpretation drawing on shared context with you. A model has no such alarm bell. It picks up the most statistically likely continuation given everything in the context, and "most likely" is shaped by its training data, not by your unstated preferences. Ask it to "summarize this," and depending on phrasing and surrounding context it might produce three bullet points, a paragraph, an executive summary with headers, or a summary at the wrong reading level - all of these are "a summary," and the model had no way to know which one you wanted because you didn't say.

**The model is a text-continuation engine, even when it looks conversational.** Chat-tuned models are trained to continue a specific *format* - a transcript with roles (more on this in the next lesson) - but underneath, the mechanism is still "predict the next token given everything so far." This matters because it explains why phrasing changes output even when the meaning "should" be the same to a person. "List three reasons" and "What are three reasons?" are semantically equivalent to you. They are different token sequences to the model, and different token sequences can lead down different regions of its learned distribution, producing different outputs. This isn't a bug to be indignant about - it's the direct consequence of how the mechanism works, and it's why precise, tested phrasing matters more here than it would in a conversation with a person who can ask you what you meant.

**Everything in the window is "instruction" in some sense.** There is no hard boundary the model enforces between "things you told me to do" and "things that happened to be present in the text." A model conditions on the whole sequence. This is *why* structure, roles, and delimiters exist (next lesson) - they're conventions the model has been trained to treat with different weight - but at the mechanical level, it's still all just tokens the prediction is conditioned on. Understanding this now sets up why prompt injection (an advanced-rung topic later in this guide) is a fundamental property of the mechanism, not a fixable bug: if untrusted text and your instructions share the same conditioning sequence, the model has no built-in way to know which parts of that sequence it should treat as authoritative.

```mermaid
flowchart TD
    A["Your prompt text\n(instructions + any data)"] --> B["Tokenized sequence"]
    B --> C["Model predicts distribution\nover next token"]
    C --> D["Sample one token"]
    D --> E["Append token to sequence"]
    E --> F{"Stop condition\nmet?"}
    F -- "no" --> C
    F -- "yes" --> G["Final output"]
    style A fill:#333,stroke:#888,color:#fff
    style G fill:#333,stroke:#888,color:#fff
```

**The model never "understands intent" separately - it only ever conditions on the sequence you gave it, including its own prior output.**

Because generation is this repeated, sequential, self-conditioning process, small differences in the starting sequence (your prompt) compound. A word you left out, an unstated assumption, a format you assumed was implied - none of it exists to the model unless it is in the sequence. This is not a claim about how "smart" the model is. Even a very capable model cannot recover information that was never given to it, and it cannot distinguish "the user meant X but didn't write it" from "the user didn't care about X." Both look identical in the text: an absence.

## The workflow (copy this)

This lesson's "workflow" is a habit, not a multi-step pipeline - later lessons in this guide add real structure (roles, schemas, testing). For now, the practice to build is a pre-send check on any prompt you write:

1. **Read your own prompt as if you were a stranger with no access to your intent.** Would every instruction resolve to exactly one reasonable interpretation? If you can construct two different, both-plausible outputs from the same wording, the model can produce either one.
2. **Name the specific, not the general.** Replace vague verbs and vague nouns with concrete ones. "Improve this" is not specific; "shorten this to under 100 words without losing the numbers" is.
3. **State format and constraints explicitly, don't imply them.** If you want three bullets, say three bullets. If you want no preamble, say no preamble. The model will not infer stylistic preferences you haven't stated, and it has no way to know your preferences are stable across requests unless you restate them or bake them into the prompt itself.
4. **Say what "done" looks like.** A concrete success condition ("the output should be valid JSON with these three keys," "the answer should be a single sentence") gives the continuation something to converge on, rather than leaving the model to guess when it has said enough.
5. **Reread for hidden compound instructions.** Prompts that ask for several things at once ("summarize this and also check it for errors and also suggest a title") often get partial compliance, because the model is free to satisfy the request in a way that technically touches all three but does none of them well. Consider whether it should be one prompt or several.

None of this requires new tooling - it's a rewrite pass you do on the words themselves.

## Produce the artifact

Take a prompt you've actually used (or write a quick one now) for a real task - summarizing a document, drafting an email, extracting data, anything. Then do the following concretely:

1. Write the prompt exactly as you'd normally send it.
2. Underline or list every word or phrase in it that could reasonably be interpreted more than one way by someone who doesn't share your context - vague verbs ("improve," "clean up," "make it better"), unstated format expectations (length, tone, structure), and unstated constraints (what to exclude, what "correct" means here).
3. For each one, write the specific version you actually meant.
4. Rewrite the prompt with all of those replaced.
5. Run both versions (original and rewritten) against the same input if you have model access, and compare the two outputs side by side. If they differ, you've just demonstrated the core mechanism of this lesson on your own material - the ambiguity in version one *became* the variance in version one's output.

Keep both versions. This pair - vague original, specific rewrite, with your annotations for *why* each change was made - is the artifact for this lesson, and it's the seed of the "prompt as versioned code" discipline this whole guide builds toward: a prompt with a rationale for each of its choices, not just words that happened to produce an acceptable result once.

## Pitfalls

- **Mistaking "it worked once" for "it's clear."** A vague prompt can produce a great output on one run and a poor one on the next, because ambiguity doesn't vanish just because the model resolved it favorably that time. If you haven't tested a prompt more than once, you don't yet know whether it's specific or just lucky.
- **Assuming the model shares your default assumptions.** You know what "the report" means because you've been staring at it all week. The model only knows what's in the prompt (or the retrieved/attached context). Unstated referents are a very common source of confusion.
- **Writing prompts the way you'd write to a person who can ask a follow-up question.** In conversation, humans routinely leave things underspecified because they expect a clarifying question if it matters. A single-shot prompt to a model usually doesn't get that back-and-forth by default - it just produces its best guess and returns it.
- **Confusing politeness or verbosity with specificity.** Adding more words doesn't make a prompt clearer if those words are still vague ("please really try hard to do a great job on this" adds length, not information). Specificity is about constraining the interpretation space, not about word count.
- **Blaming the model for "not being smart enough" when the real issue is an underspecified prompt.** This is worth naming early in the guide because it's the most common misdiagnosis beginners make, and it short-circuits the actual fix, which is almost always to go back and tighten the words.

> **Common misconception:** "If the model is smart, it should infer what I meant even if I don't spell it out." Capability and mind-reading are different things. A more capable model is often *better* at guessing a reasonable default when instructions are vague - but "reasonable default" is not the same as "what you specifically wanted," and relying on inference means your results will vary run to run, prompt to prompt, and model to model, precisely because there was never a single correct answer encoded in the prompt to begin with.

## Terms used

- **Prompt** - the complete text (instructions, data, examples, everything) given to the model as the starting point for generation; the model's only input.
- **Token** - the basic unit the model actually predicts and conditions on; roughly a word-piece, not always a whole word.
- **Conditioning** - the way every prediction the model makes is influenced by the entire sequence of tokens that precedes it, including the prompt and any output generated so far.
- **Context window** - the maximum number of tokens (prompt plus generated output, plus anything else sharing the sequence) the model can attend to at once; covered in depth later in this guide.
- **Ambiguity** - a point in the prompt where more than one reasonable interpretation exists; the model resolves it by statistical plausibility, not by inferring your specific intent.
- **Specificity** - the practice of narrowing the interpretation space of an instruction so that close to one output (or one class of acceptable outputs) satisfies it.

## Going deeper

The major model vendors (Anthropic, OpenAI, and others) publish their own prompting guides, and while phrasing and emphasis differ, they converge hard on this same starting point: be clear, be direct, don't make the model guess. That convergence across independent vendors, independent research groups, and independent user bases is itself good evidence that "specificity beats vagueness" isn't folklore - it's a direct consequence of how these models are built and trained, not a stylistic preference. As this guide moves into roles and structure (next lesson), few-shot examples, and eventually testing and versioning, all of it is really elaboration on this same idea: reduce the ways the model's continuation of your text can go wrong, and verify that it actually does so rather than assuming your words landed the way you intended.

## Check yourself

1. Why can't a model "ask for clarification" the way a human colleague might, by default, when you send it a single vague prompt?
2. If the same prompt produces a good output on one run and a mediocre one on another, what does that tell you about the prompt itself - and what should you check before concluding the model is "unreliable"?
3. Explain, mechanically, why the model's own already-generated text affects what it generates next, and why this matters for how you think about "the prompt."
4. Someone tells you: "I told it to make the email professional and it wrote something too stiff." What's the diagnostic question to ask about the prompt, based on this lesson?
5. Is "the model should have known what I meant" ever a fair complaint? Under what condition would it actually be fair?

<details><summary>Answers</summary>

1. Without a chat loop or tool designed for that purpose, a single-shot prompt gives the model no mechanism to pause and request more information - it must produce a complete continuation from the text it has, so it produces its best statistical guess rather than stopping to ask.
2. It tells you the prompt likely contains unresolved ambiguity - if a single wording reliably produced only one class of output, the outputs wouldn't vary. Before blaming the model, check whether the instruction actually constrains the interpretation space tightly enough to admit only the output you wanted.
3. Generation is sequential and self-conditioning: each new token is predicted based on everything in the sequence so far, and the model's own prior output becomes part of that sequence. So early phrasing (and early generated content) shapes everything that follows, which is why the prompt's clarity matters for the entire output, not just the first line of the response.
4. What did "professional" actually constrain? If the prompt just said "professional" with no further specification (tone examples, target reader, desired warmth level), "stiff" is one entirely reasonable interpretation of "professional" among several - the fix is to specify what professional means in this context (e.g., "warm but professional, like a colleague you know well" or give an example).
5. It's fair only when the prompt genuinely gave the model enough information that a reasonable reader would converge on the intended interpretation, and the model still deviated - i.e., when the ambiguity wasn't actually present in the text. If two people reading the exact same prompt cold could reasonably produce different expectations, the ambiguity was in the prompt, not the model.

</details>

## TL;DR

- A prompt is the entire text the model conditions on - there is no side channel for your unstated intent.
- Generation is sequential token prediction; the model's own prior output feeds back into what it conditions on next.
- Ambiguity in the prompt does not get "figured out" by the model - it gets resolved by statistical plausibility, which may not match what you wanted.
- The same meaning, phrased differently, can produce different outputs, because the model conditions on the literal token sequence, not on your underlying intent.
- Treat "the model didn't do what I wanted" as a prompt-specificity problem first, before assuming a capability limitation.
- A prompt that produces a good result once hasn't been shown to be clear - only tested clarity (multiple runs, ideally later formal testing) establishes that.
- Everything downstream in this guide - roles, examples, schemas, budgets, versioning, testing, injection defenses, model choice - is built on top of this single fact about how prompts work.
