# Lesson 3 — The Smallest Change to Pass

> **The minimum implementation discipline**: Once a test is red, your only job is to make it green with the least code possible — even a hardcoded constant. The discomfort is the point. Triangulation turns the fake into real logic.

**Tier:** Novice  ·  **Lesson handle:** A red test made to pass with a deliberate constant, then a series of triangulating tests that force the fake into general logic — each step labeled `fake it` or `obvious implementation` with the confidence reasoning written inline.

---

## Intuition

Picture yourself doing a crossword puzzle in pen — except you are learning to work in pencil first.

You reach a five-letter answer for "opposite of victory." You are not sure, but the pattern fits one letter you already have: the third cell is an E. You pencil in DEFEAT. It fits the clue. It fits the one crossing letter you know. You move on.

Two rows later, you fill in a crossing word and find that its fourth letter must be an F — which lands exactly where you put your E. That is a contradiction. You had committed too early. You erase, rethink, write LOSS instead — but now the crossing word does not work either.

Now imagine a different discipline: you pencil in the *most minimal answer that satisfies the one clue you are currently solving*, and you write a tiny dot in each crossing cell to mark "this cell is constrained but not decided." You work the crossing words one by one. Each new clue eliminates options. Eventually, only one letter fits every crossing word simultaneously. That letter is not a guess — it is forced by the intersection of constraints. You ink it in with confidence.

That is triangulation in TDD. Each test is a crossing word. The first test tells you almost nothing about the general shape of the code — only that some specific input must produce some specific output. A hardcoded constant satisfies that one clue. The second test crosses the first: now the constant does not fit. The third test crosses both: now you know the shape. When the general form is the only thing that can satisfy all the crossing constraints simultaneously, you write it — not before.

The pencil discipline is not about being timid or unsure of yourself. It is about refusing to commit design decisions before the evidence is in. The crossword setter (reality, the domain, the product requirement) will tell you the right answer through the structure of the puzzle. Your job is to listen to enough clues before you ink.

---

## What's Actually Happening

### Green's only job

The moment a test turns red, you enter a very particular contract with yourself: *make it green*. Not tidy. Not efficient. Not correct-for-all-cases. Just green. The test runner does not grade your intentions. It reports a binary: the assertion passed, or it did not.

This sounds obvious, but it has a non-obvious implication: **any change that turns the bar green is a correct response to the red bar**, as long as it does not break other tests. A hardcoded return value is a correct response. A `if (input == 3) return 9` is a correct response. A complete, generalized algorithm is also a correct response — but it is not more correct than the hardcoded constant. It is, if anything, riskier, because it encodes assumptions the test did not demand.

Why does this matter? Because the moment you write code for cases the tests have not yet described, you have entered speculative territory. The test suite cannot tell you whether that speculative code is right, because it has never been asked about those cases. You have moved from the world of evidence into the world of assumption, and you have done it before you were forced to.

Keeping the green step's scope to "the least change that passes" is a discipline that keeps you inside the evidence.

### Fake it till you make it

The phrase "fake it till you make it" has a precise technical meaning in TDD that is different from its motivational-poster meaning. It refers to a specific move: return a hardcoded constant that satisfies the current test, even though you know it will not satisfy the next one.

Here is a worked sequence. Suppose you are building a function that doubles a number.

**Step 1 — Write the first test.**

```python
def test_double_of_two():
    assert double(2) == 4
```

The test is red. `double` does not exist yet.

**Step 2 — Fake it.**

```python
def double(n):
    return 4
```

Bar is green. You labeled this: `fake it — constant return, only one example exists, no basis to generalize yet`.

You have zero confidence that `double` doubles anything. You have confidence that it returns 4 when called. That is all the test asked.

**Step 3 — Add a discriminating example.**

A discriminating example is one that the fake cannot satisfy. `double(2) == 4` was satisfied by `return 4`. What breaks it?

