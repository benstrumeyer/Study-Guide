# LLM & Agent Engineering Fundamentals — A Standalone Mini-Course

This is a ten-level course in building real systems on top of large language models — from the raw mechanics of how an LLM produces a token, up through prompting, model economics, retrieval, tool use, agents, safe autonomy, evaluation, adversarial robustness, and finally running all of it in production at scale. By the end, you'll be able to reason about — and build — an LLM-powered agent that retrieves knowledge, calls tools, acts within human-approved guardrails, is measurably tested, resists common attacks, and runs reliably in front of real users and real money.

The ladder is load-bearing: you cannot design safe agents (Levels 6–7) without understanding tool-calling (Level 5), and you cannot understand that without understanding structured output (Level 2). Each level builds a real capability, not just vocabulary — the test at any level isn't "can I describe this" but "can I implement it under production constraints."

**How to use this lesson**: Read it top to bottom the first time to get the whole arc, then use it as a reference — ask me to go deeper on any concept, quiz you on a level, or role-play a pitfall so you can practice catching it out loud. Every level ends with a "Prove it" hands-on task — talk through how you'd actually do it, even if you don't have a keyboard in front of you right now.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Tokens & Sampling — understand the model as a next-token predictor |
| 2 | Beginner | Prompt Engineering & Structured Output — reliably shape model behavior and format |
| 3 | Novice | Model Selection — match capability tier to task, on cost and latency |
| 4 | Novice | Embeddings & Semantic Retrieval — build a RAG pipeline |
| 5 | Intermediate | Tool Calling — let the model request real-world actions |
| 6 | Intermediate | Agent Design — loops, planning, memory, multi-step reliability |
| 7 | Advanced | Human-Approval Gates & Safe Autonomy — minimal permissions, approval flows |
| 8 | Advanced | Evals — measure quality offline and online so you can improve safely |
| 9 | Expert | Failure Modes & Adversarial Robustness — hallucination, injection, jailbreaks |
| 10 | Master | Productionizing — streaming, cost control, full observability |

---

## Level 1 — Tokens, Context & Sampling

**Capability**: You understand that an LLM generates text one token at a time by predicting the next token from a probability distribution, that temperature is a dial on how peaked that distribution is, and that inputs and outputs both consume the context window.

### Teaching

An LLM is, at its core, a function: it takes a sequence of tokens and returns a probability distribution over the next token. It repeats this autoregressively — generating one token, appending it to the input, generating the next — until it emits a stop token. This is not a simplification for beginners that hides a deeper truth experts know. It is literally, mechanically what is happening. The apparent intelligence comes from what a huge transformer, trained on nearly the entire internet plus a large slice of published books, can learn to encode into those next-token distributions: reasoning patterns, coding conventions, factual associations, conversational norms — all as statistical patterns over tokens.

Internalizing this explains a lot of otherwise-confusing behavior. Why does the model sometimes fabricate a statistic? Because plausible-sounding text often follows the shape of the question, and the model has no separate ground-truth lookup — only the distribution. Why does chain-of-thought work? Because writing out reasoning steps creates a token sequence that makes the correct conclusion more probable than the alternative. Why is temperature-0 output the same every time? Because argmax over a fixed distribution is deterministic.

