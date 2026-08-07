# L01 — Why Your Example Tests Keep Missing Bugs

## Intuition

An example-based test suite is a courtroom exhibit list: "here are twelve cases we checked, and the function behaved." A property-based test is a subpoena for every case: "for *any* input satisfying this shape, the following must hold." The first proves the function is right on the cases you thought to write. The second proves — or tries hard to disprove — that it's right on cases you didn't think of, including the ones that are objectively weird but perfectly legal: `NaN`, `-0`, empty strings, deeply nested objects, Unicode combining characters, integer overflow boundaries.

The uncomfortable truth: a green test suite with 100% branch coverage tells you every *line* ran, not that every *input class* was exercised. Coverage measures the code you touched, not the space of values you touched it with. Property-based testing (PBT) flips the question from "did I remember the right examples?" to "what must always be true, regardless of the example?" — and then lets a machine hunt for the counterexample you didn't remember.

This lesson is the on-ramp: one small function, a full example-based suite that passes, and one property that finds the bug in about 100 milliseconds.

## What's actually happening

**Example-based testing** asserts a finite list of `(input, expected_output)` pairs. Each test is an existential claim: "there exists at least one case where this holds." Stack enough of these up and you get confidence, but confidence is not proof — it's sampling, and human sampling is biased toward cases we find *interesting*, which correlates poorly with cases that are *adversarial*.

**Property-based testing** asserts a universally-quantified claim over a *class* of inputs: "for all arrays `arr`, `dedupe(arr)` contains no duplicate values." The test framework (fast-check for JS/TS, Hypothesis for Python, QuickCheck for Haskell — the whole family descends from QuickCheck, 2000) doesn't know or care about the twelve examples you thought of. It generates hundreds of *different* inputs per run, drawn from a **generator** (also called an **arbitrary**) that you compose to describe the shape of valid input — "an array of integers," "a JSON-serializable value," "a valid but possibly-degenerate email string" — and it checks the property against every one of them.

The bug this lesson catches is a real, specific class of defect: **information-losing key collisions**. Here's the buggy function:

```js
// dedupe.js
function dedupe(arr) {
  const seen = new Set();
  const out = [];
  for (const item of arr) {
    const key = JSON.stringify(item);   // <-- the bug lives here
    if (!seen.has(key)) {
      seen.add(key);
      out.push(item);
    }
  }
  return out;
}

module.exports = { dedupe };
```

The implementer's mental model was "turn each item into a string, use the string as a dedupe key." Reasonable-sounding, and it's *correct* for the overwhelming majority of inputs. The defect is that `JSON.stringify` is not injective — distinct JavaScript values can serialize to the identical string:

```js
JSON.stringify(null)      // "null"
JSON.stringify(NaN)       // "null"   <- collides with null
JSON.stringify(Infinity)  // "null"   <- also collides
JSON.stringify(-Infinity) // "null"   <- also collides
```

`null`, `NaN`, `Infinity`, and `-Infinity` are four semantically distinct values that all hash to the string `"null"`. Feed `dedupe([null, NaN])` to this function and you get `[null]` back — the `NaN` silently vanishes. That's not a crash, not a thrown exception, not a lint warning. It's a function that quietly drops data, which is the worst kind of bug: it looks like it worked.

An example-based suite almost never stumbles onto this by accident, because nobody writes a test case that says "let's combine `null` and `NaN` in the same array" — those two values live in different mental buckets ("absence of value" vs. "invalid number"), so a human test author reaches for each individually, never together. A generator that draws uniformly from a pool including both doesn't have that bias. It will put them in the same array eventually, and when it does, the property fails.

This is also why "100% coverage" and "well tested" are not synonyms. Every line of `dedupe` above executes under the 8-test example suite — the `for` loop runs, the `if` branches both fire, the `push` and `add` calls both happen. Coverage tooling would report this file at 100%. Coverage measures *which lines ran*, not *which combinations of values ran through them*. A single `if` statement with two boolean inputs has four value-combinations; a loop over an array of items drawn from even a modest domain has combinatorially many. Example tests sample that space by hand, at human scale (a dozen cases, tops). Generators sample it programmatically, at machine scale (hundreds of cases per run, different every time unless a seed is pinned) — and machine scale is what it takes to stumble into the `null`/`NaN` pairing.

Not every function needs this treatment. A rough decision table for when the extra property test earns its keep:

