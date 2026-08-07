# Fallbacks, Retries & Timeouts
> Treat every model call as a flaky network request: bound how long you'll wait, retry what's worth retrying, fall back when retrying won't help, and never let a retry double-charge a side effect.

**Tier:** 7/10 - Advanced | **Lesson handle:** `fallbacks-retries-timeouts`

## Intuition

You already know how to handle a flaky HTTP dependency. You set a timeout so a slow call doesn't hang your request thread forever. You retry the calls that fail for transient reasons — a dropped connection, a 503 — but you don't retry the ones that failed because the request itself was bad, because retrying those just fails again, slower. You back off between retries so you don't hammer a struggling service into the ground. And if the dependency is down for real, you have a fallback: a cached answer, a degraded response, a different provider — something better than a spinner that never resolves.

An LLM call is exactly this kind of dependency, except flakier, slower, and more expensive per attempt than the average API call. It can time out because the model is thinking hard, get rate-limited because you're sharing capacity with every other customer, return a 5xx because the provider's infrastructure hiccuped, or — the case with no clean HTTP-world analog — return a 200 with a response that's subtly wrong: truncated JSON, a refusal, an empty completion, a tool call that doesn't match your schema. Some of these are worth retrying. Some are worth falling back on. Treating "call the model" as a black box that either works or throws, with no plan for the space in between, is how a demo that worked in your terminal turns into a production feature that hangs for thirty seconds and then 500s for one user in a hundred.

This lesson is not about writing new correctness logic — Lesson 3 already taught you to validate output shape, and Lesson 8 covers gating unsafe output. This lesson is about the *harness* around the call: the discipline of bounding time, deciding what's retryable, backing off, falling back, and keeping your side effects safe when a request that "failed" actually succeeded on the provider's side after your client gave up.

## What's actually happening

Every LLM call your code makes travels through several layers that can each fail independently, and each layer fails for a different reason with a different correct response.

**The transport layer** is a plain HTTP(S) request to the provider's API, subject to everything a network request is subject to: DNS hiccups, TCP resets, TLS handshake failures, dropped connections mid-stream. These are almost always safe to retry — nothing happened on the far side.

**The provider's queue and inference layer** is where rate limits (HTTP 429), overload (503, "server is currently overloaded"), and hard provider outages (5xx) live. Rate limits and overload are retryable, but naively — retrying instantly makes them worse, since a burst of clients all retrying at once *is* the thing that causes overload. This is why backoff exists: each retry should wait longer than the last, and ideally with a random jitter, so a fleet of clients backing off from the same outage don't all retry in lockstep and re-create the spike that caused the outage.

**Generation itself** can simply take too long. A model reasoning through a hard prompt, or generating a long completion, can blow past whatever latency budget your product promised the user. This is a timeout, not a transport failure — the connection is healthy, the model is just still working. Whether you retry a timeout is a judgment call: retrying a timeout on a slow model with a slow prompt often just produces a second timeout.

**The response itself** can come back with HTTP 200 and still be unusable to you: truncated because it hit a token limit mid-JSON-object, a refusal where you expected structured data, an empty string, a tool call with malformed arguments. This is a semantic failure layered on a transport success, and it needs its own retry logic — usually "ask again, maybe with a note about what went wrong" — separate from the network-retry logic, because a network retry library has no idea the *content* was the problem.

The critical judgment call underneath all of this is: **retryable versus non-retryable**. A request that failed because the network blipped will very likely succeed if you just ask again. A request that failed because you sent a prompt that violates the provider's content policy, or a payload that's simply malformed, will fail again in exactly the same way every time you retry it — you're paying for guaranteed failures. Sorting failures into these two buckets, correctly, is most of what makes a retry policy good instead of merely present.

> **Common misconception:** "More retries is safer." A retry loop with no cap, no backoff, and no distinction between retryable and non-retryable errors is not a safety net — it's a way to turn one failed request into five expensive failed requests, each one adding its own latency to a user who's already waited too long for the first one. A retry policy that doesn't know when to stop is worse than no retry policy, because it hides the failure instead of surfacing it quickly.

