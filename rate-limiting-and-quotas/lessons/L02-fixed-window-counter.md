# The Fixed Window Counter
> The simplest limiter — count requests per key per clock-aligned window — and its boundary-burst flaw that leaks 2N across the seam.

**Tier:** 2/10 - First Counter | **Lesson handle:** `fixed-window-counter`

## Intuition

Imagine a bouncer at a club door holding a clicker. The rule is "100 people per hour." At the top of every hour, the bouncer resets the clicker to zero. As people walk in, they click it up. Once it hits 100, the door closes until the clock ticks over to the next hour, at which point the clicker resets and the door reopens.

That's the entire idea of a fixed window counter. No timers to track per-request, no sliding math, no token math — just a count and a clock. It is the limiter a team reaches for on day one, because it can be described in one sentence and implemented in a few lines.

The lesson from the previous rung was that "too many requests" is a normal, expected condition your system should be designed to say out loud rather than crumble under. The fixed window counter is the crudest possible tool for saying it. It works, it is cheap, and it is wrong at the edges in a specific, predictable way that every engineer eventually discovers the hard way: right at the boundary between one window and the next, the bouncer's clicker resets to zero even though a crowd just walked through seconds ago — and a second crowd of the same size can walk through immediately after. The "100 people per hour" promise quietly becomes "up to 200 people in about 2 seconds, twice an hour, if you time it right."

## What's actually happening

A fixed window counter needs exactly three pieces of state per key:

1. **A count** — how many requests have been seen so far in the current window.
2. **A window start timestamp** (or just knowledge of the window boundary, e.g. "the current calendar minute").
3. **A limit** — the max allowed count before requests get rejected.

The algorithm on each incoming request:

- Compute which window "bucket" the current time falls into (e.g. `floor(now / window_size)`).
- If this bucket is different from the stored bucket, reset the count to 0 and store the new bucket.
- If `count < limit`: increment count, allow the request.
- Else: reject the request.

That's it. No background job, no sweeping, no decay function. The window is *aligned to the clock* — e.g. every window starts at `:00` seconds of each minute, not "60 seconds after the first request I happened to see." That clock alignment is what makes it "fixed": every key sharing the same window size resets at the same wall-clock instant, which is exactly why it's cheap (you can derive the bucket ID from `now` with pure math, no per-key window-start bookkeeping) — and exactly why it has a flaw.

### The boundary-burst flaw

Here is the failure mode in concrete terms. Say the limit is 100 requests/minute, and the window is aligned to the clock minute.

- At `12:00:59` (one second before the window resets), a client sends 100 requests. All allowed — the `12:00` window's count reaches 100, right at the wire.
- At `12:01:00`, the window rolls over. The counter resets to 0.
- At `12:01:00.5` (half a second later), the same client sends another 100 requests. All allowed — this is the `12:01` window, and it starts fresh.

Net result: 200 requests landed inside a roughly 1.5-second span, against a limit that was supposed to mean "no more than 100 requests in any 60-second span." The client didn't cheat or exploit a bug — they just happened to send traffic near a boundary, and the fixed window's amnesia at the reset instant let two full allowances stack on top of each other. This is often shorthanded as "leaking 2N across the seam": a limit of N per window can, in the worst case, let up to 2N through in a window's worth of time centered on the boundary.

This isn't a rare edge case you can wave away — it is trivially reproducible by any client (or attacker) that notices the periodicity and works with it, and it happens *by accident* for organic traffic too: cron jobs, scheduled batch syncs, and retry-with-backoff logic all tend to cluster near round-number time boundaries.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Fixed Window Limiter
    Note over L: Window 12:00:00-12:00:59<br/>count=0, limit=100
    C->>L: 100 requests near 12:00:59
    L-->>C: all 100 allowed (count reaches 100)
    Note over L: clock rolls to 12:01:00<br/>window resets: count=0
    C->>L: 100 requests at 12:01:00
    L-->>C: all 100 allowed (new window, fresh count)
    Note over C,L: ~200 requests in ~1 second,<br/>limit was "100 per minute"
