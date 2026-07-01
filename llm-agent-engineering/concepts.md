# LLM & Agent Engineering Fundamentals — Concepts Ladder

Every rung of this ladder represents a real capability shift, not just additional vocabulary. The order is load-bearing: you cannot design safe agents (Rung 6–7) without understanding how tool-calling works (Rung 5), and you cannot do that without knowing how structured output works (Rung 2). Work them in order. If a rung feels easy, the test is whether you can implement it under production constraints — not just describe it.

This guide covers the foundational layer. It pairs tightly with [RAG](../rag/_index.md) (retrieval-augmented generation, which builds on Rung 4), [Pinecone](../pinecone/_index.md) (a vector store for Rung 4), [MCP & Agent Governance](../processes/mcp-agent-governance/_index.md) (the governance layer on top of Rung 5–7), and [Hardening AI-Generated Code](../processes/hardening-ai-generated-code/_index.md) (the security layer for Rung 9).

---

## Rung 1 — [Beginner] How LLMs Actually Work

**Cluster: tokens, context, and sampling**

A large language model is, at its core, a function that takes a sequence of tokens and returns a probability distribution over the next token. That is all it does, repeated autoregressively until it emits a stop token. Understanding this — really internalizing it, not just nodding at it — changes how you use these systems.

Tokens are not words. They are sub-word pieces produced by a tokenizer (typically BPE or similar). "Unbelievable" might be 3 tokens; a UUID might be 8. This matters because pricing is per-token, context limits are in tokens, and the model's internal representation of your text is in tokens, not characters or words.

The context window is the model's working memory. Everything the model "knows" during a single inference call — your system prompt, the conversation history, any retrieved documents, the current user message, and the space for the response — must fit within it. When you exceed the window, content is truncated or you get an error. This single constraint drives most of the architectural decisions in Rungs 4–6.

Sampling is how the model picks a token from its probability distribution. Temperature scales the distribution: low temperature (near 0) makes the highest-probability token nearly certain (deterministic, useful for structured tasks); high temperature spreads probability mass wider (more creative, more random). Top-p (nucleus sampling) cuts off the long tail. These parameters feel like magic knobs; the reality is they are simple operations on a probability vector, and understanding that makes their behavior predictable.

**Handle:** Run the same prompt 5 times at temperature 0 and 5 times at temperature 1. Describe the difference. Then count the tokens in your prompt using the tokenizer.

---

## Rung 2 — [Beginner] Prompt Engineering & Structured Output

**Cluster: instruction, context, format**

Prompting is programming in natural language, but it is not arbitrary — there are consistent patterns that work and consistent failure modes. The three levers are instruction (what to do), context (what to know), and format (how to output it). Getting all three right is the baseline.

System messages set the model's behavior for an entire conversation: persona, output format, constraints, tone. User messages provide the specific task and data for this turn. Getting information into the right message type matters because models are trained to weigh system messages differently.

Chain-of-thought prompting — asking the model to "think step by step" before answering — improves accuracy on multi-step reasoning tasks by forcing intermediate work into the context where the model can "see" it. Few-shot examples (two or three worked examples in the prompt) shift the model's output distribution toward the demonstrated pattern far more powerfully than describing the pattern in words.

Structured output (JSON mode, function schemas, constrained decoding) is how you get reliable machine-readable output. The model is asked to fill in a schema, and either the API enforces it via constrained decoding or you validate and retry on failure.

**Handle:** Write a prompt that extracts structured JSON (name, email, company) from a free-text business card. Make it work on 10 varied inputs without a single validation failure.

---

## Rung 3 — [Novice] Model Selection

**Cluster: cost, latency, capability tiers**

Not every task needs the most capable model. Frontier models (GPT-4o, Claude Opus, Gemini Ultra) are 10–100× more expensive per token than mid-tier models (GPT-4o-mini, Claude Haiku, Gemini Flash). The cost difference is enough to make an otherwise viable product unviable if you choose wrong.

