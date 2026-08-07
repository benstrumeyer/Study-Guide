# Debug: when the migration goes wrong

This is the field manual for the moment things stop going to plan — during cutover, and in the ugly week after. Everything upstream of this file is the plan. This file is what you do when the plan meets a live system at 2am.

One framing to hold onto: **a migration bug is rarely a code bug.** It is a hidden assumption that on-prem infrastructure was quietly absorbing — a Kerberos ticket, a 0.2ms round trip, a collation, a scheduled job nobody wrote down. The cloud didn't break your application. It stopped hiding what was already fragile about it.

## Failure taxonomy

Each class below has a **signature** — the shape of the symptom that tells you which of these you're looking at before you've done any real diagnosis.

**Connectivity / DNS / private endpoint failures**
Signature: the app worked in the last environment and now times out or gets "server not found," but only from some callers. A Private Endpoint puts a private IP in your VNet, but the *public* DNS zone for that resource still resolves publicly unless you've wired a Private DNS Zone (or conditional forwarder) into the resolution path. Classic version: the app resolves correctly from a VM inside the VNet, and fails from a developer's laptop, from an on-prem box, or from an Azure DevOps hosted agent — because each of those has a different resolution path to the same name.

**Authentication that worked on-prem and doesn't in the cloud**
Signature: "Login failed for user," "Access is denied," or a 401 that never happened before, appearing right after cutover with no code change. Windows Integrated Authentication (Kerberos) depends on the app server and the resource being domain-joined to the same (or trusting) Active Directory forest, with a Service Principal Name registered correctly. Move the app to PaaS — App Service, Azure SQL — and there is no domain to join. Managed identities and Entra ID replace the mechanism, but every downstream call that used to ride on the Windows token now needs an explicit grant: SQL needs a contained database user mapped to the identity, storage needs an RBAC role assignment, a queue needs its own grant. Miss one and that one call fails while everything else works, which makes it look like a narrower bug than it is.

**Performance regression after migration**
Signature: functionally correct, measurably slower, and slower in a way that doesn't match intuition ("we moved to bigger hardware, why is it worse"). Root causes cluster into: a different storage IO profile (on-prem SAN with a big battery-backed write cache vs. Azure managed disk IOPS/throughput ceilings), noisy neighbors on shared compute tiers, query plans that regressed because statistics didn't travel with the data, missing indexes that existed on-prem and were dropped in a "clean" schema migration, and a DTU or vCore ceiling that the on-prem box never had — on-prem, a bad query burned CPU nobody billed for; in Azure DTUs/vCores, the same query throttles.

**Data drift between source and target**
Signature: reconciliation totals that were clean at cutover start drifting apart during a parallel-run or dual-write window. Usually a write landed on one side and not the other, or landed in a different order. This is why dual-write is a genuinely hard pattern (see `L08-dual-run-and-reconciliation.md`) — the fix is detection and a reconciliation cadence, not "just be more careful."

**Encoding and collation mismatches**
Signature: strings that look identical in a text editor fail an equality comparison, sort in a different order, or a JOIN that matched on-prem returns zero rows in the target. SQL collation controls both. `SQL_Latin1_General_CP1_CI_AS` vs `Latin1_General_100_CI_AS_SC_UTF8` (or any two different collations) will not implicitly compare across databases without an explicit `COLLATE` clause, and Azure SQL's default collation is not guaranteed to match a decade-old on-prem instance's server collation.

**Time-zone and DST assumptions**
Signature: a batch job that ran at a certain wall-clock hour on-prem now runs at the wrong hour, or a timestamp comparison is off by exactly one or five hours. On-prem Windows servers are usually set to the local business time zone; Azure resources default to UTC unless explicitly configured. Anything storing `DATETIME` instead of `DATETIMEOFFSET`, or comparing `GETDATE()` across a mixed on-prem/cloud topology, is exposed the moment one side changes zone.

