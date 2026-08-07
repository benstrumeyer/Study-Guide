# Floating Point — The Route Up

Ten rungs from "0.1 + 0.2 looks broken" to architect-level judgment about number representation.

[Rubric](./rubric.md) · [Concepts](./concepts.md) · [Dictionary](./dictionary.md) · [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|---------------|
| 1 | [Binary Fractions](./lessons/L01-binary-fractions.md) | Why most decimal literals can't be stored exactly in binary |
| 2 | [Scientific Notation in Base 2](./lessons/L02-scientific-notation-base2.md) | Sign / exponent / significand as the anatomy of a float |
| 3 | [The IEEE 754 Bit Layout](./lessons/L03-ieee754-bit-layout.md) | Decoding and encoding raw float64/float32 bits by hand |
| 4 | [Why 0.1 + 0.2 !== 0.3](./lessons/L04-why-point-one-plus-point-two.md) | Tracing the exact roundings behind the classic gotcha |
| 5 | [ULPs and Machine Epsilon](./lessons/L05-ulps-and-machine-epsilon.md) | The stretching ruler of float spacing and machine epsilon |
| 6 | [The Edge Zoo: Specials and Subnormals](./lessons/L06-special-values-and-subnormals.md) | Infinity, NaN, signed zero, and gradual underflow |
| 7 | [Rounding Modes and Correct Rounding](./lessons/L07-rounding-modes.md) | The four IEEE rounding modes and the half-ULP guarantee |
| 8 | [Catastrophic Cancellation and Error Propagation](./lessons/L08-catastrophic-cancellation.md) | Why subtraction is where old error becomes visible |
| 9 | [Comparing Floats and Exact Domains](./lessons/L09-safe-comparison-and-money.md) | Safe comparison, safe integers, and money representation |
| 10 | [Precision as a Design Decision](./lessons/L10-precision-as-design-decision.md) | Choosing float64/float32/float16/bfloat16 for a workload |
