# Thinking in Rates
> Latency is the speed limit, throughput is the lane count — and every capacity number is a rate, a duration, or a count, labeled or lost.

**Tier:** 1/10 - Rates and Units | **Lesson handle:** `thinking-in-rates`

## Intuition

Picture a highway. It has a speed limit — say 65 mph — and it has some number of lanes — say four. The speed limit tells you how fast any *one* car goes from on-ramp to off-ramp. The lane count tells you how many cars the highway can move past a given point *per hour*, all together.

Those are two completely different kinds of number, and they barely talk to each other. You can raise the speed limit to 85 and move the same number of cars per hour if you also narrow the lanes or bunch traffic up — throughput didn't have to move with latency. You can add four more lanes without changing the speed limit at all — latency stayed put while throughput quadrupled. They're independent dials, and a huge fraction of sloppy capacity thinking comes from treating them as one dial.

This is the first fork every capacity conversation has to survive:

- **Latency** — how long *one* request takes, start to finish. A duration. Units: milliseconds, seconds.
- **Throughput** — how many requests get *finished per unit time*, in aggregate, across everyone using the system. A rate. Units: requests/second, rows/hour, bytes/minute.

A system can have low latency and low throughput (a single very fast worker doing one thing at a time). It can have high latency and high throughput (a thousand slow workers all in flight at once — think a batch pipeline where each job takes ten minutes but ten thousand run concurrently). Neither number predicts the other. You need both, always, and you need to know which one a given requirement is actually about, because "make it faster" and "make it handle more" are different engineering problems with different fixes.

Everything else in this guide — Little's Law, the utilization hockey-stick, tail latency, sizing — is built entirely out of rates, durations, and counts combined in different ways. If you get sloppy about which is which here, on rung 1, every later rung inherits the confusion. This lesson is entirely about building the habit of keeping them straight, converting between time windows without fumbling a zero, and never writing a number down without its unit attached.

## What's actually happening

### The three kinds of number

Nearly every quantity you'll juggle in a capacity conversation is one of exactly three things:

| Kind | What it measures | Example | Unit shape |
|---|---|---|---|
| **Rate** | how much happens per unit time | throughput, arrival rate (λ) | quantity / time |
| **Duration** | how long one thing takes | latency, service time | time |
| **Count** | how many of something exist right now, no time dimension | concurrent requests, pool size, queue depth | plain number |

Rates and durations are almost inverses of each other for a single-lane system: if one request takes 200 ms end to end and you can only do one at a time, your rate is capped at 1 / 0.2s = 5 requests/second. That's the whole insight behind Little's Law two rungs from now — but don't reach for it yet. Right now the point is simpler: notice which kind of number you're holding before you do arithmetic with it. You cannot add a rate to a duration. You cannot compare a count to a rate without multiplying by a duration first. This sounds obvious in the abstract and gets violated constantly in practice, usually by unit mismatch rather than conceptual confusion — someone has milliseconds where someone else has seconds, and the arithmetic silently produces a number that's off by 1,000x.

### QPS and its relatives

"QPS" (queries per second) is the most common throughput unit you'll hit, but it's really just "count per second," and count-per-second shows up under a dozen names depending on the domain: requests/sec, transactions/sec, messages/sec, rows/sec, events/sec. Don't let the noun distract you — the shape is always `events / time`.

The traps are almost always about the time window, not the concept:

- **"We do 50,000 requests a day"** is not a rate you can compare to a per-second capacity number until you divide by 86,400 seconds. Naively that's ~0.58 req/s — but daily traffic is never flat, so average QPS wildly understates what you need to survive the peak minute (more on peak-to-average in rung 5).
- **"Our p99 SLO is 300ms and we need 10,000 req/s"** — two totally different units in one sentence, both needed, neither substitutable for the other.
- **Per-minute vs per-second** is the single most common off-by-60 (or off-by-3600 for per-hour) error in a live design review. State the window every time you write a rate down, even when it feels redundant.

### Converting between time windows

The conversion is always a straight multiply or divide by the ratio of the windows — no calculus, no cleverness, just careful bookkeeping:

- per second → per minute: × 60
- per second → per hour: × 3,600
- per second → per day: × 86,400
- per day → per second (**average**, not peak): ÷ 86,400

The failure mode isn't the math — it's dropping a factor of 60 under time pressure in a room full of people watching you think. The fix is a habit, not a smarter formula: always write the unit next to the number, and always write the conversion factor next to the operation, even when you're sure you remember it.

### Bandwidth vs payload — the same fork, one layer down

The exact same latency/throughput split reappears for data volume:

- **Payload size** is a count (well, technically a count of bytes, but it doesn't have a time dimension) — how big is *one* request or *one* response. Kilobytes, megabytes.
- **Bandwidth** is a rate — bytes moved per unit time across *all* traffic. Megabytes/second, gigabits/second.

You get bandwidth by multiplying payload by request rate: `bandwidth = payload_size × requests_per_second`. This single multiplication is the seed of the entire back-of-envelope sizing recipe in rung 5 — it's worth internalizing now, in its simplest form, before it gets more moving parts. A 2 KB response at 10,000 req/s is 20 MB/s — do that multiplication now, out loud, before you need to do it live in front of a VP.

### The units-first habit

The single durable skill from this lesson: **every number you write down in a capacity conversation gets a unit, and you check that the units on both sides of an equals sign actually match before you trust the result.** This is dimensional analysis, the same trick from a first-year physics class, and it catches a startling fraction of capacity-planning mistakes before they become a wrong answer said out loud in a review. If you're about to multiply two things and the result's unit doesn't make sense (rate × rate, duration × duration, count + rate), stop — you've mismatched something.

```mermaid
flowchart TD
    A["Number in hand"] --> B{"Does it have<br/>a time dimension?"}
    B -- "No — just a size" --> C["Count / payload<br/>(bytes, items, connections)"]
    B -- "Yes — per unit time" --> D["Rate<br/>(req/s, MB/s, QPS)"]
    B -- "Yes — time itself" --> E["Duration<br/>(ms, s — latency, service time)"]
    C -- "× a rate" --> D
    D -- "× a duration" --> C
    E -- "invert 1/x, single-lane only" --> D
```
**Classify every number as a rate, a duration, or a count before you do arithmetic with it.**

## The workflow (copy this)

Use this checklist any time a number shows up in a capacity discussion — in a design doc, a dashboard, or someone's mouth in a meeting:

1. **Name the unit.** Say or write it explicitly: "req/s," "ms," "concurrent connections." If you can't name the unit, you don't understand the number yet — ask.
2. **Classify it.** Rate, duration, or count? (Table above.)
3. **Check the time window on any rate.** Per second? Per minute? Per day? If the source didn't say, ask — and flag that averages hide peaks (rung 5 territory, but note it now).
4. **Convert to one canonical unit before comparing.** Pick req/s and ms as your defaults unless the domain forces otherwise, and convert everything you're about to compare into those before doing arithmetic.
5. **Sanity-check the multiplication.** `count × rate → rate` (payload × req/s → bytes/s). `rate × duration → count` (arrivals/s × seconds waited → number waiting, this is Little's Law waiting in the wings). If the units on both sides of your equals sign don't match, you made an error — find it before you say the number out loud.
6. **Write the unit next to every number in your notes, always**, even when it feels redundant. This is the habit that survives under pressure when clever tricks don't.

## Produce the artifact

Do this arithmetic now, by hand, no calculator shortcuts skipped:

A service reports **4.2 million requests per day**. Each response averages **8 KB**. Product wants to know two things: the *average* required throughput in req/s, and the *average* bandwidth in MB/s.

1. Convert daily requests to average req/s: `4,200,000 / 86,400 = 48.6 req/s` (label it: this is an *average*, not a peak — say that out loud in your answer).
2. Convert to average bandwidth: `48.6 req/s × 8 KB = 388.8 KB/s`, which is `388.8 / 1024 ≈ 0.38 MB/s`.
3. Now do the reverse-check: if bandwidth is 0.38 MB/s and payload is 8 KB, does dividing recover ~48.6 req/s? `0.38 MB/s × 1024 = 389 KB/s`, `389 / 8 = 48.6 req/s` — yes, units round-trip cleanly. That round-trip is your proof you didn't drop a factor anywhere.

Write out your own version with these numbers: **90,000 requests/hour**, payload **1.5 KB**. Find average req/s and average bandwidth in KB/s, then round-trip the check. (Answer path: 90,000/3,600 = 25 req/s; 25 × 1.5 KB = 37.5 KB/s; check: 37.5/1.5 = 25 req/s. ✓)

## Pitfalls

- **Averaging over a window that hides the peak.** "48.6 req/s average" says nothing about the 9am spike that might be 5-10x that. Rung 5 covers peak-to-average ratios properly — for now, just never present an average without saying it's an average.
- **Dropping or doubling a factor of 60 or 1000.** Per-minute vs per-second, KB vs MB, bytes vs bits (note: network bandwidth is often quoted in *bits*/sec, storage almost always in *bytes* — an 8x trap hiding in plain sight). Write the unit every time; don't trust memory under pressure.
- **Treating latency and throughput as one number.** "The API is fast" answers a latency question. "The API can handle Black Friday" answers a throughput question. A system can nail one and fail the other — optimizing the wrong one is a wasted sprint.
- **Comparing numbers in different units without converting first.** "Our SLA is 200ms and we're seeing 0.3s" — that's a violation, but only obvious once you convert to one unit and actually look.
- **Confusing a count with a rate because both are "just a number."** Pool size (a count, e.g. "50 connections") is not comparable to throughput (a rate, e.g. "500 req/s") until you bring in a duration — which is exactly what Little's Law does in rung 2. If a pool-sizing conversation starts by comparing pool size directly to req/s with no duration in sight, someone's about to make a unit error.

> **Common misconception:** "Higher throughput means lower latency" (or vice versa). They're independent measurements of different things — a batch system can have enormous throughput with individually slow (high-latency) jobs, and a single-threaded service can have beautiful latency with terrible throughput because it can only do one thing at a time. Improving one does not automatically improve the other, and sometimes improving one actively hurts the other (batching raises throughput by adding latency per item, for instance).

## Terms used

- **Latency** — the time one request or operation takes, start to finish. A duration.
- **Throughput** — the number of requests or operations completed per unit time, in aggregate. A rate.
- **QPS** — queries per second; the most common throughput unit, but conceptually identical to req/s, tx/s, msg/s, etc.
- **Payload** — the size of one unit of data (a request or response body). A count of bytes, no time dimension.
- **Bandwidth** — data volume moved per unit time, aggregated across traffic. A rate (bytes/sec or bits/sec).
- **Peak-to-average ratio** — how much higher the busiest moment is than the average across a longer window; named here, developed in rung 5.
- **Dimensional analysis** — checking that the units on both sides of a calculation match before trusting the result; the "units-first habit."

## Going deeper

- The habit taught here — always carry units, always check they match — is literally dimensional analysis from introductory physics, and it transfers with zero modification. If you ever did unit-conversion drills in a chemistry or physics class, this lesson is the same muscle applied to req/s instead of moles/liter.
- Networking engineers keep bandwidth in *bits* per second (Mbps, Gbps) by long convention, while application engineers keep payload and storage in *bytes*. Crossing between the two domains — e.g., "will this API traffic fit on a 1 Gbps link" — requires an explicit ÷8 or ×8 conversion. Missing it is one of the most common real-world versions of the unit-mismatch trap in this lesson.
- Later rungs build directly on the classification skill here: Little's Law (rung 2) is precisely `count = rate × duration`, the multiplication pattern this lesson previews. Utilization (rung 3) is a ratio of two rates. Tail latency (rung 4) is still fundamentally a duration, just measured differently. None of it works if you're shaky on which kind of number you're holding.

## Check yourself

<details>
<summary>1. A system does 300 requests/minute. Is that a rate, a duration, or a count? Convert it to req/s.</summary>

It's a rate (events per unit time). 300/60 = 5 req/s.
</details>

<details>
<summary>2. Why can't you directly compare a connection pool size of "50" to a throughput figure of "500 req/s" without more information?</summary>

Pool size is a count (no time dimension); throughput is a rate. You need a duration (how long each connection is held) to relate them — that's Little's Law's job, not something a bare count vs. rate comparison can answer.
</details>

<details>
<summary>3. A response payload is 4 KB and the service handles 200 req/s. What's the bandwidth, and in what unit?</summary>

4 KB × 200 req/s = 800 KB/s (a rate — bytes moved per second across all traffic, not the size of any one response).
</details>

<details>
<summary>4. "Our system handled 10 million requests yesterday" — what's the one-sentence critique of using this number alone to size for tomorrow's peak?</summary>

It's a daily total/average; it hides how traffic is distributed across the day and says nothing about the peak minute, which is what capacity actually has to survive.
</details>

<details>
<summary>5. True or false: making a system's median latency faster necessarily increases its throughput.</summary>

False in general — they're independent dials. It often helps (freeing a worker sooner lets it serve the next request sooner), but not necessarily: e.g., a system could speed up individual requests while being bottlenecked elsewhere (a fixed pool size, a downstream rate limit) such that throughput doesn't budge.
</details>

## TL;DR

Every capacity number is a rate (per unit time), a duration (how long one thing takes), or a count (how many exist right now) — and the three don't mix without careful multiplication or division. Latency and throughput are independent: one measures a single request, the other measures aggregate completion over time, and neither predicts the other. Always name the unit, always state the time window on a rate, and always sanity-check that the units on both sides of your arithmetic actually match before you say a number out loud — that single habit prevents most of the errors this whole guide exists to help you avoid.