**Hardcoded paths / hostnames / IPs**
Signature: a `FileNotFoundException` pointing at a UNC path, or a connection string with a literal IP address that no longer routes anywhere. Every `\\FILESERVER01\shares\`, every SSIS package with a server name baked into a connection manager, every appsettings value that says `10.20.x.x` is a landmine that detonates exactly once, at the worst time, because it never needed to change before.

**Certificate and TLS version failures**
Signature: `SSL/TLS secure channel could not be created` or a handshake failure that didn't happen yesterday. Two common causes: an on-prem app pinned to TLS 1.0/1.1 meeting an Azure service that now requires TLS 1.2+ (Azure retired 1.0/1.1 support broadly), or a certificate chain that resolved fine when an internal root CA was trusted domain-wide and doesn't get trusted the same way from a PaaS sandbox.

**Batch jobs that no longer fit the window**
Signature: a nightly job that used to finish in 90 minutes now runs long enough to still be running when the business day starts, or gets killed by a maintenance window it never used to collide with. Usually a combination of a smaller compute/IO tier than the on-prem box had, and a network hop (hybrid link) that didn't exist before, multiplied over however many rows the job processes.

**Licensing and quota blocks**
Signature: a deployment or scale-out that simply refuses — a quota error, a SKU that isn't available in the target region, or a feature gated behind a tier the resource wasn't provisioned at. Not a bug in your code at all, but it presents exactly like one to whoever is watching a failed deployment.

**An integration nobody knew existed**
Signature: everything passes UAT, cutover goes clean, and three days (or three weeks) later a partner system, a report, or a scheduled task somewhere else entirely stops working, because it was pointed at the old host, the old file share, or the old database, and nobody who built the migration plan knew it existed. This is the single most common "we missed something" story in migration work, and the reason `L02-discovery-and-assessment.md` spends so much energy on dependency mapping's blind spots.

## Triage sequence

Live cutover triage is not ordinary debugging. Two things are running that don't run on a normal Tuesday: **a clock** (the change window) and **a pre-committed rollback trigger** (see `L09-cutover.md`). Your first ten minutes are about protecting the decision, not finding root cause.

```mermaid
flowchart TD
    A["Symptom reported during cutover window"] --> B{"Does this affect\nthe rollback trigger\nmetric?"}
    B -- "Yes, and clock is close" --> C["Escalate to go/no-go owner NOW\ndon't investigate first"]
    B -- "No, or clock has margin" --> D["Confirm scope: one user? one\nfeature? everyone?"]
    D --> E["Check the boring things first:\nDNS, cert expiry, firewall rule,\nservice actually started"]
    E --> F{"Resolved in\n<10 min?"}
    F -- Yes --> G["Log it, keep going"]
    F -- No --> H["Bisect: app vs network\nvs database vs data\n(see next section)"]
    H --> I["Re-check clock against\nrollback trigger"]
    I --> C