The other piece that trips people up: **retries and side effects don't mix safely unless you make them.** Say your agent loop (Lesson 6) calls a tool that charges a customer's card, and the model call that decided to invoke that tool times out from your client's point of view — but the provider actually finished generating and the tool call already fired on a previous attempt inside your loop. Or say the *tool call itself* succeeded (the charge went through) but your process crashed or the network dropped before your code recorded that success. A naive retry re-runs the whole step, and the customer gets charged twice. The fix is **idempotency**: give every side-effecting operation a unique key derived from the logical request (not the retry attempt), and require the downstream system — your database, the payment API, the email sender — to treat a repeated call with the same key as a no-op the second time. This is not an LLM-specific technique, but LLM calls make idempotency non-optional in a way plain API calls often don't, because LLM latency and failure rates are high enough that retries are the norm, not the exception.

Fallback is the layer above retry: what do you do when retrying has been tried and hasn't worked, or when you already know retrying is pointless? A fallback is a *different* path to an acceptable answer — a smaller or different model, a cached previous response, a canned degraded message, a queued "we'll get back to you" — not just "try the exact same thing again." Reaching for a fallback too early wastes the cheap path (a transient blip that a single retry would have fixed); reaching for it too late means the user sat through every retry's latency before seeing anything. The budget you set in Lesson 9 is what tells you when to stop retrying and fall back instead — you don't have infinite time, so the retry policy has to fail fast enough to leave room for a fallback within the same request.

```mermaid
flowchart TD
    A[Call the model] --> B{Result?}
    B -->|Transport error / 5xx / 429| C{Retries left AND within budget?}
    B -->|Timeout| D{Worth one retry?}
    B -->|4xx: bad request, auth, content policy| E[Do not retry]
    B -->|200 but malformed / empty output| F{Retries left AND within budget?}
    B -->|Valid output| G[Return result]

    C -->|Yes| H[Backoff + jitter, retry]
    C -->|No| I[Fall back]
    D -->|Yes, once| H
    D -->|No| I
    F -->|Yes| H
    F -->|No| I
    H --> A
    E --> I
    I --> J{Fallback available?}
    J -->|Yes: smaller model, cache, canned response| K[Return degraded result, log it]
    J -->|No| L[Surface failure to caller cleanly]
```
**The classifier at the top — retryable vs. not, and budget remaining — decides everything downstream; retrying blindly or falling back too early both cost you.**

## The workflow (copy this)

