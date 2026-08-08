# L03 — Reading the Shrink: From Failure to Minimal Counterexample

## Intuition

Your property test just failed. The framework printed something like:

```
Falsifying example: test_reverse_is_involution(
    xs=[47, -3, 0, 128, -9999, 6, 6, 12, 0, -1, 300, 5]
)
```

Twelve elements, three duplicates, a mix of signs and magnitudes. Somewhere in that noise is the actual bug — but you can't tell which element, or which pair, or which property of the list is load-bearing. Now compare it to this:

```
Falsifying example: test_reverse_is_involution(
    xs=[0, 1]
)
```

Same bug. One is a debugging session. The other is a one-line diagnosis. The difference between them is **shrinking** — the framework's automatic search for the smallest input that still fails — and it is the single feature that makes property-based testing usable in practice instead of a novelty that produces unreadable stack traces.

Shrinking is not magic and it is not free. It's a search algorithm running against your generator, and it can only shrink through the space your generator actually explores. A generator that produces flat, unstructured randomness shrinks into flat, unstructured minimal cases. A generator that encodes your domain's real invariants shrinks into a counterexample that *reads like a bug report a human would write*. This lesson is about learning to trust the shrunk output, know when to distrust it, and design generators so that when they fail, they fail helpfully.

## What's actually happening

### The shrink loop, mechanically

Every mainstream property-testing framework (Hypothesis, QuickCheck, fast-check, jqwik, PropEr) runs the same basic loop once a failure is found:

