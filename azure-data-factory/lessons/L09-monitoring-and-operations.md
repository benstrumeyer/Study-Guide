# Monitoring, Failure Handling, and Operations

> A pipeline that only your team can read is a liability at 2am; the job of this lesson is turning ADF's run history into something an auditor trusts and an on-call human can act on without you.

**Tier:** Expert
**Lesson handle:** Given a failing nightly pipeline, navigate from the factory-level alert down to the exact activity and root cause using pipeline runs, activity runs, and Log Analytics KQL — then explain, concretely, why the pipeline's own 45-day run history is not an audit trail and what you built instead to satisfy an auditor and a 2am operations owner.

## TL;DR

- A **pipeline run** is the outer envelope (one row, one status); each pipeline run contains a set of **activity runs** — one per activity executed, each with its own status, duration, input, and output. You debug by drilling from the pipeline run down into the activity run that actually failed.
- **Azure Monitor collects platform metrics automatically, no configuration required** — but that only gets you basic health. Anything past that (cross-factory KQL, longer retention, alerting on custom conditions) requires **diagnostic settings** on the factory routing logs/metrics to a **Log Analytics workspace** (or storage account, or Event Hub).
- ADF's own retained run history is roughly **45 days by default**. That is a debugging convenience, not an audit trail — an unacceptable answer when a regulated firm's auditor asks "show me every run from Q1."
- Retry count, interval, and timeout are **policy decisions per activity**, not defaults to leave alone — a transient self-hosted IR network blip deserves retries; a stored procedure deadlocking repeatedly deserves a loud, fast failure, not three quiet retries that mask a real problem.
- Activity dependency conditions (**Success, Failure, Completion, Skipped**) are a small logic language. The classic trap: a Failure branch that runs a "log the error" activity which itself succeeds makes the **whole pipeline report SUCCESS** — nobody gets paged — unless you add an explicit fail step after logging.
- **Rerun from failed activity** is only safe if the activities from that point forward are idempotent (Lesson 6) — otherwise a rerun can double-load, double-charge, or double-count.
- The artifact that actually earns operational trust isn't the ADF monitoring blade — it's a **self-written status/reconciliation surface** with row counts and duration against the batch window, and alerts on business conditions (12 rows loaded instead of 400,000), not just on exceptions.

## Intuition

Think of ADF's monitoring blade as a hospital's shift-change whiteboard. It's genuinely useful for the next twelve hours — you can see who's stable, who's crashing, what room they're in. But nobody archives the whiteboard. If a lawyer shows up eight weeks later asking for a full account of everything that happened to patient 4B, "the whiteboard from that day was erased at the end of the week" is not an answer that keeps you employed. The hospital's actual accountability mechanism is the permanent chart — a separate system, deliberately built to outlive the shift, that captures exactly what the whiteboard captured before it got wiped.

ADF's built-in run history is the whiteboard. It's fast, it's free, it's automatically there, and it is completely adequate for "is tonight's load currently green or red." It is not adequate for "prove to the auditor that every file we received from the custodian in March was loaded, and if any weren't, show me why." That second question is what diagnostic settings, Log Analytics, and a self-written reconciliation table are for — you are building the permanent chart on purpose, because the whiteboard was never meant to be one.

The second intuition, for the Failure-branch trap: a pipeline's overall status is not "did anything go wrong," it's "did every branch that was supposed to run finish in the state its dependency condition said was OK." If you wire a Failure condition into a "send a Teams message" activity and that message sends successfully, you have told ADF "yes, this is the expected, successful outcome of a failure." The pipeline isn't lying to you — it's answering exactly the question you asked it, and the question you asked it was subtly wrong.

## What's actually happening

### Pipeline runs vs. activity runs

Every time a pipeline is triggered (or run manually), ADF creates one **pipeline run** record: a run ID, start/end time, overall status (`InProgress`, `Succeeded`, `Failed`, `Cancelled`), and the parameter values it was invoked with. Nested inside that pipeline run is one **activity run** per activity that executed — each with its own status, duration, and, critically, its own input JSON and output JSON (or error message). The Monitor blade in the portal lists pipeline runs first; clicking into one shows you its Gantt-style activity timeline, and clicking into an individual activity shows you that activity's raw input/output payload. This is where you actually diagnose a failure: the pipeline run tells you *that* something broke and roughly *when*; the activity run tells you *which* activity, with *what* error text, against *what* input. A ForEach or Execute Pipeline activity adds another layer — each iteration or child pipeline invocation is its own set of activity/pipeline runs, so a failure inside a ForEach means drilling into the specific iteration, not just the ForEach shell.

