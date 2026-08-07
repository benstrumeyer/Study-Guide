# The Pay-Per-Invoke Cost Model
> You pay per request and per millisecond of memory-scaled compute, and nothing when idle — so serverless wins on spiky traffic, and tuning memory can lower the bill instead of raising it.

**Tier:** 8/10 - Pay Per Invoke | **Lesson handle:** `cost-model-pay-per-invoke`

## Intuition

Think about how you pay for a taxi versus a leased car. A leased car costs the same whether it sits in the garage all month or drives to the coast and back every day — you're paying for *availability*. A taxi costs nothing when you're not riding in one, and scales exactly with how much you actually use it.

A server you provision — an EC2 instance, a container that's always running — is the leased car. It costs money at 3am when no one is hitting your API. A FaaS function is the taxi: AWS Lambda (and its peers) bill you only for the meter running — the time your function is actually executing, multiplied by how much memory you gave it, plus a small fee per invocation. Idle time between invocations costs nothing, because there is no dedicated machine sitting there waiting for you. That's the entire economic idea behind "serverless," and it flows directly from the execution model you learned in Lesson 3 (environments created, initialized, then reused or discarded) and the concurrency model in Lesson 5 (one environment per concurrent request).

## What's actually happening

Two things are being metered, and it's worth separating them clearly because they behave differently:

**1. Per-request charge.** Every time your function is invoked — whether it runs for 3ms or 3 minutes — there's a small, flat charge just for the invocation happening. This is the "you rang" fee. It doesn't scale with duration or memory.

**2. Per-duration, memory-scaled compute charge.** This is the bulk of what most workloads pay for. You are billed for the wall-clock time your handler runs (rounded to some billing granularity), multiplied by the amount of memory you configured for the function. Crucially, on AWS Lambda **CPU and network bandwidth scale with the memory setting** — you don't pick a CPU size directly, you pick a memory size, and Lambda gives you proportionally more CPU as you dial memory up. This is qualitatively documented behavior in AWS Lambda docs; the exact rate cards move over time, so treat any dollar figure you see as a snapshot, not a constant.

Put those together and you get a formula shape (not real numbers):

```
cost ≈ (invocations × per-request rate)
      + (invocations × avg_duration × memory_size × per-GB-second rate)
```

Two nonobvious consequences fall directly out of that formula:

- **Idle costs zero.** If nothing invokes your function, both terms are zero. There's no reserved capacity sitting there burning money at 3am — unless you've opted into *provisioned concurrency* (Lesson 5), which trades some of that idle-is-free property for warm, always-ready environments and is billed more like a server for the concurrency you reserved.
- **More memory can mean a *lower* bill, not a higher one.** This is the counterintuitive part people miss. Because CPU scales with memory, giving a CPU-bound function more memory often makes it run proportionally faster — sometimes faster than proportionally, since some constant-time overhead (initialization, I/O waits) doesn't shrink with more CPU. If duration drops by more than memory rises, the `duration × memory` product goes *down*. This is why tuning Lambda memory is a genuine performance-cost lever, not just a "give it more headroom" dial — AWS Lambda docs explicitly recommend load-testing across memory sizes (their Lambda Power Tuning tooling exists for exactly this) rather than guessing.

### Why this shape favors spiky traffic

Picture two workloads on a graph of requests-per-hour over a day:

```mermaid
graph TD
    A["Spiky workload:<br/>quiet most of the day,<br/>bursts at lunch & evening"] -->|serverless: pay only<br/>during bursts| B["Low bill"]
    A -->|server: sized for peak,<br/>idle 20 hrs/day| C["High bill —<br/>paying for capacity you don't use"]
    D["Steady, high-volume workload:<br/>constant near-peak traffic 24/7"] -->|serverless: paying<br/>per-ms, no idle discount to earn| E["Bill can exceed<br/>a right-sized server"]
    D -->|server: fully utilized,<br/>fixed monthly cost| F["Lower bill —<br/>capacity matches demand"]
```
**Serverless wins when idle time is real money saved; it loses when there's no idle time to save.**

The crossover point is a function of utilization. A server (or container fleet) has a fixed cost whether it's at 5% or 95% utilization. Serverless has a cost that's roughly proportional to *actual work done*. So:

- **Spiky, bursty, or low-volume traffic** (a Tuesday-3am webhook, a monthly batch job, a launch-day traffic spike, a hobby API): serverless is usually cheaper, because you'd otherwise be paying for a server that's idle 90%+ of the time.
- **Steady, high-volume, always-on traffic** (a core API serving constant load 24/7 near its capacity ceiling): a right-sized server or container fleet can be cheaper, because you're not paying Lambda's per-invocation and per-ms overhead on every single request when a fixed-cost box would run the same aggregate work for less.

