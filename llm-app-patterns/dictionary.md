# LLM Application Patterns — Dictionary

**agent** — An application pattern where an LLM is given tools and run in a loop, deciding what actions to take based on prior results, rather than producing one-shot output. The LLM effectively drives its own control flow.

**assistant message** — A message in the chat-format conversation history authored by the model itself, typically its prior replies. Included in later calls so the model has continuity with what it already said.

**backpressure** — The condition where a consumer (client, UI, downstream service) can't keep up with the rate a producer (the streaming LLM response) is sending data, requiring buffering, slowing, or dropping to avoid overload.

**chunking** — Splitting source documents into smaller pieces before embedding/indexing them for retrieval, so each piece is small enough to be relevant and fit within context when retrieved.

**citations** — References attached to generated output that point back to the specific source passages used, letting a user verify grounded claims rather than trusting the model's assertion alone.

**completion** — The text (or structured output) an LLM generates in response to a prompt; the "answer" half of a request/response pair.

**compounding error** — In multi-step agent loops, small mistakes or misunderstandings from early steps accumulate and amplify across later steps, since each step conditions on the (possibly flawed) output of the ones before it.

**constrained decoding** — A generation-time technique where the model's token choices are restricted at each step to only those that keep the output valid against a grammar or schema, guaranteeing well-formed structured output rather than hoping for it.

**context assembly** — The process of gathering and formatting the pieces (retrieved documents, conversation history, tool results, instructions) that get placed into the prompt sent to the model.

**context window** — The maximum number of tokens (input + output combined, depending on provider) a model can attend to in a single call. Content beyond it is truncated or rejected.

**cost per request** — The dollar cost of a single LLM call, driven by input/output token counts and the per-token price of the model used.

**end-to-end trace** — A recorded, ordered view of everything that happened while handling one request — LLM calls, tool calls, retries — used for debugging and observability.

**exponential backoff** — A retry strategy where the wait time between successive retry attempts grows exponentially (e.g., 1s, 2s, 4s, 8s), used to avoid hammering a rate-limited or failing service.

**function calling** — See tool calling; some providers use "function calling" as the specific term for the mechanism where the model outputs a structured call to a named function with arguments.

**graceful degradation** — Designing a system to fall back to a reduced but still useful behavior (a simpler answer, a cached response, a smaller model) when the primary LLM path fails or is unavailable, instead of failing outright.

**grounding** — Anchoring an LLM's output in specific, verifiable source material (retrieved documents, tool results) rather than letting it answer purely from its trained parameters, to reduce hallucination.

**guardrails** — Checks and constraints wrapped around an LLM call — on input, output, or both — that catch unsafe, off-policy, or malformed content before it reaches the user or a downstream system.

**hallucination** — When an LLM generates content that is fabricated or factually wrong but stated with the same confidence as correct output, often because it isn't grounded in real source material.

