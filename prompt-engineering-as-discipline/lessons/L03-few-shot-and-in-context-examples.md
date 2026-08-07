# Few-Shot and In-Context Examples
> Examples put the model in the target distribution rather than describing it — match example format to desired output and cover edge cases, not just the happy path.

**Tier:** 3/10 - Novice | **Lesson handle:** `few-shot-and-in-context-examples`

## Intuition

Imagine you're onboarding a new contractor to write support-ticket summaries. You have two options. Option A: you write a paragraph describing what a good summary looks like — "concise, neutral tone, lead with the customer's core issue, avoid restating the whole ticket." Option B: you hand them five real tickets with the summaries you'd have written for each, and say "match this."

Option B works better, almost every time, for the same reason a tailor works better from a fitted garment than from a verbal description of "medium build." A description is a lossy compression of a target; an example *is* the target, or close enough that the gap can be interpolated. This is the core idea behind few-shot prompting: instead of (or in addition to) telling the model what you want in prose, you show it — you give a small number of input/output pairs and let the model's pattern-completion machinery do the rest.

The name comes from a genuine research lineage (the GPT-3 paper popularized "few-shot," "one-shot," and "zero-shot" as three points on a spectrum of how many examples you give a model at inference time, as opposed to fine-tuning it on many examples via gradient updates). The zero/one/few-shot vocabulary has stuck around because it's a useful way to talk about how much demonstration you're providing versus how much you're relying on the model's prior knowledge and your written instructions.

The lesson before this one taught you to write direct, specific instructions and to structure them into a role/task/context/format skeleton. Examples are not a replacement for that structure — they slot into the "format" and "context" parts of the skeleton, and often do more work than the instructions themselves for anything that has a *shape* (a format, a tone, a level of detail, a labeling convention) that's hard to fully specify in words.

## What's actually happening

Here is the part that's easy to get backwards: examples are not primarily there to teach the model new *facts* or new *capabilities*. A modern general-purpose model already knows how to summarize text, classify sentiment, or extract entities in the abstract. What few-shot examples do is narrow down *which* of the many plausible ways of doing that task you actually want.

Think of it in terms of probability distributions. At every step, the model is producing a probability distribution over the next token, conditioned on everything before it in the context. Zero-shot, with just an instruction, that distribution is broad — the model has to guess at formatting conventions, verbosity, edge-case handling, and tone, because "summarize this ticket" is compatible with dozens of reasonable summaries. Each example you add is additional conditioning evidence that collapses that distribution toward the region you actually live in. This is why the framing "examples put the model in the target distribution" is more accurate than "examples teach the model the task." The task was already learned, at pretraining time, from an enormous amount of naturally occurring instruction-like and pattern-like text. What few-shot prompting supplies is *disambiguation*: which member of the family of plausible completions you want, expressed as a coordinate rather than a description.

This reframes what "good examples" means. A good example is not necessarily a maximally clear, maximally simple, maximally correct instance of the task — it's an instance that's *representative of the coordinate you want to sit at*. That has three concrete consequences:

**Format transfers more reliably than content.** If your examples are all formatted as `{"issue": ..., "priority": ..., "summary": ...}` with priority always one of three exact strings, the model will very reliably continue producing that shape, because format is a low-level statistical pattern (token sequence and structure) that's cheap to pick up from a handful of instances. If your examples are all about billing disputes and your real traffic is about shipping delays, the model can still generalize the *content* reasoning fairly well from its pretrained world knowledge — format imitation and content generalization are different mechanisms, and format is the one few-shot examples are best at controlling.

**The order and diversity of examples matters more than their sheer number.** A common intuition is "more examples = more signal," but past a fairly small number (single digits, for most classification- and extraction-style tasks) the returns flatten and sometimes reverse, especially if the extra examples are redundant or introduce ordering artifacts. Models can be sensitive to the order examples appear in and can latch onto superficial regularities (e.g., "the third example is always the positive class") if your example set isn't shuffled or balanced. Treat this as a real risk to test for, not folklore — evaluate a prompt with example order permuted before trusting a set is order-independent.

**Uncovered regions of input space get filled in by whatever the model already believes, which is not always what you want.** If every example you provide is a "happy path" instance — clean input, unambiguous label, no missing fields — the model has received zero evidence about what to do when a ticket has no clear priority, or when the input is malformed, or when two labels seem equally plausible. It will still produce *an* answer, confidently, because it always produces an answer — but that answer is now determined by whatever prior the base model has about ambiguous cases, which may be inconsistent, may hallucinate a resolution, or may not match the behavior you actually want (e.g., abstain, flag for review, ask a clarifying question). This is the single most common failure mode of few-shot prompting in production: an example set that's accidentally curated to be *easy*, leaving hard or boundary cases undemonstrated and therefore unconstrained.

