# Floating Point — Dictionary

Alphabetized terms drawn from the [[floating-point/concepts.md]] ladder, with obvious siblings added for context.

**Absolute error** — the raw difference between a computed value and the true value (|computed − exact|), with no scaling by magnitude. It's the wrong tool for judging float error across many magnitudes, which is why relative error and ULP distance matter more.

**Associativity (loss of, in floating-point addition)** — floating-point addition is not associative: (a + b) + c can differ from a + (b + c) because each intermediate sum rounds separately. This is why summation order matters for accuracy and why parallel/GPU reductions can give run-to-run-different results.

**Bfloat16** — a 16-bit float format with float32's 8-bit exponent but only a 7-bit mantissa. It trades precision for keeping float32's huge dynamic range, which is why it's the ML training workhorse: gradients need range more than precision.

**BigInt** — a JavaScript numeric type for arbitrary-precision integers, stored separately from `Number`/float64. It's one way to keep exact integer arithmetic past the 2^53 safe-integer boundary.

**Binade** — the range of float values between one power of two and the next (e.g., [1, 2) or [2, 4)). Within a binade the spacing between adjacent floats is constant; it doubles at every binade boundary.

**Catastrophic cancellation** — when subtracting two nearly equal floating-point values, the leading (correct) digits cancel and whatever rounding error was already present in the operands becomes relatively huge in what's left. The subtraction itself is exact; it just exposes error that was already there.

**Cents-as-integers** — a money-representation strategy that stores amounts as integer cents (or the smallest currency unit) instead of fractional dollars in a float, sidestepping binary-fraction rounding entirely for currency math.

**Correctly rounded** — the IEEE 754 guarantee that the four basic operations (+, −, ×, ÷) and square root return the result as if computed with infinite precision and then rounded once, per the active rounding mode. This bounds the error of any single basic operation to at most half a ULP.

**Decimal type (arbitrary-precision decimal)** — a numeric representation (e.g., SQL `DECIMAL`/`NUMERIC`, or a software decimal library) that stores digits in base 10 rather than base 2, so decimal fractions like 0.1 are exact. Standard for money and other domains where base-10 exactness matters more than speed.

**Double rounding** — the accuracy hazard that occurs when a value is rounded once to an intermediate precision and then rounded again to a final precision; the two roundings combined can produce a different (and worse) result than rounding directly from the exact value.

**Exponent** — the power-of-two scaling field in a float's bit layout, stored in biased form. It positions the binade the value lives in.

**Exponent bias** — a fixed offset (1023 for float64, 127 for float32) added to the true exponent before storage, so the stored exponent field is always a non-negative integer. This lets floats of the same sign compare correctly using ordinary integer comparison on their bit patterns.

**Fixed-point representation** — a numeric format that reserves a fixed number of bits for the fractional part at a constant scale, rather than letting the "point" float via an exponent. Simpler and exact within its scale, but has far less dynamic range than floating-point.

**Float16 (IEEE binary16)** — the IEEE 754 half-precision format: 1 sign bit, 5 exponent bits, 10 mantissa bits. Its narrow exponent range makes it prone to overflow/underflow in ML training, which is why loss scaling exists for it.

**Float32** — the IEEE 754 single-precision format: 1 sign bit, 8 exponent bits, 23 mantissa bits, giving roughly 7 decimal digits of precision.

**Float64** — the IEEE 754 double-precision format: 1 sign bit, 11 exponent bits, 52 mantissa bits, giving roughly 15–17 decimal digits of precision. This is what JavaScript's `Number` and most languages' default `double` use.

**Floating-point representation** — storing a number as sign, exponent, and significand (±1.f × 2^e) so the position of the "binary point" varies with the exponent, trading a fixed total number of significant bits for a very wide dynamic range.

**Goldberg, David** — author of *What Every Computer Scientist Should Know About Floating-Point Arithmetic* (1991), the canonical reference for IEEE 754 error analysis and this study guide's named canon text.

**Gradual underflow** — the behavior IEEE 754 provides via subnormal numbers: instead of jumping straight from the smallest normal float to zero, values fade out with decreasing precision, softening what would otherwise be an abrupt underflow to zero.

**Guard bit** — an extra bit of precision kept during an arithmetic operation, beyond the final stored width, so that rounding can be decided correctly. One of the three bits (guard, round, sticky) hardware uses to implement correct rounding.

**IEEE 754** — the IEEE standard defining binary floating-point formats (float16/32/64), their bit layouts, special values, and rounding rules. It's the specification this entire guide is about.

**Implicit leading bit** — in a normalized float, the leading "1" before the binary point (1.f × 2^e) is never stored — it's implied — which recovers one extra bit of effective precision. Subnormal numbers are the exception: they have no implicit leading 1.

**Infinity (±Infinity)** — the IEEE 754 special value produced by overflow or division by a nonzero number by zero, encoded as an all-ones exponent with a zero mantissa. The sign bit distinguishes +Infinity from −Infinity.

**Kahan, William** — the primary architect of the IEEE 754 standard and namesake of Kahan summation, a compensated-summation algorithm for reducing floating-point error accumulation.

