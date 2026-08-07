# The IEEE 754 Bit Layout
> Sign bit, biased exponent, fraction — read left to right, add the invisible leading 1, done.

**Tier:** 3/10 - The IEEE 754 Bit Layout | **Lesson handle:** `ieee754-bit-layout`

## Intuition

Rung 2 gave you binary scientific notation: any nonzero number written as ±1.f × 2^e. That's a *format for thinking*, but it isn't a format for *storing* — it doesn't say how many bits the fraction gets, how many the exponent gets, or how a negative exponent is written down without a minus sign eating a bit pattern you need for something else.

IEEE 754 is the committee's answer to "okay, now put that in a fixed number of bits, in a way that every CPU, language, and file format can agree on." Once you've seen the layout, `0x3FE0000000000000` stops being an opaque hex blob and becomes a small, mechanical decoding puzzle — three fields, read left to right, one lookup table (the bias), one implicit bit you have to remember is there because it's *never actually stored*.

This lesson is entirely about that container: how many bits go where, why the exponent is stored with an offset instead of a sign, and how to decode and encode by hand. It does not cover what happens when the exponent field is all zeros or all ones — that's Rung 6. Right now, just notice those two patterns exist and are being held in reserve.

## What's actually happening

### The three fields

Every IEEE 754 binary float is carved into three contiguous bit fields, most significant bit first:

```
[ sign ][    exponent    ][             fraction (mantissa)             ]
```

The two formats you'll meet constantly:

| Format | Total bits | Sign | Exponent | Fraction | Bias | JS / common name |
|---|---|---|---|---|---|---|
| binary64 | 64 | 1 | 11 | 52 | 1023 | `double`, JS `number` |
| binary32 | 32 | 1 | 8 | 23 | 127 | `float` |

(binary16 and bfloat16 exist too — they're Rung 10's territory, not this one.)

**Sign** is exactly what it sounds like: 0 for positive, 1 for negative. One bit, no tricks.

**Exponent** is stored *biased* — more on why below — as an unsigned integer. For binary64 that's 11 bits, so the raw field holds 0 to 2047. Subtract the bias (1023) to get the real, signed exponent, which then ranges from -1022 to +1023 for normal numbers. (0 and 2047 are the reserved patterns from Rung 2's foreshadowing — Rung 6 owns them.)

**Fraction** (often called the mantissa, though that term technically includes the implicit bit too) stores the bits *after* the leading 1 from Rung 2's ±1.f × 2^e form. For binary64 that's 52 bits. The leading 1 itself is never written down — it's implicit, assumed, free. This is sometimes called the "hidden bit" trick, and it's why 52 stored bits buy you 53 bits of precision.

### Why the exponent is biased, not signed

Rung 2 told you the exponent needs a sign — it can be negative (for numbers smaller than 1) or positive (for numbers larger than 2). The obvious move would be two's complement, the same scheme integers use. IEEE 754 doesn't do that. It stores `actual_exponent + bias` as a plain unsigned number instead.

The payoff is bit-for-bit comparability. If you take two positive floats and compare their raw 64-bit patterns as if they were plain unsigned integers, the one with the larger bit pattern *is* the larger float — no float-specific comparison logic needed, sign bit and all lining up correctly because sign is the top bit and exponent is next, most-significant-first, monotonically increasing with magnitude. Two's complement exponents would break this: a negative exponent (small number) would have its top bit set, making it look numerically *larger* than a positive exponent (big number) when compared as raw bits. Biasing sidesteps that entirely by keeping the exponent field non-negative regardless of what the real exponent is doing. Hardware comparators, sort routines, and even naive byte-wise comparisons all benefit from this for free.

> **Common misconception:** "The bias is just an implementation detail I can ignore." It isn't optional trivia — it's the reason integer comparison instructions can be reused for float comparison (same-sign case), which is a real performance and simplicity win baked into the format. It's also the single most common source of off-by-1023 errors when people try to hand-decode a float for the first time.

### The implicit leading 1

Because every normalized binary scientific-notation number looks like 1.f × 2^e (Rung 2), the leading 1 before the point is *always* 1 for any normal float — so IEEE 754 doesn't bother storing it. The stored fraction field holds only `f`, the bits after the point. When decoding, you mentally prepend "1." to the fraction bits before applying the exponent. When encoding, you normalize first, then drop that leading 1 before writing the fraction field.

