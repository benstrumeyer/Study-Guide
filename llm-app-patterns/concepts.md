# LLM Application Patterns — Concepts Ladder

This is the application layer: the code between your users and a model API. It is a companion to [LLM & Agent Engineering Fundamentals](../llm-agent-engineering/_index.md), which covers how the model itself works (tokens, sampling, prompting, embeddings). That guide answers *what is the model doing*; this one answers *how do I build a reliable, affordable, observable feature on top of it*.

The order is load-bearing. You cannot stream structured output (implied by Rung 2 + 3) before you can make a call (Rung 1). You cannot run a tool loop (Rung 5) before you can get structured output (Rung 3). You cannot route intelligently across models (Rung 10) before you can see what each call costs and how it fails (Rungs 7–9). Work them in order. A rung is not "done" when you can describe it — it is done when you can implement it under production constraints: a timeout, a budget, and traffic that does not care about your happy path.

The arc: **build the call → make it feel fast → make its output trustworthy → ground it in your data → let it act → let it loop → make it reliable → make it safe → make it affordable → operate it as a fleet.**

---

## Rung 1 — [Beginner] The LLM Call in Production

**Cluster: request/response, non-determinism, latency, cost**

The unit of everything that follows is a single model call, and the first job is to see it clearly. A call is a request — an ordered list of messages (system, user, assistant) plus parameters (model, temperature, max tokens) — and a response — generated text plus a usage record of input and output tokens. You put that call behind your own endpoint so the API key, the prompt, and the model choice stay on your server, and the client only sees your interface.

Three properties make this call unlike an ordinary function, and internalizing them now prevents most beginner outages. It is **nondeterministic**: the same input can produce different output, so you cannot write an exact-match test against it or assume a format holds. It is **slow and variable**: latency scales with output length and can be hundreds of milliseconds to many seconds, so a call with no timeout is a hung request waiting to happen. It is **metered**: every call costs money proportional to tokens in and out, so a loop that calls the model is a loop that spends money.

The beginner mistake is treating the call like `add(a, b)` — synchronous, instant, free, reliable. It is none of those. It is a paid, slow, fallible network request to someone else's server. Every later rung is a technique for managing one of those properties.

**Handle:** A model call is a paid, slow, nondeterministic network request — not a function.

→ [L01](./lessons/L01-the-llm-call-in-production.md)

---

## Rung 2 — [Beginner] Streaming Responses

**Cluster: SSE, token streaming, time-to-first-token, streaming UX**

A model that takes six seconds to write a paragraph feels broken if the user stares at a spinner for six seconds — and fast if the first words appear in 300ms and the rest flows in. Streaming is how you buy that perception. Instead of waiting for the full completion, you open a stream (Server-Sent Events is the common transport; WebSockets and chunked HTTP also work) and forward each token to the client as the model emits it.

The metric that matters is **time-to-first-token** (TTFT), not total time. Users tolerate a long total response if it starts immediately and moves; they abandon a short response that stalls silently. Streaming turns latency you cannot remove into latency the user does not feel.

Streaming complicates the parts of your stack that assumed a complete response. Cancellation matters: when the user navigates away or hits stop, you must close the stream and stop paying for tokens. Errors are harder: a failure can arrive *mid-stream*, after you have already shown the user half an answer, so you need a way to signal and recover. And streaming interacts awkwardly with structured output (Rung 3) — you cannot validate JSON that is not finished yet — which is why streaming and parsing are often reconciled by streaming prose to the user while assembling structure in the background.

**Handle:** Stream to win time-to-first-token; latency you cannot delete, you can hide.

→ [L02](./lessons/L02-streaming-responses.md)

---

## Rung 3 — [Novice] Structured Extraction & Output Contracts

**Cluster: JSON mode, schemas, validation, repair loops**

Most LLM features are not chatbots — they are functions that turn messy natural language into structured data your code can act on: an email into a task, a document into fields, a request into a route. For that, the model's output is a *contract*, and prose is not a contract. You need typed, schema-conformant output you can parse and trust.

