# Grounding & Hallucination Mitigation
> An LLM will produce fluent, confident text whether or not it's true — grounding forces answers to trace back to real sources, and designed refusal is what happens when they can't.

**Tier:** 5/10 - Intermediate — Grounding & Hallucination Mitigation | **Lesson handle:** `grounding-and-hallucination-mitigation`

## Intuition

Picture a very well-read intern who has read almost everything but has no idea what day it is, has never seen your internal wiki, and — critically — has been trained their whole life to always have an answer ready, never to sit in awkward silence. Ask this intern a question and they will answer. If they know the answer, great. If they don't, they will construct something that *sounds* like an answer, using the same fluent, confident voice either way. Nothing in their tone changes when they're guessing versus when they're certain. That's an LLM.

This isn't a bug you patch — it's the mechanism working as designed. A language model is a next-token predictor. It was trained to produce plausible continuations of text, not to produce verified facts, and it has no built-in signal that distinguishes "I recall this precisely" from "this pattern-completes nicely." Both feel the same from the inside, because there is no inside — there's no introspective check the model runs before speaking. This is what "hallucination" means in the LLM sense: fluent, confident, wrong (or unverifiable) output, produced with the same surface qualities as correct output.

You already met the core reframe in Lesson 1: the model's output is untrusted input to whatever consumes it. Hallucination is the special case of that principle applied to *facts*. The model's claims about the world are not trustworthy by default — not because the model is lying, but because it was never wired to only say true things. Your job as the engineer is to build the scaffolding that makes true things more likely to come out, makes false things detectable, and makes "I don't know" an acceptable, even celebrated, output.

Two moves do almost all the work: **grounding** (make the model answer from retrieved, citable material instead of from memory) and **designed refusal** (make "I don't know" a legitimate, engineered output state instead of an embarrassing failure the model tries to avoid). Everything else in this lesson — citations, faithfulness checks, refusal thresholds — is scaffolding around those two moves.

## What's actually happening

### Why models hallucinate

A model's parameters encode statistical regularities from training data, not a queryable fact database. When you ask "what's our refund policy for enterprise customers," a model with no access to your actual policy doesn't fail loudly — it produces the most *statistically plausible* refund-policy-shaped text given everything else it has seen about refund policies in general. It's not retrieving a wrong fact; it's generating a plausible-sounding fact-shaped thing. That is a categorically different failure than a database returning a stale row, and it needs a categorically different fix.

Three common triggers worth naming:
- **Knowledge gaps.** The information genuinely isn't in the training data — it's proprietary, post-cutoff, or too obscure. The model fills the gap anyway because filling gaps is what it does.
- **Long-tail specifics.** Names, dates, citations, version numbers, exact figures — anything with high entropy and low training frequency. The model has seen the *shape* of a citation thousands of times and will produce a well-formed but fabricated one.
- **Sycophantic drift.** The model tracks conversational momentum and tends toward answers that fit the user's apparent expectation, especially under a leading question ("isn't it true that X caused Y?"). This nudges it toward confirming rather than correcting.

### Grounding: give the model something real to stand on

Grounding means the model's answer is constrained to originate from retrieved, verifiable material rather than from parametric memory alone. The dominant pattern is retrieval-augmented generation (RAG): before generating, you retrieve relevant passages from a trusted corpus (your docs, your database, a search index) and put them in the context window, then instruct the model to answer *using only* that retrieved material.

Grounding doesn't eliminate hallucination — it changes what kind of hallucination you're fighting. Ungrounded, the model can fabricate facts wholesale. Grounded, the model can still misread, over-generalize, or blend the retrieved passages into something the sources don't quite say. That's a smaller, more contained failure mode, but it's not zero, which is why grounding pairs with citations and faithfulness checking rather than replacing them.

