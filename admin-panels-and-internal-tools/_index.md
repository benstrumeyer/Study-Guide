# Admin Panels & Internal Tools

> The internal surface support/ops need.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [What Internal Tools Are](./lessons/L01-what-internal-tools-are.md) | An admin panel is a privileged window into production built for staff, inverting customer-app assumptions and concentrating master-key power where it gets the least scrutiny. |
| 2 | [Every Actor Has a Name](./lessons/L02-every-actor-has-a-name.md) | Internal identity means every action traces to a specific authenticated human via SSO, never a shared admin login or team service account. |
| 3 | [Reading Production Safely](./lessons/L03-reading-production-safely.md) | Data browsing with guardrails: PII masked by default, searches scoped, results capped, object-level checks on staff, and full reveal a deliberate logged act. |
| 4 | [Acting on the Customer's Behalf](./lessons/L04-acting-on-the-customers-behalf.md) | Support write-actions (refunds, resets, overrides) done right: reason captured, confirmation, idempotency, routed through domain logic, attributed actor-and-subject. |
| 5 | [The Audit Trail](./lessons/L05-the-audit-trail.md) | An append-only, tamper-evident ledger recording who did what to whom, when, and why, beyond the reach of the staff it records, as a security control not a debug log. |
| 6 | [Least Privilege for Staff](./lessons/L06-least-privilege-for-staff.md) | Internal RBAC scoped to the minimum each job needs, sensitive actions gated, and access provisioned, deprovisioned on exit, and periodically reviewed. |
| 7 | [Safe Impersonation](./lessons/L07-safe-impersonation.md) | View-as/act-as a user the safe way: audited, scoped, time-boxed, banner-visible, consented where required, with the real actor always recoverable. |
| 8 | [Feature & Entitlement Overrides](./lessons/L08-feature-and-entitlement-overrides.md) | Per-account flags and entitlement changes without silent drift: expiry, reason, audit, and reconciliation, treating every override as visible collectable debt. |
| 9 | [Build vs Buy](./lessons/L09-build-vs-buy.md) | Choosing bespoke vs low-code admin platforms (Retool, Forest) by fit and by the blast radius of the production connection the tool holds, making it inherit your controls. |
| 10 | [Governing God-Mode](./lessons/L10-governing-god-mode.md) | The internal surface as one threat model: separation of duties, break-glass, just-in-time elevation, and blast-radius limits sized so no single click or person takes everything. |