```
*The first ten minutes of a live cutover: protect the decision before you protect your curiosity.*

In order:

1. **Check the clock against the rollback trigger before anything else.** If the symptom could plausibly blow the trigger condition ("control totals reconcile by 04:00"), tell the go/no-go owner it exists *now*, while you still have time to be wrong about severity. Don't spend twenty minutes confirming it's real first — that's twenty minutes the owner didn't have to react.
2. **Scope it.** One user, one record, one feature, or everyone? A single-user auth failure and an all-users 500 are different incidents with different owners even if they look similar in a log.
3. **Rule out the boring things, in this order, because they're the most common:** Is the service actually running? Did a cert expire at midnight (a startlingly common coincidence with cutover weekends)? Is a firewall rule that was "supposed to be in the change" actually applied? Is DNS resolving to the address you think it is, from the caller's vantage point, not yours?
4. **If not resolved in ten minutes, move to localization** (next section) rather than continuing to guess.
5. **Re-check step 1 continuously.** The clock doesn't pause while you debug.

The discipline here is the same discipline `L09-cutover.md` teaches for the rollback decision itself: the trigger is an observable condition plus a clock, decided in advance, not a judgment call made by whoever's awake at the time.

## Localization and bisection

Once you're past the first ten minutes, the question is: **is it the app, the network, the database, or the data?** Migrations introduce failure at every one of those layers simultaneously, which is exactly why a bug that "looks like the app" so often isn't.

A workable bisection, cheapest checks first:

- **Isolate the database.** Run the failing query directly in SSMS or `sqlcmd` against the target, with the same parameters the app would use. If it fails there too, it's data or database, not app. If it succeeds, the app is doing something different than you think (wrong connection string, wrong identity, wrong query entirely).
- **Isolate the network.** From the app's actual compute (not your laptop), can you reach the database's actual endpoint on the actual port? `Test-NetConnection -ComputerName <fqdn> -Port 1433` from an App Service Kudu console or a jump box in the same VNet tells you in seconds whether this is routing/firewall/DNS or something above the transport layer.
- **Isolate the identity.** Strip auth out of the equation: can a known-good account do the same operation? If a service account works but the app's managed identity doesn't, you have a grant that's missing — go check every downstream permission in `L06-identity-networking-hybrid.md`'s list, not just the first one you find.
- **Isolate the data.** Does the failure happen for one row, one table, all rows? A single-row failure smells like drift or a type-truncation problem from migration; an all-rows failure smells like schema, collation, or a query plan regression.

The packet-path exercise from `L06-identity-networking-hybrid.md` is the same exercise here, run backwards from the failure: name every hop the failing request actually took — app, network boundary, name resolution step, firewall, database — and check each one, rather than assuming it's the layer you're most comfortable debugging.

## The hard bugs

These are the ones that eat days, not minutes, because the symptom looks like something else.

**A query plan regressed because statistics didn't come across.** Migrating a database via backup/restore or `dbatools`/DMS-style copy does not always carry a warm, representative statistics histogram — sometimes you get default sampling, sometimes stale stats from a different data volume. The query that was fast on-prem for years chooses a different plan on the target and is suddenly slow, with no code change anywhere. Confirm with `sys.dm_db_stats_properties` and compare `modification_counter`/last-updated against the app's real workload; fix with `UPDATE STATISTICS` (or `sp_updatestats`) run explicitly post-migration, not assumed.

**A collation mismatch that only shows up on comparison.** Data looks right, displays right, and then a `JOIN` or a `WHERE col = @param` returns nothing, or a unique constraint that should collide doesn't. Nobody notices until two systems compare data — which is exactly the moment reconciliation is trying to prove correctness, so this bug loves to hide inside your own verification step. Check with `SELECT DATABASEPROPERTYEX('<db>', 'Collation')` on both sides before you trust any cross-database comparison.

**An app that works fine until the first month-end job.** Everything's green through UAT, through go-live, through two normal weeks — and then the batch process that only runs on the last business day of the month fails, because nobody tested it, because it wasn't due to run during the test window. This is the entire reason `L09-cutover.md` insists the migration isn't done until the first full cycle of every batch process has run clean. Build the list of "things that only happen on a schedule longer than your test window" during discovery, not after the failure.

**A private endpoint resolving publicly.** The Private Endpoint exists, the NIC has a private IP, the resource shows "private endpoint connection: approved" — and the app still resolves to the public IP, because the Private DNS Zone was never linked to the VNet, or a split-horizon DNS forwarder is only correctly configured from Azure and not from the on-prem network the app is calling from during the hybrid period. `nslookup` from the actual caller, not from a jump box that happens to have the zone linked, or you'll "confirm" a fix that only works from your test machine.

**An integration partner still pointed at the old host.** The migration plan accounted for every system *you* control. It did not account for the vendor's SFTP job that drops a file to a hostname hardcoded in a config file on their side, that they haven't touched since 2019, that nobody on your discovery interviews thought to ask about because it's "their" integration. The fix isn't technical — it's a checklist item during discovery (`L02-discovery-and-assessment.md`) and a comms task before cutover (`L09-cutover.md`), not something you can grep your way out of after the fact.

**Silent truncation on a type change.** A schema "cleanup" during migration changes `VARCHAR(MAX)` to `VARCHAR(255)`, or `DECIMAL(18,4)` to `DECIMAL(18,2)`, because it looked like dead weight — and every value that exceeded the new bound got silently truncated or rounded on insert, with no error, because `SET ANSI_WARNINGS` wasn't on or the client driver swallowed it. This one is the most dangerous item on this list in a wealth-management context, because a truncated position value or a rounded market value is a compliance problem, not just a bug — and it will not throw. It has to be caught by reconciliation, not by testing.

## False trails

What looks like the cause, and usually isn't:

- **"It's the cloud."** No specific mechanism named, just a vibe that things are slower or flakier since the move. This is almost never actionable and almost always means nobody has actually isolated app vs. network vs. database vs. data yet. Push past it — "the cloud" doesn't do anything; a specific NSG rule, a specific tier ceiling, or a specific query plan does.
- **"It's the network."** The reflex explanation for anything intermittent, especially during the hybrid period when there genuinely is a new network boundary in the path. Sometimes true. But check it — a `tracert`/`Test-NetConnection` from the real caller — before you let it become the default answer that stops anyone from looking at the query, the identity, or the data.
- **Blaming the tool that did the migration.** DMS, the backup/restore, the SSMS migration component — these move data faithfully far more often than they corrupt it. A discrepancy found post-migration is usually pre-existing dirty data that reconciliation is now surfacing for the first time, or a config difference (collation, statistics, timeout, isolation level) between source and target defaults — not the migration tool inventing wrong data.
- **A code change that shipped in the same window.** Migrations often get bundled with "while we're in there" fixes. When something breaks, the instinct is to blame the environment; check whether a code change rode along in the same deployment before you spend a day chasing an infrastructure ghost.

## Reconciliation and proving correctness

In a regulated wealth-management engagement, this section is not optional diagnostics — it is very often **the actual deliverable** of the migration. "We moved the data" is a claim; a reconciliation pack that proves source equals target is evidence.

Three levels, cheapest to most meaningful:

**Row counts** — the floor, not the proof. Catches gross failures (a table that didn't copy, a filtered load that dropped rows) and nothing subtler.

```sql
-- Run against source and target, compare results
SELECT
    s.name AS schema_name,
    t.name AS table_name,
    p.rows AS row_count
