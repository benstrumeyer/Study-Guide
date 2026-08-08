# Lesson 1 — The Red-Green-Refactor Loop

> **The loop is the practice**: three distinct mental modes in strict order — and the reason red must come before green is that a test you have never watched fail is a test you cannot trust.

**Tier:** Beginner  ·  **Lesson handle:** A worked, narrated red-green-refactor cycle on a trivial function (`add(a, b)`): the failing assertion, the observed red-for-the-right-reason, the minimum pass, a tidy, plus a spoken explanation of why failing first mattered.

---

## Intuition

Imagine you are an airport security screener, and you have been handed a brand-new metal detector fresh off the loading dock. Your job is to catch contraband. Before you wave a single passenger through, what is the first thing a careful operator does?

You sweep the detector over an empty patch of belt — nothing on it — and you confirm it stays silent. Then you hold a known piece of metal directly in front of the sensor and confirm it screams. Only after you have watched it scream at the known target do you trust its silence on the passenger's bag.

If you skip that second step — if you never confirm the detector can actually detect — you have no idea whether it is working or switched off at the factory. A silent reading means nothing. You are just performing theater.

Test-Driven Development is built on exactly this logic. Before you can trust a passing test, you need to have seen that same test fail. Not fail for a random reason — fail for the right reason, the specific one the test is designed to catch. The moment you write a test and immediately see green without ever seeing red, you are operating a metal detector you have never armed.

The red-green-refactor loop is the three-beat rhythm that enforces this:

1. **Red** — write a test that fails. Watch it fail. Read why it failed.
2. **Green** — write the minimum code that turns the bar green. Nothing more.
3. **Refactor** — improve the structure of what you just wrote, under the safety of the passing test.

That is the whole loop. Everything else in TDD is commentary on these three beats. This lesson is about internalizing them at a muscle-memory level before you worry about doing them gracefully.

```mermaid
stateDiagram-v2
    [*] --> Red
    Red --> Green: minimum code passes
    Green --> Refactor: structure improves, behavior unchanged
    Refactor --> Red: next failing test
    Refactor --> [*]: done for now
```
*The three-beat rhythm — each state is a distinct mental mode, and you never wear two hats at once.*

---

## What's actually happening

The loop is not just a ceremony. Each step puts you in a fundamentally different mental mode, and mixing those modes is one of the most common ways beginners slow down or produce fragile tests.

### Red: the failing test and what "right reason" means

When you write a test before writing the code it exercises, the test will fail. That is expected and good. But there are two very different kinds of failure, and distinguishing them is the first skill you build.

**Compile-time / collection-time failure.** In a statically typed language, your test will not compile if the function it calls does not exist. In a dynamic language, the test runner will throw a `NameError` or `AttributeError` or similar before even reaching the assertion. This is informative: it tells you the interface does not exist yet. It is not the same as an assertion mismatch, and most test frameworks will report it differently — often as an error rather than a failure. That is fine. Your job here is to notice that the test tried to call code that is not there, and to read the error message carefully.

**Assertion-time failure.** Once the code exists but returns the wrong answer, the test fails at the assertion line. This is the red you really care about. The failure message should tell you what was expected and what was actually returned — for example, `Expected 5, got None`. This message is data. Read it. A vague or absent failure message is a yellow flag that the assertion was written poorly.

Why does this matter so much? Because a passing test that was never seen failing might be passing vacuously. The most common ways a test passes without actually testing anything:

- **Typo in the matcher.** You wrote `assertEquals` when the method is `assertEqual`. The test framework quietly skipped it or called it undefined behavior. Green, but useless.
- **Test never collected.** You named the test `check_add` in a framework that only picks up functions named `test_*`. The runner never ran it. Green, trivially.
- **Vacuously true assertion.** You asserted that a list is not empty, but the function returns a non-empty list regardless of inputs — even bad ones. The test would never fail no matter what the function does.
- **Asserting against stale state.** You set up a fixture, mutated it, but your assertion reads from a cached version that was captured before the mutation. Always green, never meaningful.

Watching the test fail — seeing the specific error message — rules all of these out at once. If the test fails for the expected reason (wrong value returned, function missing), you know the test is wired up correctly and will catch the real bug if the code regresses.

This is why experienced practitioners sometimes speak of "confirming the red." It is not just about knowing the test fails. It is about reading the failure message and checking that it says what you expected it to say.

