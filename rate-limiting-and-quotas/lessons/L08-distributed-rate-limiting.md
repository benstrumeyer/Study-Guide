# Distributed Rate Limiting
> Once you have more than one server, "count requests per key" stops being a local variable problem and becomes a distributed systems problem.

**Tier:** 8/10 - The Shared Counter | **Lesson handle:** `distributed-rate-limiting`

## Intuition

Picture a nightclub with one bouncer and one clipboard. The bouncer writes a tally mark every time someone walks in, and turns people away once the tally hits capacity. Simple — one bouncer, one clipboard, one source of truth.

Now the club becomes a chain. Five identical clubs open across the city, all sharing the same brand and the same "200 people max" policy — but each has its own bouncer and its own clipboard. A customer who gets turned away at Club A can simply walk to Club B, where the tally reads zero. The chain's real headcount could be 1,000 people while every individual clipboard insists it's under quota. The limit was real at each doorway and completely fictional for the business as a whole.

This is exactly what happens when you scale a rate limiter horizontally without changing its counting strategy. A counter that lives in one process's memory is a clipboard at one doorway. The moment you run N instances of your service behind a load balancer, you have N clipboards enforcing what was supposed to be one global rule. Fixing this is not about a smarter algorithm — the algorithms from Lesson 3 (token bucket, sliding window, leaky bucket) all still apply. It's about *where the count lives* and what you're willing to pay to keep it truthful.

## What's actually happening

Every rate-limiting algorithm needs mutable state: a counter, a bucket fill level, a timestamped log of recent hits. In a single-process app, that state is just a variable or a hash map sitting in the process's memory — reads and writes are effectively instantaneous and always consistent, because there is only one copy.

Horizontal scaling breaks the "only one copy" assumption. A load balancer spreads requests from the same client across multiple app instances (round-robin, least-connections, sometimes session-sticky), and each instance is a separate process with its own memory. If each instance keeps its own in-memory counter for a given key, that key's true request count is the *sum* across however many instances happened to receive traffic for it — but no single instance knows that sum. Each instance only knows its own slice.

The failure mode is quota inflation, and it scales with fleet size: a client capped at 100 requests/minute against a naive 4-instance in-memory limiter can get roughly 400 requests/minute through, simply by having its requests happen to land on all four instances (which, with a random or round-robin load balancer, they will). The limit isn't wrong — it's just being independently and honestly enforced four times instead of once.

There are two broad ways to fix this, and they trade accuracy for latency in opposite directions:

**1. A shared counter (centralize the state).** Move the counter out of process memory and into something every instance can read and write — almost always Redis, chosen for its speed and its atomic increment/expire primitives. Every instance, on every request, makes a network call to Redis to check-and-increment the count for that key. Now there is exactly one clipboard again, and every bouncer writes to it. This restores correctness (modulo race conditions, discussed below) at the cost of a network round-trip on the hot path of every single request. That round-trip also becomes a shared dependency: if Redis is slow or unreachable, every rate-limit check everywhere is slow or unreachable.

**2. Node-local approximation (decentralize, then reconcile).** Keep counting in local memory for speed, but stop treating each instance's count as final. Two common strategies:
   - **Static allocation**: give each of N instances 1/N of the global limit up front (100 req/min limit, 4 instances -> each gets 25/min locally). No network calls at all, but it's rigid — if traffic for one key skews to one instance (common with sticky sessions or geographic routing), that instance rejects requests while others sit under quota, even though the *global* count is well within budget.
   - **Periodic sync / gossip**: each instance counts locally and periodically pushes its count to a shared store or its peers (e.g. every 1-3 seconds), then adjusts its local view. This smooths out skew better than static allocation but reintroduces a *staleness window* — for that sync interval, the global count each instance believes is true is out of date, so a burst can still slip through before the fleet-wide numbers catch up.

Neither local approach eliminates network calls entirely if you want them to stay accurate over time — they just move the network cost off the hot path (every request) and onto a background path (periodic sync), which is the whole point: you're trading some accuracy for a lot less latency and a lot less load on the shared store.

