# Lesson 6 — Macro-Benchmarks, the Noise Floor, and Statistical Honesty

> **The symphony test**: tuning one instrument is meaningless if the concert hall is too noisy to hear the difference — and if the whole orchestra still takes the same amount of time to play the piece.

**Tier:** Intermediate  ·  **Lesson handle:** A before/after macro-benchmark report with full distributions for both versions, an explicit noise floor for the environment, and a written verdict — including the phrase "no detectable change" when that is the honest answer.

---

## Intuition

Imagine you are a conductor preparing a symphony orchestra for a recording session. You have spent the last week working with the second violinist in section four, shaving eight milliseconds off her bow-change on measure 47. You are proud of this. It took real skill. You go into the studio, run the full piece, and listen back.

It sounds exactly the same.

Not because your work was wrong. Because her contribution to the total runtime of the symphony is a fraction of a percent. The hall itself adds 40 milliseconds of reverb on every note. The kettle drums dominate every climax. The recording engineer's outboard compressor adds latency that swamps everything you fixed. Your improvement was real — at the micro level. But at the macro level — the level a listener actually experiences — it was below the noise floor of the environment, and it was swamped by every other instrument playing at the same time.

This is the trap that waits at rung 6 for every engineer who has mastered micro-benchmarking. You learn to measure one tight loop with statistical care. You apply the lessons from rung 5 — warm-up, harness discipline, dead-code elimination. You get a number that says your function is 12% faster. You ship it. Nothing moves on the dashboard.

The move from micro to macro is not just a change in scope. It is a change in what the measurement is allowed to mean. A micro-benchmark measures an operation in isolation. A macro-benchmark asks: does a user-visible outcome arrive faster? Those are different questions, and only one of them matters to anyone outside the team.

The second problem is the concert hall itself. Your laptop, your CI runner, your cloud VM — they are not quiet recording studios. They are noisy concert halls where the background hum of the operating system, power management firmware, other processes, memory bandwidth contention, and thermal throttling all contribute to run-to-run variance. An improvement smaller than that variance cannot be claimed. It is not yours. It belongs to luck.

This lesson teaches you to measure the whole operation end-to-end, to establish the noise floor of your environment before you start comparing anything, and to compare distributions — not cherry-picked single numbers — so that when you declare something faster, you actually mean it.

---

## What's actually happening

### Macro-benchmark — a whole realistic operation, end to end

A macro-benchmark measures something a user could plausibly feel. Not "how long does the JSON parser's inner loop take on a 1 KB input." Instead: "how long does a full HTTP request round-trip take, from the moment the client sends bytes to the moment the last byte of the response arrives, under a request payload representative of real traffic."

The defining characteristic is that the operation is end-to-end and realistic. End-to-end means every layer is included — serialization, network stack (or at least the loopback socket), business logic, database query, response serialization, the works. Realistic means the inputs are drawn from actual production traffic shapes, not artificially simplified toy inputs that happen to hit the fast path every time.

Why does this matter? Because every layer that is excluded from the measurement is a layer whose cost you are ignoring. If you micro-benchmark only the CPU-hot path and find a 20% win, but that path is only called once per request and each request also makes three database round-trips, a filesystem stat, and two memory allocations you did not measure — then your 20% win on the hot path might move the total request latency by half a percent or less.

A macro-benchmark does not tell you why something is slow. That is the profiler's job. A macro-benchmark tells you whether your change made something meaningfully faster. The workflow is: profiler to find where to look, then macro-benchmark to confirm that your fix actually helped at the level that matters.

The practical definition of "realistic" deserves more attention. A realistic operation uses:

- **Representative inputs.** If your production requests have a median payload of 8 KB and a tail payload of 400 KB, your macro-benchmark inputs should reflect that distribution, not just the median. A fix that speeds up the 8 KB path and regresses the 400 KB path might look like a win on the median while quietly hurting the p99.
- **Representative state.** If the real system has a warm cache, do not cold-start the benchmark every run. If the real system has a warm connection pool, open those connections before you start timing. If the real system is cold on first request (like a lambda), then model that too.
- **Realistic concurrency.** If the real system handles 50 concurrent requests, running a single-threaded sequential benchmark hides every contention effect — lock waits, connection pool exhaustion, cache thrashing under load. At rung 6 we are not yet doing full load testing (that is rung 8), but even a macro-benchmark for a server should run a small representative concurrency level.

