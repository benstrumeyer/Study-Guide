# Customer-Facing Integrations — The Route Up

Selling your product as a platform. This ladder climbs from "why would we ever let outsiders call our code" to "I own the versioning policy, the deprecation lifecycle, and the decision of whether we should have a public API at all." It builds the surface in order: first the mindset and the contract (rungs 1-2), then how you authenticate machines (3-4), how you authorize third-party apps (5-6), how you protect and complete the surface (7-8), and finally how you make it usable (9) and live with it forever (10). Each rung assumes only the ones below it. The **Handle** is the one-line mental model to carry up the ladder.

---

### Rung 1 — Platform Mindset
**Concept cluster:** Internal API vs public API-as-product; the shift from "endpoints we control" to "promises strangers depend on"; why publishing is one-way; who your invisible integrator customers are and why you can never call them back.
**Handle:** *"A public API is a product whose customers you'll never meet and can never call back."*
[Lesson →](./lessons/L01-platform-mindset.md)

### Rung 2 — The Public Contract
**Concept cluster:** Designing the API surface for strangers; resource and URL design; stable identifiers; consistency, predictability, pagination; what to expose vs keep private; designing now for the evolution you'll need later.
**Handle:** *"You're designing a UI — the users just happen to be code."*
[Lesson →](./lessons/L02-designing-the-public-contract.md)

### Rung 3 — API Keys
**Concept cluster:** The simplest credential; issuing keys; live vs test keys; key prefixes; storing only a hash of the secret; machine-to-machine (first-party) access; how a key rides on a request.
**Handle:** *"A key is a password for a program: long, secret, and revocable."*
[Lesson →](./lessons/L03-api-keys.md)

### Rung 4 — Secret Rotation
**Concept cluster:** Keys leak — in git, in logs, in Slack; the credential lifecycle; overlapping active keys for zero-downtime rotation; revocation; expiry; leaked-credential scanning and auto-revoke.
**Handle:** *"Assume every key leaks; the only question is whether you can swap it without downtime."*
[Lesson →](./lessons/L04-secret-rotation.md)

### Rung 5 — The OAuth App Model
**Concept cluster:** When the caller is a third-party app acting on your user's behalf, not the user's own key; OAuth app registration; client ID and secret; the authorization code flow; consent screens; access vs refresh tokens; three-legged delegated access.
**Handle:** *"API keys are 'this is me'; OAuth is 'this app may act as me.'"*
[Lesson →](./lessons/L05-oauth-app-model.md)

### Rung 6 — Scopes & Least Privilege
**Concept cluster:** Granular permissions for integrators; scopes on tokens; consent granularity; least privilege as the default; incremental authorization; why a god-token is a liability for you and the integrator both.
**Handle:** *"Ask for the keys to one room, not the whole building."*
[Lesson →](./lessons/L06-scopes-and-least-privilege.md)

### Rung 7 — Limits & Quotas
**Concept cluster:** Rate limits and quotas for a public API; per-app and per-key fairness so one integrator can't starve the rest; mapping limits to plan tiers; 429s and Retry-After as a contract. Cross-links the Rate Limiting & Quotas guide.
**Handle:** *"Every integrator is a stranger with a for-loop — cap them before they cap you."*
[Lesson →](./lessons/L07-limits-and-quotas.md)

### Rung 8 — Webhooks Out
**Concept cluster:** The outbound half of the platform — pushing events to integrators so they stop polling; webhook subscriptions; signed payloads; at-least-once delivery as your commitment. Cross-links the Webhooks guide (provider side).
**Handle:** *"Don't make them poll for news — call them when it happens."*
[Lesson →](./lessons/L08-webhooks-out.md)

### Rung 9 — Developer Experience
**Concept cluster:** The product wrapped around the API — a sandbox environment with seed data; SDKs in the languages integrators actually use; reference docs and quickstarts; a changelog integrators can subscribe to; time-to-first-successful-call as the metric that matters.
**Handle:** *"The API is the engine; docs, SDKs, and a sandbox are the whole car."*
[Lesson →](./lessons/L09-developer-experience.md)

### Rung 10 — Versioning & the Long Game
**Concept cluster:** The architect view — a versioning policy you can live with; breaking vs non-breaking changes; the deprecation lifecycle (announce, Sunset header, migrate, remove); backward-compatibility commitments; the ongoing support and on-call burden of a public API; the org decision of whether to have one at all.
**Handle:** *"Every endpoint you ship is a promise you can't take back — plan how you'll break it."*
[Lesson →](./lessons/L10-versioning-and-the-long-game.md)
