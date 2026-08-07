# Data safety, dual-run, and reconciliation

> The discipline that separates a migration from an incident is not the cutover — it's whether you can prove, in numbers, that both sides agree.

**Tier:** Advanced
**Lesson handle:** `L08-dual-run-and-reconciliation`

## TL;DR

- Dual-write (application writes to old and new simultaneously) is tempting and dangerous — two writes are not a transaction, and every failure mode (partial write, reordering, duplicate retry) corrupts silently, not loudly.
- Dual-read with comparison, and shadow traffic (replaying real production reads against the new system without exposing users to it), find divergence without risking a write-side incident.
- Reconciliation is a deliverable, not a QA afterthought: row counts, per-table checksums, and business control totals (total market value, count of open orders) run on a *schedule*, not once at cutover.
- Tolerance — what counts as an expected difference versus a break — must be defined and signed off by the business owner *before* you run the comparison, or every explanation becomes a rationalization invented to make an uncomfortable number go away.
- The rollback plan is written and rehearsed before cutover, with a pre-committed trigger condition and a named owner who pulls it — not a judgment call made by whoever is awake at 3am.
- Restore your backups on the target platform and time it, before you need it. An untested backup is a hypothesis, not a control.
- The failure that ends careers is not the corrupted migration — that one gets caught. It's the *undetected* one: a green dashboard measuring uptime while the two systems have quietly disagreed since go-live, discovered at quarter-end after the source system is gone.
- In a regulated wealth-management shop, the reconciliation pack — signed tolerance sheet, control totals, sign-offs — often outlives the migration itself as the artifact that proves to auditors nothing was lost.

## Intuition

Picture two accountants closing the same set of books independently, then comparing totals before either one is allowed to file. That's reconciliation. Nobody trusts either accountant's individual arithmetic — the trust comes from the fact that two independent processes landed on the same number, and where they didn't, someone can point at the specific line and say "that's the rounding convention, that's expected" or "that's a missing transaction, that's not."

Dual-write is the opposite instinct, and it feels obviously right the first time someone proposes it: "just have the app write to both databases during the transition, then we're always in sync." It's the accounting equivalent of one bookkeeper trying to write the same entry into two ledgers at once, by hand, under time pressure, while the business keeps operating. Sometimes the pen skips on the second ledger. Sometimes the two ledgers are written in a different order and a report run at the wrong moment sees an entry in one but not the other. Sometimes the same entry gets written twice into the second ledger because the network hiccuped and the retry didn't know the first attempt had actually landed. None of this rings an alarm. The bookkeeper looks calm all day. The gap surfaces three months later when someone reconciles against a bank statement — which, in your world, is quarter-end, after you've already decommissioned the on-prem source and shredded the tapes.

That's the whole lesson: dual-write is doing the risky thing twice and hoping. Dual-read-and-compare, shadow traffic, and scheduled reconciliation are doing the safe thing — comparing — as the actual control, and treating "does it match" as a first-class, monitored, escalating signal rather than a one-time exit check.

## What's actually happening

### Why dual-write is a trap

Dual-write means the application, on every write path, issues a write to the legacy system and a write to the new system, either synchronously or via some fan-out (a message, a trigger, a CDC feed). It looks like belt-and-suspenders. It is actually two independent points of failure glued together with an implicit assumption that they'll both succeed or both fail together. They won't, because there is no cross-system transaction:

- **Partial writes.** Write A to legacy succeeds; write B to the new system times out, or the connection drops, or the new system rejects it because a constraint that didn't exist in the legacy schema does exist in the new one. Now the two systems disagree about a fact, and neither one *knows* it disagrees — each thinks its own write succeeded (or failed) and moves on.
- **Ordering.** Two writes hitting the same entity in quick succession (an order amended twice in one second) can arrive at the legacy system in one order and the new system in the other, because they took different code paths, queues, or network routes. If the new system doesn't enforce the same ordering guarantee (say, an event bus with at-least-once delivery and no per-key sequencing), you get a last-write-wins race whose winner differs between the two systems.
- **Idempotency.** Anything that retries — and everything retries, eventually, because networks are unreliable — must not double-apply. A retried "credit $500" that isn't idempotent becomes "credit $1000" on whichever system saw the duplicate. This is a correctness bug independent of migration, but dual-write doubles your surface area for it because now two systems must each independently get idempotency right, and they usually don't get it wrong in the same way, which is precisely what makes the divergence invisible to a same-system audit.
- **Two writes are not a transaction.** This is the sentence to actually say to a sponsor who's excited about dual-write as "extra safety." A database transaction gives you atomicity within one engine's write-ahead log. The moment the second write crosses a network boundary to a different engine, you have given up atomicity and you are now doing distributed writes without a distributed transaction coordinator (and even two-phase commit across heterogeneous systems, if you built it, is its own reliability project you almost certainly don't want to take on for a temporary migration bridge).

None of this means dual-write is never used — CDC-based dual-write pipelines are a real pattern for online cutover (see [database-migrations-schema-evolution](../../database-migrations-schema-evolution/_index.md) for the mechanics). It means: if you use it, you assume it will silently diverge, and reconciliation is the only thing standing between that assumption and reality.

### Dual-read and shadow traffic: comparison without write risk

The safer sibling is **dual-read with comparison**: for a sampled or full set of read requests, query both the old and new systems and diff the results, without ever writing to the new system from the live application (the new system's data arrives via whatever one-directional sync — CDC, scheduled ETL, log shipping — you've chosen as the actual migration mechanism). This tells you whether the new system, fed by your sync pipeline, is producing answers that agree with production, without introducing a new write path that can itself fail.

**Shadow traffic** takes this further: replay real production requests (or a sampled/anonymized copy of them) against the new system in parallel with production serving the real user, and diff the responses, without ever showing the shadow response to the user. This is how you load-test correctness and performance under real traffic shape before the new system carries a single real user. The mechanics are usually a copy of inbound requests forked at a proxy or facade layer (see the routing facade in [L07](./L07-strangler-fig-incremental.md)), fired at the new system asynchronously, with the response thrown away except for the comparison log. Latency of the shadow path must never block the real response — if shadow calls are synchronous and slow, you've just added latency to production for a system nobody is using yet.

The catch with both dual-read and shadow traffic: they only tell you about *reads*, and only about the requests you actually exercised. A read comparison that only hits the happy path (view an account, view current positions) will not catch a divergence in a rarely-hit batch calculation (month-end accrual, a cost-basis recompute triggered only on specific corporate actions). That gap is exactly why reconciliation has to operate at the data layer too, not just the API-response layer.

### Reconciliation as a first-class deliverable

Reconciliation means comparing the *data*, independent of any application code path, at multiple levels of granularity:

1. **Row counts** — per table, per day, per partition. Cheap, fast, catches gross failures (a batch job that silently dropped rows, a filter that excluded a status you didn't know existed).
2. **Per-table checksums** — a hash or aggregate (`CHECKSUM_AGG`, `HASHBYTES` over concatenated columns, or an application-level digest) over each table's rows, compared old vs. new. Catches content drift that row counts miss — same number of rows, different values.
3. **Business-level control totals** — the number that actually means something to the business owner, independent of table structure: total market value across all positions, total number of open orders, total cash balance by account, count of active client relationships. This is the level a compliance officer or portfolio accountant can actually sanity-check against a source they trust (a custodian statement, a prior EOD report), and it's the level that survives a schema change between old and new — row counts and checksums assume comparable structure; control totals just assume comparable meaning.

Run all three **on a schedule**, not once. A single reconciliation run at cutover proves the systems agreed *at that instant*. It says nothing about whether the sync mechanism keeps them agreeing under real load, real edge cases, and real passage of time — a nightly batch job that recomputes something, a corporate action processed only on ex-date, a leap-second-adjacent settlement date. Schedule the reconciliation to run daily (or per business-cycle) throughout the dual-run period, and keep running it for a defined soak period after cutover, before the old system is decommissioned.

```mermaid
sequenceDiagram
    participant Prod as Legacy System (source of truth)
    participant Sync as Sync Pipeline (CDC / DMS / ETL)
    participant New as New System (Azure target)
    participant Recon as Reconciliation Job (scheduled)
    participant Owner as Business Owner

    Prod->>Sync: Change data capture / log shipping
    Sync->>New: Apply changes
    loop Every scheduled run
        Recon->>Prod: Row counts, checksums, control totals
        Recon->>New: Row counts, checksums, control totals
        Recon->>Recon: Diff against signed tolerance sheet
        alt Within tolerance
            Recon->>Owner: Green — logged, archived
        else Outside tolerance
            Recon->>Owner: Red — named owner paged, investigated before next run
        end
    end
```
*Reconciliation runs continuously through dual-run, not once at cutover — each run diffs against a pre-signed tolerance sheet, and a break pages a named owner rather than just tinting a dashboard.*

### Tolerance defined before measurement

This is the part that gets skipped under deadline pressure, and it's the part that makes the difference between a reconciliation pack that means something and one that's theater. Before you run the first real comparison, sit down with the business owner and enumerate every category of difference you *expect* to see and why it's harmless:

- Timestamps that differ by the sync pipeline's replication lag (a few seconds to a few minutes, depending on mechanism).
- Identity column values — if the new system regenerates surrogate keys or the identity seed restarts, the *values* differ even though the *rows* correspond one-to-one; reconcile on a business key, not the surrogate.
- Floating-point formatting or rounding differences introduced by a different numeric type or a different client library's serialization (a value stored as `decimal(18,4)` in SQL Server rendering with different trailing-zero behavior through a different ORM).
- Soft-deleted or archived rows that the new schema represents differently (a status flag versus a separate archive table).

Write this down as an **expected-difference list** and get the business owner to sign it — literally, a document with a signature block, dated before the first comparison run they see numbers from. The reason this order matters is not process theater: a tolerance defined *after* looking at the actual gap is not a tolerance, it's a rationalization. "Oh, that 0.3% variance in total market value is probably just rounding" said after seeing 0.3% is a guess dressed as an explanation. The same sentence said and signed before anyone has run the comparison, based on genuinely understanding the numeric type change, is an actual control. If a difference shows up that isn't on the pre-signed list, that's not a rounding error until someone traces it to a specific, named cause and gets the owner to extend the sheet — it defaults to "break" until proven otherwise, not the reverse.

### Rollback: written and rehearsed, not improvised

The rollback plan is a companion document to the reconciliation pack, and it has three non-negotiable properties:

- **Written before cutover**, not drafted the night something goes wrong. It names the exact steps to reverse the flip — DNS back to the old endpoint, connection strings repointed, the sync pipeline reversed or paused, the old system re-armed for read/write — in the same numbered, timed, owned format as the cutover runbook itself (see [L09](./L09-cutover.md)).
- **A pre-committed trigger**, defined as an observable condition, not a feeling: "if the control-total reconciliation does not match within tolerance by 04:00, we roll back" — not "we'll see how it feels at 4am." Sunk-cost bias is real and predictable: the team that's been awake since midnight and is two hours from declaring victory will rationalize a borderline number in exactly the way the pre-signed tolerance sheet was designed to prevent. Deciding the trigger in daylight, before anyone is tired or invested, is the entire point.
- **A named owner** who has the authority to pull the trigger and is not the same person emotionally invested in the cutover succeeding on schedule — often a separate risk or operations sign-off role, precisely so the decision doesn't get made by the person who most wants to avoid making it.

Rehearsal means actually running the rollback steps against a rehearsal environment, timing them, and finding out the DNS TTL you assumed was 300 seconds is actually cached for an hour somewhere upstream, or that repointing the connection string requires an app restart that itself takes eleven minutes you didn't budget. You want to learn that in a rehearsal, not during the one night it matters.

### Backups you have actually restored

A backup that has never been restored is an assertion, not a control. On this engagement specifically: take a backup of the source SQL Server database, restore it onto the *target* platform (Azure SQL Managed Instance, SQL Server on an Azure VM, whichever you landed on per [L04](./L04-migrating-the-database.md)), and measure how long that actually takes. This matters for two separate reasons. First, restore time is an input to your rollback and cutover timing — if `db_owner`-level restore-from-backup is part of any recovery path, you need the real number, not the vendor's marketing number, because target-platform restore performance (storage tier, log throughput, network egress if restoring across regions) genuinely differs from on-prem. Second, doing the restore at least once surfaces the boring failure modes early: a backup that was taken with a compatibility level the target doesn't support, a missing credential the restore job needs, a permission the automation account doesn't have yet. Better to find that in week three of the project than at 2am on cutover night.

### The real failure mode: undetected, not corrupted

Say this plainly to sponsors, because it's counterintuitive to people who think of migration risk as "did the data get corrupted": the migration that actually damages the firm is rarely the one that visibly breaks. A broken migration gets noticed — a report won't run, a login fails, someone calls the help desk. It gets fixed, possibly under duress, but it gets fixed.

The dangerous one is the migration that *looks* fine. Availability dashboards are green because they measure uptime and response time, not agreement between systems. The application works. Users log in, place orders, view balances, and everything renders. And underneath, some narrow but consequential slice of data has been quietly wrong since go-live — a batch process that runs only on the 15th and silently double-counts a corporate action, a currency conversion that rounds differently in a way that compounds over a quarter, a status flag that maps incorrectly for one product type that happens to be low-volume. Nobody notices because nothing throws an error. It surfaces at quarter-end, when someone reconciles the new system's numbers against a custodian statement or an audited external source — by which point the legacy system has been decommissioned, the team that built the migration has moved to the next engagement, and there's no independent second source left to explain the gap.

This is why reconciliation has to be scheduled and ongoing through the dual-run period and into a defined soak window after cutover, and why it has to be the artifact you protect, not the one you skip when the deadline is tight. In a regulated wealth-management context specifically, this reconciliation pack — the tolerance sheet, the signed sign-offs, the scheduled run history, the named escalation owner — is very often the single most valuable deliverable to come out of the migration, more valuable to an auditor eighteen months later than the migration runbook itself, because it's the thing that proves, with evidence rather than assertion, that client assets were accounted for correctly through the transition.

## The workflow (copy this)

1. **Define the comparison surface.** For each system in scope, list the tables, the business entities they represent, and which ones matter for control totals versus which are operational/log tables that don't need business-level reconciliation.
2. **Draft the expected-difference list** with the business owner, before any comparison runs. Cover timestamps, identity/surrogate keys, numeric formatting, and known structural differences. Get it signed and dated.
3. **Choose your sync mechanism** (CDC, DMS continuous sync, log shipping, scheduled ETL) as the one-directional path keeping the new system current — don't default to application-level dual-write unless you've explicitly accepted its failure modes and built idempotent, ordered writes on both sides.
4. **Stand up dual-read comparison** for a representative slice of read traffic, and **shadow traffic replay** for the highest-value or highest-risk endpoints, logging every divergence without exposing shadow responses to users.
5. **Build the reconciliation job**: row counts, per-table checksums keyed on business key (not surrogate key), and business control totals, each run against both systems and diffed against the signed tolerance sheet.
6. **Schedule it** — daily at minimum during dual-run, aligned to your busiest batch cycle (month-end, quarter-end) at least once before go-live.
7. **Restore a backup on the target platform** and record the measured time. Feed that number into the rollback plan.
8. **Write the rollback runbook**: numbered steps, an owner per step, a pre-committed trigger condition tied to the reconciliation job's output, and a named individual with authority to invoke it.
9. **Rehearse the rollback** against a non-production environment and time it; update the plan with what you actually measured, not what you assumed.
10. **Extend reconciliation into a post-cutover soak window** — run it through at least one full cycle of every batch process (see [L09](./L09-cutover.md)) before decommissioning the source system.
11. **Archive the pack**: signed tolerance sheet, reconciliation run history, rollback runbook and rehearsal notes, backup-restore timing. This is the artifact that outlives the project.

## Produce the artifact

A minimal reconciliation query set and tolerance sheet, sized for a wealth-management-style domain (positions, orders, cash).

**Tolerance sheet (fill in and get signed before first run):**

| Category | Expected difference | Rationale | Signed off by | Date |
|---|---|---|---|---|
| Row timestamps | ± replication lag (target: < 5 min) | Async CDC sync delay | | |
| Identity/surrogate keys | Values may differ; business key must match | New system regenerates PKs | | |
| Decimal formatting | ± 0.0001 on computed fields | Different rounding mode between engines | | |
| Soft-deleted rows | Excluded from active-row control totals on both sides | Consistent filter applied both systems | | |
| *(anything else specific to this app)* | | | | |

**T-SQL — per-table checksum comparison (run against source and target, compare results out-of-band):**

```sql
-- Run identically on legacy and target; compare the two output rows externally.
SELECT
    COUNT(*)                                   AS row_count,
    CHECKSUM_AGG(CHECKSUM(BusinessKey, Quantity, Price, AsOfDate)) AS content_checksum
FROM dbo.Positions
WHERE AsOfDate = @ReconciliationDate;
```

**T-SQL — business control total (total market value):**

```sql
SELECT
    AsOfDate,
    SUM(Quantity * Price)  AS total_market_value,
    COUNT(*)               AS position_count
FROM dbo.Positions
WHERE AsOfDate = @ReconciliationDate
GROUP BY AsOfDate;
```

**T-SQL — open-order control total:**

```sql
SELECT
    COUNT(*) AS open_order_count,
    SUM(RemainingQuantity) AS total_remaining_quantity
FROM dbo.Orders
WHERE Status IN ('Open', 'PartiallyFilled')
  AND AsOfDate = @ReconciliationDate;
```

Run each pair (legacy, target) daily, diff programmatically against the tolerance sheet, and alert the named owner — not just a dashboard tile — on any result outside tolerance. Keep every run's output; the history is part of the deliverable, not just the current state.

## Pitfalls

- **Dual-write sold as "extra safety."** The tell: someone proposes writing to both systems from the app "just to be sure," and nobody has answered what happens when the second write fails after the first succeeds. Push back with the two-writes-are-not-a-transaction framing before it's built, not after the first silent divergence.
- **Reconciling on the surrogate key.** The tell: a table "doesn't match" but every actual business fact is correct — the new system just assigned different identity values. Reconcile on the business key; if there isn't one, that's a data-modeling gap worth raising now.
- **Tolerance defined after seeing the numbers.** The tell: an explanation appears suspiciously precisely-shaped to justify whatever gap was found, with no supporting sign-off predating the run. Insist on the dated, signed sheet before the first comparison anyone sees results from.
- **Reconciliation run once, at cutover, then forgotten.** The tell: the reconciliation pack has exactly one entry, dated cutover night. Batch and quarter-end processes haven't executed yet under the new system by that point — schedule reconciliation through at least one full cycle of every batch job.
- **Rollback trigger decided in the moment.** The tell: the runbook says "assess and decide" instead of a specific condition and clock time. That sentence is where sunk-cost bias lives; replace it with a number and a deadline, decided in daylight.
- **Backups never restored, only "confirmed to exist."** The tell: someone says "we have backups" and can't tell you how long the last actual restore took. Restore one, on the target platform, and write the number down.
- **Dashboards measuring availability, not agreement.** The tell: "everything's green" from an uptime/APM view while nobody can point to a reconciliation run from the last week. Uptime and correctness are different signals; you need both, and the correctness one needs its own dashboard.
- **Shadow traffic blocking the real response.** The tell: latency creeps up on production after the shadow path is wired in. The shadow call must be fire-and-forget relative to the real response; if it isn't, you've turned a safety mechanism into a production risk.
- **Decommissioning the source before the soak period ends.** The tell: someone wants to turn off the old system the day after cutover to stop paying for it twice. Keep it live, even read-only, through the full reconciliation soak window — it's your only independent source of truth if something surfaces.

## Common misconception

> "If the application is working and users aren't complaining, the migration succeeded."

Working application and correct data are different claims. An application can serve every request successfully, with normal latency, and still be answering questions from a dataset that silently diverged from the source weeks ago. Availability monitoring proves the pipes are open; it says nothing about whether what's flowing through them agrees with what used to flow through the old pipes. Only reconciliation proves that.

> "We'll figure out the rollback plan if we actually need it."

By definition, you need the rollback plan at the exact moment you have the least composure and the least time to write one carefully — mid-cutover-window, hours or minutes from a deadline, with a room full of people who want to hear "we're fine." A rollback plan written under that pressure is not a plan, it's an improvisation with a runbook's formatting. Write and rehearse it while calm; that's the only time it can be done well.

## Check yourself

<details><summary>Why is dual-write across two independently-owned systems fundamentally different from a database transaction, even if you retry every failed write?</summary>

A database transaction gives atomicity through a single engine's write-ahead log and commit protocol — either all changes in the transaction are visible or none are. Two writes to two separate systems have no shared commit point; a failure between the two writes leaves one system updated and the other not, and no retry mechanism restores atomicity after the fact — it can only reduce the *frequency* of divergence, not eliminate the possibility. True cross-system atomicity would require a distributed transaction coordinator (two-phase commit) across heterogeneous engines, which is its own significant reliability project and rarely justified for a temporary migration bridge.
</details>

<details><summary>Why should reconciliation tolerance be defined and signed off before the first comparison run, rather than after seeing the actual gap?</summary>

A tolerance explanation invented after seeing a specific number is shaped to justify that number — it's a rationalization, not an independent judgment. A tolerance sheet signed before anyone has seen results reflects genuine understanding of expected differences (replication lag, surrogate key regeneration, rounding behavior) rather than after-the-fact comfort with whatever value happened to show up. Any difference found later that isn't on the pre-signed list should default to "investigate as a break," not "assume it's fine."
</details>

<details><summary>What's the difference between dual-read comparison and shadow traffic, and what does neither of them catch?</summary>

Dual-read comparison queries both systems for the same logical request and diffs the results, typically driven by real or sampled application read paths. Shadow traffic replays actual production requests against the new system in parallel with production serving the real user, discarding the shadow response after logging the comparison — it exercises real traffic shape and volume, not just a sampled query. Neither catches divergence in behavior that isn't exercised by the requests you replay — a rarely-run batch job, a month-end calculation, or an edge case tied to a specific date or corporate action won't show up unless you specifically test that path or wait for the scheduled data-level reconciliation to catch it.
</details>

<details><summary>Why should a rollback trigger be a pre-committed observable condition with a clock, rather than "the on-call team's judgment on the night"?</summary>

By cutover night, the team is invested, tired, and under deadline pressure — exactly the conditions that produce sunk-cost rationalization of a borderline result. A trigger decided in advance, in daylight, before anyone has skin in a specific outcome, removes that bias from the moment it would otherwise dominate. "If the control total doesn't match within tolerance by 04:00, we roll back" is a decision already made; at 04:00 there's nothing left to argue, only a status to report.
</details>

<details><summary>Why is an untested backup not actually a control?</summary>

A backup file's existence proves a write operation completed; it proves nothing about whether that file can be successfully restored, how long the restore takes, or whether the restore target (a different platform, potentially a different SQL Server version or compatibility level) will even accept it. Only an actual restore, performed and timed on the target platform, converts "we have a backup" from an assumption into a measured, load-bearing fact you can plan a rollback window around.
</details>

<details><summary>Why is the "green dashboard, quiet divergence" failure mode more dangerous than a migration that visibly breaks?</summary>

A visible break — an error, a failed login, a report that won't run — gets reported and fixed, usually quickly, because someone notices immediately. Silent divergence produces no symptom: the application responds normally, monitoring shows healthy uptime and latency, and users have no reason to complain, because from their vantage point nothing is wrong. The gap is only detectable by an independent check against the data itself (reconciliation), and if that check isn't running, the divergence can compound for months before an external event — often a quarter-end audit against a source outside your control — surfaces it, often after the original source system has already been decommissioned and the independent way to confirm what "correct" even was is gone.
</details>

## Terms used

- Dual-write, dual-read, shadow traffic — see [../dictionary.md](../dictionary.md)
- Reconciliation, control total, tolerance — see [../dictionary.md](../dictionary.md)
- Change data capture (CDC) — see [../dictionary.md](../dictionary.md)
- Idempotency — see [../dictionary.md](../dictionary.md)
- Rollback trigger, cutover window — see [../dictionary.md](../dictionary.md)

## Going deeper

- [L07 — The strangler fig and incremental modernization](./L07-strangler-fig-incremental.md) — the routing facade that makes shadow traffic and dual-read possible without exposing users to the new system.
- [L09 — Cutover](./L09-cutover.md) — the runbook this lesson's rollback plan and reconciliation schedule feed directly into.
- [L04 — Migrating the database](./L04-migrating-the-database.md) — the sync mechanisms (Log Replay Service, MI link, DMS) that keep the new system current without resorting to application-level dual-write.
- Companion guide: [zero-downtime-operations](../../zero-downtime-operations/_index.md) — general patterns for running two live implementations without a visible outage.
- Companion guide: [test-data-management](../../test-data-management/_index.md) — building the representative dataset your reconciliation and shadow-traffic runs actually need.
- Companion guide: [testing-strategy](../../testing-strategy/_index.md) — where dual-run comparison fits relative to unit, integration, and end-to-end testing.
- Companion guide: [privacy-compliance-law](../../privacy-compliance-law/_index.md) — handling real client data inside shadow traffic and reconciliation without creating a compliance exposure of its own.
