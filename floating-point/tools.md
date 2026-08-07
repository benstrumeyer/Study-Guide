# Floating Point: Tools

> The instruments that let you see the bits a float is hiding, measure the error it introduced, and prove which representation your workload actually needs — before the rounding bug ships.

Floating point has one property that makes tooling non-optional: the number never tells you it rounded. A log line prints `0.30000000000000004` only when the error happens to escape the display rounding; most of the time it prints `0.3` and lies to your face. Every tool below exists to pull the truth back out — the exact stored value, the size of the gap, the rounding mode in force, the accumulated drift. A staff engineer reaches for these not to admire the IEEE 754 layout but to answer a specific question fast, usually while something is on fire.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| Full-precision printing (`toPrecision(20)`, Python `repr`, `%.17g`, `float.hex()`) | *What did the machine actually store, versus what the display rounded it to?* | First move on any "these two numbers should be equal but aren't" report |
| Bit / hex inspection (`struct` pack-unpack, `DataView`, `memcpy`/`bit_cast`, online float inspectors) | *What are the exact sign / exponent / mantissa bits?* | When you need to confirm a special value, a subnormal, or a one-ULP discrepancy |
| ULP & spacing probes (`math.ulp`, `nextafter`, `Number.EPSILON`, `numpy.spacing`) | *How far apart are adjacent floats here, and how many ULPs off am I?* | Choosing a tolerance; deciding whether a diff is "one rounding" or "real" |
| Format introspection (`sys.float_info`, `numeric_limits`, `numpy.finfo`, `FLT_*`/`DBL_*` macros) | *What are the limits — epsilon, max, min-normal, mantissa bits — of this type?* | Picking float32 vs float64 vs bf16; reasoning about overflow/underflow headroom |
| Rounding-mode control (`fesetround`, the hardware rounding-mode register) | *Is the discrepancy explained by the rounding direction in effect?* | Cross-platform reproducibility bugs; directed-rounding numerics |
| Exact / high-precision arithmetic (`Decimal`, `Fraction`, `BigInt`, MPFR/mpmath) | *What is the true answer, so I can measure the float's error against ground truth?* | Money; establishing a reference to compute error against |
| Compensated / ordered summation (Kahan, pairwise, `math.fsum`) | *Can I add these millions of numbers without the error snowballing?* | Long reductions, accumulators, anything summed in a loop |
| FP-exception trapping & sanitizers (`feenableexcept`, UBSan float-cast checks) | *Where did the first NaN / Inf / bad cast actually originate?* | Hunting the birthplace of a NaN that has already spread everywhere |

## Core tools, deeply

### Full-precision printing — your first and most-used instrument

Every language's default number-to-string routine rounds to the shortest decimal that round-trips. That is a feature for humans and a trap for debugging: it actively hides the discrepancy you are chasing. The tutorial usage is `print(x)`. The staff usage is to *force* the extra digits — `x.toPrecision(20)` in JavaScript, `repr(x)` or `f"{x:.17g}"` in Python, `%.17g` in C — because seventeen significant digits is the magic number that uniquely pins any float64 (the round-tripping fact from [why 0.1 + 0.2 is not 0.3](./lessons/L04-why-point-one-plus-point-two.md)). The moment a "0.3 != 0.3" bug lands, you print both operands at full precision, and nine times out of ten the answer is right there: one reads `0.29999999999999998889...`, the other `0.30000000000000004440...`, and you are done arguing about whether floats are "fuzzy."

Python's `float.hex()` deserves its own mention: it prints the value as an exact hexadecimal-mantissa-times-power-of-two string, which is lossless and unambiguous. When you need to paste a float into a bug report and be *certain* the reader reconstructs the identical bits, hex form is the honest wire format.

**Power move:** print the *difference* at full precision and compare it to the ULP at that magnitude. A gap printed as `4.44e-16` next to a ULP of `2.22e-16` tells you instantly "this is exactly two ULPs" — which reframes the whole investigation from "mystery bug" to "expected rounding, fix the comparison."

**Blind spot:** full-precision printing shows you the *stored* value, not *why* it's stored that way, and not how much error a long computation accumulated. It's a snapshot, not a trace. It also can't distinguish "the literal was already wrong" from "the operation rounded" — for that you need to compare against an exact reference.

### Bit and hex inspection — reading the raw layout

Sometimes the decimal expansion isn't enough and you need the actual sign/exponent/mantissa fields: to confirm you're looking at a subnormal, to tell a quiet NaN from a signaling one, to see that two "equal" values differ in the last bit. The reliable, language-agnostic capability is *reinterpreting the same 8 bytes as an integer*: `struct.pack`/`struct.unpack` in Python, a `DataView` or a `Float64Array` aliased to a `BigUint64Array` in JavaScript, `std::bit_cast` or `memcpy` into a `uint64_t` in C++ (never a type-punning union — that path is undefined behavior). Once you have the 64-bit integer, the fields are just shifts and masks against the layout from [the IEEE 754 bit layout lesson](./lessons/L03-ieee754-bit-layout.md).