### Green: minimum code, not correct code

Once you have a legitimate red, your one and only job is to flip the bar to green. Not to write good code. Not to handle edge cases. Not to write the algorithm you already know is right. To write the least code that makes the assertion pass.

This feels counterintuitive at first. If you already know how to write `add(a, b)`, why would you return the hardcoded constant `5` just because the first test asserts `add(2, 3) == 5`? The answer is that green-mode discipline does two things that are invisible when you are learning but become load-bearing as problems grow harder.

First, it forces you to write more tests before generalizing. If you return `5` and green, you have to write `add(1, 1) == 2` before you have any pressure to write the real implementation. That second test is not busywork — it is a second behavioral claim you are committing to, a second specification. By the time you have triangulated the fake into real logic (more on this in Rung 3), you have a small but real specification suite rather than a single test that the implementation could theoretically satisfy in a dozen ways.

Second, it keeps the green step fast. If you are hunting for the full solution in the green step, you are doing two jobs at once — making it pass and making it correct — and the cognitive cost of that blending slows you down and introduces bugs. Green is about speed: flip the bar, nothing more.

A hardcoded return value is a completely legitimate green-mode implementation. It feels wrong. That feeling is the language your brain uses to push you into refactor-mode or the next red cycle. Trust the feeling, but honor the order.

### Refactor: structural improvement under a safety net

Once you are green, you have a safety net. The passing test suite is a net in a literal sense: if you make a structural change that breaks behavior, the tests will catch it immediately. This is the only time it is safe to touch structure.

The refactor step is not optional, and it is not cosmetic. It is where you pay down the simplification debt accumulated during green. When you returned a hardcoded `5` to go green, you left a mess. Refactor is when you clean it up. But — and this is crucial — you only ever refactor on green. You never start a refactor when the tests are red, because then you cannot tell whether a new red is caused by your structural change or by a pre-existing failure.

The word "refactor" has a precise meaning in this context: a behavior-preserving transformation. You change structure, not behavior. You extract a function. You rename a variable. You remove a duplicated expression. You do not add new behavior during refactor. Adding behavior means writing a new test first and going through red again.

After every single structural move — however small — you run the tests. If they stay green, you may continue. If they go red, you undo the last move immediately and try again. "After every move" is not an exaggeration. If you make three changes and then run the tests and they fail, you do not know which change broke things. Frequent running is the only way to maintain the ability to pinpoint problems.

This discipline is also why refactor is last, not first. Before you have tests, structural changes are a gamble. After you have a passing suite, structural changes are just shopping: you can try something, check whether it worked, and undo it if it did not.

### The spectrum: test-after vs. test-first

It is worth naming the alternative explicitly, because "write tests" is not the same practice as TDD.

Test-after means: write the code, then write tests to verify it. This is better than no tests, and it produces a regression suite. But it has two limitations. First, you cannot guarantee the tests were ever seen failing — a test written against working code is trivially green from birth, and you have the metal-detector problem. Second, the code already exists before the tests are written, so the tests cannot shape the interface. You end up testing the interface you happened to write, which is often awkward to test.

Test-first means: write the assertion before the code exists. The code cannot exist yet, so the test is guaranteed to fail — at minimum with a "function not found" error. The test forces you to think about the interface before you build it, because you are the first caller. And the failure gives you the red step you need to trust the eventual green.

Both approaches produce tests. Only test-first gives you the trust guarantee and the design feedback. As problems grow more complex, that design feedback becomes more valuable than the tests themselves.

---

## The workflow (copy this)

This is the sequence for one full red-green-refactor cycle. Follow it literally until it is automatic.

1. **Write one small, failing assertion.** One. Not three, not a whole describe block. One assertion about the simplest behavior you can think of. For a new function, this is usually "returns the right value for the obvious input."

2. **Run the test suite and read the output.** Do not assume it is red. Run it and look. Read the failure message. Ask: "Is this failing for the reason I expected?" If it fails because the function does not exist, note that. If it fails because the assertion is wrong, read the expected vs. actual values. If it is somehow green already, stop — something is wrong with how the test is wired up. Go back to step 1 and investigate.

3. **Write the minimum code to make the assertion pass.** Minimum. A hardcoded return value is fine. The goal is to flip the bar, not to write the final implementation. Do not generalize. Do not handle other cases. Do not add logging or error handling. Flip the bar.

