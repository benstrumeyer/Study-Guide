# Tail Latency, Percentiles, and Coordinated Omission
> Your users do not experience your average — they experience whichever request landed in the tail.

**Tier:** 4/10 - Tail Latency and Percentiles | **Lesson handle:** `tail-latency-percentiles`

## Intuition

Imagine ten requests hit your service. Nine come back in 20ms. One comes back in 2000ms. The average is 218ms — a number that describes nothing anyone actually experienced. Nine users had a snappy 20ms. One user sat there for two full seconds wondering if the site was broken. The average is a fiction that erases the person who got hurt.

This is the core move of this lesson: stop asking "how fast is my system, on average?" and start asking "how bad is the worst experience a meaningful fraction of my users are having?" That second question is what percentiles answer, and it's the question a principal engineer actually cares about, because averages hide exactly the failures that make users leave and pages page.

There's a second, sneakier trap once you start measuring percentiles: the tool you use to measure them can lie to you in a specific, predictable way called coordinated omission. And there's a third fact, from Google's "The Tail at Scale" paper, that makes tail latency existentially important at scale: the more backend services a single user request touches, the more likely that request stumbles into *someone's* bad tail — meaning your rare worst-case becomes everyone's typical case.

## What's actually happening

**Percentiles, precisely.** If you sort every latency measurement from a time window smallest to largest, the p50 (median) is the value at the 50% mark, p95 is the value at the 95% mark, p99 at the 99% mark, and p99.9 at the 99.9% mark. p99 = 400ms means: 99% of requests finished in 400ms or less, and 1% took longer (possibly *much* longer — p99 tells you nothing about how bad the worst 1% actually is).

**Why the mean lies.** The mean is dragged around by every value including extreme outliers, but it also *hides* those outliers behind everyone else's fast responses. A system where 999 requests take 10ms and 1 takes 10 seconds has a mean around 20ms — indistinguishable from a boring, healthy system, even though one user just had a terrible time. Latency distributions in real systems are almost never symmetric bell curves; they have a long right tail (garbage collection pauses, lock contention, cold caches, retries, noisy neighbors, network hiccups). A mean assumes symmetry it doesn't have. The median is more honest about the "typical" case but still says nothing about the tail — and the tail is where incidents live.

**Why you can't average percentiles.** This is the mistake that catches people who otherwise know better. If host A has p99 = 100ms and host B has p99 = 300ms, the fleet's p99 is *not* 200ms. Percentiles are not linear — they're order statistics computed over a specific data set, and combining two data sets requires re-sorting the *union* of the raw data, not averaging the summary numbers. This is why aggregating percentiles across hosts or across time windows is a common source of dashboards that quietly lie. The fix is to aggregate the underlying histograms (or raw samples) first, and compute the percentile once over the combined distribution — or, if servers must report a summary, use histogram merging (e.g., HDR Histogram) rather than averaging pre-computed percentiles.

**Histograms as the honest record.** A histogram — a count of how many requests fell into each latency bucket — preserves the shape of the distribution instead of collapsing it into one number. From a histogram you can compute any percentile after the fact, spot bimodality (e.g., a fast path and a slow path with a gap between them), and see whether the tail is a thin sliver or a fat lump. Dashboards should ideally let you inspect the histogram, not just a scalar p99 line.

**Coordinated omission.** This is the trap specific to load-testing and latency-measuring tools, first named by Gil Tene. Picture a naive load generator: it sends a request, waits for the response, records the latency, then immediately sends the next request — a "closed-loop" pattern. Now suppose the server hangs for 5 seconds (a GC pause, a lock, a slow query). During that 5-second stall, the closed-loop generator sends *zero* requests — because it's still waiting on the one in flight. The moment the server recovers, the generator catches up and fires a burst of fast requests. Result: your measurement records one 5-second sample and a pile of fast samples — and *completely omits* the requests that, in real production traffic (which doesn't politely wait its turn), would have arrived during that stall and also experienced multi-second delays. Real users don't coordinate with your server's hiccups; they keep arriving at a roughly constant rate whether the server is healthy or not. A closed-loop tool erases exactly the requests that would have shown you how bad the outage really was — it "omits" them in a way that is "coordinated" with the very stall you're trying to measure. The fix is open-loop load generation: schedule requests to fire at fixed intended times regardless of whether the previous response has arrived, and record the latency as *actual completion time minus intended send time* (not minus actual send time). This one design decision in a load-testing tool determines whether your p99.9 number is real or a fantasy — it will resurface in Rung 7.

