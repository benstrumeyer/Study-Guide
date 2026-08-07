# Rounding Modes and Correct Rounding
> IEEE 754 doesn't just tolerate rounding error — it makes a precise, auditable promise about exactly how much of it you get, every single time.

**Tier:** 7/10 - Rounding Modes and Correct Rounding | **Lesson handle:** `rounding-modes`

## Intuition

You already know, from Rung 4, that `0.1 + 0.2 !== 0.3` because the two literals get rounded on the way in and the addition rounds again on the way out. What you haven't seen yet is the rulebook that governs *how* each of those roundings happens. It isn't ad hoc. It isn't "whatever the CPU felt like." IEEE 754 nails down a small, finite set of rounding modes, and it makes an extraordinarily strong guarantee for the five basic operations (add, subtract, multiply, divide, square root): the hardware computes as if it had infinite precision, and then rounds that one infinitely-precise answer to the nearest representable float, using whichever rounding mode is active.

That "as if infinite precision, rounded once" promise is called **correct rounding**, and it's the reason floating-point arithmetic is *reproducible* rather than merely *approximate*. Two different correctly-rounded implementations of `float64` addition, on two different chips, running the same two inputs, will produce bit-for-bit the same output. That's not an accident of good engineering — it's a spec requirement.

This lesson is about the mechanism behind that promise: the four rounding modes, why the default one (round-to-nearest, ties-to-even) is shaped the way it is, the tiny extra bits of information (guard, round, sticky) that hardware carries around specifically to make correct rounding possible, and the one place where even IEEE's guarantee quietly breaks down — chaining two roundings together, or asking for something the standard never promised in the first place (like `sin` or `exp`).

## What's actually happening

### The problem rounding solves

Every basic arithmetic operation on two floats can produce a true mathematical result that needs more mantissa bits than the format has room for. Multiply two 52-bit-mantissa numbers together and the exact product can need up to 104 bits. Divide one float by another and the exact quotient can be a non-terminating binary fraction (same repeating-fraction phenomenon as `0.1` from Rung 1, just happening mid-calculation instead of at input time). The hardware has to throw bits away. Rounding is the rule for *which* representable float you land on when you throw those bits away.

The naive approach — always round toward zero, i.e. just chop off the extra bits (**truncation**) — sounds simple but is a trap. Truncation always rounds in the same direction (down in magnitude), so errors accumulate in one direction over a long computation. Sum a million truncated values and the error doesn't average out to zero — it drifts, monotonically, in whichever direction truncation biases. IEEE 754 rejects truncation as the default for exactly this reason and instead requires **round-to-nearest**, with a specific tie-breaking rule, as the default mode.

### The four rounding modes

IEEE 754 defines four rounding-direction attributes. Every conforming implementation supports all four; the default at program start is the first one.

| Mode | Rule | 2.5 rounds to | -2.5 rounds to | 2.6 rounds to |
|---|---|---|---|---|
| **Round to nearest, ties to even** (default) | Nearest representable value; on an exact tie, pick the one whose last stored bit is 0 | 2 | -2 | 3 |
| **Round toward zero** (truncation) | Always round toward 0, i.e. chop the extra bits | 2 | -2 | 2 |
| **Round toward +∞** (ceiling) | Always round up, toward positive infinity | 3 | -2 | 3 |
| **Round toward -∞** (floor) | Always round down, toward negative infinity | 2 | -3 | 2 |

(The decimal values above are for intuition — the real mechanism operates on binary mantissas, worked below — but the *shape* of the rule is identical in base 2.)

Round-toward-zero is truncation, and it's still in the standard because some algorithms want it explicitly (interval arithmetic uses toward +∞ and toward -∞ together, computing both a guaranteed lower and upper bound for the true answer — that pairing is the main real-world reason the directed modes exist at all). But for everyday arithmetic — the stuff `1 / 3` and `0.1 + 0.2` and every JavaScript, Python, Java, C, and Rust float operation does by default — round-to-nearest, ties-to-even is what runs, essentially always, on essentially every machine you'll touch.

