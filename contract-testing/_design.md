# Design Spec — Contract Testing — Consumer-Driven Contracts & API Compatibility

Source: `contract-testing.json` · cluster: **testing**

**Scope:** consumer-driven contracts (Pact), provider verification, schema/contract compatibility, backward/forward compatibility, breaking-change detection across service boundaries.

## Concepts ladder (12 rungs → mapped to 10 lessons)
1. Implicit contracts
2. Breaking vs. non-breaking changes
3. Backward and forward compatibility
4. Schema as the contract artifact
5. Consumer-driven contracts (CDC)
6. Provider verification
7. Contract tests in the test topology
8. The contract broker and can-i-deploy
9. Automated breaking-change detection
10. Async and event contract testing
11. The expand-contract pattern and multi-consumer deprecation
12. Org-wide contract governance

## Lessons (10)

| # | Title | One-line | Artifact |
|---|---|---|---|
| 1 | The Contract You Never Signed | Recognizing that two independently-deployed services already have an implicit agreement about shape and behavior, and that "breaking" is defined by what a real consumer depends on, not by provider intent. | A contract inventory doc for one real integration point: every field, status code, header, and behavior a specific consumer's code actually reads or relies on, sourced by reading the consumer's code rather than the provider's docs, flagging what isn't captured in any written spec. |
| 2 | Breaking vs. Non-Breaking — A Taxonomy for Change | Building a working taxonomy of shape/behavior/semantic changes so any diff can be classified as breaking, safe, or "depends on the consumer" before it ships, backed by a first pass at automated schema-diff tooling. | A breaking-change classification worksheet run against 8-10 real historical PRs to a shared API/schema, each marked breaking/safe/depends with the specific consumer behavior affected, plus the same diffs run through a schema-diff tool to see where automation agrees or disagrees with the manual call. |
| 3 | Compatibility Has Two Directions — And an Order to Deploy In | Defining backward and forward compatibility precisely from both producer and consumer sides, and using the expand-contract pattern to sequence a rolling deploy so no version combination in flight ever breaks. | An expand-contract deploy plan for one real schema change: the release sequence (expand, migrate consumers, contract), which compatibility direction must hold at each step, and the exact provider/consumer deploy order that keeps every intermediate state safe. |
| 4 | Schemas Are the Artifact, Not the Contract | Writing a formal schema (OpenAPI, protobuf, JSON Schema, or GraphQL SDL) as the shared source of truth for shape and versioning it deliberately, while naming exactly what a schema alone can't capture about behavior. | A versioned schema document for one real endpoint, plus a short "behavioral contract" appendix listing the rules the schema doesn't express — side effects, ordering guarantees, idempotency, rate limits, error semantics. |
| 5 | Consumer-Driven Contracts — Let the Consumer Write the Spec | Writing a consumer-side Pact test that records what a real consumer actually calls and expects, inverting the traditional model where the provider hands down a spec nobody re-checks against reality. | A working Pact consumer test plus its generated pact file for one real API call the consumer's code actually makes. |
| 6 | Provider Verification — Prove the Real Server Honors It | Running consumer-recorded contract files against the actual provider codebase in CI, using provider states to prove the real server — not a mock of it — honors every consumer's recorded expectations. | A provider verification test wired into CI that pulls the pact(s) from L5, sets up the named provider states, and runs them against the provider's real request handlers, passing or failing on real behavior. |
| 7 | Where Contract Tests Live in the Test Topology | Placing contract tests deliberately in the suite's topology to solve the specific failure mode — the shared-staging deploy standoff — that neither fast unit tests nor slow, fragile e2e tests solve. | A test-topology diagram for one real multi-service system showing where contract tests sit relative to unit/integration/e2e, which CI stage runs them, and which existing staging/e2e tests they make redundant. |
| 8 | The Broker and Can-I-Deploy | Standing up a contract broker that tracks which consumer and provider versions are verified-compatible in which environment, and gating deploys on a can-i-deploy check instead of a shared staging environment. | A contract broker configuration (self-hosted Pact Broker or equivalent) with environment tagging, plus a can-i-deploy CI gate wired into a real or representative pipeline that blocks a deploy when the target version pair isn't verified compatible. |
| 9 | Contracts Beyond Request/Response | Extending contract testing to asynchronous event/message boundaries via a schema registry, and sequencing a breaking change across many independent consumers with a deprecation timeline none of them are blindsided by. | An async contract test for one event/message schema (producer-side publish contract plus consumer-side subscribe contract) checked against a schema registry, plus a deprecation timeline for one real multi-consumer breaking change naming every known consumer, their migration deadline, and the sunset mechanism. |
| 10 | Architecting Contract Testing Across an Organization | Designing the org-wide policy — ownership of provider obligations, mandatory CI gates, deprecation SLAs, and broker-as-platform investment — that makes contract testing the organization's default way of agreeing on change, not one team's experiment. | A one-page org contract-testing standard: who owns provider obligations to N consumers, which CI gates are mandatory and where, the deprecation SLA, the broker/registry as platform infrastructure, the outcome metrics you'll judge by, and a short economic defense of the practice to a deadline-pressured executive. |

## Rubric dimensions (12)
1. Recognizing implicit contracts at integration points you didn't design
2. Classifying a change as breaking, non-breaking, or "depends on the consumer"
3. Reasoning about backward/forward compatibility and safe deploy ordering
4. Writing and versioning formal schemas, and naming what they can't capture
5. Writing consumer-driven contract tests grounded in real consumer code
6. Running provider verification against real, not mocked, provider behavior
7. Placing contract tests correctly within a suite's overall test topology
8. Operating a contract broker and can-i-deploy deployment gating
9. Automating breaking-change detection as a CI gate
10. Extending contract testing to async/event boundaries and many consumers at once
11. Sequencing multi-consumer migrations with the expand-contract pattern and a deprecation policy
12. Setting org-wide contract ownership, governance, and the economic case for it

## Dictionary terms (22)
Consumer-driven contract (CDC), Pact / pact file, Provider verification, Provider state, Contract broker, Can-i-deploy, Breaking change, Non-breaking (backward-compatible) change, Backward compatibility, Forward compatibility, Schema versioning, Semantic versioning (semver) for APIs, Schema artifact (OpenAPI / JSON Schema / protobuf / GraphQL SDL), Expand-contract pattern, Deprecation window / sunset header, Schema registry (e.g., Confluent/Avro), Tolerant reader, Shared-staging deploy standoff, Breaking-change linter (openapi-diff / buf breaking / graphql-inspector), Contract test, Consumer version selector / deployment tag, Bounded context (integration boundary).

## Existing-guide crosslinks (12)
[testing-strategy](../testing-strategy/_index.md), [integration-e2e-testing](../integration-e2e-testing/_index.md), [microservices](../microservices/_index.md), [api-design](../api-design/_index.md), [api-design-beyond-rest](../api-design-beyond-rest/_index.md), [distributed-systems](../distributed-systems/_index.md), [message-queues](../message-queues/_index.md), [cicd-pipelines](../cicd-pipelines/_index.md), [release-management](../release-management/_index.md), [domain-driven-design](../domain-driven-design/_index.md), [testing-in-ci](../testing-in-ci/_index.md), [writing-good-tests](../writing-good-tests/_index.md).

## Missing concept guides
None flagged.
