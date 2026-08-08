# Reproduce First, Always

> **A fix you can't trigger is a fix you can't verify**: turn every vague report into a minimal, reliable reproduction before you touch a single line of code.

**Tier:** Novice  ·  **Lesson handle:** A written minimal reproduction recipe (inputs, environment, steps, starting state) plus the smallest script or test that triggers the failure on demand, labeled deterministic or intermittent.

---

## Intuition

Picture a doctor running an outpatient clinic. A patient walks in and says, "My knee hurts sometimes — especially on Tuesdays, I think, but it was fine last Thursday." The doctor has two choices. She can prescribe anti-inflammatories based on that description, hope for the best, and schedule a follow-up in six weeks. Or she can ask a series of precise questions — does it hurt when you climb stairs? When you straighten the leg fully? After sitting for more than an hour? — until she can reliably reproduce the pain in the examination room. Only once she can make the knee hurt on command does she actually know what she is treating. The prescription she writes after that is grounded in evidence. The follow-up she sends the patient home with is something both of them can evaluate: "If the knee still hurts when you straighten it fully, come back."

The doctor who skips reproduction is prescribing for a symptom she has never witnessed. She might get lucky. She probably will not, because there are fifty things that can make a knee hurt, and the description "hurts sometimes" rules out almost none of them.

Debugging is identical. A bug report that says "the checkout page crashed last night for one of our users" is the same as "my knee hurts sometimes." It tells you roughly where to look and almost nothing about what you are looking at. If you open the source file and start changing things based on that description, you are prescribing anti-inflammatories for a knee you have never examined.

A chemist running experiments has the same discipline drilled in from day one: if you cannot reproduce the result under controlled conditions, you do not have a result. You have an anecdote. The first thing a chemist does when a reaction behaves unexpectedly is not change the formula — it is run the reaction again, exactly as before, to confirm that the behavior is real and stable. Only then does she start varying one input at a time.

Reproduction is the first act of controlled science applied to software. Everything that follows — forming hypotheses, running experiments, verifying a fix — depends on it. Without a reproduction, you are not debugging. You are guessing, and you are hoping, and you are wasting time.

---

## What's actually happening

### What reproduction actually means

A reproduction is not just "I saw the error too." A reproduction is the full specification of conditions that cause a failure to appear on demand. Four ingredients compose it.

**Inputs.** The specific data values, request payloads, file contents, command-line arguments, or user actions that are present when the failure occurs. Not approximate values — the actual ones, or the smallest set that preserves the failure.

**Environment.** The runtime context: language version, OS, dependency versions, network conditions, available memory, number of CPU cores, browser and browser version, timezone, locale. This is where "works on my machine" bugs live. Two machines running the same code can behave differently because their environments differ in ways neither developer thought to check.

**Starting state.** The condition of the system before the triggering action: database contents, file system layout, in-memory cache state, feature flags, session cookies, the order in which previous operations ran. Many bugs are not triggered by a specific input in isolation — they are triggered by a specific input applied to a system that is already in a particular state. A shopping cart bug that only appears after adding and removing an item, then adding again, is a starting-state bug.

**Steps.** The precise sequence of actions, in order, that reliably produces the failure. Not "do a checkout." "Add item A to cart. Apply coupon code X. Remove item A. Add item B. Click checkout." Sequence matters. Race conditions aside, most deterministic bugs are exquisitely sensitive to the exact order of operations.

When all four of those are pinned down, you can hand your recipe to another person — or another machine — and they will see the same failure. That is the test. If they cannot reproduce it from your recipe, the recipe is incomplete.

### Deterministic versus intermittent: two fundamentally different animals

Not every bug reproduces 100% of the time, and that distinction matters enormously before you commit any effort.

A **deterministic** bug appears every time you provide the same inputs, environment, starting state, and steps. Given the right recipe, it is completely reliable. The challenge with deterministic bugs is finding the recipe. Once you have it, the bug is half-solved.

An **intermittent** (or flaky) bug appears only some of the time, even when you believe all four ingredients are identical. These are structurally different. The failure is being driven by something outside your four-ingredient recipe — usually true nondeterminism in the system: a race between threads or processes, a dependency on wall-clock time or timestamps, random number generation without a fixed seed, network jitter, OS scheduling variance, or test ordering when tests leak shared state.