| Signal | Lean example-only | Lean property-based |
|---|---|---|
| Function has a clear mathematical/structural invariant (conservation, round-trip, ordering, idempotence) | No | Yes — this is the whole point |
| Input domain is small and enumerable (e.g., a 3-value enum) | Yes | Overkill |
| Input domain includes "weird but legal" values (NaN, empty string, Unicode, boundary ints, deeply nested structures) | No | Yes |
| Function is glue code with no interesting logic (pass-through, simple mapping) | Yes | Skip |
| Bug history shows repeated "we didn't think of that input" incidents | No | Yes |
| Function is pure (same input → same output, no side effects) | Either | Yes — pure functions are the cheapest possible target |
| Function has complex hidden state or ordering dependencies across calls | N/A | Needs model-based testing instead (L05), not a plain property |

## The workflow

This is the repeatable loop you'll use for every property test you ever write, not just this one:

1. **Write the function and its example tests normally.** Property tests don't replace example tests — TDD, edge-case examples, and regression tests for past bugs all still matter (see `../tdd/_index.md`). You still want `dedupe([]) === []` documented as an example a reader can scan in two seconds.
2. **Ask: what must be true for *every* valid input, not just the ones I wrote down?** This is the hardest step and the one people skip. For `dedupe`, candidates: "no duplicate values in the output," "every distinct input value appears exactly once," "output is a subsequence of input preserving first-occurrence order," "output length ≤ input length." These are the function's **invariants**.
3. **Pick or compose a generator that matches the domain — deliberately including the values a human wouldn't think to write by hand.** Not just "arrays of ints" but arrays mixing ints, strings, `null`, `NaN`, and other values from the same domain the function claims to support. (Generator design is the whole of L02; here we use the minimum needed.)
4. **Write the property as an assertion function**, not a value comparison. `expect(f(x)).toEqual(y)` becomes `expect(propertyHoldsFor(f(x))).toBe(true)`.
5. **Run it.** If it fails, the framework doesn't hand you the raw random case — it **shrinks** it first, repeatedly simplifying the failing input while it still fails, until it can't simplify further. You get a minimal counterexample, not a 40-element array with three red herrings in it. (Shrinking internals are L03; here you just consume the output.)
6. **Fix the root cause, not the presenting symptom.** Re-run the property — now as a permanent regression test, no seed needed, since it re-searches the space every run.
7. **Keep both suites.** The example tests are executable documentation ("here's what normal usage looks like"); the property test is the adversary that keeps the documentation honest.

## Produce the artifact

### Before: the example-based suite (all green, bug still present)

```js
// dedupe.test.js
const { dedupe } = require('./dedupe');

describe('dedupe', () => {
  it('removes exact duplicate numbers', () => {
    expect(dedupe([1, 2, 2, 3, 1])).toEqual([1, 2, 3]);
  });

  it('removes exact duplicate strings', () => {
    expect(dedupe(['a', 'b', 'a'])).toEqual(['a', 'b']);
  });

  it('preserves order of first occurrence', () => {
    expect(dedupe([3, 1, 2, 1, 3])).toEqual([3, 1, 2]);
  });

  it('handles an empty array', () => {
    expect(dedupe([])).toEqual([]);
  });

  it('handles an array with no duplicates', () => {
    expect(dedupe([1, 2, 3])).toEqual([1, 2, 3]);
  });

  it('handles a single-element array', () => {
    expect(dedupe([42])).toEqual([42]);
  });

  it('dedupes repeated null values', () => {
    expect(dedupe([null, null, 1])).toEqual([null, 1]);
  });

  it('does not merge different types with the same printed form', () => {
    expect(dedupe([1, '1', 1])).toEqual([1, '1']);
  });
});
```

Run it: **8 passed, 8 total.** Every case an experienced test author would reach for is covered — order preservation, empty input, single element, cross-type confusion (`1` vs `'1'`), even repeated `null`. This is a genuinely solid example suite. It still ships the bug, because no example combines `null` with `NaN` — that combination isn't in anyone's "cases to check" mental list.

### After: one property test that finds it

```js
// dedupe.property.test.js
const fc = require('fast-check');
const { dedupe } = require('./dedupe');

// SameValueZero-style key: the equality dedupe *should* be using.
// NaN must be its own bucket, distinct from null/Infinity/-Infinity.
function keyOf(x) {
  return Number.isNaN(x) ? '__NaN__' : x;
}

const valueArb = fc.oneof(
  fc.integer({ min: -3, max: 3 }),
  fc.constantFrom(null, NaN, Infinity, -Infinity, 'null', '1')
);

test('dedupe keeps exactly one copy of every distinct input value', () => {
  fc.assert(
    fc.property(fc.array(valueArb), (arr) => {
      const result = dedupe(arr);

      // Property 1: no duplicate keys survive into the output.
      const resultKeys = result.map(keyOf);
      expect(new Set(resultKeys).size).toBe(resultKeys.length);

      // Property 2: the set of distinct keys in the output equals the
      // set of distinct keys in the input — nothing merged, nothing lost.
      expect(new Set(resultKeys)).toEqual(new Set(arr.map(keyOf)));
    })
  );
});
```

