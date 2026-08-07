# Why 0.1 + 0.2 !== 0.3
> Every float involved is an exact number — the "error" is entirely in the roundings that happen on the way in and on the way out.

**Tier:** 4/10 - Why 0.1 + 0.2 !== 0.3 | **Lesson handle:** `why-point-one-plus-point-two`

## Intuition

You've seen the meme. Open a JS console, a Python REPL, almost any language with IEEE 754 floats, and type `0.1 + 0.2`. You get `0.30000000000000004`. Not `0.3`. People treat this as evidence that floating-point math is "fuzzy," "approximate," or "broken." It's none of those things. It's the single most predictable, deterministic operation your computer performs — the same bits go in, the same bits come out, every single time, on every conforming machine, forever.

The confusion comes from conflating two different objects that happen to share the same decimal spelling: the number **0.1** that you meant, and the float that your language actually stored when you typed `0.1`. Those are not the same number. The stored float is a specific, exact, knowable rational number — it just isn't exactly one tenth. From Rung 1 you already know why: 0.1 in binary is a repeating fraction (`0.0001100110011...₂`), and float64 only has 52 mantissa bits to hold it, so it gets cut off and rounded. From Rung 3 you know exactly how that cutoff is encoded: sign, biased exponent, 52-bit fraction, implicit leading 1.

This lesson connects those two rungs to answer the actual question people are asking when they see `0.30000000000000004`: *where, precisely, did the error come from, and why does it show up here and not somewhere else?* The answer is that there isn't one blob of "floating-point error." There are four distinct rounding events in `0.1 + 0.2 === 0.3`, and you can point at each one, show its exact input and exact output, and watch the discrepancy accumulate one step at a time.

## What's actually happening

Start from a fact you already have from Rung 2 and Rung 3: every finite float64 value is an **exact** binary fraction — a specific rational number with a terminating binary expansion, because that's all a finite significand times a power of two can ever produce. Floats are not approximate the way a physical ruler is approximate. `0.1` as stored is not "close to a tenth, give or take some fuzz" — it is *exactly* one specific number, to infinite precision, and you could write out every one of its decimal digits if you wanted to (there are 55 of them before it terminates).

So "floating point error" doesn't live inside a float. It lives in the *conversions* that happen when you cross the boundary between decimal text and binary floats, and in the *operations* that combine floats together. Four such crossings happen in the expression `0.1 + 0.2 === 0.3`:

1. The literal `0.1` gets parsed and rounded to the nearest representable float64.
2. The literal `0.2` gets parsed and rounded to the nearest representable float64.
3. Those two floats get added, and the exact mathematical sum gets rounded to the nearest representable float64.
4. The literal `0.3` gets parsed and rounded to the nearest representable float64 (separately, for the comparison).

That's it. Four roundings, each one independently correct — IEEE 754 guarantees "round to nearest, ties to even" for parsing and for the four basic arithmetic operations (you'll get the formal guarantee in Rung 7). The surprise is entirely a matter of whether steps 1+2+3 land you on the same float that step 4 lands you on. They don't, and once you see the exact numbers, it's obvious why not.

### The exact stored values

Here is what float64 actually holds for each literal, shown to enough decimal digits that the tail becomes visible (this is the exact value — no rounding, no ellipsis needed, it terminates):

| Literal | Nearest float64 (exact decimal value) | Direction of rounding |
|---|---|---|
| `0.1` | 0.1000000000000000055511151231257827021181583404541015625 | rounded *up* |
| `0.2` | 0.200000000000000011102230246251565404236316680908203125 | rounded *up* |
| `0.3` | 0.299999999999999988897769753748434595763683319091796875 | rounded *down* |

Every one of those numbers is exact — literally the value living in 64 bits of memory, decoded fully, with nothing hidden. Notice the pattern already: 0.1 rounded *up* past the true one-tenth, 0.2 rounded *up* past the true two-tenths, and 0.3 rounded *down* below the true three-tenths. The true mathematical sum of the *stored* 0.1 and the *stored* 0.2 is:

```
0.1000000000000000055511151231257827021181583404541015625
+ 0.200000000000000011102230246251565404236316680908203125
= 0.3000000000000000166533453693773481063544750213623046875
```

That sum is a real, exact rational number — but it is *not itself a representable float64*, because it doesn't fit the "significand × 2^exponent" shape with only 52 mantissa bits. So the hardware does what IEEE 754 requires: it rounds that exact sum to the nearest float64. And the nearest float64 to `0.3000000000000000166...` turns out to be:

```
0.3000000000000000444089209850062616169452667236328125
```

