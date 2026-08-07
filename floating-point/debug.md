# Floating Point: Debugging at Staff Level

> Floating-point bugs almost never live where the wrong number appears — they live upstream, at a rounding, a cancellation, or a representation choice — so the whole game is running the trace backward to the birthplace before you touch a single line.

Most bugs announce themselves at the scene of the crime. Floating-point bugs don't. The `NaN` you see on the dashboard was born forty operations ago; the "off by a penny" total drifted a hundredth of a cent at a time across a million rows; the test that fails only in CI is comparing two values that were always going to differ in the last bit. Debugging this layer is less about reading a stack trace and more about reasoning about where error *enters* a computation and where it becomes *visible* — and those are almost never the same place. This playbook is the sequence a staff engineer runs to close that gap fast.

## How this layer fails

Floating point has a small, well-defined menagerie of characteristic failures. Learn to recognize them on sight and you've done half the debugging before you open a file.

- **The stored-value surprise.** A decimal literal was never representable in the first place — `0.1`, `0.2`, `29.99` — so the "bug" is just the gap between what you typed and what got stored, surfacing through an equality check or a display. This is the most common and the most harmless once understood; see [why 0.1 + 0.2 is not 0.3](./lessons/L04-why-point-one-plus-point-two.md).
- **The broken equality.** Code compares two computed floats with `==` (or a hard-coded absolute epsilon) and the comparison flakes: passes for small inputs, fails for large ones, or vice versa. The values are fine; the *comparison* is wrong.
- **Catastrophic cancellation.** Subtracting two nearby large numbers annihilates the leading correct digits and promotes old rounding error to the front — the answer keeps its magnitude but loses all its significance. Classic homes: the quadratic formula, `x² - y²`, naive variance. See [catastrophic cancellation](./lessons/L08-catastrophic-cancellation.md).
- **Accumulated drift.** A long sum or a stepped integrator loses low bits on every operation, and the error compounds until a total visibly disagrees with a spot-check. Non-associativity means the *order* of summation changes the answer.
- **The NaN contaminant.** A single `0/0`, `Inf - Inf`, `sqrt(-x)`, or `log(0)` produces a NaN that then poisons every downstream computation, so the whole output goes to `NaN` and the origin is buried.
- **Silent overflow / underflow.** A value grows past the format's max and becomes `Inf`, or shrinks below the smallest normal and decays into subnormals (with a performance cliff) or flushes to zero — usually with no error raised. See [the edge zoo](./lessons/L06-special-values-and-subnormals.md).
- **The precision cliff.** Integers beyond 2^53, or values needing more significant digits than the format carries, start silently skipping — JSON ids collide, database keys round, float32 buffers lose the low digits. See [safe comparison, safe integers, and money](./lessons/L09-safe-comparison-and-money.md).
- **The reproducibility divergence.** The same code gives different results on a different CPU, a GPU, a different compiler, or `-ffast-math` — because rounding mode, evaluation order, fused-multiply-add, or extended-precision registers changed underneath you.
- **Signed-zero and NaN comparison quirks.** `NaN != NaN` breaks `Array.includes` and set membership; `-0 === 0` is true but `1/-0` is `-Inf`; a sort that assumes a total order trips over NaN.

## The triage sequence — the first fifteen minutes

The order matters because each step either explains the whole bug or cheaply rules out a family, narrowing what's left.

**First: print both sides at full precision.** Before any theory, force the hidden digits — 17 significant figures, or hex form. This single move resolves the majority of floating-point tickets outright, because "these two equal numbers aren't equal" usually becomes "oh, they were never equal, the display rounded them together." You cannot reason about a number you can't fully see, so you make it visible before anything else.

**Second: ask whether the value is *wrong* or just *displayed/compared* wrong.** These are completely different bugs with different fixes. If the stored value is actually correct and only the equality or the formatting is off, you're done thinking about numerics — fix the comparison or the display. If the stored value itself is wrong, you have a real computation bug and continue.

**Third: classify the wrongness by magnitude.** Is the result off by roughly one ULP (a rounding you should tolerate), off by a factor that smells like lost significance (cancellation), off by a slowly growing amount (accumulation), or nonsensical — `NaN`, `Inf`, or wildly wrong (a special-value or overflow event)? The *size and shape* of the error points straight at which family you're in, and each family has a different corner to chase it into. A one-ULP error means fix the tolerance; a "lost half the digits" error means find the subtraction; a `NaN` means hunt the birthplace.