Run it, and fast-check reports a failure within the first handful of generated cases, then shrinks:

```
Property failed after 3 tests
{ seed: 1847162399, path: "2:3:1", endOnFailure: true }
Counterexample: [[null, NaN]]
Shrunk 5 time(s)
Got error: expect(received).toEqual(expected)

  - Expected  - 1
  + Received  + 1

  - Set {null, "__NaN__"}
  + Set {null}
```

fast-check started with something like `[null, 2, NaN, -3, Infinity, null]` and shrank it — dropping elements and simplifying values while the failure persisted — down to the two-element `[null, NaN]`, which is the smallest input that exposes the collision. That minimal case is the whole bug report: a human reading it immediately sees "oh, `JSON.stringify` collapses these."

**The property used, in prose:** *for any array of dedupe-domain values, the set of distinct values present in the output (under the equality the function is supposed to implement) must equal the set of distinct values present in the input — no two inputs that are actually different are allowed to collide into one output entry, and no input value is allowed to disappear.* This is a **round-trip / conservation invariant**: dedupe is allowed to remove exact duplicates and nothing else. Anything else it removes is a bug by definition, independent of which specific values triggered it.

### The fix

```js
function dedupe(arr) {
  const seen = [];
  const out = [];
  for (const item of arr) {
    const isDup = seen.some((s) => Object.is(s, item) || (Number.isNaN(s) && Number.isNaN(item)));
    if (!isDup) {
      seen.push(item);
      out.push(item);
    }
  }
  return out;
}
```

(Trading `Set`'s O(1) lookup for a linear scan with `Object.is` semantics is one valid fix for small arrays; a production fix would likely use a `Map` keyed by a collision-free tag — e.g., `typeof item + '|' + (Number.isNaN(item) ? 'NaN' : String(item))` — to keep O(n) performance. The point of this lesson is finding the defect, not the optimal patch; the artifact of *choosing* an equality semantics deliberately, instead of accidentally inheriting `JSON.stringify`'s, is the real deliverable.) Re-run both suites: all 8 example tests still pass, and the property test now passes across its full run budget (100 cases by default in fast-check).

This exact bug class — "two semantically distinct values collapse to the same cache/lookup key" — is not a `dedupe`-specific curiosity. It's one of the most common production defects in real systems, and it always slips past example tests for the same structural reason: the collision only shows up when two *specific, individually-unremarkable* values meet in the same collection. The same failure shape shows up as: React list keys built from `String(item.id)` colliding when one ID is the number `1` and a sibling record's ID is the string `"1"`; cache keys built by string-concatenating parameters (`userId + role`) colliding when `("1", "admin")` and `("1a", "dmin")` both stringify to `"1admin"`; database composite-key logic that treats `NULL` and empty string as interchangeable in one code path but not another; floating-point map keys where `0.1 + 0.2` and `0.3` are "the same number" to a human but not to `===`. A property test that asserts "the key function is injective over this domain" (or, as here, "conservation of distinct values") catches the entire class in one shot, instead of waiting for whichever specific pair of values a user happens to submit in production.

## Pitfalls

- **Tautological properties.** Writing `expect(dedupe(arr)).toEqual(referenceDedupeImpl(arr))` where `referenceDedupeImpl` is just a second copy of the same buggy logic proves nothing — you've tested that your code agrees with itself. A real property encodes an *independent* truth about the domain (conservation, ordering, idempotence), not a re-implementation of the function under test. Oracle/differential properties (comparing against a *trusted*, independently-written reference — L04) are the legitimate version of this pattern.
- **Generator too narrow — the "coverage illusion."** `fc.array(fc.integer())` alone would never have found this bug; `NaN` and `null` had to be explicitly in the domain. Property tests are only as adversarial as the generator's value pool. Always ask "what value classes exist in this domain that I'm *not* generating?" (empty string, negative zero, max-safe-integer, Unicode, `undefined` vs missing key, circular references).
- **Vacuous / trivially-true properties.** A property like "dedupe's output length is ≥ 0" will pass forever and catch nothing — it's true of every possible implementation, including a completely broken one. A useful property must be *falsifiable* by a plausible bug. Before trusting a new property, mentally break the implementation and confirm the property would actually catch it.
- **Non-reproducible failures.** fast-check and Hypothesis both print the `seed` on failure specifically so you can pin it (`fc.assert(prop, { seed: 1847162399 })`) and get the exact same failing case while debugging — don't skip logging or discard the seed when a CI run fails; without it you're debugging a ghost.
- **Property too strong (false positives).** If you'd asserted "output order matches `Array.prototype.sort` order," that's not actually a contract `dedupe` makes — you'd get failures on inputs the function handles correctly, and the fix would be to weaken the property, not the code. Match the property to the actual contract, not to incidental behavior of one implementation.
- **Treating example tests as obsolete.** They're not. Example tests are the readable spec for "what does normal usage look like" — a new teammate reads `dedupe([1,2,2,3,1]) === [1,2,3]` in one second; nobody builds intuition for a function by reading its property. Keep both; they answer different questions (see `../writing-good-tests/_index.md`).
- **Fixing to the counterexample instead of the invariant.** Patching the code to special-case exactly `[null, NaN]` (e.g., "if array contains both null and NaN, keep both") fixes the symptom fast-check happened to find, not the underlying `JSON.stringify`-collision class, which still bites on `Infinity`/`-Infinity`. The shrunk counterexample is a *pointer* to the root cause, not the root cause itself.
- **Treating a property-test failure as a framework flake.** The first instinct on seeing an unfamiliar red test with a `seed:` field in the output is often "must be a fast-check bug" or "just re-run it." It isn't a flake — it's a real input your code handles wrong, found on this run instead of last run purely because the generator hadn't sampled it yet. Re-running without pinning the seed can make the failure "disappear" (different random draw, no collision this time), which trains a team to distrust and eventually delete their property tests. Always reproduce with the printed seed before deciding whether it's real.