The diagnostic work for intermittent bugs is Rung 7 material. The important thing to settle at Rung 3 is: which kind do you have? That classification drives everything. If your bug is deterministic and you have been unable to reproduce it, the answer is that your recipe is incomplete — some input, environment factor, or starting state condition is different between "breaks" and "works." If your bug is genuinely intermittent, you need a different strategy: stress loops, seeding, time injection, and careful isolation of the nondeterministic subsystem. Trying to pin down a "missing ingredient" for a race condition will consume days that could be spent stabilizing it a different way.

The quick test: run the exact same sequence ten times without changing anything. If it fails every time, deterministic. If it fails two out of ten times, intermittent. If it fails seven out of ten times, probably intermittent but weighted heavily — look for a timing dependency rather than a data dependency.

### Turning a vague report into a recipe

Most bugs arrive as anecdotes. Someone sends a Slack message that says "the export is broken." A customer support ticket says "user reported getting a blank page after logging in." An automated alert fires saying "elevated 500 rate on /api/orders." None of these are recipes. All of them can be turned into recipes, but it takes deliberate interrogation.

The interrogation has a shape. Work backward from the symptom through the four ingredients.

**What exactly failed?** Not "it crashed" — what was the error message? What was the observed behavior versus the expected behavior? If there is a stack trace, what does it say? If there is a log line, what does it say? Pin down the actual observable failure before anything else, because "the export is broken" might mean an exception, a corrupted file, a 30-second hang, or a silent empty result — and those have very different causes.

**When did it fail?** What time? What was the system doing around that time? Is there a deploy, a cron job, a database migration, or a configuration change in that window? Time is not causation, but it is a constraint that rules things out.

**What were you doing when it failed?** Walk through the exact steps. What did you click? What did you type? What data were you operating on? Ask for the actual record ID, the actual file, the actual search query — not "a large file" but the specific file.

**Can you make it happen again?** If the person who reported the bug is available, ask them to try again while you watch, or while logging is turned up. Observation is data.

**What is different between the environment where it fails and the environment where it works?** Same version deployed everywhere? Same database? Same config? This question surfaces environment mismatches quickly.

You will not always have a human to interrogate. When the report is a crash log or a monitoring alert with no accompanying human, the same questions apply — you ask them of the logs, traces, and any available context the system recorded at the time. Rung 2 covered reading the evidence the system already gives you. Here you use that evidence as the starting point for building the recipe.

### Minimization: the most underrated step

Once you can reproduce a bug reliably, the temptation is to immediately start diagnosing it. Resist. Spend time first on minimization: systematically remove pieces of the reproduction until you have the smallest possible version that still fails.

Minimization feels like procrastination. It is actually the fastest path to a fix. Here is why.

Every piece you successfully remove from the reproduction while the bug persists is something you have proved is not necessary for the failure. That means it is probably not the cause. Every removal is a small diagnosis. By the time your reproduction is minimal, you have often ruled out large sections of the codebase as irrelevant, and the remaining code is small enough that the cause is visible.

The largest reproduction hides the cause in noise. A reproduction that requires spinning up the full application, seeding a production-like database, and walking through ten UI steps gives you so much moving machinery that the fault is buried. The minimal case — a twelve-line script, a single test function, a curl command and a database snapshot — makes the fault stand out.

Minimization also makes sharing cheap. When you discover the reproduction is small, you can paste it into a comment, a bug report, a pull request, or a question on a mailing list. Other people can run it in seconds. Small reproductions accelerate collaboration.

The mechanical technique for minimization: start removing things from the outside in. Does the failure still occur if you comment out this dependency? Does it still occur with half the input data? Does it still occur without this configuration option? Each time you remove something and the failure vanishes, you put that piece back — it was load-bearing. Each time you remove something and the failure persists, you leave it out. Repeat until nothing more can be removed.

For data-driven bugs, bisect the input: if a 10,000-row CSV triggers the failure, try the first 5,000 rows. If that still fails, try 2,500. Binary search your way down to the smallest set of rows (or the single row) that reproduces it. If the first 5,000 does not fail, try rows 5,001 through 10,000. The failing subset is in there.

For code-driven bugs in a system you can modify freely, a more aggressive approach is comment-driven minimization: comment out entire subsystems until the failure disappears, then restore the most recently commented section. You now know the failure lives somewhere in that section. Repeat recursively.

### The double payoff: regression test

