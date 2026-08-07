# Binary Fractions
> 0.1 is to binary what 1/3 is to decimal — a repeating fraction that has to be cut off somewhere.

**Tier:** 1/10 - Binary Fractions | **Lesson handle:** `binary-fractions`

## Intuition

You already know a number that decimal can't write down exactly: 1/3. Ask a calculator for it and you get 0.333333333... forever. Decimal has no problem with 1/2 (0.5) or 1/4 (0.25), but 1/3 just won't terminate, no matter how many digits you're willing to write. You round it off somewhere and move on with your life.

Binary has the exact same problem, just with a different set of "easy" fractions. Binary is comfortable with 1/2, 1/4, 1/8 — any fraction whose denominator is a power of two. But ask binary to write down 1/10 (which is what the decimal literal `0.1` means), and it behaves exactly like decimal trying to write 1/3: an infinite repeating pattern that never resolves.

This is the single fact underneath almost every "floating-point is broken" bug report you will ever see. Not a bug. Not a rounding glitch introduced by some careless implementation. A structural consequence of which prime numbers happen to divide your base. Once this clicks, `0.1 + 0.2 !== 0.3` stops being spooky and starts being obvious — but that's a later rung. This rung is just about learning to read and write fractions in base 2, so the later rungs have solid ground to stand on.

## What's actually happening

**Place value, extended past the point.** In decimal, the digits to the right of the decimal point represent negative powers of 10: the first digit after the point is the 1/10 place, the second is the 1/100 place, the third is 1/1000, and so on. `0.437` means 4×(1/10) + 3×(1/100) + 7×(1/1000).