...which is **one ULP above** the float64 that the literal `0.3` rounds to. Two different floats, one ULP apart, both legitimately "the closest float64 to something." One is the closest float64 to *the true sum of the stored 0.1 and 0.2*. The other is the closest float64 to *the true decimal value three-tenths*. They are neighbors, not the same address — so `0.1 + 0.2 === 0.3` compares two distinct bit patterns and (correctly) reports `false`. Printing `0.1 + 0.2` shows `0.30000000000000004` because the display routine finds the shortest decimal string that round-trips back to that specific float, and the shortest such string happens to need that extra `4` to distinguish it from the neighboring float that `0.3` itself would print as.

### Why three roundings beats one

The deep reason this particular pair of literals misbehaves — while, say, `0.5 + 0.25 === 0.75` works perfectly — is the *number of independent roundings* on each side of the comparison, and whether those roundings happen to cancel or compound.

- `0.5`, `0.25`, and `0.75` are all exactly representable (they're sums of powers of two: 1/2, 1/4, 1/2+1/4). Zero rounding error anywhere. Both sides are exact, so they're equal.
- `0.1`, `0.2`, and `0.3` are all *not* exactly representable. The left side of `0.1 + 0.2 === 0.3` goes through **two roundings at parse time plus one rounding at addition time** — three independent chances for error to accumulate in one direction. The right side goes through **one rounding at parse time** — a single independent rounding. There is no mathematical reason three independent roundings should land on the same float as one independent rounding of a different exact value. Sometimes they will coincide (rounding errors can cancel by luck); here they don't.

This is the general shape of the bug class: **whenever you round more than once on the way to a comparison, you should expect the roundings not to cancel.** It's not that addition is broken — addition of the two *stored* floats was computed exactly right, then correctly rounded. It's that "the float you get from parsing `0.1` plus the float you get from parsing `0.2`" was never mathematically guaranteed to equal "the float you get from parsing `0.3`" in the first place. Expecting otherwise is expecting three independent roundings to conspire perfectly, every time, for every possible pair of decimal literals. They don't, and they can't be made to in general.

```mermaid
flowchart TD
    A["literal 0.1"] -->|round to nearest float64| A2["stored 0.1<br/>(exact, ends ...055511...)"]
    B["literal 0.2"] -->|round to nearest float64| B2["stored 0.2<br/>(exact, ends ...011102...)"]
    A2 --> C["exact sum of stored 0.1 + stored 0.2<br/>(not itself representable)"]
    B2 --> C
    C -->|round to nearest float64<br/>3rd rounding on this side| D["computed result<br/>...0000444089... "]
    E["literal 0.3"] -->|round to nearest float64<br/>only rounding on this side| F["stored 0.3<br/>...9999988898..."]
    D -->|bit pattern compare| G{"D === F ?"}
    F --> G
    G -->|"one ULP apart"| H["false"]
```
**Three independent roundings on the left, one on the right — they land on adjacent, not identical, floats.**

> **Common misconception:** "0.1 + 0.2 gives 0.30000000000000004 because the computer can't do math precisely enough." False — the addition itself is exact and correctly rounded. The imprecision is entirely in converting the decimal text `0.1` and `0.2` into binary in the first place; the machine then adds those two *specific, exact* binary values perfectly and rounds the true sum correctly. If you started from the exact binary fractions 0.1 and 0.2 actually represent, IEEE addition would give you back exactly the sum shown above, with zero additional error — the arithmetic isn't the problem, the *inputs already weren't 0.1 and 0.2*.

### Round-tripping: how you know you've seen the "real" number

One useful sanity check ties directly back to what a float actually stores. Float64 has 52 explicit mantissa bits (53 bits of precision counting the implicit leading 1), which gives roughly 15.95 decimal digits of information. The guarantee that follows is: **if you print a float64 with 17 significant decimal digits, and parse that string back, you always get the identical bit pattern you started with.** Seventeen digits is not a rounding target for display — it's the smallest number of digits that is *always sufficient* to round-trip any float64 uniquely, because the gaps between adjacent float64 values are never smaller than what 17 significant digits can distinguish. (Most language runtimes actually print the *shortest* string that round-trips, which is usually far fewer than 17 digits — that's why `0.1 + 0.2` shows `0.30000000000000004`, 17 significant digits, rather than the full 55-digit exact decimal expansion above.)

This matters for this lesson because it tells you the tables above aren't an approximation or a "sufficiently precise" rendering — they are, when carried out to the terminating digit, the literal, exact contents of the float. There's nothing more precise to ask for. The float doesn't have a "real" value hiding behind the printed one; the full decimal expansion (which always terminates, because denominators are powers of two) *is* the real value.

## The workflow (copy this)

When you (or a teammate, or a bug report) hit an unexpected float inequality like this, work it top to bottom instead of guessing:

1. **Identify every literal and every operation between the two sides being compared.** Count the roundings: one per literal parsed, one per arithmetic operation performed (each `+`, `-`, `×`, `÷` is its own rounding event under IEEE 754).
2. **If the counts differ on the two sides, expect inequality by default.** Equality would require the roundings to cancel exactly, which is not guaranteed by anything in the standard.
3. **Get the exact decimal expansion of each float involved**, not the shortest-round-trip printed form. In most languages this means asking for extra digits of precision (e.g. Python's `decimal.Decimal(x)`, or formatting with 20+ significant digits) rather than trusting the default `print`/`str` output, which deliberately hides the tail.
4. **Compare the exact expansions pairwise**, the way the tables above do, to see exactly where rounding pushed each value up or down relative to the "true" decimal number.
5. **Locate the specific rounding that broke the equality** — usually it's the extra arithmetic-operation rounding on the side with more operations, same as steps 3 vs step 4 in the walkthrough above.
6. **Fix the actual problem, not the symptom.** The fix is never "add more digits" or "hope harder" — it's picking a comparison strategy suited to the domain, which is the subject of Rung 9 (tolerance-based comparison, exact integer domains, decimal types for money). This lesson's job is only to make sure you can *locate* the rounding, not to teach the fix.

## Produce the artifact

Build the exact-value table for yourself so you're not taking the numbers above on faith — this is the same technique you'll reuse any time a float comparison surprises you.

In a language with arbitrary-precision decimal conversion (Python is the easiest), run:

```python
from decimal import Decimal

for label, x in [("0.1", 0.1), ("0.2", 0.2), ("0.3", 0.3), ("0.1+0.2", 0.1 + 0.2)]:
    print(label, "=", Decimal(x))
```

`Decimal(x)` on a Python float performs an *exact* conversion — it doesn't round or approximate, it reads out the literal binary value bit for bit and expresses it in decimal. That's what produced every number in the tables above. Confirm for yourself that:

- `Decimal(0.1)` and `Decimal(0.2)` both end in digits above the "true" value (rounded up).
- `Decimal(0.3)` ends in digits below the "true" value (rounded down).
- `Decimal(0.1 + 0.2)` is one ULP above `Decimal(0.3)` — specifically, its last visible digits are `...0444089...` where `0.3`'s are `...9988898...`, and the gap between them is exactly `2^-54` (one ULP at that magnitude — you'll get the general ULP formula in Rung 5).

If you don't have Python handy, any language that exposes the raw bits works too — reinterpret the float's 8 bytes as a 64-bit integer (JS: a `DataView` with `getFloat64`/`setBigUint64`; C: a `union` or `memcpy` into a `uint64_t`) and decode sign/exponent/mantissa by hand using the layout from Rung 3. Either path gets you to the same exact decimal expansions and the same one-ULP gap.

## Pitfalls

