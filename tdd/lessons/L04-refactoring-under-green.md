# Rung 4 — Refactoring Under Green

> **The step beginners skip and experts treat as sacred**: with every test green you hold a safety net that lets you change structure without changing behavior — and the rule that prevents both failure modes is simple: refactor only on green, and keep behavior changes and structure changes in separate steps.

**Tier:** Novice  ·  **Lesson handle:** A small feature driven to green and then refactored (extract a function, remove a duplication, rename) — re-running tests after each move — with evidence that behavior never changed because the suite never went red.

---

## Intuition

Picture a renovation crew hired to redo a kitchen. Before they start, a structural engineer tapes sensors to every load-bearing wall. The sensors are wired to a loud alarm. The crew knows: as long as the alarm stays silent, they are free to tear out cabinets, reposition outlets, retile the floor — anything cosmetic. The instant a sensor triggers, everybody freezes. They look at which sensor fired, figure out what they just touched, and back the move out. The sensor does not prevent change; it licenses change. Without it, every swing of a hammer is a guess about what is load-bearing and what is not.

The green bar in TDD is that alarm system. Your test suite is the structural engineer who has already mapped the load-bearing walls — the behaviors that the code is supposed to exhibit. While every light on the board is green, you are free to reshape the interior: extract a function, rename a variable, inline a helper, collapse a duplicated expression. You are not guessing. You are renovating with the lights on and a spotter watching the wall. The moment a light turns red, your last move touched something structural. Because you made only one small move before re-running, you know exactly which move to undo. Revert it, take a smaller swing, re-run. Green again. Continue.

Beginners feel the refactor step as optional, a nice-to-have that gets skipped when deadline pressure rises. Experts feel it as the step that keeps every subsequent hour of work fast. A codebase that never gets refactored is a codebase where every new feature costs twice as much as the last, because structural weight is always growing. The green bar does not disappear when you skip refactor — it just watches while the mess accumulates.

---

## What's actually happening

Refactoring has a precise meaning worth pinning down, because the word is used loosely in practice and the loose usage causes real problems.

**Refactoring** means changing the internal structure of code without changing its observable behavior. "Observable behavior" means: given the same inputs, the code produces the same outputs, raises the same errors, has the same side effects on every interface the caller can see. The internals — what names things have, how many functions it takes to get the job done, where the duplication lives — are invisible to the caller. Those are the things you are allowed to change during the refactor step.

The green bar is what **licenses** the change. This is the key insight. Without a test suite holding the behavioral contract, every structural edit is a blind gamble: you believe you are only moving furniture, but you have no way to verify that you did not quietly break a corner case. With the suite green, the behavioral contract is being checked every time you re-run. You are not guessing. You are verifying continuously.

### The discipline of small moves

The most important habit in refactoring is keeping each move small enough that if it breaks something you can undo it in under ten seconds.

A "move" is one atomic structural operation: extract this expression into a named variable, pull this block of logic into its own function, rename this parameter to say what it actually represents, remove the second copy of a computation that already exists three lines up. One move. Re-run the suite. If green, the move was safe — mentally lock it in and pick the next one. If red, the move was not safe — revert it immediately, do not try to fix forward, and then either take a smaller swing at the same smell or leave it for now.

The reason small moves matter so much is diagnostic precision. If you make five refactoring moves, run the suite, and find it red, you are now debugging a refactoring session. You have to figure out which of the five moves introduced the behavioral change. That is unpleasant, ambiguous work. If you make one move and run, the answer is always the same: it was this move. Revert this move. Done.

There is no lower bound on how small a move can be. Renaming a single variable is a legitimate move. Extracting a two-line expression into a named constant is a legitimate move. If you are new to this discipline, err on the side of absurdly small. The habit of re-running after each micro-step will feel excessive for about a week, and then it will feel like breathing.

### Separating the two hats

