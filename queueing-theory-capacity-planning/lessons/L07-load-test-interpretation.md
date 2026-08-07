# Reading a Load Test Honestly
> A load test is a lie detector, not a trophy — the number you keep is where the curve bends, not where it peaks.

**Tier:** 7/10 - Load Test Interpretation | **Lesson handle:** `load-test-interpretation`

## Intuition

You've run the load test. The dashboard says "12,400 requests per second, sustained." Someone screenshots it and puts it in a slide. That number is now load-bearing for a capacity decision, and it might be fiction.

Not because anyone lied. Because a load test answers a very specific question — "what happened to the requests my generator successfully sent, under the exact conditions I set up" — and it is astonishingly easy to run a test that answers a different question than the one you think you asked. The generator can lie to you by design (closed-loop testing hides the pain). The result can lie to you by omission (cold caches, no warm-up, unrealistic payloads). And the summary number can lie to you by construction (peak throughput is not capacity; it's the point right before the system started refusing work).

Everything from rungs 1 through 6 — rates, Little's Law, the utilization hockey stick, tail latency, back-of-envelope math, pool sizing — was the theory you'd use to *predict* system behavior. A load test is where you go check whether the system agrees with the theory. But the check itself has failure modes, and this lesson is about knowing them well enough to read a load-test report the way a skeptic reads a clinical trial: what was the protocol, what was actually measured, and what does the headline number quietly leave out.

## What's actually happening

### The throughput-latency curve has three regions, and only one of them is useful

Every load test worth trusting isn't a single number — it's a curve. You ramp offered load (requests/sec you're *attempting* to send) up step by step, and at each step you measure two things: the throughput the system actually delivered, and the latency distribution at that throughput. Plot delivered throughput against latency and you get the shape rung 3 predicted:

```mermaid
flowchart LR
    A["Linear region<br/>ρ low, latency ≈ flat<br/>throughput ≈ offered load"] --> B["The knee<br/>ρ ~70-85%<br/>latency starts climbing"]
    B --> C["Saturation<br/>ρ → 1<br/>latency explodes,<br/>throughput flattens or drops"]
```
**Three regions of one curve — capacity lives at the knee, not at the flat top.**

In the linear region, the system is under-loaded: adding offered load adds roughly the same amount of delivered throughput, and latency barely moves. This is rung 3's low-ρ world — there's slack, queues stay short, service time dominates.

At the knee, utilization is climbing into the 70-85% range from rung 3, and the M/M/1-style wait-time curve starts bending upward. This is the region you actually care about, because it's where the system transitions from "has headroom" to "is spending that headroom on latency."

Past the knee, into saturation, two things can happen and both are bad. Either throughput keeps climbing a little while latency goes vertical (the system is technically still accepting more work, but every request is paying queueing delay that dwarfs service time), or throughput actually *drops* — because retries pile on load, connection pools exhaust, timeouts start firing and clients resend, and the system is now doing wasted work on top of real work. That second case is why some load-test curves look like a hockey stick that bends over backward at the top. It looks like the system got *faster*, but read the y-axis — that's throughput collapsing, not improving.

> **Common misconception:** "The load test found our max throughput was 12,000 RPS, so that's our capacity." The peak of the curve is the *last point before the system started failing*, often already deep in unacceptable latency or already shedding retried requests. Capacity is the throughput at the knee — where latency was still acceptable — not the throughput at the peak.

### Open-loop vs. closed-loop generators: one of them hides the pain

This is the single most common way a load test lies, and it's invisible unless you know to look for it.

A **closed-loop** generator works like this: it has some fixed number of virtual users (or worker threads). Each virtual user sends a request, waits for the response, and only then sends the next one. Think of it as N people in a line, each one starting their next task only after finishing the last.

An **open-loop** generator works differently: it issues new requests at a target rate (say, 500/sec) regardless of whether previous requests have finished. Think of it as new customers arriving at a fixed rate whether or not the ones ahead of them have been served.

Most real-world traffic is open-loop-ish — users, upstream services, and retries don't politely wait for your server to free up before generating the next request; the world keeps arriving at its own pace. But closed-loop is the easier tool to build, and it's what many popular load generators default to.

The problem: under a closed-loop generator, when your system slows down, the generator *automatically slows down with it*, because each virtual user can't send request N+1 until request N returns. If your server's latency goes from 50ms to 2 seconds, a 50-virtual-user closed-loop test just dropped its effective offered rate by 40x — and it will faithfully report "median latency: 2 seconds" while completely failing to report the pile of work that *should* have been sent during those 2 seconds but wasn't, because the generator was patiently waiting. This under-reporting of the true damage is the same phenomenon rung 4 named: **coordinated omission**. The measurement device is coordinating with the thing it's supposed to be catching in the act of misbehaving.

```mermaid
flowchart TD
    Q{"Generator type?"} -->|Closed-loop| R["N workers, each waits for<br/>response before next request"]
    Q -->|Open-loop| S["Requests issued at fixed rate,<br/>independent of responses"]
    R --> T["Server slows → generator<br/>automatically backs off →<br/>queueing pain hidden"]
    S --> U["Server slows → requests<br/>keep arriving → queueing<br/>pain fully visible"]
```
**Closed-loop testing quietly protects the system from the load it claims to be applying.**

An open-loop generator doesn't back off. If the server can't keep up, the queue behind the server (in the generator, in the network, wherever) actually grows, and that growth shows up in the percentiles — which is the honest answer to "what would a real, indifferent flood of traffic do to you."

The fix isn't "always use open-loop" as a blind rule — closed-loop is a legitimate model when your real traffic genuinely is bounded by a fixed number of synchronous clients (e.g., a fixed pool of internal batch workers calling you one request at a time). The fix is: **know which one you're running, and know what it hides.** If your real traffic pattern is "requests arrive whether or not the last one finished" — which is most public APIs, most user-facing services, most anything behind a load balancer — an open-loop generator (or a closed-loop one corrected for coordinated omission) is the only kind that will tell you the truth about saturation.

### Coordinated omission shows up inside tools too, not just in generator architecture

Even with an open-loop generator, there's a second, subtler version of the same bug: how you *measure* latency per request. If a worker thread is busy handling a slow request and therefore late to start the next one, and you only timestamp "start of request to end of request" for requests that actually got sent, you silently miss the requests that *should* have started but couldn't because the worker was still stuck. Their latency — which would have been huge — never enters your histogram.

The fix used by latency-aware tools (this is what "corrected" or "coordinated-omission-corrected" latency numbers mean in tool output like wrk2 or Gatling's corrected mode) is to measure latency against the *intended* send time, not the actual send time. If a request was scheduled to go out at t=100ms but didn't actually get sent until t=900ms because the generator was backed up, and then took another 50ms to complete, the corrected measurement counts that as 950ms of latency — the gap the user would have actually experienced — not 50ms.

If your load-testing tool doesn't tell you whether its reported percentiles are coordinated-omission-corrected, assume they are **not**, and assume your p99 is more optimistic than reality — sometimes dramatically so, especially right around and past the knee, which is exactly the region you're trying to characterize.

### Warm-up, cache state, and payload realism: the test has to resemble production, not just load it

A load-test result is only as honest as its setup. Three setup mistakes routinely produce numbers nobody can use:

**Skipping warm-up.** JIT-compiled runtimes, connection pools, CDN and application caches, and even OS-level page caches all start cold. The first minute of any load test is measuring cold-start behavior, not steady-state capacity. If you don't discard the warm-up window (or run it separately and exclude it from the reported numbers), your "average latency" is contaminated by a burst of one-time costs that will never recur in a long-running production process. Standard practice: run a warm-up period at moderate load, then start measuring only once throughput and latency have stabilized.

**Wrong cache state.** If production traffic gets, say, an 80% cache hit rate on a popular content path, and your load test hammers the same 50 URLs in a tight loop, you'll get close to 100% hit rate — and a rosy number that has nothing to do with what a broader, colder request mix will do to your database. Conversely, hitting purely random keys with no hit rate at all can make an otherwise-fine cache layer look like the bottleneck. The realistic load test approximates the *access pattern* — the mix of hot and cold keys — not just the request rate.

**Unrealistic payloads.** Testing a JSON API with tiny synthetic bodies when production payloads are 50x larger (or vice versa) changes which resource is the bottleneck — CPU-bound serialization, network bandwidth, or downstream storage all scale differently with payload size. Rung 5's back-of-envelope sizing already told you payload size and bandwidth matter; a load test that ignores payload realism is answering a sizing question for a system you don't actually run.

None of these are exotic gotchas — they're the ordinary reasons a load test result gets challenged in review and the challenger turns out to be right.

## The workflow (copy this)

A load test you can defend in a design review follows this shape, in order:

1. **State what traffic pattern you're approximating.** Open-loop (independent arrivals) unless you have a specific, named reason your real traffic is closed-loop (a bounded internal caller pool). Write this down before you run anything.
2. **Match the setup to production**: realistic payload sizes, realistic key/cache-hit distribution, real or representative auth/TLS overhead, same downstream dependencies (or realistic stand-ins) — not an isolated service hitting a mock that always returns instantly.
3. **Warm up, then reset your measurement window.** Run at moderate load until throughput and latency stabilize; discard that window; start the real measurement clean.
4. **Ramp offered load in steps**, holding each step long enough to reach steady state (which for a queueing system generally means several multiples of your expected residence time from Little's Law — don't hold a step for 10 seconds if your p99 residence time is 8 seconds).
5. **At every step, record the full percentile distribution** (p50/p90/p99/p99.9 — see rung 4) plus delivered throughput and error/timeout rate — not just an average.
6. **Confirm the generator/tool is coordinated-omission aware**, or explicitly note that it isn't and treat the tail numbers as a floor, not a ceiling.
7. **Plot throughput vs. latency across all steps.** Find the knee — the step where latency starts climbing measurably faster than throughput is growing.
8. **Report the knee's throughput as your per-node capacity number**, with the latency you accepted at that point stated explicitly, not the peak throughput of the run.

```mermaid
sequenceDiagram
    participant You
    participant Gen as Load Generator
    participant Sys as System Under Test
    You->>Gen: Configure open-loop, realistic payloads
    You->>Gen: Run warm-up window
    Gen->>Sys: Steady moderate load
    You->>Gen: Discard warm-up data, start measuring
    loop Each load step
        Gen->>Sys: Ramp offered rate
        Sys-->>Gen: Responses (some may queue/fail)
        Gen->>You: Throughput + full percentile distribution
    end
    You->>You: Plot throughput vs latency, find the knee
    You->>You: Report knee throughput as capacity
```
**The honest protocol: configure for realism, discard the warm-up, measure the whole curve, report the bend.**

## Produce the artifact

Take a load test you've run (or one from your team's history — a real report, not a toy). Answer these in writing, using real numbers from that test:

1. **Generator type.** Was it open-loop or closed-loop? If you don't know, find out (check the tool's docs or config — e.g., a fixed "concurrent users" setting with wait-for-response is closed-loop; a "requests per second" or "arrival rate" setting is open-loop). State the implication: if closed-loop, what pain might have been hidden?
2. **The curve, not the number.** Pull at least 3 points from the test at different offered loads (or re-run if you only have one). For each: offered load, delivered throughput, p50, p99, error rate. Identify which point is the knee.
3. **The capacity number you'd actually report**, and the latency it comes with. Contrast this explicitly with the single "peak throughput" number that would end up in a slide deck if nobody asked follow-up questions.
4. **One setup risk.** Name one way this test's setup (payload size, cache state, warm-up, dependency realism) diverges from production, and estimate — qualitatively is fine — which direction that divergence biases the result (optimistic or pessimistic).

Keep it to half a page. The goal is the habit of interrogating a report, not a polished document.

## Pitfalls

- **Reporting peak throughput as capacity.** The peak is often the last gasp before collapse, already past acceptable latency. Report the knee.
- **Not knowing your generator's loop type.** If you can't say whether your tool is open-loop or closed-loop, you can't say whether your tail latency numbers are real or an artifact of the generator backing off.
- **Trusting uncorrected percentiles from a tool that doesn't say it corrects for coordinated omission.** Assume optimism bias in the tail until proven otherwise.
- **Averaging across the ramp instead of stepping it.** A single long run at increasing load blurs the linear region into the knee into saturation — you lose the ability to see where the bend actually is. Discrete steps, held to steady state, are what let you find it.
- **Skipping warm-up, or not discarding it from the reported window.** Cold-cache and cold-JIT numbers are real, but they're a different question than steady-state capacity.
- **Unrealistic payload or cache-hit patterns.** A test that's cheaper (or more expensive) than production per-request will hit its knee at a throughput that means nothing for the real system.
- **No error/timeout tracking at each step.** A system that starts silently dropping or timing out requests near saturation can show *flat or dropping* throughput exactly where you'd expect it to climb — if you're only watching the throughput line and not the error rate, you'll misread collapse as a plateau.

## Terms used

- **Open-loop generator** — issues requests at a target rate independent of whether prior requests have completed; models arrivals that don't wait on you.
- **Closed-loop generator** — a fixed number of workers, each waiting for a response before issuing the next request; models a bounded population of synchronous callers.
- **Coordinated omission** — a measurement failing to count the latency of work that *should* have started but was delayed because the measuring mechanism (or the system) was busy; produces optimistic percentiles. First introduced in rung 4; this lesson covers it as a load-testing-tool defect specifically.
- **The knee** — the point on the throughput-latency curve where latency begins climbing measurably faster than throughput grows; the practical boundary of usable capacity, tied to the utilization range from rung 3.
- **Saturation** — the region past the knee where the system is at or near its service limit; throughput flattens or drops while latency grows sharply or without bound.
- **Warm-up window** — an initial period of load, run before measurement starts, meant to bring caches, JIT compilation, and connection pools to steady state so cold-start costs don't contaminate the reported numbers.
- **Steady state** — the condition where a load step's throughput and latency have stopped drifting and represent the system's true behavior at that offered load, as opposed to a transient still settling.

## Going deeper

- Gil Tene's talks and writing on "How NOT to Measure Latency" are the primary source for the coordinated omission concept and demonstrate it live with common tools — worth watching once to see the effect, not just read about it.
- The `wrk2` tool and Gatling's latency-correction mode are concrete examples of open-loop, coordinated-omission-aware generators; reading how they compute "corrected" latency clarifies the mechanism better than any description of it.
- Neil Gunther's USL work (rung 8) is the natural next step once you have a real throughput-latency curve in hand — the curve you found the knee on here is also the raw material for fitting σ and κ.

## Check yourself

1. Why is "peak throughput" from a load test usually the wrong number to report as capacity?
<details><summary>Answer</summary>Peak throughput is typically the last data point before the system starts failing — already at or past unacceptable latency, or already inflated/deflated by retries and timeouts. The knee (where latency starts climbing faster than throughput grows) is the boundary of genuinely usable capacity; that's the number that survives contact with production.</details>

2. A closed-loop load test reports p99 latency of 800ms during a period where the system was actually badly overloaded. Why might the real p99 experienced by real, independently-arriving traffic have been much worse?
<details><summary>Answer</summary>In a closed-loop generator, each virtual user waits for a response before sending the next request. When the system slows down, the generator automatically sends less load — it can't help it, since every worker is stuck waiting. This hides the true damage: the requests that *should* have arrived (in an open-loop, independent-arrival world) but didn't get sent because the generator throttled itself. This is coordinated omission — the tool's measurement is coordinated with the system's misbehavior, so the reported tail is optimistic.</details>

3. What does it mean for a load-testing tool to be "coordinated-omission corrected," and why does that matter specifically near the knee and in saturation?
<details><summary>Answer</summary>It means the tool measures each request's latency against its *intended* send time rather than its actual send time — so a request delayed by a busy generator/system still counts that delay as latency, instead of only timing the portion after it finally got sent. It matters most near the knee and in saturation because that's exactly where queueing delay grows and generators/workers are most likely to fall behind — an uncorrected tool will look fine right up to (and slightly past) where things are actually going wrong.</details>

4. Name two ways a load test's setup (not its generator architecture) can produce a capacity number that doesn't transfer to production.
<details><summary>Answer</summary>Any two of: skipping warm-up (measuring cold-cache/cold-JIT costs that won't recur), an unrealistic cache-hit pattern (too concentrated or too random compared to real key access), or unrealistic payload sizes (changing which resource — CPU, bandwidth, storage — is actually the bottleneck).</details>

5. You're handed a load-test report with a single number: "sustained 9,000 RPS." What three follow-up questions get you to a defensible capacity figure?
<details><summary>Answer</summary>Answers will vary, but should hit: (1) What's the full throughput-vs-latency curve — where's the knee, not just the max? (2) Was the generator open-loop or closed-loop, and is the tail latency coordinated-omission corrected? (3) Did the setup (payload size, cache-hit pattern, warm-up) resemble production closely enough for this number to transfer?</details>

## TL;DR

A load test doesn't produce one honest number — it produces a curve, and the number worth keeping is where the curve bends (the knee), not where it peaks, because past the knee you're paying latency you can't afford or measuring a collapse in disguise. Closed-loop generators quietly protect the system under test by slowing down when it does, hiding exactly the pain an open-loop, independent-arrival world would inflict — this is coordinated omission, and it can also live inside your tool's latency measurement even with a correct generator architecture. A trustworthy test states its traffic model, warms up and discards that window, matches production's payloads and cache-hit pattern, records full percentile distributions (not averages) at each step of a ramp, and reports the knee's throughput plus the latency it cost — not the peak on the chart.
