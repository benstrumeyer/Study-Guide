# Floating Point — The Route Up

Ten rungs from "0.1 + 0.2 looks broken" to architect-level judgment about number representation. Each rung assumes only the rungs below it. Canon: Goldberg, *What Every Computer Scientist Should Know About Floating-Point Arithmetic*.

## Rung 1 — Binary Fractions
**Concepts:** place value in base 2 to the right of the point; converting decimal fractions to binary by repeated doubling; which fractions terminate in binary (denominator a power of 2) and which repeat forever (0.1 = 0.0001100110011...₂); the core fact that most decimal literals cannot be stored exactly.

**Handle:** *0.1 is to binary what 1/3 is to decimal — a repeating fraction that has to be cut off somewhere.*

Lesson: [L01 — Binary Fractions](./lessons/L01-binary-fractions.md)

## Rung 2 — Scientific Notation in Base 2
**Concepts:** normalized scientific notation (±1.f × 2^e); sign / exponent / significand as the three things any float must store; the implicit leading 1; why normalization makes representations unique; fixed-point vs floating-point and why floating wins for range.

**Handle:** *A float is just binary scientific notation frozen into a fixed number of bits.*

Lesson: [L02 — Scientific Notation in Base 2](./lessons/L02-scientific-notation-base2.md)

## Rung 3 — The IEEE 754 Bit Layout
**Concepts:** float64 = 1 sign + 11 exponent + 52 mantissa bits; float32 = 1 + 8 + 23; exponent bias (1023 / 127) and why bias beats two's complement for comparison; decoding a float from raw hex by hand; worked bit-level example (decode 0x3FE0000000000000 → 0.5, encode 6.25); reserved exponent patterns (all-zeros, all-ones) foreshadowing specials.

**Handle:** *Sign bit, biased exponent, fraction — read left to right, add the invisible leading 1, done.*

Lesson: [L03 — The IEEE 754 Bit Layout](./lessons/L03-ieee754-bit-layout.md)

## Rung 4 — Why 0.1 + 0.2 !== 0.3
**Concepts:** the exact bit patterns stored for 0.1, 0.2, and 0.3; three separate roundings (two literals, one addition) versus one (the 0.3 literal); the sum landing one ULP above the stored 0.3; every finite float is an exact rational — error lives in conversions and operations, not in the numbers; round-tripping and why 17 significant digits always round-trip float64.

**Handle:** *Floats aren't fuzzy — every float is exact; it's the conversions and operations that round.*

Lesson: [L04 — Why 0.1 + 0.2 Is Not 0.3](./lessons/L04-why-point-one-plus-point-two.md)

## Rung 5 — ULPs and Machine Epsilon
**Concepts:** unit in the last place (ULP) as the gap between adjacent floats; machine epsilon (2^-52 for float64, `Number.EPSILON`) as the ULP at 1.0; binades — spacing doubles at every power of 2; absolute vs relative error; spacing at 2^52 is exactly 1 (integers start skipping); ~15-17 significant decimal digits for float64.

**Handle:** *Floats are a ruler whose tick marks stretch: twice as far apart every time you cross a power of two.*

Lesson: [L05 — ULPs and Machine Epsilon](./lessons/L05-ulps-and-machine-epsilon.md)

## Rung 6 — The Edge Zoo: Specials and Subnormals
**Concepts:** the reserved exponent patterns from Rung 3 cashed out — ±Infinity (all-ones exponent, zero mantissa), NaN (all-ones exponent, nonzero mantissa), quiet vs signaling NaN, why NaN !== NaN; ±0, where signed zero is observable (1/-0 = -Infinity), and why it exists; subnormals (denormals): all-zeros exponent, no implicit 1, gradual underflow filling the gap around zero; overflow and underflow behavior; the subnormal performance cliff.

**Handle:** *The two reserved exponent patterns buy you an entire zoo: infinities, NaNs, signed zero, and a gentle ramp down to nothing.*

Lesson: [L06 — Special Values and Subnormals](./lessons/L06-special-values-and-subnormals.md)

## Rung 7 — Rounding Modes and Correct Rounding
**Concepts:** the four IEEE 754 rounding modes (nearest-ties-to-even, toward zero, toward +∞, toward -∞); why ties-to-even avoids statistical drift; correctly rounded basic operations — +, -, ×, ÷, sqrt are as-if-computed-exactly-then-rounded; the half-ULP error bound per operation; guard/round/sticky bits as the mechanism; double rounding as a hazard; why transcendental functions (sin, exp) are not guaranteed correctly rounded.

**Handle:** *IEEE promises each basic operation is the infinitely precise answer, rounded once — half a ULP of error, never more.*

Lesson: [L07 — Rounding Modes and Correct Rounding](./lessons/L07-rounding-modes.md)

## Rung 8 — Catastrophic Cancellation and Error Propagation
**Concepts:** benign vs catastrophic cancellation — subtracting nearby values promotes old rounding error to relative prominence; classic cases and stable rewrites: the quadratic formula, x² - y² vs (x+y)(x-y), variance via the naive sum-of-squares formula; error accumulation in loops; summation order, pairwise summation, Kahan compensated summation; why floating addition is not associative and what that means for parallelism and reproducibility.

**Handle:** *Subtraction doesn't create error — it strips away the correct digits and leaves the old error wearing the crown.*

Lesson: [L08 — Catastrophic Cancellation](./lessons/L08-catastrophic-cancellation.md)

## Rung 9 — Comparing Floats and Exact Domains
**Concepts:** when === is safe (values assigned not computed, integer arithmetic within range, sentinel checks); why bare absolute epsilon fails at both scale extremes; combined relative + absolute tolerance comparison; ULP-distance comparison; exact integer arithmetic in floats up to 2^53 — Number.MAX_SAFE_INTEGER and the 2^53 cliff (JSON ids, database keys); money: cents-as-integers, BigInt, decimal types (arbitrary-precision decimal libraries, SQL DECIMAL/NUMERIC) and how to pick; keeping exactness at system boundaries (APIs, schemas, serialization).

**Handle:** *Floats hold every integer up to 2^53 exactly — inside that fence compare with ==; outside it, or with money, change representations, not tolerances.*

Lesson: [L09 — Safe Comparison, Safe Integers, and Money](./lessons/L09-safe-comparison-and-money.md)

## Rung 10 — Precision as a Design Decision
**Concepts:** the format zoo compared — float64, float32, float16 (IEEE binary16), bfloat16 (float32's 8-bit exponent, 7-bit mantissa): range vs precision trade; why ML training tolerates low precision but demands range (gradients), making bfloat16 the training workhorse; mixed-precision training — low-precision multiply, wide accumulate, master weights in float32; loss scaling for float16 and why bfloat16 mostly skips it; non-associativity and run-to-run reproducibility on GPUs; picking a representation per workload (simulation vs graphics vs ML vs finance); Goldberg's paper as the canon and how to apply its error analysis in review.

**Handle:** *Precision is a budget: spend mantissa bits where errors compound, spend exponent bits where magnitudes swing — and write the choice down.*

Lesson: [L10 — Precision as a Design Decision](./lessons/L10-precision-as-design-decision.md)