This is worth exactly one to double-check because it trips people up in exactly one place: subnormals (Rung 6) don't get this implicit 1 — but you don't need to worry about that yet. For every number you'll decode in this lesson, the implicit 1 is there.

### Decoding, step by step

```mermaid
flowchart TD
    A["Raw bit pattern (hex or binary)"] --> B["Split into sign | exponent | fraction"]
    B --> C["Sign bit: 0 -> positive, 1 -> negative"]
    B --> D["Exponent field (unsigned int)"]
    D --> E["Subtract bias: 1023 (binary64) or 127 (binary32)"]
    B --> F["Fraction field: prepend implicit leading 1"]
    E --> G["value = (-1)^sign x 1.fraction x 2^(exponent - bias)"]
    F --> G
    C --> G
```
**The decode pipeline: three fields feed one formula — sign flips it, exponent scales it by a power of two, fraction sets the precision.**

Written as a formula for binary64:

```
value = (-1)^sign × (1 + fraction / 2^52) × 2^(exponent_field - 1023)
```

### Worked example 1: decode `0x3FE0000000000000`

Step 1 — hex to binary. Each hex digit is exactly 4 bits, so expand all 16 digits:

```
3    F    E    0    0    0    0    0    0    0    0    0    0    0    0    0
0011 1111 1110 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000
```

Step 2 — carve the 64 bits into the three fields (1 / 11 / 52):

```
sign (1):      0
exponent (11): 01111111110
fraction (52): 0000000000000000000000000000000000000000000000000
```

Step 3 — sign: `0` → positive.

Step 4 — exponent field as decimal: `01111111110₂ = 1022`. Subtract the bias: `1022 - 1023 = -1`.

Step 5 — fraction: all zero, so with the implicit leading 1 the significand is `1.0`.

Step 6 — assemble: `+1.0 × 2⁻¹ = 0.5`.

`0x3FE0000000000000` decodes to exactly **0.5**. This is a good sanity-check example precisely because 0.5 is one of the rare decimal fractions (Rung 1: denominator is a power of 2) that binary stores exactly — no rounding anywhere in this example, pure mechanics.

### Worked example 2: encode `6.25`

Step 1 — convert to binary (Rung 1 mechanics). `6 = 110₂`. `0.25 = 0.01₂` (since 0.25 = 1/4 = 2⁻²). So `6.25 = 110.01₂`.

Step 2 — normalize to 1.f × 2^e form (Rung 2). Slide the point left 2 places: `110.01₂ = 1.1001₂ × 2²`.

Step 3 — sign: positive, so `sign = 0`.

Step 4 — exponent: real exponent is `2`. Biased: `2 + 1023 = 1025`. As 11-bit binary: `1025 = 10000000001₂`.

Step 5 — fraction: take the bits after the leading `1.` — that's `1001` — and right-pad with zeros to fill all 52 bits: `1001000000000000000000000000000000000000000000000000`.

Step 6 — assemble the 64 bits and regroup into hex nibbles:

```
0 10000000001 1001000000000000000000000000000000000000000000000000
= 0100 0000 0001 1001 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000
=  4    0    1    9    0    0    0    0    0    0    0    0    0    0    0    0
```