4. **Run the suite and confirm green.** Again, do not assume. Run it. Read the output. Green means every test in the suite is passing, not just the new one. If something that was passing before is now failing, you have introduced a regression — your "minimum" change affected other behavior. Fix it before moving on.

5. **Make one small structural improvement.** One. Remove a magic number. Extract a tiny helper. Rename a confusing variable. "One thing" is not a rule of thumb — it is the unit of refactoring. Small moves mean fast feedback.

6. **Run the suite and confirm still green.** If red, undo the structural change immediately and try a smaller move. If green, you may continue with another small improvement or stop here.

7. **Repeat from step 1.** The next cycle begins with the next failing test. If the current implementation is still faking it (hardcoded constant), the next test will be a new input that forces generalization.

---

## Produce the artifact

The lesson handle is a narrated red-green-refactor cycle. Copy this template and fill in every bracketed slot. The goal is a document you could hand to a stranger and they would understand exactly what you did and why.

```
## Red-Green-Refactor Cycle — [function name]

### The test I wrote (RED step)

```[language]
[paste your test here — the assertion, the test function name, the import]
```

**What I ran:** [command to run the test suite]

**What the output said:** [paste or paraphrase the failure message]

**Why this is the right red:** [one sentence — "It failed because X, which is exactly what I expected because the function does not exist yet / because the function returns Y instead of Z."]

---

### The minimum implementation (GREEN step)

```[language]
[paste your implementation here — the function body that makes the test pass]
```

**What I ran:** [command again]

**What the output said:** [paste or paraphrase the passing output]

**Is this a real implementation or a fake?** [honest answer — "This is a hardcoded return of [value]. It will break on any other input."]

---

### The tidy (REFACTOR step)

**What I changed:** [one sentence describing the structural improvement]

```[language]
[paste the tidied version, or describe the diff]
```

**What I ran:** [command]

**What the output said:** [still green]

---

### Why failing first mattered

[One to three sentences. Specifically: what would have happened if I had written the implementation first and then added the test? Would the test have been seen failing? What trust would I have lost?]
```

Fill this out for `add(a, b)` — or any function so simple it embarrasses you — before moving to Rung 2. The embarrassment is the point. The loop is more important than the function.

---

## Pitfalls

**Pitfall 1: Writing test and code together, then running once.**
You write the test, immediately write the implementation in the same sitting without ever running the suite in between, and then run it and see green. You never saw red. You have a working function but an untrustworthy test — you never confirmed the test is wired up and can actually catch a failure.
The tell: your commit history shows the test and the implementation added in the same diff, and you cannot remember seeing the test fail.
Fix: Make running the suite after writing the test — before writing the implementation — a physical habit. Separate keyboard shortcut. Separate step. Do not write a single line of implementation until you have read the failure message.

**Pitfall 2: Ignoring the failure message.**
You run the suite, you see the bar is red, you nod, and you start writing the implementation. You never read what the failure message said.
The tell: you were surprised when the implementation did not make it pass because the test was actually failing for a different reason than you thought (assertion syntax error, wrong expected value, function called on wrong object).
Fix: Read the message. Every time. "Expected [X], got [Y]" is data. If the message is confusing or absent, the test is badly written and that is the thing to fix first.

**Pitfall 3: Skipping the refactor step entirely.**
Green is good enough. You move straight to the next red without tidying. Over time, the code accumulates small messes that each felt too minor to bother with but compound into genuine confusion.
The tell: you notice at some point that the code is surprisingly hard to read, and none of the individual changes seem to explain it.
Fix: Make refactor mandatory, even if the only thing you do is check whether there is anything to improve and consciously decide there is not. "Nothing to tidy here" is a valid refactor step. "I did not think about it" is not.

**Pitfall 4: "Minimum" interpreted as "the obvious correct solution."**
You know how to implement `add(a, b)`. You return `a + b` immediately in the green step and think you have done TDD. But you skipped the discipline of faking, which means you skipped the forcing function that drives you toward writing more tests before generalizing.
The tell: after one test, you have a complete, correct implementation, but only one test.
Fix: With trivial functions, this trade-off is mostly harmless. But practice returning a hardcoded constant at least once to internalize the feeling. The discipline matters at scale, when you will not always know what the correct implementation is.

