# Environments — Local, Staging & Production Done Right

> The gap between "works on my machine" and "works for your users" is an environment strategy problem — this guide closes it.

Every bug that slips to production could have been caught earlier — if the earlier environment had been real enough. This guide covers the full topology: why environments exist, how to design the ladder from local to prod, how to keep them from drifting apart, and how to control what data, secrets, and access each tier gets. Sibling guides handle the mechanics of shipping (cicd-pipelines), safe rollouts (release-management), secret storage (secrets-management), infrastructure-as-code (terraform), containers (docker/kubernetes), and observability (slos-and-alerting) — this guide owns the environment strategy itself.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: Why Environments Exist](./lessons/L01-why-environments-exist.md) — Foundational
- [L02: The Environment Ladder — Local → Dev → Staging → Prod](./lessons/L02-the-environment-ladder.md) — Foundational
- [L03: Environment Parity (dev/prod drift and why it bites)](./lessons/L03-environment-parity.md) — Core
- [L04: Configuration & Secrets Per Environment](./lessons/L04-config-and-secrets-per-env.md) — Core
- [L05: Local Development Environments](./lessons/L05-local-dev-environments.md) — Core
- [L06: Staging That Actually Catches Bugs](./lessons/L06-staging-that-catches-bugs.md) — Applied
- [L07: Promoting Code Across Environments](./lessons/L07-promoting-across-environments.md) — Applied
- [L08: Data Across Environments](./lessons/L08-data-across-environments.md) — Applied
- [L09: Environment Isolation & Access Control](./lessons/L09-isolation-and-access.md) — Advanced
- [L10: Designing the Whole Environment Strategy](./lessons/L10-environment-strategy.md) — Architect