Kent Beck described TDD as an activity where you wear two different hats at different times. One hat is the behavior hat: you are writing the tests and the minimum code to pass them. You are deciding what the code should do. The other hat is the structure hat: you are improving how the code does what it already does. You are not deciding anything about behavior; that has already been decided and locked in by the green tests.

The rule is: never wear both hats simultaneously.

When you are making red go green, your only goal is to pass the tests. You are allowed — even encouraged — to write ugly code to do it. The hardcoded constant, the if-statement that only handles the one case the test checks, the copy-pasted block — all of that is acceptable during the behavior step, because you are only trying to reach green quickly so you can move on to the structure step.

When you are refactoring under green, your only goal is to improve the structure. You are not allowed to add behavior. You are not allowed to change what the tests verify. If during a refactor you notice a behavior you want to add, write it down on a scratch list and return to the behavior hat later. Do not sneak it in.

Mixing the hats is the most common TDD mistake at the novice level. It is seductive because it feels efficient: "I'm already in this code, I'll just add this small behavior while I'm here." But when the suite goes red you no longer know if the red came from the structural change or the behavioral one. You have lost the precision that makes TDD fast.

The hats are not just a metaphor. They represent genuinely different cognitive modes. The behavior mode is about specification: what should happen. The structure mode is about craft: how clearly does the code express what is happening. Trying to do both at once is like trying to compose a sentence and proofread it simultaneously — the mental context-switching degrades both activities.

### Common safe refactors at this level

At the novice level, a handful of refactoring moves will handle the majority of structural debt that accumulates after the green step. None of them change behavior. All of them are safe when done on a green suite.

**Extract function.** You see a block of three or four lines doing something coherent that you have not named. You lift that block into its own function and give the function a name that says what the block does. The call site replaces the block. The test suite still passes. The code now reads at a higher level of abstraction, which makes the next reader's job easier.

**Extract variable.** You see a complex expression used inline — perhaps in an assertion, perhaps in a condition, perhaps as a return value. You bind it to a named constant or variable. The expression is now defined once, named for what it represents, and the site where it is used is cleaner. This is especially valuable when the same expression appears more than once.

**Rename for intent.** A function is called `process`, a variable is called `data`, a parameter is called `x`. These names are noise. You rename them to say what they actually represent in the domain. Renaming is perhaps the smallest possible refactoring move, and it has an outsized effect on readability because every future read of the code benefits.

**Remove duplication — the rule of three.** When the same logic appears in two places, it might be coincidence. When it appears in three, it is a pattern worth extracting. The rule of three is a heuristic: tolerate one copy, think about two, act on three. Extracting duplicated logic into a shared function means a future change to that logic only needs to happen in one place.

**Collapse a special case.** You made red go green with an if-statement that explicitly handles one particular value. Now you have a few more tests and you see that the special case can be expressed as a consequence of the general rule. You remove the special case and let the general logic handle it. The tests confirm the behavior is unchanged.

**Replace a magic value.** A literal number or string appears in the code with no explanation. You extract it to a named constant. The code now explains what the value represents, not just what the value is.

Two of these moves together, on a small function:

```javascript
// Before: a magic number and an inline expression, both unnamed
function isEligibleForDiscount(order) {
  return order.items.length >= 3 && order.total > 50;
}

// After: extract variable + replace magic value — same behavior, clearer intent
const BULK_ITEM_THRESHOLD = 3;
const MIN_DISCOUNT_TOTAL = 50;

function isEligibleForDiscount(order) {
  const hasEnoughItems = order.items.length >= BULK_ITEM_THRESHOLD;
  const meetsMinimumTotal = order.total > MIN_DISCOUNT_TOTAL;
  return hasEnoughItems && meetsMinimumTotal;
}
```

Each of these moves has decades of community documentation behind it. They are not novel techniques. The skill you are building at this rung is not knowing the moves — it is the habit of doing them one at a time, on green, and re-running between each.

### The two mirror-image failure modes

There are exactly two ways to fail at the refactor step, and they are mirror images of each other.