FROM sys.tables t
JOIN sys.schemas s ON t.schema_id = s.schema_id
JOIN sys.partitions p ON t.object_id = p.object_id
WHERE p.index_id IN (0,1)
ORDER BY s.name, t.name;
```

**Per-table checksums** — catches value-level drift that row counts miss (truncation, encoding, collation-driven corruption of a comparison, off-by-one type conversion).

```sql
-- CHECKSUM_AGG + BINARY_CHECKSUM over every row's columns gives an
-- order-independent, cheap-to-compute fingerprint per table.
SELECT CHECKSUM_AGG(BINARY_CHECKSUM(*)) AS table_checksum
FROM dbo.Positions;

-- Run the identical query on source and target; a mismatch means
-- something differs somewhere in that table and narrows the hunt
-- to that table before you go column-by-column.
```

**Business control totals** — the level that actually matters to the business owner, because it's expressed in the business's own vocabulary rather than row plumbing.

```sql
-- Example control totals for a wealth-management book of business.
-- Run identically against source and target; differences here are
-- the ones that get escalated, not the ones that get shrugged off.
SELECT
    COUNT(*)                         AS open_position_count,
    SUM(MarketValue)                 AS total_market_value,
    SUM(CASE WHEN OrderStatus = 'Open' THEN 1 ELSE 0 END) AS open_order_count,
    COUNT(DISTINCT AccountId)        AS distinct_accounts_touched