**Pitfall 5: Rerunning a green suite and calling it the red step.**
You have a function that is already passing all its tests. You think "I should add TDD discipline here" and you run the suite: it is green. You write more code. You run the suite: still green. You call this red-green-refactor.
The tell: you never had a red step because you never wrote a test for behavior that did not exist yet.
Fix: Red requires writing a test for something the code does not yet do. If the suite was green before you wrote the new test, you have not done TDD yet. Write the test first, run to confirm red, then proceed.

**Pitfall 6: Treating refactor as the time to add new features.**
While tidying the code, you notice an adjacent piece of behavior you could add, and you add it without writing a test first.
The tell: after a refactor step, you have new behavior in the code that no test exercises.
Fix: During refactor, you are wearing one hat: structure, not behavior. If you want to add a feature, finish the current refactor step (confirm green), and then start a new red cycle for the new behavior.

---

## Terms used

- **Red**: The state of a test suite where at least one test is failing. In TDD, the deliberate starting point of every cycle — you write a failing test and confirm it is failing for the right reason before writing any implementation.

- **Green**: The state of a test suite where all tests are passing. In TDD, the target of the minimum implementation step — you write the least code needed to reach green, then stop.

- **Refactor**: A behavior-preserving structural transformation of code. In TDD, the third step of each cycle, performed only when the suite is green. Refactoring changes how code is written without changing what it does.

- **Assertion**: A statement in a test that checks whether an actual value matches an expected value. If the actual and expected match, the assertion passes. If they do not, the test fails and the assertion failure message describes the mismatch.

- **Matcher**: The part of an assertion that performs the comparison — for example, `assertEqual`, `toBe`, `expect(...).to.equal(...)`. A typo'd or wrong matcher is a common cause of a vacuously green test (one that never fails even when the code is wrong).

- **Test runner**: The tool that discovers, executes, and reports on tests — for example, `pytest`, `jest`, `go test`, or `rspec`. Understanding how your runner discovers tests (by file name, function prefix, class inheritance) is essential to ensuring your tests are actually being run.

- **Regression**: A behavior that used to work and was broken by a subsequent change. A regression test is a test written to prevent a specific bug from returning.

- **Minimum implementation**: The least code that makes a failing test pass. In TDD green-mode, this may be a hardcoded constant or a trivially special-cased return value. Its only job is to flip the bar; correctness across all inputs is not required until more tests force generalization.

- **Test-first**: The practice of writing the test before the code it exercises. Test-first guarantees the test is seen failing (at minimum with a "not found" error), shapes the interface from the caller's perspective, and is the defining characteristic of TDD.

- **Test-after**: The practice of writing tests after the code already exists and passes. Produces a regression suite but does not guarantee the tests were ever seen failing and does not use tests as a design tool.

- **Regression test**: A test written specifically to verify that a bug, once fixed, does not return. Often added after a bug is discovered in production; in TDD, you write the reproducing test first, watch it fail, then fix the bug to make it pass.

---

## Going deeper

**Practice:** Three katas build the reflex faster than reading about it.

- **FizzBuzz.** Classic for a reason. The rules accumulate in exactly the right order for triangulation — each new rule forces a generalization step. Do the whole thing in red-green-refactor cycles, one rule at a time.
- **String Calculator.** A well-known TDD kata where you build a `add(string)` function one increment at a time: empty string, single number, two numbers, delimiter variation, negative number validation. The steps force genuine TDD discipline because each new rule is genuinely hard to fake.
- **Leap Year.** Small enough to finish in twenty minutes. The goal is not the function — you could write it in one line. The goal is to write it in the strictest TDD style you can manage: one assertion per cycle, minimum code, read every failure message.

For all three: time yourself, but only to notice when you are blending the steps. If you catch yourself writing implementation while in the red step, stop. If you catch yourself writing new behavior during refactor, stop. The goal is clean separation of modes.

**Read:** The original articulation of the loop appears in Kent Beck's *Test-Driven Development: By Example*. The first chapter runs through a full cycle on a Money class in about ten pages — dense, direct, and worth reading slowly.

**Bridge to Rung 2:** The next lesson is about writing the test before the code exists — specifically, sitting with the discomfort of calling a function that does not exist yet. In Rung 1 you learned *why* red comes first. In Rung 2 you practice *how it feels* to write an assertion that cannot possibly run yet, and you discover how that discomfort is actually useful: it forces you to think about the interface before you build it. You are not just writing a test — you are designing an API from the outside in.
