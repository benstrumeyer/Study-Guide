# Debugging Azure Data Factory: The 9am Explanation Playbook

The overnight load failed. Someone in Wealth Management operations needs to know by 9am whether the custodian file loaded, whether positions reconcile, and if not, why not and what you're doing about it. This is the discipline for getting from "run is red" to "here's exactly what happened and the fix" without guessing.

Assumes you know a Copy activity, a self-hosted IR (SHIR), and a watermark loop — see [concepts.md](./concepts.md). Pairs most directly with [L09](./lessons/L09-monitoring-and-operations.md); incremental-load mechanics referenced throughout are from [L06](./lessons/L06-incremental-loading.md).

## Failure taxonomy

Each class has a **signature** — the shape of error, timing, or symptom that tells you which bucket you're in before reading a line of code.

**Self-hosted IR offline or unreachable.** Fails fast (seconds, not minutes) with an error naming the IR — "integration runtime not reachable" or a connectivity failure. Everything routed through that SHIR fails at once; Azure IR activities keep working. Check first: is the Windows service running, did a Windows Update reboot the VM overnight, did outbound connectivity (SHIR only needs outbound) get blocked by a firewall/proxy change.

**Credential / Key Vault failures.** Immediate auth-flavored error — "cannot retrieve secret," "access denied," "login failed." Distinguish from IR-offline by scope: hits specific linked services (the ones pointing at the affected vault or rotated account), not everything behind a given IR. Common cause: a password rotated in Key Vault or Active Directory and the linked-service reference or the SHIR's locally-encrypted credential wasn't refreshed.

**Source schema drift.** A Copy or Data Flow that ran fine for months errors on "invalid column name" or column-count mismatch — or, worse, succeeds while silently dropping a column under implicit name-mapping when a source column was removed. Explicit mapping surfaces this loudly; implicit mapping can omit a new column without failing at all.

**Type-mapping and truncation errors.** Either a hard failure (conversion error, string truncated) or — the dangerous version — no failure at all, just wrong numbers. A `decimal(18,4)` position value copied into a `float` sink column doesn't error; it quietly loses precision. In a positions file that must reconcile to the penny, this is a reportable defect, not a bug ticket — see [Reconciliation as debugging](#reconciliation-as-debugging).

**Sink deadlocks and blocking.** A Copy or Stored Procedure that normally takes minutes hangs, then times out or throws a SQL deadlock/lock-timeout. Almost always sink concurrency: two pipelines (or two ForEach iterations) writing the same table, or a reporting query hitting it mid-load.

**Timeout vs. throttle.** Timeout: fails cleanly at almost exactly the configured duration, every time. Throttle: intermittent slowness or rate-limit errors, worse under concurrent load, inconsistent run to run — usually against a REST-based endpoint. Timeout is a setting you own; throttle is the far end telling you to back off. Raising a timeout doesn't fix a throttle, and retrying doesn't fix a timeout — it just makes the failure slower.

**Watermark gaps and silent data loss.** Nothing fails — the pipeline reports SUCCESS. Weeks later a reconciliation break traces back to rows written to the source *during* a run that no run since ever picked up. The scariest class here precisely because there's no red run to alert on — see [The hard bugs](#the-hard-bugs) for the exact ordering mistake.

**Duplicate rows from a non-idempotent rerun.** A reconciliation break in the other direction — counts or sums too high — right after a failed pipeline was rerun. The sink pattern is a straight INSERT, not a MERGE/upsert. Check the sink pattern before rerunning anything.

**Expression / parameter evaluation errors.** Fails at validation or immediately, referencing an `@` expression — a bad property path (`@activity('Lookup1').output.firstRow.Col`), a null in `@concat(...)`, an unsupplied parameter. Usually dev/test catches these; in production it's typically a Lookup that returned zero rows and a downstream `firstRow` access blew up.

**ForEach concurrency overload.** Many child-pipeline or Copy failures at once, all against the same source or SHIR, all connection-refused or timeout-flavored, right after a ForEach kicked off at a high batch count. The source server or SHIR node choked on concurrency it was never sized for. See [L04](./lessons/L04-control-flow-metadata-driven.md) — ForEach parallelism is a source-capacity decision, not a "more is faster" dial.