FROM dbo.Positions p
WHERE p.AsOfDate = CAST(GETDATE() AS DATE);
```

The discipline that makes any of this trustworthy: **define tolerance before you run the comparison, not after.** Some differences are expected and fine — a new identity-seed range on the target, a timestamp that shifted because of collection time vs. write time, a float that formats with one more decimal place. Write that expected-difference list down and get the business owner to sign off on it *before* the first comparison runs. A tolerance defined after looking at the numbers is not a tolerance, it's a rationalization for whatever the numbers happened to be — and it is the single easiest way to talk yourself into an undetected migration failure. See `L08-dual-run-and-reconciliation.md` for the full discipline, including running this on a schedule rather than once.

## When to roll back

The rollback trigger is defined **before** cutover starts: an observable condition, plus a clock. "If the control-total reconciliation in the previous section does not match within tolerance by 04:00, we roll back." Not "if it feels bad." Not "if the DBA is worried." A specific number, compared against a specific total, checked against a specific wall-clock time, decided by a specific named owner — all agreed in the go/no-go meeting, before anyone is tired.

Why teams blow past their own trigger anyway:

- **Sunk-cost brain.** At 4am, four hours into a six-hour window, "we're so close" feels true even when the data says otherwise. The whole point of writing the trigger down in advance is that 4am-you doesn't get a vote on whether the trigger was reasonable.
- **The rollback plan was never actually rehearsed.** If restoring the source, re-pointing DNS, and reopening on-prem access is a document nobody has run, rolling back feels *riskier* than pushing forward into the unknown — even when it's objectively the safer path. Rehearse it. `L09-cutover.md` and `L08-dual-run-and-reconciliation.md` both insist backups be *restored*, with a measured restore time, not just taken.
- **No named owner, or the named owner isn't in the room.** If the trigger fires and the person authorized to call it is asleep or off a call, the default becomes "keep going," which is exactly backwards. The go/no-go meeting exists to pin this down before it matters.
- **Diffuse responsibility.** If five people could call the rollback, none of them will, because each assumes someone else has a better view of the situation. One named owner, decided in advance, closes that gap.

The failure mode to fear most is not the rollback itself — it's the migration that *should* have rolled back and didn't, discovered weeks later when a discrepancy surfaces at quarter-end after the source system has already been decommissioned and there's nothing left to compare against.

## After the cutover

The migration is not done at go-live. It's done after the **first full cycle of every batch process** — daily, weekly, monthly, quarterly, annual — has run clean on the new system. That's the honest definition, not the celebratory one.

The bugs that show up in this window have a specific shape: they're the ones that only fire on a schedule longer than whatever window the project tested in. The nightly job that ran fine for two weeks and then failed on month-end. The quarterly compliance report that pulls from a source the migration plan didn't know fed it (see `L01-why-migrate-what-goes-wrong.md`'s undocumented-nightly-job example). The integration that only runs on the 15th of the month, discovered when it silently fails on the 15th and nobody notices until someone asks where a file went.

Practically: keep the reconciliation cadence running (not a one-time check) through at least one full cycle of the slowest batch process in the estate, keep the old environment available (read-only, if licensing allows) until that cycle has run clean, and keep whoever ran the cutover on call through it — not the person who inherits the ticket queue afterward, the person who actually knows what "normal" looked like on the old system.

Composure through this stretch is a technical skill in its own right. The goal of a good migration is for the weeks after go-live to be boring. Boring is the deliverable.

## See also

- [`../zero-downtime-operations/_index.md`](../zero-downtime-operations/_index.md) — cutover and rollback patterns in the broader zero-downtime context
- [`../incident-response/_index.md`](../incident-response/_index.md) — triage discipline and severity/escalation structure this section borrows from
- [`../sre-reliability-engineering/_index.md`](../sre-reliability-engineering/_index.md) — the operational-excellence lens on the "after the cutover" stretch
- [`../test-data-management/_index.md`](../test-data-management/_index.md) — building the production-like data that makes rehearsal and reconciliation meaningful
- [`../database-migrations-schema-evolution/_index.md`](../database-migrations-schema-evolution/_index.md) — schema-change discipline that prevents the silent-truncation class of bug
- [`../privacy-compliance-law/_index.md`](../privacy-compliance-law/_index.md) — why the reconciliation pack is a compliance artifact, not just an engineering one
- [`./L08-dual-run-and-reconciliation.md`](./lessons/L08-dual-run-and-reconciliation.md) — the full reconciliation discipline this file's queries are drawn from
- [`./L09-cutover.md`](./lessons/L09-cutover.md) — the runbook, the rollback trigger, and the go/no-go meeting this file assumes