For quick one-offs, the well-known online float inspectors — the ones that render the three colored bit-fields live as you type — are faster than writing code and excellent for showing a teammate why `0.1` looks the way it does.

**Power move:** compare two floats as integers. Because IEEE 754 was deliberately designed so that adjacent positive floats have adjacent integer bit patterns, subtracting the reinterpreted integers gives you the exact ULP distance — the foundation of a robust ULP-based comparison (see [ULPs and machine epsilon](./lessons/L05-ulps-and-machine-epsilon.md)).

**Blind spot:** the integer-adjacency trick breaks across the sign boundary (negative floats count *downward* in raw bits) and around zero, so naive integer subtraction lies for mixed-sign or near-zero pairs. It also tells you nothing about how the value got there.

### ULP and spacing probes — measuring the ruler's tick marks

The single most common floating-point mistake in application code is comparing with a hard-coded absolute epsilon like `abs(a - b) < 1e-9`, which is far too coarse near zero and far too strict near a billion. The tools that fix this measure the *local* spacing: Python's `math.ulp(x)` returns the gap to the next float above `x`; `nextafter(x, y)` steps exactly one float toward `y`; `numpy.spacing(x)` is the same idea for array types; and `Number.EPSILON` is the ULP at exactly 1.0, the anchor point of the stretching ruler.

The staff usage is to stop thinking in absolute tolerances and start thinking in "how many ULPs of slop am I willing to accept," then translate that to a scale-aware tolerance at runtime. This is the difference between a comparison that works in the test suite and one that survives a customer feeding it values at `1e12`.

**Power move:** when a numerical test is flaky, replace the fixed epsilon with a *relative* tolerance scaled by the magnitude of the operands plus a small absolute floor for the near-zero case — the combined form from [safe comparison and money](./lessons/L09-safe-comparison-and-money.md). It kills an entire genre of "passes on my machine" test failures.

**Blind spot:** ULP tolerances tell you two numbers are *close*; they never tell you the computation was *correct*. A catastrophically cancelled result can be wrong by millions of ULPs and still sit one ULP away from another equally-wrong result. Closeness is not accuracy.

### Format introspection — knowing the box before you pack it

Before you argue about float32 versus float64 versus bfloat16, pull the actual numbers: `sys.float_info` in Python, `std::numeric_limits<T>` in C++, `numpy.finfo(dtype)` for any NumPy type, the `DBL_*`/`FLT_*` macros in C. These give you epsilon, the largest and smallest representable magnitudes, the smallest normal, and the mantissa bit count — the facts that decide whether your magnitudes will overflow, whether your smallest values will vanish into subnormals, and how many significant digits survive.

The staff usage is to run introspection *as part of a format decision*, not after a bug. When someone proposes shrinking a simulation to float32 to save memory, you look up that float32 carries roughly 7 significant decimal digits and a max magnitude around 3.4e38, then check those against the workload's dynamic range. Two minutes of `finfo` beats a week of chasing silent overflow.

**Power move:** use format introspection to *predict* the underflow cliff. If your gradients or intermediate products routinely dip below the smallest normal of your chosen type, you know in advance you'll land in subnormals — with their performance cliff and lost precision — which is the exact reasoning behind loss scaling covered in [precision as a design decision](./lessons/L10-precision-as-design-decision.md).

**Blind spot:** introspection describes the *type*, not your *data*. It can't see that your inputs cluster in a range where float32 is plenty, or spike into a range where it isn't. Pair it with actual histograms of your values.

### Exact and high-precision arithmetic — manufacturing ground truth

You cannot measure an error without something to measure against. That "something" is an exact or higher-precision computation: `decimal.Decimal` and `fractions.Fraction` in Python, `BigInt` in JavaScript, arbitrary-precision decimal types on the JVM and in .NET, MPFR / mpmath when you need hundreds of correct bits. `Fraction` is the purest — it holds the exact rational answer with no rounding at all — so running the same calculation in `Fraction` and in `float` and diffing the two *is* your error measurement.

The other half of this tool's job is production, not debugging: for money and any domain where the decimal digits are the source of truth, you don't measure the float error, you *refuse to introduce it* — integers-as-cents, `BigInt`, or a decimal type end to end, per [safe comparison and money](./lessons/L09-safe-comparison-and-money.md).

**Power move:** reproduce a suspect calculation once in exact arithmetic to get the true answer, then walk the float version operation by operation until the two diverge. The step where they part company is your cancellation or your overflow — you've localized it without guessing.

**Blind spot:** exact arithmetic is slow and, for irrational results (square roots, transcendentals), can't be truly exact either — it just carries more bits. It's an oracle for finding the bug, almost never the answer you ship in a hot path.

### Compensated and ordered summation — the anti-drift tools

Floating-point addition is not associative, so the *order* you sum a large collection changes the answer, and a naive running total loses low bits every time a small addend meets a large accumulator. The tools that fix this are algorithmic: Kahan (compensated) summation carries a running correction term for the bits that fell off; pairwise summation sums in a balanced tree to keep the magnitudes comparable; and Python's `math.fsum` gives a *correctly rounded* sum of an iterable, the gold standard when you can afford it.