When you have a minimal, reliable reproduction, you are one small step from an automated regression test. Take it.

A regression test is a test that captures a specific bug — it fails when the bug is present and passes when the bug is fixed. The minimal reproduction you just built is almost exactly that test. In most cases, you are adding a few lines of test harness around the reproduction recipe you already have: call the function, assert the expected behavior, run it with your test runner.

```javascript
// tests/cart/coupon_after_remove.test.js
test("coupon after remove-then-readd stays positive", () => {
  const cart = new Cart();
  cart.add({ id: 101, qty: 1, unitPrice: 50.0 });
  cart.remove(101);
  cart.add({ id: 101, qty: 1, unitPrice: 50.0 });
  cart.applyCoupon("SAVE10");

  expect(cart.total).toBe(45.0); // was -45.0 before the fix
});
```

*The minimal reproduction from the recipe above, wrapped in a test — it fails on the old code and locks the fix in place.*

The payoff is double. First, the regression test proves that your fix actually works — you run the test, it was failing before, it passes now. You have not just made the symptoms go away, you have demonstrated that the specific causal path is repaired. Second, the regression test prevents recurrence — if anyone ever reintroduces the same fault, the test will fail in CI before the code ships. Bugs that have regression tests almost never come back.

This is why the minimal reproduction recipe is the lesson's handle. It is not just a diagnostic tool — it is the seed of a permanent guard.

### The patience discipline

There is a psychological pull in debugging to skip reproduction and jump straight to the code. The report came in, you have a hypothesis, the likely area of code is visible in your editor right now — why spend thirty minutes building a reproduction when you could spend thirty minutes actually fixing it?

The answer is that the thirty minutes spent on reproduction is almost always faster in the end. Here is the arithmetic.

Suppose you skip reproduction and go straight to fixing. You make a change based on your hypothesis. How do you know it worked? You ask the user to try it again, or you deploy to staging and try to recreate the conditions, or you wait for another occurrence in production. Each of those feedback loops is slow and unreliable. If the bug was intermittent, you might not see it for days even if the fix is wrong. If your hypothesis was wrong, you have now changed the code in a way that obscures the real cause. The total time — change, wait, observe, change again — can stretch to days.

Suppose instead you spend thirty minutes getting a reliable reproduction, then fix the bug. The fix takes twenty minutes. You run the reproduction. It passes. You are done in fifty minutes, with high confidence, and with a regression test. The direct feedback loop — change, run, see result immediately — compresses the entire investigation.

The patience discipline is choosing the slow start that leads to a fast finish over the fast start that leads to a slow finish.

---

## The workflow (copy this)

1. **Capture the report as raw material.** Write down exactly what was reported — error message, stack trace, user description, log lines, anything the reporter provided. Do not interpret yet. Just capture.

2. **Interrogate for the four ingredients.** For each of inputs, environment, starting state, and steps, ask: do I have this pinned down precisely? For anything missing or vague, go get it — ask the reporter, pull the logs, check the monitoring.

3. **Attempt to reproduce.** Follow your current recipe exactly. If it fails on demand, move to step 4. If it does not reproduce, return to step 2 — something in the recipe is wrong or missing. Do not move forward until you have seen the failure with your own eyes.

4. **Classify deterministic or intermittent.** Run the exact same recipe five to ten times without changing anything. If it fails every run: deterministic. If it fails some runs: intermittent. Write down which it is. Intermittent bugs get a note: "intermittent, fails approximately N out of M runs."

5. **Minimize.** Starting from your full reproduction, remove as much as possible while keeping the failure. Remove configuration options, dependencies, data rows, code paths, setup steps. Each successful removal is a clue. Stop when nothing more can be removed without the failure disappearing.

6. **Write the recipe down.** Use the artifact template below. Be precise enough that someone else can follow it on a fresh machine.

7. **Capture as an automated test.** Wrap the minimal reproduction in a test function. Assert the expected (correct) behavior. Confirm the test fails before your fix. Commit the test alongside the fix.

8. **Verify the fix closes the recipe.** Run the minimal reproduction after fixing. If it passes, the bug is fixed. If it does not, the fix is incomplete or the recipe did not capture the real cause.

---

## Produce the artifact

