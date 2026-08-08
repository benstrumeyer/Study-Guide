# L01 — How LLMs Actually Work: Tokens, Context, Sampling

> **The foundational model**: an LLM is a function that takes a token sequence and returns a probability distribution over the next token — nothing more, and nothing less. Internalizing this makes every downstream decision easier.

**Tier:** Beginner · **Lesson handle:** Run the same prompt five times at temperature 0 and five times at temperature 1, observe the difference, then count the tokens in your prompt using the tokenizer.

---

## Intuition

Imagine a very well-read autocomplete. It has read essentially every text on the internet plus a large fraction of published books, and it has learned to predict, with remarkable accuracy, what text typically comes next given what came before. When you type a prompt, it picks the next word (actually the next token), appends it to the prompt, picks the next word given the whole thing, and repeats until it decides to stop.

That description is not a simplification for beginners that experts know to be false. It is literally, mechanically, what is happening. The magic is not in a different mechanism — it is in what an enormous transformer trained on that much text can learn to encode in those next-token probability distributions. It can encode reasoning patterns, coding conventions, factual associations, mathematical procedures, and conversational norms, all as statistical patterns over tokens.

Once you really believe this, a lot of confusing LLM behavior becomes predictable. Why does the model sometimes make up a statistic? Because plausible-sounding text often follows the pattern of the question, and the model has no ground-truth lookup separate from that distribution. Why does chain-of-thought work? Because reasoning steps, when written out in context, create token sequences that make correct conclusions more probable than the alternative. Why does temperature 0 give the same answer every time? Because argmax over a fixed distribution is deterministic.

---

## What's Actually Happening

### Tokenization

Before text touches the model, a tokenizer converts it to a sequence of integer IDs. The tokenizer is fixed — it does not change after training — and uses a vocabulary of roughly 50,000–100,000 tokens. Tokens are not words. They are sub-word pieces produced by Byte-Pair Encoding (BPE): common words become single tokens, rare words are split into pieces.

This matters operationally:

- **Pricing** is per input/output token, not per word or character. A 1,000-word document is roughly 1,300–1,500 tokens of English text.
- **Code and non-English text** tokenizes less efficiently. Python variable names with underscores, SQL keywords, and languages like Chinese tokenize at 1–3 characters per token instead of 3–4.
- **Token boundaries create artifacts.** A model comparing "cat" and "cats" may see them as related tokens or as separate ones depending on the vocabulary. A UUID that tokenizes into 8 pieces looks very different to the model than a single-token word.
- **Prompt length matters for cost and context.** Always estimate token counts before deploying prompts at scale. The tokenizer is a free library call.

```python
import tiktoken  # for OpenAI models
enc = tiktoken.encoding_for_model("gpt-4o")
tokens = enc.encode("Your prompt text here")
print(f"{len(tokens)} tokens")
```

### The Context Window

The context window is the model's entire working memory for one inference call. It holds:

1. The system prompt
2. All prior conversation turns (user and assistant)
3. Retrieved documents or tool results
4. The current user message
5. The model's response (as it is generated)

Everything must fit within the window. Typical limits: 8K tokens (smaller/older models), 128K (GPT-4o, Claude Sonnet 4), 200K (Claude Opus 4), 1M (Gemini 1.5/2.0). Exceeding the limit either truncates content or returns an error.

The practical implication: context window management is a first-class engineering concern. You cannot naively stuff everything in and hope it fits. For a panel company context — where a session might carry a long conversation history, a retrieved respondent profile, a survey schema, and an ongoing transcript — you are regularly managing 20K–80K tokens per call. Every token costs money and increases latency.

Two common strategies:
- **Sliding window**: Keep only the most recent N turns of conversation in context.
- **Summarization**: Periodically compress the conversation history into a shorter summary before it overflows.

### The Forward Pass

The model processes all input tokens simultaneously in a forward pass through stacked transformer layers. Each layer applies self-attention (every token can attend to every other token) followed by a feed-forward network. The final layer outputs a probability distribution over the vocabulary for the next token.

Self-attention is what makes the context window coherent — it lets the model relate a pronoun in sentence 40 to its referent in sentence 3, or relate a closing brace to the opening brace it matches. But attention scales quadratically with sequence length (O(n²) in naive implementations), which is why context windows are bounded by hardware even as models get more capable.