Grounding quality depends on retrieval quality — this is the classic garbage-in-garbage-out problem one layer up. If your retrieval returns the wrong passages, the model will ground itself faithfully in the wrong information and answer confidently wrong anyway. Retrieval tuning (chunking strategy, embedding quality, reranking, recall vs. precision tradeoffs) is its own deep discipline and out of scope here, but the causal chain matters: bad retrieval poisons even a perfectly faithful model.

### Citations: making the grounding checkable

A citation is a pointer from a claim in the model's output back to the specific source passage that supports it. Citations serve two audiences at once: the end user, who can click through and verify a claim before acting on it, and you, the engineer, who can programmatically check whether a cited passage actually supports the claim being attributed to it.

The engineering-relevant distinction is between citations that are *structurally enforced* and citations that are *just more generated text*. If you ask the model to "cite your sources" in a free-text answer, you get free-text citations — which the model can hallucinate exactly as easily as it hallucinates anything else. A fabricated citation is arguably worse than no citation, because it borrows the credibility of a real source without the substance. The fix is to make the citation mechanism structural: require the model to emit output that references retrieved-chunk IDs from the actual retrieval set (not prose it invents), and validate at the code layer that every cited ID exists in what was actually retrieved for this query. This is the same "structured output plus validation that fails closed" move from Lesson 4, applied specifically to citations.

> **Common misconception:** "The answer has a citation, so it's grounded." A citation only proves the model *pointed at* a source — it doesn't prove the source *says* what the model claims. Citation presence is necessary but not sufficient; you still need faithfulness checking (below) or human spot-checks to confirm the pointed-to passage actually supports the claim.

### Faithfulness vs. correctness — two different questions

These get conflated constantly and they are not the same axis:

- **Faithfulness** asks: does the output accurately represent what the retrieved/provided source material says? This is checkable by comparing the output against the sources, with no outside knowledge required. A model can be perfectly faithful to a source that is itself wrong.
- **Correctness** asks: is the output actually true, out in the world? This requires knowledge of ground truth independent of whatever was retrieved.

A model can be faithful and wrong (it accurately summarized a source document that itself contained an error). A model can be unfaithful and accidentally right (it ignored the retrieved passages and, coincidentally, its parametric-memory answer happened to be correct). For production guardrail purposes, faithfulness is the metric you can actually build automated checks for, because it's a closed comparison — output against source, no external oracle needed. Correctness is what you actually want, but verifying it in general requires exactly the kind of ground-truth-checking infrastructure (subject-matter review, external fact databases) that doesn't scale to every request. So the practical engineering move is: optimize hard for faithfulness (automatable, gates release), and treat correctness as something you improve indirectly — by choosing trustworthy sources for retrieval, keeping them current, and routing high-stakes claims to human review — rather than something you check directly on every response.

### Designed refusal: "I don't know" as an engineered feature

Left alone, a model will not volunteer uncertainty — its training rewards a confident-sounding completion over an honest non-answer, because a plausible-sounding wrong answer often *looks* like better training data than an "I don't know," unless the training process specifically corrected for that. Designed refusal is the deliberate engineering of a path where, when grounding fails or confidence is low, the system produces a graceful "I don't have enough information to answer that" instead of confabulating.

This is not something you get by asking nicely once in the system prompt ("please say you don't know if you're unsure") — that's a soft nudge the model can and will drift away from under pressure, long context, or an insistent user. Designed refusal is a *system-level* behavior with multiple levers:

- **Retrieval-confidence gating.** If retrieval returns nothing above a relevance threshold, refuse (or ask a clarifying question) before generation even runs, rather than letting the model generate freely against an empty or weak context.
- **Prompted refusal criteria.** Explicit instructions that specify *when* to refuse, not just that refusal is allowed — e.g., "if the retrieved passages don't directly answer the question, say so; do not use outside knowledge."
- **Output-side faithfulness checks.** After generation, verify the claims against the retrieved sources (a second pass, a smaller classifier, or a rule-based check) and route to a refusal/fallback response if the check fails, rather than shipping the ungrounded answer.
- **Calibrated confidence signaling.** Where feasible, surface uncertainty to the user ("this answer is based on limited information") rather than presenting all answers with identical confident affect.

