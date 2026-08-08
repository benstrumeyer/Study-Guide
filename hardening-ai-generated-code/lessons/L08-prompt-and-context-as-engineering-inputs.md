# Rung 8 — Prompt and Context as Engineering Inputs

> **Every defect you catch downstream was a decision you could have made upstream.**

**Tier:** Advanced  ·  **Lesson handle:** Take a task whose first generation needed heavy hardening, redo it as an input-design exercise — write the improved spec and assemble the context, regenerate, compare the hardening burden before vs. after, then extract the durable part into a committed context file and note which defect classes it now prevents at the source versus which still require review.

---

## Intuition

Picture two ways of ordering a custom suit. In the first, you walk in, say "make me a suit," and leave. The tailor guesses your size, your taste, your budget, the occasion. You come back for three rounds of alterations — take in the waist, shorten the sleeves, this fabric isn't right for summer. Each alteration is a hardening pass: you're fixing what the tailor couldn't have known because you never told them.

In the second, you walk in with your measurements, three reference photos, the event you're wearing it to, and a note that says "no double-breasted, budget caps at X." The tailor still might miss something — that's what the fitting is for — but the first cut is close, and the alterations that remain are the ones that genuinely required judgment, not the ones that were simply never specified.

Every rung before this one taught you to be a better alterations tailor: catch the wrong seam, harden the loose thread, notice when the fabric doesn't match the system. This rung asks a different question: what if you gave better measurements in the first place? Most of what you've been laboriously catching — the wrong layer, the missing edge case, the foreign convention, the insecure default — is not random. It is a predictable consequence of an underspecified prompt and an impoverished context window. Both of those are things you control, before a single token of code gets generated.

This is the move from hardening as a downstream activity to hardening as a design input. You don't stop reviewing — nothing in this rung reduces your obligation to check the output. But you shift some of your effort earlier, where it's cheaper, and where fixing it once fixes it for everyone who reuses the same input.

---

## What's Actually Happening

### The prompt is a specification, and specifications have a quality bar

A vague ask ("add rate limiting to the API") and a real specification ("add per-user rate limiting to `POST /orders`, 100 requests per minute, sliding window, return 429 with a `Retry-After` header, must not affect the `/health` endpoint, use the existing `RateLimiter` interface in `lib/limits.ts` rather than a new dependency") are not the same input wearing different clothes. They produce categorically different first drafts. The vague ask forces the model to guess at every decision you didn't make — which endpoint, what window algorithm, what response shape, what to do about existing code that already does something similar. Every guess is a chance for the output to diverge from what you actually needed, and every divergence is a hardening pass you'll have to run later.

Treat the prompt the way you'd treat a ticket you're about to hand to a competent contractor you've never met: they will do exactly what it says, not what you meant. Requirements, edge cases that matter, invariants that must hold, explicit constraints. If you wouldn't ship a ticket that vague to a human engineer, don't ship it to the model either.

### Context is the difference between average output and your output

A model with no context produces the statistically average solution to your prompt — reasonable, generic, and shaped by everything else on the internet rather than by your codebase. Feed it the neighboring code, the interface it needs to implement, the conventions file, one or two examples of "how we do this here," and its output has your patterns to imitate instead of the internet's. This is not a nice-to-have; it is the single highest-leverage lever available to you, because it converts a blank-page generation into a fill-in-the-blank generation constrained by real, local precedent.

The failure mode to recognize: an engineer who complains that "the AI keeps writing code that doesn't fit our style" while pasting in a bare function signature and nothing else. The model isn't wrong to produce generic output — it was given a generic input. Context isn't something the model should infer; it's something you supply.

### Push into the input what the model can reliably follow; keep for review what it can't

Not everything belongs in the prompt, and not everything can be delegated to a spec. The dividing line is reliability. A concrete, checkable constraint — "return the existing `Result<T, E>` type," "no new dependencies," "must be idempotent under retry" — is something a model can follow consistently when told, and stating it up front prevents the violation for free. A judgment call — is this actually secure against this threat model? does this genuinely fit the surrounding architecture, or does it just compile? — is not something you can offload by writing a better sentence. That stays in your review, exactly as rungs 1 through 7 taught you, no matter how good the input was.

The mistake in both directions is costly. Under-specifying and hoping review catches everything means you re-litigate the same class of defect on every single generation — expensive, and it doesn't scale past you. Over-trusting a well-crafted prompt and skipping review means the judgment calls that were never going to be solved by better wording slip through unexamined. The skill is sorting correctly, every time: this constraint goes in the input, this concern stays in the review.

### The durable parts of context are engineering assets, not chat scrollback

A prompt you type once, use once, and forget is a wasted opportunity. If the constraint you just wrote applies to every handler in this codebase, not just this one, it belongs in a file — a conventions doc, an architecture note, a "how we write a handler here" example — that lives in the repository, gets reviewed like any other artifact, and gets loaded automatically for the next person's session, human or agent. The moment context lives only in one engineer's head or one chat transcript, every other engineer (and every other session) re-derives it from scratch, re-triggers the same defect class, and re-does the hardening work you already paid for once.