This is a genuine engineering tradeoff, not a "serverless is always cheaper" marketing claim — it's the core question in Lesson 10 (serverless vs. containers), and cost is one of the inputs to that decision, not the whole decision.

## The workflow (copy this)

When you're evaluating or optimizing serverless cost, work through this order:

1. **Characterize the traffic shape first.** Pull real request-volume-over-time data (or a defensible estimate for a new service). Is it bursty/idle-heavy, or steady/high-utilization? This single fact drives most of the conclusion before you look at a single price.
2. **Estimate invocation count and average duration.** You need requests/month and average handler duration (post-cold-start, since cold starts are rare relative to warm invocations at any real volume).
3. **Model cost at a few memory sizes, not one.** Because duration and memory trade off against each other, compute the estimated bill at your current memory setting, then at one step up and one step down. Don't assume the smallest memory setting is the cheapest — profile it.
4. **Compare against a server/container baseline sized for the same peak.** What would a right-sized instance or container fleet cost to handle the same peak load, running continuously? Compare that fixed cost to the serverless variable cost across your traffic shape.
5. **Factor in the invocation-count fee separately from compute time** for very-high-frequency, very-short functions (e.g., a function invoked millions of times doing almost no work) — at extreme invocation volume with trivial duration, the per-request fee can dominate the bill even though compute time is negligible.
6. **Re-check after any traffic-shape change.** A service that launches spiky and later becomes steady, high-volume, always-on traffic should get its cost model re-evaluated — the crossover point may have been passed.

## Produce the artifact

Sketch a one-page cost comparison for a hypothetical function before you build anything:

```
Function: image-thumbnail-generator
Traffic shape: bursty (user uploads, mostly 9am–9pm, near-zero overnight)
Estimated invocations/month: 500,000
Avg duration @ 512MB: 800ms
Avg duration @ 1024MB: 450ms   (more CPU from more memory → faster)
Avg duration @ 1792MB: 400ms   (diminishing returns — I/O-bound tail remains)

Serverless estimate:
  compute units = invocations × duration × memory  (relative, not $)
  @512MB:  500,000 × 0.8s × 0.5GB = 200,000 GB-s
  @1024MB: 500,000 × 0.45s × 1GB = 225,000 GB-s
  @1792MB: 500,000 × 0.4s × 1.75GB = 350,000 GB-s
  → 512MB is the cheapest compute setting here, despite being "smaller."
  Plus: 500,000 × per-request fee (flat regardless of memory choice).

Baseline: one always-on small instance sized for peak throughput
  → fixed monthly cost regardless of the 9am–9pm skew; pays for the
    overnight idle hours this workload doesn't use.

Decision: bursty shape + 512MB compute-optimal point favors serverless
  here. Re-run this table if traffic becomes steady/24-7.
```

That's the artifact: a small table showing compute-unit cost at 2-3 memory sizes plus a baseline comparison, tied to the actual traffic shape. It's cheap to build and it's what keeps "more memory = more expensive" from becoming an unexamined assumption on your team.

## Pitfalls

- **Assuming "serverless is always cheaper."** It's cheaper for the traffic shapes described above, and it can be more expensive for steady, high-utilization workloads. State the traffic shape before making the claim.
- **Assuming more memory always costs more.** Because CPU scales with memory, a CPU-bound function can get *cheaper* with more memory if duration drops enough to shrink the `duration × memory` product. Load-test across memory settings; don't guess.
- **Ignoring the per-invocation fee at extreme scale.** For functions called millions of times doing near-instant work, the flat per-request charge can dominate over the compute-time charge. Very-high-frequency, low-work functions are exactly where that fee matters most.
- **Forgetting idle-eating patterns.** Provisioned concurrency (Lesson 5), keeping functions artificially "warm" with scheduled pings, or over-provisioning memory "just in case" all reintroduce a fixed cost that erodes the pay-per-invoke advantage — you're buying back some of the leased-car cost structure.
- **Comparing list-price compute alone, ignoring the operational cost of the alternative.** A cheaper-looking server bill often omits the engineering time spent on capacity planning, patching, and autoscaling config that serverless absorbs. Cost comparisons that ignore this aren't apples-to-apples — but conversely, don't let "ops is free with serverless" become an unexamined assumption either; observability and local-dev friction (Lesson 9) are real costs of their own.
- **Citing specific dollar figures from memory.** Cloud pricing changes over time and varies by region. Treat this lesson's cost *shape* (per-request + per-ms-per-memory, zero when idle) as durable; treat any specific number as something to verify against current AWS Lambda docs before it goes in a proposal.