**Failure mode one: never refactor.** You drive the feature to green and stop there. The minimal code that passed the tests is now the permanent code. The hardcoded constant becomes a magic number. The copy-pasted block appears three more times as the feature grows. The function that started as ten lines is now sixty. Each new red-green cycle adds a little more structural weight. After a few months, the cost of making any change is dominated not by the difficulty of the new logic but by the difficulty of navigating the accumulated mess. Onboarding a new developer becomes a multi-day orientation to the architecture of scar tissue.

This failure mode is seductive because it looks like speed. You shipped the feature. The tests pass. Nothing broke. But you borrowed against future speed to pay for today's speed, and the interest rate is not fixed — it compounds.

**Failure mode two: refactor while red.** You see a structural smell while you are in the middle of making a test pass, and you fix the smell before finishing the green step. Or you are in the middle of a refactor and you slip in a small behavior change. Either way, you now have both structural and behavioral changes in flight simultaneously. When the suite goes red, you cannot tell which category of change caused it. You are debugging a mixed state.

This failure mode is also seductive because it feels like thoroughness. "I was already touching this, so I cleaned it up." But the discipline of TDD depends on always knowing whether a failure is a behavior failure or a structure failure. The moment you mix them, you lose that diagnostic clarity.

The solution to both failure modes is the same: respect the hat you are wearing. When making red green, ignore structure. When making structure clean, touch only structure.

---

## The workflow (copy this)

This is the concrete sequence you run every time you complete the green step.

1. **Confirm all green.** Run the full suite. Every test should pass. If any test is red, stop — do not refactor on red. Put the behavior hat back on and fix the failing test first.

2. **Survey the code you just wrote.** Look for structural smells: a block of code with no name, a value with no explanation, logic that appears more than once, a function that does more than one thing, a name that describes mechanism rather than intent.

3. **Pick one smell.** Just one. Do not address all of them at once. If you see three smells, pick the most obvious one and leave the others for subsequent moves.

4. **Make one move.** Extract the function, rename the variable, remove the duplication — whichever single operation addresses the smell you picked.

5. **Re-run the suite immediately.** Do not make a second move before re-running.

6. **If green: lock in the move and continue.** Mentally commit it. Pick the next smell from your list. Go to step 3. Repeat until the structure is clean enough to satisfy you.

7. **If red: revert the move.** Do not try to fix forward. Undo the single move you just made — your diff should be tiny. Re-run to confirm you are back to green. Then either take a smaller swing at the same smell or move on to a different smell. The red tells you that this particular move, in this particular way, changed observable behavior. That is useful information. Examine why before discarding it.

8. **Stop when the structure is satisfying.** "Satisfying" does not mean perfect. It means the code reads clearly enough that the next person — which is usually you, six weeks from now — can understand what is happening and why. Over-refactoring is a real failure mode too: the suite that is never green for long enough to be useful because you are always reorganizing.

```mermaid
flowchart TD
    A["Make one structural move"] --> B["Run the test suite"]
    B --> C{"Still green?"}
    C -->|Yes| D["Lock in the move,<br/>pick the next smell"]
    C -->|No| E["Revert the single move"]
    E --> F["Re-run to confirm green again"]
    D --> A
    F --> A
```
*One move, one run — the loop that keeps a refactor session diagnosable.*

One additional note on version control: some teams micro-commit after each successful refactor move. Others prefer to commit once the full refactor step is done. Either approach is fine, but the granularity of your ability to revert should match the granularity of your moves. If you make ten moves and commit once, reverting requires undoing all ten. If you commit after each move, reverting is surgical. At the novice level, micro-committing is a useful training wheel because it reinforces treating each move as a discrete unit.

---

## Produce the artifact

The artifact for this lesson is a **refactor log** — a written record of the structural moves you made after reaching green on a small feature. The log demonstrates that you made moves one at a time, re-ran after each, and never went red without reverting.

The format is a fenced block repeated once per move:

