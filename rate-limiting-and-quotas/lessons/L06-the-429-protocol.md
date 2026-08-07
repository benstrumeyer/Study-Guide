# 429, Retry-After, and Rate-Limit Headers
> Turning a rejection into a conversation — 429, Retry-After, and RateLimit headers that tell a client when to come back and how much is left.

**Tier:** 6/10 - The Protocol | **Lesson handle:** `the-429-protocol`

## Intuition

Imagine a bouncer at a club who only ever says "no." No explanation, no "try again in ten minutes," no "we're full but you're near the front." Every rejected guest either storms off or, worse, walks straight back to the door and asks again immediately — over and over, adding load to the exact person trying to manage the line.

Now imagine a bouncer who says: "We're full. Come back in ten minutes, and by the way, tonight's cap is 200 people, we're currently at 200." That single sentence changes everything. The guest knows it isn't personal, knows exactly when to retry, and knows the rules of the room. They wait. They don't hammer the door.

That second bouncer is what a well-designed 429 response is. Rate limiting isn't just a wall — it's a wall with a sign on it. The algorithms from Lesson 3 (token bucket, leaky bucket, sliding window) decide *whether* to reject a request. This lesson is about *how you communicate that rejection* so the client can behave well instead of badly. Get this wrong and your rate limiter, which exists to protect you from load, becomes a generator of load: clients that don't know when to retry just retry immediately, in a tight loop, forever.

## What's actually happening

A rate-limit rejection is an HTTP response like any other, and HTTP already has a status code for it: **429 Too Many Requests** (defined in RFC 6585). It sits in the 4xx family — it's the client's "fault" in the narrow HTTP sense that they need to change their behavior — but unlike a 400 (malformed request) or a 404 (wrong URL), a 429 says nothing is wrong with the request itself. It would have succeeded at a different time. That distinction matters enormously to how a client should react: retrying a 400 forever is pointless, but retrying a 429 later is exactly correct.

A bare 429 with no body and no headers technically satisfies the protocol, but it's the silent bouncer. It tells the client to stop, but not for how long, and it gives the client no way to *avoid* getting rejected next time. Two header families fix that:

**`Retry-After`** is the older, simpler one, inherited from the 503 Service Unavailable use case. It tells the client either a number of seconds to wait, or an absolute HTTP-date after which it's safe to retry. It answers exactly one question: *when can I come back?* It says nothing about *why* or *how much room there is*.

**The `RateLimit` header family** (`RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`, and vendor variants like `X-RateLimit-*`) is richer. It answers: *what's my ceiling, how much do I have left right now, and when does the window reset?* Critically, these headers are useful on *every* response, not just 429s — a well-behaved client watches `RateLimit-Remaining` tick down on successful 200s and slows itself down proactively, before it ever gets a 429. That's the real prize: a 429 is damage control; headers on 200s are prevention.

You'll see two header namings in the wild. `X-RateLimit-*` (with the `X-` prefix) is the de facto convention plenty of major APIs still use, dating from before there was a standard. `RateLimit-*` (no prefix) comes from an IETF draft standard aiming to formalize this space. As of this writing, treat the IETF form as the direction things are heading and the `X-` form as legacy-but-common — check the specific API or gateway you're integrating with rather than assuming either one, since adoption is uneven and this is exactly the kind of detail that changes over time.

There's a second, distinct signal worth naming here too: quota-exhaustion errors (Lesson 7 territory — "you've used your monthly allotment") are sometimes surfaced as 429 and sometimes as 402 or a custom 4xx, because they're a business-rules rejection, not a traffic-shaping one. This lesson is about the traffic-shaping 429 — "you're going too fast right now" — not "you've spent your plan's budget for the month." The headers below are for the former; don't reuse `Retry-After` to mean "upgrade your plan."

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server (rate limiter)

    C->>S: Request 1
    S-->>C: 200 OK<br/>RateLimit-Limit: 100<br/>RateLimit-Remaining: 42<br/>RateLimit-Reset: 30
    Note over C: Client sees remaining<br/>dropping, could self-throttle

    C->>S: Request 2 (too fast)
    S-->>C: 429 Too Many Requests<br/>Retry-After: 15<br/>RateLimit-Remaining: 0

    Note over C: Client waits ~15s<br/>instead of retrying immediately

    C->>S: Request 3 (after wait)
    S-->>C: 200 OK<br/>RateLimit-Remaining: 5