```python
def test_double_of_three():
    assert double(3) == 6
```

Now red again. `return 4` fails this test. The constant is exposed.

**Step 4 — What is the minimum change?**

You have two data points: `double(2) == 4` and `double(3) == 6`. Is the general form obvious? Is there any pattern that is *not* "multiply by 2"? No — both points are explained by `n * 2`, and no simpler hypothesis fits both. The generalization is forced.

```python
def double(n):
    return n * 2
```

Bar is green. You labeled this: `obvious implementation — two points forced the formula, no remaining ambiguity`.

That is the full triangulation sequence for a trivial case. The interesting question is when you need more than two examples to feel the generalization is forced rather than guessed.

### Triangulation

Triangulation is the technique of adding enough examples to make a generalization *necessary* rather than *plausible*.

The name comes from navigation. A ship using radio triangulation does not broadcast to one tower and assume a position — it broadcasts to two towers and finds the intersection of the two arcs. With two points you have a unique intersection. With one point you have a circle of possibilities.

The same logic applies to code. With one example, there are infinitely many functions that satisfy it. `f(2) == 4` is satisfied by `return 4`, by `return n * 2`, by `return n + 2`, by `return n ** 2`, by `return 2 ** n`. You cannot distinguish them. With two examples, most of those collapse. `f(2) == 4` and `f(3) == 6` eliminate `return 4`, `return n ** 2`, and `return 2 ** n`. Only `return n * 2` and `return n + n` survive — which are the same thing. You have forced the answer.

**When do you need three or more?**

Sometimes two examples are genuinely ambiguous. Suppose your function must behave differently at a boundary. Two examples that both fall inside the boundary tell you nothing about the boundary case. A third example that crosses it is what forces the conditional. You keep adding examples until the generalization has nowhere left to hide.

The practical question: how many examples until you feel the implementation is forced rather than guessed? That feeling is genuine signal. When you write the general form and you can imagine a different general form that would also pass all current tests, you do not have enough examples yet.

**A more interesting worked sequence: classifying a score.**

Suppose you are building a function that categorizes a test score as `"fail"`, `"pass"`, or `"distinction"`.

```python
def test_below_50_is_fail():
    assert grade(40) == "fail"
```

Fake it:
```python
def grade(score):
    return "fail"
```
Green. Labeled: `fake it — constant "fail", only one example`.

Add a discriminating example:
```python
def test_above_75_is_distinction():
    assert grade(80) == "distinction"
```
Red. `return "fail"` cannot pass this.

Minimum change:
```python
def grade(score):
    if score >= 75:
        return "distinction"
    return "fail"
```
Green. Labeled: `fake it with conditional — two categories covered, third category ("pass") has no test yet, no basis to write its branch`.

Notice what is absent: there is no `pass` branch. No test has asked for it. Writing it now would be speculative code — code that has not been demanded by evidence. Leave it out.

Add the third discriminating example:
```python
def test_between_50_and_75_is_pass():
    assert grade(60) == "pass"
```
Red. Now you must handle the middle case.

```python
def grade(score):
    if score >= 75:
        return "distinction"
    if score >= 50:
        return "pass"
    return "fail"
```
Green. Labeled: `obvious implementation — three examples have now forced all three branches, structure mirrors the domain exactly`.

At no point did you write the `pass` branch before a test demanded it. The sequence of tests is a record of how the design was forced into existence.

### Obvious implementation

Fake-it-till-you-make-it is not the only tool. Sometimes the real implementation is genuinely obvious, low-risk, and no simpler than the constant.

If your test is `assert add(2, 3) == 5`, you could return `5`. Or you could write `return a + b` immediately. The real implementation is so small and obvious that faking it would be ceremony — you would just have to generalize in the next step anyway, and there is no design decision hiding in the gap. The formula is not speculation; it is the only thing the domain permits.

The skill is in choosing between the two approaches based on **confidence**, not ego.

