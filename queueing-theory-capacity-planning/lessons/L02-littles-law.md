# Little's Law
> Count the people in the coffee shop: L = λW — that one equation is most of what you need to reason about concurrency anywhere in a system.

**Tier:** 2/10 - Little's Law | **Lesson handle:** `littles-law`

## Intuition

Walk into a coffee shop at a random moment and count the people inside — behind the counter, in line, sitting at tables. That number is the shop's **concurrency**, its L. Now ask two more questions: how many new customers walk in per minute (λ, the arrival rate), and how long does the average customer stay from door to door (W, the residence time)?

Little's Law says these three numbers are locked together by simple algebra:

**L = λ × W**

Number of people inside = arrival rate × average time each person stays.

That's it. No calculus, no distribution assumptions, no knowledge of how the espresso machine works, how many baristas are on shift, or whether the line is fair. It holds for a coffee shop, a web server's connection pool, a hospital waiting room, or a distributed queue of Kafka messages. It is one of the few genuinely free lunches in systems reasoning: three numbers, pick any two, solve for the third.

The reason it feels almost too simple is that it's an accounting identity, not a model of mechanism. It doesn't care *why* people stay 4 minutes instead of 2 — that's determined by staffing, espresso machine speed, queueing discipline, all the "physics" of the system. Little's Law just tells you that whatever those mechanics produce, the three headline numbers must reconcile. That makes it a fantastic sanity check: if you know two of the three numbers, you get the third for free, and if a fourth measurement disagrees with what Little's Law predicts, something in your measurement is wrong (or your system isn't in the steady state the law assumes — more on that below).

## What's actually happening

Formally, for any system in **steady state**:

**L = λ × W**

- **L** — average number of items "in the system" (in service, in queue, in flight — anywhere between arrival and departure). This is your concurrency number.
- **λ** (lambda) — average arrival rate, in items per unit time (e.g., requests/second).
- **W** — average time an item spends in the system, from arrival to departure (residence time, sojourn time, latency — same idea, several names).

Units must match: if λ is requests/second, W must be in seconds, and L comes out as a dimensionless count (a count of requests, but the units cancel to "count"). This is rung 1's units discipline again — if your L doesn't come out as a plain count, you mismatched a unit somewhere.

**Steady state** means arrivals and departures are balanced on average over the window you're measuring — you're not mid-startup, mid-shutdown, or mid-spike. Little's Law doesn't require Poisson arrivals, doesn't require exponential service times, doesn't require FIFO ordering, doesn't require a single queue or a single server. It works for *any* arrival process and *any* service discipline, as long as the system is stable over your observation window (things coming in roughly balance things going out). That generality is what makes it so widely applicable — and also why it's easy to reach for it in a situation where steady state doesn't hold (see Pitfalls).

**"The system" is whatever boundary you draw.** This is the part people miss. L, λ, and W all have to refer to the *same* boundary. You can draw that boundary around:

- A single server: L = number of requests currently being handled by that server.
- A queue in front of a pool: L = number of requests waiting (not yet in service).
- A pool plus its queue together: L = number waiting + number in service.
- An entire request's journey through five microservices: L = number of in-flight requests across the whole call graph, W = end-to-end latency.

Same law, different boundary, different numbers. If you mix boundaries — say, W measured end-to-end but L counted only inside one service — the equation will lie to you, not because the law is wrong but because you broke its input contract.

```mermaid
flowchart LR
    A["λ arrivals/sec"] --> B["System boundary\n(L = avg items inside)"]
    B --> C["departures/sec\n(≈ λ at steady state)"]
    B -. "W = avg time inside" .-> B
```
**Little's Law only holds once you've drawn a consistent boundary — the same box has to enclose the L you counted, the λ you measured, and the W you timed.**

### Applying it: three directions

Because it's one equation in three unknowns, you use it in three directions depending on what you can measure and what you want to know:

1. **Know λ and W, want L.** "We serve 200 req/s, and each request takes 150ms end-to-end. How many requests are in flight at any moment?" L = 200 × 0.15 = 30. That 30 is your concurrency requirement — it tells you how many worker threads, connections, or goroutines you need alive simultaneously just to keep up, before any queueing.