## Terms used

- **Example-based test** — an assertion tied to one specific, hand-chosen input and its expected output.
- **Property-based test (PBT)** — an assertion that a claim holds for a whole *class* of inputs, checked by generating many concrete instances automatically.
- **Property / invariant** — a condition that must hold for every valid input, independent of which specific input it is (e.g., "no duplicates in the output," "sorting is idempotent," "encode then decode returns the original").
- **Generator / arbitrary** — a composable recipe describing how to produce random-but-structured values of a given shape (`fc.integer()`, `fc.array(fc.string())`, `fc.oneof(...)`). Full treatment in L02.
- **Shrinking** — after a property fails, the framework's automatic search for a smaller, simpler input that still fails, so the reported counterexample is minimal and readable. Full treatment in L03.
- **Oracle / differential property** — a property that checks the function under test against an independent trusted reference rather than re-deriving the same logic. Covered in L04.
- **SameValueZero** — the equality algorithm JavaScript's `Set`, `Map`, and `Array.prototype.includes` use internally (like `===` but treats `NaN` as equal to itself and distinguishes `+0`/`-0` from `===`'s perspective only in edge cases); the semantics this lesson's fixed `dedupe` approximates deliberately, instead of inheriting `JSON.stringify`'s collisions by accident.
- **fast-check / Hypothesis / QuickCheck** — the PBT library used in this lesson (JS/TS), its Python counterpart, and the original Haskell library (1999-2000) that started the paradigm; nearly every modern PBT tool is a descendant of QuickCheck's design.

## Going deeper

- Next: **L02 — Building Generators for Your Domain** (`./L02-building-domain-generators.md`) — how to compose `valueArb`-style generators deliberately instead of grabbing the first `fc.integer()` that compiles, including realistic/structured domain data.
- Then: **L03 — Reading the Shrink** (`./L03-reading-the-shrink.md`) — what actually happens between "3 tests, then failure" and the minimal `[null, NaN]` printed above.
- Pattern catalogue once you're past the basics: **L04 — The Property Patterns Playbook** (`./L04-property-patterns-playbook.md`) — round-trip, oracle/differential, metamorphic, idempotence/commutativity, generalized from this lesson's single conservation property.
- Stateful systems (not pure functions): **L05 — Testing Stateful Systems with Model-Based Properties** (`./L05-stateful-model-based-testing.md`).
- Beyond hand-written properties, toward code-path-guided input mutation: **L06 — From Random Inputs to Coverage-Guided Fuzzing** (`./L06-coverage-guided-fuzzing.md`).
- Making a found failure permanent: **L07 — Triaging Failures Into a Permanent Regression Suite** (`./L07-triage-to-regression-suite.md`).
- Running any of this without wrecking CI runtime or flaking the build: **L08 — Running Generative Tests in CI Without Losing Your Mind** (`./L08-generative-tests-in-ci.md`).
- Where this pays off most beyond toy functions: **L09 — Finding the High-Value Boundary** (`./L09-high-value-fuzzing-targets.md`) and, at the org level, **L10 — The Architect: Building a Continuous Fuzzing Program** (`./L10-continuous-fuzzing-program.md`).
- Related corpus guides: `../testing-strategy/_index.md` (where PBT fits among your other test types), `../tdd/_index.md` (the red-green-refactor loop this workflow extends), `../writing-good-tests/_index.md` (what makes an assertion worth keeping), `../javascript/_index.md` and `../typescript/_index.md` (language-specific gotchas like the `JSON.stringify` collisions above).
