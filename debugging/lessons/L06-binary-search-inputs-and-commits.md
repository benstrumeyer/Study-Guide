# Lesson 6 — Binary Search Across Inputs and Commits

> **When a fault could be anywhere, don't read everywhere**: cut the search space in half, ask which half contains the bug, and repeat — the fault surfaces in logarithmic time regardless of how large the space is.

**Tier:** Intermediate  ·  **Lesson handle:** A `git bisect run` script that pins a seeded regression to its introducing commit, plus a separate input-minimization log documenting every halving step and the linear count it avoided.

---

## Intuition

Imagine you need to find a single misspelled word in an unindexed dictionary — not a word you can look up alphabetically, but a word that contains a typo buried somewhere in the interior of the definition. You have two strategies.

The first strategy: start at page one and read every entry until you find the bad one. If the dictionary has a thousand pages, you might get lucky and find it on page two, or you might slog all the way to page nine hundred and ninety-eight. On average you read half the book. That is linear search.

The second strategy: open the dictionary to the exact middle. Scan the entries on that page. Does the typo appear here or somewhere in what you just read? No — so the typo is in the second half. Close the first half entirely. Now open the second half to its own middle. Does the typo appear here or somewhere before this page? Still no — so it's in the last quarter. You keep halving. A thousand-page dictionary takes at most ten openings. That is binary search.

The elegant and almost shocking fact is that the second strategy does not care how large the book is. Double the dictionary to two thousand pages and you only need eleven openings. Double it again and you need twelve. The work grows with the logarithm of the space, not with the space itself. You can bisect a million-commit repository in about twenty steps.

Now transpose this to debugging. A fault has an address somewhere in a large search space. That space might be the set of all possible inputs to your function — what values cause it to explode? It might be the timeline of commits to your repository — which change broke this behavior? It might be the layered architecture of your system — which layer contains the defect? In all three cases the same instinct applies: do not read everything. Partition the space. Ask: does the fault live in this half or the other? Discard the half that does not contain it. Halve again.

Think of it as the twenty-questions game. You can identify any one of a million things in at most twenty yes-or-no questions, as long as each question reliably cuts the remaining possibilities in half. The power is entirely in the quality of the signal — the yes or no — not in any prior understanding of the problem. You do not need to know why the bug exists in order to locate it. You only need a reliable oracle that tells you "bug present" or "bug absent" for any midpoint you choose.

---

## What's actually happening

### The three axes of bisection

Bisection applies along three distinct axes in debugging work. They share the same logical structure — partition, test midpoint, discard failing half — but they operate on different materials.

**Axis 1: Inputs.** Given a piece of code that misbehaves on some inputs and works on others, you want the smallest input that still triggers the failure. This is the minimal reproducing case from Rung 3, but arrived at through deliberate halving rather than intuition.

**Axis 2: Time (commits).** Given a repository where something worked at some point in the past and now does not, you want the exact commit that introduced the regression. `git bisect` is the formalization of this idea.

**Axis 3: Layers.** Given a system with multiple layers — client and server, application and dependency, code and configuration and environment — you want to know which layer contains the fault. You bisect by disabling layers, substituting stubs, or switching components one side at a time.

All three axes reward the same discipline: resist the urge to start reading code. Start by cutting.

---

### Axis 1 in depth: shrinking inputs

Suppose your HTTP request handler crashes when it receives a certain JSON payload. The payload your customer sent was six hundred fields long. You do not want to read every field looking for the offending one; you want to find the minimal subset of fields that still crashes the handler.

The process is mechanical:

Take the full failing input. Split it in half — fields 1 through 300 and fields 301 through 600. Try each half alone. Does the crash appear with the first half? If yes, discard the second half and work with the first. If no, discard the first half and work with the second. If the crash requires both halves together (the fault is an interaction), you'll discover that too — neither half alone crashes, which tells you the fault is a conjunction, and you now need a different strategy (interleave rather than partition, or hold one half fixed while shrinking the other).

After one step you have at most 300 fields. After two steps, at most 150. After ten steps, at most one or two fields. You've gone from "somewhere in 600 fields" to "exactly field X" without reading 599 field definitions.

This works for more than JSON fields. It works for:

