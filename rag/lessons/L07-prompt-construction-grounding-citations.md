# Prompt Construction, Grounding, and Citations
> **The last mile of RAG**: Retrieving the right chunks is wasted if the prompt buries or misuses them — placement, budget, and instructions decide whether the model stays grounded.

**Tier:** Advanced  ·  **Lesson handle:** Engineer a context-assembly + prompt layer that orders chunks deliberately, fits a token budget, forces answers to cite their source chunks, and abstains when evidence is missing. Demonstrate it producing a grounded, cited answer AND correctly refusing on an out-of-corpus question.

---

## Intuition

Imagine a law clerk preparing a brief for a judge. The clerk has retrieved fifteen relevant case files from the archive (that was L05 and L06's job). Now comes a different problem: the judge only has two hours to read, and the stack of files is thick. If the most important precedent is buried on page nine, the judge may rule from memory instead of evidence. If the brief gives no footnotes, no one can verify the argument. If the clerk says nothing when a question has no supporting case law, the judge may invent one.

Your RAG prompt layer is that clerk. Its job is not to find evidence — retrieval already did that. Its job is to:

1. **Order the stack** so the best evidence is where the judge actually looks.
2. **Trim the stack** so it fits in the two-hour read window.
3. **Annotate every claim** with a footnote to a specific file.
4. **Say "no supporting case law"** rather than guessing.

Get any one of those four wrong and the retrieved evidence is wasted — or worse, the answer looks authoritative while being wrong.

---

## What's actually happening

### The token budget is a hard constraint, not a guideline

A language model processes a fixed-length context window. As of mid-2026, frontier models advertise very large windows (100k–1M tokens), but three practical facts cut that number down:

- **Cost scales with input tokens.** Stuffing 200k tokens into every query is economically non-trivial at production volume.
- **Latency scales with input tokens.** Time-to-first-token rises with prompt length regardless of model.
- **Long context ≠ perfect recall.** Even with a large window, models do not attend uniformly to all positions. Check current provider documentation for exact window sizes and pricing — they change frequently.

The result: you almost always want a prompt that is smaller than the maximum possible, and you need an explicit strategy to decide what goes in and what does not.

### The lost-in-the-middle effect

Research published by Liu et al. (2023) and confirmed by subsequent work identified a systematic attention bias: LLMs show a U-shaped performance curve over context position. Relevant content placed at the **very beginning** or **very end** of the context is recalled more reliably than content buried in the middle. This effect has been partially mitigated by improvements in positional encoding and training, but it has not been eliminated — as of 2026 it remains a practical concern for prompts with more than a handful of retrieved chunks.

The practical implication: **do not place your most important chunk in the middle of a long context block.** Place high-confidence, high-relevance chunks at the start or the end. Reserve the middle for supporting, lower-confidence evidence.

### Parametric vs. contextual knowledge

A language model has two sources of knowledge available during generation:

- **Parametric knowledge**: facts baked into model weights during training. Always present, cannot be audited, subject to hallucination and cutoff.
- **Contextual knowledge**: text supplied in the current prompt. Inspectable, traceable, overridable.

A RAG prompt's job is to make contextual knowledge dominate. This requires explicit instruction — models do not automatically prefer the context. Without clear directives, a model will blend parametric and contextual knowledge freely, making it impossible to verify which source drove any given claim.

### Citations as a structural contract

A citation is not decoration. It is a structural promise: "this claim can be traced back to this specific chunk of text." Enforcing citations serves three functions:

1. **Auditability**: a human or automated checker can verify the claim against the source.
2. **Hallucination pressure**: the model has to find supporting text before making a claim. If it cannot, citation enforcement gives it a graceful exit ("I don't have evidence for that").
3. **User trust**: readers can click through to the source document and form their own judgment.

### Abstention vs. fabrication

When retrieved chunks do not cover the question, the model faces a fork: fabricate an answer from parametric memory, or abstain. Fabrication is the default behavior without instruction. Abstention must be explicitly licensed and even rewarded via prompt design. The risk runs in both directions — models can also over-abstain, refusing to answer questions that the context *does* support. Calibrating abstention is an active area of research; your prompt instructions are the primary knob.

### Provider-specific grounding affordances

Some providers have built citation infrastructure directly into their APIs. Anthropic's Citations API (released January 2025, generally available) accepts documents in a structured format and returns responses where Claude automatically links generated text back to the specific source sentences it used. Rather than parsing free-text footnotes from the model's output, you receive structured citation objects. This does not eliminate the need for good prompt instructions, but it offloads the extraction and format-enforcement step. Other providers have analogous features under various names — check current documentation.

---

## The workflow (copy this)

This is the standard context-assembly + prompt-construction procedure. Execute it in order for every query.

**Step 1 — Receive reranked chunks**
Take the output of your retrieval + reranking stage (L06): an ordered list of `(chunk_text, source_id, relevance_score)` tuples, most relevant first. Do not re-sort here; the reranker already did that.

**Step 2 — Set your token budget**
Define a hard limit for the context block, for example:

```
total_window  = model's maximum context (check provider docs)
system_prompt = ~300 tokens (measure yours)
user_query    = len(query_tokens)
answer_buffer = ~500 tokens (space for the generated answer)
citation_overhead = ~50 tokens per chunk (for formatting)

context_budget = total_window - system_prompt - user_query - answer_buffer - citation_overhead
```

This is your available space for chunk text. Adjust the answer buffer for your use case — long-form answers need more headroom.

**Step 3 — Pack chunks greedily**
Walk the reranked list from most relevant to least. For each chunk, count its tokens. If it fits in the remaining budget, include it. Stop when the budget is exhausted. This greedy packing preserves relevance rank while respecting the budget.

```python
def pack_chunks(chunks, budget_tokens, tokenizer):
    packed = []
    remaining = budget_tokens
    for chunk in chunks:  # already sorted by relevance, best first
        n = len(tokenizer.encode(chunk["text"]))
        if n <= remaining:
            packed.append(chunk)
            remaining -= n
        # don't skip and try a smaller one — rank order matters
    return packed
```

Note: do not skip a large chunk and try the next smaller one. That scrambles relevance rank, putting lower-confidence evidence above higher-confidence evidence. Accept the cutoff where the budget runs out.

**Step 4 — Assign citation identifiers**
Number each packed chunk sequentially (`[1]`, `[2]`, ...). Store a mapping from number to `(source_id, chunk_text)` for post-processing. These numbers are what the model will use in its answer.

**Step 5 — Order for lost-in-the-middle mitigation**
If you have N chunks, the default greedy pack already puts the most relevant first (position 1). That is correct — it lands in the high-attention zone at the start of the context. If you want to exploit the end-of-context bias too, place the second-most-important chunk last:

```
[Chunk 1 — most relevant]
[Chunk 3 — third most relevant]
[Chunk 4]
...
[Chunk 2 — second most relevant, placed last]
```

This is a secondary optimization. Apply it only if your eval data shows it helps on your specific model and query distribution.

**Step 6 — Deduplicate before formatting**
Before writing the context block, check for near-duplicate chunks (same source document, overlapping text windows). Deduplication prevents the model from citing the same information twice under different numbers, which inflates apparent evidence without adding information. A simple approach: hash each chunk and drop exact duplicates; use character-level n-gram overlap for near-duplicates.

**Step 7 — Format the context block**
Use a consistent, unambiguous structure. XML tags work reliably with models trained on structured input:

```xml
<sources>
  <source id="1" title="Q3 Earnings Report, p.4" doc_id="doc_938">
    Revenue for Q3 2024 was $4.2 billion, up 12% year-over-year.
    Operating margin improved to 18.3% from 16.1% in Q3 2023.
  </source>
  <source id="2" title="CFO Commentary, 2024-10-15" doc_id="doc_941">
    The margin improvement was driven primarily by reduced cloud infrastructure costs
    following the migration to our own data centers completed in August.
  </source>
</sources>
```

The `title` and `doc_id` attributes give the model metadata it can include in citations without you needing to repeat them in the chunk text.

**Step 8 — Write the system prompt**
This is where grounding discipline lives. Be explicit and complete:

```
You are a research assistant. Answer questions using ONLY the sources provided
in the <sources> block. Do not use your general knowledge.

Rules:
1. Every factual claim in your answer must be supported by a specific source.
   Cite it inline using the format [Source N] immediately after the claim.
2. If the sources do not contain enough information to answer the question,
   say: "I don't have enough information in the provided sources to answer this."
   Do not guess or speculate.
3. If sources conflict on a point, acknowledge the conflict explicitly:
   "Source 1 states X, while Source 2 states Y."
4. Do not fabricate citations or reference sources not in the <sources> block.
```

**Step 9 — Assemble the full prompt**

```
[system prompt — rules and role]
[<sources> block — packed, ordered, deduplicated chunks]
[user query]
```

The query goes at the end. This is standard for instruction-following models and places the question in the high-attention end-of-context zone.

**Step 10 — Post-process the output**
Parse citation markers (`[Source N]`) from the model's response. For each marker, look up the source mapping from Step 4 and attach the actual source metadata (title, URL, page number, doc_id) to the answer. This is where you build the footnote block or the "References" section that users see.

```mermaid
sequenceDiagram
    participant App
    participant Packer as Context Packer
    participant LLM
    participant PostProc as Post-processor

    App->>Packer: pack chunks against token budget
    Packer-->>App: packed chunks and citation map
    App->>App: build XML sources block
    App->>LLM: messages.create with system prompt and sources
    LLM-->>App: answer text with inline Source N markers
    App->>PostProc: resolve citations in answer text
    PostProc-->>App: answer with resolved source metadata
```
*The call sequence behind `query_rag`: pack, format, generate, then resolve citation markers back to real source metadata.*

---

## Produce the artifact

Below is a minimal but complete implementation. It demonstrates a grounded, cited answer and a correct abstention. Fill in your retriever and tokenizer; the prompt layer is ready to use.

```python
import anthropic
import tiktoken  # or your model's tokenizer

# --- CONFIG ---
MODEL = "claude-sonnet-4-5"       # check current available model IDs
MAX_WINDOW = 100_000               # verify in provider docs; subject to change
SYSTEM_OVERHEAD = 350              # tokens for system prompt
ANSWER_BUFFER = 600                # tokens reserved for generated answer
CITATION_OVERHEAD_PER_CHUNK = 60   # formatting tags, id attributes, etc.

SYSTEM_PROMPT = """You are a precise research assistant. Answer questions using ONLY \
the sources provided in the <sources> block below.

Rules you must follow without exception:
1. Every factual claim must cite its source inline: [Source N].
2. If the provided sources do not contain sufficient information to answer, respond with:
   "I don't have enough information in the provided sources to answer this question."
3. If two sources conflict, state both: "Source N says X, but Source M says Y."
4. Never use your training knowledge to supplement the sources.
5. Never fabricate a citation or reference a source ID that does not appear in <sources>."""


def count_tokens(text: str) -> int:
    # Use your model's actual tokenizer. tiktoken is an approximation.
    enc = tiktoken.get_encoding("cl100k_base")
    return len(enc.encode(text))


def pack_chunks(ranked_chunks: list[dict], budget: int) -> list[dict]:
    """
    Greedy pack: take chunks in relevance order until budget exhausted.
    ranked_chunks: [{"text": str, "source_id": str, "title": str}, ...]
    """
    packed = []
    remaining = budget
    for chunk in ranked_chunks:
        n = count_tokens(chunk["text"])
        if n <= remaining:
            packed.append(chunk)
            remaining -= n
    return packed


def build_sources_block(packed_chunks: list[dict]) -> tuple[str, dict]:
    """
    Returns the XML sources block and a citation map: {int -> chunk}.
    """
    lines = ["<sources>"]
    citation_map = {}
    for i, chunk in enumerate(packed_chunks, start=1):
        citation_map[i] = chunk
        lines.append(
            f'  <source id="{i}" title="{chunk["title"]}" doc_id="{chunk["source_id"]}">'
        )
        lines.append(f'    {chunk["text"].strip()}')
        lines.append(f'  </source>')
    lines.append("</sources>")
    return "\n".join(lines), citation_map


def build_prompt(query: str, ranked_chunks: list[dict]) -> tuple[str, dict]:
    """
    Full context-assembly pipeline.
    Returns (user_message_with_sources, citation_map).
    """
    query_tokens = count_tokens(query)
    chunk_budget = (
        MAX_WINDOW
        - SYSTEM_OVERHEAD
        - query_tokens
        - ANSWER_BUFFER
        - CITATION_OVERHEAD_PER_CHUNK * len(ranked_chunks)
    )
    chunk_budget = max(chunk_budget, 0)

    packed = pack_chunks(ranked_chunks, chunk_budget)
    sources_block, citation_map = build_sources_block(packed)

    user_message = f"{sources_block}\n\n{query}"
    return user_message, citation_map


def query_rag(query: str, ranked_chunks: list[dict]) -> dict:
    """
    End-to-end: assemble prompt, call model, return answer + citations.
    """
    client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY from env

    user_message, citation_map = build_prompt(query, ranked_chunks)

    response = client.messages.create(
        model=MODEL,
        max_tokens=ANSWER_BUFFER,
        system=SYSTEM_PROMPT,
        messages=[{"role": "user", "content": user_message}],
    )

    answer_text = response.content[0].text

    # Resolve citations in the answer to real source metadata
    import re
    cited_ids = [int(m) for m in re.findall(r'\[Source (\d+)\]', answer_text)]
    resolved = {
        i: {
            "title": citation_map[i]["title"],
            "source_id": citation_map[i]["source_id"],
        }
        for i in cited_ids
        if i in citation_map
    }

    return {
        "answer": answer_text,
        "citations": resolved,
        "chunks_used": len(citation_map),
        "chunks_retrieved": len(ranked_chunks),
    }


# --- DEMO ---

# Simulated reranked chunks (in practice, from your retriever + reranker)
CHUNKS_IN_CORPUS = [
    {
        "text": "The Acme Series B round closed at $42 million in March 2024, led by Sequoia Capital.",
        "source_id": "doc_001",
        "title": "Acme Inc. Press Release, 2024-03-15",
    },
    {
        "text": "CEO Jane Smith stated the funds will be used for international expansion into Europe and Southeast Asia.",
        "source_id": "doc_001",
        "title": "Acme Inc. Press Release, 2024-03-15",
    },
    {
        "text": "Acme's annual recurring revenue reached $8 million at the time of the Series B close.",
        "source_id": "doc_002",
        "title": "TechCrunch coverage, 2024-03-16",
    },
]

# --- Test 1: Question the corpus can answer ---
print("=== GROUNDED ANSWER ===")
result = query_rag(
    query="How much did Acme raise in their Series B and what will the money be used for?",
    ranked_chunks=CHUNKS_IN_CORPUS,
)
print(result["answer"])
print("\nResolved citations:", result["citations"])

# --- Test 2: Question the corpus cannot answer ---
print("\n=== ABSTENTION ===")
result = query_rag(
    query="Who are Acme's largest enterprise customers?",
    ranked_chunks=CHUNKS_IN_CORPUS,
)
print(result["answer"])
# Expected: "I don't have enough information in the provided sources to answer this question."
```

**Expected output — Test 1:**
```
Acme raised $42 million in their Series B round, which closed in March 2024 and was led by
Sequoia Capital [Source 1]. The CEO, Jane Smith, stated that the funds will be directed toward
international expansion into Europe and Southeast Asia [Source 2].

Resolved citations: {
  1: {"title": "Acme Inc. Press Release, 2024-03-15", "source_id": "doc_001"},
  2: {"title": "Acme Inc. Press Release, 2024-03-15", "source_id": "doc_001"}
}
```

**Expected output — Test 2:**
```
I don't have enough information in the provided sources to answer this question.
```

---

### Using Anthropic's Citations API (alternative approach)

If you are on the Anthropic API, you can use the native Citations feature instead of parsing citation markers from free text. The API accepts documents in a structured format and returns citation objects that link generated text spans directly to source sentence spans. This is more robust than regex parsing and handles edge cases like partial quotes. See the [Anthropic Citations API documentation](https://www.anthropic.com/news/introducing-citations-api) for the current request format — the interface is stable but details evolve.

The trade-off: Citations API ties you to Anthropic's implementation. The manual approach above is provider-agnostic. For most production systems on Anthropic, the native API is preferable.

---

## Pitfalls

**Pitfall 1: Dumping all chunks without a budget**
Symptom: you send every retrieved chunk and wonder why the answer quality degrades at scale.
Fix: enforce a token budget at assembly time. Greedy pack in relevance order and stop at the limit. Never send "as many chunks as fit" without measuring — measure explicitly.

**Pitfall 2: Sorting chunks by relevance score in the final prompt**
Symptom: you pass chunks to the model ordered by cosine similarity, and coherence suffers when chunks from the same document appear non-sequentially.
Fix: pack in relevance order (to decide *which* chunks to include), but within chunks from the same source document, restore their original document order. The reader — model or human — processes narrative text better in its original sequence.

**Pitfall 3: No explicit instruction to abstain**
Symptom: the model answers questions that have no supporting evidence by drawing on parametric knowledge.
Fix: add a concrete abstention instruction and an exact phrase the model should use. Make the phrase distinctive enough to detect programmatically so downstream systems can route "I don't know" responses to a fallback path (escalation, human review, etc.).

**Pitfall 4: Underspecified citation format**
Symptom: the model sometimes writes `[1]`, sometimes `(Source 1)`, sometimes `per document 1`, and your post-processing regex misses half of them.
Fix: show one concrete example of the expected format in the system prompt. Models follow examples more reliably than abstract rules.

**Pitfall 5: Ignoring conflicting sources**
Symptom: two chunks assert different values for the same fact (for example, two earnings report versions with different revenue figures). The model picks one silently.
Fix: instruct the model to surface conflicts explicitly. Add a rule: "If two sources disagree on a fact, state both and note the conflict." In your knowledge base, label documents by version or date so the model has metadata to reason over.

**Pitfall 6: Citation without verification**
Symptom: the model outputs `[Source 3]` for a claim, but Source 3 does not actually say what the claim asserts. The citation is present but wrong.
Fix: this is the grounding failure problem addressed in L09. At the prompt level, you can partially mitigate it by instructing the model to quote briefly from the source alongside the citation: `"Revenue grew 12% [Source 1, 'Revenue...up 12% year-over-year']."` Short inline quotes are harder to fabricate than bare citation markers.

**Pitfall 7: Putting the query in the middle of the context block**
Symptom: you sandwich the user question between chunks, and the model loses track of what it is actually answering.
Fix: always put the query last (or first, for some model families — test this). The standard pattern for instruction-following models is system → sources → query.

**Pitfall 8: Not deduplicating chunks**
Symptom: overlapping text windows from the same document appear as two separate "sources," and the model cites both as independent evidence for the same claim, inflating apparent support.
Fix: hash-deduplicate exact chunks before packing. For near-duplicates (high character n-gram overlap), keep only the longer or more contextually complete one.

**Pitfall 9: Over-abstention from overly strict instructions**
Symptom: the model refuses to answer questions that the sources clearly support, citing lack of evidence.
Fix: calibrate the abstention instruction with examples of what counts as sufficient evidence. "Answer if you can derive the answer from the sources, even if the sources don't use the exact words in the question" is often more useful than "Answer only if the sources directly state the answer."

---

## Terms used

**Token budget**: The maximum number of tokens allocated to the retrieved context block within a prompt, computed by subtracting system prompt, query, answer buffer, and formatting overhead from the model's total context window.

**Lost-in-the-middle effect**: The empirically observed tendency of language models to attend more reliably to content at the beginning and end of the context than to content in the middle, producing a U-shaped recall curve over context position.

**Parametric knowledge**: Facts encoded in a model's weights during training. Present at all times, not auditable from the prompt, and subject to the model's training cutoff and hallucination tendencies.

**Contextual knowledge**: Text provided in the current prompt. Inspectable and overridable, and the intended source of truth in a grounded RAG system.

**Grounded answer**: An answer where every factual claim traces back to a specific piece of supplied context, as opposed to parametric memory.

**Citation**: An inline or footnoted reference that links a claim in the model's output to the specific source chunk that supports it.

**Abstention**: A model response that explicitly declines to answer because the supplied context does not contain sufficient evidence, rather than fabricating an answer from parametric knowledge.

**Greedy packing**: A strategy for filling the context budget by iterating chunks in relevance order and including each one if it fits, stopping when the budget is exhausted.

**Context-assembly pipeline**: The sequence of steps — budget calculation, greedy packing, deduplication, ordering, formatting — that transforms a list of retrieved chunks into a well-formed prompt context block.

**Citation API**: A provider-level feature (e.g., Anthropic's Citations API) that handles citation extraction and formatting natively, returning structured citation objects rather than requiring the consumer to parse citation markers from free text.

**Over-abstention**: A failure mode where a model declines to answer questions that the context does in fact support, often caused by overly strict abstention instructions.

**Conflicting sources**: Two or more retrieved chunks that assert different or contradictory values for the same fact, requiring explicit handling in the prompt and in the model's output.

---

## Going deeper

**What to study next:**

- **Lost-in-the-middle paper** (Liu et al., 2023): the original empirical study. Read it to understand the experimental methodology, not just the headline result — the setup reveals how to design your own positional sensitivity tests.
- **Anthropic Citations API documentation**: if you are on Claude, this is worth integrating. It handles the structural contract between generation and sources more robustly than DIY regex parsing.
- **"Calibrating Positional Attention Bias Improves Long Context Utilization"** (2024): a follow-up showing that the U-curve can be shifted with calibration — useful context for understanding how much the placement heuristics matter on newer model generations.
- **FaithfulRAG and ALCE**: academic systems that treat citation as a first-class optimization target rather than a post-hoc formatting step. Good for understanding what the ceiling looks like.
- **Prompt injection and adversarial context**: retrieved chunks can contain attacker-controlled text that attempts to override your system prompt instructions. This is out of scope for L07 but directly relevant to the grounding problem — understand it before deploying a public-facing RAG system.

**Bridge to L08 — Evaluation:**
You now have a prompt layer that produces grounded, cited answers and abstains when evidence is missing. The next question is: how do you know it is working? Measuring retrieval quality and answer quality are distinct problems, and attributing failures to the right layer — bad retrieval versus a bad prompt layer — requires a disciplined eval harness. That is the subject of L08.