```
Refactor Log — <feature name>

Starting state: all N tests green.

---
Move 1
  Smell:   <what structural problem you saw>
  Move:    <what you did — extract function, rename, etc.>
  Suite:   GREEN  (N tests, 0 failures)
  Notes:   <anything worth remembering — why the smell mattered, what name you chose>

---
Move 2
  Smell:   <what structural problem you saw>
  Move:    <what you did>
  Suite:   GREEN  (N tests, 0 failures)
  Notes:   <optional>

---
Move 3
  Smell:   <what structural problem you saw>
  Move:    <what you did>
  Suite:   RED  (N tests, 1 failure — <test name>)
  Action:  Reverted move. Identified that extracting <X> silently changed the return
           value in the edge case where <Y>. Left smell unaddressed for now.
  Suite after revert: GREEN  (N tests, 0 failures)

---
Move 4
  Smell:   <different smell>
  Move:    <what you did>
  Suite:   GREEN  (N tests, 0 failures)
  Notes:   <optional>

---
Final state: all N tests green. Structure improved. No behavior changed.
```

A few things this format forces:

- You record the suite result after every single move. If you skipped a re-run, the log exposes the gap.
- You record red results too. Red results followed by a revert and a note are evidence that you used the discipline correctly — you did not try to fix forward, you retreated and preserved the green.
- You write down what the smell was, not just what you did. This builds the vocabulary for recognizing structural debt.

When you first practice this, the log might have two or three moves. Over time, as you get faster at spotting smells, it might have eight or ten moves for a single feature. Both are fine. What you are training is the habit of small moves and continuous verification.

---

## Pitfalls

**Pitfall 1: Refactoring while red — "I'll clean it up on the way to green."**
The tell: you are in the middle of a red-green cycle and you notice something structurally ugly in the code you are about to write, so you fix it before finishing the feature.
Fix: Stop. The structure hat goes on only when the suite is fully green. Write a note about the smell so you do not forget it. Make the test pass first, even if the passing code is ugly. Then switch hats and clean.

**Pitfall 2: Bundling multiple moves before re-running — "I'll do these three things and then check."**
The tell: you make several structural changes — extract a function, rename two variables, remove a duplication — and only then run the suite. It goes red. You now spend twenty minutes figuring out which of the three moves caused the failure.
Fix: Enforce the one-move-one-run discipline mechanically. Finish a move, go straight to the run command before doing anything else. If this feels tediously slow, remember that one twenty-minute debugging session because you bundled moves costs more time than a hundred individual re-runs.

**Pitfall 3: Sneaking a behavior change into a "refactor" — "It's basically the same thing."**
The tell: during the refactor step you add an early return for a case the tests do not cover, or you change an `<=` to `<` because it looks equivalent, or you add a null guard "just to be safe." The suite stays green because your tests do not cover the changed case — but the behavior is different.
Fix: If you find yourself changing logic rather than structure, stop and ask: "Does this change what the code does, or only how it does it?" If there is any doubt, write a new test first. Put on the behavior hat explicitly. Prove the change is needed. Then make it.

**Pitfall 4: Skipping refactor under deadline pressure — "We'll clean it up later."**
The tell: the feature is green, the sprint is closing, and the refactor step gets dropped because it feels optional. This happens once, then twice, then it is the default behavior. Six months later the codebase is a maze.
Fix: Budget the refactor step. It does not have to be long — a few minutes of extracting and renaming can dramatically improve the next hour of work. "Later" in a codebase almost never arrives. The only moment you are guaranteed to have is now, while the context is fresh and the tests are green.

**Pitfall 5: Refactoring tests and production code simultaneously — "I'm cleaning up the whole thing."**
The tell: you notice that a test name is confusing, and a variable in the production code is confusingly named, and you rename both at the same time. The suite goes red. You cannot tell if the red came from the test change, the production change, or an interaction between them.
Fix: Treat test code and production code as two separate subjects. Refactor one, re-run, confirm green. Then refactor the other, re-run, confirm green. This matters especially because a test change that accidentally alters an expectation — not just the name but the assertion — will give you a red that looks like a production code problem.

