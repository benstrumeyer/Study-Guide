# L08 — Root-Causing Flakiness: From Reproduce to Fix

> **Killing a flake means finding why it flakes, not lowering its failure rate.** Reproduce it on demand, name its family, then remove the nondeterminism entirely.

**Tier:** Advanced  ·  **Lesson handle:** One real flaky test reproduced deterministically (documented loop/stress/seed/ordering), its flake family classified, a fix that removes the nondeterminism, and an explanation of why it is a real fix not a band-aid.

---

## Intuition

Picture yourself behind the wheel of a car that makes an intermittent rattle somewhere in the dashboard. You hear it on the morning commute, then again three days later, then not at all for two weeks. Your mechanic asks: "Can you make it rattle right now?" You cannot. You drive the car around the block. Silence. The mechanic shrugs and sends you home.

This is exactly where most teams stop when they encounter a flaky test. The test failed in CI, someone hit re-run, it went green, the PR merged. Done — until it fails again three days later on someone else's PR, and the whole thing repeats. Nothing was fixed. The rattle is still in there.

The mechanic who actually solves the problem does something different. They put the car on a lift, attach sensors to the suspension, heat-cycle the engine, drive over a road with the right kind of bumps at the right speed. They do not hope to hear the rattle; they engineer the conditions under which it must rattle. The moment it rattles on demand, the cause is visible and the fix is verifiable.

Root-causing flakiness is that same posture applied to tests. Detection and quarantine (rung 7) keep flakiness from blocking the team. This rung kills the flake. It does so by treating "reproduce it" as the first goal, because a flake you can reproduce at will has already told you everything you need. You can see the failure message in full, you can add instrumentation, and critically you can verify that your fix actually works — by watching the reproduction harness go green.

A flake you cannot reproduce is speculation. A flake you can reproduce is a solved problem waiting to be written down.

---

## What's Actually Happening

### The flake families

Flakiness is not random. Every flaky test belongs to one of a small, finite set of families. Naming the family is half the diagnosis, because each family has a characteristic reproduction strategy and a characteristic class of real fix.

**Async timing / missing awaits.** The test kicks off an asynchronous operation — a fetch, a database write, an event emission — and then checks the result before the operation has actually completed. On a fast machine or an unloaded CI runner, the operation finishes first anyway and the test passes. On a slow runner, or when the event loop is busy, the check races ahead and finds stale state. The tell is a failure message that looks like "expected X but got undefined" or an element-not-found error in a UI test, where X is clearly the thing the async operation would have produced. The fix is always to await the actual completion signal — the promise, the callback, the event — rather than assuming the operation will be done by the time the assertion runs.

```javascript
// flaky — assertion can run before the write finishes
saveUser(user);
expect(db.users.count()).toBe(1);

// fixed — await the real completion signal
await saveUser(user);
expect(db.users.count()).toBe(1);
```

**Order dependence / leaked state.** A test silently depends on state left behind by an earlier test: a row in the database, a module-level variable mutated by the setup of test A, a temp file that test B expects to already exist. In a serial run this state is always present because test A always runs first. In a parallelized run the order varies, and now test B sometimes runs first and fails. The tell is a test that passes alone but fails in-suite, or that fails intermittently under parallelism when it never failed serially. This is the isolation defect from rung 3, now showing up intermittently as parallel scheduling varies. The fix is to make the test own its setup: create the state it needs in its own setup block, and tear it down — or isolate it in a schema or namespace — so no test can see another's residue.

**Time and timezone dependence.** The test reads the real clock — `new Date()`, `DateTime.now()`, or equivalent — and then reasons about the result in a way that only holds true at certain times. A test that checks "the event happened today" will fail if it runs at 23:59:59 and the event's timestamp was written just after midnight. A test written in one timezone will fail on a CI runner in another. The tell is failures that cluster at hour or day boundaries, or tests that pass locally (developer machine timezone) but fail on CI (UTC). The fix is to replace the real clock with a controlled one — a fake timer that you advance explicitly — so the test never reads the real wall clock.

**Unseeded randomness.** The test uses a random data generator without fixing the seed. Most seeds produce inputs that the code handles correctly. Occasionally — maybe one seed in a few thousand — the generator produces an edge case that exposes a real bug, or simply an input the assertion did not account for. The failure looks like an assertion error but with a value that seems arbitrary. The tell is that the failure message contains a value that looks like it was generated — a long random string, an unusual number — rather than a value the test explicitly constructed. The fix is to seed the random generator explicitly so the test always produces the same inputs. If the test's purpose is to explore a wide input space (a property-based test), it should log the seed on failure so you can replay it.

