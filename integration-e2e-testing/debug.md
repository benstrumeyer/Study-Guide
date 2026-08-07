# Integration, E2E & Contract Testing: Debugging at Staff Level

> When a boundary test goes red, the bug is usually not where the failure is — this is how you find where it actually is, fast, without lighting the whole suite on fire.

Debugging at this layer is different from debugging a unit. A unit test that fails points at one function; an integration or E2E test that fails points at *everything between the entry point and the assertion* — your code, someone else's code, a container, a network hop, a clock, a leftover row from the test that ran before it. The characteristic move of a staff engineer here is not "read the stack trace." It is *narrowing the boundary* — cutting the enormous search space of a full-system failure down to the one component that is actually wrong. This page is the playbook for that narrowing. It assumes [the concepts ladder](./concepts.md) and pairs with [the tools panel](./tools.md), which tells you which instrument to reach for at each step.

---

## How this layer fails

The failures here are not the failures of unit testing. They cluster into a small, recognizable taxonomy — learn to name them on sight, because the name tells you where to look.

- **Leaked state between tests.** A test mutates real shared state — a row, a queue message, a cache entry — and fails to clean it up, so a sibling test inherits it. The tell is order dependence: passes alone, fails in the suite, or passes the first run and fails the second. This is the single most common integration-layer failure, and it is *never* a logic bug — it is an isolation bug (Rung 5).

- **Async races and premature assertions.** The test asserts before the system has actually settled — reads the database before the write committed, checks the UI before the render finished, inspects the queue before the consumer ran. The tell is intermittency that correlates with machine load: green on a fast laptop, red in a loaded CI runner.

- **Test-double drift (over-mocking).** A double was written to match a real collaborator that has since changed. The test stays green against the frozen fiction while the real integration is broken. The tell is the worst one: *the test passes and production fails.* Nothing in the suite warns you.

- **Environment and config divergence.** The test passes against the CI container and fails against the managed cloud database, or vice versa — different version, different extension, different limit, different config, different network. The tell is "works in CI, breaks in staging" with no code change between them.

- **Serialization and schema drift across a boundary.** A provider changes a field's name, type, or nullability; the consumer still expects the old shape. Integration tests on either side alone stay green — only where the two actually meet does it break. The tell is a failure that appears only after an *unrelated* service deploys.

- **Migration and startup-order failures.** The real container comes up before migrations finish, or migrations themselves are broken, or services start in the wrong order. The tell is a failure at setup time, often masquerading as a connection error.

- **Third-party and network variance.** A real upstream you don't own is slow, rate-limited, or down. The tell is a failure that doesn't reproduce locally and correlates with wall-clock time, not with your code.

---

## The triage sequence

The first fifteen minutes decide whether this is a five-minute fix or a five-hour rabbit hole. The order below is not arbitrary — each step is cheap to run and, crucially, *rules out the most common causes first* so you never spend an hour on a race that was actually leaked state.

**First: is it deterministic?** Run the failing test alone, then run it again. This one move splits the entire problem space. If it fails alone *and* in the suite, deterministically, it is a real bug or a config divergence — proceed to read it directly. If it passes alone but fails in the suite, you have **leaked state** — go straight to isolation, do not read the test logic. If it fails intermittently even alone, you have an **async race** or **external variance** — go to timing. You do this first because it is the cheapest question that eliminates the most possibilities.

**Second: did the code under test actually change?** Check whether the failure started with *your* commit or with someone else's deploy. A boundary test that goes red with no change on your side is the signature of **schema/contract drift** or **environment divergence** — the bug is on the other side of a boundary you don't own. You check this second because it can instantly reassign the whole investigation to another team's change.

**Third: where in the chain did it break?** Now, and only now, reach for the **correlation ID and traces** (see [tools.md](./tools.md)). A full-system failure names a symptom at the assertion; the trace names the *location*. You want to know which hop returned the wrong thing before you form any theory, because at this layer intuition about "where it probably is" is wrong more often than right.