```
**Headers on a 200 are prevention; headers on a 429 are damage control — a good client uses both.**

The other thing "actually happening" is a negotiation between the server telling the truth and the client choosing to believe it. `Retry-After` is a *promise*, not a *guarantee*: the server is telling the client its best estimate of when the window resets, based on whatever algorithm is enforcing the limit. If it's a fixed window, that's trivial — seconds until the window boundary. If it's a token bucket, it's "seconds until at least one token refills," which is a slightly fuzzier calculation. If it's a leaky bucket, similarly, it's queue-drain time. The server has to actually compute this correctly, not hardcode a value, or clients calibrate to a number that's wrong and either hammer too early or wait needlessly long.

> **Common misconception:** "429 means the server is overloaded, like a 503." No — 429 means *this specific caller* has exceeded *their* allowance. The server itself may be perfectly healthy and serving every other client normally. Conflating the two leads people to build fallback logic (like failing over to a backup region) that doesn't fix anything, because the problem isn't server health, it's this client's request rate against this key.

## The workflow (copy this)

This is the response contract to implement whenever your rate limiter rejects a request. Apply it at whatever enforcement point (Lesson 5) is doing the rejecting.

1. **Set the status code to 429**, never 503 or 403. 503 implies the server is down; 403 implies a permissions problem. Neither is what happened.
2. **Always include `Retry-After`** on the 429 response, in seconds (simplest, avoids clock-skew issues with HTTP-dates). Compute it from your actual limiter state — time until the fixed window rolls over, time until the next token, time until the leaky bucket has room — don't hardcode a flat number across all algorithms.
3. **Include the `RateLimit-*` triad on every response, success or reject**: `RateLimit-Limit` (the ceiling for this key in this window), `RateLimit-Remaining` (what's left right now), `RateLimit-Reset` (seconds until the count resets). Putting these on 200s too is what lets clients self-throttle before they ever hit a 429.
4. **Put a short, structured reason in the response body**, not just the headers — some HTTP clients and proxies strip or don't expose headers to application code, so the body is the fallback channel. A small JSON object with an error code and human-readable message is enough; don't invent an elaborate schema.
5. **Key the headers to the same key you rate-limited on** (Lesson 4) — if you limited per-API-key, the remaining count is that key's remaining count, not a global one. Reporting the wrong scope's numbers is worse than reporting none, because it actively misleads the client's backoff math.
6. **Document the header contract** wherever your API is documented, and keep it stable — clients write backoff code against these exact header names, and renaming them is a breaking change even though it "just" touches headers.
7. **Never let the 429 path be more expensive than the request it's rejecting.** Computing and attaching these headers should be cheap (a counter read), not a fresh trip to a slow store — Lesson 8 covers where that counter actually lives.

```mermaid
flowchart TD
    A[Request arrives at enforcement point] --> B{Limiter check}
    B -- allowed --> C[Process request normally]
    C --> D["200 response +\nRateLimit-Limit / Remaining / Reset"]
    B -- rejected --> E["429 response +\nRetry-After +\nRateLimit-Limit / Remaining=0 / Reset"]
    E --> F[Client reads Retry-After]
    F --> G[Client waits, then retries]
    D --> H[Client watches Remaining trend]
    H -- getting low --> I[Client self-throttles proactively]