## Terms used

- **Pay-per-invoke** — a billing model where cost is a function of how many times code ran and how long/how much resource it used, with no charge for idle time. Contrast with pay-for-capacity (servers, containers) where cost is roughly independent of utilization.
- **GB-second (or memory-time unit)** — the billing unit combining duration and memory: how many gigabytes of allocated memory, multiplied by how many seconds the function ran. The core unit of the compute charge described here.
- **Provisioned concurrency** — (from Lesson 5) pre-warmed environments kept ready to avoid cold starts; billed for the time they're reserved, which reintroduces an idle-cost component serverless otherwise avoids.
- **Traffic shape** — the pattern of request volume over time (steady/high-utilization vs. spiky/idle-heavy); the single biggest input to whether serverless is cheaper than a server for a given workload.
- **Power tuning** — the practice (and specific AWS tooling, e.g. AWS Lambda Power Tuning) of benchmarking a function's duration and cost across multiple memory settings to find the cost-optimal or speed-optimal point.

## Going deeper

- AWS Lambda's own documentation on pricing and on memory/CPU allocation is the qualitative source for "CPU scales with configured memory" — read it directly rather than relying on a remembered number, since rate cards and free-tier terms change.
- Look up "AWS Lambda Power Tuning" (an open-source tool built around AWS Step Functions — tying back to Lesson 7) if you want to actually automate the memory-sweep benchmark described in the artifact section above, rather than doing it by hand.
- The serverless-vs-containers cost tradeoff explored briefly here is one input among several (traffic shape, latency needs, duration limits, state, team capacity) to the fuller decision in Lesson 10 — don't treat cost alone as the deciding factor.

## Check yourself

1. Why can increasing a Lambda function's memory setting sometimes *decrease* the total bill, rather than increase it?
2. Name two billing components that combine to form a serverless cost, and describe what triggers each one independently.
3. For a steady, high-volume, 24/7-near-peak workload, why might a fixed-cost server beat pay-per-invoke serverless on price?
4. What operational choice reintroduces an idle-time cost into an otherwise pay-per-invoke system, and why?
5. Why is it misleading to compare a cloud provider's listed serverless price directly against a server's sticker price without first characterizing traffic shape?

<details>
<summary>Answers</summary>

1. Lambda scales CPU with configured memory. A CPU-bound function given more memory can run proportionally (or more than proportionally) faster. Since the compute charge is duration × memory, if duration falls faster than memory rises, the product — and the bill — goes down.
2. A flat per-request/per-invocation fee (charged regardless of duration or memory) and a duration × memory compute charge (charged based on how long the function ran and how much memory it was allocated). The first is triggered by the invocation happening at all; the second scales with actual execution time and configured memory.
3. A server has a roughly fixed cost regardless of utilization. At near-constant near-peak load there's little or no idle time to "not pay for" — the main advantage of pay-per-invoke evaporates, while the per-request and per-ms overhead of serverless is still being paid on every single request, which can add up to more than a right-sized fixed-cost box running the same aggregate work.
4. Provisioned concurrency (keeping warm environments ready to avoid cold starts) is billed for reserved time, not just actual invocation time — it buys back some of the "idle costs nothing" property in exchange for eliminating cold starts.
5. Because the serverless price is a rate applied to actual usage while the server price is a fixed cost independent of usage — which one is cheaper depends entirely on how much idle time the traffic shape leaves on the table. Without characterizing traffic shape (spiky vs. steady/high-utilization) first, a raw price-per-unit comparison tells you nothing about the actual bill either option will produce.

</details>

## TL;DR

Serverless bills you per invocation plus per-millisecond compute scaled by configured memory, and charges nothing when idle — which is why it tends to beat servers on spiky, bursty, or low-volume traffic but can lose to a right-sized server on steady, high-utilization traffic. Because CPU scales with memory on platforms like AWS Lambda, more memory doesn't always mean a higher bill — it can mean a faster handler and a lower one, so memory should be tuned by measuring duration across settings, not guessed. Provisioned concurrency and other "keep it warm" tricks reintroduce idle cost in exchange for eliminating cold starts. Model cost against your actual traffic shape before concluding serverless is cheaper (or isn't) — and treat any specific price you remember as something to re-verify against current AWS Lambda docs.