`6.25` encodes to **`0x4019000000000000`**. Like 0.5, this is exact — `6.25` terminates in binary (Rung 1) so no rounding happens here either. (0.1 will not be so lucky — that's Rung 4.)

### Reserved patterns, foreshadowed only

Two exponent-field bit patterns are carved out and never mean "a normal number at that exponent":

- **All zeros** (`00000000000` for binary64) — reserved for zero and subnormals.
- **All ones** (`11111111111` for binary64, i.e. 2047) — reserved for infinities and NaN.

That's the entire reserved-exponent story for this lesson. What each pattern actually *does* — signed zero, gradual underflow, the difference between quiet and signaling NaN — is Rung 6's job. The only thing to internalize here is that the exponent field's range of 0–2047 is not fully "normal numbers"; the two endpoints are held back on purpose, which is *why* normal exponents only reach -1022 to +1023 instead of -1023 to +1024.

## The workflow (copy this)

A repeatable hand-decode procedure for any IEEE 754 binary64 hex value:

1. Expand each hex digit to 4 binary bits (16 digits → 64 bits).
2. Slice off bit 1 (sign), next 11 bits (exponent field), remaining 52 bits (fraction field).
3. Convert the exponent field to decimal, subtract 1023.
4. Prepend an implicit `1.` to the fraction bits.
5. Compute `(-1)^sign × 1.fraction₂ × 2^(unbiased exponent)`.
6. Convert the binary significand to decimal (Rung 1 mechanics, in reverse).

And the mirror procedure to encode a decimal number:

1. Convert the number to binary (integer part + fractional part separately, Rung 1).
2. Normalize to `1.f × 2^e` (Rung 2) — this gives you the real exponent and the fraction bits.
3. Add the bias to the real exponent, write the biased exponent as an 11-bit (or 8-bit for binary32) unsigned integer.
4. Write the sign bit.
5. Write the fraction bits (post-leading-1), right-padded with zeros to 52 bits (or truncated/rounded if it doesn't fit — that's Rung 7's problem, not this lesson's).
6. Regroup the 64 bits into hex nibbles.

## Produce the artifact

Do this by hand, then verify with a calculator or your language's bit-inspection tools (e.g. in a browser console, `new DataView(new Float64Array([x]).buffer).getUint32(0).toString(16)` gets you partway; Python's `struct.pack('>d', x).hex()` is cleaner).

1. Decode `0x4010000000000000` by hand using the workflow above. (Expect a small positive integer.)
2. Decode `0xC008000000000000` by hand. Note the sign bit — walk through what changes in the formula versus example 1.
3. Encode `-1.5` to its 64-bit hex representation by hand.
4. Encode `100.0` to its 64-bit hex representation by hand.
5. For each of the four, verify with a tool. If any disagree, redo the field-slicing step first — that's the most common hand-arithmetic slip.

Write down your bias arithmetic explicitly each time (`biased = real + 1023`, `real = biased - 1023`) rather than doing it in your head — this is the step where off-by-one and sign errors creep in.

## Pitfalls

- **Forgetting the implicit leading 1.** The stored fraction is *after* the point, not the whole significand. Decoding without adding the `1.` back in gives you a number roughly half of what it should be (or wildly off, depending on the exponent).
- **Subtracting the bias from the wrong thing.** The bias applies to the exponent *field's decimal value*, not to the raw binary digits and not to the final answer. Compute the field's decimal value first, then subtract.
- **Mixing up binary32 and binary64 biases.** 127 for single precision, 1023 for double precision. They are not related by a simple factor — don't try to derive one from the other, just memorize both or look them up.
- **Treating the fraction as a fraction bit-for-bit sum instead of a binary fraction.** `1001₂` after the point means `2⁻¹ + 2⁻⁴`, not "1001" read as if it were four independent flags. Convert it the same way you'd convert any binary fraction (Rung 1).
- **Assuming hex-to-binary is anything other than mechanical digit substitution.** Each hex digit maps to exactly 4 bits, always, with leading zeros kept. Skipping a leading zero (writing `E` as `1110` but `0` as nothing instead of `0000`) misaligns every field after it.
- **Confusing the reserved exponent patterns with "an error in my arithmetic."** If you decode a field and get exponent bits of all `1`s or all `0`s, that's not a bug in your hand-decoding — it's IEEE 754 deliberately routing you to the special-value machinery you'll meet in Rung 6. For this lesson's purposes, just recognize the pattern and note it; don't try to interpret it yet.

## Terms used

- **Sign bit** — single bit, 0 for positive, 1 for negative; top bit of the format.
- **Exponent field** — the biased, unsigned representation of the power of two; 11 bits (binary64) or 8 bits (binary32).
- **Bias** — the fixed offset (1023 for binary64, 127 for binary32) added to the real exponent before storage, and subtracted back out during decoding.
- **Fraction / mantissa** — the stored bits after the implicit leading 1; 52 bits (binary64) or 23 bits (binary32). "Mantissa" is used loosely to mean either the fraction field or the fraction field plus the implicit 1 — context disambiguates.
- **Implicit leading bit ("hidden bit")** — the `1` before the point in `1.f × 2^e` that is never stored because it's always 1 for normal numbers.
- **binary64 / binary32** — the IEEE 754 standard's own names for what C calls `double`/`float` and JavaScript's single `number` type uses (always binary64) internally.
- **Normal number** — any float whose exponent field is neither all-zeros nor all-ones; has the implicit leading 1. (Contrast with subnormals, Rung 6.)

