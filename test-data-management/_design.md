# Design: Test Data Management

Slug: `test-data-management` · Cluster: `testing`

Scope: factories vs fixtures, builders, seeding, hermetic/isolated tests, PII-safe synthetic data, database state between tests, golden data.

## Concepts Ladder

1. Test data as a controlled variable, not an afterthought — data-caused failures vs code-caused failures
2. The data-construction spectrum: inline literals, fixtures, factories, builders — and when to promote one to shared/owned infrastructure
3. Hermetic tests and the isolation contract: no shared mutable state, no cross-test or cross-run leakage
4. Resetting database state between tests: transactional rollback, truncate-between-tests, ephemeral containers, snapshot/restore
5. Deterministic, idempotent seeding for known-good baselines across local, CI, and demo
6. Synthetic data generation at scale: distribution/shape fidelity and referential integrity beyond a single row
7. PII-safe data: anonymization, pseudonymization, masking, and re-identification risk
8. Golden data, snapshot tests, and approval workflows for managing expected-output baselines
9. Test data across environments: parity, subsetting, refresh cadence, and drift between synthetic and real data
10. Test-data-as-a-platform: self-service tooling and data ownership models
11. Org-wide test-data governance: standards, ADRs, and auditing practice across many teams

## Lesson Table

| # | Title | One-line | Teaches |
|---|---|---|---|
| 1 | Test Data as a Controlled Variable | The mental shift: most flaky, environment-dependent, or "works on my machine" bugs are data bugs wearing a code-bug costume — so test data has to be designed, not accreted. | test data as a controlled variable, data-caused vs code-caused failures, the data-construction spectrum (overview) |
| 2 | Factories, Builders, and a Shared Test-Data Toolkit | Promoting per-file factories and builders into an owned, versioned, shared test-data module used across an entire codebase instead of reinvented per test file. | fixtures vs factories vs builders, valid-by-default construction, shared test-data module ownership, promotion criteria (local -> shared) |
| 3 | Hermetic Tests and the Isolation Contract | Defining and enforcing the isolation contract — process, filesystem, network, and database — so tests never leak state into each other, into parallel runs, or into shared environments. | hermetic test, test isolation levels, shared mutable state leakage, parallel-safe test data (namespacing) |
| 4 | Resetting Database State Between Tests | The core mechanics of getting a clean database per test or per run — transactional rollback, truncate-between-tests, ephemeral containers, and snapshot/restore — and the speed/realism/isolation trade-offs each one buys. | transactional rollback wrapper, truncate-between-tests, ephemeral containers (testcontainers), snapshot/restore, speed vs isolation vs realism trade-off |
| 5 | Seeding Known-Good Baselines | Writing deterministic, idempotent seed scripts that stand up the same known state for local dev, CI, and demo/staging — a contract everyone can rely on. | seed script, idempotent seeding, seed vs fixture distinction, referential integrity in seed data |
| 6 | Synthetic Data at Scale | Generating large, referentially-consistent, realistically-shaped datasets — beyond a single hand-crafted row — for load, performance, and data-quality testing. | synthetic data generator, distribution/shape fidelity, referential integrity at scale, data skew |
| 7 | PII-Safe Synthetic Data | Producing production-realistic data for lower environments without the compliance liability — anonymization, pseudonymization, masking, and recognizing when de-identification still isn't enough. | PII-safe synthetic data, anonymization vs pseudonymization, data masking pipeline, re-identification risk |
| 8 | Golden Data and Approval Workflows | Maintaining canonical, version-controlled golden datasets as the expected baseline for a class of tests, and the review discipline that keeps updating them meaningful instead of a rubber stamp. | golden data / golden file, snapshot testing, approval testing, fixture drift and re-approval workflow |
| 9 | Test Data Across Environments | How data shape and volume should change from unit through integration, staging, and prod-like tiers — refresh cadence, subsetting, and the drift that causes "works in test, breaks in prod." | environment data strategy, data drift (synthetic vs prod), staging refresh/subsetting cadence, test-data lifecycle across environments |
| 10 | Test Data as an Organizational Platform | The architect's view: investing in self-service test-data tooling, assigning ownership, writing the org-wide standard, and auditing existing practice across many teams. | test-data-as-a-platform, data ownership model, org-wide test-data standard/ADR, test-data governance and audit |

## Rubric Dimensions

1. Data taxonomy fluency — knowing when to reach for inline literals, fixtures, factories, builders, seeds, synthetic generators, or golden data
2. Shared test-data toolkit ownership — building and maintaining a reusable, versioned test-data module across a codebase
3. Test isolation / hermeticity discipline — preventing cross-test and cross-run state leakage
4. Database-state-reset strategy judgment — choosing rollback, truncation, ephemeral containers, or snapshot/restore per situation
5. Deterministic, idempotent seeding for local/CI/demo baselines
6. Synthetic data realism at scale — distribution fidelity and referential integrity, not just single-row validity
7. PII-safe data judgment — anonymization, pseudonymization, masking, and re-identification risk awareness
8. Golden-data and approval-workflow discipline — managing drift deliberately instead of rubber-stamping diffs
9. Cross-environment test-data strategy — parity, refresh cadence, and subsetting from local to staging
10. Diagnosing data-caused vs code-caused test failures under pressure
11. Test-data platform and tooling investment judgment — knowing when ad hoc stops scaling
12. Org-wide governance — ownership models, written standards, and auditing test-data practice across teams

## Dictionary Terms

Fixture, Factory, Builder, Seed script, Idempotent seeding, Hermetic test, Test isolation, Transactional rollback (test wrapper), Truncate-between-tests, Testcontainers / ephemeral container, Snapshot/restore (database), Synthetic data, Referential integrity (test data), Data skew / distribution fidelity, PII (personally identifiable information), Anonymization, Pseudonymization, Data masking, Re-identification risk, Golden data / golden file, Snapshot testing, Approval testing, Fixture drift, Data subsetting, Environment parity (data), Test-data-as-a-platform, Data ownership model

## Crosslinks to Existing Corpus Guides

- [writing-good-tests](../writing-good-tests/_index.md)
- [tdd](../tdd/_index.md)
- [testing-strategy](../testing-strategy/_index.md)
- [integration-e2e-testing](../integration-e2e-testing/_index.md)
- [testing-in-ci](../testing-in-ci/_index.md)
- [environments](../environments/_index.md)
- [privacy-compliance-law](../privacy-compliance-law/_index.md)
- [data-modeling](../data-modeling/_index.md)
- [relational-databases](../relational-databases/_index.md)
- [database-internals](../database-internals/_index.md)
- [docker](../docker/_index.md)
- [data-engineering-warehousing](../data-engineering-warehousing/_index.md)
- [cicd-pipelines](../cicd-pipelines/_index.md)
- [design-docs-adrs](../design-docs-adrs/_index.md)
- [quality-assurance](../quality-assurance/_index.md)
- [secrets-management](../secrets-management/_index.md)

## Missing Concept Guides

None.