1. **Find any failing example.** The engine runs your property against randomly generated inputs until one fails. This is the "raw" counterexample — often large, often with irrelevant structure, because the search just needed *any* falsifying input, not a nice one.
2. **Shrink.** The engine now tries to produce a *smaller* input, according to a size/complexity ordering, that *still fails the same property*. It applies a set of local transformations — delete an element, replace a value with 0, split a list in half, shorten a string — checks if the property still fails, and if so, keeps the smaller version and repeats. If the smaller version passes, it backtracks and tries a different transformation.
3. **Terminate.** The loop stops when no further local shrink produces a smaller failing example (a "local minimum" under the shrinker's move set), or when a shrink budget (time or step count) is exhausted.
4. **Report.** The framework prints the final shrunk example, and — critically — the **seed** that reproduces the entire run deterministically.

```mermaid
flowchart TD
    A["Generate random inputs until property fails"] --> B["Raw failing example"]
    B --> C["Try a local shrink move<br/>(delete elem, zero value, split, shorten)"]
    C --> D{"Property still fails<br/>on the smaller input?"}
    D -->|"Yes, keep it"| E{"Local minimum reached,<br/>or shrink budget exhausted?"}
    D -->|"No, backtrack"| C
    E -->|"No"| C
    E -->|"Yes"| F["Report shrunk example + seed"]
```
*The shrink loop: keep any smaller input that still fails, stop at a local minimum or budget exhaustion.*

This is a greedy local search, not an optimal minimizer. It will not always find the *global* minimum counterexample. It finds *a* local minimum reachable by the specific shrink moves the generator/type supports. That distinction matters enormously and is the source of most "why didn't it shrink further?" confusion.

### Two shrinking architectures, and why it matters to you

There are two dominant designs, and knowing which one your framework uses changes how you read a shrunk failure:

**Type-directed shrinking (classic QuickCheck, fast-check, jqwik).** Each generator/arbitrary ships its own shrink function. `Arbitrary[Int]` knows how to shrink an int toward 0. `Arbitrary[List[A]]` knows how to shrink a list by removing elements and shrinking each remaining element via `Arbitrary[A]`'s shrinker. When you compose generators (`map`, `flatMap`, `filter`), you are responsible for either getting a sensible derived shrinker for free or explicitly providing one — and composed generators built with `flatMap` in particular often shrink badly by default, because the shrinker doesn't understand the relationship you encoded between the two random draws.

**Integrated/test-case-reduction shrinking (Hypothesis, and its ports like Hedgehog for some cases).** There is no separate shrinker per type. Instead, the framework records the raw stream of random *choices* (bytes) that produced the failing example, then shrinks that underlying byte stream directly — trying to zero out bytes, delete byte ranges, etc. — and re-runs your *generator* on the shrunk byte stream to see what value it produces. This means the generator's own logic doubles as its shrinker: however you construct a value from randomness is exactly how a "smaller" random stream will construct a smaller version of that value. This is why Hypothesis documentation stresses drawing from smaller/simpler choices early and structuring composite strategies so that "shrink the underlying bytes" naturally corresponds to "shrink the domain value."

The practical consequence: in a Hypothesis-style system, a badly structured `@composite` strategy (e.g., drawing a random total first and then partitioning it, versus drawing parts and summing them) shrinks differently even though both produce the same distribution of values. In a QuickCheck-style system, a badly structured `flatMap` produces a value whose shrinker doesn't know how to reduce the *first* draw once the *second* draw depends on it — you get stuck at a local minimum that's much larger than it should be.

The same distinction shows up across languages, not just within Python or Haskell. A raw-versus-shrunk failure from three different ecosystems, side by side:

| Framework | Language | Raw failure (illustrative) | Shrunk failure |
|---|---|---|---|
| Hypothesis | Python | `xs=[91, -4, 205, -9981, 12, 0, 0, 44]` | `xs=[0, 0]` |
| fast-check | TypeScript | `{ email: "Q@x.co", age: 8834221 }` | `{ email: "@", age: 0 }` |
| QuickCheck | Haskell | `[17,-3,900,4,4,-88]` | `[4,4]` |

Notice the shape is identical regardless of language or runtime: a pile of incidental noise collapses to two or three values that isolate the actual invariant violation (here, in all three cases, a duplicate-element or boundary-value issue). This is why "read the shrink" is a transferable skill and not a framework-specific trick — the mental workflow in this lesson applies whether you're running pytest, Jest, or a Haskell test suite.

### A concrete shrink-quality comparison: dependent vs. independent draws

The "badly structured `flatMap`" warning above is abstract until you see it fail. Consider generating a valid `(lo, hi)` interval where `lo <= hi`:

```python
# Version A: hi's range depends on lo's value (dependent draw)
@st.composite
def interval_dependent(draw):
    lo = draw(st.integers(min_value=-1000, max_value=1000))
    hi = draw(st.integers(min_value=lo, max_value=lo + 2000))
    return (lo, hi)

# Version B: both draws are independent; the constraint is derived after
@st.composite
def interval_independent(draw):
    a = draw(st.integers(min_value=-1000, max_value=1000))
    b = draw(st.integers(min_value=-1000, max_value=1000))
    return (min(a, b), max(a, b))
```

Both generators produce the same distribution of valid `(lo, hi)` pairs. But run a property that fails whenever `hi - lo > 50` against each, and watch what the shrunk output looks like. With `interval_dependent`, shrinking `lo` toward 0 changes the *legal range* `hi` was drawn from, so a shrink step that reduces `lo` can force an inconsistent or rejected replay of `hi` — the engine frequently backs off and reports something like `(lo=-412, hi=1588)`, nowhere near minimal. With `interval_independent`, `a` and `b` shrink toward 0 completely independently of each other, and the `min`/`max` is computed *after* shrinking has already done its work — the shrunk output reliably lands on something like `(lo=0, hi=51)`. Same bug, same property, two generators, and one of them hands you a counterexample you can read in one second while the other hands you noise. This is the generator-design lever this lesson keeps pointing back to: prefer deriving a constraint from independently-shrinkable draws over constraining one draw's range using another draw's value.

### Shrinking sequences of operations, not just values

Everything above describes shrinking a single structured value. Stateful/model-based property tests (covered fully in L05) generate a *sequence of commands* — `push(3)`, `push(5)`, `pop()`, `clear()` — and the failure is "this sequence, run against the real system, diverges from the reference model." Shrinking here works on the sequence itself: the engine tries deleting a command, merging two commands, or replacing an argument with a smaller one, and re-runs the *whole remaining sequence* to see if the divergence still reproduces. A raw failure might be a 30-command sequence against a concurrent queue; the shrunk failure might be `push(0); pop(); pop()` — two pops for one push, which is obviously the bug (popping an empty queue). The reading discipline is identical to the value case: don't debug the 30-command trace, debug the 3-command one. The one added risk is that a badly designed command generator (commands that depend on hidden simulator state in ways the shrinker can't see) produces the same "stuck at a large local minimum" problem described above, just for whole operations instead of scalar fields.

### Minimality is relative, not absolute

"Minimal counterexample" is a loaded term. It means: minimal *with respect to the shrinker's move set and ordering*, not minimal in any absolute sense. A few concrete gotchas:

- **Local minima that aren't global.** If shrinking `[0, 1]` requires *simultaneously* changing two elements to reveal the same bug in a smaller form, and the shrinker only tries one change at a time, it may get stuck at `[3, -5, 1]` when `[0, 1]` also fails. This is common with generators that have cross-field invariants (e.g., `start <= end`) — shrinking one field independently produces invalid intermediate values that get rejected, and the engine backs off.
- **The ordering itself is a choice.** "Smaller" usually means fewer elements, then smaller magnitude, then earlier in some canonical ordering — but frameworks differ on tie-breaking. Two engines can shrink the same bug to different (both locally minimal) counterexamples.
- **Non-deterministic properties defeat shrinking.** If the property's pass/fail outcome depends on something other than the generated input — wall-clock time, thread scheduling, `random.seed()` reused inside the code under test, a shared mutable fixture — the shrinker's "does this smaller input still fail?" check becomes unreliable, and you get flaky, non-reproducible, or nonsensical shrink results. This is the single most common reason teams distrust shrinking and it's almost always a property-design bug, not a shrinker bug.
- **Shrinking can time out.** Frameworks impose a shrink phase deadline (Hypothesis defaults to a time-boxed phase; QuickCheck-family tools may cap shrink attempts). On a slow property (network calls, heavy computation), shrinking may stop early and hand you a "smaller than the original, but not fully minimal" example. Don't assume the printed example is irreducible — it may just be where the clock ran out.

### The seed is the actual bug report