- **Configuration files.** Comment out half the config stanzas. Does the fault persist? If yes, the bug is in the remaining half.
- **Pipeline stages.** You have a twelve-step data transformation. Comment out the last six. Does the output corruption appear? If no, the bug is in those six; bisect them.
- **Feature flags.** You enabled thirty flags in staging. Turn off fifteen. Still broken? The bug is in the fifteen that remain on.
- **Database migrations.** You ran twenty migrations on a branch. Roll back to the midpoint. Is the schema broken at that point?
- **Test suites.** A test that only fails when the full suite runs (a Rung 7 topic, but the localization strategy is Rung 6): run the first half of the suite, then the specific test. Does it fail? If yes, the ordering culprit is in the first half.

The key requirement for input bisection is a reliable binary signal. You need to be able to look at any candidate input and say definitively: this input triggers the fault, or it does not. If your signal is noisy — if the same input sometimes crashes and sometimes does not — bisection will give you wrong answers. That is a Rung 7 problem.

---

### Axis 2 in depth: git bisect

`git bisect` is binary search through the commit graph. You tell it one commit where the behavior was correct (the "good" commit) and one commit where the behavior is broken (the "bad" commit). Git checks out the commit halfway between those two points on the ancestry path. You test, tell git whether that midpoint is good or bad, and git checks out the next midpoint. The process terminates in `log₂(n)` steps, where `n` is the number of commits between the good and bad boundaries.

The basic ceremony:

```
git bisect start
git bisect bad                  # current HEAD is broken
git bisect good v2.3.0          # this tag was known-working
```

Git now checks out a commit in the middle of that range. You test. Then:

```
git bisect good    # if this commit is fine
# or
git bisect bad     # if this commit is broken
```

Git checks out the next midpoint. You test again. After however many rounds `log₂(n)` mandates, git prints something like:

```
abc1234 is the first bad commit
```

Then you run `git bisect reset` to return HEAD to where you started.

**What "good/bad" means.** The boundary needs to be monotonic: there should be a point in history before which the behavior was correct and after which it is broken. This is the typical shape of a regression. The bad behavior did not exist, then a commit introduced it, and it has been present since. If the bug exists at commit A, disappears at commit B later in time, and reappears at commit C even later, bisect will give you confusing results — that is a non-monotonic pattern, and you need a different strategy (or you need to bisect for the reappearance separately from the disappearance).

**What "clean signal" means.** Every time you test a midpoint commit, the result has to be reliable. If your test is flaky — sometimes passing, sometimes failing — you will mislabel some midpoints, git will bisect in the wrong direction, and the commit it names at the end will be wrong. This is the reason bisection is introduced at Rung 6 but flaky tests are Rung 7: you need the tools of Rung 7 to make a bisect-worthy signal out of an intermittent failure.

**Skipping untestable commits.** Sometimes a midpoint commit is not testable — the build is broken at that point, or the test environment is in a state you can't exercise. You can tell git to skip it:

```
git bisect skip
```

Git will choose a different nearby midpoint. It can handle a small number of skips, though it may not be able to give a single definitive commit if too many are skipped — it will instead give you a small set of candidates.

---

### Axis 2 automation: git bisect run

Manual bisect requires you to be present for each midpoint test. If you have a test script that can be run at any commit and exits with the correct code — zero for good, non-zero for bad — you can automate the entire bisection:

```
git bisect start
git bisect bad HEAD
git bisect good v2.3.0
git bisect run ./test-regression.sh
```

Git will check out each midpoint commit, execute `./test-regression.sh`, read the exit code, and continue automatically until the first bad commit is found. You run one command and come back to a verdict.

The exit-code convention is important: `0` means good (the bug is absent), any non-zero exit code means bad (the bug is present). Exit code `125` has special meaning — it tells git to skip this commit rather than mark it good or bad. You use `125` when the test couldn't run at all (build failure, missing dependency) rather than when the bug was absent.

The test script that drives `git bisect run` is exactly the minimal reproducing case from Rung 3. If you invested in a clean repro earlier in your investigation, you get automation for free: the repro becomes the oracle. This is one of the most direct returns on the Rung 3 investment.

A minimal `git bisect run` script might look like:

```bash
#!/usr/bin/env bash
set -e

# Build (exit non-zero if build fails, which git will treat as bad —
# use 'exit 125' if you want to skip instead)
npm run build 2>/dev/null || exit 125

# Run the specific failing scenario
node reproduce-regression.js
# Script exits 0 if behavior is correct, non-zero if broken
```

The `set -e` causes the script to exit on any unhandled error. The `exit 125` on build failure tells git to skip untestable commits rather than mark them bad.