### Why micro wins evaporate at macro — the seed of Amdahl

You do not need to know the formal statement of Amdahl's law yet (that is rung 9). But the intuition belongs here, because it is the reason macro-benchmarks exist.

Every program is a collection of phases. Call them A, B, C, D, E. Your profiler showed you that phase C was slow, so you optimized it. You made phase C twice as fast.

Now ask: what fraction of total wall-clock time did phase C consume in the first place?

If phase C was 50% of total time, making it twice as fast cuts total time by 25%. That is a meaningful macro win.

If phase C was 10% of total time, making it twice as fast cuts total time by 5%. Still useful, but much smaller than the micro number suggested.

If phase C was 2% of total time, making it twice as fast cuts total time by 1%. On most systems, 1% is below the run-to-run noise floor. Your macro-benchmark will report "no detectable change."

The micro-benchmark was not lying. Phase C really is faster. But the macro measurement captures what a user experiences, and the user does not know or care about phase C in isolation. When a micro win appears to evaporate at the macro level, the usual culprit is not measurement error — it is that the optimized code was not the bottleneck for the total operation.

This is why you should always sanity-check a planned optimization before writing code: look at the profiler output and ask what fraction of total time the target phase occupies. If it is a small fraction, a large relative speedup on that phase will translate to a small absolute speedup on the whole thing. A macro-benchmark confirms this math with real numbers.

### The noise floor — every environment has run-to-run variance

The noise floor of an environment is the run-to-run variance of a measurement when nothing has changed. You run the same benchmark, on the same code, back to back, multiple times. The numbers differ. That difference is the noise floor.

Sources of noise are everywhere:

- **CPU frequency scaling.** Modern processors adjust their clock speed based on thermal state, power policy, and utilization. A core that started at its base frequency may boost for the first few seconds, then throttle when it heats up. The same code running at different clock speeds produces different wall-clock times.
- **Turbo boost.** Turbo boost is aggressive frequency scaling that kicks in for short bursts. A benchmark that completes in under a second may catch the boost on one run and miss it on another, producing results that differ by 10–20% with zero code change.
- **OS scheduling.** The OS scheduler migrates threads between cores, shares time slices with background processes, and triggers timer interrupts. These are small individually but can accumulate, especially on short benchmarks.
- **Memory bandwidth contention.** Other processes writing to memory interfere with your process's cache behavior. A background indexer or browser can dramatically affect memory-intensive benchmarks.
- **Garbage collection.** In runtimes with a GC, a collection can fire mid-benchmark on one run and not on another, producing a multi-millisecond spike that is entirely unrelated to your code change.
- **Disk and network.** If your macro-benchmark touches disk or network — even on loopback — those systems have their own scheduling and buffering behavior.

The critical discipline is this: **measure the noise floor before you compare anything.** Run the same code ten times, collect all ten numbers, and observe the spread. That spread is the ruler you are using. If your improvement is smaller than the ruler's own imprecision, you cannot claim the improvement.

This sounds obvious stated plainly, but it is violated constantly in practice. Engineers run before once, run after once, see a difference, and ship. The difference is real. It is also indistinguishable from the noise that would appear on two consecutive runs of before. Claiming it is a win erodes trust: the next release regresses it, the one after restores it, and the "improvement" flickers back and forth while the actual code changes in unrelated directions.

### Quieting the environment

You cannot eliminate noise entirely, but you can reduce it enough to widen the gap between noise and signal. The goal is to push the noise floor as low as possible so that real improvements can clear it.

**Frequency scaling and turbo.** On Linux, the standard approach is to set the CPU governor to "performance" mode, which holds the clock at a fixed frequency rather than letting firmware bounce it around. Disabling turbo boost is complementary — it removes the burst behavior that makes short benchmarks unpredictable. On Windows, the "High performance" power plan does some of this. On cloud VMs you typically cannot do either — more on that shortly.

**Kill background load.** Before a benchmark run, close applications that consume CPU or disk: browsers, IDEs, sync tools, antivirus scans, system update services. On Linux you can use taskset or cpuset to assign your benchmark to specific cores and prevent the OS from scheduling other processes there. This is core isolation — you are reserving a subset of physical cores exclusively for the benchmark, leaving the rest for the OS and background processes.