**Pitfall 6: Mistaking every extraction for an improvement — "I'll just name this."**
The tell: you spend more time naming intermediate variables and extracted functions than writing logic, and the code ends up as a chain of three-line functions that each delegate to another three-line function.
Fix: The question to ask before extracting is: "Does naming this thing help a future reader understand something they would not otherwise understand?" If the answer is no — if the expression is already clear at the call site — leave it inline. Refactoring is not about maximizing the number of named things. It is about making the code's intent as readable as possible with the least structural overhead.

---

## Terms used

- **Refactoring** — Changing the internal structure of code without changing its observable behavior. Not adding features, not fixing bugs — solely improving how the code is organized or named while the outputs for every input remain identical.

- **Behavior-preserving change** — A modification to code where, for every possible input, the output and side effects remain the same as before. Refactoring is, by definition, behavior-preserving. If a change alters any observable output, it is a behavior change, not a refactor.

- **Green bar** — The state in which all tests in the suite are passing. In most test runners this is displayed as a green indicator. "On green" means every test is currently passing. The green bar is the precondition required before beginning the refactor step.

- **Rule of three** — A heuristic for deciding when to extract duplicated logic: when the same logic appears a third time, extract it. The first occurrence you write it. The second you tolerate it. The third you refactor.

- **Extract function** — A refactoring move in which a block of code is lifted out of its current location and placed into a separately named function, with the original location replaced by a call to that function. The behavior is identical; the structure now has a name for what that block does.

- **Duplication** — Two or more places in a codebase that contain identical or near-identical logic or values. Duplication is a structural smell because a future change to the logic must be made in multiple places, and it is easy to miss one.

- **Regression net** — The collection of tests that exist to catch any unintended behavioral change introduced by future modifications. The value of the regression net during refactoring is that it converts "I believe this is behavior-preserving" into a continuously verified claim.

- **Two hats (Kent Beck)** — The metaphor describing the two distinct modes of activity in TDD: the behavior hat (writing tests and minimum code to pass them) and the structure hat (refactoring). The discipline requires wearing only one hat at a time.

- **Regression** — An unintended behavioral change introduced by a modification. A test that was previously passing and now fails after a change has caught a regression.

---

## Going deeper

**Practice: the refactor kata under a frozen test suite.**
Find any small piece of code you have recently driven to green — a kata like FizzBuzz or a simple discount calculator. Freeze the test suite: do not modify a single test. Now spend twenty minutes refactoring only the production code. Use your refactor log format. Record every move. Record every suite run. When you are done, look at the log: how many moves did you make? How many times did the suite go red and force a revert? This exercise makes the discipline concrete in a way that reading about it cannot.

**Practice: start ugly on purpose.**
Deliberately write the ugliest minimal code you can to pass a test — raw literals, a single long function, names like `a` and `b`. Then refactor it to something clean, one move at a time. This exaggerates the gap between the behavior phase and the structure phase, which makes the boundary between them vivid and trains your eye for recognizing structural smells.

**Read:** Martin Fowler's *Refactoring: Improving the Design of Existing Code* is the canonical catalog of named refactoring moves. You do not need to read it cover to cover at this stage. Spend time with the introduction and the chapter on recognizing code smells. The catalog of moves is a reference you return to when you see a smell and want a name and a recipe for addressing it.

**Bridge to Rung 5 — Tests as Specification.**
Once you have the discipline of refactoring production code under a green suite, the natural next question is: what about the tests themselves? Test code also accumulates structural debt. Test names that describe implementation details, assertions scattered without pattern, setup code copied and pasted between tests — these are structural smells in the test suite. Rung 5 is about making the test file itself readable as a specification: naming tests so a reader can understand the behavioral contract from the file alone, and asserting on observable state rather than internal mechanism. The same refactoring discipline applies to test code, with one extra rule: refactor tests separately from production code, so you always know which side of the boundary caused any red.