**Fan-out and the tail-at-scale multiplication.** This is where percentiles stop being a reporting nuance and become an architectural force. Suppose one backend call has a p99 latency of 100ms — meaning a 1-in-100 chance of a slow response. If your user-facing request fans out to 100 such backends in parallel and waits for all of them, the probability that *at least one* is slow is roughly `1 - (0.99)^100 ≈ 63%`. Your rare 1% tail event has become the *typical* experience of nearly two out of three requests, because you only need one straggler out of a hundred to slow the whole request down. This is the headline finding of Dean and Barroso's "The Tail at Scale": at high fan-out, the tail latency of a single component becomes the median latency of the composite system. The wider the fan-out, the more this bites — it's a straightforward consequence of order statistics (the max of N samples gets larger, in expectation, as N grows), but its business impact is easy to underestimate until you run the numbers.

**Mitigations, qualitatively.** You don't eliminate a component's tail — you engineer around it. Hedged requests (send a duplicate request to a second replica if the first hasn't answered within, say, the p50 latency, and take whichever answers first) trade some extra load for a much tighter effective tail. Tight, aggressive timeouts paired with retries-with-budget prevent one stuck backend from stalling the whole fan-out. Load shedding and circuit breakers stop a slow dependency from cascading. Reducing fan-out width, or making slow paths asynchronous/best-effort rather than blocking, both shrink the `1 - (1-p)^N` exposure directly. None of these make the underlying component faster — they change how much of its badness the composite request is exposed to.

> **Common misconception:** "p99 of 200ms means 99% of my users are happy and 1% is an acceptable rounding error." At scale, 1% of a million daily requests is 10,000 bad experiences a day — and if those requests fan out to many backends, that 1% tail can become the *majority* experience of the aggregate request, not a rounding error at all.

```mermaid
flowchart TD
    A["1 request to 1 backend<br/>p99 = 100ms<br/>P(this call is slow) = 1%"] --> B["Fan out to 100 backends,<br/>wait for all to finish"]
    B --> C["P(at least one is slow)<br/>= 1 − 0.99^100 ≈ 63%"]
    C --> D["The 1-in-100 tail event<br/>is now the typical outcome<br/>of the composite request"]
```
**A rare per-backend tail becomes a common composite-request outcome once you fan out wide enough.**

## The workflow (copy this)

1. **Never trust a single latency number without its percentile label.** Ask "which percentile?" before reacting to any latency figure someone quotes you.
2. **Never trust an averaged percentile.** If someone hands you "average p99 across our 40 hosts," ask how it was computed. If it was `sum(p99s) / 40`, discard it — recompute from merged histograms/raw samples, or at minimum ask for the max-of-p99s as a rougher but honest upper bound.
3. **Check whether your load-test tool is open-loop or closed-loop.** If it's closed-loop (send, wait, send), assume your tail numbers are optimistic — possibly by a lot — until proven otherwise. (Full treatment in Rung 7.)
4. **When a request fans out to N dependencies, run the tail-multiplication arithmetic:** `P(at least one straggler) = 1 - (1 - p_tail)^N`, where `p_tail` is the probability a single dependency exceeds your latency budget. Do this before you approve a design with wide synchronous fan-out.
5. **Decide what to do about it:** narrow the fan-out, make the slow path non-blocking, add a tight timeout + hedge, or explicitly accept the composite tail as a cost of the design — but decide on purpose, not by accident.

## Produce the artifact

Do the arithmetic. Show your work.

**Setup:** A search request fans out in parallel to backend shards and waits for every shard to respond before returning. Per-shard p99 latency is 150ms (i.e., each shard has a 1% chance of exceeding 150ms on any given call).

1. With **10 shards**, what is the probability that at least one shard exceeds 150ms, making the whole request slow?
2. With **50 shards**?
3. With **200 shards**?
4. At what shard count does "at least one slow shard" cross 50% probability? (Solve or bracket it — no need for an exact closed form, get within a few shards.)
5. Your team is about to add hedged requests: if a shard hasn't responded within 80ms (roughly its own median), fire a duplicate to a backup replica. Qualitatively — no need to compute a new percentile — explain in 2-3 sentences why this reduces the *effective* per-shard tail probability `p_tail`, and therefore reduces the fan-out multiplication effect, even though it doesn't change the backend's underlying latency distribution.

<details>
<summary>Worked answers</summary>

1. `1 - 0.99^10 = 1 - 0.904 ≈ 9.6%`
2. `1 - 0.99^50 = 1 - 0.605 ≈ 39.5%`
3. `1 - 0.99^200 = 1 - 0.134 ≈ 86.6%`
4. Solve `0.99^N = 0.5` → `N = ln(0.5)/ln(0.99) ≈ 69`. So somewhere around 69 shards, you cross the point where "the request is slow" becomes more likely than not.
5. Hedging effectively gives each shard a "second chance": you only experience the full 150ms-or-worse tail if *both* the primary and the hedge-triggered backup are slow. If the two replicas' slow events are roughly independent (different machine, different moment in its GC/load cycle), the probability that both are simultaneously in their bad tail is much smaller than either one alone — so the *effective* p_tail seen by the composite request drops sharply, even though neither individual replica got any faster. The cost is the extra load from occasionally duplicating requests.

</details>

## Pitfalls

- **Reporting the mean in an incident postmortem.** "Average latency was fine" while p99.9 spiked to 8 seconds is not a defense — it's a sign the wrong metric was watched.
- **Averaging percentiles across hosts, pods, or time windows.** `avg(p99_1, p99_2, ..., p99_n)` is not a valid p99 of anything. Merge histograms first.
- **Trusting a closed-loop load generator's tail numbers.** If the tool sends its next request only after the previous one completes, its p99.9 is almost certainly an undercount during any real stall — that's coordinated omission, and it hides the exact failure mode you built the load test to find.
- **Ignoring fan-out width when reviewing a design.** A design doc that shows a healthy p99 for "the database call" but fans that call out to 80 shards synchronously has a much worse composite tail than the doc implies — and nobody ran the `1 - (1-p)^N` arithmetic to notice.
- **Treating p99 as "the worst case."** p99 tells you the 99th-percentile *boundary* — it says nothing about how bad the worst 1% actually gets. A system can have a fine p99 and a catastrophic p99.99. Always ask what happens past the percentile you're looking at, especially for timeout and SLA design.
- **Sizing timeouts off the mean or p50.** A timeout set near the median latency will trip on a meaningful fraction of perfectly healthy requests. Timeouts should be set with the tail (and its retry/hedge cost) explicitly in mind.

## Terms used

- **Percentile (p50/p95/p99/p99.9):** the value below which that percentage of measurements fall, when sorted.
- **Tail latency:** the latency of the slowest requests — typically discussed as p95 and above.
- **Histogram:** a count of measurements per latency bucket; preserves distribution shape, unlike a single summary statistic.
- **Coordinated omission:** a measurement artifact where a closed-loop (request-then-wait) load generator fails to send — and therefore fails to record — the requests that would have occurred during a server stall, systematically undercounting tail latency.
- **Open-loop load generator:** a load-testing approach that fires requests at fixed intended times regardless of whether prior requests have completed, avoiding coordinated omission.
- **Fan-out:** a single incoming request triggering multiple parallel downstream calls.
- **Tail at scale:** the phenomenon (from Dean & Barroso) where wide fan-out causes a rare single-component tail event to become a common composite-request outcome.
- **Hedged request:** sending a duplicate request to a second replica after a short delay, to bound the effective tail latency at the cost of extra load.

## Going deeper

- Dean, Jeffrey and Barroso, Luiz André. "The Tail at Scale." *Communications of the ACM*, 2013 — the source of the fan-out tail-multiplication argument and hedged-request mitigation.
- Gil Tene's talks and writing on coordinated omission (search "Gil Tene coordinated omission") — the definitive explanation of why closed-loop load generators undercount tail latency, and the motivation behind the HdrHistogram library's design.
- HdrHistogram project documentation — a practical answer to "how do I merge percentile data across hosts/time correctly."

## Check yourself

1. Why can't you average two servers' p99 latencies to get the fleet's p99?
2. Explain, in your own words, what coordinated omission is and why a closed-loop load generator produces it.
3. A request fans out to 30 backends in parallel, each with p99 = 100ms. Roughly what's the probability at least one backend exceeds 100ms, making the composite request slow?
4. Why is "average latency looked fine" not a valid defense in an incident review about a slow user experience?
5. Name one architectural mitigation for tail-at-scale and explain, at a mechanism level, why it helps.

<details>
<summary>Answers</summary>

1. Percentiles are order statistics computed over a specific sorted data set, not a linear/additive quantity — combining two distributions requires re-sorting (or histogram-merging) the union of the data, not averaging the summary numbers. Averaging pre-computed percentiles can badly over- or under-state the true combined percentile.
2. Coordinated omission happens when a closed-loop tool sends its next request only after the prior one completes. During a server stall, it sends nothing — so it never records the requests that, under real traffic, would have arrived and also been delayed during that stall. This systematically hides exactly the tail events the test was meant to catch.
3. `1 - 0.99^30 ≈ 26%`.
4. Because the mean is dragged down by the majority of fast requests and can look perfectly healthy even while a meaningful fraction of users experienced multi-second delays; the mean doesn't reveal the tail where the bad experience actually lives.
5. E.g., hedged requests: firing a duplicate call to a second replica if the first hasn't responded within roughly its own median latency. This helps because you only suffer the full tail if *both* the primary and the hedge are simultaneously slow, and (assuming rough independence) that joint probability is much lower than either alone — shrinking the effective tail without making any single replica faster.

</details>

## TL;DR

Averages hide exactly the experiences that matter — always ask which percentile, and don't trust an averaged percentile. Load-testing tools that wait for each response before sending the next one systematically undercount your tail (coordinated omission); use open-loop generators instead. And when a request fans out to many backends, a rare per-component tail event (`p_tail`) becomes a common composite-request outcome via `1 - (1-p_tail)^N` — run that arithmetic before approving wide synchronous fan-out, and reach for hedging, tight timeouts, or narrower fan-out to bound the damage.