```mermaid
sequenceDiagram
    participant Dev
    participant Git as git bisect
    participant Script as bisect-test.sh

    Dev->>Git: git bisect run ./bisect-test.sh
    loop each midpoint commit
        Git->>Git: checkout commit at midpoint
        Git->>Script: run script
        Script->>Script: build and reproduce failure
        Script-->>Git: exit code 0, 1, or 125
        Git->>Git: mark commit good, bad, or skip
    end
    Git-->>Dev: report first bad commit
```

*`git bisect run` turns the manual good/bad ceremony into an unattended protocol between git and your reproduction script.*

---

### Axis 3 in depth: bisecting across layers

When a fault manifests in a system with distinct layers — client talks to server, server queries a database, database runs behind a cache — the same divide-and-conquer logic applies. You don't read all the code in all the layers. You cut the stack in half and determine which half contains the fault.

**Front-end vs. back-end.** Your UI is showing wrong data. Is the data wrong because the front-end is transforming it incorrectly, or is the back-end sending wrong data in the first place? One test: inspect the raw API response in the network tab or with `curl`. If the response contains the wrong value, the bug is in the back-end. If the response is correct and the UI displays something different, the bug is in the front-end. One observation, two candidates eliminated.

**Application vs. dependency.** Your application depends on a library. Behavior changed after a library upgrade. Is the bug in how your code calls the library, or in the library itself? Pin the library version back to the previous version. Does the bug disappear? If yes, the fault is in the library or in the interaction between the upgraded library and your usage. Now you can bisect within that smaller space.

**Code vs. configuration vs. environment.** A service that worked in staging fails in production. Before reading a line of code, check: is the configuration identical? Is the environment identical (OS version, dependency versions, secrets, feature flags)? Systematically equalize one variable at a time. The moment the staging environment reproduces the production failure, you've localized the fault to whatever you just changed.

The instinct in all three cases is the same: name the two halves explicitly before testing anything. "The fault is either in layer A or layer B." Then design the cheapest observation that tells you which.

---

### Why bisection beats linear inspection

The comparison is stark. Suppose you have a repository with five hundred commits between the last known-good release and the current broken HEAD. A developer who reads commits linearly, starting from the most recent, inspects an average of 250 commits before finding the culprit — assuming the culprit is randomly distributed. With bisection, finding the culprit takes at most nine steps (log₂(500) ≈ 9). That is roughly a 28-to-1 reduction in work.

More importantly, bisection is indifferent to space size. If the repository had ten thousand commits instead of five hundred, linear inspection would require on average five thousand reads. Bisection would require at most fourteen steps. The space grew twenty times larger; the work grew by five steps. This asymmetry is the reason bisection is not just a convenience — it changes the character of the problem from "reading comprehension at scale" into "asking yes-or-no questions."

Bisection is also indifferent to understanding. To bisect, you do not need to understand what any particular commit did. You do not need to understand the architecture of the system. You do not need to know why the bug exists. You need only a working oracle — a test that reliably tells you whether the bug is present. The bisect strategy delegates all the cognitive work to that oracle and replaces comprehension with repetition.

This property is liberating when you are debugging unfamiliar code, or when a codebase is too large to hold in working memory. You may have no idea why the bug exists; you can still find exactly which commit introduced it in logarithmic time. Once you have the introducing commit, the problem becomes much smaller: you read that one commit's diff, which is almost always far shorter than five hundred commits of code.

---

### Prerequisites: what bisection requires

Binary search is not universally applicable. Two prerequisites must hold.

**A reliable repro.** You must be able to test any midpoint and get a correct answer. If you cannot reproduce the failure at all, you cannot test midpoints. If the repro is intermittent, your midpoint tests will sometimes give wrong answers. Bisection requires the foundation from Rung 3: a minimal, deterministic reproducing case.

**A clean binary signal.** The oracle must be binary — present or absent, pass or fail — with no ambiguity. Edge cases that complicate this:

- The failure manifests only sometimes (intermittent): wrong signal, wrong bisect. Rung 7 territory.
- The failure requires external state (a database in a particular condition): if the external state differs between midpoint tests, your results are not comparable.
- The "good" commit is not actually known-good: if your good boundary is wrong, bisect will find the "first bad commit" relative to a bad baseline, which is meaningless.
- The bug is non-monotonic (it comes and goes across commits due to partial fixes, reverts, and re-introductions): bisect will not converge cleanly.