This is the same instinct that produces a linter config instead of a comment in a PR review, or a shared test fixture instead of a copy-pasted setup block. Context engineering done well looks exactly like that: versioned, reviewed, shared, and boring in the best sense.

```markdown
## Handler conventions (load this file before generating a handler)
- Return the existing `Result<T, E>` type — never throw
- No new HTTP client dependencies — use `lib/http.ts`
- All handlers must be idempotent under retry
- See `handlers/createOrder.ts` for the canonical shape
```

*A committed file like this is loaded automatically for every future session — the constraint gets stated once and applies to every generation after it, not just this one.*

### When output is wrong, the first question is about the input, not the code

The reflex when generated code is wrong is to fix the code. The staff-level reflex is to first ask: what was missing from the spec or the context that made this the model's best guess? Sometimes the answer really is "nothing was missing, this needed judgment" — and then you fix the code and move on, because that class of error was never going to be prevented at the input layer. But often the honest answer is "I never told it about the existing retry wrapper" or "I didn't say idempotence was required" — and in that case, fixing only the code fixes this one instance while leaving the input defective for the next ten generations that hit the same gap.

### Spec-driven iteration is a loop, not a one-shot

Good input design is not "write the perfect prompt once." It's regenerate, compare, and refine: write the improved spec, assemble the context, generate, and look at what's still wrong. If the hardening burden dropped, the input change earned its keep — keep it, and if it's durable, commit it. If the same defect class survived, the input wasn't the actual gap; go back to what you know about that failure mode (rungs 1–7) and treat it as a review problem instead of chasing a prompt that will never fully close it.

### The hardening burden is a measurable signal, not a vibe

"That prompt worked better" is a feeling. "That prompt produced two hardening fixes instead of six, and one of the two was a judgment call no spec could have caught" is a measurement. Once you start counting what you had to fix after each generation — and, crucially, sorting each fix into "an input gap" versus "a judgment call" — you get a real signal for whether your input design is improving over time, and a real argument for why a context file is worth committing. Teams that skip this step tend to either over-invest in prompt-perfecting (chasing judgment-call defects that no spec will ever prevent) or under-invest in it (re-eating the same preventable defect on every task because nobody ever counted it). Track it for a handful of tasks and the pattern becomes obvious fast.

---

## The Workflow (copy this)

1. **Name the task and its current failure mode.** What did you ask for, and what specifically had to be hardened afterward? Be concrete — "missing null check on line 40" is useful, "it wasn't quite right" is not.

2. **Write the requirements the prompt never stated.** What does correct output actually need to do? List it as if you were writing acceptance criteria, not a one-line ask.

3. **List the edge cases and invariants explicitly.** What must never happen (data loss, non-idempotent retries, a new dependency)? What must always hold (existing return type, existing error shape)? Write these as constraints, not hopes.

4. **Assemble the context the model needs to imitate your codebase, not the internet's.** The interface to implement, the neighboring file that shows the pattern, the conventions doc if one exists, one worked example.

5. **Regenerate against the new input.** Same task, deliberately better spec and context.

6. **Diff the hardening burden.** What needed fixing this time versus last time? Which defects disappeared because the input now rules them out? Which persisted because they were never an input problem?

7. **Extract the durable, reusable part into a committed file.** If the constraint or example applies beyond this one task, it belongs in the repo — a conventions doc, a context file the team loads by default — not in a chat transcript that evaporates.

8. **Note the boundary you just drew.** Which defect classes are now prevented at the source by the improved input? Which still require output review no matter how good the input gets? Keep both lists — you'll need the second one every time, and the first one tells you the input design worked.

---

## Produce the Artifact

```
## Input-Design Comparison

### Task
- One-sentence description: ________________________________

### Before (original prompt)
- Prompt as originally written: ____________________________
- Context supplied (if any): _______________________________
- Hardening required after generation (list each defect):
  1. ________________________________
  2. ________________________________
  3. ________________________________

### After (redesigned input)
- Improved spec — requirements: ____________________________
- Improved spec — edge cases / invariants: _________________
- Improved spec — explicit constraints: ____________________
- Context assembled (files, interfaces, conventions, examples):
  - ________________________________
  - ________________________________

### Result
- Hardening required after regeneration (list each defect):
  1. ________________________________
  2. ________________________________
- Defect classes eliminated by the input change: ___________
- Defect classes that still require review regardless of input: ___

### Durable extraction
- [ ] Reusable constraint/example committed to: ____________ (file path)
- [ ] Reviewed like any other repo artifact
- [ ] Loaded by default for future sessions on this codebase
```

---

## Pitfalls

**Pitfall 1: Writing a longer prompt instead of a better one**

The tell: your "improved" prompt is three paragraphs of prose restating the task in different words, but it still doesn't name a single concrete constraint, edge case, or invariant. Length went up; specificity didn't.