The staff usage is to reach for these *by default* in any long reduction — telemetry rollups, physics accumulators, aggregates that still live in float — rather than discovering the drift after the totals visibly disagree with a spot-check. See [catastrophic cancellation and error propagation](./lessons/L08-catastrophic-cancellation.md).

**Power move:** when a dashboard total is "off by a few pennies" from a database `SUM`, swap the naive accumulator for `fsum` (or Kahan) before you suspect the data. Nine times out of ten the data is fine and the accumulation order was the culprit.

**Blind spot:** compensated summation fixes *accumulation* error; it does nothing for *cancellation* error born from subtracting nearby values, and nothing for a formula that was numerically unstable to begin with. The wrong algorithm, summed perfectly, is still wrong.

### FP-exception trapping and sanitizers — catching the NaN at birth

A NaN is a contaminant: once one appears, it spreads through every arithmetic operation it touches, so by the time you *see* it the origin is buried under a hundred downstream calculations. The tools that fix this make the *first* bad operation loud. On glibc systems you can enable floating-point exception traps (`feenableexcept` with the invalid / divide-by-zero / overflow flags) so the process faults the instant a NaN or Inf is *created*, not where it's finally noticed. UBSan's float-cast-overflow check catches the related bug of casting an out-of-range float to an integer. In numeric Python, you can promote invalid-operation warnings to errors so the stack trace points at the birthplace.

**Power move:** in a debug build of a simulation or trainer that "goes to NaN after a while," turn on invalid-operation trapping and rerun. Instead of bisecting thousands of iterations, the debugger stops you on the exact `0/0`, `Inf - Inf`, or `sqrt(-x)` that started it.

**Blind spot:** trapping is a development instrument — you generally can't leave it on in production, where a legitimate Inf might be part of normal flow and where the fault would take the process down. It finds *where*, not *why the input was bad*.

## Choosing under pressure

**"0.1 + 0.2 != 0.3" / two numbers won't compare equal.** Full-precision print both operands *first*. The extra digits almost always end the discussion. If they look identical even at 17 digits but still compare unequal, drop to bit inspection — you're chasing a signed-zero or NaN quirk, not a rounding gap.

**A total or average is subtly wrong / drifts over time.** Reach for exact arithmetic to get ground truth, then for compensated summation to fix it. Resist the urge to inspect bits — this is an accumulation-order problem, and the bits of any single value are fine.

**A NaN or Infinity appeared and spread everywhere.** Go straight to exception trapping (or promote invalid-op warnings to errors) to catch it at creation. Full-precision printing the *symptom* wastes time; you need the *origin*, and only a trap reliably gives it to you.

**"Works on my machine, wrong on the server / GPU."** Suspect rounding mode and evaluation order before anything else. Check the rounding-mode register / `fesetround`, look for a fast-math compiler flag reordering your operations, and confirm both sides use the same precision. This is a reproducibility problem, not a correctness-of-a-single-op problem.

## Setup that pays rent

The incident is the worst time to be adding instrumentation, so a staff engineer wires the following in *before* the numbers misbehave:

- **A full-precision logging helper, ready to import.** A tiny formatter that prints a float at 17 significant digits (and, ideally, its hex form and local ULP) so that when a bug lands, nobody is fighting the default display rounding. Ship it in the shared utils, not in a chat snippet.
- **ULP-aware comparison in the test harness.** Bake a scale-relative-plus-absolute-floor comparison into your assertion library from day one. Every hard-coded `1e-9` in a test is a future flaky failure waiting for a larger input; centralize the tolerance so you tune it in one place.
- **An exact-arithmetic reference path for critical calculations.** For anything money-shaped or safety-critical, keep a `Decimal`/`Fraction` reference implementation next to the fast float path, gated behind a flag, so you can diff production output against ground truth on demand instead of reconstructing the oracle mid-incident.
- **Format decisions written down.** When you pick float32 for a buffer or bfloat16 for a layer, record *why* — the dynamic range you checked, the introspected limits, the underflow headroom — in the code or an ADR. The next engineer (or you in six months) needs the reasoning, not just the type.
- **Fast-math and rounding-mode posture pinned per build.** Know, and assert in CI if you can, whether any component compiles with fast-math relaxations or changes the hardware rounding mode. These are invisible until they cause a cross-platform divergence, and then they cost days. Pin them deliberately rather than inheriting them by accident.
- **NaN/Inf trapping available in debug builds.** Have a build flag that turns on floating-point exception trapping for local repro runs, so "it goes to NaN eventually" is a five-minute breakpoint, not an afternoon of bisection.

The through-line: floats round silently and lie by default. Your job before the incident is to install honesty — full-precision output, scale-aware comparisons, an exact oracle, and a trap that fires at the birthplace of the first bad value — so that when the report arrives, every question you'll ask already has an instrument pointed at it.

For the mental models these instruments operate on, see [the concepts ladder](./concepts.md); for the playbook that puts them in sequence under pressure, see [debugging at staff level](./debug.md).