In practice, most regressions are monotonic and most test suites are deterministic enough for bisection to work. The prerequisites are the guard: before starting a bisect, verify that your repro passes deterministically on a known-good commit and fails deterministically on the known-bad commit.

---

## The workflow (copy this)

1. **Confirm the repro and the signal.** Run your test on a commit you believe is good. Confirm it passes. Run it on the current bad HEAD. Confirm it fails. If either check surprises you, fix the repro before proceeding.

2. **Choose the axis.** What are you searching across?
   - An input space (fields, configuration, pipeline stages) → input bisection
   - The commit history (a regression appeared sometime in the past) → `git bisect`
   - System layers (front vs. back, app vs. dep, code vs. config) → layer bisection

3. **Define the bounds explicitly.** For input bisection: the full failing input and the empty/minimal passing input. For git bisect: the SHA or tag of the known-good commit and the current HEAD. For layer bisection: the two layers you're partitioning at this step.

4. **Mark the bounds.** For git bisect:
   ```
   git bisect start
   git bisect bad HEAD
   git bisect good <known-good-sha-or-tag>
   ```
   For input bisection: write down or comment out exactly which half you are testing.

5. **Test the midpoint.** Run the oracle on whatever git checked out, or on the half-input, or by querying only the target layer. Record: pass or fail.

6. **Narrow and repeat.** Tell git the result (`git bisect good` or `git bisect bad`). For input bisection, write down which half you're discarding and what the new bounds are. Repeat from step 5.

7. **Automate if the steps are many.** If you have more than five or six steps ahead of you, and if the oracle can run unattended, write the `git bisect run` script now. You'll recoup the time in the first run.

8. **Document the halving log.** Record: starting bounds, total commits or input size, steps taken, final midpoint. This both communicates your finding and lets you verify the arithmetic — if git says the introducing commit is at position 47 out of 200 commits, the log should show roughly eight steps.

9. **Reset and inspect.** For git bisect: `git bisect reset`. Then read the diff of the introducing commit:
   ```
   git show <first-bad-commit>
   ```
   The diff is your new, tightly scoped search target. For input bisection: your minimal case is now your regression test.

10. **Write the regression test.** Before fixing anything, capture the minimal repro as a test that fails on the current code. This converts the investigation into a permanent guard against recurrence.

---

## Produce the artifact

### Part A: git bisect run script template

Save this as `bisect-test.sh` in your project root (or a `scripts/` folder). Make it executable with `chmod +x bisect-test.sh`.

```bash
#!/usr/bin/env bash
# bisect-test.sh — oracle for git bisect run
#
# Exit codes:
#   0    = this commit is GOOD (bug absent)
#   1    = this commit is BAD (bug present)
#   125  = skip this commit (untestable — build failed, etc.)
#
# Usage:
#   git bisect start
#   git bisect bad HEAD
#   git bisect good <known-good-sha-or-tag>
#   git bisect run ./bisect-test.sh

set -e

# ── 1. Build step ──────────────────────────────────────────────────────────────
# If the build fails at this commit, skip rather than mark bad.
# Adjust the build command for your project.
if ! npm run build --silent 2>/dev/null; then
  echo "[bisect] build failed — skipping this commit"
  exit 125
fi

# ── 2. Reproduce the failure ───────────────────────────────────────────────────
# Replace this block with the specific scenario that exhibits the regression.
# The script must exit 0 if the scenario passes (bug absent),
# non-zero if the scenario fails (bug present).
#
# Examples:
#   node scripts/reproduce.js           # custom repro script
#   npm test -- --grep "regression case" --silent
#   python -m pytest tests/test_regression.py -q

npm test -- --testPathPattern="regression/L06" --silent

# If you reach here without error, the test passed: this commit is good.
exit 0
```

Run the bisect:

```
git bisect start
git bisect bad HEAD
git bisect good v2.3.0          # replace with your known-good tag or SHA
git bisect run ./bisect-test.sh
```

When done:

```
git bisect reset                 # returns HEAD to where you were
git show <first-bad-commit>      # inspect the diff
```

---

### Part B: Input-minimization log template

Keep this as a running note during any input-bisection session. Paste into a comment, a Slack thread, or your investigation doc.