The discipline is to resist jumping to step three's tooling before steps one and two have told you what *kind* of failure you're looking at. Reading a trace with the wrong hypothesis is how you spend an afternoon confirming a story that was never true.

---

## Localizing the fault

The core skill of this layer is bisection — cutting the search space in half — but the axes you bisect along are specific to boundary testing.

- **Bisect the test population.** For a suspected leak, the question is *which sibling* poisons the failing test. Run the failing test with half the suite before it; if it still fails, the culprit is in that half; recurse. Most runners can be coaxed into running a specific subset in a specific order, which turns "some test somewhere corrupts state" into a named offender in a few halvings.

- **Bisect the double line.** For a passes-in-test-fails-in-prod mystery, walk the test-double line inward. Replace one doubled collaborator with the real thing (a container) and re-run. If the failure now appears, that double was drifting — you found the fiction. This is how you convert an over-mocking suspicion into proof.

- **Bisect the stack, entry point by entry point.** When a UI E2E test fails, drop to the API and drive the same behavior without the browser. If the API test also fails, the bug is in the backend and you just eliminated the entire rendering layer from suspicion. If the API test passes, the bug *is* in the UI — rendering, client state, or interaction timing. This single move routinely cuts the search space by 80%.

- **Bisect environment vs code.** Run the exact same test against the CI container and against the divergent environment. Same code, different result isolates the fault to config, version, or network — not logic. Now you're diffing two environments, a tractable problem, instead of re-reading correct code.

- **Bisect time for races.** For an intermittent failure, replace every implicit wait with an explicit wait on an *observable condition* and see if it stabilizes. If waiting on the real signal fixes it, it was a premature assertion. If it still flakes, the non-determinism is deeper — real network variance or genuine shared state.

---

## The hard bugs

Every domain has its nightmares. Here are the classics of boundary testing and how a staff engineer corners each.

**The heisenbug that vanishes under observation.** A race that fails in CI but never when you add logging or run it in a debugger, because the instrumentation changed the timing that caused it. You corner it not by watching harder but by *removing the timing dependency entirely* — find the implicit wait and convert it to an explicit wait on an observable condition. The bug isn't hiding from you; you were racing the system and sometimes lost. Make the test wait for the real signal and the heisenbug has nowhere to live.

**The green-in-test, red-in-prod over-mock.** The most dangerous bug in the domain, because the suite actively lies. A double froze a collaborator's old behavior; the real thing moved; the test celebrates a broken integration. You corner it structurally, not by debugging the red — there is no red. You *replace the suspect double with a real dependency or a contract test* and watch the truth surface. This is why staff engineers distrust suites that are all-green with heavy mocking: the absence of failure is not evidence of correctness when the doubles can drift.

**The phantom breakage from someone else's deploy.** Your service's tests go red and you changed nothing — a partner dropped or renamed a field your consumer relied on. You corner it by recognizing the signature (no change on your side, failure at a boundary) and reaching for the **contract** (see [contract-testing](../contract-testing/_index.md)): the provider's own contract verification should have gone red in *their* build the instant they dropped the field. If it didn't, the gap in coverage is the real bug, and the fix is a contract that fails fast on the provider's side, not a patch on yours.

**The clock-dependent failure.** A test that passes all day and fails at midnight, on the last day of the month, across a daylight-saving boundary, or only in a CI runner set to UTC while you're in Pacific. Timezones, token expiries, date-rollover logic, and TTLs all hide here. You corner it by *making time an input the test controls* rather than a property of the wall clock — pin the clock, and the failure becomes reproducible on demand instead of once a month. (The [time-clocks-timezones](../time-clocks-timezones/_index.md) guide is the deep treatment.)

**The shared-environment contention flake.** Three teams mutating one "QA environment" at once; your test fails because someone else's run changed the state underneath it. You corner it not by debugging your test — it's correct — but by recognizing that the *environment* is the defect. The fix is architectural: hermetic per-run state, ephemeral per-PR environments, or a container you own and reset. A flake caused by shared mutable infrastructure cannot be fixed inside the test.