**Warm the system before timing.** Run several un-timed warm-up iterations to reach steady state: caches warm, JIT tiers compiled, connection pools open, OS file buffers populated. Only then start recording. This is the same warm-up discipline from rung 5, but now it applies to the full end-to-end operation.

**Use wall-clock time carefully.** For macro-benchmarks, wall-clock time is usually what you want — it is what a user experiences. But be aware that wall-clock time includes everything the OS does during your process's execution. CPU time (the sum of time your process was actually scheduled) is less affected by some noise sources but misses real-world wait time like I/O.

**Cloud VMs deserve special acknowledgment.** On a shared cloud VM, you are a noisy neighbor to other tenants, and they are a noisy neighbor to you. Hypervisor scheduling adds jitter. Memory balloon drivers can suddenly reclaim RAM. Network virtualization adds latency variability. None of this is under your control. Benchmarking on a cloud VM is not invalid — production often runs there, so measuring on it is realistic. But you must acknowledge that the noise floor is higher, and you must run more iterations to compensate. A benchmark that needs 30 runs to clear the noise floor on a quiet dedicated machine might need 100 runs on a busy cloud VM. Treat cloud benchmark numbers with wider error bars, and never claim sub-percent wins from a cloud runner.

**Record environment metadata.** Every benchmark report should include: hardware model, CPU model and core count, OS and kernel version, runtime version, what quieting steps were applied (governor setting, turbo status, isolation). Without this metadata, a number is uninterpretable — someone reading it six months later cannot know whether the noise floor was 2% or 20%.

### Comparing distributions, not single numbers

Once you have quieted the environment and decided how many runs to collect, the temptation is to average the before runs, average the after runs, subtract, and report a percentage. Resist this.

A single mean hides the shape of the distribution. If before has a median of 100 ms but a long right tail — occasional 400 ms runs from GC or scheduling — and after has a slightly better median but an even longer tail, comparing means makes after look better when the tail behavior (which often matters most for user experience) got worse.

The right move is to collect the full distribution and look at it. For practical macro-benchmarking, this means:

- **Report multiple percentiles**: minimum, p25, p50 (median), p75, p95, p99, maximum. The minimum is often a useful proxy for "best achievable on this hardware." The p99 tells you about tail behavior. The gap between p50 and p99 tells you about variance.
- **Plot or visually inspect the histograms** if your tooling supports it. A histogram of 50 runs immediately reveals bimodal distributions (two distinct clusters of times, suggesting the benchmark is hitting two different code paths or thermal states), long tails, or outlier runs.
- **Look for overlap.** If the before distribution spans 95–115 ms and the after distribution spans 92–112 ms, those distributions heavily overlap. The after numbers are slightly lower on average, but any individual after run could be slower than any individual before run. That overlap is a warning that you are in noise territory.
- **Look for separation.** If the before distribution spans 95–115 ms and the after distribution spans 70–85 ms, those distributions do not overlap at all. Every after run is faster than every before run. That is a convincing improvement even without formal statistics.

```json
{
  "operation": "POST /api/process-order",
  "before": { "p50": 112, "p95": 210, "p99": 340, "unit": "ms", "n": 30 },
  "after":  { "p50": 88,  "p95": 165, "p99": 260, "unit": "ms", "n": 30 },
  "noise_floor_pct": 3.5
}
```

*The shape of a macro-benchmark comparison record — percentiles for both versions plus the measured noise floor, not two bare means.*

### A qualitative nod to significance testing

Statistical significance testing is a formal method for quantifying whether two distributions are distinguishable beyond the noise. The mechanics of specific tests — how to compute t-statistics, when to use Wilcoxon rank-sum, what p-values mean and do not mean — are outside the scope of this lesson. They require their own careful treatment to avoid misuse.

What belongs here is the concept: "faster" is a statistical statement. When you claim your change is faster, you are claiming that the difference you observed is larger than what chance alone would produce given the variance in your measurements. The wider the distributions, the more runs you need to make a claim with confidence. The more your distributions overlap, the weaker your claim.