### What's free vs. what needs configuration

Azure Monitor's **platform metrics** — pipeline succeeded/failed counts, activity succeeded/failed counts, trigger succeeded/failed counts — are collected automatically for every factory with zero setup. You can look at a basic health chart or set a simple metric alert (e.g., "alert if failed pipeline runs > 0 in 15 minutes") without configuring anything.

The moment you want more than that — querying run details with a real query language, correlating across multiple factories, retaining data longer than the built-in window, or building custom dashboards — you configure **diagnostic settings** on the factory resource. Diagnostic settings route ADF's logs (PipelineRuns, ActivityRuns, TriggerRuns, SSIS package/operation execution logs where Azure-SSIS IR is in play) and metrics to one or more of: a **Log Analytics workspace**, a **storage account** (cheap, long-term, but not queryable in place the way Log Analytics is), or an **Event Hub** (for streaming to external SIEM/monitoring tooling). For a regulated shop, Log Analytics is usually the right target because it gives you **KQL** (Kusto Query Language) across factories, joinable against other Azure resource logs, with a retention period you control — independent of, and typically far longer than, ADF's own 45-day window.

### Why the 45-day default is the whole reason this lesson exists

ADF retains its own pipeline/activity/trigger run history for roughly **45 days by default**. That's plenty for operational debugging — "why did last Tuesday's load fail" is well within range. It is not plenty for "produce evidence of every load that ran in Q1 for the SOC 2 audit" or "show a six-month trend of late-arriving custodian files." Once you say the word "auditor" in a wealth management context, the 45-day window stops being a limitation you work around and becomes the reason diagnostic settings → Log Analytics (or storage, for pure archival) is not optional. This is the single most testable fact in this lesson, and it's also the fact that turns "I know ADF" into "I know what ADF *doesn't* do for you by default, and what I'd stand up to cover it."

### KQL across factories

Once logs land in Log Analytics, you query them with KQL — the same query language used across Azure Monitor, Sentinel, and Application Insights. A representative query shape:

```kql
ADFPipelineRun
| where Status == "Failed"
| where TimeGenerated > ago(7d)
| project TimeGenerated, PipelineName, RunId, Status, Parameters
| order by TimeGenerated desc
```

The load-bearing point isn't the exact query — it's that Log Analytics workspaces can ingest from **multiple factories** (dev, test, prod; or factories split by ownership boundary per Lesson 8), so one KQL query can answer "across every environment, which pipelines have failed most this month" in a way no single factory's Monitor blade can.

### Metrics available for alerting

Azure Monitor alert rules can be built on top of: **pipeline run** metrics (succeeded/failed counts, duration), **activity run** metrics, **trigger run** metrics, and — where Azure-SSIS IR is part of the estate — **Azure-SSIS IR operation and package execution metrics**. Practically, this means you can alert not just on "did the whole pipeline fail" but on more specific signals like a single activity's failure count or an SSIS package's execution failures, which matters when one factory is fronting both native ADF pipelines and lifted SSIS packages (Lessons 2 and 10).

### Retry, interval, timeout — as policy, not defaults

Every activity has a policy block: retry count, retry interval, and timeout. Treating these as "leave at the default" is a tell of someone who's never operated a real batch estate. The right approach is to set them **per activity, for a stated reason**:

- A Copy activity moving data through a self-hosted IR reaching an on-prem SQL Server, where the failure mode is an occasional transient network blip or a brief SQL Server connection pool exhaustion — a small retry count (2-3) with a short interval is appropriate. The blip resolves itself; retrying quietly is correct behavior, not a hidden problem.
- A Stored Procedure activity whose failure mode is a **deadlock** with another process, or a MERGE that's failing because of a genuine data-integrity violation — this should fail loud, fast, with **zero or minimal retries**. A deadlock that resolves on retry once might be transient contention; a deadlock that happens on every attempt is a real concurrency bug, and retrying it three times before surfacing just delays the page by fifteen minutes and hides the pattern from whoever's watching.