### Why ties-to-even, specifically

"Round to nearest" is obvious when there *is* a nearest value. The interesting design decision is what happens on an exact tie — when the true result sits precisely halfway between two representable floats, like decimal 2.5 sitting exactly between 2 and 3.

You might guess "round half up" (the rule most people learned in grade school). IEEE 754 deliberately rejects that. Round-half-up has the same drift problem as truncation, just at a smaller scale: if you round a long sequence of exact ties, "round half up" pushes every single one of them upward, so the *ties themselves* accumulate a directional bias.

**Ties to even** breaks the tie by looking at the digit (bit) that would be kept, and choosing whichever candidate makes that final bit 0 (even). Decimal analogy: 2.5 → 2 (2 is even), 3.5 → 4 (4 is even), 4.5 → 4, 5.5 → 6. Round half the ties down and half up, and — critically — *which* half is determined by data, not by a fixed directional preference. Over a large population of ties, the up-rounds and down-rounds roughly cancel, so the statistical drift that plagues "always round up" or "always truncate" doesn't appear. This is the same reason your high-school teacher may have mentioned "banker's rounding" — it's the identical idea, and IEEE 754 adopted it for the identical reason: it's the rounding rule with the least long-run bias.

> **Common misconception:** "Round to nearest" and "round half up" are the same thing. They agree on every non-tie value — the disagreement is *only* on exact ties, which is a narrow case, but it's precisely the case where a directional rule introduces bias and ties-to-even doesn't.

### Correct rounding: the promise for the five basic operations

IEEE 754 requires that `+`, `-`, `×`, `÷`, and `√` be **correctly rounded**: the hardware must produce the exact mathematical result of the operation on the exact input values, and then round *that single infinitely-precise value* to the nearest representable float using the active rounding mode. Not "a good approximation of the rounded result" — the actual, provably-correct rounding of the actual, exact answer.

This gives you a hard error bound for any one of those five operations: the result is off from the true mathematical answer by **at most half a ULP** (unit in the last place, from Rung 5) at the result's magnitude. Not "usually." Not "on average." *At most*, always, guaranteed by the standard. That bound is what makes numerical analysis of floating-point algorithms tractable at all — Goldberg's paper builds its entire error-propagation machinery on this single fact. Without a hard per-operation bound, you couldn't reason about accumulated error in a multi-step calculation; you'd just be guessing.

It's worth sitting with how strong this promise actually is, because it's easy to undersell. The hardware doesn't get to say "close enough" — it must behave as if it computed with infinite precision and rounded exactly once. That "infinite precision" phrasing isn't rhetorical fluff; it's operational. The chip has to produce a result indistinguishable from what you'd get by computing the exact rational answer and then applying the rounding rule.

### How the hardware actually does this: guard, round, and sticky bits

Computing genuinely infinite precision is obviously impossible, so how does hardware satisfy the "as if infinite precision" promise with finite circuitry? The trick is that for round-to-nearest, you don't need infinite precision — you only need *just enough extra information* to know which side of the rounding boundary you're on, and whether you're exactly on a tie or merely close to one. That turns out to require exactly three extra bits beyond the stored mantissa, computed during the operation and then discarded once rounding is applied:

- **Guard bit (G):** the first bit beyond the precision the format stores — literally the next bit of the true result.
- **Round bit (R):** the second bit beyond stored precision.
- **Sticky bit (S):** NOT a single true bit of the result — it's the logical OR of *every* bit beyond the round bit. It just answers "is there anything nonzero further out, no matter how far?"

Together, G, R, and S are enough to place the true result into exactly one of three buckets relative to the rounding boundary — closer to the lower representable value, closer to the higher one, or exactly on the tie — which is exactly what round-to-nearest needs to decide:

```mermaid
flowchart TD
    A["Compute exact result,\nkeep 3 extra bits: G R S"] --> B{"Guard bit G?"}
    B -->|"0"| C["Truncated value is already\nnearest — round down (keep as is)"]
    B -->|"1"| D{"R or S is 1?"}
    D -->|"yes (R=1 or S=1)"| E["True result is MORE than\nhalfway — round up"]
    D -->|"no (R=0 and S=0)"| F{"Exact tie.\nIs kept LSB 0 (even)?"}
    F -->|"yes"| G["Already even — round down (keep as is)"]
    F -->|"no"| H["Round up to make LSB even"]
```
**Three cheap bits — guard, round, sticky — are all real hardware needs to implement exact ties-to-even rounding.**

Walk the branches once to see why three bits, not two, are necessary. If G=0, the discarded portion is less than half a ULP, so you're already closer to the truncated value — round down (this is the majority case). If G=1 and either R or S is 1, the discarded portion is *more* than exactly half a ULP, so you're closer to the value one ULP up — round up. The only remaining case is G=1, R=0, S=0: the discarded portion is *exactly* half a ULP, a genuine tie, which is the one case where the ties-to-even rule kicks in and you look at the last kept bit's parity.

The sticky bit is what makes this scale to arbitrarily long results with only three bits of hardware state: it doesn't matter *how many* nonzero bits are hiding beyond the round bit, or what pattern they form — the only fact that affects rounding is whether *any* of them are nonzero. OR-ing them all into one bit as they're shifted out captures exactly the fact that matters and discards everything that doesn't.

### Worked example: adding mantissas that don't line up

Rounding shows up whenever an operation produces more precision than the destination format can hold — the most common trigger is addition/subtraction of two floats with different exponents, because before you can add the mantissas, you have to shift the smaller-exponent one right until the exponents match, and that shift pushes bits off the bottom.

To make this legible by hand, use a toy format with a 4-bit mantissa (real float64 uses 52 bits — same mechanism, just too many digits to walk through on paper). Suppose you're adding:

```
  1.0110  × 2^4      (the larger operand, exponent wins, so this one doesn't shift)
+ 1.1010  × 2^0      (the smaller operand — exponent is 4 less, so shift right by 4)
```

Shifting `1.1010 × 2^0` right by 4 to align exponents with `2^4` gives `0.00011010 × 2^4`. Now line the mantissas up and add, keeping every bit that falls out the bottom as the extra precision:

```
   1.0110 0000
 + 0.0001 1010
 -----------------
   1.0111 1010
```

The result's mantissa `1.0111 1010` has 8 fraction bits, but the format only stores 4. Split it at the 4-bit boundary: the kept part is `1.0111`, and the first bit beyond that — the guard bit — is the next `1`. The round bit is the following `0`, and the sticky bit is the OR of everything after that (`1`, `0` → sticky = 1).

Running it through the flowchart above: G = 1, and R-or-S = 1 (sticky is 1), so this lands in the "more than halfway — round up" branch, regardless of the tie-breaking rule. The kept mantissa `1.0111` rounds up to `1.1000 × 2^4`. That's correct rounding in action: the hardware carried exactly the 3 extra bits it needed, no more, and used them to reproduce the same answer infinite precision would have given.

### Double rounding: the hazard of rounding twice

Correct rounding is a guarantee about *one* rounding step. It says nothing about what happens if you round a result once, then round *that* rounded result again to a narrower format. This sequence — called **double rounding** — can, in rare cases, land on a different (and wrong) final value than rounding the original exact result directly to the narrow format in one step.

The classic scenario: an intermediate computation happens in extended precision (historically, x87 FPUs on x86 computed in 80-bit extended precision internally even when the source values and destination variable were `float64`), and the 80-bit result is correctly rounded to 80-bit precision, then *that* value is rounded again down to 64-bit precision when it's stored. Each individual rounding step is itself correct — but the composition of the two isn't guaranteed to match what a single direct 64-bit rounding would have produced, because the first rounding can nudge a value just past a rounding boundary that the second rounding then respects, when a direct single rounding would have landed on the other side of that boundary.

