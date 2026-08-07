# Comparing Floats and Exact Domains
> Floats hold every integer up to 2^53 exactly — inside that fence compare with `==`; outside it, or with money, change representations, not tolerances.

**Tier:** 9/10 - Comparing Floats and Exact Domains | **Lesson handle:** `L09-safe-comparison-and-money`

## Intuition

By now you know the reflex: never compare floats with `==`. It's good advice for the wrong reason, applied too broadly. The actual rule has two parts, and most people only learned the first one.

Part one: floats that come out of *arithmetic* — sums, products, anything with rounding in its history — should not be compared for exact equality, because the last rung showed you why `0.1 + 0.2` lands one ULP away from the literal `0.3`. That part everyone knows.

Part two, the part that gets skipped: floats that were never computed — a literal you assigned, a loop counter that only ever added whole numbers, a value you round-tripped through JSON without touching — carry *no* rounding error to compare against. `==` on those is not just safe, it's correct, and reaching for a fuzzy epsilon comparison there is a bug waiting to happen, not a safety measure.

And there's a third region entirely, one where the whole floats-vs-tolerance conversation is the wrong conversation: money. You don't make currency arithmetic safe by picking a better epsilon. You make it safe by refusing to store money in a float at all.

This lesson is about learning to sort every comparison you write into one of three bins — exact-safe, tolerance-needed, or wrong-domain — instead of pattern-matching "floats → always fuzzy compare" and getting it wrong in both directions.

## What's actually happening

### Bin 1: when `===` is actually correct

Rung 4 established that every finite float is an *exact* rational number — the fuzziness lives in the operations that produced it, not in the value itself. So the question "is `==` safe here?" reduces to: **did this value pass through an operation that could round?**

Safe cases:

