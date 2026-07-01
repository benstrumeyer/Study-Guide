# Retries, Backoff & Jitter — Trying Again Without Making It Worse

> Retry only transient errors, back off exponentially, and add jitter — or your retries become the second outage.

**Tier:** Intermediate · **Lesson handle:** A retry-policy spec — which HTTP codes retry, the backoff schedule, jitter strategy, max attempts, and exhaustion behavior for one integration in Interpret's GEG glue stack.

---

## Intuition

Picture a crowded restaurant on a Saturday night. The host tells you it's a 20-minute wait. You could stand at the podium and ask "Is our table ready?" every 10 seconds — pestering the host so relentlessly that she can't seat anyone else, which makes the wait longer for everyone, including you. That is what naive retry logic does to a struggling API. Or you could wait, check once after 5 minutes, once after 10, once after 15, and accept that if the restaurant is still overwhelmed after an hour you should try again tomorrow. That is what good retry logic does.

The instinct to retry is correct. Networks hiccup. A third-party incentive payment service has a 30-second overload spike. An OAuth token expires mid-request. These are *transient* conditions: if you try again in a moment, the same operation will succeed. The mistake is not retrying — it's retrying too fast, too many times, with every client doing it in lockstep. The AI-generated glue code that runs in Interpret's integration layer often has no retry logic at all, or it has a `for i in range(3): call()` loop with zero delay between attempts. Both are wrong in different ways. The first drops real data; the second turns a 5-second vendor hiccup into a sustained denial-of-service attack you inflict on your own vendor — and on yourself.

The throughline for this entire guide is that **every integration is guilty until monitored: assume it will fail silently, so design it to fail loud, re-run without corrupting data, and prove that every participant record arrived exactly once.** Retry policy is the mechanism that makes "re-run without corrupting data" possible. Without idempotency (Rung 4), retrying is dangerous. With it, retrying is the right thing to do — as long as you do it carefully.

---

## What's actually happening

### Transient vs permanent errors — only retry what can succeed

HTTP status codes are a vocabulary for failure. Not all failures are the same, and the single most important judgment call in a retry policy is: *can retrying this ever succeed?*

**Transient errors** are temporary conditions. The server was overloaded for a moment (`503 Service Unavailable`), you hit a rate limit (`429 Too Many Requests`), the network timed out before a response arrived, or an upstream dependency of the vendor was briefly down (`502 Bad Gateway`). None of these mean your request was wrong. The same request, sent again after a pause, will often succeed.

**Permanent errors** are your fault, or they reflect a state that won't change on its own. `400 Bad Request` means the payload is malformed — the vendor rejected it because your schema mapping produced invalid data. Retrying it a hundred times will produce a hundred `400`s. `401 Unauthorized` means your credential is absent or wrong. `403 Forbidden` means the credential is valid but lacks permission. `404 Not Found` for a webhook acknowledgment endpoint means the URL is wrong. Retrying permanent errors wastes quota, burns retry budget, and delays the alert that tells you to go fix the root cause.

A disciplined retry policy looks like this: `5xx` and `429` → retry (with backoff). Network timeout/connection reset → retry (with backoff). `4xx` except `429` → do not retry; route to the dead-letter queue immediately and alert. `2xx` → success; stop. This single distinction prevents the most common failure mode of AI-generated glue: a `400` caused by a bad data mapping that silently burns through the retry budget while no alert fires, because the glue code is treating "we tried 3 times" as success.

### Exponential backoff — giving a struggling system room to breathe

If a server is overloaded and 100 clients all retry after exactly 1 second, the server receives the same thunderous spike again at T+1. Exponential backoff prevents this by spacing retries geometrically. The standard formula: wait `base * 2^attempt` seconds before each retry.

- Attempt 1 fails → wait 1 second → retry
- Attempt 2 fails → wait 2 seconds → retry
- Attempt 3 fails → wait 4 seconds → retry
- Attempt 4 fails → wait 8 seconds → retry
- Attempt 5 fails → wait 16 seconds → retry, or exhaust budget

Each doubling gives the struggling system exponentially more recovery time. A vendor whose payment API is thrashing under load has 15 seconds of breathing room before your last attempt, instead of being hammered every second. The system that sent 5 requests in 5 seconds now sends 5 requests over 31 seconds — a very different load profile.

A sensible cap on the wait time is also part of the policy. You don't want to wait 8 hours for a retry just because you've had many failures. Cap the backoff at something like 60–120 seconds for interactive integrations; longer for nightly batch jobs.

### Jitter — breaking the thundering herd