The interview-ready framing: retries are for *transient, self-healing* conditions at the infrastructure layer (network, connection pool, throttling); they are the wrong tool for *deterministic* failures (bad data, a broken query, a real deadlock pattern) where retrying just delays discovery of a real problem.

### Activity dependency conditions — a small logic language, with a trap

Every arrow between two activities in the ADF designer carries a **dependency condition**: `Success`, `Failure`, `Completion` (ran regardless of outcome), or `Skipped` (the upstream activity itself was skipped due to its own upstream conditions). Chaining these lets you build real branching logic — "on success, continue the load; on failure, run a cleanup step" — without a general-purpose scripting layer.

The trap, stated precisely: **a pipeline's overall status is `Succeeded` if every activity that executed finished in a state its outbound dependency conditions expected.** If Activity A fails, and its `Failure`-conditioned downstream activity B ("log the error to a table" or "post a Teams message") runs and itself succeeds, then as far as ADF is concerned every activity that ran did what it was supposed to do — A failed as expected, B succeeded as expected — and the **pipeline run reports `Succeeded`**. Nobody watching only pipeline-level success/failure metrics gets paged. The fix is an explicit step: after the Failure-branch logging/notification activity, add another activity (commonly a **Fail activity**, which exists specifically to let a pipeline deliberately report failure) so the overall pipeline run is forced to `Failed` once the failure has been logged. "Log it, then still fail" — not "log it instead of failing."

### Rerun from failed activity

The Monitor blade lets you rerun a pipeline starting from the activity that failed rather than from the top. This is a genuine operational convenience on a long pipeline — you don't want to re-run forty successful upstream steps to retry the one that broke. But it is **only safe when everything from that point forward is idempotent** (Lesson 6's watermark/MERGE discipline). If the failed activity is a Copy that landed a batch and a downstream Stored Procedure MERGE already partially ran before the true failure point, or if upstream state (a watermark, a control-table row) was already advanced, rerunning from the failure point can silently duplicate rows, double-count, or skip the reconciliation step that would have caught the discrepancy. The rule to say out loud in an interview: rerun-from-failed-activity is a UI convenience sitting on top of an idempotency guarantee you have to have designed in — it does not create that guarantee.

### Building a run an operations owner can trust