There's a second problem hiding inside the "shared counter" fix: even one Redis instance isn't automatically safe under concurrency. If two requests for the same key arrive at nearly the same instant and each does a plain "read count, check if under limit, write count+1" as three separate steps, both can read the same pre-increment value, both conclude they're under limit, and both proceed — a classic race condition called check-then-act. The fix is to make the read-check-write a single atomic operation, which Redis supports via `INCR` (atomic increment, returns the new value in one round trip) combined with `EXPIRE` for windowing, or via a small Lua script executed atomically inside Redis for anything more elaborate than a single counter (e.g. implementing token bucket or sliding-window-log logic server-side). The atomicity is what makes "shared counter" actually shared and not just "counter that many people are racing to update."

```mermaid
flowchart TD
    A[Request arrives at any instance] --> B{Counting strategy?}
    B -->|Shared counter| C[Atomic INCR + EXPIRE<br/>on Redis, every request]
    C --> D[Exact global count<br/>+ network latency each request<br/>+ Redis is now a dependency]
    B -->|Node-local static split| E[Fixed local quota<br/>= global limit / N instances]
    E --> F[Zero network calls<br/>but skewed traffic gets<br/>false rejects or false allows]
    B -->|Node-local + periodic sync| G[Count locally,<br/>reconcile every 1-3s]
    G --> H[Fewer network calls than shared<br/>but a staleness window<br/>lets short bursts through]
```
**Takeaway: there is no free option — you choose exact-and-slower, cheap-and-skewed, or cheap-and-stale.**

The right choice depends on what the limit is *for*. A limit protecting against a targeted abuse spike (someone hammering a login endpoint) needs to be closer to exact and low-latency in its reaction — a shared counter, or a very short sync interval, is worth the cost. A limit that exists mainly to keep a plan-tier quota roughly honest over a billing month can tolerate a much looser, cheaper node-local approximation, because being off by a few percent over a month matters far less than being off by 4x over one abusive minute.

> **Common misconception:** "Just use Redis and the problem is solved." Redis solves the *multiple clipboards* problem, but only if every increment is atomic — a naive get-then-set from your app code recreates the race condition inside Redis itself, just one network hop later. And Redis being shared means it is now a single point of latency (every request pays a round trip) and, if not made highly available, a single point of failure for every rate-limited endpoint in your system.

## The workflow (copy this)

A repeatable way to decide how to distribute a rate limiter's state, once you already know the algorithm (Lesson 3), the key (Lesson 4), and the enforcement layer (Lesson 5):

1. **Ask whether this limit is single-instance to begin with.** If the enforcement point is a single edge/CDN layer or a single gateway instance, you don't have this problem yet — skip to Lesson 6. This lesson only applies once the enforcing layer is horizontally scaled.
2. **Classify what the limit protects.** Abuse/security limits (login attempts, expensive endpoint hammering) want low tolerance for overshoot. Product/UX limits (general API rate limits, soft nudges) can tolerate more slack in exchange for speed.
3. **Pick a default: shared counter.** Start with a Redis-backed atomic counter (`INCR`/`EXPIRE`, or a Lua script for token-bucket/sliding-window logic) unless you have a specific reason not to. It's the correct baseline because it's actually correct.
4. **Identify whether the shared counter's added latency or added dependency is a problem.** Ask: does this endpoint's normal latency budget have room for one more fast network round trip (Redis calls are typically sub-millisecond to a few ms if co-located)? Is a Redis outage acceptable to fail *open* (let traffic through) or must it fail *closed* (block traffic) — and which is worse for this endpoint?
5. **If the shared counter is too costly, degrade to node-local, deliberately.** Choose static split for simplicity and zero network cost if traffic is well-distributed across instances; choose periodic sync if traffic can skew and you need the fleet to self-correct. Name the staleness window or skew tolerance you're accepting out loud, in a comment or a design doc — an implicit tradeoff nobody chose on purpose is how a 4x overshoot becomes a surprise.
6. **Decide the Redis failure behavior explicitly.** "If Redis is unreachable, what happens to every request during that outage?" is a question every shared-counter design must answer before shipping, not discover during an incident.
7. **Instrument it.** Emit the count of rejected requests, the observed skew between instances (if node-local), and Redis call latency/error rate (if shared). You cannot tell these two failure modes apart from the outside without visibility into which one is happening.

