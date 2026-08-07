# Retry Budgets and Backoff
> Failed deliveries get retried on a schedule that backs off, jitters, and eventually gives up — because a dead endpoint should cost you a queue, not a fire.

**Tier:** 8/10 - Retry Budgets | **Lesson handle:** `retry-budgets-and-backoff`

## Intuition

You called someone and they didn't pick up. What do you do? You don't redial every second for the next six hours — that's harassment, and it doesn't make them answer any faster. You also don't call once and give up forever — maybe they were in the shower. What you actually do is call again in a few minutes, then in half an hour if that fails, then tomorrow, and at some point — after enough silence — you stop calling and leave it to them to reach out.

That's the whole lesson. As a webhook provider, every delivery you send is a phone call to someone else's server. Sometimes it doesn't pick up: their box is redeploying, their database is under load, a load balancer hiccups, a network blip eats the packet. None of that is your fault, and none of it means "give up immediately." But it also doesn't mean "call forever" — an endpoint that's been dead for three days doesn't deserve infinite bandwidth from your retry worker, and your queue doesn't deserve to fill up with attempts against a corpse.

Retry budgets and backoff are the discipline that turns "keep trying" from a liability into a policy: how long do you wait between attempts, how much do you randomize that wait so a thousand failed deliveries don't all retry in the same instant, and when do you stop and call it dead.

## What's actually happening

Lesson 7 made you a provider: you emit signed events to subscriber endpoints, at-least-once. "At-least-once" is doing a lot of work in that sentence — it's a promise, and this lesson is where you keep it. A promise to deliver at least once is worthless if your only mechanism is "try it one time and shrug if it 500s."

Every delivery attempt ends in one of three buckets:

1. **Success** — the subscriber returned 2xx within your timeout. Done, mark it delivered.
2. **Retryable failure** — timeout, connection refused, 5xx, or 429 (rate limited). This is the subscriber's server having a bad moment, not a rejection of the request itself. Try again later.
3. **Non-retryable failure** — 4xx other than 429 (400, 401, 403, 404, 410 Gone). The subscriber's server is fine; it's telling you the request itself is wrong — bad signature, unknown event type, endpoint decommissioned. Retrying the identical request will fail the identical way, forever. Don't.

That three-way split is the single most-skipped piece of logic in homegrown webhook systems. It's common to see providers retry a 401 fifty times over three days because "retry on failure" got implemented as "retry on non-2xx" without reading the status code. That burns your retry budget on a request that was doomed from attempt one, and it starves the endpoints that are actually recoverable.

For the retryable bucket, the question becomes: how long do you wait before the next attempt? Three failure modes if you get this wrong:

- **Retry too fast** — you hammer a server that's already struggling, making the outage worse (this is the mechanism behind cascading failures and "retry storms").
- **Retry too slow** — a blip that resolved in ten seconds doesn't get redelivered for an hour, and the subscriber's data is stale the whole time.
- **Retry in lockstep** — if every failed delivery across every subscriber retries at exactly 1s, 2s, 4s, 8s from the moment it failed, and you had a five-minute outage that failed 10,000 deliveries simultaneously, all 10,000 retries land on the subscriber's server in the same instant, every time. You've built a self-inflicted DDoS with a schedule.

Exponential backoff solves the first two: each retry waits longer than the last (1s, 2s, 4s, 8s, 16s...), so early retries catch quick blips and later retries stop hammering a server that's genuinely down. Jitter — adding randomness to each wait — solves the third: instead of every delivery waiting exactly 8s, each one waits somewhere in a randomized range around 8s, so retries spread out instead of arriving in a synchronized wave.

