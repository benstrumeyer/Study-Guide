# Test Data Management — Concepts Ladder

The route up, one rung at a time. Later rungs assume the ones below them.

1. **Test data as a controlled variable.** Most flaky, environment-dependent, or "works on my machine" failures are data bugs wearing a code-bug costume — treating test data as designed, not accreted, means learning to tell a data-caused failure from a code-caused one.

2. **The data-construction spectrum.** Inline literals, fixtures, factories, and builders sit on a spectrum from cheapest-to-write to most-reusable, and the judgment call is knowing when to promote a per-file construction pattern into shared, owned infrastructure.

3. **Hermetic tests and the isolation contract.** A hermetic test never leaks state — process, filesystem, network, or database — into another test, a parallel run, or a shared environment, and that contract has to be enforced, not assumed.

4. **Resetting database state between tests.** Transactional rollback, truncate-between-tests, ephemeral containers, and snapshot/restore each buy a different point on the speed/isolation/realism trade-off, and picking one is a real engineering decision.

5. **Deterministic, idempotent seeding.** A seed script that produces the same known-good baseline every time it runs — locally, in CI, and in demo/staging — is a contract the rest of the team can build on.

6. **Synthetic data generation at scale.** Beyond a single hand-crafted row, generating data at volume means preserving realistic distributions and referential integrity across many related tables, not just single-row validity.

7. **PII-safe data.** Anonymization, pseudonymization, and masking let lower environments look production-realistic without carrying production's compliance liability — and knowing when de-identification still isn't enough is part of the skill.

8. **Golden data, snapshot tests, and approval workflows.** Canonical, version-controlled expected-output baselines are only as trustworthy as the review discipline around updating them; a rubber-stamped diff is a golden file in name only.

9. **Test data across environments.** Data shape, volume, and refresh cadence should change deliberately from unit through integration, staging, and prod-like tiers — and drift between synthetic and real data is exactly what causes "works in test, breaks in prod."

10. **Test-data-as-a-platform.** At scale, ad hoc per-team construction stops working, and the answer is self-service tooling with clear data ownership models that make good test data the path of least resistance.

11. **Org-wide test-data governance.** The architect's rung: written standards and ADRs, an ownership model that survives turnover, and an auditing practice that tracks how many teams are actually following the standard.