The mechanism is a schema (a JSON Schema, a typed model, a function signature) supplied to the model, plus a mode that biases or constrains generation toward it: JSON mode, tool/function schemas, or constrained decoding. But biasing is not a guarantee. The discipline that makes this production-grade is **validate, then trust** — never the reverse. You parse the output against the schema, and on a validation failure you do not ship the bad data downstream; you repair (re-ask with the error) or retry, bounded so a stubborn input cannot loop forever.

Good extraction is mostly schema design: fields the model can fill accurately, explicit handling for "unknown" so the model has an honest out instead of a hallucinated value, and shapes flat enough that the model does not lose track. This rung is also the foundation for the next act: tool calling (Rung 5) is structured extraction pointed at *actions* instead of data.

**Handle:** The output is a contract; validate before you trust, repair before you ship.

→ [L03](./lessons/L03-structured-extraction.md)

---

## Rung 4 — [Novice] Retrieval Integration

**Cluster: context assembly, grounding, citations, RAG as a pattern**

A model answers from two sources: what it learned in training (parametric memory, frozen and often stale) and what you put in its context right now. For anything specific to your app, your user, or the last hour — your docs, your database, this account's history — you must supply it at call time. That is retrieval integration, and from the application side it is a *context assembly* problem more than a model problem.

The pattern: take the user's query, retrieve the most relevant pieces of your data (vector search, keyword search, a plain SQL lookup — retrieval is not only embeddings), and assemble them into the prompt under a token budget, then ask the model to answer *from the provided context* and cite what it used. Grounding the answer in supplied facts is the single most effective defense against hallucination in a knowledge feature.

The application-layer judgment is in the assembly: what order to place chunks, what to truncate when they do not fit, and how to keep retrieval failures distinct from generation failures — a wrong answer because retrieval returned nothing is a different bug from a wrong answer over good context, and you cannot fix either if your logs blur them. When the retrieved context is too thin, the right move is often to say so, not to let the model improvise. The retrieval machinery itself — chunking, embeddings, hybrid search, re-ranking — is covered in depth in [RAG](../rag/_index.md); here the focus is wiring it into a live feature.

**Handle:** Ground the answer in context you supply, and keep retrieval failures legible from generation failures.

→ [L04](./lessons/L04-retrieval-integration.md)

---

## Rung 5 — [Intermediate] Tool & Function-Calling Loops

**Cluster: tool schemas, execution, result injection, multi-tool**

This is where the model stops only producing text and starts *acting on the world* — through your code. You expose a set of tools as schemas (name, description, parameters). When the model decides it needs one, it does not run it; it emits a structured request naming the tool and its arguments. Your code intercepts that request, executes the real function, and injects the result back as a new message. The model reads the result and continues — another tool call, or a final answer.

The loop is the pattern: **call → model emits tool request → execute → inject result → call again → repeat until the model returns a final answer.** It is structured extraction (Rung 3) applied to actions: the tool call is a schema-conformant object you validate before executing, because the model can name a tool that does not exist or pass arguments that do not typecheck.

The production hazards live at the edges of the loop. A tool that throws must return an error the model can read and recover from, not crash the loop. A tool that returns a megabyte of JSON will blow the context window, so you summarize or paginate. The model may call the same tool twice or call tools in parallel, and it may keep calling tools without ever concluding — so you cap the loop. Handle those and you have a reliable tool-augmented feature; ignore them and you have a demo.

**Handle:** The model asks, your code acts; the loop is call → tool request → execute → inject → repeat, bounded and error-tolerant.

→ [L05](./lessons/L05-tool-calling-loops.md)

---

## Rung 6 — [Intermediate] The Agent Loop

**Cluster: plan-act-observe, termination, step budgets, working memory**

