# Queueing Theory and Capacity Planning — Rate Yourself 1-10

> Read each level top to bottom. Your level is the highest one where **every** descriptor is true of you *without looking anything up*. Be honest — this guide only works if you start on the right rung.

## Level 1 — Rates and Units
- You can explain the difference between throughput (work per unit time) and latency (time per unit of work) without conflating them.
- You can convert between requests/second, requests/minute, and requests/day in your head (e.g. 1M requests/day ≈ 11.6/s).
- You know that "the server handles 500 QPS" and "the server responds in 200ms" are two different claims that can both be true or both be false independently.

## Level 2 — Little's Law
- You can state Little's Law (L = λW) and name what each symbol means in a real system (items in flight = arrival rate × time in system).
- Given any two of concurrency, arrival rate, and average latency, you can compute the third (e.g. 200 QPS at 50ms average → 10 requests in flight).
- You know Little's Law needs a stable system and *averages* — it says nothing about p99, and it breaks down when the system is saturating.

## Level 3 — Utilization and the Hockey Stick
- You can define utilization (ρ = λ/μ, arrival rate over service rate) and explain why latency grows nonlinearly as ρ approaches 1.
- You can sketch the M/M/1 wait-time curve from memory and explain in plain words why 80-90% utilization is the cliff, not 100%.
- You can explain why variance in arrivals and service times makes queueing delay worse even when average utilization looks fine.

## Level 4 — Tail Latency and Percentiles
- You can explain what p50, p95, and p99 mean and why averaging latencies (or averaging percentiles across hosts) is wrong.
- You can explain coordinated omission: how a load generator that waits for slow responses under-reports tail latency, and what a corrected measurement looks like.
- You can explain the fan-out effect from "The Tail at Scale": why a request touching 100 servers experiences the servers' p99 as roughly its median.

## Level 5 — Back-of-Envelope Sizing
- Given QPS, payload size, and per-request cost (CPU-ms, memory, IOPS), you can size a fleet on a whiteboard in under five minutes, including headroom.
- You keep a small table of reference numbers in your head (rough network, disk, and memory throughput orders of magnitude) and sanity-check every estimate against a second, independent derivation.
- You automatically ask about peak-to-average ratio and growth rate before quoting a number, and you state your assumptions out loud.

## Level 6 — Pool Sizing
- You can size a thread pool or connection pool from first principles using Little's Law (concurrency = throughput × latency), not folklore constants.
- You can explain why an oversized pool is dangerous (queueing moves somewhere you can't see it; the database melts) and why an undersized pool shows up as timeouts under load.
- You can reason about wait-time vs compute-time workloads and adjust pool size accordingly (I/O-bound pools bigger, CPU-bound pools ≈ core count).

## Level 7 — Load Test Interpretation
- You can look at a throughput-vs-latency curve from a load test and identify the linear region, the knee, and the saturation point — and you size for the knee, not the peak.
- You can spot a broken load test: closed-loop generators masking queueing, coordinated omission in the numbers, warm caches, unrealistic payload mix.
- You know the difference between open-loop and closed-loop load models and which one matches your production traffic.

## Level 8 — The Universal Scalability Law
- You can explain, qualitatively, the two ways adding capacity stops helping: contention (a serialized fraction, Amdahl) and crosstalk/coherency (cost that grows with the square of the nodes).
- You can look at a scaling curve that goes *down* after N nodes (retrograde scaling) and name which USL term is responsible.
- Shown a proposed scale-out design, you can point at the likely contention point and the likely coherency cost before any benchmark runs.

## Level 9 — Autoscaling Math
- You can pick an autoscaling signal (CPU, concurrency, queue depth, custom) and defend the target value using the hockey-stick and headroom math, not defaults.
- You can compute how much burst a service must absorb during scale-out lag (provision for peak-during-lag, not steady state) and explain why reactive scaling can never save you from a step spike.
- You can explain how autoscaling interacts badly with slow warm-up, retries, and downstream fixed-capacity dependencies, and design guardrails (min instances, scale-in slower than scale-out).

## Level 10 — Capacity Judgment in Design Review
- In a design review, you routinely run the numbers live — Little's Law, utilization headroom, fan-out tail math — and catch sizing errors before anyone builds anything.
- You can take a vague requirement ("support 10x growth") and turn it into a concrete capacity model with named assumptions, dominant resource, failure threshold, and cost.
- You know when the queueing-theory answer is *not* the real answer — when to shed load, add backpressure, cap queues, or change the product requirement instead of adding machines.
- You can teach all of the above from a blank whiteboard, deriving rather than reciting.
