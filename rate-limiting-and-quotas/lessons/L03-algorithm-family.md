# Token, Leaky, and Sliding
> Three ways to answer "is this request allowed right now" — each trading burst tolerance for smoothness differently.

**Tier:** 3/10 - The Algorithm Family | **Lesson handle:** `algorithm-family`

## Intuition

The fixed window counter from the last lesson has one job: count requests in a box, reset the box, repeat. That simplicity is also its whole problem — the box has hard edges, and hard edges leak.

Think about three different ways to run a nightclub with a 100-person capacity:

- **Token bucket**: The bouncer hands out wristbands from a bucket that refills at a steady rate. If nobody's come by in a while, the bucket is full and a big group can walk in all at once. Once it's empty, people wait for the next wristband to drip in.
- **Leaky bucket**: People line up, and the bouncer lets exactly one person in every few seconds, no matter how the line built up. A flash mob outside doesn't matter — the club fills at a fixed, boring, constant rate.
- **Sliding window**: The bouncer doesn't use a bucket at all. They just look at everyone who walked in during the *last* 60 seconds, continuously, and stop admitting once that rolling count hits 100.

All three are answering the same question — "has this key used up its allowance?" — but they define "right now" differently, and that difference is the entire lesson. Fixed window asks "how many so far in *this* box?" These three algorithms ask a better question, each in its own way, and picking between them is a tuning decision, not a correctness decision — all three are correct. They just shape traffic differently.

## What's actually happening

Each algorithm can be described as: **how do you track usage, and what happens when a request arrives?**

**Token bucket.** A bucket holds tokens, capped at some `capacity`. Tokens refill continuously (or in small steps) at `refill_rate` tokens per second. Every incoming request tries to remove one token (or N tokens, for a weighted request). If a token is available, the request proceeds and the token is spent. If the bucket is empty, the request is rejected. Because the bucket can fill up during idle periods, a client that hasn't made a request in a while walks in with a full bucket and can burst up to `capacity` requests instantly before being throttled down to the steady refill rate. This is the algorithm that says "I don't care about your instantaneous rate, I care about your average rate over time, and I'll let you save up."

**Leaky bucket.** Conceptually inverted from token bucket, though the two get confused constantly. Requests arrive and are placed into a queue (the "bucket"). The bucket drains — processes one request — at a fixed rate, regardless of how fast requests are arriving. If the queue is full when a new request arrives, that request is dropped (or rejected). The output rate is *always* constant; what varies is the queue depth and whether requests get dropped for arriving too fast. There is no such thing as a burst getting through faster than the drain rate — the whole point of leaky bucket is to smooth bursts into a steady trickle, at the cost of added latency (waiting in the queue) for the bursty caller.

**Sliding window.** Instead of resetting a counter at a clock boundary, track requests with a rolling lookback. Two common implementations:
- *Sliding window log*: store a timestamp for every request in the window, count how many fall within the last `window_size` seconds, evict older ones. Perfectly accurate, but memory cost scales with request volume.
- *Sliding window counter (approximation)*: keep two fixed-window counters (current and previous) and compute a weighted estimate — e.g., `previous_window_count * (overlap_fraction) + current_window_count`. Much cheaper than the log, and it's the version most real systems actually run, because it fixes the fixed-window boundary-burst problem from Lesson 2 (up to 2N at the seam) with a small, bounded approximation error instead of an unbounded one — no log to store, no per-request timestamp bookkeeping.

Here's the qualitative axis all three sit on:

```mermaid
quadrantChart
    title Burst tolerance vs rate smoothness
    x-axis Smooths output rate --> Allows bursts
    y-axis Simple to reason about --> Complex to reason about
    quadrant-1 Bursty and complex
    quadrant-2 Bursty and simple
    quadrant-3 Smooth and simple
    quadrant-4 Smooth and complex
    Token bucket: [0.75, 0.35]
    Leaky bucket: [0.1, 0.3]
    Sliding window log: [0.55, 0.75]
    Sliding window counter: [0.5, 0.45]
```
**Takeaway: token bucket buys burst tolerance, leaky bucket buys a flat output rate, and sliding window buys accuracy at the fixed-window boundary — pick the axis that matches the failure you're actually defending against.**

The decision that actually matters in practice is usually **"do I want to allow bursts or not?"** — because that's a product and infrastructure question, not an implementation detail:

- If a downstream system (a database, a third-party API you pay per-call, a legacy service that falls over under spikes) genuinely cannot tolerate a burst, you want **leaky bucket** — it enforces a hard ceiling on instantaneous rate by construction.
- If your system can absorb a burst just fine and you'd rather let users who've been idle "spend" some saved-up capacity — a mobile app that syncs once an hour, a CI pipeline that fires a batch of requests — you want **token bucket**. This is by far the most common choice for public APIs, because it matches how real clients actually behave: idle, then bursty.
- If you mainly care about closing the fixed-window boundary-leak exactly and don't have a strong opinion about bursts either way, **sliding window counter** is the pragmatic default — cheap, accurate enough, and it's what you get "for free" if you're evolving a fixed-window counter into something better without rearchitecting.

> **Common misconception:** token bucket and leaky bucket are not two names for the same idea viewed from different angles. Token bucket controls *admission* — it says "you may enter now" and then gets out of the way, so the request executes immediately with whatever burstiness the caller wants (up to capacity). Leaky bucket controls *rate of execution* — it queues and paces requests through, so even an accepted request may sit and wait; the caller can be admitted but not run yet. If you need a queue with a max depth and a strict egress rate, that's leaky bucket. If you need an allowance that replenishes and lets saved-up capacity be spent all at once, that's token bucket. Mixing them up in a design doc is one of the most common rate-limiting mistakes.

Tuning knobs, so you can reason about a live system instead of just naming the algorithm:

| Algorithm | Key parameters | What raising the parameter does |
|---|---|---|
| Token bucket | `capacity` (bucket size) | Larger burst allowed before throttling kicks in |
| Token bucket | `refill_rate` | Higher sustained/average throughput allowed |
| Leaky bucket | `queue size` | More requests can wait during a spike, but adds latency |
| Leaky bucket | `drain rate` | Higher sustained throughput allowed (same idea as refill rate) |
| Sliding window | `window_size` | Longer memory — a burst has to be sustained longer to trip the limit |
| Sliding window | `limit` (max in window) | Higher count allowed within any given window |

Note the family resemblance: token bucket's `refill_rate` and leaky bucket's `drain rate` are the same knob wearing two names — both define the long-run sustained rate. The difference is entirely in what happens to a burst that arrives faster than that rate: token bucket lets it through immediately (up to capacity) with no added latency, leaky bucket makes it wait in line.

## The workflow (copy this)

A repeatable way to pick and reason about the right algorithm for a given limiter, before you write a line of enforcement code:

1. **Name the failure you're preventing.** "A single client hammering the login endpoint" is different from "the database falls over above 500 writes/sec regardless of who's asking." The first is about a key being abusive; the second is about total system capacity. Write it down in one sentence.
2. **Ask: can the protected resource tolerate a burst?** If a burst would legitimately break something downstream (rate-limited third-party API, a fragile batch job, connection pool exhaustion) — lean leaky bucket. If the resource is fine with spikes as long as the *average* stays sane (typical stateless HTTP handlers, read-heavy caches) — lean token bucket.
3. **Ask: do legitimate clients burst on purpose?** Mobile apps syncing after being backgrounded, webhooks retrying in a batch, dashboards refreshing multiple widgets at once — these are real, benign burst patterns. Punishing them with leaky bucket's flat pacing adds latency for no safety benefit. Token bucket is usually the better fit here.
4. **Ask: do I already have fixed-window counters and just want to patch the boundary bug?** If so, sliding window counter is the least invasive upgrade — same storage shape (two integers per key instead of one), same cost, closes the 2N leak.
5. **Pick refill/drain rate first, capacity/queue-size second.** The rate should match your actual sustainable throughput (an infrastructure number, not a guess). Capacity/queue-size is the burst allowance — start conservative (e.g., a few seconds' worth of the sustained rate) and widen only if legitimate traffic gets throttled.
6. **State the tradeoff you're accepting out loud.** Every choice here rejects something: token bucket accepts short bursts above your "true" sustained rate; leaky bucket accepts added latency for bursty legitimate clients; sliding window counter accepts a small approximation error at the boundary instead of eliminating it entirely (only the sliding window *log* eliminates it, at higher cost). Naming the accepted tradeoff in a comment or design note saves the next engineer from re-litigating it.

```mermaid
flowchart TD
    A["Can the protected resource\nsurvive a burst?"] -->|No, must stay flat| B["Leaky bucket"]
    A -->|Yes, spikes are fine| C["Do legitimate clients\nburst on purpose?"]
    C -->|Yes, save-up behavior| D["Token bucket"]
    C -->|No strong burst need,\njust fixing window-edge leak| E["Sliding window counter\n(or log, if exact)"]
```
**Takeaway: the choice collapses to two yes/no questions about the resource and the client, not a preference for one algorithm's elegance.**

## Produce the artifact

Write a one-paragraph **algorithm decision note** for one real endpoint you own or are designing against. Fill in this template with actual specifics, not placeholders:

```
Endpoint: <method + path>
Failure being prevented: <one sentence, from workflow step 1>
Can the downstream resource tolerate a burst? <yes/no + why>
Do legitimate clients burst on purpose? <yes/no + example>
Algorithm chosen: <token bucket | leaky bucket | sliding window counter | sliding window log>
Rate: <N requests/sec, your best real number or "TBD, pending load test">
Capacity/queue-size/window: <N>
Tradeoff accepted: <one sentence — what does this choice give up>
```

Keep every quantitative field honest — if you don't actually know your sustained-throughput number yet, write "TBD, pending load test" rather than inventing one. The point of the artifact is the *reasoning chain*, not decorative precision.

## Pitfalls

- **Treating token bucket and leaky bucket as interchangeable.** They produce different latency and burst behavior. Swapping one for the other in an existing system without re-reading this distinction is a common silent regression — requests that used to return immediately (token bucket, capacity available) start queueing (leaky bucket), and nobody notices until p99 latency creeps up.
- **Setting bucket capacity to match the refill rate exactly.** A `capacity = refill_rate` bucket (e.g., 10 tokens, refills 10/sec) allows almost no real burst — it behaves close to a smoothed limiter anyway, defeating the reason you picked token bucket in the first place. Burst allowance should usually be a meaningful multiple of the per-second rate if the point is to tolerate idle-then-burst clients.
- **Choosing sliding window log at scale without accounting for memory.** Storing a timestamp per request per key is fine at low volume and expensive fast at high volume — that's exactly why the sliding window *counter* approximation exists. Don't reach for the log version by default; reach for it only when you specifically need exactness (e.g., a security-sensitive limiter where the approximation error itself is a risk).
- **Forgetting that "sliding window counter" is an approximation, not exact.** It assumes uniform request distribution within the previous window to compute the weighted estimate. Under adversarial or very bursty traffic this assumption breaks down and the real count can drift from the estimate — usually in the safe direction (slightly under-counting near the very start of a window), but it's worth knowing it's an estimate, not ground truth, when debugging "why did this get through."
- **Picking an algorithm before naming the failure.** Reaching for token bucket because it's the most commonly cited algorithm, without asking whether the downstream resource can actually take the burst it allows, is how "we added rate limiting" and "the database still falls over" coexist.

## Terms used

- **Token bucket** — admission-control algorithm: tokens refill at a steady rate into a capped bucket; a request consumes a token to proceed; empty bucket means rejection; allows bursts up to bucket capacity.
- **Leaky bucket** — pacing algorithm: requests queue and drain at a fixed rate regardless of arrival pattern; enforces a hard ceiling on execution rate; adds latency for bursty callers rather than rejecting them outright (variants can also reject on queue overflow).
- **Sliding window log** — exact rate limiting via a stored timestamp per request, counting how many fall within a rolling lookback window; accurate but memory-heavy at scale.
- **Sliding window counter** — approximate rolling-window limiting using two fixed-window buckets and a weighted blend based on how far into the current window the request arrived; cheap and closes the fixed-window boundary-burst gap.
- **Refill rate / drain rate** — the sustained, steady-state throughput a limiter allows; the same underlying concept named differently by token bucket (refill) and leaky bucket (drain).
- **Capacity / queue size** — the burst allowance: how much a client can "save up" (token bucket) or how deep the wait line can get (leaky bucket) before rejection.
- **Boundary-burst leak** — the fixed-window flaw (from Lesson 2) where up to 2N requests can slip through across a window seam; sliding window approaches exist specifically to close this gap.

## Going deeper

- Read your infrastructure or API gateway's actual rate-limiting documentation (many gateways and CDNs implement one of these algorithms internally, often token bucket) to see which one it uses by default — this tells you what behavior you're already getting without configuring anything.
- If you're evaluating a Redis-backed limiter, look at how the token bucket or sliding-window-counter logic is implemented atomically (commonly via a Lua script or `MULTI`/`EXEC`) — that concurrency detail becomes central once you get to distributed rate limiting later in this guide.
- Try sketching the queueing-theory framing of leaky bucket (arrival rate vs. service rate, queue depth over time) if you want the deeper "why does this add latency" intuition — it's the same shape as any bounded-queue system.

## Check yourself

<details>
<summary>Q1. A mobile app syncs once every few hours, then sends a quick burst of 30 requests when it wakes up. Which algorithm naturally accommodates this pattern without added latency, and why?</summary>

Token bucket. During the idle hours, the bucket refills to full capacity, so the burst of 30 requests on wake-up can be admitted immediately (up to `capacity`) without queueing, then the client is throttled back to the steady refill rate. Leaky bucket would instead queue the burst and drain it at a fixed rate, adding latency the client doesn't need to incur.
</details>

<details>
<summary>Q2. What specifically does leaky bucket guarantee that token bucket does not?</summary>

A hard, constant ceiling on the *rate at which requests actually execute/exit* the system, regardless of how bursty the arrivals are. Token bucket guarantees an average rate over time but allows short-term execution spikes up to bucket capacity; leaky bucket flattens execution to a fixed pace no matter what.
</details>

<details>
<summary>Q3. Why is the sliding window counter described as an approximation rather than exact, and what does it trade away to get its efficiency?</summary>

It estimates the current rolling count as a weighted blend of the previous window's total and the current window's total (weighted by how far into the current window you are), assuming requests were roughly uniformly distributed within the previous window. That assumption isn't always true, so the estimate can drift slightly from the true rolling count. In exchange, it avoids storing a per-request timestamp log, keeping storage at two counters per key instead of scaling with request volume.
</details>

<details>
<summary>Q4. Your team says "we're using leaky bucket" but the described behavior is "clients get a burst allowance that refills over time and requests execute immediately once admitted." Is that actually leaky bucket?</summary>

No — that's token bucket. The tell is "requests execute immediately once admitted" (no queueing/pacing) and "burst allowance that refills" (a capacity + refill rate). Leaky bucket would instead describe requests queueing and draining at a fixed pace, with added latency for bursty callers.
</details>

<details>
<summary>Q5. If you're patching an existing fixed-window counter purely to fix the boundary-burst leak, with no strong opinion about burst tolerance either way, which algorithm is the pragmatic default, and why?</summary>

Sliding window counter. It's the least invasive upgrade from fixed window — same storage shape (a small fixed number of counters per key instead of one), similarly cheap, and it directly closes the up-to-2N boundary leak without requiring a full redesign around burst-allowance semantics like token bucket or a queue like leaky bucket.
</details>

## TL;DR

- Fixed window (Lesson 2) leaks up to 2N requests at window boundaries; token bucket, leaky bucket, and sliding window are three different fixes with different tradeoffs — not competing "better" versions of the same idea.
- **Token bucket**: refills at a steady rate into a capped bucket; admits bursts up to capacity immediately, no queueing; best when idle-then-burst clients are legitimate and the resource can absorb spikes.
- **Leaky bucket**: queues requests and drains them at a fixed rate; flattens output regardless of arrival pattern; best when the downstream resource genuinely cannot tolerate a burst, at the cost of added latency for bursty callers.
- **Sliding window log**: exact rolling count via stored timestamps; accurate but memory-heavy at scale.
- **Sliding window counter**: cheap approximation blending two fixed-window counters; the pragmatic default when you're mainly closing the boundary-leak bug.
- Token bucket's `refill_rate` and leaky bucket's `drain rate` are the same underlying "sustained throughput" knob wearing two names; `capacity`/`queue size` is the separate "how much burst" knob.
- Decision shortcut: can the resource tolerate a burst? Do legitimate clients burst on purpose? Those two yes/no answers point you to an algorithm.
- Every choice trades something away — name the tradeoff explicitly so the next engineer doesn't re-litigate it blind.