2. **Know L and λ, want W.** "Our connection pool holds 50 connections, and we're pushing 100 requests/second through it. What's the average time a request spends in the pool (queueing + execution)?" W = L / λ = 50 / 100 = 0.5s. If your SLA is 100ms, you already know from this arithmetic alone — before running a single load test — that something is wrong: either the pool is undersized, or requests are slower than expected, or λ is higher than the pool was sized for.

3. **Know L and W, want λ.** Less common but real: "We can tolerate at most 40 concurrent database transactions (L, a hard connection limit) and each transaction takes 20ms (W). What's the max throughput we can sustain?" λ = L / W = 40 / 0.02 = 2000 transactions/second. This is a capacity ceiling derived from a constraint, not a measurement — exactly the kind of number you want walking into a design review.

## The workflow (copy this)

1. **Draw the boundary.** State in one sentence what "in the system" means for this calculation (one server? a pool? end-to-end?). Write it down before touching numbers — this is the step people skip and then get bitten by.
2. **Identify which two of {L, λ, W} you can measure or are given.** Real systems usually give you λ (from metrics/dashboards) and W (from latency metrics) more readily than L (concurrency is often not directly instrumented).
3. **Convert units so λ and W share a time base.** λ in req/s needs W in seconds, not milliseconds. This is the single most common arithmetic slip — always write the unit next to the number.
4. **Solve for the third value.** L = λW, or W = L/λ, or λ = L/W.
5. **Sanity-check against a real constraint.** Does the resulting L exceed your pool size? Does the resulting W blow your SLA? Little's Law doesn't tell you *why* a number is bad, but it hands you the number to check against a limit you already know.
6. **State your steady-state assumption out loud.** "This assumes arrival rate has been roughly stable for the last several minutes" — if that's not true (a spike just started), flag that the estimate is provisional.

## Produce the artifact

Do this calculation, by hand, right now — this is the "do the arithmetic" exercise for this lesson.

**Scenario:** Your checkout service handles 80 requests/second on average. You pull a distributed trace and see the average end-to-end latency (from load balancer receipt to response sent) is 340ms.

1. Draw the boundary: "the system" = the checkout service as seen from the load balancer, request received to response sent.
2. λ = 80 req/s. W = 340ms = 0.34s.
3. L = λW = 80 × 0.34 = **27.2**.

That means, on average, **27 requests are in flight inside checkout at any given instant.** Now use that number:

4. If checkout runs on 4 instances behind the load balancer, that's ~6.8 concurrent requests per instance on average — check that against your per-instance thread pool or worker count. If the pool per instance is sized at 8, you're running close to full without headroom for spikes (a preview of rung 3).
5. If checkout calls a downstream payment API with a connection pool capped at 20 connections total, and *every* checkout request makes exactly one payment call that takes 200ms of that 340ms, redo the calculation for the payment-call sub-boundary: L_payment = 80 × 0.20 = 16. Sixteen of your twenty payment connections are occupied on average — plausible, but a burst that pushes λ up 25% (to 100 req/s) pushes L_payment to 20, exactly your cap, with zero headroom.

Write out your own version: pick a real or plausible service you know (λ and W you can estimate), state the boundary, compute L, and check it against one real constraint (a pool size, a thread count, a connection limit). That's the artifact — a boundary, three numbers, and one constraint check.

## Pitfalls

- **Mixing boundaries.** Measuring W end-to-end (across five services) but counting L for just one of those services. The equation will produce a number, but it won't mean anything real, because λ, L, and W no longer describe the same box.
- **Averages hide the shape.** Little's Law works on averages — it tells you the *mean* concurrency, not the peak, not the p99. A system that averages L = 30 might spike to L = 90 during a burst and fall over, and Little's Law alone won't warn you. (Tails are rung 4's job.)
- **Steady-state violations.** During a traffic ramp, a deploy, a cache-cold-start, or any transient, arrivals and departures are temporarily out of balance, and L = λW can be badly wrong for that window. The law is exactly true in the limit of a long enough steady-state observation; over a short or transient window it's an approximation at best.
- **Confusing "in service" with "in the system."** If your system boundary includes a queue, L must include queued-but-not-yet-served items, not just items currently being actively processed. Forgetting the queue undercounts L (and, if you then compare it to a pool size, gives false comfort).
- **Using it to explain latency's *shape*.** Little's Law relates *averages*. It says nothing about why W is what it is — whether the system is nowhere near saturation or one request away from falling over. Don't reach for L = λW to explain a hockey-stick; reach for it to get an average concurrency number, then hand the "is this dangerous" question to utilization (rung 3).