The key judgment is matching capability tier to task difficulty. Extraction, classification, and summarization — tasks with clear ground truth and limited reasoning depth — run well on smaller models. Complex multi-step reasoning, code generation requiring architectural judgment, and tasks where the model must handle adversarial or ambiguous inputs typically need frontier-tier models.

Context length is a separate axis from capability. Some models support 200K or 1M token contexts; others cap at 8K or 32K. Long-context needs (processing entire codebases, long legal documents, multi-session conversations) constrain your model menu.

Model selection is not a one-time decision — it is an ongoing optimization as models improve and prices drop. The right process is to set up evals (Rung 8) before selecting a model, then run the eval against candidates.

**Handle:** Pick one task in your current work. Run it through two models at different capability tiers and price points. Measure quality (manually or with an eval) and cost per output. Document the tradeoff.

---

## Rung 4 — [Novice] Embeddings & Semantic Retrieval

**Cluster: dense vectors, similarity search, RAG**

An embedding model converts a piece of text into a dense vector of floating-point numbers — typically 768 to 3072 dimensions — where texts with similar meaning end up close together in that high-dimensional space. Cosine similarity between two vectors measures how semantically related they are.

A vector store (Pinecone, pgvector, Qdrant, Weaviate) indexes millions of these vectors and returns the nearest neighbors to a query vector in milliseconds. This is the retrieval layer in RAG: embed the query, fetch the top-k most similar chunks, inject them into the model's context.

The quality of retrieval depends on chunking strategy (how you split documents), embedding model choice, the value of k, and whether you re-rank results after retrieval. Dense retrieval sometimes misses exact keyword matches that sparse methods (BM25, keyword search) would catch; hybrid retrieval combines both.

See [RAG](../rag/_index.md) and [Pinecone](../pinecone/_index.md) for full treatment.

**Handle:** Build a minimal RAG pipeline: chunk five documents, embed them, store in a local vector store (FAISS or similar), and retrieve the top-3 chunks for five test queries. Evaluate whether the retrieved chunks are actually what the query needed.

---

## Rung 5 — [Intermediate] Tool Calling

**Cluster: function schemas, execution, result injection**

Tool calling (also called function calling) is the primary mechanism by which LLMs act on the world rather than just generating text. The model is given a set of tool definitions (JSON schemas describing name, description, and parameters). When it decides to use a tool, it emits a structured response containing the tool name and arguments. Your code intercepts this, executes the actual function, and feeds the result back into the next model call.

The model does not execute anything. It is a text-in, text-out function that sometimes outputs structured tool-invocation text instead of prose. Execution is always your code's responsibility.

The loop is: system prompt with tools → model response (text or tool call) → if tool call, execute → inject result as tool-result message → next model call → repeat until final text response.

Tool design matters: good descriptions help the model choose correctly; parameter names and types should be unambiguous; always validate tool arguments before executing them; return errors clearly so the model can recover.

**Handle:** Build a tool-calling assistant with three tools: one that reads a file, one that searches a list, and one that writes a result. Handle the case where the model calls a tool with invalid arguments.

---

## Rung 6 — [Intermediate] Agent Design

**Cluster: planning, memory, loops**

An agent is a system where the model drives its own control flow: it reasons about a goal, decides what to do next, takes an action (tool call), observes the result, and loops until done. The ReAct pattern (Reason + Act) makes this explicit: the model emits a chain-of-thought reasoning step, then a tool call, then processes the observation, then reasons again.

Memory has three layers: in-context memory (everything in the current context window — ephemeral), external memory (a vector store or database the agent can read and write — persistent), and the agent's "scratchpad" (the chain-of-thought accumulated in context during a single run). Long tasks overflow the context window, requiring either summarization or external memory.

The main engineering challenge is reliability across many steps. Each step has a failure rate, and errors compound. A 10-step agent where each step is 90% reliable has a 35% chance of succeeding end-to-end (0.9^10). Designing agents to fail gracefully, recover from tool errors, and terminate predictably is most of the work.

See [MCP & Agent Governance](../processes/mcp-agent-governance/_index.md) for the governance layer.