An agent is a tool loop that has been handed the steering wheel. Instead of you orchestrating a fixed sequence, the model decides what to do next each turn: it **plans** (reasons about the goal and the current state), **acts** (calls a tool), and **observes** (reads the result), then repeats until it judges the goal met. The plan-act-observe cycle is the same tool loop from Rung 5, but now the *control flow itself* is the model's output, which is powerful and dangerous in equal measure.

The danger is compounding error. Each step has a failure probability, and those probabilities multiply across a run — a ten-step task where each step is 90% reliable succeeds about a third of the time. So the engineering is mostly about *bounding and observing* the loop rather than making any single step smarter: a **step budget** so it cannot run forever, an explicit **termination condition** so it knows when it is done, and a logged trace of every plan, action, and observation so you can see where a run went wrong.

The other core problem is memory. The agent's working state — its accumulated reasoning and observations — lives in the context window and grows every step until it overflows. Managing that (summarizing older steps, offloading to external storage, resetting cleanly) is what separates an agent that handles a long task from one that forgets the goal halfway through. Agent design in depth lives in [LLM & Agent Engineering Fundamentals](../llm-agent-engineering/_index.md); here it is the application pattern of a bounded, observable, self-driving loop.

**Handle:** Hand the model the control flow — plan, act, observe — but cap the steps, define "done," and log every turn.

→ [L06](./lessons/L06-the-agent-loop.md)

---

## Rung 7 — [Advanced] Fallbacks, Retries & Timeouts

**Cluster: flaky calls, backoff, timeouts, provider failover, idempotency**

Everything so far assumed the call succeeds. In production it often does not: providers rate-limit you (429), time out, return 500s, degrade during incidents, or go fully dark for an hour. A feature is only as reliable as its behavior on the model's worst day, and this rung is about designing that behavior deliberately instead of discovering it in an outage.

The toolkit is classic distributed-systems resilience, applied to a uniquely flaky dependency. **Timeouts** on every call so a slow response cannot hang a request forever. **Retries with exponential backoff and jitter** for transient failures — but only for *retryable* errors (a timeout or 429), never for fatal ones (a malformed request, a content-policy block), and always bounded so you do not turn a provider hiccup into a self-inflicted retry storm. **Fallbacks** for when retrying will not help: a secondary model, a cheaper degraded answer, a cached response, or an honest "try again shortly." And **idempotency**, because a retried call that has side effects (through a tool) can double-charge or double-send unless the action is safe to repeat.

The subtle part is that streaming (Rung 2) and tool loops (Rungs 5–6) make failover harder: a failure can land mid-stream or mid-loop, and failing over cleanly means deciding what partial state to keep, replay, or discard. Getting this right is the difference between a feature that survives a provider outage and one that takes your product down with it.

**Handle:** Treat every call as flaky — timeout, retry the retryable with backoff, fall back when retry won't help, and keep side effects idempotent.

→ [L07](./lessons/L07-fallbacks-retries-timeouts.md)

---

## Rung 8 — [Advanced] Guardrails & Output Validation

**Cluster: input guardrails, output validation, policy enforcement, refusals**

A model call is an untrusted computation: the input may be adversarial and the output may be wrong, unsafe, or malicious. Guardrails are the validation layers you wrap around the call on both sides so that neither a bad input nor a bad output reaches somewhere it can do harm. This is the same *validate-before-trust* instinct from Rung 3, widened from "is the shape right" to "is this safe to act on."

On the **input** side: check and sanitize before spending a call — reject obvious abuse, strip or isolate untrusted content, and treat anything retrieved (Rung 4) or user-supplied as a potential prompt-injection vector that must never be allowed to override your system instructions. On the **output** side: validate structure, run safety and policy classification, and — the non-negotiable rule — never let raw model output drive a side effect without a gate between them. If the model's answer will send an email, run code, or change a record, something deterministic checks it first.