**Resource contention.** Under parallelism, tests compete for shared resources: a fixed TCP port, a pool of database connections, file handles, or memory. When two tests try to bind the same port at the same time, one fails. When the connection pool is exhausted, a test times out waiting for a connection. The tell is failures that only appear under parallelism — the test passes in serial, passes alone, but fails intermittently when running alongside many others. The failure message often mentions connection refused, address already in use, or timeout. The fix is to give each worker exclusive access to its own resource: a unique port assigned at startup, its own database schema, its own temp directory.

**External services.** The test makes a real network call to a real endpoint — an API, a database outside the test environment, a third-party service. That endpoint is occasionally slow, rate-limited, or simply unavailable. The tell is a failure with a network error, a timeout, or an unexpected HTTP status code that corresponds to a service state rather than a logic assertion. The fix is to replace the external dependency with a fake or stub under test control. If there is a genuine need for an integration test against the real service, it belongs in a separate suite with a different stability contract — not in a merge gate.

**UI animation and rendering races.** In browser or UI tests, the test asserts on the state of a component while it is mid-transition. An element is still animating to its final position; the spinner has not yet disappeared; the list has started re-rendering but has not finished. The assertion lands at the worst moment and sees an intermediate state. The tell is that slowing the test down — adding a pause, running on a slower machine — makes it pass more reliably, which is a strong signal the assertion timing is the issue. The real fix is to wait for a stable sentinel: a specific element visible, an animation class removed, a loading indicator gone. Not a time-based wait — an event-based one.

### The spectrum from "test is broken" to "product is broken"

There is a critical distinction in all of this. Some flaky tests have a broken test — the production code is correct but the test misstates the expected behavior, races against itself, or depends on something it should not. Others have a flaky product — the code under test contains a genuine race condition or nondeterminism that the test is correctly reporting. A flaky test in the first category needs a better test. A flaky test in the second category is reporting a real defect, and the fix belongs in the production code. Confusing these two is one of the most dangerous mistakes in flake management. When you root-cause a flake and discover the product code is genuinely racy, do not fix the test — file a bug, escalate the severity, and treat the flaky test as a detector you want to keep running.

The way to tell the difference: after you reproduce the flake, ask "is the test's expected behavior actually correct?" If the test says the spinner should be gone after a click and the spinner is sometimes still there in production because the loading logic is genuinely racy — that is a product bug. If the test says the spinner should be gone but it checks before the dismiss animation has run — that is a test bug.

### Why detection and quarantine are not enough

Rung 7 taught you to detect flakes systematically and quarantine them so they stop blocking merges. Quarantine is a holding pen, not a morgue. A quarantined flake still runs, still consumes time, still signals noise that must be filtered. If the team quarantines flakes and never kills them, the quarantine grows. At some scale, the quarantined suite becomes its own problem — slow, hard to read, full of tests nobody trusts. Root-causing is how quarantine stays a temporary station rather than a permanent graveyard.

---

## The Workflow (copy this)

This is the sequence that converts a flake report into a verified fix.

**Step 1: Classify the family from the failure symptoms.**

Read the failure message carefully. Do not skim it. The message, the stack trace, and the assertion are clues to the family. Write down your hypothesis — "this looks like an async timing flake because the assertion is getting undefined where the async fetch would have put a value."

Cross-reference: Did the failure only appear under parallelism? → contention or order dependence. Does it cluster at certain times of day? → time/timezone. Does the failure value look randomly generated? → unseeded randomness. Is it a network error? → external service. Is it an element-not-found in a UI test? → rendering race or async timing.

**Step 2: Reproduce it deterministically.**

This is the hardest and most important step. The goal is to make the test fail every time (or at least reliably, say eight out of ten runs) rather than one time in fifty. You have several tools:

- *Tight loop.* Run the test alone in a loop — a hundred, five hundred, a thousand times without stopping. Many flakes that fail one-in-fifty will fail within two hundred runs. If your test runner supports a repeat flag, use it. If not, a shell loop works fine.

- *CPU and memory stress.* Many timing flakes only manifest when the system is under load, because async operations take longer when the event loop or OS scheduler is busy. Run the loop while also running a CPU-heavy process in parallel. This artificially widens the timing window and makes async races much more likely to lose.

- *Vary the seed.* For randomness flakes, run the test across a range of seeds until you find one that fails. Log the failing seed prominently. Then add it to your reproduction command so the failure is exactly reproducible.