Many engineers avoid significance testing entirely by leaning on a cruder but robust heuristic: if the p50 of after is lower than the p10 of before, and vice versa — if after's 10th-fastest run is still slower than before's 50th — the distributions separate cleanly enough to trust without formal statistics. If the distributions overlap substantially, the honest statement is "no detectable change."

That phrase — "no detectable change" — is not a failure. It is the correct, honest, trust-building result. It means your measurement system was rigorous enough to know the difference between a real win and noise. Engineers who always find improvements, regardless of what the code does, are not doing measurements — they are doing storytelling.

---

## The workflow (copy this)

**Step 1 — Define the realistic end-to-end operation.**
Write down, in one sentence, what a user does that you are measuring. "A complete HTTP POST to /api/process-order, including auth middleware, database write, and response serialization, with a representative 4 KB JSON body." This sentence is the definition of your macro-benchmark. It must be specific enough that two people running it independently would measure the same thing.

**Step 2 — Quiet the environment as much as possible.**
On a dedicated machine: set the CPU governor to performance mode, disable turbo boost, close background applications, consider core isolation. Record what you did. On a cloud VM: acknowledge the limitations, plan for more runs, document the instance type and time-of-day. Do not pretend a noisy environment is quiet.

**Step 3 — Measure the run-to-run noise floor first.**
Before changing any code, run the existing version of the benchmark at least 10 times (20–30 is better). Record all timing values. Compute the spread: the range from minimum to maximum, and the standard deviation or interquartile range. This spread is your noise floor. Write it down. Any improvement claim must exceed it.

**Step 4 — Run before many times.**
Now run the before version of the code the same number of times you plan to run after. Record every measurement, not just the mean. If you plan to run after 30 times, run before 30 times. Asymmetric sample sizes complicate comparison.

**Step 5 — Make your change and run after the same number of times.**
Apply your optimization. Run the benchmark the same number of times under the same conditions. Record every measurement.

**Step 6 — Compare distributions, not means.**
Compute and record: minimum, p25, p50, p75, p95, p99, maximum for both before and after. Look at the overlap. Ask: do the distributions separate clearly? Does every after value beat most before values, or do they interleave completely?

**Step 7 — Apply the noise floor test.**
Is the difference between the before p50 and after p50 larger than the noise floor you measured in step 3? If yes, you have a candidate win. If no, report "no detectable change" and move on. Do not hunt for a statistical framing that makes the win appear — if it is below the noise floor, it is not yours to claim.

**Step 8 — Write the verdict in plain English.**
"After change X, the p50 latency of the full order-processing request dropped from 112 ms to 88 ms, a 21% improvement. The noise floor for this environment is approximately ±4 ms (±3.5%). The distributions do not overlap above p25. This improvement is detectable and consistent." Or: "After change X, the p50 latency shifted from 112 ms to 109 ms. The noise floor is ±8 ms. The distributions overlap substantially. No detectable change."

---

## Produce the artifact

```
MACRO-BENCHMARK REPORT
======================

Operation (one sentence, user-visible, end-to-end):
  e.g. "Full HTTP POST /api/process-order with 4 KB JSON body, warm
       connection pool, warm auth cache, measured wall-clock at client."

Change under test:
  e.g. "Replace synchronous DB write with batched write queue (PR #412)"

Environment:
  Hardware:     e.g. Dell XPS 15 / Intel Core i7-12700H / 16 GB RAM
  OS / kernel:  e.g. Ubuntu 22.04 / kernel 6.5.0
  Runtime:      e.g. Node.js 20.11.0 / JVM 21.0.2 / Go 1.22.1
  Quieting steps applied:
    [ ] CPU governor set to performance mode
    [ ] Turbo boost disabled
    [ ] Background applications closed
    [ ] Core isolation applied (cores N-M reserved)
    [ ] Cloud VM — limitations acknowledged (instance type: ___)
  Warm-up runs:   N (untimed, to reach steady state)
  Timed runs each: N

NOISE FLOOR (same code, two consecutive sets of N runs)
  Set A times (ms): [list all values]
  Set B times (ms): [list all values]
  Observed spread (max - min across both sets): ___ ms
  Interquartile range or std dev: ___
  Noise floor verdict: "Improvements below ___ ms (___%) are below noise."

BEFORE DISTRIBUTION (N runs)
  All values (ms): [list all values]
  min:  ___    p25: ___    p50: ___
  p75:  ___    p95: ___    p99: ___    max: ___

AFTER DISTRIBUTION (N runs)
  All values (ms): [list all values]
  min:  ___    p25: ___    p50: ___
  p75:  ___    p95: ___    p99: ___    max: ___

COMPARISON
  p50 delta:  ___ ms (___ %)
  p95 delta:  ___ ms (___ %)
  Distribution overlap: [none / partial / substantial]
  Exceeds noise floor:  [yes / no]

VERDICT (circle one, then explain in plain English)
  [ ] Confirmed improvement — distributions separate beyond noise floor.
  [ ] No detectable change  — delta is within noise floor.
  [ ] Regression            — after is slower beyond noise floor.
  [ ] Inconclusive          — more runs needed, or environment too noisy.

Plain-English verdict:
  "After [change], the p50 latency [dropped from X to Y / did not change
  detectably / increased from X to Y]. The noise floor for this environment
  is approximately ±Z ms (±Z%). [The distributions do not overlap / overlap
  substantially]. [Improvement is real and consistent / No detectable
  change — do not count this as a win]."
```