There's a second mechanism worth naming explicitly, distinct from format-matching: examples can also demonstrate a *reasoning pattern*, not just an output shape. If your examples show the reasoning steps that lead to an answer (this overlaps with chain-of-thought, covered in the next lesson), you are conditioning the model to produce similar *intermediate* structure, not just similar final structure. That's a stronger and more expensive form of few-shot prompting, and it's worth keeping mentally separate from plain input→output demonstration, because the design tradeoffs differ (token cost, latency, and how much of the "thinking" you actually want to expose versus just the output).

> **Common misconception:** "Few-shot examples teach the model the task, so more examples always help, and any correct example is a good example." In practice, the model usually already knows the task in the abstract; what examples do is pin down the specific shape and coverage you want. A pile of correct-but-redundant happy-path examples can leave you *worse off* than a smaller, deliberately diverse set, because it burns context budget without adding disambiguating information, and it silently under-specifies edge-case behavior.

```mermaid
flowchart TD
    A["Zero-shot: instruction only"] --> B{"Distribution over<br/>plausible outputs"}
    B -->|"broad — model guesses<br/>format, tone, edge cases"| C["Inconsistent output shape"]
    D["Few-shot: instruction + examples"] --> E{"Distribution over<br/>plausible outputs"}
    E -->|"narrowed by each example<br/>toward the demonstrated region"| F["Output matches demonstrated<br/>format, coverage, tone"]
    F --> G{"Do examples cover<br/>edge cases?"}
    G -->|"only happy path"| H["Edge cases fall back to<br/>model's own prior — unpredictable"]
    G -->|"happy path + boundary cases"| I["Edge cases handled the<br/>way you demonstrated"]
```
**Each example narrows the model's guess toward your intended output — but only for the regions of input space your examples actually cover.**

## The workflow (copy this)

1. **Decide if you need few-shot at all.** If the task is common, the desired format is simple (a sentence, a single label, free-form prose with no strict convention), and zero-shot output already looks right in a few trials, don't add examples — they cost tokens and context budget for no benefit. Reach for few-shot when: the output has a specific, non-obvious format; the task involves a domain-specific convention (your label taxonomy, your tone, your JSON schema); or zero-shot output is inconsistent across similar inputs.

2. **Pull examples from real data, not invented ones.** Synthetic examples you write from imagination tend to be cleaner and more stereotyped than real inputs, which teaches the model a distribution that doesn't match production. Sample from actual logs, tickets, documents — whatever the real input distribution is.

3. **Deliberately include edge cases, not just typical cases.** For every example set, ask: what does an ambiguous input look like? A malformed one? One where the "obviously right" label doesn't apply? A boundary between two categories? Include at least one demonstrated edge case per category of edge case you know exists. If you don't know your edge cases yet, that's a signal to look at more real data before finalizing the prompt, not to ship on happy-path examples and hope.

4. **Match the example's format exactly to the desired output format.** If you want JSON, the examples must be valid JSON in the exact schema, not JSON-ish prose. If you want a specific tone or length, the examples must exemplify that tone or length — don't write terse examples and then ask in prose for verbose output; the examples will usually win, because they're a stronger, more concrete signal than an instruction.

5. **Keep the number of examples deliberately small and diversity-maximizing.** Start with 3-5 for most classification/extraction/formatting tasks. Add more only if you have evidence (from testing, not intuition) that more examples measurably improve outputs on held-out cases. Prefer swapping in a different, more informative example over just appending another similar one.

6. **Shuffle or vary the order across your example set, and test order-sensitivity.** Don't let category, correctness, or difficulty correlate with position in the list unless you've specifically checked that this doesn't distort output on your held-out set.

7. **Wall the examples off structurally.** Use clear delimiters or, when applicable, put multi-turn examples in actual alternating user/assistant turns rather than folding them into a single prose block. This connects directly to the roles-and-structure lesson before this one — few-shot examples are a payload that benefits from the same delimiter discipline as any other injected context.

8. **Test on held-out cases the examples don't cover**, especially edge cases similar in *kind* (not identical) to the ones you demonstrated. If the model fails on a new edge case that resembles a demonstrated one, that's a sign the example didn't generalize the way you hoped — you may need a clearer or more representative instance, not just another example of the same kind.