## Produce the artifact

Write a one-page **Distributed Counting Decision** for one rate limit in a system you know (real or hypothetical — a login endpoint, a public API tier, a webhook receiver). Answer, in your own words:

1. **The limit:** what key, what threshold, what window (from Lessons 3-4).
2. **The fleet:** roughly how many instances enforce this limit, and how traffic is routed to them (round-robin? sticky? geographic?).
3. **Classification:** is this primarily an abuse-protection limit or a product-quota limit? Justify in one sentence.
4. **Chosen strategy:** shared counter, static split, or periodic sync — and why, given (2) and (3).
5. **The tradeoff you accepted, named explicitly:** e.g. "up to a 3-second staleness window, meaning a burst of up to (limit x instances / 3-second-interval-share) could pass before the fleet self-corrects" or "one Redis round trip added to p99 latency; Redis outage fails open because blocking login for everyone is worse than a temporary limit bypass."
6. **What you'd monitor** to know if the tradeoff is biting you in production.

This is the artifact a staff engineer would actually want to see before approving a rate-limiting design — not the algorithm, which is usually the easy part, but a clear-eyed statement of which inaccuracy you chose and why.

## Pitfalls

- **Treating "we use Redis" as automatically correct.** Non-atomic get-then-increment sequences against Redis reintroduce the exact race condition Redis was supposed to fix. Always use `INCR`, a Lua script, or another atomic primitive — never separate GET and SET calls for the check-and-update.
- **Forgetting Redis is now a dependency with its own failure modes.** A rate limiter that fails *closed* (blocks everything) when its shared store is unreachable can turn a Redis blip into a full outage of the service it was meant to protect. Decide fail-open vs fail-closed per endpoint, deliberately — login/abuse-sensitive endpoints often want fail-closed (safer to briefly annoy users than get hammered); general product traffic often wants fail-open (safer to briefly under-enforce than take the whole API down).
- **Ignoring clock skew in periodic-sync designs.** If instances reconcile counts based on timestamps, meaningful clock drift between servers can make the "periodic" sync inconsistent in ways that are hard to debug. NTP-synced infrastructure is a baseline assumption you should verify, not assume.
- **Static splitting a limit across instances that don't get even traffic.** If your load balancer is sticky by session or geography, a static N-way split will systematically starve some instances and under-use others. Static splitting only works cleanly with genuinely uniform load distribution.
- **Not distinguishing "distributed rate limiting" from "distributed quota tracking."** A rate limit (Lesson 3-ish, per second/minute) and a monthly quota (Lesson 7) are both counters that need to be correct across a fleet, but their staleness tolerance is wildly different — a monthly quota can usually tolerate an eventually-consistent counter that's exact within an hour; a per-second rate limit usually cannot.
- **Adding a shared counter's latency to every request without measuring it.** "Redis is fast" is true in the median and can still be the reason your p99 endpoint latency doubled. Measure the actual added latency in your infrastructure before assuming it's negligible.

## Terms used

- **Race condition** — a bug where the correctness of an operation depends on the relative timing of two or more concurrent operations; here, two requests both reading a stale count before either writes back.
- **Atomic operation** — an operation (like Redis's `INCR`) that completes as a single indivisible step from every other client's point of view, so no other operation can interleave and read a half-updated state.
- **Check-then-act** — the general race-condition pattern of reading a value, deciding based on it, and writing back a new value as separate, non-atomic steps.
- **Fail open / fail closed** — what a system does when a dependency it relies on (like a shared counter store) becomes unavailable: fail open lets traffic through unchecked; fail closed blocks it.
- **Staleness window** — the period during which a node-local view of a distributed value (like a global request count) may not reflect the true current value, because it hasn't synced yet.
- **Sticky routing** — a load-balancing strategy that consistently sends a given client's (or session's) requests to the same backend instance, as opposed to spreading them randomly.
- **Lua script (in Redis)** — a small script that Redis executes atomically server-side, letting you bundle multiple read/write steps (e.g. a full token-bucket check) into one indivisible operation instead of several round trips that could race.