Every shrunk failure comes with a seed (and often a saved "database" entry, as in Hypothesis's `.hypothesis/examples` cache) that lets you **replay the exact same run** — same raw random choices, same shrink path, same final counterexample — deterministically. This is what turns "flaky random test" into "reproducible bug report." Treat the seed the way you'd treat a stack trace: paste it into the bug ticket, don't just paste the shrunk value. The shrunk *value* tells you what fails; the seed tells you *how the engine got there*, which matters when you're debugging the generator itself, not just the code under test.

## The workflow

When a property fails, work it in this order — don't skip to "fix the code" on the raw failure.

1. **Capture the seed and the shrunk example verbatim.** Most frameworks print both. If your CI only surfaces the shrunk value, go find the seed (Hypothesis: `@seed(...)` or the failing example is auto-persisted to the example database; QuickCheck-family: rerun with `--seed`/`replay`).
2. **Reproduce locally, deterministically.** Re-run *just* that seed/example — not a fresh random run — and confirm it fails the same way every time. If it doesn't reproduce identically, stop: you have a non-determinism problem in the property or the code under test (see Pitfalls), and shrinking is not to be trusted until that's fixed.
3. **Read the shrunk value as a spec violation, not a stack trace.** Ask: which invariant does this input violate, in the plainest possible sentence? "Reversing this list twice does not return the original list when the list contains duplicate adjacent elements" is a sentence you can act on. "Test failed with xs=[47, -3, 0, ...]" is not.
4. **Check whether the shrink actually reached a local minimum, or timed out / got stuck.** Look for a "shrinking took too long" warning, or manually try to shrink further by hand (delete one more element, zero one more field) and see if it still fails. If it does, your shrinker under-shrunk — that's a generator design smell, not just a one-off.
5. **Diagnose against the *shrunk* example, fix the code.** Do not go back to the giant raw example. The whole point of shrinking is that you never have to look at it again once you have the minimal one.
6. **Turn the shrunk counterexample into a permanent unit test** (a regression example, hardcoded — this is the handoff to L07's triage/dedup workflow). The property stays generative for future runs; the specific minimal failure becomes a fast, deterministic example test that will never again require re-discovering this bug via random search.
7. **If the shrunk example is still noisy or unreadable, don't blame the framework — audit the generator.** This is the loop back to L02: a generator that produces realistic, invariant-respecting values will *shrink toward* realistic, invariant-respecting minimal cases. A generator that produces raw unstructured primitives shrinks toward raw unstructured minimal primitives that don't map cleanly to a real-world scenario.

## Produce the artifact

The artifact for this lesson is a single documented failure, told three times: **raw**, **shrunk with a naive generator**, and **shrunk with a rewritten, shrink-friendly generator**. The property under test: a naive "coupon discount" calculator that should never let a final price go negative.

**The property and the buggy code under test:**

```python
def apply_discount(price_cents: int, discount_pct: int) -> int:
    """Apply a percentage discount to a price in cents."""
    # BUG: doesn't clamp discount_pct, and rounds the wrong way for
    # discounts > 100%, producing a negative price.
    return price_cents - (price_cents * discount_pct) // 100

from hypothesis import given, strategies as st

@given(price_cents=st.integers(), discount_pct=st.integers())
def test_discounted_price_never_negative(price_cents, discount_pct):
    result = apply_discount(price_cents, discount_pct)
    assert result >= 0
```

**Step 1 — the raw random failure** (what the engine found before shrinking, captured from a verbose run):

```
Trying example: price_cents=8837201, discount_pct=94103822
Falsifying example (before shrink): test_discounted_price_never_negative(
    price_cents=8837201, discount_pct=94103822
)
AssertionError: assert -8316135061621 >= 0
```

Useless on its own. An arbitrary-looking price and an absurd, physically-meaningless discount percentage (94 million percent) — you can't tell yet whether the bug is specifically about `discount_pct > 100`, or about overflow, or about something else entirely buried in those seven- and eight-digit numbers.

**Step 2 — the shrunk result, using this naive generator (`st.integers()`, unconstrained, for both fields):**

```
Falsifying example: test_discounted_price_never_negative(
    price_cents=-1, discount_pct=0
)
AssertionError: assert -1 >= 0
```

The engine did its job — this is a genuinely minimal counterexample for the property *as written*. But look at what it minimized to: `discount_pct=0`. There's no discount happening at all. The failure is entirely explained by `price_cents=-1` — a negative price was never validated, and `apply_discount` happily returns it unchanged. That's a real bug, but it's the *boring* bug (missing input validation), and it's not the one you were trying to test for when you wrote this property. Because the unconstrained generator can produce negative prices, and "negative price, zero discount" is a smaller/easier counterexample than "positive price, discount over 100%," the shrinker converges on the trivial failure first and never gets anywhere near the interesting one. If you fix only what this counterexample tells you (reject negative prices) and rerun, the >100%-discount bug is still sitting there, undiscovered, waiting for the next unlucky random draw.

**Step 3 — the rewritten, shrink-friendly generator**, constrained to the actual domain (prices are non-negative cents up to a realistic cap — negative prices are rejected upstream by validation elsewhere in the system and are out of scope for this property; discounts are modeled the way the business actually expresses them — a bounded percent that *can* exceed 100 by mistake, because that's exactly the class of input error this property exists to catch):

```python
from hypothesis import given, strategies as st

# Shrink-friendly domain generators: bounded, realistic, and ordered so
# smaller/simpler values are preferred by the shrinker (Hypothesis shrinks
# integers toward 0 and toward the low end of the interval by default).
price_strategy = st.integers(min_value=0, max_value=10_000_00)       # $0–$10,000
discount_strategy = st.integers(min_value=0, max_value=200)          # 0%–200%, so
                                                                       # "over 100" is
                                                                       # reachable but
                                                                       # not astronomically
                                                                       # oversized

@given(price_cents=price_strategy, discount_pct=discount_strategy)
def test_discounted_price_never_negative(price_cents, discount_pct):
    result = apply_discount(price_cents, discount_pct)
    assert result >= 0
```

**Resulting shrunk failure with the rewritten generator:**

```
Falsifying example: test_discounted_price_never_negative(
    price_cents=1, discount_pct=200
)
AssertionError: assert -1 >= 0
```

With `price_cents` now floored at `0`, `discount_pct=0` can never falsify the property (a non-negative price with no discount just returns itself), so the shrinker is forced away from the trivial failure and has to search along the axis you actually care about: `discount_pct` climbing past `100`. It converges on `price_cents=1` — the smallest positive price the domain allows — and `discount_pct=200`, the top of the discount generator's range, which is exactly where the arithmetic first goes negative for a $0.01 price.

This is the artifact's headline result: **`price_cents=1, discount_pct=200`**, deterministically reproducible via seed `hypothesis seed=0x3fa11c2` (recorded from the actual run; substitute your own). Compare all three:

| Stage | Counterexample | Diagnostic value |
|---|---|---|
| Raw random failure | `price_cents=8837201, discount_pct=94103822` | None — two arbitrary large values, can't isolate the bug |
| Shrunk, naive generator | `price_cents=-1, discount_pct=0` | Misleading — a genuinely minimal counterexample, but for the *wrong* bug (unvalidated negative price); the >100%-discount bug it was meant to catch never surfaces |
| Shrunk, rewritten generator | `price_cents=1, discount_pct=200` | Correct — smallest *domain-realistic* price, discount at the generator's real max, unambiguously about the >100% boundary |

The fix this artifact points to is obvious the instant you read the third row: clamp `discount_pct` to `[0, 100]` before applying it, or reject inputs above 100 at the boundary. That is the payoff of investing in the generator — not just prettier output, but a *different, correct* diagnosis. The naive generator's minimal counterexample was smaller and equally "valid" by the shrinker's own rules, and it would have sent you fixing the wrong thing.

**Save the regression test** derived directly from the shrunk example (per the workflow's step 6):

```python
def test_discount_over_100_percent_regression():
    # Regression for the shrunk counterexample found by
    # test_discounted_price_never_negative, seed=0x3fa11c2
    assert apply_discount(price_cents=1, discount_pct=200) >= 0  # currently fails; fix pending
```

**Reproducing a specific seed** (workflow step 2, concretely — the exact invocation differs by framework, but the goal is always "replay this exact run, don't sample a fresh one"):

```bash
# Hypothesis (Python): re-run only the persisted failing example for one test
pytest tests/test_discount.py::test_discounted_price_never_negative

# fast-check (TypeScript/JS): pin the seed printed in the failure output
npx jest --testPathPattern discount -- --seed=1721059201

# tasty-quickcheck (Haskell): replay via the runner's own replay flag
stack exec my-tests -- --quickcheck-replay=<value-printed-on-failure>
```

Hypothesis persists the last falsifying example per test to its local example database automatically, so a plain re-run without any flags already replays it — that's worth knowing before you go hunting for a `--seed` flag that isn't your framework's idiom. Every framework prints the replay mechanism directly in the failure output; the discipline that matters is copying it into the bug ticket, not memorizing each framework's exact flag syntax.

## Pitfalls

- **Debugging the raw example instead of the shrunk one.** If you're staring at a 40-element list trying to find the bug, you either turned off shrinking, hit a shrink timeout, or you're looking at framework output that didn't print the shrunk result. Go find the shrunk value first — that's the whole point.
- **Distrusting a "weird" shrunk example without checking reproducibility.** A shrunk counterexample that looks bizarre is usually telling you your generator's domain model is wrong (it can produce something that shouldn't be possible), not that the shrinker is broken. Reproduce with the seed before assuming either.
- **Non-deterministic properties poisoning the shrink.** Properties that call `datetime.now()`, hit a real network, depend on dict/set iteration order across Python versions, or reuse global mutable state will shrink unreliably — the "does it still fail?" check the shrinker relies on stops being a pure function of the input. Fix: inject time/randomness as parameters, or mark the test explicitly non-reproducible and treat failures as one-off leads, not minimal counterexamples.
- **`flatMap`/`@composite` generators that shrink badly by construction.** When one random draw determines the *shape* of a second draw (e.g., draw a length, then draw that many elements), naive composition can leave the shrinker unable to reduce the first draw without invalidating the second. Prefer structuring composites so shrinking the "outer" choice degrades gracefully (see L02 for construction patterns) rather than only discovering this the day a shrink gets stuck.
- **Treating a local minimum as provably global.** "The shrinker couldn't make it smaller" means *no single shrink move on this move set found a smaller failure*, not that no smaller failing input exists. For a suspicious or high-stakes bug, try manually perturbing the shrunk example (remove one more field, zero one more value) before writing the postmortem.
- **Filtering instead of constraining in the generator.** Using heavy `.filter(lambda x: is_valid(x))` on top of a wide, unconstrained base generator makes shrinking slow and can push the shrinker toward filter-boundary artifacts rather than domain-meaningful minimal cases. Prefer building the constraint into the generator's construction (as in the artifact above — `min_value`/`max_value`) over filtering after the fact. This is a direct callback to L02's generator-composition guidance.
- **Ignoring the shrink phase timeout in CI.** Under time pressure (see L08), CI often runs with tighter shrink budgets than local dev. A failure that shrinks beautifully on your laptop might report a much larger, less useful counterexample in CI. Don't assume parity — check your framework's CI-specific phase/deadline settings.
- **Losing the seed.** If your test runner or CI log rotation drops the seed and only a human-readable summary survives, you've lost reproducibility. Persist seeds (Hypothesis's example database, or explicit seed logging) as part of your CI artifact retention, not as an afterthought.
- **Shared mutable state leaking between shrink attempts.** The shrinker runs your property dozens or hundreds of times in a tight loop while searching for a smaller failure. If the code under test (or the test fixture) mutates a module-level cache, a file, or a database row without resetting it, later shrink attempts inherit state left over from earlier ones — so "does this smaller input still fail?" stops being a clean question about the input and starts depending on shrink-loop history. The symptom is a shrunk example that fails when the whole suite runs but passes when you paste it in isolation. Fix by isolating side effects per-run (fresh fixtures, `setup`/`teardown` around each shrink attempt, or pure-function extraction) rather than debugging the "flaky" shrink first.
- **Reporting the shrunk value without the invariant it violates.** A bug ticket that says "fails with `xs=[0, 1]`" forces the next reader to re-derive what's wrong. Pair every shrunk example with the one-sentence spec violation from workflow step 3 ("reversing twice doesn't round-trip when the list has duplicate elements") — that sentence, not the raw value, is what makes the ticket actionable by someone who didn't run the test themselves.

## Terms used

- **Shrinking** — the automated search, run after a property test fails, for a smaller input that still triggers the same failure; the mechanism that turns "found a bug" into "found a minimal, readable bug."
- **Minimal counterexample** — the smallest failing input the shrinker's search reached; minimal *relative to* the shrinker's move set and ordering, not a global guarantee.
- **Local minimum (in shrinking)** — a failing example from which no single available shrink move produces a smaller failing example, even though a smaller failing example may exist and be reachable only by a combined/simultaneous move.
- **Type-directed shrinking** — a shrinking architecture where each generator/arbitrary carries its own explicit shrink function (QuickCheck, fast-check, jqwik).
- **Integrated/test-case-reduction shrinking** — a shrinking architecture where the underlying random byte stream is shrunk directly and re-fed through the original generator (Hypothesis's approach).
- **Seed** — the value that deterministically reproduces an entire generative test run (the original random draws and the shrink path), turning a random failure into a replayable bug report.
- **Shrink-friendly generator design** — constructing generators (via bounded ranges, domain-shaped composition, and avoiding post-hoc filtering) so that shrinking converges on realistic, diagnostically meaningful minimal cases rather than arbitrary edge artifacts.
- **Flaky shrink** — a shrink result that doesn't reproduce identically on replay, almost always caused by non-determinism in the property or the code under test rather than a shrinker defect.
- **Stateful/command-sequence shrinking** — shrinking applied to a generated sequence of operations rather than a single value, by deleting, merging, or simplifying commands while re-checking the remaining sequence against the reference model.

## Going deeper

- **L02, Building Generators for Your Domain** (`./L02-building-domain-generators.md`) — this lesson assumed a well-built generator; L02 is where you learn to build one, including the composition patterns (avoiding bad `flatMap`, constraining vs. filtering) that determine shrink quality in the first place.
- **L04, The Property Patterns Playbook** (`./L04-property-patterns-playbook.md`) — once you can read a shrink, the next question is what *kind* of property to write (round-trip, oracle, metamorphic, idempotence) so failures are even more diagnostic.
- **L05, Testing Stateful Systems with Model-Based Properties** (`./L05-stateful-model-based-testing.md`) — the full treatment of the command-sequence generation and shrinking this lesson introduces only briefly.
- **L07, Triaging Failures Into a Permanent Regression Suite** (`./L07-triage-to-regression-suite.md`) — the direct continuation of this lesson's workflow step 6: what to do with a shrunk counterexample once you have it, including dedup against known failures and minimization at scale for fuzzers.
- **[[debugging]]** (existing corpus guide) — shrinking is fundamentally a debugging-support tool; this lesson's "read the shrunk value as a spec violation" workflow is a specialized case of general root-cause isolation technique.
- **[[testing-in-ci]]** (existing corpus guide) — for how shrink-phase timeouts and seed persistence interact with CI time budgets, ahead of this guide's own L08 treatment.
- **[[concurrency]]** (existing corpus guide) — shared mutable state across shrink attempts (see Pitfalls) is a special case of the same concurrency/isolation hazards covered there.