Fill every field. Leave no field blank. If you cannot fill a field, that is information: it tells you what you need to go back and measure.

The most important field is the plain-English verdict, and the most important two words in it are "no detectable change." An engineer who can write those words when they are true has learned the hardest discipline in performance work.

---

## Pitfalls

**Pitfall 1: Claiming a sub-noise win**
The tell: you ran before and after, the after mean is 3% lower, and you report a 3% improvement — but you never measured the noise floor and your environment's run-to-run variance is routinely 5–8%.
Fix: always measure the noise floor before comparing anything. If the delta is smaller than the noise floor, the verdict is "no detectable change," full stop. Report it as such. If stakeholders push back, explain that claiming an undetectable improvement erodes trust in all future measurements.

**Pitfall 2: Comparing single runs**
The tell: "I ran it before, got 114 ms. I ran it after, got 98 ms. That's a 14% win." One data point per version is not a benchmark; it is a coin flip. The 114 and the 98 could both be within normal variance of a true mean of 106 ms.
Fix: always collect multiple runs. For macro-benchmarks, ten runs is a bare minimum; twenty to thirty is better. The cost of a few extra benchmark runs is trivial compared to the cost of shipping a change that does nothing (or worse, regresses).

**Pitfall 3: Benchmarking on a noisy cloud VM without acknowledging it**
The tell: your CI benchmark runner is a shared cloud instance, your results bounce ±15% run to run, and you are claiming improvements smaller than that.
Fix: either move the benchmark to dedicated hardware for measurement (even a single long-lived EC2 metal instance or a quiet workstation), or explicitly expand your noise floor estimate and require a larger effect size to claim a win. If you benchmark on cloud and do not acknowledge the noise, every result is misleading.

**Pitfall 4: Extrapolating a micro win to the macro level**
The tell: "We sped up the parser by 30% in micro-benchmarks, so our API must be 30% faster." The parser might be 5% of the API's total time.
Fix: always run the macro-benchmark to confirm. The micro-benchmark told you where to look and confirmed the change is locally correct; only the macro-benchmark can tell you whether the user-visible outcome improved. The two numbers will often differ by an order of magnitude.

**Pitfall 5: Forgetting to warm up before timing**
The tell: your first few macro-benchmark runs are noticeably slower than the rest, and you included them in the before/after comparison. Those slow runs inflated the before distribution and made the improvement look larger.
Fix: always run a fixed number of warm-up iterations — enough to reach steady state — before starting to record times. Discard the warm-up data entirely. The number of warm-up iterations depends on your system: a JIT-compiled runtime may need dozens; a natively compiled program with a warm cache may need only two or three. When in doubt, run ten and throw them away.

**Pitfall 6: Cherry-picking the best run**
The tell: after a disappointing set of results, you run the benchmark five more times and report only the one that looked best. Or you report the minimum time as representative of "what the code can do."
Fix: commit to the run count before you start, and report all runs. The minimum time is a legitimate data point — it represents best-case behavior on this hardware — but it must be reported alongside the rest of the distribution, not as the headline number. Cherry-picking is not benchmarking; it is advocacy dressed as measurement.

---

## Terms used