**Kahan summation** — an algorithm that tracks a running compensation term to recover precision lost to rounding when summing a long sequence of floats, reducing error far below naive left-to-right summation.

**Machine epsilon** — the gap (ULP) between 1.0 and the next representable float above it: 2^-52 for float64, exposed in JavaScript as `Number.EPSILON`. It's the standard reference point for relative rounding error.

**Mantissa (significand)** — the fractional-precision bits of a float (52 bits in float64, 23 in float32), interpreted with an implicit leading 1 as 1.f. It determines precision, as distinct from the exponent, which determines range.

**Mixed-precision training** — an ML training technique that does the bulk of multiply-accumulate work in a low-precision format (float16/bfloat16) for speed, while keeping "master weights" and/or accumulations in float32 to avoid precision loss compounding over many updates.

**NaN (Not a Number)** — the IEEE 754 special value for undefined results (e.g., 0/0, ∞−∞), encoded as an all-ones exponent with a nonzero mantissa. By design, NaN compares unequal to everything, including itself, which is why `NaN !== NaN`.

**Normalized scientific notation** — writing a float as ±1.f × 2^e with exactly one nonzero digit before the binary point. Normalization is what makes a given value's bit representation unique (aside from the zero/subnormal exceptions).

**Number.EPSILON** — JavaScript's built-in constant for machine epsilon at float64 precision (2^-52 ≈ 2.22e-16), commonly (and often incorrectly, without scaling) used as a fixed tolerance in float comparisons.

**Number.MAX_SAFE_INTEGER** — JavaScript's constant for 2^53 − 1, the largest integer float64 can represent such that it and all smaller integers are exact and uniquely addressable. Past 2^53, floats start skipping integers.

**Overflow** — when a computation's true result exceeds the largest representable finite float magnitude, IEEE 754 rounds it to ±Infinity (under default rounding) rather than wrapping or erroring.

**Pairwise summation** — a summation strategy that recursively sums a sequence in balanced halves rather than strictly left to right, reducing accumulated rounding error compared to naive sequential summation without the extra bookkeeping of Kahan summation.

**Quiet NaN** — a NaN variant that propagates silently through further arithmetic without raising an exception; the default NaN produced by most invalid operations (e.g., 0/0).

**Relative error** — the difference between a computed and exact value, scaled by the magnitude of the exact value (|computed − exact| / |exact|). Because float spacing scales with magnitude, relative error — not absolute error — is what's roughly constant across a float's range.

**Repeating binary fraction** — a decimal fraction whose binary expansion never terminates, like 0.1 = 0.0001100110011...₂. Most finite decimal literals are repeating binary fractions, which is the root cause of "decimal numbers don't store exactly" in floating-point.

**Round bit** — the second of the three extra precision bits (guard, round, sticky) used during arithmetic to determine which way to round; it holds the bit immediately after the guard bit.

**Round-to-nearest, ties-to-even** — the IEEE 754 default rounding mode: round to the closest representable value, and when exactly halfway between two, round to whichever has an even last bit. The tie-breaking rule (also called banker's rounding) avoids the statistical upward or downward drift that always-round-up or always-round-down ties would cause.

**Round-tripping** — converting a float to a decimal string and back and getting the exact same bit pattern. Float64 always round-trips with 17 significant decimal digits (sometimes fewer), which is why serialization formats need enough digits of precision.

**Rounding mode** — the IEEE 754-specified rule for how an operation's infinite-precision result is mapped to the nearest representable float. The standard defines four: round-to-nearest-ties-to-even (default), round toward zero (truncation), round toward +∞, and round toward −∞.

**Signaling NaN** — a NaN variant intended to raise an exception or trap when used in an operation, as opposed to a quiet NaN, which propagates silently. Rarely used directly in most application code.

**Sign bit** — the single bit in a float's layout indicating positive (0) or negative (1). It's independent of the exponent and mantissa, which is why floats support a signed zero.

**Signed zero** — IEEE 754 distinguishes +0 and −0 as separate bit patterns that compare equal (+0 === −0) but behave differently in some operations — most visibly, 1/+0 = +Infinity while 1/−0 = −Infinity.

**Sticky bit** — the third of the three extra precision bits used during arithmetic; it's set if any nonzero bits were discarded beyond the guard and round bits, letting the rounding logic distinguish an exact halfway case from one that's slightly past halfway.

**Subnormal number (denormal)** — a float with the all-zeros exponent field and a nonzero mantissa, interpreted without the implicit leading 1. Subnormals fill the gap between the smallest normal float and zero, trading away some precision for gradual underflow, and are notoriously slow on some hardware (the "subnormal performance cliff").

**ULP (unit in the last place)** — the gap between a float and the next representable float in the same direction; the fundamental unit for measuring floating-point rounding error. ULP size doubles at every binade boundary, so it's really a measure of relative, not absolute, error.

**ULP-distance comparison** — comparing two floats by counting how many representable floats apart they are, rather than by a fixed epsilon. It naturally scales with magnitude the way ULP spacing does, making it more robust than absolute-epsilon comparison across a wide range of values.

**Underflow** — when a computation's true result is smaller in magnitude than the smallest representable subnormal float, it rounds to zero (signed, per the sign of the true result).