None of the above — Monitor blade, Log Analytics, KQL, alert rules — is written in language a non-technical operations owner reads at 2am. The artifact that actually earns their trust is usually **self-written**: a small reconciliation table or dashboard, populated by the pipelines themselves (a logging Stored Procedure activity at the end of each load), showing per-table row counts loaded, run duration, and where that lands relative to the committed batch window (Lesson 7). Critically, alerting should include **business-condition alerts, not only exception alerts**: a pipeline that "succeeds" but loaded 12 rows instead of the expected ~400,000 is a silent catastrophe that no exception-based alert will ever catch, because nothing threw. That means a row-count-against-expectation check (even a crude one — "yesterday's count times 0.5 as a floor") belongs in the same reconciliation layer as the exception alerting. Pair this with a **runbook** written for 2am: what this alert means, what to check first (is the source file present? did the custodian's file arrive late? is this a real data problem or a known once-a-quarter blip?), who to escalate to, and what NOT to do (e.g., "do not manually re-run the MERGE step without checking watermark state first").

## The workflow (copy this)

1. **Turn on diagnostic settings** on the Data Factory resource (Azure portal → factory → Diagnostic settings → Add diagnostic setting). Select the log categories you want (Pipeline runs, Activity runs, Trigger runs, SSIS package/operation logs if applicable) and route them to a Log Analytics workspace. Do this before you need it — it does not retroactively capture history.
2. **Confirm retention** on the Log Analytics workspace matches what compliance actually needs (often well past ADF's 45-day default) — this is a workspace-level setting, separate from ADF.
3. **Set activity-level policies deliberately.** For each Copy/Lookup/Stored Procedure/etc. activity, set retry count/interval/timeout with a one-line rationale in the pipeline's documentation or annotations — transient-infrastructure activities get retries, deterministic-failure activities (stored proc logic, data validation) get fast loud failure.
4. **Wire dependency conditions with the trap in mind.** For every `Failure` branch that logs or notifies, add an explicit **Fail activity** downstream so the pipeline reports overall failure even after the error was handled gracefully.
5. **Build the reconciliation layer.** At the end of each child pipeline (or the parent orchestrator), call a logging Stored Procedure activity that writes run ID, table name, row count, start/end time, and expected-vs-actual variance into a self-owned audit/reconciliation table.
6. **Set alert rules in two tiers**: exception-based (pipeline/activity failed — via Azure Monitor metric alerts on the routed logs) and business-condition-based (row count outside expected band, duration exceeding the batch window — via a scheduled query alert against the reconciliation table or Log Analytics).
7. **Write the runbook.** One page per common alert: what it means, first three things to check, who to page, what not to do (e.g., don't blind-rerun a MERGE without checking the watermark).
8. **When debugging a specific failure**, start at the pipeline run in Monitor, drill into the failing activity run, read its input/output/error payload, and only escalate to KQL over Log Analytics when you need history older than 45 days or a cross-factory view.

## Produce the artifact

Design (on paper or in a short doc, doesn't require a live Azure subscription) a **one-page reconciliation dashboard spec** for a hypothetical nightly custodian-file load with five source tables. Include: the columns of the audit table each pipeline writes to (run ID, table name, expected row-count band, actual row count, start time, end time, status), two example alert rules in plain English (one exception-based, one business-condition-based, with the actual threshold you'd pick and why), and a half-page runbook entry for "row count came in at 3% of expected" — what the on-call person checks first, in order, before escalating. This is the artifact that demonstrates you understand monitoring isn't the Monitor blade — it's the thing you build on top of it.

## Pitfalls

- **Treating the 45-day run history as sufficient evidence for compliance.** The tell: someone says "we can just look it up in ADF" when asked how far back audit evidence goes, and nobody has checked what the actual retention window is.
- **Alerting only on pipeline/activity failure, never on business outcome.** The tell: a pipeline reports green for weeks while the loaded row counts have been quietly wrong, and nobody notices until month-end reconciliation blows up.
- **The Failure-branch-reports-success trap.** The tell: an incident postmortem where the pipeline monitoring dashboard shows all green the night something clearly broke downstream — check whether a Failure-conditioned logging activity is the last thing that ran.
- **Blanket retry policies copy-pasted across every activity.** The tell: a stored procedure activity has a retry count of 3, and every failure takes three deadlock cycles (and three alert-suppression windows) before anyone is told.
- **Rerunning from a failed activity on a non-idempotent pipeline.** The tell: a "quick rerun" after a transient failure produces duplicate rows or a reconciliation break, because a downstream MERGE or watermark advance already partially executed before the real failure point.
- **No runbook, or a runbook that assumes ADF fluency.** The tell: the person who gets paged at 2am is a business operations owner, not an ADF engineer, and the alert email just says "Pipeline_Load_03 Failed" with a run ID and nothing else.
- **Diagnostic settings never configured until the audit request arrives.** The tell: "we'll turn on Log Analytics logging" said in response to an auditor's request, which means there is no history to actually hand over.

## Common misconception

> "ADF's monitoring tab is our audit trail — we can just export it if compliance ever asks."

ADF's built-in run history is a debugging convenience with a roughly 45-day retention window by default. It was never designed as a compliance-grade audit trail, and it will not survive an auditor's request for six months of run history. The audit trail is something you build — diagnostic settings feeding a Log Analytics workspace (or storage) with retention set to what compliance actually requires, plus a self-written reconciliation table that captures row counts and outcomes in your own schema, independent of ADF's internal retention policy entirely.

> "If the pipeline shows green, the load worked."

Green means every activity that ran finished in a state its dependency conditions expected — including a Failure branch that successfully logged an error. It says nothing about whether the row counts were sane. A pipeline can be green and have loaded twelve rows instead of four hundred thousand.

## Check yourself

<details><summary>What's the difference between a pipeline run and an activity run, and which one do you drill into to find the actual error message?</summary>

A pipeline run is the outer envelope — one record per triggered/manual execution, with overall status and the parameters it ran with. An activity run is one record per activity executed inside that pipeline run, each carrying its own status, duration, and input/output (or error) payload. You find the actual error by drilling from the pipeline run into the specific failing activity run and reading its output/error JSON.
</details>

<details><summary>Why is ADF's own run history retention (roughly 45 days by default) not an acceptable answer to a regulated firm's auditor, and what do you configure instead?</summary>

45 days covers operational debugging but not multi-month compliance evidence requests. You configure diagnostic settings on the factory to route pipeline/activity/trigger logs and metrics to a Log Analytics workspace (or storage account, or Event Hub) with a retention period set independently to whatever compliance actually requires, plus typically a self-written reconciliation/audit table that survives regardless of ADF's own retention.
</details>

<details><summary>Explain the Failure-branch trap: how can a pipeline with a genuinely failed activity still report overall Succeeded?</summary>

If the failed activity's downstream Failure-conditioned activity (e.g., "log the error") itself completes successfully, every activity that ran did what its dependency condition expected — the failure happened as expected, and the logging step succeeded as expected — so the pipeline run reports Succeeded. The fix is adding an explicit Fail activity after the logging step so the pipeline is forced to report overall failure.
</details>

<details><summary>Give one concrete example of when you'd set a high retry count on an activity, and one where you'd set retries near zero — with the reasoning.</summary>

High retry, short interval: a Copy activity through a self-hosted IR hitting an on-prem SQL Server, where the failure mode is a transient network blip or momentary connection-pool exhaustion — the condition is expected to self-heal. Near-zero retry: a Stored Procedure activity whose failure mode is a deadlock with another process or a genuine data-integrity violation — retrying repeatedly just delays surfacing what is likely a real, non-transient problem.
</details>

<details><summary>Why is "rerun from failed activity" only safe on top of idempotent pipeline design, and what could go wrong if it isn't?</summary>

Rerun-from-failed-activity re-executes the pipeline starting partway through, skipping already-succeeded upstream steps. If a downstream MERGE partially executed, or a watermark/control-table value was already advanced before the true failure point, rerunning from that point can duplicate rows, double-count, or silently skip the state a reconciliation check depended on. Idempotent, upsert-based design (Lesson 6) is what makes a partial rerun safe; without it, a rerun can cause exactly the kind of silent data problem the monitoring layer is supposed to catch.
</details>

<details><summary>Why does an alert on row count (e.g., "loaded 12 rows instead of ~400,000") matter more, in practice, than most exception-based alerts?</summary>

A pipeline can complete with a Succeeded status — no exception thrown anywhere — while still loading drastically fewer (or more) rows than expected, e.g., because an upstream source file was truncated, empty, or a filter condition silently matched almost nothing. Exception-based alerting will never catch this because nothing failed; only a business-condition check against an expected row-count band catches it, which is why the self-written reconciliation layer matters as much as Azure Monitor's exception alerting.
</details>

## Terms used

- Pipeline run, activity run — see [../dictionary.md](../dictionary.md)
- Diagnostic settings, Log Analytics workspace, KQL — see [../dictionary.md](../dictionary.md)
- Activity policy (retry, interval, timeout) — see [../dictionary.md](../dictionary.md)
- Dependency condition (Success/Failure/Completion/Skipped) — see [../dictionary.md](../dictionary.md)
- Idempotency, watermark — see [../dictionary.md](../dictionary.md)

## Going deeper

- [./L06-incremental-loading.md](./L06-incremental-loading.md) — the idempotency and watermark discipline that makes rerun-from-failed-activity safe.
- [./L07-triggers-and-scheduling.md](./L07-triggers-and-scheduling.md) — the batch window this lesson's reconciliation surface measures duration against.
- [./L10-architecture-and-judgment.md](./L10-architecture-and-judgment.md) — designing for a regulated wealth-management firm end to end, including audit retention and tie-out testing.
- [../../slos-and-alerting/_index.md](../../slos-and-alerting/_index.md) — the general discipline of alerting on business signal, not just exceptions.
- [../../incident-response/_index.md](../../incident-response/_index.md) — runbooks, escalation, and the 2am-actionable framing this lesson borrows.

```mermaid
flowchart TD
    A[Activity: Stored Proc MERGE] -->|Success| B[Continue pipeline]
    A -->|Failure| C[Log error to audit table]
    C --> D[Notify on-call: Teams / email]
    D --> E[Fail activity: force pipeline status = Failed]
    style E fill:#7a2020,color:#fff
    A -.->|"Trap: stop here and pipeline reports SUCCEEDED"| D
```
*The honest-failure-branch pattern: logging and notifying on failure is not enough — an explicit Fail activity after them is what keeps the pipeline's overall status truthful.*
