# Test Data Management: Debugging at Staff Level

> The playbook for when the data is lying to you — how test-data failures actually present, the order you look at things, how to cut the search space, the classic nightmares, the false trails, and when to stop root-causing and stabilize.

The defining trait of test-data bugs is disguise. A data-caused failure almost never announces itself as a data problem — it wears a code-bug costume (L01). It shows up as "flaky test," "race condition," "prod-only crash," "the query is wrong." The staff skill is not knowing more database internals than everyone else; it's having a fast, disciplined way to tell a data-caused failure from a code-caused one *before* you've burned a day debugging the wrong layer.

## How this layer fails

The characteristic failure modes of test data, specific to this domain:

- **Order-dependent failure (leaked state).** A test passes alone, fails in the suite, or passes in one run order and fails in another. Something upstream left rows, sequences, files, or session state behind, and this test has an undisclosed dependency on it. The tell: re-running the single test in isolation makes it pass. That's not flakiness — that's a leak (L03, L04).
- **Sequence / identity drift.** `assert id == 1` passes in isolation and fails the moment any other test inserted a row first, because `DELETE FROM` didn't reset the counter. A data fact (which ID got assigned) is being asserted as if it were a code fact.
- **Uniform-data blindness.** Everything's green because every generated row is statistically identical; the code path that only triggers on skew, volume, or a fat tail was never exercised. Surfaces later as "works in test, breaks in prod" (L06, L09).
- **Fixture / golden drift.** The system's behavior moved; the baseline didn't. The test faithfully confirms an expectation that stopped being true, or (worse) a bug that got approved into the golden file once and is now the "correct" answer forever (L08).
- **Commit-visibility mismatch.** A rollback-wrapped test can't see its own uncommitted writes from a second connection, so multi-connection code hangs or throws "row not found." Or the inverse: an `AFTER COMMIT` trigger / `LISTEN`-`NOTIFY` path never fires under rollback, so the test looks covered while testing nothing (L04).
- **Truncate-list staleness.** A new table isn't in the cleanup list, so it accumulates rows across the whole run. Symptoms wander — counts creep, uniqueness constraints trip intermittently, "random" tests fail as the junction table fills.
- **Parallel-worker collision.** Two workers share one database; worker A's truncate deletes rows worker B is mid-assertion on. Presents as a picture-perfect application race condition that does not exist in the application.
- **PII leakage.** Not a test failure at all — a silent one. Real sensitive data ends up in a fixture, a seed dump, or a lower environment, and nothing goes red. The "failure" is discovered by audit, not by CI (L07).
- **Environment-parity drift.** Data shape, volume, or refresh cadence diverges between tiers, so a query that's instant on 200 seeded rows table-scans for 30 seconds on staging's 20 million (L09).

## The triage sequence

The first fifteen minutes, in order, and *why* this order:

1. **Reproduce in isolation first.** Run the failing test completely alone. This single move splits the entire problem space in half: if it now *passes*, you have a **state-leak / order-dependence** bug and you should be looking at other tests and the reset mechanism, not this test's code. If it still *fails* alone, the fault is local to this test or the code it exercises. Nothing else you could do in minute one is this informative, which is why it's first.
2. **Shuffle and repeat.** If isolation passed, run the suite in a randomized order a few times. Consistent failure under a *particular* order confirms a directional dependency (test B needs test A's leftovers). Intermittent failure across orders points at parallelism or nondeterministic data. You're characterizing the *shape* of the nondeterminism before hunting its source.
3. **Read the data, not the code, at the moment of failure.** Before you step through application logic, look at what's actually in the database/store when the assertion blows up: the row count, the specific IDs, the leftover rows from a prior test. Test-data bugs are disguised code bugs (L01); confirming the *data* is wrong before assuming the *code* is wrong saves you from debugging correct logic against corrupt inputs.
4. **Check the reset boundary.** Confirm the reset actually happened: is the rollback wrapper still intact, or did some new code path call `commit()` and quietly defeat it? Is every table in the truncate list? Did the sequence reset? This is where the majority of "flaky integration test" reports actually live.
5. **Only now, the application code.** If isolation fails, order doesn't matter, the data at failure-time is genuinely what the test intended, and the reset boundary is clean — *now* you have earned the right to suspect the code under test. Most people start here. Starting here is why they lose the day.

The through-line: each step is a cheap experiment that eliminates a whole category, ordered by information-per-minute. You are narrowing which *layer* owns the bug before you narrow *where in that layer*.

## Localizing the fault

Bisection strategies specific to test data — how you cut the search space in half:

- **Bisect the test *order*, not the code.** When a test fails only in-suite, you don't have a code line to bisect — you have a sequence of predecessors. Halve the set of tests that run before the failing one. Failure persists → the culprit is in the remaining half; failure vanishes → it's in the half you removed. A handful of halvings takes you from "some test out of 400 leaks" to "test #212 leaves rows behind" without reading any of them.
- **Bisect the dataset, not the logic.** For a distribution/volume bug, don't debug the query — halve the data. Does it reproduce at 10 million rows? 5? 1? The point it flips is diagnostic: a cliff at a specific size smells like the query planner switching plans; a smooth degradation smells like an N+1 or a missing index. You're finding the *threshold*, and the threshold names the mechanism.
- **Bisect the reset step.** Toggle reset strategy on the failing slice: force truncate instead of rollback (or vice versa). If the failure changes character, the reset mechanism is implicated; if it's identical under both, the reset is innocent and you've cheaply cleared a suspect.
- **Bisect the transform, for masking/generation bugs.** Run the pipeline field-by-field. Which column's transform introduced the invalid state, broke referential integrity, or left an identifier behind? Half the fields at a time until one column owns it.
- **Bisect across tiers.** "Works in test, breaks in prod" is a parity bisection: what differs between the two — shape, volume, or a specific dirty row class? Pull a masked subset of the prod-shaped data into the failing test's environment and watch whether the failure follows the *data* or stays with the *environment* (L09). Whichever it follows is the culprit.

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

- **The parallel-worker collision that looks like an application race.** Eight CI workers, one shared database; worker 3's truncate deletes rows worker 5 just inserted. It presents as a flawless application-level race, and teams burn days instrumenting production logic that is entirely correct. **Corner it:** drop the worker count to one. If the "race" vanishes at concurrency 1, it was never in the application — it's a test-infrastructure collision, and the fix is structural (one database per worker via cheap template clone, or a reset that never touches another worker's data), never a sleep or a retry.
- **The rollback wrapper that silently stopped working.** It worked for months, then some new code path called `session.commit()` internally, ended the outer transaction, and now "rollback" at teardown does nothing — writes leak, and only *sometimes* trip a later test. **Corner it:** assert on the isolation mechanism itself. A dedicated test that writes, expects teardown-rollback, and verifies the row is gone will catch the defeated wrapper directly, instead of you inferring it from downstream flakiness weeks later.
- **The heisenbug that only fails in CI.** Green forever locally, red in CI. The usual root cause is an environmental difference in *how the app connects*: locally it happens to share the harness's in-process connection (so rollback isolates it); in CI it runs as a subprocess with its own connection (so it can't see uncommitted writes). **Corner it:** stop trying to reproduce locally — reproduce the *connection topology*. Force the subprocess/separate-connection path locally and it fails on your machine too. The bug was never about the machine; it was about the connection boundary.
- **The golden file that approved a bug.** A regression got rubber-stamped into the baseline once; every green run since has faithfully confirmed the bug. **Corner it:** don't trust the baseline's *provenance* — reconstruct the expected output from first principles (the spec, a hand-computed example) and diff *that* against the golden file, not the golden file against the current run. You're auditing the oracle, not the code.
- **PII that leaked into a fixture.** Real sensitive data rode into a committed fixture or seed dump, and nothing is red. **Corner it:** this one isn't cornered by debugging — it's caught by a scanner run over fixtures and seeds *proactively*, because there is no failing test to lead you to it. If you're finding it reactively, you found it too late; the fix is the standing scan (L07).

## False trails

Symptoms in this domain that reliably point at the wrong cause:

- **"It's a flaky test."** The word *flaky* is a trap — it frames the problem as nondeterministic and therefore not-your-fault, when the overwhelming majority of "flaky" failures are deterministic leaked state that only *looks* random because it's order- or concurrency-dependent. Rename it "leaked state until proven otherwise" and you'll look in the right place.
- **"It's a race condition in the application."** Very often it's a *test-infrastructure* collision (parallel workers on a shared database), not application concurrency. The tell is that it disappears at worker-concurrency 1 — a real application race usually doesn't.
- **"The query is wrong / the index is missing."** When something is fast in test and slow in prod, the reflex is to blame the query. Frequently the query is fine and the *data* is different — test ran against 200 uniform rows, prod has 20 million skewed ones. The query didn't change; the distribution did (L06, L09).
- **"The ID assertion caught a real bug."** `assert id == 1` failing looks like the code assigned the wrong ID. Usually the code is fine and the *sequence* didn't reset between tests — a data fact masquerading as a code fact (L04). The fix is to stop asserting on specific IDs, not to "fix" correct code.
- **"Coverage is green, so this path is tested."** A rollback-wrapped suite can show a commit-triggered path as covered while never actually firing it, because the commit never happens. Green coverage over a rolled-back transaction is a false trail toward "this is safe."
- **"The masking pipeline passed, so the data is safe."** It verified the fields it *knows about*. The leak is in the free-text column or the JSON blob you never classified. "Pipeline ran clean" is not "data is safe" (L07).

## When to stop debugging

Root-causing is a luxury with a budget. The staff move is knowing when to stop chasing the *why* and stabilize the *what* — and doing it without destroying the evidence you'll need later.

**Stop root-causing and stabilize when:**

- **The failure is blocking a shared pipeline for the whole team.** A flaky test that red-lights everyone's CI is costing N engineers' time per hour. Quarantine it (tag it, skip it, mark it known-flaky) to unblock the team *now*, then root-cause on your own clock. The mitigation is the skip; the fix comes after.
- **It's a data leak into a real environment.** PII in staging, or a seed script that wrote bad data to a shared database — stop analyzing and *contain*: cut off the source, scope the blast radius, purge the leaked data. Root cause after the exposure is closed, not before.
- **Intuition is failing and you haven't measured.** If you're three theories deep on "containers feel slower" or "rollback should be fine," stop theorizing and put a stopwatch and a flakiness counter on it (see [tools](./tools.md)). A measurement ends the argument faster than another hour of reasoning about database internals — which is unreliable even for experts.

**Preserve evidence while you stabilize:**

- **Capture the failing state before you reset it.** Dump the offending rows, the exact IDs, the run order (the random seed), and the worker count *before* you quarantine or purge. A test-data bug's entire evidence is the data at failure-time; once you truncate to get green, it's gone.
- **Record the reproduction recipe, not just the symptom.** "Fails when test #212 runs before it, at worker-concurrency ≥2, with seed 4471" is a bug you can fix next week. "Sometimes flaky" is a bug that will haunt you forever. The recipe *is* the preserved evidence.
- **Quarantine loudly, never silently.** A skipped test with a linked ticket and a captured recipe is managed risk. A silently-deleted or commented-out test is a landmine — the coverage is gone and nobody remembers why. Make the mitigation visible so it gets un-done deliberately, not forgotten.

## See also

- [Tools](./tools.md) — the instruments referenced throughout, especially the timing/flakiness counters that end intuition arguments.
- [Concepts ladder](./concepts.md) — the rung structure these failure modes map onto.
- [L01 — Test Data as a Controlled Variable](./lessons/L01-test-data-as-a-controlled-variable.md) — the founding idea: a data-caused failure in a code-bug costume.
- [L03 — Hermetic Tests and the Isolation Contract](./lessons/L03-hermetic-tests-isolation-contract.md) — the contract whose violation produces most of the leaks here.
- [L04 — Resetting Database State Between Tests](./lessons/L04-resetting-database-state-between-tests.md) — the reset boundary that step 4 of triage inspects.
- [../integration-e2e-testing/_index.md](../integration-e2e-testing/_index.md) — the broader class of tests where these failures surface.
- [../design-docs-adrs/_index.md](../design-docs-adrs/_index.md) — where the reset-strategy and mitigation decisions get written down.
