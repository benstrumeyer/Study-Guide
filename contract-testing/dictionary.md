---
title: "Contract Testing — Consumer-Driven Contracts & API Compatibility: Dictionary"
tags: [contract-testing, pact, consumer-driven-contracts, api-compatibility, testing, study-guide, dictionary]
---

# Contract Testing — Consumer-Driven Contracts & API Compatibility — Dictionary

Every term used across the ten rungs of this guide, defined in plain English.

---

**Backward compatibility**: A new provider version doesn't break existing consumers still running old code — old consumer code can call the new provider version without modification. It's the compatibility direction that lets a provider deploy ahead of its consumers.

**Bounded context (integration boundary)**: A boundary around a domain model where terms and rules have one consistent meaning; crossing it into another team's or service's model is exactly where an implicit contract needs to become explicit. Contract testing targets these boundaries specifically, not internal module seams.

**Breaking change**: A change to shape or behavior that at least one real consumer's existing code cannot tolerate — a field removal, a type change, a newly-required field, a renamed field, or a changed status code the consumer actually depends on. Whether a change is breaking is defined by real consumer usage, not by provider intent.

**Breaking-change linter (openapi-diff / buf breaking / graphql-inspector)**: A tool that diffs two versions of a schema and flags changes that violate compatibility rules, run automatically in CI. It automates the taxonomy of breaking vs. non-breaking so violations are caught by a machine before a human notices.

**Can-i-deploy**: A CI check, usually run against a contract broker, that answers "is this version of my service safe to deploy given the currently-deployed versions of everything it talks to?" It blocks a deploy when the target version pair hasn't been verified compatible.

**Consumer-driven contract (CDC)**: A contract whose source of truth is the consumer's actual usage of a provider, recorded from real consumer code, rather than a hand-written provider spec. It inverts the traditional model so the provider verifies against what consumers really call, not what someone assumed they'd call.

**Consumer version selector / deployment tag**: A label (often a git branch, environment name, or version tag) attached to a recorded contract or a deployment, used by the broker and can-i-deploy to determine which consumer and provider versions are currently compatible in which environment.

**Contract broker**: Coordination infrastructure (e.g., a self-hosted Pact Broker) that stores published contracts and verification results, tags them by environment, and answers can-i-deploy queries. It replaces a shared staging environment as the place compatibility is proven.

**Contract test**: A test that verifies two independently-deployed components agree on their interface, sitting deliberately between integration and end-to-end tests in the suite's topology. It catches integration breakage without requiring both sides to be deployed and running together.

**Deprecation window / sunset header**: A published time period and, often, an HTTP header signaling that a field, endpoint, or event schema is going away, giving every known consumer a deadline to migrate before the old shape is removed.

**Expand-contract pattern**: A three-step migration sequence — expand (add the new shape alongside the old), migrate (move consumers to the new shape one at a time), contract (remove the old shape) — that keeps every intermediate deploy state compatible for a rolling, multi-consumer change.

**Forward compatibility**: An old provider version, or an old consumer, can safely handle data produced by a newer version — code written today keeps working when it later encounters payloads shaped by a newer schema. It's the direction that lets a schema evolve ahead of every reader understanding the new fields.

**Non-breaking (backward-compatible) change**: A change that every existing consumer's code continues to work against unmodified — an added optional field, a widened enum, a newly-tolerated extra value. Safe to ship without coordinating a lockstep consumer deploy.

**Pact / pact file**: Pact is the most widely used consumer-driven contract testing framework; a pact file is the JSON artifact it generates from a consumer test, recording the exact requests a consumer makes and the responses it expects, later replayed against the real provider in verification.

**Provider state**: A named precondition ("user 123 exists", "cart is empty") that a provider verification test sets up on the real provider before replaying a consumer's recorded interaction, so the interaction is checked against realistic data rather than an empty database.

**Provider verification**: Running a consumer's recorded contract expectations against the real provider codebase — not a mock of it — in CI, using provider states, so a violation is caught before either side deploys.

**Schema artifact (OpenAPI / JSON Schema / protobuf / GraphQL SDL)**: A formal, machine-readable document describing the shape of an API or message — its fields, types, and required-vs-optional structure — serving as the shared source of truth for that shape, though not for the behavior around it.

**Schema registry (e.g., Confluent/Avro)**: A service that stores and versions the schemas used on message/event topics, enforcing compatibility rules on producers and consumers who publish or read from those topics, since there's no synchronous request to intercept the way Pact intercepts an HTTP call.

**Schema versioning**: A deliberate scheme (e.g., embedding a version in the URL, header, or schema itself) for evolving a schema over time while making clear which version is in play, distinct from semver, which versions the API as a whole.

**Semantic versioning (semver) for APIs**: Encoding compatibility intent in a version number — a major bump for breaking changes, minor for backward-compatible additions, patch for fixes — and enforcing that convention so a version number alone signals whether an upgrade is safe.

**Shared-staging deploy standoff**: The failure mode where multiple teams contend for one shared staging environment to prove their changes work together, creating a bottleneck and false confidence since only one combination of versions can be tested at a time. Contract tests solve this by letting each side verify compatibility independently, without a shared environment.

**Tolerant reader**: A consumer implementation that only reads the fields it actually needs and ignores unknown or additional fields, so it survives non-breaking provider changes automatically instead of breaking on any shape it doesn't recognize.