- *Vary the execution order.* For order-dependence flakes, run the failing test with different tests before it. Most test runners have a flag to randomize execution order. Run it in random order a hundred times; you will see the pattern of "fails when test X preceded it."

You know you have succeeded at reproduction when you can write a single command that makes the test fail on demand, consistently, on your machine and on a fresh CI run.

**Step 3: Instrument to identify the exact nondeterminism.**

With the test failing reliably, add logging at the points where timing or state is in question. Print the value of the variable the assertion is checking immediately before the assertion. Print the timestamp or sequence number that separates a "before" state from an "after" state. If it is a port conflict, log the port and the PID holding it. This is normal debugging; the only difference is that you can now trigger the failure at will rather than waiting for chance.

**Step 4: Identify the minimal nondeterminism.**

What is the one thing that differs between a passing run and a failing run? Write it down precisely. "The fetch resolves after the assertion fires." "The database row from test A is still present when test B runs." "The clock reads 00:00:02 January 1st rather than 23:59:59 December 31st." Naming it precisely is what makes the next step obvious.

**Step 5: Remove the nondeterminism — not lower it.**

Apply the real fix for the identified family (see the family descriptions above). This is the moment the distinction between a fix and a band-aid matters most.

A band-aid lowers the failure rate. A longer sleep makes the async race less likely to fire because you are giving the operation more time to complete. A retry makes the test pass on the second attempt. Neither of these removes the nondeterminism. The test is now slower, or noisier, and will fail again on a day when the runner is slow enough.

A real fix removes the nondeterminism. Awaiting the actual completion signal means the assertion cannot run until the operation is done — the race is structurally impossible, not merely unlikely. Seeding the randomness means the test always generates the same input — there is no longer a universe of inputs that might fail. Controlling the clock means the test never reads the real wall clock — January 1st at midnight is just a number you supplied. Isolating shared state means the test never sees another test's residue — there is nothing to leak.

The standard to aim for: after your fix, running the reproduction harness — the tight loop, the stress run, the varied seeds, the randomized order — should produce consistent green. Not mostly green. Green. If you still see an occasional failure under the reproduction harness, the fix is incomplete.

**Step 6: Verify by re-running the reproduction harness.**

Run the exact reproduction command that was making the test fail before your fix. Run it for the same number of iterations. If it passes cleanly, the fix is real. Document what the reproduction command was, what the failure was, what the fix was, and why the fix removes the nondeterminism rather than lowers its rate. This is the artifact this lesson is building toward.

**Step 7: Move the test back out of quarantine.**

A fixed test belongs in the main suite. Update the quarantine configuration, remove the skip marker or tag, and let it run on the next build. If the flake detection system flags it again — now you have a new data point, possibly indicating an incomplete fix or a different triggering condition than the one you found.

---

## Produce the Artifact

The root-cause record below is the deliverable this lesson produces. Fill it in for a real flaky test. It should be reviewable by a teammate who was not present, sufficiently detailed that they can verify the fix, and honest about the band-aids that were tried and rejected.

```
## Flake Root-Cause Record

**Test:** <full test name or ID>
**Suite / file:** <file path>
**Quarantine date:** <date>
**Owner:** <person responsible for this record>

---

### 1. Observed failure

Paste the full failure message and stack trace from the CI run that triggered quarantine.
Include the run ID or URL if available.

---

### 2. Family classification

[ ] Async timing / missing await
[ ] Order dependence / leaked state
[ ] Time / timezone dependence
[ ] Unseeded randomness
[ ] Resource contention
[ ] External service
[ ] UI animation / rendering race
[ ] Other: ___________

**Reasoning:** (one paragraph explaining which symptoms pointed to this family)

---

### 3. Reproduction command

The exact command that made the test fail on demand:

    <command here>

**Environment notes:** (did you need CPU stress? a specific seed? a specific test order?)

**Failure rate under reproduction:** (e.g., "failed 47 of 100 runs before fix")

---

### 4. Exact nondeterminism

One sentence naming the precise thing that differs between a passing and failing run:

    "The __________ [resolves / occurs / reads / exists] [before/after] __________ [fires / checks / runs]."

---

### 5. Fix applied

**Change description:** (what code changed, in plain English)

**Why this removes the nondeterminism, not just lowers it:**
(Explain the structural reason the race / randomness / state leak is now impossible.
If you are claiming "it is now impossible," say exactly why.)

---

### 6. Band-aids considered and rejected

List any sleeps, retries, or timing-padding you considered but did not apply, and why
each of them would have been insufficient.

---

### 7. Verification

Re-run the reproduction command after the fix.

**Result:** (e.g., "0 failures in 200 runs under CPU stress")

**Additional evidence:** (e.g., "also ran randomized order 50 times: all green")

---

### 8. Flaky product or flaky test?

State explicitly: is this a test bug or a production code bug?
If it is a production code bug, link the follow-up issue here.

---

**Resolved date:** <date>
**Removed from quarantine:** [ ] yes  [ ] no (explain)
```