### Sampling

Once the model produces a probability distribution over its vocabulary, it samples a token from that distribution. The sampling process is controlled by parameters:

**Temperature** is the most important. It scales the logits (raw scores) before converting to probabilities. Temperature = 1.0 is unchanged. Temperature → 0 makes the distribution extremely peaked around the highest-probability token (near-deterministic). Temperature > 1.0 flattens the distribution (more random).

```
Temperature 0:  [0.98, 0.01, 0.005, ...]  → always picks token 0
Temperature 1:  [0.60, 0.20, 0.10, ...]  → usually picks token 0
Temperature 2:  [0.35, 0.30, 0.20, ...]  → spread across many tokens
```

**Top-p (nucleus sampling)** restricts sampling to the smallest set of tokens whose cumulative probability reaches p. At p=0.9, you sample only from tokens that collectively account for 90% of the probability mass, discarding the long tail of unlikely tokens.

Practical defaults:
- Structured extraction, classification, summarization → temperature 0 or 0.1
- Conversational assistants → temperature 0.7
- Creative generation → temperature 1.0–1.2
- Code generation → temperature 0.2–0.4 (correctness matters, some variety useful)

### Why the Model "Doesn't Know" Things

The model has no lookup table separate from its learned weights. Factual knowledge is encoded as statistical associations in the weights from training. This means:

- Knowledge has a cutoff date. Events after training are unknown.
- Obscure facts that appeared rarely in training data are weakly encoded and likely to be confabulated.
- The model cannot verify its own claims against a database — it only knows whether the text it is generating is the kind of text that typically follows text like the prompt.

This is not a temporary limitation to be fixed in the next version. It is a structural property of the architecture. Grounding (RAG, tool calls, retrieval) is the correct engineering response.

---

## The Workflow

**Step 1: Tokenize and count your prompt.**
Before sending any prompt to the API in production, compute its token count. Know your headroom. Budget a maximum for the response. Sum them and verify both fit in the context window.

**Step 2: Set temperature intentionally.**
Do not leave temperature at the API default. Decide: does this task need deterministic output (temperature 0) or natural variation (0.7+)? Structured output tasks should almost always be at temperature 0 or 0.1.

**Step 3: Set max_tokens explicitly.**
Always set a max_tokens limit on the response. This prevents runaway generation, controls cost, and lets you detect when the model truncated vs. when it finished naturally (check the finish_reason field in the response).

**Step 4: Check the finish_reason.**
Responses include a finish_reason: `stop` (model finished naturally), `length` (hit max_tokens), `content_filter` (blocked), or `tool_calls` (emitting a tool call). In production, check this field. A `length` finish reason means the model was cut off mid-generation — the output is incomplete.

**Step 5: Track token usage in every response.**
API responses include `usage.prompt_tokens`, `usage.completion_tokens`, and `usage.total_tokens`. Log these. They are your cost accounting and your early warning system for context pressure.

Field names differ by provider — the Claude API reports `input_tokens` and `output_tokens`, not `prompt_tokens`/`completion_tokens`:

```python
response = client.messages.create(
    model="claude-opus-5", max_tokens=1024,
    messages=[{"role": "user", "content": prompt_text}],
)
print(response.usage.input_tokens, response.usage.output_tokens)

# Count tokens before sending, to check headroom against the context window
count = client.messages.count_tokens(model="claude-opus-5", messages=[{"role": "user", "content": prompt_text}])
print(count.input_tokens)
```

---

## Produce the Artifact

The handle for this lesson:

```markdown
## LLM Mechanics Observation Log

**Prompt used:** [paste your prompt]
**Model:** [model name and version]
**Token count (prompt):** [number]

### Temperature 0 runs (5 responses)
1. [response or summary]
2. [response or summary]
3. [response or summary]
4. [response or summary]
5. [response or summary]

**Observation:** [Are they identical? Mostly identical? Where do they diverge?]

### Temperature 1.0 runs (5 responses)
1. [response or summary]
2. [response or summary]
3. [response or summary]
4. [response or summary]
5. [response or summary]

**Observation:** [How much variation? What kinds of changes appear?]

### Tokenizer exercise
**String tested:** [a sentence or paragraph you wrote]
**Token count:** [number]
**Tokens per word (roughly):** [count words / count tokens]
**Surprise:** [anything unexpected about how it tokenized?]
```