This is exactly the class of bug that made 32-bit x86 floating-point notoriously inconsistent across compilers and optimization settings for years — whether a value got spilled to memory (forcing a 64-bit round) or stayed in an 80-bit register (deferring rounding) depended on register allocation decisions the programmer didn't control, so the *same source code* could produce different final bits depending on compiler flags. It's a large part of why modern instruction sets (SSE2 on x86-64, essentially all of ARM) compute directly in the destination format instead of a wider intermediate one — it makes single-rounding, not double-rounding, the normal case, and restores the reproducibility that correct rounding is supposed to buy you.

The takeaway isn't "double rounding is common" (in normal float64 JavaScript/Python/Java arithmetic today, it mostly isn't, because the hardware computes directly at destination precision) — it's that **correct rounding is only transitively safe across one hop**. Any time a computation pipeline rounds an intermediate value and then rounds again, treat the final bits as slightly less trustworthy than a single-hop correctly-rounded result, and don't assume associativity or reproducibility across different rounding paths to the same nominal precision.

### What correct rounding does *not* cover

The correct-rounding guarantee is scoped to exactly five operations: add, subtract, multiply, divide, and square root. IEEE 754 does **not** require correctly rounded results for transcendental functions — `sin`, `cos`, `exp`, `log`, `pow`, and friends. This isn't an oversight; it's a genuinely hard open problem known as the **Table Maker's Dilemma**: to guarantee correct rounding for an arbitrary transcendental function, you'd need to know, in the worst case, an unbounded number of digits of the true infinite-precision result, because there's no general way to bound in advance how close the true result might land to a rounding boundary. Proving a *specific* correctly-rounded implementation exists for a *specific* function at a *specific* precision is possible (and some libraries, like `crlibm`, do it) — but it's expensive enough that most general-purpose math libraries don't guarantee it, and different libraries (glibc's `libm` vs. a browser's JS engine vs. a GPU's transcendental unit) can legitimately return results that differ in the last bit or two for the same input.

Practical consequence: if you need bit-for-bit reproducibility for `Math.sin(x)` across two machines or two library versions, IEEE 754 does not promise you that the way it promises it for `+`. That's a property of the specific math library, not the standard.

## The workflow (copy this)

A repeatable way to reason about rounding when you're staring at a suspicious float result:

1. **Identify which operation produced the value.** Is it one of the five correctly-rounded operations (`+ - × ÷ √`), or a transcendental (`sin`, `exp`, `pow`, ...)? This tells you whether you get the half-ULP guarantee at all.
2. **Check the rounding mode in effect.** Almost always round-to-nearest-ties-to-even (the default everywhere from JavaScript to C to Python), but if you're in a numerical/scientific-computing context, verify — some libraries let code change the rounding mode, and a stray change leaks into every subsequent operation on that thread.
3. **If it's a correctly-rounded op, trust the half-ULP bound and stop looking for a "bug" in the single operation.** The result is exactly the nearest representable float to the true answer — any surprise you're seeing is either expected rounding (Rung 4/5 territory) or a bug upstream of this operation, not in it.
4. **If multiple roundings chained together (extended-precision intermediate, repeated compound operations, mixed-precision libraries), suspect double rounding** before assuming a single operation is broken.
5. **If it's a transcendental function and you need reproducibility, don't assume it** — pin the library/version, or accept last-bit variation as normal.

## Produce the artifact

Predict, then verify, a round-to-nearest-ties-to-even decision by hand, then confirm it against a running engine.