> **Common misconception:** "If I know throughput and latency, Little's Law tells me how healthy my system is." It doesn't — it tells you an average concurrency number, full stop. Health is a question about variance, headroom, and how close you are to a cliff (rungs 3 and 4). Little's Law is the accounting, not the diagnosis.

## Terms used

- **L** — average number of items in the system (concurrency).
- **λ (lambda)** — average arrival rate, items per unit time.
- **W** — average time an item spends in the system (residence/sojourn time).
- **Steady state** — a window where arrivals and departures balance on average; not mid-spike, mid-startup, or mid-shutdown.
- **System boundary** — the explicit scope (one server, a pool, an end-to-end path) that L, λ, and W must all share.

## Going deeper

Little's Law is named for John D. C. Little, who published the general proof in 1961; it predates and underlies the more specific M/M/1 queueing formulas you'll meet in rung 3 (M/M/1's wait-time formula is itself a special case built partly on this identity). The reason it shows up constantly in capacity planning and design review is exactly its generality — it makes no assumption about arrival distribution or service discipline, so you can apply it to a raw guess on a whiteboard with the same confidence as to a fully instrumented production system. Where rung 3 will ask "how does W behave as λ approaches a service's max rate," this rung only asks "given any two of these three numbers, what's the third" — keep that scope in mind so you don't reach for Little's Law to answer questions it isn't built to answer.

## Check yourself

1. A batch job processes items with an average arrival rate of 12 items/minute, and each item takes 5 seconds to process end-to-end. What's the average number of items in flight?
2. Your API gateway reports 500 requests/second average throughput. You know your connection pool typically holds 25 connections occupied. What's the average time a request spends behind that gateway?
3. Why can't you use Little's Law alone to tell whether a system is close to falling over?
4. You measure L = 40 for "requests inside the payment service" but W using latency logged from the client, which includes network round-trip time to and from the payment service. What's wrong with plugging these into L = λW?
5. A system has been getting slower over the last 90 seconds because a deploy just started and instances are warming up. Is this a good window to apply Little's Law and trust the result? Why or why not?

<details>
<summary>Answers</summary>

1. Convert to matching units: λ = 12/min = 0.2/sec, W = 5 sec. L = λW = 0.2 × 5 = 1 item in flight on average. (Or keep everything in minutes: W = 5s = 1/12 min, L = 12 × 1/12 = 1 — same answer.)
2. W = L/λ = 25 / 500 = 0.05s = 50ms.
3. Little's Law only gives you the mean concurrency; it says nothing about variance, tail behavior, or how close λ is to the system's maximum service rate. A system can average a comfortable L while spiking dangerously close to its limit — that shape question belongs to utilization (rung 3) and tail latency (rung 4), not this law.
4. The boundary is inconsistent: L was counted for "inside the payment service" but W was measured for a larger boundary ("client to payment service and back," including network time not spent inside the service). L and W need to describe the same box; mixing them produces a number that doesn't correspond to any real system.
5. No — Little's Law assumes steady state, where arrivals and departures are roughly balanced over the observation window. During a warm-up/deploy transient, the system isn't in steady state, so L = λW is an approximation at best and may be substantially wrong until the transient settles.

</details>

## TL;DR

Little's Law — L = λW — says average concurrency equals arrival rate times average time in system, for any system in steady state, regardless of arrival distribution or service discipline. It's an accounting identity: given any two of {L, λ, W}, solve for the third, always matching units and always naming the exact boundary the three numbers share. It's a sanity-check and sizing tool, not a diagnosis — it tells you an average concurrency number, not whether the system is healthy, spiky, or near a cliff. That's the next rung's job.