## Going deeper

- David Goldberg, *What Every Computer Scientist Should Know About Floating-Point Arithmetic* (ACM Computing Surveys, 1991) — the canon for this entire guide. Its early sections lay out exactly this bit-layout material with the historical rationale for why IEEE 754 standardized what it did, superseding a chaotic era where every vendor had incompatible floating-point formats.
- The IEEE 754-2008 / 754-2019 standard itself formally defines binary16, binary32, binary64, and binary128, plus decimal floating-point formats this guide doesn't cover.
- Once bias and the hidden bit are second nature, Rung 4 puts this layout to work: decoding the *actual* stored bit patterns for 0.1, 0.2, and 0.3, and watching exactly where the extra bit of error comes from.

## Check yourself

1. Why does IEEE 754 store the exponent with a bias instead of using two's complement, the way signed integers do?
2. In the fraction field, what does the implicit leading bit represent, and why is it never actually stored?
3. Decode this binary64 hex value by hand: `0xBFF0000000000000`. Show the sign, exponent, and fraction steps separately.
4. What are the two reserved exponent-field bit patterns for binary64, expressed as either "all zeros" / "all ones" or as their decimal field values?
5. A binary32 float has an 8-bit exponent field with bias 127. If the stored (biased) exponent field reads as decimal 130, what is the real, unbiased exponent?

<details><summary>Answers</summary>

1. Two's complement would make the sign bit of the exponent conflict with bit-pattern-based comparison: a negative real exponent (small magnitude number) would set the exponent's top bit, making its raw bit pattern look larger than a positive-exponent (large magnitude) number's pattern. Biasing keeps the exponent field non-negative and monotonically increasing with the real exponent, so two same-sign floats can be compared correctly by comparing their raw bits as plain unsigned integers.
2. It represents the leading `1` in the normalized form `1.f × 2^e` from Rung 2. Since every normal float's significand starts with exactly `1.` before the point, that bit carries no information — it's always the same value — so IEEE 754 doesn't waste a bit storing it. Decoding reconstructs it by prepending `1.` to the stored fraction.
3. `0xBFF0000000000000` → binary: `1011 1111 1111 0000...0000`. Sign bit = `1` → negative. Exponent field = `01111111111₂` = 1023 → real exponent = `1023 - 1023 = 0`. Fraction = all zeros → significand `1.0`. Value = `-1.0 × 2⁰ = -1.0`.
4. All-zeros exponent field (decimal 0) and all-ones exponent field (decimal 2047 for binary64). These are reserved for zero/subnormals and infinities/NaN respectively — full meaning covered in Rung 6.
5. `130 - 127 = 3`. The real exponent is `3`.

</details>

## TL;DR

- Every IEEE 754 float is three fields, most-significant-bit first: sign (1 bit), exponent (11 bits for binary64, 8 for binary32), fraction (52 bits for binary64, 23 for binary32).
- The exponent is stored *biased* (add 1023 for binary64, 127 for binary32) as an unsigned number — this makes same-sign floats comparable by raw-bit comparison, unlike two's complement would.
- The fraction field stores only what comes *after* the implicit leading `1.` in normalized `1.f × 2^e` form — that bit is never stored, only assumed.
- Decode formula: `value = (-1)^sign × (1 + fraction/2^52) × 2^(exponent_field − bias)`.
- `0x3FE0000000000000` decodes to exactly `0.5`; `6.25` encodes to exactly `0x4019000000000000` — both exact because both terminate in binary (Rung 1).
- Hex-to-binary expansion is mechanical: each hex digit is exactly 4 bits, always, including leading zeros.
- Two exponent-field patterns are reserved — all-zeros and all-ones — and are not normal numbers; what they mean is Rung 6's subject, not this lesson's.
- binary32's bias (127) and binary64's bias (1023) are independent constants — don't try to derive one from the other.