And a retry budget bounds all of it: a maximum number of attempts, or a maximum elapsed time, or both, after which you stop and route the delivery somewhere else (the dead-letter queue — that's next lesson) rather than retrying forever. Without a budget, a subscriber that's been offline for two weeks still has your workers dutifully retrying every few hours, forever, for an event nobody will ever read.

There's a second, related decision baked into all of this: what do you do about the *endpoint*, not just the *delivery*? If a single subscriber has failed twenty consecutive deliveries, retrying delivery #21 immediately is optimistic to the point of wasteful — you already know, with high confidence, that it's going to fail too. Providers that mature track endpoint health and can pause or disable delivery to a chronically failing endpoint, notifying the subscriber (email, dashboard banner) rather than quietly burning cycles against a server that's been down since last Tuesday.

```mermaid
stateDiagram-v2
    [*] --> Pending: event emitted
    Pending --> Attempting: worker picks up
    Attempting --> Delivered: 2xx response
    Attempting --> Retryable: timeout / 5xx / 429
    Attempting --> Failed: 4xx (non-429)
    Retryable --> Waiting: schedule next attempt\n(backoff + jitter)
    Waiting --> Attempting: budget remains
    Waiting --> DeadLettered: budget exhausted
    Failed --> DeadLettered: no retry
    Delivered --> [*]
    DeadLettered --> [*]
```
**A delivery has its own lifecycle independent of the event — retryable failures loop through backoff until the budget runs out, non-retryable failures skip straight to dead-lettered.**

> **Common misconception:** "Retry on any failure" and "retry on any non-2xx" are treated as the same thing. They're not. A 404 from a subscriber that deleted their endpoint, or a 401 from a rotated secret, will *never* succeed no matter how many times you resend it. Retrying those isn't resilience, it's a wasted budget slot that could've gone to a delivery that actually had a chance.

## The workflow (copy this)

This is the retry logic a provider runs for every failed delivery attempt, from the moment of failure through either eventual success or exhaustion.

1. **Classify the failure the instant the attempt fails.**
   Look at what actually happened, not just "it wasn't 2xx":
   - No response / connection refused / timeout → retryable.
   - 5xx → retryable (the server is having problems).
   - 429 → retryable, and if the response carries a `Retry-After` header, respect it as a floor for the next attempt instead of your own backoff curve.
   - 4xx other than 429 → non-retryable. Mark the delivery `failed` and stop. Don't schedule another attempt.

2. **For retryable failures, compute the next attempt time with exponential backoff plus jitter.**
   The standard shape is "full jitter": pick a base delay that doubles each attempt, cap it at a maximum, then choose the actual wait as a random value between zero and that capped delay.

   ```
   base = 2  # seconds
   cap = 3600  # 1 hour max wait between attempts
   attempt_delay(n) = min(cap, base * 2^n)
   actual_wait = random(0, attempt_delay(n))
   next_attempt_at = now + actual_wait
   ```

   Attempt 1 might wait anywhere from 0-2s, attempt 2 from 0-4s, attempt 3 from 0-8s, and so on up to the 1-hour cap. The randomization is what keeps retries from an outage all resolving in lockstep.

3. **Check the retry budget before scheduling another attempt.**
   Two independent limits, and you stop when *either* is hit:
   - **Attempt count** — e.g., no more than 15 attempts total.
   - **Elapsed time since first attempt** — e.g., stop retrying an event after 24-72 hours regardless of attempt count, because a three-day-stale event is often no longer useful to the subscriber even if delivered.

   If either limit is reached, stop retrying this delivery. Route it to the dead-letter store (next lesson covers what happens there) instead of scheduling attempt #16.

4. **Persist delivery state after every attempt, not just at the end.**
   Each attempt — timestamp, status code or error, next scheduled retry time — gets written to a `delivery_attempts` record tied to the delivery. This is what your future observability tooling (lesson 9) reads to answer "why hasn't this subscriber gotten their events." If you only keep the latest status, you lose the story of *how* it failed, which is exactly what a subscriber's support ticket is going to ask about.

5. **Track endpoint health across deliveries, separate from any single delivery's retry state.**
   Maintain a rolling count (or a "consecutive failures" counter) per subscriber endpoint. When it crosses a threshold — say, 100 consecutive failed deliveries, or every delivery failing for the past 24 hours — flip the endpoint to `unhealthy` or `paused`.

6. **When an endpoint is paused, stop attempting new deliveries to it — don't queue-and-fail them.**
   A paused endpoint should short-circuit: incoming events for that subscriber go straight to a held/paused state without ever making an HTTP call, until either the subscriber re-verifies their endpoint or a human/automated health check un-pauses it. This is the difference between a retry budget (per-delivery) and a circuit breaker (per-endpoint) — you need both, because without the circuit breaker, every new event to a dead endpoint independently spends its own full retry budget hammering a server you already know is gone.

7. **Notify on state transitions, not on every failure.**
   Don't email the subscriber on attempt #1's 500 — that's noise and it will train them to ignore your emails. Do notify when an endpoint transitions to `unhealthy`/`paused`, and again if it stays that way long enough that events are accumulating unprocessed. That transition is the signal a human on their end actually needs to act on.

```mermaid
flowchart TD
    A[Delivery attempt fails] --> B{Status / error type}
    B -->|Timeout, connection error| C[Retryable]
    B -->|5xx| C
    B -->|429 with Retry-After| C
    B -->|4xx, not 429| D[Non-retryable]
    C --> E{Budget remaining?\nattempts < max AND\nelapsed < max window}
    E -->|Yes| F[Schedule retry:\nbackoff + jitter]
    E -->|No| G[Dead-letter]
    D --> G
    F --> H{Endpoint consecutive\nfailures over threshold?}
    H -->|Yes| I[Pause endpoint,\nnotify subscriber]
    H -->|No| J[Wait, retry later]
```
**Two separate gates run on every failure: is this individual delivery still inside its retry budget, and is the endpoint itself still healthy enough to keep sending to.**

## Produce the artifact

Write the backoff calculator and the endpoint circuit breaker as code you could actually drop into a retry worker. Keep it framework-agnostic pseudocode-in-a-real-language — the shape matters more than the runtime.

```python
import random
import time
from dataclasses import dataclass, field

# --- Backoff ---

BASE_DELAY_SECONDS = 2
MAX_DELAY_SECONDS = 3600        # 1 hour cap per wait
MAX_ATTEMPTS = 15
MAX_RETRY_WINDOW_SECONDS = 60 * 60 * 48   # give up after 48 hours total

def next_delay_seconds(attempt_number: int) -> float:
    """Full jitter exponential backoff. attempt_number starts at 1."""
    capped = min(MAX_DELAY_SECONDS, BASE_DELAY_SECONDS * (2 ** attempt_number))
    return random.uniform(0, capped)

def should_retry(attempt_number: int, first_attempted_at: float, status_code: int | None) -> bool:
    if status_code is not None and 400 <= status_code < 500 and status_code != 429:
        return False  # non-retryable: client-error class, not a server hiccup
    if attempt_number >= MAX_ATTEMPTS:
        return False
    if time.time() - first_attempted_at >= MAX_RETRY_WINDOW_SECONDS:
        return False
    return True

def schedule_next_attempt(attempt_number: int, retry_after_header: float | None) -> float:
    delay = next_delay_seconds(attempt_number)
    if retry_after_header is not None:
        delay = max(delay, retry_after_header)  # 429's Retry-After is a floor, not a suggestion
    return time.time() + delay


# --- Endpoint circuit breaker ---

CONSECUTIVE_FAILURE_THRESHOLD = 100

@dataclass
class EndpointHealth:
    endpoint_id: str
    consecutive_failures: int = 0
    status: str = "healthy"        # healthy | paused
    paused_at: float | None = None

    def record_result(self, succeeded: bool):
        if succeeded:
            self.consecutive_failures = 0
            if self.status == "paused":
                self.status = "healthy"
                self.paused_at = None
        else:
            self.consecutive_failures += 1
            if self.consecutive_failures >= CONSECUTIVE_FAILURE_THRESHOLD and self.status != "paused":
                self.status = "paused"
                self.paused_at = time.time()
                notify_subscriber_endpoint_paused(self.endpoint_id)  # side effect, defined elsewhere

    def accepting_deliveries(self) -> bool:
        return self.status == "healthy"
```

The two structures are deliberately decoupled: `should_retry`/`schedule_next_attempt` operate on a single delivery's own attempt count and elapsed time, while `EndpointHealth` operates on the endpoint across *all* deliveries. A delivery can still be inside its own budget while the endpoint it's aimed at has already been paused — in that case, the endpoint check wins and the delivery goes straight to the dead-letter path without spending its remaining attempts.

## Pitfalls

- **Retrying non-retryable failures.** The single most common bug: treating every non-2xx the same and retrying a 401 or 404 exactly as hard as a 503. Read the status code before deciding to retry.
- **No jitter, or jitter that's too narrow.** Pure exponential backoff with no randomization means every delivery that failed at the same moment (a real outage will fail thousands simultaneously) retries in lockstep forever, hitting the recovering server in synchronized waves that can re-trigger the outage. Full jitter — randomizing between 0 and the capped delay, not just adding a small random offset to a fixed delay — spreads that load properly.
- **No cap on the backoff delay.** Naive exponential backoff (`base * 2^n`) grows unbounded — by attempt 20 you're waiting years. Always cap the per-attempt delay at something sane (an hour, a few hours) even if the *retry window* extends longer.
- **No retry budget at all.** "Keep retrying until it works" against a subscriber that shut down their service six months ago means your queue holds that zombie delivery forever, consuming worker cycles and DB rows for nothing anyone will ever see. Bound it by both attempt count and elapsed time.
- **Per-delivery retries but no per-endpoint circuit breaker.** Without endpoint-level health tracking, a dead subscriber doesn't just cost you one delivery's retry budget — it costs you *every subsequent event's* full retry budget, independently, because each new delivery has no memory of the last one's failures. At scale this is the difference between a graceful pause and a self-inflicted retry storm against your own outbound bandwidth.
- **Ignoring `Retry-After`.** A 429 with a `Retry-After: 120` header is the subscriber explicitly telling you their rate limit window — retrying sooner than that isn't resilience, it's ignoring an instruction and guaranteeing another 429.
- **Notifying on every single failed attempt.** Emailing a subscriber "delivery failed" on attempt #1 out of 15 trains them to ignore your alerts by the time the endpoint is genuinely dead. Notify on state transitions (endpoint paused), not individual attempts.
- **Confusing "retry budget exhausted" with "delete the event."** Exhausting retries doesn't mean the event is gone — it means it needs a different home. That's the dead-letter queue, which is the next lesson; don't drop the delivery record just because the automated retries stopped.
- **Retrying with a fresh timestamp/signature per attempt when the subscriber expects the original.** If your signing includes a timestamp (lesson 3/4 territory, mirrored on the provider side), make sure retries resend the *original* event payload and signature rather than re-signing with "now" — the subscriber's own replay-protection window could reject a retry that looks like a suspiciously late-arriving fresh request if you get this wrong, though most designs sign at emission time once and never re-sign per attempt for exactly this reason.

## Terms used

- **Exponential backoff** — increasing the wait time between retry attempts geometrically (e.g., doubling), so early retries are fast and later ones space out.
- **Jitter (full jitter)** — randomizing the actual wait time within a range (0 to the computed backoff delay) rather than using a fixed value, so many simultaneously-failed retries don't all fire again at the same instant.
- **Retry budget** — a bounded limit (max attempts, max elapsed time, or both) on how long/how many times a single delivery will be retried before it's given up on.
- **Retryable vs. non-retryable failure** — a retryable failure (timeout, 5xx, 429) suggests a transient server problem worth retrying; a non-retryable failure (4xx other than 429) suggests the request itself is invalid and retrying identically will fail identically.
- **`Retry-After` header** — an HTTP response header (used with 429 and some 503s) telling the caller the minimum time to wait before retrying; should be treated as a floor on your own backoff calculation.
- **Circuit breaker** — a pattern that stops sending requests to a target once it's shown a pattern of consistent failure, rather than retrying each one individually, until the target shows signs of recovery.
- **Endpoint health / consecutive failures** — a running count, tracked per subscriber endpoint (not per delivery), used to decide when to trip the circuit breaker and pause deliveries to that endpoint.
- **Dead-letter (preview)** — where a delivery goes once its retry budget is exhausted; the storage and manual-replay tooling around it is the subject of the next lesson.

## Going deeper

- Look up "AWS Architecture Blog: Exponential Backoff and Jitter" (Marc Brooker) — the canonical writeup that popularized "full jitter" as the preferred strategy over naive exponential backoff or "equal jitter," with the reasoning for why full jitter minimizes total work done against a recovering system.
- Look at how Stripe's and GitHub's public webhook documentation describe their own retry schedules and endpoint-disable behavior — providers with large public subscriber bases have published their real backoff curves and disable thresholds, which are a useful sanity check against whatever numbers you pick.
- Read up on the "thundering herd" problem in distributed systems generally (not webhook-specific) — it's the same shape of problem as unjittered retries, and shows up in cache stampedes, connection pool reconnects, and cron-triggered batch jobs too.

## Check yourself

1. A subscriber's endpoint returns `401 Unauthorized` on delivery attempt #1. What should happen on attempt #2, and why?
2. Why is jitter necessary in addition to exponential backoff — what specific failure mode does backoff alone not solve?
3. What's the difference between a delivery's retry budget and an endpoint's circuit breaker, and why do you need both instead of just one?
4. A 429 response includes `Retry-After: 300`. Your computed backoff delay for that attempt number is 45 seconds. What delay do you actually use, and why?
5. An endpoint has been paused by the circuit breaker after 100 consecutive failures. A new event is emitted for that subscriber five minutes later. What should happen to it?

<details><summary>Answers</summary>

1. There should be no attempt #2 — a 401 is a non-retryable failure (client-error class, not 429). It signals something is wrong with the request itself (bad signature, revoked secret), and retrying the identical request will produce the identical 401 forever. Mark the delivery failed and route it toward the dead-letter path instead of scheduling a retry.
2. Backoff alone controls *how long* any single delivery waits between its own attempts, but it doesn't prevent many different deliveries that failed at the same moment (a real outage) from retrying in perfect lockstep — attempt 2 for all of them lands at the same computed delay, hitting the recovering server in synchronized waves. Jitter randomizes each delivery's actual wait within the backoff-computed range so retries spread out over time instead of arriving as a wave.
3. A retry budget bounds a *single delivery's* attempts (count and/or elapsed time) before it's given up on. A circuit breaker tracks the *endpoint's* health across all deliveries and stops sending new attempts to it once it's shown a sustained failure pattern. Without the circuit breaker, every new event to a dead endpoint independently burns its own full retry budget against a target you already know is down; without the per-delivery budget, a single event could theoretically retry forever even if the endpoint is otherwise healthy.
4. Use 300 seconds (the `Retry-After` value), not the computed 45. `Retry-After` is the subscriber explicitly stating their required wait (often a rate-limit window); it should be treated as a floor on the backoff calculation, overriding a shorter computed delay.
5. It should not trigger an HTTP delivery attempt at all — the endpoint being paused means the circuit breaker short-circuits new deliveries before they hit the network. The event should be held/queued in a paused state until the endpoint is re-verified or un-paused, rather than spending a retry attempt (and a network call) against a target already known to be failing.

</details>

## TL;DR

- Classify every failed delivery before deciding to retry: retryable (timeout, 5xx, 429) vs. non-retryable (4xx other than 429) — never retry the non-retryable bucket.
- Use exponential backoff (delay doubles each attempt, capped at a max) plus full jitter (randomize the actual wait within that range) so retries spread out instead of arriving in synchronized waves.
- Respect `Retry-After` as a floor on your computed delay when a subscriber sends it.
- Bound every delivery with a retry budget — both max attempt count and max elapsed time — and stop when either is hit.
- Exhausting a budget doesn't delete the event; it routes the delivery to a dead-letter store (next lesson).
- Track endpoint health separately from per-delivery retries: a circuit breaker pauses deliveries to a chronically failing endpoint so new events don't each independently burn a full retry budget against a target you already know is dead.
- Notify subscribers on endpoint state transitions (paused/resumed), not on every individual failed attempt.
- Persist every attempt's outcome, not just the latest — that history is what delivery observability (lesson 9) is built on.
