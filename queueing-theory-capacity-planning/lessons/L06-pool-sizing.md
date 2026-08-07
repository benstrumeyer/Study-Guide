# Sizing Thread Pools and Connection Pools
> A pool is a hard cap on concurrency — size it with Little's Law, not by raising the number until the errors stop.

**Tier:** 6/10 - Pool Sizing | **Lesson handle:** `pool-sizing`

## Intuition

Picture a restaurant with a fixed number of tables. The tables are your thread pool or your connection pool. Every party (request) needs a table for the duration of its meal (the task's latency). If all tables are full, new parties wait at the door — that's your queue. The maître d' can't seat more parties than there are tables, no matter how fast the kitchen is or how impatient the line gets.

Now here's the part people get wrong under pressure: when the line at the door gets long, the tempting move is to add more tables. Sometimes that's right. But if the kitchen (the database, the downstream service) can only cook six meals at a time, adding a seventh table doesn't get food out faster — it just means seven parties are now waiting instead of six, and the kitchen is now serving seven half-attended tables instead of focusing on six. You've moved the queue, not removed it. Worse: you might have moved it somewhere with no queue at all — a database that starts throwing "too many connections" errors, or a downstream service that falls over.

A pool is Little's Law wearing a hard hat. You already know L = λW (Lesson 2) and you already know what happens to wait time as utilization approaches 1 (Lesson 3). Pool sizing is the moment those two lessons stop being theory and become a config value with your name on the commit.

## What's actually happening

**The core formula.** If you want a pool to sustain throughput λ (tasks/sec) where each task holds a pool resource (a thread, a connection) for W seconds, Little's Law says you need:

```
pool_size ≈ λ × W
```

This is exactly L = λW from Lesson 2, just renamed: L becomes "concurrent in-flight tasks," which is the number of pool slots occupied at any instant. If your service needs to sustain 200 requests/sec and each request holds a database connection for 15ms (0.015s), you need:

```
pool_size ≈ 200 × 0.015 = 3 connections
```

That number surprises almost everyone the first time they compute it — most connection pools in the wild are wildly oversized relative to what the arithmetic says, because they were tuned by "add more until the errors stop" instead of by calculation.

**Why the formula alone isn't enough.** λ × W gives you the pool size to sustain average throughput at average latency with zero queueing margin — i.e., ρ = 1, the top of the hockey stick from Lesson 3. A pool sized exactly at λ × W will queue every task that arrives even a little faster than average, because there is no slack. Real sizing multiplies in a headroom factor:

```
pool_size ≈ (λ × W) × headroom_factor
```

Where `headroom_factor` is typically 1.5–3x depending on how bursty your arrivals are and how much queueing delay you can tolerate. This is the same 70–85% utilization ceiling from Lesson 3, inverted: instead of asking "how slow does 85% utilization make me," you're asking "how big a pool keeps me under 85% utilization at my target throughput."

**I/O-bound vs CPU-bound — two completely different sizing rules.** This is the distinction that trips people up most, because the "right" pool size depends entirely on what the thread is doing while it holds its slot.

- *CPU-bound work* (parsing, compression, image resizing, business logic) — a thread doing this is actually using a CPU core the whole time. You cannot usefully run more CPU-bound threads than you have cores; extra threads just context-switch and add overhead. Rule of thumb: `pool_size ≈ number_of_cores` (sometimes cores + 1 to keep a core busy while one thread blocks briefly on a page fault or GC pause).

- *I/O-bound work* (waiting on a database, an HTTP call, a disk read) — a thread doing this is mostly idle, parked waiting for a network response. You can run far more I/O-bound threads than cores, because they're not competing for CPU — they're competing for the file descriptor/socket and for whatever's on the other end. This is where Little's Law (λ × W) is the right tool, not "count the cores."

Mixing these up is a classic mistake: sizing a CPU-bound pool with Little's Law gives you a number way too large (you'll thrash the CPU with context switches), and sizing an I/O-bound pool by core count gives you a number way too small (you'll leave capacity on the table while threads sit idle waiting on the network).

**Where the queue actually lives.** Every pool has an implicit queue in front of it — the set of tasks that arrived and are waiting for a slot to free up. That queue is doing real work: it's absorbing burstiness so momentary spikes don't get rejected outright. But an unbounded queue in front of a pool is a latency time bomb — same shape as the M/M/1 curve from Lesson 3, and it will happily accept far more work than the pool (or the thing behind the pool) can actually drain, silently piling up latency until something times out. This is why production pools should almost always have a **bounded queue with a fast rejection (backpressure)** rather than accepting infinite waiters — see the flowchart below.

**Downstream capacity is the real ceiling.** The most common failure in pool sizing isn't sizing the pool wrong in isolation — it's sizing the pool without asking what's on the other side of it. A connection pool of 500 talking to a database that can comfortably serve 50 concurrent queries doesn't give you 500 connections' worth of throughput. It gives you 50 connections' worth of throughput and 450 connections' worth of contention, context-switching, and lock waiting on the database side. The pool didn't fix anything — it exported the queueing problem to a system that's worse equipped to show it to you (a saturated database usually just gets slower everywhere, with no local visibility into "the app's pool is oversized").

```mermaid
flowchart TD
    A[Request arrives] --> B{Pool slot free?}
    B -->|Yes| C[Acquire slot, do work for W seconds]
    C --> D[Release slot]
    B -->|No| E{Queue has room?}
    E -->|Yes, under bound| F[Wait in queue for a slot]
    F --> B
    E -->|No, queue full| G[Reject fast: backpressure]
```
**A bounded queue plus fast rejection beats an unbounded queue plus silent latency growth.**

> **Common misconception:** "If requests are timing out or getting connection-pool-exhausted errors, the pool is too small — make it bigger." Sometimes true. But if the pool is already sized above what Little's Law says you need for your actual sustained throughput, the real bottleneck is downstream (the database, a rate-limited API) — and growing the pool further just moves the queue from a place you can see (pool wait time, a clear metric) to a place you can't (database lock contention, connection churn), often making the underlying slowness worse while erasing your visibility into it.

## The workflow (copy this)

1. **Identify what the pool gates.** Threads doing CPU work? Connections to a specific downstream (DB, cache, external API)? Be specific — "the pool" is meaningless without naming what's on the other end.
2. **Get your target throughput λ.** Requests/sec this pool must sustain at peak, from your capacity sizing (Lesson 5) — not average, peak.
3. **Get your per-task hold time W.** How long does one task actually occupy a slot? Measure it (p50 or better, mean of the actual holding duration) — don't guess. For a DB connection pool, this is query execution time, not full request time, unless the connection is held for the whole request.
4. **Classify the work.** CPU-bound → start from core count. I/O-bound → start from λ × W.
5. **Compute the base number.** `pool_size ≈ λ × W` for I/O-bound, or `pool_size ≈ cores (+1)` for CPU-bound.
6. **Apply headroom.** Multiply by 1.5–3x depending on burstiness, unless you have a good reason not to (e.g., a hard downstream cap).
7. **Check the downstream ceiling.** Does the thing on the other side of this pool actually support pool_size concurrent operations without itself saturating? If not, your pool's real cap is the downstream's cap, not your arithmetic.
8. **Add a bounded queue with a rejection policy**, not an unbounded one. Decide: reject fast (fail the caller now) or shed to a fallback.
9. **State your numbers and assumptions out loud** — this is the artifact people remember from the meeting.

## Produce the artifact

Do the arithmetic for a real-shaped scenario. Write it exactly like this:

> **Order-service database pool.**
> - Target sustained throughput: λ = 400 requests/sec (peak, from sizing)
> - Measured DB query hold time: W = 20ms = 0.02s
> - Base pool size (Little's Law): 400 × 0.02 = **8 connections**
> - Work type: I/O-bound (waiting on network + DB), so Little's Law applies directly, not core count
> - Headroom factor: 2x for burst absorption → **16 connections**
> - Downstream check: DB is provisioned for up to 100 concurrent connections across all services; this service's 16 is a reasonable share alongside 4 other services — OK
> - Queue policy: bounded queue of 32 waiters, 50ms max wait, then reject with a 503 (fail fast, let the caller retry or degrade)
> - Stated assumption: hold time W is measured under normal load; under a slow-query incident W could 5-10x, which would blow this budget — that's a monitoring/alerting problem, not a sizing problem, and it's exactly what utilization headroom (Lesson 3) is meant to absorb

Now do your own: pick a pool from a system you actually work on (an HTTP client pool, a worker thread pool, a DB pool), and produce these same six numbers with your own measured or estimated W and λ. If you don't have real numbers, say so and use a labeled estimate — the discipline is in showing the arithmetic, not in having perfect data.

## Pitfalls

- **Sizing CPU-bound pools with Little's Law.** You'll get a number in the hundreds for something that should be `cores + 1`. More CPU-bound threads than cores just adds context-switching overhead with zero throughput gain.
- **Sizing I/O-bound pools by "a number that felt safe."** This is how you end up with a 200-thread pool for a service that needed 12, discovered only when the downstream database falls over under load nobody meant to send it.
- **Treating "connection pool exhausted" errors as proof the pool is too small.** Check the downstream ceiling first. A bigger pool in front of a saturated database makes the database more saturated, not less.
- **Unbounded queues in front of a pool.** This silently converts a capacity problem into a latency problem — the pool never rejects anything, it just makes everyone wait longer and longer, until timeouts fire in a way that's much harder to diagnose than a clean rejection would have been.
- **Confusing hold time W with total request latency.** If a request does other work (serialization, business logic, a call to a different service) before or after touching this pool, W is only the portion where the pool slot is actually held — not the whole request.
- **Ignoring burst headroom entirely** and sizing exactly at λ × W. That's ρ = 1 — the top of the hockey stick from Lesson 3. Any variance in arrival rate or hold time pushes you straight into queueing collapse.
- **Forgetting that pool sizing is per-instance.** If you run 10 instances of a service, each with a 16-connection DB pool, your database sees up to 160 connections from this one service, not 16. Multiply before you check the downstream ceiling.

## Terms used

- **Thread pool** — a fixed (or bounded) set of worker threads that execute tasks; a task waits if all threads are busy.
- **Connection pool** — a fixed (or bounded) set of pre-established connections (to a database, cache, or external service) that requests borrow and return.
- **Pool exhaustion** — the state where every slot in a pool is occupied and new tasks must wait or be rejected.
- **CPU-bound** — work whose duration is dominated by actual computation (a core is busy the whole time).
- **I/O-bound** — work whose duration is dominated by waiting on something external (network, disk); the core is mostly idle.
- **Backpressure** — deliberately rejecting or slowing incoming work once a system nears capacity, instead of silently accepting more than it can handle.
- **Bounded queue** — a queue with a maximum size, past which new arrivals are rejected instead of waiting indefinitely.
- **Headroom factor** — a multiplier applied above the bare Little's Law minimum to absorb burstiness without queueing collapse.

## Going deeper

- Little's Law (Lesson 2) is the entire mathematical foundation here — if λ × W feels unfamiliar, go back before continuing.
- The utilization hockey stick (Lesson 3) explains *why* headroom is non-negotiable: sizing at exactly λ × W is sizing at ρ = 1.
- Lesson 7 (load test interpretation) will show you how to validate a pool-sizing decision empirically instead of purely by formula — the load test is where you find out if your W estimate was honest.
- Real-world pool implementations (e.g., HikariCP's documentation, or Java's `ThreadPoolExecutor` docs) encode much of this folk wisdom directly — "pool size = cores + 1" for CPU-bound work is a widely repeated rule of thumb, not something this lesson invented.

## Check yourself

1. A service needs to sustain 150 requests/sec, and each request holds a downstream API connection for 40ms. What's the base pool size from Little's Law, before headroom?
2. Why does sizing a CPU-bound thread pool with Little's Law tend to produce a number that's too large?
3. Your connection pool is maxed out and requests are timing out waiting for a slot. Name two different root causes this symptom could have, and how you'd tell them apart.
4. Why is an unbounded queue in front of a pool worse than a bounded one with fast rejection, even though the unbounded queue "never loses a request"?
5. You have 8 service instances, each configured with a 20-connection database pool. What's the actual peak connection count the database needs to support, and why does this matter when you're setting the pool number on a single instance?

<details>
<summary>Answers</summary>

1. pool_size ≈ λ × W = 150 × 0.04 = **6 connections** (before headroom).
2. Because CPU-bound threads are actually consuming a core for their entire hold time — you can't usefully run more of them concurrently than you have cores; Little's Law assumes slots are being "held" in a way that doesn't imply full-time resource contention, which is true for I/O waits but not CPU work. Extra CPU-bound threads beyond core count just add context-switching overhead without adding throughput.
3. (a) The pool is genuinely undersized relative to sustained throughput and hold time — check via λ × W against the configured pool size. (b) The pool is adequately sized but the downstream (database, external API) is saturated, so hold time W has silently grown far past its measured baseline, making even a correctly-sized pool insufficient. Tell them apart by checking whether W (measured live) matches your original sizing assumption — if W has ballooned, the problem is downstream, not the pool.
4. An unbounded queue never tells the caller "no" — it just makes them wait, and wait time compounds as the queue grows, following the same shape as the utilization hockey stick. By the time a caller gives up (timeout), they've already consumed a slot in the request pipeline for the full wait, and the failure is invisible until it cascades. A bounded queue with fast rejection fails immediately and cheaply, preserving the caller's ability to retry, degrade, or shed load — and it keeps the failure visible as a clear rejection metric instead of a vague slowness.
5. 8 × 20 = 160 concurrent connections at peak, if all instances hit peak simultaneously. This matters because the downstream ceiling check (Lesson 6 workflow step 7) has to be done against the fleet-wide total, not the per-instance number — a database provisioned for 100 connections cannot support 8 instances each independently configured for 20.

</details>

## TL;DR

A pool is Little's Law with a hard cap: `pool_size ≈ (λ × W) × headroom_factor` for I/O-bound work, or roughly `cores + 1` for CPU-bound work — these are different rules for different reasons, and mixing them up gives you a pool that's wildly too big or too small. Always check the downstream ceiling: a pool bigger than what's behind it can support just moves the queue somewhere you can't see it, usually making things worse. Put a bounded queue with fast rejection in front of the pool, not an unbounded one — visible, fast failure beats invisible, compounding latency every time.
