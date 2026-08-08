# Mental Models to Internalize

> These reflexes are cheap to form and catastrophic to skip — internalizing them means you default to the safe move before you even name the specific risk.

---

### Before destructive action

- **Blast radius first** — Before acting, enumerate what breaks if this is wrong: which services, data, users, and downstream systems are affected. If you can't answer, stop and map it.
- **Two-way vs one-way doors** — Move fast on reversible decisions (feature flags, config changes, additive migrations); apply deliberate review to irreversible ones (drops, deletes, public API breaks, billing changes).
- **Calibrated friction** — Let caution scale with `blast_radius × irreversibility`. A one-line rename in a dev branch warrants no ceremony; a schema drop in prod warrants a runbook, a reviewer, and a rollback plan.

```mermaid
flowchart TD
    A{"Is this reversible?"} -- yes --> B["Move fast<br/>(flag, config, additive migration)"]
    A -- no --> C{"High blast radius?"}
    C -- yes --> D["Runbook + reviewer + rollback plan"]
    C -- no --> E["Light review, but still deliberate"]
```
*Caution scales with blast radius times irreversibility, not with how simple the change looks.*
- **Reversibility beats blast radius** — When two paths achieve the same goal, always take the undoable one, even if it costs an extra step (e.g., soft-delete before hard-delete, rename before drop).
- **Secure the way back before you take the risk** — Snapshot, backup, or branch first. Never begin a destructive operation without a tested rollback path (`pg_dump`, `git tag`, feature-flag off-switch confirmed working).

---

### Before changing existing systems

- **Make the change easy, then make the easy change** — Refactor the structure first (extract, rename, decouple) in a separate commit, then land the behavior change. Mixed refactor+behavior diffs are where bugs hide.
- **Chesterton's Fence** — Don't remove code, config, or behavior you don't understand. `git log -S <term>` and grep the issue tracker before deleting anything that looks dead — it probably isn't.
- **You are not the user** — Your local machine, seed data, and account permissions are not prod. Test against a staging environment with production-like data volume, permissions, and network topology before shipping.
- **Least astonishment** — If a function's behavior would surprise a competent reader of its name and signature, it is a bug. Rename, split, or document it; don't ship surprising behavior as "intended."

---

### Designing for safety

- **Least privilege** — Every credential, service account, and IAM role gets only the permissions it needs for its exact job. Never reuse a broad credential for a narrow task; scope tokens at creation time.
- **Defense in depth** — Design each layer (auth, input validation, DB constraints, network policy) as if every other layer is already compromised. Never rely on a single gate.
- **Fail closed, not open** — When a policy check errors or a config is missing, deny by default. An outage is recoverable; a security hole from an open default may not be.
- **Make illegal states unrepresentable** — Encode invariants in types, not runtime checks: use enums over stringly-typed strings, non-nullable fields over nullable + assertion, branded types over bare primitives.
- **The boring choice is usually right** — Prefer the well-understood tool with known failure modes (Postgres, S3, Redis, a proven queue) over the novel one. Known failure modes mean faster diagnosis and existing runbooks.
- **Design for the rollback, not just the rollout** — Before merging, verify the deploy can be reversed: migration has a `down` script, feature flag disables the path, old binary is compatible with the new schema (expand/contract pattern).
- **Idempotency by default** — Assume every operation runs at least twice (retries, duplicate webhooks, at-least-once queues). Use idempotency keys, `INSERT ... ON CONFLICT DO NOTHING`, and check-then-act patterns so double-execution is safe.

---

## Pre-flight checklist

Before any risky action, scan these:

- [ ] **Blast radius mapped** — do you know what breaks if this is wrong?
- [ ] **Door type confirmed** — reversible or not? If not, is review/approval done?
- [ ] **Way back secured** — snapshot/backup/branch taken and rollback tested?
- [ ] **Fence checked** — do you understand *why* the thing you're removing exists?
- [ ] **Prod parity verified** — tested against prod-like data/permissions, not just local?
- [ ] **Privilege scoped** — credentials/roles narrowed to minimum needed?
- [ ] **Fail-closed confirmed** — error path denies, not permits?
- [ ] **Rollback path exists** — `down` migration written, flag toggle confirmed, old binary compatible?
- [ ] **Idempotency held** — safe if this runs twice?