---

## Pitfalls

**Pitfall 1: Treating the model like a database.**
The tell: you ask the model for a specific fact (a phone number, a statistic, a date) and trust the answer without verification. LLMs are not databases. Specific factual recall is exactly where hallucination is most common. Fix: use retrieval or tool calls to fetch facts from verified sources; use the model to reason about and format facts, not to recall them.

---

**Pitfall 2: Ignoring token costs at design time.**
The tell: a prototype works great; then you add a long system prompt, a few retrieved chunks, and a conversation history — and suddenly each API call costs $0.05 instead of $0.002. At 10,000 calls a day, that is $500/day you did not budget for. Fix: design prompts with token budgets in mind from the start. Count tokens before shipping.

---

**Pitfall 3: Setting temperature 1.0 for structured tasks.**
The tell: you use high temperature for a JSON extraction task and get inconsistently formatted outputs that break your parser. Fix: structured output tasks — extraction, classification, anything that must parse — should use low temperature (0–0.2) or constrained decoding (JSON mode).

---

**Pitfall 4: Not checking finish_reason.**
The tell: the model output looks complete, but you are processing truncated JSON silently because the response was cut off at max_tokens. Fix: always check finish_reason in production. If it is `length`, the output is incomplete — either increase max_tokens or add retry logic.

---

**Pitfall 5: Assuming context = comprehension.**
The tell: you put 50,000 tokens of documentation in the context and assume the model "has read" and will "remember" all of it. Long-context models do attend to the full context, but attention is not uniform — content in the middle of very long contexts is often underweighted ("lost in the middle" problem). Fix: put the most critical information at the beginning or end of the context. Do not rely on a single long-context call for critical retrieval — use structured retrieval to surface the most relevant pieces.

---

## Terms Used

- **Token**: The atomic unit of text that LLMs operate on. Produced by a tokenizer from raw characters using BPE or similar algorithm.
- **Tokenizer**: The component that converts raw text to a sequence of token IDs before it reaches the model. Fixed after training.
- **Context window**: The maximum token count (input + output) the model can process in a single inference call.
- **Temperature**: A sampling parameter that scales the model's output distribution. Low values → deterministic; high values → random.
- **Top-p (nucleus sampling)**: A sampling strategy that restricts token selection to the highest-probability tokens summing to p, discarding the long tail.
- **Finish reason**: A field in the API response indicating why generation stopped: `stop` (natural end), `length` (token limit hit), `content_filter`, or `tool_calls`.
- **Autoregressive generation**: Generating tokens one at a time, with each new token appended to the input for the next prediction.
- **Self-attention**: The transformer mechanism that allows each token to attend to all other tokens in the context, enabling long-range relationships.
- **Hallucination**: The model generating factually incorrect but fluent text, arising from the statistical nature of next-token prediction.
- **BPE (Byte-Pair Encoding)**: The tokenization algorithm that produces sub-word tokens by iteratively merging the most frequent character pairs.

---

## Going Deeper

**Read:** Andrej Karpathy's "The Unreasonable Effectiveness of Recurrent Neural Networks" (for history) and his nanoGPT walkthrough (for hands-on transformer mechanics). Jay Alammar's illustrated transformer post is the best visual explanation of self-attention.

**Practice:** Implement a minimal bigram language model from scratch. You will not build a transformer, but the act of writing a model that predicts the next token from statistics over training text makes the core concept permanently concrete.

**Practice:** Use the tokenizer playground at platform.openai.com/tokenizer (or tiktoken locally) on a diverse set of inputs — English prose, Python code, a JSON blob, a URL, non-English text. Develop intuitions for token efficiency.

**Bridge to L02 — Prompt Engineering:**
Now that you understand the model as a next-token predictor sampling from a distribution, the question becomes: how do you write prompts that shift that distribution toward the output you want? The answer is not magic — it is understanding how instruction, context, and format interact with what the model has learned to expect. L02 covers this in depth.