The discipline here is to *not* skip to fixing. The instinct is to slap an epsilon on the comparison the moment two numbers won't match. But if the underlying value is wrong from cancellation, the epsilon just hides a real bug until a bigger input blows past it. Triage in order, and let the magnitude tell you which playbook to run.

## Localizing the fault — cutting the search space in half

The defining difficulty of this domain is *distance*: the symptom is far downstream of the cause. Bisection here means finding the operation where a computation stops matching the truth.

- **Bisect against an exact oracle.** Reproduce the calculation in exact arithmetic (`Fraction`, `Decimal`, or higher-precision `mpmath`/MPFR) to get ground truth, then walk the float pipeline stage by stage and diff each intermediate against the oracle. The first stage where they diverge *is* your bug — no guessing. This turns a fuzzy "the answer is wrong" into a precise "step 6 introduced the error."
- **Bisect the NaN by trapping.** For a `NaN`/`Inf` that spread everywhere, don't read forward from the symptom — make the *first* bad operation fault. Enable floating-point exception trapping (or promote invalid-op warnings to errors) and the process stops at the exact operation that created the NaN, collapsing thousands of downstream steps to one breakpoint.
- **Bisect by precision.** Rerun the whole computation in a wider type (float32 → float64, or float64 → higher-precision). If the bug *disappears* at higher precision, it's a rounding/cancellation/accumulation problem and you now know it's about *bits of significance*, not logic. If it *persists* identically, it's an algorithm bug, not a numerics bug — stop looking at floats. This one test cleaves the entire problem space in two.
- **Bisect the input range.** Many float bugs are magnitude-dependent: fine near 1, broken near 1e12 or near 1e-300. Feed the calculation values across the dynamic range and watch where it breaks. The boundary where it flips tells you whether you're hitting the 2^53 integer cliff, an overflow to `Inf`, or an underflow into subnormals.
- **Bisect the data set for accumulation bugs.** If a sum is wrong, halve the input repeatedly. If the error scales with the count of items, it's accumulation drift (fix with compensated summation); if it's tied to a specific value or a specific pair, it's cancellation or a bad input.

## The hard bugs

**Catastrophic cancellation.** The nightmare because the result looks *plausible* — right magnitude, right sign, just quietly missing most of its significant digits. It hides in standard formulas people trust: the quadratic formula when `b² >> 4ac`, sample variance via the sum-of-squares shortcut, any `a - b` where `a` and `b` track closely. A staff engineer corners it by running the calc against an exact oracle to expose the lost digits, then *rewrites the algebra to avoid the subtraction* — the numerically stable quadratic variant, `(x+y)(x-y)` instead of `x²-y²`, a two-pass or Welford variance. The fix is never "more precision"; it's a different formula that never forms the dangerous difference. See [catastrophic cancellation](./lessons/L08-catastrophic-cancellation.md).

**The wandering NaN.** Terrifying because it's non-local: the crash site is arbitrarily far from the crime. Cornered by making creation loud, not by tracing propagation. Turn on invalid-operation trapping in a debug build, reproduce, and the debugger halts you on the birthing `0/0` or `sqrt` of a negative. Then the real question is *why the input was out of domain*, which is usually an earlier cancellation or overflow — so the NaN hunt often uncovers a second bug beneath it.

**The reproducibility heisenbug.** "Correct on my laptop, wrong in prod / on the GPU / in CI." Maddening because the *code is identical*. The causes are all environmental: a different rounding mode, a `-ffast-math`-style flag that reorders non-associative operations, fused-multiply-add collapsing two roundings into one, or x87 extended-precision registers keeping 80 bits in intermediates on one platform and not another. A staff engineer corners it by pinning the environment — asserting the rounding mode, disabling fast-math on the numerically sensitive path, forcing a consistent evaluation order — and by accepting that *bit-exact* cross-platform reproducibility is a design goal you must engineer for, not a default you get for free. See [rounding modes and correct rounding](./lessons/L07-rounding-modes.md).