## Going deeper

- Read Redis's own documentation on using it for rate limiting (search "Redis rate limiting patterns") to see the actual `INCR`/`EXPIRE` and Lua-script patterns in concrete syntax — this lesson deliberately stayed algorithm-agnostic and qualitative; the implementation details are worth seeing once.
- Look up the CAP theorem at a conceptual level if it's unfamiliar — the shared-counter-vs-node-local tradeoff in this lesson is a small, concrete instance of the same consistency-vs-availability tension that shows up throughout distributed systems.
- If you use a managed API gateway or CDN (Lesson 5) for enforcement, check its documentation for how *it* solves this problem internally — most mature edge/gateway products already ship a distributed-counting strategy so you don't have to build one, and it's worth knowing which tradeoff they made on your behalf.

## Check yourself

1. Why does a rate limiter that works correctly on one server systematically *under-enforce* once you add more servers behind a load balancer, even with no code changes to the limiting logic itself?
2. What specifically makes a shared Redis counter safe from race conditions, and what mistake would silently remove that safety?
3. Name one situation where a static per-instance quota split would badly misbehave, and explain why.
4. You're deciding between a shared counter and node-local periodic sync for two different limits: (a) failed login attempts per account, (b) monthly API call quota per customer. Which approach fits each better, and why?
5. What does it mean for a rate limiter to "fail open" versus "fail closed," and why might you choose differently for different endpoints?

<details><summary>Answers</summary>

1. Because each server keeps its own independent count in local memory; the true global count is the *sum* across instances, but no single instance can see that sum, so each one only rejects requests once *its own slice* hits the limit — letting the aggregate traffic exceed the intended global limit by roughly a factor of the instance count.
2. Atomicity — `INCR` (or a Lua script) performs the read-and-update as one indivisible step, so no other request can read a stale pre-update value in between. The mistake that removes this safety is doing a separate GET followed by a separate SET/increment in application code, which reopens a window for two concurrent requests to both read the same starting value.
3. Sticky or geographically-skewed routing: if one instance receives disproportionately more traffic for a given key than its even 1/N share assumes, it will reject legitimate requests while other instances sit well under their local quota — even though the true global count is fine.
4. (a) Failed login attempts are an abuse-protection limit where overshoot is costly (brute-force risk) and low latency tolerance for staleness — a shared counter fits better. (b) Monthly API quota can tolerate an eventually-consistent view since being briefly off by a small percentage over a month is low-stakes — node-local periodic sync (or even a coarser reconciliation) is an acceptable, cheaper fit.
5. Fail open means letting requests through unchecked if the shared rate-limiting store becomes unreachable — safer when the limiter's own outage would otherwise take down an entire product. Fail closed means blocking requests instead — safer when the limit is protecting against something actively dangerous (like brute-force login) and briefly over-blocking is preferable to briefly under-protecting. The choice should be made per endpoint based on which failure mode is worse for that specific traffic.

</details>

## TL;DR

- A rate limiter's counter is only correct if there's exactly one copy of it; horizontal scaling without changing the counting strategy creates one independent copy per instance, and the true global count becomes their unseen sum.
- The classic symptom: a client capped at X req/min gets roughly X times the instance count through, because each instance independently and honestly enforces its own local view.
- **Shared counter** (typically Redis, using atomic `INCR`/`EXPIRE` or a Lua script): exact, but adds a network round trip to every request and makes the shared store a new dependency and possible bottleneck.
- **Node-local approximation**: fast, no per-request network cost, but either rigid (static per-instance split, breaks under skewed routing) or stale (periodic sync, lets short bursts through during the sync interval).
- A naive get-then-set against Redis reintroduces the same race condition it was meant to fix — atomicity is what actually makes a shared counter safe.
- Decide fail-open vs fail-closed for the shared store's outage case explicitly, per endpoint — don't let it be an accident.
- Match the strategy to what the limit protects: abuse/security limits want exactness and speed to react; product/quota limits can tolerate cheaper approximation.
- Always name the specific tradeoff (added latency vs staleness window vs skew risk) out loud rather than letting it be discovered during an incident.
