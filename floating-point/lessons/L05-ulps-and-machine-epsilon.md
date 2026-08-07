# ULPs and Machine Epsilon
> The tick marks on the float64 ruler aren't evenly spaced — they double in width every time you cross a power of two.

**Tier:** 5/10 - ULPs and Machine Epsilon | **Lesson handle:** `ulps-and-machine-epsilon`

## Intuition

Picture a tape measure where the millimeter marks near the "0" end are packed tight, but as you walk out toward "1,000,000" the marks get farther and farther apart — not randomly, but in a precise, doubling rhythm. That's float64. Near 1.0, adjacent representable numbers are about 2.22 × 10⁻¹⁶ apart. Near 1,000,000, adjacent representable numbers are about 1.16 × 10⁻¹⁰ apart — still tiny in absolute terms, but *proportionally* the same tightness. And near 2⁵², the gap between one float and the next is exactly 1.0, meaning float64 literally cannot represent every integer beyond that point.

Rung 4 showed you that individual floats are exact values and that rounding happens at the boundary — when you convert a decimal literal, or when an operation produces a result that doesn't land exactly on a representable value. This lesson gives you the vocabulary and the math to answer the question that naturally follows: *exact to how many decimal digits, and how far off can rounding actually push a result?* That vocabulary is ULP (unit in the last place) and machine epsilon. They're the ruler's tick spacing, formalized.

## What's actually happening

### Binades: the ruler stretches at every power of two

Recall from Rung 2 and Rung 3: every finite nonzero float is stored as ±1.f × 2^e, where `f` is the 52-bit fraction (for float64) and `e` is the unbiased exponent. Within a fixed exponent `e`, the 52 fraction bits let you count from `1.0000...0 × 2^e` up to `1.1111...1 × 2^e` in 2^52 equal steps. That entire exponent range — one power-of-two interval, like [1.0, 2.0) or [2.0, 4.0) or [1024.0, 2048.0) — is called a **binade**.

Inside a binade, the spacing between adjacent floats is constant: it's `2^e / 2^52 = 2^(e-52)`. But step across a binade boundary — say from just below 2.0 into [2.0, 4.0) — and the exponent increments, which *doubles* the spacing. This is the entire mechanism behind "the ruler stretches." It isn't a metaphor for something fuzzier underneath; it's the direct, mechanical consequence of a fixed-width fraction field multiplying a doubling exponent.

```mermaid
flowchart LR
    A["[1.0, 2.0)<br/>e = 0<br/>spacing = 2^-52"] --> B["[2.0, 4.0)<br/>e = 1<br/>spacing = 2^-51"]
    B --> C["[4.0, 8.0)<br/>e = 2<br/>spacing = 2^-50"]
    C --> D["...<br/>each binade doubles<br/>the previous spacing"]
```
**Every binade holds exactly 2^52 representable floats, but each successive binade covers double the numeric range — so the gap between neighbors doubles too.**

### ULP: the gap between neighbors, right here

**ULP (unit in the last place)** is the distance between two adjacent representable floats *at a specific value*. It's not one fixed number — it's a function of magnitude, because of binades. `ulp(x)` for a float64 in binade `[2^e, 2^(e+1))` is `2^(e-52)`.

Worked example — ULP at 1.0:
- 1.0 = 1.0000...0 × 2⁰, so e = 0.
- ulp(1.0) = 2^(0-52) = 2⁻⁵² ≈ 2.220446049250313 × 10⁻¹⁶.
- The very next representable float above 1.0 is 1.0 + 2⁻⁵², which in bits is 0x3FF0000000000000 with the last mantissa bit flipped to 1 (0x3FF0000000000001).

Worked example — ULP at 1024.0:
- 1024 = 2¹⁰, so as 1.f × 2^e it's 1.0 × 2¹⁰, e = 10.
- ulp(1024.0) = 2^(10-52) = 2⁻⁴² ≈ 2.27 × 10⁻¹³.
- That's roughly a thousand times coarser than ulp(1.0) — because 1024 is roughly a thousand times bigger, and relative spacing holds steady across binades.