The mindset shift is the whole lesson: refusal is not a failure state to be minimized to zero. A well-calibrated system that refuses 8% of the time because it genuinely doesn't have grounding for those questions is *safer and more trustworthy* than a system that answers 100% of the time and is wrong on an unknown fraction of that 100%. Silence, done deliberately, beats confident fabrication every time — the entire discipline in this lesson exists to make that trade real instead of aspirational.

```mermaid
flowchart TD
    A[User question] --> B[Retrieve passages]
    B --> C{Relevant passages found above threshold?}
    C -->|No| D[Refuse / ask clarifying question]
    C -->|Yes| E[Generate answer grounded in retrieved passages, with citations]
    E --> F{Faithfulness check: does output match cited sources?}
    F -->|Fails| D
    F -->|Passes| G[Return answer + citations to user]
```
**Retrieval and faithfulness are gates, not suggestions — either one failing should route to refusal, not to a best-effort answer.**

## The workflow (copy this)

1. **Constrain the source of truth.** Identify the trusted corpus (docs, database, knowledge base) the model is allowed to answer from. If the question falls outside that corpus, that's a refusal case, not a "let the model use its training data" case.
2. **Retrieve before generating.** Run retrieval against the trusted corpus. Capture what came back and its relevance scores — you'll need both for the next two steps.
3. **Gate on retrieval confidence.** If nothing relevant surfaced (empty results, or top results below a relevance threshold you've tuned for your domain), skip generation and return a refusal or clarifying question immediately.
4. **Generate with hard grounding instructions and structured citations.** Instruct the model to answer *only* from the retrieved passages and to emit citations as structured references to specific retrieved-chunk IDs — not as free-text source names it can invent.
5. **Validate citations exist in the retrieval set.** At the code layer, confirm every cited ID is actually a passage that was retrieved for this query. Reject/regenerate if the model cited something outside that set (this is Lesson 4's fail-closed validation applied to citations specifically).
6. **Run a faithfulness check on the claims.** Compare the generated claims against the cited passages — this can be a smaller classifier model, a rule-based overlap check, or (for high-stakes flows) a second LLM pass explicitly prompted to judge entailment. If claims aren't supported by their citations, route to refusal rather than shipping.
7. **Surface refusal as a normal, first-class UI state.** Design the "I don't have enough information" response to look intentional and helpful (suggest what to search instead, offer to escalate to a human), not like an error page — this keeps users trusting the system on the answers it *does* give.
8. **Log the full chain for every response** — query, retrieved passages, generated answer, faithfulness verdict — so failures are debuggable after the fact. (You'll build this out fully in Lesson 9.)

## Produce the artifact

Take one real (or realistic) Q&A feature you're building or maintaining that answers questions from a knowledge source — a support bot, an internal docs assistant, a search-with-answers feature. Write a one-page **Grounding & Refusal Spec** covering:

1. **Source of truth.** What corpus is this allowed to answer from? What's explicitly out of scope?
2. **Retrieval confidence gate.** What's the relevance threshold below which you refuse instead of generating? How did you pick it (or how will you tune it)?
3. **Citation mechanism.** Structured (chunk-ID references, code-validated) or free-text? If free-text today, what's the plan to make it structured?
4. **Faithfulness check.** What checks the generated claims against the cited sources, and what happens when the check fails?
5. **Refusal UX.** What does the user actually see when the system refuses? Sketch the copy.
6. **Faithfulness vs. correctness note.** One sentence acknowledging what your faithfulness check *can't* catch (i.e., a faithful summary of a wrong source) and what your mitigation is for that (source curation, human review, currency checks).

This is deliberately short — the point is forcing yourself to answer each question concretely for a real system, not to produce a long document.

## Pitfalls

- **Treating RAG as a hallucination cure-all.** Retrieval reduces hallucination about facts *in the corpus*; it does nothing for the model ignoring the corpus and answering from memory anyway, or for misreading what's retrieved. You still need faithfulness checking on top.
- **Free-text citations.** Letting the model generate citation text ("according to the Q3 report...") without validating that citation against an actual retrieved passage is asking the model to hallucinate a *second* time, now with a veneer of authority.
- **No retrieval-confidence floor.** Generating an answer regardless of how weak the retrieval results were. Weak retrieval plus a model that's been told to "always be helpful" is a hallucination generator.
- **Confusing "it cited a source" with "it's correct."** As covered above — faithfulness to a source is not the same as truth. Don't let citation presence become a rubber stamp in your own QA process.
- **Punishing refusal in evaluation.** If your eval harness or your team's informal sense of "good answer" scores every refusal as a failure, you will optimize the system straight back into confident fabrication. Refusal on genuinely ungrounded questions should score as a *correct* response, not a miss.
- **Soft-prompted refusal only.** Relying on "please admit when you don't know" in the system prompt with no retrieval gate or faithfulness check behind it. This degrades under long conversations, adversarial pressure, or just distribution shift in question types.
- **No currency check on the source corpus.** A faithfulness check confirms the model matches its sources — it says nothing about whether those sources are still accurate. A perfectly faithful answer sourced from a stale doc is still a wrong answer delivered with confidence.
- **Treating this as a solved, one-time build.** Retrieval quality drifts as your corpus grows and changes; refusal thresholds that were right at launch may be too strict or too loose six months later. This needs monitoring, not a single ship-and-forget pass (more in Lesson 9).

## Terms used

- **Hallucination** — fluent, confident model output that is factually wrong or unverifiable, produced with the same surface qualities as correct output.
- **Grounding** — constraining a model's answer to originate from retrieved, verifiable source material rather than from parametric (trained-in) memory alone.
- **Retrieval-augmented generation (RAG)** — the pattern of retrieving relevant passages from a trusted corpus and injecting them into the model's context before generation.
- **Parametric memory** — knowledge implicitly encoded in a model's trained weights, as opposed to knowledge supplied at inference time via retrieval or context.
- **Citation** — a pointer from a specific claim in the output back to the source passage that supports it; strongest when structurally enforced against the actual retrieval set rather than freely generated.
- **Faithfulness** — whether an output accurately represents the source material it was grounded in; checkable by comparing output to source alone.
- **Correctness** — whether an output is true in the world; requires an external ground-truth check beyond the immediate source material.
- **Designed refusal** — a deliberately engineered system behavior where the model declines to answer (or asks for clarification) when grounding or confidence is insufficient, rather than defaulting to confabulation.
- **Retrieval-confidence gating** — refusing or deferring generation when retrieval results fall below a relevance threshold, rather than letting the model generate against weak or absent context.
- **Sycophantic drift** — a model's tendency to shift its answer toward what it infers the user wants to hear, especially under leading or insistent questioning.

## Going deeper

- OWASP Top 10 for LLM Applications, OWASP Foundation — the canon reference for this whole guide; the "excessive agency" and misinformation-adjacent entries connect to the refusal and grounding material here.
- Retrieval quality (chunking, embeddings, reranking, recall/precision tuning) is its own deep well — this lesson treats retrieval as a trusted input and focuses on what happens once retrieval has run; go deeper there if grounding failures in your system trace back to bad retrieval rather than bad generation.
- Entailment and natural-language-inference (NLI) models are the standard building block for automated faithfulness checking — worth a look if you're building a faithfulness check from scratch rather than using an off-the-shelf eval framework.
- Lesson 4 (Output Validation & Schema Enforcement) is the direct prerequisite for the citation-validation step in this lesson — structured citations are just structured output with a specific schema.
- Lesson 9 (Logging, Audit & Red-Teaming) covers turning refusal and faithfulness failures into durable regression evals over time, rather than one-off checks.

## Check yourself

<details>
<summary>Q1. A model hallucinating a fact — is that the model malfunctioning, or working as designed? Why does that distinction matter for how you fix it?</summary>

It's working as designed. The model is a next-token predictor optimized for plausible continuations, not a fact-retrieval system, and it has no internal signal distinguishing recalled fact from pattern-completed guess. This matters because it means you can't "fix" hallucination by asking the model to try harder or be more careful — you have to build external scaffolding (retrieval, validation, refusal gates) that constrains what it can say and catches it when it drifts, rather than trusting it to self-correct.
</details>

<details>
<summary>Q2. What's the difference between faithfulness and correctness, and why does it matter that faithfulness is the one you can automate?</summary>

Faithfulness asks whether the output accurately represents the retrieved source material — checkable by comparing output to source with no outside knowledge needed. Correctness asks whether the output is actually true in the world — requiring an external ground-truth check. It matters because faithfulness is the metric you can build automated, closed-loop checks for and gate releases on; correctness has to be pursued indirectly (trustworthy, current sources; human review for high stakes) since you can't automate "is this true" for arbitrary claims at scale.
</details>

<details>
<summary>Q3. Why is a free-text, model-generated citation potentially worse than no citation at all?</summary>

A free-text citation is just more generated text — the model can fabricate a citation exactly as easily as it fabricates any other fact, producing a well-formed but nonexistent source reference. This is worse than no citation because it borrows the credibility signal of "this is sourced" without the substance, making a user (or a downstream reviewer) more likely to trust an ungrounded claim than if it had been presented with no citation at all.
</details>

<details>
<summary>Q4. Why is "refuse to answer" something you should engineer deliberately, rather than something you try to minimize to zero?</summary>

Because a model left to its own tendencies will not volunteer uncertainty — it's biased toward always producing a confident-sounding completion. A system that refuses on the fraction of questions it genuinely can't ground is more trustworthy than one that answers everything and is silently wrong some unknown percentage of the time. Refusal needs to be a deliberate, engineered path (retrieval-confidence gates, prompted criteria, faithfulness checks) and a first-class UX state, not an embarrassment to be prompted away — otherwise you get confident fabrication instead.
</details>

<details>
<summary>Q5. Retrieval-augmented generation is running, and answers now come with citations. Is hallucination solved? What's still missing?</summary>

No. RAG reduces one failure mode (fabricating facts wholesale from parametric memory) but doesn't guarantee the model actually uses the retrieved material faithfully, and citations alone don't prove the cited passage supports the claim unless they're structurally validated against the real retrieval set. What's still missing: citation validation against the actual retrieved chunks, a faithfulness check comparing claims to sources, a retrieval-confidence gate for weak/empty retrieval, and awareness that even a faithful answer can be wrong if the underlying source itself is wrong or stale.
</details>

## TL;DR

- Hallucination isn't a malfunction — it's a next-token predictor doing exactly what it was trained to do, with no built-in signal for "I'm guessing" vs. "I know this."
- Grounding (retrieval-augmented generation) constrains answers to trusted, retrieved sources instead of parametric memory — it reduces but does not eliminate hallucination.
- Citations only count if they're structurally validated against the actual retrieval set; free-text, model-generated citations can be hallucinated just as easily as any other claim.
- Faithfulness (does the output match its sources?) and correctness (is it actually true?) are different axes — faithfulness is automatable and gates release; correctness depends on source quality and human review.
- Gate generation on retrieval confidence: weak or empty retrieval should trigger refusal before generation, not a best-effort answer.
- Designed refusal is an engineered system behavior (retrieval gates, prompted criteria, faithfulness checks) — not a soft prompt nudge that erodes under pressure.
- Refusal should be scored as a correct outcome in eval, not a failure — punishing refusal trains the system back toward confident fabrication.
- A perfectly faithful answer can still be wrong if the source it's grounded in is stale or incorrect — faithfulness checks don't substitute for source curation.