- **Blaming "floating-point precision" in the abstract.** There's no generic fuzziness to blame — there is a specific, locatable rounding event. If you can't point to which literal or which operation introduced the discrepancy, you haven't actually diagnosed the bug yet.
- **Assuming more decimal places in the literal fixes it.** Typing `0.1000000` changes nothing; it parses to the identical float as `0.1`. The rounding happens at the level of the binary representation, not the number of decimal digits you typed.
- **Assuming the bug is in addition.** The addition step is correctly rounded — it's IEEE-guaranteed to produce the float nearest the *true* sum of the two operands' *stored* values. The "error," such as it is, was already baked in before the `+` ever ran.
- **Expecting `0.1 + 0.2` to differ from `0.3` by "some tiny epsilon" in a vague sense, without checking the ULP is exactly one.** It's not "close but off" — it is the literal adjacent float. That's a very specific, very small kind of wrong, not a vague kind. (Formalizing "one ULP" is Rung 5's job — for now just notice the gap is the smallest possible nonzero gap at that magnitude.)
- **Concluding all decimal fractions misbehave.** `0.5 + 0.25 === 0.75` is `true`, exactly, with zero rounding anywhere, because those three values are all sums of powers of two. The failure mode is specific to values whose binary expansion doesn't terminate — most decimal fractions, but not all.
- **Trying to "fix" this by rounding the comparison to N decimal places as a reflex.** That's a real technique (tolerance-based comparison) but it has real failure modes of its own — covered properly in Rung 9. Reaching for it here without understanding why is how you get a new bug instead of a fixed one.

## Terms used

- **Literal** — the decimal text (`0.1`) you write in source code, as distinct from the binary float value it gets parsed into.
- **Parsing / conversion rounding** — the rounding that happens once, at compile- or run-time, when decimal text is converted to the nearest representable float64.
- **Exact value (of a float)** — the literal, terminating decimal number that a given bit pattern represents with zero approximation; every finite float has one.
- **Rounding event** — any single point where an infinite-precision or non-representable result gets snapped to the nearest representable float; parsing and each arithmetic operation are each one event.
- **ULP (unit in the last place)** — the gap between one float64 and its next-adjacent representable neighbor at that magnitude; formalized fully in Rung 5, used here only informally to describe "one step away."
- **Round-tripping** — printing a float as decimal text and re-parsing it, and getting back the identical bit pattern; guaranteed for float64 at 17 significant decimal digits.

## Going deeper

- Read Goldberg, *What Every Computer Scientist Should Know About Floating-Point Arithmetic* (the canon for this whole ladder) — Section 1's "Rounding Error" discussion is exactly this lesson's mechanism, generalized and formalized.
- Try the same exact-decimal-expansion technique from "Produce the artifact" on other pairs that people assume are "fine" or "broken" — e.g. `0.1 + 0.1 + 0.1 === 0.3` (three roundings vs one, different outcome than `0.1+0.2` because the errors compound differently), or `1.1 - 1.0 === 0.1` — and predict the result from the rounding-count rule before you run it.
- Every mainstream language with IEEE 754 doubles (Python, JS, Java, C, Go, Rust, Swift, C#, ...) produces the *identical* bit pattern for `0.1 + 0.2`, because IEEE 754 fully specifies parsing and addition down to the bit. This is a property of the number format, not of any particular language's math library — a fact worth having ready the next time someone claims "language X has worse float math than language Y."

## Check yourself

1. Why is it wrong to say the addition `0.1 + 0.2` itself introduces rounding error?
2. `0.5 + 0.25 === 0.75` evaluates to `true`. Using the rounding-count reasoning from this lesson, explain why, without appealing to "those are nicer numbers."
3. If you saw the exact decimal expansion of a float64 print out and it *didn't* terminate after finitely many digits, what would that tell you about your tooling (not about the float)?
4. Why does printing `0.1 + 0.2` show `0.30000000000000004` — specifically, why that many digits and not more or fewer?
5. You're told two floats compare unequal after a chain of arithmetic. What's the first thing this lesson's workflow tells you to count, before you look at a single digit?

<details>
<summary>Answers</summary>

1. Addition under IEEE 754 is correctly rounded: it computes the *exact* mathematical sum of its two operands (whatever floats those operands actually are) and rounds that exact sum to the nearest representable float64 — a single, well-defined rounding applied to a value that was already imprecise going in. The error in `0.1 + 0.2` was introduced when the literals `0.1` and `0.2` were parsed, not by the `+` operator, which behaved perfectly.
2. 0.5 = 2⁻¹, 0.25 = 2⁻², and 0.75 = 2⁻¹ + 2⁻² — all three are exact sums of powers of two, so all three terminate in binary and are represented with zero rounding error at parse time. With zero roundings on either side of the comparison (rather than three vs. one), there's no discrepancy to accumulate, so the comparison is exact.
3. It would mean the tool isn't actually decoding the exact stored value — every finite float64 is a rational number of the form significand × 2^exponent, which always has a terminating binary expansion and therefore a terminating decimal expansion too. A non-terminating "exact" printout indicates the tool is still doing some form of rounding or approximation internally.
4. 17 significant decimal digits is the number guaranteed to round-trip any float64 back to its exact bit pattern, but most runtimes print the *shortest* decimal string that still round-trips correctly — for this particular float, the shortest such string needs those 17 digits (ending in `...04`) to distinguish it from its neighbor (the float that `0.3` itself parses to), so that's what gets printed.
5. Count the number of independent rounding events on each side of the comparison — one per literal parsed plus one per arithmetic operation performed. Unequal counts predict you should expect inequality by default; that's the first diagnostic move, before inspecting any specific digit.

</details>

## TL;DR

`0.1`, `0.2`, and `0.3` are each rounded once at parse time to the nearest float64, and none of those roundings land you on the "true" decimal value — 0.1 and 0.2 both round up, 0.3 rounds down. Adding the *stored* 0.1 and 0.2 is computed exactly and rounded once more (three roundings total on the left), while the literal `0.3` gets only its one parse-time rounding on the right. Three independent roundings have no reason to land on the same float as one independent rounding of a different number, and here they don't — they land one ULP apart. Every float involved is an exact, knowable rational number; the "error" is not in any float, and not in the addition, but entirely in the two-vs-one mismatch of rounding events between the two sides of the comparison. Locate the roundings, don't blame vague "imprecision," and you can predict — not just observe — when this will bite you.
