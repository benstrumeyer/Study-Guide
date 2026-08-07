# Catastrophic Cancellation and Error Propagation
> Subtracting two nearly-equal floats doesn't create new error — it deletes the correct digits and hands you what's left: the noise.

**Tier:** 8/10 - Catastrophic Cancellation and Error Propagation | **Lesson handle:** `catastrophic-cancellation`

## Intuition

Imagine you and a friend each estimate the height of a flagpole to the nearest centimeter: you say 1000 cm, your friend says 999 cm. Now someone asks "what's the difference between your estimates?" You say "1 cm." But your measurement error was ±1 cm each — so the true difference could be anywhere from -1 cm to 3 cm. Your answer of "1 cm" carries 100%+ relative error, even though each individual height estimate was accurate to within 0.1%.

Nothing went wrong in the subtraction. 1000 - 999 = 1 is exactly correct, given the numbers you subtracted. The problem is that the *inputs* already had error baked in from measurement, and subtracting two nearby quantities takes a small absolute error and divides it by a much smaller result, so the *relative* error explodes.

This is catastrophic cancellation, and it is the single most common way ordinary-looking floating-point code produces garbage. Rung 7 told you every basic operation (+, -, x, /, sqrt) is correctly rounded — the result is the true mathematical answer for the exact inputs given, rounded once, off by at most half a ULP. That guarantee is real and it is not the problem. The problem is that "the exact inputs given" are themselves often already-rounded approximations of some true value you actually wanted — and subtraction is uniquely good at exposing exactly how wrong those approximations were.

## What's actually happening

Say you have two floating-point values that are themselves approximations of true real numbers x and y:

```
x̂ = x · (1 + δx)      |δx| ≤ ε (machine epsilon, or accumulated error from prior ops)
ŷ = y · (1 + δy)      |δy| ≤ ε
```

When you compute x̂ - ŷ, IEEE 754 correctly rounds that subtraction — but it's rounding x̂ - ŷ, not x - y. Expand it:

```
x̂ - ŷ = (x - y) + (x·δx - y·δy)
```

The second term, `x·δx - y·δy`, is the absolute error carried over from wherever x̂ and ŷ came from. Its *size* doesn't change because you subtracted — it's roughly bounded by `ε · max(|x|, |y|)` either way. What changes is the **denominator you're comparing it against**. The relative error of the result is:

```
relative error ≈ (x·δx - y·δy) / (x - y)
```

If x and y are close together, `x - y` is small, so the same absolute error now represents a *huge* fraction of the answer. If x and y are far apart, `x - y` is close to `max(|x|,|y|)` and the relative error stays roughly ε, same as any other operation. Nothing is wrong with the subtraction instruction — the operation is still correctly rounded to within half a ULP *of its own inputs*. The catastrophe is entirely about what those inputs were carrying in from earlier.

**Benign cancellation** is subtraction of values that carry no prior rounding error — say, two exactly-representable integers, or two floats you know are exact. `3.5 - 3.5` is exactly `0`, full stop, no amplification, because there was no hidden error to amplify. **Catastrophic cancellation** specifically means: the inputs are themselves already approximate (measured, computed, or accumulated through prior floating-point operations), they are close in value, and the subtraction promotes their pre-existing error to relative dominance in the result.

