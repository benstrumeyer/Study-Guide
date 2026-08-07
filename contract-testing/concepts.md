---
title: "Contract Testing — Consumer-Driven Contracts & API Compatibility: Concepts Ladder"
tags: [contract-testing, pact, consumer-driven-contracts, api-compatibility, testing, study-guide, concepts]
---

# Contract Testing — Consumer-Driven Contracts & API Compatibility: Concepts Ladder

The route up, rung by rung — each one a short statement of the idea, expanded fully in its matching lesson.

1. **Implicit contracts** — every integration point between independently-deployed services already has an agreement about shape and behavior, written down or not; "the contract" is defined by what a real consumer depends on, not by provider intent.
2. **Breaking vs. non-breaking changes** — a working taxonomy for classifying a shape/behavior/semantic diff (field removal, type change, required-vs-optional, enum growth, renamed field, status-code change) as safe or breaking.
3. **Backward and forward compatibility** — precise definitions from both producer and consumer perspective, and how they constrain the order in which a provider and its consumers can safely deploy relative to each other.
4. **Schema as the contract artifact** — OpenAPI/JSON Schema/protobuf/GraphQL SDL as the shared source of truth for shape, schema versioning schemes, and what a schema can never capture (side effects, ordering, idempotency, business semantics).
5. **Consumer-driven contracts (CDC)** — inverting who writes the spec: the consumer's actual usage, recorded from real code, becomes the source of truth instead of a hand-written provider spec.
6. **Provider verification** — running consumer-recorded contract expectations against the real provider codebase (using provider states) in CI, so violations are caught before either side deploys.
7. **Contract tests in the test topology** — placing contract tests deliberately between integration and e2e, and understanding the specific failure mode (the shared-staging deploy standoff) they solve that unit and e2e tests can't.
8. **The contract broker and can-i-deploy** — coordination infrastructure that tracks which consumer/provider version pairs are verified-compatible per environment, and gates deploys on that instead of a shared staging environment.
9. **Automated breaking-change detection** — schema-diffing/linting tools wired into CI as a gate, plus semver enforcement, so a breaking change is caught by a machine before a human has to notice it.
10. **Async and event contract testing** — extending consumer-driven contracts to message/event boundaries via a schema registry, where there's no synchronous request to intercept and "consumer" can mean an unknown number of subscribers.
11. **The expand-contract pattern and multi-consumer deprecation** — migrating a schema in safe, ordered steps (expand, migrate consumers, contract) and running a deprecation timeline when many independent consumers can't move in lockstep.
12. **Org-wide contract governance** — ownership of provider obligations to N consumers, mandatory CI gates, deprecation SLAs, and the broker/registry as platform infrastructure that makes contract testing the organization's default, not one team's experiment.