---

## Pitfalls

**Pitfall 1: Sprinkling a longer sleep — "The tell:" and "Fix:"**

The tell: the fix comment says "wait a bit longer for the async operation." The test runtime increased by several hundred milliseconds. The test still fails occasionally in the CI run that was deemed "slow." A sleep does not await completion; it bets that completion happens within the window. On a loaded runner, that bet loses. Fix: replace every `sleep(N)` that guards an async operation with an await of the actual completion event, promise, or observable state change. If you genuinely cannot observe completion — there is no signal, only a side effect — that is a design smell in the production code, and the right answer is to add an observable completion signal rather than guess at a duration.

**Pitfall 2: Retrying instead of reproducing**

The tell: the team's standard response to a flake is to add a retry decorator (`@retry(3)`) and mark the ticket resolved. The test is still quarantined. The underlying failure still happens in production occasionally because the product race is still there. Fix: retries are a harm-reduction tool for irreducible environmental noise — a cloud service with occasional blips, a flaky network call in an integration test that cannot be stubbed. They are not a substitute for root-causing. A retry on a test that is failing due to a real race condition is suppressing a bug report. Treat retries as a reason to escalate investigation, not close it.

**Pitfall 3: Fixing without reproducing first**

The tell: an engineer reads the test, guesses the cause, patches something that looks plausible, sees the test pass a few times, merges. Two weeks later the flake is back, possibly in a slightly different form. Fix: never apply a fix without a reproduction harness that was failing before the fix. Without it, you cannot verify the fix did anything. The tight loop is not bureaucracy; it is the only way to tell whether you solved the problem or just got lucky on five consecutive runs.

**Pitfall 4: Blaming "CI is just flaky" generically**

The tell: the failure is classified as "infrastructure flake" or "CI environment issue" without further investigation. The test is retried to green and the investigation stops. Fix: "the CI environment is flaky" is occasionally true — a runner runs out of disk, a third-party service has a degraded period, the package registry times out. But it is far more often used as an escape hatch to avoid root-causing. The discipline is to ask what specifically in the environment caused the failure. If the answer is "unknown," that means "not yet investigated," not "uninvestigable." Treat generic infrastructure blame as a hypothesis to falsify, not a conclusion.

**Pitfall 5: Missing that the product, not the test, is racy**

The tell: you fix the test to wait longer or avoid a certain state, the flake rate drops, you close the ticket. A user opens a bug report three months later describing exactly the behavior the test was detecting. Fix: when a flake investigation reveals that the production code makes a nondeterministic choice — it reads from two concurrent data sources and picks whichever arrives first, it mutates shared state from two callbacks, it fires an event before its listeners are attached — that is a product bug. The right path is to file an issue, escalate the severity if the race could affect users, and leave the test in place as a detector. Do not make the test less sensitive to hide the product race.

**Pitfall 6: Mistaking a lowered failure rate for a fix**

The tell: the reproduction harness still fails occasionally after the change — say, three times in two hundred runs instead of forty. The engineer declares it "fixed enough." Fix: a rate reduction is evidence the change touched the right area, not that the underlying nondeterminism is gone. Three failures in two hundred is still a flake; it will still fail on CI at a meaningful frequency given the volume of CI runs a busy repo accumulates per day. The goal is zero failures under the reproduction harness, not fewer. If you cannot get to zero, you have either not found the full cause or there are multiple contributing causes that need to be addressed separately.

---

## Terms Used

- **Flaky test:** A test that passes and fails on the same code because its result depends on something other than the code under test.

- **Flaky feature / flaky product:** A production system that is genuinely nondeterministic — a real race condition or ambient state dependency in the shipping code. A test detecting this is reporting a real bug, not a test defect.

- **Deterministic reproduction:** Making a flake fail on demand — via tight loops, CPU/memory stress, varied seeds, and varied ordering — so its cause can be seen and the fix verified.

- **Async timing flake:** A flake from a test not properly awaiting an asynchronous operation, so it sometimes checks the result before it is ready.

- **Order dependence:** A defect where a test's result depends on what ran before it; a test that only passes alone (or only in a specific order) is already broken even if it appears to pass consistently.