> **Common misconception:** "Floating-point subtraction is imprecise." No — subtraction is exact when both operands are representable and their difference is too (Sterbenz's lemma even guarantees *exact* results for many nearby-value subtractions). The imprecision was already sitting in the operands from earlier steps; subtraction's only crime is refusing to hide it anymore.

### Three classic cases

**1. The quadratic formula.** The textbook formula `x = (-b ± sqrt(b² - 4ac)) / 2a` is numerically unstable whenever `b² >> 4ac`, because then `sqrt(b² - 4ac) ≈ |b|`, and one of the two `±` branches computes `-b + sqrt(...)` or `-b - sqrt(...)` as a subtraction of two nearly-equal numbers.

Running `a=1, b=100000000, c=1` (roots should be roughly `-1e-8` and `-1e8`):

```
naive:  [ -7.450580596923828e-9, -100000000 ]
stable: [ -100000000,             -1e-8      ]
```

The naive small root, `-7.4505...e-9`, is wrong in its second significant digit — true value is `-1e-8`. That's roughly 25% relative error from a "correctly rounded" formula. The fix (the numerically stable rewrite): compute the root with the same sign as `b` first, avoiding the cancellation, then get the other root via the product-of-roots identity `r1 · r2 = c/a`:

```
q  = -0.5 * (b + sign(b) * sqrt(b² - 4ac))
r1 = q / a
r2 = c / q
```

No subtraction of nearby quantities ever happens. Same math, same inputs, dramatically different numerical behavior.

**2. `x² - y²` vs `(x + y)(x - y)`.** Algebraically identical. Numerically, not even close when x and y are near each other, because the naive form squares two big nearly-equal numbers (losing precision in the squaring) and then cancels, while the stable form computes `x - y` directly from the original, un-squared inputs — where it's often exact or nearly so — and then multiplies, which doesn't cancel:

```
x=100000.0001, y=100000
naive  x*x - y*y   = 20.000001907348633
stable (x+y)*(x-y) = 20.000000959949027
```

(True value: `x² - y²` with `x = 100000.0001` works out to `20.00000001...`, so the stable form is closer, and both are less accurate than you'd expect from "correctly rounded" arithmetic — but the naive form degrades faster as x and y converge.)

**3. Naive variance (sum-of-squares formula).** The one-pass formula `Var(X) = E[X²] - (E[X])²` looks efficient — one loop, running sums of `x` and `x²`. But when the mean is large relative to the spread of the data, `E[X²]` and `(E[X])²` are two huge, nearly-equal numbers, and subtracting them cancels almost everything useful:

```
data: 1000 points clustered around 1e8, spread of only ~1e-3
naive sum-of-squares variance:  -53.3013013013013
two-pass variance:               6.676695019910136e-7
```

The naive formula didn't just lose precision — it produced a **negative variance**, which is mathematically impossible (variance is a sum of squares, always ≥ 0). That's the tell-tale sign of catastrophic cancellation gone all the way wrong: an answer that violates an invariant the true math guarantees. The fix is the two-pass algorithm (compute the mean first, then sum `(x - mean)²` in a second pass) or, for streaming data where you can't store everything, Welford's online algorithm, which updates a running mean and sum-of-squared-deviations incrementally without ever subtracting two large similar numbers.

| Pattern | Naive (cancellation-prone) | Stable rewrite | Why it works |
|---|---|---|---|
| Difference of squares | `x*x - y*y` | `(x+y)*(x-y)` | Avoids squaring before subtracting; subtracts raw inputs instead |
| Quadratic small root | `(-b + sqrt(b²-4ac)) / 2a` | `q = -0.5*(b+sign(b)*sqrt(disc)); c/q` | Never subtracts two same-sign nearly-equal terms |
| Variance | `E[X²] - E[X]²` (one pass) | Two-pass: mean, then `Σ(x-mean)²`; or Welford's online update | Deviations are computed relative to the mean, not as leftovers of a giant subtraction |
| Summing many numbers | Left-to-right running sum | Pairwise (divide-and-conquer) sum or Kahan compensated sum | Limits how much any one round of error can compound |

### Error accumulation in loops and summation order

Cancellation is the dramatic, single-step version of a more general problem: **error accumulation**. Every floating-point addition rounds, and when you fold many values into a running accumulator one at a time, each rounding error can compound. In the worst case, naive left-to-right summation of N numbers accumulates error that grows roughly linearly with N.

Floating addition is also **not associative**: `(a + b) + c` can give a different bit pattern than `a + (b + c)`, because each parenthesization rounds at a different intermediate point. This isn't a rare corner case:

```
vals = [1, 1e16, -1e16, 1, 1e16, -1e16]
seqSum(vals)            = 0
seqSum(vals.reversed()) = 1
```

Same six numbers, same true mathematical sum, two different floating-point answers depending purely on the order you add them in. This is why compilers generally will not reorder floating-point additions under standard optimization flags (it would change results), and why parallel reduction (summing a large array across multiple threads/GPU cores) is a genuine reproducibility hazard: different thread counts or scheduling can produce a different summation order, hence a different rounding path, hence a *different final answer* for supposedly deterministic code. This is a real, practical source of run-to-run variance in GPU-trained ML models.

Two standard mitigations:

- **Pairwise (divide-and-conquer) summation**: recursively sum the left half and right half, then add the two partial sums. This bounds error growth to roughly `O(log N)` instead of `O(N)`, because no single accumulator ever absorbs the full magnitude imbalance of the whole array.
- **Kahan compensated summation**: keep a running "lost bits" compensation term `c` alongside the sum `s`. Each iteration, subtract the compensation from the next value before adding, then recover what got rounded off and fold it back in next time:

```js
function sumKahan(arr) {
  let s = 0, c = 0;
  for (const x of arr) {
    const y = x - c;       // correct the next value for what we lost last time
    const t = s + y;       // this addition may lose low-order bits of y
    c = (t - s) - y;       // recover exactly what got lost
    s = t;
  }
  return s;
}
```

Summing one million copies of `0.1` (exact expected total: `100000`):

```
naive sum  = 100000.00000133288
kahan sum  = 100000
pairwise sum = 100000
```

Naive summation is off in the 8th significant digit after a million additions. Both Kahan and pairwise summation recover the exact answer for this case. Neither is "more correct arithmetic" in the IEEE sense — each individual `+` in all three versions is still correctly rounded — they're different **algorithms** for combining N correctly-rounded operations so the accumulated error stays small instead of compounding.

```mermaid
flowchart TD
    A["Subtraction of two computed values"] --> B{"Are the operands<br/>close in magnitude?"}
    B -- "No, far apart" --> C["Relative error stays near ULP-scale.<br/>Not a cancellation risk."]
    B -- "Yes, nearby" --> D{"Are the operands themselves<br/>exact, or already approximate?"}
    D -- "Exact (integers, exact literals)" --> E["Benign cancellation.<br/>Result is exact or near-exact."]
    D -- "Approximate (measured / prior float ops)" --> F["Catastrophic cancellation risk.<br/>Rewrite algebraically to avoid the subtraction,<br/>or use a known-stable formula."]
```
**Nearby operands only turn dangerous when they're already carrying rounding error — check both conditions before you worry.**

## The workflow (copy this)

1. **Spot the subtraction.** Scan for `a - b` (or `a + (-b)`, or a sqrt/division chain that resolves to one) where `a` and `b` are computed quantities, not literals you typed by hand.
2. **Ask if they can be close.** For the actual input domain your code will see, can `a` and `b` land near each other? If they're always far apart in magnitude, there's no cancellation risk — skip to step 5.
3. **Ask if they're already approximate.** Are `a` and `b` themselves results of prior floating-point math, measurements, or accumulated sums? If both are exact integers or exact literals, cancellation here is benign — skip to step 5.
4. **Rewrite to avoid the subtraction, or bound the error.** Look for an algebraic identity that reaches the same answer without differencing two near-equal approximate quantities (difference-of-squares factoring, the stable quadratic root formula, two-pass or Welford variance). If summing many terms, switch to pairwise or Kahan summation instead of a naive running total.
5. **Verify against a higher-precision or exact reference.** Compute the same quantity with more bits (e.g., a BigInt/rational path, or just a case where you know the exact answer) and diff against your production formula on a case engineered to be adversarial — inputs deliberately close together, or a long accumulation loop. If your production formula produces a negative variance, a NaN where none belongs, or a wildly wrong low-order digit on the adversarial case, you found a live cancellation bug, not a hypothetical one.

## Produce the artifact

Run this in Node (or any JS runtime) to see all four classic cancellation patterns side by side, with real numbers:

```js
// 1. Difference of squares
function demo1(x, y) {
  console.log('naive  x*x - y*y   =', x*x - y*y);
  console.log('stable (x+y)*(x-y) =', (x+y)*(x-y));
}
demo1(100000.0001, 100000);

// 2. Quadratic formula, ill-conditioned (b >> sqrt(4ac))
function quadNaive(a, b, c) {
  const disc = Math.sqrt(b*b - 4*a*c);
  return [(-b + disc) / (2*a), (-b - disc) / (2*a)];
}
function quadStable(a, b, c) {
  const disc = Math.sqrt(b*b - 4*a*c);
  const sign = b >= 0 ? 1 : -1;
  const q = -0.5 * (b + sign * disc);
  return [q / a, c / q];
}
console.log(quadNaive(1, 1e8, 1));   // [-7.45e-9, -1e8]  — small root wrong
console.log(quadStable(1, 1e8, 1));  // [-1e8, -1e-8]     — small root correct

// 3. Variance: naive one-pass vs two-pass
function varianceNaive(data) {
  let sum = 0, sumSq = 0;
  for (const x of data) { sum += x; sumSq += x * x; }
  const mean = sum / data.length;
  return (sumSq - data.length * mean * mean) / (data.length - 1);
}
function varianceTwoPass(data) {
  const mean = data.reduce((a, x) => a + x, 0) / data.length;
  const sq = data.reduce((a, x) => a + (x - mean) ** 2, 0);
  return sq / (data.length - 1);
}

// 4. Kahan summation vs naive
function sumKahan(arr) {
  let s = 0, c = 0;
  for (const x of arr) {
    const y = x - c, t = s + y;
    c = (t - s) - y;
    s = t;
  }
  return s;
}
```

Try it on data engineered to be adversarial (large mean, tiny spread, for variance; a million small additions, for summation) and watch naive and stable versions diverge exactly as shown above.

## Pitfalls

- **Thinking "correctly rounded" means "no error can appear."** Each operation is correctly rounded relative to its own inputs. If those inputs already carry error, correct rounding of the operation does nothing to protect you — it faithfully computes the (now badly conditioned) subtraction of already-wrong numbers.
- **Assuming subtraction is the only cancellation site.** Addition of a large positive and large negative number is the same operation as subtraction in disguise — `a + (-b)` cancels exactly like `a - b`.
- **Trusting a "correct" formula from a math textbook.** The textbook derives formulas for correctness over the reals, not numerical stability in finite precision — the quadratic formula and one-pass variance are both mathematically exact and both numerically dangerous.
- **Reordering floating sums "for speed" without checking correctness.** Compiler optimizations and parallel reductions that reassociate additions change results, not just performance. If your code depends on bit-for-bit reproducibility, this is a real hazard, not paranoia.
- **Testing only with well-separated or well-behaved inputs.** Cancellation bugs hide until an adversarial input arrives (mean drifts up, two prices converge, a search algorithm's bracket narrows). Test explicitly with near-equal operands and long accumulation loops, not just typical-case data.
- **"Just add more decimal places" as a fix.** Extra precision (e.g. switching float32 to float64) shrinks ε and delays the problem but doesn't eliminate it structurally — a badly-conditioned formula fed close-enough inputs will still cancel catastrophically at any fixed precision. The fix is the algorithm, not the width.

## Terms used

- **Cancellation** — loss of significant digits when subtracting two nearby values.
- **Benign cancellation** — cancellation of exact or error-free operands; the result carries no amplified error.
- **Catastrophic cancellation** — cancellation of operands that already carry rounding/measurement error, amplifying that error's relative weight in the result.
- **Condition number** (informal use here) — how sensitive a formula's output is to small changes/errors in its input; an ill-conditioned formula (like the naive quadratic root or naive variance) massively amplifies small input errors.
- **Numerically stable rewrite** — an algebraically equivalent formula chosen specifically because it avoids operations (usually cancellation) that amplify floating-point error.
- **Pairwise summation** — divide-and-conquer summation that recursively sums halves of an array, bounding error growth to roughly O(log N).
- **Kahan summation** — a compensated summation algorithm that tracks and re-injects the low-order bits lost on each addition, keeping running error roughly constant instead of growing with N.
- **Welford's algorithm** — an online, single-pass algorithm for computing running mean and variance without ever forming a large sum-of-squares minus a large squared-mean.
- **Associativity (lack thereof)** — the property that `(a+b)+c` can differ in bit pattern from `a+(b+c)` in floating-point, because each grouping rounds at a different point.
- **Reproducibility hazard** — the practical consequence of non-associativity: parallel or reordered summation can produce different results across runs, threads, or hardware.

## Going deeper

Goldberg's *What Every Computer Scientist Should Know About Floating-Point Arithmetic* is the canonical treatment of everything in this lesson — its section on cancellation, and its worked derivation of the stable quadratic formula, is the original source most numerical-computing textbooks trace back to. It also formalizes the relative-error analysis sketched above (the `x·δx - y·δy` expansion) with full error bounds rather than the intuition-level version given here.

Kahan summation is named for William Kahan, the primary architect of the IEEE 754 standard itself (see Rung 3 and Rung 7) — it's worth noticing that the person who designed the rounding guarantees also designed one of the standard tools for managing the error those guarantees don't erase. Pairwise summation is the default summation strategy in several widely used numerical libraries (e.g. NumPy's `sum`) precisely because it gets most of Kahan's accuracy benefit at lower overhead.

The non-associativity / reproducibility angle connects forward to Rung 10: mixed-precision ML training relies on wide (float32) accumulators specifically to blunt this class of error when summing millions of low-precision products, and GPU non-determinism from reduction order is an active, practical concern in training reproducibility discussions.

## Check yourself

1. Why is `1000 - 999 = 1` from two ±1cm-error measurements a worse answer, relatively speaking, than either of the two original measurements alone?
2. What distinguishes "benign" cancellation from "catastrophic" cancellation — is it about the size of the numbers, or something else?
3. Why does the naive one-pass variance formula sometimes produce a mathematically impossible negative number?
4. Why can `(a + b) + c` and `a + (b + c)` produce different floating-point results, and why does that matter for parallel/GPU summation?
5. If switching from float32 to float64 shrinks the error in a cancellation-prone calculation, does that mean the calculation is now "fixed"? Why or why not?

<details>
<summary>Answers</summary>

1. Because the answer's *relative* error exploded even though its *absolute* error didn't change. The ±1cm measurement error is still ±1cm-ish in the difference, but now it's being compared against a result of only 1cm instead of 1000cm — so the same absolute uncertainty is now ~100%+ of the answer instead of ~0.1%.
2. It's about whether the operands already carry prior rounding/measurement error, not just whether they're numerically close. Subtracting two close, exact numbers is benign (no error to amplify); subtracting two close, already-approximate numbers is catastrophic (their existing error becomes dominant in the small result).
3. Because it computes `E[X²] - (E[X])²` as two independently rounded large numbers that are nearly equal when the data's mean is large relative to its spread — their difference is a small true value swamped by the rounding error each large term picked up, and that error can push the (mathematically always-nonnegative) result below zero.
4. Each parenthesization rounds at a different intermediate step, and rounding is not associative, so different groupings can land on different final bit patterns. In parallel/GPU summation, different thread counts or chunking produce different groupings/orders, so the same mathematical sum can come out as a different float on different runs or hardware — a real reproducibility hazard, not just a theoretical curiosity.
5. No. More precision (float64 vs float32) shrinks epsilon and delays how quickly a badly-conditioned formula degrades, but a formula that amplifies input error through cancellation will still amplify it — just needing closer inputs, or more loop iterations, to expose the problem again. The actual fix is an algebraically or algorithmically different, better-conditioned formula, not more bits.

</details>

## TL;DR

Every basic floating-point operation is correctly rounded relative to its own inputs — but subtracting two nearby values that are *already approximate* takes their pre-existing absolute error and divides it by a much smaller result, turning a small absolute error into a huge relative one. That's catastrophic cancellation, and it hides in innocent-looking formulas: the textbook quadratic formula, `x²-y²`, and naive one-pass variance are all mathematically correct and all numerically dangerous when their inputs converge. The fix is always the same shape — rewrite algebraically to avoid subtracting two near-equal approximate quantities (stable quadratic root, difference-of-squares factoring, two-pass or Welford variance) rather than trusting more precision to bail you out. The same error-accumulation logic applies to summing many numbers in a loop: naive running sums drift, and because floating addition isn't associative, summation order itself changes the answer — which is why pairwise and Kahan summation exist, and why parallel/GPU reductions are a genuine source of run-to-run irreproducibility.
