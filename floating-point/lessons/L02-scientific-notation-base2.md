# Scientific Notation in Base 2
> A float is just binary scientific notation frozen into a fixed number of bits.

**Tier:** 2/10 - Scientific Notation in Base 2 | **Lesson handle:** `scientific-notation-base2`

## Intuition

You already know decimal scientific notation from a chemistry or physics class: 602,000,000,000,000,000,000,000 is unwieldy, so you write it as 6.02 × 10²³. One digit in front of the point, everything else pushed into the exponent. It's a trick for saying "here's a small amount of precision, and here's how far to slide the decimal point to give it the right size."

Binary scientific notation is the exact same trick, played with the only two digits binary has: 0 and 1. Instead of "one digit from 1-9, then a power of ten," it's "the digit 1, then a power of two." That's it. That single constraint — the leading digit is always 1 — is the whole idea this lesson is built on, and it's what makes floating-point numbers work the way they do.

Rung 1 showed you that 0.1 in binary is a fraction that never terminates: 0.0001100110011...₂ forever. This lesson doesn't touch that problem again. It answers a different, more basic question: once you have some binary fraction — terminating or not, doesn't matter — how do you *package* it so a fixed number of bits can hold numbers as tiny as an electron's charge and as large as the number of atoms in the universe, using the same format both times?

## What's actually happening

### Fixed-point's problem

Suppose you tried to store numbers by just picking a fixed spot for the binary point — say, 16 bits for the integer part and 16 bits for the fraction part. This is called **fixed-point** representation, and it fails at exactly the thing floats are for: range. With 16 bits of integer part you cap out around 65,535. You can never represent a googol, and you're wasting enormous precision on numbers near zero where you don't need 16 integer-part bits at all. Fixed-point ties your range and your precision together in a way that's wasteful at both ends.

**Floating**-point cuts that tie. The point *floats* — its position is stored separately, as an exponent, instead of being nailed to one spot. That's the entire etymology of the name.

### Normalized form

Take any nonzero binary number and write it as:

```
±1.fffff... × 2^e
```

Read that as: a sign, then the digit 1, then a binary point, then some fraction bits, then "times 2 to some integer power e."

This is called **normalized** form because there's a rule: the digit to the left of the point must be exactly 1. Not 0, not 10, not 101 — always the single digit 1. You get there by sliding the binary point left or right until only one nonzero digit remains in front of it, and counting how many places you slid it — that count, with sign, becomes the exponent.

