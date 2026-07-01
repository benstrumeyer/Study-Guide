# L03 — Model Selection: Cost, Latency & Capability Tradeoffs

> **The operating principle**: choose the least-capable model that solves your actual problem — not the most impressive one — because cost compounds across calls and the right choice changes as models evolve.

**Tier:** Novice · **Lesson handle:** Pick one task; run it through two models at different capability tiers; measure quality and cost per output; document the tradeoff.

---

## Intuition

Model selection is not a prestige decision. It is a cost-quality optimization under constraints, and the constraints are real: a product that routes every request to a frontier model will spend 10–100× more per inference than one that routes intelligently. At 100,000 calls per day, that gap is the difference between a profitable product and a cash-burning one.

At the same time, routing everything to the cheapest model is also a mistake. Some tasks — complex multi-step reasoning, code that must be architecturally sound, responses where a subtle factual error causes real harm — genuinely need frontier capability. The skill is knowing which tasks are which.

The field moves fast. A model that was frontier-only six months ago is now mid-tier. A model that costs $15/M output tokens today costs $3/M in a year. This means model selection decisions need to be revisited regularly, and your evals (L08) are what make it safe to do so.

---

## What's Actually Happening

### The Capability Tiers (as of mid-2026)

The market has converged on roughly three tiers, though the boundaries shift every few months:

**Frontier (complex reasoning, highest accuracy):**
- Claude Opus 4, GPT-4o, Gemini 2.5 Pro
- Use for: architectural code generation, complex multi-step reasoning, tasks where errors cause real harm, tasks requiring subtle judgment
- Cost: $5–$30 per million input tokens, $15–$75 per million output tokens
- Latency: 2–10s for typical completions

**Mid-tier (strong performance, much cheaper):**
- Claude Sonnet 4, GPT-4o-mini, Gemini 2.0 Flash
- Use for: most production tasks — extraction, summarization, classification, conversational assistants, code generation for well-defined problems
- Cost: $0.15–$3 per million input tokens, $0.60–$12 per million output tokens
- Latency: 0.5–3s

**Small/fast (speed and cost, limited capability):**
- Claude Haiku 3.5, Gemini 2.0 Flash Lite, smaller open-source models
- Use for: real-time autocomplete, high-throughput classification, simple extraction, tasks with well-defined schemas where a small model with few-shot examples is sufficient
- Cost: under $0.15 per million input tokens
- Latency: 100–500ms

These numbers change constantly. Always check current pricing before designing a cost model.

### What Determines Task Difficulty?

The axes that map to capability requirement:

**Reasoning depth**: Does the task require holding multiple constraints in mind simultaneously, reasoning through ambiguous cases, or solving problems where the path to the answer is not obvious? Frontier tasks. Does it require applying a well-learned pattern to new inputs? Mid-tier or small.

**Output quality sensitivity**: If the model gets this wrong, does it cause real harm (medical triage, financial advice, legal document drafting)? Use frontier, add validation. If the worst case is a slightly awkward sentence in a product description? Mid-tier.

**Context length**: Does the task require processing 100K+ tokens of input? This constrains your model menu independently of capability — not all models offer long context, and long context is more expensive.

**Throughput**: Are you making 10 calls per day or 10,000? At low volume, the cheapest model is the one that is fastest to iterate on. At high volume, cost per call becomes critical.

### Provider Considerations

Beyond capability and cost, providers differ on:
- **Rate limits**: Varies by tier and account age. Frontier models have stricter limits.
- **Reliability / uptime**: All major providers have SLA commitments; real-world uptime varies. Multi-provider fallback is worth building for high-availability systems.
- **Data privacy**: Different terms for data retention and training. For PII-heavy workloads (respondent data in a panel context), review the provider's data processing agreement.
- **Latency geography**: API endpoints have different latencies by region. Test from your actual deployment region.
- **Fine-tuning availability**: Not all models support fine-tuning. If that is in your roadmap, it constrains providers.

### Context Length Pricing

Long-context models charge more per token when the context is very long (because attention cost scales). Some providers tier pricing by context length bucket. Factor this in when designing pipelines that routinely use 100K+ contexts.

Prompt caching (Anthropic, OpenAI) is the highest-leverage cost optimization for long, static contexts: the model's key-value cache for the repeated portion is stored server-side, and you pay a dramatically reduced price for the cached portion on subsequent calls. For a panel application with a long system prompt and static survey schema, prompt caching can cut costs by 60–80%.

### Building a Cost Model