Binary works identically, just with negative powers of 2 instead of negative powers of 10. The first digit after the *binary* point (called a "radix point" when you're not assuming base 10) is the 1/2 place, the second is the 1/4 place, the third is 1/8, the fourth is 1/16:

| Position | 2⁻¹ | 2⁻² | 2⁻³ | 2⁻⁴ | 2⁻⁵ | 2⁻⁶ |
|---|---|---|---|---|---|---|
| Value | 1/2 = 0.5 | 1/4 = 0.25 | 1/8 = 0.125 | 1/16 = 0.0625 | 1/32 = 0.03125 | 1/64 = 0.015625 |

So `0.11₂` means 1×(1/2) + 1×(1/4) = 0.5 + 0.25 = 0.75 in decimal. `0.101₂` means 1×(1/2) + 0×(1/4) + 1×(1/8) = 0.5 + 0.125 = 0.625.

**Converting decimal to binary: repeated doubling.** To turn a decimal fraction into binary, you don't divide — you multiply by 2 repeatedly and read off whether you cross the 1.0 boundary each time. The algorithm:

1. Take your fraction (start with just the part after the decimal point, e.g. 0.625).
2. Multiply by 2.
3. If the result is ≥ 1, write down a `1` and subtract 1 (keep the remainder). If the result is < 1, write down a `0`.
4. Repeat with the remainder until it hits exactly 0 (or you give up because it never will).

Worked example — convert 0.625 to binary:

```
0.625 × 2 = 1.25   → write 1, remainder 0.25
0.25  × 2 = 0.5    → write 0, remainder 0.5
0.5   × 2 = 1.0    → write 1, remainder 0.0   ← stop, remainder is 0
```

Reading the digits top to bottom: `0.101₂`. Check it against the table above: 1×(1/2) + 0×(1/4) + 1×(1/8) = 0.625. Matches.

Now the fraction that actually matters for this whole guide — convert 0.1 to binary:

```
0.1 × 2 = 0.2   → write 0, remainder 0.2
0.2 × 2 = 0.4   → write 0, remainder 0.4
0.4 × 2 = 0.8   → write 0, remainder 0.8
0.8 × 2 = 1.6   → write 1, remainder 0.6
0.6 × 2 = 1.2   → write 1, remainder 0.2   ← remainder 0.2 seen before!
0.2 × 2 = 0.4   → write 0, remainder 0.4   ← we're back where we started
```

The remainder 0.2 showed up twice, which means the process has entered a cycle — it will repeat `0011` forever. So:

**0.1 in decimal = 0.0001100110011001100110011...₂ (repeating), often written 0.0(0011)₂**

It never terminates. Not because of some computer limitation — it's a property of the number 1/10 itself in base 2, the same way 1/3 never terminates in base 10.

**Which fractions terminate and which repeat.** There's a clean rule, and it's the same rule in every base: a fraction terminates in base *b* if and only if, when reduced to lowest terms, its denominator's only prime factors are prime factors of *b*.

- Base 10's prime factors are 2 and 5. So 1/2, 1/4, 1/5, 1/8, 1/10, 1/20, 1/25... all terminate in decimal, because their denominators only contain 2s and 5s. But 1/3, 1/6, 1/7, 1/9, 1/11... never terminate, because 3, 7, 11 aren't factors of 10.
- Base 2's *only* prime factor is 2. So only fractions whose denominator is a pure power of 2 — 1/2, 1/4, 1/8, 1/16, 1/1024, 3/8, 7/128 — terminate in binary. Everything else, including 1/5 and 1/10 (both of which terminate fine in decimal!), repeats forever in binary.

This is why 0.1, 0.2, 0.3, 0.7 — all completely ordinary, exact decimal numbers — are all repeating fractions in binary. They involve a factor of 5 in the denominator (0.1 = 1/10 = 1/(2×5)), and binary has no way to represent a fifth exactly, just like decimal has no way to represent a third exactly.

```mermaid
flowchart TD
    A["Fraction, denominator reduced to lowest terms"] --> B{"Does the denominator's\nprime factorization contain\nonly primes that divide the base?"}
    B -->|"Yes, e.g. 1/8 in base 2\n(8 = 2³, base 2's only prime is 2)"| C["Terminates exactly"]
    B -->|"No, e.g. 1/10 in base 2\n(10 = 2×5, base 2 has no factor of 5)"| D["Repeats forever"]
```
**A fraction terminates in a base only if its denominator's prime factors are a subset of the base's prime factors — binary's only prime factor is 2, so it's far pickier than decimal.**

**The core consequence.** Base 10 has two prime factors (2 and 5), so it can exactly represent any fraction built from halves and fifths. Base 2 has exactly one prime factor (2), so it can *only* exactly represent fractions built from halves. That's a much smaller club. Most of the decimal literals programmers type — `0.1`, `0.2`, `0.3`, `0.7`, prices, percentages, tax rates — are members of decimal's club but not binary's. When a computer stores one of these as a float, it isn't storing 0.1; it's storing the closest value it can build out of powers of 1/2, which is *close to* 0.1 but not equal to it. Every downstream "floating point weirdness" bug traces back to this gap.

> **Common misconception:** "Binary can't represent 0.1 because computers only have finite memory." False — the finiteness of memory is a real constraint later (it's why the value gets truncated at some number of bits), but it's not the root cause. Even with infinite memory, 0.1 would still require infinitely many binary digits to write exactly, for the same reason 1/3 requires infinitely many decimal digits no matter how much paper you have. The problem is which primes are in the denominator, not how much storage you own.

## The workflow (copy this)

A repeatable procedure for reasoning about any decimal fraction before you ever look at a spec sheet or a debugger:

1. **Reduce the fraction to lowest terms.** Write the decimal number as a fraction and simplify. `0.1` = 1/10. `0.75` = 3/4. `0.6` = 3/5.
2. **Factor the denominator.** 10 = 2 × 5. 4 = 2². 5 = 5.
3. **Check: does the denominator contain only 2s?** If yes, it terminates in binary — stop, you're done, no repeating-fraction danger.
   - 3/4: denominator is 2² — only 2s. Terminates. (0.75 = 0.11₂, exact.)
4. **If the denominator has any other prime factor (3, 5, 7, ...), it repeats in binary.** No amount of bits will make it exact — you should expect a small representation error whenever this value is stored as a float.
   - 1/10: denominator is 2 × 5 — has a 5. Repeats. (0.1 is *never* exact in binary, at any precision.)
   - 3/5: denominator is 5. Repeats. (0.6 is *never* exact in binary.)
5. **If you need the actual bit pattern, run repeated doubling** (multiply by 2, peel off the integer part, repeat) until the remainder hits 0 (terminates) or you recognize a remainder you've already seen (repeats — note the repeating block).

This lets you predict, before writing a single line of code, which of your literals are going to be "exact" in a float and which are going to carry silent representation error.

## Produce the artifact

Do the conversions by hand — don't reach for a converter tool. The goal is that repeated doubling becomes a reflex.

1. **Convert 0.375 to binary by repeated doubling.** Show every step (the multiply, the digit written, the remainder). State whether it terminates and after how many digits.
2. **Convert 0.2 to binary by repeated doubling.** Carry it out until you detect the repeat, then write the answer using the repeating-block notation (e.g. `0.0(0011)₂` style). State which remainder value tipped you off that it was cycling.
3. **Without doing the doubling algorithm**, use the denominator-factoring rule from the workflow to predict, for each of these, whether it terminates in binary: 1/16, 1/3, 7/8, 1/6, 9/10, 5/32. Justify each with the prime factors of the denominator.
4. **Sanity check one prediction** from step 3 (pick one you predicted terminates, and one you predicted repeats) by actually running repeated doubling on it and confirming your prediction held.

If you can do all four without a calculator, this rung is solid.

## Pitfalls

- **Confusing "terminates in decimal" with "terminates in binary."** These are unrelated claims about the same number. 0.1 terminates instantly in decimal (one digit!) and never terminates in binary. There's no correlation — decimal-friendliness tells you nothing about binary-friendliness.
- **Assuming more bits eventually makes a repeating binary fraction exact.** It doesn't. 0.1 in binary repeats *0011* forever regardless of whether you keep 10 bits or 10 million bits after the point. More bits only get you *closer*, never *exact*. This matters later when you learn float64 keeps 52 fraction bits — that's a very good approximation of 0.1, not a perfect one.
- **Forgetting that fractions like 3/8 terminate even though 8 isn't a power of 10.** The rule is about the base you're converting *into*, not the base you started counting in. 3/8 is "ugly" in the sense of not being a "round" decimal-feeling number, but its denominator (8 = 2³) is pure powers of 2, so it's one of the *easy* cases in binary — it terminates in exactly 3 bits (`0.011₂`).
- **Doing the doubling algorithm on the whole number instead of just the fractional part.** Repeated doubling only operates on the fraction (the part after the decimal point). Convert any integer part separately using ordinary integer-to-binary conversion, then glue the two halves together at the radix point.
- **Stopping the doubling process too early on a repeating fraction and calling it "the answer."** If you multiply 0.1 by 2 six times and stop, you have an *approximation*, not "the binary form of 0.1." Be precise in your own head about the difference between "I truncated this" and "this terminated."

## Terms used

- **Place value** — the idea that a digit's contribution to a number's value depends on its position (which power of the base it multiplies).
- **Radix point** — the base-agnostic term for "decimal point"; the marker separating the integer part of a number from its fractional part, regardless of what base you're in.
- **Base / radix** — the number of distinct digits a positional number system uses (10 for decimal, 2 for binary).
- **Terminating fraction** — a fraction whose base-*b* representation has finitely many nonzero digits after the radix point.
- **Repeating fraction** — a fraction whose base-*b* representation goes on forever, eventually settling into a repeating block of digits.
- **Repeated doubling** — the algorithm for converting a decimal fraction to binary: multiply by 2, record whether the result crosses 1, keep the remainder, repeat.
- **Lowest terms** — a fraction reduced so numerator and denominator share no common factors (e.g. 2/4 reduced to 1/2).

## Going deeper

- Try the same denominator-factoring rule on a base you don't normally think in, like base 12 (duodecimal) or base 3. Base 12's prime factors are 2 and 3, so it can exactly represent thirds — something neither decimal nor binary can do. This is a useful exercise for really internalizing that "0.1 doesn't work in binary" is not a defect of binary, it's just binary having a smaller set of primes than decimal.
- The next rung (L02 — Scientific Notation in Base 2) takes this exact fact — that most binary fractions repeat — and asks: given that a computer only has a finite number of bits, what actually gets stored when the "true" value never terminates? That's where normalized scientific notation and the idea of a fixed-width significand come in.
- Goldberg's *What Every Computer Scientist Should Know About Floating-Point Arithmetic* (the canonical reference for this whole guide) opens with essentially this same base-conversion argument before it ever discusses IEEE 754 — it's worth reading section by section as you climb this ladder.

## Check yourself

1. Why does 0.1 terminate instantly in decimal but repeat forever in binary? State the rule, not just the fact.
2. Without running the doubling algorithm, predict whether 11/16 terminates in binary, and say how many bits it would take if so.
3. What's the flaw in this reasoning: "float64 uses 52 bits after the point, so it can represent 0.1 exactly as long as the repeating pattern fits in 52 bits"?
4. Convert 0.1875 to binary by hand using repeated doubling.
5. Name one fraction that terminates in decimal but not binary. Then explain why the reverse case — terminates in binary but not decimal — can never happen.

<details>
<summary>Answers</summary>

1. A fraction terminates in base *b* only when its denominator (in lowest terms) has no prime factors other than the prime factors of *b*. 0.1 = 1/10 = 1/(2×5). Decimal's prime factors are 2 and 5, so 1/10 terminates instantly. Binary's only prime factor is 2, and 1/10 has a factor of 5 in its denominator that binary can never clear — so it repeats forever, no matter how many bits you use.
2. 11/16: denominator 16 = 2⁴, only 2s. It terminates, in at most 4 bits after the radix point.
3. It's false regardless of bit count: 0.1's binary repeating pattern (`0011`) never terminates — there is no number of bits, 52 or otherwise, after which the remainder hits exactly zero. 52 bits gives a very close approximation, not an exact value. The "flaw" is the assumption that a long-enough finite prefix of a repeating fraction eventually equals the fraction; it never does, it only approaches it.
4. 0.1875 × 2 = 0.375 → 0, remainder 0.375. 0.375 × 2 = 0.75 → 0, remainder 0.75. 0.75 × 2 = 1.5 → 1, remainder 0.5. 0.5 × 2 = 1.0 → 1, remainder 0 (stop). Result: `0.0011₂`. (Check: 1/8 + 1/16 = 0.125 + 0.0625 = 0.1875. Correct.)
5. Terminates in decimal but not binary: 0.1 (= 1/10, denominator has a factor of 5, which decimal has but binary lacks). The reverse can never happen because binary's only prime factor (2) is also one of decimal's prime factors (2 and 5) — anything binary can terminate, decimal can terminate too. Binary-terminating fractions are a strict subset of decimal-terminating fractions, never the other way around.

</details>

## TL;DR

- Binary place values right of the radix point are negative powers of 2 (1/2, 1/4, 1/8, 1/16, ...), just as decimal's are negative powers of 10.
- Convert a decimal fraction to binary with **repeated doubling**: multiply by 2, peel off whether you crossed 1, keep the remainder, repeat until the remainder is 0 (terminates) or repeats a prior value (cycles forever).
- A fraction terminates in base *b* iff its denominator's prime factors are all factors of *b*. Decimal's factors are 2 and 5; binary's only factor is 2.
- Consequence: any fraction needing a factor of 5 in its denominator — 0.1, 0.2, 0.3, 0.7, and most "ordinary" decimal numbers — repeats forever in binary and can never be stored exactly, at any bit width.
- More bits never turn a repeating binary fraction into an exact one — they only approximate it more closely.
- This is a property of the numbers and the base, not a bug, not a memory limitation, and not specific to any programming language or hardware.
- This gap between "the decimal literal I typed" and "the nearest value binary can actually hold" is the root cause explored across the rest of this guide, starting with how that nearest value gets encoded (Rung 2) and what happens when you do arithmetic on it (Rung 4).