```
INPUT MINIMIZATION LOG
======================
Date: ___________
Bug: ___________
Original input size: _____ fields / lines / bytes
Final minimal input size: _____ fields / lines / bytes
Linear searches avoided: _____ (original_size / 2, approx)

HALVING STEPS
─────────────
Step 1
  Tested: fields 1–300
  Result: [PASS / FAIL]
  Discarded: fields [301–600 / 1–300] (the passing half)
  Remaining: fields [1–300 / 301–600]

Step 2
  Tested: fields [1–150 / 1–300 first half]
  Result: [PASS / FAIL]
  Discarded: _____________
  Remaining: _____________

[repeat for each step]

FINAL MINIMAL CASE
──────────────────
[Paste or describe the smallest input that still triggers the failure.]

NOTES
──────
[Interaction effects? Fields that appeared necessary but weren't?
 Any non-monotonic surprises?]
```

The "linear searches avoided" line is an explicit reminder of the leverage. If you started with six hundred fields and reached a minimal case of three fields in ten steps, you avoided roughly three hundred individual field inspections.

---

## Pitfalls

**Pitfall 1: Linear inspection when the space is partitionable**
The tell: you find yourself reading commits one by one, skimming diffs, thinking "this one looks suspicious" — without having established a good/bad boundary. You are guessing, not bisecting.
Fix: stop as soon as you notice the pattern. Ask: "Do I have a known-good point and a known-bad point?" If yes, start the bisect. If not, establish those bounds first — even if the "good" point is a release from three months ago, that gives you a bound.

**Pitfall 2: Dirty good/bad signal from intermittent failures**
The tell: you test a midpoint twice and get different results. Or bisect names a commit that — on inspection — has nothing to do with the failing behavior.
Fix: do not attempt bisection on a non-deterministic failure. The oracle must be reliable. First make the failure deterministic (Rung 7 techniques: stress loops, seeded randomness, frozen clocks), then bisect. If you bisect on a flaky signal you will waste logarithmic steps arriving at the wrong commit, and the incorrect result will feel authoritative.

**Pitfall 3: A flaky test script poisoning git bisect run**
The tell: `git bisect run` labels some midpoints inconsistently — a good commit gets labeled bad, or vice versa — because the test script occasionally fails for reasons unrelated to the regression (network timeout, port conflict, race in test teardown).
Fix: before trusting `git bisect run`, run the oracle script manually on both the known-good and known-bad commits. If it gives the correct result reliably on both, it is safe to automate. Add timeouts and retries defensively inside the script if the environment is noisy, but retry only once — retrying too many times can mask a genuine intermittent failure.

**Pitfall 4: Bisecting a non-monotonic bug**
The tell: during a manual bisect you encounter a midpoint that contradicts your expectation — a commit earlier than your current "first bad" also looks bad, or a commit later than your current "last good" also looks good. The bug was introduced, partially fixed, reintroduced, or depends on a feature flag that varied across commits.
Fix: recognize the non-monotonic pattern and stop bisecting this axis. Instead, look for the shape of the bug's history with `git log --oneline -- <relevant-file>` and read the relevant diffs directly. Bisect works cleanly only for the classic regression shape: everything before point X is fine, everything after is broken.

**Pitfall 5: Not scripting when many steps remain**
The tell: you are three manual bisect rounds in, git tells you there are thirty commits left to test, and you realize each manual step takes two minutes to build and run.
Fix: write the `git bisect run` script now. The effort to write a ten-line shell script is recovered on the first automated run. The rule of thumb: if there are more than five steps remaining and the test can run unattended, automate.

**Pitfall 6: Forgetting to reset after bisect**
The tell: after bisect finishes, you start editing files and get confused by unexpected test failures — because you are still on a detached HEAD at one of the midpoint commits, not on your working branch.
Fix: always run `git bisect reset` as the first thing after bisect terminates (whether it succeeded or you interrupted it). Make it a reflex, the same way you'd close a file handle.

---

## Terms used

- **Binary search / bisection** — An algorithm that locates a target in a sorted or ordered space by repeatedly halving the search range, requiring at most log₂(n) steps for a space of size n.

- **Bisection (debugging)** — The application of binary search to fault localization: partitioning a search space (inputs, commits, layers) at its midpoint, testing whether the fault is present in that half, and discarding the half that does not contain it.

- **git bisect** — A git subcommand that automates binary search through the commit history to find the first commit that introduced a regression. Requires a known-good commit, a known-bad commit, and a reliable test.

- **git bisect run** — The automated mode of git bisect in which git executes a provided shell script at each midpoint commit and reads the exit code to determine good/bad/skip, requiring no manual intervention per step.

- **Good/bad commit (bisect boundary)** — The two commits that define the bounds of a git bisect session: the latest known-correct commit (good) and the earliest known-broken commit (bad). Bisect searches for the first bad commit within this range.