```
**The reset at the window boundary has no memory of the previous window, so two full allowances can land back-to-back.**

> **Common misconception:** "If the limit is 100/minute, then over any 60-second span, at most 100 requests get through." That's true for a *sliding* window (rung 3), but false for a *fixed* window. A fixed window only guarantees the limit holds within each clock-aligned bucket — it says nothing about arbitrary 60-second spans that straddle two buckets.

### Why teams still reach for it

Despite the flaw, fixed window counters are extremely common as a first line of defense, and understanding *why* matters as much as understanding the flaw:

- **O(1) storage per key** — one integer and (implicitly) one bucket ID.
- **No per-request cleanup** — you never need to expire old timestamps or decay a value on a schedule; the next request that lands in a new bucket does the reset for free, lazily.
- **Trivial to reason about and debug** — "you get 100 in this minute" is easy to explain to a support engineer or a customer.
- **Cheap in a distributed setting** — because the bucket ID is derived purely from wall-clock time (not from "when did this key's window start"), many keys can share window alignment, and the state itself is just `INCR key_bucket` with a TTL — a single atomic operation that maps directly onto a Redis command.

That last point matters: the fixed window counter isn't just conceptually simple, it maps almost one-to-one onto `INCR` + `EXPIRE` in a key-value store, which is why it shows up so often as the "quick and dirty" first implementation before a team invests in something smarter.

## The workflow (copy this)

This is the mental checklist for implementing (or recognizing) a fixed window counter correctly:

1. **Pick a window size** — e.g. 1 second, 1 minute, 1 hour. Smaller windows mean the boundary-burst problem happens more often but each leak is smaller in absolute terms; larger windows mean rarer but bigger leaks.
2. **Derive the bucket ID from wall-clock time**, not from "time of first request in this window": `bucket = floor(unix_time / window_size)`. This is what makes all clients/keys align to the same reset instants and keeps the implementation stateless about *when* a window started.
3. **Store `(key, bucket) -> count`.** In Redis this is typically a key like `ratelimit:{key}:{bucket}`.
4. **On each request:** `INCR` the counter for `(key, bucket)`; if this is the first increment for that bucket, set a TTL roughly equal to the window size so old buckets clean themselves up automatically.
5. **Compare the returned count to the limit.** If it exceeds the limit, reject (see rung 6 for *how* to reject well — status code and headers). If not, allow.
6. **Decide, explicitly, whether the boundary-burst flaw is acceptable for this use case.** For a rough abuse backstop at the edge (rung 5), it usually is — you're not trying to be precise, you're trying to be cheap and fast. For a hard product entitlement (rung 7) where "2x the paid quota" is a revenue problem, it usually is not, and you should look at rung 3's alternatives instead.

## Produce the artifact

Below is a minimal, self-contained reference implementation showing the algorithm plus a script that *demonstrates* the boundary-burst flaw by simulating requests clustered around a window edge. This is meant to be read, not treated as production code — no distributed locking, no clock-skew handling.

```python
import time