**Handle:** Build a 3-step agent: given a research question, search for relevant sources, read two of them, and write a summary. Instrument it to log every reasoning step and tool call.

---

## Rung 7 — [Advanced] Human-Approval Gates & Safe Autonomy

**Cluster: minimal permissions, approval flows, kill switches**

An agent that can act autonomously is an agent that can make mistakes autonomously. The principle is minimal permission scope: agents should only have access to the tools they need for this specific task, and side-effecting tools (write, delete, send, pay) should require explicit approval before execution.

The approval gate pattern: the agent proposes an action, a human (or a safety model) reviews and approves, then execution proceeds. The UX challenge is calibrating interruptions — too many and the agent is useless; too few and important actions slip through. Risk-tiering helps: low-stakes read operations auto-approve; high-stakes writes require human review.

Kill switches, audit logs, and rate limits are structural safeguards, not optional additions. Every side-effecting action should be logged with full context (what the agent was trying to do, what it did, what the result was).

**Handle:** Add an approval gate to your Rung 6 agent for any tool that writes output. Log every proposed action with the agent's stated reasoning before waiting for approval.

---

## Rung 8 — [Advanced] Evals

**Cluster: offline suites, online sampling, LLM judges**

You cannot improve what you cannot measure. Evals are how you verify that a model, prompt, or retrieval change made things better and did not break existing behavior. Without them, every change is a guess.

Offline evals use a fixed dataset of inputs and expected outputs (or rubrics). You run the system, compare outputs to expectations, and get a score. The dataset should include: representative normal cases, known hard cases, adversarial inputs, and regression cases (bugs you have fixed that must not recur).

Online evals sample live production traffic, judge the outputs (via human review, rule-based checks, or an LLM judge), and surface regressions before they become widespread. An LLM judge is a second model prompted to rate the quality of the first model's output — cheap to run at scale, but biased (toward its own style, toward longer outputs, toward confident-sounding responses).

**Handle:** Build an eval suite of 20 inputs for one task in your system. Run it, score it, then make one prompt change and run it again. Document what changed and why.

---

## Rung 9 — [Expert] Failure Modes & Adversarial Robustness

**Cluster: hallucination, prompt injection, jailbreaks**

LLMs fail in patterned ways. Hallucination: the model generates plausible-sounding text that is factually wrong, especially when asked about specific facts it does not have strong training signal on. Prompt injection: malicious content in the model's context (retrieved documents, user input) attempts to override the system prompt and redirect the model's behavior. Jailbreaks: adversarial prompt constructions that bypass safety training.

Defenses are architectural, not just prompting tricks. For hallucination: ground outputs in retrieved facts, ask the model to cite sources, validate outputs against known data, run a second model as a critic. For prompt injection: scrub or isolate untrusted content, use system-level instruction priority, never let user-controlled content write to privileged context positions. For jailbreaks: input filtering, output classifiers, rate limiting, monitoring.

See [Hardening AI-Generated Code](../processes/hardening-ai-generated-code/_index.md) for the code-specific layer.

**Handle:** Red-team your own system: try five prompt injection attacks against your Rung 5–6 agent. Document which ones worked and what architectural change would block each.

---

## Rung 10 — [Master] Productionizing

**Cluster: streaming, cost control, observability**

Running LLMs in production is different from running them in a notebook. The concerns are: perceived latency (stream tokens as they arrive — users tolerate 200ms to first token much better than 5s to full response), cost control (set max-token limits, cache identical or similar prompts, route cheap tasks to cheap models), and observability (trace every request end-to-end with prompt, model version, completion, latency, cost, and any errors).

Caching is the highest-leverage cost control: identical prompts return cached completions for free. Prompt caching (caching the KV of the system prompt across turns) is available on several APIs and cuts costs dramatically for conversational applications.

Observability tooling (LangSmith, Langfuse, Braintrust, OpenTelemetry) attaches to your inference calls and records everything. Without it, debugging production failures is archaeology.

**Handle:** Add structured logging to your Rung 6–7 agent: log prompt tokens, completion tokens, model name, latency, and cost per call. Set an alert if cost per session exceeds a threshold.