- **Macro-benchmark**: A benchmark that measures a complete, user-visible operation end-to-end — full request, full parse, full job — rather than an isolated function in a tight loop. The defining criterion is that the operation being timed is something a user could plausibly feel.

- **Noise floor**: The run-to-run variance of a measurement when nothing has changed. It is the irreducible background hum of the environment — OS scheduling, thermal variation, GC, memory bandwidth contention. Any claimed improvement must be larger than the noise floor to be credible.

- **Variance**: The spread in a set of measurements. High variance means the numbers bounce around a lot even when nothing changes; low variance means repeated runs cluster tightly. Variance sets the resolution of your measurement instrument.

- **Distribution**: The full set of values collected across all benchmark runs, described by percentiles and shape rather than collapsed to a single mean. Comparing distributions (before vs. after) is the correct unit of comparison in benchmarking.

- **Frequency scaling / turbo**: CPU hardware features that adjust the clock speed dynamically based on thermal state and power budget. They introduce run-to-run variance because the same code can execute at different speeds on different runs. Disabling them (setting governor to performance mode, disabling turbo) is a standard environment-quieting step.

- **Noisy neighbor**: In shared infrastructure (cloud VMs, shared CI runners), other tenants consuming CPU, memory bandwidth, or I/O introduce unpredictable variance into your measurements. You cannot control or predict it, so you must account for it with wider noise floor estimates and more runs.

- **Core isolation**: The practice of reserving a subset of physical CPU cores exclusively for the benchmark process, preventing the OS from scheduling other work on those cores. Reduces OS-scheduling variance. Typically achieved via cpuset or taskset on Linux.

- **Statistical significance**: A formal property of a comparison between two distributions — the degree to which the observed difference is unlikely to have arisen by chance given the variance in the data. A shorthand without formal statistics: if the distributions do not overlap, the difference is practically significant; if they overlap substantially, it is not.

- **Steady state**: The operating mode a system reaches after warm-up, when caches are populated, JIT compilation is complete, and connection pools are open. Benchmark measurements taken before steady state are artificially slow and should be discarded.

- **Wall-clock time**: Elapsed real-world time from start to end of an operation, including all waiting (I/O, scheduling delays, lock waits). Contrasted with CPU time, which only counts time the process was actually scheduled on a core. For macro-benchmarks measuring user-perceived latency, wall-clock time is usually the right metric.

- **Baseline**: The measurement of the current, unchanged system that serves as the reference point for comparison. In macro-benchmarking, the before distribution is the baseline.

- **Median (p50)**: The value at the 50th percentile — half the runs were faster, half were slower. A robust summary statistic less affected by outliers than the mean.

- **Percentile (p95/p99)**: The value below which a given percentage of observations fall. p95 = 95% of runs were faster than this value. Tail percentiles are important because they represent the worst-case experience for a fraction of users.

---

## Going deeper

**Read:** If the concept of Amdahl's law came up in this lesson and you want to understand the formal arithmetic — computing the exact speedup ceiling for a given fraction of optimizable work — that is the full focus of rung 9. You do not need the formula yet, but recognizing the intuition (small fractions of total time cap the possible gain) is the mental model that motivates everything in this lesson.

**Practice:** Pick a real operation in a project you work on — an HTTP endpoint, a CLI command, a data processing job. Write down the one-sentence macro-benchmark definition. Measure it ten times without changing anything. Compute the spread. You now have the noise floor for that operation. Most engineers have never done this for any operation they work on. Doing it once permanently changes how you think about performance claims.

**Practice:** Find a micro-benchmark result from rung 5 that you trust. Wrap it in a realistic macro-benchmark: add the actual surrounding operation, realistic input, and warm-up. Run both. Compare the relative improvement at micro vs. macro level. The gap between those two numbers is the most instructive lesson in this rung, and it is learned by feeling it rather than reading about it.

**Bridge to rung 7:** Once you can produce a trustworthy macro-benchmark number — with a known noise floor and an honest distribution — the natural next question is: "Can I enforce this? Can I prevent someone from shipping a change that makes this number worse?" That is the question rung 7 answers. Performance budgets and CI regression gates are built on exactly the kind of before/after distribution comparison this lesson teaches. The measurement discipline here is the prerequisite; the enforcement infrastructure is what comes next.