```mermaid
sequenceDiagram
    participant You as Prompt author
    participant Data as Real production data
    participant Ex as Example set
    participant Model as Model
    You->>Data: Sample real inputs
    Data-->>You: Happy-path + edge cases
    You->>Ex: Curate 3-5 examples,<br/>format exactly matching target
    You->>Ex: Shuffle order, check for<br/>correlated patterns
    Ex->>Model: Prepend to prompt
    You->>Model: Test on held-out cases
    Model-->>You: Output
    alt Output matches on edge cases too
        You->>You: Ship
    else Output only matches happy-path cases
        You->>Ex: Add/swap an example that<br/>demonstrates the missed case
    end
```
**Curating examples is an empirical loop against real data and held-out tests, not a one-shot writing exercise.**

## Produce the artifact

Below is a worked few-shot prompt for a support-ticket triage task, showing the anatomy: instruction, delimited examples (happy path *and* edge cases), then the real input.

```
SYSTEM:
You are a support-ticket triage assistant. Classify each ticket's priority
as one of: "low", "medium", "high", "urgent". Respond with only the JSON
object shown in the examples — no extra prose.

Examples:

<example>
INPUT: "Hi, I was wondering if there's a dark mode planned for the app.
Not urgent, just curious."
OUTPUT: {"priority": "low", "reason": "feature request, no impact on current use"}
</example>

<example>
INPUT: "My export button has been spinning for 10 minutes and I have a
client deadline in an hour."
OUTPUT: {"priority": "urgent", "reason": "active blocker with imminent deadline"}
</example>

<example>
INPUT: "asdkj  -- test ticket please ignore, sorry"
OUTPUT: {"priority": "low", "reason": "not a genuine support request"}
</example>

<example>
INPUT: "Getting a 500 error on checkout intermittently, maybe 1 in 10 tries.
Annoying but I can usually get through eventually."
OUTPUT: {"priority": "medium", "reason": "intermittent bug, workaround exists, revenue-adjacent"}
</example>

<example>
INPUT: "This is the third time I've emailed about this billing charge and
nobody has responded in 2 weeks. I'm furious."
OUTPUT: {"priority": "high", "reason": "unresolved billing issue with escalating customer frustration"}
</example>

USER:
<ticket>
{{real_ticket_text}}
</ticket>
```