Before committing to a model, project costs:

```
Cost per call = (avg input tokens × input price) + (avg output tokens × output price)
Daily cost = cost per call × calls per day
Monthly cost = daily cost × 30
```

For a panel company routing 50,000 survey completions through an extraction pipeline:
- 2,000 input tokens × $0.003/1K = $0.006 input
- 200 output tokens × $0.015/1K = $0.003 output
- $0.009 per call × 50,000 = $450/day on mid-tier
- Same on frontier ($0.030/1K input): $3,000/day

The 6× difference is $75,000/month. Model selection is not a detail.

---

## The Workflow

**Step 1: Define the task precisely.**
What is the input, what is the expected output, how will you measure quality? Without a quality measurement, you cannot compare models.

**Step 2: Build a test set (20–50 inputs).**
Cover normal cases, hard cases, and edge cases. This is your eval.

**Step 3: Run the eval on your candidate models.**
Start with mid-tier. Measure quality (manually or with an LLM judge). If quality is sufficient, stop — you have found the cheapest model that works.

**Step 4: Project cost at production scale.**
Use the formula above. Identify whether prompt caching applies.

**Step 5: Set up a re-evaluation cadence.**
Model pricing and capability both change. Schedule a quarterly review: run the eval, check current pricing, and adjust if a cheaper option now meets quality.

---

## Produce the Artifact

```markdown
## Model Selection Analysis

**Task:** [description]
**Input:** [example]
**Output:** [expected format and content]
**Quality metric:** [how you measure correctness]

### Eval results
| Model | Quality score | Cost per call | P50 latency | Notes |
|-------|--------------|--------------|-------------|-------|
| [model A] | | | | |
| [model B] | | | | |

### Cost projection
**Daily call volume:** [number]
**Model chosen:** [model]
**Daily cost:** [number]
**Monthly cost:** [number]
**Prompt caching applicable?** [yes/no; savings if yes]

### Decision
[Which model, why, and what would cause you to revisit]
```

---

## Pitfalls

**Pitfall 1: Defaulting to the frontier model because it is "safer."**
The tell: you have not actually measured quality on your specific task; you are using a frontier model because you do not want to debug quality issues. This costs 10–100× more and trains you to never build cost intuition. Fix: always test mid-tier first.

---

**Pitfall 2: Choosing a model based on benchmarks, not your task.**
The tell: "Model X has the highest MMLU score" or "Model Y won the coding benchmark." Benchmarks measure a different distribution than your task. Fix: measure on your own eval set.

---

**Pitfall 3: Forgetting that model versions change behavior.**
The tell: you pin to "gpt-4o" and six months later the model has been updated, your eval scores have changed, and you do not know why. Fix: pin to specific model versions (e.g., gpt-4o-2024-11-20) in production. Upgrade intentionally, with eval validation.

---

**Pitfall 4: Not accounting for prompt caching in cost estimates.**
The tell: you project high costs that make the product unviable, but your use case has a large, repeated system prompt that would cache heavily. Fix: compute cached vs. uncached cost. For some workloads, caching cuts costs by 60–80%.

---

## Terms Used

- **Frontier model**: The most capable (and most expensive) model tier. Examples: Claude Opus, GPT-4o, Gemini Ultra.
- **Mid-tier model**: Strong performance at 10–50× lower cost than frontier. Examples: Claude Sonnet, GPT-4o-mini.
- **Cost per token**: Price charged per 1K or 1M tokens, varying by model tier and input vs. output.
- **Prompt caching**: Server-side caching of the model's KV representations for a repeated prompt prefix, reducing cost and latency.
- **Rate limit**: The maximum number of tokens or requests per minute the API allows. Varies by provider, tier, and account.
- **Eval**: A systematic quality measurement on a defined test set, used to compare models objectively.
- **Context length**: Maximum token capacity of one model call. Longer context = higher per-token cost on some models.

---

## Going Deeper

**Check:** Artificial Analysis (artificialanalysis.ai) for up-to-date model benchmarks, pricing, and latency comparisons across providers.

**Practice:** Set up cost tracking in your current LLM calls. Log input tokens, output tokens, and model name per call for a week. Compute what your monthly cost would be at 10× current volume.

**Bridge to L04 — Embeddings & Retrieval:**
Once you know which model to use for generation, the next question is: how do you get the right context into that model's prompt? For knowledge-intensive tasks, the answer is retrieval — finding relevant chunks from a large corpus and injecting them. L04 covers embeddings, vector stores, and the RAG pattern.