- **Assignment, not computation.** `const x = 5;` then later `x === 5` — `x` was never touched by arithmetic, it's the exact float that represents 5. Compare away.
- **Integer arithmetic that stays inside the exact-integer range.** `a + b === c` where `a`, `b`, `c` are all whole numbers and their sum doesn't exceed `Number.MAX_SAFE_INTEGER` — this is discussed in depth below, but the short version is: float64 represents every integer from 0 to 2^53 exactly, and *integer* addition/subtraction of values in that range is also exact, because the true mathematical result is itself representable and needs no rounding.
- **Sentinel and identity checks.** `x === Infinity`, `x === -0` (careful — see the signed-zero pitfall from Rung 6), `Number.isNaN(x)` (never `x === NaN`, that's always false). These compare against exact, specific bit patterns, not "close to" values.
- **Round-tripped values.** If you serialize a float to a string with enough digits (17 significant digits guarantees round-trip for float64, per Rung 4) and parse it back, the result is bit-identical to the original. Comparing the parsed value to the original with `===` is correct.

The unifying test: **trace the value's history back to its last computation. If nothing in that history involved rounding, `===` is not just tolerable, it's the more correct choice** — a tolerance comparison would silently treat *different* exact values as equal, which is its own bug.

### Bin 2: when you need a tolerance — and why the naive one fails

Once a value has been computed — added, multiplied, divided, accumulated in a loop — it carries rounding error, typically on the order of a few ULPs (Rung 7's half-ULP-per-operation bound, compounded across however many operations touched it). Now you need "close enough," not "identical." The instinct is:

```
function nearlyEqual(a, b) {
  return Math.abs(a - b) < 0.00001;
}
```

This is the single most common wrong answer, and it fails in both directions because it picks one absolute distance and applies it at every magnitude, while Rung 5 already showed you that float spacing is *not* uniform — it doubles at every binade.

**It fails at large magnitudes** because the epsilon is too small relative to the spacing between adjacent floats out there:

```
let a = 100000000.1;
let b = 100000000.2;
nearlyEqual(a, b);   // false — but these differ by 0.1 in a context
                      // where 1e8's ULP is already ~1.5e-8, so 0.1
                      // is a huge, real difference — this case is
                      // actually fine. The problem shows up when the
                      // *true* mathematical answers agree but the
                      // computed floats differ by more than 1e-5
                      // simply because they're both huge:
let x = 123456789.123456 + 0.0000001;
let y = 123456789.123456;
nearlyEqual(x, y);   // false — 0.0000001 is smaller than a ULP out
                      // here, x and y may even be the *same* float,
                      // yet a fixed epsilon of 1e-5 would call two
                      // computations "different" even when they're
                      // legitimately within a couple ULPs of rounding
                      // noise on a much larger number where "close"
                      // should mean something bigger than 1e-5.
```

**It fails at small magnitudes** because the epsilon is enormous relative to the values involved:

```
let p = 0.00000001;   // 1e-8
let q = 0.00000002;   // 2e-8
nearlyEqual(p, q);    // true — but q is literally double p.
                       // A fixed 1e-5 epsilon swallows any two
                       // numbers below that threshold as "equal,"
                       // even when one is 100% larger than the other.
```

The fix is to stop asking "how far apart are they in absolute terms" and start asking "how far apart are they *relative to their own size*," with a floor for values near zero. This is the standard combined tolerance, the same shape used by `numpy.isclose` and most scientific libraries:

```
function nearlyEqual(a, b, relTol = 1e-9, absTol = 1e-12) {
  const diff = Math.abs(a - b);
  return diff <= Math.max(relTol * Math.max(Math.abs(a), Math.abs(b)), absTol);
}
```

Read it as two clauses OR'd together:
- **Relative term** (`relTol * max(|a|, |b|)`) — scales the tolerance up with the magnitude of the numbers, so "close" means the same *proportion* of error at 1e8 as at 1.0.
- **Absolute term** (`absTol`) — a floor that keeps the relative term from collapsing to zero when both values are near zero (where relative error is meaningless — everything near 0 is "infinitely" relatively far from 0).

Picking `relTol`: a reasonable default is something like 8-10x machine epsilon (Rung 5) if you've done a handful of operations, more if you've done a long accumulation (Rung 8's error-propagation bounds tell you how many ULPs of drift to expect). There's no universal correct constant — it depends on how many rounding operations fed into the values you're comparing.

### ULP-distance comparison

A second, related technique compares floats by counting how many representable floats lie between them — their **ULP distance** — rather than by a numeric tolerance at all. Because float64's bit pattern, reinterpreted as a signed-magnitude integer, sorts in the same order as the float values themselves (for same-sign floats), you can measure "how many steps apart" two floats are directly from their bits:

```
function ulpsBetween(a, b) {
  const bufA = new DataView(new ArrayBuffer(8));
  const bufB = new DataView(new ArrayBuffer(8));
  bufA.setFloat64(0, a);
  bufB.setFloat64(0, b);
  let intA = bufA.getBigInt64(0);
  let intB = bufB.getBigInt64(0);
  // convert signed-magnitude bit pattern to a monotonic ordering
  if (intA < 0n) intA = 0x8000000000000000n - intA;
  if (intB < 0n) intB = 0x8000000000000000n - intB;
  return intA > intB ? intA - intB : intB - intA;
}
```

This is the right tool when you want "these two results agree to within N floating-point steps" — it self-scales with the binade exactly the way relative tolerance does, but it's exact and integer, with no tolerance constant to tune. It's common in numerical library test suites (asserting a fast approximation is within, say, 4 ULPs of a reference implementation) and less common in application code, where a relative+absolute tolerance is usually easier to reason about.

```mermaid
flowchart TD
    A["Two floats to compare"] --> B{"Did either value\npass through arithmetic\n(sum, product, accumulation)?"}
    B -- "No — plain assignment,\nsentinel, or round-tripped" --> C["Use === safely"]
    B -- "Yes" --> D{"Is this quantity money\nor another exact-decimal domain?"}
    D -- "Yes" --> E["Don't compare floats at all —\nswitch representation (cents/BigInt/Decimal)"]
    D -- "No" --> F{"Do you need bit-level\naccuracy verification\n(e.g. testing a numeric kernel)?"}
    F -- "Yes" --> G["ULP-distance comparison"]
    F -- "No" --> H["Relative + absolute\ntolerance comparison"]
```
**Which comparison to use is a question about the value's history, not its type.**

### The 2^53 fence: exact integers in floats

Float64 has 52 explicit mantissa bits plus the implicit leading 1 (Rung 2), giving 53 bits of significand. That means **every integer from 0 to 2^53 (9,007,199,254,740,992) is representable exactly** — there are enough mantissa bits to hold the full binary value with no rounding, for any integer up to that size. `Number.MAX_SAFE_INTEGER` in JavaScript is defined as 2^53 − 1 (9,007,199,254,740,991), the largest integer *n* such that both *n* and *n* + 1 are exactly representable and distinguishable — a slightly conservative but easy-to-reason-about bound.

Past that fence, integers start skipping. At 2^53 the ULP (Rung 5) becomes exactly 2, so 2^53 + 1 is not representable — it rounds to 2^53 (or 2^53 + 2, depending on rounding mode; ties-to-even from Rung 7 picks 2^53, the even one). Concretely:

```
9007199254740992 === 9007199254740993;  // true — both round to the
                                          // same float, they're not
                                          // "close," they're identical
                                          // bit patterns
9007199254740992 + 1 === 9007199254740992;  // true — the +1 vanishes
```

This is not rounding error in the fuzzy sense you've been guarding against for the last four rungs — it's a hard representability cliff. Below it, integer `==` is exact and trustworthy. Above it, integers silently collide, and no tolerance comparison fixes that, because the two "different" values you wanted to compare were never distinguishable floats to begin with — the information was lost at the moment of assignment or arithmetic, not at comparison time.

This cliff bites hardest at system boundaries:

- **JSON has one number type**, and in JavaScript that number type is float64. A 64-bit database ID or Snowflake-style distributed ID that exceeds 2^53 will silently corrupt when serialized to JSON and parsed by a JS client — not an error, just a different number, often several IDs away from the intended one.
- **Database primary keys** using `BIGINT` (64-bit) routinely exceed 2^53 in high-volume systems. If an API returns those as JSON numbers instead of strings, any JS-based client is exposed to the cliff. This is why large-ID APIs (Twitter/X's `id_str`, many others) return a string duplicate of the numeric ID.
- The fix is not a bigger float or a cleverer comparison — it's changing representation at the boundary: serialize large integer IDs as strings, or use `BigInt` (which is exact and arbitrary-precision, but is its own type — no silent coercion with `Number`, and JSON doesn't support it natively either, so it typically needs to be a string on the wire regardless).

### Bin 3: money — the wrong domain for tolerance entirely

Money looks like it belongs in "bin 2, pick a good tolerance" and that instinct is the trap. Currency arithmetic has a property no float tolerance can satisfy: **it must be exact**, not approximately right. $19.99 + $0.01 must equal $20.00 on the nose, every time, because a rounding-error discrepancy of a fraction of a cent, multiplied across millions of transactions, is either an accounting failure or (worse) a place where value silently leaks or accrues to whoever wrote the rounding logic.

The reason floats are the wrong tool starts back at Rung 1: **most decimal fractions, including nearly every price you'll ever store, don't terminate in binary.** $0.10 has the same fate as the 0.1 from Rung 4 — a repeating binary fraction, truncated, carrying error from the moment it's typed as a literal. That error isn't a rare edge case for money; it's the *default* state of nearly every dollar-and-cents value the instant it becomes a float.

There are three standard fixes, and they trade off differently:

| Approach | How it works | Exact? | Cost |
|---|---|---|---|
| **Cents as integers** | Store `1999` instead of `19.99`; do arithmetic in integer cents; format with a decimal point only for display | Yes, within safe-integer range | Cheap, fast, but every value needs a documented "this is cents" convention; multiplying two money values (tax × price) needs explicit rescaling |
| **BigInt (or fixed-point integer) cents** | Same idea as above, but using an arbitrary-precision integer type so the 2^53 fence never matters | Yes, unconditionally | No native JSON support, some arithmetic ergonomics friction, marginally slower |
| **Arbitrary-precision decimal library** (e.g. decimal.js, big.js, Python's `Decimal`) | Represents numbers as base-10 digit strings with an explicit scale, so decimal fractions that don't terminate in binary are stored exactly in base 10 | Yes | Extra dependency, slower than native numbers, needs disciplined use at every touchpoint (a single accidental `Number()` coercion reintroduces float error) |
| **SQL `DECIMAL`/`NUMERIC`** | Database-native fixed-point decimal storage — the DB does exact decimal arithmetic internally | Yes, at the storage/query layer | Doesn't protect you once the value crosses into application code as a float — the ORM or driver must map it to a decimal type, not `Number`/`float`, on the way out |

The common thread: **all four fixes are about changing what the number is made of, not about how carefully you compare it.** None of them involve an epsilon. That's the tell that you're in the right bin — if your money-handling code has a tolerance constant anywhere in it, something upstream chose the wrong representation.

### Keeping exactness at system boundaries

Both the 2^53 cliff and the money problem share a root cause: **a value that needs to be exact crosses a boundary — a JSON payload, a database column, an API response — that silently coerces it into float64.** The fix pattern is the same in both cases:

1. Identify which values in your schema are "must stay exact" (large IDs, money, anything measured in fixed units where fractional error is unacceptable).
2. At every serialization boundary, represent those values as something float64 can't corrupt — a string, a `DECIMAL` column, a `BigInt`, an integer count of the smallest unit.
3. Never let those values pass through an intermediate `Number()`/`parseFloat()` coercion, even temporarily "just for a calculation" — that's exactly the moment the exactness is lost, and it often doesn't show up until the value in question happens to exceed 2^53 or accumulate enough operations to matter, long after the code that introduced the bug has shipped.

> **Common misconception:** "I'll just use a bigger epsilon to be safe" is not a fix for money or for large-integer IDs — those aren't precision problems that a looser tolerance smooths over, they're representation problems where the exact value has already been destroyed before any comparison happens. A tolerance can't recover information that rounding already discarded.

## The workflow (copy this)

When you're about to write a float comparison, or design a schema field that might hold money or a large ID, run this checklist:

1. **Ask what produced the value.** Pure assignment/sentinel/round-trip → `===` is correct, stop here.
2. **Ask if it's money, or any domain requiring exact decimal arithmetic** (accounting, billing, anything with a legal/contractual "to the penny" requirement). If yes → don't use `Number`/`float` for storage or arithmetic at all; pick cents-as-integer, `BigInt`, or a decimal library, and stop worrying about comparison tolerances — exact types make `===` correct again.
3. **Ask if it's a large integer identifier** that might exceed 2^53 (database keys, distributed IDs, timestamps in nanoseconds). If yes → serialize as a string or `BigInt` at every boundary; don't compare with float tolerance, fix the representation.
4. **Otherwise, it's a genuinely computed floating-point quantity** (measurements, simulation results, ML outputs). Pick a relative+absolute tolerance sized to the number of operations that produced it (more operations → looser tolerance, per Rung 8), or use ULP-distance comparison if you need a bit-level accuracy guarantee for a numeric kernel.

## Produce the artifact

Build a small comparison-and-money utility module and prove each bin with a runnable case:

1. Write `isExactSafe(a, b)` as a thin wrapper around `===`, used only where a comment justifies why the values are exact (assignment, integer arithmetic under `Number.MAX_SAFE_INTEGER`, sentinel checks).
2. Write `nearlyEqual(a, b, relTol, absTol)` using the combined relative+absolute formula above. Test it against both failure modes of a naive fixed-epsilon comparison: one case at large magnitude (e.g. two float sums near 1e8 that should agree), one case at small magnitude (e.g. two values near 1e-9 that should *not* be treated as equal).
3. Write `ulpsBetween(a, b)` using the `DataView`/bit-reinterpretation approach above, and use it to verify that `0.1 + 0.2` and `0.3` are exactly 1 or 2 ULPs apart (not "close," but a specific, small, countable integer distance) — a concrete bridge back to Rung 4.
4. Write a `Money` helper (cents-as-integer is enough for the exercise) with `add`, `subtract`, and `toDisplayString`, and show that `Money.fromDollars(19.99).add(Money.fromDollars(0.01)).toDisplayString()` prints exactly `"$20.00"` — then show the same computation done naively in raw floats (`19.99 + 0.01`) printing something with visible trailing-digit garbage, to make the contrast concrete.
5. Add one test demonstrating the 2^53 cliff directly: assert `Number.MAX_SAFE_INTEGER + 2 === Number.MAX_SAFE_INTEGER + 1` is `false` (still inside safe range at the boundary) but `Number.MAX_SAFE_INTEGER + 2 === Number.MAX_SAFE_INTEGER + 3` shows collisions starting just past it — pick the exact boundary values by testing, don't guess.

## Pitfalls

- **Using a tolerance comparison on values that were never computed.** If `x` and `y` are both plain assignments, wrapping the comparison in `nearlyEqual` doesn't add safety — it adds a bug, because now two genuinely different exact values within the tolerance window compare as equal when they shouldn't.
- **One fixed epsilon for all magnitudes.** The single biggest source of comparison bugs in real codebases — shown above at both ends of the scale. If your tolerance constant doesn't scale with the operands, it's wrong somewhere.
- **Comparing NaN with any operator, including inside a tolerance function.** `Math.abs(NaN - x)` is `NaN`, and `NaN <= anything` is always `false` — a naive `nearlyEqual` silently returns `false` for NaN inputs instead of surfacing that something upstream produced a NaN at all (Rung 6). Check for NaN explicitly before or after, depending on whether you want it to propagate or be caught.
- **Reaching for BigInt or a decimal library "just to be safe" everywhere.** These have real costs — BigInt is slower for arithmetic-heavy code and doesn't mix with `Number` without explicit conversion; decimal libraries are slower still and add a dependency. Reserve them for the domains that actually need exactness (money, large IDs), not as a blanket replacement for `Number`.
- **Storing money as a float "temporarily, just to do a quick calculation."** The instant a dollar amount becomes a `Number`, it may already carry binary-fraction error (Rung 1) even before any arithmetic happens — there's no safe temporary float detour for money, not even for display formatting.
- **Trusting `DECIMAL`/`NUMERIC` all the way through the stack.** The database layer being exact doesn't help if the ORM, driver, or API layer converts the value to a native float on the way out. Exactness has to survive every hop, not just storage.
- **Forgetting that JSON has no BigInt or Decimal type.** Any exact-integer or exact-decimal value has to be a string (or a custom encoding both ends agree on) the moment it crosses a JSON boundary — there's no way to preserve `BigInt` or arbitrary-precision decimal through `JSON.stringify`/`JSON.parse` without an explicit convention.

## Terms used

- **ULP (unit in the last place):** the gap between a float and its next representable neighbor (Rung 5); used here both as an error bound to size tolerances against and as a direct comparison metric.
- **Relative tolerance / absolute tolerance:** a comparison threshold expressed as a fraction of the operands' magnitude (relative) versus a fixed floor near zero (absolute); combined, they cover both large- and small-magnitude comparisons.
- **`Number.MAX_SAFE_INTEGER`:** 2^53 − 1 in JavaScript; the largest integer guaranteed to be both exactly representable and distinguishable from its neighbor by 1.
- **Safe-integer range:** the interval [−2^53, 2^53] within which every integer has an exact float64 representation and integer `+`/`−` (staying in range) is exact.
- **BigInt:** a JavaScript primitive for arbitrary-precision integers, exact and unbounded, distinct from `Number` and requiring explicit conversion.
- **Fixed-point representation:** storing a value as an integer count of its smallest unit (cents, not dollars) so all arithmetic is exact integer arithmetic.
- **Arbitrary-precision decimal:** a numeric type (library or database column) that stores digits in base 10 with an explicit scale, avoiding the binary-fraction rounding that affects `Number`/`float` for values like 0.10.
- **System boundary:** any point where data changes representation — serialization (JSON), a database round-trip, a language/type conversion — and where exactness guarantees must be explicitly re-established rather than assumed to survive.

## Going deeper

- Goldberg's *What Every Computer Scientist Should Know About Floating-Point Arithmetic* discusses comparison and error bounds in the sections on rounding error and its propagation — read it alongside Rung 7 and Rung 8's material, since safe comparison tolerances are really a downstream consequence of how much error an operation sequence can introduce.
- `numpy.isclose` and `math.isclose` (Python) are worth reading the source/docs of directly — they implement essentially the combined relative+absolute formula shown here and document their default tolerance choices, which is a good sanity check against inventing your own constants from scratch.
- IEEE 754's total ordering predicate (added in the 2008 revision) formalizes a way to compare floats, including signed zeros and NaNs, as a strict total order — relevant if you're implementing sort/comparison for a numeric library rather than an application-level equality check.
- Language and database documentation for whichever exact-decimal type you pick (decimal.js, Python `Decimal`, SQL `DECIMAL`/`NUMERIC`, Java `BigDecimal`) — the concept transfers across languages, but rounding-mode defaults and precision limits differ, and money code should never rely on assumed defaults.

## Check yourself

<details>
<summary>1. You have two variables, both assigned directly from integer literals with no arithmetic in between (`const a = 42; const b = 42;`). Is `a === b` safe? Why?</summary>

Yes. Neither value passed through an operation that could round — they're the same exact float64 representation of the integer 42, so `===` compares identical bit patterns, not "close" values. Wrapping this in a tolerance function would be a step backward, not a safety improvement.
</details>

<details>
<summary>2. Why does a single fixed absolute epsilon (like `1e-5`) fail at both large and small magnitudes? What does each failure look like?</summary>

Float spacing (ULP size) grows with magnitude — it doubles at every binade (Rung 5). At large magnitudes, a fixed epsilon that was reasonable near 1.0 becomes smaller than the actual gap between adjacent representable floats, causing legitimately-equal computed results to compare as unequal. At small magnitudes, the same fixed epsilon becomes enormous relative to the values involved, causing genuinely different values (e.g. one double the other) to compare as equal. The fix is a tolerance that scales with the operands' magnitude (relative) plus a floor for near-zero values (absolute).
</details>

<details>
<summary>3. Why can't you fix money-handling bugs by choosing a smaller, tighter epsilon?</summary>

Because the error isn't a comparison problem — it's a representation problem. Most decimal cents values (like $0.10) don't terminate in binary, so the error is already baked into the value the moment it becomes a `Number`, before any comparison or even any arithmetic happens. No epsilon can recover a digit that rounding already discarded at the point of conversion. The fix is to stop representing money as `Number`/`float` at all — integer cents, `BigInt`, or an arbitrary-precision decimal type — which makes exact `===` comparison correct again.
</details>

<details>
<summary>4. What exactly happens at `Number.MAX_SAFE_INTEGER + 2`, and why is this different from ordinary floating-point rounding error?</summary>

At 2^53 the ULP becomes exactly 2, so consecutive integers past that point are no longer individually representable — `Number.MAX_SAFE_INTEGER + 2` and `Number.MAX_SAFE_INTEGER + 3` round to the same float and become indistinguishable (`===` returns `true` for values that were mathematically different before the float conversion happened). This differs from the "0.1 + 0.2" style rounding error in that it isn't about accumulated arithmetic error — it's a hard representability cliff: past 2^53, entire integers are simply skipped by the encoding, with no amount of careful arithmetic avoiding it.
</details>

<details>
<summary>5. A large-ID API returns database primary keys as JSON numbers. What's the failure mode, and what's the standard fix?</summary>

JSON has a single number type, and JavaScript parses all JSON numbers as float64. If a 64-bit database ID exceeds 2^53, it silently loses precision on parse — no error is thrown, the client just ends up with a different (and often colliding) ID than the one the server sent. The standard fix is to serialize large IDs as strings (or a client-side `BigInt` decode) rather than JSON numbers, so the exact value survives the JSON boundary untouched.
</details>

## TL;DR

`===` is safe on floats that never passed through arithmetic — assignments, sentinels, round-tripped values, integer math under 2^53 — and reaching for a tolerance there is a bug, not caution. For values that *were* computed, a fixed absolute epsilon fails at both magnitude extremes because float spacing scales with magnitude; use a combined relative+absolute tolerance, or ULP-distance comparison for bit-level guarantees. Float64 represents every integer exactly up to 2^53 (`Number.MAX_SAFE_INTEGER` = 2^53 − 1); past that fence, integers silently collide, which breaks large database IDs serialized through JSON unless you carry them as strings or `BigInt`. Money is not a tolerance problem at all — decimal fractions like $0.10 don't terminate in binary, so the error exists before any comparison happens; fix it by storing cents as integers, using `BigInt`, or using an arbitrary-precision decimal type, at every system boundary the value crosses, not by loosening an epsilon.