**The 2^53 integer cliff.** Insidious because it works perfectly for months. IDs, counters, and timestamps stored as float64 (or passed through JavaScript's single `number` type, or a JSON parser that floats everything) are exact only up to 2^53; beyond that, consecutive integers start sharing a representation. The bug surfaces as two distinct records colliding on the same id, or a snowflake id silently losing its last digits at a system boundary. Cornered by checking `isSafeInteger` at every boundary and switching the representation to `BigInt` or a string *before* the cliff, not after the collision. See [safe comparison, safe integers, and money](./lessons/L09-safe-comparison-and-money.md).

**The money rounding drift.** A slow bleed: fractional cents accumulate across thousands of transactions until the books don't reconcile and finance files a bug. The root cause is representing currency in binary float at all — `0.1` dollars was never exact. Cornered not by debugging the arithmetic but by *changing the representation*: integer cents, `BigInt`, or a decimal type end to end, with rounding applied at explicit, documented points. The debugging insight is that this bug is unfixable in float; it's a representation choice, not a calculation bug.

## False trails

These are the symptoms that reliably send people chasing the wrong cause:

- **"Floats are imprecise / fuzzy."** The most persistent myth. Every finite float is an *exact* rational number; the imprecision lives entirely in the conversions and operations, never in the stored value. Chasing "float fuzziness" leads to superstitious epsilon-sprinkling instead of finding the actual rounding or cancellation.
- **"Just add an epsilon."** Slapping `abs(a-b) < 1e-9` on a failing comparison feels like a fix and often hides a real cancellation bug — the values genuinely diverged because the computation lost significance, and the epsilon just delays the failure until a larger input. Always ask whether the value is wrong *before* loosening the comparison.
- **"More precision will fix it."** Widening float32 to float64 masks many bugs without curing them; a numerically unstable algorithm is still unstable at double precision, just failing at a larger scale. If wider precision makes the bug *disappear*, that's a diagnostic clue (it's a significance problem), not a fix.
- **Blaming the data.** When a total is off by pennies, the reflex is to suspect bad rows. Usually the data is fine and the *accumulation order* drifted — a compensated sum fixes it. Auditing the data first wastes hours.
- **Blaming the display when the value is wrong (and vice versa).** The two failure modes look identical from the symptom. A staff engineer *always* separates "is the stored value correct?" from "is it shown/compared correctly?" before committing to a fix direction.
- **`NaN` "appearing randomly."** It never appears randomly; it has an exact birthplace. Treating it as nondeterministic noise instead of trapping the creating operation turns a five-minute breakpoint into a day of guessing.

## When to stop debugging

Root-causing a floating-point bug can be deep — cancellation analysis, cross-platform rounding archaeology — and a staff engineer knows when the deep dive is the wrong use of an incident.

**Mitigate first when the symptom is customer-facing and the cause is a representation choice.** If money is drifting or ids are colliding, you already know the *class* of fix (change the representation) even before you've traced every penny. Stabilize by clamping, by switching the boundary to exact types, or by rolling back the change that introduced the narrower format — then do the full root-cause with the pressure off.

**Roll back a precision or fast-math change immediately if it correlates with the incident.** A reproducibility divergence that started with a "harmless" `-ffast-math` flag, a float32 optimization, or a library upgrade is stabilized by reverting the change, not by understanding every reordered operation live. The revert is cheap and reversible; the deep analysis is not incident-time work.

**Preserve evidence while you stabilize.** Floating-point bugs are easy to make un-reproducible — the exact inputs, the exact build flags, the exact platform, and the rounding mode are all part of the repro. Before you roll back or clamp, capture the *inputs that triggered it at full precision* (hex form, not display form), the compiler and platform, and any non-default numeric flags in force. A float bug without its exact bit-level inputs often can't be reproduced later, so snapshot the trigger the moment you have it, then mitigate.

**Know the difference between "close enough" and "wrong."** Not every ULP-level discrepancy deserves a hunt. If the result is within tolerance for the workload's actual precision needs, the correct staff move is to fix the *comparison* to be scale-aware and move on — the number was never wrong, the test was. Spending a day making a graphics pixel bit-exact is effort the domain doesn't reward; spending it on a financial total is non-negotiable. Matching the rigor to the domain's real precision budget is itself a staff-level judgment — the theme of [precision as a design decision](./lessons/L10-precision-as-design-decision.md).

## See also

- [Floating Point: Tools](./tools.md) — the instruments (full-precision printing, bit inspection, ULP probes, exact oracles, NaN traps) this playbook puts to work.
- [Floating Point: Concepts](./concepts.md) — the ten-rung ladder and the mental models every move above rests on.
- [C++](../cpp/_index.md) — where rounding modes, FMA, extended-precision registers, sanitizers, and `-ffast-math` are yours to control and misconfigure.
- [PyTorch](../pytorch/_index.md) — mixed-precision training, bfloat16, loss scaling, and NaN-in-the-gradients debugging at scale.
- [Payments, Marketplaces & Payouts](../payments-marketplaces-payouts/_index.md) — where the money-representation rules from this guide become non-negotiable architecture.