**Data Flow (Mapping Data Flow) cluster startup failures.** Fails or hangs during a "starting cluster" phase, elapsed time dominated by minutes of nothing before any transform logic runs. Cold-start Spark provisioning — worse under regional capacity pressure, worse if TTL means every run pays a cold start. Good moment to reconsider whether the transform belongs in a Data Flow at all vs. copy-to-staging-plus-stored-procedure (see [L05](./lessons/L05-transformation-options.md)).

**Trigger misfires and time-zone / DST bugs.** A reliable nightly pipeline suddenly runs an hour early, an hour late, twice, or not at all — near a DST transition. A trigger authored assuming a fixed offset instead of an explicit time zone drifts across the boundary.

**Upstream file never arrived.** No ADF error at all — an event trigger never fired, or a Lookup/GetMetadata found nothing. Not an ADF bug, it's a vendor/partner failure, but you're the one who has to notice before the business does — the 11pm-file / 6am-report commitment from [L07](./lessons/L07-triggers-and-scheduling.md) needs its own "did the file arrive" check, not just "did the pipeline succeed."

## Triage sequence

The first ten minutes when a run is red. Do these in order — resist jumping straight to the activity that "looks wrong."

1. **Open the pipeline run, not the alert.** Monitor → Pipeline runs, look at the activity-status grid before reading error text. Want the shape first: one red activity with everything after skipped; many red at once (shared dependency — an IR, a linked service); or everything green but the business result is wrong (silent data loss, no red run at all).
2. **Read the actual error on the first failed activity**, not a summary. The real exception from the source/sink system sits underneath the ADF-level wrapper.
3. **Check IR health** before assuming pipeline logic is at fault. A dead SHIR node produces symptoms that look like a dozen different bugs.
4. **Check whether the source data was there at all.** A row-count or GetMetadata check, or simply "did the custodian file land," answers most overnight failures in one step.
5. **Check for concurrent runs.** Did the trigger fire twice, or did a rerun overlap a scheduled run? Overlap against the same sink is a common deadlock/duplicate cause, and the fix is process discipline, not pipeline code.
6. **Check the time.** Ran early/late/twice — check the trigger's time zone and whether today straddles DST before assuming a code bug.
7. **Correlate in Log Analytics** once you're past "which activity" and into "why did three pipelines start failing at 2am" (see [KQL](#kql-and-queries-you-will-reuse)).
8. **Only now read pipeline JSON / expressions** — go to [Localization and bisection](#localization-and-bisection).
9. **Decide reconciliation status before calling it fixed.** Green does not mean correct — run the checks in [Reconciliation as debugging](#reconciliation-as-debugging).
10. **Write down what you did and why**, even in a scratch note — the thing that gets skipped at 2am and saves the next person from re-diagnosing from zero.

## Localization and bisection

- **Which activity**: the Monitor grid tells you the first Failed activity. Don't assume it's the root cause if it's downstream of a Skipped or Succeeded-with-warnings activity — check dependency conditions (Success/Failure/Completion/Skipped) for a non-obvious routing.
- **Which partition, inside a ForEach**: expand individual iteration runs rather than treating the ForEach as one unit. One failure out of fifty means one specific table or file, not a systemic problem — pull that iteration's control-table row and see what's different (bigger, different schema, different source system).
- **Which row, inside a Copy**: if fault tolerance / skipped-row logging is on (see [L03](./lessons/L03-copy-activity.md)), the skipped-row log names the row and error directly. If off, narrow with a filtered Lookup using the Copy's own predicate until you isolate the row.
- **Which run, when a watermark is involved**: compare the control table's last-loaded value to the source's actual max. If behind, that gap span is your bisection window — query `WHERE ModifiedDate BETWEEN <watermark> AND <now>` before assuming a rerun fixes it.
- **Isolate ADF from the downstream system**: run the exact query/proc directly against source or sink (SSMS, Azure Data Studio) with the same parameters. If it fails identically standalone, the bug is in the SQL, not ADF's orchestration — saves a lot of misdirected pipeline-JSON archaeology.

## The hard bugs

**A watermark that advanced past unprocessed data.** The pipeline captures "now" as the new watermark *after* the copy finishes, instead of capturing the source's max value at the *start*. Rows written mid-run get skipped by every run thereafter, permanently. Invisible — the pipeline reports SUCCESS every night — and surfaces weeks later as an unexplained gap with dozens of "successful" runs in between. Fix going forward: capture max at the start, advance the stored watermark only in a final step after the MERGE commits. Fix for the damage already done: a manual backfill for the exact range, which requires first proving the gap exists (see reconciliation queries) since there's no error pointing at it.

**DST breaking a tumbling window trigger.** Start time and recurrence configured without an explicit time zone, or assuming fixed offsets. Across DST the trigger fires an hour off — disastrous specifically because a tumbling window owns a contiguous, non-overlapping slice of time; a shifted window can overlap the prior day's or leave a gap, and because tumbling windows auto-retry and track state, the failure can be a window silently processing the wrong slice rather than a clean red run. Eats days because "data looks slightly off" doesn't obviously point at a trigger's time-zone setting, and DST transitions are infrequent enough to forget.

**A self-hosted IR that works from one node and not another.** In a 2+ node cluster, one node has different local state — an unsynced cached credential, a different patch level, a firewall rule, a driver/ODBC mismatch. Because ADF dispatches across the cluster, the symptom is intermittent failure with no apparent pattern — really an alternation between a healthy node and a broken one. Eats days because "intermittent, no pattern" points people at network or source-side issues long before anyone checks whether the nodes are actually configured identically. Diagnostic: correlate failure to node identity (visible in IR monitoring), not to time.

**A copy that succeeds but writes the wrong types.** Loose column mapping lets a numeric source column land in a sink column of the wrong precision — classically `decimal` into `float`. Copy reports success, row count matches, nothing looks wrong. Only surfaces via a downstream consumer noticing numbers don't tie out, or a proactive checksum/sum comparison. Eats days because the instinct is to re-read pipeline logic when the bug is a schema/type mismatch between source and sink DDL that predates the run entirely.

**Duplicates from rerun-from-failed-activity.** An activity fails partway through; someone (correctly, per the docs) reruns from failed activity — but the failed activity itself was a Copy that had partially written rows via plain INSERT before erroring, and resuming rewrites the same rows again. This is why idempotency (L06) matters operationally, not just theoretically: rerun-from-failed-activity is only safe on top of a load pattern that MERGEs on business key end to end, not just at the final step.

**A pipeline that passes in dev because dev data is small.** Dev/test runs against a scaled-down copy — thousands of rows, not tens of millions. ForEach concurrency, Data Flow partitioning, timeouts, and DIU settings fine at dev scale become the exact overload conditions from the ForEach-concurrency and Data-Flow-cluster-startup classes above, but only at production volume. Surfaces not as a mysterious bug but as "this worked in every test" followed by a production incident, with the postmortem taking a while to land on "we never tested at realistic scale."

## False trails

- **"The pipeline failed, so the IR must be down."** A credential failure, sink deadlock, or bad expression all produce failed activities unrelated to IR health. Check IR status directly.
- **"It's slow, so add more DIUs / parallelism."** If the bottleneck is the source server's ability to hand you rows, more concurrency doesn't help and can make it worse — you're asking an already-strained source to serve more concurrent readers.
- **"The Data Flow is slow, so scale up the cluster."** Sometimes cost and time are dominated by cold-start/TTL provisioning, not the transform logic — check the timing breakdown first.
- **"Row counts matched, so the load is correct."** Necessary, not sufficient — see the decimal/float case above. A row-count check with no value-level control total is false confidence.
- **"It failed once, must be transient — add a retry."** A repeated deadlock, a genuinely bad row, or a schema mismatch fails identically on retry; blind retries delay diagnosis and can create duplicates if the failure happened after a partial write.
- **"The trigger didn't fire, ADF must be broken."** More often an event trigger waiting on a blob that never arrived, or a schedule trigger correctly not firing due to a disabled state or a wrong time-zone assumption. Check the trigger's own run history before escalating to a platform issue.
- **"Rerun from failed activity is always safe."** Only on top of an idempotent (MERGE-on-key) load. On plain INSERTs, it's how duplicates get created.

## Reconciliation as debugging

In a wealth-management shop this section IS the debugging discipline. SUCCESS is a necessary condition, not proof the load is correct — the watermark-gap and type-truncation bugs above both produce a green run with wrong or missing data.

**Row-count comparison, source vs. sink, for a load window:**

```sql
-- Source
SELECT COUNT(*) AS source_row_count
FROM   dbo.Positions
WHERE  ModifiedDate >= @WindowStart
  AND  ModifiedDate <  @WindowEnd;

-- Sink (staging or final)
SELECT COUNT(*) AS sink_row_count
FROM   stg.Positions
WHERE  LoadWindowStart = @WindowStart;
```

Fastest signal, but only catches missing/extra rows, not wrong values in rows that are present.

**Control-total comparison (catches the decimal-to-float truncation bug):**

```sql
-- Source
SELECT SUM(MarketValue) AS source_total, COUNT(*) AS source_rows
FROM   dbo.Positions WHERE AsOfDate = @AsOfDate;

-- Sink
SELECT SUM(MarketValue) AS sink_total, COUNT(*) AS sink_rows
FROM   dw.Positions WHERE AsOfDate = @AsOfDate;
```

Compare with a tight tolerance, not exact-float-equality — legitimate rounding is small; a truncation bug produces a difference far larger than rounding noise. Row counts match here but the sum won't, which is exactly what catches the taxonomy's silent truncation case.

**Checksum comparison, to detect column-level drift without diffing every value by hand:**

```sql
SELECT AsOfDate,
       CHECKSUM_AGG(CHECKSUM(AccountId, SecurityId, Quantity, MarketValue)) AS source_checksum
FROM   dbo.Positions
WHERE  AsOfDate = @AsOfDate
GROUP  BY AsOfDate;
-- Same query against the sink; compare checksums
```

A mismatch is a signal to go do the row-by-row comparison, not proof of what's wrong.

**Tie-out to the custodian file** (referenced in [L10](./lessons/L10-architecture-and-judgment.md) as a pipeline-failing test, not a nice-to-have): compare loaded row count and control total against the custodian's own file-level trailer/summary, or a hash of the file if it's been seen before. This check belongs *in* the pipeline as a Stored Procedure or Lookup-and-fail step, not something a human runs after the fact — a load that doesn't tie out should fail the pipeline loudly before anyone downstream trusts the numbers.

**Duplicate detection**, useful right after any rerun:

```sql
SELECT AccountId, SecurityId, AsOfDate, COUNT(*) AS occurrence_count
FROM   dw.Positions
WHERE  AsOfDate = @AsOfDate
GROUP  BY AccountId, SecurityId, AsOfDate
HAVING COUNT(*) > 1;
```

Any rows returned mean the business key isn't unique for that date — either the sink pattern isn't actually MERGE-on-key, or a rerun landed on top of a partially-committed non-idempotent write.

## KQL and queries you will reuse

Run against the Log Analytics workspace that diagnostic settings route ADF logs/metrics into — necessary because ADF's own retained run history is roughly 45 days by default, not sufficient for a regulated firm's audit needs.

**All failed pipeline runs, across the factory:**

```kql
ADFPipelineRun
| where Status == "Failed"
| where TimeGenerated between (ago(24h) .. now())
| project TimeGenerated, PipelineName, RunId, Status, Parameters
| order by TimeGenerated desc
```
Answers: what failed overnight, across every pipeline, in one view — the first query at 6am.

**Activity-level failures for a specific run:**

```kql
ADFActivityRun
| where PipelineRunId == "<RunId from above>"
| where Status == "Failed"
| project TimeGenerated, ActivityName, ActivityType, Status, Error
| order by TimeGenerated asc
```
Answers: within this failed run, which activity broke and what did it say.

**Failure frequency by pipeline, to spot a chronically flaky one:**

```kql
ADFPipelineRun
| where TimeGenerated between (ago(30d) .. now())
| summarize TotalRuns = count(), Failures = countif(Status == "Failed") by PipelineName
| extend FailureRate = round(100.0 * Failures / TotalRuns, 1)
| order by FailureRate desc
```
Answers: which pipeline has been quietly failing 1-in-10 nights for a month.

**Trigger runs, to check for misfires or a no-fire:**

```kql
ADFTriggerRun
| where TimeGenerated between (ago(7d) .. now())
| project TimeGenerated, TriggerName, TriggerType, Status
| order by TimeGenerated desc
```
Answers: did the trigger actually fire — the check for DST misfires and "the file never arrived so nothing fired."

**Self-hosted IR node-level errors, to catch the one-node-is-broken pattern:**

```kql
ADFSSISIntegrationRuntimeLogs
| where TimeGenerated between (ago(24h) .. now())
| where Level == "Error"
| project TimeGenerated, NodeName, Level, Message
| order by TimeGenerated desc
```
(Confirm the exact table/field names against your own Log Analytics schema — they vary by what diagnostic settings route.) Answers: is one specific SHIR node the common thread across intermittent failures.

**Duration trend, to catch a slow creep toward the batch-window edge:**

```kql
ADFPipelineRun
| where PipelineName == "<name>"
| where TimeGenerated between (ago(30d) .. now())
| project TimeGenerated, DurationMs = datetime_diff('millisecond', End, Start)
| order by TimeGenerated asc
```
Answers: is this pipeline's runtime creeping up night over night — early warning before it actually misses the batch window.

## When to stop debugging

Not every red run deserves a full root-cause investigation before 9am. The judgment call is rerun vs. backfill vs. escalate, and what you tell the person waiting on the data.

- **Rerun** when the cause is clearly transient (a SHIR blip now confirmed healthy, a cleared deadlock) *and* the load pattern is confirmed idempotent end to end. If you're not sure it's idempotent, don't rerun blind — you'd be trading a missing-data problem for a duplicate-data problem, and duplicates in a positions table are arguably worse because they don't look wrong at a glance.
- **Backfill** once you've established a genuine gap — an advanced watermark, a DST-shifted window, a dropped night from an IR outage. It's a parameterized rerun for a known range, not a guess; use the reconciliation queries above to pin the exact start/end first.
- **Escalate** when the root cause is outside ADF (the custodian file never arrived — a vendor escalation, not a pipeline fix), when the fix needs infrastructure changes you can't make yourself (a SHIR box resize, a firewall rule — see the infra-team ask in [L02](./lessons/L02-integration-runtimes.md)), or when the batch window clock is running out and holding the 6am report is a business call, not a technical one.
- **What to tell a non-technical operations owner**: lead with the business fact — "last night's position file for custodian X did not load; today's report will be missing/stale for those accounts; here's when we expect it corrected" — then the cause in one plain sentence, then the ETA. A 2am-actionable runbook is built the same way: the alert condition itself should already read in business terms ("loaded 12 rows instead of the expected ~400,000," see [L09](./lessons/L09-monitoring-and-operations.md)) so on-call doesn't have to translate a stack trace under pressure.
- **Close the loop.** Whatever caught it (or you wish had caught it sooner) belongs back in the pipeline as an automated check, not just in your notes — the honest-failure-branch and self-written status-surface material in [L09](./lessons/L09-monitoring-and-operations.md) covers how that gets built.

## See also

- [concepts.md](./concepts.md) — the object model and vocabulary this file assumes
- [lessons/L06-incremental-loading.md](./lessons/L06-incremental-loading.md) — the watermark loop and why ordering matters
- [lessons/L07-triggers-and-scheduling.md](./lessons/L07-triggers-and-scheduling.md) — tumbling windows, the nightly batch commitment
- [lessons/L09-monitoring-and-operations.md](./lessons/L09-monitoring-and-operations.md) — retry policy, dependency conditions, honest-failure-branch trap
- [lessons/L10-architecture-and-judgment.md](./lessons/L10-architecture-and-judgment.md) — designing for a regulated wealth-management firm
- [../incident-response/_index.md](../incident-response/_index.md) — general incident-response discipline this playbook specializes for ADF
- [../slos-and-alerting/_index.md](../slos-and-alerting/_index.md) — alerting design that turns these signatures into pages, not just dashboards
- [../data-engineering-warehousing/_index.md](../data-engineering-warehousing/_index.md) — the conceptual companion guide for ETL/ELT theory not re-taught here