```
**The 200 path teaches the client to slow down before it ever needs the 429 path to stop it.**

## Produce the artifact

Write out the exact HTTP response your service should send for a rejected request under a token-bucket limiter, given: limit = 100 requests per 60s window, this key has 0 tokens remaining, and the bucket refills 1 token every 0.6s (so the next token arrives in 12 seconds because 8 tokens' worth of time has already partially elapsed — pick any consistent number and show your math).

Your artifact should look like this:

```
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 12
RateLimit-Limit: 100
RateLimit-Remaining: 0
RateLimit-Reset: 12

{
  "error": "rate_limited",
  "message": "You have exceeded the request rate for this API key. Retry after 12 seconds.",
  "retry_after_seconds": 12
}
```

Now do the same for a **successful** request that leaves 17 of 100 tokens remaining, with the next full reset (bucket back to 100) 34 seconds away:

```
HTTP/1.1 200 OK
Content-Type: application/json
RateLimit-Limit: 100
RateLimit-Remaining: 17
RateLimit-Reset: 34

{ "data": "..." }
```

Notice `Retry-After` is absent on the 200 — it's only meaningful on a rejection. `RateLimit-Reset` is present on both, because it's informational at all times, not just when you're blocked.

## Pitfalls

- **Sending a 429 with no `Retry-After` at all.** The client has no signal and typically falls back to either immediate retry (bad — adds load right when you're trying to shed it) or an arbitrary fixed backoff baked into the client library (better, but uncoordinated with your actual window).
- **Hardcoding `Retry-After` to a constant** regardless of which algorithm or window state produced the rejection. If your fixed window resets in 3 seconds but you always say "60," clients wait far longer than necessary; if you undershoot, they hammer you again before the window's actually open.
- **Using 503 instead of 429.** This is the single most common mislabeling. 503 tells load balancers, monitoring, and client retry logic "the server is unhealthy" — which can trigger circuit breakers, failovers, or alerting for a condition that isn't actually a server health problem.
- **Reporting global numbers when the limit is per-key (or vice versa).** If `RateLimit-Remaining` reflects some aggregate the client doesn't have, its self-throttling math is calibrated to the wrong thing.
- **Forgetting the headers on success responses.** A 429-only header strategy means the client only learns it's near the limit at the exact moment it's already been rejected — reactive, not preventive.
- **Not exposing headers through a CORS-enabled browser client.** If your API is called from a browser, `RateLimit-*` and `Retry-After` headers must be listed in `Access-Control-Expose-Headers`, or JavaScript `fetch` code literally cannot read them even though they're on the wire. This is a very common silent failure.
- **Treating `Retry-After` as authoritative down to the millisecond.** It's a hint computed against server-side state that keeps moving. Clients should add jitter (a small random delay on top) rather than retrying at the exact instant `Retry-After` elapses — otherwise every throttled client retries in the same instant and you get a synchronized thundering herd right at the reset boundary.
- **Confusing this 429 with a quota-exhaustion rejection.** "You're going too fast" (seconds-scale, retry soon) and "you're out of monthly quota" (month-scale, retry never helps, only paying/upgrading does) are different failure modes and deserve different bodies, even if they share the 429 status code. Don't attach a `Retry-After: 2592000` (30 days) to a quota message and call it the same pattern — say so explicitly in the body instead.

## Terms used

- **429 Too Many Requests** — the HTTP status code (RFC 6585) reserved for rate-limit rejections; distinct from 503 (server unavailable) and 403 (forbidden).
- **`Retry-After`** — an HTTP header (also used by 503 responses) giving a delay in seconds or an absolute date after which the client may retry.
- **`RateLimit-Limit` / `RateLimit-Remaining` / `RateLimit-Reset`** — the header family (IETF draft standard; also seen with an `X-RateLimit-` legacy prefix) reporting the ceiling, remaining allowance, and time-to-reset for the current window, present on both allowed and rejected responses.
- **Jitter** — random variation added to a client's computed retry delay so that many simultaneously-throttled clients don't all retry at the exact same instant.
- **Thundering herd** — a load spike caused by many clients retrying in synchronized lockstep, often self-inflicted by a naive shared backoff formula.
- **`Access-Control-Expose-Headers`** — the CORS response header a server must set to let browser JavaScript read non-default response headers like `RateLimit-*`.

## Going deeper

- Read RFC 6585 (the section defining 429) to see the original, narrow intent of the status code — it's short.
- Read the IETF "RateLimit header fields for HTTP" draft to see the reasoning behind standardizing `RateLimit-*` over the older `X-RateLimit-*` convention, and check its current status (drafts evolve).
- Look at how a couple of major public APIs you already use document their rate-limit headers — compare naming, units (seconds vs. epoch timestamps for `Reset`), and whether they expose headers on success responses too. The variation across real APIs is itself instructive.
- Look up exponential backoff with jitter as a client-side pattern — it's the natural complement to server-side `Retry-After`, for the case where a client library wants sane defaults even without header guidance.

## Check yourself

<details>
<summary>Questions</summary>

1. Why is 429 the correct status code instead of 503, even though both mean "you didn't get what you asked for right now"?
2. What does `Retry-After` tell the client that `RateLimit-Remaining` does not, and vice versa?
3. Why should `RateLimit-*` headers appear on successful (200) responses, not just on 429s?
4. A browser-based client says it can't read your `RateLimit-Remaining` header even though you can see it in the raw HTTP response with curl. What's the likely cause?
5. Why should a client add jitter on top of the `Retry-After` value instead of retrying at exactly that many seconds?

</summary>
<details>
<summary>Answers</summary>

1. 503 signals the server itself is unhealthy or unavailable, which can trigger failovers, circuit breakers, or paging — none of which fix a per-key rate limit. 429 correctly scopes the problem to this caller's request rate, leaving the server's health status untouched.
2. `Retry-After` answers "when can I try again" (a delay or timestamp); it says nothing about capacity. `RateLimit-Remaining` answers "how much room is left right now" but doesn't tell you when that number will change. They're complementary — one is temporal, one is quantitative.
3. Because headers on a 429 are purely reactive — the client only learns it's near the edge after being rejected. Headers on 200s let a client watch `Remaining` trend downward and slow itself proactively, avoiding the 429 entirely.
4. CORS: the server needs to list `RateLimit-Remaining` (and any other custom headers) in `Access-Control-Expose-Headers`. Without it, browsers hide those headers from JavaScript even though they're present on the wire.
5. Without jitter, every client throttled at the same moment computes the same wait and retries in the same instant, recreating a load spike right at the reset boundary — a self-inflicted thundering herd. Jitter spreads retries out.

</details>
</details>

## TL;DR

- A rate-limit rejection should be **429 Too Many Requests**, never 503 (server health) or 403 (permissions).
- **`Retry-After`** tells the client when to come back (seconds or an HTTP-date); compute it from real limiter state, don't hardcode it.
- The **`RateLimit-Limit` / `RateLimit-Remaining` / `RateLimit-Reset`** header family reports ceiling, remaining, and reset time — put it on *every* response, not just 429s, so clients can self-throttle before they're rejected.
- `X-RateLimit-*` is the common legacy prefix; `RateLimit-*` (no prefix) is the IETF-draft direction — check what the specific system you're integrating with actually uses.
- Headers must be readable: for browser clients, list them in `Access-Control-Expose-Headers` or JavaScript can't see them.
- Key the reported numbers to the same key you rate-limited on (per-IP, per-user, per-tenant) — mismatched scope misleads client backoff math.
- Clients should add jitter on top of `Retry-After` to avoid synchronized thundering-herd retries.
- Traffic-shaping 429s ("too fast") and quota-exhaustion rejections ("out of monthly allowance," Lesson 7) are different failure modes — don't reuse the same `Retry-After` semantics for both.
- A body-level error message is a necessary fallback since some clients/proxies don't surface headers to application code.
