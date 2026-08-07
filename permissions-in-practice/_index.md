# Permissions in Practice

> The fullstack authorization SEAM (above the models-focused authorization guide).

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [The Two-Place Problem](./lessons/L01-the-two-place-problem.md) | Every app answers "what may this user do?" in two places — the UI and the server — and they must come from one rule. |
| 2 | [Deny by Default](./lessons/L02-deny-by-default.md) | The server is the only real wall, the UI is just a hint, and the wall must deny unless something explicitly grants access. |
| 3 | [One Policy, One Source of Truth](./lessons/L03-one-policy-source-of-truth.md) | Pull every permission decision into one server-side policy function that both enforcement and UI call, so the two ends can't drift. |
| 4 | [Check at the Query Layer](./lessons/L04-check-at-the-query-layer.md) | Push authorization down from the route into the data access so the query returns only rows the caller may see. |
| 5 | [IDOR & Broken Object-Level Authorization](./lessons/L05-idor-broken-object-authorization.md) | The most common real-world authz bug — reading another user's record by changing an ID — and how query-layer scoping kills it by construction. |
| 6 | [Composing Scopes: Role, Org, Resource](./lessons/L06-composing-scopes.md) | A real decision is the AND of independent scopes — role-scoped, org-scoped, resource-scoped — each derived from trusted server state. |
| 7 | [Capability Endpoints](./lessons/L07-capability-endpoints.md) | Serve the client the server's own permission answers so the frontend renders from them instead of re-deriving the rules. |
| 8 | [Killing Policy Drift](./lessons/L08-killing-policy-drift.md) | Prove the enforcement path and the capability path can never disagree, because both consume one policy — and test that invariant. |
| 9 | [Testing Authorization](./lessons/L09-testing-authorization.md) | Test authz adversarially — negative cases, subject×resource×action matrices, cross-tenant fixtures, and a default-deny CI gate. |
| 10 | [The Authorization Seam](./lessons/L10-the-authorization-seam.md) | One policy layer as the sole source of truth for filtering, enforcement, and capabilities — designed as an architectural invariant, sized, audited, and explained. |