1. Pick two decimal values whose sum requires more mantissa bits than float64 can store and where you suspect the extra bits land close to a tie (any two large-magnitude irrational-looking decimals work, e.g. two 15-digit numbers with different scales).
2. By hand or with a calculator, work out — in **binary** — the true, unrounded, infinite-precision result of the operation you chose.
3. Identify where the 53rd significant bit (52 mantissa + implicit leading 1) falls, and read off what would be the guard, round, and sticky bits.
4. Using the flowchart in this lesson, predict whether the hardware rounds up, down, or (if it's an exact tie) applies ties-to-even.
5. Run the actual operation in a JavaScript console (`node`, or any browser devtools) and inspect the result's exact bit pattern (you already have a decode routine from Rung 3 — reuse it, or use `.toString(2)` / a hex-dump helper) to confirm your hand-predicted rounding direction matches what the engine actually produced.

Getting your hand prediction to match the engine's actual bits, including on a case you deliberately construct to be a near-tie, is the checkpoint — it means you've internalized the G/R/S mechanism rather than just read about it.

## Pitfalls

- **Assuming "round to nearest" always means "round half up."** They differ only on exact ties, but that's exactly the case people get wrong when they reason from grade-school rounding intuition instead of the ties-to-even rule IEEE actually specifies.
- **Blaming a correctly-rounded operation for "wrong" output.** If the operation is one of the basic five and the rounding mode is the default, the result is provably the nearest representable float. The bug, if there is one, is somewhere else — an earlier rounding, a different formula, an algorithm sensitive to cancellation (next lesson's topic).
- **Expecting transcendental functions to be bit-reproducible across libraries.** `Math.sin` on two different runtimes, or even two versions of the same runtime, can legitimately differ in the last bit or two. That's not a bug in either one — the standard never promised correct rounding there.
- **Ignoring rounding-mode state as a hidden global.** In languages/libraries that expose rounding-mode control (common in C/C++ numerical code, less common in JS/Python), a rounding mode set by one piece of code silently changes the behavior of every subsequent floating-point operation on that thread until it's reset. Treat it like any other ambient mutable state.
- **Conflating truncation with "rounding down."** Truncation (round-toward-zero) rounds negative numbers *up* in magnitude toward zero, not down — `-2.9` truncates to `-2`, not `-3`. "Toward zero" and "toward -∞" only agree for positive numbers.
- **Assuming double rounding can't happen to you because you're not writing x87 assembly.** It's rarer in modern default-precision arithmetic, but it resurfaces anywhere a pipeline mixes precisions — mixed float32/float64 accumulation, compensated-summation algorithms implemented carelessly, some GPU reduction kernels. Recognize the pattern (round, then round the rounded value again to a narrower format) rather than the specific x87 history.

## Terms used

- **Correct rounding** — the guarantee that `+ - × ÷ √` produce the exact mathematical result rounded exactly once, per the active rounding mode; introduced this lesson.
- **Round-to-nearest, ties-to-even** (also "banker's rounding") — the default IEEE 754 rounding mode: nearest representable value, and on exact ties, whichever candidate has an even (0) last stored bit.
- **Round toward zero / +∞ / -∞** — the three directed rounding modes; toward-zero is truncation.
- **Guard, round, sticky bits (G/R/S)** — the three extra bits of state hardware carries during an operation, beyond the stored mantissa, sufficient to implement correct round-to-nearest rounding without infinite precision.
- **Double rounding** — rounding a value once (typically to an extended intermediate precision) and then rounding that already-rounded value again to a narrower final precision; can occasionally produce a different result than a single direct rounding.
- **Table Maker's Dilemma** — the open problem that makes correctly-rounded transcendental functions (`sin`, `exp`, etc.) expensive/impractical to guarantee in general, because the worst-case distance between a true result and a rounding boundary can require arbitrarily many digits to resolve.
- **ULP (unit in the last place)** — the gap between adjacent representable floats at a given magnitude; carried over from Rung 5, used here as the unit for the half-ULP correct-rounding error bound.

## Going deeper

- Goldberg's *What Every Computer Scientist Should Know About Floating-Point Arithmetic* has a dedicated section on rounding modes, the guard-digit argument, and a worked proof sketch of why a single guard digit suffices for addition/subtraction error bounds — this lesson's G/R/S walkthrough is a hands-on version of that argument.
- The IEEE 754-2008/2019 standard text itself defines the four rounding-direction attributes formally (§4) and the correct-rounding requirement for basic operations (§5) — useful if you ever need to cite chapter and verse in a design review.
- Kahan's writings (William Kahan was the primary architect of IEEE 754) on the x87/double-rounding saga are the primary source for why SSE2 replaced x87 as the default floating-point path on x86-64 — worth reading if double rounding shows up in a real debugging session.
- `crlibm` and similar "correctly-rounded libm" projects are the concrete answer to the Table Maker's Dilemma for specific functions at specific precisions, if a project genuinely needs correctly-rounded transcendentals.

## Check yourself

1. Why does IEEE 754 use ties-to-even instead of "round half up" as the default tie-breaking rule?
2. You're told an addition operation produced a result with guard bit 1, round bit 0, sticky bit 0. What does that tell you about the true, unrounded result's position relative to the two nearest representable floats, and what does ties-to-even do next?
3. What's the difference between round-toward-zero and round-toward-negative-infinity, and on which sign of input do they actually differ?
4. Why can double rounding produce a different result than a single direct rounding, even though each individual rounding step is itself "correct"?
5. Why doesn't IEEE 754 require `Math.exp` or `Math.sin` to be correctly rounded, when it requires it for `+`, `-`, `×`, `÷`, and `√`?

<details>
<summary>Answers</summary>

1. Round-half-up always breaks ties in the same direction, so over a long sequence of exact ties the rounding error accumulates a directional bias. Ties-to-even breaks ties based on the data (parity of the kept bit), so up-rounds and down-rounds on ties roughly balance out over a large population, eliminating that systematic drift.
2. G=1, R=0, S=0 means the discarded portion is exactly half a ULP — an exact tie between the truncated value and the value one ULP up. Since it's an exact tie, ties-to-even looks at the last kept bit: if it's already 0 (even), round down (keep as is); if it's 1 (odd), round up to make it even.
3. Round-toward-zero always moves the result toward 0 in magnitude (never increases magnitude); round-toward-negative-infinity always moves the result toward the more negative end of the number line. For positive numbers, "toward zero" and "toward -∞" are the same direction (down). They diverge only for negative numbers: -2.9 rounds to -2 under toward-zero (magnitude decreases, toward zero) but to -3 under toward-(-∞) (moves further negative).
4. Each rounding step individually satisfies its own precision's correct-rounding rule, but the first rounding can shift the value to just the "wrong" side of a rounding boundary for the *second* rounding — a boundary that a single direct rounding straight from the exact result to the final precision would have resolved differently. Correct rounding is only a guarantee about one hop, not the composition of two hops.
5. Correctly rounding a transcendental function in general requires knowing, in the worst case, an unbounded number of digits of the true result to determine which side of a rounding boundary it falls on (the Table Maker's Dilemma) — there's no general algorithm that bounds this in advance for arbitrary functions and precisions, making a blanket guarantee impractical for general-purpose math libraries, unlike the five basic operations where the exact result is always a bounded-precision computation away.

</details>

## TL;DR

IEEE 754 defines four rounding modes — round-to-nearest-ties-to-even (the default, everywhere), and three directed modes (toward zero, toward +∞, toward -∞). Ties-to-even beats "round half up" because it doesn't introduce a systematic directional bias across many ties. The five basic operations (`+ - × ÷ √`) are required to be **correctly rounded**: computed as if with infinite precision, then rounded exactly once, guaranteeing at most half a ULP of error — a hard bound that all of floating-point error analysis leans on. Hardware achieves this with just three extra bits per operation — guard, round, and sticky — which together are enough to tell whether the true result is below, above, or exactly on a rounding boundary. This guarantee covers exactly one rounding hop: chain two roundings together (double rounding, historically an x87 hazard) and the composed result can occasionally diverge from a single direct rounding. And the guarantee never extends to transcendental functions like `sin` or `exp` at all — the Table Maker's Dilemma makes correctly-rounded transcendentals expensive enough that most libraries don't promise them, so don't expect bit-for-bit reproducibility there.