Fix: every sentence in the spec should be checkable — something you could look at the output and say yes/no it satisfied. If a sentence can't be checked that way, it's flavor text, not a requirement.

---

**Pitfall 2: Supplying context that's stale or contradicts the actual codebase**

The tell: you paste in an example from six months ago, or a convention that used to be true, and the model faithfully imitates a pattern the team has since abandoned. Now you're hardening against a defect you introduced by feeding it the wrong ground truth.

Fix: verify the context you're about to supply is still current before you supply it. Grep for the pattern in the live codebase, don't rely on memory of what it used to look like.

---

**Pitfall 3: Treating input design as a substitute for review, not a complement to it**

The tell: you write an excellent spec, feel confident about it, and skip your usual review pass because "the input was good this time."

Fix: input design reduces the volume and predictability of defects; it does not reduce the need to check for the judgment-level issues — security, real architectural fit, correctness under load — that were never going to be solved by a better sentence. Review every generation as if the input had been mediocre, then notice how much less there is to find.

---

**Pitfall 4: Letting good context live only in your session**

The tell: you assembled exactly the right files and examples for this generation, it worked beautifully, and then it's gone — next week a teammate (or your next session) hits the same task with none of that context and reproduces the exact defects you already solved.

Fix: if the context would help the next person doing a similar task, it's not personal scratchpad material — commit it. That's the whole difference between a one-off good prompt and a context-engineering asset.

---

**Pitfall 5: Overloading the spec with speculative constraints nobody asked for**

The tell: your "improved" spec has grown to include constraints about future extensibility, configurability, or hypothetical use cases that have nothing to do with the actual task — you've smuggled scope creep in under the banner of "being thorough."

Fix: every constraint should trace to a real requirement, edge case, or convention that actually applies to this task. If you can't name why a constraint matters right now, cut it — the same discipline that keeps hand-written code simple applies to specs.

---

**Pitfall 6: Mistaking "the model followed the constraint" for "the constraint was correct"**

The tell: you stated "use the existing `Result` type" and the model dutifully did — but the existing `Result` type was itself a bad fit for this new case, and now the output is compliant with your spec and still wrong.

Fix: the model following your instruction proves the input was clear, not that the input was right. Sanity-check your own constraints against the actual problem before you lock them into the spec — a well-followed bad instruction is still a bad instruction.

---

## Terms Used

- **Specification (spec)**: The concrete, checkable statement of what generated output must do — requirements, edge cases, invariants, and explicit constraints — as distinct from a vague ask that leaves those decisions to the model's guess.

- **Context window**: The material supplied to the model alongside the prompt — neighboring code, interfaces, conventions, examples — that shapes output toward local precedent instead of generic, internet-average patterns.

- **Invariant**: A property that must hold no matter what path the code takes — e.g., "this operation is idempotent under retry" — as opposed to a one-time requirement that applies only to the happy path.

- **Constraint**: An explicit boundary on the solution space — "no new dependencies," "use the existing error type" — that a model can reliably follow once stated, and that therefore belongs in the input rather than being left to review.

- **Context engineering**: The discipline of designing, versioning, and sharing the durable parts of a model's input — conventions docs, architecture notes, worked examples — as reviewed repository assets rather than one-off, per-session chat scrollback.

- **Input-design exercise**: The practice of treating a prompt-and-context pair as an engineering artifact to iterate on — regenerate, compare hardening burden, refine — rather than a single disposable ask.

- **Defect class**: A category of recurring error (missing null check, wrong layer, insecure default) rather than a single instance — the useful unit for asking "does a better input prevent this at the source, or does it always require review?"

---

## Going Deeper

**Read:** Find a piece of committed context in your own codebase — a conventions doc, an `AGENTS.md`, an architecture note meant to be loaded by an assistant. Read it as if you were about to generate code against it. Is every sentence a checkable constraint, or is some of it vague enough that the model would still have to guess? Rewrite one vague section into checkable form.

**Practice:** Take a task where your first generation needed heavy hardening — pull the actual defects you had to fix. Redo the task as an input-design exercise: write the improved spec, assemble the context, regenerate, and compare the hardening burden before vs. after using the artifact template above. Then extract the durable, reusable part into a committed context file, and write down which defect classes it now prevents at the source versus which still require your review no matter what.

**Practice:** Run the same input-design exercise across three unrelated tasks over a week, keeping a running tally of defects sorted into "input gap" vs. "judgment call." At the end, look at the ratio. If most of your defects are input gaps, you have more committed context to write. If most are judgment calls, stop tuning prompts for this class of task and put your energy back into review.

**Bridge to Rung 9:** You've just learned to design better inputs for yourself, one task at a time. The next question is how to make good input — and good output — the default for an entire team, automatically, without every engineer having to rediscover this discipline individually. Rung 9, "Guardrails as Infrastructure," is about automating the catch at machine scale: shared context files and shared guardrails are two halves of the same move — the context file shapes what gets generated, the guardrail catches what still gets through. You've built the first half. Rung 9 builds the second.
