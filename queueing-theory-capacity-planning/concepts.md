# Queueing Theory and Capacity Planning — The Route Up

> Ten rungs from "what's a QPS" to running the numbers live in a principal-level design review. Each rung assumes only the rungs below it. Every lesson makes you do the arithmetic.

Canon behind this guide: Neil Gunther's Universal Scalability Law work, Dean and Barroso's "The Tail at Scale," and the capacity-planning chapters of the Google SRE book.

---

## Rung 1 — Rates and Units

**Cluster:** throughput vs latency, requests per second (QPS), converting between time windows, bandwidth vs payload, the units-first habit (every capacity number is a rate, a duration, or a count — label it or lose it).

**Handle:** *A highway's speed limit and its lane count are different numbers — latency is the speed limit, throughput is the lane count.*

Lesson: [L01 — Thinking in Rates](./lessons/L01-thinking-in-rates.md)

## Rung 2 — Little's Law

**Cluster:** L = λW; concurrency, arrival rate, residence time; applying it to servers, queues, pools, and whole systems; steady-state assumption; what it does NOT tell you (tails, transients).

**Handle:** *Count the people in the coffee shop: customers inside = customers arriving per minute × minutes each one stays. That is the whole law.*

Lesson: [L02 — Little's Law](./lessons/L02-littles-law.md)

## Rung 3 — Utilization and the Hockey Stick

**Cluster:** service rate μ and utilization ρ = λ/μ; the M/M/1 wait formula W = S/(1−ρ) as intuition; why latency explodes near ρ = 1; variance makes it worse; the practical 70-85% ceiling; saturation and unbounded queues.

**Handle:** *A checkout lane at 95% busy is not 5% slower than an idle one — it is twenty times slower. Utilization buys latency, and the price hockey-sticks.*

Lesson: [L03 — Utilization and the Hockey Stick](./lessons/L03-utilization-hockey-stick.md)

## Rung 4 — Tail Latency and Percentiles

**Cluster:** p50/p95/p99/p99.9; why means and averaged percentiles lie; histograms as the honest record; coordinated omission and how to measure around it; fan-out math from "The Tail at Scale" (touch 100 servers and their p99 becomes your median); hedged requests as a mitigation.

**Handle:** *Your users do not experience your average — the more servers a request touches, the more it lives in your worst moments.*

Lesson: [L04 — Tail Latency, Percentiles, and Coordinated Omission](./lessons/L04-tail-latency-percentiles.md)

## Rung 5 — Back-of-Envelope Sizing

**Cluster:** the sizing recipe (QPS × per-request cost × headroom ÷ per-node capacity); payload × rate = bandwidth; peak-to-average ratio; growth runway; reference numbers to memorize; cross-checking with a second derivation; stating assumptions.

**Handle:** *An envelope beats a spreadsheet in a meeting: two lines of arithmetic with named assumptions, then double it for headroom.*

Lesson: [L05 — Back-of-Envelope Capacity Sizing](./lessons/L05-back-of-envelope-sizing.md)

## Rung 6 — Pool Sizing

**Cluster:** thread pools and connection pools as concurrency limits; sizing via Little's Law (pool ≈ target throughput × per-task latency); I/O-bound vs CPU-bound rules; pool exhaustion symptoms; why a huge pool just moves the queue into the database; queue-in-front-of-pool as designed backpressure.

**Handle:** *A pool is Little's Law with a hard cap — size it for the concurrency the math says you need, not the concurrency that makes the errors go away.*

Lesson: [L06 — Sizing Thread Pools and Connection Pools](./lessons/L06-pool-sizing.md)

## Rung 7 — Load Test Interpretation

**Cluster:** the throughput-latency curve (linear region, knee, saturation); size for the knee; open-loop vs closed-loop generators and which lies to you; coordinated omission in tools; warm-up, cache state, and payload realism; turning a load test into a per-node capacity number.

**Handle:** *A load test is a lie detector, not a trophy — the number you keep is where the curve bends, not where it peaks.*

Lesson: [L07 — Reading a Load Test Honestly](./lessons/L07-load-test-interpretation.md)

## Rung 8 — The Universal Scalability Law

**Cluster:** linear scaling as the fantasy baseline; Amdahl contention (the serialized fraction, σ) flattens the curve; coherency/crosstalk (κ, pairwise coordination cost) bends it downward; retrograde scaling; reading σ and κ qualitatively off a measured curve; spotting the contention point and the coherency cost in a design before benchmarking.

**Handle:** *Adding nodes buys you three regimes in order: nearly linear, then diminishing, then negative — contention flattens the curve, crosstalk turns it back down.*

Lesson: [L08 — The Universal Scalability Law](./lessons/L08-universal-scalability-law.md)

## Rung 9 — Autoscaling Math

**Cluster:** choosing the scaling signal (CPU, concurrency, queue depth); setting the target from hockey-stick headroom; scale-out lag and peak-during-lag provisioning; step spikes vs ramps; warm-up, retries, and downstream fixed capacity as failure amplifiers; asymmetric policies (fast out, slow in), min-instance floors; autoscaling vs load shedding as the last line.

**Handle:** *Autoscaling is a slow reflex — the math is not "can we add capacity" but "can we survive the minutes before it arrives."*

Lesson: [L09 — Autoscaling Math and Headroom](./lessons/L09-autoscaling-math.md)

## Rung 10 — Capacity Judgment in Design Review

**Cluster:** running the numbers live in review (Little's Law, utilization headroom, fan-out tails, USL shape); turning vague requirements into a capacity model (dominant resource, named assumptions, failure threshold, cost); when the answer is backpressure, load shedding, queue caps, or changing the requirement — not more machines; utilization vs cost vs reliability as an explicit trade; teaching the ladder from a blank whiteboard.

**Handle:** *The principal move is five lines of arithmetic delivered before the meeting moves on — and knowing when the right answer is "less load," not "more servers."*

Lesson: [L10 — Capacity Judgment in Design Review](./lessons/L10-capacity-review-judgment.md)

---

Next: place yourself with the [rubric](./rubric.md), then start one rung below where you think you are.