class FixedWindowLimiter:
    def __init__(self, limit: int, window_seconds: int):
        self.limit = limit
        self.window_seconds = window_seconds
        self._counts = {}  # (key, bucket) -> count

    def _bucket(self, now: float) -> int:
        return int(now // self.window_seconds)

    def allow(self, key: str, now: float) -> bool:
        bucket = self._bucket(now)
        state_key = (key, bucket)
        current = self._counts.get(state_key, 0)
        if current >= self.limit:
            return False
        self._counts[state_key] = current + 1
        return True


def demonstrate_boundary_burst():
    limiter = FixedWindowLimiter(limit=100, window_seconds=60)
    key = "demo-client"

    # 100 requests land in the last second of the 12:00 window (t=59.0..59.99)
    window_a_start = 0.0
    allowed_a = sum(
        limiter.allow(key, window_a_start + 59.0 + i * 0.01) for i in range(100)
    )

    # 100 more requests land in the first half-second of the 12:01 window
    window_b_start = 60.0
    allowed_b = sum(
        limiter.allow(key, window_b_start + i * 0.005) for i in range(100)
    )

    print(f"allowed in window A (near close): {allowed_a}")
    print(f"allowed in window B (right after reset): {allowed_b}")
    print(f"total allowed in ~1.5s span: {allowed_a + allowed_b}")
    print(f"nominal limit per 60s window: {limiter.limit}")


if __name__ == "__main__":
    demonstrate_boundary_burst()
```

Running this prints `allowed in window A: 100`, `allowed in window B: 100`, `total allowed in ~1.5s span: 200` — twice the nominal per-minute limit, inside a window smaller than two seconds. That's the artifact: not a diagram, but a reproducible demonstration that the flaw is real and mechanical, not theoretical.

## Pitfalls

- **Deriving the bucket from "time since first request" instead of wall-clock time.** This turns your fixed window into a *per-key sliding start* window, which sounds like an improvement but actually just moves the boundary problem to an unpredictable, client-controlled instant, and loses the nice property that all buckets for a key align to round clock boundaries (which is what makes TTL-based cleanup and cross-node bucket agreement easy).
- **Forgetting to set a TTL / expiry on old buckets.** Without cleanup, your key-value store accumulates one entry per `(key, bucket)` pair forever. This isn't a correctness bug in the algorithm, but it is an operational one.
- **Assuming the limit is a hard ceiling over any rolling span.** As shown above, it is only a hard ceiling *within* a single aligned window. Communicate this distinction to anyone consuming the limit's guarantees (support, docs, other engineers) — "100/minute" phrased without qualification invites the wrong mental model.
- **Choosing a window size that's too coarse for the traffic pattern.** A 1-hour window means a boundary burst can smuggle through a full extra hour's allowance in seconds, once per hour — a much bigger absolute leak than the same relative leak on a 1-second window.
- **Treating the flaw as automatically disqualifying.** For coarse, cheap, first-line abuse protection, letting an attacker occasionally get 2x through for a few seconds is often an acceptable tradeoff against the simplicity and cost of the fixed window. The mistake is not choosing this algorithm — it's choosing it *without knowing* about the tradeoff, or using it where the tradeoff is unacceptable (see the algorithm family in the next rung).

## Terms used

- **Window** — a fixed span of time (e.g. 1 minute) during which requests are counted against a limit.
- **Clock-aligned / clock-anchored window** — a window whose boundaries fall at round wall-clock instants (e.g. every minute starts at `:00`), computed the same way for every key, rather than starting whenever the first request for that key happens to arrive.
- **Bucket** — the specific window instance a request falls into, usually identified by an integer derived from dividing the current time by the window size.
- **Boundary burst / boundary leak** — the flaw where clustering requests around a window's reset instant lets close to double the nominal limit through in a short span straddling two windows.
- **TTL (time-to-live)** — an expiry set on a stored counter so it's automatically cleaned up once its window is long past, common in key-value stores like Redis via `EXPIRE`.

## Going deeper

- The next rung (Token, Leaky, and Sliding) directly answers "how do you fix the boundary-burst flaw" — sliding window approaches (either a true sliding log, or a weighted approximation blending the previous and current fixed windows) close this gap at some added cost in memory or computation.
- Worth sitting with the intuition that the fixed window's cheapness *comes from* the same property that causes the flaw: because bucket IDs are pure functions of wall-clock time, there's no need to track a per-key window-start, which is also exactly why the algorithm has no memory of "how many requests just happened in the previous window."
- If you want to see this in a real system, `INCR`/`EXPIRE` against Redis is the textbook implementation — it's worth tracing through what happens to that key's value across a window boundary to build intuition before moving to more complex algorithms.

## Check yourself

1. Why does deriving the bucket ID from `floor(now / window_size)` rather than "time since first request in this window" matter for correctness and simplicity?
2. A service enforces "1000 requests/hour" with a fixed window. What is the theoretical maximum number of requests a client could get through in a 2-second span straddling an hour boundary?
3. Why is a fixed window counter such a natural fit for `INCR` + `EXPIRE` in Redis, compared to the algorithms coming in the next rung?
4. Give one scenario where the boundary-burst flaw is an acceptable tradeoff, and one where it isn't.
5. What's wrong with the statement "a 100/minute fixed window guarantees no more than 100 requests in any 60-second period"?

<details><summary>Answers</summary>

1. Wall-clock-derived buckets mean every request (and every key) agrees on when a window starts and ends without any stored state beyond the count itself — the bucket ID is computed the same way everywhere, which is what makes the storage O(1) per key and the reset "free" (just a new bucket ID, no explicit reset logic needed). Deriving it from first-request time requires storing and checking a per-key start timestamp, and makes the boundary instant unpredictable and client-influenced.
2. 2000 — up to 1000 requests can land in the last instant of one hour-window, and up to another 1000 in the first instant of the next, both within the same short real-time span.
3. Because the state per key-window is a single counter that only ever increments and expires — exactly what `INCR` (atomic increment) plus `EXPIRE` (TTL) does natively. Token bucket and sliding window approaches need to track more than a bare count (a timestamp/refill state, or a log of individual request times), which doesn't map onto a single atomic primitive as cleanly.
4. Acceptable: a coarse edge/CDN-level rule meant to catch obviously abusive traffic cheaply, where an occasional 2x burst for a couple seconds isn't a real threat. Not acceptable: a hard billing entitlement (e.g. "1000 API calls included in your plan this hour") where a client learning to double their allowance via boundary timing is a direct revenue leak.
5. It conflates "any 60-second period" with "any single clock-aligned 60-second window." The guarantee only holds within one aligned window; it does not hold for a 60-second span that straddles two windows, which is precisely the boundary-burst case.

</details>

## TL;DR

- Fixed window counter: count requests per key within a window aligned to wall-clock time; reset to 0 when the clock crosses into a new window.
- Needs only `(key, bucket) -> count`, computed via `floor(now / window_size)` — maps cleanly onto Redis `INCR` + `EXPIRE`.
- Cheap, stateless-per-request, easy to explain — a common first implementation and still a reasonable choice for coarse abuse protection.
- Flaw: no memory across the reset boundary, so up to ~2x the nominal limit (2N) can pass in a short span straddling two windows.
- The flaw is deterministic and exploitable by anyone who notices the periodicity, and happens by accident with scheduled/batch traffic too.
- The limit only guarantees "N per aligned window," not "N per any rolling span of that length" — don't communicate it as the latter.
- Whether the boundary-burst flaw is acceptable depends on the stakes: fine for a cheap edge backstop, risky for a hard billing entitlement.
- The next rung's sliding/token-based algorithms exist specifically to close this gap at some added cost.
