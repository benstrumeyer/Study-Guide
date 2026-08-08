# L05 — The Lies of Micro-Benchmarks: Warm-up, JIT, and Dead-Code Elimination

> **The easiest measurement is the easiest to get catastrophically wrong**: the optimizer, the JIT, and warm-up all conspire to make a naive micro-benchmark report pure fiction, and a real harness is the only reliable defense.

**Tier:** Intermediate  ·  **Lesson handle:** A micro-benchmark run through a proper harness demonstrating at least two defenses (discarded warm-up, consumed result), reporting mean and spread, with a note on what the unguarded number would have been.

---

## Intuition

Picture a professional chef. You want to know exactly how long it takes her to dice an onion — so you set a timer, hand her an onion, and watch.

The first few seconds she's awkward. Her hands are cold, her cutting board is misaligned, she's remembering which grip to use. These are the warm-up iterations. If you count them in your measurement, you are timing a bad version of her performance, not the steady-state version that will actually run in your production kitchen. A real timing rig throws away those first strokes.

Now consider a subtler trap. You set the timer again, she starts chopping — but this time you've told her you only care about the *time*, not the onion. Nobody's going to eat this onion. The chef is not irrational: after a few strokes she notices nobody is watching the bowl, her hands start going through the motions while her actual attention drifts, and the timer records a blazing fast chop. This is dead-code elimination. The optimizer in your runtime is just as perceptive as the chef. If it can prove that the result of a computation is never used downstream, it is permitted — and in fact obligated, because that is its job — to delete the entire computation. Your hand-rolled loop reports zero nanoseconds. Congratulations: you've measured nothing.

There's a third trap, subtler still. Instead of handing her a whole onion each time, you pre-peel and pre-cube the onion before the trial starts, handing her an already-diced pile. She "chops" it in a fraction of a second because the real work was done in setup. This is constant folding and loop-invariant hoisting: when you feed compile-time constants into a benchmark loop, the compiler is allowed to evaluate the entire expression at compile time and replace your loop body with a literal result. The loop runs, but it was gutted before it even started.

All three of these traps share the same character: the number you get back is real. There's no exception, no error message. The benchmark completes, prints a timing, and lies straight to your face. The only defense is knowing the mechanisms and using a harness that was built to fight them.

---

## What's Actually Happening

### Warm-up — JIT Runtimes and the Cost of Cold Code