---

## False trails

These are the symptoms that reliably send people chasing the wrong cause. Knowing them is what separates a fast diagnosis from a wasted afternoon.

- **"It's flaky, so retry it."** Auto-retry feels like a fix and is the domain's most expensive false trail. It hides the one real failure among the noise and teaches the team that red doesn't mean broken — so the day a genuine bug flakes red, it gets re-run away too. Flakiness is a defect to fix or delete, never to paper over. Chasing "make it stable" via retries instead of finding the source is the trap.

- **"The E2E test failed, so the frontend is broken."** The most realistic test is the least specific about location. A red browser test points at the whole system; the bug is just as likely in the backend, a serialization boundary, or a race. Assuming the UI because the UI is where you *saw* it is how people rewrite correct rendering code while a backend bug laughs. Always drop to the API before touching the frontend.

- **"It passes locally, so my code is fine."** Local green against your doubles or your laptop's fast timing proves nothing about the real integration or the loaded CI runner. This false trail sends people arguing that CI is "just flaky" when CI is actually surfacing a real race or a real config divergence that your machine masks.

- **"The test is wrong, let me fix the assertion."** When a test that used to pass starts failing, the reflex to loosen the assertion is often the exact wrong move — the assertion may be correctly reporting real drift. Weakening it converts a caught bug into a silent one. Prove the assertion is wrong before you touch it.

- **"Reorder the tests and it goes away."** For an order-dependent failure, reordering *hides* it — the leak is still there, just not triggered in the new order. The real fix is at the isolation layer. Reordering to green is how a suite rots into a house of cards where the order becomes load-bearing.

---

## When to stop debugging

There is a moment — especially in a live incident or a broken deploy pipeline — when continuing to root-cause is the wrong call, and the staff move is to *stabilize first and understand later*. Recognizing that moment is judgment, and here is the shape of it.

**Mitigate first when the suite is the bottleneck for everyone.** If a flaky or broken boundary test is blocking every developer's merge, you do not root-cause it with the whole team stalled behind you. You **quarantine** it — move it out of the merge-gating path into a non-blocking lane — so the team flows again, *then* investigate on your own time. The quarantine is not the fix; it is the tourniquet. The discipline is to file the follow-up in the same breath, because a quarantined test that's forgotten is a coverage hole that silently rots.

**Roll back first when a deploy is failing in production.** If a boundary is broken in prod — a contract mismatch, a config divergence, a migration gone wrong — you roll back to the last known-good version before you diagnose. Restoring service is the priority; the root cause will still be there to find once users are safe. A staff engineer does not debug a live outage forward when a rollback is available.

**But preserve evidence while you stabilize** — this is the part juniors skip. Before you roll back, *capture the state*: the failing traces, the logs pinned to the failing requests, the container or environment snapshot, the exact versions in play. A rollback that erases the evidence turns a fixable root-cause into a mystery that recurs. The move is: snapshot, then stabilize, then investigate from the snapshot. You get both the fast recovery and the eventual fix.

**And know the difference between a test defect and a system defect before you stop.** If the *test* is flaky, quarantine and move on. If the test is correctly reporting a *real* boundary failure, stopping means shipping a known break — that's not stabilizing, that's hiding. The judgment call is always: is red telling me the truth? Stabilize the noise; never silence the signal.

---

## See also

- [Tools](./tools.md) — the instrument panel these moves reach for.
- [Concepts ladder](./concepts.md) — the vocabulary every step here assumes.
- [L05: test data, isolation, and teardown](./lessons/L05-test-data-isolation-teardown.md) and [L06: E2E and the economics of flakiness](./lessons/L06-e2e-and-economics-of-flakiness.md) — the two rungs most about failure.
- Sibling guides: [testing-async-distributed](../testing-async-distributed/_index.md), [debugging](../debugging/_index.md), [incident-response](../incident-response/_index.md).
