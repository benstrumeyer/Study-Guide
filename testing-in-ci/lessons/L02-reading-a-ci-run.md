# L02 — Reading a CI Run: Diagnosing Failure Without Asking

> **A CI log is a crime scene**: the last line is the chalk outline on the floor; the real clue is the wound upstream.

**Tier:** Beginner  ·  **Lesson handle:** A written diagnosis of one real failed run — the failing step, the real error line, its classification, failed-vs-errored, whether it pre-existed on the base branch, and the correct next action.

---

## Intuition

Imagine you walk into a room and find someone slumped over a desk. A paramedic rushes in, glances at the body, and says "cause of death: hitting the floor." That is obviously wrong — the floor is where they ended up, not what killed them. Every detective knows: the final resting state is not the cause. You have to work backwards to find the moment things went wrong.

A CI log works exactly the same way. When a CI run fails, the very last lines almost always say something like:

```
Error: Process completed with exit code 1
```

or

```
FAILED: 3 tests failed
```

or

```
The operation was canceled because no tests ran.
```

These lines are the chalk outline. They tell you *that* something died, not *why*. The actual cause — the specific assertion that was wrong, the missing import that crashed setup, the network call that timed out — is buried hundreds or thousands of lines above, right at the moment things first went sideways.

New developers reading CI logs almost universally make the same mistake: they read the bottom, get confused because the bottom is vague or generic, and either give up or hit "re-run." Experienced engineers do something different. They treat a CI log as a document to be navigated, not read top-to-bottom. They know where to look, what to look for, and how to classify what they find. That navigation skill — reading a run — is what this lesson builds.

The three skills in sequence are:

1. **Locate** — find the first real error, not the last summary line.
2. **Classify** — decide what *kind* of failure this is so you know where to go next.
3. **Attribute** — decide whether your change caused this, or whether it was already broken.

Once you have all three, you know your next action. Before you have all three, any action you take is a guess.

```mermaid
flowchart TD
  A["Failed CI run"] --> B["Find failing step"]
  B --> C["Locate first error<br/>(not the summary line)"]
  C --> D{"Code ran at all?"}
  D -->|"No"| E["Compile / install failure"]
  D -->|"Crashed / timed out"| I["Infrastructure error"]
  D -->|"Yes"| F{"Assertion compared<br/>expected vs actual?"}
  F -->|"Yes"| G["Failed test<br/>(logic problem)"]
  F -->|"No"| H["Errored test<br/>(plumbing problem)"]
  E --> J["Check base branch"]
  G --> J
  H --> J
  I --> J
  J --> K{"Already red on base?"}
  K -->|"Yes"| L["Pre-existing failure<br/>note it, don't self-blame"]
  K -->|"No"| M["Your change is the cause<br/>investigate that path"]
```
*Locate, classify, then attribute — the procedure for turning a wall of log output into a next action.*

---

## What's Actually Happening

### Skill One: Locating the Real Failure

A CI run is a sequence of steps. In most CI systems — GitHub Actions, GitLab CI, CircleCI, Buildkite, and their family — each step is a discrete unit: install dependencies, build, run linting, run tests, maybe deploy. When any step fails, later steps are usually skipped or cancelled. The final state of the job is "failed."

The log you are staring at when you open a failed run is typically an accordion of collapsed sections, one per step. The failing step will have a red X or equivalent marker. That is the first thing to find: which step failed. Not the error message yet — just the step. "The test step failed" is already more informative than "the job failed."

Once you open that step's log, you have a potentially very long wall of text. Where is the real error? Almost never at the bottom. Here is why: most test runners print results as they go, not just at the end. When a test fails, the runner prints the failure immediately, then keeps running subsequent tests (or stops, depending on configuration). At the very end, it prints a summary: "3 tests failed." That summary is a recap, not new information.

The real information is at the first failure. Practically, you find it by:

- **Searching for keywords.** Open the step log and search (Ctrl+F or the CI UI's search) for: `Error`, `FAIL`, `AssertionError`, `TypeError`, `Cannot find module`, `ImportError`, `null`, `undefined`, `expect(`, `FAILED`. The first hit that is not inside a passing test block is your lead.
- **Looking for stack traces.** A stack trace is a multi-line block that starts with an error type and message, then shows a sequence of indented file paths and line numbers. Each line is one frame of the call stack. The top of the stack trace (the first frame) is where the error actually happened. The rest of the frames show how execution got there. Your code is somewhere in that stack — usually the first frame that points to your test file or the module under test, not a framework-internal file.
- **Ignoring "noise" lines.** Many CI steps produce verbose output: dependency resolution messages, deprecation warnings, timing lines, coverage instrumentation output. These are not errors even though they look scary. A real error has a type (`TypeError`, `AssertionError`, `ModuleNotFoundError`, `Error:`) or a test runner keyword (`FAIL`, `● Test suite failed to run`, `FAILED`).

The skill of locating the real error gets dramatically faster once you do it a few times. After a while, your eyes are trained to ignore the noise and jump to the signal.

### Skill Two: Classifying the Failure

Not all CI failures are the same. Treating them the same leads to wasted time. There are three major categories, and knowing which one you are looking at tells you immediately where to go next.

**Compile/install failure**

This is when the code never ran at all. The dependencies failed to install, the build step crashed, a required tool was not on the PATH, a type error was caught at compile time (in statically typed languages), or a syntax error was caught at parse time. The log will not show any tests running. It will show output from `npm install`, `pip install`, `cargo build`, `tsc`, or a similar tool, and that output will have an error about unresolvable packages, mismatched versions, a syntax parse error, or a missing binary.

Where this sends you: the problem is not in a test, it is in the project's dependencies, build configuration, or syntax. Check your `package.json` / `requirements.txt` / `Cargo.toml`, check whether the CI environment has the right language version, check whether you introduced a syntax error. Do not go hunting in your test assertions — the tests never ran.

**Assertion failure**

This is the most common and most meaningful category. A test ran to completion, made an assertion (a claim about what the code should have returned or done), and the assertion was false. The test runner will show you exactly which assertion failed and often what the actual versus expected values were:

```
Expected: "hello world"
Received: "Hello World"
```

This is a logic problem. Either the code is wrong, or the test's expectation is wrong (perhaps the requirement changed). Your next step is to look at the specific assertion, understand what it is checking, find the code path that produces the actual value, and figure out which one needs to change.

**Infrastructure error**

This is when the CI run failed not because of anything in your code or tests, but because of the environment it ran in. Examples: the runner ran out of memory and was killed by the OS; a network call to fetch a dependency timed out because the package registry was briefly unavailable; a port was already in use because another job was running on the same machine; the CI runner itself had a configuration problem and could not start the job. These failures look different from assertion failures: they tend to say things like `Killed`, `Connection timed out`, `SIGKILL`, `Out of memory`, `Address already in use`, or the job status is "cancelled" rather than "failed."

Where this sends you: not to your code. These are environmental. They usually resolve on a re-run, but you should note that they happened and think about whether they point to a systemic problem (a test that regularly OOMs the runner, a network dependency that should be cached, a test that opens a real port and should instead use an in-process fake).

**The spectrum is not always clean**

Real failures sometimes straddle categories. A test might fail because it opens a real network connection (which is either an infrastructure issue or a test design issue, depending on how you frame it). A compile failure might be caused by a dependency resolution problem that is itself caused by a bad version in a lockfile you touched. Classification is a thinking tool, not a filing system. Use it to ask the right questions.

### Skill Three: The Failed-vs-Errored Distinction

Within the "tests ran" world (not compile/install failures), there is an important sub-distinction that tells you what kind of problem you are solving.

**Failed** means the test ran, reached an assertion, and the assertion was false. The test did exactly what it was supposed to do — it ran, it checked, it found a discrepancy and reported it. This is a logic problem: the behavior of the code under test does not match what the test expected.

**Errored** means the test crashed before it could even make an assertion. An exception was thrown during setup, a required import was missing, a null pointer was dereferenced before the assertion line, a fixture failed to initialize. Many test runners visually distinguish these: a red dot or `F` for failed, a red `E` for errored. The message will be a raw exception with a stack trace rather than a comparison like "expected X received Y."

Why does this distinction matter? Because the fix is in a completely different place.

- A **failed** test points you to the assertion and the code path it exercises. You are looking for a logic bug.
- An **errored** test points you to the setup — the imports, the fixtures, the pre-assertion infrastructure. You are looking for a plumbing bug. The code under test may be completely fine.

Concretely: if your test says `expected 200, received 404`, that is a failed test and you look at the route handler. If your test says `NullPointerException at line 12 of TestUserService.java: userService is null`, that is an errored test and you look at why `userService` was never injected or initialized — the test infrastructure, not the business logic.

Experienced engineers read errored tests differently from failed tests. An errored test is almost never telling you that the feature is broken. It is telling you that the test itself, or its setup, has a problem.

### Skill Four: Attribution — Was It Already Broken?

Before you spend time debugging a failure, you need to ask: did my change cause this? This sounds obvious, but it is easy to skip and it wastes enormous time when skipped.

The base branch — main, master, trunk, whatever the branch your PR targets — represents the current shared state of the project. If the tests were already failing on the base branch before you touched anything, then this failure is not your fault and not your first responsibility to fix. It is a pre-existing red build.

To check: look at recent CI runs on the base branch, not on your PR branch. Most CI UIs have a view for this — a list of recent runs on main. If the most recent run on main is also red, and failing with the same test, you have found a pre-existing failure. You should note it, possibly alert the team, but do not spend your afternoon debugging something you did not break.

This matters in both directions:

- If the base branch is green and your branch is red, your change is the most likely cause. Start there.
- If the base branch is already red, your change may still have introduced an additional failure. Look carefully: is it the same test failing the same way, or are there new failures on top of the pre-existing ones?

A subtler version of this: sometimes you introduce a change that is unrelated to an existing test failure, but your change happens to touch a file that a flaky test depends on. The test then fails on your PR not because of your change but because of its own flakiness plus the coincidence of your change. Attribution requires reasoning about what you actually changed, not just noticing that the red run happened on your branch.

### Re-running: A Diagnostic, Not a Fix

At some point every developer has hit "re-run failed jobs" and watched the tests go green. It feels like a fix. It is not.

What a re-run tells you — specifically, when a job passes on re-run without any code change — is that the failure was nondeterministic. The test produces different results on the same code in the same environment. That is important information. It means you have encountered either:

- An **infrastructure flakiness** (the runner was temporarily under memory pressure, a network call to fetch a package timed out), which may be an acceptable occasional cost of using real environments, or
- A **test flakiness** (the test itself is nondeterministic — it depends on timing, global state, randomness without a fixed seed, or the order other tests ran in), which is a real problem that will keep happening.

Using a re-run as a diagnostic is legitimate: you re-run once, notice it went green, and write down "this looks nondeterministic, worth watching." That is useful information.

Using a re-run to make a red build go green so you can merge is a different thing entirely. That is called "rerun-until-green-and-ship" and it is the first symptom of a trust problem that compounds over time. If everyone on the team has learned that CI failures are probably just flakes and can be dismissed with a re-run, then CI has stopped protecting anyone. A real failure can be dismissed just as easily as a flake. The merge gate becomes ceremonial. This pattern — its detection, quarantine, and root-cause elimination — is exactly what rung 7 of this guide addresses. For now, the rule is: re-run once for information; do not make a habit of re-running until green.

---

## The Workflow (Copy This)

When you open a failed CI run, execute these steps in order. Do not skip ahead.

**Step 1: Find the failing step.**
Look at the job summary — the list of steps with pass/fail indicators. Identify which step failed. If multiple steps failed, start with the first one that failed (later ones often fail as consequences).

**Step 2: Open the failing step's log and find the first real error.**
Search the log for error-indicating keywords: `Error`, `FAIL`, `FAILED`, `Exception`, `Cannot find module`, `ImportError`, `AssertionError`. Find the first instance. Ignore the summary at the bottom of the log — that is a recap. The first error is the cause; the summary is the effect.

**Step 3: Read the stack trace if one exists.**
Identify the error type and message on the first line. Read down the stack frames until you find a frame that points to your code or your test file — that frame tells you the exact line where things went wrong. Note the file and line number.

**Step 4: Classify the failure.**
Ask: did the code build and run at all? If no — compile/install failure. Did a test run and an assertion report false? If yes — assertion failure. Did the environment crash or time out before results? If yes — infrastructure error.

**Step 5: Within "tests ran," distinguish failed vs. errored.**
Is there an assertion comparison ("expected X, got Y")? That is failed — a logic problem. Is there a raw exception before any assertion could be made? That is errored — a plumbing problem.

**Step 6: Check the base branch.**
Before assuming your change is the cause, look at recent CI runs on the target branch (main, master). Is the same test already failing there? If yes, note it and do not start debugging your change as the cause.

**Step 7: Decide your next action.**
- Compile/install failure on your change: look at your dependency changes, version constraints, syntax.
- Assertion failure on your change: look at the specific code path the failing assertion exercises.
- Errored test on your change: look at the test setup and imports, not the business logic.
- Infrastructure error: re-run once; if it goes green, make a note and move on; if it happens repeatedly, investigate the resource usage.
- Pre-existing failure on base branch: alert team, do not self-assign guilt, check whether you have introduced additional failures on top.

---

## Produce the Artifact

After completing steps 1–7 above on a real failed run, write this diagnosis document. It should take about five minutes. The discipline of writing it forces clarity; a vague diagnosis is a sign you have not yet found the real error.

```
## CI Run Diagnosis

**Run:** [link to the specific CI run]
**Branch / PR:** [branch name or PR URL]
**Date/time of run:** [timestamp]

---

### 1. Failing Step
[Which step in the job failed first? e.g., "test", "build", "lint"]

### 2. Real Error Line
[Paste the first error message — the actual error type and message, not the summary.
Include the file and line number from the stack trace if available.]

Example:
  AssertionError: expected 200, received 404
  at src/routes/users.test.ts:42

### 3. Classification
[ ] Compile/install failure — code never ran
[ ] Assertion failure — test ran and assertion was false
[ ] Infrastructure error — environment crashed or timed out
[ ] Errored test — test crashed before asserting

### 4. Failed vs. Errored (if tests ran)
[ ] Failed — assertion comparison shown ("expected X, got Y")
[ ] Errored — raw exception thrown before assertion

### 5. Base Branch Check
Did the same test fail on the base branch in a recent run?
[ ] Yes — pre-existing failure (note: [link to base branch run])
[ ] No — failure appears to be introduced by this change
[ ] Unknown — could not check

### 6. Next Action
[One sentence describing the concrete next step you will take.]

Example:
  "Look at the route handler for GET /users/:id and trace why it returns 404
   when the user fixture exists."

Or:
  "This is a pre-existing failure on main; I will flag it in the team channel
   and check whether my change added any additional failures."
```

If you cannot fill in every field, you have not yet fully located the failure. Go back to the log and keep looking.

---

## Pitfalls

**Pitfall 1: Reading only the last line**
The tell: you open a failed run, read the bottom few lines, see "3 tests failed" or "exit code 1", and immediately ask a colleague what it means or hit re-run without further investigation.
Fix: train yourself to treat the last line as a summary and nothing more. Immediately scroll up (or search) for the first error-type keyword. The bottom is where you land; the first error is where you fell.

**Pitfall 2: Treating an infrastructure flake as a code bug**
The tell: you see `Killed` or `Connection timed out` in the log, and you start bisecting your recent commits trying to find what you changed that caused the runner to die.
Fix: classify first. Infrastructure errors are caused by the environment, not the logic. The signature is different from an assertion failure — no test name, no comparison, just an OS-level or network-level signal. Re-run once. If it goes green, it was almost certainly environment noise. If it fails consistently, look at whether your change dramatically increased memory or network usage.

**Pitfall 3: Assuming your change caused a pre-existing failure**
The tell: you see a red CI run on your PR, feel immediately guilty, and start debugging a test you have never touched — a test that has been failing on main for three days.
Fix: always check the base branch before starting to debug. It takes thirty seconds and can save hours. If the same test is red on main, your change did not cause it. You may still want to fix it, but you should make that choice deliberately, not accidentally.

**Pitfall 4: Re-running until green and shipping**
The tell: the run goes red, you hit re-run, it goes green, you merge. You do this regularly. You tell yourself "it's probably just a flake."
Fix: when a re-run turns red to green with no code change, write it down. Note the test name, the date, the run links. One occurrence might be infrastructure noise. Two occurrences on the same test is a pattern. Three is a flaky test that needs to be tracked and fixed. Merging over a flake teaches the team that CI signals can be ignored — the first step toward a meaningless merge gate. Rung 7 addresses this systematically.

**Pitfall 5: Not distinguishing failed from errored**
The tell: you see a test failure, assume the logic is wrong, spend an hour reading the code path the test exercises, and find nothing wrong — because the test actually crashed in setup, before it ever tested anything.
Fix: before reading the code under test, read the error type and the stack trace carefully. If you see a `NullPointerException`, `TypeError: Cannot read properties of undefined`, `ImportError`, or a fixture setup exception at the top of the stack trace, the problem is in the test infrastructure, not the feature. Fix the plumbing first.

**Pitfall 6: Confusing "the test step failed" with "the tests failed"**
The tell: you see the test step marked red and assume individual tests are failing, when actually the test runner itself crashed during initialization (before running a single test) due to a configuration error, a missing environment variable, or a missing file.
Fix: check whether any test results are shown in the log at all. If you see zero test names, zero pass/fail counts, just a crash message from the test runner itself, that is a runner initialization failure — closer to an infrastructure or setup error than a test logic failure. The fix is in your test configuration, not your assertions.

---

## Terms Used

- **CI run:** A single execution of the pipeline triggered by a push or pull request event, consisting of ordered steps and ending in a pass/fail result.

- **Step / job:** A discrete unit of work in a CI run (install dependencies, build, lint, test). A failing step is the first thing you identify.

- **Runner:** The neutral machine on which a CI job executes. Infrastructure errors are caused by the runner environment, not your code.

- **Failed test:** A test that ran and made an assertion that turned out false. A logic problem — the code's behavior disagreed with the test's expectation.

- **Errored test:** A test that crashed before it could assert — a missing import, a null in setup, a fixture that failed to initialize. A plumbing problem, not a logic problem.

- **Compile/install failure:** A CI failure where the code did not build or dependencies did not resolve, so no tests ran at all.

- **Infrastructure error:** A CI failure caused by the environment — runner out of memory, network timeout fetching dependencies, a service hiccup — rather than by the code or tests.

- **Base branch:** The branch a change is merged into (main, master, trunk). Checking whether it is already red tells you whether a failure pre-existed your change.

- **Stack trace:** The multi-line output from an exception, showing the error type and message plus a sequence of frames indicating where execution was when the error occurred. The first frame is where things broke; working down the frames shows how execution got there.

- **Assertion:** A claim in a test that some value should equal some expectation. When an assertion is false, the test fails.

- **Merge gate:** The requirement that certain CI checks pass before a change can be merged. Reading CI accurately is what makes this gate meaningful.

- **Determinism:** The property that a test gives the same result every time for the same code. When a re-run with no code change produces a different result, the test is not deterministic.

- **Feedback loop:** The cycle from introducing a change to learning whether it broke something. The whole point of reading CI runs well is shortening and clarifying this loop.

---

## Going Deeper

**Read:**
- The documentation for your specific CI system's log viewer (GitHub Actions, GitLab CI, CircleCI, etc.) — each one has a search-within-logs feature; find it and use it.
- Your test runner's output format documentation — most runners have a flag for more or less verbose output, and some have structured output formats (JSON, XML) that make programmatic inspection easier.

**Practice:**
- Find a recently failed run in a project you work on (or a public open-source project). Without asking anyone, work through the six-step workflow and fill in the diagnosis template. Check your answer against what the PR author said in their comments.
- Deliberately introduce a failing test in a local branch (make an assertion false, then make it error by removing an import), push it, and read the resulting CI output. Notice the difference in how each failure looks.

**Bridge to rung 3 — why it passes locally but fails in CI:**
Once you can read a CI run and locate the real error, the next question is often frustrating: "But it works on my machine." Rung 3 addresses exactly this. A test can pass locally and fail in CI for a specific set of reasons: the local machine has a dependency the CI machine does not, the tests run in a different order in CI, a test depends on a real network resource that exists locally but is blocked in CI, or a test reads from a local file that never gets committed. All of these are isolation failures — the test is not truly hermetic, so its result depends on where it runs. Rung 3 teaches you how to make a suite deterministic and isolated so that "green locally" and "green in CI" mean the same thing.
