# Production & Deployments

> A deploy is the moment your code meets real traffic and real data — mistakes here are asymmetric: a five-minute shortcut can create an hours-long outage you cannot reverse while users are watching.

---

### Deploy mechanics

- **Friday-afternoon or freeze-window deploys** — Schedule ships outside freeze windows and before Thursday EOD; if you must deploy Friday, ensure on-call is staffed and rollback is pre-staged.
- **No documented rollback plan** — Before every deploy, write down the exact rollback steps (git revert SHA, feature-flag flip, or re-deploy prior image) and confirm they work in staging; paste the plan into the deploy ticket.
- **Shipping without watching the deploy** — Stay live in your observability dashboard (error rate, latency p99, key business metrics) for at least 15 minutes post-deploy; set an alert threshold before you ship.
- **Big-bang 0-to-100% rollout with no canary** — Use a canary or progressive rollout (1% → 10% → 50% → 100%) with automated rollback triggers on error-rate spike; never go straight to full traffic for a risky change.

```mermaid
flowchart TD
    A["Deploy to 1% of traffic"] --> B{"Error rate spike?"}
    B -- yes --> R["Auto-rollback"]
    B -- no --> C["Ramp to 10%"]
    C --> D{"Error rate spike?"}
    D -- yes --> R
    D -- no --> E["Ramp to 50%"]
    E --> F{"Error rate spike?"}
    F -- yes --> R
    F -- no --> G["Ramp to 100%"]
```
*Each rollout stage gates on error-rate before advancing to the next.*
- **Irreversible prod operations without a dry-run** — Run with `--dry-run` (or equivalent) first, capture the output, confirm it matches intent, then execute for real; applies to migrations, bulk scripts, and infrastructure changes.
- **Manual SSH production changes** — All prod changes go through CI/CD or an audited run-book; if a hotfix truly requires SSH, immediately codify it in a follow-up commit so config drift doesn't persist.
- **Staging that diverges from prod** — Staging must mirror prod's infra tier, env vars, data shape (anonymized), and dependency versions; treat staging drift as a P2 bug.

---

### Database operations

- **DELETE/UPDATE without WHERE** — Always write a matching `SELECT` with the same `WHERE` clause first and verify the row count; wrap destructive statements in a transaction and `ROLLBACK` unless the output looks right.
- **N+1 queries that pass in dev** — Profile with real prod-scale data before merging; instrument queries with an APM tool and enforce a query-count assertion in integration tests for hot paths.
- **SELECT \* in production code** — Enumerate columns explicitly (`SELECT id, email, created_at …`); `SELECT *` silently fetches new columns added later, breaking serialization and leaking sensitive fields.
- **Connection-pool starvation from leaked or long-held connections** — Set explicit `pool_timeout` and `statement_timeout`; always release connections in `finally` blocks or use a context manager; alert on pool saturation > 80%.
- **No tested backups** — Restore from backup to a staging environment on a defined schedule (weekly minimum); a backup you haven't restored is an untested hypothesis.
- **Backups in the same account/region as prod** — Ship backups cross-account and cross-region; prod account compromise or regional outage must not also destroy your recovery path.
- **No point-in-time recovery (PITR)** — Enable PITR on every prod database; verify the retention window covers your longest incident detection lag (typically 7–30 days).

---

### Caching

- **Cache with no invalidation story** — Define cache invalidation at design time: event-driven purge, TTL ceiling, or version-keyed cache keys (e.g. `user:{id}:v{schema_version}`); "we'll figure it out later" means stale data in prod forever.
- **Thundering herd on cache miss** — Use probabilistic early expiration, a mutex/lock on the first re-fill request, or a background refresh pattern so a cold cache doesn't flood the origin with simultaneous queries.

---

## Pre-flight checklist

Before any risky deploy or prod operation, scan this list:

- [ ] **Deploy timing** — Outside freeze window; not Friday afternoon; on-call aware.
- [ ] **Rollback plan** — Written, tested in staging, linked in the deploy ticket.
- [ ] **Monitoring open** — Dashboard live; alert thresholds set before you click deploy.
- [ ] **Canary configured** — Progressive rollout enabled for high-risk changes; auto-rollback trigger on error spike.
- [ ] **Dry-run passed** — Irreversible scripts run with `--dry-run` first; output confirmed.
- [ ] **No SSH drift** — No manual prod changes; any hotfix committed immediately after.
- [ ] **Staging parity** — Staging matches prod infra, env, and data shape.
- [ ] **SELECT before DELETE/UPDATE** — Row count verified; wrapped in transaction.
- [ ] **No N+1 / no SELECT \*** — Queries profiled at scale; columns enumerated.
- [ ] **Connection pool health** — Timeouts set; no leaked connections in new code paths.
- [ ] **Backups verified** — Recent restore test passed; backups cross-account/cross-region.
- [ ] **PITR enabled** — Point-in-time recovery on, retention window confirmed.
- [ ] **Cache invalidation defined** — TTL or purge strategy documented before merge.
- [ ] **Thundering herd mitigation** — Lock/early-expiry pattern in place for high-traffic caches.
