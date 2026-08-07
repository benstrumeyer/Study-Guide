# Customer-Facing Integrations

> Selling your product as a platform.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Platform Mindset](./lessons/L01-platform-mindset.md) | Why a public API is a product with invisible customers you can never call back, and why publishing is a one-way door. |
| 2 | [The Public Contract](./lessons/L02-designing-the-public-contract.md) | Designing an API surface strangers can use without asking you questions — resources, identifiers, pagination, and what to hide. |
| 3 | [API Keys](./lessons/L03-api-keys.md) | The simplest credential: issuing live vs test keys, prefixing them, storing only a hash, and giving programs revocable access. |
| 4 | [Secret Rotation](./lessons/L04-secret-rotation.md) | Assuming every key leaks — overlapping keys for zero-downtime rotation, revocation, expiry, and leaked-credential scanning. |
| 5 | [The OAuth App Model](./lessons/L05-oauth-app-model.md) | Letting a third-party app act on a user's behalf via OAuth app registration, the authorization code flow, consent, and tokens. |
| 6 | [Scopes & Least Privilege](./lessons/L06-scopes-and-least-privilege.md) | Granular, least-privilege permissions for integrators via scopes, consent granularity, and incremental authorization. |
| 7 | [Limits & Quotas](./lessons/L07-limits-and-quotas.md) | Per-app and per-key limits and quotas so one integrator can't starve the rest; mapping limits to plans and returning honest 429s. |
| 8 | [Webhooks Out](./lessons/L08-webhooks-out.md) | The outbound half of the platform — pushing signed, at-least-once events to integrators so they stop polling. |
| 9 | [Developer Experience](./lessons/L09-developer-experience.md) | The product around the API: a seeded sandbox, SDKs, reference docs, quickstarts, and a changelog that shorten time-to-first-call. |
| 10 | [Versioning & the Long Game](./lessons/L10-versioning-and-the-long-game.md) | Architect-level governance: a versioning policy, a full deprecation lifecycle, backward-compat commitments, and the support burden of a public API. |