- **Shared state / leaked state:** Data or globals left behind by one test that affect another — a database row, a module-level variable, a temp file.

- **Wall-clock dependence:** A test that relies on the real current time or timezone, so it fails on date boundaries or different timezones.

- **Unseeded randomness:** Using random data in a test without a fixed seed, so it occasionally generates an input that breaks.

- **Resource contention:** Tests competing under parallelism for ports, connections, file handles, or memory, causing intermittent failures.

- **Render race:** In UI tests, asserting on an element while it is mid-animation or mid-transition, causing intermittent failures.

- **Band-aid (vs. real fix):** A change that lowers a flake's failure rate (a longer sleep, an added retry) without removing the nondeterminism, versus a fix that makes the flake impossible.

- **Sleep:** A literal fixed wait inserted into a test; a band-aid that slows the suite and only lowers (not removes) a flake's failure rate.

- **Fake timer / clock control:** Replacing the real clock with a controllable one so time-dependent tests become deterministic.

- **Quarantine:** Removing a confirmed flaky test from the merge-blocking set without deleting it, keeping it visible and owned with a path back to the main suite.

- **Retry (responsible):** Automatically re-running a failed test a bounded number of times; acceptable only for irreducible environmental noise and never to mask a real product race.

- **Sedative (anti-pattern):** Using a retry to turn red into green, hiding an intermittent bug that will surface in production.

- **Determinism:** The property that a test gives the same result every time for the same code, with no dependence on time, randomness, or ambient state.

- **Isolation:** Designing each test to set up what it needs and tear down what it created, so no test can see or be affected by another's residue.

- **Hermetic test:** A test whose result depends only on its own explicit inputs, not on the surrounding world (network, clock, other tests).

- **Flake amplifier:** The property that parallelism surfaces isolation defects a serial run hid, because tests now run at the same time and contend.

- **Trust gate:** A check that decides whether a green build is believable; each must be understood for exactly what passing it proves and does not prove.

---

## Going Deeper

**Read:**

- The literature on deterministic testing under concurrency is deep. The core concept to internalize is the difference between a "happens-before" relationship (a guarantee that one operation completes before another begins) and a timing assumption (a bet that one operation will finish within a window). Every band-aid sleep is a timing assumption; every real fix establishes a happens-before relationship. Searching for writing on lock-free programming and memory models will give you the theoretical grounding for why timing assumptions are fundamentally unreliable.

- For UI and browser testing, look into the "waiting strategies" documentation of whatever browser automation framework you use. Almost all modern frameworks have explicit wait-for-element, wait-for-network-idle, and wait-for-animation-complete primitives that replace sleep. Understanding these transforms UI flake debugging from art to engineering.

- For randomness in tests, the property-based testing literature (QuickCheck, Hypothesis, fast-check) discusses seed logging and shrinking — the practice of, when a random input causes a failure, finding the smallest input that still causes it. Shrinking is the logical extension of "find the failing seed": it finds the simplest failing seed.

**Practice:**

- Take a test you have previously fixed by adding a sleep. Write a tight-loop reproduction harness against it. Does it still flake occasionally? If so, you still have the real fix ahead of you.

- Introduce a deliberate async-timing bug into a test in a non-production project: fire an async operation and assert before awaiting it. Try to reproduce it with a tight loop. Observe how CPU stress affects the failure rate. Fix it properly. This controlled exercise builds the muscle memory for the real thing.

- If your test suite does not already randomize execution order on every run, enable that option. Run it a hundred times overnight. Any failure is an order-dependence flake you did not know you had.

**Bridge to Rung 9:**

You now have a suite that is fast (rungs 4 and 5), selected intelligently (rung 6), and clean of flakes (rungs 7 and 8). The natural next question is: does green on this suite actually mean the code is correct?

A suite can be green for two different reasons. The first is that all the tests passed because the code is correct. The second is that all the tests passed because the tests are not checking the right things — they execute the code but do not actually verify its behavior in a way that would catch a bug.

Rung 9 is about trust gates: the mechanisms that tell you whether your green build is believable. Coverage gives you a floor — if a file has zero coverage, the suite cannot possibly be catching bugs there. Mutation testing goes further: it deliberately introduces small bugs and checks whether your tests catch them, giving you a direct measure of whether passing tests actually mean correct behavior. Analytics give you the longitudinal view: is your flake rate trending up? Is your runtime trend accelerating in a way that will become a problem in six months? These three together are how a mature CI system decides whether green is an honest signal or a form of theater.
