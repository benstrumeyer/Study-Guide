# Authorization — RBAC, ABAC & Policy-as-Code

> > From "is this user logged in?" to "can this exact caller do this exact thing to this exact object, in this tenant — and can you prove it?" — the climb from a single forgotten check to a coherent, auditable authorization architecture.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: authentication is not authorization](./lessons/L01-authn-vs-authz.md)
- [L02: the client lies: enforce on the server](./lessons/L02-server-decides.md)
- [L03: rbac: roles bundle permissions](./lessons/L03-rbac-roles-permissions.md)
- [L04: claims, scopes, and what a token can't promise](./lessons/L04-claims-scopes-tokens.md)
- [L05: idor: checking the object, not just the action](./lessons/L05-resource-level-idor.md)
- [L06: abac: decisions from attributes and context](./lessons/L06-abac-attributes-context.md)
- [L07: privilege escalation and the enforcement gap](./lessons/L07-privilege-escalation.md)
- [L08: multi-tenant isolation: the unbypassable invariant](./lessons/L08-multi-tenant-isolation.md)
- [L09: policy-as-code: separating decision from enforcement](./lessons/L09-policy-as-code.md)
- [L10: authorization architecture: model fit and auditability](./lessons/L10-authz-architecture-auditability.md)