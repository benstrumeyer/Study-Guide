# The LLM Call in Production
> A single model call is a paid, slow, nondeterministic network request behind your endpoint — not a local function.

**Tier:** 1/10 - Beginner | **Lesson handle:** `the-llm-call-in-production`

## Intuition

You've called functions your whole career. You pass arguments, you get a return value, and — barring a bug — the same arguments give you the same answer, in microseconds, for free. Your brain has years of muscle memory built on that contract.

An LLM call breaks every part of it.

Think of it less like calling `Math.sqrt(16)` and more like emailing a very well-read contractor and waiting for a reply. The contractor is smart and usually gives you a good answer, but: the reply takes real time to arrive, you get billed for the exchange, the contractor might phrase things differently even if you ask the identical question twice, and every so often the contractor doesn't answer at all — got busy, dropped the request, or just sent back garbage. You wouldn't build a payment pipeline that assumes your contractor replies instantly, for free, identically, every time. Yet that's exactly the assumption baked into code that treats a model call like a function call.

This lesson is about relocating the LLM call in your mental model — out of "local, instant, deterministic, free" and into "remote, slow, probabilistic, metered." Everything else in this guide — streaming, retries, guardrails, cost budgets, observability — is a consequence of taking that relocation seriously. If you skip this lesson's lesson, you'll re-derive it painfully in production, usually during an incident.

## What's actually happening

When your code calls an LLM API, here is the real shape of the round trip, not the shape your abstraction library shows you:

**It's a network request to someone else's server.** Your process serializes a prompt (plus system instructions, tool schemas, conversation history) into JSON, opens an HTTPS connection to a provider's endpoint, and sends it. That request travels across the internet, waits in a queue on infrastructure you don't control, gets scheduled onto a GPU, and only then does any "thinking" happen. Every failure mode you already know from calling third-party HTTP APIs — DNS hiccups, TLS handshake stalls, connection resets, rate limiting, regional outages — applies here too. The model itself could be flawless and you'd still see failures from the network layer alone.

**It's slow, and the latency is structural, not incidental.** A local function returns in nanoseconds to microseconds. An LLM call returns in the range of hundreds of milliseconds to tens of seconds, and that range is wide because the dominant cost is autoregressive generation: the model produces output one token at a time, and each token's computation depends on every token before it. You cannot parallelize your way out of this the way you would with, say, a batch of independent database rows. A longer requested output is a longer wait, roughly linearly. This is why "just make it faster" isn't a tuning problem you solve once — it's a constant design pressure that shapes UX (see Lesson 2, Streaming Responses) and system architecture (see Lesson 9, Cost and Latency Budgets).

**It's nondeterministic, even at temperature 0.** Ask the same question twice and you can get differently worded — sometimes differently structured, sometimes differently correct — answers. Some of this is deliberate: sampling temperature and top-p settings introduce controlled randomness so outputs aren't robotically repetitive. But determinism isn't fully guaranteed even when you turn randomness all the way down, because floating-point operations on GPUs can execute in different orders depending on batching and hardware scheduling, and providers may route your request to different backend replicas or update the underlying model without changing the version string you asked for. The practical consequence: you cannot write a unit test that asserts an LLM call returns exact string `X`. You test *properties* of the output (does it parse as valid JSON? does it satisfy a schema? does it pass a rubric?), never exact equality.

**It's metered, and the meter runs on tokens, not requests.** Providers bill per token — input tokens and output tokens, usually at different rates, with output tokens costing meaningfully more per unit than input tokens. This means cost isn't a flat "$0.002 per call" the way a lot of SaaS APIs are priced; it scales with how much context you stuff into the prompt and how much the model chooses to write back. A prompt that includes a full document you didn't need, or a system instruction that invites a long rambling answer, is a cost decision, whether or not anyone made it consciously. This is a first-class engineering constraint, not a finance afterthought — it belongs in your design conversations the same way "what's the Big-O of this query" does.

**It can fail in ways a local function never does.** Beyond network errors, you'll see: rate limit rejections (HTTP 429) when you exceed your account's requests-per-minute or tokens-per-minute allotment; context length errors when your prompt plus expected output exceeds the model's context window; content filter rejections when input or output trips a safety system; and outright empty or truncated responses when the model hits a `max_tokens` ceiling mid-thought. None of these are "your code has a bug" in the traditional sense — they're expected operating conditions of a shared, metered, policy-governed service, and production code has to treat them as expected, not exceptional.