Notice what this example set is doing beyond just "showing the JSON shape": it includes a near-spam/junk ticket (edge case: not every input deserves a "real" classification), an intermittent-but-not-blocking bug (edge case: the boundary between medium and high), and a case where the reason for urgency is about deadline pressure rather than technical severity (teaching that "urgent" isn't purely about bug severity). A happy-path-only set (feature request = low, active outage = urgent) would leave all three of those judgment calls to the model's unguided prior.

## Pitfalls

- **All-happy-path example sets.** The most common failure. Five clean, unambiguous examples feel thorough because they're easy to write, but they leave every boundary case unconstrained. Deliberately go looking for the ugly, ambiguous, malformed inputs in your real data and demonstrate at least one.
- **Format drift between examples and instructions.** If your system prompt says "return valid JSON" but your examples have trailing commentary after the JSON, the model will often imitate the examples over the instruction. Examples are usually the stronger signal — make sure they don't contradict your stated format.
- **Assuming more examples is strictly better.** Extra, redundant examples burn context budget (relevant to the token-budget lesson later in this guide) without adding disambiguating information, and can introduce spurious order or majority-class patterns the model latches onto.
- **Synthetic, too-clean examples.** Examples you invent from imagination tend to be more stereotyped and less messy than real inputs. Pull from actual data whenever you can.
- **Unshuffled or correlated example order.** If your positive-class examples always come last, or your hardest example is always first, you may be teaching the model a positional pattern rather than the actual decision rule. Test order sensitivity, don't assume it away.
- **Confusing "the model gave the right answer on my few test prompts" with "the example set generalizes."** A handful of manual spot-checks against inputs that resemble your examples will always look good — that's not evidence the format or reasoning transfers to genuinely novel inputs. Test against held-out cases you didn't use to write the examples.
- **Treating few-shot as a substitute for a clear task definition.** Examples disambiguate; they don't replace stating the task, constraints, and format explicitly. A confusing instruction with great examples is still fragile — go back to the anatomy-of-a-prompt lesson if the instruction itself isn't doing its job.

## Terms used

- **Few-shot prompting** — including a small number of input/output examples in the prompt to demonstrate the desired task, as opposed to zero-shot (instruction only) or one-shot (a single example).
- **Zero-shot / one-shot / few-shot** — a spectrum describing how many demonstrations are given at inference time; distinct from fine-tuning, where examples update the model's weights rather than sitting in the prompt.
- **In-context learning** — the general phenomenon where a model adapts its behavior based on information provided within the prompt itself (examples, instructions, context), without any weight updates.
- **Target distribution** — the specific region of plausible outputs you actually want, out of the many the model could produce for an under-specified task; examples narrow the model's output distribution toward this region.
- **Happy path** — the input case that works cleanly and as expected, with no ambiguity, errors, or edge conditions.
- **Edge case** — an input at or near a boundary of normal handling: ambiguous, malformed, unusually structured, or otherwise atypical, where the "obvious" answer may not apply.
- **Held-out case** — a test input not used when constructing the prompt or its examples, used to check whether the prompt generalizes rather than merely fitting the examples it was built from.
- **Order sensitivity** — the degree to which a model's output changes based on the sequence in which examples (or other prompt content) are presented, independent of their content.

## Going deeper

- Vendor prompting guides from the major model providers (Anthropic, OpenAI, Google) each publish guidance on few-shot / multishot prompting as a standard technique, generally converging on: use a handful of examples, make them diverse and representative (including edge cases), and match format exactly to what you want back. Treat these guides as the qualitative source of truth on current best practice, since specific example counts and model behaviors shift across model versions.
- The next lesson in this guide (Reasoning, Chain-of-Thought, and the Folklore Line) extends this idea from examples-of-outputs to examples-of-reasoning, and introduces the broader discipline of testing techniques rather than trusting folklore about what "definitely helps."
- The structured-outputs lesson later in this guide (Structured Outputs and Tool Schemas) covers the complementary, stronger mechanism of constraining output format at decode time — useful context for understanding when few-shot format-matching is enough and when you need a harder guarantee.
- The testing/regression lesson later in this guide is where "held-out cases" graduates from a one-off spot check into a proper golden set you gate prompt changes against — worth returning to once an example-heavy prompt is something you intend to maintain over time.

## Check yourself

1. Why do few-shot examples usually work by *narrowing a distribution* rather than *teaching a new capability*? What does that imply about what makes an example "good"?
2. You have a prompt with five few-shot examples, all clean and unambiguous, and it's misclassifying real tickets that are messy or borderline. What's the most likely fix, and why?
3. A colleague says "let's add ten more examples, it can't hurt." What two costs does adding redundant examples actually carry?
4. What's the difference between examples demonstrating *output format* versus examples demonstrating *reasoning steps*, and why does that distinction matter for cost and design?
5. Why should you test a few-shot prompt with the example order shuffled, rather than assuming order doesn't matter?

<details>
<summary>Answers</summary>

1. The model generally already knows how to perform common tasks from pretraining; what's ambiguous is *which* of many plausible ways to do it you want. Examples supply that disambiguating coordinate. This implies a good example isn't just "correct" — it needs to be representative of the specific format, tone, and coverage you actually want, including boundary cases.
2. The example set is almost certainly all happy-path, so ambiguous/messy real inputs fall back on the model's own unguided prior instead of a demonstrated behavior. The fix is to find real messy/borderline examples from production data and add or swap them in, not to add more clean examples.
3. Token/context budget cost (redundant examples eat space that could hold more informative content) and the risk of introducing spurious patterns (e.g., positional or majority-class artifacts) that skew behavior in ways you didn't intend.
4. Output-format examples show input→output pairs and mainly control the shape/structure/tone of the answer. Reasoning-step examples show the intermediate thinking that leads to the answer, conditioning the model to reproduce similar reasoning patterns — this is more expensive in tokens and latency and starts to overlap with chain-of-thought technique, so it's a deliberate, heavier design choice, not a default.
5. Models can pick up on superficial positional regularities (e.g., "the correct answer is always the last example's pattern") rather than the actual underlying decision rule. Shuffling and re-testing checks whether your example set teaches the real rule or an artifact of its ordering.

</details>

## TL;DR

- Few-shot examples work by narrowing the model's output distribution toward what you want, not by teaching it a brand-new capability — the model usually already has the capability.
- Format transfers reliably from examples; make your examples exactly match the format you want back (schema, tone, length).
- Cover edge cases and boundary judgment calls in your examples, not just the happy path — uncovered regions fall back to the model's own unguided prior.
- Pull examples from real data, not invented "clean" ones.
- Start small (roughly 3-5 for most tasks) and prioritize diversity over count; more examples isn't automatically better and costs context budget.
- Shuffle/vary example order and test for order sensitivity rather than assuming it away.
- Wall examples off with clear structure/delimiters, consistent with general prompt-structure discipline.
- Validate against held-out cases the examples didn't cover, not just spot checks that resemble the examples themselves.
- Examples disambiguate a clear task definition — they don't replace one.