Two judgments make guardrails production-grade rather than theater. First, define behavior for the unhappy path: what your feature does when a call is refused, a guardrail blocks a response, or validation fails — a defined fallback, not an unhandled exception. Second, tune for the tension between safety and usefulness: guardrails that are too aggressive break valid cases and train users to route around you, and every check adds latency, so you layer them with cost in mind. The safety and adversarial content in depth is covered in [AI Safety & Guardrails](../ai-safety-and-guardrails/_index.md); here it is the applied pattern of validating every call in and out.

**Handle:** Validate both sides of the call; never let raw output drive a side effect without a gate.

→ [L08](./lessons/L08-guardrails-and-validation.md)

---

## Rung 9 — [Expert] Cost & Latency Budgets

**Cluster: model tiering, prompt caching, batching, token budgets**

By this rung you can build a feature that works, feels fast, acts, loops, survives failure, and stays safe. Now make it *affordable and fast enough to run at scale* — as a deliberate engineering target, not an afterthought you discover on the invoice. You set a cost and latency budget per request (and per user) and design the pipeline to hit it.

The levers, roughly in order of leverage. **Model tiering:** route each task to the cheapest model that is good enough — extraction and classification to a small fast model, hard reasoning to a frontier model — because frontier models cost 10–100× more per token. **Prompt caching:** when a large prefix (a system prompt, a big retrieved document, a few-shot block) is stable across calls, cache it so you pay full price once and a fraction thereafter — often the single biggest lever for conversational and RAG features. **Batching:** for non-interactive work (bulk extraction, offline evals), submit many requests together at a lower rate. **Token discipline:** cap `max_tokens` deliberately, trim context to what earns its place, and remember that output tokens usually cost more than input.

The expert skill is prediction and tradeoff: modeling per-request economics *before* shipping, reasoning about cost under bursty real traffic rather than a single call, and pricing the tradeoffs honestly — the caching-vs-freshness tension, and when a latency win is worth a quality or dollar cost. This rung produces the numbers and the tiering that the control plane (Rung 10) turns into a live policy.

**Handle:** Set a cost and latency budget per request, then tier, cache, batch, and cap tokens to hit it.

→ [L09](./lessons/L09-cost-and-latency-budgets.md)

---

## Rung 10 — [Master] The LLM Control Plane: Observability & Routing

**Cluster: end-to-end traces, token/cost tracking, multi-model routing, graceful degradation**

The master rung fuses two capabilities into one operating discipline: you cannot control what you cannot see, and once you can see it, you can route. Together they turn a pile of model calls into a *fleet* you operate.

**Observability** first, because it is the prerequisite. Every call is traced end-to-end — prompt, model and version, input and output tokens, cost, latency, tool calls, guardrail outcomes, and final result — and those traces roll up into token and cost tracking per feature, per user, and per model, with alerts on anomalies (a cost spike, a latency regression, a climbing failure rate). Without this, debugging a production LLM failure is archaeology and your budgets (Rung 9) are guesses. Tooling like OpenTelemetry-based tracing and LLM-specific observability platforms attach to your calls and record it all.

**Routing** is what that telemetry earns you. A routing layer sits in front of your models and picks one *per request* by the axes you now measure: capability needed (from tiering, Rung 9), cost and latency budget (Rung 9), and live availability (from your resilience and fallback logic, Rung 7). Multi-model routing is the synthesis of the whole ladder — tiering becomes a routing rule, fallback becomes a routing rule, budget becomes a routing rule — and it is what lets you add a model, shift traffic, absorb a price change, or ride out a provider outage by changing a policy instead of shipping code. Graceful degradation — a defined worse-but-working answer when the good path is unavailable — is the routing policy's floor.

The architect's judgment here is keeping that policy honest as models, prices, and failure patterns move underneath it, and knowing that the routing layer is itself a system to be observed, tested, and owned — not a clever `if` statement that rots. When you can do this and teach it, you are operating LLM applications at mastery.

**Handle:** Trace every call, then route each request by capability, cost, latency, and live availability — tiering, fallback, and budget all become one routing policy.

→ [L10](./lessons/L10-observability-and-routing.md)
