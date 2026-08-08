# Testing & Verification

> A green test suite is evidence only of what it tests — mocks give you confidence exactly where you have none, and skipping verification trades five minutes now for hours of prod triage later.

---

### Test quality

- **No regression test for the bug you just fixed** — Before closing any bug, add a test that fails on the unfixed code and passes after; name it after the issue/ticket so it's traceable.

```js
test('#1284 — retrying a webhook does not double-charge the customer', () => {
  // ...
});
```
*The test name traces back to the ticket, not just to the behavior it checks.*
- **Tests that exercise the mock, not the real system** — Pin mocks to the interface contract and add at least one integration test that hits the real dependency (DB, queue, HTTP service) so mock drift surfaces before prod.
- **Coverage theater: high percentage, no meaningful assertions** — Audit assertions, not line counts; a test with no `assert`/`expect` statements is noise. Enforce assertion counts in CI or use mutation testing (`stryker`, `mutmut`) to expose hollow coverage.
- **Not testing the failure path, only the happy path** — For every function with error handling, write at least one test that forces the error branch (inject a throw, return an error code, or simulate a network failure).
- **Asserting on logs or side-effects you never captured** — Assert on observable outputs (return values, DB state, emitted events); if you must assert on logs, use a structured logger with a test sink, not `console.log` scanning.

---

### Reliability

- **Flaky tests left to rot and re-run until green** — Quarantine the flaky test immediately (`skip`/`xit`), open a ticket, and fix or delete within one sprint; a re-run culture masks real failures.
- **Timing/sleep-based assertions that are flaky by construction** — Replace `sleep(N)` with explicit waits on state (`waitFor`, polling with timeout, event-driven signals); never hard-code durations.
- **No integration test against a real database** — Run at least one test suite against a real DB (Docker Compose, `testcontainers`, or a CI-provisioned instance) so schema migrations and query semantics are verified end-to-end.
- **No load test on hot paths before they ship** — Before any new endpoint or query lands in prod, run a baseline load test (`k6`, `wrk`, `locust`) against a staging environment seeded with prod-like data volumes; capture p95/p99 latency and error rate.

---

### Verification discipline

- **Testing in production with no flag or kill-switch** — Gate every new code path behind a feature flag; verify behavior is correct before widening the rollout, and keep a kill-switch ready to disable without a deploy.
- **Claiming it works without running it and reading the output** — Run the full execution path locally or in CI, read stdout/stderr and response payloads yourself; "it compiled" and "it ran" are not the same as "it works."
- **Verifying on dev data that does not resemble prod shape** — Use production-shaped data (anonymized snapshots, realistic volume, edge-case values) for verification; dev fixtures that omit nulls, long strings, or high row counts hide entire failure classes.
- **Marking a task done without checking the acceptance criteria** — Before moving a ticket to Done, read the acceptance criteria line by line and confirm each one; if criteria are missing, write them yourself before closing.

---

## Pre-flight checklist

- [ ] Regression test added for the bug, named after the ticket
- [ ] At least one integration test hits the real dependency, not just a mock
- [ ] Both happy path and failure/error paths are covered
- [ ] No assertion-free tests; mutation score checked if coverage looks too clean
- [ ] No `sleep(N)` in tests — replaced with event or state waits
- [ ] Flaky tests quarantined and ticketed, not re-run
- [ ] Load test run against prod-shaped data on hot paths before ship
- [ ] Feature flag + kill-switch in place before any prod experiment
- [ ] Verified by actually running it and reading the output, not just "it compiled"
- [ ] Acceptance criteria reviewed line by line before closing the ticket