```
## Reproduction Recipe

### Bug summary
[One sentence: what fails, what is expected.]

### Classification
[ ] Deterministic  [ ] Intermittent (failure rate: __ / __ runs)

### Environment
- Language/runtime version:
- OS / platform:
- Relevant dependency versions:
- Relevant config / feature flags:
- Any known differences between "breaks" and "works" environments:

### Starting state
[Describe the state the system must be in before the triggering steps.
E.g.: "Database contains a user with id=42 and no orders."]

### Inputs
[List the exact data values, payloads, files, or arguments.]

### Steps (in order)
1.
2.
3.
...

### Observed behavior
[Exact error message, stack trace, incorrect output, or other failure signal.]

### Expected behavior
[What should have happened instead.]

### Minimal failing test / script
[Paste the smallest code that triggers the failure, or reference the file.
If the test is committed, write the path here.]
```

Example filled-in entry for a fictional bug (for illustration only — never copy real output you have not verified):

```
## Reproduction Recipe

### Bug summary
Applying coupon code "SAVE10" after removing an item from the cart
silently applies a negative discount instead of the flat 10% off.

### Classification
[x] Deterministic  [ ] Intermittent

### Environment
- Language/runtime version: Node 20, checkout-service v3.1.2
- OS / platform: Linux (also confirmed on macOS)
- Relevant dependency versions: pricing-lib 2.4.0
- Relevant config / feature flags: ENABLE_COUPON_V2=true
- Differences between "breaks" and "works": bug absent when
  ENABLE_COUPON_V2=false (legacy path)

### Starting state
Cart is empty. User is authenticated. Coupon "SAVE10" is active and
unredeemed for this user.

### Inputs
- Item: product_id=101, qty=1, unit_price=50.00
- Coupon: "SAVE10"

### Steps (in order)
1. Add product_id=101 (qty=1) to cart.
2. Remove product_id=101 from cart.
3. Add product_id=101 (qty=1) to cart again.
4. Apply coupon "SAVE10".
5. Observe cart total.

### Observed behavior
Cart total shows -$45.00 instead of $45.00.

### Expected behavior
Cart total should be $45.00 (10% off $50.00).

### Minimal failing test / script
tests/cart/coupon_after_remove.test.js
(Added in this PR. Test fails on current main, passes after the fix.)
```

---

## Pitfalls

**Pitfall 1: Debugging without a reproduction — "I think I know what it is"**
The tell: you are reading source code and changing things based on the report without having seen the failure yourself.
Fix: stop. Go get a reproduction first, even if it takes an hour. Every minute you spend theorizing without a reproduction is a minute you might be working on the wrong problem entirely.

**Pitfall 2: "Works on my machine" — treating your local environment as the environment**
The tell: you tried the steps and the bug did not appear, so you concluded the bug is not real or is already fixed.
Fix: systematically compare your environment to the environment where the failure was observed. Language version, dependency versions, OS, config, database state. The difference is almost always in there. "Works on my machine" is not a verdict — it is a clue that an environment factor is part of the recipe.

**Pitfall 3: Fixing before reproducing**
The tell: the fix feels obvious, the code change is small, you skip the reproduction and ship it — then the same bug is reported two weeks later.
Fix: even when the fix really is obvious, take five minutes to get a minimal reproduction and write a test. The obvious fix is sometimes wrong. The test proves it is right, and it prevents the exact same failure from reappearing.

**Pitfall 4: Not capturing the reproduction as a test**
The tell: you reproduced the bug, fixed it, verified manually, and closed the ticket — without writing a test.
Fix: the reproduction you built is already most of a test. Spend the five minutes it takes to wrap it in a test function and commit it alongside the fix. Future you, and future team members, will be grateful.

**Pitfall 5: Keeping a large, complex reproduction**
The tell: your reproduction involves running the full application, importing a hundred-megabyte database dump, and clicking through seven screens.
Fix: minimize. A large reproduction hides the cause, makes sharing hard, is slow to run, and is fragile — it breaks when unrelated things change. A twelve-line test file that fails in two seconds is a better reproduction than a full-stack walkthrough in almost every case.

**Pitfall 6: Misclassifying intermittent as "can't reproduce"**
The tell: you ran the reproduction recipe twice, it did not fail, and you concluded the bug is gone or unreproducible.
Fix: run the recipe many more times — ten, twenty, a hundred with a loop. An intermittent bug that fails one in twenty runs will appear reliably if you run it enough times. Label it correctly in the recipe so you and anyone who inherits the investigation knows what they are dealing with.

---

## Terms used