Worked example. Take the binary number `110.101₂` (that's 6.625 in decimal — check: 4+2 = 6 for the integer part, and .101₂ = 1/2 + 1/8 = 0.625). To normalize it, slide the point left two places so only the leading `1` remains in front:

```
110.101₂  =  1.10101₂ × 2²
```

You shifted left 2 places, so the exponent is +2. Verify: 1.10101₂ × 4 = 110.101₂. Good — normalizing doesn't change the value, it just re-expresses it.

Now take a small number, `0.0011₂` (which is 3/16 = 0.1875). To normalize, you slide the point *right* until you hit the first 1:

```
0.0011₂  =  1.1₂ × 2⁻³
```

Shifted right 3 places, so the exponent is −3. Verify: 1.1₂ × 2⁻³ = 1.5 × 0.125 = 0.1875. Checks out.

Two numbers, wildly different sizes, same three-part shape: **sign, a leading 1.fraction significand, and an exponent.** That shape is what every float — from a 1970s minicomputer to a modern GPU tensor core — stores. IEEE 754 (which you'll meet bit-for-bit in the next lesson) is just this idea with specific bit widths nailed down.

### The three things a float has to store

Every floating-point format, no matter its size, stores exactly three pieces of information:

1. **Sign** — is the number positive or negative? One bit.
2. **Exponent** — how far, and which direction, was the point slid during normalization? This determines the *magnitude* — roughly, "which power-of-two neighborhood does this number live in."
3. **Significand** (also called the mantissa) — the digits after the leading 1. This determines the *precision* — how finely you can distinguish numbers within that neighborhood.

```mermaid
flowchart TD
    A["Raw binary number\ne.g. 110.101"] --> B["Normalize:\nslide point until one\nleading 1 remains"]
    B --> C["Sign\n+ or -"]
    B --> D["Exponent\nhow far the point moved"]
    B --> E["Significand\ndigits after the leading 1"]
    C --> F["±1.fraction × 2^e"]
    D --> F
    E --> F
```
**Normalizing a number splits it into the three fields every float format stores.**

### The implicit leading 1 — a free bit

Here's the detail that makes this lesson worth its own rung instead of being folded into the bit-layout lesson. Since normalized form *always* has a leading 1 (that's the definition of normalized — you slid the point specifically to make that true), there is no need to actually store that 1 in memory. Every format can assume it's there and simply not spend a bit on it.

This is called the **implicit leading bit** (or "hidden bit"), and it's a genuinely clever piece of engineering: you get one extra bit of real precision for free, just by exploiting a rule you were already going to enforce. If a format has 23 stored significand bits, it actually represents 24 bits of precision, because the 1. in front doesn't need storage — it's implied by the fact that normalization guarantees it's always there.

(Small foreshadowing, not this lesson's job to resolve: this trick only works for numbers that *can* be normalized this way — you'll see in a later rung that numbers too small to normalize at all, called subnormals, have to give up the implicit 1 and pay for it in precision. Filed for later.)

### Why normalization also buys you uniqueness

One more payoff, easy to miss: normalized form is unique. `6.625` can be written as `110.101₂ × 2⁰`, or `11.0101₂ × 2¹`, or `1.10101₂ × 2²`, or `0.110101₂ × 2³` — infinitely many equivalent ways to place the point. Normalization picks exactly one of them (leading digit must be 1) and throws away the rest. That means every distinct real number that's representable has exactly one bit pattern for it — no ambiguity, no two different bit patterns quietly meaning the same value. That property turns out to matter a lot for comparison and for reasoning about which numbers are exactly representable — both are stops later up the ladder.

> **Common misconception:** "The exponent in a float just tells you the size, like counting the digits in an integer." Not quite — the exponent tells you *where the binary point sits relative to the leading 1*, which is a statement about which power-of-two range the number falls in, not a digit count. A number and its normalized exponent move together: multiply the number by 2, the exponent goes up by exactly 1, and the significand digits don't change at all. That tight coupling — magnitude lives entirely in the exponent, shape lives entirely in the significand — is the whole point of the design.

## The workflow (copy this)

To normalize any binary number into `±1.fraction × 2^e` by hand:

1. **Write the number in plain binary**, integer part and fractional part, with the point wherever it naturally falls.
2. **Find the leftmost 1** in the whole number (scanning from the most significant end).
3. **Slide the binary point** so it sits immediately to the right of that leftmost 1.
4. **Count how many places you slid it, and which direction.** Sliding the point *left* (number was ≥ 2) gives a *positive* exponent. Sliding it *right* (number was < 1) gives a *negative* exponent.
5. **Write the result**: `1.` followed by whatever digits are left, `× 2^` followed by the signed count from step 4.
6. **Sanity-check** by multiplying back out — you should land on the original number.

## Produce the artifact

Normalize these four binary numbers into `±1.fraction × 2^e` form by hand, then check each with the JavaScript one-liner below (it uses `toExponential`-style reasoning via manual bit tricks isn't necessary — just verify the decimal value matches before and after):

1. `1011₂` (decimal 11)
2. `0.00101₂` (decimal 5/32 = 0.15625)
3. `101.11₂` (decimal 5.75)
4. `-0.1₂` (decimal −0.5)

For each, write down: sign, the normalized significand digits, and the exponent. Then convert your normalized form back to decimal by hand (significand × 2^exponent) and confirm it matches the original decimal value given above.

As a spot-check in a JS console, you can confirm any decimal value's *power-of-two neighborhood* — not its full binary expansion, just which exponent it normalizes to — with:

```js
Math.floor(Math.log2(Math.abs(11)))       // 3 → matches exponent you found for 1011₂
Math.floor(Math.log2(Math.abs(0.15625)))  // -3 → matches exponent you found for 0.00101₂
```

If your hand-derived exponent doesn't match `Math.floor(Math.log2(...))`, redo the normalization — you likely miscounted the shift.

## Pitfalls

- **Forgetting the point can slide right, not just left.** People instinctively normalize large numbers fine (slide left, positive exponent) but freeze up on numbers less than 1, forgetting the point slides right and the exponent goes negative.
- **Off-by-one on the exponent count.** The exponent equals the number of positions between the *original* point location and its *new* location, not the number of digits in the integer part. Recount carefully, especially when the integer part is `0`.
- **Trying to "normalize" zero.** Zero has no leading 1 to normalize around — it's a case scientific notation can't express in this ±1.f × 2^e shape at all. It gets a reserved encoding of its own; that's a Rung 6 topic, not something to force through this lesson's rule.
- **Thinking the implicit leading bit is stored somewhere clever.** It isn't stored anywhere. It's not written, not read, not part of the bit pattern — it's a fact hardware and software both agree to assume because normalization guarantees it. If you go looking for it in a hex dump in the next lesson, you won't find it.
- **Conflating "significand" with "the whole number."** The significand is only the `1.fraction` part — the exponent is doing real, load-bearing work to place that fraction at the right magnitude. A significand alone, without its exponent, tells you almost nothing about the number's size.

## Terms used

- **Fixed-point** — a representation where the binary point sits at a predetermined, unmoving position; trades range for simplicity.
- **Floating-point** — a representation where the binary point's position is itself stored (as an exponent), letting the same field widths cover both huge and tiny magnitudes.
- **Normalized form** — the `±1.fraction × 2^e` shape, where the digit before the point is required to be exactly 1.
- **Significand** (mantissa) — the `1.fraction` part of normalized form; carries the number's precision/shape.
- **Exponent** — the signed power of 2 that scales the significand to the number's actual magnitude.
- **Implicit leading bit** (hidden bit) — the guaranteed leading 1 in normalized form, which formats don't bother storing since it's always there.

## Going deeper

- Goldberg's *What Every Computer Scientist Should Know About Floating-Point Arithmetic* opens with exactly this normalized-form setup (§1.1, "Floating-Point Formats") before it ever discusses IEEE 754's specific bit widths — the general idea comes first, the standard second, same order as this ladder.
- Try normalizing a few decimal numbers in base 10 first if base 2 normalization still feels unfamiliar — e.g., 45,000 → 4.5 × 10⁴, 0.0032 → 3.2 × 10⁻³. Same mechanics, more familiar digits. Then redo them in binary.
- The next rung (L03) takes this exact `sign, exponent, significand` triple and asks: given a *fixed* number of bits for each field, what's the actual bit-for-bit encoding IEEE 754 uses, including how the exponent's sign is handled (spoiler: not two's complement — a biasing trick you haven't seen yet).

## Check yourself

1. Why does floating-point beat fixed-point for representing both very large and very small numbers with the same field widths?
2. Normalize `1100₂` into `±1.fraction × 2^e` form. What's the exponent, and which direction did the point slide?
3. What guarantee does "normalized" make about the digit immediately left of the binary point, and why does that guarantee let you skip storing it?
4. Two different un-normalized ways of writing the same number, say `11₂` = `1.1₂ × 2¹` = `0.11₂ × 2²`. Why does IEEE-style floating point insist on only one of these being valid?

<details>
<summary>Answers</summary>

1. Because the exponent field lets the binary point's position float to wherever the number needs it, so the same fixed sign/exponent/significand widths can express a tiny fraction or an astronomically large number — fixed-point locks the point in one spot and can only cover one narrow range well.
2. `1100₂` = `1.1₂ × 2³`. The point slid three places to the left (from after the last `0` to right after the leading `1`), so the exponent is +3.
3. Normalized form guarantees the digit left of the point is always exactly `1`. Because it's guaranteed rather than merely usual, there's no information lost by not storing it — any decoder can just assume it and insert it back in.
4. Normalization requires the leading digit to be exactly `1`, which rules out `0.11₂ × 2²` (leading digit `0`) and picks `1.1₂ × 2¹` as the one valid form. Enforcing a single valid form is what makes each representable number have exactly one bit pattern, instead of many equivalent ones.

</details>

## TL;DR

A float stores three things — sign, exponent, significand — by writing the number as `±1.fraction × 2^e`, where the point slides left or right until exactly one `1` sits in front of it. That slide distance becomes the exponent; the digits left over become the significand. Because normalized form always has a leading `1`, no format bothers storing it — it's free precision. This three-field, always-normalized shape is the skeleton IEEE 754 fills in with concrete bit widths in the next lesson.