Ask yourself: *Is the general form the only thing that could possibly be right here, given what I know about the domain?* If yes, write it directly. If there is any ambiguity — any way the general form could be wrong, any design decision you are not yet sure about — fake it first and let the triangulating examples force the answer.

Ego is the wrong filter. "I know how to write this, I've done it a hundred times" is not the same as "the test suite has established enough constraints to make this implementation necessary." Sometimes they coincide. Sometimes experienced engineers skip steps that genuinely should not be skipped, and they write code that turns out to be subtly wrong in a case they didn't think about. The tests would have caught it, if they had taken the time to triangulate.

Low-confidence domains — a new algorithm, an unfamiliar business rule, a calculation with edge cases — call for more triangulation. High-confidence domains — `a + b`, `len(items)`, string concatenation — permit obvious implementation.

### The speculative-code smell

There is a precise moment when you cross from test-driven code into speculative code. It happens the instant you write code that no currently-failing test demanded.

This is easy to feel if you stay alert to it. You are in the green step, you have made the minimal change, and then — almost by habit — you add a `elif` for a case you know is coming. Or you extract a loop because you are sure you will need to iterate. Or you wire up a parameter that no test passes yet.

That code is now unverified. The test suite has no opinion about it. If it is wrong, nothing will tell you.

This is where YAGNI (You Aren't Gonna Need It) lives. Not as a blanket prohibition on thinking ahead — you are allowed to think ahead, that is how you know which test to write next — but as a rule about *writing code*. Code that no test has demanded should not exist yet.

The smell is subtle because the speculative code is often correct. You do need the loop. You do need the parameter. But "correct by inspection" is not the same as "verified by the suite." You have written code that the suite cannot catch if it goes wrong. And often — more often than the speculation-writer believes — the code is needed in a slightly different form than anticipated, or not needed in quite the way expected, and then you have untested complexity to carry around and eventually delete.

The discipline: every line of production code should exist because a red test demanded it.

---

## The Workflow (Copy This)

1. **Write a failing test.** Run it and watch it go red. Confirm it is failing for the reason you expect — not a syntax error, not a missing import, but a genuine assertion failure.

2. **Make the minimum change.** Ask: what is the least code that turns this bar green? Options in order of preference: (a) a hardcoded constant that satisfies the specific assertion, (b) an obvious implementation if the general form is unambiguous and low-risk. Do not write code beyond what this choice requires.

3. **Label your move.** Either `fake it` or `obvious implementation`. Write down the confidence reasoning: why did you fake it, or why was the implementation obvious? This annotation is the artifact this lesson produces.

4. **If you faked it, add a discriminating example.** A discriminating example is one that the fake cannot satisfy. Write that test, watch it go red, and then make the minimum change again.

5. **Generalize only as far as the tests force.** When you write a general form, ask: is there another general form that would also pass all current tests? If yes, you need another example. If no, the generalization is forced, and you can write it with confidence.

6. **Stop when no test demands more.** Any code written past this point is speculative. If you know you will need it, write the test for it first, then make it pass.

---

## Produce the Artifact

The artifact for this lesson is a step log. Write one for every triangulation sequence you practice. The format keeps you honest about which moves were fake-its and which were obvious, and forces you to articulate the confidence reasoning that justified each choice.

```
STEP LOG: <function or behavior being driven>
==============================================

[ Test 1 ]
  Test:    <what the assertion says>
  Change:  <exactly what you wrote in production code>
  Move:    FAKE IT
  Reason:  Only one example. The constant satisfies it. Multiple hypotheses
           are consistent with this single data point, so the general form
           is not yet forced.

[ Test 2 ]
  Test:    <what the assertion says — this must be a discriminating example>
  Change:  <what you changed — possibly still fake, possibly generalized>
  Move:    FAKE IT (with conditional) | OBVIOUS IMPLEMENTATION
  Reason:  <why this move was appropriate — what ambiguity remained, or
            what made the general form the only plausible hypothesis>

[ Test 3 ]
  Test:    <what the assertion says>
  Change:  <what you changed>
  Move:    OBVIOUS IMPLEMENTATION
  Reason:  Three examples. All remaining hypotheses other than <general form>
           are eliminated. Generalization is forced, not guessed.

GENERALIZATION JUSTIFIED AT: Test <N>
SPECULATIVE CODE WRITTEN: none | <describe if any and why it was a mistake>
==============================================
```

Fill in a real step log while driving a function from scratch. The function does not need to be complex — a fizz-buzz classifier, a Roman numeral converter, a simple scoring rule. The value is in the discipline of labeling each move and writing the reason.

---

## Pitfalls

**Pitfall 1: Writing the real solution before a test forces it**

The tell: you write the green step and your production function is already complete — handles all cases, loops over the collection, applies the general formula — but you only have one test. You "knew" the answer and wrote it.

Fix: Ask yourself whether a simpler, more specific implementation would have passed the single test you have. If yes, you wrote more than the test demanded. Revert to the minimum, then write the next test and let it force the next increment. This is not about making yourself suffer — it is about verifying that each line of code is tied to a test that would catch it if it were wrong.

**Pitfall 2: Under-triangulating and assuming the general form**

The tell: you have one example, you fake it with a constant, you add one more example, and then — rather than asking whether the generalization is truly forced — you assume it must be and write the general form. The next test you write happens to pass too, not because the generalization was right, but because you got lucky.

Fix: After writing a general form, ask "is there another general form that would also pass all current tests?" If the answer is yes, write the test that would distinguish them. You are not done triangulating until the answer is no.

**Pitfall 3: Over-engineering past the tests**

The tell: you are in the green step, your minimal change would be three lines, but you spend twenty minutes writing a clean, extensible, fully abstracted implementation — because you can see where this is going and you want to do it right.

Fix: Remind yourself that refactoring is the *next* step, not this one. The green step is for passing the test. The refactor step is for cleaning up the code. Mixing them deprives you of the safety that the red-green cycle is designed to provide. Do the minimum now; make it beautiful on green.

**Pitfall 4: Treating fake-it as cheating**

The tell: you feel vaguely embarrassed returning a hardcoded constant. It seems lazy, or amateurish, or beneath you. You skip the fake and jump straight to the implementation.

Fix: Reframe what the fake is doing. The fake is not a placeholder for code you should have written — it is a precise articulation of what the single test actually knows. If one test is consistent with a constant return, then *as far as the test suite knows*, a constant return is correct. The fake makes that epistemic state explicit. It is a rigorous move, not a lazy one.

**Pitfall 5: Confusing "minimum" with "sloppy"**

The tell: you interpret "least code" to mean "messiest code" — magic numbers without names, no error handling at all, variable names like `x` and `tmp`. The green step becomes an excuse for carelessness.

Fix: "Minimum" means *minimum behavior*, not *minimum readability*. The code you write in the green step does not need to handle more cases than the test demands, but it should still be readable. You will refactor it next, but you should be able to read it now. A hardcoded constant can still be clearly named.

**Pitfall 6: Forgetting to run the test after the fake**

The tell: you write the constant, assume it passes, and move on to writing the next test without running the suite. Later you discover the constant was wrong — it did not actually pass the first test.

Fix: Always run the suite between the red step and the green step. The green bar is not a prediction — it is an observation. If you skip the observation, you have broken the feedback loop that makes the cycle trustworthy.

---

## Terms Used

- **Triangulation** — The technique of adding multiple test examples to make a generalization necessary rather than merely plausible. Named after the navigational practice of intersecting arcs from multiple fixed points to determine a unique position. In TDD, each new test is a constraint; when all constraints are consistent with only one general form, that form is forced.

- **Fake it till you make it** — A deliberate TDD move in which you return a hardcoded constant (or minimally-specific value) to pass the current test, knowing it will not survive the next discriminating example. The goal is to pass the red bar with the least possible commitment, then let subsequent tests force the generalization.

- **Obvious implementation** — The alternative to faking it: when the general form of the code is unambiguous and low-risk given what you know about the domain, you write it directly rather than passing through a constant. Appropriateness is determined by confidence, not by how experienced the programmer feels.

- **Hardcoded constant** — A literal value returned directly by a function, with no computation. In the fake-it move, the hardcoded constant is the smallest possible implementation — it satisfies the specific assertion without making any general claim about the function's behavior.

- **Generalization** — The act of replacing a specific fake (constant, conditional) with a general formula or algorithm that handles the full class of inputs. In TDD, generalization should be forced by the tests, not predicted by the programmer.

- **Speculative code** — Production code written before a test demanded it. It encodes assumptions about what will be needed rather than responding to what has been proven necessary. Speculative code is untested by construction: the suite has no assertion that would fail if the speculative code were wrong.

- **YAGNI** (You Aren't Gonna Need It) — A principle from Extreme Programming: do not write code for requirements that have not yet materialized. In the context of TDD, this means do not write production code that no currently-failing test has demanded. YAGNI is not a rule against thinking ahead — it is a rule against writing ahead.

- **Discriminating example** — A test case specifically chosen because it cannot be satisfied by the current fake. Its purpose is to collapse the space of possible implementations, forcing the next increment of generalization.

- **Green bar** — The visual indicator in a test runner that all tests are passing. In the green step, your only goal is to produce the green bar. The phrase "green bar" is sometimes used as shorthand for "a state in which all current tests pass."

- **Minimum implementation** — The simplest production code that makes a specific test pass without breaking any existing tests. May be a constant, a conditional, or a formula — whatever is least complex while still satisfying the red test.

- **Step size** — The amount of behavior added in a single red-green cycle. Small step sizes (one assertion at a time, one discriminating example at a time) give tighter feedback; larger step sizes go faster when confidence is high. Triangulation is a way of choosing step size deliberately rather than habitually.

---

## Going Deeper

**Practice: Drive a small algorithm purely by triangulation.**

Pick a function with a known correct answer — something like a function that determines whether a number is prime, or a function that converts a number to Roman numerals — and drive it from scratch using only triangulation. Begin with one example and a constant return. Add discriminating examples one at a time. Label every move as `fake it` or `obvious implementation`. Force yourself to write the general form only when no other hypothesis is consistent with all tests. Keep the step log.

The goal is not to practice writing easy functions; you already know how to do that. The goal is to feel the difference between code that was forced by evidence and code that was predicted by intuition. Most of the time they agree. Occasionally they diverge, and that divergence is the lesson.

**Practice: Catch a speculative move in the act.**

Work on a real coding task and keep a running note. Every time you write a line of production code, pause and ask: which test demanded this line? If the answer is "no test," that line is speculative. Note it, revert it, and write the test for it first. Do this for one session. Notice how often the habit fires, and notice whether the speculative code you catch would have caused problems or not.

**Read: Kent Beck's _Test-Driven Development: By Example_.**

The triangulation technique and the fake-it/obvious-implementation distinction are described in Part One of Beck's book through a running worked example (a multi-currency money system). Reading that walkthrough — even the first few chapters — will make the abstractions here concrete. The sequence of "write test, hardcode, add test, generalize" is shown in real code, step by step.

**Bridge to Rung 4 — Refactoring Under Green.**

You have now learned to make the bar green with the minimum code. But minimum code is not always clean code. After every triangulation sequence, you will have production code that passed its tests but has duplication, magic constants, or awkward structure. The next rung is about what to do with that mess: how to clean up the code while keeping the bar green, how to refactor in the smallest possible moves, and how the suite becomes a safety net rather than an obstacle. You cannot refactor safely until you are on green. You are now reliably getting to green. Rung 4 is where you learn to use that position.