1. **Set a hard timeout per call, sized to your product's latency budget** — not to what the model "usually" takes. Streaming (Lesson 2) helps here: a time-to-first-token timeout catches a hung request fast even when total generation time is legitimately long.
2. **Classify every failure as retryable or not** before deciding anything else. Retryable: connection errors, timeouts (with caution), 429, 5xx, and semantically malformed 200s. Non-retryable: 400s from a malformed request, 401/403 auth failures, content-policy rejections — these fail the same way every time, so retrying is pure waste. Check your provider's error codes; don't guess.
3. **Retry retryable failures with capped exponential backoff and jitter** — a small fixed number of attempts (commonly 2-4), each wait roughly doubling from the last, each wait randomized within a range so simultaneous retries from many callers don't stack. Total retry time must fit inside the latency budget you set in step 1, with room left over for a fallback.
4. **Give side-effecting steps an idempotency key** derived from the logical operation (request ID, not attempt number) before you ever retry anything that writes, charges, sends, or triggers. Confirm the downstream system honors it, or add your own dedup check (e.g., "has this request ID already been processed?") before firing the side effect.
5. **Define a fallback path in advance, not during the incident** — a cheaper/faster model, a cached prior answer, a static degraded response, or a queued async retry with the user notified. Decide the trigger condition (retries exhausted, or budget exhausted, whichever comes first) before you ship, not while debugging a live outage.
6. **Log every attempt** — which layer failed, how many retries fired, whether you fell back, and the total wall-clock time — so you can tell an isolated blip from a systemic problem (this feeds directly into Lesson 10's observability).
7. **Test the failure paths, not just the happy path.** Inject a timeout, inject a 429, inject a malformed response, and confirm your retry/fallback logic actually does what you designed — untested error handling is a guess, not a guarantee.

## Produce the artifact

Write out, for one real LLM call in your system (or a call you're about to add), a **failure-handling table** — the artifact that forces you to actually make the retryable/non-retryable and retry/fallback decisions instead of leaving them implicit in a generic try/catch. One row per failure mode you can realistically hit:

| Failure mode | Retryable? | Backoff/attempts | Idempotency needed? | Fallback |
|---|---|---|---|---|
| Connection timeout | Yes | 2 retries, 500ms→2s + jitter | Yes, if step has a side effect | Smaller/faster model |
| HTTP 429 rate limit | Yes | 3 retries, 1s→8s + jitter | N/A | Queue + retry later, or degrade |
| HTTP 5xx provider error | Yes | 2 retries, 1s→4s + jitter | Yes, if step has a side effect | Alternate provider/model |
| HTTP 400 malformed request | No | 0 | N/A | Fail fast, log, alert (it's a bug) |
| Content-policy refusal | No | 0 | N/A | Rephrase once with different framing, or surface to user |
| 200 with truncated/invalid JSON | Yes, once, with repair prompt | 1 retry noting the defect | N/A | Return best-effort partial + flag |
| Generation timeout (slow, not hung) | Maybe, once | 1 retry only if budget allows | Yes, if step has a side effect | Cached/canned response |

Fill this in for your own call before you write the retry code — the table *is* the design; the code is just the table executed.

## Pitfalls

- **Retrying non-retryable errors.** Retrying a 400 or a content-policy rejection three times just burns three times the latency and cost to arrive at the same failure. Check the failure class first.
- **No backoff, or backoff without jitter.** A fixed 1-second retry delay, multiplied across every client hitting a rate limit at the same moment, recreates the exact spike that caused the rate limit. Jitter breaks the synchronization.
- **Unbounded retries.** "Just keep trying" with no cap turns a single slow user request into an unbounded tail latency and an unbounded cost. Always cap attempts and total time.
- **Retrying a side effect without an idempotency key.** The classic double-charge, double-email, double-order bug. If a step can retry and the step has a side effect, it needs a stable key before you ship it, not after the first incident report.
- **Confusing "the client gave up" with "the request failed."** A timeout on your end doesn't mean the provider didn't finish the work. If the step behind that call had a side effect, you must assume it might have completed — which is exactly why idempotency keys matter more for LLM calls than for typical API calls: LLM timeouts are common enough that "assume it might have worked" needs to be the default stance, not the exception.
- **No fallback at all — the retry loop *is* the whole plan.** When retries are exhausted, what does the user actually see? "Nothing" or a raw stack trace is not an answer. Decide the degraded path before the outage, not during it.
- **Falling back too eagerly.** Jumping to a smaller/cheaper model or a canned response on the very first failure wastes the cheap fix (one retry) that would have resolved a one-off blip, and trains you to distrust a primary path that's actually fine most of the time.
- **Treating all timeouts as equal.** A hang with zero output streamed is very different from a slow-but-progressing stream (see Lesson 2). If you're streaming, use "no token in N seconds" as your real hang signal, not total request duration.
- **Not testing the failure paths.** Retry/fallback code that has never been exercised against a real timeout or a real 429 is unverified — inject the failure in a test or staging environment and watch it actually retry, back off, and fall back as designed.

## Terms used

- **Timeout** — a hard limit on how long you'll wait for a call before treating it as failed, even though the far side might still be working.
- **Retry** — reissuing a failed request, appropriate only when the failure is transient and reissuing has a realistic chance of a different outcome.
- **Exponential backoff** — increasing the wait time between successive retries (e.g., roughly doubling each time) so repeated failures don't hammer a struggling dependency at a constant rate.
- **Jitter** — randomizing backoff delays within a range so many clients retrying after the same outage don't retry in lockstep and recreate the spike.
- **Retryable vs. non-retryable error** — the classification of whether reissuing the same request could plausibly succeed (network blip, rate limit) versus whether it will fail identically every time (malformed request, policy rejection).
- **Idempotency / idempotency key** — a property of an operation where repeating it with the same key produces the same effect as running it once; the key is a stable identifier for the logical request, independent of how many times it's attempted.
- **Fallback** — a distinct alternative path to an acceptable result, used when retrying the primary path has failed or is known to be pointless — not a synonym for "try again."
- **Circuit breaker** — a pattern (not detailed here, but adjacent) that stops sending requests to a dependency entirely for a cooldown period after it's shown a sustained failure rate, rather than letting every caller retry into a known-down service.
- **Time-to-first-token (TTFT)** — the delay before streaming output begins; a useful, tighter timeout signal than total request duration when your call is streamed.

## Going deeper

- Compare this lesson's retry/fallback layer against Lesson 8's guardrails layer: retries and fallbacks handle *the call failing to complete or return usable output*; guardrails handle *the call completing successfully with output that is unsafe or wrong to act on*. A response can pass every retry check and still need to be blocked by a guardrail before it drives a side effect.
- Lesson 9 (cost and latency budgets) is where the numbers in your failure-handling table come from — how many retries you can afford and how long a fallback has to fire are budget decisions, not arbitrary defaults.
- Lesson 10 (observability and routing) is where you find out, in production, whether your retry/fallback design was actually calibrated correctly — trace data will show you if you're retrying too much, falling back too rarely, or eating latency you didn't budget for.
- General distributed-systems material on retry storms, backoff-and-jitter, and circuit breakers (not LLM-specific) transfers directly here — this lesson is that material applied to a dependency that happens to be a language model.

## Check yourself

1. Your model call returns HTTP 400 with "invalid request: max_tokens exceeds model limit." Should you retry it? Why or why not?
2. Explain, in one or two sentences, why backoff needs jitter and not just an increasing delay.
3. Your agent loop calls a tool that sends a confirmation email, and the LLM call that decided to invoke it times out client-side after the provider had actually already finished and the tool fired. What's the concrete mechanism that stops the user from getting two emails on retry?
4. Why is "retry a few more times" not a substitute for having a fallback?
5. You're streaming a completion and it's been 40 seconds with tokens still arriving steadily. Is this the same failure mode as a connection that's been silent for 40 seconds? What should each one trigger?

<details><summary>Answers</summary>

1. No. A 400 for exceeding `max_tokens` is a malformed request — the same request will produce the same 400 every time. Fix the request (truncate the prompt or lower the requested output size) instead of retrying it unchanged.
2. Without jitter, every client that failed at the same moment (e.g., during a shared rate-limit spike) waits the exact same backoff interval and then retries at the exact same moment again, recreating the spike. Randomizing the delay spreads retries out over time so the dependency can actually recover.
3. An idempotency key attached to the "send confirmation email" step, generated from the logical request (e.g., order ID) rather than the attempt. On retry, the email-sending system (or your own dedup check) sees the same key and treats the second attempt as a no-op instead of sending again.
4. Retries only help when the failure is transient and the same path is likely to succeed on a later attempt. Once retries are exhausted — or the failure is non-retryable to begin with — there is no "try again" left; without a distinct fallback path, the only remaining outcome is surfacing the raw failure to the user.
5. No, they're different failure modes. Steady token arrival means the model is actively working — that's a slow generation, not a hang; the correct response is to keep waiting (up to your overall latency budget) or accept the cost of a genuinely long answer. Silence for 40 seconds with a stream open is a hang — time-to-first-token or gap-between-tokens should trigger a timeout well before 40 seconds, independent of total request duration.

</details>

## TL;DR

- Every LLM call can fail at the transport layer, the provider's queue/inference layer, on a timeout, or semantically (200 but malformed/empty/refused) — each needs its own handling.
- Classify failures as retryable (network blips, 429, 5xx, malformed-but-fixable 200s) or non-retryable (400s, auth failures, policy rejections) before deciding whether to retry at all.
- Retry with capped exponential backoff plus jitter, and keep total retry time inside your latency budget.
- Any retried step with a side effect needs an idempotency key — a client-side timeout does not mean the provider (or your tool call) didn't actually complete.
- Define your fallback path (smaller model, cache, canned response, queued retry) before an incident, and trigger it when retries are exhausted or the budget runs out — whichever comes first.
- Don't retry too little (treat every hiccup as fatal) or too much (unbounded retries that hide failure and blow your latency budget); don't fall back too eagerly (wastes a cheap fix) or too late (wastes the user's time watching retries).
- Log every attempt, retry, and fallback — you can't tune this policy without seeing how it behaves under real failure rates.
- Test your failure paths by injecting failures, not just by hoping the happy path stays happy.
