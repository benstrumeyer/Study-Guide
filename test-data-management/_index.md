---
title: "Test Data Management"
type: index
tags: [testing, test-data, quality, engineering-practice, study-guide]
---

# Test Data Management

Test data is the variable most suites leave uncontrolled, and an uncontrolled variable is exactly what turns into flaky tests, stale seeds, and PII sitting in a staging database nobody meant to put there. This guide climbs from picking the right construction tool for a single object (inline literal, fixture, factory, builder) through hermetic isolation and database-reset strategy, into synthetic data at scale, PII-safe generation, golden-data discipline, and finally test data as an owned, governed platform across an organization.

## Map

- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons

1. [Test Data as a Controlled Variable](./lessons/L01-test-data-as-a-controlled-variable.md)
2. [Factories, Builders, and a Shared Test-Data Toolkit](./lessons/L02-factories-builders-shared-toolkit.md)
3. [Hermetic Tests and the Isolation Contract](./lessons/L03-hermetic-tests-isolation-contract.md)
4. [Resetting Database State Between Tests](./lessons/L04-resetting-database-state-between-tests.md)
5. [Seeding Known-Good Baselines](./lessons/L05-seeding-known-good-baselines.md)
6. [Synthetic Data at Scale](./lessons/L06-synthetic-data-at-scale.md)
7. [PII-Safe Synthetic Data](./lessons/L07-pii-safe-synthetic-data.md)
8. [Golden Data and Approval Workflows](./lessons/L08-golden-data-approval-workflows.md)
9. [Test Data Across Environments](./lessons/L09-test-data-across-environments.md)
10. [Test Data as an Organizational Platform](./lessons/L10-test-data-as-organizational-platform.md)
