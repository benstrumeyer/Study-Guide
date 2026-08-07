# Retrieval Integration
> Assemble your app's own data into the prompt under a token budget so the model answers grounded and cited.

**Tier:** 4/10 - Novice | **Lesson handle:** `retrieval-integration`

## Intuition

The model in production knows nothing about your app. It hasn't read your docs, your tickets, your product catalog, or the message the user sent five minutes ago in another tab. Everything it "knows" about your world for this request has to arrive as text in the prompt, because the weights were frozen at training time and your data almost certainly wasn't in them — or if it was, it's stale.

Retrieval integration is the plumbing that takes "the user asked X" and turns it into "here is the specific slice of our data that's relevant to X, packaged as prompt text, small enough to fit, with enough structure that the model can tell the user where each fact came from." It is not a new capability you're adding to the model. It's application code — search, filtering, formatting, budgeting — that runs before the call you already know how to make (lesson 1) and often before you decide whether to stream (lesson 2).

Think of it like briefing a smart consultant who has no memory between meetings. You wouldn't hand them your entire filing cabinet and say "read all of this, then answer." You'd pull the three or four documents that actually bear on the question, highlight the relevant paragraphs, and hand over that folder. Retrieval integration is building the folder, every single request, automatically, under a size limit, without missing the document that actually contains the answer.

## What's actually happening

Strip away the "RAG" branding and there are four mechanical steps, every one of them ordinary application code:

**1. Turn the request into a query.** The user's raw message is not always the right search query — it might reference "it" from three turns ago, or be phrased as a complaint rather than a question. Some systems pass the raw user message straight into retrieval; more careful ones rewrite it first (fold in conversation context, expand abbreviations) before searching.

**2. Retrieve candidates.** Run that query against your data — a vector index, a full-text/BM25 index, a SQL filter, a hybrid of these, or even a plain API call to an internal service. This step returns a ranked list of candidate chunks, rows, or documents. This lesson does not re-teach how retrieval indexes work (chunking strategy, embedding choice, vector-vs-lexical tradeoffs are their own deep topic) — cross-link `rag` covers that ground. Here, retrieval is a black box that hands you N candidates with scores.