**idempotency** — The property that retrying the same request multiple times (e.g., after a timeout where you don't know if the first attempt succeeded) produces the same end result as doing it once, rather than duplicating side effects.

**input validation** — Checking that data being sent to an LLM (or received from a user before it reaches the LLM) is well-formed and within expected bounds before processing continues.

**jitter** — Random variation added to retry-delay timing (often combined with exponential backoff) so that many clients retrying after a shared failure don't all retry at the exact same moment and re-trigger the overload.

**JSON mode** — A provider feature that constrains the model's output to be syntactically valid JSON, without necessarily enforcing a specific schema.

**JSON Schema** — A specification format for describing the expected shape (fields, types, required keys) of a JSON object, commonly used to define the structured output or tool-argument contract an LLM must produce.

**LLM call** — A single request/response round trip to a language model: a prompt goes in, a completion comes out.

**LLM-as-judge** — Using a (typically separate or higher-tier) LLM call to evaluate the quality, correctness, or policy-compliance of another LLM's output, as a scalable alternative to human review.

**max tokens** — A request parameter that caps how many tokens the model is allowed to generate in its completion, used to bound cost, latency, and runaway output.

**model tiering** — Using different model sizes/capabilities for different requests based on task difficulty or budget — e.g., a cheap fast model for simple classification, a larger model for complex reasoning.

**multi-model routing** — Sending different requests to different LLM providers or models based on criteria like cost, latency, capability, or availability, rather than hardcoding one model for everything.

**nondeterminism** — The property that an LLM can return different completions for the identical prompt across repeated calls, due to sampling and, at nonzero temperature, randomness in token selection.

**observability** — The general practice of instrumenting an LLM application (logs, traces, metrics) so its internal behavior — what was sent, what came back, how long it took, what it cost — can be inspected after the fact.

**OpenTelemetry** — An open standard and toolset for emitting traces, metrics, and logs in a vendor-neutral format, commonly used to instrument LLM application observability so data can flow into any compatible backend.

**output contract** — The agreed-upon shape (schema, format, required fields) that an LLM's output must conform to for downstream code to consume it reliably.

**output validation** — Checking that an LLM's completion actually conforms to the expected output contract (schema, allowed values, safety policy) before it is used or shown to a user.

**parallel tool calls** — A single model turn that requests multiple tool invocations at once (rather than one at a time), which the calling application can execute concurrently before returning all results together.

**plan-act-observe** — A loop pattern for agents: the model plans a next step, acts (often via a tool call), observes the result, and repeats — the basic control-flow shape underlying most agent loops.

**policy enforcement** — Applying business, safety, or compliance rules to what an LLM is allowed to say or do, checked either before the call (input) or after (output), or both.

**prompt caching** — A provider feature that reuses the processed representation of a repeated prompt prefix across calls, reducing latency and cost when large, unchanging context (like a system message or long document) is sent repeatedly.

**prompt injection** — An attack where untrusted input (from a user, a retrieved document, or a tool result) contains text crafted to hijack the model's instructions, causing it to ignore its original system prompt or take unintended actions.

**provider failover** — Automatically switching to a backup LLM provider or model when the primary one is down, erroring, or rate-limited, to keep the application available.

**rate limiting (429)** — A provider-imposed cap on how many requests or tokens can be sent in a given time window; exceeding it returns an HTTP 429 response that the caller must handle (typically via retry with backoff).

**refusal handling** — Detecting when a model declines to answer (due to safety training or policy) and handling that case gracefully in the application, rather than treating the refusal text as a normal answer.

**repair loop** — A pattern where, if an LLM's output fails schema/output validation, the application feeds the error back to the model and asks it to correct its own output, repeating until it validates or a retry limit is hit.

**request batching** — Grouping multiple independent LLM requests together (where the provider or infrastructure supports it) to improve throughput or reduce per-request overhead, often at the cost of latency for individual items.

**retrieval-augmented generation (RAG)** — A pattern where relevant documents are retrieved (typically via search or vector similarity) and inserted into the prompt so the LLM's answer is grounded in that retrieved content rather than relying solely on its trained knowledge.

**retry** — Reissuing a failed LLM call (due to a transient error, timeout, or rate limit) in hopes it succeeds on a subsequent attempt, usually combined with backoff and a maximum attempt count.

**routing policy** — The rules or logic that decide which model or provider a given request should be sent to under multi-model routing (e.g., based on task type, cost ceiling, or observed latency).

**schema validation** — Programmatically checking that a piece of data (typically an LLM's structured output) matches a defined schema before trusting or using it.

**Server-Sent Events (SSE)** — An HTTP-based protocol for a server to push a stream of incremental text events to a client over a single long-lived connection; the common transport mechanism for streaming LLM completions to a browser or app.

**span** — A single named, timed unit of work within an end-to-end trace (e.g., "call retrieval," "call LLM," "call tool"), the building block traces are composed of.

**step budget** — A cap on how many iterations (tool calls, plan-act-observe cycles) an agent loop is allowed to run before it's forced to stop, protecting against runaway loops.

**stream cancellation** — The ability for a client to stop an in-progress streaming LLM response early (e.g., the user navigates away or interrupts), releasing server resources rather than letting generation run to completion unused.

**streaming** — Returning an LLM's completion incrementally, token by token or chunk by chunk, as it's generated, rather than waiting for the full response before sending anything back to the caller.

**structured output** — LLM output formatted to conform to a defined schema (JSON, XML, etc.) so it can be parsed and consumed programmatically, rather than free-form prose.

**system message** — A message in the chat-format conversation that sets the model's behavior, role, or instructions for the whole conversation, distinct from and typically prioritized above user messages.

**temperature** — A sampling parameter controlling how random token selection is during generation; lower values make output more deterministic/focused, higher values make it more varied/creative.

**termination condition** — The rule that tells an agent loop when to stop — e.g., the task is complete, a step budget is hit, or the model signals it's done — as opposed to looping indefinitely.

**time-to-first-token (TTFT)** — The latency between sending a request and receiving the first token of the streamed response; a key perceived-responsiveness metric distinct from total completion time.

**timeout** — A maximum duration allowed for an LLM call (or a step in an agent loop) before it's aborted and treated as a failure, preventing indefinite hangs.

**token** — The basic unit of text an LLM processes and generates (roughly a word-piece); prompts and completions are measured, priced, and bounded in tokens.

**token and cost tracking** — Recording how many tokens (and therefore how much money) each LLM call consumes, typically per request and aggregated over time, for budgeting and observability.

**token budget** — A planned or enforced cap on total tokens (input plus output) an application allows for a request or session, used to control cost and stay within the context window.

**token streaming** — The specific act of sending generated tokens to the client one at a time (or in small batches) as they're produced, the mechanism underlying the streaming pattern.

**token usage** — The count of input and output tokens consumed by a given LLM call, typically returned by the provider and used for cost calculation and monitoring.

**tool calling** — A pattern where the model, instead of only returning text, can output a structured request to invoke an external function/tool with specific arguments, which the application executes and feeds results back to the model.

**tool result injection** — Taking the output of an executed tool call and inserting it back into the conversation context (as a message) so the model can see it and continue reasoning or respond to the user.

**tool schema** — The structured definition (name, description, parameters, typically as JSON Schema) that tells the model what a tool does and what arguments it expects, so it can call the tool correctly.

**tool-calling loop** — The repeated cycle of the model requesting a tool call, the application executing it and injecting the result, and the model continuing — until the model produces a final answer instead of another tool call.

**user message** — A message in the chat-format conversation authored by the end user (or the application on their behalf), representing the input the model is responding to.

**working memory** — The information an agent keeps available across steps of a loop (recent tool results, intermediate conclusions) — the practical, often context-window-limited, "state" it reasons over turn to turn.