In a JIT-compiled runtime (the JVM, .NET's CLR, JavaScript V8, and others), code does not start life as machine instructions. It starts as bytecode or an intermediate representation, and the runtime *interprets* it — executing a generic loop over instructions rather than running native CPU operations. This is correct but slow.

As iterations accumulate, the JIT's profiler identifies "hot" code — code that runs frequently enough to be worth the compilation cost. It compiles that code to native machine instructions, potentially applying aggressive optimizations along the way: inlining callees, eliminating branches, vectorizing loops, promoting values into registers. After this transition — the *warm-up period* — the code enters *steady state*: subsequent iterations run the optimized native version, and the timings stabilize.

The problem is that this transition does not happen in one clean step. For the first several dozen, or several hundred, or even several thousand iterations (depending on the runtime's thresholds, the complexity of the code, and what tiered compilation layers the runtime uses), you are measuring a mix of interpreted execution, partially-compiled code, and fully-optimized code. The resulting measurements are not drawn from the same distribution as steady-state measurements. They are almost always significantly slower, and they are systematically biased in a way that makes your code look worse under a light load than it actually performs.

The correct defense is explicit warm-up: run a meaningful number of iterations *before* you start the measurement clock. How many is "meaningful"? It depends on the runtime and the operation, which is one of the reasons hand-rolled warm-up is unreliable — you are guessing at a threshold you cannot directly observe. A real benchmark harness instruments this: it watches the measured times for convergence, extending the warm-up phase until the numbers stabilize, and only then opens the measurement window.

Even in compiled-ahead-of-time languages (C, C++, Rust, Go), a related but smaller warm-up effect exists at the hardware level: instruction caches and data caches start cold, branch predictors have no history, and the TLB may have no mappings for your working set. The first several runs through a loop incur cache miss penalties that subsequent runs do not. The effect is smaller in magnitude than JIT warm-up but is still real and can dominate results for small, fast operations.

### Dead-Code Elimination — When the Optimizer Eats Your Benchmark

Modern compilers and JIT engines perform aggressive dead-code elimination (DCE). The rule is simple: if a value is computed but never *observably* used — never written to memory, never sent to I/O, never returned from the function in a way that a caller could inspect — the computation is provably side-effect-free, and the optimizer is free to delete it.

This is not a bug. DCE is a critical optimization. In real production code, it cleans up unreachable branches, removes temporaries, and enables a cascade of further simplifications. The problem is that a benchmark loop is the canonical case where DCE bites hard. You write:

```
for i in 0..ITERATIONS:
    result = expensive_function(input)
// result is never used after the loop
```

The optimizer reasons: `result` is written on each iteration and immediately overwritten. The final value of `result` is never read. The calls to `expensive_function` have no side effects. Therefore, the entire loop body is dead. The loop may be further optimized into a counter-increment with no body, or eliminated entirely. Your benchmark measures the cost of an empty loop, which on modern hardware is a rounding error — and you report a number that looks like a miracle.

The defense is to *consume* the result in a way the optimizer cannot see through. Real benchmark harnesses provide a mechanism for this, often called a "blackhole" or a "sink." Conceptually, a blackhole is an opaque side-effecting slot: you pass the result to it, the optimizer must assume the value is read (because the blackhole's implementation is hidden from it), and therefore the computation that produced the value cannot be eliminated. You never actually use the value for anything meaningful — it's a fiction the harness maintains to keep the optimizer honest. The exact API for this mechanism varies by harness and language; check the current documentation for the harness you are using rather than relying on any specific method name or call pattern.

### Constant Folding and Loop-Invariant Hoisting

These two optimizations are closely related. Constant folding is the compiler's ability to evaluate expressions whose operands are known at compile time. If you write `x = 2 + 3`, the compiler replaces it with `x = 5` and eliminates the addition entirely. If your benchmark inputs are compile-time constants, the compiler may evaluate the entire computation at compile time, and your loop measures nothing but the cost of retrieving a precomputed result from a register.

Loop-invariant hoisting is the runtime analog: if an expression inside a loop produces the same value on every iteration (because it depends only on values that don't change within the loop), the optimizer moves it outside the loop and computes it once. If your "benchmark" loop calls a function with the same arguments every iteration and the function is pure, the optimizer may hoist the call, compute the result once, and fill the loop body with a lookup — which is orders of magnitude faster than the real operation you thought you were measuring.

The defense is to use inputs that are not compile-time constants and that vary across iterations in a way the optimizer cannot predict. Benchmark harnesses typically provide a mechanism for this too — a way to inject inputs that are opaque to the compiler but deterministic enough that the benchmark is reproducible. Reading inputs from a pre-constructed array that is populated at runtime (not at compile time) is the common pattern.

### Inlining the Operation Away

A related subtlety: aggressive inlining can change what you are measuring without your knowing. If your benchmark calls a small function, the compiler may inline it — replacing the call site with the function body. This is usually a speedup, but it opens the door for further optimizations that would not have been possible across a function call boundary (because the compiler could not see both sides simultaneously). A benchmark that measures function-call overhead, or that depends on a particular call boundary for its isolation, can be silently invalidated by inlining.

Harnesses that support inlining control (via annotations, compiler hints, or `#[inline(never)]`-style directives) let you pin this. If you need to benchmark a specific function in isolation, confirm that the harness's instrumentation is actually measuring the function call rather than a version of it that no longer exists as a distinct entity in the generated code. Again, consult current harness documentation for the specific mechanism.

### Reporting Variance, Not a Lone Mean

A single number is not a measurement. It is one sample from a distribution. If you run a benchmark once and report the result, you have no idea whether that number is representative of what you will see in production, whether it was inflated by a random OS scheduling event, whether the machine was mid-thermal-throttle, or whether you happened to catch the operation on a warm cache line. You know nothing about the shape of the distribution you are sampling.

Reporting variance — at minimum, a standard deviation alongside the mean, and ideally a histogram or at least a spread between low and high percentiles — tells you something about whether you can trust the mean. A mean of 50 nanoseconds with a standard deviation of 2 nanoseconds is a trustworthy measurement. A mean of 50 nanoseconds with a standard deviation of 30 nanoseconds means the distribution is wide, possibly bimodal, and your mean is concealing dramatic run-to-run variation that will show up as latency spikes in production.

Wide variance at the micro-benchmark level is almost always a signal that something outside your code is interfering: JIT compilation events in warm-up iterations that leaked into the measurement window, garbage collection pauses, OS timer resolution, or thermal scaling on the machine. A clean, isolated operation with proper warm-up and steady-state measurement should converge to a tight distribution. If it does not, treat the variance itself as a finding.

### Why Hand-Rolled Loops Are a Minefield — and the Real-Harness Family

A hand-rolled benchmark loop is a loop you write yourself: allocate a timer, loop N times, stop the timer, divide. This approach fails to address any of the problems above. It does not control warm-up (you have to guess). It does not provide a blackhole (you have to remember to consume results, and the compiler may optimize through your attempt). It does not vary inputs automatically. It does not detect and report outliers. It does not account for JIT compilation events. And it does not know when it has run enough iterations to produce a statistically meaningful result — you pick a number and hope.

Real benchmark harnesses exist specifically because these problems are real and because getting them right by hand is hard and tedious. The harness family includes tools such as JMH for the JVM ecosystem, Criterion for Rust, BenchmarkDotNet for .NET, and hyperfine as a command-line harness for whole-process benchmarking. Each encodes the defenses described above as first-class features: configurable warm-up phases with convergence detection, result sinks, input injection mechanisms, and statistical reporting over multiple iterations. The exact APIs, configuration formats, and feature sets differ across harnesses and evolve over time — always consult the current documentation for the tool you are using rather than relying on remembered syntax.

The common pattern across all of them: you express *what* to measure (a function, a code block, a command), and the harness takes responsibility for *how* to measure it correctly. Trusting the harness with these mechanics frees you to focus on interpreting the results.

---

## The Workflow (copy this)

Follow these steps every time you write a micro-benchmark:

1. **Reach for a real harness, don't hand-roll.** Identify the benchmark harness that is idiomatic for your language and ecosystem. Install it. Express your benchmark as the harness expects, not as a bare loop with a timer.

2. **Configure warm-up iterations explicitly.** Read the harness documentation for its warm-up configuration. Set warm-up to a level appropriate for your runtime — higher for JIT runtimes (JVM, .NET CLR, JavaScript), lower for ahead-of-time compiled languages where the effect is smaller. Let the harness manage the warm-up window; do not start the clock yourself before the harness signals ready.

3. **Consume every result via the harness's blackhole or sink.** Every value produced inside the benchmark loop — return values, computed results, intermediate accumulators — must pass through the harness's result-consumption mechanism. If the harness provides a `Blackhole.consume()` method or an equivalent, use it. If it uses a return-value pattern (the benchmark function returns the result so the harness can consume it), follow that pattern. Do not simply assign the result to a variable and move on.

4. **Feed varied, non-constant inputs.** Do not hardcode inputs as literals inside the benchmark body. Prepare an input array or a generator at setup time (outside the measurement window), and draw from it during the benchmark. Ensure the inputs are populated at runtime, not compile time, so the compiler cannot fold them. If the harness provides a parameterized input mechanism, use it.

5. **Run enough iterations for a stable distribution.** Let the harness determine iteration count if it does so automatically (many modern harnesses do). If you must specify, err toward more rather than fewer. The goal is a distribution over many samples, not a single representative number.

6. **Report mean AND spread.** Record both the central value (mean, or median if the distribution is skewed) and the spread (standard deviation, min/max, or percentile range). Make note of what the unguarded number from a naive hand-rolled loop would have been — this is often dramatically lower, and the gap is instructive.

---

## Produce the Artifact

### Micro-Benchmark Defense Checklist

Before trusting any micro-benchmark result, verify every item:

```
MICRO-BENCHMARK CHECKLIST
==========================

[ ] Using a real harness (JMH / Criterion / BenchmarkDotNet / hyperfine / other)
    — NOT a hand-rolled timer loop

[ ] Warm-up discarded
    — Harness configured with explicit warm-up phase
    — Measurement window opens only after warm-up convergence

[ ] Result consumed
    — Every value produced by the benchmark body passes through
      the harness's blackhole / sink / return mechanism
    — No "assign to variable and ignore" pattern

[ ] Inputs non-constant
    — Inputs prepared at runtime (not compile-time literals)
    — Inputs vary across iterations (array, generator, or harness parameter)
    — Compiler cannot fold or hoist the computation away

[ ] Inlining considered
    — If measuring call overhead or isolation, verified the call was
      not inlined away (check harness docs for @Benchmark / #[inline(never)]
      or equivalent)

[ ] Sufficient iterations
    — Harness ran enough iterations for a stable distribution
    — No manually hardcoded "loop 10 times" without justification

[ ] Spread reported alongside mean
    — Result includes: mean (or median), standard deviation (or percentile range)
    — Wide variance flagged as a finding requiring investigation

[ ] Build configuration verified
    — Release / optimized build, NOT debug
    — No profiling agent or coverage instrumentation attached during measurement

[ ] Unguarded comparison noted (optional but instructive)
    — Documented what a naive hand-rolled loop would have reported
    — Gap between guarded and unguarded number annotated
```

### Harness-Shaped Pseudocode Skeleton

The following is not runnable code for any specific harness. It is a shape — the structural pattern you should follow, expressed in a neutral pseudocode. Replace the harness-specific tokens with the real API from your chosen tool's current documentation.

```
// --- SETUP (runs once, outside measurement window) ---
setup():
    inputs = generate_varied_inputs(count = LARGE_N)
    // inputs are populated at runtime, drawn from a non-constant source
    return inputs

// --- BENCHMARK BODY (harness calls this in a tight loop) ---
// The harness handles: warm-up, iteration count, timing, and result consumption.
@benchmark
measure_my_operation(harness_state, blackhole):
    input = harness_state.inputs.next()          // vary input each iteration
    result = the_operation_under_test(input)     // do the real work
    blackhole.consume(result)                    // prevent dead-code elimination
    // Do NOT return without consuming. Do NOT ignore result.

// --- REPORTING ---
// Harness reports: mean, standard deviation, min, max (or percentile spread)
// You annotate: "naive hand-rolled loop without warm-up or blackhole reported X ns;
//               guarded result is Y ns; difference is Z — caused by [warm-up / DCE / folding]"
```

The same shape, concretely, in a real harness (JMH, verify current API against its docs before trusting the exact annotations):

```java
@State(Scope.Benchmark)
public class HashBenchmark {
    private String input;

    @Setup
    public void setup() {
        input = generateVariedInput(); // runtime-populated, not a literal
    }

    @Benchmark
    @Warmup(iterations = 5)
    @Measurement(iterations = 10)
    public void hashInput(Blackhole bh) {
        bh.consume(computeHash(input)); // defeats dead-code elimination
    }
}
```

*A real JMH benchmark: `@Warmup` discards early iterations, `Blackhole.consume()` stops the JIT from deleting the call.*

---

## Pitfalls

**Pitfall 1: Hand-rolling a loop and trusting it**
The tell: your benchmark is a `for` loop wrapped in two `System.currentTimeMillis()` calls (or equivalent), written in five minutes and treated as authoritative.
Fix: Replace it with a proper harness. The five-minute investment to set up JMH, Criterion, or BenchmarkDotNet pays back immediately in results you can actually defend. Every trap described in this lesson is handled by the harness; none of them are handled by your loop.

**Pitfall 2: Forgetting to consume the result — the zero-nanosecond miracle**
The tell: your benchmark reports an implausibly small number — single-digit nanoseconds for an operation that should take hundreds, or literally zero. The number looks like a win until you realize nothing was measured.
Fix: Pass every result through the harness's blackhole or return it so the harness can consume it. If you see suspiciously fast results after changing nothing in the operation itself, dead-code elimination is almost certainly the culprit. Enable the harness's DCE-detection warnings if it provides them.

**Pitfall 3: Benchmarking a constant**
The tell: your benchmark body calls a function with the same hardcoded literal arguments on every iteration — `compute_hash("hello")` in a loop, for example. The compiler folds or hoists the computation and you measure a cache lookup.
Fix: Build inputs from runtime data. Read them from an array populated by a random number generator at setup time, accept them as benchmark parameters, or use the harness's state-injection mechanism. Verify by introducing a small variation and confirming the timing changes as expected.

**Pitfall 4: No warm-up on a JIT runtime**
The tell: you are on the JVM or .NET CLR and your benchmark starts timing immediately, reporting numbers that are two to ten times slower than production behavior. The first several iterations are measured in the interpreted phase and pull the mean up sharply.
Fix: Configure warm-up in the harness — both the number of warm-up iterations and, if the harness supports it, the convergence criterion. On JIT runtimes, warm-up is not optional hygiene; it is a prerequisite for a meaningful measurement.

**Pitfall 5: Reporting only a mean**
The tell: your benchmark output is a single number — "42.3 ns" — with no indication of spread. You have no idea whether that number is repeatable.
Fix: Always report at minimum a mean and a standard deviation. If the standard deviation is more than roughly ten percent of the mean, investigate before drawing conclusions. A wide distribution often reveals a measurement artifact: leaked warm-up iterations, GC events, thermal throttling, or OS scheduler interference.

**Pitfall 6: Measuring with a debug build or under a profiler's overhead**
The tell: you run your benchmark in your IDE's debugger, or with a profiling agent attached, or in a debug/non-optimized build configuration, and the numbers are dramatically slower than production — or, worse, you don't check and you report them as production-representative.
Fix: Always run benchmarks in the same build configuration as production: release mode, full optimization, no debug symbols, no profiling agents. Attaching a profiler to a benchmark measures the profiler's overhead as much as your code's performance. If you need a profiler to understand *why* something is slow, profile separately from benchmarking; do not combine the two instruments in the same run.

---

## Terms Used

- **Micro-benchmark**: A benchmark that measures a single small operation in isolation — a function call, a data-structure operation, a math computation — rather than an end-to-end system behavior. Useful for understanding algorithmic cost in isolation; dangerous when its results are assumed to represent system-level behavior.

- **Warm-up**: The initial period of a benchmark run during which JIT runtimes compile and optimize hot code, and caches and branch predictors populate. Measurements taken during warm-up are not drawn from the same distribution as steady-state measurements and must be discarded.

- **JIT (just-in-time compilation)**: A strategy where code is compiled to native machine instructions at runtime, as the program executes, rather than ahead of time. JIT compilers can apply optimizations informed by actual runtime behavior (e.g., inlining based on observed call targets), but the compilation itself takes time and delays the arrival of optimized code.

- **Dead-code elimination (DCE)**: A compiler or JIT optimization that removes computations whose results are provably never observed. In a benchmark loop that ignores its own output, DCE may delete the entire loop body.

- **Constant folding**: A compiler optimization that evaluates expressions with compile-time-constant operands at compile time, replacing them with a literal result. Benchmark inputs that are literals or compile-time constants are vulnerable to this.

- **Loop-invariant hoisting**: A compiler optimization that moves expressions whose values don't change across loop iterations outside the loop, computing them once rather than on every iteration. If benchmark inputs are invariant across iterations, the computation may be hoisted out of the loop.

- **Inlining**: A compiler optimization that replaces a function call with the body of the called function at the call site. Can enable further optimizations (including DCE and folding) that would not have been possible across an opaque call boundary.

- **Blackhole / sink**: A mechanism provided by benchmark harnesses to consume result values in a way that is opaque to the optimizer, preventing dead-code elimination. The harness guarantees that passing a value to the blackhole looks like an observable side effect from the compiler's perspective.

- **Steady state**: The phase of a benchmark run after warm-up, during which JIT-compiled code is fully optimized and caches are warm. Measurements should be drawn only from steady state.

- **Variance**: A statistical measure of how spread out a distribution is. In benchmarking, high variance indicates run-to-run instability. Reporting variance (as standard deviation or a percentile range) alongside the mean is required for a trustworthy result.

- **Benchmark harness**: A framework designed to measure performance correctly, encoding defenses against warm-up, dead-code elimination, constant folding, and other measurement artifacts. Examples include JMH (JVM), Criterion (Rust), BenchmarkDotNet (.NET), and hyperfine (command-line).

---

## Going Deeper

**Read:** For any harness you adopt, read its official documentation on state management, blackhole/sink APIs, and warm-up configuration. These details are harness-specific and change between versions — do not rely on remembered syntax or tutorial snippets that may be outdated.

**Practice:** Take a computation you care about — a sort, a hash, a serialization — and benchmark it twice: once with a naive hand-rolled loop (no warm-up, result ignored), and once with a proper harness (warm-up configured, result consumed, inputs varied). Write down both numbers and the explanation for the gap. This exercise, done once deliberately, makes the lessons of this rung visceral in a way that reading does not.

**Practice:** Deliberately trigger dead-code elimination in a hand-rolled benchmark by commenting out the result-consumption line and observing the reported speedup. Then re-enable it and watch the number return. Seeing the difference directly is worth more than any description.

**Bridge to Rung 6 — Macro-benchmarks, the noise floor, and statistical honesty:** You now have a clean, defensible micro number. The trap waiting for you at Rung 6 is assuming that number matters at the system level. A function that runs in 10 nanoseconds in a micro-benchmark may sit on a path that is called once per request, inside a handler that takes 50 milliseconds — at which point the function's contribution is immeasurable noise. Rung 6 takes you to macro-benchmarks: measuring the whole realistic operation, establishing the run-to-run noise floor of the environment, and refusing to claim a win you cannot statistically distinguish from luck. A clean micro number is the beginning of performance work, not the end.