Backoff alone is insufficient if you have many callers. Imagine 50 webhook consumers all received the same event payload at the same time, all failed, all back off for exactly 2 seconds, and all retry simultaneously at T+2. You've synchronized them into a *thundering herd* — a coordinated spike that can knock over the very server you're trying not to overload.

Jitter is the fix: randomize the wait time within the backoff window. The most practical approach is "full jitter": instead of waiting exactly `base * 2^attempt` seconds, wait `random(0, base * 2^attempt)` seconds. Each client picks a different random number, so the retry wave is smeared across the window rather than concentrated at its edge.

A subtler alternative is "decorrelated jitter" (AWS's recommendation), where each wait is derived from the previous wait rather than the attempt number, producing an even smoother distribution. For most practical purposes at Interpret's scale, full jitter is sufficient and easy to reason about.

### Retry budget, max attempts, and Retry-After

Every retry policy needs a ceiling. Infinite retries are not a feature; they are a resource leak that fills queues, consumes quota, and hides the fact that something is broken. Set a `max_attempts` (typically 3–5 for real-time integrations, up to 10 for batch) and honor it absolutely.

Some vendors are polite enough to tell you when to retry. The `Retry-After` HTTP header, returned with a `429` or `503`, contains either a number of seconds or an absolute date-time. When this header is present, *use it*. Do not apply your own backoff on top of it — just wait the specified duration. The vendor knows its own recovery curve better than you do. Ignoring `Retry-After` and applying aggressive backoff anyway is a common source of API key bans.

When max attempts are exhausted, the event must not disappear. Route it to a dead-letter queue (Rung 6), emit a structured log event, and alert. Exhaustion is not a normal outcome; it means something is broken and a human needs to know.

### Why this only works because the operation is idempotent

Retrying is only safe if re-sending the request cannot create duplicate side effects. This is the direct dependency on Rung 4. If the idempotency key is set correctly on the incentive-payout request, the payment vendor will recognize a repeat submission and return a success response without charging the participant a second time. If there is no idempotency key, a retry on a network timeout (where the original request may have succeeded and only the response was lost) will fire a duplicate payment.

This is the layered architecture of the guide in action: idempotency is the foundation; retries are the superstructure built on top. Retrying without idempotency is gambling with participant PII and money.

---

## The workflow (copy this)

**1. Classify the error before deciding to retry.**
Map every response code your integration can receive into one of three buckets: `RETRY` (5xx, 429, timeout), `FAIL_FAST` (4xx except 429), `SUCCESS` (2xx). Do this mapping once, explicitly, in a config object — not scattered across `if/else` branches.

**2. Check for Retry-After first.**
Before applying any backoff calculation, inspect the response headers. If `Retry-After` is present, use that value as the delay. Skip your own formula entirely.

**3. Calculate the backoff with full jitter.**
`delay = random(0, min(cap_seconds, base_seconds * 2 ** attempt_number))`
Start with `base_seconds = 1`, `cap_seconds = 60`. Adjust based on the vendor's SLA expectations.

**4. Enforce max attempts.**
Keep a counter. When the counter reaches `max_attempts`, stop. Route the payload to the dead-letter queue. Emit a structured log line with the original payload, all attempt timestamps, and the final error. Alert.

**5. Log every attempt, not just failures.**
Each attempt should produce a log entry: `{event_id, attempt, delay_ms, status_code, outcome}`. This is the audit trail that lets you answer "did the GEG payout for participant #1234 succeed, and when?" — a question the operations team will ask after any incident.

**6. Test the failure paths, not just the happy path.**
Use a mock server that returns `503` for the first two requests and `200` on the third. Verify that your code waits the right amount of time, submits the correct idempotency key on every attempt, and reaches `SUCCESS` without duplicating the record. This is the test a senior engineer will ask for.

---

## Produce the artifact

Write a **retry-policy spec** for one integration in Interpret's glue stack — for example, the webhook consumer that writes survey-completion events into the GEG participant profile store. It should be a short, plain-language (or YAML) document containing:

- **Retryable codes:** the explicit list of HTTP status codes and network conditions that trigger a retry
- **Non-retryable codes:** the list that fails fast to the DLQ without retrying
- **Backoff schedule:** `base`, `cap`, `formula`, `jitter strategy`
- **Max attempts:** the ceiling, and the rationale (e.g., "5 attempts spans ~60 seconds of outage, beyond which the DLQ and on-call alert take over")
- **Retry-After handling:** how the policy defers to vendor-supplied wait times
- **Exhaustion behavior:** what happens when max attempts is hit (DLQ path, log fields emitted, alert channel)
- **Idempotency dependency:** one sentence confirming the operation is idempotent and naming the key field

One page. The kind of document you hand to the next engineer who touches this integration so they don't have to reconstruct the reasoning.

---

## Pitfalls

**Retrying 400s.** The single most common mistake in AI-generated glue. A `400` means the request is wrong. No amount of waiting will make a malformed JSON payload valid. Every retry is wasted quota, and worse, it delays the alert that would prompt someone to fix the schema mapping.

**No jitter.** Backoff without jitter synchronizes your retry wave with every other client that failed at the same moment. In a system where many processes consume the same event stream — plausible in Interpret's multi-satellite architecture — this creates a thundering herd that repeats the outage in miniature every few seconds.

**Ignoring Retry-After.** When a vendor returns `429 Too Many Requests` with a `Retry-After: 30` header and you retry in 2 seconds with your own backoff formula, you have told the vendor you don't read headers. Many vendors respond to this with temporary API key suspension. Read the header.

**Unbounded retries.** A retry loop with no ceiling is a slow resource exhaustion bug. If the downstream system is permanently down, an infinite retry loop will eventually fill every queue, saturate every worker, and starve other integrations that are working fine. Max attempts is not optional.

**Retrying inside a tight synchronous request.** If a user-facing webhook acknowledgment handler retries the downstream write three times with exponential backoff, the original webhook sender waits 7+ seconds for a `200 OK` — and probably times out, which triggers *their* retry. The correct pattern is: ack the webhook immediately with `200`, enqueue the payload, and let the background worker do the retrying. This is the fast-ack-then-queue rule from Rung 3, and retry policy is what makes the background worker safe to run.

**Conflating retry count with success.** AI-generated code often does `for i in range(3): try: call() except: pass` and then considers the job done. If all three attempts failed, the data is gone and no alert fired. Exhaustion must route to a dead-letter queue and emit an alert. "We tried and gave up" is not a quiet outcome.

---

## Terms used

**Transient error** — A failure condition that is temporary and likely to resolve on retry: overload, rate limit, network timeout. The same request, sent again after a pause, should succeed.

**Permanent error** — A failure condition that will not change without intervention: bad request schema, invalid credential, missing resource. Retrying is futile.

**Exponential backoff** — A retry delay strategy where the wait time doubles after each failed attempt (`base * 2^attempt`), giving the target system progressively more recovery time.

**Jitter** — Randomization added to the backoff delay to prevent multiple clients from retrying in synchronized waves.

**Thundering herd** — The phenomenon where many clients, all having failed at the same moment, all retry at the same moment, recreating the spike that caused the failure.

**Retry budget / max attempts** — The ceiling on how many times a single operation will be attempted before it is declared exhausted and routed to a dead-letter queue.

**Retry-After** — An HTTP response header that tells the client exactly how long to wait before retrying. Vendor-supplied; must take precedence over your own backoff formula.

**Dead-letter queue (DLQ)** — The holding area for events that have exhausted their retry budget. Covered in depth in Rung 6. Mentioned here because retry exhaustion must route there — never silently discard.

**Idempotency key** — A unique identifier attached to a request so the server can recognize and safely ignore duplicates. Retrying is only safe if this is in place (Rung 4 dependency).

---

## Going deeper

The AWS Architecture Blog's "Exponential Backoff and Jitter" post (2015, still the canonical reference) derives the math showing why full jitter outperforms "equal jitter" and decorrelated jitter in reducing contention. Worth reading if you own the integration layer.

For Interpret's specific stack, the practical question is where retry logic lives. If the glue is a webhook consumer running as a Supabase Edge Function or a Lovable/Base44-generated serverless handler, you likely cannot do multi-minute retries inside the function's execution window. The right architecture is: the function acks the webhook, writes the raw event to a Postgres queue table or a proper message broker, and a separate background worker implements the retry policy with full backoff. This separates fast-ack (critical for webhook reliability) from durable retry (critical for data integrity).

For `429` handling specifically: many survey and incentive platforms return a `Retry-After` header and also publish their rate limit windows in their API documentation. Build a rate-limit budget tracker (Rung 9) rather than relying purely on reactive retry. Proactive throttling avoids hitting the limit at all; retry policy is the safety net for when you do.

Finally: the retry policy spec you produce in this lesson's artifact is the input to the dead-letter queue design in Rung 6. The two are paired — retry policy defines when exhaustion happens; DLQ defines what happens next. Design them together.
