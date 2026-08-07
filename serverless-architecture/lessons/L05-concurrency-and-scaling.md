# Concurrency, Scaling, and Throttling
> Serverless scales by cloning one execution environment per concurrent request — and the levers that control that cloning are concurrency limits, throttling, and the reserved-vs-provisioned split.

**Tier:** 5/10 - Concurrency | **Lesson handle:** `concurrency-and-scaling`

## Intuition

Go back to Lesson 3's picture: the platform creates an execution environment, runs your init code once, then reuses that same environment for the *next* invocation — as long as invocations arrive one at a time, back to back.

But invocations rarely arrive one at a time. Ten requests can land in the same 50ms window. The platform's answer is not to queue them behind the one warm environment — it's to stamp out more environments. Ten concurrent requests get (up to) ten environments, each running your code in total isolation from the others, each paying its own cold start if it's newly created.

This is the whole trick of serverless elasticity: instead of you sizing a fleet of servers for peak load, the platform clones your function on demand, one environment per in-flight request. The word for "how many of these clones exist at this exact instant" is **concurrency**. It's not requests-per-second — it's requests-in-flight-right-now. A function invoked once per second where each call takes 100ms has a concurrency of roughly 1 (0.1 environments busy on average, rounding to whole clones as they come and go). The same rate with each call taking 10 seconds has a concurrency of roughly 10, because ten calls overlap in time at any given moment.

Concurrency is what actually costs the platform resources and what actually has limits placed on it. Understanding it is the difference between a serverless app that shrugs off a traffic spike and one that returns a wall of errors at the worst possible moment.

## What's actually happening