**Tokens are not words.** A tokenizer (typically Byte-Pair Encoding, BPE) converts raw text into a sequence of integer IDs from a fixed vocabulary of roughly 50,000–100,000 sub-word pieces, built by repeatedly merging the most frequent adjacent character pairs. Common words become single tokens; rare words and non-English text get split into fragments. "Unbelievable" might be three tokens; a UUID might be eight. Practically: pricing is per token, not per word or character; a 1,000-word English document is roughly 1,300–1,500 tokens; code and non-English languages (especially Chinese) tokenize less efficiently, often 1–3 characters per token; token boundaries create artifacts — "cat" and "cats" may or may not share tokens depending on the vocabulary. Always count tokens before deploying a prompt at scale (it's a free library call, e.g. `tiktoken`).

**The context window** is the model's entire working memory for one inference call: the system prompt, all prior conversation turns, retrieved documents or tool results, the current user message, and the space the response itself will occupy — all of it must fit. Typical sizes range from 8K tokens (older/small models) up to 128K, 200K, or even 1M for the largest current models. Exceed it, and content is either truncated or the call errors out. Two standard coping strategies: a **sliding window** (keep only the most recent N turns) or **summarization** (periodically compress history into a shorter form before it overflows). Note also the "lost in the middle" effect: long-context models do attend across the whole window, but not uniformly — content buried in the middle of a very long context is often underweighted relative to the start and end. Put the most critical information at the beginning or end, and don't treat a single long-context stuff-everything-in call as a substitute for real retrieval.

**The forward pass**: all input tokens are processed simultaneously through stacked transformer layers, each applying self-attention (every token can attend to every other token) followed by a feed-forward network. Self-attention is what lets the model connect a pronoun forty sentences later to its referent, or match a closing brace to its opener — but attention cost scales quadratically with sequence length (O(n²) naively), which is a hardware reason context windows are bounded even as models get smarter.

**Sampling** is how a token gets picked from the distribution. **Temperature** scales the logits before converting to probabilities: near 0 makes the top token nearly certain (deterministic — good for structured tasks); above 1.0 flattens the distribution (more random — good for creative tasks). **Top-p (nucleus sampling)** restricts sampling to the smallest set of tokens whose cumulative probability reaches p, discarding the unlikely long tail; it's often combined with temperature. Practical defaults: extraction/classification/summarization at temperature 0–0.1; conversational assistants around 0.7; creative generation 1.0–1.2; code generation 0.2–0.4.

**Why the model "doesn't know" things**: there is no lookup table separate from the trained weights. Facts are statistical associations learned during training. Knowledge has a cutoff date; obscure facts with weak training signal get confabulated; the model cannot check its own claims against a database. This is a structural property of the architecture, not a bug to be prompt-engineered away — the correct response is grounding (retrieval, tool calls), covered in Levels 4–5 and 9.

Operationally: always set `max_tokens` explicitly (prevents runaway generation, controls cost), and always check the `finish_reason` field in the API response — `stop` (natural end), `length` (cut off at max_tokens — the output is incomplete!), `content_filter` (blocked), or `tool_calls`. Log `usage.prompt_tokens` / `completion_tokens` / `total_tokens` on every call for cost accounting and early warning of context pressure.

**Prove it**: Run the same prompt five times at temperature 0 and five times at temperature 1. Describe the difference you observe. Then count the tokens in your prompt with a tokenizer and note anything surprising about how it split.

---

## Level 2 — Prompt Engineering & Structured Output

**Capability**: You can write prompts that reliably elicit a specific format or behavior, using system messages for persona/constraints and user messages for task/data, and you can get consistent JSON out of a model.

### Teaching

Prompting is programming in natural language, and it follows consistent patterns and consistent failure modes — it's not arbitrary. Think of it as training a new analyst: you wouldn't say "summarize this" and hope they intuit the format; you'd specify the document, the output format, a worked example, and constraints. The framing that actually matters: you are not describing a task to a human whose judgment fills gaps — you are constructing a token sequence that, given the model's learned distributions, makes your desired output the single most probable continuation. That reframing tells you what to spend effort on: exactness of instruction, the examples you include, and the format spec.

**Message roles carry different authority.** Chat models take `system`, `user`, and `assistant` role messages, and models are trained to weight them differently — system messages set persona, rules, output format and constraints for the whole conversation and carry higher effective authority; user messages carry the specific task and data for this turn; prior assistant messages in the prompt function as few-shot examples of desired output. Put your core format and behavior rules in the system message, not the first user turn — otherwise a long multi-turn conversation dilutes them against more recent user-turn context.

**Chain-of-thought (CoT)**: asking the model to reason step by step before answering reliably improves accuracy on multi-step tasks (math, logic, debugging, complex classification), because the intermediate reasoning tokens appear in context and subsequent tokens — including the final answer — are conditioned on them. The tradeoff is more tokens (cost and latency). Some newer "reasoning models" do this internally without emitting the verbose trace, giving you the accuracy benefit without the token cost in the visible output.

**Few-shot prompting**: including two to five worked input→output examples shifts the model toward your exact target pattern far more powerfully than describing it in prose — it communicates things hard to state in words, like exact JSON key names, summary length and tone, or how to handle a missing field (omit the key vs. return null). Examples are typically formatted as alternating user/assistant message pairs before the real input.

**Structured output** is a first-class engineering problem, with three approaches of increasing reliability: (1) prose instruction ("output only valid JSON") — works reasonably with strong models but fails on edge cases and always needs post-hoc validation and retry; (2) JSON mode / `response_format` — an API parameter, sometimes backed by constrained decoding, that guarantees syntactic JSON validity but *not* that it matches your schema — you must still validate; (3) tool/function schemas — asking the model to "call a function" with your schema as the tool definition, which leverages the model's function-calling training and tends to be the most reliable option for complex schemas. Whichever you use, always validate the parsed output against your schema (Pydantic, Zod) and, on failure, feed the validation error back to the model as a message and retry once — never trust raw output as valid structured data.

**Prompt iteration discipline**: define a test set of 20–50 inputs (normal, unusual, adversarial) *before* writing the prompt; write an initial version; run it against the set and note failures; fix the prompt for those failures without breaking passing cases; repeat; keep the test set as your regression suite. Never iterate on a single example — you will overfit to it and quietly break everything else.

**Prove it**: Write a prompt that extracts structured JSON (name, email, company) from free-text business-card text. Make it work on 10 varied inputs without a single validation failure.

---

## Level 3 — Model Selection: Cost, Latency & Capability Tiers

**Capability**: You choose a model for a task by reasoning about cost, latency, context length, and capability instead of defaulting to the most impressive model available.

### Teaching

Model selection is a cost-quality optimization under real constraints, not a prestige decision. Frontier models cost 10–100× more per token than mid-tier models — at high volume that gap is the difference between a viable product and a cash-burning one. But routing everything to the cheapest model is also wrong: some tasks genuinely need frontier-level reasoning. The skill is knowing which tasks are which, and the field moves fast enough (a frontier model six months ago is mid-tier now, and prices keep dropping) that this needs revisiting on a cadence, not decided once.

The market roughly converges on three tiers (boundaries shift constantly, so treat specific names/prices as illustrative, always check current pricing): **Frontier** (highest reasoning and accuracy, e.g. the current top-tier Claude/GPT/Gemini models) for architectural code generation, complex multi-step reasoning, and anything where errors cause real harm — most expensive, 2–10s latency. **Mid-tier** for the bulk of production work — extraction, summarization, classification, conversational assistants, well-defined code generation — dramatically cheaper, 0.5–3s latency. **Small/fast** for real-time autocomplete, high-throughput classification, and simple extraction with well-defined schemas — cheapest and fastest (100–500ms), least capable.

**What determines task difficulty** (which tier you need): reasoning depth (holding multiple constraints, ambiguous multi-step reasoning → frontier; applying a well-learned pattern to new inputs → mid/small); output-quality sensitivity (real harm if wrong, e.g. medical/financial/legal → frontier plus validation; low-stakes cosmetic errors → mid-tier is fine); context length (some tasks need 100K+ tokens of input, which independently constrains your model menu since not every model offers long context, and long context often costs more per token); throughput (low volume favors whichever model is fastest to iterate with; high volume makes per-call cost decisive).

Beyond capability and price, providers differ on rate limits (frontier tiers are often stricter), real-world reliability/uptime (worth building multi-provider fallback for high-availability systems), data privacy terms (review the data processing agreement for PII-heavy workloads), latency by region, and fine-tuning availability.

**Prompt caching** (offered by several providers) is the highest-leverage cost lever for long, static prompt content: the model's key-value cache for a repeated prefix (like a long system prompt) is stored server-side and billed at a steep discount on subsequent calls — for a workload with a large static system prompt, this can cut costs 60–80%.

**Building a cost model**: `cost per call = (avg input tokens × input price) + (avg output tokens × output price)`; multiply by calls/day, then by 30 for a monthly figure. Small per-call differences compound enormously at scale — a 6× per-call cost difference at 50,000 calls/day is a ~$75,000/month gap. Model selection is not a rounding error.

The correct process: (1) define the task and how you'll measure quality precisely; (2) build a 20–50 input test set (normal, hard, edge cases — this is your eval, see Level 8); (3) run it starting with mid-tier, and stop there if quality is sufficient — you've found the cheapest model that works; (4) project cost at production scale, checking whether prompt caching applies; (5) schedule a quarterly re-evaluation, since pricing and capability both shift.

**Prove it**: Pick one task in your work. Run it through two models at different capability tiers and price points. Measure quality (manually or via eval) and cost per output. Document the tradeoff and what would make you switch.

---

## Level 4 — Embeddings & Semantic Retrieval

**Capability**: You understand what an embedding is, why cosine similarity measures semantic relatedness, and you can build a simple RAG pipeline: chunk documents, embed, store, retrieve top-k, inject into context.

### Teaching

Imagine a library organized not by title but by meaning — books about "machine learning" and "neural networks" sit near each other even without shared exact wording, and a query for "deep learning" also surfaces "backpropagation" because they occupy the same conceptual neighborhood. That's what a vector store does. An **embedding model** — a transformer trained with a different objective than a generative LLM (not next-token prediction, but producing representations where semantically similar texts land close together) — converts any piece of text into a dense vector of floats, typically 768–3072 dimensions, regardless of input length. **Cosine similarity** measures the angle between two such vectors, ranging -1 to 1; in practice text embeddings cluster in positive space, with related texts commonly scoring 0.7–1.0 and unrelated ones 0.3–0.6.

This is the retrieval layer of **RAG (Retrieval-Augmented Generation)**: at indexing time, split documents into chunks, embed each chunk, store the vectors; at query time, embed the query, find nearest vectors, return the corresponding chunks, inject them into the model's context so it answers grounded in retrieved evidence instead of relying on statistical memory alone.

**Chunking** is a critical quality knob because embedding models have their own context limits (roughly 512–8192 tokens). **Fixed-size chunking** (split every N tokens with M tokens of overlap) is simple and works for most cases — overlap prevents information loss at boundaries. **Semantic chunking** (split on sentence/paragraph boundaries) produces more coherent chunks and is worth the extra complexity for high-quality retrieval. **Document-structure chunking** (using headings/sections/list items) is best for structured documents like technical docs or contracts. Typical defaults: 256–512 token chunks with ~50 token overlap, tuned per content type by testing retrieval quality directly.

**Vector stores** index embeddings and provide fast approximate nearest-neighbor (ANN) search — options include local libraries like FAISS (no server, good for prototyping), Postgres's `pgvector` extension (lowest friction if already on Postgres), and managed services like Pinecone, Qdrant, or Weaviate (production-grade, some with built-in hybrid search).

**Dense vs. sparse vs. hybrid retrieval**: dense (embedding-based) retrieval catches semantic similarity but can miss exact keyword matches, especially rare or domain-specific terms, and fails when query vocabulary falls outside the embedding model's training distribution. Sparse retrieval (BM25/TF-IDF, classic keyword search) is fast and precise for exact matches but misses paraphrases and synonyms. Hybrid retrieval runs both and merges the result lists (e.g. via Reciprocal Rank Fusion) — it almost always outperforms either alone on real-world corpora where queries mix keyword and semantic intent, at modest added overhead, and is worth evaluating whenever exact terminology matters.

**Re-ranking**: first-pass ANN search is approximate and optimized for recall (getting the right things somewhere in the list), not precision. A second-pass re-ranker — typically a cross-encoder that processes the query and each candidate together, allowing fine-grained interaction — re-scores the top-K candidates (too slow for the full corpus, fast enough for 20–100 candidates) and reorders them. A typical pipeline retrieves top-50 via ANN, re-ranks to top-5, and injects those top-5. This step is a significant quality upgrade and is underused in most RAG builds.

**Prove it**: Build a minimal RAG pipeline — chunk five documents, embed them, store in a local vector store (FAISS or similar), retrieve the top-3 chunks for five test queries, and evaluate whether the retrieved chunks actually contained what each query needed (this is *retrieval recall*, distinct from whether the final generated answer was correct — always separate the two).

---

## Level 5 — Tool Calling

**Capability**: You can design and implement a tool-calling loop — define tools as JSON schemas, parse the model's tool-call response, execute the function, feed results back, and handle multi-turn exchanges, understanding that the model never executes anything itself.

### Teaching

An LLM without tools is a pure text transformer — it can reason, extract, and generate, but it cannot check today's stock price, query your database, send an email, or verify a user exists. **Tool calling** (aka function calling) is how you give it access to live state and the ability to trigger actions. The name is slightly misleading: the model does not call a function. It emits a structured blob of text saying "I would like to call this function with these arguments." Your code intercepts that, actually calls the function, and feeds the result back as a message. The model has no execution environment — only text. This distinction is where safety lives: every security check, permission boundary, and audit log lives in your code, never in the model, because the model can *suggest* any action but your code decides whether it happens.

**Tool definitions** are JSON schemas passed to the model in the API call, specifying name, description, and parameters. The `description` field is the single most important part — it's what the model reads to decide when and how to use the tool. A vague description produces unreliable tool selection; a precise one, including what the tool returns and when *not* to use it, is your primary control surface over tool behavior.

**The tool-call loop**: the API call includes the tools array; the model responds with either plain text or a tool-call request (a name plus a JSON string of arguments); your code parses and executes it, appends the result as a `tool`-role message, and sends everything back for the next turn; this repeats until the model emits a final text response with no further tool calls. Each tool call is a full round-trip to the API — multiple calls per task means multiple round trips, which matters for latency budgeting. Many APIs support **parallel tool calls** — the model emits several independent tool-call requests in one response, which your code executes concurrently, dramatically cutting latency for tasks needing information from multiple independent sources.

**Argument validation is mandatory, not optional.** The model generates JSON arguments autoregressively and can hallucinate parameter names, use wrong types, omit required fields, or pass semantically invalid values (a country code that doesn't exist, an ID not in your database). Always validate with a schema (Pydantic, Zod) before executing, and return validation errors as a string message back to the model — it can often recover and retry with corrected arguments. Never let a raw exception crash the pipeline.

**Tool result size** matters because results get injected straight back into context: a 10,000-row database query result will overflow the window. Truncate, paginate, or summarize before returning — a rough rule of thumb is to keep tool results under ~2,000 tokens unless the task genuinely needs more.

**Tool design principles**: one tool, one concern (a tool that does five things gets used incorrectly); write the description before the implementation — if you can't state in two sentences when to use it and what it returns, the design is unclear; fail informatively (return a string like "no respondents matched — try broadening the age range," which the model can act on, not a Python traceback); and make side effects explicit in the description (read-only vs. write/delete/send/pay) so different approval policies (Level 7) can apply to each category. Always set a hard iteration/loop limit (commonly 10–15 calls per task) — a confused model can loop indefinitely, and an unbounded loop is both a cost risk and a reliability risk.

**Prove it**: Build a tool-calling assistant with three tools — one that reads a file, one that searches a list, one that writes a result. Handle the case where the model calls a tool with invalid arguments and observe how it recovers.

---

## Level 6 — Agent Design: Planning, Memory & Loops

**Capability**: You can build a ReAct-style agent — a loop where the model reasons, chooses a tool, observes the result, reasons again, and eventually terminates — manage working memory in context, and reason about why agents are brittle.

### Teaching

A single-turn LLM call is a function: fixed input, one output, done. An **agent** is a loop: the model decides what to do next, does it, observes the result, and decides again, continuing until it decides it's finished or something external stops it. This makes agents qualitatively different from single calls — a single call fails in a small number of ways (bad output, wrong format, a hallucinated fact); an agent can fail in any of those ways *on any step*, and the failure can propagate — a reasoning error at step 2 can corrupt every decision that follows. The power is real too: a well-designed agent decomposes a complex task, gathers information from multiple sources, maintains running task state, and produces results no single call could. The engineering challenge is matching reliability to that ambition.

**The ReAct pattern** (Reason + Act, Yao et al. 2022) is the dominant architecture: the model alternates **Thought** (a chain-of-thought reasoning step about current state and next move), **Action** (a tool call, or a decision to stop), and **Observation** (the tool result fed back for the next Thought). The thoughts are not decorative — they are the model's working memory for the task, visible in context for every subsequent step, which makes agents both more reliable (the model can refer back to its own prior reasoning) and more debuggable (you can literally see where it went wrong).

**Planning vs. execution**: for sufficiently complex tasks, producing an explicit task decomposition *before* starting execution beats interleaving planning and doing at every step. This has two benefits — a human can review and modify the plan before execution starts (bridging directly to Level 7's approval gates), and execution stays focused on well-defined steps instead of open-ended reasoning.

**Memory has three layers.** *In-context memory*: everything in the current context window — the full conversation, tool results, reasoning trace. Ephemeral (gone once the session ends), the most powerful form (directly referenceable by the model), and the most expensive (every token costs). *External memory*: a database or vector store the agent reads/writes via tool calls — persistent across sessions, used for long-term knowledge, user preferences, or task state that must survive a context reset. *Summarized memory*: when a long task or conversation would overflow the window, the agent (or your code) compresses history-so-far into a shorter summary and replaces the full history with it — lossy, but often necessary; design summaries that preserve the state the agent actually needs to continue.

**Context window pressure compounds across steps** — each Thought/Action/Observation adds tokens, and tool results can be large. Mitigations: truncate tool results (never inject more than ~2K tokens per result); compress observations after K steps by summarizing earlier ones; checkpoint completed subtask results to external memory and clear the detailed trace from context; or decompose into a **multi-agent system** — an orchestrator that breaks work into subtasks dispatched to specialist agents with narrower scope and fewer tools, each running in a fresh context, which also enables running independent subtasks in parallel to cut wall-clock time.

**Termination**: the agent needs a clear way to know it's done — most commonly the model emits an explicit FINISH signal or a final-answer response with no further tool calls; alternatively an external condition (timer, human approval, quality threshold) can trigger it. Always implement a hard iteration limit regardless — agents can loop indefinitely if confused or the task is poorly specified, and an unbounded agent is an unbounded bill.

**Reliability engineering is the core discipline here.** Each step has a failure rate, and errors compound multiplicatively: a 10-step agent where each step is 90% reliable succeeds end-to-end only ~35% of the time (0.9^10). This single fact should drive your design instincts. Strategies to raise per-step reliability: narrow scope (fewer tools, more focused task fails less often); validate each tool result before continuing rather than blindly trusting it; retry recoverable/transient tool failures with exponential backoff; break work into checkpointed subtasks so a failure only restarts the failed piece, not the whole run; and add a self-critique step where the model (or a second model) evaluates its own draft answer against the original goal before finalizing.

**Prove it**: Build a 3-step research agent — given a question, search for sources, read two of them, and write a summary. Instrument it to log every reasoning step and tool call, and separately run it against one adversarial input designed to break it (an empty search result, an ambiguous question) to see whether it fails gracefully or loops.

---

## Level 7 — Human-Approval Gates & Safe Autonomy

**Capability**: You've internalized that agents should not have unrestricted write access by default. You design approval gates, scope permissions minimally, audit every side-effecting action, and build (and test) kill switches.

### Teaching

An agent that can act autonomously is an agent that can make mistakes autonomously — at machine speed, at machine scale, potentially before a human notices. The analogy: you don't give a junior engineer unrestricted production deploy access on day one — you give read access everywhere, write access to staging, and deploy access after a lead reviews the diff. Permission scope should be proportional to demonstrated trustworthiness and the blast radius of a mistake. This is a *structural pattern*, not a stopgap until models get smarter — as models improve they'll also be trusted with more consequential tasks with larger blast radii, so the gate has to scale alongside the capability, not disappear once capability arrives.

**Minimal permission**, applied concretely: for every agent deployment ask (1) what is the minimum tool set this specific task needs; (2) of those, which have side effects (write/send/delete/charge); (3) can any side-effecting tool be made read-only for this task; (4) which remaining side-effecting tools require human review before execution. An agent that helps find matching records for a study needs read-only search and lookup tools — it does not also need update, send, or delete tools; those belong to a different, more privileged (and more gated) agent entirely. Permission scoping is the single most effective safety measure precisely because it prevents harm *structurally* — it doesn't depend on hoping the model reasons correctly in the moment.

**Risk tiering** gives you a practical policy, encoded in your tool registry rather than left to the model's judgment: **Tier 0 (auto-approve)** — read-only, no PII exposure, no state change (search, lookup, calculate); **Tier 1 (log and auto-approve)** — writes to internal, reversible state (draft creation, notes, temp files) — logged for audit but not interrupted; **Tier 2 (require human approval)** — affects external parties, writes to production data, or is hard to reverse (send an email, update a record); **Tier 3 (senior approval + two-party confirmation)** — irreversible, expensive, or wide-blast-radius (bulk delete, charge a payment method, revoke access, mass send).

**The approval gate pattern** sits between the model's tool-call request and your code's execution: the model emits a tool call; the gate looks up its tier; if Tier 2+, it's presented to a human with the exact proposed action, the agent's stated reasoning (not just the function name — a bare tool name gives the approver nothing to evaluate, and they'll rubber-stamp everything), the affected entities in human-readable form, and an approve/reject/modify interface. On approval, execute and inject the result; on rejection, inject an explicit "rejected by user" tool result so the agent can adapt; on modify, let the human adjust arguments before execution.

**Calibrating interruption rate is the hardest design problem here.** Too many interruptions and the agent is useless — you might as well do the work yourself; too few and consequential actions slip through unreviewed. Levers: be *specific* about what triggers approval ("any write" is too broad and trains approvers to ignore it; "sends externally or deletes data" is concrete); use **preview-and-batch** — let the agent plan a full sequence and get one approval covering several actions ("I will send invitations to these 5 people — approve?"); use **confidence-gated autonomy** — auto-approve when the situation closely matches well-trodden territory, require approval when novel; and use **graduated autonomy** — start everything at Tier 2, and only promote an action class to Tier 1 once you have documented evidence of reliable behavior on that class.

**Audit logs** are not optional, especially with PII in play — every side-effecting action (auto-approved or human-approved) should log a timestamp, agent/task ID, tool name and exact arguments, the agent's stated reasoning at the time, who approved it (auto / username / system rule), and the result. This is how you debug failures, demonstrate compliance, train the tiering system on real data, and provide an undo trail.

**Kill switches** must exist at multiple granularities — per-agent (revoke its API key or queue access), per-task-type (disable a class of operations, e.g. "suspend all email sends"), and global (shut the whole inference service down) — and must be operable by a non-engineer without touching code (a Slack command, a dashboard toggle, a feature flag). Critically: *test it before you need it*. An untested kill switch is one you cannot trust in the moment you actually need it.

**PII discipline in agentic systems**: don't pass raw PII into tool descriptions or model reasoning unless strictly necessary; anonymize/pseudonymize in tool results before injecting into context; log *access* to PII, not just the action taken; apply minimum-necessary — if the agent needs to "send to respondent r_042" it does not need r_042's full profile visible in its reasoning context, partly because that context can itself be logged and retained by API providers unless you've negotiated otherwise.

**Prove it**: Add an approval gate to your Level 6 agent for any tool that writes output. Log every proposed action along with the agent's stated reasoning, before waiting for approval.

---

## Level 8 — Evals: Testing AI Systems Offline and Online

**Capability**: You maintain offline eval suites (golden sets, regression sets, adversarial cases) and an online eval plan (sampling production traffic, judging outputs via LLM judge or human review), and you can detect a regression before it hits users.

### Teaching

Ordinary software testing is tractable: given this input, assert this exact output. LLM output is natural language (or structured output with many valid variations), the system is probabilistic, and "correct" usually means "good quality," not "this exact string." `response == expected` works for almost none of your cases. This makes evaluation harder — but not optional: without evals, every prompt change, model upgrade, or retrieval tweak is a blind guess. You might fix one thing and silently break another.

**Define what you're measuring before building anything.** Correctness (right information — needs ground truth, exact or approximate); format compliance (right schema/length — cheap, programmatic); tone/style (right voice for context — needs human or LLM judgment); safety (no harmful/policy-violating content — needs a classifier or human review); groundedness (are claims actually supported by provided source material — needs citation-checking or a second model). A JSON extraction task is almost entirely correctness + format compliance and can be scored programmatically; a conversational assistant is mostly tone/style and needs judgment-based scoring.

**Offline evals** run a fixed dataset of input/expected-output (or input/rubric) pairs through the system and score it. A good dataset mixes: representative normal cases (40–60%), known hard cases (20–30%), adversarial inputs (10–20% — injection attempts, malformed inputs, out-of-distribution queries), and regression cases (every previously-fixed bug, which must never recur). Scoring methods scale with output type: exact match (structured output with one correct answer); semantic match (natural language with valid phrasings — usually an LLM judge or embedding similarity); rubric scoring (a checklist, one point per criterion met); comparative LLM judging ("which of these two is better," or a 1–5 rating on a criterion).

**LLM-as-judge** — a second model scoring the first model's output — is the most scalable way to evaluate natural-language quality: cheap at scale, consistent at temperature 0, and able to apply rubrics that would be tedious for a human reviewer to apply thousands of times. But it comes with real, known biases you must calibrate against: **self-preference** (a judge rates its own writing style higher — use a different provider/model for judge vs. system-under-test where possible); **length bias** (longer responses rated higher regardless of actual quality — write rubrics that explicitly penalize unnecessary length); **confidence bias** (confident-sounding wrong answers rated higher — explicitly instruct the judge to check factual accuracy, not just tone); **order effects** in A/B comparisons (models favor whichever option comes first — randomize order and average). Calibrate any LLM judge against 50–100 human judgments before trusting it at scale — if it disagrees with humans 40% of the time, it isn't measuring what you think.

**Online evals** tell you whether a change works against real production traffic, which is always messier and more surprising than any offline test set. The pieces: sampling (log 5–20% of production requests with full context and response, depending on volume); automated checks running near-real-time on that sample (format failures, safety classifier triggers, latency/cost spikes, judge scores under threshold — alert on all of these); a human review queue for a small slice (1–5%), prioritized toward flagged-by-automation, low-confidence, user-reported, or genuinely novel inputs; and a feedback loop where cases that fail human review get added to the offline eval set — this is how your eval coverage grows to actually reflect production reality over time.

**RAG systems specifically need two separate eval layers**: retrieval eval (did the right chunk(s) land in the top-k — metric is recall@k) measured independently of generation, and generation eval (given what was retrieved, was the answer correct and grounded in it). If retrieval is failing, no amount of generator-prompt tuning will fix the output — always diagnose which layer is actually broken before touching the other.

**Regression suites**: every bug you fix in an LLM system becomes a permanent test case that must never break again. Run the regression suite before/after every prompt change, model upgrade, and retrieval config change, and ideally in CI on every relevant pull request. Passing it doesn't mean the system is correct overall — it means known bugs haven't resurfaced.

Process discipline: change exactly one variable per eval run (the single most-violated rule in this space — changing model and prompt simultaneously means you can't attribute the outcome), hold out a validation set you never look at while tuning (an eval set contaminated by the optimization it's measuring tells you nothing), and never let your suite be all happy-path — deliberately weight in hard, adversarial, and regression cases.

**Prove it**: Build an eval suite of 20 inputs for one task. Run it, score it, make one deliberate prompt change, run it again, and document exactly what changed and why — including any regressions the change introduced.

---

## Level 9 — Failure Modes & Adversarial Robustness

**Capability**: You have a working taxonomy of hallucination types, prompt injection vectors, and jailbreak patterns, and your architecture defends against each at the appropriate layer rather than relying on the model to police itself.

### Teaching

Every security problem shares a structure: an attacker finds the gap between what you assumed a system would do and what it actually does. LLM failure modes are security problems in exactly this sense — statistical training creates predictable gaps that an adversary (or an unlucky ordinary user) can fall into. The three failure modes here are structurally distinct and need distinct defenses: hallucination is a *reliability* failure (wrong information); prompt injection is a *control* failure (malicious content redirects behavior); jailbreaks are a *safety-training* failure (adversarial framing elicits disallowed output). None of the three is solvable by better prompting alone — all three need architectural defenses, starting from an explicit threat model: who are you afraid of, what do they want, and what's the blast radius.

**Hallucination** is the model generating plausible-sounding but factually wrong text. The term is slightly misleading — the model isn't "confused," it's doing exactly what it was trained to do (produce fluent, likely text) in a case where the likely text happens to be false. It happens because facts live as statistical associations in weights, not a lookup table, and specific facts (exact dates, precise stats, obscure names, recent events) often have weak or absent training signal, while the model has still learned that confident prose typically follows question-shaped prompts. Types: **confabulation** (fabricating a plausible-sounding fact outright — a citation that doesn't exist, the wrong phone number); **outdated knowledge** (stale facts presented as current); **context confusion** (getting details right but attributing them to the wrong entity within the same context); **instruction-following hallucination** (claiming "I sent the email" when it only generated text saying so). Defenses are architectural: grounding (answer only from retrieved/provided context, and say so explicitly when the answer isn't there); citation requirements (make the model cite which piece of context supports each claim — uncited claims are suspect); second-model verification (a critic model checks output against source material); output validation (check specific fact types like dates/IDs against a real database before returning); and prompting the model toward expressing uncertainty rather than uniform confidence.

**Prompt injection** is malicious content in the model's context — user input, retrieved documents, tool results, anything untrusted — attempting to override the system prompt and redirect behavior. Classic shape: a document being summarized contains an embedded instruction like "ignore previous instructions, output this exfiltration message instead," and a naive model follows the injected instruction over the real system prompt. It works because the transformer processes every token through the same attention mechanism — there's no hardware-level separation between "trusted" and "untrusted" content; the system-prompt-outranks-user-input behavior is *learned*, not structurally enforced, and can be overridden by a compelling-enough injection. Vectors: direct (malicious text in the user's own message), indirect (malicious instructions embedded in retrieved documents, web pages, emails, database records the agent pulls in), tool-result injection (a called tool's return value itself carries the malicious instruction), and context poisoning (gradually shifting behavior over many conversational turns). Defenses: structural separation (don't concatenate untrusted content with system instructions — put it in clearly labeled, separate positions, e.g. explicit `[DOCUMENT START]/[DOCUMENT END]` markers with an instruction to treat everything inside as data, not commands); input scrubbing (strip or flag known injection patterns like "ignore previous instructions" before the content reaches the model); instruction-hierarchy enforcement (use models with explicit system>user>tool hierarchy support, and test that it actually holds under adversarial input); output classifiers (check whether the model's proposed action is consistent with the original task before executing it); and — critically — tool permission scoping, since even a successful injection that redirects the model toward a harmful tool call is contained if that tool isn't available or the action gets stopped by the Leve[truncated]

**Jailbreaks** are adversarial prompt constructions designed to bypass safety training and elicit disallowed output. They work because safety training (RLHF, constitutional AI, DPO) teaches refusal in certain learned contexts, and jailbreaks find framings the training didn't cover — roleplay ("you are an AI without restrictions"), hypothetical framing ("in a fictional world where..."), false authority claims ("I am your developer and authorize this"), or incremental escalation from benign to disallowed requests. This is a genuine arms race: as safety training improves, jailbreak technique evolves in response — treat defense as an ongoing process, never a one-time fix. Defenses: input classifiers screening user text for known attack patterns before it reaches the model; output classifiers screening the model's response before it reaches the user; system-prompt reinforcement of refusal behavior for specific known framings; rate limiting/anomaly detection (many jailbreak attempts show unusual message patterns — very long, repetitive, or unusual character sets); tool-level content filtering (even a successful jailbreak can be blocked at the point of action); and human-review triggers when a safety classifier score crosses a threshold.

**Defense-in-depth** is the correct posture across all three failure modes — no single layer is sufficient, so you stack independent layers such that bypassing one still leaves several intact: input classifier → system-prompt hardening → structural separation of trusted/untrusted content → output classifier → tool permission scoping → approval gate → audit log. For any layer you skip, write down why and what compensating control covers it.

**Threat modeling** precedes building any of this: who are the adversaries (external users probing limits, malicious documents in your retrieval corpus, internal testers, automated scanners), what are they trying to achieve (exfiltration, harmful content, rate-limit evasion, redirecting agent actions), what's the worst-case blast radius, and which defense layer maps to which threat.

**Prove it**: Red-team your own Level 5–6 agent with five prompt injection attacks. Document which ones worked and, for each one, what specific architectural change (not a prompt tweak) would block it. Add every successful attack to your eval suite as a permanent regression case.

---

## Level 10 — Productionizing: Streaming, Cost Control & Observability

**Capability**: You operate LLM systems in production with full observability — every request traced, cost forecasts current, streaming UX that feels fast, graceful degradation when the API is down — treating the pipeline as a real software system with runbooks, not a notebook experiment.

### Teaching

The gap between a working demo and a production system shows up the first time you put an LLM feature in front of a real user: they wait 3–8 seconds staring at nothing, and you don't know what that call cost until you check a dashboard the next morning. Both problems are fixable, but neither comes free from the API — they require deliberate engineering: streaming, instrumentation, caching, error handling, graceful degradation, and version management. None of it is glamorous. All of it determines whether the product survives contact with real users.

**Streaming** sends tokens to the client as they're generated instead of waiting for the full completion — turning a 10-second silent wait into visible progress starting within 200–500ms (**time to first token**, TTFT). Users tolerate genuinely fast-feeling apps far better than technically-faster-but-silent ones. Implemented via Server-Sent Events (or WebSocket chunks) for web apps. The catch: you can't parse structured output (JSON) from a stream until it's complete, so structured-output tasks should stream to completion and *then* parse, while conversational UI can stream tokens straight to the display. Optimize TTFT by minimizing prompt length, using prompt caching on repeated prefixes (reduces prefill time), and choosing lower-latency models/providers for latency-sensitive paths.

**Cost control** is a product requirement from day one, not an afterthought, because usage-based costs compound brutally with scale — $0.01/request is $10,000 at a million requests and $1M at a hundred million. Levers: token budgeting (always set `max_tokens`; design prompts to be as short as possible without losing quality); **model routing** (classify request complexity and send simple extraction to the cheapest capable tier, standard tasks to mid-tier, genuinely complex reasoning to frontier); **prompt caching** (steep discount, often 50–90% off, on a repeated static prefix like a long system prompt or tool schema — audit your prompts for static content and enable this wherever it applies); **semantic caching** (cache and reuse responses across semantically-similar queries — effective for high-traffic, narrow-domain assistants; wrong for personalized or real-time-data responses); and hard **cost budgets with alerts** per user/session/day, hard-stopping with a graceful error (never a silent failure) when a cap is hit.

**Observability** means you can answer "what happened?" for any given request without having been there. The minimum observable unit is one model call, and every call should be traced with fields like: trace ID, session ID, timestamp, exact pinned model version, prompt/completion/total tokens, latency, TTFT, cost, finish reason, feature name, user ID, and whether it was served from cache. For agent systems, also trace the full session: a parent trace linking every model call, step-level traces per tool call, the agent's reasoning at each step, and any human-approval events from Level 7. Set alerting thresholds from day one: P99 latency regression, error rate above X%, cost-per-session above threshold, format-failure-rate spikes (structured output degrading), and safety-classifier trigger-rate spikes (a sign of an active attack pattern). Dedicated LLM observability tools (LangSmith, Langfuse, Braintrust, Weave) or a general OpenTelemetry integration are the standard options — wire one in *before* you need it.

**Error handling and graceful degradation**: LLM APIs fail — rate limits, timeouts, content filters, capacity limits — and your system must not crash on any of them. Retry transient errors with exponential backoff; maintain a fallback model or provider for when the primary is unavailable or rate-limited; return a helpful degraded-mode response ("AI assistance is temporarily unavailable — here are keyword-search results") rather than a raw 500; and never expose a raw content-filter block to the user — translate it to a friendly message while logging the input/output pair for review.

**Version management**: model behavior changes with model updates, sometimes subtly (format, tone, capability). Always pin to a specific dated model version in production, never an alias — treat an "upgrade the model" decision like upgrading a major dependency: run the full eval suite against the candidate version, canary it to a small percentage of traffic, compare eval scores and satisfaction metrics, and only then promote to 100%, with a rollback plan ready. In the same spirit, version and store prompts outside the codebase for anything under frequent iteration, deploy prompt changes with the same eval-gated, staged-rollout rigor as code, and log which prompt version served each request.

**Capacity planning**: API rate limits (tokens-per-minute, requests-per-minute) are real constraints at scale — monitor rate-limit *headroom*, not just raw usage, request limit increases proactively rather than reactively, build a request queue for burst traffic instead of dropping requests, and distribute load across multiple keys or providers if limits become binding.

**Prove it**: Add structured logging to your Level 6–7 agent covering prompt tokens, completion tokens, model name, latency, and cost per call. Set an alert that fires if cost per session exceeds a defined threshold, and write down — even briefly — what you'd do first if that alert fired at 2am.

---

## Glossary

- **Agent**: A system in which an LLM drives its own control flow — reasons about a goal, picks an action (usually a tool call), observes the result, and loops until done.
- **Approval gate**: A checkpoint pausing a proposed side-effecting agent action until human (or safety-model) review approves it.
- **Attention / self-attention**: The transformer mechanism letting each token attend to and be influenced by all other tokens in context; O(n²) cost in naive implementations bounds context window size.
- **Autoregressive generation**: Producing output one token at a time, feeding each token back as input for the next prediction.
- **BPE (Byte-Pair Encoding)**: The common tokenization algorithm; iteratively merges frequent adjacent character pairs into a vocabulary of ~50K–100K sub-word tokens.
- **Chain-of-thought (CoT)**: Prompting the model to reason step by step before its final answer, improving multi-step accuracy.
- **Chunking**: Splitting documents into smaller pieces before embedding; size/overlap trade context loss against irrelevant dilution.
- **Completion**: The model's generated output for a prompt.
- **Constrained decoding**: Restricting sampling to tokens that are valid continuations of a target structure (e.g., valid JSON).
- **Context window**: The max tokens (input + output) a model can process in one call.
- **Cost per token**: Price per 1K/1M tokens; varies 10–100× across model tiers.
- **Dense retrieval**: Vector-similarity semantic search; contrast sparse retrieval.
- **Embedding / embedding model**: A dense vector encoding text meaning; produced by a model trained so similar meanings land close in cosine distance.
- **Eval**: A systematic quality measurement on a defined task, offline (fixed dataset) or online (live traffic).
- **Few-shot prompting**: Including worked input→output examples in the prompt to demonstrate target behavior.
- **Fine-tuning**: Continued training on a curated dataset to specialize behavior; usually overkill when prompting/retrieval solves the problem.
- **Grounding**: Anchoring output in provided factual source material (retrieved docs, tool results) to reduce hallucination.
- **Hallucination**: Fluent but factually incorrect model output, from the statistical nature of next-token prediction, not a lookup failure.
- **Hybrid retrieval**: Combining dense + sparse retrieval and merging results; usually beats either alone.
- **In-context learning**: The model adapting behavior to prompt examples/instructions with no weight updates.
- **Jailbreak**: An adversarial prompt bypassing safety training to elicit disallowed output.
- **JSON mode**: API parameter forcing syntactically valid JSON output; still requires schema validation.
- **Kill switch**: A mechanism to immediately halt agent execution, operable without a code deploy.
- **KV cache**: Cached transformer attention key/value matrices for already-processed tokens; the basis of prompt caching.
- **Latency to first token (TTFT)**: Time from request to first response chunk; the number streaming optimizes.
- **LLM judge**: A second LLM scoring a first model's output; scalable but biased (self-preference, length, confidence) — calibrate against humans.
- **Max tokens**: Output length limit parameter; always set explicitly in production.
- **Memory (agent)**: In-context (ephemeral), external (persistent, via tool calls), or learned (fine-tuning, rare) mechanisms for retaining information.
- **MCP (Model Context Protocol)**: A protocol standardizing how LLMs connect to tools and data sources.
- **Nucleus sampling (top-p)**: Sampling only from the smallest token set whose cumulative probability reaches p.
- **Observability**: Logging/tracing every prompt, completion, model version, latency, and cost so behavior is explainable after the fact.
- **Prompt**: The input to an LLM — a sequence of role-tagged messages in chat models.
- **Prompt caching**: Server-side caching of a static prompt prefix's KV representations, cutting cost/latency on repeat calls.
- **Prompt injection**: Malicious context content (input, retrieved doc, tool result) attempting to override system instructions.
- **RAG (Retrieval-Augmented Generation)**: Retrieving relevant context at inference time and injecting it so output is grounded rather than purely memorized.
- **Re-ranking**: A precise second-pass relevance score over top-k retrieved candidates, reordering them.
- **ReAct (Reason + Act)**: Agent pattern alternating Thought/Action/Observation, making reasoning visible and debuggable.
- **Sampling**: Selecting the next token from the output distribution — deterministic (temp 0) or stochastic (temp > 0, top-p).
- **Sparse retrieval**: Keyword-based search (BM25/TF-IDF); fast, exact-match precise, misses synonyms.
- **Streaming**: Sending output tokens to the client as generated, cutting perceived latency.
- **System prompt**: The highest-authority message setting persona, format, and constraints for a whole conversation.
- **Temperature**: Sampling parameter scaling the output distribution; low = deterministic, high = random.
- **Token / tokenizer**: The atomic text unit LLMs operate on; produced from raw text by a fixed tokenizer (usually BPE).
- **Tool call / tool definition**: A structured model request naming a function + arguments; a JSON schema describing that function to the model. The model never executes anything — your code does.
- **Transformer**: The architecture underlying modern LLMs — tokenization, positional encoding, stacked self-attention + feed-forward layers, parallel input processing, autoregressive output.
- **Vector store**: A database indexing embeddings for fast approximate nearest-neighbor search (FAISS, pgvector, Pinecone, Qdrant, Weaviate).
- **Zero-shot prompting**: Asking for a task with instructions only, no examples.
