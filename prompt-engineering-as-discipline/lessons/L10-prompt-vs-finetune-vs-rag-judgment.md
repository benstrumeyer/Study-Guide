# Model Judgment: Prompt vs Fine-Tune vs RAG
> Prompting is one lever among several — few-shot, RAG, fine-tuning, and swapping the model itself — and mastery is choosing the right lever instead of endlessly tuning strings.

**Tier:** 10/10 - Master | **Lesson handle:** `prompt-vs-finetune-vs-rag-judgment`

## Intuition

Every lesson before this one taught you how to make a prompt better. This lesson is about knowing when to stop.

There's a specific failure pattern that shows up in teams that have gotten good at prompting: a task performs at 80%, someone spends three more weeks rewriting the prompt, and it creeps to 82%. Meanwhile the actual problem — the model doesn't have the facts it needs, or the task has a shape no amount of instruction-following will fix — sits untouched. The prompt was never the bottleneck. It was just the only lever anyone knew how to pull.

Think of it like a mechanic who only owns a wrench. Every problem starts to look like a bolt. Sometimes the car needs a wrench. Sometimes it needs new brake pads (retrieval — get it fresh facts), a wheel alignment (fine-tuning — change the vehicle's default behavior), or a different car entirely (changing the model). A senior engineer's edge over a junior one isn't a bigger wrench — it's recognizing which tool the problem actually calls for, and being willing to put the wrench down.

There's a second, quieter form of this same discipline: your prompt is not portable. A prompt tuned against one model's training and RLHF quirks can degrade, sometimes sharply, when you point it at a different model or even a new version of the same model family. Mastery here means holding your prompting technique loosely and re-validating it — not assuming the string that worked yesterday still works today.

## What's actually happening

Four different levers change model behavior, and they intervene at different points in the pipeline:

- **Prompting** (including few-shot, chain-of-thought, and structured output — everything from lessons 1-9) changes what you put into the context window at inference time. Nothing about the model changes. You are steering a fixed, frozen system with input alone.
- **Retrieval-augmented generation (RAG)** changes what facts are available in the context window, but does so dynamically and at scale — pulling relevant documents from an external store before or during generation, rather than hand-writing every fact into a static prompt. It solves a *knowledge* problem: the model doesn't have some piece of information, and that information changes too often or is too voluminous to hardcode.
- **Fine-tuning** changes the model's weights. You show it many examples of the input/output behavior you want, and gradient updates shift its defaults so that behavior becomes second nature, without needing to be re-specified in every prompt. It solves a *behavior* problem: the model does have the ability, but it doesn't reliably produce the style, format, or judgment you want without extensive priming, and you're paying that priming cost on every single call.
- **Changing the model** replaces the reasoning engine itself. Sometimes the honest fix isn't any of the above — the task genuinely exceeds what the current model class can do, and a stronger (or differently specialized) model closes the gap that no amount of prompt or fine-tune iteration would.

These aren't mutually exclusive, and in practice most production systems combine several. RAG supplies facts; the prompt frames the task and formats the output; fine-tuning (if used at all) locks in a house style or a narrow, high-volume behavior so the prompt can be shorter and cheaper. The skill this lesson is teaching is *diagnosis*: correctly identifying which failure mode you actually have before reaching for a fix.

A useful diagnostic split: ask whether the failure is a **knowledge gap** or a **behavior gap**.

- If the model gives confidently wrong answers about things outside its training data or that change over time (current prices, your company's internal docs, this week's ticket queue) — that's a knowledge gap. No amount of prompt cleverness manufactures facts the model was never shown. This points at RAG (or at minimum, stuffing the relevant facts directly into context).
- If the model *has* the knowledge or capability but won't reliably format, style, or apply judgment the way you want — burns 800 tokens of instructions every call and still drifts — that's a behavior gap. This points at fine-tuning, provided you have enough representative examples and the volume to justify the cost.
- If the task requires reasoning, planning, or capability the model class fundamentally lacks — it's not a gap either prompting or fine-tuning will close, because you'd be fine-tuning a ceiling that's just too low. That points at changing the model.

Vendor prompting guides (from major model providers) consistently make two structural points worth internalizing here. First, they frame prompting, few-shot examples, RAG, and fine-tuning as an ordered set of options to try roughly in that sequence — start cheap and fast (prompting), add retrieval when the gap is factual, and reserve fine-tuning for when prompting and retrieval together still can't produce the needed behavior at acceptable cost or reliability. Second, they're explicit that a prompt is not a portable artifact: prompting guidance is issued per model family, and guides for one model line frequently warn that techniques optimized for a different vendor's models may not transfer, and sometimes actively hurt performance on theirs. Treat any specific formatting trick or magic phrase you've learned as scoped to the model you learned it on until proven otherwise.

### Why fine-tuning is the expensive lever

Fine-tuning looks tempting because it seems to make the problem "go away" — the behavior is baked in, so you stop paying for it in every prompt. But the costs are real and often underestimated:

- **Data cost.** You need a labeled dataset that actually represents the distribution of inputs you'll see in production, not just the happy path. Small or biased fine-tuning sets produce models that overfit to quirks of the training examples.
- **Maintenance cost.** A fine-tuned model is now a versioned artifact you own. When the base model is updated or deprecated, you may need to re-run the fine-tune. Your golden-set regression tests (lesson 8) now have to cover model behavior, not just prompt behavior — the surface area you're testing has grown.
- **Iteration cost.** Changing a prompt is a text edit and a redeploy. Changing a fine-tune is a training run, an eval pass, and a new deployment of a new model artifact. The feedback loop is dramatically slower, which matters a lot when requirements are still shifting.
- **Opacity cost.** A prompt is inspectable — you can read exactly what instruction produced a given behavior. A fine-tuned model's behavior is emergent from training data in ways that are harder to trace back to a specific cause when something goes wrong.

None of this means fine-tuning is wrong — for high-volume, stable, narrow tasks where the prompt overhead is a real cost driver (think: a classifier running on every support ticket, where a shorter fine-tuned call beats a long few-shot prompt on both latency and per-call price), it's often the right call. The point is that it's a lever with real weight, not a free upgrade, and it should be reached for deliberately, after cheaper levers have been tried and found insufficient.

### Why RAG is not just "prompting with extra steps"

It's tempting to think of RAG as few-shot prompting with a bigger example bank, but the qualitative shift is that the content injected into the prompt is now selected dynamically, per-query, from a corpus that can be larger than any context window and that changes after the prompt template is written. That introduces a whole new failure surface: retrieval quality. A perfect prompt fed the wrong or irrelevant retrieved documents produces a confidently wrong answer — and no amount of prompt engineering fixes a retrieval step that pulled the wrong five documents. Diagnosing "is this a prompt problem or a retrieval problem" is itself a skill, and it's easy to burn time re-engineering the prompt when the retrieved context was never right to begin with.

```mermaid
flowchart TD
    A["Model behavior isn't good enough"] --> B{"Is the model missing\nfacts it needs?"}
    B -->|Yes, facts change often\nor are too large to hardcode| C["RAG: retrieve relevant\ncontext at inference time"]
    B -->|No, model has the knowledge| D{"Is the failure about\nformat, style, or judgment\nthe model won't hold\nconsistently via instructions?"}
    D -->|Yes, and volume/cost\njustifies training a model| E["Fine-tune: bake the\nbehavior into weights"]
    D -->|Yes, but volume is low\nor requirements still shifting| F["Prompting: instructions,\nfew-shot, structure"]
    D -->|No — task exceeds what\nthis model class can do| G["Change the model"]
    C --> H{"Still not good enough\nafter retrieval is fixed?"}
    H -->|Yes| D
    F --> I{"Prompt tuned, tested,\nstill short of target?"}
    I -->|Yes, and it's high-volume/stable| E
    I -->|Yes, and it's a capability gap| G
```

**Diagnose knowledge gap vs. behavior gap vs. capability gap before picking a lever — each points to a different fix, and picking the wrong one wastes weeks.**

## The workflow (copy this)

1. **Name the actual failure**, not the symptom. "The output is wrong" isn't a diagnosis. "The model asserted a price that changed last month" is a knowledge gap. "The model is technically correct but never matches our house tone" is a behavior gap. "The model can't reliably do multi-step arithmetic across a long document" might be a capability gap. Write the failure down in one sentence before touching any lever.
2. **Start with the cheapest lever that could plausibly fix it.** In almost all cases that's prompting: tighten instructions, add few-shot examples, add chain-of-thought, add structured output constraints (lessons 2-5). Cheap to try, cheap to revert, fast feedback loop. Don't skip this step even if you suspect it won't be enough — it's usually the fastest way to confirm or rule out that the gap is purely instructional.
3. **If the gap is factual/knowledge-shaped, reach for RAG before fine-tuning.** Ask: does the model need facts that are large in volume, change over time, or are proprietary/private? If yes, that's retrieval's job, not the prompt's and not the weights'. Fine-tuning does not reliably teach a model new facts in a way you can trust or audit — it's the wrong tool for injecting knowledge.
4. **If the gap is behavioral, ask about volume and stability before fine-tuning.** Is this a call pattern that runs thousands of times a day, where a shorter, fine-tuned prompt would meaningfully cut cost/latency? Is the desired behavior stable — won't need to change again next sprint? If both are true, fine-tuning may pay for itself. If either is false (low volume, or requirements are still moving), keep tuning the prompt; the iteration speed advantage outweighs the per-call savings you'd get from fine-tuning.
5. **If prompting and retrieval and fine-tuning all plateau below what you need, consider changing the model.** This is the least comfortable option because it can mean re-validating everything — your prompts, your few-shot examples, your evals — against a new model's quirks. But it's sometimes genuinely the right call: no amount of steering fixes a capability ceiling.
6. **Whatever lever you pull, re-run the golden set (lesson 8).** A lever change is a deploy. It gets the same regression-test gate a prompt edit gets. This is doubly true when changing models — the golden set is what tells you a prompt tuned for one model still performs on another, or whether it needs rework.
7. **Re-evaluate the choice periodically, not just once.** A task that started as low-volume and prompt-driven can become high-volume six months later, at which point fine-tuning's economics change. A knowledge base that was small enough to paste into a prompt can grow past what fits in context, at which point it needs to become RAG. The lever that was right at launch is not permanently right.

## Produce the artifact

Build a one-page **lever decision record** for a real (or realistic) task — this is the artifact a senior engineer would actually write before greenlighting a fine-tuning project or a RAG buildout, because both are expensive enough that "why not just prompt it" needs a documented answer.

Pick a task, e.g.: *"Classify inbound support tickets into one of 12 categories and draft a first-response reply in house tone, using our current product documentation."*

Write:

1. **Failure mode observed.** Be specific and cite what you actually saw go wrong (or would expect to, if hypothetical) — not "it's not good enough," but "categories drift because tickets reference features shipped after the prompt was written" or "replies are accurate but never sound like our support team."
2. **Classification.** Is this a knowledge gap, a behavior gap, a capability gap, or (realistically, often) a mix? Say which parts are which — e.g., "category drift is a knowledge gap (RAG over docs), tone mismatch is a behavior gap (candidate for fine-tuning), classification accuracy on ambiguous tickets is unclear yet."
3. **Lever chosen, and the levers explicitly rejected.** For each lever you're *not* using, one sentence on why not. This is the part most write-ups skip and the part that proves the judgment actually happened. Example: "Rejected fine-tuning for classification: ticket volume is currently ~200/day, too low to justify a training pipeline; a well-tested prompt with few-shot examples per category is cheaper to iterate on and will get us most of the way there."
4. **What would change the decision.** Name the threshold that would flip your choice — e.g., "if ticket volume crosses 5,000/day, revisit fine-tuning the classifier for cost." This turns the decision from a one-time guess into something you'll actually reconsider at the right moment instead of never.
5. **Portability note.** One line on what happens to this decision if you swap the underlying model — does the prompt need re-validation? Does a fine-tune need to be redone entirely (usually yes — fine-tunes are typically tied to a specific base model)? Does the RAG pipeline stay untouched (usually yes — retrieval is largely model-agnostic, only the generation step changes)?

Keep it to one page. The discipline is in the explicit rejections, not the length.

## Pitfalls

- **Reaching for fine-tuning to fix a knowledge problem.** Fine-tuning teaches a model *patterns*, not a reliable, auditable store of facts. If the model needs to know your current pricing, a document written into weights during a training run three months ago is already stale, and there's no clean way to "update" one fact in a fine-tune the way you can update one document in a retrieval index.
- **Reaching for RAG to fix a behavior problem.** Retrieval gives the model more facts to work with; it does nothing to change how the model expresses itself. If your problem is that outputs don't match house tone, stuffing more retrieved documents into context won't touch that — you need either better instructions/examples or fine-tuning, not a bigger retrieval corpus.
- **Never revisiting the decision.** The lever that was right at 200 calls/day may be wrong at 50,000 calls/day. Treat the lever choice as a decision with a shelf life, not a one-time architecture call.
- **Assuming a prompt is portable across models.** A prompt heavily optimized for one model's specific quirks (its particular sensitivity to instruction phrasing, its particular formatting habits) can perform noticeably worse, unpredictably, on a different model or even a new version of the same one. Any time you change the underlying model, re-run the golden set before trusting the prompt still does what it did.
- **Treating "add more prompt" as a free action.** Every added instruction, example, or caveat costs tokens on every call forever (lesson 6), and past a point adds contradiction risk that degrades output rather than improving it. There is a real ceiling on how much a prompt alone can fix, and diminishing (or negative) returns can set in before you reach it.
- **Skipping the cheap lever because you assume it won't work.** Prompting is fast to test. Even when you're fairly sure the gap is factual or behavioral, spend the ten minutes confirming a tightened prompt doesn't already close most of the gap — it's the cheapest experiment you'll ever run on this problem, and it calibrates how much the expensive lever actually needs to buy you.

> **Common misconception:** "We've maxed out what prompting can do, so the next step is fine-tuning." Often the next step is actually RAG, or simply recognizing the gap is factual rather than behavioral. Fine-tuning is reached for far more often than it should be, precisely because it feels like the "serious engineering" option — but it's the right answer to a narrower set of problems (stable, high-volume, behavior-shaped) than its reputation suggests.

## Terms used

- **Fine-tuning** — further training a pretrained model's weights on a labeled dataset of task-specific examples, so the desired behavior becomes the model's default rather than something re-specified in every prompt.
- **RAG (retrieval-augmented generation)** — a pattern where relevant documents are retrieved from an external store (based on the query) and inserted into the prompt's context at inference time, so the model can ground its answer in fresh or proprietary facts it wasn't trained on.
- **Knowledge gap** — a failure caused by the model lacking access to specific facts (because they're outside training data, private, or have changed since training), as opposed to lacking the ability to reason about facts it does have.
- **Behavior gap** — a failure caused by the model having the needed knowledge or capability but not reliably producing the desired format, tone, or judgment without heavy per-call priming.
- **Capability gap** — a failure caused by the task exceeding what the model class can do at all, regardless of how it's prompted, retrieved for, or fine-tuned.
- **Model portability** — the degree to which a prompt, few-shot set, or technique continues to perform when moved from the model it was developed on to a different model or model version.
- **Base model** — the underlying pretrained (and typically RLHF-aligned) model that a fine-tune is built on top of; a fine-tune is generally tied to its specific base model and doesn't transfer cleanly if the base model changes.
- **Golden set** — the fixed regression-test dataset (introduced in lesson 8) used to gate any change — prompt, retrieval pipeline, fine-tune, or model swap — before it ships.

## Going deeper

- Read your model provider's official prompting/fine-tuning/RAG guidance directly and compare its recommended decision order to the workflow in this lesson — vendor guides are the best source for model-specific portability caveats, since they change as models are updated.
- Revisit lesson 6 (Context Management and Token Budgets) with this lesson's lens: a context window under constant pressure from stuffed-in facts is itself a signal that the task may want RAG instead of ever-larger prompts.
- Revisit lesson 8 (Testing, Regression, and A/B Evaluating Prompts): the golden-set discipline built there is exactly the gate you should apply to a fine-tune or a model swap, not just a prompt edit — the infrastructure is the same, only the artifact under test changes.
- If you're evaluating whether a task has crossed into "fine-tune territory," look for case studies or vendor writeups on when fine-tuning outperformed prompting for a comparable task shape (classification, style transfer, narrow high-volume tasks are the most commonly cited candidates) — treat specific numbers in any such source skeptically and re-verify against your own eval before trusting them for a production decision.

## Check yourself

1. A support-bot's answers about your product are confidently wrong for anything shipped in the last two months. Is this a knowledge gap, a behavior gap, or a capability gap — and which lever addresses it?
2. Why is fine-tuning generally a poor way to teach a model new facts, compared to RAG?
3. Your prompt was carefully tuned and tested against one model. Your team is considering switching to a different model for cost reasons. What must happen before you trust the prompt in production on the new model?
4. Name two costs of fine-tuning beyond the training run itself that make it a heavier lever than prompting.
5. A task currently runs 50 times a day with requirements still changing weekly. Should you fine-tune it? Why or why not, and what would change your answer?

<details><summary>Answers</summary>

1. Knowledge gap — the model lacks facts about recent changes. RAG is the fix: retrieve current product documentation at query time rather than relying on facts frozen at training time (or written into a static prompt that will also go stale).
2. Fine-tuning teaches patterns of behavior via gradient updates on examples; it doesn't give you an auditable, individually-updatable store of facts. A single price change would require re-training (or at least re-validating) the whole fine-tune, whereas a retrieval index just needs one document updated. Fine-tuned "knowledge" is also harder to trace and correct than a retrieved document you can inspect directly.
3. Re-run the golden set (lesson 8) against the new model before trusting it in production. Prompts are not portable — techniques and phrasing tuned for one model's quirks can perform differently, sometimes worse, on another model or even a new version of the same model family.
4. Any two of: data cost (needs a representative labeled dataset), maintenance cost (re-training when the base model changes/deprecates), iteration cost (training-and-eval cycle is much slower than a text edit), opacity cost (harder to trace why a fine-tuned model produced a given output than to read a prompt).
5. No — low volume (50/day) doesn't offset fine-tuning's data, training, and iteration overhead, and weekly-shifting requirements mean you'd be re-training constantly, losing the fast iteration loop that prompting gives you for free. Keep tuning the prompt. This would change if volume grew substantially and the requirements stabilized — at that point the economics flip toward fine-tuning.

</details>

## TL;DR

- Prompting, RAG, fine-tuning, and changing the model are four distinct levers that intervene at different points — input text, retrieved context, model weights, and the reasoning engine itself.
- Diagnose before you pick a lever: a **knowledge gap** (missing/changing facts) points to RAG; a **behavior gap** (right knowledge, wrong format/tone/consistency) points to prompting or fine-tuning depending on volume and stability; a **capability gap** points to changing the model.
- Fine-tuning is the most expensive lever — real data, maintenance, iteration-speed, and opacity costs — so reserve it for high-volume, stable, behavior-shaped problems, not as a default upgrade from prompting.
- RAG is not just "bigger few-shot" — it introduces a new failure surface (retrieval quality) that prompt engineering alone can't fix; diagnose whether a bad answer came from a bad prompt or bad retrieval before touching the prompt.
- Fine-tuning is a poor tool for injecting facts; it teaches patterns, not an auditable, updatable knowledge store — use RAG for that.
- Prompts are not portable across models or model versions — re-validate against the golden set whenever the underlying model changes.
- Always try the cheapest lever (prompting) first; it's fast to test and calibrates how much the more expensive levers actually need to buy you.
- Every lever choice has a shelf life — volume and requirement stability change over time, so the right lever today may not be the right lever in six months.
- Whatever lever you pull, gate it through the same golden-set regression test used for prompt changes (lesson 8) — a fine-tune or model swap is a deploy too.
- Mastery isn't knowing every prompting trick — it's knowing when to stop tuning strings and reach for a different tool, and documenting why you rejected the other options.