- **Minimal reproducing case (MCVE)** — The smallest input, configuration, and code path that reliably triggers a fault, with all irrelevant elements removed. The foundation for input bisection and the oracle script for git bisect run.

- **Divide and conquer** — A general strategy for problem solving that recursively breaks a problem into smaller subproblems, solves each independently, and combines the results. Bisection is the special case where the subproblems are binary and only one branch needs to be explored.

- **Monotonic (bug)** — A regression with the property that the bug is absent in all commits before a certain point and present in all commits after. Monotonic bugs are cleanly bisectable; non-monotonic bugs (which appear, disappear, and reappear) are not.

- **Exit code** — An integer returned by a process to its parent when it terminates. By convention, `0` means success; non-zero means failure. In `git bisect run`, `0` means good, non-zero means bad, and `125` specifically means skip.

- **Exit code convention (bisect)** — The specific mapping used by `git bisect run`: the oracle script must exit `0` for a good commit (bug absent), `1–124` or `126–127` for a bad commit (bug present), and `125` for a commit that should be skipped (untestable).

- **Reproduction (repro)** — A procedure — input, steps, environment — that triggers a fault reliably. A repro is both the prerequisite for bisection and the natural oracle for a `git bisect run` script.

- **Regression** — A fault introduced by a change: behavior that was correct at some prior point and became incorrect after a specific commit or release. Most regressions are monotonic and thus bisectable.

- **Regression test** — A test written specifically to detect a regression — it fails on the broken code and passes after the fix. The minimal reproducing case naturally becomes a regression test.

- **Controlled experiment (one variable at a time)** — The discipline of changing exactly one thing between two test runs so that any difference in outcome is attributable to that one change. Each midpoint test in a bisect is a controlled experiment.

- **Falsifiable / falsification** — The property of a hypothesis that it can be proven wrong by an experiment. In bisection, each midpoint test falsifies one of the two possible locations of the fault.

- **Differential diagnosis** — Reasoning about a fault by systematically ruling out candidate causes, borrowed from medicine. Layer bisection is differential diagnosis: "is it the front-end or the back-end?" names two candidates and tests to eliminate one.

---

## Going deeper

**Read:**
The `git bisect` documentation (`git help bisect`) is short and precise. Pay particular attention to the section on `git bisect run` and the exit code conventions — the `125` skip code is easy to forget and its absence causes build failures to be treated as bad commits.

For input minimization, the general technique of hierarchical delta debugging — systematically reducing a failing input by more sophisticated partitioning than simple halving — is documented in academic form by Zeller (1999, "Yesterday, my program worked. Today, it does not. Why?") and implemented in several language-specific fuzz-reduction tools. The core idea is the same as what this lesson describes; the academic version formalizes the algorithm for interacting subsets.

**Practice:**
Seed a regression deliberately in a small project: add a wrong line to a function, commit it, make twenty more commits that do not affect that function, then run `git bisect` from the current HEAD. Observe how many steps it takes. Then write a `git bisect run` script for the same scenario. Verify that the two approaches converge on the same introducing commit.

For input minimization practice: take any JSON-consuming function you own. Construct a large input (two hundred fields, most of them irrelevant) that triggers a known edge case. Walk through the halving log template step by step. How many fields remain at the end? How many would you have read with linear inspection?

**Bridge to Rung 7:**
Bisection assumes one thing above all else: the oracle is reliable. Ask it the same question twice, get the same answer. For most regressions in most codebases, that assumption holds. But an entire class of faults — intermittent failures, race conditions, test-order dependence, time-dependent behavior — violates it. Your bisect script exits `0` at a midpoint, git marks that commit good, bisect turns left — but the actual fault was present, it just didn't manifest on that run. The result is a confidently-named wrong commit.

Rung 7 is about this exact problem: faults that won't reproduce reliably, or that change behavior when you observe them. It will give you the tools to stabilize intermittent failures enough to build a reliable oracle — stress loops to force races to surface, seedable randomness to pin nondeterministic behavior, frozen clocks to neutralize time dependence. Once you can make the signal reliable, you bring it back here: bisect with a trustworthy script and find the commit in logarithmic time.

The relationship between the two rungs is: Rung 6 is the engine; Rung 7 is the fuel refinery. Most of the time you have clean fuel and the engine runs beautifully. When the fuel is dirty, you do not discard the engine — you refine the fuel first.