```mermaid
sequenceDiagram
    participant App as Your Backend
    participant API as Provider API
    participant GPU as Model / GPU Fleet

    App->>API: HTTPS request (prompt, params)
    Note over App,API: auth, network, TLS — can fail here
    API->>API: queue, rate-limit check
    Note over API: can reject here (429)
    API->>GPU: schedule generation
    GPU-->>API: tokens, one at a time
    Note over GPU: this is where the real latency lives
    API-->>App: response (or partial / truncated / error)
    Note over App: billed on input + output tokens either way
```
**Every hop between your code and the answer is a place latency, cost, and failure enter that a local function call never has.**

> **Common misconception:** "If I set `temperature=0`, I'll get the same output every time, so I can treat the call as deterministic." Temperature 0 makes the model *prefer* the single highest-probability token at each step, which makes output far more consistent — but it does not guarantee bit-for-bit identical output across calls. Backend load balancing, hardware nondeterminism in floating-point math, and silent provider-side model updates can all still produce different output for identical input. Treat every model call as probabilistic in your error handling and testing strategy, even at temperature 0.

## The workflow (copy this)

A minimal, honest mental checklist for wrapping any LLM call in production code — not the full retry/guardrail machinery (that's Lessons 7 and 8), just the baseline respect the call deserves:

1. **Name the budget before you write the call.** Decide, explicitly: what's the acceptable latency (P50 and a hard ceiling), what's the acceptable cost per call, and what happens if either is blown. Write these as comments or config, not tribal knowledge.
2. **Set a timeout.** Never let an LLM call block indefinitely. Pick a value based on your latency budget, not the SDK default — SDK defaults are often generous enough to hang a request for a minute or more.
3. **Treat every error type as an expected branch, not an exception path you'll get to later.** At minimum, distinguish: network/timeout errors, rate-limit errors, content-filter rejections, and "success but the content is empty or malformed."
4. **Log the token counts and cost of every call**, even in a throwaway prototype. You cannot reason about a cost problem you never measured (this seeds Lesson 10's observability work).
5. **Never assert exact string equality in a test.** Assert structure: valid JSON, required fields present, output within an expected length range, or — for a real evaluation — a rubric score above a threshold.
6. **Decide, per call site, whether nondeterminism is tolerable.** A summarization feature can vary in phrasing call to call and nobody notices. A call that decides "approve or deny this refund" varying between two different verdicts on identical input is a product bug waiting to be discovered by a customer.

## Produce the artifact

Take one LLM call you're about to write (or one that already exists in a project of yours) and fill this out. It should take five minutes and it will save you a debugging session later.

```
CALL: [what this call does, one sentence]

LATENCY BUDGET
  Acceptable P50: ____
  Hard timeout:   ____
  What happens if we blow the timeout: ____

COST BUDGET
  Rough input tokens per call: ____
  Rough output tokens per call: ____
  Acceptable $ per call: ____
  Calls per day/user (est.): ____

NONDETERMINISM TOLERANCE
  Can output legitimately vary call-to-call? [yes/no]
  If no, what guardrail enforces consistency? ____
  (if you don't have an answer yet, that's fine — flag it for Lesson 8)

FAILURE MODES I EXPECT TO HANDLE
  [ ] timeout / network error
  [ ] rate limit (429)
  [ ] content filter rejection
  [ ] empty or truncated output
  [ ] malformed output (if structured output is expected)

TEST STRATEGY
  What property will I assert instead of exact string match: ____
```

Filling this in for even one real call site will surface at least one thing you hadn't consciously decided — usually the timeout value or what to do when it fires.

## Pitfalls

- **Calling it in a hot loop like a cache lookup.** If a code path calls an LLM per row of a 10,000-row table with no batching and no async concurrency, you've built a job that takes hours and costs real money, when a five-minute redesign (batching, see Lesson 9) would have avoided it.
- **No timeout at all.** Relying on the SDK's default (or the underlying HTTP client's default, which can be very long or effectively unbounded) means one slow provider-side hiccup can hang a user-facing request far longer than any user will wait.
- **Testing with `assert response == "expected text"`.** This test will flake constantly and teach the team to distrust or delete tests rather than fix the assertion strategy.
- **Treating a 429 the same as a 500.** A rate limit is telling you to slow down and retry later, often with a `Retry-After` header — it is not the same failure as the service being down, and conflating them in your handling wastes the signal the API is giving you for free. (This gets systematic treatment in Lesson 7.)
- **Not logging token counts until there's a surprise bill.** By the time cost is a fire drill, you have no historical data to diagnose which feature or which prompt is the culprit.
- **Assuming "it worked in my manual test" means it will work at scale.** One call in a notebook tells you nothing about behavior under concurrent load, rate limits, or the long tail of malformed outputs you'll see across thousands of real users' inputs.
- **Forgetting that "the call succeeded" and "the call returned something useful" are different claims.** An HTTP 200 with an empty completion, a refusal, or output truncated mid-sentence by hitting `max_tokens` is a "successful" API call and a failed feature. Check content, not just status.

## Terms used

- **Token** — the unit models read and write in; roughly a word-piece (not exactly a word, not exactly a character). Pricing, context limits, and generation speed are all denominated in tokens.
- **Context window** — the maximum number of tokens (input plus output combined, for most providers) a single call can involve. Exceeding it is a hard error, not a warning.
- **Temperature** — a sampling parameter controlling how much randomness is injected into token selection; lower values favor the model's highest-probability choice, higher values favor more varied/creative output.
- **Latency** — wall-clock time from sending a request to receiving the (full or first) response. For LLM calls, dominated by sequential token generation, not network transit.
- **Rate limit** — a provider-enforced ceiling on requests-per-minute and/or tokens-per-minute for your account/key, returned as an HTTP 429 when exceeded.
- **`max_tokens`** — a request parameter capping how many tokens the model is allowed to generate; hitting it truncates the output mid-stream, which is different from the model choosing to stop.
- **Nondeterminism** — the property that identical input can produce different output across calls, arising from sampling randomness, floating-point execution order, and provider-side routing/versioning.
- **Idempotency** — the property that repeating an operation has the same effect as doing it once; LLM calls are *not* naturally idempotent (retrying can produce a different answer), which matters heavily once you add retries (Lesson 7).

## Going deeper

- Read your specific provider's API reference for the request/response fields you'll actually touch day to day: token usage reporting in the response body, the exact list of stop/finish reasons (e.g., `stop`, `length`, `content_filter`), and documented rate-limit tiers. This is worth doing once per provider, early, rather than discovering the fields by trial and error mid-incident.
- Look at your provider's status page and incident history. Seeing how often "the model is fine but the API had a 20-minute blip" actually happens will do more to install the right instincts than any amount of reading.
- Skim ahead to Lesson 7 (Fallbacks, Retries and Timeouts) and Lesson 9 (Cost and Latency Budgets) — this lesson is the "why," those are the "how."

## Check yourself

1. Why can't you write a unit test that asserts an LLM call returns an exact string, even at `temperature=0`?
2. Name three distinct failure modes an LLM call can hit that a typical local function call never can.
3. Why is LLM latency described as "structural" rather than something you can simply optimize away with better code?
4. What's the difference between an API call that "succeeded" and one that "returned something useful," and why does that distinction matter for error handling?
5. Why does token count — not request count — matter most for cost reasoning?

<details><summary>Answers</summary>

1. Even at temperature 0, output isn't guaranteed to be bit-identical across calls because of floating-point execution-order differences on GPUs, load-balancing across backend replicas, and silent provider-side model updates. Tests must assert structural properties (valid JSON, required fields, length bounds, rubric score) instead of exact equality.
2. Any three of: network/connection errors, rate limiting (429), content filter rejections, context-length-exceeded errors, empty/truncated output from hitting `max_tokens`, or provider outages/degraded service.
3. Because the dominant cost is autoregressive generation — each output token's computation depends on all prior tokens, so generation is inherently sequential per request. You can't parallelize a single response's token stream the way you'd parallelize independent work; you can only mitigate the *perceived* latency (streaming) or reduce total tokens generated (shorter, tiered, cached).
4. "Succeeded" means the HTTP call returned a 200-level response. "Returned something useful" means the content itself is non-empty, complete (not truncated by `max_tokens`), and not a refusal. Error handling that only checks HTTP status will silently ship broken features whenever the call "succeeds" with bad content.
5. Because pricing is denominated per token (input and output billed separately, usually at different rates), not per request. A single call with a huge prompt or a long generated answer can cost far more than many calls with small prompts and short answers — so "calls per day" is a poor proxy for cost; token volume is the real meter.

</details>

## TL;DR

- An LLM call is a metered, remote, nondeterministic network request — not a local function — and every downstream pattern in this guide follows from taking that seriously.
- Latency is structural (sequential token generation), not a bug you can patch away; it shapes UX decisions like streaming.
- Nondeterminism persists even at temperature 0, due to floating-point execution order and provider-side routing/versioning — never test with exact string equality.
- Cost is billed per token (input and output separately), not per request — log token counts from day one.
- Failure modes unique to LLM calls: rate limits (429), context-length-exceeded, content filter rejections, and silent truncation via `max_tokens` — all expected operating conditions, not edge cases.
- "The call succeeded" (HTTP 200) and "the call returned something useful" (real, complete, non-refused content) are different claims — check both.
- Always set an explicit timeout; never rely on SDK defaults for a user-facing path.
- Before writing a call, name its latency budget, cost budget, and nondeterminism tolerance explicitly — don't let them be implicit.