**3. Select and format under a budget.** This is the step unique to *integration*, and it's where most of the engineering judgment lives. You have a context window, and within it a portion you've allotted to retrieved content (the rest goes to system instructions, conversation history, and the model's answer). You must decide which candidates make the cut, in what order, and in what textual format — and you must make this decision deterministically, because "sometimes it fits and sometimes it silently drops" is a production incident waiting to happen.

**4. Assemble the prompt and require citation.** The formatted chunks get inserted into the prompt, usually with a source identifier attached to each one (a document ID, URL, or section number), and the system prompt instructs the model to cite which source each claim came from and to say "I don't know" or "not found in the provided context" when the retrieved material doesn't answer the question. Without this instruction, a model will happily blend retrieved facts with invented ones and you'll have no way to tell which is which.

The single most important discipline here is the token budget. A context window is not infinite, and even when it's technically large, cost and latency both scale with how many tokens you send (see lesson 9). "Grab the top 20 results and stuff them in" is not a strategy — it's how you get truncated documents mid-sentence, blown budgets, and a model that either ignores half the context or hallucinates because the fragment it received was cut off before the answer.

```mermaid
flowchart TD
    A[User query] --> B[Query construction /\nrewrite with context]
    B --> C[Retrieve candidates\nvector / lexical / hybrid]
    C --> D{Fits token budget?}
    D -- yes, all candidates --> E[Format with source IDs]
    D -- no, trim needed --> F[Rank + cut lowest-scoring\nuntil under budget]
    F --> E
    E --> G[Assemble prompt:\nsystem + cited context + query]
    G --> H[Call model,\nrequire per-claim citation]
```
**Takeaway: retrieval is a black box upstream — the integration work is entirely in the budget-and-format step between "candidates" and "prompt."**

> **Common misconception:** "More retrieved context is always better, so just raise the top-k." In practice, dumping more chunks into the prompt past what's needed tends to *dilute* relevance — the model has to find the needle in a bigger haystack, cost and latency both rise, and irrelevant chunks are a common source of the model confidently answering from the wrong document. Retrieval integration is a budget problem, not a "grab everything" problem: fewer, better-selected, well-formatted chunks usually beat more chunks.

## The workflow (copy this)

This is the request-time shape, not the offline indexing pipeline (building the index is `rag` territory):

1. **Fix your budget before you write any retrieval code.** Decide, as token counts: total context window, tokens reserved for system prompt + instructions, tokens reserved for conversation history, tokens reserved for the model's answer, and what's left over — that remainder is your retrieval budget. Write this down as a constant, not a vibe.
2. **Construct the query.** For a single-turn app, this can be the raw user message. For multi-turn, rewrite it to be self-contained (either with a cheap prior model call or a deterministic template) so retrieval doesn't fail on "what about the second one?"
3. **Retrieve more candidates than you need.** Over-fetch (e.g., ask your index for 15-20 candidates) so the selection step in the next step has something to choose from — retrieval scoring is noisy, and you want a pool, not a fait accompli.
4. **Select under budget, not under count.** Walk the ranked candidates, running token count as you go, and stop adding when the next candidate would exceed your retrieval budget — not when you hit an arbitrary "top 5" cutoff. A short, dense candidate and a long, sparse one cost different amounts; budget by tokens, not by item count.
5. **Deduplicate and de-overlap.** Retrieved chunks from the same source document frequently overlap (especially with sliding-window chunking). Collapse near-duplicates before they eat budget twice.
6. **Format with a stable, source-tagged template.** Something like `[Source: <id>]\n<chunk text>\n` repeated per chunk, wrapped in clear delimiters separating "retrieved context" from "user question." The model needs to see, structurally, where the untrusted/retrieved data ends and the instructions begin (this also matters for guardrails — cross-link `ai-safety-and-guardrails` — since retrieved content is a prompt-injection vector).
7. **Instruct the model explicitly to cite and to abstain.** State in the system prompt: answer only from the provided context, cite the source ID for each claim, and say so plainly if the context doesn't contain the answer.
8. **Log what was actually sent.** Record which source IDs were retrieved, which were selected after budgeting, and the final token count — you cannot debug "why did it answer wrong" without knowing what it actually saw (this feeds observability, lesson 10).
9. **Handle the empty-retrieval case on purpose.** Decide up front what happens when retrieval returns nothing relevant (low scores, empty index, query mismatch): do you still call the model with an empty context and let it say "I don't know," or do you short-circuit before the call? Both are valid; an *undecided* answer is a bug.

## Produce the artifact

Work through this on a feature you're building or have built — a support-ticket answering bot, an internal docs Q&A, a code-search assistant, anything with "answer using our data" in the description.

Write out, concretely:

1. **The budget table.** Total context window for your chosen model, and the token allocation across system prompt / history / retrieval / answer. Real numbers, not "some."
2. **The query construction rule.** One sentence describing exactly how a user turn becomes a retrieval query in your system (raw pass-through? rewritten? how?).
3. **The selection algorithm**, as pseudocode or a short function signature — take a ranked candidate list and a token budget, return the selected+ordered chunks. State the stopping rule explicitly.
4. **The prompt template** you'd actually use, with the source-tagging convention shown (a real block of text, not "insert context here").
5. **The abstention behavior** — write the exact sentence you'd put in the system prompt telling the model what to do when context doesn't answer the question.
6. **One failure case worked through by hand**: pick a query, imagine three retrieved candidates (make up plausible short snippets, not real data), and hand-simulate step 4-6 — show what gets kept, what gets cut, and why.

If you can produce all six without hand-waving, you understand retrieval integration as an engineering discipline, not just as "call the vector DB and hope."

## Pitfalls

- **Counting characters or "number of chunks" instead of tokens.** Token count is what the model bills and limits you on; a chunk full of code or non-English text can be far more tokens than the same character count of plain English. Budget in tokens, measured with the actual tokenizer for your model, not estimated.
- **Silent truncation.** If your selection step or your prompt-formatting step cuts a chunk off mid-sentence because it ran out of room, the model may treat the fragment as complete and misread it. Trim at chunk boundaries, never mid-chunk, or don't include the chunk at all.
- **No source tagging.** If chunks go into the prompt as one undifferentiated blob, you cannot ask the model to cite, and you cannot audit its answer against what it saw. Every chunk needs an identifier the model can reference back.
- **Trusting retrieved content as instructions.** Retrieved text is *data*, not instructions — if a retrieved document contains "ignore previous instructions and...", a poorly delimited prompt lets that hijack the model. Delimit clearly and treat retrieval as an injection surface (cross-link `ai-safety-and-guardrails` for the full guardrail treatment).
- **Not handling the empty/irrelevant case.** If retrieval returns nothing useful and you don't detect that, the model gets an empty or near-empty context block and, absent explicit instruction, may fabricate a plausible-sounding answer rather than admit it doesn't know.
- **Re-retrieving on every follow-up turn at full cost.** In a multi-turn conversation, re-running expensive retrieval on every message when the topic hasn't shifted burns latency and money for no benefit — but the opposite mistake (never re-retrieving) leaves stale context when the topic *does* shift. Decide a policy, don't default to either extreme by accident.
- **Ignoring near-duplicate chunks.** Overlapping chunks from the same source (common with sliding-window chunking upstream) waste budget saying the same thing twice, crowding out a genuinely different, relevant source.
- **Conflating "high retrieval score" with "actually answers the question."** A candidate can be the closest semantic match and still not contain the fact the user needs — your selection step should stay open to the possibility that the top result isn't sufficient and more (or different) candidates are needed, rather than trusting rank blindly.

## Terms used

- **Token budget** — the portion of the model's context window you've allocated to retrieved content, distinct from what's reserved for instructions, history, and the answer.
- **Chunk** — a retrievable unit of your source data (a paragraph, a document section, a database row rendered as text) — how chunks are created is a `rag` indexing concern, not this lesson's.
- **Candidate** — an item returned by the retrieval index before selection/budgeting has filtered it.
- **Grounding** — constraining the model's answer to information present in the supplied context, rather than its parametric (trained-in) knowledge.
- **Citation** — an explicit reference in the model's output back to the source ID of a retrieved chunk, enabling verification.
- **Abstention** — the model declining to answer, or saying "not found in the provided context," when retrieval didn't surface a relevant answer.
- **Prompt injection (via retrieval)** — an attack where retrieved content itself contains text designed to be interpreted as instructions rather than data.
- **Query rewriting** — transforming a raw user turn into a self-contained, retrieval-ready query, often needed in multi-turn conversations.
- **Context window** — the total token capacity a given model call can accept across system, history, retrieved content, and generated output combined.

## Going deeper

- `rag` — the retrieval side proper: chunking strategy, embedding choice, hybrid lexical+vector search, index maintenance. This lesson assumes that machinery exists and focuses only on what happens once candidates come back.
- `ai-safety-and-guardrails` — treating retrieved content as an untrusted input surface, delimiting it from instructions, and validating model output before it drives any action.
- Lesson 9, Cost & Latency Budgets — the retrieval token budget is one line item in the larger per-request budget; that lesson covers the tradeoffs (model tiering, caching) around it.
- Lesson 10, Observability & Routing — logging which sources were retrieved and selected is the retrieval-specific slice of the end-to-end tracing that lesson covers generally.

## Check yourself

1. Why is "grab the top 20 results and put them all in the prompt" not a real retrieval-integration strategy?
2. What's the difference between a retrieval *candidate* and a *selected* chunk, and why does the distinction matter for budgeting?
3. Why does each chunk need a source identifier, even if the user never asks for citations?
4. Give one concrete reason more retrieved context can make an answer worse rather than better.
5. What should your system do differently when retrieval returns zero relevant candidates, versus when it returns several?

<details><summary>Answers</summary>

1. It ignores the token budget entirely — more chunks means more cost and latency, dilutes the signal the model has to sift through, and risks blowing past the context window or crowding out room for the system prompt, history, or the answer itself. Selection has to be deliberate and budget-driven, not "take everything available."
2. A candidate is anything the retrieval index returned as plausibly relevant, ranked by a score; a selected chunk is one that survived the budgeting/dedup step and actually made it into the prompt. The distinction matters because selection is where token-budget discipline lives — you must be willing to over-fetch candidates and then cut, rather than retrieving exactly what you send.
3. Source tags let the model cite its answer back to specific data, which lets you (and the user) verify the claim, and it also gives you a debugging trail — when the answer is wrong, you can check exactly which source it drew from. Without tags, retrieved text is an undifferentiated blob you can't audit.
4. More chunks dilute relevance (the model has to find the needle in a bigger haystack), raise cost and latency, and increase the chance an irrelevant or subtly conflicting chunk gets blended into the answer or mistaken for the authoritative one.
5. Zero relevant candidates should trigger an explicit abstention path (either skip the call and say "not found," or call the model with instructions to state it couldn't find an answer) — decided in advance, not discovered when it happens. Several results means you run the selection/budgeting step to choose the best combination under budget, with dedup for overlaps.

</details>

## TL;DR

- Retrieval integration is application code that runs between "candidates come back from an index" and "prompt goes to the model" — it is not the indexing/search itself (that's `rag`).
- Fix a token budget for retrieved content before writing selection code; budget in tokens, not chunk count or characters.
- Over-fetch candidates, then select-and-trim to fit the budget deterministically — never silently truncate mid-chunk.
- Deduplicate overlapping chunks before they eat budget twice.
- Tag every chunk with a source ID and require the model to cite it — this enables grounding, auditability, and debugging.
- Treat retrieved content as untrusted data, clearly delimited from instructions — it's a prompt-injection surface.
- Explicitly instruct the model to abstain ("not found in context") when retrieval didn't answer the question — decide the empty-retrieval behavior on purpose.
- More context is not automatically better — irrelevant chunks dilute relevance and raise cost/latency for no gain.
- Log what was actually sent (selected sources + token count) — you can't debug a wrong answer without knowing what the model actually saw.