Worked example — ULP at 0.1:
- 0.1 in binary is 1.100110011...₂ × 2⁻⁴ (from Rung 1's repeating-fraction expansion), so e = -4.
- ulp(0.1) = 2^(-4-52) = 2⁻⁵⁶ ≈ 1.39 × 10⁻¹⁷.
- This is the granularity Rung 4 was implicitly relying on: the stored 0.1 is off from true 0.1 by roughly half a ULP at that magnitude, i.e., on the order of 10⁻¹⁷ — which is exactly the kind of error that later got amplified into a visible 10⁻¹⁷-ish discrepancy after addition.

### Machine epsilon: ULP(1.0), promoted to a named constant

**Machine epsilon** is simply ulp(1.0) — the gap between 1.0 and the next larger representable float. For float64 it's 2⁻⁵² ≈ 2.220446049250313 × 10⁻¹⁶, exposed in JavaScript as `Number.EPSILON`. For float32 it's 2⁻²³ ≈ 1.19 × 10⁻⁷ (23 mantissa bits instead of 52).

Why pin the definition to 1.0 specifically, rather than some other value? Because 1.0 is the canonical "unit magnitude" — machine epsilon becomes the standard yardstick for *relative* error: for any normal float `x`, the relative spacing `ulp(x)/x` is between epsilon/2 and epsilon (it varies slightly depending on where `x` sits within its binade), so epsilon tells you, to within a factor of 2, "how fine is the grain at any given scale" without having to recompute ulp(x) from scratch every time. This is why `Number.EPSILON` shows up constantly in tolerance-comparison code (which Rung 9 will formalize) — it's a stand-in for "the smallest relative distinction float64 can reliably make."

> **Common misconception:** "Machine epsilon is the smallest representable float, or the smallest positive number greater than zero." No — that's a different, much smaller quantity (the smallest subnormal, covered in Rung 6). Machine epsilon is the gap *at 1.0*, not the gap at 0. Confusing the two leads to wildly wrong tolerance thresholds — using the smallest-subnormal value as an equality tolerance will accept comparisons that are off by a relative error a hundred orders of magnitude too large for most computed results.

### Absolute error vs. relative error

Because binades stretch, ULP is fundamentally about *relative* error, not absolute error. A fixed absolute tolerance like "off by less than 0.0001" is far tighter than a single ULP at magnitude 10⁹ (so it rejects results that are only a rounding error apart) and yet spans an enormous number of representable floats near 10⁻⁹ (so it accepts results that are wildly different in relative terms). Concretely:

| Magnitude | ulp(x) ≈ | 1 ULP as % of x |
|---|---|---|
| 1.0 | 2.22 × 10⁻¹⁶ | ~2.22 × 10⁻¹⁴ % |
| 1,000,000 | 1.16 × 10⁻¹⁰ | ~1.16 × 10⁻¹⁴ % |
| 0.000001 | 2.12 × 10⁻²² | ~2.12 × 10⁻¹⁴ % |

Notice the last column barely moves. That's the entire point of measuring error in ULPs (or equivalently, relative to epsilon) instead of in fixed absolute units: it's magnitude-independent, so "this result is accurate to within 2 ULPs" means roughly the same thing whether the result is 3 or 3,000,000.

### The integer cliff at 2^52

Push the magnitude high enough and ulp(x) eventually reaches 1.0 — and beyond that, keeps doubling past 1.0. Set ulp(x) = 1: `2^(e-52) = 1` means `e = 52`, i.e., x = 2⁵² = 4,503,599,627,370,496. At that exact binade, adjacent representable floats are exactly 1 integer apart, and every integer in [2⁵², 2⁵³) is still representable. But cross into the next binade, [2⁵³, 2⁵⁴), and ulp becomes 2, meaning only *every other* integer is representable — odd integers in that range simply don't exist as float64 values; they get rounded to the nearest even one.

This is why `Number.MAX_SAFE_INTEGER` in JavaScript is 2⁵³ − 1, not 2⁵³: it's the largest integer for which *that* integer and its neighbor are still guaranteed exactly 1 apart. Rung 9 will build directly on this fact for safe integer comparison and ID handling; the point to bank here is that the "integer cliff" isn't a special rule bolted onto floats — it's the exact same binade-doubling mechanism you just derived, evaluated at one particular exponent.

### Significant decimal digits

Machine epsilon also answers a very practical question: "how many decimal digits of a float64 can I trust?" With 52 fraction bits plus the implicit leading 1, float64 carries 53 bits of relative precision. Converting: `53 × log₁₀(2) ≈ 15.95`. That's why float64 is described as having **about 15–17 significant decimal digits**:
- 15 digits are *always* safe — any two float64 values that differ will show a difference by the 15th significant digit.
- 17 digits are *sufficient to round-trip* — printing a float64 with 17 significant decimal digits and parsing it back always recovers the exact original bit pattern (this is the fact Rung 4 used when it said 17 digits always round-trip; now you know it's derived from the same 53-bit precision budget, not a separate coincidence).
- Digits beyond 17 are decorative — they don't correspond to any additional stored information.

float32's 24 bits of precision (23 fraction + implicit 1) gives `24 × log₁₀(2) ≈ 7.2`, hence the familiar "float has about 7 significant digits" rule of thumb; that comparison is set up here and paid off in full in Rung 10.

## The workflow (copy this)

When you need to reason about "how precise is this float, right here":

1. **Find the binade.** Write the value as 1.f × 2^e (Rung 2's normalized form). `e` is what you need.
2. **Compute ulp(x) = 2^(e-52)** for float64 (use `e-23` for float32).
3. **Convert to relative error** if comparing across magnitudes: `ulp(x)/x` is roughly epsilon (within a factor of 2), regardless of `e`. This is the number to reach for when you want a magnitude-independent sense of "how coarse is the grain here."
4. **If you need machine epsilon specifically** (the ulp at 1.0, used as the standard relative-error yardstick), it's a language constant — don't recompute it: `Number.EPSILON` in JavaScript, `sys.float_info.epsilon` in Python, `f64::EPSILON` in Rust.
5. **Sanity-check against the digit budget.** ~15–17 significant decimal digits for float64, ~7 for float32. If your computation needs more precision than that in decimal terms, no amount of clever coding recovers it — you need a wider format (Rung 10) or a different representation entirely (Rung 9, for money and big integers).

## Produce the artifact

Work this out by hand, then verify:

1. Pick three magnitudes: 1.0, 1,000,000.0, and 0.001. For each, determine the binade exponent `e` (write the value as 1.f × 2^e), then compute ulp(x) = 2^(e−52) as a decimal number.
2. For each of the three, compute ulp(x)/x and confirm all three ratios are within a factor of 2 of `Number.EPSILON` (2.220446049250313e-16).
3. In a JS console (or any float64 language), confirm each ulp value directly:
   ```js
   1.0 + Number.EPSILON !== 1.0        // true — smallest step that moves 1.0
   1.0 + Number.EPSILON / 2 === 1.0    // true — half a ULP rounds back down (ties-to-even, Rung 7)
   (2**52) === (2**52) + 1             // false — ULP is still 1 here, +1 is representable
   (2**53) === (2**53) + 1             // true — ULP is 2 here, so +1 rounds away
   (2**53) === (2**53) + 2             // false — +2 is exactly representable
   ```
   Note the middle example: at exactly 2⁵², ulp is still 1 (that binade runs from 2⁵² to 2⁵³), so 2⁵² + 1 *is* representable and the equality is false there — the cliff starts at 2⁵³, not 2⁵². Confirm this distinction yourself rather than taking it on faith; it's the single most common off-by-one in this territory.
4. Write down, in your own words, why "15–17 significant digits" is really one fact (53 bits of precision) expressed two ways (safe-always vs. round-trips), not two unrelated facts.

## Pitfalls

- **Treating machine epsilon as a universal absolute tolerance.** `Number.EPSILON` is the relative spacing near 1.0. Using it as a flat absolute cutoff (`Math.abs(a - b) < Number.EPSILON`) silently fails for any `a, b` far from 1.0 — at magnitude 10⁸ the actual ULP is many orders of magnitude larger than epsilon, so real, unavoidable rounding differences will exceed that tolerance and false-negative your comparison. Rung 9 covers the fix (scale the tolerance by magnitude).
- **Confusing ULP with "the smallest possible float."** ULP is a *local, relative* gap that depends on where you are on the number line. It is unrelated to `Number.MIN_VALUE` (the smallest positive subnormal), which is a single fixed number near zero. See the misconception callout above.
- **Assuming precision loss is uniform.** Because spacing doubles every binade, a computation that's fine at small magnitudes can quietly lose more absolute precision as intermediate values grow — this is part of why summation order matters (previewed here, fully developed in Rung 8's catastrophic cancellation).
- **Forgetting float32 has a different epsilon.** 2⁻²³, not 2⁻⁵². Code that hardcodes a float64-derived tolerance constant while operating on float32 data (common in graphics and ML pipelines, Rung 10) will be far too strict.
- **Off-by-one on the integer cliff.** As shown in the artifact section, the cliff begins at 2⁵³, not 2⁵². 2⁵² itself is still inside a binade with ULP = 1.

## Terms used

- **ULP (unit in the last place):** the gap between a float and its next representable neighbor at that magnitude; `ulp(x) = 2^(e-52)` for float64 where `e` is x's binade exponent.
- **Binade:** the set of floats sharing one exponent value — a half-open interval `[2^e, 2^(e+1))` containing exactly 2^52 (float64) evenly-spaced representable values.
- **Machine epsilon:** `ulp(1.0)`; 2⁻⁵² for float64 (`Number.EPSILON`), 2⁻²³ for float32. The standard relative-precision yardstick.
- **Relative error:** error expressed as a fraction of the true value (`error/x`), magnitude-independent — contrast with absolute error, which is not.
- **Significant decimal digits:** how many leading decimal digits of a float's value are meaningful; ~15-17 for float64, ~7 for float32, derived from `bits_of_precision × log₁₀(2)`.
- **Integer cliff (2^53):** the magnitude beyond which not every integer is representable in float64, because ULP exceeds 1 there; `Number.MAX_SAFE_INTEGER = 2^53 - 1`.

## Going deeper

- Goldberg's *What Every Computer Scientist Should Know About Floating-Point Arithmetic* formalizes ULP and relative error rigorously in its "Rounding Error" section — the source this whole lesson traces back to, and worth reading directly once the mechanics here feel solid.
- IEEE 754-2008/2019 defines the format parameters (52/23 mantissa bits) that fix epsilon's exact value for each format; Rung 10 revisits this table for float16 and bfloat16.
- Language references for the actual constants: `Number.EPSILON` (JS), `sys.float_info.epsilon` (Python), `std::numeric_limits<double>::epsilon()` (C++), `f64::EPSILON` (Rust) — worth confirming they all agree it's 2⁻⁵².

## Check yourself

1. Why does ulp(1,000,000.0) come out roughly a million times larger than ulp(1.0), rather than being the same for all "large-ish" numbers?
2. What's the difference between machine epsilon and `Number.MIN_VALUE`, and why does confusing them break tolerance-based comparisons?
3. Why is "15–17 significant decimal digits" really one underlying fact rather than two separate ones?
4. At exactly x = 2⁵³, is x + 1 representable as a distinct float64 value? Why or why not, and how does that differ at x = 2⁵²?
5. If you only had absolute-error tolerance available (no relative-error concept), what would go wrong comparing a result near 10⁻⁸ versus a result near 10⁸ with the same fixed tolerance?

<details>
<summary>Answers</summary>

1. Spacing within a binade is `2^(e-52)`, and `e` for 1,000,000 is about 19 (since 2¹⁹ ≈ 524,288 and 2²⁰ ≈ 1,048,576), versus `e = 0` for 1.0 — a difference of ~20 in the exponent means the spacing differs by a factor of 2²⁰ ≈ 1,000,000. It's not "large-ish" that matters, it's the specific binade, which is why ULP must be computed per-value, not looked up from a size category.
2. Machine epsilon is `ulp(1.0)` — the gap between 1.0 and its next neighbor, used as a relative-precision yardstick applicable (approximately) at any magnitude. `Number.MIN_VALUE` is the smallest positive representable float overall (a subnormal near zero, covered in Rung 6) — a fixed absolute floor, unrelated to relative precision anywhere else on the number line. Using MIN_VALUE as a comparison tolerance would accept almost any two distinct floats as "equal" nowhere except right at zero, while using it elsewhere is meaningless.
3. Both numbers come from the same 53 bits of stored precision (52 fraction bits + 1 implicit bit). 15 digits is the floor of `53 × log₁₀(2)` rounded down conservatively (always-safe distinguishability), 17 digits is the ceiling needed to guarantee any float64 round-trips through decimal text exactly. Same bit budget, two different guarantees about what you can do with it.
4. At x = 2⁵³, x is the start of a new binade where ulp = 2, so x + 1 rounds to x itself — not representable as distinct. At x = 2⁵², the binade still has ulp = 1 (that binade spans [2⁵², 2⁵³)), so x + 1 = 2⁵² + 1 is exactly representable and distinct from x.
5. Near 10⁻⁸, a fixed tolerance like 1e-6 would be far larger than the actual values involved, so it would call almost anything "equal" (false positives, tolerance too loose relative to the actual magnitude). Near 10⁸, that same 1e-6 tolerance is far smaller than a single ULP at that magnitude, so it would reject even bit-identical or trivially-rounded results as "not equal" (false negatives, tolerance too tight relative to the actual magnitude). One fixed absolute number can't be simultaneously right at both scales.

</details>

## TL;DR

ULP (unit in the last place) is the gap between a float and its nearest representable neighbor, and that gap isn't constant — it doubles at every power-of-two binade boundary, because a fixed 52-bit fraction field covers a doubling range at each successive exponent. Machine epsilon is just ulp(1.0) (2⁻⁵² for float64, `Number.EPSILON`), promoted to a named constant because it's the standard relative-error yardstick — relative error stays roughly constant across magnitudes even though absolute ULP size doesn't. Float64's 53 bits of precision (52 stored + 1 implicit) work out to roughly 15–17 significant decimal digits and to an "integer cliff" at 2⁵³ where ULP first exceeds 1 and odd integers stop being representable. Every number in this lesson is a direct, mechanical consequence of the bit layout from Rung 3 — nothing here is a separate rule bolted on top.
