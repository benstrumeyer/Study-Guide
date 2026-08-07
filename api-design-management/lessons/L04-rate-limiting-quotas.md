# Rate limiting & quotas

> Rate limiting protects the system in the *short term* (no more than 10 req/s); quotas govern the *long term* (100k req/month). Same machinery, different time horizon and purpose.

## Intuition

A highway on-ramp meter lets one car per green light onto the freeway — that's rate limiting, smoothing a burst so the road never seizes. Your monthly data cap is a quota — a long-horizon accounting of total usage for fairness and billing. Both cap consumption, but one is about *instantaneous flow* and the other about *cumulative volume*, and you usually want both.

## What's actually happening

The distinction drives everything downstream:

```
Rate limiting -> short term, protection.   "<=10 requests per second"
                 Goal: shield the system from bursts and abuse.
Quota         -> long term, business.      "<=100,000 requests per month, free tier"
                 Goal: fairness, capacity planning, monetization.
```

**Four canonical algorithms**, each fixing the previous one's flaw:

```mermaid
flowchart TD
  FW[Fixed window: count per clock-minute] -->|boundary-burst flaw| SW[Sliding window: count trailing N seconds]
  TB[Token bucket: refilling pool, 1 per request] -->|allows controlled bursts| Burst[burst-friendly]
  LB[Leaky bucket: queue drains at constant rate] -->|smooths output| Smooth[constant downstream rate]
```

```
Fixed window   : count requests per clock-minute; hard reset at :00.
                 FLAW: 100 requests in the last second of one window + 100 in the first
                 second of the next = 200 in 2 seconds, technically "compliant."

Sliding window : for each request, look back exactly N seconds from NOW and count.
                 No fixed boundary exists to game. Strict trailing-window fairness.

Token bucket   : a bucket of N tokens refills at R/sec; each request spends one.
                 Empty bucket -> 429. BURST-FRIENDLY: idle time banks tokens to spend
                 all at once. Good when occasional bursts are acceptable.

Leaky bucket   : requests enter a queue that drains at a CONSTANT rate.
                 Smooths OUTPUT regardless of arrival spikes. Good for protecting a
                 fragile upstream that must never exceed a fixed throughput.
```

The **picking rule**:
- **Token bucket** — you *want* to allow controlled bursts (an idle client spending saved capacity is fine).
- **Sliding window** — you want *strict* trailing fairness with no boundary loophole.
- **Leaky bucket** — you need a *constant* downstream rate to protect a fragile dependency.
- **Fixed window** — the naive baseline you upgrade away from.

**Distributed rate limiting** is the non-obvious scaling trap:

```mermaid
flowchart TD
  C[Client] --> LB[Load balancer]
  LB --> G1[Gateway 1: local counter 10]
  LB --> G2[Gateway 2: local counter 10]
  LB --> G3[Gateway 3: local counter 10]
  G1 --> Bug[Client gets 30/s, not 10/s!]
  G2 --> Bug
  G3 --> Bug
  G1 -.->|shared Redis counter| Fix[Correct: 10/s total]
  G2 -.-> Fix
  G3 -.-> Fix
```

```
With 3 gateway instances each keeping an IN-MEMORY counter of 10/s,
a client spreading requests across all three does 30/s while every instance thinks
it's enforcing 10/s. The fix is a SHARED store (Redis): one counter all instances read.
```

The standard Redis sliding-window implementation is a **sorted set** per client: score = Unix timestamp, member = a per-request nonce. `ZREMRANGEBYSCORE` prunes entries older than the window, `ZADD` inserts the new request, `ZCARD` counts what remains — all three **pipelined into one round trip**, so the whole check costs a single network hop shared across every instance.

The **response contract** is as important as the algorithm:

```
429 Too Many Requests
Retry-After: 30                 <- when to try again (seconds or HTTP-date)
RateLimit-Limit: 100            <- the ceiling
RateLimit-Remaining: 0          <- what's left this window
RateLimit-Reset: 1699999999     <- when the window refreshes
```

Those headers let a well-behaved client self-throttle *before* getting rejected. An API that drops requests without them forces every client to guess and retry blindly — which makes overload worse.

**Tiering** is where this meets the business: the same sliding-window machinery, keyed by the client's plan looked up from the control-plane registry — free (10 req/s, 100k/mo), pro (100 req/s, 10M/mo), enterprise (custom).

## Walkthrough

A gateway quota check, end to end:

1. Request arrives with `X-Client-Id: svc-frontend` (already authenticated — identity must precede counting).
2. The gateway looks up the client's plan from the registry to get its limit.
3. It runs the pipelined Redis sorted-set check against `quota:svc-frontend`: prune, add, count.
4. Count <= limit -> proxy the request, return `RateLimit-Remaining` decremented.
5. Count > limit -> `429` + `Retry-After`, no upstream call made.
6. A "flood x12" burst against a 10/s limit: the first ~10 succeed, the rest get `429`, and the sorted set visibly drains and refills (`ZRANGE quota:svc-frontend 0 -1 WITHSCORES` in `redis-cli`).
7. If Redis is unreachable, the quota stage **fails open** (allow) while auth keeps failing closed — availability without dropping the security floor.

## Tools

- **ioredis / redis** — the client for the sorted-set sliding window; `pipeline()` batches the three ZSET commands into one RTT.
- **Redis sorted sets** — the data structure: `ZADD` inserts a timestamped entry, `ZREMRANGEBYSCORE` evicts stale ones, `ZCARD` counts.
- **@fastify/rate-limit** — a ready-made plugin if you don't hand-roll; know what it's doing underneath.
- **Envoy / Kong rate-limit filters** — how commercial gateways implement the same algorithms in the data plane.
- **redis-cli** — inspect live window state: `ZRANGE quota:<client> 0 -1 WITHSCORES`, `TTL quota:<client>`.
- **The `RateLimit-*` draft headers** — the emerging standard response contract; emit them so clients can self-throttle.