**One environment, one request, at a time.** Within a single execution environment, invocations are strictly serial — the platform will not run two invocations concurrently in the same environment (this is *why* statelessness matters so much from Lesson 4: an environment's memory is never shared between simultaneous callers, because there are no simultaneous callers in one environment). When request B arrives while request A is still executing, the platform doesn't wait — it creates environment #2 for B. If C arrives a moment later, environment #3. This is horizontal scaling happening automatically, per-request, with no scaling group, no target-tracking policy, no min/max instance count for you to tune — the mechanism AWS Lambda's documentation describes as scaling concurrency, not scaling "instances" in the EC2 sense.

**Concurrency limits exist because the blast radius is real.** If nothing capped this, a traffic spike (or a bug causing a retry storm, or a runaway recursive trigger) could spin up thousands of environments in seconds, each one potentially hammering a downstream dependency — a database, a third-party API with its own rate limit, another internal service. Lesson 6 covers the database side of this in depth; here the point is that unbounded concurrency is a foot-gun aimed at everything your function talks to, not just your own bill. So platforms impose an **account-level (or region-level) concurrency ceiling** — a cap on how many environments across *all* your functions can run at once — and it exists as a safety rail as much as a resource constraint.

**Throttling is what happens at the ceiling.** When a new invocation would push concurrency past the limit, the platform doesn't queue it indefinitely and doesn't silently drop it — it rejects it immediately with a throttling error. What happens next depends entirely on the invocation model from Lesson 2:
- **Synchronous, push-based** (HTTP request via API Gateway, for example): the throttling error propagates back to the caller right now. If that caller is a human hitting your API, they see a failure in real time. There is no free retry — whoever built the client needs to handle it (typically with backoff).
- **Asynchronous, push-based** (queue message, event notification): the platform's asynchronous invocation layer retries the throttled event for you, with backoff, for a bounded window before giving up.
- **Poll-based, stream/queue** (Kinesis-shaped stream, SQS-shaped queue): the poller backs off and retries fetching/dispatching later; the message isn't lost, it's just delayed, because it's still sitting in the source.

This is why the invocation model you picked in Lesson 2 quietly determines your throttling *experience*, not just your retry semantics — sync push throttling is a customer-visible failure, async throttling is (usually) invisible to the customer and just adds latency.

**Reserved concurrency: a ceiling *and* a floor, per function.** Reserved concurrency lets you carve out a slice of your account-level limit and dedicate it to one specific function — two effects at once:
1. It guarantees that function can scale up to that number of concurrent environments even if every other function in the account is also under load competing for the shared pool.
2. It caps that function at that number — it can never exceed its reservation, so it can't monopolize the account-wide limit or overwhelm a fragile downstream dependency, no matter how much traffic hits it.

Setting a function's reserved concurrency to a low number is a deliberate throttle: useful when the function talks to something with hard limits (a legacy database, a third-party API) that would fall over if hit by more than N concurrent callers. Setting it to zero is a kill switch — the function accepts no invocations at all, useful for taking a broken function offline instantly.

**Provisioned concurrency: pre-warmed environments, paid for whether used or not.** This is the direct mitigation for Lesson 3's cold-start problem, and it works by inverting the on-demand model for a slice of capacity. Instead of waiting for a request to arrive and then creating + initializing an environment, you tell the platform "keep N environments created and initialized, ready, at all times." Those N environments sit warm; a request that lands within that provisioned pool skips the init phase entirely and goes straight to the handler. You pay for those N environments existing, continuously, whether or not they're actively serving a request — that's the tradeoff: it converts a latency problem into a cost problem, in exchange for predictable, cold-start-free latency for whatever slice of traffic that N covers. Traffic above the provisioned pool still triggers plain on-demand scaling (with cold starts) on top of it. Lesson 9 goes deeper on the cold-start tuning dial; the point to plant here is that provisioned concurrency is a *concurrency* lever first — it's a standing reservation of ready-to-go clones, not a separate feature bolted onto scaling.

**None of this is instantaneous.** There's typically a burst allowance for how fast concurrency can ramp from zero, followed by a steadier scaling rate once past the initial burst — this is a deliberate throttle on how fast the platform will multiply your function even within your concurrency limit, protecting both the platform's own capacity and (again) whatever your function calls downstream. A traffic spike that outpaces the burst rate will see throttling even if your account-level limit hasn't technically been reached yet.

```mermaid
flowchart TD
    A[New invocation arrives] --> B{Warm idle environment<br/>available?}
    B -->|Yes| C[Reuse environment<br/>no cold start]
    B -->|No| D{Under concurrency limit<br/>account + reserved?}
    D -->|Yes, within burst rate| E[Create new environment<br/>cold start, then run]
    D -->|No — limit reached<br/>or burst exceeded| F[Throttling error]
    F --> G{Invocation model}
    G -->|Sync push, e.g. HTTP| H[Error returned to caller now]
    G -->|Async push, e.g. event| I[Platform retries with backoff]
    G -->|Poll-based, e.g. queue/stream| J[Poller backs off, message stays put]
```
**One clone per concurrent request, until a limit says no — then what happens next depends entirely on how the function was invoked.**

> **Common misconception:** "Reserved concurrency reserves *extra* capacity for my function on top of the account limit." It doesn't — it carves a guaranteed slice *out of* the account-wide pool. Reserving 50 for one function reduces the pool available to every other function in the account by 50, even while that function is idle and using none of it.

## The workflow (copy this)

1. **Estimate expected concurrency, not requests-per-second.** Concurrency ≈ (average requests per second) × (average duration in seconds). A function handling 20 req/s at 300ms average duration runs at roughly 6 concurrent environments on average — but plan for peak, not average, since spikes are exactly when this matters.
2. **Check your account-level concurrency limit** against that estimate, with headroom for every other function sharing the account/region pool. If a launch or marketing push could plausibly multiply traffic, request a limit increase ahead of time — this is not instant.
3. **Decide which functions need reserved concurrency**, and set it for two different reasons:
   - *Protection*: a function calling a fragile downstream (an RDBMS without a connection pooler, a rate-limited third-party API) gets a low ceiling so it physically cannot exceed what that downstream can absorb.
   - *Guarantee*: a critical-path function (checkout, auth) gets a floor so a burst of traffic to some noisy, unrelated function elsewhere in the account can't starve it of concurrency.
4. **Decide which functions need provisioned concurrency.** Reserve it for the genuinely latency-sensitive, user-facing paths where a cold start is a real UX problem — not blanket-applied everywhere, since it's paid for continuously. Size N to your steady-state concurrency, and let on-demand scaling absorb spikes above that.
5. **Design for throttling as a known outcome, not a bug.** For synchronous/push-triggered functions, make sure the caller retries with backoff (or the user sees a sane "try again" state) rather than a raw 5xx. For async/poll-triggered functions, confirm the retry/backoff window and dead-letter destination is long/wired enough that a temporary throttle doesn't silently drop work.
6. **Load-test the actual concurrency ramp**, not just steady throughput — send a burst that exceeds your expected burst allowance and confirm your reserved/provisioned settings and downstream dependencies survive it.

## Produce the artifact

Sketch a one-page **concurrency budget** for a hypothetical multi-function app (3-5 functions). For each function, note:
- Expected peak req/s and average duration → estimated peak concurrency
- Reserved concurrency setting (a number, or "none" / shared pool) and *why* (protection vs. guarantee vs. don't-care)
- Provisioned concurrency setting (a number, or "none") and why
- What happens on throttle for that function's invocation model (sync error to caller / async retry / poll backoff) and whether that's acceptable as-is

Then sum the reserved allocations and confirm they fit comfortably under your assumed account-level limit with headroom left in the shared pool for everything else. This exercise is the actual job of a serverless architect at this rung — turning "it auto-scales" into specific numbers you'd defend in a design review.

## Pitfalls

- **Treating "serverless auto-scales" as "serverless scales infinitely."** It scales up to your concurrency limit, at a bounded ramp rate — both are real ceilings you can hit, especially in a spike, and both produce throttling, not graceful degradation, unless you've designed for it.
- **Setting reserved concurrency high "to be safe" everywhere.** Reserved concurrency is zero-sum against the shared account pool. Over-reserving on non-critical functions quietly starves the ones that actually need headroom.
- **Forgetting reserved concurrency at zero is a valid, sometimes-used state.** A function with a very low or zero reservation isn't "misconfigured" — it might be an intentional kill switch or an intentional hard cap protecting a fragile downstream. Don't "fix" it without checking why it's there.
- **Using provisioned concurrency as a blanket cold-start fix.** It's paid for continuously whether invoked or not, so applying it everywhere converts your idle-time discount (Lesson 8's "pay nothing when idle") into a standing bill. Reserve it for genuinely latency-sensitive, high-traffic paths.
- **Assuming concurrency and requests-per-second are the same number.** They diverge hard as soon as duration isn't tiny. A slow function at modest request rates can still burn through a large chunk of your concurrency limit — long duration is itself a scaling cost, independent of traffic volume.
- **Ignoring the downstream side of a concurrency spike.** Uncapped concurrency on a function that calls a rate-limited API or a connection-limited database doesn't fail gracefully at your function — it fails ugly at that dependency, for every caller of that dependency, not just yours. This is exactly the problem Lesson 6 unpacks for relational databases specifically.
- **Assuming throttled invocations are always retried for you.** Only true for async and poll-based triggers within their retry window. A synchronous, push-triggered call that's throttled fails right now, in front of the caller — if nothing on the client side retries it, that request is simply gone.

## Terms used

- **Concurrency** — the number of execution environments simultaneously running your function's code at a given instant; distinct from requests-per-second.
- **Throttling** — the platform's rejection of a new invocation because a concurrency limit (account-level or reserved) or scaling burst rate would otherwise be exceeded.
- **Account/region-level concurrency limit** — the shared ceiling on total concurrent environments across all functions in an account (or region), acting as a resource and safety cap.
- **Reserved concurrency** — a per-function allocation carved out of the account-wide pool that acts as both a guaranteed floor and a hard ceiling for that one function.
- **Provisioned concurrency** — a set number of pre-initialized, always-warm environments kept ready for a function, paid for continuously, eliminating cold starts for invocations that land within that pool.
- **Burst/scaling rate** — the platform-imposed limit on how fast concurrency can ramp up from zero, independent of the total concurrency ceiling.
- **Dead-letter destination** — where an async or poll-based invocation's event is sent after retries (including throttle-triggered retries) are exhausted, so it isn't silently lost.

## Going deeper

- Read AWS Lambda's documentation on concurrency and scaling behavior (account concurrency limits, burst concurrency, and how scaling interacts with regions) for the authoritative, currently-accurate numbers — those change over time and are deliberately not restated here as fixed figures.
- Read AWS Lambda's documentation on configuring reserved and provisioned concurrency, including how the two interact when both are set on the same function.
- Compare this model against how a traditional autoscaling group or Kubernetes Horizontal Pod Autoscaler scales — both react to load, but on a coarser grain (adding whole instances/pods on a polling interval) versus serverless's per-invocation environment cloning. Understanding that contrast sharpens what "serverless" actually buys you versus containers, which Lesson 10 makes the explicit decision framework for.

## Check yourself

1. A function is invoked 50 times per second, and each invocation takes 2 seconds to complete. Roughly what's its concurrency, and why is that different from 50?
2. Why does reserving 100 units of concurrency for Function A reduce what's available to every other function in the same account, even while Function A is idle?
3. A throttled invocation happens on a function triggered synchronously via an HTTP API versus one triggered by a queue. Why does the outcome differ?
4. Why would you deliberately set a function's reserved concurrency low, even though it means that function might throttle under heavy load?
5. What specific problem does provisioned concurrency solve, and what does it cost you in exchange?

<details>
<summary>Answers</summary>

1. Roughly 100 (50 req/s × 2s average duration). It's higher than the request rate because each request occupies an environment for 2 full seconds, so at any instant many requests are overlapping in flight — concurrency measures simultaneous in-flight requests, not arrival rate.
2. Reserved concurrency is carved directly out of the shared account-wide pool, not added on top of it. A 100-unit reservation for Function A is 100 units permanently unavailable to any other function, whether or not Function A is currently using them.
3. Synchronous/push (HTTP) throttling returns the error to the caller immediately — there's no platform-managed retry, so whoever built the client must handle it. Queue-triggered (poll-based) throttling just causes the poller to back off and retry later; the message stays safely in the queue and the caller never sees an error.
4. To protect a fragile downstream dependency (a database, a rate-limited third-party API) that would fail or degrade if hit by more concurrent callers than the low reservation allows — the throttle is an intentional safety valve, trading some request failures for protecting everything the function talks to.
5. It solves cold starts: environments are pre-created and pre-initialized so requests landing in that pool skip init entirely. The cost is that you pay for those environments continuously, whether or not they're actively serving a request — you're trading the idle-time discount for predictable low latency.

</details>

## TL;DR

Serverless scales by cloning one execution environment per concurrent request, not by growing a shared server. Concurrency (requests in flight right now, not requests per second) is capped by an account-wide limit and a burst ramp rate; exceeding either triggers throttling, whose visible effect depends on the invocation model — an immediate error for synchronous/push triggers, a backed-off retry for async and poll-based ones. Reserved concurrency carves a guaranteed-but-capped slice out of the shared pool for one function, used either to protect a fragile downstream or to guarantee headroom for a critical path. Provisioned concurrency pre-warms a fixed number of environments to eliminate cold starts for the traffic that fits inside it, at the cost of paying for that capacity continuously. Design concurrency limits deliberately — as protection for what your function calls, not just a knob for your own throughput.