- **Reproduction (repro):** The full specification of inputs, environment, starting state, and steps that cause a failure to appear. A reproduction is reliable — it produces the failure on demand every time (deterministic) or at a meaningful rate (intermittent).

- **Minimal reproducing case (MCVE):** The smallest version of a reproduction that still triggers the failure. Every element of a minimal reproduction is necessary — removing any one of them causes the failure to disappear. Sometimes called a minimal complete verifiable example, particularly in the context of filing bug reports or asking for help online.

- **Deterministic:** A failure is deterministic when it appears every time the same inputs, environment, starting state, and steps are supplied. Given the recipe, the outcome is predictable.

- **Intermittent / flaky:** A failure is intermittent when it appears only some of the time, even when the recipe is followed exactly. Intermittent failures are driven by nondeterminism in the system — races, timing, randomness, I/O variance — rather than by a fixed causal path through inputs and state.

- **Regression test:** A test that captures a specific bug. It fails when the bug is present and passes when the bug is absent. The purpose of a regression test is to prove the fix works and to prevent the exact same failure from reappearing undetected.

- **Environment:** The runtime context in which code executes: language and runtime version, OS, dependency versions, configuration, feature flags, available hardware resources, timezone, locale. Environment differences are a primary cause of "works on my machine" failures.

- **Starting state:** The condition of the system — database, filesystem, in-memory state, cache, session — before the triggering inputs and steps are applied. Many bugs require the system to be in a specific prior state before they can be triggered.

- **Symptom:** The observable signal that something went wrong — an error message, an exception, an incorrect output, a crash, unexpected behavior. The symptom is not the cause. Rung 1 covers this distinction; reproduction is the technique that lets you move from symptom to cause by controlled experiment.

- **Controlled experiment (one variable at a time):** An experiment in which exactly one thing is changed between two runs. Controlled experiments are the backbone of minimization: you remove one element of the reproduction and observe whether the failure persists or disappears. If it persists, that element was not necessary. If it disappears, it was load-bearing.

- **Nondeterminism:** Any source of variation in a system's behavior that is not determined by the inputs and starting state alone — thread scheduling, wall-clock time, random number generators without a seed, network jitter, file-system ordering. Nondeterminism is the root cause of intermittent bugs.

---

## Going deeper

### Read

The next rung in this guide — **Rung 4: The Scientific Loop — Hypothesize and Falsify** — picks up exactly where this lesson ends. Once you have a minimal, reliable reproduction, you have the ability to run controlled experiments. Rung 4 teaches you to form falsifiable hypotheses ("the bug is in the discount calculation, not the coupon lookup"), design the cheapest possible experiment to disprove them, and change exactly one variable at a time. A reproduction without a hypothesis loop is a diagnosis that stalls. A hypothesis loop without a reproduction is a guessing game. Together they form the full scientific method applied to debugging.

If you want the intellectual foundation for why "reproduce first" is so powerful, the concept of **falsifiability** from Rung 4's coverage of the scientific method will make this lesson's reasoning explicit: a fix you cannot test against a reproduction is not falsifiable, and therefore not scientific. You are working on faith, not evidence.

### Practice

Take a bug you fixed in the last month without first writing a reproduction. Go back now and write the minimal reproduction recipe for it. Can you still trigger the bug on the pre-fix codebase? If not, you learned something about how incomplete your original understanding was. If yes, write the regression test.

Take any bug report in your current backlog that is labeled "can't reproduce" or "need more info." Apply the four-ingredient interrogation: what inputs, environment, starting state, and steps are missing from the report? Draft the questions you would send to get those pieces. See how much specificity you can extract.

Deliberately minimize a reproduction you already have. Start from a working test that covers a known bug, and remove as much setup as possible while keeping the test red. Notice at what point removals start making the test pass — that boundary is diagnostic information.

### Bridge to Rung 4

With a minimal, reliable reproduction in hand, you now own a controlled environment: a small, fast, repeatable trigger for the failure. Rung 4 teaches you to exploit that environment scientifically. You will form a specific, falsifiable hypothesis about the cause — "the bug is in the price calculation when item count is zero" — and design the cheapest experiment that could prove that hypothesis wrong. The hypothesis loop is only possible because you have a reproduction. Without one, you cannot run a controlled experiment; you can only look at code and speculate. The reproduction is what turns debugging from literary criticism into laboratory science.
