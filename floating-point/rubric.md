# Floating Point — Rate Yourself 1-10

Read each level top to bottom. Your level is the highest one where *every* descriptor is true of you without looking anything up.

## Level 1 — Binary Fractions
- You know computers store numbers in binary, but you assume decimals like 0.1 store exactly.
- You have seen `0.1 + 0.2 !== 0.3` (or a weird `.000000000000004` tail) and it felt like a bug in the language.
- You could not write 0.5 or 0.25 as a binary fraction on paper.

## Level 2 — Knows the Layout Exists
- You can write simple values like 0.5, 0.75, 0.1 as binary fractions on paper and can say which terminate and which repeat.
- You know a float is stored as sign + exponent + mantissa, though you could not decode raw bits by hand.
- You can explain in one sentence why 0.1 cannot be stored exactly in binary.

## Level 3 — Can Decode Bits
- You can decode a float64 (or float32) from its raw bits by hand: extract sign, apply the exponent bias, restore the implicit leading 1.
- You know float64 is 1 + 11 + 52 bits and float32 is 1 + 8 + 23 bits.
- You can explain scientific notation in base 2 and why normalization makes the leading 1 free.

## Level 4 — Explains the Classic Bug
- You can walk someone through *exactly* why `0.1 + 0.2 !== 0.3` at the bit level: two rounded operands, a rounded sum, and a third rounding for the literal `0.3`.
- You know every finite float is exact — the error happens at conversion and at each operation, not "floats are fuzzy."
- You can predict which decimal literals round-trip exactly (powers of two and their sums) and which do not.

## Level 5 — Fluent with ULPs and Epsilon
- You can state machine epsilon for float64 (2^-52) and say what it means: the gap between 1 and the next float.
- You can explain that floats are not evenly spaced — the ULP doubles every binade — and what that means for large numbers.
- Given a magnitude, you can estimate the absolute spacing of representable values near it.

## Level 6 — Knows the Edge Zoo
- You can explain NaN (and why `NaN !== NaN`), ±Infinity, ±0 (and where the sign of zero is observable), and subnormals — including why subnormals exist (gradual underflow).
- You know which operations produce each special value (0/0, 1/0, overflow, underflow) without running them.
- You can name the default rounding mode (round-to-nearest, ties-to-even) and say why ties-to-even beats ties-away-from-zero.

## Level 7 — Reasons About Error Propagation
- You can spot catastrophic cancellation in a formula (subtracting nearby quantities) and rewrite it into a stable form (e.g. the quadratic formula, `x*x - y*y` vs `(x+y)*(x-y)`).
- You know summation order matters and can explain why Kahan/pairwise summation beats naive left-to-right.
- You can bound the relative error of a single correctly rounded operation (half an ULP) and reason about how errors compound.

## Level 8 — Compares Floats Correctly
- You know when `===` on floats is *safe* (integer-valued results in range, values copied not computed, comparison against a sentinel) and use it deliberately.
- You can write a correct approximate comparison combining relative and absolute tolerance, and explain why a bare `Math.abs(a-b) < 1e-9` fails for both huge and tiny values.
- You can articulate why "never compare floats with ==" is a myth and where the myth goes wrong.

## Level 9 — Chooses Number Representations
- You reflexively keep money out of binary floats: cents-as-integers, BigInt, or a decimal type — and you can justify which for a given system.
- You know Number.MAX_SAFE_INTEGER is 2^53 - 1, why exactly 2^53 is the cliff, and what silently happens past it (e.g. JSON ids getting corrupted).
- You can design an API/database schema for exact quantities and defend the choice in review.

## Level 10 — Architect-Level Judgment
- You can choose among float64, float32, float16, and bfloat16 for an ML or numerics workload and explain the range-vs-precision trade (bfloat16 keeps float32's exponent, trades mantissa).
- You can explain mixed-precision training at a systems level: where low precision is safe, where accumulation must stay wide, and why loss scaling exists for float16 but not usually bfloat16.
- You have read (or could accurately summarize) Goldberg's "What Every Computer Scientist Should Know About Floating-Point Arithmetic" and can apply its error analysis to real code.
- Colleagues bring you numeric bugs, and your first three hypotheses are usually right.
