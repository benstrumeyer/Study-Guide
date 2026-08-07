# LLM Application Patterns

> Production patterns for LLM features.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [The LLM Call in Production](./lessons/L01-the-llm-call-in-production.md) | A single model call is a paid, slow, nondeterministic network request behind your endpoint — not a local function. |
| 2 | [Streaming Responses](./lessons/L02-streaming-responses.md) | Stream tokens as they generate (SSE) to win time-to-first-token and hide latency you cannot remove. |
| 3 | [Structured Extraction & Output Contracts](./lessons/L03-structured-extraction.md) | Get typed, schema-conformant output from the model and validate-then-trust, repairing before shipping bad data. |
| 4 | [Retrieval Integration](./lessons/L04-retrieval-integration.md) | Assemble your app's own data into the prompt under a token budget so the model answers grounded and cited. |
| 5 | [Tool & Function-Calling Loops](./lessons/L05-tool-calling-loops.md) | The model emits schema-conformant tool requests; your code executes and injects results in a bounded, error-tolerant loop. |
| 6 | [The Agent Loop](./lessons/L06-the-agent-loop.md) | Hand the model its own control flow — plan, act, observe — capped by a step budget, a termination condition, and a logged trace. |
| 7 | [Fallbacks, Retries & Timeouts](./lessons/L07-fallbacks-retries-timeouts.md) | Treat every call as flaky: timeout, retry the retryable with backoff, fall back when retry won't help, keep side effects idempotent. |
| 8 | [Guardrails & Output Validation](./lessons/L08-guardrails-and-validation.md) | Wrap the call in input and output validation; never let raw model output drive a side effect without a gate. |
| 9 | [Cost & Latency Budgets](./lessons/L09-cost-and-latency-budgets.md) | Set a per-request cost and latency budget, then hit it with model tiering, prompt caching, batching, and token discipline. |
| 10 | [The LLM Control Plane: Observability & Routing](./lessons/L10-observability-and-routing.md) | Trace every call end-to-end, then route each request by capability, cost, latency, and live availability — tiering, fallback, and budget as one policy. |
